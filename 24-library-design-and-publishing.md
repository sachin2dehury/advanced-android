# 24 · Library & API Design, AAR & Maven Publishing

> When you change your own app, you change every caller in the same edit. When you change a library, the callers are in other people's builds, already compiled, and you cannot reach them. Almost everything in this chapter follows from that.

You need Kotlin classes, visibility and default arguments ([01](01-kotlin-language-deep-dive.md)) and the idea of a Gradle module ([09](09-architecture-and-modularization.md)). For the build files it helps to have read [16](16-gradle-build-r8-delivery.md), but each line used in the first example is explained here.

1. **Start here:** [one class becomes a published library, and an update breaks its users](#-beginner-mental-model--60-second-intuition)
2. **Designing it:** [Why libraries are different](#why-library-design-is-different) · [API design](#api-design-principles) · [Changes that break users](#a-binary-compatibility-break-gallery) · [Catching them in CI](#enforcing-compatibility-mechanically) · [Deprecation](#deprecation-policy) · [Versions](#versioning--release)
3. **Packaging it:** [Inside an AAR](#the-aar-format--anatomy) · [What it does to the app that uses it](#aar-consumption) · [AAR, JAR, prefab or KMP](#aar-vs-jar-vs-prefab-vs-kmp-artifacts) · [Trying it locally](#local-consumption-for-testing)
4. **Releasing it:** [Maven publishing](#maven-publishing-end-to-end) · [Repositories](#repositories) · [A complete release](#a-complete-worked-publication) · [Exercises](#exercises)
5. **Special subjects:** [Lint rules](#shipping-a-custom-lint-rule-with-your-library) · [Running a library as a product](#library-engineering-practices) · [Multiplatform](#kmp-publishing) · [Design systems](#design-system-libraries-specifically)

For looking things up: [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading,** do part 1, then the opening and the example of each topic in parts 2 and 4. That is enough to publish a small Kotlin library. Read part 3 when your library contains Android resources or a manifest, and part 5 when you need it.

Checked in December 2026 with Kotlin 2.5.0, Gradle 9.9.4, Android Gradle Plugin (AGP) 9.5.3 and the publishing plugin from vanniktech 0.37.0. The plain Kotlin examples and every error message in part 1 were run on a computer with Java 21. The Android build files were checked against the documentation and were not built.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The class that everybody copies

Your app retries failed requests. If it retried immediately, a server in trouble would get even more traffic, so it waits half a second, then one second, then two, up to a limit. This is called *exponential backoff*, and one small class works it out:

```kotlin
class Backoff(val firstDelayMillis: Long, val maxDelayMillis: Long) {
    fun delayMillis(attempt: Int): Long {
        var delay = firstDelayMillis
        repeat(attempt - 1) { delay = minOf(delay * 2, maxDelayMillis) }
        return delay
    }
}
```

A colleague copies the file into a second app, and a third team copies it from there. Then someone finds a mistake: with a very large limit, `delay * 2` can overflow into a negative number. You correct your copy. The other two still have the mistake, and nobody remembers where they are.

A **library** solves this. It is compiled code with a name and a version, stored in one place from which any project can fetch it. The other teams write one line in their build file and receive your correction by changing a number.

The rest of this section turns `Backoff` into such a library and then ships an update that crashes somebody else's app.

### Step 1: decide what you are promising

In your own app you can rename a property and the compiler shows you every place to change. Once strangers use the class, a rename breaks their code. So before publishing, look at everything they could use and ask whether you want to support it for years.

Kotlin makes declarations public unless you say otherwise. Above, both constructor values are readable from outside, although no caller needs them. If somebody uses them, you can never store the delays differently. **Explicit API mode** is a compiler setting that refuses any public declaration without the word `public` and a written type, so nothing becomes a promise by accident:

```kotlin
package com.example.backoff

/**
 * Works out how long to wait before trying a failed request again.
 */
public class Backoff(
    private val firstDelayMillis: Long,
    private val maxDelayMillis: Long,
) {
    init {
        require(firstDelayMillis > 0) { "firstDelayMillis must be positive" }
        require(maxDelayMillis >= firstDelayMillis) { "maxDelayMillis must not be below firstDelayMillis" }
    }

    /** Returns the wait before try number [attempt]. The first retry is attempt 1. */
    public fun delayMillis(attempt: Int): Long {
        require(attempt >= 1) { "attempt starts at 1" }
        var delay = firstDelayMillis
        repeat(attempt - 1) {
            if (delay > maxDelayMillis / 2) return maxDelayMillis
            delay *= 2
        }
        return delay
    }
}
```

What others may use is now one constructor and one function. Together they are the library's **API** (application programming interface). The comments in `/** … */`, called KDoc, are part of it: "the first retry is attempt 1" is a promise that the types cannot express.

### Step 2: write the promise down where a tool can compare it

The project is an ordinary Kotlin project for Gradle, without Android. In Android Studio or IntelliJ IDEA you can create an empty Gradle project, which also brings the start script `gradlew`. These are the files:

```text
backoff/
  settings.gradle.kts      one line: rootProject.name = "backoff"
  gradle.properties        VERSION_NAME=1.0.0
  build.gradle.kts         shown below
  src/main/kotlin/com/example/backoff/Backoff.kt
  src/test/kotlin/com/example/backoff/BackoffTest.kt
```

The first part of the build file concerns the API:

```kotlin
// build.gradle.kts
plugins {
    kotlin("jvm") version "2.5.0"
    id("com.vanniktech.maven.publish") version "0.37.0"   // used in step 3
}

repositories { mavenCentral() }
dependencies { testImplementation(kotlin("test")) }

kotlin {
    explicitApi()
    @OptIn(org.jetbrains.kotlin.gradle.dsl.abi.ExperimentalAbiValidation::class)
    abiValidation()
}
```

`abiValidation()` adds two Gradle tasks. `./gradlew updateKotlinAbi` lists the public surface in a text file, which you commit:

```text
public final class com/example/backoff/Backoff {
	public fun <init> (JJ)V
	public final fun delayMillis (I)J
}
```

This is how the *compiled* class looks from outside, so the names are those of the Java virtual machine. `<init>` is the constructor. The letters are types: `(JJ)V` takes two `Long`s and returns nothing (V for void), and `(I)J` takes an `Int` and returns a `Long`. The part from the bracket on is called the **descriptor**. Keep it in mind, because it is about to matter.

The second task, `./gradlew checkKotlinAbi`, compares the current code with that file and fails if they differ. It also runs as part of `./gradlew check`.

### Step 3: give it a name, a version and an owner

Anyone who wants the library must be able to say exactly which one. Three words do that, separated by colons, and they are called its **coordinates**:

```text
io.github.exampleorg : backoff : 1.0.0
group                  artifact  version
```

The group says who publishes it. It has to be something you can prove you own: a domain name written backwards, or `io.github.` followed by your GitHub account name. The rest of the build file states this and some facts about the project:

```kotlin
mavenPublishing {
    publishToMavenCentral()
    signAllPublications()
    coordinates("io.github.exampleorg", "backoff", providers.gradleProperty("VERSION_NAME").get())
    pom {
        name.set("Backoff")
        description.set("Works out how long to wait before retrying a failed request.")
        url.set("https://github.com/exampleorg/backoff")
        licenses { license {
            name.set("The Apache License, Version 2.0")
            url.set("https://www.apache.org/licenses/LICENSE-2.0.txt")
        } }
        developers { developer { id.set("exampleorg"); name.set("Example Org") } }
        scm {
            url.set("https://github.com/exampleorg/backoff")
            connection.set("scm:git:https://github.com/exampleorg/backoff.git")
            developerConnection.set("scm:git:ssh://git@github.com/exampleorg/backoff.git")
        }
    }
}
```

The version comes from outside, from a line `VERSION_NAME=1.0.0` in `gradle.properties`, so that a release does not require editing code. The `pom` block fills in a small XML file, the **POM** (Project Object Model), which travels with the library. It says what the library is, under which licence it may be used, where its source is (`scm`, source code management) and which other libraries it needs.

`signAllPublications()` adds a **signature** to every file. You hold a pair of keys. The private one, which you never share, produces the signature; the public one, which you upload to a public key server, lets anyone check that the file came from you and was not changed. A tool called GPG makes such a pair, and [a complete release](#a-complete-worked-publication) shows the commands. If the key is missing, the build stops with `Cannot perform signing task ':signMavenPublication' because it has no configured signatory`. That is what you want: an unsigned release would be refused later anyway.

### Step 4: rehearse in a folder

A **repository** is a place where build tools look for libraries. The best known is **Maven Central**, which Gradle projects can use by writing `mavenCentral()`. What you publish there can never be changed or removed, so practise first. A repository can also be an ordinary folder:

```kotlin
publishing { repositories { maven { name = "Rehearsal"; url = uri(rootDir.resolve("../repo")) } } }
```

Running `./gradlew check publishAllPublicationsToRehearsalRepository` produced this, shortened:

```text
io/github/exampleorg/backoff/1.0.0/
  backoff-1.0.0.jar             the compiled code (2,054 bytes)
  backoff-1.0.0-sources.jar     the source, so that users can read it in their editor
  backoff-1.0.0-javadoc.jar     the documentation
  backoff-1.0.0.pom             name, licence, dependencies
  backoff-1.0.0.module          the same dependencies in more detail, for Gradle
  …and for each file an .asc (signature) and an .md5 and .sha1 (checksums)
```

A **checksum** is a short number calculated from a file's contents. If a download is damaged, the numbers do not match.

Now use the library as a stranger would, from a *different* project that knows only the folder:

```kotlin
repositories { maven(uri("../repo")); mavenCentral() }
dependencies { implementation("io.github.exampleorg:backoff:1.0.0") }
```

`println(Backoff(500, 10_000).delayMillis(3))` prints 2000. If something is missing from the package, you find out here, where a mistake costs nothing.

### Step 5: release it

The real release goes to Maven Central. You create an account in its web portal, prove that you own the group name, and create an access token. Then `./gradlew publishToMavenCentral` uploads the same files. Central checks them (signatures, checksums, required POM fields, sources and documentation) and shows the result. Until you press **Publish**, you can still throw the upload away. After that, `1.0.0` means these exact bytes for ever.

In practice a build server does this when you push a version tag, so that no release depends on the state of someone's laptop.

### Step 6: the update that breaks a stranger

`Backoff` is a success. One company, call it PhotoSDK, builds its photo upload library on it. Many apps use PhotoSDK without knowing that `backoff` is inside.

Then a user has a good suggestion. If a thousand phones lose the connection together, they all retry at the same moments. A little randomness, called *jitter*, would spread them out. You add a parameter with a default value, so that existing calls keep working:

```kotlin
public fun delayMillis(attempt: Int, jitter: Double = 0.0): Long {
    require(jitter in 0.0..1.0) { "jitter must be between 0.0 and 1.0" }
    val full = fullDelayMillis(attempt)               // the calculation from before
    return full - (full * jitter * Random.nextDouble()).toLong()
}
```

Every call in your tests compiles without a change. The tests pass. Suppose you publish it as `1.1.0`.

An app that uses both PhotoSDK and `backoff` moves to `1.1.0`. Its own code is fine. Then PhotoSDK uploads a picture:

```text
app itself: 2000
Exception in thread "main" java.lang.NoSuchMethodError: 'long com.example.backoff.Backoff.delayMillis(int)'
	at com.example.photosync.PhotoSync.plan$lambda$0(PhotoSync.kt:7)
```

The app's developers did not touch that code, and neither did PhotoSDK. What happened?

```mermaid
flowchart LR
    App["App<br/>compiled today"] -->|"asks for 1.1.0"| B["backoff 1.1.0<br/>has delayMillis(I, D)"]
    App --> P["PhotoSDK<br/>compiled last year"]
    P -->|"asks for 1.0.0, receives 1.1.0"| B
    P -.->|"looks for delayMillis(I)"| X["not there"]
```

An app contains only one version of each library. PhotoSDK asked for `1.0.0` and the app for `1.1.0`, so Gradle took the newer one for both. PhotoSDK was *compiled* against `1.0.0`, and its compiled code contains the instruction "call the method `delayMillis` with the descriptor `(I)J`". The new version has a method that takes an `Int` and a `Double`, `(ID)J`. When Kotlin compiles a call that leaves an argument out, it writes the longer call for you. But nobody compiled PhotoSDK again. So the method it looks for does not exist.

Two words name the difference. The change kept **source compatibility**: code that uses the library still compiles. It destroyed **binary compatibility**: code that was *already* compiled no longer runs. The set of methods and descriptors that compiled code depends on is the **ABI**, the application binary interface. You wrote it down in step 2.

And that file would have caught the mistake. This is what `./gradlew check` says about the change:

```diff
 public final class com/example/backoff/Backoff {
 	public fun <init> (JJ)V
-	public final fun delayMillis (I)J
+	public final fun delayMillis (ID)J
+	public static synthetic fun delayMillis$default (Lcom/example/backoff/Backoff;IDILjava/lang/Object;)J
 }
```

A line with a minus is something that existing programs may be looking for and will not find.

### Step 7: repair it

Give the old method back, next to the new one, and have it call the new one:

```kotlin
/** Returns the full wait before try number [attempt]. The first retry is attempt 1. */
public fun delayMillis(attempt: Int): Long = delayMillis(attempt, jitter = 0.0)

public fun delayMillis(attempt: Int, jitter: Double = 0.0): Long { /* as above */ }
```

A call with one argument now goes to the first function, which matches exactly. Then why keep the default value in the second? Because `1.1.0` is already published. Whoever compiled `delayMillis(3)` against it has a call to `delayMillis$default` in the program, and that method exists only while there is a default. A repair must not break the users of the faulty version.

Compared with `1.0.0`, lines are added and none is removed:

```diff
 	public final fun delayMillis (I)J
+	public final fun delayMillis (ID)J
+	public static synthetic fun delayMillis$default (Lcom/example/backoff/Backoff;IDILjava/lang/Object;)J
```

The check still fails, because it reports *every* difference. That is your cue to read it, agree that it only adds, and accept it with `./gradlew updateKotlinAbi`. The new file goes into the same commit, where a reviewer sees it too.

You cannot replace `1.1.0`, so you publish `1.1.1`. With `1.1.1`, the old PhotoSDK works again, and so does an app that was compiled against `1.1.0` and not built again. Both were tried. Since Kotlin 2.5 the compiler can also write the old method for you, if you mark the new parameter with `@IntroducedAt("1.1.0")`.

What about the number? A widespread convention, **semantic versioning**, gives the three parts a meaning. The last grows for corrections, the middle one for additions that break nobody, and the first when existing users must change something. `1.1.0` claimed to break nobody and was wrong. The number is only as good as the check behind it.

### What you have, and where each part goes next

| Step | The fault it prevents | Read more |
|---|---|---|
| Keep the public part small | You can never change what others use | [API design](#api-design-principles) |
| Commit the list of public methods | A break that looks harmless in review | [Catching breaks in CI](#enforcing-compatibility-mechanically) |
| Name, version, description, signature | Nobody knows what it is or who made it | [Maven publishing](#maven-publishing-end-to-end) |
| Rehearse with a separate project | A faulty release that lasts for ever | [Trying it locally](#local-consumption-for-testing) |
| Release from a tag | Bytes that nobody can reproduce | [A complete release](#a-complete-worked-publication) |
| Keep the old method | `NoSuchMethodError` in a stranger's app | [Changes that break users](#a-binary-compatibility-break-gallery) |

Not everything should become a library. If both users are in the same Git repository, a shared Gradle module gives you the reuse and lets you change all callers at once. Publish when the users build and release separately from you.

`Backoff` is pure Kotlin. If a library also contains a screen, a colour or a permission, it is packaged differently, as an Android archive. Part 3 of this chapter deals with that. The ideas above stay the same.

---

## Why library design is different

In your own app, renaming `delayMillis` to `waitMillis` takes a minute. The editor changes nine callers, you build, and it is done. In a published library the same rename is a release that some users cannot take: their code, and the code of every library built on yours, still says `delayMillis`.

Four habits that are harmless in an app cause trouble in a library: leaving things public, offering a `data class`, publishing a constant with `const val`, and leaving a class open for inheritance. The example below shows them side by side with safer versions.

### 1 · In one line

A library's public API is a promise to code you cannot see or change, so every name you publish by mistake stays with you and your users for years.

### 2 · The problem it solves

Before libraries were treated as products, Android teams shipped "shared modules" with app-module habits: `public` by default, `data class` everywhere, constants as `const val`, renames whenever a name felt wrong. Two episodes show the cost. The support library had a `Fragment` class of its own beside the platform's class of the same name. They were unrelated types, and code written for one could not take the other. The 2018 `android.support` → `androidx` migration required an IDE-driven rewrite of every import in every app *and* every third-party SDK, because a package move is simultaneously a source and a binary break with no bridge.

### 3 · Example

```kotlin
// ❌ App-module habits, published. Every line here is a future incident.
package com.example.sync

data class SyncConfig(                       // data class → copy/componentN are ABI forever
    val intervalMinutes: Int,
    val wifiOnly: Boolean,
)

object SyncDefaults {
    const val INTERVAL_MINUTES = 30          // inlined into every caller's bytecode
}

open class SyncEngine(private val context: Context) {   // open → subclasses become ABI
    fun start(config: SyncConfig) { /* ... */ }
}
```

```kotlin
// ✅ Library habits. Same capability, evolvable surface.
package com.example.sync

public interface SyncEngine {                 // interface: implementation stays swappable
    public fun start(config: SyncConfig)
}

/** @param context any [Context]; the application context is retained, never yours. */
public fun SyncEngine(context: Context): SyncEngine =
    RealSyncEngine(context.applicationContext)

internal class RealSyncEngine(private val appContext: Context) : SyncEngine {
    override fun start(config: SyncConfig) { /* ... */ }
}

public class SyncConfig private constructor(
    public val intervalMinutes: Int,
    public val wifiOnly: Boolean,
) {
    public class Builder {
        private var intervalMinutes: Int = defaultIntervalMinutes
        private var wifiOnly: Boolean = true
        public fun intervalMinutes(value: Int): Builder = apply { intervalMinutes = value }
        public fun wifiOnly(value: Boolean): Builder = apply { wifiOnly = value }
        public fun build(): SyncConfig = SyncConfig(intervalMinutes, wifiOnly)
    }
}

/** Non-`const` so a value change reaches callers that do not recompile. */
public val defaultIntervalMinutes: Int = 30
```

### 4 · Why it was designed this way

The forcing constraint is **the absence of a global recompile**. On a monorepo you can change any signature because a build fixes every caller atomically. Once bytes leave your build, the set of callers is unbounded and unversioned: apps pinned to your 1.2.0 for two years, other SDKs that embed you transitively, Java call sites, R8 configurations, apps that support Android versions back to API 23 and apps that start at API 30. Android amplifies this because five independent pressures land in the *consumer's* budget, not yours.

(The first column uses the five pressures from [chapter 00](00-introduction.md#the-five-forces-that-shaped-every-android-api).)

| Force | Library-specific pressure | Concrete failure |
|---|---|---|
| Memory pressure | Your heap is charged to their process and their crash dashboard. | An image SDK's in-memory bitmap cache sized as a fraction of `Runtime.maxMemory()` OOMs on a 2 GB device the SDK author never tested. |
| Frame deadline (16.6 ms) | Your code runs inside their draw and startup path. | A Composable that allocates a lambda per recomposition turns a 60 Hz list into a jank report the app team cannot explain. |
| Process lifecycle | Your state can be destroyed between two calls. | An auth SDK caching a token only in memory silently re-authenticates after every process death, tripling login-endpoint traffic. |
| Security sandbox | Your manifest entries become their permissions and their Play review. | An analytics AAR merging `<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION"/>` into the app's manifest, triggering a Data-safety declaration the app never intended. |
| Fragmentation | AGP, Kotlin, R8, minSdk, JVM target, and Java-vs-Kotlin all vary per consumer. | A `public inline fun` that calls an API added in API 31 compiles in your module and crashes on the consumer's API 26 device, because inlining copies the call into *their* bytecode. |

### 5 · 🏗️ How it works internally

The mechanism behind the `NoSuchMethodError` of the first example is the *constant pool*, a table at the start of every compiled class that lists the names it uses. When a consumer compiles `client.track("checkout")`, `kotlinc` does not record "call something named track". It emits a `CONSTANT_Methodref_info` entry naming the **owner** (`com/example/AnalyticsClient`), the **name** (`track`), and the **descriptor** (`(Ljava/lang/String;)V`). D8, the tool that turns classes into Android's dex format, carries that triple into the dex file's method table. At install/run time ART resolves that exact triple against whatever `classes.dex` is present.

Three consequences follow directly and explain almost every rule in this chapter:

1. **The descriptor includes the return type.** `(Ljava/lang/String;)Lcom/example/User;` and `(Ljava/lang/String;)Ljava/lang/Object;` are different methods to the JVM even though Kotlin sees one function. Changing the return type of a standalone/non-bridged method — widening *or* narrowing — is a binary break. A covariant override is the exception when the compiler emits a synthetic bridge preserving the inherited descriptor.
2. **Kotlin's sugar is compiled into extra real methods.** Default arguments become a `name$default` synthetic with an `int` bitmask; `data class` becomes `componentN` + `copy` + `copy$default`; a `val` becomes `getX()`. Those generated members are as much ABI as anything you typed.
3. **`const val` is not a member reference at all.** It is copied as a literal into the caller's constant pool (JVMS constant-value inlining). Updating the library cannot update a caller that never recompiles.

Meanwhile Gradle resolves *which* bytes to hand ART. Your publication's `.module` metadata declares variants with attributes (`org.gradle.usage`, `org.jetbrains.kotlin.platform.type` and, if you publish several build variants, `com.android.build.api.attributes.BuildTypeAttr`), and the consumer's compile/runtime classpaths request matching attributes. Get the metadata wrong and the consumer either fails resolution or silently links a variant you never tested.

### 6 · ⚠️ Caveats & gotchas

- **`public inline fun` inlines your body into the consumer's bytecode.** Changing the body is a behavioural break for anyone who does not recompile, and any `@RequiresApi` call inside it becomes *their* crash. Prefer non-inline for public API unless the reified type parameter or lambda-inlining is the point.
- **A sample app proves one thing only: one source-compatible consumer.** It does not exercise ABI, Gradle metadata, R8, Java call sites, an older Kotlin compiler, or resource merging into a project that already has your resource names.
- **Manifest entries in your AAR are not advisory.** `<uses-permission>`, `<queries>`, exported components and `android:allowBackup` all merge into the consumer's app and can change their Play Console declarations.
- **Transitive `api` dependencies are part of your contract.** If a public signature mentions `okhttp3.HttpUrl`, you have published OkHttp's major version as part of your API.
- **`internal` is not private at the JVM level.** Kotlin name-mangles internal members (`foo$library_release`) but they remain `public` in bytecode, so Java consumers can call them and R8 will not remove them just because you said `internal`.

### 7 · 🧠 Misconceptions

- *"If it compiles in the sample app, it is safe to publish."* Compilation exercises source compatibility for one consumer configuration. `NoSuchMethodError` and `AbstractMethodError` only surface for consumers who **do not** recompile — which is precisely the population your sample cannot represent.
- *"Semantic versioning protects my users."* SemVer is a labelling convention, not a mechanism. It protects users only if a tool proves the label. Without an ABI check in CI, "1.2.1" means "somebody thought this was a patch".
- *"Kotlin's `internal` makes a member unreachable."* It hides it from Kotlin callers and from the ABI dump. In the bytecode it is a public method with a changed name (`hid$library`), which Java code can call. Treat it as unsupported, not as protected.
- *"Only removals break binaries."* Adding an abstract method to an interface breaks every existing implementer, and adding a defaulted parameter *removes* the old descriptor. Additions break things routinely.

### 8 · ✅❌ Pros & cons

Treating a module as a published library rather than an in-repo module:

| Dimension | Published library | In-repo module | Real cost |
|---|---|---|---|
| Change velocity | Every public change costs an ABI review | Rename freely; the compiler fixes callers | A short extra CI task; real review time for a genuine API change |
| Build time (consumer) | Prebuilt AAR from cache: no compile | Full source compile in every consumer build | An AAR consumed from a repo skips Kotlin compilation entirely; a composite build does not |
| Binary size (consumer) | Whole library on classpath; R8 must prove code dead | Only referenced code ever exists | Broad keep rules in the library stop R8 from removing unused code |
| Blast radius of a mistake | Unbounded; a bad 1.2.0 lives on Central forever | One repo, one revert | Central coordinates are immutable — the only fix is a new version |
| Testability | Forced: you must consume your own artifact | Optional | One extra consumer fixture project |
| Coordination | Independent release train | Atomic with the app | A cross-module API change becomes a two-release dance |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Use instead when |
|---|---|---|
| Code shared by ≥2 apps in different repos or release trains | Publish a versioned library | Both apps ship from one repo — use a Gradle project dependency; you keep atomic refactors |
| Code shared by ≥2 modules in one repo | Gradle project dependency (`implementation(project(":core:sync"))`) | You genuinely need independent versioning — then publish |
| A public/OSS SDK | Full treatment: `explicitApi()`, ABI gate, deprecation policy, Central publication | It is an internal prototype — publish `-SNAPSHOT` to an internal repo and skip the policy weight |
| Vendor-facing SDK consumed by Java apps | Library discipline plus explicit Java interop review | Consumers are Kotlin-only *and* in your org — you can lean on suspend/Flow without bridges |
| Design system | Library **plus** visual/accessibility contracts (see [Design-system libraries specifically](#design-system-libraries-specifically)) | The components are app-specific and never reused |

### 10 · 🔍 How to observe it

```bash
# What did you actually publish? (ABI, not intent)
./gradlew :library:updateKotlinAbi && cat library/api/library.api

# What does the consumer's compile classpath see from you?
./gradlew -p test-consumer dependencies --configuration releaseCompileClasspath

# What does the AAR really contain?
unzip -l library/build/outputs/aar/library-release.aar

# What did your manifest merge into the consumer?
./gradlew -p test-consumer processReleaseMainManifest
cat test-consumer/build/outputs/logs/manifest-merger-release-report.txt
```

`javap -p -c` on the extracted `classes.jar` shows the real descriptors, including `$default` synthetics — the ground truth when an ABI question is contested.

### 11 · 📚 References

- Kotlin — *Backward compatibility guidelines for library authors* (defines binary/source/behavioural precisely): <https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html>
- AndroidX API guidelines (the `index.md`, `kotlin.md`, `deprecation.md`, and `compat.md` pages in this directory): <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/>
- Android developers — *Create an Android library*: <https://developer.android.com/studio/projects/android-library>
- Related chapters: [09 · Architecture & modularization](09-architecture-and-modularization.md) for module boundaries; [16 · Gradle, build, R8 & delivery](16-gradle-build-r8-delivery.md) for the build side.

---

## API design principles

Your next library takes payments. Before you write any class, write the lines that you would like its *user* to write:

```kotlin
val checkout = PaymentClient.create(applicationContext, PaymentEnvironment.Production, tokenProvider)
val session = checkout.createSession(PaymentRequest(amount = Money.cents(1_299, CurrencyCode.USD)))
```

Read them as a stranger. Can you guess what each part does? Could you call them with the arguments in the wrong order? What happens when the network fails? Changing the answer costs nothing today and a great deal after the release. Only then write the types that make these two lines work, and keep everything else private.

A few tools appear in this topic. A **factory function** is an ordinary function that creates an object, such as `create` above. It lets you return an interface and keep the real class hidden. A **builder** is a helper object that collects settings one call at a time and produces the finished object at the end. A **sealed** type has a fixed list of subtypes, so a `when` can cover all of them.

### 1 · In one line

Write the lines your user will write, then publish the least that makes them work. Every public name is something you have to keep, and the easiest API to change is the one you never published.

### 2 · The problem it solves

APIs designed implementation-out are the historical failure mode. The pre-`androidx` `AsyncTask` exposed three generic parameters and left its lifetime to the caller, so an inner task that outlived its screen kept the `Activity` in memory. The original `HttpClient`/`HttpURLConnection` split forced callers to know which one their API level preferred. `SQLiteOpenHelper` made `onUpgrade` an override on an open class, so every consumer's schema logic became a subclass of a framework type they could not evolve. In each case the API mirrored the implementation's structure instead of the caller's task, and there was no way back without a breaking change.

Designing from the call site inverts this: you write the five lines you *want* a consumer to write, and only then decide what types must exist.

### 3 · Example

```kotlin
// STEP 1 — write the README before the implementation.
val checkout = PaymentClient.create(
    context = applicationContext,
    environment = PaymentEnvironment.Production,
    tokenProvider = secureTokenProvider,
)
val session: PaymentSession = checkout.createSession(
    PaymentRequest(amount = Money.cents(1_299, CurrencyCode.USD)),
)
```

```kotlin
// STEP 2 — the smallest surface that supports that call site.
package com.example.payments

// build.gradle.kts: kotlin { explicitApi() }

@RequiresOptIn(
    level = RequiresOptIn.Level.WARNING,
    message = "Payment webhooks API is experimental and may change before 2.0.",
)
public annotation class ExperimentalPaymentApi

public interface PaymentClient {

    /**
     * Creates a payment session.
     *
     * Runs its network work on [Dispatchers.IO]; the returned value is delivered on the
     * caller's context. Cancelling the calling coroutine cancels the in-flight request.
     *
     * @throws PaymentException for any non-2xx response or transport failure.
     */
    public suspend fun createSession(request: PaymentRequest): PaymentSession

    public companion object {
        /** @param context retained as [Context.getApplicationContext]; never pass a short-lived Activity. */
        @JvmStatic
        public fun create(
            context: Context,
            environment: PaymentEnvironment,
            tokenProvider: TokenProvider,
        ): PaymentClient = RealPaymentClient(context.applicationContext, environment, tokenProvider)
    }
}

/** Closed set → sealed, so `when` is exhaustive and adding a case is a deliberate source break. */
public sealed interface PaymentResult {
    public data object Cancelled : PaymentResult
    public class Succeeded internal constructor(public val sessionId: String) : PaymentResult
    public class Failed internal constructor(public val cause: PaymentException) : PaymentResult
}

/** Java bridge for a suspend function: a listener plus an explicit cancellation handle. */
public fun interface SessionCallback {
    /** Invoked on the Android main thread, unless the returned handle was closed first. */
    public fun onResult(result: PaymentResult)
}

public fun PaymentClient.createSessionAsync(
    request: PaymentRequest,
    callback: SessionCallback,
): Closeable {
    val job = CoroutineScope(Dispatchers.Main.immediate).launch {
        val result = try {
            PaymentResult.Succeeded(createSession(request).id)
        } catch (e: PaymentException) {
            PaymentResult.Failed(e)          // the only failure createSession documents
        }
        callback.onResult(result)            // never reached after close(): cancellation is not caught
    }
    return Closeable { job.cancel() }
}
```

### 4 · Why it was designed this way

Kotlin gives library authors a set of tools that exist specifically because JVM ABI is unforgiving:

- **`explicitApi()`** exists because inferred return types are ABI. A `fun deserializer() = JsonDeserializer(...)` whose implementation later returns `JsonOrXmlDeserializer` silently changes the descriptor — this exact scenario is the worked example in Kotlin's own backward-compatibility guidelines. Explicit API mode makes the compiler reject public declarations without an explicit visibility and return type.
- **`@RequiresOptIn`** exists because "experimental" in KDoc is unenforceable. It makes the compiler require the caller to acknowledge the risk, which converts a documentation problem into a compile-time contract.
- **`@RestrictTo`** (AndroidX annotations) exists because Kotlin `internal` cannot span Gradle modules. It is a lint-enforced signal, not a JVM boundary.
- **Interfaces + factory functions** exist as the idiom because `open class` publishes your *implementation shape*: every protected member, every overridable method, and the constructor signature. An interface publishes only the calls.
- **Builders** exist alongside default arguments because default arguments are a Kotlin-only, ABI-fragile convenience, while a builder adds parameters without touching any existing descriptor.

### 5 · 🏗️ How it works internally

Each tool has a distinct compilation effect — this is why they are not interchangeable.

| Tool | What the compiler emits | ABI effect |
|---|---|---|
| `internal` | `public` bytecode with a changed ("mangled") name: `track$mylib_release` | Hidden from Kotlin and left out of the ABI dump; Java can still call it |
| `explicitApi()` | Nothing extra — it is a *diagnostic* mode (`-Xexplicit-api=strict`) | Prevents accidental ABI from inferred types/visibility |
| `@RequiresOptIn` | A `BINARY`-retention annotation; the compiler errors/warns at unacknowledged call sites | Zero runtime cost; annotation is part of the descriptor's attributes, not the descriptor |
| `@RestrictTo` | A `CLASS`-retention AndroidX annotation | Zero enforcement in the compiler; Android Lint reports `RestrictedApi` at consumer call sites |
| Default argument | Real method + `name$default(…, int mask, Object marker)` | The `$default` synthetic reads the bitmask and substitutes defaults; adding one *replaces* the old descriptor |
| `@JvmOverloads` | One real method plus one *physical* overload per trailing default, telescoping | Each generated overload is permanent ABI; adding a parameter in the middle reshuffles them |
| `sealed interface` | A `permits`-style closed hierarchy known to the compiler | Adding a subtype breaks exhaustive `when` in consumer source. Programs compiled earlier still link, but throw `NoWhenBranchMatchedException` when they meet the new case |
| `data class` | Constructor + `componentN` + `copy` + `copy$default` + `equals`/`hashCode`/`toString` | The largest ABI-per-keyword ratio in the language |

You met the `$default` method in step 6 of the first example. Here is how it works. For `fun track(event: String, userId: String = "")` the compiler emits:

```text
public final track(Ljava/lang/String;Ljava/lang/String;)V         // the real body
public static synthetic track$default(Lcom/example/Analytics;Ljava/lang/String;Ljava/lang/String;ILjava/lang/Object;)V
```

A Kotlin caller that omits `userId` compiles to `track$default(this, "checkout", null, 2, null)` — bit 1 set means "argument 1 was omitted, substitute the default". Notice what is **not** emitted: `track(Ljava/lang/String;)V`. That is why adding a default argument deletes an ABI entry.

#### 🔍 The same break, traced through both versions

| Step | Library v1.0 (`fun track(event: String)`) | Library v1.1 (`fun track(event: String, tag: String = "")`) | Pre-compiled SDK / Caller (compiled against v1.0) | Runtime Verdict |
|---:|---|---|---|---|
| **1. Emitted Bytecode** | `track(Ljava/lang/String;)V` | `track(Ljava/lang/String;Ljava/lang/String;)V` + `track$default(..., I, Object)V` | Constant pool hardcodes `track(Ljava/lang/String;)V` | Single-arg descriptor is gone in v1.1 |
| **2. Link Resolution** | Exact match | Old 1-arg signature missing unless explicit overload is kept | ART looks up `track(Ljava/lang/String;)V` | ❌ `NoSuchMethodError` crash at call site |
| **3. Safe Fix** | Keep `fun track(event: String) = track(event, "")` | Both 1-arg and 2-arg descriptors exist in `classes.dex` | Resolves 1-arg overload cleanly | ✅ Binary & source compatible |

### 6 · ⚠️ Caveats & gotchas

- **`@JvmOverloads` on a parameter list you intend to grow is a trap.** It materialises one physical overload per trailing default. Insert a parameter in the middle later and the generated set changes shape, breaking Java callers even though Kotlin callers are fine.
- **Sealed hierarchies are a source-compatibility commitment.** Adding a subtype breaks every exhaustive `when` in consumer code. Ship a sealed type only when the set is genuinely closed by the domain; otherwise use an interface with a documented default branch.
- **`@RestrictTo` is advisory.** It is enforced by Android Lint, which the consumer can disable, and not at all by `javac`/`kotlinc`. Do not put secrets or invariants behind it.
- **Never retain an `Activity` `Context`.** An `Activity` transitively references its window, view hierarchy, and resources. A singleton holding one keeps a whole destroyed screen alive across rotation. Take `Context` in the factory and immediately call `applicationContext`; take an `Activity` only as a *parameter to a call* whose lifetime is bounded by that call.
- **`Flow` and `suspend` have poor direct Java ergonomics.** A `suspend fun` appears to Java as a method with a trailing `Continuation` parameter returning `Object`. If Java consumers matter, ship a callback or `ListenableFuture` bridge — do not tell them to write a `Continuation`.
- **Document the dispatcher in KDoc, and inject it.** "Which thread does my callback arrive on?" is the single most common SDK support question, and a change to the answer is an invisible behavioural break.

### 7 · 🧠 Misconceptions

- *"Default arguments are the Kotlin-idiomatic replacement for builders."* Inside one compilation unit, yes. Across a published boundary they are the most common source of `NoSuchMethodError`, because each new default deletes the previous descriptor. Builders add parameters at zero ABI cost.
- *"An interface costs a megamorphic call, so `open class` is faster."* When only one implementation is loaded, ART's compiler can call it directly, and R8 may merge the two in a release build. (A *megamorphic* call is one with many possible targets, which must be looked up each time.) The measurable difference in an SDK entry point is noise against a network call.
- *"`explicitApi()` is just a style rule."* It is a compatibility rule. Its concrete job is preventing inferred return types — the failure Kotlin's own guidelines use as the canonical example of an invisible binary break.
- *"Nullability annotations are documentation."* For Java consumers, Kotlin's platform-type behaviour and the generated `@NotNull`/`@Nullable` annotations plus `Intrinsics.checkNotNullParameter` calls mean nullability is enforced at runtime. Loosening a parameter from non-null to nullable changes the generated intrinsic check — a behavioural change for Java callers.

### 8 · ✅❌ Pros & cons

| Choice | ✅ | ❌ | Cost |
|---|---|---|---|
| Interface + factory fun | Implementation swappable, trivially fakeable in consumer tests, final impl class | One more type; `INSTANTIATED_BY` indirection in stack traces | One extra class in the ABI dump; negligible DEX |
| `open class` | Fewer types, subclass reuse | Publishes protected members, constructor and vtable shape as ABI | Making it final later stops existing subclasses from loading |
| Builder | Adds parameters without ABI churn; excellent Java ergonomics | Verbose; a second object allocated per configuration | ~2 classes + one allocation per `build()`; irrelevant at SDK-init frequency |
| Default arguments | Concise Kotlin call sites | Each addition deletes the old descriptor | One `$default` synthetic per function; a binary break per parameter added |
| DSL (`@DslMarker` receivers) | Best Kotlin ergonomics for nested config | Effectively unusable from Java; lambdas are ABI | Extra `Function1` classes; hostile to Java-first SDKs |
| `data class` in public API | Free `equals`/`copy`/destructuring | `copy`, `copy$default`, `componentN` frozen forever | Adding one property breaks 3+ descriptors at once |
| `explicitApi()` | Catches inferred-type ABI leaks at compile time | Verbose declarations; noisy first migration | One-off mechanical edit across the module |

### 9 · 🎯 When to use / avoid

| Need | Use | Use instead when |
|---|---|---|
| Configuration with >3 optional values | `Builder` | Kotlin-only consumers *and* you accept a major bump to add parameters → default arguments |
| Configuration with ≤3 stable values | Constructor with explicit overloads | Java consumers need telescoping → `@JvmOverloads`, but freeze the parameter order |
| Nested/hierarchical config | Kotlin DSL | Any Java consumer exists → `Builder` |
| One-shot async result | `suspend fun` | Java consumers exist → callback + `Closeable`, or `ListenableFuture` |
| Stream of values over time | `Flow<T>` | Consumers are Java, or the value is a single snapshot → callback / `suspend` |
| Finite known set of states | `sealed interface` | The set will grow → open interface with documented unknown handling |
| Value object crossing the API boundary | Ordinary class + factory/`Builder` | The type is `internal` or in a `-testing` artifact → `data class` is fine |
| Signalling non-public-by-contract API across modules | `@RestrictTo(LIBRARY_GROUP)` | Same module → `internal`; needs enforcement → `@RequiresOptIn` |

### 10 · 🔍 How to observe it

```bash
# Is the surface actually what you think? explicitApi() failures show at compile time:
./gradlew :library:compileReleaseKotlin

# What does a Java consumer see? Decompile the descriptors:
unzip -o library/build/outputs/aar/library-release.aar classes.jar -d /work/aar
javap -p -classpath /work/aar/classes.jar com.example.payments.PaymentClient
```

Write one `.java` file in `src/test/java` that calls every public entry point. It compiles, it costs nothing, and it is the only reliable detector of hostile Java ergonomics (missing `@JvmStatic`, `Continuation` leakage, `Unit` return types, mangled `internal` names appearing in autocomplete).

### 11 · 📚 References

- AndroidX API guidelines — see `kotlin.md` (Kotlin-specific rules incl. explicit API mode) and `async.md` (suspend/callback/Flow policy) in <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/>
- Kotlin — *Backward compatibility guidelines for library authors*, sections "Specify return types explicitly" and "Avoid adding arguments to existing API functions": <https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html>
- Kotlin 1.4 release notes introduced explicit API mode for library authors: <https://kotlinlang.org/docs/whatsnew14.html>
- Compose API design guidance lives in `compose_api_guidelines/` inside the AndroidX guidelines directory above.

---

## A binary-compatibility break gallery

`Backoff` broke because a parameter was added. Many other edits do the same, and in most of them the source code looks harmless.

I tested the common ones. For each, a small program was compiled against version 1 of a library and then started with version 2 in its place, without compiling the program again. This was done with Kotlin 2.5.0 on desktop Java 21:

| Change in version 2 | What the old program did |
|---|---|
| Add a parameter with a default value | `NoSuchMethodError` |
| Add a function without a body to an interface | `AbstractMethodError` when the library called it |
| Add a function *with* a body to an interface | Worked |
| Add a property to a `data class` | `NoSuchMethodError` for the constructor |
| Return `Collection<Int>` where it was `List<Int>` | `NoSuchMethodError` |
| Make an open class final | `IncompatibleClassChangeError` |
| Add a case to a sealed type and return it | `NoWhenBranchMatchedException` |
| Change a `const val` from 5 to 10 | Still used 5 |
| Change a default value from 5 to 9 | Used 9 |
| Swap two enum constants | `entries[1]` was a different constant |

The first seven at least fail loudly, apart from the interface function that has a body, which is safe. The last three are worse, because nothing fails and the result is different.

You do not need to learn the list. Learn the question behind it: *what did the old program write down when it was compiled, and is it still true?* The sections below go through each case, the error, and the repair.

### 1 · In one line

Ten changes that break existing users: seven that a list of methods reveals and three that it does not, each with the error it causes and a way to make the change safely.

### 2 · The problem it solves

Teams learn these one incident at a time. The typical sequence: a minor release ships, apps that recompiled are fine, and then crash reports arrive from *one* app that pinned an old version of a transitive SDK which itself depends on you. The stack trace is `java.lang.NoSuchMethodError: No virtual method track(Ljava/lang/String;)V` and nobody on the team recognises it, because nothing in the diff looked like a removal. This gallery is the lookup table that turns a two-day investigation into a two-minute one.

### 3 · Example

```kotlin
// ── 1 · Adding a defaulted parameter ─────────────────────────────────────────
// v1.0
public class Analytics { public fun track(event: String) {} }
// v1.1 ❌ deletes track(String)V
public class Analytics { public fun track(event: String, userId: String = "") {} }
// v1.1 ✅ keep the old descriptor as a bridge
public class Analytics {
    public fun track(event: String): Unit = track(event, "")
    public fun track(event: String, userId: String) { /* real impl */ }
}

// ── 2 · Adding an abstract interface method ──────────────────────────────────
// v1.0
public interface TokenStore {
    public suspend fun read(): String?
    public suspend fun write(value: String?)
}
// v1.1 ❌ old implementers have no clear() body
public interface TokenStore {
    public suspend fun read(): String?
    public suspend fun write(value: String?)
    public suspend fun clear()
}
// An old implementation links until new code dispatches clear(), then throws
// AbstractMethodError. An extension adds capability without touching the interface's ABI:
public suspend fun TokenStore.clear(): Unit = write(null)
// ✅ alternative: a separate opt-in interface implementers can adopt
public interface ClearableTokenStore : TokenStore { public suspend fun clear() }

// ── 3 · data class constructor change ────────────────────────────────────────
// v1.0
public data class BadgeStyle(val label: String, val color: Color)
// v1.1 ❌ breaks constructor, copy, copy$default; adds component3
public data class BadgeStyle(val label: String, val color: Color, val icon: ImageVector?)
// ✅ a plain class from v1.0 on: adding an optional property only adds a factory overload.
// (Turning a data class that is already published into this one is itself a break.)
public class BadgeStyle private constructor(
    public val label: String,
    public val color: Color,
    public val icon: ImageVector?,
) {
    public companion object {
        @JvmStatic public fun of(label: String, color: Color): BadgeStyle =
            BadgeStyle(label, color, null)
        @JvmStatic public fun of(label: String, color: Color, icon: ImageVector?): BadgeStyle =
            BadgeStyle(label, color, icon)
    }
}

// ── 4 · Changing a const val ─────────────────────────────────────────────────
public object Timeouts { public const val CONNECT_MILLIS: Long = 5_000L }   // ❌ inlined by callers
public object Timeouts { public val connectMillis: Long = 10_000L }          // ✅ real field read

// ── 5 & 6 · Widening / narrowing a non-overriding return type ────────────────
public fun loadUser(id: String): User          // v1.0
public fun loadUser(id: String): Any           // ❌ widened: descriptor changed
public fun loadUser(id: String): VerifiedUser  // ❌ narrowed: descriptor changed too
// ✅ new name, old function retained and deprecated
public fun loadUser(id: String): User = loadVerifiedUser(id)
public fun loadVerifiedUser(id: String): VerifiedUser = TODO()

// ── 7 · Making a class final ─────────────────────────────────────────────────
public open class ImageLoader(context: Context) {                  // v1.0
    public open fun load(url: String): Drawable? = null
}
public class ImageLoader(context: Context) { /* ❌ ACC_FINAL */ }
// ✅ ship an interface from day one; the impl is final and internal
public interface ImageLoader { public fun load(url: String): Drawable? }
public fun ImageLoader(context: Context): ImageLoader = RealImageLoader(context.applicationContext)

// ── 8 · Reordering enum constants ────────────────────────────────────────────
public enum class OrderStatus { Pending, Processing, Shipped, Delivered, Cancelled }  // v1.0
public enum class OrderStatus { Pending, Cancelled, Processing, Shipped, Delivered }  // ❌ ordinals shift
// ✅ explicit wire codes; never persist `ordinal`
public enum class OrderStatus(public val code: Int) {
    Pending(0), Processing(1), Shipped(2), Delivered(3), Cancelled(4);
    public companion object {
        @JvmStatic public fun fromCode(code: Int): OrderStatus =
            entries.first { it.code == code }
    }
}

// ── 9 · Property → differently named function ────────────────────────────────
public class Session(private val expiresAt: Instant) {
    public val expired: Boolean get() = expiresAt < Clock.System.now()     // getExpired()Z
}
public class Session(private val expiresAt: Instant) {
    public fun isExpired(): Boolean = expiresAt < Clock.System.now()       // ❌ isExpired()Z
}
// ✅ keep getExpired() alive while steering source callers to the function
public class Session(private val expiresAt: Instant) {
    @Deprecated("Use isExpired()", ReplaceWith("isExpired()"), DeprecationLevel.HIDDEN)
    public val expired: Boolean get() = isExpired()
    public fun isExpired(): Boolean = expiresAt < Clock.System.now()
}

// ── 10 · Tightening nullability ──────────────────────────────────────────────
public fun setUserId(userId: String?)  // v1.0: null is accepted by contract
public fun setUserId(userId: String)   // ⚠️ same descriptor; new runtime guard + source break
// ✅ keep the nullable contract, or add a new strict entry point with a distinct name
public fun requireUserId(userId: String)
```

### 4 · Why it was designed this way

The JVM chose **late binding by exact descriptor** deliberately: it allows separate compilation and independent deployment of libraries without a linker step, which is what makes the whole Maven ecosystem possible. The price is that the compiler cannot help you at the boundary — resolution happens at class load, in the consumer's process, potentially years later. Kotlin then layers source-level ergonomics (defaults, data classes, properties) on top of that unforgiving substrate, and the mismatch between "one Kotlin edit" and "several JVM descriptors" is where every entry below lives.

### 5 · 🏗️ How it works internally

| # | Change | Descriptor-level effect | Runtime error in an un-recompiled consumer |
|---|---|---|---|
| 1 | Add a defaulted parameter | `track(String)V` deleted; `track(String,String)V` + `track$default(...)V` added | `NoSuchMethodError` |
| 2 | Add an abstract interface method | New abstract method in the interface; old implementers have no body | `AbstractMethodError` |
| 3 | Add a `data class` property | Constructor descriptor changes; `copy` and `copy$default` change; `component3` added | `NoSuchMethodError` on `copy`/constructor |
| 4 | Change a `const val` | No descriptor change at all — the *old literal* stays inlined in the caller | No error; silently wrong value |
| 5 | Widen a non-bridged return type | `(…)Lcom/example/User;` → `(…)Ljava/lang/Object;` | `NoSuchMethodError` |
| 6 | Narrow a non-bridged return type | Same as 5, in the other direction | `NoSuchMethodError` |
| 7 | Make a class `final` | `ACC_FINAL` set on the class; an existing subclass can no longer be loaded | `VerifyError` on Android, `IncompatibleClassChangeError` on a desktop JVM |
| 8 | Reorder enum constants | Ordinals shift; descriptors unchanged | No error; persisted ordinals decode to the wrong constant |
| 9 | Property → differently named function | `getExpired()Z` deleted; `isExpired()Z` added | `NoSuchMethodError` |
| 10 | `String?` → `String` on a parameter | Descriptor identical; `Intrinsics.checkNotNullParameter` and `@NotNull` are added | No linkage error; existing Java binaries can now fail at the boundary, and Kotlin source passing a nullable value no longer compiles |

The desktop results come from running each case. The Android error in row 7 was read in [ART's class linker](https://android.googlesource.com/platform/art/+/refs/heads/main/runtime/class_linker.cc), which reports "Superclass … is declared final".

Entries 4 and 8 are conditional **behavioural** breaks, while 10 is a **source + behavioural** break with unchanged JVM ABI. No ABI dump flags them: with Kotlin 2.5.0, the files before and after a change to a constant, an enum's order, a default value and a parameter's nullability were identical. Contract tests, source-compatibility tests and human review must find these.

### 6 · ⚠️ Caveats & gotchas

- **`@JvmOverloads` is not a reliable repair for case 1.** It creates one plain method per trailing default, so it does bring back `track(String)` the first time you add a default. The *second* time it fails: callers that already left an argument out are compiled to call `track$default`, and that method's descriptor changes whenever a parameter is added. Tested: `f(a, b = 1)` extended to `f(a, b = 1, c = 0)` with `@JvmOverloads` gave `NoSuchMethodError: f$default`; with `@IntroducedAt("1.1") c: Int = 0` the old program ran. `@IntroducedAt` is stable since Kotlin 2.5. It cannot be used on interface functions. An explicit old method works everywhere.
- **A function with a body is the escape from case 2, with one condition.** It works because Kotlin now compiles such bodies to real JVM `default` methods, and an old implementation inherits them. The compiler option `-jvm-default` controls this. Its value `enable`, the default since Kotlin 2.2, also keeps the older helper class `DefaultImpls` that code compiled earlier may call. The value `no-compatibility` drops it and breaks such code, so treat the option itself as part of your ABI.
- **Case 7 also applies to a single function.** Removing `open` from it leaves the descriptor alone, but a class that overrides it no longer loads (`LinkageError` on Android, `IncompatibleClassChangeError` on the desktop).
- **Case 8 has a Room/Parcel amplifier.** Room stores an enum by name by default, but a hand-written `TypeConverter` that stores `ordinal` — a common "optimisation" — converts a harmless reorder into silent data corruption in the consumer's database.
- **Removing a `public` member you never documented is still a break.** The ABI does not read your KDoc.

### 7 · 🧠 Misconceptions

- *"Adding is always safe."* Cases 1–3 look additive in Kotlin source but either delete an old descriptor or impose a new abstract requirement on existing implementers.
- *"`const val` is faster, so use it for all constants."* The saving is one field load. The cost is that the value can never change for any caller who does not recompile — so rebuilt and older programs disagree.
- *"Enum reordering is only a style change; the compiler renumbers everything."* It renumbers *your* module. It cannot renumber the integers already written to the consumer's `SharedPreferences`, SQLite rows, or `Bundle`-serialised state.
- *"A narrowing return type is covariant, so it is safe."* A standalone method still changes descriptor and breaks old callers. Only an overriding covariant return can be preserved automatically, when the compiler emits a synthetic bridge for the inherited return type.

### 8 · ✅❌ Pros & cons

Of maintaining bridge overloads instead of taking the break:

| Dimension | Keeping bridges | Taking the break |
|---|---|---|
| Consumer impact | Zero; old and new binaries both link | Every non-recompiled consumer crashes at first call |
| API surface | Grows monotonically; `.api` file gets long | Stays minimal and readable |
| Binary size | One extra method (~20–60 bytes DEX each) per bridge | None |
| Maintenance | Each bridge is a code path to test and eventually deprecate | Clean, but requires a major version and a migration guide |
| Release cadence | Any minor can ship the new capability | Must wait for the next major |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| Adding an optional parameter in a minor | Keep the old overload as an explicit bridge | Adding a default argument and hoping |
| Growing an interface consumers implement | A function with a sensible body, an extension function, or a new sub-interface | Adding an abstract method |
| Growing an interface only *you* implement (a sealed result, a callback you invoke) | Adding a method is fine — mark it `sealed` or document "do not implement" | Defensive extension gymnastics |
| A value type that must grow | Plain class + factory overloads | `data class` with a new constructor parameter |
| A constant whose value may ever change | `val` / `fun` | `const val` |
| A genuinely necessary signature change | Batch it into the next major with a migration guide | Sneaking it into a minor |

### 10 · 🔍 How to observe it

```bash
# The dump is the diff. Any '-' line on a stable symbol is one of the cases above.
./gradlew :library:updateKotlinAbi
git diff --stat library/api/

# Compile old, run new. compat-caller is a small separate project that calls your API.
#   1. Compile it against the released version and keep the JAR.
./gradlew -p compat-caller jar -PlibVersion=1.0.0
#   2. Run that same JAR, not compiled again, with the new library beside it.
java -cp "compat-caller/build/libs/compat-caller.jar:build/libs/library-1.1.0.jar:kotlin-stdlib-2.5.0.jar" com.example.compat.MainKt
```

It is easy to get this test wrong. If you change the version in the caller's build file and run it through Gradle, Gradle compiles the caller again, and the test passes although real users crash. The caller has to stay a finished binary. For an Android library, publish the caller once as a small AAR and let a test app use that AAR together with the new library, as the app with PhotoSDK did.

The `.api` comparison finds cases 1–3, 5–7 and 9 without any of this. Cases 4, 8 and 10 need such a caller with assertions, or a person.

### 11 · 📚 References

- Kotlin — *Backward compatibility guidelines for library authors* (return types, added arguments, BCV): <https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html>
- Binary compatibility validator README, including the `.api` format: <https://github.com/Kotlin/binary-compatibility-validator>
- AndroidX `api_guidelines/compat.md` and `behavior_changes.md`: <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/>
- Related: [01 · Kotlin language deep dive](01-kotlin-language-deep-dive.md) for how Kotlin declarations lower to JVM members.

---

## Enforcing compatibility mechanically

In the first example, three things looked fine: the code, the tests and the review. Only the text file with the minus line showed the break. This topic is about that file: which tool writes it, how to read a change in it, and what it cannot see.

### 1 · In one line

Commit a text snapshot of your ABI to the repository and fail CI when it changes unexpectedly, so compatibility is a reviewable diff instead of a reviewer's memory.

### 2 · The problem it solves

Manual API review does not scale and does not survive vacations. The failure it replaces is specific: a contributor adds `= emptyMap()` to a parameter, three reviewers approve because the Kotlin reads better, the minor ships, and the break is discovered by a consumer. Nothing in the pull request looked like a deletion — the deletion happened in the compiler.

The insight is that the ABI can be *serialised to text*. Once it is text, `git diff` shows deletions in red, code review works normally, and CI can refuse the merge.

### 3 · Example

```kotlin
// The built-in check, with filters. Configure it in each published module.
kotlin {
    @OptIn(org.jetbrains.kotlin.gradle.dsl.abi.ExperimentalAbiValidation::class)
    abiValidation {
        filters {
            excluded {
                annotatedWith.add("com.example.InternalPaymentApi")
                byNames.add("**.RealPaymentClient")
            }
            included { byNames.add("com.example.payments.**") }
        }
    }
}
// ./gradlew checkKotlinAbi   → fails on unexpected ABI change
// ./gradlew updateKotlinAbi  → accepts the change into the reference dump
```

```kotlin
// The older plugin, for a JVM library or an Android library before AGP 9.
// Root build.gradle.kts: apply once.
plugins {
    id("org.jetbrains.kotlinx.binary-compatibility-validator") version "0.18.2"
}

apiValidation {
    ignoredProjects.addAll(listOf("sample", "benchmark", "compat-fixture"))
    ignoredPackages.add("com.example.internal")
    nonPublicMarkers.add("com.example.InternalPaymentApi")
    // apiDumpDirectory defaults to "api"
}
```

Now the review. A contributor adds a `tag` parameter to `track`, updates the dump, and pushes this change:

```diff
 public final class com/example/analytics/AnalyticsClient {
 	public fun <init> (Landroid/content/Context;)V
 	public final fun flush ()V
-	public final fun track (Ljava/lang/String;)V
+	public final fun track (Ljava/lang/String;Ljava/lang/String;)V
+	public static synthetic fun track$default (Lcom/example/analytics/AnalyticsClient;Ljava/lang/String;Ljava/lang/String;ILjava/lang/Object;)V
 }
```

**How a reviewer decides, line by line:**

| Line | What it proves | Decision |
|---|---|---|
| `-` on `track (Ljava/lang/String;)V` | The one-arg descriptor is **gone**. Any consumer that does not recompile gets `NoSuchMethodError` on its next `track` call. | **Reject** unless this PR targets a major version. |
| `+` on `track (Ljava/lang/String;Ljava/lang/String;)V` | A new two-arg method exists. Safe *as an addition* — but only if the old line is still present. | Neutral on its own. |
| `+ public static synthetic fun track$default (…ILjava/lang/Object;)V` | Confirms the new parameter has a **default value** (the `I` is the bitmask, the `Ljava/lang/Object;` the marker). Diagnostic, not itself a break. | Neutral; it is the fingerprint of case 1 in the break gallery. |

**Verdict: binary break.** The fix is a bridge, and the corrected dump has no `-` lines at all:

```diff
 public final class com/example/analytics/AnalyticsClient {
 	public fun <init> (Landroid/content/Context;)V
 	public final fun flush ()V
 	public final fun track (Ljava/lang/String;)V
+	public final fun track (Ljava/lang/String;Ljava/lang/String;)V
 }
```

Note that the `$default` synthetic disappeared too: with two explicit overloads there is no default argument, so no bitmask helper is generated.

Reviewer heuristics worth writing into `CONTRIBUTING.md`:

| Diff shape | Question | Default decision |
|---|---|---|
| Only `+` lines | Are the new symbols documented, sampled, and intended to be stable? | Approve with docs |
| Any `-` line on a non-experimental symbol | Is this a major version, or is a bridge missing? | Block |
| `-`/`+` pair on `copy`, `copy$default`, `componentN` | A public `data class` changed shape | Block on a stable API |
| A new abstract method inside an `interface` block | Do external types implement this interface? | Block unless the interface is sealed or author-implemented only |
| `$default` synthetic appears with a `-` line | Classic defaulted-parameter break | Block; require an explicit overload |
| A dependency type appears in a signature | Is that dependency declared `api`? | Block until the Gradle metadata matches |

### 4 · Why it was designed this way

Four tools do this. For a Kotlin library the choice is mostly made for you by the kind of module you have.

- **Kotlin Gradle plugin's built-in ABI validation** 🟢 — `abiValidation()` inside the `kotlin {}` block, with the tasks `checkKotlinAbi` and `updateKotlinAbi`. It is what the first example uses. You can leave declarations out by name or by annotation. JetBrains develops this one further. 🧪 It still requires an opt-in to `@ExperimentalAbiValidation`, so the build syntax may change.
- **`binary-compatibility-validator` (BCV)** — JetBrains' older, separate Gradle plugin, version **0.18.2**, with the tasks `apiCheck` and `apiDump`. You will find it in many libraries. It writes the same kind of file, `api/<module>.api`. It is in maintenance mode: critical bugs are fixed and new features go to the built-in version. 🔴 **It does not work by itself for Android libraries on AGP 9.** With AGP's built-in Kotlin support it registers no tasks for a `com.android.library` module, so `apiCheck` does not exist ([issue 312](https://github.com/Kotlin/binary-compatibility-validator/issues/312), open in December 2026). For an Android library on AGP 9, use the built-in validation. JetBrains tests it with AGP 9, and since Kotlin 2.4.20 it supports the Android multiplatform plugin too.
- **Metalava** — what AndroidX itself uses. It is a source-level (PSI/UAST) API tracker that emits `.txt` API signature files, understands `@RestrictTo`/`@hide`, tracks *added-in* API levels, and enforces lint-style API rules. Far more capable and far heavier; it is built around AndroidX's own build and takes work to set up elsewhere.
- **`japicmp`** — a pure-JVM before/after artifact comparator with no Kotlin awareness. Useful when you publish a Java-facing JAR or want to diff two already-published artifacts without a Gradle integration.

### 5 · 🏗️ How it works internally

BCV's `apiDump` task reads the compiled classes with ASM (a library for reading bytecode), filters out anything not public in the *Kotlin* sense (using `@Metadata` annotations to recover Kotlin visibility, including `internal` mangling and your `nonPublicMarkers`), sorts the result deterministically, and writes one line per member in JVM descriptor syntax. `apiCheck` regenerates that dump into the build directory and does a textual comparison against the committed file; a mismatch fails the task. Because `apiCheck` is wired into the standard `check` lifecycle task, `./gradlew build` runs it automatically — a detail worth knowing, because it means the gate exists even in a pipeline that never names it.

KGP's `checkKotlinAbi` does the same job from the Kotlin compiler's own ABI model rather than from ASM. In multiplatform projects it keeps locally unsupported targets by inference by default (`keepLocallyUnsupportedTargets = true`); setting it to `false` disables inference and makes the task fail when it cannot generate a complete target dump.

The dump format is the part reviewers actually read:

```text
public final class com/example/analytics/AnalyticsClient {
	public fun <init> (Landroid/content/Context;)V
	public final fun flush ()V
	public final fun track (Ljava/lang/String;)V
}
```

Each line is `<modifiers> <kind> <name> <descriptor>` — the same triple ART resolves. That is what makes the file authoritative rather than merely indicative.

### 6 · ⚠️ Caveats & gotchas

- **A matching dump proves *binary* compatibility only.** Cases 4, 8 and 10 of the break gallery (`const val` values, enum order, nullability) and changed default values produce identical dumps. A green check is not a green release.
- **The check fails on additions too.** It reports every difference, good or bad. The danger is the reflex of running the update task until it is green. The update is the moment to read the lines.
- **Run update and check as two commands.** In one Gradle call, `updateKotlinAbi check` fails with an "implicit dependency" error in Kotlin 2.5.0, because both use the same file.
- **The dump reflects Kotlin visibility, not JVM visibility.** `internal` members are excluded, but they are still callable from Java in the shipped AAR. Do not treat exclusion from the dump as removal from the artifact.
- **Forgetting to update the dump after an intentional change makes your pull request fail**, because the check runs inside `check`. Add it to your pre-push hook.
- **Multiple JVM targets produce multiple dump directories** (`api/jvm`, `api/android`). A KMP module's Android and JVM ABIs can diverge without anyone noticing if reviewers only read one.
- 🧪 **KLib (Kotlin/Native) ABI validation is experimental in BCV.** Validate every published target and keep a consumer test; do not infer Native guarantees from BCV's mature JVM path.
- **Metalava is not a drop-in.** It expects AndroidX's build conventions. Adopt its *principles* — signature files in VCS, an explicit API review step — before its machinery.

### 7 · 🧠 Misconceptions

- *"The ABI check is a linter."* It is a gate wired into `check`. A failure means "you changed the contract", not "you wrote it untidily".
- *"The `.api` file is generated output; it should be gitignored."* It is the *baseline*. Its whole value is that it lives in VCS and shows up as a reviewable diff. Ignoring it disables the tool.
- *"Metalava and BCV do the same thing."* Metalava analyses source (so it sees KDoc, `@hide`, `@RestrictTo`, and API-level metadata); BCV analyses compiled bytecode (so it sees exactly what ART will resolve). AndroidX runs both kinds of checks for a reason.
- *"If CI is green, I can bump the minor."* CI proves the ABI is compatible. Whether it is *behaviourally* compatible is a claim only a human and a contract test can make.

### 8 · ✅❌ Pros & cons

| Tool | ✅ | ❌ | Cost |
|---|---|---|---|
| BCV (`0.18.2`, Alpha, maintenance mode) | One root-level plugin line; Kotlin-aware; readable dumps; wired into `check`; mature for JVM modules | No tasks for Android libraries on AGP 9; KLib support experimental; no new features | ~1 extra compile-output scan per module; seconds per build |
| KGP `abiValidation` | No third-party plugin; multiplatform-aware; annotation/name filters; infers unsupported targets | 🧪 Experimental opt-in; per-module configuration; newer, less battle-tested | Same order as BCV; already in the Kotlin plugin you apply |
| Metalava | Source-level; tracks `@RestrictTo`, `@hide`, added-in levels; enforces API style rules | Heavy AndroidX coupling; steep setup outside Google's infrastructure | Significant build-infrastructure investment |
| `japicmp` | Compares two published artifacts; no Kotlin/Gradle assumptions; good for Java-facing JARs | Kotlin-blind: reports `$default` and mangled names as noise | Extra task + a resolved "previous version" configuration |
| Consumer fixture (compile-old, run-new) | The only check that reproduces the real failure mode | Slowest; needs a device or Robolectric | One instrumented test run per release |

### 9 · 🎯 When to use / avoid

| Situation | Use | Instead of |
|---|---|---|
| Any Kotlin library, any size | KGP `abiValidation` from day one | Adding it after 1.0, when the baseline already contains mistakes |
| A library that already uses BCV and is not an Android module on AGP 9 | Keep BCV until you have a reason to move | Switching in the middle of a release |
| Java-facing artifact, or diffing two released versions | `japicmp` | BCV, which will report Kotlin synthetics as noise |
| An AndroidX-track library | Metalava (it is mandated there) | BCV alone |
| Pre-1.0 / alpha library | Keep the gate on but allow accepted diffs freely | Skipping it — the habit and the baseline are what you are building |
| Behaviour changes (threading, ordering, constants) | Contract tests + explicit release-note review | Assuming any ABI tool covers it |

### 10 · 🔍 How to observe it

```bash
./gradlew checkKotlinAbi          # what CI runs; also runs inside `check`
./gradlew updateKotlinAbi         # accept the changes into the reference file
git diff -- '*/api/*.api'         # what the reviewer reads

# The same with the older plugin:
./gradlew apiCheck
./gradlew apiDump
```

Make the diff visible in the PR: a CI step that updates the dump and posts the `git diff` as a comment puts the API change in front of every reviewer.

### 11 · 📚 References

- Binary compatibility validator — tasks, `apiValidation {}` DSL, dump layout, KLib status: <https://github.com/Kotlin/binary-compatibility-validator>
- Kotlin — *Binary compatibility validation in the Kotlin Gradle plugin* (`abiValidation`, `checkKotlinAbi`, `updateKotlinAbi`, filters, `keepLocallyUnsupportedTargets`): <https://kotlinlang.org/docs/gradle-binary-compatibility-validation.html>
- Kotlin — *Backward compatibility guidelines*, "Use the Binary compatibility validator": <https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html>
- AndroidX uses Metalava-generated signature files; see the API-review sections of <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/>

---

## Deprecation policy

Suppose you regret a name. Users of `Backoff` keep passing a jitter of 20 and getting an exception, because they think in percent, and you would like a function that says so. You may not delete the old one: programs still call it. You can mark it:

```kotlin
@Deprecated("Use waitMillis, which takes a percentage", ReplaceWith("waitMillis(attempt, jitterPercent = jitter * 100)"))
public fun delayMillis(attempt: Int, jitter: Double): Long
```

**Deprecated** means "still works, will go away". The editor crosses the name out at every use and offers to rewrite the call with the text in `ReplaceWith`. Some releases later the mark becomes stricter, and only a new major version removes the function. The skill is in making each stage easy for the user and in announcing when the next one comes.

### 1 · In one line

Deprecation is a plan for moving your users: a mark on the old function, a replacement the editor can insert, stages that get stricter, and a stated end.

### 2 · The problem it solves

Two opposite failures. The first is **removal without warning**: a symbol disappears in a minor and consumers discover it at compile time with no hint of what to use instead. The second, and more common, is **deprecation without end**: a codebase accumulates `@Deprecated` symbols for six years, nobody migrates because nothing forces them, the maintenance burden compounds, and the deprecation annotation loses all signalling value. AndroidX's own guidance treats adding `@Deprecated` as a *minor-version API change* precisely because it is an API event with obligations, not a comment.

### 3 · Example

```kotlin
// ── 2.0 · Announce. Warning + a mechanically applicable replacement. ──────────
@Deprecated(
    message = "Timeout and logging are now explicit; construct a PaymentConfig.",
    replaceWith = ReplaceWith(
        expression = "PaymentClient.create(PaymentConfig.Builder().endpoint(endpoint).build())",
        imports = ["com.example.payments.PaymentConfig"],
    ),
    level = DeprecationLevel.WARNING,
)
public fun PaymentClient(endpoint: HttpUrl): PaymentClient =
    PaymentClient.create(PaymentConfig.Builder().endpoint(endpoint).build())

// ── 2.2 · Enforce. New source cannot compile against it. Old binaries unaffected.
@Deprecated(
    message = "Removed in 3.0. Construct a PaymentConfig; see MIGRATION.md#2x-to-3x.",
    replaceWith = ReplaceWith(
        expression = "PaymentClient.create(PaymentConfig.Builder().endpoint(endpoint).build())",
        imports = ["com.example.payments.PaymentConfig"],
    ),
    level = DeprecationLevel.ERROR,
)
public fun PaymentClient(endpoint: HttpUrl): PaymentClient = TODO("body unchanged since 2.0")

// ── 2.9 · Hide. Invisible to Kotlin source; still an ABI entry for old APKs. ──
@Deprecated("Removed in 3.0.", level = DeprecationLevel.HIDDEN)
public fun PaymentClient(endpoint: HttpUrl): PaymentClient = TODO("body unchanged since 2.0")

// ── 3.0 · Delete the declaration entirely. Major version only. ────────────────
```

The behavioural half of the policy is the part teams skip:

```kotlin
// ❌ Silent behaviour change: same signature, different contract. Nothing catches this.
public suspend fun createSession(request: PaymentRequest): PaymentSession =
    withContext(Dispatchers.IO) { api.create(request) }   // 1.x: threw PaymentException
                                                          // 1.y: now returns a Failed session

// ✅ Behaviour changes get their own entry point and their own deprecation clock.
@Deprecated(
    "Throws on failure. Use createSessionOrNull, which returns null instead of throwing.",
    ReplaceWith("createSessionOrNull(request)"),
    DeprecationLevel.WARNING,
)
public suspend fun createSession(request: PaymentRequest): PaymentSession = /* unchanged */ TODO()

public suspend fun createSessionOrNull(request: PaymentRequest): PaymentSession? = TODO()
```

And the migration guide that ships with it:

```markdown
## 2.x → 3.0

| Removed in 3.0 | Replacement | Automatic? |
|---|---|---|
| `PaymentClient(HttpUrl)` | `PaymentClient.create(PaymentConfig)` | ✅ IDE quick-fix (`ReplaceWith`) |
| `PaymentResult.errorCode: Int` | `PaymentResult.Failed.cause` | ❌ manual — error codes are now typed |
| `createSession` throwing on failure | `createSessionOrNull` returning null | ❌ manual — control flow changes |

Deprecated at 2.0 (WARNING) · enforced at 2.2 (ERROR) · hidden at 2.9 · removed in 3.0.
```

### 4 · Why it was designed this way

Kotlin's `@Deprecated` carries two features the Java annotation lacks, and both exist to make migration mechanical rather than manual:

- **`ReplaceWith`** encodes the replacement *as an expression the IDE can apply*. `Alt+Enter → Replace with` rewrites the call site, including argument reordering and imports. This turns "read the release notes and edit 400 call sites" into a single global fix.
- **`DeprecationLevel`** provides three enforcement strengths, and the middle one is the interesting design choice. `WARNING` informs. `ERROR` makes *new* source uncompilable while leaving the symbol in the ABI, so already-compiled binaries still link. `HIDDEN` removes the symbol from Kotlin resolution entirely while the compiler still emits it into the bytecode — the symbol exists for old binaries and is invisible to source.

That `HIDDEN` step is the key insight: it decouples source removal from binary removal. You can stop *any* new source depending on a symbol while still honouring binary compatibility for consumers who have not rebuilt in two years.

### 5 · 🏗️ How it works internally

`kotlin.Deprecated` has `RUNTIME` retention and is written into the class file's `RuntimeVisibleAnnotations`, but the enforcement is entirely compile-time and driven by Kotlin `@Metadata`:

| Level | Compiler behaviour at a call site | Present in bytecode? | Old binaries |
|---|---|---|---|
| `WARNING` | Diagnostic warning; IDE strikethrough; `ReplaceWith` quick-fix offered | Yes | Link fine |
| `ERROR` | Compilation error; quick-fix still offered | Yes | Link fine |
| `HIDDEN` | Kotlin source cannot use it: "unresolved reference" | Yes, marked *synthetic* | Link fine |
| *removed* | n/a | No | `NoSuchMethodError` |

For `HIDDEN`, the compiler ignores the declaration when it looks for a match, but it still generates the method, so old programs find it. It also sets the JVM flag `ACC_SYNTHETIC` ("made by a compiler"), which hides the method from Java source as well: `javac` answers "cannot find symbol". Both were checked with Kotlin 2.5.0.

The escalation therefore has a precise meaning per stage: `WARNING` = "we intend to remove this"; `ERROR` = "no code that is compiled today may use this"; `HIDDEN` = "new code cannot even see it, and your old APK still runs"; removal = "your old APK stops running", so only in a major version.

### 6 · ⚠️ Caveats & gotchas

- **`ReplaceWith` is not type-checked.** It is a string the IDE splices in. A typo, a missing import, or a changed parameter order produces a quick-fix that generates non-compiling code — which is worse than no quick-fix. Write one call site using the quick-fix and verify it compiles before you ship.
- **`HIDDEN` hides from Java too.** The method is marked synthetic, so Java users lose it at the same moment as Kotlin users. Tell them in the release notes, because `ReplaceWith` does not help them.
- **`@Deprecated` on an `open`/`abstract` member does not deprecate the overrides** consumers already wrote. Their code keeps compiling clean.
- **Deprecating a `data class` does not deprecate its generated members** in any useful way — `copy` and `componentN` remain fully usable.
- **Each stage breaks somebody's build.** `WARNING` already stops users who compile with `allWarningsAsErrors`. `ERROR` stops everyone who still calls the function. Both are intended, and both belong in a minor or major version with a note, never in a patch.
- **A deprecation with no removal date is noise.** If you cannot name the version that removes it, you have not made a decision.

### 7 · 🧠 Misconceptions

- *"Deprecation is a breaking change."* Adding `@Deprecated` at `WARNING` is binary- and source-compatible; AndroidX explicitly classifies it as a *minor*-version change. Escalating to `ERROR` is a source break; removal is a binary break.
- *"`HIDDEN` removes the method."* It removes it from Kotlin *resolution*. The method is still in the compiled class, and programs compiled earlier still call it. That is the purpose of the level.
- *"Keeping the signature and fixing the behaviour is the non-breaking option."* It is the *undetectable* option. No ABI tool, no compiler and no `.api` diff will flag it; your consumers find out in production.
- *"Deprecation warnings will make people migrate."* Warnings are ignored at scale. Migration happens when (a) the replacement is strictly better, (b) `ReplaceWith` makes it a keystroke, and (c) a dated `ERROR` escalation exists.

### 8 · ✅❌ Pros & cons

| Stage | ✅ | ❌ | Cost to you |
|---|---|---|---|
| `WARNING` | Breaks only builds that treat warnings as errors; visible in the IDE | Widely ignored; can persist for years | Both code paths maintained and tested |
| `ERROR` | No new code can use it; still binary-safe | Breaks the build of everyone who still calls it | Support load spike in the release that lands it |
| `HIDDEN` | No source can see it; old APKs keep working | The editor offers no replacement any more; still occupies ABI and DEX | Dead-looking code that must not be deleted |
| Removal | ABI shrinks; maintenance ends | Every non-recompiled consumer crashes | Requires a major version + migration guide |
| No policy at all | Nothing to maintain | Consumers cannot plan; every change feels arbitrary | Reputation, and eventually adoption |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| Renaming for clarity only | Don't. Live with the name | Spending three releases of everyone's time on aesthetics |
| A genuinely better API exists | `WARNING` + `ReplaceWith` + migration guide | Removing the old one |
| Security-critical API must not be used | Escalate straight to `ERROR` in the next minor, document the CVE | A polite `WARNING` |
| Alpha / `@RequiresOptIn` API | Change or delete it freely; that is what opt-in bought you | Running the full deprecation ladder |
| Behaviour must change (threading, errors, ordering) | New entry point + deprecate the old one | Changing the existing function's behaviour in place |
| The symbol has zero known consumers *and* is pre-1.0 | Delete it | A ceremonial deprecation cycle |

### 10 · 🔍 How to observe it

```bash
# Who still uses deprecated API — in your own repo and your sample app?
./gradlew :library:compileReleaseKotlin :sample:compileReleaseKotlin 2>&1 | grep -i "is deprecated"

# Verify a HIDDEN symbol is still in the ABI (it must be):
./gradlew :library:updateKotlinAbi && grep 'PaymentClient' library/api/library.api

# Verify ReplaceWith actually compiles: apply the IDE quick-fix in the sample, then build.
./gradlew :sample:assembleRelease
```

Track the ladder explicitly — a `DEPRECATIONS.md` table with *deprecated-in*, *error-in*, *removed-in* columns is the cheapest artefact in this chapter and the one consumers cite most.

### 11 · 📚 References

- AndroidX API guidelines — `deprecation.md` in <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/> covers deprecation, `@RestrictTo`, and removal policy
- AndroidX versioning — adding `@Deprecated` is classified as a minor-version change: <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/versioning.md>
- Kotlin — behavioural compatibility discussion in <https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html>
- `kotlin.Deprecated` and `kotlin.DeprecationLevel` are documented in the Kotlin standard-library API reference.

---

## Versioning & release

Your library has a list of old and new things to publish. Which number does each get?

| Change since 1.1.1 | Next version |
|---|---|
| A wrong calculation corrected, nothing added | 1.1.2 (patch) |
| A new function, nothing removed | 1.2.0 (minor) |
| `@Deprecated` added to a function | 1.2.0 (minor) |
| The deprecated function removed | 2.0.0 (major) |
| The same function now answers on a different thread | 2.0.0, unless you give it a new name |

This is semantic versioning, usually shortened to **SemVer**. A version that is not finished carries a suffix: `2.0.0-alpha01`, then `-beta01`, then `-rc01` (release candidate), then plain `2.0.0`. A version ending in `-SNAPSHOT` may be overwritten at any time and is only for trying things out.

### 1 · In one line

A version number is only a promise if a tool proves it — and for Android libraries the promise worth copying is AndroidX's: strict SemVer on binary compatibility, with `alpha → beta → rc → stable` describing how much of the API is still allowed to move.

### 2 · The problem it solves

"1.4.2" tells a consumer nothing unless they know what you meant by it. Before conventions settled, Android library versions were marketing numbers: support-library `23.2.0` shipped a behaviour change to `AppCompat` vector drawables that broke apps; SDKs jumped `1.x → 4.x` for a rebrand; others stayed on `0.x` for years while being production-critical. Consumers responded rationally by pinning exact versions and never upgrading — which is precisely the outcome that gets your security fixes ignored.

The pre-release ladder solves a different problem: an API needs real users before it can be declared stable, but real users cannot adopt something that might vanish. `alpha`/`beta`/`rc` let you ship to willing early adopters with an explicit, machine-readable statement of how much churn they are accepting.

### 3 · Example

```kotlin
// gradle.properties — single source of truth, read by every module.
// VERSION_NAME=2.4.0
// GROUP=com.example.sdk

// build.gradle.kts (root) — one version for the whole train.
allprojects {
    group = providers.gradleProperty("GROUP").get()
    version = providers.gradleProperty("VERSION_NAME").get()
}
```

```kotlin
// bom/build.gradle.kts — a BOM so consumers pin one number, not seven.
plugins {
    `java-platform`
    `maven-publish`
}

dependencies {
    constraints {
        api("com.example.sdk:sdk-core:${project.version}")
        api("com.example.sdk:sdk-payments:${project.version}")
        api("com.example.sdk:sdk-compose:${project.version}")
    }
}

publishing {
    publications {
        create<MavenPublication>("bom") {
            from(components["javaPlatform"])
            artifactId = "sdk-bom"
        }
    }
}
```

```kotlin
// Consumer side — one version to bump, no mismatched modules possible.
dependencies {
    implementation(platform("com.example.sdk:sdk-bom:2.4.0"))
    implementation("com.example.sdk:sdk-core")
    implementation("com.example.sdk:sdk-payments")
}
```

```mermaid
stateDiagram-v2
    [*] --> alpha: first public drop
    alpha --> alpha: API still moving
    alpha --> beta: API review passed, feature-complete
    beta --> beta: functional fixes only
    beta --> rc: no further source changes expected
    rc --> stable: verification passed
    rc --> beta: blocking defect found
    stable --> minor: additive change, ABI gate green
    minor --> stable
    stable --> deprecated: replacement shipped
    deprecated --> major: removal
    alpha --> [*]: experiment abandoned
```

And the changelog entry that makes the number mean something:

```markdown
## 2.4.0 (2026-12-02)

### Added
- `PaymentClient.createSessionOrNull` — returns `null` instead of throwing. (#412)

### Deprecated
- `PaymentClient(HttpUrl)` — use `PaymentClient.create(PaymentConfig)`. Removed in 3.0.

### Behaviour changes ⚠️
- `SyncEngine.start` reports a missing network after 10 seconds instead of 30.
  Nothing in your code has to change. If you show your own waiting message, check
  that it does not promise a longer wait. (#398)

### Compatibility
- Binary compatible with 2.x. ABI diff: additions only.
- minSdk unchanged (23). Built with Kotlin 2.5.0 and AGP 9.5.3.
```

### 4 · Why it was designed this way

AndroidX's model is the reference implementation, and each rule exists for a reason worth stealing:

- **Binary compatibility is *required* across minors; source compatibility is only *strongly encouraged*.** This asymmetry is deliberate. Requiring source compatibility would force a major bump for quality-of-life work like adding nullability annotations or generics — which AndroidX explicitly calls disruptive to the ecosystem.
- **Behavioural compatibility is required across minors too.** APIs must behave as documented, and undocumented-but-observed behaviour deserves special care because consumers build on it.
- **Adding `@Deprecated` is a minor change**, not a patch — it is an API modification.
- **Major bumps are strongly discouraged for "core" artifacts** that other libraries depend on. If a widely-depended-on artifact goes to 2.0, every dependent must migrate before any app can adopt it, so the ecosystem stalls. "Leaf" artifacts that apps depend on directly have a much easier time.
- **A major bump in a SemVer dependency forces a major bump in you.** If you expose a dependency's types and that dependency goes 1.x → 2.x, your own compatibility promise cannot hold.

What each pre-release stage promises, per AndroidX:

| Stage | Format | Promise |
|---|---|---|
| Alpha | `1.0.0-alphaXX` | Feature development and API stabilisation. The API *will* change. |
| Beta | `1.0.0-betaXX` | Functional stabilisation. **Suitable for production use.** |
| RC | `1.0.0-rcXX` | Verification phase. Only release-blocking fixes. |
| Stable | `1.0.0` | Recommended for production; full compatibility policy in force. |
| Snapshot | `1.1.0-SNAPSHOT` | Internal/nightly. Mutable; never a dependency of a released app. |

Note the detail most teams get wrong: **beta, not RC, is the "safe for production" line.** AndroidX also explicitly discourages `-devXX`: if a release cannot meet the alpha bar, it should not be public.

### 5 · 🏗️ How it works internally

Gradle orders versions with a rich comparator, and the pre-release ladder is not free-form text — it works because of specific rules:

- Gradle splits a version into parts at `.`, `-`, `_` and `+`, and also between letters and digits. Numbers compare as numbers, so Gradle puts `alpha10` after `alpha9`. The SemVer rules do not split `alpha10`; they compare it as text, and there `alpha10` comes *before* `alpha9`. Other tools follow that rule. **Always write two digits** (`alpha01` to `alpha99`), and both orders agree.
- A version with a word after the number is lower than the same version without it, so `1.0.0` beats `1.0.0-rc01`. Among the words, `dev` is lowest, ordinary words such as `alpha` and `beta` follow in alphabetical order, and after them `rc`, `snapshot`, `final`, `ga`, `release` and `sp`, in that order.
- `-SNAPSHOT` is a **changing** version: Gradle caches it for 24 hours by default rather than treating it as immutable. That single fact is why a `-SNAPSHOT` must never appear in a released app's dependency list — the bytes behind the coordinate are not reproducible.
- Dynamic versions (`1.+`, `[1.0,2.0)`) resolve at build time against the repository's `maven-metadata.xml`. They make a build non-reproducible and are the reason a library that never changed can "suddenly break" for a consumer.

For a multi-module release, the mechanism that keeps consumers sane is a **BOM** (a `pom`-packaging publication whose `dependencyManagement` block pins every module's version). The consumer writes `implementation(platform("com.example:sdk-bom:2.4.0"))` once and then declares modules without versions; Gradle's platform resolution constrains them all to the same release.

### 6 · ⚠️ Caveats & gotchas

- **Write `alpha01`, not `alpha1`.** Tools disagree about whether `alpha10` comes after `alpha9`.
- **The Kotlin version you compile with reaches your users.** The POM of the first example lists `kotlin-stdlib:2.5.0`, so every app that uses `backoff` 1.0.0 is moved to at least that standard library, and its Kotlin compiler must be able to read code from yours (on the JVM, one language version behind is enough). If your users upgrade slowly, set `languageVersion`, `apiVersion` and `coreLibrariesVersion` in the `kotlin {}` block to an older release that you support.
- **`-SNAPSHOT` in a shipped app is a reproducibility hole.** Gradle's 24-hour changing-module cache means two CI runs of the same commit can produce different APKs.
- **A dependency's major bump forces yours** if the dependency's types appear in your public signatures. Audit `api` dependencies before promising a compatibility window.
- **Bumping minSdk is a breaking change for someone**, even though no signature changes. AndroidX-style policy: raise it only on a major, and announce it well ahead.
- **A BOM does not force a version** — it *constrains* one. A consumer can still override, and a transitive dependency on a newer module can win Gradle's conflict resolution. If you need a hard pin, publish an actual platform with `enforcedPlatform` semantics and understand the consequences.
- **A real break of behaviour is not a minor change**, even if you document it well. Moving a callback from a background thread to the main thread can freeze a user's screen. Give the new behaviour a new name, or wait for the next major version.
- **Behaviour changes deserve their own changelog section.** Consumers scan for "Removed"; the thing that actually breaks them at runtime is usually under "Changed".

### 7 · 🧠 Misconceptions

- *"RC is the first version safe for production."* AndroidX says **beta** is suitable for production; RC is the verification phase. Waiting for RC costs you the feedback beta was designed to collect.
- *"Alpha means unusable."* Alpha means the API will change. Plenty of alpha AndroidX artifacts are functionally solid — the risk you accept is migration cost, not defects.
- *"0.x means SemVer does not apply."* It means you have declared *no* compatibility window, and consumers should expect breakage in every release. If you actually intend stability, ship 1.0.
- *"A major bump is how you show the library is thriving."* In AndroidX's model it is the opposite: a major bump on a core artifact fragments the ecosystem because every dependent must migrate before any app can. Majors are a cost, spent reluctantly.
- *"Patch releases can include small API additions."* An addition is a minor. A patch is for behaviour that was already documented and was broken.

### 8 · ✅❌ Pros & cons

| Approach | ✅ | ❌ | Cost |
|---|---|---|---|
| Strict SemVer + ABI gate | Consumers can upgrade minors blind; the number is trustworthy | Constrains design; forces bridges and majors | One CI gate; occasional API awkwardness carried for a major cycle |
| AndroidX pre-release ladder | Real feedback before freezing; explicit risk contract | More release ceremony; more version strings to track | ~4 extra publications per 1.0 cycle |
| Per-module independent versions | Each module releases when ready | Consumers face a version matrix; mismatch bugs | Support burden; a BOM becomes mandatory |
| Single lock-step version + BOM | One number for consumers; no mismatch possible | Every module republishes even when unchanged | Larger repository footprint; noisier release notes |
| CalVer (`2026.08.0`) | Communicates recency; no compatibility argument | Says nothing about breakage; hostile to dependency resolution | Consumers must read notes for every upgrade |
| `-SNAPSHOT` for internal consumers | Fast iteration, no version bumps | Non-reproducible; 24-hour caching surprises | Fine internally, never for released apps |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| Public library, API still moving | `1.0.0-alphaNN` with a real changelog | Shipping `0.x` forever with no policy |
| Feature-complete, want production feedback | `1.0.0-betaNN` and say "production-ready" | Holding everything back until 1.0 |
| Multi-module SDK released together | Lock-step version + published BOM | Independent versions and a compatibility matrix in the README |
| Multi-module SDK with genuinely independent lifecycles | Independent versions, documented pairwise support | Lock-step, which forces pointless republishes |
| Internal library, consumers in your org | `-SNAPSHOT` from `main` + tagged releases | Full Central ceremony |
| Breaking change is unavoidable | Batch several into one major, publish a migration guide | Dribbling breaks through minors |
| A "core" artifact other libraries depend on | Avoid the major; find a compatible design | 2.0, which strands the ecosystem |

### 10 · 🔍 How to observe it

```bash
# What versions exist, and in what order does Gradle rank them?
curl -s https://repo1.maven.org/maven2/com/example/sdk-core/maven-metadata.xml

# Prove a minor really is compatible before tagging:
./gradlew checkKotlinAbi                             # ABI gate
java -cp "compat-caller.jar:library-new.jar:kotlin-stdlib-2.5.0.jar" com.example.compat.MainKt   # compiled earlier, see the break gallery

# What will a consumer actually resolve, given their other dependencies?
./gradlew :app:dependencyInsight --dependency com.example.sdk:sdk-core \
  --configuration releaseRuntimeClasspath
```

`dependencyInsight` is the tool that answers "why did the consumer get 2.1.0 when they asked for 2.0.0?" — usually a transitive constraint or a BOM, and always worth confirming before blaming the library.

### 11 · 📚 References

- AndroidX versioning — SemVer policy, pre-release cycle definitions, major-version ecosystem implications: <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/versioning.md>
- AndroidX API guidelines (behaviour-change policy across minors): <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/>
- Central requirements — versions must not end in `-SNAPSHOT` for a release deployment: <https://central.sonatype.org/publish/requirements/>
- Semantic Versioning 2.0.0 is the base specification AndroidX layers its pre-release cycle onto.

---

## The AAR format — anatomy

`Backoff` was packed as a **JAR**, a zip file with compiled classes. Now suppose you publish a payment button. It needs a colour and a text size, an icon, and the internet permission. None of these is a class, so a JAR has no place for them.

An **AAR** (Android Archive) is also a zip file, with places for exactly those things. When an app uses it, the Android build takes it apart and mixes each piece into the app: your colours go among the app's colours, your permission into the app's manifest. That mixing is convenient, and it is where most of the trouble with AARs comes from.

You can look inside any of them with a zip tool. The tree in *How it works internally* is a map of what you will find.

### 1 · In one line

An AAR is a zip whose only mandatory entry is `AndroidManifest.xml`; optional payloads carry bytecode, resources, consumer keep rules, packaged lint checks, native libraries and build metadata.

### 2 · The problem it solves

Before the AAR (introduced with the Gradle-based build in 2013), sharing Android UI code meant one of two bad options. **Library projects** — source-level dependencies referenced by relative path in `project.properties` — could not be published to a repository at all, so distribution meant "check out this folder next to yours". **JAR distribution** could carry code but not resources, so widgets shipped as a JAR plus a README telling you to copy `attrs.xml`, `styles.xml`, and nine drawables into your own `res/` and hope the names did not collide. ActionBarSherlock's installation instructions were a monument to this.

The AAR exists so a single coordinate can carry a complete Android component.

### 3 · 🏗️ How it works internally

```text
my-library-release.aar                    ← an ordinary zip; `unzip -l` it
├── AndroidManifest.xml                   ← mandatory; merged into the consumer's manifest
├── classes.jar                           ← optional; your compiled bytecode
├── R.txt                                 ← optional; flat "int color pay_brand 0x0" symbol list
├── res/                                  ← optional source-form resources
├── assets/                               ← optional raw files, addressed via AssetManager
├── libs/*.jar                            ← optional bundled local JARs
├── jni/
│   ├── arm64-v8a/libexample.so
│   └── x86_64/libexample.so              ← build/package for 16 KB page-size devices
├── proguard.txt                          ← from consumerProguardFiles; applied to the app's R8 run
├── lint.jar                              ← from lintPublish; loaded by the consumer's lint
├── public.txt                            ← declared-public resource subset
├── api.jar                               ← optional ABI-only jar used to skip recompilation
├── prefab/                               ← native headers + module metadata for C/C++ consumers
└── META-INF/
    └── com/android/build/gradle/aar-metadata.properties
```

`aar-metadata.properties` is the entry nobody looks at until it fails a build. It records fields such as `minCompileSdk`, `minCompileSdkExtension`, `minAndroidGradlePluginVersion`, desugaring requirements and AAR format versions. When a consumer compiles below the declared SDK floor, the resulting dependency error comes from this file — a deliberate fail-fast rather than a mysterious linkage failure later. In the DSL, the AGP floor property is named `minAgpVersion`; the serialized property name differs.

The generation path: `assembleRelease` → Kotlin/Java compile to `.class` → jar them into `classes.jar`; AAPT2 compiles `res/` into intermediate `.flat` files and emits `R.txt` and `public.txt`; the manifest processor merges your library manifest with placeholders; the `consumerProguardFiles` inputs are concatenated to `proguard.txt`; the `lintPublish` configuration's jar is copied to `lint.jar`; native outputs and prefab metadata are staged; and finally the `bundleReleaseAar` task zips it all. Note that `res/` is *not* compiled into the AAR — AAPT2's compiled form is an implementation detail of the consumer's merge step.

### 4 · Example

```bash
# Build and inspect — every claim above is verifiable in ~20 seconds.
./gradlew :library:assembleRelease
unzip -l library/build/outputs/aar/library-release.aar

# The compatibility gate nobody reads until it fires:
unzip -p library/build/outputs/aar/library-release.aar \
  META-INF/com/android/build/gradle/aar-metadata.properties
# aarFormatVersion=1.0
# aarMetadataVersion=1.0
# minCompileSdk=34
# minCompileSdkExtension=0
# minAndroidGradlePluginVersion=1.0.0
# coreLibraryDesugaringEnabled=false

# Which consumer keep rules did you actually ship?
unzip -p library/build/outputs/aar/library-release.aar proguard.txt

# Which of your resources are declared public API?
unzip -p library/build/outputs/aar/library-release.aar public.txt

# Real descriptors, not intent:
unzip -o library/build/outputs/aar/library-release.aar classes.jar -d /work/aar
javap -p -classpath /work/aar/classes.jar com.example.payments.PaymentClient
```

```kotlin
// library/build.gradle.kts — the DSL that produces each entry above.
android {
    namespace = "com.example.payments"        // → package of the generated R/BuildConfig
    compileSdk = 37
    defaultConfig {
        minSdk = 23
        consumerProguardFiles("consumer-rules.pro")   // → proguard.txt
        // Narrow the compatibility gate only after testing against this SDK:
        aarMetadata { minCompileSdk = 34 }
    }
    buildFeatures { buildConfig = false }             // one fewer class in classes.jar
    resourcePrefix = "pay_"                            // lint-enforced; prevents name collisions
}

dependencies {
    lintPublish(project(":library-lint"))              // → lint.jar
}
```

```xml
<!-- library/src/main/res/values/public.xml → becomes public.txt.
     Declaring ANY resource public makes every undeclared one private. -->
<resources>
    <public name="pay_button_height" type="dimen" />
    <public name="pay_brand_primary" type="color" />
</resources>
```

### 5 · Why it was designed this way

Each entry corresponds to something the consumer's build must *do*, not merely something to unpack:

- **`classes.jar` rather than loose `.class` files** — when the library has bytecode, the JVM/Kotlin toolchain can treat it as an ordinary classpath entry with no Android awareness.
- **`res/` in source form, not a compiled `.arsc`** — because the consumer must *merge* your resources with theirs, resolve overrides, and assign final IDs. A pre-compiled resource table could not be merged.
- **`R.txt`** — a flat symbol list, so the consumer can generate an `R` class (the generated list of resource ids) for your package without reading your resources again.
- **`AndroidManifest.xml`** — because a library can legitimately need permissions, `<queries>`, providers, and `<meta-data>`; those must merge into the app's manifest.
- **`proguard.txt`** — because only the library author knows which of their classes are reached by reflection, JNI, or a generated adapter. Shipping the rules inside the artifact is the difference between "works when minified" and a support ticket.
- **`lint.jar`** — so the author's misuse checks run in the consumer's build (see [Shipping a custom lint rule with your library](#shipping-a-custom-lint-rule-with-your-library)).
- **`public.txt`** — because every resource in `res/` is otherwise public API. This file narrows the set consumers are supposed to reference.
- **`prefab/`** — headers and metadata so a consumer's C/C++ build can link your native library, which `jni/*.so` alone does not enable.

### 6 · ⚠️ Caveats & gotchas

- **`res/` is merged.** Two AARs (or your AAR and the app) declaring `<color name="primary">` collide: the app wins, and among AAR dependencies the library listed first in the consumer's `dependencies` block wins. A `resourcePrefix` is the practical defence, and it is lint-enforced rather than compiler-enforced.
- **Declaring one `<public>` resource makes every other resource private.** This is a cliff, not a slope: adding your first `public.xml` entry can produce a wall of `PrivateResource` lint errors in consumer projects.
- **Manifest entries are not suggestions.** A `<uses-permission>` in your AAR appears in the consumer's merged manifest and their Play Console data declarations. If it is optional, document `tools:node="remove"` for consumers who do not want it.
- **`minCompileSdk` in `aar-metadata.properties` is a hard gate.** Since AGP 9 its default is your own `compileSdk`, so building against a brand-new one silently forces every consumer to upgrade theirs. Set `aarMetadata { minCompileSdk = … }` deliberately if you can support older ones.
- **Native `.so` files must support 16 KB memory pages**, because Google Play requires it of apps that target API 35 or higher, and that includes the libraries inside them ([29](29-ndk-jni-native-and-16kb-pages.md) shows how to check). They must also cover the processor types your users ship. (Here ABI means a processor type such as `arm64-v8a`, a different use of the word from the rest of this chapter.) An AAR carrying only `arm64-v8a` will fail at runtime on an x86_64 emulator.
- **`classes.jar` is not minified** unless you set `isMinifyEnabled = true` for the library, an advanced step that needs rules for your whole public API. Your library's dead code lives in the AAR and is removed (or not) by the *consumer's* R8 run. Broad keep rules in your `proguard.txt` directly cost them DEX size.
- **A library `BuildConfig` is usually waste.** It adds a class to every consumer and its `DEBUG` field reflects *your* build type, not theirs — a persistent source of confusion. Turn it off.

### 7 · 🧠 Misconceptions

- *"An AAR is a JAR with resources."* Structurally it is a zip *containing* a JAR. You cannot put an AAR on a `javac` classpath; the consumer's build must transform it first.
- *"Resources in an AAR are compiled."* They are shipped in source form precisely so the consumer's AAPT2 can merge and re-number them. The compiled resource table is created in the *app's* build.
- *"`android { namespace }` is the Central namespace."* Unrelated. The AGP `namespace` sets the package for the generated `R`/`BuildConfig`; the Central namespace is your verified `groupId` prefix.
- *"Shipping `proguard.txt` is optional if I document the rules."* Documentation puts the burden on every consumer and fails silently in release builds only. `consumerProguardFiles` is the mechanism that exists for this.
- *"`public.txt` is a security boundary."* It is a lint signal. A determined consumer can reference a private resource; they just get a warning.

### 8 · ✅❌ Pros & cons

| AAR entry | ✅ | ❌ | Cost to the consumer |
|---|---|---|---|
| `classes.jar` | Prebuilt; no compile in consumer builds | Not shrunk; you ship everything | DEX size until their R8 proves it dead |
| `res/` | Complete components, themable | Global namespace; collisions are silent | Merge time per build; ID renumbering |
| `AndroidManifest.xml` | Self-contained components/permissions | Merges into their app and their Play declarations | Manifest-merger conflicts to resolve with `tools:` |
| `proguard.txt` | Minified builds just work | Over-broad rules block their optimisation | Directly measurable DEX/size cost |
| `lint.jar` | Misuse caught at their build time | Noisy checks get globally suppressed | Lint runtime per build |
| `jni/*.so` | Native capability with no NDK setup for them | Multiplies APK size per ABI | Several MB per ABI unless split |
| `public.txt` | Narrows accidental API | Cliff behaviour; churn in consumer lint | One-off cleanup |
| `api.jar` | Consumer recompiles skipped on ABI-neutral changes | Extra artefact | None; build-time win |

### 9 · 🎯 When to use / avoid

| Payload | Ship it when | Ship instead |
|---|---|---|
| `res/` | Your component genuinely renders or is themed | Compose-only library with no XML resources → skip `res/` entirely |
| Manifest entries | The component needs a provider, permission, or `<queries>` | It is optional → document the entry, let the consumer add it |
| `proguard.txt` | Reflection, JNI, serialization, or generated adapters exist | Nothing reflective → ship no rules; do not "keep everything just in case" |
| `lint.jar` | A rule prevents a real misuse (wrong `Context`, wrong thread) | The rule is stylistic → put it in the README |
| `jni/*.so` | Native code is the point | It is one small helper → consider pure Kotlin and drop the ABI matrix |
| `public.txt` | Consumers must reference tokens/dimens by name | No resource is meant to be referenced → skip; do not create the cliff for nothing |
| `BuildConfig` | Practically never in a library | Turn it off with `buildFeatures { buildConfig = false }` |

### 10 · 🔍 How to observe it

```bash
# The whole anatomy, from the outside:
unzip -l library/build/outputs/aar/library-release.aar

# What the consumer will actually merge from you:
./gradlew :app:assembleRelease
cat app/build/outputs/logs/manifest-merger-release-report.txt
find app/build/intermediates/merged_res -name '*pay_*'

# Native alignment and ABI coverage:
unzip -l library-release.aar | grep '\.so$'
```

For a published artifact you do not build, `curl` it straight from Maven Central and unzip — the coordinates map to `…/group/path/artifact/version/artifact-version.aar`.

### 11 · 📚 References

- Android developers — *Create an Android library* (AAR vs JAR, what an AAR can carry): <https://developer.android.com/studio/projects/android-library>
- Android developers — publication variants and Gradle Module Metadata: <https://developer.android.com/build/publish-library/configure-pub-variants>
- Android developers — R8/keep-rule model that consumes your `proguard.txt`: <https://developer.android.com/topic/performance/app-optimization/enable-app-optimization>
- Related: [16 · Gradle, build, R8 & delivery](16-gradle-build-r8-delivery.md) for the app-side build pipeline.

---

## AAR consumption

Your AAR is in somebody's app. They call your button colour `R.color.pay_brand` and it works. Then they turn on code shrinking for the release, and your library crashes, because the shrinker removed a class that you only look up by name. Another user finds that your grey has replaced their grey, because both were called `primary`.

Neither fault can be seen in your own project. They happen when your package is merged into someone else's build. This topic follows the pieces through that merge, so that you can prevent both.

### 1 · In one line

Every entry of your AAR becomes a task in someone else's build — manifest merge, resource merge, R generation, classpath, R8 rules, lint — and the defaults changed in ways that make careless libraries measurably expensive.

### 2 · The problem it solves

The historically painful part was the **R class**. Until AGP 8.0, `R` was *transitive*: a module's generated `R` re-exported every symbol from every dependency, recursively. In a 200-module app with a design-system AAR, `app.R` contained tens of thousands of fields, and every module's `R` had to be regenerated whenever any dependency's resources changed — so adding one colour to a leaf library recompiled most of the app. Non-transitive R classes fix this by making each module's `R` contain only its own resources; you reference someone else's with their package (`net.skyscanner.backpack.R.color.bpkSkyBlue`). Less to generate, and — the real win — an unrelated resource change no longer invalidates unrelated modules.

`android.nonTransitiveRClass=true` is the default from AGP 8.0 onward. A library can still switch it off for its own build, as Backpack does in its [`gradle.properties`](https://github.com/Skyscanner/backpack-android/blob/main/gradle.properties). That affects Backpack's own `R` classes. The app that uses Backpack decides for itself.

### 3 · Example

```kotlin
// ── Library side: ship the rules, don't document them. ────────────────────────
// library/consumer-rules.pro  →  becomes proguard.txt inside the AAR
//
//   # Moshi looks for a class named <Model>JsonAdapter, so both names must stay.
//   -keepnames class com.example.payments.model.**
//   -keep class com.example.payments.model.**JsonAdapter { <init>(...); }
//   # JNI entry points are resolved by exact name from native code.
//   -keepclasseswithmembernames,includedescriptorclasses class com.example.payments.Native {
//       native <methods>;
//   }
//   # NOT this — it pins the whole SDK and blocks the consumer's shrinking:
//   # -keep class com.example.** { *; }

android {
    defaultConfig { consumerProguardFiles("consumer-rules.pro") }
    resourcePrefix = "pay_"
}

dependencies {
    api(libs.okhttp)                 // appears in a public signature, so it must be `api`
    implementation(libs.moshi)       // internal only → hidden from consumers
    compileOnly(libs.androidx.compose.runtime)  // optional integration; caller supplies it
}
```

```kotlin
// ── Consumer side: a real duplicate-class conflict, diagnosed and fixed. ──────
//
// Symptom (task checkReleaseDuplicateClasses; the debug build has the same check):
//   > Duplicate class okhttp3.internal.Util found in modules
//     okhttp-4.12.0.jar (com.squareup.okhttp3:okhttp:4.12.0) and
//     payments-shaded-1.2.0-runtime.jar (com.example:payments-shaded:1.2.0)

// Step 1 — who brings each copy onto the graph?
//   ./gradlew :app:dependencyInsight --dependency com.squareup.okhttp3:okhttp \
//       --configuration releaseRuntimeClasspath
//
//   It lists only the app's own dependency. payments-shaded does not appear, because it
//   never declared OkHttp. That is the clue: the second copy must be inside its files.
//
// Step 2 — is it a real duplicate (same FQCN, two artifacts) or a version conflict?
//   unzip -o payments-shaded-1.2.0.aar classes.jar && unzip -l classes.jar | grep okhttp3/
//   Gradle chooses one version of what is *declared*. It cannot see classes that were
//   copied into another library, and `exclude` cannot remove them either.

// Step 3 — the fix: use an artifact that declares OkHttp instead of containing it.
// If there is none, only the library's author can repair this.
dependencies {
    implementation("com.example:payments:1.2.0")
}

// A different case: a version conflict (two versions of the same coordinate, not two copies):
// constrain rather than force; constraints take part in conflict resolution
// and are published in your .module metadata.
dependencies {
    constraints {
        implementation("com.squareup.okhttp3:okhttp:4.12.0") {
            because("payments 1.2.0 was tested with OkHttp 4.12.0")
        }
    }
}

android {
    packaging {
        // And for duplicate *files* that are not classes:
        resources.excludes += "META-INF/NOTICE.md"
        resources.pickFirsts += "META-INF/kotlinx_coroutines_core.version"
    }
}
```

The lesson for the library's author: **shading** created the problem. Shading means copying another library's classes into your own package. Relocating OkHttp into your own package (`com.example.internal.okhttp3.*`) would have avoided the duplicate but doubles your DEX contribution, breaks the consumer's ability to configure a shared connection pool or interceptors, and hides the dependency from every SCA/CVE scanner the consumer runs. Copying classes without relocating — as in the trace above — is strictly worse: same size cost, plus a guaranteed collision.

### 4 · Why it was designed this way

The consumer's build cannot simply "use" your AAR, because Android resources have global identity. Three design decisions follow:

- **Resources merge with an explicit priority order.** The app overrides library resources; when two AAR dependencies define the same resource, the dependency listed first wins. That same mechanism makes accidental collisions silent, which is why `resourcePrefix` exists.
- **The manifest merges with markers rather than by concatenation.** `tools:node`, `tools:replace`, and `tools:remove` exist because two libraries can legitimately disagree about `android:allowBackup` or a provider's authority, and the build must fail loudly or resolve explicitly rather than pick one at random.
- **Keep rules travel with the artifact.** R8 runs once, in the app, over everything. Only you know that `PaymentEventAdapter` is instantiated reflectively by name. `consumerProguardFiles` puts that knowledge in the artifact rather than in a README.
- **Lint checks travel with the artifact too.** `lintChecks` applies a check to *your* module's own build; `lintPublish` packages it into the AAR so it runs in the consumer's build. The distinction exists because most library rules are about how *callers* use the API, which your own build never exercises.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    A["implementation com.example:payments:1.2.0"] --> B["Resolve .module / POM & match variant attributes"]
    B --> D["Download + cache AAR"]
    D --> E["Artifact transform:<br/>unzip AAR to intermediates"]
    E --> F["classes.jar + proguard.txt"]
    E --> G["res/ + R.txt + AndroidManifest.xml"]
    E --> J["lint.jar → lint IssueRegistry"]
    E --> K["jni/*.so + assets/ → packaging"]
    G --> L["AAPT2 link + Manifest Merger"]
    F --> N["D8 / R8 with consumer keep rules"]
    L --> O["APK / AAB"]
    N --> O
    K --> O
    J --> P["lint-results-release.html"]
```

The step most people never see is **artifact transforms**. Gradle does not unzip your AAR inside a task; it registers a transform from the `aar` artifact type to `classes.jar`, `android-res`, `android-manifest`, `android-consumer-proguard-rules`, `android-lint` and friends. Transform outputs are cached in `~/.gradle/caches/<Gradle version>/transforms` and shared across projects and builds. That is why the first build after adding a dependency is slow and every subsequent one is not, and why a corrupted transform cache produces baffling "class not found in a dependency that obviously has it" errors that a `--refresh-dependencies` or cache wipe fixes.

R8 then receives, in one rule set: the app's own rules, `getDefaultProguardFile(...)`, and the `proguard.txt` of *every* AAR and the `META-INF/proguard/` rules of every JAR on the runtime classpath. R8 has no notion of "this rule came from a library"; a `-keep class com.example.** { *; }` in your AAR is exactly as binding as one the app wrote. Since AGP 9.3 an app can enable optimisation with `optimization { enable = true }` and keeps its own rules in `src/<variant>/keepRules/*.keep`, but library-contributed rules still arrive through `consumerProguardFiles` in the AAR.

### 6 · ⚠️ Caveats & gotchas

- **`compileOnly` for optional integrations shifts a compile error into a runtime `NoClassDefFoundError`** if the consumer does not actually have the dependency. Guard the entry point (`Class.forName` check or a separate artifact) and document the requirement.
- **`api` is a promise about a dependency's major version.** Once `okhttp3.HttpUrl` appears in your public signature, OkHttp 5 becomes your breaking change.
- **A consumer's `exclude` can silently delete a dependency you need.** There is no build-time verification that the runtime classpath is complete — the failure is a `NoClassDefFoundError` in production.
- **`resources.pickFirsts` depends on the order of the classpath**, which can change when a dependency changes. Prefer `excludes` for files you know are duplicated metadata.
- **`nonTransitiveRClass` changes consumer source.** If your documentation shows `R.color.pay_brand` and their app is non-transitive, they need `com.example.payments.R.color.pay_brand`. Write the fully-qualified form in your README.
- **Your `lint.jar` runs against the consumer's lint version.** A registry compiled against an older lint API reports "requires a newer/older version of lint"; `CURRENT_API` plus a `Vendor` with a feedback URL is the minimum for a usable check.
- **Manifest merger failures are the consumer's first impression of you.** `android:allowBackup`, `android:label` on `<application>`, and duplicate `<provider>` authorities are the three that generate the most SDK support tickets.

### 7 · 🧠 Misconceptions

- *"Non-transitive R was a Compose-era change."* It is an AGP 8.0 default (available earlier behind the flag) and is about build times in modularised projects, not about Compose. Its main effect is that resource changes stop invalidating unrelated modules.
- *"R8 in my library shrinks what I ship."* By default library modules are not minified into the AAR. `classes.jar` contains everything; shrinking happens once, in the consumer's app build.
- *"`consumerProguardFiles` and `proguardFiles` are the same thing with different names."* `proguardFiles` applies when *this* module's build type is minified (which for a library is essentially never); `consumerProguardFiles` is packaged into the AAR and applied to whoever depends on you.
- *"`lintChecks` publishes my checks."* `lintChecks` only affects the module that declares it. `lintPublish` is what puts `lint.jar` in the AAR.
- *"Shading isolates my dependency, so it is the safe choice."* It duplicates code, breaks shared configuration, defeats the consumer's dependency-vulnerability scanning, and — if you do not relocate packages — guarantees a duplicate-class failure.

### 8 · ✅❌ Pros & cons

| Consumer-facing choice | ✅ | ❌ | Measurable cost |
|---|---|---|---|
| `api` dependency | Consumer can use the type you return | Their conflict is your conflict; major bumps propagate | Larger compile classpath; slower consumer compile avoidance |
| `implementation` dependency | Hidden from their compile classpath; you can swap it | Still on their runtime classpath and in their APK | DEX size of the dependency, minus what R8 removes |
| `compileOnly` | Zero bytes shipped; enables optional integrations | Runtime crash if absent | None if present; `NoClassDefFoundError` if not |
| Narrow `consumerProguardFiles` | Minified builds work; R8 still optimises | Requires knowing exactly what is reflective | A handful of pinned members |
| Broad `-keep class com.example.** { *; }` | Nothing ever breaks under R8 | Blocks shrinking, inlining, class merging, obfuscation of your whole SDK | Depends on your library's size; measure it with a shrunk test app |
| Shaded/relocated dependency | Immune to the consumer's version choice | Duplicate code; no shared config; invisible to CVE scanners | Full second copy of the dependency in their APK |
| `lintPublish` check | Misuse caught at their build time | Must track lint API changes; noise gets suppressed | Seconds of lint time per consumer build |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| Dependency type appears in a public signature | `api` | `implementation`, which is a source break for consumers |
| Dependency used only inside your implementation | `implementation` | `api`, which exports a conflict surface you did not need |
| Optional integration (Compose, WorkManager, an analytics vendor) | `compileOnly` + a guarded entry point, or a separate `-compose` artifact | A hard `implementation` that forces the dependency on everyone |
| Your classes are reflected over by name | Ship precise `consumerProguardFiles` rules | Documenting the rules and hoping |
| You need a dependency version the consumer cannot use | Reconsider the dependency, or publish a separate artifact | Shading, which is a permanent tax on every consumer |
| A misuse causes leaks or wrong-thread bugs | `lintPublish` a check | A README warning |
| Consumers reference your resources by name | Prefix everything (`resourcePrefix`) and document fully-qualified `R` | Generic names like `R.color.primary` |

### 10 · 🔍 How to observe it

```bash
# Why is this dependency here, and at what version?
./gradlew :app:dependencyInsight --dependency com.example:payments \
  --configuration releaseRuntimeClasspath

# What did every AAR contribute to the merged manifest?
cat app/build/outputs/logs/manifest-merger-release-report.txt

# Which keep rules reached R8, and where did each come from?
cat app/build/outputs/mapping/release/configuration.txt

# On AGP 9.3, score your (and your dependencies') keep rules:
./gradlew :app:analyzeReleaseR8Config

# Did your lint.jar load in their build?
./gradlew :app:lintRelease && open app/build/reports/lint-results-release.html
```

`configuration.txt` is the decisive artefact in any "who kept this class?" argument: it is the full, merged R8 configuration including every library's `proguard.txt`.

### 11 · 📚 References

- Android developers — R8 optimisation, keep rules, AGP 9.3 `optimization {}` DSL and the R8 Configuration Analyzer: <https://developer.android.com/topic/performance/app-optimization/enable-app-optimization>
- Android developers — *Create an Android library* (dependency configurations and consumption): <https://developer.android.com/studio/projects/android-library>
- Android developers — Gradle Module Metadata and variant-aware resolution: <https://developer.android.com/build/publish-library/configure-pub-variants>
- Android lint overview (how checks are discovered and run in a consumer build): <https://developer.android.com/studio/write/lint>
- Backpack's public build files as an example: [`gradle.properties`](https://github.com/Skyscanner/backpack-android/blob/main/gradle.properties) and [`Backpack/build.gradle.kts`](https://github.com/Skyscanner/backpack-android/blob/main/Backpack/build.gradle.kts), which shows the split between `api` and `implementation` and uses `lintPublish`.

---

## AAR vs JAR vs prefab vs KMP artifacts

You have three things to publish: the retry calculator, the payment button, and a sound codec written in C++. The calculator is plain Kotlin and useful on a server too. The button needs Android resources. The codec must be usable from other people's C++ code. One kind of package does not suit all three.

The rule of thumb is to take the simplest one that can carry what you ship. A JAR is enough for the calculator, the button needs an AAR, and the codec needs an AAR with *prefab*, an extra folder with C++ headers. If the calculator should also run on iPhones, you publish it for several platforms at once with Kotlin Multiplatform (KMP).

### 1 · In one line

Pick the *narrowest* artifact that carries what you actually ship: a pure-Kotlin JAR builds faster and consumes anywhere, an AAR is for Android payloads, prefab is for native headers, and KMP is a variant-aware publication that produces several of these at once.

### 2 · The problem it solves

The default reflex — "it's for Android, so make it an Android library" — costs real time and reach. An Android library module runs the full AGP pipeline (manifest processing, AAPT2, resource merging, `R` generation, AAR packaging) for a module that may contain nothing but data classes and a `Result` type. It also makes the module unusable from a plain JVM unit test, a Gradle build-logic plugin, a lint module, a desktop tool, or a server sharing your models.

The concrete symptom: a `:core:model` module declared as `com.android.library` adds an Android transform step to every consumer's build and forces Robolectric or an emulator for tests that only exercise pure Kotlin. Converting it to `kotlin("jvm")` removes those build steps and lets its tests run on the JVM.

### 3 · Example

```kotlin
// ── Pure Kotlin/JVM: models, protocol types, pure logic, lint modules. ───────
// core-model/build.gradle.kts
plugins {
    alias(libs.plugins.kotlin.jvm)
    id("maven-publish")
}
kotlin {
    explicitApi()
    compilerOptions { jvmTarget.set(JvmTarget.JVM_11) }
}
publishing {
    publications {
        create<MavenPublication>("jar") { from(components["java"]) }
    }
}
// → core-model-1.0.0.jar. No AAPT2, no manifest, JVM-testable, consumable by
//   Android apps, Gradle build logic, lint modules, and server code alike.
```

```kotlin
// ── AAR: only when an Android payload genuinely exists. ─────────────────────
// ui-components/build.gradle.kts
plugins {
    alias(libs.plugins.android.library)
    id("maven-publish")
}
android {
    namespace = "com.example.ui"
    compileSdk = 37
    defaultConfig { minSdk = 23; consumerProguardFiles("consumer-rules.pro") }
    publishing { singleVariant("release") { withSourcesJar(); withJavadocJar() } }
}
// → ui-components-1.0.0.aar carrying res/, manifest, proguard.txt, lint.jar.
```

```kotlin
// ── Prefab: an AAR whose point is a native library other C++ code links. ────
// native-codec/build.gradle.kts
android {
    namespace = "com.example.codec"
    buildFeatures { prefabPublishing = true }
    prefab {
        create("codec") {
            headers = "src/main/cpp/include"
        }
    }
    externalNativeBuild { cmake { path = file("src/main/cpp/CMakeLists.txt") } }
}
```

```cmake
# Consumer's CMakeLists.txt — this is what prefab/ enables and jni/*.so cannot.
find_package(native-codec REQUIRED CONFIG)
target_link_libraries(app PRIVATE native-codec::codec)
```

```kotlin
// ── Consumer of prefab must opt in: ─────────────────────────────────────────
// app/build.gradle.kts
android { buildFeatures { prefab = true } }
```

### 4 · Why it was designed this way

Each format exists because the previous one structurally could not carry something:

- **JAR** — the JVM's unit of distribution. No manifest, no resources, no ABI-splitting concept. Universally consumable, including by `javac`, Gradle build logic, and lint modules.
- **AAR** — adds the Android payloads (see [The AAR format — anatomy](#the-aar-format--anatomy)). It requires an Android-aware consumer.
- **Prefab** — a directory layout inside an AAR (`prefab/`) describing native modules: headers, ABIs, `libs/`, and a `module.json`. It exists because shipping `.so` files alone lets a consumer *package* your native code but not *compile against it*; CMake/ndk-build need headers and link metadata.
- **KMP publication** — a *root* module plus one module per target, tied together by Gradle Module Metadata. It exists because a single Maven coordinate cannot express "give the Android consumer an AAR, the JVM consumer a JAR, and the iOS consumer a KLib". Only `.module` metadata can.
- **BOM / `java-platform`** — a `pom`-packaging publication with no artifact at all, existing purely to constrain versions.

### 5 · 🏗️ How it works internally

The distinction Gradle actually uses is *artifact type* plus *variant attributes*:

| Format | Gradle component | Key attributes | Consumer requirement |
|---|---|---|---|
| JAR (`kotlin("jvm")`) | `components["java"]` | `org.gradle.usage=java-api`/`java-runtime`, `org.gradle.jvm.version` | Any JVM project |
| AAR (`com.android.library`) | `components["release"]` via `singleVariant`/`multipleVariants` | `org.gradle.libraryelements=aar`; only `multipleVariants` adds `com.android.build.api.attributes.BuildTypeAttr` and product-flavour attributes | AGP-based project |
| Prefab | Payload *inside* an AAR | The same as the AAR it is in | AGP + externalNativeBuild, `buildFeatures { prefab = true }` |
| KMP | `components["kotlin"]` + per-target components | `org.jetbrains.kotlin.platform.type` (`androidJvm`, `jvm`, `native`), `native.target` | Gradle 6+ reading `.module` |
| BOM | `components["javaPlatform"]` | `org.gradle.category=platform` | `platform(...)` / `enforcedPlatform(...)` |

For KMP the resolution is genuinely two-step: the consumer depends on the *root* coordinate (`com.example:shared:1.0.0`); Gradle reads the root `.module`, finds `available-at` records pointing to `shared-android`, `shared-jvm`, `shared-iosarm64`, and re-targets the dependency at whichever module's attributes match the consumer's platform. If the root `.module` is missing — the classic failure when someone publishes with a POM-only flow — resolution fails with "no matching variant", not with a helpful message.

For prefab, AGP exports the AAR's `prefab/` directory into the consumer's CMake as an imported target found via `find_package`. The `module.json` per module names the library, its ABI list, and whether it is static or shared; headers are copied verbatim.

### 6 · ⚠️ Caveats & gotchas

- **A `kotlin("jvm")` module cannot reference `android.*` types.** If a "pure" module imports `android.net.Uri` or `android.os.Parcelable`, it is not pure — either abstract the type or accept the AAR.
- **`jvmTarget` is a compatibility contract for JARs.** A JAR compiled to JVM 17 bytecode cannot be consumed by a project on JVM 11; Gradle's `org.gradle.jvm.version` attribute turns this into a resolution failure rather than a mysterious `UnsupportedClassVersionError`.
- **Prefab requires matching NDK/STL settings.** A `c++_shared` prefab module consumed by a `c++_static` app produces link errors or, worse, two STL copies in one process.
- **Prefab data has a format version.** A consumer's AGP brings its own copy of the Prefab tool, which must understand yours. Test with the oldest AGP that you say you support.
- **KMP without the root `.module` is unusable**, and the failure message points at variant matching rather than at the missing file.
- **Publishing a JAR from an Android module is a trap.** `components["release"]` is an AAR component; there is no supported "just the classes" publication, and hand-rolling one drops the metadata.
- **A KMP Android target still produces an AAR**, with all the AAR obligations — resources, manifest, consumer rules — for its Android artifact.

### 7 · 🧠 Misconceptions

- *"Everything for Android must be an AAR."* Anything with no resources, no manifest contributions, no native code and no `android.*` imports should be a JAR. The build-time and reusability wins are free.
- *"A JAR cannot be used by an Android app."* Android apps consume JARs routinely — OkHttp, Moshi, kotlinx.serialization and Retrofit are all JARs.
- *"Prefab replaces `jni/*.so`."* It complements them: `jni/` makes the library *ship*; `prefab/` makes it *linkable*. An AAR meant only for Kotlin callers needs no prefab.
- *"KMP replaces the AAR."* A KMP library with an Android target publishes an AAR as one of its artifacts; KMP changes the *publication topology*, not the Android artifact format.
- *"A BOM is a dependency."* It has no artifact. It only contributes version constraints, and only when consumed via `platform(...)`.

### 8 · ✅❌ Pros & cons

| Artifact | ✅ | ❌ | Cost |
|---|---|---|---|
| JAR | Fastest to build; JVM-testable; consumable everywhere (apps, build logic, lint, server) | No resources, manifest, or Android APIs | None — strictly cheaper when applicable |
| AAR | Complete Android component; carries keep rules and lint | AGP-only; full AAPT2/manifest pipeline per build | Extra build tasks; artifact-transform step per consumer |
| Prefab AAR | C/C++ consumers can `find_package` and link | NDK/STL/AGP coupling; large binaries | Several MB per ABI; narrow consumer set |
| KMP publication | One coordinate serves Android, JVM, iOS, JS | Metadata complexity; Apple cinterop/link/test requires macOS; larger CI matrix | More artifacts to sign and verify; often a Mac verification job |
| BOM (`java-platform`) | One version for consumers; no mismatch | Another publication to release in lock-step | Trivial build cost; one more coordinate |

### 9 · 🎯 When to use / avoid

| What you are shipping | Publish | Not |
|---|---|---|
| Data models, protocol types, pure algorithms | JAR (`kotlin("jvm")`) | AAR — you pay AGP for nothing |
| A lint rule module | JAR, because lint runs on the build computer | AAR |
| Views, Compose UI, themes, drawables, tokens | AAR | JAR — resources cannot ship |
| Anything contributing a permission, provider, or `<queries>` | AAR | JAR — no manifest |
| Plain Kotlin that needs keep rules for reflection | JAR, with the rules in `src/main/resources/META-INF/proguard/<any name>.pro`; R8 reads them from there | AAR only for the sake of `proguard.txt` |
| Native library other C++ code compiles against | AAR + prefab | Bare `.so` files, which cannot be linked against |
| Native library only your Kotlin calls | AAR with `jni/` only | Prefab — unnecessary coupling |
| Logic shared with iOS/desktop/server | KMP publication | Duplicating the code per platform |
| A multi-module SDK | Add a BOM alongside | A README compatibility matrix |

### 10 · 🔍 How to observe it

```bash
# What did each module actually publish?
./gradlew publishToMavenLocal
find ~/.m2/repository/com/example -type f | sort

# Inspect the variants a consumer can choose from:
cat ~/.m2/repository/com/example/shared/1.0.0/shared-1.0.0.module | jq '.variants[].name'

# Confirm a "pure Kotlin" module really is pure:
./gradlew :core-model:dependencies --configuration compileClasspath | grep -i android

# Prefab payload present?
unzip -l native-codec-release.aar | grep prefab
```

### 11 · 📚 References

- Android developers — *Create an Android library*: AAR vs JAR and what each can contain: <https://developer.android.com/studio/projects/android-library>
- Android developers — publication variants, software components, Gradle Module Metadata (the mechanism behind KMP and multi-variant publishing): <https://developer.android.com/build/publish-library/configure-pub-variants>
- Backpack shows both kinds side by side: [`backpack-lint`](https://github.com/Skyscanner/backpack-android/blob/main/backpack-lint/build.gradle.kts) is a plain Kotlin module with lint rules, and [`Backpack`](https://github.com/Skyscanner/backpack-android/blob/main/Backpack/build.gradle.kts) is an Android library that carries it.
- Related: [22 · KMP and beyond](22-kmp-and-beyond.md).

---

## Local consumption for testing

In step 4 of the first example, a separate project loaded the library from a folder. It is tempting to skip that and test with a sample app *inside* the library's project. That sample uses your source code directly. It never reads the POM, never opens the package, and would work perfectly if you had forgotten to publish half of it.

There are two good ways to test, for two different purposes. While you are changing the library, connect the two projects so that edits appear at once. Before a release, publish to a folder and use only what is in it.

### 1 · In one line

Before you publish, consume your own artifact the way a stranger will — `publishToMavenLocal` for fidelity, `includeBuild` for iteration speed, and never `flatDir`.

### 2 · The problem it solves

"It works in the sample module" is not evidence. A `implementation(project(":library"))` dependency bypasses almost everything publishing does: no POM is generated, no `.module` metadata is written, `api` vs `implementation` scoping is applied from the project model rather than from published metadata, no AAR is zipped, no consumer rules are packaged as `proguard.txt`, no `lint.jar` is produced, and no signing or checksum step runs. Entire classes of failure — a missing `api` declaration, a broken publication component, absent sources jar, a `lintPublish` that was never wired — are invisible until the first real consumer tries.

The historical worst case is `flatDir`, which teams reach for because it looks like the simplest possible test: point Gradle at a folder of AARs. It resolves the file and *nothing else*, so the build compiles green while the real publication is broken.

### 3 · Example

```kotlin
// ── 🟢 Highest fidelity: publish to a disposable repo inside the build dir. ──
// library/build.gradle.kts
publishing {
    repositories {
        maven {
            name = "LocalTest"
            url = uri(rootProject.layout.buildDirectory.dir("local-repo"))
        }
    }
}
// ./gradlew :library:publishReleasePublicationToLocalTestRepository
```

```kotlin
// test-consumer/settings.gradle.kts — a SEPARATE project, not a sibling module.
dependencyResolutionManagement {
    repositories {
        maven { url = uri("../payments-sdk/build/local-repo") }  // your local repo first
        google()
        mavenCentral()
    }
}
```

```kotlin
// test-consumer/build.gradle.kts
dependencies {
    implementation("com.example:payments-android:1.0.0")   // by coordinate — as a stranger would
}
android {
    buildTypes {
        release {
            optimization { enable = true }   // AGP 9.3: proves your consumer rules work
        }
    }
}
```

```kotlin
// ── 🟢 Fastest iteration: composite build. No publish step at all. ──────────
// test-consumer/settings.gradle.kts
includeBuild("../payments-sdk") {
    dependencySubstitution {
        // Usually unnecessary — Gradle matches group:name automatically — but explicit
        // substitution is the fix when your artifactId differs from the project name.
        substitute(module("com.example:payments-android"))
            .using(project(":library"))
    }
}
// Now edits in ../payments-sdk recompile incrementally and are debuggable in one IDE window.
```

```kotlin
// ── 🟢 ~/.m2 route: what Backpack's CONTRIBUTING.md describes. ──────────────
// In the library repo:
//   ./gradlew publishToMavenLocal -Pversion=x.x.x-SNAPSHOT
// In the consumer:
//   repositories { mavenLocal(); mavenCentral() }
//   implementation("net.skyscanner.backpack:backpack-android:x.x.x-SNAPSHOT")
```

```kotlin
// ── 🔴 Do not do this. It compiles and then fails at runtime. ────────────────
repositories {
    flatDir { dirs("libs") }          // no POM, no .module, NO TRANSITIVE DEPENDENCIES
}
dependencies {
    implementation(mapOf("name" to "payments-android-1.0.0", "ext" to "aar"))
}
// Your library's OkHttp dependency is not on the classpath.
// Symptom: NoClassDefFoundError: okhttp3/OkHttpClient at the first network call.

// ── 🔺 File-tree AAR: only to answer "is the bug in the bytes?" ─────────────
dependencies { implementation(files("libs/payments-android-1.0.0.aar")) }
```

### 4 · Why it was designed this way

A sample module in the same project skips almost everything that publishing does. The three ways below differ in how much of it they exercise and how fast they are:

- **`publishToMavenLocal()` + `mavenLocal()`** writes a genuine Maven layout to `~/.m2/repository`, including the POM, `.module` and attached sources/javadoc artifacts. Fidelity is high, but Maven Local does not exercise a remote repository's upload, checksum or validation path; it is also machine-global mutable state.
- **Composite builds (`includeBuild`)** substitute a *project* for an external dependency: Gradle matches the included build's `group:name` against the consumer's declared coordinate and swaps in the project. You get incremental compilation, one IDE window, and breakpoints that step into library source. The cost is that the substitution skips the publication pipeline entirely — the same blind spot as a project dependency, but with the ergonomics of a coordinate.
- **`flatDir`** predates Gradle Module Metadata and exists for legacy binary drops. It has no metadata concept, so it cannot express transitive dependencies at all.

### 5 · 🏗️ How it works internally

| Mechanism | What Gradle resolves | POM | `.module` | Transitives | Fidelity |
|---|---|---|---|---|---|
| `mavenLocal()` after `publishToMavenLocal` | Real Maven layout in `~/.m2/repository` | ✅ | ✅ | ✅ | 🟢 Near-total |
| `includeBuild` (composite) | Project substituted for the coordinate | ❌ generated | ❌ | ✅ from the project model | 🟡 Build-graph only |
| Custom `maven { url = … }` local repo | Real Maven layout in a build directory | ✅ | ✅ | ✅ | 🟢 Total, and disposable |
| `flatDir { dirs("libs") }` | Only the file | ❌ | ❌ | ❌ **silently none** | 🔴 Misleading |
| `files("libs/x.aar")` file-tree | Only the file | ❌ | ❌ | ❌ | 🔺 Emergency only |

Composite-build substitution works through Gradle's `DependencySubstitution` machinery: `includeBuild("../payments-sdk")` makes Gradle read that build's projects, compute each project's `group:name`, and replace any matching external dependency in the consumer with a project dependency. This is why the included build's `group` and the module's `name`/`artifactId` must match the coordinate you declare — a mismatch causes Gradle to silently go to the network instead, and you spend an hour wondering why your changes have no effect.

`flatDir`'s failure is structural rather than a bug: with no POM or `.module`, Gradle has nowhere to read your library's dependencies from. Your library that depends on OkHttp resolves fine, compiles fine, and throws `NoClassDefFoundError: okhttp3/OkHttpClient` at runtime. Gradle even warns that flat-directory repositories cannot support meta-data.

### 6 · ⚠️ Caveats & gotchas

- **`mavenLocal()` is global mutable state.** A stale `1.0.0` from three weeks ago can be picked up by any project on the machine, while overwriting that supposedly immutable coordinate invites cache-dependent results. Use `-SNAPSHOT` versions locally, or a disposable per-build repository directory.
- **`mavenLocal()` first in the repository list can shadow a real dependency**, causing "works on my machine" that CI cannot reproduce. Add it only in a dedicated test-consumer project.
- **Composite builds skip the publication pipeline.** They will never catch a missing `api` scope, a broken `singleVariant` block, an absent sources jar, or a `lintPublish` you forgot. Use them for iteration; use a published artifact for verification.
- **`includeBuild` matches on `group:name`.** If your `artifactId` differs from the Gradle project name (very common — `:library` publishing `payments-android`), automatic substitution misses and Gradle silently resolves from the network. Declare `dependencySubstitution` explicitly.
- **Test the *minified* consumer, not just the debug one.** Missing `consumerProguardFiles` only fails in a release build.
- **Composite builds and configuration cache interact badly in some setups.** If the included build changes configuration-time state, expect cache invalidation; measure before assuming it is faster for your project.

### 7 · 🧠 Misconceptions

- *"`flatDir` is fine for a quick test."* It is the one option that produces a *false positive*: green build, broken runtime, and the failure mode (missing transitives) is exactly what you were trying to validate.
- *"A sample module in the same Gradle build is a consumer test."* It exercises the project model, not the publication. Everything publishing does — metadata, packaging, scoping, signing — is skipped.
- *"`publishToMavenLocal` proves the release will work."* It proves *packaging and metadata*. It does not run Central's validation, which additionally requires signatures, checksums, javadoc/sources jars, and complete POM metadata.
- *"Composite builds are just project dependencies with extra steps."* They let you keep the coordinate-based dependency declaration (so the consumer's build file is the real one) while substituting sources — genuinely useful, but with the same verification blind spot.

### 8 · ✅❌ Pros & cons

| Mechanism | Tag | ✅ | ❌ | Cost per iteration |
|---|---|---|---|---|
| Local `maven { url }` repo in `build/` | 🟢 | Full metadata; disposable; no global state | Publish step each change | One publish task (seconds) |
| `publishToMavenLocal()` + `mavenLocal()` | 🟢 | Full metadata; matches what Backpack documents | `~/.m2` is global and stale-prone | One publish task + cache-staleness risk |
| Composite `includeBuild` | 🟢 | Incremental compile, one IDE, breakpoints into library source | Skips the entire publication pipeline | Near-zero; incremental only |
| `flatDir` | 🔴 | — | No metadata, **no transitives**, false confidence | Fast and wrong |
| `files("libs/*.aar")` | 🔺 | Answers "is it the bytes?" | Same as `flatDir`, plus manual management | Emergency use only |

### 9 · 🎯 When to use / avoid

| Goal | Use | Instead of |
|---|---|---|
| Rapid iteration on library code while debugging a consumer | `includeBuild` | Publishing on every keystroke |
| Verifying the publication before tagging | Local `maven { url }` repo + separate consumer project | `includeBuild`, which cannot see publication problems |
| Letting a colleague try an unreleased change | `-SNAPSHOT` to `publishToMavenLocal` or an internal snapshot repo | Emailing an AAR |
| Verifying consumer keep rules | A consumer project with `optimization { enable = true }` | A debug build, which never runs R8 |
| Verifying `lintPublish` reaches consumers | Published artifact + `./gradlew lint` in the consumer | The library's own `lint` task |
| Bisecting whether a bug is in the bytes or the metadata | File-tree AAR 🔺, once, then delete it | Leaving it in the build |
| Anything at all | Literally any option above | `flatDir` |

### 10 · 🔍 How to observe it

```bash
# Exactly what got published, and is anything missing?
./gradlew :library:publishReleasePublicationToLocalTestRepository
find build/local-repo -type f | sort
# Expect: .aar  -sources.jar  -javadoc.jar  .pom  .module  + .md5/.sha1 for each

# Did composite substitution actually engage? (If not, you are testing the released artifact.)
./gradlew :app:dependencyInsight --dependency com.example:payments-android \
  --configuration releaseRuntimeClasspath
# Substituted:  "com.example:payments-android:1.0.0 -> project :library"

# Prove transitives survive — the check flatDir always fails:
./gradlew -p test-consumer dependencies --configuration releaseRuntimeClasspath
```

### 11 · 📚 References

- Android developers — *Create an Android library*, "Use your library in other projects" (Maven repository, including a local directory, is the recommended sharing mechanism): <https://developer.android.com/studio/projects/android-library>
- Gradle's composite-build and dependency-substitution behaviour is documented in the Gradle user manual (`includeBuild`, `dependencySubstitution`).
- Backpack's [`CONTRIBUTING.md`](https://github.com/Skyscanner/backpack-android/blob/main/CONTRIBUTING.md), section "Deploying locally", describes `./gradlew publishToMavenLocal -Pversion=x.x.x-SNAPSHOT` with `mavenLocal()` in the app.

---

## Maven publishing end to end

The plugin in the first example did a lot out of sight. Here is the same work with Gradle's own tools, so that you can see what it consists of and repair it when it fails.

Three things have to come together. The build must say *what* to publish; Gradle calls that a **software component**, a set of files with their dependencies. A **publication** gives it coordinates and a POM. A **repository** says where it goes. For a Java or Kotlin library the component exists already. For an Android library you must ask for it, because Gradle has to know which build variant you mean.

### 1 · In one line

`maven-publish` turns a Gradle *software component* into immutable coordinates plus POM, `.module` metadata, sources, docs, checksums and PGP signatures — and for an Android library, AGP's `publishing { singleVariant(...) }` block is what creates the component in the first place.

### 2 · The problem it solves

Before AGP 7.1, publishing an Android library meant hand-assembling the publication: declare artifacts manually, hand-write the POM's `<dependencies>` block (because AGP did not expose them), and pick one variant by convention. Every project copied a `gradle-maven-push.gradle` script from another project, subtly wrong in a different way — dependencies missing from the POM being the classic result, producing a library whose consumers got `NoClassDefFoundError` for a transitive nobody declared.

The `publishing {}` DSL fixed this by making AGP produce a real `SoftwareComponent` with correct outgoing variants and dependency scopes, which `maven-publish` then consumes with zero manual artifact wiring.

### 3 · Example

```kotlin
// library/build.gradle.kts — the complete, minimal, correct publication.
plugins {
    alias(libs.plugins.android.library)
    id("maven-publish")
    id("signing")
}

android {
    namespace = "com.example.payments"
    compileSdk = 37
    defaultConfig {
        minSdk = 23
        consumerProguardFiles("consumer-rules.pro")
    }
    // Creates components["release"]; must be present for the publication below.
    publishing {
        singleVariant("release") {
            withSourcesJar()
            withJavadocJar()
        }
    }
}

kotlin { explicitApi() }

// components["release"] exists only after variants are configured.
afterEvaluate {
    publishing {
        publications {
            create<MavenPublication>("release") {
                from(components["release"])
                groupId = "com.example"                    // must match your verified namespace
                artifactId = "payments-android"
                version = providers.gradleProperty("VERSION_NAME").get()

                pom {
                    // Central requires name, description, url, licenses, developers and scm.
                    // inceptionYear, developer email and distribution are useful but optional.
                    name.set("Example Payments Android")
                    description.set("Android SDK for Example Payments checkout and tokenisation.")
                    url.set("https://github.com/example/payments-android")
                    inceptionYear.set("2026")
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
                        }
                    }
                    scm {
                        connection.set("scm:git:https://github.com/example/payments-android.git")
                        developerConnection.set("scm:git:ssh://git@github.com/example/payments-android.git")
                        url.set("https://github.com/example/payments-android")
                    }
                }
            }
        }
        repositories {
            maven {
                name = "LocalTest"
                url = uri(rootProject.layout.buildDirectory.dir("local-repo"))
            }
        }
    }

    signing {
        // CI: the key as text in an environment variable. Local: use the installed gpg.
        val signingKey: String? = System.getenv("SIGNING_KEY")
        val signingPassword: String? = System.getenv("SIGNING_PASSWORD")
        if (signingKey != null) {
            useInMemoryPgpKeys(signingKey, signingPassword)
        } else {
            useGpgCmd()
        }
        // Do NOT make this conditional on a flag that CI might not set:
        // an unsigned deployment reaches Central and fails validation.
        sign(publishing.publications["release"])
    }
}
```

```bash
# Some CI systems damage secrets with several lines. Base64 turns the key into one line.
# Pipe it straight into the secret store; do not leave it in a file.
gpg --armor --export-secret-keys sdk@example.com | base64 | tr -d '\n' | gh secret set SIGNING_KEY_B64
```

```kotlin
// …and decode it in the build, so the secret is never a multi-line env var:
afterEvaluate {
    signing {
        val b64 = System.getenv("SIGNING_KEY_B64")
        if (b64 != null) {
            useInMemoryPgpKeys(
                String(java.util.Base64.getDecoder().decode(b64)),
                System.getenv("SIGNING_PASSWORD"),
            )
        } else {
            useGpgCmd()
        }
        sign(publishing.publications["release"])
    }
}
```

### 4 · Why it was designed this way

Two pieces of metadata exist, and understanding why both are published is the key to the whole flow:

- **The POM** is Maven's model. It carries coordinates, human metadata (name, description, url, licenses, developers, scm) and a flat `<dependencies>` list with a single scope per dependency. It is what Maven users, license scanners, and Central's validator read.
- **Gradle Module Metadata (`.module`)** carries *variants*: each with attributes, capabilities, its own artifact and its own dependency list. This is the only format that can express "the compile classpath gets these dependencies (`api`) and the runtime classpath gets those (`api` + `implementation`)", or "the Android consumer gets the AAR and the JVM consumer gets the JAR". A POM can attach classifier artifacts, but it exposes only one default dependency view; GMM lets Gradle select among distinct compile/runtime/platform variants. GMM is published by default.

Central's requirements then define the rest of the payload, and each has a supply-chain rationale: **sources and javadoc jars** so consumers can inspect and navigate what they depend on; **`.md5` and `.sha1` checksums** (mandatory; `.sha256`/`.sha512` optional) for integrity; **a `.asc` PGP signature per file** for provenance; and a POM containing at minimum correct coordinates, `name`, `description`, `url`, license, developer and SCM information. A version ending in `-SNAPSHOT` is reserved and cannot be a release.

### 5 · 🏗️ How it works internally

```mermaid
flowchart TD
    A["android publishing singleVariant release<br/>withSourcesJar and withJavadocJar"]
      --> B["SoftwareComponent release<br/>apiElements + runtimeElements variants"]
    B --> C["MavenPublication from release component"]
    C --> D["generatePomFileForReleasePublication → .pom"]
    C --> E["generateMetadataFileForReleasePublication → .module"]
    C --> F["bundleReleaseAar → .aar"]
    C --> G["sourceReleaseJar / javaDocReleaseJar"]
    D --> H["signReleasePublication → .asc per file"]
    E --> H
    F --> H
    G --> H
    H --> I["publish…PublicationTo…Repository"]
    I --> J["Maven Repository"]
```

Three details matter in practice:

1. **`singleVariant("release")` must exist before the component does.** `components["release"]` is created by AGP during variant configuration, which is *after* the `publishing {}` block in a script is evaluated. That is why the historical idiom wraps the publication in `afterEvaluate { }`. Declaring the publication without it produces `SoftwareComponent with name 'release' not found`.
2. **`withSourcesJar()` / `withJavadocJar()` register secondary artifacts on the component**, so they are attached to the publication automatically and signed along with everything else. Doing it by hand (`artifact(sourcesJarTask)`) works but is easy to get wrong and bypasses variant metadata.
3. **Signing signs *publication outputs*, not arbitrary files on disk.** `sign(publishing.publications["release"])` adds one `Sign` task for that publication and produces an `.asc` beside each signable artifact/metadata file; Gradle wires publish tasks to depend on it. If the `sign(...)` call itself is conditional and skipped, publication can succeed unsigned and Central rejects it at validation.

### 6 · ⚠️ Caveats & gotchas

- **Choose a `groupId` you can prove you own.** Central verifies the namespace by DNS TXT record on the domain or via GitHub account ownership (`io.github.<user>`). `com.example` is not obtainable; picking it means discovering at deployment time that you cannot publish.
- **`afterEvaluate` is needed because AGP creates its components late** (Android's own publishing guide uses it). It runs a block after the build file has been read, which makes the order of things harder to follow. Helper plugins hide it.
- **Conditional signing is the most common Central failure.** `if (signingKey != null) sign(...)` silently produces an unsigned deployment when the secret is missing. Prefer signing unconditionally in CI and letting the build fail loudly if the key is absent.
- **A javadoc jar is mandatory even for Kotlin libraries.** Central accepts a Dokka-generated one, or a placeholder jar containing a README — but not its absence.
- **AGP 9 enables built-in Kotlin.** Do not also apply `org.jetbrains.kotlin.android`; doing so conflicts with AGP's `kotlin` extension. The top-level `kotlin { explicitApi() }` block remains valid.
- **Standalone Dokka 2 uses the top-level `dokka {}` DSL and `dokkaGeneratePublicationHtml`/`dokkaGeneratePublicationJavadoc` tasks, but it does not create a `javadoc.jar` by itself.** Register a `Jar` task explicitly, or use a publishing helper that wires Dokka output.
- **`compileOnly` dependencies do not appear in the POM at all.** That is correct behaviour, but it means your optional-integration contract exists only in your documentation.
- **`.module` and `.pom` must stay consistent.** Hand-editing the POM with `pom.withXml {}` while GMM says something else produces consumers that resolve differently under Maven and Gradle.
- **Everything is immutable once published.** There is no fix for wrong bytes except a new version.

### 7 · 🧠 Misconceptions

- *"The POM is the contract."* For Gradle consumers, `.module` wins. Variant selection, `api`/`implementation` scoping, and KMP targets are all expressed there and nowhere else.
- *"`maven-publish` alone can publish an Android library."* It needs a component, and only AGP's `publishing {}` block creates one. Without `singleVariant`/`multipleVariants` there is nothing to publish.
- *"Signing is a Maven Central formality."* It is provenance for a public supply chain: the `.asc` ties the bytes to a key published on a keyserver. It lets a user detect a replaced file, provided they check it against a key they trust. Gradle does so only if the project has turned on dependency verification.
- *"`publishToMavenLocal` succeeding means the release will succeed."* Nothing checks a local publication for valid signatures, checksums, a complete POM or ownership of the group name. Central checks all four.
- *"The docs artifact is optional for Kotlin."* Central still requires a `-javadoc.jar`; Dokka is the practical Kotlin generator, and `reportUndocumented = true` plus `failOnWarning = true` can make missing public docs fail the build.

### 8 · ✅❌ Pros & cons

| Approach | ✅ | ❌ | Cost |
|---|---|---|---|
| Raw `maven-publish` + `signing` | No third-party plugin; total control; you understand every line | ~80 lines of boilerplate per module; `afterEvaluate`; you own Portal upload yourself | Highest maintenance; easiest to get subtly wrong |
| Helper plugin (e.g. vanniktech) | Detects AGP/KGP/KMP and configures sources+javadoc automatically; handles Central Portal upload, checksum trimming, in-memory signing | A dependency in your build; behaviour changes between plugin versions | One plugin line + POM properties |
| A shared convention plugin in `build-logic` | One definition for all modules; matches the repo's conventions | You maintain it | Some work up front, little afterwards |
| Copy-pasted `publish.gradle` per repo | Familiar | Diverges silently; the historical source of POMs missing dependencies | Recurring, invisible |
| AGP `withJavadocJar()` / explicitly wired Dokka | Required docs classifier; real navigation when generated from API docs | Documentation build time; standalone Dokka needs an explicit `Jar` task | Tens of seconds per release build |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| One or two modules, want to learn the machinery | Raw `maven-publish` + `signing` | A plugin that hides what is happening |
| Many modules, publishing to Central regularly | A helper plugin, or a `build-logic` convention plugin wrapping the raw DSL | Copy-pasting the block per module |
| Publishing debug + release, or flavour matrices | `multipleVariants { … }` with explicit `includeBuildTypeValues` | Two separate coordinates |
| Java/Kotlin-only artifact | `components["java"]` — no AGP publishing block needed | An Android library module |
| Internal repository only | Same publication, no signing required | Skipping the POM metadata — license scanners still read it |
| KMP module | Let the Kotlin plugin create components; publish all of them | Hand-picking one target |

### 10 · 🔍 How to observe it

```bash
# Does the component even exist? (Catches a missing singleVariant block.)
./gradlew :library:outgoingVariants        # look for the release…Publication variants

# What POM will Central see?
./gradlew :library:generatePomFileForReleasePublication
cat library/build/publications/release/pom-default.xml

# What variants will Gradle consumers see?
./gradlew :library:generateMetadataFileForReleasePublication
jq '.variants[] | {name, dependencies: [.dependencies[]?.module]}' \
   library/build/publications/release/module.json

# Full artifact set — the exact list Central validates:
./gradlew :library:publishReleasePublicationToLocalTestRepository
find build/local-repo -type f | sort
```

A complete release directory contains `.aar`, `-sources.jar`, `-javadoc.jar`, `.pom`, `.module`, an `.asc` for each of those, and `.md5`/`.sha1` for each non-`.asc` file. Anything missing is a validation failure waiting to happen.

### 11 · 📚 References

- Android developers — publication variants, software components, and Gradle Module Metadata (`singleVariant`, `withSourcesJar`, `multipleVariants`): <https://developer.android.com/build/publish-library/configure-pub-variants>
- Sonatype Central — component requirements: sources + javadoc jars, `.md5`/`.sha1` checksums, `.asc` signatures, required POM metadata, `-SNAPSHOT` reservation: <https://central.sonatype.org/publish/requirements/>
- vanniktech Gradle Maven Publish Plugin — automatic AGP/KGP detection, in-memory GPG keys, checksum trimming: <https://vanniktech.github.io/gradle-maven-publish-plugin/central/>
- A real one to read: Backpack's [`BackpackPublishingPlugin.kt`](https://github.com/Skyscanner/backpack-android/blob/main/build-logic/conventions/src/main/kotlin/net/skyscanner/backpack/conventions/BackpackPublishingPlugin.kt) has the same shape in a convention plugin: `singleVariant("release") { withSourcesJar() }`, `afterEvaluate`, `from(components.findByName("release"))` and a full `pom { }` block.

---

## Repositories

Where should a library live? If everyone should be able to use it without any set-up, there is one obvious answer, Maven Central. If only your company may see it, Central is wrong, because anything there is public for ever. And if a colleague wants to try something this afternoon, the full procedure is too much.

The choice comes down to three questions: who may download it, does the user have to log in, and can a version be changed after publishing?

### 1 · In one line

For a public library the answer is Maven Central, through Sonatype's **Central Portal**. The alternatives (JitPack, GitHub Packages, or a server of your own such as Artifactory or Nexus) are easier to set up or let you decide who may download.

### 2 · The problem it solves

For a decade, publishing to Central meant OSSRH: open a Jira ticket to claim a groupId, upload to `oss.sonatype.org`, "close" a staging repository, wait for it to run validation, then "release" it to promote — a five-step, stateful, frequently-timing-out dance that every Android library author had a private script for. Sonatype shut OSSRH down on **30 June 2025** and moved publishers to the **Central Portal**, where a deployment is a single upload that is validated as a unit and then published or dropped. The Jira-ticket namespace claim is replaced by self-service verification (DNS TXT record, or code-host ownership for supported personal namespaces such as `io.github.<username>`).

### 3 · Why it was designed this way

The Portal flow is deliberately transactional. A **deployment** is an all-or-nothing bundle: upload → validate → (publish | drop). Validation checks Central's requirements — namespace ownership, signature presence and verifiability, checksums, sources/javadoc jars, POM completeness — and reports per-check failures rather than failing the upload opaquely. Only after validation passes can the deployment be published, and publishing syncs to Maven Central.

Two consequences worth internalising:

- **Validation is fast (minutes) but publication is not instant.** Deployment states are `PENDING` → `VALIDATING` → `VALIDATED` → `PUBLISHING` → `PUBLISHED`, with `FAILED` as the error state. Mirrors and consumer caches can still lag after publication.
- **A published version is immutable.** This is not a policy you can appeal; the entire dependency ecosystem depends on `group:artifact:version` mapping to fixed bytes forever. The only remedy for a bad release is a new version.

The documented Publisher API is concrete: `POST /api/v1/publisher/upload` accepts `publishingType=USER_MANAGED|AUTOMATIC`; `POST /api/v1/publisher/status?id=…` reports state; and `POST`/`DELETE /api/v1/publisher/deployment/<id>` publish or drop a user-managed deployment. Webhooks are useful notifications, not a sole source of truth: Sonatype documents that `VALIDATED` can be omitted for auto-publish and `PUBLISHED` can be duplicated or missing.

Snapshots follow a different rule: after snapshot publishing is enabled for the namespace, they go directly to `https://central.sonatype.com/repository/maven-snapshots/`, receive no Portal validation, need no signing, are mutable, and are currently retained for 90 days.

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
    A["Gradle publish task"] -->|bundle aar, pom, module, sources,<br/>javadoc, .asc, checksums| B["Central Portal deployment"]
    B --> C{"Validation"}
    C -->|namespace, signatures, checksums,<br/>sources+javadoc, POM metadata| D["VALIDATED"]
    C -->|any check fails| E["FAILED → fix locally, new deployment"]
    D --> F{"Publish or drop?"}
    F -->|Publish| G["PUBLISHING → PUBLISHED"]
    F -->|Drop| E
    G --> H["repo1.maven.org"]
    H --> I["Mirrors + consumer Gradle caches"]
```

Credentials are the piece most CI failures come down to: the Portal uses **user tokens**, not your login password. You generate a token username/password pair in the Portal and store those as CI secrets. Signing uses a separate PGP key whose *public* half must be discoverable on a keyserver so Central can verify the `.asc` files.

The other repositories differ structurally:

| Repository | Immutability | Auth | Metadata fidelity | Who can consume |
|---|---|---|---|---|
| Maven Central (Portal) | Absolute | Portal user token + PGP | Full POM + `.module` | Everyone, no config beyond `mavenCentral()` |
| Central snapshot repo | Mutable | Portal user token | Full | Anyone who adds the snapshot URL |
| GitHub Packages | Version can be deleted | GitHub PAT/`GITHUB_TOKEN` with `packages` scope | Full POM + `.module` | **Authenticated users only** — even for public repos |
| JitPack | Builds from a git tag on demand | Public or token | POM from your build; `.module` if your build produces it | Anyone who adds the JitPack repo |
| Artifactory / Nexus / GAR | Configurable | Enterprise SSO/token | Full | Whoever has network + credentials |

### 5 · Example

```kotlin
// ── Publishing to Central via the current helper plugin. ────────────────────
plugins {
    alias(libs.plugins.android.library)
    id("com.vanniktech.maven.publish") version "0.37.0"
}

mavenPublishing {
    publishToMavenCentral()
    signAllPublications()
}

// gradle.properties
//   GROUP=com.example
//   VERSION_NAME=1.0.0
//   mavenCentralDeploymentValidation=PUBLISHED  # optional: make CI wait past VALIDATED
//
// CI env:
//   ORG_GRADLE_PROJECT_mavenCentralUsername   ← Portal user TOKEN username
//   ORG_GRADLE_PROJECT_mavenCentralPassword   ← Portal user TOKEN password
//   ORG_GRADLE_PROJECT_signingInMemoryKey     ← armored private key
//   ORG_GRADLE_PROJECT_signingInMemoryKeyPassword
//
// ./gradlew publishToMavenCentral
//   release: upload a USER_MANAGED deployment; publish later in the Portal
//   snapshot: publish directly to the snapshot repository
// ./gradlew publishAndReleaseToMavenCentral
//   upload AUTOMATIC, wait to VALIDATED by default, then Portal publishing continues
//   asynchronously; set validation=PUBLISHED when the task must wait for completion
```

```kotlin
// ── GitHub Packages, as Backpack's BackpackPublishingPlugin.kt configures it (shortened). ─
publishing {
    repositories {
        maven {
            name = "GitHubPackages"
            url = uri("https://maven.pkg.github.com/skyscanner/backpack-android")
            credentials {
                username = System.getenv("GITHUB_ACTOR")
                password = System.getenv("GITHUB_TOKEN")   // needs packages:write
            }
        }
    }
}
// Its workflow release.yml starts when a GitHub release is published and runs
//   ./gradlew publish -Pversion=<the release's tag>
```

```kotlin
// ── Consumer side: GitHub Packages needs credentials, even for a public library. ─
// settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()                                   // no auth
        maven {
            url = uri("https://maven.pkg.github.com/skyscanner/backpack-android")
            credentials {                                 // GitHub Packages ALWAYS needs auth
                username = providers.gradleProperty("gpr.user").orNull
                password = providers.gradleProperty("gpr.token").orNull
            }
            content { includeGroup("net.skyscanner.backpack") }   // ask it for nothing else
        }
        maven {                                           // Central snapshots
            url = uri("https://central.sonatype.com/repository/maven-snapshots/")
            mavenContent { snapshotsOnly() }              // never resolve releases from here
        }
    }
}
```

```groovy
// ── JitPack: no publish step at all; it builds your tag on first request. ────
// Consumer:
//   repositories { maven { url 'https://jitpack.io' } }
//   implementation 'com.github.User:repo:v1.0.0'
// You control the build via an optional jitpack.yml. A public artifact is frozen after
// 7 days, and its coordinates are tied to the git host.
```

### 6 · ⚠️ Caveats & gotchas

- 🔴 **Central is free for community open source, not for everything.** Since 1 October 2026, an artifact "of a commercial nature", such as an SDK for a company's paid service, needs a paid subscription (Maven Central Publisher Pro), however small it is. There are also monthly limits on files, size and number of releases, set at about the level of the busiest 10% of publishers; the portal's Usage Center shows yours. Clarify this before you promise users a Central release. (Checked 27 December 2026.)
- **Check that what your README recommends is current.** On 27 December 2026, Backpack's README told users to load it from Maven Central. The newest version there was 71.0.0, uploaded in June 2025, while the latest release on GitHub was 85.10.0. A user who follows such a README gets an old library without any warning. Add a step to the release that fetches the new version from the place your README names.
- **You can never re-publish a version.** Not on Central, and you should behave as if not anywhere. Automate the version from the git tag so a human cannot publish `1.0.0` twice with different bytes.
- **Portal credentials are user *tokens*, not your account password.** Using the password produces a 401 that reads like a network error.
- **The public PGP key must be on a keyserver** and must have propagated. A validation failure of "signature cannot be verified" usually means the key was uploaded minutes ago, or to a keyserver Central does not query.
- **Snapshot publishing must first be enabled for the namespace.** Snapshots skip release validation and signing, so use them for testing rather than as evidence that a release deployment will pass.
- **GitHub Packages requires authentication for consumers even of public repositories.** This makes it a poor choice for a public OSS library — every consumer must configure a PAT.
- **JitPack builds *your repo* on their infrastructure.** A build that needs a secret, a specific JDK, or an Android SDK licence may fail there. A faulty artifact can be deleted or built again only during its first 7 days; after that it is frozen.
- 🔴 **A private name can be claimed in a public repository.** Gradle asks the repositories in order and takes the first that has the module. If your build looks in Maven Central first and somebody publishes your internal `com.yourcompany:auth` there, you get theirs. This is called **dependency confusion**. Use a group whose namespace you have registered at Central even if you publish nothing there, and tell Gradle that your groups come from your own repository and from nowhere else, with `exclusiveContent` ([chapter 21](21-library-ecosystem.md) has an example).
- **`mavenLocal()` in a published project's repository list** makes builds non-reproducible and is a supply-chain risk; keep it in test-consumer projects only.
- **Snapshot repositories must be scoped.** Without `mavenContent { snapshotsOnly() }`, Gradle will query the snapshot repo for every release dependency too, slowing builds and occasionally resolving something surprising.

### 7 · 🧠 Misconceptions

- *"You still need to close and release a staging repository."* That is the OSSRH flow, which is sunset. The Portal model is upload a deployment → it validates → you publish or drop it.
- *"Getting on Central requires a Jira ticket."* Namespace verification is self-service now: DNS TXT record for a domain, or GitHub account ownership for `io.github.*`.
- *"GitHub Packages is a drop-in Central replacement for OSS."* It is excellent for private/org distribution and hostile for public distribution, because every consumer needs credentials.
- *"JitPack publishes to Maven Central."* It is a separate repository that builds from source on demand. Consumers must add the JitPack repository explicitly.
- *"A snapshot is just a version that ends in `-SNAPSHOT`."* It is a *changing module*: Gradle caches it for 24 hours by default and the bytes behind the coordinate can change. It must never appear in a released app.

### 8 · ✅❌ Pros & cons

| Repository | Tag | ✅ | ❌ | Cost |
|---|---|---|---|---|
| Maven Central (Portal) | 🟢 | Zero-config for consumers; permanent; verified namespace; signed | Namespace verification + PGP key management; immutable mistakes; paid for commercial artifacts | One-time setup; available 10 to 30 minutes after publishing |
| Central snapshot repo | 🟢 | No signing needed; instant availability for testing | Mutable; consumers must add the URL and scope it | Trivial |
| GitHub Packages | 🟠 | Private packages within the free quota of your GitHub plan; same GitHub auth; `.module` supported | **Consumers need a token even for public repos**; versions deletable | Every consumer configures credentials |
| JitPack | 🟠 | No publish pipeline; builds a tag on demand; great for demos | Builds on their infra; a bad artifact is frozen after 7 days; extra repo for consumers | Zero setup, ongoing fragility |
| Artifactory / Nexus / GAR | 🟢 (internal) | Full control, retention policy, proxying, access control | Infrastructure to run and pay for; useless for public consumers | Ops cost |
| Publishing nowhere (source only) | 🔺 | No pipeline at all | Consumers must vendor your source; no versioning | Everyone else's problem |

### 9 · 🎯 When to use / avoid

| Situation | Publish to | Instead of |
|---|---|---|
| Public OSS Android library | Maven Central via the Portal | JitPack, which builds on somebody else's machine and adds a repository for every consumer |
| SDK for your company's paid service | Central with a Publisher Pro subscription, or a repository of your own | Assuming that a small SDK is exempt |
| Pre-release testing with external users | Central snapshot repository | Publishing a real version you can never take back |
| Internal library, consumers inside your org | Artifactory / Nexus / GAR, or GitHub Packages | Central — you would be publishing internals publicly |
| Private library, GitHub-hosted org | GitHub Packages | Standing up a Nexus for one artifact |
| A demo or a fork someone needs to try today | JitPack 🟠 | A full Central onboarding |
| Enterprise with proxying, retention, and licence scanning needs | Artifactory / Nexus | GitHub Packages, which has no proxying |
| Any released app depending on you | A stable release version | `-SNAPSHOT`, which is mutable and non-reproducible |

### 10 · 🔍 How to observe it

```bash
# Is it really on Central yet? (Deployment PUBLISHED ≠ resolvable everywhere.)
curl -sI https://repo1.maven.org/maven2/com/example/payments-android/1.0.0/payments-android-1.0.0.aar

# What versions does the repository think exist?
curl -s https://repo1.maven.org/maven2/com/example/payments-android/maven-metadata.xml

# Verify the signature the way Central does:
curl -sO https://repo1.maven.org/maven2/com/example/payments-android/1.0.0/payments-android-1.0.0.aar
curl -sO https://repo1.maven.org/maven2/com/example/payments-android/1.0.0/payments-android-1.0.0.aar.asc
gpg --verify payments-android-1.0.0.aar.asc payments-android-1.0.0.aar

# Force the consumer past a stale cache when you think it should be there:
./gradlew :app:assembleRelease --refresh-dependencies
```

Deployment status lives in the Portal and status API. A webhook can post `deploymentId`/`status` into team chat, but deduplicate events and retain a status check because the documented webhook delivery has omissions and duplicates.

### 11 · 📚 References

- Sonatype Central — Portal publishing guide: deployments, validation results, publish/drop, webhooks and their `status` values: <https://central.sonatype.org/publish/publish-portal-guide/>
- Sonatype Central — Publisher API: upload/status/publish/drop endpoints and all deployment states: <https://central.sonatype.org/publish/publish-portal-api/>
- Sonatype Central — snapshot enablement, no-validation model, 90-day retention and repository URL: <https://central.sonatype.org/publish/publish-portal-snapshots/>
- Sonatype Central — requirements (checksums, signatures, sources/javadoc, POM metadata, `-SNAPSHOT` reservation): <https://central.sonatype.org/publish/requirements/>
- vanniktech plugin — Central Portal prerequisites (Portal account, registered namespace, GPG key), user tokens rather than login credentials, snapshot publishing: <https://vanniktech.github.io/gradle-maven-publish-plugin/central/>
- Backpack's public [publishing plugin](https://github.com/Skyscanner/backpack-android/blob/main/build-logic/conventions/src/main/kotlin/net/skyscanner/backpack/conventions/BackpackPublishingPlugin.kt) and [release workflow](https://github.com/Skyscanner/backpack-android/blob/main/.github/workflows/release.yml).
- Sonatype Central: publishing limits and the rule for commercial artifacts: <https://central.sonatype.org/publish/maven-central-publishing-limits/>

---

## A complete worked publication

This is the whole release of an Android library, in order: the account, the key, the build file, the automation, the check afterwards. The example is a small analytics library, `device-analytics-android`. Use it as a checklist for your own first release, and expect the first time to take an afternoon, mostly for the account and the key.

The library is Android and the first example was not, so three things are new: the Android plugin, rules for the code shrinker, and a test app that is built with shrinking on.

### 1 · In one line

One small library, `io.github.exampleorg:device-analytics-android`, from an empty module to a signed, published, immutable release on Maven Central — with the tag-triggered GitHub Actions workflow that does it.

### 2 · The problem it solves

Every previous section covers one mechanism. The failure this section addresses is that the *order* matters and the failures are asymmetric: verifying the namespace after writing the build gives you a `403` at deployment time; discovering the missing javadoc jar during validation costs a version number if you had already tagged; testing the consumer only after publishing means a broken artifact is permanent. Publishing is a pipeline where the cheap checks must precede the irreversible ones.

### 3 · Why it was designed this way

The ordering below is not arbitrary — each step exists to move a failure *earlier* and *cheaper*:

| Step | Failure it moves earlier | Cost if you skip it |
|---|---|---|
| 1 · Verify the namespace first | Deployment rejected for unverified namespace | You discover it after writing everything |
| 2 · Generate + distribute the PGP key | "Signature cannot be verified" at validation | A failed deployment and a keyserver propagation wait |
| 3 · Complete POM metadata in the build | Validation failure on a missing `<description>`/`<scm>` | A dropped deployment per missing field |
| 4 · Version from a git tag | Two different builds published as one version | Permanently ambiguous coordinates |
| 5 · Consumer keep rules | Consumer's minified build crashes | A patch release and a bad first impression |
| 6 · Local repo + consumer fixture | Any of the above, plus missing transitives | An immutable broken release |
| 7 · Tag → CI publishes | A human publishing from a dirty working tree | Unreproducible bytes on Central forever |

The single most important property is that **the tag is the trigger**. A tag is immutable-by-convention, maps 1:1 to a commit, and gives the version string a provenance you can audit.

### 4 · 🏗️ How it works internally

```mermaid
flowchart TD
    T["git tag v1.0.0 → push"] --> W["GitHub Actions: on push tags v*"]
    W --> V["VERSION_NAME = tag minus leading v"]
    V --> G1["checkKotlinAbi — ABI gate"]
    G1 --> G2["lintRelease + testReleaseUnitTest"]
    G2 --> G3["assembleRelease"]
    G3 --> S["Sign: in-memory PGP from secrets"]
    S --> U["Upload deployment → Central Portal"]
    U --> VAL{"Portal validation"}
    VAL -->|failed| X["Deployment FAILED · nothing published, version still free"]
    VAL -->|passed| P["Publish → repo1.maven.org"]
    P --> R["Create GitHub release with notes + AAR"]
```

The gates run *before* signing deliberately: an ABI break, a failing test, or a lint error should never reach the point where a version number is consumed. Because a Portal deployment is transactional, a validation failure publishes nothing and the version remains available; the deployment stays `FAILED` until you drop it. A single bundle upload is therefore safer than a per-artifact loop.

### 5 · Example

**Step 1 — Verify the namespace.** In the Central Portal, register the namespace *before* writing any build config. Either prove domain ownership of `example.com` with a DNS TXT record, or use `io.github.<username>`, which is verified through GitHub account ownership. Verification is per Portal account and must complete before your first deployment.

**Step 2 — Generate and distribute the PGP key.**

```bash
# A signing key, valid for two years. gpg asks for the passphrase in its own window,
# so that it does not end up in the shell history.
gpg --quick-generate-key "Example SDK Team <sdk@example.com>" rsa4096 sign 2y

gpg --list-secret-keys --keyid-format=long        # note the long KEY_ID
gpg --keyserver keyserver.ubuntu.com --send-keys <KEY_ID>   # Central must be able to fetch it
gpg --armor --export-secret-keys <KEY_ID> | gh secret set SIGNING_KEY --env maven-central   # never into a file
```

Keep an encrypted copy of the private key and its passphrase somewhere other than this computer. GnuPG also wrote a *revocation certificate* into the folder `openpgp-revocs.d`; keep that too. With it you can declare the key invalid if it is ever stolen, even if you no longer have the key.

Create the **environment** `maven-central` in the repository settings first, and allow only tags that begin with `v` to use it. Add a tag rule that says who may create such tags, and, where your plan offers it, a person who must approve. A secret stored for the whole repository can be read by anybody who may push a branch, because they can change a workflow; one in an environment follows its rules ([chapter 27](27-cicd-github-actions-jenkins-release.md) explains this). Put `SIGNING_KEY`, the complete ASCII-armored output, `SIGNING_PASSWORD` and the two values of the Portal token there. The vanniktech plugin expects the armored key, not an undecoded base64 string. Never commit it.

**Step 3 — `library/build.gradle.kts`.** Apply vanniktech **0.37.0** alongside `com.android.library`. Its main plugin detects the Android publication, adds sources and javadoc artifacts (using Dokka when applied), configures signing, and owns the Portal tasks:

```kotlin
plugins {
    alias(libs.plugins.android.library)
    id("com.vanniktech.maven.publish") version "0.37.0"
}

kotlin {
    explicitApi()
    @OptIn(org.jetbrains.kotlin.gradle.dsl.abi.ExperimentalAbiValidation::class)
    abiValidation()          // adds checkKotlinAbi, which step 6 runs
}

android {
    namespace = "io.github.exampleorg.analytics"
    compileSdk = 37
    defaultConfig {
        minSdk = 23
        consumerProguardFiles("consumer-rules.pro")
    }
}

val releaseVersion = providers.gradleProperty("VERSION_NAME")
    .orElse("0.0.1-SNAPSHOT")

mavenPublishing {
    coordinates(
        "io.github.exampleorg",                            // VERIFIED namespace
        "device-analytics-android",
        releaseVersion.get(),
    )
    publishToMavenCentral()
    signAllPublications()
    pom {
        name.set("Device Analytics Android")
        description.set("Lightweight, opt-in device analytics for Android apps.")
        url.set("https://github.com/exampleorg/device-analytics-android")
        inceptionYear.set("2026")
        licenses { license {
            name.set("The Apache License, Version 2.0")
            url.set("https://www.apache.org/licenses/LICENSE-2.0.txt")
            distribution.set("repo")
        } }
        developers { developer {
            id.set("exampleorg")
            name.set("Example SDK Team")
            email.set("sdk@example.com")
        } }
        scm {
            connection.set("scm:git:https://github.com/exampleorg/device-analytics-android.git")
            developerConnection.set("scm:git:ssh://git@github.com/exampleorg/device-analytics-android.git")
            url.set("https://github.com/exampleorg/device-analytics-android")
        }
    }
}

publishing {
    repositories {
        maven { name = "LocalTest"; url = uri(layout.buildDirectory.dir("local-repo")) }
    }
}
```

**Step 4 — `gradle.properties`.**

```properties
GROUP=io.github.exampleorg
POM_ARTIFACT_ID=device-analytics-android
VERSION_NAME=0.0.1-SNAPSHOT
mavenCentralDeploymentValidation=PUBLISHED
```

**Step 5 — `library/consumer-rules.pro`.** Precise, not broad:

```pro
# Public entry points are referenced by name from consumer code and by our own reflection.
-keep public interface io.github.exampleorg.analytics.DeviceAnalytics { public *; }
-keep public class io.github.exampleorg.analytics.DeviceAnalytics$Companion { public *; }

# Moshi looks for a class named <Model>JsonAdapter and calls its constructor by reflection.
-keepnames class io.github.exampleorg.analytics.model.**
-keep class io.github.exampleorg.analytics.model.**JsonAdapter { <init>(...); }

# Deliberately NOT: -keep class io.github.exampleorg.** { *; }
```

These are only needed for what is really looked up by name. Many libraries, Moshi and kotlinx.serialization among them, already bring rules for their own cases; read those first and add what is missing.

**A separate consumer.** `test-consumer` is a small Android app in a folder of its own, with its own `settings.gradle.kts`, so that Gradle treats it as a stranger's project:

```kotlin
// test-consumer/settings.gradle.kts
dependencyResolutionManagement {
    repositories {
        maven { url = uri("../library/build/local-repo") }
        google()
        mavenCentral()
    }
}
// test-consumer/build.gradle.kts, with code shrinking on for release:
//   implementation("io.github.exampleorg:device-analytics-android:" + property("VERSION_NAME"))
```

The option `-p test-consumer` in the commands below tells Gradle to build that project. A successful build shows that the package can be used. It does not show that the keep rules are right, because a missing class is noticed only when it is called. So start the shrunk app once and send an event.

**Step 6 — `.github/workflows/publish.yml`.**

```yaml
name: Publish to Maven Central

on:
  push:
    tags: ['v*.*.*']          # GitHub filters are globs, not regular expressions

permissions:
  contents: write            # needed to create the GitHub release

jobs:
  publish:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    environment: maven-central   # holds the secrets; only v* tags may use it
    steps:
      # In a real workflow, write the full commit hash instead of @v7, with the version in a comment.
      - uses: actions/checkout@v7
        with: { fetch-depth: 0 }        # full history so release notes can be generated

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: '21'

      - uses: gradle/actions/setup-gradle@v6   # also checks that gradle-wrapper.jar is genuine

      - name: Derive version from tag
        run: |
          [[ "$GITHUB_REF_NAME" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]] ||
            { echo "Expected vMAJOR.MINOR.PATCH"; exit 1; }
          echo "VERSION_NAME=${GITHUB_REF_NAME#v}" >> "$GITHUB_ENV"

      - name: Quality gates (must pass before a version is consumed)
        run: |
          ./gradlew --no-daemon \
            :library:checkKotlinAbi \
            :library:lintRelease \
            :library:testReleaseUnitTest \
            :library:assembleRelease \
            -PVERSION_NAME=${{ env.VERSION_NAME }}

      - name: Verify the consumer fixture builds minified against the new artifact
        env:
          ORG_GRADLE_PROJECT_signingInMemoryKey: ${{ secrets.SIGNING_KEY }}
          ORG_GRADLE_PROJECT_signingInMemoryKeyPassword: ${{ secrets.SIGNING_PASSWORD }} # PGP passphrase
        run: |
          ./gradlew --no-daemon \
            :library:publishAllPublicationsToLocalTestRepository \
            -PVERSION_NAME=${{ env.VERSION_NAME }}
          ./gradlew --no-daemon -p test-consumer \
            assembleRelease \
            -PVERSION_NAME=${{ env.VERSION_NAME }}

      - name: Sign and publish to Maven Central
        env:
          ORG_GRADLE_PROJECT_mavenCentralUsername: ${{ secrets.CENTRAL_TOKEN_USERNAME }}
          ORG_GRADLE_PROJECT_mavenCentralPassword: ${{ secrets.CENTRAL_TOKEN_PASSWORD }}
          ORG_GRADLE_PROJECT_signingInMemoryKey: ${{ secrets.SIGNING_KEY }}
          ORG_GRADLE_PROJECT_signingInMemoryKeyPassword: ${{ secrets.SIGNING_PASSWORD }}
        run: |
          ./gradlew --no-daemon \
            publishAndReleaseToMavenCentral \
            -PVERSION_NAME=${{ env.VERSION_NAME }}

      - uses: softprops/action-gh-release@v3
        with:
          tag_name: ${{ github.ref_name }}
          generate_release_notes: true
          files: library/build/outputs/aar/library-release.aar
```

**Step 7 — Verify before tagging.** Export the same two in-memory signing properties first when testing a release version; `signAllPublications()` intentionally fails without a signatory (snapshot signing is skipped).

```bash
./gradlew :library:checkKotlinAbi
./gradlew :library:generatePomFileForMavenPublication
grep -E '<(name|description|url|licenses|developers|scm)>' \
  library/build/publications/maven/pom-default.xml       # all six must appear

./gradlew :library:publishAllPublicationsToLocalTestRepository -PVERSION_NAME=1.0.0
find library/build/local-repo -type f | sort
# .aar  -sources.jar  -javadoc.jar  .pom  .module  (+ .asc, .md5, .sha1)

./gradlew -p test-consumer assembleRelease -PVERSION_NAME=1.0.0   # minified consumer must build
```

**Step 8 — After publication.** Because `mavenCentralDeploymentValidation=PUBLISHED`, the publish task waits for that Portal state. Then resolve from a project with only `mavenCentral()` — no `mavenLocal()`, no local repo — and run the consumer's release build once more.

### 6 · ⚠️ Caveats & gotchas

- **Tag before you are ready and you have burned the version.** A failed validation does not use up the version, but a *published* bad release cannot be replaced.
- **`fetch-depth: 0`** matters if you generate release notes or derive a version from `git describe`; the default shallow clone has neither history nor tags.
- **Pin the actions to a commit hash.** A tag such as `@v7` can be moved to other code, and that code would run with your signing key in the environment. Backpack's workflows write the hash and put the version in a comment. For the same reason `setup-gradle` compares `gradle-wrapper.jar` with the official versions before anything runs.
- **Do not cargo-cult `--no-configuration-cache`.** The helper plugin avoids the raw `afterEvaluate` block; keep the flag only if your exact AGP/KGP/plugin combination demonstrates a configuration-cache failure.
- **Secrets are visible to anything the workflow runs.** A tag-triggered workflow with signing secrets should not run untrusted code; never use `pull_request_target` for a publishing job.
- **Keys expire.** A key made for two years stops working on a day when nobody is thinking about it. Put the date in the team calendar.
- **`generate_release_notes: true` produces GitHub's auto-generated notes**, which are commit-derived. They are not a changelog; ship `CHANGELOG.md` as well.

### 7 · 🧠 Misconceptions

- *"The GitHub release is the publication."* The GitHub release is a human-facing artefact; the Maven coordinate is the machine-facing one. They can and do drift if the workflow creates one without the other.
- *"If `assembleRelease` passes, the release is good."* It proves the AAR builds. It says nothing about ABI compatibility, POM completeness, signatures, or whether a minified consumer works.
- *"Publishing from a laptop is fine for a small library."* Local publication means the bytes on Central correspond to whatever was in that working tree, including uncommitted changes. The tag-triggered pipeline exists to make that impossible.
- *"A dropped deployment wastes a version number."* It does not — the version is only consumed on publish. This is a genuine advantage of the Portal's transactional model over ad-hoc uploads.

### 8 · ✅❌ Pros & cons

| Release approach | ✅ | ❌ | Cost |
|---|---|---|---|
| Tag-triggered CI publish | Reproducible; secrets never on a laptop; gates enforced | Slower feedback; secret management; workflow maintenance | One CI run per release |
| Manual `./gradlew publish` locally | Immediate; easy to debug | Unreproducible; keys on a workstation; gates skippable | Fast today, unauditable forever |
| Publish on every merge to `main` | Continuous availability | Version explosion; no human gate on API changes | Central clutter; consumer confusion |
| Publish on GitHub release published (Backpack's model) | Release notes and artifact are authored together | Requires creating the release first; tag/notes coupling | Equivalent; different trigger semantics |
| Snapshot on every merge + tag for releases | Fast internal feedback, controlled public surface | Two pipelines to maintain | Best trade-off for most teams |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| Any public library | Tag-triggered CI with gates before signing | Publishing from a workstation |
| First-ever release | Do steps 1, 2 and 7 manually before automating | Writing the workflow first and debugging it against Central |
| Frequent internal consumers | Snapshot on merge + tag for releases | Cutting a release for every change |
| A release that fails validation | Fix locally, create a *new deployment* with the same version | Publishing a `1.0.1` for a failure that never published |
| A release that published with wrong bytes | Publish a new patch version and yank nothing (you cannot) | Attempting to overwrite |
| Multi-module SDK | One workflow publishing all modules + BOM in lock-step | Per-module tags, which guarantee version skew |

### 10 · 🔍 How to observe it

```bash
# Reproduce the CI pipeline locally, in order, before ever tagging:
./gradlew :library:checkKotlinAbi :library:lintRelease :library:testReleaseUnitTest
./gradlew :library:publishAllPublicationsToLocalTestRepository -PVERSION_NAME=1.0.0
./gradlew -p test-consumer assembleRelease -PVERSION_NAME=1.0.0

# Verify the artifact set and signatures exactly as Central will:
find library/build/local-repo -type f | sort
find library/build/local-repo -name '*.asc' | while read -r s; do gpg --verify "$s" "${s%.asc}" || echo "BAD: $s"; done

# After publishing:
curl -sI https://repo1.maven.org/maven2/io/github/exampleorg/device-analytics-android/1.0.0/device-analytics-android-1.0.0.aar
```

### 11 · 📚 References

- Sonatype Central — Portal guide: deployment, validation results, publish/drop, webhook payloads: <https://central.sonatype.org/publish/publish-portal-guide/>
- Sonatype Central — requirements: exactly which files and POM fields validation demands: <https://central.sonatype.org/publish/requirements/>
- vanniktech plugin — Central Portal prerequisites, in-memory GPG key export, `publishToMavenCentral` vs `publishAndReleaseToMavenCentral`, snapshot behaviour: <https://vanniktech.github.io/gradle-maven-publish-plugin/central/>
- Android developers — AGP publishing DSL used by the module build script: <https://developer.android.com/build/publish-library/configure-pub-variants>
- Backpack's [`release.yml`](https://github.com/Skyscanner/backpack-android/blob/main/.github/workflows/release.yml): a workflow that starts when a GitHub release is published, builds, runs `./gradlew publish -Pversion=<tag>` and then updates the documentation.

---

## Exercises

**1.** `Backoff` 1.1.1 has `delayMillis(attempt: Int)` and `delayMillis(attempt: Int, jitter: Double)`. For each change, say whether old source still compiles, whether old compiled code still runs, and which version number you would use.

(a) Rename the *parameter* `attempt` to `retry`. (b) Add `public fun reset(): Unit`. (c) Change the return type from `Long` to `Duration`. (d) Return at most `maxDelayMillis - 1` instead of `maxDelayMillis`.

<details>
<summary>Answer</summary>

(a) Compiled code still runs, because descriptors contain no parameter names. Source that uses named arguments, `delayMillis(attempt = 2)`, stops compiling. So it is a source break, and the list of methods does not show it. Leave the name alone, or save the change for a major version.

(b) Both keep working, since nobody can extend this final class. Minor: 1.2.0.

(c) Both break: the descriptor contains the return type, and callers store the result in a `Long`. Add a new function, for example `delay(attempt): Duration`, and deprecate the old one if you want to be rid of it.

(d) Both still work, and the behaviour changes. If the documentation promises "up to the maximum", it is a correction or a break depending on what was promised. This is why the comment above a function is part of the API.

</details>

**2.** A pull request contains this change in the `.api` file. What did the author do, who is affected, and what do you ask for?

```diff
 public final class com/example/payments/PaymentRequest {
-	public fun <init> (JLjava/lang/String;)V
-	public final fun copy (JLjava/lang/String;)Lcom/example/payments/PaymentRequest;
+	public fun <init> (JLjava/lang/String;Ljava/lang/String;)V
 	public final fun component1 ()J
 	public final fun component2 ()Ljava/lang/String;
+	public final fun component3 ()Ljava/lang/String;
+	public final fun copy (JLjava/lang/String;Ljava/lang/String;)Lcom/example/payments/PaymentRequest;
```

<details>
<summary>Answer</summary>

(The lines for `copy$default` are left out above.) `PaymentRequest` is a `data class` with a `Long` and a `String`, and the author added a second `String`. Two lines have a minus: the constructor and `copy`. Any library that was compiled earlier and creates or copies a request will crash with `NoSuchMethodError`. Code that is compiled again is fine if the new property has a default.

Ask for the old constructor and the old `copy` to be kept. Writing a secondary constructor `constructor(amount: Long, currency: String) : this(amount, currency, null)` brings back the first. The second has to come back together with its `copy$default`, because a call such as `copy(currency = "INR")` was compiled to that. So write the old function with its default values, and hide it from new source code, where it would compete with the generated one:

```kotlin
@Deprecated("Kept for programs compiled earlier", level = DeprecationLevel.HIDDEN)
public fun copy(amount: Long = this.amount, currency: String = this.currency): PaymentRequest =
    PaymentRequest(amount, currency, note)
```

With Kotlin 2.5.0 this compiles and the class contains both old methods again. The lasting solution is not to publish data classes.

</details>

**3.** Your app uses library A 2.0, which was built with `backoff` 1.0.0, and library B, which needs `backoff` 1.2.0. Which version ends up in the app? Under what condition is that safe? What if B needed 2.0.0?

<details>
<summary>Answer</summary>

One version, 1.2.0, because Gradle takes the highest that anyone asks for. That is safe if 1.2.0 is binary compatible with 1.0.0, which is what the author promises by keeping the first number at 1. If B needed 2.0.0, Gradle would *still* pick the highest, 2.0.0, and A might crash when it calls something that was removed. Gradle does not know that a new first number means a break. `./gradlew :app:dependencyInsight --dependency backoff --configuration releaseRuntimeClasspath` shows who asked for what. The way out is a version of A built for 2.0.

</details>

**4.** Your library works in the test app inside your project. The first user reports `NoClassDefFoundError: okhttp3/OkHttpClient`. They added your AAR by copying the file into a `libs` folder. What happened, and what should they do?

<details>
<summary>Answer</summary>

The AAR file contains your code but does not say what else it needs. That information is in the POM and the `.module` file, which stayed behind. In your own project Gradle knew the dependencies from the build file. The user should load the library from a repository, by its coordinates. If you send files, send a zipped *folder repository* as in step 4, not a lone AAR.

</details>

**5.** You released 1.4.0 with a faulty calculation an hour ago. List what you do, in order. What could you have done in the last five minutes *before* the release to notice it?

<details>
<summary>Answer</summary>

You cannot delete or replace it. Publish 1.4.1 with the correction as soon as it is tested. State in the changelog and the release notes that 1.4.0 should not be used, and why. Tell known users directly if the error costs them money or data. Add a test that fails with 1.4.0.

Before the release: upload with `publishToMavenCentral`, which leaves the deployment waiting in the state `VALIDATED`, and try those exact files in the separate test project before pressing Publish.

</details>

**6.** For each, choose a JAR, an AAR, an AAR with prefab, or a KMP publication: (a) a list of country codes used by an Android app and a Kotlin server; (b) a map marker with an icon; (c) an audio filter in C++ that other C++ code should call; (d) the retry calculator for Android and iOS.

<details>
<summary>Answer</summary>

(a) A JAR. No Android needed, and the server can use it. (b) An AAR, because of the icon. (c) An AAR with prefab, so that others get the headers and can link against the library. If only your own Kotlin called it, a plain AAR with the `.so` files would do. (d) A KMP publication with an Android and the iOS targets.

</details>

---

## Shipping a custom lint rule with your library

Suppose `PaymentClient.create` stored the `Context` exactly as it was given. If a user passes an Activity, the whole screen stays in memory after it is closed. Your documentation says so, and nobody reads it at the right moment.

(The version under [API design principles](#api-design-principles) avoids the problem by calling `context.applicationContext` itself. If you can solve something in the API, do that. A check is for rules that the API cannot enforce, such as "call `close()` when you are done". The Activity example is used here because it is short.)

**Lint** is the tool that inspects Android code during the build and in the editor and underlines problems. You can add your own check and send it along inside the AAR. Then the user's editor underlines `create(activity)` and offers to write `activity.applicationContext`. The check needs no space in the finished app, because it runs only during the build.

Lint reads code as a tree. Every call, argument and class is a node. Your **detector** says which nodes interest it, gets called for each, and may report an **issue**. **UAST** (Universal Abstract Syntax Tree) is the form of the tree that is the same for Kotlin and Java.

### 1 · In one line

A `Detector` visits UAST/XML/manifest nodes in the **consumer's** build and reports an `Issue`; `lintPublish` packages it as `lint.jar` inside your AAR, while `lintChecks` only applies it to your own module.

### 2 · The problem it solves

Some API contracts cannot be expressed in the type system: "pass the application context, not an Activity", "call `close()` on the handle", "do not call this from the main thread", "this token must not be logged". The conventional mitigations all fail at scale. KDoc requires the caller to read it at the right moment. A runtime check fires only if that code path executes, in the field, after release. A `@RequiresOptIn` annotation gates *access* but cannot inspect *arguments*.

A shipped lint rule inspects the consumer's source at their build time and fails their build with a message written by the person who knows the invariant.

### 3 · Example

```kotlin
// library-lint/build.gradle.kts — a plain JVM module. Never an Android library.
plugins { alias(libs.plugins.kotlin.jvm) }

dependencies {
    // Lint's version is AGP's version plus 23: AGP 9.5.3 goes with lint 32.5.3.
    compileOnly(libs.lint.api)        // com.android.tools.lint:lint-api — provided by the consumer
    compileOnly(libs.lint.checks)     // optional: reuse AGP's detector utilities
    testImplementation(libs.lint)     // com.android.tools.lint:lint
    testImplementation(libs.lint.tests)
    testImplementation(libs.junit)
}
```

Create this resource file exactly:

```text
# library-lint/src/main/resources/META-INF/services/com.android.tools.lint.client.api.IssueRegistry
com.example.lint.PaymentsIssueRegistry
```

```kotlin
// library/build.gradle.kts — the publishable AAR module.
dependencies {
    lintPublish(project(":library-lint"))   // → lint.jar inside the AAR, runs in CONSUMER builds
    // lintChecks(project(":library-lint")) // would only check THIS module's own source
}
```

```kotlin
// library-lint/src/main/kotlin/com/example/lint/ActivityContextDetector.kt
package com.example.lint

import com.android.tools.lint.client.api.UElementHandler
import com.android.tools.lint.detector.api.Category
import com.android.tools.lint.detector.api.Detector
import com.android.tools.lint.detector.api.Implementation
import com.android.tools.lint.detector.api.Issue
import com.android.tools.lint.detector.api.JavaContext
import com.android.tools.lint.detector.api.Scope
import com.android.tools.lint.detector.api.Severity
import com.android.tools.lint.detector.api.SourceCodeScanner
import com.intellij.psi.PsiMethod
import org.jetbrains.uast.UCallExpression

/**
 * Reports `PaymentClient.create(activity, …)`, which retains the Context for the
 * client's lifetime and therefore leaks the Activity across configuration changes.
 */
class ActivityContextDetector : Detector(), SourceCodeScanner {

    // Registering by *method name* lets lint index call sites instead of walking every node.
    override fun getApplicableMethodNames(): List<String> = listOf("create")

    override fun visitMethodCall(context: JavaContext, node: UCallExpression, method: PsiMethod) {
        // Kotlin companion methods belong to PaymentClient.Companion unless @JvmStatic.
        val isFactory =
            context.evaluator.isMemberInClass(method, "com.example.payments.PaymentClient") ||
                context.evaluator.isMemberInClass(
                    method,
                    "com.example.payments.PaymentClient.Companion",
                )
        if (!isFactory) return

        val contextArg = node.valueArguments.firstOrNull() ?: return
        val argType = contextArg.getExpressionType() ?: return

        val leaksActivity = context.evaluator.extendsClass(
            context.evaluator.getTypeClass(argType),
            "android.app.Activity",
            /* strict = */ false,
        )
        if (!leaksActivity) return

        val argumentSource = contextArg.sourcePsi?.text ?: return
        context.report(
            issue = ISSUE,
            scope = node,
            location = context.getLocation(contextArg),
            message = "`PaymentClient.create` retains this Context. Pass `applicationContext`; " +
                "an Activity will be leaked across configuration changes.",
            quickfixData = fix()
                .name("Use applicationContext")
                .replace()
                .text(argumentSource)
                .with("$argumentSource.applicationContext")
                .build(),
        )
    }

    companion object {
        @JvmField
        val ISSUE: Issue = Issue.create(
            id = "PaymentClientActivityContext",
            briefDescription = "PaymentClient retains an Activity Context",
            explanation = """
                `PaymentClient.create` stores the supplied `Context` for the client's whole \
                lifetime. Supplying an `Activity` (or any subclass) keeps that Activity, its \
                window, and its view hierarchy reachable after it is destroyed. Pass \
                `context.applicationContext` instead.
            """,
            category = Category.CORRECTNESS,
            priority = 8,
            severity = Severity.ERROR,
            implementation = Implementation(
                ActivityContextDetector::class.java,
                Scope.JAVA_FILE_SCOPE,     // narrow scope → incremental, IDE-friendly
            ),
        )
    }
}
```

```kotlin
// library-lint/src/main/kotlin/com/example/lint/PaymentsIssueRegistry.kt
package com.example.lint

import com.android.tools.lint.client.api.IssueRegistry
import com.android.tools.lint.client.api.Vendor
import com.android.tools.lint.detector.api.CURRENT_API
import com.android.tools.lint.detector.api.Issue

class PaymentsIssueRegistry : IssueRegistry() {
    override val issues: List<Issue> = listOf(ActivityContextDetector.ISSUE)
    override val api: Int = CURRENT_API
    // minApi defaults to api. Lower it only after testing every claimed lint version.
    override val vendor: Vendor = Vendor(
        vendorName = "Example Payments SDK",
        identifier = "com.example:payments-android",
        feedbackUrl = "https://github.com/exampleorg/payments-android/issues",
    )
}
```

```kotlin
// library-lint/src/test/kotlin/com/example/lint/ActivityContextDetectorTest.kt
package com.example.lint

import com.android.tools.lint.checks.infrastructure.LintDetectorTest
import com.android.tools.lint.detector.api.Detector
import com.android.tools.lint.detector.api.Issue

class ActivityContextDetectorTest : LintDetectorTest() {

    override fun getDetector(): Detector = ActivityContextDetector()
    override fun getIssues(): List<Issue> = listOf(ActivityContextDetector.ISSUE)

    // A stub of our own API so the test does not need the real artifact on the classpath.
    private val paymentClientStub = kotlin(
        """
        package com.example.payments
        import android.content.Context
        class PaymentClient {
            companion object { fun create(context: Context): PaymentClient = PaymentClient() }
        }
        """,
    ).indented()

    // LintDetectorTest extends JUnit 3 TestCase: methods must start with "test".
    fun testReportsWhenActivityContextIsPassed() {
        lint().files(
            paymentClientStub,
            kotlin(
                """
                package com.example.app
                import android.app.Activity
                import com.example.payments.PaymentClient
                fun setUp(activity: Activity) {
                    PaymentClient.create(activity)
                }
                """,
            ).indented(),
        ).run().expectErrorCount(1)
    }

    fun testCleanWhenApplicationContextIsPassed() {
        lint().files(
            paymentClientStub,
            kotlin(
                """
                package com.example.app
                import android.app.Activity
                import com.example.payments.PaymentClient
                fun setUp(activity: Activity) {
                    PaymentClient.create(activity.applicationContext)
                }
                """,
            ).indented(),
        ).run().expectClean()
    }
}
```

### 4 · Why it was designed this way

Lint walks once over the whole program and lets each check react to the nodes it cares about (the Visitor pattern). Its design follows from that:

- **UAST** (Universal Abstract Syntax Tree) unifies Java and Kotlin so a single detector handles both. `getApplicableUastTypes()` + `createUastHandler()` is a registration mechanism that lets lint visit each file once and dispatch only to the detectors that asked for that node type — an O(files) pass rather than O(files × detectors).
- **`Scope`** on the `Implementation` declares which inputs a detector needs (`JAVA_FILE_SCOPE`, `RESOURCE_FILE_SCOPE`, `MANIFEST_SCOPE`, `ALL`). Narrow scopes let lint skip whole analysis phases and support incremental, single-file analysis in the IDE.
- **Service registration** is the current discovery mechanism: the jar contains `META-INF/services/com.android.tools.lint.client.api.IssueRegistry`, whose line names your registry class. Lint still accepts the older `Lint-Registry-v2` manifest attribute (Backpack uses it), but new checks should follow the service-loader format in the official API guide.
- **`compileOnly` on `lint-api`** is mandatory because the consumer's lint provides the implementation. `lintPublish` accepts exactly one JAR. With `implementation` the lint libraries come along as well, and the build stops with "Found more than one jar in the 'lintPublish' configuration".
- **`lintPublish` vs `lintChecks`** exists because the two use cases are genuinely different: `lintChecks` adds a check to *this* module's own analysis (useful for internal conventions); `lintPublish` packages it for downstream consumers. Most library rules are about *callers*, so `lintPublish` is the one you want — and Backpack does the same with `lintPublish(project(":backpack-lint"))`.

### 5 · 🏗️ How it works internally

```mermaid
flowchart LR
    A[library-lint · JVM module] -->|META-INF/services<br/>IssueRegistry entry| B[lint.jar]
    B -->|lintPublish| C[your AAR]
    C --> D[Consumer's compile classpath]
    D --> E[AGP lint task extracts lint.jar]
    E --> F[URLClassLoader loads IssueRegistry]
    F --> G[Issues + Detectors registered]
    G --> H{Scope}
    H -->|JAVA_FILE_SCOPE| I[UAST visitor over consumer Kotlin/Java]
    H -->|RESOURCE_FILE_SCOPE| J[XML visitor over consumer res/]
    H -->|MANIFEST_SCOPE| K[merged manifest visitor]
    I --> L[context.report → lint-results-release.html/xml]
    J --> L
    K --> L
```

When the consumer runs `./gradlew lintRelease`, AGP collects `lint.jar` from every AAR on the compile classpath, loads each `IssueRegistry` in a `URLClassLoader`, and merges their `issues` lists into the analysis. Each registry declares `api = CURRENT_API` — the lint API version it was compiled against — and lint compares that against its own to decide whether to load, warn, or skip. A registry compiled against an incompatible lint API is reported to the consumer as an unloadable check, which is why a `Vendor` with a `feedbackUrl` matters: it tells them whom to tell.

`LintDetectorTest` runs this same pipeline in-process against synthetic source files, which is why detector tests are fast and require neither Gradle nor a device.

### 6 · ⚠️ Caveats & gotchas

- **A wrong service entry means no registry is loaded.** Verify the exact service path and class name inside the jar, then run lint on a real consumer. Current lint can log an invalid `lint.jar`, but diagnostics are not a substitute for an end-to-end test.
- **`compileOnly` for `lint-api` is mandatory.** With `implementation`, `lintPublish` finds more than one JAR and the build fails. Do not get round that by packing everything into one: the consumer's lint brings its own copy of the API.
- **The lint API is not stable across AGP versions.** `CURRENT_API` records what you compiled against; the default `minApi` is that same value. Lower `minApi` only after a compatibility test matrix proves the detector works on every claimed version.
- **Severity `ERROR` fails consumer builds** wherever `abortOnError` is on. For a first release, ship at `WARNING` and escalate once you have evidence of low false-positive rates.
- **A noisy check gets globally disabled**, taking your good checks with it. One wrong report costs more trust than ten correct ones earn.
- **`Scope.ALL` disables incremental analysis** for that detector and slows every consumer's build. Use the narrowest scope that works.
- **Detector tests need an Android SDK on the computer**, because `android.app.Activity` comes from there. Set `ANDROID_HOME` on the build server, or the tests stop with a message about a missing SDK.
- **Detector tests need stubs of your own API.** `LintDetectorTest` compiles the synthetic sources it is given; without a stub, `isMemberInClass` will not match and your test passes for the wrong reason. Always assert the *positive* case fails, not just that the clean case is clean.

### 7 · 🧠 Misconceptions

- *"`lintChecks` publishes my checks to consumers."* It does not. `lintChecks` is for the declaring module only; `lintPublish` is the one that ships.
- *"The lint module should be an Android library so it can see Android types."* It must be a JVM module. It analyses *source*, and the Android types it reasons about come from the analysed project's classpath, not its own. Backpack's `backpack-lint` is a plain Kotlin module.
- *"Lint runs my detector against my library's bytecode."* By default it analyses source. Bytecode-scope checks exist but are a different `Scope` and a different detector interface.
- *"A quick-fix is cosmetic."* A `LintFix` is the difference between a warning developers suppress and one they apply with `Alt+Enter`. It is the same lesson as `ReplaceWith` in deprecation.
- *"Custom lint replaces documentation."* It catches the misuse you anticipated at the call site you anticipated. Documentation still explains *why*.

### 8 · ✅❌ Pros & cons

| Mechanism | ✅ | ❌ | Cost |
|---|---|---|---|
| Shipped lint (`lintPublish`) | Enforced at consumer build time; quick-fixes; zero runtime cost | Lint API churn; false positives poison trust; extra module | Seconds of lint time per consumer build |
| Runtime check (`require`/`IllegalArgumentException`) | Always correct; no tooling coupling | Fires only when that path executes, possibly in production | A branch per call; a crash for the user |
| KDoc only | Free | Requires the caller to read at the right moment | Zero, and zero enforcement |
| `@RequiresOptIn` | Compiler-enforced acknowledgement | Gates access, cannot inspect arguments | None |
| Type-system encoding (distinct types) | Impossible to misuse | Not always expressible; more public types | More ABI to maintain |

### 9 · 🎯 When to use / avoid

| Misuse | Best mechanism | Why not lint |
|---|---|---|
| Wrong `Context` subtype passed | 🟢 Shipped lint with a quick-fix | — |
| Forgetting to call `close()`/`dispose()` | 🟢 Shipped lint (`Scope.JAVA_FILE_SCOPE`), plus a `StrictMode`-style runtime warning in debug | — |
| Calling a blocking API from the main thread | 🟢 Lint on `@WorkerThread`-annotated members | — |
| Value must be in a range | Type system (`@IntRange`, a value class) or `require()` | Lint cannot evaluate arbitrary runtime values |
| API is experimental | `@RequiresOptIn` | Lint would duplicate a compiler feature |
| Stylistic preference | README / code review | Every false positive erodes the checks that matter |
| Invariant only knowable at runtime | `require()` / `check()` | Static analysis cannot see it |

### 10 · 🔍 How to observe it

```bash
# Is the service registration correct?
./gradlew :library-lint:jar
unzip -p library-lint/build/libs/library-lint.jar \
  META-INF/services/com.android.tools.lint.client.api.IssueRegistry

# Did lint.jar make it into the AAR?
./gradlew :library:assembleRelease
unzip -l library/build/outputs/aar/library-release.aar | grep lint.jar

# Does it fire in a real consumer?
./gradlew -p test-consumer lintRelease
open test-consumer/build/reports/lint-results-release.html

# Is the issue registered at all in the consumer's lint?
./gradlew -p test-consumer lintRelease --info | grep -i PaymentClientActivityContext
```

### 11 · 📚 References

- Android developers — lint overview, running lint from Gradle, and where reports are written: <https://developer.android.com/studio/write/lint>
- AndroidX API guidelines — `checks.md` in <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/> covers shipping lint checks with a library
- Current lint API guide — detector, registry and `META-INF/services` registration: <https://googlesamples.github.io/android-custom-lint-rules/api-guide.html>
- Backpack's [`backpack-lint/build.gradle.kts`](https://github.com/Skyscanner/backpack-android/blob/main/backpack-lint/build.gradle.kts): a plain Kotlin module with `compileOnly(libs.lint.api)` and the older `Lint-Registry-v2` attribute, and [`Backpack/build.gradle.kts`](https://github.com/Skyscanner/backpack-android/blob/main/Backpack/build.gradle.kts) with `lintPublish`.
- Related: [17 · Testing](17-testing.md) for `LintDetectorTest` in a wider test strategy.

---

## Library engineering practices

Two libraries do the same job. The first has a page that begins with a line you can copy and three lines of code that work. The second begins with its history. You will use the first, even if the second is better inside.

Code is one part of a library. This topic is about the others: the first screen of the README, a sample that is always up to date, notes that tell users what changed, and restraint about what you make them download.

Several examples come from [Backpack](https://github.com/Skyscanner/backpack-android), the open-source component library of the travel site Skyscanner. Its repository is public, so you can read the real files. They were checked on 27 December 2026.

### 1 · In one line

A published library is a product: a runnable sample, a README whose first screen is working code, a real changelog, a test matrix that includes a minified consumer, an honest dependency budget, and a stated support model.

### 2 · The problem it solves

Technically excellent libraries fail on adoption for entirely non-technical reasons. A README that opens with a philosophy section instead of a dependency coordinate and five lines of usage loses the reader in the first ten seconds. A missing changelog means every upgrade requires reading commits. No sample app means every consumer reverse-engineers the intended usage from KDoc. No stated minSdk policy means consumers cannot plan. A heavy transitive dependency means an app team rejects you on APK-size grounds without ever filing an issue.

These are cheap to fix and expensive to leave broken, because you never hear about them — the consumer simply picks something else.

### 3 · Example

````markdown
<!-- README.md — the first screen. Coordinate → working code, nothing else. -->
# Payments Android

[![Maven Central](https://img.shields.io/maven-central/v/io.github.exampleorg/payments-android)](…)

```kotlin
implementation("io.github.exampleorg:payments-android:1.0.0")
```

```kotlin
val client = PaymentClient.create(applicationContext, PaymentEnvironment.Production, tokenProvider)
val session = client.createSession(PaymentRequest(Money.cents(1_299, CurrencyCode.USD)))
```

**Requirements:** minSdk 23 · Kotlin 2.4 or newer · AGP 9.x · compileSdk 34 or newer
**Support:** stable API within 1.x · security fixes on the latest major · `CHANGELOG.md` · `MIGRATION.md`
````

```kotlin
// A dependency budget you can actually enforce, not just intend.
dependencies {
    api(libs.kotlinx.coroutines.core)   // in public signatures — deliberate

    implementation(libs.okhttp)         // internal transport
    implementation(libs.kotlinx.serialization.json)

    compileOnly(libs.androidx.compose.runtime)  // optional Compose integration

    // Rejected on purpose — record the decision where the next person will look:
    //   ❌ a full analytics SDK for one HTTP call → hand-rolled
    //   ❌ an image loader for one placeholder    → ship a vector drawable
    //   ❌ all of Guava for two collection helpers
}

// Fail the build if the transitive footprint grows without a decision.
tasks.register("checkDependencyBudget") {
    notCompatibleWithConfigurationCache("reads the dependency graph while it runs")
    val runtime = configurations.named("releaseRuntimeClasspath")
    doLast {
        val modules = runtime.get().resolvedConfiguration.resolvedArtifacts
            .map { "${it.moduleVersion.id.group}:${it.moduleVersion.id.name}" }
            .toSortedSet()
        val approved = file("dependency-budget.txt").readLines()
            .filter { it.isNotBlank() && !it.startsWith("#") }.toSortedSet()
        val added = modules - approved
        check(added.isEmpty()) {
            "New transitive dependencies not in dependency-budget.txt:\n" +
                added.joinToString("\n  ", prefix = "  ")
        }
    }
}
```

```kotlin
// Telemetry that is defensible: off by default, explicit, inspectable, deletable.
public interface AnalyticsPolicy {
    public val enabled: Boolean
    /** Called with every event before transmission so consumers can audit or veto it. */
    public fun onEventRecorded(event: AnalyticsEvent): Boolean
}

public object NoAnalytics : AnalyticsPolicy {
    override val enabled: Boolean = false
    override fun onEventRecorded(event: AnalyticsEvent): Boolean = false
}

// Default is NoAnalytics: an SDK must never collect data the consumer did not ask for,
// because it becomes THEIR Play Data-safety declaration and THEIR GDPR exposure.
public fun PaymentClient.Companion.create(
    context: Context,
    environment: PaymentEnvironment,
    tokenProvider: TokenProvider,
    analytics: AnalyticsPolicy = NoAnalytics,
): PaymentClient = RealPaymentClient(context.applicationContext, environment, tokenProvider, analytics)
```

### 4 · Why it was designed this way

The practices that survive are the ones with a *mechanism* behind them, not just an intention:

- **A sample app in the repo** is the only artefact that stays honest, because it breaks when the API breaks. Backpack keeps a full demo app under `/app` and its CONTRIBUTING documents that every component appears there as a "story".
- **The README's first five lines** exist because that is what a developer evaluating you actually reads. Backpack's README opens with badges, then `mavenCentral()`, then the two `implementation` lines, then the `BpkTheme` requirement — coordinate to working code in under a screen.
- **A changelog** exists because a version number carries no detail. "Keep a Changelog" sections (Added/Changed/Deprecated/Removed/Fixed) plus an explicit **Behaviour changes** section covers the case ABI tooling cannot.
- **Screenshot tests** exist because visual regressions are invisible to unit tests and to the ABI check. Backpack takes pictures of its components in four variants (default, dark, right-to-left and themed) on every build, and its contribution guide makes the author and the reviewer responsible for looking at the changed pictures.
- **A dependency budget** exists because every `api`/`implementation` you add lands in every consumer's APK and every consumer's CVE scan.
- **A support model** exists because "how long will this API keep working?" is unanswerable without one, and consumers who cannot answer it pin and never upgrade.

### 5 · 🏗️ How it works internally

The mechanism that makes each practice enforceable is a CI job, not a policy document. Backpack's [`_build.yml`](https://github.com/Skyscanner/backpack-android/blob/main/.github/workflows/_build.yml) is a readable example:

| Job | What it runs | What it protects |
|---|---|---|
| DetektAndLint | `./gradlew detekt` (a style and mistake checker for Kotlin) then `./gradlew lint<flavour><config>` | New warnings and mistakes |
| Unit Tests | `./gradlew test<flavour><config>UnitTest` | Logic |
| Build & Tokens | build, then `generateTokens` and a check for differences | Generated code that matches its source |
| Android tests | Tests on an emulator with API 35 | Platform behaviour on a real runtime |
| Screenshots (matrix) | Four variants (default, dark mode, right-to-left, themed) with [Roborazzi](https://github.com/takahirom/roborazzi), which draws screens on the build computer without an emulator | How components look |
| Collect & commit screenshots | Combines the pictures. In a pull request it commits those that changed; in other runs it fails if anything changed (`scripts/check-no-changes.sh`) | Making the visual diff reviewable in the PR |

The token job is worth copying. Design tokens are generated into the repository, CI generates them again, and a difference means that the committed files no longer match their source. That converts "remember to regenerate" into a mechanical check — the same pattern as the dump for the ABI and screenshot baselines for visuals.

### 6 · ⚠️ Caveats & gotchas

- **A sample app that is not built in CI stops working without anyone noticing.** Add `:sample:assembleRelease` to the pipeline, minified.
- **Auto-generated release notes are not a changelog.** They are commit subjects. Behaviour changes — the ones that actually break consumers — need a human-written section.
- **Screenshot tests are flaky unless the rendering environment is pinned.** The device description, density, font and locale must all be fixed. Backpack's CI makes new pictures on every run and has people look at the differences.
- **Paparazzi and Roborazzi are community projects**, not Google products; their compatibility with a new AGP/Compose release is not guaranteed on day one.
- **A `minSdk` bump is a breaking change** for someone even with no signature change; treat it as major-only and announce it early.
- **Transitive dependencies are your CVE surface.** A consumer's security scan reports *your* dependency as *their* vulnerability.
- **Copyleft licences in a distributed AAR are a legal problem, not a technical one.** GPL is generally incompatible with proprietary consumer apps; LGPL's relinking requirement is awkward under static linking. Get legal sign-off rather than guessing.

### 7 · 🧠 Misconceptions

- *"Docs are a release-day task."* The README's first five lines are an API design tool — if you cannot write them cleanly, the API is wrong. Write them before the implementation.
- *"Screenshot tests are only for design systems."* Any library that renders — a chart, a media control, a map overlay — has a visual contract that unit tests cannot express.
- *"More features means more adoption."* Every feature is permanent ABI and permanent support surface. The libraries with the best reputations are usually the ones that said no more often.
- *"Analytics in an SDK is normal."* It becomes the consumer's Play Data-safety declaration and their regulatory exposure. Default off, disclosed, and inspectable is the only defensible position.
- *"A test matrix means many device models."* It means the *axes that change behaviour*: minSdk vs target API, minified vs not, Java vs Kotlin call sites, and — for KMP — each platform. Device breadth is a distant fifth.

### 8 · ✅❌ Pros & cons

| Practice | ✅ | ❌ | Cost |
|---|---|---|---|
| Sample app in repo, built in CI | Keeps the API honest; doubles as documentation | Another module to maintain and keep compiling | One more module per build |
| README-first design | Catches bad ergonomics before ABI exists | Feels like procrastination | An hour, once, per API |
| Hand-written CHANGELOG | Consumers can upgrade confidently | Discipline every PR | Minutes per PR |
| Screenshot matrix (default/dark/RTL/themed) | Catches visual and layout regressions ABI tools cannot | Flaky without a pinned environment; baseline churn | Minutes of CI per variant; storage for baselines |
| Minified consumer fixture | Proves `consumerProguardFiles` work | Another project in CI | One R8 run per release |
| Dependency budget check | Transitive growth becomes a decision | Occasional friction on legitimate additions | Seconds per build |
| Published support model | Consumers can plan; fewer "is this maintained?" issues | You are held to it | A page in the README |
| Opt-in telemetry | Defensible; builds trust | Less data for you | A little code, and honesty |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| Any published library | README-first, CHANGELOG, sample, ABI gate | "We'll document it before 1.0" |
| Library renders anything | Screenshot tests across default/dark/RTL/large-font | Manual visual review |
| Pure-logic library | Property/contract tests; skip screenshots | Screenshot infrastructure you will not maintain |
| Considering a new dependency | Measure the transitive footprint; write the decision down | Adding it because it saves twenty lines |
| Considering telemetry | Opt-in, documented, inspectable, off by default | Anything implicit |
| Library used by ≥5 external teams | Publish an explicit support model and deprecation windows | Answering the same question per team |
| Small internal utility, one consumer | Keep it proportionate: README + tests + ABI gate | Full product ceremony |

### 10 · 🔍 How to observe it

```bash
# The transitive footprint every consumer inherits:
./gradlew :library:dependencies --configuration releaseRuntimeClasspath

# Does the minified consumer actually work?
./gradlew -p test-consumer assembleRelease   # with optimization { enable = true }

# What does the library contribute to APK size, really?
./gradlew -p test-consumer assembleRelease
# then: Android Studio → Build > Analyze APK, or `apkanalyzer dex packages <apk>`

# Are the docs still true? Build the sample against the published artifact:
./gradlew :sample:assembleRelease -PuseCoordinates=true
```

### 11 · 📚 References

- AndroidX API guidelines — `dependencies.md` and `modules.md` in <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/> cover dependency policy and module structure
- Android developers — R8 keep-rule quality and the R8 Configuration Analyzer for auditing what your rules cost consumers: <https://developer.android.com/topic/performance/app-optimization/enable-app-optimization>
- Backpack's [README](https://github.com/Skyscanner/backpack-android/blob/main/README.md), [`CONTRIBUTING.md`](https://github.com/Skyscanner/backpack-android/blob/main/CONTRIBUTING.md) (screenshot tests, local publishing) and [`_build.yml`](https://github.com/Skyscanner/backpack-android/blob/main/.github/workflows/_build.yml) (the jobs in the table).
- Related: [17 · Testing](17-testing.md), [16 · Gradle, build, R8 & delivery](16-gradle-build-r8-delivery.md), [25 · Best practices & design process](25-best-practices-and-design-process.md).

---

## KMP publishing

You would like `Backoff` in the iPhone app as well. **Kotlin Multiplatform** (KMP) compiles the same Kotlin source for several platforms. An iPhone cannot use a JAR, so publishing now produces several packages: one for Android, one for the Java virtual machine, one for each kind of Apple device.

Users should not have to know that. They write one line, `implementation("com.example:shared:1.0.0")`, and each receives the right package. What makes that work is an extra small module, the **root**, which contains a list: for Android take this one, for iOS that one. [Chapter 22](22-kmp-and-beyond.md) explains multiplatform code; this topic is only about publishing it.

### 1 · In one line

A Kotlin Multiplatform library publishes a *root* module plus one module per target, and Gradle Module Metadata is the only thing that makes the root coordinate resolve to the right artifact — a POM cannot express it.

### 2 · The problem it solves

Before variant-aware resolution, cross-platform Kotlin meant per-platform coordinates (`mylib-jvm`, `mylib-android`, `mylib-js`) and a README explaining which one each consumer should declare. The consumer had to know their own platform, and any mismatch surfaced as a `NoClassDefFoundError` or a missing `expect`/`actual` implementation. Worse, a shared module consumed from an Android app and a JVM test could silently pick the wrong artifact, because Maven's model has no concept of "the same library, different platform".

KMP publishing exists to make `implementation("com.example:shared:1.0.0")` correct on every platform.

### 3 · Example

```kotlin
// shared/build.gradle.kts
plugins {
    alias(libs.plugins.kotlin.multiplatform)
    alias(libs.plugins.android.kotlin.multiplatform.library)
    id("com.vanniktech.maven.publish") version "0.37.0"
}

group = "com.example"
version = providers.gradleProperty("VERSION_NAME")
    .orElse("0.0.1-SNAPSHOT")
    .get()

kotlin {
    explicitApi()

    android {
        namespace = "com.example.shared"
        compileSdk = 37
        minSdk = 23
        // There is no defaultConfig here. Rules are packaged only with publish = true.
        optimization {
            consumerKeepRules.apply {
                publish = true
                file("consumer-rules.pro")
            }
        }
    }
    jvm()
    iosArm64()               // iPhones
    iosSimulatorArm64()      // the simulator on a Mac with an Apple chip

    sourceSets {
        commonMain.dependencies {
            api(libs.kotlinx.coroutines.core)      // in a public signature → api
            implementation(libs.kotlinx.serialization.json)
        }
        androidMain.dependencies {
            implementation(libs.kotlinx.coroutines.android)
        }
        commonTest.dependencies {
            implementation(libs.kotlin.test)
        }
    }

    @OptIn(org.jetbrains.kotlin.gradle.dsl.abi.ExperimentalAbiValidation::class)
    abiValidation() // keepLocallyUnsupportedTargets defaults to true
}

// The Kotlin plugin creates root + target publications. Vanniktech adds sources/docs,
// signs all of them, and uploads one Central deployment.
mavenPublishing {
    publishToMavenCentral()
    signAllPublications()
    pom {
        name.set("Example Shared")
        description.set("Shared domain logic for Example apps.")
        url.set("https://github.com/exampleorg/shared")
        licenses { license {
            name.set("The Apache License, Version 2.0")
            url.set("https://www.apache.org/licenses/LICENSE-2.0.txt")
            distribution.set("repo")
        } }
        developers { developer { id.set("exampleorg"); name.set("Example Team") } }
        scm {
            connection.set("scm:git:https://github.com/exampleorg/shared.git")
            developerConnection.set("scm:git:ssh://git@github.com/exampleorg/shared.git")
            url.set("https://github.com/exampleorg/shared")
        }
    }
}
```

```yaml
# macOS is the safe release host when Apple linking, tests or cinterop are present.
# A publication with only Kotlin code can also run on Linux or Windows.
jobs:
  publish:
    runs-on: macos-latest          # must be an Apple-chip runner
    environment: maven-central     # holds the secrets; only v* tags may use it
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with: { distribution: temurin, java-version: '21' }
      - run: ./gradlew checkKotlinAbi
      - run: ./gradlew publishAndReleaseToMavenCentral -PVERSION_NAME=${GITHUB_REF_NAME#v}
        env:
          ORG_GRADLE_PROJECT_mavenCentralUsername: ${{ secrets.CENTRAL_TOKEN_USERNAME }}
          ORG_GRADLE_PROJECT_mavenCentralPassword: ${{ secrets.CENTRAL_TOKEN_PASSWORD }}
          ORG_GRADLE_PROJECT_signingInMemoryKey:  ${{ secrets.SIGNING_KEY }}
          ORG_GRADLE_PROJECT_signingInMemoryKeyPassword: ${{ secrets.SIGNING_PASSWORD }}
```

```kotlin
// Consumer — one coordinate, every platform:
dependencies { implementation("com.example:shared:1.0.0") }
// Android app  → shared-android-1.0.0.aar
// JVM service  → shared-jvm-1.0.0.jar
// Kotlin/Gradle Native consumer → shared-iosarm64-1.0.0.klib
// Swift packages (and private pods) need a separately packaged XCFramework; a Maven KLib is not one.
```

### 4 · Why it was designed this way

The design has three deliberate parts:

- **The root publication is a metadata/control module, not a platform runtime binary.** Its `.module` file lists variants with `available-at` records pointing at per-target modules; its ordinary `shared-<version>.jar` carries common metadata for tooling. This *redirection* is why one coordinate can serve every platform.
- **Attributes do the matching.** `org.jetbrains.kotlin.platform.type` distinguishes `androidJvm`, `jvm`, `native`, `js`, `wasm`; Native variants add a target attribute (`iosArm64`, `iosSimulatorArm64`, …). Under AGP 9, `com.android.kotlin.multiplatform.library` produces one Android variant, so the legacy `androidTarget { publishLibraryVariants("release") }` call and build-type attribute are gone.
- **A Mac is required for Apple linking, tests, CocoaPods and Apple cinterop, but not for every publication.** Kotlin can compile and publish Apple targets that contain only Kotlin code from Linux or Windows. (A *KLib* is Kotlin's own library format for the native targets; *cinterop* is calling C or Objective-C code.) Since Kotlin 2.5 the Mac must have an Apple chip; Intel Macs can no longer run the compiler for these targets. Use macOS when the module touches Apple toolchains or when you need to prove the final framework/XCFramework actually links and runs.

The Android artifact inside a KMP publication is still an ordinary AAR with all the AAR obligations — resources, manifest, consumer keep rules — so nothing in this chapter's Android sections stops applying.

### 5 · 🏗️ How it works internally

`./gradlew :shared:publishToMavenLocal` produces:

```text
com/example/shared/1.0.0/
  shared-1.0.0.module          ← ROOT metadata: the redirection table. Essential.
  shared-1.0.0.pom             ← a stub POM for Maven consumers
  shared-1.0.0.jar             ← common metadata for tooling; not a platform runtime
com/example/shared-android/1.0.0/
  shared-android-1.0.0.aar     ← ordinary AAR: res/, manifest, proguard.txt…
  shared-android-1.0.0.module
com/example/shared-jvm/1.0.0/
  shared-jvm-1.0.0.jar
com/example/shared-iosarm64/1.0.0/
  shared-iosarm64-1.0.0.klib
com/example/shared-iossimulatorarm64/1.0.0/
  shared-iossimulatorarm64-1.0.0.klib
```

The root `.module` contains, per target, an entry shaped like:

```json
{
  "name": "androidApiElements-published",
  "attributes": {
    "org.gradle.jvm.environment": "android",
    "org.gradle.libraryelements": "aar",
    "org.gradle.usage": "java-api",
    "org.jetbrains.kotlin.platform.type": "androidJvm"
  },
  "available-at": {
    "group": "com.example", "module": "shared-android", "version": "1.0.0"
  }
}
```

Resolution is therefore two hops: the consumer asks for `com.example:shared:1.0.0`, Gradle reads the root metadata, matches its own attributes against the variant list, and *re-targets* the dependency at `com.example:shared-android:1.0.0`. Delete or fail to publish the root module and there is nothing to match against — the consumer gets "no matching variant", not "artifact not found".

ABI validation for KMP works through the Kotlin Gradle plugin's `abiValidation` (with the Android multiplatform plugin since Kotlin 2.4.20). Its default `keepLocallyUnsupportedTargets = true` preserves unsupported targets by inference. Set it to `false` only when the selected CI host can generate every required dump and you deliberately want any unsupported target to fail the check.

### 6 · ⚠️ Caveats & gotchas

- **Do not combine `org.jetbrains.kotlin.multiplatform` with `com.android.library` on AGP 9.** Use `com.android.kotlin.multiplatform.library`; it creates the single Android publication without `publishLibraryVariants("release")` or a top-level `android {}` block.
- **Publishing only the target modules and not the root is the classic broken KMP release.** Always verify `<group>/<module>/<version>/<module>-<version>.module` exists at the *root* coordinate.
- **Host requirements depend on the output.** Pure-Kotlin Apple KLibs can publish off-Mac; Apple cinterop, CocoaPods tasks, framework/XCFramework linking and Apple tests require macOS. Run at least those verification tasks on a Mac.
- **Every root and target publication needs sources, docs and signatures for Central.** Raw KMP `maven-publish` does not add javadoc jars; use a helper such as vanniktech or attach explicit placeholder/Dokka jars.
- 🧪 **The set of files is changing.** With many targets a release consists of hundreds of files, and Central now limits how many you may publish per month. Kotlin 2.5 can pack all platform artifacts except Android and JVM into one `.kar` archive (`publicationFormat.set(KotlinPublicationFormat.KOTLIN_ARCHIVE)` in `kotlin { publishing { } }`). Publishing this way is experimental, so the tree above is still the default.
- **Configuration-cache compatibility is version-specific.** Rehearse the exact KGP/AGP/publishing-plugin combination with `--configuration-cache`; disable it only for a demonstrated publish failure.
- 🔴 **Do not plan a new public pod.** The public CocoaPods registry (*trunk*) has been [read-only since December 2026](https://blog.cocoapods.org/CocoaPods-Specs-Repo/). Existing pods still install, but neither new libraries nor new versions are accepted. For iPhone developers who do not use Gradle, publish the XCFramework as a Swift package; [chapter 22](22-kmp-and-beyond.md) compares the routes. A pod in a specs repository of your own still works.
- **Attribute mismatches produce long, unhelpful errors.** The message lists every candidate variant and every attribute; read it bottom-up looking for `platform.type` first.
- **The Android artifact is a real AAR.** Resources, manifest entries and consumer keep rules all still apply — a common oversight when the module "feels" like shared Kotlin.

### 7 · 🧠 Misconceptions

- *"Gradle Module Metadata is optional; the POM is the real thing."* For KMP the root POM is a stub. Every platform decision is in `.module`. Suppressing metadata publication breaks the library entirely.
- *"`commonMain` code becomes a single runtime artifact everyone uses."* Each target gets its own compiled artifact. The root `shared-<version>.jar` carries common metadata for tooling; it is not an Android/JVM/Native runtime binary.
- *"KMP replaces the AAR."* The Android target still produces an AAR.
- *"A published iOS KLib is a CocoaPod or Swift package."* It is not. Either needs a framework or XCFramework packaging step and Apple-side verification, and the public pod registry takes no new versions any more.
- *"BCV supports KMP the same way it supports JVM."* KLib ABI validation is experimental; KGP's `abiValidation` handles multiplatform more directly, including inference for unsupported hosts.

### 8 · ✅❌ Pros & cons

| Dimension | KMP publication | Per-platform libraries |
|---|---|---|
| Consumer experience | One coordinate resolves everywhere | Consumer must pick the right artifact |
| Metadata | Requires correct `.module`; failures are cryptic | Simple POMs |
| CI | Pure KLibs can cross-publish, but Apple cinterop/link/test still needs macOS; larger matrix | Each platform builds on its natural host |
| Artifact count | The root plus one per target, all signed and validated | One per published platform |
| ABI validation | KGP `abiValidation` with host inference; KLib support experimental | Mature per-platform tooling |
| Release size/time | Longer publish; more to verify | Shorter per artifact, more coordination |
| Code duplication | None | Full duplication of shared logic |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| Domain/networking/persistence logic shared with iOS | KMP publication | Re-implementing per platform |
| Android-only UI library | Plain AAR | KMP, which adds targets nobody consumes |
| Shared models used by an Android app and a JVM backend | KMP with `jvm()` + Android-KMP `android {}`, or simply a pure JVM JAR | An Android library, which the backend cannot consume |
| Pure-Kotlin Apple KLib targets only | Linux/Windows publication is viable; still verify an Apple consumer on macOS | Assuming Maven publication proves framework integration |
| Apple cinterop, CocoaPods, frameworks or tests | macOS CI for those tasks (and often for the release) | Treating a KLib upload as an Apple integration test |
| Strict ABI gating across targets | KGP `abiValidation`; set `keepLocallyUnsupportedTargets = false` only on a host that can generate every dump | BCV's experimental KLib support |
| A first KMP release | Publish `-SNAPSHOT` and consume from all three platforms before tagging | Going straight to Central |

### 10 · 🔍 How to observe it

```bash
./gradlew :shared:publishToMavenLocal
find ~/.m2/repository/com/example -name '*.module' | sort

# The root metadata must list every target and redirect correctly:
jq '.variants[] | {name, platform: .attributes["org.jetbrains.kotlin.platform.type"], at: ."available-at".module}' \
   ~/.m2/repository/com/example/shared/1.0.0/shared-1.0.0.module

# What did an Android consumer actually resolve to?
./gradlew :androidApp:dependencyInsight --dependency com.example:shared \
  --configuration releaseRuntimeClasspath
# Expect: com.example:shared:1.0.0 → com.example:shared-android:1.0.0

./gradlew checkKotlinAbi        # ABI gate across targets
```

### 11 · 📚 References

- Kotlin — *Binary compatibility validation in the Kotlin Gradle plugin*, incl. `keepLocallyUnsupportedTargets` for multiplatform hosts: <https://kotlinlang.org/docs/gradle-binary-compatibility-validation.html>
- Kotlin — backward-compatibility guidelines, incl. the experimental KLib validation note: <https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html>
- Android developers — Gradle Module Metadata and variant-aware dependency management (the mechanism KMP relies on): <https://developer.android.com/build/publish-library/configure-pub-variants>
- Android developers — AGP 9 Android-KMP library plugin and its single-variant `kotlin { android { … } }` DSL: <https://developer.android.com/kotlin/multiplatform/plugin>
- Binary compatibility validator — experimental KLib ABI validation support: <https://github.com/Kotlin/binary-compatibility-validator>
- Related: [22 · KMP and beyond](22-kmp-and-beyond.md).

---

## Design-system libraries specifically

A **design system** is a library of buttons, colours, text styles and spacing that keeps all screens of a company alike. Suppose you make its button two pixels taller. No method changed, so every check in this chapter passes, and four hundred screens in twelve apps move.

So a design system makes promises that no list of methods can hold: how things look, how they behave for someone using a screen reader, and what a colour name means. This topic is about checking those. A **token** is a named design value, such as `textPrimary` for the colour of normal text.

The practices are taken from the public [Backpack repository](https://github.com/Skyscanner/backpack-android), as it was on 27 December 2026.

### 1 · In one line

A design system promises how things look and behave as well as which functions exist, so its release checks include pictures and accessibility, and users get longer to adapt because every screen depends on it.

### 2 · The problem it solves

A design system's most important guarantees are invisible to every tool in the previous sections. Renaming a colour resource leaves the `.api` file as it was, because resource names are not in it, and yet every screen that used the old name stops compiling. Adjusting a button's vertical padding by 2 dp passes the ABI check and the unit tests, and changes the layout of hundreds of screens across a dozen apps. Dropping a `contentDescription` default breaks TalkBack for every consumer at once, with no compile error anywhere.

The second problem is *reach*. A utility library has a handful of call sites per consumer; a design system is on every screen. That asymmetry is why its deprecation windows must be longer and its major versions rarer — the migration cost is multiplied by the number of screens, not the number of consumers.

### 3 · Example

```kotlin
// An invented badge that follows the rules above. (Backpack's real BpkBadge differs.)
@Composable
public fun DsBadge(
    // 1. Text is a PARAMETER, never a string resource inside the component.
    text: String,
    // 2. Modifier on the container only, immediately after required params, defaulted.
    modifier: Modifier = Modifier,
    // 3. Finite option sets are enums/sealed types, never Strings or Ints.
    type: BadgeType = BadgeType.Normal,
    icon: DsIcon? = null,
    // 4. Accessibility is part of the API, with a sensible default derived from content.
    contentDescription: String = text,
) {
    // 5. Every visual value comes from a token. No literals.
    val colors = DsTheme.colors
    val background = when (type) {
        BadgeType.Normal -> colors.surfaceHighlight
        BadgeType.Success -> colors.statusSuccessFill
        BadgeType.Warning -> colors.statusWarningFill
        BadgeType.Critical -> colors.statusDangerFill
    }

    Row(
        modifier = modifier
            // 6. Size and semantics are contracts. (48 dp matters if it can be tapped.)
            .defaultMinSize(minHeight = 48.dp)
            .semantics(mergeDescendants = true) { this.contentDescription = contentDescription }
            .background(background, RoundedCornerShape(DsTheme.radii.sm))
            .padding(horizontal = DsTheme.spacings.md, vertical = DsTheme.spacings.sm),
        horizontalArrangement = Arrangement.spacedBy(DsTheme.spacings.sm),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        // 7. Children get no Modifier parameter from the caller — the container owns layout.
        if (icon != null) DsIcon(icon = icon, contentDescription = null)
        DsText(text = text, style = DsTheme.typography.footnote)
    }
}
```

Backpack's real [`BpkBadge`](https://github.com/Skyscanner/backpack-android/blob/main/backpack-compose/src/main/kotlin/net/skyscanner/backpack/compose/badge/BpkBadge.kt) shows a rule from this chapter at work. One function has a `style` parameter, with which the badge can be made tappable. A second one without it calls the first. A component that grows by adding such a function breaks no compiled code.

Here is a larger change, again invented: a button whose two switches, `enabled` and `loading`, become one state.

```kotlin
// Evolving a component across a major boundary without breaking any screen.
// 2.0 — add the new surface; the old one delegates and is deprecated at WARNING.
@Composable
public fun DsButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    type: ButtonType = ButtonType.Primary,
    size: ButtonSize = ButtonSize.Default,
    state: ButtonState,   // replaces enabled + loading. No default until 3.0, see below.
    icon: DsIcon? = null,
    iconPosition: ButtonIconPosition = ButtonIconPosition.Start,
) { /* real implementation */ }

@Deprecated(
    message = "Use the ButtonState overload; `enabled` and `loading` cannot express Loading+Disabled.",
    replaceWith = ReplaceWith(
        "DsButton(text, onClick, modifier, type, size, " +
            "if (loading) ButtonState.Loading else if (!enabled) ButtonState.Disabled " +
            "else ButtonState.Enabled)",
    ),
    level = DeprecationLevel.WARNING,   // → ERROR in 2.2 → HIDDEN in 2.9 → removed in 3.0
)
@Composable
public fun DsButton(
    text: String,
    onClick: () -> Unit,
    modifier: Modifier = Modifier,
    type: ButtonType = ButtonType.Primary,
    size: ButtonSize = ButtonSize.Default,
    enabled: Boolean = true,
    loading: Boolean = false,
): Unit = DsButton(
    text = text, onClick = onClick, modifier = modifier, type = type, size = size,
    state = when {
        loading -> ButtonState.Loading
        !enabled -> ButtonState.Disabled
        else -> ButtonState.Enabled
    },
)
```

Why has `state` no default value? With one, a plain `DsButton("Save", onClick)` would fit both functions equally well, and the compiler refuses it: *overload resolution ambiguity*. The new version would then break nearly every call on every screen. Without a default, such a call goes to the old function and shows the deprecation warning. When the old function is hidden or gone, give `state` its default; adding a default to an existing parameter keeps the old method and is binary compatible. (Tried with Kotlin 2.5.0 on ordinary functions with the same shape.)

```kotlin
// Token renames get an alias period, because tokens are referenced by NAME.
public object DsColors {
    /** @deprecated Renamed to the semantic [textPrimary] in 2.0; alias removed in 3.0. */
    @Deprecated("Use textPrimary", ReplaceWith("textPrimary"), DeprecationLevel.WARNING)
    public val skyGrayTint01: Color get() = textPrimary
    public val textPrimary: Color get() = /* generated */ Color.Unspecified
}
// `val`, never `const val`: a token value change must reach consumers without recompilation.
```

The checks before a release:

| Check | Catches | In Backpack |
|---|---|---|
| `checkKotlinAbi` | ABI breaks | None found in its build files; add one to yours |
| Screenshot: **default** | Layout/colour regressions | `Screenshots (default)` job |
| Screenshot: **dark mode** | Missing/incorrect dark tokens | `Screenshots (dark mode)` |
| Screenshot: **RTL** | Unmirrored padding, start/end vs left/right | `Screenshots (RTL)` |
| Screenshot: **themed** | Broken theme overrides | `Screenshots (themed)` |
| Token regeneration diff | Committed tokens drifting from source | "Tokens check" job |
| Detekt + lint | Convention drift | `DetektAndLint` job |
| Tests on an emulator | Interaction and accessibility behaviour | `Android tests` |

### 4 · Why it was designed this way

What distinguishes this work, with the place in Backpack where you can see it. Most rules are in its [component standards](https://github.com/Skyscanner/backpack-android/blob/main/.github/copilot-instructions.md):

- **Tokens are generated, not hand-written.** [`Backpack/tokens.gradle.kts`](https://github.com/Skyscanner/backpack-android/blob/main/Backpack/tokens.gradle.kts) and its counterpart for Compose generate the source files, and the CI has a **"Tokens check"** step that generates them again and looks for differences. The standards say: *"Never modify auto generated tokens or create new ones."* A single upstream source of truth means design and code cannot disagree.
- **Tokens are published as public resources**, not constants. Backpack's README documents `@dimen/bpkBorderRadiusSm`, `@color/bpkSkyBlue`, `@color/bpkTextPrimary`, `@dimen/bpkElevationSm`, `@dimen/bpkSpacingLg`, and `?bpkTextBaseSize` as the consumer-facing API. Resources resolve at runtime, so a token value change reaches consumers without recompilation — the opposite of `const val`.
- **Theming is mandatory and enforced by API shape.** The README requires every component to live inside `BpkTheme` (an XML theme parent for Views, a Composable wrapper for Compose). Making the theme the container rather than a parameter means components read tokens from `CompositionLocal`/theme attributes, so re-theming needs no API change.
- **Accessibility is given as numbers.** The standards ask for TalkBack support, keyboard operability with visible focus, **48 dp × 48 dp minimum touch targets with ≥8 dp spacing**, **4.5:1 text contrast** and **3:1 for UI controls and graphics**, **text scaling to 200%** without clipping or overlap, and programmatic announcement of error/loading/selection state.
- **API consistency is a written standard.** The same file mandates consistent parameter naming and ordering across components, sealed classes/enums for finite option sets, non-nullable-by-default parameters, and — the Compose-specific rule that most systems get wrong — *"Modifiers should be used to apply styles and behaviors to the container (parent component)… Modifier should never be used by children components."*
- **Text is a parameter, never a resource.** *"Consumer should provide text related values via API parameters, not via string resources"* — content descriptions, labels, placeholders. A design system that hard-codes strings cannot be localised by its consumers.
- **Governance is mechanical.** Component templates (`templates/`), a demo-app story per component, a per-component README with screenshots, and the checklist at the end of `copilot-instructions.md` make review a checklist rather than a debate.
- **Compose is the forward path; Views are maintained.** *"New components should be developed using Jetpack Compose and located in backpack-compose… Do not update View-based components unless absolutely necessary."* Two published artifacts (`backpack-android` for Views, `backpack-compose` for Compose) let a consumer migrate screen by screen rather than atomically.

### 5 · 🏗️ How it works internally

Backpack's [`_build.yml`](https://github.com/Skyscanner/backpack-android/blob/main/.github/workflows/_build.yml) runs the screenshot tests four times in parallel, as **default, dark mode, RTL and themed** (the contribution guide says that the themed run is skipped for Compose). A later job collects the pictures. In a pull request it commits the ones that changed. In other runs, such as a release, it runs `scripts/check-no-changes.sh`, which fails if any picture differs from the committed one. The guide then says what people must do: CI *always* makes new pictures, and the author and the reviewer have to look at them under "Files changed". A commit made by CI does not start CI again, so afterwards somebody has to push another commit, which may be empty.

There is a trade in this. A test that fails when a picture differs from the stored one is stricter, but it also fails when only the machine that drew it differs. Letting CI draw every picture keeps the machine the same, and showing the differences to a person replaces the pass or fail. The price is that a change nobody looks at gets through.

The two-artifact structure completes the picture:

| Artifact | Module | Publishes | Consumer |
|---|---|---|---|
| `net.skyscanner.backpack:backpack-android` | `Backpack/` | Views, XML themes, token resources, and the lint rules | View-based screens |
| `net.skyscanner.backpack:backpack-compose` | `backpack-compose/` | Compose components, generated Compose tokens, `BpkTheme` | Compose screens |
| — | `backpack-common/` | Shared code, consumed via `api(project(":backpack-common"))` | Both |
| — | `backpack-lint/` | JVM lint rules, packaged into the AAR by `lintPublish` | Both consumers' builds |

The View artifact declares Material, ConstraintLayout, CardView and Google Maps as `api` dependencies. If their types appear in the components' public functions, they have to be. In this way a design system passes on the major versions of its dependencies as part of its own promise.

### 6 · ⚠️ Caveats & gotchas

- **Screenshot tests that fail at random usually have an environment problem.** The renderer, density, locale, fonts and animation settings must all be fixed. Backpack lets only CI draw the pictures.
- **Commits made by CI do not start CI.** After it has committed new pictures, push another commit, or the checks never run on them.
- **Write resource names in full in your documentation**, `com.example.ds.R.color.textPrimary`. Whether the short form works depends on a setting in the *user's* build.
- **`api` dependencies in a View design system are unavoidable and expensive.** Each of their major versions becomes part of your promise, as with Material and Maps in Backpack.
- **Renaming a token that is an Android resource breaks its users**, although the `.api` file does not change. Their source stops compiling, and a library compiled earlier fails with `NoSuchFieldError` when it reads the old name from `R`. Keep an alias for a full major cycle.
- **Accessibility defaults must be overridable.** A hard-coded `contentDescription` is as wrong as none; expose it as a parameter with a sensible default, as Backpack's standards require.
- **Compose and View parity drifts.** Backpack's answer is an explicit policy — Compose for new work, Views maintained only — rather than pretending both stay equal.

### 7 · 🧠 Misconceptions

- *"Design tokens are constants."* They are *semantic contracts*. `bpkTextPrimary` promises "the colour for primary text in the current theme", not a hex value. Publishing them as resources or theme-backed properties is what lets the value change without breaking anyone; publishing them as `const val` freezes yesterday's hex code into every consumer's bytecode.
- *"The ABI check is green, so the release is safe."* For a design system it means the *least* important contract held. Contrast, spacing, RTL mirroring and dark-mode colours are all outside its reach.
- *"Accessibility is a QA phase."* Backpack's standards make it an API-design constraint: touch target size, semantics, and contrast are decided when the component's parameters are decided, not audited afterwards.
- *"Supporting Views and Compose means two copies of everything."* Backpack ships two artifacts over a shared `backpack-common` and a shared generated token source, with an explicit policy that only one of them receives new components.
- *"Passing a `Modifier` to child components makes them more flexible."* It makes layout unpredictable and the component's contract unenforceable. The container owns the modifier; that is why Backpack's standards forbid it on children.

### 8 · ✅❌ Pros & cons

| Practice | ✅ | ❌ | Cost |
|---|---|---|---|
| Generated tokens with a CI drift check | Design and code cannot disagree | Generator to maintain; contributors cannot hand-edit | One CI job; a build-logic script |
| Tokens as public resources | Value changes reach consumers with no recompile | Resource names become permanent API; `R` collisions | Requires strict prefixing |
| Screenshot matrix (default/dark/RTL/themed) | Catches visual changes that ABI tooling cannot | Environment-sensitive; baseline storage; ~4× runtime | Minutes of CI per variant plus repo size |
| Mandatory theme wrapper (`BpkTheme`) | Re-theming needs no API change | Components unusable outside the theme; a support question | One `CompositionLocal` lookup per component |
| Numeric accessibility contracts | Consumers inherit compliance | Constrains visual design (48 dp, 4.5:1, 200% text) | Occasional design negotiation |
| Two artifacts (Views + Compose) | Consumers migrate screen by screen | Two surfaces, two test suites, drifting parity | Roughly double maintenance for the overlap |
| Long deprecation windows | Consumers migrate hundreds of screens on their schedule | Old and new code paths coexist for a full major | Extra ABI and extra tests carried for a year+ |

### 9 · 🎯 When to use / avoid

| Situation | Do | Instead of |
|---|---|---|
| Component used across ≥2 apps | Publish it in the design system with the full gate | Copying it per app |
| One-off screen-specific UI | Keep it in the app | Adding it to the design system, where it becomes permanent |
| Design changes a token value | Ship it; consumers pick it up by name | Adding a new token and leaving the old one wrong |
| Design renames a token | Alias for a full major cycle, `WARNING` → `ERROR` | Renaming in a minor |
| New component | Compose, in the Compose artifact, with a demo story, README, screenshots and a11y review | A View component "for parity" |
| Existing View component needs a change | Only if genuinely necessary; steer consumers to Compose | Maintaining full parity indefinitely |
| Component's visual contract must change | New parameter/variant with new screenshots; deprecate the old shape | Changing the existing one in place |
| A design system without screenshot infrastructure | Build it before 1.0 | Relying on manual visual review |

### 10 · 🔍 How to observe it

```bash
# Draw the test pictures locally, as Backpack's contribution guide describes:
./gradlew recordRoborazziOssDebug -Dvariant=default --tests '*BpkBadgeTest'
./gradlew :app:recordScreenshots      # a different task: pictures for the documentation

# Contrast, touch targets, and semantics — measured, not eyeballed:
#   Android Studio → Layout Inspector, and Accessibility Scanner on the demo app
./gradlew :app:installOssDebug

# Confirm generated tokens have not drifted from their source:
./gradlew generateTokens && git status --porcelain    # any change = drift

# Confirm consumers see the token resources you think they do:
unzip -p Backpack-release.aar public.txt | head
```

For a complete setup to read, see Backpack's `_build.yml`: four screenshot jobs, one that combines them, and a person who looks at the result.

### 11 · 📚 References

- Backpack's [component standards](https://github.com/Skyscanner/backpack-android/blob/main/.github/copilot-instructions.md): the accessibility numbers, API principles, token rules, Compose before Views, and the component checklist.
- Backpack's [README](https://github.com/Skyscanner/backpack-android/blob/main/README.md): the two artifacts, the required `BpkTheme`, and tokens as public resources.
- Backpack's [`_build.yml`](https://github.com/Skyscanner/backpack-android/blob/main/.github/workflows/_build.yml) and [`CONTRIBUTING.md`](https://github.com/Skyscanner/backpack-android/blob/main/CONTRIBUTING.md): the jobs and the way pictures are reviewed.
- AndroidX Compose API guidelines live in `compose_api_guidelines/` under <https://android.googlesource.com/platform/frameworks/support/+/androidx-main/docs/api_guidelines/>
- Related: [05 · Compose UI performance & adaptive](05-compose-ui-performance-and-adaptive.md), [17 · Testing](17-testing.md).

---

## Precise definitions

You have met all of these. The wording here is exact, for looking up and for discussions.

| Term | Precise definition | Informal gloss | Common misuse |
|---|---|---|---|
| **Binary compatibility** | A newer artifact can replace an older one *without recompiling clients*: every owner/name/descriptor a client's constant pool references still resolves, and the class hierarchy still satisfies old verification. | "The already-built APK keeps running after you bump the dependency." | Calling a Kotlin default-parameter addition "binary compatible" because source still compiles. |
| **Source compatibility** | Existing client *source* compiles unchanged against the newer artifact. The resulting bytecode may differ from before. | "Callers re-run Gradle and it still builds." | Assuming source compatibility protects consumers who never recompile — it does not. |
| **Behavioural compatibility** | Existing valid client code observes the same documented semantics: threading, ordering, exceptions, persisted encodings, side effects. | "It still *means* the same thing." | Treating an unchanged signature as non-breaking when the callback moved off the main thread. |
| **ABI** (Application Binary Interface) | The JVM/DEX-level callable surface compiled callers reference. In Kotlin this includes *generated* members: `$default` methods, `copy`, `copy$default`, `componentN`, property accessors, `DefaultImpls`. | "The bytecode contract." | Equating ABI with the set of functions you typed by hand. |
| **API** | The source/human contract: symbols, KDoc, nullability, threading and error policy, Gradle metadata, resource names, samples. A superset of the ABI in intent, a subset in mechanism. | "What consumers are allowed to rely on." | Treating an undocumented `public` declaration as private because "nobody should call it". |
| **AAR** | Android Archive: a zip whose only mandatory entry is `AndroidManifest.xml`; it may also carry bytecode, resources, consumer keep rules, `lint.jar`, JNI and prefab payloads that a JAR cannot represent. | "A JAR-shaped distribution unit for Android payloads." | Thinking an AAR is just a renamed JAR you can drop on a Java classpath. |
| **Gradle Module Metadata** (`.module`) | A JSON descriptor of a publication's *variants* — each with attributes, capabilities, and its own dependency list — that Maven POMs cannot express. Published by default alongside the POM. | "The file that lets Gradle pick the right target." | Assuming the POM is the full contract; it is not for variant-aware or KMP publishing. |
| **Namespace** (Central) | The verified `groupId` prefix your Sonatype Central Portal account is allowed to publish under, proven by DNS TXT record or GitHub account ownership. | "The reverse-DNS you can prove you own." | Confusing it with the AGP `namespace` DSL, which sets the package of the generated `R`/`BuildConfig`. |
| **Deprecation window** | The number of releases between announcing a replacement and removing the old symbol, during which the old symbol still resolves. | "How long we let you migrate." | Announcing and removing in the same minor. |

---

## 🧩 Design patterns in play

Publishing is where a library's design decisions become permanent, so the patterns below are chosen for what they *commit you to* — not for taxonomy. Tags: ✅ canonical · 🟡 approximate · 🔴 commonly mislabelled.

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| `PaymentClient.create(context, …)` returning a public interface | 🟡 [Simple (static) factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#simple-static-factory) — **not** [Factory Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#factory-method) | Creation is hidden behind a function, but nothing varies creation by subclass, which is what Factory Method requires | **Product:** `PaymentClient` (public interface) · **Concrete product:** `internal class RealPaymentClient` · **Creator:** the top-level/companion `create` function. Consumers depend only on the interface; the implementation is never nameable, so it stays free to change |
| `PaymentRequest.Builder` for Java consumers | ✅ [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) | A mutable accumulator produces an immutable product in a separate `build()` step, allowing new optional fields without new constructors | **Builder:** `PaymentRequest.Builder` (mutable, owns partial state) · **Product:** immutable `PaymentRequest` · **Director:** the caller. The builder depends on the product, never the reverse — which is why adding a setter is binary-safe |
| `publishing { publications { create<MavenPublication> { pom { … } } } }` | 🟡 [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) (configuration-block form) | Nested lambdas with a receiver accumulate configuration, then Gradle materialises the artifact | **Builder:** the `MavenPom`/`MavenPublication` receivers · **Product:** the published module · **Director:** the build script. Approximate: there is no product/builder *hierarchy*, only receivers |
| A `@Deprecated` overload delegating to the new signature | ✅ [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) | The old call shape is converted into the new one so existing callers keep compiling and linking | **Target:** the old signature callers expect · **Adaptee:** the new function · **Adapter:** the deprecated body. Dependency points old → new, never new → old; that direction is what lets the shim be deleted at a major |
| lint `Detector` + `UElementHandler` over UAST | ✅ [Visitor](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#visitor) | Operations are added to a fixed node hierarchy without modifying the nodes; dispatch is by node type | **Element hierarchy:** UAST nodes in the consumer's source · **Visitor:** your `Detector` · **Traversal:** lint's driver, which visits each file once and dispatches only to detectors that registered for that node type |
| `IssueRegistry` found through `META-INF/services` | 🔴 **Not** a GoF pattern — a plugin registry / extension point | Service-provider metadata plus class loading is a deployment mechanism, not an object-structural pattern | **Key:** `META-INF/services/com.android.tools.lint.client.api.IssueRegistry` · **Locator:** lint's loader · **Extension:** your registry. Mislabelling it "Service Locator" overstates it — clients expose no lookup API |
| The committed `api/*.api` dump | 🟡 [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) | An externalised snapshot of internal state, held by a third party, used to detect divergence | **Originator:** the compiled public ABI · **Memento:** the `.api` file · **Caretaker:** git and the checking task. Approximate: a Memento normally *restores* state; this one is only ever compared |
| `checkKotlinAbi` wired into `check` | 🟡 [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) | A fixed lifecycle (`check`) with plugin-contributed steps that run in a defined order | **Template:** the `check` lifecycle task · **Steps:** `test`, `lint`, `checkKotlinAbi`, contributed by plugins. Approximate: expressed as task dependencies rather than overridable methods |
| The KMP root `.module` redirecting to `shared-android` | 🔴 **Not** [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy), despite "redirection" | A Proxy is an object implementing the same interface as its subject; this is constraint-based selection over a variant table at resolution time | **Query:** the consumer's attribute set · **Table:** the root module's variant list · **Result:** a re-targeted coordinate. No object stands in for another, and nothing exists at runtime |
| `@RequiresOptIn` gating an experimental API | 🔴 **Not** a structural pattern at all | It is a compiler diagnostic. No participant exists at runtime; the annotation is erased from behaviour | **Producer:** the annotation declaration · **Enforcer:** the compiler · **Consumer:** `@OptIn` or a module-wide compiler flag |
| `NoAnalytics` as the default `AnalyticsPolicy` | ✅ [Null Object](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#null-object) | A neutral implementation removes null checks from every call site and makes "off" the default without branching | **Abstraction:** `AnalyticsPolicy` · **Null object:** `NoAnalytics` · **Client:** the client implementation, which calls it unconditionally |
| A sealed `ButtonState` | 🔴 **Not** [State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state), despite the name | It is a closed sum type consumed by an exhaustive `when`; GoF State delegates behaviour *to* state objects and swaps them at runtime | **Sum type:** the sealed hierarchy · **Consumer:** the exhaustive `when` in the component. Adding a case is a source break for consumers' `when` — which is the whole reason to keep such hierarchies sealed and rare |
| A theme that supplies tokens through a `CompositionLocal` | 🟡 [Bridge](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#bridge) | Component (abstraction) and token set (implementation) vary independently: re-theming changes no component signature | **Abstraction:** `DsBadge` and every other component · **Implementor:** the theme's colour/spacing/typography token set · **Binding:** the ambient `CompositionLocal`, resolved at composition rather than construction |

---

## 🎤 Senior-level questions

1. **Why does adding a parameter with a default value break binary compatibility in Kotlin, when the equivalent overload in Java would not?**
   - **Answer:** Kotlin emits the full-arity method and, when defaults exist, a synthetic `name$default` method whose descriptor includes bitmasks. Calls that omit defaults use `$default`; calls supplying all arguments use the full method. Adding a parameter changes the new full/default descriptors and, unless a compatibility overload is generated, removes the old descriptor that already-compiled clients invoke (`NoSuchMethodError`). Java's safe comparison is *adding an overload*, which leaves the old method intact. Do the same explicitly, or mark the new parameter with `@IntroducedAt`, stable since Kotlin 2.5, which makes the compiler keep the old signatures. `@JvmOverloads` is not a safe answer: it restores the plain overload the first time, but it does not keep the old `$default` method when you extend a function that already had defaults.

2. **Why did AndroidX define beta — not rc — as the stage that promises production suitability?**
   - **Answer:** Because the two stages answer different questions. AndroidX treats beta as the point where the API surface is finalised and the artifact is considered suitable for production use; rc exists for a verification period on an already-frozen surface. Putting the production promise at beta rather than rc gives consumers a long window to integrate and report problems *while there is still time to react*, instead of discovering issues in a stage that is meant to be change-free. It also creates honest pressure: shipping beta means committing to the API, so teams cannot use "still in beta" as an excuse to keep churning signatures.

3. **Why does Gradle need Module Metadata when the POM has served Maven for two decades?**
   - **Answer:** A POM describes one artifact with one dependency list. It has no vocabulary for "the same library, compiled for a different platform", "API vs runtime classpath", "debug vs release", or "with or without sources". Every one of those is a *variant* with different dependencies and different attributes. The industry's pre-metadata workaround was to encode variants into coordinates (`-jvm`, `-android`) and make humans choose — which fails the moment a build resolves the same library transitively for two different consumers. `.module` moves the decision from the human to the resolution engine, which is why KMP, `api`/`implementation` separation, and AGP's build-type-aware resolution all depend on it.

4. **🔬 A consumer upgraded from 1.4.0 to 1.4.1, a patch, and a third-party SDK in their app crashes with `NoSuchMethodError: com.example.Money.copy$default`. Diagnose it.**
   - **Answer:** Someone added, removed or reordered a parameter in a public `data class`'s primary constructor. `data class` generates `copy`, `copy$default` and `componentN` functions whose descriptors are derived from the constructor, so a constructor change silently rewrites several ABI entries at once. It compiles, tests pass (they are recompiled), and the app's own code is fine too. Only code that was compiled against 1.4.0 fails, which here is the SDK. The fixes, in order: publish 1.4.2, which has the old constructor, `copy` and `copy$default` back *beside* the new ones, so that programs built against 1.4.1 keep working too (exercise 2 shows how); add later fields as a non-constructor property or a new overload; and stop using `data class` in the public API — publish a regular class with an interface or explicit accessors so the generated surface is yours to control. Then add an ABI check to CI so that the next one fails in the pull request.

5. **🔬 After adding your SDK, a consumer's build fails with `Duplicate class org.bouncycastle.jce.provider.BouncyCastleProvider found in modules jetified-bcprov-jdk15on-1.68 and jetified-bcprov-jdk18on-1.78`. Walk through the diagnosis.**
   - **Answer:** Two different coordinates ship the same fully-qualified classes, so no version-conflict resolution can help — Gradle sees unrelated modules. Run `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` and search for both names to find who pulls each. If both paths lead through *your* library, that is your bug: pick one and align. If yours pulls one and another SDK pulls the other, the consumer resolves it by excluding the older coordinate from whichever dependency is more tolerant, or with a dependency substitution that replaces the old name by the new one. A version constraint does not help, because the names differ. The wrong answer is for you to shade/relocate BouncyCastle into your AAR: it duplicates the code in every consumer's DEX, breaks security-provider registration that resolves by class name, and hides the dependency from their CVE scanners. The right long-term answer is to expose the provider as a `compileOnly` integration point or to depend on the coordinate the ecosystem has standardised on.

6. **🔬 Your SDK works in the consumer's debug build and crashes with `ClassNotFoundException` on a reflectively loaded class in release. What did you ship wrong?**
   - **Answer:** You did not ship `consumerProguardFiles`. Debug builds are not minified, so reflection targets survive; release builds run R8, which cannot see reflective references and removes the class as unreachable. The rule is that keep rules for *your* internals are *your* responsibility, packaged as `proguard.txt` inside the AAR so they apply automatically. Verify by unzipping the AAR and checking `proguard.txt` exists and contains the right keeps, then reproduce with a minified consumer fixture in your own CI — the absence of that fixture is the deeper defect. Keep the rules narrow: a broad `-keep class com.example.**` disables optimisation for your whole package in every consumer's app.

7. **🔬 Your first KMP release published cleanly from a Linux runner. Android and JVM consumers are fine; the iOS team reports "no matching variant". What happened?**
   - **Answer:** Do not blame the Linux machine at once: Kotlin can publish Apple targets that contain only Kotlin code from Linux or Windows. First check that `iosArm64()`/`iosSimulatorArm64()` were declared, that their publications ran, and that the root `.module` contains `available-at` entries for `shared-iosarm64` and `shared-iossimulatorarm64`. If the module uses Apple cinterop or framework/CocoaPods tasks, those steps require macOS and may have been skipped or failed. Publish a new version with the missing target modules, assert the root metadata before release, and run Apple linking/tests on a Mac.

8. **Your library exposes `const val SDK_VERSION = "1.4.0"`. A consumer upgraded to 1.5.0 and their crash reports still say 1.4.0. Why, and what should you have published?**
   - **Answer:** `const val` is inlined into the *consumer's* bytecode at their compile time. Their code contains the literal `"1.4.0"` and will until they recompile — and even then only if they recompile the module that references it. `const` is therefore a permanent, unfixable commitment for anything that can change. Publish a `val` (a property with a getter, read at runtime) or a function. Reserve `const` for values that are genuinely immutable forever, and prefer not to use it at all in a public API.

9. **The ABI check was green, you shipped a minor version, and consumers reported broken behaviour. What class of change was it, and what would have caught it?**
   - **Answer:** A behavioural break: same signatures, different semantics. The usual instances are changing which dispatcher a suspend function runs on, changing a returned collection from mutable to immutable, changing a `Flow` from hot to cold or from replaying to not replaying, changing an exception type, changing default parameter *values*, or tightening validation on an input that used to be accepted. ABI tooling is structurally blind to all of it. The gates that catch it are contract tests asserting the documented behaviour (including dispatcher, ordering, and exception type), a sample app built against the new version in CI, and — for anything visual — a screenshot matrix. Prevention is documentation: if the dispatcher is not written down, you cannot claim you did not change it.

10. **You published 1.4.0 to Maven Central twenty minutes ago and discovered the AAR is missing its `consumerProguardFiles`. What are your options?**
    - **Answer:** Published Central coordinates are immutable and cannot be replaced. Publish 1.4.1 immediately, mark 1.4.0 as broken in your changelog/release notes, and steer consumers forward; you cannot edit the already-published POM or AAR into a relocation. The preventable point was `VALIDATED`: for a user-managed deployment, inspect/test the validated bundle before publishing. `publishToMavenCentral` uploads that manual deployment; `publishAndReleaseToMavenCentral` requests automatic publication and, unless configured for `PUBLISHED`, waits only through validation.

11. **Your public API is suspend-based and a large Java consumer needs it. What do you actually publish?**
    - **Answer:** Java cannot call a suspend function meaningfully — it compiles to a method taking a `Continuation` and returning `Object`/`COROUTINE_SUSPENDED`. Publish a Kotlin-first suspend API *and* a separate Java-facing surface: methods returning `ListenableFuture` (or `CompletableFuture` if your `minSdk` allows) plus callback overloads that take an `Executor` so the consumer controls the callback thread. Keep the Java surface a thin adapter over the suspend implementation so there is one behaviour, not two. For `Flow`, expose a subscription object with an explicit `cancel()`. Do not solve it with `@JvmStatic`/`@JvmOverloads` alone — those help with shape, not with the coroutine calling convention.

12. **Why is `lintPublish` the right wiring for a library's checks, and what happens to a consumer on a much older AGP?**
    - **Answer:** `lintChecks` applies a check to the declaring module's analysis only; `lintPublish` packages it into the AAR as `lint.jar` so it runs in consumers' builds. Register the `IssueRegistry` through `META-INF/services` (the legacy `Lint-Registry-v2` attribute is still accepted). `api = CURRENT_API` records the compile-time lint API, and `minApi` defaults to that value; lower it only after testing older lint versions. Incompatible consumers can reject the registry and report its `Vendor` details. `lint-api` remains `compileOnly` because the consumer's lint supplies the runtime.

13. **How should a library treat its `minSdk`, given that raising it breaks nobody's compilation?**
    - **Answer:** Raising `minSdk` is a breaking change even though no signature moves: a consumer with a lower `minSdk` can no longer build against you at all, and their alternatives are to fork, pin, or drop users. Treat it as major-only, announce it at least one minor in advance in the changelog, and justify it with something concrete (an API you need, a support burden you are shedding) rather than fashion. The counterweight is honest: supporting an old floor costs you compatibility shims in every feature, so state a policy — for example, "we follow the Play `targetSdk` floor for `compileSdk` and raise `minSdk` only at majors" — and hold to it, because unpredictability is more expensive to consumers than any particular floor.

---

## ✅ Best practices checklist

- 🔴 **Run an ABI check in CI on every pull request.** `checkKotlinAbi` from the Kotlin plugin, or `apiCheck` in a library that already uses the older validator, with the `.api` file committed and reviewed like source.
- 🔴 **Turn on `explicitApi()`** so every public declaration has an explicit visibility and return type, and default everything else to `internal`.
- 🔴 **Keep `data class` out of a published API.** `copy`, `copy$default` and `componentN` become permanent ABI derived from the constructor.
- 🔴 **Never expose `const val`** for anything that can change; it is inlined into consumers' bytecode forever.
- 🔴 **Ship `consumerProguardFiles`** with narrow keep rules, and prove them with a minified consumer fixture in CI.
- 🔴 **Never retain an `Activity` `Context`.** Take `Context` and call `applicationContext` yourself; add a lint check if the parameter is easy to get wrong.
- 🔴 **Find out whether your artifact counts as commercial** before you plan a release on Maven Central.
- 🔴 **Publish the root module for KMP** and assert its `.module` lists every expected target. Pure Apple KLibs can cross-publish; run Apple cinterop/link/test on macOS.
- 🔴 **Sign every publication** (`signAllPublications()` with the helper plugin, or the raw signing equivalent) using an armored in-memory CI key — never a keyring file in the repository.
- 🔴 **Fill in the full POM** — `name`, `description`, `url`, `licenses`, `developers`, `scm` — plus sources and javadoc jars; Central rejects deployments without them.
- 🔴 **Never attempt to re-publish a released version.** Validate before publishing; fix forward with a new version.
- 🔴 **Deprecate before you remove**, with `ReplaceWith` that actually compiles, and escalate `WARNING → ERROR → HIDDEN` across releases rather than in one.
- 🔴 **Document the dispatcher, the threading, the exception types and the cancellation behaviour** of every suspend or `Flow` API; undocumented behaviour is behaviour you will change by accident.
- 🟠 **Write the README's five-line usage example before the implementation.** If it reads badly, redesign the API while it is still free.
- 🟠 **Prefer an interface plus a factory function over an `open class`** unless you have decided that subclassing is part of the contract and are prepared to keep every protected member forever.
- 🟠 **Use default arguments for parameters that exist from the first release.** Add later ones with an explicit old overload, `@IntroducedAt` or a builder. Offer a builder if Java code calls you, and add `@JvmOverloads` only where the parameter list is stable.
- 🟠 **Keep `api` dependencies to the ones that genuinely appear in public signatures**; everything else is `implementation`, and optional integrations are `compileOnly`.
- 🟠 **Keep a hand-written `CHANGELOG.md` with an explicit "Behaviour changes" section**; generated release notes are commit subjects, not a changelog.
- 🟠 **Build a sample app in CI against the release variant**, minified, so the documented usage is verified rather than asserted.
- 🟠 **Publish `-SNAPSHOT` and consume it from a real app before tagging**, and use `includeBuild` for the fast local iteration loop rather than `mavenLocal()` round-trips.
- 🟠 **Treat a `minSdk` raise, a token rename and a `Flow` hot/cold change as breaking**, even though no tool will tell you they are.
- 🟠 **Ship lint checks with `lintPublish` at `WARNING` first**, escalating to `ERROR` only once false positives are known to be near zero.
- 🟠 **For anything that renders, gate releases on a screenshot matrix** covering at minimum default, dark, RTL and large-font, with a pinned rendering environment.
- 🟠 **Write down the support model** — compatibility promise, deprecation window, security-fix policy, supported AGP/Kotlin range — where consumers will read it.
- 🟠 **Default telemetry to off**, make it opt-in and inspectable, and document it; an SDK's data collection becomes the consumer's regulatory exposure.
- 🟠 **Budget your transitive dependencies deliberately** and record rejected additions; every one lands in every consumer's APK and every consumer's CVE report.

---

## Where you are now

You can take a class that is worth sharing, reduce it to what others should use, and record that surface in a file that a tool compares on every change. You can describe it, sign it, try it from a separate project, and release it. You know why an update that compiles can still crash an app, how to see that before it ships, and how to repair it afterwards. For Android you also know what an AAR brings into someone else's build and how to keep it from doing harm.

Libraries are one kind of change that is hard to take back. The next chapter is about making such decisions well in general: how to turn a vague request into a design that others can check, and how to release it so that a mistake stays small.

---

**Previous:** [← 23 · Authentication & Identity](23-authentication-and-identity.md) · **Index:** [README](README.md) · **Next:** [25 · Best Practices & Design Process →](25-best-practices-and-design-process.md)
