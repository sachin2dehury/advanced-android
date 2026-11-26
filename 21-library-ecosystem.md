# 21 · The Library Ecosystem

> Every dependency you add is code you did not write, cannot review continuously, and must ship, shrink, secure and eventually delete. Library choice is architecture choice wearing an `implementation(...)` disguise.

**In this chapter:**
[How to evaluate a library](#how-to-evaluate-a-library) ·
[Category decision tables](#category-decision-tables) ·
[CameraX](#camerax) ·
[Media3 / ExoPlayer](#media3--exoplayer) ·
[Apollo GraphQL](#apollo-graphql) ·
[Stetho](#stetho) ·
[Chucker & network debugging](#chucker--network-debugging) ·
[Timber & LeakCanary](#timber--leakcanary) ·
[Lottie](#lottie) ·
[Accompanist](#accompanist) ·
[RxJava / RxAndroid](#rxjava--rxandroid) ·
[Arrow](#arrow) ·
[Date & time libraries](#date--time-libraries) ·
[UI & misc libraries](#ui--misc-libraries) ·
[Build & quality tooling as dependencies](#build--quality-tooling-as-dependencies) ·
[Supply-chain hygiene](#supply-chain-hygiene) ·
[Starter stacks](#starter-stacks) ·
[Precise definitions](#precise-definitions) ·
[Design patterns in play](#-design-patterns-in-play) ·
[Senior-level questions](#-senior-level-questions) ·
[Best practices checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Adding a Gradle dependency to an Android app is like **welding a third-party engine module onto a submarine before welding the hull shut**. On a web server, if a library has a bug or security flaw, you swap it and redeploy in five minutes. On Android, your APK is statically linked, shrunk by R8, signed, and shipped to millions of devices that may not update for months. Even worse, libraries can smuggle hidden passengers aboard via **AAR manifest merging** — a "simple logging helper" can register a `<provider>` that executes on the main thread before your `Application.onCreate()` even starts, or a transitive dependency can silently upgrade `OkHttp` across your entire app because Gradle's conflict resolver always picks the **highest** version number.

Before evaluating individual libraries, orient yourself with the five rules that govern modern Android dependency architecture:

| Core question | Modern 2026 default | Why this rule exists |
|---|---|---|
| **Platform / AndroidX vs third-party?** | **AndroidX / Platform first** (`CameraX`, `Media3`, `Room`, `DataStore`, `java.time` desugaring) | AndroidX is tested against upcoming `targetSdk` releases before the OS ships; third-party gap-fillers (`ThreeTenABP`, `Accompanist` graduates, `ButterKnife`) eventually archive |
| **How do I isolate vendor/library churn?** | Declare with `implementation` (never `api` unless in public signature) + wrap behind a thin domain interface | Keeps transitive types off consumers' compile classpaths and lets you delete or swap the library in one module |
| **Camera2 vs CameraX?** | **CameraX** (`ProcessCameraProvider` + `Preview` / `ImageCapture` / `ImageAnalysis`) | Camera2 exposes raw per-device HAL quirks; CameraX binds declaratively to `Lifecycle` and ships lab-tested OEM quirk workarounds |
| **`MediaPlayer` vs Media3 / ExoPlayer?** | **Media3 (`androidx.media3`)** + `MediaSessionService` | `MediaPlayer` is frozen in the OS image; Media3 ships in your APK with adaptive streaming (DASH/HLS), `LoadControl`, and a unified `Player` interface across processes |
| **How do I prevent supply-chain & classpath drift?** | `libs.versions.toml` + convention plugins + `dependency-guard` + `dependency-analysis` | Turns invisible transitive upgrades and unused dependencies into explicit, reviewable PR diffs |

> **Honesty tags used throughout:** ✅ canonical · 🟡 approximate · 🔵 legacy/historical · 🔴 deprecated or archived · 🧪 experimental · 🟢 do this · 🟠 depends · 🔺 rarely correct.

---

## How to evaluate a library

### 1 · In one line

A repeatable scorecard — maintenance, bus factor, API stability, binary weight, transitive graph, R8 friendliness, KMP/Compose support, testability, licence, supply chain — applied with one default: **prefer the platform or AndroidX solution unless the candidate clearly loses nothing and wins something concrete**.

### 2 · The problem it solves

The 2013–2016 Android stack was assembled from ActionBarSherlock, Volley, Otto, EventBus, RoboGuice, ButterKnife, Dagger 1, Picasso, IcePick and `android-async-http`. Every one of those is now archived, superseded, or absorbed into the platform. Teams that adopted them freely spent 2018–2022 migrating, and the migrations were not mechanical: ButterKnife's generated `R2` constants leaked into annotations, Otto's global bus hid lifecycle bugs, RoboGuice's runtime reflection broke under R8.

The pain had a hard edge that made it unignorable: the **64K method-reference limit per dex file**. Adding one convenience library could push an app over the limit and break the build outright, so "just add a dependency" was a budgeted decision long before anyone used the words *supply chain*. Multidex removed the build failure but not the cost — it moved it to cold start and APK size.

The second, quieter pain: on Android **you cannot ship a runtime**. A server can upgrade a library and redeploy; an Android app statically links every dependency into the APK it already shipped to 40 million devices. A CVE in a transitive JSON parser is a full release cycle plus staged rollout plus the tail of users who never update.

### 3 · Why it was designed this way

The trade-off is **velocity now against migration cost later**, and the constraint that forces a scorecard rather than taste is that a dependency's cost is not paid at adoption time. At adoption time a library is one line and a demo that works. The cost arrives when `targetSdk` changes, when Kotlin's compiler changes, when R8 gets more aggressive, when a maintainer stops answering, or when the security team asks which of your 340 transitive artifacts contain a known CVE.

AndroidX exists as the answer to the same constraint from Google's side: the platform ships once a year but apps ship weekly, so behaviour that must evolve fast was pulled *out* of the framework and into versioned libraries the app controls. That is exactly why "prefer AndroidX" is a defensible default rather than corporate loyalty — AndroidX is the code Google has committed to keeping compatible with the next `targetSdk`, and it is tested against the platform before the platform ships.

### 4 · 🏗️ How it works internally

What actually happens between typing a coordinate and shipping it:

1. **Resolution.** Gradle fetches the module's Gradle Module Metadata (or POM) and selects a *variant* for your configuration — for an app that is usually `releaseRuntimeElements`. Variant selection is why a library can ship different bytecode to JVM, Android and `commonMain` consumers.
2. **Conflict resolution.** When two paths in the graph demand different versions, Gradle picks **the highest**, not the nearest. A 30 KB analytics helper that declares `okhttp:4.9.0` cannot downgrade you, but one declaring `okhttp:5.x` silently upgrades the HTTP stack for the entire app.
3. **AAR unpacking.** An `.aar` contributes far more than `classes.jar`: `res/` (merged into your resource table, so ID collisions and theme attribute clashes are possible), `AndroidManifest.xml`, `proguard.txt` (consumer keep rules), `jni/<abi>/*.so`, and `assets/`.
4. **Manifest merger.** The library's manifest entries are merged into yours. This is how a "logging library" ends up owning a `<provider>` that runs before `Application.onCreate()` — `androidx.startup`'s `InitializationProvider` is the well-behaved version of this pattern, and many libraries ship their own. `tools:node="remove"` is the escape hatch.
5. **Desugar + dex.** D8 desugars language and library APIs, then dexes. Native `.so` files must be **16 KB page aligned** to load on current devices.
6. **Shrink.** R8 runs with your rules *unioned with every consumer `proguard.txt` in the graph*. One transitive `-keep class com.vendor.** { *; }` disables shrinking, inlining and renaming for that whole package — invisible unless you read the merged configuration.
7. **Runtime.** Their code is now your process. Their `StrictMode` violation is your ANR; their unbounded thread pool is your memory; their crash is your Play Vitals number.

| Question | What to inspect | Good signal | Red flag |
|---|---|---|---|
| Maintained? | Release cadence relative to Kotlin/AGP/`targetSdk` bumps | A release within weeks of a major baseline change | Last release predates Kotlin 2.0 or `targetSdk` 36 |
| Issue tracker healthy? | Regression handling, not raw open count | Maintainers triage crashes and document workarounds | Crash/build issues sitting unanswered for a year |
| Bus factor | Number of people who can merge and release | Org-backed, or several active maintainers | One personal account holding release keys |
| API stability | SemVer discipline, deprecation windows, migration guides | Breaking changes land in majors with a written migration | Silent behaviour changes in patch releases |
| Binary size & method count | APK Analyzer DEX view, `.so` presence | Small pure-Kotlin/JVM artifact, optional feature modules | Monolithic artifact, native engines you never call |
| Transitive weight | `dependencyInsight` on the runtime classpath | Few, current, widely shared transitives | Drags in old Guava, old OkHttp, a second JSON parser |
| R8 friendliness | Consumer `proguard.txt`, reflection, `ServiceLoader` | Codegen instead of reflection; narrow, commented keep rules | Broad `-keep class **`, string-based class lookup |
| Compose support | First-party composables and state model | Lifecycle-aware, state-hoisting-friendly APIs | Requires a retained Fragment or a static global View |
| KMP support | Published `commonMain` targets | Documented target matrix incl. iOS/JVM | JVM-only in a codebase moving logic to `commonMain` |
| Testability | Fakes, injectable clocks, no hidden threads | Ships a fake/test artifact | Static singletons, private executors, `Log` side effects |
| Licence | POM + repository licence file | Apache 2.0, MIT, BSD | GPL/AGPL in an app runtime |
| Supply chain | Publication route and reproducibility | Maven Central, stable coordinates, signed | JitPack commit hashes, unpinned VCS dependencies |
| Deletable? | Where its types appear in your code | Behind one adapter with tests | Its types in 40 feature modules' public signatures |

| Licence | Tag | App guidance | Why |
|---|---:|---|---|
| Apache 2.0 | ✅ | Default-fine | Permissive with an explicit patent grant; the AndroidX/Google norm |
| MIT / BSD | ✅ | Usually fine | Permissive, attribution-only obligations |
| MPL 2.0 / LGPL | 🟠 | Ask legal before merging | File- or library-level copyleft; static linking on Android complicates LGPL in particular |
| GPL / AGPL | 🔴 | Usually a no-go in a closed-source app runtime | Copyleft can require distributing your app's source; AGPL extends that to network use |

> 🟡 Licence identification from a POM is a starting point, not a legal opinion. Dual-licensed and relicensed artifacts exist; route anything non-permissive to whoever owns that risk.

### 5 · Example

```kotlin
// ❌ Broken boundary: the library's types are the app's types.
// Deleting Apollo now means touching every ViewModel that ever read a response.
class FeedViewModel(
    private val apolloClient: com.apollographql.apollo.ApolloClient,
) : ViewModel() {
    val items = flow { emit(apolloClient.query(NewsQuery()).execute().data) }
}

// ✅ Fixed boundary: one adapter owns the dependency, domain types cross the line.
interface FeedRemoteDataSource {
    suspend fun latestNews(): List<NewsItem>
}

internal class ApolloFeedRemoteDataSource(
    private val apolloClient: com.apollographql.apollo.ApolloClient,
) : FeedRemoteDataSource {
    override suspend fun latestNews(): List<NewsItem> =
        apolloClient.query(NewsQuery())
            .execute()
            .dataAssertNoErrors
            .news
            .map { it.toDomain() }
}

// The rest of the app depends on FeedRemoteDataSource. Swapping to REST is one new class.
class FeedViewModel(private val source: FeedRemoteDataSource) : ViewModel()
```

**Running the scorecard on ✅ Coil 3** (a real decision a greenfield Compose team faces):

| Criterion | Finding | Verdict |
|---|---|---|
| Maintenance & bus factor | Active repository with releases tracking Kotlin/Compose; more than one maintainer, but historically driven by a small core | ✅ / 🟠 wrap it |
| API stability | Coil 3 is a deliberate breaking rewrite: coordinates moved `io.coil-kt` → `io.coil-kt.coil3`, package `coil` → `coil3`, `coil-base` → `coil-core`. A written upgrade guide exists and Coil 2 and 3 can coexist because the coordinates differ | ✅ with a real migration cost from Coil 2 |
| Binary weight | Modular: `coil-core`, `coil-compose`, plus opt-in `coil-svg`, `coil-gif`, `coil-video` decoders. You pay only for what you add | ✅ |
| Transitive weight | **Coil 3 core has no network dependency.** You explicitly add `coil-network-okhttp` or a Ktor artifact — or neither, if you only load local images | ✅ notably better than Coil 2 |
| R8 friendliness | Kotlin/Multiplatform artifact; first-party fetchers and decoders are registered via a **`ServiceLoader`**, which is exactly the mechanism R8 needs help with. Disable with `ImageLoader.Builder.serviceLoaderEnabled(false)` and register manually if you want tighter shrinking | 🟠 know the mechanism |
| Compose support | `AsyncImage`, `SubcomposeAsyncImage`, `rememberAsyncImagePainter`; restartable/skippable in 3.x; `AsyncImagePainter.state` is a `StateFlow`, observed with `collectAsState()` | ✅ |
| KMP support | Android, JVM, iOS, macOS, JS and WASM; Skiko/Skia rendering off-Android. `coil-svg` is multiplatform, `coil-gif` and `coil-video` remain Android-only | ✅ |
| Licence | Apache 2.0 | ✅ |
| Deletable? | Only if feature modules never import `coil3.*` | 🟠 wrap in a design-system `AppImage` |

**Decision:** adopt, but expose it through one design-system composable so `coil3.*` never appears in a feature module. Note two behaviour changes 3.x made deliberately: **HTTP cache-control headers are no longer honoured by default**, and the default `SizeResolver` is `Size.ORIGINAL` rather than waiting for the first draw pass.

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Gradle picks the **highest** version, not the nearest | A trivial dependency can upgrade OkHttp, Kotlin stdlib or Guava for the whole app. Check with `dependencyInsight` before, not after, a crash. |
| Consumer keep rules are invisible | A transitive `proguard.txt` with a broad `-keep` silently un-shrinks a package. `analyzeReleaseR8Config` (AGP 9.3) prints the merged config. |
| Manifest merger injects components | Providers, services, permissions and `<queries>` arrive with the AAR. A startup provider runs before your `Application.onCreate()` and is charged to your cold start. |
| `api` vs `implementation` in your own modules | `api` re-exports the dependency onto every consumer's compile classpath, turning an internal choice into a module contract. |
| JitPack / VCS coordinates are not reproducible | A tag can be moved; the artifact can be rebuilt with a different toolchain. Prefer Maven Central coordinates. |
| Native `.so` and 16 KB pages | A library with unaligned native code fails to load on current devices regardless of your own build settings. |
| Licence scanning on the wrong configuration | Scanning `compileOnly` or debug configurations misses what actually ships. Scan `releaseRuntimeClasspath`. |
| Resource merging collisions | Library `res/` merges into yours. Two libraries defining the same attr or a same-named drawable produce confusing overrides, not errors. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "It's widely used, so it's safe." | Widely used means widely *exercised*, which is real value — but it says nothing about whether anyone is still merging fixes. Popularity and maintenance are independent variables. |
| "R8 will strip whatever we don't call." | Reflection, `ServiceLoader`, JNI, serialization and consumer keep rules pin code R8 cannot prove is dead. Measure the DEX, don't assume. |
| "A small artifact has a small impact." | Impact is DEX **plus** manifest components, startup initializers, resources, keep rules and threads. A 40 KB library that installs a startup provider can cost more cold-start time than a 400 KB one that does nothing until called. |
| "A UI helper is harmless." | UI helpers encode assumptions about insets, focus, accessibility and configuration changes. Those assumptions are exactly what `targetSdk` 36's edge-to-edge and large-screen resize rules invalidated. |
| "We can swap it later." | Only if you hid it behind a boundary today. Otherwise "later" is a cross-team migration with a spreadsheet. |
| "Removing the dependency line removes the dependency." | You also have to remove its keep rules, its resources, its manifest entries and the shape it pressed into your domain model. |

### 8 · ✅❌ Pros & cons

Adopting a third-party library **instead of** the platform/AndroidX option:

| Dimension | ✅ What you gain | ❌ What it costs |
|---|---|---|
| Time to first feature | Days instead of weeks | The saving is front-loaded; the cost is amortised over years |
| Capability | Features the platform genuinely lacks | Features you did not need, shipped anyway |
| Binary size | Sometimes smaller than hand-rolling | Typically +0.1–1 MB DEX per non-trivial library, plus resources and native code |
| Build time | None if pure JVM | Annotation processing (KSP ≪ KAPT), extra codegen tasks, more R8 input |
| Cold start | None if lazily initialised | Startup providers and static initialisers execute before your first frame |
| Memory / allocations | Often better-tuned than a naive implementation | Caches, thread pools and pooled buffers you do not control or measure |
| Complexity | Fewer lines in your repo | More concepts in every reviewer's head, plus a second mental model for errors |
| Risk | Battle-tested edge cases | CVEs, abandonment, licence change, and a migration you did not schedule |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| AndroidX already covers it | 🔴 Do not add | The AndroidX artifact — it is tested against the next platform release |
| Third-party wins on one measurable axis (correctness, size, ergonomics) and you can name it | 🟢 Adopt behind a boundary | — |
| It would appear in your **published SDK's** public API | 🔺 Almost never | Wrap it, or reimplement the 200 lines you need |
| It solves a one-endpoint or one-screen problem | 🔴 Do not add | Hand-write it; you will delete it faster than you'd migrate it |
| It owns persistence, schema, navigation or the DI graph | 🟠 Treat as a platform decision | Requires a named owner, an ADR and a migration plan before merge |
| Single maintainer, no release in 18 months, and it is on your startup path | 🔴 Reject or fork deliberately | Platform API, or a maintained alternative |

### 10 · 🔍 How to observe it

| Question | Command / tool |
|---|---|
| What is actually on the runtime classpath? | `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` |
| Who dragged in this version? | `./gradlew :app:dependencyInsight --dependency okhttp --configuration releaseRuntimeClasspath` |
| What is in the shipped artifact? | Android Studio **APK Analyzer** — DEX method counts per package, `lib/`, `res/`, `assets/` |
| What keep rules am I really running? | `./gradlew :app:analyzeReleaseR8Config` (AGP 9.3+) |
| Did this PR change the dependency graph? | ✅ `dependency-guard` baseline diff |
| Are the artifacts the ones I approved? | `./gradlew --write-verification-metadata sha256 help`, then review `gradle/verification-metadata.xml` |
| Is anything declared but unused? | ✅ Gradle `dependency-analysis` plugin |
| Does Google flag this SDK version? | Google Play SDK Index (also surfaced as Android Studio warnings) |

### 11 · 📚 References

- AndroidX release channel — <https://developer.android.com/jetpack/androidx/versions/all-channel>
- Add build dependencies — <https://developer.android.com/build/dependencies>
- Gradle dependency verification — <https://docs.gradle.org/current/userguide/dependency_verification.html>
- Gradle version catalogs & platforms — <https://docs.gradle.org/current/userguide/platforms.html>
- Google Play SDK Index — <https://play.google.com/sdks>
- OSS licences Gradle plugin — <https://developers.google.com/android/guides/opensource>
- Upgrading to Coil 3 — <https://coil-kt.github.io/coil/upgrading_to_coil3/>
- Build & shrink deep dive → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## Category decision tables

### 1 · In one line

Nine per-category shortlists — DI, networking, serialization, images, persistence, navigation, async, testing, build/quality — where every entry carries an honesty tag and a named alternative, so architecture reviews argue about *evidence*, not taste.

### 2 · The problem it solves

Without a written default, every new module re-litigates settled questions, and the tie-breaker becomes whichever blog post the author read most recently. That is how a single app ends up with Gson in one module, Moshi in another and kotlinx.serialization in a third — three JSON parsers, three sets of keep rules, three failure modes, and DTOs that cannot be shared across module boundaries.

The failure is worse than duplication. Serializers disagree about Kotlin nullability and default values, so the same JSON deserialises into different objects depending on which module parsed it. Two image loaders means two bitmap caches competing for the same heap. Two DI mechanisms means the composition root is no longer a single reviewable place.

### 3 · Why it was designed this way

A table with a tag beats a paragraph of advice because it forces three things a decision record needs and prose usually omits: a **default**, a **named alternative**, and an **explicit cost**. "Retrofit is great" ages badly; "✅ Retrofit is the default for REST; 🟠 use Ktor Client when networking lives in `commonMain`" is falsifiable and tells a reviewer what evidence would change the answer.

The tags matter more than the rows. `✅`, `🔵` and `🟠` encode *why* something is or is not a default: canonical, historical, or genuinely situational. A reader can disagree with a row and still use the tag vocabulary.

### 4 · 🏗️ How it works internally

A "default" that lives only in a wiki is a suggestion. A default that lives in the build is a constraint. The mechanics:

1. **`gradle/libs.versions.toml`** — the version catalog is parsed by Gradle at settings time and generates a typesafe `libs` accessor. Coordinates exist in exactly one place; a bump is one reviewable diff.
2. **A convention plugin** in `build-logic` (a composite build) applies the default stack to every module of a given type. A feature module gets Compose + Hilt + coroutines by applying one plugin id, not by copying 40 lines.
3. **BOMs / platforms** — `platform(libs.compose.bom)` constrains a whole artifact family to a mutually tested set, so you cannot accidentally mix `compose-ui:1.9.x` with `compose-material3:1.5.x`.
4. **`dependency-guard`** writes a baseline file of the fully resolved runtime classpath. Any PR that changes it — including a *transitive* change nobody typed — fails until the baseline is regenerated and reviewed.
5. **`dependency-analysis`** reports declared-but-unused and used-but-undeclared dependencies, which is how you find the module that compiles only because a transitive leaked onto its classpath.
6. **Konsist / lint** can assert import rules — for example, that `coil3.*` appears only inside `:core:designsystem`.

### 5 · Example

```kotlin
// build-logic/convention/src/main/kotlin/AndroidFeatureConventionPlugin.kt
// One plugin id per module archetype. The default stack is applied, not copy-pasted.
class AndroidFeatureConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        pluginManager.apply("com.android.library")
        pluginManager.apply("org.jetbrains.kotlin.android")
        pluginManager.apply("com.google.devtools.ksp")
        pluginManager.apply("dagger.hilt.android.plugin")

        val libs = extensions.getByType<VersionCatalogsExtension>().named("libs")

        dependencies {
            add("implementation", platform(libs.findLibrary("compose-bom").get()))
            add("implementation", libs.findLibrary("androidx-compose-ui").get())
            add("implementation", libs.findLibrary("androidx-lifecycle-viewmodel-compose").get())
            add("implementation", libs.findLibrary("kotlinx-coroutines-android").get())
            add("implementation", libs.findLibrary("hilt-android").get())
            add("ksp", libs.findLibrary("hilt-compiler").get())

            // Debug-only tools can never leak into release from here.
            add("debugImplementation", libs.findLibrary("chucker").get())
            add("releaseImplementation", libs.findLibrary("chucker-noop").get())
        }
    }
}
```

#### The nine tables

**Dependency injection** → deep dive: [10 · Dependency Injection at Scale](10-dependency-injection.md)

| Option | Tag | Best fit | Cost | Verdict |
|---|---:|---|---|---|
| Hilt | ✅ | Android apps with ViewModels, WorkManager, instrumented tests | KSP codegen; opinionated component hierarchy | Default for Android apps. Google-backed and boring in the best sense. |
| Dagger | ✅ | Large graphs needing precise scoping, or non-Android JVM modules | More boilerplate, steeper learning curve | Use where Hilt's fixed components don't fit, or inside an SDK. |
| Koin | 🟠 | Small teams, dynamic graphs, KMP-friendly setups | Runtime resolution — graph errors surface at first use | Fine when a startup test exercises the graph. Not a licence to write a global service locator. |
| kotlin-inject | 🧪 | KMP shared code wanting compile-time DI | Smaller ecosystem and tooling surface | Promising for `commonMain`; verify release cadence before betting an app on it. |
| Manual DI | ✅/🟠 | Small apps, libraries, explicit composition roots | Boilerplate grows superlinearly with the graph | Excellent until the composition root exceeds what a human reviews. |

**Networking** → deep dive: [12 · Networking, Serialization & Images](12-networking-serialization-images.md)

| Option | Tag | Strength | Weakness | Verdict |
|---|---:|---|---|---|
| Retrofit + OkHttp | ✅ | Declarative REST, interceptor chain, MockWebServer testing | Annotation mini-language; JVM/Android-centric | Default for Android REST. |
| Ktor Client | 🟠 | KMP-first, engine-pluggable (OkHttp on Android) | Plugin configuration sprawls; smaller Android hiring pool | Prefer when the HTTP layer lives in `commonMain`. |
| Raw OkHttp | ✅/🟠 | Streaming, WebSockets, full control | You hand-write mapping and error layers | Right for SDKs and non-REST protocols. |

**Serialization** → deep dive: [12 · Networking, Serialization & Images](12-networking-serialization-images.md)

| Option | Tag | Strength | Weakness | Verdict |
|---|---:|---|---|---|
| kotlinx.serialization | ✅ | Compiler-plugin codegen, no reflection, KMP, respects Kotlin nullability | Needs the plugin and `@Serializable` | Default for new Kotlin and all KMP code. |
| Moshi | ✅ | Mature JSON, Kotlin codegen adapters, deep Retrofit integration | JVM/Android only | Excellent for Android-only apps and existing Retrofit stacks. |
| Gson | 🔵 | Present in a decade of legacy code | Reflection-based; ignores Kotlin nullability and default values, producing `null` in non-null fields | Legacy only. Migrate at module boundaries, never mid-model. |

**Images** → deep dive: [12 · Networking, Serialization & Images](12-networking-serialization-images.md)

| Option | Tag | Strength | Weakness | Verdict |
|---|---:|---|---|---|
| Coil 3 | ✅ | Kotlin/Compose-first, KMP, modular decoders, no forced HTTP client | 2→3 is a real migration (coordinates and package changed) | Default for Compose apps. |
| Glide | ✅ | Mature View pipeline, aggressive bitmap pooling, GIF/video frames | Annotation processor, larger API surface | Default for complex legacy View apps. |
| Picasso | 🔵 | Small, simple, historically significant | Minimal modern feature set | Don't start new work with it. |
| Fresco | 🔵 | Ashmem-era memory model, sophisticated pipeline | Heavy, niche, `DraweeView`-shaped | Only if you already depend on its specific pipeline. |

**Persistence** → deep dive: [11 · Data & Persistence](11-data-and-persistence.md)

| Option | Tag | Strength | Weakness | Verdict |
|---|---:|---|---|---|
| Room | ✅ | AndroidX SQLite layer, compile-time verified SQL, Flow invalidation, migrations | Schema discipline is mandatory | Default relational store. |
| DataStore | ✅ | Coroutine-first; Preferences and typed Proto flavours | Not a database — no queries, no partial writes | Default for settings and small app state; the replacement for `SharedPreferences`. |
| SQLDelight | 🟠 | SQL-first, typed queries generated from `.sq` files, strong KMP story | You own more of the schema and query surface | Strong choice for shared KMP persistence. |
| Realm / Atlas Device SDK | 🔵/🔴 | Object database, live objects, historically excellent local-first sync | The Atlas Device Sync deprecation changed the risk profile entirely | Do not start sync-dependent apps on it. Local-only use needs a verified maintenance story. |

**Navigation** → deep dive: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md)

| Option | Tag | Strength | Weakness | Verdict |
|---|---:|---|---|---|
| Navigation 3 | ✅ | Back stack as owned state, Compose-native, adaptive-friendly | Younger ecosystem of third-party helpers | Default for new Compose apps on this guide's baseline. |
| Navigation 2 | 🔵 | Mature, ubiquitous in samples and existing apps | Graph-owned back stack fights Compose state | Maintain existing apps; migrate deliberately, not opportunistically. |
| Voyager | 🟠 | Simple, multiplatform-friendly screen model | Third-party lifecycle semantics to learn and debug | Consider for KMP UI; not an AndroidX-app default. |
| Decompose | 🟠 | Strong KMP component/navigation architecture | A genuinely different mental model | Useful when shared UI *and* navigation are the point. |

**Async** → deep dive: [03 · Coroutines & Flow](03-coroutines-and-flow.md)

| Option | Tag | Strength | Weakness | Verdict |
|---|---:|---|---|---|
| Coroutines + Flow | ✅ | Structured concurrency, cancellation, AndroidX integration everywhere | Cancellation and `Dispatchers` must actually be understood | Default. |
| RxJava / RxAndroid | 🔵 | Enormous operator vocabulary, real backpressure in `Flowable` | Manual disposal, scheduler leaks, interop tax | Keep where entrenched; bridge and migrate at the edges. See [RxJava / RxAndroid](#rxjava--rxandroid). |

**Testing** → deep dive: [17 · Testing Strategy](17-testing.md)

| Tool | Tag | Job | Note |
|---|---:|---|---|
| JUnit | ✅ | Test framework | Baseline JVM layer. |
| Truth | ✅ | Assertions | Failure messages that name the actual value. |
| Turbine | ✅ | `Flow` testing | Makes stream tests deterministic instead of `delay()`-flaky. |
| MockK | 🟠 | Kotlin mocking | Use sparingly. A codebase that needs heavy mocking usually has a boundary problem. |
| Robolectric | ✅/🟠 | JVM Android-framework tests | Fast, but a shadow is not a device. |
| Espresso | ✅ | View instrumentation | Still required for legacy View screens. |
| Paparazzi | 🟠 | JVM screenshot tests, no device | Community project, not official. Excellent for Views. |
| Roborazzi | ✅/🟠 | Robolectric-based screenshots | Community project, not official. Pin fonts and device config or it flakes. |
| Maestro | 🟠 | Black-box end-to-end flows | Good smoke coverage; poor diagnostics when it fails. |

**Build & quality** → deep dive: [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) and [Build & quality tooling as dependencies](#build--quality-tooling-as-dependencies) below

| Tool | Tag | Job | Verdict |
|---|---:|---|---|
| KSP (KSP2) | ✅ | Kotlin symbol processing | Default. KAPT is legacy — it runs a Java-stub generation pass Kotlin doesn't need. |
| ktlint | ✅ | Formatter + style linter, `.editorconfig`-driven | Adopt with autocorrect on; it ends formatting review comments. |
| Spotless | ✅ | Multi-language format orchestration | The usual way to run ktlint and friends from Gradle uniformly. |
| detekt | 🟠 | Static analysis for code smells | Valuable when the rule set encodes *your* standards; noise when copied wholesale. |
| dependency-analysis | ✅ | Declared-but-unused / used-but-undeclared | Run in CI for any modularised app. |
| dependency-guard | ✅ | Classpath baseline diff | The cheapest supply-chain control that exists. |
| Konsist | 🟠 | Architecture assertions as unit tests | Good for module/package/naming rules once they are stable. |

### 6 · ⚠️ Caveats & gotchas

| Gotcha | Consequence |
|---|---|
| A catalog does not forbid a raw coordinate string | `implementation("com.foo:bar:1.0")` still compiles. Enforce with a Gradle check or a review rule, not hope. |
| BOM vs catalog version conflicts | If the catalog pins `compose-ui` *and* you apply the Compose BOM, the pin wins and quietly de-aligns the family. Pin the BOM, not its members. |
| `dependency-analysis` false positives | Annotation-only, `ServiceLoader` and reflection-only dependencies look unused. Suppress with a comment explaining why, not silently. |
| Tables become stale | A row without a date and an owner is folklore in 18 months. Treat the table as an ADR index, not scripture. |
| One stack for every module | An SDK module and a feature module have different defaults. Hilt in a published library's API is a mistake the app-level default will happily make for you. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "The table is the decision." | The **tag** is the decision; the row is the evidence. `🟠` means *this depends on facts about your app*, and that is a real answer, not a hedge. |
| "Defaults reduce autonomy." | Defaults concentrate autonomy where it matters. Teams should spend their disagreement budget on domain design, not on which JSON parser to use. |
| "Two libraries in the same category is fine during a migration." | It is fine only if the second one has a deletion date and an owner. Otherwise it is permanent, and now every reviewer must know both. |
| "Version catalogs are just a formatting nicety." | They change what a dependency bump *looks like* in review — a one-line diff a reviewer can reason about, instead of a change scattered across 30 build files. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ With enforced defaults | ❌ Without |
|---|---|---|
| Review effort | Bumps are one-line, mechanical diffs | Version drift hides in 30 build files |
| Build time | One codegen toolchain per concern | KAPT and KSP both running; duplicate processors |
| Binary size | One JSON parser, one image cache, one HTTP client | Duplicate implementations of the same job in one APK |
| Onboarding | A new engineer reads one plugin | A new engineer reads the git history |
| Security response | One place to bump a CVE-affected artifact | A grep across modules and a hope |
| Flexibility | 🟠 A genuinely better tool needs an exception process | Anyone can adopt anything, including by accident |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Instead |
|---|---|---|
| More than ~5 modules or more than ~3 engineers | 🟢 Catalog + convention plugins + `dependency-guard` | — |
| Single-module app, one engineer | 🟠 Catalog alone is enough | Skip `build-logic`; it is a cost with no payer |
| A module has a genuinely different profile (SDK, KMP, benchmark) | 🟢 A separate convention plugin | Not an exception inside the app plugin |
| Team wants to try a new library | 🟢 One module, tagged 🧪, with a review date | Not an app-wide rollout on enthusiasm |
| Deciding between two options and nobody can state a measurable difference | 🔴 Keep the incumbent | Churn is a cost with no benefit |

### 10 · 🔍 How to observe it

| Question | Command |
|---|---|
| Which modules use a non-default library? | `./gradlew :app:dependencies` per module, or a repo-wide grep for the coordinate |
| Did this PR change the resolved classpath? | `./gradlew dependencyGuard` — fails on baseline drift; `dependencyGuardBaseline` regenerates |
| Anything declared but unused? | `./gradlew buildHealth` (dependency-analysis plugin) |
| Are two JSON/image libraries both shipping? | APK Analyzer → DEX → package tree |
| Where did an unexpected transitive come from? | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |

### 11 · 📚 References

- Gradle version catalogs & platforms — <https://docs.gradle.org/current/userguide/platforms.html>
- Add build dependencies — <https://developer.android.com/build/dependencies>
- `dependency-guard` — <https://github.com/dropbox/dependency-guard>
- Dependency Analysis Gradle plugin — <https://github.com/autonomousapps/dependency-analysis-gradle-plugin>
- Konsist — <https://github.com/LemonAppDev/konsist>
- Modularisation strategy → [09 · Architecture & Modularization](09-architecture-and-modularization.md)

---

## CameraX

### 1 · In one line

✅ **CameraX** is the AndroidX camera layer that replaces Camera2's device-specific state machine with lifecycle-bound **use cases** — `Preview`, `ImageCapture`, `ImageAnalysis`, `VideoCapture` — on top of a compatibility layer Google validates against a physical device lab.

> 🎨 **Full hardware & graphics pipeline deep dive:** This section evaluates CameraX from an ecosystem and API-selection lens. For the complete end-to-end engineering deep dive — covering CameraX `PreviewView` (`PERFORMANCE` vs `COMPATIBLE`) and Compose `CameraXViewfinder`, live GPU **AGSL `RuntimeShader` / `RenderEffect`** overlays, custom `Canvas` graphics, plus **Bluetooth Low Energy (BLE GATT)** and **NFC** hardware state machines — see [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md).

### 2 · The problem it solves

Camera1 (`android.hardware.Camera`) was deprecated in API 21 and replaced by Camera2, which is a genuinely powerful but genuinely brutal API: you open a `CameraDevice`, negotiate a `CameraCaptureSession` over a set of output `Surface`s, submit `CaptureRequest`s, and read results from `CaptureResult`. Nothing about that is wrong — it maps closely to the HAL — but it puts the entire burden of device variation on the app.

That variation is not academic. `INFO_SUPPORTED_HARDWARE_LEVEL` alone splits devices into `LEGACY`, `LIMITED`, `FULL` and `LEVEL_3`, and a `LEGACY` device is Camera1 hardware wearing a Camera2 interface. Beyond the documented levels, OEMs differ on sensor orientation reporting, aspect ratios that actually work, whether the torch survives a session reconfiguration, and which surface combinations produce a black frame instead of an error. Before CameraX, every serious camera app shipped a device allow-list or block-list and a bug backlog sorted by manufacturer.

`ACTION_IMAGE_CAPTURE` sidesteps all of this by handing the user to another app — perfect when you need one photo, useless when you need a live preview with an ML overlay.

### 3 · Why it was designed this way

Google cannot fix OEM HALs retroactively, so CameraX buys compatibility two ways the app cannot:

- **An automated device lab.** CameraX behaviour is validated across a large matrix of physical devices, and device-specific workarounds ship inside the library as *quirks* rather than in your codebase.
- **Inverting who configures the session.** By declaring **use cases** instead of surfaces, you tell CameraX your *intent*; CameraX then owns the mapping from intent to Camera2 surface configuration, resolution selection and repeating-request setup. That inversion is what makes a compatibility layer possible at all — you cannot normalise a session you did not build.

Lifecycle binding is the second inversion. Camera resources are exclusive and expensive, and the classic Camera2 bug is a mismatch between `onResume`/`onPause` and session open/close. `bindToLifecycle()` makes the `Lifecycle` the source of truth, so the camera is open exactly while the owner is `STARTED`.

### 4 · 🏗️ How it works internally

There are two entry points, and choosing correctly is most of the design work:

| Entry point | Tag | What it gives you | What it takes away |
|---|---:|---|---|
| `LifecycleCameraController` (a `CameraController`) | ✅ | Camera init, use-case management, target rotation, tap-to-focus and pinch-to-zoom, all wired by default | You must use `PreviewView`; less control over resolution and output format |
| `ProcessCameraProvider` | ✅ | Explicit `Preview`/`ImageCapture`/`ImageAnalysis`/`VideoCapture` builders, custom `Surface`, output format and resolution control | You wire rotation, focus, zoom and binding yourself |

`CameraController`'s default enabled use cases are `Preview`, `ImageCapture` and `ImageAnalysis`; change the set with `setEnabledUseCases()` (this is also how you turn `VideoCapture` on).

The pieces:

| Piece | Tag | Role |
|---|---:|---|
| `ProcessCameraProvider` | ✅ | Process-wide coordinator; `getInstance(context)` returns a future, `bindToLifecycle()` and `unbindAll()` control the camera |
| `CameraSelector` | ✅ | Declarative camera choice — `DEFAULT_BACK_CAMERA`, `DEFAULT_FRONT_CAMERA`, or a filter over `CameraInfo` |
| `Preview` | ✅ | Supplies frames to a `SurfaceProvider` (normally `PreviewView.getSurfaceProvider()`) |
| `ImageCapture` | ✅ | Still capture to memory, `File`, or `MediaStore` via `OutputFileOptions` |
| `ImageAnalysis` | ✅ | CPU-accessible frames delivered to your `Analyzer` on an executor you supply |
| `VideoCapture` + `Recorder` | ✅ | Video with `QualitySelector`; audio requires `RECORD_AUDIO` |
| `CameraControl` | ✅ | Mutations: `enableTorch()`, `setZoomRatio()`, `setLinearZoom()`, `startFocusAndMetering()` |
| `CameraInfo` | ✅ | Observable read-only state: zoom range, torch state, exposure, sensor rotation |
| `PreviewView` | ✅ | View-system viewfinder with `PERFORMANCE` (`SurfaceView`) and `COMPATIBLE` (`TextureView`) implementation modes |
| Extensions API | 🟠 | Bokeh / HDR / Night / Face Retouch, only where the OEM implements them |
| Compose viewfinder (`androidx.camera:camera-compose`) | 🧪 | A Compose-native viewfinder exists in newer CameraX releases. Most production apps still wrap `PreviewView` in `AndroidView`. |

> 🟡 *Verify the Compose viewfinder artifact and its stability level against the current CameraX release notes before adopting it — this surface has moved recently.*

**Binding, end to end:**

1. `ProcessCameraProvider.getInstance(context)` initialises the process-level camera graph asynchronously (it returns a `ListenableFuture`).
2. Each use case is built with a `Builder` and carries a *config* — target rotation, target resolution or aspect ratio, output format, backpressure strategy.
3. `bindToLifecycle(owner, selector, vararg useCases)` resolves a camera, translates the use-case configs into Camera2 surface configurations, and **validates them against the device's supported stream-combination table for its hardware level**. If the combination is unsupported, binding fails — it does not silently degrade.
4. CameraX opens the `CameraDevice`, creates the `CameraCaptureSession`, and applies quirk workarounds for that specific device.
5. `Preview` streams to the provided `Surface`; `ImageAnalysis` pushes pooled `ImageProxy` frames — each a wrapper around an `android.media.Image` — to your analyzer executor.
6. The lifecycle observer closes everything on `ON_STOP` and reopens on `ON_START`.

```mermaid
flowchart LR
    Perm[CAMERA permission granted] --> Provider[ProcessCameraProvider.getInstance]
    Provider --> Bind["bindToLifecycle(owner, selector, useCases)"]
    Bind --> Validate{Stream combination<br/>supported at this<br/>hardware level?}
    Validate -- no --> Fail[IllegalArgumentException]
    Validate -- yes --> Session[Camera2 CaptureSession + quirk workarounds]
    Session --> Preview[Preview -> PreviewView Surface]
    Session --> Analysis[ImageAnalysis -> ImageProxy queue]
    Session --> Capture[ImageCapture -> MediaStore]
    Analysis --> Analyzer[Your Analyzer on your Executor]
    Analyzer --> Close["imageProxy.close() releases the buffer"]
    Close -.-> Analysis
```

> 🌍 **Real-world analogy:** Think of **CameraX's `ImageAnalysis` pipeline** as a **sushi conveyor belt with only 3 reusable plates (`ImageProxy` buffer pool)**. The chef (the camera HAL) places fresh frames onto empty plates. When your analyzer picks up a plate, you must call `imageProxy.close()` in a `finally` block to put the empty plate back on the belt. If you forget to return even **one** plate under `STRATEGY_KEEP_ONLY_LATEST`, the chef runs out of plates and stops sending new frames to your analyzer — and under `STRATEGY_BLOCK_PRODUCER`, the entire conveyor belt jams, freezing the user's live viewfinder (`Preview`) as well.

#### Step-by-Step State Trace: CameraX Lifecycle Binding & `ImageProxy` Pool Lifecycle

| Step | Lifecycle / Caller Trigger | `ProcessCameraProvider` & Camera2 Session State | `ImageAnalysis` Buffer Pool (`maxImages = 1` effective under `KEEP_ONLY_LATEST`) | Analyzer & `Preview` State | Failure Mode if Invariant Is Broken |
|---:|---|---|---|---|---|
| **1** | `bindToLifecycle(owner, BACK, preview, imageCapture, imageAnalysis)` while `owner` is `INITIALIZED` | Validates stream combination against hardware level (`LIMITED` / `FULL`); applies OEM quirks | Pool allocated; camera hardware remains **closed** until `ON_START` | `PreviewView` awaits `SurfaceRequest` | Requesting 4 simultaneous high-res streams on a `LEGACY` device throws `IllegalArgumentException` at bind time |
| **2** | `LifecycleOwner` enters `ON_START` | Opens `CameraDevice`; configures `CameraCaptureSession` with 3 output `Surface`s | `1 / 1` buffer free | `Preview` streams smoothly at 60 fps | — |
| **3** | Frame `#101` arrives from camera sensor | HAL writes YUV planes into pooled `ImageReader` surface | `0 / 1` buffer free (`#101` leased as `ImageProxy`) | `analyzer.analyze(imageProxy)` runs on background `Executor`; Frame `#102` arrives and overwrites waiting slot | Doing YUV→Bitmap allocation on main thread causes UI jank |
| **4** | `analyzer` finishes ML inference and calls `imageProxy.close()` inside `finally` | `ImageReader` buffer returned to HAL queue | `1 / 1` buffer free → immediately dispatches latest frame (`#102`) | Continuous real-time analysis with zero backlog | **Omitting `imageProxy.close()` leaves `0 / 1` free forever**: analyzer never fires again (or freezes `Preview` in `BLOCK_PRODUCER` mode) |
| **5** | User navigates away (`ON_STOP`) | Lifecycle observer automatically closes `CameraCaptureSession` and releases `CameraDevice` | Pool drained and released | Camera indicator light turns off immediately | Manual Camera2 code without lifecycle binding leaks the exclusive camera lock across apps |

**Backpressure is the part that bites.** `ImageAnalysis` has two operating modes:

| Strategy | Tag | Behaviour | Use when |
|---|---:|---|---|
| `STRATEGY_KEEP_ONLY_LATEST` (default, non-blocking) | ✅ | A one-deep buffer holds the newest frame; new frames **overwrite** it while you are busy. `setImageQueueDepth()` has no effect in this mode. | Real-time ML, barcode scanning, anything where the newest frame is the only interesting one |
| `STRATEGY_BLOCK_PRODUCER` (blocking) | 🟠 | Frames queue to `imageQueueDepth`, then the producer blocks — **across the whole camera device**, so a bound `Preview` stalls too | You must process every frame and can absorb short jitter |

That last clause is the one people miss: blocking mode does not block only your analyzer, it blocks the camera device, and every other use case bound to it.

### 5 · Example

```kotlin
// A barcode scanner: preview + analysis, correct backpressure, and the close() that
// everyone forgets. The failure mode is silent — no crash, just a frozen viewfinder.
class ScannerScreenController(
    private val context: Context,
    private val previewView: PreviewView,
    private val scanner: BarcodeScanner,
) {
    // Single-threaded: the analyzer must not run concurrently with itself.
    private val analysisExecutor = Executors.newSingleThreadExecutor()

    fun start(owner: LifecycleOwner) {
        val providerFuture = ProcessCameraProvider.getInstance(context)
        providerFuture.addListener({
            val provider = providerFuture.get()

            val preview = Preview.Builder().build().apply {
                surfaceProvider = previewView.surfaceProvider
            }

            val analysis = ImageAnalysis.Builder()
                // Newest-frame-wins. A dropped frame is invisible; a stalled preview is not.
                .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
                .build()

            analysis.setAnalyzer(analysisExecutor) { imageProxy ->
                val mediaImage = imageProxy.image
                if (mediaImage == null) {
                    imageProxy.close()
                    return@setAnalyzer
                }
                // Pass rotation as metadata. Never rotate a bitmap per frame.
                val input = InputImage.fromMediaImage(
                    mediaImage,
                    imageProxy.imageInfo.rotationDegrees,
                )
                scanner.process(input)
                    .addOnSuccessListener { barcodes -> onBarcodes(barcodes) }
                    // ❌ Without this, the one-deep buffer is never released, CameraX stops
                    // delivering frames, and the preview freezes with no exception anywhere.
                    .addOnCompleteListener { imageProxy.close() }
            }

            provider.unbindAll()
            provider.bindToLifecycle(
                owner,
                CameraSelector.DEFAULT_BACK_CAMERA,
                preview,
                analysis,
            )
        }, ContextCompat.getMainExecutor(context))
    }

    fun stop() {
        // clearAnalyzer() detaches the callback; the executor still needs shutting down.
        analysisExecutor.shutdown()
    }

    private fun onBarcodes(barcodes: List<Barcode>) { /* … */ }
}
```

> ⚠️ The `close()` lives in `addOnCompleteListener`, not after `scanner.process(...)`. ML Kit's `process()` is asynchronous; closing immediately after the call would release the buffer while the detector is still reading it.

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| A missed `ImageProxy.close()` | The buffer queue drains to zero and CameraX stops delivering frames. **No crash, no log** — just a frozen preview a few seconds after launch. Close in a `finally` or a completion listener, on every path including exceptions. |
| `STRATEGY_BLOCK_PRODUCER` blocks the camera device | Preview and capture stall, not just analysis. Only choose it when dropping a frame is genuinely unacceptable. |
| `setImageQueueDepth()` in non-blocking mode | Has no effect. The buffer is one deep and is overwritten. |
| Four use cases bound at once | `Preview + ImageCapture + ImageAnalysis + VideoCapture` exceeds what many devices support. Binding throws rather than degrading. |
| Rotation | Sensor orientation, display rotation and `targetRotation` are three different things. Use `imageProxy.imageInfo.rotationDegrees` as metadata; rotating pixels per frame is an allocation and CPU disaster. |
| Front camera mirroring | The preview is mirrored for the user; captured stills may not be. `ImageCapture.Metadata.isReversedHorizontal` controls the saved orientation. |
| The analysis executor | Supply a single-threaded executor and shut it down. A leaked pool keeps the process alive and holds `ImageProxy` references. |
| Extensions availability | Bokeh/HDR/Night exist only where the OEM implements them, and enabling one can restrict which other use cases can bind. Query availability; never assume. |
| Permission revoked mid-session | The user can revoke `CAMERA` from settings while your Activity is stopped. Re-check on every resume rather than caching the grant. |
| `PreviewView` mode is not free | `PERFORMANCE` prefers `SurfaceView`, which composites in a separate layer — cheaper, but historically awkward for rotation, animation and overlays. |
| Output to storage | Use `ImageCapture.OutputFileOptions` with a `MediaStore` `ContentValues` target. Scoped storage means raw file paths are not yours to assume. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "CameraX makes all devices behave the same." | It normalises *behaviour*, not *capability*. Stream-combination limits are hardware bandwidth and HAL constraints; no library invents ISP throughput. |
| "CameraX replaces Camera2." | CameraX is built **on** Camera2. `Camera2Interop` lets you set Camera2 keys on a CameraX use case, which is the correct escape hatch before a full rewrite. |
| "`KEEP_ONLY_LATEST` means I can skip `close()`." | The strategy decides *which* frame you get, not whether the buffer is returned. Every `ImageProxy` must be closed either way. |
| "`PERFORMANCE` is strictly better than `COMPATIBLE`." | `PERFORMANCE` is cheaper but `SurfaceView`-based, so transforms, animated overlays and some screenshot paths are harder. `COMPATIBLE` (`TextureView`) trades power for flexibility. |
| "ML needs a `Bitmap`." | ML Kit accepts `YUV_420_888` via `InputImage.fromMediaImage()`. Converting YUV→RGB→`Bitmap` on every frame is the single most common cause of camera-screen jank. |
| "Higher target resolution means better analysis." | Analysis resolution is capped by the device and by the other bound use cases; requesting more usually costs frame rate for accuracy you do not gain. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ CameraX | ❌ Cost |
|---|---|---|
| Device compatibility | Quirk workarounds ship inside the library, validated on real hardware | Cannot exceed hardware stream-combination limits |
| API complexity | Four declarative use cases instead of session/surface negotiation | Less direct control; advanced control needs `Camera2Interop` |
| Lifecycle correctness | `bindToLifecycle()` removes the classic open/close mismatch bugs | Custom lifecycles must call `unbindAll()` explicitly |
| Binary size | `camera-core` + `camera-camera2` + `camera-lifecycle` + `camera-view` is roughly a few hundred KB of DEX; extensions and video are separate artifacts | Non-zero, and you cannot drop `camera-camera2` — it is the backend |
| Memory / allocations | Frame buffers are pooled and reused | A retained `ImageProxy` stalls the pipeline; per-frame `Bitmap` conversion causes GC churn |
| ML integration | `ImageProxy` → `InputImage` is a first-class path for ML Kit and MediaPipe | Analyzer latency directly caps preview smoothness in blocking mode |
| Testing | `CameraInfo`/`CameraControl` are interfaces; `camera-testing` provides fakes | Real behaviour still requires physical low-end devices |

### 9 · 🎯 When to use / avoid

| Need | Decision | Use instead |
|---|---|---|
| In-app viewfinder with custom UI | 🟢 CameraX | — |
| Barcode / OCR / pose analysis on live frames | 🟢 CameraX `ImageAnalysis` | — |
| One profile photo, no custom UX | 🔴 Don't build a camera | ✅ `ACTION_IMAGE_CAPTURE`, or the Photo Picker if existing media is acceptable |
| Selecting existing photos | 🔴 Don't build a camera | ✅ `ActivityResultContracts.PickVisualMedia` — usually removes storage permissions entirely |
| RAW (`DngCreator`), manual exposure/focus curves, per-frame `CaptureRequest` control | 🟠 CameraX + `Camera2Interop`, or Camera2 | Camera2 directly when the whole app is capture-controls |
| Four simultaneous use cases on low-end hardware | 🔺 Rarely works | Bind the minimum set and switch sets on demand |
| Screen recording or capture from another app | 🔴 Wrong API entirely | `MediaProjection` |

### 10 · 🔍 How to observe it

| Signal | How |
|---|---|
| Which cameras and capabilities exist on this device | `ProcessCameraProvider.getAvailableCameraInfos()`; `adb shell dumpsys media.camera` |
| Binding failures and quirk selection | Logcat with CameraX tags (`CameraX`, `Camera2CameraImpl`, `UseCaseAttachState`) |
| Analyzer latency and dropped frames | Perfetto / System Trace on your analysis executor thread; wrap the analyzer body in `androidx.tracing.trace("analyze")` |
| Frozen-preview diagnosis | Count `close()` calls against frames delivered; a divergence is the bug |
| Allocation churn from YUV conversion | Android Studio Memory Profiler, allocation tracking during preview |
| Extension availability | `ExtensionsManager.isExtensionAvailable(cameraSelector, mode)` |

### 11 · 📚 References

- CameraX overview — <https://developer.android.com/media/camera/camerax>
- CameraX architecture (use cases, `CameraController` vs `CameraProvider`, combining use cases) — <https://developer.android.com/media/camera/camerax/architecture>
- Image analysis and backpressure — <https://developer.android.com/media/camera/camerax/analyze>
- Preview · Image capture · Video capture — <https://developer.android.com/media/camera/camerax/preview> · <https://developer.android.com/media/camera/camerax/take-photo> · <https://developer.android.com/media/camera/camerax/video-capture>
- CameraX configuration — <https://developer.android.com/media/camera/camerax/configuration>
- Camera extensions — <https://developer.android.com/media/camera/camera-extensions> · <https://developer.android.com/media/camera/camerax/extensions-api>
- `ImageProxy` · `ImageAnalysis` reference — <https://developer.android.com/reference/androidx/camera/core/ImageProxy> · <https://developer.android.com/reference/androidx/camera/core/ImageAnalysis>
- Cross-chapter: [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md) for CameraX viewfinder internals, AGSL shaders, custom `Canvas`, BLE, and NFC.

---

## Media3 / ExoPlayer

### 1 · In one line

✅ **Media3** is the Jetpack home of **ExoPlayer**, `MediaSession`, the player UI and Transformer — an app-shipped media stack that gives you adaptive streaming, DRM, offline downloads, background playback and per-event analytics that the platform `MediaPlayer` never could.

> 🎬 **Full media playback & streaming architecture deep dive:** This section frames Media3 within the library ecosystem. For the complete end-to-end playback chapter — covering `MediaPlayer` vs `ExoPlayer` internals, `LoadControl` buffer watermarks, **Reels/TikTok vertical-feed `SimpleCache` preloading & player pooling**, `SurfaceView` vs `TextureView` compositor planes, `MediaSessionService`, `AudioFocus` state transitions, and **Widevine L1/L3 DRM** — go to [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md).

### 2 · The problem it solves

`MediaPlayer` 🔵 is implemented in the platform, which means its bugs, its codec quirks and its buffering policy are frozen into the OS version on the user's device. An app could not fix a playback bug on Android 5 without waiting for Android 6 — and could not fix it for existing devices at all. It also exposed almost no seams: no way to see why a stall happened, no way to change buffering thresholds, no track-selection policy, minimal adaptive-streaming support.

ExoPlayer won because it inverted that: it ships **inside the app**, so playback behaviour is versioned with your release. It decomposed playback into replaceable pieces — where bytes come from (`DataSource`), how they become a timeline (`MediaSource`), which tracks to play (`TrackSelector`), when there is enough buffered to start (`LoadControl`), how samples are decoded (`Renderer`) — and it emitted a rich event stream so you could actually measure rebuffering and startup latency in production.

Media3 is the consolidation: ExoPlayer, `MediaSession`, `MediaController`, UI and Transformer under `androidx.media3`, replacing the split between `com.google.android.exoplayer2` and the older `androidx.media`/`android.support.v4.media` session APIs. The migration is mostly package renames plus one real conceptual change — `MediaController` now implements the same `Player` interface as `ExoPlayer`, so UI code stops caring whether the player is in-process.

### 3 · Why it was designed this way

Two constraints shaped the architecture:

- **Streaming is a control problem, not a decode problem.** Decoding is `MediaCodec`'s job. Everything that determines whether playback feels good — how much to buffer, when to switch bitrate, which of six audio tracks to pick, how to recover from a 503 on segment 47 — is policy. Policy has to be replaceable, so ExoPlayer made each policy an interface with a default implementation.
- **Playback outlives the UI.** Audio must keep playing when the Activity is gone, and it must be controllable from the lock screen, Bluetooth buttons, Assistant, Wear and Android Auto — none of which can touch your Activity. That forces a **service that owns the player** and an IPC-friendly control surface, which is exactly what `MediaSessionService` + `MediaSession` + `MediaController` are.

### 4 · 🏗️ How it works internally

| Layer | Tag | Role |
|---|---:|---|
| `ExoPlayer` (`ExoPlayerImpl`) | ✅ | Owns an internal **playback thread**; the public `Player` API is called from one app thread and posts messages to it |
| `MediaItem` | ✅ | Declarative description: URI, MIME hint, metadata, clipping, ad tag, `DrmConfiguration` |
| `MediaSource` / `MediaSource.Factory` | ✅ | Turns a `MediaItem` into a `Timeline` and `MediaPeriod`s; DASH/HLS/SmoothStreaming/progressive variants |
| `DataSource.Factory` | ✅ | Opens bytes — HTTP (OkHttp or the built-in `DefaultHttpDataSource`), file, content, cache, or your own auth-injecting wrapper |
| `TrackSelector` | ✅ | Picks audio/video/text renditions from renderer capabilities, language preference, viewport size and bandwidth estimate |
| `LoadControl` | ✅ | Answers "do we have enough buffered to start / to keep playing?" — `DefaultLoadControl` exposes min/max buffer and playback-resume thresholds |
| `Renderer` | ✅ | Feeds samples to `MediaCodec` and the output `Surface` / `AudioTrack` |
| `MediaSession` | ✅ | Publishes the player to the system and to other processes |
| `MediaController` | ✅ | Implements `Player`; forwards commands over IPC to the session's player |
| `AnalyticsListener` | ✅ | Every load, format change, dropped frame, stall and error, with timing |

**A play() call, end to end:**

1. `setMediaItem()` / `prepare()` are called on the app thread; `ExoPlayerImpl` posts to the playback thread. (`Player` is **not** thread-safe across arbitrary threads — use `player.applicationLooper`.)
2. `MediaSource.Factory` inspects URI/MIME and builds a DASH, HLS, SmoothStreaming or progressive source.
3. The source loads the manifest (or sniffs the container), producing a `Timeline` — the structure of what can be played, including live windows and ad breaks.
4. `TrackSelector` maps the available `TrackGroup`s onto the renderers, honouring `TrackSelectionParameters` (max resolution, preferred language, accessibility).
5. `LoadControl` gates the transition from `STATE_BUFFERING` to `STATE_READY`.
6. Renderers dequeue input buffers from `MediaCodec`, push decoded frames to the `Surface` and PCM to `AudioTrack`.
7. **ABR**: the adaptive track selection continuously re-estimates throughput and inspects buffer health, then switches rendition at a segment boundary. It can only choose among renditions the manifest offers — a player cannot rescue a bad ladder, a broken CDN or a buffer that is too small to absorb a jitter spike.

> 🌍 **Real-world analogy:** Think of **ExoPlayer** as a **just-in-time restaurant assembly line**. **`DataSource`** is the delivery truck bringing raw ingredients over HTTP or from the local pantry (`SimpleCache`). **`MediaSource` + Extractor** is the prep station that unpacks the boxes into timed portions (`Timeline` + encoded samples). **`TrackSelector`** is the head chef checking the customer's table size (`Viewport` resolution) and delivery truck speed (bandwidth estimate) to pick between the 720p or 1080p menu. **`LoadControl`** is the pass manager who refuses to ring the "Order Ready" bell (`STATE_READY`) until at least 2.5 seconds of plated food is sitting on the counter, and **`Renderer` (`MediaCodec`)** is the server placing frames onto the table (`Surface`) at the exact VSYNC timestamp.

#### Step-by-Step State Trace: Media3 / ExoPlayer Playback & Adaptive Bitrate (ABR) Pipeline

| Step | Caller / Internal Component | State Transition | Buffer Occupancy vs `DefaultLoadControl` Thresholds | Active Track & Codec Action | Why This Step Matters in Production |
|---:|---|---|---|---|---|
| **1** | UI (`applicationLooper`) calls `setMediaItem(hlsUri)` + `prepare()` | `STATE_IDLE` → **`STATE_BUFFERING`** | `0 ms` buffered (needs `bufferForPlaybackMs = 2,500 ms` to start) | `HlsMediaSource` fetches master + media playlist; produces `Timeline` | Cross-thread calls outside `applicationLooper` throw `IllegalStateException` |
| **2** | `DefaultTrackSelector` + `BandwidthMeter` | Still **`STATE_BUFFERING`** | `800 ms` buffered; initial throughput estimated at `6.2 Mbps` | Selects `1080p @ 4.5 Mbps` video `TrackGroup` + stereo AAC audio | Viewport constraints keep a 400×400 thumbnail from wastefully decoding 4K |
| **3** | `LoadControl.shouldStartPlayback()` | **`STATE_BUFFERING`** → **`STATE_READY`** (`isPlaying = true`) | Crosses **`2,500 ms`** (`bufferForPlaybackMs`); continues filling toward `minBufferMs` (`30,000 ms`) | `MediaCodecVideoRenderer` queues input buffers and renders first frame to `Surface` | Tuning `bufferForPlaybackMs` trades time-to-first-frame against immediate stall risk |
| **4** | User enters subway tunnel (network drops to `900 Kbps`) | Remains **`STATE_READY`** while buffer drains; if `0 ms` → **`STATE_BUFFERING`** | Buffer drains below safe horizon; on stall, requires **`5,000 ms`** (`bufferForPlaybackAfterRebufferMs`) to resume | ABR down-switches to `480p @ 750 Kbps` at next HLS segment boundary | Seamless codec adaptation avoids re-initializing `MediaCodec` when format switching is supported |
| **5** | `PlaybackService.onDestroy()` | **`STATE_READY`** → **`STATE_ENDED` / Released** | All ring buffers freed | `player.release()` **then** `mediaSession.release()` | Releasing in reverse order or leaking `ExoPlayer` exhausts hardware `MediaCodec` instances system-wide |

| Protocol | Tag | Module | Notes |
|---|---:|---|---|
| DASH | ✅ | `media3-exoplayer-dash` | Segment manifests; the usual choice for Widevine OTT |
| HLS | ✅ | `media3-exoplayer-hls` | Apple-origin, dominant for live and VOD on the open web |
| SmoothStreaming | 🔵 | `media3-exoplayer-smoothstreaming` | Legacy Microsoft ecosystem |
| Progressive (MP4/WebM) | ✅ | core | No adaptation; one rendition, range requests for seeking |

**Background playback** is a service, a session and a notification working together. `MediaSessionService` hosts the `Player` and `MediaSession`; the system promotes it to a foreground service and Media3 builds a `MediaStyle` notification from the session's metadata. `onCreate()` is called when the first controller is about to connect; `onDestroy()` must release both the player and the session.

**DRM**: `MediaItem.DrmConfiguration` points at a licence server. Widevine has two security levels that matter commercially:

| Level | Where keys and decode live | Practical consequence |
|---|---|---|
| **L1** | Keys and decryption inside the TEE; decoded frames never reach app-accessible memory | Studios normally allow HD/UHD |
| **L3** | Software crypto in the normal world | Licence policy typically caps to SD; also what you get in most emulators |

The level is a property of the device, not of your code. Your job is to detect it and choose a rendition policy rather than fail.

### 5 · Example

```kotlin
// Background audio playback: one service owns the player and the session.
@AndroidEntryPoint
class PlaybackService : MediaSessionService() {

    private var mediaSession: MediaSession? = null

    override fun onCreate() {
        super.onCreate()

        val player = ExoPlayer.Builder(this)
            // Route media over the app's OkHttp stack so auth, timeouts and
            // certificate pinning are configured in exactly one place.
            .setMediaSourceFactory(
                DefaultMediaSourceFactory(OkHttpDataSource.Factory(okHttpClient)),
            )
            .setLoadControl(
                DefaultLoadControl.Builder()
                    // Podcasts: buffer generously, users tolerate a slower start.
                    .setBufferDurationsMs(
                        /* minBufferMs = */ 30_000,
                        /* maxBufferMs = */ 120_000,
                        /* bufferForPlaybackMs = */ 2_500,
                        /* bufferForPlaybackAfterRebufferMs = */ 5_000,
                    )
                    .build(),
            )
            .build()

        player.addAnalyticsListener(PlaybackTelemetry(analytics))

        mediaSession = MediaSession.Builder(this, player).build()
    }

    override fun onGetSession(controllerInfo: MediaSession.ControllerInfo): MediaSession? =
        mediaSession

    override fun onDestroy() {
        // Release the player first, then the session (this is the order the docs use).
        mediaSession?.run {
            player.release()
            release()
            mediaSession = null
        }
        super.onDestroy()
    }
}
```

```kotlin
// The UI talks to a MediaController, which *is* a Player. The same code drives
// an in-process ExoPlayer or a cross-process session — the UI cannot tell.
class PlayerConnection(private val context: Context) {

    private var controllerFuture: ListenableFuture<MediaController>? = null

    fun connect(onReady: (Player) -> Unit) {
        val token = SessionToken(context, ComponentName(context, PlaybackService::class.java))
        val future = MediaController.Builder(context, token).buildAsync()
        controllerFuture = future
        future.addListener(
            { onReady(future.get()) },
            MoreExecutors.directExecutor(),
        )
    }

    fun release() {
        controllerFuture?.let(MediaController::releaseFuture)
        controllerFuture = null
    }
}
```

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />

<service
    android:name=".PlaybackService"
    android:foregroundServiceType="mediaPlayback"
    android:exported="true">
    <intent-filter>
        <action android:name="androidx.media3.session.MediaSessionService" />
        <action android:name="android.media.browse.MediaBrowserService" />
    </intent-filter>
</service>
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Missing `foregroundServiceType="mediaPlayback"` or the matching permission | The foreground service cannot start, or is killed shortly after promotion. This is a manifest bug that only reproduces on real background transitions. |
| Not releasing the session **and** the player | Leaks a `MediaCodec` instance and a system session. Codecs are a global, limited resource — a leaked one can make the *next* playback fail to initialise. |
| Calling `Player` methods from the wrong thread | `Player` must be accessed from `player.applicationLooper`. Cross-thread calls throw or corrupt state; the symptom is usually an inexplicable `IllegalStateException`. |
| Multiple `SimpleCache` instances over one directory | The cache index is exclusive per directory. A second instance throws or corrupts. Make it a process singleton. |
| `LoadControl` tuned for one content type | Long buffers smooth playback but delay first frame and hold memory; short buffers start fast and rebuffer on the train. Tune per content type, and measure both metrics. |
| DRM level assumed | Widevine L3 devices are common; requesting an HD rendition on one fails licence acquisition rather than degrading. Query the level and pick a policy. |
| Offline downloads without `DownloadService` requirements | `DownloadManager` needs a foreground `DownloadService`, `Requirements` (network type, charging) and a notification, or downloads stop silently in the background. |
| Assuming `onTaskRemoved` stops playback | By default the service keeps running if playback is ongoing. If you want swipe-to-dismiss to stop audio, override it (`pauseAllPlayersAndStopSelf()` is the current helper, marked `@UnstableApi`). |
| `@UnstableApi` surfaces | Media3 marks a large part of its API unstable; using it requires opt-in and accepts breakage across minor versions. Isolate those call sites. |
| Playing a tiny UI sound with ExoPlayer | Initialising a full player costs far more than the sound. Use `SoundPool`. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "ExoPlayer decodes video itself." | It uses platform `MediaCodec` (hardware where available). ExoPlayer owns *policy* — buffering, adaptation, track selection — not decoding. Software decoder extensions exist as separate opt-in modules. |
| "Media3 is a rewrite of ExoPlayer." | It is primarily a repackaging and API unification under `androidx.media3`, with `Player` as the shared interface for local and remote playback. |
| "ABR will fix stalling." | Adaptation chooses among renditions the manifest offers. If the ladder has a 3 Mbps floor and the user has 1 Mbps, the only outcome is rebuffering. |
| "A `MediaSession` is for the notification." | The notification is one client. The session is the IPC contract for Assistant, Auto, Wear, Bluetooth AVRCP and system media controls. |
| "Bigger buffers are always better." | They trade startup latency and memory for smoothness, and they waste user data when people skip. Measure startup time, rebuffer ratio *and* wasted bytes. |
| "L1 vs L3 is about the licence server." | It is a device hardware property. The server only decides what policy to apply to the level the device reports. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Media3 ExoPlayer | ❌ Cost |
|---|---|---|
| Behaviour control | Playback logic ships with your app, not the OS | You now own playback bugs on every device |
| Formats | DASH, HLS, SmoothStreaming, progressive, DRM, subtitles, offline | Each protocol is a separate artifact you must include |
| Binary size | Core is a few hundred KB; you add only the modules you need | Materially larger than `MediaPlayer`, which is free (already in the OS) |
| Memory | Buffer sizes are explicit and tunable | Buffers are real heap. A 120 s video buffer is tens of MB. |
| Observability | `AnalyticsListener` exposes startup, stalls, dropped frames, load errors | You must build the pipeline that collects and aggregates it |
| Background playback | `MediaSessionService` integrates with every system controller surface | Foreground service types, permissions and notification policy are yours to get right |
| Complexity | Every policy is replaceable | Every policy is also *mis*-configurable, and defaults are usually right |

### 9 · 🎯 When to use / avoid

| Need | Decision | Use instead |
|---|---|---|
| Streaming audio or video from a network | 🟢 Media3 ExoPlayer | — |
| Adaptive streaming, DRM, subtitles, offline | 🟢 Media3 + the relevant module | — |
| Lock-screen / Auto / Wear / Assistant control | 🟢 `MediaSessionService` + `MediaSession` | — |
| A short UI sound effect or haptic-style cue | 🔴 Overkill | ✅ `SoundPool` |
| A silent looping background animation | 🔴 Wrong tool | ✅ Lottie, or an animated vector drawable |
| Recording video from the camera | 🔴 Wrong direction | ✅ CameraX `VideoCapture` / `MediaRecorder` |
| Editing, transcoding or compositing | 🟠 Not the player | ✅ Media3 **Transformer** |
| One local MP3 in a utility app, no controls, no background | 🟠 Judgement call | `MediaPlayer` is still acceptable here |

### 10 · 🔍 How to observe it

| Signal | How |
|---|---|
| Startup latency, rebuffer ratio, dropped frames | `AnalyticsListener` → your analytics pipeline; aggregate per content type and network |
| What the player actually decided | Media3's event-logger output in logcat (verbose playback state, track selection, load events) |
| Codec and surface behaviour | Perfetto with the media tracks; `adb shell dumpsys media.metrics` |
| Widevine level on this device | `MediaDrm.getPropertyString("securityLevel")` |
| Session and notification state | `adb shell dumpsys media_session` |
| Buffer behaviour | `Player.getTotalBufferedDuration()` sampled over a session, correlated with rebuffer events |
| Cache effectiveness | `SimpleCache` key/space counters, plus CDN-side hit ratio |

### 11 · 📚 References

- Media3 ExoPlayer — <https://developer.android.com/media/media3/exoplayer>
- Background playback with `MediaSessionService` — <https://developer.android.com/media/media3/session/background-playback>
- Controlling playback with `MediaController` — <https://developer.android.com/media/media3/session/control-playback>
- DASH · HLS · live streaming — <https://developer.android.com/media/media3/exoplayer/dash> · <https://developer.android.com/media/media3/exoplayer/hls> · <https://developer.android.com/media/media3/exoplayer/live-streaming>
- DRM — <https://developer.android.com/media/media3/exoplayer/drm> · Widevine overview — <https://developers.google.com/widevine/drm/overview>
- Downloading media — <https://developer.android.com/media/media3/exoplayer/downloading-media>
- Customization (`LoadControl`, `TrackSelector`, `DataSource`) — <https://developer.android.com/media/media3/exoplayer/customization> · <https://developer.android.com/media/media3/exoplayer/track-selection>
- `DefaultLoadControl` · `MediaSessionService` reference — <https://developer.android.com/reference/androidx/media3/exoplayer/DefaultLoadControl> · <https://developer.android.com/reference/androidx/media3/session/MediaSessionService>
- `PlayerView` — <https://developer.android.com/media/media3/ui/playerview>
- Cross-chapter: [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) for `MediaPlayer` vs `ExoPlayer`, `LoadControl` tuning, Reels/TikTok `SimpleCache` preloading, `SurfaceView` vs `TextureView`, `MediaSessionService`, `AudioFocus`, and Widevine DRM.

---

## Apollo GraphQL

### 1 · In one line

✅/🟠 **Apollo Kotlin** is a schema-driven GraphQL client: it generates typed operations from `.graphql` files at build time, and optionally maintains a **normalized cache** that stores objects by identity rather than responses by URL.

### 2 · The problem it solves

Hand-writing a GraphQL client means hand-writing the query string, a request DTO, a response DTO, and the nullability rules — for every operation — and then keeping all four in sync with a schema you do not control. GraphQL's whole premise is that the client picks the fields, which means the response shape is different for every call site. Reflection-based JSON mapping cannot express that; only codegen can.

The second problem is caching, and it is the interesting one. REST caching is URL-keyed: `GET /feed` and `GET /article/42` are two independent cache entries even when the feed response embedded the full article 42. Update the article and you must know, by hand, which endpoints to invalidate. In GraphQL that combinatorial explosion is worse, because clients compose arbitrary field sets — the same `Article` appears inside dozens of query shapes.

### 3 · Why it was designed this way

A normalized cache flips the key from *request* to *object identity*. Each object in a response is extracted and stored under a cache ID; parent objects hold **references** rather than embedded copies. Write `Article:42` once from a mutation, and every cached query that referenced `Article:42` now reads the new value — because they never held a copy in the first place.

That design has one hard requirement, and it is the crux of every Apollo adoption decision: **objects must be identifiable**. Apollo's default cache ID is the object's *field path* in the query (`favoriteBook.author`), which does not deduplicate at all — `author(id: "au456")` fetched by a different query becomes a second entry with the same data. You must opt in to identity, either declaratively (schema directives that tell codegen which fields form the ID, and enforce at compile time that operations request them) or programmatically (your own resolver). Declarative is recommended, and prefixes IDs with the type name so they are globally unique: `Author:au456`.

### 4 · 🏗️ How it works internally

| Piece | Role | Production concern |
|---|---|---|
| Schema (`schema.graphqls`) | The contract, checked into the repo | Schema drift must fail CI, not users. Download it in a scheduled job and diff. |
| Operation files (`.graphql`) | Queries, mutations, subscriptions as source | For public APIs, prefer persisted/allow-listed operations so clients cannot send arbitrary queries |
| Apollo Gradle plugin | Generates Kotlin models, adapters and a typed `ApolloClient` API | Codegen cost scales with operation count and response depth; generated classes are public API of that module |
| `ApolloClient` | Execution: HTTP, WebSocket, interceptors, batching | Wraps OkHttp on Android; share the app's client |
| Normalized cache | `MemoryCache` (LRU) and/or `SqlNormalizedCache` | Now a **separate library** (`com.apollographql.cache:*`) with its own compiler plugin |
| `ApolloStore` | The read/write API over the cache | `clearAll()` is the blunt instrument; expiration, trimming and garbage collection are the precise ones |
| Watchers | `.watch()` emits when a cache write would change this query's result | This is the payoff — and it only works if IDs are configured |

**How normalization actually stores a response.** For a query returning a `Book` with a nested `Author`, the cache holds three records, not one document:

```text
"Book:bk123"   : { id: "bk123", title: "…", author: ApolloCacheReference{Author:au456} }
"Author:au456" : { id: "au456", name: "…" }
"QUERY_ROOT"   : { favoriteBook: ApolloCacheReference{Book:bk123} }
```

`QUERY_ROOT` is always present once anything is cached; it holds a reference per top-level field, including its arguments. A read walks references; a write diffs records and notifies watchers whose result would change.

**Fetch policies** decide where a read comes from. With a normalized cache configured, the client-wide default is `FetchPolicy.CacheFirst`; `NetworkOnly`, `CacheOnly`, `NetworkFirst` and `CacheAndNetwork` are the alternatives — `CacheAndNetwork` is the one that renders instantly and then refreshes.

**Chaining** puts a `MemoryCacheFactory` in front of a `SqlNormalizedCacheFactory`: reads check each in order and stop at the first hit; writes propagate down the chain.

### 5 · Example

```kotlin
// Cache setup. Note: the normalized cache lives in its own artifacts
// (com.apollographql.cache:normalized-cache / normalized-cache-sqlite) and
// cache() is an extension generated by the Apollo compiler plugin.
val cacheFactory = MemoryCacheFactory(maxSizeBytes = 10 * 1024 * 1024)
    .chain(SqlNormalizedCacheFactory(context, "apollo.db"))

val apolloClient = ApolloClient.Builder()
    .serverUrl("https://api.example.com/graphql")
    .okHttpClient(appOkHttpClient)   // share auth, timeouts, pinning
    .cache(cacheFactory)
    .build()
```

```kotlin
// The repository is the only place Apollo types exist. Everything above it sees domain types.
class ApolloFeedRepository(
    private val apolloClient: ApolloClient,
) : FeedRepository {

    // CacheAndNetwork: paint from cache immediately, then repaint from the server.
    // watch() keeps emitting when *any* write touches an object this query references —
    // including a write made by a completely different query or mutation.
    override fun observeFeed(): Flow<List<Article>> =
        apolloClient.query(FeedQuery())
            .fetchPolicy(FetchPolicy.CacheAndNetwork)
            .watch()
            .map { response ->
                response.data?.feed?.map { it.toDomain() }.orEmpty()
            }

    // The mutation returns the updated Article. Because it is normalized under the same
    // cache ID, every live watcher above sees the change with no manual invalidation.
    override suspend fun bookmark(id: ArticleId) {
        apolloClient.mutation(BookmarkArticleMutation(id.value))
            .execute()
            .dataAssertNoErrors
    }
}
```

> 🟡 *Targeted eviction of a single record and the exact `CacheKey` constructor have changed across normalized-cache versions. `apolloClient.apolloStore.clearAll()` is the documented blunt reset; for per-object lifetime prefer the cache library's expiration, trimming and garbage-collection features and verify the current API against the Apollo Kotlin caching docs.*

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Cache IDs not configured | You get a normalized cache with *no* normalization — path-keyed records, duplicate entries for the same object, and watchers that never fire cross-query. This is the single most common Apollo disappointment. |
| A query omits the ID field | The object cannot be identified, so it is stored under its path. Declarative IDs make this a **compile-time** error, which is why they are recommended over programmatic resolvers. |
| `dataAssertNoErrors` on a partial response | GraphQL can return data *and* errors. Asserting throws away a usable partial result; ignoring errors ships silent nulls. Decide deliberately per operation. |
| Generated code is public API | Generated operation classes live in the module that ran codegen. If that module is `:app`, everything depends on it. Put GraphQL in a data module. |
| Codegen build cost | Build time scales with operation count and selection depth. Large schemas with hundreds of operations are a measurable CI cost. |
| Subscriptions over WebSocket | Long-lived sockets fight Doze and background limits, and a server restart produces a reconnect storm from every client at once. Add jittered backoff, and stop subscriptions when the UI is not visible. |
| SQLite cache growth | The normalized store grows with every distinct object seen. Without expiration or trimming it becomes a slow, large file. |
| Schema drift | A server-side field removal is a client crash or silent null, discovered by users. Diff the schema in CI. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Adding the normalized cache makes the app consistent." | Only if objects are identifiable. Without cache IDs it is an LRU of query paths. |
| "GraphQL removes the need for a cache strategy." | It moves the strategy from URLs to object identity. It does not remove invalidation — it makes it tractable. |
| "The HTTP cache and the normalized cache are alternatives." | They solve different problems. The HTTP cache is coarse and cheap to set up; the normalized cache is fine-grained and is what enables watchers. Apollo documents both. |
| "One query per screen is a good default." | Overlapping selections are precisely what normalization rewards. Deduplicated objects mean the second screen often renders from cache. |
| "Apollo replaces the repository layer." | `ApolloClient` is a transport plus a cache. Domain mapping, error policy and offline behaviour are still yours. |
| "Subscriptions are just a Flow." | They are a socket with a lifecycle, a reconnect policy, and a battery cost. Treat them as a resource, not a stream. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Apollo | ❌ Cost |
|---|---|---|
| Type safety | Models generated from the real schema; nullability matches the contract | Regenerate on every schema change; generated classes churn in diffs |
| Consistency | One write updates every live query referencing that object | Requires identity configuration and discipline in every operation |
| Network efficiency | Client selects exactly the fields it renders | Deep selections and fragments make responses harder to reason about |
| Build time | — | Codegen is a real task on every schema/operation change |
| Binary size | Generated adapters are compact and reflection-free | Grows linearly with operation count; a small feature can add a lot of generated code |
| Offline | SQLite normalized cache gives genuine offline reads | Another persistent store to migrate, trim and test |
| Testability | `ApolloClient` can be pointed at MockWebServer; test builders exist | Cache behaviour needs its own tests — it is state, not a function |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| Backend is GraphQL-first with governed schema and stable IDs | 🟢 Apollo with normalized cache | — |
| Backend is GraphQL but you use three queries in one screen | 🟠 Apollo without normalization | Plain HTTP cache; skip the cache library |
| REST backend | 🔴 Do not add GraphQL to the client | ✅ Retrofit + OkHttp + kotlinx.serialization → [12](12-networking-serialization-images.md) |
| A GraphQL endpoint you call once, from one screen | 🔺 Codegen for one query is not worth it | Post the query as a string body via Retrofit |
| Publishing an SDK | 🔺 Do not expose Apollo types | Wrap; generated models must not be your public API |
| Realtime updates needed | 🟠 Subscriptions, with a lifecycle policy | FCM push + refetch is often cheaper on battery |

### 10 · 🔍 How to observe it

| Signal | How |
|---|---|
| What is actually in the cache | Inspect the SQLite cache file with Android Studio's **Database Inspector** |
| Which operations hit network vs cache | An `ApolloInterceptor` that logs operation name and fetch policy outcome |
| Wire traffic | Android Studio **Network Inspector**, or Chucker on debug builds |
| Cache size growth | File size of the cache database over a long session |
| Codegen cost | `./gradlew :data:generateApolloSources --scan` or Gradle build scan task timings |
| Schema drift | Download the schema in CI and diff against the checked-in copy |

### 11 · 📚 References

- Apollo Kotlin docs — <https://apollographql.com/docs/kotlin>
- Normalized caches (cache IDs, chaining, fetch policies) — <https://www.apollographql.com/docs/kotlin/caching/normalized-cache>
- Query watchers — <https://www.apollographql.com/docs/kotlin/caching/query-watchers>
- Apollo Kotlin repository — <https://github.com/apollographql/apollo-kotlin>
- REST/OkHttp caching for comparison → [12 · Networking, Serialization & Images](12-networking-serialization-images.md)

---

## Stetho

### 1 · In one line

🔴 **Stetho** was Meta's in-process debug bridge that exposed a running Android app to **Chrome DevTools** — network, SQLite, view hierarchy, preferences and a JavaScript console. The repository is **archived**, the last release is **1.6.0**, and everything it did is now done better out-of-process by Android Studio's inspectors or, for network alone, by Chucker.

### 2 · The problem it solves

In 2015 there was no Network Profiler, no Database Inspector, and no Layout Inspector worth using. Debugging an Android app's HTTP traffic meant either `Log.d` of a truncated response body, or configuring a desktop proxy with a custom CA certificate — which the app's `network_security_config` may not trust. Inspecting the app's SQLite database meant `adb shell run-as <pkg> cat databases/foo.db` pulled to a laptop and opened in a separate tool, with no way to run a query against the *live* database. Inspecting the view tree meant `hierarchyviewer`, which required a debuggable build and often did not connect.

Stetho's insight was that Chrome DevTools already had excellent UI for exactly these jobs — a network waterfall, a DOM tree with live styles, a SQL console — and that its wire protocol was documented. So instead of building new tooling, Stetho made the Android app *pretend to be a Chrome page*.

### 3 · Why it was designed this way

The constraint in 2015 was that **there was no supported out-of-process channel** into a running app's internals. JDWP existed for the debugger, but nothing exposed "the list of SQLite databases this app has open" or "the current View tree". So Stetho put the server *inside the app*: it is the only place with access to those objects.

That choice bought immediate, enormous leverage — a full DevTools UI for two lines of setup — and it created every one of the problems that eventually killed the category.

### 4 · 🏗️ How it works internally

1. `Stetho.initializeWithDefaults(this)` in `Application.onCreate()` starts a listener thread on an **abstract Unix domain socket** inside the app process. `adb` can forward local-abstract sockets, which is how a desktop tool reaches into a device process at all.
2. Chrome's `chrome://inspect` page enumerates forwarded sockets via ADB and shows an **Inspect** button per app.
3. The two sides then speak the **Chrome DevTools Protocol** over WebSocket. Stetho implements the *server* half of several CDP domains inside your app: `Network`, `Database`, `DOM`/`CSS`, `Console`, `Page`.
4. Each domain is backed by an in-app adapter:
   - **Network** — a `StethoInterceptor` added to OkHttp as a **network interceptor** (so it sees on-wire bytes, and must be added last to see the effects of other interceptors). For `HttpURLConnection` there is `StethoURLConnectionManager`, with the documented caveat that you must add `Accept-Encoding: gzip` yourself and handle the compressed response for sizes to be reported correctly.
   - **Database** — enumerates the app's database files and opens them to run the SQL you type in DevTools against the *live* file.
   - **DOM/CSS** — walks the `View` tree and renders it as a fake DOM, mapping view properties onto CSS-looking attributes, with hover-to-highlight via an overlay.
   - **Console** — optional Rhino-based JS runtime (`stetho-js-rhino`) evaluating expressions against app objects.
5. A parallel channel, **`dumpapp`**, gave a CLI into the same process via pluggable `DumperPlugin`s.

Artifacts: `com.facebook.stetho:stetho`, `stetho-okhttp3`, `stetho-urlconnection`, `stetho-js-rhino`. Licence: MIT.

**Why the whole category faded:**

| Force | Effect on in-process bridges |
|---|---|
| **Hidden-API restrictions (API 28+)** | Reflecting into framework internals to read the view tree, open database handles or inspect preferences moved from "fragile" to "blocked". Greylist/blocklist enforcement broke this class of tool by design. |
| **It ships real code into your app** | A socket server, threads, an `Application` initialiser and reflection — inside your process. `debugImplementation` is a build-configuration discipline, not a guarantee, and a mis-scoped dependency ships a debug server to production. |
| **Protocol coupling** | Chrome DevTools Protocol evolved on Chrome's schedule. A library that impersonates a browser page must chase a moving target forever. |
| **Tooling moved out-of-process** | Android Studio's App Inspection connects to the device through the IDE's transport pipeline and on-device inspector agents — **no dependency, no app code, works on any debuggable build**. That is strictly better on every axis except "works in a browser". |
| **The 90% case got a smaller tool** | Most people wanted to see HTTP traffic. Chucker does that with an interceptor, an in-app UI and a no-op release artifact — a far smaller blast radius than a DevTools server. |

### 5 · Example

```kotlin
// 🔵 What a 2016 debug stack looked like — kept here only so you recognise it in old code.
class LegacyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) {
            Stetho.initializeWithDefaults(this)   // starts the in-process DevTools server
        }
    }
}

val legacyClient = OkHttpClient.Builder()
    // Network interceptor, added LAST so it observes what actually goes on the wire.
    .addNetworkInterceptor(StethoInterceptor())
    .build()
```

```kotlin
// ✅ The 2026 replacement. Nothing in the app knows about the Network, Database or
// Layout Inspectors — they attach from Android Studio to any debuggable build.
// The only dependency left is the one that genuinely earns its place.
val client = OkHttpClient.Builder()
    .apply {
        if (BuildConfig.DEBUG) {
            addInterceptor(ChuckerInterceptor.Builder(context).build())
        }
    }
    .build()

// Removal checklist for a legacy module:
//   1. delete the stetho* dependencies (including stetho-okhttp3 / -urlconnection)
//   2. delete Stetho.initializeWithDefaults and the StethoInterceptor
//   3. delete any -keep rules that named com.facebook.stetho.**
//   4. re-run the release build and confirm the DEX shrank
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| It is **archived** | No fixes, no security patches, no `targetSdk` compatibility work. Anything it reflects into can break on the next platform release with no recourse. |
| Debug-only is a convention, not a guarantee | A `implementation` instead of `debugImplementation`, or a library that transitively depends on it, ships a debug socket server in your release APK. |
| It opens a socket in your process | On a shared or rooted device, anything that can reach the abstract socket namespace can talk to it. |
| Reflection-based inspection | View-tree and database inspection depend on framework internals; hidden-API restrictions from API 28 onward are the reason it degraded rather than being "fixed". |
| `StethoURLConnectionManager` sizes | Reported payload sizes are wrong unless you add `Accept-Encoding: gzip` and decompress yourself — documented, and easy to misread as a network bug. |
| Leftover keep rules | Removing the dependency but leaving `-keep class com.facebook.stetho.**` keeps a hole in your shrinking configuration forever. |
| Old tutorials | A great deal of still-highly-ranked Android debugging content recommends Stetho. It was correct in 2017 and is wrong now. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Stetho is fine, it's just old." | It is archived. On Android, "old" specifically means "reflects into internals that hidden-API enforcement now blocks". |
| "Chucker is a modern Stetho." | Chucker replaces only the **network** domain, and does it as a plain OkHttp interceptor with an in-app UI — no protocol bridge, no socket server, no framework reflection. |
| "Android Studio's inspectors need a library." | They do not. App Inspection attaches to any debuggable process. That is the entire point of moving out-of-process. |
| "Chrome DevTools is a better UI than the IDE." | It was, in 2015. The Network, Database, Layout and Background Task Inspectors now live next to your code, your logcat and your debugger. |
| "Flipper is the maintained successor." | Flipper's repository is **archived** too. Do not migrate from one archived debug bridge to another. |

### 8 · ✅❌ Pros & cons

Historical assessment — this table exists so you can justify *removing* it, not adopting it:

| Dimension | ✅ What it did well (2015–2019) | ❌ Why it is a liability now |
|---|---|---|
| Coverage | Network, SQLite, prefs, view tree, JS console in one UI | Every one of those is covered out-of-process today |
| Setup | Two lines and a Chrome tab | Two lines that start a socket server in your process |
| Binary size | Modest for what it did | Pure cost in a release build; keep rules make it worse |
| Startup cost | Init on a background thread | Still an `Application.onCreate()` participant in debug builds |
| Maintenance | Actively developed for years | **Archived**; last release 1.6.0 |
| Security | Debug-only by convention | Debug bridge in-process is a real release-build risk |
| Compatibility | Excellent for its era | Hidden-API enforcement undermined its inspection model |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| New project | 🔴 Never add it | ✅ Android Studio Network / Database / Layout / Background Task Inspectors |
| Inspecting HTTP traffic | 🔴 Not Stetho | ✅ Network Inspector; ✅ Chucker for on-device, shareable captures |
| Browsing or querying the app database | 🔴 Not Stetho | ✅ Database Inspector — live queries against the running app |
| Inspecting the view or Compose tree | 🔴 Not Stetho | ✅ Layout Inspector, which understands Compose |
| Inspecting WorkManager jobs | 🔴 Not Stetho | ✅ Background Task Inspector |
| A legacy app that still has it | 🟢 Remove it | Remove the dependency, the initialiser, the interceptor **and** the keep rules |
| You genuinely need a scriptable in-app console | 🔺 Rarely correct | A debug-only `BroadcastReceiver` or dev-menu screen you own and can audit |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Is Stetho still in the app? | `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` and grep `stetho` — check **release**, not debug |
| Did it leak into the release APK? | APK Analyzer → DEX → look for `com.facebook.stetho` |
| Are stale keep rules still active? | `./gradlew :app:analyzeReleaseR8Config` (AGP 9.3+) and search for `stetho` |
| Is anything still initialising it? | Grep for `Stetho.initialize` and `StethoInterceptor` |
| What replaced it, and does it work? | Android Studio → **App Inspection** tool window on a debuggable build |

### 11 · 📚 References

- Stetho repository (**archived**, MIT, last release 1.6.0) — <https://github.com/facebook/stetho>
- Flipper repository (**archived**) — <https://github.com/facebook/flipper>
- Chucker — <https://github.com/ChuckerTeam/chucker>
- Database Inspector — <https://developer.android.com/studio/inspect/database>
- Layout Inspector — <https://developer.android.com/studio/debug/layout-inspector>
- Background Task Inspector — <https://developer.android.com/studio/inspect/task>
- Network profiling — <https://developer.android.com/studio/profile/network-profiler>
- Observability strategy → [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md)

---

## Chucker & network debugging

### 1 · In one line

✅ **Chucker** is an OkHttp interceptor that records every request/response into an on-device database and surfaces them in an in-app UI plus a notification — the on-device complement to Android Studio's Network Inspector, and the tool you hand to a QA engineer who has a bug on a train.

### 2 · The problem it solves

Network bugs are reported by people who are not sitting at your desk. A tester says "the feed was empty on the 08:14 to Reading" and you have no capture. The desktop options all assume proximity: the Network Inspector needs a USB-attached debuggable process; a proxy like Charles needs the device on your Wi-Fi *and* a user-installed CA that, since API 24, apps do not trust unless `network_security_config` explicitly opts in with `<debug-overrides>`.

The naive alternative — `HttpLoggingInterceptor` at `Level.BODY` — writes full request and response bodies to logcat. That works, and it is also how bearer tokens, session cookies, addresses and payment metadata end up in bug-report attachments, OEM log collectors and any `adb logcat` running on any machine the device is plugged into.

### 3 · Why it was designed this way

Chucker's design follows from one decision: **capture on the device, present on the device**. That makes it an OkHttp `Interceptor` — the extension point OkHttp already offers — writing to a small local database, with an Activity to browse it and a notification so the tester notices it is recording.

The release-safety story follows from the same constraint. Because it must be present at compile time (your code references `ChuckerInterceptor`), it ships **two artifacts with the same API**: the real `library` for debug, and `library-no-op` whose builder produces an interceptor that does nothing. Your `debugImplementation`/`releaseImplementation` pair means release builds compile against a no-op and carry no UI, no database and no capture.

Understanding **where** to place it requires OkHttp's two-layer interceptor model:

| Layer | Sees | Runs |
|---|---|---|
| Application interceptor | The request you built and the final response | **Once** per call — not per redirect, not per retry. Does not see the `Content-Encoding: gzip` that `BridgeInterceptor` adds and transparently decompresses. |
| Network interceptor | The bytes actually on the wire, including added headers and compressed bodies | **Once per network request** — so twice across a redirect, again on a retry |

### 4 · 🏗️ How it works internally

1. `ChuckerInterceptor` is added to the `OkHttpClient`. On each call it reads the request, and — critically — reads the response body **through a buffered copy** rather than consuming it, because an OkHttp `ResponseBody` can be consumed exactly once. That copy is why a `maxContentLength` cap exists: without it, a 200 MB download would be buffered into the capture store.
2. The captured transaction (method, URL, headers, status, timing, sizes, bodies up to the cap) is written to a local database.
3. A notification shows recent transactions; tapping it opens the in-app browser Activity, where transactions can be searched, viewed and exported/shared.
4. Sensitive values are redacted through explicitly configured header and query-parameter redaction — nothing is redacted by default.
5. In release builds the no-op artifact provides the same builder and an interceptor that returns `chain.proceed(chain.request())` unchanged.

`HttpLoggingInterceptor` (from OkHttp itself) is the lower-tech sibling: levels `NONE`, `BASIC`, `HEADERS`, `BODY`, plus `redactHeader(name)` — which, like Chucker's redaction, only redacts the headers you name.

### 5 · Example

```kotlin
// Debug-only capture, with redaction, size caps, and a release path that is a no-op.
@Provides
@Singleton
fun provideOkHttpClient(
    @ApplicationContext context: Context,
    authInterceptor: AuthInterceptor,
): OkHttpClient = OkHttpClient.Builder()
    .addInterceptor(authInterceptor)
    .apply {
        if (BuildConfig.DEBUG) {
            addInterceptor(
                ChuckerInterceptor.Builder(context)
                    // Never let a large download be buffered into the capture store.
                    .maxContentLength(250_000L)
                    // Nothing is redacted unless you name it.
                    .redactHeaders("Authorization", "Cookie", "Set-Cookie", "X-Api-Key")
                    .alwaysReadResponseBody(false)
                    .build(),
            )
        }
    }
    .build()
```

```kotlin
// ❌ Ships tokens and PII to logcat. BASIC is the highest level that is safe by default.
val bad = HttpLoggingInterceptor().apply { level = HttpLoggingInterceptor.Level.BODY }

// ✅ Body logging only in debug, headers redacted, BASIC otherwise.
val logging = HttpLoggingInterceptor().apply {
    level = if (BuildConfig.DEBUG) {
        HttpLoggingInterceptor.Level.BODY
    } else {
        HttpLoggingInterceptor.Level.BASIC
    }
    redactHeader("Authorization")
    redactHeader("Cookie")
}

val client = OkHttpClient.Builder()
    .addInterceptor(logging)          // application layer: one entry per call
    // .addNetworkInterceptor(logging) // network layer: one entry per redirect/retry, gzip visible
    .build()
```

```groovy
// build.gradle — the two-artifact split is what makes release builds safe.
debugImplementation   "com.github.chuckerteam.chucker:library:$chuckerVersion"
releaseImplementation "com.github.chuckerteam.chucker:library-no-op:$chuckerVersion"
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| `Level.BODY` in a release build | Tokens, cookies and PII in logcat, captured by bug reports and OEM log pipelines. This is a data-protection incident, not a debug convenience. |
| Nothing is redacted by default | Both Chucker and `HttpLoggingInterceptor` redact only headers you name. Add them at the same time you add the interceptor, not later. |
| Interceptor **order** | Chucker placed before your auth interceptor will not show the `Authorization` header, because it has not been added yet. Add capture last in the application-interceptor list. |
| Application vs network layer | At the application layer you see one entry per call and a decompressed body; at the network layer you see every redirect and retry and a gzipped body. Choosing the wrong one makes retry bugs invisible or duplicates entries. |
| Large responses | Without `maxContentLength`, a large download is buffered into the capture database and can OOM the app or fill storage. |
| Streaming and SSE | Interceptors that buffer a body break streaming responses. Exclude those endpoints. |
| Only the `-no-op` artifact is release-safe | Depending on `library` from `implementation` ships the full UI, database and notification to production. |
| It is still a dependency in debug | It contributes an Activity, a notification channel and a database to debug builds. That is a fair price — just do not benchmark on a debug build and blame the framework. |
| Proxy debugging needs config | Charles/Proxyman need a `network_security_config` with `<debug-overrides>` trusting user CAs, and that file must be debug-only. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "The Network Inspector makes Chucker redundant." | The Inspector needs the device attached to your IDE. Chucker records on a tester's device in the field and lets them share the capture. Different problems. |
| "Chucker shows what's on the wire." | By default it is an *application* interceptor: it sees your request before OkHttp's bridge adds headers, and the decompressed response. For on-wire bytes you need a network interceptor. |
| "The no-op artifact is just a safety net." | It is a compile-time requirement: your production code references `ChuckerInterceptor`, so something with that API must exist in the release variant. |
| "Logging is free." | `Level.BODY` buffers and stringifies every body. On a list screen doing 30 requests that is measurable allocation churn, plus logcat throughput. |
| "Redaction covers the body." | Header redaction does not touch the body. A token in a JSON payload is logged in full. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Chucker | ❌ Cost |
|---|---|---|
| Field debugging | Captures on a tester's device, shareable | Adds an Activity, notification and database to debug builds |
| Setup | One interceptor; no proxy, no CA, no cable | Correct placement in the interceptor list is easy to get wrong |
| Release safety | Real `-no-op` artifact with the same API | Only if the `debugImplementation`/`releaseImplementation` split is actually used |
| Memory | Body caps are configurable | Buffering is inherent; uncapped it is an OOM waiting to happen |
| Coverage | Everything that goes through OkHttp | Nothing that does not — WebView, native code, third-party SDKs with their own stack |
| vs Network Inspector | On-device, persistent, exportable | Less integrated: no timeline correlation with CPU/memory in the IDE |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| Debugging at your desk with the device attached | 🟠 You may not need Chucker | ✅ Android Studio Network Inspector |
| QA reporting network issues from the field | 🟢 Chucker | — |
| Verifying headers, retries and redirects on the wire | 🟢 A **network** interceptor (Chucker or logging) | — |
| Inspecting TLS-level behaviour or non-OkHttp traffic | 🔴 Interceptors cannot see it | A proxy with `<debug-overrides>`, or `tcpdump`/PCAP on a rooted device |
| Any capture in a release build | 🔴 Never | Server-side logging and structured client telemetry → [15](15-crash-anr-and-observability.md) |
| Streaming/SSE/large-download endpoints | 🔺 Exclude them | Cap content length, or skip capture for those paths |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Is capture actually recording? | The Chucker notification appears on the first request in a debug build |
| Is it in the release APK? | APK Analyzer → DEX → search `com.chuckerteam` (the no-op artifact should be tiny) |
| Which interceptors are installed and in what order? | Log `client.interceptors` and `client.networkInterceptors` at startup in debug |
| Are secrets reaching logcat? | Run `adb logcat` on a debug build and search the output for `Bearer` and `Set-Cookie` before you ship the logging config |
| Retry/redirect behaviour | Compare application-layer entry count with network-layer entry count for the same call |

### 11 · 📚 References

- Chucker — <https://github.com/ChuckerTeam/chucker>
- Network profiling in Android Studio — <https://developer.android.com/studio/profile/network-profiler>
- OkHttp interceptors, `HttpLoggingInterceptor` and the full networking stack → [12 · Networking, Serialization & Images](12-networking-serialization-images.md)
- Logging and PII policy → [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md) · [18 · Security & Privacy](18-security-and-privacy.md)

---

## Timber & LeakCanary

### 1 · In one line

✅ **Timber** is a ~250-line logging facade that lets you decide at runtime where logs go; ✅ **LeakCanary** is a debug-only agent that watches destroyed objects, dumps the heap when one survives, and tells you the exact reference chain holding it. Both are small, both are Square libraries, and both earn their place — the full treatment lives in [15 · Observability](15-crash-anr-and-observability.md) and [14 · Performance & Memory](14-performance-and-memory.md).

### 2 · The problem it solves

**Timber:** `android.util.Log` hard-codes two decisions at every call site — the tag and the destination. So teams write `Log.d(TAG, ...)` with a `TAG` constant per class, then discover they cannot route logs to Crashlytics without editing thousands of call sites, and cannot strip debug logs from release without R8 rules that are easy to get subtly wrong.

**LeakCanary:** an Android memory leak is almost always the same shape — something with a long lifetime (a static field, a singleton, a running thread, an un-unregistered listener) holds something with a short lifetime (an `Activity`, a `Fragment`, a `View`, a `ViewModel`). The evidence is a strong reference path in a heap dump. Before LeakCanary, finding it meant capturing an `.hprof`, transferring it, opening MAT or Android Studio's analyzer, and manually computing paths to GC roots — an hour of work that nobody did routinely, so leaks were found in production as OOMs.

### 3 · Why it was designed this way

**Timber** is a static facade over a list of `Tree`s. Static because logging must be callable from anywhere without injection; pluggable because *where* a log goes is a deployment decision, not a call-site decision. `Timber.plant(DebugTree())` in a debug build and `Timber.plant(CrashReportingTree())` in release means the same `Timber.e(t, "…")` call becomes a logcat line or a Crashlytics non-fatal, decided once.

**LeakCanary** is built on the observation that you do not need to analyse the whole heap — you need to know whether *this specific object* is still reachable, and if so, by what. A `WeakReference` answers the first question for free; only when the answer is "still reachable after a GC" does it pay for a heap dump. And because the analysis (Shark) runs **on the device**, no `.hprof` leaves the phone and no desktop step is needed.

### 4 · 🏗️ How it works internally

**Timber**

- `Timber` holds a `CopyOnWriteArrayList<Tree>` plus a cached array for fast iteration; every `Timber.x()` call fans out to all planted trees.
- `Tree.log(priority, tag, message, throwable)` is the single abstract sink. `Timber.tag("X")` sets a one-shot tag via a `ThreadLocal`.
- `DebugTree` derives the tag automatically from the **stack trace** — it constructs a throwable and reads the calling class name. That is why the tag is free at the call site and why you should not use `DebugTree` in release: reading the stack is the cost.
- Because Android's log buffer truncates long entries, `DebugTree` splits messages longer than **4000 characters**, breaking on newlines, and emits them as several entries.
- The lesson for a release `Tree`: do not build the message when nobody will consume it. Check priority first.

**LeakCanary**

1. The `leakcanary-android` debug artifact auto-installs at startup (via an AndroidX Startup initializer, so there is no `Application` code to write).
2. `AppWatcher` hooks `Activity`, `Fragment`, `View`, `ViewModel` and `Service` destruction and hands each destroyed object to `ObjectWatcher`.
3. `ObjectWatcher` wraps it in a `KeyedWeakReference` registered against a `ReferenceQueue`, and waits — a few seconds — for the reference to be cleared.
4. If it is still uncleared, LeakCanary requests a GC and re-checks. Still there ⇒ **retained object**.
5. Past a retained-object threshold it calls `Debug.dumpHprofData()` — which **pauses the app** for a noticeable interval, proportional to heap size.
6. **Shark**, LeakCanary's own hprof parser, reads the dump *on device* and computes the **shortest strong reference path from a GC root to the retained object**, then applies a library of known-platform-leak patterns to say "this is an AOSP bug on this API level" versus "this is your code".
7. The result is a notification and a shareable leak trace naming the exact field that holds the reference.

### 5 · Example

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        Timber.plant(if (BuildConfig.DEBUG) Timber.DebugTree() else CrashReportingTree())
        // LeakCanary needs no code: the debug artifact self-installs via app startup.
    }
}

// Release tree: no logcat, no PII, warnings and above forwarded as breadcrumbs,
// errors forwarded as non-fatals. Note the early return — building the message is not free.
private class CrashReportingTree : Timber.Tree() {
    override fun isLoggable(tag: String?, priority: Int): Boolean = priority >= Log.WARN

    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        val crashlytics = FirebaseCrashlytics.getInstance()
        crashlytics.log(priorityChar(priority) + "/" + tag.orEmpty() + ": " + message)
        if (t != null && priority >= Log.ERROR) {
            crashlytics.recordException(t)
        }
    }

    private fun priorityChar(priority: Int): Char = when (priority) {
        Log.ERROR -> 'E'
        Log.WARN -> 'W'
        else -> 'I'
    }
}
```

```kotlin
// Watch objects LeakCanary does not know about — a leak-prone cache entry, a
// presenter, a disposable session object. This is the one API most teams never use.
class ImageCacheEntry(val bitmap: Bitmap) {
    fun evict() {
        bitmap.recycle()
        AppWatcher.objectWatcher.expectWeaklyReachable(
            watchedObject = this,
            description = "ImageCacheEntry was evicted",
        )
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| Tool | Gotcha |
|---|---|
| ✅ Timber | `DebugTree` derives its tag from a stack trace. Cheap in debug, wasteful in a hot release path — do not plant it in release. |
| ✅ Timber | Arguments are evaluated **before** the call, so a string template that interpolates `expensiveDump()` runs even when no tree is planted. Use the format-args overloads (`Timber.d("state=%s", dump)`) or guard the call. |
| ✅ Timber | It is a facade, not a policy. Nothing stops a `Tree` from writing PII to logcat — that is a code-review rule, not a library feature. |
| ✅ Timber | Messages over 4000 characters are split into multiple logcat entries; log aggregation that assumes one entry per event will mis-parse them. |
| ✅ LeakCanary | The heap dump **freezes the app** for seconds. Never leave it enabled during benchmarking or performance profiling. |
| ✅ LeakCanary | Debug-only. "No leaks in debug" is not proof of a leak-free release build — R8 changes field retention, and debug builds differ in timing. |
| ✅ LeakCanary | It reports *retained* objects. A cache that intentionally holds objects is retention, not a leak; teach it with `AppWatcher` configuration rather than ignoring reports. |
| ✅ LeakCanary | Many reported leaks are known AOSP/OEM bugs. LeakCanary labels these — read the label before opening a ticket on your own code. |
| ✅ LeakCanary | Never ship it. It is `debugImplementation` only; it dumps the heap, which on a production device is user data. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Timber strips logs in release automatically." | It strips them because you did not plant a logging `Tree` in release — the calls still execute and still evaluate their arguments. R8 can remove them only if you add rules that do so. |
| "Timber is a logging framework." | It is a facade with a pluggable sink. It has no formatting, no appenders, no rotation, no levels beyond Android's. That minimalism is the point. |
| "LeakCanary finds all leaks." | It finds *watched* objects that stay reachable. Native allocations, off-heap buffers, unbounded caches and thread leaks need the Memory Profiler and Perfetto → [14](14-performance-and-memory.md). |
| "A leak trace names the bug." | It names the **shortest strong path**. The actual fix may be several hops along that chain — read the whole trace, not just the last line. |
| "LeakCanary slows the app down all the time." | The watch step is a weak reference and a delayed check — near-free. The expensive part is the heap dump, which happens only after a retained object is confirmed. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Gain | ❌ Cost |
|---|---|---|
| Timber — binary size | Tiny (a facade plus one default tree) | Non-zero, and every call site is now a Timber call site |
| Timber — routing | One place decides where logs go | A static facade is hard to fake in unit tests; assert on a test `Tree` |
| Timber — performance | Negligible when no tree is planted | Arguments are still evaluated at every call site |
| LeakCanary — detection | Finds real leaks during normal development, with a precise trace | Heap dumps freeze the app for seconds |
| LeakCanary — release impact | **Zero** — debug-only | You get no production leak signal from it; use OOM rates and Play Vitals |
| LeakCanary — noise | Known-leak patterns are labelled | Teams that ignore the notification get no value at all |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| Any app that logs at all | 🟢 Timber, planted per build type | Raw `Log.*` only in tiny single-module apps |
| Structured/queryable telemetry with attributes | 🟠 Timber is not enough | A telemetry SDK behind your own interface → [15](15-crash-anr-and-observability.md) |
| Any app with Activities, Fragments or ViewModels | 🟢 LeakCanary in `debugImplementation` | — |
| Benchmarking or profiling a build | 🔴 Disable LeakCanary | A dedicated benchmark build type without it |
| Native or off-heap memory growth | 🔴 LeakCanary will not see it | Memory Profiler native tab, Perfetto, `dumpsys meminfo` |
| Production leak signal | 🔴 Never ship LeakCanary | OOM crash clustering and Play Vitals |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Which trees are planted right now? | `Timber.treeCount` / `Timber.forest()` logged at startup |
| Is anything logging in release? | Grep the release variant for planted trees; verify with a release build on a device and `adb logcat` |
| Is a leak real? | Read the LeakCanary notification's trace: GC root → chain → retained object, and check the "library leak" label |
| How much is retained? | Android Studio Memory Profiler → capture heap dump → group by class, sort by retained size |
| Is the leak reproducible? | Rotate/navigate 10× and watch the retained-object count in the LeakCanary notification |

### 11 · 📚 References

- Timber — <https://github.com/JakeWharton/timber>
- LeakCanary docs — <https://square.github.io/leakcanary/> · repository — <https://github.com/square/leakcanary>
- Logging, crash reporting and telemetry → [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md)
- Heap analysis, retention and OOM → [14 · Performance & Memory](14-performance-and-memory.md)

---

## Lottie

### 1 · In one line

✅ **Lottie** renders After Effects animations at runtime from a JSON description (exported by Bodymovin), so a designer's motion work ships as a resolution-independent asset instead of a video, a GIF, or a hand-coded animator — deep dive in [08 · View System & RecyclerView](08-view-system-and-recyclerview.md).

### 2 · The problem it solves

Before Lottie, a designer's 3-second motion sequence had exactly three implementation routes, all bad. A **GIF** is 256 colours, no alpha antialiasing, and megabytes for a few seconds. A **frame sequence** (PNG sprites) is resolution-locked and enormous. **Hand-coding** it in `ObjectAnimator`/`AnimatorSet` is accurate only until the designer changes an easing curve, at which point an engineer re-derives it by eye — and the iOS engineer derives something slightly different.

Lottie removes the translation step: the After Effects composition *is* the asset, and the same JSON drives Android, iOS and web.

### 3 · Why it was designed this way

The design bet is that most motion design is **vector shapes and keyframed transforms**, not pixels — so the renderer only has to support that subset. The Bodymovin exporter serialises the composition's layers, shapes, transforms and keyframes; the runtime is a scene-graph interpreter driven by a single `progress` value in `[0, 1]`.

Making progress a plain float, rather than "play/stop", is what makes Lottie composable with everything else: a scroll offset, a gesture, a download percentage or a `ValueAnimator` can all drive it. It also makes the whole thing trivially seekable and reversible.

### 4 · 🏗️ How it works internally

1. **Parse.** JSON → `LottieComposition`: a tree of layers (shape, image, text, precomp, solid, null), each with keyframed animatable values for transform, path, colour, opacity, trim paths and stroke width. Parsing is the expensive part and must be off the main thread — `LottieCompositionFactory` returns an async result and caches by key.
2. **Drive.** `LottieDrawable` holds a `LottieValueAnimator` (a `ValueAnimator` under the hood) that maps elapsed time to `progress`; `setProgress()` invalidates.
3. **Draw.** A `CompositionLayer` recursively draws child layers with `Canvas`, `Path`, `Matrix` and `Paint`. Keyframe interpolation resolves each animatable value at the current progress.
4. **Masks and mattes** are the expensive feature: they require rendering a layer into an **offscreen buffer** (`Canvas.saveLayer`) and compositing with a `PorterDuff` transfer mode. Each `saveLayer` allocates and blits a full-size buffer per frame.
5. **Render mode.** `RenderMode.HARDWARE` uses the GPU-accelerated canvas path, `SOFTWARE` renders into a `Bitmap` first, and `AUTOMATIC` picks per animation based on features and API level. Software mode exists because certain operations (large masks, some blend modes) were historically slow or wrong on hardware canvases.
6. **Compose:** `rememberLottieComposition(LottieCompositionSpec.RawRes(R.raw.success))` loads asynchronously; `animateLottieCompositionAsState` produces the progress; `LottieAnimation(composition, progress)` draws. Progress is hoisted state, exactly like the View API's float.

### 5 · Example

```kotlin
// Compose: progress is hoisted state, so the same composition can be driven by
// an animator, a gesture, or a download percentage without touching the asset.
@Composable
fun UploadSuccessAnimation(
    modifier: Modifier = Modifier,
    onFinished: () -> Unit,
) {
    val composition by rememberLottieComposition(
        LottieCompositionSpec.RawRes(R.raw.upload_success),
    )
    val progress by animateLottieCompositionAsState(
        composition = composition,
        iterations = 1,
    )

    LottieAnimation(
        composition = composition,
        progress = { progress },
        modifier = modifier,
    )

    // progress is a Float in [0f, 1f]; 1f means the single iteration completed.
    LaunchedEffect(progress) {
        if (progress == 1f) onFinished()
    }
}
```

```kotlin
// Views: recolour a layer at runtime instead of shipping a second JSON file.
// KeyPath addresses layers by their After Effects names — ask design to keep them stable.
lottieView.addValueCallback(
    KeyPath("Shape Layer 1", "**"),
    LottieProperty.COLOR_FILTER,
) { SimpleColorFilter(brandColor) }
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Masks and mattes | Each one forces an offscreen `saveLayer` per frame — a full-size buffer allocation and blit. This is the number-one cause of "the Lottie animation janks on mid-range devices". Ask design to avoid them, or to bake them. |
| Large JSON parsed synchronously | A multi-hundred-KB composition parsed on the main thread is a frozen frame at exactly the moment the user expects delight. Always use the async/cached loaders. |
| Unsupported After Effects features | Expressions, many effects and some blend modes are not supported. The animation does not error — **it renders differently**, and usually only on the designer's specific export. |
| Images inside the composition | Referenced image assets must be resolvable (`imageAssetsFolder` or an `ImageAssetDelegate`), or they silently do not draw. |
| Hardware vs software render mode | `AUTOMATIC` is right most of the time; forcing `HARDWARE` on an animation with big masks can be slower, not faster. Measure, do not assume. |
| Infinite background animations | A looping animation is a permanent invalidation loop: it prevents the frame pipeline from idling and drains battery. Stop it when off-screen. |
| Asset size | Lottie JSON is text and compresses well in the APK, but the parsed `LottieComposition` is a live object graph in memory. Several large compositions cached at once is real heap. |
| Accessibility | A decorative animation needs `contentDescription = null` / a cleared semantics node; a meaningful one needs a text alternative and must respect the system's reduced-motion setting. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Lottie is a video player." | It is a vector scene-graph interpreter. There are no frames — there is a `progress` float and a draw pass. That is why it is resolution-independent and seekable. |
| "Small JSON means cheap to render." | File size measures the *description*. Cost is driven by shape count, path complexity, and above all masks and mattes. A 20 KB file with three mattes can be far more expensive than a 200 KB file without any. |
| "If it plays in the After Effects preview it will look the same on Android." | Unsupported features degrade silently. Every animation must be reviewed on a device, ideally a low-end one. |
| "Lottie replaces `AnimatedVectorDrawable`." | For simple icon transitions, AVD is smaller and has no dependency. Lottie earns its place on complex, designer-authored motion. |
| "Looping animations are free because they are small." | They keep the render thread and GPU awake indefinitely. Off-screen looping animations are a measurable battery bug. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Lottie | ❌ Cost |
|---|---|---|
| Design fidelity | The AE composition is the asset; no hand translation, identical across platforms | Only for the supported feature subset |
| Asset size | Vector JSON ≪ GIF or PNG sequence, and resolution-independent | The parsed composition is a live object graph in memory |
| Binary size | Roughly a few hundred KB of DEX for `lottie` + `lottie-compose` | Real, and only worth it if you have real motion design |
| CPU / GPU | Efficient for plain shape and transform animation | Masks and mattes force per-frame `saveLayer`; complex paths are fill-rate heavy |
| Allocations | Paths and matrices are reused across frames | Offscreen buffers for mattes are allocated per frame |
| Flexibility | Progress is a plain float — drive it from anything | Runtime customisation depends on AE layer names staying stable |
| Maintenance | Actively developed, cross-platform | Your motion assets are now coupled to a specific exporter version |

### 9 · 🎯 When to use / avoid

| Need | Decision | Use instead |
|---|---|---|
| Designer-authored branded motion (onboarding, success states, empty states) | 🟢 Lottie | — |
| A two-state icon morph (play↔pause, hamburger↔close) | 🔴 Overkill | ✅ `AnimatedVectorDrawable` / `AnimatedImageVector` |
| Simple UI transitions and state changes | 🔴 Wrong tool | ✅ Compose `animate*AsState`, `updateTransition`, `AnimatedContent` → [05](05-compose-ui-performance-and-adaptive.md) |
| Photoreal or filmed content | 🔴 Not vector work | ✅ Media3 ExoPlayer with a short video |
| A permanent looping background flourish | 🔺 Rarely worth it | A static illustration, or start the loop only while visible |
| The animation uses expressions/effects | 🟠 Verify first | Ask design to bake it, or export a supported version |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Is it dropping frames? | Perfetto / System Trace on the render thread while the animation plays, on a low-end device |
| Is it allocating per frame? | Memory Profiler allocation tracking during playback — offscreen buffers show up clearly |
| Is overdraw the problem? | Developer options → **Debug GPU overdraw** while the animation is visible |
| Is parsing on the main thread? | StrictMode, plus a trace section around composition loading |
| Does it still loop off-screen? | Check invalidations continue after navigating away — a common leak of frames and battery |
| Does it match the design? | Side-by-side on a physical low-end device, not the emulator |

### 11 · 📚 References

- Lottie for Android — <https://airbnb.io/lottie/#/android> · repository — <https://github.com/airbnb/lottie-android>
- View-system rendering, `saveLayer` and overdraw → [08 · View System & RecyclerView](08-view-system-and-recyclerview.md)
- Compose animation APIs → [05 · Compose UI Performance & Adaptive](05-compose-ui-performance-and-adaptive.md)

---

## Accompanist

### 1 · In one line

🔵 **Accompanist** is Google's deliberately temporary Compose incubator: its stated goal is to upstream every library into AndroidX and then **deprecate and remove it from Accompanist** — which is exactly what happened to most of it, and why so much Compose advice on the internet is now wrong.

### 2 · The problem it solves

Compose 1.0 shipped without a pager, without flow layouts, without an insets story, without swipe-to-refresh and without a permissions API. Those are not exotic requirements — they are the second week of building any real app. But AndroidX has a stability contract: once an API is stable it is essentially permanent, so shipping a half-designed `HorizontalPager` into `compose-foundation` would have been a decade-long mistake.

Accompanist was the release valve: a place to ship a real, usable implementation, get real production feedback, and iterate on the API *without* the AndroidX stability promise.

### 3 · Why it was designed this way

The library's own documentation states the intent plainly: Accompanist is "a labs like environment for new Compose APIs", used to fill known gaps, experiment, and gather insight — and "**the goal of these libraries is to upstream them into the official toolkit, at which point they will be deprecated and removed from Accompanist**".

That makes Accompanist unusual and important to read correctly: **its success condition is its own deletion**. A module disappearing from Accompanist is the system working, not a library being abandoned. The practical consequence is that "how do I do X in Compose?" answers from 2022 are usually stale by construction, and the correct instinct on seeing any `accompanist-*` coordinate in a dependency review is to ask which AndroidX API replaced it.

### 4 · 🏗️ How it works internally

The graduation mechanism is versioning, not code. Each Accompanist release pins to a specific Compose UI version and pulls it transitively, so a mismatched Accompanist version silently upgrades your Compose libraries. When a module graduates, the Accompanist artifact is deprecated with `@Deprecated` pointing at the AndroidX replacement, then removed in a later release; the docs site keeps a migration guide per module.

**Module-by-module status.** Three modules are still shipped; three are explicitly marked *Deprecated & Removed* on the docs site; the rest were removed in earlier releases after graduating.

| Module | Tag | Status | What to use instead |
|---|---:|---|---|
| `accompanist-permissions` | ✅/🟠 | **Still shipped** | Still the ergonomic Compose wrapper (`rememberPermissionState`, `rememberMultiplePermissionsState`). The primitive is `rememberLauncherForActivityResult(RequestPermission())` — use that directly if you want no dependency. |
| `accompanist-drawablepainter` | ✅ | **Still shipped** | Only needed to render an Android `Drawable` as a Compose `Painter` — a genuine interop gap. Not needed for resources (`painterResource`). |
| `accompanist-adaptive` | ✅/🟠 | **Still shipped** | Provides `TwoPane`/fold-aware helpers. `androidx.compose.material3.adaptive` now covers most adaptive layout needs — check it first. |
| `accompanist-systemuicontroller` | 🔴 | **Deprecated & Removed** | `enableEdgeToEdge()` on the Activity, plus `WindowInsets` in Compose. Edge-to-edge is mandatory at `targetSdk` 36, and the platform API is the supported path. |
| `accompanist-navigation-animation` | 🔴 | **Deprecated & Removed** | Navigation Compose's built-in `enterTransition`/`exitTransition` parameters; Nav3 has its own transition model. |
| `accompanist-navigation-material` | 🔴 | **Deprecated & Removed** | `androidx.compose.material.navigation` (bottom-sheet destinations upstreamed). |
| `accompanist-pager` / `pager-indicators` | 🔵 | Removed after graduating | `androidx.compose.foundation.pager.HorizontalPager` / `VerticalPager` + `rememberPagerState`. |
| `accompanist-flowlayout` | 🔵 | Removed after graduating | `FlowRow` / `FlowColumn` in `androidx.compose.foundation.layout`. |
| `accompanist-insets` | 🔵 | Removed after graduating | `WindowInsets` in Compose Foundation (`WindowInsets.safeDrawing`, `Modifier.windowInsetsPadding`, `imePadding`). |
| `accompanist-swiperefresh` | 🔵 | Removed | Material3 `PullToRefreshBox` / `pullToRefresh` modifier. |
| `accompanist-themeadapter` (MDC/AppCompat) | 🔵 | Removed | Generate a real Compose theme; the adapter existed only to bridge a View theme during migration. |
| `accompanist-placeholder` | 🟠 | Removed, **no drop-in AndroidX replacement** | Roll your own shimmer with `Modifier.drawWithContent` + `Brush`, or use a Material3 loading indicator. This is the one genuine gap. |
| `accompanist-webview` | 🟠 | Removed | Wrap `WebView` in `AndroidView` yourself. `WebView` is stateful and security-sensitive; a thin wrapper you own is safer than a generic one. |

> 🟡 *Statuses above come from the Accompanist documentation site. Verify the exact module list against it before a migration, since removals continue.*

### 5 · Example

```kotlin
// ❌ 2022 answer, still the top result on many searches.
// systemUiController and the pager both moved; the flow layout moved too.
@Composable
fun LegacyHome() {
    val systemUiController = rememberSystemUiController()          // removed
    SideEffect { systemUiController.setStatusBarColor(Color.Transparent) }

    HorizontalPager(count = 3, state = rememberPagerState()) { page -> Page(page) }  // removed
}

// ✅ 2026 answer, all AndroidX. Edge-to-edge is enabled once, on the Activity.
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge()   // androidx.activity — mandatory behaviour at targetSdk 36
        super.onCreate(savedInstanceState)
        setContent { Home() }
    }
}

@Composable
fun Home() {
    // androidx.compose.foundation.pager — pageCount is a lambda, not an Int parameter.
    val pagerState = rememberPagerState(pageCount = { 3 })

    HorizontalPager(
        state = pagerState,
        // Consume the insets the system reports instead of hard-coding a status bar height.
        modifier = Modifier.windowInsetsPadding(WindowInsets.safeDrawing),
    ) { page ->
        Page(page)
    }
}
```

> The signature change is worth noting on its own: Accompanist's pager took `count: Int` on the composable, while Compose Foundation's takes `pageCount: () -> Int` on the **state**. Copy-pasting an old snippet produces a compile error, which is the good case — the bad case is code that compiles against a stale Accompanist version and silently upgrades your Compose libraries.

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Accompanist pulls Compose transitively | Each release pins a Compose UI version. Upgrading Accompanist can upgrade Compose for the whole app — and downgrade it if you pick an old Accompanist. |
| Mixed old and new APIs | Keeping `accompanist-pager` alongside `foundation.pager` puts two pager implementations and two state classes in one APK, and reviewers cannot tell which one a snippet uses. |
| "Deprecated & Removed" means gone | The artifact stops receiving releases. Pinning an old version pins an old Compose too — the dependency does not stand still, it rots. |
| `accompanist-permissions` is not the primitive | It wraps the Activity Result APIs. Permission state lives in the OS and can change while your process is stopped; a `remember`ed value can be stale on resume. |
| `systemuicontroller` removal is not cosmetic | It set status/navigation bar colours — a model the platform replaced with edge-to-edge and insets. At `targetSdk` 36 edge-to-edge is enforced, so the old approach is not merely deprecated, it is wrong. |
| `accompanist-placeholder` has no successor | If you are migrating off it, budget for writing a shimmer, not for a find-and-replace. |
| Search results are stale by design | Accompanist's success is deletion, so the internet's Accompanist advice ages faster than almost any other Android topic. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Accompanist is abandoned." | It is *working as designed*. Modules leave because they graduated into AndroidX; three modules are still actively shipped. |
| "Accompanist is an AndroidX library." | It is a Google-maintained project outside AndroidX precisely so it can break APIs. That is the whole point. |
| "If it still compiles, it's fine." | It compiles because you pinned an old version — which pins an old Compose, which blocks every other Compose upgrade in the app. |
| "`rememberSystemUiController` is the way to theme system bars." | Edge-to-edge plus insets is. At `targetSdk` 36 the system draws behind the bars regardless of what you set. |
| "`accompanist-permissions` is deprecated too." | It is still shipped. It is a convenience over the Activity Result APIs, and using either is defensible. |
| "Every Accompanist module has an AndroidX replacement." | `placeholder` does not. Check before promising a mechanical migration. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Using an Accompanist module | ❌ Cost |
|---|---|---|
| Time to feature | A working implementation of a real gap, today | The gap may already be closed in AndroidX — check first |
| API stability | Explicitly none; that is the contract | Every graduation is a migration you did not schedule |
| Compose coupling | Version pinning keeps a consistent set | It transitively controls your Compose version |
| Binary size | Small per module | Duplicated implementations if you keep both old and new |
| Longevity | Google-maintained while it exists | Designed to be deleted; plan for that from day one |
| Signal value | Its module list is a live map of Compose's remaining gaps | Requires re-reading the docs each release, not trusting memory |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| Pager, flow layout, insets, swipe refresh, system bars, animated navigation | 🔴 Do not use Accompanist | ✅ The AndroidX APIs listed in the table above |
| Compose permission ergonomics | 🟠 `accompanist-permissions` is fine | ✅ `rememberLauncherForActivityResult(RequestPermission())` if you want zero dependencies |
| Rendering an Android `Drawable` in Compose | 🟢 `accompanist-drawablepainter` | `painterResource` when it is a resource, not a `Drawable` instance |
| Fold-aware two-pane layouts | 🟠 Check `material3.adaptive` first | ✅ `androidx.compose.material3.adaptive` → [05](05-compose-ui-performance-and-adaptive.md) |
| Shimmer placeholders | 🟠 No replacement exists | Write it: `Modifier.drawWithContent` + an animated `Brush` |
| Any `accompanist-*` line appearing in a dependency review | 🟢 Ask "which AndroidX API failed, and why?" | If there is no concrete answer, reject the change |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| What Accompanist is still in the build? | `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` and grep `accompanist` |
| Is it controlling my Compose version? | `./gradlew :app:dependencyInsight --dependency compose-ui --configuration releaseRuntimeClasspath` — check whether Accompanist is the winning constraint |
| Are two pagers shipping? | APK Analyzer → DEX → look for both `com.google.accompanist.pager` and `androidx.compose.foundation.pager` |
| Are deprecated symbols in use? | Compiler deprecation warnings; treat them as errors for `accompanist` packages |
| Is a module still published? | The Accompanist docs site lists current modules and marks removals |

### 11 · 📚 References

- Accompanist overview and per-module status — <https://google.github.io/accompanist/>
- Compose pager — <https://developer.android.com/develop/ui/compose/layouts/pager>
- Edge-to-edge — <https://developer.android.com/develop/ui/views/layout/edge-to-edge>
- Compose libraries index — <https://developer.android.com/develop/ui/compose/libraries>
- Permissions overview — <https://developer.android.com/guide/topics/permissions/overview>
- Compose internals and state → [04 · Compose Internals & State](04-compose-internals-and-state.md)

---

## RxJava / RxAndroid

### 1 · In one line

🔵 **RxJava** is the reactive-streams library that taught Android asynchrony, and **RxAndroid** is the thin add-on that supplies a main-thread `Scheduler`; both are in maintenance-and-interop territory for new Kotlin code, but they still run enormous amounts of shipping production software and `kotlinx-coroutines-rx3` exists precisely so you never have to rewrite it all at once.

### 2 · The problem it solves

In 2014 the alternatives were `AsyncTask` (leaks the Activity, serial executor, swallowed exceptions), raw `Thread` + `Handler`, or a callback pyramid. None of them composed. If you needed "search-as-you-type, debounced 300 ms, cancel the in-flight request, retry twice with backoff, merge two sources, and deliver on the main thread", you wrote a hundred lines of stateful, untestable code — and got the cancellation wrong.

RxJava expressed all of that as a declarative pipeline with **first-class cancellation** (`Disposable`), **first-class error propagation** (errors travel down the chain like values), and **explicit threading** (`subscribeOn` / `observeOn`). Nothing else on the platform offered that combination.

### 3 · Why it was designed this way

Rx is built on one algebraic idea: an observable sequence is the dual of an iterable, so anything you can do to a collection you can do to a stream over time. That is why the operator set is enormous and why it composes — `map`, `flatMap`, `zip`, `combineLatest`, `debounce`, `retryWhen` are all just stream transformations.

It was also designed for **Java 6/7 without language-level suspension**. With no coroutines, the only way to express "await this without blocking" was a callback, so Rx made callbacks composable rather than removing them. Coroutines solve the same problem at the language level: a suspending function *looks* sequential and cancellation is structural. That is the fundamental reason new Kotlin code prefers coroutines and `Flow` — not fashion, but that half of Rx's machinery (chaining, disposal bookkeeping) is subsumed by the language.

The type split — `Observable` (0..n, no backpressure), `Flowable` (0..n, backpressure-aware, `Publisher` from Reactive Streams), `Single` (exactly 1), `Maybe` (0 or 1), `Completable` (0) — encodes cardinality in the type system, which is genuinely more expressive than `Flow` alone.

### 4 · 🏗️ How it works internally

- **Assembly vs subscription.** Building a chain allocates a tree of operator objects; **nothing runs**. Work starts at `subscribe()`, which walks the tree downward creating `Observer`/`Subscriber` nodes and upward wiring `Disposable`s. This assembly/subscription split is why `subscribeOn` affects the *upstream* and `observeOn` affects the *downstream*.
- **Schedulers.** `Schedulers.io()` is an unbounded, growing cached pool; `Schedulers.computation()` is fixed at CPU count; `AndroidSchedulers.mainThread()` (RxAndroid) posts to a `Handler` on the main `Looper`. `subscribeOn` sets where subscription — and therefore the source's work — happens, and only the **first** one in a chain wins. `observeOn` switches the thread for everything below it and may appear many times.
- **Disposal.** `Disposable.dispose()` propagates upstream. Because disposal is manual, every subscription must be tracked — normally in a `CompositeDisposable` cleared in `onCleared()`/`onStop()`. **This is the single largest source of Rx leaks**, and it is exactly what structured concurrency removes.
- **Backpressure.** `Flowable` implements Reactive Streams `request(n)`; `Observable` does not, which is why a fast source into a slow consumer with `Observable` grows an unbounded buffer instead of pushing back.
- **Undeliverable errors.** If an error arrives after disposal there is no `Observer` left to receive it, so RxJava routes it to `RxJavaPlugins.errorHandler` wrapped in `UndeliverableException`. **The default handler rethrows on the scheduler thread and crashes the app.** Every real Rx app must install a global handler.
- **Interop.** `kotlinx-coroutines-rx3` bridges both directions without a rewrite: `Flowable/Observable.asFlow()`, `Single/Maybe/Completable.await()`, and the builders `rxSingle { }`, `rxCompletable { }`, `rxMaybe { }`, plus `Flow.asFlowable()` / `asObservable()`. The bridges are **cancellation-correct in both directions** — cancelling the coroutine disposes the Rx subscription, and vice versa.

### 5 · Example

```kotlin
// Strangler-fig interop: the repository below is still RxJava (legacy, untouched),
// but the ViewModel above it is pure coroutines. Nothing was rewritten.
class SearchViewModel(
    private val legacyRepo: LegacySearchRepository,   // returns Single<List<Result>>
) : ViewModel() {

    private val query = MutableStateFlow("")

    val results: StateFlow<UiState> = query
        .debounce(300)
        .filter { it.length >= 2 }
        .flatMapLatest { q ->
            flow {
                emit(UiState.Loading)
                // .await() suspends; cancelling this coroutine (because flatMapLatest
                // switched to a newer query) disposes the underlying Rx subscription.
                emit(UiState.Success(legacyRepo.search(q).await()))
            }.catch { emit(UiState.Error(it)) }
        }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), UiState.Idle)

    fun onQueryChanged(text: String) { query.value = text }
}

// The other direction: a coroutine implementation behind an Rx-shaped interface,
// so existing Rx callers keep compiling while the internals move to suspend.
class ProfileRepository(private val api: ProfileApi) : LegacyProfileRepository {
    override fun profile(id: String): Single<Profile> =
        rxSingle { api.fetchProfile(id) }   // suspend fun inside, Single outside
}
```

```kotlin
// Non-negotiable in any Rx codebase: without this, an error delivered after
// disposal is rethrown on a scheduler thread and crashes the process.
RxJavaPlugins.setErrorHandler { throwable ->
    val cause = (throwable as? UndeliverableException)?.cause ?: throwable
    when (cause) {
        is IOException, is SocketException -> Timber.w(cause, "undeliverable network error")
        is InterruptedException -> Thread.currentThread().interrupt()
        else -> Timber.e(cause, "undeliverable Rx error")
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Forgetting to dispose | The subscription holds the observer, which usually holds a Fragment or View. This is the classic Rx memory leak and it is invisible until LeakCanary fires. |
| Only the first `subscribeOn` wins | A second one further down is silently ignored. `observeOn`, by contrast, applies to everything below it — mixing the two up produces "it works but on the wrong thread". |
| `Schedulers.io()` is unbounded | It grows a thread per concurrent task. A `flatMap` over a large list on `io()` can create hundreds of threads and exhaust memory. Bound it with `flatMap(mapper, maxConcurrency)`. |
| Default `UndeliverableException` handler crashes | Post-disposal errors are rethrown on the scheduler thread, where no `try/catch` of yours exists. Install `RxJavaPlugins.setErrorHandler` at startup. |
| `Observable` has no backpressure | Fast producer + slow consumer = unbounded buffer growth = OOM. Use `Flowable` with an explicit strategy when the source can outrun the sink. |
| `subscribe()` with no error handler | The single-argument `subscribe { }` overload routes `onError` to the global handler → `OnErrorNotImplementedException` → crash. Always pass an error consumer. |
| `.asFlow().flowOn(Dispatchers.IO)` is not `subscribeOn` | `flowOn` changes the context of the *upstream flow*, but the Rx source's own `subscribeOn` still governs where Rx does its work. Set threading on the Rx side, not by bolting `flowOn` onto the bridge. |
| Two reactive stacks in one app | RxJava + coroutines means two cancellation models, two error models and two threading models. Acceptable as a **migration state**, expensive as a permanent one. |
| Binary size | RxJava is roughly a megabyte of classes with a very large method count. R8 shrinks it, but a codebase using many operators keeps most of it. |
| `Single`/`Completable` `subscribe()` returns a `Disposable` you must keep | Fire-and-forget subscriptions that are never disposed are the second most common leak shape. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "RxJava is dead." | It is actively maintained and runs a large share of production Android. It is *not the default for new Kotlin code* — a different statement. |
| "`Flow` is a drop-in replacement for `Observable`." | `Flow` is cold and has no built-in multicasting; `SharedFlow`/`StateFlow` cover the hot cases. Rx's cardinality types (`Single`, `Maybe`, `Completable`) map to plain suspend functions, not to `Flow`. |
| "Migrating means a big-bang rewrite." | `kotlinx-coroutines-rx3` is designed for incremental, cancellation-correct interop. Migrate at module boundaries, leaf-first. |
| "`subscribeOn` sets the thread for the whole chain." | It sets where **subscription** (and therefore the source) runs. Everything after an `observeOn` runs elsewhere. |
| "`Schedulers.io()` is a safe default." | It is unbounded. It is safe for a handful of blocking calls, dangerous under concurrent fan-out. |
| "RxJava is inherently leaky." | Disposal is *manual*, not broken. Coroutines' advantage is that scope cancellation is structural, so you cannot forget. |
| "Rx and coroutines can't coexist." | They coexist well through the official bridges. What you must not do is invent your own adapters. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ RxJava | ❌ Cost |
|---|---|---|
| Operator vocabulary | Very rich and battle-tested (`debounce`, `retryWhen`, `window`, `groupBy`, `zip`) | Large surface area; teams learn a subset and misuse the rest |
| Cancellation | Explicit and precise | **Manual** — every subscription is a leak you must remember to prevent |
| Backpressure | `Flowable` implements Reactive Streams properly | `Observable` does not, and the distinction is routinely missed |
| Error handling | Errors are values in the stream, composable with `retry`/`onErrorResumeNext` | Post-disposal errors crash by default until you install a global handler |
| Types | Cardinality in the type system (`Single`/`Maybe`/`Completable`) | Four extra types to convert between at every boundary |
| Interop | Official coroutine bridges in both directions | Two async models in one codebase during migration |
| Binary size | — | ~1 MB of classes, high method count, hard to shrink if you use many operators |
| Language fit | Works fine from Kotlin | No suspension, so lambdas and `Disposable` bookkeeping stay verbose next to `suspend` |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| New Kotlin code in a greenfield app | 🔴 Do not add RxJava | ✅ Coroutines + `Flow` → [03 · Coroutines & Flow](03-coroutines-and-flow.md) |
| A large existing Rx codebase that works | 🟢 Keep it; do not rewrite for its own sake | Migrate opportunistically at module boundaries |
| New feature inside an Rx app | 🟠 Write it in coroutines behind the bridges | `rxSingle { }` outward, `.await()`/`.asFlow()` inward |
| Genuine Reactive-Streams backpressure across a library boundary | 🟠 `Flowable` is a legitimate answer | `Flow` + a bounded channel/`buffer` covers most app cases |
| A Java-only module | 🟠 RxJava is reasonable | Coroutines from Java are painful; keep the Rx façade |
| Complex time-based stream algebra (windowing, session grouping) | 🟠 Rx operators are still richer | `Flow` + custom operators, if the team knows them |
| Adding RxJava to get one operator | 🔴 Not worth ~1 MB | Write the operator over `Flow` |

**A migration strategy that works.** Migrate *leaves first* — the innermost repository or data source — and let the bridge adapt at each boundary as you go.

| Step | Action | Why |
|---|---|---|
| 0 | Install `RxJavaPlugins.setErrorHandler` | Stops post-disposal crashes masking migration bugs |
| 1 | Add `kotlinx-coroutines-rx3`; no behaviour change | Bridges available everywhere |
| 2 | Convert **new** code only; consume Rx with `.await()` / `.asFlow()` | Zero-risk start, immediate ergonomic win |
| 3 | Convert leaf data sources to `suspend`/`Flow`, re-expose with `rxSingle { }` / `asFlowable()` | Callers keep compiling |
| 4 | Move ViewModels to `viewModelScope` + `StateFlow` | Deletes the `CompositeDisposable` leak class in the UI layer |
| 5 | Delete the Rx façades once no caller remains | Measure DEX size before/after to prove the win |
| ❌ | A "stop the world" rewrite branch | It will not merge; the app changes underneath it |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Are subscriptions leaking? | LeakCanary — leaked observers show a retaining path through the operator chain → [14 · Performance & Memory](14-performance-and-memory.md) |
| How many threads has `io()` created? | Android Studio Profiler → Threads, or `Thread.getAllStackTraces().size` while under load |
| What is the chain actually doing? | `.doOnSubscribe`/`.doOnNext`/`.doOnError`/`.doFinally` with Timber, or `RxJavaPlugins.setOnObservableAssembly` for global tracing |
| Are errors going undelivered? | Count `UndeliverableException` in your global handler and report it to crash analytics |
| Is anything running on the main thread that shouldn't? | StrictMode `detectDiskReads`/`detectNetwork` + `penaltyLog` → [14 · Performance & Memory](14-performance-and-memory.md) |
| How much DEX does Rx cost? | APK Analyzer → DEX → `io.reactivex.rxjava3` method count, before and after migration |

### 11 · 📚 References

- RxJava — <https://github.com/ReactiveX/RxJava> · RxAndroid — <https://github.com/ReactiveX/RxAndroid>
- Coroutines ↔ reactive interop modules — <https://github.com/Kotlin/kotlinx.coroutines/tree/master/reactive>
- `kotlinx-coroutines-rx3` API — <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-rx3/>
- Coroutines, `Flow`, structured concurrency → [03 · Coroutines & Flow](03-coroutines-and-flow.md)
- Leak detection → [14 · Performance & Memory](14-performance-and-memory.md)

---

## Arrow

### 1 · In one line

🟠 **Arrow** brings typed functional programming to Kotlin — typed errors (`Either`, `Raise`), optics for deep immutable updates, and resource-safe concurrency — and it is genuinely excellent *if the whole team opts in*, because its cost is not binary size, it is the reading comprehension of every future maintainer.

### 2 · The problem it solves

Kotlin's default error channel is exceptions, which are **invisible in the type system**: nothing tells you `fetchUser()` can throw `IOException`, so nothing forces a caller to handle it. `Result<T>` helps but flattens every failure to `Throwable`, so you cannot express "this returns a user, or one of exactly these three domain failures" and have the compiler check it.

The second problem is immutable updates. Changing one field five levels deep in a `data class` tree is a chain of `copy(a = a.copy(b = b.copy(...)))` that is verbose, error-prone and unreviewable.

### 3 · Why it was designed this way

Arrow's modern answer to the first problem is **`Raise`**, and it is deliberately *not* another wrapper type. Wrapping every function in `Either<Error, T>` means every call site does `.flatMap { }` or `.bind()`, which is monad-transformer soup. `Raise<E>` instead makes the error channel a **context**: inside a `Raise<UserError>` scope you write ordinary sequential code, call `raise(SomeError)` to short-circuit, and only *materialise* the result into an `Either` at the boundary with `either { }`.

This mirrors what `suspend` did for asynchrony: keep the code straight-line, put the effect in the context. It is also why Arrow's typed-errors documentation frames the choice as "which error channel" — exceptions, nullable, `Result`, `Either`, `Raise` — rather than "use `Either` everywhere".

Optics exist because the compiler can generate the `copy` chains: `@optics` triggers KSP codegen producing lenses/prisms so a deep update becomes one composable expression.

### 4 · 🏗️ How it works internally

- **`Either<A, B>`** is a sealed class with `Left`/`Right`. `Right` is conventionally success. `bind()` inside a `Raise`/`either` block unwraps a `Right` or short-circuits on a `Left`.
- **`Raise<E>`** is an interface with `raise(e: E): Nothing`. `either { }` (and `result { }`, `nullable { }`, `ior { }`) installs an implementation and catches the short-circuit. Because `raise` returns `Nothing`, the compiler's flow analysis narrows types after it exactly like a `return`.
- **The short-circuit is a control-flow exception.** Arrow throws a private, stackless exception to unwind to the enclosing `either { }` block. **A blanket `catch (e: Throwable)` inside a raise block will swallow the raise** and corrupt control flow. Catch specific types, or use Arrow's `catch`/`recover` helpers which understand the mechanism.
- **`ensure(condition) { Error }`** is the validation shorthand: raise if false. `ensureNotNull(x) { Error }` also smart-casts `x` to non-null afterwards.
- **Accumulation vs short-circuit.** `either { }` fails fast on the first error. `mapOrAccumulate` / `zipOrAccumulate` collect **all** errors into a `NonEmptyList` — the right shape for form validation, where reporting only the first invalid field is a bad UX.
- **Optics.** `@optics` on a `data class` (with `companion object`) generates lenses via KSP. `Person.address.street.modify(person) { it.uppercase() }` compiles to the same nested `copy` chain you would have written.
- **`arrow-fx-coroutines`** adds resource-safe primitives on top of structured concurrency: `resourceScope { }` / `install` guarantee release even on cancellation, and `parZip`/`parMap` run tasks in parallel with correct cancellation propagation.
- **Modularity.** `arrow-core` is small and pure-Kotlin (KMP). Optics adds a KSP processor at build time. `arrow-fx-coroutines` sits on `kotlinx-coroutines`. You can adopt `arrow-core` alone.

### 5 · Example

```kotlin
// Domain errors are a sealed hierarchy — exhaustive `when` at the boundary,
// and the compiler tells you when a new failure mode is added.
sealed interface CheckoutError {
    data object EmptyCart : CheckoutError
    data class OutOfStock(val sku: String) : CheckoutError
    data class PaymentDeclined(val code: String) : CheckoutError
}

// `Raise<CheckoutError>` is a context, not a wrapper: the body reads sequentially.
context(raise: Raise<CheckoutError>)
suspend fun checkout(cart: Cart, card: Card): Receipt {
    ensure(cart.items.isNotEmpty()) { CheckoutError.EmptyCart }

    cart.items.forEach { item ->
        // inventory.reserve returns Either<OutOfStock, Reservation>; bind() short-circuits.
        inventory.reserve(item).bind()
    }

    val auth = payments.authorize(cart.total, card)
        .mapLeft { CheckoutError.PaymentDeclined(it.code) }
        .bind()

    return Receipt(auth.id, cart.total)
}

// The boundary materialises the context into a value the UI layer can render.
suspend fun onCheckoutClicked(cart: Cart, card: Card) {
    when (val outcome: Either<CheckoutError, Receipt> = either { checkout(cart, card) }) {
        is Either.Left  -> _state.value = CheckoutState.Failed(outcome.value.toMessage())
        is Either.Right -> _state.value = CheckoutState.Done(outcome.value)
    }
}
```

```kotlin
// Accumulate instead of fail-fast: a form should report every invalid field at once.
fun validate(form: SignUpForm): Either<NonEmptyList<FieldError>, ValidSignUp> = either {
    zipOrAccumulate(
        { ensure(form.email.contains('@')) { FieldError.Email }; form.email },
        { ensure(form.password.length >= 12) { FieldError.Password }; form.password },
        { ensureNotNull(form.age) { FieldError.Age } },
    ) { email, password, age -> ValidSignUp(email, password, age) }
}
```

> 🟡 *Arrow tracks Kotlin's context-parameter evolution closely; the exact `Raise` receiver syntax (context receivers vs context parameters vs an explicit `Raise<E>.` extension receiver) has changed across Kotlin versions. Check the current typed-errors guide for the syntax matching your Kotlin version — the semantics described here are stable.*

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| `catch (e: Throwable)` inside a raise block | Swallows Arrow's internal short-circuit exception and breaks control flow in a way that looks like a logic bug, not a catch bug. Catch specific types or use Arrow's `catch`/`recover`. |
| Escaping a `Raise` scope | Capturing the `Raise` receiver in a lambda that runs later (a callback, another coroutine) and calling `raise` after the scope exited is undefined behaviour. Materialise with `either { }` before crossing the boundary. |
| `Either<Throwable, T>` | Reintroduces the untyped channel you adopted Arrow to escape. If the left side is `Throwable`, use `runCatching`/`Result` and save the dependency. |
| Half-adoption | A codebase where some modules raise and others throw has *two* error models and needs adapters at every seam — worse than either one alone. |
| Team hostility | Newcomers hit `bind`, `mapLeft`, `zipOrAccumulate`, lenses and prisms at once. Without a written team convention, review velocity drops. |
| Optics build cost | `@optics` is KSP codegen: more build time and generated source. Worth it for genuinely deep models, wasteful for two-level ones. |
| Not for infrastructure failures | Typed errors are for **expected domain outcomes**. A disk failure or OOM should stay an exception; do not model the universe. |
| Version churn | Arrow has moved fast alongside Kotlin's context features. Pin versions and read release notes before upgrading. |
| Debuggability | A short-circuit is not a stack trace. Losing the failure origin is a real cost — log where you raise, not just where you handle. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Arrow means monad transformers everywhere." | Modern Arrow's headline API is `Raise`, which exists specifically to keep code sequential and avoid transformer stacks. |
| "`Either` should replace all exceptions." | Arrow's own guidance is to choose a channel per case: nullable for "absent", `Result` for untyped failure, `Either`/`Raise` for typed domain errors, exceptions for genuinely exceptional infrastructure faults. |
| "Arrow is heavy." | `arrow-core` is a modest pure-Kotlin dependency and KMP-ready. The cost is cognitive, not binary. |
| "Typed errors are slower." | `raise` is a stackless control-flow exception; allocation is minimal. This is not where your frames go. |
| "Optics is the main feature." | For most teams typed errors deliver the value; optics only pays off on deep immutable trees. |
| "Arrow replaces coroutines." | `arrow-fx-coroutines` builds *on* structured concurrency — it adds resource safety and parallel combinators, it does not replace `CoroutineScope`. |
| "You must adopt all of Arrow." | `arrow-core` alone, for one domain module, is a perfectly good adoption strategy — and the reversible one. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Arrow | ❌ Cost |
|---|---|---|
| Error correctness | Failures are in the signature; exhaustive `when` catches new cases at compile time | Only for the code you converted — boundaries need adapters |
| Readability (in-team) | `Raise` keeps code sequential; `ensure` reads like a guard clause | Newcomers must learn `bind`/`mapLeft`/accumulate semantics before reviewing |
| Validation UX | `mapOrAccumulate`/`zipOrAccumulate` report every error at once | A second mental model alongside fail-fast |
| Deep updates | Optics collapse `copy` chains into one expression | KSP codegen: build time + generated sources |
| Concurrency | `resourceScope`, `parZip`, `parMap` are cancellation- and leak-safe | Overlaps with what `coroutineScope` already gives you |
| Binary size | `arrow-core` is small and R8-friendly | Non-zero, and grows with fx/optics |
| Portability | Pure Kotlin, KMP-ready | Ties you to Arrow's release cadence and Kotlin feature churn |
| Hiring / onboarding | Strong signal for FP-literate teams | A real barrier for teams that are not — the decisive factor in practice |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| Rich domain with many expected failure modes (payments, booking, compliance) | 🟢 Arrow typed errors earn their keep | — |
| Form/input validation needing all errors at once | 🟢 `mapOrAccumulate` / `zipOrAccumulate` | A hand-rolled `List<Error>` accumulator |
| Deeply nested immutable domain models | 🟠 Optics | Flatten the model first — that is often the real fix |
| A CRUD app with two failure modes | 🔴 Overkill | A sealed `Result` type of your own, or `Result<T>` |
| Team that has not opted in | 🔴 Do not introduce it unilaterally | Sealed classes + `when` give 80% of the benefit with zero learning curve |
| A published SDK's public API | 🔴 Avoid | Do not force Arrow types on consumers; expose sealed classes or `Result` and keep Arrow internal |
| Infrastructure failures (disk, OOM, framework) | 🔴 Wrong channel | Let them throw; handle at a supervisor boundary |
| Resource-safe parallel work | 🟠 `arrow-fx-coroutines` is nice | `coroutineScope` + `use` often suffices → [03](03-coroutines-and-flow.md) |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Is a raise being swallowed? | Search for `catch (e: Throwable)` / bare `runCatching` inside `either { }` blocks — this is a lint rule worth writing |
| Where did a failure originate? | Log at the `raise` site; a short-circuit carries no stack trace |
| Is the error model consistent? | Konsist or detekt rule: modules that use `Raise` must not also throw domain exceptions → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) |
| Is optics codegen worth it? | Compare KSP task time in a Gradle build scan against the number of generated lenses actually used |
| What does Arrow cost in DEX? | APK Analyzer → DEX → `arrow.core` method count |
| Is adoption spreading or stalling? | Count modules depending on `arrow-core` over time; a stalled rollout is the worst outcome |

### 11 · 📚 References

- Working with typed errors — <https://arrow-kt.io/learn/typed-errors/working-with-typed-errors/>
- Arrow repository — <https://github.com/arrow-kt/arrow>
- Coroutines and structured concurrency → [03 · Coroutines & Flow](03-coroutines-and-flow.md)
- Architecture and domain-layer boundaries → [09 · Architecture & Modularization](09-architecture-and-modularization.md)

---

## Date & time libraries

### 1 · In one line

✅ For Android-only code use **`java.time`** with **core library desugaring** and stop thinking about it; use ✅ **`kotlinx-datetime`** when the code is shared through Kotlin Multiplatform; and delete 🔵 **ThreeTenABP**, which is archived and was only ever a backport of the API you can now use directly.

### 2 · The problem it solves

Date and time is the canonical example of a domain that looks trivial and is not. `java.util.Date` is a mutable millisecond wrapper that pretends to be a date, `Calendar` is mutable, zero-indexed for months and not thread-safe, and `SimpleDateFormat` is famously not thread-safe — a shared static instance produces silently corrupted output under concurrency.

Beyond the API, the domain itself is hostile: time zones shift by political decree, daylight-saving transitions make some local times **non-existent** and others **ambiguous**, days are not always 24 hours, and "the user's clock" is attacker-controlled. `java.time` (JSR-310) was designed to make these distinctions explicit in the type system.

### 3 · Why it was designed this way

`java.time`'s central idea is that "a time" is not one concept but several, and conflating them is the bug:

| Type | Means | Use for |
|---|---|---|
| `Instant` | A point on the physical timeline (UTC) | Timestamps, ordering events, durations, anything stored or sent |
| `LocalDate` / `LocalTime` / `LocalDateTime` | A calendar reading with **no** zone | Birthdays, alarm clocks, "9 AM local wherever you are" |
| `ZonedDateTime` | A local reading **plus** a zone and its rules | Displaying an instant to a human, scheduling across DST |
| `OffsetDateTime` | A local reading plus a fixed UTC offset | Wire formats (ISO-8601 with offset) |
| `Duration` | Exact elapsed time (seconds/nanos) | Timeouts, measurement |
| `Period` | Calendar amount (years/months/days) | "One month later" — which is not 30 days |

Everything is immutable and thread-safe, and formatting moved to the immutable `DateTimeFormatter`.

The Android problem was that `java.time` needed API 26, and apps supported API 21. ThreeTenABP existed to backport it. **Core library desugaring** then solved it properly at the toolchain level, which is why ThreeTenABP is archived: the platform problem it worked around no longer exists.

`kotlinx-datetime` exists for a different reason — `java.time` is a JVM API, so KMP code targeting iOS/JS/native needs a common multiplatform surface.

### 4 · 🏗️ How it works internally

- **Core library desugaring** is a **D8/R8** transformation, not a support library. Enable `isCoreLibraryDesugaringEnabled = true` and add `coreLibraryDesugaring(...)`; D8 rewrites references to `java.time.*` (and `java.util.stream`, `java.util.Optional`, `ConcurrentHashMap` and more) into a bundled backport under the `j$.` package namespace, and packages the implementation into your DEX. On API 26+ the rewritten calls delegate to the platform. See [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).
- **Cost:** desugaring adds DEX. It is charged once for the whole app, and it also unlocks `java.util.stream`, `Optional` and try-with-resources on `AutoCloseable`, so the marginal cost of `java.time` specifically is small.
- **Time-zone data.** On API 26+ `java.time` reads the platform's tzdb, which is updated by OS updates and, on supported releases, Google Play system updates/Mainline modules. Political time-zone changes therefore arrive without an app release on modern devices.

  > 🟡 *Verify: how the desugared library sources tzdb rules on **pre-API-26** devices (bundled snapshot vs platform data) determines whether an old device can be stale after a time-zone law change. Confirm against the current desugaring documentation and release notes before relying on either behaviour; the safe engineering answer is to never let the client be the authority on time.*

- **`kotlinx-datetime`** provides `Instant`, `LocalDate`, `LocalDateTime`, `LocalTime`, `TimeZone`, `DateTimePeriod`, `DatePeriod` and `DateTimeUnit` in common code, backed by `java.time` on JVM/Android, Foundation on Darwin, and its own implementation elsewhere. It is deliberately **smaller** than `java.time`: it covers what mobile apps actually need rather than the whole JSR-310 surface.

  > 🟡 *Verify: `Instant` and `Clock` have been migrating from `kotlinx.datetime` into the Kotlin standard library's `kotlin.time` package, with deprecations and typealiases in the datetime library. Check the current `kotlinx-datetime` API docs and release notes for which package your version expects before writing imports.*

- **Serialization.** `kotlinx-datetime` ships `kotlinx.serialization` serializers for its types. With `java.time` you register your own or serialise ISO-8601 strings — which you should be doing on the wire anyway.
- **The trust model.** `System.currentTimeMillis()` reflects the **user-settable** clock and can jump backwards. `SystemClock.elapsedRealtime()` is monotonic since boot and includes deep sleep — the correct source for measuring elapsed time. Server-issued timestamps are the only trustworthy wall clock. See [18 · Security & Privacy](18-security-and-privacy.md).

### 5 · Example

```kotlin
// build.gradle.kts — desugaring is the whole "how do I use java.time on old APIs" answer.
android {
    compileOptions { isCoreLibraryDesugaringEnabled = true }
}
dependencies {
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:<version>")
}
```

```kotlin
// Store and transmit Instant (a physical point in time). Convert to a zone only to display.
data class Booking(
    val id: String,
    val startsAt: Instant,          // UTC point on the timeline — unambiguous
    val zone: ZoneId,               // the *venue's* zone, needed to render it correctly
)

fun Booking.displayLabel(locale: Locale): String =
    startsAt.atZone(zone).format(
        DateTimeFormatter.ofLocalizedDateTime(FormatStyle.MEDIUM).withLocale(locale),
    )

// "One month later" is a Period, not 30 days — the calendar decides the length.
fun Booking.renewalDate(): LocalDate =
    startsAt.atZone(zone).toLocalDate().plus(Period.ofMonths(1))

// Measuring elapsed time uses the monotonic clock, never the wall clock:
// the user can move the wall clock backwards, and NTP corrections do it silently.
val start = SystemClock.elapsedRealtime()
doWork()
val elapsedMs = SystemClock.elapsedRealtime() - start
```

```kotlin
// Injecting the clock is what makes time-dependent logic testable.
// In production this is Clock.systemUTC(); in tests it is Clock.fixed(...).
class TrialGate(private val clock: Clock) {
    fun isExpired(startedAt: Instant, trial: Duration): Boolean =
        Instant.now(clock) >= startedAt.plus(trial)
}
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Storing `LocalDateTime` for an event | It has no zone, so it is only meaningful with an out-of-band zone. Store `Instant` (+ the zone if you must render it in the venue's zone). |
| `Duration` vs `Period` | `Duration.ofDays(1)` is exactly 24 hours; `Period.ofDays(1)` is "the same clock time tomorrow", which is 23 or 25 hours across a DST transition. Choosing wrong produces one wrong day per year. |
| Non-existent and ambiguous local times | During a spring-forward gap a local time does not exist; during autumn fall-back it happens twice. `ZonedDateTime` resolves these by documented rules — know which rule you are getting. |
| `System.currentTimeMillis()` is user-controlled | It can be wrong or moved backwards. Never use it for licensing, trials, rate limits or elapsed-time measurement. |
| Forgetting `isCoreLibraryDesugaringEnabled` | Compiles (the API exists in the compile SDK) and then `NoClassDefFoundError`s on old devices at runtime. |
| Desugaring needs R8/D8 keep awareness | Reflection over `java.time` types can break once rewritten to `j$.` — reflective serialisers need explicit configuration. |
| `SimpleDateFormat` still in the codebase | Not thread-safe; a shared static instance corrupts output under concurrency. Migrate to `DateTimeFormatter`. |
| Mixing `java.time` and `kotlinx-datetime` | Two `Instant` types with the same simple name. Conversions exist, but ambiguous imports are a real, recurring review problem. |
| Hard-coded format patterns for display | `"dd/MM/yyyy"` is wrong for most of the world. Use `ofLocalizedDate`/`ofLocalizedDateTime` for humans and ISO-8601 for machines. |
| Tests that call `Instant.now()` | Non-deterministic and unrunnable at DST boundaries. Inject a `Clock`. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "You still need ThreeTenABP below API 26." | No. `JakeWharton/ThreeTenABP` is **archived**; core library desugaring is the supported answer and needs no code changes. |
| "Desugaring is a support library." | It is a D8/R8 bytecode rewrite into the `j$.` namespace, applied at build time. |
| "`kotlinx-datetime` replaces `java.time` on Android." | It exists for **multiplatform**. On Android-only code `java.time` is richer and has no extra dependency. |
| "UTC everywhere solves time zones." | It solves *storage*. Display, "what day is it for this user", and recurring local events still need zone rules. |
| "A day is 24 hours." | Not across DST transitions, and not for calendar arithmetic. That is exactly why `Period` and `Duration` are different types. |
| "The device clock is reliable." | It is user-settable. Anything security- or billing-relevant must be server-authoritative. |
| "`Instant.now()` in a test is fine." | It makes the test time-dependent. Injected `Clock` costs one constructor parameter. |

### 8 · ✅❌ Pros & cons

| Option | ✅ Strengths | ❌ Costs |
|---|---|---|
| ✅ `java.time` + desugaring | Complete JSR-310 API, immutable, thread-safe, platform tzdb on modern devices, no third-party dependency | DEX growth from desugaring; must remember the flag; reflection needs care |
| ✅ `kotlinx-datetime` | Works in KMP common code, Kotlin-idiomatic, `kotlinx.serialization` support, small surface | Narrower API than JSR-310; extra dependency on Android-only code; package churn (see 🟡 above) |
| 🔵 ThreeTenABP | Historically correct answer pre-desugaring | **Archived**; requires explicit init and an assets-based tzdb; a second `Instant` type in imports |
| 🔴 `Date`/`Calendar`/`SimpleDateFormat` | Present on every API level | Mutable, not thread-safe, zero-indexed months, error-prone — a bug source, not a library |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Use instead |
|---|---|---|
| Android-only app, any `minSdk` | 🟢 `java.time` + core library desugaring | — |
| KMP shared module | 🟢 `kotlinx-datetime` | Expose `java.time` only from the Android source set |
| Measuring elapsed time / timeouts | 🟢 `SystemClock.elapsedRealtime()`, or Kotlin's `TimeSource.Monotonic` | Never the wall clock |
| Trials, licensing, rate limits | 🔴 Never trust the device clock | Server-issued timestamps → [23 · Authentication & Identity](23-authentication-and-identity.md) |
| New code using ThreeTenABP | 🔴 Do not | ✅ Desugared `java.time` — same API, no init call |
| `Date`/`Calendar` anywhere | 🔴 Migrate | ✅ `java.time`; add a detekt/lint rule to stop regressions |
| Human-facing formatting | 🟢 `DateTimeFormatter.ofLocalized*` with the user's `Locale` | Hard-coded patterns |
| Wire format | 🟢 ISO-8601 strings or epoch millis, always UTC | Locale-dependent strings on the wire |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Is desugaring actually on? | APK Analyzer → DEX → look for the `j$` package; absence means the flag is off |
| What does desugaring cost? | Build with and without, compare DEX size in APK Analyzer → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) |
| Does it survive a DST transition? | Instrumented tests with the device time zone set to one with DST, around the transition instants |
| Any legacy date APIs left? | Lint/detekt rule banning `java.util.Date`, `Calendar`, `SimpleDateFormat` |
| Is the wall clock being used for elapsed time? | Grep `currentTimeMillis` and review every hit |
| Do tests depend on real time? | Search for `Instant.now()`/`LocalDate.now()` without an injected `Clock` → [17 · Testing](17-testing.md) |

### 11 · 📚 References

- Java 8+ API desugaring support — <https://developer.android.com/studio/write/java8-support>
- `kotlinx-datetime` API docs — <https://kotlinlang.org/api/kotlinx-datetime/> · repository — <https://github.com/Kotlin/kotlinx-datetime>
- ThreeTenABP (archived) — <https://github.com/JakeWharton/ThreeTenABP>
- Build configuration and DEX budgets → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## UI & misc libraries

### 1 · In one line

The long tail: ✅ **ConstraintLayout for Compose** for genuinely constraint-shaped layouts, ✅ **Coil** and its decoder artifacts for images, charting libraries where the honest answer is "there is no default", and ✅ **`ActivityResultContracts.PickVisualMedia`** — the highest-value item here, because it usually removes your storage permissions entirely.

### 2 · The problem it solves

Every app hits the same five long-tail needs: a layout the built-in composables express awkwardly, images from the network, a chart, media picked from the user's library, and some small UI flourish. Each has a dozen candidate libraries of wildly differing quality, and the cost of choosing badly is not felt for a year — until the single maintainer stops publishing and you own a fork.

`PickVisualMedia` solves a much more concrete problem: the traditional "let the user pick a photo" flow requested `READ_EXTERNAL_STORAGE` (later `READ_MEDIA_IMAGES`), which shows a scary system dialog, is a Play Console declaration, and grants access to *every* photo on the device to read *one*.

### 3 · Why it was designed this way

The photo picker inverts the trust model. Instead of your process getting broad library access and then narrowing, a **system UI outside your process** shows the picker, the user selects specific items, and your app receives temporary read grants for exactly those URIs. Your app never holds a permission, so there is nothing to revoke and nothing to declare. `ActivityResultContracts.PickVisualMedia` is the Jetpack contract over that flow, with a backport that routes to the platform picker where available and a Play-services-provided module on older devices.

`ConstraintLayout for Compose` exists because Compose's layout model is *measure-once* and composable-local, which is excellent for hierarchy but awkward for "align these six views to each other" — a constraint solver is genuinely the right tool for that shape, and only that shape.

The charting story is different: charts are so app-specific that no library becomes the platform answer, so the ecosystem stays fragmented and honesty about that is more useful than a recommendation.

### 4 · 🏗️ How it works internally

- **`PickVisualMedia`.** `registerForActivityResult(ActivityResultContracts.PickVisualMedia())` → `launch(PickVisualMediaRequest(ImageOnly))` starts the system picker. The result is a content URI carrying a **temporary** read grant scoped to your process, and it dies with the task. To keep it, copy the bytes into your own storage or take a persistable grant where the provider offers one. `PickMultipleVisualMedia` handles multi-select; `isPhotoPickerAvailable()` reports availability. Because the picker runs out-of-process, no permission is requested and no Play Console declaration is triggered.
- **ConstraintLayout Compose.** `ConstraintLayout { }` creates refs via `createRefs()` and applies `Modifier.constrainAs(ref) { }`; the solver runs during measurement. `ConstraintSet`s can be swapped and animated (`MotionLayout` in Compose is built on this). It is a *second* layout algorithm inside Compose's measurement pass — powerful and not free.
- **Coil (3.x).** Compose-first, coroutine-based, `Flow`-friendly. The v3 rename is the thing that trips people up: coordinates moved from `io.coil-kt` to `io.coil-kt.coil3`, the package from `coil` to `coil3`, `coil-base` → `coil-core`, and `coil-compose-base` → `coil-compose-core`. **`coil-core` no longer has a network dependency**: you add `coil-network-okhttp` (or the Ktor artifact) explicitly, and forgetting to is the number-one v3 migration failure. Fetchers/decoders auto-register through a `ServiceLoader`. Format artifacts are opt-in: `coil-svg` (KMP), `coil-gif` and `coil-video` (Android-only). The singleton moved from `Coil` to `SingletonImageLoader`, `Drawable` became `Image`, `android.net.Uri` became `coil3.Uri`, and `Context` became `PlatformContext` — all consequences of becoming multiplatform. Full treatment in [12 · Networking, Serialization & Images](12-networking-serialization-images.md).
- **Charting.** Rendering is `Canvas` drawing plus hit-testing plus accessibility. Compose-native options (e.g. Vico) draw with `DrawScope`; View-based veterans (e.g. MPAndroidChart) draw on `android.graphics.Canvas` and need an `AndroidView` wrapper. Evaluate them on **accessibility** and **maintenance**, because that is where they usually fail — not on looks.

### 5 · Example

```kotlin
// The photo picker: no permission requested, no manifest entry, no Play declaration.
// Contrast with READ_MEDIA_IMAGES, which grants access to the entire photo library.
class ProfileFragment : Fragment() {

    private val pickImage = registerForActivityResult(
        ActivityResultContracts.PickVisualMedia(),
    ) { uri: Uri? ->
        // The grant is temporary and process-scoped. Copy the bytes now if you need
        // them after this task dies — persisting the URI string alone will fail later.
        uri?.let { viewModel.onAvatarPicked(it) }
    }

    private fun onChangeAvatarClicked() {
        pickImage.launch(
            PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly),
        )
    }
}
```

```kotlin
// ConstraintLayout for Compose: justified when the relationships are between siblings.
// If you can express it with Row/Column/Box, that is cheaper and easier to read.
@Composable
fun MediaCard(item: MediaItem, modifier: Modifier = Modifier) {
    ConstraintLayout(modifier) {
        val (art, title, subtitle, action) = createRefs()
        val textStart = createGuidelineFromStart(96.dp)

        AsyncImage(                                   // Coil 3 — needs coil-network-okhttp
            model = item.artworkUrl,
            contentDescription = null,
            modifier = Modifier.size(80.dp).constrainAs(art) {
                start.linkTo(parent.start, 8.dp)
                top.linkTo(parent.top, 8.dp)
            },
        )
        Text(item.title, Modifier.constrainAs(title) {
            start.linkTo(textStart); top.linkTo(art.top); end.linkTo(action.start, 8.dp)
            width = Dimension.fillToConstraints
        })
        Text(item.subtitle, Modifier.constrainAs(subtitle) {
            start.linkTo(title.start); top.linkTo(title.bottom, 4.dp)
        })
        IconButton(onClick = { }, Modifier.constrainAs(action) {
            end.linkTo(parent.end, 8.dp); centerVerticallyTo(art)
        }) { Icon(Icons.Default.MoreVert, contentDescription = "More options") }
    }
}
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Persisting a picker URI string | The grant is temporary. Saving the URI to a database and reading it after a reboot throws `SecurityException`. Copy the bytes, or take a persistable grant if the provider supports it. |
| Still declaring `READ_MEDIA_IMAGES` "just in case" | Triggers a Play Console permissions declaration and a scary prompt for a capability the picker already gave you. Remove it once you migrate. |
| Assuming the picker exists everywhere | Check `isPhotoPickerAvailable()`; the contract falls back, but availability and behaviour vary on older/non-GMS devices. |
| Large images from the picker | A modern phone photo decodes to tens of megabytes of `Bitmap`. Downsample on decode; never `BitmapFactory.decodeStream` at full size on the main thread. |
| Coil 3 with no network artifact | `coil-core` has no network fetcher. Every remote URL silently fails to load. Add `coil-network-okhttp` or the Ktor artifact. |
| Coil 3 cache-control | HTTP cache-control headers are **not** honoured by default in v3 — configure the network layer if you depend on server-driven caching. |
| ConstraintLayout Compose overuse | It is a solver running inside measurement. Using it where a `Row` would do costs performance and readability → [05 · Compose UI Performance & Adaptive](05-compose-ui-performance-and-adaptive.md). |
| `AndroidView`-wrapped View charts | Two layout systems, manual state sync, and Compose's recomposition does not know about the View's internal invalidation. Budget for the seam. |
| Chart accessibility | Most charting libraries render to a canvas with no semantics — a screen reader announces nothing. You must supply a text alternative. |
| Single-maintainer UI libraries | A stalled release cadence becomes your problem at the next Compose or `targetSdk` bump. Check the bus factor **before** adopting, not after. |
| Deep-linking a UI library into your design system | Every screen ends up importing it, and removal becomes a rewrite. Wrap it behind your own composable. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Picking a photo requires a storage permission." | Not with `PickVisualMedia`. The picker runs out-of-process and returns scoped, temporary grants. This is usually the single fastest privacy win available to an app. |
| "A picker URI is a file path." | It is a content URI backed by a provider, possibly a cloud provider with no local file at all. Use `ContentResolver`, never `File`. |
| "ConstraintLayout is the performant choice in Compose too." | The View-system flat-hierarchy argument does not transfer: Compose measures once, so deep nesting is not the same cost. Use ConstraintLayout for constraint-shaped problems, not for speed. |
| "Coil 3 is a version bump." | It is a coordinate, package and architecture change, with network support removed from core. Read the upgrade guide before bumping. |
| "A charting library with many stars is safe." | Stars measure past popularity. Check last release date, open-issue trends, Compose support and accessibility. |
| "Wrapping a View library in `AndroidView` is free." | You take on manual state synchronisation, lifecycle bridging and a recomposition seam. |
| "The photo picker is Android 13+ only." | The Jetpack contract backports it; check availability at runtime rather than gating on API level. |

### 8 · ✅❌ Pros & cons

| Choice | ✅ | ❌ |
|---|---|---|
| ✅ `PickVisualMedia` | No permission, no Play declaration, better UX, less data access to defend in review | Temporary grants must be handled; behaviour varies on old/non-GMS devices |
| ✅ ConstraintLayout Compose | Expresses sibling relationships and animatable `ConstraintSet`s well | A solver inside measurement; DSL is verbose; easy to overuse |
| ✅ Coil (3.x) | Compose-first, coroutines, KMP, modular decoders | v3 migration is real work; core has no network by default; cache-control off by default |
| 🟠 Charting libraries | Save weeks versus hand-rolling | Fragmented ecosystem, frequent bus-factor risk, accessibility usually absent |
| 🟠 Small single-purpose UI libraries | Solve a real gap quickly | Highest abandonment rate in the ecosystem; wrap them or write them |
| 🔴 Storage permissions for photo pick | — | Worse UX, more review burden, more data exposure, no benefit |

### 9 · 🎯 When to use / avoid

| Need | Decision | Use instead |
|---|---|---|
| Let the user pick photos/videos | 🟢 `ActivityResultContracts.PickVisualMedia` | Only use `MediaStore` queries if you genuinely need to enumerate the library |
| Full library enumeration (a gallery app) | 🟠 `MediaStore` + `READ_MEDIA_*` | Justify it in the Play declaration; most apps do not need it |
| A layout of six mutually aligned siblings | 🟢 ConstraintLayout Compose | `Row`/`Column`/`Box` if it fits — cheaper and more readable |
| Animating between two layout arrangements | 🟠 `ConstraintSet` / MotionLayout in Compose | `AnimatedContent` or `Modifier.animateContentSize` for simpler cases |
| Remote images | 🟢 Coil | Deep dive → [12 · Networking, Serialization & Images](12-networking-serialization-images.md) |
| GIF / SVG / video-frame thumbnails | 🟢 Coil's opt-in artifacts | Do not add them if you do not need those formats — each is DEX |
| One line chart | 🟠 A Compose `Canvas` you own | A charting dependency you cannot delete later |
| A dashboard with many chart types | 🟠 A maintained charting library | Budget for the accessibility work regardless |
| A one-file UI effect from a single-maintainer library | 🔴 Usually write it | If you adopt it, wrap it behind your own composable so removal is local |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Which permissions does the shipped app actually declare? | APK Analyzer → merged manifest, or `./gradlew :app:processReleaseManifest` and read the merged output |
| Did a library add a permission behind my back? | Merged-manifest diff in CI on every dependency bump → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) |
| Is the picker path permission-free end to end? | Revoke all permissions, run the flow, confirm no prompt appears |
| Are picked images blowing up memory? | Memory Profiler during pick + display; look for multi-MB `Bitmap` allocations → [14 · Performance & Memory](14-performance-and-memory.md) |
| Is Coil's network artifact present? | `./gradlew :app:dependencies` and grep `coil-network`; a missing one shows as "all remote images fail" |
| Is a UI library still maintained? | Last release date, commit cadence, open-issue trend, and whether it supports the current Compose version |
| Are charts accessible? | TalkBack over the chart; if it announces nothing, add a text alternative |

### 11 · 📚 References

- Photo picker — <https://developer.android.com/training/data-storage/shared/photopicker> · contract reference — <https://developer.android.com/reference/kotlin/androidx/activity/result/contract/ActivityResultContracts.PickVisualMedia>
- Shared storage / `MediaStore` — <https://developer.android.com/training/data-storage/shared/media>
- Compose libraries index — <https://developer.android.com/develop/ui/compose/libraries>
- Coil — <https://coil-kt.github.io/coil/> · Coil 3 upgrade guide — <https://coil-kt.github.io/coil/upgrading_to_coil3/>
- Images and image loading → [12 · Networking, Serialization & Images](12-networking-serialization-images.md)
- Permissions overview — <https://developer.android.com/guide/topics/permissions/overview>

---

## Build & quality tooling as dependencies

### 1 · In one line

Your build file declares two very different kinds of dependency — code that ships to users, and **tooling that shapes the code** (KSP, ktlint, Spotless, detekt, dependency-guard, Konsist) — and the second kind deserves the same evaluation rigour as the first, because it gates every commit the team makes. Deep dive in [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).

### 2 · The problem it solves

Without tooling, four costs are paid forever in code review: **formatting arguments** (nobody's job, everybody's opinion), **the same class of bug repeatedly** (a `TODO()` left in, a hard-coded dispatcher, a `println`), **silent dependency creep** (a transitive bump adds 400 KB and nobody notices), and **architectural erosion** (a UI module importing a data-layer implementation because nothing stopped it).

All four are mechanical. Machines are better than humans at all four, they never get tired, and — critically — a machine's verdict is not a personal criticism, which changes the tone of code review more than any process document.

### 3 · Why it was designed this way

The design principle across this category is **fail in CI, fix locally, never argue in review**. Each tool takes one class of judgement out of human hands:

- **KSP** replaced annotation processing because KAPT worked by generating Java stubs for every Kotlin file so `javac`-era processors could see them — enormous, wasteful, and blind to Kotlin-specific types. KSP reads Kotlin symbols directly, is incremental, and is roughly an order of magnitude cheaper on stub generation.
- **ktlint** is opinionated **by design**: its pitch is that it requires no configuration, so there is no style debate to have. It is both a linter and a formatter.
- **Spotless** is a *harness*, not a style: it runs formatters (including ktlint) across many file types with one `spotlessApply`/`spotlessCheck` pair, plus licence headers and import ordering.
- **detekt** targets *code smells and complexity*, not formatting — cyclomatic complexity, long parameter lists, swallowed exceptions, forbidden imports.
- **dependency-guard** makes the dependency **tree** a reviewable artifact by snapshotting it to a baseline file, so a transitive change appears as a diff in a pull request instead of as a mystery size regression.
- **Konsist** asserts *architecture* as tests: "classes in `:feature:*` must not import `:data:*:internal`", "every ViewModel name ends in `ViewModel`".

### 4 · 🏗️ How it works internally

**ktlint** — the one to know properly, because it is the most misunderstood entry here.

- **What it is:** an anti-bikeshedding Kotlin linter *with a built-in formatter*. It ships default rule sets and requires no configuration to start.
- **Where it lives now:** the project moved to **`github.com/ktlint/ktlint`** with documentation at **`ktlint.github.io/ktlint/`**, and states it is **no longer affiliated with Pinterest**. The Maven coordinates remain under `com.pinterest.ktlint` (e.g. `ktlint-cli`) — so a stale `pinterest.github.io` documentation link in your wiki is a broken link, not a wrong dependency. This trips up teams doing a docs audit.
- **How it is configured:** through **`.editorconfig`**, not a bespoke config file — so IDE, CLI and CI agree. The key property is `ktlint_code_style`, which selects `ktlint_official` (the default, most opinionated), `intellij_idea`, or `android_studio`. Individual rules are toggled with `ktlint_<ruleset>_<rule> = disabled`, and standard `.editorconfig` properties (`max_line_length`, `indent_size`, `insert_final_newline`) are honoured.
- **How it runs:** as native binaries or an executable jar, with reporters for `plain`, `json`, `html` and `checkstyle` output. **There is no official Gradle plugin** — the documented routes are the CLI, a Git pre-commit hook, or an integration such as Spotless or a community Gradle plugin. Teams that assume an official plugin exists usually end up with an unmaintained third-party one; running ktlint *through Spotless* is the lower-risk default.
- **Custom rules:** rule sets are pluggable — a rule visits the PSI/AST and emits offsets with messages, and may be auto-correctable.
- **Licence:** MIT.

**The others, concretely:**

| Tool | What it *is* | Mechanism | When to adopt |
|---|---|---|---|
| ✅ **KSP** (KSP2) | Kotlin symbol-processing API for codegen (Room, Hilt, Moshi, Glide, Epoxy) | Compiler plugin reading Kotlin symbols directly; incremental | Immediately — migrate off KAPT wherever the processor supports it |
| ✅ **ktlint** | Opinionated Kotlin linter **+ formatter** | `.editorconfig`-driven; CLI/jar; pluggable rule sets | Day one of any Kotlin project |
| ✅ **Spotless** | Multi-language format *harness* | Gradle plugin; `spotlessApply` / `spotlessCheck`; delegates to ktlint, google-java-format, prettier… | When you need one command for Kotlin + XML + Markdown + licence headers |
| ✅ **detekt** | Static analysis for smells, complexity, forbidden patterns | Analyses Kotlin PSI (+ optional type resolution); baseline file for legacy debt | Once the codebase is big enough that "we'll catch it in review" stops being true |
| ✅ **dependency-guard** | Dependency-tree **snapshot** | Writes a baseline list per configuration; CI fails on unreviewed drift | Any app where binary size or supply chain matters — so, any app |
| 🟠 **Konsist** | Architecture rules **as unit tests** | Reflection-free static inspection in a JUnit test | Multi-module codebases with layering that reviewers keep having to police |
| ✅ **dependency-analysis** | Finds unused / misdeclared dependencies | Bytecode analysis of what is actually used | Periodically, and before any size-reduction push |

**How they compose without fighting.** Run *formatting* (ktlint via Spotless) as an auto-fix step, *analysis* (detekt) as a report-only-then-fail gate with a baseline for legacy debt, and *snapshots* (dependency-guard) as a review artifact. Enable type resolution in detekt only when you need it — it is far slower because it requires full compilation.

### 5 · Example

```kotlin
// build.gradle.kts (root) — ktlint runs *through* Spotless, since ktlint has no
// official Gradle plugin. One `spotlessApply` fixes formatting for the whole repo.
plugins {
    id("com.diffplug.spotless") version "<version>"
    id("io.gitlab.arturbosch.detekt") version "<version>"
}

subprojects {
    apply(plugin = "com.diffplug.spotless")
    spotless {
        kotlin {
            target("**/*.kt")
            targetExclude("**/build/**")
            ktlint("<version>")          // style itself is configured in .editorconfig
            licenseHeaderFile(rootProject.file("spotless/copyright.kt"))
        }
        kotlinGradle { target("**/*.gradle.kts"); ktlint("<version>") }
    }
}

detekt {
    buildUponDefaultConfig = true
    config.setFrom(rootProject.file("config/detekt.yml"))
    // Freeze existing violations so the gate applies to *new* code only.
    baseline = rootProject.file("config/detekt-baseline.xml")
}
```

```kotlin
// app/build.gradle.kts — dependency-guard turns the resolved tree into a reviewable file.
// `./gradlew dependencyGuardBaseline` regenerates it; CI fails when a PR changes it silently.
apply(plugin = "com.dropbox.dependency-guard")

dependencyGuard {
    configuration("releaseRuntimeClasspath")
}
```

```kotlin
// A Konsist test: architecture becomes a failing test instead of a review comment.
class ArchitectureTest {
    @Test
    fun `feature modules must not depend on data internals`() {
        Konsist.scopeFromProject()
            .files
            .withPackage("com.example.feature..")
            .assertFalse { file -> file.hasImport { it.name.contains(".data.internal.") } }
    }
}
```

```properties
# .editorconfig — ktlint's single source of truth, shared by IDE, CLI and CI.
[*.{kt,kts}]
ktlint_code_style = ktlint_official
max_line_length = 120
indent_size = 4
insert_final_newline = true
# Disable an individual rule when it genuinely conflicts with a team convention:
# ktlint_standard_function-naming = disabled
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Assuming ktlint has an official Gradle plugin | It does not. Teams adopt an unmaintained third-party plugin and get stuck on an old ktlint. Run it through Spotless or the CLI. |
| Stale `pinterest.github.io` ktlint links | The project moved to `ktlint.github.io/ktlint/`; old documentation URLs 404 even though the Maven coordinates still start with `com.pinterest.ktlint`. |
| Two formatters fighting | IDE auto-format + ktlint + Spotless with different settings produces an infinite reformat loop in review. `.editorconfig` must be the single source of truth. |
| Adopting detekt with no baseline | Ten thousand violations on day one; the team disables it within a week. Generate a baseline, gate new code, burn the baseline down deliberately. |
| detekt type resolution | Dramatically more powerful *and* dramatically slower — it needs compilation. Enable it for the rules that require it, not globally, and not on every commit. |
| Format-on-save vs CI mismatch | If `spotlessCheck` fails but the IDE says the file is fine, the versions differ. Pin tool versions in the version catalog like any other dependency. |
| Baseline files as a dumping ground | A baseline is a debt ledger, not a mute button. If it only ever grows, the tool has been neutralised. |
| dependency-guard baseline churn | Every legitimate bump changes the file. That is the feature — but it needs a review culture, otherwise people regenerate it reflexively without reading the diff. |
| KAPT left on one module | A single KAPT processor keeps stub generation alive for that module and erases most of the KSP build-time win. Audit for `kapt` across all modules. |
| Konsist over-specification | Rules that encode today's package names break on every refactor. Assert *boundaries*, not naming trivia. |
| Tooling in the app's runtime classpath | Lint/analysis tools belong in `compileOnly`/`ksp`/plugin classpaths. A tooling artifact reaching `implementation` ships to users. |
| CI-only enforcement | If the only way to find a violation is a 12-minute CI run, developers will hate it. Provide a pre-commit hook or a fast local task. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "ktlint and detekt overlap." | They are complementary: ktlint is formatting/style with auto-fix; detekt is smells, complexity and forbidden patterns. Most teams run both. |
| "ktlint is a Pinterest project." | The project states it is **no longer affiliated with Pinterest** and moved to `github.com/ktlint/ktlint`. The Maven group ID kept the old name for compatibility. |
| "Spotless is a code style." | Spotless is a harness that *runs* formatters. Your Kotlin style still comes from ktlint and `.editorconfig`. |
| "KSP is a drop-in for KAPT." | Only if the processor ships a KSP version. Check each one; a single KAPT holdout keeps stub generation alive. |
| "Lockfiles and dependency-guard are the same thing." | Locking pins *versions* for reproducibility. dependency-guard makes the resolved tree **reviewable**. Different jobs; run both. |
| "Architecture rules need a custom Gradle plugin." | Konsist expresses them as ordinary JUnit tests — they run in the normal test task with normal failure output. |
| "Build tooling isn't a supply-chain risk." | Build plugins execute arbitrary code on developer machines and CI with full credentials. They are the *highest*-privilege dependencies you have. |
| "Adding tooling slows the build." | Formatting is fast. detekt with type resolution is slow. Measure with a build scan instead of guessing → [16](16-gradle-build-r8-delivery.md). |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ | ❌ |
|---|---|---|
| Review quality | Removes style and mechanical-bug debate entirely | Rules must be agreed once, or the argument moves into the config file |
| Consistency | Same verdict for every developer and CI | Version drift between IDE and CI produces confusing failures |
| Onboarding | New engineers get instant, impersonal feedback | Too many rules on day one feels hostile |
| Regression prevention | dependency-guard/Konsist catch drift no human would notice | Baselines need active maintenance or they become permanent |
| Build time | KSP is much faster than KAPT; formatting is cheap | detekt with type resolution and multi-tool CI adds real minutes |
| Risk | Catches real bugs before review | Build plugins run with full privileges — a genuine supply-chain surface |
| Deletability | Formatting tools are trivially removable | Codegen (KSP) is load-bearing; you cannot delete it in an afternoon |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Notes |
|---|---|---|
| Any Kotlin project, day one | 🟢 ktlint (via Spotless) + `.editorconfig` | Cheapest quality win available |
| Any project using Room/Hilt/Moshi | 🟢 KSP | Migrate off KAPT module by module |
| Codebase > ~50k lines or > ~5 engineers | 🟢 detekt with a baseline | Gate new code first, burn the baseline down after |
| Binary size or supply chain matters | 🟢 dependency-guard | Snapshot `releaseRuntimeClasspath` |
| Multi-module with enforced layering | 🟠 Konsist | Assert boundaries, not naming trivia |
| Before a size-reduction push | 🟢 dependency-analysis | Finds unused and misdeclared dependencies |
| A solo prototype | 🔺 ktlint alone | Everything else is process overhead at that size |
| A team that has not agreed on rules | 🔴 Do not enable a failing gate yet | Run report-only for a sprint, agree, then enforce |
| Adding a fourth overlapping linter | 🔴 No | Each gate costs CI time and attention; consolidate |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| What does each gate cost in CI? | Gradle build scan; compare task durations across runs |
| Is KAPT still alive anywhere? | `./gradlew :app:dependencies` per module and grep `kapt`, or check for the `kapt` plugin in each build file |
| Is the detekt baseline growing? | Track its line count over time in CI; a rising line is a rising debt |
| Did a PR change the dependency tree? | dependency-guard baseline diff in the PR |
| Do IDE and CI agree? | Run `spotlessCheck` locally on a file the IDE just formatted; a failure means version drift |
| Which rules fire most? | detekt HTML report / ktlint `html` or `json` reporter, aggregated over a month — high-frequency rules are candidates for a codemod or a team convention change |
| Are tooling artifacts leaking into the app? | APK Analyzer → DEX for tool package names; they should not be there |

### 11 · 📚 References

- ktlint documentation — <https://ktlint.github.io/ktlint/latest/> · repository — <https://github.com/ktlint/ktlint>
- detekt — <https://detekt.dev/>
- Spotless — <https://github.com/diffplug/spotless>
- dependency-guard — <https://github.com/dropbox/dependency-guard>
- Konsist — <https://github.com/LemonAppDev/konsist>
- Dependency analysis Gradle plugin — <https://github.com/autonomousapps/dependency-analysis-gradle-plugin>
- Migrate from KAPT to KSP — <https://developer.android.com/build/migrate-to-ksp>
- Build, R8 and delivery deep dive → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## Supply-chain hygiene

### 1 · In one line

Every dependency you declare is code you did not write, running with your app's permissions and your CI's credentials — and every *transitive* dependency is code you did not even choose, so the job is to make the real dependency set **visible, pinned, verified and revocable**.

### 2 · The problem it solves

A modern Android app declares perhaps 40 dependencies and resolves several hundred. Each one can read the user's data, make network calls, and — if it is a Gradle plugin — execute arbitrary code on developer machines and CI runners that hold signing keys and publishing tokens.

Three concrete failure modes recur across the industry: a **compromised or hijacked package** publishing a malicious version under a name you already trust; a **transitive bump** silently changing behaviour, adding a permission, or adding hundreds of KB; and **abandonment**, where a load-bearing dependency stops receiving fixes and you discover it during a `targetSdk` deadline.

### 3 · Why it was designed this way

Gradle's answer has three separable layers, and understanding which problem each one solves is the whole topic:

| Layer | Answers | Does **not** answer |
|---|---|---|
| **Dependency locking** | "Which *versions* resolve?" — reproducible builds | Whether those artifacts are authentic |
| **Dependency verification** (`verification-metadata.xml`) | "Are these artifacts the *exact bytes* I approved?" — checksums and/or PGP signatures | Whether the code is any good |
| **dependency-guard** | "Did this PR change the tree, and did a human look?" — reviewability | Authenticity or version pinning |

They are complementary. Locking without verification pins you to a version that could be republished; verification without review means you approved bytes nobody read.

The deeper design point is that **`implementation` vs `api` is a supply-chain control, not just a build-speed trick**: `api` leaks a dependency onto every consumer's compile classpath, so removing it later is a breaking change for them. `implementation` keeps the option to swap it out.

### 4 · 🏗️ How it works internally

- **Dependency verification.** `./gradlew --write-verification-metadata sha256 help` generates `gradle/verification-metadata.xml` listing checksums for every resolved artifact. Subsequent builds fail if any artifact's bytes differ. **The trust-on-first-use hazard is real:** the file is generated from whatever is in your caches at that moment, so if the cache was already poisoned you have just blessed the poison. Generate it on a clean machine with an empty cache, and treat every change to that file as a security review, not a chore.
- **Dependency locking.** `dependencyLocking { lockAllConfigurations() }` plus `--write-locks` writes `gradle.lockfile` per project. Later resolutions must produce exactly those versions or fail, which kills the "works on my machine, different transitive on CI" class of bug — especially with dynamic versions or `+` ranges (which you should not use anyway).
- **dependency-guard** snapshots the fully resolved list for a configuration into a checked-in baseline. Because it is a plain text file, a transitive change shows up as a **PR diff a human can review** — the difference between "a version number changed" and "a new artifact from a new group appeared".
- **`--dry-run` dependency insight.** `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` explains *why* a version won: which module requested it and which constraint or platform forced it.
- **Version catalogs and platforms.** `libs.versions.toml` centralises versions; a Gradle `platform()`/BOM applies aligned constraints across a family (Compose, Firebase, OkHttp). This converts "seventeen files to bump" into one.
- **The Play SDK Index** flags SDK versions that Google has marked as outdated or policy-violating, and Android Studio surfaces those warnings inline in the build file — a free external signal about a dependency's health.
- **Configuration cache and plugin trust.** A build plugin runs with your credentials at configuration time. Prefer plugins from the version catalog with pinned versions, avoid `buildscript` blocks pulling dynamic versions, and be aware that a compromised plugin is a far worse outcome than a compromised runtime library.

### 5 · Example

```kotlin
// settings.gradle.kts — restrict *where* artifacts may come from, and never
// let a plugin silently introduce a new repository at build time.
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google {
            // Only allow Google's repo to serve Google/AndroidX groups.
            content {
                includeGroupByRegex("com\\.android.*")
                includeGroupByRegex("com\\.google.*")
                includeGroupByRegex("androidx.*")
            }
        }
        mavenCentral()
        // No mavenLocal(), no dynamic-version snapshot repos in a release build.
    }
}
```

```kotlin
// build.gradle.kts — lock versions, and use implementation so the dependency
// stays swappable instead of becoming part of your module's public API.
dependencyLocking { lockAllConfigurations() }

dependencies {
    implementation(platform(libs.okhttp.bom))   // aligned family versions
    implementation(libs.okhttp)                 // internal — not leaked to consumers
    api(libs.core.model)                        // deliberate: it *is* our public API

    // Force a transitive upgrade for a known CVE, with a comment stating why and
    // a link to the advisory, so the next person knows when it can be removed.
    constraints {
        implementation("com.example:vulnerable-lib:1.2.4") {
            because("CVE-XXXX-YYYY fixed in 1.2.4; remove when upstream bumps it")
        }
    }
}
```

```text
# The four commands that make the supply chain visible.
./gradlew --write-verification-metadata sha256 help   # generate checksums (clean cache!)
./gradlew dependencies --configuration releaseRuntimeClasspath   # the full resolved tree
./gradlew :app:dependencyInsight --dependency okhttp --configuration releaseRuntimeClasspath
./gradlew dependencyGuardBaseline                     # snapshot the tree for review
```

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Generating verification metadata from a dirty cache | You bless whatever is already there. Trust-on-first-use is only safe from a clean, trusted starting point. |
| Treating the metadata diff as noise | Every artifact addition in that file is a new party trusted with your users' data. Review it like code. |
| Dynamic versions (`1.+`, `latest.release`) | Your build is not reproducible and an attacker only needs to publish a higher version number. Never in a release build. |
| `api` where `implementation` would do | Leaks the dependency to every consumer's compile classpath; removing it later is a **breaking change** → [24 · Library Design & Publishing](24-library-design-and-publishing.md). |
| Only scanning direct dependencies | Most of the resolved graph is transitive. Scan the resolved configuration, not the declared list. |
| Assuming a BOM pins everything | A BOM supplies constraints for its own family. Other dependencies can still drag a family member to a different version — check with `dependencyInsight`. |
| Build plugins treated as low risk | They execute at configuration time on machines with signing keys and publishing tokens. They are your highest-privilege dependencies. |
| Vendoring a fork and forgetting it | A forked, repackaged dependency stops receiving upstream security fixes and stops appearing in scanners. Record it in an inventory with an owner and a review date. |
| `mavenLocal()` in a shared build | Makes builds depend on an individual developer's machine state and is a trivial injection vector. |
| Licence blindness | Apache-2.0/MIT/BSD are fine for apps. **GPL/AGPL generally is not** for a closed-source app, and copyleft obligations are inherited transitively → [24](24-library-design-and-publishing.md). |
| Ignoring Play SDK Index warnings | Google marks SDK versions as outdated or policy-violating; some are blocking for release. Fix them before the deadline, not during it. |
| "We'll update dependencies later" | Dependency debt compounds: three years of skipped bumps is a migration project, not an afternoon. |

**When a dependency is abandoned — the playbook.**

| Step | Action |
|---|---|
| 1 · Confirm | Archived flag, last release date, open-issue trend, maintainer statement. "Quiet" ≠ "abandoned" — a small, finished library can be legitimately still. |
| 2 · Contain | Pin the version, ensure it is `implementation` not `api`, and confirm it is behind your own interface so callers do not import it directly. |
| 3 · Assess | Does it still work on the current `targetSdk`, current Kotlin, current AGP? Does it hold any CVEs? What is the blast radius if it breaks? |
| 4 · Decide | (a) Replace with a maintained or platform equivalent — always check AndroidX first; (b) inline the subset you actually use, with attribution and licence compliance; (c) vendor a fork with a named owner; (d) accept and monitor, with a review date. |
| 5 · Record | Write the decision, the owner and the review date somewhere durable. Undocumented decisions are re-litigated every year. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Maven Central artifacts are verified." | Publication requires signing, but that authenticates the *publisher*, not the *code*. A compromised publisher account still publishes valid signatures. |
| "A lockfile secures the build." | It pins versions for reproducibility. Verification metadata is what pins *bytes*. |
| "Popular means safe." | Widely used means widely *targeted*. It also means a compromise has a bigger blast radius. |
| "R8 removes unused dependency code, so size doesn't matter." | R8 removes unreachable code. A dependency you actually call is fully retained, along with anything it reflects on. |
| "Transitive dependencies are the author's problem." | They ship in **your** APK under **your** signature. They are your problem. |
| "Only runtime dependencies matter for security." | Build plugins and annotation processors run with more privilege than your app ever will. |
| "Fewer dependencies is always safer." | Hand-rolling crypto, HTTP or image decoding is worse than depending on a maintained library. The goal is *deliberate* dependencies, not zero. |
| "The licence is a legal problem, not an engineering one." | Copyleft obligations are inherited transitively through the graph, so the engineer who adds the dependency is the one who creates the obligation. |

### 8 · ✅❌ Pros & cons

| Practice | ✅ Benefit | ❌ Cost |
|---|---|---|
| Dependency verification | Detects tampered or substituted artifacts | Metadata churn on every bump; trust-on-first-use hazard |
| Dependency locking | Byte-identical resolution across machines and CI | Lockfiles to update; friction on every legitimate bump |
| dependency-guard baseline | Tree changes become reviewable PR diffs | Only works if reviewers actually read the diff |
| Version catalog + BOMs | One place to bump; aligned families | Indirection; a BOM can still be overridden by another constraint |
| Repository content filtering | An attacker cannot serve `androidx.*` from an untrusted repo | Filters need maintenance as groups are added |
| Scheduled dependency updates | Small, reviewable, continuous bumps | Constant PR noise; needs a triage owner |
| Licence scanning | Catches copyleft before it ships | False positives on multi-licensed artifacts |
| Vendoring a fork | Full control when upstream dies | You now own the maintenance and the security patching |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Notes |
|---|---|---|
| Any app that ships to users | 🟢 Version catalog + dependency-guard + scheduled updates | The minimum viable hygiene set |
| Regulated / high-value app | 🟢 Add dependency verification and locking | Generate metadata on a clean machine |
| Publishing a library or SDK | 🟢 `implementation` by default; `api` only deliberately | Every `api` entry is a compatibility promise → [24](24-library-design-and-publishing.md) |
| A dependency is archived | 🟠 Run the playbook above | Do not panic-replace a stable, finished library |
| Considering a GPL/AGPL dependency in a closed-source app | 🔴 Legal review first | Apache-2.0/MIT/BSD are the routine-safe cases |
| Adding a dependency for one utility function | 🔴 Write the function | Transitive weight and a permanent supply-chain entry for ten lines |
| A build plugin from an unknown author | 🔴 Highest-risk category | Read the source, pin the version, or do not adopt it |
| Prototype thrown away in two weeks | 🔺 Hygiene is overhead | But do not let the prototype become production without it |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| What is *actually* in the release build? | `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` |
| Why did this version win? | `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` |
| Did this PR change the tree? | dependency-guard baseline diff |
| Are the artifact bytes what I approved? | `gradle/verification-metadata.xml`; a build failure is the alarm |
| Did a dependency add a permission or component? | Merged-manifest diff in CI on every bump |
| What did it cost in size? | APK Analyzer DEX/size comparison between builds → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) |
| Is an SDK flagged by Google? | Play SDK Index, plus the inline warnings Android Studio shows in the build file |
| Which licences are in the build? | An OSS-licences plugin generating an attribution screen, reviewed at release |
| Is this dependency maintained? | Last release date, commit cadence, open-issue trend, archived flag, number of active maintainers |

### 11 · 📚 References

- Gradle dependency verification — <https://docs.gradle.org/current/userguide/dependency_verification.html>
- Gradle dependency locking — <https://docs.gradle.org/current/userguide/dependency_locking.html>
- Gradle platforms and BOMs — <https://docs.gradle.org/current/userguide/platforms.html>
- Add build dependencies (Android) — <https://developer.android.com/build/dependencies>
- Google Play SDK Index — <https://play.google.com/sdks>
- OSS licences plugin — <https://developers.google.com/android/guides/opensource>
- dependency-guard — <https://github.com/dropbox/dependency-guard>
- Publishing, `api` vs `implementation`, binary compatibility → [24 · Library Design & Publishing](24-library-design-and-publishing.md)

---

## Starter stacks

### 1 · In one line

A starter stack is a **default set of answers** to the questions every Android project asks, chosen once so that individual pull requests never have to relitigate them — and the right stack differs sharply between a greenfield Compose app, a large legacy app, a KMP app and a published SDK.

### 2 · The problem it solves

Two failure modes bracket every new project. The first is **analysis paralysis**: three days comparing DI frameworks before writing a screen. The second, worse one is **accretion**: every engineer picks their own favourite, and eighteen months later the app has two HTTP clients, three JSON parsers, two image loaders and two async models — none of which can be removed because each has one caller.

A written stack fixes both. It gives day-one velocity, and it makes "why are we adding a second one of these?" a question with a documented answer.

### 3 · Why it was designed this way

Three principles produce every recommendation below.

1. **Prefer the platform/AndroidX solution unless it clearly loses.** It is free, versioned with the OS, documented, and it will outlive your third-party choice.
2. **Optimise for deletability.** Every dependency should sit behind an interface you own, so replacing it is a module change, not a rewrite. The stack is a starting point, not a marriage.
3. **Match the stack to the constraint that actually binds.** Greenfield is bound by velocity, legacy by risk of regression, KMP by what compiles on every target, and an SDK by what you force on consumers. The same "best library" answer is wrong in at least two of those four contexts.

The fourth column is the one teams get wrong most often: **an SDK's dependency choices are its consumers' problems**. Every dependency an SDK exposes is a potential version conflict in someone else's app, which is why the correct SDK stack is aggressively minimal and heavily relocated.

### 4 · 🏗️ How it works internally

A stack is only a stack if it is *mechanically* enforced, otherwise it is a wiki page nobody reads. The enforcement mechanisms are:

- **Version catalog** (`gradle/libs.versions.toml`) — the single declaration point. A dependency not in the catalog is a visible exception.
- **Convention plugins** in `build-logic/` — one `id("myapp.android.feature")` applies the Compose setup, the DI plugin, the test dependencies and the compiler options. New modules inherit the stack instead of copying a build file.
- **dependency-guard** — the resolved tree becomes a reviewable baseline, so a second HTTP client cannot arrive quietly.
- **A `DEPENDENCIES.md` (or ADR) with the *reasons*** — because six months later nobody remembers whether Retrofit was chosen deliberately or by accident, and the reason is what tells you when the choice expires.

### 5 · Example

```toml
# gradle/libs.versions.toml — the stack's single declaration point.
# Bundles are the part teams skip, and they are what makes the stack usable:
# a module asks for a *capability*, not for six coordinates it might get wrong.
[versions]
composeBom = "<version>"
hilt       = "<version>"
retrofit   = "<version>"

[libraries]
androidx-compose-bom   = { module = "androidx.compose:compose-bom", version.ref = "composeBom" }
androidx-material3     = { module = "androidx.compose.material3:material3" }
hilt-android           = { module = "com.google.dagger:hilt-android", version.ref = "hilt" }
hilt-compiler          = { module = "com.google.dagger:hilt-android-compiler", version.ref = "hilt" }
retrofit               = { module = "com.squareup.retrofit2:retrofit", version.ref = "retrofit" }

[bundles]
# One reference per capability. Adding a seventh test library is a catalog change
# that shows up in review, not a line quietly appended to one module's build file.
compose-ui = ["androidx-material3", "androidx-activity-compose", "androidx-navigation3"]
unit-test  = ["junit", "turbine", "kotlinx-coroutines-test", "mockk"]

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
ksp                 = { id = "com.google.devtools.ksp", version.ref = "ksp" }
```

```kotlin
// A greenfield Compose app's dependency block, after the convention plugin.
// Note what is absent: no second HTTP client, no second JSON library,
// no reactive framework beyond coroutines, no utility grab-bag.
dependencies {
    implementation(platform(libs.androidx.compose.bom))
    implementation(libs.androidx.activity.compose)
    implementation(libs.androidx.navigation3)          // Nav3, stable since Nov 2025
    implementation(libs.androidx.lifecycle.viewmodel.compose)

    implementation(libs.hilt.android); ksp(libs.hilt.compiler)

    implementation(libs.retrofit)
    implementation(libs.retrofit.kotlinx.serialization)
    implementation(libs.okhttp.logging)                // debug-gated at the call site
    implementation(libs.kotlinx.serialization.json)

    implementation(libs.androidx.room.runtime); ksp(libs.androidx.room.compiler)
    implementation(libs.androidx.datastore.preferences)
    implementation(libs.coil.compose); implementation(libs.coil.network.okhttp)
    implementation(libs.androidx.work.runtime)

    debugImplementation(libs.chucker)
    releaseImplementation(libs.chucker.noop)
    debugImplementation(libs.leakcanary)
}
```

**The four stacks.**

**A · Greenfield Compose app** — optimise for velocity and for staying on the paved road.

| Concern | Choice | Tag | Why |
|---|---|---|---|
| UI | Compose + Material 3 | ✅ | The supported direction; adaptive layouts included |
| Navigation | Navigation 3 | ✅ | Stable since Nov 2025; Compose-native back stack |
| DI | Hilt | ✅ | Android-aware Dagger with less boilerplate → [10](10-dependency-injection.md) |
| Async | Coroutines + `Flow` | ✅ | The language answer; nothing else needed |
| Networking | Retrofit + OkHttp | ✅ | Or Ktor if you expect to go KMP → [12](12-networking-serialization-images.md) |
| Serialization | `kotlinx.serialization` | ✅ | Compiler plugin, no reflection, KMP-ready |
| Images | Coil | ✅ | Compose-first; remember `coil-network-okhttp` |
| Local DB | Room | ✅ | Compile-time-verified SQL, KMP-capable |
| Key–value | DataStore (Preferences) | ✅ | `SharedPreferences` is the legacy path |
| Background | WorkManager | ✅ | The only durable option → [13](13-concurrency-and-background-work.md) |
| Testing | JUnit, Turbine, `kotlinx-coroutines-test`, Compose test, Robolectric | ✅ | → [17](17-testing.md) |
| Quality | ktlint (via Spotless), detekt, dependency-guard | ✅ | Enable on day one, before there is debt |
| Debug | Chucker (debug-only), LeakCanary (debug-only), Timber | ✅ | Never `releaseImplementation` for Chucker/LeakCanary |
| Deliberately **not** included | RxJava, Arrow, Accompanist, a charting library, a utility grab-bag | 🔴 | Add only when a concrete requirement appears |

**B · Large legacy app** — optimise for *not breaking anything*. The stack is a migration order, not a shopping list.

| Concern | Position | Tag | Why |
|---|---|---|---|
| UI | Keep Views; add Compose via interop, screen by screen | ✅ | A big-bang UI rewrite does not land → [08](08-view-system-and-recyclerview.md) |
| Existing RxJava | Keep it; bridge with `kotlinx-coroutines-rx3` | 🔵 | Migrate leaves first; never a rewrite branch |
| DI | Keep Dagger; migrate to Hilt module by module if it pays | ✅ | Hilt and Dagger coexist |
| Networking | Keep OkHttp/Retrofit; consolidate to **one** client | ✅ | Two clients means two connection pools and two cache configs |
| Serialization | Migrate Gson/Jackson → Moshi or `kotlinx.serialization` at boundaries | 🟠 | Gson's reflection is R8-hostile and null-unsafe |
| KAPT | Migrate to KSP where processors support it | ✅ | The largest single build-time win available |
| Accompanist | Audit and remove — most modules graduated or were removed | 🔵 | It is pinning your Compose version |
| Stetho / Flipper | **Delete** | 🔴 | Both archived; use Studio Inspectors + Chucker |
| ThreeTenABP | Replace with desugared `java.time` | 🔵 | Archived; desugaring is the supported path |
| First tooling to add | dependency-guard, then detekt with a baseline | ✅ | Stop the bleeding before fixing the wound |
| First measurement | Baseline Profiles + startup traces | ✅ | Legacy apps almost always have startup debt → [14](14-performance-and-memory.md) |

**C · KMP app** — the binding constraint is "does it compile on every target?"

| Concern | Choice | Tag | Why |
|---|---|---|---|
| Shared logic | Kotlin Multiplatform | ✅ | → [22 · KMP & Beyond](22-kmp-and-beyond.md) |
| UI | Compose Multiplatform, or native UI per platform | 🟠 | Shared UI maturity varies by target — decide deliberately |
| Networking | Ktor Client | ✅ | Multiplatform by design; Retrofit is JVM-only |
| Serialization | `kotlinx.serialization` | ✅ | The multiplatform answer |
| DI | Koin, or manual constructor injection | 🟠 | Hilt/Dagger are JVM/Android-only; manual DI in common code is very defensible |
| Async | Coroutines + `Flow` | ✅ | Fully multiplatform |
| Persistence | Room (KMP) or SQLDelight | 🟠 | Verify current KMP target coverage for your platform set |
| Key–value | DataStore (multiplatform) | 🟠 | Check target support for your platforms |
| Date/time | `kotlinx-datetime` | ✅ | `java.time` is JVM-only |
| Images | Coil 3 | ✅ | v3 is multiplatform; `coil-gif`/`coil-video` remain Android-only |
| Testing | `kotlin.test` + `kotlinx-coroutines-test` in common | ✅ | Platform-specific tests in each source set |
| Watch out for | Anything JVM-only sneaking into `commonMain` | 🟠 | The compiler catches it — which is exactly why you put logic in common early |

**D · Published library / SDK** — every dependency you take becomes your consumers' conflict.

| Concern | Choice | Tag | Why |
|---|---|---|---|
| Dependency count | As close to zero as possible | ✅ | Each one is a potential version clash in someone else's app |
| Async surface | Coroutines, with a callback or `Future` façade for Java consumers | ✅ | Do not force `Flow` on a Java caller |
| Serialization | Do not expose one; keep it internal | ✅ | Exposing Moshi/`kotlinx.serialization` forces a version on consumers |
| Networking | Accept an injected `OkHttpClient`/engine rather than creating one | ✅ | Lets the host app own the pool, cache, interceptors and pinning |
| DI | None in the public API | ✅ | Never require consumers to use your DI framework |
| `api` vs `implementation` | `implementation` everywhere unless the type is in your public API | ✅ | Every `api` entry is a permanent compatibility promise |
| Unavoidable dependencies | Shade/relocate where licence permits | 🟠 | Prevents diamond conflicts; increases size and complicates debugging |
| Compatibility | Binary-compatibility validator + explicit API mode | ✅ | Catches accidental breakage in CI → [24](24-library-design-and-publishing.md) |
| Logging | An interface the host implements; no forced logger | ✅ | Never plant a Timber tree or install a global handler in a consumer's app |
| R8 | Ship `consumer-rules.pro` | ✅ | Consumers should not have to reverse-engineer your keep rules |
| Deliberately **not** included | Hilt, Retrofit, Arrow, Rx, or any opinionated framework in the public API | 🔴 | Every one is a constraint on someone else's architecture |

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Treating the stack as permanent | It is a default with an expiry date. Re-review annually; Nav3, KSP2 and Coil 3 all changed the right answer within a couple of years. |
| Copying a stack without the constraints | The greenfield stack applied to a legacy app produces a stalled migration; the app stack applied to an SDK produces angry consumers. |
| No enforcement mechanism | A wiki page is not a stack. Version catalog + convention plugins + dependency-guard are. |
| Convention plugins that over-apply | If every module gets Compose and Room, pure-Kotlin domain modules pay Android build cost for nothing. |
| Chucker/LeakCanary in release | Ships an interceptor holding request/response bodies, or a heap-dumping analyser, to users. Always `debugImplementation` + a no-op release artifact. |
| One BOM assumed to pin everything | A BOM constrains its own family only; other constraints can still win. Verify with `dependencyInsight`. |
| "Standard stack" as an argument-ender | If someone has a concrete reason to deviate, the answer is to update the stack or record an exception — not to enforce the page. |
| SDK stack chosen like an app stack | Every dependency an SDK exposes is a version conflict waiting to happen in a consumer's build. |
| KMP stack picked from Android habits | Retrofit, Hilt and `java.time` are JVM/Android-only. Choosing them forces logic out of `commonMain`. |
| Adding a library "we'll probably need" | Speculative dependencies never get removed. Add on the day you need it. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "There is one correct Android stack." | There are at least four, and the differences are driven by the binding constraint, not by taste. |
| "Greenfield means newest of everything." | Greenfield means *paved road*. Experimental libraries in a new app buy risk you will pay for in year two. |
| "Legacy apps should modernise the stack first." | Legacy apps should modernise the *build and measurement* first, then the code. You cannot safely migrate what you cannot measure. |
| "KMP means sharing UI." | Most successful KMP adoptions share domain, data and networking, and keep native UI. Shared UI is an independent, later decision. |
| "An SDK should offer the nicest possible Kotlin API." | An SDK should offer the *least intrusive* API. Elegance that forces a dependency on consumers is a bug. |
| "Once we pick a stack, the debate is over." | The debate is over *per pull request*. It reopens on a schedule, with data. |
| "More libraries means faster delivery." | Up to a point. Past it, upgrade friction, build time and conflict resolution dominate. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Having a documented stack | ❌ Cost |
|---|---|---|
| Velocity | No per-PR debate; new modules inherit correct defaults | A wrong default propagates just as fast |
| Consistency | One HTTP client, one JSON library, one async model | Genuine exceptions need a lightweight escape hatch |
| Onboarding | New engineers learn one set of tools | Broader industry experience is less transferable in |
| Upgrades | One version catalog, one bump | Convention plugins are their own codebase to maintain |
| Review quality | Deviations are visible and discussable | Enforcement can become dogma if reasons are not recorded |
| Risk | Paved-road choices are the well-tested ones | Standardising on a losing bet propagates the mistake everywhere |

### 9 · 🎯 When to use / avoid

| Situation | Decision | Notes |
|---|---|---|
| New app, team of 3+ | 🟢 Adopt stack A on day one | Enforce via convention plugins immediately |
| Existing large app | 🟢 Write down the *current* stack first | You cannot converge on a target you have not documented |
| Going multiplatform | 🟢 Stack C, and audit stack A for JVM-only choices | Retrofit/Hilt/`java.time` are the usual blockers |
| Publishing an SDK | 🟢 Stack D — minimal and relocated | Every dependency is a consumer conflict |
| A weekend prototype | 🔺 Skip the ceremony | Add the stack the day it becomes a product |
| A team with one strong dissenting view | 🟠 Record it as an ADR | An exception with a reason beats an unenforced rule |
| Someone proposes a second library in an existing category | 🟠 Require a written comparison | Usually the answer is to fix the incumbent |
| Annual review | 🟢 Re-evaluate every category against AndroidX | The platform absorbs categories over time — that is the pattern of this whole chapter |

### 10 · 🔍 How to observe it

| Question | How |
|---|---|
| Is the real build using the documented stack? | `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` vs the stack document |
| Are there duplicate solutions in one category? | Grep the resolved tree for two HTTP clients, two JSON libraries, two image loaders |
| Are modules bypassing convention plugins? | Look for feature modules that declare dependencies directly instead of applying the plugin |
| Did debug-only tools leak into release? | APK Analyzer → DEX on a **release** build; search for `chucker` and `leakcanary` |
| Is the stack drifting? | dependency-guard baseline diffs over time |
| Is anything JVM-only in `commonMain`? | The KMP compiler fails the build — treat that failure as the signal, not an obstacle |
| Is a category now covered by AndroidX? | Re-read the AndroidX release notes each quarter — <https://developer.android.com/jetpack/androidx/versions/all-channel> |

### 11 · 📚 References

- AndroidX release notes (all channels) — <https://developer.android.com/jetpack/androidx/versions/all-channel>
- Add build dependencies — <https://developer.android.com/build/dependencies>
- Gradle platforms and BOMs — <https://docs.gradle.org/current/userguide/platforms.html>
- DI choices → [10 · Dependency Injection](10-dependency-injection.md) · Networking → [12 · Networking, Serialization & Images](12-networking-serialization-images.md)
- Build logic and convention plugins → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)
- KMP → [22 · Kotlin Multiplatform, Form Factors & On-Device AI](22-kmp-and-beyond.md) · SDK publishing → [24 · Library Design & Publishing](24-library-design-and-publishing.md)

---

## Precise definitions

Terms that get used loosely in library-selection arguments, and what they actually mean. Getting these wrong is how a team ends up defending the wrong dependency.

| Term | Precise meaning | Commonly confused with |
|---|---|---|
| **Source compatibility** | Existing source still *compiles* against the new version | Binary compatibility — a rename can keep source compiling via a typealias while breaking every pre-compiled consumer |
| **Binary compatibility** | Already-compiled bytecode still *links and runs* against the new version | Source compatibility. Adding a parameter with a default value is source-compatible and binary-**in**compatible on the JVM |
| **Semantic versioning (semver)** | `MAJOR.MINOR.PATCH`: MAJOR = breaking, MINOR = additive, PATCH = fixes. A *promise*, not a mechanism | "The version number went up so it must be safe." Nothing enforces semver unless the project runs a binary-compatibility validator |
| **API vs implementation dependency** | `api` puts the dependency on consumers' compile classpath; `implementation` keeps it internal | A build-speed setting. It is really a **public-API and supply-chain** decision |
| **Transitive dependency** | A dependency pulled in by one of your dependencies | "Not my code." It ships in your APK under your signature |
| **Method count** | Number of method references in the DEX. Historically capped at 65,536 per DEX file | APK size. Multidex solved the *cap*; method count still drives DEX size and verification cost |
| **Binary size cost** | Δ in download and install size attributable to a dependency, measured **after R8** | The artifact's JAR size, which is pre-shrink and usually a large overestimate |
| **Bus factor** | How many maintainers can leave before the project stalls. A bus factor of 1 is the ecosystem's single biggest risk | Star count, which measures past popularity, not future maintenance |
| **Maintenance mode** | The maintainers state they will fix bugs but add no features | **Archived**, which is read-only: no fixes at all, and a permanent, checkable GitHub flag |
| **Deprecated** | Still present and working, marked for removal, with a documented replacement | Removed. Deprecated code still runs; removed code does not link |
| **Backpressure** | A mechanism letting a *consumer* signal how much it can accept, so a fast producer does not overwhelm it | Buffering, which is what you do *without* backpressure — and why unbounded buffers OOM |
| **Cold vs hot stream** | Cold starts work per collector and each gets its own values (`Flow`, `Observable` from a factory); hot emits regardless of collectors, and late collectors miss earlier values (`SharedFlow`, `Subject`) | "Cached vs uncached". Hotness is about the *producer's* lifecycle, not caching |
| **Idempotent** | Applying the operation twice has the same effect as once | Pure. An idempotent operation may still have side effects — it just does not *accumulate* them. Critical for retries |
| **Thread-safe** | Correct under concurrent access from multiple threads | Reentrant — safe to re-enter from the *same* thread (e.g. inside a callback it triggered) |
| **Atomic** | Indivisible with respect to other threads: no observer sees a partial state | Thread-safe. A class can be thread-safe via locking without any individual operation being lock-free atomic |
| **Memory leak** | Memory that is unreachable to the program's logic but still **reachable by the GC**, so it is never collected | Retention — a *deliberate* long-lived reference. High retention is a design choice; a leak is a bug |
| **Allocation churn** | High rate of short-lived allocations, forcing frequent GC and causing jank | A leak. Churn's memory *is* freed — the cost is the collector running during your frames |
| **ANR** | Application Not Responding: the main thread failed to service input or a broadcast within the system's window | Crash. The process is alive and simply not answering → [15](15-crash-anr-and-observability.md) |
| **Jank** | A frame missed its deadline, causing visible stutter | ANR. Jank is per-frame and usually milliseconds |
| **Frozen frame** | A frame that took far longer than the budget (hundreds of ms) — perceived as a freeze | ANR. It is still a rendering metric, not a system watchdog trip |
| **Normalized cache** | Stores *entities* keyed by identity, so one object updated anywhere is updated everywhere it appears | HTTP cache, which stores whole **responses** keyed by URL and cannot share entities between them |
| **Shading / relocation** | Repackaging a dependency's classes under your own namespace so consumers cannot conflict with it | Bundling. Bundling ships the classes; relocation ships them **renamed** so no diamond conflict exists |
| **Desugaring (core library)** | A D8/R8 build-time bytecode rewrite that makes newer JDK APIs (`java.time`, streams) work on older Android versions | A support library. There is no runtime shim you call — the rewrite is invisible in source |
| **Supply-chain risk** | The risk that code you did not write — including transitively — is malicious, compromised, or abandoned | "Security of my code." Most of the bytecode in your APK is not yours |
| **Trust on first use (TOFU)** | Accepting whatever is present the first time and pinning it thereafter | Verification. If the first observation was already compromised, TOFU pins the compromise |
| **Vendoring** | Copying a dependency's source into your repository and maintaining it yourself | Forking. A fork can still merge upstream; vendored code usually drifts and stops receiving security fixes |

---

## 🧩 Design patterns in play

Deep dives live in the sibling guide: [Creational](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) · [Structural](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) · [Behavioral](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md).

| Component | Pattern | Why it qualifies — and how the parts are wired |
|---|---|---|
| `ProcessCameraProvider` + use-case binding | ✅ [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) | It is a deliberately narrow front for Camera2's `CameraManager`, `CameraDevice`, `CaptureSession` and `CaptureRequest`. The subsystem is fully hidden; `bindToLifecycle(owner, selector, useCases…)` is the only entry point the app touches. |
| `Preview` / `ImageCapture` / `ImageAnalysis` / `VideoCapture` | ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) | Each `UseCase` is an interchangeable capture algorithm over the same camera. The provider is the context; the app selects the strategies; hardware level constrains which combinations may be active. |
| `CameraSelector` | 🟡 Specification (approximate) | A composable predicate over available cameras (`requireLensFacing`, custom filters) that CameraX evaluates during binding. Not a canonical GoF pattern — GoF has no Specification — hence the 🟡. |
| `bindToLifecycle` | ✅ [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) | CameraX registers as a `LifecycleObserver` on the passed `LifecycleOwner`; the owner is the subject, and `onStart`/`onStop` drive camera open and close. The app never calls "start camera". |
| `ImageAnalysis.Analyzer` + backpressure strategy | ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) | `STRATEGY_KEEP_ONLY_LATEST` and `STRATEGY_BLOCK_PRODUCER` are two interchangeable policies for the same "frames arrive faster than we consume them" problem, selected at build time on the use case. |
| `MediaSource` / `DataSource.Factory` (Media3) | ✅ [Abstract Factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory) | A factory produces the family of objects needed for one media type; `MediaItem` → `MediaSource` resolution picks the family (progressive, HLS, DASH) so `ExoPlayer` never names a concrete source class. |
| `DataSource` wrapping (`CacheDataSource` over `HttpDataSource`) | ✅ [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) | Each wrapper implements `DataSource` and adds one behaviour — caching, encryption, statistics — while delegating reads downstream. Composition order is the configuration. |
| `TrackSelector` / `LoadControl` | ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) | Adaptive bitrate selection and buffering policy are pluggable algorithms the player calls into. `DefaultTrackSelector` and `DefaultLoadControl` are just the default strategies. |
| `Player.Listener` | ✅ [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) | The player is the subject; listeners register and receive `onPlaybackStateChanged`, `onPlayerError`, `onTracksChanged`. Multiple independent observers (UI, analytics) attach without knowing about each other. |
| `MediaController` → `MediaSession` | ✅ [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) (remote proxy) | `MediaController` implements the **same `Player` interface** as the real player but forwards every call across a process boundary via Binder to the `MediaSession`. That interface identity is exactly what makes it the textbook remote-proxy case. |
| OkHttp interceptor chain (Chucker, logging, auth) | ✅ [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) | Each `Interceptor` receives a `Chain`, may act, and calls `chain.proceed(request)` to pass control on. Application vs network interceptor placement is literally a choice of position in the chain. |
| Coil's interceptor pipeline | ✅ [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) | Same shape as OkHttp's, applied to image requests: memory-cache lookup, fetch, decode and transform are links, each able to short-circuit the chain. |
| Retrofit service interfaces | ✅ [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) | `Retrofit.create()` returns a `java.lang.reflect.Proxy` implementing your interface; each call is translated into an HTTP request. → [12](12-networking-serialization-images.md) |
| Timber's `Tree` | ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) + [Composite](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#composite) | Each planted `Tree` is an interchangeable logging strategy (`DebugTree`, a crash-reporting tree). The static `Timber` façade holds a list and forwards to all of them, so many trees behave as one — the Composite part. |
| `RxJavaPlugins` hooks | ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) 🟡 | Global, replaceable policies for error handling and scheduler creation. Approximate: the injection point is a static registry, which GoF would not call a context object. |
| Rx operator chains | ✅ [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) | Every operator returns a new `Observable` wrapping the upstream and implementing the same interface, adding one transformation — the same shape as `Flow` operators. |
| Arrow's `Raise<E>` scope | 🟡 approximate | Closest to a scoped-effect/continuation mechanism. There is no GoF equivalent; the nearest analogue is a context object combined with non-local return. Do not claim a GoF name for it. |
| ktlint / detekt rule sets | ✅ [Visitor](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#visitor) | Rules visit nodes of a fixed AST/PSI structure and emit findings. New rules are added without changing the tree types — the exact problem Visitor exists to solve. |
| Apollo's normalized cache | 🟡 Identity Map (approximate) | Entities are stored once under a `CacheKey` and shared by every query referencing them. That is Fowler's Identity Map, not a GoF pattern — hence 🟡. Compare with the [Repository](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md#repository) pattern, which owns *where* data comes from rather than *how* it is deduplicated. |
| Accompanist → AndroidX graduation | 🟡 not a code pattern | An API-lifecycle process (incubate → upstream → deprecate → remove), not a GoF pattern. Listed because it is routinely mislabelled "the Adapter pattern for Compose". |
| `RecyclerView.Adapter` | ❌ **not** the GoF Adapter | GoF Adapter converts one *existing interface* into another. `RecyclerView.Adapter` creates and binds view holders — closer to Factory Method plus a data source. The name is historical. |
| `BitmapFactory` | ❌ **not** Factory Method | It is a **static factory** (`decodeStream`, `decodeResource`). Factory Method requires an overridable instance method whose subclass decides the concrete type. |
| `CoroutineScope` | ❌ not a GoF pattern | A structured-concurrency lifetime holder. Naming it Facade or Mediator adds nothing. |
| `Application` | ❌ not the Singleton pattern | The framework instantiates exactly one instance; the class has no private constructor and no `getInstance()`. Single-instance-by-construction ≠ the Singleton pattern. |

---

## 🎤 Senior-level questions

- **1 · A staff engineer asks you to justify adding a 400 KB library that saves two weeks. What is your answer?**
  Reframe from cost to *lifecycle*. Measure the real cost first: build a release APK with and without it and compare DEX size **after R8**, not the JAR size. Then ask the three questions that actually decide it. *Can I delete this in a year?* — if it will be imported by fifty files, the answer is no unless I wrap it behind my own interface. *What is the bus factor and release cadence?* — a single-maintainer library with a six-month gap is a `targetSdk`-deadline risk. *Does the platform already do this?* — AndroidX absorbs categories over time, and the platform version is free and will outlive the third-party one. If the answer is still yes, take it with an interface boundary, an `implementation` (not `api`) declaration, and a dependency-guard baseline so its transitive growth is visible.

- **2 · Why did CameraX exist when Camera2 was already powerful, and what did it actually change?**
  Camera2 is a complete API, but its *behaviour* varies enormously across devices: hardware levels differ, some devices lie about capabilities, and use-case combinations that work on one flagship fail on another. That variability, not API surface, was the cost. CameraX adds a device-compatibility-tested layer over Camera2, plus a lifecycle-aware binding model, so the app declares *what* it wants (`Preview`, `ImageCapture`, `ImageAnalysis`) and CameraX resolves *how* on that specific device. The design trade is deliberate: you give up fine-grained per-frame control to get a surface that behaves consistently. When you genuinely need manual control of the capture pipeline, dropping to Camera2 is still the correct answer — and for a one-shot photo, `ACTION_IMAGE_CAPTURE` needs no camera dependency at all.

- **3 · Why was ExoPlayer built rather than fixing `MediaPlayer`, and why did it become Media3?**
  `MediaPlayer` is implemented in the platform, so its behaviour is frozen per OS version and fixes ship on a multi-year cycle you cannot influence. Adaptive streaming (DASH/HLS), pluggable DRM and custom buffering all needed to evolve much faster than that. ExoPlayer moved playback into the app as a library, so bugs are fixed by a dependency bump. Media3 is the consolidation step: `MediaPlayer`, the old `MediaSession` and ExoPlayer had three overlapping surfaces, and Media3 unified them under a single `Player` interface — which is what makes `MediaController` a transparent remote proxy for the real player.

- **4 · Your `ImageAnalysis` analyzer runs for three frames then the preview freezes. Diagnose it.**
  Almost certainly a missing `imageProxy.close()`. The analyzer holds images from a small, fixed pool; with `STRATEGY_KEEP_ONLY_LATEST` the pipeline is effectively one-deep, so an unclosed proxy means no buffer is available and frame delivery stops. The preview freezing too is the tell that this is producer-side, not analyzer-side. Fix: `close()` in a `finally` so it runs on every path including exceptions. The related trap is `STRATEGY_BLOCK_PRODUCER`, which blocks the **camera device** rather than just the analysis queue — so a slow analyzer stalls the bound `Preview` as well.

- **5 · Background audio stops when the user swipes the app away. Diagnose it.**
  Work through the chain in order. Is playback in a `MediaSessionService` rather than tied to an Activity? Does the manifest declare `FOREGROUND_SERVICE` **and** `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, with `foregroundServiceType="mediaPlayback"` on the service? Is `onGetSession` returning a non-null `MediaSession`? Is the notification actually posted so the service is genuinely foreground? Then check `onTaskRemoved` — the default behaviour keeps the service alive while playback is ongoing, so an overridden version that calls `stopSelf()` unconditionally is a common self-inflicted cause. Finally check OEM battery restrictions, which are the invisible variable in every "works on Pixel, fails on that brand" report.

- **6 · A tutorial recommends `rememberSystemUiController` and Accompanist's pager. What do you tell the author?**
  Both are gone from Accompanist — System UI Controller is explicitly listed as deprecated and removed, and the pager graduated into `androidx.compose.foundation.pager`. Accompanist's stated purpose is to incubate APIs and then be deleted once they reach AndroidX, so its advice ages faster than almost anything else in the ecosystem. The modern equivalents are `enableEdgeToEdge()` plus `WindowInsets` for system bars — mandatory behaviour at `targetSdk` 36, not a style choice — and `rememberPagerState(pageCount = { n })` with Foundation's `HorizontalPager`. The signature change from `count: Int` on the composable to `pageCount: () -> Int` on the state is the giveaway that a snippet is stale.

- **7 · You inherit an app using Stetho. What do you do, and why did tools like it disappear?**
  Delete it. `facebook/stetho` is archived, and it worked by embedding a debug server *inside your process* that spoke the Chrome DevTools protocol over a Unix domain socket bridged by `adb forward` — powerful, but a genuine attack surface if it ever reached a release build, and permanently in a race with Chrome's protocol changes. It was replaced from two directions at once: Android Studio's Network, Database, Layout and Background Task Inspectors do the same jobs out-of-process over the existing debug channel with no app dependency at all; and Chucker covers on-device network inspection as an OkHttp interceptor with a no-op release artifact. The general lesson is that in-process debug bridges lost to out-of-process tooling because the tooling does not ship in the APK.

- **8 · When is RxJava still the right answer in 2026?**
  When it is already there and working. A large Rx codebase should not be rewritten for its own sake — the correct move is `kotlinx-coroutines-rx3`, which bridges both directions with correct cancellation, so new code is written in coroutines and old code is migrated leaf-first at module boundaries. Two things must happen on day one of that plan: install `RxJavaPlugins.setErrorHandler`, because post-disposal errors are otherwise rethrown on a scheduler thread and crash the process, and stop `Schedulers.io()` fan-out from creating unbounded threads. For genuinely new code, coroutines win because cancellation is *structural* — you cannot forget a `Disposable` you never had.

- **9 · When does Arrow pay for itself, and when is it a mistake?**
  It pays when the domain has many *expected* failure modes that the type system should enumerate — payments, booking, compliance — and when the whole team has opted in. `Raise<E>` is the key design idea: the error channel is a *context*, so the code stays sequential instead of becoming `flatMap` soup, and only materialises into an `Either` at the boundary. It is a mistake when adoption is partial, because then you have two error models and adapters at every seam; when the domain has two failure modes and a sealed class would do; and in a published SDK's public API, where you would be forcing Arrow on every consumer. The real cost is never binary size — it is the reading comprehension of everyone who joins later.

- **10 · A dependency you rely on is archived. Walk through your response.**
  Confirm it first: an archived flag and a stale release date, not just quietness — a small, finished library can legitimately be still. Then contain it: pin the version, make sure it is `implementation` rather than `api`, and check whether callers import it directly or go through an interface you own. Assess the blast radius: does it work on the current `targetSdk`, Kotlin and AGP, and does it carry any known CVEs? Then decide between replacing it (check AndroidX first — this is how most of this chapter's history went), inlining the subset you actually use with correct attribution, vendoring a fork with a named owner, or accepting it with a scheduled review. Finally *record the decision*, because an undocumented one gets re-litigated annually.

- **11 · Why is `implementation` vs `api` a supply-chain decision rather than a build-speed setting?**
  `api` puts the dependency on every consumer's compile classpath, so consumers can — and eventually will — import it directly. At that point removing or replacing it is a **breaking change for them**, not a refactor for you. `implementation` keeps it internal and preserves your right to swap it. In a published library the effect compounds: every `api` entry is a permanent compatibility promise and a potential version conflict in someone else's build, which is why the correct SDK default is `implementation` everywhere plus relocation for anything unavoidable.

- **12 · Why does an HTTP cache not solve what a GraphQL normalized cache solves?**
  An HTTP cache is keyed by URL and stores whole responses, so two queries that both contain user 42 store two independent copies. Mutating the user through one of them leaves the other stale, and no amount of cache-control headers fixes that, because the cache cannot see *inside* the payload. A normalized cache flattens responses into entities keyed by identity, stores each entity once, and rebuilds query results from those entities — so one update is reflected everywhere that entity appears. The costs are real: you must configure stable cache keys (default keys are field paths, which do not deduplicate), and eviction becomes an explicit concern rather than a header.

- **13 · Your release APK grew 3 MB after a dependency bump and nobody knows why. How do you find out?**
  Diff the resolved tree first — `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` before and after, or read the dependency-guard baseline diff if you have one, which is exactly the case it exists for. Use `dependencyInsight` to find *why* a version won and which module requested it. Then compare release APKs in APK Analyzer to see whether the growth is DEX, resources or native libraries — a transitive dependency dragging in native `.so` files for four ABIs is a classic 3 MB. Also diff the merged manifest, because the same bump may have added a permission or a component you did not intend to ship.

- **14 · How do you evaluate a library you have never used, in twenty minutes?**
  Six checks, in order. **Maintenance:** last release date, commit cadence, archived flag, number of people merging. **Stability:** does it publish semver and run a binary-compatibility check, or does every MINOR break? **Weight:** DEX delta in a release build after R8, plus what it drags in transitively. **Fit:** does it support Compose and, if relevant, KMP — or will it block those moves later? **Legal:** Apache-2.0/MIT/BSD are routine; GPL/AGPL in a closed-source app needs legal review before, not after. **Exit:** can I hide it behind an interface, and what breaks if it disappears? Then the tiebreak that resolves most cases: if AndroidX or the platform does this at all, use that unless it clearly loses.

- **15 · Why did core library desugaring make ThreeTenABP obsolete, and what is the general lesson?**
  ThreeTenABP existed to backport `java.time` to devices below API 26. Desugaring solved the same problem one layer down — D8 rewrites `java.time` references into a bundled implementation under the `j$.` namespace at build time — so the API works with no library, no initialisation call and no second `Instant` type in your imports. `JakeWharton/ThreeTenABP` is now archived, which is the correct outcome. The general lesson runs through this whole chapter: a large fraction of successful Android libraries exist to paper over a platform gap, and the platform eventually closes the gap. Accompanist made that lifecycle explicit as its stated goal. So the durable question about any dependency is not "is this good?" but "what platform gap is it filling, and what happens to me when that gap closes?"

---

## ✅ Best practices checklist

- 🔴 **Check AndroidX and the platform first.** If the platform solution exists and does not clearly lose, use it. It is free, versioned with the OS, and will outlive any third-party choice.
- 🔴 **Measure binary cost after R8, never from the JAR size.** Build a release APK with and without the dependency and compare DEX in APK Analyzer.
- 🔴 **Verify status before asserting it.** Archived is a checkable GitHub flag. Stetho, Flipper and ThreeTenABP are archived; treat "maintenance mode" claims about anything else as unverified until checked.
- 🔴 **Never ship debug tooling in release.** Chucker and LeakCanary go in `debugImplementation` with the no-op artifact in `releaseImplementation`. Verify by searching a **release** APK's DEX for their package names.
- 🔴 **Gate `HttpLoggingInterceptor` at `BODY` level to debug builds only** — it writes auth headers, tokens and PII to logcat, which other apps' log readers and bug reports can capture.
- 🔴 **Always `close()` an `ImageProxy`**, in a `finally`. One missed close stalls the whole CameraX analysis pipeline.
- 🔴 **Run background playback in a `MediaSessionService`** with `FOREGROUND_SERVICE_MEDIA_PLAYBACK` and `foregroundServiceType="mediaPlayback"`. Follow the documented release order: release the player, then the session.
- 🔴 **Use `implementation` by default; `api` only when the type is genuinely in your public API.** In a published library, every `api` entry is a permanent compatibility promise.
- 🔴 **Never trust the device clock** for trials, licensing or rate limits, and never use the wall clock to measure elapsed time — use `SystemClock.elapsedRealtime()` or a monotonic `TimeSource`.
- 🔴 **Legal-review any GPL/AGPL dependency** before it enters a closed-source app. Apache-2.0, MIT and BSD are the routine-safe cases; copyleft obligations are inherited transitively.
- 🔴 **No dynamic versions (`1.+`, `latest.release`) in a release build.** They make the build irreproducible and let anyone who can publish a higher version number into your APK.
- 🟠 **Wrap every non-trivial dependency behind an interface you own**, so replacing it is a module change rather than a rewrite. Apply the "can I delete this in a year?" test before adopting.
- 🟠 **Prefer `ActivityResultContracts.PickVisualMedia` over storage permissions.** It usually removes `READ_MEDIA_*` entirely — better UX, less data access, one less Play declaration.
- 🟠 **Audit for Accompanist on every Compose upgrade.** Most modules graduated or were removed, and a pinned Accompanist version pins your Compose version with it.
- 🟠 **Migrate KAPT to KSP wherever the processor supports it**, and audit every module — a single KAPT holdout keeps stub generation alive and erases most of the win.
- 🟠 **Run ktlint through Spotless** rather than an unofficial Gradle plugin, and make `.editorconfig` the single source of truth so the IDE, CLI and CI agree.
- 🟠 **Adopt detekt with a baseline**, gate new code, and track the baseline's size — a baseline that only grows means the tool has been neutralised.
- 🟠 **Check in a dependency-guard baseline** so transitive changes appear as reviewable PR diffs instead of mystery size regressions.
- 🟠 **Generate dependency verification metadata from a clean cache.** Trust-on-first-use pins whatever is present, including a compromise.
- 🟠 **Diff the merged manifest in CI on every dependency bump** — that is how a library silently adds a permission or a component.
- 🟠 **Treat build plugins as your highest-privilege dependencies.** They execute arbitrary code on machines holding signing keys and publishing tokens.
- 🟠 **Install `RxJavaPlugins.setErrorHandler` in any Rx codebase**, and migrate to coroutines leaf-first with `kotlinx-coroutines-rx3` rather than in a rewrite branch.
- 🟠 **Adopt Arrow only with whole-team buy-in**, and never expose Arrow types from a published SDK's public API.
- 🟠 **Write the stack down with reasons, enforce it with a version catalog and convention plugins, and re-review it annually.** A wiki page nobody enforces is not a stack.
- 🟠 **Record every dependency decision — including the ones you rejected.** Undocumented choices get re-litigated every year by people who cannot tell deliberate from accidental.

---

**Previous:** [← 20 · Firebase & Google Play Services](20-firebase-and-play-services.md) · **Index:** [README](README.md) · **Next:** [22 · Kotlin Multiplatform, Form Factors & On-Device AI →](22-kmp-and-beyond.md)
