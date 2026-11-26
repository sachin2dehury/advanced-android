# 16 · Gradle, Build, R8 & App Delivery

> Every Android engineer edits build files; very few can explain why a task re-ran. This chapter is about the machinery underneath: which phase your code runs in, how Gradle decides work can be skipped, how a cache key is actually derived, how to package build policy as software, and how R8 and App Bundles turn your module graph into bytes on a user's device.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) · [Precise definitions](#precise-definitions) · [Execution model](#gradles-execution-model) · [Tasks, inputs & outputs](#tasks-inputs--outputs) · [The build cache](#the-build-cache) · [The configuration cache](#the-configuration-cache) · [Every other cache](#every-other-cache-in-an-android-build) · [Writing plugins](#writing-gradle-plugins) · [Version catalogs](#version-catalogs) · [Dependency management](#dependency-management) · [KAPT vs KSP](#kapt-vs-ksp) · [Build variants](#build-variants) · [R8](#r8-shrink-optimise-obfuscate-dex) · [Resource shrinking](#resource-shrinking--non-transitive-r-classes) · [Signing](#signing--play-app-signing) · [App Bundles](#app-bundles--split-delivery) · [Lint, ktlint & static analysis](#lint-ktlint--static-analysis) · [CI/CD](#cicd) · [Build-speed playbook](#a-build-speed-playbook) · [Patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Think of an Android build pipeline as an **automated commercial bakery**:
> - **Gradle's 3 Phases (`Initialisation → Configuration → Execution`)** work like opening the bakery: first you check which kitchen stations exist today (`settings.gradle.kts` — **Initialisation**), then the head chef writes out the recipe cards and ingredient lists on the whiteboard without turning on a single oven (`build.gradle.kts` — **Configuration**), and finally the cooks bake only the specific pastries ordered on today's ticket (**Execution**).
> - **`UP-TO-DATE` vs `FROM-CACHE`** is the difference between looking at your counter and seeing the exact cake you already baked 5 minutes ago (`UP-TO-DATE`, local skip) versus calling the central commissary warehouse with a barcode of your exact flour, sugar, and recipe version and having a pre-baked cake delivered in a box (`FROM-CACHE`, local or remote build cache).
> - **R8 (Shrink, Optimise, Obfuscate, Dex)** is the **flat-pack shipping department**: it starts from the furniture pieces listed on the customer's order (`AndroidManifest.xml` + `-keep` rules, logged in `seeds.txt`), tosses every unused screw and bracket into the scrap bin (`usage.txt`), replaces long part names with 1-letter labels (`mapping.txt`), and vacuum-packs the result into `.dex` files.
> - **App Bundles (`.aab`) & Play App Signing** act like **custom regional fulfilment**: instead of shipping every customer a giant box containing instruction manuals in 80 languages and adapters for 4 screen densities (universal `.apk`), you send Google Play one master blueprint (`.aab`) signed with your warehouse dispatch stamp (**upload key**), and Google slices and seals custom per-device boxes signed with the permanent storefront seal (**app signing key**).

If you are diagnosing a build or release problem for the first time, orient yourself with this 5-row compass:

| Question you are asking | Where the answer lives | The one rule to remember |
|---|---|---|
| **"Why did my code run during `./gradlew help`?"** | [Gradle's execution model](#gradles-execution-model) & [Configuration cache](#the-configuration-cache) | Anything outside `@TaskAction` / `doFirst` / `doLast` runs at **configuration time** on every build unless the configuration cache skips it. |
| **"Why did Gradle re-compile a module I didn't touch?"** | [Tasks, inputs & outputs](#tasks-inputs--outputs) & [Dependency management](#dependency-management) | An `api` dependency leaks its public ABI to consumers; use `implementation` so internal changes stay behind the module boundary. |
| **"Why did CI ignore the build cache?"** | [The build cache](#the-build-cache) | Every `@InputFiles` property on a cacheable task needs path normalisation (`@PathSensitive(PathSensitivity.RELATIVE)` or `@Classpath`) so absolute checkout paths don't poison the key. |
| **"Why does `release` crash with `ClassNotFoundException` or `NoSuchMethodException` when `debug` works?"** | [R8: shrink, optimise, obfuscate, dex](#r8-shrink-optimise-obfuscate-dex) | Code reached via reflection or JNI has no static call edge; inspect `usage.txt` + `seeds.txt` and add a narrow `-keepclassmembers` rule. |
| **"Why do Google Maps / Firebase Auth / App Links fail only on Play Store builds?"** | [Signing & Play App Signing](#signing--play-app-signing) | You sign the `.aab` with your **upload key**, but devices install splits re-signed with Google's **app signing key** — register the Play Console SHA-256 fingerprint. |

---

## Precise definitions

Build vocabulary is routinely used loosely, and every loose usage hides a real distinction that changes what you should do next.

| Term | Precise definition | The distinction that matters |
|---|---|---|
| **Configuration time** | While Gradle evaluates `settings.gradle.kts` and every project's build script, applies plugins, and *registers* tasks | Code here runs on **every** invocation of a configured project — including `./gradlew help` — unless the configuration cache reuses a previous run |
| **Execution time** | While Gradle runs the `@TaskAction`/`doFirst`/`doLast` bodies of tasks selected into the graph | Only selected tasks run. Reaching back to `Task.project` from here is a configuration-cache violation |
| **Task registration** | `tasks.register(...)` — records a name, type and configuration lambda, returns a `TaskProvider` | The task object is **not** created; the lambda has not run |
| **Task realisation** | Gradle instantiates the task and runs its configuration lambda, because it entered the graph or someone called `.get()` | `tasks.create(...)` realises immediately; this is what makes large builds configure slowly |
| **Incremental build** | A build in which Gradle re-executes only tasks whose implementation, declared inputs, or outputs require work | A property of the *build*. Says nothing about whether an individual task processed only changed files |
| **Incremental task** | A task that receives `InputChanges` and processes only added/modified/removed files | A property of the *task implementation*. Requires `@Incremental` on an input |
| **`UP-TO-DATE`** | Local skip: this machine's execution history for this task matches the current input/output snapshots | Never consults the build cache; never travels between machines |
| **`FROM-CACHE`** | The task's outputs were unpacked from the local or remote build cache using a computed cache key | Requires the task type or instance to opt into caching, plus deterministic, relocatable outputs |
| **Configuration-cache reuse** | Gradle skipped the whole configuration phase and deserialised a previously stored task graph | Orthogonal to task-output reuse: you can get one without the other |
| **Relocatable output** | Task output bytes and cache key are independent of the checkout directory | The single precondition for a remote cache to help CI agents |
| **ABI change** | A change to a module's *public* compiled surface: signatures, supertypes, public constants, annotations | Invalidates affected downstream compilation snapshots; compilers may still avoid recompiling unaffected source files |
| **Non-ABI change** | A change confined to method bodies / `private` / `internal` members not exposed through public inline code | Kotlin's compile avoidance lets downstream modules skip recompiling |
| **`api` vs `implementation`** | Both are on the declaring module's compile/runtime classpaths; `api` additionally exposes the dependency on consumers' compile classpaths | Every unnecessary `api` widens the potential ABI-invalidation blast radius |
| **Shrinking / optimising / obfuscating / dexing** | Removing unreachable members / rewriting reachable ones / renaming survivors / emitting DEX | Four distinct R8 phases; a keep rule can block some and not others |
| **APK vs AAB vs split APK** | Installable package / publishing format uploaded to Play / one of the per-device packages generated *from* an AAB | You never install an AAB; you install a set of splits derived from it |
| **Upload key vs app signing key** | The key you sign your upload with / the key Play uses to sign what devices actually install | Losing the upload key is recoverable; losing app-signing identity without Play App Signing is not |
| **Isolating vs aggregating processor** | An output depends only on its explicitly associated source file(s) / an output can depend on the wider source set | Aggregating processors invalidate broadly and cap KSP's incrementality |

---

## Gradle's execution model

**In one line for the interview:** a Gradle invocation is three ordered phases — **Initialisation** discovers the build, **Configuration** builds a model of all possible work, **Execution** runs a selected sub-graph — and nearly every "why is my build slow / why did that run" question resolves to naming the phase.

### 1 · In one line
Gradle never "runs your build script top to bottom"; it evaluates settings, then evaluates build scripts to *register* work, then executes only the DAG needed for the tasks you asked for.

### 2 · The problem it solves
Ant-style builds were procedural: the script *was* the build. That made three things impossible at Android's scale. You could not ask "what would this build do?" without doing it. You could not parallelise, because ordering was implicit in statement order. And you could not skip work, because there was no declarative record of what produced what. A 300-module Android repo with 4 variants has tens of thousands of task instances; running a script that creates all of them procedurally before deciding what you need is exactly the anti-pattern Gradle's phase split exists to prevent.

### 3 · Why it was designed this way
The trade-off is **model-building cost in exchange for work avoidance**. Gradle pays an up-front configuration phase to obtain a complete, declarative object model of tasks, their inputs, and their edges. Once that model exists, Gradle can compute a minimal DAG, execute independent nodes in parallel, and prove that a node can be skipped. The design bets that configuration is cheap and repeatable; when build authors break that bet by doing real work at configuration time, the model becomes the bottleneck — which is why the configuration cache was later added to amortise even that.

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
  A["Initialisation<br/>settings.gradle.kts<br/>pluginManagement · includeBuild · include"] --> B["Configuration<br/>build.gradle.kts + Plugin.apply<br/>extensions, configurations, tasks.register"]
  B --> C["Task graph (DAG)<br/>selected from requested tasks"]
  C --> D["Execution<br/>@TaskAction / doFirst / doLast"]
  B -. configuration cache hit .-> C
  D -. UP-TO-DATE or FROM-CACHE .-> E[Outputs]
```

**Initialisation.** After the wrapper script has selected/downloaded the declared Gradle distribution, Gradle connects to (or forks) a compatible daemon, then evaluates `settings.gradle.kts` against a `Settings` object. `pluginManagement { repositories }` fixes where plugin markers are resolved from; `includeBuild("build-logic")` makes a composite build's plugins available; `dependencyResolutionManagement` fixes repository policy and imports version catalogs; each `include(":feature:search")` creates a `ProjectDescriptor`. No `Project` has been configured yet.

**Configuration.** Gradle instantiates `Project` objects and evaluates each build script. `plugins { }` resolves and applies plugins, so `Plugin<Project>.apply` bodies run here. AGP creates the `android { }` extension and its variant model. Everything a build script does outside a `doLast` runs here — including your `File("...").readText()` and your `git rev-parse`. Lifecycle hooks (`gradle.projectsEvaluated`, `project.afterEvaluate`) are the tail of this phase; they exist for plugins that must react to user DSL, and they are a smell when used to sequence ordinary work.

> 🌍 **Real-world analogy:** Think of **Initialisation** as taking attendance of which rooms exist in a building, **Configuration** as wiring the light switches and drawing the blueprint of which switch controls which bulb, and **Execution** as flipping only the switches needed to light the hallway you are walking down. If you run a power drill while drawing the blueprint (running I/O or `git rev-parse` in `build.gradle.kts`), you pay for that noise even when someone only asked to read the building directory (`./gradlew help`).

**Execution.** Gradle resolves the requested task paths, walks the dependency edges to build the DAG, then executes it with a worker pool. Before each node it performs the up-to-date check and, if applicable, a build-cache lookup.

The **daemon** is what makes this affordable. It is a long-lived JVM that retains JIT-compiled code, the VFS (file-system state watched via `org.gradle.vfs.watch`), compiled build-script classes, and resolved dependency metadata. A cold daemon costs seconds; a warm one costs milliseconds. It is also why `./gradlew --stop` is the correct response after a JDK/AGP/Kotlin upgrade or when a stale daemon holds file locks on Windows.

**Step-by-step dry run — tracing `./gradlew :app:assembleDebug` across the 3 phases:**

| Step & Phase | Active Object / Scope | What Gradle executes | State transition / Artifact produced |
|---|---|---|---|
| **1 · Wrapper & Daemon** | `gradlew` → `GradleDaemon` | Reads `gradle-wrapper.properties`, connects to a warm JVM daemon matching distribution + JVM args, and queries the Virtual File System (VFS). | Daemon process ready; in-memory VFS snapshot loaded. |
| **2 · Initialisation** | `Settings` (`settings.gradle.kts`) | Evaluates `pluginManagement`, builds included composite builds (`includeBuild("build-logic")`), parses `libs.versions.toml`, and registers `ProjectDescriptor`s for `:app`, `:core:network`, etc. | `Settings` model finalized; project hierarchy known; **0 build scripts evaluated**. |
| **3 · Configuration (Cache Miss)** | `Project` (`build.gradle.kts` per module) | Instantiates `Project` instances, applies convention & AGP plugins, runs variant callbacks (`beforeVariants` / `onVariants`), and records lazy `TaskProvider` registrations (`tasks.register`). | Full project & task registration model in memory; configuration cache serialises the resulting task graph for `:app:assembleDebug`. |
| **4 · Graph Resolution** | `TaskExecutionGraph` | Resolves `:app:assembleDebug`, traces `@InputFiles` / `Provider` edges backwards (`mergeDebugResources`, `compileDebugKotlin`, `:core:network:compileDebugKotlin`), and realises **only** tasks in that subgraph. | Directed Acyclic Graph (DAG) of realised tasks frozen; unrelated tasks (e.g., `lintRelease`, `testDebugUnitTest`) remain unrealised. |
| **5 · Execution** | Worker Pool (`@TaskAction`) | Walks the DAG topological order in parallel. For each node: snapshots inputs → checks local history (`UP-TO-DATE`) → queries local/remote cache (`FROM-CACHE`) → otherwise invokes `@TaskAction`. | `app-debug.apk` written to `app/build/outputs/apk/debug/`; execution history updated. |

**Graph edges — three different relationships:**

| API | Creates a dependency edge? | Forces the other task to run? | Runs on failure? | Correct use |
|---|---|---|---|---|
| `dependsOn` / implicit via `Provider` wiring | ✅ yes | ✅ yes | n/a | Real producer → consumer |
| `mustRunAfter` | ❌ no | ❌ no | n/a | Ordering *if both are already in the graph* |
| `shouldRunAfter` | ❌ no | ❌ no | n/a | Soft ordering; Gradle may ignore it to break a cycle |
| `finalizedBy` | 🟡 adds the finaliser to the graph | ✅ the finaliser runs | ✅ **yes, even if the finalised task failed** | Reporting, teardown, log collection |

🟢 **Prefer implicit wiring over `dependsOn`.** If task B's `@InputFiles` is set from task A's output `Provider`, Gradle infers the edge, and it stays correct when someone reconfigures A.

### 5 · Example

```kotlin
// settings.gradle.kts
println("[1] settings — initialisation")
pluginManagement { includeBuild("build-logic") }
include(":app")

// app/build.gradle.kts
println("[2] build script body — configuration, on every configured build")

val printPhases = tasks.register("printPhases") {
    println("[3] task configuration lambda — only when the task is realised")
    doFirst { println("[4] doFirst — execution") }
    doLast { println("[5] doLast — execution") }
}

val cleanup = tasks.register("cleanup") {
    doLast { println("[7] cleanup — execution, even after failure") }
}

tasks.register("dependent") {
    dependsOn(printPhases)          // real edge: printPhases will run
    mustRunAfter("check")           // ordering only: does NOT pull `check` into the graph
    finalizedBy(cleanup)            // cleanup is added and runs afterwards, even on failure
    doLast { println("[6] dependent — execution") }
}
```

| Command | What prints | Why |
|---|---|---|
| `./gradlew help` | `[1] [2]` | Configuration runs; no registered task is realised |
| `./gradlew printPhases` | `[1] [2] [3] [4] [5]` | Task selected → realised → executed |
| `./gradlew printPhases --dry-run` | `[1] [2] [3]` | Graph is built and printed; **no actions run** |
| `./gradlew printPhases` (2nd run, configuration cache reused) | `[4] [5]` | Configuration was skipped, so neither the script body nor the task-configuration lambda runs |
| `./gradlew tasks --all` | `[1] [2] [3]` | Listing tasks realises them |

> The fourth row is the whole point: `println` at configuration time is not "harmless logging", it is proof that arbitrary code runs before Gradle can skip anything.

### 6 · ⚠️ Caveats & gotchas
- Configuration runs for **every project in the build**, not just the one you targeted, unless configuration-on-demand or Isolated Projects is in play.
- `mustRunAfter("integrationTest")` silently does nothing when `integrationTest` is not in the graph — a classic "my ordering rule doesn't work" bug.
- `finalizedBy` runs the finaliser even when the finalised task fails, so a finaliser that assumes success will fail confusingly.
- `--dry-run` shows graph *membership*, not `UP-TO-DATE`/`FROM-CACHE` outcomes.
- `afterEvaluate { }` inside a plugin makes ordering depend on plugin application order; prefer `pluginManager.withPlugin { }` and lazy providers.
- Killing a build with Ctrl-C leaves the daemon alive; a daemon that has OOM'd once will keep GC-thrashing until stopped.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "The build script is a script — it runs when the task runs" | The body runs at configuration; only `doFirst`/`doLast`/`@TaskAction` run at execution |
| "`--no-daemon` is faster/safer on CI" | The daemon amortises JVM start, JIT and VFS state. On reused runners it usually wins. Measure before disabling |
| "`dependsOn` and `mustRunAfter` are two ways to order tasks" | Only `dependsOn` creates an edge. `mustRunAfter` constrains order between tasks that are *already* both scheduled |
| "Gradle runs tasks in the order I wrote them" | Gradle runs a DAG, in parallel where edges allow. Declaration order is irrelevant |
| "`clean` fixes weird builds" | It can hide an undeclared-input/output defect by deleting outputs. It removes local output reuse, while build/dependency/configuration caches survive |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Declarative DAG enables parallelism, work avoidance and `--dry-run` introspection | Configuration cost is paid before any useful work; a slow plugin taxes every invocation |
| The daemon amortises JVM startup and JIT to near-zero on warm runs | Daemons hold hundreds of MB to several GB of heap and need explicit resets after toolchain upgrades |
| Phase separation makes the configuration cache possible at all | Requires build authors to keep configuration side-effect-free — a discipline nothing enforces by default |
| Lifecycle hooks let plugins compose without knowing each other | `afterEvaluate` chains create order-dependent, hard-to-debug models |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Register work as a task with declared inputs/outputs | Running `exec`/file I/O in the build-script body |
| Wire task-to-task via output `Provider`s | `dependsOn("someTaskName")` string coupling |
| `pluginManager.withPlugin("com.android.application") { }` | `afterEvaluate { if (plugins.hasPlugin(...)) }` |
| `finalizedBy` for report/teardown steps | Smuggling required work into a finaliser |
| `./gradlew --stop` after a toolchain bump | Deleting `~/.gradle` and re-downloading everything |

### 10 · 🔍 How to observe it
- `./gradlew help --scan` — a build scan's *Performance* tab splits startup / configuration / execution wall-clock, and the *Configuration* tab attributes time per project and per plugin.
- `./gradlew :app:assembleDebug --dry-run` — prints the selected graph without running it.
- `./gradlew :app:assembleDebug --profile` — writes an HTML report under `build/reports/profile/`.
- `./gradlew --status` lists live daemons, their PIDs and states; daemon logs live under `~/.gradle/daemon/<version>/`.
- Android Studio's **Build Analyzer** attributes configuration time to specific plugins.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/build_lifecycle.html>
- <https://docs.gradle.org/current/userguide/more_about_tasks.html>
- <https://docs.gradle.org/current/userguide/gradle_daemon.html>
- <https://docs.gradle.org/current/userguide/performance.html>
- <https://developer.android.com/build/gradle-build-overview>
- <https://developer.android.com/studio/build/build-analyzer>

---

## Tasks, inputs & outputs

**In one line for the interview:** a task is skippable only to the extent that it is honest — Gradle can avoid work exactly when the task declares every input it reads and every output it writes.

### 1 · In one line
Annotations turn a task into a pure-ish function `f(inputs) → outputs`, and everything Gradle does to make builds fast is a consequence of being able to fingerprint that function's arguments.

### 2 · The problem it solves
Hand-written build logic re-runs constantly. A code generator that reads a directory nobody declared will silently produce stale output after a cache hit; a task that writes a timestamp will never be up to date; a plugin that eagerly creates a task per variant per module makes IDE sync take a minute. Before the typed property model, plugin authors had `File` fields and `project.` calls, which meant Gradle could not tell what mattered — so it either re-ran everything or reused wrong results.

### 3 · Why it was designed this way
Two constraints forced the design. First, **snapshotting must be cheap**: Gradle hashes file content and normalised paths rather than diffing, so the cost is proportional to input size, not history. Second, **values must be declarable before they exist**: a task's output directory depends on a variant AGP has not created yet. `Provider<T>`/`Property<T>` solve this by carrying both a lazily computed value *and* its producer task, so wiring a provider also wires the graph edge. Configuration avoidance (`register`) then falls out for free: if nothing forces the value, nothing needs the task object.

### 4 · 🏗️ How it works internally

**The annotation vocabulary.** Every property on a task must be classified, or Gradle fails validation.

| Annotation | Fingerprinted as | Typical Android use |
|---|---|---|
| `@Input` | Serialised scalar value | `minSdk`, package name, feature flags, format version |
| `@InputFile` / `@InputFiles` / `@InputDirectory` | Content hash + normalised path per file | Sources, Room schemas, proto/JSON specs |
| `@Classpath` | Content hash, order-sensitive, ignoring irrelevant jar metadata | Compiler/processor classpaths |
| `@CompileClasspath` | ABI-only hash of classes | Compile classpaths where method bodies are irrelevant |
| `@PathSensitive(RELATIVE / NAME_ONLY / NONE / ABSOLUTE)` | Chooses which part of the path enters the fingerprint | `RELATIVE` is the default choice for relocatability |
| `@Nested` | Recursively fingerprints the annotated object's own properties | Grouped options objects / extension snapshots |
| `@OutputFile` / `@OutputDirectory` / `@OutputFiles` | Location recorded; contents verified for staleness | Generated sources, reports, merged artifacts |
| `@Internal` | Ignored entirely | Injected services, derived helpers |
| `@Optional` | Property may be absent | Optional signing config, optional mapping file |
| `@SkipWhenEmpty` | Task is `NO-SOURCE` when the input set is empty | Codegen with no specs present |
| `@Incremental` | Enables `InputChanges` for that input | Per-file processors |

**The up-to-date algorithm, step by step.** Before executing task `T`:

1. Compute the **implementation hash**: the task class name plus the hash of the classloader/classpath that defines it, and the same for each `doFirst`/`doLast` action. A change to your convention plugin jar changes this.
2. Enumerate input properties. Scalars are serialised to a stable form and hashed.
3. For each file input, walk the `FileCollection`, hash each file's **content**, and combine it with the **normalised path** chosen by `@PathSensitive`. Gradle combines those entries according to the property's semantics: ordinary `@InputFiles` ignores collection order; classpaths are order-sensitive.
4. `@Classpath` applies classpath normalisation: jar entry ordering and timestamps are ignored, so a rebuilt-but-identical jar does not invalidate consumers. `@CompileClasspath` goes further and hashes only the ABI.
5. Record the output property names and the current state of the output locations.
6. Load the previous execution result for this task from the project's `.gradle` execution-history store.
7. Compare. If the implementation, every input fingerprint, **and** the output snapshots all match, mark `UP-TO-DATE` and skip.
8. If they do not match and the task type or instance opted into caching, compute the build cache key and try the caches (next section).
9. Otherwise execute, then persist the new snapshots.

Step 7 explains a surprise that catches everyone: **editing a generated output by hand re-runs the task**, because outputs are snapshotted too.

**Incremental tasks.** `InputChanges` is a delta over one `@Incremental` input, not over the whole task. Gradle can only supply a delta when it has valid compatible history; on a first run, after an implementation/Gradle-version change, or when a non-incremental input or output changed, `isIncremental` is `false` and the task must rebuild everything.

**Lazy configuration.** `tasks.register` stores `(name, type, configAction)` and returns a `TaskProvider`. The action runs only when something realises the task. `tasks.create` constructs and configures immediately — in a 300-module build applying a plugin that uses `create` for every variant, that is tens of thousands of objects built during every sync.

> 🔴 **Do not reverse these:** `tasks.register` is **lazy** (configuration avoidance); `tasks.create` is **eager**. The same distinction exists for `configurations.register` vs `create` and `objects`-backed properties vs plain fields.

### 5 · Example

```kotlin
// build-logic/convention/src/main/kotlin/com/example/build/GenerateFeatureFlagsTask.kt
@CacheableTask
abstract class GenerateFeatureFlagsTask : DefaultTask() {

    // Content + path relative to the declared root ⇒ relocatable across checkout dirs.
    @get:InputFiles
    @get:PathSensitive(PathSensitivity.RELATIVE)
    @get:SkipWhenEmpty
    abstract val flagSpecs: ConfigurableFileCollection

    @get:Input
    abstract val packageName: Property<String>

    @get:Nested
    abstract val options: FlagCodegenOptions

    @get:OutputDirectory
    abstract val outputDir: DirectoryProperty

    @TaskAction
    fun generate() {
        val dir = outputDir.get().asFile
        dir.deleteRecursively()          // stale-output handling: no leftovers from removed specs
        dir.mkdirs()

        // Sorting is not cosmetic: HashSet iteration order would make the bytes non-deterministic,
        // which destroys build-cache hits even when the inputs are identical.
        val flags = flagSpecs.files
            .sortedBy { it.invariantSeparatorsPath }
            .flatMap { parseFlags(it) }
            .sortedBy { it.name }

        dir.resolve("FeatureFlags.kt").writeText(render(packageName.get(), flags, options))
        // Note what is NOT here: no System.currentTimeMillis(), no absolute paths, no env vars.
    }
}

abstract class FlagCodegenOptions {
    @get:Input abstract val generateDebugOverrides: Property<Boolean>
    @get:Input abstract val defaultValue: Property<Boolean>
}
```

```kotlin
// Inside Plugin<Project>.apply, with(target): registration is lazy, and wiring
// the provider creates the graph edge.
val generateFlags = tasks.register<GenerateFeatureFlagsTask>("generateFeatureFlags") {
    flagSpecs.from(layout.projectDirectory.dir("src/main/flags"))
    packageName.set("com.example.flags")
    options.generateDebugOverrides.set(true)
    options.defaultValue.set(false)
    outputDir.set(layout.buildDirectory.dir("generated/flags"))
}

extensions.configure<ApplicationAndroidComponentsExtension> {
    onVariants { variant ->
        // AGP consumes the TaskProvider: no .get(), dependsOn, or eager realisation.
        variant.sources.kotlin?.addGeneratedSourceDirectory(
            generateFlags,
            GenerateFeatureFlagsTask::outputDir,
        )
    }
}
```

Broken → fixed, the two mistakes that account for most "my task always runs":

```kotlin
// 🔴 BROKEN — current Gradle validation rejects a file-like value annotated with @Input.
@get:Input abstract val schema: Property<File>

// 🟢 FIXED
@get:InputFile
@get:PathSensitive(PathSensitivity.RELATIVE)
abstract val schema: RegularFileProperty

// 🔴 BROKEN — resolves the dependency graph during configuration and loses producer-task edges.
val classpathFiles: Set<File> = configurations.getByName("runtimeClasspath").files

// 🟢 FIXED — a Configuration is a lazy FileCollection that carries its own task dependencies.
tasks.register<AnalyseClasspathTask>("analyseClasspath") {
    classpath.from(configurations.named("runtimeClasspath"))
}
```

An incremental task, where per-file work is worth the extra complexity:

```kotlin
abstract class OptimiseVectorDrawablesTask : DefaultTask() {

    @get:Incremental
    @get:PathSensitive(PathSensitivity.RELATIVE)
    @get:InputDirectory
    abstract val sourceDir: DirectoryProperty

    @get:OutputDirectory
    abstract val outputDir: DirectoryProperty

    @TaskAction
    fun run(changes: InputChanges) {
        // No usable incremental history (first run, or history invalidated) ⇒ rebuild everything.
        if (!changes.isIncremental) outputDir.get().asFile.deleteRecursively()

        changes.getFileChanges(sourceDir).forEach { change ->
            if (change.fileType == FileType.DIRECTORY) return@forEach
            val target = outputDir.file(change.normalizedPath).get().asFile
            when (change.changeType) {
                ChangeType.REMOVED -> target.delete()
                else -> {
                    target.parentFile.mkdirs()
                    target.writeText(optimise(change.file.readText()))
                }
            }
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Calling `.get()` on a provider during configuration defeats laziness and can resolve dependencies far too early; use `map`/`flatMap`/`zip` and let the consumer force the value.
- Two tasks writing into the same directory ("overlapping outputs") disables caching for both and makes up-to-date checks unreliable.
- Generating into `src/` instead of `layout.buildDirectory` makes the source tree an output — `clean` will not fix it, and the generator becomes its own input.
- Gradle fingerprints supported collection inputs, but your task must still sort any unordered `Set`/`Map` before emitting output; otherwise identical inputs can produce different bytes.
- `@Optional` permits absence; the task action must use `isPresent`/`orNull` instead of unconditionally calling `get()`.
- Injected services (`ObjectFactory`, `ProjectLayout`, `ExecOperations`, `FileSystemOperations`, `ArchiveOperations`, `WorkerExecutor`) must be `@get:Inject abstract val` on an `abstract class`; they are implicitly `@Internal`.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "`tasks.create` is the normal API and `register` is an optimisation" | `register` is the default modern API; `create` is the legacy eager one. Reversing this is the single most common Gradle-knowledge error |
| "Incremental and cacheable are the same thing" | Incremental = this task processed only changed files locally. Cacheable = this task's outputs can be restored from an archive keyed by inputs. A task can be either, both, or neither |
| "Declaring more inputs is safer" | Over-declaring (e.g. the whole project dir) is *correct* but destroys avoidance: a README edit then invalidates codegen |
| "`@Input val file: File` tracks the file" | Current Gradle validation rejects file-like values annotated with `@Input`. Use `@InputFile`/`@InputFiles`/`@InputDirectory`; use an `@Input String` only when the literal path itself is the value |
| "If my task has no outputs, Gradle just runs it — that's fine" | A task with no declared outputs can never be up to date or cached, so it runs on every build forever |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Correctly annotated tasks give `UP-TO-DATE` and build-cache support; configuration-cache compatibility additionally requires serialisable task state and no execution-time `Project` access | Every property must be classified; validation failures block the build until you do |
| Lazy `Provider` wiring removes eager task realisation — the difference between 2 s and 40 s IDE sync in large repos | `Provider` chains are harder to debug than plain values; a misplaced `.get()` silently re-eagerises |
| `@Classpath`/`@CompileClasspath` normalisation avoids invalidation from irrelevant jar churn | Choosing the wrong normalisation is invisible until a cache-miss investigation |
| `InputChanges` turns O(all files) work into O(changed files) | Incremental logic must handle `REMOVED` and the non-incremental fallback, which is where the bugs live |

### 9 · 🎯 When to use / avoid
| Use | Use instead when… |
|---|---|
| A typed `abstract class ... : DefaultTask()` with annotated properties | You only need a one-liner — but then still register it, do not run it at configuration time |
| `@Incremental` + `InputChanges` | Inputs are few or work is dominated by a single whole-set pass — the complexity will not pay for itself |
| `@CacheableTask` | Outputs are large and cheap to recompute, or non-deterministic; leave it off (`@DisableCachingByDefault(because = "…")`) |
| `Worker API` (`WorkerExecutor`) for CPU-heavy generation | The work is I/O bound; workers add process/classloader overhead |
| `ConfigurableFileCollection` for lazy input sets and producer wiring | An eagerly populated mutable `List<File>`, which is easy to resolve too early and loses provider-carried task dependencies |

### 10 · 🔍 How to observe it
- `./gradlew :app:generateFeatureFlags --info` prints the *reason* a task was not up to date ("Input property 'packageName' has changed…").
- `-Dorg.gradle.caching.debug=true` prints every individual input property hash contributing to the key.
- `./gradlew :app:assembleDebug --rerun-tasks` forces execution — an A/B against a normal run measures how much avoidance is actually buying you.
- Run the same command twice: any task that is expected to be skippable but is not `UP-TO-DATE` has an unstable declaration worth investigating.
- Build-scan *Timeline* → filter by "not up-to-date" to find always-running tasks.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/incremental_build.html>
- <https://docs.gradle.org/current/userguide/custom_tasks.html>
- <https://docs.gradle.org/current/userguide/task_configuration_avoidance.html>
- <https://docs.gradle.org/current/userguide/lazy_configuration.html>
- <https://docs.gradle.org/current/userguide/custom_gradle_types.html>

---

## The build cache

**In one line for the interview:** the build cache is memoisation of task outputs keyed by everything Gradle believes can affect them; a miss can be a changed key, an absent/evicted entry, or an over-broad/non-relocatable declaration.

### 1 · In one line
`UP-TO-DATE` asks "did *I* already do this here?"; the build cache asks "did *anyone* already do this, anywhere, with these exact inputs?" — and answers by unpacking an output archive.

### 2 · The problem it solves
Before task-output caching, work done on one machine was worthless to another and worthless to your own second worktree. Concretely: you switch branches to review a PR, build, switch back — and recompile everything you compiled ten minutes ago, because `git checkout` changed the source files and your local history no longer matches. On CI it is worse: every agent starts cold, so a 40-module app pays full Kotlin compilation, KSP, resource linking and dexing on every single pull request, for changes that touched one feature module.

### 3 · Why it was designed this way
The constraint is **correctness under sharing**. Reusing a local skip is safe because nothing else could have changed; reusing another machine's bytes is only safe if the key provably captures every input. Gradle therefore made caching *opt-in*—normally per task type with `@CacheableTask`, with an instance-level API for deliberate exceptions—and made the key derivation explicit and inspectable rather than guessing. The second design choice — **path normalisation** — exists because the single most common difference between two machines is the checkout directory, so `@PathSensitivity` lets a task declare that only the *relative* path matters, making its key relocatable.

### 4 · 🏗️ How it works internally

**Cache key derivation.** The key is a hash over:

| Ingredient | Concretely | Why it must be in the key |
|---|---|---|
| **Task type + implementation** | Class name of `GenerateFeatureFlagsTask` **plus the hash of the classpath that loaded it** | A change to your `build-logic` jar changes what the task does |
| **Action implementations** | Each `doFirst`/`doLast` closure's implementation hash | Ad-hoc actions change behaviour without changing the type |
| **Input property names + values** | `packageName = "com.example.flags"`, `minSdk = 26` | Different arguments ⇒ different results |
| **Input file fingerprints** | Content hash + normalised path, combined according to that property's ordering/normalisation semantics | The actual data being processed |
| **Output property names** | `outputDir` | Defines the shape of the restored archive — *names only, not contents* |
| **Gradle/build-logic/plugin classpaths** | The Gradle distribution classpath, `buildSrc`, plugins, and build-script code where it affects task execution | A different implementation can produce different bytes |
| **Compiler/tool inputs** | Kotlin, R8, JDK toolchain, and similar versions where a task declares them or their implementation participates in its classpath/action | Tool drift must not reuse incompatible bytes |

> 🟢 The distinction is worth internalising: the Gradle **distribution classpath** contributes directly, so a Gradle upgrade broadly changes keys. Plugin/compiler upgrades change keys where their implementation/action classpaths or declared tool inputs participate; they are not one global scalar you add manually.

```mermaid
flowchart TD
  A["Task type + Gradle/build-logic/plugin classpaths"] --> K["Cache key"]
  B["doFirst / doLast action hashes"] --> K
  C["@Input names + values"] --> K
  D["@InputFiles fingerprints<br/>content hash + normalised path"] --> K
  E["Output property names"] --> K
  K --> L{"Local cache<br/>~/.gradle/caches/build-cache-1"}
  L -- hit --> R["FROM-CACHE: unpack archive"]
  L -- miss --> M{"Remote HTTP cache"}
  M -- hit --> R
  M -- miss --> X["Execute, then store if cacheable"]
```

> 🌍 **Real-world analogy:** Think of a Gradle task cache key like a **cryptographic receipt for a custom paint mix**. Instead of checking whether a can of paint on the shelf "looks close enough", the mixer hashes the exact base-paint batch number (task implementation classpath), the tint droplet counts (`@Input` properties), and the normalized pigment bags (`@InputFiles` fingerprints). If a coworker across the country mixed that exact formula on CI this morning, you don't run the shaker — you pull the sealed can with the matching receipt (`FROM-CACHE`).

**Step-by-step dry run — task input/output snapshot & cache-key resolution for `:core:ui:compileDebugKotlin`:**

| Step | Check performed by Gradle | Scenario A: Local re-run (no edits) | Scenario B: Fresh branch checkout (CI already built it) | Scenario C: Public ABI changed in `:core:model` |
|---|---|---|---|---|
| **1 · Snapshot declared inputs** | Hash task classloader, Kotlin compiler args (`@Input`), `src/main/kotlin` (`RELATIVE`), and compile classpath ABI (`@CompileClasspath`). | Input fingerprints match previous local run (`hash = 7f3a...`). | Input fingerprints differ from local history (`hash = 9b1c...`), because `git switch` changed files. | Upstream `:core:model` ABI fingerprint changed (`hash = 4e8d...`). |
| **2 · Snapshot declared outputs** | Verify output directories (`build/tmp/kotlin-classes/debug`) still match the local execution history from the last run on this machine. | Output files on disk are untouched since last run. | Output files on disk belong to the old branch (`hash ≠ 9b1c...`). | Output files on disk belong to the old ABI (`hash ≠ 4e8d...`). |
| **3 · Local `UP-TO-DATE` verdict** | Do current input snapshots **and** output snapshots match this machine's last execution record? | ✅ **Match → Task marked `UP-TO-DATE`** (stops here; build cache is never queried). | ❌ **Mismatch** → proceed to build-cache lookup. | ❌ **Mismatch** → proceed to build-cache lookup. |
| **4 · Compute & query cache key** | Combine normalized input fingerprints + output property names into cache key `K`; check `~/.gradle/caches/build-cache-1/K`, then remote HTTP cache. | *(Skipped)* | ✅ **Hit (`K = 9b1c...`)** found in remote HTTP cache (pushed by CI `main`). | ❌ **Miss (`K = 4e8d...`)** in both local and remote caches. |
| **5 · Final action & outcome** | Unpack cached tar.gz archive or invoke Kotlin incremental compiler (`@TaskAction`). | **0 ms execution** (`UP-TO-DATE`). | Unpacks cached classes into `build/`; **Task marked `FROM-CACHE`**. | Runs compiler with `InputChanges`; stores new archive under `4e8d...` if push-enabled; **Task marked `EXECUTED`**. |

**Order of operations at execution time.** Gradle checks up-to-date **first**. A task that is `UP-TO-DATE` never touches the cache — which is why "my cache hit rate is 0%" on a warm local machine is usually good news, not a bug.

**Local cache.** The default local store is `~/.gradle/caches/build-cache-1`. It is shared across builds on the machine, including separate worktrees. The on-disk entry format is an implementation detail; configure its retention through Gradle User Home cache cleanup, not through the `buildCache.local` DSL.

**Remote cache.** An HTTP endpoint (Develocity, a `gradle/build-cache-node` container, or any conforming server) with `GET`/`PUT` semantics on the same keys. The standard topology is **CI writes, developers read**: `isPush = true` only where the producer is trusted, because a poisoned entry is indistinguishable from a legitimate one.

```kotlin
// settings.gradle.kts
buildCache {
    local {
        isEnabled = true
    }
    remote<HttpBuildCache> {
        url = uri("https://gradle-cache.example.internal/cache/")
        isEnabled = true
        // Set only in a trusted writer job; developer and PR builds stay read-only.
        isPush = providers.environmentVariable("GRADLE_CACHE_PUSH")
            .map(String::toBoolean)
            .getOrElse(false)
        credentials {
            username = providers.gradleProperty("cacheUser").orNull
            password = providers.gradleProperty("cachePassword").orNull
        }
    }
}
```

```kotlin
// ~/.gradle/init.d/cache-settings.init.gradle.kts
// Gradle User Home cleanup is configured from an init script.
beforeSettings {
    caches {
        buildCache {
            setRemoveUnusedEntriesAfterDays(14)
        }
    }
}
```

**Relocatability.** With `@PathSensitive(PathSensitivity.RELATIVE)`, a file at `/home/runner/work/app/core/schemas/1.json` and `D:\dev\app\core\schemas\1.json` fingerprint identically when each is under the corresponding declared input root. With `ABSOLUTE` — or an `@Input String` deliberately containing an absolute path — differently located agents cannot share that key.

**What is actually stored.** A cache entry contains the task's declared output files/directories and bookkeeping needed to restore them. Treat the archive format and diagnostic origin metadata as implementation details; build scans can surface provenance, but task code must not depend on a particular entry format.

**Input normalisation — the fix people never find.** Before hashing, Gradle *normalises* a file collection according to its annotations, and you can extend that normalisation globally. This is the correct fix for the very common case where an irrelevant file sits on a runtime classpath and changes on every build:

```kotlin
// build.gradle.kts — Project.normalization, in the CONSUMING project.
// Share it from a convention plugin if every module produces the offending file.
normalization {
    runtimeClasspath {
        // A jar entry rewritten on every CI build (build number, timestamp, agent name)
        // would otherwise change the runtime classpath fingerprint of every consumer.
        ignore("**/build-info.properties")
        metaInf {
            ignoreAttribute("Implementation-Version")
            ignoreProperty("app.version")
        }
    }
}
```

Related per-property normalisers worth knowing: `@Classpath` (runtime-classpath normalisation ignores irrelevant archive metadata such as entry timestamps/order), `@CompileClasspath` (normalises class files to ABI-relevant information and ignores non-class resources), `@IgnoreEmptyDirectories`, and `@NormalizeLineEndings` for text inputs that differ only by CRLF/LF.

**Two rules that silently disable caching entirely:**

1. **`@CacheableTask` is not inherited.** If you subclass a cacheable task type, the subclass must carry the annotation itself. A subclass that quietly stopped being cached is a classic "we enabled the cache and nothing changed" cause.
2. **Overlapping outputs disable caching for the tasks involved.** If two tasks write into the same directory, Gradle cannot attribute files to a producer, logs that it does not know how a file was created, and refuses to cache. Give every task its own output directory under `layout.buildDirectory`.

**What is normally not cached, and why:**

| Not cached | Reason |
|---|---|
| `Copy`, `Sync` and similar file-moving tasks | These task types are disabled for caching by default because storing/restoring their outputs is often not worthwhile; an audited instance can still be opted in explicitly |
| Tasks with **no declared outputs** | There is nothing to store or restore, so the task can be neither `UP-TO-DATE` nor `FROM-CACHE`. An "always runs" task almost always has a missing `@OutputFile`/`@OutputDirectory` |
| Tasks whose real effect is outside their outputs | Publish, upload, `adb install`, notification tasks. A cache hit would *skip the effect*. Split "produce the artifact" (cacheable) from "do the thing" (not) |
| Anything Gradle's validation flagged as having an undeclared or ambiguous output | Caching an entry Gradle cannot attribute correctly is worse than not caching |

**Enablement precedence,** highest first: the command line (`--build-cache` / `--no-build-cache`) overrides `org.gradle.caching` in `gradle.properties`, which overrides the default (off). `@CacheableTask` opts a task type in by default; instance-level `outputs.cacheIf { }` can opt in and `doNotCacheIf(reason) { }` can opt out, and those APIs take precedence over the annotation.

**Real cache misses and cache-correctness failures.** Some produce misses; hidden inputs and nondeterministic bytes can instead produce a wrong hit or poison downstream fingerprints:

| Cause | What you see | Mechanism | Fix |
|---|---|---|---|
| **Absolute paths in output** | Restored output can contain another machine's checkout path; downstream fingerprints also diverge | The producer key can still match even though its bytes are not relocatable | Emit paths relative to a declared root; strip the checkout prefix before writing |
| **Timestamp in `BuildConfig`** | Every debug build regenerates/recompiles `BuildConfig` and invalidates downstream dex/package work | `buildConfigField("long", "BUILD_TIME", "${System.currentTimeMillis()}L")` changes a scalar input on every invocation | Static value for debug; compute the real value only for release, via a `Provider` |
| **Non-deterministic output** | Same inputs, different bytes, no hits downstream | Generator iterates a `HashSet`/`HashMap`, or a `Set<File>` from the filesystem | `sortedBy { }` files, keys and generated declarations before writing |
| **Environment variables read in the action** | A cache hit can restore output produced for a different environment | `System.getenv("USER")`/`CI_JOB_ID` reaches the output but is not a declared input | Model it as `providers.environmentVariable(...)` wired to an `@Input`, or remove it from the output |
| **`@Input` on a file-like property** | Task validation fails | Current Gradle rejects `File`, `Path`, `RegularFileProperty`, and similar file values under `@Input` | Use `@InputFile`/`@InputFiles`/`@InputDirectory` plus the appropriate normalisation |
| **Volatile version string** | Manifest/resources dirty on every build | `versionName = "1.2.${System.currentTimeMillis()}"` or a `git describe` call at configuration time | Static dev version; release version from a `ValueSource` consumed only by release tasks |
| **Wrong path sensitivity** | Silent, agent-dependent misses | `ABSOLUTE` (or the default for some property types) puts machine paths in the key | `RELATIVE`, or `NAME_ONLY` when only the filename is semantically meaningful |
| **Over-broad inputs** | A README edit re-runs codegen | `flagSpecs.from(projectDir)` | Narrow the `ConfigurableFileCollection` to the exact directory/pattern |
| **No cache opt-in** | Task is deterministic but never `FROM-CACHE` | Neither its type (`@CacheableTask`) nor its instance (`outputs.cacheIf`) opted in | Prefer the annotation after auditing the task type; use instance opt-in only deliberately |
| **Side-effecting task** | A cache hit *skips the side effect* | Upload/publish tasks have effects outside their declared outputs | Keep them non-cacheable; split "produce artifact" (cacheable) from "upload it" (not) |
| **Volatile jar entry on the classpath** | Every consumer of a module misses after any CI build | A `build-info.properties` or `MANIFEST.MF` attribute rewritten per build changes the runtime-classpath fingerprint | `normalization { runtimeClasspath { ignore("build-info.properties") ; metaInf { ignoreAttribute(...) } } }` in the consumer |
| **`@CacheableTask` missing on a subclass** | Base type is cached, yours never is | The annotation is not inherited | Annotate the subclass |
| **Overlapping outputs** | "Gradle does not know how file … was created"; caching silently off | Two tasks write into the same directory | Give each task its own directory under `layout.buildDirectory` |
| **Line-ending differences** | Windows agents miss what Linux agents stored | CRLF vs LF changes the content hash of text inputs | `@NormalizeLineEndings` on the input property |

**Diagnosis workflow — in this order:**

1. Run the same task twice locally. If a task that should be skippable is not `UP-TO-DATE` on run #2, stop and inspect its inputs/outputs before debugging remote caching.
2. `./gradlew :app:compileReleaseKotlin --build-cache -Dorg.gradle.caching.debug=true` — this prints each input property's individual hash and the resulting key. Run it on two machines and diff.
3. Open a build scan's **Build cache** / **Performance → Build caching** tab: it lists per-task avoidance outcomes (`FROM-CACHE`, `UP-TO-DATE`, `EXECUTED`) plus remote hit rate and transfer time.
4. `--rerun-tasks` A/B: measure the real cost of the tasks you are trying to avoid, so you know whether the fix is worth it.
5. If a cache *hit* produced wrong output, treat it as a P0 correctness bug in the task's input declarations — never as a reason to disable caching.

### 5 · Example

```kotlin
// gradle.properties
// org.gradle.caching=true

// 🔴 BROKEN: three separate cache killers in nine lines.
@CacheableTask
abstract class BadBuildReportTask : DefaultTask() {
    @get:InputFile abstract val manifest: RegularFileProperty     // no @PathSensitive
    @get:OutputFile abstract val report: RegularFileProperty

    @TaskAction
    fun write() {
        report.get().asFile.writeText(
            buildString {
                appendLine("generatedAt=${System.currentTimeMillis()}")        // never reproducible
                appendLine("checkout=${project.projectDir.absolutePath}")      // machine-specific + CC violation
                appendLine("agent=${System.getenv("HOSTNAME")}")               // undeclared input
                appendLine(manifest.get().asFile.readText())
            },
        )
    }
}
```

```kotlin
// 🟢 FIXED: pure function of declared inputs; identical bytes on every machine.
@CacheableTask
abstract class BuildReportTask : DefaultTask() {

    @get:InputFile
    @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val manifest: RegularFileProperty

    // The release version is a declared input and can be wired from a ValueSource provider.
    @get:Input
    abstract val releaseVersion: Property<String>

    @get:OutputFile
    abstract val report: RegularFileProperty

    @TaskAction
    fun write() {
        val outputFile = report.get().asFile
        outputFile.parentFile.mkdirs()
        outputFile.writeText(
            buildString {
                appendLine("version=${releaseVersion.get()}")
                appendLine(manifest.get().asFile.readText().trim())
            },
        )
    }
}
```

Reading `caching.debug` output — this is what a genuine miss looks like:

```text
Appending implementation to build cache key: com.example.build.BuildReportTask@a1b2c3...
Appending inputPropertyHash for 'manifest' to build cache key: 0f2c...
Appending inputPropertyHash for 'releaseVersion' to build cache key: 9db4...
Appending outputPropertyName to build cache key: report
Build cache key for task ':app:buildReport' is 5c9e1f...
```

Two agents that print different `inputPropertyHash` lines for the *same* property tell you exactly which declaration is machine-dependent. Different implementation hashes point to build logic, plugin, action, or Gradle-distribution drift.

### 6 · ⚠️ Caveats & gotchas
- The build cache is **not** a substitute for correctness: a task with hidden inputs will hand you stale outputs faster.
- Restoring a large archive over a slow link can be slower than recomputing; hit *rate* is not hit *value*.
- Two tasks writing into the same output directory disables caching for both.
- A correctly declared dependency classpath changes the key when dependency bytes change. Poisoning risk comes from hidden inputs, nondeterministic/incorrect tasks, or an untrusted writer — hence CI-only push.
- Never write secrets into a cacheable task's output; cache entries are shared artefacts.
- `--refresh-dependencies` does not clear the build cache; `clean` does not either. The local cache lives in the Gradle user home, outside the project.
- Cache entries are keyed by output *property names*, so renaming an output property in your plugin invalidates every historical entry.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "`UP-TO-DATE` means it came from the cache" | `UP-TO-DATE` is a local-history skip that never queries the cache. Only `FROM-CACHE` is a cache hit |
| "Enabling `org.gradle.caching=true` makes builds fast" | It only helps tasks opted into caching (`@CacheableTask` or deliberate `outputs.cacheIf`) whose keys actually match |
| "A cache miss means Gradle's cache is unreliable" | A miss can mean a different key, no stored entry, eviction, or an unavailable cache. Compare key ingredients before blaming the service |
| "The remote cache stores my whole `build/` directory" | It stores per-task output archives keyed individually — which is why one non-deterministic upstream task cascades misses through the graph |
| "Higher hit rate is always better" | Caching trivially cheap tasks adds network round-trips for no gain; optimise the critical path, not the percentage |
| "A Gradle upgrade can reuse every old task entry if inputs match" | The Gradle distribution classpath contributes to the key, so an upgrade broadly invalidates entries even when declared task inputs are unchanged |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Turns cold CI builds into mostly-download builds; typically the largest single CI win in a multi-module repo | Only pays off after task determinism and relocatability work — often days of engineering |
| Local cache makes branch switching and multiple worktrees nearly free | Consumes disk in the Gradle user home; needs a retention policy |
| Content-addressed keys mean manual invalidation is rarely required | Tool/plugin upgrades invalidate the tasks they affect and can cause a broad, legitimate cold-cache build |
| Inspectable: `caching.debug` shows the exact ingredient that differed | Debugging a miss requires comparing two machines' logs — there is no single "why did this miss" command |
| Remote cache scales to a whole org | Becomes production infrastructure: auth, TLS, capacity, monitoring, and a trust boundary you must defend |

### 9 · 🎯 When to use / avoid
| Use the build cache for | Do not cache — do this instead |
|---|---|
| Kotlin/Java compilation, KSP codegen, resource linking, R8 — expensive, deterministic, CPU-bound | Upload/publish/notify tasks: side-effecting; a hit would skip the effect |
| Deterministic custom code generators, after an audit | Tasks whose output embeds host/time/user data — fix the output first |
| CI, where every agent is cold | Trivial copy/zip tasks whose archive transfer costs more than execution |
| Locally for expensive, deterministic tasks; measure storage/packing cost for cheap work | Tasks with overlapping outputs; fix the overlap first |
| Remote **read** for developers | Remote **push** from developer machines — CI-only push protects the trust boundary |

### 10 · 🔍 How to observe it
- `-Dorg.gradle.caching.debug=true` — per-property key ingredients (the highest-value flag in this chapter).
- Build scan **Build cache** tab — hit/miss per task, remote transfer sizes and times, and "task was not cacheable because…" explanations.
- `./gradlew :app:assembleRelease --build-cache` then re-run after `clean`: the second run should be dominated by `FROM-CACHE`.
- Inspect the local store directly: `~/.gradle/caches/build-cache-1` (entry count and size tell you whether retention is sane).
- `--rerun-tasks` to measure the un-cached cost of the same graph.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/build_cache.html>
- <https://docs.gradle.org/current/userguide/build_cache_concepts.html>
- <https://docs.gradle.org/current/userguide/build_cache_use_cases.html>
- <https://docs.gradle.org/current/userguide/incremental_build.html>
- <https://developer.android.com/build/optimize-your-build>

---

## The configuration cache

**In one line for the interview:** the configuration cache serialises the *result* of the configuration phase — the task graph and every task's property values — so a repeat invocation of the same tasks can skip configuration entirely.

### 1 · In one line
The build cache avoids re-executing tasks; the configuration cache avoids re-*building the model* of which tasks exist.

### 2 · The problem it solves
In a large Android repo, configuration is not free: AGP creates a variant model per module, plugins register thousands of tasks, and version catalogs and repositories are wired up — before a single line is compiled. A no-op `./gradlew help` in a 200-module app can spend tens of seconds in configuration, and Android Studio pays that cost on every Gradle sync. Configuration-on-demand helped only when you asked for a single project. The configuration cache attacks the cost directly: if nothing that *affects configuration* changed, do not configure at all.

### 3 · Why it was designed this way
Skipping configuration is only sound if Gradle can prove nothing it depends on changed, and if tasks can run without a live `Project`. That forced two hard constraints. First, Gradle must **track every configuration-time input** — build scripts, plugin jars, system properties, environment variables, `gradle.properties`, files read via providers — so the cache entry can be invalidated. Second, the task graph must be **serialisable**, which means a task may hold values and injected services but not the configuration-time object graph. Those constraints are why migration is real work: they retroactively outlaw patterns that worked fine for a decade. As a bonus, once tasks are isolated from `Project`, Gradle can also run tasks from the same project in parallel — the same property (`org.gradle.configuration-cache.parallel`) that Now in Android enables.

### 4 · 🏗️ How it works internally

**What is stored.** On a miss, Gradle configures normally, then serialises to `.gradle/configuration-cache/` (per project, keyed by the requested task set + configuration inputs):

| Stored | Not stored |
|---|---|
| The selected task graph, including edges and ordering rules | Task **outputs** (that is the build cache's job) |
| Each task instance's serialisable state, including provider-backed properties and file locations | `Project`, `Gradle`, `Settings`, `Configuration`, `SourceSet` objects |
| `BuildService` registrations and their parameters | Live JVM state: thread pools, static mutable singletons |
| The set of configuration-time inputs observed (env vars, system properties, files, `gradle.properties`) | Anything reached via `Task.project` at execution time |

**What breaks it, and why.**

| Pattern | Why it is incompatible | Compatible replacement |
|---|---|---|
| `Task.project` inside `@TaskAction` (including `project.copy`, `project.exec`, `project.file`) | `Project` is the configuration model; it cannot be serialised or reconstructed | Inject `FileSystemOperations`, `ExecOperations`, `ArchiveOperations`, `ProjectLayout` as `@get:Inject abstract val` |
| `System.getenv("TOKEN")` / `System.getProperty(...)` in a task action | The value is hidden from task-state and build-cache tracking | `ProviderFactory.environmentVariable/systemProperty` wired to a declared task `Property` |
| A `git rev-parse` via `Runtime.exec` in the build script | Runs a process through an API Gradle cannot track | `ProviderFactory.exec` for a simple command, or a `ValueSource` with injected `ExecOperations` |
| `object BuildState { var x }` shared across tasks | Static mutable state is not part of the serialised graph and will not be replayed | `BuildService<Params>` with `usesService(...)` |
| Unsupported live/non-serialisable task field (`OkHttpClient`, `Thread`, socket) | Nothing safe to write to the cache entry; `@Internal` does not make captured state serialisable | Remove it from task state and create it locally in the action, inject a supported service, or move lifecycle state into a `BuildService` |
| Capturing a `Configuration`, `SourceSet`, or resolved-artifact object in a task field/action | These are live Gradle/dependency-model types, not precise serialisable task inputs | Wire a `FileCollection`, `FileTree`, `Provider<ResolvedComponentResult>`, or `ArtifactCollection.getResolvedArtifacts()` into a declared property |
| `afterEvaluate { }` mutating another project | Cross-project mutation at configuration time; also blocks Isolated Projects | `pluginManager.withPlugin { }` + conventions on the owning project |

**The migration API surface** is small and worth memorising: `ProviderFactory` (`environmentVariable`, `systemProperty`, `gradleProperty`, `fileContents`, `exec`, `of(ValueSource)`), the injected services listed above, and `BuildService` for anything with a lifecycle. Direct reads of a *named* environment variable or system property during configuration are tracked by the configuration cache, but providers remain preferable because they preserve laziness and can be wired into task inputs. Bulk environment enumeration makes the matching environment state an input and causes broad invalidation.

**Status with AGP 9.x.** AGP's public DSL and the `AndroidComponentsExtension` Variant API are built around lazy `Provider`s so AGP's own tasks are configuration-cache compatible. Remaining blockers are commonly older third-party plugins or in-house build logic; verify the exact versions in your report rather than assuming a plugin family is incompatible. The staged rollout that works: set `org.gradle.configuration-cache.problems=warn`, read the HTML report, fix your own code first, upgrade or replace offending plugins, then make CI strict.

### 5 · Example

```kotlin
// 🔴 BROKEN — three violations: an untracked process at configuration time, an env read at
// execution time, and Task.project inside the action.
val sha = ProcessBuilder("git", "rev-parse", "--short", "HEAD")
    .directory(rootDir)
    .start()
    .inputStream.bufferedReader().readText().trim()

tasks.register("writeBuildInfo") {
    doLast {
        val out = project.layout.buildDirectory.file("build-info.txt").get().asFile  // Task.project
        out.writeText("sha=$sha\nbranch=${System.getenv("GIT_BRANCH")}")             // untracked env read
    }
}
```

```kotlin
// 🟢 FIXED — the process invocation is a tracked ValueSource; the env var is a Provider;
// the task holds only serialisable state.
abstract class GitShaValueSource : ValueSource<String, GitShaValueSource.Params> {

    interface Params : ValueSourceParameters {
        val projectDir: DirectoryProperty
    }

    @get:Inject
    abstract val execOperations: ExecOperations

    override fun obtain(): String {
        val stdout = ByteArrayOutputStream()
        execOperations.exec { spec ->
            spec.workingDir = parameters.projectDir.get().asFile
            spec.commandLine("git", "rev-parse", "--short", "HEAD")
            spec.standardOutput = stdout
        }
        return stdout.toString(Charsets.UTF_8.name()).trim()
    }
}

abstract class WriteBuildInfoTask : DefaultTask() {
    @get:Input abstract val gitSha: Property<String>
    @get:Input abstract val branch: Property<String>
    @get:OutputFile abstract val output: RegularFileProperty

    @TaskAction
    fun write() {
        val outputFile = output.get().asFile
        outputFile.parentFile.mkdirs()
        outputFile.writeText("sha=${gitSha.get()}\nbranch=${branch.get()}\n")
    }
}
```

```kotlin
// Wiring, in the convention plugin. Everything below runs at configuration time,
// and everything the task needs is captured as a serialisable value.
val gitShaProvider = providers.of(GitShaValueSource::class.java) {
    it.parameters.projectDir.set(layout.projectDirectory)
}

tasks.register<WriteBuildInfoTask>("writeBuildInfo") {
    gitSha.set(gitShaProvider)
    branch.set(providers.environmentVariable("GIT_BRANCH").orElse("local"))
    output.set(layout.buildDirectory.file("build-info.txt"))
}
```

```kotlin
// Replacing project.copy at execution time with an injected service.
abstract class CollectReportsTask : DefaultTask() {

    @get:InputFiles
    @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val reports: ConfigurableFileCollection

    @get:OutputDirectory
    abstract val destination: DirectoryProperty

    @get:Inject
    abstract val fileOperations: FileSystemOperations

    @TaskAction
    fun collect() {
        fileOperations.copy { spec ->
            spec.from(reports)
            spec.into(destination)
        }
    }
}
```

```properties
# gradle.properties — the rollout order that works
org.gradle.configuration-cache=true
org.gradle.configuration-cache.problems=warn
# Incubating in Gradle 9.5; validate plugins before enabling.
org.gradle.configuration-cache.parallel=true
```

### 6 · ⚠️ Caveats & gotchas
- The cache entry is keyed by the **requested task set and relevant invocation parameters**, so `testDebugUnitTest` and `testDebugUnitTest --tests com.example.FooTest` use separate entries; expect several entries per developer.
- Merely creating a `Provider` does nothing. Wire it into task state or query it through a tracked configuration-time API; a hidden read inside an action remains a hidden input.
- `providers.environmentVariable(...)` used at configuration time makes the env var a cache-invalidating input — a volatile one (`BUILD_NUMBER`) will bust the entry on every CI run.
- `--configuration-cache-problems=warn` can still *store* an entry despite reported problems; it is a migration aid, not a correctness guarantee. Make the build strict once clean.
- Configuration cache and build cache are independent: reusing configuration says nothing about whether tasks execute.
- Isolated Projects (incubating) is the next step and is stricter still — cross-project `afterEvaluate` mutation blocks it entirely.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "It caches my build outputs" | It caches the *task graph and task state*. Outputs are the build cache's domain |
| "It's the same as configuration-on-demand" | Configuration-on-demand configures fewer projects. The configuration cache configures **none** on a hit |
| "AGP isn't compatible yet" | AGP has been built around it for several major versions; in real repos the blockers are third-party and in-house plugins |
| "`System.getenv()` is always banned" | A direct named read during configuration is tracked. Reading it inside a task action hides it from task/build-cache inputs; a provider-backed task property is the robust form |
| "Warnings mode is a safe permanent setting" | It stores entries despite violations; the point is to migrate, then flip to fail |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Removes configuration wall-clock from repeat invocations — the dominant cost of no-op and incremental builds in big repos | Requires auditing every custom plugin; third-party plugins can block adoption entirely |
| Isolates tasks from `Project`, unlocking intra-project parallel execution | Serialisation adds cost on the first (miss) run |
| Failures are actionable: an HTML report names the task, the property and the offending API | The report can list hundreds of problems on day one, which stalls teams that try to fix them all at once |
| Forces the same discipline that makes the build cache work — the two reinforce each other | Entry churn from volatile configuration inputs (build numbers, timestamps) silently negates the benefit |

### 9 · 🎯 When to use / avoid
| Use | Avoid / do this instead |
|---|---|
| Any multi-module Android repo — this is the single biggest configuration-time win | A tiny single-module app where configuration is already <1 s |
| `warn` mode during migration, `fail` in CI once clean | Leaving `warn` on permanently |
| `providers.exec` for simple tracked process output; `ValueSource` for more complex external values | `ProcessBuilder` / `Runtime.exec` in configuration code |
| `BuildService` for anything with state or a lifetime | `object` singletons and companion-object caches in build logic |
| Injected `ExecOperations` / `FileSystemOperations` | `project.exec { }` / `project.copy { }` inside a task action |

### 10 · 🔍 How to observe it
- The console states the outcome explicitly: `Configuration cache entry stored.` / `reused.` / `discarded because …`.
- The HTML problems report is written under `build/reports/configuration-cache/<hash>/` and is linked in the console output; it groups problems by task and by API.
- `./gradlew help --configuration-cache` twice — the fastest possible smoke test that your build logic is compatible.
- Build scan → *Switches* shows whether the configuration cache was enabled and reused for that invocation.
- Entries live in `.gradle/configuration-cache/` inside the project; deleting that directory forces a fresh store.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/configuration_cache.html>
- <https://docs.gradle.org/current/userguide/configuration_cache_enabling.html>
- <https://docs.gradle.org/current/userguide/configuration_cache_requirements.html>
- <https://docs.gradle.org/current/userguide/build_services.html>
- <https://docs.gradle.org/current/javadoc/org/gradle/api/provider/ValueSource.html>
- <https://docs.gradle.org/current/userguide/isolated_projects.html>

---

## Every other cache in an Android build

**In one line for the interview:** an Android build has at least seven independent caches with different owners, lifetimes and invalidation rules, and "just delete it" is almost always the wrong one.

### 1 · In one line
Knowing *which* cache is stale is the difference between a five-second fix and a twenty-minute `clean` that teaches you nothing.

### 2 · The problem it solves
Different layers of the build have different reuse granularity. Gradle reuses whole task outputs; the Kotlin compiler reuses per-file compilation results; the dependency resolver reuses downloaded metadata and jars; artifact transforms reuse per-artifact conversions (jar → classes dir, AAR → jar). If any one of these were folded into the others, you would either lose granularity or lose correctness. The cost is that engineers have to know which is which, because the failure symptoms look identical from the console.

### 3 · Why it was designed this way
Each cache is owned by the component that understands its invalidation semantics. Gradle cannot know that a change to a `private fun` body does not affect a downstream module's compilation — only the Kotlin compiler's ABI snapshot can. The dependency cache must model repository semantics (immutable releases vs changing SNAPSHOTs vs dynamic `1.+` ranges) with TTLs that Gradle's content-hash keys cannot express. Artifact transforms are cached separately because their result depends on the transform's parameters and implementation, not on any project's task graph.

### 4 · 🏗️ How it works internally

| Cache | Location | Reuses | Invalidated by | Inspect with | Clear (last resort) |
|---|---|---|---|---|---|
| **Daemon in-memory** | The daemon JVM's heap | JIT'd code, compiled build scripts, VFS snapshots, resolved dependency metadata, Kotlin DSL accessors | `--stop`, incompatible JVM args, memory pressure, JDK/Gradle change | `./gradlew --status`, `~/.gradle/daemon/<ver>/*.log` | `./gradlew --stop` |
| **Task up-to-date history** | `<project>/.gradle/` execution-history store | Previous input/output snapshots for local skips | Any declared input/output change, task implementation change | `--info` ("Input property … has changed") | delete `<project>/.gradle/` only when deliberately discarding history; deleting `build/` removes outputs, not the history store |
| **Build cache** | `~/.gradle/caches/build-cache-1` (+ remote HTTP) | Task output archives keyed by input hash | Key mismatch; LRU eviction | `-Dorg.gradle.caching.debug=true`, build scan | delete the directory |
| **Configuration cache** | `<project>/.gradle/configuration-cache/` | Serialised task graph + task state | Build-script/plugin/env/`gradle.properties` change; different task set | Console message + HTML problems report | delete the directory |
| **Kotlin incremental** | `<module>/build/kotlin/`, Kotlin daemon memory | Per-file compilation results + classpath ABI snapshots | Source change (per file), **ABI** change on the compile classpath, compiler/plugin version change | `kotlin.build.report.output=file` build reports | delete the module's `build/` |
| **KSP incremental** | `<module>/build/generated/ksp/`, `build/kspCaches/` | Symbol→generated-file dependency graph | Changed symbols an isolating processor depends on; **any** relevant change for an aggregating one; KSP/Kotlin version | `--info` KSP logging; task duration in a build scan | delete the module's `build/` |
| **Dependency / module metadata** | `~/.gradle/caches/modules-2` | POM, Gradle Module Metadata, downloaded jars/AARs | TTL for changing (`SNAPSHOT`) and dynamic (`1.+`) modules; `--refresh-dependencies`; a repository change | `dependencyInsight`, build scan *Dependencies* | `--refresh-dependencies` first; deleting is rarely correct |
| **Artifact transform** | `~/.gradle/caches/transforms-*` | Results of `TransformAction`s (AAR→jar, jar→classes, dexing per artifact) | Transform implementation/parameters change; input artifact change | Build scan *Transforms* section | delete the directory |
| **`build/` intermediates** | `<module>/build/intermediates`, `build/outputs` | Merged manifests/resources, compiled resources, DEX, mapping files | Corresponding task invalidation | Android Studio **APK Analyzer**, Build Analyzer | `./gradlew :module:clean` |

**The critical relationship: `implementation` and the Kotlin incremental cache.** Kotlin's compile avoidance compares an **ABI snapshot** of each compile-classpath entry. When you change a `private`/`internal` implementation detail in `:core:network`, its ABI snapshot is unchanged, so downstream compile tasks can remain avoided. When a public signature changes, affected downstream snapshots are invalidated; incremental compilation may still recompile only source files that depend on the changed symbols. `api` widens the set of modules that carry a dependency on their compile classpath — which is precisely why it is a build-speed lever and not a stylistic preference.

**`--refresh-dependencies` is not a clean.** It tells Gradle to re-check metadata and changing modules against the repositories, ignoring TTLs. It does not delete task outputs, `build/`, the build cache or the configuration cache. Reach for it when a repository served bad metadata or a SNAPSHOT was republished — not as a generic reset.

### 5 · Example

```powershell
# Symptom: "kspDebugKotlin runs fully after a one-line change."
# Wrong reflex: ./gradlew clean       (deletes outputs, masks the cause, and teaches you nothing)

# 1. Which layer? Is Gradle even avoiding the task?
./gradlew :feature:search:kspDemoDebugKotlin --info | Select-String "not up-to-date|UP-TO-DATE"

# 2. Is the Kotlin/KSP layer incremental, or falling back to full processing?
./gradlew :feature:search:compileDemoDebugKotlin --info

# 3. Did the *classpath* ABI change, or only a method body?
./gradlew :feature:search:dependencies --configuration demoDebugCompileClasspath

# 4. Only if a dependency is genuinely stale, and only for metadata:
./gradlew :app:dependencies --refresh-dependencies
```

```properties
# Enable Kotlin build reports to see *why* the compiler rebuilt what it rebuilt.
kotlin.build.report.output=file
```

### 6 · ⚠️ Caveats & gotchas
- `./gradlew clean` removes declared build outputs but does not erase the root `.gradle` execution-history store, the build cache, dependency cache, or configuration cache. Tasks still execute because their outputs are absent.
- Deleting `~/.gradle` forces re-downloading every dependency and every wrapper distribution; if a build only works after that, the real defect is still there.
- The Kotlin daemon is a **separate** JVM from the Gradle daemon with its own `kotlin.daemon.jvmargs`; a Kotlin-daemon OOM shows up as a confusing "Could not connect to Kotlin compile daemon".
- Dynamic versions (`1.+`) and `SNAPSHOT`s make builds non-reproducible *and* interact badly with every cache below them.
- Artifact transform caches are keyed on the transform's implementation classpath, so a `build-logic` change can re-run transforms for every dependency.
- On Windows, antivirus scanning of `~/.gradle/caches` measurably slows cold builds; exclude it.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "`clean` resets the build" | It removes build outputs. The root execution-history store and the build, dependency, and configuration caches survive |
| "`--refresh-dependencies` re-downloads everything" | It refreshes *metadata* and changing modules; unchanged, already-verified artefacts are not re-fetched |
| "Deleting `~/.gradle/caches` is a normal troubleshooting step" | It is an admission that the actual invalidation bug was never found |
| "Kotlin incremental compilation is the same as Gradle incremental build" | Different layers: Gradle decides whether the compile *task* runs; Kotlin decides how many *files* it compiles |
| "KSP is always fine-grained" | Both isolating and aggregating processors can participate in incrementality, but an aggregating output legitimately invalidates across a much broader source set |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Each layer invalidates at the granularity it actually understands, so reuse is both safe and fine-grained | Seven caches means seven possible stale states and a real learning curve |
| Independent lifetimes: dependency downloads survive `clean`, task outputs survive daemon restarts | Disk usage in the Gradle user home grows into tens of GB without a retention policy |
| Each has a documented inspection path | Symptoms are indistinguishable from the console, so triage requires deliberate bisection |

### 9 · 🎯 When to use / avoid
| Situation | Correct action |
|---|---|
| Task re-runs with no source change | Inspect `--info` reason; fix the undeclared/unstable input — do not clean |
| Wrong dependency version resolved | `dependencyInsight`; add a constraint or `platform()` — do not `--refresh-dependencies` |
| Bad metadata / republished SNAPSHOT | `--refresh-dependencies` |
| Weird behaviour right after a JDK/AGP/Gradle bump | `./gradlew --stop`, then rebuild |
| Kotlin compiles far more than expected | Kotlin build report; reduce `api`, split the module |
| Genuine disk pressure | Configure Gradle User Home cache retention from an init script and let Gradle's cleanup run |

### 10 · 🔍 How to observe it
- `./gradlew --status` — live daemons, their state and idle timeout.
- `--info` names the invalidation reason for each executed task.
- `kotlin.build.report.output=file` writes a per-build Kotlin report listing recompiled files and the reason.
- Build scan → *Dependencies* (resolution time and repository per module), *Transforms*, *Build cache*.
- `Get-ChildItem ~/.gradle/caches -Directory` shows exactly which stores exist on your machine and their sizes.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/dependency_caching.html>
- <https://docs.gradle.org/current/userguide/artifact_transforms.html>
- <https://docs.gradle.org/current/userguide/build_environment.html>
- <https://kotlinlang.org/docs/gradle-compilation-and-caches.html>
- <https://kotlinlang.org/docs/ksp-incremental.html>

---

## Writing Gradle plugins

**In one line for the interview:** a convention plugin turns copy-pasted build-script policy into versioned, testable software — and in a multi-module Android repo it is the control plane, not decoration.

### 1 · In one line
`Plugin<Project>` is a hook that runs during configuration; everything good about build engineering at scale comes from using it to *register* lazy, typed, cacheable work instead of imperatively configuring projects.

### 2 · The problem it solves
The default failure mode of a growing Android repo is 40 `build.gradle.kts` files that are 90% identical and 10% subtly, accidentally different: one module is missing `warningsAsErrors`, another pins a different `compileSdk`, a third forgot `buildConfig = false` and pays for `BuildConfig` generation in every variant. Nobody can change a policy repo-wide, because "the policy" is 40 divergent copies. `subprojects { }` in the root build file was the first attempted fix and is worse: it configures every project eagerly from the outside, breaks configuration-on-demand, and blocks Isolated Projects.

### 3 · Why it was designed this way
Gradle's answer is that build logic is code, so it should have the same properties as code: a type, a public API (the extension), tests, and a version. `Plugin<Project>` gives a stable application point; `ExtensionContainer` gives a typed configuration surface; `pluginManager.withPlugin(id) { }` gives composition without ordering assumptions. The extra design constraint from AGP is that variants do not exist when your plugin is applied — so AGP exposes a **callback** API (`beforeVariants`/`onVariants`) rather than a collection to iterate, which is what makes lazy, configuration-cache-safe variant wiring possible.

### 4 · 🏗️ How it works internally

**The four places build logic can live:**

| Approach | Compiled where | Reuse | The real cost | Verdict |
|---|---|---|---|---|
| **Build-script block** (`tasks.register { }` in `app/build.gradle.kts`) | With the script, per project | None | Unshareable, untestable, duplicated by copy-paste | 🟠 one-off local wiring only |
| **`buildSrc`** | Automatically compiled before the build; its output is put on every build script's classpath | Whole build | A change broadly invalidates build-script classpaths and configuration; task cache keys change only where task/action implementations actually depend on the changed code | 🔵 acceptable for small repos, no longer the default |
| **`build-logic` composite build** via `includeBuild` in `pluginManagement` | As a separate, independent Gradle build producing real plugins | Whole build; publishable later | One extra included build; plugins must be declared with IDs | 🟢 the modern default |
| **Standalone published plugin** | Its own repo, published to a Maven repo or the Plugin Portal | Many repos | Versioning, compatibility matrix, release process | 🟢 for org-wide policy |

The `buildSrc` invalidation problem is the reason the industry moved: its output is an implicit build-script classpath entry across the build, so changes broadly force script reconfiguration/recompilation. They do not mechanically change every task key; that happens where the changed classpath or action participates in a task implementation. An included `build-logic` build produces plugins that only applying projects depend on, so the blast radius can be scoped.

**The application path for `plugins { id("nowinandroid.android.room") }`:**
1. During initialisation, `pluginManagement { includeBuild("build-logic") }` registers the composite build as a source of plugin IDs.
2. Gradle matches the requested ID against the `gradlePlugin { plugins { ... } }` declarations of the included build (no marker artifact resolution needed for included builds).
3. For an *external* plugin, Gradle instead resolves the **plugin marker artifact**: ID `com.acme.foo` → module `com.acme.foo:com.acme.foo.gradle.plugin:<version>`, whose POM has a single dependency on the real implementation coordinates. This indirection is what lets `plugins { id("...") version "..." }` work without you knowing the group/artifact.
4. The plugin class is instantiated and `apply(project)` runs during that project's configuration.

**Hooking AGP.** `AndroidComponentsExtension` is the supported extension point:

| Callback | When | What you may do |
|---|---|---|
| `beforeVariants(selector) { builder -> }` | Before AGP creates tasks for the variant | Make supported builder-time decisions such as disabling a variant or its tests before their tasks exist |
| `onVariants(selector) { variant -> }` | After variants are final | Wire generated sources, read/transform artifacts via `variant.artifacts`, register per-variant tasks |
| `selector().withBuildType("release")` / `.withFlavor(...)` / `.all()` | Narrows the callback | Avoid configuring all variants when you only care about one |

> 🔵 Mutating `android.applicationVariants` / `libraryVariants` is the legacy API. It exposed mutable internals late in configuration, encouraged eager task creation, and is not configuration-cache friendly. Use `AndroidComponentsExtension`.

**Real-world reference — `D:\Repos\nowinandroid\build-logic\convention` (present on this machine).** Its `settings.gradle.kts` uses `pluginManagement { includeBuild("build-logic") }` with repository **content filtering** (`google { content { includeGroupByRegex("androidx.*") } }`) so `google()` is not probed for non-Google artefacts. `AndroidRoomConventionPlugin` applies `androidx.room` + `com.google.devtools.ksp`, sets `arg("room.generateKotlin", "true")` on `KspExtension` (redundant with current Room's KSP default), calls `schemaDirectory("$projectDir/schemas")` on `RoomExtension`, and adds `room-runtime`/`room-ktx` as `implementation` with `room-compiler` on the `ksp` configuration. `AndroidLibraryConventionPlugin` configures `LibraryExtension` and then uses `LibraryAndroidComponentsExtension` to disable instrumented tests for modules with no `src/androidTest` directory:

```kotlin
// nowinandroid: build-logic/convention/.../AndroidInstrumentedTests.kt — skip creating
// androidTest tasks for modules that have no instrumented tests at all.
internal fun LibraryAndroidComponentsExtension.disableUnnecessaryAndroidTests(
    project: Project,
) = beforeVariants {
    it.androidTest.enable = it.androidTest.enable &&
        project.projectDir.resolve("src/androidTest").exists()
}
```

Its `gradle.properties` enables the whole stack at once: `org.gradle.parallel=true`, `org.gradle.caching=true`, `org.gradle.configuration-cache=true`, `org.gradle.configuration-cache.parallel=true`.

### 5 · Example

A complete convention plugin: typed extension, lazy properties, plugin composition, per-variant task registration, generated-source wiring.

```kotlin
// build-logic/convention/build.gradle.kts
plugins {
    `kotlin-dsl`
    `java-gradle-plugin`
}

val agpForTestKit = configurations.create("agpForTestKit") {
    isCanBeConsumed = false
    isCanBeResolved = true
}

dependencies {
    compileOnly(libs.android.gradlePlugin)
    add(agpForTestKit.name, libs.android.gradlePlugin)
    testImplementation(kotlin("test-junit"))
}

// compileOnly is correct for consumers, but TestKit's generated plugin classpath defaults
// to main.runtimeClasspath. Add a dedicated AGP runtime so the fixture can apply AGP by ID.
tasks.named<org.gradle.plugin.devel.tasks.PluginUnderTestMetadata>(
    "pluginUnderTestMetadata",
) {
    pluginClasspath.from(agpForTestKit)
}

gradlePlugin {
    plugins {
        register("androidApplicationReleaseNotes") {
            id = "example.android.release-notes"
            implementationClass = "com.example.build.ReleaseNotesConventionPlugin"
        }
    }
}
```

```kotlin
// build-logic/convention/src/main/kotlin/com/example/build/ReleaseNotesConventionPlugin.kt
package com.example.build

import com.android.build.api.variant.ApplicationAndroidComponentsExtension
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.api.model.ObjectFactory
import org.gradle.api.provider.Property
import org.gradle.kotlin.dsl.configure
import org.gradle.kotlin.dsl.register
import javax.inject.Inject

// The plugin's public API. Every value is a lazy Property so users can wire providers into it.
abstract class ReleaseNotesExtension @Inject constructor(objects: ObjectFactory) {
    val changelogFile: Property<String> =
        objects.property(String::class.java).convention("CHANGELOG.md")
    val failOnEmptyChangelog: Property<Boolean> =
        objects.property(Boolean::class.javaObjectType).convention(true)
}

class ReleaseNotesConventionPlugin : Plugin<Project> {

    override fun apply(target: Project) {
        with(target) {
            val extension = extensions.create("releaseNotes", ReleaseNotesExtension::class.java)

            // React to AGP instead of assuming plugin application order.
            pluginManager.withPlugin("com.android.application") {
                extensions.configure<ApplicationAndroidComponentsExtension> {
                    // Wire release variants only; debug variants get no task or source directory.
                    onVariants(selector().withBuildType("release")) { variant ->
                        val capitalizedVariant = variant.name.replaceFirstChar { it.titlecase() }
                        val generate = tasks.register<GenerateReleaseNotesTask>(
                            "generate${capitalizedVariant}ReleaseNotes",
                        ) {
                            changelog.set(
                                extension.changelogFile.map { layout.projectDirectory.file(it) },
                            )
                            failOnEmpty.set(extension.failOnEmptyChangelog)
                            variantName.set(variant.name)
                            output.set(layout.buildDirectory.dir("generated/releaseNotes/${variant.name}"))
                        }

                        // Wire by TaskProvider: AGP infers the dependency edge; nothing is realised now.
                        variant.sources.assets?.addGeneratedSourceDirectory(
                            generate,
                            GenerateReleaseNotesTask::output,
                        )
                    }
                }
            }
        }
    }
}
```

```kotlin
// The task itself: cacheable, deterministic, no Project access at execution time.
@CacheableTask
abstract class GenerateReleaseNotesTask : DefaultTask() {

    @get:InputFile
    @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val changelog: RegularFileProperty

    @get:Input abstract val variantName: Property<String>
    @get:Input abstract val failOnEmpty: Property<Boolean>

    @get:OutputDirectory abstract val output: DirectoryProperty

    @TaskAction
    fun generate() {
        val entries = changelog.get().asFile.readLines().filter { it.startsWith("- ") }
        if (entries.isEmpty() && failOnEmpty.get()) {
            throw GradleException("No changelog entries found for ${variantName.get()}")
        }
        val outputDir = output.get().asFile
        outputDir.deleteRecursively()
        outputDir.mkdirs()
        outputDir.resolve("release-notes.txt")
            .writeText(entries.joinToString("\n"))
    }
}
```

```kotlin
// app/build.gradle.kts — the consumer side is now three lines of intent.
plugins {
    id("example.android.release-notes")
}

releaseNotes {
    changelogFile.set("CHANGELOG.md")
    failOnEmptyChangelog.set(true)
}
```

**TestKit functional test** — build logic without tests is the only production code teams accept untested:

```kotlin
import org.gradle.testkit.runner.GradleRunner
import org.gradle.testkit.runner.TaskOutcome
import org.junit.Rule
import org.junit.rules.TemporaryFolder
import kotlin.test.Test
import kotlin.test.assertEquals
import kotlin.test.assertTrue

class ReleaseNotesConventionPluginTest {

    @get:Rule
    val temporaryFolder = TemporaryFolder()

    @Test
    fun `task is registered and the build is configuration-cache compatible`() {
        val projectDir = temporaryFolder.root
        projectDir.resolve("settings.gradle.kts").writeText("rootProject.name = \"fixture\"\n")
        projectDir.resolve("CHANGELOG.md").writeText("- Fixed the crash on cold start\n")
        projectDir.resolve("build.gradle.kts").writeText(
            """
            plugins {
                id("com.android.application")
                id("example.android.release-notes")
            }
            android {
                namespace = "com.example.fixture"
                compileSdk = 37
            }
            """.trimIndent(),
        )

        // withPluginClasspath() works because `java-gradle-plugin` generates the
        // plugin-under-test metadata for the test runtime.
        val runner = GradleRunner.create()
            .withProjectDir(projectDir)
            .withPluginClasspath()
            .withArguments("generateReleaseReleaseNotes", "--configuration-cache")

        val first = runner.build()
        assertEquals(
            TaskOutcome.SUCCESS,
            first.task(":generateReleaseReleaseNotes")?.outcome,
        )

        val second = runner.build()
        assertEquals(
            TaskOutcome.UP_TO_DATE,
            second.task(":generateReleaseReleaseNotes")?.outcome,
        )
        assertTrue(second.output.contains("Configuration cache entry reused."))
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Work inside `apply()` is configuration-time work for every project that applies the plugin — resolving dependencies or reading files there taxes every build.
- `extensions.create(...)` returns an object whose values are not final until the user's DSL block has run; read them through `Provider`s, never eagerly in `apply()`.
- Applying the same plugin ID more than once is idempotent. The design choice is ownership: either the convention plugin applies AGP, or it reacts with `withPlugin`; document that contract rather than relying on application order.
- In precompiled script plugins and `build-logic` Kotlin sources, the generated `libs` type-safe accessor is **not** available; the standard workaround is `extensions.getByType<VersionCatalogsExtension>().named("libs")`, exactly as `nowinandroid`'s `ProjectExtensions.kt` does.
- Registering a plugin ID in `gradlePlugin { }` is what creates the marker artifact on publish; forgetting it produces "Plugin with id ... not found" only at consumer sites.
- A plugin change invalidates cache entries for tasks whose implementation/action classpath actually includes the changed plugin code; it does not automatically invalidate unrelated task types.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "`buildSrc` is the official way to share build logic" | It was; it is now 🔵 legacy for large repos precisely because it invalidates the whole build-script classpath |
| "`subprojects { }` / `allprojects { }` is convention-plugin-lite" | It is cross-project configuration from the outside: eager, order-dependent, and a blocker for Isolated Projects |
| "You need `afterEvaluate` to see user configuration" | You need *providers*. `afterEvaluate` is a workaround for eagerly reading values that should have been lazy |
| "`applicationVariants` and `onVariants` are equivalent" | 🔵 `applicationVariants` mutates an eager legacy model; `onVariants` is the lazy, supported, configuration-cache-safe API |
| "A convention plugin is just DRY" | It is also the enforcement point for `compileSdk`, lint severity, keep rules and test policy — the difference between a repo with standards and a repo with folklore |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| One place to change `compileSdk`, lint policy, KSP args or R8 rules for 200 modules | A bug in the plugin breaks every module at once |
| Testable with TestKit; reviewable like production code | TestKit tests spawn real Gradle builds — they are slow (seconds each) and need their own CI budget |
| `build-logic` as an included build scopes invalidation to actual consumers | Adds an extra build to configure and an extra layer of indirection when debugging |
| Typed extensions give users discoverable, IDE-completable configuration | Extension API changes are breaking changes for every module |
| Enables per-variant work without eager task creation | Requires learning AGP's Variant API, which has evolved across major versions |

### 9 · 🎯 When to use / avoid
| Use | Use instead when… |
|---|---|
| `build-logic` included build with `java-gradle-plugin` | You have one module and no repeated policy — a build-script block is honest |
| `buildSrc` | 🔵 Only for a small repo, or for shared *constants* consumed by scripts, accepting the invalidation cost |
| Standalone published plugin | Policy must be shared across repositories or teams |
| `beforeVariants` | You must prevent tasks from being created (disabling variants/tests) |
| `onVariants` | You must consume or produce artefacts for variants that already exist |
| `pluginManager.withPlugin(id) { }` | You would otherwise write `if (plugins.hasPlugin(id))` inside `afterEvaluate` |

### 10 · 🔍 How to observe it
- `./gradlew :app:tasks --all --group build` — confirms your tasks are registered with the right names per variant.
- `./gradlew :app:help --scan` → *Configuration* tab attributes configuration time to individual plugins, including yours.
- `./gradlew :build-logic:convention:build` — build logic is a real build; compile it and test it independently.
- `./gradlew :app:generateReleaseReleaseNotes --dry-run` verifies graph membership without executing.
- `./gradlew buildEnvironment` lists the build-script classpath, which is how you confirm which plugin version is actually loaded.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/custom_plugins.html>
- <https://docs.gradle.org/current/userguide/java_gradle_plugin.html>
- <https://docs.gradle.org/current/userguide/composite_builds.html>
- <https://docs.gradle.org/current/userguide/organizing_gradle_projects.html>
- <https://docs.gradle.org/current/userguide/test_kit.html>
- <https://developer.android.com/build/extend-agp>
- <https://developer.android.com/reference/tools/gradle-api/current/com/android/build/api/variant/AndroidComponentsExtension>
- <https://github.com/android/nowinandroid>

---

## Version catalogs

**In one line for the interview:** `libs.versions.toml` makes dependency coordinates **data** rather than compiled build logic, so updating a version does not recompile your build-script classpath.

### 1 · In one line
A version catalog is a typed, IDE-completable, tool-updatable registry of versions, libraries, bundles and plugin IDs, shared by every project in the build.

### 2 · The problem it solves
Three earlier approaches all failed differently. Hard-coded coordinates in 40 build files drift — two modules end up on different OkHttp versions and you get a `NoSuchMethodError` in one flavour only. `ext { }` maps in the root build file are stringly typed, invisible to the IDE, and require cross-project configuration. `object Versions` in `buildSrc` gives completion, but a version bump invalidates the broadly shared build-script classpath and forces unnecessary build-logic work.

### 3 · Why it was designed this way
The insight is that dependency coordinates are configuration *data*, not behaviour. Storing them in a declarative TOML file that Gradle parses during settings evaluation means: (a) type-safe accessors can be generated without user code, (b) changing a version does not invalidate compiled build logic, (c) bots (Dependabot, Renovate) can parse and patch a well-known format, and (d) a catalog can itself be published and consumed as a component, giving platform teams a distribution channel for recommended versions.

### 4 · 🏗️ How it works internally

Gradle reads `gradle/libs.versions.toml` during **settings** evaluation and generates type-safe accessors on the `libs` extension for every project.

| Section | Holds | Generated accessor | Gotcha |
|---|---|---|---|
| `[versions]` | Named version strings and rich version constraints | `libs.versions.kotlin` | A version alone is **not** a constraint on the graph; it is only used where referenced |
| `[libraries]` | `group:name` + version (literal or `version.ref`) | `libs.androidx.core.ktx` | Alias separators `-`, `_`, `.` all become `.` in the accessor |
| `[bundles]` | Named lists of library aliases | `libs.bundles.room` | A bundle is a *list*, **not** a BOM — it aligns nothing |
| `[plugins]` | Plugin IDs + versions | `libs.plugins.ksp` | Resolved through `pluginManagement`, so the repositories must be declared there |

Alias `androidx-compose-material3` becomes `libs.androidx.compose.material3`. Aliases may not start with a reserved segment such as `versions`, `bundles` or `plugins`.

Rich version constraints are expressible in the catalog and are what make it more than a lookup table:

```toml
[versions]
okhttp = { strictly = "[5.4,6.0[", prefer = "5.4.0" }
```

### 5 · Example

```toml
# gradle/libs.versions.toml
[versions]
agp = "9.3.0"
kotlin = "2.4.10"
ksp = "2.4.10-<matching-ksp-release>"   # KSP still publishes Kotlin-coupled plugin versions; use the exact compatible suffix
composeBom = "2026.06.01"
coreKtx = "1.19.0"
room = "2.8.4"
okhttp = "5.4.0"
retrofit = "3.0.0"

[libraries]
androidx-core-ktx        = { group = "androidx.core",   name = "core-ktx",        version.ref = "coreKtx" }
androidx-room-runtime    = { group = "androidx.room",   name = "room-runtime",    version.ref = "room" }
androidx-room-ktx        = { group = "androidx.room",   name = "room-ktx",        version.ref = "room" }
androidx-room-compiler   = { group = "androidx.room",   name = "room-compiler",   version.ref = "room" }
androidx-compose-bom     = { group = "androidx.compose", name = "compose-bom",    version.ref = "composeBom" }
androidx-compose-ui      = { group = "androidx.compose.ui", name = "ui" }         # version comes from the BOM
okhttp-bom               = { group = "com.squareup.okhttp3", name = "okhttp-bom", version.ref = "okhttp" }
okhttp                   = { group = "com.squareup.okhttp3", name = "okhttp" }
retrofit-core            = { group = "com.squareup.retrofit2", name = "retrofit", version.ref = "retrofit" }

# Dependency of the build itself, so convention plugins can compile against AGP.
android-gradlePlugin     = { group = "com.android.tools.build", name = "gradle",  version.ref = "agp" }

[bundles]
room = ["androidx-room-runtime", "androidx-room-ktx"]

[plugins]
android-application = { id = "com.android.application",       version.ref = "agp" }
android-library     = { id = "com.android.library",           version.ref = "agp" }
room                = { id = "androidx.room",                  version.ref = "room" }
ksp                 = { id = "com.google.devtools.ksp",       version.ref = "ksp" }
# AGP 9 uses built-in Kotlin for Android modules; do not add org.jetbrains.kotlin.android.
```

```kotlin
// feature/search/build.gradle.kts
plugins {
    alias(libs.plugins.android.library)
    alias(libs.plugins.ksp)
}

dependencies {
    implementation(platform(libs.androidx.compose.bom))  // BOM aligns versions
    implementation(libs.androidx.compose.ui)             // version omitted: supplied by the BOM
    implementation(libs.bundles.room)                    // bundle: just a list, no alignment
    ksp(libs.androidx.room.compiler)
}
```

```kotlin
// Publishing a shared catalog for other repositories.
// platform/build.gradle.kts
plugins {
    `version-catalog`
    `maven-publish`
}

catalog {
    versionCatalog {
        from(files("../gradle/libs.versions.toml"))
    }
}

publishing {
    publications {
        create<MavenPublication>("versionCatalog") {
            groupId = "com.example.platform"
            artifactId = "android-catalog"
            from(components["versionCatalog"])
        }
    }
}
```

```kotlin
// Consuming it in another repo — settings.gradle.kts
dependencyResolutionManagement {
    versionCatalogs {
        create("platform") {
            from("com.example.platform:android-catalog:2026.08.0")
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Accessors are generated for `settings`-declared catalogs only; a catalog imported inside a project build file gives you no completion.
- Precompiled script plugins and `build-logic` Kotlin classes cannot use the generated `libs` accessor — use `VersionCatalogsExtension` (see the plugin section).
- `libs.versions.kotlin` returns a `Provider<String>` of the *declared* version, not the resolved one; do not use it to assert what the graph actually selected.
- A catalog does not constrain the graph. Two modules can still end up on different versions of a transitive dependency; that is `platform()`'s job.
- Sharing one giant catalog across an org couples release cadences; keep published catalogs to genuinely common infrastructure.
- KSP versions remain coupled to a target Kotlin compiler version even though the suffix after the dash is KSP's own release number. Check the KSP compatibility notes when upgrading either; the compound `<kotlin>-<ksp>` coordinate is still the normal form.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "A `[bundles]` entry is a BOM" | A bundle is syntactic sugar for adding several dependencies. Version *alignment* requires `platform()` |
| "The catalog controls which versions are resolved" | It supplies requested versions. Conflict resolution still picks the winner unless you add constraints |
| "Catalogs replace `buildSrc`" | They replace `buildSrc` *constants*. Shared build **logic** still belongs in `build-logic` |
| "Type-safe accessors work everywhere" | Not inside precompiled script plugins or `build-logic` sources without `VersionCatalogsExtension` |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| A version bump changes a data file — no build-script recompilation, no task-implementation-hash churn | One more indirection when reading a build file (`libs.foo.bar` → TOML → coordinates) |
| IDE completion and refactor-safe aliases | Alias naming conventions must be agreed, or the catalog becomes inconsistent |
| Machine-readable for Renovate/Dependabot | Automated bumps still need CI to catch binary incompatibilities |
| Publishable as a component for cross-repo governance | Shared catalogs create coupling between teams' upgrade schedules |

### 9 · 🎯 When to use / avoid
| Use | Instead of |
|---|---|
| `libs.versions.toml` for every multi-module repo | `ext { }` maps or `object Versions` in `buildSrc` |
| `platform(libs.x.bom)` for family alignment | `[bundles]`, which does not align anything |
| `alias(libs.plugins.x)` in `plugins { }` | Hard-coded plugin IDs and versions per module |
| A published catalog | Copying the same TOML into five repositories |
| A literal version inline | A `[versions]` entry referenced exactly once, which adds indirection for nothing |

### 10 · 🔍 How to observe it
- `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` shows what was actually resolved, versus what the catalog requested.
- Ctrl-click `libs.androidx.room.runtime` in Android Studio jumps to the TOML entry.
- `./gradlew :app:dependencyInsight --dependency room-runtime` reports the selection reason when the catalog's version lost.
- A build scan's *Dependencies* view shows requested-vs-selected per configuration.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/version_catalogs.html>
- <https://docs.gradle.org/current/userguide/platforms.html>
- <https://docs.gradle.org/current/userguide/declaring_dependencies.html>

---

## Dependency management

**In one line for the interview:** choosing `api` over `implementation` is one of the highest-leverage build-speed decisions in a modular Android app, and Gradle's variant-aware resolution is why "the same dependency" can resolve differently per flavour.

### 1 · In one line
Gradle resolves a *graph* of components into a set of variants matched by attributes, then picks one version per module — and every configuration you declare a dependency in changes who is affected by that dependency's changes.

### 2 · The problem it solves
Maven's model had one classpath dimension and transitive `compile` scope, so every dependency leaked into every consumer's compile classpath. On Android that is fatal in two directions: correctness (a library's internal HTTP client becomes part of your API by accident) and speed (bumping that HTTP client recompiles the entire app). Android adds a second problem Maven never had: the *same* module must produce different artefacts for `debug`/`release` and per flavour, which a single-dimension POM cannot express.

### 3 · Why it was designed this way
`api`/`implementation` came from the `java-library` plugin and exists to make the compile classpath a **declared** subset of the runtime classpath, so the compiler sees the minimum and ABI-based avoidance has something to avoid. Variant-aware matching came from Android's reality: components publish multiple variants (API vs runtime, JVM vs Android, debug vs release), and resolution must pick one by matching **attributes** rather than by naming conventions. Gradle Module Metadata (`*.module`) exists because POM cannot express variants, capabilities or rich constraints; Gradle publishes both so Maven consumers still work.

### 4 · 🏗️ How it works internally

**Configurations — who sees what:**

| Configuration | On consumer's **compile** classpath | On consumer's **runtime** classpath | Packaged in the APK | Use for |
|---|---|---|---|---|
| `implementation` | ❌ | ✅ | ✅ | 🟢 the default for everything |
| `api` | ✅ | ✅ | ✅ | Only types that appear in your module's **public** signatures |
| `compileOnly` | ✅ (this module only) | ❌ | ❌ | Annotations, provided APIs (`javax.annotation`, AGP APIs in build logic) |
| `compileOnlyApi` | ✅ (and consumers') | ❌ | ❌ | Annotations that appear in your public signatures |
| `runtimeOnly` | ❌ | ✅ | ✅ | Drivers/backends chosen at runtime |
| `testImplementation` / `androidTestImplementation` | test compile only | test runtime | test APK only | Test-only dependencies |
| `ksp` / `kapt` / `annotationProcessor` | ❌ | ❌ | ❌ | Processor classpaths |
| `debugImplementation` / `<flavor>Implementation` | variant-scoped | variant-scoped | that variant only | LeakCanary in debug, flavour-specific SDKs |
| `lintChecks` / `lintPublish` | ❌ | ❌ | ❌ (rules ship in the AAR for `lintPublish`) | Custom lint rules |

**`api` vs `implementation` — the worked example.** Module graph: `:app` → `:feature:search` → `:core:network` → OkHttp.

- With `implementation(libs.okhttp)` in `:core:network`: OkHttp is on `:core:network`'s compile classpath only. A version change invalidates that module's compile task; downstream compilation remains avoidable if `:core:network`'s resulting ABI is unchanged.
- With `api(libs.okhttp)` in `:core:network`: OkHttp is also on consumers' compile classpaths. An OkHttp release whose ABI snapshot changes can invalidate affected downstream compile tasks; incremental compilers may still avoid source files that do not depend on the changed symbols.

Across dozens of modules, unnecessary exposure can turn one ABI change into a wide recompilation fan-out. The rule: use `api` only when the dependency is part of the public API consumers compile against. If `:core:network` exposes `suspend fun fetch(): NetworkResponse` where `NetworkResponse` is your own type, OkHttp stays `implementation`. If it exposes `fun client(): OkHttpClient`, it must be `api` — or, better, redesign so it does not.

**Variant-aware matching.** A resolution is a request for a set of **attributes**; each candidate component publishes variants with attributes; Gradle matches, disambiguates, and fails loudly if it cannot.

| Attribute | Typical values | Source |
|---|---|---|
| `org.gradle.usage` | `java-api`, `java-runtime` | Gradle (`api` vs `implementation` split) |
| `org.gradle.category` | `library`, `platform`, `documentation` | Gradle (`platform()` requests `platform`) |
| `org.gradle.libraryelements` | `jar`, `classes`, `aar` | Gradle / AGP |
| `com.android.build.api.attributes.BuildTypeAttr` | `debug`, `release` | AGP |
| `com.android.build.api.attributes.ProductFlavorAttr:<dimension>` | `demo`, `prod` | AGP |

This is what `matchingFallbacks` and `missingDimensionStrategy` fix: when `:app` has a `staging` build type that a library module lacks, matching fails until `:app` declares `matchingFallbacks += listOf("release")`.

**Conflict resolution.** When two paths request different versions of the same module, Gradle's default is **highest version wins** (not "nearest wins" — that is Maven). Constraints, `strictly`, and `platform()` change the outcome; `force` overrides it bluntly.

**Gradle Module Metadata vs POM.** `.module` files carry variants, capabilities, rich constraints and per-variant dependencies; `.pom` carries a flat dependency list with scopes. When a component publishes GMM, Gradle uses it; otherwise it derives variants from the POM. Capabilities express "these two modules are the same thing" (the classic `com.google.guava:listenablefuture` vs full Guava conflict).

**Reading `dependencyInsight`, line by line.** The output has four parts:

```text
> Task :app:dependencyInsight
com.squareup.okhttp3:okhttp:5.4.0                               ← (1) the SELECTED component
   variant "releaseRuntimeElements" [                            ← (2) the matched variant
      org.gradle.usage             = java-runtime  (compatible with: java-runtime)
      org.gradle.category          = library
      com.android.build.api.attributes.BuildTypeAttr = release
   ]
   Selection reasons:                                            ← (3) WHY this version won
      - By conflict resolution: between versions 5.4.0 and 5.3.2
      - By constraint: platform com.squareup.okhttp3:okhttp-bom:5.4.0

com.squareup.okhttp3:okhttp:5.3.2 -> 5.4.0                      ← (4) who requested what
\--- com.example:legacy-analytics:2.1.0
     \--- releaseRuntimeClasspath
```

1. The first line is the **selected** module and version.
2. The variant block shows the attribute match; a mismatch here is what produces "no matching variant" errors.
3. `Selection reasons` is the answer to "why this version": `By conflict resolution` = highest-wins; `By constraint` = a platform/BOM or explicit constraint; `Forced` = someone used `force`; `Was requested` = declared directly.
4. The tree below shows every requester and what it asked for; `4.9.3 -> 4.12.0` means that request was upgraded.

### 5 · Example

```kotlin
// core/network/build.gradle.kts
dependencies {
    // 🟢 OkHttp is an implementation detail: consumers compile against our own types.
    implementation(platform(libs.okhttp.bom))
    implementation(libs.okhttp)
    implementation(libs.retrofit.core)

    // 🟠 api ONLY because SearchRepository returns kotlinx.serialization types in its signature.
    api(libs.kotlinx.serialization.json)

    // Annotations that never reach runtime.
    compileOnly(libs.javax.inject)

    ksp(libs.androidx.room.compiler)
}
```

```kotlin
// app/build.gradle.kts — deliberate resolution policy, not blanket forcing.
dependencies {
    constraints {
        // 🟢 A constraint applies even to a module you never declare directly, and it
        //    records a reason that shows up as "By constraint" in dependencyInsight.
        implementation(libs.okio) {
            version { require("3.9.0") }
            because("Project-wide compatibility floor; link the validated issue or test here")
        }
    }

    // strictly: fail rather than silently upgrade past an unvalidated major boundary.
    implementation(libs.okhttp) {
        version { strictly("[5.4,6.0[") }
        because("This application has not yet been validated against OkHttp 6")
    }

    // Remove a transitive we replace ourselves.
    implementation(libs.some.sdk) {
        exclude(group = "com.google.code.gson")
    }
}

// Reproducible builds: persist lock state for all resolvable configurations.
dependencyLocking {
    lockAllConfigurations()
}
```

```bash
# The three commands that answer 95% of dependency questions.
./gradlew :app:dependencies --configuration prodReleaseRuntimeClasspath
./gradlew :app:dependencyInsight --dependency okhttp --configuration prodReleaseRuntimeClasspath
./gradlew --write-locks :app:dependencies          # regenerate lockfiles after an intentional bump
```

### 6 · ⚠️ Caveats & gotchas
- `failOnVersionConflict()` sounds responsible but fails on *every* transitive disagreement, including benign ones; a `platform()` with constraints is the maintainable version.
- `enforcedPlatform()` forces versions on consumers transitively — never publish a library that uses it.
- Dynamic versions (`1.+`, `latest.release`) and `SNAPSHOT`s make builds non-reproducible and interact badly with every cache.
- `exclude` at the dependency level only affects that path; a second path can still pull the artefact in. Exclude every relevant path or use a configuration-wide exclusion when that is truly the policy. A version constraint does **not** remove a module.
- Removing an `api` is a **breaking change** for consumers even though your own code compiles.
- Two different modules providing the same classes (the `listenablefuture` case) can resolve successfully and then fail Android's duplicate-class check during the build — capabilities or a targeted `exclude` are the fix.
- Dependency verification (`--write-verification-metadata sha256`) is a supply-chain control, not a version-selection control; the two are often confused.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "Gradle picks the nearest version, like Maven" | Gradle picks the **highest** requested version by default, then applies constraints |
| "`api` vs `implementation` is only an encapsulation style choice" | It defines the published compile surface **and** the size of consumers' compile classpaths, so it directly affects recompilation fan-out |
| "`compileOnly` dependencies are packaged" | They are on the compile classpath only; a `NoClassDefFoundError` at runtime is the usual lesson |
| "A BOM adds dependencies" | A `platform()` adds **constraints**; it adds no dependency to the graph by itself |
| "Version catalogs prevent conflicts" | They standardise what you *request*; conflicts are resolved afterwards |
| "`force` is a fix" | It is a symptom-suppressor that hides genuine binary incompatibility until runtime |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| `implementation` shrinks compile classpaths — the biggest lever on Kotlin compile time and cache hit rate | Requires discipline; the compiler will not tell you an `api` was unnecessary (`dependency-analysis-gradle-plugin` will) |
| Variant-aware matching gives per-flavour, per-build-type correctness automatically | "No matching variant" errors are among the least readable messages in the ecosystem |
| BOMs/constraints align families without hard-coding versions everywhere | Constraint interactions across several BOMs are genuinely hard to reason about |
| Locking + verification metadata give reproducibility and supply-chain integrity | Lockfiles add churn to every intentional upgrade PR |

### 9 · 🎯 When to use / avoid
| Use | Instead of |
|---|---|
| `implementation` by default | `api`, unless a type is in your public signature |
| `platform(libs.x.bom)` | Repeating the same version in ten places |
| `strictly` + `because` | `force`, which records no rationale |
| `exclude` + an explicit replacement | `-dontwarn`-style suppression of the symptom later |
| `dependencyLocking` in apps and for reproducible library development/tests | Expecting a library's lock state to constrain consumers; publish constraints/platform metadata for that |
| `enforcedPlatform()` in a leaf app, rarely | Anywhere in a published library |

### 10 · 🔍 How to observe it
- `./gradlew :app:dependencies --configuration <config>` — the full resolved tree for one classpath.
- `./gradlew :app:dependencyInsight --dependency <name>` — the selection reason and every requester.
- Build scan → *Dependencies* — resolution time per configuration and which repository served each artefact.
- APK Analyzer → method counts per package, to see what a dependency actually costs in the shipped binary.
- `./gradlew buildHealth` (dependency-analysis plugin) — reports `api` that should be `implementation`, and unused dependencies.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/dependency_management.html>
- <https://docs.gradle.org/current/userguide/java_library_plugin.html>
- <https://docs.gradle.org/current/userguide/dependency_resolution.html>
- <https://docs.gradle.org/current/userguide/variant_attributes.html>
- <https://docs.gradle.org/current/userguide/dependency_constraints.html>
- <https://docs.gradle.org/current/userguide/publishing_gradle_module_metadata.html>
- <https://docs.gradle.org/current/userguide/dependency_locking.html>
- <https://docs.gradle.org/current/userguide/viewing_debugging_dependencies.html>
- <https://developer.android.com/build/dependencies>

---

## KAPT vs KSP

**In one line for the interview:** KAPT makes Kotlin pretend to be Java so `javac` annotation processors can run — it generates Java **stubs for every Kotlin source** first; KSP reads Kotlin symbols directly, and KSP2 uses Kotlin's Analysis API rather than running as a Kotlin compiler plugin.

### 1 · In one line
KAPT is an adapter from Kotlin to a Java-only API and pays for stub generation whenever its processing task runs; KSP is a Kotlin-native processing API with an explicit incremental model.

### 2 · The problem it solves
Android's ecosystem — Dagger, Room, Moshi, Glide, Data Binding — was built on `javax.annotation.processing`, an API that only understands `javax.lang.model` (Java elements). When Kotlin arrived, none of those processors could see Kotlin code. KAPT solved that by generating Java stubs, which unblocked the entire ecosystem, at the cost of an extra whole-module compilation-ish phase on every build. It also loses information: Java stubs cannot express nullability, `suspend`, default arguments, value classes or type aliases faithfully, so processors either guessed or required annotations to compensate.

### 3 · Why it was designed this way
KAPT was a **compatibility** decision made when rewriting every processor was not an option. KSP was the **correctness and speed** decision made once the ecosystem was large enough to justify a new API: a processor sees `KSClassDeclaration`, `KSFunctionDeclaration`, `KSType` — Kotlin's own model — and declares which source files each generated file derives from. KAPT can also run processors incrementally when they satisfy Gradle's isolating/aggregating contracts, but it still pays the Kotlin-to-Java stub phase.

### 4 · 🏗️ How it works internally

**KAPT's pipeline for one module:**
1. `kaptGenerateStubs<Variant>Kotlin` runs the Kotlin frontend far enough to resolve declarations, then emits **Java stub files for all Kotlin sources** — classes with correct signatures and empty method bodies.
2. `kapt<Variant>Kotlin` runs `javac`'s annotation processing round over those stubs plus any real Java sources, invoking every processor on the `kapt` configuration.
3. Processors write generated Java and/or Kotlin sources.
4. `compile<Variant>Kotlin` compiles the original Kotlin plus the generated sources.
5. `compile<Variant>JavaWithJavac` compiles generated Java.

Step 1 is the cost: it is proportional to *all* Kotlin sources in the module, not to the annotated ones, and it re-runs whenever declarations change.

**KSP's pipeline:**
1. `ksp<Variant>Kotlin` runs KSP2 in the Gradle daemon using Kotlin's shared Analysis API. Each `SymbolProcessorProvider` creates a `SymbolProcessor`; no Java-stub phase is involved.
2. `process(resolver: Resolver)` queries symbols — `resolver.getSymbolsWithAnnotation("androidx.room.Dao")` — and writes files through `CodeGenerator.createNewFile(dependencies, packageName, fileName)`.
3. The `Dependencies` object passed to `createNewFile` is the incremental contract: `Dependencies(false, *sourceFiles)` declares an **isolating** output (derived from those files only); `Dependencies(true, *sourceFiles)` declares an aggregating output.
4. `compile<Variant>Kotlin` compiles originals plus generated sources.

| Dimension | KAPT 🔵 | KSP 🟢 |
|---|---|---|
| Model | `javax.lang.model` Java elements over generated stubs | Kotlin symbols (`KSClassDeclaration`, `KSType`, …) |
| Extra phase | Java stub generation for **all** Kotlin sources | A separate KSP task, but no Java-stub generation |
| Nullability / `suspend` / value classes | Approximated or lost in stubs | First-class |
| Incrementality | Supported for compatible isolating/aggregating processors, with the stub phase still present | Per-file for isolating outputs; broad for aggregating ones |
| Speed | Baseline | Android's migration guide reports it can be roughly **twice as fast** |
| Status (August 2026) | Legacy / maintenance | KSP2 is the standard |
| Gradle wiring | `kapt(libs.x.compiler)` + `kotlin-kapt` plugin | `ksp(libs.x.compiler)` + `com.google.devtools.ksp` plugin |

> 🔴 **Do not reverse these:** KAPT generates the stubs; KSP does not. Saying "KSP generates Java stubs" in an interview is an instant tell.

**Per-library migration status (August 2026):**

| Library | Status | Notes |
|---|---|---|
| Room | 🟢 KSP | Prefer the Room Gradle plugin's `room { schemaDirectory(...) }`; Kotlin generation is already the KSP default in current Room |
| Dagger / Hilt | 🟡 KSP support is still labelled alpha by Dagger | Validate unsupported-feature notes before migrating a large graph |
| Moshi | 🟢 KSP codegen | Prefer generated adapters over reflection so R8 can shrink DTOs |
| Glide | 🟢 KSP | Uses a separate KSP artifact from the legacy annotation processor |
| kotlinx.serialization | ✅ neither | It is a Kotlin **compiler plugin**, not an annotation processor — no KAPT/KSP at all |
| Data Binding | 🔵 KAPT-era | Prefer view binding or Compose; isolate the module if it must stay |
| Legacy in-house Java processors | 🟠 KAPT | Keep them in a dedicated module so the stub cost is contained |

### 5 · Example

The KSP Gradle DSL `ksp { arg("key", "value") }` is valid; option names and values are defined by each processor. For Room's schema directory, prefer the Room Gradle plugin below because it models the directory as a Gradle output instead of an opaque processor string.

```kotlin
// build.gradle.kts — the migration is usually a plugin swap plus a configuration rename.
plugins {
    alias(libs.plugins.android.library)
    alias(libs.plugins.room)
    alias(libs.plugins.ksp)
    // 🔵 removed: id("org.jetbrains.kotlin.kapt")
}

dependencies {
    implementation(libs.androidx.room.runtime)
    implementation(libs.androidx.room.ktx)
    ksp(libs.androidx.room.compiler)      // 🔵 was: kapt(libs.androidx.room.compiler)
}

room {
    // Unlike a raw processor string argument, the plugin declares this output to Gradle.
    schemaDirectory("$projectDir/schemas")
}
```

A minimal isolating processor, to make the incremental contract concrete:

```kotlin
class RouteProcessor(private val codeGenerator: CodeGenerator) : SymbolProcessor {

    private val generated = mutableSetOf<String>()

    override fun process(resolver: Resolver): List<KSAnnotated> {
        val symbols = resolver.getSymbolsWithAnnotation("com.example.routing.Route")
            .filterIsInstance<KSClassDeclaration>()
            .toList()
        val deferred = symbols.filterNot { it.validate() }

        symbols.asSequence()
            .filter { it.validate() }
            .forEach { declaration ->
            val source = declaration.containingFile ?: return@forEach
            val qualifiedName = declaration.qualifiedName?.asString() ?: return@forEach
            if (!generated.add(qualifiedName)) return@forEach

            // false ⇒ this generated file depends only on `source`.
            // An aggregating output can still be incremental, but invalidates broadly.
            val generatedName = "${declaration.simpleName.asString()}Route"
            val packageName = declaration.packageName.asString()
            codeGenerator.createNewFile(
                dependencies = Dependencies(false, source),
                packageName = packageName,
                fileName = generatedName,
            ).bufferedWriter().use { writer ->
                writer.appendLine("package $packageName")
                writer.appendLine()
                writer.appendLine("public object $generatedName")
            }
        }
        return deferred
    }
}

class RouteProcessorProvider : SymbolProcessorProvider {
    override fun create(environment: SymbolProcessorEnvironment): SymbolProcessor =
        RouteProcessor(environment.codeGenerator)
}
```

### 6 · ⚠️ Caveats & gotchas
- KAPT and KSP can coexist during migration, but a module with any KAPT processor still pays the fixed stub-generation phase; migrating other processors can reduce processor time without eliminating that phase.
- KSP is stricter about Kotlin types than the stub model was; migrations commonly surface real nullability and generic-variance bugs that KAPT silently smoothed over.
- Modern KSP releases still publish Kotlin-coupled plugin versions (for example `2.4.10-…`), not a standalone `2.3.x` line. Still check the compatibility notes when upgrading Kotlin or KSP.
- An **aggregating** processor is not a bug — Hilt's component aggregation genuinely depends on all annotated types — but it caps incrementality; keep aggregating processors in as few modules as possible.
- Generated sources live under `build/generated/ksp/<variant>/kotlin`; adding that path to `sourceSets` manually is usually a sign the plugin wiring is wrong.
- The KSP2 line still publishes Kotlin-coupled plugin versions; remove obsolete KSP1 compatibility flags instead of carrying ambiguous migration state indefinitely.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "KSP is just a faster KAPT" | It is a different API with a different symbol model; processors must be **rewritten**, not recompiled |
| "KSP generates Java stubs too" | 🔴 No. Stub generation is precisely the KAPT cost KSP removes |
| "KAPT is deprecated so it will stop working" | It is in maintenance mode, not removed; treat migration as a performance project, not a fire drill |
| "Adding KSP to a module makes it fine-grained" | Isolating outputs can invalidate per source; aggregating outputs participate in incrementality but reprocess a broader set |
| "kotlinx.serialization needs KSP" | It is a compiler plugin — no annotation processing at all |
| "Switching to KSP halves my build" | It removes stub generation for that module. If your bottleneck is R8 or resource merging, the effect is small |

### 8 · ✅❌ Pros & cons
| ✅ Pros (KSP) | ❌ Cons (KSP) |
|---|---|
| No stub-generation phase — the dominant KAPT cost disappears | Requires a KSP-capable processor; a legacy Java processor cannot be used at all |
| Kotlin-native model: nullability, `suspend`, value classes, type aliases visible | Processor authors must reason about isolating vs aggregating correctly, and mistakes are invisible |
| Explicit incremental dependency declarations | Kotlin/KSP compatibility still needs testing even though release numbers are no longer compound-pinned |
| Can generate Kotlin directly; current Room does so by default on KSP | Migration can surface latent type errors and stall on a single unsupported library |

### 9 · 🎯 When to use / avoid
| Use | Instead of |
|---|---|
| KSP for Room, Moshi and supported Glide processors; Dagger/Hilt only after accepting its documented alpha limitations | KAPT where a production-ready KSP implementation exists |
| A compiler plugin (kotlinx.serialization, Compose, Parcelize) | An annotation processor, when one exists |
| A dedicated module for any remaining KAPT processor | Leaving one KAPT processor in your largest module |
| `ksp { arg(...) }` for processor options | `kapt { arguments { } }` |
| Reflection-free generated adapters | Runtime reflection, which then forces broad R8 keep rules |

### 10 · 🔍 How to observe it
- Build scan *Timeline*: look for `kaptGenerateStubs…` — its wall-clock time is exactly what migration removes.
- `./gradlew :feature:search:kspDemoDebugKotlin --info` logs whether KSP ran incrementally and which processors are aggregating.
- `kotlin.build.report.output=file` shows how many files the follow-up Kotlin compilation had to rebuild.
- Inspect `build/generated/ksp/<variant>/kotlin` to confirm what was actually generated.
- Compare `./gradlew :module:assembleDebug --rerun-tasks` before and after migration for an honest A/B.

### 11 · 📚 References
- <https://developer.android.com/build/migrate-to-ksp>
- <https://kotlinlang.org/docs/ksp-overview.html>
- <https://kotlinlang.org/docs/ksp-why-ksp.html>
- <https://kotlinlang.org/docs/ksp-incremental.html>
- <https://kotlinlang.org/docs/kapt.html>
- <https://github.com/google/ksp>
- <https://dagger.dev/dev-guide/ksp>

---

## Build variants

**In one line for the interview:** a variant is the cross-product of one build type and one flavour per dimension, and because it is a cross-product, every dimension you add multiplies tasks, source sets, test runs and CI minutes.

### 1 · In one line
Build types describe *how* you build (debuggable, minified, signed); flavours describe *what* you build (backend, branding, market); a variant is one cell in that matrix and gets its own full task graph.

### 2 · The problem it solves
Android apps genuinely need several artefacts from one codebase: a debuggable build with a staging backend and LeakCanary, a release build with R8 and a production endpoint, a demo build with local JSON fixtures for screenshot tests, and sometimes per-market or per-white-label builds. Doing that with `if (BuildConfig.DEBUG)` branches everywhere means shipping staging code, staging URLs and test hooks inside the production APK — a security and size problem, not just a tidiness one.

### 3 · Why it was designed this way
AGP models it as **source-set merging plus per-variant task graphs** so the difference between variants can be expressed as *data and files*, not as runtime branches. Two axes exist because they answer different questions and combine independently: build types vary the compilation/packaging pipeline, flavours vary content and configuration. Dimensions were added because flavours became multi-axis (environment × store × tier) and a flat list could not express "one from each group".

### 4 · 🏗️ How it works internally

**Variant count** = (number of build types) × (product of the sizes of all flavour dimensions). Two build types × 2 environments × 3 stores = 12 variants, each with its own compile, merge, process, dex, package, lint and test tasks.

**Source-set merging**, highest priority first — later entries lose:

1. `src/<fullVariant>` (e.g. `src/demoDebug`)
2. `src/<buildType>` (e.g. `src/debug`)
3. `src/<flavourCombination>` when multiple dimensions exist
4. `src/<flavour>` per dimension, in **declaration order of `flavorDimensions`** — earlier dimensions win
5. `src/main`
6. Library dependencies

Java/Kotlin sources **must not collide**: the same fully-qualified class in `src/main` and `src/debug` is a duplicate-class error, not an override. Resources **do** override by priority. Manifests are *merged* by the manifest merger with `tools:replace`, `tools:remove` and `tools:node` markers to resolve conflicts.

**`BuildConfig`.** Since AGP 8.0 the `buildConfig` build feature is off by default; you must opt in with `buildFeatures { buildConfig = true }` before `buildConfigField` works. This was a deliberate build-speed change: generating and compiling a `BuildConfig` class per variant for modules that never read it was pure cost.

**`manifestPlaceholders`** substitute `${key}` tokens in `AndroidManifest.xml` at merge time — the standard mechanism for per-variant deep-link hosts and SDK API keys that are not secrets.

**`matchingFallbacks` / `missingDimensionStrategy`.** These exist because dependency resolution is attribute-based (see the dependency section). When `:app` declares a `staging` build type that `:core:network` does not have, resolution fails with "no matching variant" until `:app` says which of the library's build types to fall back to. `missingDimensionStrategy` does the same for a flavour dimension the dependency does not declare.

### 5 · Example

```kotlin
// app/build.gradle.kts
android {
    namespace = "com.example.app"
    compileSdk = 37

    defaultConfig {
        applicationId = "com.example.app"
        minSdk = 26
        targetSdk = 36
        manifestPlaceholders["deepLinkHost"] = "example.com"
    }

    buildFeatures {
        buildConfig = true          // AGP 8.0+: required when declaring custom BuildConfig fields
    }

    flavorDimensions += listOf("environment")

    productFlavors {
        create("demo") {
            dimension = "environment"
            applicationIdSuffix = ".demo"
            versionNameSuffix = "-demo"
            // Static: a value that changes per build would invalidate resource/dex tasks every time.
            buildConfigField("String", "API_BASE_URL", "\"https://demo.example.com\"")
            manifestPlaceholders["deepLinkHost"] = "demo.example.com"
        }
        create("prod") {
            dimension = "environment"
            buildConfigField("String", "API_BASE_URL", "\"https://api.example.com\"")
        }
    }

    buildTypes {
        debug {
            applicationIdSuffix = ".debug"
            isMinifyEnabled = false
            buildConfigField("boolean", "STRICT_MODE", "true")
        }
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro",
            )
            buildConfigField("boolean", "STRICT_MODE", "false")
        }
        create("staging") {
            initWith(getByName("release"))          // copy the release build type's current settings
            isDebuggable = true
            // The library modules have no `staging` build type: tell resolution what to use.
            matchingFallbacks += listOf("release")
        }
    }
}

dependencies {
    // The SDK has a `full`/`lite` dimension our app does not declare.
    implementation(libs.some.sdk)
}
```

```kotlin
// Resolving a dimension the app does not have.
android {
    defaultConfig {
        missingDimensionStrategy("tier", "full")
    }
}
```

```kotlin
// Keeping the variant count sane: disable combinations nobody ships or tests.
androidComponents {
    beforeVariants(selector().withBuildType("staging")) { variantBuilder ->
        // Only the prod backend is ever staged; demo+staging is a combination nobody uses.
        if (variantBuilder.productFlavors.any { it.second == "demo" }) {
            variantBuilder.enable = false
        }
    }
}
```

```text
src/
  main/          ← shared code, resources, manifest
  demo/          ← fixture data source, demo-only strings
  prod/          ← real data source
  debug/         ← debug menu, LeakCanary init, network logging interceptor
  demoDebug/     ← highest priority: overrides anything above for that exact variant
```

### 6 · ⚠️ Caveats & gotchas
- Two build types × three dimensions of three flavours each = 54 variants; IDE sync, `./gradlew tasks`, lint and CI all scale with that number.
- `buildConfigField` values that change per invocation (timestamps, build numbers, Git SHAs) invalidate resource and dex tasks on **every** build. Keep debug values static.
- Never put API secrets in `BuildConfig` or `resValue`: both end up as plain strings in the APK and are trivially extracted (see `18-security-and-privacy.md`).
- A class with the same FQN in `src/main` and `src/debug` is a compile error; only *resources* override.
- `initWith(...)` copies the current state of the source build type, so ordering matters — later edits to the source are not picked up.
- Flavour-specific dependencies (`demoImplementation`) produce genuinely different dependency graphs, so a `NoSuchMethodError` can be flavour-specific.
- `applicationIdSuffix` changes the installed package, which breaks anything keyed to the package name — deep links, Firebase config, OAuth redirect URIs, signing-based SDK registration.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "Flavours are for A/B testing" | They produce different **artefacts**. Runtime configuration or a feature-flag service is the right tool for experiments |
| "`src/debug` overrides `src/main` classes" | Only resources and manifests merge by priority; duplicate classes are an error |
| "`BuildConfig` works out of the box" | Since AGP 8.0 generation defaults off; declaring custom fields requires `buildFeatures { buildConfig = true }` |
| "Adding a flavour is cheap" | It multiplies every task, test run and lint pass, and doubles CI time per dimension member |
| "`matchingFallbacks` is a workaround" | It is the supported way to tell attribute-based resolution what a custom build type maps to in dependencies |
| "`BuildConfig.DEBUG` is a safe place for secrets" | The constant is in the DEX; `strings`/APK Analyzer reveals it in seconds |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Staging code, fixtures and debug tooling never enter the release artefact | Variant count multiplies build time, sync time, task count and CI minutes |
| Per-variant source sets keep differences as files, not runtime branches | Code split across five source sets is harder to navigate and refactor |
| `debugImplementation` keeps LeakCanary and Chucker out of production | Flavour-specific dependency graphs produce flavour-specific runtime failures |
| Attribute-based resolution makes per-variant dependencies correct by construction | "No matching variant" errors are opaque until you know about `matchingFallbacks` |

### 9 · 🎯 When to use / avoid
| Use a variant when | Use something else when |
|---|---|
| The artefact genuinely differs: signing, minification, packaged code | You want to toggle behaviour → runtime feature flag or remote config |
| Debug tooling must be excluded from release | Two builds differ only by a URL → a `BuildConfig` field on one dimension |
| White-label builds with different resources/branding | Per-customer builds numbering in the dozens → runtime theming and configuration |
| A `staging` build type mirroring release for pre-release testing | A `staging` **flavour**, which multiplies against build types instead of replacing one |
| `beforeVariants { enable = false }` to prune the matrix | Building all 54 combinations in CI "for completeness" |

### 10 · 🔍 How to observe it
- `./gradlew :app:tasks --all | Select-String "assemble"` — the definitive count of what your matrix produces.
- `./gradlew :app:sourceSets` — prints every source set and the directories it maps to.
- Build → **Select Build Variant** in Android Studio; the merged-manifest view in the manifest editor shows exactly which source contributed each element.
- `build/outputs/logs/manifest-merger-<variant>-report.txt` explains every merge decision.
- APK Analyzer on two variants side by side shows what actually differs in the shipped bytes.

### 11 · 📚 References
- <https://developer.android.com/build/build-variants>
- <https://developer.android.com/build/manage-manifests>
- <https://developer.android.com/build/configure-app-module>
- <https://developer.android.com/reference/tools/gradle-api/current/com/android/build/api/variant/package-summary>

---

## R8: shrink, optimise, obfuscate, dex

**In one line for the interview:** R8 is a whole-program optimiser that **replaces** the ProGuard + D8 pair — non-optimised builds go through D8 (desugar + dex only), optimised builds go through R8, which shrinks, optimises, obfuscates **and** dexes in one pass.

### 1 · In one line
R8 builds a reachability graph rooted at your manifest components and keep rules, deletes everything unreachable, rewrites what remains, renames the survivors, and emits DEX.

### 2 · The problem it solves
A modern Android app's dependency closure is enormous relative to what it uses: a JSON library, an HTTP client, a DI framework and a UI toolkit together contribute tens of thousands of methods, of which an app might reach a few thousand. Every unused method costs download size, install size, DEX-loading time and memory for class metadata — and historically pushed apps past the 64K method-reference limit per DEX file. Shipping all of it is not a rounding error; on large apps optimisation routinely removes a large fraction of the code.

### 3 · Why it was designed this way
R8 exists because the ProGuard-then-D8 arrangement optimised Java bytecode and *then* translated it, so the optimiser could not exploit DEX-specific opportunities and the pipeline paid two passes. Integrating the optimiser with the dexer lets R8 make decisions with knowledge of the final representation, and cuts a whole build stage. The design is fundamentally a **closed-world assumption**: R8 must see the entire program to prove something is unreachable. Reflection breaks that assumption, so keep rules exist as the escape hatch by which you tell R8 about edges it cannot see.

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
  IN["Program classes · library classes<br/>manifest · keep rules<br/>consumer rules from AARs"] --> S["1 · Shrink<br/>reachability from roots"]
  S --> O["2 · Optimise<br/>inline · class merging · devirtualise<br/>enum unboxing · outlining"]
  O --> B["3 · Obfuscate<br/>rename classes/methods/fields"]
  B --> D["4 · Dex<br/>emit .dex"]
  D --> OUT["APK/AAB + mapping.txt<br/>+ configanalyzer.html"]
```

**Roots** are the entry points R8 assumes are reachable: components declared in the merged manifest (`Activity`, `Service`, `BroadcastReceiver`, `ContentProvider`, `Application`), anything matched by a `-keep` rule, and framework callbacks R8 knows about. Everything else must be reachable from a root by a static edge.

**Phase 2 optimisations** worth naming: method inlining, class and interface merging, devirtualisation of single-implementation calls, enum unboxing (an enum with no state becomes an `int`), and outlining of repeated instruction sequences. Each of these is blocked for any member a keep rule protects — which is why a broad `-keep` costs far more than the bytes it retains.

> 🌍 **Real-world analogy:** Think of R8 as a **city arborist pruning an overgrown hedge maze at night**. The arborist shines floodlights on the maze entrances (`AndroidManifest.xml` components and `-keep` rules, listed in `seeds.txt`). Every pathway illuminated by a direct line of sight (static method/field calls) is kept, trimmed shorter (optimised), and given a 1-letter street sign (`mapping.txt`). Any secret garden only reachable through a hidden trapdoor (`Class.forName` or reflection) sits in total darkness — so the arborist chainsaws it out and logs its name in the mulch pile (`usage.txt`) unless you explicitly hang a floodlight on it with a `-keepclassmembers` rule.

**Step-by-step dry run — tracing 4 program declarations through R8 (`seeds.txt` → `usage.txt` → `mapping.txt`):**

| Program declaration | How it is referenced in code | 1 · Root analysis (`seeds.txt`) | 2 · Tree-shaking & optimisation (`usage.txt`) | 3 · Obfuscation & DEX emission (`mapping.txt`) | Runtime outcome |
|---|---|---|---|---|---|
| `MainActivity : ComponentActivity()` | Declared in merged `AndroidManifest.xml` (`<activity android:name=".MainActivity">`) | ✅ **Listed in `seeds.txt`** (aapt2 auto-generates `-keep class com.example.MainActivity { <init>(); }`). | Kept as a root; methods reachable from `onCreate()` are traced recursively. | Class name preserved (`com.example.MainActivity -> com.example.MainActivity`); private helpers renamed (`loadFeed -> a`). | ✅ Android framework instantiates `MainActivity` via reflection at launch. |
| `AuthRepositoryImpl` + `AuthRepository` interface | Instantiated and called statically from `MainActivity`; single implementation of `AuthRepository` | ❌ Not in `seeds.txt` (no keep rule matched). | Reachable from `MainActivity.onCreate()`. R8 **devirtualises** the interface, **merges** or **inlines** small methods into the caller. | Renamed in `mapping.txt`: `com.example.AuthRepositoryImpl -> a.b`. | ✅ Runs faster with fewer DEX method references; stack traces deobfuscate via `mapping.txt`. |
| `DebugMockServer` | Never called in `release` source set (or gated behind `if (BuildConfig.DEBUG)` constant `false`) | ❌ Not in `seeds.txt`. | Dead branch eliminated by constant propagation; class has **0 incoming edges** → **deleted and recorded in `usage.txt`**. | Absent from `.dex` and `mapping.txt`. | ✅ Stripped completely; 0 bytes shipped to users. |
| `UserResponse(val id: String)` (Gson reflective DTO, **no `@Keep` / rule**) | Deserialized via `gson.fromJson(json, UserResponse::class.java)`; fields read reflectively by JSON key name | ❌ Not in `seeds.txt` unless a keep rule or consumer rule matches it. | Class `UserResponse` survives because `::class.java` references it, **but** R8 full mode may mark the never-instantiated class `abstract` and renames field `id` to `a`. | `com.example.UserResponse -> a.c` and field `java.lang.String id -> a` in `mapping.txt`. | 💥 **Release-only bug:** Gson either throws `JsonIOException: Abstract classes can't be instantiated` (R8 full mode) or allocates via `Unsafe` and silently leaves `id = null` because JSON key `"id"` no longer matches field `"a"`. Fix with `@Serializable` / Moshi codegen or narrow `-keep` rules. |

**Keep-rule syntax reference:**

| Rule / modifier | Meaning | When it is the right answer |
|---|---|---|
| `-keep class X { *; }` | Keep the class **and all members**, unrenamed, unoptimised | Almost never; the blunt instrument |
| `-keepclassmembers class X { <fields>; }` | Keep those members **if the class is kept anyway** | Reflectively read/written fields (Gson DTOs) |
| `-keepclasseswithmembers` | Keep classes that have all the listed members | Classes identified by a signature (`main`, JNI entry points) |
| `-keepnames` | Keep the **name** if the item survives shrinking | Name-based lookup where removal is still acceptable |
| `-if … -keep …` | Conditional keep | Generated-code patterns; keep X only when Y exists |
| `<init>(...)` / `<fields>` / `<methods>` | Constructors / all fields / all methods | Reflective instantiation |
| `,allowshrinking` / `,allowoptimization` / `,allowobfuscation` | Relax one dimension of a keep | Preserve reachability without blocking renaming or inlining — the key to narrow rules |
| `-dontwarn <package>` | Suppress missing-class warnings | A genuinely optional dependency you never call |
| `-assumenosideeffects class T { … }` | Assume calls have no side effects, so remove them when the result is unused | Stripping `Log.d`/`Timber.d` from release |
| `-printusage` / `-whyareyoukeeping` | List removed code / explain why an item is retained | Diagnosis |

**`-assumenosideeffects` is a promise, not a request.** It tells R8 the call does nothing observable. If you apply it to a method whose *arguments* have side effects (`Log.d(TAG, expensiveCompute())`), R8 may still evaluate the arguments; if you apply it to a method that mutates state, you get a behaviour change with no warning.

**Full mode** is the default in modern AGP (`android.enableR8.fullMode`; setting it to `false` is the opt-out). Full mode makes fewer conservative assumptions than ProGuard-compatible mode — notably it does not automatically keep default constructors of classes matched only by `-keep class X` without a member specification, which is why some libraries need updated rules.

**`mapping.txt` is not optional.** R8 writes it to `build/outputs/mapping/<variant>/mapping.txt`, and the mapping used for a shipped artifact is required to deobfuscate its stack traces. Identical, controlled inputs can be reproducible, but do not rely on rebuilding later: retain the exact mapping per released `versionCode`, and upload it to Play Console and your crash reporter.

**AGP 9.3 changes** — verified against Android's app-optimisation documentation:

| Change | Detail |
|---|---|
| Compatibility | AGP 9.3 supports API 37, requires Gradle 9.5.0+, and requires JDK 17 |
| `optimization {}` DSL | `android { buildTypes { release { optimization { enable = true } } } }` can replace the `isMinifyEnabled` + `isShrinkResources` pair. The legacy DSL remains supported |
| `keepRules` source set | With the new DSL, keep rules go in `src/<variant>/keepRules/*.keep` (e.g. `src/main/keepRules/custom-rules.keep`). The source sets also work with the legacy DSL |
| R8 Configuration Analyzer | `./gradlew :app:analyzeReleaseR8Config` writes `app/build/reports/r8/r8-config-analyzer-release.html` without building the APK/AAB. A full R8 build also emits `build/outputs/mapping/release/configanalyzer.html` |
| KMP consumer rules | No longer require `publish = true`, and support the `.keep` source set |
| (AGP 9.1) | Classes are repackaged by default — no `-repackageclasses` needed |
| (AGP 9.0) | `getDefaultProguardFile("proguard-android.txt")` support dropped, because it contains `-dontoptimize`. Use `proguard-android-optimize.txt` |

The analyzer reports three scores — **shrinking**, **optimisation**, **obfuscation** — each the percentage of your classes/fields/methods that R8 is *allowed* to touch, plus per-rule impact and **subsumed rules** (a broad rule that swallows a narrower one, e.g. `-keep class com.example.pkg.** { *; }` subsuming `-keep class com.example.pkg.MyClass`).

### 5 · Example

```kotlin
// app/build.gradle.kts — AGP 9.3+ DSL
android {
    buildTypes {
        release {
            optimization {
                enable = true      // code + resource optimisation in one switch
            }
        }
    }
}
```

```kotlin
// app/build.gradle.kts — legacy DSL, still supported and still what most repos run
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(
                // proguard-android.txt is gone in AGP 9.0+: it contained -dontoptimize.
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro",
            )
        }
    }
}
```

```proguard
# src/main/keepRules/app-rules.keep  (AGP 9.3 source set)  — or app/proguard-rules.pro

# ── Reflection: this assumes DTO classes are otherwise reachable and Gson only needs
#    field names. If your adapter reflectively invokes a constructor, keep that exact
#    constructor too. Prefer generated adapters where possible.
-keepclassmembers class com.example.api.dto.** {
    <fields>;
}

# ── JNI: retain the matching class and native members, including their names.
#    Add allowobfuscation only when the native lookup does not depend on those names.
-keepclasseswithmembers,includedescriptorclasses class com.example.media.NativeDecoder {
    native <methods>;
}

# ── Keep reachability but allow renaming: the cheapest possible keep.
-keep,allowobfuscation,allowoptimization class com.example.plugin.PluginEntryPoint

# ── Strip debug logging in release. Only safe because these calls are pure.
-assumenosideeffects class android.util.Log {
    public static int v(...);
    public static int d(...);
}
-assumenosideeffects class timber.log.Timber$Tree {
    public void v(...);
    public void d(...);
}

# ── Optional dependency we never call on Android. Narrow, not `-dontwarn **`.
-dontwarn org.conscrypt.**
```

**"Debug works, release crashes" — the diagnosis playbook:**

1. **Reproduce on a minified build**, not debug. Add a `staging` build type with `initWith(getByName("release"))` + `isDebuggable = true` so you can attach a debugger to optimised code.
2. **Find the exact `mapping.txt`** for that `versionCode`. If it does not exist, stop — you cannot diagnose the crash, and that is the first process bug to fix.
3. **Retrace**: `retrace mapping.txt crash.txt` (supported Android Studio/AGP combinations can retrace Logcat automatically when the mapping is available).
4. **Classify the failure** from the retraced trace:

| Symptom | What R8 did | Narrowest fix |
|---|---|---|
| `ClassNotFoundException` / `NoClassDefFoundError` | The class was unreachable and removed | `-keep` the specific class, or fix the reflective lookup to a direct reference |
| `NoSuchMethodException` on a constructor | Reflective `newInstance()`; the `<init>` was removed | `-keepclassmembers class X { <init>(); }` |
| JSON fields all null | Field **names** were obfuscated; Gson matched nothing | `-keepclassmembers … { <fields>; }`, or switch to a codegen serialiser (kotlinx.serialization / Moshi codegen) and keep nothing |
| `UnsatisfiedLinkError` | The JNI-registered method was renamed or removed | `-keepclasseswithmembers … { native <methods>; }` |
| Missing drawable/layout at runtime only | The **resource** shrinker removed it (looked up via `getIdentifier()`) | `tools:keep` in `res/raw/keep.xml`, or use a direct `R.` reference |
| Works in your app, breaks after adding a library | The library's `consumerProguardFiles` rules are missing or wrong | File upstream; add the rule locally with a `TODO` and a link |

5. **Verify with the analyzer**: `./gradlew :app:analyzeReleaseR8Config` and check the new rule's impact. If a fix drops the optimisation score sharply, narrow it before merging.
6. **Add a regression test that runs on the minified variant.** A release-only bug that only users can find is a process failure, not an R8 failure.

### 6 · ⚠️ Caveats & gotchas
- `-dontwarn` silences a *warning* about a missing class; it does not provide the class. The crash still happens when that code path executes.
- `-keep class com.example.** { *; }` on your own model package can single-handedly halve your optimisation score.
- Archive the mapping from the exact release job. Reproducible inputs can produce the same mapping, but a later rebuild is not an acceptable recovery plan.
- Reflection-heavy libraries (older Gson, Retrofit converters using reflection, DI by reflection) force broad rules; prefer codegen alternatives so no rules are needed.
- Library authors must ship `consumerProguardFiles`; a library that requires app authors to write its keep rules is a defect (see `24-library-design-and-publishing.md`).
- Code/resource optimisation is not a secrecy control; embedded strings and credentials remain recoverable from a release APK.
- Enabling optimisation materially increases build time — that is why it belongs in release, not in the debug edit-compile-run loop.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "R8 runs after D8" | 🔴 They are alternatives. Non-optimised builds use **D8** (desugar + dex); optimised builds use **R8**, which dexes as its final phase |
| "R8 is just ProGuard with a new name" | ProGuard optimised JVM bytecode before a separate dexer; R8 is a single tool integrated with DEX generation and shipped with AGP |
| "Minify = obfuscate" | Obfuscation is one of four phases. Most of the size and startup win comes from shrinking and optimisation |
| "Keep rules are free — keep more to be safe" | Every kept member blocks inlining, merging and renaming for itself and often its transitive graph |
| "`-dontwarn` fixed my build" | It suppressed a diagnostic. The missing class is still missing at runtime |
| "Obfuscation is a security feature" | It raises the cost of casual reverse-engineering; it is not a security control (see `18-security-and-privacy.md`) |
| "I can regenerate `mapping.txt` later from the same commit" | You cannot rely on it. Archive it with the artefact |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Large reductions in DEX size and method count; smaller downloads and faster installs | Release builds diverge from debug builds, so a whole class of bugs is release-only |
| Optimisation (inlining, class merging) improves startup and reduces memory pressure | R8 is a significant slice of release build time |
| Integrated dexing removes an entire pipeline stage | Requires disciplined keep-rule hygiene, forever |
| `mapping.txt` + `retrace` + Logcat retracing make obfuscated crashes readable | Losing a mapping file makes a production crash undiagnosable |
| The Configuration Analyzer quantifies the cost of each rule | Third-party consumer rules you do not control can cap your scores |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| Enable optimisation for release and for a `staging` build you actually test | Shipping the first optimised build you ever produced |
| `-keepclassmembers` / `,allowobfuscation` / `-if` | `-keep class … { *; }` |
| Codegen serialisers (kotlinx.serialization, Moshi codegen) | Reflection-based JSON plus broad DTO keeps |
| `-assumenosideeffects` for pure logging calls | Applying it to anything that mutates state or whose arguments have effects |
| Keep debug builds un-minified | Enabling R8 in debug "for parity" — it destroys the edit-compile-run loop |
| Archive `mapping.txt` per release in CI | Relying on a local `build/` directory |

### 10 · 🔍 How to observe it
- `./gradlew :app:analyzeReleaseR8Config` → `app/build/reports/r8/r8-config-analyzer-release.html`: shrinking/optimisation/obfuscation scores, per-rule impact, subsumed rules.
- `build/outputs/mapping/<variant>/` — `mapping.txt`, `seeds.txt` (kept roots), `usage.txt` (removed code), `configuration.txt` (the fully merged rule set, including every library's consumer rules).
- `-whyareyoukeeping class com.example.Foo` in a rules file makes R8 print the retention path.
- `retrace mapping.txt stacktrace.txt`; supported Android Studio/AGP combinations can retrace Logcat automatically when the mapping is available.
- APK Analyzer: DEX method counts per package, before and after a rule change.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/app-optimization/enable-app-optimization>
- <https://developer.android.com/topic/performance/app-optimization/r8-configuration-analyzer>
- <https://developer.android.com/topic/performance/app-optimization/keep-rules-overview>
- <https://developer.android.com/topic/performance/app-optimization/add-keep-rules>
- <https://developer.android.com/topic/performance/app-optimization/keep-rules-best-practices>
- <https://developer.android.com/topic/performance/app-optimization/full-mode>
- <https://developer.android.com/topic/performance/app-optimization/global-options>
- <https://developer.android.com/topic/performance/app-optimization/test-and-troubleshoot-the-optimization>
- <https://developer.android.com/build/shrink-code>
- <https://developer.android.com/tools/retrace>

---

## Resource shrinking & non-transitive R classes

**In one line for the interview:** resource shrinking removes resources no reachable code references; non-transitive R classes — the default since AGP 8.0 — mean each module's `R` contains only *its own* resources, which shrinks R classes, speeds compilation and makes resource ownership explicit.

### 1 · In one line
Two independent wins: fewer resources in the artefact (shrinking) and smaller, module-local `R` classes that recompile far less often (non-transitive R).

### 2 · The problem it solves
**Resource bloat:** a dependency ships 40 drawables and you use two; without shrinking, all 40 are packaged. Resources are often a larger share of an APK than code.

**Transitive R classes:** historically every module's `R` class contained fields for its own resources *plus every resource of every dependency, transitively*. In a 100-module app the leaf modules' `R` classes contained tens of thousands of fields. Consequences: upstream resource changes altered many downstream `R` surfaces and widened compilation invalidation; `R` classes were a measurable chunk of DEX; and code could reference `R.string.something_from_a_module_you_never_declared`, creating invisible coupling.

### 3 · Why it was designed this way
Non-transitive R is the resource-level analogue of `implementation` vs `api`: it makes the compile-time surface reflect the **declared** dependency, not the transitive closure. That is what makes recompilation avoidance possible — if your `R` only holds your resources, adding a string to a distant module cannot invalidate your compilation. Resource shrinking is a separate, code-driven pass because a resource's reachability is determined by `R.*` references in code and by references from other resources.

### 4 · 🏗️ How it works internally

**Resource shrinking** runs alongside code shrinking:
1. R8 shrinks the code and reports which `R.<type>.<name>` constants remain referenced.
2. The resource shrinker builds a resource reference graph — code → resource, and resource → resource (a layout referencing a drawable, a style referencing a colour).
3. Resources unreachable from that graph are removed. In the default *safe* mode, a call to `Resources.getIdentifier()` anywhere in the code causes the shrinker to be conservative about name-based lookups; *strict* mode disables that leniency and requires you to declare dynamically-referenced resources explicitly.
4. `tools:keep` and `tools:discard` in `res/raw/keep.xml` override the graph's conclusions.

From AGP 8.12 an **optimised resource shrinker** was introduced (behind `android.r8.optimizedResourceShrinking`), and it became automatic when shrinking is enabled in **AGP 9.0**. It integrates code and resource reachability more closely than the legacy pipeline. With the AGP 9.3 `optimization { enable = true }` DSL, code and resource optimisation are controlled together.

**Non-transitive R** is `android.nonTransitiveRClass=true` in `gradle.properties` — the default since AGP 8.0. Each module compiles against an `R` containing only its own resources; to use another module's resource you must import its `R`:

```kotlin
import com.example.core.designsystem.R as DesignSystemR
```

The build-speed mechanism: with transitive R, module `A`'s `R.java` is a function of the entire upstream resource closure, so upstream resource changes alter `A`'s compile surface and can invalidate affected downstream compilation. Non-transitive R breaks that chain — the same ABI argument as `implementation` vs `api`, applied to resources.

### 5 · Example

```kotlin
// gradle.properties equivalents, expressed where they actually live:
//   android.nonTransitiveRClass=true      ← default since AGP 8.0
//   android.enableR8.fullMode=true        ← default; only set it to false to opt out

// app/build.gradle.kts — legacy DSL
android {
    buildTypes {
        release {
            isMinifyEnabled = true       // resource shrinking REQUIRES code shrinking
            isShrinkResources = true
        }
    }
}
```

```kotlin
// AGP 9.3+ equivalent: one switch for code and resources.
android {
    buildTypes {
        release {
            optimization { enable = true }
        }
    }
}
```

```xml
<!-- app/src/main/res/raw/keep.xml -->
<?xml version="1.0" encoding="utf-8"?>
<resources xmlns:tools="http://schemas.android.com/tools"
    tools:keep="@layout/remote_config_*,@drawable/ic_country_*"
    tools:discard="@layout/unused_debug_overlay"
    tools:shrinkMode="strict" />
```

```kotlin
// Non-transitive R: another module's resources need an explicit, aliased import.
import com.example.core.designsystem.R as DesignSystemR

@Composable
fun EmptyState() {
    Image(
        painter = painterResource(DesignSystemR.drawable.ic_empty_box),
        contentDescription = stringResource(R.string.feed_empty),   // this module's own R
    )
}
```

```kotlin
// The pattern that defeats resource shrinking — and its fix.
// 🔵 Dynamic lookup: the shrinker cannot prove which resources are used.
val id = resources.getIdentifier("ic_flag_$countryCode", "drawable", packageName)

// 🟢 Explicit map: every reference is a real R constant, so the graph is exact
//    and unused flags are still removed.
private val flags = mapOf(
    "GB" to R.drawable.ic_flag_gb,
    "IN" to R.drawable.ic_flag_in,
)
val id = flags[countryCode] ?: R.drawable.ic_flag_unknown
```

### 6 · ⚠️ Caveats & gotchas
- `isShrinkResources = true` without `isMinifyEnabled = true` is an error: the resource shrinker needs R8's reachability output.
- `Resources.getIdentifier()` is the classic cause of "works in debug, missing image in release". Prefer explicit maps; use `tools:keep` only when you truly cannot.
- `tools:keep` accepts wildcards (`@drawable/ic_country_*`) — use the narrowest pattern that covers the set.
- Strict shrink mode removes the leniency around dynamic lookups; enable it deliberately and test the whole app, not just the happy path.
- Migrating to non-transitive R is mechanical but wide: every cross-module resource reference needs an import. Android Studio has a refactoring for it; run it per module and commit separately.
- Resource shrinking can remove unused library resources, including unreachable strings. If a string resource ID remains reachable, its packaged locale variants remain; use `androidResources { localeFilters }` (formerly `resConfigs`) or App Bundle language splits to reduce the locale set.
- A resource referenced only from a library's XML that is itself unreachable will be removed; check `resources.txt` when a third-party UI disappears.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "Resource shrinking works on its own" | It requires code shrinking; it is driven by R8's reachability result |
| "Non-transitive R is an optimisation flag" | It is the **default** since AGP 8.0 and primarily a correctness/coupling change; the speed win follows from it |
| "`tools:shrinkMode="strict"` is always better" | It removes conservative handling of `getIdentifier()`; without `tools:keep` coverage it will delete resources you need |
| "The shrinker can remove an unused library string, so it also strips unwanted locales from a reachable string" | Reachability can remove the whole resource; locale filtering/language splits control which translations of a retained resource are packaged |
| "Non-transitive R broke my build" | It surfaced an undeclared dependency you were relying on transitively — that is the point |
| "Resource shrinking protects secrets" | It removes unreachable resources; it is not a confidentiality mechanism for values that remain packaged |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Removes unreachable resources — often a large share of APK size | Dynamic lookups silently break unless declared |
| Non-transitive R makes leaf-module `R` classes tiny and stable | One-time migration touching every cross-module resource reference |
| Upstream resource additions no longer invalidate downstream compilation | Requires explicit aliased imports, which some teams find noisy |
| Resource ownership becomes explicit and reviewable | Accidental transitive resource use now fails to compile — good, but it is work |
| Optimised shrinking (automatic with shrinking in AGP 9.0+) improves code/resource reachability and size | Another release-only behaviour difference to test |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| Enable resource shrinking on every release build | Shipping every drawable your dependencies ever added |
| Keep `android.nonTransitiveRClass=true` (the default) | Reverting it to avoid a migration — you re-acquire the coupling and the recompiles |
| Explicit `Map<String, Int>` of `R` constants | `getIdentifier()` plus a `tools:keep` wildcard |
| `tools:keep` with the narrowest wildcard that works | `tools:keep="@drawable/*"` |
| `localeFilters` / bundle language splits for locales | Expecting the resource shrinker to strip translations |

### 10 · 🔍 How to observe it
- `build/outputs/mapping/<variant>/resources.txt` lists every resource and whether it was kept or removed, with the reason.
- APK Analyzer → `res/` and `resources.arsc`, comparing a shrunk and un-shrunk build.
- `./gradlew :app:assembleRelease --info | Select-String -Pattern "shrink"` shows the shrinker's summary counts.
- Grep for `getIdentifier(` across the codebase — that is your list of shrink-hostile call sites.
- After a non-transitive migration, `./gradlew :feature:x:compileDebugKotlin` should no longer rebuild when an unrelated module adds a string; verify with a build scan A/B.

### 11 · 📚 References
- <https://developer.android.com/build/shrink-code>
- <https://developer.android.com/topic/performance/app-optimization/enable-app-optimization>
- <https://developer.android.com/build/configure-app-module>
- <https://developer.android.com/build/releases/gradle-plugin>

---

## Signing & Play App Signing

**In one line for the interview:** the signature is Android's identity for an app — the OS accepts an update only from the same signing identity or a valid rotation lineage — and Play App Signing splits that into an **upload key** you hold and an **app signing key** Google holds, so a compromised upload key is recoverable.

### 1 · In one line
APK signing establishes installed-app identity for updates, `signature` permissions, and shared user IDs; AAB signing authenticates the upload to Play, which signs generated APKs with the app signing key.

### 2 · The problem it solves
Android has no central authority validating app authenticity at install time; instead it pins on first install. That gives strong update integrity — nobody can push an update to your app without your key — but historically created a single point of catastrophic failure: lose the keystore or its password and you could never update the app again; you had to publish a new listing and lose every install and review. Play App Signing exists to remove that failure mode, and to let Google re-sign optimised per-device artefacts generated from your AAB.

### 3 · Why it was designed this way
The v1 (JAR) scheme signed *entries* in the ZIP, which meant the archive structure outside the signed entries was malleable and verification required decompressing every file — slow and historically exploitable. v2 protects the APK contents as a whole, excluding the APK Signing Block itself, making verification fast and detecting changes elsewhere in the file. v3 adds a rotation-capable proof-of-rotation structure so an app can change keys while proving continuity. v4 produces a separate signature file with a Merkle hash tree for platform/ADB incremental installation.

### 4 · 🏗️ How it works internally

| Scheme | Introduced | What it signs | What it protects | Notes |
|---|---|---|---|---|
| **v1 (JAR)** | Android 1.0 | Individual ZIP entries via `META-INF/*.SF`/`*.RSA` | Entry contents | Does not protect ZIP metadata or unsigned entries; slow to verify |
| **v2 (APK Signature Scheme v2)** | Android 7.0 | APK contents as a whole, with signatures stored in the APK Signing Block | All protected regions; the signing block itself is excluded from its own digest | Fast whole-APK verification |
| **v3** | Android 9 | Whole file **plus** a proof-of-rotation lineage | Same as v2, and enables **key rotation** with continuity | Old key signs the new key's certificate |
| **v3.1** | Android 13 | Rotation targeting specific SDK levels | Rotation without breaking older devices | Lets rotation apply only from a chosen API level |
| **v4** | Android 11 | A Merkle hash tree in a **separate `.apk.idsig`** | Enables platform/ADB incremental installation | Must be used alongside v2 or v3 |

**Play App Signing** splits the roles:

```mermaid
flowchart LR
  DEV["Developer<br/>upload key<br/>(you hold)"] -->|"signs AAB"| PLAY["Play Console<br/>verifies upload signature"]
  PLAY --> BUILD["Generates optimised per-device split APKs"]
  BUILD --> SIGN["Signs splits with app signing key<br/>(Google holds / you enrolled)"]
  SIGN --> DEV2["Device installs<br/>verifies against app signing key"]
```

Consequences that trip people up:
- The **certificate fingerprint apps see at runtime is the app signing key's**, not the upload key's. Anything registered by SHA-1/SHA-256 — Google Maps API keys, Firebase, App Links (`assetlinks.json`), OAuth clients, or Play Integrity — must use the **app signing** certificate, which Play Console displays.
- If your upload key is compromised or lost, you request a **key reset** from Google; installs are unaffected because the app signing key never changed. That is the entire value proposition.
- Rotating the *app signing* key (v3) is possible in Play but `signature`-level permissions, shared user IDs and some key-pinned integrations behave differently across the rotation boundary — plan it, don't discover it.

**Debug signing** uses `~/.android/debug.keystore` with the well-known password `android`, regenerated automatically. It is why a debug build installed over a release build fails with `INSTALL_FAILED_UPDATE_INCOMPATIBLE`: different signature, same package.

### 5 · Example

```kotlin
// app/build.gradle.kts — credentials come from the environment or a local, git-ignored file.
// 🔴 Never commit a keystore, a password, or this file's values.
val localSecrets: Provider<java.util.Properties> = providers
    .fileContents(layout.projectDirectory.file("keystore.properties"))
    .asText
    .map { text ->
        java.util.Properties().apply { load(text.reader()) }
    }

// A named environment read during configuration is tracked, but providers preserve
// laziness and allow CI values to win without reading the local file.
fun secret(env: String, key: String): Provider<String> =
    providers.environmentVariable(env)
        .orElse(
            localSecrets.map { properties ->
                requireNotNull(properties.getProperty(key)) {
                    "Missing $env and '$key' in keystore.properties"
                }
            },
        )

val storeFileProvider = secret("UPLOAD_STORE_FILE", "storeFile")
val storePasswordProvider = secret("UPLOAD_STORE_PASSWORD", "storePassword")
val keyAliasProvider = secret("UPLOAD_KEY_ALIAS", "keyAlias")
val keyPasswordProvider = secret("UPLOAD_KEY_PASSWORD", "keyPassword")

android {
    signingConfigs {
        create("release") {
            storeFile = rootProject.file(storeFileProvider.get())
            storePassword = storePasswordProvider.get()
            keyAlias = keyAliasProvider.get()
            keyPassword = keyPasswordProvider.get()

            enableV1Signing = false     // minSdk 24+ ⇒ v2-capable devices do not need v1
            enableV2Signing = true
            enableV3Signing = true
            enableV4Signing = true      // emits the companion signature for incremental install
        }
    }

    buildTypes {
        release {
            signingConfig = signingConfigs.getByName("release")
        }
    }
}
```

```bash
# Verify what a built artefact is actually signed with, and by which schemes.
apksigner verify --print-certs --verbose app-release.apk

# Typical output includes:
#   Verified using v1 scheme (JAR signing): false
#   Verified using v2 scheme (APK Signature Scheme v2): true
#   Verified using v3 scheme (APK Signature Scheme v3): true
#   Signer #1 certificate SHA-256 digest: 8f:3a:...
```

```text
.gitignore
  *.jks
  *.keystore
  keystore.properties
  local.properties
```

### 6 · ⚠️ Caveats & gotchas
- Registering the **upload** certificate fingerprint with Maps/Firebase/App Links is the single most common signing mistake — those integrations break only in production, where the app signing key is used.
- App Links (`assetlinks.json`) must list the app signing key's SHA-256, and Play Console can generate the file for you; a mismatch silently downgrades links to a disambiguation dialog.
- `enableV1Signing = true` on a `minSdk` of 24+ only adds size and verification cost.
- A keystore in CI must come from a secret store, be materialised to a temporary path for the build, and be deleted afterwards. Committing it "temporarily" puts it in Git history permanently.
- Rotating the app signing key does not update already-installed apps' pinned signature expectations for `signature`-permission peers; audit any app-to-app trust relationships first.
- `INSTALL_FAILED_UPDATE_INCOMPATIBLE` on a device almost always means "you built with a different key than what is installed" — uninstall first, or use a distinct `applicationIdSuffix` per build type so both can coexist.
- Losing the **upload** key is recoverable via Play support; losing the **app signing** key when you are *not* enrolled in Play App Signing is not.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "The key I upload with is the key users verify" | With Play App Signing, Google re-signs with the app signing key; runtime fingerprints are that key's |
| "Losing my keystore ends the app" | True only without Play App Signing. Enrolled apps can reset the upload key |
| "v2 is just a faster v1" | v2 signs the whole file, closing a class of tampering v1 permitted |
| "v4 replaces v2/v3" | v4 is an *additional* side-file signature for incremental install; it accompanies v2/v3 |
| "Signing proves the app is safe" | It proves *continuity of authorship*, nothing about behaviour |
| "Key rotation is a routine hygiene task" | v3 makes it possible; it still has real compatibility consequences and should be planned |

### 8 · ✅❌ Pros & cons
| ✅ Pros (Play App Signing) | ❌ Cons |
|---|---|
| Upload-key compromise is recoverable without losing the listing | Google holds the app signing key — a trust decision some organisations cannot make |
| Google can generate optimised, per-device signed splits from your AAB | Runtime fingerprints differ from your upload key, causing hard-to-diagnose integration bugs |
| Required for AAB distribution, which is required for Play | Local `bundletool`-built artefacts are signed differently from production ones |
| Supports key rotation and per-SDK rotation targeting | Rotation still requires auditing signature-level trust relationships |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| Enrol in Play App Signing | Holding the only copy of an unrecoverable app signing key |
| Read credentials from CI secrets / environment | Hardcoding them in `build.gradle.kts` or committing `keystore.properties` |
| Register the **app signing** SHA-256 with Maps/Firebase/App Links | Registering the upload certificate and debugging it in production |
| `enableV2/V3/V4Signing`, drop v1 for `minSdk ≥ 24` | Leaving v1 on out of habit |
| A distinct `applicationIdSuffix` for debug builds | Uninstalling the release build every time you want to debug |

### 10 · 🔍 How to observe it
- `apksigner verify --print-certs --verbose <apk>` — which schemes verify and which certificate signed it.
- `keytool -list -v -keystore upload.jks -alias upload` — fingerprints of your local key.
- Play Console → **Setup → App integrity** shows both the upload certificate and the app signing certificate fingerprints.
- `PackageManager.getPackageInfo(pkg, PackageManager.GET_SIGNING_CERTIFICATES)` on-device to see what the OS actually recorded.
- `adb install-multiple` failures with `INSTALL_FAILED_UPDATE_INCOMPATIBLE` in logcat confirm a key mismatch.

### 11 · 📚 References
- <https://developer.android.com/studio/publish/app-signing>
- <https://source.android.com/docs/security/features/apksigning>
- <https://developer.android.com/tools/apksigner>
- <https://developer.android.com/studio/publish/upload-bundle>

---

## App Bundles & split delivery

**In one line for the interview:** an AAB is not an installable artefact — it is a publishing format from which Play generates and signs the exact set of split APKs a given device needs, so users download only their ABI, their density and their language.

### 1 · In one line
Ship one AAB; Play emits a base APK plus configuration splits (ABI, density, language) and any feature splits, tailored per device.

### 2 · The problem it solves
A universal APK contains every ABI's native libraries, every density's drawables and every language's strings, and every device downloads all of it while using roughly one of each. On a large app that is a very significant share of the download for code and assets the device can never use. Larger downloads measurably reduce install conversion, and the alternative — hand-maintained APK splits with `versionCode` arithmetic per ABI — was error-prone and did not scale to density and language.

### 3 · Why it was designed this way
The key architectural move is **deferring artefact generation to the distributor**. Only Play knows the requesting device's ABI, density, SDK level and locales, so only Play can compute the minimal set. That requires Play to be able to sign what it generates, which is why AAB and Play App Signing are coupled. On-device, the split APK mechanism already existed in the platform (Android 5.0+ `PackageManager` supports multiple APKs for one package), so bundles reuse it rather than inventing a new install path.

### 4 · 🏗️ How it works internally

**AAB structure** (a ZIP, but with pre-compiled protobuf resources rather than a binary `resources.arsc`):

```text
app.aab
├── base/                 ← base module: the code and resources every device gets
│   ├── dex/
│   ├── res/  manifest/  assets/  lib/
│   └── root/
├── feature_camera/       ← dynamic feature module
├── BUNDLE-METADATA/      ← mapping.txt, native debug symbols, …
└── BundleConfig.pb       ← split dimensions, uncompressed globs, etc.
```

**What the device installs:**

| Split | Contains | Chosen by |
|---|---|---|
| **Base APK** | Core code and resources; always installed | Always |
| **Config split — ABI** | `lib/arm64-v8a/*.so` only | Device ABI |
| **Config split — density** | `drawable-xxhdpi` only | Device density bucket |
| **Config split — language** | `values-fr` strings only | Device (and, on Android 13+, per-app) locales |
| **Feature split** | An on-demand or install-time dynamic feature | Install-time condition or `SplitInstallManager` |

The device installs base + selected splits as one package; `PackageManager` treats them as a single app with one `applicationId`.

> 🔗 **Deep dive — Native `.so` packaging & 16 KB page alignment:** ABI splits deliver only the device's `lib/<abi>/*.so` slice (`arm64-v8a`, `armeabi-v7a`, `x86_64`), and AGP leaves uncompressed `.so` files page-aligned inside the split APK so the dynamic linker can `mmap()` them directly from disk without extracting a duplicate copy. On 64-bit devices booted with a 16 KB kernel (Android 15+ capable, and required by Google Play for submissions targeting API 35+), every 64-bit native ELF `LOAD` segment and uncompressed ZIP entry must be **16 KB aligned** (`-Wl,-z,max-page-size=16384`). See [29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) for CMake/AGP configuration, `llvm-objdump` verification, and prebuilt third-party `.so` audits.

**Play Feature Delivery** modes: `install-time` (delivered with the app, but separable), `conditional` (by country, SDK level or device feature), and `on-demand` (requested at runtime). On-demand requests go through `SplitInstallManager`, whose state machine is `PENDING → REQUIRES_USER_CONFIRMATION → DOWNLOADING → DOWNLOADED → INSTALLING → INSTALLED` (or `FAILED`/`CANCELED`). Before Android 10, newly installed splits are not visible to the running process without `SplitCompat.install(context)`; `SplitCompatApplication` does that for you.

**Play Asset Delivery** is the same idea for large assets, with three modes — `install-time`, `fast-follow` (downloaded right after install, in the background) and `on-demand` — replacing OBB expansion files and side-loaded asset downloads.

**The language-split gotcha.** With language splits enabled (the default), a locale offered by an in-app picker may not yet be installed. Before switching, either request that language through Play Feature Delivery (`SplitInstallRequest.Builder.addLanguage(Locale)`, or deferred language installation), or deliberately disable language splits and ship every supported locale:

```kotlin
android {
    bundle {
        language {
            // Users pick a language in-app; without this, the strings for
            // unselected languages are never delivered to the device.
            enableSplit = false
        }
    }
}
```

### 5 · Example

```kotlin
// app/build.gradle.kts
android {
    bundle {
        language { enableSplit = false }   // chosen strategy: ship all picker locales
        density  { enableSplit = true }
        abi      { enableSplit = true }
    }
}

dependencies {
    implementation(libs.play.feature.delivery.ktx)
}
```

```kotlin
// feature/camera/build.gradle.kts — an on-demand dynamic feature module.
plugins {
    alias(libs.plugins.android.dynamic.feature)
}

android {
    namespace = "com.example.feature.camera"
}

dependencies {
    implementation(project(":app"))    // dynamic features depend on the base module
}
```

```xml
<!-- feature/camera/src/main/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:dist="http://schemas.android.com/apk/distribution">

    <dist:module dist:title="@string/feature_camera_title">
        <dist:delivery>
            <dist:on-demand />
        </dist:delivery>
        <dist:fusing dist:include="true" />   <!-- included in pre-Lollipop multi-APK fusing -->
    </dist:module>
</manifest>
```

```kotlin
// Requesting the module at runtime. The Activity/Fragment registers this launcher.
class CameraLauncher(
    context: Context,
    private val confirmationLauncher: ActivityResultLauncher<IntentSenderRequest>,
) {

    private val appContext = context.applicationContext
    private val manager = SplitInstallManagerFactory.create(appContext)
    private var activeListener: SplitInstallStateUpdatedListener? = null

    fun dispose() {
        activeListener?.let(manager::unregisterListener)
        activeListener = null
    }

    fun ensureCameraInstalled(
        onReady: () -> Unit,
        onFailure: (status: Int, errorCode: Int) -> Unit,
    ) {
        dispose()
        if ("camera" in manager.installedModules) {
            onReady()
            return
        }

        val request = SplitInstallRequest.newBuilder()
            .addModule("camera")
            .build()

        var sessionId: Int? = null
        var confirmationLaunched = false
        lateinit var listener: SplitInstallStateUpdatedListener

        fun finish(state: SplitInstallSessionState, ready: Boolean) {
            manager.unregisterListener(listener)
            activeListener = null
            if (ready) {
                // Required below Android 10 so the new code/resources are visible now.
                SplitCompat.install(appContext)
                onReady()
            } else {
                onFailure(state.status(), state.errorCode())
            }
        }

        listener = SplitInstallStateUpdatedListener { state ->
            if (state.sessionId() != sessionId) return@SplitInstallStateUpdatedListener

            when (state.status()) {
                SplitInstallSessionStatus.REQUIRES_USER_CONFIRMATION -> {
                    if (!confirmationLaunched) {
                        confirmationLaunched = true
                        val started = manager.startConfirmationDialogForResult(
                            state,
                            confirmationLauncher,
                        )
                        if (!started) {
                            manager.cancelInstall(state.sessionId())
                            finish(state, ready = false)
                        }
                    }
                }
                SplitInstallSessionStatus.INSTALLED -> finish(state, ready = true)
                SplitInstallSessionStatus.FAILED,
                SplitInstallSessionStatus.CANCELED -> finish(state, ready = false)
                else -> Unit
            }
        }
        activeListener = listener
        manager.registerListener(listener)

        manager.startInstall(request)
            .addOnSuccessListener { sessionId = it }
            .addOnFailureListener { error ->
                manager.unregisterListener(listener)
                activeListener = null
                onFailure(
                    SplitInstallSessionStatus.FAILED,
                    (error as? SplitInstallException)?.errorCode ?: -1,
                )
            }
    }

}
```

```bash
# Local AAB testing — the only honest way to test what users actually install.

# 1. Build the bundle.
./gradlew :app:bundleRelease

# 2. Generate the exact split set for the connected device, then install it.
bundletool build-apks \
  --bundle=app/build/outputs/bundle/release/app-release.aab \
  --output=app-release.apks \
  --connected-device \
  --ks=upload.jks --ks-key-alias=upload
bundletool install-apks --apks=app-release.apks

# 3. Inspect the per-device download size Play will report.
bundletool get-size total --apks=app-release.apks --dimensions=ABI,SDK,LANGUAGE

# 4. A universal APK — for CI instrumentation, sideloading and QA only, never for users.
bundletool build-apks --bundle=app-release.aab --output=universal.apks --mode=universal
```

### 6 · ⚠️ Caveats & gotchas
- An in-app language picker must coordinate with delivery: request a missing locale before switching, or disable language splits and accept the larger base install.
- Testing only a universal APK means you never exercise the split path; missing resources and `SplitCompat` bugs appear only for real users.
- Below Android 10, code and resources from a newly installed split are invisible to the running process until `SplitCompat.install()` runs — hence `SplitCompatApplication`.
- On-demand modules can fail: no network, insufficient storage, user declines the confirmation dialog. Every `SplitInstallManager` call site needs a real fallback UI, not a crash.
- Unregister the install listener on every terminal/start-failure path and from the owner's lifecycle (`dispose()` above) so callbacks do not outlive their UI owner.
- Dynamic features increase build complexity substantially and change how R8 partitions code; measure whether the saved bytes justify it before adding one.
- Play enforces a download-size cap for the base + install-time splits a device receives; exceeding it forces content into on-demand modules or Play Asset Delivery.
- `bundletool` must sign installable APKs; if signing options are omitted it attempts to use a debug key. Either way, a local `.apks` is not signed with Play's app signing key and is not byte-identical to production.
- `dist:fusing` matters only for pre-Lollipop multi-APK generation — irrelevant at modern `minSdk` values, but still present in templates.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "An AAB is a new kind of APK you can install" | It is a publishing format. `bundletool` or Play must generate installable APKs from it |
| "Splits are a Play feature" | Split APK installation is a **platform** feature since Android 5.0; Play automates generation |
| "Language splits are always a win" | An in-app picker must request missing language resources before switching, or disable `language.enableSplit` |
| "Dynamic features shrink the app" | They defer part of it. Total delivered bytes can grow; the win is time-to-first-use |
| "Universal APK ≈ what users get" | It is the union of all splits; users receive a small subset |
| "`SplitCompat` is legacy boilerplate" | It is still required below Android 10 for the current process to see a freshly installed split |
| "Play Asset Delivery is just OBB with a new name" | It has three delivery modes, per-asset-pack targeting and no 2 GB OBB file management |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Users download only their ABI, density and languages — a large real-world size reduction | Requires Play App Signing; Google generates and signs the delivered artefacts |
| One artefact to publish instead of hand-maintained per-ABI APKs with `versionCode` arithmetic | Local testing needs `bundletool`, so the "just install the APK" loop gets longer |
| Feature Delivery lets rarely-used features cost nothing at install time | On-demand install introduces failure states and `SplitCompat` requirements |
| Play Asset Delivery removes OBB management for large assets | Asset packs have their own size limits and delivery-mode semantics to learn |
| `get-size total` gives an accurate per-device size budget in CI | Split-only bugs are invisible if you test universal APKs |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| Publish an AAB (required by Play) | Publishing a universal APK |
| Request picker-selected locales with Play Feature Delivery, or set `language { enableSplit = false }` | Switching to a locale whose resources are not installed |
| `bundletool build-apks --connected-device` for QA | Testing only `assembleRelease` output |
| A dynamic feature for a genuinely rare, heavy feature | Splitting the app because modularisation "should" map to features |
| Play Asset Delivery for large media | OBB files or a bespoke post-install downloader |
| Universal APK for CI instrumentation and sideload QA | Distributing it to users |

### 10 · 🔍 How to observe it
- `bundletool get-size total --apks=… --dimensions=ABI,SDK,LANGUAGE` — the size matrix Play will report.
- `bundletool build-apks --connected-device` then unzip the `.apks` to see exactly which splits your device gets.
- `adb shell pm path <applicationId>` on a device lists **every** installed split path — the clearest proof of how the app is composed.
- Play Console → **App bundle explorer** shows delivered size per device configuration and the exact splits generated.
- `manager.installedModules` and `SplitInstallSessionState.status()` logging for on-demand flows.
- APK Analyzer opens `.aab` files directly for per-module inspection.

### 11 · 📚 References
- <https://developer.android.com/guide/app-bundle>
- <https://developer.android.com/tools/bundletool>
- <https://developer.android.com/guide/playcore/feature-delivery>
- <https://developer.android.com/guide/playcore/feature-delivery/on-demand>
- <https://developer.android.com/guide/playcore/asset-delivery>
- <https://developer.android.com/reference/com/google/android/play/core/splitinstall/SplitInstallManager>
- <https://developer.android.com/reference/com/google/android/play/core/splitcompat/SplitCompat>
- <https://developer.android.com/guide/topics/resources/app-languages>
- Cross-chapter: [29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) for ABI splits, `.so` alignment, and Google Play's 16 KB page-size mandate.

---

## Lint, ktlint & static analysis

**In one line for the interview:** Android Lint is a UAST/PSI-based analyser that understands the *Android* API surface and resource model — which is why it catches things a generic Kotlin linter never can — and the rest of the stack (ktlint, Spotless, detekt, Konsist, dependency analysis) covers formatting, complexity, architecture and dependency hygiene, each at a different point in the loop.

### 1 · In one line
Lint answers "is this Android-correct?"; ktlint/Spotless answer "is this formatted?"; detekt answers "is this well-structured?"; Konsist/ArchUnit answer "does this respect our architecture?"; dependency analysis answers "are our build files honest?".

### 2 · The problem it solves
Whole classes of Android defects are invisible to the compiler: calling an API above `minSdk`, leaking a `Context` in a static field, a missing `@RequiresPermission`, an unclosed `Cursor`, a hardcoded string that blocks localisation, a `WakeLock` never released, an obsolete `AndroidManifest` element. These compile fine and fail on some devices, in some locales, or in production. Meanwhile, review time spent on formatting and import order is time not spent on design. Static analysis moves both categories from "hopefully caught in review" to "mechanically enforced in CI".

### 3 · Why it was designed this way
Lint runs on **UAST** (Unified AST) rather than bytecode so that a single detector can analyse Java and Kotlin uniformly, and so it can run early — before compilation completes — and see source-level constructs (annotations, resource references, XML) that bytecode has already erased. It needs the resource model and the merged manifest, which is why it is an AGP task rather than a standalone tool. Baselines exist because retrofitting analysis to a large legacy codebase otherwise produces thousands of failures and gets switched off; a baseline lets you stop the bleeding without a big-bang cleanup.

### 4 · 🏗️ How it works internally

**Lint's object model:**

| Concept | Role |
|---|---|
| `Issue` | The *definition*: id, brief and explanation text, category, priority, default `Severity`, and the `Implementation` (which `Detector` and which `Scope`) |
| `Detector` | The analysis logic. Implements one or more scanner interfaces |
| `SourceCodeScanner` | Visits Kotlin/Java via UAST — `getApplicableMethodNames()`, `visitMethodCall()`, `getApplicableUastTypes()`, `createUastHandler()` |
| `XmlScanner` | Visits layouts, manifests and resource XML |
| `GradleScanner` | Visits `build.gradle`/`build.gradle.kts` DSL values |
| `ResourceFolderScanner`, `ClassScanner`, `BinaryResourceScanner` | Resource folders, bytecode, binary resources |
| `IssueRegistry` | Publishes a list of `Issue`s plus `api`/`minApi` version fields; its class is named by the lint JAR's `Lint-Registry-v2` manifest attribute |
| `JavaContext` / `XmlContext` | Gives the detector the current file, the `evaluator` (type resolution), and `report()` |
| `LintFix` | An optional automatic fix (replace, set attribute, compose several) |
| `Severity` | `FATAL` (fails release builds), `ERROR`, `WARNING`, `INFORMATIONAL`, `IGNORE` |

`Scope` matters for performance: a detector declaring `Scope.JAVA_FILE_SCOPE` can run per-file and incrementally in the IDE; one declaring `Scope.ALL_JAVA_FILES` forces a whole-project analysis.

**Suppression precedence**, narrowest first: `@Suppress("LintId")` / `tools:ignore="LintId"` at the element → `lint.xml` in the module → `lint.xml` at the root → the `lint {}` DSL → the baseline file.

**`lintChecks` vs `lintPublish`** — the distinction library authors get wrong:

| Configuration | Effect |
|---|---|
| `lintChecks(project(":lint-rules"))` | Rules run when **this** project is analysed. They are *not* shipped to consumers |
| `lintPublish(project(":lint-rules"))` | The rules are packaged into the AAR's `lint.jar` and run in **consumer** projects |

**The wider toolchain and where each belongs:**

| Tool | Analyses | Auto-fix | Needs compilation | Natural home |
|---|---|---|---|---|
| **Android Lint** | Android correctness: API levels, resources, manifest, security, i18n | Some (`LintFix`) | Needs the AGP model | CI + IDE |
| **ktlint** | Formatting and the official Kotlin style, driven by `.editorconfig` | ✅ `ktlintFormat` | ❌ | Pre-commit + CI |
| **Spotless** | Multi-language formatting, licence headers; wraps ktlint | ✅ `spotlessApply` | ❌ | Pre-commit + CI (`ratchetFrom`) |
| **detekt** | Complexity, code smells, potential bugs; far deeper **with type resolution** | Some | Type resolution needs the classpath | CI |
| **Konsist / ArchUnit** | Architecture rules expressed as *tests* | ❌ | ✅ (they are tests) | Unit-test task |
| **dependency-analysis-gradle-plugin** | Unused, undeclared and misdeclared (`api`/`implementation`) dependencies | Advice output | ✅ | CI, weekly |
| **dependency-guard** | Records a checked-in resolved-dependency baseline and fails when the resolved set changes unexpectedly | Baseline regeneration | ✅ | CI on every PR |

**`ratchetFrom`** is Spotless's answer to legacy codebases: it only checks files that differ from a given Git ref (`ratchetFrom = "origin/main"`), so new and modified code is held to the standard while untouched files are left alone — the same philosophy as a lint baseline, but without a file to maintain.

**detekt with type resolution** is a different tool from detekt without it. The Gradle plugin's generated JVM/Android tasks (`detektMain`, `detekt<Variant>`) supply the compilation classpath; the plain `detekt` task does not. A custom `Detekt` task must set both `classpath` and `jvmTarget` itself, or type-dependent rules are skipped.

### 5 · Example

```kotlin
// build-logic/convention/src/main/kotlin/StaticAnalysisConventionPlugin.kt
class StaticAnalysisConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        pluginManager.apply("com.diffplug.spotless")
        pluginManager.apply("io.gitlab.arturbosch.detekt")

        extensions.configure<SpotlessExtension> {
            // Only enforce on code that differs from main: a legacy codebase stays green
            // while every new or touched file is held to the standard.
            ratchetFrom("origin/main")

            kotlin {
                target("src/**/*.kt")
                ktlint()                       // reads .editorconfig
                trimTrailingWhitespace()
                endWithNewline()
            }
            kotlinGradle {
                target("*.gradle.kts")
                ktlint()
            }
        }

        extensions.configure<DetektExtension> {
            config.setFrom(rootProject.file("config/detekt/detekt.yml"))
            baseline = rootProject.file("config/detekt/baseline.xml")
            parallel = true
        }

        // The generated detekt<Variant> tasks carry Android classpaths for type resolution.
        // This block configures their common JVM target and reports.
        tasks.withType<Detekt>().configureEach {
            jvmTarget = "17"
            reports {
                sarif.required.set(true)       // GitHub code scanning ingests SARIF
                html.required.set(true)
            }
        }
    }
}
```

```kotlin
// app/build.gradle.kts
android {
    lint {
        // 🔴 The two settings that make lint a gate rather than a report.
        abortOnError = true
        warningsAsErrors = true

        // Legacy debt: recorded once, never grows. Delete entries as you fix them.
        baseline = file("lint-baseline.xml")

        checkDependencies = true       // analyse library sources too, from :app
        sarifReport = true             // for CI code scanning
        disable += setOf("GradleDependency")   // noisy for a version-catalog repo
    }
}

dependencies {
    lintChecks(project(":lint-rules"))    // run here only
    // lintPublish(project(":lint-rules"))  // ship inside the AAR, for consumers
}
```

```xml
<!-- lint.xml — per-issue severity, scoped to paths where it matters -->
<?xml version="1.0" encoding="UTF-8"?>
<lint>
    <issue id="MissingTranslation" severity="error" />
    <issue id="HardcodedText" severity="error">
        <!-- Debug-only screens are never localised. -->
        <ignore path="**/src/debug/**" />
    </issue>
    <issue id="UnusedResources" severity="warning" />
    <issue id="StopShip" severity="fatal" />
</lint>
```

A custom rule — the concrete shape of `Issue` + `Detector` + `IssueRegistry`:

```kotlin
// lint-rules/src/main/kotlin/com/example/lint/BlockingCallInComposableDetector.kt
import com.android.tools.lint.client.api.IssueRegistry
import com.android.tools.lint.client.api.Vendor
import com.android.tools.lint.detector.api.*
import com.intellij.psi.PsiMethod
import org.jetbrains.uast.UCallExpression
import org.jetbrains.uast.UMethod
import org.jetbrains.uast.getParentOfType

class BlockingCallInComposableDetector : Detector(), SourceCodeScanner {

    override fun getApplicableMethodNames(): List<String> = listOf("runBlocking")

    override fun visitMethodCall(context: JavaContext, node: UCallExpression, method: PsiMethod) {
        val owner = method.containingClass?.qualifiedName ?: return
        val isCoroutinesBuilder =
            owner == "kotlinx.coroutines.BuildersKt" ||
                owner.startsWith("kotlinx.coroutines.BuildersKt__")
        if (!isCoroutinesBuilder) return

        val enclosing = node.getParentOfType(UMethod::class.java) ?: return
        val isComposable = enclosing.uAnnotations.any {
            it.qualifiedName == "androidx.compose.runtime.Composable"
        }
        if (!isComposable) return

        context.report(
            ISSUE,
            node,
            context.getLocation(node),
            "`runBlocking` inside a @Composable blocks the frame; " +
                "use a coroutine or Compose effect API without blocking composition",
        )
    }

    companion object {
        val ISSUE: Issue = Issue.create(
            id = "BlockingCallInComposable",
            briefDescription = "Blocking call inside a @Composable",
            explanation = """
                runBlocking blocks the thread performing composition. It can stall frame
                production or deadlock; use a non-blocking coroutine or Compose effect API.
            """.trimIndent(),
            category = Category.PERFORMANCE,
            priority = 8,
            severity = Severity.ERROR,
            implementation = Implementation(
                BlockingCallInComposableDetector::class.java,
                Scope.JAVA_FILE_SCOPE,      // per-file ⇒ runs incrementally in the IDE
            ),
        )
    }
}

class ExampleIssueRegistry : IssueRegistry() {
    override val issues: List<Issue> = listOf(BlockingCallInComposableDetector.ISSUE)
    override val api: Int = CURRENT_API
    override val minApi: Int = CURRENT_API
    override val vendor: Vendor = Vendor(
        vendorName = "Example",
        feedbackUrl = "https://github.com/example/app/issues",
    )
}
```

```kotlin
// A Konsist architecture rule, expressed as an ordinary unit test.
class ArchitectureTest {
    @Test
    fun `domain layer does not depend on Android`() {
        Konsist.scopeFromProject()
            .files
            .withPackage("com.example.domain..")
            .assertFalse { file -> file.imports.any { it.name.startsWith("android.") } }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- A baseline you never shrink becomes permanent debt. Track its line count in CI and require it to be non-increasing.
- `abortOnError = false` turns lint into a report nobody reads. If a rule is too noisy, disable that rule explicitly rather than the gate.
- `checkDependencies = true` makes `:app:lint` analyse library sources — thorough but much slower; usually a main-branch job, not a per-PR one.
- Lint's `api`/`CURRENT_API` version is tied to the AGP version; a custom rule compiled against a different lint API can fail to load with an opaque message.
- detekt without type resolution silently skips its most valuable rules — verify the classpath is wired, don't assume.
- ktlint and detekt formatting rules overlap and can fight; pick one formatter (usually ktlint via Spotless) and disable detekt's formatting ruleset.
- `lintPublish` ships your rules to every consumer of your library — a noisy or slow rule becomes *their* problem.
- Konsist/ArchUnit rules run as tests, so they only protect you if that test task is in the PR gate.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "Lint is a style checker" | It is an Android-semantics analyser: API levels, resources, manifest, security, i18n. Style is ktlint/Spotless's job |
| "detekt replaces Android Lint" | detekt knows nothing about the Android API surface, resources or the manifest |
| "A baseline fixes the problem" | It records it. Only shrinking the baseline fixes it |
| "`lintChecks` publishes my rules" | `lintChecks` is local-only; `lintPublish` packages them into the AAR |
| "Lint is only a bytecode analyser" | Source detectors use UAST/PSI; lint also scans XML/resources and can run bytecode scanners |
| "More rules is better" | Every rule that fires without being fixed trains people to ignore the report |
| "Formatting checks are bikeshedding" | Mechanised formatting removes the bikeshed from review entirely — that is the point |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Catches Android-specific defects the compiler cannot see | Full lint runs are slow, especially with `checkDependencies` |
| Custom rules mechanise team-specific conventions and prevent recurring review comments | Writing rules against UAST/PSI is a real learning curve, and the lint API is not stable across AGP versions |
| Baselines and `ratchetFrom` make adoption possible on legacy codebases | Both can become permanent shelters for debt |
| SARIF output integrates with GitHub code scanning | Yet another report format and CI wiring to maintain |
| Dependency analysis finds unused and misdeclared dependencies that directly cost build time | Its advice needs human judgement; applying it blindly breaks builds |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| `abortOnError = true` + `warningsAsErrors = true` in CI | A lint report nobody reads |
| A custom lint rule for a convention you have explained twice in review | Repeating the review comment forever |
| Spotless `ratchetFrom("origin/main")` on a legacy codebase | A big-bang reformat that destroys `git blame` |
| detekt **with** type resolution | detekt with defaults, believing the deep rules are running |
| Konsist/ArchUnit for layering rules | Hoping reviewers notice a `domain → android.*` import |
| `lintPublish` only for rules that genuinely help consumers | Shipping your internal conventions to every consumer of your library |
| `dependency-guard` on every PR | Discovering a transitive dependency change during a release |

### 10 · 🔍 How to observe it
- `./gradlew :app:lintRelease` → `app/build/reports/lint-results-release.html` (and `.sarif` / `.xml`).
- `./gradlew :app:updateLintBaseline` to regenerate; diff the file to see what you added.
- `./gradlew :app:lintDebug --info` prints per-detector timing — how you find the slow custom rule.
- `./gradlew detektDebug` (or another generated variant task) → `build/reports/detekt/`; the plain `detekt` task does not use type resolution.
- `./gradlew spotlessCheck` / `spotlessApply`; `./gradlew buildHealth` for the dependency-analysis report.
- `./gradlew dependencyGuard` and its baseline diff in the PR.

### 11 · 📚 References
- <https://developer.android.com/studio/write/lint>
- <https://googlesamples.github.io/android-custom-lint-rules/>
- <https://github.com/pinterest/ktlint>
- <https://ktlint.github.io/>
- <https://github.com/diffplug/spotless>
- <https://detekt.dev/>
- <https://github.com/detekt/detekt>
- <https://github.com/LemonAppDev/konsist>
- <https://github.com/autonomousapps/dependency-analysis-gradle-plugin>
- <https://github.com/dropbox/dependency-guard>

---

## CI/CD

**In one line for the interview:** CI for Android is a tiered pipeline — cheap, fast checks on every PR; expensive, exhaustive checks on `main`; signing and distribution only on release — and its single biggest performance lever is a correctly configured **remote build cache** plus a read-only Gradle cache on PR runners.

> 🚀 **Full end-to-end pipeline guide:** This section covers how Gradle caches, task tiering, and sharding behave inside CI. For complete production **GitHub Actions YAML workflows**, **Declarative `Jenkinsfile` pipelines**, **KVM / Gradle Managed Device matrix sharding**, **Fastlane & Gradle Play Publisher** track automation, and **staged rollout circuit-breakers**, go to [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md).

### 1 · In one line
Match the cost of each check to the frequency of the trigger, and make the remote cache do the work the runner would otherwise repeat.

### 2 · The problem it solves
A naive Android pipeline runs `./gradlew build connectedCheck` on every push, takes 45 minutes, has no cache, and flakes on emulators — so people stop reading it and start merging on red. The problem is not "run more checks", it is *scheduling*: which checks must gate a merge, which can run after merge, and which only matter at release. Simultaneously, hosted CI runners usually start without a warm daemon, Gradle User Home, or `build/` directory, so without deliberate cache configuration every run does the maximum possible work.

### 3 · Why it was designed this way
`gradle/actions/setup-gradle` exists because caching Gradle correctly is subtle: the daemon must be stopped before writable cache state is saved, and Gradle User Home contains stores with different reuse/cleanup characteristics. Its default read-only policy for non-default branches encodes a useful rule: **`main` writes the action cache, PRs read it**, avoiding untrusted and low-value cache writes.

### 4 · 🏗️ How it works internally

**Tiering — what runs where:**

| Trigger | Runs | Target | Rationale |
|---|---|---|---|
| **Every PR** | assemble debug, unit tests (affected modules), lint, Spotless/detekt, dependency-guard | < 10 min | Must be fast enough that people wait for it |
| **PR (larger)** | Screenshot tests, Gradle Managed Device smoke tests, `:app:assembleRelease` | < 25 min | Catches release-only and UI regressions before merge |
| **Merge to `main`** | Full unit + instrumentation matrix, `lint` with `checkDependencies`, baseline profile generation, **writes the build cache** | Unbounded-ish | The only writer of the shared cache |
| **Nightly** | Full device matrix on Firebase Test Lab, dependency updates, `buildHealth`, benchmark suite | Overnight | Expensive, non-blocking |
| **Release tag** | `bundleRelease`, sign, archive `mapping.txt` + `.aab`, upload to Play internal track | Gated on `main` green | The only job with signing secrets |

**Caching layers in CI, and what each buys:**

| Layer | Mechanism | Effect when warm |
|---|---|---|
| Dependency cache | The supported Gradle User Home subset cached by `setup-gradle`, including dependency artifacts | Avoids downloads for restored entries |
| Local build cache | `~/.gradle/caches/build-cache-1`, included by `setup-gradle` | Can restore task outputs across jobs/runners that share an action cache entry |
| **Remote build cache** | An HTTP cache node, or Develocity | The big one: PR runners *download* task outputs that `main` already produced |
| Configuration cache | `<root>/.gradle/configuration-cache`, persisted by `setup-gradle` only with a cache encryption key | Can skip configuration on compatible restored entries; fork PRs cannot access the secret key |
| Kotlin/KSP incremental state | `build/` | Useless on ephemeral runners; do not try to cache `build/` |

> 🔴 **Never cache the `build/` directory across CI runs.** It is machine- and path-sensitive, and a stale `build/` produces failures that are impossible to reproduce locally. Cache the *build cache*, not build *outputs*.

**Sharding.** Test time on a monorepo is dominated by the largest module, so shard by module or by test class, not by file count. `--tests` filters plus a matrix job is the simplest approach; `./gradlew :feature:a:test :feature:b:test` per shard is more cache-friendly than a global `test` split.

**Device testing.** Gradle Managed Devices (GMD) let AGP provision, boot and tear down a declaratively defined emulator as part of the build (see `GradleManagedDevices.kt` in `nowinandroid`, which registers Pixel/API combinations and groups them). Firebase Test Lab runs on physical and virtual devices in Google's infrastructure and is the right tool for a wide device matrix and for pre-launch reports. GMD for the PR gate; Test Lab nightly.

### 5 · Example

```yaml
# .github/workflows/ci.yml
name: CI

on:
  pull_request:
  push:
    branches: [main]

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    env:
      # The cache server must also enforce writer credentials; this flag is not the trust boundary.
      GRADLE_CACHE_PUSH: ${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
    steps:
      - uses: actions/checkout@v6
        with:
          fetch-depth: 0          # Spotless ratchetFrom needs history

      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: 17

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v6
        with:
          # main writes the cache; PRs read it. Prevents concurrent PR jobs
          # from thrashing mutually-invalidating cache entries.
          cache-read-only: ${{ github.ref != 'refs/heads/main' }}
          # Required before setup-gradle will persist configuration-cache entries.
          # Fork PRs cannot read this secret, so they do not reuse those entries.
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}

      - name: Build and verify
        run: ./gradlew spotlessCheck detektDebug lintDebug testDebugUnitTest dependencyGuard :app:assembleRelease

      - name: Upload reports
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: reports
          path: |
            **/build/reports/**
            **/build/outputs/mapping/**

  instrumentation:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    strategy:
      fail-fast: false
      matrix:
        shard: [':feature:feed', ':feature:search', ':core:data']
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v6
        with:
          cache-read-only: true
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}

      - name: Enable KVM for hardware-accelerated emulation
        run: |
          echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666", OPTIONS+="static_node=kvm"' \
            | sudo tee /etc/udev/rules.d/99-kvm4all.rules
          sudo udevadm control --reload-rules && sudo udevadm trigger --name-match=kvm

      # Gradle Managed Device: AGP provisions, boots and tears down the emulator.
      - name: Instrumentation tests
        run: ./gradlew ${{ matrix.shard }}:pixel6Api31DebugAndroidTest
```

```kotlin
// settings.gradle.kts — the remote build cache, the single biggest CI lever.
val remoteCachePush = providers.environmentVariable("GRADLE_CACHE_PUSH")
    .map(String::toBoolean)
    .getOrElse(false)

buildCache {
    local {
        // setup-gradle can persist this supported Gradle User Home cache across jobs.
        isEnabled = true
    }
    remote<HttpBuildCache> {
        url = uri("https://cache.internal.example.com/cache/")
        isEnabled = true
        // 🔴 Only a trusted job with writer credentials sets this true.
        isPush = remoteCachePush
        credentials {
            username = providers.environmentVariable("GRADLE_CACHE_USER").orNull
            password = providers.environmentVariable("GRADLE_CACHE_PASSWORD").orNull
        }
    }
}
```

```kotlin
// A Gradle Managed Device definition for AGP 9.3.
android {
    testOptions {
        managedDevices {
            localDevices {
                create<ManagedVirtualDevice>("pixel6Api31") {
                    device = "Pixel 6"
                    apiLevel = 31
                    systemImageSource = "aosp"     // no Play Services ⇒ smaller, faster
                }
            }
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- Do not add `--no-daemon` reflexively. Let one daemon serve the job; on writable-cache jobs, `setup-gradle` stops it in the post-action before saving Gradle User Home state. One multi-task invocation also avoids repeated startup/configuration.
- Remote-cache writes from PR branches let unreviewed code populate a shared trust boundary; keep PRs read-only and give write credentials only to trusted jobs.
- A remote cache is useful only for correct, relocatable tasks: absolute paths in keys destroy cross-runner hits, while checkout paths embedded in outputs can restore wrong bytes even when the key matches.
- Emulator tests without KVM on GitHub-hosted Linux runners are extremely slow; the `udev` rule above is a standard way to grant the runner access.
- Signing secrets must exist only in the release workflow, gated by an environment with required reviewers — not in the PR workflow where any contributor's code runs.
- Archive `mapping.txt` **and** the `.aab` from the exact job that built them; even if a controlled rebuild is reproducible, regeneration is not a release-retention strategy.
- `fetch-depth: 0` is needed for `ratchetFrom` and for any git-based versioning, but slows checkout on large repos — set it only on the jobs that need it.
- `concurrency.cancel-in-progress` saves a lot of runner minutes, but do not enable it on the release workflow.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "Caching `build/` speeds up CI" | 🔴 It creates unreproducible failures. Cache the Gradle caches, never build outputs |
| "The configuration cache can never help hosted CI" | `setup-gradle` can persist it with `cache-encryption-key`; reuse still depends on compatible paths/inputs, and fork PRs cannot access the secret |
| "Every PR should run everything" | Tiering is what keeps the gate fast enough that people actually wait for it |
| "A remote cache is a micro-optimisation" | It is usually the single largest CI win, often turning a full build into mostly `FROM-CACHE` |
| "All CI jobs should push to the cache" | Only trusted branches should push, or the cache becomes a supply-chain surface |
| "Firebase Test Lab and GMD are alternatives" | Different tools: GMD for the fast reproducible gate, Test Lab for breadth and pre-launch reports |
| "`--no-daemon` is always right" | A daemon amortises startup within the job; `setup-gradle` stops it before saving writable Gradle User Home state |

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Tiering keeps the PR gate under ten minutes while `main` stays exhaustively checked | Two-tier pipelines mean some breakages are found after merge |
| A remote cache turns most CI work into downloads | Requires relocatable builds and a cache node to operate and secure |
| GMD makes device tests reproducible and defined in code | Emulators on hosted runners need KVM and are still the slowest part of the pipeline |
| Sharding scales test wall-clock down linearly | Shard boundaries need maintenance as modules grow |
| Build scans in CI make regressions diagnosable after the fact | Scans may expose environment details; use a private Develocity instance for closed source |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| `cache-read-only` for PRs, write from `main` only | Every job pushing to a shared cache |
| One `./gradlew` invocation with several tasks | Five separate invocations, each paying startup and configuration |
| `:app:assembleRelease` on PRs | Discovering an R8 or manifest-merger failure at release time |
| GMD for the PR gate, Test Lab nightly | A 40-device matrix blocking every PR |
| Archive `mapping.txt` as a build artefact | Relying on the runner's `build/` directory |
| Release signing in a protected environment | Secrets available to any PR workflow |

### 10 · 🔍 How to observe it
- Build scans from CI: the *Performance* tab shows configuration vs execution time and cache hit rates per task.
- `gradle/actions/setup-gradle` writes a job summary with cache hit/miss counts and Gradle invocation timings.
- Compare `FROM-CACHE` counts locally vs in CI (`./gradlew … --console=plain | Select-String "FROM-CACHE"`) — a large gap means non-relocatable inputs.
- `-Dorg.gradle.caching.debug=true` on one CI job to see exactly which key missed.
- Track the PR-gate p50 and p95 durations over time; that number, not any individual optimisation, is the goal.

### 11 · 📚 References
- <https://github.com/gradle/actions>
- <https://docs.gradle.org/9.5.0/userguide/build_cache.html>
- <https://developer.android.com/studio/test/gradle-managed-devices>
- <https://firebase.google.com/docs/test-lab>
- <https://github.com/android/nowinandroid>
- Cross-chapter: [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md) for end-to-end GitHub Actions, Jenkins, Fastlane/GPP, and rollout automation.

---

## A build-speed playbook

**In one line for the interview:** work the list in order of leverage — configuration cache and build cache first, then dependency-graph hygiene (`api` → `implementation`), then KAPT → KSP, then modularisation — and measure with a build scan after every step, because the bottleneck moves.

### 1 · In one line
An ordered, measurable checklist: fix what dominates the profile, re-measure, repeat — never optimise from intuition.

### 2 · The problem it solves
Build-speed work fails in two predictable ways: teams optimise the thing they most recently read about rather than the thing that dominates their profile, and they make several changes at once so no individual effect can be attributed. Both produce months of effort with no measurable improvement — and sometimes a regression, because a "speed" change like turning on parallel execution can expose a task that was never safe to run concurrently.

### 3 · Why it was designed this way
The ordering below is not arbitrary: each step either removes a *whole phase* of work (configuration cache removes configuration; build cache removes execution) or reduces the *blast radius* of a change (`implementation`, non-transitive R, KSP incrementality, modularisation). Phase removal is strictly higher leverage than blast-radius reduction, because it helps every build regardless of what changed. That is why the cheap flags come before the expensive refactors.

### 4 · 🏗️ How it works internally

**Step 0 — measure first.** Establish three numbers, each from a build scan or `--profile`:
1. **Forced cold-output build** — `./gradlew clean :app:assembleDebug --no-build-cache`. `clean` alone does not clear the build cache, so disable cache reads for this baseline.
2. **Incremental build** — touch one line in a leaf module's Kotlin file, rebuild. Your daily experience; this is the number that matters most.
3. **ABI-change build** — change a `public` function signature in a widely-depended-on module. Your worst *realistic* case.

Then work the list, re-measuring after each step.

| # | Change | Typical effort | Expected impact | Where it shows |
|---|---|---|---|---|
| 1 | Enable and measure `org.gradle.configuration-cache`, `org.gradle.caching`, and `org.gradle.parallel` **one at a time** | Minutes to enable, hours-to-weeks to fix the resulting problems | Configuration can be skipped on a hit; cacheable task execution can become `FROM-CACHE`; independent projects can run in parallel | Every build |
| 2 | Give the daemon a measured heap budget (for example, start near `-Xmx4g`, then profile) | Minutes | Removes GC thrash and daemon restarts without blindly oversizing the heap | Every build |
| 3 | Fix build-cache **misses/correctness bugs**: absolute paths, timestamps in `BuildConfig`, volatile version strings, invalid `@Input` file properties | Days | Turns a nominally-enabled cache into an actually-effective one | CI especially |
| 4 | Convert `api` → `implementation` everywhere it is not a genuine ABI export | Days; mechanical with `buildHealth` | The biggest structural lever: shrinks recompilation fan-out on every ABI change | ABI-change builds |
| 5 | Migrate KAPT → KSP | Days per processor family | Removes `kaptGenerateStubs` entirely; roughly 2× on annotation-heavy modules | Incremental builds |
| 6 | Ensure `android.nonTransitiveRClass=true` (default since AGP 8.0) | Hours, mechanical refactor | Narrows R-class invalidation to modules that directly compile against the changed resource owner | Incremental builds |
| 7 | Remove unused dependencies (`buildHealth`) | Hours | Less to resolve, less to compile against, smaller fan-out | Everything |
| 8 | Disable variants nobody builds (`beforeVariants { enable = false }`) | Hours | Fewer tasks to configure and run; faster sync | Configuration, sync |
| 9 | A **remote** build cache in CI, read-only for PRs | Days to stand up | PR builds become mostly downloads | CI |
| 10 | Keep unused build features (`buildConfig`, `resValues`, `aidl`, `renderScript`, `shaders`) disabled per module | Hours | Prevents unnecessary tasks when a plugin/convention would otherwise enable them; AGP 9.3 already defaults these features to `false` | Every build |
| 11 | Split a monolith into modules along dependency lines — **not** feature lines | Weeks to months | Enables parallelism and narrows recompilation; only pays off after 1–9 | Incremental builds |
| 12 | Convert eager `tasks.create`/`getByName`/`withType {}` to lazy `register`/`named`/`configureEach` in your own plugins | Days | Cuts configuration time on large multi-module builds | Configuration |
| 13 | Keep R8 and full lint off the debug loop | Minutes | R8 and `checkDependencies` lint are the two most expensive optional stages | Local iteration |

**Anti-patterns that look like optimisations:**
- `org.gradle.configuration-cache.problems=warn` left on permanently — Gradle may store entries despite reported problems; use it only while migrating.
- Bumping `org.gradle.workers.max` beyond the physical core count — more contention, not more throughput.
- Caching `build/` in CI — see the CI section.
- Adding modules "for build speed" while every module still uses `api` — you added coordination cost and kept the fan-out.

### 5 · Example

```properties
# gradle.properties — an example starting point; size the heap from measurements.

org.gradle.jvmargs=-Xmx4g -XX:+UseG1GC -Dfile.encoding=UTF-8
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
# Incubating in Gradle 9.5; enable only after plugin compatibility testing.
org.gradle.configuration-cache.parallel=true

# During migration only. Remove once the problem report is empty —
# warning mode may still store entries despite reported violations.
org.gradle.configuration-cache.problems=warn

android.useAndroidX=true
android.nonTransitiveRClass=true
```

```kotlin
// build-logic: keep unused build features disabled. These are already false by default
// in AGP 9.3; the explicit values are useful only if another convention enables them.
android {
    buildFeatures {
        buildConfig = false
        resValues = false
        aidl = false
        renderScript = false
        shaders = false
    }
}
```

```powershell
# The measurement loop. Change ONE thing, then run all three.
./gradlew clean :app:assembleDebug --no-build-cache --scan    # forced cold-output baseline
# Now edit one method body in Feed.kt without changing its public signature.
# Do not merely touch the timestamp: Gradle fingerprints file content.
./gradlew :app:assembleDebug --scan                            # incremental, non-ABI
./gradlew :app:assembleDebug --scan                            # no-op: should be ~all UP-TO-DATE
```

### 6 · ⚠️ Caveats & gotchas
- Changing several things at once makes attribution impossible. One change, one measurement, one commit.
- The no-op build is the most informative measurement: if `./gradlew assembleDebug` twice in a row does real work, something declares broken inputs or outputs — fix that before anything else.
- Local speed and CI speed have different bottlenecks: locally the daemon and incremental state are usually warm; hosted CI relies more heavily on restored configuration/local caches and the remote build cache.
- Enabling `org.gradle.parallel=true` can expose tasks that were never safe concurrently, especially in home-grown plugins that share mutable state.
- More heap is not monotonically better: an oversized heap lengthens GC pauses. Measure rather than doubling.
- Modularisation is the most expensive item on the list and the most frequently attempted first; without `implementation` hygiene it can make builds *slower* by adding module boundaries and configuration overhead.
- A build-speed win that makes builds non-reproducible (e.g. disabling a validation) is a regression wearing a costume.

### 7 · 🧠 Misconceptions
| Everyone believes | Actually |
|---|---|
| "Modularisation is the main build-speed fix" | It is item 11. Caching and `implementation` hygiene come first and cost far less |
| "More modules always means faster builds" | Each module adds configuration and coordination cost; the win comes from narrowed recompilation, which requires `implementation` |
| "A faster machine solves it" | It shortens the critical path but does not remove work the caches should be eliminating |
| "The clean build time is the metric" | The **incremental** build time is what developers actually experience dozens of times a day |
| "`--parallel` is free" | It is free only if your tasks are correctly declared and free of shared mutable state |
| "Turning off the configuration cache 'to be safe' is neutral" | You are paying full configuration on every build, forever |

### 8 · ✅❌ Pros & cons
| ✅ Pros (working the list in order) | ❌ Cons |
|---|---|
| Highest-leverage, lowest-cost changes land first | The early steps surface latent correctness bugs (undeclared inputs, shared state) that must be fixed |
| Each step is independently measurable and revertible | Discipline required: one change at a time is slower than a big bang, until the big bang fails |
| Most of the win comes from configuration, not refactoring | The remaining win needs structural work nobody wants to schedule |
| A build scan makes the argument for the expensive steps with data | Scan infrastructure (or Develocity) is itself a thing to run |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| Measure clean / incremental / ABI-change before changing anything | Enabling flags you read about and hoping |
| Fix cache misses before adding a remote cache | Standing up cache infrastructure that then misses anyway |
| `implementation` hygiene before modularisation | A six-month module split that does not narrow recompilation |
| KSP migration when `kaptGenerateStubs` is visible in the profile | Migrating because it is fashionable |
| Modularise when the profile shows a single module dominating | Modularising for architectural taste and calling it a build-speed project |
| Keep R8 and `checkDependencies` lint out of the local loop | "Parity with release" in the edit-compile-run cycle |

### 10 · 🔍 How to observe it
- `--scan` on every measurement; the *Performance* tab breaks down startup, configuration, dependency resolution, task execution and cache hits.
- `./gradlew :app:assembleDebug --profile` → `build/reports/profile/*.html` when scans are unavailable.
- Android Studio's **Build Analyzer** highlights the critical path, non-cacheable tasks, and plugins that dominate configuration.
- `-Dorg.gradle.caching.debug=true` for per-task cache key derivation.
- `./gradlew buildHealth` for unused and misdeclared dependencies.
- Track the team's p50 incremental build time as a metric over months; individual measurements are too noisy to manage by.

### 11 · 📚 References
- <https://docs.gradle.org/current/userguide/performance.html>
- <https://docs.gradle.org/current/userguide/build_cache.html>
- <https://docs.gradle.org/current/userguide/configuration_cache.html>
- <https://developer.android.com/build/optimize-your-build>
- <https://developer.android.com/studio/build/build-analyzer>
- <https://kotlinlang.org/docs/gradle-compilation-and-caches.html>

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| Gradle `Task` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) ✅ | a unit of work reified as an object with its parameters bound ahead of time, queued in a graph and executed later by someone else | Command = the `Task` instance · Parameters = `@Input`/`@InputFiles` properties bound at configuration time · Invoker = the task executor walking the DAG · Receiver = the `@TaskAction` method |
| `Provider<T>` / `Property<T>` | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) 🟡 (virtual proxy) | stands in for a value that may not exist yet and defers obtaining it until a consumer queries it, so dependencies can be wired first | Subject = the eventual `T` · Proxy = the `Provider` · Client = a task property or another provider · 🟡 because the proxy also carries **task dependency** information, which a canonical virtual proxy does not |
| Convention plugin (`Plugin<Project>`) | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡 | `apply()` fixes the configuration skeleton — apply plugins, set compile options, register tasks — while the module supplies only the variable parts | Template = `apply(target)` · Fixed steps = `pluginManager.apply(...)`, `configureKotlinAndroid(...)` · Hooks = the plugin's own `extensions.create(...)` DSL and per-module `dependencies { }` · Clients = every module applying the plugin. 🟡 because the hooks are DSL properties, not overridden methods |
| Plugin **extension** (`extensions.create<T>("name")`) | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) 🟡 | a mutable configuration object accumulated across the build script and read once, at task-registration or execution time | Builder = the extension instance · Director = the build script's `myPlugin { ... }` block · Product = the configured task graph. 🟡 because there is no explicit `build()`; Gradle reads the accumulated state |
| `AndroidComponentsExtension.onVariants` / `beforeVariants` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) 🟡 | AGP notifies registered callbacks as each variant is created, before its tasks exist | Subject = AGP's variant creation pipeline · Observers = the registered lambdas · Filter = `selector().withBuildType(...)` · 🟡 because observers may **mutate** the subject (`variantBuilder.enable = false`), which canonical Observer forbids |
| Variant-aware dependency resolution (attribute matching) | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | the consumer states required attributes and a pluggable matching/disambiguation algorithm selects one of several interchangeable producer variants | Context = the resolution engine · Strategies = `AttributeCompatibilityRule` / `AttributeDisambiguationRule` · Attributes = `Usage`, `BuildType`, `TargetJvmVersion` · Escape hatches = `matchingFallbacks`, `missingDimensionStrategy` |
| `ComponentMetadataRule` | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) 🟡 | wraps a published module's metadata and adds attributes, capabilities or dependencies without changing the artefact | Component = the published module metadata · Decorator = the rule · Client = the resolution engine, which sees only the decorated result |
| The build cache | Memoisation 🟡 — **not a GoF pattern** | a pure function (task inputs → outputs) whose results are keyed and reused. Naming it "Flyweight" or "Proxy" is wrong: nothing is shared between clients and nothing stands in for the subject | Key includes task/action implementations, Gradle/build-logic/plugin classpaths, input values/fingerprints, and output property names · Store = local `build-cache-1` or a remote HTTP node · Purity requirement = relocatable, deterministic outputs |
| R8 keep rules | [Interpreter](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#interpreter) 🟡 | a small declarative grammar (`-keep`, class/member specs, wildcards, modifiers) parsed into an AST that R8 evaluates against the program graph | Grammar = ProGuard rule syntax · Interpreter = R8's rule matcher · Context = the class hierarchy being shrunk · 🟡 because R8 compiles rules into matchers rather than walking an expression tree per node |
| Lint `Detector` over UAST | [Visitor](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#visitor) ✅ | the AST is a stable element hierarchy; new analyses are added as visitors without touching the node classes | Element hierarchy = UAST/PSI nodes · Visitor = `Detector` implementing `SourceCodeScanner`/`XmlScanner` · `accept` = lint's traversal calling `visitMethodCall`/`visitElement` · Registry = `IssueRegistry` publishing the visitors |
| `SymbolProcessorProvider` → `SymbolProcessor` | [Factory Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#factory-method) ✅ | KSP discovers providers and calls `create(environment)`; the provider decides which concrete processor to return | Creator = `SymbolProcessorProvider` · Factory method = `create(SymbolProcessorEnvironment)` · Product = `SymbolProcessor` · Client = KSP2 running through the Gradle plugin/Analysis API |
| Version catalog (`libs.versions.toml`) | Registry 🟡 (close to a [Service Locator](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md)) | a single named registry of coordinates that every module looks entries up in, with generated type-safe accessors instead of string keys | Registry = the `VersionCatalog` · Keys = catalog aliases · Clients = every `build.gradle.kts` · Note the usual Service Locator objection does not bite here: lookups are compile-time-checked accessors, not runtime string queries |
| `buildTypes { create("staging") { initWith(getByName("release")) } }` | [Prototype](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#prototype) ✅ | a new configuration object is produced by copying an existing configured instance rather than by re-specifying it | Prototype = the `release` build type · Clone operation = `initWith` · Product = the `staging` build type, then mutated |
| `SplitInstallManager` + `SplitInstallStateUpdatedListener` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) ✅ | the install session pushes state transitions to registered listeners until deregistered | Subject = the split-install session · Observers = registered listeners · Events = `PENDING`/`DOWNLOADING`/`INSTALLED`/`FAILED` · Subscription = `registerListener`/`unregisterListener` |
| `ObjectFactory` (`objects.property<T>()`, `objects.fileCollection()`) | **Not** GoF [Abstract Factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory) 🔵 despite the name | Abstract Factory creates **families of related products behind an abstract interface with interchangeable concrete factories**. `ObjectFactory` is a single injected service creating unrelated managed types; there is no product family and no alternative factory implementation to swap in | It is best described as a **managed-object service** (an injected service, like `ProviderFactory`, `ExecOperations`, `FileSystemOperations`). Calling it Abstract Factory in an interview is a common and detectable error |

---

## 🎤 Senior-level questions

**Q: Why does Gradle separate configuration time from execution time at all? Why not just run the build script top to bottom?**
> **A:** Because the *task graph must exist before any work happens*. Gradle needs to know the full set of tasks and their dependencies in order to compute what is up to date, what can run in parallel, what can be pulled from the cache, and what to skip when you ask for `:app:assembleDebug` rather than `build`. A top-to-bottom script cannot answer "is this needed?" before running it. The separation is what makes incremental builds, cache lookups and `--dry-run` possible at all. The direct consequence for you: anything you do at configuration time runs on **every** invocation of **every** task, so `System.getenv()`, file reads and shell-outs at configuration time are a tax on every build — which is exactly why the lazy `Provider` API and the configuration cache exist.

**Q: Why was the configuration cache designed to *reject* `Task.project` at execution time rather than just serialising the `Project` object?**
> **A:** Because `Project` is a live, mutable handle onto the entire build model — the plugin container, the task container, other projects, the file system, the daemon's state. Serialising it would mean serialising the whole build, and deserialising it would mean the "cached" state could diverge from reality in ways nobody could reason about. Worse, it would let a task at execution time *mutate* the model that the cached graph was derived from, invalidating the cache while using it. The restriction is what converts "the task graph is a pure function of the build configuration" from a hope into an enforced invariant. The migration path — inject `ProjectLayout`, `ProviderFactory`, `ExecOperations`, `ObjectFactory`, or capture values into `Property<T>` at configuration time — exists precisely so tasks can get what they actually needed from `Project` without the graph reference.

**Q: Why is `api` versus `implementation` such a high-leverage build-speed decision in a multi-module app?**
> **A:** Because it determines the **fan-out of compile-classpath invalidation**. If `:core:network` exposes OkHttp via `api`, OkHttp's ABI is visible on downstream compile classpaths, so an OkHttp ABI change can invalidate affected downstream compile tasks. With `implementation`, OkHttp remains on `:core:network`'s compile/runtime classpaths but off consumers' compile classpaths; downstream modules see only `:core:network`'s ABI. Kotlin/Java incremental compilation can still avoid source files unaffected by a changed ABI, so do not promise that every module or source file recompiles — the point is that `api` makes the potential blast radius much wider.

**Q: Explain what `tasks.register` gives you that `tasks.create` does not, and why it matters at 100 modules.**
> **A:** `register` is lazy: it records that a task *can* exist and returns a `TaskProvider`; its configuration block runs only when the task is realised (because it enters the graph or another caller forces it). `create` is eager: it instantiates and configures the task immediately during configuration. At 100 modules, eager creation can instantiate thousands of tasks that never run. The same distinction applies to `named` versus `getByName`, and `configureEach` versus eager collection configuration. Configuration avoidance reduces first-run configuration cost and the model Gradle may need to store; configuration-cache reuse can still work with eagerly created tasks.

**Q: A task is marked `@CacheableTask`, the cache is enabled, and CI still gets almost no cache hits from builds `main` produced. Diagnose it.**
> **A:** First establish which key ingredient differs; relocatability is common, not the only cause. (1) Run CI and a comparison build with `-Dorg.gradle.caching.debug=true` and diff key components. (2) Check file inputs for the correct normalisation (`RELATIVE`, `@Classpath`, or `@CompileClasspath`); missing/absolute path sensitivity prevents cross-checkout matches. (3) Fix file-like properties incorrectly annotated with `@Input` — current Gradle rejects them; use the appropriate file annotation. (4) Check declared volatile values such as timestamps, build numbers, or Git revisions. (5) Compare the task/action implementation and declared tool inputs: relevant AGP/Kotlin/plugin/JDK-toolchain drift can change a key. (6) Audit hidden environment reads and machine-specific/nondeterministic output; those may create wrong hits or downstream misses rather than changing the producer key.

**Q: Release builds crash with `NoSuchMethodException` on a constructor; debug is fine. Walk through your diagnosis.**
> **A:** Debug does not run R8, so this is an optimisation-related removal. (1) Reproduce on a minified build — add a `staging` build type with `initWith(getByName("release"))` and `isDebuggable = true` so a debugger can attach. (2) Locate the exact `mapping.txt` for that `versionCode`; if it does not exist, that process failure is the first thing to fix. (3) `retrace mapping.txt crash.txt` (or let Studio's Logcat retrace it). (4) The symptom — a missing *constructor*, not a missing class — means something reflectively calls `newInstance()`; R8 proved the constructor unreachable because no static call site referenced it. (5) Check `build/outputs/mapping/release/usage.txt` to confirm it was removed, and `configuration.txt` to see the full merged rule set including every library's consumer rules. (6) Fix narrowly: `-keepclassmembers class com.example.X { <init>(); }`, not `-keep class com.example.** { *; }`. (7) Verify with `./gradlew :app:analyzeReleaseR8Config` that the new rule did not tank the optimisation score. (8) Add a test that runs against the minified variant, because a release-only defect that only users can find is a pipeline gap, not an R8 bug.

**Q: Users in France report the app is in English even though they picked French in the in-app language picker. Where do you look?**
> **A:** App Bundle **language splits**. The selected locale may not be installed, so resource resolution falls back. Confirm with `adb shell pm path <applicationId>` and App bundle explorer. Then choose deliberately: request French through `SplitInstallRequest.Builder.addLanguage(Locale.FRENCH)` (or deferred language installation) before switching, or set `android { bundle { language { enableSplit = false } } }` to ship all supported locales in the base install. Runtime locale selection and delivery must be coordinated.

**Q: The build gets slower every sprint even though nobody changed the build scripts. What is happening and how do you attack it?**
> **A:** Growth. More modules, more dependencies, more annotation-processed code, more variants — each a small increment, none individually reviewable. Attack it with measurement, not intuition: establish three numbers (clean, incremental after a one-line non-ABI change, and after an ABI change) from build scans, then work the leverage order. Phase-removing changes first — configuration cache, build cache, and fixing the cache **misses** that make a nominally-enabled cache useless. Then blast-radius changes: `api` → `implementation` guided by `./gradlew buildHealth`, KAPT → KSP where `kaptGenerateStubs` shows in the profile, disabling unused build features and variants nobody builds. Modularisation is last, because it is the most expensive and pays nothing if the dependency declarations still create wide fan-out. Change one thing, re-measure, commit — and track the team's p50 incremental time as the metric, because single measurements are too noisy to manage by.

**Q: What exactly is in a build-cache key, and why does that list matter?**
> **A:** The task type and implementation classpath, attached action implementations, the Gradle distribution plus relevant `buildSrc`/plugin/build-script execution code, each declared scalar or nested input, each input file **fingerprint** (normalised per `@PathSensitivity`, `@Classpath`, or `@CompileClasspath`), and the *names* of output properties. The list matters because an undeclared input can create a **wrong hit**, while an over-specified or non-relocatable input creates misses. A Gradle upgrade broadly changes keys through the distribution classpath; an AGP/Kotlin/plugin upgrade changes the tasks whose implementation or declared tool inputs participate.

**Q: `buildSrc` and a `build-logic` composite build both let me share build logic. Why does everyone recommend the second?**
> **A:** `buildSrc` is an implicit build-script classpath dependency across the build, so a change broadly invalidates script configuration/recompilation. It does not guarantee that every task output is rebuilt; task keys change where the modified build logic participates in task/action implementations. An included build (`pluginManagement { includeBuild("build-logic") }`) is a normal composite participant with its own up-to-date/cache boundaries, and only applied plugin modules need be on a project's classpath. It can also be versioned or published later without changing the consumer-facing plugin IDs.

**Q: Why is KAPT slow in a way that "just use a faster machine" does not fix?**
> **A:** Because whenever KAPT processing runs it first generates Java stubs for **all** Kotlin sources so `javac` processors can consume Kotlin declarations through `javax.lang.model`. Compatible KAPT processors can participate in Gradle's isolating/aggregating incremental model, but they do not remove that stub phase. KSP removes Java-stub generation and lets processors read Kotlin symbols directly. Its `CodeGenerator.createNewFile(Dependencies(false, source), ...)` call declares source-to-output dependencies, enabling fine-grained invalidation for isolating outputs; aggregating outputs remain incremental but invalidate broadly.

**Q: How do you tell a genuine "up-to-date" from a task that simply lies about its inputs?**
> **A:** Run the same build twice with no changes. Tasks designed to be skippable should become `UP-TO-DATE`; lifecycle and side-effect tasks may legitimately execute. For an unexpected execution, run `./gradlew <task> --info` and read the changed-property reason; `-Dorg.gradle.caching.debug=true` shows fingerprints. The opposite failure — a task that reports up to date despite a meaningful change — means a hidden input. Gradle validation catches many annotation and output-overlap defects, and a task with no declared outputs cannot be up to date or restored from the build cache.

---

## ✅ Best practices checklist

- 🔴 Enable `org.gradle.caching=true`, `org.gradle.configuration-cache=true` and `org.gradle.parallel=true`, then fix the problems they surface. Leaving them off is a permanent tax.
- 🔴 Treat `org.gradle.configuration-cache.problems=warn` as a temporary migration setting. It may store entries despite reported violations; remove it once the report is clean.
- 🔴 Use `tasks.register` / `named` / `configureEach`, never `tasks.create` / `getByName` / `withType {}` with a configuration block, in any plugin you write.
- 🔴 Declare every task input and output with the right annotation, and use `@PathSensitive(RELATIVE)` when relative paths carry meaning and cross-checkout relocatability is required.
- 🔴 Never put a file-like value behind `@Input` — current Gradle rejects it. Use `@InputFile`/`@InputFiles`/`@InputDirectory` with the correct normalisation.
- 🔴 Never capture `Task.project` for use at execution time. Inject `ProjectLayout`, `ProviderFactory`, `ExecOperations`, `FileSystemOperations`, or capture values into `Property<T>` at configuration time.
- 🟠 Read environment/configuration values through providers and wire values that affect task output into declared task properties. A named direct read during configuration is tracked, but an action-time hidden read is not.
- 🔴 Keep build outputs deterministic: no timestamps, absolute checkout paths, or per-build numbers unless they are intentional declared inputs. Nondeterminism breaks reproducibility and can create wrong restored bytes or downstream misses.
- 🟠 Put shared build logic in a `build-logic` **included build**, not `buildSrc`. Any `buildSrc` change invalidates the whole build's script classpath.
- 🟠 Give every convention plugin a `GradleRunner` (TestKit) test that asserts both the first run's outcome and the second run's `UP_TO_DATE`/`FROM_CACHE`.
- 🔴 Hook AGP through `androidComponents.onVariants` / `beforeVariants`. Mutating `android.applicationVariants` is 🔵 legacy and configuration-cache hostile.
- 🔴 Centralise shared external coordinates in `libs.versions.toml`, and use `implementation` unless consumers genuinely need the dependency on their compile classpath.
- 🟠 Run `./gradlew buildHealth` periodically and act on the `api`/`implementation` advice — this is the highest-leverage structural change available to a multi-module app.
- 🟠 Prefer `platform()`/BOM constraints and `strictly` over blanket `force`; record a `because(...)` on every constraint so the next person knows whether it is still needed.
- 🔴 Migrate processors with supported KSP implementations; isolate any remaining KAPT-only processor because one KAPT processor keeps the module's stub-generation phase.
- 🟠 Keep the variant matrix small; disable combinations nobody ships with `beforeVariants { variantBuilder.enable = false }`.
- 🔴 Enable code and resource optimisation for release, and test a `staging` build type that mirrors release settings — do not let R8 differences reach users first.
- 🔴 Write the narrowest keep rules that work: `-keepclassmembers`, `-if`, `,allowobfuscation`, `,allowoptimization`. `-keep class com.example.** { *; }` is a size and startup regression.
- 🔴 Archive `mapping.txt` with every released artefact and upload it to Play Console and your crash reporter. Without the exact mapping, an obfuscated production trace cannot be reliably deobfuscated.
- 🟠 Run `./gradlew :app:analyzeReleaseR8Config` and treat a falling optimisation score as a review comment, not a curiosity.
- 🔴 Never commit a keystore, a signing password, or `keystore.properties`. Read them from CI secrets, and keep signing jobs in a protected environment.
- 🔴 Register the **app signing** certificate fingerprint — not the upload certificate — with Maps, Firebase, App Links and Play Integrity.
- 🔴 If your app has an in-app language picker, request missing language splits before switching or set `bundle { language { enableSplit = false } }`.
- 🟠 Test the real split set with `bundletool build-apks --connected-device` before release; a universal APK never exercises the split path.
- 🔴 Make lint a gate: `abortOnError = true`, `warningsAsErrors = true`, and a baseline whose size is required to be non-increasing.
- 🟠 Cache Gradle in CI with `gradle/actions/setup-gradle`, `cache-read-only` on PRs and cache writes only from `main`. Never cache the `build/` directory.
- 🟠 Measure clean, incremental and ABI-change build times with `--scan` before and after every build-speed change — one change at a time, or you cannot attribute the result.

---

**Previous:** [← 15 · Crashes, ANRs & Observability](15-crash-anr-and-observability.md) · **Index:** [README](README.md) · **Next:** [17 · Testing →](17-testing.md)
