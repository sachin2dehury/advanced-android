# 24 · Library & API Design, AAR & Maven Publishing

> App code can be refactored with your app. Library code escapes into other people's builds, release trains, crash dashboards, legal audits, and mental models.

**In this chapter:** [Why library design is different](#why-library-design-is-different) · [Compatibility vocabulary](#compatibility-vocabulary) · [Kotlin and Android API design](#kotlin-and-android-api-design) · [Deprecation policy](#deprecation-policy) · [Mechanical API gates](#mechanical-api-gates) · [Versioning and release channels](#versioning-and-release-channels) · [AAR anatomy](#aar-anatomy) · [AAR consumption mechanics](#aar-consumption-mechanics) · [Maven publishing end to end](#maven-publishing-end-to-end) · [KMP publishing](#kmp-publishing) · [Library engineering practices](#library-engineering-practices) · [Design-system libraries](#design-system-libraries) · [Copy-pasteable templates](#copy-pasteable-templates)

---

## Why library design is different

**In one line:** a library's public API is a distributed contract; every public symbol is a promise to callers you cannot refactor.

### The problem it solves

App code has one owner, one release train, one binary, and one refactoring graph. A library has unknown callers, stale versions, Java/Kotlin mixes, custom R8 configs, old AGP/Kotlin versions, different minSdk policies, and legal/security expectations. A rename that is trivial in an app becomes a migration for everyone who compiled against you.

### Why it was designed this way

Library discipline exists because Android amplifies all five forces: memory pressure, frame deadlines, process lifecycle, the security sandbox, and fragmentation. If your SDK allocates during composition, retains an Activity, adds a permission, or breaks R8, the consuming app pays.

| Force | Library-specific pressure | Example failure |
|---|---|---|
| Memory pressure | Consumers blame your dependency for heap growth. | A UI library pulls a huge image stack transitively. |
| Frame deadline | Your code runs in someone else's draw/startup path. | A composable allocates during every recomposition. |
| Process lifecycle | SDK state cannot assume the process stays alive. | Token cache exists only in memory and refresh fails after process death. |
| Security sandbox | Permissions, exported components, IDs, and telemetry affect the app. | Analytics SDK silently collects data. |
| Fragmentation | Consumers vary AGP, Kotlin, R8, minSdk, OEMs, and Java/Kotlin. | Inline public function calls an API missing on consumer minSdk. |

### Real-world references read

| File | Concrete practice cited |
|---|---|
| `D:\Repos\backpack-android\README.md` | Maven Central artifacts `backpack-android` and `backpack-compose`, View + Compose support, demo app, `BpkTheme`, token APIs. |
| `D:\Repos\backpack-android\CONTRIBUTING.md` | Component generator, snapshot tests, local `publishToMavenLocal -Pversion=x.x.x-SNAPSHOT`, docs screenshots, token generation, experimental cleanup. |
| `D:\Repos\backpack-android\gradle-maven-push.gradle` | `maven-publish`, `singleVariant("release") { withSourcesJar() }`, `from components.release`, POM metadata, GitHub Packages credentials. |
| `D:\Repos\backpack-android\Backpack\build.gradle.kts` | View artifact uses `api` dependencies and `lintPublish(project(":backpack-lint"))`. |
| `D:\Repos\backpack-android\backpack-compose\build.gradle.kts` | Compose artifact exposes Compose APIs/BOM, generated tokens, and shipped lint. |
| `D:\Repos\backpack-android\backpack-lint\build.gradle.kts` | Lint module is JVM, `compileOnly(libs.lint.api)`, and declares `Lint-Registry-v2`. |
| `D:\Repos\backpack-android\.github\workflows\_build.yml` | CI gates detekt, lint, unit tests, connected tests, tokens, Roborazzi default/dark/RTL/themed screenshots. |
| `D:\Repos\backpack-android\.github\workflows\release.yml` | Release builds, uploads component list, publishes artifacts, updates design docs. |
| `D:\Repos\nowinandroid\docs\ArchitectureLearningJourney.md` | Official app architecture, UDF, repositories as public data API, local source of truth, WorkManager sync. |
| `D:\Repos\nowinandroid\docs\ModularizationLearningJourney.md` | `app`, `feature:api`, `feature:impl`, `core`, dependency direction, module graphs. |
| `D:\Repos\nowinandroid\build-logic\convention\` | Convention plugins centralize SDK levels, resource prefixes, devices, lint, feature defaults. |
| `D:\Repos\Android\.github\copilot-instructions.md` / `CLAUDE.md` | Repo-level convention files encode mandatory workflow rules. |

🧠 **Misconception:** "If it compiles in my sample app, it is safe to publish." Actually, one sample proves one source-compatible consumer, not ABI, Gradle metadata, R8, Java interop, old Kotlin, or resource behavior.

🔍 **How to observe it:** run `./gradlew apiCheck lint test publishToMavenLocal`, consume from a separate app, run `dependencyInsight`, inspect the AAR, and test a minified release build.

📚 **References:** AndroidX API guidelines <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/> · Android library publishing variants <https://developer.android.com/build/publish-library/configure-pub-variants> · Sonatype Central Portal <https://central.sonatype.org/publish/publish-portal-guide/> · Central requirements <https://central.sonatype.org/publish/requirements/>.

---

## Compatibility vocabulary

**In one line:** binary compatibility means old compiled callers keep linking; source compatibility means old source keeps compiling; behavioural compatibility means old expectations still hold at runtime.

| Compatibility | Question | Broken by | Detected by |
|---|---|---|---|
| **Binary** | Will an already-compiled app run with the new library? | Removing/changing JVM signatures, adding abstract interface methods, data-class constructor changes | binary-compatibility-validator, Metalava, japicmp, integration app |
| **Source** | Will existing source recompile? | Renames, stricter visibility, removed defaults, package moves | Consumer fixture compile, sample app |
| **Behavioural** | Will existing code observe the same semantics? | Changed threading, exceptions, ordering, enum ordinals, `const val` values | Contract tests, compatibility tests, release-note review |
| **Gradle metadata** | Will Gradle choose correct variants? | Wrong `api`/`implementation`, missing `.module`, KMP target mistakes | `dependencies`, `dependencyInsight`, consuming build |
| **Resource/API** | Will XML/Compose resources merge? | Removed attrs, resource collisions, bad namespace | AAPT, lint, resource prefix checks, screenshots |

```kotlin
// Binary break: adding a Kotlin default parameter changes generated bridges.
class AnalyticsClient { fun track(eventName: String) {} }
class AnalyticsClientV2Bad { fun track(eventName: String, attributes: Map<String,String> = emptyMap()) {} }
class AnalyticsClientV2Good {
    fun track(eventName: String) = track(eventName, emptyMap())
    fun track(eventName: String, attributes: Map<String,String>) {}
}

// Interface break: old implementers do not have clear().
interface TokenStoreV1 { suspend fun read(): String?; suspend fun write(token: String?) }
interface TokenStoreV2Bad { suspend fun read(): String?; suspend fun write(token: String?); suspend fun clear() }
suspend fun TokenStoreV1.clearCompat() = write(null)

// Data class break: constructor/copy/componentN are public ABI.
data class BadgeStyleBad(val name: String, val color: Color)
class BadgeStyle private constructor(val name: String, val color: Color, val icon: ImageVector?) {
    companion object { fun create(name: String, color: Color, icon: ImageVector? = null)=BadgeStyle(name,color,icon) }
}

// Enum behavioural break: ordinal persists accidentally.
enum class PaymentStateBad { Created, Authorised, Captured, Refunded }
enum class PaymentStateGood(val wireCode: String) { Created("created"), Authorised("authorised"), Captured("captured"), Refunded("refunded") }

// const val behavioural break: callers inline old literals.
object LimitsBad { const val MAX_CACHE_ENTRIES = 100 }
object LimitsGood { val maxCacheEntries: Int = 200 }

// Final-class source break: callers can no longer subclass/test.
interface ImageLoader { suspend fun load(url: String): ImageBitmap }
fun createImageLoader(context: Context): ImageLoader = RealImageLoader(context.applicationContext)
```

### Compatibility break catalog

| # | Change | Break type | Symptom | Safer path |
|---|---|---|---|---|
| 1 | Remove public class | Binary+source | NoClassDefFoundError | Deprecate, hide bridge, remove only in major |
| 2 | Move package | Binary+source | Unresolved import or old FQCN missing | Adapter class; typealias only helps source |
| 3 | Rename method | Binary+source | Old descriptor missing | Keep deprecated delegating method |
| 4 | Change return type | Binary | Descriptor changes | New method name |
| 5 | Add interface method | Binary+source | Old implementers fail | Extension, default, or adapter |
| 6 | Add default parameter | Binary | Kotlin default bridge changes | Explicit overload |
| 7 | Change data-class constructor | All | copy/componentN changes | Avoid public data class |
| 8 | Reorder enum | Behavior | Ordinal persistence breaks | Stable wire code |
| 9 | Change const val | Behavior | Old binaries inline literal | Use non-const val |
| 10 | Make class final | Source | Subclasses fail | Interface plus factory |
| 11 | Change nullability | Source+behavior | Compiler/runtime expectations change | Treat as contract change |
| 12 | Change dispatcher | Behavior | Callbacks on wrong thread | Document and test |
| 13 | Remove consumer keep rule | Release behavior | Minified crash | Minified sample |
| 14 | Change api to implementation | Source | Transitive type vanishes | Only if no public signature mentions it |
| 15 | Shade dependency | Gradle/runtime | Duplicate classes | Avoid or relocate fully |

---

## Binary-compatibility break gallery

Each entry shows the before/after Kotlin code, exactly what changes at the JVM/DEX ABI level, the runtime symptom, and the safe alternative.

### 1 · Adding a defaulted parameter

```kotlin
// Before (1.0)
class Analytics { fun track(event: String) {} }

// After – BAD (1.1)
class Analytics { fun track(event: String, userId: String = "") {} }
```

**ABI change:** The compiler generates three artefacts for a defaulted parameter: the real method `track(String, String)V`, a synthetic `track$default(String, String, int, Object)V` with a bitmask, and no longer the old `track(String)V` descriptor. Old compiled callers reference `track(Ljava/lang/String;)V` which no longer exists → `NoSuchMethodError` at runtime on old binaries.

**Safe alternative:** Keep the original overload and delegate:
```kotlin
fun track(event: String) = track(event, "")
fun track(event: String, userId: String) { /* real impl */ }
```

---

### 2 · Adding an abstract interface method

```kotlin
// Before (1.0)
interface TokenStore { suspend fun read(): String? }

// After – BAD (1.1)
interface TokenStore { suspend fun read(): String?; suspend fun clear() }
```

**ABI change:** Kotlin compiles the new method into a JVM interface with an abstract declaration (no default body). Existing implementers compiled at 1.0 have no implementation for `clear`; loading them triggers `AbstractMethodError`. Even if you add a default body, older compiled callers that used `DefaultImpls` may already be compiled without the dispatch stub.

**Safe alternative:** Add as an extension function or provide a wrapper interface with a no-op default:
```kotlin
suspend fun TokenStore.clearCompat() = try { clear() } catch (_: NotImplementedError) { Unit }
// or ship a default in the interface body (requires minSdk/target compatibility for JVM defaults)
```

---

### 3 · `data class` constructor change

```kotlin
// Before (1.0)
data class BadgeStyle(val label: String, val color: Color)

// After – BAD (1.1)
data class BadgeStyle(val label: String, val color: Color, val icon: ImageVector?)
```

**ABI change:** A `data class` publicly exposes: primary constructor, `component1`/`component2`/`componentN` functions, `copy(label, color)`, `copy$default`, `equals`, `hashCode`, `toString`. Adding a constructor parameter changes `copy$default`'s bitmask layout, adds `component3`, and changes the constructor descriptor. Old compiled callers that destructure or call `copy` with positional arguments silently call the wrong overload or fail to link.

**Safe alternative:** Avoid public `data class` in stable library API. Use a regular class with named factory and `Builder`, or limit destructuring to internal types:
```kotlin
class BadgeStyle private constructor(
    val label: String, val color: Color, val icon: ImageVector?
) {
    companion object {
        fun create(label: String, color: Color, icon: ImageVector? = null) =
            BadgeStyle(label, color, icon)
    }
}
```

---

### 4 · Changing `const val`

```kotlin
// Before (1.0)
object Timeouts { const val CONNECT_MILLIS = 5_000L }

// After – BAD (1.1)
object Timeouts { const val CONNECT_MILLIS = 10_000L }
```

**ABI change:** `const val` causes the Kotlin/Java compiler to inline the literal at every call site. Old compiled callers already have `5000L` baked into their bytecode; they will use the stale value even after updating the library. This is a behavioural compatibility break invisible to standard ABI diffing tools.

**Safe alternative:** Use a non-const `val` or a `fun`. Callers receive an instruction to load the field rather than an inlined literal:
```kotlin
object Timeouts { val connectMillis: Long = 10_000L }
```
Reserve `const val` for values that are definitionally immutable by specification (e.g., protocol constants that cannot change meaning).

---

### 5 · Widening a return type

```kotlin
// Before (1.0)
fun loadUser(id: String): User

// After – BAD (widening, 1.1)
fun loadUser(id: String): Any
```

**ABI change:** The return type is part of the JVM method descriptor: `(Ljava/lang/String;)Lcom/example/User;` becomes `(Ljava/lang/String;)Ljava/lang/Object;`. Old compiled callers expect to receive a `User` without a cast; with the new descriptor the reference mismatches. The signature mismatch causes `NoSuchMethodError` when the old caller links against the new artifact.

**Narrowing to a subtype** is also a binary break for the same reason: the old call site bytecode points to the old descriptor.

**Safe alternative:** Keep the old overload; introduce a new method name or a new overload with a different signature when the return type genuinely needs to change.

---

### 6 · Making a class `final`

```kotlin
// Before (1.0) — open by default in Kotlin library
open class ImageLoader(context: Context) { open fun load(url: String): Drawable? = null }

// After – BAD (1.1)
class ImageLoader(context: Context) { fun load(url: String): Drawable? = null }
```

**ABI change:** Adding `final` to a JVM class does not remove a descriptor but it does break source and binary compatibility for subclasses. Any old compiled code that extends `ImageLoader` will throw `VerifyError` or `IncompatibleClassChangeError` at class-load time because the subclass relationship is no longer valid.

**Safe alternative:** Expose an interface from day one; the implementation is always final, but callers program to the interface:
```kotlin
interface ImageLoader { fun load(url: String): Drawable? }
fun ImageLoader(context: Context): ImageLoader = RealImageLoader(context.applicationContext)
internal class RealImageLoader(private val ctx: Context) : ImageLoader { ... }
```

---

### 7 · Reordering enum constants

```kotlin
// Before (1.0)
enum class OrderStatus { Pending, Processing, Shipped, Delivered, Cancelled }

// After – BAD (1.1)
enum class OrderStatus { Pending, Cancelled, Processing, Shipped, Delivered }
```

**ABI change:** Kotlin/Java ordinals are assigned sequentially from zero in declaration order. `Cancelled` goes from ordinal 4 to ordinal 1. Any caller that persisted ordinals to disk, serialized them via `Parcel`/`Bundle`/`Room`/`SharedPreferences`, or used `ordinal` in a `when` expression now maps data to the wrong constant. This is a behavioural break; binary and source compilation remain fine.

**Safe alternative:** Assign explicit stable wire values and never rely on ordinal for persistence:
```kotlin
enum class OrderStatus(val code: Int) {
    Pending(0), Processing(1), Shipped(2), Delivered(3), Cancelled(4);
    companion object { fun fromCode(code: Int) = entries.first { it.code == code } }
}
```

---

### 8 · Changing a property to a function

```kotlin
// Before (1.0) — property
class Session { val isExpired: Boolean get() = expiresAt < Clock.System.now() }

// After – BAD (1.1) — changed to function
class Session { fun isExpired(): Boolean = expiresAt < Clock.System.now() }
```

**ABI change:** Kotlin compiles `val isExpired` to a JVM method `isExpired()Z` via a getter named `getIsExpired()`. Converting it to `fun isExpired()` produces a method named `isExpired()Z` (no `get` prefix). The old compiled caller references `getIsExpired()Z`; that method no longer exists → `NoSuchMethodError`.

Conversely, if the original was a `var`, renaming or removing the setter descriptor also breaks binary callers.

**Safe alternative:** Keep the property; if computation cost needs to be signalled, keep the property and deprecate toward a function with a new name. Or, if moving from property to function is required for semantic clarity, keep an `@Deprecated` property delegating to the function with `DeprecationLevel.HIDDEN`.

---

## Reading a `binary-compatibility-validator` `.api` diff

The `.api` files committed to the repository are plain text snapshots of the public JVM/Kotlin ABI. Here is a realistic diff from a minor-version bump where a developer added a `tag` parameter to an analytics call:

```diff
 public final class com/example/analytics/AnalyticsClient {
     public final fun flush ()V
-    public final fun track (Ljava/lang/String;)V
+    public final fun track (Ljava/lang/String;Ljava/lang/String;)V
+    public static synthetic fun track$default (Lcom/example/analytics/AnalyticsClient;Ljava/lang/String;Ljava/lang/String;ILjava/lang/Object;)V
     public fun <init> ()V
 }
```

**How a reviewer decides accept vs reject:**

| Observation | What it means | Decision |
|---|---|---|
| `-    public final fun track (Ljava/lang/String;)V` | The old one-arg descriptor is gone. Old compiled callers will get `NoSuchMethodError`. | **Block** unless this is a major release or the old overload is retained. |
| `+    public final fun track (Ljava/lang/String;Ljava/lang/String;)V` | A new two-arg overload exists. Source callers who recompile may pick it up — but only if the second param has a default. | Acceptable as an *addition* only if the old descriptor is also present. |
| `+    public static synthetic fun track$default ...` | The Kotlin `$default` helper. Confirms the second param has a default value. | Expected companion to any defaulted Kotlin param addition. |

**Verdict:** As shown, this diff is a **binary break** because the old `track(String)V` descriptor was removed. The correct fix is to keep the old overload as a delegation bridge:

```diff
 public final class com/example/analytics/AnalyticsClient {
     public final fun flush ()V
+    public final fun track (Ljava/lang/String;)V          ← kept for old binaries
     public final fun track (Ljava/lang/String;Ljava/lang/String;)V
     public static synthetic fun track$default ...
     public fun <init> ()V
 }
```

Rules of thumb: a pure addition (no `-` lines) is almost always safe; any `-` line on a non-experimental symbol requires justification; changed descriptors on `data class` members (`copy`, `componentN`, `copy$default`) are an instant block on stable API.

---

## Kotlin and Android API design

**In one line:** design the call site first, expose the smallest stable surface, and make invalid states unrepresentable without trapping callers in ABI you cannot evolve.

### Start with the call site

```kotlin
val checkout = PaymentSdk.create(
    context = applicationContext,
    environment = PaymentEnvironment.Production,
    tokenProvider = secureTokenProvider,
)
checkout.presentPaymentSheet(
    activity = this,
    request = PaymentRequest(amount = Money.cents(1299, CurrencyCode.USD)),
)
```

| Tool or choice | What it forces | Guidance |
|---|---|---|
| `private` / `internal` | Small surface | Default to non-public; split modules so `internal` matters. |
| Kotlin `explicitApi()` | Public visibility and return types are explicit | 🟢 Enable for libraries; AndroidX guidelines note Jetpack Kotlin libraries use it. |
| `@RestrictTo` | Signals non-public-by-contract APIs | Useful but not a security boundary. |
| `@RequiresOptIn` | Caller acknowledges experimental risk | Use for alpha APIs; Backpack uses `ExperimentalBackpackApi` for experiments. |
| Interface + factory | Implementation hidden and fakeable | Prefer over open classes. |
| Sealed hierarchy | Closed finite set | Use for results/states. |
| Builder | Binary-evolvable Java-friendly config | Use for many optional values. |
| DSL | Kotlin-first nested config | Avoid for Java-first SDKs. |
| `@JvmOverloads` | Java convenience overloads | Use sparingly. |
| Context | Application vs Activity lifetime | Never retain Activity context. |
| Suspend | One-shot async | Provide Java bridge if needed. |
| Flow | Streams over time | Document cold/hot, dispatcher, cancellation. |
| Callbacks | Java and listener APIs | Return `Closeable`/remove method. |
| Nullability | Contract | Non-null by default. |
| Result/exception | Error policy | Do not mix policies silently. |
| Compose Modifier | Outer customization | One modifier on the outermost node. |
| Resources | Namespace/prefix | Avoid generic public names. |

```kotlin
kotlin { explicitApi() }

@RequiresOptIn(level = RequiresOptIn.Level.WARNING, message = "May change before 1.0")
annotation class ExperimentalPaymentApi

interface CheckoutClient {
    suspend fun createSession(request: CheckoutRequest): CheckoutSession
}

fun CheckoutClient(context: Context, config: CheckoutConfig): CheckoutClient =
    RealCheckoutClient(context.applicationContext, config)

class CheckoutConfig private constructor(
    val endpoint: HttpUrl,
    val timeout: Duration,
    val logger: CheckoutLogger?,
) {
    class Builder {
        private var endpoint: HttpUrl = HttpUrl.get("https://api.example.com/")
        private var timeout: Duration = 10.seconds
        private var logger: CheckoutLogger? = null
        fun endpoint(value: HttpUrl) = apply { endpoint = value }
        fun timeout(value: Duration) = apply { timeout = value }
        fun logger(value: CheckoutLogger?) = apply { logger = value }
        fun build() = CheckoutConfig(endpoint, timeout, logger)
    }
}
```

### Suspend vs callback vs Flow

| Shape | Best for | Java interop | Threading/cancellation contract |
|---|---|---|---|
| `suspend fun` | One result | Needs callback/future bridge | Cooperative cancellation; resume on caller context unless documented. |
| `Flow<T>` | Many values/state | Poor direct Java ergonomics | Collector context; cancellation closes upstream. |
| Callback | Java/platform listeners | Excellent | Document callback thread; return disposable. |
| `Result<T>` | Expected domain outcome | Kotlin `Result` awkward for Java | No threading by itself. |

### AndroidX guidelines

AndroidX API guidelines are the gold standard: stable names, explicit API, annotations, restricted APIs, compatibility files, and API review. Use them even if your library is internal. ⚠️ AndroidX has more machinery than most teams; copy principles before process weight.

---

## Deprecation policy

**In one line:** deprecation is a migration product, not a warning annotation.

```kotlin
@Deprecated(
    message = "Use create(config) so timeout and logging policy are explicit.",
    replaceWith = ReplaceWith("PaymentClient.create(PaymentConfig.Builder().endpoint(endpoint).build())"),
    level = DeprecationLevel.WARNING,
)
fun PaymentClient(endpoint: HttpUrl): PaymentClient =
    PaymentClient.create(PaymentConfig.Builder().endpoint(endpoint).build())
```

| Stage | Level | Promise | Window |
|---|---|---|---|
| Announce | WARNING | Source keeps compiling; docs explain replacement | One or more minors. |
| Enforce | ERROR | New source cannot compile accidentally | One minor before removal. |
| Hide | HIDDEN | Kotlin source cannot see it; old binaries may link | Long-tail binary compatibility. |
| Remove | n/a | Breaking change | Major only unless emergency. |

🧠 **Misconception:** keeping the same signature while changing behavior is non-breaking. It is a behavioural break and harder for tools to catch.

---

## Mechanical API gates

**In one line:** make compatibility a CI artifact, not a reviewer memory test.

`binary-compatibility-validator` dumps public Kotlin/JVM ABI into `.api` files. Run `apiDump`, commit the dump, and let `apiCheck` fail CI on unexpected changes. KLib support exists but is experimental. Metalava is AndroidX-grade API tooling; japicmp compares Java/JVM artifacts; lint enforces call-site rules; minified samples catch R8 failures.

```kotlin
plugins { id("org.jetbrains.kotlinx.binary-compatibility-validator") version "<check-current-version>" }
apiValidation {
    ignoredProjects.addAll(listOf("sample", "benchmark"))
    ignoredPackages.add("com.example.internal")
    nonPublicMarkers.add("com.example.InternalSdkApi")
}
```

| Diff | Reviewer question | Decision |
|---|---|---|
| New class | Is it intended stable API with docs? | Approve only with sample/tests. |
| Removed method | Major release or bridge retained? | Usually block. |
| Changed parameter | Old descriptor still exists? | Add overload. |
| New interface method | Do implementers break? | Use extension/default. |
| Data class diff | Did `copy/componentN` change? | Block stable API. |
| New dependency type | Declared `api`? | Fix metadata. |

---

## Versioning and release channels

**In one line:** semantic versioning only helps if compatibility promises map honestly to numbers.

| Channel | Promise |
|---|---|
| MAJOR | Breaking source/binary/behavioral change. |
| MINOR | Backward-compatible functionality. |
| PATCH | Backward-compatible fix. |
| alpha | API may change; opt-in encouraged. |
| beta | API mostly frozen. |
| rc | Only release-blocking fixes. |
| stable | Compatibility policy active. |
| -SNAPSHOT | Mutable development build. |

```mermaid
stateDiagram-v2
    [*] --> Alpha
    Alpha --> Beta: API review
    Beta --> RC: no expected source changes
    RC --> Stable: validation passed
    Stable --> Deprecated: replacement exists
    Deprecated --> Removed: next major
    Alpha --> Removed: experiment failed
```

---

## AAR anatomy

**In one line:** an AAR is a zip that packages JVM bytecode plus Android resources, manifests, native libraries, consumer rules, lint checks, and metadata that a JAR cannot carry.

```text
my-library-release.aar
├── AndroidManifest.xml
├── R.txt
├── classes.jar
├── res/
├── assets/
├── jni/<abi>/*.so
├── proguard.txt
├── lint.jar
├── public.txt
├── api.jar
├── prefab/
└── META-INF/com.android.build.gradle/aar-metadata.properties
```

| Entry | Meaning | Consumer impact |
|---|---|---|
| classes.jar | Bytecode | R8 merges/shrinks it. |
| res/ | Android resources | Merged; prefix names. |
| R.txt | Symbols | R generation. |
| AndroidManifest.xml | Manifest contributions | Merged into app. |
| assets/ | Raw assets | Name-based access. |
| jni/*.so | Native libs | ABI and 16 KB page compliance. |
| proguard.txt | Consumer rules | Applied to app shrinker. |
| lint.jar | Lint checks | Runs in consumer if `lintPublish`. |
| public.txt | Resource API | Limits accidental public resources. |
| api.jar | API-only jar | Tooling/build optimization. |
| prefab/ | Native headers | C/C++ consumers. |

---

## AAR consumption mechanics

**In one line:** AGP resolves variants, unpacks the AAR, merges manifests/resources, generates R classes, applies consumer rules, loads lint checks, and packages native/assets.

```mermaid
flowchart LR
    A[Resolve Maven coordinates]-->B[Select variant using Gradle Module Metadata]
    B-->C[Unzip AAR]
    C-->D[Merge manifests]
    C-->E[Merge resources and generate R]
    C-->F[classes.jar on classpath]
    C-->G[consumerProguardFiles]
    C-->H[lint.jar]
    D-->I[APK/AAB]
    E-->I
    F-->I
    G-->I
    H-->J[Lint report]
```

Since AGP 8.0, `android.nonTransitiveRClass=true` is the default. Each module's `R` contains only its own resources, reducing recompilation in multi-module builds. Backpack currently sets `android.nonTransitiveRClass=false` in `gradle.properties`, a compatibility choice worth revisiting.

Use `consumerProguardFiles` when reflection, JNI, generated adapters, or serialization require keep rules. Ship them; do not force every app to paste README rules. Use `lintPublish` to package checks for consumers; `lintChecks` only checks the current build.

| Consumption method | Tag | Why |
|---|---|---|
| `publishToMavenLocal()` + `mavenLocal()` | 🟢 | Tests real metadata; Backpack documents this. |
| Composite build `includeBuild` | 🟢 | Best iteration without publishing. |
| `flatDir` | 🔴 | No metadata/transitives; hides problems. |
| file-tree `libs/` AAR | 🔺 | Emergency binary test only. |

### Duplicate-class conflict: diagnosis and resolution

A common consumption failure is `DuplicateFilesException: duplicate files during packaging`. This typically means two AARs on the classpath both contribute a class or resource with the same fully-qualified name.

**Symptom:**
```
> Duplicate class kotlin.collections.jdk8.CollectionsJDK8Kt found in modules
  kotlin-stdlib-1.8.0.jar and kotlin-stdlib-jdk8-1.8.0.jar
```

**Diagnosis steps:**
1. Run `./gradlew :app:dependencies --configuration releaseRuntimeClasspath | grep <className>` to find which artifacts provide the duplicate.
2. Run `./gradlew :app:dependencyInsight --dependency <group:artifact> --configuration releaseRuntimeClasspath` to trace why both are on the graph.
3. Check whether one of your library dependencies declared `api` on a dependency that another transitive declares with a different version.

**Resolution options:**
```kotlin
// Option A: force a single version via resolution strategy
configurations.all {
    resolutionStrategy.force("org.jetbrains.kotlin:kotlin-stdlib:2.0.0")
}

// Option B: exclude the old artefact at the dependency level
implementation("com.example:some-sdk:1.2.0") {
    exclude(group = "org.jetbrains.kotlin", module = "kotlin-stdlib-jdk8")
}

// Option C: if the duplicate is a file (not a class), use packagingOptions
android {
    packaging {
        resources.excludes += "META-INF/NOTICE.md"
        resources.pickFirsts += "META-INF/kotlinx_coroutines_core.version"
    }
}
```

**Library author responsibility:** If your AAR pulls in a heavy or version-locked dependency via `api`, you own the conflict. Prefer `implementation` for library internals; use `api` only for types that appear in your public surface. Consider shading (relocating packages) if your library absolutely needs a different version of a common dependency.

| Artifact | Use when | Avoid when |
|---|---|---|
| AAR | Android resources/manifest/lint/native rules needed | Pure Kotlin logic. |
| JAR | Pure JVM/Kotlin/model/lint tools | Need Android resources. |
| .so/Prefab | Native C/C++ consumers | Kotlin-only. |
| KMP | Shared targets | Android-only UI. |
- [ ] **API review — binary compatibility:** run `apiCheck`; confirm no `-` lines on non-experimental descriptors; if a descriptor changed, the old overload must be retained as a bridge.
- [ ] **API review — source compatibility:** compile a consumer fixture against the new artifact; all existing `import` statements and call sites must resolve without changes.
- [ ] **API review — behavioural compatibility:** document any threading, ordering, exception, or side-effect change; confirm it does not violate existing KDoc contracts.
- [ ] **API review — Java interop:** call every new public API from a `.java` file; `@JvmName`, `@JvmOverloads`, and companion `@JvmStatic` are included where appropriate.
- [ ] **API review — Kotlin default parameters:** verify old descriptors are retained; the `.api` diff shows both the old overload and the new `$default` synthetic.
- [ ] **API review — R8/consumer rules:** run a minified consumer sample; confirm no `ClassNotFoundException`, missing generated adapters, or reflection failures.
- [ ] **API review — resource naming:** all new resources are prefixed; `public.txt` restricts the API resource set; no generic names that collide with consumer resources.
- [ ] **API review — threading contract:** KDoc states which thread/dispatcher the callback or return value arrives on; unit test confirms dispatcher injection works.
- [ ] **API review — Context contract:** no public API accepts `Activity` context; APIs that need UI context take `FragmentActivity` and are explicitly scoped to it.
- [ ] **API review — Flow/suspend/callback contract:** KDoc documents cold vs hot, replay, cancellation behavior; confirm a `Flow` returned from a `suspend` function does not share state accidentally.
- [ ] **API review — POM metadata:** `./gradlew generatePomFileFor*Publication` output includes name, description, url, license, developer, and SCM; no placeholder values.
- [ ] **API review — signing:** CI `publishAndReleaseToMavenCentral` task reads `SIGNING_KEY`/`SIGNING_PASSWORD` from secrets; local builds do not fail if env vars absent (use `useGpgCmd` as fallback or `signingRequired` guard).
- [ ] **API review — Central Portal namespace:** namespace is verified in the Portal account; group ID matches the verified namespace exactly.
- [ ] **API review — screenshot/visual contracts:** new components run in default, dark, RTL, and large-font screenshot variants; baseline images committed.
- [ ] **API review — lintPublish wiring:** `lintPublish(project(":library-lint"))` is present; consumer build reports lint findings from the packaged `lint.jar`.
- [ ] **API review — design tokens:** token-derived constants are `val`, not `const val`; changing a token does not silently inline stale values in consumer builds.
- [ ] **API review — accessibility contract:** components declare Semantics role and label contract in KDoc; screenshot tests include a TalkBack/Switch Access semantics variant.
- [ ] **API review — minSdk compatibility:** APIs that require higher-than-minSdk platform APIs use `@RequiresApi`; the library module's `minSdk` is documented and not raised without a major-version bump.
- [ ] **API review — transitive dependencies:** new `api` dependencies are intentional (a public signature mentions the type); new `implementation` dependencies are not mentioned in any public type; total transitive size has been checked with `dependencies`.
- [ ] **API review — call-site ergonomics:** the new API is exercised in the sample app; the README shows the three-line minimal usage; IDE autocomplete leads to the right overload.

---

## Maven publishing end to end

**In one line:** `maven-publish` turns a Gradle software component into immutable coordinates plus metadata, signatures, sources, docs, checksums, and repository uploads.

```kotlin
plugins {
    id("com.android.library")
    id("org.jetbrains.kotlin.android")
    id("maven-publish")
    id("org.jetbrains.dokka")
    signing
}

android {
    namespace = "com.example.payments"
    compileSdk = 37
    defaultConfig { minSdk = 23; consumerProguardFiles("consumer-rules.pro") }
    publishing { singleVariant("release") { withSourcesJar(); withJavadocJar() } }
}

kotlin { explicitApi() }

dokka {
    moduleName.set("Example Payments Android")
    dokkaPublications.html { failOnWarning.set(true) }
    dokkaSourceSets.main { includes.from("README.md") }
}

afterEvaluate {
    publishing {
        publications {
            create<MavenPublication>("release") {
                from(components["release"])
                groupId = "com.example"
                artifactId = "payments-android"
                version = providers.gradleProperty("VERSION_NAME").get()
                pom {
                    name.set("Example Payments Android")
                    description.set("Android SDK for Example Payments.")
                    url.set("https://github.com/example/payments-android")
                    licenses { license { name.set("The Apache License, Version 2.0"); url.set("https://www.apache.org/licenses/LICENSE-2.0.txt") } }
                    developers { developer { id.set("example"); name.set("Example SDK Team"); email.set("sdk@example.com") } }
                    scm {
                        connection.set("scm:git:https://github.com/example/payments-android.git")
                        developerConnection.set("scm:git:ssh://git@github.com/example/payments-android.git")
                        url.set("https://github.com/example/payments-android")
                    }
                }
            }
        }
    }
}

signing {
    useInMemoryPgpKeys(System.getenv("SIGNING_KEY"), System.getenv("SIGNING_PASSWORD"))
    sign(publishing.publications["release"])
}
```

Choose a `groupId` you control, normally reverse-DNS of a verified domain/namespace. POM metadata must include `name`, `description`, `url`, licenses, developers, and SCM; Central requirements also include sources, Javadoc, checksums, and PGP signatures. Dokka 2 uses a top-level `dokka {}` DSL for Kotlin docs.

Sonatype announced OSSRH end-of-life on 30 June 2025; use the Central Portal flow for public Maven Central releases. The Vanniktech Gradle Maven Publish Plugin documents Central Portal publishing, automatic sources/Javadoc setup, signing, snapshots, and `publishAndReleaseToMavenCentral`.

| Repository | Tag | Notes |
|---|---|---|
| Maven Central / Central Portal | 🟢 | Namespace verification, validation, publish, immutable releases. |
| Legacy OSSRH | 🔴 | Sunset/EOL; migrate. |
| vanniktech plugin | 🟢 | Automates Android/Kotlin publishing and Portal release. |
| gradle-nexus-publish-plugin | 🟠 | Verify Portal fit before new use. |
| JitPack | 🟠 | Easy tag builds, weaker control for serious libraries. |
| GitHub Packages | 🟠 | Private/org packages; credentials required. |
| Artifactory/Nexus/GAR | 🟢 | Internal enterprise repos. |

### Snapshot vs release workflow

| Step | Snapshot | Release |
|---|---|---|
| Version | Ends `-SNAPSHOT` | Stable immutable version. |
| Signing | Often optional/internal | Required for Central. |
| Repository | snapshot/mavenLocal/internal | Central/internal release. |
| Mutability | Mutable | Immutable. |
| Promotion | None | Validation then publish. |

```mermaid
flowchart LR
    Tag[Tag]-->Build[Build]
    Build-->Test[lint/test/api/screenshot/minified sample]
    Test-->Sign[Sign]
    Sign-->Upload[Upload to Central Portal]
    Upload-->Validate[Validate]
    Validate--passed-->Publish[Publish immutable release]
    Validate--failed-->Drop[Drop and fix]
    Publish-->Notes[Release notes]
    Notes-->Monitor[Monitor]
```

```yaml
name: Release library
on:
  push:
    tags: ['v*.*.*']
permissions: { contents: write }
jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: '17' }
      - uses: gradle/actions/wrapper-validation@v4
      - name: Build, test, lint, API check
        run: ./gradlew clean apiCheck lint test assembleRelease
      - name: Sign and publish
        env:
          SIGNING_KEY: ${{ secrets.SIGNING_KEY }}
          SIGNING_PASSWORD: ${{ secrets.SIGNING_PASSWORD }}
          CENTRAL_TOKEN_USERNAME: ${{ secrets.CENTRAL_TOKEN_USERNAME }}
          CENTRAL_TOKEN_PASSWORD: ${{ secrets.CENTRAL_TOKEN_PASSWORD }}
        run: ./gradlew publishAndReleaseToMavenCentral
      - uses: softprops/action-gh-release@v2
        with: { generate_release_notes: true }
```

---

## Zero-to-Maven-Central: a complete worked publication

This section walks through the lifecycle of a hypothetical library `com.example:device-analytics-android:1.0.0` from an empty module to a published immutable release on Maven Central via the Sonatype Central Portal. Each step names the concrete artefact or output you should verify before proceeding.

### Step 1 — Verify namespace ownership in Central Portal

Before any code is written, log in to <https://central.sonatype.com> and verify the namespace. If your group ID is `com.example`, you must either:
- Verify domain ownership of `example.com` via a DNS TXT record, **or**
- Use a GitHub-based namespace like `io.github.yourname` (automatic verification through GitHub).

Namespace verification is per portal account and is permanent once approved. Do not begin publishing until this is done; an unverified namespace causes deployment validation to fail with a `400` or `403` error.

### Step 2 — Generate a PGP key pair and upload public key

```bash
# Generate
gpg --batch --gen-key <<EOF
Key-Type: RSA
Key-Length: 4096
Name-Real: Example SDK Team
Name-Email: sdk@example.com
Expire-Date: 2y
%no-protection
EOF

# Export armored private key (for CI secrets)
gpg --armor --export-secret-keys sdk@example.com > signing-key.asc

# Upload public key to keyserver
gpg --keyserver keyserver.ubuntu.com --send-keys <KEY_ID>
```

Store the armored private key as `SIGNING_KEY` in CI secrets. Store the passphrase (empty if `%no-protection` was used, otherwise set one) as `SIGNING_PASSWORD`. Never commit `signing-key.asc`.

### Step 3 — Module `build.gradle.kts` in full

```kotlin
plugins {
    alias(libs.plugins.android.library)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.dokka)
    id("maven-publish")
    id("signing")
}

android {
    namespace = "com.example.deviceanalytics"
    compileSdk = libs.versions.compileSdk.get().toInt()
    defaultConfig {
        minSdk = 21
        consumerProguardFiles("consumer-rules.pro")
    }
    publishing {
        singleVariant("release") {
            withSourcesJar()
            withJavadocJar()
        }
    }
}

kotlin { explicitApi() }

// Dokka 2 — top-level DSL, not the old per-task config
dokka {
    moduleName.set("Device Analytics Android")
    dokkaSourceSets.main {
        includes.from("MODULE.md")
        sourceLink {
            localDirectory.set(file("src/main/kotlin"))
            remoteUrl.set(uri("https://github.com/example/device-analytics-android/tree/main/library/src/main/kotlin"))
            remoteLineSuffix.set("#L")
        }
    }
    dokkaPublications.html {
        failOnWarning.set(true)
    }
}

afterEvaluate {
    publishing {
        publications {
            create<MavenPublication>("release") {
                from(components["release"])
                groupId    = "com.example"
                artifactId = "device-analytics-android"
                version    = providers.gradleProperty("VERSION_NAME")
                    .orElse(System.getenv("VERSION_NAME") ?: "0.0.1-SNAPSHOT").get()

                pom {
                    name.set("Device Analytics Android")
                    description.set("Lightweight device analytics SDK for Android.")
                    url.set("https://github.com/example/device-analytics-android")
                    inceptionYear.set("2025")
                    licenses {
                        license {
                            name.set("The Apache License, Version 2.0")
                            url.set("https://www.apache.org/licenses/LICENSE-2.0.txt")
                            distribution.set("repo")
                        }
                    }
                    developers {
                        developer {
                            id.set("example-sdk")
                            name.set("Example SDK Team")
                            email.set("sdk@example.com")
                            organization.set("Example Corp")
                            organizationUrl.set("https://example.com")
                        }
                    }
                    scm {
                        connection.set("scm:git:https://github.com/example/device-analytics-android.git")
                        developerConnection.set("scm:git:ssh://git@github.com/example/device-analytics-android.git")
                        url.set("https://github.com/example/device-analytics-android")
                        tag.set(providers.gradleProperty("VERSION_NAME").orElse("HEAD").get())
                    }
                    issueManagement {
                        system.set("GitHub Issues")
                        url.set("https://github.com/example/device-analytics-android/issues")
                    }
                    ciManagement {
                        system.set("GitHub Actions")
                        url.set("https://github.com/example/device-analytics-android/actions")
                    }
                }
            }
        }

        repositories {
            // For local verification before upload
            maven {
                name = "LocalBuild"
                url = uri(layout.buildDirectory.dir("local-repo"))
            }
        }
    }
}

signing {
    // In CI: reads from SIGNING_KEY and SIGNING_PASSWORD env vars
    // Locally: falls back to gpg agent if env vars absent
    val signingKey: String? = System.getenv("SIGNING_KEY")
    val signingPassword: String? = System.getenv("SIGNING_PASSWORD")
    if (signingKey != null && signingPassword != null) {
        useInMemoryPgpKeys(signingKey, signingPassword)
    } else {
        useGpgCmd()
    }
    sign(publishing.publications["release"])
}
```

### Step 4 — `gradle.properties` for versioning

```properties
# Checked in; updated by release script or manually before tagging
VERSION_NAME=1.0.0
# Library-level: do not change per module
GROUP=com.example
POM_ARTIFACT_ID=device-analytics-android
```

### Step 5 — Consumer R8 rules (`consumer-rules.pro`)

```pro
# Keep SDK entry points: the public interface and its factory
-keep public class com.example.deviceanalytics.DeviceAnalytics { *; }
-keep public interface com.example.deviceanalytics.Analytics { *; }
# Keep event sealed hierarchy for deserialization
-keep class com.example.deviceanalytics.DeviceEvent$** { *; }
```

### Step 6 — GitHub Actions release workflow

```yaml
name: Publish to Maven Central

on:
  push:
    tags:
      - 'v[0-9]+.[0-9]+.[0-9]+'

permissions:
  contents: write  # for creating GitHub release

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with: { fetch-depth: 0 }

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '21'

      - uses: gradle/actions/wrapper-validation@v4

      - name: Extract version from tag
        run: echo "VERSION_NAME=${GITHUB_REF_NAME#v}" >> $GITHUB_ENV

      - name: Run all quality gates
        run: |
          ./gradlew \
            :library:apiCheck \
            :library:lintRelease \
            :library:testReleaseUnitTest \
            :library:assembleRelease \
            -PVERSION_NAME=${{ env.VERSION_NAME }}

      - name: Publish to Maven Central Portal
        env:
          SIGNING_KEY:           ${{ secrets.SIGNING_KEY }}
          SIGNING_PASSWORD:      ${{ secrets.SIGNING_PASSWORD }}
          CENTRAL_USERNAME:      ${{ secrets.CENTRAL_TOKEN_USERNAME }}
          CENTRAL_PASSWORD:      ${{ secrets.CENTRAL_TOKEN_PASSWORD }}
          VERSION_NAME:          ${{ env.VERSION_NAME }}
        # Using vanniktech gradle-maven-publish-plugin which supports Central Portal
        run: ./gradlew :library:publishAndReleaseToMavenCentral --no-configuration-cache

      - name: Create GitHub release
        uses: softprops/action-gh-release@v2
        with:
          generate_release_notes: true
          tag_name: ${{ github.ref_name }}
          files: |
            library/build/outputs/aar/library-release.aar
```

### Step 7 — Verification before tagging

Run this checklist before pushing the tag that triggers the workflow:

```bash
# 1. Verify the .api baseline matches what you intend to release
./gradlew :library:apiCheck

# 2. Confirm POM metadata is complete
./gradlew :library:generatePomFileForReleasePublication
cat library/build/publications/release/pom-default.xml | grep -E "(name|description|url|license|developer|scm)"

# 3. Publish to local build directory and inspect
./gradlew :library:publishReleasePublicationToLocalBuildRepository
find library/build/local-repo -type f | sort

# 4. Consume from a separate test project
# In test project settings.gradle.kts:
#   maven { url = uri("/path/to/library/build/local-repo") }
# In test project build.gradle.kts:
#   implementation("com.example:device-analytics-android:1.0.0")
./gradlew :test-consumer:assembleRelease  # must succeed

# 5. Confirm artifact list (should include .aar, -sources.jar, -javadoc.jar,
#    .pom, .module, and .asc signatures for each)
ls library/build/local-repo/com/example/device-analytics-android/1.0.0/
```

### Step 8 — Post-publication verification

After `publishAndReleaseToMavenCentral` completes:
1. Open <https://central.sonatype.com/publishing/deployments> and confirm the deployment status is **PUBLISHED** (not FAILED or PENDING).
2. Wait ~15 minutes for Central sync; then resolve from `https://repo1.maven.org/maven2/`.
3. Confirm the consumer test project can resolve from `mavenCentral()` without `mavenLocal()`.

⚠️ Maven Central coordinates are immutable. If the published bytes are wrong, create a new patch version (e.g., `1.0.1`). You cannot overwrite `1.0.0`.

---

## KMP publishing

**In one line:** Kotlin Multiplatform publishing is a root metadata module plus per-target modules; Gradle Module Metadata is essential.

| Artifact | Purpose |
|---|---|
| root module | Common metadata/dependencies. |
| `*-android` | Android AAR/JAR. |
| `*-iosarm64` / simulator | Apple KLibs. |
| `*-jvm` | JVM JAR. |
| `.module` | Variant-aware Gradle metadata. |

⚠️ Apple targets usually require macOS unless using host-agnostic setup; KLib ABI validation has host limitations.

### KMP publication walkthrough

The key difference from Android-only publishing is that KMP generates multiple artefacts from a single module, and Gradle Module Metadata (`.module`) is required for consumers to pick the right target.

```kotlin
// shared/build.gradle.kts  (KMP library module)
plugins {
    alias(libs.plugins.kotlin.multiplatform)
    alias(libs.plugins.android.library)
    id("maven-publish")
    id("signing")
}

kotlin {
    androidTarget {
        publishLibraryVariants("release")
    }
    iosArm64()
    iosX64()
    iosSimulatorArm64()
    jvm()

    sourceSets {
        commonMain.dependencies {
            implementation(libs.kotlinx.coroutines.core)
        }
        androidMain.dependencies {
            implementation(libs.kotlinx.coroutines.android)
        }
    }

    explicitApi()
}

android {
    namespace = "com.example.shared"
    compileSdk = libs.versions.compileSdk.get().toInt()
    defaultConfig { minSdk = 21 }
}
```

After `./gradlew :shared:publishToMavenLocal`, the local repository will contain:
```text
com/example/shared-android/1.0.0/shared-android-1.0.0.aar
com/example/shared-iosarm64/1.0.0/shared-iosarm64-1.0.0.klib
com/example/shared-iosarm64/1.0.0/shared-iosarm64-1.0.0-metadata.jar
com/example/shared-jvm/1.0.0/shared-jvm-1.0.0.jar
com/example/shared/1.0.0/shared-1.0.0.module   ← root metadata
com/example/shared/1.0.0/shared-1.0.0-all.jar  ← common sources/metadata
```

The root `.module` file's `variants` array lists each target with its attributes. Gradle uses attribute matching to pick the correct variant: an Android consumer receives the `shared-android` AAR; a JVM consumer receives `shared-jvm`.

**Common pitfall:** if you publish with `maven-publish` alone and omit the root metadata module, consumers on Gradle 7+ who add the common dependency will get a resolution error because no variant matches their target attributes. Always verify the root module is present and the `.module` file lists all targets.

**KLib ABI validation:** `binary-compatibility-validator` has experimental KLib support (`klib {}` configuration block). As of 2025, it requires the same host that produced the KLib; cross-host diff is not yet stable. Run it on macOS CI for Apple targets.

---

## Library engineering practices

**In one line:** a publishable library is a product: sample app, docs, changelog, tests, compatibility gates, security stance, license hygiene, and support model.

| Practice | Real reference | Rule |
|---|---|---|
| Sample app | Backpack `/app` | Every component has runnable usage. |
| README first usage | Backpack README | First five lines show install and minimal call site. |
| CHANGELOG | Release Drafter | Keep a Changelog/conventional commits. |
| Screenshot tests | Backpack Roborazzi variants | Gate visual contracts. |
| Unit/instrumented matrix | Backpack + NIA | Test JVM and platform truth. |
| Shipped lint | `lintPublish` | Guard consumers. |
| R8 rules | AAR consumer rules | Test minified sample. |
| minSdk policy | NIA convention plugin | State support window. |
| Light dependencies | Gradle metadata | Avoid heavy transitives. |
| Telemetry ethics | Opt-in policy | No silent tracking. |
| License attribution | POM/license + OSS licenses | Document licenses. |

### License hygiene in practice

Every library you publish must declare its license in the POM. Every third-party dependency you include must have a compatible license. Before a 1.0 release:

```bash
# List all transitive dependency licenses
./gradlew :library:generateLicenseReport   # com.jaredsburrows.license plugin
```

Key license compatibility rules for Android libraries:
- **Apache 2.0, MIT, BSD:** compatible with each other and with closed-source apps; can be included in an AAR without legal risk.
- **LGPL:** consumers must be able to swap the LGPL library; static linking (as in most Android builds) requires a relinking right. **Avoid LGPL in Android libraries unless your legal team approves.**
- **GPL:** copyleft; generally incompatible with proprietary consumer apps. **Do not include GPL-licensed code in a distributed library.**
- **Proprietary SDK inside your library:** must be explicitly licensed for redistribution or you cannot include it in a published AAR.

Include a `NOTICE` or `THIRD_PARTY_LICENSES` file in your repository and keep it updated in CI. The `com.jaredsburrows.license` Gradle plugin can generate an HTML report and an Activity/Fragment for the OSS licenses screen.

---

## Design-system libraries

**In one line:** a design-system library publishes visual, accessibility, theming, and governance contracts — not just widgets.

| Area | Contract | Backpack evidence |
|---|---|---|
| Design tokens | Generated colors/typography/spacing/elevation/radii | README token lists and token files. |
| API consistency | Consistent names/order/modifier usage | Backpack component standards. |
| Theming | Components read `BpkTheme`/tokens | README requires `BpkTheme`. |
| Accessibility | TalkBack, keyboard, 48dp, contrast, 200% text | Backpack instructions. |
| RTL/dark | Screenshot variants | CI Roborazzi `rtl`/`dm`. |
| Compose + Views | Compose for new work, Views maintained | Backpack standards. |
| Governance | Generator, stories, docs, screenshots | CONTRIBUTING. |
| Experimental | Opt-in and cleanup | `ExperimentalBackpackApi` guidance. |

### Versioning a design-system library: support windows and deprecation windows

Design-system libraries serve more consumers than typical utility libraries because they provide the visual identity of the app. As a result, migration windows for deprecated APIs need to be longer than for utility libraries.

| Phase | Duration guidance | Action |
|---|---|---|
| Current | — | Actively supported; bugs fixed within sprint. |
| Deprecated (WARNING) | ≥ 2 minor versions | `@Deprecated(level = WARNING)` with `ReplaceWith`; migration guide published. |
| Deprecated (ERROR) | ≥ 1 minor version | New source cannot accidentally use the API; still binary-compatible for old apps. |
| Hidden | Until next major | `@Deprecated(level = HIDDEN)`; binary callers still link; source callers cannot see it. |
| Removed | Major version only | BREAKING entry in CHANGELOG; migration guide required. |

For tokens specifically, introduce a two-name period: ship the new semantic name while aliasing the old name to it, then remove the alias in the next major. Downstream apps that consumed a token by name (as a `val`, not `const val`) pick up the new semantic meaning automatically on recompile.

🧠 **Misconception:** design tokens are constants. Actually they are semantic contracts; changing a token can break screenshots, contrast, and brand.

### Dependency management in a published library

A library's transitive dependency footprint is part of its public contract. An unused transitive dependency that pulls in a large SDK (e.g., an analytics SDK you only used in an old feature) bloats every consumer's APK. Use these guidelines:

```kotlin
dependencies {
    // api: consumer's compile classpath includes this type (use sparingly)
    api(libs.kotlinx.coroutines.core)

    // implementation: hidden from consumer's compile classpath
    implementation(libs.okhttp)
    implementation(libs.moshi.kotlin)

    // compileOnly: not included in the AAR at all (caller provides it)
    compileOnly(libs.androidx.compose.runtime)   // if callers already have Compose

    // Avoid these in published libraries:
    // runtimeOnly: confusing for library consumers
    // Any transitive api on a UI/analytics SDK that most consumers don't want
}
```

Run `./gradlew :library:dependencies --configuration releaseRuntimeClasspath` before every major release. The output should surprise no one: every dependency was intentional.

---

## Library support model

Before publishing a library's first stable release, define and publish the support model so consumers know what to expect:

| Dimension | Decision to make | Example policy |
|---|---|---|
| Compatibility promise | How long do you maintain binary compatibility? | "Stable API within a major version; breaking changes only on major bumps." |
| Security fixes | Do you backport security fixes to older major versions? | "Latest major only; CVEs on older majors receive a 30-day disclosure window." |
| Deprecation window | How long between deprecation announcement and removal? | "Two minor versions at WARNING, one at ERROR, then removed on next major." |
| Java interop | Do you guarantee Java call-site ergonomics? | "`@JvmOverloads` and `@JvmStatic` on all primary entry points." |
| minSdk floor | Under what conditions do you raise minSdk? | "Only on major versions; communicated 3 months before the major release." |
| GitHub Issues | Do you triage issues from external consumers? | "All issues triaged within 7 business days; bugs with reproduction cases prioritised." |

Publishing a support model before consumers exist avoids retroactive disappointment. An SDK consumed by 50 apps without a support model becomes a maintenance trap.

---

## Shipping a custom lint rule with your library

**In one line:** a `Detector` visits UAST/XML nodes at consumer build time and reports `Issue` findings; `lintPublish` packages the checks inside the AAR so every consumer sees them automatically.

### Module setup

```kotlin
// library-lint/build.gradle.kts
plugins { alias(libs.plugins.kotlin.jvm) }

dependencies {
    compileOnly(libs.lint.api)          // com.android.tools.lint:lint-api
    compileOnly(libs.lint.checks)       // optional: re-use AGP's built-in detector utilities
    testImplementation(libs.lint.tests) // com.android.tools.lint:lint-tests
    testImplementation(libs.junit)
}

// Required: tells Lint where to find the IssueRegistry
tasks.jar { manifest.attributes["Lint-Registry-v2"] = "com.example.lint.ExampleIssueRegistry" }
```

```kotlin
// library/build.gradle.kts  (the publishable AAR module)
dependencies {
    lintPublish(project(":library-lint"))   // packages lint.jar inside AAR
    // lintChecks only checks this module's own build; lintPublish reaches consumers
}
```

### Issue and Registry

```kotlin
// com/example/lint/WrongContextDetector.kt
import com.android.tools.lint.client.api.UElementHandler
import com.android.tools.lint.detector.api.*
import org.jetbrains.uast.UCallExpression

class WrongContextDetector : Detector(), Detector.UastScanner {

    override fun getApplicableUastTypes() = listOf(UCallExpression::class.java)

    override fun createUastHandler(context: JavaContext) = object : UElementHandler() {
        override fun visitCallExpression(node: UCallExpression) {
            if (node.methodName != "createImageLoader") return
            val args = node.valueArguments
            if (args.isEmpty()) return
            val firstArgType = args[0].getExpressionType()?.canonicalText ?: return
            // Warn if the caller passes an Activity context instead of application context
            if (firstArgType.endsWith("Activity") || firstArgType.endsWith("FragmentActivity")) {
                context.report(
                    issue = ISSUE,
                    scope = node,
                    location = context.getLocation(node),
                    message = "Pass `applicationContext` to `createImageLoader`; an Activity context " +
                              "will be retained and leak the screen after rotation.",
                )
            }
        }
    }

    companion object {
        @JvmField
        val ISSUE = Issue.create(
            id = "ImageLoaderActivityContext",
            briefDescription = "ImageLoader retains Activity context",
            explanation = """
                `createImageLoader` stores the supplied `Context` for the loader's lifetime.
                Passing an `Activity` or `FragmentActivity` context prevents the GC from
                collecting the screen after rotation. Use `context.applicationContext`.
            """.trimIndent(),
            category = Category.CORRECTNESS,
            priority = 8,
            severity = Severity.ERROR,
            implementation = Implementation(
                WrongContextDetector::class.java,
                Scope.JAVA_FILE_SCOPE,
            ),
        )
    }
}

// com/example/lint/ExampleIssueRegistry.kt
import com.android.tools.lint.client.api.IssueRegistry
import com.android.tools.lint.client.api.Vendor
import com.android.tools.lint.detector.api.CURRENT_API

class ExampleIssueRegistry : IssueRegistry() {
    override val issues = listOf(WrongContextDetector.ISSUE)
    override val api = CURRENT_API
    override val vendor = Vendor(
        vendorName = "Example SDK",
        feedbackUrl = "https://github.com/example/sdk/issues",
    )
}
```

### Unit test

```kotlin
// WrongContextDetectorTest.kt
import com.android.tools.lint.checks.infrastructure.LintDetectorTest
import com.android.tools.lint.detector.api.Detector
import com.android.tools.lint.detector.api.Issue

class WrongContextDetectorTest : LintDetectorTest() {
    override fun getDetector(): Detector = WrongContextDetector()
    override fun getIssues(): List<Issue> = listOf(WrongContextDetector.ISSUE)

    fun `test reports error when Activity context is passed`() {
        lint().files(
            kotlin("""
                import android.app.Activity
                import com.example.sdk.createImageLoader
                fun bad(activity: Activity) {
                    createImageLoader(activity)
                }
            """).indented(),
        ).run().expect("""
            src/test.kt:4: Error: Pass `applicationContext` to `createImageLoader`; an Activity
            context will be retained and leak the screen after rotation.
            [ImageLoaderActivityContext]
                    createImageLoader(activity)
                    ~~~~~~~~~~~~~~~~~~~~~~~~~~~
            1 errors, 0 warnings
        """.trimIndent())
    }

    fun `test clean when application context is passed`() {
        lint().files(
            kotlin("""
                import android.content.Context
                import com.example.sdk.createImageLoader
                fun ok(context: Context) {
                    createImageLoader(context.applicationContext)
                }
            """).indented(),
        ).run().expectClean()
    }
}
```

🧠 **Internal mechanics:** when the consumer runs `./gradlew lint`, AGP extracts `lint.jar` from every AAR on the compile classpath, loads `IssueRegistry` entries, and adds them to the lint analysis graph. Each registered `Issue` contributes one or more `Detector`s that visit UAST (Kotlin/Java source), XML resources, or the merged manifest. The `Scope` on the `Implementation` controls which file types trigger the visit. `LintDetectorTest` re-creates that pipeline in isolation with an in-process lint runner, so tests are fast and do not require a full Gradle build.

---

## Design-system API case study

This case study follows a hypothetical `ButtonComponent` across a major version boundary, showing versioning decisions, parameter deprecation, and how screenshot tests act as the release gate. Real-world parallel: `D:\Repos\backpack-android\Backpack\src\main\java\net\skyscanner\backpack\button\`.

### Version 1.x public API

```kotlin
@Composable
fun BpkButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    type: BpkButtonType = BpkButtonType.Primary,
    size: BpkButtonSize = BpkButtonSize.Default,
    enabled: Boolean = true,
    loading: Boolean = false,
) { /* impl */ }
```

### Version 2.0 goals

- Accept an optional leading icon (new design token `iconPosition = Start | End | None`).
- Deprecate the `loading` boolean in favour of `BpkButtonState` (handles `Loading`, `Disabled`, `Enabled`).
- Do not break existing callers at source level.

### Step 1 — Add the new surface without removing the old

```kotlin
// 2.0 — new overload; old overload delegates
@Composable
fun BpkButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    type: BpkButtonType = BpkButtonType.Primary,
    size: BpkButtonSize = BpkButtonSize.Default,
    state: BpkButtonState = BpkButtonState.Enabled,
    icon: ImageVector? = null,
    iconPosition: BpkButtonIconPosition = BpkButtonIconPosition.Start,
) { /* real impl */ }

@Deprecated(
    message = "Use BpkButton with BpkButtonState parameter instead.",
    replaceWith = ReplaceWith(
        "BpkButton(text, onClick, modifier, type, size, " +
        "if (loading) BpkButtonState.Loading else BpkButtonState.Enabled)",
    ),
    level = DeprecationLevel.WARNING,
)
@Composable
fun BpkButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    type: BpkButtonType = BpkButtonType.Primary,
    size: BpkButtonSize = BpkButtonSize.Default,
    enabled: Boolean = true,
    loading: Boolean = false,
) = BpkButton(
    text = text,
    onClick = onClick,
    modifier = modifier,
    type = type,
    size = size,
    state = when {
        loading -> BpkButtonState.Loading
        !enabled -> BpkButtonState.Disabled
        else -> BpkButtonState.Enabled
    },
)
```

### Step 2 — Gate the release on screenshot variants

The `binary-compatibility-validator` `.api` diff confirms the old function signature remains (no `-` lines on `BpkButton`). But binary safety alone is not enough for a design-system component: visual contracts must also be verified.

CI must pass all of these screenshot variants before the 2.0 release tag triggers publishing:
- Default (primary, enabled, no icon)
- Loading state (new `BpkButtonState.Loading`)
- Disabled state (new `BpkButtonState.Disabled`)
- With leading icon
- With trailing icon
- Dark mode × each of the above
- RTL × each of the above

If any variant changes an existing baseline (e.g., a token rename accidentally shifted button padding), the screenshot diff blocks the release — catching a visual break that API review alone would miss.

### Step 3 — Escalation to `DeprecationLevel.ERROR` in 2.1

One minor release after 2.0, raise the deprecation level so new source code cannot accidentally use the old overload:

```kotlin
@Deprecated(
    message = "Use BpkButton with BpkButtonState parameter instead.",
    replaceWith = ReplaceWith("BpkButton(text, onClick, modifier, type, size, BpkButtonState.Enabled)"),
    level = DeprecationLevel.ERROR,   // ← raised
)
```

Remove entirely in 3.0 (major version) after `HIDDEN` window closes.

| Milestone | Action | Gate |
|---|---|---|
| 2.0.0 | New overload added; old deprecated at WARNING | API diff + all screenshot variants green |
| 2.1.0 | Old overload raised to ERROR | Confirm no callers in own codebase |
| 3.0.0 | Old overload removed (BREAKING) | CHANGELOG major section; migration guide |

🧠 **Why tokens and screenshots together?** Token changes (colour, spacing, radius) preserve binary compatibility but break brand guarantees. A screenshot gate catches these regressions at the same CI checkpoint as API review, preventing a library release that passes `apiCheck` but ships wrong contrast or padding.

---

## Copy-pasteable templates

The Gradle and GitHub Actions blocks above are intended to be copied, then adapted to the current Central Portal plugin flow, current Dokka version, and your real namespace/secrets.

---

## 🏗️ Precise definitions and internal mechanics

**In one line:** compatibility and publishing are bytecode, metadata, and Gradle graph problems before they are documentation problems.

### Precise definitions

| Term | Precise definition | Informal gloss | Common misuse |
|---|---|---|---|
| **Binary compatibility** | Previously compiled client bytecode can link and execute against a newer artifact without recompilation. The JVM-visible owner/name/descriptor, fields, bridge methods, default-method layout, and class hierarchy still satisfy the old constant-pool references. | "Old APK keeps running after dependency update." | Calling a source-compatible Kotlin default-parameter change "binary compatible". |
| **Source compatibility** | Existing client source compiles against the newer artifact with the same language/compiler assumptions. | "Callers can re-run Gradle and it still compiles." | Assuming source compatibility protects users who update a transitive dependency without recompiling all apps. |
| **Behavioural compatibility** | Existing valid client code observes the same documented semantics: ordering, threading, persistence, exceptions, resource names, enum meaning, and side effects. | "It still means the same thing." | Treating same signatures as non-breaking even when callbacks move from main to background. |
| **ABI** | Application Binary Interface: the JVM/DEX-level callable surface that compiled callers reference. In Kotlin this includes generated members such as `$default`, `copy`, `componentN`, property accessors, bridges, and `DefaultImpls`/default methods. | "The bytecode contract." | Equating ABI with only handwritten public functions. |
| **API** | The human/source-level contract: symbols, docs, nullability, threading, errors, behavior, samples, Gradle metadata, and resources. | "What consumers are allowed to use." | Treating undocumented public declarations as private because "nobody should use them". |
| **Idempotence** | Repeating the same operation with the same effective input produces the same externally visible result, or a result equivalent by contract. | "Safe to retry." | Calling an operation idempotent just because it usually succeeds twice. |
| **Thread-safe** | Correct under concurrent access according to a stated memory model and invariant. | "Concurrent callers do not corrupt it." | Confusing with reentrant. |
| **Reentrant** | A function/object can be safely entered again before a previous invocation completes, often from callbacks. | "It can call back into itself." | Assuming synchronized thread-safe code is reentrant at the API level. |
| **Atomic** | An operation appears indivisible: observers never see an intermediate state. | "All or nothing." | Calling a sequence of thread-safe calls atomic. |

### How Kotlin compatibility breaks internally

When a Kotlin caller compiles `client.track("checkout")`, the compiler does not store a source-level idea of "call `track` somehow." It emits a constant-pool reference to an owner, method name, and descriptor. For a simple member this is roughly `AnalyticsClient.track(Ljava/lang/String;)V`. When you replace it with `track(String, Map = emptyMap())`, the compiler creates a different real method and a synthetic `$default` helper with a bit-mask parameter used to decide which defaults to apply. Existing binaries still ask for the old descriptor, so class loading/linking can fail even though source callers recompile cleanly.

For `data class`, Kotlin generates `component1`, `component2`, `copy`, `copy$default`, `equals`, `hashCode`, and constructor signatures. Those methods are as public as your handwritten API. Reordering constructor parameters changes destructuring behavior; adding a parameter changes `copy$default` masks; making a constructor private changes construction and serialization expectations. That is why public library value objects often use ordinary classes with factories/builders instead of public `data class`.

### AAR creation: end-to-end call walk

1. You run `./gradlew :mylib:assembleRelease` or a publish task that depends on the release variant.
2. AGP configures a `LibraryVariant`/component for `release`, compiles Kotlin/Java to `.class` files, then D8/R8-related tasks prepare bytecode inputs.
3. AAPT2 compiles and links resources, producing resource tables, `R.txt`, and packaged resource entries.
4. Manifest processing merges the library manifest with placeholders and writes the packaged `AndroidManifest.xml` for the AAR.
5. AGP zips `classes.jar`, `res/`, `R.txt`, manifest, `consumer-rules.pro` as `proguard.txt`, `lint.jar` from `lintPublish`, native `jni/`, assets, and AAR metadata.
6. `maven-publish` takes `components["release"]`, whose outgoing variants include API/runtime dependency metadata, and emits `.aar`, `.pom`, `.module`, sources jar, docs jar, checksums, and signatures.

The important internal detail is that the POM alone is not the full Gradle contract. Gradle Module Metadata (`.module`) carries variant attributes and dependency scopes, so a consumer can distinguish compile/runtime dependencies and Android build variants. If you publish only a flat AAR or broken metadata, the consuming app may compile locally but fail when another variant, R8, or a transitive dependency is involved.

### AAR consumption: end-to-end call walk

1. The app declares `implementation("com.example:payments-android:1.2.0")`.
2. Gradle resolves repositories in order, reads module metadata/POM, chooses an Android variant, and downloads artifacts into the dependency cache.
3. AGP transforms the AAR: it unzips resources, manifest, classes, native libs, lint, and consumer rules into build intermediates.
4. Manifest merger combines the app manifest, dependency manifests, placeholders, `tools:` directives, and exported/permission declarations.
5. Resource merger/AAPT2 combines app and library resources; with non-transitive R, the app's generated `R` does not re-export dependency symbols.
6. Java/Kotlin compilation sees dependency `classes.jar` and compile-scope `api` dependencies; runtime packaging sees runtime dependencies.
7. Lint loads packaged `lint.jar` registries, so library-specific rules can report errors in the consumer's source.
8. R8 consumes app rules plus library `consumerProguardFiles`, shrinks/optimizes/obfuscates bytecode, and fails or crashes later if reflection/JNI/serialization rules are missing.

### Maven Central publishing: end-to-end call walk

1. A release tag chooses a version; because Maven coordinates are immutable, that version must never be republished with different bytes.
2. Gradle creates the publication files: AAR/JAR, `.pom`, `.module`, sources, Dokka/Javadoc, checksums, and `.asc` PGP signatures.
3. The Portal/plugin uploads a deployment to Sonatype Central Portal using a generated token, not your login password.
4. Central validates required metadata, signatures, checksums, namespace ownership, and artifact completeness.
5. If validation passes, the deployment is published/promoted; if it fails, you drop it, fix locally, and create a new deployment.
6. After sync, consumers resolve from Maven Central; caches and mirrors mean availability is not instantaneous.

⚠️ **Caveat:** a successful upload is not the same as a good release. You still need a consuming sample, minified build, dependency graph audit, API diff review, and release notes.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `CheckoutClient` interface + `RealCheckoutClient` factory | [Factory Method / Simple Factory](../android-design-patterns/03-creational-patterns.md#factory-method) 🟡 | The factory function hides implementation selection and context normalization, but Kotlin top-level factories are usually simpler than GoF Factory Method inheritance. | Product = `CheckoutClient`, ConcreteProduct = `RealCheckoutClient`, Creator = top-level `CheckoutClient(...)`/`create(...)`; caller depends on interface, factory owns construction. |
| `CheckoutConfig.Builder` | [Builder](../android-design-patterns/03-creational-patterns.md#builder) ✅ | Construction is split from representation so many optional values can be added without changing constructor ABI. | Builder = `CheckoutConfig.Builder`, Product = `CheckoutConfig`; caller mutates builder, `build()` creates immutable config. |
| `MavenPublication` from `components["release"]` | [Builder](../android-design-patterns/03-creational-patterns.md#builder) 🟡 | Gradle DSL incrementally configures a publication object before tasks materialize artifacts. | Builder-like receiver = `MavenPublication`, Product = published coordinates/files; Gradle owns object lifecycle and tasks consume it. |
| Gradle task graph for publish | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) 🟡 | Plugin-defined lifecycle fixes high-level steps while tasks provide specialized actions. | Template = Gradle lifecycle/task dependencies, Hooks = task actions, Concrete steps = compile, package, sign, upload. |
| AGP variant-aware dependency resolution | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | Attribute matching selects a variant according to Gradle's resolution strategy rather than hardcoded artifact names. | Context = Gradle resolver, Strategy data = attributes/capabilities, Candidate products = publication variants. |
| `lintPublish` packaged checks | [Visitor](../android-design-patterns/05-behavioral-patterns.md#visitor) 🟡 | Lint detectors visit UAST/resource/manifest nodes and report issues without changing visited classes. | Visitor = `Detector`, Elements = UAST/manifest/resource nodes, Object structure = lint analysis graph. |
| API review with `.api` baseline | [Memento](../android-design-patterns/05-behavioral-patterns.md#memento) 🟡 | The committed `.api` file snapshots public ABI so CI can compare current state to a stored baseline. | Memento = `.api` dump, Originator = compiled public ABI, Caretaker = VCS/CI. |
| `@RequiresOptIn` experimental APIs | [Proxy](../android-design-patterns/04-structural-patterns.md#proxy) 🟡 | The annotation does not wrap calls, but it acts as a compile-time access gate requiring explicit opt-in. | Gate = compiler diagnostics, Subject = experimental API, Client = caller source. |
| `RecyclerView.Adapter` naming note | **Not** GoF Adapter despite the name 🔴 | It does not primarily adapt one interface to another; it creates/binds view holders and supplies item data. | Closer participants: Factory = `onCreateViewHolder`, Binder/Strategy = `onBindViewHolder`, Data source = adapter's list. |
| `BitmapFactory` naming note | Static factory, not GoF Factory Method 🟡 | It exposes static creation helpers; subclasses do not override a factory method. | Creator = `BitmapFactory` static methods, Product = `Bitmap`; no polymorphic creator hierarchy. |

```mermaid
flowchart LR
    Consumer[Consumer app] --> Interface[Public interface]
    Interface --> Factory[Factory function]
    Factory --> Impl[Internal implementation]
    Impl --> Config[Config/Product]
    Publication[MavenPublication] --> Metadata[POM + module metadata]
    Publication --> Artifact[AAR/JAR]
    Artifact --> Consumer
```

The dependency direction is deliberate: consumers depend on stable interfaces and metadata, not implementation classes. Gradle owns publication objects and task wiring; the library owns public contracts; CI owns the baseline snapshots that prevent accidental API drift.

---

## 🎤 Senior-level questions

**Q:** Why does adding a Kotlin parameter with a default value break binary compatibility even though source callers still compile?  
**A:** Kotlin default arguments are implemented with generated `$default` methods and bit masks, not with JVM-level optional parameters. Existing binaries reference the old owner/name/descriptor in their constant pool, for example `track(Ljava/lang/String;)V`. If the new artifact no longer contains that descriptor, linking fails before your source-level intent matters. The safe path is to keep the old overload and delegate to the new overload. The caveat is that different Kotlin compiler modes and `@JvmOverloads` can generate additional shapes, so review bytecode/API dumps rather than guessing.

**Q:** Why are public `data class` types risky in stable library APIs?  
**A:** A Kotlin `data class` publishes more ABI than its constructor: `componentN`, `copy`, `copy$default`, `equals`, `hashCode`, and property accessors. Consumers can destructure, call `copy`, serialize by constructor shape, or inline assumptions about parameter order. Changing constructor order or adding a required property can be binary, source, and behavioural breaking. For stable APIs, prefer an ordinary class with named factories/builders and explicitly chosen evolution points. The trade-off is more boilerplate for better long-term compatibility.

**Q:** A release works in debug but crashes only in minified consumer apps. Diagnose it.  
**A:** Suspect missing `consumerProguardFiles` or reflection/serialization/JNI assumptions. In debug, classes and names are mostly intact; in release, R8 shrinks, optimizes, and obfuscates using app rules plus library consumer rules. Inspect the stack trace, mapping file, and whether generated adapters, service loaders, native methods, or annotation-reflected members were removed or renamed. Reproduce with a separate minified sample app, then ship the keep rule in the AAR rather than asking every consumer to paste it. The caveat is not to over-keep entire packages, because that harms app size and optimization.

**Q:** Why does Maven Central require signatures, sources, docs, and POM metadata?  
**A:** Central is a public supply-chain repository, so consumers and tools need provenance, inspectability, license information, developer/SCM metadata, and reproducible coordinates. PGP signatures prove artifact integrity relative to a published key, while sources/Javadoc support IDE navigation and auditability. The POM and Gradle Module Metadata describe transitive dependencies and variant behavior. The trade-off is release complexity: key management and CI secrets become part of engineering practice. The caveat is that passing Central validation does not prove API quality or runtime correctness.

**Q:** A consumer cannot access a type from one of your dependencies after you changed `api` to `implementation`. What happened?  
**A:** Gradle's `api` dependencies are exposed on the consumer compile classpath when your public signatures mention their types; `implementation` hides them from downstream compilation. If your public API returns or accepts a dependency type, moving that dependency to `implementation` is a source compatibility break. The fix is either restore `api` or remove the third-party type from the public signature through your own abstraction. Use `dependencyInsight` and generated metadata to verify. The caveat is that overusing `api` leaks too much dependency surface and increases conflict risk.

**Q:** Why is `flatDir` considered broken for testing Android library publishing?  
**A:** `flatDir` points Gradle at files without the complete Maven/Gradle metadata contract. It does not faithfully test POM metadata, Gradle Module Metadata, variant attributes, dependency scopes, signatures, or transitive dependency resolution. A flat AAR may compile while the real Maven publication fails for consumers. Use `publishToMavenLocal()` to test the published shape or `includeBuild` for local iteration. The caveat is that `mavenLocal()` itself can hide stale artifacts, so clear or version snapshots deliberately.

**Q:** Why should design-system libraries gate screenshots in dark, RTL, and themed variants?  
**A:** Their API is visual and semantic, not just source signatures. A token or layout change can preserve binary compatibility while breaking contrast, RTL mirroring, dark-mode colors, or customer screenshots. Backpack's workflow demonstrates variant screenshot generation and reviewer inspection as a release gate. Internally this catches resource/theme regressions that unit tests cannot observe. The caveat is that screenshots can be flaky if rendering environments are not controlled, so CI images and thresholds must be stable.

**Q:** A Central Portal deployment validates but users still cannot resolve the artifact immediately. Diagnose it.  
**A:** Publication and repository availability are separate phases. After Portal validation and publish, artifacts sync to Maven Central and then propagate through caches, mirrors, and Gradle dependency caches. Verify coordinates, `.module`/POM presence, repository URL, and whether the consumer is using a cached negative result. The trade-off of immutable public repositories is reliable long-term resolution, not instant worldwide cache invalidation. The caveat is never to republish the same version; publish a new version if bytes or metadata were wrong.

**Q:** Why is `lintPublish` higher leverage than documentation for many SDK rules?  
**A:** Documentation relies on every consumer reading and remembering a constraint at the correct call site. `lintPublish` packages a lint registry inside the AAR, so Android Lint can inspect consumer source/UAST/resources/manifests and report misuse automatically. This is Visitor-like analysis over the consumer's code graph, wired through the AAR. The trade-off is that lint checks must be maintained across lint API changes. The caveat is to keep diagnostics precise; noisy library lint gets suppressed globally.

**Q:** A library retains `Activity` context and leaks screens after rotation. Diagnose the mechanism.  
**A:** An `Activity` context owns references to windows, views, resources, and lifecycle state. If a singleton SDK or long-lived client stores it, the old Activity remains reachable after configuration change, so GC cannot collect it. LeakCanary would show a retained path from the singleton/client to the destroyed Activity. The fix is to store `context.applicationContext` for non-UI work and request an Activity only for short-lived UI operations. The caveat is that application context cannot start all UI flows or access theme-specific resources correctly.

---

## ✅ Best practices checklist

- [ ] 🟢 Design the README call site before implementation.
- [ ] 🟢 Turn on Kotlin `explicitApi()` for published Kotlin modules.
- [ ] 🟢 Keep public surface tiny; prefer `private`/`internal`.
- [ ] 🟢 Prefer interfaces plus factories over open classes.
- [ ] 🟢 Avoid public `data class` types unless ABI is acceptable forever.
- [ ] 🟢 Use sealed hierarchies and stable wire codes for finite sets.
- [ ] 🟢 Document nullability, threading, dispatcher, cancellation, and errors.
- [ ] 🟢 Never retain an Activity `Context`.
- [ ] 🟢 Gate PRs with API checks and committed `.api` diffs.
- [ ] 🟢 Deprecate with `ReplaceWith` and migration windows.
- [ ] 🟢 Publish release variants from AGP publishing components.
- [ ] 🟢 Publish sources and Javadoc/Dokka jars.
- [ ] 🟢 Sign Central releases with in-memory CI PGP keys.
- [ ] 🟢 Include complete POM metadata.
- [ ] 🟢 Use Central Portal for public releases; treat OSSRH as sunset.
- [ ] 🟢 Test with `publishToMavenLocal()` and a separate app.
- [ ] 🔴 Do not rely on `flatDir` as publishing validation.
- [ ] 🟢 Ship consumer R8 rules and `lintPublish` checks.
- [ ] 🟢 Run minified, screenshot, accessibility, and integration tests.
- [ ] 🟢 Keep transitive dependencies light and intentional.
- [ ] 🟢 Treat design tokens and screenshots as contracts.
- [ ] 🟢 Never republish the same version with different bytes.
- [ ] 🟢 Write changelogs and migration guides.
- [ ] 🟢 Verify final artifacts in a real consuming app.

**Next:** [25 · Best Practices & Design Process →](25-best-practices-and-design-process.md)


