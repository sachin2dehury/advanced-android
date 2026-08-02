# 16 · Gradle, Build, R8 & App Delivery

> Build engineering is Android's hidden force multiplier: Gradle configuration, cacheability, variant design, R8 rules, signing, and delivery determine whether a large Android repo feels instant or unbearable.

**In this chapter:** [Gradle execution model](#gradles-execution-model) · [Tasks, inputs and lazy APIs](#tasks-inputs-and-lazy-apis) · [The Gradle caches](#the-gradle-caches) · [Gradle plugins](#gradle-plugins-authoring-and-consuming) · [Version catalogs](#version-catalogs) · [Dependency management](#dependency-management) · [KAPT vs KSP](#kapt-vs-ksp) · [Build variants](#build-variants) · [Signing and delivery](#signing-and-delivery) · [App Bundles](#app-bundles-aab) · [R8 and ProGuard](#r8-and-proguard) · [Lint and static analysis](#lint-and-static-analysis) · [CI/CD](#cicd) · [Build speed playbook](#build-speed-playbook)

---

## Gradle's execution model

**In one line:** Gradle runs **Initialisation → Configuration → Execution**; confusing those phases explains most slow or surprising builds.

```mermaid
flowchart LR
  A[Initialisation: settings.gradle.kts, included builds, repositories] --> B[Configuration: build scripts + plugins register tasks]
  B --> C[Task graph DAG]
  C --> D[Execution: task actions]
  B -. configuration cache hit .-> C
  D -. up-to-date/build cache hit .-> E[Outputs]
```

### The problem it solves
Large Android repos have many modules and variants. If every build script eagerly reads files, probes Git, resolves dependencies, or creates all tasks before Gradle knows what you asked for, even `help` and no-op builds become slow.

### Why it was designed this way
Gradle separates discovery, model wiring, and actual work so it can select a minimal task graph, parallelise independent work, and reuse both task outputs and configuration state. This is Android's fragmentation problem translated into build tooling: many artifacts, one coherent graph.

### 🏗️ How it works internally
`settings.gradle.kts` is evaluated during initialisation. Project build files and `Plugin<Project>.apply` run during configuration and should register tasks/extensions, not perform work. Only selected task actions (`@TaskAction`, `doFirst`, `doLast`) run during execution. The **daemon** keeps a warm JVM, classloaders, VFS snapshots, Kotlin DSL accessors, dependency metadata, and JIT-compiled code in memory. Tune it with `org.gradle.jvmargs`; use `gradle --stop` after JDK/Gradle/AGP/Kotlin upgrades or when stale daemons hold files on Windows.

| Concept | Runs when | Common bug | Observe |
|---|---|---|---|
| `println` at top level | Configuration | Runs on every configured build | `./gradlew help --scan` |
| `tasks.register` block | When task is realised | Calling `.get()` too early | Build scan configuration tab |
| `@TaskAction` | Execution | Hidden inputs/env reads | `--info`, cache debug |
| `dependsOn` | Graph selection | Used for ordering only | `--dry-run` |
| `mustRunAfter` | Execution ordering | Mistaken for dependency | `--dry-run` |
| `finalizedBy` | Cleanup/reporting | Smuggles required work | task graph |

```kotlin
println("Runs during configuration")

tasks.register("printVariant") {
    // Lazy task configuration.
    doLast {
        // Runs only if printVariant is selected.
        println("Runs during execution")
    }
}
```

⚠️ **Caveats**
- Top-level network/Git/file walking is configuration-time debt.
- `mustRunAfter` does not make another task run.
- `--dry-run` shows graph membership, not cache/up-to-date state.

🧠 **Misconceptions**
| Misconception | Reality |
|---|---|
| `println` is harmless because my task did not run | Top-level code runs during configuration. |
| `--no-daemon` is always faster in CI | Measure; warm daemon/JIT often wins on reused runners. |
| Gradle executes alphabetically | Gradle executes a dependency DAG with ordering and workers. |

✅❌ **Pros & cons**
| Pros | Cons |
|---|---|
| Precise DAG and parallel execution | Bad plugins can destroy configuration time |
| Daemon amortizes JVM startup | Long-lived daemons may need reset |
| Configuration cache can skip configuration | Requires compatible build logic |

🎯 **Use / avoid**
| Use | Avoid / use instead |
|---|---|
| Model build work as tasks with declared inputs/outputs | Shell-style procedural build scripts |
| `dependsOn` for real producer/consumer edges | Ordering rules as dependencies |
| `--scan`, `--profile`, `--dry-run` | Guessing from console noise |

📚 **References:** <https://docs.gradle.org/current/userguide/build_lifecycle.html> · <https://docs.gradle.org/current/userguide/performance.html> · <https://developer.android.com/build/optimize-your-build>

---

## Tasks, inputs and lazy APIs

**In one line:** A task is reusable only when Gradle can fingerprint its declared inputs, implementation, classpath, and outputs.

### The problem it solves
Custom Android build logic often runs every time because it hides inputs, writes non-deterministic outputs, or eagerly creates tasks for every variant in every module.

### Why it was designed this way
Gradle's typed property model (`Property<T>`, `Provider<T>`, `ListProperty`, `RegularFileProperty`, `DirectoryProperty`) lets plugins wire future values without resolving them. This enables configuration cache, task configuration avoidance, remote cache reuse, and variant-scale builds.

### 🏗️ How it works internally
Gradle snapshots `@Input`, `@InputFiles`, `@OutputFile`, `@OutputDirectory`, `@Nested`, `@Classpath`, and `@PathSensitive` properties. File fingerprints include normalized paths plus content. Classpaths use classpath-aware normalization. If local execution history matches, the task is `UP-TO-DATE`; otherwise a `@CacheableTask` may restore outputs from the build cache. Incremental tasks receive `InputChanges`. `@DisableCachingByDefault` forces task authors to explicitly opt into caching when safe.

```kotlin
@CacheableTask
abstract class GenerateApiIndexTask : DefaultTask() {
    @get:InputFiles
    @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val sources: ConfigurableFileCollection

    @get:Input
    abstract val exportedPackages: ListProperty<String>

    @get:OutputFile
    abstract val output: RegularFileProperty

    @TaskAction
    fun generate() {
        val lines = sources.files
            .sortedBy { it.relativeTo(project.projectDir).invariantSeparatorsPath }
            .map { it.relativeTo(project.projectDir).invariantSeparatorsPath }
        output.get().asFile.writeText(lines.joinToString("\n"))
    }
}

tasks.register<GenerateApiIndexTask>("generateApiIndex") {
    sources.from(layout.projectDirectory.dir("src/main/kotlin"))
    exportedPackages.set(listOf("com.example.api"))
    output.set(layout.buildDirectory.file("reports/api-index.txt"))
}
```

| Annotation/API | What it means | Common Android use |
|---|---|---|
| `@Input` | Scalar value | minSdk, flags, generated package |
| `@InputFiles` | File content set | sources, schemas, rule files |
| `@Classpath` | Classpath-sensitive files | compiler/plugin classpath |
| `@PathSensitive` | Path normalization | relocatable remote cache keys |
| `@Nested` | Structured options | extension objects |
| `@OutputDirectory` | Produced directory | generated sources/resources |
| `tasks.register` | lazy task registration | variant-aware task creation |
| `tasks.create` | eager creation | 🔴 avoid in large builds |

⚠️ **Caveats:** avoid `.get()` during configuration; sort output; omit timestamps; declare env vars through providers; never rely on undeclared files.  
🧠 **Misconception:** "incremental" and "cacheable" are the same. Incremental local processing and shared task-output caching are different.  
📚 <https://docs.gradle.org/current/userguide/custom_tasks.html> · <https://docs.gradle.org/current/userguide/task_configuration_avoidance.html> · <https://docs.gradle.org/current/userguide/lazy_configuration.html>

---

## The Gradle caches

**In one line:** Up-to-date checks, build cache, dependency cache, transform cache, Kotlin/KSP caches, daemon memory, and configuration cache are different mechanisms with different correctness boundaries.

### The cache map
| Cache / skip mechanism | Stored where | Reuses | Invalidated by | Diagnose |
|---|---|---|---|---|
| Incremental/up-to-date | project `.gradle` + `build/` history | previous local outputs | changed inputs, missing outputs, task implementation | `--info`, `--rerun-tasks` |
| Local build cache | `~/.gradle/caches/build-cache-1` | task output archives | cache key mismatch | `-Dorg.gradle.caching.debug=true` |
| Remote/shared cache | HTTP/Develocity/self-hosted | trusted task outputs | absolute paths, timestamps, tool changes | build scan hit-rate |
| Configuration cache | `.gradle/configuration-cache` | configured task graph/state | build logic/env/plugin changes | problems report |
| Dependency metadata | `~/.gradle/caches/modules-2` | POM/GMM/artifacts | TTL, dynamic/changing modules | `--refresh-dependencies` |
| Artifact transform cache | Gradle user home | transformed artifacts | transform classpath/params | build scan transforms |
| Kotlin incremental | module build dirs/Kotlin daemon | source/class snapshots | ABI/compiler/plugin changes | Kotlin build reports |
| KSP incremental | module build dirs | symbol-output graph | non-incremental/aggregating processors | KSP logs |
| Daemon memory | daemon JVM | VFS/classloaders/metadata | `--stop`, memory pressure | `gradle --status` |

```mermaid
flowchart TD
  I[Task inputs: files, properties, env, classpath] --> N[Normalization]
  N --> K[Build cache key]
  T[Task implementation + Gradle/AGP/Kotlin/plugin versions] --> K
  K --> U{Local up-to-date?}
  U -- yes --> S[Skip: UP-TO-DATE]
  U -- no --> B{Build cache hit?}
  B -- yes --> R[Restore: FROM-CACHE]
  B -- no --> X[Run task and store if cacheable]
```

```properties
org.gradle.caching=true
org.gradle.configuration-cache=true
org.gradle.configuration-cache.problems=warn
org.gradle.jvmargs=-Xmx6g -Dfile.encoding=UTF-8 -XX:+UseParallelGC
```

### Classic cache misses
| Cause | Why it misses | Fix |
|---|---|---|
| Absolute paths in generated files | checkout paths differ | write relative paths |
| Timestamps/random IDs | output bytes differ | make debug values static |
| Wrong `PathSensitivity` | machine paths enter key | use relative/name-only as appropriate |
| Reading `System.getenv` in action | unmodelled env input | declare provider input |
| Non-deterministic ordering | same input, different output | sort files/maps |
| Broad inputs | unrelated change invalidates | narrow file collections |
| Dynamic dependency versions | resolution changes | pin/catalog/BOM/lock |

⚠️ **Caveats:** configuration cache stores configuration state, not outputs; only trusted CI should usually push remote cache; `--refresh-dependencies` is not a clean; AGP 9.x is configuration-cache-oriented but custom/legacy plugins can still break it.  
📚 <https://docs.gradle.org/current/userguide/build_cache.html> · <https://docs.gradle.org/current/userguide/configuration_cache.html> · <https://developer.android.com/build/optimize-your-build>

---

## Gradle plugins: authoring and consuming

**In one line:** A Gradle plugin turns repeated build-script policy into versioned, testable build software.

| Location | Good for | Hidden cost | Recommendation |
|---|---|---|---|
| build script block | one-off tweak | unshareable, hard to test | tiny local wiring only |
| `buildSrc` | small shared logic | any change invalidates whole build logic classpath | 🔵 acceptable, not modern default |
| composite `build-logic` + `includeBuild` | app convention plugins | extra included build | 🟢 modern default |
| published plugin | many repos | versioning/publishing compatibility | org-wide reuse |

### Why designed this way
`Plugin<Project>` gives a stable hook to register tasks, extensions, configurations, and dependencies. Extensions expose lazy `Property<T>` configuration. `pluginManager.withPlugin("com.android.application")` reacts only when a plugin exists. `AndroidComponentsExtension.beforeVariants/onVariants` is the supported AGP 8.x/9.x variant hook; it replaces direct 🔵 `android.applicationVariants` mutation.

```kotlin
class MyAndroidLibraryPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        pluginManager.apply("com.android.library")
        pluginManager.apply("org.jetbrains.kotlin.android")
        extensions.create("myAndroid", MyAndroidExtension::class.java)

        pluginManager.withPlugin("com.android.library") {
            extensions.configure<LibraryExtension> {
                buildFeatures.buildConfig = false
            }
        }
        extensions.configure<LibraryAndroidComponentsExtension> {
            beforeVariants(selector().withBuildType("debug")) { builder ->
                if (project.name.endsWith("-fixture")) builder.enableAndroidTest = false
            }
            onVariants { variant ->
                tasks.register("print${variant.name.replaceFirstChar(Char::titlecase)}Artifacts") {
                    doLast { println("Wired ${variant.name} lazily") }
                }
            }
        }
    }
}
```

✅ **Real-world example:** `D:\Repos\nowinandroid` exists on this machine. Its `settings.gradle.kts` uses `pluginManagement { includeBuild("build-logic") }`; `gradle/libs.versions.toml` defines convention plugin aliases such as `nowinandroid.android.application`, `nowinandroid.android.library`, `nowinandroid.android.room`, and `nowinandroid.hilt`; `build-logic/convention` centralizes AGP, Kotlin, lint, Room, KSP, Hilt, Compose, flavors, and Gradle Managed Devices. `AndroidRoomConventionPlugin` applies `androidx.room` plus `com.google.devtools.ksp`, sets `ksp { arg("room.generateKotlin", "true") }`, configures schema output, and wires Room dependencies. This is the convention-plugin pattern to copy.

### Publishing and testing
| Topic | Detail |
|---|---|
| `java-gradle-plugin` | declares plugin IDs and implementation classes |
| marker artifact | maps plugin ID to implementation coordinates |
| Plugin Portal | public plugin discovery |
| internal Maven | private org plugins |
| `pluginManagement { repositories }` | plugin resolution policy in settings |
| TestKit | `GradleRunner` functional tests for plugins |

⚠️ Avoid slow work in `apply`, `afterEvaluate`, and legacy AGP internals.  
📚 <https://docs.gradle.org/current/userguide/custom_plugins.html> · <https://docs.gradle.org/current/userguide/test_kit.html> · <https://developer.android.com/build/extend-agp>

---

## Version catalogs

**In one line:** `libs.versions.toml` centralizes dependency/plugin coordinates as data, not compiled build logic.

```toml
[versions]
agp = "9.3.0"
kotlin = "2.4.10"

[libraries]
room-runtime = { group = "androidx.room", name = "room-runtime", version = "check release notes" }
room-compiler = { group = "androidx.room", name = "room-compiler", version = "check release notes" }

[bundles]
room = ["room-runtime"]

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
ksp = { id = "com.google.devtools.ksp", version = "check Kotlin/KSP compatibility" }
```

### Why it beats `ext {}` and `buildSrc` constants
| Old approach | Problem | Catalog advantage |
|---|---|---|
| `ext` maps | stringly typed | generated accessors |
| `Versions.kt` in `buildSrc` | recompiles build logic | data-only TOML |
| copied coordinates | drift | central source |
| manual update tracking | bot-hostile | Dependabot/Renovate support |

🧠 Bundles are not BOMs; use `platform()`/`enforcedPlatform()` for alignment. Catalogs can be published as `version-catalog` artifacts for sharing across repos.  
📚 <https://docs.gradle.org/current/userguide/version_catalogs.html> · <https://docs.gradle.org/current/userguide/platforms.html>

---

## Dependency management

**In one line:** Dependencies affect ABI, recompilation, binary size, startup, supply-chain risk, and cache hit rate.

| Configuration | Consumer compile visibility | Packaged? | Use |
|---|---|---|---|
| `implementation` | no | runtime if needed | default |
| `api` | yes | runtime if needed | public ABI types |
| `compileOnly` | compile only | no | provided APIs/annotations |
| `runtimeOnly` | no compile | yes | runtime plugins/drivers |
| `testImplementation` | test only | no app runtime | JVM tests |
| `androidTestImplementation` | test APK | test APK | instrumented tests |
| `ksp` | processor path | no | KSP processors |
| `kapt` | processor/stub path | no | legacy processors |
| `annotationProcessor` | Java AP path | no | Java sources |

`api` leaks dependencies into consumers' compile classpaths; `implementation` keeps internals private and enables ABI-based recompilation avoidance. Gradle's variant-aware matching uses attributes and Gradle Module Metadata; conflict resolution is newest-wins unless constrained. Use `strictly`, `force`, `exclude`, `platform()`, `enforcedPlatform()`, dependency locking, `dependencies`, `dependencyInsight`, and `--write-verification-metadata` deliberately.

```kotlin
dependencies {
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.compose.material3)
    implementation(libs.retrofit.core)
    api(libs.okhttp) // only if public ABI exposes it
    ksp(libs.room.compiler)
}
```

⚠️ Avoid dynamic versions, casual `force`, and `enforcedPlatform()` in libraries.  
🔍 `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` · `./gradlew :app:dependencyInsight --dependency okhttp` · `./gradlew --write-verification-metadata sha256 help`  
📚 <https://docs.gradle.org/current/userguide/dependency_management.html> · <https://docs.gradle.org/current/userguide/variant_attributes.html> · <https://docs.gradle.org/current/userguide/dependency_verification.html>

---

## KAPT vs KSP

**In one line:** KAPT generates Java stubs for Kotlin so `javac` processors can run; KSP reads Kotlin symbols directly and is the modern standard.

### The problem it solves
KAPT made Java annotation processors usable from Kotlin, but stub generation is expensive and loses Kotlin semantics. Android's official migration guide says KSP analyzes Kotlin directly and can be up to ~2× faster.

### Why it was designed this way
Kotlin has nullability, suspend functions, type aliases, extension functions, default parameters, and metadata that Java stubs cannot represent faithfully. KSP was designed around Kotlin symbols and incremental dependencies.

### 🏗️ How it works internally
KAPT first analyzes all Kotlin sources enough to emit Java stubs, runs Java annotation processors, then compiles Kotlin plus generated sources. KSP processors use `Resolver` and symbol APIs. Processors may be **isolating** (one input → output) or **aggregating** (many inputs → output); isolating processors are more incremental. KSP2 is the current baseline in this guide; KAPT is legacy/maintenance-only.

```kotlin
plugins { alias(libs.plugins.ksp) }

dependencies {
    implementation(libs.room.runtime)
    ksp(libs.room.compiler)
}

ksp {
    arg("room.generateKotlin", "true")
    arg("room.schemaLocation", "$projectDir/schemas")
}
```

| Library | Modern guidance | Notes |
|---|---|---|
| Room | 🟢 KSP | schema exports and migration tests still required |
| Hilt/Dagger | 🟢 KSP in modern releases | check release notes for flags/edge cases |
| Moshi | 🟢 KSP | prefer codegen over reflection |
| Glide | 🟢 KSP | follow Glide setup docs |
| Data Binding / old Java APs | 🟠 may require KAPT | isolate legacy modules |

⚠️ KSP and KAPT can coexist during migration, but KAPT modules still pay stub cost. Migration can expose stricter nullability/type issues.  
📚 <https://developer.android.com/build/migrate-to-ksp> · <https://kotlinlang.org/docs/ksp-overview.html> · <https://kotlinlang.org/docs/ksp-kapt-migration.html>

---

## Build variants

**In one line:** Variants are build type × flavor combinations; power grows multiplicatively, so control them ruthlessly.

| Concept | Example | Creates variants? | Purpose |
|---|---|---|---|
| build type | debug/release | yes | debuggability, signing, minification |
| flavor | demo/prod | yes | backend, branding, market |
| dimension | environment/store | multiplies | disambiguates axes |
| source set | `src/demoDebug` | no | variant-specific code/resources |

### Internals
Source sets merge from broad to specific: `main`, flavors, build type, then full variant. Resources override by priority; manifests merge with tools markers. `matchingFallbacks` and `missingDimensionStrategy` guide variant-aware dependency selection. Modern AGP requires `buildFeatures.buildConfig = true` if you use `BuildConfig`.

`android.nonTransitiveRClass = true` is the AGP default: each module's `R` class contains only resources declared in that module, not transitive dependencies. This reduces compile-classpath coupling, narrows resource-merge scope, and avoids name collisions across modules.

```kotlin
android {
    buildFeatures { buildConfig = true }
    flavorDimensions += "environment"
    productFlavors {
        create("demo") { dimension = "environment"; applicationIdSuffix = ".demo" }
        create("prod") { dimension = "environment" }
    }
    buildTypes {
        debug { buildConfigField("String", "API_BASE_URL", '"https://staging.example.com"') }
        release { isMinifyEnabled = true; isShrinkResources = true }
    }
}
```

⚠️ Variant count multiplies tasks, IDE sync, tests, and CI time. Keep debug `BuildConfig` values static; never put secrets in `BuildConfig`.  
📚 <https://developer.android.com/build/build-variants> · <https://developer.android.com/studio/build/manifest-merge>

---

## Signing and delivery

**In one line:** Signing is Android package identity; leaking or losing keys can lose update control.

| Scheme | Protects | Why it exists |
|---|---|---|
| v1 | JAR/ZIP entries | legacy compatibility |
| v2 | whole APK | stronger/faster integrity |
| v3 | APK + rotation metadata | key rotation |
| v4 | separate incremental signature | incremental install |

### Internals
AGP signs APKs/AAB upload artifacts from `signingConfigs`. With **Play App Signing**, Play holds the app signing key, validates upload-key-signed artifacts, and signs generated split APKs. The upload key is not the installed app identity.

```kotlin
android {
    signingConfigs {
        create("release") {
            storeFile = file(providers.gradleProperty("RELEASE_STORE_FILE").get())
            storePassword = providers.environmentVariable("RELEASE_STORE_PASSWORD").orNull
            keyAlias = providers.gradleProperty("RELEASE_KEY_ALIAS").get()
            keyPassword = providers.environmentVariable("RELEASE_KEY_PASSWORD").orNull
        }
    }
}
```

⚠️ Never commit keystores, passwords, service-account JSON, or Play credentials. Use env vars, CI secrets, or local-only properties. Upload mapping/native symbols per release.  
📚 <https://developer.android.com/studio/publish/app-signing> · <https://source.android.com/docs/security/features/apksigning>

---

## App Bundles (AAB)

**In one line:** An AAB is a publishing format; Play or `bundletool` turns it into device-specific split APKs.

```mermaid
flowchart LR
  A[AAB: base + features + metadata] --> B[Play / bundletool]
  B --> C[base split]
  B --> D[ABI split]
  B --> E[density split]
  B --> F[language split]
  B --> G[feature split]
```

| Delivery | Installed when | Use | Caveat |
|---|---|---|---|
| base | always | core app | keep small |
| config split | install | ABI/density/language | locale gotchas |
| install-time feature | install | modular required feature | still initial size |
| on-demand feature | runtime request | rare large flows | handle failure/cancel |
| conditional feature | matching device/user | AR/high-end/country | matrix grows |
| Play Asset Delivery | install/fast-follow/on-demand | large assets/ML/games | Play-specific lifecycle |

```bash
./gradlew :app:bundleRelease
bundletool build-apks --bundle app-release.aab --output app.apks
bundletool install-apks --apks app.apks
bundletool get-size total --apks app.apks
```

⚠️ **Language-split gotcha:** per-app/in-app locale switching can fail when strings for the selected locale were not installed. Test Play-like splits, not only debug APKs.  
📚 <https://developer.android.com/guide/app-bundle> · <https://developer.android.com/tools/bundletool> · <https://developer.android.com/guide/playcore/feature-delivery> · <https://developer.android.com/guide/playcore/asset-delivery>

---

## R8 and ProGuard

**In one line:** R8 shrinks, optimizes, obfuscates, and dexes; release builds are different programs from debug builds.

```mermaid
flowchart LR
  A[Program classes + libraries + keep rules] --> B[Shrinking: reachability]
  B --> C[Optimization: inline, merge, devirtualize, enum unbox, outline]
  C --> D[Obfuscation: rename]
  D --> E[Dexing]
  E --> F[APK/AAB + mapping.txt + analyzer report]
```

### Internals
R8 builds a whole-program graph from app classes, libraries, manifests, annotations, and keep rules. Roots are reachable entry points. It removes unreachable code, rewrites reachable code, renames symbols, and emits dex. `proguard-android-optimize.txt` enables optimization defaults. `mapping.txt` is required for deobfuscating crashes; retain it per release and upload to Play/Crashlytics.

| Rule | Effect | Use | Risk |
|---|---|---|---|
| `-keep class X { *; }` | keep class and members | reflection entry | often too broad |
| `-keepclassmembers` | keep members if class exists | reflective fields/ctors | class can still shrink |
| `-keepnames` | keep names if kept | JNI/name-based lookup | does not prevent removal |
| `-if ... -keep ...` | conditional keep | generated patterns | harder to reason |
| `-dontwarn` | suppress missing warnings | truly optional deps | hides real crash |
| `-assumenosideeffects` | remove calls | strip logs | dangerous if side effects |

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
            // AGP 9.3+: verify the new optimization {} / keepRules DSL against the API docs.
        }
    }
}
```

```text
# Prefer generated serializers; keep only reflection needs.
-keepclassmembers class com.example.api.dto.** { <fields>; }

# Strip debug logs only when calls have no required side effects.
-assumenosideeffects class timber.log.Timber { public static *** d(...); }
```

### AGP 9.3 notes
Official docs describe a standalone `./gradlew :app:analyzeReleaseR8Config` task that writes `app/build/reports/r8/r8-config-analyzer-release.html`; full R8 builds also generate `build/outputs/mapping/release/configanalyzer.html`. AGP 9.3 also introduces source-set keep-rule organization such as `src/<variant>/keepRules/*.keep` and a newer optimization DSL; exact properties are version-sensitive, so verify against AGP 9.3 API docs before copy-pasting.

⚠️ Test minified release-like builds; `-dontwarn` is not a fix unless proven optional; reflection/Gson/JNI/serialization need precise rules; libraries must publish `consumerProguardFiles` (see `24-library-design-and-publishing.md`); full mode is default in modern AGP and can break legacy broad-reflection assumptions.  
📚 <https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer> · <https://developer.android.com/topic/performance/app-optimization/enable-app-optimization> · <https://developer.android.com/topic/performance/app-optimization/keep-rules-overview> · <https://developer.android.com/tools/retrace>

---

## Lint and static analysis

**In one line:** Static analysis catches Android-specific bugs before runtime when rules are actionable and CI is humane.

| Tool | Best at | Internals | CI guidance |
|---|---|---|---|
| Android Lint | Android API/resource/manifest issues | UAST/PSI/resource detectors emit `Issue`s | run PR, baseline debt |
| ktlint | Kotlin formatting | `.editorconfig` + official style | auto-fix locally |
| Spotless | multi-language formatting | formatter wrapper, `ratchetFrom` | avoid boiling ocean |
| detekt | smells/complexity | Kotlin AST + optional type resolution | tune rules |
| Konsist/ArchUnit | architecture rules | source/bytecode assertions | keep readable |
| dependency-analysis plugin | unused/misdeclared deps | source/bytecode vs Gradle graph | run curated |

```kotlin
android { lint { abortOnError = true; warningsAsErrors = true; baseline = file("lint-baseline.xml") } }
dependencies { lintPublish(project(":my-lint")) }
```

Custom lint rules define `Issue`, `Detector`, scanners, scopes, severity, and locations. `lintChecks` adds local checks; `lintPublish` ships checks with a library AAR. Baselines are debt ledgers, not trash cans.

📚 <https://developer.android.com/studio/write/lint> · <https://googlesamples.github.io/android-custom-lint-rules/> · <https://detekt.dev/> · <https://pinterest.github.io/ktlint/> · <https://github.com/diffplug/spotless>

---

## CI/CD

**In one line:** CI should reproduce release risk without making every pull request pay release cost.

| Stage | Run | Why |
|---|---|---|
| PR | lint, JVM tests, assemble debug, small Robolectric/Compose tests | fast signal |
| main | full unit, selected managed devices, screenshots, dependency analysis | integration |
| release | bundle, R8 analyzer, minified tests, macrobenchmarks, internal sharing | shipping artifact |
| nightly | larger emulator/Test Lab matrix, mutation, flake detection | expensive confidence |

```yaml
name: Android CI
on: [pull_request]
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
      - run: ./gradlew lintDemoDebug demoDebugUnitTest assembleDemoDebug --scan
```

Gradle Managed Devices are configured under `android.testOptions.managedDevices`; Now in Android centralizes Pixel 4/6/C device definitions in `build-logic/convention`. Use Firebase Test Lab for broader matrices. `--no-daemon` is not automatically faster; measure. Do not run `clean` routinely.

📚 <https://github.com/gradle/actions> · <https://developer.android.com/studio/test/managed-devices> · <https://firebase.google.com/docs/test-lab>

---

## Build speed playbook

| Order | Action | Why it works | Expected impact |
|---|---|---|---|
| 1 | Measure with build scan / Build Analyzer | avoids cargo cult | immediate |
| 2 | Enable configuration cache | skips configuration | huge in multi-module |
| 3 | Use `tasks.register` and Provider APIs | avoids eager tasks | medium→huge |
| 4 | Move repeated policy to convention plugins | reduces duplicated config | medium |
| 5 | Migrate KAPT to KSP | avoids stubs | often large |
| 6 | Use `implementation` by default | shrinks compile classpaths | large |
| 7 | Enable local/remote build cache | reuses outputs | large in CI |
| 8 | Stabilize debug BuildConfig/resources | avoids invalidation | medium |
| 9 | Reduce variant count | fewer tasks/artifacts | large |
| 10 | Keep Gradle/AGP/Kotlin/JDK current | tool optimizations | medium |
| 11 | Right-size JVM args | less GC churn | small→medium |
| 12 | Shard tests and tier CI | faster feedback | large |

---

## Deep diagnostics reference

**In one line:** when a build is slow or wrong, diagnose the exact layer before changing knobs.

| Symptom | First command | Likely layer | Fix direction |
|---|---|---|---|
| no-op build spends seconds before tasks | `./gradlew help --scan` | configuration | configuration cache, lazy plugins |
| task runs every time | `-Dorg.gradle.caching.debug=true` | inputs/outputs | declare/normalize inputs |
| cache hit locally but not CI | build scan cache tab | relocatability | remove absolute paths/env output |
| dependency appears unexpectedly | `dependencyInsight` | resolution | constraint/exclude at owner |
| release-only crash | `assembleRelease` + retrace | R8 | precise keep rules |
| debug install slow after tiny change | Build Analyzer | resources/dex | static debug config, modularize |
| CI cold start slow | setup-gradle logs | dependency/cache | cache Gradle user home |
| managed-device tests flaky | emulator artifacts/logcat | device infra | stable image, disable animations |
| Gradle OOM | daemon log/heap dump | daemon JVM | right-size `org.gradle.jvmargs` |
| Kotlin compile invalidates broadly | Kotlin build report | ABI/classpath | reduce `api`, modularize |
| KSP runs non-incrementally | KSP logs | processor | update/replace processor |
| R8 rules keep too much | `analyzeReleaseR8Config` | minifier | narrow rules, remove duplicates |
| many variants configure | task list/build scan | variants | `beforeVariants` disable |
| plugin resolution slow | settings repositories | plugin management | put common repos first |
| dependency resolution slow | build scan dependencies | metadata | pin versions, avoid changing modules |
| screenshots noisy | diff metadata | test env | fix fonts/API/density/locale |
| lint unbearable | lint report | static analysis | baseline + targeted severities |
| artifact transform repeated | scan transforms | transforms | cache and avoid changing transform params |
| daemon weird after upgrades | `gradle --status` | daemon | `gradle --stop` |
| unknown | `--scan` | all | inspect critical path first |

### Cache decision table

| Question | If yes | If no |
|---|---|---|
| Does the task declare every input? | consider caching | fix annotations first |
| Are outputs deterministic? | cache-safe candidate | remove timestamps/random order |
| Are paths relocatable? | remote-cache candidate | normalize paths |
| Does task read env/system props? | declare as inputs | hidden cache risk |
| Does output contain machine paths? | rewrite output | local-only at best |
| Is output large and hit rate low? | measure network cost | don't remote-cache blindly |
| Is task CPU-heavy? | cache high value | maybe not worth remote storage |
| Is task IO/network side-effecting? | usually not cacheable | model artifact output instead |
| Is task implementation stable? | better cache hits | plugin changes bust cache |
| Is CI trusted? | allow push | read-only remote cache |

### R8 release-crash triage

| Crash pattern | Suspect | Observe | Fix |
|---|---|---|---|
| `ClassNotFoundException` | class shrunk | mapping/usage | keep class or entry point |
| `NoSuchMethodException` | reflected ctor/method shrunk | stack + analyzer | keep member only |
| JSON empty fields | field names obfuscated | payload/logs | generated adapter or field keep |
| JNI lookup fails | names changed | native logs | `-keepnames` targeted |
| only release resources missing | resource shrinker | APK Analyzer | tools keep/discard resource rules |
| library works debug not release | consumer rule missing | merged rules | add/fix `consumerProguardFiles` |
| broad keep hurts size | subsumed rules | config analyzer | narrow/remove broad rule |

### Plugin authoring checklist

| Rule | Why |
|---|---|
| expose extension properties as `Property<T>` | lazy and configuration-cache-friendly |
| register tasks, do not run work in `apply` | execution can be skipped/cached |
| use `pluginManager.withPlugin` | timing-safe integration |
| use `AndroidComponentsExtension` | supported AGP hook |
| avoid `afterEvaluate` | breaks lazy model |
| test with TestKit | plugin behavior is code |
| keep convention plugins small | easier ownership |
| document plugin IDs | module authors discover policy |
| version standalone plugins | binary compatibility |
| avoid global mutable state | configuration cache compatibility |

---
## Expanded Gradle deep dive: lifecycle, snapshots, and cache keys

> This section expands the build-system mechanics at the level you need when a 300-module Android build is slow, flaky, or non-reproducible.

### 1 · The three phases, end to end

**In one line:** a Gradle invocation first discovers the build, then constructs a model, then executes a selected DAG.

#### Precise definitions
| Term | Exact meaning | Informal gloss |
|---|---|---|
| Initialisation | Evaluation of settings, plugin management, dependency management, included builds, and project identity creation | "Which build is this?" |
| Configuration | Evaluation of project build scripts and plugins to create extensions, configurations, providers, and task registrations | "What work could be done?" |
| Execution | Selection and traversal of the task graph, including up-to-date checks, build-cache lookup, and task actions | "Do the required work" |
| Task registration | Creating a lazy task provider without realizing/configuring the task immediately | cheap declaration |
| Task creation/realization | Instantiating/configuring the task object | cost paid now |
| Extension resolution | Reading/configuring DSL objects such as `android {}` or a custom extension | model wiring |

#### Concrete call flow: `gradlew :app:assembleDemoRelease`
1. The wrapper starts Gradle with the requested task path.
2. Gradle chooses or starts a daemon with compatible JVM args, Gradle version, Java home, and locale.
3. Initialisation evaluates `settings.gradle.kts`.
4. `pluginManagement` resolves plugin repositories and included builds; `includeBuild("build-logic")` makes convention plugins available.
5. `dependencyResolutionManagement` sets repository policy and version-catalog imports.
6. `include(":app")`, `include(":feature:search")`, and similar calls instantiate `ProjectDescriptor`s.
7. Configuration starts for required projects, unless configuration cache can restore the model.
8. Plugin blocks resolve plugin marker artifacts or included-build plugin IDs.
9. `Plugin<Project>.apply` methods run and register extensions/tasks/configurations.
10. AGP creates Android DSL objects and variant builders.
11. `androidComponents.beforeVariants {}` runs before AGP creates all tasks for a variant.
12. `androidComponents.onVariants {}` runs with final variant objects and artifact providers.
13. Gradle calculates the task graph for `:app:assembleDemoRelease`.
14. Execution visits producers before consumers.
15. For each task, Gradle snapshots inputs, checks local up-to-date state, checks build cache if enabled, then executes only if necessary.
16. Outputs are written, reports are generated, and cacheable task outputs may be stored.

```kotlin
// settings.gradle.kts
println("1 settings: initialisation")
pluginManagement { includeBuild("build-logic") }
include(":app")

// app/build.gradle.kts
println("2 build file top level: configuration")
plugins { id("com.android.application") }

tasks.register("phaseDemo") {
    println("3 task configuration: only when task is realized")
    doFirst { println("4 doFirst: execution") }
    doLast { println("5 doLast: execution") }
}
```

| Command | What prints | Why |
|---|---|---|
| `./gradlew help` | settings + top-level for configured projects | configuration, not task execution |
| `./gradlew phaseDemo` | all five lines | task is selected and realized |
| `./gradlew phaseDemo --dry-run` | settings/top-level/task configuration, not actions | graph is built, actions skipped |
| `./gradlew phaseDemo --configuration-cache` second run | usually only execution lines | configuration restored if compatible |

#### Senior failure modes
| Symptom | Root cause | Mechanism | Fix |
|---|---|---|---|
| `help` takes 25 seconds | top-level work in many modules | configuration phase cannot be skipped without cache | move work into tasks; enable configuration cache |
| task exists for every variant even unused | eager task creation | `tasks.create` realizes immediately | use `tasks.register` inside `onVariants` |
| Gradle sync differs from CLI | plugin reads environment at configuration | model depends on machine state | declare provider/ValueSource inputs |
| custom plugin breaks AGP 9 | legacy variant API mutation | eager mutable variant model | migrate to `AndroidComponentsExtension` |

### 2 · Up-to-date checking algorithm

**In one line:** up-to-date checking is a local snapshot comparison between declared inputs/outputs now and declared inputs/outputs from the last successful execution.

#### Algorithm
1. Gradle identifies the task implementation class and action implementations.
2. It enumerates input properties from annotations or runtime input declarations.
3. Scalar values are normalized to stable serialized values.
4. File inputs are walked according to the file collection.
5. For each file, Gradle records content hash and normalized path.
6. `@PathSensitive(PathSensitivity.RELATIVE)` records the path relative to the declared root.
7. `ABSOLUTE` records the machine-specific absolute path.
8. `NAME_ONLY` records only the file name.
9. `NONE` ignores path and uses content identity where supported.
10. `@Classpath` applies classpath normalization so irrelevant ZIP metadata/order may be ignored.
11. Output property locations and existence are recorded.
12. Gradle compares current snapshots with the previous execution history stored under the project `.gradle` state.
13. If inputs and outputs match, the task is skipped as `UP-TO-DATE`.
14. If not, Gradle may try the build cache if the task is cacheable.
15. After successful execution, new snapshots are saved.

```kotlin
@CacheableTask
abstract class NormalizeSchemasTask : DefaultTask() {
    @get:InputFiles
    @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val schemaFiles: ConfigurableFileCollection

    @get:Input
    abstract val schemaFormatVersion: Property<Int>

    @get:Classpath
    abstract val normalizerClasspath: ConfigurableFileCollection

    @get:OutputDirectory
    abstract val normalizedDir: DirectoryProperty

    @TaskAction
    fun normalize() {
        val outDir = normalizedDir.get().asFile
        outDir.deleteRecursively()
        outDir.mkdirs()
        schemaFiles.files.sortedBy { it.name }.forEach { input ->
            // Deterministic: no current time, no absolute paths, stable ordering.
            val normalized = input.readText().trim() + "\n"
            outDir.resolve(input.name).writeText(normalized)
        }
    }
}
```

#### Deliberate cache miss example
```kotlin
@CacheableTask
abstract class BadReportTask : DefaultTask() {
    @get:InputFile
    abstract val input: RegularFileProperty

    @get:OutputFile
    abstract val output: RegularFileProperty

    @TaskAction fun report() {
        output.get().asFile.writeText(
            "generatedAt=${System.currentTimeMillis()}\n" +
            "checkout=${project.projectDir.absolutePath}\n" +
            input.get().asFile.readText()
        )
    }
}
```

| Miss | Why it misses | Fix |
|---|---|---|
| timestamp | output bytes always differ | remove time or model release-only value as input |
| `project.projectDir.absolutePath` | different checkout root per machine | write relative path |
| `project` in action | configuration-cache violation risk | inject `ProjectLayout`/providers during configuration |
| `@InputFile` without path sensitivity | default may not match intent | add `@PathSensitive(PathSensitivity.RELATIVE)` |

### 3 · Build cache internals: key derivation

**In one line:** a build-cache hit means Gradle believes task outputs can be restored because every modeled input to that work is identical.

```mermaid
flowchart TD
  A[Task type + implementation bytecode] --> K[Cache key]
  B[Action classpath: plugin jars/build-logic] --> K
  C[Input property names + scalar values] --> K
  D[Input file fingerprints + normalized paths] --> K
  E[Classpath normalization] --> K
  F[Output property names] --> K
  G[Gradle/plugin/tool versions] --> K
  K --> H[Local cache lookup]
  H --> I[Remote HTTP cache lookup]
  I --> J[Restore or execute]
```

| Key ingredient | Example | Why it matters |
|---|---|---|
| task implementation | `NormalizeSchemasTask` bytecode | changed action can change output |
| action classpath | convention plugin jar | build-logic changes invalidate outputs |
| scalar inputs | `minSdk=26` | output may differ |
| file fingerprints | Kotlin/resource/schema content | source changes invalidate |
| path normalization | relative path `schemas/v2.json` | relocatability |
| output property names | `normalizedDir` | task output contract |
| Gradle/plugin versions | AGP/Kotlin/R8 versions | tools produce different output |

#### Local vs remote
| Cache | Location | Read | Push | Use |
|---|---|---|---|---|
| local | `~/.gradle/caches/build-cache-1` | everyone | everyone | reuse across local builds/worktrees |
| remote HTTP | Develocity/Gradle Enterprise/self-hosted node | developers + CI | usually trusted CI only | share expensive outputs |

```kotlin
// settings.gradle.kts
buildCache {
    local { isEnabled = true }
    remote<HttpBuildCache> {
        url = uri("https://gradle-cache.example.internal/cache/")
        isEnabled = true
        isPush = providers.environmentVariable("CI").isPresent
    }
}
```

#### Real Android cache-miss causes and fixes
| Cause | Android example | Mechanism | Fix |
|---|---|---|---|
| absolute paths | generated Room schema includes checkout path | output differs per agent | scrub paths, use relative `@PathSensitive` |
| timestamps | `BuildConfig.BUILD_TIME` in debug | scalar input changes every run | static debug value; release-only task provider |
| non-deterministic output order | generated registry iterates `HashSet` | bytes differ despite same inputs | sort keys/files/classes |
| environment baked into output | `USER`, `HOME`, CI path | key/output machine-specific | declare provider input or remove from output |
| `@Input` on `File` | file path string, not content | content changes may be invisible | use `@InputFile`/`@InputFiles` |
| `ABSOLUTE` sensitivity | source root in key | remote agents never match | use `RELATIVE` when semantics allow |
| volatile version string | `1.2.${System.currentTimeMillis()}` | manifest/resources dirty | static dev version; compute release lazily |
| non-cacheable task | no `@CacheableTask` | Gradle will not store outputs | mark only after deterministic audit |
| side effects | upload task posts to server | output restoration would skip required side effect | keep non-cacheable; separate producing artifact from upload |
| too-broad inputs | whole repo as input | README change invalidates generator | narrow input set |

#### Diagnosis workflow
1. Confirm the task is `UP-TO-DATE` on the second identical local run before expecting cache wins.
2. Run `./gradlew task --build-cache -Dorg.gradle.caching.debug=true`.
3. Open the build scan cache performance tab and inspect avoidance outcomes.
4. Compare local and CI normalized inputs.
5. Use `--rerun-tasks` for A/B timing: execution cost with cache disabled vs normal avoidance.
6. If a cache hit restores wrong output, stop and fix task inputs; do not blame Gradle.

---
## Expanded Gradle deep dive: configuration cache and the other caches

### 4 · Configuration cache internals

**In one line:** configuration cache stores the configured task graph and configuration state for a requested task set so Gradle can skip project configuration on the next compatible invocation.

#### What is serialized
| Stored | Example | Not stored |
|---|---|---|
| selected task graph | `:app:assembleDebug` graph | task output files |
| task property values/providers | output dirs, input providers | arbitrary live `Project` object use at execution |
| build service registrations | shared services | non-serializable singletons |
| configuration model | task dependencies, finalizedBy | external process state |
| environment/system-property reads declared as inputs | provider-backed env var | hidden `System.getenv()` in action |

#### Patterns that break it
| Bad pattern | Why it breaks | Compatible replacement |
|---|---|---|
| `project` used inside `@TaskAction` | `Project` is configuration model, not execution input | capture `ProjectLayout`, `ProviderFactory`, files during configuration |
| `System.getenv("TOKEN")` in task action | hidden execution-time input | `providers.environmentVariable("TOKEN")` wired to `@Input` |
| mutable global object | state cannot be safely serialized/replayed | `BuildService` with declared parameters |
| raw `File` field without annotation | Gradle cannot snapshot/serialize intent | `RegularFileProperty`/`DirectoryProperty` |
| non-serializable task field | cache cannot persist task state | mark internal service, inject service, or model as property |
| resolving configurations at configuration time | dependency graph becomes configuration side effect | use providers/artifact views lazily |
| `afterEvaluate` mutation | timing-dependent final model | use plugin callbacks and providers |

```kotlin
abstract class GitShaValueSource : ValueSource<String, GitShaValueSource.Parameters> {
    interface Parameters : ValueSourceParameters {
        val workingDir: DirectoryProperty
    }
    override fun obtain(): String = providersExec(parameters.workingDir.get().asFile)
}

abstract class WriteBuildInfoTask : DefaultTask() {
    @get:Input abstract val gitSha: Property<String>
    @get:OutputFile abstract val output: RegularFileProperty
    @TaskAction fun write() { output.get().asFile.writeText(gitSha.get()) }
}

// Build script / plugin: provider is declared during configuration, value is tracked.
val gitSha = providers.of(GitShaValueSource::class) {
    parameters.workingDir.set(layout.projectDirectory)
}
tasks.register<WriteBuildInfoTask>("writeBuildInfo") {
    this.gitSha.set(gitSha)
    output.set(layout.buildDirectory.file("generated/build-info.txt"))
}
```

> 🟡 The `providersExec` helper above is pseudocode: in real plugins use injected `ExecOperations` or a carefully written `ValueSource`. The important point is that the environment/process read is modeled as a provider input.

#### AGP 9.x status
AGP 9.x is designed around lazy public DSL interfaces and configuration-cache-friendly Variant APIs. That does not make every build compatible: third-party plugins, custom convention plugins, and legacy `applicationVariants` code can still report problems. Migrate with `--configuration-cache-problems=warn`, fix reports, then make CI stricter.

### 5 · Other caches: exact map

| Cache | Location | What invalidates it | Inspect | Clear |
|---|---|---|---|---|
| Gradle daemon memory | daemon JVM | daemon stop, incompatible JVM args, memory pressure | `gradle --status`, daemon logs | `gradle --stop` |
| VFS watching snapshots | daemon memory + Gradle state | filesystem changes, daemon restart | build scan performance | stop daemon |
| Kotlin incremental compilation | module `build/kotlin`, Kotlin daemon | ABI/source/compiler/plugin changes | Kotlin build reports | delete module `build/` |
| Kotlin classpath snapshots | module/Gradle state | dependency ABI changes | Kotlin reports | clean affected modules |
| KSP incremental | module `build/generated/ksp`, `build/kspCaches` | processor mode, symbol changes, KSP/Kotlin version | `--info`, KSP logs | delete module `build/` |
| dependency/module metadata | `~/.gradle/caches/modules-2` | dynamic/changing TTL, metadata refresh, repo change | dependency insight, build scan | `--refresh-dependencies` or targeted cache removal |
| artifact transforms | Gradle user home transform cache | transform implementation/params/artifact | build scan transforms | Gradle cache cleanup |
| Android resource intermediates | module `build/intermediates` | resource/manifest/AGP changes | Build Analyzer | delete module `build/` |
| R8 intermediates | module `build/outputs/mapping`, intermediates | rule/program/library changes | mapping/config analyzer | clean variant output |
| test results | module `build/test-results` | test binary/input changes | reports | delete module `build/` |

#### Kotlin incremental model in Android terms
Kotlin tracks source-to-class and classpath ABI snapshots. A private implementation change in a dependency should not force consumers to recompile if it does not affect ABI. This is why `implementation` matters: it keeps fewer jars on downstream compile classpaths. KAPT can broaden invalidation because generated Java stubs and processors often aggregate. KSP can be more precise when processors are isolating.

#### Dependency cache and `--refresh-dependencies`
`~/.gradle/caches/modules-2` stores downloaded artifacts and metadata, including POM and Gradle Module Metadata. `--refresh-dependencies` tells Gradle to refresh dependency metadata and changing modules; it does not delete task outputs, configuration cache, or build directories. Use it when a repository served bad metadata or a changing module was republished, not as a routine fix.

---

## Expanded Gradle plugin authoring: four approaches

### Approach 1 · Build script block
```kotlin
// app/build.gradle.kts
android { compileSdk = 37 }
tasks.register("printNamespace") { doLast { println(android.namespace) } }
```
| Good | Bad |
|---|---|
| fastest for one module | unshareable and hard to test |
| visible locally | encourages copy/paste drift |

### Approach 2 · `buildSrc`
```text
root/
  buildSrc/
    build.gradle.kts
    src/main/kotlin/MyConventionPlugin.kt
```
`buildSrc` is automatically compiled and placed on every build script classpath. That convenience has a real cost: any change to `buildSrc` can invalidate script compilation/configuration across the whole build. It is acceptable for small repos, but large Android apps increasingly prefer included `build-logic` builds.

### Approach 3 · composite `build-logic` with `includeBuild`
```kotlin
// settings.gradle.kts
pluginManagement {
    includeBuild("build-logic")
    repositories { google(); mavenCentral(); gradlePluginPortal() }
}
```
```kotlin
// build-logic/convention/build.gradle.kts
plugins { `kotlin-dsl`; `java-gradle-plugin` }

gradlePlugin {
    plugins {
        register("androidLibrary") {
            id = "myapp.android.library"
            implementationClass = "com.example.build.MyAndroidLibraryPlugin"
        }
    }
}
```

### Complete convention plugin
```kotlin
abstract class MyAndroidExtension @Inject constructor(objects: ObjectFactory) {
    val enableCompose: Property<Boolean> = objects.property(Boolean::class.java).convention(false)
    val warningsAsErrors: Property<Boolean> = objects.property(Boolean::class.java).convention(true)
}

abstract class PrintVariantTask : DefaultTask() {
    @get:Input abstract val variantName: Property<String>
    @TaskAction fun print() = logger.lifecycle("Variant: ${variantName.get()}")
}

class MyAndroidLibraryPlugin : Plugin<Project> {
    override fun apply(project: Project) = with(project) {
        val ext = extensions.create("myAndroid", MyAndroidExtension::class.java)
        pluginManager.apply("com.android.library")
        pluginManager.apply("org.jetbrains.kotlin.android")

        pluginManager.withPlugin("com.android.library") {
            extensions.configure<LibraryExtension> {
                buildFeatures.buildConfig = false
                lint.warningsAsErrors = ext.warningsAsErrors.get()
            }
        }

        extensions.configure<LibraryAndroidComponentsExtension> {
            beforeVariants(selector().withBuildType("debug")) { builder ->
                if (name.endsWith("-fixture")) builder.enableAndroidTest = false
            }
            onVariants { variant ->
                tasks.register<PrintVariantTask>("print${variant.name.replaceFirstChar(Char::titlecase)}") {
                    variantName.set(variant.name)
                }
            }
        }
    }
}
```

### Approach 4 · standalone published plugin
```kotlin
plugins { `kotlin-dsl`; `java-gradle-plugin`; `maven-publish` }

gradlePlugin {
    plugins {
        create("androidLibrary") {
            id = "com.acme.android.library"
            implementationClass = "com.acme.build.AndroidLibraryPlugin"
        }
    }
}

publishing {
    repositories { maven { url = uri("https://maven.example.internal/releases") } }
}
```
The plugin marker artifact lets `plugins { id("com.acme.android.library") version "1.2.0" }` resolve to the implementation artifact. Use the Gradle Plugin Portal for public plugins and internal Maven for company policy.

### TestKit test
```kotlin
class MyAndroidLibraryPluginTest {
    @TempDir lateinit var projectDir: Path

    @Test fun registersVariantTask() {
        projectDir.resolve("settings.gradle.kts").writeText("pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }")
        projectDir.resolve("build.gradle.kts").writeText("""
            plugins { id("com.acme.android.library") }
            android { namespace = "com.acme.test"; compileSdk = 37 }
        """.trimIndent())

        val result = GradleRunner.create()
            .withProjectDir(projectDir.toFile())
            .withArguments("tasks", "--stacktrace")
            .withPluginClasspath()
            .build()

        assertThat(result.output).contains("printDebug")
    }
}
```

✅ **Now in Android reference:** `D:\Repos\nowinandroid\build-logic\convention` demonstrates the recommended included-build convention plugin style, with plugin aliases in `libs.versions.toml` and AGP Variant API usage.

---
## Expanded dependency, catalog, KSP, R8, bundle, lint, and CI playbooks

### Version catalog full example and shared publication

```toml
# gradle/libs.versions.toml
[versions]
agp = "9.3.0"
kotlin = "2.4.10"
ksp = "check Kotlin/KSP compatibility"
compose-bom = "use current BOM"
room = "check AndroidX release notes"
okhttp = "use BOM when available"

[libraries]
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "compose-bom" }
androidx-compose-ui = { group = "androidx.compose.ui", name = "ui" }
androidx-room-runtime = { group = "androidx.room", name = "room-runtime", version.ref = "room" }
androidx-room-compiler = { group = "androidx.room", name = "room-compiler", version.ref = "room" }
okhttp-bom = { group = "com.squareup.okhttp3", name = "okhttp-bom", version.ref = "okhttp" }
okhttp-core = { group = "com.squareup.okhttp3", name = "okhttp" }

[bundles]
room-runtime = ["androidx-room-runtime"]

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
android-library = { id = "com.android.library", version.ref = "agp" }
kotlin-android = { id = "org.jetbrains.kotlin.android", version.ref = "kotlin" }
ksp = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

```kotlin
// publishing a shared catalog
plugins { `version-catalog`; `maven-publish` }

catalog {
    versionCatalog {
        from(files("gradle/libs.versions.toml"))
    }
}

publishing {
    publications { create<MavenPublication>("catalog") { from(components["versionCatalog"]) } }
}
```

| Catalog concept | Definition | Gotcha |
|---|---|---|
| `[versions]` | named version strings | not constraints by themselves |
| `[libraries]` | module coordinates | alias names become accessors |
| `[bundles]` | dependency lists | not version alignment |
| `[plugins]` | plugin IDs/versions | resolved through plugin management |
| shared catalog | published `version-catalog` component | governance needed to avoid bloat |

### Dependency resolution walkthrough

Example output:
```text
> Task :app:dependencyInsight
androidx.core:core-ktx:1.16.0
  Variant releaseRuntimeElements:
    | Attribute Name                 | Provided     | Requested    |
    | org.gradle.usage               | java-runtime | java-runtime |
    | com.android.build.api.attributes.BuildTypeAttr | release | release |
   Selection reasons:
      - By conflict resolution: between versions 1.15.0 and 1.16.0
```

Line by line: the first line is the selected component. The variant table shows attribute matching; if attributes do not match, Gradle may fail or use `matchingFallbacks`. The selection reason explains why this version won. If it says conflict resolution, newest-wins selected it unless constraints/platforms changed the decision. If it says "by constraint" or "forced", inspect the declaring platform or resolution strategy.

```kotlin
configurations.configureEach {
    resolutionStrategy {
        failOnVersionConflict() // useful in libraries or strict CI experiments
        force("org.jetbrains.kotlin:kotlin-stdlib:2.4.10") // blunt emergency tool
        eachDependency {
            if (requested.group == "commons-logging") {
                useTarget("org.slf4j:jcl-over-slf4j:2.x")
                because("route legacy logging through SLF4J")
            }
        }
    }
}

dependencies {
    implementation(platform(libs.androidx.compose.bom))
    // Avoid enforcedPlatform in published libraries unless you intend to force consumers.
}
```

### KAPT stub generation, step by step
1. Kotlin compiler frontend parses Kotlin sources.
2. KAPT emits Java stubs approximating Kotlin declarations.
3. Java annotation processors run through javac APIs over those stubs.
4. Processors write generated Java/Kotlin sources.
5. Kotlin compilation then compiles original sources plus generated sources.
6. Any aggregating processor can invalidate broad portions of the module.

| Dimension | KAPT | KSP |
|---|---|---|
| API model | Java annotation processing | Kotlin symbols |
| Kotlin nullability | approximated in stubs | first-class |
| speed | slower due to stubs | often up to ~2× faster per Android docs |
| incremental | processor-dependent, often broad | isolating/aggregating model |
| current role | legacy/maintenance | standard for modern Android |
| migration | replace `kapt` deps and plugin | verify library feature parity |

### R8 keep-rule syntax reference

| Syntax | Meaning | Example |
|---|---|---|
| `class *` | any class | `-keep class com.acme.**` |
| `extends` / `implements` | subtype match | `-keep class * extends android.app.Service` |
| `<fields>` | all fields | Gson DTO field preservation |
| `<methods>` | all methods | reflective method lookup |
| `<init>(...)` | constructors | reflective constructor |
| `allowshrinking` | keep but allow removal if unused | narrow name preservation |
| `allowoptimization` | keep but allow optimization | avoid blocking R8 |
| `allowobfuscation` | keep but allow renaming | keep reachability only |
| `includedescriptorclasses` | also keep descriptor types | reflective signatures |
| `-whyareyoukeeping` | explain retention | diagnose kept code |
| `-printusage` | list removed code | audit shrinking |

#### Release-crash playbook
1. Reproduce with the same minified variant, not debug.
2. Confirm `mapping.txt` for that exact versionCode/versionName exists.
3. Retrace stack trace.
4. Identify whether class/member/resource was removed, renamed, or optimized.
5. Search merged keep rules and consumer rules.
6. Run `:app:analyzeReleaseR8Config` and inspect broad/subsumed rules.
7. Add the narrowest rule that preserves only dynamic access.
8. Add a release/minified regression test.
9. Upload new mapping and verify Crashlytics/Play deobfuscation.

### App Bundle local testing recipes
```bash
# Generate a connected-device spec.
bundletool get-device-spec --output device.json

# Build only APKs for that device.
bundletool build-apks --bundle app-release.aab --output app-device.apks --device-spec device.json

# Build universal APK for quick sideload comparison.
bundletool build-apks --bundle app-release.aab --output app-universal.apks --mode universal

# Inspect size by download/install dimensions.
bundletool get-size total --apks app-device.apks
```

| Split | Contains | Debugging clue |
|---|---|---|
| base | manifest, core dex/resources | installed for everyone |
| ABI config | native `.so` for CPU | check 16 KB page compatibility elsewhere |
| density config | drawable density resources | screenshot differences |
| language config | strings for locale | per-app locale gotcha |
| feature | dynamic feature code/resources | SplitInstall state |
| asset pack | large assets | Play Asset Delivery APIs |

### SplitInstallManager flow
```mermaid
stateDiagram-v2
  [*] --> Requested
  Requested --> Pending
  Pending --> Downloading
  Downloading --> Installing
  Installing --> Installed
  Pending --> RequiresUserConfirmation
  Downloading --> Failed
  Pending --> Canceled
```
Handle every terminal and non-terminal state. If the user leaves mid-install, persist enough state to resume UX. Do not assume on-demand feature code is loadable until installed.

### Android Lint custom rule skeleton
```kotlin
class NoThreadSleepDetector : Detector(), SourceCodeScanner {
    override fun getApplicableMethodNames() = listOf("sleep")

    override fun visitMethodCall(context: JavaContext, node: UCallExpression, method: PsiMethod) {
        if (method.containingClass?.qualifiedName == "java.lang.Thread") {
            context.report(
                ISSUE,
                node,
                context.getLocation(node),
                "Use IdlingResource or virtual time instead of Thread.sleep in tests."
            )
        }
    }

    companion object {
        val ISSUE = Issue.create(
            id = "NoThreadSleepInTests",
            briefDescription = "Thread.sleep makes Android tests flaky",
            explanation = "Sleeping wall-clock time does not synchronize Espresso, Compose, or coroutine schedulers.",
            category = Category.CORRECTNESS,
            priority = 6,
            severity = Severity.ERROR,
            implementation = Implementation(NoThreadSleepDetector::class.java, Scope.JAVA_FILE_SCOPE),
        )
    }
}
```

| Packaging | Meaning | Use |
|---|---|---|
| `lintChecks(project(":lint"))` | use rules in current build | app-only enforcement |
| `lintPublish(project(":lint"))` | package rules in AAR | library rules for consumers |
| `lint.xml` | severity config | narrow policy changes |
| baseline | suppress existing findings | migration without blocking |

### Complete CI workflow with cache and tiers
```yaml
name: Android
on:
  pull_request:
  push:
    branches: [ main ]

jobs:
  pr:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v4
        with:
          cache-read-only: ${{ github.event_name == 'pull_request' }}
      - name: Fast verification
        run: ./gradlew lintDemoDebug demoDebugUnitTest assembleDemoDebug --scan

  main-device:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
      - name: Managed devices
        run: ./gradlew ciGroupDemoDebugAndroidTest --scan

  release:
    if: startsWith(github.ref, 'refs/tags/')
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
      - name: Build release bundle and analyze R8
        run: ./gradlew :app:bundleRelease :app:analyzeReleaseR8Config --scan
```

---
## Staff build-engineering field guide

> These are the production cases that usually separate "knows Gradle syntax" from "can own Android build engineering".

### A · Designing a cacheable code generator

**In one line:** a code generator is cacheable only if generated bytes are a pure function of declared inputs.

| Design question | Correct answer | Failure if wrong |
|---|---|---|
| Where do schemas/templates come from? | `@InputFiles` with relative path sensitivity | changes not detected or paths non-relocatable |
| Where do options come from? | `@Input`/`@Nested` `Property<T>` values | hidden configuration state |
| Where do generated files go? | `@OutputDirectory` under `layout.buildDirectory` | dirty source tree and stale outputs |
| Is output ordering stable? | sort inputs and generated declarations | cache misses and noisy diffs |
| Are timestamps included? | no, unless modeled as release input | always dirty outputs |
| Are absolute paths included? | no | remote cache miss |
| Does the generator read network? | no, or split download into modeled artifact | non-reproducible builds |
| Does it support deletes? | clean output dir or incremental delete handling | stale generated files |

```kotlin
@CacheableTask
abstract class GenerateRoutesTask : DefaultTask() {
    @get:InputFiles
    @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val routeSpecs: ConfigurableFileCollection

    @get:Nested
    abstract val options: RouteGenerationOptions

    @get:OutputDirectory
    abstract val outputDir: DirectoryProperty

    @TaskAction fun generate() {
        val dir = outputDir.get().asFile
        dir.deleteRecursively()
        dir.mkdirs()
        val routes = routeSpecs.files.sortedBy { it.name }.map { parseRoute(it) }
        dir.resolve("GeneratedRoutes.kt").writeText(renderRoutes(routes, options.packageName.get()))
    }
}

abstract class RouteGenerationOptions @Inject constructor(objects: ObjectFactory) {
    @get:Input abstract val packageName: Property<String>
    @get:Input abstract val generateDeepLinks: Property<Boolean>
}
```

### B · Configuration-cache migration checklist for plugins

| Old plugin code | Why it is bad | Migration |
|---|---|---|
| `val env = System.getenv("FOO")` at top level | environment is read eagerly and opaquely | `providers.environmentVariable("FOO")` |
| `task.doLast { project.copy { ... } }` | `Task.project` at execution time | inject `FileSystemOperations` service |
| `File("relative")` | relative to process CWD, not project model | `layout.projectDirectory.file("relative")` |
| `configurations.runtimeClasspath.get().files` in apply | resolves dependencies during configuration | artifact view/provider in task input |
| mutable companion object cache | shared state not serialized safely | `BuildService<Params>` |
| `afterEvaluate { android.applicationVariants... }` | late/eager legacy model | `androidComponents.onVariants` |
| raw `List<File>` field | not tracked as Gradle property | `ConfigurableFileCollection` |
| custom thread pool | unmanaged lifetime | Worker API or BuildService |

```kotlin
abstract class CopyReportsTask : DefaultTask() {
    @get:InputFiles @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val reports: ConfigurableFileCollection
    @get:OutputDirectory abstract val destination: DirectoryProperty
    @get:Inject abstract val fs: FileSystemOperations

    @TaskAction fun copyReports() {
        fs.copy {
            from(reports)
            into(destination)
        }
    }
}
```

### C · Variant API recipes

| Need | API | Why |
|---|---|---|
| disable generated fixture androidTests | `beforeVariants { enableAndroidTest = false }` | prevents task creation |
| add generated sources | `onVariants { sources.java?.addGeneratedSourceDirectory(...) }` | provider-aware artifact wiring |
| compute version code lazily | task output provider into variant output | no dynamic config invalidation |
| inspect artifacts | `artifacts.get(...)` / `use(...)` | AGP-supported artifact graph |
| target only release | `selector().withBuildType("release")` | avoids configuring all variants |
| avoid debug BuildConfig churn | static debug field | incremental install speed |

```kotlin
androidComponents {
    onVariants(selector().withBuildType("release")) { variant ->
        val task = tasks.register<GenerateReleaseNotesTask>("generate${variant.name.cap()}Notes") {
            gitTag.set(providers.gradleProperty("releaseTag"))
            output.set(layout.buildDirectory.file("generated/${variant.name}/release-notes.txt"))
        }
        // Wire task provider to the consumer instead of reading the file now.
    }
}
```

### D · Reading a build scan like a staff engineer

| Build scan tab | Question | Decision |
|---|---|---|
| Timeline | What is on critical path? | optimize the path, not total task count |
| Performance | configuration vs execution? | choose config-cache or task-cache work |
| Build cache | which expensive tasks miss? | fix relocatability/determinism |
| Dependencies | resolution slow or conflicted? | lock, pin, reduce repos |
| Tests | which tests dominate? | shard or move stage |
| Infrastructure | CPU/IO/network bottleneck? | runner sizing/cache topology |
| Console logs | warning spam? | fix or suppress narrowly |
| Custom values | variant/branch/CI metadata | compare like with like |

### E · Dependency-management failure drills

| Production symptom | Build graph cause | Command | Fix |
|---|---|---|---|
| duplicate class error | two artifacts provide same class | `dependencies` | exclude one at owner |
| runtime `NoSuchMethodError` | binary-incompatible transitive version | `dependencyInsight` | align with BOM/strict constraint |
| consumer cannot compile library API | library used `implementation` for public type | ABI check | change to `api` or hide type |
| app grows unexpectedly | transitive heavy dependency | APK Analyzer + dependencies | replace/exclude/split feature |
| release crash only | consumer ProGuard missing | merged rules/R8 | add precise consumer rules |
| slow Kotlin compile | huge compile classpath | build scan/Kotlin report | reduce `api`, modularize |
| supply-chain alert | unexpected artifact/checksum | verification metadata | pin/verify source |
| dynamic version changed behavior | `+` or changing module | dependency insight | static version/locking |

### F · Signing and release-operation checklist

| Artifact | Must retain | Why |
|---|---|---|
| AAB/APK | exact uploaded binary | reproducibility/audit |
| mapping.txt | exact R8 mapping | crash deobfuscation |
| native symbols | `.so` symbol files | native crash decoding |
| build scan link | build provenance | later diagnosis |
| dependency lock/verification metadata | graph provenance | supply-chain audit |
| Play edit/release notes | rollout context | incident response |
| keystore backup policy | key continuity | updates require identity |
| upload key rotation doc | recovery | operational security |

### G · R8 keep-rule minimization examples

| Broad rule | Better rule | Reason |
|---|---|---|
| `-keep class com.acme.** { *; }` | keep only DTO fields or reflected ctor | unlock package optimization |
| `-keep class **Activity { *; }` | rely on manifest roots; keep specific reflective members | components already rooted |
| `-dontwarn **` | suppress one optional package | avoid hiding real missing classes |
| keep all enums | keep `valueOf`/names only when reflected | allow enum unboxing |
| keep all Retrofit interfaces | usually no keep needed for Retrofit method calls | annotations may be enough; verify |
| keep all Gson models | use Moshi/kotlinx generated adapters or field-only keeps | avoid blocking methods/classes |

### H · Build cache security model

| Threat | Example | Mitigation |
|---|---|---|
| poisoned remote output | untrusted laptop pushes bad jar | CI-only push, authenticated cache |
| secrets in cache | generated file includes token | never write secrets to outputs |
| cross-branch contamination | incompatible generated ABI reused | key includes inputs/tool versions; avoid hidden inputs |
| oversized network cache | huge outputs downloaded slowly | cache only valuable tasks, monitor hit size |
| stale dependency artifact | mutable repository artifact | verification metadata, locking |

---
## Android build glossary: precise definitions that prevent bad decisions

| Term | Precise definition | Incorrect casual use | Practical consequence |
|---|---|---|---|
| clean build | build after deleting task outputs/state for the project | any build after checkout | useful for CI baseline, poor proxy for daily dev |
| no-op build | same task run twice with no input changes | build that "seems fast" | should have almost no task execution |
| incremental build | build after a small input change | same as build cache | measures invalidation boundaries |
| cache hit | output restored from build cache by key | task skipped for any reason | distinguish `FROM-CACHE` from `UP-TO-DATE` |
| lifecycle task | task with no work that groups dependencies | cacheable aggregate | `assemble` itself usually not cacheable |
| artifact transform | Gradle transform from one artifact variant to another | task in a module | cached separately from project tasks |
| variant attribute | typed dimension used in dependency matching | flavor name only | explains ambiguous variant errors |
| capability | alternative identity a component can provide | dependency group | explains mutually exclusive modules |
| constraint | version recommendation/requirement in resolution | direct dependency | can select versions without adding code |
| platform/BOM | component carrying dependency constraints | bundle | aligns versions across a family |
| lockfile | persisted resolved dependency versions | catalog | reproducibility of resolution result |
| verification metadata | checksums/signatures for artifacts | lockfile | supply-chain integrity, not version selection |
| consumer keep rule | R8 rule packaged by a library for app consumers | app-only proguard file | part of library compatibility contract |
| mapping file | original↔obfuscated symbol mapping | optional report | required for deobfuscation |
| split APK | installable APK piece generated from AAB | dynamic feature only | includes base/config/feature splits |

### Build review checklist for pull requests touching Gradle

| PR change | Reviewer question | Required evidence |
|---|---|---|
| new plugin | configuration-cache compatible? | TestKit test + `help --configuration-cache` |
| new task | inputs/outputs complete? | annotations and no-op run |
| new codegen | deterministic/relocatable? | two-run diff/cache debug |
| new dependency | `api` needed? | public ABI reasoning |
| new processor | KSP available? | library docs/release notes |
| new flavor | variant count impact? | CI matrix update |
| new keep rule | narrow enough? | R8 analyzer screenshot/report |
| new signing config | secrets safe? | env/secret manager only |
| new screenshot tests | stable environment? | golden review process |
| CI workflow change | cache and permissions safe? | successful run + cache policy |

### Command cookbook

| Goal | Command |
|---|---|
| see graph without actions | `./gradlew :app:assembleDebug --dry-run` |
| profile local build | `./gradlew :app:assembleDebug --profile` |
| create build scan | `./gradlew :app:assembleDebug --scan` |
| debug cache key | `./gradlew :app:compileDebugKotlin -Dorg.gradle.caching.debug=true` |
| force execution for comparison | `./gradlew :app:assembleDebug --rerun-tasks` |
| refresh deps only | `./gradlew :app:dependencies --refresh-dependencies` |
| inspect dependency | `./gradlew :app:dependencyInsight --dependency guava --configuration debugRuntimeClasspath` |
| list source sets | `./gradlew :app:sourceSets` |
| build release bundle | `./gradlew :app:bundleRelease` |
| analyze R8 config | `./gradlew :app:analyzeReleaseR8Config` |
| retrace crash | `retrace mapping.txt stacktrace.txt` |
| inspect bundle size | `bundletool get-size total --apks app.apks` |
| verify APK signing | `apksigner verify --verbose app-release.apk` |
| stop daemon | `./gradlew --stop` |
| show daemon status | `./gradlew --status` |

### High-leverage module design for faster builds

| Module smell | Build impact | Refactor |
|---|---|---|
| giant `:app` owns all features | every change recompiles app | split feature/core modules |
| common module exposes all deps as `api` | huge classpaths | move impls behind interfaces |
| annotation processors in every module | codegen everywhere | isolate DI/Room boundaries |
| resources shared through app module | resource recompilation | design-system/resource modules |
| variant logic copied | drift and config cost | convention plugins |
| generated code checked in | noisy diffs/conflicts | generate under build dir |
| release-only behavior untested | production bugs | minified staging variant |
| flavor per customer | variant explosion | runtime config unless true artifact difference |

### Build-cache value estimation

| Task type | Cache value | Notes |
|---|---|---|
| Kotlin compile | high | CPU-heavy, classpath-sensitive |
| Java compile | high | usually cacheable |
| KSP codegen | high if deterministic | processor-dependent |
| Android resource linking | medium/high | variant/resource-sensitive |
| R8 | high but large | release cache can be valuable in CI |
| unit tests | depends | cache only deterministic tests |
| lint | medium/high | can be expensive; inputs broad |
| copy/zip | low | often faster to run than download |
| upload/publish | never | side-effecting |

---
## Failure-mode laboratory for Gradle, R8, and delivery

### Lab 1 · `println` runs on every build
- **Symptom:** developers see log spam even for `./gradlew help`.
- **Mechanism:** the statement is in configuration, not execution.
- **Classes/APIs:** build script body, `Project`, task registration.
- **Diagnosis:** run `help --scan` and inspect configured projects.
- **Fix:** move work into `tasks.register { doLast { ... } }`.
- **Caveat:** task configuration blocks can still run when the task is realized.

### Lab 2 · `tasks.create` makes sync slow
- **Symptom:** adding a plugin creates hundreds of tasks during sync.
- **Mechanism:** eager task realization bypasses task configuration avoidance.
- **Classes/APIs:** `TaskContainer.create`, `TaskContainer.register`, `TaskProvider`.
- **Diagnosis:** build scan configuration timeline.
- **Fix:** use `tasks.register` and wire providers.
- **Caveat:** calling `provider.get()` realizes the task.

### Lab 3 · cache miss from absolute path
- **Symptom:** CI agents never share generated-source outputs.
- **Mechanism:** output embeds `D:\agent\_work\...` or `/home/runner/...`.
- **Classes/APIs:** `@PathSensitive`, output renderer.
- **Diagnosis:** compare output bytes; enable cache debug.
- **Fix:** write relative paths or omit path.
- **Caveat:** compiler diagnostics may legitimately need absolute paths, so cacheability depends on task type.

### Lab 4 · cache miss from `BuildConfig` timestamp
- **Symptom:** every debug install rebuilds resources/manifests.
- **Mechanism:** dynamic scalar input changes every invocation.
- **Classes/APIs:** AGP `BuildConfig` generation, Variant API.
- **Diagnosis:** build scan shows changed input property.
- **Fix:** static debug values; lazy release-only version computation.
- **Caveat:** release artifacts may still require real version metadata.

### Lab 5 · remote cache restores wrong generated file
- **Symptom:** generated registry misses a route after cache hit.
- **Mechanism:** generator read an undeclared source directory.
- **Classes/APIs:** custom task inputs, file collections.
- **Diagnosis:** disable cache with `--rerun-tasks`; compare outputs.
- **Fix:** declare every input directory/file and include deletes.
- **Caveat:** wrong cache hits are task bugs, not cache bugs.

### Lab 6 · configuration cache reports `Task.project` usage
- **Symptom:** `Invocation of Task.project at execution time is unsupported`.
- **Mechanism:** task action reaches back into configuration model.
- **Classes/APIs:** `DefaultTask.project`, `ProjectLayout`, injected services.
- **Diagnosis:** configuration-cache HTML report.
- **Fix:** capture `layout`, providers, and services as task properties.
- **Caveat:** simple examples online often violate this.

### Lab 7 · dependency conflict causes runtime crash
- **Symptom:** `NoSuchMethodError` only on one flavor.
- **Mechanism:** variant-specific dependency graph selected newer/older transitive artifact.
- **Classes/APIs:** Gradle resolution engine, attributes, constraints.
- **Diagnosis:** `dependencyInsight` for both flavor runtime classpaths.
- **Fix:** BOM/platform/strict constraint or align direct dependency.
- **Caveat:** forcing can hide deeper incompatibility.

### Lab 8 · KSP becomes non-incremental
- **Symptom:** `kspDebugKotlin` processes everything after small change.
- **Mechanism:** processor is aggregating or reports non-incremental mode.
- **Classes/APIs:** KSP processor incremental metadata.
- **Diagnosis:** KSP logs and build scan task inputs.
- **Fix:** update processor, isolate annotation usage, or accept cost.
- **Caveat:** some processors are inherently aggregating.

### Lab 9 · release-only Gson crash
- **Symptom:** DTO fields null only in release.
- **Mechanism:** R8 renamed fields used reflectively by Gson.
- **Classes/APIs:** R8 graph, keep rules, Gson reflection.
- **Diagnosis:** minified reproduction, mapping, analyzer.
- **Fix:** generated adapter or field-only keep rule.
- **Caveat:** keep-all DTO packages blocks optimization.

### Lab 10 · `-dontwarn` hides missing class
- **Symptom:** release passes build but crashes when optional path executes.
- **Mechanism:** warning suppression did not provide class or keep members.
- **Classes/APIs:** R8 missing-class diagnostics.
- **Diagnosis:** remove suppression and inspect real warning.
- **Fix:** add dependency, guard code path, or precise optional suppression.
- **Caveat:** `-dontwarn` should be rare and documented.

### Lab 11 · AAB language split breaks locale switch
- **Symptom:** user switches language but strings remain English.
- **Mechanism:** locale resources were not delivered in installed language split.
- **Classes/APIs:** bundle config, Play splits, per-app locales.
- **Diagnosis:** bundletool device APK set inspection.
- **Fix:** adjust language split policy or request/install language resources.
- **Caveat:** disabling splits increases download size.

### Lab 12 · dynamic feature class not found
- **Symptom:** `ClassNotFoundException` before feature install finishes.
- **Mechanism:** app referenced split code before SplitInstall reached installed state.
- **Classes/APIs:** `SplitInstallManager`, `SplitCompat`.
- **Diagnosis:** log install state transitions.
- **Fix:** gate navigation until installed; handle failure/cancel.
- **Caveat:** test with bundletool/Play-like delivery.

### Lab 13 · custom lint rule not reaching consumers
- **Symptom:** app module sees rule, downstream consumers do not.
- **Mechanism:** used `lintChecks` instead of `lintPublish` in library.
- **Classes/APIs:** Android Lint packaging, AAR metadata.
- **Diagnosis:** inspect published AAR/lint jar.
- **Fix:** use `lintPublish(project(":lint"))`.
- **Caveat:** shipped lint rules are public tooling API.

### Lab 14 · CI cache is slower than no cache
- **Symptom:** remote downloads dominate small tasks.
- **Mechanism:** low-value outputs are larger than recomputation cost.
- **Classes/APIs:** build cache backend, task outputs.
- **Diagnosis:** scan cache transfer time vs execution time.
- **Fix:** tune cacheable tasks/backend; focus on critical path.
- **Caveat:** high hit rate is not the same as high value.

### Lab 15 · signing works locally but not in CI
- **Symptom:** release task cannot load keystore.
- **Mechanism:** local path/password assumptions not present on runner.
- **Classes/APIs:** `signingConfigs`, providers, CI secrets.
- **Diagnosis:** print non-secret presence flags; inspect CI environment.
- **Fix:** use env vars/secret files provisioned by CI.
- **Caveat:** never echo secret values or commit keystores.

### Lab 16 · Android resources invalidate too broadly
- **Symptom:** editing a leaf module resource relinks app unexpectedly.
- **Mechanism:** transitive R/resource dependency exposure.
- **Classes/APIs:** AGP non-transitive R, resource merging.
- **Diagnosis:** Build Analyzer resource tasks.
- **Fix:** use non-transitive R, modular resources, avoid app-wide resource access.
- **Caveat:** migrations may require code changes to reference owning module resources.

### Lab 17 · plugin repository order slows resolution
- **Symptom:** plugin resolution hits unnecessary remote repositories.
- **Mechanism:** Gradle checks repositories in declaration order.
- **Classes/APIs:** `pluginManagement.repositories`.
- **Diagnosis:** build scan dependency/plugin resolution.
- **Fix:** put `google()`/`mavenCentral()` before `gradlePluginPortal()` for Android-heavy builds.
- **Caveat:** custom plugins may require internal repos first.

### Lab 18 · artifact transform repeats
- **Symptom:** same dependency transform appears in every build.
- **Mechanism:** transform parameters or implementation classpath changes.
- **Classes/APIs:** Gradle artifact transforms.
- **Diagnosis:** build scan transforms tab.
- **Fix:** stabilize transform params and build-logic classpath.
- **Caveat:** some transforms are intentionally variant-specific.

### Lab 19 · R8 analyzer score is low
- **Symptom:** shrinking/optimization/obfuscation scores are poor.
- **Mechanism:** broad keep rules constrain graph rewrites.
- **Classes/APIs:** R8 Configuration Analyzer.
- **Diagnosis:** inspect keep-rule impact and subsumed rules.
- **Fix:** replace broad rules with reflective member-only keeps.
- **Caveat:** test affected dynamic access after narrowing.

### Lab 20 · build scan shows configuration cache disabled
- **Symptom:** every invocation configures projects.
- **Mechanism:** property not enabled or incompatible tasks/plugins fail storage.
- **Classes/APIs:** Gradle configuration cache problem report.
- **Diagnosis:** `--configuration-cache-problems=warn`.
- **Fix:** migrate reported patterns and enable in `gradle.properties`.
- **Caveat:** do not ignore warnings forever; make CI strict once clean.

---
## Release-build artifact anatomy

| Artifact | Produced by | Contains | Validate with |
|---|---|---|---|
| `classes.jar` | Kotlin/Java compile | JVM bytecode before dex/R8 | jar listing, ABI tools |
| generated KSP sources | KSP task | Kotlin/Java generated code | `build/generated/ksp` |
| merged manifest | manifest merger | final permissions/components/placeholders | manifest report |
| merged resources | AGP resource merge | resource table inputs | resource merge report |
| linked resources | AAPT2 | compiled resource table | APK Analyzer |
| dex files | D8/R8 | Dalvik bytecode | APK Analyzer |
| native libs | packaging task | ABI-specific `.so` | APK Analyzer, page-size audit |
| mapping.txt | R8 | obfuscation map | retrace |
| seeds/usage | R8 | kept/removed code | R8 outputs |
| AAB | bundle task | base/features/assets/metadata | bundletool |
| APK splits | bundletool/Play | installable split set | `install-apks` |
| lint report | lint task | static analysis findings | HTML/XML report |
| test report | test tasks | JUnit XML/HTML | CI test UI |
| build scan | Gradle enterprise service | timeline/cache/deps/tests | scan URL |

### End-to-end release verification script
```bash
./gradlew :app:clean :app:bundleRelease :app:analyzeReleaseR8Config --scan
bundletool build-apks --bundle app/build/outputs/bundle/release/app-release.aab --output app-release.apks
bundletool get-size total --apks app-release.apks
bundletool install-apks --apks app-release.apks
retrace app/build/outputs/mapping/release/mapping.txt crash.txt
```

### What to inspect before rollout
| Check | Why |
|---|---|
| versionCode monotonic | Play update requirement |
| signing identity | update continuity |
| targetSdk/compileSdk | policy and platform behavior |
| mapping upload | crash diagnosis |
| R8 analyzer broad rules | size/startup opportunity |
| native symbols/page size | native crash/load safety |
| split install smoke | AAB delivery confidence |
| app startup benchmark | release performance |
| dependency verification | supply-chain confidence |
| Play pre-launch report | device smoke signal |

### Staff-level heuristics
- Optimize the critical path, not the longest individual task if it runs in parallel.
- Treat build logic as production code: tests, reviews, ownership, changelog.
- Prefer deleting variants and dependencies over caching unnecessary work.
- Do not let release-only behavior be first tested by users.
- Remote cache is an infrastructure system; monitor hit rate, transfer time, errors, and trust boundaries.
- Build correctness beats build speed; never hide a task input just to get a cache hit.
- If a build fix requires deleting `~/.gradle`, you have not found the cause yet.
- If a keep rule fixes a crash but drops analyzer scores sharply, narrow it before merging.
- If CI needs `clean` every run, investigate stale outputs or incorrect task declarations.
- If a plugin requires `afterEvaluate`, assume it is legacy until proven otherwise.

---
## Build incident runbook: questions to answer before changing the build

| # | Question | Evidence | Common action |
|---|---|---|---|
| 1 | Is the regression configuration or execution? | scan timeline | config cache vs task work |
| 2 | Did Gradle/AGP/Kotlin/JDK change? | wrapper/catalog diff | compare tool versions |
| 3 | Did build-logic change? | included-build diff | expect task implementation key changes |
| 4 | Did a dependency graph change? | lockfile/dependencyInsight | align or roll back |
| 5 | Did a variant dimension expand? | task count/sourceSets | disable or split CI matrix |
| 6 | Did annotation processing expand? | KAPT/KSP task duration | migrate/isolate processors |
| 7 | Did R8 rules broaden? | analyzer scores | narrow keep rules |
| 8 | Did CI runner shape change? | CPU/RAM/disk metrics | right-size runner/JVM |
| 9 | Did remote cache hit but slow? | transfer metrics | disable low-value outputs |
| 10 | Did configuration cache stop storing? | problems report | fix incompatible code |
| 11 | Did dependency repository order change? | resolution timing | reorder repos |
| 12 | Did tests move stages? | CI workflow diff | retier/shard |
| 13 | Did signing inputs change? | secret presence flags | fix CI secret provisioning |
| 14 | Did bundle splits change? | bundletool diff | update delivery tests |
| 15 | Did native artifacts change? | APK Analyzer | validate ABI/page size |

### Minimal reproducible build bug template
- **Requested task:** exact Gradle command.
- **Variant:** build type/flavors and target module.
- **Expected avoidance:** up-to-date, local cache, remote cache, or configuration cache.
- **Actual outcome:** executed, missed, failed, or wrong output.
- **Tool versions:** Gradle, AGP, Kotlin, JDK, Android SDK/NDK.
- **Relevant inputs:** changed files, env vars, Gradle properties.
- **Scan/profile:** link or report path.
- **A/B result:** with and without `--rerun-tasks` or configuration cache.
- **Suspected plugin/task:** task path and implementation class.
- **Safety concern:** could this produce wrong artifacts, not merely slow builds?

### Staff principle
If a build problem cannot be explained in terms of lifecycle phase, graph edge, declared input, output determinism, dependency resolution, or tool version, keep investigating. Gradle failures look mysterious only until you locate the layer.

---
## Final build sanity matrix

| Area | Green signal | Yellow signal | Red signal |
|---|---|---|---|
| lifecycle | configuration cache reused | warnings remain | configuration fails to store |
| tasks | second run up-to-date | some expected misses | task always runs without reason |
| remote cache | CI pushes, devs read | low-value hits | untrusted push or wrong outputs |
| dependencies | locked/aligned | manual force | dynamic versions |
| variants | minimal matrix | documented exceptions | flavor explosion |
| KSP | isolating/incremental | aggregating accepted | KAPT everywhere by inertia |
| R8 | precise rules | broad temporary rule | package-wide permanent keeps |
| delivery | bundletool tested | universal APK only | Play-only bug untested |
| signing | CI secrets | local manual step | committed secret |
| lint | actionable baseline | noisy warnings | disabled globally |
| CI | tiered checks | slow PRs | clean everything always |

### One-page senior summary
- Gradle performance is mostly work avoidance: avoid configuration, avoid task execution, avoid broad recompilation, avoid repeated dependency resolution.
- Correct work avoidance depends on complete inputs, deterministic outputs, stable classpaths, and compatible plugins.
- Android adds multiplicative pressure through variants, resources, annotation processing, dexing, R8, signing, and split delivery.
- Convention plugins are not ceremony; they are the control plane for a large Android repo.
- R8 rules are executable release policy. Treat them as code, review them, test them, and measure their optimization cost.
- AAB is not "an APK with a new extension"; it is a bundle from which installable split APKs are derived.
- The fastest CI pipeline is not the one that runs least; it is the one that spends expensive checks at the right risk tier.
- The safest cache is one whose producer is trusted and whose task inputs are correct.
- If you cannot explain a build result from the graph and inputs, do not merge the build change yet.

---
## Closing diagnostic mantra

- Name the phase.
- Name the task.
- Name the input.
- Name the output.
- Name the tool version.
- Then change exactly one variable and measure again.

---

## Precise definitions and end-to-end internals

**In one line:** build words such as "cache", "incremental", "compatible", and "optimized" are precise contracts, not vibes.

| Term | Precise definition | Informal gloss | Senior caveat |
|---|---|---|---|
| Incremental build | Re-executes only tasks whose declared inputs/outputs or dependencies changed | "Don't rebuild the world" | Only correct if tasks declare inputs completely |
| Up-to-date check | Local comparison between current task input/output snapshots and previous execution history | "Skip because I already did this here" | Not shared across machines |
| Build cache | Content-addressed reuse of task outputs for matching cache keys | "Skip because someone did identical work" | Requires deterministic, relocatable outputs |
| Configuration cache | Serialized configuration result and task graph | "Skip configuring projects" | Broken by execution-time project access and mutable build state |
| Idempotent task | Re-running with same inputs produces same observable outputs without extra side effects | "Safe to repeat" | Network uploads and mutable remote state are usually not idempotent |
| Source compatibility | Existing source still compiles against a new API | "Call sites compile" | Kotlin defaults/inline functions complicate this |
| Binary compatibility | Existing compiled bytecode links against a new artifact without recompilation | "Old APK/module still links" | Public ABI changes invalidate downstream compilation/cache keys |
| AOT / JIT / interpreted | Ahead-of-time compiled, just-in-time compiled, or executed by interpreter | "How code becomes machine code" | Debug/benchmark/release behave differently; ART profiles matter |

### Gradle task execution walk-through
1. You run `./gradlew :app:assembleRelease`.
2. The daemon receives the request or a new daemon starts with `org.gradle.jvmargs`.
3. Initialisation evaluates `settings.gradle.kts`, resolves plugin management, and includes composite builds such as `build-logic`.
4. Configuration applies plugins. AGP registers variant-aware tasks; convention plugins call `AndroidComponentsExtension.beforeVariants` before task creation and `onVariants` to wire artifacts.
5. Gradle selects the DAG from requested tasks and dependencies. `dependsOn` adds edges; `mustRunAfter` only constrains ordering if both nodes exist.
6. For each task, Gradle fingerprints declared scalar inputs, file snapshots, normalized paths, classpaths, task implementation, and relevant tool versions.
7. If local history matches, the task is `UP-TO-DATE`; otherwise Gradle checks local/remote build cache for the computed key.
8. If no cache hit exists, task actions execute through Gradle workers/services, outputs are written, and cacheable outputs are stored.

### R8 release build walk-through
1. AGP collects program classes, library classes, manifests, resources, desugared bytecode, default rules, app rules, and library consumer rules.
2. R8 builds an application graph of classes, methods, fields, annotations, call edges, and keep constraints.
3. Reachability starts from roots: manifest components, kept classes/members, reflective/JNI/serialization entry points, and tool-known framework callbacks.
4. Shrinking removes unreachable graph nodes; optimization rewrites reachable nodes with inlining, class merging, enum unboxing, outlining, and devirtualization where keep constraints allow.
5. Obfuscation renames symbols not protected by rules; dexing emits `.dex`; mapping and configuration-analyzer reports are written.
6. A release crash is diagnosed by retracing with the exact `mapping.txt`, checking whether a missing class/member was shrunk/renamed, then narrowing keep rules rather than adding package-wide keeps.

### AAB delivery walk-through
1. `bundleRelease` packages base module, dynamic features, resources, native libraries, manifest metadata, and bundle config.
2. Play or `bundletool` reads the target device spec: ABI, density, language, SDK, features.
3. It emits a base split plus config splits and feature splits; Play signs delivered APKs with the app signing key.
4. At runtime, on-demand feature requests flow through `SplitInstallManager`; app code must handle pending, installed, failed, canceled, and requires-user-confirmation states.

---

## 🧩 Design patterns in play

```mermaid
flowchart LR
  Plugin[Convention Plugin] --> Project[Gradle Project]
  Project --> Tasks[Task graph DAG]
  Tasks --> Cache[Build Cache]
  AndroidComponents[AGP Variant API] --> Variants[Variant builders/variants]
  R8Rules[Keep rules] --> R8[R8 optimizer]
```

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Gradle task action | [**Command**](../android-design-patterns/05-behavioral-patterns.md#command) ✅ | A task encapsulates executable build work and Gradle invokes it later from the graph | Command = `Task`/`@TaskAction`; Invoker = Gradle execution engine; Receiver = filesystem/compiler/tool; Client = plugin/build script registering task |
| Task graph | **DAG scheduler** 🟡, not classic GoF | Dependencies form a directed acyclic graph rather than an object pattern | Node = `Task`; Edge = `dependsOn`/input producer; Owner = `TaskExecutionGraph`; direction is consumer depends on producer |
| `Provider<T>` / `Property<T>` | [**Proxy / Lazy Value**](../android-design-patterns/04-structural-patterns.md#proxy) 🟡 | The object stands in for a value that may be computed later and carries dependency metadata | Proxy = `Provider`; Real value = file/string/artifact; Owner = Gradle model; Consumer maps/flatMaps without forcing value |
| Convention plugin | [**Template Method**](../android-design-patterns/05-behavioral-patterns.md#template-method) + [**Strategy**](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | The plugin fixes project setup steps while allowing extension properties to vary behavior | Template = `Plugin.apply`; Hooks/config = extension `Property<T>`; Context = `Project`; Strategies = user-supplied options/actions |
| AGP Variant API | [**Observer**](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | Build logic registers callbacks for variant creation events; AGP owns lifecycle | Subject = `AndroidComponentsExtension`; Observer callbacks = `beforeVariants`/`onVariants`; Event payload = variant builder/variant |
| Dependency variant matching | [**Strategy**](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Attribute schema and compatibility/disambiguation rules choose a candidate variant | Context = resolution engine; Strategy = attribute matching rules; Candidate Products = component variants |
| Build cache | **Memoization** 🟡, not GoF | Task outputs are reused by content-derived key | Key = normalized inputs + implementation; Value = output archive; Owner = local/remote cache backend |
| R8 keep rules | [**Interpreter**](../android-design-patterns/05-behavioral-patterns.md#interpreter) 🟡 | Rule language is parsed and evaluated against program graph nodes | Grammar = keep-rule syntax; Context = class graph; Expression = parsed rule; Result = keep constraints |
| Lint detector | [**Visitor**](../android-design-patterns/05-behavioral-patterns.md#visitor) ✅ | Detectors visit UAST/resource/manifest nodes without changing node classes | Visitor = `Detector`/scanner; Elements = UAST/PSI/XML nodes; Object structure = lint driver |
| `BitmapFactory`-style build naming warning | **not Factory Method despite name** | Static `Factory` classes often just expose static creation functions | Creator subclass hook is absent; do not infer GoF Factory Method from naming alone |

---

## 🎤 Senior-level questions

**Q: Why does Gradle split builds into initialisation, configuration, and execution instead of just running build scripts top-to-bottom?**  
**A:** The split lets Gradle build a model before deciding which work is needed. `settings.gradle.kts` discovers projects and included builds; `Plugin<Project>.apply` registers tasks/extensions; only the selected `@TaskAction`s execute. This enables task configuration avoidance, configuration cache, and parallel DAG execution. The caveat is that build authors must keep configuration code side-effect-free and cheap; a top-level Git call still runs before Gradle can skip anything.

**Q: A no-op Android build still spends 40 seconds before any task executes. How do you diagnose it?**  
**A:** Start with `./gradlew help --scan` or `--profile` to isolate configuration time from task execution. Look for eager `tasks.create`, `subprojects {}` blocks, dependency resolution during configuration, file walking, `afterEvaluate`, and plugin code calling `.get()` on providers. Then enable configuration cache with `--configuration-cache-problems=warn` and fix reported project access or mutable state. The mechanism is configuration reuse; the caveat is that incompatible plugins may need upgrades or isolation.

**Q: Why is `api` vs `implementation` one of the biggest Android build-speed levers?**  
**A:** `api` puts a dependency on the consumer compile classpath, so ABI changes in that dependency can invalidate downstream compilation. `implementation` keeps the dependency internal to the producing module's compile/runtime graph, reducing classpath size and enabling ABI-based recompilation avoidance. In multi-module Android apps, classpath breadth directly affects Kotlin compilation and cache keys. The caveat is binary compatibility: if your public signatures expose a type, hiding it behind `implementation` breaks consumers.

**Q: A task is cacheable locally but misses remote cache on every CI agent. What do you check?**  
**A:** Enable `-Dorg.gradle.caching.debug=true` and compare cache key inputs in a build scan. Look for absolute checkout paths in generated output, timestamps, hostnames, environment variables, file ordering, incorrect `PathSensitivity`, and tool version differences. Remote cache reuse requires relocatable deterministic outputs for identical declared inputs. The caveat is that some tasks are intentionally non-cacheable because they have side effects or machine-specific outputs.

**Q: Why does KAPT tend to be slower than KSP?**  
**A:** KAPT adapts Kotlin to Java annotation processing by generating Java stubs, then running javac processors, then compiling Kotlin with generated sources. Stub generation is expensive and loses Kotlin semantics such as nullability and suspend shapes. KSP processors read Kotlin symbols directly through the KSP API and can declare isolating/aggregating incremental behavior. The caveat is processor support: an unsupported or aggregating KSP processor can still be a bottleneck.

**Q: A release build crashes with `NoSuchMethodException`, but debug works. Diagnose it.**  
**A:** Treat it as an R8 reachability/renaming problem until proven otherwise. Reproduce with a minified release-like variant, retrace using the exact `mapping.txt`, and inspect whether the constructor or method was shrunk, optimized away, or renamed while reflection expected it. Use R8 Configuration Analyzer and narrow keep rules such as `-keepclassmembers` rather than package-wide `-keep`. The caveat is that `-dontwarn` may hide missing optional classes but will not preserve reflective members.

**Q: Why did Play move Android distribution from universal APKs to AABs?**  
**A:** Device fragmentation makes universal APKs inefficient: every device receives all ABIs, densities, languages, and optional features. AAB lets Play or `bundletool` generate a device-specific set of split APKs from one publishing artifact. The participants are base module, config splits, feature splits, and Play signing. The caveat is delivery state: language splits, on-demand features, and asset packs must be tested as delivered, not only through debug APK installs.

**Q: A per-app locale works in debug APK but fails after Play delivery. What is likely wrong?**  
**A:** Language splits may mean the selected locale's resources were not installed on the device. Debug/universal APKs often contain every language, masking the issue. Inspect the delivered split set with bundletool or Play Console and evaluate `android.bundle { language { enableSplit } }` policy for your locale strategy. The caveat is size: disabling language splits increases download size, so choose deliberately.

**Q: Why should custom Android build logic use `AndroidComponentsExtension` rather than `applicationVariants`?**  
**A:** `AndroidComponentsExtension.beforeVariants` and `onVariants` are designed for lazy, variant-aware, configuration-cache-compatible wiring. The old `applicationVariants` API exposed mutable variant internals late in configuration and encouraged eager task creation. With AGP 8/9, the supported API lets plugins disable variants before tasks exist and wire artifacts through providers. The caveat is that exact AGP APIs evolve, so plugin code needs integration tests across supported AGP versions.

**Q: Build cache hit rate is high, but wall-clock time barely improved. Why?**  
**A:** The critical path may be dominated by non-cacheable tasks, configuration time, dependency resolution, test execution, or large cache downloads. Build scans show whether hits occur on tasks that matter or only on cheap tasks. Remote cache can also be slower than local execution for large outputs with low network throughput. The fix is to optimize the critical path, not maximize raw hit percentage.

---
## ✅ Best practices checklist

- [ ] Keep configuration cheap; move work into tasks.
- [ ] Prefer `tasks.register` and Provider APIs.
- [ ] Enable configuration cache and fix warnings.
- [ ] Enable local build cache; let trusted CI push remote cache.
- [ ] Declare complete task inputs/outputs and deterministic outputs.
- [ ] Use included-build convention plugins for repeated policy.
- [ ] Use the AGP Variant API, not legacy variant mutation.
- [ ] Centralize versions in `libs.versions.toml`.
- [ ] Use `implementation` by default; reserve `api` for public ABI.
- [ ] Use BOMs/platforms for aligned dependency families.
- [ ] Migrate supported processors from KAPT to KSP/KSP2.
- [ ] Keep variant dimensions minimal and disable unused variants.
- [ ] Never commit signing secrets, keystores, or Play credentials.
- [ ] Validate minified release-like builds before shipping.
- [ ] Retain and upload every release's `mapping.txt`.
- [ ] Use R8 Configuration Analyzer to shrink broad keep rules.
- [ ] Ship library consumer rules only when required.
- [ ] Run lint/static analysis with baselines that shrink over time.
- [ ] Use build scans as the default build-performance diagnostic.
- [ ] Do not routinely run `clean`, `--refresh-dependencies`, or `--rerun-tasks`.

**Previous:** [15 · Crashes, ANRs & Observability →](15-crash-anr-and-observability.md)

**Next:** [17 · Testing Strategy →](17-testing.md)













