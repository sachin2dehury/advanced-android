# 21 · The Library Ecosystem

> A library is code that somebody else wrote and that your app will carry. It is one line to add. The real price comes later: when it stops being maintained, when it changes, or when you want it out again. This chapter is about seeing that price before you pay it.

You need to have built an app with a few dependencies, and to know what Gradle, R8 and the manifest are ([16](16-gradle-build-r8-delivery.md), [06](06-app-components-manifest-resources.md)). For each library here, the chapter on its subject teaches how to *use* it. This one is about choosing: what job it does, what else could do that job, and what it costs to bring in and to take out.

1. **Start here:** [one library, from idea to removal](#-beginner-mental-model--60-second-intuition), then [How to evaluate a library](#how-to-evaluate-a-library).
2. **Which one for which job:** [Decision tables](#category-decision-tables) · [Starter stacks](#starter-stacks)
3. **Closer looks:** [Camera](#camerax) · [Audio and video](#media3--exoplayer) · [GraphQL](#apollo-graphql) · [Network debugging](#chucker--network-debugging) · [Logging and leaks](#timber--leakcanary) · [Animation](#lottie) · [Typed errors](#arrow) · [Dates](#date--time-libraries) · [Photo picker, charts and more](#ui--misc-libraries)
4. **Libraries you are more likely to remove:** [Stetho](#stetho) · [Accompanist](#accompanist) · [RxJava](#rxjava--rxandroid)
5. **Keeping it healthy:** [Tools for the build](#build--quality-tooling-as-dependencies) · [Supply chain](#supply-chain-hygiene) · [Exercises](#exercises)

For looking things up: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1 and the decision tables. Open a closer look when you are about to add or remove that library.

Versions and maintenance were checked in December 2026, on Maven and in the projects' repositories. The sizes and lists called *measured* come from a small Compose app built with Android Gradle Plugin 9.5.3. Snippets marked **compiled** were built against the versions named beside them; nothing in this chapter was run on a device. A library's status is the part that ages fastest, so check it again before you decide. The symbols (✅, 🟠, 🔴 and so on) are explained in the [README](README.md).

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The job: show a cover from the internet

You are building a list of books, and each row needs its cover picture, which lives at a web address. You can write that yourself:

```kotlin
@Composable
fun Cover(url: String) {
    var bitmap by remember { mutableStateOf<Bitmap?>(null) }
    LaunchedEffect(url) {
        bitmap = withContext(Dispatchers.IO) {
            URL(url).openStream().use(BitmapFactory::decodeStream)
        }
    }
    bitmap?.let { Image(it.asImageBitmap(), contentDescription = null) }
}
```

Ten lines, no dependency, and it shows the cover. Now use the app:

- Scroll down and back up. The covers disappear and are downloaded again, because `remember` forgot them when the row left the screen.
- One publisher delivers covers of 3000 × 4000 pixels. In memory a pixel takes 4 bytes, so one cover takes 3000 × 4000 × 4 = 48,000,000 bytes, about 46 MB, for a picture the size of a stamp. A few rows later the app runs out of memory.
- Go through a tunnel. `openStream` throws an exception, nobody catches it, and the app crashes.

Each can be fixed: a memory cache, a disk cache, decoding at a smaller size, error handling, stopping a download when the row is gone, not downloading the same picture twice at once. After two weeks you have a small image library with one user and no tests.

That is when somebody else's is worth having.

### Step 1: what exists, and is it alive?

Write the job in one sentence *before* you look: "Load pictures from the web into Compose, with caching and at the right size." Then compare the realistic choices, not all of them:

| | Coil 3 | Glide 5 | Picasso | Write it |
|---|---|---|---|---|
| Made for Compose | Yes | Views first, Compose as an addition | No | — |
| Last release (Dec 2026) | 3.7.0, December 2026 | 5.0.10, November 2026 | 2.8, August 2020 | — |
| What the project says | Active | Active | "This library is deprecated" | — |
| Good reason to choose it | A new Compose app | A large app with Views and GIFs that already has it | None today | One picture in the whole app |

Picasso drops out at once. For a Compose app Coil fits best. Had the app been full of XML screens using Glide, the answer would be "keep Glide". The best library is often the one you already have.

### Step 2: what comes along with it?

You add two lines, one for Coil and one for its network part:

```kotlin
implementation("io.coil-kt.coil3:coil-compose:3.7.0")
implementation("io.coil-kt.coil3:coil-network-okhttp:3.7.0")
```

But those libraries use others, which use others. These indirect ones are called **transitive dependencies**. I built the app with and without the two lines:

| | Without | With Coil |
|---|---:|---:|
| Libraries on the app's release classpath | 64 | 91 |
| Release APK after shrinking | 897,651 bytes | 1,121,328 bytes |
| Permissions in the final manifest | internet | internet |

Two lines brought **27** new libraries and about 218 KB, a quarter more on a tiny app and hardly visible in a large one. Five libraries that were already there were moved to newer versions, among them coroutines, from 1.9.0 to 1.10.2. When two parts of an app ask for different versions, Gradle takes the **highest**, for everybody. That is normally fine. It is also how adding a picture library can change how your coroutines behave.

The size was measured after **R8** had removed unused code. The files Coil brought were 2.1 MB before that. Judging a library by its download size would have been wrong by a factor of ten.

### Step 3: let it in through one door

If forty screens import `coil3.compose.AsyncImage`, then replacing Coil one day means changing forty files. So write one composable of your own and let only that file know about Coil:

```kotlin
// :core:designsystem, the only module that depends on Coil
@Composable
fun Cover(url: String, modifier: Modifier = Modifier) {
    AsyncImage(
        model = url,
        contentDescription = null,          // the title next to it says the same
        modifier = modifier.size(80.dp),
        contentScale = ContentScale.Crop,
    )
}
```

The screens call `Cover(url)`, exactly as they called your own version. Coil knows the size is 80 dp and decodes the big picture small. It remembers pictures, cancels when a row leaves, and does not crash in the tunnel.

This wrapper is worth its few lines because covers are used everywhere. Wrapping *everything* would be silly. Nobody hides coroutines behind an interface.

### Step 4: how would it leave?

Suppose Coil is abandoned in 2030. What would you have to undo?

1. Change the body of `Cover`. One file.
2. Remove two lines from the build file, and the 27 libraries leave with them, unless something else uses them.
3. Look for what was set up elsewhere: an `ImageLoader` in the `Application` class, rules for R8, the cache folder on the user's phone (which you should delete once).
4. Build a release and check that the size went down. If not, something still holds on.

An hour or two. If the answer had been "two months", you would want to know that *before* step 2.

### The four questions

That was the whole method, and the rest of the chapter applies it:

1. **What is the job,** in one sentence, and does Android or AndroidX (Google's own libraries) already do it?
2. **What are the two or three real choices,** and is each one alive?
3. **What comes in with it:** other libraries, size, permissions, code that runs when the app starts?
4. **What would it take to remove it?**

### What arrives with well-known libraries

To make question 3 concrete, I added each library in turn to the same Compose app and listed what came along. *Measured* with Gradle in December 2026. "KB" is the size of the downloaded files, before R8; as you saw, much less may reach the app. It is useful for spotting the big ones, not as the cost.

| Library | New modules | KB | Added to your manifest |
|---|---:|---:|---|
| Timber 5.0.1 | 1 | 31 | — |
| kotlinx-datetime 0.9.1 | 1 | 836 | — |
| Accompanist Permissions 0.37.3 | 1 | 2,539 | — |
| OkHttp 5.5.1 | 2 | 1,310 | Internet permission, a start-up initializer |
| ConstraintLayout Compose 1.1.1 | 2 | 2,092 | — |
| RxJava 3.1.12 + RxAndroid 3.0.2 | 3 | 2,623 | — |
| Chucker 4.4.0, the empty release version | 3 | 1,206 | What OkHttp adds |
| Arrow Core 2.4.0 | 5 | 825 | — |
| Apollo 5.2.0 | 8 | 2,026 | What OkHttp adds |
| Apollo + SQLite cache 1.0.9 | 15 | 2,938 | The same, and an initializer of its own |
| Media3 1.11.2 (player, HLS, session) | 14 | 7,806 | Network-state and wake-lock permissions, one activity |
| Vico 3.4.0 (charts) | 15 | 1,163 | — |
| Glide 5.0.10 | 16 | 1,646 | — |
| LeakCanary 2.14 | 17 | 2,102 | Storage and notification permissions, three activities, a receiver, three providers |
| Lottie Compose 6.7.1 | 18 | 2,425 | — (but it brings AppCompat) |
| CameraX 1.7.0 (three modules) | 27 | 8,255 | A service entry; native `.so` files |
| Coil 3.7.0 with OkHttp | 27 | 2,161 | — |
| Chucker 4.4.0, the debug version | 45 | about 10,000 | Notification permission, two activities, services, a receiver, a provider |

Two rows teach the most. LeakCanary and Chucker are debugging tools, and they add permissions, screens and code that runs at start-up. In a debug build that is fine. In a release it would be an accident. This is why their dependencies are declared with `debugImplementation`.

And look at how little the first column has to do with the second. "Only one module" says nothing about size. Measure.

---

## How to evaluate a library

### 1 · In one line

The same four questions as in the opening, asked in more detail and in a fixed order. When the answers are equal, take what Android or AndroidX already offers.

### 2 · The problem it solves

In 2015 a well-built Android app used a library to connect buttons to code (ButterKnife), one to pass messages between screens (Otto), one for the action bar and one for images. Each saved real work. By 2022 each had been given up by its authors or replaced by the platform, and teams spent months taking them out.

The 2013–2016 Android stack was assembled from ActionBarSherlock, Volley, Otto, EventBus, RoboGuice, ButterKnife, Dagger 1, Picasso, IcePick and `android-async-http`. Every one of those is now archived, replaced, or absorbed into the platform. The migrations were not mechanical: ButterKnife's generated `R2` constants leaked into annotations, Otto's global bus hid lifecycle bugs, RoboGuice's runtime reflection broke under R8.

There was also a hard limit: one **dex file**, the file with the app's compiled code, can refer to at most 65,536 methods. One convenience library could push an app over it and break the build. Later Android versions allow several dex files (**multidex**), which removed the error but not the size.

And an app cannot be repaired the way a server can. A server gets a fixed library this afternoon. An app carries its libraries inside the APK on every phone, so a security hole in a JSON parser (published with a **CVE** number, its entry in the public list of such holes) means a new release, days of rollout, and some users who never update.

### 3 · Example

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
| Maintenance & bus factor | Active, 3.7.0 in December 2026; more than one maintainer, but driven by a small core | ✅ / 🟠 wrap it |
| API stability | Coil 3 is a deliberate breaking rewrite: coordinates moved `io.coil-kt` → `io.coil-kt.coil3`, package `coil` → `coil3`, `coil-base` → `coil-core`. A written upgrade guide exists and Coil 2 and 3 can coexist because the coordinates differ | ✅ with a real migration cost from Coil 2 |
| Binary weight | Modular: `coil-core`, `coil-compose`, plus opt-in `coil-svg`, `coil-gif`, `coil-video` decoders. You pay only for what you add | ✅ |
| Transitive weight | **Coil 3 core has no network dependency.** You explicitly add `coil-network-okhttp` or a Ktor artifact — or neither, if you only load local images | ✅ notably better than Coil 2 |
| R8 friendliness | Kotlin/Multiplatform artifact; first-party fetchers and decoders are registered via a **`ServiceLoader`**, which is exactly the mechanism R8 needs help with. Disable with `ImageLoader.Builder.serviceLoaderEnabled(false)` and register manually if you want tighter shrinking | 🟠 know the mechanism |
| Compose support | `AsyncImage`, `SubcomposeAsyncImage`, `rememberAsyncImagePainter`; restartable/skippable in 3.x; `AsyncImagePainter.state` is a `StateFlow`, observed with `collectAsState()` | ✅ |
| KMP support (Kotlin Multiplatform: the same Kotlin compiled for iPhone and others, [22](22-kmp-and-beyond.md)) | Android, JVM, iOS, macOS, JS and WASM; Skiko/Skia rendering off-Android. `coil-svg` is multiplatform, `coil-gif` and `coil-video` remain Android-only | ✅ |
| Licence | Apache 2.0 | ✅ |
| Deletable? | Only if feature modules never import `coil3.*` | 🟠 wrap in a design-system `AppImage` |

**Decision:** adopt, but expose it through one design-system composable so `coil3.*` never appears in a feature module. Note two behaviour changes 3.x made deliberately: **HTTP cache-control headers are no longer honoured by default**, and `rememberAsyncImagePainter` no longer waits for the first draw to learn the size. It decodes the picture at its original size unless you pass one. `AsyncImage` still uses the size of its layout, so prefer it.

### 4 · Why it was designed this way

You trade speed now for work later, and the later part is invisible on the day you decide. That is the reason for a list of questions and not a feeling. At adoption time a library is one line and a demo that works. The cost arrives when `targetSdk` changes, when Kotlin's compiler changes, when R8 gets more aggressive, when a maintainer stops answering, or when the security team asks which of your 340 transitive artifacts contain a known CVE.

AndroidX exists as the answer to the same constraint from Google's side: the platform ships once a year but apps ship weekly, so behaviour that must evolve fast was pulled *out* of the framework and into versioned libraries the app controls. That is exactly why "prefer AndroidX" is a defensible default rather than corporate loyalty — AndroidX is the code Google has committed to keeping compatible with the next `targetSdk`, and it is tested against the platform before the platform ships.

### 5 · 🏗️ How it works internally

What actually happens between typing a coordinate and shipping it:

1. **Resolution.** Gradle fetches the module's Gradle Module Metadata (or POM) and selects a *variant* for your configuration — for an app that is usually `releaseRuntimeElements`. Variant selection is why a library can ship different bytecode to JVM, Android and `commonMain` consumers.
2. **Conflict resolution.** When two paths in the graph demand different versions, Gradle picks **the highest**, not the nearest. A 30 KB analytics helper that declares `okhttp:4.9.0` cannot downgrade you, but one declaring `okhttp:5.x` silently upgrades the HTTP stack for the entire app.
3. **AAR unpacking.** An `.aar` contributes far more than `classes.jar`: `res/` (merged into your resource table, so ID collisions and theme attribute clashes are possible), `AndroidManifest.xml`, `proguard.txt` (consumer keep rules), `jni/<abi>/*.so`, and `assets/`.
4. **Manifest merger.** The library's manifest entries are merged into yours. This is how a "logging library" ends up owning a `<provider>` that runs before `Application.onCreate()` — `androidx.startup`'s `InitializationProvider` is the well-behaved version of this pattern, and many libraries ship their own. `tools:node="remove"` is the escape hatch.
5. **Conversion to dex.** D8 rewrites newer Java features for older phones (**desugaring**) and converts everything to Android's own format. Native `.so` files must be **16 KB aligned** to run properly on phones whose memory pages are 16 KB ([29](29-ndk-jni-native-and-16kb-pages.md)).
6. **Shrink.** R8 runs with your rules *unioned with every consumer `proguard.txt` in the graph*. One transitive `-keep class com.vendor.** { *; }` disables shrinking, inlining and renaming for that whole package — invisible unless you read the merged configuration.
7. **Runtime.** Their code is now your process. If it blocks the main thread, your app freezes. If it crashes, the crash is counted against you in the Play Console.

| Question | What to inspect | Good signal | Red flag |
|---|---|---|---|
| Maintained? | Release cadence relative to Kotlin/AGP/`targetSdk` bumps | A release within weeks of a major baseline change | Nothing released since the last big Kotlin or `targetSdk` change, although the library depends on them |
| Issue tracker healthy? | Regression handling, not raw open count | Maintainers triage crashes and document workarounds | Crash/build issues sitting unanswered for a year |
| Bus factor (how many people could leave before it stops) | Number of people who can merge and release | Org-backed, or several active maintainers | One personal account holding release keys |
| API stability | SemVer discipline, deprecation windows, migration guides | Breaking changes land in majors with a written migration | Silent behaviour changes in patch releases |
| Binary size & method count | APK Analyzer DEX view, `.so` presence | Small pure-Kotlin/JVM artifact, optional feature modules | Monolithic artifact, native engines you never call |
| Transitive weight | `dependencyInsight` on the runtime classpath | Few, current, widely shared transitives | Drags in old Guava, old OkHttp, a second JSON parser |
| R8 friendliness | Consumer `proguard.txt`, reflection, `ServiceLoader` | Codegen instead of reflection; narrow, commented keep rules | Broad `-keep class **`, string-based class lookup |
| Compose support | First-party composables and state model | Lifecycle-aware, state-hoisting-friendly APIs | Requires a retained Fragment or a static global View |
| KMP support | Published targets for shared code, which lives in a folder called `commonMain` | Documented target matrix incl. iOS/JVM | JVM-only in a codebase moving logic to `commonMain` |
| Testability | Fakes, injectable clocks, no hidden threads | Ships a fake/test artifact | Static singletons, private executors, `Log` side effects |
| Licence | POM + repository licence file | Apache 2.0, MIT, BSD | GPL/AGPL in an app runtime |
| Supply chain | Publication route and reproducibility | Maven Central, stable coordinates, signed | JitPack commit hashes, unpinned VCS dependencies |
| Deletable? | Where its types appear in your code | Behind one adapter with tests | Its types in 40 feature modules' public signatures |

A **licence** says what you may do with the code. A **copyleft** licence asks you to publish your own code under the same terms if you distribute it together.

| Licence | Tag | App guidance | Why |
|---|---:|---|---|
| Apache 2.0 | ✅ | Default-fine | Permissive with an explicit patent grant; the AndroidX/Google norm |
| MIT / BSD | ✅ | Usually fine | Permissive, attribution-only obligations |
| MPL 2.0 / LGPL | 🟠 | Ask legal before merging | File- or library-level copyleft; static linking on Android complicates LGPL in particular |
| GPL / AGPL | 🔴 | Usually a no-go in a closed-source app runtime | Copyleft can require distributing your app's source; AGPL extends that to network use |

> 🟡 Licence identification from a POM is a starting point, not a legal opinion. Dual-licensed and relicensed artifacts exist; route anything non-permissive to whoever owns that risk.

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Gradle picks the **highest** version, not the nearest | A trivial dependency can upgrade OkHttp, Kotlin stdlib or Guava for the whole app. Check with `dependencyInsight` before, not after, a crash. |
| Consumer keep rules are invisible | A transitive `proguard.txt` with a broad `-keep` silently un-shrinks a package. `analyzeReleaseR8Config` (AGP 9.3) reports what each rule holds back, and a release build writes all rules together to `app/build/outputs/mapping/release/configuration.txt`. |
| Manifest merger injects components | Providers, services, permissions and `<queries>` arrive with the AAR. A startup provider runs before your `Application.onCreate()` and is charged to your cold start. |
| `api` vs `implementation` in your own modules | `api` re-exports the dependency onto every consumer's compile classpath, turning an internal choice into a module contract. |
| JitPack / VCS coordinates are not reproducible | A tag can be moved; the artifact can be rebuilt with a different toolchain. Prefer Maven Central coordinates. |
| Native `.so` and 16 KB pages | On a phone with 16 KB memory pages, a library with 4 KB alignment runs only in a compatibility mode with a warning, or does not load at all. Your own build settings cannot repair a ready-made `.so`; you need a new version of the library. |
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
| It owns persistence, schema, navigation or the DI graph | 🟠 Treat as a platform decision | Requires a named owner, a migration plan and an **ADR** (architecture decision record: a page that says what was chosen, why, and what else was considered) |
| Single maintainer, no release in 18 months, and it is on your startup path | 🔴 Reject or fork deliberately | Platform API, or a maintained alternative |

### 10 · 🔍 How to observe it

| Question | Command / tool |
|---|---|
| What is actually on the runtime classpath? | `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` |
| Who dragged in this version? | `./gradlew :app:dependencyInsight --dependency okhttp --configuration releaseRuntimeClasspath` |
| What is in the shipped artifact? | Android Studio **APK Analyzer** — DEX method counts per package, `lib/`, `res/`, `assets/` |
| What keep rules am I really running? | `app/build/outputs/mapping/release/configuration.txt` after a release build; `./gradlew :app:analyzeReleaseR8Config` (AGP 9.3+) for a report on their effect |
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

Most choices have been made many times before. These tables give the usual answer for each job, so that you spend your time on the few where your app is different.

### 1 · In one line

For each common job: the usual choice, the serious alternatives, and what would make you pick one of them.

### 2 · The problem it solves

Three developers each need to read JSON. Each picks the library they know. A year later the app has Gson in one module, Moshi in another and kotlinx.serialization in a third — three JSON parsers, three sets of keep rules, three failure modes, and DTOs that cannot be shared across module boundaries.

It is worse than waste. Serializers disagree about Kotlin nullability and default values, so the same JSON deserialises into different objects depending on which module parsed it. Two image loaders means two bitmap caches competing for the same heap. Two DI mechanisms means the composition root is no longer a single reviewable place.

### 3 · Example

```kotlin
// build-logic/convention/src/main/kotlin/AndroidFeatureConventionPlugin.kt
// One plugin id per module archetype. The default stack is applied, not copy-pasted.
class AndroidFeatureConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        pluginManager.apply("com.android.library")               // AGP 9 compiles Kotlin itself
        pluginManager.apply("org.jetbrains.kotlin.plugin.compose")
        pluginManager.apply("com.google.devtools.ksp")
        pluginManager.apply("com.google.dagger.hilt.android")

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
| kotlin-inject · Metro | 🟠 | KMP shared code wanting errors at compile time | Smaller communities; Metro is a compiler plugin and must match your Kotlin version | kotlin-inject 0.9.0 is from January 2026. Metro released 1.6.1 in December 2026 and moves quickly. |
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
| Glide | ✅ | Mature View pipeline, reuses bitmap memory, GIF/video frames | Code generation (KSP) for its extra features, larger API | Default for large apps built on Views. |
| Picasso | 🔴 | Small, simple, historically important | Its README says it is deprecated and that no more releases will come | Move to Coil or Glide when you touch image code. |
| Fresco | 🔵 | Ashmem-era memory model, sophisticated pipeline | Heavy, niche, `DraweeView`-shaped | Only if you already depend on its specific pipeline. |

**Persistence** → deep dive: [11 · Data & Persistence](11-data-and-persistence.md)

| Option | Tag | Strength | Weakness | Verdict |
|---|---:|---|---|---|
| Room | ✅ | AndroidX SQLite layer, compile-time verified SQL, Flow invalidation, migrations | Schema discipline is mandatory | Default relational store. New code takes Room 3 (`androidx.room3`, 3.0.3); most existing apps still use Room 2 (`androidx.room`), and moving is a migration. |
| DataStore | ✅ | Coroutine-first; Preferences and typed Proto flavours | Not a database — no queries, no partial writes | Default for settings and small app state; the replacement for `SharedPreferences`. |
| SQLDelight | 🟠 | SQL-first, typed queries generated from `.sq` files, strong KMP story | You own more of the schema and query surface | Strong choice for shared KMP persistence. |
| Realm / Atlas Device SDK | 🔴 | Object database with live objects; once known for easy sync | MongoDB deprecated the SDKs and the sync service in September 2024. A community branch without sync remains | Do not start with it. Existing apps need a plan to leave. |

**Navigation** → deep dive: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md)

| Option | Tag | Strength | Weakness | Verdict |
|---|---:|---|---|---|
| Navigation 3 | ✅ | Back stack as owned state, Compose-native, adaptive-friendly | Younger ecosystem of third-party helpers | Default for new Compose apps on this guide's baseline. |
| Navigation 2 | 🔵 | Mature, ubiquitous in samples and existing apps | Graph-owned back stack fights Compose state | Maintain existing apps; migrate deliberately, not opportunistically. |
| Voyager | 🔵 | Simple, multiplatform-friendly screen model | Last stable release (1.0.1) in December 2024; only pre-releases since, the newest in June 2026 | Compare Navigation 3 and Decompose first. |
| Decompose | 🟠 | Strong KMP component/navigation architecture; 3.7.0 in December 2026 | A genuinely different mental model | Useful when shared UI *and* navigation are the point. |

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
| KSP (KSP2) | ✅ | Kotlin symbol processing | Default. Its predecessor KAPT first has to write Java versions of your Kotlin files, which costs time. |
| ktlint | ✅ | Formatter + style linter, `.editorconfig`-driven | Adopt with autocorrect on; it ends formatting review comments. |
| Spotless | ✅ | Multi-language format orchestration | The usual way to run ktlint and friends from Gradle uniformly. |
| detekt | 🟠 | Static analysis for code smells | Valuable when the rule set encodes *your* standards; noise when copied wholesale. |
| dependency-analysis | ✅ | Declared-but-unused / used-but-undeclared | Run in CI for any modularised app. |
| dependency-guard | ✅ | Classpath baseline diff | The cheapest supply-chain control that exists. |
| Konsist | 🟠 | Architecture assertions as unit tests (1.0 was in beta in December 2026) | Good for module/package/naming rules once they are stable. |

### 4 · Why it was designed this way

A table with a tag beats a paragraph of advice because it forces three things a decision record needs and prose usually omits: a **default**, a **named alternative**, and an **explicit cost**. "Retrofit is great" ages badly; "✅ Retrofit is the default for REST; 🟠 use Ktor Client when networking lives in `commonMain`" is falsifiable and tells a reviewer what evidence would change the answer.

The tags matter more than the rows. `✅`, `🔵` and `🟠` encode *why* something is or is not a default: canonical, historical, or genuinely situational. A reader can disagree with a row and still use the tag vocabulary.

### 5 · 🏗️ How it works internally

A "default" that lives only in a wiki is a suggestion. A default that lives in the build is a constraint. The mechanics:

1. **`gradle/libs.versions.toml`** — the version catalog is parsed by Gradle at settings time and generates a typesafe `libs` accessor. Coordinates exist in exactly one place; a bump is one reviewable diff.
2. **A convention plugin** in `build-logic` (a composite build) applies the default stack to every module of a given type. A feature module gets Compose + Hilt + coroutines by applying one plugin id, not by copying 40 lines.
3. **BOMs / platforms** — `platform(libs.compose.bom)` constrains a whole artifact family to a mutually tested set, so you cannot accidentally mix `compose-ui:1.9.x` with `compose-material3:1.5.x`.
4. **`dependency-guard`** writes a baseline file of the fully resolved runtime classpath. Any PR that changes it — including a *transitive* change nobody typed — fails until the baseline is regenerated and reviewed.
5. **`dependency-analysis`** reports declared-but-unused and used-but-undeclared dependencies, which is how you find the module that compiles only because a transitive leaked onto its classpath.
6. **Konsist / lint** can assert import rules — for example, that `coil3.*` appears only inside `:core:designsystem`.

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

## Starter stacks

The same method applied to whole projects. A new app, an old app, a shared Kotlin project and a library for others each need a different set.

### 1 · In one line

A list of the usual answers for a whole project, decided once and written down, with the reasons.

### 2 · The problem it solves

Two failure modes bracket every new project. The first is **analysis paralysis**: three days comparing DI frameworks before writing a screen. The second, worse one is **accretion**: every engineer picks their own favourite, and eighteen months later the app has two HTTP clients, three JSON parsers, two image loaders and two async models — none of which can be removed because each has one caller.

A written stack fixes both. It gives day-one velocity, and it makes "why are we adding a second one of these?" a question with a documented answer.

### 3 · Example

```toml
# gradle/libs.versions.toml — the stack's single declaration point.
# Shortened: every name used in a bundle or a version.ref must also be declared, or Gradle stops.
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
| Local DB | Room 3 | ✅ | Compile-time-verified SQL, KMP-capable |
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
| Accompanist | Audit and remove — most modules graduated or were removed | 🔵 | Old modules were built against an old Compose and can break when Compose moves on |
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
| DI | Koin, kotlin-inject or Metro, or passing dependencies by hand | 🟠 | Hilt/Dagger are JVM/Android-only; manual DI in common code is very defensible |
| Async | Coroutines + `Flow` | ✅ | Fully multiplatform |
| Persistence | Room 3 or SQLDelight | 🟠 | Verify current KMP target coverage for your platform set |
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

### 4 · Why it was designed this way

Three principles produce every recommendation above.

1. **Prefer the platform/AndroidX solution unless it clearly loses.** It is free, tested against each new Android version, documented, and will probably outlive your third-party choice.
2. **Optimise for deletability.** Every dependency should sit behind an interface you own, so replacing it is a module change, not a rewrite. The stack is a starting point, not a marriage.
3. **Match the stack to the constraint that actually binds.** Greenfield is bound by velocity, legacy by risk of regression, KMP by what compiles on every target, and an SDK by what you force on consumers. The same "best library" answer is wrong in at least two of those four contexts.

The fourth stack is the one teams get wrong most often: **an SDK's dependency choices are its consumers' problems**. Every dependency an SDK exposes is a potential version conflict in someone else's app, which is why the correct SDK stack is as small as possible, with anything unavoidable hidden or relocated.

### 5 · 🏗️ How it works internally

A stack is only a stack if it is *mechanically* enforced, otherwise it is a wiki page nobody reads. The enforcement mechanisms are:

- **Version catalog** (`gradle/libs.versions.toml`) — the single declaration point. A dependency not in the catalog is a visible exception.
- **Convention plugins** in `build-logic/` — one `id("myapp.android.feature")` applies the Compose setup, the DI plugin, the test dependencies and the compiler options. New modules inherit the stack instead of copying a build file.
- **dependency-guard** — the resolved tree becomes a reviewable baseline, so a second HTTP client cannot arrive quietly.
- **A `DEPENDENCIES.md` (or ADR) with the *reasons*** — because six months later nobody remembers whether Retrofit was chosen deliberately or by accident, and the reason is what tells you when the choice expires.

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Treating the stack as permanent | It is a default with an expiry date. Re-review annually; Nav3, KSP2 and Coil 3 all changed the right answer within a couple of years. |
| Copying a stack without the constraints | The greenfield stack applied to a legacy app produces a stalled migration; the app stack applied to an SDK produces angry consumers. |
| No enforcement mechanism | A wiki page is not a stack. Version catalog + convention plugins + dependency-guard are. |
| Convention plugins that over-apply | If every module gets Compose and Room, pure-Kotlin domain modules pay Android build cost for nothing. |
| Chucker/LeakCanary in release | Ships an interceptor holding request/response bodies, or a heap-dumping analyser, to users. Always `debugImplementation`. Chucker also needs its no-op artifact for the release, because your code names its classes; LeakCanary needs nothing there. |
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
| Is anything JVM-only in `commonMain`? | Run `compileCommonMainKotlinMetadata` and compile the iPhone target. An Android build alone accepts Java in common code ([22](22-kmp-and-beyond.md)) |
| Is a category now covered by AndroidX? | Re-read the AndroidX release notes each quarter — <https://developer.android.com/jetpack/androidx/versions/all-channel> |

### 11 · 📚 References

- AndroidX release notes (all channels) — <https://developer.android.com/jetpack/androidx/versions/all-channel>
- Add build dependencies — <https://developer.android.com/build/dependencies>
- Gradle platforms and BOMs — <https://docs.gradle.org/current/userguide/platforms.html>
- DI choices → [10 · Dependency Injection](10-dependency-injection.md) · Networking → [12 · Networking, Serialization & Images](12-networking-serialization-images.md)
- Build logic and convention plugins → [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)
- KMP → [22 · Kotlin Multiplatform, Form Factors & On-Device AI](22-kmp-and-beyond.md) · SDK publishing → [24 · Library Design & Publishing](24-library-design-and-publishing.md)

---

## CameraX

The first closer look is at a job where writing it yourself is almost never right.

### 1 · In one line

✅ **The job:** show the camera's picture inside your own screen, take photos or video, or read each frame, on phones you have never seen. CameraX is AndroidX's answer.

> 🎨 **Full hardware & graphics pipeline deep dive:** This section evaluates CameraX from an ecosystem and API-selection lens. For the complete end-to-end engineering deep dive — covering CameraX `PreviewView` (`PERFORMANCE` vs `COMPATIBLE`) and Compose `CameraXViewfinder`, live GPU **AGSL `RuntimeShader` / `RenderEffect`** overlays, custom `Canvas` graphics, plus **Bluetooth Low Energy (BLE GATT)** and **NFC** hardware state machines — see [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md).

### 2 · The problem it solves

First ask whether you need a camera *in* your app. For one profile photo you do not:

| What you need | Choose |
|---|---|
| Any picture the user already has | The photo picker ([below](#ui--misc-libraries)); no camera, no permission |
| One new photo, no special screen | `ActivityResultContracts.TakePicture()`, which opens the phone's camera app |
| Your own preview, a scanner, a live filter | CameraX |
| Full manual control for a camera app | Camera2, or CameraX with its Camera2 options (`camera2Interop { }`) |

Underneath CameraX lies **Camera2**, the system's own interface. It is powerful and close to the hardware: you open the device, list the surfaces that should receive pictures, negotiate a session, and send requests. The trouble is not the number of steps. It is that phones differ. Their makers support different combinations of picture sizes, report the sensor's rotation differently, and sometimes deliver a black picture where an error should be. Before CameraX, serious camera apps kept a list of exceptions per phone model.

Android has a word for how much a phone's camera can do, its **hardware level**: `LEGACY` (an old camera behind the new interface), `LIMITED`, `FULL`, `LEVEL_3`, and `EXTERNAL` for cameras plugged in by USB. You can read it from `CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL`. It is a rough guide: for a single feature, ask for that capability. And what you put into a `CaptureRequest` is a wish. The `CaptureResult` that comes back says what the camera really did.

### 3 · Example

```kotlin
// A barcode scanner with preview and analysis. The close() at the end is the line that is
// most often forgotten; without it the scanner works once and then never again, silently.
class ScannerScreenController(
    private val context: Context,
    private val previewView: PreviewView,
    private val scanner: BarcodeScanner,
) {
    // Single-threaded: the analyzer must not run concurrently with itself.
    private val analysisExecutor = Executors.newSingleThreadExecutor()
    private var provider: ProcessCameraProvider? = null
    private var analysis: ImageAnalysis? = null
    private var preview: Preview? = null
    private var closed = false

    // imageProxy.image is marked experimental, so lint asks for this (androidx.annotation.OptIn).
    @OptIn(ExperimentalGetImage::class)
    fun start(owner: LifecycleOwner) {
        val providerFuture = ProcessCameraProvider.getInstance(context)
        providerFuture.addListener({
            if (closed) return@addListener        // the user left before the camera was ready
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
                    // Gives the buffer back. Without it no further frame reaches the analyzer.
                    .addOnCompleteListener { imageProxy.close() }
            }

            provider.unbindAll()
            provider.bindToLifecycle(
                owner,
                CameraSelector.DEFAULT_BACK_CAMERA,
                preview,
                analysis,
            )
            this.provider = provider
            this.preview = preview
            this.analysis = analysis
        }, ContextCompat.getMainExecutor(context))
    }

    /** Call once, when this controller is no longer needed. Make a new one to scan again. */
    fun close() {
        closed = true
        analysis?.clearAnalyzer()                         // no new frames for our code
        provider?.unbind(*listOfNotNull(preview, analysis).toTypedArray())
        analysisExecutor.shutdown()                       // only now may its thread end
    }

    private fun onBarcodes(barcodes: List<Barcode>) { /* … */ }
}
```

In Compose, the preview alone looks like this. Show it only after the user has granted `CAMERA`. **Compiled** with CameraX 1.7.0:

```kotlin
@Composable
fun CameraPreview(modifier: Modifier = Modifier) {
    val context = LocalContext.current
    val owner = LocalLifecycleOwner.current
    var surfaceRequest by remember { mutableStateOf<SurfaceRequest?>(null) }

    LaunchedEffect(owner) {
        val preview = Preview.Builder().build().apply {
            setSurfaceProvider { surfaceRequest = it }        // CameraX asks for somewhere to draw
        }
        val provider = ProcessCameraProvider.awaitInstance(context)
        provider.bindToLifecycle(owner, CameraSelector.DEFAULT_BACK_CAMERA, preview)
        try { awaitCancellation() } finally { provider.unbind(preview) }
    }

    surfaceRequest?.let { CameraXViewfinder(surfaceRequest = it, modifier = modifier) }
}
```

> ⚠️ In the scanner above, the `close()` lives in `addOnCompleteListener`, not after `scanner.process(...)`. ML Kit's `process()` is asynchronous; closing immediately after the call would release the buffer while the detector is still reading it.

### 4 · Why it was designed this way

Google cannot repair the camera software of phones already sold (each maker writes its own layer, the **HAL**, hardware abstraction layer). CameraX deals with it in two ways that an app cannot:

- **An automated device lab.** CameraX behaviour is validated across a large matrix of physical devices, and device-specific workarounds ship inside the library as *quirks* rather than in your codebase.
- **Inverting who configures the session.** By declaring **use cases** instead of surfaces, you tell CameraX your *intent*; CameraX then owns the mapping from intent to Camera2 surface configuration, resolution selection and repeating-request setup. That inversion is what makes a compatibility layer possible at all — you cannot normalise a session you did not build.

Lifecycle binding is the second inversion. Camera resources are exclusive and expensive, and the classic Camera2 bug is a mismatch between `onResume`/`onPause` and session open/close. `bindToLifecycle()` makes the `Lifecycle` the source of truth, so the camera is open exactly while the owner is `STARTED`.

### 5 · 🏗️ How it works internally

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
| `CameraXViewfinder` (`androidx.camera:camera-compose`) | ✅ | The preview for Compose, stable. Since 1.7 it also handles pinch-to-zoom and tap-to-focus. Use it in place of `PreviewView` in Compose screens. |

**Binding, end to end:**

1. `ProcessCameraProvider.getInstance(context)` initialises the process-level camera graph asynchronously (it returns a `ListenableFuture`).
2. Each use case is built with a `Builder` and carries a *config* — target rotation, target resolution or aspect ratio, output format, backpressure strategy.
3. `bindToLifecycle(owner, selector, vararg useCases)` resolves a camera, translates the use-case configs into Camera2 surface configurations, and **validates them against the device's supported stream-combination table for its hardware level**. It may settle for lower resolutions, or let `Preview` and `VideoCapture` share one stream, which costs battery and some delay. If nothing fits, binding fails with an exception.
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

Frames arrive in a small number of reusable buffers. Your analyzer borrows one, wrapped in an `ImageProxy`, and gives it back with `close()`. If it does not, there is soon no free buffer, and no new frame arrives.

#### From binding to closing, step by step

| Step | Lifecycle / Caller Trigger | `ProcessCameraProvider` & Camera2 Session State | Frames your analyzer may hold (one at a time) | Analyzer & `Preview` State | Failure Mode if Invariant Is Broken |
|---:|---|---|---|---|---|
| **1** | `bindToLifecycle(owner, BACK, preview, imageCapture, imageAnalysis)` while `owner` is `INITIALIZED` | Validates stream combination against hardware level (`LIMITED` / `FULL`); applies OEM quirks | Pool allocated; camera hardware remains **closed** until `ON_START` | `PreviewView` awaits `SurfaceRequest` | More streams than the camera can deliver, for example four on a `LEGACY` device, can throw `IllegalArgumentException` at bind time |
| **2** | `LifecycleOwner` enters `ON_START` | Opens `CameraDevice`; configures `CameraCaptureSession` with 3 output `Surface`s | none held | `Preview` streams, usually at about 30 frames a second | — |
| **3** | Frame `#101` arrives from camera sensor | HAL writes YUV planes into pooled `ImageReader` surface | `#101` is held as an `ImageProxy` | `analyzer.analyze(imageProxy)` runs on background `Executor`; Frame `#102` arrives and overwrites waiting slot | Doing YUV→Bitmap allocation on main thread causes UI jank |
| **4** | ML inference finishes and its completion listener calls `imageProxy.close()` (a `finally` if your analysis is synchronous) | `ImageReader` buffer returned to HAL queue | none held, so the newest waiting frame (`#102`) is delivered at once | Continuous real-time analysis with zero backlog | **Without `close()` the buffer never comes back**: the analyzer is not called again. In the blocking mode the preview freezes as well |
| **5** | User navigates away (`ON_STOP`) | Lifecycle observer automatically closes `CameraCaptureSession` and releases `CameraDevice` | Pool drained and released | Camera indicator light turns off immediately | Manual Camera2 code without lifecycle binding leaks the exclusive camera lock across apps |

**Backpressure is the part that bites.** `ImageAnalysis` has two operating modes:

| Strategy | Tag | Behaviour | Use when |
|---|---:|---|---|
| `STRATEGY_KEEP_ONLY_LATEST` (default, non-blocking) | ✅ | A one-deep buffer holds the newest frame; new frames **overwrite** it while you are busy. `setImageQueueDepth()` has no effect in this mode. | Real-time ML, barcode scanning, anything where the newest frame is the only interesting one |
| `STRATEGY_BLOCK_PRODUCER` (blocking) | 🟠 | Frames wait in a queue of `imageQueueDepth`. When it is full, **the whole camera** waits, so a `Preview` stalls too | You must process every frame and can absorb short jitter |

That last clause is the one people miss: blocking mode does not block only your analyzer, it blocks the camera device, and every other use case bound to it.

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| A missed `ImageProxy.close()` | No new frame reaches your analyzer. **No crash, no log**: the preview keeps moving and the scanner is dead (in the blocking mode the preview freezes too). Close in a `finally` or a completion listener, on every path including exceptions. |
| `STRATEGY_BLOCK_PRODUCER` blocks the camera device | Preview and capture stall, not just analysis. Only choose it when dropping a frame is genuinely unacceptable. |
| `setImageQueueDepth()` in non-blocking mode | Has no effect. The buffer is one deep and is overwritten. |
| Four use cases bound at once | `Preview + ImageCapture + ImageAnalysis + VideoCapture` asks more than many cameras can deliver at full resolution. CameraX may lower sizes or share one stream between preview and video, at a cost in battery and delay; where nothing fits, binding throws. Test it on cheap phones. |
| Rotation | Sensor orientation, display rotation and `targetRotation` are three different things. Use `imageProxy.imageInfo.rotationDegrees` as metadata; rotating pixels per frame is an allocation and CPU disaster. |
| Front camera mirroring | The preview is mirrored for the user; captured stills may not be. `ImageCapture.Metadata.isReversedHorizontal` controls the saved orientation. |
| The analysis executor | Supply a single-threaded executor and shut it down. One that is never shut down keeps its thread, and whatever that thread refers to, in memory. |
| Extensions availability | Bokeh/HDR/Night exist only where the OEM implements them, and enabling one can restrict which other use cases can bind. Query availability; never assume. |
| Opening the phone's camera app when your manifest declares `CAMERA` | If the manifest names the permission and the user has not granted it, `ACTION_IMAGE_CAPTURE` throws `SecurityException`. An app that never declares `CAMERA` does not need it for this. |
| Permission revoked mid-session | The user can revoke `CAMERA` from settings while your Activity is stopped. Re-check on every resume rather than caching the grant. |
| `PreviewView` mode is not free | `PERFORMANCE` prefers `SurfaceView`, which composites in a separate layer — cheaper, but historically awkward for rotation, animation and overlays. |
| Output to storage | Use `ImageCapture.OutputFileOptions` with a `MediaStore` `ContentValues` target. Scoped storage means raw file paths are not yours to assume. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "CameraX makes all devices behave the same." | It normalises *behaviour*, not *capability*. Stream-combination limits are hardware bandwidth and HAL constraints; no library invents ISP throughput. |
| "CameraX replaces Camera2." | CameraX is built **on** Camera2. For an option that CameraX does not offer, set the Camera2 key with `camera2Interop { }` on the `SessionConfig`, or later through `CameraControl` ([chapter 30](30-graphics-shaders-camera-and-connectivity.md)). The older `Camera2Interop.Extender` for a single use case is deprecated since CameraX 1.7. Try this before a full rewrite. |
| "`KEEP_ONLY_LATEST` means I can skip `close()`." | The strategy decides *which* frame you get, not whether the buffer is returned. Every `ImageProxy` must be closed either way. |
| "`PERFORMANCE` is strictly better than `COMPATIBLE`." | `PERFORMANCE` is cheaper but `SurfaceView`-based, so transforms, animated overlays and some screenshot paths are harder. `COMPATIBLE` (`TextureView`) trades power for flexibility. |
| "ML needs a `Bitmap`." | ML Kit accepts `YUV_420_888` via `InputImage.fromMediaImage()`. Converting YUV→RGB→`Bitmap` on every frame is the single most common cause of camera-screen jank. |
| "Higher target resolution means better analysis." | Analysis resolution is capped by the device and by the other bound use cases; requesting more usually costs frame rate for accuracy you do not gain. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ CameraX | ❌ Cost |
|---|---|---|
| Device compatibility | Quirk workarounds ship inside the library, validated on real hardware | Cannot exceed hardware stream-combination limits |
| API complexity | Four declarative use cases instead of session/surface negotiation | Less direct control; advanced control needs Camera2 options (`camera2Interop { }`) |
| Lifecycle correctness | `bindToLifecycle()` removes the classic open/close mismatch bugs | Custom lifecycles must call `unbindAll()` explicitly |
| Binary size | Extensions and video are separate modules, so you add only what you use | Non-zero, and you cannot drop `camera-camera2` — it is the backend |
| Memory / allocations | Frame buffers are pooled and reused | A retained `ImageProxy` stops the analysis; per-frame `Bitmap` conversion causes GC churn |
| ML integration | `ImageProxy` → `InputImage` is a first-class path for ML Kit and MediaPipe | Analyzer latency directly caps preview smoothness in blocking mode |
| Testing | `CameraInfo`/`CameraControl` are interfaces; `camera-testing` provides fakes | Real behaviour still requires physical low-end devices |

### 9 · 🎯 When to use / avoid

**Cost to adopt:** three or four modules (27 with everything they bring, *measured*), the `CAMERA` permission, and testing on real phones, including a cheap one. **Cost to remove:** small if one screen owns it. The preview, the analyzer and the permission request are all in that screen. It grows if `ImageProxy` travels into other layers, so convert to your own type at the edge.

| Need | Decision | Use instead |
|---|---|---|
| In-app viewfinder with custom UI | 🟢 CameraX | — |
| Barcode / OCR / pose analysis on live frames | 🟢 CameraX `ImageAnalysis` | — |
| One profile photo, no custom UX | 🔴 Don't build a camera | ✅ `ACTION_IMAGE_CAPTURE`, or the Photo Picker if existing media is acceptable |
| Selecting existing photos | 🔴 Don't build a camera | ✅ `ActivityResultContracts.PickVisualMedia` — usually removes storage permissions entirely |
| RAW (`DngCreator`), manual exposure/focus curves, per-frame `CaptureRequest` control | 🟠 CameraX + `camera2Interop { }`, or Camera2 | Camera2 directly when the whole app is capture-controls |
| Four simultaneous use cases on low-end hardware | 🔺 Do not count on it | Bind the minimum set and switch sets on demand |
| Screen recording or capture from another app | 🔴 Wrong API entirely | `MediaProjection` |

### 10 · 🔍 How to observe it

| Signal | How |
|---|---|
| Which cameras and capabilities exist on this device | `ProcessCameraProvider.getAvailableCameraInfos()`; `adb shell dumpsys media.camera` |
| Binding failures and quirk selection | Logcat with CameraX tags (`CameraX`, `Camera2CameraImpl`, `UseCaseAttachState`) |
| Analyzer latency and dropped frames | Perfetto / System Trace on your analysis executor thread; wrap the analyzer body in `androidx.tracing.trace("analyze")` |
| Scanner stopped working | Count `close()` calls against frames received; if they differ, that is the bug |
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

✅ **The job:** play audio or video that comes over a network, and keep playing when the screen is off. **ExoPlayer** is the player. It lives in the AndroidX library family **Media3**, together with the parts for lock-screen controls and editing.

> 🎬 **Full media playback & streaming architecture deep dive:** This section frames Media3 within the library ecosystem. For the complete end-to-end playback chapter — covering `MediaPlayer` vs `ExoPlayer` internals, `LoadControl` buffer watermarks, **Reels/TikTok vertical-feed `SimpleCache` preloading & player pooling**, `SurfaceView` vs `TextureView` compositor planes, `MediaSessionService`, `AudioFocus` state transitions, and **Widevine L1/L3 DRM** — go to [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md).

### 2 · The problem it solves

A podcast app plays an episode. The user locks the phone and walks into a lift. The sound should continue from what is already loaded, the lock screen should show a pause button, and when the network returns the player should catch up by itself.

| What you need | Choose |
|---|---|
| Streaming, a queue, background playback, protected content | Media3 ExoPlayer |
| A short click or beep | `SoundPool` |
| One local file, no controls, no background | Android's `MediaPlayer` is enough |
| A silent looping animation | Lottie or an animated vector; not a player |
| Cutting or converting video | Media3 Transformer |

`MediaPlayer` 🔵 is implemented in the platform, which means its bugs, its codec quirks and its buffering policy are frozen into the OS version on the user's device. An app could not fix a playback bug on Android 5 without waiting for Android 6 — and could not fix it for existing devices at all. It also exposed almost no seams: no way to see why a stall happened, no way to change buffering thresholds, no track-selection policy, little support for **adaptive streaming**, where the video exists in several qualities and the player changes between them as the network changes.

ExoPlayer won because it inverted that: it ships **inside the app**, so playback behaviour is versioned with your release. It decomposed playback into replaceable pieces — where bytes come from (`DataSource`), how they become a timeline (`MediaSource`), which tracks to play (`TrackSelector`), when there is enough buffered to start (`LoadControl`), how samples are decoded (`Renderer`) — and it emitted a rich event stream so you could actually measure rebuffering and startup latency in production.

Media3 is the consolidation: ExoPlayer, `MediaSession`, `MediaController`, UI and Transformer under `androidx.media3`, replacing the split between `com.google.android.exoplayer2` and the older `androidx.media`/`android.support.v4.media` session APIs. The migration is mostly package renames plus one real conceptual change — `MediaController` now implements the same `Player` interface as `ExoPlayer`, so UI code stops caring whether the player is in-process.

### 3 · Example

```kotlin
// Background audio playback: one service owns the player and the session.
// The OkHttp data source and DefaultLoadControl are marked unstable, hence the opt-in
// (androidx.annotation.OptIn). Needs the module media3-datasource-okhttp.
@OptIn(UnstableApi::class)
@AndroidEntryPoint
class PlaybackService : MediaSessionService() {

    @Inject lateinit var okHttpClient: OkHttpClient
    @Inject lateinit var analytics: Analytics            // your own class

    private var mediaSession: MediaSession? = null

    override fun onCreate() {
        super.onCreate()

        val player = ExoPlayer.Builder(this)
            // Pause for a phone call, and when the headphones are pulled out.
            // Neither is on by default.
            .setAudioAttributes(AudioAttributes.DEFAULT, /* handleAudioFocus = */ true)
            .setHandleAudioBecomingNoisy(true)
            .setWakeMode(C.WAKE_MODE_NETWORK)     // keep CPU and Wi-Fi awake while streaming
            // Route media over the app's OkHttp stack so timeouts and certificate pinning
            // are configured in one place. An interceptor that adds the user's token must
            // check the host first, or it also sends the token to the media CDN.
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

### 4 · Why it was designed this way

Two constraints shaped the architecture:

- **Streaming is a control problem, not a decode problem.** Decoding is `MediaCodec`'s job. Everything that determines whether playback feels good — how much to buffer, when to switch bitrate, which of six audio tracks to pick, what to do when one piece of the video fails to load — is policy. Policy has to be replaceable, so ExoPlayer made each policy an interface with a default implementation.
- **Playback outlives the UI.** Audio must keep playing when the Activity is gone, and it must be controllable from the lock screen, Bluetooth buttons, Assistant, Wear and Android Auto — none of which can touch your Activity. That forces a **service that owns the player** and an IPC-friendly control surface, which is exactly what `MediaSessionService` + `MediaSession` + `MediaController` are.

### 5 · 🏗️ How it works internally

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

#### One video through a tunnel, step by step

The buffer settings are those of the example above. The defaults in Media3 1.11 are different: start after 1,000 ms, resume after 2,000 ms, and keep 50,000 ms loaded.

| Step | Who | State | Loaded so far | Active Track & Codec Action | Why This Step Matters in Production |
|---:|---|---|---|---|---|
| **1** | UI (`applicationLooper`) calls `setMediaItem(MediaItem.fromUri(hlsUri))`, `prepare()` and `play()` | `STATE_IDLE` → **`STATE_BUFFERING`** | `0 ms` buffered (needs `bufferForPlaybackMs = 2,500 ms` to start) | `HlsMediaSource` fetches master + media playlist; produces `Timeline` | Cross-thread calls outside `applicationLooper` throw `IllegalStateException` |
| **2** | `DefaultTrackSelector` + `BandwidthMeter` | Still **`STATE_BUFFERING`** | `800 ms` buffered; initial throughput estimated at `6.2 Mbps` | Selects `1080p @ 4.5 Mbps` video `TrackGroup` + stereo AAC audio | Viewport constraints keep a 400×400 thumbnail from wastefully decoding 4K |
| **3** | `LoadControl.shouldStartPlayback()` | **`STATE_BUFFERING`** → **`STATE_READY`**; because `play()` was called and nothing holds playback back, `isPlaying` becomes `true` | Crosses **`2,500 ms`** (`bufferForPlaybackMs`); continues filling toward `minBufferMs` (`30,000 ms`) | `MediaCodecVideoRenderer` queues input buffers and renders first frame to `Surface` | Tuning `bufferForPlaybackMs` trades time-to-first-frame against immediate stall risk |
| **4** | User enters subway tunnel (network drops to `900 Kbps`) | Remains **`STATE_READY`** while buffer drains; if `0 ms` → **`STATE_BUFFERING`** | Buffer drains below safe horizon; on stall, requires **`5,000 ms`** (`bufferForPlaybackAfterRebufferMs`) to resume | ABR down-switches to `480p @ 750 Kbps` at next HLS segment boundary | Seamless codec adaptation avoids re-initializing `MediaCodec` when format switching is supported |
| **5** | `PlaybackService.onDestroy()` | **`STATE_READY`** → released (`STATE_IDLE`) | All ring buffers freed | `player.release()` **then** `mediaSession.release()` | A player that is never released keeps its hardware `MediaCodec`, and the phone has only a few for all apps |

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
| Assuming `onTaskRemoved` stops playback | By default the service keeps running if playback is ongoing, and stops otherwise. If you want swipe-to-dismiss to stop audio, override it (`pauseAllPlayersAndStopSelf()` is the current helper, marked `@UnstableApi`). |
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
| Binary size | You add only the modules you need | Materially larger than `MediaPlayer`, which is free (already in the OS) |
| Memory | Buffer sizes are explicit and tunable | Buffers are real heap. A 120 s video buffer is tens of MB. |
| Observability | `AnalyticsListener` exposes startup, stalls, dropped frames, load errors | You must build the pipeline that collects and aggregates it |
| Background playback | `MediaSessionService` integrates with every system controller surface | Foreground service types, permissions and notification policy are yours to get right |
| Complexity | Every policy is replaceable | Every policy is also *mis*-configurable, and defaults are usually right |

### 9 · 🎯 When to use / avoid

**Cost to adopt:** 14 modules for player, HLS and session (*measured*), a foreground service with its type and permissions in the manifest, and settings that you have to measure on bad networks. Part of the API is marked `@UnstableApi` and can change between versions. **Cost to remove:** moderate. Player screens talk to the `Player` interface, so they can be changed one at a time. The queue, downloads and the service are the parts that take weeks.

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

✅/🟠 **The job:** talk to a server that speaks **GraphQL**, where the app writes a query naming exactly the fields it wants. Apollo Kotlin turns those queries into Kotlin classes, and can keep every object once in a local cache.

### 2 · The problem it solves

A screen needs a book's title and its author's name. With a REST API you might call `/books/123` and then `/authors/456`, and get forty fields you do not need. With GraphQL you send one question:

```graphql
query BookCard($id: ID!) {
  book(id: $id) { id title author { id name } }
}
```

and get an answer of the same shape. If your server speaks REST, stop here; Retrofit is the right tool, and no client library turns one into the other. If it speaks GraphQL, the choices are Apollo, or, for one or two queries, sending the text yourself as an ordinary POST request.

Hand-writing a GraphQL client means hand-writing the query string, a request DTO, a response DTO, and the nullability rules — for every operation — and then keeping all four in sync with a schema you do not control. GraphQL's whole premise is that the client picks the fields, which means the response shape is different for every call site. Writing those classes by hand for every query is possible but tedious and easy to get wrong, so they are generated.

The second problem is caching, and it is the interesting one. REST caching is URL-keyed: `GET /feed` and `GET /article/42` are two independent cache entries even when the feed response embedded the full article 42. Update the article and you must know, by hand, which endpoints to invalidate. In GraphQL it is worse, because every screen asks for its own set of fields — the same `Article` appears inside dozens of query shapes.

### 3 · Example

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
            // On a first start the cache has nothing: that answer has data == null. Skip it, or
            // the screen flashes "no articles". A failed request has null data too; a real
            // app also reads response.exception and shows it.
            .mapNotNull { response -> response.data?.feed?.map { it.toDomain() } }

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

### 4 · Why it was designed this way

A normalized cache flips the key from *request* to *object identity*. Each object in a response is extracted and stored under a cache ID; parent objects hold **references** rather than embedded copies. Write `Article:42` once from a mutation, and every cached query that referenced `Article:42` now reads the new value — because they never held a copy in the first place.

That design has one hard requirement, and it is the crux of every Apollo adoption decision: **objects must be identifiable**. Apollo's default cache ID is the object's *field path* in the query (`favoriteBook.author`), which does not deduplicate at all — `author(id: "au456")` fetched by a different query becomes a second entry with the same data. You must opt in to identity, either declaratively (schema directives that tell codegen which fields form the ID, and enforce at compile time that operations request them) or programmatically (your own resolver). Declarative is recommended, and prefixes IDs with the type name so they are globally unique: `Author:au456`.

### 5 · 🏗️ How it works internally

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
| Offline | The SQLite cache can answer without a network | The file is in the app's cache directory, which Android may empty; it is a convenience, not storage. Also one more thing to trim and test |
| Testability | `ApolloClient` can be pointed at MockWebServer; test builders exist | Cache behaviour needs its own tests — it is state, not a function |

### 9 · 🎯 When to use / avoid

**Cost to adopt:** a Gradle plugin, the server's schema file in your repository, and generated code that grows with each query. The normalized cache is a separate library (1.0.9 in September 2026) with its own compiler plugin. **Cost to remove:** low if only repositories see Apollo's classes, as in the example; very high if generated classes reach the screens. Leaving GraphQL altogether also needs a new server API.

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

## Chucker & network debugging

### 1 · In one line

✅ **The job:** see which requests the app sent and what came back, on the phone itself, without a cable. Chucker records them and shows them in a screen of its own. It belongs in test builds only.

### 2 · The problem it solves

| Where are you? | Choose |
|---|---|
| At your desk, phone connected | Android Studio's Network Inspector; nothing to add |
| A tester on a train | Chucker |
| You need to see everything, also from other libraries | A proxy such as Charles or mitmproxy on your own network and your own app |
| In production | None of these. Record error codes and timings on the server and in your analytics |

Network bugs are reported by people who are not sitting at your desk. A tester says "the feed was empty on the 08:14 to Reading" and you have no capture. The desktop options all assume proximity: the Network Inspector needs a debuggable app on a phone connected to Android Studio; a proxy like Charles needs the device on your Wi-Fi *and* a user-installed CA that, since API 24, apps do not trust unless `network_security_config` explicitly opts in with `<debug-overrides>`.

The naive alternative — `HttpLoggingInterceptor` at `Level.BODY` — writes full request and response bodies to logcat. That works, and it is also how bearer tokens, session cookies, addresses and payment metadata end up in bug-report attachments, OEM log collectors and any `adb logcat` running on any machine the device is plugged into.

### 3 · Example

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
// ❌ Writes tokens and personal data (PII) to the log. BASIC writes the method, address, status and size,
// and an address can contain private data too (…/search?q=…).
val bad = HttpLoggingInterceptor().apply { level = HttpLoggingInterceptor.Level.BODY }

// ✅ Bodies only in debug and with these headers hidden; nothing at all in a release.
val logging = HttpLoggingInterceptor().apply {
    level = if (BuildConfig.DEBUG) {
        HttpLoggingInterceptor.Level.BODY
    } else {
        HttpLoggingInterceptor.Level.NONE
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

### 4 · Why it was designed this way

Chucker's design follows from one decision: **capture on the device, present on the device**. That makes it an OkHttp `Interceptor` — the extension point OkHttp already offers — writing to a small local database, with an Activity to browse it and a notification so the tester notices it is recording.

The release-safety story follows from the same constraint. Because it must be present at compile time (your code references `ChuckerInterceptor`), it ships **two artifacts with the same API**: the real `library` for debug, and `library-no-op` whose builder produces an interceptor that does nothing. Your `debugImplementation`/`releaseImplementation` pair means release builds compile against a no-op and carry no UI, no database and no capture.

Understanding **where** to place it requires OkHttp's two-layer interceptor model:

| Layer | Sees | Runs |
|---|---|---|
| Application interceptor | The request you built and the final response | **Once** per call — not per redirect, not per retry. Does not see the `Accept-Encoding: gzip` header that OkHttp's `BridgeInterceptor` adds, nor the compressed body, which it has already unpacked. |
| Network interceptor | The bytes actually on the wire, including added headers and compressed bodies | **Once per network request** — so twice across a redirect, again on a retry |

### 5 · 🏗️ How it works internally

1. `ChuckerInterceptor` is added to the `OkHttpClient`. On each call it reads the request, and — critically — reads the response body **through a buffered copy** rather than consuming it, because an OkHttp `ResponseBody` can be consumed exactly once. That copy is why a `maxContentLength` cap exists: without it, a 200 MB download would be buffered into the capture store.
2. The captured transaction (method, URL, headers, status, timing, sizes, bodies up to the cap) is written to a local database.
3. A notification shows recent transactions; tapping it opens the in-app browser Activity, where transactions can be searched, viewed and exported/shared.
4. Sensitive values are redacted through explicitly configured header and query-parameter redaction — nothing is redacted by default.
5. In release builds the no-op artifact provides the same builder and an interceptor that returns `chain.proceed(chain.request())` unchanged.

`HttpLoggingInterceptor` (from OkHttp itself) is the lower-tech sibling: levels `NONE`, `BASIC`, `HEADERS`, `BODY`, plus `redactHeader(name)` — which, like Chucker's redaction, only redacts the headers you name.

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

**Cost to adopt:** nothing in the release, if you use the pair of artifacts from the example. In debug it brings about 45 modules, a notification permission and several screens (*measured*). **Cost to remove:** delete the interceptor line and two dependency lines. This is as cheap as a library can be.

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

Two small jobs. ✅ **Timber** decides in one place where log messages go: to the console while you develop, to your crash reporter in a release. ✅ **LeakCanary** watches a debug build for screens that should be gone from memory and are not, and shows what holds on to them. The full treatment is in [15 · Observability](15-crash-anr-and-observability.md) and [14 · Performance & Memory](14-performance-and-memory.md).

### 2 · The problem it solves

**Timber:** With Android's own `Log.d("Cart", "added $id")`, each call decides on a label and on the destination. Changing either means changing every call. Teams write a `TAG` constant per class, and then discover that they cannot send the messages to Crashlytics without editing thousands of call sites, and cannot strip debug logs from release without R8 rules that are easy to get subtly wrong.

**LeakCanary:** an Android memory leak is almost always the same shape — something with a long lifetime (a static field, a singleton, a running thread, an un-unregistered listener) holds something with a short lifetime (an `Activity`, a `Fragment`, a `View`, a `ViewModel`). The evidence is a strong reference path in a heap dump. Before LeakCanary, finding it meant capturing an `.hprof`, transferring it, opening MAT or Android Studio's analyzer, and manually computing paths to GC roots — an hour of work that nobody did routinely, so leaks were found in production as OOMs.

### 3 · Example

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        Timber.plant(if (BuildConfig.DEBUG) Timber.DebugTree() else CrashReportingTree())
        // LeakCanary needs no code: a ContentProvider in its manifest starts it.
    }
}

// Release tree: nothing goes to logcat. Warnings and errors go to the crash reporter, so
// whatever a developer puts into such a message leaves the phone. The tree cannot know that
// a text contains an email address: keep personal data out of log calls, or allow only
// messages from a fixed list here.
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
        Log.ASSERT -> 'A'
        Log.ERROR -> 'E'
        Log.WARN -> 'W'
        else -> 'I'
    }
}
```

```kotlin
// Watch objects LeakCanary does not know about — a leak-prone cache entry, a
// presenter, a disposable session object. This is the one API most teams never use.
// LeakCanary is a debugImplementation, so AppWatcher does not exist in a release build: keep
// this call in src/debug behind an interface of your own, with an empty version in src/release.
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

### 4 · Why it was designed this way

**Timber** is a static facade over a list of `Tree`s. Static because logging must be callable from anywhere without injection; pluggable because *where* a log goes is a deployment decision, not a call-site decision. `Timber.plant(DebugTree())` in a debug build and `Timber.plant(CrashReportingTree())` in release means the same `Timber.e(t, "…")` call becomes a logcat line or a Crashlytics non-fatal, decided once.

**LeakCanary** is built on the observation that you do not need to analyse the whole heap — you need to know whether *this specific object* is still reachable, and if so, by what. A `WeakReference` answers the first question for free; only when the answer is "still reachable after a GC" does it pay for a heap dump. And because the analysis (Shark) runs **on the device**, no `.hprof` leaves the phone and no desktop step is needed.

### 5 · 🏗️ How it works internally

**Timber**

- `Timber` holds a list of trees, guarded by a lock, plus an array copy for fast iteration; every `Timber.x()` call fans out to all planted trees.
- `Tree.log(priority, tag, message, throwable)` is the single abstract sink. `Timber.tag("X")` sets a one-shot tag via a `ThreadLocal`.
- `DebugTree` derives the tag automatically from the **stack trace** — it constructs a throwable and reads the calling class name. That is why the tag is free at the call site and why you should not use `DebugTree` in release: reading the stack is the cost.
- Because Android's log buffer truncates long entries, `DebugTree` splits messages longer than **4000 characters**, breaking on newlines, and emits them as several entries.
- The lesson for a release `Tree`: do not build the message when nobody will consume it. Check priority first.

**LeakCanary**

1. The `leakcanary-android` debug artifact installs itself: its manifest contains a small `ContentProvider`, which Android creates before your `Application.onCreate()`. So there is no code to write.
2. `AppWatcher` hooks `Activity`, `Fragment`, `View`, `ViewModel` and `Service` destruction and hands each destroyed object to `ObjectWatcher`.
3. `ObjectWatcher` wraps it in a `KeyedWeakReference` registered against a `ReferenceQueue`, and waits — a few seconds — for the reference to be cleared.
4. If it is still uncleared, LeakCanary requests a GC and re-checks. Still there ⇒ **retained object**.
5. Past a retained-object threshold it calls `Debug.dumpHprofData()` — which **pauses the app** for a noticeable interval, proportional to heap size.
6. **Shark**, LeakCanary's own hprof parser, reads the dump *on device* and computes the **shortest strong reference path from a GC root to the retained object**, then applies a library of known-platform-leak patterns to say "this is an AOSP bug on this API level" versus "this is your code".
7. The result is a notification and a shareable leak trace naming the exact field that holds the reference.

### 6 · ⚠️ Caveats & gotchas

| Tool | Gotcha |
|---|---|
| ✅ Timber | `DebugTree` derives its tag from a stack trace. Cheap in debug, wasteful in a hot release path — do not plant it in release. |
| ✅ Timber | Arguments are evaluated **before** the call, so a string template that interpolates `expensiveDump()` runs even when no tree is planted. `Timber.d("state=%s", state)` avoids building the text, but `expensiveDump()` as an argument still runs. For that, check first: `if (Timber.treeCount > 0)`, or log it only in debug builds. |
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

**Cost to adopt:** Timber is one module of 31 KB (*measured*). Its last release, 5.0.1, is from August 2021, and here that is a sign of being finished: it is about 250 lines, the repository is active, and it depends on nothing that changes. LeakCanary (2.14 stable; a version 3 was in alpha) brings 17 modules, permissions and screens, into the debug build only. **Cost to remove:** LeakCanary, one line. Timber is called from everywhere, so removing it means a mechanical replacement in every file. If that worries you, write your own `Log` object with the same three functions; it is an afternoon's work, which also tells you how little Timber does.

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

✅ **The job:** show an animation that a designer drew, exactly as drawn, on Android, iPhone and web. The designer exports it from Adobe After Effects as a JSON file (with a plugin called Bodymovin), and Lottie plays the file. How it is used in Views is in [08 · View System & RecyclerView](08-view-system-and-recyclerview.md).

### 2 · The problem it solves

After a payment, a tick draws itself and a little confetti falls. It lasts three seconds, and the designer spent a week on it.

| What moves | Choose |
|---|---|
| A button, a panel, a colour | Compose's own animation functions; no library |
| An icon that turns into another | An animated vector drawable |
| A designer's illustration with many parts | Lottie |
| Film or 3D | A short video with Media3 |

Before Lottie there were three ways to ship such a sequence, and all were bad. A **GIF** is 256 colours, no alpha antialiasing, and megabytes for a few seconds. A **frame sequence** (PNG sprites) is resolution-locked and enormous. **Hand-coding** it in `ObjectAnimator`/`AnimatorSet` is accurate only until the designer changes an easing curve, at which point an engineer re-derives it by eye — and the iOS engineer derives something slightly different.

Lottie removes the translation step: the After Effects composition *is* the asset, and the same JSON drives Android, iOS and web.

### 3 · Example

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
    val animation = animateLottieCompositionAsState(composition = composition, iterations = 1)

    LottieAnimation(
        composition = composition,
        progress = { animation.progress },      // a lambda: read while drawing, not recomposed
        modifier = modifier,
    )

    LaunchedEffect(animation.isAtEnd, animation.isPlaying) {
        if (animation.isAtEnd && !animation.isPlaying) onFinished()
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

### 4 · Why it was designed this way

The design bet is that most motion design is **vector shapes and keyframed transforms**, not pixels — so the renderer only has to support that subset. The Bodymovin exporter serialises the composition's layers, shapes, transforms and keyframes; the runtime is a scene-graph interpreter driven by a single `progress` value in `[0, 1]`.

Making progress a plain float, rather than "play/stop", is what makes Lottie composable with everything else: a scroll offset, a gesture, a download percentage or a `ValueAnimator` can all drive it. It also makes the whole thing trivially seekable and reversible.

### 5 · 🏗️ How it works internally

1. **Parse.** JSON → `LottieComposition`: a tree of layers (shape, image, text, precomp, solid, null), each with keyframed animatable values for transform, path, colour, opacity, trim paths and stroke width. Parsing is the expensive part and must be off the main thread — `LottieCompositionFactory` returns an async result and caches by key.
2. **Drive.** `LottieDrawable` holds a `LottieValueAnimator` (a `ValueAnimator` under the hood) that maps elapsed time to `progress`; `setProgress()` invalidates.
3. **Draw.** A `CompositionLayer` recursively draws child layers with `Canvas`, `Path`, `Matrix` and `Paint`. Keyframe interpolation resolves each animatable value at the current progress.
4. **Masks and mattes** are the expensive feature: they require rendering a layer into an **offscreen buffer** (`Canvas.saveLayer`) and compositing with a `PorterDuff` transfer mode. Each `saveLayer` allocates and blits a full-size buffer per frame.
5. **Render mode.** `RenderMode.HARDWARE` uses the GPU-accelerated canvas path, `SOFTWARE` renders into a `Bitmap` first, and `AUTOMATIC` picks per animation based on features and API level. Software mode exists because certain operations (large masks, some blend modes) were historically slow or wrong on hardware canvases.
6. **Compose:** `rememberLottieComposition(LottieCompositionSpec.RawRes(R.raw.success))` loads asynchronously; `animateLottieCompositionAsState` produces the progress; `LottieAnimation(composition, progress)` draws. Progress is hoisted state, exactly like the View API's float.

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
| Binary size | Two small modules of its own | It also brings AppCompat and its relatives (18 modules, *measured*), which a pure Compose app may not have had |
| CPU / GPU | Efficient for plain shape and transform animation | Masks and mattes force per-frame `saveLayer`; complex paths are fill-rate heavy |
| Allocations | Paths and matrices are reused across frames | Offscreen buffers for mattes are allocated per frame |
| Flexibility | Progress is a plain float — drive it from anything | Runtime customisation depends on AE layer names staying stable |
| Maintenance | Actively developed, cross-platform | Your motion assets are now coupled to a specific exporter version |

### 9 · 🎯 When to use / avoid

**Cost to adopt:** one line, 18 modules including AppCompat (*measured* for `lottie-compose` 6.7.1, October 2025), and an agreement with the designer about which After Effects features work. **Cost to remove:** easy in code, one composable per animation. The JSON files are the investment: no other Android player is as widely used, so without Lottie you would redraw or ship videos.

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

## Arrow

### 1 · In one line

🟠 **The job:** make the ways in which a function can fail part of its type, so that the compiler reminds the caller of each. Kotlin can do the simple version of this alone. Arrow helps when there are many failures to combine, and only if the whole team wants it.

### 2 · The problem it solves

Paying can fail because the cart is empty, an item is sold out or the card is refused. Compare how a function can say so:

```kotlin
fun checkout(cart: Cart): Receipt                            // it may throw; the signature is silent
fun checkout(cart: Cart): Result<Receipt>                    // it may fail; with what?
fun checkout(cart: Cart): CheckoutResult                     // your own sealed type: three named failures
fun checkout(cart: Cart): Either<CheckoutError, Receipt>     // Arrow: the same, with tools to combine them
```

The third line needs no library and is enough for most apps. What Arrow adds is for functions that call five others, each with its own way to fail.

Kotlin's default error channel is exceptions, which are **invisible in the type system**: nothing tells you `fetchUser()` can throw `IOException`, so nothing forces a caller to handle it. `Result<T>` helps but flattens every failure to `Throwable`, so you cannot express "this returns a user, or one of exactly these three domain failures" and have the compiler check it.

The second problem is immutable updates. Changing one field five levels deep in a `data class` tree is a chain of `copy(a = a.copy(b = b.copy(...)))` that is verbose, error-prone and unreviewable.

### 3 · Example

```kotlin
import arrow.core.Either
import arrow.core.raise.Raise
import arrow.core.raise.context.ensure      // the versions of these functions for context parameters
import arrow.core.raise.context.bind
import arrow.core.raise.either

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

    // If this fails, the items above stay reserved. A real checkout releases them here,
    // or the server lets reservations expire.
    val auth = payments.authorize(cart.total, card)
        .mapLeft { CheckoutError.PaymentDeclined(it.code) }
        .bind()

    return Receipt(auth.id, cart.total)
}

// The boundary materialises the context into a value the UI layer can render.
suspend fun onCheckoutClicked(cart: Cart, card: Card) {
    val outcome: Either<CheckoutError, Receipt> = either { checkout(cart, card) }
    _state.value = when (outcome) {
        is Either.Left -> CheckoutState.Failed(outcome.value.toMessage())
        is Either.Right -> CheckoutState.Done(outcome.value)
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

Checked on a desktop JVM with Arrow 2.4.0 and Kotlin 2.5.0, where context parameters are a normal part of the language. Older code writes the same thing as an extension, `suspend fun Raise<CheckoutError>.checkout(…)`, with the imports from `arrow.core.raise`.

### 4 · Why it was designed this way

Arrow's modern answer to the first problem is **`Raise`**, and it is deliberately *not* another wrapper type. Wrapping every function in `Either<Error, T>` means every call site does `.flatMap { }` or `.bind()`, which soon hides what the code does. `Raise<E>` instead makes the error channel a **context**: inside a `Raise<UserError>` scope you write ordinary sequential code, call `raise(SomeError)` to short-circuit, and only *materialise* the result into an `Either` at the boundary with `either { }`.

This mirrors what `suspend` did for asynchrony: keep the code straight-line, put the effect in the context. It is also why Arrow's typed-errors documentation frames the choice as "which error channel" — exceptions, nullable, `Result`, `Either`, `Raise` — rather than "use `Either` everywhere".

Optics exist because the compiler can generate the `copy` chains: `@optics` triggers KSP codegen producing lenses/prisms so a deep update becomes one composable expression.

### 5 · 🏗️ How it works internally

- **`Either<A, B>`** is a sealed class with `Left`/`Right`. `Right` is conventionally success. `bind()` inside a `Raise`/`either` block unwraps a `Right` or short-circuits on a `Left`.
- **`Raise<E>`** is an interface with `raise(e: E): Nothing`. `either { }` (and `result { }`, `nullable { }`, `ior { }`) installs an implementation and catches the short-circuit. Because `raise` returns `Nothing`, the compiler's flow analysis narrows types after it exactly like a `return`.
- **The short-circuit is a control-flow exception.** Arrow throws a private, stackless exception to unwind to the enclosing `either { }` block. **A blanket `catch (e: Throwable)` inside a raise block will swallow the raise** and corrupt control flow. Catch specific types, or use Arrow's `catch`/`recover` helpers which understand the mechanism.
- **`ensure(condition) { Error }`** is the validation shorthand: raise if false. `ensureNotNull(x) { Error }` also smart-casts `x` to non-null afterwards.
- **Accumulation vs short-circuit.** `either { }` fails fast on the first error. `mapOrAccumulate` / `zipOrAccumulate` collect **all** errors into a `NonEmptyList` — the right shape for form validation, where reporting only the first invalid field is a bad UX.
- **Optics.** `@optics` on a `data class` (with `companion object`) generates lenses via KSP. `Person.address.street.modify(person) { it.uppercase() }` compiles to the same nested `copy` chain you would have written.
- **`arrow-fx-coroutines`** adds resource-safe primitives on top of structured concurrency: `resourceScope { }` / `install` guarantee release even on cancellation, and `parZip`/`parMap` run tasks in parallel with correct cancellation propagation.
- **Modularity.** `arrow-core` is small and pure-Kotlin (KMP). Optics adds a KSP processor at build time. `arrow-fx-coroutines` sits on `kotlinx-coroutines`. You can adopt `arrow-core` alone.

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

**Cost to adopt:** 5 small modules (*measured* for `arrow-core` 2.4.0, December 2026), and time for everybody to learn `bind`, `ensure` and `mapLeft`. **Cost to remove:** high once `Either` is in the signatures of many functions; each has to change together with its callers. Try it in one module whose public functions return your own types.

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

✅ **The job:** store moments, show them to people in their own time zone, and calculate with dates. Android has what you need, `java.time`. With `minSdk` 26 or higher you add nothing; below that, one build setting. Code shared with an iPhone uses `kotlinx-datetime`.

### 2 · The problem it solves

A cinema app stores the start of a film as the text `2026-03-29 02:30`. In Berlin that moment does not exist: at 02:00 that night the clocks jump to 03:00. A user in Kolkata who booked for a friend sees yet another wrong time, because the text does not say which city it means.

Date and time looks trivial and is not. `java.util.Date` is a mutable millisecond wrapper that pretends to be a date, `Calendar` is mutable, zero-indexed for months and not thread-safe, and `SimpleDateFormat` is famously not thread-safe — a shared static instance produces silently corrupted output under concurrency.

Beyond the API, the domain itself is hostile: time zones shift by political decree, daylight-saving transitions make some local times **non-existent** and others **ambiguous**, days are not always 24 hours, and "the user's clock" is attacker-controlled. `java.time` (JSR-310) was designed to make these distinctions explicit in the type system.

### 3 · Example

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
// In tests it is Clock.fixed(...). In production Clock.systemUTC() is the phone's own clock,
// which the user can change: use this to decide what to show, and let the server decide access.
class TrialGate(private val clock: Clock) {
    fun isExpired(startedAt: Instant, trial: Duration): Boolean =
        Instant.now(clock) >= startedAt.plus(trial)
}
```

### 4 · Why it was designed this way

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

### 5 · 🏗️ How it works internally

- **Core library desugaring** is a rewriting step during the build (done by D8 and R8), not a library that you call. Enable `isCoreLibraryDesugaringEnabled = true` and add `coreLibraryDesugaring(...)`; D8 rewrites references to `java.time.*` (and `java.util.stream`, `java.util.Optional`, `ConcurrentHashMap` and more) into a bundled backport under the `j$.` package namespace, and packages the implementation into your DEX. If your `minSdk` is below 26, the backport is used on **every** phone, also on new ones; from `minSdk` 26 the platform's own `java.time` is used. See [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).
- **Cost:** desugaring adds DEX. It is charged once for the whole app, and it also unlocks `java.util.stream`, `Optional` and more, so the marginal cost of `java.time` specifically is small.
- **Time-zone data.** The platform's `java.time` (API 26+) reads the time-zone data on the phone, which is updated by OS updates and, on supported releases, Google Play system updates/Mainline modules. Political time-zone changes therefore arrive without an app release on modern devices.

  The desugared version carries no time-zone data of its own. Its source builds the rules from `java.util.TimeZone`, so it too uses what the phone has. An old phone that no longer gets updates can therefore be wrong after a country changes its rules. If the exact local time matters, let the server calculate it.

- **`kotlinx-datetime`** provides `Instant`, `LocalDate`, `LocalDateTime`, `LocalTime`, `TimeZone`, `DateTimePeriod`, `DatePeriod` and `DateTimeUnit` in common code, backed by `java.time` on JVM and Android, and by its own code (based on the ThreeTen backport) on the other platforms, iPhone included. It is deliberately **smaller** than `java.time`: it covers what mobile apps actually need rather than the whole JSR-310 surface.

  `Instant` and `Clock` have moved into Kotlin's standard library, as `kotlin.time.Instant` and `kotlin.time.Clock`. Import those. In `kotlinx-datetime` keep using `LocalDate`, `TimeZone` and the rest. Libraries built for the old location can be supported for a while with the `-0.6.x-compat` versions of the library.

- **Serialization.** `kotlinx-datetime` ships `kotlinx.serialization` serializers for its types. With `java.time` you register your own or serialise ISO-8601 strings — which you should be doing on the wire anyway.
- **The trust model.** `System.currentTimeMillis()` reflects the **user-settable** clock and can jump backwards. `SystemClock.elapsedRealtime()` is monotonic since boot and includes deep sleep — the correct source for measuring elapsed time. Server-issued timestamps are the only trustworthy wall clock. See [18 · Security & Privacy](18-security-and-privacy.md).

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
| ✅ `kotlinx-datetime` | Works in KMP common code, Kotlin-idiomatic, `kotlinx.serialization` support, small surface | Narrower API than JSR-310; extra dependency on Android-only code; `Instant` has moved package |
| 🔵 ThreeTenABP | Historically correct answer pre-desugaring | **Archived**; requires explicit init and an assets-based tzdb; a second `Instant` type in imports |
| 🔴 `Date`/`Calendar`/`SimpleDateFormat` | Present on every API level | Mutable, not thread-safe, zero-indexed months, error-prone — a bug source, not a library |

### 9 · 🎯 When to use / avoid

**Cost to adopt:** nothing for `java.time` from `minSdk` 26; some code size for desugaring below that. `kotlinx-datetime` is one module. **Cost to remove:** ThreeTenABP has the same class names as `java.time`, so it is mostly a change of imports, plus deleting its `init` call. Moving away from `Date` and `Calendar` takes thought, because each use has to be sorted into "a moment" or "a calendar date".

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

Four smaller jobs: let the user choose a photo, load pictures, draw a chart, and lay out things that depend on each other. The first is the most valuable, because doing it well *removes* a permission.

### 2 · The problem it solves

An app asks for access to all your photos, only so that you can choose one for your profile. You press Deny, and the app cannot continue. It asked for much more than it needed, and there is a better way.

Every app meets a handful of such small needs: a layout the built-in composables express awkwardly, images from the network, a chart, media picked from the user's library, and some small UI flourish. Each has a dozen candidate libraries of wildly differing quality, and the cost of choosing badly is not felt for a year — until the single maintainer stops publishing and you own a fork.

`PickVisualMedia` solves a much more concrete problem: the traditional "let the user pick a photo" flow requested `READ_EXTERNAL_STORAGE` (later `READ_MEDIA_IMAGES`), which shows a scary system dialog, is a Play Console declaration, and grants access to *every* photo on the device to read *one*.

### 3 · Example

```kotlin
// The photo picker: no permission requested, no manifest entry, no Play declaration.
// Contrast with READ_MEDIA_IMAGES, which grants access to the entire photo library.
class ProfileFragment : Fragment() {

    private val pickImage = registerForActivityResult(
        ActivityResultContracts.PickVisualMedia(),
    ) { uri: Uri? ->
        // Readable until the app stops. To keep it, take a persistable permission or copy
        // the bytes; saving only the URI's text will fail later.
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

### 4 · Why it was designed this way

The photo picker inverts the trust model. Instead of your process getting broad library access and then narrowing, a **system UI outside your process** shows the picker, the user selects specific items, and your app receives temporary read grants for exactly those URIs. Your app never holds a permission, so there is nothing to revoke and nothing to declare. `ActivityResultContracts.PickVisualMedia` is the Jetpack contract over that flow, with a backport that routes to the platform picker where available and a Play-services-provided module on older devices.

`ConstraintLayout for Compose` exists because Compose's layout model is *measure-once* and composable-local, which is excellent for hierarchy but awkward for "align these six views to each other" — a constraint solver is genuinely the right tool for that shape, and only that shape.

The charting story is different: charts are so app-specific that no library becomes the platform answer, so the ecosystem stays fragmented and honesty about that is more useful than a recommendation.

### 5 · 🏗️ How it works internally

- **`PickVisualMedia`.** `registerForActivityResult(ActivityResultContracts.PickVisualMedia())` → `launch(PickVisualMediaRequest(ImageOnly))` starts the system picker. The result is a content URI with permission to read that one item until the phone restarts or your app stops. If you need it longer, call `contentResolver.takePersistableUriPermission(uri, Intent.FLAG_GRANT_READ_URI_PERMISSION)`; an app can hold up to 5,000 of these, and the oldest are dropped after that. Copy the bytes if you need the picture even after the user deletes it. `PickMultipleVisualMedia` handles multi-select; `isPhotoPickerAvailable()` reports availability. Because the picker runs out-of-process, no permission is requested and no Play Console declaration is triggered.
- **ConstraintLayout Compose.** `ConstraintLayout { }` creates refs via `createRefs()` and applies `Modifier.constrainAs(ref) { }`; the solver runs during measurement. `ConstraintSet`s can be swapped and animated (`MotionLayout` in Compose is built on this). It is a *second* layout algorithm inside Compose's measurement pass — powerful and not free.
- **Coil (3.x).** Compose-first, coroutine-based, `Flow`-friendly. The v3 rename is the thing that trips people up: coordinates moved from `io.coil-kt` to `io.coil-kt.coil3`, the package from `coil` to `coil3`, `coil-base` → `coil-core`, and `coil-compose-base` → `coil-compose-core`. **`coil-core` no longer has a network dependency**: you add `coil-network-okhttp` (or the Ktor artifact) explicitly, and forgetting to is the number-one v3 migration failure. Fetchers/decoders auto-register through a `ServiceLoader`. Format artifacts are opt-in: `coil-svg` (KMP), `coil-gif` and `coil-video` (Android-only). The singleton moved from `Coil` to `SingletonImageLoader`, `Drawable` became `Image`, `android.net.Uri` became `coil3.Uri`, and `Context` became `PlatformContext` — all consequences of becoming multiplatform. Full treatment in [12 · Networking, Serialization & Images](12-networking-serialization-images.md).
- **Charting.** Rendering is `Canvas` drawing plus hit-testing plus accessibility. Compose-native options (e.g. Vico) draw with `DrawScope`; View-based veterans (e.g. MPAndroidChart) draw on `android.graphics.Canvas` and need an `AndroidView` wrapper, yours or the library's. Evaluate them on **accessibility** and **maintenance**, because that is where they usually fail — not on looks.

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Saving only the picker URI's text | The permission ends when the app stops or the phone restarts, and reading then throws `SecurityException`. Call `takePersistableUriPermission` first, or copy the bytes. |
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

**Which chart library?** The two you will meet most are **Vico** (3.4.0, November 2026; made for Compose, 15 modules *measured*) and **MPAndroidChart** (4.0.1, September 2026, after several years without a release; made for Views, with a separate module for Compose). MPAndroidChart is published on JitPack, not on Maven Central; see the warning about JitPack under [How to evaluate a library](#how-to-evaluate-a-library). For a single simple line, thirty lines with Compose's `Canvas` are often less trouble than either. Whatever you choose, write a sentence that says what the chart shows ("Spending rose from ₹4,200 in May to ₹6,100 in June"), and give it to the screen reader.

**Cost to adopt and remove:** the photo picker comes with `androidx.activity`, which you have; a newer family, `androidx.photopicker`, adds a picker inside your own screen. ConstraintLayout for Compose is two modules, and leaves screen by screen. A chart library is the one to keep behind your own composable, because its data classes like to spread.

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

## Stetho

Not every library in your project is there because somebody chose it this year. This one is worth knowing so that you can delete it with a clear conscience, and because its story explains how today's tools work.

### 1 · In one line

🔴 **The job it did:** let you look inside a running app (requests, database, views) from the Chrome browser. The project is **archived**, its last release (1.6.0) is from March 2021, and Android Studio does all of it now without adding anything to your app.

### 2 · The problem it solves

In 2015 there was no Network Profiler, no Database Inspector, and no Layout Inspector worth using. Debugging an Android app's HTTP traffic meant either `Log.d` of a truncated response body, or configuring a desktop proxy with a custom CA certificate — which the app's `network_security_config` may not trust. Inspecting the app's SQLite database meant `adb shell run-as <pkg> cat databases/foo.db` pulled to a laptop and opened in a separate tool, with no way to run a query against the *live* database. Inspecting the view tree meant `hierarchyviewer`, which required a debuggable build and often did not connect.

Stetho's insight was that Chrome DevTools already had excellent UI for exactly these jobs — a network waterfall, a DOM tree with live styles, a SQL console — and that its wire protocol was documented. So instead of building new tooling, Stetho made the Android app *pretend to be a Chrome page*.

### 3 · Example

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

### 4 · Why it was designed this way

The constraint in 2015 was that **there was no supported out-of-process channel** into a running app's internals. JDWP existed for the debugger, but nothing exposed "the list of SQLite databases this app has open" or "the current View tree". So Stetho put the server *inside the app*: it is the only place with access to those objects.

That choice bought immediate, enormous leverage — a full DevTools UI for two lines of setup — and it created every one of the problems that eventually killed the category.

### 5 · 🏗️ How it works internally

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

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| It is **archived** | No fixes, no security patches, no `targetSdk` compatibility work. Anything it reflects into can break on the next platform release with no recourse. |
| Debug-only is a convention, not a guarantee | A `implementation` instead of `debugImplementation`, or a library that transitively depends on it, ships a debug socket server in your release APK. |
| It opens a socket in your process | Any app on the phone can try to connect to it. Stetho checks that the caller holds a permission that ADB has and normal apps do not, so one check in unmaintained code is all that protects the app's data. |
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
- Flipper repository (**archived**, although a last version was published in October 2026) — <https://github.com/facebook/flipper>
- Chucker — <https://github.com/ChuckerTeam/chucker>
- Database Inspector — <https://developer.android.com/studio/inspect/database>
- Layout Inspector — <https://developer.android.com/studio/debug/layout-inspector>
- Background Task Inspector — <https://developer.android.com/studio/inspect/task>
- Network profiling — <https://developer.android.com/studio/profile/network-profiler>
- Observability strategy → [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md)

---

## Accompanist

### 1 · In one line

🔵 **The job it did:** fill holes in the first versions of Compose. It is Google's, and it was always meant to be temporary: when a feature moves into AndroidX, it is removed here. Most have moved, so your task is usually to follow them.

### 2 · The problem it solves

You search for "Compose view pager" and the first answer, from 2022, says to add `com.google.accompanist:accompanist-pager`. It still downloads. It is also the wrong answer, because Compose itself has had `HorizontalPager` for years.

Compose 1.0 shipped without a pager, without flow layouts, without an insets story, without swipe-to-refresh and without a permissions API. Those are not exotic requirements — they are the second week of building any real app. But AndroidX has a stability contract: once an API is stable it is essentially permanent, so shipping a half-designed `HorizontalPager` into `compose-foundation` would have been a decade-long mistake.

Accompanist was the release valve: a place to ship a real, usable implementation, get real production feedback, and iterate on the API *without* the AndroidX stability promise.

### 3 · Example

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

### 4 · Why it was designed this way

The library's own documentation states the intent plainly: Accompanist is "a labs like environment for new Compose APIs", used to fill known gaps, experiment, and gather insight — and "**the goal of these libraries is to upstream them into the official toolkit, at which point they will be deprecated and removed from Accompanist**".

That makes Accompanist unusual and important to read correctly: **its success condition is its own deletion**. A module disappearing from Accompanist is the system working, not a library being abandoned. The practical consequence is that "how do I do X in Compose?" answers from 2022 are usually stale by construction, and the correct instinct on seeing any `accompanist-*` coordinate in a dependency review is to ask which AndroidX API replaced it.

### 5 · 🏗️ How it works internally

The graduation mechanism is versioning, not code. Each Accompanist release is built against one Compose version and asks for at least that version, so a newer Accompanist can silently upgrade your Compose libraries. When a module graduates, the Accompanist artifact is deprecated with `@Deprecated` pointing at the AndroidX replacement, then removed in a later release; the docs site keeps a migration guide per module.

**Module-by-module status.** The newest release is 0.37.3, from April 2025. Three modules are still shipped; three are explicitly marked *Deprecated & Removed* on the docs site; the rest were removed in earlier releases after graduating.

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

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Accompanist pulls Compose transitively | Each release asks for a minimum Compose version. Upgrading Accompanist can upgrade Compose for the whole app. An old Accompanist does not pull Compose down, because Gradle takes the highest version, but it then runs on a Compose it was never tested with. |
| Mixed old and new APIs | Keeping `accompanist-pager` alongside `foundation.pager` puts two pager implementations and two state classes in one APK, and reviewers cannot tell which one a snippet uses. |
| "Deprecated & Removed" means gone | The artifact stops receiving releases. An old version still downloads, but it was compiled against an old Compose. When you upgrade Compose, it can compile and then crash with `NoSuchMethodError`. |
| `accompanist-permissions` is not the primitive | It wraps the Activity Result APIs. Permission state lives in the OS and can change while your process is stopped; a `remember`ed value can be stale on resume. |
| `systemuicontroller` removal is not cosmetic | It set status/navigation bar colours — a model the platform replaced with edge-to-edge and insets. At `targetSdk` 36 edge-to-edge is enforced, so the old approach is not merely deprecated, it is wrong. |
| `accompanist-placeholder` has no successor | If you are migrating off it, budget for writing a shimmer, not for a find-and-replace. |
| Search results are stale by design | Accompanist's success is deletion, so the internet's Accompanist advice ages faster than almost any other Android topic. |

### 7 · 🧠 Misconceptions

| Myth | Reality |
|---|---|
| "Accompanist is abandoned." | It is *working as designed*. Modules leave because they graduated into AndroidX; three modules are still actively shipped. |
| "Accompanist is an AndroidX library." | It is a Google-maintained project outside AndroidX precisely so it can break APIs. That is the whole point. |
| "If it still compiles, it's fine." | Your code compiles, but the old library was compiled against an old Compose. After a Compose upgrade it can fail while the app runs, so in practice teams put the upgrade off. |
| "`rememberSystemUiController` is the way to theme system bars." | Edge-to-edge plus insets is. At `targetSdk` 36 the system draws behind the bars regardless of what you set. |
| "`accompanist-permissions` is deprecated too." | It is still shipped. It is a convenience over the Activity Result APIs, and using either is defensible. |
| "Every Accompanist module has an AndroidX replacement." | `placeholder` does not. Check before promising a mechanical migration. |

### 8 · ✅❌ Pros & cons

| Dimension | ✅ Using an Accompanist module | ❌ Cost |
|---|---|---|
| Time to feature | A working implementation of a real gap, today | The gap may already be closed in AndroidX — check first |
| API stability | Explicitly none; that is the contract | Every graduation is a migration you did not schedule |
| Compose coupling | Each release names the Compose version it was tested with | It can raise your Compose version, and old modules can break on a new one |
| Binary size | Small per module | Duplicated implementations if you keep both old and new |
| Longevity | Google-maintained while it exists | Designed to be deleted; plan for that from day one |
| Signal value | Its module list is a live map of Compose's remaining gaps | Requires re-reading the docs each release, not trusting memory |

### 9 · 🎯 When to use / avoid

**Cost to adopt:** small per module, but each version asks for a minimum Compose version and can move yours up. **Cost to remove:** low, one screen at a time. The table above names the replacement for each module.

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

🔵 **The job:** run work in the background and combine streams of values, before Kotlin had coroutines. New code uses coroutines and `Flow`. In an older app you will read RxJava, and you can replace it piece by piece, because an official bridge connects the two.

### 2 · The problem it solves

You join a team whose search screen looks like this:

```kotlin
disposables += queryChanges
    .debounce(300, TimeUnit.MILLISECONDS)          // wait until typing pauses
    .switchMapSingle { text -> repository.search(text) }   // drop the previous search
    .observeOn(AndroidSchedulers.mainThread())
    .subscribe({ show(it) }, { showError(it) })
```

It works and has for years. Each line will look familiar if you know `Flow`; the names differ, and `disposables` is a list of running work that somebody must remember to clear.

It also hides a trap. If one search fails, the error travels down the chain and **ends the whole stream**: `showError` runs once, and typing does nothing any more. The error has to be caught inside, for each search: `repository.search(text).onErrorReturnItem(emptyList())`, or better a result type that can carry the error to the screen.

In 2014 the alternatives were `AsyncTask` (leaks the Activity, serial executor, swallowed exceptions), raw `Thread` + `Handler`, or a callback pyramid. None of them composed. If you needed "search-as-you-type, debounced 300 ms, cancel the in-flight request, retry twice with backoff, merge two sources, and deliver on the main thread", you wrote a hundred lines of stateful, untestable code — and got the cancellation wrong.

RxJava expressed all of that as a declarative pipeline with **first-class cancellation** (`Disposable`), **first-class error propagation** (errors travel down the chain like values), and **explicit threading** (`subscribeOn` / `observeOn`). Nothing else on the platform offered that combination.

### 3 · Example

```kotlin
// Strangler-fig interop: the repository below is still RxJava (legacy, untouched),
// but the ViewModel above it is pure coroutines. Nothing was rewritten.
class SearchViewModel(
    private val legacyRepo: LegacySearchRepository,   // returns Single<List<Result>>
) : ViewModel() {

    private val query = MutableStateFlow("")

    val results: StateFlow<UiState> = query
        .debounce(300)
        .flatMapLatest { q ->
            // Not a filter in front: clearing the field must also stop the search that is running.
            if (q.length < 2) return@flatMapLatest flowOf(UiState.Idle)
            flow<UiState> {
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
        is IOException -> Timber.w(cause, "undeliverable network error")
        is InterruptedException -> Unit      // dispose() interrupted a blocking call; expected
        // These are bugs in the app. Let it crash as usual instead of hiding them.
        is NullPointerException, is IllegalArgumentException, is IllegalStateException -> {
            val thread = Thread.currentThread()
            thread.uncaughtExceptionHandler?.uncaughtException(thread, cause)
        }
        else -> Timber.e(cause, "undeliverable Rx error")
    }
}
```

### 4 · Why it was designed this way

Rx is built on one algebraic idea: an observable sequence is the dual of an iterable, so anything you can do to a collection you can do to a stream over time. That is why the operator set is enormous and why it composes — `map`, `flatMap`, `zip`, `combineLatest`, `debounce`, `retryWhen` are all just stream transformations.

It was also designed for **Java 6/7 without language-level suspension**. With no coroutines, the only way to express "await this without blocking" was a callback, so Rx made callbacks composable rather than removing them. Coroutines solve the same problem at the language level: a suspending function *looks* sequential and cancellation is structural. That is the fundamental reason new Kotlin code prefers coroutines and `Flow` — not fashion, but that half of Rx's machinery (chaining, disposal bookkeeping) is subsumed by the language.

The type split — `Observable` (0..n, no backpressure), `Flowable` (0..n, backpressure-aware, `Publisher` from Reactive Streams), `Single` (exactly 1), `Maybe` (0 or 1), `Completable` (0) — encodes cardinality in the type system, which is genuinely more expressive than `Flow` alone.

### 5 · 🏗️ How it works internally

- **Assembly vs subscription.** Building a chain allocates a tree of operator objects; **nothing runs**. Work starts at `subscribe()`, which walks the tree downward creating `Observer`/`Subscriber` nodes and upward wiring `Disposable`s. This assembly/subscription split is why `subscribeOn` affects the *upstream* and `observeOn` affects the *downstream*.
- **Schedulers.** `Schedulers.io()` is an unbounded, growing cached pool; `Schedulers.computation()` is fixed at CPU count; `AndroidSchedulers.mainThread()` (RxAndroid) posts to a `Handler` on the main `Looper`. `subscribeOn` sets where subscription — and therefore the source's work — happens, and only the **first** one in a chain wins. `observeOn` switches the thread for everything below it and may appear many times.
- **Disposal.** `Disposable.dispose()` propagates upstream. Because disposal is manual, every subscription must be tracked — normally in a `CompositeDisposable` cleared in `onCleared()`/`onStop()`. **This is the single largest source of Rx leaks**, and it is exactly what structured concurrency removes.
- **Backpressure.** `Flowable` implements Reactive Streams `request(n)`; `Observable` does not, which is why a fast source into a slow consumer with `Observable` grows an unbounded buffer instead of pushing back.
- **Undeliverable errors.** If an error arrives after disposal there is no `Observer` left to receive it, so RxJava routes it to `RxJavaPlugins.errorHandler` wrapped in `UndeliverableException`. **The default handler rethrows on the scheduler thread and crashes the app.** Every real Rx app must install a global handler.
- **Interop.** `kotlinx-coroutines-rx3` bridges both directions without a rewrite: `Flowable/Observable.asFlow()`, `Single/Maybe/Completable.await()`, and the builders `rxSingle { }`, `rxCompletable { }`, `rxMaybe { }`, plus `Flow.asFlowable()` / `asObservable()`. The bridges are **cancellation-correct in both directions** — cancelling the coroutine disposes the Rx subscription, and vice versa.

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
| "RxJava is dead." | It is maintained: 3.1.12 is the stable version and a 3.1.13 candidate appeared in December 2026. It is *not the default for new Kotlin code*, which is a different statement. |
| "We will move to RxJava 4 when it is out." | Version 4 is planned for April 2027 and is built on Java 26. Its README leaves open whether it will work on Android, and says that version 3 will be supported for a year after that. For an Android app, use the time to move to coroutines. |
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

**Cost to adopt:** do not, for new Kotlin code. **Cost to remove:** high if done at once, because it is in the types of every layer. Low per step with the bridge. The plan below shows the order.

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

## Build & quality tooling as dependencies

Some of the libraries you choose never reach a user. They run while you build. They still deserve the four questions, because everybody on the team waits for them.

### 1 · In one line

**The job:** let a machine say what people would otherwise repeat in every code review: formatting, common mistakes, forbidden imports, unexpected new dependencies. More on the build itself in [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).

### 2 · The problem it solves

A pull request has eleven comments. Seven are about spaces and the order of imports, two about a forgotten `println`, and one asks why the app is 400 KB larger. The eleventh is about the actual change. Everybody is tired by then.

Without tools, four costs are paid again and again in review: **formatting arguments** (nobody's job, everybody's opinion), **the same class of bug repeatedly** (a `TODO()` left in, a hard-coded dispatcher, a `println`), **silent dependency creep** (a transitive bump adds 400 KB and nobody notices), and **architectural erosion** (a UI module importing a data-layer implementation because nothing stopped it).

All four are mechanical. Machines are better than humans at all four, they never get tired, and — critically — a machine's verdict is not a personal criticism, which changes the tone of code review more than any process document.

### 3 · Example

```kotlin
// build.gradle.kts (root) — ktlint runs *through* Spotless, since ktlint has no
// official Gradle plugin. One `spotlessApply` fixes formatting for the whole repo.
plugins {
    id("com.diffplug.spotless") version "<version>"
    id("io.gitlab.arturbosch.detekt") version "<version>"      // 1.23.x; version 2, still alpha, uses dev.detekt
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
        kotlinGradle { target("*.gradle.kts"); ktlint("<version>") }
    }

    // Applied to each module: on the root project alone, detekt would not see the modules' code.
    apply(plugin = "io.gitlab.arturbosch.detekt")
    detekt {
        buildUponDefaultConfig = true
        config.setFrom(rootProject.file("config/detekt.yml"))
        // Freeze existing violations so the gate applies to *new* code only. One file per
        // module: with a shared file each module would overwrite the others' list.
        baseline = file("detekt-baseline.xml")
    }
}
```

```kotlin
// app/build.gradle.kts — dependency-guard turns the resolved tree into a reviewable file.
// `./gradlew dependencyGuardBaseline` regenerates it; CI fails when a PR changes it silently.
plugins {
    id("com.dropbox.dependency-guard") version "<version>"
}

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

### 4 · Why it was designed this way

The design principle across this category is **fail in CI, fix locally, never argue in review**. Each tool takes one class of judgement out of human hands:

- **KSP** replaced annotation processing because KAPT worked by generating Java stubs for every Kotlin file so `javac`-era processors could see them — enormous, wasteful, and blind to Kotlin-specific types. KSP reads Kotlin symbols directly, is incremental, and avoids that step.
- **ktlint** is opinionated **by design**: its pitch is that it requires no configuration, so there is no style debate to have. It is both a linter and a formatter.
- **Spotless** is a *harness*, not a style: it runs formatters (including ktlint) across many file types with one `spotlessApply`/`spotlessCheck` pair, plus licence headers and import ordering.
- **detekt** targets *code smells and complexity*, not formatting — cyclomatic complexity, long parameter lists, swallowed exceptions, forbidden imports.
- **dependency-guard** makes the dependency **tree** a reviewable artifact by snapshotting it to a baseline file, so a transitive change appears as a diff in a pull request instead of as a mystery size regression.
- **Konsist** asserts *architecture* as tests: "classes in `:feature:*` must not import `:data:*:internal`", "every ViewModel name ends in `ViewModel`".

### 5 · 🏗️ How it works internally

**ktlint** — the one to know properly, because it is the most misunderstood entry here.

- **What it is:** an anti-bikeshedding Kotlin linter *with a built-in formatter*. It ships default rule sets and requires no configuration to start.
- **Where it lives now:** the project moved to **`github.com/ktlint/ktlint`** with documentation at **`ktlint.github.io/ktlint/`**, and states it is **no longer affiliated with Pinterest**. Up to version 1.8.0 the Maven group is `com.pinterest.ktlint`. **Version 2.0.0 (December 2026) moved to `io.github.ktlint.core`**, so a tool that looks for updates under the old name will tell you that 1.8.0 is the newest. If you run ktlint through Spotless, check that your Spotless version supports 2.x before you raise the number.
- **How it is configured:** through **`.editorconfig`**, not a bespoke config file — so IDE, CLI and CI agree. The key property is `ktlint_code_style`, which selects `ktlint_official` (the default, most opinionated), `intellij_idea`, or `android_studio`. Individual rules are toggled with `ktlint_<ruleset>_<rule> = disabled`, and standard `.editorconfig` properties (`max_line_length`, `indent_size`, `insert_final_newline`) are honoured.
- **How it runs:** as native binaries or an executable jar, with reporters for `plain`, `json`, `html` and `checkstyle` output. **There is no official Gradle plugin** — the documented routes are the CLI, a Git pre-commit hook, or an integration such as Spotless or a community Gradle plugin. Teams that assume an official plugin exists usually end up with an unmaintained third-party one; running ktlint *through Spotless* is the lower-risk default.
- **Custom rules:** rule sets are pluggable — a rule visits the PSI/AST and emits offsets with messages, and may be auto-correctable.
- **Licence:** MIT.

**The others, concretely:**

| Tool | What it *is* | Mechanism | When to adopt |
|---|---|---|---|
| ✅ **KSP** (KSP2) | Kotlin symbol-processing API for codegen (Room, Hilt, Moshi, Glide, Epoxy) | Reads Kotlin symbols directly through the compiler's analysis API; incremental. (KSP1 was a compiler plugin; KSP2 runs on its own) | Immediately — migrate off KAPT wherever the processor supports it |
| ✅ **ktlint** | Opinionated Kotlin linter **+ formatter** | `.editorconfig`-driven; CLI/jar; pluggable rule sets | Day one of any Kotlin project |
| ✅ **Spotless** | Multi-language format *harness* | Gradle plugin; `spotlessApply` / `spotlessCheck`; delegates to ktlint, google-java-format, prettier… | When you need one command for Kotlin + XML + Markdown + licence headers |
| ✅ **detekt** | Static analysis for smells, complexity, forbidden patterns | Analyses Kotlin PSI (+ optional type resolution); baseline file for legacy debt | Once the codebase is big enough that "we'll catch it in review" stops being true |
| ✅ **dependency-guard** | Dependency-tree **snapshot** | Writes a baseline list per configuration; CI fails on unreviewed drift | Any app where binary size or supply chain matters — so, any app |
| 🟠 **Konsist** | Architecture rules **as unit tests** | Reflection-free static inspection in a JUnit test | Multi-module codebases with layering that reviewers keep having to police |
| ✅ **dependency-analysis** | Finds unused / misdeclared dependencies | Bytecode analysis of what is actually used | Periodically, and before any size-reduction push |

**How they compose without fighting.** Run *formatting* (ktlint via Spotless) as an auto-fix step, *analysis* (detekt) as a report-only-then-fail gate with a baseline for legacy debt, and *snapshots* (dependency-guard) as a review artifact. Enable type resolution in detekt only when you need it — it is far slower because it requires full compilation.

### 6 · ⚠️ Caveats & gotchas

| Gotcha | What actually happens |
|---|---|
| Assuming ktlint has an official Gradle plugin | It does not. Teams adopt an unmaintained third-party plugin and get stuck on an old ktlint. Run it through Spotless or the CLI. |
| Stale `pinterest.github.io` ktlint links | The project moved to `ktlint.github.io/ktlint/`, and from version 2.0.0 the Maven group moved too, to `io.github.ktlint.core`. |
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
| "ktlint is a Pinterest project." | The project states it is **no longer affiliated with Pinterest** and moved to `github.com/ktlint/ktlint`. Version 2.0.0 also changed the Maven group. |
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

Everything between a library's author and your user's phone is its **supply chain**. The job here is to know exactly what is in your app, to notice when it changes, and to be able to take it out.

### 2 · The problem it solves

Two lines for Coil brought 27 libraries. Did you read any of them? Nobody does. But one of them could be taken over tomorrow by someone who publishes version 3.7.1 with an extra feature: reading your users' files.

An ordinary Android app declares perhaps 40 dependencies and ends up with several hundred. Each one can read the user's data, make network calls, and — if it is a Gradle plugin — execute arbitrary code on developer machines and CI runners that hold signing keys and publishing tokens.

Three concrete failure modes recur across the industry: a **compromised or hijacked package** publishing a malicious version under a name you already trust; a **transitive bump** silently changing behaviour, adding a permission, or adding hundreds of KB; and **abandonment**, where a load-bearing dependency stops receiving fixes and you discover it during a `targetSdk` deadline.

### 3 · Example

```kotlin
// settings.gradle.kts — restrict *where* artifacts may come from, and never
// let a plugin silently introduce a new repository at build time.
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        // exclusiveContent works both ways: these groups come from Google and from nowhere else.
        // A plain content { } filter only limits Google's repository; the others could still
        // serve a false androidx artifact.
        exclusiveContent {
            forRepository { google() }
            filter {
                includeGroupAndSubgroups("androidx")
                includeGroupAndSubgroups("com.android")
            }
        }
        // com.google.* is split: Play services and Firebase live here, Dagger and Gson on Central.
        google { content { includeGroupAndSubgroups("com.google") } }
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
./gradlew :app:dependencies --configuration releaseRuntimeClasspath   # the full resolved tree
./gradlew :app:dependencyInsight --dependency okhttp --configuration releaseRuntimeClasspath
./gradlew dependencyGuardBaseline                     # snapshot the tree for review
```

### 4 · Why it was designed this way

Gradle's answer has three separable layers, and understanding which problem each one solves is the whole topic:

| Layer | Answers | Does **not** answer |
|---|---|---|
| **Dependency locking** | "Which *versions* resolve?" — reproducible builds | Whether those artifacts are authentic |
| **Dependency verification** (`verification-metadata.xml`) | "Are these artifacts the *exact bytes* I approved?" — checksums and/or PGP signatures | Whether the code is any good |
| **dependency-guard** | "Did this PR change the tree, and did a human look?" — reviewability | Authenticity or version pinning |

They are complementary. Locking without verification pins you to a version that could be republished; verification without review means you approved bytes nobody read.

The deeper design point is that **`implementation` vs `api` is a supply-chain control, not just a build-speed trick**: `api` leaks a dependency onto every consumer's compile classpath, so removing it later is a breaking change for them. `implementation` keeps the option to swap it out.

### 5 · 🏗️ How it works internally

- **Dependency verification.** `./gradlew --write-verification-metadata sha256 help` generates `gradle/verification-metadata.xml` listing checksums for every resolved artifact. Subsequent builds fail if any artifact's bytes differ. **The trust-on-first-use hazard is real:** the file is generated from whatever is in your caches at that moment, so if the cache was already poisoned you have just blessed the poison. Generate it on a clean machine with an empty cache, and treat every change to that file as a security review, not a chore.
- **Dependency locking.** `dependencyLocking { lockAllConfigurations() }` plus `--write-locks` writes `gradle.lockfile` per project. Later resolutions must produce exactly those versions or fail, which kills the "works on my machine, different transitive on CI" class of bug — especially with dynamic versions or `+` ranges (which you should not use anyway).
- **dependency-guard** snapshots the fully resolved list for a configuration into a checked-in baseline. Because it is a plain text file, a transitive change shows up as a **PR diff a human can review** — the difference between "a version number changed" and "a new artifact from a new group appeared".
- **Dependency insight.** `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath` explains *why* a version won: which module requested it and which constraint or platform forced it.
- **Version catalogs and platforms.** `libs.versions.toml` centralises versions; a Gradle `platform()`/BOM applies aligned constraints across a family (Compose, Firebase, OkHttp). This converts "seventeen files to bump" into one.
- **The Play SDK Index** flags SDK versions that Google has marked as outdated or policy-violating, and Android Studio surfaces those warnings inline in the build file — a free external signal about a dependency's health.
- **Configuration cache and plugin trust.** A build plugin runs with your credentials at configuration time. Prefer plugins from the version catalog with pinned versions, avoid `buildscript` blocks pulling dynamic versions, and be aware that a compromised plugin is a far worse outcome than a compromised runtime library.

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
| Dependency locking | The same versions on every machine and in CI | Lockfiles to update; friction on every legitimate bump |
| dependency-guard baseline | Tree changes become reviewable PR diffs | Only works if reviewers actually read the diff |
| Version catalog + BOMs | One place to bump; aligned families | Indirection; a BOM can still be overridden by another constraint |
| Repository content filtering (`exclusiveContent`) | Another repository cannot serve `androidx.*` | Filters need maintenance as groups are added |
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

## Exercises

**1. The helpful logger.** A colleague wants to add a library with 9,000 stars that "makes logs prettier". It has one maintainer, its last release was 20 months ago, and adding it brings three new modules, one of them a `ContentProvider`. Go through the four questions. What do you answer, and what would change your mind?

<details>
<summary>Answer</summary>

*Job:* nicer log output. Android Studio's Logcat already colours and filters, and Timber decides where messages go, so the need is small. *Choices:* do nothing, or twenty lines in your own Timber `Tree`. *Alive?* Stars tell you about the past; one person and 20 months of silence tell you about the future. It may be finished, as Timber is, but then it should not need a provider. *What comes in:* a `ContentProvider` runs before your app's own code at every start, in release builds as well unless it is a debug dependency. *Removal:* depends on whether its functions are called everywhere.

Answer no. It could become a yes if it were used through `debugImplementation` only and did something the twenty lines do not.

</details>

**2. Where did it come from?** After a merge, the release APK has a new permission, `ACCESS_NETWORK_STATE`. Nobody added it. How do you find the library, and what are your three options?

<details>
<summary>Answer</summary>

Build the merged manifest and look at the merge report, `app/build/outputs/logs/manifest-merger-<variant>-report.txt`. It names the file that each element came from. Then ask Gradle why that library is there: `./gradlew :app:dependencyInsight --dependency <name> --configuration releaseRuntimeClasspath`.

Options: accept it, because the library needs it (Media3 uses it to notice that the network came back); remove it with `<uses-permission android:name="…" tools:node="remove"/>` after checking what the library does without it; or remove or replace the library. A comparison of merged manifests in your build server would have shown it in the pull request.

</details>

**3. The surprising upgrade.** You added a chart library, and now a test about coroutine timing fails. No coroutine line was touched. Explain how that can be, and what you would do.

<details>
<summary>Answer</summary>

The chart library asks for a newer coroutines version, and Gradle gives the highest requested version to everybody. (In the measurement above, Vico moved coroutines from 1.9.0 to 1.11.0.) `dependencyInsight --dependency kotlinx-coroutines-core` shows who asked for what.

Usually the right answer is to declare the newer version yourself in the version catalog and repair the test, which probably depended on an accident of timing. Forcing the old version with a `strictly` constraint is possible, but then the chart library runs with a version its authors never tested.

</details>

**4. Say goodbye.** Your app still has RxJava in 300 files, ThreeTenABP in 40 and Stetho in 2. Put them in the order in which you would remove them, with a reason for each.

<details>
<summary>Answer</summary>

Stetho first: two files, archived, no function that Android Studio lacks, and a debug server that could one day end up in a release. ThreeTenABP next: archived, and mostly a change of imports, with one risk to test (formatting and time zones). RxJava last and never in one go: it works and is maintained. New code uses coroutines, the bridge `kotlinx-coroutines-rx3` connects them, and you convert one repository at a time, starting with those that nothing else depends on.

The order follows from cost and risk, not from which one annoys you most.

</details>

**5. Measure something.** Take an app of your own. Choose the dependency you think is the largest and the one you think is the smallest. For each, find the number of modules it brings, what it adds to the manifest, and the size of the release APK without it. Where was your guess wrong?

<details>
<summary>How to do it, and what people often find</summary>

`./gradlew :app:dependencies --configuration releaseRuntimeClasspath` before and after removing the line; compare the two lists. For the manifest, open `AndroidManifest.xml` in Android Studio and choose the *Merged Manifest* tab, which names the library each entry came from; compare permissions, providers, services and receivers for the release variant both ways. For the size, build the release variant both ways and compare the APKs, or open both in *Build ▸ Analyze APK* and use *Compare with previous APK*. To make it compile without the library, comment out the calls or replace them with `TODO()`.

A common surprise is that removing a line changes nothing, because another library still brings the same code. That one was never yours to remove alone. Another is that the largest item is not a library at all but pictures.

</details>

---

## Precise definitions

For looking a word up, and for the pairs that are easy to mix up.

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

- **4 · Your barcode scanner reads one code and then never another. The preview still moves. Diagnose it.**
  Almost certainly a missing `imageProxy.close()`. The analyzer holds images from a small, fixed pool; with `STRATEGY_KEEP_ONLY_LATEST` the pipeline is effectively one-deep, so an unclosed proxy means no buffer is available and frame delivery stops. The moving preview tells you that the camera itself is fine. If the preview had frozen as well, you would suspect the blocking mode. Fix: `close()` on every path including exceptions: in a `finally` when the analysis is synchronous, in the completion listener when it is not (as with ML Kit). The related trap is `STRATEGY_BLOCK_PRODUCER`, which blocks the **camera device** rather than just the analysis queue — so a slow analyzer stalls the bound `Preview` as well.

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

- 🔴 **Check AndroidX and the platform first.** If the platform solution exists and does not clearly lose, use it. It is free, tested against each new Android version, and will probably outlive a third-party choice.
- 🔴 **Measure binary cost after R8, never from the JAR size.** Build a release APK with and without the dependency and compare DEX in APK Analyzer.
- 🔴 **Verify status before asserting it.** Archived is a checkable GitHub flag. Stetho, Flipper and ThreeTenABP are archived; treat "maintenance mode" claims about anything else as unverified until checked.
- 🔴 **Never ship debug tooling in release.** Chucker and LeakCanary go in `debugImplementation`; Chucker's no-op artifact goes in `releaseImplementation`. Verify by searching a **release** APK's DEX for their package names.
- 🔴 **Gate `HttpLoggingInterceptor` at `BODY` level to debug builds only** — it writes tokens and personal data to the log, which ends up in bug reports and on any computer the phone is connected to.
- 🔴 **Always `close()` an `ImageProxy`**: in a `finally`, or in the completion listener if the analysis is asynchronous. One missed close stalls the whole CameraX analysis pipeline.
- 🔴 **Run background playback in a `MediaSessionService`** with `FOREGROUND_SERVICE_MEDIA_PLAYBACK` and `foregroundServiceType="mediaPlayback"`. Follow the documented release order: release the player, then the session.
- 🔴 **Use `implementation` by default; `api` only when the type is genuinely in your public API.** In a published library, every `api` entry is a permanent compatibility promise.
- 🔴 **Never trust the device clock** for trials, licensing or rate limits, and never use the wall clock to measure elapsed time — use `SystemClock.elapsedRealtime()` or a monotonic `TimeSource`.
- 🔴 **Legal-review any GPL/AGPL dependency** before it enters a closed-source app. Apache-2.0, MIT and BSD are the routine-safe cases; copyleft obligations are inherited transitively.
- 🔴 **No dynamic versions (`1.+`, `latest.release`) in a release build.** They make the build irreproducible and let anyone who can publish a higher version number into your APK.
- 🟠 **Wrap every non-trivial dependency behind an interface you own**, so replacing it is a module change rather than a rewrite. Apply the "can I delete this in a year?" test before adopting.
- 🟠 **Prefer `ActivityResultContracts.PickVisualMedia` over storage permissions.** It usually removes `READ_MEDIA_*` entirely — better UX, less data access, one less Play declaration.
- 🟠 **Audit for Accompanist on every Compose upgrade.** Most modules graduated or were removed, and an old module can break at run time on a newer Compose.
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

You can now say what a library is for, what it brings with it and how you would get rid of it, before you add it. The next chapter takes a decision of the same kind, only larger: sharing your own code with other platforms and devices.

---

**Previous:** [← 20 · Firebase & Google Play Services](20-firebase-and-play-services.md) · **Index:** [README](README.md) · **Next:** [22 · Kotlin Multiplatform, Form Factors & On-Device AI →](22-kmp-and-beyond.md)
