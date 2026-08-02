# 22 · Kotlin Multiplatform, Form Factors & On-Device AI

> The next Android app is not just a phone app: it shares logic with iOS, adapts to tablets and foldables, surfaces in widgets and cars, and increasingly runs ML locally.

**In this chapter:**
[Kotlin Multiplatform](#kotlin-multiplatform) ·
[KMP libraries](#kmp-libraries) ·
[Compose Multiplatform](#compose-multiplatform) ·
[Adoption strategy](#adoption-strategy) ·
[Alternatives](#alternatives) ·
[Large screens foldables and tablets](#large-screens-foldables-and-tablets) ·
[Wear OS](#wear-os) ·
[Android TV](#android-tv) ·
[Android Auto and Automotive OS](#android-auto-and-automotive-os) ·
[Android XR](#android-xr) ·
[ChromeOS and desktop Android](#chromeos-and-desktop-android) ·
[Widgets Glance shortcuts and live surfaces](#widgets-glance-shortcuts-and-live-surfaces) ·
[On-device AI and ML](#on-device-ai-and-ml)

---

## Kotlin Multiplatform

**In one line:** ✅ **Kotlin Multiplatform (KMP)** shares business logic across targets; it is not magic "write once, run anywhere" UI or platform behavior.

### The problem it solves

| Before KMP | Pain |
|---|---|
| Android and iOS duplicate networking, validation, date handling, and business rules | Bugs diverge by platform. |
| Backend contracts are mapped twice | Schema drift is found late. |
| Domain algorithms are reimplemented in Swift/Kotlin/JS | Testing effort doubles. |
| Shared libraries are rewritten per platform | Product velocity drops. |

KMP's best promise is **one tested domain/data layer** consumed by native UIs. Its risky promise is "share everything" before the team and tooling are ready.

### How it works internally

Kotlin code is compiled by different backends:

| Target | Backend | Output | Notes |
|---|---|---|---|
| Android/JVM | JVM backend | `.class`/DEX via AGP | Same Kotlin semantics as Android code. |
| iOS/macOS/watchOS | Kotlin/Native via LLVM | Native framework / XCFramework | Exports Objective-C headers; Swift interop improving. |
| JS | Kotlin/JS | JavaScript | Useful for web logic, not Android. |
| Wasm | Kotlin/Wasm | Wasm module | 🧪 Evolving; promising for web/shared UI experiments. |

```mermaid
flowchart TD
    commonMain[commonMain<br/>Pure Kotlin contracts and shared code]
    commonTest[commonTest]
    androidMain[androidMain<br/>JVM/Android actuals]
    nativeMain[nativeMain<br/>shared native actuals]
    appleMain[appleMain<br/>Darwin/Apple shared code]
    iosMain[iosMain]
    iosArm64[iosArm64Main]
    iosSim[iosSimulatorArm64Main]
    jvmMain[jvmMain]
    jsMain[jsMain]
    wasmMain[wasmMain]
    commonMain --> androidMain
    commonMain --> nativeMain
    nativeMain --> appleMain
    appleMain --> iosMain
    iosMain --> iosArm64
    iosMain --> iosSim
    commonMain --> jvmMain
    commonMain --> jsMain
    commonMain --> wasmMain
    commonTest --> androidMain
```

### Source sets and the default hierarchy template

| Source set | Contains | Should not contain |
|---|---|---|
| `commonMain` | Pure Kotlin, coroutines, serialization, domain models, interfaces | Android `Context`, UIKit, files without abstraction |
| `androidMain` | Android actual implementations, Room Android config, DataStore path | iOS assumptions |
| `iosMain` | Darwin/iOS actuals, Keychain wrappers, platform networking hooks | Android lifecycle classes |
| `jvmMain` | Desktop/server JVM logic | Android-only APIs unless target is Android |
| `commonTest` | Shared domain tests | Tests depending on emulator/UIKit |

### `expect` / `actual`

**In one line:** `expect` declares a platform requirement in shared code; `actual` supplies the implementation per target.

```kotlin
// commonMain
expect class SecureRandomProvider() {
    fun nextBytes(size: Int): ByteArray
}

// androidMain — java.security.SecureRandom is guaranteed on every JVM/Android target
// and is backed by /dev/urandom on modern Android. This is why you don't need the iOS path here.
actual class SecureRandomProvider actual constructor() {
    actual fun nextBytes(size: Int): ByteArray = ByteArray(size).also {
        java.security.SecureRandom().nextBytes(it)
    }
}

// iosMain — java.security.SecureRandom does not exist on Kotlin/Native. Darwin's
// arc4random_buf() fills memory with cryptographically secure random bytes, requires
// no seeding, and is the correct OS-provided primitive here.
import kotlinx.cinterop.addressOf
import kotlinx.cinterop.convert
import kotlinx.cinterop.usePinned
import platform.posix.arc4random_buf

actual class SecureRandomProvider actual constructor() {
    actual fun nextBytes(size: Int): ByteArray =
        ByteArray(size).also { bytes ->
            bytes.usePinned { pinned ->
                arc4random_buf(pinned.addressOf(0), size.convert())
            }
        }
}
```

| Construct | Tag | Use |
|---|---:|---|
| `expect fun` / `actual fun` | ✅ | Small platform hooks. |
| `expect class` / `actual class` | ✅/🟠 | Platform-shaped abstractions; can become rigid. |
| `actual typealias` | ✅ | Map common type to platform type when semantics match. |
| Interfaces + DI | ✅ | Often more testable than expect classes. |
| Newer actual rules | ✅/🟠 | Kotlin has relaxed/changed actual matching over time; verify current compiler docs. |

🧠 **Misconception:** "KMP removes platform code." Actually it makes platform code explicit and smaller. You still need actuals for files, clocks, crypto, settings, permissions, and UI integration.

### Dispatchers and concurrency

| Topic | Android/JVM | Kotlin/Native/iOS | Guidance |
|---|---|---|---|
| `Dispatchers.Main` | Android main Looper via coroutines-android | Main queue when configured by native target/libraries | Do not assume it exists in every test target. |
| Thread pools | JVM executors | Native worker/runtime implementation | Avoid shared mutable global state. |
| Cancellation | Cooperative | Cooperative | Same concept; platform callbacks must be bridged carefully. |
| Flow | Mature Android integration | Works in shared code; Swift consumption needs wrappers | Expose Swift-friendly APIs if iOS team dislikes Flow types. |

### Kotlin/Native memory management

| Era | Tag | Model | Why old model hurt |
|---|---:|---|---|
| Old freezing model | 🔵 | Mutable objects crossing workers had to be frozen; mutation after freeze crashed | Surprising runtime failures, awkward architecture, hard Swift interop. |
| New memory manager | ✅ | More JVM-like shared object model with GC improvements | Makes shared mutable designs possible, but data races are still bugs. |

⚠️ New memory management does not make concurrency free. It removes the old freezing tax; it does not replace structured concurrency, immutability, or synchronization.

### Interop with iOS

| Mechanism | Tag | Use | Caveat |
|---|---:|---|---|
| Objective-C export | ✅ | Default KMP framework interop consumed by Swift | Names can be Kotlin-ish; generics/errors need shaping. |
| `@ObjCName` | ✅/🟠 | Improve exported names | Do not litter domain code only for cosmetics. |
| XCFramework | ✅ | Distribute binaries for device/simulator | CI and symbol/debug management matter. |
| CocoaPods integration | ✅/🟠 | Common in legacy iOS projects | Pods may be less loved in modern iOS teams. |
| Swift Package Manager | ✅/🟠 | Native iOS dependency workflow | Verify Kotlin Gradle plugin support and team setup. |
| Swift export | 🧪/🟠 | Cleaner Swift-facing APIs | Treat as evolving; verify current Kotlin docs before committing. |

### Gradle setup shape

```kotlin
plugins {
    kotlin("multiplatform")
    kotlin("plugin.serialization")
    id("com.android.library")
}

kotlin {
    androidTarget()
    iosArm64()
    iosSimulatorArm64()

    sourceSets {
        commonMain.dependencies {
            implementation(libs.kotlinx.coroutines.core)
            implementation(libs.kotlinx.serialization.json)
            implementation(libs.ktor.client.core)
        }
        androidMain.dependencies {
            implementation(libs.ktor.client.okhttp)
        }
        iosMain.dependencies {
            implementation(libs.ktor.client.darwin)
        }
    }
}
```

### ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| `expect class` is tested only once in `commonTest` | You must also add `androidTest`/`iosTest` suites that exercise actual implementations; the common test cannot call platform APIs. |
| Kotlin/Native exceptions vanish into `NSError` | A Kotlin `IllegalStateException` thrown in `iosMain` becomes an opaque `NSError` or crash in Swift unless you wrap the boundary with `runCatching` and convert to a typed result. |
| `Dispatchers.Main` is absent in `commonTest` | `Dispatchers.Main` requires the `kotlinx-coroutines-test` main dispatcher injection; omitting `Dispatchers.setMain` in common tests causes failures or hangs. |
| iOS ABI changes break XCFramework consumers silently | Changing `expect class` signatures re-generates ObjC headers; if the iOS app links the old XCFramework it compiles but crashes at runtime. |
| KSP2/KAPT in `commonMain` can fail for some plugins | Plugins that assume JVM-only annotation processing break when applied to KMP modules; check each plugin's KMP support matrix. |

### 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "KMP removes platform code." | Platform code becomes explicit and smaller — `actual` implementations still handle files, crypto, permissions, settings, sensors, and UI integration. |
| "KMP and Compose Multiplatform are the same thing." | KMP is a compiler and source-set mechanism for sharing any Kotlin code across targets. Compose Multiplatform is a UI library that builds on KMP. You can use KMP without sharing UI. |
| "The new memory manager makes Kotlin/Native thread-safe." | The new memory manager removes the freezing requirement. Data races, deadlocks, and unstructured coroutines are still possible and still bugs. |
| "Sharing logic is free." | Each additional target multiplies compile time. `iosArm64` + `iosSimulatorArm64` + `androidTarget` can triple clean build time for a non-trivial module. |

### ✅❌ Pros & cons

| ✅ Pros | Cost |
|---|---|
| One tested domain layer for Android and iOS | Initial investment: 2–4 sprints to restructure modules |
| Bugs fixed once diverge less across platforms | Requires iOS team to accept and consume Kotlin frameworks |
| Enables backend-inspired domain testing on common logic | Build time grows proportionally with target count |
| `kotlinx.serialization` + `kotlinx-datetime` stabilise shared models | Library ecosystem coverage still uneven for some domains |

| ❌ Cons | Cost |
|---|---|
| Kotlin/Native compile + link is slow | Often 3–5× slower than JVM compilation per module |
| Swift interop ergonomics require design | `suspend`, `Flow`, sealed classes, generics all need wrapping |
| IDE indexing across targets can be slow | IntelliJ/Android Studio KMP support has improved but varies |
| Debugging Kotlin frames in Xcode is limited | Stack traces, exception names, and variable inspection degrade |

### 🎯 When to use / avoid

| Use ✅ KMP when | Use alternative instead when |
|---|---|
| Android + iOS duplicate complex domain logic (validation, transforms, business rules) | Shared code would only be trivial JSON field names |
| iOS engineers agree to consume Kotlin frameworks | iOS team has no bandwidth or buy-in |
| You start with `:shared:domain` before `:shared:ui` | You want to rewrite both apps at once in a big bang |
| CI already handles multi-target builds or team can invest | Build times are already a crisis and no tooling owner |
| Key libraries have `commonMain` artifacts | Critical SDKs publish JVM/Android-only artifacts |

📚 References: KMP docs <https://kotlinlang.org/docs/multiplatform.html> · expect/actual <https://kotlinlang.org/docs/multiplatform-expect-actual.html> · hierarchy <https://kotlinlang.org/docs/multiplatform-hierarchy.html> · native memory manager <https://kotlinlang.org/docs/native-memory-manager.html>

---

## KMP libraries

| Library | Tag | KMP role | Recommendation |
|---|---:|---|---|
| Ktor Client | ✅ | HTTP in `commonMain` with platform engines | Default KMP networking when shared client code matters. |
| kotlinx.serialization | ✅ | Shared JSON/protobuf-ish models | Default serialization. |
| kotlinx-coroutines | ✅ | Shared async primitives | Default, but design Swift-facing wrappers. |
| kotlinx-datetime | ✅ | Shared instants/local dates/time zones | Prefer over `java.time` in common code. |
| SQLDelight | ✅/🟠 | SQL-first shared database | Strong when you want explicit SQL and KMP today. |
| Room KMP | ✅/🟠 | AndroidX relational persistence for KMP direction | Room 3.x is Kotlin-first/KMP; verify current artifacts and migration path. |
| DataStore KMP | ✅/🟠 | Shared Preferences-style storage | Preferences KMP support is the safe claim; protobuf support must be verified. |
| Koin | 🟠 | KMP-friendly DI/service location | Use with discipline and startup tests. |
| kotlin-inject | 🧪 | Compile-time DI for KMP | Promising; verify tooling. |
| Coil 3 | ✅/🟠 | KMP image loading including Compose Multiplatform | Good for shared UI; check target maturity. |
| Okio | ✅ | Multiplatform I/O primitives | Excellent low-level dependency. |
| Multiplatform Settings | 🟠 | Key/value settings across platforms | Useful; compare with DataStore KMP. |
| Firebase KMP wrappers | 🟠/🧪 | Shared Firebase access via community wrappers | Official Firebase is platform-first; wrappers add maintenance risk. |

### ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| No `commonMain` artifact = expect/actual wrapper tax | Libraries that ship JVM-only require a thin interface in `commonMain` plus per-platform actuals; this wrapper debt accumulates if not audited before adoption. |
| Version catalogs for KMP require all-targets BOMs | Some library families (e.g., Ktor) publish separate artifacts per platform engine; missing engine dependencies cause `ClassNotFoundException` at iOS runtime or linkage failures. |
| `Room KMP` 🟠 migration status changes per AGP version | Room 3.x KMP direction is documented but migration guides and artifact names have changed; check the exact `androidx.room:room-ktx` / `room-runtime` KMP artifact status against your AGP before committing. |

### 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Add a KMP library and it works in `commonMain`." | Only if it publishes a `commonMain`/`commonJvm`/all-targets artifact. JVM-only libraries silently disappear from non-JVM targets. |
| "Koin is safe because it's just a service locator." | Runtime resolution errors in Koin aren't caught at compile time; a missing definition crashes at startup on whichever target you forgot to configure. |

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Ktor + kotlinx.serialization = one HTTP+JSON client for all targets | Must choose platform engine per target (OkHttp/Darwin/CIO); wrong choice causes missing `actual` linker errors |
| SQLDelight generates typesafe SQL for every platform | You own SQL schema migration; Room's auto-migration helpers don't exist |
| `kotlinx-datetime` removes `java.time` assumptions | API surface is smaller than `java.time`; some operations need wrapping |
| Koin 3.x supports KMP with minor configuration | No compile-time graph verification; graph errors surface at runtime on first screen load |

### 🎯 When to use / avoid

| Use in `commonMain` when | Keep in `androidMain` / platform instead when |
|---|---|
| Library publishes a verified `commonMain` artifact | Library is JVM/Android-only and wrapping it costs more than the benefit |
| Ktor instead of Retrofit for shared HTTP | Retrofit's interface-annotation model is JVM annotation-processor–based |
| `kotlinx-datetime` for shared date logic | `java.time` when the code is Android-only and the team knows it |
| SQLDelight for shared persistent queries | Room KMP when AndroidX migration tooling and SQLite convenience matter more |

🎯 Prefer libraries that are boring in `commonMain`: no reflection, no Android `Context`, no hidden global dispatchers.

---

## Compose Multiplatform

**In one line:** ✅/🟠 **Compose Multiplatform** shares declarative UI across targets, but shared UI is a product and team decision, not just a technical switch.

| Target | Tag | Status guidance | Honest caveat |
|---|---:|---|---|
| Android | ✅ | Jetpack Compose is canonical Android UI. | Android-specific APIs still matter. |
| Desktop | ✅ | Compose Multiplatform Desktop is mature for tools/internal apps. | Native desktop conventions require work. |
| iOS | ✅/🟠 | JetBrains declared iOS stable around Compose Multiplatform 1.8; usable in production with verification. | iOS team buy-in, accessibility, text input, navigation, and platform feel decide success. |
| Web/Wasm | 🧪 | Evolving quickly. | Do not bet core product UX without current validation. |
| XR/other | 🧪 | Separate Android XR Compose stack exists. | Different interaction model. |

### What can be shared

| Layer | Share? | Notes |
|---|---:|---|
| Domain models/use cases | ✅ | Best first layer. |
| Networking/serialization | ✅ | Ktor + kotlinx.serialization common. |
| Persistence | ✅/🟠 | SQLDelight/Room KMP/DataStore KMP depending on needs. |
| ViewModels/state holders | 🟠 | Possible; lifecycle and Swift interop need design. |
| Design tokens | ✅ | Colors, spacing, typography concepts share well. |
| Screens | 🟠 | Works when product accepts common UX. |
| Navigation | 🟠/🧪 | Nav3 multiplatform status must be verified against AndroidX releases; Decompose/Voyager are common alternatives. |
| Platform permissions/camera/maps/payments | ❌/🟠 | Expect platform-specific UI and APIs. |

### Resources

Compose Multiplatform has its own resource story. Do not assume Android `R.drawable` or XML resources exist in common UI. Shared resources are useful for icons/strings, but localization, accessibility, and platform conventions still need native review.

### Verdict

| Strategy | Tag | Use when | Avoid when |
|---|---:|---|---|
| Shared logic only | ✅ | Most product teams, native UI quality matters | You require identical UI and have KMP UI expertise. |
| Shared UI for selected flows | 🟠 | Internal tools, settings, onboarding, simple screens | Heavy platform integration, complex accessibility. |
| Shared UI for whole app | 🟠/🧪 | Team is Kotlin-heavy and product accepts common UI | iOS team rejects tooling or app requires pixel-perfect native patterns. |

### ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| iOS "stable ~1.8 with caveats" means caveats matter | Text input IME behavior, accessibility tree, native navigation gestures, and platform modal sheets still differ. Test on real device, not only Simulator. |
| Compose Multiplatform resources are not `R.drawable` | Shared icons/strings live in `composeResources/` under a dedicated API; Android `stringResource(R.string.*)` does not exist in `commonMain`. |
| `ViewModel` sharing requires lifecycle library for each target | The `lifecycle-viewmodel` KMP artifact exists, but Compose Multiplatform navigation lifetime and back stack semantics differ per platform. |
| Skia rendering on iOS is not Core Animation | CMP renders through Skia (not UIKit/Core Animation), so platform-specific animations, blur effects, and some SwiftUI interop patterns are unavailable in shared UI. |

### 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Compose Multiplatform iOS stable means production-ready for any app." | JetBrains declared iOS stable for the renderer and core APIs. Accessibility, text input edge cases, system font rendering, and platform conventions still require platform-specific work. |
| "We share Compose UI so we need zero Swift." | iOS integration (entry point, navigation from native, permission dialogs, push notifications, app lifecycle) is always Swift/UIKit/SwiftUI. |

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| One Compose UI codebase for Android + Desktop | iOS team must adopt Kotlin toolchain; not all iOS developers accept this |
| Design tokens and component library live once | Platform affordances (bottom sheets, nav bars, typography) need platform-specific overrides |
| Shared state/ViewModel avoids duplicated logic | Compose Multiplatform testing on iOS requires Kotlin/Native test runner |
| Desktop is strong for internal tools | Web/Wasm is evolving; do not rely on it for production without current validation |

### 🎯 When to use / avoid

| Use Compose Multiplatform when | Use native UI per platform when |
|---|---|
| Team is Kotlin-heavy and iOS buy-in is secured | iOS team prefers SwiftUI and own the entire UI layer |
| Internal tools, admin apps, or settings flows where pixel-perfect platform feel is secondary | App requires deep platform integration (CarPlay, Spotlight, Share Sheet) |
| Design system is custom and already Compose-based | App targets accessibility-critical workflows where CMP accessibility maturity isn't verified |

📚 References: Compose Multiplatform <https://www.jetbrains.com/compose-multiplatform/> · Kotlin Compose Multiplatform <https://kotlinlang.org/compose-multiplatform/>

---

## Adoption strategy

### ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| Starting KMP mid-project doubles incremental build time before it stabilises | See the "What actually breaks" table above: `iosArm64` + `iosSimulatorArm64` each run a full LLVM compile pipeline. |
| CocoaPods and SPM are both partial stories | CocoaPods has broad iOS project support but adds pod workflow. SPM is modern Apple-native but KMP publishing pipelines are younger. Neither works "out of the box" without team investment. |
| `gradleKotlinDsl` type-safe accessors break in multi-target KMP modules | `iosMain.dependencies {}` shorthand requires Kotlin Gradle plugin version alignment; older plugin versions need the string-based access form. |
| CI must build every declared target | A KMP module that declares `iosArm64()` but only runs `./gradlew build` on a Linux agent will not link the iOS binary and will not catch `actual` mismatches. |

### 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "KMP adoption is reversible any time." | Reversing shared-module adoption requires un-sharing APIs that both Android and iOS teams already depend on; the exit cost grows with adoption surface. |
| "Sharing validation logic alone has low risk." | Validation that uses `kotlinx-datetime`, platform-specific formatting, or locale-aware string manipulation needs careful `actual` design or the shared output diverges across platforms. |

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Phased approach: start domain, add networking, add UI optionally | Each phase requires iOS team synchronisation |
| SPM module distribution is increasingly well-supported | XCFramework CI automation (sign, version, distribute) adds maintenance |
| Small shared modules can be adopted per-team | If module boundaries are wrong, shared code accumulates platform conditionals |

### 🎯 When to adopt / avoid KMP

| Adopt KMP when | Avoid KMP when |
|---|---|
| Android and iOS duplicate complex domain logic. | The only shared code would be thin API calls. |
| You can start with data/domain modules. | You want to rewrite both apps at once. |
| iOS engineers agree to consume Kotlin frameworks. | iOS team has no bandwidth or buy-in. |
| CI can build/test multiple targets. | Build times are already a crisis and no one owns tooling. |
| Libraries you need exist for common code. | Critical SDKs are platform-only and central to the product. |

### Module structure

| Module | Contents |
|---|---|
| `:shared:core` | Result types, clocks, dispatchers, logging interfaces. |
| `:shared:network` | Ktor client, serializers, API DTOs. |
| `:shared:database` | SQLDelight/Room KMP/DataStore setup. |
| `:shared:domain` | Use cases, validation, policies. |
| `:android:app` | Android UI, DI, permissions, WorkManager. |
| iOS app | Swift/SwiftUI/UIKit UI consuming KMP framework. |

### iOS integration choices

| Integration | Tag | Pros | Cons |
|---|---:|---|---|
| CocoaPods | ✅/🟠 | Familiar in many older iOS apps | Adds pod workflow and generated project complexity. |
| SPM | ✅/🟠 | Modern Apple dependency flow | KMP publishing/setup details must be verified. |
| XCFramework | ✅ | Explicit binary artifact | CI must build/sign/package correctly. |

### Honest costs

| Cost | Why it appears | Mitigation |
|---|---|---|
| Build time | More targets, native compilation | Cache, split modules, avoid huge common modules. |
| Tooling maturity | IDE indexing/debugging across platforms | Keep boundaries simple; invest in CI. |
| iOS debugging | Kotlin stack traces and memory ownership are unfamiliar | Provide Swift-friendly APIs and docs. |
| Library gaps | Some SDKs are platform-only | Keep platform facades thin. |
| Architecture pressure | Bad shared abstractions hurt both apps | Start with stable domain concepts. |

### What actually breaks when you adopt KMP mid-project

These are not theoretical risks. Each has a concrete mechanism and a concrete fix.

| What breaks | Mechanism | Fix |
|---|---|---|
| **Gradle build time doubles or worse** | Every KMP module compiles for JVM + Kotlin/Native (LLVM IR, then native object files for each ABI). A single `:shared:domain` module that formerly took 4s now takes 12–20s on first run because `iosArm64` and `iosSimulatorArm64` each run their own compile+link pipeline. | Split the shared graph into small modules. Enable `kotlin.incremental.native=true`. Cache Kotlin/Native artefacts in CI. Keep `commonMain` free of heavy compiler-plugin dependencies like `kotlinx.serialization` until needed. |
| **XCFramework integration breaks CocoaPods on the iOS team's machine** | `./gradlew assembleXCFramework` generates a fat `.xcframework` that must be added to the Xcode project. If the iOS developer runs Xcode before the Kotlin build finishes, Xcode links against a stale binary. SPM-published KMP requires a separate publishing pipeline. | Automate the build in CI, commit a known-good XCFramework to a binary repo, and give iOS engineers a `make ios-framework` script. Use `embedAndSignAppleFrameworkForXcode` for local development. |
| **Debugging Kotlin code from Xcode is opaque** | LLVM symbolication maps Kotlin/Native frames to IR names. The Swift/Kotlin boundary uses ObjC interop, so a Kotlin exception wraps inside a Swift `NSError` or crashes with an unhelpful SIGABRT. | Add `kotlin.native.debugInfoVersion=2` for better DWARF. Expose a `runCatching`-wrapped interface so Swift callers get `Result<T, E>` instead of Kotlin exceptions. Log Kotlin crash details before re-throwing through the boundary. |
| **Library you depend on has no `commonMain` artifact** | A library compiled as `implementation("com.example:sdk:1.0")` only publishes a JVM artifact. `commonMain` cannot import it; `androidMain` can, but now you need an `expect`/`actual` wrapper for a class you didn't want to wrap. | Audit dependencies before starting. For platform-only SDKs, create a thin interface in `commonMain` and implement it per platform. Keep the interface small so the wrapper is easy to delete if a KMP artifact ships later. |
| **`Flow` from shared code hangs in Swift** | Swift consumers see `Flow<T>` as `kotlinx.coroutines.flow.Flow` with no native async abstraction. Collecting it requires bridging to async/await or a callback wrapper. Apps that collect it on the Main thread without proper scope management can deadlock. | Expose `suspend` functions and simple domain objects rather than raw `Flow` wherever the Swift API surface is public. Use `StateFlow` with a `CoroutineScope` that is explicitly cancelled when the iOS ViewModel is dealloc'd. |

---

## Alternatives

| Approach | Tag | Team skills | Performance | UI fidelity | Hiring | Long-term risk |
|---|---:|---|---|---|---|---|
| Native Android + native iOS | ✅ | Kotlin + Swift | Best | Best | Easy | Duplicate logic/cost. |
| KMP shared logic | ✅/🟠 | Kotlin plus Swift consumption | Native UI performance | Native UI | Good Android, iOS buy-in needed | Tooling/build complexity. |
| Compose Multiplatform UI | 🟠 | Kotlin-heavy | Good, target-dependent | Shared UI may feel less native | Smaller pool | UI/tooling maturity risk. |
| Flutter | 🟠 | Dart/Flutter | Good | Consistent custom UI | Large pool | Engine/platform integration and app size. |
| React Native | 🟠 | JS/TS + native bridge | Good when optimized | Native-ish components | Large pool | Bridge/new-architecture churn, dependency quality. |
| Web/PWA | 🟠 | Web | Variable | Browser-like | Large pool | Platform capability gaps. |

### ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| Flutter's Dart is not optional if the engine is used | App size grows by the Flutter engine (~10–15 MB compressed); you cannot tree-shake the engine out of an APK that includes Flutter. |
| React Native "new architecture" is not universal yet | Libraries must opt into the JSI/Fabric model; mixing old-arch and new-arch bridges in one app can cause subtle rendering and threading bugs. |
| Flutter/RN platform channels still require native code | Device camera, Bluetooth, audio routing, push notifications, and other platform capabilities need native implementations behind the channel. |

### 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Flutter gives identical UI on Android and iOS." | Flutter renders its own widget set through Skia/Impeller, so it looks consistent but differs from both Android Material and iOS Human Interface Guidelines. Platform conventions must be explicitly coded. |
| "React Native is just a web app in a shell." | RN compiles JavaScript through a JS engine and bridges to native components; it is not a WebView. Performance, threading, and touch behavior are closer to native than a web hybrid. |

### ✅❌ Pros & cons

| Option | ✅ Pros | ❌ Cons |
|---|---|---|
| Native Android + native iOS | Best performance and platform fidelity | Duplicated domain logic; two teams |
| KMP shared logic | Native UI quality; proven KMP data layer | Build complexity; iOS team investment |
| Flutter | One UI codebase; large community | Engine APK overhead; Dart skill requirement |
| React Native | Web developer on-ramp; large ecosystem | Bridge complexity; perf varies |

### 🎯 When to use / avoid

| Use alternative when | Stick with native Android/KMP when |
|---|---|
| Team has strong Dart/JS experience and no Kotlin | Team is Kotlin-first and iOS is a secondary target |
| Budget forces truly one mobile team | Product quality requires platform-native affordances |
| Internal tools where performance isn't paramount | App needs deep OS integration (Widgets, CarPlay, Shortcuts) |

**In one line:** ✅ Adaptive UI is no longer optional: API 36 large-screen orientation and resize behavior makes phone-only assumptions visible.

### The problem it solves

Users run Android apps on tablets, foldables, ChromeOS, desktop windows, split screen, and external displays. Locking portrait or stretching a phone UI wastes space and now may be ignored on large screens for targetSdk 36+ behavior.

### Core APIs

| API | Tag | Job |
|---|---:|---|
| Window size classes | ✅ | Coarse layout decisions: compact/medium/expanded. |
| `WindowMetricsCalculator` | ✅ | Actual window bounds, not physical display. |
| `WindowInfoTracker` | ✅ | Foldable posture/display feature stream. |
| `FoldingFeature` | ✅ | Hinge, separating fold, half-opened/table-top posture. |
| Activity embedding / `SplitController` | ✅/🟠 | Two-pane experiences for legacy multi-activity apps. |
| `resizeableActivity` | 🔵/✅ | Historical manifest switch; large-screen behavior is increasingly enforced. |

### Adaptive design table

| Scenario | Layout response | Input response |
|---|---|---|
| Tablet landscape | list-detail / supporting pane | Keyboard shortcuts, hover, right-click where relevant |
| Book foldable | Avoid hinge; two panes around separating fold | Preserve state across posture changes |
| Table-top posture | Preview/content on one half, controls on other | Camera/media controls adapt |
| Split screen | Recompute from current window, not device type | Do not assume full width/height |
| ChromeOS window | Resizable, min sizes, drag/drop | Mouse, trackpad, keyboard, stylus |

```kotlin
val windowSizeClass = currentWindowAdaptiveInfo().windowSizeClass
when {
    windowSizeClass.windowWidthSizeClass == WindowWidthSizeClass.EXPANDED -> ExpandedFeed()
    windowSizeClass.windowWidthSizeClass == WindowWidthSizeClass.MEDIUM -> ListDetailFeed()
    else -> CompactFeed()
}
```

### Foldable posture walkthrough with `WindowInfoTracker` / `FoldingFeature`

`WindowInfoTracker` emits a `Flow<WindowLayoutInfo>` that includes `displayFeatures` — the set of physical features (hinges, folds) in the current window. `FoldingFeature` is the concrete type for a fold or hinge, carrying `state` (FLAT vs HALF_OPENED) and `isSeparating` (whether the hinge splits the window into two non-overlapping areas).

```kotlin
// Collect posture in a Composable:
val windowLayoutInfo by WindowInfoTracker
    .getOrCreate(LocalContext.current)
    .windowLayoutInfo(LocalContext.current as Activity)
    .collectAsStateWithLifecycle(initialValue = null)

val foldingFeature = windowLayoutInfo
    ?.displayFeatures
    ?.filterIsInstance<FoldingFeature>()
    ?.firstOrNull()

// Posture enum derived from the feature:
val posture = when {
    foldingFeature?.isTableTopPosture == true -> Posture.TableTop   // half-opened on table
    foldingFeature?.isSeparating == true      -> Posture.BookMode   // hinge splits window
    else                                      -> Posture.Normal
}
```

```kotlin
// FoldingFeature extension properties (standard pattern from Jetpack samples):
val FoldingFeature.isTableTopPosture: Boolean
    get() = state == FoldingFeature.State.HALF_OPENED &&
            orientation == FoldingFeature.Orientation.HORIZONTAL

val FoldingFeature.isBookPosture: Boolean
    get() = state == FoldingFeature.State.HALF_OPENED &&
            orientation == FoldingFeature.Orientation.VERTICAL
```

```kotlin
// Use the posture to drive layout. Never use device brand or screen size to detect folds.
@Composable
fun CameraScreen(posture: Posture) {
    when (posture) {
        Posture.TableTop -> {
            // Table-top: preview fills upper half, controls fill lower half.
            // FoldingFeature.bounds gives the fold rect; use it to avoid hinge overlap.
            Column(modifier = Modifier.fillMaxSize()) {
                CameraPreview(modifier = Modifier.weight(1f))
                CameraControls(modifier = Modifier.weight(1f))
            }
        }
        Posture.BookMode -> {
            // Book: two panes side-by-side around the separating fold.
            Row(modifier = Modifier.fillMaxSize()) {
                SubjectPane(modifier = Modifier.weight(1f))
                DetailPane(modifier = Modifier.weight(1f))
            }
        }
        Posture.Normal -> SinglePaneLayout()
    }
}
```

**Key constraint:** `FoldingFeature.bounds` gives the fold rectangle in window coordinates. Overlay composables that need to avoid the hinge (e.g., camera viewfinders, video players) should use `Modifier.windowInsetsPadding` or constrain their bounds outside `foldingFeature.bounds` to prevent rendering over a physical crease.

| Capability | Why it matters | Test |
|---|---|---|
| Drag-and-drop | Tablets/ChromeOS users expect cross-app workflows | Drag image/text into and out of app. |
| Keyboard shortcuts | Desktop-style productivity | Hardware keyboard and shortcut helper. |
| Mouse/trackpad | Hover/focus/scroll precision | ChromeOS emulator/device. |
| Stylus | Notes/drawing/signatures | Palm rejection and latency. |
| Multi-window | Android may resize anytime | Split screen, freeform, fold posture. |

### ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| `currentWindowAdaptiveInfo()` reads the current window, not the physical device | If the user is in split-screen, the window is half-screen wide; layout decisions based on `WindowWidthSizeClass.EXPANDED` can be wrong if code reads display size instead. |
| Posture changes do not restart the Activity by default | Fold/unfold does not trigger `onCreate`; if your UI state is rebuilt on recomposition it may reset. Save state in `ViewModel` and restore from `SavedStateHandle`. |
| `FoldingFeature.bounds` is relative to the window, not the display | When the app is in multi-window mode, the fold origin shifts; overlays that try to avoid the hinge using display-relative coordinates mis-position. |
| `resizeableActivity=false` stops working under targetSdk 36 on large screens | The platform increasingly ignores orientation and resize locks for large-screen form factors; designing with constraints is the only durable fix. |
| Drag-and-drop clipboard content may require READ_MEDIA permissions | Apps receiving dragged content from other apps must declare and handle the right content permissions or silently get null. |

### 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Tablet support means running the phone layout on a larger screen." | Adaptive design means a different layout at medium/expanded widths, not a scaled-up phone UI. A stretched single column on a 12-inch tablet is a large-screen failure. |
| "Checking `isTablet()` by screen diagonal is the right approach." | Window size classes from `WindowSizeClass` are the correct unit. The same physical device can be compact (half-split) or expanded (full screen) in the same session. |

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Window size classes are coarse and easy to test | Three-pane layouts on very large displays need extra breakpoint work |
| `WindowInfoTracker` provides a reliable posture Flow | Real foldable testing requires physical devices; emulators are good but not perfect |
| Activity embedding lets legacy multi-Activity apps adapt without full rewrite | Embedding rules configuration is XML-based and can conflict with dynamic deep links |

### 🎯 When to use / avoid

| Use adaptive layout APIs when | Use alternative approach when |
|---|---|
| App targets tablets, foldables, or ChromeOS distribution | App is exclusively a phone-only kiosk or single-device deployment |
| You are updating to targetSdk 36 | You are in a freeze window and large-screen issues are minor |
| Feature needs posture-aware camera/media layout | Feature is unrelated to display configuration |

📚 Cross-link: [05 · Compose UI, Performance & Adaptive Design](05-compose-ui-performance-and-adaptive.md). References: adaptive quality <https://developer.android.com/docs/quality-guidelines/adaptive-app-quality> · orientation/resizability <https://developer.android.com/develop/adaptive-apps/guides/app-orientation-aspect-ratio-resizability> · WindowManager <https://developer.android.com/jetpack/androidx/releases/window>

---

## Wear OS

**In one line:** ✅ Wear OS apps are glanceable, battery-constrained companions, not tiny phone apps.

| Constraint | Design consequence |
|---|---|
| Tiny screen | One task per screen, large touch targets. |
| Battery | Avoid long networking, GPS, animations. |
| Ambient mode | Low-color, burn-in-aware passive UI. |
| Connectivity | Assume phone/cloud may be absent. |
| Sensors | Use Health Services APIs instead of raw polling when possible. |

| API/library | Tag | Use |
|---|---:|---|
| Compose for Wear OS | ✅ | Wear-specific composables and Material. |
| Tiles | ✅ | Glanceable surfaces outside app. |
| Complications | ✅ | Watch face data slots. |
| Health Services | ✅ | Exercise/sensor data with platform mediation. |
| Data Layer API | ✅/🟠 | Phone-watch sync messages/assets | Handle delays and disconnection. |

### ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| Wear OS apps that read raw sensors drain battery fast | Health Services API mediates sensor access and applies batching; direct sensor polling can prevent the watch entering low-power mode. |
| Tiles are not composables — they use a separate Tiles API | A Wear OS Tile is defined using `TileService` and a `Tile`/`Layout` object model, not a `@Composable`; Tiles Tooling helps but do not confuse them with Compose for Wear OS. |
| Data Layer API messages can be delayed or dropped | The Data Layer API is best-effort and latency is variable; design for messages arriving late or out of order. |
| Ambient display updates have strict rate limits | `WatchFaceService` and ambient tiles have very restricted update rates; calling UI updates too frequently keeps the screen active and drains battery. |

### 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Compose for Wear OS is the same as phone Compose." | It is a separate dependency with Wear-specific Material components (`ScalingLazyColumn`, `Chip`, `CompactButton`). Standard Compose UI components often lack round-screen and crown input support. |
| "A Wear OS companion app is optional." | For apps that rely on phone data (e.g., contacts, messages, media library), the companion app manages sync; watch-only standalone apps skip it but must handle offline gracefully. |

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Health Services API manages sensor batching and power | API surface is Wear-specific; knowledge transfer from phone Compose is partial |
| Compose for Wear OS gives declarative Tiles and app UI | Wear components (ScrollableColumn, ScalingLazyColumn) differ from phone counterparts |
| Tiles surface content without launching the app | Tile update latency is not real-time; not suitable for second-by-second data |

### 🎯 When to use / avoid

| Build Wear OS surface when | Skip or defer when |
|---|---|
| App has a health, fitness, notification, or quick-access workflow that benefits from the wrist | App is content-heavy (long articles, complex media) with no glanceable component |
| Existing phone data can be synced or the watch can work standalone | Product team has no capacity for separate Wear design and QA |

---

## Android TV

**In one line:** ✅ TV apps are media-first, 10-foot, D-pad-driven experiences where focus management is the hard part.

| Area | Tag | Guidance |
|---|---:|---|
| Leanback | 🔵/✅ | Legacy canonical TV UI toolkit; maintain old apps. |
| Compose for TV | ✅/🟠 | Modern direction; verify component maturity. |
| D-pad focus | ✅ | Design explicit focus order, restoration, and previews. |
| Overscan/safe areas | ✅ | Keep critical UI away from edges. |
| Media playback | ✅ | Use Media3 ExoPlayer. |
| Recommendations channels | ✅/🟠 | Surface content on launcher where appropriate. |

⚠️ Touch assumptions break TV. Every card, dialog, navigation rail, and playback control must be reachable and understandable by focus alone.

---

## Android Auto and Automotive OS

**In one line:** ✅ Android Auto and Android Automotive OS are car environments governed by distraction rules, not general-purpose app canvases.

| Platform | Tag | What it is | App model |
|---|---:|---|---|
| Android Auto | ✅ | Phone-projected experience on car head unit | Car App Library templates, phone app runs logic. |
| Android Automotive OS (AAOS) | ✅ | Android runs natively in vehicle | Native automotive app, OEM/Play constraints. |
| Car App Library | ✅ | Template-based UI | Navigation, media, messaging, POI categories with strict limits. |

| Constraint | Why |
|---|---|
| Templates only | Driver distraction and certification. |
| Limited text/input | Safety. |
| Background/session correctness | Car controls and voice actions. |
| Media integration | Use Media3/session-compatible playback. |

📚 References: Android for Cars <https://developer.android.com/training/cars> · Car App Library <https://developer.android.com/training/cars/apps>

---

## Android XR

**In one line:** 🧪/🟠 **Android XR** brings Android apps into spatial environments; most phone apps can appear as panels, but great XR requires spatial design.

| Piece | Tag | Status guidance |
|---|---:|---|
| Android XR SDK | 🧪/🟠 | Public, evolving; verify current preview/stable channel. |
| Jetpack XR / SceneCore | 🧪/🟠 | Spatial scene APIs. |
| Compose for XR | 🧪/🟠 | Compose-style UI for spatial surfaces; check current release notes. |
| ARCore for Jetpack XR | 🧪/🟠 | Perception/spatial capabilities. |
| Existing Android apps as panels | ✅/🟠 | Baseline compatibility direction. |

| Spatial concept | Android mental model shift |
|---|---|
| Panels | Activities/windows become surfaces in 3D space. |
| Depth | Z position, scale, comfort matter. |
| Gaze/gesture/controller | Input is not touch-first. |
| Environment | App may coexist with real world and other panels. |

🎯 Do not "XR-wash" a phone UI. Start with 2D panel compatibility, then add spatial value only when it improves the task.

📚 References: Android XR <https://developer.android.com/xr> · AndroidX XR releases <https://developer.android.com/jetpack/androidx/releases/xr>

---

## ChromeOS and desktop Android

**In one line:** ✅ Desktop Android means resizable windows, keyboard/mouse, file/drag workflows, and users who expect productivity affordances.

| Requirement | Why | Test |
|---|---|---|
| Resizable windows | ChromeOS/freeform users resize constantly | Drag corners, split screen. |
| Keyboard shortcuts | Productivity expectation | Hardware keyboard. |
| Mouse/trackpad hover | Pointer precision | Hover states and scroll wheels. |
| File integration | Desktop workflows | Storage Access Framework, drag/drop. |
| Multiple instances/windows | Advanced workflows | Launch/restore tasks carefully. |

🧠 **Misconception:** "Tablet support equals ChromeOS support." ChromeOS adds desktop input, window management, and sometimes x86/device-specific behavior.

---

## Widgets Glance shortcuts and live surfaces

**In one line:** ✅ Widgets are remote, constrained UI rendered by another process; Glance makes authoring nicer but does not remove RemoteViews limits.

### RemoteViews process boundary

```mermaid
sequenceDiagram
    participant App as Your app process
    participant Binder as Binder IPC
    participant Host as Launcher/SystemUI process
    App->>App: Build RemoteViews or Glance composition
    App->>Binder: send parcelable RemoteViews actions
    Binder->>Host: host inflates/applies allowed views/actions
    Host->>Host: renders widget in launcher
    Host-->>App: PendingIntent on click starts app/broadcast/service
```

| Concept | Tag | Meaning |
|---|---:|---|
| `RemoteViews` | ✅ | Serializable description of limited View operations executed by host process. |
| `AppWidgetProvider` | ✅ | BroadcastReceiver entry point for widget lifecycle updates. |
| `AppWidgetManager.updateAppWidget` | ✅ | Push new RemoteViews to host. |
| `updatePeriodMillis` | ✅/🟠 | Periodic updates; minimum effectively 30 minutes, subject to OS policy. |
| Glance | ✅/🟠 | Compose-like API that generates RemoteViews. |
| `GlanceStateDefinition` | ✅/🟠 | Persist widget state for Glance. |
| API 31+ widget improvements | ✅ | Better sizing, previews, dynamic colors, smoother configuration. |

### Why widgets are constrained

| Constraint | Reason |
|---|---|
| Limited composables/views | Host process must safely render untrusted app UI. |
| No arbitrary custom drawing | Remote process cannot execute your view code freely. |
| Update throttling | Battery and launcher performance. |
| State must be persisted | Your app process may be dead while widget is visible. |
| Clicks use `PendingIntent` | Cross-process security boundary. |

### Glance widget end-to-end

The lifecycle of a Glance widget: app process builds state → Glance translates `provideContent` into `RemoteViews` actions → `AppWidgetManager` parcels them over Binder → launcher/SystemUI host inflates the allowed view operations in its own process. Your app code **never runs** in the host process.

```kotlin
// 1. Receiver — system entry point, registered in AndroidManifest.xml
class WeatherWidgetReceiver : GlanceAppWidgetReceiver() {
    override val glanceAppWidget = WeatherWidget()
}

// 2. State definition — survives process death because it is stored in DataStore
data class WeatherWidgetState(val tempCelsius: Int, val condition: String)

object WeatherWidgetStateDefinition : GlanceStateDefinition<WeatherWidgetState> {
    // Glance manages the DataStore file; provide serializer here.
    override val type: Class<WeatherWidgetState> = WeatherWidgetState::class.java
    override suspend fun getDataStore(context: Context, fileKey: String): DataStore<WeatherWidgetState> =
        context.weatherWidgetDataStore  // created with DataStore<WeatherWidgetState>
    override fun getLocation(context: Context, fileKey: String): File =
        File(context.filesDir, "weather_widget_$fileKey.pb")
}

// 3. Widget — runs in your process, emits constrained composables
class WeatherWidget : GlanceAppWidget() {

    override val stateDefinition = WeatherWidgetStateDefinition

    override suspend fun provideGlance(context: Context, id: GlanceId) {
        provideContent {
            val state = currentState<WeatherWidgetState>()
            GlanceTheme {
                WeatherContent(state)
            }
        }
    }
}

@Composable
private fun WeatherContent(state: WeatherWidgetState) {
    Column(
        modifier = GlanceModifier
            .fillMaxSize()
            .background(GlanceTheme.colors.widgetBackground)
            .padding(16.dp)
            .clickable(actionStartActivity<MainActivity>()),  // PendingIntent under the hood
    ) {
        Text(
            text = "${state.tempCelsius}°C",
            style = TextStyle(fontSize = 28.sp, fontWeight = FontWeight.Bold),
        )
        Text(text = state.condition, style = TextStyle(fontSize = 14.sp))
    }
}

// 4. Update — called from WorkManager or explicit push after data changes
suspend fun updateWeatherWidget(context: Context, temp: Int, condition: String) {
    val manager = GlanceAppWidgetManager(context)
    val ids = manager.getGlanceIds(WeatherWidget::class.java)
    ids.forEach { id ->
        updateAppWidgetState(context, WeatherWidgetStateDefinition, id) { prefs ->
            WeatherWidgetState(tempCelsius = temp, condition = condition)
        }
        WeatherWidget().update(context, id)
    }
}
```

**What you cannot do in a Glance widget and why:**

| Forbidden | Why |
|---|---|
| `Canvas` custom drawing | The host renders `RemoteViews`; it executes only a fixed set of reflection-based view mutations, not arbitrary `onDraw` |
| `AnimatedContent` / Compose animations | Animations require a continuous rendering loop in your process; the host only applies discrete `RemoteViews` updates |
| Arbitrary click lambdas | Clicks cross the process boundary as `PendingIntent`; the lambda would run in a different process context it cannot reach |
| Reading live in-memory state | Your process may be dead while the widget is visible; all state must be durable (DataStore, database) |
| `LazyColumn` / scrollable lists (pre-API 31) | `RemoteListView`/`RemoteCollectionItems` exist but only on API 31+; use `ListView`/`GridView`-backed remote adapters on older APIs |

### Glance example shape

```kotlin
class WeatherWidget : GlanceAppWidget() {
    override suspend fun provideGlance(context: Context, id: GlanceId) {
        provideContent {
            Column(modifier = GlanceModifier.padding(16.dp)) {
                Text("21°", style = TextStyle(fontSize = 28.sp))
                Text("Tap for forecast")
            }
        }
    }
}
```

### Shortcuts, live updates, and tiles

| Surface | Tag | Use | Caveat |
|---|---:|---|---|
| Static shortcuts | ✅ | Manifest-declared long-press actions | Good for stable top tasks. |
| Dynamic shortcuts | ✅ | Runtime-ranked actions | Keep fresh; can be surfaced by launchers/Assistant. |
| Pinned shortcuts | ✅ | User-approved launcher shortcuts | Respect user control. |
| Ongoing notifications | ✅ | Long-running visible operations | Required for many background tasks. |
| Live Updates / progress-style notifications | ✅/🟠 | Android 16+ richer live progress surfaces | Verify current API and device UI behavior. |
| Quick Settings tiles | ✅ | Small toggle/action in QS shade | Must be fast, clear, and permission-aware. |

📚 References: App widgets <https://developer.android.com/develop/ui/views/appwidgets> · Glance <https://developer.android.com/develop/ui/compose/glance> · shortcuts <https://developer.android.com/develop/ui/views/launch/shortcuts> · Quick Settings tiles <https://developer.android.com/develop/ui/views/quicksettings-tiles>

---

## On-device AI and ML

**In one line:** ✅ On-device AI trades cloud scale for privacy, latency, offline behavior, and cost control — but it moves compute, memory, safety, and quality problems onto the phone.

### On-device vs cloud

| Dimension | On-device ✅ | Cloud ✅/🟠 |
|---|---|---|
| Privacy | Data can stay local | Data leaves device unless carefully minimized. |
| Latency | No network round trip | Model may be faster for large workloads. |
| Offline | Works without connectivity | Requires network. |
| Cost | No per-token server bill | Server/GPU/API cost. |
| Model size | Constrained by device | Much larger models possible. |
| Updates | Model delivery/versioning needed | Server can update centrally. |
| Safety | Must evaluate locally and/or fallback | Centralized moderation possible. |

### Gemini Nano, AICore, and ML Kit GenAI

| Piece | Tag | What it does | Caveat |
|---|---:|---|---|
| Gemini Nano | ✅/🟠 | Google's on-device foundation model family | Available only on supported devices/configurations. |
| AICore | ✅/🟠 | Android system service that manages on-device foundation models | Availability must be checked; graceful fallback required. |
| ML Kit GenAI APIs | ✅/🟠 | Higher-level summarization/proofreading/rewriting/image description style APIs | Naming/API surface has evolved; verify current ML Kit docs. |

```kotlin
sealed interface RewriteResult {
    data class Local(val text: String) : RewriteResult
    data class CloudFallback(val text: String) : RewriteResult
    data object Unavailable : RewriteResult
}

suspend fun rewriteWithFallback(input: String): RewriteResult {
    return if (aiCoreAvailableOnDevice()) {
        RewriteResult.Local(runLocalRewrite(input))
    } else if (networkAvailable()) {
        RewriteResult.CloudFallback(callBackendRewrite(input))
    } else {
        RewriteResult.Unavailable
    }
}
```

⚠️ Do not design a core feature that hard-requires Gemini Nano/AICore on every Android device. Treat it as a capability with fallback.

### ML Kit turnkey APIs

| API | Tag | Typical use | Model delivery trade-off |
|---|---:|---|---|
| Barcode scanning | ✅ | QR/product scanning | Bundled = larger APK; Play-services model = smaller first install, first-run download. |
| Text recognition | ✅ | OCR | Script-specific models affect size. |
| Face detection | ✅ | Camera effects, framing | Not identity verification. |
| Translation | ✅/🟠 | Offline-ish translation after model download | Models are large; manage language packs. |
| Smart Reply | ✅/🟠 | Suggested replies | Quality/domain limitations. |
| Digital Ink | ✅/🟠 | Handwriting recognition | Model downloads and input quality matter. |

### LiteRT, MediaPipe, delegates, and custom models

| Tool | Tag | Use | Caveat |
|---|---:|---|---|
| LiteRT (formerly TensorFlow Lite) | ✅ | Custom on-device ML inference | Verify rename/package guidance; migration from TFLite docs may be needed. |
| MediaPipe | ✅ | Vision/audio/task pipelines | Great for real-time perception; graph complexity can grow. |
| GPU delegate | ✅/🟠 | Accelerate supported models | Warmup, precision, device variance. |
| NNAPI | 🔵/🔴 | Historical hardware acceleration API | Deprecated for direct app use; migrate to LiteRT/Google AI Edge path. |
| CPU/XNNPACK | ✅ | Reliable fallback | May be slower but predictable. |
| Quantization | ✅ | Smaller/faster models | Can reduce accuracy; evaluate with real data. |
| Play for On-device AI / model delivery | ✅/🟠 | Deliver/update models outside base APK | Verify current Play/model delivery APIs and policy. |

### Firebase AI Logic and Gemini API from apps

| Option | Tag | Use | Hard rule |
|---|---:|---|---|
| Firebase AI Logic | ✅/🟠 | App-facing managed access to Gemini/AI services with Firebase controls | Still apply abuse protection, quotas, and App Check. |
| Gemini API direct from app | 🔴 | Never ship raw LLM API keys in APK | APKs are extractable; proxy through backend or Firebase-backed mechanism. |
| Backend proxy | ✅ | Hide keys, enforce auth, log, filter, rate-limit | Adds latency and server cost. |

### Engineering concerns

| Concern | What to do |
|---|---|
| Model versioning | Treat models like code: version, changelog, rollback. |
| A/B testing | Randomize by user/device capability; measure quality and latency. |
| Thermal/battery | Limit sustained inference, batch work, pause in low battery/thermal throttling. |
| Memory | Check heap/native memory; large models can kill low-end devices. |
| Benchmarking | Use release builds, representative devices, warm/cold inference metrics. |
| Output quality | Maintain evaluation sets; compare against human labels or product metrics. |
| Safety | Filter prompts/outputs where needed; provide user reporting and fallback. |
| Privacy | Minimize input, process locally when promised, document data flow. |

### 🎯 When to use / avoid on-device AI

| Use on-device AI when | Avoid / use cloud when |
|---|---|
| Input is private or latency-sensitive. | Model is too large for target devices. |
| Offline behavior is a differentiator. | Quality requires frontier-scale models. |
| Workload is small and bounded. | Inference is long-running and battery-heavy. |
| Device capability can be checked and fallback exists. | Product cannot tolerate fragmented availability. |

📚 References: Android AI <https://developer.android.com/ai> · Gemini Nano <https://developer.android.com/ai/gemini-nano> · ML Kit <https://developers.google.com/ml-kit> · LiteRT <https://ai.google.dev/edge/litert> · NNAPI migration <https://developer.android.com/ndk/guides/neuralnetworks/migration-guide> · MediaPipe <https://ai.google.dev/edge/mediapipe>

---

## 🏗️ Deeper internals and precise definitions

KMP, adaptive surfaces, widgets, and on-device AI all suffer from fuzzy vocabulary. Pin the terms down before making architecture decisions.

| Term | Precise definition | Informal gloss | Senior-level consequence |
|---|---|---|---|
| **Cold stream** | A stream whose producer starts separately for each collector. | "Collection triggers the work." | Many `Flow` builders are cold; collecting twice can duplicate network/database work. |
| **Hot stream** | A producer exists independently of collectors and emits shared state/events. | "The work is already happening." | `StateFlow` and `SharedFlow` require lifecycle-aware collection, replay policy, and ownership. |
| **Structured concurrency** | Child work is scoped to a parent job so cancellation, failure, and lifetime are bounded by that scope. | "Work cannot outlive its owner accidentally." | KMP shared code should not launch unowned global jobs that survive screens, tests, or iOS consumers. |
| **Blocking** | A thread is occupied waiting for work to finish. | "The thread is parked/busy." | Blocking Android main thread causes ANRs/frozen frames; blocking native threads can starve dispatchers. |
| **Suspending** | A coroutine parks its continuation and releases the thread until resumed. | "The task waits without owning the thread." | `suspend` is not automatically background work; CPU and blocking I/O still need correct dispatchers. |
| **Stable (Compose)** | Compose can assume reads are tracked/predictable and changes will notify or compare safely. | "Compose can reason about changes." | Stable is not the same as immutable; false stability can produce stale UI. |
| **Immutable** | Object state cannot change after construction, including reachable state by contract. | "It cannot mutate." | Immutable objects are usually stable, but stable objects may be mutable with observable state. |
| **AOT** | Ahead-of-time compilation before execution. | "Compiled before running." | Kotlin/Native and ART profile/AOT behavior change startup and debugging. |
| **JIT** | Runtime compilation of hot code paths. | "Compiled while running." | ART mixes interpretation, JIT, and AOT; cold and warmed performance differ. |
| **Interpreted** | Instructions execute through a runtime without compiling that path to native code first. | "Run by the interpreter." | Debug builds and cold paths can mislead performance analysis. |
| **ANR** | Android system timeout for input, broadcast, service, or provider responsiveness. | "The OS reports not responding." | Different from jank/frozen frames; widgets and car surfaces can fail through timeouts too. |
| **Jank** | A missed frame deadline producing uneven animation or input. | "Dropped/late frame." | Adaptive UI and ML can jank without crashing. |
| **Idempotence** | Repeated execution has the same durable effect as one execution. | "Safe to retry." | Widgets, sync, model downloads, and background updates need idempotent writes. |

### KMP compilation and call path, end to end

1. `commonMain` source is compiled per target, not once globally.
2. The compiler resolves each `expect` declaration to an `actual` declaration through the source-set hierarchy.
3. Android output becomes JVM bytecode and then DEX through AGP/R8.
4. iOS output goes through Kotlin/Native IR, LLVM, and framework export metadata.
5. Swift usually calls Objective-C-visible wrappers generated for the Kotlin framework unless a newer Swift export path is used.
6. `suspend` functions are exported as continuation/callback-shaped APIs unless wrapped in Swift-friendly async APIs.
7. Exceptions, sealed hierarchies, generics, and nullability cross the export boundary, so public shared APIs must be intentionally shaped.

```mermaid
flowchart LR
    Common[commonMain] --> Resolve[expect/actual resolution]
    Resolve --> JVM[JVM bytecode]
    JVM --> Dex[DEX/R8]
    Resolve --> Native[Kotlin/Native IR]
    Native --> LLVM[LLVM binary]
    LLVM --> Framework[XCFramework / ObjC headers]
    Framework --> Swift[Swift facade]
```

### Widget / Glance call path, end to end

1. A periodic update, explicit app update, pin/configuration event, broadcast, or data change triggers widget rendering.
2. Traditional widgets build `RemoteViews`; Glance runs a constrained Compose-like translation that emits `RemoteViews` actions.
3. `RemoteViews` is parceled over Binder to the launcher/SystemUI host process.
4. The host applies allowed view operations; it does **not** execute arbitrary app UI code.
5. Clicks are represented by `PendingIntent`s so the host can ask the system to start your app component later.
6. If your process dies, the host still has the last rendered widget, but in-memory state is gone.
7. Therefore widget state must be durable and widget updates must be idempotent.

### On-device AI inference path, end to end

1. Capability detection chooses local ML Kit, LiteRT/MediaPipe, AICore/Gemini Nano, downloaded model, or cloud fallback.
2. Model bytes load from assets, Play/model delivery, Play services, or a system service; memory may be native, not Java heap.
3. Inputs are normalized and copied into tensors/task structures. Camera paths often start as `YUV_420_888`, so conversion cost matters.
4. Runtime selects CPU/XNNPACK, GPU delegate, vendor acceleration, or another supported path. Direct NNAPI use is legacy/deprecated for new app code.
5. Inference runs off the main thread; sustained inference must observe thermal and battery state.
6. Outputs are post-processed, quality/safety checked, and tagged with model version for analytics.
7. Unsupported devices take a graceful product fallback, not an exception path.

### Adaptive layout decision path, end to end

1. Read current window metrics, not physical device category.
2. Derive width/height classes and observe fold features/posture through WindowManager APIs.
3. Keep UI state independent from layout choice so list/detail state survives one-pane/two-pane transitions.
4. Adapt input affordances separately for touch, keyboard, D-pad, hover, stylus, drag-and-drop, and voice.
5. Expect large-screen orientation/resize requests to be ignored under targetSdk 36+ behavior.
6. Segment metrics by window class and posture because aggregate phone dashboards hide tablet/foldable failures.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| KMP `expect` / `actual` | [**Bridge**](../android-design-patterns/04-structural-patterns.md#bridge) 🟡 | Common code depends on an abstraction while each platform supplies implementation; the compiler wires it, not a hand-written hierarchy. | Abstraction = `expect`/common API; implementor = platform `actual`; client = `commonMain`; owner = compiler/source-set graph. |
| Platform service wrappers | [**Adapter**](../android-design-patterns/04-structural-patterns.md#adapter) ✅ | Android/iOS APIs are wrapped into a common interface expected by shared code. | Target = common interface; adapter = `androidMain`/`iosMain` implementation; adaptee = Android SDK/UIKit/Foundation. |
| Ktor client engines | [**Strategy**](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | The HTTP engine varies by platform while common request code stays stable. | Strategy = OkHttp/Darwin/CIO engine; context = `HttpClient`; client = shared repository. |
| SQLDelight / Room KMP drivers | [**Abstract Factory**](../android-design-patterns/03-creational-patterns.md#abstract-factory) 🟡 | Platform-specific drivers create database connections behind a common persistence API. | Factory = driver provider; product = database driver/connection; client = shared DAO/repository. |
| Compose state observation | [**Observer**](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | Snapshot reads are tracked and recomposition is scheduled when state changes; not a manual observer list at call sites. | Subject = snapshot state; observer = composition/recompose scope; scheduler = `Recomposer`. |
| Window-size layout selection | [**Strategy**](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Different layout algorithms are selected from window class/posture. | Context = adaptive screen; strategy = compact/list-detail/expanded layout; input = metrics/posture. |
| Activity embedding | [**Composite**](../android-design-patterns/04-structural-patterns.md#composite) 🟡 | Multiple activities can present as one split experience, while lifecycle remains platform-managed. | Whole = task/split; parts = activities; coordinator = rules / `SplitController`. |
| App widgets / RemoteViews | [**Command**](../android-design-patterns/05-behavioral-patterns.md#command) ✅ | `RemoteViews` carries serialized operations for another process to execute later. | Command = RemoteViews action; receiver = host view hierarchy; invoker = launcher/SystemUI; client = app process. |
| Widget `PendingIntent` | [**Command**](../android-design-patterns/05-behavioral-patterns.md#command) ✅ | An action is packaged for future system-mediated execution. | Command = `PendingIntent`; receiver = Activity/Broadcast/Service; invoker = launcher/SystemUI. |
| Glance | [**Facade**](../android-design-patterns/04-structural-patterns.md#facade) ✅ | Compose-like APIs hide `RemoteViews` details while still generating constrained host-rendered UI. | Facade = Glance API; subsystem = RemoteViews/AppWidgetManager/Binder; client = widget author. |
| ML Kit APIs | [**Facade**](../android-design-patterns/04-structural-patterns.md#facade) ✅ | Turnkey APIs hide model loading, acceleration, preprocessing, and postprocessing. | Facade = ML Kit client; subsystem = model/runtime/delegate; client = app feature. |
| LiteRT delegates | [**Strategy**](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Runtime can swap CPU/GPU/vendor delegate strategies for compatible graph operations. | Strategy = delegate; context = LiteRT runtime; input = model graph/tensors. |
| AI fallback chain | [**Chain of Responsibility**](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | Capability checks try local, downloaded, cloud, then unavailable handlers. | Handler = local/cloud/fallback provider; request = AI task; result = output or unavailable. |
| `ViewModel` naming note | **not** automatically MVVM ✅ | A class named ViewModel is only MVVM if it mediates view state/commands without owning platform UI. | View = Compose/SwiftUI; ViewModel = state holder; Model = domain/data; mapping must be explicit. |

```mermaid
flowchart LR
    Common[commonMain repository] --> Interface[Common platform interface]
    Interface --> AndroidActual[androidMain adapter]
    Interface --> IosActual[iosMain adapter]
    AndroidActual --> AndroidSDK[Android SDK]
    IosActual --> AppleSDK[Foundation/UIKit]
```

---

## 🎤 Senior-level questions

**Q:** Why is KMP best introduced at the data/domain layer rather than by sharing UI first?

**A:** Data/domain code has fewer platform interaction points, so `commonMain` can stay close to pure Kotlin with explicit platform adapters. UI carries lifecycle, accessibility, text input, navigation, permissions, and platform convention differences. The mechanism is source-set separation plus `expect`/`actual` or interface adapters; starting lower keeps that bridge narrow. Some teams can share UI successfully with Compose Multiplatform, but only after proving target maturity and iOS-team buy-in.

**Q:** Why does `expect`/`actual` exist instead of using interfaces everywhere?

**A:** Interfaces are often more testable, but `expect`/`actual` lets the compiler enforce that every target has a platform implementation for declarations common code calls directly. Resolution happens during target compilation through the source-set hierarchy. This is useful for typealiases, small platform hooks, and APIs that should appear as one type to common code. The caveat is rigidity: large expected classes are harder to test and evolve than injected interfaces.

**Q:** A KMP iOS build succeeds, but Swift callers hate the API. What went wrong?

**A:** Kotlin APIs are not automatically idiomatic Swift APIs. `suspend`, `Flow`, sealed classes, generics, exceptions, and Kotlin collections cross the export boundary with shapes that may be awkward. Design a Swift-facing facade with async wrappers, simple DTOs, explicit error types, and names shaped with export annotations where useful. Keep that translation at the boundary so pure domain code remains clean.

**Q:** A shared Flow causes duplicate network calls on iOS and Android. Diagnose it.

**A:** Determine whether the Flow is cold. A cold `flow {}` starts its producer for every collector, so two screens or Swift wrappers can trigger duplicate fetches. Convert expensive shared work to an owned `StateFlow`/`SharedFlow`, cache through a source-of-truth repository, or expose a `suspend` operation instead. Hot streams need lifecycle and replay policy or they can leak work and stale events.

**Q:** Why do widgets still have severe UI limits if Glance looks like Compose?

**A:** Glance is an authoring facade; the host-rendered artifact is still constrained `RemoteViews`. The launcher/SystemUI process renders the widget, so arbitrary app composables, custom drawing, and in-memory state cannot execute safely in the host. Binder carries serialized operations and clicks use `PendingIntent`. The trade-off protects system performance and security but forces durable state and throttled updates.

**Q:** A widget shows stale data for hours even though the repository updated. What do you inspect?

**A:** Check whether the app explicitly triggered a widget update after data changed; `updatePeriodMillis` is coarse and throttled. Verify Glance/widget state is durable and not just a process singleton. Inspect background restrictions and whether the update operation is idempotent. Confirm the host received new `RemoteViews`; changing only the app database does not redraw the launcher.

**Q:** Why does targetSdk 36 increase the urgency of adaptive layouts?

**A:** Large-screen orientation, aspect, and resize restrictions are increasingly ignored under the newer target behavior. Phone-only portrait assumptions become visible on tablets, foldables, ChromeOS, and desktop windows. The platform favors user/device windowing over app-requested locks. Senior teams design from current window metrics and posture instead of manifest hopes.

**Q:** A foldable layout overlaps the hinge only on some devices. Diagnose it.

**A:** Do not infer hinge position from width, brand, or orientation. Use WindowManager `WindowInfoTracker` and inspect `FoldingFeature`, including separating state and posture. Map display features into safe layout regions and preserve state when posture changes. Emulator tests help, but important flows need real-device or OEM lab validation.

**Q:** Why must on-device AI features be capability-gated at runtime?

**A:** AICore/Gemini Nano, delegates, RAM, model size, Play-services model availability, and thermal headroom vary by device. The runtime must choose ML Kit, LiteRT/MediaPipe, AICore, cloud fallback, or unavailable state based on capability. Without gating, unsupported devices crash, hang on downloads, or silently deliver bad quality. Fallback can change privacy and latency promises, so UX copy must match the path used.

**Q:** An on-device model works in testing but causes production jank and battery complaints. What is your diagnosis path?

**A:** Verify inference, preprocessing, and postprocessing are off the main thread and measured separately in release builds. Camera models often spend surprising time converting `YUV_420_888` to RGB or allocating tensors. Check delegate warmup, thermal throttling, quantization, model size, and invocation frequency. Use Perfetto, battery/thermal signals, and device segmentation because flagship devices hide low-end limits.

**Q:** Why is shipping a Gemini or LLM API key in an APK unacceptable even with obfuscation?

**A:** APKs run on untrusted devices and can be decompiled, instrumented, or inspected for strings and native code. Obfuscation raises effort but is not a security boundary. Use a backend proxy, Firebase-backed mechanism with App Check and quota controls, or on-device APIs that do not expose raw server keys. App Check reduces abuse but should not be the only authorization layer for expensive AI calls.

---

## ✅ Best practices checklist

- Start KMP with shared data/domain logic, not a whole-app UI rewrite.
- Keep `commonMain` free of Android `Context`, UIKit, and platform globals.
- Prefer interfaces and injected platform services over large `expect` classes.
- Design Swift-friendly APIs instead of exposing raw Kotlin internals everywhere.
- Budget CI time for every KMP target you claim to support.
- Verify KMP library target matrices before adding them to `commonMain`.
- Treat Compose Multiplatform iOS as a team/product decision, not only a technical capability.
- Test adaptive layouts under split screen, rotation, freeform windows, and fold postures.
- Do not rely on orientation locks for targetSdk 36+ large-screen experiences.
- Add keyboard, mouse, trackpad, drag-and-drop, and stylus checks for large screens/ChromeOS.
- Build Wear OS surfaces as glanceable, battery-aware experiences.
- Design TV UI around D-pad focus before visuals.
- Use Car App Library templates; do not fight driver-distraction constraints.
- Treat Android XR APIs as evolving unless current stable docs say otherwise.
- Persist widget state; never depend on your app process staying alive.
- Use Glance for simpler widget authoring but remember it still emits RemoteViews.
- Use Photo Picker, shortcuts, tiles, and notifications as separate surfaces with separate constraints.
- Check AICore/Gemini Nano availability at runtime and provide fallback.
- Never ship an LLM API key in an APK.
- Benchmark ML inference on low-end devices in release builds.
- Version, evaluate, and roll back models like code.
- Prefer on-device AI for privacy/latency/offline wins, not because it is fashionable.

**Next:** [23 · Authentication & Identity →](23-authentication-and-identity.md)

