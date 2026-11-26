# 27 · CI/CD, GitHub Actions, Jenkins & Release Automation

> Beginners treat CI/CD as **a script that runs `./gradlew build` on someone else's laptop**. In production, Android CI/CD is **a deterministic, cryptographically isolated release factory where cache keys, signing trust boundaries, emulator virtualization, and rollout circuit-breakers turn untrusted commits into reversible production deployments**. Every painful failure teams hit at scale—silent Linux `exit code 137` build kills, poisoned remote Gradle caches, two green PRs that break `main` together, Google Sign-In failing only on Play Store downloads, and "rollbacks" blocked by `INSTALL_FAILED_VERSION_DOWNGRADE`—traces directly to violating one of those factory boundaries.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[CI architecture & caches](#android-ci-architecture-gradle-daemons--remote-cache-integrity) ·
[GitHub Actions internals](#github-actions-for-android--internals-workflows--matrix-sharding) ·
[Jenkins for enterprise](#jenkins-for-enterprise-android--controlleragent-architecture-declarative-jenkinsfile--shared-libraries) ·
[Platform decision matrix](#github-actions-vs-jenkins-vs-bitrise--gitlab-ci--staff-decision-matrix) ·
[Signing & staged release trains](#signing-fastlane-gradle-play-publisher--staged-release-trains) ·
[End-to-end dry run](#step-by-step-end-to-end-release-dry-run) ·
[Patterns](#-design-patterns-in-play) ·
[Questions](#-senior-level-questions) ·
[Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Building an APK on your laptop is like cooking soup in your **home kitchen**: the stove is already warm, yesterday's chopped onions are still on the cutting board (`build/`), and your house keys sit right next to the cutting board (`debug.keystore`). Running production CI/CD is operating an **automated pharmaceutical bottling plant**:
> - **Cleanrooms (Ephemeral Runners):** Every batch starts in a freshly sterilized room so leftover powder from an experimental formula cannot contaminate the medicine going to hospitals.
> - **Barcode Vaults (Remote Build Cache):** Unvetted lab interns testing experimental formulas (**PR branches**) have **read-only** badge access to pull pre-verified ingredients by barcode, while only the certified master line (**post-merge `main`**) holds the key to stock new jars into the vault.
> - **Two Tamper Seals (Upload Key vs Play App Signing Key):** Your factory stamps the shipping crate with a **warehouse dispatch seal** (**Upload Key**) so the distributor knows the crate really came from you; the distributor then opens the crate, packs custom regional pill bottles (**split APKs**), and seals each bottle with the permanent **holographic pharmacy seal** (**App Signing Key**) that patients' devices inspect.
> - **Lot Numbers & Recall Gates (`versionCode` & Staged Rollout):** Once pills leave the pharmacy, you cannot reach into patients' cabinets and swap bottle `#412` back to `#411` (**Android forbids `versionCode` downgrades**). Instead, you ship to 1% of pharmacies first, watch hospital telemetry (**Play Vitals**), **halt** warehouse trucks if side effects spike, and ship a corrected lot `#413` (`versionCode + 1`).

Orient yourself in under a minute using this 6-row diagnostic compass:

| Question you are asking | Where the answer lives | The one rule to remember |
|---|---|---|
| **"Why did my CI build vanish with `exit code 137` and no stack trace?"** | [CI architecture & caches](#android-ci-architecture-gradle-daemons--remote-cache-integrity) | The **sum** of Gradle + Kotlin + R8 + emulator RAM exceeded the runner's Linux control group (`cgroup`) limit, triggering the kernel OOM-killer (`SIGKILL`). |
| **"Why did two green PRs break `main` the moment both merged?"** | [GitHub Actions internals](#github-actions-for-android--internals-workflows--matrix-sharding) | Branch status checks test `PR + old main`; only a **Merge Queue (`merge_group`)** tests `main + PR A + PR B` together before moving `main`. |
| **"Why are our emulators timing out on CI when they fly on laptops?"** | [GitHub Actions internals](#github-actions-for-android--internals-workflows--matrix-sharding) | Never boot multiple Android Virtual Devices (AVDs) on a 2–4 vCPU VM or run without `/dev/kvm`; shard `AndroidJUnitRunner` across **1 headless Automated Test Device (`aosp-atd`) emulator per matrix runner**. |
| **"Why did our Jenkins server run out of disk, leak a secret, or hang on port 5037?"** | [Jenkins for enterprise](#jenkins-for-enterprise-android--controlleragent-architecture-declarative-jenkinsfile--shared-libraries) | Never build on the Controller, pass secrets via single-quoted `sh '''...'''` env vars, and isolate `ANDROID_ADB_SERVER_PORT` + container network namespaces + workspace state on stateful agents. |
| **"Should our team stay on GitHub Actions, move to Bitrise, or stand up Jenkins?"** | [Platform decision matrix](#github-actions-vs-jenkins-vs-bitrise--gitlab-ci--staff-decision-matrix) | Default to managed CI until runner-minute spend or VPC/hardware constraints justify self-hosted runners (often Kubernetes Actions Runner Controller (`ARC`) before full Jenkins). |
| **"A bad release hit 5% on Google Play—how do we roll it back right now?"** | [Signing & staged release trains](#signing-fastlane-gradle-play-publisher--staged-release-trains) | **Halt** the rollout immediately to protect the remaining 95%; devices already on `N` cannot install `N - 1`, so ship a forward hotfix with `versionCode > N`. |

```mermaid
flowchart LR
    PR["1. Untrusted PR Push"] --> Check["2. Ephemeral Runner (Cache Read-Only)"]
    Check --> Shard["3. Lint + Unit + Sharded ATD Tests"]
    Shard --> Queue["4. Merge Queue (Speculative Merge)"]
    Queue --> Main["5. Main Branch (Cache Push Enabled)"]
    Main --> Tag["6. Protected Release Env (OIDC + Upload Key)"]
    Tag --> PlayInt["7. Play Internal Track (.aab + mapping.txt)"]
    PlayInt --> Staged["8. Staged Production (1% -> 5% -> 20% -> 100%)"]
    Staged --> Vitals["9. Play Vitals Watchdog (Crash / ANR Gate)"]
    Vitals -->|"Threshold Breached"| Halt["10. Auto-Halt + Hotfix (versionCode + 1)"]
```

---

## Precise definitions

Release-engineering incidents almost always start when two distinct concepts share one casual nickname in Slack. Lock down these thirteen distinctions before touching a YAML file or `Jenkinsfile`:

| Term | Plain-English meaning | Senior distinction / The trap to avoid |
|---|---|---|
| **Runner / Build Agent / Node** | The worker machine (VM, container, or physical Mac/Linux server) that checks out your repo and executes `./gradlew`. | GitHub Actions calls it a **Runner** (manageable on Kubernetes via **Actions Runner Controller, `ARC`**); Jenkins calls it an **Agent** (formerly slave) or **Node**. It is distinct from the control plane that schedules the job. |
| **Linux `cgroup` Limit vs Process `RSS`** | A **Linux control group (`cgroup`)** enforces a hard kernel ceiling on total container/VM RAM; **Resident Set Size (`RSS`)** is the physical RAM actually occupied by a process (Java heap + Metaspace + native C++/mmap buffers). | JVM `-Xmx` bounds only Java heap—when combined `RSS` across Gradle, Kotlin, R8, and test JVMs breaches the `cgroup` limit, the Linux OOM-killer sends `SIGKILL` (`exit code 137`) with zero Java stack trace. |
| **Ephemeral vs Persistent Stateful Agent** | An **ephemeral** agent boots from a clean image for **one** job and self-destructs; a **persistent** agent stays online and runs hundreds of jobs sequentially or in parallel slots. | Ephemeral agents sacrifice warm local disk (`~/.gradle`, `build/`) for **zero cross-build contamination**; persistent agents are fast out of the box but accumulate zombie daemons, stale `.lock` files, and disk bloat unless policed. |
| **Jenkins Controller vs Inbound / SSH Agent** | The **Controller** hosts the Jenkins web UI, parses `Jenkinsfile` pipelines, stores encrypted secrets, and schedules work; **Agents** connect inbound (WebSocket/JNLP) or via SSH to run actual shell steps. | Setting **Executors > 0** on the Controller lets any PR's `build.gradle.kts` execute arbitrary Kotlin on the same JVM and filesystem holding `$JENKINS_HOME/secrets/master.key`. Keep Controller executors at `0`. |
| **KVM Acceleration (`/dev/kvm`), GMD, ATD & FTL** | **Kernel-based Virtual Machine (`KVM`)** runs x86_64 guest instructions natively on host silicon; **Gradle Managed Devices (`GMD`)** lets AGP provision headless **Automated Test Devices (`ATD`, `aosp-atd`)**; **Firebase Test Lab (`FTL`)** runs tests on cloud-hosted physical OEM phones. | Without `/dev/kvm`, QEMU falls back to software emulation (12-minute boot timeouts). Use `aosp-atd` for fast functional UI tests, standard `aosp` or physical devices for Baseline Profiles, and `FTL` for Samsung/Xiaomi/Pixel OEM driver coverage. |
| **Gradle Wrapper (`gradlew`) Verification** | Checking the committed `gradle/wrapper/gradle-wrapper.jar` SHA-256 hash against Gradle's official published checksums before executing any build logic. | `gradle-wrapper.jar` is a binary blob checked into Git; a malicious PR can swap that JAR to steal secrets before your lint rules even load unless CI validates its checksum first. |
| **Local `UP-TO-DATE` vs Remote Build Cache (`FROM-CACHE`) vs Configuration Cache** | **`UP-TO-DATE`** skips a task because *this exact directory* already has matching input/output snapshots; **`FROM-CACHE`** downloads task outputs keyed by input hash; **Configuration Cache** skips evaluating `build.gradle.kts` by deserializing the task graph. | Ephemeral CI runners never start with `build/`, so **`UP-TO-DATE` never fires on the first invocation**—CI speed depends almost entirely on **`FROM-CACHE`** + **Configuration Cache**. (See [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md#precise-definitions).) |
| **Read-Only PR Cache vs Read-Write `main` Cache** | PR jobs pull pre-compiled outputs (`isPush = false`) from the shared cache server, while only trusted post-merge `main` builds upload new entries (`isPush = true`). | Letting untrusted PRs write to the shared remote cache lets an attacker or broken branch **poison task outputs** consumed by release builds if cache keys collide or inputs are under-declared. |
| **Upload Key vs Google Play App Signing Key** | The **Upload Key** signs the Android App Bundle (`.aab`) leaving your CI server to prove binary origin to Google Play; the **App Signing Key** lives inside Google's **Hardware Security Modules (`HSMs`)** and signs the split APKs installed on end-user phones. | If you compromise or lose the Upload Key, a Play Console admin can reset it in 24–48 hours. If you register the Upload Key's SHA-256 instead of the **App Signing Key's SHA-256** in Firebase/Maps/`assetlinks.json`, production auth and deep links fail silently. |
| **OIDC Workload Identity Federation (`WIF`)** | An **OpenID Connect (`OIDC`)** cryptographic handshake where GitHub Actions (or GitLab/K8s) presents a short-lived signed JWT (`id-token: write`) to Google Cloud / AWS, exchanging it for a 1-hour cloud access token. | Replaces static, non-expiring Service Account `.json` keys stored in CI secrets—eliminating the #1 credential leak vector in mobile CI. |
| **Fastlane (`supply`) vs Gradle Play Publisher (`GPP`)** | **Fastlane** is a Ruby automation suite (`supply`, `screengrab`, `match`) wrapping store APIs; **GPP** (`com.github.triplet.play`) is a Gradle plugin wired directly into Android Gradle Plugin (`AGP`) variant tasks. | Fastlane shines when one release engineering team standardizes Android + iOS lanes together; GPP eliminates Ruby/Bundler version drift and consumes OIDC Application Default Credentials (`ADC`) natively when your pipeline is 100% JVM/Android. |
| **Staged Rollout, Halt, Rollback & Crash `SLO`** | **Staged Rollout** serves a release to a slice (`userFraction`, e.g., `0.05`) of Play updaters; **Halt** stops new updates when a **Service Level Objective (`SLO`)** breaches; **Rollback** in mobile means shipping a forward fix. | Android `PackageManager` rejects installing `versionCode 411` over `412` (`INSTALL_FAILED_VERSION_DOWNGRADE`) to protect SQLite/DataStore schemas from time-travel. Once 5% of devices install `412`, only a higher `versionCode` (e.g., `413`) can rescue them. |
| **Merge Queue (Speculative Merge Testing)** | An automated gate (`merge_group` in GitHub) that batches approved PRs onto a temporary speculative branch (`main + PR 1 + PR 2`), runs CI on the combined state, and fast-forwards `main` only if the combined tree passes. | Requiring "branch up to date before merge" without a queue causes an `O(N²)` rebase stampede for busy teams; skipping it allows **semantic merge skew** to turn `main` red even when every PR was green. |

> 🧠 **Reframe:** Stop thinking of CI/CD as "automating terminal commands." Think of it as **enforcing three invariants across untrusted inputs**: (1) **Memory & Path Determinism** so any runner produces identical bytes without crashing, (2) **Privilege Isolation** so PR code never touches write-caches or signing keys, and (3) **Monotonic Forward Recovery** so bad releases halt automatically and heal via `versionCode + 1`.

---

## Android CI Architecture, Gradle Daemons & Remote Cache Integrity

### 1 · In one line
Size every JVM inside your runner's physical cgroup RAM budget to prevent Linux OOM kills (`exit code 137`), keep task inputs path-relocatable, and enforce a strict **PR read-only / `main` read-write** boundary on your remote Gradle build cache.

### 2 · The problem it solves

> 🌍 **Real-world analogy:** Imagine renting a food truck with a **16-amp circuit breaker** (your CI VM's physical RAM). On your home countertop, plugging in a commercial espresso machine (`Gradle Daemon`) works fine. Inside the truck, plugging in a 10-amp espresso machine (`Gradle`), a 6-amp induction burner (`Kotlin Daemon`), and a 4-amp deep fryer (`Unit Test Forks / R8`) trips the master breaker in dark silence—nobody writes an error note because the lights went out instantly (`SIGKILL` / `exit code 137`).

| Naive / Legacy CI setup | What it actually cost you in production |
|---|---|
| **Copying a developer's 64 GB MacBook `gradle.properties` (`-Xmx8g`) onto a 7 GB–16 GB CI VM** | Simultaneous Gradle + Kotlin + unit-test JVMs breach the Linux cgroup limit; kernel `oom_killer` sends `SIGKILL` (`137`), printing *"Gradle build daemon disappeared unexpectedly"* with zero Java stack trace. |
| **Passing `--no-daemon` to five separate `./gradlew` steps in one CI job** | Every step pays 8–15 s of cold JVM startup, build-script classloading, and cold JIT compilation—wasting 60–90 s per job—and *still* spawns a single-use forked daemon if `org.gradle.jvmargs` differs from launcher defaults. |
| **Giving all branches `GRADLE_CACHE_PUSH=true` with shared writer credentials** | A forked PR or broken experimental branch uploads corrupt or trojanized `.class`/`.dex` outputs to the remote cache, poisoning subsequent `main` and release builds. |
| **Annotating custom task file inputs with default `@InputFiles` (ABSOLUTE path sensitivity)** | `/home/runner/work/app/app` on GitHub Actions and `/var/jenkins_home/workspace/app_PR-88` on Jenkins hash different absolute paths, dropping cross-machine remote cache hit rates to **0%**. |

### 3 · Why it was designed this way
- **The forcing constraint:** An Android build is **multi-process JVM work inside a fixed Linux cgroup**. Unlike a Node.js or Go build, `./gradlew testDebugUnitTest assembleRelease` simultaneously allocates heap, metaspace, and native off-heap buffers (ZIP mmap, R8 graph, AAPT2 native C++ workers) across **at least three to five OS processes**: the Gradle launcher client, the Gradle Daemon (running AGP + R8), the Kotlin Compiler Daemon, forked `Test` worker JVMs (`maxParallelForks`), and optional QEMU emulator processes.
- **The memory invariant:** **`Sum(Heap + Metaspace + Direct/Native Off-Heap across all concurrent build processes) + OS Page Cache <= 85% of Runner Physical RAM`**. Because JVM `-Xmx` caps *only* the Java object heap (excluding ~512 MB–1 GB of Metaspace, thread stacks, code cache, and native AAPT2/ZIP allocations per JVM), sizing `-Xmx` to 75% of machine RAM guarantees an OS-level `SIGKILL`.
- **The cache trust & relocatability invariant:** For any cacheable task `T`, **`Output(T) = PureFunction(NormalizedInputs(T))`**, and **untrusted code (`pull_request`) may read `Cache[Key(T)]` but can never mutate `Cache`**. Why is this shortcut legal? When file inputs use `PathSensitivity.RELATIVE` or `@Classpath`, machine-specific checkout prefixes are stripped before hashing, making outputs mathematically interchangeable across GitHub, Jenkins, and developer laptops—provided only verified `main` commits are permitted to populate the store.

### 4 · 🏗️ How it works internally

```mermaid
flowchart TD
    Cgroup["Linux Runner VM cgroup (16 GB Physical RAM Limit)"] --> Launcher["Gradle CLI Client (~128 MB)"]
    Cgroup --> GDaemon["Gradle Daemon + R8 (-Xmx4g + ~1 GB Metaspace/Native)"]
    Cgroup --> KDaemon["Kotlin Compiler Daemon (-Xmx3g + ~512 MB Native)"]
    Cgroup --> Workers["AAPT2 Native Pool + Test Forks (2 x -Xmx1536m)"]
    Cgroup --> Headroom["OS Kernel +Tmpfs + Page Cache (~3.5 GB Headroom)"]
    GDaemon --> KeyCalc["Task Cache Key (SHA-256 of Relative Inputs + Classpath)"]
    KeyCalc -->|"PR Job: GET only"| RemoteCache["Remote HTTP Build Cache"]
    KeyCalc -->|"Main Job: GET + PUT"| RemoteCache
```

**1. Inside the `exit code 137` kill chain.** Distinguish two completely different out-of-memory failures:
- **`java.lang.OutOfMemoryError: Java heap space` (Exit Code 1):** A *single* JVM filled its own `-Xmx` ceiling while the Linux host still had plenty of free RAM. Gradle catches the Throwable, prints the culprit task (usually `:app:minifyReleaseWithR8` or `kaptDebugKotlin`), and exits cleanly. Fix: raise `-Xmx` for that specific daemon or fix a memory leak.
- **Linux Kernel OOM-Killer (`128 + SIGKILL(9) = 137`):** Every individual JVM was *below* its own `-Xmx`, so no JVM ran garbage collection urgently—yet their combined Resident Set Size (RSS) crossed the container/VM RAM limit. The Linux kernel invokes `oom_kill_process()` and shoots the highest-`oom_score` child process in the head with `SIGKILL`. Fix: **lower** individual `-Xmx` ceilings and `org.gradle.workers.max` / `maxParallelForks` so the sum fits inside physical RAM!

**Concrete JVM sizing budgets by CI runner tier:**

> ⚠️ **Public vs Private `ubuntu-latest` RAM cliff:** GitHub-hosted standard `ubuntu-latest` runners allocate **4 vCPU / 16 GB RAM on public repositories**, whereas **private repositories receive 2 vCPU / 7 GB RAM** on standard runners unless upgraded to GitHub **Larger Runners** (`4-core / 16 GB` or `8-core / 32 GB`). Private-repo teams on standard `ubuntu-latest` **must** use the **7 GB – 8 GB** row below—applying a 16 GB `gradle.properties` profile to a 7 GB private runner guarantees `exit code 137` OOM kills!

| Runner RAM Tier | Typical Host | Gradle Daemon (`-Xmx` / Metaspace) | Kotlin Daemon (`-Xmx`) | Unit Test `maxParallelForks` × Heap | `org.gradle.workers.max` | Safe Emulator Co-residency? |
|---|---|---|---|---|---|---|
| **7 GB – 8 GB** | GitHub `ubuntu-latest` (**private repo**, 2 vCPU / 7 GB) / small K8s pod | `-Xmx2560m` / `512m` | `-Xmx2048m` | `1` fork × `-Xmx1024m` | `2` | ❌ **No** (run GMD in a dedicated job after compile, upgrade to Larger Runners, or use FTL) |
| **16 GB** | GitHub `ubuntu-latest` (**public repo**, 4 vCPU / 16 GB) / 4-core Larger Runner | `-Xmx4096m` / `768m` | `-Xmx3072m` | `2` forks × `-Xmx1536m` | `4` | ✅ **1** `aosp-atd` AVD (`2 GB` RAM) after compile |
| **32 GB+** | Larger Runner (8 vCPU) / Jenkins bare-metal slot | `-Xmx6144m` / `1024m` | `-Xmx4096m` | `4` forks × `-Xmx2048m` | `8` | ✅ **2** `aosp-atd` AVDs concurrently |

**2. What `CI=true` actually changes (and the `--no-daemon` nuance).**
Detecting `System.getenv("CI") != null` is convention, not magic—you wire the flags explicitly:
- **Daemon lifecycle:** If your job runs **multiple** Gradle steps (e.g., Step 1 `./gradlew detektDebug lintDebug`, Step 2 `./gradlew testDebugUnitTest`) OR uses `gradle/actions/setup-gradle`, **keep the daemon enabled**! The daemon warms JIT once on Step 1, serves Step 2 in milliseconds, and `setup-gradle`'s post-job hook stops it cleanly before snapshotting `~/.gradle`. Conversely, on a single-command containerized job where no cache post-hook runs, either combine all tasks into **one** `./gradlew` command or disable VFS watching (`-Dorg.gradle.vfs.watch=false`) since no second invocation will ever read the file-watcher table.
- **Log hygiene:** Always pass `--console=plain --stacktrace` (or set `org.gradle.console=plain`) in CI so ANSI progress-bar cursor rewrites don't flood build logs with 50,000 lines of `> Building 42%...` noise, and so transient exceptions print actionable frames on the first failure without needing a re-run.

**3. Remote Cache Poisoning & Path Relocatability.**
Gradle computes a task's 256-bit build-cache key from: (a) the task class + build-logic implementation bytecode hash, (b) Gradle & JDK major version metadata, (c) scalar `@Input` values, (d) normalized file fingerprints (`@InputFiles` + `@PathSensitive(...)`), and (e) output property names. Two subtle invariants govern correctness:
1. **Network-enforced write isolation:** Setting `isPush = false` in `settings.gradle.kts` based on an environment variable is **not** a security boundary if the CI runner still injects `GRADLE_CACHE_WRITE_PASSWORD` into fork/PR jobs—because untrusted PR code can edit `settings.gradle.kts` to `isPush = true`! Your remote HTTP cache node (Nginx/Artifactory/Develocity/Gradle Cache Node) must issue **two separate credentials**: a read-only credential (`GET`/`HEAD` only) available to internal PR branches, and a read-write credential (`PUT`) restricted to protected `main` workflows/agents. Fork PRs from external GitHub users receive *neither* secret and rely on GitHub Actions' built-in read-only cache restoration from `main`.
2. **Path normalization:** Raw `@InputFiles` defaults to `PathSensitivity.ABSOLUTE`. Always annotate source/resource/config trees with `@PathSensitive(PathSensitivity.RELATIVE)` (or `@Classpath` for JAR lists, which ignores timestamps and manifest order) so `/home/runner/work/repo/repo/config/detekt.yml` and `/Users/alice/StudioProjects/repo/config/detekt.yml` hash identically.

### 5 · 💻 Example

```kotlin
// fragment
// 🔴 Naive / Buggy: breaks cross-runner caching, OOMs 16 GB runners, and trusts PRs with write credentials!
abstract class GenerateFeatureCatalogTask : DefaultTask() {
    @get:InputFiles // ❌ Defaults to PathSensitivity.ABSOLUTE! Every runner path misses cache!
    abstract val schemaFiles: ConfigurableFileCollection

    @get:Input // ❌ Volatile timestamp injected into @Input destroys cache hit rate (0% hits)!
    abstract val buildTimestamp: Property<Long>

    @get:OutputFile
    abstract val outputJson: RegularFileProperty

    @TaskAction
    fun generate() {
        // Hidden environment read + absolute path written into output bytes!
        outputJson.get().asFile.writeText(
            schemaFiles.files.joinToString("\n") { "${it.absolutePath}:${buildTimestamp.get()}" }
        )
    }
}
```

```kotlin
// 🟢 Production-Grade: relocatable cache key + deterministic output bytes (build-logic/src/main/kotlin/GenerateFeatureCatalogTask.kt)
package com.example.buildlogic

import org.gradle.api.DefaultTask
import org.gradle.api.file.ConfigurableFileCollection
import org.gradle.api.file.ProjectLayout
import org.gradle.api.file.RegularFileProperty
import org.gradle.api.tasks.CacheableTask
import org.gradle.api.tasks.InputFiles
import org.gradle.api.tasks.OutputFile
import org.gradle.api.tasks.PathSensitive
import org.gradle.api.tasks.PathSensitivity
import org.gradle.api.tasks.TaskAction
import javax.inject.Inject

@CacheableTask
abstract class GenerateFeatureCatalogTask @Inject constructor(
    private val projectLayout: ProjectLayout,
) : DefaultTask() {

    @get:InputFiles
    @get:PathSensitive(PathSensitivity.RELATIVE) // ✅ Strips /home/runner/work/... vs /var/jenkins_home/...
    abstract val schemaFiles: ConfigurableFileCollection

    @get:OutputFile
    abstract val outputJson: RegularFileProperty

    @TaskAction
    fun generate() {
        val rootDir = projectLayout.projectDirectory.asFile
        val deterministicEntries = schemaFiles.files
            .map { file -> file.relativeTo(rootDir).invariantSeparatorsPath } // ✅ '/' on both Linux & Windows
            .sorted() // ✅ Filesystem directory traversal order differs across ext4/APFS!
        outputJson.get().asFile.writeText(
            deterministicEntries.joinToString(separator = "\n", postfix = "\n"),
        )
    }
}
```

```kotlin
// 🟢 settings.gradle.kts — Enforcing Read-Only PR vs Read-Write Main Remote Cache
val isCiServer = providers.environmentVariable("CI").isPresent
val canPushRemoteCache = providers.environmentVariable("GRADLE_CACHE_PUSH")
    .map { it.equals("true", ignoreCase = true) }
    .getOrElse(false)

buildCache {
    local {
        // Fast local disk cache; on ephemeral CI, setup-gradle snapshots/restores this safely.
        isEnabled = true
    }
    remote<HttpBuildCache> {
        url = uri("https://gradle-cache.internal.example.com/cache/")
        isEnabled = true
        // Server enforces HTTP 403 on PUT unless GRADLE_CACHE_USER holds the 'cache-writer' role,
        // which is ONLY injected into protected post-merge 'main' pipelines.
        isPush = isCiServer && canPushRemoteCache
        isAllowUntrustedServer = false
        credentials {
            username = providers.environmentVariable("GRADLE_CACHE_USER").orNull
            password = providers.environmentVariable("GRADLE_CACHE_TOKEN").orNull
        }
    }
}
```

```properties
# 🟢 gradle.properties — Sized mathematically for a 16 GB / 4-vCPU Runner (public ubuntu-latest or 4-core Larger Runner:
# 4 + 0.8 + 3 + 0.5 + 3 + 3.5 = 14.8 GB < 16 GB; on 2-vCPU / 7 GB standard private runners, use -Xmx2560m / -Xmx2048m!)
org.gradle.jvmargs=-Xmx4096m -XX:MaxMetaspaceSize=768m -XX:+UseG1GC -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
kotlin.daemon.jvmargs=-Xmx3072m -XX:MaxMetaspaceSize=512m -XX:+UseG1GC
org.gradle.parallel=true
org.gradle.workers.max=4
org.gradle.caching=true
org.gradle.configuration-cache=true
android.nonTransitiveRClass=true
```

**🔍 Step-by-step dry run — tracing memory allocation & cache key reuse from `main` to a PR across two CI systems:**

| Step | Environment & Trigger | Active Processes & Peak RSS | Cache Key Computation (`GenerateFeatureCatalogTask`) | HTTP Cache Action & Verdict |
|---:|---|---|---|---|
| **1** | **GitHub Actions `main`** (`/home/runner/work/shop/shop`) | Gradle (`4.6 GB`) + Kotlin (`3.3 GB`) + 2 Test forks (`2.8 GB`) = **`10.7 GB / 16 GB`** (Safe, `5.3 GB` OS headroom) | Relative paths `["schemas/cart.json", "schemas/pay.json"]` + content hashes -> Key `9f82c1...` | `GET /cache/9f82c1` -> `404 Miss`. Executes task, then `PUT /cache/9f82c1` (`201 Created` via `cache-writer` token). |
| **2** | **Jenkins PR #142** (`/var/jenkins_home/workspace/shop-PR-142`) | Gradle (`4.4 GB`) + 0 Kotlin compile (`FROM-CACHE`!) = **`4.9 GB / 16 GB`** | Strips `/var/jenkins_home/workspace/shop-PR-142`; hashes identical relative paths -> Key `9f82c1...` | `GET /cache/9f82c1` -> `200 OK` (`FROM-CACHE` in 40 ms). `isPush = false`, zero write attempt. |
| **3** | **Malicious PR #143** edits `settings.gradle.kts` to force `isPush = true` | Gradle (`4.4 GB`) | Attacker modifies task output and attempts to overwrite remote cache | `PUT /cache/...` -> **`403 Forbidden`** at Nginx/Artifactory because PR env holds only `cache-reader` token! |

### 6 · ⚠️ Caveats & gotchas
- **`Filesystem traversal order` silently breaks reproducibility:** `File.listFiles()` and `ConfigurableFileCollection.files` return entries in underlying inode/filesystem order (`ext4` on Linux CI vs `APFS` on macOS). Always `.sorted()` file lists inside custom tasks before serializing outputs.
- **R8 runs inside the Gradle Daemon by default:** During `:app:minifyReleaseWithR8`, R8's whole-program call graph shares the Gradle Daemon's `-Xmx4096m` heap. On 200+ module apps where R8 needs 6 GB alone, run `bundleRelease` in a dedicated release job without concurrent unit-test forks so you can safely grant `-Dorg.gradle.jvmargs=-Xmx8g` on that step.
- **Windows vs Linux line endings (`CRLF` vs `LF`):** If a developer pushes from Windows with `core.autocrlf=true` and CI checks out on Linux with `LF`, raw file byte hashes differ across OSes! Commit a `.gitattributes` enforcing `* text=auto eol=lf` across all `.kt`, `.kts`, `.xml`, and `.json` files.
- **Never cache `<module>/build/` across CI jobs:** `build/` contains absolute machine paths and incremental compiler snapshots tied to local timestamps; restoring it causes phantom `NoSuchMethodError` and KSP crashes. Cache only `~/.gradle/caches` and the remote HTTP build cache.

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Adding `-Xmx12g` on a 16 GB CI runner stops OutOfMemory crashes"* | It **causes** `exit code 137` kills! Once the Kotlin Daemon (`3 GB`) and two unit-test JVMs (`3 GB`) join your `12 GB` Gradle Daemon, the `18 GB` total trips the Linux kernel OOM-killer. |
| *"`--no-daemon` prevents Gradle from spawning a background daemon JVM"* | If `org.gradle.jvmargs` in `gradle.properties` specifies heap/GC flags that differ from the launcher process, `--no-daemon` **still forks a single-use daemon JVM** and simply kills it at the end of that command—paying cold startup on every step. |
| *"Setting `isPush = false` on PRs secures our remote Gradle cache"* | Untrusted PR code controls `settings.gradle.kts`! Security comes from **server-side credential separation** (read-only tokens on PRs, write tokens restricted to `main` protected environments). |
| *"If Gradle build caching is on, tasks automatically share outputs across machines"* | Only tasks annotated `@CacheableTask` (like `KotlinCompile`, `AndroidLintAnalysisTask`, and properly annotated custom tasks) use the build cache, and only when every input is path-relocatable. |

### 8 · ✅❌ Pros & cons

| Mechanism | ✅ What it buys you | ❌ What you pay / Operational cost |
|---|---|---|
| **Disciplined JVM cgroup budgeting** | Eliminates flaky `exit code 137` kills without upgrading to 2× pricier VMs | Slightly slower single-module peak GC throughput than unbounded 12 GB heaps |
| **Remote HTTP Build Cache (`main` write / PR read)** | Cuts PR build times by 50–80% across both CI and developer laptops | Requires hosting/securing an HTTP cache node (Artifactory, S3/GCS cache proxy, or Develocity) and policing custom task relocatability |
| **Configuration Cache on CI** | Skips 10–45 s of `build.gradle.kts` evaluation on warm cache hits | Requires an encryption key secret (`GRADLE_ENCRYPTION_KEY`) and configuration-cache-clean plugins |

### 9 · 🎯 When to use / avoid

| Do | Instead of |
|---|---|
| Budget Gradle + Kotlin + Test fork heaps so their sum stays `<= 85%` of runner RAM | Guessing `-Xmx8g` and retrying flaky `exit code 137` builds |
| Run one combined `./gradlew spotlessCheck lintDebug testDebugUnitTest` command | Chaining four separate `./gradlew` shell lines that re-parse the task graph four times |
| Enforce read-only vs read-write tokens on the HTTP cache server | Trusting an `if (System.getenv("PR"))` check inside mutable build scripts |
| Commit `.gitattributes` (`eol=lf`) + `@PathSensitive(RELATIVE)` | Debugging mysterious 0% cache hit rates between macOS laptops and Linux CI |

### 10 · 🔍 How to observe it
```bash
# 1. Inspect exact Resident Set Size (RSS) of all live Java processes during a CI build:
ps -eo pid,rss,comm,args | grep java | awk '{printf "PID %-7s RSS %6.1f MB  %s\n", $1, $2/1024, $4}'

# 2. Confirm whether Linux OOM-killer sniped a daemon on a self-hosted Linux runner:
sudo dmesg -T | grep -iE 'killed process|oom-killer|out of memory'

# 3. Print exact cache key hashes & per-property fingerprints to diagnose a cache miss:
./gradlew :app:compileDebugKotlin -Dorg.gradle.caching.debug=true --console=plain

# 4. Count remote/local cache hits vs actual re-executions in a CI log:
./gradlew testDebugUnitTest --console=plain | grep -E 'FROM-CACHE|UP-TO-DATE' | wc -l
```

### 11 · 📚 References
- Gradle Build Cache User Guide & Relocatability — <https://docs.gradle.org/current/userguide/build_cache.html>
- Gradle Build Environment & Daemon Memory Sizing — <https://docs.gradle.org/current/userguide/build_environment.html>
- Android Developer Guide: Optimize Your Build Speed — <https://developer.android.com/build/optimize-your-build>
- Kotlin Gradle Compilation & Daemon Caches — <https://kotlinlang.org/docs/gradle-compilation-and-caches.html>

---

## GitHub Actions for Android — Internals, Workflows & Matrix Sharding

### 1 · In one line
Orchestrate ephemeral GitHub Actions VMs with `gradle/actions/setup-gradle@v4`, cancel stale PR runs via `concurrency`, eliminate semantic merge skew with **Merge Queues (`merge_group`)**, shard headless **`aosp-atd`** emulators across a runner matrix, and sign releases via **keyless OIDC** inside `$RUNNER_TEMP`.

### 2 · The problem it solves

> 🌍 **Real-world analogy:** Suppose two electricians (**PR #101** and **PR #102**) each inspect a house blueprint from Monday morning (`main`). Electrician A rewires the kitchen switch from 12V to 24V (`rename/signature change`) and tests the house—green! Electrician B wires a new 12V pantry light into that same kitchen switch (`new caller of old signature`) and tests against Monday's blueprint—also green! The moment both sign off and flip the breaker on `main`, the pantry bulb explodes. A **Merge Queue** is the master inspector who temporarily wires `Monday Blueprint + A + B` on a test bench *before* energizing the real house.

| Naive GitHub Actions setup | What it actually cost you in production |
|---|---|
| **Using `actions/cache` manually on `~/.gradle`** | Concurrent jobs overwrite corrupt lockfiles, `~/.gradle` balloons past GitHub's 10 GB repo cache quota with old dependency versions, and unvalidated `gradle-wrapper.jar` binaries execute untrusted code. |
| **Relying solely on `pull_request` status checks without `merge_group`** | **Semantic merge skew** breaks `main` weekly even when 100% of merged PRs had green checkmarks; developers lose hours rebasing while `main` is frozen. |
| **Booting 4 emulators on one standard `ubuntu-latest` VM or using `google_apis` images** | 4 AVDs × 2 vCPUs contend for 4 physical vCPUs; `SystemUI` and Play Services background sync eat 40% CPU, causing flaky `ComposeTimeoutException` and `Espresso` ANRs. |
| **Storing base64 Google Cloud JSON keys and decoding `.jks` into `${{ github.workspace }}`** | Static service account keys never expire if leaked, and writing `upload.jks` into the project checkout risks packaging the keystore inside an artifact upload or leaving it on a self-hosted disk. |

### 3 · Why it was designed this way
- **The forcing constraint:** Standard GitHub-hosted `ubuntu-latest` VMs give each job an isolated Hyper-V guest—**4 vCPU / 16 GB RAM on public repositories** vs **2 vCPU / 7 GB RAM on standard private repositories** (unless provisioned on 4/8-core **Larger Runners**)—with nested virtualization (`/dev/kvm`) exposed since 2023+, destroyed from scratch after every single job, while repository-wide GitHub Actions Cache storage is capped at **10 GB** (evicting LRU entries once full).
- **The concurrency & merge invariant:**
  1. **Idempotent Pre-Merge Cancellation:** Superseded commits on an open PR branch (`pull_request`) carry zero value and **must** be cancelled (`cancel-in-progress: true`). State-mutating workflows (`main` cache writers, `merge_group`, `release` tags) **must never** set `cancel-in-progress: true`, or a rapid second commit will kill an in-flight Play Store upload halfway through committing an edit!
  2. **Linearizable Merge Queue (`merge_group`):** Every commit `C_k` advancing `main` must pass CI against the **exact tree** `main + C_1 + ... + C_{k-1} + C_k`, turning `main` compilation stability from probabilistic into a strict serializable invariant.
- **Why matrix sharding beats single-VM multi-AVD:** Because a single `aosp-atd` emulator saturates ~2 vCPUs and ~2 GB RAM during instrumentation, scaling horizontally across **4 parallel matrix jobs** (4-vCPU public `ubuntu-latest` or 4-core Larger Runners on private repos) gives you `4 × 4 = 16 vCPUs` and `64 GB RAM` wall-clock concurrency—finishing a 24-minute instrumented suite in ~6 minutes without CPU steal!

### 4 · 🏗️ How it works internally

```mermaid
flowchart TD
    PR_A["PR #101: Renames pay(cents) -> pay(Money)"] --> MQ["GitHub Merge Queue"]
    PR_B["PR #102: Adds new call pay(500L)"] --> MQ
    MQ --> SpecA["gh-readonly-queue/main/pr-101 (Main + #101)"]
    MQ --> SpecAB["gh-readonly-queue/main/pr-102 (Main + #101 + #102)"]
    SpecA -->|"CI Green"| FastFwd["Fast-Forward main to #101"]
    SpecAB -->|"Compile Error: pay(Long) unresolved!"| EvictB["Evict #102 & Notify Author (main stays 100% green!)"]
```

**1. Inside `gradle/actions/setup-gradle@v4`.**
Why does the official Gradle action outperform hand-rolled `actions/cache` configs?
- **Wrapper Checksum Verification:** Before booting Gradle, it hashes every `gradle-wrapper.jar` in the repo against the official `services.gradle.org` SHA-256 registry (and you can also run `gradle/actions/wrapper-validation@v4` as a 3-second gate job).
- **Deduplicated Content-Addressable Caching:** Instead of tarring a monolithic 4 GB `~/.gradle/caches` archive on every run, `setup-gradle` splits immutable downloaded JARs (`modules-2`), generated Gradle API JARs, and local cache layers into content-addressed tarballs—restoring only missing layers and staying well inside the 10 GB repo cache ceiling.
- **Graceful Post-Job Daemon Shutdown & Dependency Submission:** In its post-job cleanup hook, `setup-gradle` stops the Gradle daemon so file locks flush cleanly before saving cache state and writes a Markdown **Job Summary** with cache-hit breakdowns; on a `main` push job granted `permissions: contents: write`, pairing it with `gradle/actions/dependency-submission@v4` submits your resolved dependency tree so Dependabot flags vulnerable transitive AARs without failing with HTTP `403` on read-only PR jobs!

> 🗄️ **GitHub Actions Cache vs Remote HTTP Gradle Cache (2-sentence rule):** The **GitHub Actions branch-scoped cache** (`gradle/actions/setup-gradle@v4`) snapshots `~/.gradle` wrapper/dependency JARs and configuration-cache state inside GitHub's 10 GB repository storage (scoped to the branch with read-only fallback to `main`), invisible to developer laptops and external CI systems. A **remote HTTP Gradle build cache** (`buildCache { remote<HttpBuildCache> }` backed by Artifactory, Nginx, or Develocity) serves content-addressed `@CacheableTask` outputs (`FROM-CACHE`) over HTTPS across *every* CI runner and every engineer's local Android Studio build alike.

**2. Headless Emulators (`aosp-atd`) & Horizontal Test Sharding vs Firebase Test Lab.**
- **Why `aosp-atd` (Automated Test Devices)—and where NOT to use it?** Standard `google_apis_playstore` system images boot Pixel Launcher, WallpaperService, Google Play Store auto-updaters, and background GMS sync—all fighting your test APK for CPU cycles. `aosp-atd` (API 30–35+) strips non-essential system UI and background services at the OS image level, cutting boot time and memory footprint dramatically for **functional UI / Compose / Espresso tests**. However, **never use `aosp-atd` to generate Baseline Profiles or run Macrobenchmarks**: stripped `SystemUI` and headless rendering paths skew ART profile guided compilation, so Baseline Profile generation requires a standard **`aosp`** GMD image (non-ATD) or physical device, and Macrobenchmark timing assertions require real physical hardware (see [14 · Performance & Memory](14-performance-and-memory.md)).
- **Two completely different sharding knobs (don't mix them up!):**
  - **Vertical sharding on ONE beefy host (`numManagedDeviceShards` / `numUniformShards`):** Passing `-Pandroid.experimental.androidTest.numManagedDeviceShards=4` (adaptive) or `-Pandroid.experimental.androidTest.numUniformShards=4` (deterministic uniform test split across managed devices) tells AGP to boot **4 AVDs simultaneously on the same machine**. Great on a 32-core Jenkins bare-metal server; **disastrous** on a 2–4 vCPU GitHub `ubuntu-latest` VM!
  - **Horizontal sharding across GitHub Matrix VMs (`AndroidJUnitRunner` `numShards` + `shardIndex`):** Launching a 4-way GitHub Actions `strategy.matrix.shard: [0, 1, 2, 3]` boots **4 independent VMs**, each granting `/dev/kvm` via a 2-line `udev` rule, booting **1** `aosp-atd` GMD emulator, and passing `-Pandroid.testInstrumentationRunnerArguments.numShards=4 -Pandroid.testInstrumentationRunnerArguments.shardIndex=${{ matrix.shard }}`. `AndroidJUnitRunner` deterministically partitions `@Test` methods modulo `numShards` across the 4 VMs!
- **When to hand off to Firebase Test Lab (FTL):** Use GMD `aosp-atd` on PRs/Merge Queue for fast, zero-extra-bill functional gates (`< 8 min`), and run **Firebase Test Lab** (`gcloud firebase test android run` with Flank or native sharding) nightly or pre-release against **real physical Samsung, Pixel, Xiaomi, and Motorola hardware** to catch OEM driver, camera, and Samsung OneUI quirks an AOSP emulator can never reproduce.

**3. Keyless OIDC + `$RUNNER_TEMP` Ephemeral Secret Hygiene.**
Instead of pasting a permanent Google Cloud Service Account `.json` into GitHub Secrets:
1. Configure a **Workload Identity Pool & Provider** in GCP IAM trusting `https://token.actions.githubusercontent.com` restricted by attribute condition `assertion.repository == 'acme/shop-android' && assertion.ref_type == 'tag'`.
2. In your `release` job, request `permissions: { id-token: write, contents: write }` and run `google-github-actions/auth@v2` requesting `access_token_scopes` (`https://www.googleapis.com/auth/androidpublisher`, plus `https://www.googleapis.com/auth/playdeveloperreporting` for Play Vitals watchdogs)—it writes a short-lived Workload Identity Federation (`external_account`) credential file to `GOOGLE_APPLICATION_CREDENTIALS` consumed natively by Gradle Play Publisher (`useApplicationDefaultCredentials.set(true)`), and mints a 1-hour OAuth2 token!
3. Because GitHub Actions forbids `${{ runner.temp }}` inside job-level `env:`, decode your Base64 Upload Keystore inside a `run:` step directly to `"${RUNNER_TEMP}/play-upload.jks"`, export `echo "UPLOAD_STORE_FILE=${RUNNER_TEMP}/play-upload.jks" >> "${GITHUB_ENV}"` (strictly outside `${{ github.workspace }}` so `actions/upload-artifact` can never bundle it), and shred/delete it inside an **`if: always()`** teardown step.

### 5 · 💻 Example

```yaml
# fragment
# 🔴 Naive / Buggy & Leaky Workflow (.github/workflows/ci-bad.yml) — DO NOT COPY!
name: Android CI (Naive)
on: [push, pull_request] # ❌ Runs twice on internal PRs! Missing merge_group! No concurrency cancel!

jobs:
  build-and-test:
    runs-on: macos-latest # ❌ 10x runner-minute cost multiplier vs ubuntu-latest for an Android Linux build!
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '17'
      - uses: actions/cache@v4 # ❌ Manual cache without daemon stop corrupts locks & caches machine-specific build/!
        with:
          path: |
            ~/.gradle/caches
            app/build
          key: gradle-${{ runner.os }}-${{ hashFiles('**/*.gradle*') }}
      - name: Decode Keystore into Workspace
        # ❌ Exposes release keystore on PR runs AND writes it inside git workspace!
        run: echo "${{ secrets.UPLOAD_KEYSTORE_B64 }}" | base64 --decode > app/upload.jks
      - run: ./gradlew ktlintCheck --no-daemon      # ❌ Cold JVM boot #1
      - run: ./gradlew lintDebug --no-daemon        # ❌ Cold JVM boot #2
      - run: ./gradlew testDebugUnitTest --no-daemon # ❌ Cold JVM boot #3
```

```kotlin
// 🟢 app/build.gradle.kts — Headless ATD Gradle Managed Device registration for CI Matrix Sharding
android {
    testOptions {
        animationsDisabled = true
        managedDevices {
            localDevices {
                create("pixel6Api34Atd", com.android.build.api.dsl.ManagedVirtualDevice::class) {
                    device = "Pixel 6"
                    apiLevel = 34
                    // aosp-atd strips Launcher/SystemUI bloat for fast headless CI execution
                    systemImageSource = "aosp-atd"
                }
            }
        }
    }
}
```

```yaml
# 🟢 Production-Grade Workflow 1: PR Gate + Merge Queue + Protected Main Cache Writer (.github/workflows/ci.yml)
name: Android CI & Merge Queue

on:
  pull_request:
    branches: [main]
  merge_group:
    types: [checks_requested]
  push:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.head_ref || github.ref }}
  # ✅ Cancel stale commits on open PRs immediately; NEVER cancel merge_group or main cache-writer runs!
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  verify-jvm:
    name: Static Analysis, Unit Tests & Release R8 Check
    if: github.event_name != 'push'
    runs-on: ubuntu-latest # Note: 4 vCPU/16 GB on public repos; use 4-core Larger Runner or 7 GB heap tier on private repos
    permissions:
      contents: read
    timeout-minutes: 25
    env:
      CI: "true"
      GRADLE_CACHE_PUSH: "false"
      # ✅ PR & merge_group jobs NEVER reference CACHE_WRITER_* secrets!
      GRADLE_CACHE_USER: ${{ secrets.CACHE_READER_USER }}
      GRADLE_CACHE_TOKEN: ${{ secrets.CACHE_READER_TOKEN }}
    steps:
      - uses: actions/checkout@v4

      - name: Validate Gradle Wrapper Checksum
        uses: gradle/actions/wrapper-validation@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - name: Configure Gradle & Read-Only Caches
        uses: gradle/actions/setup-gradle@v4
        with:
          cache-read-only: true
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}
          dependency-graph: disabled

      - name: Run Combined Verification & Unsigned R8 Shrink Check
        # Single invocation shares one warm daemon + task graph; release signingConfig is guarded when
        # UPLOAD_STORE_FILE is absent, so :app:assembleRelease runs :app:minifyReleaseWithR8 cleanly!
        run: >
          ./gradlew spotlessCheck detektDebug lintRelease testDebugUnitTest :app:assembleRelease
          --console=plain --stacktrace

      - name: Upload Failure Reports & R8 Diagnostics
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: jvm-verification-reports-${{ github.run_attempt }}
          retention-days: 7
          path: |
            **/build/reports/**
            app/build/outputs/mapping/release/configuration.txt
            app/build/outputs/mapping/release/usage.txt

  instrumented-atd-shards:
    name: ATD Emulator Shard (${{ matrix.shard }}/4)
    if: github.event_name != 'push'
    runs-on: ubuntu-latest
    permissions:
      contents: read
    timeout-minutes: 30
    needs: verify-jvm
    strategy:
      fail-fast: false
      matrix:
        shard: [0, 1, 2, 3]
    env:
      CI: "true"
      GRADLE_CACHE_PUSH: "false"
      GRADLE_CACHE_USER: ${{ secrets.CACHE_READER_USER }}
      GRADLE_CACHE_TOKEN: ${{ secrets.CACHE_READER_TOKEN }}
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@v4
        with:
          cache-read-only: true
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}
          dependency-graph: disabled

      - name: Grant /dev/kvm Hardware Acceleration to Runner User
        run: |
          echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666", OPTIONS+="static_node=kvm"' \
            | sudo tee /etc/udev/rules.d/99-kvm4all.rules > /dev/null
          sudo udevadm control --reload-rules && sudo udevadm trigger --name-match=kvm

      - name: Run Sharded GMD ATD Instrumentation Suite
        run: >
          ./gradlew :app:pixel6Api34AtdDebugAndroidTest
          -Pandroid.testInstrumentationRunnerArguments.numShards=4
          -Pandroid.testInstrumentationRunnerArguments.shardIndex=${{ matrix.shard }}
          --console=plain --stacktrace

      - name: Upload Instrumented XML & Logcat on Failure
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: atd-shard-${{ matrix.shard }}-reports
          retention-days: 7
          path: app/build/outputs/androidTest-results/managedDevice/**

  populate-main-cache:
    name: Populate Remote HTTP Cache & Submit Dependency Graph
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    # ✅ Branch-protected GitHub Environment restricts CACHE_WRITER_* secrets strictly to 'main'
    environment:
      name: main-cache-writer
    # ✅ GitHub Dependency Submission API requires 'contents: write' (prevents HTTP 403 error)
    permissions:
      contents: write
    timeout-minutes: 25
    env:
      CI: "true"
      GRADLE_CACHE_PUSH: "true"
      GRADLE_CACHE_USER: ${{ secrets.CACHE_WRITER_USER }}
      GRADLE_CACHE_TOKEN: ${{ secrets.CACHE_WRITER_TOKEN }}
    steps:
      - uses: actions/checkout@v4

      - uses: gradle/actions/wrapper-validation@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@v4
        with:
          cache-read-only: false
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}

      - name: Build Main Graph & Push Verified Task Outputs to Remote Cache
        run: >
          ./gradlew spotlessCheck detektDebug lintRelease testDebugUnitTest :app:assembleRelease
          --console=plain --stacktrace

      - name: Submit Resolved Dependency Graph to Dependabot
        uses: gradle/actions/dependency-submission@v4
```

```yaml
# 🟢 Production-Grade Workflow 2: Protected Keyless OIDC Release & Symbol Archival (.github/workflows/release.yml)
name: Production Release Train

on:
  push:
    tags:
      - "v[0-9]+.[0-9]+.[0-9]+"

permissions:
  contents: write  # Attach release notes / symbols to GitHub Release
  id-token: write  # Mint short-lived OIDC JWT for Google Cloud Workload Identity Federation

concurrency:
  # ✅ Include github.ref so a hotfix tag (v4.12.1) never cancels a pending tag run in the queue!
  group: production-release-train-${{ github.ref }}
  cancel-in-progress: false # 🔴 CRITICAL: Never abort an active Play Store transaction mid-upload!

jobs:
  sign-and-publish-internal:
    name: Build Signed AAB, Archive Symbols & Ship to Play Internal
    runs-on: ubuntu-latest
    timeout-minutes: 35
    environment:
      name: play-production-signing # Protected GitHub Environment (restricts secrets to v* tags + optional reviewer gate)
    env:
      CI: "true"
      UPLOAD_STORE_PASSWORD: ${{ secrets.UPLOAD_STORE_PASSWORD }}
      UPLOAD_KEY_ALIAS: ${{ secrets.UPLOAD_KEY_ALIAS }}
      UPLOAD_KEY_PASSWORD: ${{ secrets.UPLOAD_KEY_PASSWORD }}
    steps:
      - uses: actions/checkout@v4

      - uses: gradle/actions/wrapper-validation@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@v4
        with:
          cache-read-only: true
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}

      - name: Exchange GitHub OIDC Token for Short-Lived Google Cloud Credentials
        id: gcp_auth
        uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: ${{ secrets.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ secrets.PLAY_PUBLISHER_SERVICE_ACCOUNT }}
          create_credentials_file: true
          token_format: access_token
          access_token_scopes: "https://www.googleapis.com/auth/androidpublisher,https://www.googleapis.com/auth/playdeveloperreporting"

      - name: Materialize Upload Keystore into Isolated $RUNNER_TEMP
        # ✅ GitHub Actions forbids '${{ runner.temp }}' in job-level env:; export via $GITHUB_ENV here!
        run: |
          umask 077
          printf '%s' "${{ secrets.UPLOAD_KEYSTORE_BASE64 }}" | base64 --decode > "${RUNNER_TEMP}/play-upload.jks"
          echo "UPLOAD_STORE_FILE=${RUNNER_TEMP}/play-upload.jks" >> "${GITHUB_ENV}"

      - name: Assemble Signed AAB, R8 Mapping & Native Debug Symbols + Publish to Internal Track
        # android.buildTypes.release.ndk.debugSymbolLevel = "FULL" bundles native-debug-symbols.zip automatically
        run: >
          ./gradlew :app:bundleRelease :app:publishReleaseBundle
          --track internal
          --console=plain --stacktrace

      - name: Shred Temporary Keystore (Guaranteed Cleanup)
        if: always()
        run: |
          KEYSTORE_PATH="${UPLOAD_STORE_FILE:-${RUNNER_TEMP}/play-upload.jks}"
          if [ -f "${KEYSTORE_PATH}" ]; then
            shred -u "${KEYSTORE_PATH}" 2>/dev/null || rm -f "${KEYSTORE_PATH}"
          fi

      - name: Archive Immutable Release Bundle, R8 mapping.txt & Native Symbols
        uses: actions/upload-artifact@v4
        with:
          name: release-artifacts-${{ github.ref_name }}
          retention-days: 90
          if-no-files-found: error
          path: |
            app/build/outputs/bundle/release/*.aab
            app/build/outputs/mapping/release/mapping.txt
            app/build/outputs/mapping/release/seeds.txt
            app/build/outputs/native-debug-symbols/release/native-debug-symbols.zip
```

**🔍 Step-by-step dry run — tracing PR push, `concurrency` cancellation, Merge Queue, and OIDC release:**

| Step | Git / GitHub Event | Active Workflow & Concurrency Action | Cache & Secret Posture | Outcome & Why Safe |
|---:|---|---|---|---|
| **1** | Dev pushes commit `a1b2` to `feat/pay` | `ci.yml` (`pull_request`) starts Run #501 | `cache-read-only: true`; zero writer or signing secrets | Starts `verify-jvm` (`contents: read`, `dependency-graph: disabled`). |
| **2** | 90 s later, dev pushes typo fix `c3d4` to `feat/pay` | Same concurrency group + `cancel-in-progress: true` | — | **Run #501 cancelled immediately** (saves 22 runner-minutes); Run #502 runs `verify-jvm` -> 4 ATD shards in ~7 min. |
| **3** | Reviewer clicks **Merge when ready** alongside PR #102 | GitHub creates `gh-readonly-queue/main/pr-101-...` and fires `merge_group` | `cancel-in-progress: false`; `cache-read-only: true` | Speculative merge tree (`main + #101 + #102`) tested end-to-end before `main` moves. |
| **4** | Queue fast-forwards `main` | `ci.yml` (`push` on `main`) runs `populate-main-cache` | Branch-protected `main-cache-writer` env (`CACHE_WRITER_*`) + `contents: write` | Populates remote HTTP cache & submits Dependabot graph via `dependency-submission@v4` without HTTP 403. |
| **5** | Release lead pushes signed tag `v4.12.0` | `release.yml` enters protected `play-production-signing` env | OIDC WIF credentials + `$RUNNER_TEMP/play-upload.jks` (`0600` perms via `$GITHUB_ENV`) | Publishes signed `.aab` + `mapping.txt` + `.so` symbols to `internal`; `if: always()` shreds `.jks` before VM teardown. |

### 6 · ⚠️ Caveats & gotchas
- **`concurrency` with `cancel-in-progress: false` still cancels *pending* queued runs:** GitHub Actions allows at most 1 running and 1 pending run per concurrency group, so if a 3rd run enters the same group it cancels the queued 2nd run—always include `${{ github.ref }}` in release tag concurrency groups (`production-release-train-${{ github.ref }}`).
- **`${{ runner.temp }}` is rejected inside job-level `env:`:** GitHub's workflow parser evaluates job `env:` before a runner is assigned (`Unrecognized named-value: 'runner'`); always materialize `${RUNNER_TEMP}/play-upload.jks` inside a step and export `UPLOAD_STORE_FILE` via `"${GITHUB_ENV}"`.
- **GitHub Branch Protection gotcha with Merge Queues:** Once you enable a Merge Queue on `main`, every required status check MUST listen to **`merge_group:`** in addition to `pull_request:`. If a required workflow omits `merge_group:`, the queue waits forever for a status check that never triggers!
- **`pull_request_target` is a Remote Code Execution footgun:** Never check out untrusted PR `HEAD` code (`ref: ${{ github.event.pull_request.head.sha }}`) inside a `pull_request_target` workflow and run `./gradlew`—`pull_request_target` runs in the base repository's security context with full access to secrets and write tokens! Keep untrusted builds strictly on `pull_request`.
- **`macos-latest` costs 10× per minute vs `ubuntu-latest`:** GitHub bills macOS runner minutes at a **10× multiplier** against private-repo included minutes (and ~10× per-minute rate). Never run Android-only Gradle or Linux KVM emulator jobs on macOS runners; reserve macOS strictly for Kotlin Multiplatform (`iosSimulatorArm64Test` / Xcode framework) stages.
- **AVD snapshot caching trap:** Caching `~/.android/avd` across GMD runs without matching exact system image revisions can fail with `Snapshot hardware mismatch`. Let `setup-gradle` or a dedicated read-only SDK system-image cache key (`sdk-atd-api34-v1`) cache downloaded `/usr/local/lib/android/sdk/system-images/android-34/aosp_atd/` packages rather than dirty runtime AVD userdata images.

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Requiring 'branches must be up to date before merging' makes a Merge Queue unnecessary"* | Without a queue, merging PR #1 invalidates PRs #2–#10 simultaneously, forcing 9 manual rebases and 9 full CI reruns (`O(N²)` CI burn). A Merge Queue pipelines speculative batches automatically with zero human rebasing. |
| *"GitHub Actions Linux runners cannot run hardware-accelerated Android emulators"* | Standard `ubuntu-latest` x64 runners expose `/dev/kvm` out of the box; only the non-root `runner` user's device-node permissions need the 2-line `udev` rule. |
| *"Sharding tests always means setting `numManagedDeviceShards=4` or `numUniformShards=4`"* | Both `numManagedDeviceShards=4` and `numUniformShards=4` launch **4 emulators on 1 VM** (starving a 2–4 vCPU runner). Across GitHub matrix runners, pass `AndroidJUnitRunner`'s `numShards` + `shardIndex` so each VM boots **1** emulator. |
| *"Deleting `upload.jks` at the last step of the workflow cleans it up"* | Normal steps are skipped when an earlier build step fails! Cleanup **must** declare `if: always()` (and write to `$RUNNER_TEMP` in the first place). |

### 8 · ✅❌ Pros & cons

| Feature | ✅ Pros | ❌ Cons / Trade-offs |
|---|---|---|
| **GitHub Merge Queue (`merge_group`)** | Guarantees `main` never breaks from semantic skew; eliminates manual rebase ping-pong | Adds one queue-validation cycle (~8–12 min) between clicking Merge and commit landing on `main` |
| **Matrix Sharded `aosp-atd` GMD** | Linear wall-clock speedup (`24 min -> ~6 min`) using standard cheap Linux VMs | Pays `N ×` fixed JVM/checkout/AVD boot overhead (~60–90 s × 4 shards) in billable minutes |
| **OIDC Workload Identity Federation** | Zero static cloud JSON keys to rotate or leak; cryptographic repo/tag binding | Initial GCP IAM Workload Identity Pool + Play Console Service Account linking takes ~20 min of one-time setup |

### 9 · 🎯 When to use / avoid

| Do | Instead of |
|---|---|
| Trigger CI on `pull_request`, `merge_group`, and `push: [main]` | `on: [push, pull_request]` (which runs duplicate jobs on every branch push!) |
| Run `:app:assembleRelease` (or `:app:minifyReleaseWithR8`) in PR `verify-jvm` | Discovering missing R8 `-keep` rules on Friday afternoon during the release tag build |
| Gate `instrumented-atd-shards` with `needs: verify-jvm` | Burning 4× emulator minutes on a PR that doesn't even compile or pass unit tests |
| Set `if-no-files-found: error` when archiving `mapping.txt` in `release.yml` | Silently succeeding with an empty artifact zip when a path changes after an AGP upgrade |

### 10 · 🔍 How to observe it
```bash
# 1. Verify /dev/kvm acceleration is active inside a GitHub Actions step:
ls -la /dev/kvm && egrep -c '(vmx|svm)' /proc/cpuinfo

# 2. List recent workflow runs and filter merge_group vs pull_request durations via GitHub CLI:
gh run list --workflow=ci.yml --limit 20 --json event,status,conclusion,createdAt,updatedAt

# 3. Download failed ATD emulator logcat & XML reports locally for triage:
gh run download <run-id> --name atd-shard-2-reports --dir ./ci-triage
```

### 11 · 📚 References
- Gradle Official GitHub Actions (`setup-gradle` & `wrapper-validation`) — <https://github.com/gradle/actions>
- GitHub Docs: Managing a Merge Queue — <https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue>
- GitHub Docs: OpenID Connect (OIDC) Hardening in Cloud Providers — <https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect>
- Android Developers: Scale Your Tests with Gradle Managed Devices & ATD — <https://developer.android.com/studio/test/gradle-managed-devices>

---

## Jenkins for Enterprise Android — Controller/Agent Architecture, Declarative `Jenkinsfile` & Shared Libraries

### 1 · In one line
Keep the Jenkins Controller strictly at **0 executors**, isolate Android builds onto ephemeral Kubernetes pods or strictly policed bare-metal KVM agents, pass secrets exclusively through **single-quoted** `withCredentials` shell blocks, and codify org-wide build policy in a versioned **Jenkins Shared Library**.

### 2 · The problem it solves

> 🌍 **Real-world analogy:** A **Jenkins Controller** is an airport **air-traffic control tower**, and **Build Agents** are the **concrete runways**. Landing an Airbus A380 (`./gradlew bundleRelease` with R8 and 4 emulators) on the glass roof of the control tower crushes the radar room and takes down every flight in the region. And when multiple planes reuse the same concrete runway (**stateful bare-metal agent**) without a ground crew sweeping debris (`cleanWs()`, `ANDROID_ADB_SERVER_PORT`, daemon cleanup), Flight 42 sucks a loose bolt left behind by Flight 41 straight into its jet engine.

Why do banks, automotive OEMs, telcos, and 500-engineer mobile orgs still run Jenkins in 2026? Four concrete reasons: (1) **Air-gapped corporate VPCs** where source code and internal Artifactory mirrors never cross public SaaS networks, (2) **Custom physical hardware racks** (automotive Android Automotive OS head units, custom POS payment terminals, medical tablets wired over USB), (3) **Dedicated bare-metal NVMe + 64-core KVM / Mac mini fleets** that obliterate cloud VM I/O latency, and (4) **Zero per-minute SaaS runner markup** at tens of thousands of build hours per month.

| Naive Jenkins deployment | What it actually cost you in production |
|---|---|
| **Leaving `Built-In Node` (Controller) executors > 0 and using `agent any`** | R8 heap spikes starve the Controller JVM, freezing the Jenkins UI for 400 engineers; worse, any PR `build.gradle.kts` can read `$JENKINS_HOME/secrets/master.key` off local disk. |
| **Running 4 concurrent executors on a stateful bare-metal Linux host with default settings** | 4 × Gradle Daemons + 4 × Kotlin Daemons eat all 64 GB RAM; all 4 jobs fight over TCP port `5037` (`adb kill-server` kills a neighbor job's emulator mid-test!), and `~/.gradle/caches` fills the 2 TB NVMe drive every three weeks. |
| **Writing `sh "./gradlew publish -PkeyPass=${KEY_PASS}"` with Groovy double quotes (`"..."`)** | Groovy interpolates `${KEY_PASS}` on the Controller *before* masking, persisting the plaintext secret inside `$JENKINS_HOME/jobs/.../build.xml` and exposing `-PkeyPass=s3cr3t` to `ps aux` across the host! |
| **Copy-pasting a 300-line `Jenkinsfile` across 25 Android feature/SDK repositories** | Upgrading Java 17 -> 21 or fixing a credential leak requires 25 separate PRs; half the repos drift onto outdated lint/signing logic within six months. |

### 3 · Why it was designed this way
- **The forcing constraint:** Jenkins splits **pipeline orchestration** (Continuation-Passing Style `CPS` Groovy bytecode executing inside the Controller JVM) from **OS process execution** (shell/JVM/ADB steps serialized over remoting channels to Inbound WebSocket or SSH Agents). Unlike GitHub-hosted VMs that vanish after every run, bare-metal Jenkins agents **persist OS processes, TCP ports, `/tmp`, and `~/.gradle` state** across unrelated jobs unless explicitly isolated.
- **The stateful agent isolation invariant:** Every executor slot `E` (`0..K-1`) on a shared host must hold **disjoint mutable namespaces**: disjoint workspace (`WORKSPACE`), disjoint ADB server port (`ANDROID_ADB_SERVER_PORT = 5037 + E`) paired with container network-namespace isolation (and zero `adb kill-server` calls), bounded daemon lifetime plus per-slot `$GRADLE_USER_HOME/init.d/` cache retention, and mandatory post-build workspace scrubbing (`cleanWs()`).
- **The Groovy CPS credential invariant:** Secrets bound via `withCredentials` must cross from Jenkins into `./gradlew` **solely via OS environment variables referenced inside single-quoted Groovy strings (`'''...'''`)**, never via Groovy GString (`"""${SECRET}"""`) interpolation or CLI `-P` arguments.

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
    SCM["Git Enterprise / GitHub Webhook"] --> Ctrl["Jenkins Controller (0 Executors · CPS Engine · Credentials Vault)"]
    Ctrl -->|"Shared Library: androidPipeline()"| K8sPod["Ephemeral K8s Android Pod (Compile + Lint + Unit)"]
    Ctrl -->|"WebSocket / SSH Remoting"| BareMetal["Bare-Metal Linux KVM Host (2 Isolated Executor Slots)"]
    BareMetal --> Slot0["Executor 0: ADB Port 5037 · Isolated Workspace"]
    BareMetal --> Slot1["Executor 1: ADB Port 5038 · Isolated Workspace"]
    Ctrl -->|"USB Device Lab Label"| Rack["Hardware Rack Agent (POS / Automotive Head Units)"]
```

**1. Ephemeral Kubernetes Pods vs Stateful Bare-Metal KVM Agents.**
Most mature enterprise Android teams run a **two-pool Jenkins topology**:
- **Pool A — Ephemeral Kubernetes Pods (`kubernetes` plugin):** Compile, static analysis, unit/Robolectric tests, and R8 release bundling run inside disposable K8s pods mounting an NVMe local ephemeral volume, reading/writing the remote HTTP Gradle build cache. When the pod terminates, zombie daemons and temp keystores evaporate automatically.
- **Pool B — Bare-Metal Linux KVM / Hardware Rack Agents:** Because cloud Kubernetes nodes often restrict nested `/dev/kvm` or physical USB pass-through, dedicated bare-metal Ubuntu servers (or Mac minis) handle GMD emulator shards and physical device instrumentation.

**2. Fixing the 5 Classic Stateful Jenkins Agent Traps:**
1. **Zombie Gradle & Kotlin Daemons exhausting 64 GB RAM:** When different branches use slightly different JDK toolchains, Gradle wrapper versions, or `-Xmx` flags, a stateful agent spawns a *new* Gradle + Kotlin daemon pair per combination and keeps idle daemons alive for **3 hours** by default! Fix: Pass `-Dorg.gradle.daemon.idletimeout=600000` (10 min idle reaper) via agent-level `GRADLE_OPTS`, cap concurrent executors to `RAM / 16 GB`, and run `./gradlew --stop` if a build aborts abnormally.
2. **Per-Slot `$GRADLE_USER_HOME/caches` Disk-Full Outages:** Every AGP/dependency bump leaves orphaned jars and transforms in the Gradle cache. Because each executor overrides `GRADLE_USER_HOME` (`/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}`), Gradle ignores the OS user's `~/.gradle/init.d/`! Fix: Provision `cache-retention.init.gradle.kts` inside **each slot's `$GRADLE_USER_HOME/init.d/`** setting Gradle 8+'s built-in retention policy (`beforeSettings { caches { cleanup = Cleanup.ALWAYS ... } }`), paired with a nightly systemd timer pruning stale emulator temp images.
3. **Workspace Cross-Contamination:** Generated protobuf/KSP files or a stale `release.apk` left in an uncleaned workspace can get picked up by `archiveArtifacts '**/*.apk'` on the next build. Fix: Run `cleanWs(deleteDirs: true, disableDeferredWipeout: false)` in `post { always { ... } }` (which moves the workspace aside asynchronously for instant slot reuse and deletes it in the background).
4. **ADB Server & Emulator Console Port Collisions (`TCP 5037` & `5554–5585`):** By default, every `adb` client connects to `127.0.0.1:5037`. Exporting `ANDROID_ADB_SERVER_PORT = "${5037 + (env.EXECUTOR_NUMBER as int)}"` isolates each executor's `adb` server control socket, **but** separate `adb` servers sharing one host network namespace still scan local emulator console ports (`5554–5585`)! For true multi-emulator isolation on one bare-metal KVM box, run each executor inside its own **container network namespace** (Docker/Podman container with `--device /dev/kvm` and private `lo`/eth0), and **never run `adb kill-server`** on shared GMD hosts—let AGP manage GMD device lifecycles directly.
5. **Stale `.lock` Files after Aborted Jobs:** If an engineer clicks the red `X` twice in Jenkins (sending hard `SIGKILL` to a build), `GRADLE_USER_HOME` can retain orphaned `.lock` files or corrupted journal state if shared unsafely across older Gradle versions. Fix: Use `timeout(time: 40, unit: 'MINUTES')` for graceful `SIGTERM` first, isolate mutable `GRADLE_USER_HOME` per executor slot (`/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}`), and rely on the **remote HTTP build cache** to share outputs cleanly across all slots!

**3. The Groovy `"""` vs `'''` Secret-Masking Trap.**
Look closely at the difference between two one-character changes in a `Jenkinsfile`:
- **🔴 Broken (`"""` double quotes):** `sh """ ./gradlew bundleRelease -PstorePass=${STORE_PASS} """` — Groovy evaluates `${STORE_PASS}` *inside the Controller JVM* before handing the literal string `"./gradlew bundleRelease -PstorePass=MyProdSecret99"` to the `sh` step. Jenkins logs a security warning because CPS checkpoints that literal string to disk, and any process on the Linux agent running `ps -ef` sees `-PstorePass=MyProdSecret99` in clear text!
- **🟢 Safe (`'''` single quotes):** `sh ''' ./gradlew :app:bundleRelease '''` — Groovy passes the literal un-interpolated script to `/bin/sh`. Jenkins injects `STORE_PASS` directly into the child process's `envp` memory table, masks its value in console output streams, and Gradle reads `providers.environmentVariable("STORE_PASS")` directly from memory without touching `/proc/<pid>/cmdline`!

### 5 · 💻 Example

```groovy
// fragment
// 🔴 Naive / Insecure Jenkinsfile — Runs on Controller, interpolates secrets, collides on ADB port 5037!
pipeline {
    agent any // ❌ Can schedule directly onto the Jenkins Controller!
    stages {
        stage('Build & Sign') {
            steps {
                withCredentials([
                    file(credentialsId: 'upload-keystore', variable: 'KEYSTORE_FILE'),
                    string(credentialsId: 'keystore-pass', variable: 'KEYSTORE_PASS')
                ]) {
                    // ❌ SECURITY BUG: Double-quoted """ interpolates secret in Groovy CPS & exposes via ps aux!
                    sh """
                        ./gradlew assembleRelease connectedAndroidTest \
                          -Pandroid.injected.signing.store.file=${KEYSTORE_FILE} \
                          -Pandroid.injected.signing.store.password=${KEYSTORE_PASS}
                    """
                }
            }
        }
    }
}
```

```kotlin
// 🟢 Per-slot /var/jenkins-cache/gradle-slot-<N>/init.d/cache-retention.init.gradle.kts
// Must reside inside EACH slot's $GRADLE_USER_HOME/init.d/ (overriding GRADLE_USER_HOME skips ~/.gradle/init.d/)!
beforeSettings {
    caches {
        cleanup = Cleanup.ALWAYS
        releasedWrappers.setRemoveUnusedEntriesAfterDays(14)
        snapshotWrappers.setRemoveUnusedEntriesAfterDays(3)
        downloadedResources.setRemoveUnusedEntriesAfterDays(14)
        createdResources.setRemoveUnusedEntriesAfterDays(7)
        buildCache.setRemoveUnusedEntriesAfterDays(7)
    }
}
```

```groovy
// 🟢 Production-Grade Jenkins Shared Library (vars/androidPipeline.groovy in 'mobile-jenkins-lib' repo)
def call(Map config = [:]) {
    String targetAppModule = config.get('appModule', ':app')
    int buildTimeoutMinutes = config.get('timeoutMinutes', 45)
    boolean isMainOrRelease = (env.BRANCH_NAME == 'main' || env.TAG_NAME != null)
    String cacheCredId = (env.BRANCH_NAME == 'main') ? 'gradle-cache-writer' : 'gradle-cache-reader'

    pipeline {
        // ✅ 'agent none' at root holds zero executors while scheduling; each parallel branch claims its own isolated slot!
        agent none

        options {
            timestamps()
            ansiColor('xterm')
            timeout(time: buildTimeoutMinutes, unit: 'MINUTES')
            buildDiscarder(logRotator(numToKeepStr: '30', artifactNumToKeepStr: '10'))
            // ✅ Abort superseded PR commits; NEVER abort in-flight main cache writers or release tags!
            disableConcurrentBuilds(abortPrevious: !isMainOrRelease)
        }

        environment {
            CI = 'true'
            APP_MODULE = "${targetAppModule}"
            GRADLE_OPTS = '-Dorg.gradle.daemon.idletimeout=600000 -Dorg.gradle.console=plain'
            GRADLE_CACHE_PUSH = "${env.BRANCH_NAME == 'main'}"
        }

        stages {
            stage('Parallel Verification') {
                parallel {
                    stage('Static Analysis & Unit Tests') {
                        agent { label 'linux-kvm-android' }
                        steps {
                            withCredentials([usernamePassword(
                                credentialsId: cacheCredId,
                                usernameVariable: 'GRADLE_CACHE_USER',
                                passwordVariable: 'GRADLE_CACHE_TOKEN'
                            )]) {
                                sh '''
                                    export GRADLE_USER_HOME="/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}"
                                    git clean -fdx
                                    grep -q '^distributionSha256Sum=' gradle/wrapper/gradle-wrapper.properties
                                    ./gradlew spotlessCheck detektDebug lintRelease testDebugUnitTest "${APP_MODULE}:assembleRelease" --stacktrace
                                '''
                            }
                        }
                        post {
                            always {
                                junit allowEmptyResults: true, testResults: '**/build/test-results/**/*.xml'
                                recordIssues enabledForFailure: true, tools: [
                                    androidLintParser(pattern: '**/build/reports/lint-results-*.xml'),
                                    detekt(pattern: '**/build/reports/detekt/*.xml')
                                ]
                                cleanWs(deleteDirs: true)
                            }
                        }
                    }

                    stage('ATD Instrumentation Shard 0/2') {
                        agent { label 'linux-kvm-android' }
                        steps {
                            withCredentials([usernamePassword(
                                credentialsId: 'gradle-cache-reader',
                                usernameVariable: 'GRADLE_CACHE_USER',
                                passwordVariable: 'GRADLE_CACHE_TOKEN'
                            )]) {
                                sh '''
                                    export GRADLE_USER_HOME="/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}"
                                    export ANDROID_ADB_SERVER_PORT="$((5037 + EXECUTOR_NUMBER))"
                                    git clean -fdx
                                    ./gradlew "${APP_MODULE}:pixel6Api34AtdDebugAndroidTest" \
                                      -Pandroid.testInstrumentationRunnerArguments.numShards=2 \
                                      -Pandroid.testInstrumentationRunnerArguments.shardIndex=0 \
                                      --stacktrace
                                '''
                            }
                        }
                        post {
                            always {
                                junit allowEmptyResults: true, testResults: '**/build/outputs/androidTest-results/**/*.xml'
                                cleanWs(deleteDirs: true)
                            }
                        }
                    }

                    stage('ATD Instrumentation Shard 1/2') {
                        agent { label 'linux-kvm-android' }
                        steps {
                            withCredentials([usernamePassword(
                                credentialsId: 'gradle-cache-reader',
                                usernameVariable: 'GRADLE_CACHE_USER',
                                passwordVariable: 'GRADLE_CACHE_TOKEN'
                            )]) {
                                sh '''
                                    export GRADLE_USER_HOME="/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}"
                                    export ANDROID_ADB_SERVER_PORT="$((5037 + EXECUTOR_NUMBER))"
                                    git clean -fdx
                                    ./gradlew "${APP_MODULE}:pixel6Api34AtdDebugAndroidTest" \
                                      -Pandroid.testInstrumentationRunnerArguments.numShards=2 \
                                      -Pandroid.testInstrumentationRunnerArguments.shardIndex=1 \
                                      --stacktrace
                                '''
                            }
                        }
                        post {
                            always {
                                junit allowEmptyResults: true, testResults: '**/build/outputs/androidTest-results/**/*.xml'
                                cleanWs(deleteDirs: true)
                            }
                        }
                    }
                }
            }

            stage('Release Sign & Internal Upload') {
                when {
                    buildingTag()
                    // ✅ Evaluate tag condition BEFORE claiming a linux-kvm-android executor & git checkout!
                    beforeAgent true
                }
                agent { label 'linux-kvm-android' }
                steps {
                    // ✅ 'file' credential copies keystore to an ephemeral temp path outside workspace & deletes on exit!
                    withCredentials([
                        file(credentialsId: 'play-upload-keystore', variable: 'UPLOAD_STORE_FILE'),
                        string(credentialsId: 'play-upload-store-pass', variable: 'UPLOAD_STORE_PASSWORD'),
                        string(credentialsId: 'play-upload-key-alias', variable: 'UPLOAD_KEY_ALIAS'),
                        string(credentialsId: 'play-upload-key-pass', variable: 'UPLOAD_KEY_PASSWORD'),
                        file(credentialsId: 'play-service-account-json', variable: 'GOOGLE_APPLICATION_CREDENTIALS')
                    ]) {
                        // ✅ SINGLE-QUOTED sh '''...''' — Zero Groovy secret interpolation!
                        sh '''
                            export GRADLE_USER_HOME="/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}"
                            git clean -fdx
                            ./gradlew "${APP_MODULE}:bundleRelease" "${APP_MODULE}:publishReleaseBundle" --track internal --stacktrace
                        '''
                    }
                }
                post {
                    always {
                        archiveArtifacts allowEmptyArchive: false, artifacts: 'app/build/outputs/bundle/release/*.aab, app/build/outputs/mapping/release/mapping.txt'
                        cleanWs(deleteDirs: true)
                    }
                }
            }
        }
    }
}
```

```groovy
// 🟢 Repo-level Declarative Jenkinsfile — Every one of the 20 Android repos needs only 6 lines!
@Library('mobile-jenkins-lib@v2.4.0') _

androidPipeline(
    appModule: ':app',
    timeoutMinutes: 40
)
```

**🔍 Step-by-step dry run — tracing two concurrent jobs on one bare-metal Jenkins KVM host:**

| Step | Event on Host `kvm-node-03` | Executor 0 (`PR-88` ATD Shard 0) | Executor 1 (`Tag v4.12.0` Release Sign) | Why Zero Cross-Contamination Occurs |
|---:|---|---|---|---|
| **1** | Controller parses `agent none` root | `Built-In Node` holds 0 executors; stage claims Slot `0` | Stage `buildingTag()` claims Slot `1`; `abortPrevious: false` | Controller CPU/secrets completely isolated from build JVMs. |
| **2** | Namespace & Port Binding | `GRADLE_USER_HOME=.../slot-0`, `ADB_PORT=5037` | `GRADLE_USER_HOME=.../slot-1` | Disjoint lockfiles, disjoint workspaces, and independent `adb` server sockets! |
| **3** | Execution & Credential Binding | Runs ATD Shard `0/2` using `gradle-cache-reader` | Enters `withCredentials`; binds temp `UPLOAD_STORE_FILE` outside workspace | Single-quoted `sh '''...'''` passes signing passwords strictly in `envp`, invisible to Slot `0`'s `ps aux`. |
| **4** | Per-Stage `post { always }` | Publishes JUnit XML; `cleanWs()` wipes Slot `0` workspace | Archives `.aab` + `mapping.txt`; `withCredentials` shreds temp `.jks` + `.json`; `cleanWs()` | Zero leftover `.apk`, `.jks`, or untracked generated files on disk. |

### 6 · ⚠️ Caveats & gotchas
- **Always pair stage-level `when { buildingTag() }` with `beforeAgent true`—and enable *Discover tags* in Multibranch jobs!** Without `beforeAgent true`, Jenkins allocates a `linux-kvm-android` executor and runs a full Git checkout on every PR build just to skip the release stage; furthermore, Jenkins **Multibranch Pipeline** jobs ignore Git tag pushes completely unless you add the **Discover tags** (`TagDiscoveryTrait`) behavior in the branch source configuration!
- **Never omit per-branch `agent` blocks inside `parallel` stages!** If you declare a single `agent { label 'linux-kvm-android' }` at the top of `pipeline` and omit `agent` inside `parallel` branches, all three parallel branches execute `git` and `./gradlew` concurrently inside **the exact same `WORKSPACE` directory**, corrupting `build/` outputs! Declaring `agent none` at pipeline root and `agent { label ... }` per parallel stage allocates an independent executor workspace for every branch.
- **Pin Shared Library versions (`@Library('mobile-jenkins-lib@v2.4.0')`), or test library PRs before merging to `main`:** If 20 repos bind to `@Library('mobile-jenkins-lib@main')`, a syntax typo in `androidPipeline.groovy` breaks **all 20 Android teams** instantaneously.
- **In-process Script Approval (`ScriptSecurityException`):** Jenkins sandboxes Groovy methods inside `Jenkinsfile`s to prevent arbitrary `Runtime.exec` on the Controller. Keep complex parsing inside shell scripts (`python3` / `./gradlew` tasks on the Agent) rather than clever Groovy reflection that requires administrator whitelist approvals.
- **Inbound JNLP/WebSocket agents beat SSH agents inside dynamic cloud VPCs:** With inbound WebSocket mode (`-webSocket`), agents initiate outbound TLS (`443`) to the Controller—requiring zero inbound firewall ports opened into build subnets.

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Jenkins masks secrets automatically, so `sh \"./gradlew -Ppass=${PASS}\"` is safe"* | Console output shows `****`, **but** Groovy string interpolation happens *before* the shell step executes—leaking the secret into Controller `build.xml` metadata and the Linux `/proc/<pid>/cmdline` process table. Always use `'''` + env vars! |
| *"Running `clean` (`./gradlew clean assembleDebug`) fixes dirty Jenkins workspaces"* | `./gradlew clean` only deletes registered `build/` folders; untracked files generated at project root or renamed subprojects survive. Only `git clean -fdx` / `cleanWs()` restores git parity. |
| *"Jenkins Shared Libraries replace Gradle Convention Plugins"* | Never put Gradle build logic inside Groovy `Jenkinsfile` helpers—developers cannot run `androidPipeline.groovy` locally on their laptops! Keep build logic in **`build-logic` convention plugins** so `./gradlew check` behaves identically locally and on Jenkins; keep Jenkins Shared Libraries thin (credentials, agent routing, reporting). |

### 8 · ✅❌ Pros & cons

| Architecture | ✅ Pros | ❌ Cons |
|---|---|---|
| **Jenkins + Bare-Metal KVM / Mac Fleet** | Unbeatable NVMe/CPU raw speed; direct USB hardware rack support; full VPC sovereignty; predictable fixed hardware cost | Dedicated DevOps/Platform maintenance tax (plugin upgrades, CVE patching, disk/OS fleet automation) |
| **Jenkins + Kubernetes Ephemeral Pods** | Zero workspace contamination; elastic pod scaling; clean YAML pod templates | Nested `/dev/kvm` access on managed cloud K8s (`EKS`/`GKE`) requires bare-metal node pools or privileged device plugins |
| **Shared Libraries (`vars/`)** | Single-PR governance across dozens of mobile repositories | Debugging CPS serialization errors (`NotSerializableException` on Groovy closures) is notoriously arcane |

### 9 · 🎯 When to use / avoid

| Do | Instead of |
|---|---|
| Set Controller executors to `0` and label every agent pool | Letting lightweight or `agent any` pipelines run on the Controller |
| Allocate a distinct `agent` node per `parallel` stage (or combine tasks in 1 `./gradlew` command) | Running 3 concurrent `./gradlew` processes mutating the same `WORKSPACE` folder |
| Keep build tasks in Gradle `build-logic` and orchestration in `vars/androidPipeline.groovy` | Writing 500 lines of untestable Groovy business logic inside `Jenkinsfile` |
| Configure Gradle `init.d` cache retention + `cleanWs()` | Manually SSHing into build servers every month when `/` hits 100% disk usage |

### 10 · 🔍 How to observe it
```bash
# 1. Audit a stateful Jenkins Linux agent for zombie Gradle / Kotlin daemons & their uptime:
jps -mlvV | grep -E 'GradleDaemon|KotlinCompileDaemon'

# 2. Check disk breakdown across executor Gradle slots & Android SDK/AVD directories:
du -sh /var/jenkins-cache/gradle-slot-* ~/.android/avd 2>/dev/null

# 3. Verify separate ADB server daemons are listening on per-executor ports (5037, 5038, ...):
ss -tlnp | grep adb
```

### 11 · 📚 References
- Jenkins Pipeline Syntax & Declarative `Jenkinsfile` Reference — <https://www.jenkins.io/doc/book/pipeline/syntax/>
- Jenkins Security Advisory: Groovy String Interpolation of Credentials — <https://www.jenkins.io/doc/book/pipeline/jenkinsfile/#string-interpolation>
- Jenkins Shared Libraries Guide — <https://www.jenkins.io/doc/book/pipeline/shared-libraries/>
- Jenkins Controller Security & Agent Isolation — <https://www.jenkins.io/doc/book/security/controller-isolation/>

---

## GitHub Actions vs Jenkins vs Bitrise / GitLab CI — Staff Decision Matrix

### 1 · In one line
Choose **GitHub Actions** (or **Bitrise**) when developer velocity and zero infrastructure maintenance dominate, graduate to **GitHub Actions + Ephemeral Self-Hosted Runners via Actions Runner Controller (`ARC`)** when SaaS per-minute bills cross dedicated-engineer cost, and choose **Jenkins** (or **Self-Managed GitLab**) only when strict VPC sovereignty or custom physical USB hardware labs mandate self-hosted control planes.

### 2 · The problem it solves

> 🌍 **Real-world analogy:** Choosing a CI platform is identical to choosing between **ride-sharing (`Bitrise` / `GitHub Hosted`)**, **leasing a corporate shuttle fleet (`GitHub Actions + Self-Hosted K8s Runners`)**, and **operating your own private bus depot with full-time mechanics (`Jenkins`)**. Calling an Uber for 3 people costs pennies and zero mechanic salaries; calling 800 Ubers every morning bankrupts the company—yet hiring two full-time mechanics when your startup only has 4 engineers starves product development.

| Decision mistake | What it actually cost you in production |
|---|---|
| **Standing up self-hosted Jenkins for an 8-engineer startup to "save SaaS runner fees"** | 15% of a senior Android engineer's week vanishes into Jenkins plugin CVEs, broken Let's Encrypt certs, and full disks—costing ~$30,000/year in engineering salary to save ~$3,600/year in cloud minutes! |
| **Staying purely on default hosted runners with 150 Android engineers pushing 400 PR runs/day** | SaaS runner overages soar past $12,000–$25,000/month while builds still pay 60–90 s per job downloading 2 GB cache tarballs over network storage. |
| **Picking a cloud-only CI vendor in a regulated bank or automotive OEM** | Security compliance blocks outbound internet access to internal Maven/Artifactory or physical CAN-bus head-unit test benches six months into migration. |

### 3 · Why it was designed this way
- **The forcing constraint:** CI platform economics are governed by a two-term cost equation:
  **`Total Monthly CI Cost = (Monthly Build Minutes × Per-Minute Runner Rate) + (Platform Engineering Hours × Fully-Loaded Hourly Cost) + (Queue Wait Time × Developer Idle Cost)`**.
- **The control-plane vs data-plane invariant:** Modern CI separates the **Control Plane** (webhook ingestion, YAML/DAG scheduling, OIDC token minting, PR UI checks) from the **Data Plane** (the Linux/macOS compute executing `./gradlew`). You almost never need to self-host the *control plane* just to get fast bare-metal *data-plane* compute!
- **Why hybrid runners change the break-even curve:** Tools like **Actions Runner Controller (ARC)** on Kubernetes (or GitLab Runner autoscalers) keep GitHub/GitLab's zero-maintenance SaaS control plane and OIDC security while running ephemeral pods on cheap spot/bare-metal Linux KVM servers inside your own VPC.

### 4 · 🏗️ How it works internally

```mermaid
flowchart TD
    Question["What is your binding organizational constraint?"] --> AirGap{"Air-gapped VPC or Custom USB Hardware Racks?"}
    AirGap -->|"Yes"| SelfCtrl["Jenkins or Self-Managed GitLab + Bare-Metal/Rack Agents"]
    AirGap -->|"No (Cloud Control Plane OK)"| TeamSize{"Monthly Android CI Minutes?"}
    TeamSize -->|"< 40,000 min/mo (~1-20 Android Devs)"| Hosted["GitHub Hosted Runners or Bitrise Managed Mobile PaaS"]
    TeamSize -->|"40,000 - 150,000 min/mo"| Larger["GitHub Larger Runners + Remote HTTP Gradle Cache"]
    TeamSize -->|"> 150,000 min/mo (~50+ Android Devs)"| HybridARC["GitHub Control Plane + Self-Hosted Ephemeral K8s Runners (ARC)"]
```

**Comprehensive Staff Engineering Trade-Off Matrix:**

| Dimension | GitHub Actions (Hosted / Larger) | GitHub Actions + Self-Hosted ARC | Jenkins (Self-Hosted Controller + Agents) | Bitrise (Mobile PaaS) | GitLab CI (SaaS / Self-Managed) |
|---|---|---|---|---|---|
| **Initial Setup Cost** | 🟢 **Hours** (native to GitHub PRs & Merge Queue) | 🟠 **1–2 Weeks** (K8s cluster + ARC + image pipeline) | 🔴 **2–4 Weeks** (Controller HA, SSO, plugins, agent fleet) | 🟢 **1–2 Hours** (turnkey Android/iOS steps & UI) | 🟢 **Hours** (SaaS) / 🟠 **1–2 Weeks** (Self-managed) |
| **Linux KVM Emulator Speed** | 🟢 Good (`ubuntu-latest`: 4-core/16 GB public, 2-core/7 GB private; fast on 4/8/16-core Larger) | 🟢 **Blazing** on bare-metal KVM nodes | 🟢 **Blazing** on dedicated bare-metal NVMe hosts | 🟢 Tuned mobile Linux KVM & Apple Silicon M-series stacks | 🟢 Good on SaaS Linux / Blazing on bare-metal Runner |
| **Gradle Cache Throughput** | 🟠 Action Cache capped at 10 GB (pair with external HTTP cache) | 🟢 In-cluster NVMe remote HTTP cache (`< 5 ms` RTT) | 🟢 Local LAN HTTP cache + warm slot caches | 🟢 Built-in managed Bitrise Remote Build Cache add-on | 🟠 S3/GCS runner cache (pair with HTTP Gradle cache) |
| **Secrets & OIDC Security** | 🟢 **Gold standard** (Native OIDC, Protected Environments) | 🟢 Native OIDC (must enforce **ephemeral** `--ephemeral` pods!) | 🟠 Manual Vault/Credentials Binding; Groovy CPS pitfalls | 🟢 Managed Keystore/Service-Account vault; OIDC support | 🟢 Native OIDC `id_tokens` + Protected Variables |
| **Physical USB Device Racks** | ❌ Hosted: No | 🟢 Yes (attach runner agent to lab host) | 🟢 **Industry standard** (`label 'usb-pos-rack'`) | ❌ Cloud-only (integrates with FTL / BrowserStack) | 🟢 Yes via tagged self-hosted `gitlab-runner` |
| **Ops Maintenance Burden** | 🟢 **Near Zero** | 🟠 Medium (runner AMI/container & K8s node patching) | 🔴 **High** (Controller JVM, plugin upgrades, security advisories) | 🟢 **Near Zero** (mobile toolchains pre-maintained) | 🟢 Low (SaaS) / 🟠 Medium (Self-managed) |

### 5 · 💻 Example

**Derived Break-Even Arithmetic (Transparent Formula — Plug in Your Own Team's Numbers):**
Let's derive the monthly compute vs engineering maintenance trade-off across three realistic Android team scales (assuming `22` workdays/month, `2.5` pushes per PR, and `18` minutes of total JVM + 4-shard emulator compute per push after remote Gradle caching):

```text
Formula:
  Pushes_Per_Month      = Android_Devs × PRs_Per_Dev_Per_Day × Pushes_Per_PR × 22_Days
  Monthly_Billable_Mins = Pushes_Per_Month × Compute_Minutes_Per_Push (including main & merge_group ~1.3x)
```

| Team Profile | Derived Monthly CI Minutes (Illustrative Arithmetic) | Hosted Larger Runner Compute Estimate (`~$0.016–$0.032/min` Larger Linux 4–8 core) | Self-Hosted Bare-Metal + Ops Engineer Allocation (`~0.25–0.5 FTE` @ `$180k/yr` = `$3,750–$7,500/mo` + hardware) | Staff Recommendation |
|---|---|---|---|---|
| **1. Seed / Series A (`6` Devs)** | `6 × 0.8 PR/d × 2.5 × 22 × 18 min × 1.3` ≈ **`~6,200 min/mo`** | **`~$100 – $200 / mo`** (`~$50/mo` on standard 2-core `$0.008/min`) | `~$4,000+/mo` (dominated by engineer maintenance time!) | ✅ **100% Hosted GitHub Actions** (or **Bitrise** if also shipping iOS with zero CI staff). |
| **2. Growth (`25` Devs)** | `25 × 0.8 × 2.5 × 22 × 18 × 1.3` ≈ **`~25,700 min/mo`** | **`~$410 – $820 / mo`** | `~$4,300+/mo` | ✅ **Hosted Larger Runners (4–8 core) + Remote HTTP Gradle Cache** (cache cuts build time in half for pennies). |
| **3. Scale-Up (`120` Devs, large monorepo `35 min` compute/push)** | `120 × 0.8 × 2.5 × 22 × 35 × 1.3` ≈ **`~240,000 min/mo`** | **`~$3,840 – $7,680 / mo`** (plus 10× if KMP/iOS macOS minutes included!) | `~$1,200/mo` bare-metal KVM servers + `0.25 FTE` (`~$3,750/mo`) = **`~$4,950/mo`** *with 2–3× faster NVMe builds* | ✅ **GitHub Control Plane + Ephemeral Self-Hosted K8s Runners (ARC)** + co-located LAN Gradle Cache! |
| **4. Regulated Enterprise / Automotive (`300` Devs + USB Hardware Lab)** | **`~600,000+ min/mo`** inside private VPC + physical CAN-bus benches | Cloud runners blocked by VPC / USB physics | Dedicated 2–3 engineer Mobile Infra team already funded | ✅ **Jenkins (0-executor Controller + K8s/Rack Agents)** or **GitHub Enterprise + Self-Hosted Fleet**. |

```yaml
# 🟢 Hybrid Pattern: Targeting an Ephemeral Self-Hosted Bare-Metal ARC Runner Pool in GitHub Actions
jobs:
  verify-fast-nvme:
    # Routes to Actions Runner Controller (ARC) RunnerScaleSet inside your AWS/GCP/Bare-Metal VPC;
    # every pod runs '--ephemeral' (destroys itself after 1 job) with LAN access to Remote Gradle Cache!
    runs-on: android-kvm-arc-8core
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: gradle/actions/setup-gradle@v4
        with:
          # Disabled GitHub 10 GB WAN cache because LAN HTTP Gradle Cache is 10 Gbps local!
          cache-disabled: true
      - run: ./gradlew check :app:assembleRelease --console=plain --stacktrace
```

### 6 · ⚠️ Caveats & gotchas
- **NEVER attach self-hosted GitHub Actions runners to a public open-source repository!** Any anonymous attacker can open a fork PR modifying `.github/workflows/ci.yml` to run a crypto-miner, steal cloud instance metadata (`169.254.169.254`), or persist a backdoor on a non-ephemeral self-hosted runner. GitHub explicitly warns against public-repo self-hosted runners unless isolated in strict single-use VM sandboxes gated by maintainer approval.
- **Bitrise credit math with high concurrency:** Bitrise pre-installs Android SDKs, NDKs, Ruby, and Fastlane cleanly, saving days of setup for small mobile teams—but credit burn scales with VM size (`Medium` vs `Large`/`XLarge` Linux KVM). Always enable Bitrise's Gradle Remote Build Cache before upgrading machine tiers.
- **Hidden cost of CI queue wait time:** Saving $1,000/month on runner hardware by capping concurrency so 40 engineers wait 35 minutes in a build queue burns tens of thousands of dollars per month in context-switching engineering salary. Measure **p95 PR-to-merge wall-clock**, not just cloud invoice total.

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Moving from GitHub Actions to Jenkins is the only way to use bare-metal Linux servers"* | You can register bare-metal ephemeral runners directly into GitHub Actions (via **ARC** or VM scale sets), keeping GitHub's UI, Merge Queue, and OIDC while running on your own silicon. |
| *"Self-hosted runners are free once we buy the Mac minis / Linux boxes"* | Hardware depreciation is the smallest line item; OS upgrades, Xcode/NDK image baking, disk/network outages, and security hardening consume real Platform Engineering headcount. |
| *"GitLab CI and GitHub Actions cache Gradle identically"* | GitLab's built-in job `cache:` zips paths inside `${CI_PROJECT_DIR}` to S3/GCS (requiring `GRADLE_USER_HOME=${CI_PROJECT_DIR}/.gradle`), whereas GitHub's `setup-gradle` deduplicates content-addressed archives outside the workspace. |

### 8 · ✅❌ Pros & cons

| Strategy | ✅ Pros | ❌ Cons |
|---|---|---|
| **Managed Cloud Runners (`GitHub` / `Bitrise`)** | Instant elasticity (burst from 0 to 50 shards at 4 PM PR rush); zero infra maintenance | Slower WAN cache hydration; per-minute variable billing; no custom USB devices |
| **Hybrid Control Plane + Self-Hosted Ephemeral Fleet (`ARC`)** | Best of both worlds: zero Jenkins UI maintenance + 10 Gbps LAN cache & cheap bare-metal KVM | Requires Kubernetes/VM image automation and strict `--ephemeral` runner hygiene |
| **Full Self-Hosted (`Jenkins` / `GitLab Self-Managed`)** | 100% air-gapped autonomy; zero external SaaS dependency during GitHub/cloud outages | Highest operational surface area (auth, backups, controller upgrades, plugin CVEs) |

### 9 · 🎯 When to use / avoid

| Do | Instead of |
|---|---|
| Exhaust Remote HTTP Build Cache + `concurrency` cancel + `aosp-atd` optimizations first | Re-platforming your entire CI system because uncached builds take 45 minutes |
| Use `--ephemeral` single-use containers/VMs for every self-hosted GitHub/GitLab runner | Running long-lived stateful self-hosted GitHub runners without workspace/daemon isolation |
| Standardize build logic inside Gradle (`./gradlew verifyCi`) before any CI migration | Encoding build logic in 40 vendor-specific Bitrise steps or Jenkins plugins that lock you in |

### 10 · 🔍 How to observe it
```bash
# 1. Inspect GitHub Actions billable runner-minute consumption across workflows via GitHub API:
gh api /orgs/<org>/settings/billing/actions

# 2. Measure actual queue-wait latency vs execution duration on recent CI runs:
gh run list --limit 30 --json name,createdAt,runStartedAt,updatedAt
```

### 11 · 📚 References
- GitHub Docs: Actions Runner Controller (ARC) for Kubernetes — <https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners-with-actions-runner-controller/about-actions-runner-controller>
- GitHub Docs: Security Hardening for Self-Hosted Runners — <https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners#self-hosted-runner-security>
- Bitrise Android DevOps & Remote Build Cache Documentation — <https://devcenter.bitrise.io/en/builds/caching/gradle-remote-build-cache.html>
- GitLab CI/CD Runner Architecture & Autoscaling — <https://docs.gitlab.com/runner/>

---

## Signing, Fastlane, Gradle Play Publisher & Staged Release Trains

### 1 · In one line
Enrol in **Play App Signing** (separating your resettable **Upload Key** from Google's HSM **App Signing Key**), enforce strictly monotonic **`versionCode`** increments, automate track promotions via **Fastlane** or **Gradle Play Publisher**, and wire a **Play Vitals Watchdog** to halt degraded staged rollouts automatically before 100% fleet exposure.

### 2 · The problem it solves

> 🌍 **Real-world analogy:** On a backend web server, rolling back a buggy deployment `v4.12.0` to `v4.11.0` is flipping a load-balancer switch—every browser immediately hits the healthy `v4.11.0` container. Shipping an Android release is **launching firmware onto millions of disconnected Mars rovers**: once 5% of phones install `versionCode 41200001` and migrate their local Room SQLite database from schema `v18` to `v19`, the Android OS **physically refuses** to install `41100099` (`INSTALL_FAILED_VERSION_DOWNGRADE`) because `v18` code reading a `v19` database would crash on boot! Your only two levers are **closing the launch pad gate** (**Halt Rollout**) for the remaining 95% and **launching a rescue probe `41201001` (`v4.12.1`, strictly `> 41200001`)** for the 5%.

> 🔑 **Beginner bridge — the two separate locks in release automation:** Every automated Google Play release passes through **two completely separate locks** that newcomers frequently confuse under the single word "signing." **Lock 1 (Artifact Byte Signature)** uses your `.jks` Upload Key (`UPLOAD_STORE_FILE`) inside Gradle to cryptographically stamp the `.aab` ZIP bytes, proving the binary itself came from your build pipeline unaltered. **Lock 2 (HTTPS API Caller Identity)** uses a Google Cloud OIDC token or Service Account (`google-github-actions/auth@v2` / `GOOGLE_APPLICATION_CREDENTIALS`) in the HTTPS `Authorization: Bearer` header, proving your CI runner is authorized to call the Google Play Android Publisher API.

| Release-engineering trap | What it actually cost you in production |
|---|---|
| **Registering your local/CI Upload Key SHA-256 in Firebase / Google Cloud OAuth / `assetlinks.json`** | Everything works on local release builds, then **100% of Play Store users fail Google Sign-In, Maps, Passkeys, and App Links** because Play re-signed their APKs with the App Signing Key! |
| **Hardcoding `versionCode = 42` in `build.gradle.kts` via manual PR bumps** | Two release candidates or hotfix branches collide on `versionCode 43`; Play Console rejects the upload (`Version code 43 has already been used`). |
| **Shipping straight to `100%` Production on Friday afternoon without automated vitals checks** | An R8 or OEM-specific crash hits your entire active install base over the weekend, tanking your Play Store star rating and crossing Google's **1.09% crash bad-behavior threshold** (demoting store search ranking!). |
| **Believing Play Console's "Halt rollout" rolls existing affected devices back to the previous version** | Halting stops *new* updates, leaving the 5% cohort stuck crashing on `v4.12.0` until a forward hotfix (`versionCode + 1`) ships. |

### 3 · Why it was designed this way
- **The forcing constraint:** Android's package security model binds **application identity and private `/data/data/<package>` sandbox ownership** permanently to two OS-enforced invariants inside `PackageManagerService`:
  1. **Cryptographic Signature Continuity** (verified via APK Signature Scheme v2/v3 full-file Merkle hashes, plus optional v3 proof-of-rotation lineage).
  2. **Monotonic Version Ordering (`newPkg.longVersionCode >= installedPkg.longVersionCode`)**, preventing replay/downgrade attacks that reintroduce patched CVEs or corrupt forward-migrated on-device databases.
- **Why two keys (`Upload Key` vs `App Signing Key`) exist:** Because App Bundles (`.aab`) defer APK split generation to Google Play, Play *must* hold the final signing key in hardware security modules (HSMs) to sign the generated per-ABI/per-density splits. Separating the **Upload Key** (held in your CI vault solely to authenticate uploads to Play Console) means a leaked CI secret or lost laptop never destroys your Play Store app listing—an admin simply requests an Upload Key reset in Play Console!
- **The Staged Release Invariant:** **Build once, promote binary-identically (`internal -> alpha/beta -> staged production 1% -> 5% -> 20% -> 50% -> 100%`).** Never recompile `:app:bundleRelease` when moving from QA to Production—promote the **exact `versionCode` artifact** already verified on `internal` so R8 mappings, commit SHAs, and tested bytes cannot drift!

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
    CI["CI Release Job (Tag v4.12.0)"] -->|"Signs .aab with Upload Key"| PlayAPI["Google Play Android Publisher API"]
    PlayAPI -->|"Verifies Upload Key · Strips Signature"| BundleEngine["Play Split Generator (ABI + Density + Locale)"]
    BundleEngine -->|"Re-signs Splits with HSM App Signing Key"| Internal["Internal Track (QA Smoke Gate)"]
    Internal -->|"Promote Same versionCode 41200001"| Staged5["Production Staged (userFraction = 0.05)"]
    Staged5 --> Watchdog["Scheduled Play Vitals Watchdog (Reporting API)"]
    Watchdog -->|"Crash < 1.09% & ANR < 0.47%"| Ramp["Ramp 20% -> 50% -> 100%"]
    Watchdog -->|"Spike Detected!"| HaltHotfix["API status='halted' + Hotfix v4.12.1 (41201001)"]
```

**1. The SHA-256 Certificate Mismatch Anatomy (and How to Never Hit It Again).**
When Play App Signing re-signs your splits, `PackageManager.getPackageInfo(..., GET_SIGNING_CERTIFICATES)` on user devices returns **Google's App Signing certificate**, *not* your Upload certificate! Every external verifier that checks caller authenticity compares against that runtime certificate:
- **Google Cloud OAuth 2.0 Android Client IDs** (Google Sign-In / Credential Manager)
- **Firebase Android App registrations** (`google-services.json` OAuth clients, App Check Play Integrity)
- **Google Maps / Places Android API key restrictions**
- **Passkeys & Android App Links** (`https://yourdomain.com/.well-known/assetlinks.json` `sha256_cert_fingerprints`)

Always copy the **App signing key certificate (SHA-256)** from **Play Console → Test and release → Setup → App integrity** into all four places (alongside your debug/upload SHA-256 for local testing)!

**2. `versionCode` Monotonicity Strategies (CI Formula vs Play API Lookup).**
Android's `versionCode` max ceiling is `2,100,000,000` (`Int.MAX_VALUE` headroom reserved by Play at `2.1B`). Two battle-tested deterministic schemes avoid git-commit races:
- **Scheme A — Semantic Slot Arithmetic (Best for structured `major.minor.patch` release branches):**
  `versionCode = major * 10_000_000 + minor * 100_000 + patch * 1_000 + buildPatchOffset`
  Example: `v4.12.0` build `#1` -> `4 * 10_000_000 + 12 * 100_000 + 0 * 1_000 + 1 = 41,200,001` (supports up to `major = 209`, `99` minors, `99` patches, and `999` rebuilds per patch—and naturally leaves `41,200,002..41,201,001` open for a `v4.12.1` hotfix even after `main` moves on to `v4.13.0` (`41,300,001`)!).
- **Scheme B — Play Developer API Max-Track Lookup (`google_play_track_version_codes` in Fastlane):** Queries all active Play tracks (`internal`, `alpha`, `beta`, `production`), takes `max(existingVersionCodes) + 1`. Simple for trunk-based continuous delivery, though watch out if you maintain parallel `4.12.x` hotfix and `4.13.0-beta` tracks simultaneously (a hotfix on `production` must still have a *lower* `versionCode` than `4.13.0-beta` only if `beta` testers shouldn't be stranded, OR higher if everyone converges on the next train—Scheme A makes multi-track ordering explicit!).

**3. Fastlane (`supply`) vs Gradle Play Publisher (`GPP`) — Honest Comparison:**

| Criteria | Fastlane (`Gemfile` + `Fastfile` + `supply`) | Gradle Play Publisher (`com.github.triplet.play`) |
|---|---|---|
| **Runtime & Ecosystem** | Ruby (`Bundler` + `fastlane` gem) | Pure JVM / Kotlin Gradle plugin integrated with AGP variants |
| **Multi-Platform Teams (Android + iOS)** | 🟢 **Clear Winner** — identical `bundle exec fastlane release` mental model across Xcode & Gradle | ❌ Android-only |
| **Zero-Toolchain Setup** | 🟠 Needs `ruby/setup-ruby` + `Gemfile.lock` maintenance | 🟢 **Clear Winner** — runs straight inside `./gradlew publishReleaseBundle` |
| **Keyless OIDC / ADC Auth** | 🟠 `supply` traditionally expects a `type: "service_account"` JSON key (`json_key_file` / `SUPPLY_JSON_KEY_DATA`) unless bridged via an OAuth access token or ADC-compatible `googleauth` setup | 🟢 **Native** — `useApplicationDefaultCredentials.set(true)` reads `google-github-actions/auth@v2` WIF credentials out of the box |
| **Ecosystem Integrations** | 🟢 400+ actions (`firebase_app_distribution`, Slack, Jira, GitHub Releases, Screengrab) | 🟠 Focused strictly on Google Play Store publishing, promotion, and Play listings |

**4. Automated Release Gate & Play Vitals Watchdog.**
Google Play defines explicit **Bad Behavior Thresholds** in Play Vitals: **1.09%** for **User-perceived crash rate** and **0.47%** for **User-perceived ANR rate** (crossing these penalizes Play Store discovery and surfaces warning banners). Instead of relying on an engineer refreshing Play Console on Saturday night, define a tight internal **Service Level Objective (`SLO`)** inside those cliffs (`1.00%` crash, `0.40%` ANR) and run a scheduled GitHub Actions / Jenkins cron job every 30 minutes during active staged rollouts:
1. Authenticate via OIDC (`gcloud auth application-default print-access-token --scopes=...`) for both `playdeveloperreporting` and `androidpublisher` scopes.
2. Query `crashRateMetricSet:query` and `anrRateMetricSet:query` with an explicit UTC `HOURLY` `timelineSpec`, selecting the **latest chronological hourly bucket (`rows[-1]`)** filtered to the rolling-out `versionCode`.
3. If `userPerceivedCrashRate >= 0.0100` or `userPerceivedAnrRate >= 0.0040` with `distinctUsers >= 500`, open an Edit on the **Google Play Android Publisher API (`v3`)**, **`GET` the current `tracks/production` payload first**, mutate *only* the offending release to `status: "halted"` (keeping its `userFraction` and preserving the existing `"completed"` fallback release in `releases[]`!), **`PUT`** the updated track, and `:commit` the edit!

### 5 · 💻 Example

```kotlin
// 🟢 app/build.gradle.kts — Monotonic Semantic versionCode + Guarded Signing + Gradle Play Publisher (GPP)
plugins {
    alias(libs.plugins.android.application)
    id("com.github.triplet.play") version "3.11.0"
}

val versionMajor = 4
val versionMinor = 12
val versionPatch = 0
val ciBuildOffset = providers.gradleProperty("versionOffset").map(String::toInt).getOrElse(1)
// v4.12.0 (#1) -> 41_200_001; leaves 41_201_001 free for v4.12.1 hotfix even if v4.13.0 (41_300_001) is in beta!
val computedVersionCode = versionMajor * 10_000_000 + versionMinor * 100_000 + versionPatch * 1_000 + ciBuildOffset
check(computedVersionCode < 2_100_000_000) { "Exceeded Google Play 2.1B versionCode ceiling!" }

val uploadStorePath = providers.environmentVariable("UPLOAD_STORE_FILE")

android {
    namespace = "com.example.shop"
    compileSdk = 37

    defaultConfig {
        applicationId = "com.example.shop"
        minSdk = 26
        // Matches Google Play's August 2026 API 36+ targetSdk requirement
        targetSdk = 36
        versionCode = computedVersionCode
        versionName = "$versionMajor.$versionMinor.$versionPatch"
    }

    signingConfigs {
        // ✅ Guard release signingConfig creation so PR & local builds without UPLOAD_STORE_FILE
        // still configure and execute R8 (:app:minifyReleaseWithR8 / unsigned :app:assembleRelease) cleanly!
        if (uploadStorePath.isPresent) {
            create("release") {
                storeFile = file(uploadStorePath.get())
                storePassword = providers.environmentVariable("UPLOAD_STORE_PASSWORD").orNull
                keyAlias = providers.environmentVariable("UPLOAD_KEY_ALIAS").orNull
                keyPassword = providers.environmentVariable("UPLOAD_KEY_PASSWORD").orNull
                enableV1Signing = false
                enableV2Signing = true
                enableV3Signing = true
                enableV4Signing = true
            }
        }
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            // Null on secretless PRs -> runs R8 & outputs app-release-unsigned.apk;
            // Non-null on protected release tags -> produces signed app-release.aab via :app:bundleRelease!
            signingConfig = signingConfigs.findByName("release")
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
            ndk {
                // Embeds native .so debug symbols directly into the .aab so Play symbolicates C++/NDK crashes!
                debugSymbolLevel = "FULL"
            }
        }
    }
}

// 🟢 Option A: Gradle Play Publisher (GPP) — Pure Kotlin/Gradle Play Store automation
play {
    // Reads OIDC Workload Identity Federation credentials from GOOGLE_APPLICATION_CREDENTIALS automatically
    useApplicationDefaultCredentials.set(true)
    // Default target track; overridable on CLI via `--track alpha` or `--track production`
    track.set("internal")
    releaseStatus.set(com.github.triplet.gradle.androidpublisher.ReleaseStatus.COMPLETED)
    defaultToAppBundles.set(true)
}
```

```ruby
# 🟢 Option B: Fastlane Configuration (Gemfile + fastlane/Appfile + fastlane/Fastfile)
# --- Gemfile ---
source "https://rubygems.org"
gem "fastlane", "~> 2.225"
plugins_path = File.join(File.dirname(__FILE__), "fastlane", "Pluginfile")
eval_gemfile(plugins_path) if File.exist?(plugins_path)
```

```ruby
# --- fastlane/Appfile ---
package_name("com.example.shop")
# Honest auth note: unlike GPP's `useApplicationDefaultCredentials.set(true)`, Fastlane `supply`
# traditionally expects a `type: "service_account"` JSON key (`json_key_file` / `SUPPLY_JSON_KEY_DATA`)
# rather than a WIF `external_account` file unless bridged via an access token or ADC-aware auth helper.
json_key_file(ENV["PLAY_SERVICE_ACCOUNT_JSON"]) if ENV["PLAY_SERVICE_ACCOUNT_JSON"]
```

```ruby
# --- fastlane/Fastfile ---
default_platform(:android)

platform :android do
  desc "Distribute debug/staging APK to QA testers via Firebase App Distribution"
  lane :qa_firebase do
    gradle(task: ":app:assembleRelease")
    firebase_app_distribution(
      app: ENV.fetch("FIREBASE_ANDROID_APP_ID"),
      groups: "qa-internal-testers",
      release_notes: ENV.fetch("RELEASE_NOTES", "Automated CI QA drop")
    )
  end

  desc "Build once & upload signed AAB + R8 mapping.txt to Google Play Internal track"
  lane :publish_internal do
    gradle(task: ":app:bundleRelease", flags: "--console=plain --stacktrace")
    upload_to_play_store(
      track: "internal",
      release_status: "completed",
      aab: "app/build/outputs/bundle/release/app-release.aab",
      mapping_paths: ["app/build/outputs/mapping/release/mapping.txt"],
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true
    )
  end

  desc "Promote exact verified versionCode from internal -> staged production without recompiling!"
  lane :promote_staged_production do |options|
    target_fraction = (options[:rollout] || 0.05).to_f
    target_version  = options[:version_code].to_i
    UI.user_error!("Must supply version_code!") if target_version <= 0
    target_status   = target_fraction < 1.0 ? "inProgress" : "completed"

    upload_to_play_store(
      track: "internal",
      track_promote_to: "production",
      version_code: target_version,
      # ✅ Must pass BOTH release_status and track_promote_release_status = 'inProgress' alongside
      # rollout, or `supply` defaults track promotion to a 100% 'completed' production release!
      release_status: target_status,
      track_promote_release_status: target_status,
      rollout: target_fraction < 1.0 ? target_fraction.to_s : nil,
      skip_upload_aab: true,
      skip_upload_metadata: true,
      skip_upload_images: true,
      skip_upload_screenshots: true
    )
  end
end
```

```bash
#!/usr/bin/env bash
# 🟢 scripts/play-vitals-watchdog.sh — Queries Play Developer Reporting API & Safely Auto-Halts Staged Rollouts!
set -euo pipefail

PACKAGE_NAME="com.example.shop"
ROLLING_VERSION_CODE="${1:?Usage: play-vitals-watchdog.sh <versionCode>}"
CRASH_SLO_LIMIT="0.0100" # 1.00% circuit-breaker (safely below Play's 1.09% bad-behavior cliff)
ANR_SLO_LIMIT="0.0040"   # 0.40% circuit-breaker (safely below Play's 0.47% bad-behavior cliff)
MIN_USERS_SAMPLE=500     # Require >= 500 distinct devices before halting to prevent 1%-slice statistical noise

ACCESS_TOKEN="$(gcloud auth application-default print-access-token \
  --scopes=https://www.googleapis.com/auth/playdeveloperreporting,https://www.googleapis.com/auth/androidpublisher)"

# Build 24-hour HOURLY UTC timelineSpec (offset by 4h for Play Vitals aggregation freshness)
TIMELINE_SPEC_JSON="$(python3 -c '
from datetime import datetime, timedelta, timezone
import json
end_utc = (datetime.now(timezone.utc) - timedelta(hours=4)).replace(minute=0, second=0, microsecond=0)
start_utc = end_utc - timedelta(hours=24)
def to_google_dt(timestamp):
    return {"year": timestamp.year, "month": timestamp.month, "day": timestamp.day, "hours": timestamp.hour}
print(json.dumps({"aggregationPeriod": "HOURLY", "startTime": to_google_dt(start_utc), "endTime": to_google_dt(end_utc)}))
')"

# 1. Query Crash & ANR Metric Sets (identical timelineSpec + filter shape) from Reporting API v1beta1
CRASH_JSON="$(curl -fsSL -X POST \
  "https://playdeveloperreporting.googleapis.com/v1beta1/apps/${PACKAGE_NAME}/crashRateMetricSet:query" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"timelineSpec\": ${TIMELINE_SPEC_JSON},
    \"metrics\": [\"userPerceivedCrashRate\", \"distinctUsers\"],
    \"dimensions\": [\"versionCode\"],
    \"filter\": \"versionCode = ${ROLLING_VERSION_CODE}\"
  }")"

ANR_JSON="$(curl -fsSL -X POST \
  "https://playdeveloperreporting.googleapis.com/v1beta1/apps/${PACKAGE_NAME}/anrRateMetricSet:query" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "{
    \"timelineSpec\": ${TIMELINE_SPEC_JSON},
    \"metrics\": [\"userPerceivedAnrRate\", \"distinctUsers\"],
    \"dimensions\": [\"versionCode\"],
    \"filter\": \"versionCode = ${ROLLING_VERSION_CODE}\"
  }")"

SHOULD_HALT="$(python3 -c '
import json, sys
crash_rows = json.loads(sys.argv[1]).get("rows", [])
anr_rows = json.loads(sys.argv[2]).get("rows", [])
if not crash_rows and not anr_rows:
    print("false"); sys.exit(0)
# ✅ Select rows[-1] (the LATEST chronological hourly bucket), never rows[0] (24h ago)!
latest_crash = {entry["metric"]: float(entry["decimalValue"]["value"]) for entry in crash_rows[-1].get("metrics", [])} if crash_rows else {}
latest_anr = {entry["metric"]: float(entry["decimalValue"]["value"]) for entry in anr_rows[-1].get("metrics", [])} if anr_rows else {}
crash_rate = latest_crash.get("userPerceivedCrashRate", 0.0)
anr_rate = latest_anr.get("userPerceivedAnrRate", 0.0)
distinct_users = max(latest_crash.get("distinctUsers", 0.0), latest_anr.get("distinctUsers", 0.0))
sys.stderr.write(
    f"Observed versionCode={sys.argv[3]} (latest hour): crashRate={crash_rate:.4%}, "
    f"anrRate={anr_rate:.4%}, distinctUsers={int(distinct_users)}\n"
)
breached = distinct_users >= float(sys.argv[6]) and (crash_rate >= float(sys.argv[4]) or anr_rate >= float(sys.argv[5]))
print("true" if breached else "false")
' "${CRASH_JSON}" "${ANR_JSON}" "${ROLLING_VERSION_CODE}" "${CRASH_SLO_LIMIT}" "${ANR_SLO_LIMIT}" "${MIN_USERS_SAMPLE}")"

if [ "${SHOULD_HALT}" != "true" ]; then
  echo "✅ Play Vitals healthy for versionCode ${ROLLING_VERSION_CODE}. Continuing staged rollout."
  exit 0
fi

echo "🚨 Vitals SLO breached! Halting staged production rollout for versionCode ${ROLLING_VERSION_CODE}..."

# 2. Open an Edit, GET existing production track (preserving the 'completed' fallback release!),
#    mutate ONLY target release -> 'halted', then PUT and commit!
EDIT_ID="$(curl -fsSL -X POST \
  "https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${PACKAGE_NAME}/edits" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" -d '{}' | python3 -c 'import sys,json; print(json.load(sys.stdin)["id"])')"

CURRENT_TRACK_JSON="$(curl -fsSL -X GET \
  "https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${PACKAGE_NAME}/edits/${EDIT_ID}/tracks/production" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}")"

UPDATED_TRACK_JSON="$(python3 -c '
import json, sys
track_payload = json.loads(sys.argv[1])
target_code = str(sys.argv[2])
matched = False
for release_entry in track_payload.get("releases", []):
    codes = [str(code) for code in release_entry.get("versionCodes", [])]
    if target_code in codes:
        release_entry["status"] = "halted" # Keep userFraction (valid on 'inProgress' and 'halted')
        matched = True
if not matched:
    sys.stderr.write(f"Target versionCode {target_code} not found on production track!\n")
    sys.exit(1)
print(json.dumps(track_payload))
' "${CURRENT_TRACK_JSON}" "${ROLLING_VERSION_CODE}")"

curl -fsSL -X PUT \
  "https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${PACKAGE_NAME}/edits/${EDIT_ID}/tracks/production" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H "Content-Type: application/json" \
  -d "${UPDATED_TRACK_JSON}" > /dev/null

curl -fsSL -X POST \
  "https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${PACKAGE_NAME}/edits/${EDIT_ID}:commit" \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" > /dev/null

echo "🛑 Production rollout HALTED for ${ROLLING_VERSION_CODE} (fallback completed release preserved). Ship hotfix > ${ROLLING_VERSION_CODE}!"
exit 1
```

### 6 · ⚠️ Caveats & gotchas
- **Small-sample false alarms at `1%` rollout:** If only 40 people have opened your `1%` release at 3 AM and 1 user crashes twice, raw crash rate looks like `2.5%`! Always gate automated halts on a minimum denominator (`distinctUsers >= 500` or `1,000`) and pair Play Vitals (which aggregates with multi-hour latency) with real-time Crashlytics/Sentry webhook alerts for sub-5-minute detection (see [15 · Crashes, ANRs & Observability](15-crash-anr-and-observability.md)).
- **Google Play Publishing Review Approval Delay:** Even an automated hotfix (`v4.12.1`) still passes through Google Play's automated + policy review queue (typically 30 minutes to several hours, occasionally longer). Never rely on hotfixes alone to disable a risky new UI flow—wrap major new features in **remote feature flags** so you can kill-switch the broken path in 30 seconds *while* `v4.12.1` builds!
- **In-App Updates (`AppUpdateManager`) amplification:** Calling `AppUpdateType.IMMEDIATE` indiscriminately forces every opening device onto the newest available release—pair `IMMEDIATE` updates with remote config minimum-supported-version lists so you never force-upgrade users onto a build you just halted.
- **Play Console Edit atomicity & non-destructive `tracks/production` updates:** Every Play Publisher API mutation happens inside a transactional `Edit` ID and becomes live **only** when `:commit` succeeds. When halting a staged rollout via `PUT .../tracks/production`, **always `GET` the track first**, set only the staged release's `status = "halted"` (keeping its `userFraction`), and preserve the existing `"completed"` fallback release in `releases[]`—sending a single-element `releases` array wipes out the fallback release serving the remaining `95%` install base!

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Clicking 'Halt rollout' in Play Console rolls affected phones back to the previous stable version"* | Existing phones on `41200001` **stay on `41200001`** and keep crashing! Halting only protects the un-updated 95%; rescuing the 5% requires shipping `v4.12.1` (`41201001`, or `41200002` rebuild `#2`). |
| *"We should rebuild `:app:bundleRelease` from the release branch when promoting from `internal` to `production`"* | Rebuilding risks pulling a changed transitive plugin/timestamp and generating a **new** `mapping.txt`! Always **promote the exact `versionCode` artifact** already uploaded to `internal`. |
| *"Setting `debugSymbolLevel = 'FULL'` bloats the APK users download from Google Play"* | Play strips `BUNDLE-METADATA/.../native-debug-symbols` out of the `.aab` for crash symbolication on Google's servers—**zero bytes** of `.so` DWARF debug info reach user devices! |
| *"If someone steals our CI Upload Keystore, attackers can push malware directly to our users"* | An attacker still needs Play Console API / UI credentials, and once detected, you revoke and reset the Upload Key in Play Console without losing your app's permanent App Signing identity. |

### 8 · ✅❌ Pros & cons

| Practice | ✅ Pros | ❌ Cons / Cost |
|---|---|---|
| **Staged Rollout (`1% -> 5% -> 20% -> 50% -> 100%`) + Watchdog** | Caps blast radius of undetected OEM/R8 regressions to 1–5% of active devices | Full fleet adoption of features/fixes takes 3–5 days instead of 1 afternoon; backend APIs must support N-1/N-2 client versions simultaneously |
| **Semantic Slot `versionCode` Formula** | Deterministic, human-readable (`41200001` = `4.12.0 #1`), leaves room for patch hotfixes | Must guard against exceeding Play's `2,100,000,000` ceiling |
| **Binary Track Promotion (`internal -> production`)** | 100% guarantee that QA-tested bytes == Production bytes | Requires strict `versionName`/`BuildConfig` environment-switching (no compile-time staging URLs baked into release AAB!) |

### 9 · 🎯 When to use / avoid

| Do | Instead of |
|---|---|
| Build **one** production-pointed `.aab` (with debug/QA environment switchers gated behind internal auth or separate `staging` variant) and promote `internal -> production` | Compiling a brand-new, untested `.aab` right before `production` upload |
| Configure `ndk.debugSymbolLevel = "FULL"` + archive `mapping.txt` on every release | Staring at `pc 000000000004a1c8 libcheckout.so` or `a.b.c.f()` in Play Console during a P0 incident |
| Combine Remote Feature Flags (instant kill-switch) + Play Vitals Auto-Halt + Hotfix `versionCode + 1` | Treating "re-upload the old APK" as a rollback strategy |
| Choose **GPP** for pure-Android repos and **Fastlane** for shared Android + iOS release teams | Maintaining both Ruby Fastlane and GPP simultaneously in the same repo |

### 10 · 🔍 How to observe it
```bash
# 1. Inspect the exact versionCode, versionName, and Upload Key signature inside a built .aab:
bundletool dump manifest --bundle=app/build/outputs/bundle/release/app-release.aab \
  --xpath /manifest/@android:versionCode
keytool -printcert -jarfile app/build/outputs/bundle/release/app-release.aab | grep SHA256

# 2. Simulate exact per-device split APK generation locally using a connected phone:
bundletool build-apks --bundle=app-release.aab --output=app.apks --connected-device
bundletool install-apks --apks=app.apks

# 3. Deobfuscate a raw R8 production stack trace locally using archived mapping.txt:
retrace app/build/outputs/mapping/release/mapping.txt raw-production-crash.txt
```

### 11 · 📚 References
- Google Play App Signing & Key Rotation — <https://developer.android.com/studio/publish/app-signing>
- Android Versioning & `versionCode` Rules — <https://developer.android.com/studio/publish/versioning>
- Google Play Developer Reporting API (Play Vitals Crash & ANR Metrics) — <https://developers.google.com/play/developer/reporting>
- Google Play Android Publisher API v3 (Edits, Bundles & Staged Track Rollouts) — <https://developers.google.com/android-publisher>
- Fastlane `supply` Documentation — <https://docs.fastlane.tools/actions/upload_to_play_store/>
- Gradle Play Publisher (GPP) Documentation — <https://github.com/Triple-T/gradle-play-publisher>

---

## Step-by-Step End-to-End Release Dry Run

Let's trace a single real-world commit (`feat/checkout` adding one-tap coupon redemption) all the way through PR validation, Merge Queue protection, release tagging, staged Play rollout, an unexpected OEM null-pointer spike at `5%`, automated halt, and forward hotfix recovery:

```mermaid
flowchart TD
    S1["1. git push feat/checkout"] --> S2["2. PR Gate: Lint + Unit + 4x ATD Shards (Read-Only Cache)"]
    S2 --> S3["3. Merge Queue: Speculative main + PRs Verified"]
    S3 --> S4["4. main Push: Protected Env Populates HTTP Cache"]
    S4 --> S5["5. Tag v4.12.0 (versionCode 41200001): OIDC + $RUNNER_TEMP Sign"]
    S5 --> S6["6. Play Internal -> Promote to 5% Staged Production"]
    S6 --> S7["7. Watchdog: 2.41% Crash Rate Detected (>= 1.00% SLO)!"]
    S7 --> S8["8. Auto-Halt 41200001 + Ship Hotfix v4.12.1 (versionCode 41201001)"]
```

| Step | Stage & Actor | Input / Trigger | State Transition & Security Posture | Artifacts / Telemetry / Verdict | Why This Step Cannot Be Skipped |
|---:|---|---|---|---|---|
| **1** | **Developer Push** | `git push origin feat/checkout` (`sha: 7a1c9f`) | GitHub fires `pull_request` webhook; `concurrency` cancels earlier draft commit on `feat/checkout`. | Run `#812` queued on 4-core / 16 GB Linux runner (public `ubuntu-latest` or private 4-core Larger Runner). | Immediate feedback without burning double minutes on superseded commits. |
| **2** | **PR JVM Gate** (`verify-jvm`) | `wrapper-validation` + `setup-gradle@v4` | `contents: read`, `dependency-graph: disabled`, `CACHE_READER_TOKEN` (`GET` only); guarded signing (`UPLOAD_STORE_FILE` absent). | `84%` of upstream module tasks hit `FROM-CACHE`; `lintRelease`, `testDebugUnitTest`, and unsigned `:app:assembleRelease` (`minifyReleaseWithR8`) pass in `4m 10s`. | Catches missing R8 `-keep` rules and Kotlin/Lint errors *before* booting expensive emulators. |
| **3** | **PR ATD Matrix** (`4` shards) | `strategy.matrix.shard: [0..3]` | 4 fresh VMs enable `/dev/kvm` via `udev`, each boots **1** `pixel6Api34Atd` AVD and runs `1/4` of `@Test`s. | All 160 UI tests finish in `5m 40s` wall-clock (`0` CPU starvation timeouts). | Proves real Android Binder/Compose behavior on headless AOSP without `google_apis` bloat. |
| **4** | **Merge Queue** (`merge_group`) | Reviewer approves & clicks **Merge when ready** | Queue creates temp ref `gh-readonly-queue/main/pr-488` (`main + PR #487 + PR #488`); `cancel-in-progress: false`. | Combined tree passes JVM + ATD gates; `main` fast-forwards atomically to `9d4e2a`. | Prevents semantic merge skew if PR `#487` refactored `CouponRepository` concurrently. |
| **5** | **`main` Cache Writer** | `push` on `refs/heads/main` | Enters protected `main-cache-writer` env (`CACHE_WRITER_TOKEN` `PUT` enabled) + `contents: write` (`dependency-submission@v4`). | Compiled outputs for `9d4e2a` stored in remote HTTP cache; Dependabot dependency graph updated cleanly. | Isolates cache-writer secrets behind a branch-protected GitHub Environment out of reach of PRs. |
| **6** | **Release Tag** (`v4.12.0`) | Release cut: `git tag -s v4.12.0` from `release/4.12` | Enters protected `play-production-signing` env; OIDC mints 1h GCP WIF credentials; `.jks` written to `$RUNNER_TEMP` (`0600`) & exported via `$GITHUB_ENV`. | Computes `versionCode = 41200001`; builds signed `app-release.aab` + `mapping.txt` + `native-debug-symbols.zip`; shreds `.jks` in `if: always()`. | Isolates signing keys completely from PR runners and ensures symbols are archived forever. |
| **7** | **Play Internal Track** | `./gradlew :app:bundleRelease :app:publishReleaseBundle --track internal` | GPP (`useApplicationDefaultCredentials.set(true)`) uploads via OIDC; Play verifies Upload Key and re-signs splits with HSM **App Signing Key**. | `41200001` live within minutes for 80 internal dogfooders; Google Sign-In & App Links verified against App Signing SHA-256. | Validates real Play split delivery & production SHA-256 integrations before public exposure. |
| **8** | **Staged Rollout (`5%`)** | `fastlane promote_staged_production version_code:41200001 rollout:0.05` | **Zero recompilation** — exact `41200001` binary promoted from `internal` to `production` (`track_promote_release_status: 'inProgress'`, `0.05`). | 5% of Play Store auto-updaters begin receiving `41200001`; 95% remain on stable `41100003`. | Limits blast radius of unknown OEM/field data edge cases. |
| **9** | **Incident Detection** | Cron runs `play-vitals-watchdog.sh 41200001` | Queries `HOURLY` `crashRateMetricSet:query` (`rows[-1]`); observes `distinctUsers = 1,840`, `userPerceivedCrashRate = 0.0241` (`2.41% >= 1.00%` SLO!). | Watchdog `GET`s `tracks/production` (keeping `41100003` fallback intact), sets `41200001` to `"halted"` at `userFraction = 0.05`, `PUT`s & commits! | Freezes exposure at `5%` without deleting the active `41100003` release serving the healthy `95%`! |
| **10** | **Deobfuscation & Triage** | On-call inspects Play Console / retraces crash | Archived `mapping.txt` maps obfuscated `c.e.s.k.a(SourceFile:47)` -> `CouponValidator.parseExpiryDate(CouponValidator.kt:47)`. | Root cause found in 3 minutes: legacy server null `expiresAt` field on grandfathered coupons. | Without archiving `mapping.txt` for `41200001`, obfuscated stack frames would be unreadable. |
| **11** | **Forward Hotfix (`v4.12.1`)** | Fix merged & cherry-picked to `release/4.12`; tagged `v4.12.1` | Formula computes `4 * 10_000_000 + 12 * 100_000 + 1 * 1_000 + 1` = **`41201001`** (`> 41200001`, `< 41300001` next minor!). | `41201001` uploaded to `internal`, smoke-tested, and promoted to `5% -> 25% -> 100%` superseding halted `41200001`. | Satisfies Android's strict `versionCode` monotonicity (`41201001 > 41200001`), rescuing the 5% cohort cleanly without downgrade errors! |

---

## 🧩 Design patterns in play

Cross-referenced with the companion [Android Design Patterns Guide](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md):

| CI/CD Mechanism | Pattern | Why it qualifies | Participants & release-pipeline wiring |
|---|---|---|---|
| **Tiered CI Workflow (`Wrapper Validation -> Lint/Unit -> ATD Shards -> Merge Queue -> Sign`)** | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) ✅ | Each stage acts as a fail-fast filter positioned in increasing order of compute cost and privilege; a failure short-circuits downstream handlers | Handlers = `wrapper-validation`, `verify-jvm`, `instrumented-atd-shards`, `merge_group` · Request = candidate commit SHA · Short-circuit = `needs:` DAG edge halting emulator & signing stages on upstream red |
| **Jenkins Shared Library (`vars/androidPipeline.groovy`)** | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) ✅ | Fixes the mandatory invariant skeleton (`git clean`, `withCredentials` masking, `junit`/`cleanWs` teardown) while letting individual repos customize bounded parameters | Template = `androidPipeline.call(Map config)` · Invariant steps = checkout scrub, credential binding, post-build cleanup · Hooks = `appModule`, `timeoutMinutes` map parameters supplied by each repo's `Jenkinsfile` |
| **Test Execution & Upload Pluggability (`GMD ATD` vs `Firebase Test Lab`; `Fastlane` vs `GPP`)** | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Interchangeable execution back-ends consume the exact same compiled test APK or signed `.aab` behind a uniform pipeline stage contract | Context = CI Test / Publish stage · Concrete Strategies = `pixel6Api34AtdDebugAndroidTest` (PR speed) vs `gcloud firebase test android run` (nightly OEM breadth); `GPP` vs `Fastlane supply` |
| **Play App Signing (`Upload Key` -> `Google HSM App Signing Key`) & Read-Only Remote Cache Proxy** | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) ✅ (Protection Proxy) | Interposes an access-controlled intermediary in front of a high-value asset (the permanent App Signing Key or mutable shared cache store) to enforce caller capabilities | Real Subject = HSM App Signing Key / Cache Storage Bucket · Protection Proxy = Play Ingestion Endpoint / Nginx-Artifactory Cache Node · Access Policy = resettable Upload Key / `GET`-only PR token vs `PUT` `main` token |
| **GitHub Merge Queue (`merge_group`)** | Optimistic Concurrency / Speculative Execution Gate 🟡 (Architectural pattern; see [Patterns Index](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md)) | Speculatively constructs future merged trees `[A, A+B, A+B+C]` in parallel, committing prefix states that validate cleanly and evicting conflicting nodes | Coordinator = GitHub Merge Queue · Speculative branches = `gh-readonly-queue/main/pr-*` · Commit condition = green status checks across combined AST & test graph |
| **Play Vitals Watchdog (`play-vitals-watchdog.sh`)** | Circuit Breaker 🟡 (Resilience pattern; see [Patterns Index](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md)) | Monitors live error rates (`userPerceivedCrashRate`, `userPerceivedAnrRate`) during incremental traffic ramp and trips open (`status = "halted"`) when failure thresholds breach | Closed state = `inProgress` staged rollout ramping `1% -> 100%` · Monitor = Play Developer Reporting API query · Trip action = Publisher Edits API setting `halted` · Recovery = manual inspection + `versionCode + 1` hotfix |

---

## 🎤 Senior-level questions

**1. [Mid] A Gradle build on GitHub Actions fails randomly with `Process completed with exit code 137` and `"Gradle build daemon disappeared unexpectedly"`, yet no `OutOfMemoryError` appears in the logs. What happened, and why did raising `-Xmx` from `6g` to `10g` make it fail *more* often?**
> **A:** `137` is `128 + 9 (SIGKILL)` from the **Linux kernel OOM-killer**, not a Java heap exception. Because each individual JVM (`Gradle Daemon`, `Kotlin Compiler Daemon`, forked `Test` workers, native `AAPT2`) stayed below its own `-Xmx`, no JVM threw `OutOfMemoryError`—instead, their **combined RSS** exceeded the runner VM's 16 GB physical cgroup limit. Raising Gradle's `-Xmx` from `6g` to `10g` delayed Java GC and allowed the Gradle Daemon to hold 4 GB *more* resident RAM while the Kotlin Daemon (`3 GB`) and unit-test forks (`3 GB`) were also running, guaranteeing a faster kernel `SIGKILL`. Fix it by **lowering** `-Xmx` values and `org.gradle.workers.max` / `maxParallelForks` so the sum of all concurrent heaps + ~25% metaspace/native overhead stays under ~85% of runner physical RAM.

**2. [Mid] Why should an Android release pipeline register the Google Play Console *App Signing* SHA-256 rather than the CI *Upload Keystore* SHA-256 in Firebase, Google Cloud OAuth, and `assetlinks.json`?**
> **A:** With Play App Signing (mandatory for `.aab` publishing), your CI server signs the uploaded `.aab` with the **Upload Key** solely to authenticate the upload to Google Play. Play strips that signature, generates device-specific split APKs, and re-signs them with the permanent **App Signing Key** stored in Google's HSMs. On end-user phones, Android's `PackageManager` and Play Services inspect that final App Signing certificate. If only the Upload Key SHA-256 is registered, local signed builds work on developers' desks while 100% of Play Store downloads fail Google Sign-In, Maps, Passkeys, and verified App Links in production.

**3. [Mid] Why can't you "roll back" a broken Android production release on Google Play by re-uploading or re-promoting yesterday's stable APK/AAB?**
> **A:** Android's `PackageManager` enforces **strict `versionCode` monotonicity**: a device with `versionCode 41200001` installed refuses any update with `versionCode < 41200001` (`INSTALL_FAILED_VERSION_DOWNGRADE`) to prevent downgrade security exploits and stop older app code from reading forward-migrated Room/SQLite schemas. "Rolling back" on mobile is always a two-step **forward recovery**: (1) **Halt** the staged rollout immediately (via `GET`-modify-`PUT` on `tracks/production` so un-updated devices keep receiving the `completed` `41100003` release), and (2) cut a `git revert` or surgical fix on the release branch and ship `v4.12.1` with a strictly higher **`versionCode` (`41201001`)** to rescue devices already on the broken build.

**4. [Senior] Every PR in your repository passes 100% of unit, lint, and UI checks before merging, yet `main` still breaks twice a week. How does this happen, and how do you eliminate it without forcing 40 developers to manually rebase all day?**
> **A:** That is **semantic merge skew**. Standard `pull_request` workflows test `PR branch + base main` at the time the PR ran. If PR A changes `UserSession.logout()` to require a `LogoutReason` parameter and PR B adds a new call to `UserSession.logout()` with zero arguments, Git sees zero textual line conflicts because they touch different files—both PRs pass CI independently against old `main`, and `main` fails to compile the second both merge. Enabling a **Merge Queue (`merge_group` trigger)** fixes this without manual rebasing: the queue automatically creates speculative temporary branches (`main + PR A`, `main + PR A + PR B`), runs CI on the combined trees in parallel, fast-forwards `main` for prefixes that pass, and evicts only the offending PR if the combined state fails.

**5. [Senior] Why is setting `isPush = System.getenv("BRANCH") == "main"` in `settings.gradle.kts` insufficient to secure a remote HTTP Gradle build cache?**
> **A:** Because untrusted code in a pull request controls both `settings.gradle.kts` and `.github/workflows/ci.yml`! If `CACHE_WRITER_TOKEN` lives as an unprotected repository-level secret, a branch PR can edit `settings.gradle.kts` (or the workflow YAML) to exfiltrate the writer token and `PUT` poisoned `.class`/`.dex` bytes into task cache keys that future `main` or release builds download via `FROM-CACHE`. Enforce two boundaries together: (1) **server-side HTTP role separation** (`GET`/`HEAD`-only reader token vs `PUT` writer token), and (2) **branch-protected GitHub Environment isolation** (`environment: main-cache-writer` restricted to `main`) so GitHub never exposes `CACHE_WRITER_*` secrets to `pull_request` or `merge_group` jobs.

**6. [Senior] Compare `-Pandroid.experimental.androidTest.numManagedDeviceShards=4` (or `numUniformShards=4`) with passing `-Pandroid.testInstrumentationRunnerArguments.numShards=4` across a 4-job GitHub Actions `strategy.matrix`. When does the first one backfire?**
> **A:** `numManagedDeviceShards=4` and `numUniformShards=4` perform **vertical sharding on a single host**: AGP boots **4 separate QEMU emulators simultaneously on the same machine**. On a 32-core / 64 GB bare-metal server, that works well; on a standard GitHub `ubuntu-latest` VM (4 vCPU / 16 GB on public repos, or 2 vCPU / 7 GB on private repos), 4 emulators (~8 vCPUs + ~8 GB RAM demanded alongside Gradle) cause severe CPU steal, input-dispatch ANRs, and flaky Compose/Espresso timeouts. Passing `AndroidJUnitRunner`'s `numShards=4` and `shardIndex=0..3` across a 4-way GitHub Actions `strategy.matrix` performs **horizontal sharding across 4 independent VMs**: each VM boots **1** lightweight `aosp-atd` emulator with zero CPU contention.

**7. [Senior] In a Jenkins Declarative `Jenkinsfile`, why does `withCredentials([string(credentialsId: 'pass', variable: 'PASS')]) { sh "./gradlew bundleRelease -Ppass=${PASS}" }` trigger a security warning even though Jenkins prints `****` in the build log?**
> **A:** Double quotes (`"..."` or `"""..."""`) in Groovy are **GStrings**, evaluated *on the Jenkins Controller* before the shell step runs. That creates three distinct leaks despite console log masking: (1) Jenkins' CPS engine serializes the interpolated string containing the plaintext password to disk inside `$JENKINS_HOME/jobs/.../build.xml`, (2) plugins inspecting step arguments see the raw secret, and (3) passing `-Ppass=...` on the command line exposes the secret in `/proc/<pid>/cmdline` (`ps aux`) to any other executor on a shared Linux agent. Fix both leaks by using **single quotes** (`sh ''' ./gradlew :app:bundleRelease '''`) so Jenkins injects `PASS` into the child process's OS environment table and Gradle reads `providers.environmentVariable("PASS")` directly from memory.

**8. [Senior] Your enterprise runs 3 executors per stateful 64 GB bare-metal Jenkins Linux KVM server. Builds intermittently fail with `adb: device offline`, disk-full errors, and `Timeout waiting to lock journal cache`. Walk through your architecture fix.**
> **A:** Shared mutable host globals are colliding across executors:
> 1. **ADB Socket & Emulator Console Collisions:** All 3 executors share default TCP `5037` and scan local emulator ports `5554–5585`; one job running `adb kill-server` disconnects neighbors. Isolate each executor inside its own **container network namespace** (with `/dev/kvm` passed through) or set `ANDROID_ADB_SERVER_PORT = "${5037 + (env.EXECUTOR_NUMBER as int)}"`, and **never run `adb kill-server`** on shared GMD hosts.
> 2. **Lock Contention & Corrupted Journals:** Concurrent executors sharing one `~/.gradle` contend on cache locks and leave stale `.lock` files on hard abort. Give each slot an isolated `GRADLE_USER_HOME = "/var/jenkins-cache/gradle-slot-${env.EXECUTOR_NUMBER}"` and share compiled outputs cleanly through a local LAN **remote HTTP Gradle build cache**.
> 3. **Disk & Daemon Bloat:** Deploy `cache-retention.init.gradle.kts` (`beforeSettings { caches { cleanup = Cleanup.ALWAYS ... } }`) inside **each slot's `$GRADLE_USER_HOME/init.d/`** (since overriding `GRADLE_USER_HOME` ignores `~/.gradle/init.d/`), set `-Dorg.gradle.daemon.idletimeout=600000`, and run `cleanWs(deleteDirs: true)` in `post { always }`.

**9. [Staff] Design a zero-static-secret Android release pipeline from Git tag to 100% Google Play rollout with automated blast-radius containment.**
> **A:**
> 1. **Trigger & Isolation:** Trigger only on signed release tags (`v*`) entering a **Protected GitHub Environment** (`play-production-signing`, `concurrency.group: production-release-train-${{ github.ref }}`, `cancel-in-progress: false`).
> 2. **Keyless Cloud Auth:** Use **OIDC Workload Identity Federation** (`id-token: write` -> `google-github-actions/auth@v2` with `androidpublisher` + `playdeveloperreporting` scopes) bound by GCP IAM attribute condition to that exact repository and `refs/tags/v*`—consumed natively by GPP's `useApplicationDefaultCredentials.set(true)` with zero long-lived Service Account `.json` keys.
> 3. **Ephemeral Signing & Symbol Archival:** Materialize the Base64 Upload Keystore with `umask 077` into `${RUNNER_TEMP}/play-upload.jks` and export `UPLOAD_STORE_FILE` via `$GITHUB_ENV`, run `:app:bundleRelease` with `ndk.debugSymbolLevel = "FULL"`, shred the keystore inside `if: always()`, and archive `.aab` + `mapping.txt` + `seeds.txt` (`if-no-files-found: error`).
> 4. **Build Once, Promote Binary-Identically:** Upload `versionCode` to Play `internal` track; after smoke verification, promote that **exact `versionCode`** (with `track_promote_release_status: 'inProgress'`) through `1% -> 5% -> 20% -> 50% -> 100%`.
> 5. **Automated Circuit Breaker:** Schedule a 30-minute OIDC watchdog querying `HOURLY` Play Developer Reporting API buckets (`rows[-1]` on `crashRateMetricSet` and `anrRateMetricSet`) + real-time Crashlytics webhooks; if `distinctUsers >= 500` and crash rate `>= 1.00%` or ANR `>= 0.40%`, `GET` `tracks/production`, transition *only* the staged release to `"halted"` (preserving the `"completed"` fallback release), `PUT` and `:commit`, toggle any remote feature-flag kill switch, and ship a forward hotfix (`versionCode > halted`).

**10. [Staff] Your VP of Engineering asks whether your 110-person Android organization should migrate from GitHub Actions to Jenkins to cut a $9,000/month Actions runner bill and speed up 25-minute PR builds. How do you evaluate and respond?**
> **A:** Separate **build-work elimination** from **compute-plane hosting**, and separate **compute plane** from **control plane**:
> 1. First audit the build scan: if the remote HTTP Gradle build cache or `@PathSensitive(RELATIVE)` is misconfigured, fixing cache hit rates cuts runner minutes by 50–70% in days without touching infrastructure.
> 2. Second, model Total Cost of Ownership: standing up and maintaining HA Jenkins + SSO + plugin CVE patching across 110 devs easily consumes `0.5–1.0 FTE` Platform Engineer (`~$90k–$180k/year` = `$7.5k–$15k/month`), wiping out the $9k SaaS savings while losing GitHub's native Merge Queue and OIDC UX.
> 3. Unless we have an air-gapped VPC or physical USB hardware racks requiring Jenkins, propose the **hybrid architecture**: keep GitHub Actions as the control plane and deploy **Actions Runner Controller (ARC)** `--ephemeral` pods on 4–6 bare-metal KVM nodes co-located on a 10 Gbps LAN with our HTTP Gradle cache—capturing bare-metal NVMe speed and ~70% compute savings at a fraction of Jenkins' operational burden.

**11. [Staff] Why must `concurrency.cancel-in-progress` be `true` on `pull_request` workflows, `false` on `merge_group` and `main` push workflows, and `false` (keyed by `${{ github.ref }}`) on `release` workflows?**
> **A:** Because workflow runs divide into **pure read-only queries** versus **shared-state mutations**:
> - A `pull_request` run is a pure read-only check of the branch's latest `HEAD`; when commit `N+1` arrives, commit `N`'s result is obsolete, so `cancel-in-progress: true` reclaims 4–5 VMs immediately.
> - A `main` push workflow mutates the shared remote HTTP Gradle cache (`PUT`) and submits Dependabot dependency snapshots; cancelling commit `M` when `M+1` merges leaves half-populated cache layers and gaps in commit bisectability.
> - A `merge_group` workflow validates a specific ordered prefix in the queue; cancelling it disrupts queue batch progression.
> - A `release` workflow executes non-idempotent external side effects (uploading bundles, committing Play Publisher `Edit` transactions, publishing GitHub releases); killing it mid-flight risks half-promoted tracks or unarchived `mapping.txt` symbols—and because GitHub still cancels *pending* queued runs if a 3rd run hits the same group, release workflows must also key `group` by `${{ github.ref }}` so back-to-back tags never evict one another!

**12. [Staff] How do you design a `versionCode` scheme when your team simultaneously ships weekly `main` betas (`4.13.0-beta02`) on Play's Open Testing track while maintaining emergency hotfixes (`4.12.1`, `4.12.2`) on the Production track?**
> **A:** A naive auto-incrementing CI build counter (`BUILD_NUMBER = 1001, 1002, ...`) breaks here: if `4.13.0-beta01` ships as `1005` on Open Testing and you then build hotfix `4.12.1` on CI run `1006` for Production, Play sees `4.12.1 (1006) > 4.13.0-beta01 (1005)` and **downgrades Open Testing users' features from `4.13` back to `4.12.1`** (potentially crashing if `4.13` migrated local Room schemas!). Using **positional semantic slot arithmetic** (`major * 10_000_000 + minor * 100_000 + patch * 1_000 + buildOffset`) preserves partial order across release trains: Production `4.12.0` is `41,200,001`, Production hotfix `4.12.1` is `41,201,001` (upgrading all `4.12.0` production devices cleanly), while Open Testing `4.13.0-beta01` sits higher at `41,300,001` so beta testers stay cleanly on the `4.13` train until `4.13.0` graduates!

---

## ✅ Best practices checklist

- 🔴 **Validate `gradle-wrapper.jar` checksums** (`gradle/actions/wrapper-validation` or SHA-256 verification) as the very first CI step before booting any Gradle JVM.
- 🔴 **Budget total JVM + native memory inside `cgroup` limits** (`Gradle + Kotlin + Test forks + ~25% native/metaspace <= 85% physical RAM`—remembering standard GitHub `ubuntu-latest` is 16 GB on public repos vs 7 GB on private repos!) so the Linux OOM-killer (`exit code 137`) never snipes builds silently.
- 🔴 **Isolate remote HTTP Gradle cache writer secrets behind a branch-protected `main` Environment** (`environment: main-cache-writer`) and grant `permissions: contents: write` only on `main` dependency-submission jobs (`gradle/actions/dependency-submission@v4`), keeping PR/`merge_group` jobs at `contents: read` with `GET`-only reader tokens.
- 🔴 **Normalize every custom task file input** with `@PathSensitive(PathSensitivity.RELATIVE)` or `@Classpath`, sort directory listings deterministically, and enforce `* text=auto eol=lf` in `.gitattributes`.
- 🔴 **Never cache `<module>/build/` across CI runs**; cache only supported `~/.gradle` immutable caches (via `gradle/actions/setup-gradle`) and the remote HTTP build cache.
- 🟠 **Combine CPU/JVM verification tasks into a single `./gradlew` invocation** (`spotlessCheck detektDebug lintRelease testDebugUnitTest :app:assembleRelease`) to share one warm daemon and task graph.
- 🔴 **Guard `signingConfigs.create("release")` with `providers.environmentVariable("UPLOAD_STORE_FILE").isPresent`** so secretless PR builds still run R8 release shrinking (`:app:assembleRelease` / `:app:minifyReleaseWithR8`) cleanly on every PR.
- 🔴 **Enable GitHub Merge Queue (`merge_group` trigger)** on busy repositories so semantic merge skew cannot break `main` when two individually green PRs collide logically.
- 🔴 **Set `cancel-in-progress: true` ONLY on read-only `pull_request` runs**; set `cancel-in-progress: false` on `merge_group`, `main` cache writers, and `${{ github.ref }}`-keyed `release` pipelines.
- 🟠 **Use `aosp-atd` headless system images with `/dev/kvm` for functional UI tests** (and standard `aosp` or physical hardware for Baseline Profiles), sharding `AndroidJUnitRunner` (`numShards` / `shardIndex`) across **1 emulator per 4-vCPU runner VM** rather than `numManagedDeviceShards` / `numUniformShards` on small VMs.
- 🔴 **On Jenkins, set Controller (`Built-In Node`) executors to `0`**, pair stage `when { buildingTag() }` with `beforeAgent true` (+ Multibranch *Discover tags*), isolate `GRADLE_USER_HOME` (with per-slot `init.d/cache-retention.init.gradle.kts`) and ADB/container network namespaces (never `adb kill-server`), and run `cleanWs()` in `post { always }`.
- 🔴 **Never interpolate Jenkins secrets inside double-quoted Groovy strings (`"""${SECRET}"""`)** or `-P` CLI flags; use single-quoted `sh '''...'''` blocks and read OS environment variables via `providers.environmentVariable(...)`.
- 🟠 **Keep build logic inside Gradle `build-logic` convention plugins** so `./gradlew` behaves identically on laptops and CI; keep Jenkins Shared Libraries (`vars/`) and YAML workflows thin.
- 🔴 **Replace static Google Cloud Service Account `.json` keys with OIDC Workload Identity Federation** (`id-token: write` + explicit `androidpublisher`/`playdeveloperreporting` scopes, wired into GPP via `useApplicationDefaultCredentials.set(true)`).
- 🔴 **Materialize Upload Keystores into `${RUNNER_TEMP}` via `$GITHUB_ENV` with `0600` permissions** (never in `${{ runner.temp }}` job `env:` or inside the git checkout!) and shred/delete them inside an `if: always()` step.
- 🔴 **Enrol in Play App Signing and register the *App Signing Key* SHA-256** (from Play Console → App integrity)—not just the Upload Key—in Firebase, Google Cloud OAuth, Maps, Passkeys, and `assetlinks.json`.
- 🔴 **Use positional semantic `versionCode` slot math** (`major * 10_000_000 + minor * 100_000 + patch * 1_000 + offset`, `< 2.1B`) so hotfixes (`4.12.1` = `41201001`) and beta tracks (`4.13.0-beta` = `41300001`) never collide or invert ordering.
- 🔴 **Build once and promote binary-identically** (`internal -> staged production 1% -> 5% -> 20% -> 50% -> 100%`, setting `track_promote_release_status: 'inProgress'` in Fastlane `supply`) without recompiling `:app:bundleRelease` between tracks.
- 🔴 **Set `ndk.debugSymbolLevel = "FULL"` and archive `.aab` + R8 `mapping.txt` (`if-no-files-found: error`)** on every single release tag so Java/Kotlin and C++/NDK production stack traces always symbolicate.
- 🔴 **Automate a Play Vitals Watchdog (`HOURLY` `rows[-1]` internal SLO `< 1.00%` crash & `< 0.40%` ANR, safely below Play's `1.09%` / `0.47%` cliffs) + Remote Feature Flags** that `GET`-modifies-`PUT`s `tracks/production` (preserving the `completed` fallback release) to auto-halt bad rollouts and recover via a forward `versionCode` hotfix.

---

**Previous:** [← 26 · Cheatsheet & Interview Bank](26-cheatsheet-and-interview.md) · **Index:** [README](README.md) · **Next:** [28 · Media Playback, ExoPlayer & MediaPlayer →](28-media-exoplayer-mediaplayer-pipeline.md)
