# 27 · CI/CD, GitHub Actions, Jenkins & Release Automation

> Until now, you built the app. In a team, a server should do that. It builds every change on a clean machine, runs the tests, and says no before a mistake reaches the others. Later the same server signs the release and hands it to Google Play, first to one user in a hundred. This chapter builds that server's instructions one line at a time.

You need to know what a Gradle task, a release build and an upload key are (chapter 16), what unit and device tests are (chapter 17), and the everyday Git words: commit, branch, push, tag. You do not need experience with servers.

1. **Start here:** [from one test on GitHub to a staged release](#-beginner-mental-model--60-second-intuition), then the same in Jenkins.
2. **Doing it well on GitHub:** [GitHub Actions in depth](#github-actions-for-android--internals-workflows--matrix-sharding) · [Memory and caches](#android-ci-architecture-gradle-daemons--remote-cache-integrity)
3. **Releasing:** [Signing, publishing and staged rollouts](#signing-fastlane-gradle-play-publisher--staged-release-trains) · [One change from commit to repair](#step-by-step-end-to-end-release-dry-run)
4. **Other systems:** [Jenkins](#jenkins-for-enterprise-android--controlleragent-architecture-declarative-jenkinsfile--shared-libraries) · [Which one to choose](#github-actions-vs-jenkins-vs-bitrise--gitlab-ci--staff-decision-matrix)
5. **Test yourself:** [Exercises](#exercises)

For looking things up later: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1 up to step 6, and use it in a project of your own. Read steps 7 to 10 when you are about to publish. Of the later sections, read subsections 1 and 2, the release story in part 3, and the exercises. The long files in the later sections are for teams with many modules and many people. Skip Jenkins until you work somewhere that uses it.

Checked in December 2026 against the documentation of GitHub Actions, `gradle/actions` 6.5.0, Gradle Play Publisher 4.1.2, Fastlane 2.243.0, Jenkins LTS 2.580.3 and Google Play. All GitHub workflow files were checked with `actionlint` 1.7.12, a program that finds mistakes in them. (That version does not know the setting `queue` under `concurrency` yet and reports it by mistake.) They were not run on GitHub, and nothing was uploaded to Google Play. The Jenkins files were compared with its documentation but not run. The Python parts of the watchdog script were run on made-up figures.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

You have the bookmarks app from chapters 16 and 17 in a GitHub repository. A colleague changes the text "1 bookmark", forgets the test, and merges. The next morning everyone who fetches the code has a failing test, and nobody knows whose it is.

We want a machine to run the tests before the change is merged.

### Step 1: run one test on somebody else's computer

Create a file `.github/workflows/ci.yml` in the repository:

```yaml
name: CI
on: pull_request

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: ./gradlew :app:testDebugUnitTest
```

That is a complete **workflow**, a file of instructions for GitHub. It is written in YAML, a format in which spaces at the start of a line show what belongs to what, so keep them exactly. Line by line:

- `name` is what you will see on the website.
- `on: pull_request` says when: whenever somebody proposes a change (a **pull request**, or PR) or adds a commit to one.
- `jobs` lists the pieces of work. This one has one **job**, called `test`.
- `runs-on: ubuntu-latest` asks for a computer with Linux. GitHub starts a new virtual one for this job and destroys it afterwards. It is called a **runner**.
- `steps` are done in order. `uses` runs a ready-made step that somebody published, an **action**. `actions/checkout` copies your repository to the runner, which starts empty. `@v7` is its version.
- `run` is a command, as you would type it.

Java and the Android SDK are already installed on GitHub's Linux runners. Commit the file on a branch, push, and open a pull request. At the bottom of its page a line appears, *CI / test*, with a yellow dot, and after a few minutes a green tick.

If it stops with `./gradlew: Permission denied`, the file was committed from Windows, which does not record that it may be executed. Run `git update-index --chmod=+x gradlew`, commit and push.

Now change the text in `countLabel` without changing its test, and push. The line turns red. Click it, open the step, and you see the failure from chapter 17, followed by:

```text
BUILD FAILED
Error: Process completed with exit code 1.
```

Every program ends with a number. Zero means success, and anything else means failure. That is all GitHub looks at. So any tool that ends with another number can stop a change.

One more setting makes this serious. In the repository settings, add a rule for the `main` branch that requires the check `test` to pass. Then the merge button does not work while it is red. This is **continuous integration (CI)**: every change is built and tested together with the others, before it counts.

### Step 2: choose the Java version, and stop downloading the internet

The runner is empty each time, so each run downloads Gradle and every library again. Two more actions help:

```yaml
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21
      - uses: gradle/actions/setup-gradle@v6
      - run: ./gradlew :app:testDebugUnitTest
```

`with` gives an action its settings. `setup-java` installs the Java you name, so that the build does not change on the day GitHub changes its default. `setup-gradle` saves downloads and task results at the end of a run and brings them back in the next. That store is a **cache**. It also checks that `gradle-wrapper.jar`, a program in your repository that everybody runs, is an original one and not a replacement by somebody with bad intentions.

By default only runs on the main branch save to the cache, and others read. So let the workflow also run after a merge:

```yaml
on:
  pull_request:
  push:
    branches: [main]
```

### Step 3: find out why it failed

A failed test writes a report to the runner's disk, and then the runner is destroyed. Save the report first:

```yaml
      - name: Keep the test report
        if: failure()
        uses: actions/upload-artifact@v7
        with:
          name: test-report
          path: app/build/reports/tests/
          retention-days: 7
```

Normally, when a step fails, the rest are skipped. `if: failure()` says "run this one exactly then". You can download the file, called an **artifact**, from the page of the run.

### Step 4: be a good guest

Three small additions belong in every workflow:

```yaml
permissions:
  contents: read

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  test:
    runs-on: ubuntu-latest
    timeout-minutes: 20
```

GitHub gives each run a key to your repository. `permissions` makes it one that can only read, so that a bad library in your build cannot push code. `timeout-minutes` stops a run that hangs; without it, it may go on for six hours. `concurrency` puts runs in groups: if you push twice in a minute, the first result no longer matters, so that run is cancelled. Text inside `${{ }}` is worked out by GitHub before the step starts. `github.ref` is the name of the branch or PR.

### Step 5: check more than the tests

The build can also run lint and make the release version. That finds a release that cannot be *built*. It does not find the crash of chapter 16, where the build succeeded and the app failed when it was opened; for that, a device test must start a shrunk build ([chapter 17](17-testing.md#instrumented-tests)). Put everything in one Gradle command, so that the plan is made once:

```yaml
      - run: ./gradlew :app:lintDebug :app:testDebugUnitTest :app:assembleRelease
```

Here is a trap. The release is signed with your key, and the key must not be here. A PR can contain any code, and that code runs on this machine. Write the build file so that a missing key gives an unsigned file and no error, as in [chapter 16](16-gradle-build-r8-delivery.md#signing--play-app-signing).

### Step 6: test on Android

A second job starts an emulator. It runs on a computer of its own, at the same time as the first unless you say `needs`:

```yaml
  device-test:
    needs: test
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21
      - uses: gradle/actions/setup-gradle@v6
      - name: Allow hardware acceleration
        run: |
          echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666", OPTIONS+="static_node=kvm"' \
            | sudo tee /etc/udev/rules.d/99-kvm4all.rules
          sudo udevadm control --reload-rules
          sudo udevadm trigger --name-match=kvm
      - run: >
          ./gradlew :app:pixel6api36DebugAndroidTest
          -Pandroid.testoptions.manageddevices.emulator.gpu=swiftshader_indirect
```

`needs: test` waits for the first job, because it makes no sense to start an emulator for code that does not compile. **KVM** is the part of Linux that lets one computer run another at almost full speed. The runner has it, but your user may not use it until the middle step allows it. Without it, the emulator is too slow to be useful. `pixel6api36` is a device declared in the build file ([chapter 17](17-testing.md#e2e--device-farms)); Gradle downloads, starts and removes it. The last option makes the processor draw the screen, since the runner has no graphics chip.

(`|` keeps the lines of a command as they are. `>` joins them into one.)

You now have CI. If you do not publish yet, stop here and use it.

### Step 7: give the server a key, safely

To make a release, the server needs your upload key. A key in the repository can be read by everybody who has a copy, for ever, even after you delete it, because Git keeps the old versions.

GitHub has a place for this, **secrets**. You can store one and use it in a workflow, but you cannot read it again. It holds text, and a keystore is a binary file, so turn it into text first. **Base64** is such a notation; it is *not* encryption.

```bash
base64 -w0 upload.jks | gh secret set UPLOAD_KEYSTORE_BASE64 --env play-production-signing
gh secret set UPLOAD_STORE_PASSWORD --env play-production-signing      # asks for the value
gh secret set UPLOAD_KEY_ALIAS --env play-production-signing
gh secret set UPLOAD_KEY_PASSWORD --env play-production-signing
```

(On macOS use `base64 -i upload.jks`. In PowerShell on Windows, write `[Convert]::ToBase64String([IO.File]::ReadAllBytes("$PWD\upload.jks")) | gh secret set UPLOAD_KEYSTORE_BASE64 --env play-production-signing`. `gh` is GitHub's command-line tool.)

`--env` puts them in an **environment**, a named group with rules of its own. Create `play-production-signing` first in the repository settings, and give it two rules: only tags that begin with `v` may use it, and a person must approve. That matters. Anybody who can push a branch can also change a workflow, and could print an ordinary secret. They cannot get at one that waits for somebody's approval.

What you can use depends on your plan. In a public repository, everything above works. In a private one, environments exist only on the Pro, Team and Enterprise plans, and required approval only on Enterprise. So with Pro or Team, use the rule about tags and restrict who may create such tags. With a private repository on the Free plan, there is no environment, and every workflow on every branch can use your secrets. Do not store the key there if anybody else can push. Build and sign releases on your own computer, or change the plan.

What else protects a secret? Pull requests from copies of your repository (**forks**) receive none. GitHub replaces the exact text of a secret with `***` in logs. That last one is only a safety net: the same secret in another notation is not recognised.

### Step 8: build, sign and upload when you push a tag

The release gets a workflow of its own, `.github/workflows/release.yml`. It starts when you push a tag such as `v1.3.0`:

```yaml
name: Release
on:
  push:
    tags: ["v*"]

permissions:
  contents: read
  id-token: write

concurrency:
  group: play-publishing
  cancel-in-progress: false
  queue: max

jobs:
  internal:
    runs-on: ubuntu-latest
    timeout-minutes: 40
    environment: play-production-signing
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21
      - uses: gradle/actions/setup-gradle@v6
        with:
          cache-read-only: true

      - name: Put the upload key in a private file
        env:
          KEYSTORE_BASE64: ${{ secrets.UPLOAD_KEYSTORE_BASE64 }}
        run: |
          umask 077
          printf '%s' "$KEYSTORE_BASE64" | base64 --decode > "$RUNNER_TEMP/upload.jks"

      - name: Sign in to Google without a password
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.PLAY_PUBLISHER_SERVICE_ACCOUNT }}

      - name: Build and sign
        env:
          UPLOAD_STORE_FILE: ${{ runner.temp }}/upload.jks
          UPLOAD_STORE_PASSWORD: ${{ secrets.UPLOAD_STORE_PASSWORD }}
          UPLOAD_KEY_ALIAS: ${{ secrets.UPLOAD_KEY_ALIAS }}
          UPLOAD_KEY_PASSWORD: ${{ secrets.UPLOAD_KEY_PASSWORD }}
        run: |
          ./gradlew :app:bundleRelease
          test -s app/build/outputs/bundle/release/app-release.aab
          test -s app/build/outputs/mapping/release/mapping.txt

      - name: Keep exactly what will be shipped
        uses: actions/upload-artifact@v7
        with:
          name: release-${{ github.ref_name }}
          retention-days: 90
          if-no-files-found: error
          path: |
            app/build/outputs/bundle/release/app-release.aab
            app/build/outputs/mapping/release/mapping.txt

      - name: Upload that file to the internal track
        run: >
          ./gradlew :app:publishReleaseBundle --track internal
          --artifact-dir app/build/outputs/bundle/release

      - name: Remove the key
        if: always()
        run: rm -f "$RUNNER_TEMP/upload.jks"
```

There are **two separate locks** here, and it helps to keep them apart.

*The first is the signature on the file.* The secret becomes a file again in `$RUNNER_TEMP`, a folder outside your project, so that no later step can pack it into an artifact by accident. `umask 077` makes it readable for this user only. The passwords reach Gradle as **environment variables**, named values that a process receives from its parent. Notice that the secrets are listed under `env` and not written into the command. GitHub would paste them into the script text, where a special character could break it, or do worse. The last step has `if: always()`, so the key is removed after a failure too. `test -s` ends the job if a file is missing or empty. The files are kept *before* the upload, so there can be no version in the Play Store whose `mapping.txt` you do not have. GitHub deletes artifacts after the 90 days, so copy both files to a permanent place as well, for as long as anybody uses that version. (In a public repository, everybody with a GitHub account can download artifacts. The bundle holds no key, but `mapping.txt` gives your code its names back. If you mind that, send both files to private storage and leave this step out.) `--artifact-dir` tells the plugin to upload the finished file and not to build another.

*The second is permission to use your Play account.* The old way is a file with a password for a Google robot account (a **service account**), which works until somebody remembers to change it. The new way needs no password. GitHub gives the job a signed statement, "this is a job of repository X, for tag Y, in environment Z". That is what `id-token: write` allows. Google checks the signature and compares the statement with conditions that you wrote down once. If they are met, it gives out an access key that expires within the hour. This is called **OIDC**, or Workload Identity Federation at Google. In Google Cloud you set up the conditions, and in Play Console you invite the service account with only the rights it needs. Write the condition for this repository *and* for the environments you use here. A condition that accepts only tags would refuse the workflow of step 9, which is started by hand on `main`. The two names are not secret, so they are stored as variables (`vars`). The sign-in step leaves a file named `gha-creds-….json` in the project folder until the job ends. It holds no lasting password, but it does hold a token that works during the job. So add `gha-creds-*.json` to `.gitignore`, and name the files you keep as an artifact one by one, as above, never the whole folder.

Both workflows that talk to Google Play use the same `concurrency` group, because Google accepts one set of changes to an app at a time. Normally GitHub keeps only one run waiting in a group, and a third would replace the second. `queue: max` lets up to 100 wait and runs them one after another. A run that waits for approval also holds the group, so approve or reject it soon.

`publishReleaseBundle` comes from **Gradle Play Publisher**, a community plugin. The build file needs:

```kotlin
plugins {
    id("com.github.triplet.play") version "4.1.2"
}

play {
    useApplicationDefaultCredentials.set(true)   // use what the sign-in step prepared
    track.set("internal")
}
```

The upload goes to the **internal track**, a version of your app in the Play Store that only testers you name can see. The very first upload of a new app must be made by hand in Play Console; the plugin cannot create the app.

To release, raise the version numbers in the build file (`versionCode` must be higher than any you have uploaded), merge that, and push a tag:

```bash
git tag v1.3.0
git push origin v1.3.0
```

### Step 9: one user in a hundred

The testers are satisfied. If you now give the version to everybody and it crashes on one brand of phone, everybody with that phone has a broken app. So give it to 1 % first. A third workflow is started by hand and asks three questions. It uses a second environment, `play-production-rollout`. Create it in the settings like the first, allow only the branch `main`, and require an approval; it holds no secrets.

```yaml
name: Roll out
on:
  workflow_dispatch:
    inputs:
      action:
        description: What to do
        type: choice
        options: [start, increase, finish]
      version_code:
        description: For start, the versionCode that was tested, for example 41200001
      fraction:
        description: Share of users, for example 0.01 (ignored by finish)
        default: "0.01"

permissions:
  contents: read
  id-token: write

concurrency:
  group: play-publishing
  cancel-in-progress: false
  queue: max

jobs:
  rollout:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    environment: play-production-rollout
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21
      - uses: gradle/actions/setup-gradle@v6
        with:
          cache-read-only: true
      - uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.PLAY_PUBLISHER_SERVICE_ACCOUNT }}
      - name: Change the rollout
        env:
          ACTION: ${{ inputs.action }}
          VERSION_CODE: ${{ inputs.version_code }}
          FRACTION: ${{ inputs.fraction }}
        run: |
          case "$ACTION" in
            start)
              ./gradlew :app:promoteReleaseArtifact --from-track internal --promote-track production \
                --version-code "${VERSION_CODE:?enter the tested versionCode}" \
                --release-status inProgress --user-fraction "$FRACTION" ;;
            increase)
              ./gradlew :app:promoteReleaseArtifact --update production \
                --release-status inProgress --user-fraction "$FRACTION" ;;
            finish)
              ./gradlew :app:promoteReleaseArtifact --update production \
                --release-status completed ;;
          esac
```

Nothing is compiled here. The bundle that the testers used is **promoted**, so users get exactly the file that was tested. For *start*, the number says which one: a newer bundle may have arrived on the internal track since then, and without the number the plugin would choose for you. *Increase* and *finish* change the newest release that is already in production. So look in Play Console first, and check that this is the one you mean and that nobody has halted it. No signing key is needed either, which is why this job uses another environment.

Wait a day, and look at the crash rate for the new version in Play Console under *Android vitals*. If it is good, choose *increase* with 0.05, then 0.2 and 0.5, and at last *finish*. This is a **staged rollout**. If it is bad, press **Halt rollout** in Play Console. Nobody else receives the version.

The same button works later, when the version is already at 100 %: Play then offers the previous one again to people who have not updated.

Halting does not repair the phones that have it. Android refuses to replace an app by an older version, because the older code might not understand data the newer one has written. The only way is forward: repair the mistake, raise `versionCode`, and release again.

```mermaid
flowchart LR
    PR["Pull request"] -->|"tests, lint,<br/>release build, no keys"| MAIN["main"]
    MAIN -->|"tag v1.3.0<br/>a person approves"| INT["Signed bundle<br/>internal track"]
    INT -->|"same file"| P1["1 % of users"]
    P1 -->|"healthy"| P2["5 % → 20 % → 100 %"]
    P1 -->|"crashes"| H["Halt, repair,<br/>higher versionCode"]
```

### Step 10: the same in Jenkins

Many companies use **Jenkins**, a program that they install on their own servers. The ideas are the same with other names. A runner is an **agent**, a workflow is a **pipeline**, and it is described in a file called `Jenkinsfile`, written in a language named Groovy:

```groovy
pipeline {
    agent { label 'android' }
    options {
        timeout(time: 40, unit: 'MINUTES')
        disableConcurrentBuilds(abortPrevious: env.TAG_NAME == null)
    }
    stages {
        stage('Test') {
            steps {
                sh './gradlew :app:lintDebug :app:testDebugUnitTest :app:assembleRelease'
            }
        }
        stage('Release') {
            when { buildingTag() }
            steps {
                withCredentials([
                    file(credentialsId: 'play-upload-keystore', variable: 'UPLOAD_STORE_FILE'),
                    string(credentialsId: 'play-upload-store-pass', variable: 'UPLOAD_STORE_PASSWORD'),
                    string(credentialsId: 'play-upload-key-alias', variable: 'UPLOAD_KEY_ALIAS'),
                    string(credentialsId: 'play-upload-key-pass', variable: 'UPLOAD_KEY_PASSWORD'),
                    file(credentialsId: 'play-service-account-json', variable: 'GOOGLE_APPLICATION_CREDENTIALS')
                ]) {
                    sh '''
                        ./gradlew :app:bundleRelease
                        test -s app/build/outputs/bundle/release/app-release.aab
                        test -s app/build/outputs/mapping/release/mapping.txt
                    '''
                    archiveArtifacts artifacts: 'app/build/outputs/bundle/release/app-release.aab, app/build/outputs/mapping/release/mapping.txt'
                    sh './gradlew :app:publishReleaseBundle --track internal --artifact-dir app/build/outputs/bundle/release'
                }
            }
        }
    }
    post {
        always {
            junit testResults: '**/build/test-results/**/*.xml', allowEmptyResults: true
            cleanWs()
        }
    }
}
```

| In GitHub Actions | In Jenkins |
|---|---|
| `runs-on: ubuntu-latest` | `agent { label 'android' }`, one of your machines with that label |
| `run:` | `sh '...'` |
| secrets and an environment | the credentials store and `withCredentials` |
| `on: push: tags` | `when { buildingTag() }` |
| `if: always()` | `post { always { ... } }` |
| `upload-artifact` | `archiveArtifacts` |

Three differences matter on the first day. GitHub's runner is new each time, but a Jenkins agent is usually a real machine that keeps its files. `cleanWs()` empties the folder, or yesterday's APK may turn up in today's release. And look at the quotes: `sh '...'` with *single* quotes lets the shell read the variables. With double quotes, Jenkins puts the password into the command itself, where other programs on that machine can see it.

The third is the most important. This short file runs everything on one kind of agent. That is acceptable only if all the code comes from people you trust. If pull requests from others are built, their code runs on that machine too, and could wait there for the next release and take its keys. Then the release stage needs a separate agent that no pull request can use, as the [Jenkins section](#jenkins-for-enterprise-android--controlleragent-architecture-declarative-jenkinsfile--shared-libraries) shows. `buildingTag()` is a condition, not a guard: anybody who may push a tag meets it.

Jenkins also takes work that GitHub does for you: updates, plugins, backups, disk space. [A later section](#github-actions-vs-jenkins-vs-bitrise--gitlab-ci--staff-decision-matrix) helps with the choice.

### The whole model

| You saw | Its name | What to read for more |
|---|---|---|
| A file that starts a computer for each PR | workflow, job, runner | [GitHub Actions in depth](#github-actions-for-android--internals-workflows--matrix-sharding) |
| Saved downloads and results | cache | [Memory and caches](#android-ci-architecture-gradle-daemons--remote-cache-integrity) |
| Secrets behind an approval | environment | [GitHub Actions in depth](#github-actions-for-android--internals-workflows--matrix-sharding) |
| A key that lasts an hour | OIDC, Workload Identity Federation | [Signing and publishing](#signing-fastlane-gradle-play-publisher--staged-release-trains) |
| 1 %, then more, or stop | staged rollout, halt | [Signing and publishing](#signing-fastlane-gradle-play-publisher--staged-release-trains) |
| `Jenkinsfile`, agent | Jenkins pipeline | [Jenkins](#jenkins-for-enterprise-android--controlleragent-architecture-declarative-jenkinsfile--shared-libraries) |

If you came here with a problem, start from this table. Its answers use words that the sections explain.

| Question you are asking | Where the answer lives | The one rule to remember |
|---|---|---|
| **"Why did my build disappear with `exit code 137` and no explanation?"** | [Memory and caches](#android-ci-architecture-gradle-daemons--remote-cache-integrity) | Gradle, Kotlin, tests and the emulator *together* used more memory than the machine has, and Linux ended one of them |
| **"Why did two green PRs break `main` when both were merged?"** | [GitHub Actions in depth](#github-actions-for-android--internals-workflows--matrix-sharding) | Each was tested without the other. A **merge queue** (`merge_group`) tests them together first |
| **"Why do emulators time out on CI and not on my laptop?"** | [GitHub Actions in depth](#github-actions-for-android--internals-workflows--matrix-sharding) | Allow KVM, use a slim system image (`aosp-atd`), and run one emulator per small machine |
| **"Why did our Jenkins server fill its disk, leak a password, or block port 5037?"** | [Jenkins](#jenkins-for-enterprise-android--controlleragent-architecture-declarative-jenkinsfile--shared-libraries) | Never build on the controller, use single quotes for secrets, and separate jobs that share a machine |
| **"Stay on GitHub Actions, or move to Bitrise or Jenkins?"** | [Which one to choose](#github-actions-vs-jenkins-vs-bitrise--gitlab-ci--staff-decision-matrix) | Let others run it until cost, network rules or special hardware force you |
| **"A bad release has reached 5 % of users. How do we go back?"** | [Signing and publishing](#signing-fastlane-gradle-play-publisher--staged-release-trains) | You cannot. Halt to protect the other 95 %, then ship a repair with a higher `versionCode` |

---

## GitHub Actions for Android — Internals, Workflows & Matrix Sharding

### 1 · In one line
The workflow from the opening, made ready for a busy team: runs that do not interfere, tests spread over several machines, changes tested together before they are merged, and keys that nobody can take.

### 2 · The problem it solves
Two people each open a pull request. Asha changes `pay(amount: Long)` to `pay(amount: Money)` and corrects every place that calls it. Ben, in another file, adds a new button that calls `pay(500L)`. Both runs are green, because each was tested with the `main` of that morning. Git sees no conflict, because the files are different. Both are merged, and `main` no longer compiles.

Nobody did anything wrong. The workflow tested the wrong thing: each change alone, and not the result of both.

That is one of four problems that appear when a small workflow meets a big team:

| A setup that looks reasonable | What goes wrong |
|---|---|
| Saving `~/.gradle` by hand with `actions/cache` | Files are saved while Gradle still has them open; old library versions pile up until the store is full |
| Only `pull_request` checks, no merge queue | Asha and Ben, about once a week |
| Four emulators on one standard runner | Each wants about two processor cores and there are four in all, so tests time out at random |
| A long-lived Google key among the secrets, and the keystore written into the project folder | A leaked key works for years, and the keystore ends up in an uploaded artifact |

### 3 · 💻 Example
First, a workflow with the mistakes that are found most often in real projects. Try to find them before you read the comments:

```yaml
# fragment
# 🔴 Naive / Buggy & Leaky Workflow (.github/workflows/ci-bad.yml) — DO NOT COPY!
name: Android CI (Naive)
on: [push, pull_request] # ❌ Runs twice on internal PRs! Missing merge_group! No concurrency cancel!

jobs:
  build-and-test:
    runs-on: macos-latest # ❌ About ten times the price of ubuntu-latest, for a build that runs on Linux!
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-java@v6
        with:
          distribution: 'temurin'
          java-version: '17'
      - uses: actions/cache@v6 # ❌ Saved while Gradle is still running, and it includes build/!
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

Now a set for a team with many modules. It has three parts: a declaration of the emulator, a workflow for pull requests, the merge queue and `main`, and a release workflow. Everything new compared with the opening is explained in a comment. Tasks such as `spotlessCheck` and `detektDebug` exist only if you use those plugins.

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
  group: ${{ github.workflow }}-${{ github.event_name }}-${{ github.event.pull_request.number || github.ref }}
  # ✅ Cancel stale commits on open PRs immediately; NEVER cancel merge_group or main cache-writer runs!
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  verify-jvm:
    name: Static Analysis, Unit Tests & Release R8 Check
    if: github.event_name != 'push'
    runs-on: ubuntu-latest # 4 cores/16 GB in public repositories, 2 cores/8 GB in private ones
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
      - uses: actions/checkout@v7
        with:
          fetch-depth: 0   # the whole history: Spotless compares with origin/main (chapter 16)

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21

      - name: Configure Gradle & Read-Only Caches
        uses: gradle/actions/setup-gradle@v6
        with:
          cache-read-only: true
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}
          dependency-graph: disabled

      - name: Run Combined Verification & Unsigned R8 Shrink Check
        # Finds a release that does not build. A crash caused by R8 needs a device test of a shrunk build.
        # Single invocation shares one warm daemon + task graph; release signingConfig is guarded when
        # UPLOAD_STORE_FILE is absent, so :app:assembleRelease runs :app:minifyReleaseWithR8 cleanly!
        run: >
          ./gradlew spotlessCheck detektDebug lintRelease testDebugUnitTest :app:assembleRelease
          --console=plain --stacktrace

      - name: Upload Failure Reports & R8 Diagnostics
        if: failure()
        uses: actions/upload-artifact@v7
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
      - uses: actions/checkout@v7

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@v6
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
          -Pandroid.testoptions.manageddevices.emulator.gpu=swiftshader_indirect
          -Pandroid.testInstrumentationRunnerArguments.numShards=4
          -Pandroid.testInstrumentationRunnerArguments.shardIndex=${{ matrix.shard }}
          --console=plain --stacktrace

      - name: Upload Instrumented XML & Logcat on Failure
        if: failure()
        uses: actions/upload-artifact@v7
        with:
          name: atd-shard-${{ matrix.shard }}-reports
          retention-days: 7
          path: app/build/outputs/androidTest-results/managedDevice/**

  populate-main-cache:
    name: Populate Remote HTTP Cache
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    # ✅ Branch-protected GitHub Environment restricts CACHE_WRITER_* secrets strictly to 'main'
    environment:
      name: main-cache-writer
    permissions:
      contents: read
    timeout-minutes: 25
    env:
      CI: "true"
      GRADLE_CACHE_PUSH: "true"
      GRADLE_CACHE_USER: ${{ secrets.CACHE_WRITER_USER }}
      GRADLE_CACHE_TOKEN: ${{ secrets.CACHE_WRITER_TOKEN }}
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@v6
        with:
          cache-read-only: false
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}

      - name: Build Main Graph & Push Verified Task Outputs to Remote Cache
        run: >
          ./gradlew spotlessCheck detektDebug lintRelease testDebugUnitTest :app:assembleRelease
          --console=plain --stacktrace

  submit-dependency-graph:
    name: Submit Dependency Graph to Dependabot
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    # ✅ Sending the list needs 'contents: write', which also allows pushing code. So it is a job of its own:
    # the tests, lint and release build above never run with this right.
    permissions:
      contents: write
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v7
        with:
          persist-credentials: false   # do not leave the token on disk for the build to find

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/dependency-submission@v6
```

```yaml
# 🟢 Production-Grade Workflow 2: Protected Keyless OIDC Release & Symbol Archival (.github/workflows/release.yml)
name: Production Release Train

on:
  push:
    tags:
      - "v[0-9]+.[0-9]+.[0-9]+"

permissions:
  contents: read
  id-token: write  # Allows the job to ask GitHub for the signed statement that Google checks

concurrency:
  # One group for everything that changes the app on Google Play, so uploads never overlap.
  group: play-publishing
  cancel-in-progress: false # 🔴 CRITICAL: Never abort an active Play Store transaction mid-upload!
  queue: max                # Let further runs wait. The default keeps one and cancels the others.

jobs:
  sign-and-publish-internal:
    name: Build Signed AAB, Archive Symbols & Ship to Play Internal
    runs-on: ubuntu-latest
    timeout-minutes: 35
    environment:
      name: play-production-signing # Protected GitHub Environment (restricts secrets to v* tags + optional reviewer gate)
    env:
      CI: "true"
    steps:
      - uses: actions/checkout@v7

      - uses: actions/setup-java@v6
        with:
          distribution: temurin
          java-version: 21

      - uses: gradle/actions/setup-gradle@v6
        with:
          cache-read-only: true
          cache-encryption-key: ${{ secrets.GRADLE_ENCRYPTION_KEY }}

      - name: Exchange GitHub OIDC Token for Short-Lived Google Cloud Credentials
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.PLAY_PUBLISHER_SERVICE_ACCOUNT }}
          # Writes a credentials file that Gradle Play Publisher and Fastlane find by themselves.
          create_credentials_file: true

      - name: Materialize Upload Keystore into Isolated $RUNNER_TEMP
        # The secret arrives as an environment variable, never as text inside the script.
        env:
          KEYSTORE_BASE64: ${{ secrets.UPLOAD_KEYSTORE_BASE64 }}
        run: |
          umask 077
          printf '%s' "${KEYSTORE_BASE64}" | base64 --decode > "${RUNNER_TEMP}/play-upload.jks"
          echo "UPLOAD_STORE_FILE=${RUNNER_TEMP}/play-upload.jks" >> "${GITHUB_ENV}"

      - name: Assemble Signed AAB, R8 Mapping & Native Debug Symbols
        # android.buildTypes.release.ndk.debugSymbolLevel = "FULL" bundles native-debug-symbols.zip automatically
        # The passwords belong to this step only. In the env of the job, every action could read them.
        env:
          UPLOAD_STORE_PASSWORD: ${{ secrets.UPLOAD_STORE_PASSWORD }}
          UPLOAD_KEY_ALIAS: ${{ secrets.UPLOAD_KEY_ALIAS }}
          UPLOAD_KEY_PASSWORD: ${{ secrets.UPLOAD_KEY_PASSWORD }}
        run: |
          ./gradlew :app:bundleRelease --console=plain --stacktrace
          test -s app/build/outputs/bundle/release/app-release.aab
          test -s app/build/outputs/mapping/release/mapping.txt

      - name: Shred Temporary Keystore (Guaranteed Cleanup)
        if: always()
        run: |
          KEYSTORE_PATH="${UPLOAD_STORE_FILE:-${RUNNER_TEMP}/play-upload.jks}"
          if [ -f "${KEYSTORE_PATH}" ]; then
            shred -u "${KEYSTORE_PATH}" 2>/dev/null || rm -f "${KEYSTORE_PATH}"
          fi

      - name: Archive Immutable Release Bundle, R8 mapping.txt & Native Symbols
        uses: actions/upload-artifact@v7
        with:
          name: release-artifacts-${{ github.ref_name }}
          retention-days: 90
          if-no-files-found: error
          path: |
            app/build/outputs/bundle/release/*.aab
            app/build/outputs/mapping/release/mapping.txt
            app/build/outputs/mapping/release/seeds.txt
            app/build/outputs/native-debug-symbols/release/native-debug-symbols.zip

      - name: Publish that bundle to the internal track
        run: >
          ./gradlew :app:publishReleaseBundle --track internal
          --artifact-dir app/build/outputs/bundle/release
          --console=plain --stacktrace
```

**The same files in motion:**

1. You push a commit to `feat/pay`. The PR starts run 501, which may read caches and has no other rights.
2. Ninety seconds later you push a correction. Run 501 is cancelled, and run 502 starts. After the checks on the computer have passed, four emulator jobs run side by side, about seven minutes in all.
3. Your reviewer presses *Merge when ready*. GitHub makes a branch named like `gh-readonly-queue/main/pr-101-…` and starts the workflow with the event `merge_group`. The combined code is tested.
4. It passes, and `main` moves. The push starts `populate-main-cache`, the only job that may write to the shared cache.
5. The release manager pushes `v4.12.0`. `release.yml` waits for approval, receives its keys, builds, saves the bundle and `mapping.txt`, and then uploads that bundle. The key file is deleted even if a step failed.

### 4 · Why it was designed this way
A GitHub runner is a virtual machine for one job. A standard Linux one has **4 processor cores and 16 GB of memory for public repositories, and 2 cores and 8 GB for private ones**; bigger ones can be rented. It can run emulators at full speed, and it is destroyed after the job. The cache for a repository holds **10 GB** at first. It can be made larger, and what is above 10 GB is billed. When it is full, the entries that have not been used for longest are removed, and so is anything unused for seven days.

Two rules follow for runs that happen at the same time.

1. **A check may be cancelled; a change to the world may not.** If a PR gets a new commit, the old result is worthless, so cancel it. A run that is writing the shared cache or uploading to Google Play must finish. A cancelled upload can leave a release half made.
2. **Test what will be, not what was.** A **merge queue** builds a temporary branch with `main`, the changes already waiting, and yours. It runs the checks on that and moves `main` only if they pass. Ben's change fails there, he is told, and `main` stays whole. Merge queues exist for public repositories owned by an organisation, and for private ones on GitHub Enterprise Cloud.

**Why several machines and not a bigger one?** An emulator needs about two cores and 2 GB. Four jobs with one emulator each have 16 cores between them, and a suite of 24 minutes takes about six. Splitting tests in this way is called **sharding**.

### 5 · 🏗️ How it works internally
```mermaid
flowchart TD
    PR_A["PR #101: Renames pay(cents) -> pay(Money)"] --> MQ["GitHub Merge Queue"]
    PR_B["PR #102: Adds new call pay(500L)"] --> MQ
    MQ --> SpecA["gh-readonly-queue/main/pr-101 (Main + #101)"]
    MQ --> SpecAB["gh-readonly-queue/main/pr-102 (Main + #101 + #102)"]
    SpecA -->|"CI Green"| FastFwd["Fast-Forward main to #101"]
    SpecAB -->|"Compile Error: pay(Long) unresolved!"| EvictB["Evict #102 & Notify Author (main stays 100% green!)"]
```

**1. Inside `gradle/actions/setup-gradle@v6`.** What does it do that a few lines with `actions/cache` do not?

- **It checks the wrapper.** Before Gradle starts, the checksum of every `gradle-wrapper.jar` in the repository is compared with Gradle's official list. (`gradle/actions/wrapper-validation@v6` does only this. You need it if a job uses the wrapper without `setup-gradle`.)
- **It stores pieces, not one lump.** Downloaded libraries, generated files and task results are saved separately and only once, so less has to be moved and the 10 GB last longer.
- **It stops Gradle first.** After the job it ends the Gradle daemon, so that no file is saved while it is open. Then it writes a summary of what came from the cache on the page of the run.

Since version 6 this caching is a closed-source part with terms of its own: free for public repositories, and in December 2026 a "free preview" for private ones. With `cache-provider: basic` you get a simpler open-source version. Saving the configuration cache works only with the default provider and a key in `cache-encryption-key`, because a saved plan can contain secret values.

A separate action, `gradle/actions/dependency-submission@v6`, sends GitHub the list of all your libraries, so that it can warn you about known security holes. It needs `contents: write`, the right to change the repository, so run it only after a merge and in a job of its own.

> 🗄️ **GitHub Actions Cache vs Remote HTTP Gradle Cache (2-sentence rule):** The **GitHub Actions branch-scoped cache** (`gradle/actions/setup-gradle@v6`) stores `~/.gradle` wrapper/dependency JARs and configuration-cache state in GitHub's storage for the repository (10 GB unless you pay for more) (scoped to the branch with read-only fallback to `main`), invisible to developer laptops and external CI systems. A **remote HTTP Gradle build cache** (`buildCache { remote<HttpBuildCache> }` backed by Artifactory, Nginx, or Develocity) serves content-addressed `@CacheableTask` outputs (`FROM-CACHE`) over HTTPS across *every* CI runner and every engineer's local Android Studio build alike.

**2. Headless Emulators (`aosp-atd`) & Horizontal Test Sharding vs Firebase Test Lab.**
- **Why `aosp-atd` (Automated Test Devices)—and where NOT to use it?** Standard `google_apis_playstore` system images boot Pixel Launcher, WallpaperService, Google Play Store auto-updaters, and background GMS sync—all fighting your test APK for CPU cycles. `aosp-atd` (the SDK manager offered it up to API 36 in December 2026) strips non-essential system UI and background services at the OS image level, cutting boot time and memory footprint dramatically for **functional UI / Compose / Espresso tests**. However, **never use `aosp-atd` to generate Baseline Profiles or run Macrobenchmarks**: stripped `SystemUI` and headless rendering paths skew ART profile guided compilation, so Baseline Profile generation requires a standard **`aosp`** GMD image (non-ATD) or physical device, and Macrobenchmark timing assertions require real physical hardware (see [14 · Performance & Memory](14-performance-and-memory.md)).
- **Two completely different sharding knobs (don't mix them up):**
  - **Several emulators on one machine** (*vertical* sharding). `-Pandroid.experimental.androidTest.numManagedDeviceShards=4` tells AGP to start **4 emulators side by side on the same machine**. That is good on your own server with 32 cores. On a runner with 2 to 4 cores the emulators take the processor from each other, and tests time out.
  - **One emulator on each of several machines** (*horizontal* sharding). `strategy.matrix.shard: [0, 1, 2, 3]` starts **4 separate runners**. Each allows KVM, starts **one** `aosp-atd` emulator, and passes `-Pandroid.testInstrumentationRunnerArguments.numShards=4` and `shardIndex=${{ matrix.shard }}`. The test runner sorts all `@Test` methods into four fixed groups and runs only the one with its number. (A third name, `numUniformShards`, belongs to Firebase Test Lab and does nothing for these emulators.)
- **When to hand off to Firebase Test Lab (FTL):** Use GMD `aosp-atd` on PRs/Merge Queue for fast, zero-extra-bill functional gates (`< 8 min`), and run **Firebase Test Lab** (`gcloud firebase test android run` with Flank or native sharding) nightly or pre-release against **real physical Samsung, Pixel, Xiaomi, and Motorola hardware** to catch OEM driver, camera, and Samsung OneUI quirks an AOSP emulator can never reproduce.

**3. Keyless OIDC + `$RUNNER_TEMP` Ephemeral Secret Hygiene.**
Instead of pasting a permanent Google Cloud Service Account `.json` into GitHub Secrets:
1. In Google Cloud, create a **Workload Identity Pool and Provider** that trusts `https://token.actions.githubusercontent.com`, and give each job only what it needs. For signing and uploading, require the repository and the environment, for example `assertion.repository == 'acme/shop-android' && assertion.environment == 'play-production-signing'`. The rollout job and a scheduled watchdog run on `main` and not on a tag, so they need conditions of their own, best with separate service accounts: one that may promote, and one that may read the figures and halt. (Do not compare the text of the `sub` claim with an old guide: for repositories created after 15 July 2026 it also contains numeric ids.)
2. In the `release` job, ask for `permissions: { id-token: write, contents: read }` and run `google-github-actions/auth@v3`. It writes a small credentials file, which contains no lasting password but a token that is valid during the job, and sets `GOOGLE_APPLICATION_CREDENTIALS` to its path. Gradle Play Publisher reads it with `useApplicationDefaultCredentials.set(true)`. A script that calls Google directly, such as the watchdog below, needs a token with named rights instead: set `token_format: access_token` and `access_token_scopes` (`https://www.googleapis.com/auth/androidpublisher`, and `https://www.googleapis.com/auth/playdeveloperreporting` for the crash figures).
3. `${{ runner.temp }}` works in the `env:` of a step but not in that of a whole job, because the job has no runner yet when that part is read. So decode your Base64 Upload Keystore inside a `run:` step directly to `"${RUNNER_TEMP}/play-upload.jks"`, export `echo "UPLOAD_STORE_FILE=${RUNNER_TEMP}/play-upload.jks" >> "${GITHUB_ENV}"` (strictly outside `${{ github.workspace }}` so `actions/upload-artifact` can never bundle it), and shred/delete it inside an **`if: always()`** teardown step.

### 6 · ⚠️ Caveats & gotchas
- **By default, `concurrency` keeps one waiting run, not a queue.** Even with `cancel-in-progress: false`, a third run in a group replaces the second, which was waiting. For uploads to Google Play, add `queue: max`: up to 100 runs then wait their turn. (It cannot be combined with `cancel-in-progress: true`.) Do not use a group for each tag instead (`...-${{ github.ref }}`). Then two uploads may run together, and when one commits its changes at Google, the other's open *edit* becomes invalid and it fails.
- **A release build trusts what it takes from a cache.** The release workflow here reads what `main` has stored, which is quicker. The strict way is to build a release from nothing: `cache-disabled: true` for `setup-gradle`, and `--no-build-cache` for Gradle. It costs some minutes, and a poisoned cache can no longer reach your users.
- **`${{ runner.temp }}` is rejected inside job-level `env:`:** GitHub reads that part before a runner is assigned (`Unrecognized named-value: 'runner'`). Use it in the `env:` of a step, as in the opening, or set the value in a step through `"${GITHUB_ENV}"`.
- **A version tag can be moved.** `@v7` is a name in somebody else's repository, and whoever controls it can point it at other code. For jobs that hold keys, name the exact commit: `actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1`. Dependabot can keep such lines up to date.
- **GitHub Branch Protection gotcha with Merge Queues:** Once you enable a Merge Queue on `main`, every required status check must listen to **`merge_group:`** in addition to `pull_request:`. If a required workflow omits `merge_group:`, the queue waits forever for a status check that never triggers.
- **`pull_request_target` can give strangers your secrets.** Never check out untrusted PR `HEAD` code (`ref: ${{ github.event.pull_request.head.sha }}`) inside a `pull_request_target` workflow and run `./gradlew`—`pull_request_target` runs in the base repository's security context with full access to secrets and write tokens. Since version 7, `actions/checkout` refuses to check out a fork's code in this event unless you override it. Keep untrusted builds strictly on `pull_request`.
- **`macos-latest` costs about ten times as much per minute as `ubuntu-latest`:** $0.062 against $0.006 for a standard runner in a private repository (December 2026; standard runners are free in public ones). Never run Android-only Gradle or Linux KVM emulator jobs on macOS runners; reserve macOS strictly for Kotlin Multiplatform (`iosSimulatorArm64Test` / Xcode framework) stages.
- **AVD snapshot caching trap:** Caching `~/.android/avd` across GMD runs without matching exact system image revisions can fail with `Snapshot hardware mismatch`. Let `setup-gradle` or a dedicated read-only SDK system-image cache key (`sdk-atd-api34-v1`) cache downloaded `/usr/local/lib/android/sdk/system-images/android-34/aosp_atd/` packages rather than dirty runtime AVD userdata images.

### 7 · 🧠 Misconceptions
| Common belief | What is actually true |
|---|---|
| *"Requiring 'branches must be up to date before merging' makes a Merge Queue unnecessary"* | Without a queue, merging PR #1 invalidates PRs #2–#10 simultaneously, forcing 9 manual rebases and 9 full CI reruns (`O(N²)` CI burn). A Merge Queue pipelines speculative batches automatically with zero human rebasing. |
| *"GitHub Actions Linux runners cannot run hardware-accelerated Android emulators"* | Standard `ubuntu-latest` x64 runners expose `/dev/kvm` out of the box; only the non-root `runner` user's device-node permissions need the 2-line `udev` rule. |
| *"Sharding tests always means setting `numManagedDeviceShards=4`"* | `numManagedDeviceShards=4` launches **4 emulators on 1 VM** (starving a 2–4 vCPU runner). Across GitHub matrix runners, pass `AndroidJUnitRunner`'s `numShards` + `shardIndex` so each VM boots **1** emulator. |
| *"Deleting `upload.jks` at the last step of the workflow cleans it up"* | Normal steps are skipped when an earlier build step fails. Cleanup **must** declare `if: always()` (and write to `$RUNNER_TEMP` in the first place). |

### 8 · ✅❌ Pros & cons
| Feature | ✅ Pros | ❌ Cons / Trade-offs |
|---|---|---|
| **GitHub Merge Queue (`merge_group`)** | Guarantees `main` never breaks from semantic skew; eliminates manual rebase ping-pong | Adds one queue-validation cycle (~8–12 min) between clicking Merge and commit landing on `main` |
| **Matrix Sharded `aosp-atd` GMD** | Linear wall-clock speedup (`24 min -> ~6 min`) using standard cheap Linux VMs | Pays `N ×` fixed JVM/checkout/AVD boot overhead (~60–90 s × 4 shards) in billable minutes |
| **OIDC Workload Identity Federation** | Zero static cloud JSON keys to rotate or leak; cryptographic repo/tag binding | Initial GCP IAM Workload Identity Pool + Play Console Service Account linking takes ~20 min of one-time setup |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| Trigger CI on `pull_request`, `merge_group`, and `push: [main]` | `on: [push, pull_request]` (which runs duplicate jobs on every branch push) |
| Run `:app:assembleRelease` in PRs, and start a shrunk build on a device at least before each release | Finding out on release day that the release does not build, or from users that it does not start |
| Gate `instrumented-atd-shards` with `needs: verify-jvm` | Burning 4× emulator minutes on a PR that doesn't even compile or pass unit tests |
| Check each file with `test -s` before you archive and publish | Relying on `if-no-files-found: error`, which fails only if *none* of the paths matches, so a bundle without its `mapping.txt` passes |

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
- GitHub Docs: OpenID Connect (OIDC) Hardening in Cloud Providers — <https://docs.github.com/en/actions/concepts/security/openid-connect>
- Android Developers: Scale Your Tests with Gradle Managed Devices & ATD — <https://developer.android.com/studio/test/gradle-managed-devices>

---

## Android CI Architecture, Gradle Daemons & Remote Cache Integrity

### 1 · In one line
Two things decide whether builds on a server are reliable and quick: all programs together must fit into the memory of the machine, and results must be shared without letting strangers write to the store.

### 2 · The problem it solves
One morning a build ends like this:

```text
Gradle build daemon disappeared unexpectedly (it may have been killed or may have crashed)
Error: Process completed with exit code 137.
```

There is no error in your code and no stack trace. You start it again, and it passes. The next day it happens to somebody else.

An Android build is not one program. Gradle is one, the Kotlin compiler is another, each group of tests runs in a third, and an emulator is a fourth. Each has its own limit for memory (`-Xmx`), and each stays below it. But the *machine* has 16 GB, and together they want 18. Linux then ends one of them at once, without asking. The number 137 is 128 + 9, and 9 is the signal for "end immediately". Other things can send that signal too, for instance somebody who cancels a job, so confirm the cause: on your own machine `sudo dmesg` shows `Out of memory: Killed process`, and on a rented one the memory graph or a run with smaller limits tells you.

The remedy sounds wrong at first. You must make the limits *smaller*, so that they fit together.

| A setup that looks reasonable | What goes wrong |
|---|---|
| Copying `-Xmx8g` from a laptop with 64 GB | The sum no longer fits, and builds die with 137 |
| `--no-daemon` on five separate Gradle commands | Each starts from cold, 8 to 15 seconds every time. If the memory settings differ from the defaults, a second process is started anyway |
| Letting every branch write to the shared cache | One bad or malicious branch puts wrong files where the release build will find them |
| A task of your own that declares files without saying how paths count | `/home/runner/...` and `/var/jenkins_home/...` give different keys, and nothing is ever found |

### 3 · 💻 Example
The first two blocks show one task of your own, before and after. Then come the settings for a shared cache server and for memory.

```kotlin
// fragment
// 🔴 Naive / Buggy: breaks cross-runner caching, OOMs 16 GB runners, and trusts PRs with write credentials!
abstract class GenerateFeatureCatalogTask : DefaultTask() {
    @get:InputFiles // ❌ Counts the full path, which is different on every machine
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
import org.gradle.api.file.DirectoryProperty
import org.gradle.api.file.RegularFileProperty
import org.gradle.api.tasks.CacheableTask
import org.gradle.api.tasks.InputDirectory
import org.gradle.api.tasks.OutputFile
import org.gradle.api.tasks.PathSensitive
import org.gradle.api.tasks.PathSensitivity
import org.gradle.api.tasks.TaskAction

@CacheableTask
abstract class GenerateFeatureCatalogTask : DefaultTask() {

    // One folder, so that "relative" has a clear meaning: relative to this folder,
    // both in the key and in the text we write.
    @get:InputDirectory
    @get:PathSensitive(PathSensitivity.RELATIVE)
    abstract val schemaDir: DirectoryProperty

    @get:OutputFile
    abstract val outputJson: RegularFileProperty

    @TaskAction
    fun generate() {
        val root = schemaDir.get().asFile
        val names = root.walkTopDown()
            .filter { it.isFile }
            .map { it.relativeTo(root).invariantSeparatorsPath }   // '/' on Linux and Windows
            .sorted()                                              // the file system promises no order
        outputJson.get().asFile.writeText(names.joinToString(separator = "\n", postfix = "\n"))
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
# 4 + 0.8 + 3 + 0.5 + 3 + 3.5 = 14.8 GB < 16 GB; on 2-core / 8 GB runners of private repositories, use -Xmx2560m / -Xmx2048m)
org.gradle.jvmargs=-Xmx4096m -XX:MaxMetaspaceSize=768m -XX:+UseG1GC -XX:+HeapDumpOnOutOfMemoryError -Dfile.encoding=UTF-8
kotlin.daemon.jvmargs=-Xmx3072m -XX:MaxMetaspaceSize=512m -XX:+UseG1GC
org.gradle.parallel=true
org.gradle.workers.max=4
org.gradle.caching=true
org.gradle.configuration-cache=true
android.nonTransitiveRClass=true
```

**What happens to one result, on two systems:**

1. GitHub builds `main` in `/home/runner/work/shop/shop`. Gradle (4.6 GB), Kotlin (3.3 GB) and two test processes (2.8 GB) use 10.7 of 16 GB. The key is made from relative paths and file contents, say `9f82c1…`. The cache does not have it, so the task runs, and the result is stored with the writer's password.
2. Jenkins builds PR 142 in `/var/jenkins_home/workspace/shop-PR-142`. The relative paths are the same, so the key is `9f82c1…` again. It is found, and nothing is compiled. This job has only the reader's password.
3. PR 143 comes from somebody with bad intentions, who sets `isPush = true` in `settings.gradle.kts`. The build tries to write, and the *server* answers `403 Forbidden`, because the password it was given may only read. A setting in the build file could not have stopped this, because the attacker controls that file.

### 4 · Why it was designed this way
**Memory.** `-Xmx` limits only the part of a Java process where your objects live, the *heap*. Each process also needs room for loaded classes, threads and native code, half a gigabyte or more. What Linux counts is the real total, called **RSS** (resident set size). A rule that works: add up heap and extras for everything that runs at the same time, and keep the sum below 85 % of the machine. The rest is for Linux itself, which uses it to keep files at hand.

**Caches.** A result may be reused if the same inputs always give the same output and the key covers all inputs ([chapter 16](16-gradle-build-r8-delivery.md#the-build-cache)). That makes results from different machines interchangeable. It also means that everybody trusts what is in the store. So code that nobody has reviewed may *read* from it and must not be able to *write*.

### 5 · 🏗️ How it works internally
```mermaid
flowchart TD
    Cgroup["Linux Runner VM cgroup (16 GB Physical RAM Limit)"] --> Launcher["Gradle CLI Client (~128 MB)"]
    Cgroup --> GDaemon["Gradle Daemon + R8 (-Xmx4g + ~1 GB Metaspace/Native)"]
    Cgroup --> KDaemon["Kotlin Compiler Daemon (-Xmx3g + ~512 MB Native)"]
    Cgroup --> Workers["AAPT2 Native Pool + Test Forks (2 x -Xmx1536m)"]
    Cgroup --> Headroom["OS Kernel + Tmpfs + Page Cache (~3.5 GB Headroom)"]
    GDaemon --> KeyCalc["Task Cache Key (hash of Relative Inputs + Classpath)"]
    KeyCalc -->|"PR Job: GET only"| RemoteCache["Remote HTTP Build Cache"]
    KeyCalc -->|"Main Job: GET + PUT"| RemoteCache
```

**1. Inside the `exit code 137` kill chain.** Distinguish two completely different out-of-memory failures:
- **`java.lang.OutOfMemoryError: Java heap space` (Exit Code 1):** A *single* JVM filled its own `-Xmx` ceiling while the Linux host still had plenty of free RAM. Gradle catches the Throwable, prints the culprit task (usually `:app:minifyReleaseWithR8` or `kaptDebugKotlin`), and exits cleanly. Fix: raise `-Xmx` for that specific daemon or fix a memory leak.
- **Linux ends the process (`128 + SIGKILL(9) = 137`):** Each Java process was *below* its own `-Xmx`, so none of them hurried to clean up. Together their RSS went over the limit of the container or machine. The kernel then ends the process with the highest `oom_score`, a measure of how much memory it would free. Fix: **lower** each `-Xmx`, and `org.gradle.workers.max` and `maxParallelForks`, until the sum fits.

**Concrete JVM sizing budgets by CI runner tier:**

> ⚠️ **Public and private repositories get different machines.** GitHub-hosted standard `ubuntu-latest` runners allocate **4 vCPU / 16 GB RAM on public repositories**, whereas **private repositories receive 2 vCPU / 8 GB RAM** on standard runners unless upgraded to GitHub **Larger Runners** (`4-core / 16 GB` or `8-core / 32 GB`). Private-repo teams on standard `ubuntu-latest` **must** use the **8 GB** row below. Settings made for 16 GB will sooner or later end with exit code 137 there.

| Runner RAM Tier | Typical Host | Gradle Daemon (`-Xmx` / Metaspace) | Kotlin Daemon (`-Xmx`) | Unit Test `maxParallelForks` × Heap | `org.gradle.workers.max` | Safe Emulator Co-residency? |
|---|---|---|---|---|---|---|
| **8 GB** | GitHub `ubuntu-latest` (**private repo**, 2 vCPU / 8 GB) / small K8s pod | `-Xmx2560m` / `512m` | `-Xmx2048m` | `1` fork × `-Xmx1024m` | `2` | ❌ **No** (run GMD in a dedicated job after compile, upgrade to Larger Runners, or use FTL) |
| **16 GB** | GitHub `ubuntu-latest` (**public repo**, 4 vCPU / 16 GB) / 4-core Larger Runner | `-Xmx4096m` / `768m` | `-Xmx3072m` | `2` forks × `-Xmx1536m` | `4` | ✅ **1** `aosp-atd` AVD (`2 GB` RAM) after compile |
| **32 GB+** | Larger Runner (8 vCPU) / Jenkins bare-metal slot | `-Xmx6144m` / `1024m` | `-Xmx4096m` | `4` forks × `-Xmx2048m` | `8` | ✅ **2** `aosp-atd` AVDs concurrently |

**2. What `CI=true` actually changes (and the `--no-daemon` nuance).**
Detecting `System.getenv("CI") != null` is convention, not magic—you wire the flags explicitly:
- **Daemon lifecycle:** If your job runs **multiple** Gradle steps (e.g., Step 1 `./gradlew detektDebug lintDebug`, Step 2 `./gradlew testDebugUnitTest`) OR uses `gradle/actions/setup-gradle`, **keep the daemon enabled**. The daemon warms JIT once on Step 1, serves Step 2 in milliseconds, and `setup-gradle`'s post-job hook stops it cleanly before snapshotting `~/.gradle`. Conversely, on a single-command containerized job where no cache post-hook runs, either combine all tasks into **one** `./gradlew` command or disable VFS watching (`-Dorg.gradle.vfs.watch=false`) since no second invocation will ever read the file-watcher table.
- **Log hygiene:** Always pass `--console=plain --stacktrace` (or set `org.gradle.console=plain`) in CI so ANSI progress-bar cursor rewrites don't flood build logs with 50,000 lines of `> Building 42%...` noise, and so transient exceptions print actionable frames on the first failure without needing a re-run.

**3. Remote Cache Poisoning & Path Relocatability.**
Gradle computes a task's build-cache key from: (a) the task class + build-logic implementation bytecode hash, (b) the Gradle version, and the JDK where a task declares it as an input (compilation does), (c) scalar `@Input` values, (d) normalized file fingerprints (`@InputFiles` + `@PathSensitive(...)`), and (e) output property names. Two subtle invariants govern correctness:
1. **Network-enforced write isolation:** Setting `isPush = false` in `settings.gradle.kts` based on an environment variable is **not** a security boundary if the CI runner still injects `GRADLE_CACHE_WRITE_PASSWORD` into fork/PR jobs—because untrusted PR code can edit `settings.gradle.kts` to `isPush = true`. Your remote HTTP cache node (Nginx/Artifactory/Develocity/Gradle Cache Node) must issue **two separate credentials**: a read-only credential (`GET`/`HEAD` only) available to internal PR branches, and a read-write credential (`PUT`) restricted to protected `main` workflows/agents. Fork PRs from external GitHub users receive *neither* secret and rely on GitHub Actions' built-in read-only cache restoration from `main`.
2. **Path normalization:** `@InputFiles` alone counts the full path, and Gradle does not accept it on a `@CacheableTask`. Always annotate source/resource/config trees with `@PathSensitive(PathSensitivity.RELATIVE)` (or `@Classpath` for JAR lists, which ignores timestamps and manifest order) so `/home/runner/work/repo/repo/config/detekt.yml` and `/Users/alice/StudioProjects/repo/config/detekt.yml` hash identically.

### 6 · ⚠️ Caveats & gotchas
- **`Filesystem traversal order` silently breaks reproducibility:** `File.listFiles()` and `ConfigurableFileCollection.files` return entries in underlying inode/filesystem order (`ext4` on Linux CI vs `APFS` on macOS). Always `.sorted()` file lists inside custom tasks before serializing outputs.
- **R8 runs inside the Gradle Daemon by default:** During `:app:minifyReleaseWithR8`, R8's whole-program call graph shares the Gradle Daemon's `-Xmx4096m` heap. On 200+ module apps where R8 needs 6 GB alone, run `bundleRelease` in a dedicated release job without concurrent unit-test forks so you can safely grant `-Dorg.gradle.jvmargs=-Xmx8g` on that step.
- **Windows vs Linux line endings (`CRLF` vs `LF`):** If a developer pushes from Windows with `core.autocrlf=true` and CI checks out on Linux with `LF`, raw file byte hashes differ across OSes. Commit a `.gitattributes` enforcing `* text=auto eol=lf` across all `.kt`, `.kts`, `.xml`, and `.json` files.
- **Never cache `<module>/build/` across CI jobs:** `build/` contains absolute machine paths and incremental compiler snapshots tied to local timestamps; restoring it causes phantom `NoSuchMethodError` and KSP crashes. Cache only `~/.gradle/caches` and the remote HTTP build cache.

### 7 · 🧠 Misconceptions
| Common belief | What is actually true |
|---|---|
| *"Adding `-Xmx12g` on a 16 GB CI runner stops OutOfMemory crashes"* | It **causes** `exit code 137` kills. Once the Kotlin Daemon (`3 GB`) and two unit-test JVMs (`3 GB`) join your `12 GB` Gradle Daemon, the `18 GB` total trips the Linux kernel OOM-killer. |
| *"`--no-daemon` prevents Gradle from spawning a background daemon JVM"* | If `org.gradle.jvmargs` in `gradle.properties` specifies heap/GC flags that differ from the launcher process, `--no-daemon` **still forks a single-use daemon JVM** and simply kills it at the end of that command—paying cold startup on every step. |
| *"Setting `isPush = false` on PRs secures our remote Gradle cache"* | Untrusted PR code controls `settings.gradle.kts`. Security comes from **server-side credential separation** (read-only tokens on PRs, write tokens restricted to `main` protected environments). |
| *"If Gradle build caching is on, tasks automatically share outputs across machines"* | Only tasks annotated `@CacheableTask` (like `KotlinCompile`, `AndroidLintAnalysisTask`, and properly annotated custom tasks) use the build cache, and only when every input is path-relocatable. |

### 8 · ✅❌ Pros & cons
| Mechanism | ✅ What it buys you | ❌ What you pay / Operational cost |
|---|---|---|
| **Disciplined JVM cgroup budgeting** | Eliminates flaky `exit code 137` kills without upgrading to 2× pricier VMs | Slightly slower single-module peak GC throughput than unbounded 12 GB heaps |
| **Remote HTTP Build Cache (`main` write / PR read)** | PR builds copy what `main` has already built. How much that saves depends on your modules, so compare a day of runs before and after | Requires hosting/securing an HTTP cache node (Artifactory, S3/GCS cache proxy, or Develocity) and policing custom task relocatability |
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

## Signing, Fastlane, Gradle Play Publisher & Staged Release Trains

### 1 · In one line
Sign the bundle with your upload key, upload it once, give the same file to more and more users, and stop as soon as the numbers get worse.

### 2 · The problem it solves
On a web server, a bad version is replaced in a minute, and everybody sees the old one again. With an app you cannot do that. The program is on millions of phones that you do not control. Suppose version 4.12.0 changed the database, and 5 % of users have it. If you gave them 4.11.0 again, its code would open a database it has never seen. Android prevents this and refuses to install a lower `versionCode` (`INSTALL_FAILED_VERSION_DOWNGRADE`).

So a release needs brakes, not a reverse gear. You let few people in at first, you watch, you can close the door, and you can always send a newer version.

Four mistakes happen to almost everybody once:

| A mistake | What follows |
|---|---|
| Giving the fingerprint of your *upload* key to Google sign-in, Maps or `assetlinks.json` | Everything works in your own builds. In the Play Store version, sign-in, maps and links fail for everybody, because Google signed it with another key |
| Raising `versionCode` by hand in a PR | Two branches choose the same number, and Play answers `Version code 43 has already been used` |
| Releasing to 100 % on a Friday | A crash on one brand of phone reaches everybody over the weekend. Above 1.09 % of users with a crash, Google Play may show the app to fewer people |
| Thinking that *halt* takes the version back | It stops new installs. The people who have it keep the crash until a newer version comes |

### 3 · 💻 Example
The opening used a small build file. This one adds two things a team needs: a version number that is calculated, so that nobody chooses the same one twice, and debug symbols for native code. Choose *one* of the two publishing tools below.

```kotlin
// 🟢 app/build.gradle.kts — Monotonic Semantic versionCode + Guarded Signing + Gradle Play Publisher (GPP)
plugins {
    alias(libs.plugins.android.application)
    id("com.github.triplet.play") version "4.1.2"
}

val versionMajor = 4
val versionMinor = 12
val versionPatch = 0
// 1 for the first build of a version. For another build of the same version: -PversionBuild=2
val versionBuild = providers.gradleProperty("versionBuild").map(String::toInt).getOrElse(1)
require(versionMinor in 0..99 && versionPatch in 0..99 && versionBuild in 1..999) {
    "A number that does not fit its place would collide with another version"
}
// Long, so that a mistake cannot overflow before it is checked.
val calculated = versionMajor * 10_000_000L + versionMinor * 100_000L + versionPatch * 1_000L + versionBuild
require(calculated <= 2_100_000_000L) { "Google Play accepts at most 2,100,000,000" }
val computedVersionCode = calculated.toInt()   // 4.12.0, build 1 -> 41_200_001

val uploadStorePath = providers.environmentVariable("UPLOAD_STORE_FILE")

android {
    namespace = "com.example.shop"
    compileSdk { version = release(37) { minorApiLevel = 2 } }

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
    // Do not set releaseStatus here: a fixed COMPLETED would turn a later rollout to 5 % into 100 %.
    defaultToAppBundles.set(true)
}
```

```ruby
# 🟢 Option B: Fastlane Configuration (Gemfile + fastlane/Appfile + fastlane/Fastfile)
# --- Gemfile --- (Firebase uploads also need "gem 'fastlane-plugin-firebase_app_distribution'" in fastlane/Pluginfile)
source "https://rubygems.org"
gem "fastlane", "~> 2.243"
plugins_path = File.join(File.dirname(__FILE__), "fastlane", "Pluginfile")
eval_gemfile(plugins_path) if File.exist?(plugins_path)
```

```ruby
# --- fastlane/Appfile ---
package_name("com.example.shop")
# google-github-actions/auth sets this variable to a file that holds no password. Fastlane accepts it,
# and it accepts a classic service account key in the same place.
json_key_file(ENV["GOOGLE_APPLICATION_CREDENTIALS"]) if ENV["GOOGLE_APPLICATION_CREDENTIALS"]
```

```ruby
# --- fastlane/Fastfile ---
default_platform(:android)

platform :android do
  # Needs the upload key in the environment: Firebase does not accept an unsigned APK.
  desc "Distribute the signed release APK to QA testers via Firebase App Distribution"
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
      # Fastlane chooses 'inProgress' itself when `rollout` is below 1. Naming it makes the intent plain.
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

**A guard that stops a bad rollout by itself.** This script asks Google for the crash and freeze rates of the version that is being rolled out and halts it if they are too high. It is long, because it must change one release without touching the others. It has not been run against a real Play account for this edition, so try it on a test app first. It has three answers, and the second matters: `ok` (exit code 0), *not enough data* (2), and halted (3). Too little data is not good news, so nothing should increase the rollout after a 2. A 1 means that the script itself failed, for example because Google did not answer or the version is not being rolled out. Then a person has to look in Play Console, because even the answer to a successful halt can get lost on the way. Google's hourly figures arrive some hours late, so it complements a crash reporter such as Crashlytics and does not replace it.

```bash
#!/usr/bin/env bash
# 🟢 scripts/play-vitals-watchdog.sh — Queries Play Developer Reporting API & Safely Auto-Halts Staged Rollouts!
set -euo pipefail
trap 'exit 1' ERR   # any failed command ends the script with 1, so that 2 and 3 keep their meaning

PACKAGE_NAME="com.example.shop"
ROLLING_VERSION_CODE="${1:?Usage: play-vitals-watchdog.sh <versionCode>}"
CRASH_SLO_LIMIT="0.0100" # 1.00% circuit-breaker (safely below Play's 1.09% bad-behavior cliff)
ANR_SLO_LIMIT="0.0040"   # 0.40% circuit-breaker (safely below Play's 0.47% bad-behavior cliff)
MIN_USERS_SAMPLE=500     # Require >= 500 distinct devices before halting to prevent 1%-slice statistical noise

# On GitHub, the sign-in step hands over a token (see the workflow below). With a classic
# service account key, for example in Jenkins, gcloud makes one.
ACCESS_TOKEN="${PLAY_ACCESS_TOKEN:-}"
if [ -z "${ACCESS_TOKEN}" ]; then
  ACCESS_TOKEN="$(gcloud auth application-default print-access-token \
    --scopes=https://www.googleapis.com/auth/playdeveloperreporting,https://www.googleapis.com/auth/androidpublisher)"
fi

# Calls Google with the token. curl reads the header from a pipe, so the token is not part of the
# command line, which other programs on the machine could see. Do not add `set -x` to this script.
google() {
  printf 'Authorization: Bearer %s\n' "${ACCESS_TOKEN}" | curl -fsSL -H @- "$@"
}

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
CRASH_JSON="$(google -X POST \
  "https://playdeveloperreporting.googleapis.com/v1beta1/apps/${PACKAGE_NAME}/crashRateMetricSet:query" \
  -H "Content-Type: application/json" \
  -d "{
    \"timelineSpec\": ${TIMELINE_SPEC_JSON},
    \"metrics\": [\"userPerceivedCrashRate\", \"distinctUsers\"],
    \"dimensions\": [\"versionCode\"],
    \"filter\": \"versionCode = ${ROLLING_VERSION_CODE}\"
  }")"

ANR_JSON="$(google -X POST \
  "https://playdeveloperreporting.googleapis.com/v1beta1/apps/${PACKAGE_NAME}/anrRateMetricSet:query" \
  -H "Content-Type: application/json" \
  -d "{
    \"timelineSpec\": ${TIMELINE_SPEC_JSON},
    \"metrics\": [\"userPerceivedAnrRate\", \"distinctUsers\"],
    \"dimensions\": [\"versionCode\"],
    \"filter\": \"versionCode = ${ROLLING_VERSION_CODE}\"
  }")"

VERDICT="$(python3 -c '
import json, sys
from datetime import datetime, timedelta, timezone
crash, anr, version, crash_limit, anr_limit, min_users = sys.argv[1:7]

def newest(raw, rate_name):
    """(rate, users) for the most recent hour. The API does not promise an order, so compare times."""
    def hour(row):
        s = row.get("startTime", {})
        return datetime(s.get("year", 1), s.get("month", 1), s.get("day", 1), s.get("hours", 0), tzinfo=timezone.utc)
    rows = json.loads(raw).get("rows", [])
    if not rows:
        return None
    row = max(rows, key=hour)
    if datetime.now(timezone.utc) - hour(row) > timedelta(hours=12):
        return None                                   # too old to decide anything
    values = {m["metric"]: float(m["decimalValue"]["value"]) for m in row.get("metrics", [])}
    return values.get(rate_name), values.get("distinctUsers", 0.0)

verdicts = []
for raw, name, limit in ((crash, "userPerceivedCrashRate", crash_limit), (anr, "userPerceivedAnrRate", anr_limit)):
    result = newest(raw, name)
    # Each rate is judged only by its own number of users.
    if result is None or result[0] is None or result[1] < float(min_users):
        sys.stderr.write(f"{version} {name}: not enough recent data\n")
        verdicts.append("unknown")
    else:
        sys.stderr.write(f"{version} {name}: {result[0]:.2%} of about {result[1]:.0f} users\n")
        verdicts.append("halt" if result[0] >= float(limit) else "ok")
print("halt" if "halt" in verdicts else "unknown" if "unknown" in verdicts else "ok")
' "${CRASH_JSON}" "${ANR_JSON}" "${ROLLING_VERSION_CODE}" "${CRASH_SLO_LIMIT}" "${ANR_SLO_LIMIT}" "${MIN_USERS_SAMPLE}")"

case "${VERDICT}" in
  ok)      echo "Both rates are below the limits for ${ROLLING_VERSION_CODE}."; exit 0 ;;
  unknown) echo "Not enough data for ${ROLLING_VERSION_CODE}. Do not increase the rollout because of this run."; exit 2 ;;
esac

echo "A limit was exceeded. Halting the rollout of ${ROLLING_VERSION_CODE}..."

# 2. Open an Edit, GET existing production track (preserving the 'completed' fallback release!),
#    mutate ONLY target release -> 'halted', then PUT and commit!
EDIT_ID="$(google -X POST \
  "https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${PACKAGE_NAME}/edits" \
  -H "Content-Type: application/json" -d '{}' | python3 -c 'import sys,json; print(json.load(sys.stdin)["id"])')"

CURRENT_TRACK_JSON="$(google -X GET \
  "https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${PACKAGE_NAME}/edits/${EDIT_ID}/tracks/production")"

UPDATED_TRACK_JSON="$(python3 -c '
import json, sys
track_payload = json.loads(sys.argv[1])
target_code = str(sys.argv[2])
matched = False
for release_entry in track_payload.get("releases", []):
    codes = [str(code) for code in release_entry.get("versionCodes", [])]
    if target_code in codes and release_entry.get("status") == "inProgress":
        release_entry["status"] = "halted" # Keep userFraction (valid on 'inProgress' and 'halted')
        matched = True
if not matched:
    sys.stderr.write(f"versionCode {target_code} is not being rolled out on the production track\n")
    sys.exit(1)
print(json.dumps(track_payload))
' "${CURRENT_TRACK_JSON}" "${ROLLING_VERSION_CODE}")"

google -X PUT \
  "https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${PACKAGE_NAME}/edits/${EDIT_ID}/tracks/production" \
  -H "Content-Type: application/json" \
  -d "${UPDATED_TRACK_JSON}" > /dev/null

google -X POST \
  "https://androidpublisher.googleapis.com/androidpublisher/v3/applications/${PACKAGE_NAME}/edits/${EDIT_ID}:commit" > /dev/null

echo "🛑 Production rollout HALTED for ${ROLLING_VERSION_CODE} (fallback completed release preserved). Ship hotfix > ${ROLLING_VERSION_CODE}!"
exit 3
```

This workflow runs the script every half hour, as long as the repository variable `ROLLING_VERSION_CODE` has a value. Set it when a rollout starts (`gh variable set ROLLING_VERSION_CODE --body 41200001`) and delete it when the rollout is finished or halted. Its environment, `play-production-watchdog`, allows only `main` and needs *no* approval, because nobody is awake at three in the morning. The service account behind it should have no other work.

```yaml
# .github/workflows/watchdog.yml
name: Watch the rollout
on:
  schedule:
    - cron: "17,47 * * * *"      # GitHub may start it some minutes late
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

concurrency:
  # Not the group play-publishing: a release that waits for approval would hold up the guard.
  group: play-watchdog
  cancel-in-progress: false

jobs:
  watch:
    if: vars.ROLLING_VERSION_CODE != ''
    runs-on: ubuntu-latest
    timeout-minutes: 10
    environment: play-production-watchdog
    steps:
      - uses: actions/checkout@v7
      - id: google
        uses: google-github-actions/auth@v3
        with:
          workload_identity_provider: ${{ vars.GCP_WORKLOAD_IDENTITY_PROVIDER }}
          service_account: ${{ vars.PLAY_WATCHDOG_SERVICE_ACCOUNT }}
          token_format: access_token
          access_token_scopes: https://www.googleapis.com/auth/playdeveloperreporting,https://www.googleapis.com/auth/androidpublisher
      - name: Check the newest figures
        env:
          PLAY_ACCESS_TOKEN: ${{ steps.google.outputs.access_token }}
          VERSION_CODE: ${{ vars.ROLLING_VERSION_CODE }}
        run: |
          code=0
          bash scripts/play-vitals-watchdog.sh "$VERSION_CODE" || code=$?
          if [ "$code" -eq 2 ]; then
            echo "::warning::Not enough data yet. Do not increase the rollout."
            exit 0
          fi
          exit "$code"
```

The run turns red when the rollout was halted or the script failed, and GitHub then sends a notification. Make sure that it reaches a person.

### 4 · Why it was designed this way
**Why Android is so strict.** An app's private data belongs to a package name. Two checks protect it when an update arrives: the signature must come from the same author, and the version must not be lower. The second also stops an attacker from replacing your app with an old version whose security hole is known.

**Why two keys.** Google makes the APKs, so Google must sign them, and so it keeps the app signing key. Your upload key proves only that the bundle came from you. If your build server is robbed, you ask for a new upload key, and no user notices.

**Why the same file all the way.** Build once, then promote: internal testers, 1 %, 5 %, 20 %, 100 %. If you built again for production, a library might have a new version in the meantime, and `mapping.txt` would be a different one. You would be publishing something that nobody has tested.

### 5 · 🏗️ How it works internally
```mermaid
flowchart LR
    CI["CI Release Job (Tag v4.12.0)"] -->|"Signs .aab with Upload Key"| PlayAPI["Google Play Android Publisher API"]
    PlayAPI -->|"Verifies Upload Key · Strips Signature"| BundleEngine["Play Split Generator (ABI + Density + Locale)"]
    BundleEngine -->|"Re-signs Splits with App Signing Key"| Internal["Internal Track (QA Smoke Gate)"]
    Internal -->|"Promote Same versionCode 41200001"| Staged5["Production Staged (userFraction = 0.05)"]
    Staged5 --> Watchdog["Scheduled Play Vitals Watchdog (Reporting API)"]
    Watchdog -->|"Crash < 1.09% & ANR < 0.47%"| Ramp["Ramp 20% -> 50% -> 100%"]
    Watchdog -->|"Spike Detected!"| HaltHotfix["API status='halted' + Hotfix v4.12.1 (41201001)"]
```

**1. Which fingerprint goes where.**
When Play App Signing re-signs your splits, `PackageManager.getPackageInfo(..., GET_SIGNING_CERTIFICATES)` on user devices returns **Google's App Signing certificate**, *not* your Upload certificate. Every external verifier that checks caller authenticity compares against that runtime certificate:
- **Google Cloud OAuth 2.0 Android Client IDs** (Google Sign-In / Credential Manager)
- **Firebase Android App registrations** (`google-services.json` OAuth clients, App Check Play Integrity)
- **Google Maps / Places Android API key restrictions**
- **Passkeys & Android App Links** (`https://yourdomain.com/.well-known/assetlinks.json` `sha256_cert_fingerprints`)

Copy the fingerprints of the **app signing key** from Play Console's **Play app signing** page (in December 2026: *Protected with Play → Play Store protection → Manage Play app signing*) into all four places, beside those of your debug and upload keys for your own tests. A new app may have three of them, because Google signs new apps with a classical *and* a post-quantum key for Android 17 and with another classical key for older phones. Register all that the page lists, in the form each service asks for: SHA-1 for Android OAuth clients and restrictions on Maps keys, SHA-256 for App Links and passkeys, and for Firebase possibly both. Do this for each app: Google makes separate keys for every one, unless you chose a shared key.

**2. `versionCode` Monotonicity Strategies (CI Formula vs Play API Lookup).**
Android's `versionCode` max ceiling is `2,100,000,000` (`Int.MAX_VALUE` headroom reserved by Play at `2.1B`). Two battle-tested deterministic schemes avoid git-commit races:
- **Scheme A — Semantic Slot Arithmetic (Best for structured `major.minor.patch` release branches):**
  `versionCode = major * 10_000_000 + minor * 100_000 + patch * 1_000 + buildPatchOffset`
  Example: `v4.12.0` build `#1` -> `4 * 10_000_000 + 12 * 100_000 + 0 * 1_000 + 1 = 41,200,001` (supports up to `major = 209`, `99` minors, `99` patches, and `999` rebuilds per patch—and naturally leaves `41,200,002..41,201,001` open for a `v4.12.1` hotfix even after `main` moves on to `v4.13.0` (`41,300,001`)).
- **Scheme B — Play Developer API Max-Track Lookup (`google_play_track_version_codes` in Fastlane):** Queries all active Play tracks (`internal`, `alpha`, `beta`, `production`), takes `max(existingVersionCodes) + 1`. Simple if there is only one line of releases. With a `4.13.0` beta and a `4.12.x` hotfix at the same time it goes wrong: the hotfix is built later, so it gets the higher number, and beta testers are offered the older app as an update. Scheme A avoids that.

**3. Fastlane (`supply`) and Gradle Play Publisher (`GPP`) compared:**

| Criteria | Fastlane (`Gemfile` + `Fastfile` + `supply`) | Gradle Play Publisher (`com.github.triplet.play`) |
|---|---|---|
| **Runtime & Ecosystem** | Ruby (`Bundler` + `fastlane` gem) | Pure JVM / Kotlin Gradle plugin integrated with AGP variants |
| **Multi-Platform Teams (Android + iOS)** | 🟢 **Clear Winner** — identical `bundle exec fastlane release` mental model across Xcode & Gradle | ❌ Android-only |
| **Zero-Toolchain Setup** | 🟠 Needs `ruby/setup-ruby` + `Gemfile.lock` maintenance | 🟢 **Clear Winner** — runs straight inside `./gradlew publishReleaseBundle` |
| **Keyless OIDC / ADC Auth** | 🟢 `supply` accepts the same Workload Identity file as `json_key`; pass it `ENV["GOOGLE_APPLICATION_CREDENTIALS"]` | 🟢 **Native** — `useApplicationDefaultCredentials.set(true)` reads `google-github-actions/auth@v3` WIF credentials out of the box |
| **State of the project (December 2026)** | 🟢 Active; 2.243.0 | 🟠 "Maintenance mode": 4.x supports AGP 9 and accepts contributions, but issues are not answered |
| **Ecosystem Integrations** | 🟢 400+ actions (`firebase_app_distribution`, Slack, Jira, GitHub Releases, Screengrab) | 🟠 Focused strictly on Google Play Store publishing, promotion, and Play listings |

**4. Automated Release Gate & Play Vitals Watchdog.**
Google Play defines explicit **Bad Behavior Thresholds** in Play Vitals: **1.09%** for **User-perceived crash rate** and **0.47%** for **User-perceived ANR rate** (crossing these penalizes Play Store discovery and surfaces warning banners). There are also limits for a single phone model (8 % for both), so one brand can cause trouble while the average looks fine. Nobody wants to look at Play Console every hour on a Saturday, so define a tight internal **Service Level Objective (`SLO`)** inside those limits (`1.00%` crash, `0.40%` ANR) and run a scheduled GitHub Actions / Jenkins cron job every 30 minutes during active staged rollouts:
1. Authenticate via OIDC and ask for a token with both scopes, `playdeveloperreporting` and `androidpublisher` (`token_format: access_token` and `access_token_scopes`).
2. Query `crashRateMetricSet:query` and `anrRateMetricSet:query` for the `versionCode` that is being rolled out, by the hour in UTC (`HOURLY` `timelineSpec`). Choose the newest hour by its `startTime`; the API does not promise an order. Ignore it if it is too old.
3. Judge each rate by its *own* `distinctUsers`, and only from 500 upwards. With fewer, the answer is "unknown", not "healthy". If a rate is at its limit (`userPerceivedCrashRate >= 0.0100` or `userPerceivedAnrRate >= 0.0040`), open an Edit on the **Google Play Android Publisher API (`v3`)**, **`GET` the current `tracks/production` first**, change *only* that release from `inProgress` to `halted` (keep its `userFraction` and the `"completed"` release beside it), **`PUT`** the track, and `:commit` the edit.

### 6 · ⚠️ Caveats & gotchas
- **Promoting can stop a rollout that is under way.** By default, Gradle Play Publisher replaces the releases on the target track. If 4.12.0 is at 20 % and you promote 4.12.1, the first is halted. That is right for a repair. If you want both, use `--retain-existing-rollout`.
- **A finished rollout can now be halted too.** Google Play now also lets you halt a release that has reached 100 %, in Play Console or through the API. New users and those who have not updated then get the previous finished release. It needs such a release on that track, and it still does not change the phones that already have the bad version. ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/16285429))
- **Small-sample false alarms at `1%` rollout:** If only 40 people have opened your `1%` release at 3 AM and 1 user crashes twice, raw crash rate looks like `2.5%`. Always gate automated halts on a minimum denominator (`distinctUsers >= 500` or `1,000`) and pair Play Vitals (which aggregates with multi-hour latency) with real-time Crashlytics/Sentry webhook alerts for sub-5-minute detection (see [15 · Crashes, ANRs & Observability](15-crash-anr-and-observability.md)).
- **Google Play Publishing Review Approval Delay:** Even an automated hotfix (`v4.12.1`) still passes through Google Play's automated + policy review queue (typically 30 minutes to several hours, occasionally longer). Never rely on hotfixes alone to disable a risky new UI flow—wrap major new features in **remote feature flags** so you can kill-switch the broken path in 30 seconds *while* `v4.12.1` builds.
- **In-App Updates (`AppUpdateManager`) amplification:** Calling `AppUpdateType.IMMEDIATE` indiscriminately forces every opening device onto the newest available release—pair `IMMEDIATE` updates with remote config minimum-supported-version lists so you never force-upgrade users onto a build you just halted.
- **Play Console Edit atomicity & non-destructive `tracks/production` updates:** Every Play Publisher API mutation happens inside a transactional `Edit` ID and becomes live **only** when `:commit` succeeds. When halting a staged rollout via `PUT .../tracks/production`, **always `GET` the track first**, set only the staged release's `status = "halted"` (keeping its `userFraction`), and preserve the existing `"completed"` fallback release in `releases[]`—the update replaces the whole `releases[]` array, so leave nothing to chance about the release that serves the other `95%`. (Gradle Play Publisher 4.1.2 sends only the staged release when it changes a rollout. After each change, look in Play Console that the earlier version is still offered to everybody else.)

### 7 · 🧠 Misconceptions
| Common belief | What is actually true |
|---|---|
| *"Clicking 'Halt rollout' in Play Console rolls affected phones back to the previous stable version"* | Existing phones on `41200001` **stay on `41200001`** and keep crashing. Halting only protects the un-updated 95%; rescuing the 5% requires shipping `v4.12.1` (`41201001`, or `41200002` rebuild `#2`). |
| *"We should rebuild `:app:bundleRelease` from the release branch when promoting from `internal` to `production`"* | Rebuilding risks pulling a changed transitive plugin/timestamp and generating a **new** `mapping.txt`. Always **promote the exact `versionCode` artifact** already uploaded to `internal`. |
| *"Setting `debugSymbolLevel = 'FULL'` bloats the APK users download from Google Play"* | Play strips `BUNDLE-METADATA/.../native-debug-symbols` out of the `.aab` for crash symbolication on Google's servers—**zero bytes** of `.so` DWARF debug info reach user devices. |
| *"If someone steals our CI Upload Keystore, attackers can push malware directly to our users"* | An attacker still needs Play Console API / UI credentials, and once detected, you revoke and reset the Upload Key in Play Console without losing your app's permanent App Signing identity. |

### 8 · ✅❌ Pros & cons
| Practice | ✅ Pros | ❌ Cons / Cost |
|---|---|---|
| **Staged Rollout (`1% -> 5% -> 20% -> 50% -> 100%`) + Watchdog** | Caps blast radius of undetected OEM/R8 regressions to 1–5% of active devices | Full fleet adoption of features/fixes takes several days instead of one afternoon; backend APIs must support N-1/N-2 client versions simultaneously |
| **Semantic Slot `versionCode` Formula** | Deterministic, human-readable (`41200001` = `4.12.0 #1`), leaves room for patch hotfixes | Must guard against exceeding Play's `2,100,000,000` ceiling |
| **Binary Track Promotion (`internal -> production`)** | 100% guarantee that QA-tested bytes == Production bytes | Requires strict `versionName`/`BuildConfig` environment-switching (no compile-time staging URLs baked into release AAB!) |

### 9 · 🎯 When to use / avoid
| Do | Instead of |
|---|---|
| Build **one** production-pointed `.aab` (with debug/QA environment switchers gated behind internal auth or separate `staging` variant) and promote `internal -> production` | Compiling a brand-new, untested `.aab` right before `production` upload |
| Configure `ndk.debugSymbolLevel = "FULL"` + archive `mapping.txt` on every release | Staring at `pc 000000000004a1c8 libcheckout.so` or `a.b.c.f()` in Play Console during an emergency |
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

This is one change on its whole way, in a team that uses the big setup from this chapter. A developer adds coupons that can be redeemed with one tap. Everything goes well until it reaches 5 % of users.

```mermaid
flowchart TD
    S1["1–3. Pull request<br/>checks, then 4 emulators"] --> S4["4. Merge queue<br/>tested with the other changes"]
    S4 --> S5["5. main<br/>fills the shared cache"]
    S5 --> S6["6. Tag v4.12.0<br/>approved, signed, uploaded"]
    S6 --> S7["7–8. Internal testers,<br/>then 5 % of users"]
    S7 --> S9["9. 2.41 % of users see a crash:<br/>rollout halted"]
    S9 --> S11["10–11. Cause found,<br/>v4.12.1 released"]
```

**Before the merge**

1. **A push.** The developer pushes `feat/checkout`. GitHub starts the checks and cancels the run for an earlier commit on that branch. *Without this, machines work on results that nobody will read.*
2. **Checks without a device.** The job may only read the repository and the cache, and has no keys. Lint, unit tests and an unsigned release build pass in 4 minutes 10 seconds. Most modules come from the cache. *The release build is here so that a release which cannot be built is noticed now. In this team, one of the emulator jobs also starts a shrunk build, because a missing keep rule shows only when the app runs.*
3. **Emulators.** Four new machines each start one slim emulator and run a quarter of the 160 UI tests, in 5 minutes 40 seconds. *One machine with four emulators would have been slower and less reliable.*
4. **The merge queue.** A reviewer approves. GitHub makes a temporary branch from `main`, the PR before this one, and this one, and runs the checks again. They pass, and `main` moves. *If the other PR had renamed something in the coupon code, it would have shown here.*

**From `main` to testers**

5. **After the merge.** A job that only `main` may start builds once more, and writes the results to the shared cache. *It is the only job with the password for writing.* A second one sends GitHub the list of libraries.
6. **The tag.** The release manager pushes the signed tag `v4.12.0` and approves the run. The version number is calculated as 41200001. The job writes the upload key to a temporary file, builds and signs the bundle, and deletes the file. It saves the bundle, `mapping.txt` and the native symbols, and only then uploads the bundle, with a Google key that lasts an hour. *If `mapping.txt` were lost, step 10 would be impossible.*
7. **Internal track.** Google checks the upload key, makes APKs for each kind of phone, and signs them with the app signing key. Eighty colleagues install the app from the Play Store and try signing in and opening links. *Only here do you see the app as users will, with Google's signature.*

**To users, and back to work**

8. **5 %.** The same file is promoted to production for one user in twenty. The others keep version 41100003.
9. **The alarm.** The watchdog finds that 2.41 % of about 1,800 users (Google rounds the count) had a crash in the last hour it has figures for. The limit is 1 %. It reads the production track, changes the state of *only* release 41200001 to `halted`, and writes the track back. *An update replaces the whole list of releases in the track. So the script sends 41100003 back as well, unchanged, because 95 % of users depend on it.*
10. **The cause.** The crash says `c.e.s.k.a(SourceFile:47)`. With `mapping.txt` this becomes `CouponValidator.parseExpiryDate(CouponValidator.kt:47)`. Old coupons have no expiry date, and the code did not expect that. It took three minutes to find.
11. **The repair.** The correction goes to `main` and to the release branch, with a test that uses an old coupon. Tag `v4.12.1` gives number 41201001. That is more than 41200001, so the affected phones accept it, and less than 41300001, the first number of 4.13. It goes to the testers, then to 5 %, 25 % and everybody.

What did the brakes save? One user in twenty had the bad version for some hours. Without the rollout it would have been everybody. The team can still do better: the coupon button could have been behind a **feature flag**, a switch that the server controls. Then it could have been turned off in seconds, while 4.12.1 was waiting for Google's review.

---

## Jenkins for Enterprise Android — Controller/Agent Architecture, Declarative `Jenkinsfile` & Shared Libraries

### 1 · In one line
Jenkins is a build server that you run yourself. It can do anything, and everything it does, including cleaning up and staying secure, is your work.

### 2 · The problem it solves
Why would anybody run their own server when GitHub offers one? There are four good reasons, and you will meet them in banks, car makers and telephone companies. The code may not leave the company's network. The tests need hardware that only you have, such as a car's display or a payment terminal on a USB cable. You already own fast machines. Or you build so much that renting costs more.

Then you meet problems that GitHub's throwaway machines do not have. Imagine two builds on one Jenkins machine. The first finishes and leaves an APK, a running Gradle process and an emulator behind. The second starts in the same folder, finds the old APK and publishes it.

Jenkins has two roles, and most rules follow from the difference. The **controller** is the server with the website. It stores the passwords and decides who works on what. **Agents** are the machines that build.

| A setup that looks reasonable | What goes wrong |
|---|---|
| Building on the controller | A big build takes its memory, and the website stops for everybody. Any PR's build file can read the files with which Jenkins encrypts its passwords (`secrets/master.key`) |
| Four builds at once on one machine, default settings | Eight Gradle and Kotlin processes use all the memory. All use `adb` on the same port, 5037, and one job disconnects another's emulator. The disk fills up in weeks |
| `sh "./gradlew ... -PkeyPass=${KEY_PASS}"` with double quotes | The password becomes part of the command: Jenkins writes it to disk, and every program on the machine can see it |
| A 300-line `Jenkinsfile` copied into 25 repositories | One correction needs 25 pull requests, and half of them are never made |

### 3 · 💻 Example
Step 10 of the opening showed a pipeline for one project. This is what a company with many Android projects builds. First the mistakes, in one file:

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

Next, a setting that keeps the disk from filling up. Each place for a job has its own Gradle folder, and this file goes in every one of them:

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

Then the pipeline itself, once, in a repository of its own. Jenkins calls that a **shared library**. It needs the plugins *Pipeline*, *Credentials Binding*, *Workspace Cleanup*, *JUnit*, *Warnings*, *Timestamper* and *AnsiColor*.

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
                    // ✅ Evaluate tag condition BEFORE claiming a release machine & git checkout!
                    beforeAgent true
                }
                // Machines that no pull request can use, thrown away after the job.
                agent { label 'android-release-only' }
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
                            ./gradlew "${APP_MODULE}:bundleRelease" --stacktrace
                            test -s app/build/outputs/bundle/release/app-release.aab
                            test -s app/build/outputs/mapping/release/mapping.txt
                        '''
                        // Keep the files first, then upload exactly that bundle.
                        archiveArtifacts artifacts: 'app/build/outputs/bundle/release/app-release.aab, app/build/outputs/mapping/release/mapping.txt'
                        sh '''
                            export GRADLE_USER_HOME="/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}"
                            ./gradlew "${APP_MODULE}:publishReleaseBundle" --track internal \
                                --artifact-dir app/build/outputs/bundle/release --stacktrace
                        '''
                    }
                }
                post {
                    always {
                        cleanWs(deleteDirs: true)
                    }
                }
            }
        }
    }
}
```

Each project then needs only this:

```groovy
// 🟢 Repo-level Declarative Jenkinsfile
@Library('mobile-jenkins-lib@v2.4.0') _

androidPipeline(
    appModule: ':app',
    timeoutMinutes: 40
)
```

**What runs where, with this setup:**

1. The controller reads the pipeline. `agent none` means that no machine is reserved while it decides. Two test shards of PR 88 get places 0 and 1 on the shared machine `kvm-node-03`.
2. Place 0 uses its own Gradle folder (`gradle-slot-0`) and `adb` port 5037, place 1 `gradle-slot-1` and 5038. So they do not disturb each other by accident.
3. The release job for tag `v4.12.0` does *not* run there. It goes to a machine with the label `android-release-only`, on which pull requests are never built, and receives its keys there.
4. Each stage cleans up after itself, whether it passed or failed: test results are published, `withCredentials` deletes the temporary keys, and `cleanWs()` empties the workspace. The release stage archives the bundle and `mapping.txt` before it uploads.

**Separate places on one machine prevent accidents, not attacks.** Two jobs on a shared agent usually run as the same user of the operating system. Code from a pull request can then read the other's files and the environment of its processes. [Jenkins' documentation](https://www.jenkins.io/doc/pipeline/steps/credentials-binding/) warns about exactly this. So give releases a machine and a user of their own, store the credentials in a Jenkins folder that only trusted jobs can use, and let only certain people create `v*` tags.

### 4 · Why it was designed this way
- **Two places where things run.** Jenkins splits **pipeline orchestration** (Continuation-Passing Style `CPS` Groovy bytecode executing inside the Controller JVM) from **OS process execution** (shell/JVM/ADB steps serialized over remoting channels to Inbound WebSocket or SSH Agents). Unlike GitHub-hosted VMs that vanish after every run, bare-metal Jenkins agents **persist OS processes, TCP ports, `/tmp`, and `~/.gradle` state** across unrelated jobs unless explicitly isolated.
- **What must be separate on a shared machine.** Every executor slot (a place for one job) `E` (`0..K-1`) on a shared host must hold **disjoint mutable namespaces**: disjoint workspace (`WORKSPACE`), disjoint ADB server port (`ANDROID_ADB_SERVER_PORT = 5037 + E`) paired with container network-namespace isolation (and zero `adb kill-server` calls), bounded daemon lifetime plus per-slot `$GRADLE_USER_HOME/init.d/` cache retention, and mandatory post-build workspace scrubbing (`cleanWs()`).
- **How passwords may travel.** Secrets bound via `withCredentials` must cross from Jenkins into `./gradlew` **solely via OS environment variables referenced inside single-quoted Groovy strings (`'''...'''`)**, never via Groovy GString (`"""${SECRET}"""`) interpolation or CLI `-P` arguments.

### 5 · 🏗️ How it works internally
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
1. **Zombie Gradle & Kotlin Daemons exhausting 64 GB RAM:** When different branches use slightly different JDK toolchains, Gradle wrapper versions, or `-Xmx` flags, a stateful agent spawns a *new* Gradle + Kotlin daemon pair per combination and keeps idle daemons alive for **3 hours** by default. Fix: Pass `-Dorg.gradle.daemon.idletimeout=600000` (10 min idle reaper) via agent-level `GRADLE_OPTS`, cap concurrent executors to `RAM / 16 GB`, and run `./gradlew --stop` if a build aborts abnormally.
2. **Per-Slot `$GRADLE_USER_HOME/caches` Disk-Full Outages:** Every AGP/dependency bump leaves orphaned jars and transforms in the Gradle cache. Because each executor overrides `GRADLE_USER_HOME` (`/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}`), Gradle ignores the OS user's `~/.gradle/init.d/`. Fix: Provision `cache-retention.init.gradle.kts` inside **each slot's `$GRADLE_USER_HOME/init.d/`** setting Gradle 8+'s built-in retention policy (`beforeSettings { caches { cleanup = Cleanup.ALWAYS ... } }`), paired with a nightly systemd timer pruning stale emulator temp images.
3. **Workspace Cross-Contamination:** Generated protobuf/KSP files or a stale `release.apk` left in an uncleaned workspace can get picked up by `archiveArtifacts '**/*.apk'` on the next build. Fix: Run `cleanWs(deleteDirs: true, disableDeferredWipeout: false)` in `post { always { ... } }` (which moves the workspace aside asynchronously for instant slot reuse and deletes it in the background).
4. **ADB Server & Emulator Console Port Collisions (`TCP 5037` & `5554–5585`):** By default, every `adb` client connects to `127.0.0.1:5037`. Exporting `ANDROID_ADB_SERVER_PORT = "${5037 + (env.EXECUTOR_NUMBER as int)}"` isolates each executor's `adb` server control socket, **but** separate `adb` servers sharing one host network namespace still scan local emulator console ports (`5554–5585`). For true multi-emulator isolation on one bare-metal KVM box, run each executor inside its own **container network namespace** (Docker/Podman container with `--device /dev/kvm` and private `lo`/eth0), and **never run `adb kill-server`** on shared GMD hosts—let AGP manage GMD device lifecycles directly.
5. **Stale `.lock` Files after Aborted Jobs:** If an engineer clicks the red `X` twice in Jenkins (sending hard `SIGKILL` to a build), `GRADLE_USER_HOME` can retain orphaned `.lock` files or corrupted journal state if shared unsafely across older Gradle versions. Fix: Use `timeout(time: 40, unit: 'MINUTES')` for graceful `SIGTERM` first, isolate mutable `GRADLE_USER_HOME` per executor slot (`/var/jenkins-cache/gradle-slot-${EXECUTOR_NUMBER}`), and rely on the **remote HTTP build cache** to share outputs cleanly across all slots.

**3. The Groovy `"""` vs `'''` Secret-Masking Trap.**
Look closely at the difference between two one-character changes in a `Jenkinsfile`:
- **🔴 Broken (`"""` double quotes):** `sh """ ./gradlew bundleRelease -PstorePass=${STORE_PASS} """` — Groovy evaluates `${STORE_PASS}` *inside the Controller JVM* before handing the literal string `"./gradlew bundleRelease -PstorePass=MyProdSecret99"` to the `sh` step. Jenkins logs a security warning because CPS checkpoints that literal string to disk, and any process on the Linux agent running `ps -ef` sees `-PstorePass=MyProdSecret99` in clear text.
- **🟢 Safe (`'''` single quotes):** `sh ''' ./gradlew :app:bundleRelease '''` — Groovy passes the literal un-interpolated script to `/bin/sh`. Jenkins injects `STORE_PASS` directly into the child process's `envp` memory table, masks its value in console output streams, and Gradle reads `providers.environmentVariable("STORE_PASS")` directly from memory without touching `/proc/<pid>/cmdline`.

### 6 · ⚠️ Caveats & gotchas
- **Always pair stage-level `when { buildingTag() }` with `beforeAgent true`—and enable *Discover tags* in Multibranch jobs.** Without `beforeAgent true`, Jenkins allocates a `linux-kvm-android` executor and runs a full Git checkout on every PR build just to skip the release stage; furthermore, Jenkins **Multibranch Pipeline** jobs ignore Git tag pushes completely unless you add the **Discover tags** (`TagDiscoveryTrait`) behavior in the branch source configuration.
- **Never omit per-branch `agent` blocks inside `parallel` stages.** If you declare a single `agent { label 'linux-kvm-android' }` at the top of `pipeline` and omit `agent` inside `parallel` branches, all three parallel branches execute `git` and `./gradlew` concurrently inside **the exact same `WORKSPACE` directory**, corrupting `build/` outputs. Declaring `agent none` at pipeline root and `agent { label ... }` per parallel stage allocates an independent executor workspace for every branch.
- **Pin Shared Library versions (`@Library('mobile-jenkins-lib@v2.4.0')`), or test library PRs before merging to `main`:** If 20 repos bind to `@Library('mobile-jenkins-lib@main')`, a syntax typo in `androidPipeline.groovy` breaks **all 20 Android teams** instantaneously.
- **In-process Script Approval (`ScriptSecurityException`):** Jenkins sandboxes Groovy methods inside `Jenkinsfile`s to prevent arbitrary `Runtime.exec` on the Controller. Keep complex parsing inside shell scripts (`python3` / `./gradlew` tasks on the Agent) rather than clever Groovy reflection that requires administrator whitelist approvals.
- **Inbound JNLP/WebSocket agents beat SSH agents inside dynamic cloud VPCs:** With inbound WebSocket mode (`-webSocket`), agents initiate outbound TLS (`443`) to the Controller—requiring zero inbound firewall ports opened into build subnets.

### 7 · 🧠 Misconceptions
| Common belief | What is actually true |
|---|---|
| *"Jenkins masks secrets automatically, so `sh \"./gradlew -Ppass=${PASS}\"` is safe"* | Console output shows `****`, **but** Groovy string interpolation happens *before* the shell step executes—leaking the secret into Controller `build.xml` metadata and the Linux `/proc/<pid>/cmdline` process table. Always use `'''` + env vars. |
| *"Running `clean` (`./gradlew clean assembleDebug`) fixes dirty Jenkins workspaces"* | `./gradlew clean` only deletes registered `build/` folders; untracked files generated at project root or renamed subprojects survive. Only `git clean -fdx` / `cleanWs()` restores git parity. |
| *"Jenkins Shared Libraries replace Gradle Convention Plugins"* | Never put Gradle build logic inside Groovy `Jenkinsfile` helpers—developers cannot run `androidPipeline.groovy` locally on their laptops. Keep build logic in **`build-logic` convention plugins** so `./gradlew check` behaves identically locally and on Jenkins; keep Jenkins Shared Libraries thin (credentials, agent routing, reporting). |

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
Use the build service that comes with your code host until money, network rules or special hardware give you a reason to run your own.

### 2 · The problem it solves
Somebody says: "We pay GitHub 300 dollars a month for builds. A server under my desk would do it for nothing." The server is indeed cheap. But somebody must update it, repair it on Monday morning, replace its full disk, and close its security holes. If that takes a few hours a week of an engineer's time, it costs many times what was saved.

At another company the opposite is true. It has 150 developers, whose builds cost thousands a month and spend a minute of each run fetching files.

And for a third, the question is not money at all: its tests need a car.

| A decision | What it cost |
|---|---|
| Running Jenkins for eight developers "to save fees" | About 15 % of an engineer's week. At a full cost of $200,000 a year that is $30,000, to save about $3,600 |
| Staying with standard runners at 150 developers | Slow builds, because each fetches gigabytes over the network, and a growing bill |
| Choosing a cloud-only service in a bank or a car company | Six months later the security department forbids access to the internal servers |

### 3 · 💻 Example
**Work it out for your own team.** The example assumes 22 working days a month, 0.8 pull requests per developer and day, 2.5 pushes for each, and 18 minutes of machine time per push, counting all jobs. Runs on `main` and in the merge queue add about 30 %.

```text
minutes per month = developers × 0.8 × 2.5 × 22 × minutes per push × 1.3

  6 developers:    6 × 0.8 × 2.5 × 22 × 18 × 1.3  ≈   6,200
 25 developers:   25 × 0.8 × 2.5 × 22 × 18 × 1.3  ≈  25,700
120 developers:  120 × 0.8 × 2.5 × 22 × 35 × 1.3  ≈ 240,000   (a bigger project: 35 minutes per push)
```

GitHub's prices per minute for Linux on 27 December 2026 were $0.006 for the standard 2-core runner in a private repository, $0.012 for 4 cores and $0.022 for 8 ([price list](https://docs.github.com/en/billing/reference/actions-runner-pricing)). Standard runners are free for public repositories, and each plan includes some usage. For your own machines, count a quarter of an engineer at $180,000 a year, which is $3,750 a month, and the hardware, say $1,200 for the largest team.

| Team | Rented, 4 to 8 cores | Your own | What follows |
|---|---|---|---|
| **6 developers** | $74 to $136 a month ($37 on 2 cores) | about $4,000, almost all of it time | Rent. Consider **Bitrise** if you also build for iOS and nobody wants to look after builds |
| **25 developers** | $310 to $570 | about $4,300 | Rent, and add a shared Gradle cache, which can halve the minutes |
| **120 developers** | $2,900 to $5,300 | about $4,950 | Close. Money does not decide it. Your own machines (GitHub with **ARC**) are worth it if a cache on the same network and faster disks save people's time |
| **300 developers and a hardware laboratory in a closed network** | Not possible | A team for this already exists | **Jenkins**, or GitHub Enterprise with your own runners |

The minutes are an illustration. The prices will change. Put in your own numbers before you argue with anybody.

```yaml
# 🟢 Hybrid Pattern: Targeting an Ephemeral Self-Hosted Bare-Metal ARC Runner Pool in GitHub Actions
jobs:
  verify-fast-nvme:
    # Routes to Actions Runner Controller (ARC) RunnerScaleSet inside your AWS/GCP/Bare-Metal VPC;
    # every pod runs '--ephemeral' (destroys itself after 1 job) with LAN access to Remote Gradle Cache!
    runs-on: android-kvm-arc-8core
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v7
      - uses: gradle/actions/setup-gradle@v6
        with:
          # Disabled GitHub 10 GB WAN cache because LAN HTTP Gradle Cache is 10 Gbps local!
          cache-disabled: true
      - run: ./gradlew check :app:assembleRelease --console=plain --stacktrace
```

### 4 · Why it was designed this way
The cost of building has three parts, and people usually count only the first:

**machine minutes × price + hours spent on looking after it × what an hour costs + time people wait × what their time costs**

It also helps to separate two things. The **control plane** is the website, the rules, the list of jobs and the keys. The **data plane** is the machines that do the work. You can keep GitHub for the first and use machines of your own for the second. A tool called **Actions Runner Controller (ARC)** starts such runners on your own cluster, one for each job, and removes them afterwards. So "GitHub or our own machines" is not the choice it seems to be.

### 5 · 🏗️ How it works internally
```mermaid
flowchart TD
    Question["What is your binding organizational constraint?"] --> AirGap{"Air-gapped VPC or Custom USB Hardware Racks?"}
    AirGap -->|"Yes"| SelfCtrl["Jenkins or Self-Managed GitLab + Bare-Metal/Rack Agents"]
    AirGap -->|"No (Cloud Control Plane OK)"| TeamSize{"Monthly Android CI Minutes?"}
    TeamSize -->|"< 40,000 min/mo (up to ~20 devs at 35 min per push)"| Hosted["GitHub Hosted Runners or Bitrise Managed Mobile PaaS"]
    TeamSize -->|"40,000 - 150,000 min/mo"| Larger["GitHub Larger Runners + Remote HTTP Gradle Cache"]
    TeamSize -->|"> 150,000 min/mo (~75+ devs at 35 min per push)"| HybridARC["GitHub Control Plane + Self-Hosted Ephemeral K8s Runners (ARC)"]
```

**The options side by side:**

| Dimension | GitHub Actions (Hosted / Larger) | GitHub Actions + Self-Hosted ARC | Jenkins (Self-Hosted Controller + Agents) | Bitrise (Mobile PaaS) | GitLab CI (SaaS / Self-Managed) |
|---|---|---|---|---|---|
| **Initial Setup Cost** | 🟢 **Hours** (native to GitHub PRs & Merge Queue) | 🟠 **1–2 Weeks** (K8s cluster + ARC + image pipeline) | 🔴 **2–4 Weeks** (Controller HA, SSO, plugins, agent fleet) | 🟢 **1–2 Hours** (turnkey Android/iOS steps & UI) | 🟢 **Hours** (SaaS) / 🟠 **1–2 Weeks** (Self-managed) |
| **Linux KVM Emulator Speed** | 🟢 Good (`ubuntu-latest`: 4-core/16 GB public, 2-core/8 GB private; fast on 4/8/16-core Larger) | 🟢 Fastest, on your own KVM machines | 🟢 Fastest, on your own machines with fast disks | 🟢 Tuned mobile Linux KVM & Apple Silicon M-series stacks | 🟢 Good when hosted, fastest on your own machines |
| **Gradle Cache Throughput** | 🟠 Action cache of 10 GB, more for a fee (pair with external HTTP cache) | 🟢 In-cluster NVMe remote HTTP cache (`< 5 ms` RTT) | 🟢 Local LAN HTTP cache + warm slot caches | 🟢 Built-in managed Bitrise Remote Build Cache add-on | 🟠 S3/GCS runner cache (pair with HTTP Gradle cache) |
| **Secrets & OIDC Security** | 🟢 Built in: OIDC and protected environments | 🟢 Native OIDC (must enforce **ephemeral** `--ephemeral` pods) | 🟠 Manual Vault/Credentials Binding; Groovy CPS pitfalls | 🟢 Managed Keystore/Service-Account vault; OIDC support | 🟢 Native OIDC `id_tokens` + Protected Variables |
| **Physical USB Device Racks** | ❌ Hosted: No | 🟢 Yes (attach runner agent to lab host) | 🟢 **Industry standard** (`label 'usb-pos-rack'`) | ❌ Cloud-only (integrates with FTL / BrowserStack) | 🟢 Yes via tagged self-hosted `gitlab-runner` |
| **Ops Maintenance Burden** | 🟢 **Near Zero** | 🟠 Medium (runner AMI/container & K8s node patching) | 🔴 **High** (Controller JVM, plugin upgrades, security advisories) | 🟢 **Near Zero** (mobile toolchains pre-maintained) | 🟢 Low (SaaS) / 🟠 Medium (Self-managed) |

### 6 · ⚠️ Caveats & gotchas
- **Do not attach self-hosted runners to a public repository.** Any anonymous attacker can open a fork PR modifying `.github/workflows/ci.yml` to run a crypto-miner, steal cloud instance metadata (`169.254.169.254`), or persist a backdoor on a non-ephemeral self-hosted runner. GitHub explicitly warns against public-repo self-hosted runners unless isolated in strict single-use VM sandboxes gated by maintainer approval.
- **Bitrise credit math with high concurrency:** Bitrise pre-installs Android SDKs, NDKs, Ruby, and Fastlane cleanly, saving days of setup for small mobile teams—but you pay in credits, and a bigger machine uses them faster. Enable Bitrise's Gradle Remote Build Cache before upgrading machine tiers.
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
# 1. See what an organisation used and paid (needs an administrator):
gh api "/organizations/<org>/settings/billing/usage"

# 2. Measure actual queue-wait latency vs execution duration on recent CI runs:
gh run list --limit 30 --json name,createdAt,startedAt,updatedAt
```

### 11 · 📚 References
- GitHub Docs: Actions Runner Controller (ARC) for Kubernetes — <https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners-with-actions-runner-controller/about-actions-runner-controller>
- GitHub Docs: Security Hardening for Self-Hosted Runners — <https://docs.github.com/en/actions/hosting-your-own-runners/managing-self-hosted-runners/about-self-hosted-runners#self-hosted-runner-security>
- Bitrise Android DevOps & Remote Build Cache Documentation — <https://docs.bitrise.io/en/bitrise-build-cache/build-cache-for-gradle/configuring-the-build-cache-for-gradle-in-the-bitrise-ci-environment>
- GitLab CI/CD Runner Architecture & Autoscaling — <https://docs.gitlab.com/runner/>

---

## Exercises

**1.** This workflow should run the tests for every pull request. It has five faults, some in how it works and some in its safety. Find them.

```yaml
name: CI
on: [push, pull_request]
jobs:
  test:
    runs-on: macos-latest
    steps:
      - run: ./gradlew testDebugUnitTest
      - run: echo "${{ secrets.UPLOAD_KEYSTORE_BASE64 }}" | base64 -d > app/upload.jks
      - uses: actions/upload-artifact@v7
        with:
          name: everything
          path: app/
```

<details>
<summary>Answer</summary>

1. The repository is never copied to the runner (`actions/checkout`), so there is no `gradlew`.
2. `on: [push, pull_request]` runs everything twice for a PR from your own repository, once for each event. Use `pull_request` and `push` for `main` only.
3. macOS costs about ten times as much as Linux and gives nothing for this job.
4. The upload key is used in a job that runs unreviewed code, and written into the project folder. A test job needs no key.
5. The whole `app/` folder is uploaded, key included, and everybody who may read the repository can download it. Upload only the reports, and only after a failure.

A time limit, `permissions` and `concurrency` are also missing.

</details>

**2.** A runner has 16 GB. Gradle may use 4 GB of heap, Kotlin 3 GB, and there are two test processes with 1.5 GB each. Add 0.8 GB for what Gradle needs besides its heap and 0.5 GB for Kotlin. Do they fit under the 85 % rule? Somebody wants to add an emulator with 2 GB to the same job. And what would you do on a runner with 8 GB?

<details>
<summary>Answer</summary>

4 + 0.8 + 3 + 0.5 + 2 × 1.5 = 11.3 GB, and 85 % of 16 is 13.6, so they fit. With the emulator it is 13.3 GB, which is still below the limit, but only just, and the test processes need more than their heap too. Run the emulator after the compilation has finished, or in its own job. With 8 GB the limit is 6.8 GB, so all of them must be smaller, for example 2.5 GB for Gradle, 2 GB for Kotlin and one test process with 1 GB. With the extra 1.3 GB that makes 6.8. The emulator needs a job of its own.

</details>

**3.** `versionCode` is calculated as major × 10,000,000 + minor × 100,000 + patch × 1,000 + build. What are the numbers for the first builds of 4.12.0, 4.12.1 and 4.13.0? Users in the beta test have 4.13.0. You must now repair 4.12 in production. Do the beta testers get the repair?

<details>
<summary>Answer</summary>

41,200,001, then 41,201,001, then 41,300,001. The repair for production is 4.12.1. It is higher than 4.12.0, so everybody in production can install it, and lower than 4.13.0, so beta testers do not. That is right for the app, since 4.13 is newer, but the mistake is probably in 4.13 as well. Put the correction there too and give the testers build 2, 41,300,002. With a simple counter, the repair would have received the highest number of all, and testers would have been moved from 4.13 to 4.12.1.

</details>

**4.** Your version is at 1 %, and the console shows a crash rate of 2.5 %. The average for your app is 0.4 %. 40 people have used the new version so far. Do you halt?

<details>
<summary>Answer</summary>

2.5 % of 40 is one person. One crash says almost nothing: with a true rate of 0.4 %, you would see at least one among 40 users in about 15 % of cases (1 − 0.996⁴⁰ ≈ 0.148). Look at the crash itself first. If it is new, happens at the start, or concerns payment, halt at once; halting is cheap and can be undone. If it is an old, known one, wait for more users before you increase the share. This is why an automatic guard needs a minimum number of users, such as 500.

</details>

**5.** A colleague proposes a repository secret, `PLAY_SERVICE_ACCOUNT_JSON`, for publishing, "because nobody can read secrets anyway". Who can use it, and what would you do instead?

<details>
<summary>Answer</summary>

Everybody who can push a branch to the repository. They can add a workflow that starts on `push` and sends the secret somewhere, in a notation that the log filter does not recognise. The key works until somebody deletes it, from any computer in the world. Use OIDC, so that there is no password to steal, and let Google accept only this repository and its protected environments. Put what must remain secret, such as the upload key, in an environment that only `v*` tags may use and that a person must approve. Restrict who may create such tags. In Play Console, give the service account only the rights it needs.

</details>

**6.** Rewrite this Jenkins line safely, and name two places where the password can be seen in the present version.

```groovy
sh "./gradlew bundleRelease -PstorePass=${STORE_PASS}"
```

<details>
<summary>Answer</summary>

`sh './gradlew bundleRelease'`, inside `withCredentials([string(credentialsId: '...', variable: 'STORE_PASS')])`, with the build file reading `providers.environmentVariable("STORE_PASS")`. In the present version, Groovy puts the password into the text of the command. So it is in the list of processes on the machine while Gradle runs (`ps`), and in the files in which Jenkins records the steps of a build. The `****` in the console output hides neither. Single quotes alone, with `-PstorePass=$STORE_PASS`, would repair the second but not the first, because the shell would still put it on the command line.

</details>

You can now let a server test each change, keep keys away from code that nobody has read, publish without a permanent password, and stop a release that goes wrong. Next on the route is stage 5, what happens once users have the app: [14 · Performance](14-performance-and-memory.md) and [15 · Crashes and ANRs](15-crash-anr-and-observability.md). The **Next** link below follows the chapter numbers.

---

## Precise definitions

For looking words up after you have met them. Each row separates two things that people often mix up, and the last column says why it matters.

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
| **Upload Key vs Google Play App Signing Key** | The **Upload Key** signs the Android App Bundle (`.aab`) leaving your CI server to prove binary origin to Google Play; the **App Signing Key** lives inside Google's **Key Management Service** and signs the split APKs installed on end-user phones. | If the Upload Key is lost or stolen, a Play Console admin can ask Google for a reset. If you register the Upload Key's SHA-256 instead of the **App Signing Key's SHA-256** in Firebase/Maps/`assetlinks.json`, production auth and deep links fail silently. |
| **OIDC Workload Identity Federation (`WIF`)** | An **OpenID Connect (`OIDC`)** cryptographic handshake where GitHub Actions (or GitLab/K8s) presents a short-lived signed JWT (`id-token: write`) to Google Cloud / AWS, exchanging it for a 1-hour cloud access token. | Replaces static, non-expiring Service Account `.json` keys stored in CI secrets—eliminating the #1 credential leak vector in mobile CI. |
| **Fastlane (`supply`) vs Gradle Play Publisher (`GPP`)** | **Fastlane** is a Ruby automation suite (`supply`, `screengrab`, `match`) wrapping store APIs; **GPP** (`com.github.triplet.play`) is a Gradle plugin wired directly into Android Gradle Plugin (`AGP`) variant tasks. | Fastlane shines when one release engineering team standardizes Android + iOS lanes together; GPP eliminates Ruby/Bundler version drift and consumes OIDC Application Default Credentials (`ADC`) natively when your pipeline is 100% JVM/Android. |
| **Staged Rollout, Halt, Rollback & Crash `SLO`** | **Staged Rollout** serves a release to a slice (`userFraction`, e.g., `0.05`) of Play updaters; **Halt** stops new updates when a **Service Level Objective (`SLO`)** breaches; **Rollback** in mobile means shipping a forward fix. | Android `PackageManager` rejects installing `versionCode 411` over `412` (`INSTALL_FAILED_VERSION_DOWNGRADE`) to protect SQLite/DataStore schemas from time-travel. Once 5% of devices install `412`, only a higher `versionCode` (e.g., `413`) can rescue them. |
| **Merge Queue (Speculative Merge Testing)** | An automated gate (`merge_group` in GitHub) that batches approved PRs onto a temporary speculative branch (`main + PR 1 + PR 2`), runs CI on the combined state, and fast-forwards `main` only if the combined tree passes. | Requiring "branch up to date before merge" without a queue causes an `O(N²)` rebase stampede for busy teams; skipping it allows **semantic merge skew** to turn `main` red even when every PR was green. |

Three ideas run through all of them. The same input gives the same result on any machine. Code that nobody has reviewed never comes near a key or a store that others trust. And a bad release is stopped and then replaced by a newer one, never by an older one.

---

## 🧩 Design patterns in play

Cross-referenced with the companion [Android Design Patterns Guide](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md):

| CI/CD Mechanism | Pattern | Why it qualifies | Participants & release-pipeline wiring |
|---|---|---|---|
| **Tiered CI Workflow (`Wrapper Validation -> Lint/Unit -> ATD Shards -> Merge Queue -> Sign`)** | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) ✅ | Each stage acts as a fail-fast filter positioned in increasing order of compute cost and privilege; a failure short-circuits downstream handlers | Handlers = `wrapper-validation`, `verify-jvm`, `instrumented-atd-shards`, `merge_group` · Request = candidate commit SHA · Short-circuit = `needs:` DAG edge halting emulator & signing stages on upstream red |
| **Jenkins Shared Library (`vars/androidPipeline.groovy`)** | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) ✅ | Fixes the mandatory invariant skeleton (`git clean`, `withCredentials` masking, `junit`/`cleanWs` teardown) while letting individual repos customize bounded parameters | Template = `androidPipeline.call(Map config)` · Invariant steps = checkout scrub, credential binding, post-build cleanup · Hooks = `appModule`, `timeoutMinutes` map parameters supplied by each repo's `Jenkinsfile` |
| **Test Execution & Upload Pluggability (`GMD ATD` vs `Firebase Test Lab`; `Fastlane` vs `GPP`)** | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Interchangeable execution back-ends consume the exact same compiled test APK or signed `.aab` behind a uniform pipeline stage contract | Context = CI Test / Publish stage · Concrete Strategies = `pixel6Api34AtdDebugAndroidTest` (PR speed) vs `gcloud firebase test android run` (nightly OEM breadth); `GPP` vs `Fastlane supply` |
| **Play App Signing (`Upload Key` -> `App Signing Key` held by Google) & Read-Only Remote Cache Proxy** | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) ✅ (Protection Proxy) | Interposes an access-controlled intermediary in front of a high-value asset (the permanent App Signing Key or mutable shared cache store) to enforce caller capabilities | Real Subject = App Signing Key / Cache Storage Bucket · Protection Proxy = Play Ingestion Endpoint / Nginx-Artifactory Cache Node · Access Policy = resettable Upload Key / `GET`-only PR token vs `PUT` `main` token |
| **GitHub Merge Queue (`merge_group`)** | Optimistic Concurrency / Speculative Execution Gate 🟡 (Architectural pattern; see [Patterns Index](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md)) | Speculatively constructs future merged trees `[A, A+B, A+B+C]` in parallel, committing prefix states that validate cleanly and evicting conflicting nodes | Coordinator = GitHub Merge Queue · Speculative branches = `gh-readonly-queue/main/pr-*` · Commit condition = green status checks across combined AST & test graph |
| **Play Vitals Watchdog (`play-vitals-watchdog.sh`)** | Circuit Breaker 🟡 (Resilience pattern; see [Patterns Index](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md)) | Monitors live error rates (`userPerceivedCrashRate`, `userPerceivedAnrRate`) during incremental traffic ramp and trips open (`status = "halted"`) when failure thresholds breach | Closed state = `inProgress` staged rollout ramping `1% -> 100%` · Monitor = Play Developer Reporting API query · Trip action = Publisher Edits API setting `halted` · Recovery = manual inspection + `versionCode + 1` hotfix |

---

## 🎤 Senior-level questions

**1. [Mid] A Gradle build on GitHub Actions fails randomly with `Process completed with exit code 137` and `"Gradle build daemon disappeared unexpectedly"`, yet no `OutOfMemoryError` appears in the logs. What happened, and why did raising `-Xmx` from `6g` to `10g` make it fail *more* often?**
> **A:** `137` is `128 + 9 (SIGKILL)` from the **Linux kernel OOM-killer**, not a Java heap exception. Because each individual JVM (`Gradle Daemon`, `Kotlin Compiler Daemon`, forked `Test` workers, native `AAPT2`) stayed below its own `-Xmx`, no JVM threw `OutOfMemoryError`—instead, their **combined RSS** exceeded the runner VM's 16 GB physical cgroup limit. Raising Gradle's `-Xmx` from `6g` to `10g` delayed Java GC and allowed the Gradle Daemon to hold 4 GB *more* resident RAM while the Kotlin Daemon (`3 GB`) and unit-test forks (`3 GB`) were also running, guaranteeing a faster kernel `SIGKILL`. Fix it by **lowering** `-Xmx` values and `org.gradle.workers.max` / `maxParallelForks` so the sum of all concurrent heaps + ~25% metaspace/native overhead stays under ~85% of runner physical RAM.

**2. [Mid] Why should an Android release pipeline register the fingerprints of the Google Play *App Signing* key, and not only those of the CI *Upload Keystore*, in Firebase, Google Cloud OAuth, and `assetlinks.json`?**
> **A:** With Play App Signing (mandatory for `.aab` publishing), your CI server signs the uploaded `.aab` with the **Upload Key** solely to authenticate the upload to Google Play. Play strips that signature, generates device-specific split APKs, and re-signs them with the permanent **App Signing Key** kept by Google. On end-user phones, Android's `PackageManager` and Play Services inspect that final App Signing certificate. If only the upload key's fingerprints are registered, local signed builds work on developers' desks while 100% of Play Store downloads fail Google Sign-In, Maps, Passkeys, and verified App Links in production. Use the kind of fingerprint each service asks for: SHA-1 for OAuth clients and Maps key restrictions, SHA-256 for App Links and passkeys.

**3. [Mid] Why can't you "roll back" a broken Android production release on Google Play by re-uploading or re-promoting yesterday's stable APK/AAB?**
> **A:** Android's `PackageManager` enforces **strict `versionCode` monotonicity**: a device with `versionCode 41200001` installed refuses any update with `versionCode < 41200001` (`INSTALL_FAILED_VERSION_DOWNGRADE`) to prevent downgrade security exploits and stop older app code from reading forward-migrated Room/SQLite schemas. "Rolling back" on mobile is always a two-step **forward recovery**: (1) **Halt** the staged rollout immediately (via `GET`-modify-`PUT` on `tracks/production` so un-updated devices keep receiving the `completed` `41100003` release), and (2) cut a `git revert` or surgical fix on the release branch and ship `v4.12.1` with a strictly higher **`versionCode` (`41201001`)** to rescue devices already on the broken build.

**4. [Senior] Every PR in your repository passes 100% of unit, lint, and UI checks before merging, yet `main` still breaks twice a week. How does this happen, and how do you eliminate it without forcing 40 developers to manually rebase all day?**
> **A:** That is **semantic merge skew**. Standard `pull_request` workflows test `PR branch + base main` at the time the PR ran. If PR A changes `UserSession.logout()` to require a `LogoutReason` parameter and PR B adds a new call to `UserSession.logout()` with zero arguments, Git sees zero textual line conflicts because they touch different files—both PRs pass CI independently against old `main`, and `main` fails to compile the second both merge. Enabling a **Merge Queue (`merge_group` trigger)** fixes this without manual rebasing: the queue automatically creates speculative temporary branches (`main + PR A`, `main + PR A + PR B`), runs CI on the combined trees in parallel, fast-forwards `main` for prefixes that pass, and evicts only the offending PR if the combined state fails.

**5. [Senior] Why is setting `isPush = System.getenv("BRANCH") == "main"` in `settings.gradle.kts` insufficient to secure a remote HTTP Gradle build cache?**
> **A:** Because untrusted code in a pull request controls both `settings.gradle.kts` and `.github/workflows/ci.yml`. If `CACHE_WRITER_TOKEN` lives as an unprotected repository-level secret, a branch PR can edit `settings.gradle.kts` (or the workflow YAML) to exfiltrate the writer token and `PUT` poisoned `.class`/`.dex` bytes into task cache keys that future `main` or release builds download via `FROM-CACHE`. Enforce two boundaries together: (1) **server-side HTTP role separation** (`GET`/`HEAD`-only reader token vs `PUT` writer token), and (2) **branch-protected GitHub Environment isolation** (`environment: main-cache-writer` restricted to `main`) so GitHub never exposes `CACHE_WRITER_*` secrets to `pull_request` or `merge_group` jobs.

**6. [Senior] Compare `-Pandroid.experimental.androidTest.numManagedDeviceShards=4` with passing `-Pandroid.testInstrumentationRunnerArguments.numShards=4` across a 4-job GitHub Actions `strategy.matrix`. When does the first one backfire?**
> **A:** `numManagedDeviceShards=4` performs **vertical sharding on a single host**: AGP boots **4 separate QEMU emulators simultaneously on the same machine**. On a 32-core / 64 GB bare-metal server, that works well; on a standard GitHub `ubuntu-latest` VM (4 vCPU / 16 GB on public repos, or 2 vCPU / 8 GB on private repos), 4 emulators (~8 vCPUs + ~8 GB RAM demanded alongside Gradle) cause severe CPU steal, input-dispatch ANRs, and flaky Compose/Espresso timeouts. Passing `AndroidJUnitRunner`'s `numShards=4` and `shardIndex=0..3` across a 4-way GitHub Actions `strategy.matrix` performs **horizontal sharding across 4 independent VMs**: each VM boots **1** lightweight `aosp-atd` emulator with zero CPU contention.

**7. [Senior] In a Jenkins Declarative `Jenkinsfile`, why does `withCredentials([string(credentialsId: 'pass', variable: 'PASS')]) { sh "./gradlew bundleRelease -Ppass=${PASS}" }` trigger a security warning even though Jenkins prints `****` in the build log?**
> **A:** Double quotes (`"..."` or `"""..."""`) in Groovy are **GStrings**, evaluated *on the Jenkins Controller* before the shell step runs. That creates three distinct leaks despite console log masking: (1) Jenkins' CPS engine serializes the interpolated string containing the plaintext password to disk inside `$JENKINS_HOME/jobs/.../build.xml`, (2) plugins inspecting step arguments see the raw secret, and (3) passing `-Ppass=...` on the command line exposes the secret in `/proc/<pid>/cmdline` (`ps aux`) to any other executor on a shared Linux agent. Fix all three by using **single quotes** and no `-P` option for the password (`sh ''' ./gradlew :app:bundleRelease '''`) so Jenkins injects `PASS` into the child process's OS environment table and Gradle reads `providers.environmentVariable("PASS")` directly from memory.

**8. [Senior] Your enterprise runs 3 executors per stateful 64 GB bare-metal Jenkins Linux KVM server. Builds intermittently fail with `adb: device offline`, disk-full errors, and `Timeout waiting to lock journal cache`. Walk through your architecture fix.**
> **A:** Shared mutable host globals are colliding across executors:
> 1. **ADB Socket & Emulator Console Collisions:** All 3 executors share default TCP `5037` and scan local emulator ports `5554–5585`; one job running `adb kill-server` disconnects neighbors. Isolate each executor inside its own **container network namespace** (with `/dev/kvm` passed through) or set `ANDROID_ADB_SERVER_PORT = "${5037 + (env.EXECUTOR_NUMBER as int)}"`, and **never run `adb kill-server`** on shared GMD hosts.
> 2. **Lock Contention & Corrupted Journals:** Concurrent executors sharing one `~/.gradle` contend on cache locks and leave stale `.lock` files on hard abort. Give each slot an isolated `GRADLE_USER_HOME = "/var/jenkins-cache/gradle-slot-${env.EXECUTOR_NUMBER}"` and share compiled outputs cleanly through a local LAN **remote HTTP Gradle build cache**.
> 3. **Disk & Daemon Bloat:** Deploy `cache-retention.init.gradle.kts` (`beforeSettings { caches { cleanup = Cleanup.ALWAYS ... } }`) inside **each slot's `$GRADLE_USER_HOME/init.d/`** (since overriding `GRADLE_USER_HOME` ignores `~/.gradle/init.d/`), set `-Dorg.gradle.daemon.idletimeout=600000`, and run `cleanWs(deleteDirs: true)` in `post { always }`.

**9. [Staff] Design an Android release pipeline without a permanent Google key, from Git tag to 100% Google Play rollout with automated blast-radius containment.**
> **A:**
> 1. **Trigger & Isolation:** Trigger only on signed release tags (`v*`) entering a **Protected GitHub Environment** (`play-production-signing`, `concurrency.group: play-publishing`, shared with the rollout job, `cancel-in-progress: false`).
> 2. **Keyless Cloud Auth:** Use **OIDC Workload Identity Federation** (`id-token: write` -> `google-github-actions/auth@v3`) bound by a condition in Google Cloud to that repository and that GitHub environment, with separate conditions for the rollout and watchdog jobs—consumed natively by GPP's `useApplicationDefaultCredentials.set(true)` with zero long-lived Service Account `.json` keys.
> 3. **Ephemeral Signing & Symbol Archival:** Materialize the Base64 Upload Keystore with `umask 077` into `${RUNNER_TEMP}/play-upload.jks` and export `UPLOAD_STORE_FILE` via `$GITHUB_ENV`, run `:app:bundleRelease` with `ndk.debugSymbolLevel = "FULL"`, shred the keystore inside `if: always()`, and check that `.aab` and `mapping.txt` are there, and archive them (with `seeds.txt`) before publishing.
> 4. **Build Once, Promote Binary-Identically:** Upload `versionCode` to Play `internal` track; after smoke verification, promote that **exact `versionCode`** (with `track_promote_release_status: 'inProgress'`) through `1% -> 5% -> 20% -> 50% -> 100%`.
> 5. **Automated Circuit Breaker:** Schedule a 30-minute OIDC watchdog querying `HOURLY` Play Developer Reporting API figures (the newest hour of `crashRateMetricSet` and `anrRateMetricSet`, each with its own user count; too little data means "unknown") + real-time Crashlytics webhooks; if `distinctUsers >= 500` and crash rate `>= 1.00%` or ANR `>= 0.40%`, `GET` `tracks/production`, transition *only* the staged release to `"halted"` (preserving the `"completed"` fallback release), `PUT` and `:commit`, toggle any remote feature-flag kill switch, and ship a forward hotfix (`versionCode > halted`).

**10. [Staff] Your VP of Engineering asks whether your 110-person Android organization should migrate from GitHub Actions to Jenkins to cut a $9,000/month Actions runner bill and speed up 25-minute PR builds. How do you evaluate and respond?**
> **A:** Separate **build-work elimination** from **compute-plane hosting**, and separate **compute plane** from **control plane**:
> 1. First audit the build scan: if the remote HTTP Gradle build cache or `@PathSensitive(RELATIVE)` is misconfigured, fixing that removes work without touching infrastructure; measure how much on a week of runs.
> 2. Second, model Total Cost of Ownership: standing up and maintaining HA Jenkins + SSO + plugin CVE patching across 110 devs easily consumes `0.5–1.0 FTE` Platform Engineer (`~$90k–$180k/year` = `$7.5k–$15k/month`), wiping out the $9k SaaS savings while losing GitHub's native Merge Queue and OIDC UX.
> 3. Unless we have an air-gapped VPC or physical USB hardware racks requiring Jenkins, propose the **hybrid architecture**: keep GitHub Actions as the control plane and deploy **Actions Runner Controller (ARC)** `--ephemeral` pods on 4–6 bare-metal KVM nodes co-located on a 10 Gbps LAN with our HTTP Gradle cache—with fast disks and a cache on the same network, and far less upkeep than Jenkins. Calculate the saving from your own minutes first.

**11. [Staff] Why must `concurrency.cancel-in-progress` be `true` on `pull_request` workflows, `false` on `merge_group` and `main` push workflows, and `false` on `release` workflows?**
> **A:** Because workflow runs divide into **pure read-only queries** versus **shared-state mutations**:
> - A `pull_request` run is a pure read-only check of the branch's latest `HEAD`; when commit `N+1` arrives, commit `N`'s result is obsolete, so `cancel-in-progress: true` reclaims 4–5 VMs immediately.
> - A `main` push workflow writes to the shared remote HTTP Gradle cache (`PUT`) and submits Dependabot dependency snapshots; cancelling commit `M` when `M+1` merges leaves half-populated cache layers and gaps in commit bisectability.
> - A `merge_group` workflow validates a specific ordered prefix in the queue; cancelling it disrupts queue batch progression.
> - A `release` workflow executes non-idempotent external side effects (uploading bundles, committing Play Publisher `Edit` transactions, publishing GitHub releases); killing it mid-flight risks half-promoted tracks or unarchived `mapping.txt` symbols. By default GitHub still replaces a *waiting* run when a third arrives in the same group. So give the release group `queue: max` as well: with one group per app, uploads never overlap, and none is lost. With one group per tag, two may collide at Google.

**12. [Staff] How do you design a `versionCode` scheme when your team simultaneously ships weekly `main` betas (`4.13.0-beta02`) on Play's Open Testing track while maintaining emergency hotfixes (`4.12.1`, `4.12.2`) on the Production track?**
> **A:** A naive auto-incrementing CI build counter (`BUILD_NUMBER = 1001, 1002, ...`) breaks here: if `4.13.0-beta01` ships as `1005` on Open Testing and you then build hotfix `4.12.1` on CI run `1006` for Production, Play sees `4.12.1 (1006) > 4.13.0-beta01 (1005)` and **downgrades Open Testing users' features from `4.13` back to `4.12.1`** (potentially crashing if `4.13` migrated local Room schemas). Using **positional semantic slot arithmetic** (`major * 10_000_000 + minor * 100_000 + patch * 1_000 + buildOffset`) preserves partial order across release trains: Production `4.12.0` is `41,200,001`, Production hotfix `4.12.1` is `41,201,001` (upgrading all `4.12.0` production devices cleanly), while Open Testing `4.13.0-beta01` sits higher at `41,300,001` so beta testers stay cleanly on the `4.13` train until `4.13.0` graduates.

---

## ✅ Best practices checklist

- 🔴 **Check `gradle-wrapper.jar`** before Gradle starts. `gradle/actions/setup-gradle` does it by default; elsewhere use `gradle/actions/wrapper-validation` or compare the SHA-256.
- 🔴 **Pass secrets to scripts through `env:`**, never by writing `${{ secrets.X }}` inside the script, and name actions by commit in jobs that hold keys.
- 🔴 **Budget total JVM + native memory inside `cgroup` limits** (`Gradle + Kotlin + Test forks + ~25% native/metaspace <= 85% physical RAM`—remembering that a standard `ubuntu-latest` has 16 GB for public repositories and 8 GB for private ones) so the Linux OOM-killer (`exit code 137`) never snipes builds silently.
- 🔴 **Isolate remote HTTP Gradle cache writer secrets behind a branch-protected `main` Environment** (`environment: main-cache-writer`) and grant `permissions: contents: write` only on `main` dependency-submission jobs (`gradle/actions/dependency-submission@v6`), keeping PR/`merge_group` jobs at `contents: read` with `GET`-only reader tokens.
- 🔴 **Normalize every custom task file input** with `@PathSensitive(PathSensitivity.RELATIVE)` or `@Classpath`, sort directory listings deterministically, and enforce `* text=auto eol=lf` in `.gitattributes`.
- 🔴 **Never cache `<module>/build/` across CI runs**; cache only supported `~/.gradle` immutable caches (via `gradle/actions/setup-gradle`) and the remote HTTP build cache.
- 🟠 **Combine CPU/JVM verification tasks into a single `./gradlew` invocation** (`spotlessCheck detektDebug lintRelease testDebugUnitTest :app:assembleRelease`) to share one warm daemon and task graph.
- 🔴 **Guard `signingConfigs.create("release")` with `providers.environmentVariable("UPLOAD_STORE_FILE").isPresent`** so secretless PR builds still run R8 release shrinking (`:app:assembleRelease` / `:app:minifyReleaseWithR8`) cleanly on every PR.
- 🔴 **Enable GitHub Merge Queue (`merge_group` trigger)** on busy repositories so semantic merge skew cannot break `main` when two individually green PRs collide logically.
- 🔴 **Set `cancel-in-progress: true` ONLY on read-only `pull_request` runs**; set `cancel-in-progress: false` on `merge_group`, `main` cache writers, and one shared group for everything that publishes to Google Play.
- 🟠 **Use `aosp-atd` headless system images with `/dev/kvm` for functional UI tests** (and standard `aosp` or physical hardware for Baseline Profiles), sharding `AndroidJUnitRunner` (`numShards` / `shardIndex`) across **1 emulator per 4-vCPU runner VM** rather than `numManagedDeviceShards` on small VMs.
- 🔴 **On Jenkins, set Controller (`Built-In Node`) executors to `0`**, pair stage `when { buildingTag() }` with `beforeAgent true` (+ Multibranch *Discover tags*), isolate `GRADLE_USER_HOME` (with per-slot `init.d/cache-retention.init.gradle.kts`) and ADB/container network namespaces (never `adb kill-server`), and run `cleanWs()` in `post { always }`.
- 🔴 **Never interpolate Jenkins secrets inside double-quoted Groovy strings (`"""${SECRET}"""`)** or `-P` CLI flags; use single-quoted `sh '''...'''` blocks and read OS environment variables via `providers.environmentVariable(...)`.
- 🟠 **Keep build logic inside Gradle `build-logic` convention plugins** so `./gradlew` behaves identically on laptops and CI; keep Jenkins Shared Libraries (`vars/`) and YAML workflows thin.
- 🔴 **Replace static Google Cloud Service Account `.json` keys with OIDC Workload Identity Federation** (`id-token: write`; GPP reads the result with `useApplicationDefaultCredentials.set(true)`, Fastlane through `json_key_file`).
- 🔴 **Materialize Upload Keystores into `${RUNNER_TEMP}` via `$GITHUB_ENV` with `0600` permissions** (never in `${{ runner.temp }}` job `env:` or inside the git checkout) and shred/delete them inside an `if: always()` step.
- 🔴 **Enrol in Play App Signing and register the fingerprints of every *App Signing Key*** that Play Console lists, not just the Upload Key: SHA-1 for Google Cloud OAuth and Maps, SHA-256 for passkeys and `assetlinks.json`, both in Firebase where it asks.
- 🔴 **Use positional semantic `versionCode` slot math** (`major * 10_000_000 + minor * 100_000 + patch * 1_000 + offset`, `< 2.1B`) so hotfixes (`4.12.1` = `41201001`) and beta tracks (`4.13.0-beta` = `41300001`) never collide or invert ordering.
- 🔴 **Build once and promote binary-identically** (`internal -> staged production 1% -> 5% -> 20% -> 50% -> 100%`, setting `track_promote_release_status: 'inProgress'` in Fastlane `supply`) without recompiling `:app:bundleRelease` between tracks.
- 🔴 **Set `ndk.debugSymbolLevel = "FULL"`, check that `.aab` and `mapping.txt` exist, and archive both before publishing** on every single release tag so Java/Kotlin and C++/NDK production stack traces always symbolicate.
- 🔴 **Automate a Play Vitals Watchdog (newest hour, enough users, internal SLO `< 1.00%` crash & `< 0.40%` ANR, safely below Play's limits of `1.09%` / `0.47%`) + Remote Feature Flags** that `GET`-modifies-`PUT`s `tracks/production` (preserving the `completed` fallback release) to auto-halt bad rollouts and recover via a forward `versionCode` hotfix.

---

**Previous:** [← 26 · Cheatsheet & Interview Bank](26-cheatsheet-and-interview.md) · **Index:** [README](README.md) · **Next:** [28 · Media Playback, ExoPlayer & MediaPlayer →](28-media-exoplayer-mediaplayer-pipeline.md)
