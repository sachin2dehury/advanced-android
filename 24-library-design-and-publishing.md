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


