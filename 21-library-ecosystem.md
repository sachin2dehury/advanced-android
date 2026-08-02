# 21 · The Library Ecosystem

> Android library choice is architecture choice in disguise: every dependency adds API surface, transitive code, build cost, security risk, and a future migration story.

**In this chapter:**
[How to evaluate a library](#how-to-evaluate-a-library) ·
[Decision tables](#decision-tables) ·
[CameraX](#camerax) ·
[Media3 / ExoPlayer](#media3--exoplayer) ·
[UI animation and diagnostics](#ui-animation-and-diagnostics) ·
[Debugging tools](#debugging-tools) ·
[Accompanist migration map](#accompanist-migration-map) ·
[Legacy and specialist libraries](#legacy-and-specialist-libraries) ·
[Retrofit and GraphQL add-ons](#retrofit-and-graphql-add-ons) ·
[Work-adjacent AndroidX](#work-adjacent-androidx) ·
[UI extras](#ui-extras) ·
[Date time and permissions](#date-time-and-permissions) ·
[Supply-chain hygiene](#supply-chain-hygiene) ·
[Starter stacks](#starter-stacks)

---

## How to evaluate a library

**In one line:** choose the smallest maintained dependency that clearly beats the platform or AndroidX solution, and choose it only if you can imagine deleting it later.

> 🟢 **Honest default:** prefer the platform/AndroidX option unless it clearly loses on capability, correctness, ergonomics, or long-term cost.

### The dependency scorecard

| Question | What to inspect | Why it matters | Good signal | Red flag |
|---|---|---|---|---|
| Is it maintained? | Releases, changelog, merged PRs, issue response | Android target SDK changes break old libraries | Regular releases after major Android/Kotlin/AGP changes | Last release before Kotlin 2 / targetSdk 36 |
| Is the issue tracker healthy? | Open/closed ratio, severity labels, duplicate bugs | A giant open issue pile is unpaid maintenance debt | Maintainers close regressions and document workarounds | Many crash/build issues with no maintainer reply |
| What is the bus factor? | Number of active maintainers | Single-maintainer libraries can disappear overnight | Organization-backed or multiple maintainers | One personal repo owns critical app runtime |
| Is the API stable? | SemVer discipline, deprecation windows | You pay migration cost on every breaking release | Clear compatibility policy | Major rewrites with no migration docs |
| How much code does it add? | APK Analyzer, method count, native `.so` files | Cold start, dex, R8, 16 KB page compliance | Small pure-Kotlin/JVM artifact | Large transitive graph, native binaries you do not need |
| What are its transitive deps? | Gradle `dependencyInsight` | Hidden dependencies create conflicts and CVEs | Few, stable transitive deps | Pulls old OkHttp, old Kotlin, old Guava, native engines |
| Is it R8-friendly? | Consumer ProGuard rules, reflection use | Reflection-heavy libs need keep rules and block shrinking | Generated adapters, documented keep rules | Runtime class lookup by string, broad `-keep class **` |
| Does it support Compose? | Compose adapters, state model | View-only APIs can fight Compose lifecycle | Lifecycle-aware Compose integration | Requires retained Fragments or static global views |
| Does it support KMP? | `commonMain` artifacts, native targets | Shared code matters for chapter 22 decisions | Official KMP target matrix | JVM-only in a codebase moving shared logic to KMP |
| Is it testable? | Interfaces, fake implementations, deterministic clocks | Libraries that require Android framework are hard to unit test | JVM fakes, dependency injection, MockWebServer-style hooks | Static singletons and hidden threads |
| What license? | Maven POM, GitHub license | Apps ship closed-source code; license obligations matter | Apache 2.0, MIT, BSD | GPL/AGPL in app runtime |
| Is supply chain safe? | Signed releases, Maven Central, verification metadata | Dependency confusion and compromised maintainers are real | Published from known coordinates, checksums pinned | Random JitPack commits, unpinned GitHub dependencies |
| Can I delete it? | Encapsulation boundary | Dependencies become part of architecture | Wrapped behind your interface | Used directly in every feature module |

### License reality

| License | Tag | App guidance | Why |
|---|---:|---|---|
| Apache 2.0 | ✅ | Good default | Permissive, patent grant, common in AndroidX/Google libraries |
| MIT/BSD | ✅ | Usually fine | Permissive, low operational burden |
| MPL/LGPL | 🟠 | Ask legal | File/library-level obligations can be manageable but must be understood |
| GPL/AGPL | 🔴 | Usually no-go for closed-source apps | Copyleft obligations can require source disclosure or network-use obligations |

### Size and transitive weight checks

| Need | Command/tool | What to look for |
|---|---|---|
| Runtime graph | `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` | Surprise transitive dependencies |
| One dependency path | `./gradlew :app:dependencyInsight --dependency okhttp --configuration releaseRuntimeClasspath` | Who pulled an old version |
| APK contents | Android Studio APK Analyzer | DEX size, native `.so`, assets, resources |
| R8 impact | `./gradlew :app:analyzeReleaseR8Config` on AGP 9.3+ | Broad keep rules, missing rules |
| Binary drift | ✅ `dependency-guard` | Accidental dependency additions in PRs |
| Checksums | Gradle dependency verification | Tampered or changed artifacts |

```kotlin
// Bad: library type leaks through every feature module.
class FeedViewModel(
    private val apolloClient: com.apollographql.apollo.ApolloClient,
)

// Better: isolate the dependency behind a domain boundary.
interface FeedRemoteDataSource {
    suspend fun latestNews(): List<NewsItem>
}

class ApolloFeedRemoteDataSource(
    private val apolloClient: com.apollographql.apollo.ApolloClient,
) : FeedRemoteDataSource {
    override suspend fun latestNews(): List<NewsItem> =
        apolloClient.query(NewsQuery()).execute().dataAssertNoErrors.toDomain()
}
```

### 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "A popular library is safe." | Popular means well exercised, not necessarily maintained or safe. Audit release cadence and transitive dependencies. |
| "R8 will remove everything unused." | Reflection, service loaders, JNI, serialization, and consumer keep rules can pin large parts of a library. |
| "A UI helper is harmless." | UI helpers can encode layout, lifecycle, accessibility, and insets assumptions that break under targetSdk 36 large-screen rules. |
| "We can swap it later." | You can swap it later only if you hid it behind a boundary today. |

### 🎯 The "can I delete this in a year?" test

| If the answer is... | Decision |
|---|---|
| "Yes, it is behind one adapter and has tests." | Acceptable risk. |
| "Maybe, but every screen imports it." | Create a wrapper before adoption. |
| "No, its annotations/types are in public APIs." | Treat as a platform decision, not a dependency. |
| "No, it controls persistence/networking/schema." | Require migration plan and owner. |

📚 References: AndroidX releases <https://developer.android.com/jetpack/androidx/versions/all-channel> · Gradle dependency verification <https://docs.gradle.org/current/userguide/dependency_verification.html> · Google OSS licenses plugin <https://developers.google.com/android/guides/opensource>

---

## Decision tables

These are deliberately brief. Deep dives live in the linked chapters.

### Dependency injection → [10 · Dependency Injection at Scale](10-dependency-injection.md)

| Option | Tag | Best fit | Cost | Recommendation |
|---|---:|---|---|---|
| Hilt | ✅ | Android apps with ViewModels, WorkManager, tests | Annotation processing/KSP, generated graph | Default for most Android apps. Google-backed, lifecycle-aware, boring in the best way. |
| Dagger | ✅ | Large apps needing precise graph control or non-Android modules | Steeper API, more boilerplate | Use when Hilt is too opinionated or for SDK/library internals. |
| Koin | 🟠 | Small teams, dynamic graphs, KMP-friendly setups | Runtime resolution, less compile-time safety | Fine when startup and graph errors are tested; avoid as hidden global service locator. |
| kotlin-inject | 🧪 | KMP/shared code experimenting with compile-time DI | Younger ecosystem | Promising for KMP, but verify release cadence and tooling before betting an app. |
| Manual DI | ✅/🟠 | Small apps, libraries, explicit composition roots | Boilerplate grows with graph | Great until graph complexity exceeds human review. |

### Networking → [12 · Networking, Serialization & Images](12-networking-serialization-images.md)

| Option | Tag | Strength | Weakness | Recommendation |
|---|---:|---|---|---|
| Retrofit + OkHttp | ✅ | Stable REST client, interceptors, testing via MockWebServer | Interface annotations are JVM/Android-centric | Default for Android REST APIs. |
| Ktor Client | 🟠 | KMP-first HTTP stack | Plugin configuration can sprawl; Android teams may know it less | Prefer for KMP shared networking. |
| Raw OkHttp | ✅/🟠 | Full control, streaming, WebSockets | You write mapping/error layers | Use for lower-level protocols or SDKs. |

### Serialization → [12 · Networking, Serialization & Images](12-networking-serialization-images.md)

| Option | Tag | Strength | Weakness | Recommendation |
|---|---:|---|---|---|
| kotlinx.serialization | ✅ | Kotlin/KMP-first, generated serializers, no reflection | Requires plugin and annotations | Default for new Kotlin and KMP code. |
| Moshi | ✅ | Excellent JSON library, Kotlin codegen, mature Retrofit support | JVM/Android-centric | Great for Android-only apps and legacy Retrofit stacks. |
| Gson | 🔵 | Everywhere in old code | Reflection-heavy, weak Kotlin nullability/default handling | Keep in legacy only; migrate at boundaries. |

### Images → [12 · Networking, Serialization & Images](12-networking-serialization-images.md)

| Option | Tag | Strength | Weakness | Recommendation |
|---|---:|---|---|---|
| Coil | ✅ | Kotlin/Compose-first, OkHttp integration, small API | Very old apps may need migration | Default for Compose apps; Coil 3 is KMP-oriented. |
| Glide | ✅ | Mature View-system pipeline, GIF/video frame support, aggressive caches | Annotation processor, bigger surface | Default for complex legacy View apps. |
| Picasso | 🔵 | Simple historical image loader | Less active, smaller modern feature set | Do not start new apps with it. |
| Fresco | 🔵 | Sophisticated pipeline and memory model | Heavy, niche, historically Facebook-scale | Use only if you already depend on its specific pipeline. |

### Persistence → [11 · Data & Persistence](11-data-and-persistence.md)

| Option | Tag | Strength | Weakness | Recommendation |
|---|---:|---|---|---|
| Room | ✅ | AndroidX SQLite ORM, Flow invalidation, migrations | Schema discipline required | Default Android relational persistence. Room 3.x adds official KMP direction. |
| DataStore | ✅ | Coroutine-first key/value and proto replacement for SharedPreferences | Not a relational database | Default for settings and small app state. KMP support exists for Preferences. |
| SQLDelight | 🟠 | SQL-first KMP database, compile-time queries | You own more schema/query shape | Strong for KMP shared persistence. |
| Realm / Atlas Device SDK | 🔵/🔴 | Object DB, local-first legacy apps | Atlas Device Sync/Realm SDK deprecation changed risk profile | Avoid new sync-dependent apps; local-only use needs careful verification. |

### Navigation → [07 · Lifecycle, ViewModel, Navigation & Process Death](07-lifecycle-viewmodel-navigation.md)

| Option | Tag | Strength | Weakness | Recommendation |
|---|---:|---|---|---|
| Navigation 3 (Nav3) | ✅ | Modern Compose navigation model, typed back stack direction | Newer ecosystem | Default for new Compose apps on this guide's baseline. |
| Navigation 2 | 🔵 | Mature, common in apps and samples | Legacy for Compose in this guide | Maintain existing apps; migrate deliberately. |
| Voyager | 🟠 | Simple multiplatform-friendly navigation | Third-party lifecycle semantics | Consider for KMP UI, not as default AndroidX app choice. |
| Decompose | 🟠 | Strong KMP architecture/navigation | Different mental model | Useful for shared UI/navigation stacks. |

### Async → [03 · Coroutines & Flow](03-coroutines-and-flow.md)

| Option | Tag | Strength | Weakness | Recommendation |
|---|---:|---|---|---|
| Coroutines + Flow | ✅ | Kotlin-native structured concurrency, AndroidX integration | Cancellation must be understood | Default. |
| RxJava/RxAndroid | 🔵 | Huge operator set, legacy codebases | Disposal, scheduler leaks, interop cost | Keep where entrenched; bridge and migrate gradually. |

### Testing → [17 · Testing Strategy](17-testing.md)

| Tool | Tag | Primary job | Notes |
|---|---:|---|---|
| JUnit | ✅ | Test runner/framework | Baseline JVM test layer. |
| Truth | ✅ | Assertions | Readable failure messages. |
| Turbine | ✅ | Flow testing | Essential for deterministic stream tests. |
| MockK | 🟠 | Kotlin mocking | Use sparingly; prefer fakes for architecture. |
| Robolectric | ✅/🟠 | JVM Android framework tests | Fast but not a device. |
| Espresso | ✅ | View-system instrumentation | Still needed for legacy View tests. |
| Paparazzi | 🟠 | JVM screenshot tests | Great for Views; verify Compose support and rendering differences. |
| Roborazzi | ✅/🟠 | Robolectric-based screenshot tests | Used by modern samples; pin fonts/devices. |
| Maestro | 🟠 | Black-box flows | Good smoke tests; slower and less diagnostic. |

### Build and quality → [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md)

| Tool | Tag | Job | Recommendation |
|---|---:|---|---|
| KSP | ✅ | Kotlin symbol processing | Default; KAPT is legacy. |
| ktlint | ✅/🟠 | Formatting/lint | Good if rules are stable and automated. |
| Spotless | ✅ | Formatting orchestration | Use to run ktlint/formatters consistently. |
| detekt | 🟠 | Static analysis | Useful when rules encode team standards, noisy when copied blindly. |
| Gradle dependency-analysis | ✅ | Unused/misdeclared deps | Run in CI for modular apps. |
| dependency-guard | ✅ | Dependency diff guard | Excellent PR-level supply-chain control. |
| Konsist | 🟠 | Architecture tests for Kotlin | Useful for module/package rules. |

---

## CameraX

**In one line:** ✅ **CameraX** is the AndroidX camera layer that turns Camera2's device-specific state machine into lifecycle-bound use cases with a Google-tested compatibility layer.

### The problem it solves

`Camera2` ✅ is powerful but brutally complex: capture sessions, surfaces, repeating requests, hardware levels, orientation, quirks, and vendor differences. `ACTION_IMAGE_CAPTURE` ✅ delegates to another app but gives little control. ✅ **CameraX** sits between them: enough control for most camera features, less device pain.

| Need | Use |
|---|---|
| Take a profile photo with no custom UI | ✅ `ACTION_IMAGE_CAPTURE` or Photo Picker if existing media is acceptable |
| In-app scanner, ML preview, custom capture UI | ✅ CameraX |
| Manual sensor controls, RAW, vendor extensions beyond CameraX | ✅ Camera2 |
| Social/video app with preview + capture + analysis | ✅ CameraX first, Camera2 only when limits appear |

### Why it was designed this way

| Android force | CameraX design response |
|---|---|
| Fragmentation | Compatibility layer and device test lab-backed behavior normalize device quirks. |
| Frame deadline | `ImageAnalysis` backpressure prevents slow analyzers from blocking preview when configured correctly. |
| Process lifecycle | Binding to a `LifecycleOwner` starts/stops camera resources with UI visibility. |
| Security sandbox | Runtime camera/microphone permissions remain explicit. |
| Memory pressure | `ImageProxy` frames are pooled; failing to close them freezes the pipeline. |

### 🏗️ Architecture

| Piece | Tag | Role |
|---|---:|---|
| `ProcessCameraProvider` | ✅ | Singleton-ish process coordinator that binds use cases to lifecycles. |
| `CameraSelector` | ✅ | Chooses front/back or a filtered camera. |
| `Preview` | ✅ | Produces frames for a viewfinder surface. |
| `ImageCapture` | ✅ | Captures still images to memory/file/MediaStore. |
| `ImageAnalysis` | ✅ | Delivers frames to analyzers, often ML Kit or MediaPipe. |
| `VideoCapture` | ✅ | Records video with quality selection and audio permission handling. |
| `CameraControl` | ✅ | Mutating controls: zoom, torch, focus/metering. |
| `CameraInfo` | ✅ | Read-only state: zoom range, torch state, exposure, sensor rotation. |
| `PreviewView` | ✅ | View-system viewfinder. `PERFORMANCE` uses `SurfaceView`; `COMPATIBLE` uses `TextureView`. |
| `CameraXViewfinder` | ✅/🧪 | Compose-native viewfinder artifact introduced after CameraX 1.4 work; verify exact artifact/current stability before adopting. |
| Extensions API | ✅/🟠 | Bokeh/HDR/Night/Face retouch where OEM supports it. |

```mermaid
flowchart LR
    Permission[CAMERA permission] --> Provider[ProcessCameraProvider]
    Provider --> Bind[bindToLifecycle]
    Bind --> Preview[Preview use case]
    Bind --> Capture[ImageCapture use case]
    Bind --> Analysis[ImageAnalysis use case]
    Bind --> Video[VideoCapture use case]
    Preview --> Surface[PreviewView or CameraXViewfinder]
    Analysis --> Analyzer[ML / barcode / custom analyzer]
    Capture --> MediaStore[MediaStore OutputFileOptions]
```

### Use-case combination limits

Camera devices expose hardware levels and stream combinations. CameraX improves compatibility, but it cannot invent bandwidth.

| Combination | Usually safe? | Caveat |
|---|---:|---|
| `Preview` | ✅ | Baseline viewfinder. |
| `Preview + ImageCapture` | ✅ | Common still camera. |
| `Preview + ImageAnalysis` | ✅ | Common scanner/ML setup. |
| `Preview + VideoCapture` | ✅/🟠 | Depends on quality and device. |
| `Preview + ImageCapture + ImageAnalysis` | 🟠 | Often works; resolution may be reduced. |
| `Preview + ImageCapture + VideoCapture + ImageAnalysis` | 🔺 | Expect hardware-level failures or lowered quality. |

### ImageAnalysis backpressure and the classic freeze bug

| Strategy | Tag | Behavior | Use when |
|---|---:|---|---|
| `STRATEGY_KEEP_ONLY_LATEST` | ✅ | Drops old frames; analyzer sees newest frame | Real-time ML, barcode scanning, preview smoothness |
| `STRATEGY_BLOCK_PRODUCER` | 🟠 | Camera pipeline waits when queue fills | You must process every frame and can tolerate preview stalls |

```kotlin
val analysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
    .build()

analysis.setAnalyzer(cameraExecutor) { imageProxy ->
    try {
        // imageProxy.image is often YUV_420_888. Convert only if your ML API needs Bitmap/RGB.
        barcodeScanner.process(imageProxy.toInputImage())
    } finally {
        // Without this, CameraX stops delivering frames and the preview appears frozen.
        imageProxy.close()
    }
}
```

### YUV, rotation, metering, and output

| Concern | Correct approach | Gotcha |
|---|---|---|
| `YUV_420_888` | Feed directly to ML Kit when supported, or convert on background thread | YUV→RGB conversion allocates; avoid per-frame Bitmaps. |
| Rotation | Set `targetRotation` from display; use image metadata for ML | Sensor orientation and display rotation are not the same. |
| Tap-to-focus | `DisplayOrientedMeteringPointFactory` + `CameraControl.startFocusAndMetering()` | Coordinates must match transformed preview. |
| Media output | `ImageCapture.OutputFileOptions` with `MediaStore` | Scoped storage means no raw file-path assumptions. |
| Torch/zoom | `CameraControl.enableTorch`, `setZoomRatio`; observe `CameraInfo` | Not all cameras support same ranges. |
| Compose lifecycle | Use `DisposableEffect` / lifecycle owner, unbind on dispose | Do not leak camera executor or analyzer. |

### PreviewView modes

| Mode | Tag | Internals | Trade-off |
|---|---:|---|---|
| `PERFORMANCE` | ✅ | Prefer `SurfaceView` | Lower latency/power; historically less transform-friendly. |
| `COMPATIBLE` | 🟠 | Uses `TextureView` path | Better transformations/overlays; more composition cost. |

### Extensions API

| Extension | Tag | Use | Caveat |
|---|---:|---|---|
| Bokeh | 🟠 | Portrait-like blur | OEM support varies. |
| HDR | 🟠 | Wider dynamic range | May limit other use cases. |
| Night | 🟠 | Low-light capture | Longer capture, device-specific output. |

### 🎯 When to use / avoid CameraX

| Use ✅ CameraX when | Avoid / use something else when |
|---|---|
| You need an in-app camera preview. | You only need user-selected existing media: use ✅ Photo Picker. |
| You need barcode/ML analysis frames. | You need RAW/manual capture controls: use ✅ Camera2. |
| You want lifecycle binding and sane defaults. | You want another camera app to own UX: use ✅ `ACTION_IMAGE_CAPTURE`. |
| You need common still/video capture. | You need unsupported stream combinations on low-end devices. |

### ✅❌ Pros and cons

| ✅ Pros | ❌ Cons |
|---|---|
| Compatibility layer handles many device quirks. | Still constrained by hardware stream combinations. |
| Lifecycle binding reduces leaks. | Advanced Camera2 controls may be unavailable. |
| Use-case model is easier to reason about. | Image analysis can freeze if `ImageProxy.close()` is missed. |
| Plays well with ML Kit and MediaPipe. | Compose viewfinder API status must be verified per release. |

🔍 Observe it with logcat CameraX logs, Android Studio Profiler for allocations, Perfetto for analyzer thread stalls, and low-end physical devices.

📚 References: CameraX overview <https://developer.android.com/media/camera/camerax> · Image analysis <https://developer.android.com/media/camera/camerax/analyze> · CameraX architecture <https://developer.android.com/media/camera/camerax/architecture> · CameraX extensions <https://developer.android.com/media/camera/camerax/vendor-extensions>

---

## Media3 / ExoPlayer

**In one line:** ✅ **Media3 ExoPlayer** is the modern Android media stack for apps that need reliable streaming, buffering, DRM, background controls, and analytics.

### The problem it solves

`MediaPlayer` 🔵/🔴 was platform-bound, inconsistent across OS versions, and hard to extend for adaptive streaming. ✅ **ExoPlayer** won because it shipped as an app dependency, evolved quickly, exposed loaders/renderers/track selection, and behaved consistently. ✅ **Media3** is the Jetpack packaging and API home for ExoPlayer, sessions, UI, and Transformer.

### 🏗️ Internals

| Layer | Tag | Role |
|---|---:|---|
| `ExoPlayer` | ✅ | Coordinates timeline, renderers, buffering, track selection. |
| `MediaItem` | ✅ | Immutable-ish description of what to play: URI, metadata, clipping, DRM. |
| `MediaSource` | ✅ | Turns media into a timeline and sample streams. |
| `DataSource.Factory` | ✅ | Opens bytes: HTTP, file, cache, custom auth. |
| `TrackSelector` | ✅ | Chooses audio/video/text tracks based on bandwidth, device, constraints. |
| `LoadControl` | ✅ | Decides how much to buffer and when playback can start/resume. |
| Renderers | ✅ | Decode and render audio/video/text/metadata. |
| Analytics listeners | ✅ | Emit playback, dropped-frame, load, format, and error events. |

```kotlin
val player = ExoPlayer.Builder(context)
    .setMediaSourceFactory(DefaultMediaSourceFactory(okHttpDataSourceFactory))
    .build()

val item = MediaItem.Builder()
    .setUri(videoUri)
    .setMediaMetadata(MediaMetadata.Builder().setTitle("Training").build())
    .build()

player.setMediaItem(item)
player.prepare()
player.playWhenReady = true
```

### Adaptive streaming

| Protocol | Tag | Media3 module | Notes |
|---|---:|---|---|
| DASH | ✅ | `media3-exoplayer-dash` | Common for DRM/OTT; segment manifests. |
| HLS | ✅ | `media3-exoplayer-hls` | Apple-origin, widely used live/VOD. |
| SmoothStreaming | 🔵 | `media3-exoplayer-smoothstreaming` | Legacy Microsoft ecosystem. |

**ABR** (adaptive bitrate) works by measuring throughput, buffer health, viewport, track constraints, and switching tracks. The player cannot fix bad manifests, CDN failures, or too-small buffers; it can only choose among available renditions.

### Background playback and system controls

| Need | Use | Why |
|---|---|---|
| Lock screen controls | ✅ `MediaSession` | Exposes metadata and transport controls. |
| Background audio | ✅ `MediaSessionService` | Keeps player in a service with proper system integration. |
| External controllers | ✅ `MediaController` | Auto, Assistant, Bluetooth, notification controls. |
| Foreground visibility | ✅ media notification | Required for long-running playback. |

### Caching, offline, DRM, analytics

| Capability | Tag | Tool | Caveat |
|---|---:|---|---|
| HTTP cache | ✅ | `SimpleCache` + cache data source | Manage eviction; one cache instance per directory. |
| Offline downloads | ✅ | `DownloadManager` | Needs persistent requirements, notifications, storage policy. |
| DRM | ✅/🟠 | `MediaItem.DrmConfiguration`, Widevine | L1 vs L3 depends on device security level; offline DRM adds complexity. |
| Buffer tuning | 🟠 | `LoadControl` | More buffer = smoother but more memory/network. |
| Analytics | ✅ | `AnalyticsListener`, CMCD/server logs | Collect startup, rebuffer, dropped frames, fatal errors. |

### PlayerView and Compose

| UI surface | Tag | Use |
|---|---:|---|
| `PlayerView` | ✅ | View-system full-feature controls, subtitles, artwork. |
| `AndroidView { PlayerView(...) }` | ✅/🟠 | Practical Compose interop. |
| Compose-native surfaces | 🟠/🧪 | Verify current Media3 UI artifacts; many apps still wrap `PlayerView`. |
| Custom surface | 🟠 | Needed for complex Compose overlays or OpenGL effects. |

### 🎯 When to use / avoid

| Use ✅ Media3 ExoPlayer when | Avoid / use simpler API when |
|---|---|
| You play network audio/video. | You only play a tiny local sound effect: use `SoundPool`/platform audio. |
| You need DASH/HLS/DRM/offline. | You need a camera recorder: use CameraX/MediaRecorder stack. |
| You need background controls. | You only show a silent looping animation: use Lottie/video carefully. |

🔍 Observe with `AnalyticsListener`, Media3 event logger, Perfetto audio/video tracks, dropped frame metrics, CDN logs, and device Widevine capability checks.

📚 References: Media3 ExoPlayer <https://developer.android.com/media/media3/exoplayer> · Media sessions <https://developer.android.com/media/media3/session> · DASH <https://developer.android.com/media/media3/exoplayer/dash> · Widevine <https://developers.google.com/widevine/drm/overview>

---

## UI animation and diagnostics

| Library | Tag | Problem solved | Guidance |
|---|---:|---|---|
| Lottie | ✅ | Render After Effects vector animations | Great for branded animations; keep JSON small, test low-end devices, and see [08 · View System](08-view-system-and-recyclerview.md). |
| Timber | ✅ | Lightweight structured-ish logging facade | Use in debug and route release logs through your observability policy; see [15 · Observability](15-crash-anr-and-observability.md). |
| LeakCanary | ✅ | Automatic leak detection in debug builds | Essential in large apps; use it with memory profiler; see [14 · Performance](14-performance-and-memory.md). |
| Epoxy | 🔵 | RecyclerView model DSL | Maintain legacy screens; Compose often replaces the need; see [08](08-view-system-and-recyclerview.md). |
| Groupie | 🔵 | RecyclerView grouping DSL | Same: useful legacy, rarely a new-app default. |

### Caveats

| Tool | Gotcha |
|---|---|
| ✅ Lottie | Expressions/effects support differs; complex animations can become render-thread and allocation problems. |
| ✅ Timber | Logs can leak PII/secrets; strip or redact release logs. |
| ✅ LeakCanary | Debug-only; a leak absent in debug is not proof release is leak-free. |

---

## Debugging tools

| Tool | Tag | Status | Recommendation |
|---|---:|---|---|
| Chucker | ✅ | Active Android HTTP inspector pattern | Good debug-only OkHttp interceptor. Never ship in release. |
| Stetho | 🔴 | Archived/read-only by Meta in 2026 | Do not add to new apps; remove from old debug stacks. |
| Flipper | 🟠/🔵 | Status has been uneven; verify current Android plugin maintenance | Use only if your team actively maintains plugins; otherwise prefer Android Studio, Chucker, LeakCanary, Layout Inspector. |
| Android Studio App Inspection | ✅ | Official | Prefer for databases, network, layout, Compose, background tasks. |

```kotlin
val okHttp = OkHttpClient.Builder()
    .apply {
        if (BuildConfig.DEBUG) {
            addInterceptor(ChuckerInterceptor.Builder(context).build())
        }
    }
    .build()
```

⚠️ Debug tools often add activities, content providers, network interceptors, reflection, and databases. Guard them with debug-only dependencies and release variant checks.

---

## Accompanist migration map

**In one line:** 🔵 **Accompanist** was the Compose incubator; most widely used pieces graduated into AndroidX or became unnecessary.

| Accompanist module | Tag | Replacement | Why |
|---|---:|---|---|
| `accompanist-pager` | 🔵/🔴 | ✅ `androidx.compose.foundation.pager.HorizontalPager` / `VerticalPager` | Pager graduated to Compose Foundation. |
| `accompanist-navigation-animation` | 🔵/🔴 | ✅ Navigation Compose transition APIs / Nav3 transitions | Animated navigation moved into official navigation stack. |
| `accompanist-flowlayout` | 🔵/🔴 | ✅ `FlowRow` / `FlowColumn` in Compose Foundation/Layout | Flow layouts moved upstream. |
| `accompanist-systemuicontroller` | 🔵/🔴 | ✅ `enableEdgeToEdge()`, `WindowInsetsControllerCompat`, Compose insets | Edge-to-edge is now platform/AndroidX responsibility. |
| `accompanist-permissions` | 🟠/🔵 | ✅ `rememberLauncherForActivityResult` + platform APIs; sometimes still used for Compose ergonomics | Permissions are platform state, not pure Compose state. |
| `accompanist-placeholder` | 🟠 | Material/Compose placeholders or custom shimmer | Verify current Material support before keeping. |
| `accompanist-webview` | 🔵/🟠 | `AndroidView` with `WebView` wrapper or maintained fork | WebView is stateful and security-sensitive; keep wrapper small. |
| `accompanist-drawablepainter` | 🔵 | Compose resource/painter APIs | Mostly obsolete. |

🎯 **Rule:** if an Accompanist artifact appears in a new dependency review, ask: "Which official AndroidX API failed, and why?" If there is no concrete answer, reject it.

📚 References: Accompanist docs <https://google.github.io/accompanist/> · AndroidX Compose Foundation pager <https://developer.android.com/develop/ui/compose/layouts/pager> · edge-to-edge <https://developer.android.com/develop/ui/views/layout/edge-to-edge>

---

## Legacy and specialist libraries

### RxJava / RxAndroid

| Topic | Tag | Guidance |
|---|---:|---|
| RxJava | 🔵 | Still common in huge apps because operators, institutional knowledge, and old data layers are expensive to replace. |
| RxAndroid | 🔵 | Main-thread scheduler bridge for Android legacy stacks. |
| `kotlinx-coroutines-rx3` | ✅ | Use for interop while migrating. |

```kotlin
// Migration seam: keep Rx at the edge, expose Flow to new code.
fun NewsDao.observeNewsFlow(): Flow<List<News>> =
    observeNewsRx()
        .asFlow()
        .flowOn(Dispatchers.IO)
```

| Migration step | Why |
|---|---|
| Stop adding new Rx APIs. | Prevent the target from moving. |
| Convert repository outputs to Flow. | UI/ViewModel layers can modernize first. |
| Replace scheduler policy with coroutine dispatchers. | Structured concurrency makes cancellation visible. |
| Keep tested complex operators until understood. | A naive Flow rewrite can change backpressure/error semantics. |

### Arrow

| Library | Tag | Pays off when | Team-hostile when |
|---|---:|---|---|
| Arrow | 🟠 | Domain code benefits from explicit error types (`Either`, `Raise`), validation composition, optics in immutable models | Team is unfamiliar with FP vocabulary, stack traces become opaque, or APIs leak into simple UI code |

**Recommendation:** use ✅ Kotlin sealed interfaces/results first. Add 🟠 Arrow only where the domain complexity is real and training is budgeted.

---

## Retrofit and GraphQL add-ons

| Add-on | Tag | Use | Caveat |
|---|---:|---|---|
| OkHttp `logging-interceptor` | ✅ | Debug request/response logs | Redact `Authorization`, cookies, PII; disable body logs in release. |
| MockWebServer | ✅ | Deterministic HTTP tests | Prefer contract fixtures; test timeouts/errors, not just 200s. |
| `okhttp-tls` | ✅/🟠 | Test certificates and TLS config | Great for tests; production TLS should be boring. |
| `retrofit-mock` | 🟠 | Simple fake service behavior | Often replaced by fakes or MockWebServer. |
| Store5 / Dropbox Store | 🟠 | Offline cache orchestration around fetch/source-of-truth | Powerful but architectural; do not add for a single endpoint. |
| Apollo GraphQL | ✅/🟠 | GraphQL codegen, normalized cache, subscriptions | Adds schema/codegen/cache complexity; isolate behind repositories. |

### Apollo GraphQL properly

**In one line:** ✅/🟠 **Apollo GraphQL** is a schema-driven client that generates typed operations and can maintain a normalized client cache.

| Piece | Role | Production concern |
|---|---|---|
| Schema | Contract between app and GraphQL server | Schema drift must break CI, not users. |
| Operation files | Queries/mutations/subscriptions checked into source | Prefer operation allowlists/persisted queries for public APIs. |
| Codegen | Kotlin models/adapters | Generated code affects build time and public API leakage. |
| Normalized cache | Entity-based cache keyed by IDs | Requires stable IDs and clear invalidation. |
| Subscriptions | Realtime updates over WebSocket | Battery, lifecycle, reconnect storms. |

```kotlin
class ApolloArticleRepository(
    private val apolloClient: ApolloClient,
) : ArticleRepository {
    override suspend fun article(id: ArticleId): Article =
        apolloClient.query(ArticleQuery(id.value))
            .execute()
            .dataAssertNoErrors
            .article
            .toDomain()
}
```

🎯 Use ✅/🟠 Apollo GraphQL when the backend is GraphQL-first and schema governance is strong. Avoid it when REST endpoints are simple, cache invalidation is unclear, or the app would ship massive generated models for a small feature.

---

## Work-adjacent AndroidX

| Library | Tag | Problem solved | Recommendation |
|---|---:|---|---|
| `androidx.startup` | ✅/🟠 | Declarative app/component initialization | Use for library initialization; audit startup cost and disable unused initializers. |
| `ProfileInstaller` | ✅ | Installs baseline profiles from APK for faster startup/hot paths | Include with baseline profiles; verify with macrobenchmarks. |
| `androidx.tracing` | ✅ | `Trace.beginSection` wrappers for Perfetto/System Trace | Add around expensive app code and libraries. |
| `metrics-performance` / JankStats | ✅/🟠 | Frame jank attribution in production-ish sessions | Use to find jank clusters; Perfetto still explains root cause. |

```kotlin
trace("FeedRepository.refresh") {
    repository.refreshFromNetwork()
}
```

---

## UI extras

| Library/category | Tag | Use | Warning |
|---|---:|---|---|
| ConstraintLayout Compose | ✅/🟠 | Constraint-based Compose layouts | Prefer normal Compose layout first; add when constraints solve real complexity. |
| Compose Destinations | 🟠 | Codegen/type-safe Navigation 2 routes | Re-evaluate under Nav3; avoid locking into stale navigation abstractions. |
| Vico charts | 🟠 | Compose/View charts | Good option; benchmark large datasets. |
| MPAndroidChart | 🔵/🟠 | Legacy View charts | Mature but old; wrapping in Compose can be awkward. |
| Coil GIF/SVG | ✅ | Image format decoders | Add only required decoders; each decoder adds code paths. |
| Zoomable | 🟠 | Pinch/zoom images/content | Prefer maintained libs; gesture bugs are subtle. |
| Haze | 🟠/🧪 | Blur/haze visual effects in Compose | Expensive visuals; test low-end and accessibility contrast. |
| Balloon | 🟠 | Tooltips/popovers | Beware window/insets/focus/accessibility edge cases. |

⚠️ Single-maintainer UI libraries can be excellent, but UI dependencies age badly because they track Compose internals, insets, accessibility, and targetSdk behavior. Keep them local to design-system modules.

---

## Date time and permissions

| Area | Option | Tag | Recommendation |
|---|---|---:|---|
| Date/time | `java.time` + core library desugaring | ✅ | Default on Android; stable and interoperable. |
| Date/time | `kotlinx-datetime` | ✅/🟠 | Use in KMP shared code or when Kotlin-first APIs help. |
| Date/time | ThreeTenABP | 🔵 | Superseded by core library desugaring for most apps. |
| Permissions | Raw Activity Result APIs | ✅ | Default: explicit, lifecycle-aware. |
| Permissions | Accompanist permissions | 🟠/🔵 | Legacy Compose ergonomics; verify necessity. |
| Media picking | `ActivityResultContracts.PickVisualMedia` / Photo Picker | ✅ | Prefer: often removes storage permission entirely. |

```kotlin
val pickImage = rememberLauncherForActivityResult(
    ActivityResultContracts.PickVisualMedia(),
) { uri: Uri? ->
    if (uri != null) viewModel.attachImage(uri)
}

Button(onClick = {
    pickImage.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
}) {
    Text("Choose image")
}
```

---

## Supply-chain hygiene

**In one line:** treat dependencies as executable code from strangers, because that is what they are.

| Practice | Tag | What it prevents | How |
|---|---:|---|---|
| Version catalog | ✅ | Hidden versions and ad-hoc upgrades | Centralize in `libs.versions.toml`. |
| BOMs | ✅ | Incompatible artifact families | Use Compose/Firebase/OkHttp BOMs where offered. |
| Dependency verification | ✅ | Tampered artifacts | `./gradlew --write-verification-metadata sha256 help` then review metadata. |
| Lockfiles | ✅/🟠 | Unreviewed transitive upgrades | Use Gradle dependency locking where reproducibility matters. |
| dependency-guard | ✅ | Accidental dependency graph drift | Fail PRs on unexpected runtime dependency changes. |
| Vulnerability scanning | ✅ | Known CVEs | Use Dependabot/Renovate/Gradle Enterprise/SCA tools. |
| Transitive audits | ✅ | Old libraries pulled indirectly | `dependencyInsight` and CI reports. |
| Vendored forks | 🔺 | Abandoned critical dependency | Fork only with owner, patch policy, namespace, and exit plan. |

### What to do when a dependency is abandoned

| Step | Action |
|---|---|
| 1 | Freeze the version and document risk. |
| 2 | Search for official replacement or maintained fork. |
| 3 | Wrap the dependency behind an interface if not already wrapped. |
| 4 | Add regression tests around behavior you rely on. |
| 5 | Migrate feature by feature; do not big-bang unless security forces it. |
| 6 | Remove transitive keep rules/resources after deletion. |

---

## Starter stacks

| App type | Recommended stack | Avoid by default |
|---|---|---|
| Greenfield Compose app | ✅ Hilt or manual DI, ✅ Retrofit+OkHttp, ✅ kotlinx.serialization, ✅ Room, ✅ DataStore, ✅ Coil, ✅ Nav3, ✅ Coroutines/Flow, ✅ JUnit/Truth/Turbine/Robolectric/Roborazzi, ✅ dependency-guard | 🔵 RxJava, 🔵 Gson, 🔵 Picasso, 🔵 Accompanist pager/navigation-animation |
| Large legacy app | ✅ Keep Dagger/Hilt, ✅ wrap RxJava, ✅ migrate Gson/Moshi gradually, ✅ Glide for Views, ✅ Nav2 until migration, ✅ LeakCanary/Timber/Chucker debug | Big-bang rewrites, adding KMP UI before architecture boundaries |
| KMP app | ✅ Ktor, ✅ kotlinx.serialization, ✅ SQLDelight or Room KMP, ✅ DataStore KMP Preferences, ✅ Koin/kotlin-inject/manual DI, ✅ Coil 3, ✅ Okio, ✅ kotlinx-datetime | Android-only libraries in `commonMain`, reflection-heavy serialization |
| Library/SDK | ✅ Minimal deps, ✅ manual DI, ✅ OkHttp optional/abstracted, ✅ no app-wide singletons, ✅ strict binary compatibility, ✅ R8 consumer rules | Hilt in public API, UI debug tools, GPL deps, broad keep rules |

---

---

## Extended dependency review playbooks

The tables below are intentionally repetitive: senior dependency review is a checklist discipline, not a vibe. Each card connects the library to Android forces, observability, migration, and deletion strategy.

### ✅ Hilt — DI review card

**In one line:** ✅ **Hilt** is a di dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Default app DI. |
| Internal mechanism | Generated components, Android entry points, ViewModel/Worker integration. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Hilt helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Hilt to feature code. |
| Main caveat | Annotation processing cost and component scope mistakes. |
| Delete strategy | Keep Hilt behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Hilt makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Dagger — DI review card

**In one line:** ✅ **Dagger** is a di dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Large precise graphs and libraries. |
| Internal mechanism | Compile-time graph, factories, providers, members injectors. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Dagger helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Dagger to feature code. |
| Main caveat | Verbose modules and hard graph errors. |
| Delete strategy | Keep Dagger behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Dagger makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🟠 Koin — DI review card

**In one line:** 🟠 **Koin** is a di dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Small/KMP teams with graph smoke tests. |
| Internal mechanism | Runtime registry and DSL modules. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Koin helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Koin to feature code. |
| Main caveat | Runtime failures and startup cost if unchecked. |
| Delete strategy | Keep Koin behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Koin makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🧪 kotlin-inject — DI review card

**In one line:** 🧪 **kotlin-inject** is a di dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Pilot in isolated KMP modules. |
| Internal mechanism | Compile-time constructor graph for Kotlin/KMP. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether kotlin-inject helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing kotlin-inject to feature code. |
| Main caveat | Younger tooling and ecosystem. |
| Delete strategy | Keep kotlin-inject behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that kotlin-inject makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Retrofit — Networking review card

**In one line:** ✅ **Retrofit** is a networking dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Default REST client. |
| Internal mechanism | Dynamic proxy adapts annotated interfaces to OkHttp calls. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Retrofit helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Retrofit to feature code. |
| Main caveat | Annotation/API leakage and converter mismatch. |
| Delete strategy | Keep Retrofit behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Retrofit makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ OkHttp — Networking review card

**In one line:** ✅ **OkHttp** is a networking dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Transport for most HTTP. |
| Internal mechanism | Connection pool, interceptors, dispatcher, TLS, cache. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether OkHttp helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing OkHttp to feature code. |
| Main caveat | Bad interceptors leak secrets or block threads. |
| Delete strategy | Keep OkHttp behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that OkHttp makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🟠 Ktor Client — Networking review card

**In one line:** 🟠 **Ktor Client** is a networking dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | KMP shared clients. |
| Internal mechanism | Multiplatform engines and plugin pipeline. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Ktor Client helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Ktor Client to feature code. |
| Main caveat | Plugin ordering and engine differences. |
| Delete strategy | Keep Ktor Client behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Ktor Client makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ kotlinx.serialization — Serialization review card

**In one line:** ✅ **kotlinx.serialization** is a serialization dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Default Kotlin/KMP serialization. |
| Internal mechanism | Compiler plugin emits serializers and descriptors. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether kotlinx.serialization helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing kotlinx.serialization to feature code. |
| Main caveat | Schema changes need compatibility policy. |
| Delete strategy | Keep kotlinx.serialization behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that kotlinx.serialization makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Moshi — Serialization review card

**In one line:** ✅ **Moshi** is a serialization dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Android REST stacks. |
| Internal mechanism | Adapters with Kotlin codegen and Retrofit converter. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Moshi helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Moshi to feature code. |
| Main caveat | Android/JVM-centric. |
| Delete strategy | Keep Moshi behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Moshi makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🔵 Gson — Serialization review card

**In one line:** 🔵 **Gson** is a serialization dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Legacy only. |
| Internal mechanism | Reflection-based JSON adapter. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Gson helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Gson to feature code. |
| Main caveat | Kotlin defaults/nullability and R8 reflection pain. |
| Delete strategy | Keep Gson behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Gson makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Coil — Images review card

**In one line:** ✅ **Coil** is a images dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Default Compose image loader. |
| Internal mechanism | Kotlin image pipeline, caches, Compose integration. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Coil helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Coil to feature code. |
| Main caveat | Decoder choices add code and memory. |
| Delete strategy | Keep Coil behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Coil makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Glide — Images review card

**In one line:** ✅ **Glide** is a images dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Legacy View-heavy apps. |
| Internal mechanism | Aggressive cache/pool pipeline for View apps. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Glide helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Glide to feature code. |
| Main caveat | Annotation processor and larger surface. |
| Delete strategy | Keep Glide behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Glide makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🔵 Picasso — Images review card

**In one line:** 🔵 **Picasso** is a images dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Do not start new apps. |
| Internal mechanism | Simple historical image loader. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Picasso helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Picasso to feature code. |
| Main caveat | Less modern Compose/Kotlin momentum. |
| Delete strategy | Keep Picasso behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Picasso makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🔵 Fresco — Images review card

**In one line:** 🔵 **Fresco** is a images dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Inherited/specific pipeline needs. |
| Internal mechanism | Custom image pipeline with advanced memory behavior. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Fresco helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Fresco to feature code. |
| Main caveat | Heavy and niche. |
| Delete strategy | Keep Fresco behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Fresco makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Room — Persistence review card

**In one line:** ✅ **Room** is a persistence dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Default Android database. |
| Internal mechanism | Generated DAO impls, invalidation tracker, migrations. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Room helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Room to feature code. |
| Main caveat | Migration/schema discipline. |
| Delete strategy | Keep Room behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Room makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ DataStore — Persistence review card

**In one line:** ✅ **DataStore** is a persistence dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Default settings storage. |
| Internal mechanism | Coroutine-backed single-writer data storage. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether DataStore helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing DataStore to feature code. |
| Main caveat | Not relational; migrations matter. |
| Delete strategy | Keep DataStore behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that DataStore makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🟠 SQLDelight — Persistence review card

**In one line:** 🟠 **SQLDelight** is a persistence dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Strong KMP persistence choice. |
| Internal mechanism | SQL compiler generates typed APIs across targets. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether SQLDelight helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing SQLDelight to feature code. |
| Main caveat | SQL and schema ownership required. |
| Delete strategy | Keep SQLDelight behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that SQLDelight makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🔵/🔴 Realm / Atlas Device SDK — Persistence review card

**In one line:** 🔵/🔴 **Realm / Atlas Device SDK** is a persistence dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Avoid new sync-dependent use. |
| Internal mechanism | Object database and historical sync story. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Realm / Atlas Device SDK helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Realm / Atlas Device SDK to feature code. |
| Main caveat | Atlas Device SDK/Sync deprecation risk. |
| Delete strategy | Keep Realm / Atlas Device SDK behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Realm / Atlas Device SDK makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Nav3 — Navigation review card

**In one line:** ✅ **Nav3** is a navigation dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Default new Compose navigation. |
| Internal mechanism | Typed back stack and modern Compose navigation direction. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Nav3 helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Nav3 to feature code. |
| Main caveat | Newer ecosystem. |
| Delete strategy | Keep Nav3 behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Nav3 makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🔵 Nav2 — Navigation review card

**In one line:** 🔵 **Nav2** is a navigation dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Maintain then migrate. |
| Internal mechanism | Mature Compose/Fragment navigation. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Nav2 helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Nav2 to feature code. |
| Main caveat | Legacy in this guide baseline. |
| Delete strategy | Keep Nav2 behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Nav2 makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🟠 Voyager — Navigation review card

**In one line:** 🟠 **Voyager** is a navigation dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Consider for shared UI. |
| Internal mechanism | Third-party screen stack with KMP interest. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Voyager helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Voyager to feature code. |
| Main caveat | AndroidX lifecycle differences. |
| Delete strategy | Keep Voyager behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Voyager makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🟠 Decompose — Navigation review card

**In one line:** 🟠 **Decompose** is a navigation dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Use when embracing KMP architecture. |
| Internal mechanism | Component tree/navigation for KMP. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Decompose helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Decompose to feature code. |
| Main caveat | Different architecture model. |
| Delete strategy | Keep Decompose behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Decompose makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Coroutines/Flow — Async review card

**In one line:** ✅ **Coroutines/Flow** is a async dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Default async model. |
| Internal mechanism | Continuation state machines and cold streams. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Coroutines/Flow helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Coroutines/Flow to feature code. |
| Main caveat | Cancellation/backpressure semantics must be known. |
| Delete strategy | Keep Coroutines/Flow behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Coroutines/Flow makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🔵 RxJava/RxAndroid — Async review card

**In one line:** 🔵 **RxJava/RxAndroid** is a async dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Legacy; bridge to Flow. |
| Internal mechanism | Observable streams, schedulers, operators. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether RxJava/RxAndroid helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing RxJava/RxAndroid to feature code. |
| Main caveat | Disposal leaks and migration cost. |
| Delete strategy | Keep RxJava/RxAndroid behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that RxJava/RxAndroid makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Chucker — Debugging review card

**In one line:** ✅ **Chucker** is a debugging dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | DebugImplementation only. |
| Internal mechanism | Debug interceptor and UI for HTTP traffic. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Chucker helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Chucker to feature code. |
| Main caveat | PII and release leakage risk. |
| Delete strategy | Keep Chucker behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Chucker makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🔴 Stetho — Debugging review card

**In one line:** 🔴 **Stetho** is a debugging dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Remove/avoid. |
| Internal mechanism | Chrome DevTools bridge. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Stetho helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Stetho to feature code. |
| Main caveat | Archived/read-only. |
| Delete strategy | Keep Stetho behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Stetho makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🟠/🔵 Flipper — Debugging review card

**In one line:** 🟠/🔵 **Flipper** is a debugging dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Verify before adopting. |
| Internal mechanism | Plugin-based mobile debugger. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Flipper helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Flipper to feature code. |
| Main caveat | Maintenance/plugin status varies. |
| Delete strategy | Keep Flipper behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Flipper makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅/🟠 Apollo GraphQL — GraphQL review card

**In one line:** ✅/🟠 **Apollo GraphQL** is a graphql dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | GraphQL-first backends. |
| Internal mechanism | Schema/codegen/normalized cache/subscriptions. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Apollo GraphQL helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Apollo GraphQL to feature code. |
| Main caveat | Cache invalidation and build codegen. |
| Delete strategy | Keep Apollo GraphQL behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Apollo GraphQL makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🟠 Store5 — Caching review card

**In one line:** 🟠 **Store5** is a caching dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Serious offline caches. |
| Internal mechanism | Fetch/source-of-truth orchestration. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Store5 helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Store5 to feature code. |
| Main caveat | Architectural dependency. |
| Delete strategy | Keep Store5 behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Store5 makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### 🟠 Arrow — Functional Kotlin review card

**In one line:** 🟠 **Arrow** is a functional kotlin dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Complex domain modules. |
| Internal mechanism | Typed errors and functional abstractions. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Arrow helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Arrow to feature code. |
| Main caveat | Team learning curve. |
| Delete strategy | Keep Arrow behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Arrow makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ Lottie — UI animation review card

**In one line:** ✅ **Lottie** is a ui animation dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Bounded brand moments. |
| Internal mechanism | Vector animation renderer from JSON. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether Lottie helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing Lottie to feature code. |
| Main caveat | Large animations jank/allocate. |
| Delete strategy | Keep Lottie behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that Lottie makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

### ✅ LeakCanary — Memory review card

**In one line:** ✅ **LeakCanary** is a memory dependency whose adoption should be justified by a concrete platform gap, not habit.

| Lens | Review |
|---|---|
| Problem solved | Keep in debug builds. |
| Internal mechanism | Heap analysis for retained objects. |
| Android force | Fragmentation, memory pressure, and the frame deadline determine whether LeakCanary helps or hurts at scale. |
| Binary impact | Measure release AAB/APK size, method count, native libraries, resources, and broad R8 keep rules before merging. |
| Transitive risk | Run `dependencyInsight`; verify it does not drag stale Kotlin, OkHttp, protobuf, Guava, or native artifacts. |
| Testability | Require fakes, adapters, debug toggles, or deterministic fixtures before exposing LeakCanary to feature code. |
| Main caveat | Debug-only and can be noisy. |
| Delete strategy | Keep LeakCanary behind one module boundary and forbid direct imports from UI feature modules unless it is a UI library. |

| ✅ Use when | ❌ Avoid when |
|---|---|
| The official AndroidX/platform option clearly loses for your use case. | The only argument is popularity or old team preference. |
| You can write a failing regression test that LeakCanary makes pass. | The dependency becomes visible in public SDK APIs or every feature module. |
| Release notes show active support for the guide baseline. | It has no maintainer response to Android/Kotlin/AGP breakages. |

| 🔍 Observe | Command/tool |
|---|---|
| Dependency path | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Size | Android Studio APK Analyzer / Play Console app size report |
| Runtime behavior | Perfetto, logcat, StrictMode, app-specific metrics |
| Shrinker behavior | AGP R8 config analyzer and mapping/usage reports |

---

## Category migration and audit recipes

Use this section as the practical PR-review companion to the comparison tables. The goal is not to memorize winners; it is to make each migration measurable, reversible, and observable.

### DI migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current DI pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the DI problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Networking migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Networking pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Networking problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Serialization migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Serialization pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Serialization problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Images migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Images pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Images problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Persistence migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Persistence pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Persistence problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Navigation migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Navigation pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Navigation problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Async migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Async pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Async problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Testing migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Testing pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Testing problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Build quality migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Build quality pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Build quality problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Camera migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Camera pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Camera problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Media migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Media pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Media problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Debugging migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Debugging pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Debugging problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### GraphQL migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current GraphQL pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the GraphQL problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### UI extras migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current UI extras pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the UI extras problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Date time migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Date time pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Date time problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Permissions migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Permissions pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Permissions problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

### Supply chain migration recipe

| Step | Action | Evidence |
|---|---|---|
| 1 | Name the current Supply chain pain: correctness, performance, maintenance, platform gap, or hiring cost. | One issue/design doc with examples, not a generic preference. |
| 2 | Put the old API behind a boundary before changing implementation. | Feature modules depend on your interface, not the candidate library. |
| 3 | Add characterization tests around existing behavior. | Tests fail if serialization, cache, threading, lifecycle, or error semantics change. |
| 4 | Prototype the new dependency in one vertical slice. | Small PR with measured binary/build/runtime impact. |
| 5 | Compare release-mode behavior on a low-end device. | APK Analyzer, Perfetto, macrobenchmark, logcat, or relevant test report. |
| 6 | Review R8 and transitive dependencies. | `dependencyInsight`, dependency-guard diff, and R8 config report attached to PR. |
| 7 | Decide rollback and deletion path. | Owner and date for removing old dependency or stopping rollout. |

| Question | If yes | If no |
|---|---|---|
| Does AndroidX/platform solve the Supply chain problem? | Prefer AndroidX/platform and stop. | Continue evaluation. |
| Is the new library active on the current Android/Kotlin baseline? | Continue. | Reject or vendor only with explicit owner. |
| Can release builds shrink unused code? | Continue. | Require keep-rule review or alternative. |
| Can tests run without real services/devices where possible? | Continue. | Add fakes/harness first. |
| Can the app delete it later? | Acceptable risk. | Treat as architectural commitment. |

## 🏗️ Deeper internals and precise definitions

Library decisions only make sense if the vocabulary and machinery are precise.

| Term | Precise definition | Informal gloss | Senior-level consequence |
|---|---|---|---|
| **Binary compatibility** | Existing compiled callers can link against a new artifact without recompilation errors or missing JVM descriptors. | "Old compiled code still runs." | Kotlin default arguments, inline functions, value classes, and moved methods can break binaries while source still looks fine. |
| **Source compatibility** | Existing source recompiles against the new API. | "The code still builds." | App modules often hide binary breaks because everything recompiles together; SDKs cannot assume that. |
| **Backpressure** | A producer/consumer protocol for what happens when producers emit faster than consumers process. | "What do we do with too many events/frames?" | CameraX frames, Flow buffers, Rx streams, OkHttp dispatch queues, and ExoPlayer buffers all fail differently. |
| **Idempotence** | Repeating the same operation with the same input has the same durable effect as one execution. | "Safe to retry." | Network writes, downloads, cache refreshes, migrations, and WorkManager jobs need idempotent boundaries. |
| **Thread-safe** | Concurrent calls cannot corrupt invariants. | "Safe from many threads." | Not the same as reentrant or atomic. |
| **Reentrant** | Code can be entered again before the previous invocation returns without corrupting state. | "Safe if callbacks call back in." | Interceptors, listeners, DI providers, and player callbacks can be reentered by app code. |
| **Atomic** | An operation is indivisible with respect to observers. | "All or nothing." | A thread-safe cache can still expose non-atomic read-modify-write races. |
| **Memory leak** | An object that should be unreachable remains strongly reachable from a GC root. | "Something keeps it alive forever." | Different from retention and allocation churn. |
| **Retention** | An object is held longer than ideal but may be released later. | "Late cleanup." | Image caches and media buffers intentionally retain memory; leaks are incorrect retention. |
| **Churn** | High allocation/free rate without necessarily retaining objects. | "GC pressure." | Lottie, JSON parsing, YUV conversion, and image decoding can jank through churn without leaking. |
| **ANR** | A system timeout for input, broadcast, service, or provider responsiveness. | "The OS reports not responding." | Different from jank or a frozen frame. |
| **Jank** | A missed frame deadline causing uneven motion/input. | "Dropped/late frame." | Camera preview, media, and UI effects can jank without crashing. |
| **Frozen frame** | A very long frame visible as a stall. | "Screen hung briefly." | Diagnose with Perfetto/JankStats, not only Crashlytics. |

### OkHttp / Retrofit call path, end to end

1. Retrofit builds a JVM dynamic proxy for the service interface.
2. The invocation handler looks up a cached `ServiceMethod` parsed from annotations.
3. A request factory converts method arguments into an OkHttp `Request`.
4. A `CallAdapter` chooses the outward shape: `Call<T>`, `suspend`, Rx, or another abstraction.
5. A converter such as kotlinx.serialization, Moshi, or Gson maps bytes to DTOs.
6. OkHttp creates a `RealCall`; `Dispatcher` enforces concurrency limits.
7. `RealInterceptorChain` runs application interceptors, retry/follow-up, bridge, cache, connect, network interceptors, and call-server logic.
8. `ConnectionPool` reuses sockets when route/TLS settings allow it; otherwise DNS, route selection, TLS, and connect occur.
9. Response bytes flow back through the same chain and Retrofit converts the response at the boundary.

```mermaid
flowchart LR
    Proxy[Retrofit service proxy] --> Method[ServiceMethod]
    Method --> Request[OkHttp Request]
    Request --> Call[RealCall]
    Call --> Chain[RealInterceptorChain]
    Chain --> Pool[ConnectionPool]
    Pool --> Network[Server]
    Network --> Converter[Converter.Factory]
    Converter --> Repository[Repository boundary]
```

### CameraX call path, end to end

1. `ProcessCameraProvider.getInstance(context)` initializes the process camera graph.
2. `Preview`, `ImageCapture`, `ImageAnalysis`, and `VideoCapture` declare surface, resolution, rotation, and stream needs.
3. `bindToLifecycle(owner, selector, useCases...)` resolves a camera, validates stream combinations, and attaches lifecycle observers.
4. CameraX configures Camera2 sessions and surfaces while applying device-quirk compatibility code.
5. `Preview` streams to `PreviewView` or `CameraXViewfinder`.
6. `ImageAnalysis` delivers pooled `ImageProxy` frames to your analyzer executor.
7. Every path must call `ImageProxy.close()`; otherwise the bounded producer queue stalls and preview appears frozen.
8. Rotation metadata travels with frames; many ML APIs need the metadata rather than a pre-rotated bitmap.

### Media3 / ExoPlayer playback path, end to end

1. `ExoPlayerImpl` receives `setMediaItem()` / `prepare()` and posts playback work to its internal playback thread.
2. `MediaSource.Factory` creates a source from URI, MIME hints, clipping, DRM, ads, and stream type.
3. The source exposes a `Timeline` and `MediaPeriod`s; DASH/HLS loaders fetch manifests and segments.
4. `TrackSelector` chooses audio/video/text tracks from renderer capabilities, language, viewport, and bitrate constraints.
5. `LoadControl` decides when enough media is buffered to start/resume.
6. Renderers feed decoded samples to platform codecs and surfaces.
7. `AnalyticsListener` receives load, format, dropped-frame, rebuffer, and error events.

### DI generated-code shape

```java
// Approximate Dagger/Hilt generated shape, not exact output.
final class UserRepository_Factory implements Provider<UserRepository> {
  private final Provider<UserDao> daoProvider;
  private final Provider<Api> apiProvider;

  @Override public UserRepository get() {
    return new UserRepository(daoProvider.get(), apiProvider.get());
  }
}
```

Hilt and Dagger move graph failures toward build time by generating provider factories and component wiring. Koin chooses a different trade-off: less generated code, more runtime lookup responsibility.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| OkHttp interceptor chain | [**Chain of Responsibility**](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) ✅ | Each handler can act, short-circuit, or delegate with `chain.proceed()`. | Handler = `Interceptor`; context/next = `RealInterceptorChain`; message = `Request`; result = `Response`; owner = `OkHttpClient`/`RealCall`. |
| Retrofit converters | [**Strategy**](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Serialization behavior is selected by installed `Converter.Factory` instances. | Strategy = converter; context = `ServiceMethod`; input/output = body/DTO; owner = `Retrofit`. |
| Retrofit service proxy | [**Proxy**](../android-design-patterns/04-structural-patterns.md#proxy) ✅ | The service interface implementation is a dynamic proxy that forwards to invocation handling. | Subject = service interface; proxy = JVM proxy; real work = `ServiceMethod` + OkHttp `Call`; client = repository. |
| Dagger/Hilt providers | [**Abstract Factory**](../android-design-patterns/03-creational-patterns.md#abstract-factory) 🟡 | Generated factories create graph objects, though the app does not manually subclass factory methods. | Factory = generated `*_Factory`; product = dependency; graph owner = component; consumer = injected class. |
| Hilt graph | [**Dependency Injection**](../android-design-patterns/06-architectural-patterns.md#dependency-injection) ✅ | Construction is moved to generated components; dependencies flow into consumers. | Container = component; provider = module/factory; consumer = `@AndroidEntryPoint` or constructor-injected class. |
| CameraX use cases | [**Facade**](../android-design-patterns/04-structural-patterns.md#facade) ✅ | `Preview`, `ImageCapture`, and `ImageAnalysis` hide Camera2 session complexity. | Facade = use case; subsystem = Camera2 device/session/request; client = camera screen. |
| CameraX analyzer | [**Strategy**](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | App supplies interchangeable frame-analysis behavior. | Strategy = `Analyzer`; context = `ImageAnalysis`; input = `ImageProxy`; owner = lifecycle camera binding. |
| CameraX lifecycle binding | [**Observer**](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | CameraX observes lifecycle state and starts/stops resources; it is lifecycle-specific observer wiring. | Subject = `Lifecycle`; observer = CameraX binding; resource = camera session; owner = `LifecycleOwner`. |
| Media3 `MediaSource.Factory` | [**Factory**](../android-design-patterns/03-creational-patterns.md#factory-method) ✅ | A factory creates concrete media sources from a `MediaItem`. | Creator = `MediaSource.Factory`; product = DASH/HLS/progressive source; client = player. |
| Media3 `TrackSelector` | [**Strategy**](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Track-selection algorithm is replaceable/configurable. | Strategy = `TrackSelector`; context = player engine; inputs = track groups + renderer capabilities. |
| Media3 listeners | [**Observer**](../android-design-patterns/05-behavioral-patterns.md#observer) ✅ | Player events are pushed to registered listeners. | Subject = `Player`; observer = `Player.Listener`/`AnalyticsListener`; event = playback/load/error callback. |
| `RecyclerView.Adapter` naming note | **not** GoF Adapter despite the name ✅ | It primarily creates/binds view holders from data, not adapts one interface to another. | Closer to Factory + data source: factory = `onCreateViewHolder`; binder = `onBindViewHolder`; product = `ViewHolder`. |
| `BitmapFactory` naming note | Static factory, **not** Factory Method ✅ | Static decode functions create `Bitmap`s; there is no polymorphic creator method. | Creator = static method; product = `Bitmap`; no subclass participant. |

```mermaid
classDiagram
    class OkHttpClient { interceptors }
    class RealCall { getResponseWithInterceptorChain() }
    class RealInterceptorChain { proceed(Request) }
    class Interceptor { intercept(Chain) }
    OkHttpClient --> RealCall : creates
    RealCall --> RealInterceptorChain : owns per call
    RealInterceptorChain --> Interceptor : invokes in order
```

---

## 🎤 Senior-level questions

**Q:** Why is OkHttp's interceptor model Chain of Responsibility rather than just callbacks?

**A:** A callback is usually notified around an event; an OkHttp interceptor controls forward progress by deciding whether to call `chain.proceed()`. `RealInterceptorChain` holds the index and call context, so each `Interceptor` can replace the request, short-circuit with a response, retry, or delegate. That is canonical Chain of Responsibility because ordered handlers control delegation. The caveat is that application and network interceptors run at different layers, so using the wrong one can duplicate headers, leak secrets, or mis-measure retries.

**Q:** Why did Retrofit choose interface annotations and adapters instead of a hand-written client object?

**A:** Retrofit separates API declaration from execution: annotations become `ServiceMethod`, arguments become `Request`, and `CallAdapter`/`Converter` plug in async and serialization behavior. This gives compact clients and excellent MockWebServer testing. The trade-off is a mini-language in annotations and errors that may appear at service creation or first call. Senior teams isolate Retrofit behind data sources so transport semantics do not leak into UI or domain modules.

**Q:** A release build crashes on JSON parsing after enabling R8. Diagnose it.

**A:** First identify whether the serializer is reflection-based or generated. Gson and reflective Moshi need metadata preserved; R8 may rename or strip members unless keep rules or generated adapters are used. kotlinx.serialization and Moshi codegen are more shrinker-friendly because generated serializers reference fields directly, though polymorphism still needs explicit registration. Check consumer rules, mapping, and whether the exception is adapter lookup, missing class, or malformed schema.

**Q:** Camera preview freezes after a few seconds with no crash. What do you inspect?

**A:** For CameraX `ImageAnalysis`, the classic cause is not closing every `ImageProxy`. The camera pipeline uses a bounded producer queue; retained frames stop delivery and preview appears frozen. Inspect analyzer `try/finally`, exception paths, async ML callbacks, and backpressure strategy. Confirm with CameraX logs, Perfetto thread traces, and counters around analyzer latency and `close()`.

**Q:** Why can CameraX still fail use-case combinations if it is a compatibility library?

**A:** CameraX normalizes device quirks but cannot exceed hardware stream limits. Each camera hardware level supports only certain surface counts, resolutions, and formats. `Preview + ImageCapture + ImageAnalysis + VideoCapture` can exceed bandwidth or session constraints. A senior design degrades features deliberately, binds the minimum use cases, and tests low-end devices.

**Q:** A Media3 app has high startup latency after adding offline cache. Where do you look?

**A:** Startup latency can come from manifest fetch, cache index initialization, DRM license acquisition, track selection, or `LoadControl` thresholds. `SimpleCache` should usually be a singleton per directory because duplicate instances or large indexes can block startup. Add `AnalyticsListener` events for load timing, state changes, dropped frames, and rebuffer, then correlate with CDN logs. Larger buffers improve smoothness but delay first frame.

**Q:** Why is Realm / Atlas Device SDK a risky new-app default in 2026?

**A:** The risk is architectural, not only API taste: Atlas Device SDK/Sync deprecation changed the maintenance and sync story. Local-only Realm may still work, but sync-dependent product architecture would rely on a deprecated or community-maintained path. Persistence libraries are hard to delete because schema, migrations, threading, and models entangle with domain code. Prefer Room/DataStore/SQLDelight unless Realm is already isolated and entrenched.

**Q:** A team wants Arrow everywhere for `Either`. How do you decide?

**A:** Arrow pays off when the domain has rich typed errors, validation composition, or optics over immutable models. It also changes API vocabulary and call-site style through `Either`, `Raise`, and functional operators. The trade-off is team comprehension, debugging, and API leakage into simple UI code. Start with one domain module and avoid exposing Arrow from public SDK APIs unless the SDK is explicitly FP-oriented.

**Q:** Why must debug tools be dependency-scoped carefully?

**A:** Chucker, LeakCanary, Flipper-like tools can add interceptors, providers, activities, databases, reflection, and retained-object tracking. If they leak into release, they can expose PII, increase attack surface, add method count, or change timing. Use `debugImplementation`, build guards, and dependency-guard checks. Performance conclusions should come from release builds because debug tools perturb runtime behavior.

**Q:** A source-compatible dependency update breaks a published SDK consumer at runtime. Explain.

**A:** Source compatibility means code recompiles; binary compatibility means already-compiled callers can link to the new artifact. Kotlin can change JVM descriptors via default arguments, inline functions, value classes, visibility changes, and moved methods while source looks similar. Published SDKs need binary compatibility validation and should avoid exposing unstable third-party types. App modules that recompile together often hide this class of failure.

---

## ✅ Best practices checklist

- Prefer platform/AndroidX before third-party libraries.
- Put every library behind a boundary unless it is intentionally part of your public architecture.
- Check release cadence after every Android/Kotlin/AGP baseline change.
- Audit transitive dependencies before merging a new library.
- Measure APK/AAB size and method impact for runtime dependencies.
- Review consumer R8 rules; reject broad unexplained keep rules.
- Avoid GPL/AGPL runtime dependencies in closed-source apps unless legal explicitly approves.
- Use Photo Picker instead of storage permissions when media selection is enough.
- Use CameraX for custom camera UX, but close every `ImageProxy`.
- Use Media3 ExoPlayer for serious playback; do not build streaming on `MediaPlayer`.
- Treat Accompanist as legacy unless a current module has no AndroidX replacement.
- Keep Chucker, LeakCanary, and similar tools debug-only.
- Migrate RxJava through interop seams; do not rewrite complex streams blindly.
- Use dependency verification, lockfiles, or dependency-guard for reproducible supply chains.
- Document an owner and deletion plan for every nontrivial dependency.
- Do not adopt single-maintainer UI libraries across the whole app without a wrapper.
- Test camera, media, and UI libraries on low-end physical devices.
- Run dependency analysis regularly to remove unused libraries.
- Keep library version claims tied to release notes, not blog posts.
- Ask "Can I delete this in a year?" before adding it.

**Next:** [22 · Kotlin Multiplatform, Form Factors & On-Device AI →](22-kmp-and-beyond.md)

