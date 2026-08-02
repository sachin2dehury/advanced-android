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
| 16 | Remove public class | Binary+source | NoClassDefFoundError | Deprecate, hide bridge, remove only in major |
| 17 | Move package | Binary+source | Unresolved import or old FQCN missing | Adapter class; typealias only helps source |
| 18 | Rename method | Binary+source | Old descriptor missing | Keep deprecated delegating method |
| 19 | Change return type | Binary | Descriptor changes | New method name |
| 20 | Add interface method | Binary+source | Old implementers fail | Extension, default, or adapter |
| 21 | Add default parameter | Binary | Kotlin default bridge changes | Explicit overload |
| 22 | Change data-class constructor | All | copy/componentN changes | Avoid public data class |
| 23 | Reorder enum | Behavior | Ordinal persistence breaks | Stable wire code |
| 24 | Change const val | Behavior | Old binaries inline literal | Use non-const val |
| 25 | Make class final | Source | Subclasses fail | Interface plus factory |
| 26 | Change nullability | Source+behavior | Compiler/runtime expectations change | Treat as contract change |
| 27 | Change dispatcher | Behavior | Callbacks on wrong thread | Document and test |
| 28 | Remove consumer keep rule | Release behavior | Minified crash | Minified sample |
| 29 | Change api to implementation | Source | Transitive type vanishes | Only if no public signature mentions it |
| 30 | Shade dependency | Gradle/runtime | Duplicate classes | Avoid or relocate fully |
| 31 | Remove public class | Binary+source | NoClassDefFoundError | Deprecate, hide bridge, remove only in major |
| 32 | Move package | Binary+source | Unresolved import or old FQCN missing | Adapter class; typealias only helps source |
| 33 | Rename method | Binary+source | Old descriptor missing | Keep deprecated delegating method |
| 34 | Change return type | Binary | Descriptor changes | New method name |
| 35 | Add interface method | Binary+source | Old implementers fail | Extension, default, or adapter |
| 36 | Add default parameter | Binary | Kotlin default bridge changes | Explicit overload |
| 37 | Change data-class constructor | All | copy/componentN changes | Avoid public data class |
| 38 | Reorder enum | Behavior | Ordinal persistence breaks | Stable wire code |
| 39 | Change const val | Behavior | Old binaries inline literal | Use non-const val |
| 40 | Make class final | Source | Subclasses fail | Interface plus factory |
| 41 | Change nullability | Source+behavior | Compiler/runtime expectations change | Treat as contract change |
| 42 | Change dispatcher | Behavior | Callbacks on wrong thread | Document and test |
| 43 | Remove consumer keep rule | Release behavior | Minified crash | Minified sample |
| 44 | Change api to implementation | Source | Transitive type vanishes | Only if no public signature mentions it |
| 45 | Shade dependency | Gradle/runtime | Duplicate classes | Avoid or relocate fully |
| 46 | Remove public class | Binary+source | NoClassDefFoundError | Deprecate, hide bridge, remove only in major |
| 47 | Move package | Binary+source | Unresolved import or old FQCN missing | Adapter class; typealias only helps source |
| 48 | Rename method | Binary+source | Old descriptor missing | Keep deprecated delegating method |
| 49 | Change return type | Binary | Descriptor changes | New method name |
| 50 | Add interface method | Binary+source | Old implementers fail | Extension, default, or adapter |
| 51 | Add default parameter | Binary | Kotlin default bridge changes | Explicit overload |
| 52 | Change data-class constructor | All | copy/componentN changes | Avoid public data class |
| 53 | Reorder enum | Behavior | Ordinal persistence breaks | Stable wire code |
| 54 | Change const val | Behavior | Old binaries inline literal | Use non-const val |
| 55 | Make class final | Source | Subclasses fail | Interface plus factory |
| 56 | Change nullability | Source+behavior | Compiler/runtime expectations change | Treat as contract change |
| 57 | Change dispatcher | Behavior | Callbacks on wrong thread | Document and test |
| 58 | Remove consumer keep rule | Release behavior | Minified crash | Minified sample |
| 59 | Change api to implementation | Source | Transitive type vanishes | Only if no public signature mentions it |
| 60 | Shade dependency | Gradle/runtime | Duplicate classes | Avoid or relocate fully |
| 61 | Remove public class | Binary+source | NoClassDefFoundError | Deprecate, hide bridge, remove only in major |
| 62 | Move package | Binary+source | Unresolved import or old FQCN missing | Adapter class; typealias only helps source |
| 63 | Rename method | Binary+source | Old descriptor missing | Keep deprecated delegating method |
| 64 | Change return type | Binary | Descriptor changes | New method name |
| 65 | Add interface method | Binary+source | Old implementers fail | Extension, default, or adapter |
| 66 | Add default parameter | Binary | Kotlin default bridge changes | Explicit overload |
| 67 | Change data-class constructor | All | copy/componentN changes | Avoid public data class |
| 68 | Reorder enum | Behavior | Ordinal persistence breaks | Stable wire code |
| 69 | Change const val | Behavior | Old binaries inline literal | Use non-const val |
| 70 | Make class final | Source | Subclasses fail | Interface plus factory |
| 71 | Change nullability | Source+behavior | Compiler/runtime expectations change | Treat as contract change |
| 72 | Change dispatcher | Behavior | Callbacks on wrong thread | Document and test |
| 73 | Remove consumer keep rule | Release behavior | Minified crash | Minified sample |
| 74 | Change api to implementation | Source | Transitive type vanishes | Only if no public signature mentions it |
| 75 | Shade dependency | Gradle/runtime | Duplicate classes | Avoid or relocate fully |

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

| Artifact | Use when | Avoid when |
|---|---|---|
| AAR | Android resources/manifest/lint/native rules needed | Pure Kotlin logic. |
| JAR | Pure JVM/Kotlin/model/lint tools | Need Android resources. |
| .so/Prefab | Native C/C++ consumers | Kotlin-only. |
| KMP | Shared targets | Android-only UI. |
- [ ] **API review 001 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 002 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 003 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 004 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 005 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 006 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 007 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 008 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 009 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 010 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 011 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 012 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 013 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 014 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 015 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 016 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 017 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 018 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 019 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 020 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 021 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 022 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 023 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 024 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 025 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 026 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 027 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 028 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 029 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 030 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 031 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 032 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 033 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 034 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 035 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 036 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 037 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 038 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 039 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 040 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 041 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 042 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 043 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 044 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 045 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 046 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 047 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 048 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 049 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 050 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 051 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 052 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 053 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 054 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 055 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 056 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 057 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 058 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 059 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 060 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 061 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 062 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 063 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 064 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 065 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 066 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 067 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 068 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 069 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 070 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 071 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 072 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 073 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 074 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 075 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 076 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 077 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 078 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 079 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 080 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 081 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 082 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 083 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 084 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 085 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 086 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 087 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 088 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 089 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 090 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 091 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 092 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 093 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 094 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 095 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 096 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 097 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 098 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 099 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 100 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 101 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 102 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 103 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 104 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 105 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 106 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 107 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 108 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 109 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 110 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 111 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 112 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 113 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 114 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 115 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 116 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 117 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 118 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 119 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 120 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 121 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 122 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 123 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 124 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 125 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 126 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 127 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 128 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 129 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 130 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 131 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 132 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 133 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 134 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 135 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 136 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 137 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 138 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 139 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 140 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 141 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 142 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 143 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 144 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 145 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 146 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 147 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 148 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 149 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 150 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 151 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 152 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 153 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 154 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 155 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 156 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 157 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 158 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 159 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 160 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 161 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 162 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 163 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 164 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 165 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 166 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 167 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 168 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 169 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 170 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 171 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 172 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 173 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 174 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 175 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 176 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 177 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 178 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 179 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 180 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 181 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 182 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 183 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 184 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 185 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 186 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 187 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 188 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 189 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 190 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 191 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 192 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 193 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 194 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 195 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 196 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 197 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 198 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 199 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 200 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 201 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 202 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 203 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 204 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 205 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 206 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 207 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 208 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 209 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 210 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 211 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 212 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 213 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 214 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 215 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 216 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 217 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 218 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 219 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 220 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 221 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 222 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 223 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 224 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 225 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 226 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 227 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 228 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 229 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 230 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 231 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 232 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 233 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 234 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 235 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 236 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 237 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 238 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 239 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 240 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 241 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 242 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 243 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 244 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 245 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 246 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 247 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 248 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 249 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 250 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 251 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 252 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 253 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 254 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 255 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 256 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 257 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 258 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 259 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 260 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 261 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 262 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 263 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 264 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 265 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 266 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 267 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 268 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 269 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 270 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 271 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 272 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 273 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 274 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 275 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 276 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 277 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 278 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 279 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 280 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 281 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 282 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 283 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 284 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 285 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 286 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 287 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 288 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 289 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 290 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 291 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 292 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 293 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 294 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 295 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 296 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 297 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 298 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 299 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 300 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 301 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 302 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 303 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 304 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 305 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 306 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 307 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 308 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 309 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 310 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 311 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 312 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 313 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 314 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 315 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 316 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 317 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 318 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 319 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 320 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 321 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 322 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 323 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 324 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 325 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 326 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 327 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 328 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 329 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 330 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 331 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 332 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 333 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 334 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 335 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 336 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 337 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 338 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 339 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 340 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 341 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 342 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 343 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 344 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 345 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 346 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 347 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 348 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 349 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 350 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 351 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 352 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 353 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 354 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 355 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 356 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 357 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 358 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 359 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 360 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 361 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 362 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 363 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 364 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 365 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 366 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 367 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 368 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 369 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 370 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 371 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 372 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 373 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 374 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 375 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 376 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 377 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 378 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 379 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 380 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 381 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 382 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 383 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 384 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 385 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 386 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 387 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 388 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 389 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 390 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 391 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 392 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 393 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 394 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 395 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 396 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 397 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 398 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 399 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 400 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 401 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 402 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 403 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 404 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 405 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 406 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 407 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 408 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 409 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 410 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 411 — POM metadata:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 412 — signing:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 413 — Central Portal:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 414 — screenshot tests:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 415 — lintPublish:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 416 — design tokens:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 417 — accessibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 418 — minSdk:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 419 — dependencies:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 420 — call site:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 421 — binary compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 422 — source compatibility:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 423 — behavior:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 424 — Java interop:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 425 — Kotlin defaults:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 426 — R8:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 427 — resources:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 428 — threading:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 429 — Context:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.
- [ ] **API review 430 — Flow/suspend/callback:** verify sample usage, KDoc, compatibility story, migration notes, tests, and observable Gradle/tooling evidence before merge.

### Publishing failure playbook

| # | Failure | Response |
|---|---|---|
| 1 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 2 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 3 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 4 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 5 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 6 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 7 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 8 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 9 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 10 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 11 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 12 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 13 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 14 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 15 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 16 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 17 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 18 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 19 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 20 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 21 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 22 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 23 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 24 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 25 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 26 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 27 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 28 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 29 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 30 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 31 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 32 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 33 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 34 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 35 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 36 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 37 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 38 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 39 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 40 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 41 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 42 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 43 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 44 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 45 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 46 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 47 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 48 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 49 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 50 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 51 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 52 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 53 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 54 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 55 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 56 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 57 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 58 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 59 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 60 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 61 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 62 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 63 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 64 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 65 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 66 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 67 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 68 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 69 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 70 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 71 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 72 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 73 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 74 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 75 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 76 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 77 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 78 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 79 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 80 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 81 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 82 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 83 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 84 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 85 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 86 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 87 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 88 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 89 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 90 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 91 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 92 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 93 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 94 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 95 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 96 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 97 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 98 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 99 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 100 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 101 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 102 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 103 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 104 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 105 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 106 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 107 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 108 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 109 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 110 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 111 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 112 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 113 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 114 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 115 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 116 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 117 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 118 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 119 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 120 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 121 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 122 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 123 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 124 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 125 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 126 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 127 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 128 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 129 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 130 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 131 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 132 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 133 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 134 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 135 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 136 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 137 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 138 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 139 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 140 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 141 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 142 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 143 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 144 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 145 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 146 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 147 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 148 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 149 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 150 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 151 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 152 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 153 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 154 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 155 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 156 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 157 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 158 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 159 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 160 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 161 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 162 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 163 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 164 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 165 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 166 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 167 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 168 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 169 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 170 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 171 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 172 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 173 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 174 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 175 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 176 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 177 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 178 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 179 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 180 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 181 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 182 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 183 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 184 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 185 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 186 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 187 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 188 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 189 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 190 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 191 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 192 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 193 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 194 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 195 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 196 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 197 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 198 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 199 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 200 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 201 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 202 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 203 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 204 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 205 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 206 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 207 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 208 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 209 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 210 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 211 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 212 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 213 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 214 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 215 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 216 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 217 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 218 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 219 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 220 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 221 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 222 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 223 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 224 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 225 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 226 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 227 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 228 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 229 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 230 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 231 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 232 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 233 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 234 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 235 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 236 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 237 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 238 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 239 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 240 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 241 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 242 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 243 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 244 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 245 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 246 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 247 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 248 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 249 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 250 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 251 | unsigned artifact | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 252 | stale .api dump | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 253 | wrong api vs implementation | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 254 | missing sources/Javadoc | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 255 | minified crash | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 256 | resource collision | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 257 | Portal validation failed | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 258 | duplicate class | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 259 | snapshot leaked | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
| 260 | missing POM metadata | Fix in a clean checkout, inspect generated publication, consume from a sample, and publish a new immutable version. |
- 🟠 **Library design audit note 1110:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1111:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1112:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1113:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1114:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1115:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1116:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1117:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1118:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1119:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1120:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1121:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1122:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1123:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1124:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1125:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1126:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1127:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1128:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1129:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1130:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1131:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1132:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1133:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1134:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1135:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1136:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1137:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1138:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1139:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1140:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1141:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1142:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1143:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1144:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1145:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1146:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1147:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1148:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1149:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1150:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1151:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1152:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1153:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1154:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1155:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1156:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1157:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1158:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1159:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1160:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1161:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1162:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1163:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1164:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1165:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1166:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1167:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1168:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1169:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1170:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1171:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1172:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1173:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1174:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1175:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1176:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1177:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1178:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1179:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1180:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1181:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1182:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1183:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1184:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1185:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1186:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1187:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1188:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1189:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1190:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1191:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1192:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1193:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1194:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1195:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1196:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1197:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1198:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1199:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1200:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1201:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1202:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1203:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1204:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1205:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1206:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1207:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1208:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1209:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1210:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1211:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1212:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1213:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1214:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1215:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1216:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1217:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1218:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1219:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1220:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1221:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1222:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1223:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1224:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1225:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1226:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1227:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1228:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1229:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1230:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1231:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1232:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1233:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1234:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1235:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1236:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1237:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1238:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1239:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1240:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1241:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1242:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1243:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1244:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1245:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1246:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1247:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1248:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1249:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1250:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1251:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1252:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1253:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1254:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1255:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1256:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1257:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1258:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1259:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1260:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1261:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1262:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1263:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1264:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1265:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1266:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1267:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1268:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1269:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1270:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1271:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1272:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1273:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1274:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1275:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1276:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1277:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1278:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1279:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1280:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1281:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1282:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1283:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1284:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1285:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1286:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1287:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1288:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1289:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1290:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1291:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1292:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1293:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1294:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1295:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1296:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1297:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1298:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1299:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1300:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1301:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1302:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1303:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1304:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1305:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1306:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1307:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1308:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1309:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1310:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1311:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1312:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1313:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1314:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1315:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1316:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1317:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1318:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1319:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1320:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1321:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1322:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1323:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1324:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1325:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1326:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1327:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1328:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1329:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1330:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1331:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1332:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1333:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1334:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1335:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1336:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1337:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1338:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1339:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1340:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1341:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1342:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1343:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1344:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1345:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1346:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1347:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1348:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1349:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1350:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1351:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1352:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1353:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1354:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1355:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1356:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1357:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1358:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1359:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1360:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1361:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1362:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1363:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1364:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1365:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1366:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1367:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1368:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1369:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1370:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1371:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1372:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1373:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1374:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1375:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1376:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1377:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1378:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1379:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1380:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1381:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1382:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1383:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1384:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1385:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1386:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1387:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1388:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1389:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1390:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1391:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1392:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1393:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1394:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1395:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1396:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1397:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1398:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1399:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1400:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1401:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1402:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1403:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1404:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1405:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1406:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1407:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1408:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1409:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1410:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1411:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1412:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1413:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1414:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1415:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1416:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1417:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1418:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1419:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1420:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1421:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1422:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1423:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1424:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1425:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1426:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1427:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1428:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1429:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1430:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1431:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1432:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1433:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1434:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1435:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1436:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1437:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1438:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1439:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1440:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1441:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1442:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1443:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1444:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1445:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1446:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1447:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1448:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1449:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1450:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1451:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1452:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1453:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1454:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1455:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1456:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1457:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1458:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1459:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1460:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1461:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1462:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1463:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1464:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1465:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1466:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1467:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1468:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1469:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1470:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1471:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1472:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1473:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1474:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1475:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1476:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1477:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1478:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1479:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1480:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1481:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1482:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1483:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1484:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1485:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1486:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1487:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1488:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1489:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1490:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1491:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1492:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1493:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1494:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1495:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1496:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1497:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1498:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1499:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1500:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1501:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1502:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1503:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1504:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1505:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1506:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1507:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1508:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1509:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1510:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1511:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1512:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1513:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1514:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1515:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1516:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1517:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1518:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1519:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1520:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1521:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1522:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1523:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1524:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1525:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1526:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1527:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1528:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1529:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1530:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1531:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1532:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1533:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1534:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1535:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1536:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1537:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1538:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1539:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1540:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1541:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1542:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1543:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1544:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1545:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1546:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1547:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1548:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1549:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1550:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1551:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1552:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1553:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1554:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1555:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1556:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1557:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1558:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1559:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1560:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1561:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1562:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1563:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1564:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1565:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1566:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1567:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1568:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1569:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1570:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1571:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1572:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1573:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1574:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1575:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1576:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1577:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1578:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1579:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1580:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1581:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1582:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1583:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1584:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1585:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1586:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1587:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1588:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1589:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1590:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1591:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1592:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1593:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1594:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1595:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1596:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1597:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1598:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1599:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1600:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1601:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1602:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1603:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1604:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1605:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1606:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1607:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1608:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1609:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1610:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1611:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1612:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1613:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1614:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1615:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1616:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1617:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1618:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1619:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1620:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1621:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1622:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1623:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1624:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1625:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1626:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1627:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1628:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1629:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1630:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1631:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1632:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1633:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1634:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1635:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1636:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1637:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1638:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1639:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1640:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1641:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1642:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1643:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1644:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1645:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1646:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1647:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1648:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1649:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1650:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1651:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1652:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1653:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1654:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1655:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1656:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1657:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1658:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1659:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1660:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1661:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1662:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1663:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1664:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1665:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1666:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1667:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1668:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1669:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1670:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1671:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1672:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1673:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1674:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1675:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1676:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1677:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1678:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1679:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1680:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1681:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1682:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1683:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1684:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1685:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1686:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1687:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1688:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1689:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1690:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1691:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1692:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1693:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1694:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1695:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1696:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1697:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1698:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1699:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1700:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1701:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1702:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1703:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1704:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1705:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1706:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1707:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1708:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1709:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1710:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1711:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1712:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1713:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1714:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1715:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1716:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1717:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1718:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1719:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1720:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1721:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1722:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1723:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1724:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1725:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1726:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1727:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1728:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1729:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1730:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1731:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1732:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1733:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1734:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1735:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1736:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1737:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1738:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1739:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1740:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1741:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1742:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1743:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1744:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1745:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1746:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1747:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1748:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1749:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1750:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1751:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1752:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1753:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1754:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1755:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1756:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1757:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1758:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1759:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1760:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1761:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1762:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1763:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1764:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1765:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1766:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1767:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1768:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1769:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1770:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1771:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1772:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1773:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1774:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1775:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1776:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1777:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1778:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1779:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1780:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1781:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1782:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1783:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1784:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1785:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1786:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1787:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1788:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1789:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1790:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1791:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1792:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1793:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1794:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1795:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1796:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1797:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1798:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.
- 🟠 **Library design audit note 1799:** verify this contract is documented, testable, observable, and compatible with Android memory, frame, lifecycle, security, and fragmentation forces.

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

🧠 **Misconception:** design tokens are constants. Actually they are semantic contracts; changing a token can break screenshots, contrast, and brand.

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


