# 22 · Kotlin Multiplatform, Form Factors & On-Device AI

> Every claim in this chapter is about *where code runs*. KMP moves Kotlin off the JVM. Form factors move your UI off the phone. On-device AI moves inference off the server. Each move breaks an assumption you did not know you had.

**In this chapter:**
[Kotlin Multiplatform fundamentals](#kotlin-multiplatform-fundamentals) ·
[expect / actual declarations](#expect--actual-declarations) ·
[Kotlin/Native memory management](#kotlinnative-memory-management) ·
[KMP libraries](#kmp-libraries) ·
[Compose Multiplatform](#compose-multiplatform) ·
[KMP adoption strategy & real costs](#kmp-adoption-strategy--real-costs) ·
[KMP vs the alternatives](#kmp-vs-the-alternatives) ·
[Large screens & foldables](#large-screens--foldables) ·
[App Widgets & Glance](#app-widgets--glance) ·
[Wear OS](#wear-os) ·
[Android TV](#android-tv) ·
[Android Auto & Automotive OS](#android-auto--automotive-os) ·
[Android XR, ChromeOS & desktop Android](#android-xr-chromeos--desktop-android) ·
[On-device AI](#on-device-ai) ·
[Precise definitions](#precise-definitions) ·
[Design patterns in play](#-design-patterns-in-play) ·
[Senior-level questions](#-senior-level-questions) ·
[Best practices checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine you run an international restaurant chain with kitchens in **Tokyo (Android/JVM)** and **Paris (iOS/Native)**, plus **express food trucks (App Widgets, Wear OS, Android Auto)**.
> - **Kotlin Multiplatform (KMP)** is your **master recipe book (`commonMain`)**: you write the exact spice ratios, pricing math, and inventory rules once. When a recipe calls for "local filtered water" (`expect class SecureRandomProvider`), the Tokyo chef connects the municipal tap (`actual` using `java.security.SecureRandom`) and the Paris chef connects the local spring (`actual` using POSIX `arc4random_buf`) at compile time.
> - **Form Factors & Glance Widgets** are **express delivery menus**: on the home screen or a car head unit, your chef is not allowed inside the customer's dining room (the launcher or car host process). Instead, you mail a laminated instruction card (**parcelled `RemoteViews` or Car `Template`s over Binder, capped at ~1 MB**) that the host's staff assembles on your behalf.
> - **On-Device AI** is **cooking table-side on a portable induction burner (NPU / GPU / CPU)** instead of ordering from a cloud commissary: zero network latency and complete privacy, provided you watch the burner's heat (`PowerManager.currentThermalStatus`) so the table does not throttle mid-meal.

Use this quick map to orient yourself across the three frontiers covered in this chapter:

| Frontier | What changes from a standard phone app | The #1 beginner trap to avoid |
|---|---|---|
| **Kotlin Multiplatform (KMP)** | `commonMain` compiles **once per target** (JVM bytecode for Android; LLVM native machine code inside an `.xcframework` for iOS) | Putting `java.*` or Android `Context` in `commonMain`, or exporting raw `Flow` / `suspend` / sealed hierarchies directly to Swift without a `:shared:api` facade |
| **Large Screens & Foldables (API 36)** | `resizeableActivity="false"` and portrait locks are **ignored** on displays with `sw ≥ 600dp`; fold postures arrive via `WindowInfoTracker` | Branching on device diagonal (`isTablet()`) instead of live `WindowSizeClass` + `FoldingFeature` window-relative bounds |
| **App Widgets (Glance)** | Compose runtime emits a `RemoteViews` action list sent over Binder to the launcher; your app process is usually dead | Holding widget state in memory instead of `GlanceStateDefinition` (`DataStore`), or expecting `updatePeriodMillis` to fire faster than 30 minutes |
| **Wear / TV / Auto / XR** | Input and host contracts shift: rotary/tiles on Wear, D-pad focus rings on TV, host-rendered templates with `ConstraintManager` row limits in cars | Shipping a phone screen onto a watch, forgetting initial D-pad focus on TV, or hard-coding list lengths in Android Auto |
| **On-Device AI (AICore / LiteRT)** | Inference runs locally on NPU/GPU/CPU; availability and thermal headroom vary per device | Hard-coding cloud LLM API keys in the APK, or benchmarking cold 1-shot inference without testing `THERMAL_STATUS_MODERATE` throttling |

---

## Kotlin Multiplatform fundamentals

### 1 · In one line
✅ KMP compiles **one Kotlin source set with several compiler backends** so business logic is written and tested once — it shares *logic*, not UI, and it is **not** "write once, run anywhere".

### 2 · The problem it solves
Before KMP, a team shipping the same product on Android and iOS wrote every rule twice:

| Duplicated thing | What it cost in practice |
|---|---|
| Basket pricing, discount stacking, tax rounding | Two implementations of "round half-even at the line level, then sum" — one of them rounds the total instead, and the apps disagree by one cent on 3 % of baskets. |
| API DTOs and error mapping | A backend adds a nullable field; Android ships the fix in week 1, iOS in week 4, and the bug report queue never closes. |
| Token refresh, retry, and clock-skew logic | Two race conditions, two sets of tests, two incident postmortems. |
| Validation (IBAN, phone, postcode) | The same regex maintained in Kotlin and Swift, drifting silently. |

The pain is not typing the code twice. It is that **the two copies diverge**, and divergence is discovered by users.

### 3 · Why it was designed this way
Three constraints forced the shape of KMP:

- **iOS forbids JIT.** Apple's runtime rules mean no JVM and no runtime code generation, so Kotlin needed a true ahead-of-time native backend. That is Kotlin/Native, built on **LLVM**.
- **UI conventions are not shareable without cost.** Back navigation, text input, accessibility trees, and system sheets are platform contracts. JetBrains therefore made the *language and libraries* the shared unit, and left UI as an opt-in layer (Compose Multiplatform) rather than the premise.
- **Existing apps must survive.** KMP is additive: a `:shared` module produces an `.aar`-shaped dependency for Android and a framework for Xcode. Nothing forces a rewrite, which is why adoption can be incremental.

The trade-off: you get native UI quality and native performance, and you pay with **build time, tooling maturity, and a Kotlin↔Swift API boundary you must design.**

### 4 · 🏗️ How it works internally
One frontend, several backends:

| Target | Backend | Artifact | Notes |
|---|---|---|---|
| Android / JVM | JVM backend | `.class` → DEX via AGP/R8 | Identical Kotlin semantics to your app module. |
| iOS / macOS / watchOS / tvOS | **Kotlin/Native → LLVM** | `.framework` / `.xcframework` | Exports Objective-C headers; Swift consumes those headers. |
| JS | Kotlin/JS | JavaScript module | Web logic sharing. |
| Wasm | Kotlin/Wasm 🧪 | Wasm module | Evolving; the engine behind Compose for Web. |

Key mechanics a senior engineer should be able to state:

1. **`commonMain` is compiled once *per target*, not once globally.** There is no universal binary of your shared code. `iosArm64` and `iosSimulatorArm64` each run a full compile.
2. **Intermediate source sets come from the *default hierarchy template*.** Declaring `androidTarget()`, `iosArm64()`, and `iosSimulatorArm64()` makes the Kotlin Gradle plugin materialise `commonMain → nativeMain → appleMain → iosMain` automatically, and generate type-safe accessors (`iosMain.dependencies { }`) for them. Source sets in the template that have no matching target are simply not created.
3. **The toolchain enforces API availability downward.** A source set can only see APIs available on *every* target it compiles to. That is what stops you calling a Darwin-only API from `nativeMain` and discovering it at link time.
4. **The intermediate binary format is `klib`.** Common and native code is published as klibs; the final link step turns them into a framework binary.

```mermaid
flowchart TD
    commonMain["commonMain<br/>pure Kotlin: domain, DTOs, use cases"]
    jvmish["androidMain / jvmMain<br/>JVM actuals"]
    nativeMain["nativeMain<br/>Kotlin/Native shared actuals"]
    appleMain["appleMain<br/>Darwin: Foundation, POSIX"]
    iosMain["iosMain"]
    watchosMain["watchosMain"]
    iosArm64["iosArm64Main (device)"]
    iosSim["iosSimulatorArm64Main"]
    jsMain["jsMain / wasmJsMain 🧪"]

    commonMain --> jvmish
    commonMain --> nativeMain
    commonMain --> jsMain
    nativeMain --> appleMain
    appleMain --> iosMain
    appleMain --> watchosMain
    iosMain --> iosArm64
    iosMain --> iosSim
```

| Source set | Belongs here | Never put here |
|---|---|---|
| `commonMain` | Domain models, use cases, DTOs, interfaces, coroutines, serialization | `android.content.Context`, UIKit, `java.time`, `java.io.File` |
| `androidMain` | Android `actual`s, Room/DataStore Android builders, permissions glue | iOS assumptions |
| `iosMain` | Darwin `actual`s: Keychain, `NSFileManager`, `NSURLSession` hooks | Android lifecycle types |
| `commonTest` | Pure domain tests with fakes | Anything needing an emulator or UIKit |

### 5 · Example

```kotlin
// shared/build.gradle.kts — three targets, and the default hierarchy template does the rest.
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
        // Type-safe accessors exist only because the targets above were declared first.
        commonMain.dependencies {
            implementation(libs.kotlinx.coroutines.core)
            implementation(libs.kotlinx.serialization.json)
            implementation(libs.ktor.client.core)
        }
        androidMain.dependencies { implementation(libs.ktor.client.okhttp) }
        iosMain.dependencies { implementation(libs.ktor.client.darwin) }
    }
}
```

```kotlin
// shared/src/commonMain/kotlin/pricing/PricingRepository.kt
// Notice what is NOT here: no Context, no java.time, no Android threading.
// Time is injected so the same code is deterministic in commonTest on every target.
fun interface EpochClock {
    fun nowEpochMillis(): Long
}

class QuoteExpiredException(val quoteId: String) : IllegalStateException("Quote $quoteId expired")

class PricingRepository(
    private val api: PricingApi,
    private val clock: EpochClock,
    private val ioDispatcher: CoroutineDispatcher,
) {
    suspend fun quote(basketId: String): Quote = withContext(ioDispatcher) {
        val raw = api.fetchQuote(basketId)
        if (raw.expiresAtEpochMillis <= clock.nowEpochMillis()) throw QuoteExpiredException(raw.id)
        Quote(
            id = raw.id,
            // Money stays in minor units. Sharing this one decision across platforms is
            // worth more than sharing a whole screen: it is where Android and iOS drifted.
            totalMinorUnits = raw.lineItems.sumOf { it.unitPriceMinor * it.quantity },
            currency = raw.currency,
        )
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| Clean build time scales with target count, not module count | `:shared:domain` that took 4 s as a JVM module runs the JVM compile **plus** two full Kotlin/Native compile+link pipelines. 3–5× is a normal first-run multiplier. |
| A target you declare but never build in CI is a target you do not support | A Linux CI agent cannot link `iosArm64`. `actual` mismatches, missing Darwin engines, and ObjC export errors are only found on a Mac runner. |
| `commonTest` has no `Dispatchers.Main` | There is no Looper and no `UIApplication`. Use `kotlinx-coroutines-test` and `Dispatchers.setMain(StandardTestDispatcher())`, or the test hangs. |
| Accessing a source set before declaring its target is a warning, not an error | `iosMain.dependencies { }` without `iosArm64()` compiles and silently drops the dependency. |
| Compiler plugins are not automatically KMP-capable | Anything JVM-annotation-processor–shaped (KAPT-era plugins) may apply to `androidMain` but not `commonMain`. Check each plugin's target matrix before putting it in shared code. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "KMP is write-once-run-anywhere." | It is *write the logic once*. Every platform capability — files, crypto, permissions, background work, push — still needs platform code, just less of it and in one obvious place. |
| "KMP and Compose Multiplatform are the same thing." | KMP is a compiler + source-set mechanism from JetBrains for sharing **any** Kotlin. Compose Multiplatform is a UI toolkit built on top of it. The majority of production KMP has no shared UI. |
| "`commonMain` is compiled once and reused." | It is recompiled for every target. That is precisely why build times move. |
| "Sharing more code is always better." | The value curve is steepest for logic that is complex *and* identical. Sharing trivial code adds boundary cost with no divergence risk removed. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Benefit | ❌ Real cost |
|---|---|---|
| Correctness | One tested domain layer; a fixed bug is fixed on both platforms in one commit | Requires iOS engineers to consume a Kotlin-produced binary |
| Build | Incremental Android builds are unchanged | Clean multi-target builds commonly 3–5× a JVM-only module; CI needs macOS agents |
| Binary size | Shared logic is compiled, not interpreted; no runtime engine is shipped | The iOS framework adds the Kotlin/Native runtime + GC to the app binary |
| API design | Kotlin types (sealed, `Result`, coroutines) express domain rules well | Those same types are awkward across the ObjC export boundary and need a facade |
| Tooling | Android Studio / IntelliJ understand KMP projects | Xcode debugging of Kotlin frames is degraded; IDE indexing across targets is slower |
| Team | One place to review business rules | Two toolchains, two release rhythms, one shared module owner needed |

### 9 · 🎯 When to use / avoid

| Situation | Do this instead of KMP |
|---|---|
| Android + iOS duplicate complex, high-churn domain logic | — use KMP; this is the case it was built for |
| The only shareable code is DTO field names | Use a shared **OpenAPI/schema** and generate per-platform models |
| iOS team has no capacity or refuses the toolchain | Keep native-only; a shared module nobody consumes is pure cost |
| You want a single UI codebase above all | Evaluate Compose Multiplatform or Flutter — KMP alone does not give you that |
| Product is Android-only for the next 18 months | Plain Kotlin modules; adopt KMP when the second platform is funded |
| Critical SDK (payments, DRM, mapping) is Android-only | Keep that seam native and share only the layer above it |

### 10 · 🔍 How to observe it

```bash
# Which targets does this module actually build?
./gradlew :shared:tasks --group=build | grep -i -E "ios|android|link"

# Force the target you claim to support — this is what fails on a Linux CI agent.
./gradlew :shared:compileKotlinIosArm64
./gradlew :shared:linkDebugFrameworkIosArm64

# Where the build time actually goes.
./gradlew :shared:assemble --profile          # HTML report in build/reports/profile
./gradlew :shared:dependencies --configuration iosArm64CompileKlibraries

# What Swift will really see: the exported Objective-C symbols.
nm -gU shared/build/bin/iosArm64/debugFramework/shared.framework/shared | head -50
```

### 11 · 📚 References
- Android Developers — Kotlin Multiplatform overview (Google's stated position: share logic, keep UI native): <https://developer.android.com/kotlin/multiplatform>
- Kotlin docs — hierarchical project structure & the default hierarchy template: <https://kotlinlang.org/docs/multiplatform/multiplatform-hierarchy.html>

---

## expect / actual declarations

### 1 · In one line
✅ `expect` declares, in common code, a *shape* that every target must supply; `actual` supplies it per target — and the compiler verifies the pairing **when that target is compiled**, not before.

### 2 · The problem it solves
Common code inevitably needs something only the platform has. Before `expect`/`actual` the options were both bad:

- **Interface + dependency injection everywhere**, including for things that are conceptually a single type (a UUID, a date, a random source). Every call site gains a constructor parameter for a value that is never going to vary.
- **Reflection or service loading**, which Kotlin/Native cannot do and which defers a missing implementation to a runtime crash on one platform only.

`expect`/`actual` gives a compile-time guarantee: *if this target builds, an implementation exists.* That is the whole point. A missing `actual` for `iosArm64` is a compiler error on the Mac runner, not a `NoClassDefFoundError` in TestFlight.

### 3 · Why it was designed this way
The design is a deliberate compromise between two Kotlin values:

- **No runtime magic.** Resolution happens in the frontend, during compilation of a specific target, walking up the source-set hierarchy. Nothing is looked up at runtime.
- **Escape hatch for existing types.** You often want the platform type *itself* to be the implementation (`java.time.LocalDate`, `NSUUID`). You cannot add `actual` to a class you do not own, so Kotlin allows `actual typealias`. This is why `expect` is a *declaration matcher*, not an inheritance mechanism.

The consequence — and the thing seniors get asked about — is that **`expect class` is not an interface**. It has no vtable, no dynamic dispatch, and cannot be substituted in tests. Choosing it costs you testability.

### 4 · 🏗️ How it works internally

| Rule | Detail |
|---|---|
| Matching | Every `expect` declaration must have exactly one `actual` visible from the target's source-set closure, with matching signature, package, and (by default) visibility. |
| `actual typealias` | An existing third-party or platform type can satisfy an `expect` if it meets every requirement. Declare the typealias in the **same package** as the expectation. |
| Wider visibility | An `actual` may be *more* visible than the `expect` (e.g. `internal expect` → `public actual typealias`). Older compilers reported this; it is allowed from Kotlin 2.0. |
| Extra enum entries | An `actual enum class` may add constants beyond the `expect`ed set — so common `when` blocks over that enum require an `else` branch. This is how an expected enum can be actualised by a richer platform enum. |
| `expect annotation class` | Annotations can be expected/actualised, which is how serialization and DI plugins bridge platform annotation models. |
| Alternative | Plain `interface` in `commonMain` + injected platform implementations. Same effect, better testability, one extra constructor parameter. |

### 5 · Example
A real pair worth writing: cryptographically secure randomness. `java.security.SecureRandom` simply does not exist on Kotlin/Native, and Darwin's answer (`arc4random_buf`) needs no seeding — which is exactly the platform detail that motivates the abstraction.

```kotlin
// shared/src/commonMain/kotlin/crypto/SecureRandomProvider.kt
expect class SecureRandomProvider() {
    /** Returns [size] cryptographically secure random bytes. */
    fun nextBytes(size: Int): ByteArray
}
```

```kotlin
// shared/src/androidMain/kotlin/crypto/SecureRandomProvider.android.kt
// SecureRandom is guaranteed on every JVM/Android target and is seeded by the OS CSPRNG.
actual class SecureRandomProvider actual constructor() {
    private val random = java.security.SecureRandom()

    actual fun nextBytes(size: Int): ByteArray {
        require(size > 0) { "size must be > 0" }
        return ByteArray(size).also(random::nextBytes)
    }
}
```

```kotlin
// shared/src/iosMain/kotlin/crypto/SecureRandomProvider.ios.kt
import kotlinx.cinterop.ExperimentalForeignApi
import kotlinx.cinterop.addressOf
import kotlinx.cinterop.convert
import kotlinx.cinterop.usePinned
import platform.posix.arc4random_buf

// Interop with C pointers is opt-in since Kotlin 1.9 — omitting this is a compile error,
// not a warning, and it is the single most common first Kotlin/Native build failure.
@OptIn(ExperimentalForeignApi::class)
actual class SecureRandomProvider actual constructor() {

    actual fun nextBytes(size: Int): ByteArray {
        // addressOf(0) throws on an empty array, so the guard is load-bearing, not decorative.
        require(size > 0) { "size must be > 0" }
        return ByteArray(size).also { bytes ->
            bytes.usePinned { pinned ->
                // Pinning stops the Kotlin/Native GC from moving the array while C writes into it.
                arc4random_buf(pinned.addressOf(0), size.convert())
            }
        }
    }
}
```

```kotlin
// A typealias actual: the platform type IS the implementation.
// commonMain
expect class PlatformUuid
expect fun randomUuid(): PlatformUuid

// androidMain
actual typealias PlatformUuid = java.util.UUID
actual fun randomUuid(): PlatformUuid = java.util.UUID.randomUUID()
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| `expect class` cannot be faked in tests | There is no interface to substitute. `commonTest` runs whichever `actual` belongs to the test target, so a test of `SecureRandomProvider` on JVM proves nothing about iOS. |
| A missing `actual` is invisible until that target compiles | Android-only CI is green while `iosArm64` has never been built. Add the target to CI or the guarantee is fictional. |
| `actual typealias` leaks the platform API surface | `actual typealias PlatformUuid = java.util.UUID` means Android callers can reach every `UUID` method, and iOS callers cannot. Common code stays honest only if you never rely on the extras. |
| Changing an `expect` signature silently breaks binary consumers | Regenerating the framework changes the exported ObjC header. An Xcode project linking a stale XCFramework compiles and then crashes with an unrecognized selector. |
| Extra `actual` enum constants force `else` branches | Adding `Department.Legal` on JVM makes every common `when (dept)` non-exhaustive. Exhaustiveness you thought you had is gone. |

> 🌍 **Real-world analogy:** Think of `expect` / `actual` as a **standardized wall socket blueprint in an architectural plan (`commonMain`)**. The architect draws "240V Power Outlet" (`expect class SecureRandomProvider`) so every room layout can plug appliances into it without knowing the country's wiring code. When the building is actually constructed in London (`compileDebugKotlinAndroid`) or Zurich (`compileKotlinIosArm64`), the local electrician installs the exact regional socket (`actual class SecureRandomProvider`) before the building inspector signs off. There is no adapter plug at runtime — the regional wiring is soldered directly into that country's binary during compilation.

#### Step-by-Step Dry Run: KMP `commonMain` (`expect`/`actual`) Compilation Across Android & iOS Targets

| Step | Build Task / Compiler Stage | Source Set Closure Inspected | Resolution of `expect class SecureRandomProvider` | Output Artifact Produced | What Fails If Violated |
|---:|---|---|---|---|---|
| **1** | K2 Frontend (`metadata` check) | `commonMain` only | Verifies `SecureRandomProvider.nextBytes(Int): ByteArray` signature syntax; no body allowed | `.knm` metadata klib for IDE analysis | Putting `java.security.SecureRandom` in `commonMain` fails immediately (unresolved symbol) |
| **2** | `./gradlew :shared:compileDebugKotlinAndroid` | `commonMain` + `androidMain` | Matches `expect` to `androidMain` `actual class` backed by `java.security.SecureRandom` | JVM `.class` files in `classes.jar` inside `.aar` (dexed later by the consuming app's D8/R8) | Signature mismatch (`Int` vs `Long`) fails Android compilation |
| **3** | `./gradlew :shared:compileKotlinIosArm64` (requires macOS host) | `commonMain` + `appleMain` + `iosMain` + `iosArm64Main` | Matches `expect` to `iosMain` `actual class` calling `arc4random_buf` inside `usePinned` | Kotlin IR → `.klib` archive for `iosArm64` | Missing `iosMain` `actual` or missing `@OptIn(ExperimentalForeignApi::class)` fails here (invisible on Linux-only CI!) |
| **4** | `./gradlew :shared:linkReleaseFrameworkIosArm64` | `iosArm64` `.klib`s + Kotlin/Native runtime + LLVM backend | Compiles IR to ARM64 machine code; generates Objective-C header (`Shared.h`) for exported symbols | `shared.framework` / `.xcframework` linked into Xcode | Exporting unbridged types or changing `expect` signatures breaks Swift callers at Xcode compile/link time |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "`expect`/`actual` is like an abstract class." | It is a *declaration-matching* mechanism resolved at compile time. There is no runtime polymorphism, no `super` call, and no way to swap the implementation. |
| "Use `expect class` for everything platform-specific." | Prefer `interface` + injection when you need test doubles, multiple implementations, or lifecycle control. Reserve `expect` for genuinely singular platform primitives. |
| "`actual` must be handwritten." | An existing type can satisfy it via `actual typealias`, and code generators (Room's `RoomDatabaseConstructor`) generate `actual`s for you. |
| "If `commonTest` passes, the shared code is correct." | `commonTest` executes per target. Correctness on the JVM says nothing about the Darwin `actual` unless the iOS test target is also run. |

### 8 · ✅❌ Pros & cons

| Approach | ✅ Pros | ❌ Cons |
|---|---|---|
| `expect fun` / small hooks | Minimal surface, trivially matched, cheap to delete | Free functions are hard to fake in tests |
| `expect class` | Feels like one type to common code; compiler-enforced | No test double; rigid to evolve; every signature change is an ObjC ABI change |
| `actual typealias` | Zero wrapper cost; reuses battle-tested platform types | Leaks the platform API; semantics must match *exactly* |
| `interface` + DI | Fakeable, swappable, lifecycle-aware, no compiler ceremony | One more constructor parameter; nothing forces a platform to provide it |

### 9 · 🎯 When to use / avoid

| Need | Use |
|---|---|
| A single OS primitive (secure random, UUID, epoch millis) | `expect fun` or `expect class` |
| Something you must fake in tests (storage, network, analytics) | `interface` in `commonMain` + platform implementations via DI |
| An existing platform type with identical semantics | `actual typealias` |
| A whole subsystem (persistence, HTTP) | A KMP library, not hand-rolled `expect`/`actual` |
| Anything with lifecycle or scoping | Injected interface — `expect class` has no lifecycle story |

### 10 · 🔍 How to observe it

```bash
# The only real verification: compile every target. Android-only builds prove nothing.
./gradlew :shared:compileKotlinIosArm64 :shared:compileKotlinIosSimulatorArm64 \
          :shared:compileDebugKotlinAndroid

# Run the shared tests per target — commonTest is executed once per target, not once.
./gradlew :shared:iosSimulatorArm64Test :shared:testDebugUnitTest

# See exactly what Swift will import after an expect/actual signature change.
./gradlew :shared:linkDebugFrameworkIosSimulatorArm64
cat shared/build/bin/iosSimulatorArm64/debugFramework/shared.framework/Headers/shared.h
```

### 11 · 📚 References
- Kotlin docs — expected and actual declarations (type aliases, expanded visibility, extra enum entries, expected annotations): <https://kotlinlang.org/docs/multiplatform/multiplatform-expect-actual.html>
- Kotlin docs — the source-set hierarchy that decides where an `actual` must live: <https://kotlinlang.org/docs/multiplatform/multiplatform-hierarchy.html>

---
## Kotlin/Native memory management

### 1 · In one line
✅ Kotlin/Native now uses a **JVM-like shared heap with a tracing garbage collector**; the old freezing/immutability model 🔵 that made concurrent shared code a minefield has been replaced.

### 2 · The problem it solves
The legacy model 🔵 enforced a rule at runtime: *an object graph reachable from more than one thread must be frozen, and a frozen object may never be mutated.* In practice that meant:

| Legacy symptom | Why it hurt |
|---|---|
| `InvalidMutabilityException` at runtime | The failure appeared on iOS only, often only under concurrency, often only in release. Nothing in the Kotlin source hinted at it. |
| Freezing was **transitive** | Freezing one small DTO froze everything it referenced. A logger caught in the graph froze your whole dependency tree. |
| Shared mutable state needed ceremony | `@ThreadLocal`, `@SharedImmutable`, `AtomicReference`, and `DetachedObjectGraph` were the standard toolkit for what is a plain `var` on the JVM. |
| Architecture was distorted | Teams avoided caches, avoided singletons, and pushed state into Swift — not because the design wanted it, but because the memory model punished it. |
| Interop was worse than it looked | A callback from Swift arriving on another thread could freeze a graph you were about to mutate. |

The net effect: **Android and iOS behaved differently for the same shared code**, which is the exact opposite of KMP's value proposition.

### 3 · Why it was designed this way
The original model chose *automatic safety by construction*: if nothing mutable is shared, there are no data races, and reference counting alone can manage memory without a tracing collector. It bought determinism and a small runtime.

It lost on ergonomics. Kotlin's whole appeal is that JVM habits transfer, and freezing broke that transfer at the worst possible moment. The replacement flips the trade: adopt a real tracing GC (accepting pauses and a larger runtime) so that **the same Kotlin means the same thing on every target**. Safety moves from "the runtime forbids it" to "you are responsible, exactly like on the JVM".

### 4 · 🏗️ How it works internally

| Aspect | Current behaviour |
|---|---|
| Heap | One shared heap; any thread may reach any object. |
| Collector | **Concurrent mark & sweep (CMS)**, non-generational. Runs on its own thread, triggered by memory-pressure heuristics or a timer. |
| Marking | Parallel across several threads — application threads, the GC thread, and optional marker threads all participate; marking runs concurrently with the app to shorten pauses. |
| Weak references | Processed concurrently; references to unmarked objects are nulled after marking completes. |
| Allocator | Kotlin/Native ships its own allocator: system memory is divided into pages swept independently, with page types specialised per allocation size. |
| Alternatives | `kotlin.native.binary.gc=pmcs` selects parallel-mark/concurrent-sweep; `gc=noop` disables collection (testing and short-lived programs only). |
| Manual trigger | `kotlin.native.internal.GC.collect()` forces a collection and waits for it. |

**Concurrency is now your problem, not the runtime's.** Removing freezing removed a *tax*, not a *guarantee*: data races, torn reads, and deadlocks are ordinary bugs again. Structured concurrency and explicit synchronisation are what keep shared code correct.

**Objective-C / Swift interop notes**

| Mechanism | Tag | What it does |
|---|---:|---|
| ObjC export | ✅ | The default: the framework exposes Objective-C headers that Swift imports. Kotlin `object` becomes a `shared` class property, `suspend` becomes a completion-handler method, sealed classes flatten. |
| `@ObjCName` | ✅/🟠 | Renames a Kotlin declaration in the exported header so Swift sees an idiomatic name. Use it on the boundary facade, not scattered through domain code. |
| Swift export | 🧪 | A newer path that emits Swift directly instead of routing through Objective-C, improving generics, enums, and error mapping. Treat as experimental. |
| Memory across the boundary | ✅ | Kotlin objects handed to Swift are ARC-retained; Swift objects held by Kotlin are tracked by the Kotlin GC. Retain cycles across the boundary are possible and are not collected. |

> 🟡 *Swift export and `@ObjCName` behaviour are still evolving — verify against current Kotlin release notes before designing an API around them.*

### 5 · Example

```kotlin
// shared/src/commonMain/kotlin/pricing/QuoteCache.kt
//
// Under the legacy freezing model this class was effectively unwritable in shared code:
// the moment a second thread reached `entries`, the graph was frozen and the next `put`
// threw InvalidMutabilityException on iOS while working perfectly on Android.
//
// Under the current memory manager the shared heap makes this ordinary code. The only
// remaining requirement is mutual exclusion — which the runtime never gave you for free.
class QuoteCache(private val maxEntries: Int = 64) {

    private val mutex = Mutex()
    private val entries = LinkedHashMap<String, Quote>()

    suspend fun put(basketId: String, quote: Quote) = mutex.withLock {
        if (entries.size >= maxEntries) {
            // LinkedHashMap preserves insertion order, so the first key is the oldest entry.
            entries.remove(entries.keys.first())
        }
        entries[basketId] = quote
    }

    suspend fun get(basketId: String): Quote? = mutex.withLock { entries[basketId] }
}
```

```kotlin
// shared/src/commonMain/kotlin/api/QuoteFacade.kt
//
// Broken for Swift consumers: a suspend function returning a sealed hierarchy exports as an
// opaque completion handler plus a base class Swift must downcast, and a thrown Kotlin
// exception surfaces as an NSError the caller almost never handles.
//
//   suspend fun quote(basketId: String): QuoteResult   // don't export this shape
//
// Fixed: flatten the boundary into plain, nullable-free values and never let an exception
// cross it. Domain code keeps its sealed types; only the facade is shaped for Swift.
class QuoteFacade(
    private val repository: PricingRepository,
    private val scope: CoroutineScope,
) {
    fun quote(
        basketId: String,
        onSuccess: (totalMinorUnits: Long, currency: String) -> Unit,
        onFailure: (code: String, message: String) -> Unit,
    ): Cancellable {
        val job = scope.launch {
            runCatching { repository.quote(basketId) }
                .onSuccess { onSuccess(it.totalMinorUnits, it.currency) }
                .onFailure { error ->
                    val code = if (error is QuoteExpiredException) "QUOTE_EXPIRED" else "UNKNOWN"
                    onFailure(code, error.message ?: code)
                }
        }
        // Swift needs an explicit cancellation handle; deinit on the iOS view model calls it.
        return Cancellable { job.cancel() }
    }
}

fun interface Cancellable {
    fun cancel()
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| GC pauses are real and land inside your iOS frame budget | A collection triggered during scrolling shows up as a dropped frame that Xcode's profiler attributes to "your" code. Signposts are the only honest way to attribute it. |
| The collector is non-generational | Workloads that allocate many short-lived objects (per-frame parsing, per-tick DTOs) get no nursery benefit. Reuse buffers on hot paths. |
| Kotlin↔Swift retain cycles are never collected | Kotlin holds a Swift closure, the closure captures the object holding the Kotlin reference. Neither ARC nor the Kotlin GC can break it. Use explicit cancellation handles. |
| `gc=noop` will happily "fix" a leak in a benchmark | It disables collection. Memory grows until the OS kills the app. Never ship it. |
| Uncaught Kotlin exceptions on a native thread terminate the process | There is no "uncaught exception handler swallows it" behaviour. Wrap boundary calls in `runCatching`. |
| Objects released from Swift are freed on the Kotlin GC's schedule | `deinit` timing is not deterministic for Kotlin-owned objects; do not use it to release scarce resources like file handles. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "The new memory manager makes Kotlin/Native thread-safe." | It removes the *freezing requirement*. Nothing about it prevents a data race; you now need the same discipline you use on the JVM. |
| "Kotlin/Native uses reference counting like Swift." | It uses a tracing concurrent mark-and-sweep collector with its own allocator. ARC only governs the Objective-C objects on the interop boundary. |
| "There is no GC pause because marking is concurrent." | Concurrent marking *shortens* pauses; it does not remove them. Measure with safepoint signposts before claiming otherwise. |
| "Freezing is still something I need to understand." | Only for archaeology: reading old sample code, old Stack Overflow answers, and pre-migration libraries. Do not design around it. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ With the current manager | ❌ Cost |
|---|---|---|
| Programming model | Same object model as the JVM; JVM habits transfer | Same race conditions as the JVM; the runtime no longer forbids them |
| Architecture | Shared caches, singletons, and mutable state holders are viable | You must choose and enforce a synchronisation strategy |
| Performance | Concurrent marking keeps pauses short | Non-generational GC penalises high allocation churn; runtime + GC add to binary size |
| Interop | Objects flow both ways without freeze ceremony | Cross-language retain cycles are undetectable by either collector |
| Debuggability | GC pauses observable as Instruments signposts | Requires a compiler flag and Xcode; not visible from Android tooling at all |

### 9 · 🎯 When to use / avoid

| Situation | Guidance |
|---|---|
| Shared mutable cache or state holder | ✅ Fine now — guard it with `Mutex` or confine it to one dispatcher |
| Hot per-frame allocation in shared code | 🟠 Reuse buffers; a non-generational collector will not absorb the churn for you |
| Long-running background pipeline in `commonMain` | ✅ Use structured concurrency; never `GlobalScope`, which no owner can cancel from Swift |
| Tuning GC because latency is suspect | 🟠 Measure with signposts first; only then consider `gc=pmcs` |
| Disabling GC for a "quick win" | 🔺 `gc=noop` is for tests and short-lived tools only |

### 10 · 🔍 How to observe it

```properties
# gradle.properties — emit safepoint signposts so GC pauses appear in Xcode Instruments.
kotlin.native.binary.enableSafepointSignposts=true

# Alternative collector if CMS behaves badly for your workload.
# kotlin.native.binary.gc=pmcs
```

Then in Xcode: **Product → Profile (⌘I) → os_signpost**, and configure the instrument with
subsystem `org.kotlinlang.native.runtime` and category `safepoint`. Each recorded event is one
GC pause, so you can line pauses up against a visible hitch.

```kotlin
// Force a collection at a known point to prove whether a hitch is GC-related.
kotlin.native.internal.GC.collect()
```

GC logging is enabled with a compiler option and is currently written to `stderr`, which on iOS
means the Xcode console.

### 11 · 📚 References
- Kotlin docs — Kotlin/Native memory management (CMS collector, allocator, `gc` binary options, signpost monitoring): <https://kotlinlang.org/docs/native-memory-manager.html>

---

## KMP libraries

### 1 · In one line
✅ A library is usable in `commonMain` **only if it publishes a multiplatform artifact with Gradle metadata for your targets** — everything else needs a wrapper, and that wrapper is the real adoption cost.

### 2 · The problem it solves
Shared logic is worthless without shared plumbing. If `commonMain` cannot do HTTP, JSON, persistence, or key/value storage, every use case degrades into an `expect`/`actual` sandwich and you have written more platform code than you removed. The KMP library ecosystem exists so that the *boring 80 %* of an app — network, serialization, database, settings, DI — lives in common code.

### 3 · Why it was designed this way
Gradle Module Metadata is the mechanism: a KMP publication declares one root module plus per-target variants (`androidRelease`, `iosArm64`, `jvm`, …). Gradle resolves the variant matching your target. This is why "add the dependency and it works" is true for KMP-published libraries and silently false for JVM-only ones — resolution simply finds no matching variant for `iosArm64`.

### 4 · 🏗️ How it works internally
Current status, with honest tags:

| Library | Tag | KMP role | Honest note |
|---|---:|---|---|
| **Ktor Client** | ✅ | HTTP in `commonMain`; one engine per target | You must add the engine per source set: OkHttp on Android, Darwin on iOS, CIO/JS elsewhere. Forgetting one is a link/runtime failure on that target only. |
| **kotlinx.serialization** | ✅ | Compile-time (KSP-free, compiler-plugin) JSON/CBOR/ProtoBuf | Reflection-free by design, which is exactly why it works on Kotlin/Native. |
| **kotlinx-coroutines** | ✅ | Shared async primitives across all targets | `Dispatchers.Main` availability depends on the target; test dispatchers must be injected. |
| **kotlinx-datetime** | ✅ | `Instant`, `LocalDate`, time zones in common code | Smaller surface than `java.time`; some formatting still belongs on the platform. |
| **Okio** | ✅ | Multiplatform I/O, `FileSystem`, `Path`, buffers | The dependency other KMP libraries lean on; very stable. |
| **SQLDelight** | ✅ | SQL-first shared database, typesafe generated APIs | You own schema migrations explicitly; there is no auto-migration helper. |
| **Room KMP** | ✅ | AndroidX relational persistence in `commonMain` | Ships under the **`androidx.room3`** artifact group (`room3-runtime`, `room3-compiler`) with the `androidx.room3` Gradle plugin, paired with `androidx.sqlite:sqlite-bundled`. Entities, DAOs, and `@Database` live in `commonMain`; only the builder is per-platform. |
| **DataStore KMP** | ✅ | `androidx.datastore:datastore` and `datastore-preferences` in `commonMain` | Both the typed and Preferences flavours resolve for common code; **only instance creation is platform-specific** (`FileStorage` on Android, `OkioStorage` on iOS, `WebLocalStorage`/`WebSessionStorage` on web). |
| **Coil 3** | ✅/🟠 | KMP image loading, integrates with Compose Multiplatform | Strongest on Android/desktop; validate iOS behaviour for your image mix. |
| **Koin** | 🟠 | KMP-friendly service locator | Graph errors are runtime errors. Add a startup test that resolves every root definition on every target. |
| **kotlin-inject** | 🧪 | Compile-time DI via KSP for KMP | Compile-time safety is the draw; smaller ecosystem than Koin. |
| **Multiplatform Settings** | 🟠 | Thin key/value wrapper over `SharedPreferences`/`NSUserDefaults` | Simpler than DataStore, but no transactions and no `Flow`-first API. Prefer DataStore KMP for new code. |
| **Firebase (community wrappers)** | 🟠/🧪 | Common-code access to Firebase | Official Firebase SDKs are platform-first. Wrappers lag upstream releases; you inherit that lag. |

> 🟡 *Version numbers move fast — verify current artifact coordinates against the linked AndroidX and library docs before pinning.*

### 5 · Example
Room KMP and DataStore KMP in `commonMain`, with only the builders per platform:

```kotlin
// shared/src/commonMain/kotlin/db/AppDatabase.kt
@Database(entities = [TodoEntity::class], version = 1)
@ConstructedBy(AppDatabaseConstructor::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun todoDao(): TodoDao
}

// Room's compiler generates the `actual` object for every target, which is why the
// "expected object has no actual declaration" warning is suppressed rather than fixed.
@Suppress("KotlinNoActualForExpect")
expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase> {
    override fun initialize(): AppDatabase
}

@Dao
interface TodoDao {
    @Insert suspend fun insert(item: TodoEntity)
    @Query("SELECT * FROM TodoEntity") fun getAllAsFlow(): Flow<List<TodoEntity>>
}

@Entity
data class TodoEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val title: String,
    val content: String,
)
```

```kotlin
// shared/src/androidMain/kotlin/db/Database.android.kt
fun getDatabaseBuilder(context: Context): RoomDatabase.Builder<AppDatabase> {
    val appContext = context.applicationContext
    val dbFile = appContext.getDatabasePath("todo.db")
    return Room.databaseBuilder<AppDatabase>(context = appContext, name = dbFile.absolutePath)
}

// shared/src/iosMain/kotlin/db/Database.ios.kt
@OptIn(ExperimentalForeignApi::class)
fun getDatabaseBuilder(): RoomDatabase.Builder<AppDatabase> =
    Room.databaseBuilder<AppDatabase>(name = documentDirectory() + "/todo.db")

@OptIn(ExperimentalForeignApi::class)
private fun documentDirectory(): String {
    val documentDirectory = NSFileManager.defaultManager.URLForDirectory(
        directory = NSDocumentDirectory,
        inDomain = NSUserDomainMask,
        appropriateForURL = null,
        create = false,
        error = null,
    )
    return requireNotNull(documentDirectory?.path)
}
```

```kotlin
// shared/src/commonMain/kotlin/settings/DataStoreFactory.kt
// The DataStore API itself is common; only Storage construction differs per platform.
internal const val DATA_STORE_FILE_NAME = "user.preferences_pb"

fun createDataStore(storage: Storage<Preferences>): DataStore<Preferences> =
    DataStoreFactory.create(storage = storage)
```

```kotlin
// Root build file: KSP must be wired per target, or the Room compiler simply never runs
// for that target and you get a missing-actual error with a confusing message.
dependencies {
    add("kspAndroid", libs.androidx.room3.compiler)
    add("kspIosArm64", libs.androidx.room3.compiler)
    add("kspIosSimulatorArm64", libs.androidx.room3.compiler)
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| A JVM-only dependency is not a compile error in `commonMain` — it is a *resolution* error | Gradle reports "no matching variant" for `iosArm64` with a wall of attribute mismatch text. Read the attribute list, not the first line. |
| Ktor engines are per-source-set | `commonMain` gets `ktor-client-core` only. Missing `ktor-client-darwin` in `iosMain` produces "no engine found" **at runtime on device**, not at build time. |
| Room KMP requires KSP registration for **every** target | Adding `iosArm64()` later without adding `kspIosArm64` leaves that target without generated code. |
| DataStore's file path is the platform seam | Android uses `Context.filesDir`; iOS uses `NSDocumentDirectory`. Put the path logic in the `actual`, not in a shared string constant. |
| Koin failures are startup crashes on one platform | A definition registered only in the Android module resolves fine on Android and throws `NoDefinitionFoundException` on the first iOS screen. |
| Adding a KMP library can pull in `kotlinx-atomicfu` or Okio transitively | Harmless on Android, but it grows the iOS framework binary. Check `linkReleaseFrameworkIosArm64` output size after each addition. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "If it is written in Kotlin it works in `commonMain`." | Kotlin source is irrelevant; what matters is whether the *publication* has variants for your targets. Retrofit is Kotlin-friendly and firmly JVM-only. |
| "Room is Android-only." | Room publishes multiplatform artifacts under `androidx.room3`; `@Entity`, `@Dao`, and `@Database` live in `commonMain`, with only the database builder per platform. |
| "DataStore KMP is Preferences-only." | Both `androidx.datastore:datastore` (typed, serializer-based) and `datastore-preferences` resolve in `commonMain`. |
| "SQLDelight and Room are interchangeable." | SQLDelight generates Kotlin *from* SQL and gives you full control of migrations; Room generates SQL *from* annotations and brings AndroidX migration tooling. Different failure modes, not different syntax. |
| "Multiplatform Settings replaces DataStore." | It wraps `SharedPreferences`/`NSUserDefaults` — synchronous, untyped, no transactional guarantees. It is a convenience, not an equivalent. |

### 8 · ✅❌ Pros & cons

| Choice | ✅ Pros | ❌ Cons |
|---|---|---|
| Ktor + kotlinx.serialization | One HTTP+JSON stack for every target; reflection-free so Kotlin/Native works | Engine per target; interceptor ecosystem smaller than OkHttp's; you re-implement some OkHttp conveniences |
| Room KMP | Familiar AndroidX API, migration tooling, compile-time query verification | KSP wiring per target; newer artifact group to migrate to; build time grows with codegen |
| SQLDelight | Explicit SQL, typesafe generated APIs, long KMP track record | You own every migration; no `@Query` compile-time convenience for Android-only teams |
| DataStore KMP | `Flow`-based, transactional, typed; one API on all targets | Instance construction is per platform; larger dependency than a settings wrapper |
| Koin | Works everywhere, minimal setup, KMP-first | No compile-time graph verification — errors are first-launch crashes |
| kotlin-inject | Compile-time verified graph in common code | Smaller ecosystem; KSP configuration per target |

### 9 · 🎯 When to use / avoid

| Need | Put it in `commonMain` with | Keep platform-specific when |
|---|---|---|
| HTTP | Ktor Client | You need OkHttp interceptors, certificate pinning tooling, or an existing Retrofit surface on Android only |
| JSON | kotlinx.serialization | A legacy contract depends on Moshi/Gson behaviour you cannot reproduce |
| Relational storage | Room KMP or SQLDelight | The database is Android-only and already has Room migrations you will not port |
| Key/value | DataStore KMP | You only need two booleans and do not want the dependency |
| Dates | kotlinx-datetime | You need locale-aware *formatting*, which belongs near the UI on each platform |
| DI | Koin (fast) or kotlin-inject (safe) | The Android app already uses Hilt — keep Hilt in `:app` and expose plain factories from `:shared` |
| Firebase | ❌ not `commonMain` | Always — call the official SDK from each platform behind a common interface |

### 10 · 🔍 How to observe it

```bash
# Does this dependency actually resolve for iOS, or only for Android?
./gradlew :shared:dependencies --configuration iosArm64CompileKlibraries
./gradlew :shared:dependencies --configuration androidDebugCompileClasspath

# Inspect a published module's variants before adding it — no variant, no commonMain.
curl -s https://repo1.maven.org/maven2/io/ktor/ktor-client-core/<version>/ktor-client-core-<version>.module \
  | jq '.variants[].name'

# Did a new dependency grow the iOS binary?
./gradlew :shared:linkReleaseFrameworkIosArm64
du -sh shared/build/bin/iosArm64/releaseFramework/shared.framework
```

### 11 · 📚 References
- Android Developers — Room in Kotlin Multiplatform projects: <https://developer.android.com/kotlin/multiplatform/room>
- Android Developers — DataStore in Kotlin Multiplatform projects: <https://developer.android.com/kotlin/multiplatform/datastore>
- Android Developers — Jetpack support for Kotlin Multiplatform: <https://developer.android.com/kotlin/multiplatform>

---
## Compose Multiplatform

### 1 · In one line
✅/🟠 Compose Multiplatform is **JetBrains' extension of Google's Jetpack Compose to non-Android targets** — same compiler, same runtime, same `@Composable` APIs — with iOS stable since the 1.8 release and web still 🧪.

### 2 · The problem it solves
Sharing logic still leaves the most expensive layer duplicated. A settings screen, an onboarding flow, or an internal admin tool is pure boilerplate on both platforms — same fields, same validation, same layout, written twice by two people who then diverge on spacing. CMP lets a Kotlin-heavy team write those screens once while keeping the option of native UI where it matters.

### 3 · Why it was designed this way
Compose was architected in two halves from the start: the **runtime** (a general-purpose tree-diffing and state system that knows nothing about Android) and the **UI layer** (`Modifier`, layout, drawing, input). Only the second half is Android-bound. JetBrains reused the first half unchanged and reimplemented the second on Skia.

That single decision explains everything else:

- Your `@Composable` functions, `remember`, `derivedStateOf`, and recomposition semantics are **identical** — they are the shared runtime.
- Rendering, text input, and accessibility are **reimplemented**, so they are where the platform differences live.
- Android-only APIs (anything taking a `Context`, `painterResource(R.drawable.…)`, `WindowInsets` Android specifics) simply do not exist in common code.

### 4 · 🏗️ How it works internally

| Target | Tag | How it renders | What is genuinely different |
|---|---:|---|---|
| Android | ✅ | Jetpack Compose, Google-maintained | This is the reference implementation |
| Desktop (JVM) | ✅ | Skia via Swing/AWT window | Mature; menus, windowing, and mouse semantics are desktop-specific APIs |
| iOS | ✅ | Skia canvas hosted in a `UIViewController` | Not Core Animation — so UIKit blur/animation interop and SwiftUI transitions are not free |
| Web / Wasm | 🧪 | Kotlin/Wasm + canvas | Evolving quickly; text selection, SEO, and accessibility are the weak points |

- The **iOS entry point** is a `UIViewController` factory that Swift instantiates — the Kotlin UI is a child controller inside a normal iOS app, not a replacement for it.
- **Resources** use CMP's own mechanism: files under `composeResources/` generate a `Res` object, and you read them with `stringResource(Res.string.…)` / `painterResource(Res.drawable.…)`. `R.string` does not exist in common code.
- **Navigation** is the least settled area. AndroidX Navigation has multiplatform artifacts, and Decompose and Voyager are widely used alternatives.

> 🟡 *Navigation and web/Wasm status change release-to-release — verify against current Compose Multiplatform release notes before committing an architecture.*

| Layer | Share it? | Why |
|---|---:|---|
| Domain, use cases, DTOs | ✅ | The reason KMP exists |
| Networking, serialization, persistence | ✅ | Ktor, kotlinx.serialization, Room/SQLDelight all resolve in `commonMain` |
| Design tokens (colour, spacing, type scale) | ✅ | Pure data; shares perfectly even if the widgets do not |
| State holders / `ViewModel` | 🟠 | `lifecycle-viewmodel` has multiplatform artifacts, but scope ownership differs per platform |
| Whole screens | 🟠 | Works when the product accepts one UX; forms and lists share best |
| Navigation | 🟠/🧪 | Verify current status; the back gesture and deep links are platform contracts |
| Camera, maps, payments, permissions, share sheets | ❌ | Platform UI and platform APIs — expose them through an interface |

### 5 · Example

```kotlin
// shared/src/commonMain/kotlin/ui/QuoteScreen.kt
// Identical Compose runtime semantics on every target: same recomposition, same remember.
@Composable
fun QuoteScreen(state: QuoteUiState, onRefresh: () -> Unit) {
    Column(Modifier.fillMaxSize().padding(16.dp)) {
        Text(
            text = state.formattedTotal,
            // Resources come from the generated Res object, NOT from R.string.
            style = MaterialTheme.typography.headlineMedium,
        )
        Spacer(Modifier.height(8.dp))
        Button(onClick = onRefresh) { Text(stringResource(Res.string.refresh_quote)) }
    }
}
```

```kotlin
// shared/src/iosMain/kotlin/ui/MainViewController.kt
// The iOS entry point. Swift calls this and embeds the result like any child controller —
// which is exactly why "we share Compose so we need zero Swift" is false.
fun MainViewController(): UIViewController = ComposeUIViewController {
    AppTheme { QuoteScreen(state = viewModel.state.collectAsState().value, onRefresh = viewModel::refresh) }
}
```

```swift
// iosApp/ContentView.swift — the Swift side is small but never zero.
struct ComposeView: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> UIViewController { MainViewControllerKt.MainViewController() }
    func updateUIViewController(_ controller: UIViewController, context: Context) {}
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| "iOS is stable" describes the renderer and core APIs, not every affordance | Text input/IME edge cases, accessibility tree fidelity, system text sizing, and native gesture conflicts are still where bugs are found. Test on device, not just Simulator. |
| Skia rendering is not Core Animation | UIKit blur/vibrancy, SwiftUI transitions, and some `UIView` interop patterns are unavailable or must be composed at the hosting-controller level. |
| Android-only Compose APIs silently do not exist in `commonMain` | Anything taking a `Context`, `LocalConfiguration`, or Android `WindowInsets` specifics must move to `androidMain` or behind an interface. |
| Resource lookup differs from Android's resource system | No qualifier directories in the Android sense, no `R` class; localisation and RTL still need a per-platform review. |
| Compose UI tests on iOS run through the Kotlin/Native test runner | Your existing Android instrumentation test infrastructure does not carry over; budget for a second test pipeline. |
| Shared `ViewModel` lifetime is not automatic | Android ties scope to `ViewModelStoreOwner`; on iOS you own cancellation explicitly or coroutines outlive the screen. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Compose Multiplatform is made by Google." | Jetpack Compose is Google's, for Android. Compose Multiplatform is JetBrains', extending it to iOS, desktop, and web. They share the compiler and runtime. |
| "iOS stable means production-ready for any app." | Stable means API and renderer commitments. Accessibility depth, IME behaviour, and platform-feel work remain your responsibility. |
| "We share Compose UI so we need zero Swift." | The app entry point, push notifications, permission prompts, deep links, App Store integration, and the hosting controller are all Swift/UIKit. |
| "Compose Multiplatform performance is worse because it is not native." | It compiles to native code via Kotlin/Native and renders through Skia. The realistic risks are GC pauses and over-recomposition — the same risks as on Android. |
| "Sharing UI is the goal of KMP." | It is one option. Most production KMP shares logic and keeps UI native, deliberately. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Velocity | One implementation of forms, lists, settings, onboarding | Every platform-feel difference becomes a ticket you now own |
| Consistency | Design system and tokens implemented once | "Consistent" can mean "wrong on both platforms" if native conventions are ignored |
| Skills | Android engineers become productive on iOS UI immediately | iOS engineers must adopt Gradle, Kotlin, and Android Studio |
| Binary | No separate UI runtime beyond Skia + Kotlin/Native | Adds meaningfully to iOS app size versus a logic-only shared framework |
| Testing | Compose testing APIs are shared | A second test runner and a second device farm lane |
| Risk | Desktop and Android are mature | Web/Wasm is 🧪; navigation choice is not yet obvious |

### 9 · 🎯 When to use / avoid

| Use Compose Multiplatform when | Use native UI per platform when |
|---|---|
| Internal tools, admin apps, or a desktop companion | The app is a flagship consumer product judged on platform feel |
| Onboarding, settings, forms — high boilerplate, low platform nuance | Camera, maps, media, or gesture-heavy screens |
| The team is Kotlin-heavy and iOS engineers have agreed | The iOS team owns the UI layer and prefers SwiftUI |
| The design system is custom, not Material-vs-HIG | Accessibility is contractual (public sector, healthcare) and unverified on CMP |
| You want to prove the model on one screen first | You need CarPlay, Widgets, App Intents, or Spotlight — all native-only surfaces |

### 10 · 🔍 How to observe it

```bash
# Android: normal Compose tooling still applies to shared composables.
#   Layout Inspector · Compose recomposition counts in Android Studio
#   ./gradlew :app:assembleRelease + Compose compiler metrics for stability reports

# iOS: Xcode's view hierarchy debugger shows ONE hosting view — the Compose tree is drawn
# into a Skia canvas, so it is invisible there. Debug through Compose instead:
./gradlew :shared:iosSimulatorArm64Test        # Compose UI tests via the Kotlin/Native runner
```

Use `Modifier.semantics { }` deliberately: on iOS the semantics tree is not just for testing,
it is the input to the accessibility bridge. If the semantics are wrong, VoiceOver is wrong.

### 11 · 📚 References
- Kotlin docs — relationship between Compose Multiplatform and Jetpack Compose (platform matrix, Android-only components): <https://kotlinlang.org/docs/multiplatform/compose-multiplatform-and-jetpack-compose.html>
- JetBrains publishes the per-release stability status in the Compose Multiplatform release notes and the `JetBrains/compose-multiplatform` GitHub releases page — check those for current target status.

---

## KMP adoption strategy & real costs

### 1 · In one line
🟢 Adopt KMP bottom-up — **data and domain first, UI native** — because the shared surface you create is a contract two teams must maintain, and the exit cost grows with it.

### 2 · The problem it solves
Most failed KMP adoptions fail the same way: a team shares too much too early, discovers that the iOS engineers cannot debug it, and reverts after three months. A staged strategy exists because *un-sharing* is far harder than sharing: once both apps call `SharedRepository.quote()`, removing it means rewriting the iOS call sites too.

### 3 · Why it was designed this way
KMP is deliberately additive rather than a framework. That means adoption strategy is *your* design work, not the tool's. The staging rule follows from where the platform seams actually are:

- **Data/domain has the fewest platform touch-points** — no `Context`, no lifecycle, no UI thread. The bridge stays narrow.
- **Every shared API becomes an exported Objective-C symbol.** A narrow, stable API means a stable ABI. A wide one means iOS rebuilds on every domain refactor.
- **The build cost is proportional to shared module count and size.** Small modules keep incremental builds and Kotlin/Native link steps manageable.

### 4 · 🏗️ How it works internally

**Module shape that survives contact with two teams:**

| Module | Contents | Exported to Swift? |
|---|---|---|
| `:shared:core` | `Result` types, `EpochClock`, dispatcher providers, logging interface | Minimal — types only |
| `:shared:network` | Ktor client, serializers, DTOs, error mapping | ❌ internal |
| `:shared:database` | Room/SQLDelight, DAOs, migrations | ❌ internal |
| `:shared:domain` | Use cases, validation, policies | ❌ internal |
| `:shared:api` | The **only** module Swift imports: facades, plain value types, callbacks | ✅ the whole ABI |
| `:app` (Android) | Compose UI, Hilt, permissions, WorkManager | n/a |
| `iosApp` | SwiftUI/UIKit consuming the framework | n/a |

Funnelling the export through one `:shared:api` module means an internal refactor does not change the ObjC header, which is what keeps iOS builds from breaking on unrelated commits.

**iOS integration mechanisms:**

| Mechanism | Tag | How it works | Cost |
|---|---:|---|---|
| Direct Gradle task (`embedAndSignAppleFrameworkForXcode`) | ✅ | An Xcode Run Script phase invokes Gradle and embeds the framework | Best for local dev; couples Xcode builds to a working Gradle setup on every Mac |
| **XCFramework** | ✅ | `XCFramework("Shared")` bundles device + simulator slices into one artifact | CI must build, version, sign, and publish it; consumers can drift onto a stale binary |
| CocoaPods | ✅/🟠 | The Kotlin CocoaPods plugin publishes a pod | Familiar in older iOS projects; adds pod tooling and a generated workspace |
| Swift Package Manager | ✅/🟠 | Publish the XCFramework as a binary target in a Swift package | The modern Apple workflow; needs a checksum/versioning pipeline you build yourself |

### 5 · Example

```kotlin
// shared/build.gradle.kts — produce one XCFramework covering device + simulator slices.
import org.jetbrains.kotlin.gradle.plugin.mpp.apple.XCFramework

kotlin {
    androidTarget()

    val xcf = XCFramework("Shared")
    listOf(iosArm64(), iosSimulatorArm64(), iosX64()).forEach { target ->
        target.binaries.framework {
            baseName = "Shared"
            // Static linking avoids a dynamic-framework load at startup and usually wins on
            // launch time; it costs you incremental link speed during local iteration.
            isStatic = true
            xcf.add(this)
        }
    }
}
```

```kotlin
// :shared:api — the entire Swift-facing surface. Everything else is `internal`.
//
// Broken: exporting domain types directly.
//   suspend fun quote(basketId: String): QuoteResult    // sealed + suspend + throws
// Swift sees a completion handler, a base class it must downcast, and an NSError on failure.
//
// Fixed: one flat DTO, one explicit error code, one cancellation handle.
data class QuoteView(val total: String, val currency: String, val expired: Boolean)

class QuoteApi internal constructor(
    private val repository: PricingRepository,
    private val scope: CoroutineScope,
) {
    fun observe(basketId: String, onChange: (QuoteView) -> Unit): Cancellable {
        // StateFlow is consumed here, not by Swift: raw Flow collection from Swift needs a
        // bridging layer and is the single most common source of "the iOS app hangs" reports.
        val job = repository.quotes(basketId)
            .map { QuoteView(it.formatted(), it.currency, expired = false) }
            .onEach(onChange)
            .launchIn(scope)
        return Cancellable { job.cancel() }
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| What breaks | Mechanism | Fix |
|---|---|---|
| **Build time doubles or worse** | Every shared module compiles for JVM *and* runs a full LLVM compile + link per iOS ABI. A 4 s JVM module becomes 12–20 s clean. | Split into small modules; keep compiler plugins out of `commonMain` unless needed; cache Kotlin/Native artefacts and the konan directory in CI. |
| **XCFramework CI friction** | The `.xcframework` must be built, signed, versioned, and delivered. An iOS engineer who opens Xcode before Gradle finishes links a *stale* binary that compiles and then crashes. | Automate in CI, publish versioned artefacts to a binary repo, and give iOS a single `make framework` script. Use `embedAndSignAppleFrameworkForXcode` for local loops only. |
| **Xcode debugger opacity** | Kotlin frames arrive through the ObjC bridge; symbolication maps to Kotlin/Native IR names, and a Kotlin exception surfaces as an opaque `NSError` or a bare `SIGABRT`. | Never let exceptions cross the boundary — wrap in `runCatching` and return typed error codes. Log Kotlin-side context before converting. |
| **A library has no `commonMain` artifact** | Gradle finds no variant for `iosArm64` and fails with an attribute-mismatch wall of text. | Audit dependencies *before* adopting. Wrap platform-only SDKs behind a small `commonMain` interface — small enough to delete when a KMP artifact ships. |
| **`Flow` consumption from Swift hangs** | Swift has no native `Flow`; collecting requires a bridge, and collecting on the main queue without scope management deadlocks or leaks. | Do not export `Flow`. Export `suspend`-free callback subscriptions that return an explicit `Cancellable`, cancelled from the iOS view model's `deinit`. |
| **CI only builds Android** | `actual` mismatches, missing Darwin engines, and export errors are invisible on Linux agents. | A macOS lane running `linkDebugFrameworkIosArm64` + `iosSimulatorArm64Test` on every PR is the minimum. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "KMP adoption is reversible at any time." | The exit cost equals the exported surface. Reverting means rewriting every Swift call site. Keep the surface small precisely so that reversal stays possible. |
| "Sharing validation logic is zero-risk." | Validation that touches locale, number formatting, or time zones needs deliberate `actual` design, or the two platforms produce different results from "shared" code. |
| "Start with a proof-of-concept screen." | A shared screen exercises the hardest part (UI, lifecycle, resources) and the least valuable part. Start with a use case that has real duplicated logic. |
| "The iOS team can adopt it later." | They adopt it the day the first framework lands, because they own the build integration. Involve them before the first line of shared code. |
| "One big `:shared` module is simpler." | It is simpler until every domain change triggers a full Kotlin/Native relink and every iOS build waits on it. |

### 8 · ✅❌ Pros & cons

| Cost centre | Where it shows up | Mitigation |
|---|---|---|
| Clean build time | 3–5× per shared module versus JVM-only | Small modules; CI caching of `~/.konan` and build cache |
| CI spend | macOS runners are the expensive tier | Run the iOS lane on PRs touching `:shared` only; nightly full matrix |
| Onboarding | Two toolchains, two IDEs, one shared owner | Written runbook; a `make` target per common task |
| Debugging | Kotlin frames in Xcode are degraded | Typed error codes at the boundary; structured logging on the Kotlin side |
| API design | Every export is an ABI commitment | Funnel everything through one `:shared:api` module |
| Library gaps | Wrapper debt for platform-only SDKs | Audit before adopting; keep wrappers deletable |

### 9 · 🎯 When to use / avoid

| Adopt KMP when | Do this instead when |
|---|---|
| Complex domain logic is duplicated and diverging today | Only DTOs are shared — generate them from the API schema |
| iOS engineers have agreed and will own the integration | iOS has no bandwidth — a shared module nobody consumes is pure cost |
| You can start with `:shared:domain` and one use case | You are planning a simultaneous rewrite of both apps |
| CI can run a macOS lane | Build times are already a crisis with no tooling owner |
| Your critical SDKs have KMP artefacts or thin seams | A central SDK (DRM, payments, mapping) is platform-only and dominates the codebase |

### 10 · 🔍 How to observe it

```bash
# Where does the build time actually go? Use the profile report, not intuition.
./gradlew :shared:api:assemble --profile
./gradlew --scan :shared:linkReleaseFrameworkIosArm64

# Is the cache working in CI? (Kotlin/Native artefacts live in ~/.konan)
./gradlew :shared:linkDebugFrameworkIosArm64 --info | grep -iE "from cache|up-to-date"

# What is the exported ABI right now? Diff this in code review; it is your Swift contract.
./gradlew :shared:api:linkDebugFrameworkIosArm64
diff <(git show HEAD~1:api-surface.txt) \
     shared/api/build/bin/iosArm64/debugFramework/Shared.framework/Headers/Shared.h
```

### 11 · 📚 References
- Android Developers — Kotlin Multiplatform (Jetpack support and adoption guidance): <https://developer.android.com/kotlin/multiplatform>
- Kotlin docs — hierarchical project structure (module and source-set design): <https://kotlinlang.org/docs/multiplatform/multiplatform-hierarchy.html>

---

## KMP vs the alternatives

### 1 · In one line
🟠 The choice is not "which framework is best" but **which layer you are willing to share** — logic only (KMP), logic + UI (Compose Multiplatform, Flutter, React Native), or nothing (native).

### 2 · The problem it solves
Every cross-platform decision is really a hiring, ownership, and risk decision wearing a technical costume. Teams that evaluate only benchmarks pick a stack that no one on the team can maintain in two years. A fair comparison has to price in team skills, hiring pool, platform-integration depth, and what happens when the vendor changes direction.

### 3 · Why it was designed this way
The options differ in *where they cut the stack*:

- **Flutter** replaces the entire UI layer with its own rendering engine, so it owns pixels and gets consistency at the cost of platform fidelity and engine binary size.
- **React Native** keeps platform widgets and drives them from JavaScript, so it gets native components at the cost of a bridge/JSI boundary and dependency-quality variance.
- **KMP** does not touch UI at all, so it gets full native fidelity at the cost of writing UI twice.
- **Compose Multiplatform** is Flutter's cut line with Kotlin's language and KMP's logic sharing.

### 4 · 🏗️ How it works internally

| Approach | Language | UI layer | Platform access | Hiring | Long-term risk |
|---|---|---|---|---|---|
| **Native Android + native iOS** | Kotlin + Swift | Platform toolkits | Direct, day-one for new APIs | Easiest for both | Duplicated logic; two-team cost forever |
| **KMP (shared logic)** | Kotlin + Swift | Platform toolkits | Direct | Good Android pool; needs iOS buy-in | Build/tooling complexity; Kotlin/Native maturity |
| **Compose Multiplatform** | Kotlin | Compose on Skia | Via Kotlin interop + platform hosts | Kotlin pool; iOS devs must retrain | Newer on iOS; navigation/web still settling |
| **Flutter** | Dart | Flutter engine (Skia/Impeller) | Platform channels + plugins | Large pool | Engine size; plugin quality; Dart is a single-purpose skill |
| **React Native** | JS/TS | Platform widgets via JSI/Fabric | Native modules | Largest pool | Architecture migration churn; dependency quality varies wildly |
| **Web / PWA** | Web | Browser | Web APIs only | Largest pool | Capability gaps: background work, widgets, deep OS integration |

The honest summary: **none of these removes native work.** Camera, Bluetooth, audio routing, push notifications, widgets, background execution, and every new OS API require native code in *all* of them. The frameworks differ in how much they let you avoid, not whether.

### 5 · Example
The escape hatch looks almost identical in every stack — a native handler behind a string-keyed channel. This is Flutter's Android side, and its shape is the reason "we will just use platform channels" is a bigger commitment than it sounds:

```kotlin
// android/app/src/main/kotlin/.../MainActivity.kt — the Flutter Android embedding.
class MainActivity : FlutterActivity() {

    override fun configureFlutterEngine(flutterEngine: FlutterEngine) {
        super.configureFlutterEngine(flutterEngine)

        MethodChannel(flutterEngine.dartExecutor.binaryMessenger, "app/biometrics")
            .setMethodCallHandler { call, result ->
                when (call.method) {
                    // Every method is a string. There is no compile-time contract between
                    // Dart and Kotlin: a typo here is a runtime MissingPluginException,
                    // and this exact code must be written again in Swift for iOS.
                    "canAuthenticate" -> {
                        val status = BiometricManager.from(this)
                            .canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG)
                        result.success(status == BiometricManager.BIOMETRIC_SUCCESS)
                    }
                    else -> result.notImplemented()
                }
            }
    }
}
```

Contrast with KMP: the same capability is a Kotlin `interface` in `commonMain` with compile-time-checked `actual` implementations, and no string keys anywhere.

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| Flutter ships its engine in your binary | The engine is not tree-shakeable out of an app that uses Flutter; budget the download-size increase before, not after, the decision. |
| React Native's newer architecture is not universal | Libraries must opt into JSI/Fabric. Mixing old- and new-architecture modules in one app produces subtle threading and rendering bugs that are hard to attribute. |
| Platform channels are an untyped boundary | String method names, loosely typed maps, and no compile-time contract — a refactor on one side fails at runtime on the other. |
| "One team" rarely materialises | You still need someone who can read a native crash log, write a native module, and ship a new OS API on day one. |
| New OS features arrive native-first | Widgets, App Intents, Live Activities, predictive back, XR — the wrapper ecosystem follows months later, if at all. |
| Benchmarks compare the wrong thing | Scroll FPS is rarely the bottleneck; startup time, memory on low-end devices, and binary size usually decide user-visible quality. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Flutter gives identical UI on Android and iOS." | It gives a *consistent* UI that matches neither Material nor HIG unless you deliberately code the differences. Consistency and fidelity are opposites here. |
| "React Native is a web app in a shell." | It runs JavaScript against real platform views through JSI/Fabric. It is not a WebView, and its threading and touch behaviour are much closer to native. |
| "KMP is Google's cross-platform answer to Flutter." | KMP is JetBrains'; Flutter is Google's. They do not even solve the same problem — KMP shares logic, Flutter replaces UI. |
| "Cross-platform halves the cost." | It reduces duplicated *logic*. Platform integration, QA, store submission, design review, and support all remain per platform. |
| "Native is always faster." | For typical CRUD-and-list apps the gap is invisible. The measurable native advantages are startup, memory ceiling, and day-one access to new OS APIs. |

### 8 · ✅❌ Pros & cons

| Option | ✅ Best at | ❌ Worst at |
|---|---|---|
| Native ×2 | Fidelity, performance ceiling, day-one OS APIs, hiring | Cost, and logic that diverges between platforms |
| KMP shared logic | Correctness of business rules with zero UI compromise | Build time, Xcode debugging, Swift API design work |
| Compose Multiplatform | Kotlin teams shipping consistent UI across Android/desktop/iOS | iOS platform feel, accessibility depth, web maturity |
| Flutter | Consistent custom-branded UI, fast iteration, strong tooling | Binary size, plugin quality tail, Dart as a narrow skill |
| React Native | Reusing web talent, huge ecosystem, OTA-friendly workflows | Architecture churn, dependency quality, native debugging |
| Web/PWA | Reach and zero install friction | Background work, widgets, sensors, deep OS integration |

### 9 · 🎯 When to use / avoid

| Situation | Choose |
|---|---|
| Complex shared business rules, high UI quality bar | **KMP** with native UI |
| Kotlin-heavy team, internal or design-system-driven product | **Compose Multiplatform** |
| Existing strong web/JS org, content-driven app | **React Native**, sized to your JS bench |
| Brand-led custom UI, small team, both platforms at once | **Flutter** |
| Deep OS integration (widgets, CarPlay, XR, Live Activities) as a core feature | **Native**, optionally with KMP for logic |
| One platform funded for the next year | **Native**, and revisit when the second platform is real |

### 10 · 🔍 How to observe it
Decide with measurements from *your* app, not from a framework's marketing page:

```bash
# Binary/download size impact — the number product managers actually feel.
apkanalyzer apk file-size app-release.apk
apkanalyzer apk compare baseline.apk candidate.apk

# Startup: run Macrobenchmark's StartupTimingMetric on a low-end device, release build,
# with a cold start and the compilation mode you actually ship.
./gradlew :macrobenchmark:connectedReleaseAndroidTest

# Frame timing in production, per framework choice.
adb shell dumpsys gfxinfo <package> framestats
```

### 11 · 📚 References
- Android Developers — Kotlin Multiplatform (Google's recommended adoption path and the list of Jetpack libraries with KMP support): <https://developer.android.com/kotlin/multiplatform>
- Kotlin docs — Compose Multiplatform vs Jetpack Compose (what each covers): <https://kotlinlang.org/docs/multiplatform/compose-multiplatform-and-jetpack-compose.html>
- Flutter and React Native publish their own architecture documentation; consult those directly rather than third-party comparisons.

---
## Large screens & foldables

### 1 · In one line
✅ Adaptive layout means deriving UI from **the current window and its display features**, never from device category — and since Android 16 (API 36) the platform *ignores* orientation, aspect-ratio, and resizability locks on displays with `sw ≥ 600dp`.

### 2 · The problem it solves
For a decade the cheap answer to tablets was `android:screenOrientation="portrait"` plus a stretched phone layout. That produced:

- A 12-inch tablet showing one column of list items with 60 % of the screen as whitespace.
- Letterboxed apps on unfolded foldables — a black frame around a phone-shaped app.
- Layouts that broke in split-screen because they read `DisplayMetrics` instead of window bounds.
- Camera and video apps rendering across a physical hinge.

Android 16 removes the escape hatch: on tablets, foldable inner displays, and desktop windowing, apps targeting API 36 are resizable and multi-window-capable regardless of what the manifest asks for.

### 3 · Why it was designed this way
Two forces:

- **The window is not the device.** Split-screen, freeform, desktop windowing, and external displays all mean your app's window can be any size and can change at any moment without a configuration the app requested. So the API surface exposes *window metrics*, not screen size.
- **Physical features are data, not device models.** A hinge has a position, an orientation, and a state. Encoding that as `FoldingFeature` in a `Flow` means apps adapt to hardware they have never heard of — which is the only approach that survives new OEM devices.

The platform then made user preference win over app preference, because a user who rotates a tablet expects rotation more than the app expects portrait.

### 4 · 🏗️ How it works internally

| API | Tag | What it gives you |
|---|---:|---|
| `WindowMetricsCalculator` | ✅ | Current and maximum window bounds — the actual rectangle you are drawing into, including insets policy |
| `WindowSizeClass` | ✅ | Coarse compact/medium/expanded buckets derived from window width and height in dp |
| `WindowInfoTracker` | ✅ | `Flow<WindowLayoutInfo>` of display features for a given `Activity` |
| `FoldingFeature` | ✅ | The concrete fold/hinge: `bounds`, `state` (`FLAT` / `HALF_OPENED`), `orientation` (`HORIZONTAL` / `VERTICAL`), `occlusionType`, `isSeparating` |
| `SplitController` / activity embedding | ✅/🟠 | Two-pane presentation for multi-Activity apps without a Compose rewrite |
| `currentWindowAdaptiveInfo()` | ✅ | Compose-side accessor bundling size class + posture |

**Derived postures.** There is no `Posture` enum in the platform — you compute it:

- **Table-top** = `state == HALF_OPENED` and `orientation == HORIZONTAL` (hinge across, device sitting on a surface).
- **Book** = `state == HALF_OPENED` and `orientation == VERTICAL` (hinge down the middle, held like a book).
- **Separating** = `isSeparating == true`; the fold splits the window into two logically distinct areas, which is the signal to use two panes.

**Behaviour change at API 36.** For apps targeting API 36 on displays with smallest width ≥ 600 dp — tablets, foldable inner displays, and desktop windowing on any form factor — `screenOrientation`, aspect-ratio restrictions, and `resizeableActivity="false"` are ignored. The app behaves as `resizeableActivity="true"`.

### 5 · Example

```kotlin
// A posture-driven camera screen. Never infer a fold from width, brand, or orientation.
enum class Posture { Normal, TableTop, Book }

// The two derivations everyone re-implements; keep them in one place.
private val FoldingFeature.isTableTop: Boolean
    get() = state == FoldingFeature.State.HALF_OPENED &&
            orientation == FoldingFeature.Orientation.HORIZONTAL

private val FoldingFeature.isBook: Boolean
    get() = state == FoldingFeature.State.HALF_OPENED &&
            orientation == FoldingFeature.Orientation.VERTICAL

@Composable
fun rememberPosture(activity: Activity): Posture {
    val layoutInfo by WindowInfoTracker.getOrCreate(activity)
        .windowLayoutInfo(activity)
        .collectAsStateWithLifecycle(initialValue = null)

    val fold = layoutInfo?.displayFeatures?.filterIsInstance<FoldingFeature>()?.firstOrNull()
    return when {
        fold == null -> Posture.Normal
        fold.isTableTop -> Posture.TableTop
        fold.isBook || fold.isSeparating -> Posture.Book
        else -> Posture.Normal
    }
}

@Composable
fun CameraScreen(posture: Posture, windowSizeClass: WindowSizeClass) {
    when (posture) {
        // Table-top: viewfinder above the crease, controls below it. This is the posture
        // that makes a foldable a tripod, and it is worth the specific layout.
        Posture.TableTop -> Column(Modifier.fillMaxSize()) {
            CameraPreview(Modifier.weight(1f))
            CameraControls(Modifier.weight(1f))
        }
        // Book: two panes either side of the separating fold.
        Posture.Book -> Row(Modifier.fillMaxSize()) {
            CameraPreview(Modifier.weight(1f))
            ShotListPane(Modifier.weight(1f))
        }
        // No fold: fall back to the size class, which is a property of the WINDOW,
        // so this is already correct in split-screen and desktop windowing.
        Posture.Normal -> AdaptiveCameraLayout(windowSizeClass)
    }
}
```

```kotlin
// Reading the size class in Compose. androidx.window 1.4+ adds breakpoint helpers
// (isWidthAtLeastBreakpoint) and moves away from enum comparison.
// 🟡 Verify the exact accessor against the WindowManager release notes for your version.
@Composable
fun QuoteListDetail() {
    val windowSizeClass = currentWindowAdaptiveInfo().windowSizeClass
    // Never: resources.configuration.smallestScreenWidthDp, DisplayMetrics, or screen diagonal.
    // Those describe the DEVICE. The size class describes the WINDOW you actually own.
    AdaptiveContent(windowSizeClass)
}
```

```kotlin
// Overlays must avoid the physical crease. FoldingFeature.bounds is in WINDOW coordinates,
// so translate it before using it against a Composable's own coordinates.
@Composable
fun HingeAwareOverlay(fold: FoldingFeature?, content: @Composable () -> Unit) {
    var windowOrigin by remember { mutableStateOf(Offset.Zero) }
    Box(Modifier.onGloballyPositioned { windowOrigin = it.positionInWindow() }) {
        content()
        if (fold != null && fold.isSeparating) {
            // Draw controls clear of fold.bounds rather than centred, where the crease is.
            Spacer(Modifier.height(with(LocalDensity.current) { fold.bounds.height().toDp() }))
        }
    }
}
```

| Capability | Why it matters on large screens | How to verify |
|---|---|---|
| Drag-and-drop | Tablet and desktop users move content between apps | Drag an image in from Files and out to another app |
| Keyboard shortcuts | Desktop-class productivity expectation | Hardware keyboard; the system shortcut helper (long-press Meta) |
| Mouse / trackpad | Hover states, right-click, precise scroll | ChromeOS or desktop windowing |
| Stylus | Notes, drawing, signatures | Palm rejection and latency on a real device |
| Multi-window | The window can resize at any moment | Split-screen, freeform, fold/unfold |
| Activity embedding | Legacy multi-Activity apps get two panes without a rewrite | `SplitController` rules on a tablet |

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| `resizeableActivity="false"` stops working at targetSdk 36 on `sw ≥ 600dp` | Your portrait-locked app now rotates and resizes on tablets, foldable inner displays, and desktop windowing. If the layout was never tested there, users see it first. |
| Posture change does **not** recreate the Activity | Fold/unfold delivers a new `WindowLayoutInfo`, not `onCreate`. State held in composition survives, but state rebuilt from a `remember` without a key silently resets. Hold it in `ViewModel`/`SavedStateHandle`. |
| `FoldingFeature.bounds` is window-relative | In split-screen the window origin moves. Overlays positioned from display coordinates land in the wrong place — the classic "works on the emulator, wrong on device" foldable bug. |
| Size class read from the display is wrong in split-screen | A tablet in split-screen has a compact-width *window*. Reading `DisplayMetrics` reports expanded and you render a three-pane layout into half a screen. |
| `WindowInfoTracker` needs an `Activity`, not a `Context` | Passing the application context throws. In Compose, `LocalContext.current` may be a `ContextWrapper` — unwrap to the `Activity`. |
| Drag-and-drop of media may need permission handling | Content dragged from another app arrives as a URI whose permission must be requested/held, or reads return null. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Tablet support means the phone layout on a bigger screen." | A stretched single column on a 12-inch display is the canonical large-screen failure. Medium and expanded widths need *different* layouts — list-detail, supporting pane, three-pane. |
| "`isTablet()` from the screen diagonal is good enough." | The same device is compact in split-screen and expanded full-screen within one session. Only window size classes track that. |
| "Foldables need device-specific code." | `FoldingFeature` is generic hardware description. Branding checks break on the next OEM device; posture derivation does not. |
| "Orientation locking is still a valid design tool." | On large screens at targetSdk 36 it is ignored. Design for the window you get. |
| "Configuration changes will tell me about the fold." | Posture arrives through `WindowInfoTracker`'s Flow. Some fold transitions produce no configuration change at all. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Pros | ❌ Cost |
|---|---|---|
| Size classes | Three coarse buckets, cheap to reason about and to test | Very large displays and three-pane layouts need extra breakpoints beyond the buckets |
| `WindowInfoTracker` | One reliable posture `Flow`, no device allow-lists | Requires an `Activity` and lifecycle-aware collection |
| Activity embedding | Legacy multi-Activity apps adapt without a Compose rewrite | Rules are XML/config-driven and can conflict with dynamic deep links |
| Compose adaptive APIs | Layout selection is a pure function of window state | Recomposition on every window resize — keep layout decisions cheap |
| Testing | Emulator supports postures and freeform mode | Hinge occlusion, stylus latency, and palm rejection need physical devices |

### 9 · 🎯 When to use / avoid

| Situation | Do |
|---|---|
| Any app targeting API 36 distributed on Play | Adopt window size classes — the locks no longer protect you |
| Camera, video, reading, or note-taking app | Add posture handling; table-top and book are genuinely better UX |
| Multi-Activity legacy app that cannot move to Compose now | Activity embedding with `SplitController` |
| Single-purpose kiosk app on one known device | 🔺 Skip adaptive work — but pin the device and the target SDK deliberately |
| Feature unrelated to display configuration | Do not add posture branching "for completeness"; it is dead code with real test cost |

### 10 · 🔍 How to observe it

```bash
# Simulate window sizes without a tablet.
adb shell wm size 2560x1600 && adb shell wm density 320
adb shell wm size reset && adb shell wm density reset

# Desktop windowing / freeform, to prove resize handling.
adb shell settings put global enable_freeform_support 1

# Foldable postures on the emulator: use the Extended Controls → Virtual sensors panel,
# or drive the device-state service directly on a device that supports it.
adb shell cmd device_state print-states
adb shell cmd device_state state <id>

# What the app actually asked for versus what it got.
adb shell dumpsys activity activities | grep -iE "mOrientation|bounds|resizeMode"
```

### 11 · 📚 References
- Android Developers — orientation, aspect ratio, and resizability behaviour on large screens (API 36 changes): <https://developer.android.com/develop/adaptive-apps/guides/app-orientation-aspect-ratio-resizability>
- AndroidX — Jetpack WindowManager releases (`androidx.window`, `window-testing`): <https://developer.android.com/jetpack/androidx/releases/window>
- Cross-link: [05 · Compose UI, Performance & Adaptive Design](05-compose-ui-performance-and-adaptive.md)

---

## App Widgets & Glance

### 1 · In one line
✅ A widget is **UI your app describes but never renders**: `RemoteViews` is a parcelled command list sent over Binder to the launcher's process, and every widget constraint follows from that one fact.

### 2 · The problem it solves
The launcher must show content from dozens of apps that are not running, may be untrusted, and may crash. Letting each app draw into the launcher's window would mean arbitrary code in a system-critical process — one bad `onDraw` and the home screen freezes for everyone.

`RemoteViews` solves it by inverting the model: the app sends a *description* of a view tree plus a whitelist of mutations, and the host applies them itself. The app process can be dead the entire time.

### 3 · Why it was designed this way
The constraint is **process isolation over Binder**, and it dictates the rest:

- The payload must be **parcelable**, so it can only carry data — no lambdas, no view subclasses, no drawing code.
- The host applies operations **reflectively on a fixed set of framework views**, so custom views and `Canvas` drawing are impossible by construction.
- **Binder transactions are size-limited** (~1 MB per process), so a widget stuffed with bitmaps fails with `TransactionTooLargeException`.
- Interaction must be **deferred and system-mediated**, which is exactly what a `PendingIntent` is: a token the host can hand back to the system to start *your* component with *your* identity.
- The host may need to redraw at any time while your process is dead, so **all widget state must be durable**.

```mermaid
sequenceDiagram
    participant App as Your app process
    participant AWM as AppWidgetManager (system_server)
    participant Host as Launcher / SystemUI process
    App->>App: Build RemoteViews (or Glance composes → RemoteViews)
    App->>AWM: updateAppWidget(id, remoteViews)  [Binder, ≲1 MB]
    AWM->>Host: deliver parcelled action list
    Host->>Host: inflate whitelisted layout, apply setText/setImageViewResource/…
    Note over Host: Your code never executes here
    Host-->>AWM: user taps → fire PendingIntent
    AWM-->>App: system starts your Activity/Broadcast/Service
```

### 4 · 🏗️ How it works internally

| Piece | Tag | Role |
|---|---:|---|
| `AppWidgetProviderInfo` | ✅ | XML metadata: initial layout, sizing, `updatePeriodMillis`, configuration Activity, preview |
| `AppWidgetProvider` | ✅ | A `BroadcastReceiver` subclass receiving `onUpdate`, `onEnabled`, `onDeleted`, `onAppWidgetOptionsChanged` |
| `AppWidgetManager.updateAppWidget` | ✅ | Pushes new `RemoteViews` to the host |
| `updatePeriodMillis` | ✅/🟠 | System-driven periodic update; **values below 30 minutes are not honoured**, and the system may batch or delay even that |
| `PendingIntent` | ✅ | The only way a widget tap reaches your app |
| **Glance** | ✅ | Built on the **Compose runtime**: composables emit a tree that Glance translates into `RemoteViews` |
| `GlanceStateDefinition<T>` | ✅ | Two methods — `getDataStore(context, fileKey)` and `getLocation(context, fileKey)` — telling Glance where durable widget state lives. `PreferencesGlanceStateDefinition` is the default |
| `RemoteCollectionItems` | ✅ | API 31+ mechanism for list-backed widget content |

**What Glance is and is not.** Glance reuses the Compose *runtime* (composition, `remember`, recomposition) but not Compose UI. There is no `Modifier`, no `Canvas`, no measure/layout pass in your process producing pixels. `GlanceModifier` is a different type precisely because it can only express things `RemoteViews` can encode.

> 🌍 **Real-world analogy:** Think of a **Glance App Widget** as **ordering flat-pack furniture for someone else's living room**. Your app is the designer (`provideGlance`): you run the Compose runtime in your own studio to generate an assembly manual (`RemoteViews` action list: *"inflate `FrameLayout`, set `TextView #4` to `'22°C'`, attach `PendingIntent #9` to button"*). You ship that flat-pack box through the Binder pneumatic tube (must fit inside the shared **~1 MB** transaction limit) to `AppWidgetService` and the **Launcher**. Your app can immediately go to sleep or be killed by `lmkd`; the Launcher opens the box, inflates the allowed framework Views in its own process, and hangs the widget on the user's home screen.

#### Step-by-Step State Trace: Glance Widget Update, Cross-Process Serialization & Tap Recovery

| Step | Process & Component | Durable State (`DataStore`) | In-Memory / Wire Representation | Binder IPC & Host Action | Failure Mode if Invariant Is Broken |
|---:|---|---|---|---|---|
| **1** | App (`WorkManager` / repository write) | Writes `WeatherState(temp = 22, updatedAt = 09:15)` to `PreferencesGlanceStateDefinition` file | `DataStore` flushes atomically to disk | App calls `WeatherWidget().updateAll(context)` | Relying on `updatePeriodMillis < 30 min` or an in-memory singleton leaves widget stale after process death |
| **2** | App (`GlanceAppWidget` composition coroutine) | Reads `currentState<Preferences>()` from disk | Compose runtime executes `provideContent {}` → emits `EmittableBox` / `EmittableText` tree | Glance translator converts `Emittable` tree into a `RemoteViews` parcelable action list (`~18 KB`) | Passing a 2 MB unscaled `Bitmap` into `ImageProvider` blows the process's ~1 MB `/dev/binder` buffer (`TransactionTooLargeException`) |
| **3** | `system_server` (`AppWidgetServiceImpl`) | Untouched | Caches latest `RemoteViews` parcel per `appWidgetId` | Forwards `RemoteViews` over Binder to the active Launcher host (`com.google.android.apps.nexuslauncher`) | None — `system_server` retains the last valid `RemoteViews` so the launcher can rebind on rotation |
| **4** | Launcher process (`AppWidgetHostView`) | Untouched (App process is now **cached/frozen or killed**) | Inflates whitelisted XML layout and replays `ReflectionAction`s (`setText`, `setOnClickPendingIntent`) | Pixels are drawn by the Launcher's `RenderThread` | Custom `View` subclasses or `Canvas` lambdas cannot cross this boundary |
| **5** | User taps Refresh button on home screen | `ActionCallback` / `BroadcastReceiver` wakes App, updates `DataStore` to `23°C`, and calls `update()` | Launcher invokes `PendingIntent` token (`actionRunCallback<RefreshAction>()`) | AMS starts/unfreezes App process with App's own UID and runs step 1 → 4 again | Using a mutable, un-keyed `PendingIntent` merges distinct widget-instance actions |

### 5 · Example

```kotlin
// 1 · Receiver — declared in AndroidManifest.xml as a BroadcastReceiver with
//     <meta-data android:name="android.appwidget.provider" android:resource="@xml/weather_widget_info"/>
class WeatherWidgetReceiver : GlanceAppWidgetReceiver() {
    override val glanceAppWidget: GlanceAppWidget = WeatherWidget()
}
```

```kotlin
// 2 · Widget — runs in YOUR process, emits a constrained tree.
private val TEMP_KEY = intPreferencesKey("temp_c")
private val CONDITION_KEY = stringPreferencesKey("condition")

class WeatherWidget : GlanceAppWidget() {

    // Default definition stores state in a Glance-managed Preferences DataStore, which is
    // what makes the widget correct after your process is killed.
    override val stateDefinition = PreferencesGlanceStateDefinition

    override suspend fun provideGlance(context: Context, id: GlanceId) {
        provideContent {
            val prefs = currentState<Preferences>()
            GlanceTheme {
                WeatherContent(
                    tempCelsius = prefs[TEMP_KEY] ?: return@GlanceTheme,
                    condition = prefs[CONDITION_KEY].orEmpty(),
                )
            }
        }
    }
}

@Composable
private fun WeatherContent(tempCelsius: Int, condition: String) {
    Column(
        modifier = GlanceModifier
            .fillMaxSize()
            .background(GlanceTheme.colors.background)
            .padding(16.dp)
            // Not a lambda that runs in the launcher: this compiles down to a PendingIntent.
            .clickable(actionStartActivity<MainActivity>()),
    ) {
        Text(text = "$tempCelsius°C", style = TextStyle(fontSize = 28.sp, fontWeight = FontWeight.Bold))
        Text(text = condition, style = TextStyle(fontSize = 14.sp))
    }
}
```

```kotlin
// 3 · Update — driven by YOUR data change, not by updatePeriodMillis.
//     Call this from the repository write path or from a WorkManager job.
suspend fun refreshWeatherWidgets(context: Context, tempCelsius: Int, condition: String) {
    val manager = GlanceAppWidgetManager(context)
    manager.getGlanceIds(WeatherWidget::class.java).forEach { id ->
        // Write durable state first…
        updateAppWidgetState(context, id) { prefs ->
            prefs[TEMP_KEY] = tempCelsius
            prefs[CONDITION_KEY] = condition
        }
        // …then ask Glance to recompose and push new RemoteViews to the host.
        WeatherWidget().update(context, id)
    }
}
```

**What you cannot do in a widget, and the exact reason:**

| Forbidden | Mechanism that forbids it |
|---|---|
| `Canvas` / custom drawing | The host applies a fixed set of reflective view mutations; there is no path to run your `onDraw` in its process |
| Compose animations (`AnimatedContent`, `animate*AsState`) | Animation needs a per-frame render loop in the drawing process; the host only receives discrete `RemoteViews` updates |
| Arbitrary click lambdas | A lambda cannot be parcelled and cannot execute in the host; clicks are `PendingIntent`s by necessity |
| Reading in-memory singletons | Your process is routinely dead while the widget is visible; only durable state (DataStore, database) survives |
| Updates faster than 30 minutes via `updatePeriodMillis` | The framework floor exists to protect battery; push updates from your own data changes instead |
| Unbounded images | `RemoteViews` crosses Binder; large bitmaps hit the ~1 MB transaction limit and throw |
| Arbitrary scrollable content pre-API 31 | List content requires remote adapters; `RemoteCollectionItems` is API 31+ |

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| `updatePeriodMillis` is a hint with a hard floor | Anything under 30 minutes is clamped; the system may also delay updates under Doze. A "1-minute widget" does not exist. |
| Writing your database does not redraw the widget | Nothing observes your repository on the host's behalf. You must explicitly call `update()` (or `updateAll()`) after the write. |
| `TransactionTooLargeException` from bitmaps | A full-resolution image in `RemoteViews` blows the Binder budget and crashes the update. Downscale before setting. |
| Widget state must be idempotent | Updates may be delivered more than once or out of order; a widget that increments a counter on update will drift. |
| Glance recomposition happens in your process, on demand | `provideGlance` is a `suspend` function called when the host wants content; long work there delays the update and can be killed. |
| `AppWidgetProvider` is a `BroadcastReceiver` | It gets the standard broadcast time budget, and it has no `Context` that survives the callback. Do real work in `WorkManager`. |
| Dark mode, dynamic colour, and host theming vary | The launcher owns the theme. Test on at least two launchers and both themes. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Glance is Compose, so I can use Compose UI APIs." | Glance reuses the Compose *runtime* only. `GlanceModifier` is a separate type because it can encode only what `RemoteViews` supports. |
| "Glance removes the `RemoteViews` limitations." | It removes the *authoring* pain. The artefact is still `RemoteViews` and every constraint remains. |
| "My widget shows stale data because Android throttles me." | Far more often the app never pushed an update. `updatePeriodMillis` is a fallback, not the mechanism. |
| "The widget runs in my app." | It runs in the launcher/SystemUI process. Your code only builds the description. |
| "A widget tap can call a function directly." | It fires a `PendingIntent`, which starts an Activity, Broadcast, or Service. `actionRunCallback` still routes through that mechanism. |
| "Widgets are cheap because they are small." | Each update is a Binder transaction plus a host relayout. Frequent updates are a measurable battery and launcher-jank cost. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Reach | Persistent presence on the home screen without an app launch | Competes for space; users remove widgets that cost battery |
| Glance authoring | Kotlin, type-safe, testable, no XML layouts | Small component set; no animation; no custom drawing |
| Robustness | Host keeps rendering the last state while your process is dead | Every piece of state must be persisted, which is real extra work |
| Security | `PendingIntent` boundary means the host never runs your code | Every interaction needs an Intent design |
| Cost | Cheap when driven by real data changes | Expensive when driven by polling; Binder + relayout per update |

### 9 · 🎯 When to use / avoid

| Situation | Do |
|---|---|
| Glanceable state that changes a few times a day (weather, next event, balance) | ✅ Build a widget; update on data change |
| Second-by-second data (live scores, stopwatch) | ❌ Use an ongoing notification or a Live-Updates–style progress surface instead |
| Rich interactive mini-app | ❌ Wrong surface — deep-link into the app |
| New widget in a Compose codebase | ✅ Glance |
| Existing complex `RemoteViews` widget with custom collections | 🟠 Keep `RemoteViews` if it works; migrate when you touch it anyway |
| Widget needing per-user configuration | ✅ Add a configuration Activity via `AppWidgetProviderInfo` |

### 10 · 🔍 How to observe it

```bash
# Everything the system knows about your widget: provider info, host, last update, sizes.
adb shell dumpsys appwidget

# Force an update broadcast to your provider (proves the receiver path works).
adb shell am broadcast -a android.appwidget.action.APPWIDGET_UPDATE \
  -n com.example.app/.widget.WeatherWidgetReceiver

# If updates come from WorkManager, check whether the job is even scheduled.
adb shell dumpsys jobscheduler | grep -A 20 com.example.app

# Binder payload too large? The exception names the transaction size.
adb logcat -s ActivityManager:E AndroidRuntime:E | grep -i transactiontoolarge
```

### 11 · 📚 References
- Android Developers — App widgets overview (`AppWidgetProviderInfo`, `AppWidgetProvider`, update flow): <https://developer.android.com/develop/ui/views/appwidgets>
- Android Developers — Jetpack Glance (built on the Compose runtime): <https://developer.android.com/develop/ui/compose/glance>

---

## Wear OS

### 1 · In one line
✅ A Wear OS app is a **glanceable, battery-budgeted surface** where the interaction lasts seconds, the screen is often off, and the phone may be unreachable — not a scaled-down phone app.

### 2 · The problem it solves
Wrist hardware breaks every phone assumption at once: a battery measured in a day or two, a round display a few centimetres across, a CPU that must idle aggressively, and a Bluetooth link that disappears when the phone is in another room. An app written with phone habits — polling sensors, keeping a socket open, animating continuously — flattens the battery in hours and is uninstalled.

### 3 · Why it was designed this way
Wear's API design is a series of answers to "the screen is usually off and the radio is usually asleep":

- **Tiles and complications exist so the user gets value without launching anything.** Launching an app costs a wake, a render, and attention the user does not have.
- **Health Services mediates sensors** so the *system* batches readings across all apps and lets the CPU stay in low power. Direct sensor polling defeats that for the whole device.
- **The Data Layer is best-effort and asynchronous**, because a synchronous phone call from a watch would block on a link that is frequently down.
- **Ambient mode is a separate, restricted rendering mode**, because a continuously-updating screen is the single largest battery cost on a watch.

### 4 · 🏗️ How it works internally

| Surface / API | Tag | What it is |
|---|---:|---|
| **Compose for Wear OS** | ✅ | A separate dependency (`androidx.wear.compose:*`) with Wear-specific components. Runs on Wear OS 3.0 (API 30) and Wear OS 2.0 (API 25+) |
| **Tiles** | ✅ | A `TileService` returning a declarative layout object — **not** composables. Swipeable surface next to the watch face |
| **Complications** | ✅ | Small typed data slots (short text, ranged value, icon) that a *watch face* renders. You supply data, not UI |
| **Health Services** | ✅ | `ExerciseClient`, `PassiveMonitoringClient`, typed `DataType`s; batches and mediates sensor access |
| **Data Layer** | ✅/🟠 | `DataClient` (synced data items), `MessageClient` (fire-and-forget), `ChannelClient` (streams) between watch and phone |
| **Ambient mode** | ✅ | Low-colour, burn-in-aware passive rendering with strict update-rate limits |
| **Standalone vs companion** | ✅ | A standalone app works with no phone; a companion app declares a dependency on the phone app |

The mental model that matters: **you rarely own the pixels.** Complications are rendered by the watch face. Tiles are rendered by the system's tile carousel from your layout description. Only the app itself is fully yours, and it is the surface the user visits least.

### 5 · Example

```kotlin
// Wear Compose is a different artifact with different components: ScalingLazyColumn scales
// and fades items toward the round edges, TimeText draws the curved clock overlay.
// 🟡 These are the Wear Material (M2) names; Wear Material3 renames several (Chip → Button,
//    and ScalingLazyColumn moves to androidx.wear.compose.foundation.lazy).
@Composable
fun WorkoutScreen(state: WorkoutUiState, onPause: () -> Unit) {
    val listState = rememberScalingLazyListState()

    Scaffold(
        timeText = { TimeText() },
        vignette = { Vignette(vignettePosition = VignettePosition.TopAndBottom) },
        positionIndicator = { PositionIndicator(scalingLazyListState = listState) },
    ) {
        ScalingLazyColumn(state = listState, modifier = Modifier.fillMaxSize()) {
            item { ListHeader { Text(state.exerciseName) } }
            item { Text(text = "${state.heartRateBpm} bpm", style = MaterialTheme.typography.display2) }
            item {
                // 48dp minimum touch target matters more here than anywhere else on Android.
                Chip(
                    onClick = onPause,
                    label = { Text("Pause") },
                    modifier = Modifier.fillMaxWidth(),
                )
            }
        }
    }
}
```

```kotlin
// Sensors go through Health Services, never through SensorManager polling.
// The platform batches deliveries so the CPU can stay in a low-power state between them —
// a raw SensorManager listener keeps the whole device awake.
class HeartRateSource(context: Context) {

    private val exerciseClient = HealthServices.getClient(context).exerciseClient

    suspend fun startRun() {
        val capabilities = exerciseClient.getCapabilitiesAsync().await()
        val supported = capabilities.getExerciseTypeCapabilities(ExerciseType.RUNNING)
            .supportedDataTypes

        // Ask only for what you will display. Every extra DataType is extra sensor duty cycle.
        val requested = setOf(DataType.HEART_RATE_BPM, DataType.DISTANCE_TOTAL)
            .filter { it in supported }
            .toSet()

        exerciseClient.startExerciseAsync(
            ExerciseConfig.builder(ExerciseType.RUNNING)
                .setDataTypes(requested)
                .build()
        ).await()
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| Raw `SensorManager` polling prevents low-power idle | The watch cannot enter its deep idle states, and the battery falls hours instead of a day. Health Services exists to batch this. |
| Tiles are **not** composables | A tile is built with the Tiles layout API from a `TileService`. Mixing it up with Compose for Wear OS is the most common Wear misconception. |
| Data Layer delivery is best-effort | Messages can be delayed by minutes or dropped when the link is down, and may arrive out of order. Design for eventual, unordered delivery. |
| Ambient updates are rate-limited | Updating the screen too often in ambient keeps the display active and drains battery; the system enforces limits. |
| Standalone vs companion is a manifest decision users feel | A companion-only app is uninstallable-in-practice for iPhone-paired watches. Declare it deliberately. |
| Phone Compose components are not Wear-ready | Standard Material components do not handle round screens, rotary/crown input, or ambient. Use `androidx.wear.compose`. |
| Round screens clip corners | A rectangular layout loses its corners. `ScalingLazyColumn` and Wear Scaffold exist to handle that geometry. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Compose for Wear OS is just Compose." | Same runtime, different UI library, different components (`ScalingLazyColumn`, `TimeText`, `Vignette`, `PositionIndicator`) and different input (rotary crown). |
| "Tiles are how you show your app's UI outside the app." | Tiles show a *layout description* the system renders. Complications show *data* the watch face renders. Neither hosts your app UI. |
| "The watch always has the phone nearby." | Standalone LTE and Wi-Fi watches are common, and Bluetooth drops constantly. Assume disconnection is the normal case. |
| "A Wear app needs a phone companion." | Standalone apps are fully supported and often preferable. A companion is required only when the data genuinely lives on the phone. |
| "Battery is the user's problem." | Battery is a review score. Wear users attribute overnight drain to the last app they installed, correctly or not. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Engagement | Wrist presence for fitness, notifications, quick actions | Tiny audience relative to phone; separate design and QA budget |
| Health Services | System-mediated batching, typed data, exercise lifecycle handled | Wear-specific API surface that does not transfer from phone code |
| Compose for Wear | Declarative UI with the Compose skills you already have | Different component library; M2→M3 migration to plan |
| Tiles / complications | Value without launching the app | Update latency is not real-time; content model is restrictive |
| Data Layer | Straightforward phone↔watch sync primitives | Best-effort delivery; every feature needs an offline path |

### 9 · 🎯 When to use / avoid

| Situation | Do |
|---|---|
| Fitness, health, timers, navigation, quick capture | ✅ Build a Wear surface — the wrist is genuinely better |
| Notifications only | 🟠 Enhanced notifications may be all you need; no app required |
| Long-form content, complex media browsing | ❌ Wrong device; keep it on the phone |
| Glanceable single value (next train, streak, balance) | ✅ A **tile** or **complication**, not a full app |
| No design capacity for round screens and ambient | ❌ Defer; a bad Wear app costs reviews on the phone listing too |

### 10 · 🔍 How to observe it

```bash
# Battery attribution on the watch — the number that decides whether you get uninstalled.
adb shell dumpsys batterystats --charged com.example.wear

# Is the device actually able to idle, or is something holding it awake?
adb shell dumpsys power | grep -iE "wake|idle"

# Health Services can emit synthetic sensor data so exercise flows are testable
# without walking around. 🟡 Verify the exact broadcast against current Health Services docs.
adb shell am broadcast -a "whs.USE_SYNTHETIC_PROVIDERS" com.google.android.wearable.healthservices

# Tile and complication troubleshooting.
adb shell dumpsys activity service com.example.wear/.tiles.WorkoutTileService
```

### 11 · 📚 References
- Android Developers — create your first Wear OS app: <https://developer.android.com/training/wearables/get-started/creating>
- Android Developers — Compose for Wear OS (differences from phone Compose, API-level support): <https://developer.android.com/training/wearables/compose>

---
## Android TV

### 1 · In one line
✅ A TV app is a 10-foot, media-first experience driven entirely by a **D-pad**, and **focus management — not layout — is the hard part**.

### 2 · The problem it solves
On a phone, the user points at what they want. On a TV, the user presses *down* and something must receive focus. Everything that is implicit on touch becomes explicit:

- Which element is focused when a screen opens, and which one when the user returns to it.
- What happens at the edge of a row — wrap, stop, or move to the next row.
- How a focused item is *visibly* focused from three metres away.
- How a dialog returns focus to the exact card that opened it.

Get any of these wrong and the app is not "slightly awkward" — it is unusable, because there is no fallback input.

### 3 · Why it was designed this way
Leanback 🔵 was the original answer: an opinionated toolkit (`BrowseSupportFragment`, `RowsSupportFragment`, presenters) that made the canonical TV browse-and-play layout nearly free, at the cost of fighting it for anything unusual. **Compose for TV** (`androidx.tv:tv-material`) is the modern direction: the same Compose focus system as phones, with TV-tuned components and default focus visuals.

The reason focus is a first-class Compose concept rather than a TV add-on is that focus already had to work for keyboards, ChromeOS, and accessibility. TV just makes it mandatory.

The 10-foot constraints follow from physics: **overscan** exists because CRT-era TVs cropped edges and many panels still do, so a ~5 % safe margin (roughly 48 dp horizontal, 27 dp vertical) is the convention; and text and touch-equivalent targets must be sized for viewing distance.

### 4 · 🏗️ How it works internally

| Area | Tag | What to know |
|---|---:|---|
| Leanback (`androidx.leanback`) | 🔵 | Fragment/presenter architecture; maintain existing apps, do not start new ones on it |
| Compose for TV (`androidx.tv:tv-material`) | ✅/🟠 | TV-tuned `Surface`, `Card`, immersive list patterns with focus-aware defaults |
| Focus system | ✅ | `Modifier.focusRequester`, `focusProperties { }` (explicit `up`/`down`/`left`/`right`), `onFocusChanged`, `focusRestorer()` for returning to the last focused child |
| Overscan | ✅ | Keep critical UI inside a ~5 % margin — approximately 48 dp horizontal, 27 dp vertical |
| Playback | ✅ | Media3 / ExoPlayer, with a `MediaSession` so system transport controls and voice work |
| Recommendation channels | ✅/🟠 | Publish content rows to the launcher home screen via the TV provider APIs |
| Manifest | ✅ | A TV app declares a `LEANBACK_LAUNCHER` intent filter and must not require touchscreen |

**The focus rule that prevents most TV bugs:** the *first* focus target on every screen must be set explicitly, and focus must be *restored* when returning. Compose will otherwise pick something reasonable-looking and wrong, usually the first item in the DOM order rather than the item the user last used.

### 5 · Example

```kotlin
// A TV content row with the three things every TV screen needs:
// explicit initial focus, restored focus on return, and visible focus state.
@OptIn(ExperimentalComposeUiApi::class)
@Composable
fun ContentRow(
    title: String,
    items: List<Media>,
    onPlay: (Media) -> Unit,
    isFirstRow: Boolean,
) {
    val firstItemFocus = remember { FocusRequester() }

    // Returns focus to the last focused child instead of snapping back to index 0
    // when the user comes back from a details screen.
    LazyRow(
        modifier = Modifier
            .focusRestorer { firstItemFocus }
            .padding(horizontal = 48.dp),   // overscan-safe margin
        horizontalArrangement = Arrangement.spacedBy(12.dp),
    ) {
        itemsIndexed(items, key = { _, media -> media.id }) { index, media ->
            var focused by remember { mutableStateOf(false) }
            Card(
                onClick = { onPlay(media) },
                modifier = Modifier
                    .then(if (index == 0) Modifier.focusRequester(firstItemFocus) else Modifier)
                    .onFocusChanged { focused = it.isFocused }
                    // Focus must be visible from three metres, not a 1dp outline.
                    .scale(if (focused) 1.12f else 1f)
                    .border(
                        width = if (focused) 3.dp else 0.dp,
                        color = if (focused) Color.White else Color.Transparent,
                    ),
            ) {
                MediaArtwork(media)
            }
        }
    }

    // Something must be focused when the screen appears, or the D-pad does nothing at all.
    LaunchedEffect(Unit) { if (isFirstRow) firstItemFocus.requestFocus() }
}
```

```kotlin
// Explicit directional wiring for edges the default search gets wrong —
// e.g. pressing UP from the top row should reach the nav rail, not nothing.
@Composable
fun BrowseScreen(navRailFocus: FocusRequester, topRowFocus: FocusRequester) {
    Column(
        Modifier.focusProperties {
            // Without this, "up" from the first row silently does nothing and the app
            // looks frozen — the single most common Android TV bug report.
            up = navRailFocus
        }
    ) {
        ContentRow(title = "Continue watching", items = emptyList(), onPlay = {}, isFirstRow = true)
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| No initial focus = the app appears frozen | The user presses D-pad keys and nothing moves. There is no touch fallback to recover with. |
| Focus is lost after returning from details | Without `focusRestorer()`, the row snaps back to item 0 and the user loses their place in a 200-item row. |
| Overscan crops your edges on real TVs | Content flush to the edge is cut off on many panels. The emulator does not show this — a real TV does. |
| Touch-only affordances are unreachable | Swipe-to-dismiss, long-press menus, and drag handles have no D-pad equivalent. Every action needs a focusable control. |
| Hover/ripple feedback is invisible at 3 m | Focus must change scale, elevation, or border noticeably — subtle Material states do not read from the couch. |
| Requiring touchscreen blocks TV distribution | `<uses-feature android:name="android.hardware.touchscreen" android:required="false"/>` is mandatory. |
| Playback must integrate with `MediaSession` | Without it, the TV remote's play/pause and voice commands do not control your player. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "TV is just a big tablet layout." | Different input model entirely. A tablet layout with no focus order is unusable on TV even if it looks perfect. |
| "Compose focus works out of the box on TV." | Defaults get simple cases right and edges wrong. Initial focus, restoration, and directional overrides are explicit work. |
| "Leanback is deprecated, so migrate immediately." | Leanback is legacy 🔵, not removed. Migrate when you are already changing the UI; a working Leanback app is not an emergency. |
| "Recommendation channels are automatic." | You publish content into them through the TV provider APIs, and you own freshness and removal. |
| "Overscan is a solved problem on modern TVs." | Many panels still crop. The 5 % safe area remains the working convention. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Compose for TV | Same language, runtime, and state model as the phone app | Component set is smaller than phone Material; some patterns still need hand-rolling |
| Focus system | Fully declarative and testable | Every screen owes explicit initial focus and restoration logic |
| Media3 | One player stack shared with phone, plus `MediaSession` integration | DRM, HDR, and audio passthrough vary sharply by device |
| Reach | Content surfaces on the launcher home screen | Certification, remote variety, and low-end TV chipsets add QA cost |
| Reuse | Domain, data, and networking layers reuse directly | The whole UI layer, navigation, and input handling are separate |

### 9 · 🎯 When to use / avoid

| Situation | Do |
|---|---|
| Video, music, or photo catalogue with an existing back end | ✅ Build a TV app; this is the platform's core case |
| Utility, productivity, or form-heavy app | ❌ Text entry on a D-pad is punishing; do not port it |
| New TV app in 2026 | ✅ Compose for TV |
| Existing Leanback app, working and stable | 🟠 Keep it; migrate incrementally when you touch the UI |
| Casting is sufficient for your use case | 🟠 Google Cast may deliver the value with none of the TV app cost |

### 10 · 🔍 How to observe it

```bash
# Drive the app with a D-pad from the shell — the fastest way to find focus traps.
adb shell input keyevent KEYCODE_DPAD_UP      # 19
adb shell input keyevent KEYCODE_DPAD_DOWN    # 20
adb shell input keyevent KEYCODE_DPAD_CENTER  # 23

# What actually has focus right now?
adb shell dumpsys window | grep -i mCurrentFocus
adb shell dumpsys activity top | grep -i focus

# Verify the TV launcher entry point exists.
adb shell cmd package resolve-activity --brief \
  -c android.intent.category.LEANBACK_LAUNCHER com.example.tv
```

In Compose, add `Modifier.onFocusChanged { }` logging temporarily, or assert focus in tests with
`onNodeWithTag(...).assertIsFocused()`.

### 11 · 📚 References
- Android Developers — get started building TV apps (10-foot UI, D-pad navigation, Compose for TV): <https://developer.android.com/training/tv/get-started>

---

## Android Auto & Automotive OS

### 1 · In one line
✅ Car apps are **template-driven, not canvas-driven**: you describe intent with Car App Library templates and the host renders them, because driver distraction limits are a certification requirement rather than a design preference.

### 2 · The problem it solves
A car UI must be usable in glances of under two seconds while the driver is operating a vehicle. Left to their own layouts, apps would ship dense lists, animations, and free text — all of which are demonstrably dangerous at speed. Regulators and OEMs require limits, and every OEM head unit has a different screen size, aspect ratio, and input method (touch, rotary controller, touchpad).

Templates solve both problems at once: **the host owns rendering**, so it can enforce content limits, apply the OEM's design, and adapt to the hardware — while your app only supplies data and actions.

### 3 · Why it was designed this way
Compare with widgets: the mechanism is similar (your process describes, another process renders) but the *reason* differs. Widgets are constrained for **security and system performance**; car apps are constrained for **safety and certification**.

That is why the Car App Library is a fixed set of templates (list, grid, message, pane, navigation, map) rather than a view toolkit, why content limits are queryable at runtime instead of documented as a fixed number, and why only specific **app categories** are permitted: navigation, point-of-interest, IoT, weather, media, and messaging.

### 4 · 🏗️ How it works internally

| Concept | Tag | Role |
|---|---:|---|
| **Android Auto** | ✅ | *Projected*: the app runs on the phone; the head unit is a display and input surface |
| **Android Automotive OS (AAOS)** | ✅ | Android runs *in* the vehicle; your app is installed on the car and can reach car-specific APIs |
| `androidx.car.app` (Car App Library) | ✅ | One template API that targets both, so a single implementation serves projected and native |
| `CarAppService` | ✅ | The entry point the host binds to; declares its `HostValidator` |
| `Session` | ✅ | Per-connection lifecycle owner; creates the initial `Screen` |
| `Screen` | ✅ | Returns a `Template` from `onGetTemplate()`; call `invalidate()` to request a re-render |
| `ConstraintManager` | ✅ | Runtime content limits — how many rows this host allows for a list, grid, etc. |
| Media | ✅ | Media apps integrate through a media browser service and `MediaSession` rather than templates |

**The runtime-limit rule.** Content limits differ per host and per driving state. Query them (`ConstraintManager.CONTENT_LIMIT_TYPE_LIST`) rather than hard-coding a number, or the host truncates your list unpredictably.

### 5 · Example

```kotlin
// A point-of-interest list. Note what is absent: no layout, no colours, no fonts,
// no scroll handling. The host owns all of it, which is what makes it certifiable.
class NearbyChargersScreen(
    carContext: CarContext,
    private val chargers: List<Charger>,
    private val onSelect: (Charger) -> Unit,
) : Screen(carContext) {

    override fun onGetTemplate(): Template {
        // Ask the host how many rows it will accept right now. Hard-coding 6 works on one
        // head unit and silently truncates on another — and the limit tightens while driving.
        val limit = carContext.getCarService(ConstraintManager::class.java)
            .getContentLimit(ConstraintManager.CONTENT_LIMIT_TYPE_LIST)

        val itemList = ItemList.Builder().apply {
            chargers.take(limit).forEach { charger ->
                addItem(
                    Row.Builder()
                        .setTitle(charger.name)
                        // Two lines of text maximum: this is a distraction limit, not a style rule.
                        .addText("${charger.distanceKm} km · ${charger.availableStalls} free")
                        .setOnClickListener { onSelect(charger) }
                        .setBrowsable(false)
                        .build()
                )
            }
        }.build()

        return ListTemplate.Builder()
            .setTitle("Nearby chargers")
            .setHeaderAction(Action.BACK)
            .setSingleList(itemList)
            .build()
    }
}
```

```kotlin
// The service the host binds to. HostValidator is a security boundary: it decides which
// hosts may drive your app, and allowing all hosts is only acceptable in debug builds.
class ChargerCarAppService : CarAppService() {

    override fun createHostValidator(): HostValidator =
        if (applicationInfo.flags and ApplicationInfo.FLAG_DEBUGGABLE != 0) {
            HostValidator.ALLOW_ALL_HOSTS_VALIDATOR
        } else {
            HostValidator.Builder(applicationContext)
                .addAllowedHosts(androidx.car.app.R.array.hosts_allowlist_sample)
                .build()
        }

    override fun onCreateSession(): Session = object : Session() {
        override fun onCreateScreen(intent: Intent): Screen =
            NearbyChargersScreen(carContext, chargers = emptyList(), onSelect = {})
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| Hard-coded list lengths are truncated silently | Different hosts allow different row counts, and the limit tightens while the vehicle is moving. Always query `ConstraintManager`. |
| `HostValidator.ALLOW_ALL_HOSTS_VALIDATOR` in release is a vulnerability | Any app could impersonate a host and drive your car app. Gate it on the debuggable flag. |
| Only permitted app categories are distributable | Navigation, POI, IoT, weather, media, and messaging. A general-purpose app will not pass review regardless of quality. |
| Projected Auto and AAOS are different targets | Auto runs your phone app's service; AAOS installs a separate APK on the car with its own release track and OEM constraints. |
| Templates cannot be styled | Colours, fonts, and spacing belong to the OEM host. Brand expression is limited to the icon and content. |
| `onGetTemplate()` runs on the main thread | Do no I/O there. Load asynchronously and call `invalidate()` when data arrives. |
| Template refresh is rate-limited | The host restricts how often a screen may change while driving; rapidly updating content will not render as fast as you push it. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Android Auto and Android Automotive OS are the same." | Auto projects a phone app onto the head unit. AAOS is Android running in the vehicle with your app installed on the car. Same library, different deployment and capabilities. |
| "The Car App Library is just a constrained UI toolkit." | It is a template protocol. You never render; the host does. That is why it can enforce safety limits your code cannot bypass. |
| "I can build a custom car UI if it looks safe." | Certification is not aesthetic judgement. Non-template UI for supported categories will not ship. |
| "Media apps use templates." | Media integrates through a media browser service and `MediaSession`; the host builds the browse and playback UI from that. |
| "Testing needs a car." | The Desktop Head Unit runs the Auto host against a connected phone on your laptop. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Portability | One template implementation renders on every OEM head unit | Zero control over layout, typography, and colour |
| Safety | Distraction limits enforced by the host, not by your discipline | Content limits change at runtime; you must handle truncation |
| Reuse | Domain, data, and networking layers reuse completely | The whole presentation layer is separate from the phone app |
| Distribution | Auto reaches every user with a compatible head unit | AAOS is a separate build, separate review, OEM-specific constraints |
| Testing | DHU gives a realistic local loop | Real hardware variation (rotary controllers, small screens) still bites |

### 9 · 🎯 When to use / avoid

| Situation | Do |
|---|---|
| Navigation, EV charging, parking, or POI discovery | ✅ Car App Library templates |
| Music, podcasts, audiobooks | ✅ Media browser service + `MediaSession`, not templates |
| Messaging | ✅ Templates plus notification/voice integration — never free-form text entry |
| Video, games, shopping, social | ❌ Not permitted categories; do not start |
| Vehicle data (speed, range, HVAC) | 🟠 AAOS only, subject to OEM permissions — not available to projected Auto |

### 10 · 🔍 How to observe it

```bash
# Desktop Head Unit: run the real Auto host on your laptop against a connected phone.
adb forward tcp:5277 tcp:5277
$ANDROID_HOME/extras/google/auto/desktop-head-unit          # macOS/Linux
%ANDROID_HOME%\extras\google\auto\desktop-head-unit.exe     # Windows

# Is the host binding to your service at all?
adb shell dumpsys activity services com.example.app | grep -i carapp

# Template rejections and content-limit warnings surface in logcat from the host.
adb logcat -s CarApp:* CarAppService:* AndroidAuto:*
```

For AAOS, use the Automotive OS system image in the emulator — its constraints differ from the
DHU's, and an app that passes on one can fail on the other.

### 11 · 📚 References
- Android Developers — Android for Cars (Auto vs Automotive OS, supported categories): <https://developer.android.com/training/cars>
- Android Developers — Android for Cars App Library (`androidx.car.app`, templates, design-for-driving): <https://developer.android.com/training/cars/apps/library>

---

## Android XR, ChromeOS & desktop Android

### 1 · In one line
🧪/✅ Both ends of the "large format" spectrum share one rule: **your app is a resizable window in someone else's environment** — spatial panels in XR, freeform windows on ChromeOS and desktop Android — and neither tolerates phone-shaped assumptions.

### 2 · The problem it solves
A phone app that assumes it owns the whole screen, receives only touch input, and never resizes breaks in three ways here:

- **ChromeOS and desktop windowing:** users resize windows continuously, expect keyboard shortcuts, right-click menus, hover states, and drag-and-drop between apps, and run several instances side by side.
- **XR:** the app becomes a panel floating in a 3D environment alongside other panels, at a distance and scale the user chooses, driven by gaze, gesture, or controller rather than direct touch.
- **Both:** input is no longer touch-first, and window size is no longer a device property.

### 3 · Why it was designed this way
Android's answer to both is the same one it gave foldables: **describe the window, not the device.** Window size classes, `WindowMetricsCalculator`, and the API 36 resizability behaviour are shared infrastructure. XR then adds a spatial layer on top: a 2D panel is the compatibility baseline, and spatialised UI is opt-in for apps that gain something from depth.

This ordering is deliberate. Making every existing app a usable panel first means the platform ships with a full catalogue on day one; requiring spatial redesign first would have shipped with almost nothing.

### 4 · 🏗️ How it works internally

**ChromeOS / desktop Android — verified, stable ground:**

| Requirement | Mechanism |
|---|---|
| Resizable windows | Window size classes + `WindowMetricsCalculator`; at targetSdk 36, `sw ≥ 600dp` displays ignore resize and orientation locks |
| Keyboard shortcuts | Compose `Modifier.onPreviewKeyEvent` / `onKeyEvent`; system shortcut helper via `Activity.onProvideKeyboardShortcuts` |
| Pointer | `Modifier.pointerHoverIcon`, hover-aware interaction sources, right-click via secondary button events |
| Drag and drop | Compose Foundation `Modifier.dragAndDropSource` / `dragAndDropTarget`, or the View `DragEvent` API |
| Files | Storage Access Framework — no assumptions about external storage layout |
| Multiple instances | Multi-window and multi-instance launches; do not assume a single Activity task |

**Android XR — treat as evolving:**

The developer surface centres on running existing Android apps as **2D panels** in a spatial
environment, with a separate spatial UI stack for apps that want depth, plus perception
capabilities for anchoring content to the real world. The conceptual shift is:

| Phone concept | XR analogue |
|---|---|
| The screen | An environment containing several panels at chosen depths and scales |
| Window size | Panel size *and* distance — legibility depends on both |
| Touch | Gaze + pinch, hand tracking, or controller |
| Foreground/background | Panels coexist; "your app" is one surface among many |
| Immersion | An explicit mode, not the default — most apps stay panels |

> 🟡 *Android XR's SDK surface, artifact names, and stability channel are moving quickly. Do not
> code against a specific XR API from memory — verify every class name against the current
> Android XR documentation and release notes before writing it down.*

### 5 · Example
Desktop-class input handling, which is the part you can write correctly today:

```kotlin
// Keyboard shortcuts. Use onPreviewKeyEvent so the shortcut wins before a focused
// text field consumes the keystroke — the usual cause of "Ctrl+F does nothing".
@Composable
fun DocumentScreen(onFind: () -> Unit, onSave: () -> Unit) {
    Box(
        Modifier
            .onPreviewKeyEvent { event ->
                if (event.type != KeyEventType.KeyDown) return@onPreviewKeyEvent false
                // isCtrlPressed on ChromeOS/desktop, isMetaPressed on external Apple keyboards.
                val modifier = event.isCtrlPressed || event.isMetaPressed
                when {
                    modifier && event.key == Key.F -> { onFind(); true }
                    modifier && event.key == Key.S -> { onSave(); true }
                    else -> false
                }
            }
            .focusable()   // A Box with no focus target never receives key events at all.
    ) {
        DocumentContent()
    }
}
```

```kotlin
// Pointer affordances: hover state and a real cursor. On a phone this code is inert;
// on ChromeOS its absence is immediately noticeable.
@Composable
fun ToolbarButton(label: String, onClick: () -> Unit) {
    val interactionSource = remember { MutableInteractionSource() }
    val hovered by interactionSource.collectIsHoveredAsState()

    Surface(
        onClick = onClick,
        interactionSource = interactionSource,
        modifier = Modifier.pointerHoverIcon(PointerIcon.Hand),
        color = if (hovered) MaterialTheme.colorScheme.surfaceVariant
                else MaterialTheme.colorScheme.surface,
    ) {
        Text(label, Modifier.padding(horizontal = 12.dp, vertical = 8.dp))
    }
}
```

```kotlin
// Accepting content dragged from another app — a baseline desktop expectation.
@OptIn(ExperimentalFoundationApi::class)
@Composable
fun DropTarget(onImageDropped: (Uri) -> Unit) {
    val target = remember {
        object : DragAndDropTarget {
            override fun onDrop(event: DragAndDropEvent): Boolean {
                val clipData = event.toAndroidDragEvent().clipData ?: return false
                // The URI belongs to another app: you must hold a permission grant to read it,
                // or the read silently returns null.
                repeat(clipData.itemCount) { i -> clipData.getItemAt(i).uri?.let(onImageDropped) }
                return true
            }
        }
    }

    Box(
        Modifier.dragAndDropTarget(
            shouldStartDragAndDrop = { event ->
                event.mimeTypes().any { it.startsWith("image/") }
            },
            target = target,
        )
    ) { DropZoneContent() }
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| Key events need a focus target | `onPreviewKeyEvent` on a `Box` that is not focusable never fires. This is the most common "my shortcut does not work" cause. |
| `onKeyEvent` fires after the focused child | A `TextField` swallows Ctrl+F first. Use `onPreviewKeyEvent` for app-level shortcuts. |
| Dragged URIs need permission | Content from another app arrives as a URI whose read grant must be held; without it reads return null with no error. |
| ChromeOS may run x86/x86_64 | Native libraries built only for ARM ABIs will fail to load. Check your `abiFilters`. |
| Window resize is continuous, not discrete | Resizing a window recomposes constantly. Expensive work in a layout decision path shows up as drag lag. |
| Multiple instances break singleton assumptions | Two windows of your app can run simultaneously; a process-wide "current document" is a bug. |
| XR APIs from memory are almost certainly wrong | This is the fastest-moving surface in the chapter. Verify before writing any XR class name. |
| Panel legibility depends on distance, not dp | A layout that reads at 40 cm can be unreadable on a panel placed two metres away. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Tablet support equals ChromeOS support." | ChromeOS adds keyboard, trackpad, hover, right-click, window management, file workflows, and sometimes a different CPU architecture. |
| "XR requires rebuilding the app." | The baseline is running as a 2D panel. Spatial UI is opt-in and only worth it when depth improves the task. |
| "Desktop windowing is a ChromeOS-only concern." | Desktop windowing applies across form factors at `sw ≥ 600dp`, and at targetSdk 36 the resizability overrides come with it. |
| "Keyboard support means handling Enter." | It means shortcuts, tab order, focus visibility, shortcut discovery, and Escape-to-dismiss. |
| "XR is just VR with Android apps." | The default experience is panels coexisting in the user's real environment, not full immersion. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Reuse | Adaptive work done for tablets carries over almost entirely | Input affordances (hover, shortcuts, drag) are additional, not automatic |
| ChromeOS | Real productivity usage; large-screen quality lifts Play visibility | x86 ABI, multi-instance, and file workflows are extra QA lanes |
| Desktop windowing | Same APIs as foldables and tablets | Continuous resize makes layout cost visible |
| XR panels | Existing app appears with no work | Legibility and comfort at distance still need review |
| XR spatial UI | Genuinely new interaction for spatial tasks | 🧪 evolving APIs; verify everything; small addressable audience today |

### 9 · 🎯 When to use / avoid

| Situation | Do |
|---|---|
| App is distributed on ChromeOS or used on tablets | ✅ Add keyboard, pointer, and drag-and-drop support |
| Content creation, notes, docs, code, spreadsheets | ✅ Desktop affordances are table stakes |
| Single-purpose phone-only utility | 🟠 Verify it *works* resized; skip deep desktop affordances |
| XR as a strategic bet today | 🧪 Validate 2D panel behaviour first, then prototype spatial only if depth adds value |
| Writing XR API code from memory | 🔴 Do not — verify against current documentation first |

### 10 · 🔍 How to observe it

```bash
# Desktop windowing / freeform on a phone or tablet, to test continuous resize.
adb shell settings put global enable_freeform_support 1

# Which ABIs does the build actually ship? (ChromeOS x86_64 needs an x86_64 slice.)
apkanalyzer apk features app-release.apk | grep -i abi
unzip -l app-release.apk | grep "lib/"

# Simulate a hardware keyboard and verify shortcut routing.
adb shell input keyevent --longpress KEYCODE_CTRL_LEFT KEYCODE_F
adb shell dumpsys input | grep -iE "keyboard|mouse|stylus"

# Is the window actually resizable at your target SDK?
adb shell dumpsys activity activities | grep -iE "resizeMode|bounds"
```

### 11 · 📚 References
- Android Developers — Android XR: <https://developer.android.com/xr>
- Android Developers — Android on ChromeOS (large screens, keyboard, trackpad, mouse): <https://developer.android.com/chrome-os>
- Android Developers — orientation, aspect ratio, and resizability at API 36: <https://developer.android.com/develop/adaptive-apps/guides/app-orientation-aspect-ratio-resizability>

---
## On-device AI

### 1 · In one line
✅ On-device AI trades model capacity for **privacy, latency, offline capability, and zero per-call cost** — and it moves memory, thermal, quality, and versioning problems from your server onto the user's phone.

### 2 · The problem it solves
Cloud inference has four structural costs that no amount of engineering removes:

| Cloud cost | Concrete impact |
|---|---|
| Data leaves the device | A "summarise my messages" feature must upload the messages. That is a privacy review, a DPA, and a user-trust conversation. |
| Network round trip | 200–800 ms before the first token, and nothing at all on the underground or a plane. |
| Per-call billing | A free-tier feature used by a million users is a line item that scales with success. |
| Availability | Your feature is down when the provider is down. |

On-device inference removes all four. What it cannot remove is that the model must fit in a phone's memory, run within a thermal budget, and be updated on devices you do not control.

### 3 · Why it was designed this way
Android's stack answers a layered question: *who owns the model?*

- **ML Kit turnkey APIs** — Google owns the model and the pre/post-processing. You call `process()` and get results. Zero ML expertise required.
- **ML Kit GenAI APIs** — Google owns a *shared* foundation model (Gemini Nano) living in the **AICore** system service. Apps do not each ship a multi-gigabyte model; they share the one on the device. That is the whole design point: storage and update cost amortised across every app.
- **LiteRT / MediaPipe** — you own the model. Full control, full responsibility for size, quantisation, and accuracy.
- **Cloud (via your backend)** — someone else owns a much larger model; you own the proxy.

AICore is also why on-device GenAI can make a *privacy* claim rather than just a latency claim: it follows Private Compute Core principles — restricted package binding (isolated from most other packages, changeable only by a full OTA), **no direct internet access** (model downloads route through the open-source Private Compute Services APK), and per-request isolation with no retention of inputs or outputs.

### 4 · 🏗️ How it works internally

**GenAI layer**

| Piece | Tag | What it is |
|---|---:|---|
| **Gemini Nano** | ✅ | Google's on-device foundation model, run by AICore, updated with the system rather than by your app |
| **AICore** | ✅ | The Android system service that hosts the model, applies safety filters, manages LoRA adapters, and drives hardware accelerators |
| **ML Kit GenAI APIs** | ✅ | High-level APIs over Gemini Nano: **Summarization**, **Proofreading**, **Rewriting**, **Image Description**, **Speech Recognition**, and **Prompt** (custom text-only or multimodal). Each offers streaming and non-streaming results |
| Device support | 🟠 | The feature-specific APIs ship on a published device list (Pixel 9/10 families plus specific Honor, iQOO, Lenovo, Motorola, OnePlus, and OPPO models at time of writing) and are expanding. The Prompt API's support differs from the feature-specific APIs |
| Terms | 🟠 | The GenAI APIs carry additional ML Kit terms; safety of your client and your UX is explicitly your responsibility |

**Classic ML layer**

| Tool | Tag | Use | Trade-off |
|---|---:|---|---|
| ML Kit turnkey (barcode, text recognition, face detection, translation, smart reply, digital ink) | ✅ | Solved problems, no model work | **Bundled** models increase APK size but work on first launch; **Play-services-delivered** models keep the APK small but need a first-run download and a "not ready yet" state |
| **LiteRT** | ✅ | Custom models — the current name and next generation of **TensorFlow Lite** | Migration guidance from TFLite naming still applies to older code and docs |
| **MediaPipe** | ✅ | Prebuilt vision/audio/text task pipelines and graphs | Excellent for real-time perception; graph complexity grows quickly |
| GPU delegate | ✅/🟠 | Accelerate supported operators | Warm-up cost, precision differences, wide device variance |
| CPU / XNNPACK | ✅ | Reliable fallback everywhere | Slower but predictable — measure before assuming GPU wins |
| **NNAPI** | 🔴 | Introduced in Android 8.1, **deprecated in Android 15** | Do not use for new code. The documented migration path is TensorFlow Lite in Google Play services (optionally with the GPU delegate) |
| Quantisation | ✅ | int8/float16 weights: smaller download, faster inference, less memory | Measurable accuracy loss — evaluate on *your* data, not the model card's |

**Key delivery**

| Option | Tag | Notes |
|---|---:|---|
| Backend proxy | ✅ | Keys stay server-side; you get auth, quotas, logging, filtering, and the ability to switch providers |
| Firebase AI Logic | ✅/🟠 | Managed app-facing access to Gemini with Firebase controls; still add App Check and quotas |
| LLM API key in the APK | 🔴 | **Never.** See caveats |

### 5 · Example

```kotlin
// Capability gating is the architecture, not a detail. Availability varies by device,
// by model download state, and by thermal headroom — all of which change at runtime.
sealed interface SummaryResult {
    data class OnDevice(val text: String) : SummaryResult
    data class Cloud(val text: String) : SummaryResult
    data class Unavailable(val reason: Reason) : SummaryResult

    enum class Reason { NO_MODEL, DOWNLOADING, THERMAL_THROTTLED, OFFLINE }
}

/**
 * Implemented in :app over the ML Kit GenAI Summarization client.
 * 🟡 Verify the exact ML Kit GenAI client/builder signatures against current ML Kit docs
 *    before writing them — the artifact is `com.google.mlkit:genai-summarization`, and the
 *    client exposes feature-status checks, an explicit feature download, and inference.
 */
interface OnDeviceSummarizer {
    suspend fun isReady(): Boolean
    suspend fun summarize(text: String): String
}

class SummarizeArticle(
    private val onDevice: OnDeviceSummarizer,
    private val backend: BackendSummarizer,   // proxies to a server-held API key
    private val thermal: ThermalGate,
    private val network: NetworkMonitor,
) {
    suspend fun invoke(article: String): SummaryResult = when {
        // Order matters: prefer local for privacy, but never queue work onto a hot device.
        thermal.isThrottled() -> fallback(article, SummaryResult.Reason.THERMAL_THROTTLED)
        onDevice.isReady() -> SummaryResult.OnDevice(onDevice.summarize(article))
        else -> fallback(article, SummaryResult.Reason.NO_MODEL)
    }

    private suspend fun fallback(article: String, reason: SummaryResult.Reason) = when {
        // The UX copy MUST match the path taken. "Processed privately on your device" is a
        // false statement the moment you silently fall back to a server.
        network.isOnline() -> SummaryResult.Cloud(backend.summarize(article))
        else -> SummaryResult.Unavailable(reason)
    }
}
```

```kotlin
// Thermal gating, using the platform API rather than guessing from CPU load.
class ThermalGate(context: Context) {
    private val powerManager = context.getSystemService(PowerManager::class.java)

    fun isThrottled(): Boolean =
        powerManager.currentThermalStatus >= PowerManager.THERMAL_STATUS_MODERATE

    /** Stop sustained inference the moment the system says it is getting hot. */
    fun observe(executor: Executor, onStatus: (Int) -> Unit): AutoCloseable {
        val listener = PowerManager.OnThermalStatusChangedListener { onStatus(it) }
        powerManager.addThermalStatusListener(executor, listener)
        return AutoCloseable { powerManager.removeThermalStatusListener(listener) }
    }
}
```

```kotlin
// 🔴 NEVER. The key is a string in the APK; decompiling it takes seconds, and ProGuard
// does not encrypt string constants — it only renames symbols.
//
//   private const val GEMINI_API_KEY = "AIza..."          // extractable
//   val model = GenerativeModel(modelName = "…", apiKey = GEMINI_API_KEY)
//
// ✅ Instead: call YOUR backend, which holds the key, enforces auth and per-user quota,
//    logs for abuse detection, and can rotate the key without an app release.
class BackendSummarizer(
    private val client: HttpClient,
    private val appCheck: AppCheckTokenProvider,
) {
    suspend fun summarize(text: String): String {
        // Resolve the attestation token BEFORE the request builder: Ktor's builder lambda is
        // not a suspend context, so a suspending call inside it will not compile.
        val token = appCheck.currentToken()
        return client.post("https://api.example.com/v1/summarize") {
            // App Check / Play Integrity attestation raises the cost of abuse — but it is
            // an anti-abuse signal, not an authorization boundary. Still require a user token.
            header("X-Firebase-AppCheck", token)
            setBody(SummarizeRequest(text))
        }.body<SummarizeResponse>().summary
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| Caveat | What actually happens |
|---|---|
| **An LLM API key in an APK is a public key** | APKs are downloadable and decompilable. Obfuscation renames symbols; it does not encrypt string constants or native data. Expect the key to be extracted and billed against within days of any traction. |
| GenAI availability is a small, specific device list | Feature-specific GenAI APIs ship on named device families and are expanding. Designing a core feature that requires them makes it unavailable to most of your users. |
| The first GenAI call may trigger a download | AICore may need to fetch the model or a feature adapter. Your UI needs an explicit "preparing" state, not a spinner that never resolves. |
| Sustained inference heats the device and the system throttles you | Benchmarks run cold. A user summarising ten articles hits `THERMAL_STATUS_MODERATE` and inference time doubles. Gate on `PowerManager.currentThermalStatus`. |
| Bundled ML Kit models inflate the APK; delivered models fail on first run offline | Neither option is free. Choose per feature and handle the "model not downloaded" state explicitly. |
| Camera pipelines lose time before inference ever starts | `YUV_420_888` → RGB conversion and tensor allocation frequently cost more than the model. Profile preprocessing separately. |
| Quantisation accuracy loss shows up in the tail | Aggregate accuracy barely moves while a specific class collapses. Evaluate per-class on representative data. |
| Model output is not a stable contract | The same input can produce different text across model versions delivered by system updates. Never parse GenAI output with a strict regex; never store it as a key. |
| NNAPI code still compiles | Deprecated since Android 15, but nothing stops you calling it. Migrate to the documented Play-services TensorFlow Lite path. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "On-device means private by definition." | Only for the path that actually ran on-device. A silent cloud fallback breaks the promise your UI made. Make the path visible in the UX and in your privacy documentation. |
| "Gemini Nano is available on all modern Android phones." | It runs in AICore on supported devices, on a published and expanding list. Runtime capability checks are mandatory. |
| "LiteRT is a new runtime replacing TensorFlow Lite." | LiteRT *is* TensorFlow Lite, renamed and evolved. It is the same lineage, not a competing product. |
| "NNAPI is the way to get hardware acceleration." | NNAPI was introduced in Android 8.1 and deprecated in Android 15. Use TensorFlow Lite in Google Play services with delegates. |
| "ProGuard/R8 protects my API key." | R8 renames and shrinks; it does not encrypt. String constants survive intact and are trivially recovered. |
| "GPU delegate is always faster." | Unsupported operators fall back to CPU with transfer overhead, and warm-up can dominate short inferences. Measure per device class. |
| "The model is a static asset, so versioning does not matter." | System-delivered models change under you. Log the model/adapter version with every quality metric or your analytics are uninterpretable. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ On-device | ❌ Cost |
|---|---|---|
| Privacy | Input, inference, and output stay local | Only true when no fallback fired |
| Latency | No network round trip | Bounded by device silicon; cold start and model load are real |
| Cost | No per-call server bill | Engineering cost of capability gating, fallback, and evaluation |
| Offline | Works with no connectivity | Model must already be present |
| Capacity | Sufficient for summarise/proofread/classify/detect | Frontier-scale reasoning needs the cloud |
| Storage | Shared Gemini Nano avoids per-app model downloads | Bundled custom models add directly to APK size |
| Operations | No inference infrastructure to run | You cannot hotfix a bad model — it ships with the OS or with your app |

### 9 · 🎯 When to use / avoid

| Situation | Choose |
|---|---|
| Summarise, proofread, rewrite, describe an image, transcribe speech | ✅ ML Kit GenAI, with a documented fallback |
| Barcode, OCR, face detection, translation, handwriting | ✅ ML Kit turnkey APIs — do not train your own |
| A custom model you own (domain classifier, on-device ranking) | ✅ LiteRT, or MediaPipe for perception pipelines |
| Long-form generation, complex reasoning, large context | ❌ Cloud via your backend |
| Sensitive input that must never leave the device | ✅ On-device only — and disable the feature rather than falling back |
| Real-time camera inference | 🟠 MediaPipe; budget preprocessing and thermals before committing |
| Any direct LLM provider call from the app | 🔴 Never — always proxy through a backend you control |

### 10 · 🔍 How to observe it

```bash
# Is AICore even present on this device?
adb shell pm list packages | grep -i aicore
adb shell dumpsys package com.google.android.aicore | grep -E "versionName|versionCode"

# Force thermal throttling to test the degraded path you almost certainly never exercised.
adb shell cmd thermalservice override-status 3     # 3 = SEVERE
adb shell cmd thermalservice reset

# Power and thermal attribution over a real session.
adb shell dumpsys thermalservice
adb shell dumpsys batterystats --charged com.example.app

# Inference timing: release build, real device, cold and warm, measured separately from
# preprocessing. Perfetto with the app's own trace sections is the honest tool.
adb shell perfetto -o /data/misc/perfetto-traces/trace -t 20s sched freq idle am wm gfx view
```

In code, wrap each stage in `androidx.tracing.trace("preprocess")` / `trace("inference")` /
`trace("postprocess")` so Perfetto shows where the time actually goes — teams routinely
discover that the model is the fast part.

### 11 · 📚 References
- Android Developers — Gemini Nano and AICore (architecture, Private Compute Core properties): <https://developer.android.com/ai/gemini-nano>
- ML Kit — GenAI APIs overview (Summarization, Proofreading, Rewriting, Image Description, Speech Recognition, Prompt; device support; streaming): <https://developers.google.com/ml-kit/genai>
- LiteRT — the next generation of TensorFlow Lite: <https://developers.google.com/edge/litert>
- Android Developers — NNAPI migration guide (deprecated in Android 15; migrate to TensorFlow Lite in Play services): <https://developer.android.com/ndk/guides/neuralnetworks/migration-guide>
- Cross-link: [18 · Security & Privacy](18-security-and-privacy.md) for App Check, Play Integrity, and key handling.

---

## Precise definitions

The vocabulary in this chapter is routinely used loosely in job interviews, RFCs, and vendor
marketing. These are the distinctions that change decisions.

| Term | Precise definition | Why the imprecision costs you |
|---|---|---|
| **Multiplatform** | One codebase compiled to *multiple native targets*, each producing a platform-idiomatic artifact (DEX, a Mach-O framework, JS, Wasm). The code is shared; the runtime is the platform's. | KMP is multiplatform. Saying "KMP is cross-platform" invites the question "so where's the shared UI?" — and the answer is "there isn't one". |
| **Cross-platform** | One codebase running on multiple platforms through a *portable runtime or renderer* the framework ships (Flutter's engine, a JS engine, a WebView). | Cross-platform frameworks carry their runtime in your binary and abstract the platform away. Multiplatform ones do not. This is the size and fidelity difference. |
| **Shared logic** | Domain rules, data access, validation, serialisation, and state computation live in one place; every platform renders it with its own toolkit. | The default and lowest-risk KMP posture. It is what "we use KMP" means in most production apps. |
| **Shared UI** | The *view layer itself* is written once and rendered on every platform (Compose Multiplatform, Flutter). | Shared UI is a product and organisational decision. Conflating it with shared logic is how teams commit to shared UI without ever deciding to. |
| **`expect` / `actual`** | A compile-time declaration-matching mechanism: `expect` states a shape in common code, `actual` supplies it per target, resolved during that target's compilation. | It is not inheritance and not dependency injection. There is no runtime dispatch and no way to substitute an implementation in a test. |
| **Source set** | A set of Kotlin sources compiled together for one or more targets, with visibility of only the APIs common to all of them. | Explains why `commonMain` cannot see `java.io.File`, and why the compiler stops you rather than the linker. |
| **`klib`** | Kotlin's intermediate library format for common and Kotlin/Native code, consumed by the final link step. | It is why a "Kotlin library" can still be unusable in `commonMain`: no klib for your target, no dependency. |
| **XCFramework** | An Apple bundle containing per-architecture slices (device, simulator) of the same framework. | One artifact, several slices. Shipping only the device slice is why "it builds on my Mac but not in the simulator". |
| **Window size class** | A coarse bucket (compact / medium / expanded) derived from the **current window's** width and height in dp. | It is a property of the window, not the device. The same tablet is compact in split-screen. |
| **Posture** | A derived state (table-top, book) computed from `FoldingFeature.state` and `orientation`. | The platform gives you the feature; the posture is your interpretation. There is no `Posture` type in the SDK. |
| **`RemoteViews`** | A parcelable description of a whitelisted view tree plus permitted mutations, applied by a *host* process. | Explains every widget limitation at once: no custom drawing, no lambdas, no live state, size-limited payload. |
| **Host process** | The process that renders content your app describes — launcher/SystemUI for widgets, the car host for Car App Library templates, the watch face for complications. | If you cannot name the host, you cannot reason about why an API is constrained. |
| **On-device inference** | Model execution entirely on the device's own CPU/GPU/NPU, with no request leaving the device. | A silent cloud fallback makes the phrase false. If your UI claims it, the fallback must be visible or disabled. |
| **Quantisation** | Representing weights and activations at lower precision (e.g. int8, float16) to shrink and speed up a model. | Buys size and latency, costs accuracy — and the loss is usually concentrated in specific classes, not spread evenly. |
| **Delegate** | A LiteRT component that offloads supported operators to specific hardware (GPU, vendor NPU). | Unsupported operators fall back to CPU with transfer overhead, which is why "GPU delegate" is not synonymous with "faster". |

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `expect` / `actual` | [**Bridge**](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#bridge) 🟡 | Common code depends on an abstraction while each target supplies the implementation — but the binding is done by the compiler, not by a hand-written hierarchy, so it is Bridge-shaped rather than canonical GoF. | Abstraction = the `expect` declaration in `commonMain`; Implementor = the per-target `actual`; Client = shared code; the *source-set graph* owns the wiring, and the dependency points from `commonMain` outward to nothing (targets depend on common, never the reverse). |
| Platform service wrappers (`SecureRandomProvider`, DataStore factories) | [**Adapter**](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) ✅ | An incompatible platform API is wrapped to satisfy an interface the shared code already expects. | Target = the `commonMain` interface; Adapter = `androidMain`/`iosMain` implementation; Adaptee = `java.security.SecureRandom`, `NSFileManager`, `arc4random_buf`. `:shared:domain` owns the Target and never sees the Adaptee. |
| Ktor client engines | [**Strategy**](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | The transport algorithm varies (OkHttp / Darwin / CIO) while `HttpClient`'s request pipeline is fixed. | Strategy = `HttpClientEngine`; Context = `HttpClient`; Client = shared repository. Selection is by source-set dependency, resolved at link time. |
| Room / SQLDelight platform drivers | [**Abstract Factory**](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory) 🟡 | A per-platform builder produces a family of related objects (connection, statement, transaction) behind one API. | Factory = `getDatabaseBuilder()` per platform; Product = `RoomDatabase`/driver; Client = shared DAOs. |
| `RemoteViews` | [**Command**](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) ✅ | A serialised list of operations is created in one process and *executed later, elsewhere* — the textbook motivation for Command. | Command = the parcelled action list; Invoker = launcher/SystemUI; Receiver = the host's inflated view hierarchy; Client = your app process. `AppWidgetManager` is the transport. |
| `PendingIntent` | [**Command**](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) ✅ | An action, its target, and its caller identity are packaged as a token another process can trigger without knowing what it does. | Command = `PendingIntent`; Invoker = host process; Receiver = your Activity/Receiver/Service; the system mediates and re-asserts *your* identity at execution time. |
| Glance | [**Facade**](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) ✅ | A simple Compose-shaped API hides `RemoteViews` construction, `AppWidgetManager`, DataStore-backed state, and the Binder push. | Facade = `GlanceAppWidget`; Subsystem = RemoteViews + AppWidgetManager + Glance state store; Client = widget author. The facade constrains rather than merely simplifies. |
| Car App Library templates | [**Abstract Factory**](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory) 🟡 + host-side rendering | The app builds a family of abstract UI descriptions (`ListTemplate`, `Row`, `Action`); a host chooses concrete widgets per OEM. | Client = your `Screen`; Product = `Template`; the concrete factory lives in the *host*, which is why you cannot style the result. |
| Window size class → layout selection | [**Strategy**](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Interchangeable layout algorithms selected at runtime from window state. | Context = the adaptive screen composable; Strategy = compact / list-detail / expanded layout; Input = `WindowSizeClass` + derived posture. |
| Activity embedding | [**Composite**](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#composite) 🟡 | Several Activities are presented as one split whole; leaf and composite are not uniformly typed, so it is approximate. | Whole = the split task; Parts = Activities; Coordinator = `SplitController` + rules. |
| LiteRT delegates | [**Strategy**](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Execution backend for supported operators is swapped without changing the graph. | Strategy = GPU / XNNPACK / vendor delegate; Context = the LiteRT interpreter; Input = the model graph. |
| ML Kit (turnkey and GenAI) | [**Facade**](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) ✅ | One call hides model acquisition, AICore IPC, adapters, safety filtering, and post-processing. | Facade = the ML Kit client; Subsystem = AICore / model / delegate / adapter; Client = your feature. |
| On-device → cloud → unavailable gating | [**Chain of Responsibility**](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | Each handler either services the request or passes it on; approximate because the chain is usually a fixed `when`, not a dynamic linked list. | Handlers = on-device → backend → unavailable; Request = the AI task; Result = output or a typed reason. |
| `AppWidgetProvider` | **not** the GoF Observer despite the callbacks ✅ | It is a `BroadcastReceiver` — an entry point invoked by the system, with no subscription registry it owns and no subject it observes. | System = broadcaster; your receiver = a manifest-declared endpoint. Calling it Observer hides the fact that it has no `Context` lifetime. |
| Compose Multiplatform | **not** an Abstract Factory over platform widgets ✅ | It does not map `Button` to `UIButton`. It reimplements the UI layer on Skia and draws everything itself. | Runtime = shared; UI layer = reimplemented per platform. This is exactly why UIKit-specific effects are unavailable. |

```mermaid
flowchart LR
    Domain["`:shared:domain`<br/>use cases, rules"] --> Port["Common interface<br/>(Target)"]
    Port --> AndroidImpl["androidMain adapter"]
    Port --> IosImpl["iosMain adapter"]
    AndroidImpl --> AndroidSDK["Android SDK"]
    IosImpl --> AppleSDK["Foundation / POSIX"]
    Domain --> Api["`:shared:api` facade<br/>(the only exported ABI)"]
    Api --> Swift["Swift / SwiftUI"]
```

---

## 🎤 Senior-level questions

- **Q1 · Why does `expect`/`actual` exist when a `commonMain` interface plus dependency injection does the same job?**
  **A:** They solve different halves of the problem. An interface gives runtime substitutability and testability but nothing *forces* a platform to provide an implementation — a missing binding is a runtime failure on one platform. `expect`/`actual` gives a compile-time guarantee resolved during that target's compilation: if `iosArm64` links, an implementation exists. It also allows `actual typealias`, so an existing platform type (`java.util.UUID`, `NSUUID`) can *be* the implementation with zero wrapper cost — impossible with an interface you do not own. The price is rigidity: `expect class` has no vtable, so you cannot fake it in tests. The practical rule is `expect` for singular OS primitives, interfaces for anything you will substitute.

- **Q2 · Why was Kotlin/Native's freezing model abandoned, given that it made data races impossible by construction?**
  **A:** It made data races impossible by making *shared mutable state* impossible, and that is a much bigger restriction than it sounds. Freezing was transitive, so freezing one DTO froze everything reachable from it — a logger caught in the graph froze your dependency tree. Violations surfaced as `InvalidMutabilityException` at runtime, on iOS only, often only under concurrency. The result: the same Kotlin behaved differently on the two platforms, which destroys KMP's core premise. The replacement adopts a shared heap with a concurrent mark-and-sweep collector, accepting GC pauses and a larger runtime so that Kotlin means the same thing everywhere. Safety moved from "the runtime forbids it" to "you synchronise, exactly as on the JVM."

- **Q3 · Why are app widgets so limited when the device clearly has the power to render anything?**
  **A:** Power is not the constraint; **process isolation** is. The widget is rendered by the launcher or SystemUI, not by your app, and your app is usually dead. Letting apps run drawing code in the launcher would put arbitrary third-party code in a system-critical process. So the payload must be parcelable (no lambdas, no view subclasses), the host applies only whitelisted reflective mutations (no `onDraw`), Binder caps the transaction at roughly 1 MB (no large bitmaps), and interaction must be a `PendingIntent` so the system can re-assert your identity when the action finally runs. Glance changes the authoring experience and none of these constraints.

- **Q4 · A shared `Flow` causes duplicate network calls — but only on iOS. Diagnose it.**
  **A:** Two independent causes usually compound. First, coldness: a `flow { }` builder restarts its producer per collector, so two subscribers means two fetches. Second, the Swift bridge: Swift has no native `Flow`, so each bridging wrapper typically starts its own collection, and iOS view models are frequently recreated where the Android `ViewModel` is retained across configuration changes. Diagnosis: log the producer entry with a collector id; check whether the Android side gets one call and iOS two. Fix: put a `StateFlow` behind a single owned `CoroutineScope` in the repository, and export a callback-based subscription returning an explicit `Cancellable` rather than exporting `Flow` at all — raw `Flow` across the ObjC boundary is also the leading cause of "the iOS app hangs" reports.

- **Q5 · A widget shows data from three hours ago even though the database is current. Walk through your diagnosis.**
  **A:** Start from the mechanism: nothing observes your database on the host's behalf. Check, in order — (1) does the write path actually call `update()`/`updateAll()` after committing, or does it rely on `updatePeriodMillis`, whose floor is 30 minutes and which Doze delays further? (2) Is widget state durable, or is `provideGlance` reading an in-memory singleton that died with the process? `adb shell dumpsys appwidget` shows the last update time. (3) If updates are scheduled through WorkManager, is the job even present in `dumpsys jobscheduler`, or was it dropped under background restrictions? (4) Is the update idempotent — replayed deliveries must not corrupt state. The overwhelmingly common answer is (1).

- **Q6 · An on-device model is fast in benchmarks and janky in production. What is your investigation path?**
  **A:** Four suspects, in order of frequency. **Thermals** — benchmarks run cold; sustained use pushes `PowerManager.currentThermalStatus` to `MODERATE` or worse and inference time can double. Reproduce with `adb shell cmd thermalservice override-status 3`. **Preprocessing** — camera pipelines burn more time on `YUV_420_888`→RGB conversion and tensor allocation than on the model; trace the three stages separately with `androidx.tracing`. **Delegate behaviour** — unsupported operators fall back to CPU with transfer overhead, and GPU warm-up can dominate short inferences. **Device mix** — flagship testing hides low-end reality; segment your metrics by device class. Always measure in a release build with Perfetto, never a debug build.

- **Q7 · Why does targetSdk 36 make adaptive layout urgent rather than merely advisable?**
  **A:** Because the escape hatch is gone. On displays with smallest width ≥ 600 dp — tablets, foldable inner displays, and desktop windowing on any form factor — apps targeting API 36 are treated as resizable and multi-window-capable, and `screenOrientation`, aspect-ratio restrictions, and `resizeableActivity="false"` are ignored. A portrait-locked phone layout that was previously letterboxed now runs full-screen and rotates. The design rationale is that user and device windowing preferences should outrank an app's manifest request. The engineering consequence is that layouts which were never tested at those sizes are now user-visible, and the Play `targetSdk` floor means you cannot stay behind indefinitely.

- **Q8 · Why is shipping a Gemini/LLM API key in an APK unacceptable even with R8 and string obfuscation?**
  **A:** An APK is a file on an untrusted device. R8 renames and shrinks symbols; it does not encrypt string constants, and native segments are equally readable. Anyone can download the APK, decompile it, and recover the key — and unlike a stolen user token, a provider key usually has no per-user scope, no quota, and no revocation without an app release. The correct architecture is a backend proxy: the key stays server-side, you enforce authentication and per-user quota, log for abuse detection, filter inputs and outputs, and rotate keys without shipping. App Check or Play Integrity attestation raises the cost of abuse but is an anti-abuse *signal*, not an authorisation boundary — you still need a user identity.

- **Q9 · Your CI is green, the Android app ships, and the iOS build breaks on a colleague's Mac with a missing `actual`. How did that happen and how do you prevent it?**
  **A:** `commonMain` is compiled once **per target**, and a missing `actual` is only an error when that target compiles. If CI runs on Linux, `iosArm64` never compiles, so the guarantee KMP advertises was never exercised. Prevention: a macOS CI lane running `linkDebugFrameworkIosArm64` and `iosSimulatorArm64Test` on every PR touching `:shared`. The same gap hides missing Ktor engines (Darwin absent → runtime failure on device), missing per-target KSP registrations for Room, and ObjC export errors. Declaring a target you never build is claiming support you do not have.

- **Q10 · How do you decide between KMP with native UI, Compose Multiplatform, and Flutter for a new consumer app?**
  **A:** Decide by *which layer you are willing to share* and by team reality, not benchmarks. If business rules are complex and UI quality is judged by users, share logic with KMP and keep UI native — highest fidelity, highest UI cost. If the team is Kotlin-heavy, the design system is custom rather than platform-conventional, and the iOS engineers have agreed, Compose Multiplatform shares both layers with iOS stable since the 1.8 release. If you have no Kotlin bench, need one small team, and the brand wants an identical custom UI on both platforms, Flutter is coherent — at the cost of its engine in your binary and Dart as a narrow skill. None removes native work: camera, Bluetooth, widgets, push, and every new OS API need native code in all three.

- **Q11 · An iOS engineer says the shared framework is "unusable from Swift." What went wrong technically, and what do you change?**
  **A:** Almost always the exported surface was designed for Kotlin, not for the ObjC bridge. `suspend` functions export as completion-handler methods; sealed hierarchies flatten into a base class Swift must downcast; generics degrade; Kotlin exceptions arrive as opaque `NSError`s or crash with a bare `SIGABRT`; and `Flow` has no Swift equivalent at all. The fix is architectural: funnel everything through one `:shared:api` module whose types are flat value classes, whose errors are explicit codes rather than thrown exceptions, and whose subscriptions return an explicit `Cancellable` the iOS view model cancels in `deinit`. Keep the sealed types and coroutines internal. As a bonus, a single narrow export module means internal refactors stop changing the ObjC header and stop breaking Xcode builds.

- **Q12 · Why can a Car App Library app not hard-code "show 8 rows"?**
  **A:** Because the renderer is the *host*, not your app, and content limits are a safety parameter that varies by head unit and by driving state. Query `ConstraintManager.getContentLimit(CONTENT_LIMIT_TYPE_LIST)` at render time; a hard-coded number works on one OEM screen and is silently truncated on another. This is the same architectural shape as widgets — your process describes, another process renders — but the motivation differs: widgets are constrained for system security and performance, car templates for driver safety and certification.

- **Q13 · A foldable layout overlaps the hinge, but only on some devices and only sometimes. Diagnose it.**
  **A:** Three classic causes. (1) The posture was inferred from width, orientation, or device brand instead of `FoldingFeature` — that works on the device you tested and nothing else. (2) `FoldingFeature.bounds` is expressed in **window** coordinates, but the overlay positions itself from display coordinates; in split-screen or desktop windowing the window origin shifts and the overlay lands on the crease. (3) `isSeparating` was ignored, so a `FLAT` fold that does not split the window was treated as one that does. Fix by collecting `WindowInfoTracker.windowLayoutInfo(activity)`, deriving posture from `state` + `orientation` + `isSeparating`, and translating `bounds` through `positionInWindow()` before comparing against composable coordinates.

- **Q14 · You add one KMP library and the iOS app grows by several megabytes. Why, and what do you do?**
  **A:** Kotlin/Native statically links what you use plus its transitive klibs, and KMP libraries commonly drag in Okio, atomicfu, or serialization runtime. On Android those are shrunk by R8; on iOS there is no equivalent whole-program shrinker, so growth is closer to the raw dependency size. Investigate by building `linkReleaseFrameworkIosArm64` before and after and comparing the framework binary size, and inspect the klib dependency set with `./gradlew :shared:dependencies --configuration iosArm64CompileKlibraries`. Options: keep the dependency out of `commonMain` and use it only in `androidMain`, choose a lighter alternative, or accept the cost deliberately with a recorded size budget.

---

## ✅ Best practices checklist

- 🔴 **Never ship an LLM or cloud-AI provider API key in an APK.** Proxy through a backend that holds the key, enforces per-user quota, and can rotate without a release.
- 🔴 **Build every KMP target you declare, in CI, on every PR that touches shared code.** A target that never compiles is support you do not have.
- 🔴 **Never let a Kotlin exception cross the Swift boundary.** Convert to typed error codes at the `:shared:api` facade; an `NSError` from Kotlin is undiagnosable in Xcode.
- 🔴 **Persist all widget state durably.** Your process is routinely dead while the widget is on screen; in-memory state is a guaranteed stale-widget bug.
- 🔴 **Push widget updates from your data-change path.** `updatePeriodMillis` has a 30-minute floor and is delayed further by Doze — it is a fallback, not a mechanism.
- 🔴 **Set explicit initial focus and restore focus on every TV screen.** Without it the app appears frozen and there is no touch fallback.
- 🔴 **Never use `HostValidator.ALLOW_ALL_HOSTS_VALIDATOR` in a release car app.** Gate it on the debuggable flag.
- 🔴 **Capability-gate every on-device AI call and make the fallback path visible in the UX.** "Processed on your device" becomes false the moment you silently call a server.
- 🔴 **Derive layout from window metrics, never from device category or `DisplayMetrics`.** The same device is compact in split-screen and expanded full-screen.
- 🟠 Start KMP at `:shared:domain` with one genuinely duplicated use case — not with a screen, which exercises the hardest part for the least value.
- 🟠 Funnel the entire Swift-facing surface through a single `:shared:api` module of flat value types, so internal refactors stop breaking Xcode builds.
- 🟠 Keep `commonMain` free of `Context`, UIKit, `java.time`, and `java.io.File`; if it will not compile for `iosArm64`, it does not belong there.
- 🟠 Prefer a `commonMain` interface plus injection over `expect class` whenever you will need a test double.
- 🟠 Audit a library's published variants *before* adding it to `commonMain` — Kotlin source is irrelevant, Gradle metadata is not.
- 🟠 Attack shared-code build time on both axes: split into small modules, and cache the Kotlin/Native `~/.konan` directory plus the Gradle build cache in CI — otherwise the macOS lane becomes the slowest thing you own.
- 🟠 Guard shared mutable state with `Mutex` or dispatcher confinement — the new memory manager removed freezing, not data races.
- 🟠 Register KSP for every target when using Room KMP, and keep the database builder as the only per-platform code.
- 🟠 Treat Compose Multiplatform on iOS as a product decision with an accessibility and IME review, not just a technical capability.
- 🟠 Test adaptive layouts in split-screen, freeform, rotated, and both fold postures before shipping a targetSdk 36 update — and add keyboard shortcuts (via `onPreviewKeyEvent`), hover states, and drag-and-drop for ChromeOS and tablet users.
- 🟠 On Wear OS, build value into tiles and complications first — those are the surfaces users actually see — and read sensors through Health Services rather than `SensorManager`, whose direct polling prevents the whole device from idling.
- 🟠 Query `ConstraintManager` for car content limits instead of hard-coding row counts.
- 🟠 Trace preprocessing, inference, and post-processing separately; on camera pipelines the model is frequently the fast part.
- 🟠 Gate sustained inference on `PowerManager.currentThermalStatus`, and test the throttled path with `cmd thermalservice override-status`.
- 🟠 Version models like code: log the model/adapter version with every quality metric, keep an evaluation set, and be able to roll back.
- 🟠 Verify fast-moving product names (Android XR APIs, ML Kit GenAI surfaces, Compose Multiplatform target status) against current release notes before writing them into code or documentation.

---

**Previous:** [← 21 · The Library Ecosystem](21-library-ecosystem.md) · **Index:** [README](README.md) · **Next:** [23 · Authentication & Identity →](23-authentication-and-identity.md)

