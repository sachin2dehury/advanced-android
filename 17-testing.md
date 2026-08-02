# 17 · Testing Strategy

> Android testing is not about maximizing test count. It is about buying confidence against risks Android uniquely creates: device fragmentation, lifecycle edges, process death, UI synchronization, rendering differences, and release-only behavior.

**In this chapter:** [Why test on Android](#why-test-on-android-specifically) · [Test doubles](#test-doubles) · [Unit testing](#unit-testing-jvm) · [Coroutines and Flow](#testing-coroutines-and-flow) · [Robolectric](#robolectric) · [Instrumented tests](#instrumented-tests) · [Espresso](#espresso) · [Compose testing](#compose-testing) · [Hilt in tests](#hilt-in-tests) · [Subsystem testing](#testing-specific-subsystems) · [Screenshot testing](#screenshot--snapshot-testing) · [E2E automation](#end-to-end--ui-automation) · [Benchmarks](#benchmark-tests-as-tests) · [Coverage](#coverage--quality-gates) · [Anti-patterns](#anti-patterns)

---

## Why test on Android specifically

**In one line:** Android tests protect against platform state machines, not just business logic mistakes.

```mermaid
flowchart TB
  A[Small tests: JVM/unit] --> B[Medium tests: Robolectric/component]
  B --> C[Large tests: device/E2E]
  A --> D[Many, fast, deterministic]
  C --> E[Few, expensive, realistic]
```

### The problem it solves
Android adds risks normal unit tests do not cover: process death, Activity recreation, Binder limits, permissions, background limits, resource qualifiers, OEM behavior, rendering, accessibility, Play delivery, and minified release behavior.

### Why it was designed this way
Google's **small / medium / large** framing is often more useful than pyramid dogma. The right question is not "is my pyramid pretty?" but "which risk escapes if this layer disappears?"

| Size | Runs where | Best for | Avoid using it for |
|---|---|---|---|
| Small | host JVM | domain logic, reducers, ViewModels with fakes, virtual time | rendering/framework truth |
| Medium | JVM + Robolectric/component harness | Android-ish behavior quickly | OEM/system UI truth |
| Large | device/emulator/Test Lab | lifecycle, permissions, process death, rendering, E2E | every business branch |

⚠️ A perfect pyramid can still miss lifecycle bugs if every small test mocks the world. Design-system libraries may need many screenshot tests; auth/payment flows may justify expensive E2E smoke tests.

📚 <https://developer.android.com/training/testing/fundamentals> · <https://developer.android.com/studio/test>

---

## Test doubles

**In one line:** Prefer fakes at module seams; use mocks sparingly for awkward external collaborators.

### The problem it solves
Tests need controllable repositories, clocks, dispatchers, randomness, analytics, and network boundaries without asserting every internal call.

### Why it was designed this way
Google's explicit preference for fakes is behavioral: a fake implements the contract and lets tests assert outcomes. Mocks often assert implementation details and rot during refactors.

### 🏗️ Internals
A **fake** is a working in-memory implementation. A **stub** returns canned answers. A **mock** records expectations/interactions. A **spy** wraps a real object. Constructor injection and module seams choose which one a test receives. Inject `CoroutineDispatcher`, `Clock`, `Random`, and ID generators so time/threading are not hidden globals.

```kotlin
interface TopicRepository {
    fun followedTopics(): Flow<List<Topic>>
    suspend fun follow(id: TopicId)
}

class FakeTopicRepository : TopicRepository {
    private val topics = MutableStateFlow<List<Topic>>(emptyList())
    override fun followedTopics(): Flow<List<Topic>> = topics
    override suspend fun follow(id: TopicId) {
        topics.value = topics.value + Topic(id, "Android")
    }
}
```

| Double | Asserts | Use | Avoid |
|---|---|---|---|
| fake | behavior/state | repositories, stores, services | if contract is too large to model |
| stub | canned response | one fixed branch | complex evolving behavior |
| mock | interactions | analytics, legacy seams | domain/repository behavior |
| spy | partial real behavior | rare legacy cases | new code |

⚠️ Static mocking (`mockkStatic`, `mockkObject`) is a smell unless isolating legacy code.  
🧠 **Misconception:** mocks make tests more isolated. Often they isolate away the behavior you needed to verify.  
📚 <https://developer.android.com/training/testing/fundamentals> · <https://mockk.io/> · <https://github.com/mockito/mockito-kotlin>

---

## Unit testing (JVM)

**In one line:** Put pure Kotlin and deterministic ViewModel/domain behavior in fast JVM tests.

### Internals and trade-offs
Gradle runs local tests from `test` source sets on the host JVM. Android framework classes are absent/stubbed unless Robolectric is used. JUnit 4 remains the official Android instrumented baseline through `AndroidJUnitRunner`; JUnit 5/Jupiter is excellent for JVM tests but on-device support relies on community bridges rather than the default official runner.

| Library | Use | Android caveat |
|---|---|---|
| JUnit 4 | default Android ecosystem | official instrumented runner |
| JUnit 5 | modern JVM tests | instrumented needs community bridge |
| Truth | readable assertions | Google-style |
| AssertJ | rich fluent assertions | mostly JVM |
| Kotest | Kotlin DSL/property testing | Android support varies |
| MockK | Kotlin-native mocks, coroutines | static mocking can hide design smell |
| Mockito/mockito-kotlin | Java/Kotlin mocking | finals/suspend need care |

```kotlin
class PriceFormatterTest {
    @Test fun formatsIndianRupees() {
        val formatter = PriceFormatter(Locale("en", "IN"))
        assertThat(formatter.format(Money(cents = 129900))).isEqualTo("₹1,299.00")
    }
}
```

⚠️ Do not use Robolectric when pure JVM is enough. Parameterize locale, time zone, DST, empty input, invalid Unicode, and error cases.  
📚 <https://developer.android.com/training/testing/local-tests> · <https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries/runner> · <https://junit.org/junit5/docs/current/user-guide/>

---

## Testing coroutines and Flow

**In one line:** Use `runTest`, test dispatchers, virtual time, and Turbine instead of real time or sleeps.

### 🏗️ Internals
`runTest` creates a `TestScope` backed by a `TestCoroutineScheduler`. `StandardTestDispatcher` queues work until you advance; `UnconfinedTestDispatcher` starts eagerly until suspension. `advanceTimeBy`, `runCurrent`, and `advanceUntilIdle` drive virtual time. `Dispatchers.setMain/resetMain` redirects Main in tests. Turbine collects Flow events in a structured block and fails on timeouts or unconsumed events.

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule(
    val dispatcher: TestDispatcher = StandardTestDispatcher(),
) : TestWatcher() {
    override fun starting(description: Description) = Dispatchers.setMain(dispatcher)
    override fun finished(description: Description) = Dispatchers.resetMain()
}

@Test fun debouncesQueries() = runTest {
    val dispatcher = StandardTestDispatcher(testScheduler)
    val repo = FakeSearchRepository()
    val vm = SearchViewModel(repo, dispatcher)

    vm.onQueryChanged("r8")
    advanceTimeBy(299)
    assertThat(repo.queries).isEmpty()
    advanceTimeBy(1)
    runCurrent()
    assertThat(repo.queries).containsExactly("r8")
}
```

| API | Use |
|---|---|
| `runTest` | structured suspend tests |
| `StandardTestDispatcher` | precise queued execution |
| `UnconfinedTestDispatcher` | simple eager starts |
| `advanceTimeBy` | delays/debounce/timeouts |
| `advanceUntilIdle` | drain reachable work |
| Turbine `test { awaitItem() }` | Flow assertions |
| Turbine `testIn` | multiple hot-flow collectors |

⚠️ `Thread.sleep` is always wrong; hot `StateFlow` emits the current value immediately; use one scheduler across dispatchers; cancel or consume Turbine events.  
📚 <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/> · <https://github.com/cashapp/turbine> · [03 · Coroutines & Flow](03-coroutines-and-flow.md)

---

## Robolectric

**In one line:** Robolectric runs Android-ish tests on the JVM using real Android API jars plus shadow classes.

### Why and how
It exists because some code needs `Context`, resources, lifecycle, Loopers, SQLite, or system services, but emulator startup is too expensive. Robolectric instruments Android framework calls and routes behavior to **shadows**. It is fast because no emulator boots; it lies when shadows differ from real framework behavior.

| API | Purpose | Caveat |
|---|---|---|
| `@Config(sdk=...)` | choose simulated SDK | not device truth |
| `ApplicationProvider.getApplicationContext()` | get context | prefer over old `RuntimeEnvironment.application` |
| `Shadows.shadowOf(...)` | inspect/control shadow state | ties test to Robolectric |
| `robolectric.properties` | defaults | can hide assumptions |
| `testOptions.unitTests.isIncludeAndroidResources` | resources in unit tests | slower |
| `@GraphicsMode` | graphics/screenshot mode | version-sensitive |

```kotlin
@RunWith(AndroidJUnit4::class)
@Config(sdk = [35])
class ResourceTest {
    @Test fun readsPlural() {
        val context = ApplicationProvider.getApplicationContext<Context>()
        assertThat(context.resources.getQuantityString(R.plurals.items, 2, 2)).contains("2")
    }
}
```

⚠️ Verify high-risk behavior on devices. Robolectric is not an emulator.  
📚 <https://robolectric.org/> · <https://robolectric.org/extending/> · <https://robolectric.org/configuring/>

---

## Instrumented tests

**In one line:** Instrumented tests run a test APK controlling a real app APK on a device.

### Internals
Gradle builds the app APK and androidTest APK. `AndroidJUnitRunner` loads tests, starts target components, injects input, and reports JUnit 4 results. `ActivityScenario` gives lifecycle-safe Activity control and replaces 🔵 `ActivityTestRule`. Use `launchFragmentInContainer`, `InstrumentationRegistry`, UiAutomator, `GrantPermissionRule`, Espresso Intents, `@SmallTest/@MediumTest/@LargeTest`, and Android Test Orchestrator with `clearPackageData` for isolation.

```kotlin
@RunWith(AndroidJUnit4::class)
@LargeTest
class LoginActivityTest {
    @get:Rule val permissionRule = GrantPermissionRule.grant(Manifest.permission.POST_NOTIFICATIONS)

    @Test fun survivesRecreation() {
        val scenario = ActivityScenario.launch(LoginActivity::class.java)
        onView(withId(R.id.username)).perform(typeText("sachin"), closeSoftKeyboard())
        scenario.recreate()
        onView(withId(R.id.username)).check(matches(withText("sachin")))
    }
}
```

⚠️ Instrumented does not always mean E2E; scope can be a DAO migration, worker, or Activity. JUnit 5 is not the official default for instrumented tests. Disable animations and isolate state.  
📚 <https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries/runner> · <https://developer.android.com/studio/test/managed-devices> · <https://developer.android.com/training/testing/other-components/ui-automator>

---

## Espresso

**In one line:** Espresso is a synchronized View-system UI testing framework: matcher → action → assertion.

### 🏗️ Internals
`onView` builds an interaction. Espresso traverses the View hierarchy, waits for main looper idleness, the old AsyncTask pool, and registered `IdlingResource`s, performs a `ViewAction`, then waits before assertions. Coroutines are not automatically visible to Espresso; use fakes, deterministic dispatchers, or explicit idling bridges.

| Piece | Role | Example |
|---|---|---|
| `ViewMatcher` | find view | `withId`, `withText` |
| `ViewAction` | act | `click`, `typeText` |
| `ViewAssertion` | assert | `matches` |
| `RecyclerViewActions` | RecyclerView interaction | action on item |
| `CountingIdlingResource` | async bridge | network/load counter |

⚠️ `Thread.sleep` is always wrong. Use UiAutomator for cross-app/system UI. `onData` is for AdapterViews, not RecyclerView.  
📚 <https://developer.android.com/training/testing/espresso> · <https://developer.android.com/training/testing/espresso/idling-resource>

---

## Compose testing

**In one line:** Compose tests interact with the semantics tree, not raw pixels or View IDs.

### Internals
`createComposeRule` hosts isolated composables; `createAndroidComposeRule` uses an Activity. Finders include `onNodeWithText`, `onNodeWithTag`, `onNodeWithContentDescription`, and `useUnmergedTree`. Actions include `performClick`, `performTextInput`, `performScrollTo`, and `performTouchInput`. `waitForIdle` waits for Compose idleness. `mainClock.autoAdvance = false` plus `advanceTimeBy` controls animation time. `printToLog` dumps the semantics tree.

```kotlin
@get:Rule val compose = createComposeRule()

@Test fun followButtonUpdatesState() {
    compose.setContent { TopicCard(title = "Gradle", followed = false, onFollowClick = {}) }
    compose.onNodeWithText("Gradle").assertIsDisplayed()
    compose.onNodeWithContentDescription("Follow Gradle").performClick()
}
```

⚠️ `testTag` is useful, but production accessibility semantics are better when they express user meaning. Screenshots test pixels; semantics tests test behavior/accessibility surface.  
📚 <https://developer.android.com/develop/ui/compose/testing> · <https://developer.android.com/develop/ui/compose/accessibility>

---

## Hilt in tests

**In one line:** Hilt tests swap production bindings at graph boundaries so the app runs with fakes.

### Why and how
Framework-created Activities/ViewModels need the real DI graph. `@HiltAndroidTest` triggers generated test components. `HiltAndroidRule.inject()` must run before Activity/Compose rules that launch UI. A custom runner returns `HiltTestApplication`. Use `@TestInstallIn` for reusable fake modules, `@UninstallModules` for class-specific replacement, and `@BindValue` for simple per-test bindings.

```kotlin
@HiltAndroidTest
class TopicScreenTest {
    @get:Rule(order = 0) val hilt = HiltAndroidRule(this)
    @get:Rule(order = 1) val compose = createAndroidComposeRule<MainActivity>()

    @BindValue @JvmField
    val repository: TopicRepository = FakeTopicRepository()

    @Before fun inject() { hilt.inject() }
}
```

| API | Use | Caveat |
|---|---|---|
| `@HiltAndroidTest` | test graph | generated setup cost |
| `HiltAndroidRule` | injection | order matters |
| `HiltTestApplication` | test app | runner setup |
| `@TestInstallIn` | reusable fake module | shared state risk |
| `@UninstallModules` | per-class removal | slower/broader |
| `@BindValue` | bind field | simple one-off |

📚 <https://developer.android.com/training/dependency-injection/hilt-testing> · <https://dagger.dev/hilt/android-testing.html> · [10 · Dependency Injection](10-dependency-injection.md)

---

## Testing specific subsystems

**In one line:** Use each Jetpack/library harness; mocking the public API often tests the wrong thing.

| Subsystem | Harness | Non-negotiable assertion |
|---|---|---|
| Room DAO | `inMemoryDatabaseBuilder` | query/transaction behavior |
| Room migration | `MigrationTestHelper` | old schema migrates with data preserved |
| DataStore | `TestScope` + per-test file | serialized updates/corruption |
| WorkManager | `WorkManagerTestInitHelper`, `SynchronousExecutor`, `TestDriver` | constraints/delays/result |
| Retrofit/OkHttp | MockWebServer | request path/body/headers/errors |
| Paging | `asSnapshot`, `TestPager` | load states/append/prepend |
| Navigation | `TestNavHostController`, Nav3 back-stack assertions | destination/back stack |
| ViewModel | direct construction + `SavedStateHandle` | restore state after recreation/process death |

### Why designed this way
Jetpack internals include generated code, SQLite, schedulers, lifecycle, persistence, and navigation state. Harnesses expose control points without replacing the system you need to test.

```kotlin
@RunWith(AndroidJUnit4::class)
class NewsDatabaseMigrationTest {
    @get:Rule val helper = MigrationTestHelper(
        InstrumentationRegistry.getInstrumentation(),
        NewsDatabase::class.java,
    )

    @Test fun migrates1To2PreservingBookmarks() {
        helper.createDatabase("news.db", 1).apply {
            execSQL("INSERT INTO bookmarks(id, title) VALUES('r8', 'R8')")
            close()
        }
        helper.runMigrationsAndValidate("news.db", 2, true, MIGRATION_1_2)
    }
}
```

```kotlin
class ApiTest {
    private val server = MockWebServer()

    @Test fun sendsAuthHeader() = runTest {
        server.enqueue(MockResponse().setResponseCode(200).setBody("[]"))
        val api = retrofit(server.url("/")).create(NewsApi::class.java)
        api.news()
        assertThat(server.takeRequest().getHeader("Authorization")).startsWith("Bearer ")
    }
}
```

⚠️ Room migration tests are non-negotiable once users have a database. Prefer MockWebServer over mocking Retrofit interfaces because it exercises OkHttp interceptors, converters, paths, headers, and error bodies. WorkManager constraints/delays must be satisfied through test APIs. Process-death testing requires saved state/persistence, not merely rotation.

📚 <https://developer.android.com/training/data-storage/room/testing-db> · <https://developer.android.com/develop/background-work/background-tasks/testing/persistent> · <https://square.github.io/okhttp/#mockwebserver> · <https://developer.android.com/topic/libraries/architecture/paging/test> · <https://developer.android.com/guide/navigation/testing>

---

## Screenshot / snapshot testing

**In one line:** Screenshot tests catch visual regressions that functional and semantics tests cannot see.

### The problem it solves
A component can click correctly while padding, contrast, RTL, typography, icon alignment, density, or dark theme regresses. This is especially important for design systems.

### Tooling landscape
| Tool | Runs where | Strength | Caveat |
|---|---|---|---|
| Compose Preview Screenshot Testing | host-side `screenshotTest` | official preview-based IDE/Gradle flow | 🧪 experimental/alpha; Android projects only |
| Paparazzi | JVM via LayoutLib | no emulator, very fast | fonts/API/LayoutLib differences |
| Roborazzi | Robolectric-based JVM | Compose/View screenshots, accessibility options | shadow/rendering fidelity |
| Shot / Facebook screenshot-tests | device/emulator | real renderer | slower/flakier |

Official Compose Preview Screenshot Testing uses `@PreviewTest`, the `screenshotTest` source set, `update{Variant}ScreenshotTest`, `validate{Variant}ScreenshotTest`, and HTML diff reports. Golden images need review workflow and deterministic environment.

```kotlin
@PreviewTest
@Preview(name = "dark", uiMode = Configuration.UI_MODE_NIGHT_YES)
@Composable
fun TopicCardDarkPreview() {
    AppTheme { TopicCard(title = "R8", followed = true, onFollowClick = {}) }
}
```

```bash
./gradlew :app:updateDebugScreenshotTest
./gradlew :app:validateDebugScreenshotTest
./gradlew verifyRoborazziDemoDebug
```

✅ **Real-world examples:** `D:\Repos\nowinandroid` includes Roborazzi and a `:core:screenshot-testing` module; its project instructions run `verifyRoborazziDemoDebug`. `D:\Repos\backpack-android`, a design-system library, uses Roborazzi dependencies/plugins in `libs.versions.toml` and its component standards require snapshot tests for visual components across states, light/dark themes, and RTL.

⚠️ Screenshots do not prove TalkBack semantics. Fonts, antialiasing, density, locale, and API level can create noisy diffs. Do not auto-update goldens without human review.  
📚 <https://developer.android.com/studio/preview/compose-screenshot-testing> · <https://developer.android.com/studio/preview/compose-screenshot-testing-release-notes> · <https://github.com/cashapp/paparazzi> · <https://github.com/robolectric/roborazzi>

---

## End-to-end / UI automation

**In one line:** E2E tests buy critical-journey confidence, but they are too expensive to be the main correctness strategy.

| Tool | Best for | Trade-off |
|---|---|---|
| Maestro | readable YAML flows, tolerant waits | black-box synchronization |
| Appium | cross-platform automation | slower, more infra |
| Espresso + UiAutomator | in-app + system UI hybrid | Android-specific |
| Firebase Test Lab | device matrix, Robo tests, Game Loop | cost/quota/debugging |
| Gradle Managed Devices | reproducible emulator configs in Gradle | emulator runtime cost |

```yaml
appId: com.example.app.demo
---
- launchApp
- tapOn: "Email"
- inputText: "test@example.com"
- tapOn: "Continue"
- assertVisible: "Welcome"
```

```kotlin
android {
    testOptions {
        managedDevices {
            localDevices {
                create("pixel6api35") {
                    device = "Pixel 6"
                    apiLevel = 35
                    systemImageSource = "aosp-atd"
                }
            }
        }
    }
}
```

⚠️ Keep E2E small, deterministic, and critical-path focused. Seed data; record videos/logcat/screenshots; quarantine flakes with owner and expiry.  
📚 <https://developer.android.com/studio/test/managed-devices> · <https://firebase.google.com/docs/test-lab> · <https://maestro.mobile.dev/> · <https://appium.io/> · <https://developer.android.com/training/testing/other-components/ui-automator>

---

## Benchmark tests as tests

**In one line:** Performance regressions are test failures when performance is part of the product contract.

Macrobenchmark tests startup, scrolling, frame timing, Baseline Profiles, and app-level flows in release/benchmark variants. Microbenchmark tests tight code paths. Use stable devices, warmups, release-like builds, and tolerance-based regression gates. LeakCanary instrumentation checks can fail CI when navigation retains Activities/fragments.

| Tool | Use | Observe |
|---|---|---|
| Macrobenchmark | startup/jank/hot flows | HTML/JSON + Perfetto traces |
| Microbenchmark | tight code paths | benchmark report |
| Baseline Profiles | startup/runtime profile quality | profile artifacts |
| LeakCanary | retained objects/leaks | leak trace report |

📚 <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview> · <https://developer.android.com/topic/performance/benchmarking/microbenchmark-overview> · <https://square.github.io/leakcanary/> · [14 · Performance & Memory](14-performance-and-memory.md)

---

## Coverage & quality gates

**In one line:** Coverage says what executed; mutation testing and flake history say whether tests protect behavior.

| Signal | Good use | Bad use |
|---|---|---|
| JaCoCo/Kover | find blind spots | chasing arbitrary percent |
| PIT mutation testing | reveal shallow assertions | every PR on huge app |
| flaky-test tracking | quarantine with owner/expiry | permanent ignore list |
| naming conventions | behavior-readable failures | test names that repeat implementation |
| test-data builders | readable setup | shared mutable fixtures |

Coverage is a map, not a target. Require stronger evidence around money, auth, persistence migrations, security, background work, and public APIs. Mutation testing flips behavior; surviving mutants usually mean assertions are too weak.

📚 <https://www.jacoco.org/jacoco/> · <https://github.com/Kotlin/kotlinx-kover> · <https://pitest.org/>

---

## Anti-patterns

| Anti-pattern | Why it hurts | Replace with |
|---|---|---|
| testing private methods | locks implementation | public behavior |
| over-mocking | asserts calls not outcomes | fakes/state assertions |
| `Thread.sleep` | slow and flaky | idling/virtual time/fakes |
| shared mutable state | order-dependent flakes | fresh fixtures |
| tests depend on order | fails under sharding | independent setup |
| asserting log output | logs are diagnostics | visible state/telemetry seam |
| one giant E2E suite | slow, brittle signal | layered small/medium/large tests |
| ignoring flakes | races reach users | quarantine + fix |
| mocking Retrofit API | bypasses converters/interceptors | MockWebServer |
| skipping Room migrations | risks user data loss | MigrationTestHelper |

---

## Deep testing reference matrices

**In one line:** choose the smallest test that still exercises the risk you care about.

### Risk-to-test mapping

| Risk | Best first test | Add when risk is high |
|---|---|---|
| pure calculation | JVM unit | property/mutation test |
| locale/time formatting | JVM parameterized | Robolectric resources |
| Flow debounce | coroutine unit | ViewModel integration |
| repository cache policy | JVM with fake DAO/API | Room + MockWebServer |
| SQL query | Room DAO test | device SQLite smoke |
| schema migration | MigrationTestHelper | production data replay |
| DataStore corruption | DataStore temp-file test | process restart smoke |
| WorkManager delay | WorkManager test driver | managed-device test |
| Retrofit path/header | MockWebServer | staging smoke |
| paging append/prepend | Paging test APIs | UI scroll test |
| navigation route | TestNavHostController | screen journey |
| process death | SavedStateHandle + persistence | device kill/recreate |
| permission flow | instrumented + UiAutomator | Test Lab matrix |
| Compose semantics | Compose rule | accessibility scanner/manual TalkBack |
| visual regression | screenshot test | device screenshot for final risk |
| startup regression | Macrobenchmark | Play vitals monitoring |
| memory leak | LeakCanary instrumentation | heap dump investigation |
| crash deobfuscation | release smoke + mapping upload check | Play/Crashlytics verification |
| auth journey | focused E2E | backend staging smoke |
| payment/onboarding | E2E + fakes where possible | real-device release candidate |

### Flake triage table

| Symptom | Likely cause | Fix |
|---|---|---|
| passes locally, fails CI | timing/device/env | remove sleeps, attach artifacts |
| fails only in suite | shared state | reset per test, Orchestrator if needed |
| random coroutine timeout | unstructured job | inject scope/dispatcher, use `runTest` |
| Espresso races load | missing idling/fake | idling resource or fake repository |
| Compose node not found | semantics merge/timing | `printToLog`, `useUnmergedTree`, wait correctly |
| screenshot tiny diff | fonts/AA/API | pin environment and threshold policy |
| Room test order-dependent | shared DB | unique DB/per-test close |
| DataStore hangs | shared file/scope | per-test file and TestScope cleanup |
| WorkManager never runs | constraints not met | use `TestDriver` |
| E2E backend state dirty | shared staging data | deterministic seed/teardown |

### Assertion quality checklist

| Weak assertion | Stronger assertion |
|---|---|
| `assertTrue(result != null)` | assert exact state/value/error |
| verify repository method called | assert UI/domain state changed |
| assert log line | assert telemetry abstraction or user-visible state |
| one happy path | table of edge cases |
| only final UI screen | intermediate state + final state |
| snapshot only | semantics/accessibility assertion too |
| coverage percentage only | mutation survivors and risk review |

### Real-world references

| Repository | Observed practice | Lesson |
|---|---|---|
| `D:\Repos\nowinandroid` | Truth, coroutines test, Turbine, Compose tests, Hilt, Roborazzi, Gradle Managed Devices | modern app uses layered tests and convention plugins |
| `D:\Repos\backpack-android` | Roborazzi dependencies and component standards requiring snapshot/accessibility/state/RTL coverage | design systems need visual and accessibility gates |

---
## Precise definitions and end-to-end internals

**In one line:** testing terms are contracts; senior engineers debug failures by naming the exact contract that was violated.

| Term | Precise definition | Informal gloss | Testing consequence |
|---|---|---|---|
| Cold Flow | A `Flow` whose upstream starts for each collector | "Recipe, not running work" | each Turbine `test` may restart producer |
| Hot Flow | Producer exists independently of collectors (`StateFlow`, `SharedFlow`) | "Running signal" | initial/replayed values must be asserted deliberately |
| Backpressure | A consumer's inability to keep up with producer demand | "Too much data too fast" | test buffering, conflation, cancellation, and dropped events |
| Structured concurrency | Child coroutines are scoped to a parent job and cannot outlive it unnoticed | "Work has an owner" | `runTest` can detect leaked children only inside its scope |
| Blocking vs suspending | Blocking occupies a thread; suspending parks continuation and frees thread | "Thread wait vs coroutine wait" | `Thread.sleep` is not `delay` and does not advance virtual time |
| Thread-safe | Correct under concurrent access | "No data race" | not the same as atomic or reentrant |
| Atomic | Operation appears indivisible | "all-or-nothing step" | `AtomicReference.update` still needs invariant design |
| Reentrant | Can be safely entered again before previous call returns | "callback can call back" | UI/listener tests should cover nested calls if supported |
| Memory leak | Object remains strongly reachable after it should be collectable | "can't be GC'd" | distinguish from temporary retention or allocation churn |
| Retention | Object is held longer than ideal but may later release | "late release" | can still hurt low-memory devices |
| Churn | Excessive allocation/deallocation | "GC pressure" | benchmark or allocation-test hot paths |
| ANR vs jank vs frozen frame | ANR is input/broadcast/service timeout; jank is missed frame deadline; frozen frame is very long frame | "hang vs stutter" | use instrumentation/perf tests, not only unit tests |
| Idempotent test setup | Re-running setup produces same environment | "safe reset" | essential for retries/sharding |

### AndroidJUnitRunner call walk-through
1. Gradle installs the app APK and androidTest APK.
2. `adb shell am instrument` starts `AndroidJUnitRunner` in an instrumentation process associated with the target package.
3. The runner creates the test `Application` (for Hilt, via a custom runner returning `HiltTestApplication`) and loads test classes.
4. JUnit rules run in order; `HiltAndroidRule` must inject before an Activity rule launches UI.
5. `ActivityScenario` asks instrumentation to launch an Activity, drives lifecycle transitions on the main thread, and exposes recreation/destruction hooks.
6. Results are streamed back through instrumentation status bundles; Orchestrator may restart instrumentation per test and clear app data.

### `runTest` call walk-through
1. `runTest` creates a `TestScope` with a `TestCoroutineScheduler`.
2. `StandardTestDispatcher` enqueues continuations instead of running them immediately.
3. `delay(300)` schedules continuation at virtual time +300; no real thread sleeps.
4. `advanceTimeBy(300)` moves virtual time; `runCurrent` executes tasks scheduled at the current time.
5. At the end, `runTest` waits for structured children and fails on leaked jobs or uncaught exceptions. Work launched in `GlobalScope` or hardcoded dispatchers can escape this guarantee.

### Compose test call walk-through
1. `setContent` creates a composition under the test rule's recomposer.
2. Semantics modifiers write properties into a semantics tree separate from pixels.
3. `onNodeWithText` queries merged semantics by default; `useUnmergedTree` inspects leaf-level nodes.
4. `performClick` injects input through Compose testing APIs; recomposition and snapshot state changes run until the rule is idle.
5. `mainClock` controls frame time for Compose animations, but network/database work still needs fakes or idling.

---

## 🧩 Design patterns in play

```mermaid
flowchart LR
  Test[Test case] --> Fake[Fake repository]
  Test --> Runner[JUnit/AndroidJUnitRunner]
  Runner --> Rules[TestRule chain]
  Rules --> App[Activity/Compose/Hilt graph]
  App --> Idling[IdlingResource/semantics]
```

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Fake repository | [**Test Double**](../android-design-patterns/06-architectural-patterns.md) ✅, not GoF | It implements the same port as production and substitutes behavior in tests | Interface/Port = `TopicRepository`; Real subject = production repo; Substitute = `FakeTopicRepository`; Owner = test or DI graph |
| JUnit rules | [**Chain of Responsibility**](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) ✅ | Rules wrap test execution and may add setup/teardown before delegating | Handler = `TestRule`; Context = `Statement`; Request = test method; wiring order = rule order |
| `ActivityScenario` | [**Facade**](../android-design-patterns/04-structural-patterns.md#facade) ✅ | It hides instrumentation/lifecycle complexity behind launch/recreate/move APIs | Facade = `ActivityScenario`; Subsystems = instrumentation, lifecycle, main thread; Client = test |
| Hilt test modules | [**Abstract Factory**](../android-design-patterns/03-creational-patterns.md#abstract-factory) 🟡 | Generated components create families of dependencies for the test graph | Factory = generated Hilt component; Products = bindings; Client = Android component; Configuration = `@TestInstallIn`/`@BindValue` |
| Espresso interaction | [**Command**](../android-design-patterns/05-behavioral-patterns.md#command) ✅ | A `ViewAction` encapsulates UI work executed later by Espresso | Command = `ViewAction`; Receiver = matched `View`; Invoker = Espresso; Request metadata = matcher constraints |
| Espresso idling | [**Observer**](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | Espresso observes registered resources until they report idle | Subject = `IdlingResource`; Observer = `IdlingRegistry`/Espresso; State = busy/idle; caveat: polling/callback hybrid |
| Compose semantics tree | [**Composite**](../android-design-patterns/04-structural-patterns.md#composite) ✅ | Semantics nodes form a tree where parent/child properties merge | Component = semantics node; Composite = merged subtree; Leaf = child semantics; Client = test/accessibility tooling |
| Robolectric shadows | [**Proxy**](../android-design-patterns/04-structural-patterns.md#proxy) 🟡 | Shadow behavior stands in for framework behavior on the JVM | Proxy = shadow class; Subject = Android framework API; Client = app code; caveat: not identical to device framework |
| MockWebServer | [**Fake Object / Server Stub**](../android-design-patterns/06-architectural-patterns.md) ✅ | It provides a real HTTP endpoint with scripted responses | Server fake = `MockWebServer`; Client = OkHttp/Retrofit; Script = queued `MockResponse`; Observation = `RecordedRequest` |
| Screenshot golden | [**Golden Master / Snapshot**](../android-design-patterns/06-architectural-patterns.md) 🟡 | Current output is compared to an approved artifact | Master = reference PNG; Candidate = rendered PNG; Comparator = screenshot plugin; Reviewer owns updates |
| `RecyclerView.Adapter` naming warning | **not** GoF Adapter despite the name | It is closer to factory + data source for ViewHolders, not interface translation | Creator = `onCreateViewHolder`; Binder = `onBindViewHolder`; Data source = adapter list |

---

## 🎤 Senior-level questions

**Q: Why does Google prefer fakes over mocks for many Android tests?**  
**A:** Fakes implement the same contract as production and let tests assert observable behavior, such as emitted state or stored rows. Mocks usually assert interactions, so refactoring from one repository call to two equivalent calls can break tests without changing behavior. The mechanism is dependency inversion: tests own the fake implementation through constructor injection or Hilt replacement. The caveat is that fakes must stay faithful to production contracts, especially around errors, ordering, and concurrency.

**Q: Why is `runTest` better than `runBlocking` for coroutine tests?**  
**A:** `runTest` installs a `TestScope` and `TestCoroutineScheduler`, so delays use virtual time and structured child coroutines are tracked. `runBlocking` blocks a real thread and does not make `delay` instant or expose leaked work as reliably. Classes involved include `TestScope`, `StandardTestDispatcher`, and `TestCoroutineScheduler`. The caveat is that hardcoded `Dispatchers.IO` or `GlobalScope` can escape the scheduler, so production code must inject dispatchers/scopes.

**Q: A Flow test intermittently times out in CI. Diagnose it.**  
**A:** First classify the Flow as cold or hot. A cold Flow restarts per collector; a hot `StateFlow` emits the current value immediately and may require consuming the initial item. Check whether the producer uses a dispatcher not backed by the test scheduler, whether Turbine events are left unconsumed, and whether virtual time needs `advanceTimeBy` plus `runCurrent`. The caveat is that a real race in production can look like a test flake; do not paper it over with longer sleeps.

**Q: Why does Espresso reduce flakiness compared with black-box UI tools for View-based UI?**  
**A:** Espresso runs in-process and synchronizes with the main looper, the old AsyncTask pool, and registered `IdlingResource`s before actions/assertions. A `ViewAction` is executed only after Espresso believes the app is idle. Black-box tools often see only screen pixels/accessibility and must infer readiness. The caveat is that Espresso does not automatically know about arbitrary coroutines, network calls, or work in other apps.

**Q: A Compose test cannot find text that is visibly on screen. What do you inspect?**  
**A:** Dump the semantics tree with `compose.onRoot().printToLog(...)` and check merged versus unmerged semantics. The text may be merged into a parent, hidden by `clearAndSetSemantics`, absent from semantics, or not yet produced because Compose is waiting on non-Compose async work. Use `useUnmergedTree` only when asserting leaf implementation is intentional. The caveat is that adding `testTag` can hide an accessibility problem; prefer meaningful semantics.

**Q: Why is Robolectric fast, and where does it lie?**  
**A:** Robolectric runs on the host JVM with Android API jars and shadow classes instead of booting an emulator. This makes resource/lifecycle/Looper tests much faster. It lies anywhere the shadow implementation differs from real framework, OEM behavior, graphics, permissions, Binder, or system services. The senior trade-off is to use it for medium confidence and keep a few device tests for platform truth.

**Q: A Room migration passed DAO tests but crashed after release. What was missing?**  
**A:** DAO tests validate current generated SQL, not historical schema transitions. You need `MigrationTestHelper` with exported schema JSON to create the old schema, insert representative data, run migrations, and validate the new schema. The mechanism tests SQLite DDL/data movement, not just Kotlin DAO calls. The caveat is that schema files must be committed and migration tests should include non-empty edge-case data.

**Q: Why prefer MockWebServer over mocking a Retrofit interface?**  
**A:** Mocking the interface bypasses Retrofit converters, OkHttp interceptors, URL construction, headers, authentication, error-body parsing, and timeout behavior. MockWebServer provides a real HTTP endpoint and records `RecordedRequest`, so the full client stack runs. The trade-off is slightly more setup and asynchronous IO. The caveat is that it still is not the internet: DNS, TLS edge cases, proxies, and CDN behavior need separate coverage if risky.

**Q: Screenshot tests fail with tiny pixel diffs only on CI. Diagnose it.**  
**A:** Check renderer, API level, density, font availability, antialiasing, locale, theme, and golden generation environment. Host tools such as Paparazzi/LayoutLib and Roborazzi/Robolectric are fast but environment-sensitive; device screenshot tests vary with emulator images and GPU settings. Use pinned toolchains and review thresholds deliberately. The caveat is that over-broad thresholds can hide real visual regressions.

**Q: Why are E2E suites intentionally small in mature Android teams?**  
**A:** E2E tests cover many integrations but have the largest failure surface: backend data, network, device state, animations, permissions, and timing. A failure often says "something in the journey broke" rather than naming the faulty unit. Mature teams push logic into small/medium tests and reserve E2E for critical user journeys such as login, purchase, onboarding, and release smoke. The caveat is that some regulated or revenue-critical flows justify more expensive coverage.

---
## ✅ Best practices checklist

- [ ] Classify tests by risk and size, not pyramid aesthetics.
- [ ] Prefer fakes over mocks at repository/service/module boundaries.
- [ ] Inject dispatchers, clocks, random sources, and ID generators.
- [ ] Use `runTest` and virtual time for coroutine tests.
- [ ] Use Turbine for multi-emission Flow assertions.
- [ ] Keep pure Kotlin logic in fast JVM tests.
- [ ] Use Robolectric only when Android-ish framework behavior is needed without a device.
- [ ] Use instrumented tests for lifecycle, permissions, system UI, process death, and real rendering risk.
- [ ] Use `ActivityScenario` instead of legacy `ActivityTestRule`.
- [ ] Never use `Thread.sleep` for UI/coroutine synchronization.
- [ ] Query Compose UI by semantics before using `testTag`.
- [ ] Put `HiltAndroidRule` first when launching Hilt-backed UI tests.
- [ ] Test every Room migration with `MigrationTestHelper`.
- [ ] Prefer MockWebServer over mocking Retrofit interfaces.
- [ ] Use WorkManager's test APIs to satisfy constraints and delays.
- [ ] Use screenshot tests for design-system and visual-regression risk.
- [ ] Review golden updates like code changes.
- [ ] Keep E2E suites small, deterministic, and critical-path focused.
- [ ] Gate performance regressions with Macrobenchmark/Microbenchmark where performance matters.
- [ ] Treat flaky tests as bugs with owners and expiry dates.
- [ ] Use coverage as a map, not a target; consider mutation testing for test strength.

**Previous:** [16 · Gradle, Build, R8 & App Delivery →](16-gradle-build-r8-delivery.md)

**Next:** [18 · Security & Privacy →](18-security-and-privacy.md)


