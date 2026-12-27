# 31 · A/B Testing & Experimentation

> You changed the checkout, and orders went up. Did they go up *because* you changed the checkout? An A/B test answers that question, and very little else in software does. This chapter takes one change in one app from the first idea to a written decision, and teaches the statistics on the way, starting from nothing.

You need ordinary Android knowledge: a ViewModel ([07](07-lifecycle-viewmodel-navigation.md)), DataStore ([11](11-data-and-persistence.md#datastore-)), what a staged rollout is ([15](15-crash-anr-and-observability.md#on-call-triage-playbook)) and what Remote Config does ([20](20-firebase-and-play-services.md#remote-config)). You need no statistics. If you can work out a percentage, you can follow every step.

**First reading, in this order:**

1. [One change, from the meeting to the question](#1--one-change-from-the-meeting-to-the-question): why before-and-after misleads, and when not to run a test
2. [Design it on one page](#2--design-it-on-one-page): the hypothesis, the numbers to watch, and one decision rule
3. [Who gets which version](#3--who-gets-which-version): assignment in Kotlin
4. [Statistics from zero](#4--statistics-from-zero): chance, confidence intervals, p-values and how many people you need
5. [Build it on Android](#5--build-it-on-android): config, snapshot, the tap that counts, both arms tested
6. [Firebase A/B Testing, and other tools](#6--firebase-ab-testing-and-other-tools)
7. [Run it](#7--run-it): the checks before you may look at a result
8. [Read the result and decide](#8--read-the-result-and-decide)

**Stop there the first time.** Section 8 names the two parts of section 9 to read before your first real launch. Come back for the rest when that test is running, or before a senior interview:

9. [What is special about apps](#9--what-is-special-about-apps): old versions, lost events, consent, speed experiments
10. [Deeper statistics](#10--deeper-statistics): early stopping, variance reduction, sessions, segments, interference, Bayesian reading
11. [Ethics and dark patterns](#11--ethics-and-dark-patterns)

For looking things up: [Misconceptions](#misconceptions) · [Senior questions](#-senior-level-questions) · [Checklist](#-before-you-launch-checklist) · [Exercises](#exercises) · [Precise definitions](#precise-definitions) · [References](#references)

The app, its people and all its numbers are invented. The Python scripts use only the standard library and were run with Python 3.13; the output shown is what they printed. (Four of them call `random.binomialvariate`, which needs Python 3.12 or newer.) The plain Kotlin was compiled with Kotlin 2.5.0 and run. Samples that need Android or Firebase were not compiled, and say so. Facts about products and laws were checked on 27 and 28 December 2026.

---

## 1 · One change, from the meeting to the question

### The meeting

**Kirana Cart** delivers groceries. To pay, you walk through three screens: address, delivery time, payment. Of the people who open the checkout, about 60 in 100 have placed an order 24 hours later. The other 40 have gone.

Neha, the designer, has put all three steps on **one page**. Imran, who writes the Android app, has built it. In the meeting somebody says: "Release it, and we will see whether orders go up."

Suppose they do that on the first of the month. Before, 60.0% ordered. After, 63.0%. Everyone is pleased. But look at what else happened that week. Salaries arrived on the first, and people fill their kitchens. It rained for four days, so fewer people walked to the shop. A competitor's app was down on Tuesday. And the marketing team had sent a coupon.

The 3 points contain all of that *and* the new checkout, mixed together. Perhaps the page brought 3. Perhaps it cost 2, and the salaries brought 5. The numbers cannot tell you, and collecting more weeks does not repair this, because each week has its own weather. Whatever changes together with your change and also moves the number is called a **confounder**. A before-and-after comparison is full of them.

"Then compare people who *chose* the new page with people who did not." That is worse. Suppose there is a switch in the settings, "try the new checkout". The people who find such switches use the app every day, and they order more often on any page. You would be comparing keen customers with casual ones. This is **selection bias**: the groups differed before you did anything.

### What a coin buys you

Now do something different. When a person arrives, toss a coin. Heads, they get the three screens. Tails, they get the one page. Do this for everyone, in the same weeks.

The rain falls on both groups. Salaries arrive in both. Each group gets its share of keen customers, casual customers, old phones and bad networks, because a coin does not know about any of these. That includes differences you have never thought of, and this is the special power of the method: you do not have to list the confounders to be rid of them.

So if the groups end up different, and you counted both in the same way, only two explanations are left:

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
    C --> X["Taps Checkout:<br/>exposure is logged"]
    T --> X
    X --> O["Ordered within<br/>24 hours? yes / no"]
    O --> A["Compare the arms<br/>on the agreed day"]
```

Three words in that picture will follow you. **Assignment** is the draw. **Exposure** is the moment when a person reaches the place where the versions differ. The **outcome** is what you count afterwards. Most broken experiments are broken at one of these three.

### How it ended

Here is where we are going. Kirana Cart ran the test for five weeks and got this:

| | People who tapped "Checkout" | Ordered within 24 hours | Share |
|---|---:|---:|---:|
| Control, three screens | 20,420 | 12,252 | 60.0% |
| Treatment, one page | 20,520 | 12,661 | 61.7% |

The new page is 1.7 points ahead. Is that the page, or the coin? Would you ship it? What if cancellations went up as well? And are you sure that both columns were counted in the same way? By the end of section 8 you will have answered each of these with a calculation or a check, and written the decision down.

### Four tools that look alike

All four of these change what some users see, and teams mix them up daily.

| Tool | Question it answers | Who gets the change | Ends when |
|---|---|---|---|
| **Feature flag** | Can we turn this on or off without a release? | Whoever the rule says | The code of the losing side is deleted |
| **Staged rollout** | Does this *version* break something badly? | A growing share, 1% → 100% | Everybody has it |
| **Kill switch** | Can we stop the damage now? | Everybody whose phone can be reached | When the code it protects is gone; until then it is rehearsed |
| **A/B test** | Did this change *cause* a better or worse result? | A random share, **with a random control group of a fixed share, in the same period** | The agreed day |

A flag is a mechanism: the A/B test and the kill switch are usually built on one. What makes something an experiment is the random control group and a decision rule that was written first.

A staged rollout on Google Play is not an A/B test, even though Play picks the devices at random. It has a "treatment", the people who *installed* the update, and no matching control. Among the chosen 10%, those who update on the first day are on Wi-Fi, have free storage and use the phone a lot. If you compare them with everybody on the old version, you are comparing quick updaters with slow ones. If crashes triple, that is reason enough to halt and look. It is not proof that the version did it, and a rise in orders of 2% proves nothing at all. [Section 9](#why-plays-staged-rollout-is-not-the-comparison) returns to this.

### When not to run one

An experiment costs weeks, a second code path, and care. Do not run one when:

- **The change is owed.** A security repair, a legal requirement, a price that was displayed wrongly. You would not keep half the users on the broken version even if they ordered more.
- **It is plainly a bug.** The Pay button is hidden on small screens. Repair it, release in stages, watch the numbers.
- **You have too few people.** The calculation comes in section 4, but here is the feeling for it: a checkout used by 200 people a week would need almost four *years* to notice the improvement that Kirana Cart is looking for.
- **No result would change what you do.** If the redesign ships either way, test for *harm* with a rollout, and do not call it an experiment.
- **It would be wrong to do it to people.** Hiding the total price from half the customers is not made acceptable by measuring it. See [section 11](#11--ethics-and-dark-patterns).
- **You cannot isolate the arms.** If one person's version changes another person's experience, as in a chat or a marketplace, a simple coin per person gives a wrong answer. See [interference](#interference-when-one-persons-version-touches-another).

With few users there is still a lot you can do: watch five people use the page, read support messages, repair what is obviously broken, test only bold changes, or measure a step that happens far more often than an order.

One more reason for modesty. Teams at large companies that have run thousands of tests report that most ideas do not work. At Microsoft, about a third of the tested ideas improved the number they were meant to improve; in the well-polished Bing search engine it was 10 to 20% ([Kohavi and others, 2014](https://www.exp-platform.com/Documents/2014%20experimentersRulesOfThumb.pdf)). These were good ideas by capable people. That is why it is worth finding out.

The question is now clear. Before Imran writes any code, the team has to say exactly what they will count.

---

## 2 · Design it on one page

### The hypothesis

"Let's test the new checkout" cannot fail, so it cannot teach you anything either. A **hypothesis** can turn out to be wrong. A useful form has four parts: *because* (what you saw), *if* (what you change), *then* (which number moves), *for whom*.

> **Because** 24% of people leave between the address and the payment screen, and in interviews they say they did not know how many steps were left, **if** we put all three steps on one page, **then** the share of people who order within 24 hours of tapping "Checkout" will rise, **for** signed-in customers on app version 5.9 or newer.

If we see no rise, the interval in section 4 will tell us how much improvement might still be hiding. And even a clear "no" is about *this* page. It would not prove that the number of steps never mattered, because the new page may have removed one problem and added another.

Next to the hypothesis stands one number, the **planned gain**: 1.5 percentage points, from 60.0% to 61.5%. It is the improvement that Neha and Imran would be sorry to miss, and it decides how many people the test needs. Statisticians call the smallest effect that a test is built to find its **minimum detectable effect** (**MDE**). It is not a promise, and it is not the bar for shipping. The bar comes in a moment.

**A percentage point is not a percent.** From 60.0% to 61.5% is a rise of 1.5 **percentage points** (pp), the plain subtraction. This is the **absolute lift**. Relative to where you started it is 1.5 ÷ 60 = 2.5%, the **relative lift**. "Orders up 2.5%" and "conversion up 1.5 points" are the same fact, and a misread one ruins a calculation. Always write which one you mean.

### The primary metric

A **metric** is a number computed from what people did. You need exactly one **primary metric**, the one that decides. If you have five and pick afterwards, you will pick the one that chance favoured. (Companies that combine several goals into one number call it the **overall evaluation criterion**, OEC. The idea is the same: one number, chosen before.)

Kirana Cart chose: *of the people who tapped "Checkout", the share with at least one order accepted within 24 hours of their first tap*. Every word was argued about.

- **"People"**, not visits, because the coin was tossed for people. [Later](#sessions-are-not-independent) you will see how counting visits produces false results.
- **"Who tapped"**, because nobody else could be affected.
- **"At least one order"** makes the outcome yes or no for each person. A number like this, the share of people who did something, is called a **conversion rate**.
- **"Within 24 hours"** gives everyone the same time. Without it, someone who arrived on day 1 has five weeks to order and someone who arrived on the last day has one evening.
- **"Accepted"**, by the *server*. A tap on "Pay" is not an order.

A good primary metric moves within the time you have, is close to what the business really wants, and cannot be improved by a trick. "Taps on Pay" fails the last test: a page that fails and makes people tap three times would win.

### Guardrails, and numbers you only watch

**Guardrail metrics** protect. They are numbers you refuse to damage for the sake of the primary metric. "No significant increase in crashes" is *not* a guardrail: with few people, nothing is significant, and a disaster passes. Decide how much harm you would tolerate, the **limit** (also called the margin), and demand that the data *rule out* anything worse.

Each guardrail needs an exact definition, like the primary metric. Kirana Cart has three that can block the release:

| Guardrail | Exactly | Limit | Why this limit |
|---|---|---|---|
| Regret | Share of people who cancelled such an order within 48 hours of their first tap; source: server | +0.7 pp | It would eat about half of the planned gain |
| Stability | Share of people whose app crashed or froze within 24 hours of the tap; source: an independent, validated record that covers the whole 24 hours, also offline and after the checkout. In treatment, an account without this record counts as harmed | +0.3 pp | Only severe damage can be seen in a test; single new crashes are caught by the rule for stopping |
| Speed | 90th percentile of the time from tap to usable page, over all openings in the first 24 hours of a third of the accounts, chosen by a separate draw | +100 ms | Nobody had complained about differences of this size |

(A frozen app is an **ANR**, "application not responding"; see [15](15-crash-anr-and-observability.md#anrs). The **90th percentile**, or p90, is the time that 90% of openings stay within. An opening that is not usable after 3 seconds counts as endless, so giving up cannot make a page look fast. Each opening has its own record with a start and, if it came so far, an end, separate from the exposure.)

Other numbers are **watched**: revenue per person, uninstalls, support messages. They are reported, and they do not decide. This is a real decision and not laziness. Section 4 shows that revenue is so noisy that this test could not judge it. A guardrail that you cannot measure would block good pages at random. But "hard to measure" is not an excuse. The owner of the shop agreed beforehand to live with this uncertainty about revenue. If the possible harm were *not* acceptable, for example lost payments, the guardrail would have to stay, and the test would need more people or could not ship. **Secondary metrics**, such as the field at which people stop, are also only watched. They help you to understand.

### Ratio metrics can move for the wrong reason

A **ratio metric** divides one total by another: revenue ÷ orders, crashes ÷ sessions, taps ÷ views. If your change moves the *bottom*, the ratio moves although nothing got better or worse.

Here is the real case from this test. The average order value was ₹520 in control and ₹515 in treatment. "The new page makes people buy less!" Now look per *person*:

```text
control    0.600 orders per person × ₹520 = ₹312 per person
treatment  0.617 orders per person × ₹515 = ₹318 per person
```

(To keep the sum simple, nobody here places a second order within the 24 hours.) The page persuaded some people who only wanted milk and bread to finish. Their small orders pull the average order down, and the shop does not lose by it. Prefer metrics **per person**, whose bottom number your change cannot touch. "Crash-free sessions" has the same trap: a version in which people open the app more often has more sessions, and looks more stable.

### Four questions about people

Answer these before anyone writes code, because the answers change the code.

1. **May we use this person's data for this?** Only people who agreed to analytics take part, and the agreement is asked for *before* the draw. Known children are left out. Everybody else gets the old checkout and is not counted. [The law](#consent-children-and-the-law) is in section 9.
2. **Is each version honest?** Both show the full price, with fees, before the Pay button. See [dark patterns](#11--ethics-and-dark-patterns).
3. **Can one person's version disturb another's?** If the one page fills the delivery slots faster, the others find them taken. The team checked that slots were almost never full. See [interference](#interference-when-one-persons-version-touches-another).
4. **Who stops it, and how?** A name, a phone number, and a switch that has been tried.

### The decision rule, before you start

Write down what you will do for each possible result while you still do not know it. Afterwards, everybody has a favourite. The rule uses the **95% confidence interval**, the range of effects that fit the data. Read it as "the plausible range" for now; section 4 explains it, along with SIZE and the *z* under STOP EARLY. This is the page that Kirana Cart signed:

```text
EXPERIMENT   one_page_checkout, run opc-2026-07-06       Imran (code, on call), Neha (decision)
WHO          Signed-in adults who agreed to analytics, app 5.9 or newer. Unit: account, 50 / 50.
COUNTED      From a person's first tap on "Checkout" in this run, logged in both arms before
             anything loads. Whoever first tapped during the ramp is left out, in both arms.
PRIMARY      Share of these people with an order accepted within 24 h of that tap.
GUARDRAILS   Cancelled within 48 h: limit +0.7 pp.   Crash or freeze within 24 h: +0.3 pp,
             also if every treatment account without a full record counts as harmed.
             p90 from tap to usable: +100 ms.
WATCHED      Revenue per person, uninstalls, support messages.
SIZE         20,000 people per arm. If the gain is really +1.5 pp and nothing gets worse, the
             test ends with SHIP in about 84 % of cases, daily stops for harm included. If
             nothing changes at all, in 2 to 3 %. Both assume complete and sound data, and no
             emergency stop.
TIME         Mon 6 Jul to Sun 9 Aug 2026, five whole weeks. Read on Fri 14 Aug, not before.

FIRST        The data must be sound: arm sizes fit 50 / 50 (p ≥ 0.001), nobody in two arms.
             If not, there is no result.
RULE         SHIP if  1. the 95 % interval of the primary metric lies entirely above 0, and
                      2. the 95 % interval of each guardrail lies entirely below its limit.
             In every other case KEEP THE OLD PAGE.

STOP EARLY   Only for harm. At any time: one double charge, or three people with the same new
             crash. In the main phase also once a day, for cancellations and for crashes and
             freezes: z above 3, counting only people whose 48 or 24 hours are over, and only
             when each arm has at least 10 cases. Before that, read every single report.
CLEAN-UP     Losing code and the flag deleted by 15 Oct 2026.
```

There is one rule and it has two answers. Everything else you say about the result, such as "we could not tell" or "it probably does nothing", belongs in the report and does not change the decision.

**Why "above 0" and not "above 1.5"?** Because at the end only *one* checkout is kept, and the new one costs no more to maintain than the old. So any real gain is worth taking, also half a point. The 1.5 tells you which gains the test will probably *notice*. If the new page had a lasting cost, for example a paid map service worth 0.4 points of orders, the bar would be "entirely above 0.4", and the test would need more people. Set the bar by asking what the change costs, and the planned gain by asking what you hope for. Then do not touch either.

**Why these dates?** For a grocery shop in India, festival weeks are different. From mid-August, 2026 has hardly a quiet month: Independence Day sales, Onam and Milad (26 August), Raksha Bandhan (28 August), Janmashtami (4 September), Ganesh Chaturthi (14 September), then Navratri and Dussehra in October and Diwali on 8 November. The five weeks from 6 July lie between Muharram (26 June) and 15 August. Rath Yatra on 16 July and the start of the Sawan pilgrimages at the end of July fall inside; both matter much in some regions, and both arms have them. If you cannot avoid a festival, the comparison is still fair, because both arms celebrate. Only say in the report that the size of the effect may belong to the season.

The page says "account" and "50/50". The next question is how a phone tosses a coin so that the same person always gets the same side.

---

## 3 · Who gets which version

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

For account `acct-3` and the text `opc-2026-07-06:arm` in front of it, the result is 5,439. Buckets 0 to 4,999 are control and 5,000 to 9,999 are treatment, so `acct-3` gets the one page: today, tomorrow, on the tablet, offline, and on the server.

(The file needs the imports `java.nio.ByteBuffer` and `java.security.MessageDigest`. `toULong()` is there because half of all `Long` values are negative, and `%` keeps the sign. Dividing 2⁶⁴ values into 10,000 buckets leaves some buckets one value larger than others. The effect is far too small to measure.)

Do not use `String.hashCode()` for this. It was made for hash tables, and similar ids such as `acct-1` and `acct-2` give neighbouring numbers. A fast hash made for the purpose, such as MurmurHash3, is fine as well, and many tools use one. What matters is that every platform uses the same function on the same bytes.

### Why each experiment needs its own salt

The text in front of the id is called the **salt**. Leave it out, and `acct-3` has the same bucket in *every* experiment. The people in buckets 5,000 to 9,999 then get the treatment of all your tests, always together. If the checkout test and the search test run at the same time, everybody with the new checkout also has the new search, and you can never tell which one worked. Old experiments leave marks too: people annoyed by last month's treatment are all in this month's treatment.

With a salt per experiment, the draws are independent. Imran checked it with a million made-up accounts, together with the code of this section and of section 5:

```text
uniform: smallest cell 9762, largest 10254, chi-square 106.7 (alarm above 148.2)
salts exp-a and exp-b: 249771 of 1,000,000 are in both treatments (expected 250,000)
salt exp-a used twice: 499642 of 1,000,000 are in both treatments
ramp 10% -> 50%: enrolled 100279 -> 500149, people who left or changed arm: 0
arms at 50%: 249698 / 250451, size check 1.13 (alarm above 10.83)
one layer, two experiments: people in both 0
test vectors for opc-2026-07-06:arm: acct-1 9792, acct-2 150, acct-3 5439, नेहा 7818
config, session, gate, consent, account and forced-variant checks passed
```

Read it line by line, because these are the tests you should run on your own code.

- **Uniform.** A million people in 100 cells should give about 10,000 per cell, and the cells range from 9,762 to 10,254. The *chi-square* sums up how uneven the cells are. You will calculate one by hand in section 7. For 100 cells, chance alone goes above 148.2 only once in 1,000 tries; 106.7 is unremarkable.
- **Two salts**, `exp-a` and `exp-b`. Of a million, 249,771 are in the treatment of both. If the draws are independent, it should be half of a half, 250,000.
- **Same salt.** 499,642: *everybody* in one treatment is in the other. This is the bug.
- **Ramp and layer** are the subject of the next parts. The *size check* is a chi-square for two groups; section 7 uses it on real data.
- **Test vectors** are fixed examples. The server team computed the same four numbers with Python, including the name written in Devanagari, which catches a platform that does not use UTF-8. Put them in a unit test on both sides. For the same reason, write down the rules: text in UTF-8, a colon between the parts, the first 8 bytes read with the highest byte first.

<details>
<summary>The core of the check, to try yourself</summary>

It uses `bucket`, `assign` and the model that follow below.

```kotlin
fun main() {
    val ids = List(1_000_000) { "acct-$it" }
    fun config(ramp: Int) = ExperimentConfig(
        key = "one_page_checkout", runId = "opc-2026-07-06",
        layer = "checkout-layer", layerSlots = 0..9_999, ramp = ramp,
        weights = listOf("three_step" to 5_000, "one_page" to 5_000), minVersionCode = 590,
    )
    fun ask(id: String, ramp: Int) =
        assign(Experiments.Checkout, ConfigSet(1, listOf(config(ramp))),
            Subject(id, mayTakePart = true, consentRevision = 1), 590)

    // uniform: 100 cells, about 10,000 people in each
    val cells = IntArray(100)
    ids.forEach { cells[bucket("opc-2026-07-06:arm", it) / 100]++ }
    println("chi-square %.1f, alarm above 148.2".format(
        cells.sumOf { (it - 10_000.0) * (it - 10_000.0) / 10_000.0 }))

    // independent: a quarter of all people should be in both treatments
    println(ids.count { bucket("exp-a", it) >= 5_000 && bucket("exp-b", it) >= 5_000 })

    // monotonic: whoever took part at 10% has the same answer at 50%
    println("moved: " + ids.count { id ->
        val before = ask(id, ramp = 1_000)
        before.enrolled && before != ask(id, ramp = 5_000)
    })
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
ramp 10 %:   takes part if bucket("run:ramp", id) < 1,000     about 10 % of the people
ramp 50 %:   takes part if bucket("run:ramp", id) < 5,000     the same people, and more
always:      treatment  if bucket("run:arm",  id) ≥ 5,000     half of whoever takes part
```

Since `< 5,000` includes everything that is `< 1,000`, the group only grows. This is called a **monotonic** ramp. In the run above, 100,279 people took part at 10% and 500,149 at 50%, and the number who left or changed arm is 0.

If you want to change the split between the arms, or repair a serious bug in the assignment, use a **new salt** and start again. Everybody is drawn afresh, and the old data is not mixed with the new. Kirana Cart therefore gives each attempt a name, the **run id** `opc-2026-07-06`, and uses this name as the salt.

### Several experiments at once

Usually you can let experiments overlap. With independent salts, about half of each arm of test 1 is in each arm of test 2, so test 2 shifts both sides alike and the comparison survives. The exception is when two changes strengthen or spoil each other. If you suspect it, compare the effect of test 1 inside each arm of test 2. Large companies run hundreds of tests on the same people like this.

Sometimes two changes do not fit together: one test turns the checkout into one page, another adds a progress bar to the three screens. For these, put both into a **layer**. A layer is one more draw, with its own salt, shared by a group of experiments, and each experiment owns a range of its buckets:

```text
bucket("checkout-layer", id)    0 … 4,999      → one_page_checkout
                                5,000 … 9,999  → checkout_progress_bar
```

Nobody can be in both. This is **mutual exclusion**. The price is traffic: each test gets half of the people, and may need more than twice the time, if new faces become fewer each week. So use a layer only where two tests touch the same screen.

A **holdout** is a group, say 5% of all people, who receive *none* of the new things for half a year: one more draw, such as `bucket("holdout-2026-h2", id) < 500`. It answers a different question: "What did all our experiments together bring?" That is often less than the sum of the single wins. The price is that 5% of your customers wait, and that *all* the old code must stay in the app until the holdout ends. So end it on a fixed date. Kirana Cart has none. Never keep security repairs from a holdout group.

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
        expiresOn = "2026-10-15",
    )
}

/** What the SERVER decides: can change without a release. */
data class ExperimentConfig(
    val key: String,
    val runId: String,                                       // names this run, and is its salt
    val layer: String,
    val layerSlots: IntRange,                                // which part of the layer it owns
    val ramp: Int,                                           // 0..10,000: share of its slots taking part
    val weights: List<Pair<String, Int>>,                    // arm key to share; adds up to 10,000
    val minVersionCode: Long,
)

/** A run that is over. From now on, everybody gets this arm. Versions below `minVersionCode` may not have it. */
data class Finished(val key: String, val runId: String, val arm: String, val minVersionCode: Long)

/** One complete download. A higher revision is newer. */
data class ConfigSet(
    val revision: Long,
    val experiments: List<ExperimentConfig> = emptyList(),   // the live runs
    val finished: List<Finished> = emptyList(),              // the ended ones, newest last
) {
    fun live(key: String) = experiments.firstOrNull { it.key == key }

    /** The endings that this build can show, oldest first. */
    fun endings(experiment: Experiment<*>) =
        finished.filter { end -> end.key == experiment.key && experiment.variants.any { it.key == end.arm } }
}

/**
 * Who is asking. `consentRevision` goes up whenever this account gives or withdraws consent,
 * so two equal subjects mean: the same person, under the same permission.
 */
data class Subject(val accountId: String, val mayTakePart: Boolean, val consentRevision: Long)
```

And the assignment. Each reason for *not* taking part has a name, because you will want to count them:

```kotlin
data class Decision<V : Variant>(val variant: V, val enrolled: Boolean, val reason: String)

/** Looks at the WHOLE config. One fault, and nobody on this build takes part. */
fun isUsable(experiment: Experiment<*>, config: ExperimentConfig): Boolean {
    val known = experiment.variants.map { it.key }
    val arms = config.weights.map { it.first }
    return config.key == experiment.key &&
        config.runId.isNotBlank() &&
        arms.toSet() == known.toSet() && arms.size == known.size &&       // no unknown, missing or double arm
        config.weights.all { it.second in 0..10_000 } &&
        config.weights.sumOf { it.second } == 10_000 &&
        config.ramp in 0..10_000 &&
        config.layerSlots.first in 0..9_999 && config.layerSlots.last in config.layerSlots.first..9_999
}

fun <V : Variant> assign(
    experiment: Experiment<V>,
    configs: ConfigSet,
    subject: Subject?,
    versionCode: Long,
): Decision<V> {
    val byKey = experiment.variants.associateBy { it.key }
    val winner = configs.endings(experiment).lastOrNull()?.arm                   // of the last run, if there was one
    val usual = byKey[winner] ?: experiment.control
    fun out(reason: String) = Decision(usual, enrolled = false, reason)

    val config = configs.live(experiment.key) ?: return out("no_live_run")
    if (versionCode < config.minVersionCode) return out("old_version")
    if (!isUsable(experiment, config)) return out("bad_config")
    if (subject == null) return out("signed_out")
    if (!subject.mayTakePart) return out("may_not_take_part")

    val id = subject.accountId
    if (bucket(config.layer, id) !in config.layerSlots) return out("other_experiment")
    if (bucket("${config.runId}:ramp", id) >= config.ramp) return out("not_ramped")

    val draw = bucket("${config.runId}:arm", id)             // a separate draw from the ramp
    var end = 0
    for ((key, weight) in config.weights) {
        end += weight
        if (draw < end) return Decision(byKey.getValue(key), enrolled = true, "assigned")
    }
    error("weights add up to 10,000, so this line is never reached")
}
```

Two details deserve a second look.

**Not taking part is not the same as control.** Both show three screens. But a person in the control arm was *drawn*, and is counted. A person without a config, on an old version or without consent was not drawn, and must not be counted. That is why the function returns `enrolled` as well as the variant. If you count the undrawn as control, control fills up with people on old versions and bad networks.

**A config with one fault must be refused completely.** Suppose the server adds an arm `two_page` that version 5.9 has never heard of. If the app only rejected people drawn for `two_page` and kept the others, one arm would lose exactly the people on 5.9. The sides would be different kinds of people. So `isUsable` looks at the whole config first, and one unknown arm means that nobody on this build takes part.

A run ends with a `Finished` record. From then on, its arm is what everybody sees, enrolled or not, and also the people who do not take part in a later run with the same key. Section 8 uses it.

Now everyone has a side. The next question is how many people have to pass through before the difference between the sides means anything.

---

## 4 · Statistics from zero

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

So the question about the real result is never "is there a difference?" There almost always is. The question is: *is the difference larger than what chance alone usually produces?* For that we need a measure of "usually".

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

If you ran the A/A test thousands of times and drew how often each difference occurs, you would get a hill around zero: many small differences, few large ones. For averages of many independent people, this hill has very nearly the same shape, the **normal distribution** or bell curve, almost whatever single people do. (The theorem behind it is the **central limit theorem**.) For this shape, the shares are known:

- about 68% of the results lie within 1 standard error of the truth,
- **95% within 1.96 standard errors**,
- 99.7% within 3.

This holds when each arm has at least some dozens of people with a yes and some dozens with a no. For very uneven numbers, such as revenue with a few huge orders, you need far more, often thousands.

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
| "The effect is large", or important. | With ten million people, a useless 0.1 point is significant. Look at the interval. |
| "If we repeat it, it will be significant again." | At p = 0.03, a repeat with the same size may easily miss. |

And p = 0.4 does not mean "no effect". It means "chance could easily do this", which is also what you get from a real effect and too few people.

How likely is it, then, that a significant winner is real? That depends on how often your ideas work. Suppose 1 in 10 of your ideas is truly good. Of 1,000 ideas, 100 are good, and a test with 80% power (explained next) finds 80 of them. Of the 900 useless ones, 2.5% win by luck, which is 22 or 23. So of about 102 "winners", 22% are false. With 1 good idea in 3 it is 6%. This share is the **false positive risk**. It is why a surprising result deserves a second test, and why people who run many tests know **Twyman's law**: a figure that looks interesting or different is usually wrong.

### The two ways to be wrong

| | The page truly does nothing | The page truly helps |
|---|---|---|
| **You say "it works"** | **False positive** (type I error). You control it with α. At 5%, chance crosses the limit in 2.5% of the tests upwards, a false win, and in 2.5% downwards | Correct |
| **You say "not proven"** | Correct | **False negative** (type II error). You control it with the number of people |

**Power** is the chance to find an effect that is really there, if it has a given size. The usual target is 80%, so one real improvement in five is missed. Choose 90% when missing it would be expensive.

The figure shows both errors at once. The left curve is the world without an effect. The right curve is the world where the page truly brings 1.5 points. The dashed line is where you start to say "significant".

![Two bell curves, one around zero and one around plus 1.5 points. The decision line at plus 0.96 leaves 2.5% of the first curve on its right and 87% of the second](assets/31-power.svg)

It is drawn for the 20,000 people per arm that the team will choose below. The red area is the false alarms, 2.5% on each side. The blue area is the power, here 87%. If you move the line to the right, you get fewer false alarms and less power. The only way to improve both is to make the curves *narrower*, and only more people (or less noise) can do that.

### How many people: derive it once

Look at the figure and ask how far apart the curves must be. Say the true effect is *d*.

- From the middle of the left curve to the line it is 1.96 SE, so that chance crosses it only 2.5% of the time on this side.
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

The script below uses the rate of 61.5% for the second arm and gives 16,632. Both are approximations, and the difference is not important. What *d* does is:

| Smallest effect you want to notice | People per arm |
|---:|---:|
| 3.0 points | 4,267 |
| **1.5 points** | **17,067** |
| 0.75 points | 68,267 |
| 0.5 points | 153,600 |

Half the effect costs four times the people. If somebody asks you to "also detect half a point", this table is the answer.

You can use the formula backwards. A smaller app with 800 people per arm in eight weeks can notice 2.8 × √(2 × 0.24 ÷ 800) ≈ 6.9 points. If no change of yours will ever bring 7 points, do not run the test.

Careful: *d* here is absolute. If a colleague says "a 2.5% lift on 60%", convert it to 0.015 first. Entering 0.025 would give 6,144 people, far too few, and you would not notice the mistake.

### The same thing in Python

Save this as `ab.py`. Three later scripts import it.

```python
# ab.py
from math import sqrt
from statistics import NormalDist

Z = NormalDist()                      # the standard bell curve


def compare(yes_c, people_c, yes_t, people_t):
    """Difference between two proportions. For counts too small, it refuses."""
    if min(yes_c, people_c - yes_c, yes_t, people_t - yes_t) < 10:
        raise ValueError("fewer than 10 yes or no in an arm: use an exact method")
    pc, pt = yes_c / people_c, yes_t / people_t
    diff = pt - pc
    se = sqrt(pc * (1 - pc) / people_c + pt * (1 - pt) / people_t)
    pooled = (yes_c + yes_t) / (people_c + people_t)
    se0 = sqrt(pooled * (1 - pooled) * (1 / people_c + 1 / people_t))
    z = diff / se0
    p = 2 * (1 - Z.cdf(abs(z)))
    low, high = diff - 1.96 * se, diff + 1.96 * se
    return pc, pt, diff, se, low, high, z, p


def people_per_arm(p, change, alpha=0.05, power=0.80):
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
    print("people per arm for 60.0% -> 61.5%:", round(people_per_arm(0.60, 0.015)))
    show("pilot, 1,000 per arm", 600, 1_000, 630, 1_000)
    show("final result", 12_252, 20_420, 12_661, 20_520)
```

```text
people per arm for 60.0% -> 61.5%: 16632
pilot, 1,000 per arm: 60.00% -> 63.00%, change +3.00 pp, 95% CI -1.26 to +7.26, z 1.38, p 0.1680
final result: 60.00% -> 61.70%, change +1.70 pp, 95% CI +0.76 to +2.65, z 3.53, p 0.0004
```

The first two results you know. (`compare` uses the *common* rate of both arms for the p-value, since that calculation assumes they are equal, and the two separate rates for the interval. It hardly matters.) The third is the result of the five weeks. Do it by hand once: the SE is √(0.24/20,420 + 0.236/20,520) = 0.0048, or 0.48 points, and 1.70 ± 1.96 × 0.48 gives +0.76 to +2.64 (+2.65 without rounding on the way). The interval lies above zero. If the page did nothing, a difference like this would appear about once in 2,400 experiments.

The bell curve is an approximation, and it fails when there is almost nothing to count. With 0 crashes against 4, the formula gives nonsense. That is why `compare` refuses fewer than 10 cases. For such counts use an exact method such as Fisher's test, which any statistics package has, and do not call a feature safe because "0 of 200 crashed".

### Averages of money and time

Not every metric is yes or no. Revenue per person is an average, a **mean**, of numbers like 0, 0, 480, 0, 1,250. Everything stays the same, except that you no longer have the shortcut p(1 − p). You compute the variance from the data.

At Kirana Cart, revenue per person who tapped "Checkout" averages ₹312 with a standard deviation of ₹345. The deviation is larger than the average, because 40% of the people spend nothing and a few spend a lot. The standard error of the difference is

```text
SE = 345 × √(1/20,420 + 1/20,520) = ₹3.41       interval: 6 ± 1.96 × 3.41 = −0.7 to +12.7
```

The same people, the same weeks, orders clearly up, and revenue is "not significant". That is normal. Money is noisy. To notice ₹10 you would need 16 × 345² ÷ 10² = 19,044 people per arm. This is one reason why the primary metric is orders, and revenue is only watched.

A few enormous orders can dominate a mean. The usual remedy is to cap each person's value at a limit fixed beforehand, for example the 99th percentile of last month. Say so in the report: you are then measuring capped revenue. Do not test the *median* of revenue here; it may be the same in both arms while real money moves.

### Checking a guardrail

For the primary metric you ask, "Is the interval above zero?" For a guardrail you ask something else: "Does the interval stay below the harm I would accept?"

3.0% cancelled an order in control and 3.1% in treatment. The interval for the difference is −0.24 to +0.43 points. It contains 0, so there is no proof of harm. That alone would not be enough. But its upper end, 0.43, is below the limit of 0.7, so harm of 0.7 points or more does not fit the data. The guardrail holds. Statisticians call this a **non-inferiority** test.

Now imagine the same shares after three days with 1,000 people per arm. The interval would be about −1.4 to +1.6. Still "no significant harm", and yet one and a half points more cancellations are possible. The guardrail does *not* hold; you simply do not know yet. **No proof of harm is not proof of no harm.**

### Guardrails need people too

This has a consequence that many plans overlook. A guardrail holds only if its interval is *narrow* enough to fit under the limit. With too few people, a perfectly harmless page fails. So each guardrail has its own sample size. The derivation is the one from above, with the distance from the harm you expect to the limit in place of *d*:

```text
n ≈ 15.7 × V ÷ (limit − expected harm)²          for an 80% chance to hold

cancelled, limit 0.7 pp, no harm expected    15.7 × 0.03 × 0.97 ÷ 0.007²  ≈   9,300 per arm
revenue, limit ₹6, no harm expected          15.7 × 345² ÷ 6²             ≈  51,900 per arm
```

The first is comfortable. The second is more than twice what the team can get per arm. This is why revenue is watched and does not block.

One more step. To ship, *everything* has to go right at once: the primary metric must win **and** each guardrail must hold. Each has its own chance to fail by bad luck, and the failures add up. So calculate the chance for all of it together. The best way is to let the computer run the planned test thousands of times, day by day, and apply the page.

The script does not invent 20,000 single customers. It draws *counts*, in three steps:

1. Of the people, 0.45% see a crash or freeze. Of these, 30% still order.
2. The others order a little more often than 60%, so that the total is 60%: (0.60 − 0.0045 × 0.30) ÷ (1 − 0.0045) = 60.14%.
3. Only buyers can cancel. 3% of all people are 3 ÷ 60 = 5% of the buyers.

So the three numbers hang together, as in real life. The change of the p90 is drawn separately, with a standard error of 13 ms taken from last month. (`Z.cdf(x)` in the script is the share of the bell curve to the left of x. For a guardrail to hold, the measured harm must be below limit − 1.96 × SE; `passes` asks how often that happens.) These are assumptions. Put in your own numbers and look whether the decision changes.

```python
# plan.py
import random
from math import sqrt
from ab import Z

random.seed(12)
P90_SE = 13                                   # ms, from last month's measurements
DAILY = [838] * 7 + [629] * 7 + [525] * 7 + [454] * 7 + [411] * 7     # adds up to 19,999


def passes(limit, true_harm, se):
    """Chance that the upper end of the 95% interval stays below the limit."""
    return Z.cdf((limit - true_harm) / se - 1.96)


for n in (17_067, 20_000):
    yes_no = lambda p: sqrt(2 * p * (1 - p) / n)
    print(f"{n:,} per arm, nothing got worse:  "
          f"primary finds +1.5 {1 - Z.cdf(1.96 - 0.015 / sqrt((0.24 + 0.236775) / n)):.0%} | "
          f"cancelled {passes(0.007, 0, yes_no(0.03)):.0%} | "
          f"crash or ANR {passes(0.003, 0, yes_no(0.0045)):.0%} | "
          f"p90 {passes(100, 0, P90_SE):.0%} | "
          f"revenue, if it had to stay above -6 rupees {passes(6, 0, 345 * sqrt(2 / n)):.0%}")


def new_people(n, order, cancel):
    """How many of n people order, cancel, and see a crash or ANR."""
    b = random.binomialvariate
    crash = b(n, 0.0045)
    orders = b(crash, 0.30) + b(n - crash, (order - 0.0045 * 0.30) / (1 - 0.0045))
    return orders, b(orders, cancel / order), crash


def interval(a, b, n):
    pa, pb = a / n, b / n
    half = 1.96 * sqrt((pa * (1 - pa) + pb * (1 - pb)) / n)
    return pb - pa - half, pb - pa + half


def alarm(a, b, n):
    """Daily check for harm: at least 10 cases in each arm, and z above 3."""
    p = (a + b) / (2 * n)
    return min(a, b) >= 10 and (b - a) / n > 3 * sqrt(2 * p * (1 - p) / n)


def ships(blocks, order, cancel, slower, trials=20_000):
    """How often the four final checks pass, and how often they pass with no daily stop before."""
    final = daily = 0
    for _ in range(trials):
        c, t, n, stopped = [0, 0, 0], [0, 0, 0], 0, False
        for people in blocks:
            n += people
            c = [x + y for x, y in zip(c, new_people(people, 0.60, 0.03))]
            t = [x + y for x, y in zip(t, new_people(people, order, cancel))]
            if len(blocks) > 1:
                stopped = stopped or alarm(c[1], t[1], n) or alarm(c[2], t[2], n)
        passed = (interval(c[0], t[0], n)[0] > 0
                  and interval(c[1], t[1], n)[1] < 0.007
                  and interval(c[2], t[2], n)[1] < 0.003
                  and random.gauss(slower, P90_SE) + 1.96 * P90_SE < 100)
        final += passed
        daily += passed and not stopped
    return final / trials, daily / trials


print("\nhow often the test ends with SHIP          four final checks       with daily stop")
print(f"{'people per arm':<43}{'17,067':>8}{'20,000':>9}{'20,000':>22}")
for name, order, cancel, slower in (
        ("no difference anywhere", 0.600, 0.0300, 0),
        ("orders +1.5, nothing worse", 0.615, 0.0300, 0),
        ("orders +1.5, cancelled +0.1, p90 +25 ms", 0.615, 0.0310, 25),
        ("orders +1.5, cancelled +0.7 (at the limit)", 0.615, 0.0370, 0)):
    small, _ = ships([17_067], order, cancel, slower)
    final, daily = ships(DAILY, order, cancel, slower)       # both answers from the SAME simulated tests
    print(f"{name:<43}{small:>8.1%}{final:>9.1%}{daily:>22.1%}")
```

```text
17,067 per arm, nothing got worse:  primary finds +1.5 81% | cancelled 97% | crash or ANR 99% | p90 100% | revenue, if it had to stay above -6 rupees 36%
20,000 per arm, nothing got worse:  primary finds +1.5 87% | cancelled 98% | crash or ANR 99% | p90 100% | revenue, if it had to stay above -6 rupees 41%

how often the test ends with SHIP          four final checks       with daily stop
people per arm                               17,067   20,000                20,000
no difference anywhere                         2.2%     2.4%                  2.4%
orders +1.5, nothing worse                    77.0%    84.7%                 83.6%
orders +1.5, cancelled +0.1, p90 +25 ms       71.4%    80.1%                 78.9%
orders +1.5, cancelled +0.7 (at the limit)     1.9%     2.1%                  2.0%
```

Read the four rows as four worlds, and the last column as the test that is really run: it counts a "ship" only if no daily check for harm has stopped the test and all four final checks pass.

All percentages assume complete reports, sound data and no emergency stop.

- **Nothing differs.** The test ends with "ship" in 2 to 3% of the cases. That is the false alarm that matters here. More conditions can only make it rarer.
- **The planned gain, and nothing gets worse.** With 17,067 people per arm, the number from the formula, all four checks pass in only 77% of the tests, and not in the 80% you thought you had bought. With 20,000 and the daily check for harm it is about 84%. The last two columns come from the same simulated tests, so their difference is the price of the daily check: about one point here.
- **The planned gain with small costs**, which is more realistic: a few more cancellations, simply because there are more orders, and 25 ms more loading time. With 20,000 people, 79%.
- **The planned gain, but the cancellations are really at the limit.** This passes in about 2% of the tests. That is what a guardrail is for.

"100%" in the first lines is rounded and not a guarantee. If you expect gaps in the crash record, add them as harm to the script. And if the check of the data fails, there is no result at all, however good the plan was.

So the team chose **20,000 per arm**. Had revenue been a fourth guardrail with a limit of ₹6, it alone would have failed a harmless page in 59% of the tests. If your chance comes out too low, you have four honest remedies: more people, a wider limit that you can defend, less noise ([CUPED](#cuped-use-what-you-already-knew)), or moving a guardrail to "watched", if everyone can live with not knowing. Decide it now. After the result, each of them is an excuse.

### How long: whole weeks, and new faces

Two arms of 20,000 are 40,000 people. "12,000 people tap Checkout every week, so a little over three weeks." Wrong, for a reason that surprises everyone once. In week 2 some of them are *the same people* as in week 1, and they are already counted. You need 40,000 *different* people, and new faces become fewer:

| Week | People who tap "Checkout" | Of these, new in the test | Total |
|---|---:|---:|---:|
| 1 | 12,000 | 12,000 | 12,000 |
| 2 | 12,000 | 9,000 | 21,000 |
| 3 | 12,000 | 7,500 | 28,500 |
| 4 | 12,000 | 6,500 | 35,000 |
| 5 | 12,000 | 5,900 | 40,900 |

So it takes five weeks. Get this table from the last five comparable weeks before you promise a date, and count only people who *qualify*: signed in, on the new version, agreed to analytics, not already in the ramp. The number on the company dashboard is larger.

Run **whole weeks**, at the very least two unless you have a good reason. People who shop on a Sunday are different from people who shop on a Tuesday, and a test from Thursday to Monday contains the weekend but not the week. After the last day, wait until the slowest outcome is complete. Here that is the 48 hours for cancellations, and then two days for late events: Sunday 9 August becomes Friday 14 August.

You can now say how many people, for how long, and what the numbers will mean. Next, the app has to show the right screen and count honestly.

---

## 5 · Build it on Android

An experiment in an app has a harder life than one on a web page. The process can die in the middle of the checkout. The phone can be offline. The first start happens before any configuration has arrived. This part follows the data on its way: config, snapshot, tap, record, screen.

```mermaid
sequenceDiagram
    participant S as Server
    participant D as DataStore
    participant H as ExperimentConfigs
    participant N as Session snapshot
    participant G as CheckoutGate
    participant O as Outbox on disk
    D->>H: at start: the config saved last time
    H->>N: create the snapshot, fixed for this session
    S-->>H: new config, checked as a whole
    H-->>D: saved, then used for the NEXT snapshot
    Note over N,G: the person shops, then taps "Checkout"
    G->>N: which layout? enrolled?
    G->>O: write the exposure, same step in both arms
    O-->>G: stored
    G->>G: still the same person? only then open the layout
    O-->>S: sent when there is a network
```

### From the saved config to the session

Three small parts hand the config on. The first keeps the last good one, in memory and on disk, and refuses everything that would break a running experiment:

```kotlin
/** Keeps the last good configs. A download is accepted as a whole or not at all. */
class ExperimentConfigs(
    private val known: List<Experiment<*>>,
    private val versionCode: Long,
    private val decode: (String) -> ConfigSet,               // IllegalArgumentException if ANY entry is broken
    private val read: suspend () -> String?,                 // from disk
    private val write: suspend (String) -> Unit,             // to disk
    private val fetch: suspend () -> String,                 // from the server
) {
    @Volatile
    var latest = ConfigSet(revision = -1)
        private set
    private val oneAtATime = Mutex()

    suspend fun load() = oneAtATime.withLock {
        val saved = read()?.let(::decodeOrNull)
        if (saved != null && isAcceptable(saved)) latest = saved
    }

    /** True if something new was accepted. A network or disk failure is thrown as an IOException. */
    suspend fun refresh(): Boolean = oneAtATime.withLock {
        val text = fetch()
        val new = decodeOrNull(text)
        if (new == null || !isAcceptable(new)) return false  // the last good set stays, here and on disk
        write(text)                                          // disk first: a restart must not know less
        latest = new
        true
    }

    private fun decodeOrNull(text: String): ConfigSet? =
        try { decode(text) } catch (e: IllegalArgumentException) { null }        // report this

    private fun isAcceptable(new: ConfigSet): Boolean {
        val ended = new.finished.map { it.key to it.runId }
        return new.revision > latest.revision &&
            new.experiments.distinctBy { it.key }.size == new.experiments.size &&         // no key twice
            ended.distinct().size == ended.size &&
            new.experiments.none { (it.key to it.runId) in ended } &&                     // over is over
            known.all { fits(it, new) }                      // experiments that this build lacks do not matter
    }

    private fun fits(experiment: Experiment<*>, new: ConfigSet): Boolean {
        val old = latest.live(experiment.key)
        val next = new.live(experiment.key)
        val usable = next == null || versionCode < next.minVersionCode || isUsable(experiment, next)
        val before = latest.endings(experiment)
        val keepsEndings = new.endings(experiment).take(before.size) == before        // only added to, at the end
        val newest = new.finished.lastOrNull { it.key == experiment.key }
        val canShowIt = newest == null || versionCode < newest.minVersionCode ||
            experiment.variants.any { it.key == newest.arm }
        val runGoesOnOrEnded = when {
            old == null -> true
            old.runId == next?.runId -> next.ramp >= old.ramp && next.copy(ramp = old.ramp) == old
            else -> new.finished.any { it.key == old.key && it.runId == old.runId }
        }
        return usable && keepsEndings && canShowIt && runGoesOnOrEnded
    }
}
```

(`Mutex` and `withLock` come from `kotlinx.coroutines.sync`. A **mutex** lets one coroutine at a time through; the others wait.)

The class looks strict, and each rule answers a real accident:

- **All or nothing.** If one entry is unreadable and you simply skip it, that experiment disappears. Its people fall back to the old checkout in the middle of the test, and the phone has forgotten what the run looked like.
- **Within a run, nothing changes** except the ramp, upwards. If somebody only *swaps the order* of the two arms in the server console, everyone changes sides, and no error appears anywhere. For any other change, start a new run.
- **A run ends only with a `Finished` record** for this key and run. If the entry is simply missing, or the key comes back with another run, the download is refused. The record stays in every later download as long as any supported version contains the experiment. A phone that was offline for weeks and missed the release then still learns how the run ended. Versions that no longer contain it do not care.
- **Endings are only added, at the end of the list.** The last one decides what everybody sees, so a changed or reordered list would silently change the winner. If the newest ending names an arm that this version should have but does not, it is a typing error, and the download is refused. A version that is too old for the arm accepts the list, and keeps the last winner it can show.
- **Only a newer revision counts, and one refresh at a time.** Otherwise a slow answer from earlier could overwrite a newer one.
- **Disk first, then memory.** After a restart the phone must not know less than before.

The price is that one bad entry stops *all* updates until the server is repaired. That is safer than changing half of them, but somebody has to notice, so report every refusal. Enforce the same rules on the server as well: a new installation has no earlier config to compare with.

On Android, the four functions are short:

```kotlin
// Android sample, not compiled for this chapter.
val saved = stringPreferencesKey("experiments_v1")
val configs = ExperimentConfigs(
    known = listOf(Experiments.Checkout),
    versionCode = BuildConfig.VERSION_CODE.toLong(),
    decode = { text -> json.decodeFromString<ConfigSetDto>(text).toModel() },    // strict: throws on one bad entry
    read = { try { dataStore.data.first()[saved] } catch (e: IOException) { null } },
    write = { text -> dataStore.edit { it[saved] = text } },
    fetch = { api.experimentsAsJson() },             // reports every network failure as an IOException
)
```

DataStore reads and writes off the main thread, so a start needs no network and does not block ([11](11-data-and-persistence.md#datastore-)).

The second part is the **snapshot**. An answer must not change while somebody is looking. If the server ends the experiment while Asha types her address, her screen must stay as it is. So all answers are fixed when a session begins:

```kotlin
/** Every answer for one session and one person. Nothing in it changes after it is created. */
class ExperimentSnapshot(
    val sessionId: String,
    val subject: Subject?,
    val versionCode: Long,
    private val configs: ConfigSet,
    private val forced: Map<String, String> = emptyMap(),    // filled only in internal builds
) {
    operator fun <V : Variant> get(experiment: Experiment<V>): Decision<V> {
        val wanted = forced[experiment.key]
        experiment.variants.firstOrNull { it.key == wanted }?.let {
            return Decision(it, enrolled = false, "forced")
        }
        return assign(experiment, configs, subject, versionCode)
    }

    fun runId(experiment: Experiment<*>): String? = configs.live(experiment.key)?.runId
}

/** Decides when a new session, and so a new snapshot, begins. Main thread only. */
class ExperimentSessions(
    private val timeoutMs: Long = 30 * 60_000,
    private val now: () -> Long,                             // elapsedRealtime() on Android
    private val create: () -> ExperimentSnapshot,            // reads ExperimentConfigs.latest
) {
    var current: ExperimentSnapshot = create()
        private set
    private var leftAt: Long? = null

    fun onBackground() { leftAt = now() }

    fun onForeground() {
        val away = leftAt?.let { now() - it } ?: return
        leftAt = null
        if (away >= timeoutMs) current = create()
    }

    /** Sign-in, sign-out, or a changed consent: another person, or other rules. */
    fun onSubjectChanged() { current = create() }
}
```

What is a "session"? An Android process can live for days, so "until the process ends" is too long. Here, a new session begins when somebody returns after at least 30 minutes away. An open checkout does not notice, because it carries its layout with it, as you will see. And a new session always begins when the person or their consent changes; then an open checkout is closed. `now` should be `SystemClock.elapsedRealtime()`, which counts steadily, because the user can move the wall clock ([02](02-kotlin-stdlib-and-apis.md#the-three-android-clocks)).

The third part ties them together at start:

```kotlin
// Android sample, not compiled for this chapter. Started once from Application.onCreate.
class ExperimentStartup(
    private val configs: ExperimentConfigs,
    private val accounts: Accounts,                  // who is signed in, and the state of their consent
    private val appScope: CoroutineScope,            // Dispatchers.Main.immediate + SupervisorJob
) {
    val sessions = CompletableDeferred<ExperimentSessions>()      // whoever needs it early waits for it

    fun start() = appScope.launch {
        configs.load()
        sessions.complete(ExperimentSessions(now = SystemClock::elapsedRealtime) {
            ExperimentSnapshot(
                sessionId = UUID.randomUUID().toString(),
                subject = accounts.current(),        // null when signed out; see the consent table below
                versionCode = BuildConfig.VERSION_CODE.toLong(),
                configs = configs.latest,            // whatever is newest at this moment
            )
        })
        try { configs.refresh() } catch (e: IOException) { /* next session */ }
    }
}
```

`create` reads `configs.latest` each time. So a config that arrives in the middle of a session waits, and the next session has it. Call `refresh()` again whenever a new session begins, because a process can live for days.

**The first launch.** A new installation has no config. The answer is `no_live_run`: the old checkout, not enrolled. For Kirana Cart that is harmless. The config arrives while the person looks at groceries, and signing in calls `onSubjectChanged()`, which makes a new snapshot that already contains it. If the network is too slow even for that, the person takes part in the next session.

For an experiment on *onboarding* it is fatal, since the first launch is the experiment. You have three honest choices:

- **Ship the config inside the app.** The assignment is a calculation, so it works offline in the first second. The cost is that you can change the ramp only with a release.
- **Wait briefly for the server**, say 2 seconds, with the same neutral screen in both arms. Whoever is not served in time sees the old version and is *not enrolled*. The result then holds only for people whose network was quick enough.
- **Let the server decide** in the first call that the app makes anyway.

What you must not do is to show control when the config is late and *count it as control*. All the slow networks would land in one arm.

### One gate, at the tap

Now the most important function. Reading a flag is not **exposure**. The snapshot is made at start, also for people who never open the checkout. If you count them, you count thousands who could not be affected, and the effect drowns. The exposure is recorded where the paths *divide*, and Kirana Cart has exactly one such place: the tap on "Checkout" in the cart.

```kotlin
data class Exposure(
    val eventId: String,                                     // a second try at sending has the same id
    val runId: String,
    val experiment: String,
    val variant: String,                                     // the arm that was DRAWN
    val shown: String,                                       // differs only when the kill switch is on
    val accountId: String,
    val consentRevision: Long,                               // the permission under which it was recorded
    val versionCode: Long,
    val tappedAtMs: Long,
)

/**
 * Writes to disk before it returns. False: this permission is no longer valid, nothing was written.
 * Fails with an IOException, for example when the disk is full.
 */
fun interface ExposureOutbox { suspend fun add(exposure: Exposure): Boolean }

/** What the checkout screen needs. It belongs to one person under one permission. */
data class CheckoutEntry(val layout: CheckoutLayout, val subject: Subject?)

/** The single way into the checkout. Call it when the person taps "Checkout". */
class CheckoutGate(
    private val appScope: CoroutineScope,                    // lives as long as the app
    private val sessions: suspend () -> ExperimentSessions,  // waits until the saved config is loaded
    private val outbox: ExposureOutbox,
    private val currentSubject: () -> Subject?,
    private val onePageSwitchedOff: () -> Boolean,           // the kill switch, read live
    private val wallClock: () -> Long,
) {
    /** The caller waits for the result. If the caller goes away, the record is written all the same. */
    fun tap(): Deferred<CheckoutEntry?> {
        val subject = currentSubject()                       // both are taken before anything can wait
        val tappedAt = wallClock()
        return appScope.async { open(subject, tappedAt) }
    }

    /** Null: it is no longer the person who tapped, or no longer the same permission. */
    private suspend fun open(subject: Subject?, tappedAt: Long): CheckoutEntry? {
        val snapshot = sessions().current
        if (snapshot.subject != subject) return null

        val decision = snapshot[Experiments.Checkout]
        var layout = if (onePageSwitchedOff()) CheckoutLayout.ThreeStep else decision.variant
        if (decision.enrolled && subject != null) {
            val run = snapshot.runId(Experiments.Checkout)!!
            val exposure = Exposure("$run/${subject.accountId}/${snapshot.sessionId}", run,
                Experiments.Checkout.key, decision.variant.key, layout.key,
                subject.accountId, subject.consentRevision, snapshot.versionCode, tappedAt)
            try {
                if (!outbox.add(exposure)) return null
            } catch (e: IOException) {
                layout = CheckoutLayout.ThreeStep            // no record: the old checkout, in both arms
            }
        }
        return if (currentSubject() == subject) CheckoutEntry(layout, subject) else null
    }
}
```

Follow the order. At the tap, before anything can wait, the gate notes *who* is asking and *when*. Then it looks up the layout and **writes the exposure to disk**, with the same code for both arms. Only then does it answer, and only then does anything of the new or old checkout load.

- **`variant` and `shown`** are different things. The first is the draw, and the analysis uses it. The second tells you what the kill switch did at this tap.
- **`eventId`** is built from run, account and session. A second quick tap, or a second try at sending, has the same id, and the repeat changes nothing. After a restart there is a new session, so a new tap is a new row. That is harmless too, because the analysis uses only the first tap of each person.
- **The write belongs to the app and not to the cart.** Somebody who taps and at once goes back has tapped, and must be counted. If the write ran in the cart's own scope, leaving the cart would cancel it, and only the impatient people would be lost.
- **One comparison protects the person.** A `Subject` is the account together with a number that goes up whenever this account gives or withdraws consent. While the gate waits, Asha may sign out and Ravi sign in, or she may withdraw her consent. Then the subject is no longer equal to the one at the tap, and nothing opens. If she only signed out, her record stays, because she did tap.
- **If the disk is full**, the old checkout opens in both arms, without a record. The path is the same for both, but do not assume that the losses are equal: compare with the server's list of taps, as in section 7.

The outbox is a small Room table with `eventId` as its key. WorkManager sends the rows in batches, the server ignores ids that it already has, and the app deletes a row when the server has confirmed it ([13](13-concurrency-and-background-work.md#workmanager)).

<details>
<summary>Production listing: consent and exposures in one database</summary>

Consent and exposures live in the same database, so that they can change *together*. Each row remembers the consent revision under which it was written.

```kotlin
// Android sample, not compiled for this chapter. The SQL was run in SQLite.
@Dao
interface ExposureDao {
    @Query("SELECT COUNT(*) FROM consent WHERE accountId = :account AND revision = :revision AND allowed = 1")
    suspend fun isAllowed(account: String, revision: Long): Int

    @Insert(onConflict = OnConflictStrategy.IGNORE)
    suspend fun insert(row: ExposureRow)

    @Transaction
    suspend fun addIfAllowed(row: ExposureRow): Boolean {
        if (isAllowed(row.accountId, row.consentRevision) == 0) return false
        insert(row)
        return true
    }

    @Query("UPDATE consent SET allowed = 0, revision = revision + 1 WHERE accountId = :account")
    suspend fun revoke(account: String)

    @Query("DELETE FROM exposures WHERE accountId = :account")
    suspend fun deleteRowsOf(account: String)

    @Transaction
    suspend fun withdraw(account: String) { revoke(account); deleteRowsOf(account) }

    /** The upload asks this immediately before sending. Rows of an older consent never appear. */
    @Query("""SELECT e.* FROM exposures e JOIN consent c
              ON c.accountId = e.accountId AND c.revision = e.consentRevision AND c.allowed = 1
              ORDER BY e.tappedAtMs LIMIT 100""")
    suspend fun nextBatch(): List<ExposureRow>
}

val outbox = ExposureOutbox { exposure ->
    try {
        dao.addIfAllowed(exposure.toRow())
    } catch (e: SQLiteFullException) {               // a RuntimeException: without this, the app would crash at the tap
        throw IOException("exposure table: disk full", e)
    }
}
```

A transaction happens completely or not at all. So there is no moment at which the "no" is stored and the rows are still there, not even if the process dies in between. A later "yes" also raises the revision, and nothing written before can come back.

`SQLiteFullException` belongs to Android's own SQLite. If you gave Room another SQLite driver, look up what that one throws, and fill a real database once to see it (`PRAGMA max_page_count` makes it small).

**What this sample does not handle.** If the process dies in the few milliseconds before the write is complete, the tap is lost. So compare the first taps with the server's list before you decide, those of the ramp included. A batch that was already on its way when somebody withdrew consent cannot be called back; the server has to delete it. And until a phone hears of the kill switch or of the end of the run, it shows what it knew last.

</details>

The rule that matters most is that the exposure is recorded **at the same place in both arms, and before the arms do anything different**. Kirana Cart broke it, and the story is worth telling now, because you will meet it again. In the first version, the one-page checkout logged its exposure when the page was *ready*, after the delivery quote had loaded. The three-screen checkout logged it at the first screen, which needs no quote. It looks harmless. But some people on slow networks gave up while the quote was loading. In control they were counted as "tapped, did not order". In treatment they were never counted. The treatment lost its failures and would have looked wonderful. Section 7 shows how a five-line check caught it.

Test your placement with a question: *could my change influence whether this event is recorded?* If yes, it is in the wrong place. "Saw the new banner" fails. "Tapped Checkout" passes.

Send the *outcome*, the order, from the server if you can. It exists there anyway.

### The screen: no flicker, and no change after a restart

The cart asks the gate and passes the answer on in the navigation route:

```kotlin
// Android sample, not compiled for this chapter.
@Serializable data class CheckoutRoute(val layout: String, val accountId: String?, val consentRevision: Long?)

fun onCheckoutTapped() {                             // in the cart's ViewModel
    if (opening?.isActive == true) return            // a second tap
    val entry = gate.tap()                           // runs on, even if the cart is closed now
    opening = viewModelScope.launch {
        val (layout, subject) = entry.await() ?: return@launch        // no longer the same person: stay
        navigation.send(CheckoutRoute(layout.key, subject?.accountId, subject?.consentRevision))
    }
}

@Composable
fun Checkout(route: CheckoutRoute, now: Subject?, close: () -> Unit) {
    val samePerson = route.accountId == now?.accountId && route.consentRevision == now?.consentRevision
    if (!samePerson) {                               // checked at every display, also after a restart
        LaunchedEffect(Unit) { close() }
        return
    }
    when (route.layout) {                            // the only place that knows both layouts
        CheckoutLayout.OnePage.key -> OnePageCheckout()
        else -> ThreeStepCheckout()
    }
}
```

- **No flicker.** The layout is known before the checkout is composed. The common mistake is `val flag by flags.collectAsStateWithLifecycle(initialValue = false)`. Compose draws the old checkout first and replaces it a few frames later, *only in the treatment*. You would measure the jump along with the page. If you test a screen that is there from the start, show a neutral placeholder in both arms until the snapshot exists.
- **Process death.** Android saves the route with the back stack ([07](07-lifecycle-viewmodel-navigation.md#savedstatehandle--process-death)). A restored checkout has the layout into which Asha had typed, also if the config has changed since. The gate does not run again, and it need not: the exposure was on disk before the screen opened. Before anything is shown, the account and the consent revision in the route are compared with the present ones.
- **Every way in** must go through the gate. A deep link to the checkout opens the cart first, or calls the gate itself, in both arms alike.
- **Clean-up.** When the test ends, you delete one `when` and one package.

If the arms differ in *logic* and not in a screen, for example in how delivery slots are chosen, let a provider return one of two implementations of an interface when the checkout is entered ([10](10-dependency-injection.md)). Do not decide it in a `@Singleton`: that would freeze the answer for the life of the process, across accounts.

### The kill switch is not part of the config

A config waits for the next session. A kill switch must not. So it is a separate value with its own way in: a real-time listener while the app is open, and a short request at each start ([20](20-firebase-and-play-services.md#remote-config)). `onePageSwitchedOff()` reads the newest value at the tap. A phone that is offline cannot hear it, but there an order cannot be placed either.

What happens to somebody who is already on the one page when the switch is thrown? Decide it once. At Kirana Cart the page stays open, and the *server* refuses the order politely if the fault concerns payments. A person whose treatment was switched off still belongs to the treatment arm, since the coin was tossed. [Section 10](#everybody-assigned-or-only-the-exposed) explains why.

The switch changes only what people see. To *end* the test, also replace the live run on the server by `Finished(…, arm = "three_step", …)`. From the next session with this config on, people get the old checkout, and nobody is enrolled. Setting the ramp back to 0 does not work, because phones refuse a smaller ramp within a run.

### See both arms, and test both arms

QA must be able to choose an arm, and these people must never be counted. The snapshot has a `forced` map for this, filled only in internal builds from a debug screen. A forced decision has `enrolled = false`, so the gate records nothing. Leave the entry point out of the release build completely, or users will find it and share it. A debug screen that lists each experiment, the variant, the `reason` and the age of the config answers "why do I not see it?" in ten seconds.

The whole path from config to gate is plain Kotlin, so it can be tested without a phone. These are the checks behind the last line of the output in section 3. Copy the list:

- seven kinds of broken config, an old version, no live run, no account and no consent all give "not enrolled",
- a download with one unreadable entry, swapped arms, a smaller ramp, or a run that is missing or replaced without a `Finished` record is refused, and the last good config stays, also after a restart,
- a phone that missed the release accepts a much later config with the record and shows the winner; the same key with a new run is accepted only with the record of the old one,
- a changed winner, reordered endings or an unknown arm in the newest ending is refused, and the corrected list is accepted; a version too old for the arm keeps its last winner and still gets every later config,
- of two refreshes at once, the one with the older content changes nothing,
- the snapshot keeps its answer when the config changes; sign-in sees the new one; a new session after 31 minutes away, none after 29,
- **for one account of each arm**: the exposure is stored before the gate answers; twice in one session is one row; after a restart a new tap is a second row with the same arm; a full disk gives the old checkout and no row,
- another person signs in while the start or the write is still pending: nothing opens, and a finished row belongs to the first person,
- consent is withdrawn and given again, during the write or with old rows present: nothing old can be sent, and a new tap can,
- the cart is closed during the write: the row is there, and nobody navigates,
- a forced variant leaves no row,
- with the kill switch on, `variant` is still the draw and `shown` is the old checkout.

Then test the two *screens* with the same set of UI tests, once per layout. The control arm is also code that ships. Two experiments mean four combinations; test the ones that will be live together. Record the variant in your crash reporter as well ([15](15-crash-anr-and-observability.md#crash-reporting--crashlytics)), so that a crash can be traced to an arm.

---

## 6 · Firebase A/B Testing, and other tools

You rarely need to build all of this yourself. **Firebase A/B Testing** joins two products you may already use: Remote Config delivers the variant, and Google Analytics counts the results. It has no fee, also on the free plan ([pricing](https://firebase.google.com/pricing)). Everything about it in this section was read in Google's documentation on 27 December 2026.

### It answers a slightly different question

Before the console, look at what changes. If Kirana Cart had used it, the page signed in section 2 would need a second version, because these lines would no longer be true:

| | The test in this chapter | The same page tested with Firebase |
|---|---|---|
| Who is drawn | The account, the same on phone and tablet | The **installation**. One person with two devices can be in both arms, and counts twice |
| Primary metric | Order accepted *by the server*, within 24 hours of the first tap | Installations that sent an `order_placed` event at any time after they entered the test. The first arrivals had five weeks for it, the last a few hours |
| People from the ramp | Left out | Included, once you raise the percentage of a running experiment |
| Guardrails | An interval against a limit | An interval that you compare with the limit yourself; no p90 of your own timing |
| Size of the arms | Checked by you | The pages we read describe no automatic check; do it yourself with the numbers of users |

This is a legitimate experiment. It is simply another one: "does the one page raise the share of *installations* that ever order during the test?" For many apps that is good enough, and far cheaper. If you need the first column, there are two ways. Keep your own assignment and use Remote Config only to *deliver* the config of section 5. Or export the Analytics events to BigQuery and calculate your own window there. The export does not repair the first row, though: whoever was drawn twice stays drawn twice.

### Setting it up

In the app, the variant is an ordinary Remote Config parameter with a safe default. Analytics must be off until the person agrees: set `firebase_analytics_collection_enabled` to `false` in the manifest.

```kotlin
// Firebase sample, not compiled for this chapter.
/** The layout of this session, and for whom it was fetched. Null: nothing is measured. */
class Measured(val layout: CheckoutLayout, val subject: Subject)
var measured: Measured? = null

/** At start, and at EVERY change of account or consent. The library remembers the last setting. */
suspend fun onSubjectChanged(config: FirebaseRemoteConfig) {
    measured = null
    val subject = currentSubject()
    Firebase.analytics.setAnalyticsCollectionEnabled(subject?.mayTakePart == true)
    if (subject?.mayTakePart != true) return
    val layout = withTimeoutOrNull(2_000) {
        try {
            config.setDefaultsAsync(mapOf("checkout_layout" to "three_step")).await()
            config.activate().await()        // what the last run fetched becomes valid now
            val key = config.getString("checkout_layout")
            CheckoutLayout.entries.firstOrNull { it.key == key }
        } catch (e: FirebaseException) { null }
    }
    if (layout != null && currentSubject() == subject) measured = Measured(layout, subject)
}                                            // afterwards, fetch() in the background for next time

fun onCheckoutTapped() {
    val now = measured?.takeIf { it.subject == currentSubject() }
    if (now == null) return openCheckout(CheckoutLayout.ThreeStep)
    Firebase.analytics.logEvent("checkout_opened", null)              // same place in both arms
    openCheckout(now.layout)
}
```

A failed setup must not be logged as "baseline". That would fill the baseline with bad networks.

Then the console:

1. Enable Google Analytics for the project. Without it, there is nothing to count.
2. Open **DevOps & Engagement → A/B Testing → Create experiment → Remote Config**.
3. In **Variants**, choose the baseline and at least one variant. Add the parameter `checkout_layout`, with `three_step` for the baseline and `one_page` for the variant. Look at the **weights** now, since they cannot be changed after the start.
4. In **Targeting**, choose the app and a condition such as *Build number ≥ 590*, so that only builds with both layouts take part. Remote Config reads conditions from top to bottom, so a condition above yours can keep people out.
5. Set the **exposure**: the percentage of matching installations that take part.
6. Set the **activation event** to `checkout_opened`. Only people who sent it are counted. It must happen after the values were activated and before they are used, and it cannot be one of the metrics.
7. In **Goals**, choose one primary metric and up to five others, such as *Crash-free users* and *Purchase revenue*.
8. Save, and *publish the template*. The experiment does not start before that.

To see a layout on your own phone, do not use the experiment. Make a separate condition with your installation ID, place it above the others, and let it set the parameter. The installation ID in the targeting of the *experiment* only admits the phone; the variant is still drawn.

### What to know before you trust it

| Topic | Firebase's behaviour |
|---|---|
| The draw | A hash of the experiment's id and the Firebase installation id |
| Staying in | An installation keeps its variant while the experiment runs, even if it no longer matches the targeting |
| Membership | Analytics attaches it to the user as a property (`firebase_exp_<id>`); there is no separate exposure event |
| Limits | 24 running experiments and rollouts together, 300 in total per project |
| Time | At least two weeks are recommended. After **90 days** it stops, and phones get the ordinary values after their next fetch *and* activation |
| Results | Refreshed once a day |
| Statistics | The kind you learnt in section 4: a z-test for shares, a t-test (its close relative for averages) for amounts, and the limit 0.05 |

Older articles describe Firebase results as "probability to beat baseline". That was a Bayesian method, another way of reading data that [section 10](#the-bayesian-way-of-reading) explains. Experiments started since 23 October 2023 use p-values ([Google](https://support.google.com/analytics/answer/12979939)). One page of today's documentation still mentions the old terms. Trust the [concepts page](https://firebase.google.com/docs/ab-testing/ab-concepts).

**The p-value is one-sided.** Firebase asks only, "is the variant *larger*?" while its interval looks in both directions. So the two can disagree. Take 3,600 orders of 6,000 against 3,690 of 6,000. The z score is 1.68. Firebase's kind of p-value is 0.046, "significant". The two-sided one is 0.093, and the 95% interval goes from −0.25 to +3.25 and contains zero. The rule in this chapter uses the interval. And if a variant is much *worse*, its one-sided p is close to 1, which looks like "nothing to see". Read the interval of every guardrail.

**It invites you to stop early.** The page is updated each day and names a "leader". The method is made for *one* look, as [section 7](#do-not-stop-when-it-looks-good) demonstrates. Put the reading day into your calendar.

**The first session.** With "fetch now, use next time", a new installation is not in the experiment on its first run. Google recommends a loading screen with fetch and activate for A/B tests. That is right when the first run *is* the experiment. Then set your own limit of a few seconds; the default is one minute. Do it in a coroutine, never by blocking the main thread.

**Rollouts are a different button.** *Remote Config rollouts* raise a value step by step, compare the enabled group with an equally large control group, and show crashes, revenue and engagement for both. To keep the groups equal, the steps end at 50%, and the next one is 100%. They are the right tool for "is it safe?", and they draw a proper control group, which Play's staged rollout does not.

### Other tools, fairly

Three words in this table belong to section 10. **Sequential** testing allows you to look while the test runs. **Bayesian** results say how probable it is that B is better. **CUPED** uses earlier data to reduce noise.

| Tool | What it is | Worth knowing (December 2026) |
|---|---|---|
| **Firebase A/B Testing** | Free, on top of Remote Config and Analytics | One look, installation as the unit, five extra metrics. A good first tool |
| **[GrowthBook](https://docs.growthbook.io/statistics/overview)** | Open source, hosted or on your own servers; reads metrics from your data warehouse | Bayesian by default, p-values available, CUPED in both |
| **[Statsig](https://docs.statsig.com/experiments/statistical-methods/introduction)** | Flags, experiments and analytics | P-values by default; sequential and Bayesian available; CUPED automatic. OpenAI announced in September 2025 that it was buying the company. On 5 May 2026 **Amplitude** announced that it takes on the brand and the customers and maintains the platform ([announcement](https://amplitude.com/blog/amplitude-and-statsig-partnership)), so ask about the roadmap before you sign |
| **[Amplitude Experiment](https://amplitude.com/docs/feature-experiment/under-the-hood/experiment-sequential-testing)** | Experiments inside a product-analytics tool | Sequential testing |
| **[Optimizely](https://docs.optimizely.com/experimentation-strategy/docs/statistical-significance)** | Commercial; for websites, and a separate product for features in apps | Built for looking while the test runs. Its documentation speaks of 90% significance where this chapter uses 95%, so check the setting |
| **[LaunchDarkly](https://launchdarkly.com/docs/home/experimentation)** | Flags first, experiments on top | P-values or Bayesian |

(Google **Optimize**, which you will still find in old tutorials, was shut down on 30 September 2023. It was for websites.)

How to choose: if you use Firebase and run a few tests a year, start there. If your truth lives in a data warehouse, a tool that reads the warehouse avoids a second version of every number. If you want to look daily, choose a sequential method. If you must keep data in your own systems, choose one you can host. For all of them, ask four questions. What is the unit? Does the assignment work offline on Android? Can I export the raw exposures? What happens in the app if the service is down?

**Google Play has two experiments of its own,** and neither needs code. *Store listing experiments* compare icons, screenshots and descriptions with up to two variants, and measure how many people click to install or open ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/12053285)). *Price experiments* compare prices of one-time products ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/13343030)). They test what happens in the store. A screenshot that brings more installs can bring people who leave the next day, and the store result does not show you that.

Whatever tool you use, the next part is yours.

---

## 7 · Run it

### Before the real test: A against A

Run the whole machinery once with two *identical* arms: both show three screens. This is the A/A test, for real. You know that there is no true difference. The numbers will still not be identical, because chance is at work; the question is whether they fit chance. Check that the sizes of the arms do, that exposures arrive from both, and that the server's orders match.

One A/A test may show p < 0.05 by bad luck; that happens in one of 20. If you can, calculate many on old data: draw the accounts with 500 different salts, compare last month's orders each time, and look at the p-values. About 5% should be below 0.05. If it is 20%, your formula is wrong for your data. The usual reason is [counting sessions as if they were people](#sessions-are-not-independent).

### The ramp

| Step | Share taking part | When | You look at |
|---|---|---|---|
| 0 | Team only, forced variants | June | Both layouts work on three real phones; the kill switch was tried |
| 1 | 1% | Wed 1 July | Crashes, double charges; are events arriving? |
| 2 | 10% | Fri 3 July | The same, and the sizes of the arms |
| 3 | 100% | Mon 6 July to Sun 9 August | Only harm and arm sizes, until the reading day |
| 4 | After the decision | From 17 August | The winner for everyone, watched for two weeks |

The split inside is 50/50 at each step. Only the share that takes part grows. Steps 1 and 2 are for finding disasters. They show you that the page always crashes, and not that cancellations rise a little.

The people of steps 1 and 2 are recorded like all others, with the same run id. The *analysis* leaves them out, in both arms, as the page says. It looks at each person's first tap in the whole run and keeps the person only if that tap was on or after 6 July. Somebody who tapped on 4 July and again on 10 July is therefore out. Counting them from 10 July would be wrong, because their second visit may already be influenced by the first.

### The first number to check is the size of the arms

Before you look at orders, look at the people. You asked for 50/50. The team had made a *first attempt* with version 5.8 on 8 June. After one week the counts were:

```text
control 6,210      treatment 5,790      total 12,000
```

51.75% against 48.25%. "Nearly half", said the dashboard, in green. Is it? Test it. If the coin is fair, we expect 6,000 and 6,000. The **chi-square test** adds up how far each count is from the expected one, squared, relative to the size:

```text
(6,210 − 6,000)² ÷ 6,000  =  44,100 ÷ 6,000  =  7.35
(5,790 − 6,000)² ÷ 6,000  =  44,100 ÷ 6,000  =  7.35
                                    chi-square = 14.70
```

For two arms, chance gives more than 3.84 once in 20 times, more than 10.83 once in 1,000, and 14.70 about once in 8,000. That is rare enough to stop and look. It is not yet a proof of a fault, just as a p-value is not the probability of anything being true.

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
                   ("second attempt, final", 20_420, 20_520)]:
    chi2, p = srm(c, t)
    print(f"{name}: {c} / {t}, chi-square {chi2:.2f}, p {p:.5f}",
          "-> STOP" if p < 0.001 else "-> fine")
```

```text
first attempt, week 1: 6210 / 5790, chi-square 14.70, p 0.00013 -> STOP
second attempt, final: 20420 / 20520, chi-square 0.24, p 0.62115 -> fine
```

This alarm is called a **sample ratio mismatch** (**SRM**), and it is the most useful check in the whole field. When it goes off, **do not read the result** until you have found the cause. The number tells you to look, and not what you will find: one arm may have lost people, the other may count some twice, or, rarely, it was chance after all.

Imran compared with a second source. The cart service on the server notes each tap on "Checkout" as well. It knew 6,212 accounts in control and 6,208 in treatment. So 2 people were missing in control and 418 in treatment. *This* was the proof: they had tapped without leaving an exposure. Almost none of the 418 had ordered; they had given up while the quote was loading.

What would the dashboard have said? Suppose that 61.7% of all 6,208 ordered. That is 3,830 orders. Divided by the 5,790 who were counted, it looks like about 66%. It would have announced 6 points more for a page that brings 1.7. "Correcting" such numbers with weights does not help, because the missing people are not like the others.

Use a strict limit such as p < 0.001 for the total; Microsoft's platform uses 0.0005 and has reported that about 6% of its experiments failed the check ([Microsoft Research](https://www.microsoft.com/en-us/research/articles/diagnosing-sample-ratio-mismatch-in-a-b-testing/)). Look at versions and countries too, to *find* a cause. With 50 small groups, a few odd ones are normal. In Kotlin, for a monitoring job:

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
2. **Where do the arms part?** Compare the numbers of different accounts at each step: assigned, tapped according to the server, recorded. Look for losses, for duplicates, and for anything in the variant that changes who reaches the tap. Even assigned counts alone do not name the cause. If they are uneven already, look at the hash, the salt and the ramp.
3. **Does one arm crash, freeze or end the process** before the event is on disk?
4. **Which versions?** Look at the ratio for each version code. A build without one arm shows itself here.
5. **Old configs.** Was the split changed while some phones still held the old config?
6. **Two units mixed**, such as installation id before sign-in and account id after.
7. **The join.** Does the query lose or double rows of one arm? Does a bot or fraud filter remove more people from one arm?
8. **Forced variants** or test accounts counted by mistake.

**Passing the check proves less than failing it.** Suppose one arm loses 10 buyers and the other 10 non-buyers. The sizes are equal, and the rates are wrong. That is why you also compare with a second source, as Imran did, and why the exposure is recorded before the arms differ.

He found his fault at number 1. The repair needed a new version, 5.9, with the gate at the tap. The team threw the first week away, chose a new run id and with it a new draw, waited until enough customers had 5.9, and began again on 1 July. Some of those customers had seen the one page in June. The new draw spreads them over both arms.

### Do not stop when it looks good

It is day 9, the difference is significant, and everyone wants to ship. Why wait?

Because you have looked nine times. Remember run 6 of the ten A/A runs: whoever looks often enough finds something. The value 0.05 is the chance of a false alarm for *one* look. Each further look is another chance to be fooled, and if you stop at the first "significant" day, you keep precisely the moment when luck was on top.

How bad is it? Simulate 4,000 experiments in which the page does *nothing*, with the planned arrivals of the five weeks:

```python
# peeking.py
import random

random.seed(7)
EXPERIMENTS, P = 4_000, 0.60
DAILY = [857] * 7 + [643] * 7 + [536] * 7 + [464] * 7 + [421] * 7     # new people per arm


def z_scores(blocks):
    """The z score after each block of new people. Both arms are identical."""
    a = b = n = 0
    zs = []
    for people in blocks:
        a += random.binomialvariate(people, P)           # Python 3.12 or newer
        b += random.binomialvariate(people, P)
        n += people
        pooled = (a + b) / (2 * n)
        zs.append((b - a) / n / (2 * pooled * (1 - pooled) / n) ** 0.5)
    return zs


def share(runs, alarm):
    return f"{sum(any(alarm(i, z) for i, z in enumerate(r)) for r in runs) / EXPERIMENTS:.1%}"


daily = [z_scores(DAILY) for _ in range(EXPERIMENTS)]
print("look once, on the last day          ", share(daily, lambda i, z: i == 34 and abs(z) > 1.96))
print("look every week, stop at p < 0.05   ", share(daily, lambda i, z: i % 7 == 6 and abs(z) > 1.96))
print("look every day, stop at p < 0.05    ", share(daily, lambda i, z: abs(z) > 1.96))
print("look every day, only for harm, z > 3", share(daily, lambda i, z: z > 3))

quarters = [z_scores([5_000] * 4) for _ in range(EXPERIMENTS)]
for name, limits in (("Pocock", [2.361] * 4), ("O'Brien-Fleming", [4.049, 2.863, 2.337, 2.024])):
    print(f"four looks, {name:<15}         ", share(quarters, lambda i, z: abs(z) > limits[i]))
```

```text
look once, on the last day           5.0%
look every week, stop at p < 0.05    13.1%
look every day, stop at p < 0.05     27.2%
look every day, only for harm, z > 3 1.1%
four looks, Pocock                   4.8%
four looks, O'Brien-Fleming          4.7%
```

With one look, 5.0% false alarms, as promised. With a look every day and "stop when p < 0.05", **27.2%**. More than one page in four that changes nothing would be declared a success or a failure. (The number depends on how often you look. The last two lines belong to [sequential testing](#looking-early-without-fooling-yourself).)

![Twenty simulated experiments without an effect. Five of them leave the band of plus or minus 1.96 on some day, and none on day 35](assets/31-peeking.svg)

Each line is one experiment without any effect. The red dots mark the first day on which somebody who looks daily would have shouted "significant". Early on, the lines jump about because few people have been counted.

So the rule for a normal test is: **choose the end before the start, and decide only then.** You may look at the sizes of the arms every day. You may also look for *harm* every day, if the limit is high enough. The line with z > 3 shows 1.1% false stops for one metric like orders. The page watches two others, cancellations and crashes, and `plan.py` has shown what that costs in total: about one point of the chance to ship. That is a price worth paying for being able to stop.

A related temptation is to *extend* a test that ended at p = 0.07 "until it is significant". That is one more look, with the same problem. The rule on the page already says what happens: the old page stays.

---

## 8 · Read the result and decide

It is Friday, 14 August. The last people tapped on Sunday evening. Their 48 hours for cancellations ended on Tuesday, and two more days have gone by for late events. The team opens the data for the first time.

### From events to a table

There are two sources: exposures from the app, and orders from the server. The query needs the first tap of each person in the run, then every order in the 24 hours after it. Times are stored as milliseconds:

```sql
WITH ordered_taps AS (                            -- ALL taps of this run, the ramp included
  SELECT account_id, variant, time_ms,
         ROW_NUMBER() OVER (PARTITION BY account_id ORDER BY time_ms, event_id) AS nr
  FROM exposures
  WHERE run_id = 'opc-2026-07-06'
),
people AS (                                       -- first tap of each person, if it is in the five weeks
  SELECT account_id, variant, time_ms AS tap_ms
  FROM ordered_taps
  WHERE nr = 1
    AND time_ms >= 1783276200000                  -- Mon  6 Jul 2026, 00:00 in India
    AND time_ms <  1786300200000                  -- Mon 10 Aug 2026, 00:00 in India
),
per_person AS (                                   -- one row per person, also without an order
  SELECT p.account_id, p.variant,
         MAX(CASE WHEN o.order_id IS NULL THEN 0 ELSE 1 END)      AS ordered,
         MAX(CASE WHEN o.cancelled_ms < p.tap_ms + 172800000 THEN 1 ELSE 0 END) AS cancelled,
         COALESCE(SUM(o.rupees), 0)                               AS rupees
  FROM people p
  LEFT JOIN orders o
    ON  o.account_id = p.account_id
    AND o.accepted_ms >= p.tap_ms
    AND o.accepted_ms <  p.tap_ms + 86400000      -- order within 24 hours, cancelled within 48
  GROUP BY p.account_id, p.variant
)
SELECT variant, COUNT(*) AS people, SUM(ordered) AS with_order,
       SUM(cancelled) AS with_cancellation, AVG(rupees) AS rupees_per_person
FROM per_person
GROUP BY variant
ORDER BY variant
```

Four details make or break it.

- **The ramp.** `ordered_taps` looks at the *whole* run, and the dates are applied afterwards to tap number 1. Put the dates into the first part, and people from the ramp slip in with their second visit.
- **The run id** keeps the first attempt out. Its key was `one_page_checkout` too.
- **The `LEFT JOIN`** keeps people *without* an order; an inner join would drop them, and both arms would show 100%.
- **One clock.** The tap comes from a phone, the order from the server, and phone clocks are wrong. The cart service has noted the same tap with the *server's* time, so `time_ms` is that time wherever the two can be matched. For the rest, the phone's clock is only an estimate, and correcting it by the difference seen at upload is one too, because the user may have changed the clock in between. Mark these rows. If a tap lies near the border of the ramp, or an order just before "its" tap, check whether counting it the other way would change the result.

The query was tested in SQLite with nine made-up exposures, among them a person from the ramp and one from the first attempt. It was not run on a data warehouse.

### The order of reading

**1. Is the data sound?** 20,420 and 20,520 people, chi-square 0.24, p = 0.62. A second small query finds nobody with two variants; if there were some, they would not be deleted quietly, because they are the trace of a fault. The cart service on the server agrees with the exposures in both arms. *Only now* do they look at orders.

**2. The rule.**

```python
# result.py
from math import sqrt
from ab import compare, show

C, T = 20_420, 20_520                       # people who tapped "Checkout"
show("PRIMARY  order in 24 h", 12_252, C, 12_661, T)
show("GUARD    cancelled an order", 613, C, 636, T)
show("GUARD    saw a crash or ANR", 92, C, 101, T)
show("  the same, gaps as harm", 92, C, 101 + 9, T)    # accounts without a record, see below

# revenue per person: a mean, so we need the standard deviation
mc, mt, sd = 312.0, 318.0, 345.0
se = sd * sqrt(1 / C + 1 / T)
print(f"WATCHED  revenue per person: {mc:.0f} -> {mt:.0f}, change {mt - mc:+.1f} rupees, "
      f"95% CI {mt - mc - 1.96 * se:+.1f} to {mt - mc + 1.96 * se:+.1f}")

# relative lift of the primary metric, with the uncertainty of BOTH rates
pc, pt, *_ = compare(12_252, C, 12_661, T)
ratio = pt / pc
se_ratio = ratio * sqrt((1 - pc) / (pc * C) + (1 - pt) / (pt * T))
print(f"relative lift {ratio - 1:.1%}, 95% CI {ratio - 1.96 * se_ratio - 1:.1%} "
      f"to {ratio + 1.96 * se_ratio - 1:.1%}")

print("\nother ways it could have ended")
show("no gain worth the hope", 12_252, C, 12_340, T)
show("could not tell", 3_600, 6_000, 3_690, 6_000)
show("cancellations hurt", 613, C, 759, T)

print("\nall assigned people, 115,000 per arm")
show("intention to treat", 12_252, 115_000, 12_661, 115_000)
```

```text
PRIMARY  order in 24 h: 60.00% -> 61.70%, change +1.70 pp, 95% CI +0.76 to +2.65, z 3.53, p 0.0004
GUARD    cancelled an order: 3.00% -> 3.10%, change +0.10 pp, 95% CI -0.24 to +0.43, z 0.57, p 0.5664
GUARD    saw a crash or ANR: 0.45% -> 0.49%, change +0.04 pp, 95% CI -0.09 to +0.17, z 0.62, p 0.5383
  the same, gaps as harm: 0.45% -> 0.54%, change +0.09 pp, 95% CI -0.05 to +0.22, z 1.23, p 0.2169
WATCHED  revenue per person: 312 -> 318, change +6.0 rupees, 95% CI -0.7 to +12.7
relative lift 2.8%, 95% CI 1.2% to 4.4%

other ways it could have ended
no gain worth the hope: 60.00% -> 60.14%, change +0.14 pp, 95% CI -0.81 to +1.09, z 0.28, p 0.7780
could not tell: 60.00% -> 61.50%, change +1.50 pp, 95% CI -0.25 to +3.25, z 1.68, p 0.0925
cancellations hurt: 3.00% -> 3.70%, change +0.70 pp, 95% CI +0.35 to +1.05, z 3.92, p 0.0001

all assigned people, 115,000 per arm
intention to treat: 10.65% -> 11.01%, change +0.36 pp, 95% CI +0.10 to +0.61, z 2.74, p 0.0061
```

| What the rule asks | Control | Treatment | 95% interval of the change | Must be | |
|---|---:|---:|---|---|---|
| Ordered within 24 h | 12,252 (60.0%) | 12,661 (61.7%) | +0.76 to +2.65 pp | above 0 | **Yes** |
| Cancelled within 48 h | 613 (3.00%) | 636 (3.10%) | −0.24 to +0.43 pp | below +0.7 | **Yes** |
| Crash or freeze within 24 h | 92 (0.45%) | 101 (0.49%) | −0.09 to +0.17 pp | below +0.3 | **Yes**, see below |
| p90 from tap to usable | 1,093 ms | 1,126 ms | +6 to +58 ms | below +100 | **Yes** |

**What about crashes that nobody reported?** The phone sends a crash at its next start. In control 1,021 people did not start the app again, and in treatment 1,026. Equal shares prove nothing, because more of these people could have crashed in one arm. If only 25 more people in treatment had crashed without our knowing, the upper end would be above 0.3. And a finished order is no proof of health either: the app can freeze on the confirmation screen, or crash an hour later without a network.

So the guardrail needs a record that does not depend on the next start. For this example, assume that Kirana Cart has one: an independent, validated record of crashes and freezes that covers the whole 24 hours, also offline and after the checkout, for every account except 9 in treatment and 8 in control. Among the accounts that it covers, it found nobody beyond the 101 and the 92. Now count the gaps as badly as possible: all 9 in treatment as harmed, none of the 8 in control. That is the line "gaps as harm": +0.09 points, from −0.05 to +0.22, still below 0.3.

**Without such coverage, the answer would be: keep the old page.** Not because it is known to be harmful, but because it was not shown to be safe.

Both conditions are met: the rule says **ship**. (How the interval for the p90 is calculated is shown under [speed experiments](#speed-experiments).)

Look at the last row. The page *is* slower; the whole interval lies above zero. It stays within what the team accepted in advance, so it does not block. It goes into the report, with a task to improve it. A guardrail that holds is not the same as good news.

The watched number: revenue per person went from ₹312 to ₹318, with an interval from −₹0.7 to +₹12.7. So a small loss remains possible, and a gain is not established.

And the planned gain of 1.5? The interval contains it, along with 0.8 and 2.6. The team can say that the page helps. It cannot say that it helps by at least 1.5, and the rule did not ask for that.

**3. Does it make sense?** The team looked at the groups by the week of their first tap:

| Week | Control | Treatment | Change |
|---|---:|---:|---:|
| 1 | 3,630 of 5,990 (60.6%) | 3,732 of 6,010 (62.1%) | +1.5 |
| 2 | 2,693 of 4,480 (60.1%) | 2,793 of 4,520 (61.8%) | +1.7 |
| 3 | 2,236 of 3,750 (59.6%) | 2,306 of 3,750 (61.5%) | +1.9 |
| 4 | 1,929 of 3,260 (59.2%) | 2,004 of 3,280 (61.1%) | +1.9 |
| 5 | 1,764 of 2,940 (60.0%) | 1,826 of 2,960 (61.7%) | +1.7 |

No single week is significant alone; each interval is at least 3.4 points wide. That is expected, since a fifth of the people cannot answer the question that needs all of them. The table shows that no single week made the result, for example a week with an outage.

It does *not* show whether the page keeps working when people know it. Everyone here is counted at their *first* visit. New things can attract people just because they are new, the **novelty effect**, and regular users can be slowed down at first, the **primacy effect**. To see that, follow the same people: compare all accounts of week 1, treatment against control, in their second, third and fourth week after the first tap. Kirana Cart put that into the report as an open question.

### The decision, in writing

```text
DECISION     Ship the one-page checkout.                      14 Aug 2026, Neha and Imran
RULE         1. Orders within 24 h: 60.0 % → 61.7 %, +1.7 pp, interval +0.8 to +2.6: above 0.
             2. Cancelled: up to +0.43 (limit 0.7). Crash or freeze: up to +0.17,
                with gaps as harm +0.22 (limit 0.3). p90: up to +58 ms (limit 100). All hold.
DATA         40,940 people, 6 Jul to 9 Aug, arm sizes sound (p = 0.62). Ramp left out.
ALSO SEEN    The page is about 32 ms slower at p90: task CART-812. Revenue per person ₹312 → ₹318,
             interval −0.7 to +12.7: a small loss remains possible; a gain is not established.
WE DO NOT    know whether it stays this good in later visits or in the main festival season, or
KNOW         for people who refused analytics. We cannot say that the gain is at least 1.5.
             The crash guardrail rests on the independent 24-hour record; it has 17 gaps.
HISTORY      First attempt (8 Jun) thrown away: exposure recorded too late in one arm.
NEXT         Released to everybody on 17 Aug, then watched for two weeks. These are festival
             weeks: compare them with last year, not with July. Old code deleted by 15 Oct.
```

When you plan with the result, take less than 1.7. Among tests that *win*, those that had luck on their side are over-represented. This is the **winner's curse**. You can watch it happen: give the page a true effect of 1.5 points, run the test many times, and average the lift of the *significant* runs only.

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


for n in (3_000, 6_000, 20_000):
    power, average = simulate(n)
    print(f"{n:>6} per arm: found in {power:.0%} of runs, average reported lift {average:.2f} pp (truth 1.50)")
```

```text
  3000 per arm: found in 22% of runs, average reported lift 3.17 pp (truth 1.50)
  6000 per arm: found in 40% of runs, average reported lift 2.38 pp (truth 1.50)
 20000 per arm: found in 87% of runs, average reported lift 1.61 pp (truth 1.50)
```

With enough people, the exaggeration is small, 1.61 for a true 1.50. With 3,000 per arm, only 22% of the tests succeed, and those that do report twice the truth. An experiment that is too small is not "a quick hint". It is mostly silent, and when it speaks, it exaggerates.

### Three endings in which the old page stays

The same rule covers them all. What differs is what you write into the report.

![Four intervals. Ship lies above zero. No gain of the hoped size contains zero and stays below 1.5. Could not tell contains both. Harmful lies below zero](assets/31-outcomes.svg)

**No gain of the hoped size.** 12,252 of 20,420 against 12,340 of 20,520: +0.14 points, from −0.81 to +1.09. The interval contains zero, so the old page stays. It also ends below +1.5, so the gain that the team had hoped for is ruled out. This is a real answer. It is not proof of "no effect": a loss of half a point would fit as well. Delete the new page, and write down what you tried. Such a result from a test with enough people saves you years of maintaining something that does not help.

**Could not tell.** Suppose there had only been 6,000 people per arm: 3,600 against 3,690. +1.5 points, from −0.25 to +3.25. The interval contains zero and also +1.5 and more. The old page stays, and you know little more than before. Write "we could not tell". Then decide once: is it worth running a *new*, larger test, or is the time better spent on a bolder idea? The calculation in section 4 usually prevents this ending.

**A win with a broken guardrail.** Orders +1.7 points, but 759 people cancelled instead of 636: 3.0% → 3.7%, an interval from +0.35 to +1.05 against a limit of +0.7. Everyone will argue that 1.7 is more than 0.7. The rule was made for this moment, and it says no. Look for the reason. Perhaps people overlook the delivery time, which used to have its own screen, and notice it only in the confirmation. Show the time next to the Pay button, and test that version. If the team truly believes that the limit was wrong, it may change it, openly and with a reason, for the *next* test. A guardrail can also fail because its interval is too *wide*. That means "not shown to be safe", and not "harmful". The decision is the same, and the report says which it was.

And one ending without a drawing: **the check of the data fails.** Then there is no result, however good the numbers look.

### Cleaning up

The experiment is not over when the decision is made. While both checkouts exist, each change must be made twice and tested twice.

1. **Release.** On the server, replace the live run by `Finished("one_page_checkout", "opc-2026-07-06", "one_page", 590)`. A phone with version 5.9 or newer shows the one page to everybody, also to people who never took part, as soon as a session begins with this config. The first session after 17 August often still begins with the saved, older one, and may even record an exposure. That does no harm, because the period of the analysis is over. The kill switch still works, since the old checkout is still in the app.
2. **Watch for two weeks**, counted from the day on which most active phones have the new config, as after any full release ([25](25-best-practices-and-design-process.md#team-conventions)).
3. **Delete.** In the next version, delete `ThreeStepCheckout`, its tests, its strings, the `when` and the entry in `Experiments`. A nightly test that fails when `expiresOn` has passed makes sure that somebody does it. *This* kill switch goes too, since there is nothing left to switch back to. The permanent one, "ordering is paused, please try again later", stays.
4. **Leave the `Finished` record** on the server as long as any supported version contains the experiment. Without it, a new installation of such a version shows *its* default, the old checkout, and a phone that still has the live run refuses every later config.
5. **Keep the report** where the next team finds it. In a year somebody will suggest three screens.

If the new page *loses*, end the run with `arm = "three_step"` on the same day. A phone shows the losing page until it hears of this at a new session, so use the kill switch as well. Delete the other package in the next version. This is harder, because somebody was proud of it. A test that prevented a bad release did its job.

> **A first reading can stop here.** You can state a hypothesis, choose the numbers, size the whole rule, assign people, build both arms, check the data, and read a result without fooling yourself. The [checklist](#-before-you-launch-checklist) puts it on one page. Try exercises 1 to 5. Before your first real launch, read [consent](#consent-children-and-the-law) and [events that arrive late](#events-arrive-late-twice-or-never) in section 9. The rest is for your second visit.

---

## 9 · What is special about apps

A website changes for everybody at the next page load. An app is a copy on somebody's phone. Most differences between web and app experiments follow from this.

### Old versions stay in the field

On the day version 5.9 is released, almost nobody has it. After a week some do; some people will never update. An experiment that exists only in 5.9 can use only people on 5.9. This has three consequences.

**Compare only within versions that contain both arms.** Put the lowest version code into the assignment (`minVersionCode`), and compare the arms per version when you check their sizes. The classic mistake is "treatment = version 5.9, control = everybody else". That compares people who update with people who do not. Updaters have newer phones, more free storage and more interest in your app, and they were different before you changed anything.

**Ship both arms in the same build, first.** Release 5.9 with the experiment switched off. Let the staged rollout finish, or at least reach enough people. Then start the experiment from the server. The two steps answer separate questions: "is this build sound?" and "is this page better?"

**Plan with the people on the new version.** If 40% of your customers have it after two weeks, expect far fewer people than the dashboard shows. Look up how many *qualifying* people tapped the button; frequent customers update sooner, so it will not be exactly 40%. And the result describes those people. In the end, most customers will be on that version or a later one, so this is usually acceptable. Say it in the report.

### Why Play's staged rollout is not the comparison

Google picks the devices for a rollout at random. So why can you not compare "got the update" with "did not"? Because you cannot see who was *offered* it. You see who *installed* it, which is a choice of person and phone. A fair comparison would use everyone offered against everyone not offered, and Play does not give you that list. So:

- use the staged rollout to catch disasters,
- compare arms *inside* the new version,
- never announce a small gain or loss from "new version against old version".

The same thought applies when you compare crash rates between versions. Early updaters are not typical. If the new version happens to go first to a phone model that crashes three times as often, the rate triples without any new fault. Halt anyway, and then compare like with like: the same models and Android versions, and the crash reports themselves.

If the thing you want to test is the *build itself*, for example another compiler option, you cannot switch it at run time. Then ship two builds with the same content to random groups if your distribution allows it, or accept a before-and-after comparison with care and call it that.

### Events arrive late, twice, or never

A phone stores events and sends them when it suits the battery and the network. Some arrive days later. Some never do: the app is uninstalled, the storage is cleared, a blocker is active.

- **A lost exposure** removes a person. If this hits both arms alike, by pure chance, the test gets weaker, and not wrong.
- **A lost order** turns a buyer into a non-buyer. Even if both arms lose 10% of their orders, the measured lift shrinks with them, from 1.7 points to 1.5. So take orders from the server.
- **Losses that differ between the arms** make the result wrong. An arm that crashes, or uses more memory and gets killed, loses its worst events. The size check finds many of these cases, and a second source finds more.
- **People who never come back.** A crash is reported at the next start, so theirs is missing. Equal shares in both arms do not help. You need a record that does not depend on the next start, and must count its gaps as harm, as in section 8.
- **Wait before you read.** Look at how long your events usually take. Kirana Cart waits two days after the last 48 hours have ended.
- **Remove duplicates** with the event id, and prefer the server's time, as sections 5 and 8 show.

Whatever is worth money should be counted on the server.

### Consent, children and the law

This is general information and not legal advice; ask a lawyer about your case.

An experiment uses personal data in two places: the id used for the draw, and the events used for the result. Treat them separately. The *assignment* can be calculated on the phone without sending anything. The *measurement* sends data.

**India.** The Digital Personal Data Protection Act, 2023 asks for consent that is free, specific, informed, unconditional and unambiguous, given by a clear action, with a notice in plain language, unless one of the law's other permitted uses applies. Withdrawing must be as easy as giving. The Act starts in phases. The sections on notice, consent and children begin eighteen months after the notification of 13 November 2025, which is in mid-May 2027 ([Gazette, G.S.R. 843(E)](https://www.meity.gov.in/static/uploads/2025/11/c56ceae6c383460ca69577428d36828b.pdf), [the Act](https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf)). What you build today will still be in use then, so build for it now.

**Children.** Under the Act, a child is anyone below 18. Section 9 asks for a parent's verifiable consent, forbids processing that is likely to harm a child's well-being, and forbids tracking or behavioural monitoring of children and advertising targeted at them. The Rules exempt some purposes from the consent and tracking parts. Behavioural analytics of children for an experiment is therefore a question for your lawyer *before* you build. The safe default is to leave known children out. Google Play has rules of its own for apps for children ([18](18-security-and-privacy.md)).

**European Union.** Two rules meet. The GDPR needs a legal ground for processing personal data. The ePrivacy Directive, article 5(3), asks for consent before you store or read information on a person's device, unless it is needed to transmit a message or strictly necessary for the service they asked for. Each country has its own version of this rule, and some allow narrow kinds of audience measurement. It covers apps, not only cookies ([EDPB guidelines](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines/guidelines-22023-technical-scope-art-53-eprivacy-directive_en)). A proposal to relax it, the "Digital Omnibus", still awaited a committee decision in the European Parliament when this was checked ([procedure file](https://oeil.europarl.europa.eu/oeil/en/procedure-file?reference=2025/0360(COD))), so the old rule applies.

**What this means for the test:**

- People without consent get a working app, the old checkout, and no event. In the code of section 3, `mayTakePart` is false for them, so they are never drawn.
- Ask *before* the draw. Somebody who agrees later starts in the next session, and has seen only the old version until then. If you showed the new page first and asked afterwards, the page could influence who agrees, and the arms would contain different kinds of people.
- Sending nothing yourself is not enough. A library such as Firebase Analytics collects by itself unless you switch it off, as in section 6.
- The result is fair for people who agreed. People who refused may behave differently, so name this limit in the report.
- Say in your privacy notice that you compare versions of the app. Do not record more than the test needs, and delete raw data when the report is written.

### Speed experiments

Does a new image library make the feed faster? Speed can be A/B tested, with three differences.

**Use percentiles.** If 88 openings take 500 ms and 12 take 6 seconds, the average is 1,160 ms, a time that nobody experienced. The **median** (p50) is 500 ms and describes the typical opening. The p90 is 6 seconds and shows the bad ones, where people give up. A change often leaves the median alone and moves the p90.

**Calculate by person.** One person on a slow phone contributes 40 openings, all slow. They are not 40 independent facts. The SE formula from section 4 does not work for a percentile, but there is a method that needs no formula, the **bootstrap**. Pretend that your sample is the whole world. Draw a new sample of *persons* from it, with repetition, together with all their openings, and calculate the p90. Do it 1,000 times. The middle 95% of the answers are your interval.

```python
# p90.py
import random
from math import inf, ceil

random.seed(5)


def measure(people, slower_by):
    """Milliseconds until the checkout is usable: a list of openings for each person."""
    data = []
    for _ in range(people):
        phone = random.lognormvariate(6.45, 0.35)          # slow and fast phones
        openings = [phone * random.lognormvariate(0, 0.25) + slower_by
                    for _ in range(random.choice([1, 1, 1, 2, 4]))]
        data.append([ms if ms < 3_000 else inf for ms in openings])   # gave up waiting
    return data


def p90(people):
    times = sorted(ms for person in people for ms in person)
    return times[ceil(0.9 * len(times)) - 1]               # 90% of openings are this fast or faster


N = 6_800
control, treatment = measure(N, 0), measure(N, 25)
gave_up = [sum(ms == inf for person in arm for ms in person) for arm in (control, treatment)]
print(f"p90 {p90(control):.0f} -> {p90(treatment):.0f} ms, never usable: {gave_up[0]} and {gave_up[1]} openings")

diffs = sorted(                                            # draw whole PEOPLE, not single openings
    p90(random.choices(treatment, k=N)) - p90(random.choices(control, k=N))
    for _ in range(1_000))
print(f"p90 change {p90(treatment) - p90(control):+.0f} ms, 95% CI {diffs[25]:+.0f} to {diffs[974]:+.0f}")
```

```text
p90 1093 -> 1126 ms, never usable: 1 and 2 openings
p90 change +32 ms, 95% CI +6 to +58
```

The times are made up by the script. They stand for the third of the accounts, about 6,800 per arm, for whom Kirana Cart measured the checkout. A separate draw chose them, so the choice has nothing to do with the arm. The script made the treatment 25 ms slower for everyone. The measured change of the p90 is 32 ms (the two values above are rounded), and the interval, +6 to +58, contains the true value. Tools define a percentile in slightly different ways; use the same one for both arms.

**Watch who is missing.** A person who gives up never produces a "finished loading" time. If the slow arm makes more people leave, its *measured* times can look better. The script therefore counts an opening that never finished as endless. The p90 stays meaningful as long as clearly fewer than 10% are endless. If the p90 of an arm, or the upper end of the interval, comes out as endless, the guardrail does not hold. Report the number of endless openings as well.

Benchmarks in the lab ([14](14-performance-and-memory.md#benchmarking)) tell you whether the code is faster. The experiment tells you whether people notice.

### When the server and the app must agree

Suppose the one-page checkout also needs a different price summary from the server. If the app thinks "one page" and the server thinks "three screens", the person sees a broken mixture, and your data has two truths. There must be **one authority**:

- **The server decides** and sends the answer along with the config or the response. The app shows what it is told, and sends the variant back with each request, for example in a header. This is the usual choice when the server takes part. Old cached answers are the weak point, so the answer needs a version.
- **Both calculate**, with the same hash, salt, id and config. This works offline. It needs the shared test vectors from section 3, and it breaks when one of them has a newer config.

The server should treat a variant sent by the app as a claim. It may *record* the claim. It must not give a discount because of it, since anyone can change a header.

---

## 10 · Deeper statistics

These parts do not depend on each other. Take the one you need.

### Looking early without fooling yourself

You have seen that daily looks raise the false alarms from 5% to 27%. Sometimes you still want to look: a large win should ship early, and a hopeless test should end. **Sequential testing** makes looking legal by asking for stronger evidence at each look.

**A few planned looks.** With **group sequential** designs you fix the number of looks beforehand. The last two lines of the simulation used four looks, after each quarter of the people:

| Method | Limit for the z score, up or down, at 25, 50, 75 and 100% of the people | Character |
|---|---|---|
| One look only | –, –, –, 1.96 | The strongest at the end |
| **Pocock** | 2.361 each time | Stops early more easily; harder to win at the end |
| **O'Brien–Fleming** | 4.049, 2.863, 2.337, 2.024 | Stops early only for something dramatic; the end is almost like a normal test |

Both kept the false alarms near 5% (4.8% and 4.7%). O'Brien–Fleming is a good habit for product teams: it costs almost nothing, and it catches the rare huge effect. The general idea is called **alpha spending**: you have 5% to spend on false alarms, and you decide how much each look may use.

Careful with the calendar. These limits are correct only for *equal shares of the information*, here about equal shares of the people whose 24 hours are over. At Kirana Cart, the weeks bring 29, 51, 70, 86 and 100% of them, so weekly looks need other limits, which a program for group sequential designs calculates. Two more things change: the test needs a few more people for the same power, and after an early stop the ordinary 95% interval is no longer right. Use the one that belongs to the method.

**Looking whenever you like.** Other methods give a p-value or an interval that stays correct at *every* moment, called **always valid**. Several commercial tools use one, for example a *mixture sequential probability ratio test* (mSPRT). The price is a wider interval at the same number of people, so it needs longer to find an effect of the size you planned for.

Which one? If a wrong decision is cheap to reverse and you have few people, use one look. If you want a dashboard that everyone watches, buy or build a sequential method, because people *will* look. And note that a test stopped early for a win exaggerates its effect even more than usual.

### CUPED: use what you already knew

Money is noisy mainly because *people* differ. Some spend ₹200 a week and some ₹900, with any checkout. If you know what each person spent *before* the test, you can take that part of the noise away. The method is called **CUPED** (*controlled experiments using pre-experiment data*).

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

₹1 more before goes with ₹0.93 more during. Now correct each person: subtract 0.93 × (their "before" − the overall mean of 550). The first control person had 200, so 260 − 0.93 × (−350) = 585.5, printed as 586.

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

The difference shrinks from 130 to 130 − 0.93 × 100 = **₹37**. The variance within each arm falls from about 60,000 to about 1,000, so a much smaller effect becomes visible. (The script's `variance` divides by n − 1 and not by n, which is usual when the mean itself comes from the sample; with thousands of people it makes no difference.) Eight people prove nothing; they only show the steps. With real data, statistics packages do both steps at once: a regression of the outcome on "arm" and "spend before" gives the adjusted difference together with its standard error.

In real data the gain is smaller. At best, the variance is multiplied by 1 − ρ², where **ρ** (rho) is the correlation between before and during: at 0 a straight line through the points predicts nothing, at 1 it predicts perfectly. With ρ = 0.7 the factor is 0.51, and you need only half the people. Microsoft reported about 50% less variance for queries per user at Bing, and less than 5% for *revenue* per user, because earlier revenue predicted later revenue badly there ([Deng and others, 2013](https://ai.stanford.edu/~ronnyk/2013-02CUPEDImprovingSensitivityOfControlledExperiments.pdf)). Check your ρ before you promise a shorter test.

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

Treating sessions as independent gives **19.5%** false alarms, and nothing in the output warns you. So the rule is: **analyse by the unit you randomised.** For the share of *people* who did something, the simple formula works. For a ratio such as crashes per session, use the **delta method**, which is what `var_by_user` does. Derive it once, with three people:

| | Sessions n | Successful s | Expected at the common rate, 0.5 × n | Surprise, s − 0.5 × n |
|---|---:|---:|---:|---:|
| Asha | 1 | 1 | 0.5 | +0.5 |
| Ravi | 4 | 3 | 2.0 | +1.0 |
| Meera | 3 | 0 | 1.5 | −1.5 |
| Total | 8 | 4 | 4.0 | 0 |

The rate is 4 ÷ 8 = 0.5. (It is *not* the average of the three personal rates, 1, 0.75 and 0. That would be 0.58, an answer to another question, in which Asha's one session counts as much as Ravi's four.) The rate is uncertain because each person brings a *surprise*. There are three surprises, one per person, and not eight facts:

```text
variance of the surprises = (0.5² + 1.0² + 1.5²) ÷ (3 − 1) = 1.75
SE of the mean surprise   = √(1.75 ÷ 3) = 0.76 sessions
SE of the rate            = 0.76 ÷ (8 ÷ 3 sessions per person) = 0.29
eight "independent" ones: = √(0.5 × 0.5 ÷ 8) = 0.18, much too confident
```

Do this for each arm, and combine the two as always. The bootstrap over persons is another way to the same goal, without a formula. With few people the two can differ noticeably; with thousands they agree closely.

This is also why "crash-free *users*" is easier to test than "crash-free *sessions*".

### Many metrics, many variants

Test 20 useless metrics at 5%. If they have nothing to do with each other, the chance that at least one is "significant" is 1 − 0.95²⁰ = 64%. Related metrics give fewer surprises, but still too many. If somebody tells you after a flat test that "at least time on the help page went up, p = 0.03", you know why.

- **One primary metric** needs no correction. That is the main reason for having only one.
- **Several primary metrics or several variants:** use the **Bonferroni correction**, and divide 0.05 by the number of comparisons. It is simple and a little strict. The **Holm** method is less strict and equally safe: sort the p-values, and compare the smallest with 0.05 ÷ 3, the next with 0.05 ÷ 2, the last with 0.05, and stop at the first that fails. With 0.012, 0.020 and 0.30, Holm accepts two and Bonferroni only one. Three new designs against one control means a limit of 0.05 ÷ 3 = 0.0167, and about a third more people *per arm*: for the primary metric of Kirana Cart about 22,200 instead of 16,632, so nearly 89,000 people in four arms. That covers one comparison, without guardrails; for a real plan, simulate again.
- **A long list of secondary metrics:** control the **false discovery rate**, the share of false ones among those you call significant, on average over many such lists (the Benjamini–Hochberg method). Many tools do this for you. Treat what you find there as an idea for the next test.
- **Guardrails** all have to hold. This needs no correction, because it makes a false "ship" rarer. It makes a *true* one rarer as well, which is why section 4 sized the whole rule.

### Segments and Simpson's paradox

"The page did nothing overall, but it worked for women in Pune on Samsung phones!" If you cut the data into 20 pieces, expect about one to be significant by chance. Choose two or three segments before the test (new and returning customers, slow and fast phones), and compare the *effects* between them. "Significant here and not there" is not a difference between here and there. Suppose the gain is +2.5 with an SE of 0.8 for new customers and +1.0 with an SE of 0.6 for others. The question is the gap, 1.5, with an SE of √(0.8² + 0.6²) = 1.0. That is 1.5 standard errors, and shows nothing.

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

- **Shared supply.** Suppose the delivery slots at Kirana Cart were scarce. If the one page helps people to book the 6 p.m. slot faster, control customers find it taken. Control gets worse *because of* the treatment, and the measured gain is larger than what you will see when everyone has the new page. This is why the team checked beforehand that slots were hardly ever full.
- **Contact.** In a chat app, a new voice-message button changes the life of the people who *receive* the messages.
- **Money.** Two arms bid in the same auction or use the same coupon budget.

The remedy is to toss the coin for something larger that contains the interference: a whole **city**, a delivery area, a group of friends. This is **cluster randomisation**. For a shared supply you can also switch a whole city between the versions in time blocks, in random order, called a **switchback**. The unit is then one block in one city, for example 40 cities × 28 days. Blocks must be long enough that the last one no longer influences the next, or the first hours of each block are left out. Both designs leave you with few units, which resemble their neighbours in place and time. Get help from an analyst for your first one.

### Everybody assigned, or only the exposed?

In the five weeks, 115,000 qualifying accounts were drawn into each arm, and about 20,500 of each tapped "Checkout". (The exposures cannot tell you the first number, because people who never tap leave none. It comes from the server, which calculates the draw for every qualifying account and leaves out those from the ramp.) Whom do you compare?

**Everybody drawn**, whether they saw anything or not, is called **intention to treat** (ITT). Each account needs an outcome: 1 if it tapped and had an order within 24 hours of the tap, and otherwise 0. The coin made these groups equal, so the comparison does not depend on who came as far as the checkout. Its weakness is noise. From the script of section 8:

```text
all drawn:      10.65% → 11.01%,  +0.36 pp, interval +0.10 to +0.61,  z = 2.7
tapped only:    60.00% → 61.70%,  +1.70 pp, interval +0.76 to +2.65,  z = 3.5
```

(Treatment has 409 more people with an order. 349 of them are the 1.70 points applied to its 20,520 tappers. The other 60 come from the 100 additional people who happened to tap there. Divided by 115,000, that is 0.30 + 0.05 ≈ 0.36 points. This is arithmetic, and no sign that the page made more people tap.) Both numbers are correct answers, to different questions. ITT does not cure everything: lost orders or arms that influence each other spoil it as well.

**Only the exposed**, also called **triggered analysis**, is stronger. It is valid *only if* the variant cannot influence who is exposed, and both arms record it alike. The tap on "Checkout" qualifies. The size test on the exposed people can show you a fault here; it cannot prove that there is none.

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
for _ in range(N):                                   # prior Beta(1, 1), then add yes and no
    c = random.betavariate(1 + 12_252, 1 + 20_420 - 12_252)
    t = random.betavariate(1 + 12_661, 1 + 20_520 - 12_661)
    lift.append((t - c) * 100)
lift.sort()
worse = [-x for x in lift if x < 0]
print(f"P(one page is better)      {sum(x > 0 for x in lift) / N:.2%}")
print(f"P(better by 1 pp or more)  {sum(x >= 1 for x in lift) / N:.0%}")
print(f"95% credible interval      {lift[int(.025 * N)]:+.2f} to {lift[int(.975 * N)]:+.2f} pp")
print(f"expected loss if we ship   {sum(worse) / N:.5f} pp on average over all cases")
print(f"and if it IS worse, by     {sum(worse) / len(worse):.2f} pp")
```

```text
P(one page is better)      99.97%
P(better by 1 pp or more)  93%
95% credible interval      +0.76 to +2.64 pp
expected loss if we ship   0.00003 pp on average over all cases
and if it IS worse, by     0.12 pp
```

"The page is better with a probability of 99.97%, and by at least one point with 93%." These sentences are easy to use in a meeting. The **expected loss** averages over all cases, and counts the good ones as zero; here it is practically nothing. The last line answers another question: *if* the page is worse after all, it is worse by about 0.12 points.

Be fair to both sides:

- With many people and a neutral prior, the two methods give almost the same range (here +0.76 to +2.64 against +0.76 to +2.65). The choice matters less than the quality of the data.
- The 99.97% depends on the prior. If you believed that most changes bring almost nothing, which experience supports, you would put a prior on the *lift*, centred at zero, and the probability would be lower. A neutral prior is also an assumption.
- "Bayesian tests may be stopped at any time" is half true. The probability remains a correct summary of data and prior. But the rule "stop when it says 95%" still produces many false winners among useless ideas. GrowthBook's documentation says the same about its own method.

Use what your tool offers, and learn how to read it. Do not switch methods after you have seen the result.

### Bandits

A **multi-armed bandit** does not wait for the end. It sends more people to the arm that seems to be winning, and keeps a few in the others, to notice if it was wrong. The name comes from slot machines, "one-armed bandits": which one do you feed?

This suits short-lived choices where learning is not the goal, such as which of five headlines to show for a sale that ends on Sunday. You lose fewer people to bad headlines. It does not suit the checkout. The losing arm gets few people, so its result stays vague. The split changes over time and depends on earlier results, so the formulas of this chapter do not apply to its data; you would have to record each person's chance of getting each arm and correct for it. Outcomes that take days arrive too late to steer. And guardrails are hard to judge. If you need to *know* something, run an A/B test. If you only need to *do* something well for a week, consider a bandit.

---

## 11 · Ethics and dark patterns

An A/B test measures what people *do*. It cannot tell you whether it was good for them. This matters, because the easiest way to raise a conversion rate is to make refusing harder.

Suppose Kirana Cart tests a page with a pre-ticked box, "Add ₹20 donation". Donations rise enormously, p < 0.0001. The test is flawless, and the change is wrong. People paid for something that they did not choose. An optimiser that sees only the primary metric will find such tricks, sooner or later, without anyone planning it.

**In India this is also a legal matter.** The *Guidelines for Prevention and Regulation of Dark Patterns, 2023* were issued by the Central Consumer Protection Authority on 30 November 2023. They define a **dark pattern** as a design that misleads or tricks people into something they did not intend, and forbid it to every platform that systematically offers goods or services in India, to advertisers and to sellers. The annexure names 13; the examples here are our own ([official text](https://www.ccpa.doca.gov.in/files/The%20Guidelines%20for%20Prevention%20and%20Regulation%20of%20Dark%20Patterns,%202023_1732707717.pdf)):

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
| SaaS billing | A free trial of a subscription that turns into payments without notice |
| Rogue malwares | A false virus warning that makes people pay or install something |

The one-page checkout has to be judged by this list too. Are the delivery fee and the total visible *before* the Pay button? If a shorter page hides a fee that used to have its own screen, higher orders are not a success. That is one reason why the team chose cancellations as a guardrail. In June 2025 the same authority advised all e-commerce platforms to audit themselves for dark patterns within three months ([press release](https://pib.gov.in/Pressreleaseshare.aspx?PRID=2146813)). An experiment that is about to ship is a good moment for such an audit.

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
| "It became significant on day 5, so we can stop." | With daily looks over five weeks, 27% of the useless changes become significant at some point. |
| "51.75 to 48.25 is close enough to half." | With 12,000 people a fair split does this about once in 8,000 times. Look for a fault before you look at the result. |
| "More data repairs a biased test." | It makes the wrong answer more precise. |
| "The groups must be 50/50." | Any fixed split is valid. The SE is √(V/n₁ + V/n₂), so an even split needs the fewest people in total if both arms vary alike. 90/10 needs almost three times as many. |
| "Random groups are identical." | They are alike *on average*. What remains is chance, and the interval includes it. |
| "A staged rollout is an A/B test." | It has no matching control group. |
| "80% power means an 80% chance to ship." | Only for the primary metric. Each guardrail must hold as well. Calculate the whole rule. |
| "The gain must be at least the MDE." | The MDE sizes the test. The bar for shipping is what the rule says, here "above 0". |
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
   **A.** At the moment when the paths divide, in both arms at the same place, written to disk before anything of the variant loads. If I log at assignment, I count people who could not be affected, and the effect is diluted. If I log after the new screen has loaded, people who gave up are missing in one arm only, and the result is biased. It carries the run, the account, the version and the time of the tap, and an id that makes repeats harmless. The analysis uses the first one per person. My test for the placement: could the change influence whether this event is sent?

5. **`[Senior]` How do you determine the sample size?**
   **A.** I need today's rate, the gain I plan for, and the two error rates. The arms must be 2.8 standard errors apart: 1.96 for 5% false alarms and 0.84 for 80% power. This gives about 16 × p(1 − p) ÷ d² per arm, with d as an absolute difference. For 60% and 1.5 points that is about 17,000. But this is only the power of the primary metric. Each guardrail has to be ruled out up to its limit and needs its own number, and all must succeed together. So I simulate the whole procedure. In our case the four final checks passed in 77% of the tests with 17,000 people per arm. With 20,000, and daily stops for harm included, it was 84%, assuming complete data and no emergency stop. A guardrail that would need far more people, such as revenue, I only watch, if the business accepts the uncertainty. Then I look at how many *new* people arrive each week, because later weeks bring more and more of the same ones, and round up to whole weeks. If the answer is a year, I do not run the test.

6. **`[Senior]` The product manager wants to stop on day 9 because p is 0.03.**
   **A.** That p-value is valid for one look on the planned day. With a look each day, a useless change becomes significant at some point in more than a quarter of the cases. I would show our simulation and not argue. If the team wants to stop early, we plan it: a few looks with O'Brien–Fleming limits calculated for the share of people at each look, or a tool with always-valid intervals. For harm we look daily, with a high limit such as z > 3.

7. **`[Senior]` Your arms have 6,210 and 5,790 users. What do you do?**
   **A.** Chi-square is 14.7, about one in 8,000 for a fair split. So this is a sample ratio mismatch. It is rare enough that I do not read the result until I know the reason. I compare with a second source, such as the server's log of taps, which can prove what the test only suggests, and count different accounts at each step: assigned, tapped, recorded. Even assignment alone does not name the cause. I look for losses, such as an exposure logged later in one arm or a version that lacks an arm, for duplicates, and for an effect of the variant on who gets there. In our case the server's log showed that one arm had lost people who gave up. So we repaired the gate and started again with a new salt. Reweighting would not have helped, because those people were not like the others.

8. **`[Senior]` The primary metric won, and one guardrail got worse. Do you ship?**
   **A.** I look at the rule we wrote. A guardrail has a margin, and the question is whether the interval rules out harm beyond it. If it does not, we do not ship. If the interval shows harm, we look for the cause and test a repaired version. If it is only too wide, the test was too small for this guardrail, and I say "not shown to be safe". If it is slower but clearly inside the limit, we ship and report the cost.

9. **`[Senior]` How do you avoid flicker, and what about process death?**
   **A.** I load the stored config at start and freeze the answers in a snapshot for the session. The layout is decided at the tap and passed in the navigation route, so it is known before the first composition, and Android restores it after process death. The restored screen matches what the person had typed into. On a start screen, both arms show the same neutral placeholder until the snapshot exists, never the control. Only the kill switch is read live.

10. **`[Senior]` Our crash rate per session went up in the treatment, p = 0.01. Do you believe it?**
    **A.** Not yet. First, was it calculated by session although we randomised people? Sessions of one person resemble each other, and then the false alarms can be several times higher than 5%. I would recalculate per person or with the delta method. Second, the bottom of the ratio may have moved. Third, I check the sizes of the arms by version. If it is still there, I treat it as real and stop, because with harm I prefer a false alarm.

11. **`[Staff]` We have 5,000 weekly users. How should we experiment?**
    **A.** I calculate what we can see. With 2,500 per arm in one week and a 20% rate, that is 2.8 × √(2 × 0.16 ÷ 2,500), about 3.2 points, or a relative change of 16%. So we test only bold changes, on frequent events near the change, with CUPED where the past predicts the future, and we run few tests for longer. For the rest: usability sessions, repairs without a test, staged rollouts with limits for harm. An underpowered test is worse than none, because the wins it reports are exaggerated.

12. **`[Staff]` Design an experimentation platform for 30 teams and an app with 20 million users.**
    **A.** I start with what must be impossible to get wrong. Assignment is a deterministic hash with a salt per experiment, the same library on Android, iOS and server, with shared test vectors. Configs are stored on the phone and never block the start. A download is accepted as a whole or not at all, and within a run only the ramp may grow. Experiments are typed in code with an owner and an end date, and an unknown arm switches the whole experiment off. Only people with consent are drawn. Exposure goes through one gate that writes to disk first, for the person and the permission of the tap. Layers exist for tests that touch the same screen; everything else overlaps, and a small global holdout measures the sum. In analysis, the size check blocks the result page. Metrics have one definition and are calculated per person, with a fixed reading day or sequential intervals. A planning page simulates the whole decision rule before the start. Guardrails such as crashes, ANRs and start-up time are attached to each test automatically. Around it: a page with hypothesis and rule before the start, a review for ethics and privacy, and a nightly test that fails on expired flags. I would buy the statistics and the config delivery if I could, and own the metric definitions.

13. **`[Staff]` The sum of our winning tests is +20%, and the business grew by 5%. Why?**
    **A.** Several reasons can work together. Winners are exaggerated, because lucky ones are over-represented. Some wins are false: if one idea in ten is good, about a fifth of the winners are. Effects overlap, or fade as novelty wears off. Arms took customers or slots from each other. Tests covered only some users or versions. And the market moved. I would measure it with a holdout for half a year, repeat the largest wins, and plan with the lower half of the intervals.

---

## ✅ Before-you-launch checklist

**On paper**
- [ ] 🔴 The hypothesis names a reason, a change, a metric and the people. The planned gain is written next to it.
- [ ] 🔴 There is one primary metric, per person, with the same time window for everyone.
- [ ] 🔴 Each blocking guardrail has a source, a time window and a limit. If the possible harm is unacceptable, the guardrail stays, whatever it costs. Only what everyone agrees to leave uncertain is watched.
- [ ] 🔴 One rule with two answers: ship, or keep the old version. Stopping for harm has its own limit and a name.
- [ ] 🔴 People per arm calculated from an *absolute* effect, and the chance to ship calculated for *everything* that must go right.
- [ ] 🔴 Weeks counted with *new, qualifying* people; whole weeks; festivals avoided or named in the report.
- [ ] 🟠 No other test on the same screen, or both are in one layer.
- [ ] 🔴 Nobody is deceived or endangered in either arm. Consent and children are considered.

**In the code**
- [ ] 🔴 The unit fits the feature; a change of account makes a new draw.
- [ ] 🔴 Own run id as salt; separate draws for ramp and arm; the test vectors pass on app and server.
- [ ] 🔴 "Not enrolled" is different from "control", and is never counted.
- [ ] 🔴 The answer is fixed for the session; an open checkout gets its layout, account and consent revision back after process death; no flicker.
- [ ] 🔴 Exposure at the fork, at the same place in both arms, on disk before anything loads, with run, account, version and time. A full disk and a change of person or consent during the write were tried.
- [ ] 🔴 A broken download changes nothing: neither the running experiment nor the saved config.
- [ ] 🔴 Kill switch read live, and tried once. Everyone on call knows how to end the run on the server.
- [ ] 🟠 Both arms have the same tests. Forced variants exist only in internal builds and are never counted.
- [ ] 🟠 Lowest version code set; the variant is recorded in crash reports.
- [ ] 🟠 Owner and end date; the nightly test for expired flags is on.

**Before you read the result**
- [ ] 🔴 It is the agreed day, and late events have arrived.
- [ ] 🔴 The arm sizes pass the check at p ≥ 0.001, nobody is in two arms, and a second source agrees.
- [ ] 🔴 An independent, validated record covers the whole window of the crash guardrail, and the guardrail holds with every gap in treatment counted as harm. Without such a record: keep the old version.
- [ ] 🔴 People from the ramp are treated as the plan says.
- [ ] 🔴 Read in this order: data, the rule, then curiosity.
- [ ] 🟠 The decision is written down with interval, limits and what you do not know.
- [ ] 🟠 A date for deleting the losing arm.

---

## Exercises

Exercises 1 to 5 need only the first reading.

**1.** A food app changes its search on Monday. In the following week, 22% of the searches lead to an order, up from 20% the week before. Name three explanations other than the new search, and say what you would do instead.

<details>
<summary>Answer</summary>

For example: a holiday or rain; a campaign or a discount; a new restaurant chain in the app; a payment outage in the week before; or the new version was installed first by the keenest customers. "Searches" is also not "people": if the new search makes people search less often before they order, the rate rises for that reason alone.

Instead: draw accounts at random, half with the new search and half with the old, in the same weeks. Count *people who opened the search field at least once*, which happens before the versions differ, and the share of them who ordered within a fixed time.

</details>

**2.** A sign-up screen converts 20% of the installations that see it. You want to notice a relative rise of 10%. How many installations do you need per arm? The app has 3,000 new installations a week, and all of them see the screen. How long will it take? What is the right unit?

<details>
<summary>Answer</summary>

A relative rise of 10% is 0.02 absolute, from 20% to 22%. n ≈ 16 × 0.20 × 0.80 ÷ 0.02² = 2.56 ÷ 0.0004 = **6,400 per arm**, 12,800 together. At 3,000 a week that is 4.3 weeks, so **five whole weeks**. Here each week brings new faces by definition, so nothing has to be subtracted.

The unit is the installation, because there is no account yet. The config must be available at the first start: shipped in the app, or fetched with a short time limit that is the same for both arms.

If you had used 0.10 as the effect, you would have got 256 people per arm. That is the number for a rise from 20% to 30%.

</details>

**3.** An experiment ends with 2,000 people per arm. Control: 400 converted. Treatment: 440. Calculate the difference, the standard error and the 95% interval by hand. The planned gain was 2 points, and the rule was "ship if the interval lies above 0". What do you decide, and what do you write?

<details>
<summary>Answer</summary>

20.0% and 22.0%, a difference of 2.0 points.

SE = √(0.20 × 0.80/2,000 + 0.22 × 0.78/2,000) = √(0.0000800 + 0.0000858) = √0.0001658 = 0.0129, or 1.29 points.

Interval: 2.0 ± 1.96 × 1.29 = 2.0 ± 2.5, from **−0.5 to +4.5**. It contains 0, so the old version stays. It also contains +2, so write "we could not tell", and not "no effect". Exercise 2 shows that 6,400 per arm would have been needed. With 2,000 the test was too small from the start.

</details>

**4.** The treatment logs its exposure in `LaunchedEffect(Unit)` inside the new screen, after a loading spinner that waits for the recommendations. Control logs it in `onClick`. The split is 50/50, and the counts are 25,300 for control and 24,700 for treatment. Is this a problem? Calculate.

<details>
<summary>Answer</summary>

We expect 25,000 each. Chi-square = 300² ÷ 25,000 + 300² ÷ 25,000 = 3.6 + 3.6 = **7.2**. For two arms p is about 0.007. That is above the strict alarm limit of 0.001 (chi-square 10.83), so an automatic check would stay silent.

It is still a problem, because you can see the mistake in the code. People who leave during the spinner are missing in one arm only. The check finds many faults, not all of them. Log at the tap in both arms, and start again with a new salt.

</details>

**5.** Write the decision for another app. Its rule has the same two conditions as the one in section 2, but only one guardrail: people who saw a crash, limit +0.2 points. There were 17,500 people per arm. Primary metric +1.4 points, interval +0.4 to +2.4. Crashes: 0.30% → 0.41%, interval −0.01 to +0.23 points. Somebody says: "The crash increase isn't significant, let's ship."

<details>
<summary>Answer</summary>

Condition 1 is met, since the interval is above 0. Condition 2 is **not**: the upper end, 0.23, is above the limit of 0.2, so harm greater than the limit is still possible. That the interval contains 0 only means that harm is not *proved*.

Decision: keep the old version. Look at the crash reports of the treatment arm; a third more people with a crash is worth looking for. Repair, and run again with enough people to bring the interval of the crash rate below the limit. The colleague has mixed up "no proof of harm" and "proof of no harm".

</details>

**6.** Your colleague's code is `val inTreatment = accountId.hashCode() % 100 < rampPercent`. Find at least four faults.

<details>
<summary>Answer</summary>

1. There is no salt. The same people are in the treatment of every experiment.
2. `hashCode()` can be negative, and in Kotlin `-37 % 100` is `-37`, which is below any ramp. Everyone with a negative hash is in the treatment, even at a ramp of 1%. Depending on the ids, that can be about half of all people.
3. One draw is used for ramp and arm. When the ramp grows, people move from control to treatment, and the split changes over time.
4. `String.hashCode()` spreads similar ids badly, and another platform may not have the same function.
5. A Boolean has no third value for "not taking part". Unless something before this line has sorted them out, people without a config, without consent or on old versions silently count as control.
6. With 100 buckets you cannot make steps smaller than 1%.

</details>

**7.** A test of a new home screen shows more openings of the checkout in the treatment: 18,900 against 17,500, with 100,000 assigned to each arm. Of those who opened the checkout, 58% ordered in the treatment and 60% in control. Is the new home screen worse?

<details>
<summary>Answer</summary>

You must not compare the exposed people here. The change itself influences who opens the checkout, so the two groups are different kinds of people. The additional 1,400 are probably less determined.

Compare everybody assigned. Treatment: 0.58 × 18,900 = 10,962 of 100,000, that is 10.96%. Control: 0.60 × 17,500 = 10,500, that is 10.50%. The difference is +0.46 points. SE = √(0.1096 × 0.8904/100,000 + 0.105 × 0.895/100,000) = 0.00138, so the interval goes from about +0.19 to +0.73. The home screen is *better*. The lower rate among those who opened the checkout is a ratio whose bottom has moved.

</details>

**8.** Change `peeking.py` so that everyone may look daily but stops only for |z| > 3, up or down. What do you expect for the false alarms? Then run it.

<details>
<summary>How to check</summary>

Add `print(share(daily, lambda i, z: abs(z) > 3))`. A single look at |z| > 3 gives 0.27% false alarms. With 35 looks that resemble each other, expect several times that, but far less than 35 × 0.27% = 9.5%, because neighbouring days share most of their people. With the seed above it printed **2.3%**, about twice the 1.1% for harm alone, which looks in one direction only. A constant high limit is a crude sequential test. It protects you well, and costs power: a real effect must reach 3 standard errors instead of 1.96.

</details>

**9.** An app wants a guardrail for uninstalls within seven days. Today's rate is 2%, the limit is +0.4 points, and the test has 10,000 people per arm. No harm is expected. How probable is it that a harmless change passes? How many people would give 80%?

<details>
<summary>Answer</summary>

SE = √(2 × 0.02 × 0.98 ÷ 10,000) = 0.00198, or 0.198 points. The upper end of the interval is the measured difference + 1.96 × 0.198 = difference + 0.388. So the guardrail holds only if the measured difference is below 0.4 − 0.388 = 0.012 points. For a harmless change, the measured differences form a bell curve around 0. The border lies 0.012 ÷ 0.198 = 0.06 standard errors to the right of the middle, so a little more than half of the curve is below it: `NormalDist().cdf(0.06)` gives about **52%**.

For 80%: n ≈ 15.7 × 0.02 × 0.98 ÷ 0.004² = 0.3077 ÷ 0.000016 ≈ **19,200 per arm**. With 10,000 people you have three choices: get more people, choose a wider limit that you can defend, or only watch uninstalls, if the business can live with not knowing. If it cannot, do not ship on this test. And add seven days to the waiting time before you read.

</details>

**10.** Three new onboarding designs are tested against the old one. The p-values against control are 0.030, 0.014 and 0.020. Which count as significant at 5% without a correction, with Bonferroni, and with Holm? What does the correction cost?

<details>
<summary>Answer</summary>

Without: all three, but the chance of at least one false alarm is then higher than 5%. Bonferroni: the limit is 0.05 ÷ 3 = 0.0167, so only 0.014. Holm: sort them. 0.014 is below 0.0167, 0.020 is below 0.05 ÷ 2 = 0.025, and 0.030 is below 0.05, so all three.

The cost is people. Each comparison needs about a third more per arm, and there are four arms and not two. With the numbers of Kirana Cart and Bonferroni, one comparison of the primary metric needs about 22,200 per arm instead of 16,632, so nearly 89,000 people in four arms. That still leaves out the guardrails, and it does not promise that *all* good designs are found. Often it is better to choose the best design with user interviews and test only that one.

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
| **Confidence interval (95%)** | A range calculated in such a way that 95% of such ranges contain the true effect |
| **Confounder** | Something that changes along with your change and also influences the result |
| **CUPED** | Using data from before the test to remove differences between people |
| **Guardrail, limit (margin)** | A metric that must not get worse; the most harm you would accept |
| **Holdout** | A group kept from all new things for a time, to measure their sum |
| **Intention to treat (ITT)** | Comparing everybody as assigned, whatever they saw |
| **Interference (violated SUTVA)** | One person's arm influences another person's outcome |
| **Layer** | A shared draw that keeps several experiments apart |
| **Minimum detectable effect (MDE)** | The smallest true effect that the test finds with the chosen power; you set it to the gain you plan for |
| **Non-inferiority** | Showing that harm beyond the margin is ruled out |
| **Novelty / primacy effect** | An effect that shrinks as the new wears off / grows as people get used to it |
| **Null hypothesis** | The assumption that there is no effect |
| **Overall evaluation criterion (OEC)** | The one number, sometimes combined from several, by which an experiment is judged |
| **p-value** | The chance of a difference at least this large if there were no effect |
| **Peeking** | Looking repeatedly and stopping when it is significant |
| **Power** | The chance to find a true effect of a given size, usually 80% |
| **Primary metric** | The one number that decides |
| **Run id** | The name of one attempt of an experiment; used as its salt |
| **Randomisation unit** | What the coin is tossed for: account, installation, session |
| **Sample ratio mismatch (SRM)** | Arm sizes that chance seldom produces with the intended split; a reason to look for a fault |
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
- American Statistical Association, [*The ASA Statement on p-Values: Context, Process, and Purpose*](https://doi.org/10.1080/00031305.2016.1154108), 2016

**Tools**
- Firebase: [create an experiment](https://firebase.google.com/docs/ab-testing/abtest-config) · [how it calculates](https://firebase.google.com/docs/ab-testing/ab-concepts) · [loading strategies](https://firebase.google.com/docs/remote-config/loading) · [Remote Config rollouts](https://firebase.google.com/docs/remote-config/rollouts/about)
- Google Play: [staged rollouts](https://support.google.com/googleplay/android-developer/answer/6346149) · [store listing experiments](https://support.google.com/googleplay/android-developer/answer/12053285) · [price experiments](https://support.google.com/googleplay/android-developer/answer/13343030)

**Law:** the links in [Consent, children and the law](#consent-children-and-the-law) and [Ethics and dark patterns](#11--ethics-and-dark-patterns).

---

## Where you are now

You can take "let's see whether orders go up" and turn it into a question with an answer. You know what the coin protects you from and what it does not. You can derive how many people the whole decision needs, give each one a stable place, show them their version without a flicker, and count them at the right moment. You check the size of the groups before you believe anything, you wait for the agreed day, and you read an interval instead of a verdict. And when the page wins, you know how much of the win to believe.

Start small. Run an A/A test in your own app this month. It needs no design and no meeting, and it will probably find a fault in your events.

If you follow the reading route, the last stop is the [cheatsheet and interview bank](26-cheatsheet-and-interview.md), which has two questions on this chapter.

---

**Previous:** [← 30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware](30-graphics-shaders-camera-and-connectivity.md) · **Index:** [README](README.md) · **Start Over:** [00 · Introduction →](00-introduction.md)
