# 17 · Testing

> You change one line, and something you did not touch stops working. A test is a small program that uses your code, compares the result with what you expected, and tells you when they differ. This chapter takes one small feature and tests it in four ways, from a function that takes a millisecond to an app on a real Android system, and shows what each kind can and cannot catch.

You need Kotlin classes and lambdas (chapter 01), `suspend`, `launch` and `StateFlow` (chapter 03), and what a `ViewModel` and a composable are (chapters 07 and 04). From chapter 16 you need only that `./gradlew` runs tasks.

1. **Start here:** [one feature, tested four ways](#-beginner-mental-model--60-second-intuition), with the failures you would really see, how to choose, and a test that fails only at night.
2. **Fast tests on your computer:** [JVM unit tests](#jvm-unit-testing) · [Fakes and mocks](#test-doubles) · [Coroutines and Flow](#testing-coroutines--flow)
3. **Tests that need Android:** [Robolectric](#robolectric) · [Compose](#compose-testing) · [Instrumented tests](#instrumented-tests) · [Espresso](#espresso) · [Hilt](#hilt-in-tests)
4. **Real parts of an app:** [Database, network, background work](#testing-subsystems) · [One feature, five tests](#one-feature-five-tests) · [Screenshots](#screenshot--snapshot-testing)
5. **Choosing and trusting tests:** [Strategy](#testing-strategy-on-android) · [Flaky tests](#flaky-test-triage) · [Coverage](#coverage--quality-gates) · [Anti-patterns](#anti-patterns)
6. **Whole app and automation:** [End-to-end and device farms](#e2e--device-farms) · [Benchmarks and leaks](#benchmarks--leak-detection-as-tests) · [CI strategy](#ci-test-strategy)
7. **Test yourself:** [Exercises](#exercises)

For looking things up later: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1, then subsections 1 to 3 of parts 2 to 4, *Strategy* and *Flaky tests*, and the exercises. Read Espresso only if your app has XML screens, and Hilt only if it uses Hilt. Part 6 is for when a team depends on your tests.

Checked in December 2026 with JUnit 4.13.2, coroutines-test 1.11.0, Turbine 1.2.1, Truth 1.4.5, Robolectric 4.18.1 and Compose 1.13.1 (BOM 2026.12.00). The tests in part 1 were run, both passing and deliberately broken, and the failure texts are copied from those runs. The device test ran on an Android 16 (API 36) emulator. Other samples were compared with the documentation but not run, unless the text says so.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

The feature is a list of saved bookmarks. The screen says how many there are, and each has a *Remove* button. We test it from the smallest part outwards.

### Level 1: one function

The screen shows a label. This function makes it:

```kotlin
fun countLabel(count: Int): String = when (count) {
    0 -> "No bookmarks yet"
    1 -> "1 bookmark"
    else -> "$count bookmarks"
}
```

A new project already has JUnit. Add Truth, which has clearer messages, to `app/build.gradle.kts`:

```kotlin
dependencies {
    testImplementation("junit:junit:4.13.2")
    testImplementation("com.google.truth:truth:1.4.5")
}
```

The test goes in `app/src/test/java/…/CountLabelTest.kt`, in the same package as the function:

```kotlin
import com.google.common.truth.Truth.assertThat
import org.junit.Test

class CountLabelTest {
    @Test fun `an empty list says so`() {
        assertThat(countLabel(0)).isEqualTo("No bookmarks yet")
    }

    @Test fun `one bookmark is singular`() {
        assertThat(countLabel(1)).isEqualTo("1 bookmark")
    }

    @Test fun `several bookmarks are plural`() {
        assertThat(countLabel(7)).isEqualTo("7 bookmarks")
    }
}
```

`@Test` marks a function that the test library, **JUnit**, should run. `assertThat(...).isEqualTo(...)` comes from a library called Truth. It does nothing if the two values are equal and fails the test if they are not. That line is the **assertion**, and without one a test proves nothing. Names in backticks may contain spaces, so a list of tests reads like a description of the feature.

Run it with the green arrow beside the class, or in a terminal:

```bash
./gradlew :app:testDebugUnitTest --tests "*CountLabelTest"
```

The three tests together took 2 milliseconds. Now see what a failure looks like. Delete the line `1 -> "1 bookmark"` and run again:

```text
CountLabelTest > one bookmark is singular FAILED

value of: countLabel(...)
expected: 1 bookmark
but was : 1 bookmarks
    at com.example.bookmarks.CountLabelTest.one bookmark is singular(CountLabelTest.kt:12)
```

The name says which rule was broken, the two values say how, and the last line says where. Breaking the code on purpose is a good habit: a test that has never failed may not be able to.

### Level 2: a ViewModel

The next part has state and does work in the background:

```kotlin
data class Bookmark(val id: String, val title: String)

sealed interface BookmarksUiState {
    data object Loading : BookmarksUiState
    data class Content(val items: List<Bookmark>) : BookmarksUiState
}

interface BookmarksRepository {
    fun observe(): Flow<List<Bookmark>>
    suspend fun remove(id: String)
}

class BookmarksViewModel(private val repository: BookmarksRepository) : ViewModel() {
    val uiState: StateFlow<BookmarksUiState> = repository.observe()
        .map { BookmarksUiState.Content(it) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), BookmarksUiState.Loading)

    fun onRemove(id: String) {
        viewModelScope.launch { repository.remove(id) }
    }
}
```

In the app, the repository uses a database and a server. A test wants neither. Because the ViewModel asks for an *interface*, you can give it something simpler that behaves in the same way:

```kotlin
class FakeBookmarksRepository(initial: List<Bookmark> = emptyList()) : BookmarksRepository {
    private val rows = MutableStateFlow(initial)
    override fun observe(): Flow<List<Bookmark>> = rows
    override suspend fun remove(id: String) {
        rows.update { list -> list.filterNot { it.id == id } }
    }
}
```

This is a **fake**: a small working version that keeps its data in memory. The test uses it, does what the user would do, and looks at the state that the screen would receive:

```kotlin
class BookmarksViewModelTest {
    @get:Rule val mainDispatcherRule = MainDispatcherRule()

    @Test fun `removing a bookmark takes it off the list`() = runTest {
        val viewModel = BookmarksViewModel(
            FakeBookmarksRepository(listOf(Bookmark("r8", "R8 guide"), Bookmark("ksp", "KSP guide"))),
        )

        viewModel.uiState.test {
            assertThat(awaitItem()).isEqualTo(BookmarksUiState.Loading)
            assertThat((awaitItem() as BookmarksUiState.Content).items).hasSize(2)

            viewModel.onRemove("r8")

            assertThat(awaitItem())
                .isEqualTo(BookmarksUiState.Content(listOf(Bookmark("ksp", "KSP guide"))))
        }
    }
}
```

Three helpers appear here. They need `testImplementation("org.jetbrains.kotlinx:kotlinx-coroutines-test:1.11.0")` and `testImplementation("app.cash.turbine:turbine:1.2.1")`. `runTest` runs a test that contains coroutines and uses a pretend clock, so waiting costs no time. `test { }` and `awaitItem()` come from a library called Turbine: they collect a `Flow` and hand you its values one by one. `MainDispatcherRule` is ten lines of your own, shown in [Testing coroutines](#testing-coroutines--flow). It is needed because `viewModelScope` works on Android's main thread, and your computer has none.

If `onRemove` does nothing, the third value never comes:

```text
BookmarksViewModelTest > removing a bookmark takes it off the list FAILED

app.cash.turbine.TurbineAssertionError: No value produced in 3s
```

This message is less direct than the first. It says that the state did not change; you have to conclude that nothing was removed.

### Level 3: the screen, on your computer

The ViewModel can be right while the button is connected to the wrong thing. A Compose test puts the screen up, finds things by the text a user reads, and taps them:

```kotlin
@RunWith(AndroidJUnit4::class)
class BookmarksScreenTest {
    @get:Rule val composeRule = createComposeRule()

    @Test fun `tapping Remove reports the right bookmark`() {
        val removed = mutableListOf<String>()
        composeRule.setContent {
            BookmarksScreen(
                state = BookmarksUiState.Content(listOf(Bookmark("r8", "R8 guide"))),
                onRemove = { removed += it },
            )
        }

        composeRule.onNodeWithText("1 bookmark").assertIsDisplayed()
        composeRule.onNodeWithText("Remove R8 guide").performClick()

        assertThat(removed).containsExactly("r8")
    }
}
```

There is no database, no ViewModel and no phone. A library called **Robolectric** runs Android's own code on your computer. Suppose the button passes the title and not the id. Both are texts, so the compiler is satisfied. The test is not:

```text
value of: iterable.onlyElement()
expected: r8
but was : R8 guide
```

You will also meet the message for something that is not on the screen, here after looking for a button called "Delete":

```text
java.lang.AssertionError: Failed to inject touch input.
Reason: Expected exactly '1' node but could not find any node that satisfies:
(Text + InputText + EditableText contains 'Delete R8 guide' (ignoreCase: false))
```

The test itself took half a second. Starting Android on the computer took 18 seconds the first time, including a download.

### Level 4: the app, on Android

Robolectric is not a phone. Whether the real app starts, whether the manifest is right, and whether the screen survives being rebuilt are questions for a real Android system. Such a test goes in `src/androidTest`. It is packed into an app of its own and installed beside yours:

```kotlin
@RunWith(AndroidJUnit4::class)
class MainActivityTest {
    @get:Rule val composeRule = createAndroidComposeRule<MainActivity>()

    @Test fun savedBookmarksAreShownWhenTheAppOpens() {
        composeRule.onNodeWithText("R8 guide").assertIsDisplayed()
    }

    @Test fun bookmarkSurvivesRecreation() {
        composeRule.activityRule.scenario.recreate()
        composeRule.onNodeWithText("1 bookmark").assertIsDisplayed()
    }
}
```

`./gradlew :app:connectedDebugAndroidTest` builds, installs and runs it on whatever device is connected. On the emulator, the runner printed:

```text
com.example.bookmarks.MainActivityTest:..
Time: 2.995
OK (2 tests)
```

Three seconds for two tests, after the emulator had started and both apps were installed. Those take a minute or more.

### What to test, and where

Each level costs more than the one before and sees something new. So ask two questions about a possible mistake: *how bad would it be if users found it?* and *what is the cheapest level that could show it?*

| Mistake | Cheapest level that shows it |
|---|---|
| "1 bookmarks" | 1: a function |
| Removing does not change the list | 2: ViewModel with a fake |
| The button removes the wrong bookmark | 3: the screen on your computer |
| The query returns old bookmarks first | A test with a real database ([subsystems](#testing-subsystems)) |
| The server's answer has a missing field | A test with a real HTTP exchange ([subsystems](#testing-subsystems)) |
| The label is cut off when the user chooses large text | A picture comparison ([screenshots](#screenshot--snapshot-testing)) |
| The shrunk release crashes when it opens | 4: the app on a device, in a [variant shrunk like the release](#instrumented-tests) |

For a new feature, that gives a routine. Test every rule with a decision in it (`if`, `when`, a calculation) at level 1 or 2. Add one test at level 3 for each action of the screen. Add a test at level 4 only for what needs Android itself, or for the one or two journeys whose failure would cost you customers, such as paying. Do not test what cannot go wrong, such as a `data class`, or what is not yours, such as Compose drawing a `Text`. And when a bug is reported, first write a test that shows it, then repair it.

Resist testing the same rule at every level. If "1 bookmark" is checked in four places, changing the text breaks four tests, and none of them tells you more than the first.

### A test that fails only at night

The app marks what was saved today:

```kotlin
fun savedLabel(savedOn: LocalDate): String =
    if (savedOn == LocalDate.now()) "Saved today" else "Saved on $savedOn"

@Test fun `a bookmark saved now says today`() {
    val savedOn = LocalDate.now(ZoneOffset.UTC)        // the server stores UTC dates
    assertThat(savedLabel(savedOn)).isEqualTo("Saved today")
}
```

On the build server it always passes. On your laptop in India it passes all day and fails if you work after midnight. This is a **flaky** test: the code has not changed, but the result does. It is tempting to run it again in the morning and move on.

Look for what is different between the two runs. It is an input that the test does not mention: the time, and the time zone. Name it, and you can choose it:

```kotlin
fun savedLabel(savedOn: LocalDate, clock: Clock = Clock.systemDefaultZone()): String =
    if (savedOn == LocalDate.now(clock)) "Saved today" else "Saved on $savedOn"

@Test fun `a bookmark saved now says today, in India after midnight`() {
    val clock = Clock.fixed(Instant.parse("2026-12-27T20:00:00Z"), ZoneId.of("Asia/Kolkata"))
    assertThat(savedLabel(LocalDate.parse("2026-12-27"), clock)).isEqualTo("Saved today")
}
```

Now it fails every time, at noon as well:

```text
expected: Saved today
but was : Saved on 2026-12-27
```

At 20:00 UTC it is 01:30 on the 28th in India. The flaky test was right: users in India really saw the wrong label for five and a half hours each night. A stored date cannot be repaired afterwards, because the time of day is gone. So the app must store the moment and work out the user's date when it shows the label:

```kotlin
fun savedLabel(savedAt: Instant, clock: Clock = Clock.systemDefaultZone()): String {
    val savedOn = savedAt.atZone(clock.zone).toLocalDate()
    return if (savedOn == LocalDate.now(clock)) "Saved today" else "Saved on $savedOn"
}

@Test fun `saved now is today, also in India after midnight`() {
    val now = Instant.parse("2026-12-27T20:00:00Z")
    val clock = Clock.fixed(now, ZoneId.of("Asia/Kolkata"))

    assertThat(savedLabel(now, clock)).isEqualTo("Saved today")
    assertThat(savedLabel(now.minus(Duration.ofHours(2)), clock)).isEqualTo("Saved on 2026-12-27")
}
```

The second line checks the other side: two hours earlier it was still 23:30 on the 27th in India, so that is yesterday. This is why you should not simply repeat a flaky test until it passes. Find the hidden input first. Often the fault is in the test, but sometimes it is the only witness of a real bug.

### The whole model

| You saw | Its name | What to read for more |
|---|---|---|
| Tests in `src/test` that run in milliseconds | JVM unit test | [JVM unit testing](#jvm-unit-testing) |
| `FakeBookmarksRepository` | fake, a kind of test double | [Test doubles](#test-doubles) |
| `runTest`, the pretend clock | virtual time | [Coroutines and Flow](#testing-coroutines--flow) |
| Android on your computer | Robolectric | [Robolectric](#robolectric) |
| Finding things by their text | semantics | [Compose testing](#compose-testing) |
| Tests in `src/androidTest` | instrumented test | [Instrumented tests](#instrumented-tests) |
| Passing by day, failing at night | flaky test | [Flaky test triage](#flaky-test-triage) |

---

## JVM unit testing

### 1 · In one line
A JVM unit test runs your Kotlin directly on your computer, with no Android at all, so hundreds of them finish in a second or two.

### 2 · The problem it solves
Most mistakes in an app have nothing to do with Android. A page starts one item too late, money is rounded with `Float`, a `when` forgets a case, an error from the server becomes the wrong message. To look for them on a phone you would build, install, sign in and tap through the app each time. So people look once, and never again after later changes.

Kotlin for Android is compiled to bytecode for the Java virtual machine (JVM), and your computer has one. So the same class can run there. Level 1 in the opening was such a test.

### 3 · Example
When a rule has many cases, do not copy the test. JUnit's `Parameterized` runner calls one test with each row of a list. (Turn to `MockK`, a library that makes stand-ins for other objects, in the next section. Here it only checks whether an error was reported.)

```kotlin
@RunWith(Parameterized::class)
class BookmarkTitleTruncationTest(
    private val input: String,
    private val maxChars: Int,
    private val expected: String,
) {
    companion object {
        @JvmStatic
        @Parameters(name = "{index}: truncate(\"{0}\", {1}) = \"{2}\"")
        fun cases(): List<Array<Any>> = listOf(
            arrayOf("R8", 10, "R8"),                       // shorter than limit
            arrayOf("R8 configuration", 10, "R8 config…"), // exact ellipsis budget
            arrayOf("", 10, ""),                           // empty
            arrayOf("👩‍💻 profiling", 4, "👩‍💻 p…"),          // one visible character made of several code points must not be cut
        )
    }

    @Test fun truncatesWithoutSplittingGraphemeClusters() {
        assertThat(truncateTitle(input, maxChars)).isEqualTo(expected)
    }
}

class SyncErrorMapperTest {
    // relaxUnitFun: functions that return nothing may be called without preparation.
    // Any other call that the test did not prepare for still fails.
    private val crashReporter = mockk<CrashReporter>(relaxUnitFun = true)
    private val mapper = SyncErrorMapper(crashReporter)

    @Test fun mapsHttp401ToReauthenticateAndDoesNotReportIt() {
        val throwable = HttpException(Response.error<Unit>(401, "".toResponseBody()))

        val state = mapper.map(throwable)

        assertThat(state).isEqualTo(SyncError.Reauthenticate)
        verify(exactly = 0) { crashReporter.record(any()) } // expected errors are not crashes
    }

    @Test fun mapsUnknownThrowableToGenericErrorAndReportsIt() {
        val slot = slot<Throwable>()
        val boom = IllegalStateException("cache corrupted")

        assertThat(mapper.map(boom)).isEqualTo(SyncError.Unknown)

        verify { crashReporter.record(capture(slot)) }
        assertThat(slot.captured).hasMessageThat().contains("cache corrupted")
    }
}
```

| Library | Strength | Android caveat |
|---|---|---|
| JUnit 4 | The only runner `AndroidJUnitRunner` speaks natively | Rules-based extensibility, no `@Nested` |
| JUnit 5 | `@ParameterizedTest`, `@Nested`, extensions | Instrumented support needs a community bridge |
| Truth | Best failure messages; used throughout Google's Android samples | Fewer exotic matchers than AssertJ |
| AssertJ | Widest fluent API | JVM-focused; no Android-specific subjects |
| Kotest | Kotlin DSL, property testing, data-driven specs | Its own runner; verify discovery under AGP before adopting |
| MockK | Kotlin-native, `coEvery`/`coVerify`, object/static mocking | Static/object mocking leaks per JVM fork |
| Mockito + mockito-kotlin | Mature, huge ecosystem | Inline mock maker's JVM agent is unavailable on device |

### 4 · Why it was designed this way
**JUnit 4 is the Android baseline for a structural reason, not inertia.** `AndroidJUnitRunner` extends `android.app.Instrumentation` and drives tests through JUnit 4's `JUnitCore`/`RunnerBuilder` API. JUnit 5, and JUnit 6 after it (6.1.3 in December 2026, which needs Java 17), use a different way of starting tests, which Android's runner does not support. So:

- **JVM tests (`src/test`)**: JUnit 4, 5 or 6, freely — Gradle's `Test` task supports both (`useJUnitPlatform()`).
- **Instrumented tests (`src/androidTest`)**: JUnit 4 by default. JUnit 5 on device requires a community bridge (Mannodermaus' `android-junit5` plugin plus its instrumentation artifacts) that packages the JUnit Platform onto the device. It works, and it is one more moving part that can lag an AGP release.

Assertion libraries diverged for equally concrete reasons: **Truth** (Google) optimises failure-message quality and is what the Android docs and samples use; **AssertJ** has the broadest fluent API on the JVM; **Kotest** brings a Kotlin DSL plus property-based testing but has its own runner, which interacts with AGP's test discovery.

### 5 · 🏗️ How it works internally
Gradle's `Test` task forks one or more JVMs (`maxParallelForks`, default 1; `forkEvery`, default 0 = never restart) and runs a JUnit runner in each. The test classpath contains your `debug` classes, the unit-test classes, and a version of `android.jar` without working code. Android's classes are there so that your code compiles, but calling one fails:

```text
java.lang.RuntimeException: Method isEmpty in android.text.TextUtils not mocked.
See https://developer.android.com/r/studio-ui/build/not-mocked for details.
```

(The jar in the SDK itself throws `Stub!`; AGP replaces it for tests with one that has this clearer message.) `isReturnDefaultValues = true` makes the methods return `0`, `null` or `false` instead. That removes the message, not the problem.

`@RunWith(Parameterized::class)` works by building one `Runner` per parameter tuple from a `@Parameters`-annotated static method, so each tuple becomes a separately-reported test — which is why the `name = "{0}"` template matters for readable CI output.

MockK's `slot<T>()` is a mutable capture cell; `capture(slot)` registers a matcher that writes the argument into the cell when the call happens, which is why you read `slot.captured` *after* the call, not before.

### 6 · ⚠️ Caveats & gotchas
- **Locale data differs between your computer and a phone, and that is a real, recurring bug class.** `NumberFormat`, `DateTimeFormatter`, and collation use the tables that ship with the *JDK* on the JVM, and the *device's* ICU library on Android. Currency symbols, spacing (`₹1,299.00` vs `₹ 1,299.00`), and era names have all changed across API levels. Assert on your own formatting contract, or run locale-sensitive formatting tests on Robolectric/device, not just the JVM.
- **Default locale and time zone leak from the machine.** Pin them in `testOptions` ([shown in the strategy section](#testing-strategy-on-android)) or in a `@Before`.
- **`mockkStatic`/`mockkObject` without `unmockkAll()`** contaminate every later test in the same fork. `forkEvery = 1` hides the symptom at a large time cost; unmocking fixes the cause.
- **`Dispatchers.Main` does not exist on the JVM.** Using it directly fails with `Dispatchers.Main was accessed when the platform dispatcher was absent and the test dispatcher was unset`. `viewModelScope` is more dangerous, because it does *not* fail: since Lifecycle 2.8 it falls back to a background thread. A test without `MainDispatcherRule` then runs on two threads at once and may check the result too early. [Testing coroutines](#testing-coroutines--flow) shows the rule.
- **`assertEquals` on `Double`/`Float` without a delta** is a latent flake as soon as the computation changes shape. Use `Truth`'s `isWithin(...).of(...)`, or better, `BigDecimal`/integer minor units for money.
- **JUnit 4 gives no ordering guarantee** (methods are sorted by the hash code of their names: always the same order, but not a meaningful one). Any test that depends on another test's side effects is already broken.

### 7 · 🧠 Misconceptions
- *"Unit test means no Android at all."* It means one behavioural scope. `src/test` vs `src/androidTest` is a *runtime* decision.
- *"JUnit 5 is the modern default on Android."* For JVM tests, adopt freely; for instrumented tests, JUnit 4 remains the supported path.
- *"`@Test(expected = X::class)` is fine."* It passes if the exception comes from *anywhere* in the method, including setup. Use `assertFailsWith<X> { … }` / `assertThrows` and assert the message.
- *"Truth and AssertJ are interchangeable."* Mixing both in one module produces two `assertThat` imports and unreadable diffs on failure. Pick one per repository.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Milliseconds per test; whole suites finish before a device finishes booting | Zero framework fidelity — no resources, no `Looper`, no SQLite |
| Debuggable in-process with normal breakpoints | Locale and time-zone data differ from the device |
| No flake surface: no UI, no timing, no I/O | Encourages over-mocking if the architecture lacks seams |
| Trivially parallelisable (`maxParallelForks`) | Test classes in the same process share static state, so leftovers become order-dependent flakes. (Separate processes share nothing, but which class runs in which can change.) |
| Small memory footprint; runs on any CI runner | Cannot see anything Android-specific, including the bugs that reach users |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** put every deterministic decision — mapping, validation, state reduction, error classification — in `src/test` and keep it framework-free.

| Use a JVM unit test | Use something else | Why |
|---|---|---|
| Mappers, validators, reducers, error classification | — | Nothing else is cheaper |
| Coroutine/Flow ordering with injected dispatchers | — | Virtual time needs nothing from Android, so a device adds only cost |
| Anything needing `Context`, resources, `Looper` | Robolectric | Framework required |
| SQL, migrations, `WorkManager` constraints | Instrumented / Robolectric + library harness | Generated code and real SQLite matter |
| Rendering, permission dialogs, IPC | Instrumented test | The JVM cannot model them |
| Locale-formatted user-facing strings | Robolectric or device test | The JDK's locale data ≠ the device's |

### 10 · 🔍 How to observe it
- `./gradlew :feature:bookmarks:testDebugUnitTest --tests "*TruncationTest*"` for a single class.
- HTML report: `<module>/build/reports/tests/testDebugUnitTest/index.html`, including per-test timing to find the slow outliers that are secretly Robolectric or I/O tests.
- `./gradlew test --profile` to see whether the cost is JVM forking or the tests themselves.
- `-Dkotlinx.coroutines.debug` plus thread dumps when a JVM test hangs instead of failing.

### 11 · 📚 References
- <https://developer.android.com/training/testing/local-tests>
- <https://docs.junit.org/current/user-guide/>
- <https://truth.dev/>
- <https://assertj.github.io/doc/>
- <https://kotest.io/>

---

## Test doubles

### 1 · In one line
A test double stands in for something your code depends on, such as a server or a clock, so that a test is quick and always gives the same result.

### 2 · The problem it solves
The ViewModel in the opening needed a repository. The real one needs a database, a server, the current time and a background thread. A test with all of them is slow, needs a network, and fails when the server has a bad day.

So you hand in a replacement. There are two main kinds, and they check different things. A **fake** is a small working version; you check what came out. A **mock** is made by a library and records which functions were called; you check the calls. Many teams began by mocking everything. They ended with tests that failed whenever somebody renamed or combined two functions, although the app still worked, and that found few real bugs.

### 3 · Example
Here is the same behaviour tested both ways. A user follows a topic, and it should appear in the list of followed topics. First with a mock, made by the library MockK. `coVerify(exactly = 1)` means "this suspend function must have been called once":

🔴 **Brittle — asserts implementation**
```kotlin
interface FollowedTopicsStore {
    val followed: Flow<Set<String>>
    suspend fun setFollowed(topicId: String, followed: Boolean)
}

@Test fun followingTopicCallsStore() = runTest {
    val store = mockk<FollowedTopicsStore>(relaxed = true)
    every { store.followed } returns flowOf(emptySet())
    val viewModel = TopicsViewModel(store)

    viewModel.onFollowToggled("android", followed = true)
    advanceUntilIdle()

    // Passes today. Fails the day someone adds a batch API and routes
    // single toggles through setFollowedAll(mapOf(...)) — with identical behaviour.
    coVerify(exactly = 1) { store.setFollowed("android", true) }
}
```

🟢 **Robust — asserts behaviour**
```kotlin
class FakeFollowedTopicsStore(initial: Set<String> = emptySet()) : FollowedTopicsStore {
    private val state = MutableStateFlow(initial)
    override val followed: Flow<Set<String>> = state.asStateFlow()

    override suspend fun setFollowed(topicId: String, followed: Boolean) {
        failNextWrite?.let { failNextWrite = null; throw it }
        state.update { current -> if (followed) current + topicId else current - topicId }
    }

    // Only tests set this. It makes the error path reachable: the next write fails, once.
    var failNextWrite: Throwable? = null
}

@Test fun followingTopicMakesItAppearInFollowedSet() = runTest {
    val store = FakeFollowedTopicsStore()
    val viewModel = TopicsViewModel(store)

    viewModel.onFollowToggled("android", followed = true)
    advanceUntilIdle()

    // Survives any refactor that preserves the contract.
    assertThat(store.followed.first()).containsExactly("android")
}
```

The mock still has one honest use — an **outbound-only port** with no observable state:

```kotlin
@Test fun bookmarkingEmitsAnalyticsEventWithSource() = runTest {
    val analytics = mockk<AnalyticsLogger>(relaxUnitFun = true)
    val event = slot<AnalyticsEvent>()
    val viewModel = BookmarksViewModel(FakeBookmarksRepository(), analytics)

    viewModel.onBookmarkClicked(id = "r8", source = "search")
    advanceUntilIdle()

    verify { analytics.log(capture(event)) }
    assertThat(event.captured.name).isEqualTo("bookmark_added")
    assertThat(event.captured.properties["source"]).isEqualTo("search")
}
```
Here the outgoing call *is* the product requirement — the analytics contract says "this event, these properties" — so asserting the interaction is asserting the behaviour.

### 4 · Why it was designed this way
Google's guidance prefers fakes, for practical reasons.

- A **mock checks how**. `verify(repo).load()` writes down the present implementation. Split `load()` into `loadCached()` and `loadRemote()`, with the same result for the user, and the test fails. A test that fails without a bug teaches people to ignore tests.
- A **fake checks what**. It implements the same interface, so it still fits after the code inside has been rearranged, and every test that needs a repository can use it.
- A fake is written **once**, best by whoever owns the interface. It can be shared through a module for tests (`testFixtures` or `:testing`).

A fake has a cost: it is code, and it can be wrong. Keep it small. For an important one, run the *same* tests against the fake and the real thing; that is called a contract test.

### 5 · 🏗️ How it works internally
- **Mockito** (inline mock maker, the default since 5.x) attaches a **JVM instrumentation agent** and uses Byte Buddy to retransform loaded classes, which is how it mocks `final` classes and static methods. That machinery does not exist on Android's runtime, so on-device mocking uses `mockito-android`/`dexmaker`, which generates dex subclasses at runtime — slower and more limited.
- **MockK** generates proxies through its own `io.mockk.proxy` layer (Byte Buddy on the JVM, dexmaker on Android) and additionally rewrites objects/static scopes for `mockkObject`/`mockkStatic`. `coEvery`/`coVerify` exist because a `suspend` function compiles to a method with an extra `Continuation` parameter — MockK has to answer with a coroutine-aware stub rather than a plain return value.
- **A fake needs none of this.** It is a normal class the compiler checks. That is the whole efficiency argument: no bytecode generation, no agent, no reflection, no per-test proxy allocation, and stack traces that point at real code.

**Designing for testability** is the upstream half of the problem — a seam you did not create cannot be substituted:

| Hidden global | Injected seam | What becomes testable |
|---|---|---|
| `Dispatchers.IO` inside a repository | `CoroutineDispatcher` constructor parameter | Virtual time, deterministic ordering |
| `System.currentTimeMillis()` | `Clock` (`java.time.Clock` or your own) | Expiry, TTL, "was this yesterday?" logic |
| `UUID.randomUUID()`, `Random()` | ID/`Random` provider interface | Stable IDs in assertions and screenshots |
| `object AnalyticsSingleton` | `interface AnalyticsLogger` bound in DI | Verifying events without a network |
| `Retrofit.create()` inside a class | Constructor-injected API interface | Swapping in `MockWebServer` |
| `Locale.getDefault()` | Explicit `Locale` parameter | Parameterised locale tests |

### 6 · ⚠️ Caveats & gotchas
- **Relaxed mocks return silence.** `mockk(relaxed = true)` answers unstubbed calls with `0`, `""`, empty collections, and chained relaxed mocks. A repository that should have thrown returns an empty list, the UI renders "no results", and the test asserting "no crash" passes. Prefer strict mocks and stub deliberately.
- **`mockkStatic` / `mockkObject` are design smells.** They mutate global state for the whole JVM fork, so forgetting `unmockkAll()` in `@After` leaks into unrelated test classes — a classic "passes alone, fails in the suite" flake. Both exist to test code that never got a seam; the correct fix is usually the seam.
- **A fake can drift away from the real thing.** A fake database that returns rows in the order they were added will approve a broken `ORDER BY`. Keep fakes dumb, and put ordering/uniqueness/constraint claims in a real Room test.
- **`spyk`/`spy` copies or wraps depending on library and receiver.** MockK's `spyk(realObject)` creates a copy for some shapes; mutations you make on the original may not be visible through the spy. Debugging that is rarely worth the time saved.
- **Mocking types you do not own is a trap.** Mocking `Response`, `Call`, or `SQLiteDatabase` bakes your *belief* about a third-party API into the test. Use the library's own harness instead (`MockWebServer`, in-memory Room).

### 7 · 🧠 Misconceptions
- *"A fake is just a hand-written mock."* They differ in what they assert. A fake exposes state you assert on; a mock asserts on calls you made.
- *"Unit testing requires mocking all collaborators."* Total isolation is a *choice*, and often the wrong one: a `ViewModel` + fake repository + real mapper test is still a unit test and finds more bugs.
- *"`verify` proves the feature works."* It proves a method was invoked. The user cares whether the bookmark appeared.
- *"Fakes are only for repositories."* Clocks, ID generators, permission checkers, feature flags, connectivity monitors, and image loaders all fake well.

### 8 · ✅❌ Pros & cons
| Double | Setup cost | Runtime cost | Refactor resilience | Best fit |
|---|---|---|---|---|
| Fake | Highest — real code to write and maintain | Lowest — plain objects, no proxies | ✅ High: compiler-checked against the interface | Stateful collaborators: repositories, stores, caches |
| Stub | Low | Low | 🟠 Medium: breaks when signatures change | One fixed branch (an error response, a feature flag) |
| Mock | Low per test, high per suite | Proxy generation + agent/dexmaker overhead | ❌ Low: encodes the call graph | Outbound-only ports: analytics, logging, crash reporting |
| Spy | Medium | Medium | ❌ Low | Legacy code with no seam, as a migration step |
| Real object | Zero | Depends — may need a DB, disk, or network | ✅ Highest | Value types, mappers, pure functions — never double these |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** default to a **fake** at every architectural seam you own; reserve mocks for outbound-only ports where the *call itself* is the contract.

| Collaborator | Prefer | Instead of | Why |
|---|---|---|---|
| Repository feeding UI state | Fake with `MutableStateFlow` | Mock returning `flowOf(...)` | The stream *is* the contract; a fake can emit twice |
| Retrofit API | Real Retrofit + `MockWebServer` | Mocked API interface | Converters, interceptors, and error bodies are where the bugs live |
| Room DAO | Real in-memory Room | Fake or mocked DAO | The generated SQL is the thing under test |
| Analytics / crash reporter | Mock or recording fake | Real SDK | The outbound call is the requirement |
| `Clock`, `Random`, ID generator | Fake/fixed value | `Thread.sleep` or retry loops | Determinism |
| Framework singletons (`Log`, `Build`) | Robolectric shadow or a wrapper | `mockkStatic` | Static mocking leaks across the JVM fork |
| Data classes and mappers | The real thing | Any double | Doubling a value type tests nothing |

### 10 · 🔍 How to observe it
- **The refactor test:** perform a pure rename/extract-method with no behaviour change and re-run. Every test that breaks was asserting implementation.
- Mutation testing (see [Coverage & quality gates](#coverage--quality-gates)) exposes mock-heavy suites: mutants survive because nothing asserted the output.
- Grep the suite for `verify`/`coVerify` density. A file with more verifications than assertions is describing an algorithm, not a behaviour.
- MockK's failure output prints the recorded call list — useful once, and a signal that the test knows too much.

### 11 · 📚 References
- <https://developer.android.com/training/testing/fundamentals/test-doubles>
- <https://developer.android.com/training/dependency-injection/hilt-testing>
- <https://mockk.io/>
- <https://github.com/mockito/mockito-kotlin>
- [10 · Dependency Injection](10-dependency-injection.md) · [09 · Architecture & Modularization](09-architecture-and-modularization.md)

---

## Testing coroutines & Flow

### 1 · In one line
`runTest` replaces real time with a clock that the test moves by hand, so a five-second wait takes no time and always happens in the same order.

### 2 · The problem it solves
The search field waits 300 ms after the last key before it asks the server. How do you test that? You could really wait:

```kotlin
viewModel.onQueryChanged("r8")
Thread.sleep(350)
assertThat(repository.queries).containsExactly("r8")
```

On your computer this passes. On a busy build server the background thread may need longer, and the test fails. Make it `sleep(2_000)` and it fails less often, and costs two seconds each time. For a retry after 1, 2 and 4 seconds you would wait seven.

The trouble is that the test does not control time. `runTest` gives it that control. Inside it, `delay(300)` does not wait. It writes down "continue at 300", and the test decides when the clock gets there.

### 3 · Example
Your computer has no Android main thread, so tests put a stand-in there. JUnit calls a **rule** before and after each test, which makes it the right place. You will use this one in every ViewModel test:

```kotlin
@OptIn(ExperimentalCoroutinesApi::class)
class MainDispatcherRule(
    val testDispatcher: TestDispatcher = StandardTestDispatcher(),
) : TestWatcher() {
    override fun starting(description: Description) = Dispatchers.setMain(testDispatcher)
    override fun finished(description: Description) = Dispatchers.resetMain()
}

// Inject the dispatchers instead of reaching for Dispatchers.IO inside the class.
interface DispatcherProvider {
    val io: CoroutineDispatcher
    val default: CoroutineDispatcher
}

class TestDispatcherProvider(private val dispatcher: TestDispatcher) : DispatcherProvider {
    override val io: CoroutineDispatcher get() = dispatcher
    override val default: CoroutineDispatcher get() = dispatcher
}
```

Now the search field. `advanceTimeBy` moves the clock, and `runCurrent` runs what is due at this moment:

```kotlin
class SearchViewModelTest {
    // Nothing starts until the test says so, because *when* it starts is the question.
    @get:Rule val mainDispatcherRule = MainDispatcherRule()

    @Test fun waitsFullDebounceWindowBeforeQuerying() = runTest {
        val repository = FakeSearchRepository()
        val viewModel = SearchViewModel(repository, TestDispatcherProvider(mainDispatcherRule.testDispatcher))

        viewModel.onQueryChanged("r8")
        advanceTimeBy(299)
        assertThat(repository.queries).isEmpty()

        advanceTimeBy(1)   // clock is now exactly at 300 …
        runCurrent()       // … and *this* runs the task scheduled at 300.
        assertThat(repository.queries).containsExactly("r8")
    }

    @Test fun retriesWithExponentialBackoffAndSucceedsOnThirdAttempt() = runTest {
        val api = FakeNewsApi(failuresBeforeSuccess = 2)
        val repository = RetryingNewsRepository(api, TestDispatcherProvider(mainDispatcherRule.testDispatcher))

        val result = async { repository.loadWithBackoff() }

        runCurrent()
        assertThat(api.callCount).isEqualTo(1)
        advanceTimeBy(1_001)                       // first backoff: 1s
        assertThat(api.callCount).isEqualTo(2)
        advanceTimeBy(2_001)                       // second backoff: 2s
        assertThat(result.await()).isInstanceOf(NewsResult.Success::class.java)
        assertThat(currentTime).isEqualTo(3_002)   // virtual clock, not wall clock
    }
}
```

And streams of values, with Turbine. A `StateFlow` always gives a new collector its present value first, so the first `awaitItem()` returns that:

```kotlin
class BookmarksFlowTest {
    @get:Rule val mainDispatcherRule = MainDispatcherRule()

    @Test fun stateFlowReplaysCurrentValueToEveryNewCollector() = runTest {
        val state = MutableStateFlow<UiState>(UiState.Loading)

        state.test {
            // ⚠️ A hot StateFlow ALWAYS delivers its current value first.
            // This item is not "an extra event" — it is the contract.
            assertThat(awaitItem()).isEqualTo(UiState.Loading)

            state.value = UiState.Content(listOf("R8"))
            assertThat(awaitItem()).isEqualTo(UiState.Content(listOf("R8")))

            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test fun coldFlowRestartsItsProducerForEachCollector() = runTest {
        var starts = 0
        val flow = flow { starts++; emit(starts) }

        flow.test { assertThat(awaitItem()).isEqualTo(1); awaitComplete() }
        flow.test { assertThat(awaitItem()).isEqualTo(2); awaitComplete() }
    }

    @Test fun refreshEmitsContentWithoutTouchingTheErrorChannel() = runTest {
        val repository = FakeBookmarksRepository()

        turbineScope {
            // testIn keeps several hot flows under observation inside one test.
            val items = repository.bookmarks.testIn(backgroundScope)
            val errors = repository.errors.testIn(backgroundScope)

            assertThat(items.awaitItem()).isEmpty()      // the value before refreshing
            repository.refresh()

            assertThat(items.awaitItem()).hasSize(1)
            errors.expectNoEvents()
            items.cancel()
            errors.cancel()
        }
    }
}
```

### 4 · Why it was designed this way
The library does not replace `delay`. It replaces the **scheduler**, the part that decides what runs next. A `TestCoroutineScheduler` keeps a list of tasks, each with the pretend time at which it is due. `delay(300)` adds "continue at now + 300". `advanceUntilIdle()` takes the tasks in order of time until none is left. The order is the same on every machine, and for a test of things that happen at the same time that is exactly what you want.

A **dispatcher** decides where and when a coroutine runs. There are two for tests, because tests need two things:

| | `StandardTestDispatcher` | `UnconfinedTestDispatcher` |
|---|---|---|
| `launch { … }` body | Queued; runs only when you advance | Runs **eagerly**, inline, until the first real suspension |
| Compared with the app | Like `Dispatchers.Main`, which puts work in a queue | Like `Main.immediate` up to the first pause, but it also ignores the queue afterwards |
| Best for | Ordering, debounce, retry, races, "did it start too early?" | Getting a `StateFlow`/`stateIn` collector started so it has a value |
| Failure mode | You must remember to advance | **Hides ordering bugs**: code that only works because the launch ran inline |

**The second one can hide a bug.** Take `init { viewModelScope.launch { repository.load() } }` and a test that then looks at `uiState.value`. A fake `load()` answers at once and never pauses. With `UnconfinedTestDispatcher` the whole block has therefore finished when the constructor returns, and the test sees only the final state. In the app, `load()` pauses to wait for the network, and the screen is drawn with the starting state in the meantime. If that state is wrong, users see a flash of an empty list or a crash, and the test did not notice. With `StandardTestDispatcher` the block waits until you let it run, so you can check the state in between.

Neither is an exact copy of the app. `viewModelScope` uses `Dispatchers.Main.immediate`, which starts a block at once if it is launched from the main thread, and runs it up to its first real pause. `Standard` makes the steps visible to the test; it does not prove that a user sees each of them.

### 5 · 🏗️ How it works internally
- `runTest` builds a `TestScope` with a scheduler, a root `Job`, and an exception collector. It runs the body, then **waits for all children of the test scope** and fails if any leaked, threw, or if the whole thing exceeded the dispatch timeout (60 s by default; configurable via `runTest(timeout = …)`).
- **Scheduler sharing is automatic in one direction:** if `Dispatchers.Main` has already been replaced by a `TestDispatcher` (via `Dispatchers.setMain` in a rule), `runTest` reuses *that* dispatcher's scheduler instead of creating a new one. This is why a `MainDispatcherRule` plus `runTest` "just works". A further `StandardTestDispatcher()` created after that shares the clock too. Only without a replaced `Main` does it get a clock of its own.
- **`advanceTimeBy(n)` runs tasks scheduled strictly *before* `currentTime + n`.** A task scheduled at exactly `currentTime + n` is not executed until `runCurrent()` (or a further advance). This is the single most common "my debounce test is off by one millisecond" cause.
- `backgroundScope` is a child scope that `runTest` **cancels** at the end of the body instead of waiting for it — the correct home for infinite collectors (`stateIn`, `launchIn`) that would otherwise hang the test.
- **Turbine** turns a `Flow` into a channel-backed queue: `test { }` launches the collection, and `awaitItem()` suspends until the next emission or fails after a timeout. At the end of the block it asserts that no unconsumed events remain — which is how it catches "I emitted twice but only asserted once".

**A trace, step by step.** This ViewModel starts working as soon as it is created. Its state begins as `Idle`:

```kotlin
init { viewModelScope.launch { state.value = "Loading"; delay(300); state.value = "Ready" } }
```

The states below were printed by a test run with each dispatcher:

| Step in the test | Clock | Waiting in the list | `Standard` | `Unconfined` |
|---|---|---|---|---|
| Create the ViewModel | 0 | the whole block, due at 0 | `Idle` | `Loading` |
| `runCurrent()` | 0 | the rest, due at 300 | `Loading` | `Loading` |
| `advanceTimeBy(299)` | 299 | the rest, due at 300 | `Loading` | `Loading` |
| `advanceTimeBy(1)` | 300 | the rest, due at 300 | `Loading` | `Loading` |
| `runCurrent()` | 300 | nothing | `Ready` | `Ready` |

Look at two rows. In the first, only `Standard` lets you check that the screen starts as `Idle`. In the fourth, the clock shows 300 and the state is still `Loading`: `advanceTimeBy` runs what is due *before* the new time, not at it. That is why tests of a waiting time need `runCurrent()` after it.

### 6 · ⚠️ Caveats & gotchas
- **Virtual time does not advance real dispatchers.** If the code under test calls `withContext(Dispatchers.Default)` (or `.IO`, or a hardcoded executor), that work runs on a real thread pool with real time. `advanceUntilIdle()` cannot drain it; the test either races or dies at the 60 s dispatch timeout. This is the strongest practical argument for dispatcher injection.
- **`UnconfinedTestDispatcher` hides ordering bugs**, as explained above. Use it deliberately — mostly to let a `stateIn`/`SharingStarted.WhileSubscribed` collector start — and prefer `StandardTestDispatcher` when ordering is the subject.
- **`StateFlow` conflates.** Two rapid `value =` writes may deliver only the last one. A Turbine assertion on an intermediate state is inherently racy; assert the terminal state, or model events with a `Channel`/`SharedFlow(replay = 0, extraBufferCapacity = …)`.
- **`runTest` waits for its own children only.** Work started in `GlobalScope` or in a scope of the application is neither waited for nor reported. A real dispatcher is a different matter: a child on `Dispatchers.IO` is still waited for and cancelled, but it runs on real time, so moving the pretend clock does nothing to it.
- **Two schedulers, two clocks.** If the main dispatcher has been replaced by a test dispatcher, as the rule does, a new `StandardTestDispatcher()` uses the same clock automatically. Without the rule it creates a clock of its own, and `advanceTimeBy` on one does nothing to the other. Then pass `testScheduler` to every dispatcher you create.
- **`runTest` + `Dispatchers.Main.immediate`.** `viewModelScope` uses `Main.immediate`; `Dispatchers.setMain(testDispatcher)` covers it, but only if the rule ran *before* the `ViewModel` was constructed. Rule ordering matters here just as it does for Hilt.
- **Turbine's default timeout is short by design.** If `awaitItem()` times out, the usual cause is that nothing advanced virtual time — not that the timeout is too small.

### 7 · 🧠 Misconceptions
- *"`runBlocking` is fine for coroutine tests."* It blocks a real thread, `delay` really sleeps, and leaked children are not reported. `runTest` exists precisely to fix those three.
- *"`advanceUntilIdle()` guarantees everything finished."* It drains the scheduler. Anything not on that scheduler is untouched.
- *"`UnconfinedTestDispatcher` is the simple default."* It is the *eager* default, and eagerness is a behaviour change.
- *"Turbine is only for `Flow`s of many items."* Its main value is asserting the *absence* of extra emissions — a duplicate emission is a recomposition bug.
- *"Injecting dispatchers is boilerplate."* It is the only way `runTest` can see your work at all.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| An 8-second backoff scenario runs in microseconds | Only works for coroutines on a `TestDispatcher` |
| Total ordering makes concurrency tests reproducible | Determinism can mask races that only appear with real parallelism |
| `runTest` detects leaked children — a real production bug class | Requires architectural discipline: injected dispatchers everywhere |
| Turbine turns stream assertions into readable sequences | Extra dependency; its timeout semantics need learning |
| `currentTime` lets you assert *when* something happened | Virtual time is not a substitute for a real-device latency test |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** one `TestCoroutineScheduler` per test, every dispatcher injected, and `Turbine` for anything with more than one emission.

| Use | Instead of | When |
|---|---|---|
| `StandardTestDispatcher` | `UnconfinedTestDispatcher` | Ordering, debounce, retry, "did it start before X?" |
| `UnconfinedTestDispatcher` | `StandardTestDispatcher` | You only need a `stateIn` collector alive so the state is populated |
| `backgroundScope` | `launch` in the test scope | Collectors that never complete |
| Turbine | `flow.toList()` / `first()` | More than one emission, or asserting no further emissions |
| `flow.first()` | Turbine | A single value from a cold flow — do not add ceremony |
| A real dispatcher + `withTimeout` | Virtual time | You are deliberately testing real concurrency (rare; put it in a nightly tier) |

### 10 · 🔍 How to observe it
- `TestScope.currentTime` prints the virtual clock — assert on it to prove *when* work happened.
- `kotlinx-coroutines-debug`: `DebugProbes.install()` then `DebugProbes.dumpCoroutines()` shows every live coroutine with its creation stack when a test hangs.
- JVM flag `-Dkotlinx.coroutines.debug` adds coroutine names to thread names in stack traces.
- Turbine failures print the events it *did* receive, which usually names the bug directly.
- A test that takes ~60 s and then fails is the `runTest` dispatch timeout: something is running on a real dispatcher.

### 11 · 📚 References
- <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/>
- <https://developer.android.com/kotlin/coroutines/test>
- <https://github.com/cashapp/turbine>
- [03 · Coroutines & Flow](03-coroutines-and-flow.md)

---

## Robolectric

### 1 · In one line
Robolectric runs real Android framework code on your computer, so a test can use texts, themes and screens without a phone.

### 2 · The problem it solves
Your code asks Android for a text in the right plural form:

```kotlin
resources.getQuantityString(R.plurals.bookmarks, count, count)
```

A plain JVM test cannot run this line; it stops with `Method ... not mocked`. On an emulator it can, after a minute of starting and installing. Between those two lies a great deal of ordinary code: anything that reads a text, a colour, a setting or a screen size. If testing it is slow, it is not tested.

Robolectric fills the gap. It loads Android's own classes into the JVM and replaces only what cannot work there, such as the screen hardware and the system services in other processes.

### 3 · Example
Add `testImplementation("org.robolectric:robolectric:4.18.1")`, set `isIncludeAndroidResources = true` in `testOptions.unitTests`, and use the runner `AndroidJUnit4`. The test stays in `src/test`.

This is a good moment for a surprise that Android's own code can teach you. Suppose the text resource has an entry for zero, `<item quantity="zero">No bookmarks</item>`, and a test expects it:

```text
value of: getQuantityString(...)
expected: No bookmarks
but was : 0 bookmarks
```

The entry is never used in English. "Zero", "one" and "other" are not numbers but grammatical forms, and English has only *one* and *other*. (Arabic has a form for zero.) A plain JVM test with a stand-in for `resources` would have approved the mistake. For an empty list, use a separate text:

```kotlin
@RunWith(AndroidJUnit4::class)
// Pin everything that affects output: SDK, locale, layout direction, night mode, density.
@Config(sdk = [36], qualifiers = "en-rGB-ldltr-w411dp-h891dp-notnight-xhdpi")
class BookmarkSummaryFormatterTest {

    private val context: Context = ApplicationProvider.getApplicationContext()

    @Test fun englishHasOnlyTheFormsOneAndOther() {
        assertThat(context.resources.getQuantityString(R.plurals.bookmarks, 0, 0)).isEqualTo("0 bookmarks")
        assertThat(context.resources.getQuantityString(R.plurals.bookmarks, 1, 1)).isEqualTo("1 bookmark")
        assertThat(context.resources.getQuantityString(R.plurals.bookmarks, 7, 7)).isEqualTo("7 bookmarks")
    }

    @Test fun nightQualifierSelectsTheDarkSurfaceColour() {
        // "+" merges with the existing qualifiers instead of replacing them.
        RuntimeEnvironment.setQualifiers("+night")
        val dark = ContextThemeWrapper(context, R.style.Theme_App).obtainStyledAttributes(
            intArrayOf(com.google.android.material.R.attr.colorSurface),
        )
        assertThat(dark.getColor(0, 0)).isEqualTo(0xFF121212.toInt())
        dark.recycle()
    }

    @Test fun postedWorkDoesNotRunUntilTheLooperIsIdled() {
        var ran = false
        Handler(Looper.getMainLooper()).post { ran = true }

        // PAUSED looper mode: nothing has run yet. This models "posted to the queue",
        // which is exactly what a production Handler does.
        assertThat(ran).isFalse()

        shadowOf(Looper.getMainLooper()).idle()
        assertThat(ran).isTrue()
    }
}
```

### 4 · Why it was designed this way
The other way would have been to write a small imitation of Android by hand. It would have been incomplete and soon out of date. Robolectric takes the **real Android library** for the version you ask for. Code that is plain Java, which includes finding resources, inflating layouts and measuring views, runs unchanged. Only calls into native code or other processes are answered by replacements called **shadows**. So each new Android version brings most of its real behaviour with it.

### 5 · 🏗️ How it works internally
1. The runner (`RobolectricTestRunner`, reached through `@RunWith(AndroidJUnit4::class)` in an Android project) reads `@Config`, `robolectric.properties`, and the AGP-generated `com/android/tools/test_config.properties`.
2. It resolves an **`android-all` jar** for the requested SDK, downloading it from Maven on first use (~100 MB per SDK level) and caching it.
3. It creates a **sandbox `ClassLoader`** per unique configuration. Loading is where the magic happens: every framework class is rewritten so method bodies first consult the `ShadowWrangler`. Native methods get generated bodies; constructors get `__constructor__` hooks; final/private modifiers are relaxed so shadows can intervene.
4. A **`ShadowMap`** binds `@Implements(Foo::class)` shadow classes to framework classes; each `@Implementation fun bar()` replaces `Foo.bar()`. `@RealObject` gives the shadow a handle back to the instrumented instance.
5. Test code calls the ordinary API — `ApplicationProvider.getApplicationContext()`, `context.resources.getQuantityString(...)` — and `Shadows.shadowOf(x)` exposes the shadow for state inspection or control.
6. **`LooperMode.PAUSED`** (the default since Robolectric 4.4) means the main `Looper` does not auto-run posted tasks. `shadowOf(Looper.getMainLooper()).idle()` executes them, which is what makes ordering explicit and deterministic.
7. `@GraphicsMode(NATIVE)` swaps the no-op graphics shadows for the platform's real graphics stack compiled for the host, so `Canvas`/`Bitmap` actually rasterise — the mode screenshot tools such as Roborazzi rely on.

Because the sandbox is keyed by configuration, `@Config(sdk = [30, 34, 36])` builds three sandboxes and runs your test three times — genuinely useful for API-conditional code, and a 3× cost.

### 6 · ⚠️ Caveats & gotchas
**Where shadows lie — and how a green Robolectric run hides a red device:**

| Area | What Robolectric does | The device failure it hides |
|---|---|---|
| **Binder / `Parcel`** | JVM-side `Parcel` implementation with no 1 MB transaction buffer | `TransactionTooLargeException` when passing a large `Bundle`/list across process boundaries — literally impossible to reproduce in Robolectric |
| **Runtime permissions** | `shadowOf(application).grantPermissions(...)` flips a flag | The real dialog, "don't ask again", OEM permission managers, and `shouldShowRequestPermissionRationale` transitions |
| **Graphics** (legacy mode) | `Bitmap`/`Canvas` record dimensions, draw nothing | Anything about actual pixels: `getPixel()` returns 0, a broken gradient or tint is invisible |
| **`SharedPreferences`** | Android's own code, writing to a temporary folder on your computer's disk | The wait for slow phone storage: `apply()` finishing late, `QueuedWork` blocking a lifecycle transition |
| **`Build.VERSION.SDK_INT`** | Whatever `@Config(sdk=…)` says | A branch guarded by `SDK_INT >= 33` is simply never executed on the other side unless you configure both |
| **System services** | Shadow objects with local state | `system_server` behaviour: throttling, background restrictions, OEM battery managers |
| **WebView, media, camera** | Minimal or no-op shadows | Practically all real behaviour |

Other operational gotchas:
- **`@Config` is not free.** Each unique `(sdk, qualifiers, application)` combination builds a sandbox and re-loads the framework. A module where every class picks a different SDK pays that repeatedly.
- **The first run downloads jars.** Offline or firewalled CI fails with a Maven resolution error that looks nothing like a test failure; pre-warm the Gradle/Maven cache in the CI image.
- **Static state survives inside a sandbox.** Robolectric resets much of the framework between tests, but *your* `object` singletons and any `mockkObject` do not reset themselves.
- **Robolectric and instrumented tests are not interchangeable source sets.** `androidx.test` APIs (`ApplicationProvider`, `ActivityScenario`) work in both; `Shadows.shadowOf(...)` compiles only against Robolectric.

### 7 · 🧠 Misconceptions
- *"Robolectric mocks Android."* It instruments and runs a real platform jar; shadows fill in only what a JVM cannot do.
- *"Robolectric is an emulator on the JVM."* No `system_server`, no Binder, no SELinux, no OEM framework, no GPU compositor.
- *"It's slow."* Compared with a JVM test, yes; compared with an emulator it is far quicker, because nothing has to boot or be installed.
- *"`@Config(sdk = [36])` proves the code works on Android 16."* It proves it works against that jar's Java implementation under shadows.
- *"Robolectric replaces instrumented tests."* It replaces the *cheap majority* of them and increases the value of the few that remain.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Real resource/qualifier/theme resolution on the JVM | Shadow divergence — the failures it hides are exactly the OEM/native ones |
| No emulator, no device, no `adb` — runs on any CI runner | ~100 MB `android-all` jar per SDK, downloaded and cached |
| Deterministic `Looper` control via `PAUSED` mode | Sandbox class-loading costs seconds on first use and per config |
| Debuggable in-process like any JVM test | `@Config` matrix multiplies runtime linearly |
| `@GraphicsMode(NATIVE)` enables JVM screenshot testing | Native graphics adds memory pressure and platform-specific rendering differences |

### 9 · 🎯 When to use / avoid
🟡 **Approximate by construction:** Robolectric is a *simulation* of the Android framework on the JVM. It is the best medium-test tool available and it will lie to you at least once per project.

| Use Robolectric | Use instead | Why |
|---|---|---|
| Resources, plurals, qualifiers, themes | — | Cheapest place to catch them |
| `ViewModel` + `SavedStateHandle` needing a `Context` | Plain JVM test if no `Context` is needed | Do not pay for a sandbox you do not use |
| Compose/View screenshot tests on the JVM | Device screenshots for final fidelity | Speed at slightly lower rendering fidelity |
| Permission dialogs, real rendering, IPC, process death | Instrumented test | Shadows do not model them |
| Anything OEM-specific | Test Lab / real devices | AOSP-only fidelity |
| Pure Kotlin logic | JVM unit test | Robolectric would add seconds of start-up for no benefit |

### 10 · 🔍 How to observe it
- `ShadowLog.stream = System.out` in `@Before` prints `Log.*` output that is otherwise swallowed.
- The system property `robolectric.logging.enabled=true` turns on Robolectric's own debug messages. Set it on the test process (`it.systemProperty(...)` in `unitTests.all`); a `-D` on the Gradle command line does not reach that process.
- Gradle `--info` shows `android-all` jar resolution and sandbox creation — the first place to look when a suite is mysteriously slow.
- `shadowOf(Looper.getMainLooper()).isIdle` tells you whether something is still due when an assertion fires too early, and `.nextScheduledTaskTime` when the next task runs. (`.scheduler` belongs to the old `LEGACY` looper mode and throws in `PAUSED`.)
- `robolectric.properties` in `src/test/resources` centralises `sdk=` and `qualifiers=` so they are reviewable in one file.

### 11 · 📚 References
- <https://robolectric.org/>
- <https://robolectric.org/configuring/>
- <https://robolectric.org/extending/>
- <https://developer.android.com/training/testing/local-tests/robolectric>
- <https://github.com/robolectric/robolectric>

---

## Compose testing

### 1 · In one line
A Compose test finds things on the screen by what they mean to a user, such as the text "Refresh", acts on them, and checks what is there afterwards.

### 2 · The problem it solves
In the old view system every button is an object with an id, and a test can ask for `R.id.refresh`. In Compose there are no such objects. A composable is a function that runs again whenever its state changes, so there is nothing to hold on to.

But something else is there already. For blind users, the screen reader TalkBack must know that this area is a button and is called "Refresh bookmarks". Compose keeps that description of the screen, a tree of texts, roles and actions called **semantics**. Tests read the same tree. That has a pleasant effect: if your test cannot find the button, a TalkBack user probably cannot either.

### 3 · Example
The pattern is always *find, act, check*. `onNodeWithText` finds, `performClick` acts, and `assertIsDisplayed` checks. You need `ui-test-junit4` for the tests and `ui-test-manifest` as a `debugImplementation`; the second supplies an empty Activity to put your composable in.

Import the rule from the **v2** package: `androidx.compose.ui.test.junit4.v2.createComposeRule`. Since Compose 1.11 the older one without `v2` is deprecated. The difference is that v2 does not run launched coroutines at once but when the test waits, like the app. After calling something on a ViewModel yourself, write `composeRule.waitForIdle()` before you check. Taps and finders wait on their own.

```kotlin
@RunWith(AndroidJUnit4::class)
class BookmarksScreenComposeTest {

    @get:Rule val composeRule = createComposeRule()

    @Test fun contentStateRendersItemsAndInvokesRefresh() {
        var refreshCount = 0
        composeRule.setContent {
            AppTheme {
                BookmarksScreen(
                    state = BookmarksUiState.Content(listOf(Bookmark("r8", "R8 analyzer"))),
                    onRefresh = { refreshCount++ },
                )
            }
        }

        composeRule.onNodeWithText("R8 analyzer").assertIsDisplayed()
        // Icon-only button: the content description is both the test hook and the TalkBack label.
        composeRule.onNodeWithContentDescription("Refresh bookmarks")
            .assertHasClickAction()
            .performClick()

        assertThat(refreshCount).isEqualTo(1)
    }

    @Test fun emptyStateExposesItsCallToActionToAccessibility() {
        composeRule.setContent { AppTheme { BookmarksScreen(BookmarksUiState.Empty, onRefresh = {}) } }

        composeRule.onNodeWithText("No bookmarks yet").assertExists()
        composeRule.onNode(hasText("Browse topics") and hasClickAction()).assertIsEnabled()
    }

    @Test fun cardIsPartlyOpenInTheMiddleOfTheAnimation() {
        composeRule.mainClock.autoAdvance = false
        var expanded by mutableStateOf(false)
        composeRule.setContent { AppTheme { ExpandingBookmarkCard(expanded = expanded) } }
        fun height(): Dp = composeRule.onNodeWithTag("card").getUnclippedBoundsInRoot().height

        val closed = height()
        expanded = true                                // the change starts the animation
        composeRule.mainClock.advanceTimeByFrame()     // the new state is composed
        composeRule.mainClock.advanceTimeBy(150)       // about half of a 300 ms animation
        val halfway = height()
        composeRule.mainClock.advanceTimeBy(300)       // well past the end
        val open = height()

        assertThat(halfway).isGreaterThan(closed)
        assertThat(halfway).isLessThan(open)
    }

    @Test fun debuggingAFailedMatcherStartsWithTheTreeDump() {
        composeRule.setContent { AppTheme { BookmarksScreen(BookmarksUiState.Loading, onRefresh = {}) } }
        // Prints every node with its semantics properties to logcat / stdout.
        composeRule.onRoot(useUnmergedTree = true).printToLog("BookmarksTree")
    }
}
```

### 4 · Why it was designed this way
Two design decisions carry most of the value:

- **Semantics as the query surface.** `Modifier.semantics { }`, `contentDescription`, `stateDescription`, and role information already exist for TalkBack. Reusing them means a test that cannot find a button is telling you a screen-reader user cannot find it either. `testTag` is the escape hatch for genuinely ambiguous cases (a specific item in a list of identical rows).
- **A controllable clock.** Compose animations are driven by a `MonotonicFrameClock`. In tests, `mainClock` is a `TestMonotonicFrameClock`: with `autoAdvance = true` (default) the rule pumps frames until idle; setting `autoAdvance = false` hands you the clock so you can assert the *middle* of an animation, deterministically, on any machine.

### 5 · 🏗️ How it works internally
- `createComposeRule()` hosts the composition in a `ComponentActivity` provided by the test infrastructure; `createAndroidComposeRule<MyActivity>()` launches *your* Activity (required for Hilt-injected screens, `ViewModel`s, and navigation graphs).
- The rule registers a Compose idling bridge with Espresso's `IdlingRegistry`, so `onView` and `onNode` interoperate on the same screen. Idleness means: no pending recomposition, no pending snapshot invalidations, and — when `autoAdvance` is on — no pending frames or animations.
- Every finder (`onNodeWithText`, `onNodeWithTag`, …) returns a `SemanticsNodeInteraction`, which is *lazy*: it re-fetches from the current semantics tree on each assertion or action, so a node captured before a recomposition still resolves correctly (or fails loudly if it no longer exists).
- Merging: by default a parent with `mergeDescendants = true` (as `Button` and `ListItem` do) presents one node carrying its children's text. `useUnmergedTree = true` queries the raw tree — necessary when asserting on one specific `Text` inside a merged component.
- `waitUntil(timeoutMillis) { … }` polls the condition between frames; `waitForIdle()` waits for the Compose idleness definition above and **nothing else** — no network, no database, no non-Compose coroutines.

**Merged and unmerged.** A `Button` with an icon and a text consists of three nodes. For a screen reader that would be tiring, so the button *merges* its children: outside, there is one thing to tap, called "Refresh bookmarks". Finders use this merged tree unless you ask for the other with `useUnmergedTree = true`, for example to check the icon alone.

**What happens in a simple test:**

1. `setContent { BookmarksScreen(...) }` puts the composable into an Activity, runs it, and lays it out. The semantics tree now has, among others, a node with the text "R8 analyzer" and one with the role *button* and the description "Refresh bookmarks".
2. `onNodeWithContentDescription("Refresh bookmarks")` only remembers what to look for. It does not search yet, so you can keep the result in a variable, and it stays valid when the screen changes.
3. `.performClick()` waits until Compose has nothing left to do, searches the tree, checks that there is exactly one match, and taps in the middle of it. Your `onRefresh` runs and changes the state.
4. `onNodeWithText("Updated").assertIsDisplayed()` waits again. The pretend clock moves frame by frame until the composables that read the state have run and been laid out. Then the test checks that the node exists and has a visible area.

### 6 · ⚠️ Caveats & gotchas
- **`waitForIdle()` is not a general "wait for the app".** A screen loading from Room or Retrofit is *idle* by Compose's definition while the data is still in flight. Inject fakes, or use `waitUntil { }` on an observable condition.
- **An animation without an end.** Compose's test rule stops `rememberInfiniteTransition` by itself, so an ordinary loading indicator does not block a test. A loop you wrote yourself, such as `while (true) { withFrameNanos { } }`, or an animation from another library may still keep the screen busy until the test times out. Then set `mainClock.autoAdvance = false`, or leave the indicator out of the state you test.
- **There are two clocks and they are unrelated.** `composeRule.mainClock.advanceTimeBy(…)` moves Compose frames; `runTest`'s `advanceTimeBy(…)` moves the coroutine scheduler. Neither advances the other. To test "a spinner shows for 300 ms, then the content", use `runComposeUiTest { }` from the v2 package, where both share one clock, or pass `composeRule.mainClock.scheduler` to `runTest`.
- **`createComposeRule()` has no Activity of your own.** Hilt injection, `hiltViewModel()`, activity-scoped `ViewModel`s, and Activity-owned navigation setups need `createAndroidComposeRule<…>()`. A plain `TestNavHostController` created inside `setContent {}` does *not* require it by itself.
- **`assertIsDisplayed()` vs `assertExists()`.** A node can exist in the tree but be scrolled out of view. `performScrollTo()` before asserting display, and remember lazy lists only compose visible items — a node ten screens down does not exist yet.
- **Duplicate matches are common.** A title in the app bar and the same text in the list produce `AssertionError: Expected exactly '1' node but found '2'`. Narrow with `hasAnyAncestor(hasTestTag("list"))` or `onAllNodesWithText(...)[0]` — and consider whether the duplicate is itself an accessibility problem.
- **`testTag` is not in the merged tree by default in every case.** When a tag sits on a child of a merged component, query with `useUnmergedTree = true`.

### 7 · 🧠 Misconceptions
- *"Compose tests take screenshots."* They read semantics. Pixels require [screenshot testing](#screenshot--snapshot-testing).
- *"`testTag` is the normal way to find nodes."* It is the fallback. Text, content descriptions, roles, and state descriptions are the contract; tags are shipped-in-production test hooks with no user value.
- *"Compose tests need an emulator."* They run under Robolectric on the JVM too — that is exactly how Roborazzi works.
- *"`useUnmergedTree` is a fix for flaky finders."* It changes *which tree* you query. If merged/unmerged makes a test pass or fail, the semantics probably need work.
- *"Recomposition makes assertions racy."* The rule synchronises with the recomposer; races come from non-Compose async work.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Testing pressure improves accessibility semantics directly | Semantics say nothing about appearance |
| Deterministic animation testing via the test clock | Two independent clocks to reason about |
| Same API on device and under Robolectric | `waitForIdle` does not cover non-Compose async work |
| Interoperates with Espresso in the same test | Merged/unmerged tree confusion is a common time sink |
| `printToLog` makes debugging a matcher a 10-second job | `testTag`s leak test concerns into production composables |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** find nodes by the same semantics TalkBack uses; fall back to `testTag` only where no user-meaningful semantics exist.

| Use | Instead of | When |
|---|---|---|
| `createComposeRule` | `createAndroidComposeRule` | Testing a composable in isolation with no DI or navigation |
| `createAndroidComposeRule` | `createComposeRule` | Hilt, `hiltViewModel()`, navigation, or Activity APIs are involved |
| Semantics finders | `testTag` | The node has user-visible text, a role, or a content description |
| `testTag` | Semantics finders | Identical rows, or an internal container with no user meaning |
| Compose UI test | Screenshot test | Behaviour, state, and accessibility are the risk |
| Screenshot test | Compose UI test | Spacing, colour, typography, RTL, or theme is the risk |

### 10 · 🔍 How to observe it
- `composeRule.onRoot(useUnmergedTree = true).printToLog("tag")` — the first move for any failing matcher.
- `printToString(maxDepth = 3)` when the full dump is too large to read.
- Layout Inspector shows the composition and recomposition counts on a running instrumented test.
- `composeRule.waitUntil(5_000) { … }` failures print the timeout, which distinguishes "never happened" from "happened late".
- Enable Compose's semantics in the Accessibility Scanner or TalkBack on the same screen to cross-check that the test hooks are real semantics.

### 11 · 📚 References
- <https://developer.android.com/develop/ui/compose/testing>
- <https://developer.android.com/develop/ui/compose/testing/testing-cheatsheet>
- <https://developer.android.com/develop/ui/compose/testing/semantics>
- [04 · Compose Internals & State](04-compose-internals-and-state.md) · [05 · Compose UI Performance & Adaptive](05-compose-ui-performance-and-adaptive.md)

---

## Instrumented tests

### 1 · In one line
An instrumented test is a second app, installed next to yours, that runs inside your app's process on a real Android system.

### 2 · The problem it solves
Robolectric answers many questions, but some only a real system can. Does the permission dialog appear? Does an old database survive the update? Does the screen come back after Android destroyed it? Is your release build even able to start?

A program that taps the screen from outside could try the app, but it could not see inside or replace the server with a fake. So Android offers another way. The test is packed into its own APK. Android loads it *into your app's process*, before your app starts. It can press buttons like a user and also look at your objects.

### 3 · Example
In the opening you saw a test of a Compose Activity. This one has XML views. `ActivityScenario` starts a screen and can move it through its life, for example destroy and recreate it. `onView(withId(...))` is Espresso, the subject of the next section.

You can also start the tests without Gradle, which shows what Gradle does for you. Install both APKs, then ask Android to run the second one:

```bash
adb install app-debug.apk
adb install app-debug-androidTest.apk
adb shell am instrument -w com.example.bookmarks.test/androidx.test.runner.AndroidJUnitRunner
```

This printed the `OK (2 tests)` shown in the opening.

**Testing what R8 made.** These tests use the debug build. The crash in chapter 16 could not appear in it, and building the release does not reveal it either, because that build *succeeded*. The app has to be started. For that, make a build type that is shrunk like the release but signed with the debug key, and run the device tests on it:

```kotlin
android {
    buildTypes {
        create("staging") {
            initWith(getByName("release"))              // the same shrinking and rules
            signingConfig = signingConfigs.getByName("debug")
            applicationIdSuffix = ".staging"
            matchingFallbacks += "release"
        }
    }
    // Device tests use debug unless you ask for: ./gradlew ... -PtestBuildType=staging
    testBuildType = providers.gradleProperty("testBuildType").getOrElse("debug")
}
```

Then `./gradlew :app:connectedStagingAndroidTest -PtestBuildType=staging` runs a small set of tests, at least "the app opens and shows data". R8 does not know what the test APK calls, so tests that reach deep into the app may fail for lack of kept names. Test through the screen here. (This setup was not run for this edition.)

```kotlin
@RunWith(AndroidJUnit4::class)
@LargeTest
class BookmarksActivityTest {

    @get:Rule
    val permissionRule: GrantPermissionRule =
        GrantPermissionRule.grant(Manifest.permission.POST_NOTIFICATIONS)

    @Test fun editedQuerySurvivesActivityRecreation() {
        ActivityScenario.launch(BookmarksActivity::class.java).use { scenario ->
            onView(withId(R.id.query)).perform(typeText("r8"), closeSoftKeyboard())

            scenario.recreate() // real destroy + create, not a rotation approximation

            onView(withId(R.id.query)).check(matches(withText("r8")))
        }
    }

    @Test fun movingToStoppedAndBackReloadsFromTheRepository() {
        ActivityScenario.launch(BookmarksActivity::class.java).use { scenario ->
            scenario.moveToState(Lifecycle.State.CREATED)
            scenario.moveToState(Lifecycle.State.RESUMED)

            // onActivity runs on the main thread and blocks until the block returns.
            scenario.onActivity { activity ->
                assertThat(activity.viewModel.uiState.value).isInstanceOf(UiState.Content::class.java)
            }
        }
    }

    @Test fun tappingShareLaunchesTheChooserWithTheBookmarkUrl() {
        Intents.init()
        try {
            ActivityScenario.launch(BookmarksActivity::class.java).use {
                onView(withId(R.id.share)).perform(click())

                intended(allOf(hasAction(Intent.ACTION_CHOOSER), hasExtraWithKey(Intent.EXTRA_INTENT)))
            }
        } finally {
            Intents.release() // leaking the Intents monitor breaks every later test in the class
        }
    }
}
```

```kotlin
// Fragments get their own harness: an empty host Activity from the debug-only
// fragment-testing-manifest artifact, so no real Activity is required.
@RunWith(AndroidJUnit4::class)
class BookmarkDetailFragmentTest {
    @Test fun showsTitleFromArguments() {
        launchFragmentInContainer<BookmarkDetailFragment>(
            fragmentArgs = bundleOf("bookmarkId" to "r8"),
            themeResId = R.style.Theme_App,
        )
        onView(withId(R.id.title)).check(matches(withText("R8 analyzer")))
    }
}
```

### 4 · Why it was designed this way
`Instrumentation` is a platform mechanism, not a test framework: `am instrument` starts your app's process with an `Instrumentation` object attached *before* `Application.onCreate()`, which is exactly the hook needed to substitute the `Application` class (this is how Hilt installs `HiltTestApplication`) and to control lifecycle transitions from inside.

`ActivityScenario` replaced 🔵 `ActivityTestRule` for a specific reason. `ActivityTestRule` launched the Activity in `@Before` and handed you the instance; there was no way to *drive* it to a chosen lifecycle state, `getActivity()` raced with launch, and recreation was manual and unreliable. `ActivityScenario` models the Activity as an explicit state machine (`moveToState(CREATED/STARTED/RESUMED/DESTROYED)`, `recreate()`), blocks until the transition completes, and gives thread-correct access through `onActivity { }` — which runs on the main thread. It is also `AutoCloseable`, so `use { }` guarantees teardown even when an assertion throws.

### 5 · 🏗️ How it works internally
1. Gradle builds two APKs: the app APK and `app-debug-androidTest.apk`, whose manifest declares `<instrumentation android:targetPackage="com.example.app" android:name="androidx.test.runner.AndroidJUnitRunner"/>`.
2. `adb shell am instrument -w -r com.example.app.test/androidx.test.runner.AndroidJUnitRunner` starts the target process with instrumentation attached.
3. The runner's `onCreate` parses arguments (`-e class`, `-e size`, `-e numShards`/`-e shardIndex`, `-e debug`), builds the JUnit request, and `onStart` runs it on a worker thread while the app's main `Looper` keeps spinning.
4. Results stream back as instrumentation status bundles; Gradle turns them into the HTML/XML reports.
5. **Two contexts exist and they are not the same.** `InstrumentationRegistry.getInstrumentation().targetContext` is the app under test; `.context` is the *test* APK. Reading `R.string.…` or an asset from the wrong one is a classic source of "resource not found" that looks like a build problem.
6. **Android Test Orchestrator** (`testOptions.execution = "ANDROIDX_TEST_ORCHESTRATOR"`) runs each test in its own `am instrument` invocation, so a crash kills one test instead of the suite, and `clearPackageData = true` wipes app data between tests. The cost is roughly a second per test.

### 6 · ⚠️ Caveats & gotchas
- **`launchFragmentInContainer` needs the manifest artifact.** `androidx.fragment:fragment-testing-manifest` must be a `debugImplementation` dependency (it contributes the empty host Activity to the *app under test's* manifest); `fragment-testing` alone gives you a compile-time API and a runtime `ActivityNotFoundException`.
- **`Intents.init()`/`release()` must be balanced.** An unreleased `Intents` monitor makes every subsequent test in the process fail with a confusing "Intents already initialized" or silently swallow intents. Prefer `IntentsRule`, or `try/finally`.
- **`GrantPermissionRule` grants, it does not simulate.** It cannot test the *denial* path, "don't ask again", or the OEM dialog. Those need UiAutomator against the system UI, and they are genuinely fragile across OEMs.
- **App state persists between tests without Orchestrator.** A logged-in session, a populated Room database, or a written `DataStore` file leaks into the next test — the textbook order-dependent flake. Either clear state in `@Before` or enable `clearPackageData`.
- **`@Ignore` on an instrumented test still installs both APKs.** The install cost is per run, not per test; skipping tests does not speed up a suite meaningfully.
- **Anything asserting on the system UI is OEM-dependent.** Notification shades, permission dialogs, and share sheets differ in text and structure between AOSP, Pixel, Samsung, and Xiaomi builds.

### 7 · 🧠 Misconceptions
- *"Instrumented tests are E2E tests."* Scope is independent of runtime. A migration test is instrumented and unit-scoped.
- *"The test runs in a separate process."* It runs in the app's process (same UID and `ClassLoader`) unless you configure otherwise, which is why it can reach app internals directly.
- *"`ActivityScenario.recreate()` is the same as rotating."* It performs destroy/create, but a rotation also changes `Configuration`. Test both if the layout is configuration-sensitive.
- *"Recreation covers process death."* It does not. `ViewModel` instances survive `recreate()`; process death destroys them. See [Testing subsystems](#testing-subsystems).
- *"JUnit 5 works on device."* Not with the default runner.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| The only place real framework behaviour exists | Requires a device/emulator: boot 30–90 s, install 5–20 s per run |
| In-process access to app internals for fakes and assertions | Suites grow slow, and slow suites get ignored |
| `ActivityScenario` gives deterministic lifecycle control | Shared app state across tests unless Orchestrator is enabled |
| Same `androidx.test` APIs also run under Robolectric | Orchestrator isolation costs ~1 s per test |
| Catches R8/minification and packaging problems when run on a release-like build | Debugging a CI-only failure needs artifacts you must configure in advance |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** treat `src/androidTest` as a scarce budget spent on platform truth — lifecycle, permissions, real SQLite, real rendering — not as "the place UI tests go".

| Use an instrumented test | Instead of | When |
|---|---|---|
| Room migrations with real SQLite files | In-memory only | You must prove upgrades preserve user data |
| Permission grant flows | Robolectric shadows | The grant path is the product requirement |
| Activity recreation + saved state | JVM `ViewModel` test | State restoration is the risk |
| Rendering, insets, IME, predictive back | Any JVM test | The framework is the subject |
| Business logic, mapping, formatting | JVM unit test | Never pay device cost for pure logic |
| Every screen "just in case" | Compose/Robolectric tests | Cost scales linearly with device time |

### 10 · 🔍 How to observe it
- `adb shell am instrument -w -e class com.example.BookmarksActivityTest#editedQuerySurvivesActivityRecreation com.example.app.test/androidx.test.runner.AndroidJUnitRunner` runs one method with raw output.
- `adb logcat -s TestRunner:V` shows `started`/`finished` per test — the fastest way to see which test killed the process.
- `-e debug true` suspends the runner so you can attach the debugger before the first test.
- Reports: `<module>/build/reports/androidTests/connected/`; on-device failure screenshots via a `TestWatcher` that calls `UiDevice.takeScreenshot(...)` in `failed()`.
- `adb shell pm list instrumentation` verifies the test APK actually installed and registered.

### 11 · 📚 References
- <https://developer.android.com/training/testing/instrumented-tests>
- <https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries/runner>
- <https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries/rules>
- <https://developer.android.com/reference/androidx/test/core/app/ActivityScenario>
- <https://developer.android.com/guide/fragments/test>
- <https://developer.android.com/studio/test/advanced-test-setup>

---

## Espresso

### 1 · In one line
Espresso tests screens made of XML views: it finds a view, does something with it, checks the result, and waits by itself until the screen is ready.

### 2 · The problem it solves
If you have an app with XML layouts, you will meet its tests. The first ones looked like this: tap, sleep two seconds, look, sleep again. Each sleep was too long on a fast computer and too short on a busy one.

Espresso starts from an observation: the app itself knows when it is busy. The main thread takes messages from a queue. If the queue is empty, the screen has finished changing. Espresso runs inside the app, so it can look at the queue and act the moment it is empty.

What it cannot see is work on other threads. A coroutine that is loading data leaves the main thread idle, and Espresso looks too early. Much of what follows is about that.

### 3 · Example
The pattern is *find, act, check* again: `onView(which one).perform(what).check(result)`.

```kotlin
@RunWith(AndroidJUnit4::class)
class BookmarksScreenEspressoTest {

    @Test fun typingFiltersTheListAndTappingAnItemOpensDetail() {
        ActivityScenario.launch(BookmarksActivity::class.java).use {
            onView(withId(R.id.query)).perform(typeText("r8"), closeSoftKeyboard())

            // RecyclerView needs its own actions: scrollTo positions the item first.
            onView(withId(R.id.bookmarks)).perform(
                RecyclerViewActions.actionOnItem<BookmarkViewHolder>(
                    hasDescendant(withText("R8 analyzer")),
                    click(),
                ),
            )

            onView(withId(R.id.detail_title)).check(matches(withText("R8 analyzer")))
        }
    }

    @Test fun errorDialogIsMatchedInItsOwnWindow() {
        ActivityScenario.launch(BookmarksActivity::class.java).use {
            onView(withId(R.id.refresh)).perform(click())
            // Dialogs live in a different root; the default root matcher will not find them.
            onView(withText("Could not refresh"))
                .inRoot(isDialog())
                .check(matches(isDisplayed()))
        }
    }
}
```

🔴 **Broken — a sleep encodes the speed of one machine**
```kotlin
@Test fun showsBookmarksAfterLoad() {
    ActivityScenario.launch(BookmarksActivity::class.java)
    Thread.sleep(2_000)                    // 2 s wasted on every run, and still not enough on CI
    onView(withText("R8 analyzer")).check(matches(isDisplayed()))
}
```

🟢 **Fixed — remove the asynchrony from the test's path**
```kotlin
// Preferred: inject a fake repository through Hilt so the data is already there.
// The test then needs no synchronisation at all, because nothing is pending.
@HiltAndroidTest
@UninstallModules(RepositoryModule::class)      // removes the real binding; next section
@RunWith(AndroidJUnit4::class)
class BookmarksScreenNoSleepTest {
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)

    @BindValue @JvmField
    val repository: BookmarksRepository = FakeBookmarksRepository(
        initial = listOf(Bookmark("r8", "R8 analyzer")),
    )

    @Before fun setUp() = hiltRule.inject()

    @Test fun showsBookmarksAfterLoad() {
        ActivityScenario.launch(BookmarksActivity::class.java).use {
            onView(withText("R8 analyzer")).check(matches(isDisplayed()))
        }
    }
}
```

🟠 **When a real async boundary must stay** — bridge it explicitly, and only in debug builds:
```kotlin
object LoadingIdlingResource {
    val counter = CountingIdlingResource("app-loading")

    // suspend: the counter goes down when the work is finished, not when it was started.
    suspend fun <T> whileBusy(block: suspend () -> T): T {
        counter.increment()
        return try { block() } finally { counter.decrement() }
    }
}

// In the test. Note the block bodies: IdlingRegistry.register/unregister return Boolean,
// and JUnit 4 rejects @Before/@After methods that do not return void.
@Before fun register() {
    IdlingRegistry.getInstance().register(LoadingIdlingResource.counter)
}

@After fun unregister() {
    IdlingRegistry.getInstance().unregister(LoadingIdlingResource.counter)
}
```

### 4 · Why it was designed this way
Espresso runs **in-process**, which is the entire source of its advantage over black-box drivers such as Appium. It can:
- see the real `Looper` message queue rather than inferring readiness from screen pixels;
- traverse the actual `View` tree, so a failure prints the hierarchy;
- execute actions on the main thread with the correct threading contract;
- accept application-supplied idleness signals through `IdlingRegistry`.

The cost of that power is symmetrical: anything the app does *outside* those signals is invisible. Espresso was designed in the `AsyncTask` era, so `AsyncTask`'s pools were special-cased. **Coroutines are not** — no coroutine dispatcher registers itself with `IdlingRegistry`, so Espresso happily asserts on a screen whose data is still loading.

### 5 · 🏗️ How it works internally
`onView(matcher)` returns a `ViewInteraction`; `perform`/`check` then run this sequence:

1. `UiController.loopMainThreadUntilIdle()` — pump the main `Looper` until its queue is empty.
2. Consult the `IdlingResourceRegistry`: every registered resource must report `isIdleNow`, and Espresso re-checks after each `onTransitionToIdle` callback.
3. Traverse the view hierarchy from the resolved root (`RootMatchers`: the visible window by default, which is why dialogs, popups, and toasts need `inRoot(...)`).
4. Require exactly one match, or throw `AmbiguousViewMatcherException`; zero matches throw `NoMatchingViewException` **with a full hierarchy dump** — the most useful failure output in Android testing.
5. Verify the `ViewAction`'s constraints (`isDisplayingAtLeast(90)`, `isEnabled`, …) and then post the action to the main thread.
6. Idle again, then evaluate the `ViewAssertion`.

`CountingIdlingResource` is just an `AtomicInteger` with a callback: `increment()` before async work, `decrement()` after; at zero it notifies Espresso.

### 6 · ⚠️ Caveats & gotchas
- **Espresso is blind to coroutines.** There is no dispatcher-to-`IdlingResource` bridge in the framework. Injecting a fake or a test dispatcher is the correct fix; a hand-rolled idling resource that increments in every repository call is test-only code smeared across production classes.
- **`Thread.sleep` in an Espresso test is always wrong** — it does not synchronise with the `Looper`, the recomposer, OkHttp's dispatcher, or `WorkManager`; it only makes the suite slower while remaining just as racy.
- **Animations must be off.** Espresso does not wait for animator-driven layout. Set `testOptions.animationsDisabled = true` (AGP) or `adb shell settings put global window_animation_scale 0` (plus `transition_animation_scale` and `animator_duration_scale`).
- **A resource that flips busy → idle → busy can be missed.** `CountingIdlingResource` at zero *between* two chained calls lets Espresso proceed. Increment before starting the chain, not per call.
- **`onData` is for `AdapterView` only.** `RecyclerView` needs `RecyclerViewActions` from `espresso-contrib`; using `onData` against a `RecyclerView` fails with an unhelpful matcher error.
- **Compose content inside a View hierarchy is one opaque `AndroidComposeView`.** `withText` will not find Compose text. Use `createAndroidComposeRule` and, for interop screens, mix both APIs in the same test.
- **`RecyclerViewActions` scroll, but the item's own async work (image load) is not covered** — the item can be positioned and still be visually incomplete.

### 7 · 🧠 Misconceptions
- *"Espresso waits for the network."* It waits for the main `Looper` and registered resources. OkHttp threads are neither.
- *"Espresso is deprecated because of Compose."* It is the supported API for the View system and for the View parts of interop screens.
- *"Adding an `IdlingResource` fixes flakiness."* It fixes it only for the exact async source you instrumented; every other source remains invisible.
- *"`isDisplayed()` means the user can see it."* It means the view is attached and has a non-empty visible rect — it can still be behind a dialog, at 1% alpha, or off-screen in a scroll container (`isCompletelyDisplayed` is stricter).

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| In-process synchronisation removes an entire flake class | Blind to coroutines, OkHttp, `WorkManager`, and other apps |
| Failure output dumps the whole view hierarchy | Only the View system; nothing for Compose |
| Fast per interaction (no polling loops) once idle | Still pays full device/emulator cost |
| `espresso-intents`, `espresso-contrib`, `espresso-web` cover intents, RecyclerView, WebView | Extra artifacts, and `contrib` drags in Material dependencies |
| Actions assert their own constraints, so failures are precise | Requires animations disabled or results are unpredictable |

### 9 · 🎯 When to use / avoid
🔵 **Legacy-adjacent but not dead:** Espresso remains the right tool for View-based UI and for the View half of interop screens. New Compose-only screens use the Compose test APIs.

| Use Espresso | Instead of | When |
|---|---|---|
| View-based screens | Compose test APIs | The screen is XML/Views |
| Interop screens | Either alone | Combine `onView` and Compose finders in one test |
| Cross-app or system UI | UiAutomator | Espresso cannot leave the app process |
| Asserting on data loading | A fake at the DI seam | Removing the asynchrony beats synchronising with it |
| Verifying navigation intents | `espresso-intents` | You want the intent, not the destination screen |
| Pixel-level appearance | Screenshot tests | Espresso asserts structure, never appearance |

### 10 · 🔍 How to observe it
- The `NoMatchingViewException` message contains the full hierarchy with ids, text, and visibility — read it before changing the matcher.
- `IdlingRegistry.getInstance().resources` lists everything currently registered, which catches double registration and leftovers.
- Layout Inspector against the running test process shows the real tree when the dump is ambiguous.
- `adb shell settings get global window_animation_scale` confirms animations really are disabled on the test device.
- Espresso's `IdlingResourceTimeoutException` names the resource that never went idle — usually the answer on its own.

### 11 · 📚 References
- <https://developer.android.com/training/testing/espresso>
- <https://developer.android.com/training/testing/espresso/basics>
- <https://developer.android.com/training/testing/espresso/idling-resource>
- <https://developer.android.com/reference/androidx/test/espresso/IdlingResource>
- <https://developer.android.com/training/testing/other-components/ui-automator>

---

## Hilt in tests

### 1 · In one line
If Hilt creates your objects, its test support lets you swap one of them for a fake, even in classes that Android creates and you do not.

### 2 · The problem it solves
In the opening you made the ViewModel yourself and passed a fake to its constructor. For a ViewModel that is always the best way, and needs no Hilt.

But who creates an Activity? Android does. You never call its constructor, so you cannot pass anything in. In an app with Hilt (chapter 10), the Activity gets its repository from Hilt, and in a device test that is the real one, with the real server. Then your test needs a network, and somebody's test account, and fails when the server is being repaired.

Hilt's test library lets you tell Hilt, for tests only, to supply something else.

### 3 · Example
Four pieces are needed: a test runner that starts Hilt's own `Application`, the dependencies, a module with fakes, and the test. The first two you write once per project.

```kotlin
// 1. The runner that swaps in HiltTestApplication.
class HiltTestRunner : AndroidJUnitRunner() {
    override fun newApplication(cl: ClassLoader, className: String, context: Context): Application =
        super.newApplication(cl, HiltTestApplication::class.java.name, context)
}
```

```kotlin
// build.gradle.kts
android {
    defaultConfig { testInstrumentationRunner = "com.example.app.HiltTestRunner" }
}
dependencies {
    androidTestImplementation(libs.hilt.android.testing)
    kspAndroidTest(libs.hilt.compiler)
    // The same two for Robolectric tests in src/test:
    testImplementation(libs.hilt.android.testing)
    kspTest(libs.hilt.compiler)
}
```

```kotlin
// 2. The shared fake, installed for the whole androidTest source set.
@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [NetworkModule::class])
object FakeNetworkModule {
    @Provides @Singleton fun bookmarksApi(): BookmarksApi = FakeBookmarksApi()
}
```

```kotlin
// 3. A test that also needs its own repository fake to drive state.
//    @BindValue only adds a binding, so the module with the real one must be removed first.
@HiltAndroidTest
@UninstallModules(RepositoryModule::class)
@RunWith(AndroidJUnit4::class)
class BookmarksScreenHiltTest {

    // order = 0 → outermost. The component must exist before MainActivity launches.
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)
    @get:Rule(order = 1) val composeRule = createAndroidComposeRule<MainActivity>()

    @BindValue @JvmField
    val bookmarksRepository: BookmarksRepository = FakeBookmarksRepository(
        initial = listOf(Bookmark("hilt", "Injected by @BindValue")),
    )

    @Before fun setUp() = hiltRule.inject()

    @Test fun screenRendersRepositoryContentThroughTheRealViewModel() {
        composeRule.onNodeWithText("Injected by @BindValue").assertIsDisplayed()
    }
}
```

```kotlin
// 4. Robolectric variant: no instrumentation runner, so the Application comes from @Config.
//    A fake module in src/androidTest is not visible here; this source set needs its own.
@HiltAndroidTest
@UninstallModules(RepositoryModule::class)
@RunWith(AndroidJUnit4::class)
@Config(application = HiltTestApplication::class, sdk = [36])
class BookmarksRobolectricHiltTest {
    @get:Rule(order = 0) val hiltRule = HiltAndroidRule(this)
    @BindValue @JvmField val fake: BookmarksRepository = FakeBookmarksRepository()
    @Inject lateinit var repository: BookmarksRepository

    @Before fun setUp() = hiltRule.inject()

    @Test fun graphProvidesTheFakeRepository() {
        assertThat(repository).isInstanceOf(FakeBookmarksRepository::class.java)
    }
}
```

### 4 · Why it was designed this way
Hilt's test support is **compile-time**, matching Dagger's model: the annotation processor generates a test `ApplicationComponent` per test class that needs one, and `@TestInstallIn`/`@UninstallModules` change which modules that component installs. Nothing is patched at runtime, so the substitution is type-checked and there is no reflection cost — but it also means the *shape* of your test decides how many components get generated, and therefore how long the test build takes.

The three mechanisms differ in blast radius on purpose:

| Mechanism | Scope | Component impact | Use for |
|---|---|---|---|
| `@TestInstallIn(replaces = [X::class])` | Every test in the source set | One shared test component — cheapest | The default fake network/database module |
| `@UninstallModules(X::class)` | One test class | A **new component** for that class — build-time cost | A one-off deviation from the shared setup |
| `@BindValue` | One field in one test class | Adds a binding to that class's component | A per-test fake instance you also assert on |

### 5 · 🏗️ How it works internally
1. `@HiltAndroidTest` marks the class as an injection target; the processor emits per-test `TestComponentData` describing which modules to install.
2. The instrumentation runner substitutes the `Application` with `HiltTestApplication` — this is why a **custom `AndroidJUnitRunner`** is mandatory: `newApplication()` is the only hook that runs before `Application.onCreate()`.
3. `HiltAndroidRule` builds the test component in its `before` phase and performs field injection when you call `inject()`.
4. **Rule order is a hard requirement.** Rules wrap each other like layers, and the lowest `order` is the outermost: `@get:Rule(order = 0)` wraps `order = 1`, so it starts first and ends last. The Hilt rule must be outermost so the component exists *before* any rule launches an Activity — an `@AndroidEntryPoint` Activity performs its own injection in `onCreate()`, and with no component it throws `IllegalStateException`.
5. `@BindValue` fields become bindings in the generated test module. Kotlin properties compile to private fields with accessors, so Hilt needs `@JvmField` (or a use-site target) to see them.
6. For **Robolectric + Hilt**, there is no instrumentation runner; `@Config(application = HiltTestApplication::class)` supplies the test `Application` instead.

### 6 · ⚠️ Caveats & gotchas
- **Rule ordering is the number-one Hilt test failure.** Symptoms: `IllegalStateException` about the Hilt component, or the Activity receiving the *real* dependency. Cause: the Activity rule wrapped the Hilt rule. Fix: `order = 0` on `HiltAndroidRule`.
- **`inject()` is only for the test class's own `@Inject` fields.** Activities and `ViewModel`s are injected by the component itself, which is why a `@BindValue` fake reaches an Activity even when the Activity launches before `@Before` runs.
- **`@UninstallModules` on many classes explodes build time.** Each annotated class needs its own generated component. A suite with 40 such classes compiles 40 graphs. Prefer one `@TestInstallIn` module plus `@BindValue` for the deltas.
- **Missing `@JvmField` on `@BindValue`** produces a compile error that reads like a Dagger binding problem rather than a Kotlin visibility one.
- **State between test methods.** JUnit 4 creates a new test object for each method, so a `@BindValue` field starts afresh each time. A fake that is a Kotlin `object`, or a `@Singleton` in a class you keep in a static field, does not. Reset it in `@Before`.
- **Do not use Hilt in plain JVM unit tests.** Construct the class under test directly with its constructor; the graph adds startup cost and nothing else.
- **Test-only bindings can hide production graph errors.** If `@TestInstallIn` replaces the module that would have failed to compile, CI passes and the app fails at launch. Keep a build (or a smoke test) that exercises the real graph.

### 7 · 🧠 Misconceptions
- *"Hilt makes tests slower."* Its runtime cost is small; the build cost of per-class components is what people feel.
- *"You need Hilt to inject fakes into a `ViewModel`."* A `ViewModel` with a constructor is directly constructible in a JVM test — that is the cheapest possible injection.
- *"`@BindValue` replaces an existing binding."* It *adds* one. A duplicate binding for the same type is a compile error; use `@UninstallModules` or `@TestInstallIn` to remove the original.
- *"One `HiltTestApplication` is shared with production."* It is generated for tests only and never ships.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Framework-created components receive fakes with zero production changes | Requires a custom runner and extra `androidTest` dependencies |
| Compile-time replacement: type-checked, no reflection | Errors surface as annotation-processor output, which is hard to read |
| `@TestInstallIn` gives a whole source set one consistent fake stack | Shared fakes can hold state across tests if not reset |
| Same mechanism works under Robolectric via `@Config(application=)` | Rule ordering is an invisible landmine for newcomers |
| Fakes swap at module boundaries, so the real `ViewModel`/Activity code runs | Per-class `@UninstallModules` multiplies KSP work and build time |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** replace bindings at module boundaries with fakes; never construct the Hilt graph in a plain JVM unit test.

| Use | Instead of | When |
|---|---|---|
| `@TestInstallIn` | `@UninstallModules` | The fake applies to most or all tests |
| `@BindValue` | A new test module | One test class needs a specific instance it will assert on |
| `@UninstallModules` | `@TestInstallIn` | Exactly one class must deviate from the shared setup |
| Direct constructor injection | Any Hilt machinery | The test is a JVM unit test |
| Hilt + Robolectric | Hilt + instrumented | You need the graph but not the device |
| A real (unfaked) module | A fake | The module under test *is* the subject (e.g. verifying the DI graph builds) |

### 10 · 🔍 How to observe it
- Generated sources: `<module>/build/generated/ksp/debugAndroidTest/kotlin/…/hilt/` — the component list tells you exactly which modules were installed.
- `./gradlew :app:kspDebugAndroidTestKotlin --info` surfaces processor errors that the IDE collapses into one red line.
- Inject the dependency into the test itself and assert its concrete type (as in the Robolectric example) to prove the fake really replaced the real binding.
- A test suddenly hitting the network is the signal that a `@TestInstallIn` module is missing from the source set that is actually running.

### 11 · 📚 References
- <https://developer.android.com/training/dependency-injection/hilt-testing>
- <https://dagger.dev/hilt/testing>
- [10 · Dependency Injection](10-dependency-injection.md)

---

## Testing subsystems

### 1 · In one line
Room, OkHttp, WorkManager and the other big libraries come with test tools that run the real library in a controlled setting, so you need not imitate it.

### 2 · The problem it solves
You wrote this:

```kotlin
@Query("SELECT * FROM bookmarks ORDER BY updatedAtMillis ASC")
```

It should be `DESC`, newest first. A test that replaces the database object with a mock returns whatever list you typed into the test, so it can never find this. The mistake is in the one line that the mock removed.

It is the same with a server. The mistakes are in the path, in a missing header, in a field with another name, in what happens on error 401. With a mocked interface none of that runs.

So keep the library and control its *surroundings*: a database that lives in memory, a small web server inside the test, a scheduler that you tell when the network is there.

### 3 · Example
Each block below stands alone. Read the one for the library you use; for a first visit, take Room and MockWebServer.

**Room — DAO and the migration that protects user data**
```kotlin
// build.gradle.kts — schemas must be exported and visible to androidTest, or
// MigrationTestHelper cannot construct the old database.
plugins { alias(libs.plugins.room) }
room { schemaDirectory("$projectDir/schemas") }
android { sourceSets["androidTest"].assets.srcDir("$projectDir/schemas") }
```

```kotlin
@RunWith(AndroidJUnit4::class)
class BookmarkDaoTest {
    private lateinit var database: AppDatabase
    private lateinit var dao: BookmarkDao

    @Before fun createDatabase() {
        database = Room.inMemoryDatabaseBuilder(
            ApplicationProvider.getApplicationContext(),
            AppDatabase::class.java,
        ).build()
        dao = database.bookmarkDao()
    }

    @After fun closeDatabase() = database.close()

    @Test fun upsertReplacesByPrimaryKeyAndKeepsNewestFirstOrdering() = runTest {
        dao.upsertAll(
            listOf(
                BookmarkEntity(id = "old", title = "Old", updatedAtMillis = 1),
                BookmarkEntity(id = "new", title = "New", updatedAtMillis = 2),
            ),
        )
        dao.upsertAll(listOf(BookmarkEntity(id = "old", title = "Old updated", updatedAtMillis = 3)))

        dao.observeBookmarks().test {
            val rows = awaitItem()
            assertThat(rows.map { it.id }).containsExactly("old", "new").inOrder()
            assertThat(rows.first().title).isEqualTo("Old updated")
            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

```kotlin
@RunWith(AndroidJUnit4::class)
class AppDatabaseMigrationTest {

    @get:Rule
    val helper = MigrationTestHelper(
        InstrumentationRegistry.getInstrumentation(),
        AppDatabase::class.java,
    )

    @Test fun migrate2To3AddsAuthorColumnAndPreservesExistingRows() {
        // Create the *old* schema and put representative data in it, including an awkward row
        // without a title. A migration of an empty database passes far too easily.
        helper.createDatabase(TEST_DB, 2).use { db ->
            db.execSQL("INSERT INTO bookmarks (id, title, updatedAtMillis) VALUES ('r8', 'R8 analyzer', 20)")
            db.execSQL("INSERT INTO bookmarks (id, title, updatedAtMillis) VALUES ('nul', NULL, 21)")
        }

        val migrated = helper.runMigrationsAndValidate(TEST_DB, 3, true, MIGRATION_2_3)

        migrated.query("SELECT title, author FROM bookmarks WHERE id = 'r8'").use { cursor ->
            assertThat(cursor.moveToFirst()).isTrue()
            assertThat(cursor.getString(0)).isEqualTo("R8 analyzer")
            assertThat(cursor.getString(1)).isEqualTo("unknown") // NOT NULL DEFAULT applied
        }
        migrated.query("SELECT COUNT(*) FROM bookmarks").use { cursor ->
            cursor.moveToFirst()
            assertThat(cursor.getInt(0)).isEqualTo(2)            // the row without a title survived too
        }
    }

    private companion object { const val TEST_DB = "migration-test.db" }
}
```

**DataStore — one instance per file, per process**
```kotlin
class ThemePreferencesTest {
    @get:Rule val temporaryFolder = TemporaryFolder()

    @Test fun writesAndReadsBackTheSelectedTheme() = runTest {
        val store = PreferenceDataStoreFactory.create(scope = backgroundScope) {
            temporaryFolder.newFile("settings.preferences_pb")
        }

        store.edit { it[themeKey] = "dark" }

        assertThat(store.data.first()[themeKey]).isEqualTo("dark")
    }
}
```

**WorkManager — satisfy constraints and delays explicitly**
```kotlin
@RunWith(AndroidJUnit4::class)
class SyncWorkerTest {
    private val context: Context = ApplicationProvider.getApplicationContext()

    @Before fun initialiseWorkManager() {
        val config = Configuration.Builder()
            .setMinimumLoggingLevel(Log.DEBUG)
            .setExecutor(SynchronousExecutor())   // everything runs on the calling thread
            .build()
        WorkManagerTestInitHelper.initializeTestWorkManager(context, config)
    }

    @Test fun runsOnlyOnceTheNetworkConstraintAndInitialDelayAreSatisfied() {
        val request = OneTimeWorkRequestBuilder<SyncWorker>()
            .setInitialDelay(1, TimeUnit.HOURS)
            .setConstraints(
                Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build(),
            )
            .build()

        val workManager = WorkManager.getInstance(context)
        workManager.enqueue(request).result.get()
        assertThat(workManager.getWorkInfoById(request.id).get()?.state)
            .isEqualTo(WorkInfo.State.ENQUEUED)

        val driver = WorkManagerTestInitHelper.getTestDriver(context)!!
        driver.setInitialDelayMet(request.id)   // virtualises the 1-hour delay
        driver.setAllConstraintsMet(request.id)

        assertThat(workManager.getWorkInfoById(request.id).get()?.state)
            .isEqualTo(WorkInfo.State.SUCCEEDED)
    }

    @Test fun workerMapsAnEmptyServerResponseToRetry() = runTest {
        // No scheduler involved: this tests the worker's own logic in isolation.
        val worker = TestListenableWorkerBuilder<SyncWorker>(context)
            .setInputData(workDataOf("since" to 0L))
            .build()

        assertThat(worker.doWork()).isEqualTo(ListenableWorker.Result.retry())
    }
}
```

**MockWebServer — errors, malformed payloads, and 401 → refresh → retry**
```kotlin
class BookmarksApiTest {
    private val server = MockWebServer()      // mockwebserver3 (OkHttp 5.x)
    private val tokens = FakeTokenStore(current = "stale-token", afterRefresh = "fresh-token")
    private lateinit var api: BookmarksApi

    @Before fun startServer() {
        server.start()                        // ephemeral port: never hard-code one
        api = Retrofit.Builder()
            .baseUrl(server.url("/"))
            .client(
                OkHttpClient.Builder()
                    .addInterceptor(AttachTokenInterceptor(tokens))        // every request
                    .authenticator(RefreshingAuthenticator(tokens))        // only after a 401
                    .build(),
            )
            .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
            .build()
            .create(BookmarksApi::class.java)
    }

    @After fun stopServer() = server.close()

    @Test fun http500IsReportedAsAnHttpException() = runTest {
        server.enqueue(MockResponse.Builder().code(500).body("upstream exploded").build())

        assertFailsWith<HttpException> { api.bookmarks() }
    }

    @Test fun malformedJsonSurfacesAsASerializationFailureNotACrash() = runTest {
        server.enqueue(MockResponse.Builder().code(200).body("{\"id\":").build())

        assertFailsWith<SerializationException> { api.bookmarks() }
    }

    @Test fun refreshesTheTokenOnceAndReplaysTheOriginalRequest() = runTest {
        server.enqueue(MockResponse.Builder().code(401).build())
        server.enqueue(MockResponse.Builder().code(200).body("[]").build())

        api.bookmarks()

        // With a time limit, a missing request fails the test and does not hang it.
        val first = server.takeRequest(1, TimeUnit.SECONDS)!!
        val retry = server.takeRequest(1, TimeUnit.SECONDS)!!
        assertThat(first.url.encodedPath).isEqualTo("/v1/bookmarks")
        assertThat(first.headers["Authorization"]).isEqualTo("Bearer stale-token")
        // The retry must carry the refreshed credential — and there must be exactly one retry.
        assertThat(retry.headers["Authorization"]).isEqualTo("Bearer fresh-token")
        assertThat(server.requestCount).isEqualTo(2)
    }
}
```
> 🔵 OkHttp 4's `okhttp3.mockwebserver` uses mutable setters (`MockResponse().setResponseCode(500).setBody(…)`, `server.shutdown()`, `request.path`). OkHttp 5's `mockwebserver3` package uses an immutable `MockResponse` with a `Builder`, `Closeable.close()`, and `request.url`. Check which artifact you are on before copying snippets from older blogs.

**Paging, Navigation, and process death**
```kotlin
@Test fun scrollingLoadsFurtherPages() = runTest {
    // Say how much is loaded first and in advance. The defaults are three pages and one page.
    val config = PagingConfig(pageSize = 10, initialLoadSize = 10, prefetchDistance = 1)
    val pager = Pager(config) { FakeBookmarksPagingSource(pageSize = 10, total = 50) }

    val items = pager.flow.asSnapshot { scrollTo(index = 25) }

    assertThat(items.size).isAtLeast(26)   // far enough to show row 25 ...
    assertThat(items.size).isLessThan(50)  // ... and not the whole list
    assertThat(items[25].id).isEqualTo("bookmark-26")
}

@Test fun tappingABookmarkNavigatesToDetailWithTheCorrectArgument() {
    lateinit var navController: TestNavHostController
    composeRule.setContent {
        navController = TestNavHostController(LocalContext.current).apply {
            navigatorProvider.addNavigator(ComposeNavigator())
        }
        AppNavHost(navController = navController)
    }

    composeRule.onNodeWithText("R8 analyzer").performClick()

    val entry = navController.currentBackStackEntry
    assertThat(entry?.destination?.route).isEqualTo("bookmark/{id}")
    assertThat(entry?.arguments?.getString("id")).isEqualTo("r8")
}

@Test fun draftSurvivesProcessDeathBecauseItIsInSavedStateHandle() {
    val repository = FakeBookmarksRepository()
    val handle = SavedStateHandle()
    val original = EditorViewModel(handle, repository)

    original.onDraftChanged("half-written note")   // writes through to the handle

    // Process death: every object in memory is gone. Only what the handle persisted returns,
    // delivered to a brand-new ViewModel instance by a brand-new Activity.
    val restored = EditorViewModel(
        SavedStateHandle(mapOf("draft" to handle.get<String>("draft"))),
        repository,
    )

    assertThat(restored.uiState.value.draft).isEqualTo("half-written note")
}
```

### 4 · Why it was designed this way
Each of these tools replaces as little as possible:

- **Room** swaps only the storage backing (`inMemoryDatabaseBuilder`) — the generated DAO implementation, the SQL, the invalidation tracker, and the type converters all run for real. `MigrationTestHelper` goes further and lets you *create* an old schema from exported JSON, which is the only way to test an upgrade path you can no longer produce from code.
- **DataStore** takes the file and the `CoroutineScope` as constructor parameters, so a test supplies a temporary file and a `TestScope`. There is no "test DataStore" class because there does not need to be one.
- **WorkManager** cannot let real constraints (network, charging, idle) gate a test, so `WorkManagerTestInitHelper` installs a test scheduler and exposes a `TestDriver` that *asserts the constraint was declared* by letting you satisfy it explicitly.
- **`MockWebServer`** is a real HTTP server on a loopback port. That choice — rather than intercepting OkHttp — means interceptors, converters, connection pooling, redirects, gzip, and error bodies all execute exactly as in production.

### 5 · 🏗️ How it works internally
| Subsystem | Control point | What still runs for real | What is replaced |
|---|---|---|---|
| **Room DAO** | `Room.inMemoryDatabaseBuilder(...)` | Generated DAO, SQL, converters, `InvalidationTracker` → `Flow` | The file-backed SQLite database (`:memory:` instead) |
| **Room migration** | `MigrationTestHelper` + exported schema JSON | Your `Migration` DDL, Room's schema validator | The historical app version that created the old DB |
| **DataStore** | `produceFile` + `scope` parameters | Serialization, single-writer actor, corruption handling | File location and coroutine scope |
| **WorkManager** | `WorkManagerTestInitHelper` + `SynchronousExecutor` | Worker code, input/output `Data`, retry policy, unique-work policies | `JobScheduler`, real constraint monitoring, background threads |
| **Retrofit/OkHttp** | `MockWebServer` on an ephemeral port | Interceptors, converters, URL building, timeouts, error bodies | The remote server (and DNS/TLS/CDN) |
| **Paging** | `TestPager` / `Flow<PagingData>.asSnapshot` | `PagingSource`, load states, prepend/append logic | The `RecyclerView`/`LazyColumn` scroll driver |
| **Navigation** | `TestNavHostController` | Graph, arguments, deep links, back stack | The real host and its `NavigatorProvider` |
| **Process death** | Constructing a fresh `ViewModel` from a fresh `SavedStateHandle` | Your restore logic | The OS kill (and everything in memory) |

`MigrationTestHelper` deserves the detail: `createDatabase(name, version)` reads `<version>.json` from the `androidTest` **assets** and executes the DDL it contains, producing a real file that looks exactly like the one on a user's device. `runMigrationsAndValidate(name, newVersion, validateDroppedTables, *migrations)` runs your migrations and then compares the resulting schema against the new version's JSON — catching a `Migration` that produced a table that *works* but differs from what Room's generated code expects (a missing index or a nullable column that should not be).

### 6 · ⚠️ Caveats & gotchas
- **`MockWebServer` port conflicts under parallel execution.** `server.start(8080)` binds a fixed port; Gradle running several test workers (`maxParallelForks > 1`) or two test classes sharing a static server produce `BindException: Address already in use` — usually as a "flaky" failure on the busiest CI machine. Always let `start()` pick an ephemeral port and create one server per test class.
- **A shared `MockWebServer` leaks queued responses.** A test that enqueues three responses and consumes two hands the third to the next test. One server per class plus `close()` in `@After`.
- **DataStore allows exactly one active instance per file per process.** Creating a second one for the same path throws `IllegalStateException: There are multiple DataStores active for the same file`. Use a fresh `TemporaryFolder` file per test.
- **`allowMainThreadQueries()` hides threading bugs.** It is convenient in DAO tests and it also disables the exact check that catches a main-thread query in production code paths. Prefer suspend DAOs and `runTest`.
- **In-memory Room is not identical to file-backed Room.** No WAL file, no journal, no disk-full behaviour, and the database vanishes on close — which is why migration tests must use a real file.
- **Migration tests are non-negotiable once you have users.** `fallbackToDestructiveMigration()` in a release build silently deletes user data; a schema-only test (empty tables) passes even when the migration drops every row.
- **`TestDriver` only exists after `initializeTestWorkManager`.** `getTestDriver()` returns `null` against a real `WorkManager`, and periodic work needs `setPeriodDelayMet` rather than `setInitialDelayMet`.
- **`SynchronousExecutor` changes concurrency.** Deadlocks that need two threads will not reproduce; a worker that blocks on its own `WorkManager` call can deadlock the test instead.
- **Nav3's back stack is a plain list you own**, so navigation assertions become ordinary state assertions on that list; `TestNavHostController` belongs to Nav2. See [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md).

### 7 · 🧠 Misconceptions
- *"Mocking the DAO is faster and equivalent."* It removes the SQL and the code Room generates around it from the test, and those are what a DAO consists of. Nothing that could be wrong is left.
- *"Room's `@Query` is compile-time verified, so DAO tests are redundant."* Compilation verifies syntax and column names against the schema, not semantics: `ORDER BY` direction, `LIMIT`, join cardinality, and conflict strategies are all runtime behaviour.
- *"Auto-migrations do not need tests."* They need them more: a generated migration plus an `@AutoMigrationSpec` with a wrong `@DeleteColumn` compiles and destroys data.
- *"`MockWebServer` is a mock."* It is a real server — a fake, in the taxonomy above.
- *"Rotating the device tests process death."* It tests configuration change. `ViewModel` survives that; it does not survive a process kill.

### 8 · ✅❌ Pros & cons
| Harness | Setup cost | Runtime cost | Confidence gained | Residual risk |
|---|---|---|---|---|
| In-memory Room | Low | ~10–50 ms per test | Real SQL, real invalidation | Disk-specific behaviour, WAL, corruption |
| `MigrationTestHelper` | Medium — schema export + assets wiring | ~100 ms per migration | User-data survival across upgrades | Only the migrations you wrote tests for |
| DataStore + temp file | Low | Low | Serialization + concurrency | This test uses one process. It says nothing about `MultiProcessDataStoreFactory` |
| `WorkManagerTestInitHelper` | Medium | Low (synchronous) | Constraints, retries, unique-work policies | Real OEM scheduling, Doze, battery killers |
| `MockWebServer` | Low | Port bind + local socket, a few ms | Whole client stack including converters | DNS, real TLS, proxies, CDN behaviour |
| `TestPager` / `asSnapshot` | Low | Low | Load states, page boundaries | Real scroll/fling and prefetch timing |
| `TestNavHostController` | Low | Low | Routes, arguments, back stack | Real transitions, deep links from other apps |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** every Jetpack library ships a test harness. Find it before you reach for a mock — mocking a library's public API tests your assumptions about the library, not the library.

| Use | Instead of | When |
|---|---|---|
| In-memory Room | Mocked DAO | Always, for DAO behaviour |
| File-backed Room + `MigrationTestHelper` | In-memory Room | Testing schema upgrades |
| `MockWebServer` | Mocked Retrofit interface | Any test involving HTTP semantics |
| Mocked API interface | `MockWebServer` | A `ViewModel` test that only needs "the repository returned X" |
| `TestListenableWorkerBuilder` | Full `WorkManager` harness | You only care about the worker's own logic |
| Full `WorkManager` harness | `TestListenableWorkerBuilder` | Constraints, delays, unique-work policies, or chaining is the risk |
| `SavedStateHandle` reconstruction | `ActivityScenario.recreate()` | The risk is process death, not configuration change |

### 10 · 🔍 How to observe it
- **Room:** in Room 2.x, `Room.databaseBuilder(...).setQueryCallback({ sql, args -> println(sql) }, Runnable::run)` prints every statement the DAO actually issued; Database Inspector for live devices.
- **Migrations:** the exported `schemas/<version>.json` files are reviewable in code review — a migration PR that does not change them is suspicious.
- **WorkManager:** `WorkManager.getWorkInfoByIdFlow(id)` (or `.get()`) shows the state machine; `adb shell dumpsys jobscheduler` on device.
- **MockWebServer:** `server.requestCount` plus `takeRequest()` gives the exact request sequence; an OkHttp `HttpLoggingInterceptor` at `BODY` level prints what the client really sent.
- **Paging:** `PagingData` load states in the snapshot, plus `TestPager.refresh()`/`append()` results.

### 11 · 📚 References
- <https://developer.android.com/training/data-storage/room/testing-db>
- <https://developer.android.com/training/data-storage/room/migrating-db-versions>
- <https://developer.android.com/reference/kotlin/androidx/room/testing/MigrationTestHelper>
- <https://developer.android.com/topic/libraries/architecture/workmanager/how-to/integration-testing>
- <https://developer.android.com/reference/androidx/work/testing/TestDriver>
- <https://github.com/square/okhttp/tree/master/mockwebserver>
- <https://developer.android.com/topic/libraries/architecture/paging/test>
- <https://developer.android.com/guide/navigation/testing>
- [11 · Data & Persistence](11-data-and-persistence.md) · [12 · Networking & Serialization](12-networking-serialization-images.md) · [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)

---

## One feature, five tests

### 1 · In one line
The bookmarks feature again, this time with a database and a server: five tests, each the only one that can catch one kind of mistake.

### 2 · The problem it solves
The opening had one fake repository. In a real app the repository gets bookmarks from a server and stores them in a database. That makes five parts: screen, ViewModel, repository, database, server connection.

Two things go wrong when nobody decides which test covers what. Either the same thing is checked in four places, so one change breaks four tests, and people stop taking them seriously. Or everybody assumes that somebody else checked it: the ViewModel test used a fake with a tidy order, no test ran the SQL, and users see the oldest bookmark first.

### 3 · Example
**The code under test**
```kotlin
@Entity(tableName = "bookmarks")
data class BookmarkEntity(
    @PrimaryKey val id: String,
    val title: String,
    val updatedAtMillis: Long,
)

@Serializable
data class BookmarkDto(val id: String, val title: String, val updatedAtMillis: Long)

data class Bookmark(val id: String, val title: String)

@Dao
interface BookmarkDao {
    @Query("SELECT * FROM bookmarks ORDER BY updatedAtMillis DESC")
    fun observeBookmarks(): Flow<List<BookmarkEntity>>

    @Upsert
    suspend fun upsertAll(items: List<BookmarkEntity>)
}

interface BookmarksApi {
    @GET("/v1/bookmarks") suspend fun bookmarks(): List<BookmarkDto>
}

interface BookmarksRepository {
    fun observeBookmarks(): Flow<List<Bookmark>>
    suspend fun refresh()
}

class OfflineFirstBookmarksRepository(
    private val dao: BookmarkDao,
    private val api: BookmarksApi,
    private val io: CoroutineDispatcher,
) : BookmarksRepository {

    override fun observeBookmarks(): Flow<List<Bookmark>> =
        dao.observeBookmarks().map { rows -> rows.map { Bookmark(it.id, it.title) } }

    override suspend fun refresh() = withContext(io) {
        dao.upsertAll(api.bookmarks().map { BookmarkEntity(it.id, it.title, it.updatedAtMillis) })
    }
}

sealed interface BookmarksUiState {
    data object Loading : BookmarksUiState
    data object Empty : BookmarksUiState
    data class Content(val items: List<Bookmark>) : BookmarksUiState
    data class Error(val message: String) : BookmarksUiState
}

class BookmarksViewModel(
    private val repository: BookmarksRepository,
) : ViewModel() {

    val uiState: StateFlow<BookmarksUiState> = repository.observeBookmarks()
        .map { if (it.isEmpty()) BookmarksUiState.Empty else BookmarksUiState.Content(it) }
        .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), BookmarksUiState.Loading)

    fun onRefresh() {
        viewModelScope.launch {
            try {
                repository.refresh()
            } catch (e: CancellationException) {
                throw e                       // the screen was closed; not an error
            } catch (e: Exception) {
                // Offline: keep showing what the database has. A real app also tells the user.
            }
        }
    }
}
```

**Test 1 — `ViewModel`: state machine and emission order**
```kotlin
class BookmarksViewModelTest {
    // With UnconfinedTestDispatcher this test fails: see below.
    @get:Rule val mainDispatcherRule = MainDispatcherRule()

    private class FakeBookmarksRepository : BookmarksRepository {
        val rows = MutableStateFlow<List<Bookmark>>(emptyList())
        var refreshCount = 0
        override fun observeBookmarks(): Flow<List<Bookmark>> = rows
        override suspend fun refresh() { refreshCount++ }
    }

    @Test fun emitsLoadingThenEmptyThenContentAndRefreshesOnce() = runTest {
        val repository = FakeBookmarksRepository()
        val viewModel = BookmarksViewModel(repository)

        viewModel.uiState.test {
            assertThat(awaitItem()).isEqualTo(BookmarksUiState.Loading) // stateIn initial value
            assertThat(awaitItem()).isEqualTo(BookmarksUiState.Empty)   // first upstream emission

            repository.rows.value = listOf(Bookmark("r8", "R8 analyzer"))
            assertThat(awaitItem()).isEqualTo(
                BookmarksUiState.Content(listOf(Bookmark("r8", "R8 analyzer"))),
            )

            viewModel.onRefresh()
            advanceUntilIdle()
            assertThat(repository.refreshCount).isEqualTo(1)

            cancelAndIgnoreRemainingEvents()
        }
    }
}
```

The choice of dispatcher matters here. With `MainDispatcherRule(UnconfinedTestDispatcher())` this kind of test failed when it was tried:

```text
expected: Loading
but was : Empty
```

The ViewModel's coroutine ran at once and had already replaced `Loading` before Turbine received its first value. With `StandardTestDispatcher`, the default of our rule, each step waits for its turn, so the test can see `Loading`.

**Test 2 — repository: orchestration and mapping**
```kotlin
class OfflineFirstBookmarksRepositoryTest {

    private class FakeBookmarkDao : BookmarkDao {
        val rows = MutableStateFlow<List<BookmarkEntity>>(emptyList())
        override fun observeBookmarks(): Flow<List<BookmarkEntity>> = rows
        override suspend fun upsertAll(items: List<BookmarkEntity>) { rows.value = items }
    }

    private class FakeBookmarksApi(private val result: List<BookmarkDto>) : BookmarksApi {
        override suspend fun bookmarks(): List<BookmarkDto> = result
    }

    @Test fun refreshStoresRemoteDtosAsEntitiesAndExposesThemAsDomainModels() = runTest {
        val dao = FakeBookmarkDao()
        val repository = OfflineFirstBookmarksRepository(
            dao = dao,
            api = FakeBookmarksApi(listOf(BookmarkDto("r8", "R8 analyzer", 20))),
            io = StandardTestDispatcher(testScheduler),
        )

        repository.refresh()
        advanceUntilIdle()

        assertThat(dao.rows.value).containsExactly(BookmarkEntity("r8", "R8 analyzer", 20))
        assertThat(repository.observeBookmarks().first()).containsExactly(Bookmark("r8", "R8 analyzer"))
    }
}
```

**Test 3 — DAO with in-memory Room:** shown in [Testing subsystems](#testing-subsystems) (`BookmarkDaoTest`) — it is the only test that proves `ORDER BY updatedAtMillis DESC` and `@Upsert` conflict behaviour.

**Test 4 — API with `MockWebServer`:** also shown above (`BookmarksApiTest`) — the only test that proves the path, the `Authorization` header, converter behaviour, and the 401 retry.

**Test 5 — Compose UI: the states render and the actions are wired** (add a case for `Error` in the same way)
```kotlin
@RunWith(AndroidJUnit4::class)
class BookmarksScreenTest {
    @get:Rule val composeRule = createComposeRule()

    @Test fun rendersEachUiStateAndForwardsTheRefreshAction() {
        val state = mutableStateOf<BookmarksUiState>(BookmarksUiState.Loading)
        var refreshCount = 0

        composeRule.setContent {
            AppTheme { BookmarksScreen(state = state.value, onRefresh = { refreshCount++ }) }
        }

        composeRule.onNodeWithContentDescription("Loading bookmarks").assertExists()

        state.value = BookmarksUiState.Empty
        composeRule.onNodeWithText("No bookmarks yet").assertIsDisplayed()

        state.value = BookmarksUiState.Content(listOf(Bookmark("r8", "R8 analyzer")))
        composeRule.onNodeWithText("R8 analyzer").assertIsDisplayed()

        composeRule.onNodeWithContentDescription("Refresh bookmarks").performClick()
        assertThat(refreshCount).isEqualTo(1)
    }
}
```

### 4 · Why it was designed this way
Each layer has exactly one thing that can only fail there:

| Test | Only place that can catch | Deliberately does **not** prove |
|---|---|---|
| `ViewModel` + `MainDispatcherRule` + Turbine | State machine, emission order, initial state, refresh triggering | SQL, HTTP, pixels |
| Repository + fakes | Orchestration and mapping between DTO, entity, and domain model | SQL syntax, HTTP wire format |
| DAO + in-memory Room | Generated SQL, conflict strategy, ordering, `Flow` invalidation | Anything above the database |
| API + `MockWebServer` | URL, headers, converter, error mapping | Whether the repository calls it correctly |
| Compose UI test | Rendering of each state, semantics, click wiring | Repository or database correctness |

That table *is* the design. If a new test does not fit a row, it is either redundant or it belongs at a different layer.

### 5 · 🏗️ How it works internally
Where each of the five runs, and what it costs:

| Test | Runtime | Framework | Typical duration |
|---|---|---|---|
| ViewModel | Host JVM | None (`Dispatchers.setMain`) | ~5 ms |
| Repository | Host JVM | None | ~5 ms |
| DAO | Robolectric or device | Real SQLite | ~50 ms (Robolectric) / ~200 ms (device) |
| API | Host JVM | None (real sockets on loopback) | ~20 ms |
| Compose UI | Robolectric or device | Compose runtime + semantics | ~100 ms / ~500 ms |

Four of the five need no device at all, which is the point: the whole spine runs on a pull request in seconds.

### 6 · ⚠️ Caveats & gotchas
- **The `ViewModel` fake and the DAO fake will drift.** `FakeBookmarkDao` returns insertion order; real Room returns `updatedAtMillis DESC`. That is acceptable *because* the DAO test owns ordering — but it means the repository test must never assert on ordering.
- **`stateIn(SharingStarted.WhileSubscribed(5_000))` needs a subscriber.** With no collector the upstream never starts and the state stays `Loading` forever. Turbine's `test { }` provides that subscription; `uiState.value` alone does not.
- **The initial `Loading` item is not noise.** Skipping it with `skipItems(1)` hides "the screen flashes empty content before data arrives", which is a real first-frame bug.
- **Do not assert the same thing twice.** If the Compose test asserts the list order, a Room ordering change now breaks two tests and the failure no longer localises the bug.
- **Five tests is a *spine*, not a quota.** Error paths, pagination, and empty states add cases *within* the layer that owns them — not new tests at every layer.

### 7 · 🧠 Misconceptions
- *"One integration test covering all five layers would be simpler."* It would be one test that fails for five unrelated reasons and names none of them.
- *"The Compose test makes the `ViewModel` test redundant."* The UI test renders a state you handed it; the `ViewModel` test proves that state is produced correctly, in the right order, at the right time.
- *"Fakes at every layer means nothing real is tested."* Two of the five tests (DAO, API) use the real subsystem. That is the deliberate split.
- *"This is too much for one screen."* Four of the five run in under 100 ms with no device. The expensive one is optional per screen.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| A failure names its layer, so triage is instant | Requires interfaces at each seam (which you want anyway) |
| Four of five tests run on the JVM in milliseconds | Fakes are additional code to keep honest |
| No assertion is duplicated, so refactors break one test | Discipline needed to resist "just one more assertion" |
| The layer map doubles as an architecture review | Screens without clean layering cannot follow the pattern |
| New engineers can copy the spine for the next feature | Copying it *mechanically* creates low-value tests for trivial screens |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** give each risk one owner, one layer whose tests check it, and delete assertions that another layer already makes. Five test *classes* are the skeleton; each gets as many cases as it needs.

| Use the full spine | Use less | When |
|---|---|---|
| Any feature with network + persistence + state | ViewModel test only | A static screen with no data layer |
| A feature you expect to refactor | Repository + DAO only | A pure data pipeline with no UI yet |
| Onboarding a team to a testing standard | Whatever exists | Retrofitting an untested legacy screen: start with the DAO/API tests, which pay the most |
| Money, auth, or data-migration paths | — | Also add device and E2E coverage |

### 10 · 🔍 How to observe it
- Run the four JVM tests as one Gradle invocation and check the wall clock: `./gradlew :feature:bookmarks:testDebugUnitTest` should stay under a few seconds.
- Break the DAO's `ORDER BY` on purpose. Exactly one test should go red. If zero or three do, the spine is wrong.
- Coverage per module (not per app) shows which of the five layers is actually exercised.
- A test report where the DAO test is the slowest JVM test is normal; if the `ViewModel` test is slowest, something is running on a real dispatcher.

### 11 · 📚 References
- <https://github.com/cashapp/turbine>
- <https://github.com/android/nowinandroid>
- [09 · Architecture & Modularization](09-architecture-and-modularization.md)

---

## Screenshot & snapshot testing

### 1 · In one line
A screenshot test draws a piece of the screen, compares it with a picture that somebody approved, and fails if they differ.

### 2 · The problem it solves
All tests so far can pass while the screen is unusable. White text on a white background is still there, can be found by its text, and can be tapped. The same is true of a label that is cut off when the user chooses large letters, or of a 4 dp gap that became 40.

People would see it at once. But nobody looks at 60 screens, in light and dark, with small and large text, in English and Arabic, after every change. A program can: it draws each one and compares it with an approved picture, called a **golden** or reference image.

### 3 · Example
**Google's tool, from a preview.** Two switches in `gradle.properties` allow the experimental feature:

```properties
android.experimental.enableScreenshotTest=true
android.experimental.testSuiteSupport=true
```

The module's build file declares a suite:

```kotlin
android {
    testOptions {
        screenshotTests.create("screenshotTest") {
            engineVersion = "0.0.1-alpha16"
            targetVariants.add("debug")
            dependencies {
                implementation("androidx.compose.ui:ui-tooling:1.13.1")
                implementation("com.android.tools.screenshot:screenshot-validation-api:0.0.1-alpha16")
            }
        }
    }
}
```

The test is a preview with one more annotation. It goes in `src/screenshotTest/kotlin/`:

```kotlin
@PreviewTest
@Preview(name = "one bookmark", showBackground = true)
@Preview(name = "large font", fontScale = 2f, showBackground = true)
@Composable
fun OneBookmarkPreview() {
    BookmarksScreen(BookmarksUiState.Content(listOf(Bookmark("r8", "R8 guide"))), onRemove = {})
}
```

The first command draws the pictures and saves them as approved. The second draws again and compares:

```bash
./gradlew :app:updateDebugScreenshotTestDefaultTestSuite
./gradlew :app:testDebugScreenshotTestDefaultTestSuite
```

Look at the pictures before you commit them; from then on they are the truth. After the column was made 80 dp wide by "mistake", the second command failed. Every test of behaviour still passed.

```text
OneBookmarkPreview_one bookmark_{showBackground=true} FAILED
    ImageComparisonAssertionError: Size Mismatch.
    Reference image size: 410x212. Rendered image size: 210x393
OneBookmarkPreview_large font_{fontScale=2.0, showBackground=true} FAILED
    ImageComparisonAssertionError: Size Mismatch.
    Reference image size: 665x300. Rendered image size: 210x1226
```

An HTML report under `app/build/reports/tests/` shows the approved picture, the new one and the difference side by side. If the change was intended, run the first command again and commit the new pictures, so that a reviewer sees them.

**Roborazzi, as a design system actually configures it.** [Backpack](https://github.com/Skyscanner/backpack-android), Skyscanner's open-source design system, takes the pictures of all its Compose components through [one base class](https://github.com/Skyscanner/backpack-android/blob/main/app/src/test/java/net/skyscanner/backpack/compose/BpkSnapshotTest.kt). Shortened, as of December 2026. Notice that it fixes the device and the Android version, and that it can run in several variants:
```kotlin
@RunWith(BpkTestRunner::class)
@GraphicsMode(GraphicsMode.Mode.NATIVE)                       // real rasterisation, not no-op shadows
@Config(qualifiers = RobolectricDeviceQualifiers.SmallPhone, sdk = [35])  // pinned device + API
abstract class BpkSnapshotTest(private val tags: List<Any> = emptyList()) {

    private val variant = BpkTestVariant.current               // chosen by a -Dvariant system property

    @get:Rule val composeTestRule = createAndroidComposeRule<ComponentActivity>()

    @get:Rule val roborazziRule = RoborazziRule(
        composeRule = composeTestRule,
        captureRoot = composeTestRule.onRoot(),
        options = SnapshotUtil.roborazziOptions(variant.id, tags),
    )

    @Before fun setQualifiers() {
        if (variant.qualifier != null) RuntimeEnvironment.setQualifiers(variant.qualifier)
    }
}
```
Its list of variants covers what usually breaks:

| Variant | Mechanism | Regression it catches |
|---|---|---|
| `default` | Base theme | Ordinary visual drift |
| `themed` (views only; skipped for Compose) | Alternate theme resource | Hard-coded colours that ignore theming |
| `dm` (dark mode) | `+night` qualifier | Contrast failures, hard-coded light-only colours |
| `rtl` | `+ldrtl` qualifier + Arabic locale | Un-mirrored padding, `left`/`right` instead of `start`/`end` |

Goldens are written to a per-variant directory (`screenshots/oss/debug/<variant>`) so the four runs never overwrite each other. That matters once the variants run at the same time on a build server.

### 4 · Why it was designed this way
All these tools draw on your computer or on a device, and the differences follow from *what draws*:

| Tool | What draws | Runs | Status (December 2026) |
|---|---|---|---|
| **Compose Preview Screenshot Testing** | `layoutlib`, the renderer behind Android Studio's previews | On your computer, from `@Preview` functions | From Google, experimental. Built into AGP 9.5 as a *test suite* with engine `0.0.1-alpha16`. The earlier separate plugin, `com.android.compose.screenshot`, is no longer maintained |
| **Paparazzi** (Cash App) | `layoutlib` | On your computer, in `src/test` | Community project; the newest release is 2.0.0-alpha06 |
| **Roborazzi** | Robolectric with `@GraphicsMode(NATIVE)`, Android's own drawing code compiled for your computer | On your computer, in `src/test` | Community project; 1.84.0 |
| Device screenshots | The device's graphics chip | Emulator or phone | Truest to life, and slowest |

Google's tool uses `@Preview`, which most Compose projects already have, and gets its variations from the preview's parameters: night mode, font scale, device. Roborazzi runs inside an ordinary Robolectric test, so you can tap and scroll first and take the picture then. Paparazzi needs neither Robolectric nor a running app.

### 5 · 🏗️ How it works internally
The golden workflow is identical everywhere: **record → commit → validate → review**.

1. A record task renders each case and writes a PNG to a reference directory (`{module}/src/{suite}{Target}{Variant}/reference` for the AGP suite, for example `src/screenshotTestDefaultDebug/reference`; a path of your choice for Paparazzi and Roborazzi).
2. The images are committed, so a reviewer sees the pixels in the pull request.
3. A validate task re-renders and compares pixel-by-pixel (or with a configured threshold).
4. Failures produce an HTML report with reference / actual / diff triplets.

The comparison itself is the subtle part. A strict comparator fails on a single changed pixel; a percentage threshold trades false failures for missed regressions. Roborazzi exposes a change-threshold option for exactly this reason. Choose deliberately: near-zero tolerance for icons and small components, a small tolerance for text-heavy screens where anti-aliasing noise is unavoidable.

### 6 · ⚠️ Caveats & gotchas
**The false-diff catalogue** — every one of these produces a red build with no product change:

| Cause | Why the pixels move | Mitigation |
|---|---|---|
| **Font rendering** | The host JVM's font stack (FreeType) rasterises differently from the device's HarfBuzz/Skia pipeline; bundled font versions also change | Generate and validate on the *same* environment; bundle the fonts you assert on |
| **Anti-aliasing** | Sub-pixel coverage differs between renderers, GPU vendors, and even Skia versions | Small tolerance threshold; avoid diagonal/curved hairlines in goldens |
| **API level** | Platform themes, default typefaces, ripple implementations, and emoji fonts change between releases | Pin `sdk =` / `apiLevel` and record per API level if you must support several |
| **Density & device** | dp→px rounding shifts text baselines by a pixel | Pin the device qualifier (as Backpack does) |
| **Locale & emoji** | ICU and emoji font updates change glyphs and line breaking | Pin locale; avoid emoji in goldens unless emoji *is* the subject |
| **JDK / AGP / layoutlib upgrade** | The renderer itself changed | Expect a bulk regeneration — and review a sample, not zero |
| **Dev machine vs CI** | macOS vs Linux font stacks differ | Record goldens in the same container CI uses |
| **Animations & timing** | A capture mid-transition | Disable animations; use `mainClock.autoAdvance = false` and capture at a fixed frame |
| **Non-determinism in content** | Timestamps, random IDs, network images | Inject fixed clocks/IDs; use local placeholder drawables |

Operational caveats:
- **Auto-updating goldens defeats the mechanism.** A CI job that regenerates and commits references turns every regression into an approved change. Regeneration must be a human action with a visible diff.
- **Golden storage grows fast.** Hundreds of components × four variants × two API levels is thousands of PNGs. Budget repository size, consider Git LFS, and prune dead goldens when components are deleted.
- **Screenshots prove nothing about accessibility.** A screenshot cannot see a missing `contentDescription`, a 24 dp touch target, or an unannounced state change. Pair them with semantics assertions.
- **Parallel execution needs per-variant output paths** — see the Backpack example above.

### 7 · 🧠 Misconceptions
- *"Paparazzi and Roborazzi are official."* Both are community projects (Cash App and takahirom respectively). The Google-backed option is Compose Preview Screenshot Testing in AGP, which is still experimental.
- *"Screenshot tests replace UI tests."* They assert appearance only; nothing about clicks, state transitions, or navigation.
- *"A tolerance threshold makes them reliable."* It makes them *quieter*. Too generous a threshold hides exactly the subtle spacing regressions the tests exist to catch.
- *"Only design systems need them."* Any team shipping theming, RTL, or large font support benefits — those three are where visual regressions cluster.
- *"They must run on a device to be meaningful."* Host rendering catches the overwhelming majority of visual regressions at a fraction of the cost; devices remain useful for final fidelity.

### 8 · ✅❌ Pros & cons
| Approach | Speed | Fidelity | Maintenance | Notes |
|---|---|---|---|---|
| AGP preview screenshot tests | Fast (host) | Preview-level | Low — reuses existing `@Preview`s | Experimental; the setup and task names changed in 2026 and may change again |
| Paparazzi | Fastest (no Robolectric) | layoutlib-level | Medium | No interaction before capture |
| Roborazzi | Fast (host + Robolectric) | Native graphics | Medium | Can interact, scroll, and set state before capturing |
| Device screenshots | Slow | Highest | High | Emulator/GPU variance adds its own flakes |
| No screenshot tests | — | — | — | Visual regressions are found by users |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** treat golden images as reviewed artifacts with an owner. 🟠 Choose the tool by who must maintain it: Google-backed for app teams, community tools for maximum control.

| Use | Instead of | When |
|---|---|---|
| Screenshot test | Compose semantics test | Spacing, colour, typography, RTL, theming, font scale |
| Compose semantics test | Screenshot test | Behaviour, state, accessibility, click wiring |
| AGP preview screenshot tests | Community tools | An app team that already writes `@Preview`s and wants a Google-supported path |
| Roborazzi | Paparazzi | You need to interact with the UI (scroll, click, set state) before capturing |
| Paparazzi | Roborazzi | You want the fastest possible pure-render snapshots with no Robolectric sandbox |
| Device screenshots | Host rendering | Final release verification of a visually critical surface |
| Manual design review | Any automation | One-off exploratory work; automation is for regressions |

### 10 · 🔍 How to observe it
- The HTML diff report (reference / actual / diff) is the primary artifact — publish it as a CI artifact and link it from the failing check.
- Match percentage and image dimensions in the report distinguish "one pixel of anti-aliasing" from "the layout collapsed".
- `git log --stat -- '**/screenshots/**'` shows who regenerated goldens and when — a golden update with no corresponding UI change deserves a question.
- Recording locally and running `git diff --stat` before committing shows the blast radius of a token change.

### 11 · 📚 References
- <https://developer.android.com/studio/preview/compose-screenshot-testing-with-testsuites>
- <https://developer.android.com/studio/preview/compose-screenshot-testing> (the older plugin)
- <https://developer.android.com/studio/preview/compose-screenshot-testing-release-notes>
- <https://github.com/cashapp/paparazzi>
- <https://github.com/takahirom/roborazzi>
- <https://github.com/Skyscanner/backpack-android>

---

## Testing strategy on Android

### 1 · In one line
Decide for each risk which kind of test can see it, take the cheapest one, and be clear about what you leave unchecked.

### 2 · The problem it solves
You have now met all the tools. The question from the opening returns at a larger scale: a team has 40 screens, a build server and limited patience. What should it have?

Before Robolectric there were only two choices: test plain logic on the computer, or start an emulator for everything else. Most teams chose the emulator and wrote hundreds of tests for it. Then the suite took 45 minutes and three runs in a hundred failed by accident. When red can be turned green by pressing *retry*, red means nothing, and the tests might as well not exist.

So it helps to talk about cost before writing a test. Google sorts tests by size. A **small** test runs in one process, without network or waiting. A **medium** one may use several parts of one computer. A **large** one needs a device or a real server.

### 3 · Example
Some of the strategy is in the build file. These settings make tests give the same result everywhere: no animations, and a fixed time zone and language.

```kotlin
// build.gradle.kts — the strategy is partly a build configuration decision.
android {
    testOptions {
        // Espresso and Compose both fail unpredictably while system animations run.
        animationsDisabled = true

        unitTests {
            // Robolectric needs merged resources + test_config.properties on the test classpath.
            isIncludeAndroidResources = true
            // 🔴 Leave this false. `true` makes every un-shadowed framework call silently
            // return 0/null, so tests "pass" while asserting on default values.
            isReturnDefaultValues = false

            all {
                // Locale/time zone leak in from the build machine otherwise: a CI runner in UTC
                // and a laptop in IST disagree about every date-formatting assertion.
                it.systemProperty("user.timezone", "UTC")
                it.systemProperty("user.language", "en")
                it.maxParallelForks = (Runtime.getRuntime().availableProcessors() / 2).coerceAtLeast(1)
            }
        }
    }
}
```

And some of it is a table that a team can agree on:

| Risk | Cheapest layer that can see it | Layer that cannot see it, and why |
|---|---|---|
| Domain rule, formatting, reducers | JVM unit test | — |
| Debounce, retry, timeout ordering | `runTest` + virtual time | Device tests: real time makes them slow and flaky |
| Resource qualifiers, plurals, themes | Robolectric | JVM: no resource table |
| SQL correctness | In-memory Room (instrumented or Robolectric) | Mocked DAO: asserts your own mock |
| Schema migration | `MigrationTestHelper` with a database *file* | In-memory Room: it always starts with the newest schema |
| Retrofit path/headers/converters/interceptors | `MockWebServer` | Mocked API interface: bypasses the whole stack |
| Activity recreation, permissions, back behaviour | Instrumented test | Robolectric: shadow lifecycle is an approximation |
| Process death and state restoration | Instrumented + `SavedStateHandle`/persistence assertions | Rotation tests: `ViewModel` survives them |
| Visual regression, RTL, font scale | Screenshot test | Semantics tests: they never look at pixels |
| Startup and jank regressions | Macrobenchmark on a fixed physical device | Emulator: thermal and scheduler noise swamp the signal |
| R8-only crashes (reflection, keep rules) | Instrumented smoke test on a **minified** build | Any debug-variant test |

### 4 · Why it was designed this way
The sizes describe what a test *needs*, not which part of the app it covers. The annotations `@SmallTest`, `@MediumTest` and `@LargeTest` from `androidx.test.filters` can be used to choose what to run (`-e size small`).

**What about the pyramid?** Many books draw one: about 70 % small tests, 20 % medium, 10 % large. The picture assumes test cost scales with the *number of components* under test. On Android it scales with **device acquisition**: emulator boot, APK install, and (with Orchestrator) instrumentation restart per test dominate everything else. That has two consequences the pyramid does not model:

- Two tests at the same "layer" can differ 100× in cost (a `MockWebServer` test vs. a Test Lab run of the same flow), so "how many at each layer" is the wrong question.
- Some products legitimately invert the shape. A design-system library's most valuable tests are hundreds of screenshot tests, because its public API *is* pixels. A payments app justifies expensive device E2E on the checkout path because the cost of the escape dwarfs the cost of the suite.

The useful question is not "is my pyramid pretty?" but **"which risk escapes to users if this layer disappears?"**

### 5 · 🏗️ How it works internally
Two Gradle source sets map to two entirely different execution models:

| Source set | Gradle task | Runtime | Android framework |
|---|---|---|---|
| `src/test` | `testDebugUnitTest` | Host JVM, forked by Gradle's `Test` task | Absent, unless Robolectric supplies it |
| `src/androidTest` | `connectedDebugAndroidTest`, or `<device>DebugAndroidTest` for managed devices | App process on device/emulator, driven by `am instrument` | Real, including `system_server`, Binder, and the OEM's framework |

For local tests, AGP's `testOptions.unitTests` controls the harness: `isReturnDefaultValues = true` replaces the "not mocked" exception with `0`/`null`/`false`, and `isIncludeAndroidResources = true` packages merged resources plus the `com/android/tools/test_config.properties` file Robolectric reads to find them.

The "device matrix" that instrumented tests are supposed to cover has more axes than teams usually enumerate: API level, form factor and `smallestScreenWidthDp`, density, font scale, locale and layout direction, memory class, GMS presence, and OEM framework modifications. You cannot cover the product of those; you choose a handful of representative points and accept the rest as monitored risk (see [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md)).

### 6 · ⚠️ Caveats & gotchas
- **`isReturnDefaultValues = true` is a confidence destroyer.** `TextUtils.isEmpty("")` returns `false`, which is wrong, and `getString()` returns `null`. A test then passes or fails because of these invented answers. Prefer Robolectric for code that genuinely touches the framework.
- **Emulator resource starvation is the #1 cause of CI-only failures.** Each AVD wants roughly two cores and 1.5–2 GB. Four shards on a 4-core runner produce input-dispatch timeouts, `NoMatchingViewException`, and Compose idling timeouts that never reproduce on a developer machine with 10 cores.
- **`targetSdk` 36 changed back handling.** With predictive back enabled, `onBackPressed()` is no longer called; a legacy test that pressed back and asserted a dialog closed can stay green while real back navigation breaks. Test through `OnBackPressedDispatcher` callbacks or `Espresso.pressBack()` against the real behaviour.
- **Orientation and resize locks are ignored at `sw ≥ 600dp` on API 36+.** "We lock portrait" is no longer a reason to skip configuration-change tests — the system will recreate your Activity anyway.
- **Tests that never run a minified build miss a whole failure class.** Reflection-based JSON, `Class.forName`, and enum-by-name lookups fail only after R8 renames them. See [16 · Gradle, Build & R8](16-gradle-build-r8-delivery.md).

### 7 · 🧠 Misconceptions
- *"The pyramid ratio is the goal."* The published Android guidance is explicitly risk-based; the ratio is an output of your risk profile, not an input.
- *"Instrumented means end-to-end."* An instrumented test can be a 20 ms DAO query check. Runtime environment and scope are independent axes.
- *"More tests mean more confidence."* Ten tests that assert `assertNotNull(result)` lower confidence, because they consume the CI budget that a real assertion needed.
- *"If it passes on the emulator it passes on devices."* Emulator images are AOSP builds. OEM framework changes — aggressive process killing, custom permission dialogs, modified `WindowManager` behaviour — are exactly what the emulator does not model.

### 8 · ✅❌ Pros & cons
| Layer | Typical wall-clock per test | Fixed setup cost | What it buys | What it costs |
|---|---|---|---|---|
| JVM unit | single-digit ms | JVM fork ~1 s per module | Logic, ordering, error mapping | Zero framework truth |
| Robolectric | tens–hundreds of ms | Sandbox + `android-all` jar (~100 MB, downloaded once), a few seconds on first class load | Resources, lifecycle, Looper, SQLite | Shadow fidelity risk |
| Instrumented (local emulator) | hundreds of ms–seconds | Emulator boot 30–90 s, APK install 5–20 s, Orchestrator ~1 s per test | Real framework, real renderer | Slow, flake-prone, needs hardware |
| Device farm / Test Lab | seconds–minutes | Upload + provisioning per run | OEM and real-device truth | Highest cost, slowest feedback, per-minute billing |

> 🟡 Figures are typical orders of magnitude on 2026 CI hardware, not benchmarks. Measure your own with `--profile`.

### 9 · 🎯 When to use / avoid
🟢 **Do this:** pick the cheapest layer that can actually observe the risk, and be explicit about which risks each layer cannot see.

| Use | Instead of | When |
|---|---|---|
| JVM unit test | Robolectric | The code does not need `Context`, resources, or a `Looper` |
| Robolectric | Instrumented test | You need resources/lifecycle/Looper and the behaviour is not OEM- or GPU-sensitive |
| Instrumented test | Robolectric | Permissions, real rendering, IPC, process death, or anything you would be embarrassed to be wrong about |
| Managed device (GMD) | Ad-hoc emulator | CI needs a reproducible image; see [E2E & device farms](#e2e--device-farms) |
| Test Lab matrix | Local emulator | You are validating a release candidate across OEMs and API levels |
| Production monitoring | Another test layer | The risk is unbounded (network conditions, OEM battery killers) — see [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md) |

### 10 · 🔍 How to observe it
- `./gradlew testDebugUnitTest --profile` → `build/reports/profile/*.html` shows where test time actually goes.
- Unit test reports: `<module>/build/reports/tests/testDebugUnitTest/index.html`; machine-readable XML in `build/test-results/`.
- Instrumented reports: `<module>/build/reports/androidTests/connected/`.
- `adb shell am instrument -w -e size small com.example.app.test/androidx.test.runner.AndroidJUnitRunner` runs only small-annotated tests.
- `adb logcat -s TestRunner:V` streams per-test start/finish events, which is how you catch a suite that dies mid-run.

### 11 · 📚 References
- <https://developer.android.com/training/testing/fundamentals>
- <https://developer.android.com/training/testing/fundamentals/what-to-test>
- <https://developer.android.com/training/testing/local-tests>
- <https://developer.android.com/training/testing/instrumented-tests>

---

## Flaky test triage

### 1 · In one line
A flaky test passes and fails without a change in the code. Something it depends on is not under its control, and the work is to find out what.

### 2 · The problem it solves
In the opening, a test failed only at night because it depended on the time without saying so. One such test is a nuisance. Many of them destroy the value of all the others.

The arithmetic is merciless. Suppose each test fails by accident once in 1,000 runs, which sounds excellent. With 500 tests, the chance that all pass is 0.999⁵⁰⁰ ≈ 0.606. So about two runs in five are red with nothing wrong. With 1,000 tests it is nearly two in three. People learn to press *retry* without reading, and one day they do it to a real bug.

### 3 · Example
**A routine for one flaky test.**

1. **Collect.** Save the failure text, the time, the machine, and which tests ran before it.
2. **Repeat.** Run it alone 50 times, then with its whole class, then with the whole module. If it fails only in company, it shares something with another test. If it fails alone, the hidden input is inside it: time, chance, threads, or the machine.
3. **Name the hidden input**, using the table in the next subsection. Give it a fixed value in the test, one that makes it fail every time.
4. **Decide where the fault is.** If the app would also be wrong with that value, repair the app and keep the test. If only the test assumed too much, repair the test.
5. **If you cannot do it today**, move the test to a list that runs but does not block others, with a name and a date beside it.

```kotlin
// ❌ Three hidden inputs: a real clock, a shared object, and a sleep.
class SessionTest {
    @Test fun sessionExpiresAfterOneHour() {
        Analytics.instance.reset()                 // shared global; another test may re-init it
        val session = Session(startedAt = System.currentTimeMillis())
        Thread.sleep(1_000)                        // costs a second and proves nothing about an hour
        assertThat(session.isExpired()).isFalse()  // the name promises "expires"; nobody checks it
    }
}
```
The repaired version needs a clock that the test can move. Java's `Clock` is made for that:

```kotlin
class MutableClock(private var now: Instant) : Clock() {
    fun advanceBy(duration: kotlin.time.Duration) { now = now.plusMillis(duration.inWholeMilliseconds) }
    override fun instant(): Instant = now
    override fun getZone(): ZoneId = ZoneOffset.UTC
    override fun withZone(zone: ZoneId): Clock = Clock.fixed(now, zone)
}
```

```kotlin
// ✅ Everything the result depends on is in the test.
class SessionTest {
    private val clock = MutableClock(Instant.parse("2026-08-01T10:00:00Z"))
    private val analytics = FakeAnalytics()

    @Test fun `a session expires exactly one hour after it starts`() {
        val session = Session(startedAt = clock.instant(), clock = clock, analytics = analytics)

        clock.advanceBy(59.minutes)
        assertThat(session.isExpired()).isFalse()

        clock.advanceBy(1.minutes)          // exactly one hour
        assertThat(session.isExpired()).isTrue()
        assertThat(analytics.events).containsExactly("session_expired")
    }
}
```
**Finding tests that depend on each other.** JUnit 4 runs the tests of a class in a fixed but arbitrary order, so a hidden dependency can sleep for years. Since 4.13 you can mix the order:

```kotlin
class Shuffled : Ordering.Factory {
    override fun create(context: Ordering.Context): Ordering =
        Ordering.shuffledBy(java.util.Random(System.getProperty("test.seed", "1").toLong()))
}

@OrderWith(Shuffled::class)
class SessionStateTest {
    @Test fun signedOutByDefault() { assertThat(Session.user).isNull() }
    @Test fun signsIn() { Session.user = "asha"; assertThat(Session.user).isEqualTo("asha") }
    @Test fun greetsByName() { assertThat(greeting("asha")).isEqualTo("Hello, asha") }
}
```

A Java version of this class was run with the seeds 1 to 8. Seven orders passed. Seed 1 put `signsIn` first, and `signedOutByDefault` failed with `expected null, but was:<asha>`. Use a different seed for each run and print it, so that you can repeat the order that failed. The tests run in a process that Gradle starts, so the seed must be handed on:

```kotlin
android.testOptions.unitTests.all {
    it.systemProperty("test.seed", providers.gradleProperty("testSeed").getOrElse("1"))
}
```

This mixes the tests *within* a class. Dependencies between classes show up when you run a class alone, or with a different `maxParallelForks`, because Gradle, and not JUnit, decides which class runs when.

```bash
# Cheap flake hunt: run the same target repeatedly and look for a non-deterministic result.
for i in $(seq 1 20); do
  ./gradlew :app:testDebugUnitTest --rerun -PtestSeed=$i --quiet || echo "FAILED with seed $i"
done
```

### 4 · Why it was designed this way
There are only a few usual causes, and each has a repair that removes it for good. Find your symptom on the left.

| Symptom | Likely cause | Structural fix |
|---|---|---|
| Fails only on CI, passes locally | Emulator CPU/RAM starvation; parallel forks | Fewer shards per runner; ATD images; measure host load before blaming the test |
| Fails when run with the suite, passes alone | Shared mutable state (singleton, static, `object`, `Dispatchers.Main`) | Reset in `@After`; inject instead of `object`; `resetMain()` |
| Fails only when tests run in a different order | Order dependence — one test seeds state another needs | Make every test create its own state; run with a randomised order to expose it |
| Intermittent "view not found" / timeout | Animation still running, or async work Espresso cannot see | `animationsDisabled`; inject a `TestDispatcher`; `mainClock.autoAdvance = false` |
| Passes with `Thread.sleep(2000)`, fails at 500 ms | Racing a real async operation | Delete the sleep; make the dependency deterministic or idle-aware |
| Fails at 00:00, month ends, or in another timezone | Real `System.currentTimeMillis()` / `LocalDate.now()` | Inject a fixed `Clock` |
| Fails when the network is slow or offline | Real network call in a test | MockWebServer or a fake |
| Fails after an unrelated test fails | Leaked coroutine/dispatcher, or an unclosed resource | `runTest` + `backgroundScope`; close DB/server in `@After` |
| Port already in use (`BindException`) | Fixed MockWebServer port under parallel forks | Ephemeral ports: `server.start()` with no argument |
| Screenshot diff with no UI change | Font/AA/API/host differences | Pin device, SDK, locale; record in the CI environment |
| Fails ~1 in 50 with no pattern | Genuine concurrency bug in production code | Do not touch the test — this is the bug you built the suite to find |

### 5 · 🏗️ How it works internally
Detection needs history, not a single run. A practical pipeline:
1. Every CI run publishes JUnit XML per test.
2. A collector stores `(test id, run id, commit, result, duration)`.
3. A test whose result differs across runs on the *same commit* — or that fails and then passes on retry — is marked flaky automatically.
4. Flaky tests are moved to a quarantine tag that runs in a non-blocking job, with an owner and a due date.
5. A dashboard ranks by flake rate × runtime so triage is ordered by pain.

The retry mechanism is what makes step 3 possible, which is why "retries are always wrong" is too strong: retries are a *detector*, and only harmful when they silently pass.

### 6 · ⚠️ Caveats & gotchas
- **A "flaky" test is sometimes a real concurrency bug.** Before deleting or retrying, ask whether the production code has the race. This is the single most valuable thing flaky triage produces.
- **`--num-flaky-test-attempts` and Gradle retry plugins hide the signal** unless the retry is *recorded*. Configure them to report the flake, not just to pass.
- **Quarantine without ownership is deletion with extra steps.** Attach an owner and a deadline, and delete tests that expire — an unowned quarantined test is a lie about coverage.
- **`Dispatchers.setMain` without `resetMain`** leaks a test dispatcher into every later test in the same JVM fork. This is the most common "passes alone, fails in suite" cause in Kotlin projects.
- **Robolectric and Gradle reuse JVM forks.** Static state survives between test *classes*, not just methods.
- **Emulator flakes look like test flakes.** Check host CPU, RAM, and disk before spending a day on the test.
- **Timeouts are not fixes.** Raising a timeout converts a fast red into a slow red.

### 7 · 🧠 Misconceptions
- *"A test that fails 1 in 100 is nearly reliable."* Multiplied across a suite, it is the dominant cause of red builds.
- *"Retries make the suite reliable."* They make it *green*. Reliability is a property of determinism.
- *"Flakes are inevitable in UI tests."* Most are caused by real time, real network, animations, or shared state — all removable.
- *"Deleting a flaky test loses coverage."* An unreliable test provides negative information; delete it or fix it, but never leave it.
- *"It only fails on CI, so it is a CI problem."* CI differs in parallelism, CPU, and ordering — which is exactly what exposes latent test bugs.

### 8 · ✅❌ Pros & cons
| Response to a flake | ✅ Pros | ❌ Cons |
|---|---|---|
| Diagnose and fix the cause | Removes the whole class permanently | Costs hours; sometimes needs production changes |
| Quarantine with owner + deadline | Keeps the gate trustworthy while work is scheduled | Coverage gap during quarantine |
| Auto-retry with reporting | Unblocks the queue; provides detection data | Masks failures if reporting is ignored |
| Auto-retry silently | Fastest to set up | Destroys the meaning of green; regressions ship |
| Delete the test | Honest about what is actually verified | Real coverage loss if the test was valuable |
| Increase the timeout | One-line change | Slower suite, same nondeterminism |

### 9 · 🎯 When to use / avoid
🔴 **Avoid:** re-running until green. Every tolerated flake teaches the team that red means "try again", and the first real regression is ignored the same way.

| Use | Instead of | When |
|---|---|---|
| Root-cause fix | Retry | The cause is in the triage table above — which is most of the time |
| Quarantine | Blocking the queue | The cause is unknown and the team is blocked *today* |
| Retry with reporting | Retry silently | You need flake statistics to prioritise |
| Fixing production code | Fixing the test | The nondeterminism is a genuine race |
| Deleting | Quarantining | The test asserted implementation details nobody wants to keep |

### 10 · 🔍 How to observe it
- JUnit XML from every CI run, aggregated by test id — the flake rate is the only number that matters.
- The `--rerun` loop above catches ~1-in-20 flakes locally in a few minutes.
- Randomised test ordering surfaces order dependence deterministically.
- `./gradlew :app:testDebugUnitTest --tests 'com.example.SessionTest'` in isolation vs in the full suite is the fastest discriminator for shared state.
- Test Lab videos and logcat identify emulator-level causes (ANRs, low memory kills) that no local run reproduces.

### 11 · 📚 References
- <https://developer.android.com/kotlin/coroutines/test>
- <https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/>
- <https://github.com/square/okhttp/tree/master/mockwebserver>

---

## Coverage & quality gates

### 1 · In one line
Coverage tells you which lines ran during the tests. It does not tell you whether anybody checked the result.

### 2 · The problem it solves
"Do we have enough tests?" A tool can colour every line that ran while the tests were running. Lines that never ran are certainly not tested, and that is useful to see: often it is the error handling.

The opposite does not hold. The first exercise at the end of this chapter has a test with no assertion at all, and it colours its lines like any other. So a high number may mean good tests or empty ones. A second method, **mutation testing**, tells them apart: it puts a small mistake into your code and looks whether any test fails.

### 3 · Example
This function calculates a price after a discount, in the smallest unit of money (paise or cents). The test below runs every line of it, so coverage is 100 %:
```kotlin
// :domain
fun discountedPrice(priceMinor: Long, discountPercent: Int): Long =
    priceMinor - (priceMinor * discountPercent / 100)
```
The price is a `Long` for a reason. With `Int`, the multiplication by up to 100 overflows for prices above 21,474,836 paise, which is about ₹2.15 lakh, and the result is a wrong amount without any error.
```kotlin
// ❌ 100% coverage, and almost nothing is checked.
@Test fun discountedPrice_isCovered() {
    val result = discountedPrice(priceMinor = 1_000, discountPercent = 0)
    assertThat(result).isEqualTo(1_000)
}
```
Now make mistakes on purpose. Change `-` to `+`, so that a discount raises the price: with a discount of 0 the result is still 1,000, and the test passes. Change `/ 100` to `* 100`: still 1,000. A changed program that no test notices is called a **surviving mutant**. (Others die: changing `*` to `/` divides by zero, and returning 0 fails.) The line is green, and a discount that works backwards would be shipped.

```kotlin
// ✅ Same coverage. Now those mutants die.
@Test fun `applies a percentage discount`() {
    assertThat(discountedPrice(priceMinor = 2_000, discountPercent = 25)).isEqualTo(1_500)
}

@Test fun `a full discount makes it free`() {
    assertThat(discountedPrice(priceMinor = 2_000, discountPercent = 100)).isEqualTo(0)
}

@Test fun `a fraction of a paisa is rounded in the shop's favour`() {
    // 999 * 33 / 100 = 329 (whole numbers only), so 670. The exact price is 669.33.
    assertThat(discountedPrice(priceMinor = 999, discountPercent = 33)).isEqualTo(670)
}
```
With `+` for `-` the first test now fails, and so it does with `*` for `/`. Changing `100` to `10` fails all three. The third test also records a decision about rounding. If somebody later calculates with `Double`, it fails, and the team can decide whether that was intended.

```kotlin
// build.gradle.kts — a ratchet, not a target. 🟡 Kover 0.9.x DSL; the shape changed at 0.8.
kover {
    reports {
        verify {
            rule {
                minBound(72)   // today's actual number, raised only when it is exceeded
            }
        }
    }
}
```
```bash
./gradlew koverHtmlReport koverVerify
```

### 4 · Why it was designed this way
JaCoCo instruments bytecode and records branch/line execution; Kover wraps the same idea with first-class Kotlin support (inline functions, coroutines-generated classes) and a Gradle-native DSL. Neither can see assertions, because "did anything verify this?" is not a property of the execution trace.

Mutation testing was designed to close that hole. PIT rewrites your compiled bytecode into small **mutants** — `>` becomes `>=`, `+` becomes `-`, a return value becomes a constant, a call is removed — then runs the tests that cover the mutated line. A mutant that dies (some test fails) proves an assertion depends on that behaviour. A mutant that **survives** proves the line is executed but unverified. That is the signal coverage was always a proxy for.

### 5 · 🏗️ How it works internally
- **JaCoCo on Android** needs `enableUnitTestCoverage` / `enableAndroidTestCoverage` on the build type; the report task must be pointed at Kotlin output (`build/tmp/kotlin-classes/<variant>`) as well as Java classes, and at the `.exec`/`.ec` files produced by unit and connected runs respectively. Merging the two is the usual source of "our coverage dropped 30%" reports.
- **Kover** applies as a plugin, discovers variants itself, and produces `koverHtmlReport`, `koverXmlReport`, and `koverVerify`. It understands Kotlin inline functions, which JaCoCo attributes to the call site.
- **PIT** runs against JVM bytecode. On pure Kotlin/Java modules it works directly; on Android modules it needs to be pointed at the variant class output and the unit-test classpath, which is why mutation testing usually lives in `:domain`/`:data` modules where the logic worth mutating is anyway. 🟡 The Android wiring depends on the community Gradle plugin you choose — verify against its current docs.

### 6 · ⚠️ Caveats & gotchas
- **Coverage counts execution, not verification.** A test with no assertions at all produces identical coverage to a thorough one.
- **A percentage target changes behaviour, not quality.** Teams reach 80% by testing getters, generated code, and `toString()`, while the branch that actually mishandles a 401 stays uncovered. Goodhart's law applies precisely.
- **Generated code skews everything.** Hilt components, Room DAO implementations, `data class` `copy`/`equals`, serialization adapters, and Compose lambdas inflate or deflate the number depending on how you filter. Exclude them explicitly or the metric is noise.
- **Inline functions are attributed to the caller** by JaCoCo — a Kotlin-specific reason Kover reports different numbers for the same tests.
- **Mixing unit and instrumented coverage double-counts** lines executed in both, and the merge step is fragile.
- **Mutation testing is slow.** Every mutant runs the covering tests; a large module can take an hour. Restrict it to modules with real logic, and run it nightly.
- **Equivalent mutants exist.** Some surviving mutants are semantically identical to the original and can never be killed. A 100% mutation score is not a goal.
- **Flaky tests corrupt every metric above.** A suite that is re-run until green reports coverage for runs that also failed.

### 7 · 🧠 Misconceptions
- *"90% coverage means the code works."* It means 90% of lines ran. Nothing more.
- *"Low coverage always means low quality."* A thin UI module with high-value tests at the ViewModel boundary can be more trustworthy than a 95% module full of assertion-free tests.
- *"Coverage should be uniform."* Weight it: domain and data logic high, generated and glue code low.
- *"Mutation testing replaces coverage."* It needs coverage first — a mutant on an unexecuted line is simply not run.
- *"Quarantining a flaky test is giving up."* Leaving it in the gate is giving up; quarantine with an owner and a deadline is triage.

### 8 · ✅❌ Pros & cons
| Gate | ✅ What it buys | ❌ What it costs |
|---|---|---|
| Coverage report | Cheap visibility of untested areas | Zero information about assertion quality |
| Coverage ratchet | Prevents erosion without gaming | Needs per-module baselines and maintenance |
| Fixed % threshold | Simple to explain | Actively rewards low-value tests |
| Mutation score (PIT) | The strongest automated signal that tests assert | Minutes-to-hours runtime; equivalent-mutant noise |
| Flake quarantine | Keeps the gate trustworthy | Needs ownership or the quarantine becomes a graveyard |
| Test naming/data-builder conventions | Failures explain themselves | Only enforceable by review |

### 9 · 🎯 When to use / avoid
🟠 **Judgement call:** coverage is a good *dashboard* and a terrible *target*. Gate on ratchets and mutation score, not on a round number someone picked in a meeting.

| Use | Instead of | When |
|---|---|---|
| Coverage ratchet | Fixed % target | Always — it improves monotonically without gaming |
| Kover | JaCoCo | Kotlin-first projects; inline functions and less wiring |
| JaCoCo | Kover | Mixed Java/Kotlin, or existing tooling expects JaCoCo XML |
| Mutation testing | More coverage | Domain/data modules with real branching logic |
| Code review | Any automated gate | Judging whether a test asserts the *right* thing |
| Nothing | A gate you will bypass | A metric everyone overrides is worse than none |

### 10 · 🔍 How to observe it
- `./gradlew koverHtmlReport` → `build/reports/kover/html/index.html`, drillable to the line.
- PIT's HTML report lists surviving mutants per line — read it as a to-do list of missing assertions, not as a score.
- Track coverage per module over time; a single repo-wide number hides exactly the module that is degrading.
- Diff coverage (coverage of changed lines only) on pull requests is far more actionable than absolute totals.

### 11 · 📚 References
- <https://github.com/Kotlin/kotlinx-kover>
- <https://www.jacoco.org/jacoco/>
- <https://pitest.org/>
- <https://developer.android.com/training/testing/fundamentals/what-to-test>

---

## Anti-patterns

### 1 · In one line
Eight habits that seem helpful when you write one test and make a thousand of them slow, fragile and ignored.

### 2 · The problem it solves
"I don't like this test" does not help anybody in a review. "This test checks how the code works, not what it does" does. This section gives names to the usual faults, so that you can recognise them, in your own tests first, and say what to write in their place.

### 3 · Example
```kotlin
// ❌ Asserts the call graph. Breaks on any refactor, catches no bug.
@Test fun loadsBookmarks() = runTest {
    val repo = mockk<BookmarksRepository>()
    coEvery { repo.getBookmarks() } returns listOf(Bookmark("1", "R8"))
    val analytics = mockk<Analytics>(relaxed = true)
    val viewModel = BookmarksViewModel(repo, analytics)

    viewModel.refresh()
    advanceUntilIdle()

    coVerify(exactly = 1) { repo.getBookmarks() }   // an implementation detail
    verify { analytics.log("bookmarks_loaded") }    // a second implementation detail
    // Nothing here asserts what the user actually sees.
}
```
```kotlin
// ✅ Asserts observable behaviour. Survives caching, batching, and re-layering.
@Test fun `loading surfaces bookmarks to the UI`() = runTest {
    val repository = FakeBookmarksRepository(listOf(Bookmark("1", "R8 analyzer")))
    val viewModel = BookmarksViewModel(repository, FakeAnalytics())

    viewModel.uiState.test {
        assertThat(awaitItem()).isEqualTo(BookmarksUiState.Loading)
        assertThat(awaitItem()).isEqualTo(
            BookmarksUiState.Content(listOf(Bookmark("1", "R8 analyzer")))
        )
        cancelAndIgnoreRemainingEvents()
    }
}
```
```kotlin
// ❌ Sleeps, shares state, and asserts on a log line.
@Test fun t1_syncsThenShowsToast() {
    SyncManager.start()                        // global singleton mutated by other tests
    Thread.sleep(3_000)                        // hopes 3s is enough
    assertThat(TestLogger.lines).contains("sync complete")
}

// ✅ Deterministic, isolated, behaviour-asserting.
@Test fun `sync marks the account as up to date`() = runTest {
    val fakeClock = MutableClock(Instant.parse("2026-08-01T10:00:00Z"))
    val syncManager = SyncManager(FakeApi(), FakeAccountStore(), fakeClock)

    syncManager.sync()

    assertThat(syncManager.state.value).isEqualTo(SyncState.UpToDate(fakeClock.instant()))
}
```

### 4 · Why it was designed this way
Each of these makes one test easier today and all tests worse later. Mocking everything makes one test easy to write and the whole suite fragile. `Thread.sleep` makes one test pass today and the suite slow forever. A single giant E2E suite is easy to justify ("it covers everything") and impossible to debug. The pattern is always the same: cheap now, expensive at scale.

| # | Anti-pattern | Symptom in review | Replacement |
|---|---|---|---|
| 1 | Testing implementation details | `verify(repo).getUser()`; asserting private state; asserting call order | Assert the observable output the caller sees |
| 2 | Over-mocking | Ten `mockk`s to build one subject; `every {}` blocks longer than the test | Fakes for collaborators you own; mock only third-party seams |
| 3 | `Thread.sleep` | Any `sleep` in a test | Virtual time, idling resources, `waitUntil`, injected dispatchers |
| 4 | Order-dependent tests | Passes alone, fails in the suite; `@FixMethodOrder` | Each test creates its own state; reset globals in `@After` |
| 5 | Asserting on logs | `assertThat(logOutput).contains(...)` | Assert on a returned value or a fake collaborator's recorded calls |
| 6 | One giant E2E suite | A single 40-minute job that "covers everything" | A pyramid-ish mix: many fast tests, a few journeys |
| 7 | Tolerating flakes | Retry counts, `@Ignore` with no owner, "just re-run it" | Triage by cause; quarantine with an owner and a deadline |
| 8 | Snapshot-everything | Golden images for logic that a unit test could assert | Screenshots for appearance; unit tests for behaviour |

### 5 · 🏗️ How it works internally
The mechanism behind #1 and #2 is **coupling to the call graph**. A `verify(...)` records an edge between two objects; a refactor that changes the edge — caching a result, batching two calls, moving a call one layer down — fails the test even though behaviour is unchanged. Test failures then stop correlating with bugs, and the rational response is to trust them less. That is how suites die: not in one decision, but through hundreds of small ones that each traded refactor-safety for convenience.

### 6 · ⚠️ Caveats & gotchas
- **"No mocks ever" is its own anti-pattern.** Verifying that a payment was *charged exactly once* is a legitimate interaction assertion; the rule is to verify interactions only where the interaction *is* the requirement.
- **"Never test private methods" does not mean complex logic goes untested** — it means extracting it into a public unit of its own module or class.
- **Deleting a bad test without replacing it** removes real coverage. Rewrite at the behavioural boundary in the same change.
- **`@Ignore` is quarantine without accounting.** It looks like coverage in the report and provides none.
- **Over-correcting into pure black-box testing** loses the fast, precise failure localisation that makes small tests valuable.
- **Some duplication in tests is correct.** A shared helper that hides the arrangement makes failures unreadable; prefer explicit, if repetitive, setup.

### 7 · 🧠 Misconceptions
- *"A test that never fails is a good test."* A test that cannot fail asserts nothing; check that it fails when you break the code.
- *"More tests is always better."* Every test is maintained forever. A brittle test has negative value.
- *"Refactoring should break tests."* Refactoring changes structure, not behaviour; behaviour tests should stay green. If they don't, they weren't behaviour tests.
- *"E2E coverage makes unit tests redundant."* E2E tells you *something* broke; unit tests tell you *what*.
- *"Coverage of the test code itself matters."* It does not; assertion quality does.

### 8 · ✅❌ Pros & cons
| Habit | ✅ Short-term appeal | ❌ Long-term cost |
|---|---|---|
| Verify-everything mocking | Fast to write; no fake to maintain | Every refactor is a test-fixing exercise |
| `Thread.sleep` | Turns red green in one line | Permanently slower suite; still nondeterministic |
| Giant E2E suite | One suite "covers everything" | Slow, flaky, and uninformative on failure |
| Retry-until-green | Unblocks the queue today | Green stops meaning anything |
| Golden images for logic | One assertion covers a whole screen | Diff review burden; no explanation of *what* changed |
| Behaviour-boundary tests | Slower to set up (fakes, builders) | Survives refactors; failures name the bug |

### 9 · 🎯 When to use / avoid
🔴 **Avoid:** these are the eight habits that make a large suite expensive, slow, and untrusted — every one of them looks reasonable when introduced.

| Use | Instead of | When |
|---|---|---|
| Behaviour assertions | `verify(...)` | Almost always |
| `verify(...)` | Behaviour assertions | The interaction is the requirement (charge once, log one analytics event) |
| Fake | Mock | You own the interface and it has meaningful behaviour |
| A few E2E journeys | A full E2E suite | Critical paths where integration is the risk |
| Deleting a test | Fixing it | It asserted an implementation detail nobody wants to preserve |
| Quarantine + owner | `@Ignore` | The test is worth keeping but is currently unreliable |

### 10 · 🔍 How to observe it
- **Refactor-break ratio:** count tests that fail during a pure refactor. High counts point straight at anti-patterns #1 and #2.
- **Mutation score vs coverage:** high coverage with a low mutation score is the fingerprint of assertion-free tests.
- **Grep the suite:** `Thread.sleep`, `@Ignore`, `verify(`, `@FixMethodOrder`, `sleep(` — each hit is a review conversation.
- **Suite duration percentiles:** the slowest 1% of tests usually contains every sleep in the codebase.
- **Flake dashboard:** the same handful of tests recurring week after week means triage is not happening.

### 11 · 📚 References
- <https://developer.android.com/training/testing/fundamentals>
- <https://developer.android.com/training/testing/fundamentals/test-doubles>
- <https://github.com/android/nowinandroid>

---

## E2E & device farms

### 1 · In one line
An end-to-end (E2E) test uses the finished app like a user, with everything real. It is the only kind that shows whether the parts work together, and the slowest and least precise.

### 2 · The problem it solves
Every test so far replaced something: the server, the database, the way the app is built. Mistakes can hide exactly there. R8 removed a class in the release build. The link in an email no longer opens the app. Sign-in works with the fake and fails with the real provider. The parts are fine, and the whole is not.

Also, you have one phone. Your users have thousands of models, some of which close apps in the background or draw dialogs in their own way. A **device farm** is a room full of phones that you rent by the minute; Firebase Test Lab is Google's.

### 3 · Example
Three tools for three needs. First, an emulator that the build itself downloads, starts and removes, so that every developer and the build server use the same one. It is called a **Gradle Managed Device** (Google's pages now also say *build-managed device*):

```kotlin
// build.gradle.kts — the CI emulator is now a reviewable build artifact.
android {
    testOptions {
        animationsDisabled = true
        managedDevices {
            localDevices {
                create("pixel6api36") {
                    device = "Pixel 6"
                    apiLevel = 36
                    // aosp-atd is fastest but has no Play services; use google-atd if you need GMS.
                    systemImageSource = "aosp-atd"
                }
                create("tabletApi36") {
                    device = "Pixel Tablet"
                    apiLevel = 36
                    systemImageSource = "aosp-atd"
                }
            }
        }
    }
}
// ./gradlew pixel6api36DebugAndroidTest
```

On a build server without a graphics chip, add `-Pandroid.testoptions.manageddevices.emulator.gpu=swiftshader_indirect`, which makes the processor do the drawing.

Next, a whole journey written as a list of steps, for a tool called Maestro that works from outside the app:

```yaml
# maestro/login.yaml — a critical-journey smoke test, not a business-rule test.
appId: com.example.app.demo
---
- launchApp:
    clearState: true          # hermetic: no leftover session from the previous run
- tapOn: "Sign in"
- inputText: "qa+seed-042@example.com"
- tapOn: "Continue"
- assertVisible: "Check your email"
```

And a build shrunk like the release (the `staging` type from [Instrumented tests](#instrumented-tests)) on several rented devices:

```bash
# Firebase Test Lab: a release-candidate matrix across API levels and form factors.
gcloud firebase test android run \
  --type instrumentation \
  --app app/build/outputs/apk/demo/staging/app-demo-staging.apk \
  --test app/build/outputs/apk/androidTest/demo/staging/app-demo-staging-androidTest.apk \
  --device model=oriole,version=33,locale=en,orientation=portrait \
  --device model=MediumTablet,version=36,locale=ar,orientation=landscape \
  --num-flaky-test-attempts 1 \
  --timeout 20m
```

### 4 · Why it was designed this way
The tools split along a single axis: **inside the app process, or outside it.**

| Tool | Model | Strength | Real limits |
|---|---|---|---|
| **Espresso + UiAutomator** | In-process, plus system UI automation | Full app access, best synchronisation | Android-only; UiAutomator selectors are OEM-fragile |
| **Maestro** | Out-of-process, declarative YAML flows | Very low authoring cost; built-in tolerant waits and retries | Black-box: no access to app internals; waits are heuristic |
| **Appium** | Out-of-process, W3C WebDriver over UiAutomator2 | Cross-platform with iOS/web; huge ecosystem | Slowest; a server + driver + client stack to operate |
| **Firebase Test Lab** | Cloud device farm | Real physical + virtual devices, videos, logcat, per-device sharding | Per-minute cost, quotas, queueing; debugging is post-mortem only |
| **Robo test** (Test Lab) | Automatic crawler | Zero authoring; good smoke coverage of reachable UI | Cannot log in without scripted credentials, cannot reach state-dependent flows, no functional assertions |
| **Gradle Managed Devices** | AGP-declared emulators | Reproducible images defined in the build, created and torn down by Gradle | Emulator cost; image downloads; ATD images lack GMS |

Gradle Managed Devices matter more than they look. Before them, "the emulator" was whatever each machine happened to have; API level, image type, and locale differed between a laptop and CI, so *reproducibility* — the precondition for trusting a flake investigation — did not exist. Declaring the device in `build.gradle.kts` makes the environment part of the build, and AGP creates, snapshots, and disposes it.

### 5 · 🏗️ How it works internally
- **Managed devices:** AGP resolves the requested system image via `sdkmanager`, boots a headless emulator, installs both APKs, runs the tests, and tears it down. The generated task name follows the device name: a device called `pixel6api36` produces `pixel6api36DebugAndroidTest`. `aosp-atd`/`google-atd` are *Automated Test Device* images — stripped of unnecessary system apps and animations, so they boot faster and use less memory than full system images. Google's guide still says that these exist only for API 30, but the SDK manager listed `aosp_atd` for API 36 in December 2026, and the device test in the opening ran on it. `google-atd` has Play services; `aosp-atd` does not, which is why an FCM or Maps test fails there and nowhere else.
- **Test Lab** uploads the app and test APKs, provisions the requested device matrix, runs the instrumentation, and returns per-device videos, logcat, screenshots, and performance metrics to a results bucket. Sharding is a runner argument (`numShards`/`shardIndex`) that Test Lab can apply automatically.
- **Maestro** drives the device through the accessibility tree with built-in retry/wait semantics, so flows read as intent (`tapOn: "Continue"`) rather than as selectors — at the cost of not knowing when the app is genuinely idle.

### 6 · ⚠️ Caveats & gotchas
- **Emulator resource starvation is the dominant CI-only failure.** Each AVD wants ~2 cores and ~2 GB; running four in parallel on a 4-core runner produces input-dispatch timeouts and idling-resource timeouts that never reproduce locally. Reduce shards before you "fix" the test.
- **`aosp-atd` has no Play services.** Anything touching FCM, Maps, Play Integrity, or Play Billing fails on it and passes on `google-atd` — an expensive afternoon if you do not know this.
- **First managed-device run downloads a system image** (hundreds of MB to GB). Pre-warm it in the CI image or the first build looks broken.
- **Shared backend state is the classic E2E flake.** Two CI runs using the same QA account race on server state. Seed a unique account per run, or point at a hermetic fake backend for pre-merge and keep the real backend for the nightly/release tier.
- **Robo tests cannot log in** without explicit robo scripts or credential arguments, so on most apps they crawl the login screen and stop. They are a crash smoke test, not a functional test.
- **`--num-flaky-test-attempts` hides flakes.** It is acceptable as a release-gate stabiliser; it is not acceptable as a substitute for triage.
- **Videos and logcat must be enabled before you need them.** A CI-only failure with no artifacts is unfixable, and reproducing it costs more than capturing it would have.

### 7 · 🧠 Misconceptions
- *"E2E tests give the most confidence per test."* They give the broadest coverage per test and the *least* diagnostic information per failure.
- *"Test Lab replaces local emulators."* It replaces the *device matrix*, not the fast feedback loop. Latency to a result is minutes, not seconds.
- *"Maestro is flaky by nature."* Its heuristic waits are more robust than sleeps and less precise than Espresso's idling. It is a different trade, not a worse tool.
- *"A managed device is reproducible, so tests on it are deterministic."* The image is reproducible; CPU contention, host load, and timing are not.
- *"More devices in the matrix means better coverage."* Beyond a few well-chosen points (oldest supported API, newest API, one tablet, one low-memory device) you mostly buy more flakes.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Only layer that exercises the real release artifact end to end | Slowest feedback: minutes per run, with queueing on farms |
| Catches deep-link, DI-graph, R8, and packaging failures | A failure says "the journey broke", not which unit broke |
| Test Lab gives real OEM devices you cannot own | Per-minute billing and quota limits |
| Managed devices make the CI emulator reproducible and reviewable | System image downloads and emulator RAM/CPU cost |
| Videos and logcat make post-mortem debugging possible | Artifacts must be configured before the failure happens |

### 9 · 🎯 When to use / avoid
🟠 **Judgement call:** E2E tests are the most expensive confidence you can buy. Buy a little of it, on the paths where being wrong is unaffordable.

| Use | Instead of | When |
|---|---|---|
| Espresso/Compose + UiAutomator | Maestro/Appium | The flow stays inside your app and you want in-process assertions |
| Maestro | Espresso | Fast authoring of a handful of critical journeys, including cross-app steps |
| Appium | Maestro | You share a test suite with iOS/web and already run a Selenium-style grid |
| Managed devices | Ad-hoc emulators | Any CI instrumented run |
| Test Lab matrix | Managed devices | Release-candidate validation across OEMs and API levels |
| Robo test | A written E2E test | A cheap crash-smoke pass on reachable UI |
| A medium test | Any E2E test | The logic can be observed one layer down — which is most of the time |

### 10 · 🔍 How to observe it
- Managed device reports: `<module>/build/reports/androidTests/managedDevice/<deviceName>/`.
- Test Lab results bucket: per-device video, logcat, screenshots, and a performance timeline.
- `./gradlew pixel6api36DebugAndroidTest --info` shows image resolution, boot, and install timings — the usual source of a "slow CI" complaint.
- `adb shell dumpsys meminfo` / host CPU metrics during a run tell you whether the emulator is starved before you start blaming the test.
- `maestro test --format junit` emits JUnit XML so flows appear alongside the rest of the suite.

### 11 · 📚 References
- <https://developer.android.com/studio/test/gradle-managed-devices>
- <https://firebase.google.com/docs/test-lab>
- <https://maestro.mobile.dev/>
- <https://appium.io/>
- <https://developer.android.com/training/testing/other-components/ui-automator>

---

## Benchmarks & leak detection as tests

### 1 · In one line
These tests measure how fast the app starts and scrolls, and whether closed screens really leave memory, and fail if it gets worse.

### 2 · The problem it solves
An app rarely becomes slow in one day. One change adds a file read at the start, the next a library, the next a slower list. Each costs 30 ms, which nobody feels. After a year the app takes two seconds longer to open, and there are a hundred changes to suspect.

A **memory leak**, an object that is no longer needed but cannot be removed because something still refers to it, behaves in the same way. One screen left behind on each visit does no harm in a test, and ends the app of a user who has browsed for twenty minutes.

A number that is checked on every night's build finds the change that did it.

### 3 · Example
The first test starts the app 15 times from nothing and reports the time to the first picture. The second opens a screen, goes back, and fails if the closed screen is still in memory. Chapter 14 explains the measurements.

```kotlin
// :benchmark module (com.android.test) — startup regression gate.
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule val benchmarkRule = MacrobenchmarkRule()

    @Test fun coldStartupWithBaselineProfile() = benchmarkRule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        compilationMode = CompilationMode.Partial(),  // what a real user with a profile has
        startupMode = StartupMode.COLD,
        iterations = 15,
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

```kotlin
// androidTest — leak detection as an assertion, not a notification.
class BookmarksNavigationLeakTest {
    // Runs after each *passing* test; a failing test's leaks would be noise.
    @get:Rule val detectLeaks = DetectLeaksAfterTestSuccess()

    @Test fun navigatingIntoDetailAndBackDoesNotRetainTheActivity() {
        ActivityScenario.launch(MainActivity::class.java).use {
            onView(withText("R8 analyzer")).perform(click())
            Espresso.pressBack()
        }
    }
}
```

| Signal | Gate it as | Failure means |
|---|---|---|
| Cold startup median | Regression vs. the previous release, with a tolerance band | Something added work before the first frame |
| `FrameTimingMetric` P90/P99 | Absolute budget (16.7 / 11.1 / 8.3 ms depending on refresh rate) | Jank users will feel while scrolling |
| Microbenchmark median | Percentage regression on a hot function | An algorithmic or allocation change |
| Retained instance count | Zero retained Activities/Fragments after navigation | A listener, static, or coroutine outliving its owner |

### 4 · Why it was designed this way
- **Macrobenchmark** runs *outside* the app process and drives it like a user, because startup and frame timing must be measured on the real artifact with real compilation state. It takes a `CompilationMode` explicitly — measuring a JIT-warm debug build tells you nothing about what users experience.
- **Microbenchmark** runs *inside* the process and repeats a block many times with warmup, discarding outliers, because a single JVM measurement on Android is dominated by JIT state, GC, and CPU frequency scaling.
- **LeakCanary in instrumentation mode** inverts its normal behaviour: instead of notifying a developer, it dumps the heap after a test and *fails* it when a retained object has no path to being collected — turning leak detection into a gate rather than a report.

Both benchmark libraries refuse to produce numbers from a debuggable build, and both warn loudly when the device is unstable (thermal throttling, unlocked clocks, low battery). That strictness is deliberate: a benchmark that silently produces noise is worse than no benchmark, because teams act on it.

### 5 · 🏗️ How it works internally
- Macrobenchmark lives in its own Gradle module (`com.android.test`) targeting the app. `MacrobenchmarkRule.measureRepeated(...)` takes a package name, a list of `Metric`s (`StartupTimingMetric`, `FrameTimingMetric`, `TraceSectionMetric`, …), a `CompilationMode`, a `StartupMode`, and an iteration count. Each iteration: kill the process, apply the compilation state, run `setupBlock`, capture a Perfetto trace, run `measureBlock`, and extract metrics from the trace.
- The output is a JSON/HTML report plus the Perfetto traces themselves — so a regression can be *explained*, not just detected.
- Microbenchmark's `BenchmarkRule` runs warmup iterations until timing stabilises, then measured iterations, reporting median and confidence intervals per operation.
- LeakCanary's instrumentation artifact provides a JUnit rule/listener that triggers a heap dump after a passing test, walks the reference graph from GC roots, and fails with a leak trace naming the exact field chain that retains the object.

### 6 · ⚠️ Caveats & gotchas
- **Emulators cannot benchmark.** Host CPU contention and virtualised timers swamp the signal. Use a small pool of fixed physical devices, or accept that the numbers are decorative.
- **Debuggable builds are refused.** Benchmarks require a non-debuggable, `profileable` build; running them on `debug` either errors or emits a warning you must not suppress.
- **Thermal throttling silently changes results.** A device that has just run a long suite is slower; the libraries surface warnings — treat them as failures in CI, not noise.
- **`CompilationMode` changes everything.** `None()` measures a worst case that few users experience; `Partial()` with a Baseline Profile is the realistic default. Comparing runs across different modes is meaningless.
- **Absolute thresholds age badly.** Gate on *regression versus a rolling baseline* rather than a fixed millisecond number, or the gate breaks every time the device fleet changes.
- **Leak detection adds seconds per test** (heap dump + analysis) and can report *framework* leaks you cannot fix (`InputMethodManager` is the classic). Configure exclusions rather than disabling the rule.
- **A leak test that runs after a failing test reports garbage.** Use the "after test success" variant so failures stay readable.

### 7 · 🧠 Misconceptions
- *"Benchmarks belong in the app module."* Macrobenchmark needs a separate `com.android.test` module that targets the app; it drives it from outside.
- *"A slower number means a regression."* Without repeated iterations and a stable device, run-to-run variance can exceed the change you are looking for.
- *"LeakCanary in tests is the same as in debug builds."* The instrumentation artifact asserts and fails; the debug artifact notifies a human who ignores it.
- *"Performance is not a test concern."* If startup time is in the product requirements, an untested requirement is an unmet one.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Converts a slow drift into a discrete, attributable failure | Needs dedicated, stable physical devices to be trustworthy |
| Perfetto traces explain *why*, not just *that* | Each iteration kills and restarts the app: minutes per benchmark |
| Leak assertions catch a bug class no functional test sees | Heap dump + analysis adds seconds per test |
| Runs against the real release-shaped artifact | Cannot run pre-merge on every PR at reasonable cost |
| Gates are enforceable in CI | Threshold tuning is ongoing work; bad thresholds train people to ignore red |

### 9 · 🎯 When to use / avoid
🟢 **Do this:** when performance or memory is part of the product contract, put it behind a gate that can fail a build — otherwise it degrades one merge at a time.

| Use | Instead of | When |
|---|---|---|
| Macrobenchmark | Manual stopwatch | Startup, scroll jank, and app-level flows |
| Microbenchmark | Macrobenchmark | A hot function or parser where nanoseconds accumulate |
| `TraceSectionMetric` | Startup metric alone | You need to attribute a regression to a specific code section |
| LeakCanary instrumentation | Manual heap dumps | Navigation-heavy flows and long-lived singletons |
| Play Vitals / field monitoring | Any benchmark | The question is what real users on real networks experience |
| Nightly tier | Pre-merge tier | Always — benchmarks are too slow and too device-hungry for PR gates |

### 10 · 🔍 How to observe it
- Benchmark reports: `<benchmark-module>/build/outputs/connected_android_test_additional_output/…` — JSON plus the Perfetto traces, which open directly in <https://ui.perfetto.dev>.
- Studio's benchmark run output prints median/min/max and warnings (throttling, debuggable, low battery) per run.
- LeakCanary failures print the full reference chain from GC root to the retained object; the field name is usually the fix.
- Track medians over time in CI rather than eyeballing single runs — a regression gate needs a baseline series.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/benchmarking/benchmarking-overview>
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>
- <https://developer.android.com/topic/performance/benchmarking/microbenchmark-overview>
- <https://square.github.io/leakcanary/>
- [14 · Performance & Memory](14-performance-and-memory.md)

---

## CI test strategy

> 🚀 **Full CI/CD & release automation deep dive:** For complete production **GitHub Actions YAML workflows**, **Declarative `Jenkinsfile` pipelines**, **KVM / Gradle Managed Device matrix sharding**, **Fastlane / Gradle Play Publisher** track promotion, and **staged rollout circuit-breakers**, see [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md).

### 1 · In one line
Run the quick tests on every change, the slow ones less often, and split what is still too slow over several machines.

### 2 · The problem it solves
At 200 tests a build server can run everything for every change. At 5,000 it cannot. Changes queue, people collect several before sending them, and one day somebody adds a way to skip the tests "just this once".

So sort the tests by how soon the answer is needed. A developer waiting to merge needs to know in minutes whether the logic is broken. Whether the app also works on an eight-year-old phone can wait until tomorrow morning.

### 3 · Example
The file below is for GitHub's build service; [chapter 27](27-cicd-github-actions-jenkins-release.md) explains such files from their first line. The first job runs on every change. The second starts four machines, and each runs a quarter of the device tests: `numShards=4` says how many parts there are, and `shardIndex` says which one this is.

```yaml
# .github/workflows/ci.yml — tiers, not one monolithic job.
name: CI
on: [pull_request, merge_group]

permissions:
  contents: read                          # the jobs may read the code and change nothing

jobs:
  fast:                                   # every push
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: gradle/actions/setup-gradle@v6
      - run: ./gradlew lintDebug testDebugUnitTest testDebugScreenshotTestDefaultTestSuite --continue

  instrumented:                           # merge queue only; sharded across 4 runners
    if: github.event_name == 'merge_group'
    runs-on: ubuntu-latest
    strategy:
      fail-fast: false
      matrix:
        shard: [0, 1, 2, 3]
    steps:
      - uses: actions/checkout@v7
      - uses: gradle/actions/setup-gradle@v6
      - name: Allow the emulator to use hardware acceleration
        run: |
          echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666", OPTIONS+="static_node=kvm"' \
            | sudo tee /etc/udev/rules.d/99-kvm4all.rules
          sudo udevadm control --reload-rules && sudo udevadm trigger --name-match=kvm
      - run: |
          ./gradlew pixel6api36DebugAndroidTest \
            -Pandroid.testoptions.manageddevices.emulator.gpu=swiftshader_indirect \
            -Pandroid.testInstrumentationRunnerArguments.numShards=4 \
            -Pandroid.testInstrumentationRunnerArguments.shardIndex=${{ matrix.shard }}
      - uses: actions/upload-artifact@v7
        if: always()
        with:
          name: instrumented-reports-${{ matrix.shard }}
          path: '**/build/reports/androidTests/**'
```
```kotlin
// src/androidTest/kotlin/com/example/NightlyTest.kt — marks tests that run only at night.
package com.example

@Retention(AnnotationRetention.RUNTIME)
annotation class NightlyTest
```
```bash
# Pre-merge excludes the nightly-only tests; the nightly job runs only those.
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.notAnnotation=com.example.NightlyTest
./gradlew connectedDebugAndroidTest \
  -Pandroid.testInstrumentationRunnerArguments.annotation=com.example.NightlyTest
```

### 4 · Why it was designed this way
Each tier answers a different question:

| Tier | Trigger | Contents | Budget |
|---|---|---|---|
| **Pre-merge, fast** | Every push/PR | Compile, lint, JVM unit tests, Robolectric, screenshot validation for changed modules | 5–10 min |
| **Pre-merge, full** | PR ready for review / merge queue | All JVM tests + instrumented tests on one managed device, sharded | 15–30 min |
| **Nightly** | Schedule | Full instrumented matrix (multiple API levels, tablet, RTL), Test Lab, E2E flows, mutation testing | 1–3 h |
| **Pre-release** | Release branch / RC | Benchmarks on physical devices, leak detection, full Test Lab matrix, manual exploratory | Hours |

Sharding is what keeps tiers 2 and 3 bounded. `AndroidJUnitRunner` accepts `numShards` and `shardIndex`; it hashes each test into a bucket so N machines run 1/N of the suite. Because instrumented time is dominated by device boot + APK install, sharding beyond a handful of shards hits diminishing returns quickly.

### 5 · 🏗️ How it works internally
- **Runner sharding:** `-e numShards 4 -e shardIndex 0..3` (or the Gradle property form) partitions by test method. Every shard installs the same APKs, so per-shard fixed cost is real.
- **Managed-device sharding:** AGP can run a managed device suite across several identical emulator instances via `android.experimental.androidTest.numManagedDeviceShards`. 🟡 The property name has moved between AGP versions — check your AGP's release notes before wiring it.
- **Test Lab sharding** takes the same runner arguments, or does uniform/manual sharding for you and merges results.
- **Build-cache and configuration-cache** hits matter more than parallelism for tier 1: an unchanged module should not re-run its tests at all. Module-level granularity is what makes "changed modules only" possible, which is the main *testing* argument for modularisation.
- **The orchestrator** (`clearPackageData`) trades runtime for isolation; enable it where state leakage is causing flakes, not everywhere.

### 6 · ⚠️ Caveats & gotchas
- **Sharding does not reduce total cost**, only wall-clock time. The tests themselves take as long in total. What is added is the start of three more machines and emulators, so four shards cost somewhat more, not four times as much.
- **Per-shard fixed cost dominates small suites.** Booting an emulator and installing two APKs can exceed the test time itself, so 8 shards may be slower end-to-end than 4.
- **Uneven shards are common** — the hash is by test method, not by duration, so one shard containing the slow UI tests sets the critical path.
- **Always upload reports with `if: always()`.** A failed job that discards its report converts a five-minute diagnosis into a re-run.
- **Emulators on shared runners starve each other.** Parallel forks × emulators × host cores is the arithmetic that decides whether tier 2 is stable.
- **Nightly failures need an owner.** A nightly job nobody reads is a nightly job that does not exist.
- **Do not gate on flaky tiers.** If tier 2 is not trustworthy, fix it or demote it — a gate that is routinely overridden trains everyone to override gates.
- **Cache the SDK/system images** in the CI image; downloading a managed-device image on every run is a large, invisible cost.

### 7 · 🧠 Misconceptions
- *"Everything should run on every PR."* Only if it fits the budget. Otherwise developers route around it.
- *"More shards is always faster."* Fixed per-shard cost and uneven partitioning bound the gain.
- *"Nightly tests are optional."* They are where the expensive coverage lives; they are optional only if nobody minds shipping the bugs they catch.
- *"CI runs the same thing as my machine."* Different parallelism, CPU, ordering, and locale — which is exactly why CI finds different bugs.
- *"A merge queue removes the need for fast tests."* It multiplies the cost of a slow suite, because every queued change re-runs it.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Fast tier keeps the inner loop tight and trusted | Tiering means some regressions are found post-merge |
| Sharding keeps wall-clock flat as the suite grows | Each shard adds its own start-up time to the bill |
| Nightly matrix covers devices no PR job could afford | Failures are found hours after the change |
| Per-module targeting skips unchanged code | Requires real modularisation and cache hygiene |
| Uploaded artifacts make CI-only failures diagnosable | Storage cost and retention policy to manage |

### 9 · 🎯 When to use / avoid
🟠 **Judgement call:** the correct pre-merge budget is the longest wait your team will tolerate without inventing bypasses. Everything slower moves to a later tier.

| Use | Instead of | When |
|---|---|---|
| Tiered pipeline | One monolithic job | Any suite that exceeds the pre-merge budget |
| Runner sharding | Faster hardware | Instrumented suites longer than ~10 min |
| Changed-module targeting | Full-repo runs | A well-modularised repo with reliable cache hits |
| Test Lab matrix | More local emulators | OEM- and API-specific verification before release |
| Merge queue + full tier | Post-merge-only verification | `main` must always be releasable |
| Running everything pre-merge | Tiering | Small suites where the whole thing fits in the budget |

### 10 · 🔍 How to observe it
- Publish per-tier wall-clock trends; a budget with no measurement drifts.
- `./gradlew … --scan` (or build-scan equivalent) attributes time per task and shows cache hit/miss rates.
- Per-shard durations reveal uneven partitioning immediately.
- Track queue time separately from run time — a 6-minute job with 20 minutes of queueing is a capacity problem, not a test problem.
- Count bypasses/overrides of the gate: a rising number is the leading indicator that the budget is wrong.

### 11 · 📚 References
- <https://developer.android.com/studio/test/advanced-test-setup>
- <https://developer.android.com/studio/test/gradle-managed-devices>
- <https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries/runner>
- <https://firebase.google.com/docs/test-lab>
- Cross-chapter: [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md) for complete GitHub Actions YAML workflows, Declarative `Jenkinsfile`s, KVM/GMD sharding, and Play release gates.

---

## Exercises

**1.** This test passes. What is wrong with it?

```kotlin
@Test fun loadsBookmarks() = runTest {
    val viewModel = BookmarksViewModel(FakeBookmarksRepository())
    viewModel.onRemove("r8")
    advanceUntilIdle()
}
```

<details>
<summary>Answer</summary>

It has no assertion. It would fail only if something threw an exception, so `onRemove` could be empty and the test would still pass. It does count towards coverage, which makes it worse than no test, because it looks like protection. Start the fake with a bookmark whose id is `r8` and check that the state no longer contains it. The name also describes something the test does not do.

</details>

**2.** A search field waits until the user has stopped typing for 300 ms before it asks the server. Write down the checks a test should make, and explain why it does not need to take 300 ms.

<details>
<summary>Answer</summary>

With a fake that records the queries: type "r8", move the clock to 299 ms, and check that nothing was asked. Move it one more millisecond, run what is due, and check that "r8" was asked once. Then type "r", and after 100 ms "r8", and check that only "r8" is asked, 300 ms after the last key. `runTest` keeps a pretend clock. `delay(300)` puts the rest of the coroutine in a list with the time at which it is due, and `advanceTimeBy` moves the clock. Nobody waits. It works only if the code under test uses the test's dispatcher, so the dispatcher must be passed in.

</details>

**3.** A test with a mocked database object says `every { dao.observeAll() } returns flowOf(listOf(new, old))` and then checks that the screen shows the newest bookmark first. It passes. In the app the oldest is first. How is that possible, and which test would have found it?

<details>
<summary>Answer</summary>

The test put the newest first itself, so it proved only that the list comes out in the order in which it went in. In the app the order comes from `ORDER BY` in the SQL, and the mock replaced exactly that line. A test with a real Room database in memory runs the SQL: insert two rows in the wrong order and check the order that comes back.

</details>

**4.** Each of your 400 device tests fails by accident once in 1,000 runs. How often is the whole suite red without a bug? What if each failing test is tried once more?

<details>
<summary>Answer</summary>

The suite is green only if all 400 pass: 0.999⁴⁰⁰ ≈ 0.67. So about one run in three is red for nothing. With one retry, a test fails only if it fails twice, which has a chance of 0.001 × 0.001 = 0.000001 if the two are independent. Then 0.999999⁴⁰⁰ ≈ 0.9996, or one false alarm in 2,500 runs. That looks like a solution, and it is why retries are popular. But a real bug that appears once in 1,000 times is hidden in the same way. If you retry, record it, so that somebody looks at tests that needed a second attempt.

</details>

**5.** You have two days before a release and an app without tests. It has a login, a list from a server, and a payment. What do you write first?

<details>
<summary>Answer</summary>

Think about the harm first. A failed payment costs money and trust, so begin there: tests of the payment rules (amounts, rounding, what happens on an error or a double tap), and one test on a device, with the release build, that opens the app, signs in to a test account and reaches the payment screen. That one also catches a crash at the start, a wrong manifest and code that R8 removed. Next, test the login and list requests against a pretend server with a normal answer, an error and a broken answer. Leave the look of the screens for later, and check them by hand. Do not try to raise a coverage number in two days.

</details>

**6.** Three tests share `object Session { var user: String? = null }`. They pass. A colleague adds a fourth in the same file, and now one of the first three fails sometimes. What happened, and what is the lasting repair?

<details>
<summary>Answer</summary>

An `object` lives as long as the process, and Gradle runs many test classes in one process. One test signs a user in, and a test that expects nobody then depends on running earlier. JUnit's order is fixed but arbitrary; adding a test, running a selection or using several processes changes it. Resetting `Session.user` in an `@After` function helps now. The lasting repair is to have no global: give the class under test a `Session` through its constructor, and let each test create its own.

</details>

You can now choose a level for a test, write it, read its failure, and look for the hidden input when it is unreliable. The next chapter on the route is [18 · Security & Privacy](18-security-and-privacy.md). [Chapter 27](27-cicd-github-actions-jenkins-release.md) makes a server run these tests for every change.

---

## Precise definitions

For looking words up after you have met them. Many arguments about testing are about words, so these are the exact meanings used here. They follow Meszaros' *xUnit Test Patterns* taxonomy, which Google's testing guidance also uses.

| Term | Precise definition | Senior-level trap |
|---|---|---|
| **Test double** | Umbrella term for any object substituted for a real collaborator in a test. | "Mock" is often used as the umbrella term. It is one specific kind of double. |
| **Dummy** | A value passed only to satisfy a signature; never used. | A dummy that is later *read* becomes an accidental stub returning nonsense. |
| **Stub** | Returns pre-programmed answers for the calls a test makes. No behaviour, no state. | A stub with three `when`-branches is a badly-written fake. |
| **Fake** | A working implementation of the same contract, simplified for tests (in-memory store, deterministic clock). | A fake that diverges from production behaviour is a liar with good manners. |
| **Mock** | A double pre-programmed with **expectations about calls**, which it verifies. Asserts on interactions. | Verification is coupling: it asserts *how* the code works, not *what* it produces. |
| **Spy** | Wraps a real object, records calls, optionally overrides some of them. | Partial-real objects give partial-real failures; the hardest doubles to debug. |
| **Failing test** | Deterministically red for a given commit + environment. | A test that fails only on API 30 is failing, not flaky — the environment is part of the input. |
| **Flaky test** | Produces different results for the *same* code and *same* environment across runs. | Nearly always a genuine race — in the product, the test, or the infrastructure. |
| **Unit test** | A test whose *scope* is one behavioural unit. Says nothing about where it runs. | "Unit test" ≠ "JVM test". A Robolectric or in-memory-Room test can be unit-scoped. |
| **Integration test** | Verifies the collaboration between two or more real components (DAO + SQLite, Retrofit + OkHttp + converter). | Scope, not runtime, defines it. A `MockWebServer` test is an integration test running on the JVM. |
| **Small / medium / large** | Google's *cost* taxonomy: small = one process, no I/O, no sleeps; medium = one machine, localhost only; large = device/emulator, real system. | It classifies resource requirements, not architectural layers. |
| **Hermetic test** | Controls every input: time, randomness, network, storage, locale, and device state. | Non-hermetic tests are the raw material of flakes. |
| **Instrumented test** | A test in `src/androidTest` executed by `AndroidJUnitRunner` inside an app process on a device or emulator. | Instrumented ≠ end-to-end. A DAO migration test is instrumented and tiny. |
| **Oracle** | The mechanism that decides pass/fail — the assertions. | 100% coverage with a weak oracle proves the code *ran*, not that it is *right*. |
| **Golden / reference image** | An approved output artifact that future runs are diffed against. | A golden updated without human review is a rubber stamp, not an assertion. |
| **Process death** | The OS kills the app process; the app later restarts and must restore from `SavedStateHandle` or persistent storage. | Rotation is not process death. `ViewModel` survives rotation and dies with the process. |

---

## 🧩 Design patterns in play

This table is for readers of the companion design patterns guide. Test libraries use many patterns, because their job is to replace behaviour, and most patterns exist to make things replaceable. The labels are a help for learning, not a claim about how each library was designed. For the wider vocabulary, cross-read [Creational patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md), [Structural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md), and [Behavioral patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md).

| Testing machinery | Pattern | Honesty | Participants | How components are linked |
|---|---|---|---|---|
| JUnit 4 `TestRule` / `Statement` | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) | ✅ | `Statement` = the component; a rule's `apply()` returns a wrapping `Statement` | Each rule wraps the next, so `order` literally sets nesting depth. `MainDispatcherRule` and `HiltAndroidRule` decorate the test body with setup/teardown. |
| JUnit `Runner` (`AndroidJUnit4`, `RobolectricTestRunner`) | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) + [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) | ✅ | Runner defines the run algorithm; `@RunWith` selects the implementation | The framework calls a fixed lifecycle; the runner decides *where* it executes (JVM sandbox vs device). |
| Espresso `ViewAction` / `ViewAssertion` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) | ✅ | `perform(click())` = command object; `ViewInteraction` = invoker | Actions are reified objects passed to an invoker that schedules them on the main looper — which is what makes them queueable and synchronisable. |
| Espresso `Matcher<View>` | Specification / [Composite](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#composite) | ✅ | Leaf matchers (`withId`) composed by `allOf`, `not` | Composable predicates form a tree evaluated against the view hierarchy. |
| `IdlingResource` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) | 🟡 | Resource = subject; Espresso registers a `ResourceCallback` | Espresso subscribes and blocks until the resource announces idleness. Observer-ish, but with a single framework-owned observer. |
| Robolectric shadow (`@Implements`/`@Implementation`) | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) / Interception | 🟡 | Real android.jar class + shadow class + sandbox classloader | Not a GoF Proxy: bodies are *replaced* by bytecode instrumentation at class-load time, not delegated to at runtime. |
| `ActivityScenario` | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) + [State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state) | ✅ / 🟡 | Scenario hides `Instrumentation`, monitors, and lifecycle plumbing | `moveToState(RESUMED)` drives a state machine; `use {}` guarantees teardown. |
| `MockResponse.Builder` / `Retrofit.Builder` | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) | ✅ | Builder accumulates fields, `build()` produces an immutable value | Immutability is what makes a `MockResponse` safe to reuse across enqueues. |
| MockWebServer `Dispatcher` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) | ✅ | `QueueDispatcher` (default) vs a custom `Dispatcher` | Swap FIFO queueing for request-routed responses without touching the server. |
| Compose semantics tree | [Composite](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#composite) | ✅ | `SemanticsNode` parents and children | Finders traverse the composite; `useUnmergedTree` chooses which tree shape to walk. |
| Hilt test components (`HiltTestApplication`, `@TestInstallIn`) | [Abstract Factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory) | 🟡 | Generated component = factory of a whole object family | Replacing a module swaps an entire family of bindings at once — factory-shaped, but code-generated rather than hand-written. |
| Fake repository / `FakeApi` | Test Double | **not GoF** | Real implementation of the production interface, backed by memory | A design technique from xUnit literature, not the Gang of Four catalogue. Distinct from Proxy: it has no real subject to delegate to. |
| Mockito/MockK proxy objects | Dynamic [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) | ✅ | Generated subclass + invocation interceptor | Calls are intercepted and matched against stubbing records — which is exactly why `final`/`object` types need a bytecode agent. |
| `runTest` / `TestCoroutineScheduler` | Virtual Clock (Strategy over time) | 🟡 | Scheduler owns virtual time; `TestDispatcher` is the strategy for *when* to run | Advancing the clock replaces waiting — the same substitution idea as an injected `Clock`. |
| Golden image | Golden Master / Characterization Test | 🟡 | Approved artifact + comparator | An approval-testing technique; the comparator (strict vs threshold) is a pluggable strategy. |
| `TestListenableWorkerBuilder`, `TestPager`, `TestNavHostController` | Test-specific subclass / Humble Object | ✅ | Framework object with the environment factored out | Each isolates the untestable part (scheduler, paging source driver, navigator) so the logic becomes plain. |

```mermaid
flowchart TD
    TestRule["TestRule<br/>+apply(Statement, Description): Statement"]
    Statement["Statement<br/>+evaluate()"]
    HiltAndroidRule["HiltAndroidRule"]
    MainDispatcherRule["MainDispatcherRule"]
    ComposeTestRule["ComposeTestRule"]
    ViewInteraction["ViewInteraction<br/>+perform(ViewAction)<br/>+check(ViewAssertion)"]
    ViewAction["ViewAction<br/>+perform(UiController, View)"]
    IdlingResource["IdlingResource<br/>+isIdleNow()<br/>+registerIdleTransitionCallback()"]
    Dispatcher["Dispatcher<br/>+dispatch(RecordedRequest): MockResponse"]
    QueueDispatcher["QueueDispatcher"]

    HiltAndroidRule -. "implements" .-> TestRule
    MainDispatcherRule -. "implements" .-> TestRule
    ComposeTestRule -. "implements" .-> TestRule
    TestRule -->|"wraps (Decorator)"| Statement
    ViewInteraction -->|"invokes (Command)"| ViewAction
    ViewInteraction -->|"waits on (Observer)"| IdlingResource
    QueueDispatcher -->|"extends (Strategy)"| Dispatcher
```

🧠 **Structural insight:** a test run is a decorator chain (`@get:Rule(order = …)`) wrapping a template-method runner, driving command objects at the UI, while every seam — dispatcher, clock, HTTP server, DI module, renderer — is a strategy you can swap. Testability is not a property you add to code; it is what you get when those seams already exist.

---

## 🎤 Senior-level questions

| Question | Senior answer |
|---|---|
| Why does Google recommend fakes over mocks? | Mocks encode *how* the subject collaborates — which methods, how many times, in what order — so any refactor that preserves behaviour still breaks them. A fake encodes *what* the collaborator does, so it stays valid across refactors and can be shared by every test that needs the dependency. Mocks also can't enforce their own invariants, so they happily return states the real implementation could never produce. |
| Why was `StandardTestDispatcher` made the default for `runTest` instead of `Unconfined`? | Because `Unconfined` executes new coroutines eagerly at the launch point, which hides ordering bugs: a test passes even though production code depends on an accidental synchronous completion. `StandardTestDispatcher` queues work until you advance the clock, so the test must state its concurrency expectations explicitly — the test is then a specification of ordering, not an accident of it. |
| Why does Robolectric need its own classloader instead of just mocking the framework? | The `android.jar` used for compiling has no working code; its methods only throw an exception. Robolectric loads a real `android-all` jar through a sandbox classloader that instruments framework classes so their method bodies can be redirected to shadows. That requires control of class loading itself — you cannot achieve it with a mocking library, because the framework classes are referenced statically throughout the SDK. |
| Espresso synchronises automatically, so why do my coroutine-driven tests still flake? | Espresso waits on the main looper, the legacy `AsyncTask` pool, and registered `IdlingResource`s. Work on `Dispatchers.IO`/`Default` is invisible to all three, so Espresso sees an idle main thread while a repository call is still in flight. Fix it by injecting a `TestDispatcher` (or an idling-aware dispatcher) rather than by bolting on `CountingIdlingResource` at every call site. |
| **Production diagnosis:** a suite is green on CI but a release crashes at startup on API 30 only. | Green Robolectric tests are the prime suspect — shadows implement the *documented* behaviour, not each OEM's or each API level's real one, and a shadowed path can succeed where the device throws. Confirm by running the same assertion as an instrumented test on an API 30 device or a Test Lab matrix, then decide whether the test belongs on a device permanently. |
| **Production diagnosis:** one test fails only when the whole suite runs, and only on CI. | Shared state plus ordering. The usual causes, in order of frequency: `Dispatchers.setMain` without `resetMain`, a Kotlin `object` holding state across tests in the same JVM fork, a static in a library, or an un-closed database/server. Reproduce by running the suite with a randomised order locally; fix by resetting in `@After` or removing the global entirely. Only after that should you look at emulator starvation. |
| **Production diagnosis:** an instrumented suite passes locally and fails ~30% of the time on CI with idling timeouts. | Emulator resource starvation. Each AVD needs roughly two cores and 2 GB; several parallel shards on a small runner produce input-dispatch and idling timeouts that never reproduce on a workstation. Check host CPU/RAM during the run and reduce shards or move to ATD images before touching the tests. |
| Why is `HiltAndroidRule` required to run before every other rule? | Rules are decorators, and the outermost rule's `before` runs first. Hilt must build the test component and inject `@Inject` fields *before* an `ActivityScenarioRule` or a Compose rule launches an Activity that resolves those bindings. `@get:Rule(order = 0)` makes it outermost; without explicit orders you should not rely on which rule wraps which, and you may get intermittent `UninitializedPropertyAccessException` or missing-binding failures. |
| When is `UnconfinedTestDispatcher` the right choice? | When the test's subject starts collecting at construction and you want that collection live before you act — the common `stateIn(WhileSubscribed)` ViewModel shape. It removes a class of "I forgot to `runCurrent()`" noise. It is the wrong choice whenever the ordering *is* the thing under test, because eager execution disguises it. |
| Why does a MockWebServer test beat mocking the Retrofit interface? | Mocking the interface skips everything that actually breaks in production: URL and query building, header injection, converters, error mapping, interceptors, authenticators, and timeout handling. MockWebServer exercises the whole stack over a real socket, so it can prove that a 401 triggers a refresh and a single retry, that a malformed body surfaces as your domain error, and that a timeout is handled — none of which a stubbed interface can express. |
| Why is a coverage percentage a poor quality target? | Coverage records execution, not verification: a test with no assertions produces identical coverage to a thorough one. Once a percentage becomes a target, the cheapest way to reach it is to execute trivial code, so the number rises while the risky branches stay unverified. Mutation testing measures whether a behaviour change is *detected*, which is the property people believe coverage measures. |
| Why must screenshot goldens be regenerated by a human? | Because the mechanism is approval. A CI job that regenerates and commits references converts every visual regression into an approved change, which is functionally identical to deleting the tests while continuing to pay their cost. |
| Is the test pyramid still the right model on Android? | Directionally yes — small tests should dominate because they are fast, hermetic, and precise. But Android has a large *middle*: process death, permissions, WorkManager constraints, and DI graph wiring cannot be verified by JVM unit tests, and pushing them to E2E makes the suite slow and flaky. Google's small/medium/large framing is more useful than the pyramid picture because it categorises by *what the test needs* (JVM, simulated device, real device) rather than by an aesthetic shape. |
| How do you decide whether a flaky test is a bad test or a real bug? | Ask what changed between the passing and failing runs. If nothing in the test's inputs varied — the clock, the network, the ordering, the device were all fixed — the nondeterminism is in the production code, and you have found a genuine race. That case is rarer than the environmental ones but is the highest-value output of flake triage, so exhaust the environmental checklist before concluding either way. |

---

## ✅ Best practices checklist

- 🔴 **Inject every source of nondeterminism** — `CoroutineDispatcher`, `Clock`, `Random`, and IDs — through the constructor. A `System.currentTimeMillis()` inside a class is an untestable dependency.
- 🔴 **Never call `Thread.sleep` in a test.** Use virtual time (`advanceUntilIdle`), `waitUntil`, or idling resources.
- 🔴 **Always pair `Dispatchers.setMain` with `resetMain`** — package it as a `MainDispatcherRule` and apply it everywhere rather than repeating the setup.
- 🔴 **`@get:Rule(order = 0)` on `HiltAndroidRule`.** Any Activity- or Compose-launching rule must be ordered after it.
- 🔴 **Migrate off `ActivityTestRule`** 🔵 — `ActivityScenario` (or `ActivityScenarioRule`) is the supported API and gives real lifecycle control.
- 🔴 **Write a `MigrationTestHelper` test for every Room migration**, and export schemas to a directory that is committed. An untested migration is a data-loss crash on the users who upgrade.
- 🔴 **Start MockWebServer on an ephemeral port** (`server.start()` with no argument) and close it in `@After`; fixed ports collide under parallel forks.
- 🔴 **Close what you open** — in-memory databases, DataStore instances, MockWebServer, `ActivityScenario` (`use {}`) — in `@After` or a `use` block.
- 🔴 **Disable animations for instrumented runs** (`testOptions { animationsDisabled = true }`) and never rely on real animation timing in an assertion.
- 🔴 **Golden images are regenerated by a human, reviewed in the pull request.** Never auto-commit them from CI.
- 🟠 **Prefer a fake over a mock for any interface you own.** Reserve mocks for third-party seams and for cases where the *interaction itself* is the requirement.
- 🟠 **Treat `mockkStatic`/`mockkObject`/`mockkConstructor` as a design smell** — they signal a missing seam. Extract an interface and inject it instead.
- 🟠 **Assert observable behaviour, not the call graph.** If a pure refactor breaks a test, the test was asserting implementation.
- 🟠 **Import Compose rules from the `v2` package** (`androidx.compose.ui.test.junit4.v2`); the older ones are deprecated.
- 🟠 **Default to `StandardTestDispatcher`;** reach for `UnconfinedTestDispatcher` deliberately, when eager collection is what the test needs.
- 🟠 **Use Turbine for Flow assertions** and be explicit about the `StateFlow` initial value; `cancelAndIgnoreRemainingEvents()` on hot flows you do not intend to drain.
- 🟠 **Test the Compose semantics tree, not pixels, for behaviour** — and use screenshot tests for appearance, theming, RTL, and font scale.
- 🟠 **Prefer production semantics (`contentDescription`, roles, state) over `testTag`;** a `testTag` that duplicates an accessible label is a missed accessibility check.
- 🟠 **Verify HTTP behaviour through MockWebServer,** including at least one 401 → refresh → retry, one timeout, and one malformed-body case per API surface.
- 🟠 **Name tests as behavioural sentences** (`` `a full discount makes it free` ``) so a CI failure list reads as a specification.
- 🟠 **Use test-data builders with sane defaults** so each test states only the field it cares about.
- 🟠 **Tier the CI pipeline** — fast hermetic tests pre-merge, instrumented on merge, device matrix and benchmarks nightly — and shard the slow tiers.
- 🟠 **Declare CI emulators as Gradle Managed Devices** so the environment is reviewable, and remember `aosp-atd` has no Play services.
- 🟠 **Ratchet coverage rather than targeting a percentage,** and use mutation testing on domain modules for the signal coverage cannot give.
- 🟠 **Triage flakes by cause, with an owner and a deadline.** Retries are a detector, never a fix.
- 🟠 **Check that a new test fails when you break the code.** A test that cannot fail is documentation with a runtime cost.

---

**Previous:** [← 16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md) · **Index:** [README](README.md) · **Next:** [18 · Security & Privacy →](18-security-and-privacy.md)
