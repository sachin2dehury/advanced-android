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
| Compose Preview Screenshot Testing | host-side `screenshotTest` | official (Google) preview-based IDE/Gradle flow | 🧪 experimental/alpha; Android projects only |
| Paparazzi | JVM via LayoutLib | no emulator, very fast | community project (CashApp/Square); fonts/API/LayoutLib differences |
| Roborazzi | Robolectric-based JVM | Compose/View screenshots, accessibility options | community project; shadow/rendering fidelity |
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
## Expanded testing deep dives: coroutines, Robolectric, Espresso, Compose, and Hilt

### Coroutine test scheduler internals

**In one line:** coroutine tests are deterministic only when every coroutine that matters is owned by the same `TestCoroutineScheduler`.

#### `runTest` end-to-end
1. `runTest` creates a `TestScope` with a root `Job` and scheduler.
2. `StandardTestDispatcher(testScheduler)` dispatches continuations into that scheduler queue.
3. `launch { delay(1_000); emit() }` schedules a continuation at virtual time +1000.
4. `advanceTimeBy(999)` moves clock but does not run the +1000 continuation.
5. `advanceTimeBy(1)` makes it eligible; `runCurrent()` runs tasks scheduled at the current virtual time.
6. `advanceUntilIdle()` repeatedly drains tasks until no scheduled work remains.
7. At the end, `runTest` checks uncaught exceptions and structured child jobs.
8. Work launched on `GlobalScope`, hardcoded `Dispatchers.IO`, or a real executor can escape.

```kotlin
class DispatcherProvider(
    val main: CoroutineDispatcher,
    val io: CoroutineDispatcher,
    val default: CoroutineDispatcher,
)

@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule(
    val dispatcher: TestDispatcher = StandardTestDispatcher(),
) : TestWatcher() {
    override fun starting(description: Description) { Dispatchers.setMain(dispatcher) }
    override fun finished(description: Description) { Dispatchers.resetMain() }
}

@Test fun retriesWithVirtualTime() = runTest {
    val provider = DispatcherProvider(
        main = StandardTestDispatcher(testScheduler),
        io = StandardTestDispatcher(testScheduler),
        default = StandardTestDispatcher(testScheduler),
    )
    val api = FakeApi(failuresBeforeSuccess = 2)
    val repo = RetryRepository(api, provider)

    val result = async { repo.loadWithBackoff() }
    runCurrent()
    assertThat(api.calls).isEqualTo(1)
    advanceTimeBy(1_000); runCurrent()
    assertThat(api.calls).isEqualTo(2)
    advanceTimeBy(2_000); runCurrent()
    assertThat(result.await()).isEqualTo(Success)
}
```

| Dispatcher | Execution model | Correct use | Risk |
|---|---|---|---|
| `StandardTestDispatcher` | queued, lazy | complex ordering, debounce, retry | must advance explicitly |
| `UnconfinedTestDispatcher` | eager until first suspension | simple state initialization | hides ordering races |
| real `Dispatchers.IO` | thread pool | integration tests only | flake/leak in unit tests |
| `Main.immediate` with test Main | immediate if already main | UI state tests | ensure Main set/reset |

### Turbine recipes
```kotlin
@Test fun coldFlowRestartsPerCollector() = runTest {
    var starts = 0
    val flow = flow { starts++; emit(starts) }
    flow.test { assertThat(awaitItem()).isEqualTo(1); awaitComplete() }
    flow.test { assertThat(awaitItem()).isEqualTo(2); awaitComplete() }
}

@Test fun stateFlowInitialValueIsIntentional() = runTest {
    val state = MutableStateFlow<UiState>(Loading)
    state.test {
        assertThat(awaitItem()).isEqualTo(Loading)
        state.value = Content("Android")
        assertThat(awaitItem()).isEqualTo(Content("Android"))
        cancelAndIgnoreRemainingEvents()
    }
}

@Test fun multipleFlowsWithTestIn() = runTest {
    turbineScope {
        val names = repo.names.testIn(backgroundScope)
        val errors = repo.errors.testIn(backgroundScope)
        repo.refresh()
        assertThat(names.awaitItem()).contains("R8")
        errors.expectNoEvents()
        names.cancel(); errors.cancel()
    }
}
```

### Robolectric shadow mechanism in detail

**In one line:** Robolectric replaces selected Android framework behavior with JVM shadow implementations while preserving familiar Android APIs.

#### Call flow
1. Test starts with `RobolectricTestRunner` / AndroidX runner integration.
2. Robolectric chooses an SDK jar (`android-all`) based on `@Config` or properties.
3. Bytecode instrumentation redirects framework method behavior to shadows where available.
4. App code calls `context.getSystemService(...)` or `Looper.getMainLooper()` as usual.
5. The shadow tracks state in JVM objects, for example queued looper tasks or clipboard contents.
6. Test can inspect shadows via `Shadows.shadowOf(...)`.
7. No real `system_server`, Binder service, GPU compositor, or OEM framework participates.

```kotlin
@RunWith(AndroidJUnit4::class)
@Config(sdk = [35], qualifiers = "en-rUS-night-xhdpi")
class RobolectricLooperTest {
    @Test fun drainsMainLooper() {
        val handler = Handler(Looper.getMainLooper())
        var ran = false
        handler.post { ran = true }

        Shadows.shadowOf(Looper.getMainLooper()).idle()

        assertThat(ran).isTrue()
    }
}
```

| What Robolectric is good at | What it can lie about |
|---|---|
| resources, qualifiers, simple lifecycle | OEM framework behavior |
| main looper scheduling | Binder/system_server behavior |
| SharedPreferences/SQLite-ish flows | GPU/hardware rendering |
| Broadcast/Service basics | permission dialogs/system UI |
| medium-speed component tests | final release-device truth |

### Espresso synchronization internals

**In one line:** Espresso avoids many sleeps by owning the UI interaction loop and waiting for registered idleness.

#### Interaction flow
1. `onView(matcher)` creates a `ViewInteraction`.
2. Espresso waits for the main looper to become idle.
3. It checks registered `IdlingResource`s through `IdlingRegistry`.
4. It traverses the View hierarchy and resolves exactly one matching view unless the assertion allows otherwise.
5. It verifies the `ViewAction` constraints, such as displayed/enabled.
6. It runs the action on the main thread.
7. It waits for idleness again.
8. The assertion runs and failure output includes hierarchy details.

```kotlin
class RepositoryIdlingResource(
    private val repository: LoadingRepository,
) : IdlingResource {
    @Volatile private var callback: IdlingResource.ResourceCallback? = null
    override fun getName() = "RepositoryIdlingResource"
    override fun isIdleNow(): Boolean {
        val idle = !repository.isLoading.value
        if (idle) callback?.onTransitionToIdle()
        return idle
    }
    override fun registerIdleTransitionCallback(cb: IdlingResource.ResourceCallback) {
        callback = cb
    }
}
```

| Flake | Why Espresso did not wait | Fix |
|---|---|---|
| coroutine still running | dispatcher invisible to Espresso | fake data or idling bridge |
| WorkManager not done | separate scheduler/process | test driver or observe work state |
| animation ongoing | animator not disabled/controlled | disable animations or wait on condition |
| network response late | OkHttp not idling by default | fake server + idling/counting resource |
| system permission dialog | outside app process | UiAutomator/GrantPermissionRule |

### Compose semantics and clock deep dive

**In one line:** Compose tests assert the semantics model and control Compose frame time; they do not automatically control arbitrary IO.

```kotlin
@Test fun animationCanBeTestedDeterministically() {
    compose.mainClock.autoAdvance = false
    compose.setContent { ExpandingPanel(expanded = true, modifier = Modifier.testTag("panel")) }

    compose.onNodeWithTag("panel").assertExists()
    compose.mainClock.advanceTimeBy(150)
    compose.waitForIdle()
    compose.onNodeWithTag("panel").assertExists()
}
```

| Query | Reads | Use when |
|---|---|---|
| `onNodeWithText` | text semantics | visible/user text is contract |
| `onNodeWithContentDescription` | accessibility label | icon-only/action UI |
| `onNodeWithTag` | test tag | no stable user semantics exists |
| `useUnmergedTree` | raw child semantics | debugging/leaf assertions |
| `printToLog` | semantics dump | matcher failure diagnosis |

### Hilt full test setup
```kotlin
// build.gradle.kts
android { defaultConfig { testInstrumentationRunner = "com.example.HiltRunner" } }
dependencies {
    androidTestImplementation(libs.hilt.android.testing)
    kspAndroidTest(libs.hilt.compiler)
}

class HiltRunner : AndroidJUnitRunner() {
    override fun newApplication(cl: ClassLoader, name: String, context: Context): Application =
        super.newApplication(cl, HiltTestApplication::class.java.name, context)
}

@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [NetworkModule::class])
object FakeNetworkModule {
    @Provides fun api(): NewsApi = FakeNewsApi()
}
```

| Replacement mechanism | Scope | Best use |
|---|---|---|
| `@TestInstallIn` | many tests/source set | stable fake module |
| `@UninstallModules` | one test class | rare class-specific override |
| `@BindValue` | one field/object | per-test fake instance |
| constructor injection | local unit tests | fastest, no Hilt graph |

---
## Expanded subsystem recipes: Room, WorkManager, MockWebServer, screenshots, devices, and flakes

### Room migration test, fully worked

**In one line:** a Room migration test must create the old schema, insert old-shaped data, run migrations, and validate both schema and data.

```kotlin
@RunWith(AndroidJUnit4::class)
class AppDatabaseMigrationTest {
    @get:Rule
    val helper = MigrationTestHelper(
        InstrumentationRegistry.getInstrumentation(),
        AppDatabase::class.java,
        FrameworkSQLiteOpenHelperFactory(),
    )

    @Test fun migrate2To3_addsAuthorTableAndPreservesNews() {
        helper.createDatabase(TEST_DB, 2).apply {
            execSQL("INSERT INTO news(id, title, authorName) VALUES('n1', 'R8', 'Android Team')")
            close()
        }

        helper.runMigrationsAndValidate(TEST_DB, 3, true, MIGRATION_2_3).use { db ->
            db.query("SELECT title FROM news WHERE id='n1'").use { cursor ->
                assertThat(cursor.moveToFirst()).isTrue()
                assertThat(cursor.getString(0)).isEqualTo("R8")
            }
            db.query("SELECT name FROM authors WHERE name='Android Team'").use { cursor ->
                assertThat(cursor.moveToFirst()).isTrue()
            }
        }
    }
}
```

| Migration mistake | Test that catches it |
|---|---|
| forgot non-null default | migrate old rows with missing column |
| dropped data during split table | assert copied rows |
| index/foreign key mismatch | `runMigrationsAndValidate(..., true, ...)` |
| auto-migration spec bug | schema JSON + representative data |
| destructive migration accidentally enabled | old DB data preservation assertion |

### WorkManager TestDriver recipe
```kotlin
@RunWith(AndroidJUnit4::class)
class SyncWorkerTest {
    @Before fun setUp() {
        val config = Configuration.Builder()
            .setExecutor(SynchronousExecutor())
            .build()
        WorkManagerTestInitHelper.initializeTestWorkManager(context, config)
    }

    @Test fun runsWhenConstraintsAndDelayAreMet() = runTest {
        val request = OneTimeWorkRequestBuilder<SyncWorker>()
            .setInitialDelay(1, TimeUnit.HOURS)
            .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
            .build()
        val wm = WorkManager.getInstance(context)
        wm.enqueue(request).result.get()

        val driver = WorkManagerTestInitHelper.getTestDriver(context)!!
        driver.setInitialDelayMet(request.id)
        driver.setAllConstraintsMet(request.id)

        val info = wm.getWorkInfoById(request.id).get()
        assertThat(info.state).isEqualTo(WorkInfo.State.SUCCEEDED)
    }
}
```

### MockWebServer production-grade recipes
```kotlin
@Test fun handles500() = runTest {
    server.enqueue(MockResponse().setResponseCode(500).setBody("server exploded"))
    assertFailsWith<ServerException> { api.news() }
}

@Test fun handlesMalformedJson() = runTest {
    server.enqueue(MockResponse().setResponseCode(200).setBody("{"))
    assertFailsWith<SerializationException> { api.news() }
}

@Test fun handlesTimeout() = runTest {
    server.enqueue(MockResponse().setBodyDelay(5, TimeUnit.SECONDS).setBody("[]"))
    assertFailsWith<IOException> { api.news() }
}

@Test fun refreshesTokenAfter401ThenRetries() = runTest {
    server.enqueue(MockResponse().setResponseCode(401))
    server.enqueue(MockResponse().setResponseCode(200).setBody("{\"access_token\":\"new\"}"))
    server.enqueue(MockResponse().setResponseCode(200).setBody("[]"))

    api.news()

    assertThat(server.takeRequest().getHeader("Authorization")).isEqualTo("Bearer old")
    assertThat(server.takeRequest().path).isEqualTo("/oauth/token")
    assertThat(server.takeRequest().getHeader("Authorization")).isEqualTo("Bearer new")
}
```

| Scenario | MockWebServer API | Assertion |
|---|---|---|
| HTTP 500 | `setResponseCode(500)` | domain error mapping |
| malformed JSON | invalid body | converter error path |
| timeout | `setBodyDelay` / socket policy | retry/backoff/cancel |
| token refresh | queued 401/token/200 | request order and headers |
| pagination | multiple queued pages | query params and append state |
| gzip/cache | headers/body | OkHttp cache/interceptor behavior |

### Screenshot testing comparison in practice

| Dimension | AGP Compose screenshotTest | Paparazzi | Roborazzi | Device screenshots |
|---|---|---|---|---|
| renderer | Compose preview host tooling | LayoutLib | Robolectric | Android device GPU/UI stack |
| speed | fast | very fast | fast | slow |
| source set | `screenshotTest` | usually `test` | usually `test` | `androidTest` |
| best for | preview-driven Compose | design-system components | Compose/View host snapshots | final fidelity |
| caveats | experimental/alpha docs | LayoutLib differences | shadow fidelity | emulator/device flakes |
| output | HTML diff report | image diff | image diff | image/video reports |

`D:\Repos\backpack-android` is a useful reference because its component standards require snapshot coverage for visual states, light/dark themes, RTL, and accessibility-related behavior; its catalog includes Roborazzi. That is the right bias for a design-system library: visual regressions are API regressions.

### Gradle Managed Devices full config
```kotlin
android {
    testOptions {
        animationsDisabled = true
        managedDevices {
            localDevices {
                create("pixel6api35") {
                    device = "Pixel 6"
                    apiLevel = 35
                    systemImageSource = "aosp-atd"
                }
                create("pixelTabletApi35") {
                    device = "Pixel C"
                    apiLevel = 35
                    systemImageSource = "aosp-atd"
                }
            }
            groups {
                create("ci") {
                    targetDevices.add(devices["pixel6api35"])
                    targetDevices.add(devices["pixelTabletApi35"])
                }
            }
        }
    }
}
```

```properties
# gradle.properties: sharding managed devices when infrastructure can handle it.
android.experimental.androidTest.numManagedDeviceShards=2
```

### Flaky-test triage playbook

| Step | Action | Why |
|---|---|---|
| 1 | reproduce with same variant/device/API | eliminates environment mismatch |
| 2 | attach logcat, screenshot, video, test report | preserve evidence |
| 3 | classify flake: timing, state, data, device, network, order | fixes differ |
| 4 | remove sleeps and add synchronization/fakes | sleeps hide race |
| 5 | randomize/order-shard locally | exposes shared state |
| 6 | run failing test 50–100 times | estimate flake rate |
| 7 | quarantine only with owner and expiry | avoids permanent ignore pile |
| 8 | add regression test for root cause | prevents return |

| Flake type | Example | Fix |
|---|---|---|
| timing | assertion before Flow emits | virtual time/Turbine/idling |
| shared state | user remains logged in | clear data/fresh fake/Orchestrator |
| backend | staging data changed | hermetic fake/seeded dataset |
| animation | click during transition | disable/control clock |
| resource | locale/font mismatch | pin config/qualifiers |
| process | worker still running | TestDriver/await state |
| order | test passes alone | independent setup/teardown |
| device | API-specific behavior | targeted managed-device matrix |

---
## Advanced Android testing glossary and recipes

### Precise test vocabulary

| Term | Exact definition | Loose usage to avoid | Why seniors care |
|---|---|---|---|
| unit test | test with a small behavioral scope | "JVM test" only | a Robolectric test can still be unit-scoped |
| integration test | verifies collaboration between components | "slow test" | scope matters more than runner |
| hermetic test | controls all external inputs and time | "mocked test" | deterministic CI requires hermeticity |
| deterministic test | same inputs always produce same outcome | "usually passes" | required for sharding/retry trust |
| flaky test | same code sometimes passes/fails | "CI issue" | usually a product race or bad synchronization |
| fixture | reusable test data/environment | any helper | can cause shared-state bugs |
| golden | approved reference output | screenshot only | can apply to API/text/binary outputs |
| oracle | mechanism deciding pass/fail | assertion | weak oracle gives false confidence |
| fake clock | controllable time source | sleep replacement | makes time testable |
| idling | framework-observed quiescence | waiting | only covers registered resources |
| process death | OS kills app process and later restores from persistent/saved state | rotation | ViewModel does not survive it |
| recreation | Activity destroyed/recreated in same process | process death | ViewModel may survive config change |

### Choosing assertions that survive refactors

| Bad assertion | Why brittle | Stronger assertion |
|---|---|---|
| `verify(repo).load()` | implementation detail | screen shows loaded state |
| assert exact private state | internal representation | public state/output |
| screenshot for click behavior | visual oracle for behavior | semantics/action assertion |
| `assertTrue(list.isNotEmpty())` | weak oracle | exact items/order when contract says so |
| checking log text | diagnostic implementation | telemetry abstraction call or visible error |
| sleeping then checking | time guess | virtual time/idling/resource state |

### Process-death simulation recipe

```kotlin
@Test fun restoresDraftAfterProcessDeathLikeRecreation() {
    val savedState = SavedStateHandle(mapOf("draft" to "hello"))
    val repo = FakeDraftRepository(persistedDraft = "hello")
    val vm = EditorViewModel(savedState, repo)

    assertThat(vm.uiState.value.draft).isEqualTo("hello")

    // Simulate new ViewModel after process restart: no old instance fields survive.
    val restoredHandle = SavedStateHandle(mapOf("draft" to savedState["draft"]))
    val restored = EditorViewModel(restoredHandle, repo)
    assertThat(restored.uiState.value.draft).isEqualTo("hello")
}
```

| State location | Survives rotation | Survives process death | Test |
|---|---|---|---|
| local composable state | no, unless rememberSaveable | maybe via saved state | Compose recreation |
| ViewModel field | yes | no | recreate ViewModel |
| SavedStateHandle | yes | small bundle restore | process-death-like test |
| DataStore/Room | yes | yes | persistence test |
| singleton cache | maybe | no | avoid as source of truth |

### Paging test recipe
```kotlin
@Test fun pagerShowsRemoteItems() = runTest {
    val pagingSource = FakeNewsPagingSource(items = (1..50).map { News("n$it") })
    val pager = Pager(PagingConfig(pageSize = 10)) { pagingSource }

    val snapshot = pager.flow.asSnapshot {
        scrollTo(index = 25)
    }

    assertThat(snapshot[25].id).isEqualTo("n26")
}
```

### Navigation test recipe
```kotlin
@Test fun clickingTopicNavigatesToTopicDetail() {
    val navController = TestNavHostController(context).apply {
        navigatorProvider.addNavigator(ComposeNavigator())
    }
    compose.setContent { AppNavHost(navController) }

    compose.onNodeWithText("R8").performClick()

    assertThat(navController.currentBackStackEntry?.destination?.route).contains("topic")
}
```

### DataStore test recipe
```kotlin
@Test fun writesPreferencesAtomically() = runTest {
    val file = temporaryFolder.newFile("settings.preferences_pb")
    val store = PreferenceDataStoreFactory.create(scope = backgroundScope) { file }

    store.edit { it[themeKey] = "dark" }

    assertThat(store.data.first()[themeKey]).isEqualTo("dark")
}
```

### Accessibility assertions for Compose
```kotlin
@Test fun iconButtonHasMeaningfulActionLabel() {
    compose.setContent { FavoriteButton(favorited = false, onClick = {}) }
    compose.onNodeWithContentDescription("Add to bookmarks")
        .assertHasClickAction()
        .assertIsEnabled()
}
```

| Accessibility risk | Test signal |
|---|---|
| icon-only button unlabeled | content description assertion |
| state not announced | semantics state description |
| tiny touch target | layout/semantics bounds or screenshot/manual audit |
| RTL broken | screenshot with RTL qualifier |
| font scale clipping | screenshot/Compose preview with `fontScale` |
| loading not exposed | progress semantics |

### Test suite architecture by module type

| Module type | Primary tests | Secondary tests |
|---|---|---|
| domain pure Kotlin | JUnit + property/mutation | none/device unnecessary |
| data repository | coroutine + fakes + MockWebServer | Room/DataStore integration |
| database | DAO + migration | device smoke for risky SQL |
| design system | Compose semantics + screenshots | accessibility/manual TalkBack |
| feature UI | ViewModel + Compose screen tests | small E2E journey |
| app shell | navigation/Hilt/instrumented | E2E release smoke |
| background sync | WorkManager harness | managed-device constraints |
| performance-sensitive | macro/microbenchmarks | Perfetto investigation |

### CI test tiering

| Tier | Time budget | Runs | Failure policy |
|---|---|---|---|
| pre-submit local | seconds | focused JVM test | developer fixes before push |
| PR fast | under ~10–15 min | lint, unit, selected Robolectric/Compose | required |
| PR optional | variable | screenshots/managed device smoke | required for touched areas |
| main | broader | full unit, screenshots, selected devices | required, blocks release |
| nightly | expensive | Test Lab matrix, mutation, long E2E | creates bugs/flakes |
| release | artifact-real | minified, macrobenchmark, internal sharing | release gate |

---
## Android testing failure-mode laboratory

### Lab 1 · `Thread.sleep` made the test pass locally
- **Symptom:** CI still flakes after adding longer sleeps.
- **Mechanism:** wall-clock waiting does not synchronize the main looper, Compose recomposer, coroutine scheduler, network, or WorkManager.
- **Diagnostic:** remove sleep and identify the actual async owner.
- **Fix:** use virtual time, IdlingResource, fake data, or WorkManager `TestDriver`.
- **Caveat:** a long sleep can hide a production race.

### Lab 2 · `StateFlow` first assertion is wrong
- **Symptom:** Turbine receives `Loading` before expected `Content`.
- **Mechanism:** `StateFlow` is hot and always replays its current value.
- **Diagnostic:** classify flow as hot/cold and inspect replay.
- **Fix:** assert the initial value or intentionally skip it with explanation.
- **Caveat:** skipping initial state may hide bad first-frame UI.

### Lab 3 · ViewModel test leaks coroutine
- **Symptom:** `runTest` fails after test body completes.
- **Mechanism:** child job remains active in the structured test scope.
- **Diagnostic:** inspect launched jobs and dispatcher injection.
- **Fix:** cancel in `onCleared`, inject scope/dispatcher, avoid `GlobalScope`.
- **Caveat:** jobs on real dispatchers may escape detection.

### Lab 4 · Robolectric passes, device fails
- **Symptom:** permission or graphics behavior differs.
- **Mechanism:** Robolectric shadows are JVM substitutes, not OEM framework/system services.
- **Diagnostic:** reproduce on managed device or Test Lab.
- **Fix:** keep Robolectric for medium tests; add device smoke for platform-sensitive behavior.
- **Caveat:** shadow fidelity improves but is never the same as a device.

### Lab 5 · Espresso cannot find a visible view
- **Symptom:** `NoMatchingViewException` while screenshot shows the text.
- **Mechanism:** view may be in another window, RecyclerView item not scrolled, or system UI outside Espresso process.
- **Diagnostic:** inspect hierarchy dump and window roots.
- **Fix:** scroll, use root matchers, or UiAutomator for system UI.
- **Caveat:** Compose content inside a View should often use Compose test APIs.

### Lab 6 · Espresso clicks too early
- **Symptom:** click happens before network result renders.
- **Mechanism:** async work is not represented by Espresso idling.
- **Diagnostic:** check IdlingRegistry and repository loading state.
- **Fix:** fake repository, CountingIdlingResource, or deterministic scheduler.
- **Caveat:** avoid putting test-only idling deeply into domain code.

### Lab 7 · Compose test sees two matching nodes
- **Symptom:** assertion fails due to multiple nodes.
- **Mechanism:** semantics tree has duplicate text/content descriptions.
- **Diagnostic:** `printToLog` and inspect merged/unmerged tree.
- **Fix:** narrow with parent/hasClickAction/state, or improve semantics.
- **Caveat:** adding arbitrary tags can reduce user-meaning coverage.

### Lab 8 · Hilt fake not installed
- **Symptom:** real network module used in test.
- **Mechanism:** `@TestInstallIn` missing source set, wrong component, or rule launches Activity before injection.
- **Diagnostic:** generated Hilt components and rule order.
- **Fix:** correct component replacement and put `HiltAndroidRule` first.
- **Caveat:** local unit tests usually should not use Hilt.

### Lab 9 · Room migration loses data
- **Symptom:** upgrade succeeds but user table empty.
- **Mechanism:** schema valid but semantic data copy missing.
- **Diagnostic:** old-schema database with representative rows.
- **Fix:** `MigrationTestHelper` with data assertions.
- **Caveat:** include null/default/foreign-key edge cases.

### Lab 10 · WorkManager test never finishes
- **Symptom:** WorkInfo remains ENQUEUED.
- **Mechanism:** constraints or initial delay are not satisfied.
- **Diagnostic:** inspect request constraints and test driver.
- **Fix:** `setAllConstraintsMet` and `setInitialDelayMet`.
- **Caveat:** periodic work has additional scheduling rules.

### Lab 11 · MockWebServer test passes but production fails TLS
- **Symptom:** real server handshake fails.
- **Mechanism:** basic MockWebServer setup tests HTTP semantics, not full production TLS/cert pinning.
- **Diagnostic:** add HTTPS/certificate-specific test or integration environment.
- **Fix:** configure MockWebServer TLS or add targeted integration test.
- **Caveat:** do not test the whole internet in every PR.

### Lab 12 · token refresh test is flaky
- **Symptom:** sometimes two refresh calls occur.
- **Mechanism:** concurrent 401s race without single-flight synchronization.
- **Diagnostic:** enqueue parallel responses and assert refresh request count.
- **Fix:** mutex/single-flight token refresh and regression test.
- **Caveat:** avoid blocking OkHttp dispatcher threads.

### Lab 13 · screenshot tests fail after JDK/AGP update
- **Symptom:** many goldens differ slightly.
- **Mechanism:** renderer/toolchain changed rasterization or font behavior.
- **Diagnostic:** compare environment metadata and diff categories.
- **Fix:** regenerate goldens in a controlled review if differences are acceptable.
- **Caveat:** do not rubber-stamp broad golden updates.

### Lab 14 · managed device tests are slow
- **Symptom:** CI waits on emulator boot and install.
- **Mechanism:** device startup, snapshots, sharding, and resource limits dominate.
- **Diagnostic:** managed-device reports and runner CPU/memory.
- **Fix:** ATD images, smaller smoke suite, groups, sharding where capacity allows.
- **Caveat:** more shards can overload the host and become slower.

### Lab 15 · JUnit 5 test not discovered on device
- **Symptom:** JVM test works; androidTest does not run.
- **Mechanism:** official AndroidJUnitRunner is JUnit 4-based by default.
- **Diagnostic:** check runner and community JUnit5 bridge configuration.
- **Fix:** use JUnit 4 for instrumented tests or deliberately configure bridge.
- **Caveat:** community bridge support may lag AndroidX/AGP changes.

### Lab 16 · flaky E2E login
- **Symptom:** login flow fails only on shared staging.
- **Mechanism:** shared mutable backend state or rate limits.
- **Diagnostic:** correlate failures with account state and server logs.
- **Fix:** hermetic fake backend for PR; seeded unique accounts for staging smoke.
- **Caveat:** one real-backend release smoke can still be valuable.

### Lab 17 · coverage increased but bugs escaped
- **Symptom:** high line coverage with shallow tests.
- **Mechanism:** assertions do not distinguish correct from incorrect behavior.
- **Diagnostic:** mutation testing or manual mutant review.
- **Fix:** assert outcomes, edge cases, and error paths.
- **Caveat:** coverage remains useful as a map of unvisited code.

### Lab 18 · test order dependency
- **Symptom:** passes alone, fails in suite or shard.
- **Mechanism:** shared DB, DataStore file, singleton, fake, clock, or server queue.
- **Diagnostic:** randomize order and run repeated suite.
- **Fix:** fresh fixtures and teardown per test.
- **Caveat:** Orchestrator helps but increases time.

### Lab 19 · Compose animation assertion flaky
- **Symptom:** animation sometimes mid-state.
- **Mechanism:** `mainClock.autoAdvance` and frame scheduling not controlled.
- **Diagnostic:** disable autoAdvance and advance exact time.
- **Fix:** use main clock and stable animation specs in tests.
- **Caveat:** real device frame timing still needs macro/UI tests for jank.

### Lab 20 · process death bug missed by rotation test
- **Symptom:** app loses draft after OS kill, but rotation test passes.
- **Mechanism:** ViewModel survives rotation but not process death.
- **Diagnostic:** recreate ViewModel with only `SavedStateHandle`/persistent storage.
- **Fix:** store durable state in SavedStateHandle/DataStore/Room as appropriate.
- **Caveat:** Bundle size limits apply to saved state.

---
## Test observability and reporting deep dive

| Artifact | Produced by | What it tells you | What it does not tell you |
|---|---|---|---|
| JUnit XML | Gradle/JUnit | pass/fail/time per test | screenshots/log context unless attached |
| HTML test report | Gradle | browsable failures | cross-run trends |
| logcat | device tests | platform/app logs | deterministic root cause alone |
| screenshot on failure | UI runners/custom rules | visible final state | hidden semantics/network state |
| video | E2E/Test Lab | interaction timing | code-level cause |
| Perfetto trace | macrobenchmark/manual tracing | frames, CPU, schedulers | business assertion correctness |
| heap dump | LeakCanary/profiler | reference chains | whether retention is user-visible |
| MockWebServer requests | network tests | exact request sequence | real internet behavior |
| Room schema JSON | Room | schema history | semantic data correctness without tests |
| golden diff | screenshot tools | visual delta | accessibility or behavior correctness |

### Failure artifact rule
Every large/UI/E2E test failure should leave enough evidence for someone who cannot reproduce locally: test name, device/API, app variant, logcat slice, screenshot, video if available, seed account/data, network script, and build scan/test report URL. Without artifacts, teams waste time debating whether a failure is product, test, or infrastructure.

### Example JUnit rule for screenshots on failure
```kotlin
class ScreenshotOnFailureRule : TestWatcher() {
    override fun failed(e: Throwable, description: Description) {
        val device = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation())
        val file = File(
            InstrumentationRegistry.getInstrumentation().targetContext.cacheDir,
            "${description.methodName}.png"
        )
        device.takeScreenshot(file)
    }
}
```

### Test data builders
```kotlin
fun aNewsResource(
    id: String = "news-1",
    title: String = "R8 configuration analyzer",
    followed: Boolean = false,
    publishDate: Instant = Instant.parse("2026-08-02T00:00:00Z"),
) = NewsResource(id = id, title = title, followed = followed, publishDate = publishDate)
```

| Builder rule | Why |
|---|---|
| defaults are valid | each test overrides only relevant fields |
| names are domain-specific | failures read like product behavior |
| avoid shared mutable instances | no order dependency |
| expose edge helpers | `anExpiredToken()`, `aCorruptPayload()` |
| do not mirror production constructors blindly | tests should communicate intent |

### Mutation-thinking examples
| Code mutant | Weak test misses it | Strong test catches it |
|---|---|---|
| `>=` changed to `>` | only middle values tested | boundary values tested |
| error swallowed | asserts no crash | asserts error state/event |
| retry count changed | mocks one call | verifies request sequence/time |
| sort reversed | asserts non-empty | asserts exact order |
| migration drops null row | empty DB migration | representative nullable data |
| dispatcher hardcoded | test uses real time | virtual-time test expects control |

### Accessibility + screenshot combined matrix
| Variant | Semantics test | Screenshot test |
|---|---|---|
| light theme | labels/actions enabled | visual tokens |
| dark theme | labels/actions unchanged | contrast/regression |
| RTL | traversal/labels sane | layout mirroring |
| font scale 200% | no hidden actions | clipping/wrapping |
| disabled state | state semantics | visual disabled affordance |
| error state | error exposed | color/icon/message layout |
| loading | progress semantics | spinner/skeleton layout |
| selected | selected state | selected visuals |

---
## Test design review checklist by Android subsystem

### Compose screen review
| Question | Good answer | Red flag |
|---|---|---|
| Are nodes found by user meaning? | text/content description/role | only arbitrary tags |
| Is loading tested? | progress/skeleton state | only final content |
| Is error tested? | retry/action semantics | swallowed exception |
| Is animation deterministic? | mainClock controlled | sleep |
| Is accessibility covered? | labels/actions/states | screenshot only |
| Is navigation asserted? | back stack/route | only click happened |

### Repository/network review
| Question | Good answer | Red flag |
|---|---|---|
| Does test hit real OkHttp stack? | MockWebServer | mocked Retrofit interface only |
| Are errors represented? | 401/500/timeout/malformed JSON | happy path only |
| Are retries timed virtually? | test scheduler | real sleep/backoff |
| Is token refresh serialized? | concurrent 401 test | duplicate refresh calls |
| Are request headers asserted? | RecordedRequest | only response parsed |
| Is cancellation tested? | canceled coroutine/request | leak after scope cancel |

### Persistence review
| Question | Good answer | Red flag |
|---|---|---|
| Are DAO queries real SQLite? | Room in-memory/file DB | mocked DAO |
| Are migrations tested with old data? | MigrationTestHelper + rows | schema-only empty DB |
| Is DataStore file unique per test? | temp/new file | shared file |
| Are corruption/defaults tested? | corrupt bytes/default migrations | happy path only |
| Are transactions tested? | rollback/atomicity assertion | individual DAO calls only |
| Is process death modeled? | new instance from persisted state | rotation only |

### Background work review
| Question | Good answer | Red flag |
|---|---|---|
| Are constraints satisfied explicitly? | TestDriver | waiting for real network |
| Is delay controlled? | `setInitialDelayMet` | sleeping hour-equivalent |
| Is retry/backoff asserted? | WorkInfo state + attempts | only `doWork()` direct call |
| Is input/output Data checked? | exact Data keys | success only |
| Are unique-work policies tested? | enqueue conflict scenarios | duplicate workers |
| Is cancellation tested? | stopped worker behavior | ignored coroutine scope |

### UI automation review
| Question | Good answer | Red flag |
|---|---|---|
| Is this journey worth E2E? | critical user/business path | every small branch |
| Is data hermetic? | fake/seeded unique data | shared staging account |
| Are artifacts captured? | logcat/screens/video | failure text only |
| Is flake policy explicit? | owner + expiry | silent retry forever |
| Is device choice risk-based? | API/form factor/locale | random emulator |
| Is suite shard-safe? | independent setup | order dependency |

### Senior testing heuristics
- A test that cannot fail for the right reason is worse than no test because it creates false confidence.
- If a fake is more complex than the production dependency, reconsider the seam.
- Every flaky test is either a product race, a test synchronization bug, or an infrastructure instability; classify it explicitly.
- Prefer one deterministic medium test over five black-box E2E tests for the same logic.
- Do not use screenshots as accessibility tests; combine semantics and visual assertions.
- Do not use coverage to reward testing getters while migrations, auth, and payments remain untested.
- If a test requires real time, real network, and shared state, it belongs in a non-PR tier unless it is a release gate.
- Test names should describe behavior under condition, not method names.
- A process-death bug is not fixed until a new process/new ViewModel can reconstruct state from saved or persistent storage.
- For each new library, identify its official test harness before writing mocks.

### Additional recipes worth keeping nearby
```kotlin
@Test fun cancellationStopsRepositoryWork() = runTest {
    val job = launch { repository.longRunningLoad() }
    job.cancelAndJoin()
    assertThat(fakeApi.inFlightCalls).isEqualTo(0)
}
```

```kotlin
@Test fun malformedServerPayloadShowsRetry() = runTest {
    server.enqueue(MockResponse().setResponseCode(200).setBody("not-json"))
    viewModel.refresh()
    advanceUntilIdle()
    assertThat(viewModel.state.value).isInstanceOf(UiState.Error::class.java)
}
```

```kotlin
@Test fun uniqueWorkKeepsExistingSync() {
    workManager.enqueueUniqueWork("sync", ExistingWorkPolicy.KEEP, first).result.get()
    workManager.enqueueUniqueWork("sync", ExistingWorkPolicy.KEEP, second).result.get()
    assertThat(workManager.getWorkInfosForUniqueWork("sync").get()).hasSize(1)
}
```

---
## Final testing sanity matrix

| Area | Green signal | Yellow signal | Red signal |
|---|---|---|---|
| unit tests | fast behavioral assertions | some mocks | private-method tests |
| coroutine tests | one scheduler, virtual time | mixed dispatchers documented | sleeps and real IO |
| Flow tests | initial/replay handled | skipped initial with reason | unconsumed Turbine events |
| Robolectric | medium-risk Android behavior | sdk-specific caveats | treated as device truth |
| instrumented | focused platform risk | broad but stable | giant slow suite |
| Espresso | idling/fakes | custom polling | Thread.sleep |
| Compose | semantics-first | tags where needed | pixel-only behavior checks |
| Hilt | fakes at module seams | class-specific uninstall | real network in tests |
| Room | migration data assertions | schema-only smoke | no migration tests |
| WorkManager | TestDriver constraints | direct worker plus one schedule test | sleeping for delays |
| network | MockWebServer request assertions | interface mocks for trivial cases | no error/timeout tests |
| screenshots | reviewed goldens | tolerances documented | auto-update goldens |
| E2E | critical paths only | nightly broad suite | every branch as E2E |
| flakes | owner + expiry | temporary quarantine | ignored forever |
| coverage | risk map | team threshold | vanity percentage |

### One-page senior summary
- Choose the smallest test that exercises the risk; do not pay device cost for pure logic.
- A fake is a behavioral substitute, not just a cheap mock. It must preserve contract semantics.
- Coroutine determinism requires structured concurrency and dispatcher injection.
- A hot stream test must account for current/replayed state; a cold stream test must account for restart per collector.
- Robolectric is a fast shadowed framework, not an emulator.
- Espresso synchronizes only with what it can see: main looper, old AsyncTask, and registered idling resources.
- Compose semantics tests are also accessibility pressure; bad semantics make bad tests and bad UX.
- Hilt test failures are often graph/rule-order failures, not business-logic failures.
- Room migrations are user-data compatibility tests. Empty schema validation is insufficient.
- MockWebServer is preferred because it exercises the real Retrofit/OkHttp/converter stack.
- Screenshot tests protect visual API, especially in design systems, but they do not prove behavior or accessibility.
- E2E tests are high-value and high-cost; keep them rare, deterministic, and artifact-rich.
- Flakes are bugs. A retry without root-cause ownership is technical debt.
- Coverage is a flashlight, not a scoreboard.

---
## Closing testing mantra

- Name the risk before choosing the runner.
- Prefer a fake when behavior matters.
- Prefer virtual time when time matters.
- Prefer semantics when user meaning matters.
- Prefer screenshot tests when visual API matters.
- Prefer device tests when platform truth matters.
- Prefer fewer, clearer E2E tests over broad brittle journeys.
- Capture artifacts for every large-test failure.
- Treat flaky tests as production race reports.
- Treat migration tests as data-compatibility tests.
- Treat performance regressions as test failures when performance is a product feature.
- Treat coverage as a map, not a goal.

### Final quick-reference table
| If the risk is... | Start with... | Escalate to... |
|---|---|---|
| domain rule | JVM unit | mutation/property test |
| coroutine timing | runTest + Turbine | integration test |
| Android resources | Robolectric | device test |
| UI semantics | Compose/Espresso | accessibility audit |
| visual regression | screenshot | device screenshot/manual review |
| lifecycle/process | ActivityScenario/SavedState | instrumented process-death scenario |
| network protocol | MockWebServer | staging smoke |
| background constraints | WorkManager TestDriver | managed device |
| release performance | Macrobenchmark | Perfetto investigation |
| critical journey | focused E2E | Test Lab matrix |

---

### Last-mile reminder
- If a test fails without artifacts, improve observability before retrying.
- If a test passes without a meaningful assertion, improve the oracle before counting coverage.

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

## Worked feature spine: one screen, five tests

> A mature strategy is clearest when the same feature is tested at every layer. This Bookmarks feature has a Compose screen, ViewModel, repository, Room DAO, and Retrofit API. Each test buys different confidence; duplicated assertions are a smell.

```mermaid
flowchart LR
  UI[BookmarksScreen] --> VM[BookmarksViewModel]
  VM --> Repo[BookmarksRepository]
  Repo --> Dao[BookmarkDao]
  Repo --> Api[BookmarksApi]
  Api --> Server[MockWebServer / backend]
```

```kotlin
data class BookmarkEntity(@PrimaryKey val id: String, val title: String, val updatedAtMillis: Long)
data class BookmarkDto(val id: String, val title: String, val updatedAtMillis: Long)
data class Bookmark(val id: String, val title: String)

@Dao
interface BookmarkDao {
    @Query("SELECT * FROM bookmarks ORDER BY updatedAtMillis DESC")
    fun observeBookmarks(): Flow<List<BookmarkEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsertAll(items: List<BookmarkEntity>)
}

interface BookmarksApi { @GET("/v1/bookmarks") suspend fun bookmarks(): List<BookmarkDto> }

class BookmarksRepository(
    private val dao: BookmarkDao,
    private val api: BookmarksApi,
    private val io: CoroutineDispatcher,
) {
    fun observeBookmarks(): Flow<List<Bookmark>> = dao.observeBookmarks()
        .map { rows -> rows.map { Bookmark(it.id, it.title) } }

    suspend fun refresh() = withContext(io) {
        dao.upsertAll(api.bookmarks().map { BookmarkEntity(it.id, it.title, it.updatedAtMillis) })
    }
}

sealed interface BookmarksUiState {
    data object Loading : BookmarksUiState
    data class Content(val items: List<Bookmark>) : BookmarksUiState
    data class Error(val message: String) : BookmarksUiState
}
```

### Test 1 — ViewModel unit test with MainDispatcherRule + Turbine

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class BookmarksViewModelTest {
    @get:Rule val main = MainDispatcherRule()

    private class FakeRepository : BookmarksRepositoryContract {
        val rows = MutableStateFlow<List<Bookmark>>(emptyList())
        var refreshCalls = 0
        var refreshFailure: Throwable? = null
        override fun observeBookmarks(): Flow<List<Bookmark>> = rows
        override suspend fun refresh() { refreshCalls++; refreshFailure?.let { throw it } }
    }

    @Test fun emitsLoadingThenContentAndRefreshes() = runTest {
        val repo = FakeRepository()
        val vm = BookmarksViewModel(repo, StandardTestDispatcher(testScheduler))

        vm.uiState.test {
            assertThat(awaitItem()).isEqualTo(BookmarksUiState.Loading)
            repo.rows.value = listOf(Bookmark("r8", "R8 analyzer"))
            assertThat(awaitItem()).isEqualTo(BookmarksUiState.Content(listOf(Bookmark("r8", "R8 analyzer"))))
            vm.refresh()
            advanceUntilIdle()
            assertThat(repo.refreshCalls).isEqualTo(1)
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

**What this proves:** ViewModel state mapping, initial state, refresh trigger, virtual-time ownership. It does **not** prove SQL, Retrofit, or pixels.

### Test 2 — Repository test with fake DAO and fake API

```kotlin
class FakeBookmarkDao : BookmarkDao {
    val rows = MutableStateFlow<List<BookmarkEntity>>(emptyList())
    override fun observeBookmarks(): Flow<List<BookmarkEntity>> = rows
    override suspend fun upsertAll(items: List<BookmarkEntity>) { rows.value = items }
}

class FakeBookmarksApi(private val result: List<BookmarkDto>) : BookmarksApi {
    override suspend fun bookmarks(): List<BookmarkDto> = result
}

@Test fun refreshStoresRemoteBookmarksInDao() = runTest {
    val dao = FakeBookmarkDao()
    val api = FakeBookmarksApi(listOf(BookmarkDto("r8", "R8 analyzer", 20)))
    val repo = BookmarksRepository(dao, api, StandardTestDispatcher(testScheduler))

    repo.refresh()
    advanceUntilIdle()

    assertThat(dao.rows.value).containsExactly(BookmarkEntity("r8", "R8 analyzer", 20))
}
```

**What this proves:** repository orchestration and mapping. It intentionally avoids Room because SQL correctness belongs in the DAO test.

### Test 3 — DAO test with in-memory Room

```kotlin
@RunWith(AndroidJUnit4::class)
class BookmarkDaoTest {
    private lateinit var db: AppDatabase
    private lateinit var dao: BookmarkDao

    @Before fun createDb() {
        db = Room.inMemoryDatabaseBuilder(ApplicationProvider.getApplicationContext(), AppDatabase::class.java)
            .allowMainThreadQueries()
            .build()
        dao = db.bookmarkDao()
    }

    @After fun closeDb() = db.close()

    @Test fun observeBookmarksOrdersNewestFirstAndReplacesById() = runTest {
        dao.upsertAll(listOf(
            BookmarkEntity("old", "Old", 1),
            BookmarkEntity("new", "New", 2),
        ))
        dao.upsertAll(listOf(BookmarkEntity("old", "Old updated", 3)))

        dao.observeBookmarks().test {
            val rows = awaitItem()
            assertThat(rows.map { it.id }).containsExactly("old", "new").inOrder()
            assertThat(rows.first().title).isEqualTo("Old updated")
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

**What this proves:** generated DAO, SQL ordering, conflict replacement, and Room invalidation. It does not prove network refresh.

### Test 4 — API test with MockWebServer

```kotlin
class BookmarksApiTest {
    private val server = MockWebServer()

    @After fun tearDown() = server.shutdown()

    @Test fun parsesBookmarksAndSendsAuthHeader() = runTest {
        server.enqueue(MockResponse().setResponseCode(200).setBody("""
            [{"id":"r8","title":"R8 analyzer","updatedAtMillis":20}]
        """.trimIndent()))

        val client = OkHttpClient.Builder().addInterceptor { chain ->
            chain.proceed(chain.request().newBuilder().header("Authorization", "Bearer test").build())
        }.build()
        val api = Retrofit.Builder()
            .baseUrl(server.url("/"))
            .client(client)
            .addConverterFactory(MoshiConverterFactory.create())
            .build()
            .create(BookmarksApi::class.java)

        assertThat(api.bookmarks().single().title).isEqualTo("R8 analyzer")
        val request = server.takeRequest()
        assertThat(request.path).isEqualTo("/v1/bookmarks")
        assertThat(request.getHeader("Authorization")).isEqualTo("Bearer test")
    }
}
```

**What this proves:** Retrofit path, OkHttp interceptor, converter, and request shape. It does not prove production DNS, TLS, CDN, or backend data.

### Test 5 — Compose UI test

```kotlin
@get:Rule val compose = createComposeRule()

@Test fun bookmarksScreenShowsContentAndRefreshAction() {
    var refreshCalls = 0
    compose.setContent {
        BookmarksScreen(
            state = BookmarksUiState.Content(listOf(Bookmark("r8", "R8 analyzer"))),
            onRefresh = { refreshCalls++ },
        )
    }

    compose.onNodeWithText("R8 analyzer").assertIsDisplayed()
    compose.onNodeWithContentDescription("Refresh bookmarks").performClick()
    assertThat(refreshCalls).isEqualTo(1)
}
```

| Layer | Test style | Proves | Does not prove |
|---|---|---|---|
| ViewModel | JVM + Turbine | state/coroutine behavior | SQL/HTTP/UI pixels |
| Repository | fakes | orchestration/mapping | SQL syntax |
| DAO | Room in-memory | generated SQL/invalidation | network |
| API | MockWebServer | path/headers/converters | real internet |
| Compose | semantics | user-visible behavior | repository correctness |

---

## Test doubles, decided: fake vs mock vs stub vs spy vs real

| Collaborator | Prefer | Why | Example |
|---|---|---|---|
| repository feeding UI state | fake | state stream is the contract | `MutableStateFlow` fake |
| analytics logger | mock | outbound call is the contract | verify event name/properties |
| Retrofit API | real Retrofit + MockWebServer | request/converter behavior matters | assert `RecordedRequest` |
| Room DAO | real Room | generated SQL matters | in-memory database |
| clock | fake | deterministic time | `Clock.fixed(...)` |
| random/UUID | stub/fake | deterministic IDs | `FakeIdGenerator` |
| image loader | fake | avoid network/bitmaps | static painter |
| WorkManager | real test WorkManager | constraints and state matter | `WorkManagerTestInitHelper` |
| legacy static singleton | temporary static mock | no seam exists | migrate to injected seam |

```kotlin
@Test fun brittleMockTest() = runTest {
    val repo = mockk<BookmarksRepositoryContract>()
    every { repo.observeBookmarks() } returns flowOf(listOf(Bookmark("r8", "R8")))
    coEvery { repo.refresh() } returns Unit
    val vm = BookmarksViewModel(repo, StandardTestDispatcher(testScheduler))
    vm.refresh(); advanceUntilIdle()
    coVerify(exactly = 1) { repo.refresh() } // brittle: call count is not user behavior
}

@Test fun robustFakeTest() = runTest {
    val repo = FakeBookmarksRepository()
    val vm = BookmarksViewModel(repo, StandardTestDispatcher(testScheduler))
    vm.uiState.test {
        repo.rows.value = listOf(Bookmark("r8", "R8"))
        assertThat(awaitItem()).isAnyOf(BookmarksUiState.Loading, BookmarksUiState.Content(listOf(Bookmark("r8", "R8"))))
        cancelAndIgnoreRemainingEvents()
    }
}
```

---
## Operational playbooks added after the feature spine

### Robolectric internals: shadow mechanism precisely
| Mechanism | What happens | Divergence risk |
|---|---|---|
| sandbox classloader | Robolectric loads instrumented Android/framework classes through a sandbox | classloading differs from device boot classpath |
| `@Implements` | shadow class declares which Android class it shadows | shadow coverage may be partial |
| `@Implementation` | method body used instead of framework/native behavior | native/system behavior may be approximated |
| `@Config(sdk=)` | selects an `android-all` SDK jar and behavior set | one SDK pass does not prove all devices |
| shadow state | JVM objects store framework-like state | no real system_server/Binder/GPU |

A classic false confidence case is notification, permission, graphics, or WebView behavior: Robolectric may model the public API enough for unit logic, but the real device path crosses Binder services, OEM code, GPU renderer, or package manager state. Use Robolectric for medium tests and keep device smoke tests for platform truth.

### Espresso synchronization engine: practical model
| Step | Engine behavior | Your responsibility |
|---|---|---|
| 1 | wait for main looper idle | do not block main thread |
| 2 | query registered `IdlingResource`s | register real async sources if needed |
| 3 | resolve matcher in View hierarchy | make matchers unique and visible |
| 4 | execute `ViewAction` on main thread | satisfy action constraints |
| 5 | wait again before assertion | expose post-action async work |

Coroutines are invisible because a coroutine scheduled on `Dispatchers.IO` or a custom dispatcher is not automatically represented as an Espresso idling resource. Prefer injecting test dispatchers and fakes for app-owned async work. Use `CountingIdlingResource` when you genuinely cross a real async boundary that the UI test must observe, such as a debug-wrapped repository load.

### Hard-things code snippets
```kotlin
@Test fun notificationPermissionDialog() {
    assumeTrue(Build.VERSION.SDK_INT >= 33)
    ActivityScenario.launch(MainActivity::class.java)
    onView(withText("Enable notifications")).perform(click())
    UiDevice.getInstance(InstrumentationRegistry.getInstrumentation())
        .findObject(UiSelector().textMatches("(?i)Allow"))
        .click()
    onView(withText("Notifications enabled")).check(matches(isDisplayed()))
}

@Test fun savedStateHandleRestoresSelectedTopic() {
    val handle = SavedStateHandle(mapOf("topicId" to "android"))
    val vm = TopicViewModel(handle, fakeRepository)
    vm.selectTopic("gradle")
    val restored = TopicViewModel(SavedStateHandle(mapOf("topicId" to handle["topicId"])), fakeRepository)
    assertThat(restored.state.value.selectedTopicId).isEqualTo("gradle")
}

@Test fun tokenRefresh401ThenRetry() = runTest {
    server.enqueue(MockResponse().setResponseCode(401))
    server.enqueue(MockResponse().setResponseCode(200).setBody("{\"access_token\":\"new\"}"))
    server.enqueue(MockResponse().setResponseCode(200).setBody("[]"))
    api.news()
    assertThat(server.takeRequest().getHeader("Authorization")).isEqualTo("Bearer old")
    assertThat(server.takeRequest().path).isEqualTo("/oauth/token")
    assertThat(server.takeRequest().getHeader("Authorization")).isEqualTo("Bearer new")
}
```

### Flaky-test symptom table
| Symptom | Likely cause | Fix |
|---|---|---|
| fails only in CI | resource starvation/timing | collect artifacts, reduce parallelism, remove sleeps |
| passes alone, fails in suite | shared state/order dependency | fresh DB/DataStore/fakes; randomize order |
| Compose node sometimes missing | async state not controlled | fake data, `waitForIdle`, semantics dump |
| Espresso races network | missing idling/fake | inject fake or CountingIdlingResource |
| coroutine test timeout | dispatcher leakage | inject shared `TestCoroutineScheduler` |
| screenshot tiny diffs | fonts/AA/API/density | pin renderer, review threshold |
| E2E login flakes | shared backend account | seeded unique data or hermetic fake |
| WorkManager stuck | constraints/delay unmet | `TestDriver` |
| permission test flakes | system dialog text/device | UiAutomator selector + API assumptions |
| singleton state leak | un-reset global | reset rule or remove singleton |

**Quarantine strategy:** quarantine only with owner, linked issue, failure artifacts, flake rate, and expiry date. Re-run suspected flakes 30–100 times on the same device/runner to estimate rate; do not hide them behind infinite retries.

### Screenshot operations and CI budgets
| Topic | Recommendation |
|---|---|
| golden storage | checked in near screenshot tests or owned snapshot directory |
| review | visual owner/design reviewer approves diffs |
| false diffs | pin fonts, renderer, density, API, locale |
| tolerance | tiny and documented; exact for icons when possible |
| tool status | AGP screenshotTest is Google-backed; Paparazzi/Roborazzi are community projects |
| Backpack reference | `D:\Repos\backpack-android` gates design-system components with snapshot/state/theme/RTL expectations |
| PR budget | fast JVM + changed screenshots, ideally under 15–25 min |
| nightly | broad device/Test Lab/mutation/E2E, not every PR |
| release | minified artifact, macrobenchmark, critical journey, Play-like install |

### Coverage and mutation example
```kotlin
fun discountPercent(member: Boolean, cents: Int): Int = if (member && cents >= 10_000) 10 else 0

@Test fun coveredButWeak() {
    discountPercent(member = true, cents = 20_000) // line covered, no oracle
}

@Test fun killsMutants() {
    assertThat(discountPercent(true, 9_999)).isEqualTo(0)   // kills >= to > mutant
    assertThat(discountPercent(true, 10_000)).isEqualTo(10)
    assertThat(discountPercent(false, 20_000)).isEqualTo(0) // kills && to || mutant
}
```

JaCoCo/Kover measure executed bytecode/lines/branches; they do not know whether assertions are meaningful. Mutation testing changes behavior and checks whether tests fail, which is why it is a stronger signal for pure JVM policy code.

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

















