# 31 · A/B Testing & Experimentation

> You changed the checkout, and orders went up. Did they go up *because* you changed the checkout? An A/B test answers that question, and very little else in software does. This chapter takes one change in one app from the first idea to a written decision, and teaches the statistics on the way, starting from nothing.

You need ordinary Android knowledge: a ViewModel ([07](07-lifecycle-viewmodel-navigation.md)), DataStore ([11](11-data-and-persistence.md#datastore-)), what a staged rollout is ([15](15-crash-anr-and-observability.md#on-call-triage-playbook)) and what Remote Config does ([20](20-firebase-and-play-services.md#remote-config)). You need no statistics. If you can work out a percentage, you can follow every step.

**First reading, in this order:**

1. [One change, from the meeting to the question](#one-change-from-the-meeting-to-the-question): why before-and-after misleads, and when not to run a test
2. [Design it on one page](#design-it-on-one-page): the hypothesis, the numbers to watch, and the decision rule
3. [Who gets which version](#who-gets-which-version): assignment in Kotlin
4. [Statistics from zero](#statistics-from-zero): chance, confidence intervals, p-values and how many people you need
5. [Build it on Android](#build-it-on-android): snapshot, first launch, exposure, both arms tested
6. [The same test with Firebase, and the other tools](#the-same-test-with-firebase-and-the-other-tools)
7. [Run it](#run-it): the checks before you may look at a result
8. [Read the result and decide](#read-the-result-and-decide)

**Stop there the first time.** You can then run a sound experiment. Come back for these when your first one is live, or before a senior interview:

9. [What is special about apps](#what-is-special-about-apps): old versions, lost events, consent, speed experiments
10. [Deeper statistics](#deeper-statistics): early stopping, variance reduction, sessions, segments, interference, Bayesian reading
11. [Ethics and dark patterns](#ethics-and-dark-patterns)

For looking things up: [Misconceptions](#misconceptions) · [Senior questions](#-senior-level-questions) · [Checklist](#-before-you-launch-checklist) · [Exercises](#exercises) · [Precise definitions](#precise-definitions) · [References](#references)

The app, its people and all its numbers are invented. The Python scripts use only the standard library and were run with Python 3.13; the output shown is what they printed. (Three of them call `random.binomialvariate`, which needs Python 3.12 or newer.) The plain Kotlin was compiled with Kotlin 2.5.0 and run. Samples that need Android or Firebase were not compiled, and say so. Facts about products and laws were checked on 27 December 2026.

---

## One change, from the meeting to the question

### The meeting

**Kirana Cart** delivers groceries. To pay, you walk through three screens: address, delivery time, payment. Of the people who open the checkout, about 60 in 100 have placed an order 24 hours later. The other 40 have gone.

Neha, the designer, has put all three steps on **one page**. Imran, who writes the Android app, has built it. In the meeting somebody says: "Release it, and we will see whether orders go up."

Suppose they do that on the first of the month. Before, 60.0% ordered. After, 63.0%. Everyone is pleased. But look at what else happened that week. Salaries arrived on the first, and people fill their kitchens. It rained for four days, so fewer people walked to the shop. A competitor's app was down on Tuesday. And the marketing team had sent a coupon.

The 3 points contain all of that *and* the new checkout, mixed together. Perhaps the page brought 3. Perhaps it cost 2, and the salaries brought 5. The numbers cannot tell you, and collecting more weeks does not repair this, because each week has its own weather. Whatever changes together with your change and also moves the number is called a **confounder**. A before-and-after comparison is full of them.

"Then compare people who *chose* the new page with people who did not." That is worse. Suppose there is a switch in the settings, "try the new checkout". The people who find such switches use the app every day, and they order more often on any page. You would be comparing keen customers with casual ones. This is **selection bias**: the groups differed before you did anything.

### What a coin buys you

Now do something different. When a person arrives, toss a coin. Heads, they get the three screens. Tails, they get the one page. Do this for everyone, in the same weeks.

The rain falls on both groups. Salaries arrive in both. Each group gets its share of keen customers, casual customers, old phones and bad networks, because a coin does not know about any of these. That includes differences you have never thought of, and this is the special power of the method: you do not have to list the confounders to be rid of them.

So if the groups end up different, only two explanations are left:

1. the new page caused it, or
2. the coin happened to put a few more keen customers on one side.

The first is what we want to know. The second is chance, and chance can be calculated. That calculation is the whole purpose of the statistics in this chapter.

This is an **A/B test**, also called a **randomised controlled experiment**. The groups are called **arms** or **variants**. The arm with the present version is the **control** (here: three screens), and the arm with the change is the **treatment** (one page). Everything except the change must be the same in both.

```mermaid
flowchart LR
    P["Person signs in"] --> E{"May they<br/>take part?"}
    E -->|"no"| D["Old checkout,<br/>not counted"]
    E -->|"yes"| R{"Fixed random<br/>draw"}
    R -->|"half"| C["Control<br/>three screens"]
    R -->|"half"| T["Treatment<br/>one page"]
    C --> X["Opens the checkout:<br/>exposure is logged"]
    T --> X
    X --> O["Ordered within<br/>24 hours? yes / no"]
    O --> A["Compare the arms<br/>on the agreed day"]
```

Three words in that picture will follow you. **Assignment** is the draw. **Exposure** is the moment when a person reaches the place where the versions differ. The **outcome** is what you count afterwards. Most broken experiments are broken at one of these three.

### How it ended

Here is where we are going. Kirana Cart ran the test for four weeks and got this:

| | People who opened the checkout | Ordered within 24 hours | Share |
|---|---:|---:|---:|
| Control, three screens | 17,480 | 10,488 | 60.0% |
| Treatment, one page | 17,560 | 10,835 | 61.7% |

The new page is 1.7 points ahead. Is that the page, or the coin? Would you ship it? What if cancellations went up as well? And are you sure that both columns were counted in the same way? By the end of section 8 you will have answered each of these with a calculation or a check, and written the decision down.

### Four tools that look alike

All four of these change what some users see, and teams mix them up daily.

| Tool | Question it answers | Who gets the change | Ends when |
|---|---|---|---|
| **Feature flag** | Can we turn this on or off without a release? | Whoever the rule says | The code of the losing side is deleted |
| **Staged rollout** | Does this *version* break something badly? | A growing share, 1% → 100% | Everybody has it |
| **Kill switch** | Can we stop the damage now? | Everybody at once | Never; it stays, and is rehearsed |
| **A/B test** | Did this change *cause* a better or worse result? | A random share, **with an equal group kept back for comparison, in the same period** | The agreed day |

A flag is a mechanism: the A/B test and the kill switch are usually built on one. What makes something an experiment is the random control group and a decision rule that was written first.

A staged rollout on Google Play is not an A/B test, even though Play picks the devices at random. It has a "treatment", the people who *installed* the update, and no matching control. Among the chosen 10%, those who update on the first day are on Wi-Fi, have free storage and use the phone a lot. If you compare them with everybody on the old version, you are comparing quick updaters with slow ones. This is good enough to notice that crashes tripled. It is not good enough to conclude that orders rose by 2%. [Section 9](#what-is-special-about-apps) returns to this.

### When not to run one

An experiment costs weeks, a second code path, and care. Do not run one when:

- **The change is owed.** A security repair, a legal requirement, a price that was displayed wrongly. You would not keep half the users on the broken version even if they ordered more.
- **It is plainly a bug.** The Pay button is hidden on small screens. Repair it, release in stages, watch the numbers.
- **You have too few people.** The calculation comes in section 4, but here is the feeling for it: a checkout seen by 200 people a week would need more than three *years* to notice the improvement that Kirana Cart is looking for.
- **No result would change what you do.** If the redesign ships either way, test for *harm* with a rollout, and do not call it an experiment.
- **It would be wrong to do it to people.** Hiding the total price from half the customers is not made acceptable by measuring it. See [section 11](#ethics-and-dark-patterns).
- **You cannot isolate the arms.** If one person's version changes another person's experience, as in a chat or a marketplace, a simple coin per person gives a wrong answer. See [interference](#interference-when-one-persons-version-touches-another).

With few users there is still a lot you can do: watch five people use the page, read support messages, repair what is obviously broken, test only bold changes, or measure a step that happens far more often than an order.

One more reason for modesty. Teams at large companies that have run thousands of tests report that most ideas do not work. At Microsoft, about a third of the tested ideas improved the number they were meant to improve; in the well-polished Bing search engine it was 10 to 20% ([Kohavi and others, 2014](https://www.exp-platform.com/Documents/2014%20experimentersRulesOfThumb.pdf)). These were good ideas by capable people. That is why it is worth finding out.

The question is now clear. Before Imran writes any code, the team has to say exactly what they will count.

---

## Design it on one page

### The hypothesis

"Let's test the new checkout" cannot fail, so it cannot teach you anything either. A **hypothesis** can turn out to be wrong. A useful form has four parts: *because* (what you saw), *if* (what you change), *then* (which number moves, and how much), *for whom*.

> **Because** 24% of people leave between the address and the payment screen, and in interviews they say they did not know how many steps were left, **if** we put all three steps on one page, **then** the share of people who order within 24 hours of opening the checkout will rise by at least 1.5 percentage points, **for** signed-in customers on app version 5.9 or newer.

If it fails, you have learnt that the number of steps was not the reason, which is worth knowing. Notice the number, 1.5. It is not a prediction. It is the smallest improvement that would be *worth having*: Neha and Imran will have to keep the page working for years, and for a gain of 0.1 they would not bother. This number is called the **minimum detectable effect** (**MDE**), and it will decide how long the test runs.

**A percentage point is not a percent.** From 60.0% to 61.5% is a rise of 1.5 **percentage points** (pp), the plain subtraction. This is the **absolute lift**. Relative to where you started it is 1.5 ÷ 60 = 2.5%, the **relative lift**. "Orders up 2.5%" and "conversion up 1.5 points" are the same fact, and a misread one ruins a calculation. Always write which one you mean.

### The primary metric

A **metric** is a number computed from what people did. You need exactly one **primary metric**, the one that decides. If you have five and pick afterwards, you will pick the one that chance favoured.

Kirana Cart chose: *of the people who opened the checkout, the share who placed at least one order within 24 hours of first opening it*. Every word was argued about.

- **"People"**, not visits, because the coin was tossed for people. [Later](#sessions-are-not-independent) you will see how counting visits produces false results.
- **"Who opened the checkout"**, because nobody else could be affected.
- **"At least one order"** makes the outcome yes or no for each person. A number like this, the share of people who did something, is called a **conversion rate**.
- **"Within 24 hours"** gives everyone the same time. Without it, someone who arrived on day 1 has four weeks to order and someone who arrived on day 28 has one evening.
- **"Placed"** means that the *server* accepted it. A tap on "Pay" is not an order.

A good primary metric moves within the time you have, is close to what the business really wants, and cannot be improved by a trick. "Taps on Pay" fails the last test: a page that fails and makes people tap three times would win.

### Secondary metrics and guardrails

**Secondary metrics** explain. How long did the checkout take? At which field did people stop? They help you to understand the result, and they do not decide it.

**Guardrail metrics** protect. They are numbers you refuse to damage for the sake of the primary metric. For an app, think of these every time:

| Guardrail | Why it is there | Kirana Cart's limit |
|---|---|---|
| Stability: people who saw a crash, people who saw an ANR | A new screen is new code | At most +0.2 pp and +0.15 pp |
| Speed: time until the checkout is usable, 90th percentile | One page loads three things at once | At most +100 ms |
| Regret: people who cancelled an order | A faster checkout can also mean more mistakes | At most +0.5 pp |
| Money: revenue per person who opened the checkout | More orders of smaller value may be worth nothing | At most ₹6 less |
| Trust: uninstalls, notifications switched off, support messages | Slow to show, expensive to lose | Watched, no limit |

(An **ANR**, "application not responding", is a frozen app; see [15](15-crash-anr-and-observability.md#anrs). The **90th percentile**, or p90, is the time that 90% of openings beat. Speed belongs in percentiles because an average hides the slow phones; more in [section 9](#speed-experiments).)

The third column holds the part that beginners leave out. "No significant increase in crashes" is not a guardrail. With few people, *nothing* is significant, and a disaster passes. Decide how much harm you would tolerate, called the **margin**, and demand that the data *rule out* anything worse. How to check this comes in section 4.

### Ratio metrics can move for the wrong reason

A **ratio metric** divides one total by another: revenue ÷ orders, crashes ÷ sessions, taps ÷ views. If your change moves the *bottom*, the ratio moves although nothing got better or worse.

Here is the real case from this test. The average order value was ₹520 in control and ₹517 in treatment. "The new page makes people buy less!" Now look per *person*:

```text
control    0.600 orders per person × ₹520 = ₹312 per person
treatment  0.617 orders per person × ₹517 = ₹319 per person
```

(To keep the sum simple, nobody here places a second order on the same day.) The page persuaded some people who only wanted milk and bread to finish. Their small orders pull the average order down, and the shop earns more. Prefer metrics **per person assigned or exposed**, whose bottom number your change cannot touch. "Crash-free sessions" has the same trap: a version in which people open the app more often has more sessions, and looks more stable.

### The decision rule, before you start

Write down what you will do for each possible result, while you still do not know it. Afterwards, everybody has a favourite. Here is the page that Kirana Cart signed. Its rule uses the **95% confidence interval**, the range of effects that fit the data. Section 4 explains it, so read it as "the plausible range" for now.

```text
EXPERIMENT   one_page_checkout            OWNER  checkout-team (Imran, Neha)
HYPOTHESIS   One page instead of three raises orders by at least 1.5 pp (60.0 % → 61.5 %).
WHO          Signed-in customers, app 5.9+, not in the holdout group.
UNIT         Account. Split 50 / 50.
EXPOSURE     The person taps "Checkout". Logged at that tap, in both arms.
PRIMARY      Share of exposed people with an order accepted within 24 h of first exposure.
GUARDRAILS   Upper end of the 95 % interval must stay below: cancelled +0.5 pp,
             crash +0.2 pp, ANR +0.15 pp, p90 time to usable +100 ms.
             Lower end for revenue per person must stay above −₹6.
SIZE         About 17,000 people per arm (5 % false alarms, 80 % power).
TIME         Mon 28 Sep to Sun 25 Oct 2026, four whole weeks. Read on Thu 29 Oct. No earlier
             decision, except stopping for harm.
SHIP         Primary interval entirely above 0, and every guardrail holds.
KEEP OLD     Interval entirely below 0; or it contains 0 and lies below +1.5 (nothing worth having).
UNCLEAR      Interval contains both 0 and +1.5. Keep old; decide once whether a longer test is worth it.
GUARDRAIL    Broken limit: do not ship, even with a winning primary metric. Repair, test again.
CLEAN-UP     Losing code and the flag deleted by 15 Dec 2026.
```

Take the wording of SHIP seriously. It asks for "better than nothing", and not for "certainly at least 1.5". You could demand more, and would need more people. What matters is that you choose now.

The page says "account" and "split 50/50". The next question is how a phone tosses a coin so that the same person always gets the same side.

---

## Who gets which version

### What to toss the coin for

The thing you toss the coin for is the **randomisation unit**. There are three usual choices.

| Unit | Good for | What goes wrong |
|---|---|---|
| **Account** (signed-in user) | Anything after sign-in; the same on phone, tablet and web | Does not exist before sign-in |
| **Installation** (an id your app creates at first start, or Firebase's installation id) | Onboarding, sign-up, anything before sign-in | A reinstall or "clear data" makes a new one; two devices of one person can be in different arms; several people may share one |
| **Session** or request | Invisible server changes, such as a ranking | A visible screen would change from visit to visit; also, what you did in one visit affects the next |

Choose the unit by asking: *for how long, and across which devices, must the experience stay the same?* A checkout must not change between two visits, or people are confused, and you no longer know which version caused the order. Kirana Cart needs sign-in before the checkout, so the account is right.

Now the awkward cases, because they are where Android experiments go wrong:

- **Signed out, then signed in.** Testing the *welcome screen*? Use the installation id, and keep it after sign-in. If you change from installation id to account id halfway, you toss the coin twice, and half of the people see both versions. If the outcome is only visible on the account, such as an order next week, record which installation belonged to which account at sign-in.
- **Reinstall.** A new installation id is a new coin toss. The person is counted twice, perhaps on both sides. With few reinstalls this only blurs the result a little. If your change *causes* reinstalls, it biases it.
- **Several devices.** With an account as the unit, phone and tablet agree. With an installation, they may not.
- **A shared tablet.** Two accounts, two draws: correct, *if* the app draws again at every change of account. Forgetting this gives Ravi the arm of Asha.
- **Backup.** Android's automatic backup can copy your installation id to a new phone. Then two devices are "the same". Exclude the file that holds it, or accept the case deliberately ([06](06-app-components-manifest-resources.md) explains backup rules).

Never use a hardware identifier or the advertising id as the unit. The first is not available to ordinary apps, the second can be reset or deleted by the user, and both create privacy duties you do not need.

### A coin that remembers

You could draw a random number and store it. Then the phone, the tablet and the server would each have to know it, and a cleared cache would toss again. The usual solution needs no storage. Take the person's id, scramble it with a **hash function**, and use the result as the random number.

A hash function turns any text into a number that looks random, but the same text *always* gives the same number. Kirana Cart uses SHA-256, which exists on every platform. The number is cut down to 10,000 possible values, called **buckets**, so that one bucket is 0.01% of the people:

```kotlin
/** A stable number from 0 to 9,999 for this person in this draw. */
fun bucket(salt: String, unitId: String): Int {
    val digest = MessageDigest.getInstance("SHA-256").digest("$salt:$unitId".toByteArray())
    val number = ByteBuffer.wrap(digest).long.toULong()      // the first 8 of 32 bytes
    return (number % 10_000u).toInt()
}
```

For account `acct-3` and the text `opc-2026-09-28:arm` in front of it, the result is 5,248. Buckets 0 to 4,999 are control and 5,000 to 9,999 are treatment, so `acct-3` gets the one page: today, tomorrow, on the tablet, offline, and on the server.

(The file needs the imports `java.nio.ByteBuffer` and `java.security.MessageDigest`. `toULong()` is there because half of all `Long` values are negative, and `%` keeps the sign. Dividing 2⁶⁴ values into 10,000 buckets leaves some buckets one value larger than others. The effect is far too small to measure.)

Do not use `String.hashCode()` for this. It was made for hash tables, and similar ids such as `acct-1` and `acct-2` give neighbouring numbers. A fast hash made for the purpose, such as MurmurHash3, is fine as well, and many tools use one. What matters is that every platform uses the same function on the same bytes.

### Why each experiment needs its own salt

The text in front of the id is called the **salt**. Leave it out, and `acct-3` has the same bucket in *every* experiment. The people in buckets 5,000 to 9,999 then get the treatment of all your tests, always together. If the checkout test and the search test run at the same time, everybody with the new checkout also has the new search, and you can never tell which one worked. Old experiments leave marks too: people annoyed by last month's treatment are all in this month's treatment.

With a salt per experiment, the draws are independent. Imran checked it with a million made-up accounts:

```text
uniform: smallest cell 9796, largest 10234, chi-square 86.4 (alarm above 148.2)
two salts: in treatment of both 249771 of 1,000,000 (expected 250,000), chi-square 0.08 (alarm above 10.83)
same salt: in treatment of both 499642 of 1,000,000
ramp 10% -> 50%: enrolled 94639 -> 474250, people who left or changed arm: 0
arms at 50%: 237214 / 237036, SRM chi-square 0.07
one layer, two experiments: people in both 0
holdout: 49851 of 1,000,000
test vectors: acct-1 2, acct-2 2681, acct-3 5248, नेहा 5362
snapshot, session, exposure, forced-variant and config checks passed
```

Read it line by line, because these are the tests you should run on your own code.

- **Uniform.** A million people in 100 cells should give about 10,000 per cell, and the cells range from 9,796 to 10,234. The *chi-square* sums up how uneven the cells are. You will calculate one by hand in section 7. For 100 cells, chance alone goes above 148.2 only once in 1,000 tries; 86.4 is unremarkable.
- **Two salts.** Of a million, 249,771 are in the treatment of both. If the draws are independent, it should be half of a half, 250,000.
- **Same salt.** 499,642: *everybody* in one treatment is in the other. This is the bug.
- **Ramp, layer and holdout** are the subject of the next parts.
- **Test vectors** are fixed examples. The server team computed the same four numbers with Python, including the name written in Devanagari, which catches a platform that does not use UTF-8. Put them in a unit test on both sides.

<details>
<summary>The core of the check, to try yourself</summary>

It uses `bucket`, `assign` and the model that follow below.

```kotlin
fun main() {
    val ids = List(1_000_000) { "acct-$it" }
    fun config(ramp: Int) = ExperimentConfig(
        key = "one_page_checkout", salt = "opc-2026-09-28",
        layer = "checkout-layer", layerSlots = 0..9_999, ramp = ramp,
        weights = listOf("three_step" to 5_000, "one_page" to 5_000), minVersionCode = 590,
    )

    // uniform: 100 cells, about 10,000 people in each
    val cells = IntArray(100)
    ids.forEach { cells[bucket("opc-2026-09-28:arm", it) / 100]++ }
    println("chi-square %.1f, alarm above 148.2".format(
        cells.sumOf { (it - 10_000.0) * (it - 10_000.0) / 10_000.0 }))

    // independent: a quarter of all people should be in both treatments
    println(ids.count { bucket("exp-a", it) >= 5_000 && bucket("exp-b", it) >= 5_000 })

    // monotonic: whoever took part at 10% has the same answer at 50%
    val moved = ids.count { id ->
        val before = assign(Experiments.Checkout, config(1_000), id, 590)
        before.enrolled && before != assign(Experiments.Checkout, config(5_000), id, 590)
    }
    println("moved: $moved")
}
```

</details>

### Raising the share without moving people

You do not start with half of all customers. You start with 1%, then 10%, then everybody. This is the **ramp**. It has two requirements that are easy to miss: whoever is in must *stay* in, and nobody may change sides.

The obvious code gets it wrong:

```kotlin
// 🔴 one draw for two decisions
val showOnePage = bucket(salt, accountId) < rampPercent * 100
```

At 10%, the treatment has 10% of the people and everybody else is "control". Raise it to 50%, and 40% of all people move from control to treatment in the middle of the experiment. What they do afterwards is a mixture. The sizes of the arms also change over time, which can even reverse the result, as [Simpson's paradox](#segments-and-simpsons-paradox) will show.

Use two separate draws. The first decides *whether you take part*, and grows. The second decides *which arm*, and never changes:

```text
ramp 10 %:   takes part if bucket("salt:ramp", id) < 1,000     about 10 % of the people
ramp 50 %:   takes part if bucket("salt:ramp", id) < 5,000     the same people, and more
always:      treatment  if bucket("salt:arm",  id) ≥ 5,000     half of whoever takes part
```

Since `< 5,000` includes everything that is `< 1,000`, the group only grows. This is called a **monotonic** ramp. In the run above, 94,639 people took part at 10% and 474,250 at 50%, and the number who left or changed arm is 0.

If you want to change the split between the arms, or repair a serious bug in the assignment, use a **new salt** and start again. Everybody is drawn afresh, and the old data is not mixed with the new.

### Several experiments at once

Usually you can let experiments overlap. With independent salts, half of each arm of test 1 is in each arm of test 2, so test 2 shifts both sides equally and the comparison survives. Large companies run hundreds of tests on the same people like this.

Sometimes two changes do not fit together: one test turns the checkout into one page, another adds a progress bar to the three screens. For these, put both into a **layer**. A layer is one more draw, with its own salt, shared by a group of experiments, and each experiment owns a range of its buckets:

```text
bucket("checkout-layer", id)    0 … 4,999      → one_page_checkout
                                5,000 … 9,999  → checkout_progress_bar
```

Nobody can be in both. This is **mutual exclusion**. The price is traffic: each test gets half of the people and needs twice the time. So use a layer only where two tests touch the same screen.

A **holdout** is a group, say 5% of all people, who receive *none* of the new things for half a year. It answers a different question: "What did all our experiments together bring?" That is often less than the sum of the single wins. The price is that 5% of your customers wait, so end it on a fixed date and give those people everything. Never keep security repairs from a holdout group.

### The whole decision in one function

What the app knows about an experiment is fixed when you compile it. What the server may change arrives as data. Keep the two apart:

```kotlin
interface Variant { val key: String }

enum class CheckoutLayout(override val key: String) : Variant {
    ThreeStep("three_step"),
    OnePage("one_page"),
}

/** What the APP knows: compiled in, checked by the compiler. */
class Experiment<V : Variant>(
    val key: String,
    val control: V,
    val variants: List<V>,
    val owner: String,
    val expiresOn: String,                                   // yyyy-MM-dd, checked by a nightly test
)

object Experiments {
    val Checkout = Experiment(
        key = "one_page_checkout",
        control = CheckoutLayout.ThreeStep,
        variants = CheckoutLayout.entries,
        owner = "checkout-team",
        expiresOn = "2026-12-15",
    )
}

/** What the SERVER decides: can change without a release. */
data class ExperimentConfig(
    val key: String,
    val salt: String,                                        // new salt = new draw
    val layer: String,
    val layerSlots: IntRange,                                // which part of the layer it owns
    val ramp: Int,                                           // 0..10,000: share of its slots taking part
    val weights: List<Pair<String, Int>>,                    // arm key to share; adds up to 10,000
    val minVersionCode: Long,
)
```

And the assignment, with each reason for *not* taking part named, because you will want to count them:

```kotlin
data class Decision<V : Variant>(val variant: V, val enrolled: Boolean, val reason: String)

const val HOLDOUT_SALT = "holdout-2026-h2"
const val HOLDOUT_SIZE = 500                                 // 5%

fun <V : Variant> assign(
    experiment: Experiment<V>,
    config: ExperimentConfig?,
    unitId: String?,
    versionCode: Long,
): Decision<V> {
    fun out(reason: String) = Decision(experiment.control, enrolled = false, reason)

    if (config == null) return out("no_config")
    if (unitId == null) return out("no_unit")
    if (versionCode < config.minVersionCode) return out("old_version")

    // Check the WHOLE config first. If this build lacks one arm, nobody on it may take part;
    // dropping only the users of the missing arm would unbalance the groups.
    val byKey = experiment.variants.associateBy { it.key }
    val valid = config.weights.sumOf { it.second } == 10_000 &&
        config.weights.all { (key, weight) -> key in byKey && weight >= 0 }
    if (!valid) return out("bad_config")

    if (bucket(HOLDOUT_SALT, unitId) < HOLDOUT_SIZE) return out("holdout")
    if (bucket(config.layer, unitId) !in config.layerSlots) return out("other_experiment")
    if (bucket("${config.salt}:ramp", unitId) >= config.ramp) return out("not_ramped")

    val draw = bucket("${config.salt}:arm", unitId)          // a separate draw from the ramp
    var end = 0
    for ((key, weight) in config.weights) {
        end += weight
        if (draw < end) return Decision(byKey.getValue(key), enrolled = true, "assigned")
    }
    error("weights add up to 10,000, so this line is never reached")
}
```

Two details deserve a second look.

**Not taking part is not the same as control.** Both show three screens. But a person in the control arm was *drawn*, and is counted. A person without a config, on an old version or in the holdout group was not drawn, and must not be counted. That is why the function returns `enrolled` as well as the variant. If you count the undrawn as control, control fills up with people on old versions and bad networks.

**A build that does not know an arm must refuse the whole experiment.** Suppose the server adds an arm `two_page` that version 5.9 has never heard of. If the app only rejected people drawn for `two_page` and kept the others, one arm would lose exactly the people on 5.9. The sides would be different kinds of people. So one unknown arm means that nobody on this build takes part.

Now everyone has a side. The next question is how many people have to pass through before the difference between the sides means anything.

---

## Statistics from zero

This section needs patience and no talent. Each step uses only the one before it.

### Two groups differ even when nothing is different

Suppose the new page makes *no difference at all*. In both arms, each person orders with a chance of 60%. Take 100 people for each arm and count. You expect 60 and 60. Let the computer do it ten times:

```python
# chance.py
import random

random.seed(31)
print("run   A orders   B orders   B minus A")
for run in range(1, 11):
    a = sum(random.random() < 0.60 for _ in range(100))
    b = sum(random.random() < 0.60 for _ in range(100))
    print(f"{run:>3} {a:>10} {b:>10} {b - a:>+11}")
```

```text
run   A orders   B orders   B minus A
  1         55         67         +12
  2         63         60          -3
  3         58         56          -2
  4         60         56          -4
  5         56         65          +9
  6         50         67         +17
  7         58         49          -9
  8         62         58          -4
  9         58         57          -1
 10         66         56         -10
```

Look at run 6. "One page brings 17 more orders per 100 people!" In this little world the page does nothing, and we know it, because we wrote the program. Such a comparison of two identical versions is an **A/A test**, and it is the best teacher in this subject. Whenever you wonder what chance can do, let two identical things compete.

So the question about the real result is never "is there a difference?" There always is. The question is: *is the difference larger than what chance alone usually produces?* For that we need a measure of "usually".

### How far one person is from the average

Write 1 for a person who ordered and 0 for one who did not. Take ten people, six of whom ordered. The average is 0.6. How far are they from the average, typically?

- Six people have a 1. Their distance is 0.4, squared 0.16.
- Four people have a 0. Their distance is 0.6, squared 0.36.

The average squared distance is (6 × 0.16 + 4 × 0.36) ÷ 10 = 2.4 ÷ 10 = **0.24**. This is called the **variance**. We square so that distances to the left and to the right do not cancel. Its square root, √0.24 ≈ 0.49, is the **standard deviation**: the typical distance of *one person* from the average.

For yes/no outcomes there is a shortcut. With a share *p* the variance is always p × (1 − p). Check: 0.6 × 0.4 = 0.24.

### How far an average of many people is from the truth

One person tells you little. An average of many is steadier, because high and low cancel. How much steadier?

Variances of independent things add up. (Independent means: one person's order says nothing about the next person's.) So the *total* of n people has the variance n × 0.24. The average is the total divided by n, and dividing by n divides a *squared* distance by n². So:

```text
variance of the average = n × 0.24 ÷ n² = 0.24 ÷ n
typical distance of the average from the truth = √(0.24 ÷ n)
```

This last number is the **standard error** (**SE**). The standard deviation is about people. The standard error is about your *estimate*. For our groups of 100: √(0.24 ÷ 100) = 0.049, or 4.9 percentage points. That fits the ten runs, where 60 often came out as 55 or 65.

Notice the square root. To halve the error you need *four* times the people. This one fact is behind every long experiment.

We compare two groups, and each has its own error. Again the variances add, also when you subtract the averages, because an error in either one disturbs the difference:

```text
SE of the difference = √( pA(1 − pA)/nA  +  pB(1 − pB)/nB )
two groups of 100:     √( 0.24/100 + 0.24/100 ) = 0.069 = 6.9 points
```

So a difference of 17 points, run 6, is about 2.5 standard errors. Rare, but we looked at ten runs. Remember that for later.

### The bell, and the number 1.96

If you ran the A/A test thousands of times and drew how often each difference occurs, you would get a hill around zero: many small differences, few large ones. For averages of many independent people, this hill always has the same shape, the **normal distribution** or bell curve, whatever single people do. (The theorem behind it is the **central limit theorem**.) For this shape, the shares are known:

- about 68% of the results lie within 1 standard error of the truth,
- **95% within 1.96 standard errors**,
- 99.7% within 3.

This holds when each arm has at least some dozens of people with a yes and some dozens with a no. For very skewed numbers, such as revenue with a few huge orders, you need thousands.

### The confidence interval

Turn the sentence around. If the measured difference is within 1.96 SE of the truth in 95 of 100 experiments, then the truth is within 1.96 SE of the measured difference in 95 of 100 experiments. So:

```text
95% confidence interval = measured difference ± 1.96 × SE
```

Months earlier, Imran had tried a rough version of the page in one city, with 1,000 people per arm: 600 ordered in control and 630 in treatment. By hand:

```text
difference   63.0% − 60.0% = 3.0 points
SE           √( 0.60 × 0.40/1,000 + 0.63 × 0.37/1,000 )
           = √( 0.000240 + 0.000233 ) = √0.000473 = 0.0218 = 2.18 points
interval     3.0 ± 1.96 × 2.18 = 3.0 ± 4.3   →   from −1.3 to +7.3 points
```

Read it as: "Effects from −1.3 to +7.3 fit these data reasonably well." The page may help a lot, or do nothing, or even harm a little. The trial was not a failure of the page. It was too small to say.

What exactly does "95%" promise? It is a promise about the *method*. If you do this for many experiments, about 95 in 100 of your intervals contain the true effect. It does not say that *this* interval has a 95% chance: the truth is either in it or it is not, and you cannot see which. In daily work people say "we are 95% confident", and little harm is done. The Firebase documentation does the same. In an interview, say it correctly.

### The p-value, and what it is not

The **p-value** is a second way to say the same thing. Assume that the page makes no difference. This assumption is called the **null hypothesis**. How often would chance alone produce a difference *at least as large as the one you saw*, in either direction?

For the small trial: 3.0 ÷ 2.18 = 1.38 standard errors. This count of standard errors is called the **z score**. On the bell curve, 16.8% of the results are at least 1.38 away from the middle. So p = 0.168. If the page did nothing, about one trial in six would look like this.

Teams agree on a limit beforehand, usually 0.05, called the **significance level** or **alpha** (α). Below it, the result is called **statistically significant**: chance alone would seldom do this. The limit belongs to the interval you know: p is below 0.05 when the 95% interval does not contain 0. (Tools differ in tiny details of the calculation, so right at the limit the two can disagree.)

Now the part that senior people also get wrong.

| p = 0.03 does **not** mean | Because |
|---|---|
| "There is a 3% chance that the page does nothing." | The calculation *assumed* that it does nothing. It cannot also tell you how likely that is. |
| "There is a 97% chance that the page is better." | The same mistake, the other way round. |
| "The effect is large", or important. | With a million people, a useless 0.1 point is significant. Look at the interval. |
| "If we repeat it, it will be significant again." | At p = 0.03, a repeat with the same size may easily miss. |

And p = 0.4 does not mean "no effect". It means "chance could easily do this", which is also what you get from a real effect and too few people.

How likely is it, then, that a significant winner is real? That depends on how often your ideas work. Suppose 1 in 10 of your ideas is truly good. Of 1,000 ideas, 100 are good, and a test with 80% power (explained next) finds 80 of them. Of the 900 useless ones, 2.5% win by luck, which is 22 or 23. So of about 102 "winners", 22% are false. With 1 good idea in 3 it is 6%. This share is the **false positive risk**. It is why a surprising result deserves a second test, and why people who run many tests know **Twyman's law**: a figure that looks interesting or different is usually wrong.

### The two ways to be wrong

| | The page truly does nothing | The page truly helps |
|---|---|---|
| **You say "it works"** | **False positive** (type I error). You control it with α: 5% | Correct |
| **You say "not proven"** | Correct | **False negative** (type II error). You control it with the number of people |

**Power** is the chance to find an effect that is really there, if it has a given size. The usual target is 80%, so one real improvement in five is missed. Choose 90% when missing it would be expensive.

The figure shows both errors at once. The left curve is the world without an effect. The right curve is the world where the page truly brings 1.5 points. The dashed line is where you start to say "significant".

![Two bell curves, one around zero and one around plus 1.5 points. The decision line at plus 1.03 leaves 2.5% of the first curve on its right and 82% of the second](assets/31-power.svg)

The red area is the false alarms, 2.5% on each side. The blue area is the power. If you move the line to the right, you get fewer false alarms and less power. The only way to improve both is to make the curves *narrower*, and only more people (or less noise) can do that.

### How many people: derive it once

Look at the figure and ask how far apart the curves must be. Say the true effect is *d*.

- From the middle of the left curve to the line it is 1.96 SE, so that chance crosses it only 5% of the time.
- 80% of the right curve must lie past the line. On a bell curve, 80% lies to the right of the point that is 0.84 SE *left* of its middle. So from the line to the middle of the right curve it is 0.84 SE.

Together: d = 1.96 SE + 0.84 SE = **2.8 SE**. With n people in each arm and variance V = p(1 − p), the standard error is √(2V/n). Put it in and solve for n:

```text
d  = 2.8 × √(2V / n)
d² = 7.84 × 2V / n
n  = 15.7 × V / d²       usually rounded to   n ≈ 16 × p × (1 − p) ÷ d²
```

This is the formula that [chapter 15](15-crash-anr-and-observability.md#on-call-triage-playbook) uses for crash rates, and now you know where the 16 comes from. For Kirana Cart, p = 0.60 and d = 0.015:

```text
n ≈ 16 × 0.60 × 0.40 ÷ 0.015² = 3.84 ÷ 0.000225 ≈ 17,067 people per arm
```

The more exact calculation in the script below, which uses 61.5% for the second arm, gives 16,632. The difference is not important. What *d* does is:

| Smallest effect you want to notice | People per arm |
|---:|---:|
| 3.0 points | 4,267 |
| **1.5 points** | **17,067** |
| 0.75 points | 68,267 |

Half the effect costs four times the people. If somebody asks you to "also detect half a percent", this table is the answer.

You can use the formula backwards. A smaller app with 800 people per arm in eight weeks can notice 2.8 × √(2 × 0.24 ÷ 800) ≈ 6.9 points. If no change of yours will ever bring 7 points, do not run the test.

Careful: *d* here is absolute. If a colleague says "a 2.5% lift on 60%", convert it to 0.015 first. Entering 0.025 would give 6,144 people, far too few, and you would not notice the mistake.

### How long: whole weeks, and new faces

Two arms of 17,000 are 34,000 people. "12,000 people open the checkout every week, so three weeks." Wrong, for a reason that surprises everyone once. In week 2 most of those who open the checkout are *the same people*. You need 34,000 *different* people, and new faces become fewer:

| Week | New people who open the checkout | Total |
|---|---:|---:|
| 1 | 12,000 | 12,000 |
| 2 | 9,000 | 21,000 |
| 3 | 7,500 | 28,500 |
| 4 | about 6,500 | about 35,000 |

So it takes four weeks. Get this table from last month's data before you promise a date.

Always run **whole weeks**, two at the very least. People who shop on a Sunday are different from people who shop on a Tuesday, and a test from Thursday to Monday contains the weekend but not the week. Look at the calendar as well. The team chose 28 September to 25 October because Diwali is on 8 November, and a result from the festival week may not hold in January.

### The same thing in Python

Save this as `ab.py`. Two later scripts import it.

```python
# ab.py
from math import sqrt
from statistics import NormalDist

Z = NormalDist()                      # the standard bell curve


def compare(orders_c, users_c, orders_t, users_t):
    """Difference between two proportions, in percentage points."""
    pc, pt = orders_c / users_c, orders_t / users_t
    diff = pt - pc
    se = sqrt(pc * (1 - pc) / users_c + pt * (1 - pt) / users_t)
    pooled = (orders_c + orders_t) / (users_c + users_t)
    se0 = sqrt(pooled * (1 - pooled) * (1 / users_c + 1 / users_t))
    z = diff / se0
    p = 2 * (1 - Z.cdf(abs(z)))
    low, high = diff - 1.96 * se, diff + 1.96 * se
    return pc, pt, diff, se, low, high, z, p


def users_per_arm(p, change, alpha=0.05, power=0.80):
    z_alpha = Z.inv_cdf(1 - alpha / 2)
    z_power = Z.inv_cdf(power)
    p2 = p + change
    variance = p * (1 - p) + p2 * (1 - p2)
    return (z_alpha + z_power) ** 2 * variance / change ** 2


def show(name, *counts):
    pc, pt, d, se, low, high, z, p = compare(*counts)
    print(f"{name}: {pc:.2%} -> {pt:.2%}, change {d * 100:+.2f} pp, "
          f"95% CI {low * 100:+.2f} to {high * 100:+.2f}, z {z:.2f}, p {p:.4f}")


if __name__ == "__main__":
    print("users per arm for 60.0% -> 61.5%:", round(users_per_arm(0.60, 0.015)))
    show("pilot, 1,000 per arm", 600, 1_000, 630, 1_000)
    show("final result", 10_488, 17_480, 10_835, 17_560)
```

```text
users per arm for 60.0% -> 61.5%: 16632
pilot, 1,000 per arm: 60.00% -> 63.00%, change +3.00 pp, 95% CI -1.26 to +7.26, z 1.38, p 0.1680
final result: 60.00% -> 61.70%, change +1.70 pp, 95% CI +0.68 to +2.72, z 3.27, p 0.0011
```

The first two results you know. (`compare` uses the *common* rate of both arms for the p-value, since that calculation assumes they are equal, and the two separate rates for the interval. It hardly matters.) The third is the four-week result. Do it by hand once: the SE is √(0.24/17,480 + 0.236/17,560) = 0.52 points, and 1.7 ± 1.96 × 0.52 gives +0.7 to +2.7. The interval lies above zero. If the page did nothing, a difference like this would appear about once in 900 experiments.

### Averages of money and time

Not every metric is yes or no. Revenue per person is an average, a **mean**, of numbers like 0, 0, 480, 0, 1,250. Everything stays the same, except that you no longer have the shortcut p(1 − p). You compute the variance from the data.

At Kirana Cart, revenue per exposed person averages ₹312 with a standard deviation of ₹345. The deviation is larger than the average, because 40% of the people spend nothing and a few spend a lot. The standard error of the difference is

```text
SE = 345 × √(1/17,480 + 1/17,560) = ₹3.69       interval: 7 ± 1.96 × 3.69 = −0.2 to +14.2
```

The same people, the same weeks, orders clearly up, and revenue is "not significant". That is normal. Money is noisy. To notice ₹10 you would need 16 × 345² ÷ 10² = 19,044 people per arm. This is one reason why the primary metric is orders and revenue is a guardrail.

A few enormous orders can dominate a mean. The usual remedy is to cap each person's value at a limit fixed beforehand, for example the 99th percentile of last month. Say so in the report: you are then measuring capped revenue. Do not test the *median* of revenue here; it may be the same in both arms while real money moves.

### Checking a guardrail

For the primary metric you ask, "Is the interval above zero?" For a guardrail you ask something else: "Does the interval stay below the harm I would accept?"

3.0% cancelled an order in control and 3.1% in treatment. The interval for the difference is −0.26 to +0.46 points. It contains 0, so there is no proof of harm. That alone would not be enough. But its upper end, 0.46, is below the margin of 0.5, so harm of half a point or more does not fit the data. The guardrail holds. Statisticians call this a **non-inferiority** test.

Now imagine the same shares after three days with 1,000 people per arm. The interval would be about −1.4 to +1.6. Still "no significant harm", and yet one and a half points more cancellations are possible. The guardrail does *not* hold; you simply do not know yet. **No proof of harm is not proof of no harm.**

You can now say how many people, for how long, and what the numbers will mean. Next, the app has to show the right screen and count honestly.

---

## Build it on Android

An experiment in an app has a harder life than one on a web page. The process can die in the middle of the checkout. The phone can be offline. The first start happens before any configuration has arrived. This part goes through the journey in order: config, snapshot, screen, exposure, tests.

```mermaid
sequenceDiagram
    participant S as Server
    participant D as DataStore
    participant A as App session
    participant C as Checkout
    participant L as Analytics
    A->>D: read last saved config
    D-->>A: config, or nothing
    A->>A: create the snapshot (fixed for this session)
    A->>S: fetch config in the background
    S-->>D: saved for the NEXT session
    Note over A,C: the person shops
    C->>A: "Checkout" tapped: which layout?
    A-->>C: one page, enrolled
    C->>L: exposure, once, same place in both arms
    C->>C: only now load and show the layout
```

### Decide once per session

The first rule is that an answer must not change while somebody is looking. If the server ends the experiment while Asha types her address, her screen must stay as it is. So all answers are fixed when a session begins, in a **snapshot**:

```kotlin
/** Every answer for one session. Nothing in it changes after it is created. */
class ExperimentSnapshot(
    val sessionId: String,
    private val unitId: String?,
    private val versionCode: Long,
    private val configs: Map<String, ExperimentConfig>,
    private val forced: Map<String, String> = emptyMap(),    // filled only in internal builds
) {
    operator fun <V : Variant> get(experiment: Experiment<V>): Decision<V> {
        val wanted = forced[experiment.key]
        experiment.variants.firstOrNull { it.key == wanted }?.let {
            return Decision(it, enrolled = false, "forced")
        }
        return assign(experiment, configs[experiment.key], unitId, versionCode)
    }
}

/** Decides when a new session, and so a new snapshot, begins. */
class ExperimentSessions(
    private val timeoutMs: Long = 30 * 60_000,
    private val now: () -> Long,                             // elapsedRealtime() on Android
    private val create: () -> ExperimentSnapshot,
) {
    var current: ExperimentSnapshot = create()
        private set
    private var leftAt: Long? = null

    fun onBackground() { leftAt = now() }

    fun onForeground(inCheckout: Boolean) {
        val away = leftAt?.let { now() - it } ?: return
        leftAt = null
        if (away >= timeoutMs && !inCheckout) current = create()
    }

    fun onAccountChanged() { current = create() }            // another person, another draw
}
```

What is a "session"? An Android process can live for days, so "until the process ends" is too long. Here, a new session begins when somebody returns after at least 30 minutes away. It does not begin in the middle of a checkout, even after a long phone call. And it always begins when the account changes, because a different person has a different draw. If an account can change while the checkout is open, close the checkout first.

`now` should be `SystemClock.elapsedRealtime()`, which counts steadily. The wall clock can be moved by the user ([02](02-kotlin-stdlib-and-apis.md#the-three-android-clocks)).

One thing must *not* wait for the next session: the kill switch. If the one page loses orders, you want it gone within minutes. Read it live, separately from the snapshot, at the entry to the checkout. A person whose treatment was switched off is still counted in the treatment arm, since the coin was tossed; you only change what they see. That is described under [intention to treat](#everybody-assigned-or-only-the-exposed).

### Where the config lives

The last good config is kept in **DataStore**, so a start needs no network. This follows the pattern from [chapter 20](20-firebase-and-play-services.md#remote-config): use what you have, and fetch for next time.

```kotlin
// Android sample, not compiled for this chapter.
class ExperimentConfigStore(
    private val dataStore: DataStore<Preferences>,
    private val api: ExperimentApi,
    private val json: Json,
) {
    private val key = stringPreferencesKey("experiments_v1")

    /** Never fails and never uses the network. A damaged file means "no experiments". */
    suspend fun cached(): Map<String, ExperimentConfig> {
        val text = dataStore.data
            .catch { if (it is IOException) emit(emptyPreferences()) else throw it }
            .first()[key] ?: return emptyMap()
        return try {
            json.decodeFromString<List<ExperimentConfigDto>>(text)
                .map { it.toModel() }.associateBy { it.key }
        } catch (e: IllegalArgumentException) {     // includes SerializationException
            emptyMap()
        }
    }

    /** Called in the background after start. The running session keeps its snapshot. */
    suspend fun refresh() {
        val fresh = api.experiments()               // throws when offline: the caller tries later
        dataStore.edit { it[key] = json.encodeToString(fresh) }
    }
}
```

`cached()` is read once at start, off the main thread, before the first screen that belongs to an experiment. It usually takes milliseconds. Hold the splash screen for it if your very first screen is under test, with a time limit; otherwise let the start go on.

**The first launch.** A new installation has no config. The snapshot answers `no_config`: the old checkout, not enrolled. For Kirana Cart that is harmless. The config arrives while the person looks at groceries, and signing in creates a new snapshot that already contains it.

For an experiment on *onboarding* it is fatal, since the first launch is the experiment. You have three honest choices:

- **Ship the config inside the app.** The assignment is a calculation, so it works offline in the first second. The cost is that you can change the ramp only with a release.
- **Wait briefly for the server**, say 2 seconds, with the same neutral screen in both arms. Whoever is not served in time sees the old version and is *not enrolled*. The result then holds only for people whose network was quick enough.
- **Let the server decide** in the first call that the app makes anyway.

What you must not do is to show control when the config is late and *count it as control*. All the slow networks would land in one arm.

**Offline** works by itself: the config is stored, and the hash needs no network. The exposure event waits on the phone until there is one.

### Branch once, at the edge

The Boolean must not wander through forty files. Choose the screen in one place, where the user enters the checkout, and let everything behind it know nothing about experiments:

```kotlin
// Android sample, not compiled for this chapter.
@HiltViewModel
class CheckoutEntryViewModel @Inject constructor(
    savedState: SavedStateHandle,
    sessions: ExperimentSessions,
    exposures: ExposureLogger,
    killSwitches: KillSwitches,
) : ViewModel() {

    val layout: CheckoutLayout

    init {
        val restored = savedState.get<String>("layout")
            ?.let { key -> CheckoutLayout.entries.firstOrNull { it.key == key } }
        val snapshot = sessions.current
        val decision = snapshot[Experiments.Checkout]

        // Before anything variant-specific is loaded, and in the same place for both arms.
        if (restored == null) exposures.log(snapshot.sessionId, Experiments.Checkout, decision)

        layout = if (killSwitches.onePageCheckoutOff) CheckoutLayout.ThreeStep
                 else restored ?: decision.variant
        savedState["layout"] = layout.key
    }
}

@Composable
fun CheckoutRoute(viewModel: CheckoutEntryViewModel = hiltViewModel()) {
    when (viewModel.layout) {
        CheckoutLayout.ThreeStep -> ThreeStepCheckout()
        CheckoutLayout.OnePage -> OnePageCheckout()
    }
}
```

Why this way?

- **No flicker.** The layout is known before the first composition. The common mistake is `val flag by flags.collectAsStateWithLifecycle(initialValue = false)`. Compose draws the old checkout first and replaces it a few frames later, *only in the treatment*. People see a jump, and you measure the jump along with the page. If the answer is not ready, show a neutral placeholder in both arms and never the control.
- **Process death.** If Android stops the app while Asha reads an SMS code, a new process restores the checkout. `SavedStateHandle` brings back the layout that she had ([07](07-lifecycle-viewmodel-navigation.md#savedstatehandle--process-death)), even if the config has changed since. Her half-typed address fits the screen that it was typed into. Give each layout its own state keys.
- **Clean-up.** When the test ends, you delete one `when` and one package.

If the arms differ in *logic* and not in a screen, for example in how delivery slots are chosen, do the same in dependency injection: let a provider return one of two implementations of an interface, created when the checkout is entered ([10](10-dependency-injection.md)). Do not resolve it in a `@Singleton`: that would freeze the answer for the life of the process, across accounts.

### Exposure: once, at the fork, the same in both arms

Reading a flag is not exposure. The snapshot may be read at start for people who never open the checkout. If you count them, you count thousands who could not be affected, and the effect drowns. Exposure is logged where the paths *divide*:

```kotlin
data class Exposure(val experiment: String, val variant: String, val sessionId: String)

class ExposureLogger(private val send: (Exposure) -> Boolean) {  // false: consent is missing
    private val sent = ConcurrentHashMap.newKeySet<Exposure>()

    fun <V : Variant> log(sessionId: String, experiment: Experiment<V>, decision: Decision<V>) {
        if (!decision.enrolled) return                       // default, forced or not taking part
        val exposure = Exposure(experiment.key, decision.variant.key, sessionId)
        if (sent.add(exposure) && !send(exposure)) sent.remove(exposure)
    }
}
```

(`ConcurrentHashMap` comes from `java.util.concurrent`.) The logger sends one event per session. A rotation creates no second event, and after process death a duplicate does no harm, because the analysis uses the *first* exposure of each person. Prefer a duplicate to a loss. `send` returns `false` when the person has not consented to analytics; then nothing is remembered as sent, so a later consent works.

The rule that matters most is that the event is logged **at the same place in both arms, and before the arms do anything different**. Kirana Cart broke it, and the story is worth telling now, because you will meet it again.

In the first version, the one-page checkout logged its exposure when the page was *ready*, after the delivery quote had loaded. The three-screen checkout logged it at the first screen, which needs no quote. It looks harmless. But some people on slow networks gave up while the quote was loading. In control they were counted as "opened, did not order". In treatment they were never counted. The treatment lost exactly its failures, and would have looked wonderful. Section 7 shows how a five-line check caught it.

Test your placement with a question: *could my change influence whether this event is sent?* If yes, it is in the wrong place. "Saw the new banner" fails. "Tapped Checkout" passes.

What belongs in the event: the experiment, the variant, the account or installation id that was used for the draw, the app's version code and the time. Send the *outcome*, the order, from the server if you can. It exists there anyway, and it does not depend on the phone delivering an event.

### See both arms on your own phone

QA must be able to choose an arm, and these people must never be counted. The snapshot has a `forced` map for this. It is filled only in internal builds, for example from a debug screen or a deep link such as `kirana-internal://experiments?one_page_checkout=one_page`. A forced decision has `enrolled = false`, so no exposure is logged. Leave the entry point out of the release build completely, or users will find it and share it.

A debug screen that lists every experiment, the variant, the `reason` and the age of the config answers most questions of the kind "why do I not see it?" in ten seconds.

### Test both arms

The control arm is also code that ships. The run printed in section 3 contained these checks as well; copy them into your unit tests:

- an unknown arm, an old version, no config and no account all give "not enrolled",
- the snapshot keeps its answer when the server's config changes under it,
- a new session after 31 minutes away, none after 29, none in the middle of a checkout,
- three calls give one event, and no consent gives none,
- a forced variant gives none.

For the screens, run the *same* test for each variant, so that no arm can be forgotten:

```kotlin
// Android sample, not compiled for this chapter.
@RunWith(Parameterized::class)
class CheckoutBothArmsTest(private val layout: CheckoutLayout) {
    companion object {
        @JvmStatic @Parameterized.Parameters(name = "{0}")
        fun arms() = CheckoutLayout.entries
    }

    @get:Rule val compose = createComposeRule()

    @Test fun exposureIsLoggedBeforeTheQuoteArrives() {
        val events = mutableListOf<Exposure>()
        compose.setContent {
            CheckoutUnderTest(layout, quote = { awaitCancellation() }, exposures = events::add)
        }
        compose.runOnIdle {
            assertEquals(listOf(layout.key), events.map { it.variant })
        }
    }
}
```

Here `CheckoutUnderTest` is a small helper of yours that builds the route with fakes, and the quote never arrives. This test would have failed for the treatment arm of the first attempt.

Two flags mean four combinations. Test the ones that will be live together, and all flags at their default. Record the variant in your crash reporter as well ([15](15-crash-anr-and-observability.md#crash-reporting--crashlytics)), so that a crash can be traced to an arm.

---

## The same test with Firebase, and the other tools

You rarely need to build all of this yourself. **Firebase A/B Testing** joins two products you may already use: Remote Config delivers the variant, and Google Analytics counts the results. It has no fee, also on the free plan ([pricing](https://firebase.google.com/pricing)). Everything in this section was read in Google's documentation on 27 December 2026.

### Setting it up

In the app, the variant is an ordinary Remote Config parameter with a safe default:

```kotlin
// Firebase sample, not compiled for this chapter.
suspend fun activateForThisSession(config: FirebaseRemoteConfig) {
    config.setDefaultsAsync(mapOf("checkout_layout" to "three_step")).await()
    config.activate().await()            // what the last run fetched becomes valid now
}

fun onCheckoutTapped(config: FirebaseRemoteConfig, analytics: FirebaseAnalytics) {
    analytics.logEvent("checkout_opened", null)       // the activation event, in both arms
    val layout = CheckoutLayout.entries
        .firstOrNull { it.key == config.getString("checkout_layout") }
        ?: CheckoutLayout.ThreeStep
    openCheckout(layout)
}
// After activateForThisSession(), call config.fetch() in the background for next time.
```

In a real app the string is read once per session into your own snapshot, as before. Then the console:

1. Enable Google Analytics for the project. Without it, there is nothing to count.
2. Open **DevOps & Engagement → A/B Testing → Create experiment → Remote Config**.
3. In **Variants**, choose the baseline and at least one variant. Add the parameter `checkout_layout`, with `three_step` for the baseline and `one_page` for the variant. Look at the **weights** now, since they cannot be changed after the start.
4. In **Targeting**, choose the app and a condition such as *Build number ≥ 590*, so that only builds with both arms take part. Remote Config reads conditions from top to bottom, so a condition above yours can keep people out of the experiment.
5. Set the **exposure**: the percentage of matching installations that take part.
6. Set the **activation event** to `checkout_opened`. Only people who sent it are counted. It must happen after the values were activated and before they are used, and it cannot also be a goal.
7. In **Goals**, choose one primary metric, for example your `order_placed` event, and up to five others, such as *Crash-free users* and *Purchase revenue*.
8. Save, and *publish the template*. The experiment does not start before that.

To look at an arm on your own phone, use a condition with your **installation ID**, or your own forced variants.

### What it does for you, and what you must know

| Topic | Firebase's behaviour |
|---|---|
| Who is drawn | The **installation**, by a hash of the experiment's id and the Firebase installation id. Not the account |
| Staying in | Once drawn, an installation keeps its variant while the experiment runs, even if it no longer matches the targeting |
| Exposure | No separate exposure event. Analytics attaches the membership to the user as a property (`firebase_exp_<id>`), and the activation event limits who is counted |
| Limits | 24 running experiments and rollouts together, 300 in total per project |
| Time | At least two weeks are recommended. After **90 days** it stops by itself, and everyone gets the ordinary Remote Config values |
| Results | Refreshed once a day |
| Statistics | **Frequentist**, the kind you learnt above: a z-test for conversions, a t-test with unequal variances for amounts, and the limit 0.05 |
| Raw data | BigQuery export of Analytics, with the membership on each event |

Older articles describe Firebase results as "probability to beat baseline". That was the Bayesian method used until October 2023; experiments started since 23 October 2023 use p-values ([Google](https://support.google.com/analytics/answer/12979939)). One page of today's documentation still mentions the old terms. Trust the [concepts page](https://firebase.google.com/docs/ab-testing/ab-concepts).

Four traps follow from the table.

**The p-value is one-sided.** Firebase asks only, "is the variant *larger*?" while its interval looks at both directions. So the two can disagree. Take 3,600 orders of 6,000 against 3,690 of 6,000. The z score is 1.68. Firebase's kind of p-value is 0.046, "significant". The two-sided one is 0.093, and the 95% interval goes from −0.25 to +3.25 and contains zero. Decide beforehand which one counts. This chapter uses the interval, which is stricter.

**A harmful variant has a large p-value.** If the variant is much *worse*, a one-sided p is close to 1. That looks like "nothing to see". Read the interval of every guardrail.

**It invites you to stop early.** The page is updated each day and names a "leader". The method is made for *one* look. Put the reading day into your calendar, for the reason that [section 7](#do-not-stop-when-it-looks-good) demonstrates.

**The first session.** With "fetch now, use next time", a new installation is not in the experiment on its first run. Google recommends a loading screen with fetch and activate for A/B tests. That is right when the first run *is* the experiment. Use your own short time limit, not the default of one minute. For a checkout, the next session is soon enough.

**Rollouts are a different button.** *Remote Config rollouts* raise a value step by step, compare the enabled group with an equally large control group, and show crashes, revenue and engagement for both. They are the right tool for "is it safe?", and they draw a proper control group, which Play's staged rollout does not. For "is it better?", use an A/B test.

### Other tools, fairly

| Tool | What it is | Worth knowing (December 2026) |
|---|---|---|
| **Firebase A/B Testing** | Free, on top of Remote Config and Analytics | One look, installation as the unit, five extra metrics. A good first tool |
| **[GrowthBook](https://docs.growthbook.io/statistics/overview)** | Open source, hosted or on your own servers; reads metrics from your data warehouse | Bayesian by default, frequentist available, CUPED in both |
| **[Statsig](https://docs.statsig.com/experiments/statistical-methods/introduction)** | Flags, experiments and analytics | Frequentist by default; sequential and Bayesian available; CUPED applied automatically. OpenAI announced in September 2025 that it was buying the company. Since 5 May 2026 **Amplitude** has the brand, the customers and the platform ([announcement](https://amplitude.com/blog/amplitude-and-statsig-partnership)), so ask about the roadmap before you sign |
| **[Amplitude Experiment](https://amplitude.com/docs/feature-experiment/under-the-hood/experiment-sequential-testing)** | Experiments inside a product-analytics tool | Sequential testing, so looking early is allowed |
| **[Optimizely](https://docs.optimizely.com/experimentation-strategy/docs/statistical-significance)** | Commercial; started with websites, also has a product for feature tests in apps | Its Stats Engine is built for looking while the test runs. Its documentation speaks of 90% significance where this chapter uses 95%, so check the setting |
| **[LaunchDarkly](https://launchdarkly.com/docs/home/experimentation)** | Flags first, experiments on top | Frequentist or Bayesian. Experiments are not available in its separate EU instance |

(Google **Optimize**, which you will still find in old tutorials, was shut down on 30 September 2023. It was for websites.)

How to choose: if you use Firebase and run a few tests a year, start there. If your truth lives in a data warehouse, a tool that reads the warehouse avoids a second version of every number. If you want to look daily, choose a sequential method. If you must keep data in your own systems, choose one you can host. For all of them, ask four questions. What is the unit? Does the assignment work offline on Android? Can I export the raw exposures? What happens in the app if the service is down?

**Google Play has two experiments of its own,** and neither needs code. *Store listing experiments* compare icons, screenshots and descriptions with up to two variants, and measure how many people click to install or open ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/12053285)). *Price experiments* compare prices of one-time products ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/13343030)). They test what happens in the store. A screenshot that brings more installs can bring people who leave the next day, and the store result does not show you that.

Whatever tool you use, the next part is yours.

---

## Run it

### Before the real test: A against A

Run the whole machinery once with two *identical* arms: both show three screens. This is the A/A test, for real. You know the answer, "no difference", so everything else that you find is a fault in the machinery. Check that the arms are the same size, that exposures arrive from both, and that the server's orders match.

One A/A test may show p < 0.05 by bad luck; that happens in one of 20. If you can, calculate many on old data: draw the accounts with 500 different salts, compare last month's orders each time, and look at the p-values. About 5% should be below 0.05. If it is 20%, your formula is wrong for your data. The usual reason is [counting sessions as if they were people](#sessions-are-not-independent).

### The ramp

| Step | Share taking part | Length | You look at |
|---|---|---|---|
| 0 | Team only, forced variants | Days | Both arms work on three real phones |
| 1 | 1% | 2 days | Crashes, ANRs, failed payments; are events arriving? |
| 2 | 10% | 2 days | The same, and the sizes of the arms |
| 3 | 100% | 4 whole weeks | Only harm and arm sizes, until the reading day |
| 4 | After the decision | – | The winner for everyone, watched for another week |

The split inside is 50/50 at each step. Only the share that takes part grows. Steps 1 and 2 are for finding disasters, so they need limits for *stopping* and not for winning. With 1% of the traffic you will notice that the page always crashes. You will not notice a small rise in cancellations.

Kirana Cart's four weeks begin with step 3. The few hundred people exposed during steps 1 and 2 are left out of the analysis in both arms. Write such a rule down beforehand.

### The first number to check is the size of the arms

Before you look at orders, look at the people. You asked for 50/50. After the first week of the *first attempt*, which began on 31 August, the counts were:

```text
control 6,210      treatment 5,790      total 12,000
```

51.75% against 48.25%. "Nearly half", said the dashboard, in green. Is it? Test it. If the coin is fair, we expect 6,000 and 6,000. The **chi-square test** adds up how far each count is from the expected one, squared, relative to the size:

```text
(6,210 − 6,000)² ÷ 6,000  =  44,100 ÷ 6,000  =  7.35
(5,790 − 6,000)² ÷ 6,000  =  44,100 ÷ 6,000  =  7.35
                                    chi-square = 14.70
```

For two arms, chance gives more than 3.84 once in 20 times, more than 10.83 once in 1,000, and 14.70 about once in 8,000. The coin was not unlucky. Something removed people from the treatment.

```python
# srm.py
from math import erfc, sqrt


def srm(control, treatment, share=0.5):
    """Chi-square test that `share` of the users should be in control."""
    total = control + treatment
    expect_c, expect_t = total * share, total * (1 - share)
    chi2 = (control - expect_c) ** 2 / expect_c + (treatment - expect_t) ** 2 / expect_t
    return chi2, erfc(sqrt(chi2 / 2))        # this p-value is for two arms only


for name, c, t in [("first attempt, week 1", 6_210, 5_790),
                   ("second attempt, final", 17_480, 17_560)]:
    chi2, p = srm(c, t)
    print(f"{name}: {c} / {t}, chi-square {chi2:.2f}, p {p:.5f}",
          "-> STOP" if p < 0.001 else "-> fine")
```

```text
first attempt, week 1: 6210 / 5790, chi-square 14.70, p 0.00013 -> STOP
second attempt, final: 17480 / 17560, chi-square 0.18, p 0.66911 -> fine
```

This fault is called a **sample ratio mismatch** (**SRM**), and it is the most useful check in the whole field. When you find one, **do not read the result**. The missing people are not a random 420. They are the ones for whom something went wrong. Here they were the people who gave up while the quote was loading: they had tapped "Checkout" and ordered nothing. If 61.7% of all 6,210 would have ordered, that is 3,832 orders. Divided by the 5,790 who were counted, it looks like 66.2%. The dashboard would have announced +6.2 points, for a page that brings 1.7. "Correcting" the numbers with weights does not help, because you do not know who is missing.

Use a strict limit, such as p < 0.001, since you check this often; Microsoft's platform uses 0.0005 and has reported that about 6% of its experiments failed the check ([Microsoft Research](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/)). Check it every day, by app version and by country as well. In Kotlin, for a monitoring job:

```kotlin
/** Above 10.83 a 50/50 split this uneven happens by chance less than once in 1,000. */
fun srmChiSquare(control: Long, treatment: Long): Double {
    val expected = (control + treatment) / 2.0
    return ((control - expected) * (control - expected) +
        (treatment - expected) * (treatment - expected)) / expected
}
```

**Where to look on Android, in this order:**

1. **Is the exposure at the same place in both arms?** After a load, inside a composable that appears late, in only one ViewModel?
2. **Are the assigned counts even, and only the exposed ones uneven?** Then the draw is fine and the fault lies between draw and event. If the assigned counts are uneven, look at the hash, the salt and the ramp.
3. **Does one arm crash or freeze** before the event is stored or sent? The worst experience then vanishes from the data.
4. **Does one arm end the process or leave the app**, for example by opening a UPI app, before the events are written?
5. **Which versions?** Look at the ratio for each version code. A build without one arm shows itself here.
6. **Old configs.** Was the split or the ramp changed while some phones still held the old config?
7. **Two units mixed**, such as installation id before sign-in and account id after.
8. **The join.** Does the query that connects exposures with orders lose rows of one arm? Does a bot or fraud filter remove more people from one arm?
9. **Forced variants** or test accounts counted by mistake.

Imran found his fault at number 1. The fix needed a new version, 5.9, with the event at the tap. The team threw the first week away, chose a new salt, waited until most customers had 5.9, and began again on 28 September. It cost four weeks. The alternative was a page that would have been celebrated for the wrong reason.

### Do not stop when it looks good

It is day 9, the difference is significant, and everyone wants to ship. Why wait?

Because you have looked nine times. Remember run 6 of the ten A/A runs: whoever looks often enough finds something. The value 0.05 is the chance of a false alarm for *one* look. Each further look is another chance to be fooled, and if you stop at the first "significant" day, you keep precisely the moment when luck was on top.

How bad is it? Simulate 4,000 experiments in which the page does *nothing*, with 28 days and 625 people per arm and day:

```python
# peeking.py
import random

random.seed(7)
EXPERIMENTS, DAYS, PER_DAY, P = 4_000, 28, 625, 0.60


def z_after_each_day():
    a = b = 0
    zs = []
    for day in range(1, DAYS + 1):
        a += random.binomialvariate(PER_DAY, P)      # Python 3.12 or newer
        b += random.binomialvariate(PER_DAY, P)      # same P: there is NO effect
        n = day * PER_DAY
        pooled = (a + b) / (2 * n)
        zs.append((b - a) / n / (2 * pooled * (1 - pooled) / n) ** 0.5)
    return zs


runs = [z_after_each_day() for _ in range(EXPERIMENTS)]


def false_alarms(looks, limits):
    hit = sum(any(abs(r[d - 1]) > lim for d, lim in zip(looks, limits)) for r in runs)
    return f"{hit / EXPERIMENTS:.1%}"


print("look once, on day 28       ", false_alarms([28], [1.96]))
print("look every week, stop at p<0.05", false_alarms([7, 14, 21, 28], [1.96] * 4))
print("look every day, stop at p<0.05 ", false_alarms(range(1, 29), [1.96] * 28))
print("weekly, Pocock limits      ", false_alarms([7, 14, 21, 28], [2.361] * 4))
print("weekly, O'Brien-Fleming    ", false_alarms([7, 14, 21, 28], [4.049, 2.863, 2.337, 2.024]))
```

```text
look once, on day 28        4.6%
look every week, stop at p<0.05 12.9%
look every day, stop at p<0.05  28.0%
weekly, Pocock limits       4.9%
weekly, O'Brien-Fleming     4.7%
```

With one look, 4.6% false alarms, close to the promised 5%. With a look every day and "stop when p < 0.05", **28.0%**. More than one page in four that changes nothing would be declared a success or a failure. (The last two lines belong to [sequential testing](#looking-early-without-fooling-yourself).)

![Twenty simulated experiments without an effect. Five of them leave the band of plus or minus 1.96 on some day, and none is outside it on day 28](assets/31-peeking.svg)

Each line is one experiment without any effect. Five of the 20 leave the band on some day, at the red dots, and by day 28 they have all come back. Early on, the lines jump about because few people have been counted.

So the rule for a normal test is: **choose the end before the start, and decide only then.** "Looking" is allowed for the sizes of the arms and for harm. Stopping *because of harm* is allowed at any time. A false alarm there costs you a good idea; ignoring a real one costs your customers.

A related temptation is to *extend* a test that ended at p = 0.07 "until it is significant". That is one more look, with the same problem. If the result is unclear, follow what your page says about unclear results.

---

## Read the result and decide

It is Thursday, 29 October. The last people were exposed on Sunday evening, their 24 hours have passed, and two more days have gone by so that late events could arrive. The team opens the data for the first time.

### From events to a table

There are two sources: exposures from the app, and orders from the server. The query needs the first exposure of each person, and then every order in the 24 hours after it. Times are stored as milliseconds:

```sql
WITH first_exposure AS (
  SELECT account_id,
         MIN(time_ms)            AS exposed_ms,
         MIN(variant)            AS variant,
         COUNT(DISTINCT variant) AS variants_seen
  FROM exposures
  WHERE experiment = 'one_page_checkout'
    AND version_code >= 590                       -- only builds that contain both arms
    AND time_ms >= 1790533800000                  -- Mon 28 Sep 2026, 00:00 in India
    AND time_ms <  1792953000000                  -- Mon 26 Oct 2026, 00:00 in India
  GROUP BY account_id
),
per_account AS (                                  -- one row per person, also without an order
  SELECT f.account_id, f.variant,
         MAX(CASE WHEN o.order_id IS NULL THEN 0 ELSE 1 END) AS ordered,
         COALESCE(SUM(o.rupees), 0)                          AS rupees
  FROM first_exposure f
  LEFT JOIN orders o
    ON  o.account_id = f.account_id
    AND o.time_ms >= f.exposed_ms
    AND o.time_ms <  f.exposed_ms + 86400000      -- 24 hours for everybody
  WHERE f.variants_seen = 1                       -- count the others separately: should be about 0
  GROUP BY f.account_id, f.variant
)
SELECT variant, COUNT(*) AS people, SUM(ordered) AS with_order, AVG(rupees) AS rupees_per_person
FROM per_account
GROUP BY variant
ORDER BY variant
```

Two details make or break it. The `LEFT JOIN` keeps people *without* an order; an inner join would drop them, and both arms would show 100%. And everybody gets exactly the same 24 hours. (The query was tested in SQLite with eight made-up exposures, not on a data warehouse. It uses no special functions, so it should run on most of them.)

### The order of reading

**1. Is the data sound?** 17,480 and 17,560 people. Chi-square 0.18, p = 0.67. The arms have the right sizes. Nobody was recorded with both variants, as it should be with a fixed draw. The ratio is also even within each app version. *Only now* do they look at orders.

**2. The primary metric.**

```python
# result.py
from ab import compare, show, users_per_arm, Z
from math import sqrt

C, T = 17_480, 17_560                       # exposed users
show("PRIMARY  order in 24 h", 10_488, C, 10_835, T)
show("GUARD    cancelled an order", 524, C, 544, T)
show("GUARD    saw a crash", 52, C, 58, T)
show("GUARD    saw an ANR", 26, C, 29, T)

# revenue per exposed user: a mean, so we need the standard deviation
mc, mt, sd = 312.0, 319.0, 345.0
se = sd * sqrt(1 / C + 1 / T)
print(f"GUARD    revenue per user: {mc:.0f} -> {mt:.0f}, change {mt - mc:+.1f} rupees, "
      f"95% CI {mt - mc - 1.96 * se:+.1f} to {mt - mc + 1.96 * se:+.1f}")

# relative lift of the primary metric, with the uncertainty of BOTH rates
pc, pt, *_ = compare(10_488, C, 10_835, T)
ratio = pt / pc
se_ratio = ratio * sqrt((1 - pc) / (pc * C) + (1 - pt) / (pt * T))
print(f"relative lift {ratio - 1:.1%}, 95% CI {ratio - 1.96 * se_ratio - 1:.1%} "
      f"to {ratio + 1.96 * se_ratio - 1:.1%}")

print("\nother ways it could have ended")
show("flat        ", 10_488, C, 10_560, T)
show("inconclusive", 3_600, 6_000, 3_690, 6_000)
show("cancellations hurt", 524, C, 650, T)

print("\nall assigned users, 100,000 per arm")
show("intention to treat", 10_488, 100_000, 10_835, 100_000)
```

```text
PRIMARY  order in 24 h: 60.00% -> 61.70%, change +1.70 pp, 95% CI +0.68 to +2.72, z 3.27, p 0.0011
GUARD    cancelled an order: 3.00% -> 3.10%, change +0.10 pp, 95% CI -0.26 to +0.46, z 0.55, p 0.5852
GUARD    saw a crash: 0.30% -> 0.33%, change +0.03 pp, 95% CI -0.08 to +0.15, z 0.55, p 0.5830
GUARD    saw an ANR: 0.15% -> 0.17%, change +0.02 pp, 95% CI -0.07 to +0.10, z 0.39, p 0.6981
GUARD    revenue per user: 312 -> 319, change +7.0 rupees, 95% CI -0.2 to +14.2
relative lift 2.8%, 95% CI 1.1% to 4.6%

other ways it could have ended
flat        : 60.00% -> 60.14%, change +0.14 pp, 95% CI -0.89 to +1.16, z 0.26, p 0.7939
inconclusive: 60.00% -> 61.50%, change +1.50 pp, 95% CI -0.25 to +3.25, z 1.68, p 0.0925
cancellations hurt: 3.00% -> 3.70%, change +0.70 pp, 95% CI +0.33 to +1.08, z 3.66, p 0.0003

all assigned users, 100,000 per arm
intention to treat: 10.49% -> 10.84%, change +0.35 pp, 95% CI +0.08 to +0.62, z 2.51, p 0.0119
```

60.00% → 61.70%, a change of +1.70 points, with an interval from +0.68 to +2.72. The whole interval is above zero. In relative terms that is +2.8%, from +1.1% to +4.6%.

**3. The guardrails,** each against its limit:

| Guardrail | Control | Treatment | 95% interval of the change | Limit | Holds? |
|---|---:|---:|---|---|---|
| Cancelled an order | 524 (3.00%) | 544 (3.10%) | −0.26 to +0.46 pp | below +0.5 | Yes, narrowly |
| Saw a crash | 52 (0.30%) | 58 (0.33%) | −0.08 to +0.15 pp | below +0.2 | Yes |
| Saw an ANR | 26 (0.15%) | 29 (0.17%) | −0.07 to +0.10 pp | below +0.15 | Yes |
| Time until usable, p90 | 1,089 ms | 1,132 ms | +4 to +83 ms | below +100 | Yes, but it *is* slower |
| Revenue per person | ₹312 | ₹319 | −₹0.2 to +₹14.2 | above −₹6 | Yes |

(How the interval for the p90 is calculated is shown under [speed experiments](#speed-experiments).)

Look at the fourth row. The page is slower, and the interval says so clearly. It stays within what the team accepted in advance. That goes into the report, with a task to improve it. A guardrail that holds is not the same as good news.

**4. Does it make sense?** The team looked at how the result developed:

| Week | Control | Treatment | Change |
|---|---:|---:|---:|
| 1 | 3,630 of 5,990 (60.6%) | 3,732 of 6,010 (62.1%) | +1.5 |
| 2 | 2,693 of 4,480 (60.1%) | 2,793 of 4,520 (61.8%) | +1.7 |
| 3 | 2,236 of 3,750 (59.6%) | 2,306 of 3,750 (61.5%) | +1.9 |
| 4 | 1,929 of 3,260 (59.2%) | 2,004 of 3,280 (61.1%) | +1.9 |

No single week is significant alone; each interval is at least 3.4 points wide. That is expected, since a quarter of the people cannot answer the question that needs all of them. What the table can show is a *pattern*. If the page only worked because it was new, the change would shrink from week to week. This is the **novelty effect**: people try the new thing because it is new. The opposite, a **primacy effect**, is when regular users are slowed down at first and recover. Neither is visible here. (These rows group people by the week of their *first* checkout. To study habit properly, you would follow the same people over several visits.)

### The decision, in writing

```text
DECISION     Ship the one-page checkout to everybody.        29 Oct 2026, Neha and Imran
RESULT       Orders within 24 h: 60.0 % → 61.7 %, +1.7 pp (95 % interval +0.7 to +2.7).
             35,040 people, 28 Sep to 25 Oct. Arm sizes sound (p = 0.67).
GUARDRAILS   All hold. The page takes about 43 ms longer at p90: task CART-812.
             Cancellations are close to the limit: watched for four more weeks.
WE BELIEVE   A real improvement. Its size is probably between 0.7 and 2.7; plan with less than 1.7.
WE DO NOT    know how it performs in a festival week, for people who refused analytics,
KNOW         or on versions before 5.9.
HISTORY      First attempt (31 Aug) thrown away: exposure logged too late in one arm.
NEXT         Winner to 100 % on 2 Nov, except the 5 % holdout, which ends on 11 Dec.
             Old code and flag deleted by 15 Dec.
```

Why "plan with less than 1.7"? Among tests that *win*, those that had luck on their side are over-represented. This is the **winner's curse**. You can watch it happen: give the page a true effect of 1.5 points, run the test many times, and average the lift of the *significant* runs only.

```python
# power.py
import random
from ab import compare

random.seed(9)


def simulate(n, trials=4_000, p=0.60, lift=0.015):
    wins = []
    for _ in range(trials):
        r = compare(random.binomialvariate(n, p), n, random.binomialvariate(n, p + lift), n)
        if r[7] < 0.05 and r[2] > 0:
            wins.append(r[2] * 100)
    return len(wins) / trials, sum(wins) / len(wins)


for n in (3_000, 6_000, 17_500):
    power, average = simulate(n)
    print(f"{n:>6} per arm: found in {power:.0%} of runs, average reported lift {average:.2f} pp (truth 1.50)")
```

```text
  3000 per arm: found in 22% of runs, average reported lift 3.17 pp (truth 1.50)
  6000 per arm: found in 40% of runs, average reported lift 2.38 pp (truth 1.50)
 17500 per arm: found in 82% of runs, average reported lift 1.66 pp (truth 1.50)
```

With enough people, the exaggeration is small, 1.66 for a true 1.50. With 3,000 per arm, only 22% of the tests succeed, and those that do report twice the truth. An experiment that is too small is not "a quick hint". It is mostly silent, and when it speaks, it exaggerates.

### Three other endings

The same page could have ended in other ways. The rule was written for all of them.

![Four intervals. Ship lies above zero. Flat contains zero and stays below 1.5. Inconclusive contains both. Harmful lies below zero](assets/31-outcomes.svg)

**Flat.** 10,488 of 17,480 against 10,560 of 17,560: +0.14 points, from −0.89 to +1.16. The interval contains zero *and* ends below +1.5. This is a real answer: an effect worth having has been ruled out. Keep the old page, delete the new one, and write down what you learnt: the number of screens was not the reason. A flat result from a test with enough people saves you years of maintaining something useless.

**Unclear.** Suppose there had only been 6,000 people per arm: 3,600 against 3,690. +1.5 points, from −0.25 to +3.25. The interval contains zero and also +1.5 and more. You know little more than before. Do not write "no effect". Write "we could not tell". Then decide once: is it worth running a *new*, larger test, or is the time better spent on a bolder idea? This situation can usually be avoided with the calculation in section 4.

**A win with a broken guardrail.** Orders +1.7 points, but 650 cancelled orders instead of 544: 3.0% → 3.7%, an interval from +0.33 to +1.08 against a limit of +0.5. Everyone will argue that 1.7 is more than 0.7. The rule was made for this moment. **Do not ship.** Look for the reason. Perhaps people overlook the delivery time, which used to have its own screen, and notice it only in the confirmation. Show the time next to the Pay button, and test that version. If the team truly believes that the limit was wrong, it may change it, openly and with a reason, for the *next* test.

And one ending without a drawing: **the arms have different sizes.** Then there is no result.

### Cleaning up

The experiment is not over when the decision is made. While both checkouts exist, each change must be made twice and tested twice.

1. Turn the winner up to 100% in the config, and watch it for a week. The kill switch stays for now.
2. In the next version, make the winner the *default in the code*, delete `ThreeStepCheckout`, its tests, its strings and the `when`.
3. Delete the experiment from `Experiments`. A nightly test that fails when `expiresOn` has passed makes sure that somebody does it ([25](25-best-practices-and-design-process.md#team-conventions) shows one).
4. Only when hardly anyone uses versions that still read the flag, remove it from the server. If you remove it too early, those versions fall back to *their* default, the old checkout.
5. Keep the one-page report where the next team finds it. In a year somebody will suggest three screens.

If the new page *loses*, the same steps apply, with the other package deleted. This is harder, because somebody was proud of it. A test that prevented a bad release did its job.

> **A first reading can stop here.** You can state a hypothesis, choose the numbers, calculate the size, assign people, build both arms, check the data, and read a result without fooling yourself. The [checklist](#-before-you-launch-checklist) puts it on one page. Try exercises 1 to 5. The sections that follow are for your second visit.

---

## What is special about apps

A website changes for everybody at the next page load. An app is a copy on somebody's phone. Most differences between web and app experiments follow from this.

### Old versions stay in the field

On the day version 5.9 is released, almost nobody has it. After a week some do; some people will never update. An experiment that exists only in 5.9 can use only people on 5.9. This has three consequences.

**Compare only within versions that contain both arms.** Put the lowest version code into the assignment (`minVersionCode`) *and* into the query. The classic mistake is "treatment = version 5.9, control = everybody else". That compares people who update with people who do not. Updaters have newer phones, more free storage and more interest in your app, and they were different before you changed anything.

**Ship both arms in the same build, first.** Release 5.9 with the experiment switched off. Let the staged rollout finish, or at least reach enough people. Then start the experiment from the server. The two steps answer separate questions: "is this build sound?" and "is this page better?"

**Plan with the people on the new version.** If 40% of your customers have it after two weeks, your weekly numbers are 40% of what the dashboard shows. And the result describes those people. In the end, most customers will be on that version or a later one, so this is usually acceptable. Say it in the report.

### Why Play's staged rollout is not the comparison

Google picks the devices for a rollout at random. So why can you not compare "got the update" with "did not"? Because you cannot see who was *offered* it. You see who *installed* it, which is a choice of person and phone. A fair comparison would use everyone offered against everyone not offered, and Play does not give you that list. So:

- use the staged rollout to catch disasters,
- compare arms *inside* the new version,
- never announce a small gain or loss from "new version against old version".

The same thought applies when you compare crash rates between versions. Early updaters are not typical. A rate that triples is alarming anyway, and one that rises by a tenth may be the audience.

If the thing you want to test is the *build itself*, for example another compiler option, you cannot switch it at run time. Then ship two builds with the same content to random groups if your distribution allows it, or accept a before-and-after comparison with care and call it that.

### Events arrive late, twice, or never

A phone stores events and sends them when it suits the battery and the network. Some arrive days later. Some never do: the app is uninstalled, the storage is cleared, a blocker is active.

- **Losses that hit both arms equally** make the test weaker, and not wrong.
- **Losses that differ between the arms** make it wrong. An arm that crashes, or uses more memory and gets killed, loses its worst events. This is why the size check comes first.
- **Wait before you read.** Look at how long your events usually take. Kirana Cart waits two days after the last 24 hours have ended.
- **Remove duplicates** with an id created on the phone when the event happens.
- **Order events by the server's time where you can.** Phone clocks are wrong. An order that seems to come *before* its exposure is often a clock.

Whatever is worth money should be counted on the server.

### Consent, children and the law

This is general information and not legal advice; ask a lawyer about your case.

An experiment uses personal data in two places: the id used for the draw, and the events used for the result. Treat them separately. The *assignment* can be calculated on the phone without sending anything. The *measurement* sends data.

**India.** The Digital Personal Data Protection Act, 2023 asks for consent that is free, specific, informed, unconditional and unambiguous, given by a clear action, with a notice in plain language, unless one of the law's other permitted uses applies. Withdrawing must be as easy as giving. The Rules were notified in mid-November 2025 with a phased start: most duties of companies begin eighteen months later, in mid-May 2027 ([Government press release](https://pib.gov.in/PressReleasePage.aspx?PRID=2190014), [the Act](https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf)). A test planned today may still be running then, so build for it now.

**Children.** Under the Act, a child is anyone below 18. Section 9 asks for a parent's verifiable consent, and forbids tracking or behavioural monitoring of children and advertising targeted at them, apart from exemptions set out in the Rules. Behavioural analytics of children for an experiment is therefore a question for your lawyer *before* you build. The safe default is to leave known children out. Google Play has rules of its own for apps for children ([18](18-security-and-privacy.md)).

**European Union.** Two rules meet. The GDPR needs a legal ground for processing personal data. The ePrivacy Directive, article 5(3), asks for consent before you store or read information on a person's device, unless it is strictly necessary for the service they asked for. It covers apps, not only cookies ([EDPB guidelines](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-22023-technical-scope-art-53-eprivacy-directive_en)). A proposal to relax it, the "Digital Omnibus", was still being negotiated in December 2026, so the old rule applies.

**What this means for the test:**

- People without consent get a working app, and no analytics event. In the samples above, `send` returns `false` for them.
- Ask for consent *before* the exposure, in the same way in both arms. If your new arm changes how many people agree, the arms contain different kinds of people.
- The result is fair for people who agreed. People who refused may behave differently, so name this limit in the report.
- Say in your privacy notice that you compare versions of the app. Do not record more than the test needs, and delete raw data when the report is written.

### Speed experiments

Does a new image library make the feed faster? Speed can be A/B tested, with three differences.

**Use percentiles.** If 90 openings take 500 ms and 10 take 6 seconds, the average is 1,050 ms, a time that nobody experienced. The **median** (p50) describes the typical opening, and p90 or p95 the bad ones, where people give up. A change often leaves the median alone and moves the p90.

**Calculate by person.** One person on a slow phone contributes 40 openings, all slow. They are not 40 independent facts. The SE formula from section 4 does not work for a percentile, but there is a method that needs no formula, the **bootstrap**. Pretend that your sample is the whole world. Draw a new sample of *persons* from it, with repetition, together with all their openings, and calculate the p90. Do it 1,000 times. The middle 95% of the answers are your interval.

```python
# p90.py
import random
from statistics import mean

random.seed(5)


def measure(users, slower_by):
    """Milliseconds until checkout is usable: a list of openings for each user."""
    data = []
    for _ in range(users):
        phone = random.lognormvariate(6.45, 0.35)          # slow and fast phones
        data.append([phone * random.lognormvariate(0, 0.25) + slower_by
                     for _ in range(random.choice([1, 1, 1, 2, 4]))])
    return data


def p90(users):
    times = sorted(t for user in users for t in user)
    return times[int(0.9 * len(times))]


control, treatment = measure(3_000, 0), measure(3_000, 25)
print(f"mean {mean(t for u in control for t in u):.0f} -> {mean(t for u in treatment for t in u):.0f} ms")
print(f"p90  {p90(control):.0f} -> {p90(treatment):.0f} ms")

diffs = sorted(                                            # draw whole USERS, not single openings
    p90(random.choices(treatment, k=3_000)) - p90(random.choices(control, k=3_000))
    for _ in range(1_000))
print(f"p90 change {p90(treatment) - p90(control):+.0f} ms, 95% CI {diffs[25]:+.0f} to {diffs[974]:+.0f}")
```

```text
mean 689 -> 720 ms
p90  1089 -> 1132 ms
p90 change +43 ms, 95% CI +4 to +83
```

The times are made up by the script. They stand for the 3,000 people per arm for whom Kirana Cart measured the checkout. The script made the treatment 25 ms slower for everyone. The measured change of the p90 is 43 ms, and the interval, +4 to +83, contains the true value. Percentiles are noisy; you need more people than for the median.

**Watch who is missing.** A person who gives up after 8 seconds never produces a "finished loading" time. If the slow arm makes more people leave, its *measured* times can look better. So always measure the share of openings that never finished along with the time.

Benchmarks in the lab ([14](14-performance-and-memory.md#benchmarking)) tell you whether the code is faster. The experiment tells you whether people notice.

### When the server and the app must agree

Suppose the one-page checkout also needs a different price summary from the server. If the app thinks "one page" and the server thinks "three screens", the person sees a broken mixture, and your data has two truths. There must be **one authority**:

- **The server decides** and sends the answer along with the config or the response. The app shows what it is told, and sends the variant back with each request, for example in a header. This is the usual choice when the server takes part. Old cached answers are the weak point, so the answer needs a version.
- **Both calculate**, with the same hash, salt, id and config. This works offline. It needs the shared test vectors from section 3, and it breaks when one of them has a newer config.

The server should treat a variant sent by the app as a claim. It may *record* the claim. It must not give a discount because of it, since anyone can change a header.

---

## Deeper statistics

These parts do not depend on each other. Take the one you need.

### Looking early without fooling yourself

You have seen that daily looks raise the false alarms from 5% to 28%. Sometimes you still want to look: a large win should ship early, and a hopeless test should end. **Sequential testing** makes looking legal by asking for stronger evidence at each look.

**A few planned looks.** With **group sequential** designs you fix the number of looks beforehand. The last two lines of the simulation used four weekly looks:

| Method | Limit for the z score in week 1, 2, 3, 4 | Character |
|---|---|---|
| One look only | –, –, –, 1.96 | The strongest at the end |
| **Pocock** | 2.361 each time | Stops early more easily; harder to win at the end |
| **O'Brien–Fleming** | 4.049, 2.863, 2.337, 2.024 | Stops early only for something dramatic; the end is almost like a normal test |

Both kept the false alarms near 5% (4.9% and 4.7%). O'Brien–Fleming is a good habit for product teams: it costs almost nothing, and it catches the rare huge effect. The general idea is called **alpha spending**: you have 5% to spend on false alarms, and you decide how much each look may use.

**Looking whenever you like.** Other methods give a p-value or an interval that stays correct at *every* moment, called **always valid**. Several commercial tools use one, for example a *mixture sequential probability ratio test* (mSPRT). The price is a wider interval at the same number of people, so it needs longer to find an effect of the size you planned for.

Which one? If a wrong decision is cheap to reverse and you have few people, use one look. If you want a dashboard that everyone watches, buy or build a sequential method, because people *will* look. And note that a test stopped early for a win exaggerates its effect even more than usual.

### CUPED: use what you already knew

Money is noisy mainly because *people* differ. Some spend ₹200 a week and some ₹900, with any checkout. If you know what each person spent *before* the test, you can take that part of the noise away. The method is called **CUPED** (*controlled-experiment using pre-experiment data*).

Eight people, with their weekly spend before and during the test:

| | Control (before → during) | Treatment (before → during) |
|---|---|---|
| | 200 → 260 | 300 → 390 |
| | 400 → 380 | 500 → 520 |
| | 600 → 640 | 700 → 770 |
| | 800 → 800 | 900 → 920 |
| Mean | 500 → 520 | 600 → 650 |

The raw difference is 650 − 520 = ₹130. But look at the "before" means: the coin gave the treatment richer shoppers, by ₹100. Most of those 130 were there already.

How much of a difference *before* turns into a difference *during*? Compare people within the same arm. Take each person's distance from the mean of their arm, before (x) and during (y):

```text
control     x: −300 −100 +100 +300     y: −260 −140 +120 +280     sum of x·y = 188,000   sum of x² = 200,000
treatment   x: −300 −100 +100 +300     y: −260 −130 +120 +270     sum of x·y = 184,000   sum of x² = 200,000

θ (theta) = (188,000 + 184,000) ÷ (200,000 + 200,000) = 0.93
```

₹1 more before goes with ₹0.93 more during. Now correct each person: subtract 0.93 × (their "before" − the overall mean of 550). The first control person had 200, so 260 − 0.93 × (−350) = 586.

```python
# cuped.py
from statistics import mean, variance

# weekly spend in rupees: before the experiment, and during it
control   = [(200, 260), (400, 380), (600, 640), (800, 800)]
treatment = [(300, 390), (500, 520), (700, 770), (900, 920)]

everyone = control + treatment
mx = mean(x for x, _ in everyone)
my = mean(y for _, y in everyone)


# theta: how many rupees of "during" go with one rupee of "before",
# measured inside each arm so that the treatment effect does not leak in
def spread(arm):
    ax, ay = mean(x for x, _ in arm), mean(y for _, y in arm)
    return sum((x - ax) * (y - ay) for x, y in arm), sum((x - ax) ** 2 for x, _ in arm)


(cxy, cxx), (txy, txx) = spread(control), spread(treatment)
theta = (cxy + txy) / (cxx + txx)
print(f"mean before {mx:.0f}, theta {theta:.2f}")


def adjusted(arm):
    return [y - theta * (x - mx) for x, y in arm]


for name, arm in (("control", control), ("treatment", treatment)):
    raw, adj = [y for _, y in arm], adjusted(arm)
    print(f"{name:<10} raw mean {mean(raw):6.1f} variance {variance(raw):8.0f} | "
          f"adjusted {[round(v) for v in adj]} mean {mean(adj):6.1f} variance {variance(adj):6.0f}")
raw_diff = mean(y for _, y in treatment) - mean(y for _, y in control)
adj_diff = mean(adjusted(treatment)) - mean(adjusted(control))
print(f"difference: raw {raw_diff:.0f}, adjusted {adj_diff:.0f}")
```

```text
mean before 550, theta 0.93
control    raw mean  520.0 variance    60000 | adjusted [586, 520, 594, 568] mean  566.5 variance   1100
treatment  raw mean  650.0 variance    57267 | adjusted [622, 566, 630, 594] mean  603.5 variance    847
difference: raw 130, adjusted 37
```

The difference shrinks from 130 to 130 − 0.93 × 100 = **₹37**. The variance within each arm falls from about 60,000 to about 1,000, so a much smaller effect becomes visible. With eight people this proves nothing; it only shows the steps.

In real data the gain is smaller. The variance is multiplied by 1 − ρ², where **ρ** (rho) is the correlation between before and during: 0 means unrelated, 1 means that one predicts the other perfectly. With ρ = 0.7 the factor is 0.51, and you need only half the people. Microsoft reported about 50% less variance for queries per user at Bing, and less than 5% for *revenue* per user, because earlier revenue predicted later revenue badly there ([Deng and others, 2013](https://ai.stanford.edu/~ronnyk/2013-02CUPEDImprovingSensitivityOfControlledExperiments.pdf)). Check your ρ before you promise a shorter test.

The one rule: the "before" value must come from before the exposure. If the treatment can influence it, you subtract part of the effect that you are looking for. New customers have no history; give them the average, and expect no gain from them.

### Sessions are not independent

Section 4 said that variances add up "for independent things". The coin was tossed for persons. If you calculate with *sessions*, the same person appears many times, and their sessions resemble each other. You believe that you have far more information than you have.

Here is an A/A test, repeated 1,000 times. Both arms are identical, and each person has a personal habit and between 1 and 12 sessions:

```python
# cluster.py
import random
from math import sqrt
from statistics import mean

random.seed(11)
USERS, TRIALS = 500, 1_000


def one_arm():
    """(successful sessions, all sessions) for each user. Both arms are identical."""
    users = []
    for _ in range(USERS):
        sessions = random.choice([1, 1, 2, 4, 12])         # few people come very often
        habit = random.betavariate(3, 2)                   # each person has a personal rate
        users.append((random.binomialvariate(sessions, habit), sessions))
    return users


def rate(users):
    return sum(s for s, _ in users) / sum(n for _, n in users)


def var_naive(users):                                      # pretends sessions are independent
    p, n = rate(users), sum(n for _, n in users)
    return p * (1 - p) / n


def var_by_user(users):                                    # the delta method: one residual per user
    p, avg_n = rate(users), mean(n for _, n in users)
    return sum((s - p * n) ** 2 for s, n in users) / (len(users) - 1) / len(users) / avg_n ** 2


wrong = right = 0
for _ in range(TRIALS):
    a, b = one_arm(), one_arm()
    d = rate(b) - rate(a)
    wrong += abs(d) > 1.96 * sqrt(var_naive(a) + var_naive(b))
    right += abs(d) > 1.96 * sqrt(var_by_user(a) + var_by_user(b))
print(f"false alarms, sessions treated as independent: {wrong / TRIALS:.1%}")
print(f"false alarms, computed by user:                {right / TRIALS:.1%}")
```

```text
false alarms, sessions treated as independent: 19.5%
false alarms, computed by user:                5.4%
```

Treating sessions as independent gives **19.5%** false alarms, and the p-values look perfectly normal. So the rule is: **analyse by the unit you randomised.** For conversion per *person* the simple formula works. For a ratio such as crashes per session or taps per view, calculate one value per person and use the **delta method**, as `var_by_user` does, or bootstrap over persons.

This is also why "crash-free *users*" is easier to test than "crash-free *sessions*".

### Many metrics, many variants

Test 20 useless metrics at 5%, and the chance that at least one is "significant" is 1 − 0.95²⁰ = 64%. If somebody tells you after a flat test that "at least time on the help page went up, p = 0.03", you know why.

- **One primary metric** needs no correction. That is the main reason for having only one.
- **Several primary metrics or several variants:** use the **Bonferroni correction**, and divide 0.05 by the number of comparisons. It is simple and a little strict. The **Holm** method is slightly less strict and equally safe. Three new designs against one control means a limit of 0.05 ÷ 3 = 0.0167, and about a third more people *per arm*: 22,184 instead of 16,632 for Kirana Cart. With four arms that is 88,736 people instead of 33,264.
- **A long list of secondary metrics:** control the **false discovery rate**, the share of false ones among those you call significant (the Benjamini–Hochberg method). Many tools do this for you. Treat what you find there as an idea for the next test.
- **Guardrails** all have to hold. Demanding several things at once does not make a false "ship" more likely; it makes it a little harder to ship.

### Segments and Simpson's paradox

"The page did nothing overall, but it worked for women in Pune on Samsung phones!" If you cut the data into 20 pieces, one is significant by chance. Choose two or three segments before the test (new and returning customers, slow and fast phones), and compare the *effects* between them. "Significant here and not there" is not a difference between here and there.

There is a stranger trap. Suppose a team raises the ramp by moving the *split*: 10% treatment on quiet days, then 50% during a busy period in which fewer visitors buy.

| | Control | Treatment |
|---|---:|---:|
| Quiet days, split 90/10 | 5,670 of 9,000 = 63.0% | 650 of 1,000 = **65.0%** |
| Busy days, split 50/50 | 2,500 of 5,000 = 50.0% | 2,600 of 5,000 = **52.0%** |
| **Added up** | 8,170 of 14,000 = **58.4%** | 3,250 of 6,000 = 54.2% |

The treatment is better in both periods and *worse* in the total. Nothing is miscalculated. Most of the treatment's people come from the busy days, when everyone buys less. This is **Simpson's paradox**. It appears when the shares of the arms differ between groups that behave differently.

The protection is a constant split, which is why section 3 used two draws. If it has happened, compare inside each period and combine the *differences*, and never the raw totals.

### Interference: when one person's version touches another

All the calculations assume that my outcome depends on *my* arm only. Statisticians call this **SUTVA** (*stable unit treatment value assumption*). It fails more often in apps than people think:

- **Shared supply.** Kirana Cart has a limited number of delivery slots. If the one page helps people to book the 6 p.m. slot faster, control customers find it taken. Control gets worse *because of* the treatment, and the measured gain is larger than what you will see when everyone has the new page. The team checked that slots were hardly ever full in those weeks.
- **Contact.** In a chat app, a new voice-message button changes the life of the people who *receive* the messages.
- **Money.** Two arms bid in the same auction or use the same coupon budget.

The remedy is to toss the coin for something larger that contains the interference: a whole **city**, a delivery area, a group of friends. This is **cluster randomisation**. For a shared supply you can also switch a whole city between the versions every few hours, in random order, called a **switchback**. Both leave you with few units, 40 cities and not 40,000 people, and need an analysis by city. Get help from an analyst for your first one.

### Everybody assigned, or only the exposed?

Kirana Cart assigned about 100,000 customers to each arm, and about 17,500 of each opened the checkout. Whom do you compare?

**Everybody assigned**, whether they saw anything or not, is called **intention to treat** (ITT). It is always valid, because the coin made the groups equal. Its weakness is noise. In the script of section 8:

```text
all assigned:   10.49% → 10.84%,  +0.35 pp, interval +0.08 to +0.62,  z = 2.5
exposed only:   60.00% → 61.70%,  +1.70 pp, interval +0.68 to +2.72,  z = 3.3
```

It is the same 347 additional orders. Among everybody they are harder to see. (The effect is smaller too, since it is spread over people who never opened the checkout. Both numbers are correct answers, to different questions.)

**Only the exposed**, also called **triggered analysis**, is stronger. It is valid *only if* the exposure happens equally in both arms and does not depend on the variant. The tap on "Checkout" qualifies. Check it with the size test on the exposed people.

Fall back to everybody assigned when the change can influence *who* reaches the point, for example a new home screen that sends more people to the checkout.

What you must never do is to compare the people who *really used* the new thing with control. "Those who completed the new page" are survivors. In the same way, keep people in the arm for which they were drawn, even if a kill switch or an error showed them the other version.

### The Bayesian way of reading

Everything so far is **frequentist**: it asks how often a procedure goes wrong. The **Bayesian** school asks the question that people have in mind: "Given these data, how probable is it that the page is better?" To answer, it needs a starting belief, the **prior**, which the data then change into the **posterior**. If you start with "every rate is equally believable", the posterior for a conversion rate has a known form, the beta distribution, and you can simply draw from it:

```python
# bayes.py
import random

random.seed(3)
N = 200_000
lift = []
for _ in range(N):
    c = random.betavariate(1 + 10_488, 1 + 17_480 - 10_488)
    t = random.betavariate(1 + 10_835, 1 + 17_560 - 10_835)
    lift.append((t - c) * 100)
lift.sort()
print(f"P(one-page is better)      {sum(x > 0 for x in lift) / N:.2%}")
print(f"P(better by 1 pp or more)  {sum(x >= 1 for x in lift) / N:.0%}")
print(f"95% credible interval      {lift[int(.025 * N)]:+.2f} to {lift[int(.975 * N)]:+.2f} pp")
print(f"expected loss if we ship   {sum(-x for x in lift if x < 0) / N:.5f} pp")
```

```text
P(one-page is better)      99.94%
P(better by 1 pp or more)  91%
95% credible interval      +0.68 to +2.73 pp
expected loss if we ship   0.00009 pp
```

"The page is better with a probability of 99.9%, and by at least one point with 91%." These sentences are easy to use in a meeting. The **expected loss** is how much you lose on average if you ship and are wrong; here it is practically nothing.

Be fair to both sides:

- With many people and a neutral prior, the two methods give almost the same range (here +0.68 to +2.73 against +0.68 to +2.72). The choice matters less than the quality of the data.
- The 99.9% depends on the prior. If you believed that most ideas bring nothing, which experience supports, you would start with a prior close to zero, and the probability would be lower. A neutral prior is also an assumption.
- "Bayesian tests may be stopped at any time" is half true. The probability remains a correct summary of data and prior. But the rule "stop when it says 95%" still produces many false winners among useless ideas. GrowthBook's documentation says the same about its own method.

Use what your tool offers, and learn how to read it. Do not switch methods after you have seen the result.

### Bandits

A **multi-armed bandit** does not wait for the end. It sends more people to the arm that seems to be winning. The name comes from slot machines, "one-armed bandits": which one do you feed?

This suits short-lived choices where learning is not the goal, such as which of five headlines to show for a sale that ends on Sunday. You lose fewer people to bad headlines. It does not suit the checkout. The losing arm gets few people, so its result stays vague. The split changes over time, which invites Simpson's paradox. Outcomes that take days arrive too late to steer. And guardrails are hard to judge. If you need to *know* something, run an A/B test. If you only need to *do* something well for a week, consider a bandit.

---

## Ethics and dark patterns

An A/B test measures what people *do*. It cannot tell you whether it was good for them. This matters, because the easiest way to raise a conversion rate is to make refusing harder.

Suppose Kirana Cart tests a page with a pre-ticked box, "Add ₹20 donation". Donations rise enormously, p < 0.0001. The test is flawless, and the change is wrong. People paid for something that they did not choose. An optimiser that sees only the primary metric will find such tricks, sooner or later, without anyone planning it.

**In India this is also a legal matter.** The *Guidelines for Prevention and Regulation of Dark Patterns, 2023* were issued by the Central Consumer Protection Authority on 30 November 2023. They define a **dark pattern** as a design that misleads or tricks people into something they did not intend, and forbid it to every platform that systematically offers goods or services in India, to advertisers and to sellers. The annexure names 13 ([official text](https://www.ccpa.doca.gov.in/files/The%20Guidelines%20for%20Prevention%20and%20Regulation%20of%20Dark%20Patterns,%202023_1732707717.pdf)):

| Pattern | What it looks like in a shopping app |
|---|---|
| False urgency | "Only 2 left!" when there are 200 |
| Basket sneaking | A donation or insurance added without asking |
| Confirm shaming | "No thanks, I don't care about my family's safety" |
| Forced action | You must share your contacts to buy bread |
| Subscription trap | One tap to join, a phone call to leave |
| Interface interference | "No" in pale grey, "Yes" in large green |
| Bait and switch | The offer is "out of stock" at the checkout, and a dearer one appears |
| Drip pricing | A fee that shows up only at the last step |
| Disguised advertisement | A paid product that looks like a search result |
| Nagging | The same request at each start |
| Trick question | "Uncheck to not stop receiving offers" |
| SaaS billing | A free trial that turns into payments quietly |
| Rogue malware | A false warning that makes people pay or install something |

The one-page checkout has to be judged by this list too. Are the delivery fee and the total visible *before* the Pay button? If a shorter page hides a fee that used to have its own screen, higher orders are not a success. That is one reason why the team chose cancellations as a guardrail.

Working rules for a team:

- Ask before each test: **would we be comfortable if a customer saw both versions side by side, with our notes?**
- Do not test deception, hidden prices, or making it harder to cancel, consent or complain. "We only tested it" is not a defence for the people in that arm.
- Never put a possible safety problem into an arm. Money, health, emergency functions and children need a second person who can say no.
- Different *prices* for the same thing, at the same moment, feel unfair when people compare phones, and may raise legal questions. Get advice first.
- Have a guardrail for regret: cancellations, refunds, complaints, uninstalls. Choose at least one with a long delay.
- Stop when harm appears. Give the better version to everyone when the test ends.

---

## Misconceptions

| Belief | What is true |
|---|---|
| "p = 0.03 means a 97% chance that B is better." | It means that chance alone would produce such a difference 3% of the time *if there were no effect*. |
| "Not significant means no effect." | It may mean too few people. Look at which effects the interval still allows. |
| "The two arms' intervals overlap, so there is no difference." | Look at the interval of the *difference*. 60.0% (59.3 to 60.7) and 61.2% (60.5 to 61.9) overlap, and yet the difference is +1.2 with an interval from +0.2 to +2.2. |
| "It became significant on day 5, so we can stop." | With daily looks, 28% of the useless changes become significant at some point. |
| "51.75 to 48.25 is close enough to half." | With 12,000 people it happens about once in 8,000 times. Something is broken. |
| "More data repairs a biased test." | It makes the wrong answer more precise. |
| "The groups must be 50/50." | Any fixed split is valid. An even one needs the fewest people in total. |
| "Random groups are identical." | They are alike *on average*. What remains is chance, and the interval includes it. |
| "A staged rollout is an A/B test." | It has no matching control group. |
| "Whoever has no config is in the control group." | They were never drawn. Do not count them. |
| "Logging the exposure when the flag is read is safest." | It counts people who never reached the change, and hides the effect. |
| "We tested it, so it is good for the users." | You measured one behaviour, for a few weeks. |
| "With enough traffic, everything should be tested." | Not repairs, not duties, and not things you would do anyway. |

---

## 🎤 Senior-level questions

Say your own answer aloud first.

1. **`[Mid]` Orders rose 3% after our release. Why is that not proof?**
   **A.** Everything else that changed at the same time is in that 3%: salaries, weather, campaigns, the mix of people who update first. A random control group in the same weeks receives all of it too, so the difference between the arms contains only the change and chance. Chance can be calculated.

2. **`[Mid]` What is the difference between a feature flag, a staged rollout and an A/B test?**
   **A.** The flag is a mechanism, a switch without a release. A staged rollout limits damage: a growing share gets the version, and I watch for disasters. An A/B test finds out whether the change caused something: random arms, at the same time, with a rule written beforehand. An experiment is usually built on a flag, and I need a kill switch in either case.

3. **`[Senior]` How would you assign users to variants on Android?**
   **A.** I hash the salt of the experiment together with a stable id and take it modulo 10,000. The same id always gets the same arm, without storage and offline, and the server can calculate it too. The salt differs for each experiment, or the same people would be in every treatment. I use one draw for "takes part" and another for the arm, so that a ramp from 10 to 50% adds people and moves nobody. The id is the account if the feature needs sign-in, and the installation if it does not. I test for uniformity, for independence between two salts, and against shared test vectors.

4. **`[Senior]` Where exactly do you log the exposure, and why does it matter?**
   **A.** At the moment when the paths divide, in both arms at the same place, before anything of the variant loads. If I log at assignment, I count people who could not be affected, and the effect is diluted. If I log after the new screen has loaded, people who gave up are missing in one arm only, and the result is biased. I send it once per session and use the first one per person. My test for the placement: could the change influence whether this event is sent?

5. **`[Senior]` How do you determine the sample size?**
   **A.** I need today's rate, the smallest effect worth having, and the two error rates. The arms must be 2.8 standard errors apart: 1.96 for 5% false alarms and 0.84 for 80% power. This gives about 16 × p(1 − p) ÷ d² per arm, with d as an absolute difference. For 60% and 1.5 points that is about 17,000. Then I look at how many *new* people arrive each week, because later weeks bring mostly the same ones, and round up to whole weeks. If the answer is a year, I do not run the test.

6. **`[Senior]` The product manager wants to stop on day 9 because p is 0.03.**
   **A.** That p-value is valid for one look on the planned day. With a look each day, a useless change becomes significant at some point in more than a quarter of the cases. I would show our simulation and not argue. If the team wants to stop early, we plan it: four weekly looks with O'Brien–Fleming limits, or a tool with always-valid intervals. I would stop at once for harm.

7. **`[Senior]` Your arms have 6,210 and 5,790 users. What do you do?**
   **A.** Chi-square is 14.7, about one in 8,000 for a fair split. So this is a sample ratio mismatch, and I do not read the result. I check whether the assigned counts are even. If they are, people were lost between the draw and the event: exposure at different places, a crash or process death in one arm, a version that lacks an arm. If not, I look at the hash, the salt and old configs. After the repair I start again with a new salt. I do not reweight, because the missing people are not random.

8. **`[Senior]` The primary metric won, and one guardrail got worse. Do you ship?**
   **A.** I look at the rule we wrote. A guardrail has a margin, and the question is whether the interval rules out harm beyond it. If the limit is broken, we do not ship; we look for the cause and test a repaired version. If it is slower but clearly inside the margin, we ship and report the cost. If the interval is too wide to say, we do not know yet, and that is not the same as safe.

9. **`[Senior]` How do you avoid flicker, and what about process death?**
   **A.** I read the stored config before the first affected screen and freeze the answers in a snapshot for the session. The layout is known before the first composition. If it is not ready, both arms show the same neutral placeholder, never the control. For process death I keep the layout in `SavedStateHandle`, so that the restored screen matches what the person had typed into. Only the kill switch is read live.

10. **`[Senior]` Our crash rate per session went up in the treatment, p = 0.01. Do you believe it?**
    **A.** Not yet. First, was it calculated by session although we randomised people? Sessions of one person resemble each other, and then the false alarms can be several times higher than 5%. I would recalculate per person or with the delta method. Second, the bottom of the ratio may have moved. Third, I check the sizes of the arms by version. If it is still there, I treat it as real and stop, because with harm I prefer a false alarm.

11. **`[Staff]` We have 5,000 weekly users. How should we experiment?**
    **A.** I calculate what we can see. With 2,500 per arm in a week and a 20% rate, that is 2.8 × √(2 × 0.16 ÷ 2,500), about 3.2 points, or a relative change of 16%. So we test only bold changes, on frequent events near the change, with CUPED where the past predicts the future, and we run few tests for longer. For the rest: usability sessions, repairs without a test, staged rollouts with limits for harm. An underpowered test is worse than none, because the wins it reports are exaggerated.

12. **`[Staff]` Design an experimentation platform for 30 teams and an app with 20 million users.**
    **A.** I start with what must be impossible to get wrong. Assignment is a deterministic hash with a salt per experiment, the same library on Android, iOS and server, with shared test vectors. Configs are versioned, stored on the phone, and never block the start. Experiments are typed in code with an owner and an end date, and an unknown arm switches the whole experiment off. Exposure goes through one function, once per session, with consent checked there. Layers exist for tests that touch the same screen; everything else overlaps, and a small global holdout measures the sum. In analysis, the size check blocks the result page. Metrics have one definition and are calculated per person, with a fixed reading day or sequential intervals. Guardrails such as crashes, ANRs, start-up time and uninstalls are attached to each test automatically. Around it: a page with hypothesis and rule before the start, a review for ethics and privacy, and a nightly test that fails on expired flags. I would buy the statistics and the config delivery if I could, and own the metric definitions.

13. **`[Staff]` The sum of our winning tests is +20%, and the business grew by 5%. Why?**
    **A.** Several reasons can work together. Winners are exaggerated, because lucky ones are over-represented. Some wins are false: if one idea in ten is good, about a fifth of the winners are. Effects overlap, or fade as novelty wears off. Arms took customers or slots from each other. Tests covered only some users or versions. And the market moved. I would measure it with a holdout for half a year, repeat the largest wins, and plan with the lower half of the intervals.

---

## ✅ Before-you-launch checklist

**On paper**
- [ ] 🔴 The hypothesis names a reason, a change, a number and the people.
- [ ] 🔴 There is one primary metric, per person, with the same time window for everyone.
- [ ] 🔴 Guardrails have margins: stability, speed, money, regret.
- [ ] 🔴 The rule says what happens for ship, flat, unclear and broken guardrail.
- [ ] 🔴 People per arm calculated from an *absolute* effect; weeks counted with *new* people; whole weeks; no festival.
- [ ] 🟠 No other test on the same screen, or both are in one layer.
- [ ] 🔴 Nobody is deceived or endangered in either arm. Consent and children are considered.

**In the code**
- [ ] 🔴 The unit fits the feature; a change of account makes a new draw.
- [ ] 🔴 Own salt; separate draws for ramp and arm; the test vectors pass on app and server.
- [ ] 🔴 "Not enrolled" is different from "control", and is never counted.
- [ ] 🔴 The answer is fixed for the session and survives process death; no flicker.
- [ ] 🔴 Exposure at the fork, at the same place in both arms, once, before anything loads.
- [ ] 🔴 Kill switch read live, and tried once.
- [ ] 🟠 Both arms have the same tests. Forced variants exist only in internal builds and are never counted.
- [ ] 🟠 Lowest version code set; the variant is recorded in crash reports.
- [ ] 🟠 Owner and end date; the nightly test for expired flags is on.

**Before you read the result**
- [ ] 🔴 It is the agreed day, and late events have arrived.
- [ ] 🔴 The arm sizes pass the check at p > 0.001, in total and per version.
- [ ] 🔴 Read in this order: sizes, primary metric, guardrails, then curiosity.
- [ ] 🟠 The decision is written down with interval, limits and what you do not know.
- [ ] 🟠 A date for deleting the losing arm.

---

## Exercises

Exercises 1 to 5 need only the first reading.

**1.** A food app changes its search on Monday. In the following week, 22% of the searches lead to an order, up from 20% the week before. Name three explanations other than the new search, and say what you would do instead.

<details>
<summary>Answer</summary>

For example: a holiday or rain; a campaign or a discount; a new restaurant chain in the app; a payment outage in the week before; or the new version was installed first by the keenest customers. "Searches" is also not "people": if the new search makes people search less often before they order, the rate rises for that reason alone.

Instead: draw accounts at random, half with the new search and half with the old, in the same weeks. Count *people who searched at least once* and the share of them who ordered within a fixed time.

</details>

**2.** A sign-up screen converts 20% of the installations that see it. You want to notice a relative rise of 10%. How many installations do you need per arm? The app has 3,000 new installations a week. How long will it take? What is the right unit?

<details>
<summary>Answer</summary>

A relative rise of 10% is 0.02 absolute, from 20% to 22%. n ≈ 16 × 0.20 × 0.80 ÷ 0.02² = 2.56 ÷ 0.0004 = **6,400 per arm**, 12,800 together. At 3,000 a week that is 4.3 weeks, so **five whole weeks**. Here each week brings new faces by definition, so nothing has to be subtracted.

The unit is the installation, because there is no account yet. The config must be available at the first start: shipped in the app, or fetched with a short time limit that is the same for both arms.

If you had used 0.10 as the effect, you would have got 256 people per arm. That is the number for a rise from 20% to 30%.

</details>

**3.** An experiment ends with 2,000 people per arm. Control: 400 converted. Treatment: 440. Calculate the difference, the standard error and the 95% interval by hand. The smallest effect worth having was 2 points. What do you write?

<details>
<summary>Answer</summary>

20.0% and 22.0%, a difference of 2.0 points.

SE = √(0.20 × 0.80/2,000 + 0.22 × 0.78/2,000) = √(0.0000800 + 0.0000858) = √0.0001658 = 0.0129, or 1.29 points.

Interval: 2.0 ± 1.96 × 1.29 = 2.0 ± 2.5, from **−0.5 to +4.5**. It contains 0 and also +2. The result is *unclear*. Write "we could not tell", and not "no effect". Exercise 2 shows that 6,400 per arm would have been needed. With 2,000 the test was too small from the start.

</details>

**4.** The treatment logs its exposure in `LaunchedEffect(Unit)` inside the new screen, after a loading spinner that waits for the recommendations. Control logs it in `onClick`. The split is 50/50, and the counts are 25,300 for control and 24,700 for treatment. Is this a problem? Calculate.

<details>
<summary>Answer</summary>

We expect 25,000 each. Chi-square = 300² ÷ 25,000 + 300² ÷ 25,000 = 3.6 + 3.6 = **7.2**. For two arms p is about 0.007. That is above the strict alarm limit of 0.001 (chi-square 10.83), so an automatic check would stay silent.

It is still a problem, because you can see the mistake in the code. People who leave during the spinner are missing in one arm only. The check finds many faults, not all of them. Log at the tap in both arms, and start again with a new salt.

</details>

**5.** Write the decision. 17,500 people per arm. Primary metric +1.4 points, interval +0.4 to +2.4. Crash guardrail: 0.30% → 0.41%, interval −0.01 to +0.23 points, limit +0.2. Somebody says: "The crash increase isn't significant, let's ship."

<details>
<summary>Answer</summary>

The primary metric wins, since its interval is above 0. The guardrail does **not** hold: its upper end, 0.23, is above the limit of 0.2, so harm greater than the limit is still possible. That the interval contains 0 only means that harm is not *proved*.

Decision: do not ship yet. Look at the crash reports of the treatment arm; a third more people with a crash is worth looking for. Repair, and run again with enough people to bring the interval of the crash rate below the limit. The colleague has mixed up "no proof of harm" and "proof of no harm".

</details>

**6.** Your colleague's code is `val inTreatment = accountId.hashCode() % 100 < rampPercent`. Find at least four faults.

<details>
<summary>Answer</summary>

1. There is no salt. The same people are in the treatment of every experiment.
2. `hashCode()` can be negative, and in Kotlin `-37 % 100` is `-37`, which is below any ramp. Everyone with a negative hash is in the treatment, even at a ramp of 1%. Depending on the ids, that can be about half of all people.
3. One draw is used for ramp and arm. When the ramp grows, people move from control to treatment, and the split changes over time.
4. `String.hashCode()` spreads similar ids badly, and another platform may not have the same function.
5. Everybody else silently counts as control: people without a config, on old versions, in the holdout.
6. With 100 buckets you cannot make steps smaller than 1%.

</details>

**7.** A test of a new home screen shows more openings of the checkout in the treatment: 18,900 against 17,500, with 100,000 assigned to each arm. Of those who opened the checkout, 58% ordered in the treatment and 60% in control. Is the new home screen worse?

<details>
<summary>Answer</summary>

You must not compare the exposed people here. The change itself influences who opens the checkout, so the two groups are different kinds of people. The additional 1,400 are probably less determined.

Compare everybody assigned. Treatment: 0.58 × 18,900 = 10,962 of 100,000, that is 10.96%. Control: 0.60 × 17,500 = 10,500, that is 10.50%. The difference is +0.46 points. SE = √(0.1096 × 0.8904/100,000 + 0.105 × 0.895/100,000) = 0.00139, so the interval goes from about +0.19 to +0.73. The home screen is *better*. The lower rate per opening is a ratio whose bottom has moved.

</details>

**8.** Change `peeking.py` so that both arms get a look every day but may stop only for |z| > 3. What do you expect for the false alarms? Then run it.

<details>
<summary>How to check</summary>

Add `print(false_alarms(range(1, 29), [3.0] * 28))`. A single look at |z| > 3 gives 0.27% false alarms. With 28 looks that resemble each other, expect several times that, but far less than 28 × 0.27% = 7.6%, because neighbouring days share most of their people. With the seed above it printed **2.2%**. A constant high limit is a crude sequential test. It protects you well, and costs power: a real effect must reach 3 standard errors instead of 1.96.

</details>

---

## Precise definitions

| Term | Meaning |
|---|---|
| **A/A test** | An experiment with two identical arms, to test the machinery |
| **A/B test**, randomised controlled experiment | Random groups get different versions at the same time, and an outcome is compared |
| **Absolute / relative lift** | The difference in points / the difference divided by the control's value |
| **Alpha (α)**, significance level | The accepted chance of a false alarm when there is no effect, usually 5% |
| **Arm, variant; control, treatment** | One of the versions; the present one, and the changed one |
| **Assignment / exposure** | The draw / the moment when the person reaches the point where the versions differ |
| **Bucket, salt** | One of 10,000 equal parts of the hash range; the text that makes each draw different |
| **Confidence interval (95%)** | A range calculated so that 95% of such ranges contain the true effect |
| **Confounder** | Something that changes along with your change and also influences the result |
| **CUPED** | Using data from before the test to remove differences between people |
| **Guardrail, margin** | A metric that must not get worse; the most harm you would accept |
| **Holdout** | A group kept from all new things for a time, to measure their sum |
| **Intention to treat (ITT)** | Comparing everybody as assigned, whatever they saw |
| **Interference (violated SUTVA)** | One person's arm influences another person's outcome |
| **Layer** | A shared draw that keeps several experiments apart |
| **Minimum detectable effect (MDE)** | The smallest true effect that the test finds with the chosen power |
| **Non-inferiority** | Showing that harm beyond the margin is ruled out |
| **Novelty / primacy effect** | An effect that shrinks as the new wears off / grows as people get used to it |
| **Null hypothesis** | The assumption that there is no effect |
| **p-value** | The chance of a difference at least this large if there were no effect |
| **Peeking** | Looking repeatedly and stopping when it is significant |
| **Power** | The chance to find a true effect of a given size, usually 80% |
| **Primary metric** | The one number that decides |
| **Randomisation unit** | What the coin is tossed for: account, installation, session |
| **Sample ratio mismatch (SRM)** | Arm sizes that do not fit the intended split; a sign of a fault |
| **Sequential testing** | Methods that keep the false alarms under control with several looks |
| **Simpson's paradox** | A result that turns round when unevenly mixed groups are added up |
| **Standard deviation / standard error** | Typical distance of one person from the mean / of the estimate from the truth |
| **Triggered analysis** | Comparing only exposed people |
| **Type I / type II error** | False alarm / missed effect |
| **Winner's curse** | Significant results exaggerate the true effect on average |

---

## References

**The standard book:** Ron Kohavi, Diane Tang, Ya Xu, *Trustworthy Online Controlled Experiments: A Practical Guide to A/B Testing*, Cambridge University Press, 2020 ([site](https://experimentguide.com/)). If you read one more thing, read this.

**Papers**
- Kohavi, Deng, Longbotham, Xu, [*Seven Rules of Thumb for Web Site Experimenters*](https://www.exp-platform.com/Documents/2014%20experimentersRulesOfThumb.pdf), KDD 2014
- Kohavi, Deng, Vermeer, [*A/B Testing Intuition Busters*](https://doi.org/10.1145/3534678.3539160), KDD 2022: p-values, power, winner's curse and false positive risk
- Fabijan and others, [*Diagnosing Sample Ratio Mismatch in Online Controlled Experiments*](https://doi.org/10.1145/3292500.3330722), KDD 2019, with a short [article](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/)
- Deng, Xu, Kohavi, Walker, [*Improving the Sensitivity of Online Controlled Experiments by Utilizing Pre-Experiment Data*](https://ai.stanford.edu/~ronnyk/2013-02CUPEDImprovingSensitivityOfControlledExperiments.pdf), WSDM 2013: CUPED
- Johari, Koomen, Pekelis, Walsh, [*Peeking at A/B Tests*](https://www.kdd.org/kdd2017/papers/view/peeking-at-ab-tests-why-it-matters-and-what-to-do-about-it), KDD 2017
- Deng, Knoblich, Lu, [*Applying the Delta Method in Metric Analytics*](https://arxiv.org/abs/1803.06336), KDD 2018
- American Statistical Association, [*Statement on Statistical Significance and P-Values*](https://www.amstat.org/asa/files/pdfs/p-valuestatement.pdf), 2016

**Tools**
- Firebase: [create an experiment](https://firebase.google.com/docs/ab-testing/abtest-config) · [how it calculates](https://firebase.google.com/docs/ab-testing/ab-concepts) · [loading strategies](https://firebase.google.com/docs/remote-config/loading) · [Remote Config rollouts](https://firebase.google.com/docs/remote-config/rollouts/about)
- Google Play: [staged rollouts](https://support.google.com/googleplay/android-developer/answer/6346149) · [store listing experiments](https://support.google.com/googleplay/android-developer/answer/12053285) · [price experiments](https://support.google.com/googleplay/android-developer/answer/13343030)

**Law:** the links in [Consent, children and the law](#consent-children-and-the-law) and [Ethics and dark patterns](#ethics-and-dark-patterns).

---

## Where you are now

You can take "let's see whether orders go up" and turn it into a question with an answer. You know what the coin protects you from and what it does not. You can derive how many people you need, give each one a stable place, show them their version without a flicker, and count them at the right moment. You check the size of the groups before you believe anything, you wait for the agreed day, and you read an interval instead of a verdict. And when the page wins, you know how much of the win to believe.

Start small. Run an A/A test in your own app this month. It needs no design and no meeting, and it will probably find a fault in your events.

If you follow the reading route, the last stop is the [cheatsheet and interview bank](26-cheatsheet-and-interview.md), which has two questions on this chapter.

---

**Previous:** [← 30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware](30-graphics-shaders-camera-and-connectivity.md) · **Index:** [README](README.md) · **Start Over:** [00 · Introduction →](00-introduction.md)
