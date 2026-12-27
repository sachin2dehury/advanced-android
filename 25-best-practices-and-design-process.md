# 25 · Best Practices & Design Process

> Writing the code is often the easy part. The expensive mistakes are made earlier, when nobody asked what the user really needed, and later, when a release reached everyone before anyone noticed the fault. This chapter is about the work around the code: deciding, writing the decision down, having it checked, and releasing it in small steps.

You should have built a screen with stored data and a network call (chapters [07](07-lifecycle-viewmodel-navigation.md), [09](09-architecture-and-modularization.md), [11](11-data-and-persistence.md), [13](13-concurrency-and-background-work.md)). Nothing here is new code. If a technical term is unfamiliar, the link beside it leads to the chapter that teaches it.

1. **Start here:** [one feature, from a vague request to a finished release](#-beginner-mental-model--60-second-intuition)
2. **One feature, in depth:** [The design document](#designing-a-feature) · [Decision records](#architecture-decision-records) · [Code review](#code-review-for-android) · [Checks and rollout](#quality-gates--release) · [Accessibility and languages](#accessibility--localisation-as-process) · [Exercises](#exercises)
3. **Larger decisions:** [A whole app](#designing-an-app-from-scratch) · [A library](#designing-a-library-or-sdk) · [Team conventions](#team-conventions) · [What goes wrong in teams](#organisational-anti-patterns) · [Your first 90 days](#the-306090-plan)

For looking things up: [Master checklist](#the-master-best-practices-checklist) · [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading,** do part 1 and the exercises. Then read the topic you need next at work: the design document before a new feature, code review before you review one, the rollout before a release. Part 3 is for when you decide for more than one feature. The master checklist has over a hundred rows and is not meant to be read through.

Checked in December 2026 against the Google Play and Android documentation and the public repositories that are linked. The Android samples were read against current documentation, and the Compose and StrictMode ones were also compiled. None was run on a device.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The request

On Monday the product manager, Meera, writes to you:

> Users say the notifications inbox is terrible on the train. Can we make it work offline? Ideally in this quarter's release.

You could start typing now. You know Room, you know WorkManager, and in two days there would be something to show. Here is what usually happens instead: the first version shows old notifications without a network, but "mark as read" fails silently. The backend team hears about it when the pull request is open and says that the list cannot be loaded that way. The person who tests with a screen reader finds that the main action is a swipe. It is released to everybody, and then something goes wrong that nobody can switch off.

None of these is a coding mistake. Each is a question that was asked too late. This section follows the same request with the questions asked in time, and shows every document that was written. The app, the people and the numbers are invented.

### Step 1: find out what the problem is

"Terrible" is not something you can fix or test. So you ask two questions: what exactly happens, and how often?

The app already records an event when the inbox opens and another when it shows an error. For the last 28 days they say:

- 18% of inbox visits end on an error screen.
- Of those errors, 60% are network errors.

Work out what that means before you promise anything. 60% of 18% is 0.60 × 18 = 10.8. So of a hundred visits, about 11 fail because there is no network, and 7 fail for some other reason. Even a perfect offline inbox leaves about 7% of visits on an error screen. You tell Meera now, while it is information and not an excuse, and you open a separate ticket for the other 7%.

You also ask what "work offline" should include. Reading what was already received: yes. Marking as read: yes, "otherwise I have to do it twice". Receiving new notifications without a network: impossible. Pictures in notifications: not now.

### Step 2: write one page

You write the plan down *before* the code, because a paragraph is cheaper to change than a branch. This is a **design document**. The first version:

````markdown
# Offline notifications inbox (draft 1)

**Problem.** 18% of inbox visits end on an error screen, 60% of those because of
the network (events inbox_error, last 28 days).

**Goals.** With no network, the last 50 notifications appear within 200 ms.
Marking as read works offline and is never lost. Error visits fall below 9%.

**Not goals.** Pictures. Receiving notifications without a network.

**Design.** A Room table holds the last 50. The screen reads only the table.
A sync downloads the list and replaces the table's content. "Read" is written to
the table at once, with a flag `readPendingSync`; a WorkManager job sends it later.

**Not chosen.** Keeping the list in memory: simpler, but it is lost when Android
stops the app.

**Release.** Behind the switch `notifications_inbox_v2`, a few users first.

**Open.** Can the server give us the list in pages that stay stable?
````

Each part does a job. The goal has a number, so in six weeks everyone will agree whether it was reached. The "not goals" stop a discussion about pictures before it begins. The rejected alternative shows that this was a choice. And the open question has somebody's name beside it by the end of the day.

### Step 3: let others find the holes

You send it to four people: an Android colleague, someone from the backend, the tester and Meera. You ask for objections, not for approval. Two days later you have these:

> **Arun (Android):** Your sync *replaces* the table. If I mark something read in the tunnel and the sync runs before the job has sent it, the server still says "unread" and my mark disappears.
>
> **Arun:** You also keep only the newest 50. If row 51 has a mark that was not sent yet, you delete the mark.
>
> **Lena (Backend):** Pages by number will not work. When a new notification arrives, everything moves down by one and you get an item twice. I can give you a `cursor`, a bookmark that says "continue after this item". And you do not need any protection against sending "read" twice. Setting it a second time changes nothing.
>
> **Joana (Test):** How do I mark as read with TalkBack? A swipe is how one moves around there.

This is the cheapest hour of the project. Arun's first remark is a bug that would have passed every test you were going to write, because you had not thought of the case. The changes take ten minutes, since they are changes to sentences:

```diff
-A sync downloads the list and replaces the table's content.
+A sync downloads the list and merges it. "Read" always wins over "unread", so an
+older answer from the server cannot undo a mark.
+Trimming to 50 never removes a mark that was not sent yet.
+The list is loaded with a cursor (Lena, agreed 3 March; contract test in staging).
+"Mark as read" is also in the row's menu and is a TalkBack action.
```

The complete document for this feature, with its data model and tests, is the example in [Designing a feature](#designing-a-feature).

### Step 4: record the decision that will outlive the feature

Most of the document will be out of date once the feature exists. One decision in it will not: the screen reads only from the database. In a year someone will see that the app writes to a table and then reads the same thing back, and will "simplify" it. So you write half a page that explains why, and store it next to the code. This is an **architecture decision record**, or ADR:

```markdown
# ADR-0051: The inbox screen reads only from the database
Status: Accepted, 5 March

Context. The inbox must work without a network, and marks made offline must survive
Android stopping the app.
Decision. The network writes to the table `notifications`. The screen observes that
table and never sees a server response directly.
Consequences. Good: one list for online and offline. Bad: every change to the table
needs a migration, and merging must protect marks that were not sent yet.
Not chosen: show the server's answer directly when online. It is faster to build and
gives two code paths that disagree.
```

The line that begins with "Bad" is the most useful one for the reader of next year.

### Step 5: build it in pieces that can be reviewed

A single change of two thousand lines gets a quick look and an approval. You split the work so that each piece is safe to merge alone, because the switch is off and no user sees it:

1. The table, the migration from the previous version, and a test of it.
2. The repository: merging, trimming, marking as read, with the two cases from Arun as tests.
3. The job that sends the marks.
4. The new screen, behind the switch.

This is the description of the second:

```markdown
### Inbox repository: merge and trim (2 of 4)

Design: docs/design/offline-inbox.md · ADR-0051 · Not visible: switch is off

**Look here first:** `mergePage()`. If it is wrong, users lose "read" marks.
**Checked by:** `pendingReadMarkSurvivesSync`, `trimKeepsPendingRows`. Both failed
before the fix in this change.
**Not included:** sending the marks (3 of 4).
```

The reviewer has ten minutes and now knows where to spend them.

### Step 6: decide in advance when to stop

The feature is ready. How do you give it to 40,000 daily inbox users without betting all of them? You switch it on for a few, look, and go on. The important part is written *before* the first user gets it:

```markdown
# Rollout: notifications_inbox_v2
Owner: you. Deputy: Arun. Off switch: set the flag to 0% in the remote console
(tried in the test environment on 20 March, took effect at the next app start).

| Users    | At least | Go on if                                  | Switch off if                     |
|----------|----------|-------------------------------------------|-----------------------------------|
| Team     | 2 days   | nothing broken                            | any lost mark                     |
| 1%       | 1 day    | no new crash type                         | any new crash type in the inbox   |
| 10%      | 3 days   | error visits below 9%, start under 200 ms | error visits above 18%, lost data |
| 50%,100% | 2 days   | same                                      | same                              |
```

Notice what one per cent can and cannot tell you. It is 400 people. If the new inbox crashes for one user in a thousand, you can expect 0.4 of them there, which is to say probably nobody. A small first stage finds severe faults only. That is still worth a day, but "1% was fine" does not mean "it is fine".

### Step 7: something nobody thought of

At 1% everything is quiet. At 10% the numbers look good: 7.6% of visits end in an error, close to the 7.2% that you calculated. On the second day, support forwards a message: *"I signed out and my son signed in. He can see my notifications."*

No chart showed this. The table is not emptied when a user signs out. You do not discuss how likely it is. You set the switch to 0%, and as phones pick up the new value they go back to the old inbox. Then you have time to think.

The repair is small: delete the table's rows at sign-out, and store the account with each row, so that a query can never return another person's. It gets a test, a review and a new app version, and the rollout starts again *from 1%*, because this is different code from what you tested before.

At 100% the error rate stays at 7.5%. Two weeks later you delete the old inbox and the switch. A switch that nobody removes leaves two inboxes to maintain.

### Step 8: change the process, not the person

It would be easy to conclude "be more careful with sign-out". That helps nobody next time. The useful question is which step *could* have found it. The design document has a list of conditions to think about, and "What happens when the user signs out, or a second person signs in?" was not on it. You add that line to the template. The next author will be asked, including the one who has never heard of this incident.

### What you have, and where each part goes next

| Step | The question it answers | What was written | More |
|---|---|---|---|
| Measure | What is the problem, and how big? | Two numbers | [The design document](#designing-a-feature) |
| Design | What will we build, and what not? | One page | [The design document](#designing-a-feature) |
| Review | What have I overlooked? | Comments, a changed page | [The design document](#designing-a-feature) |
| Record | Why is it like this? | An ADR | [Decision records](#architecture-decision-records) |
| Build in pieces | Can someone check this? | Four small changes | [Code review](#code-review-for-android) |
| Release in stages | When do we stop? | A table with numbers | [Checks and rollout](#quality-gates--release) |
| Learn | Which step could have caught it? | One line in the template | [What goes wrong in teams](#organisational-anti-patterns) |

How much of this do you need? It depends on how hard the change is to take back. A new colour behind a switch needs a pull request with a picture. A bug with a known cause needs a test that fails without the repair. A new table, a contract with another team, anything about money, private data or a public API deserves the page and the review. A document for a change that carries no risk only teaches people to skim documents.

---

## Designing a feature

In the opening, one page and four readers prevented several faults before any code existed. This topic is about that page: which headings it has and why, how to review it, and what the finished document for the offline inbox looks like.

Some words are used throughout. A **constraint** is something the design must live with, such as "works without a network". A **trade-off** is something you give up to get something else. **Telemetry** means the measurements that the app sends you while people use it. A **flag** (also feature flag) is a setting on your server that switches a piece of the app on or off without a new release.

### 1 · In one line

A design document turns an unclear request into decisions that others can check, at a time when changing them costs an afternoon.

### 2 · The problem it solves

Without a doc, the design happens in the pull request. That is the most expensive place for it: the author has already spent days, reviewers see implementation rather than intent, and the discussion collapses into naming and style because the structural questions ("should this be in the data layer at all?") are too costly to raise once the code exists. The second failure is invisibility of alternatives — nobody can tell whether the chosen approach beat two others or was simply the first one thought of. The third is that the constraints the feature must satisfy (offline, privacy, accessibility, rollout) surface during QA rather than during design, which is where "polish sprint" schedule slippage comes from.

### 3 · Why it was designed this way

A design doc's sections are not arbitrary; each exists to block one specific failure mode.

| Section | The failure it blocks |
|---|---|
| Problem (with evidence) | Solution-first design; building something nobody measured a need for |
| Goals / non-goals | Scope creep, and the reviewer who argues about something you deliberately excluded |
| Constraints | Discovering the platform's forces during QA |
| Proposed design | Hand-waving; naming the owned components makes ownership reviewable |
| Alternatives considered | Unfalsifiable proposals — a design with no rejected alternative cannot be evaluated |
| Data model / API changes | Contract mismatches found after the UI is built |
| Migration & rollout | Big-bang releases with no way back |
| Telemetry | Shipping a goal you cannot measure |
| Testing strategy | Tests designed after the code, which is how untestable designs happen |
| Risks / open questions | Vague worry instead of a work item with an owner and a date |

The document is a **control loop**: the doc is the model, review is the pre-merge sensor, staged rollout is the actuator, and crash/Vitals/support dashboards are the production sensors that feed back. Teams without these paths substitute memory and heroics.

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
    P[Problem + evidence] --> G[Goals / non-goals]
    G --> C[Constraints]
    C --> D[Proposed design]
    D --> A[Alternatives]
    A --> R[Risks + owners + dates]
    R --> V[Review]
    V --> S[Shippable increments behind a flag]
    S --> T[Tests + telemetry + staged rollout]
    T -->|evidence| P
```

**Reviewing the doc, not the prose.** A design review has a different failure mode from a code review: it converges too early. Useful discipline:

| Do | Avoid |
|---|---|
| Review the problem statement before the solution | Debating class names in the first ten minutes |
| Ask which alternative was closest, and why it lost | Treating the proposal as inevitable |
| Separate blockers from preferences explicitly | "I don't love this" with no consequence attached |
| Convert every risk into an owner and a date | Recording "we should watch out for X" |
| Invite backend, QA, accessibility, security, and release | An Android-only review of a cross-functional change |
| Promote durable decisions into an ADR afterwards | Relitigating the same decision next quarter |

**Template.** Copy this; the headings are `####` because they are the body of an example, not topics of this chapter.

````markdown
# Feature design: <feature name>

#### Problem
<What user, business, or technical problem is this? Include evidence: a metric, a
support volume, an incident, a Vitals cluster. "Users have asked for it" is not evidence.>

#### Goals
- <Measurable goal, with the number and the instrument that will read it>

#### Non-goals
- <Explicitly out of scope, so reviewers do not argue about it>

#### Constraints
- Users/devices: <minSdk, device tier, form factors>
- Offline/latency: <what must work with no network; what the budget is>
- Privacy/security: <what data, how sensitive, what must never be logged>
- Accounts: <what happens at sign-out, and when a second person signs in?>
- Accessibility/localisation: <TalkBack, focus order, touch targets, locales, RTL>
- Deadline/dependencies: <who else must ship first>

#### Proposed design
##### User experience
<Entry points, states: loading, empty, error, offline, permission-denied.>
##### Architecture
<Modules, screens, state holders, repositories, workers, navigation keys.>
##### Data model
```kotlin
// Entities and domain types
```
##### API changes
```http
GET /v2/example?cursor=<cursor>&limit=50
```
##### Migration/rollout
<Flag name, staged ramp, kill switch, schema migration, backward compatibility.>
##### Telemetry
<Events, parameters, traces, redaction, and which goal each one measures.>
##### Testing strategy
<Unit, integration, UI, screenshot, accessibility, process death, R8-minified.>

#### Alternatives considered
| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|

#### Risks and open questions
| Item | Owner | Date | Exit criteria |
|---|---|---|---|
````

### 5 · Example

The complete document for the inbox of the opening, after the review and with the lesson from the rollout built in. Look at how specific it is: every section contains a number, a name or a decision that could turn out to be wrong.

---

#### Feature design: offline-capable notifications inbox

##### Problem

18% of inbox visits end on an error screen; 60% of those are network errors (source: `inbox_error` events, last 28 days, all versions). So about 10.8 visits in 100 fail for lack of a network, and 7.2 fail for other reasons (separate ticket). Users with a poor connection cannot read notifications that they have already received.

##### Goals

- Show the last 50 notifications from the database within 200 ms of opening the screen, for nine visits in ten, with or without a network. Measured with the custom trace `inbox_render_ms` in Firebase Performance.
- Visits that end on an error screen fall below 9% (today 18%).
- Marking as read shows at once (this is called an *optimistic* update) and reaches the server when there is a connection. No mark is lost when Android stops the process.
- The table stays small: the texts of at most 50 notifications, each cut to 4,000 characters. That is at most 50 × 4,000 = 200,000 characters, below 1 MB even at four bytes each.

##### Non-goals

- Real-time delivery while the app is not running — that is FCM's job and is out of scope.
- Media attachments in notification bodies — deferred; the schema leaves room but the UI does not render them.
- Marks that are still unsent when the user signs out. The app tries to send them first; without a network they are dropped with the account's data (agreed with Meera).

##### Constraints

- **Users/devices:** `minSdk` 26; phone and 7-inch tablet.
- **Offline/latency:** must render from cache with no network; sync resumes when connectivity returns.
- **Privacy/security:** the texts may contain personal data (PII, personally identifiable information). Never logged, never in a crash report, excluded from Android's automatic backup.
- **Accounts:** rows belong to one account and are deleted at sign-out. A query always filters by the current account.
- **Accessibility:** unread state must be announced, not only shown as a colour dot; the mark-read action must be reachable without a swipe gesture.
- **Deadline:** flag-gated; must be mergeable before this quarter's code freeze even if the flag stays off.

##### Proposed design — user experience

Entry renders a `LazyColumn` from cache immediately; a thin indeterminate progress line signals background sync. Sync failure shows a non-blocking snackbar with retry; it never replaces the cached list. Empty state (no cache, no network) is a full-screen illustration with a retry action. Swipe-to-dismiss marks as read at once and offers "Undo" for three seconds; the same action is available from the row's overflow menu so it is reachable by Switch Access.

##### Proposed design — architecture

`:feature:inbox:impl` depends on `:feature:inbox:api` (typed navigation key only) and `:core:notifications`. `InboxViewModel` exposes `StateFlow<InboxUiState>`, a sealed interface with `Loading`, `Success(items, syncing)`, and `Error`. `NotificationRepository` in `:core:notifications` owns `NotificationDao` (Room, source of truth) and `NotificationRemoteDataSource` (Retrofit). `NotificationSyncWorker` is enqueued with `enqueueUniqueWork("notification-sync-$accountId", ExistingWorkPolicy.APPEND_OR_REPLACE, …)` and needs `NetworkType.CONNECTED`. Four details matter:

- **Policy.** With `KEEP`, a mark made while the job is already running would not start another one and would wait for the next sync.
- **Undo.** The server knows only "mark as read" and has no way back. So the job starts with a delay of five seconds and sends only marks that are at least five seconds old. "Undo" within three seconds is then a purely local change.
- **A gap.** The process can end after the mark was written and before the job was registered. So the app also starts the job when the inbox opens, if there are unsent marks.
- **Accounts.** The account id is part of the job's unique name (`notification-sync-<accountId>`) and of its input. The job reads, sends and confirms only that account's rows, with that account's login. Signing out cancels the job, and an answer that arrives afterwards is thrown away.

##### Proposed design — data model

```kotlin
@Entity(tableName = "notifications", primaryKeys = ["accountId", "id"])
data class NotificationEntity(
    val accountId: String,                // never show one person's rows to another
    val id: String,                       // server id: read-marks must survive a re-sync
    val title: String,
    val body: String,
    val receivedAtEpochMs: Long,
    val isRead: Boolean,
    val readPendingSync: Boolean,         // marked here, not yet confirmed by the server
    val markedAtEpochMs: Long?,           // the job waits until the time for "Undo" is over
    val type: NotificationType,
)
```

Merging a page from the server: "read" wins, so `isRead = local.isRead || server.read`. This is allowed because nobody can mark something as unread again. It also protects a mark that was just confirmed from an older answer that is still on its way. Trimming keeps the newest 50 rows; an older row with an unsent mark loses its title and text and keeps only its ids. After the server confirms, the flag is cleared only for the ids that were sent. The field makes this table an *outbox*, a list of things that still have to be sent.

##### Proposed design — API changes

```http
GET /v2/notifications?cursor=<cursor>&limit=50
200 OK
{ "items": [ { "id": "...", "title": "...", "body": "...", "receivedAt": "...", "read": false } ],
  "nextCursor": "..." }

PATCH /v2/notifications/read
{ "ids": ["..."] }
```

The list is loaded with a *cursor*, a bookmark meaning "continue after this item". With page numbers, a new notification that arrives between two requests moves everything by one, and an item appears twice.

The worker may send the same marks twice, for example if the process ends before the answer arrives. That is harmless, because setting "read" again changes nothing. A request with this property is called *idempotent*. A request that *creates* something, such as an order, is not. It would need an `Idempotency-Key`: an id that the app stores before the first attempt, so that the server can recognise a repeat.

##### Proposed design — migration and rollout

Room schema 7 → 8 adds the `notifications` table; covered by a `MigrationTestHelper` test from version 7. The new app version is released first, with the flag `notifications_inbox_v2` off. Then the flag goes to the team, 1%, 10%, 50% and 100%, by the table in the opening. Switching it off brings back the old screen without a release. The migration is not protected by the flag, since it runs for everyone, so the *release* is staged as well. The old inbox is deleted two weeks after 100%.

##### Proposed design — telemetry

`inbox_opened { source, offline, cache_hit }` and the trace `inbox_render_ms` measure the first goal. `inbox_error` divided by `inbox_opened`, separately for people with and without the flag, measures the second. For the marks, `read_mark_created` and `read_mark_confirmed` carry the same random id; a mark that is created and not confirmed after seven days counts as lost. No title or body is ever attached to any event or crash key.

##### Proposed design — testing strategy

Repository tests with a fake DAO and a fake server: paging, no duplicates, a read-mark that survives a sync which still says "unread", trimming that keeps unsent marks, a failed send, and sign-out followed by another account. `NotificationSyncWorker` via `TestListenableWorkerBuilder`. Migration 7→8 via `MigrationTestHelper`. Compose tests for loading, success, empty, error. Screenshot tests for read/unread and 200% font scale. One minified release-build smoke test because the DTOs are serialised.

##### Alternatives considered

| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|
| Paging 3 | Handles large lists, prefetch built in | Page boundaries conflict with optimistic local mutation; the outbox bit would live outside the paged source | We cap at 50 items, so a plain `Flow<List<…>>` query is sufficient and far easier to test |
| In-memory cache only | Trivial; no migration | Lost on process death, which contradicts goal 1 | Directly violates the offline goal |
| Server-rendered inbox in a WebView | No client data model at all | No offline, no TalkBack control, no optimistic read | Fails the offline and accessibility constraints |

##### Risks and open questions

| Item | Owner | Date | Exit criteria |
|---|---|---|---|
| Do the texts need encryption beyond what Android does for app files? | Security | Week 3 | Written decision: field encryption, or store only the title |
| Cursor contract stability | Backend lead | Week 1 | Contract test green against staging, including an item inserted mid-pagination |
| Body length variance breaks the row layout | Design | Week 2 | Approved truncation rule verified in the `en-XA` pseudolocale |

#### How each question leads to a decision

If you write such a document for the first time, use this table as a list of questions to ask in order. The last column shows what each question prevented here.

| Stage | Question You Ask | Concrete Decision Made for Notifications Inbox | Platform Bug Prevented Before Coding |
|---:|---|---|---|
| **1 · Problem & Metric** | *What measured user pain are we fixing, and what telemetry proves we fixed it?* | Error visits from 18% to below 9%; the list within 200 ms for nine visits in ten (`inbox_render_ms`); no lost read-marks (`read_mark_created` compared with `read_mark_confirmed`). | Prevents shipping a "redesign" with no baseline or way to tell if offline mode actually helped. |
| **2 · Five-Forces Check** | *How do process death, 8.3 ms frames, memory, sandbox/PII, and fragmentation attack this screen?* | **Process death:** Room outbox bit (`readPendingSync`). **Frames:** stable `id` keys in `LazyColumn`. **Memory:** texts of at most 50 rows, 4,000 characters each. **Privacy:** strip PII bodies from logs/crash keys & Auto Backup. **A11y/RTL:** overflow menu alternative to swipe + `en-XA`/`ar-XB` check. | Catches the 5 classic QA-week surprises (lost swipe state on kill, TalkBack-inaccessible swipe-only action, leaked PII in Crashlytics). |
| **3 · Data & Wire Contract** | *What is the single source of truth, and how do retries stay idempotent?* | Room `NotificationEntity` is sole source of truth; the backend changes from page numbers to a **cursor**; marking as read may be repeated safely. | No duplicate rows when new notifications arrive while loading, and no harm when the worker sends twice. |
| **4 · UDF State & Events** | *Who owns screen state, and how do modules stay decoupled?* | `:feature:inbox:api` exports `@Serializable data object InboxRoute : NavKey`; `:feature:inbox:impl` `InboxViewModel` exposes one `StateFlow<InboxUiState>` (`WhileSubscribed(5_000)`); `NotificationSyncWorker` runs via `enqueueUniqueWork(..., APPEND_OR_REPLACE, ...)` with a network. | Prevents split-brain UI booleans (`isLoading` + `isError` both true), survives rotation without re-querying, and keeps `:app` decoupled from implementation classes. |
| **5 · Failure & Kill Matrix** | *What happens when the network drops or `lmkd` sends `SIGKILL` mid-action?* | User swipes "Mark read" offline → DAO sets `isRead = true, readPendingSync = true` (the UI updates through Room's `Flow`) → `am kill` kills process → on reconnect/relaunch, `NotificationSyncWorker` reads this account's rows with `readPendingSync = 1`, sends `PATCH`, and clears the bit for the ids it sent. | The row does not jump back to "unread", and the mark survives the end of the process. |
| **6 · Risk-Proportional Tests** | *What minimal test set falsifies our riskiest seams?* | Fake-DAO + Fake-Remote unit test for optimistic sync failure recovery; `MigrationTestHelper` (`v7 → v8`); `TestListenableWorkerBuilder`; Compose test asserting custom accessibility action; R8 minified smoke test on DTO serialisers. | Exercises SQL migration, coroutine scheduling, accessibility semantics, and R8 keep rules in minutes rather than manual QA. |
| **7 · Rollout & Kill Switch** | *How do we ship safely when Google Play has no rollback?* | Gate UI behind remote flag `notifications_inbox_v2`; rehearse toggling the flag off in staging; turn it on for the team, then 1%, 10%, 50%, 100%, watching crashes and ANRs of this version and `inbox_render_ms`. | The person on call can go back to the old inbox without a new release. Phones follow when they next fetch the setting. |

---

### 6 · ⚠️ Caveats & gotchas

- **A doc written after the branch exists is documentation, not design.** It is still useful, but it cannot change the outcome — do not confuse the two in a process discussion.
- **"Alternatives considered" with one straw man is worse than none.** It signals rigour that was not applied, and reviewers stop reading the section entirely.
- **Goals without an instrument cannot be evaluated.** "Feels faster" has no exit condition; "p50 render under 200 ms measured by `inbox_render_ms`" does.
- **Design docs decay.** Once the feature ships, the doc records what was decided *then*. Promote the parts that will constrain future work into an ADR and let the rest go stale honestly.
- **Requiring a doc for every change kills throughput.** Gate it on risk: cross-team, schema-changing, security-relevant, or hard-to-reverse. A reversible one-screen change does not need one.
- **The reviewer set is part of the design.** A doc reviewed only by Android engineers will miss the API contract problem, the retention-policy problem, and the accessibility problem — the three that cost the most later.

### 7 · 🧠 Misconceptions

- **"The doc is for the reviewers."** Most of its value is extracted by the author while writing it: the constraints section is where you find out the API cannot do what the UI promised.
- **"Design docs slow teams down."** They move cost from the expensive end (rework after the code exists) to the cheap end. What actually slows teams down is a doc required for changes that carry no risk.
- **"A template guarantees a good doc."** The template only guarantees the *questions* are asked. A doc that fills every heading with generalities passes the template and fails the purpose.
- **"Non-goals are padding."** Non-goals are the highest-leverage section per line. They pre-empt the review's most expensive tangents.
- **"Telemetry is a launch task."** If the goal is numeric, the instrument is part of the design. Retrofitted analytics cannot answer questions about the release that already happened.

### 8 · ✅❌ Pros & cons

| Dimension | With a design doc | Without |
|---|---|---|
| Author time | Some hours before implementation | None at first |
| Rework | Cheap: change a paragraph | Expensive: change a branch, re-review, re-test |
| Review quality | Structural questions are raised while they are still answerable | Review is scoped to the diff, so structure is out of scope |
| Cross-functional risk | Surfaced during design | Surfaced in QA or production |
| Onboarding value | A new engineer reads why, not just what | The code is the only record and it records no alternatives |
| Failure mode | Doc theatre — writing them for changes that carry no risk | Design decided by whoever typed first |
| Runtime cost | None | None |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Schema change, new API contract, cross-team dependency | Full doc, cross-functional review | A PR description |
| Security-, privacy-, or payments-relevant change | Full doc plus a named security reviewer | Relying on the standard review rota |
| Hard-to-reverse change (data migration, public API) | Full doc plus an ADR for the durable part | A doc alone, which will go stale |
| Single-screen, flag-gated, reversible change | A structured PR description with the same headings | A document nobody will read |
| Bug fix with a known root cause | A test that fails before the fix | Any document at all |
| The team disagrees and the discussion is looping | Write the alternatives table; the disagreement is usually about an unstated constraint | Another meeting |

### 10 · 🔍 How to observe it

- **Did the doc change the design?** Check the doc's revision history for edits between "posted for review" and "implementation started". A doc with no edits was either perfect or not read.
- **Did the risks get closed?** Every row in the risks table should end as a linked, closed ticket. Open rows at launch are the shape of the next incident.
- **Did the telemetry ship?** Query the event names from the doc in your analytics console after the first canary. Missing events mean the goal is unmeasurable.
- **Traceability:** `git log --grep "design doc"` or a required "Design doc" field in the PR template makes the link auditable rather than cultural.

### 11 · 📚 References

- [Architecture recommendations](https://developer.android.com/topic/architecture/recommendations) — the layer and state-ownership defaults a feature design should be checked against.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — the constraints section's minimum bar.
- [09 · Architecture and Modularization](09-architecture-and-modularization.md) · [11 · Data and Persistence](11-data-and-persistence.md) · [17 · Testing](17-testing.md) · [15 · Crash, ANR, Observability](15-crash-anr-and-observability.md)
- Backpack's public [component standards](https://github.com/Skyscanner/backpack-android/blob/main/.github/copilot-instructions.md) are a good example of constraints written as *requirements* that can be checked, by area: accessibility, API design, tokens and strings, testing, documentation.

---

## Architecture Decision Records

You join a team and find that prices are stored as text, as in `"12.99"`. It looks careless. You change the column to a decimal number type, and a week later some invoices are off by a cent, because that type rounds. Somebody knew this three years ago and has since left.

The code showed *what* was decided. Nothing showed *why*, or that a number had been tried. An ADR (architecture decision record) is half a page that keeps the why. You saw a short one in step 4 of the opening.

### 1 · In one line

An ADR is a short note about one decision, its reasons and its consequences. It is never rewritten, so a later reader can change the decision on purpose and not by accident.

### 2 · The problem it solves

Code records what was decided, never why, and never what was rejected. Two failures follow. The first is **relitigation**: the same question ("should we move to Ktor?") returns every year, and each time the team reconstructs the arguments from memory, badly. The second, more expensive, is **accidental reversal**: an engineer sees a constraint in the code that looks arbitrary — a manual serialisation step, a duplicated model, an odd module boundary — removes it as cleanup, and re-introduces the incident it was preventing. Neither failure is a knowledge problem; both are a *durability* problem. Team memory does not survive hiring, reorganisation, or eighteen months.

### 3 · Why it was designed this way

Three properties do all the work, and each is a deliberate constraint:

- **Short.** One page, one decision. A long ADR is not read, and an ADR covering three decisions cannot be superseded independently.
- **Immutable.** An ADR is never edited to say something different; a new ADR supersedes it. This is what makes the record a timeline rather than a wiki page whose history nobody reads — you can see what was believed *at the time*, which is the only thing that explains the decision.
- **Stored with the code.** In the repository, versioned with the thing it constrains. An ADR in a wiki drifts out of sight of the people it is meant to inform, and dies with the wiki.

Structurally this is a [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) 🟡: the ADR is the memento, the team's decision state is the originator, and version control is the caretaker. The analogy is approximate — nothing programmatically restores state from it — but it captures the intent precisely, which is that context is preserved outside the object that will change.

### 4 · 🏗️ How it works internally

**Status is a state machine, and only these transitions are legal:**

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> Accepted
    Proposed --> Rejected
    Accepted --> Superseded: a new ADR replaces it
    Accepted --> Deprecated: no longer relevant, nothing replaced it
```

An accepted ADR never becomes "proposed" again and is never edited into a different decision. The write-up you would have edited becomes ADR-00NN, whose Context section starts by naming what it supersedes.

**When to write one.** The test is *durability × cost to reverse*, not importance:

| Write an ADR | Do not write one |
|---|---|
| The decision constrains code you have not written yet (navigation, DI, serialisation, module topology) | The decision is local to one file |
| Reversing it later would touch many modules or require a data migration | Reversing it is a one-PR change |
| A reasonable engineer arriving later would assume the opposite | The choice is obvious from the code |
| It was contested, and the losing argument was good | Nobody disagreed and nobody would |
| It is a policy, not a fact (release cadence, minSdk, supported locales) | It is documented upstream and you simply followed it |

**Template.** Headings at `####` because they are the body of the example, not topics of this chapter.

```markdown
# ADR-0001: <Decision, phrased as an action>

#### Status
Proposed | Accepted | Rejected | Superseded by ADR-00NN | Deprecated

#### Context
<The forces: constraints, incidents, product goals, what is already true.
Write this so it stays true even if the decision is later reversed.>

#### Decision
<One or two paragraphs, in the active voice. "We will…", not "It is proposed that…">

#### Consequences
##### Positive
##### Negative
##### Neutral / operational
<Tooling, docs, lint rules, and process that must change because of this.>

#### Alternatives considered
| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|

#### Review date
<A date at which someone should check whether the context still holds.>
```

The Consequences section is the one teams under-write and the one that pays off. Positives are why you did it; **negatives are what the next engineer will actually encounter** and mistake for a bug.

### 5 · Example

A complete ADR for a decision most Compose teams have faced.

---

#### ADR-0042: Adopt Navigation 3 for all new Compose features

##### Status

Accepted · supersedes nothing · review date 2027-03

##### Context

The app is Compose-first; every screen added in the last year uses a `ViewModel` with typed arguments read from `SavedStateHandle`. Our Navigation 2 code still uses string routes, so every typed argument is put into a string by hand at the call site and read back at the destination. (Navigation 2.8 added typed routes; we have not adopted them.) Two production incidents in the last cycle were argument-key mismatches that compiled cleanly and crashed at navigation time.

Navigation 3 models the back stack as a list of typed keys held as state, and each screen receives its key directly. That maps onto the `:feature:<name>:api` / `:feature:<name>:impl` split we already use: the API module publishes the key type, and other features need nothing else to link to a screen.

`:feature:home`, `:feature:search`, and `:feature:account` are on Navigation 2 today. Deep links currently resolve to Navigation 2 destinations.

##### Decision

All new Compose screens use Navigation 3. Each feature publishes its navigation key from `:feature:<name>:api`; each implementation module registers an entry that shows its screen for that key, through dependency injection. `:app` owns the top-level back stack and collects the entries. Existing Navigation 2 screens stay as they are — no mixed-graph adapter is built, and no bulk migration is scheduled. Deep links continue to target Navigation 2 destinations until a specific feature migrates.

##### Consequences — positive

- Argument mismatches become compile errors instead of runtime crashes, which removes the entire class behind both incidents.
- Features depend on each other's key modules only, so a feature's internals cannot be reached from another feature.
- Process-death restoration becomes "serialise and restore the key list", which is directly testable without re-navigating through the UI.

##### Consequences — negative

- A mixed Nav2/Nav3 period with two navigation mental models in one codebase, for as long as the legacy screens live.
- Deep links that must target a Nav3 screen need an explicit bridge written when the first such case appears; it does not exist yet.
- Ramp-up cost: back-stack-as-state is a genuinely different model from `NavController`, and reviewers need to learn it before they can review it.

##### Consequences — neutral / operational

- `AGENTS.md` gains a navigation conventions section.
- A lint rule flags `NavController.navigate(route: String)` in any module created after this ADR.
- New feature templates ship with an `api`/`impl` pair rather than a single module.

##### Alternatives considered

| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|
| Nav2 with its typed routes | Already understood by the team; small steps; would have prevented both incidents, and works with the same module split | `NavController` keeps the back stack; new development by Google goes into Navigation 3 | A good second choice. We would probably migrate twice |
| Hand-rolled router over a `List<Screen>` state | Full control; no Jetpack dependency | We own back handling, predictive back, process-death restore, and deep links forever | Maintenance cost is not justified at our team size |
| Migrate everything to Nav3 at once | One mental model | Multi-sprint freeze on three feature teams with no user-visible benefit | Cost is real and immediate; benefit is deferred |

---

The decision produces exactly one piece of consumer-visible code, and putting it in the ADR is what makes the ADR checkable:

```kotlin
// :feature:inbox:api — the only type :app is allowed to depend on.
// @Serializable so the back stack can be persisted and restored after process death.
@Serializable
data object InboxRoute : AppNavKey
```

`AppNavKey` is the project's own marker interface, declared once as `interface AppNavKey : NavKey`. `NavKey` is Navigation 3's type for something that can stand in the back stack ([chapter 07](07-lifecycle-viewmodel-navigation.md) shows it at work).

### 6 · ⚠️ Caveats & gotchas

- **An ADR nobody links to is a diary.** Link them from the module README, the PR description, and the `AGENTS.md`. An unindexed ADR directory is write-only.
- **Editing an accepted ADR destroys the property that makes it useful.** If the decision changed, write a new one that says "supersedes ADR-0042" and set the old status to Superseded — nothing else.
- **Context rots faster than decisions.** Write Context so it remains true as a historical statement ("at the time, Nav3 had just stabilised"), not as a present-tense claim that will silently become false.
- **Review dates are ignored unless someone owns them.** Either put the date in a tracked ticket or accept that "review date" is decoration.
- **ADRs for reversible decisions burn credibility.** If the team starts skimming because half the ADRs are trivial, the important one gets skimmed too.
- **An ADR is not a design doc.** A design doc covers a feature and goes stale on merge; an ADR covers one decision and stays true as history. Writing one in place of the other produces a document that fails at both jobs.

### 7 · 🧠 Misconceptions

- **"We'll remember why."** You will remember *that*. The alternatives, and why the closest one lost, are forgotten first.
- **"ADRs are documentation overhead."** A one-page ADR costs less than repeating the same discussion next year.
- **"They must be written by an architect."** The person who made the decision writes it, whatever their title. An ADR written by someone reconstructing another person's reasoning records the reconstruction, not the decision.
- **"Rejected decisions aren't worth recording."** A rejected ADR is often the most valuable one, because it is the exact document you need when the idea returns.
- **"The ADR is the source of truth for current behaviour."** It is a source of truth for a *decision at a point in time*. Current behaviour lives in the code and the tests.

### 8 · ✅❌ Pros & cons

| Dimension | With ADRs | Without |
|---|---|---|
| Author cost | Under an hour per decision | Zero |
| Onboarding | New engineers read the constraint set; questions become specific | Constraints inferred from code, sometimes wrongly |
| Relitigation | Bounded — the alternatives table is already written | Recurs annually with degraded arguments |
| Accidental reversal | Prevented — the "why" is next to the code | The commonest cause of re-introduced incidents |
| Maintenance | Small: statuses and an index | None |
| Failure mode | Ceremony: ADRs for decisions that carry no durability | Design decided by whoever was in the room |
| Runtime/binary cost | None | None |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Navigation, DI, serialisation, module topology, minSdk | ADR — these constrain code that does not exist yet | A Slack thread |
| A decision that survived a contested debate | ADR, with the losing argument recorded honestly | Recording only the winner |
| A feature's internal design | Design doc; promote only the durable parts to an ADR afterwards | An ADR per feature, which produces unreadable volume |
| Reversing an existing ADR | A new ADR that supersedes it | Editing the old one |
| A choice dictated by an upstream requirement | A one-line note linking upstream | An ADR that only restates the vendor's docs |
| Something you will re-evaluate in a month | Nothing, or a ticket | An ADR you will immediately supersede |

### 10 · 🔍 How to observe it

- **Are they reachable?** An `docs/adr/README.md` index with title, status, and date. If finding an ADR requires `grep`, they are not being used.
- **Are they cited?** `git log --grep "ADR-"` and a search of PR descriptions. Citation frequency is the only honest usage metric.
- **Are statuses maintained?** Any ADR whose decision is no longer true and whose status is still Accepted is actively misleading — worse than no ADR.
- **Is the negative-consequences section honest?** Compare the negatives listed against the tickets filed in the six months after. A pattern of unlisted negatives means the section is being written as advocacy.

### 11 · 📚 References

- The ADR format originates with Michael Nygard's "Documenting Architecture Decisions" (2011); the `adr-tools` and `adr.github.io` community collections are the usual starting points — cited by name.
- [Behavioural patterns · Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) — why an ADR is a Memento 🟡 and where the analogy stops.
- [07 · Lifecycle, ViewModel, Navigation](07-lifecycle-viewmodel-navigation.md) — the Nav2/Nav3 trade-off the example ADR decides.
- [09 · Architecture and Modularization](09-architecture-and-modularization.md) — the feature `api`/`impl` split the example depends on.
- Two lighter forms in public repositories. Backpack has a folder [`decisions/`](https://github.com/Skyscanner/backpack-android/tree/main/decisions) with a template of a few headings (decision, thinking, anything else). Now in Android records its architecture and module conventions in one file, [`AGENTS.md`](https://github.com/android/nowinandroid/blob/main/AGENTS.md).

---

## Code review for Android

Here is a change from a pull request, approved by three reviewers:

```kotlin
class PriceAlerts(private val context: Context) {
    init { sensorHub.register(this) }
}
// in the Activity:
val alerts = PriceAlerts(this)
```

The formatting is fine and the names are fine. But `sensorHub` lives as long as the app and now holds a reference to `alerts`, which holds the Activity. Each rotation leaves one whole screen in memory. Nobody asked who keeps whom alive.

A reader sees what is on the page. The faults that hurt on Android are mostly *not* on the page: who holds a reference, which thread runs this, what is lost when the process ends. So a good review consists of questions about those things, and tools take care of the rest.

### 1 · In one line

Let tools check what tools can check. Spend the human review on what they cannot: who keeps an object alive, which thread runs the code, what survives when the process ends, permissions, screen edges, accessibility, code shrinking, and whether the risky part is tested.

### 2 · The problem it solves

Unstructured review converges on what is easy to see. Formatting, naming, and null-handling are visible in a diff; a retained `Activity` reference, a `SavedStateHandle` that was never written to, and a Moshi adapter that will disappear under R8 are not. So reviews get slower and less effective at the same time: reviewers spend attention on things a formatter should own, and the defects that reach production are almost always in the categories a diff does not show.

The second failure is size. A study of a team at Cisco, published by SmartBear, reported that reviewers find far fewer faults once a change is larger than 200 to 400 lines ([summary](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/)). It is one study, by a company that sells a review tool, so treat the number as a rough guide.

### 3 · Example

The value of question-shaped review is that it catches things which look fine. This composable passes lint and reviews cleanly if you are reading for correctness:

```kotlin
// ❌ In review. Four questions from the list above have non-obvious answers.
@Composable
fun PriceRow(price: Double, onBuy: () -> Unit) {
    Row(Modifier.clickable(onClick = onBuy)) {
        Text("Total: $$price")                                        // hardcoded, unlocalised, unrounded
        Icon(Icons.Default.ShoppingCart, contentDescription = null)   // the only affordance, unlabelled
    }
}
```

- *Hardcoded strings:* the label and the currency symbol are literals, so neither is translatable and neither is pseudolocale-testable.
- *Accessibility:* the row is the click target with no label and no `Role`, and the icon that communicates the action is marked decorative. TalkBack announces the price and nothing about what tapping does.
- *Touch target:* the row's height is content-driven; with a short price it can fall below 48 dp.
- *Domain modelling:* `Double` for money rounds wrong, and the formatting is not locale-aware.

```kotlin
// ✅ Every fix answers one of those questions.
@Composable
fun PriceRow(
    price: Money,                                   // domain type, not Double
    onBuy: () -> Unit,
    modifier: Modifier = Modifier,                  // first optional parameter, applied to the outermost node
) {
    Row(
        modifier = modifier
            .minimumInteractiveComponentSize()      // 48 dp floor, Material 3
            .clickable(
                onClickLabel = stringResource(R.string.buy_now),   // TalkBack: "double tap to buy now"
                role = Role.Button,
                onClick = onBuy,
            ),
        verticalAlignment = Alignment.CenterVertically,
    ) {
        Text(stringResource(R.string.cart_total, price.formatted))  // positional format, localisable
        Icon(Icons.Default.ShoppingCart, contentDescription = null) // genuinely decorative now
    }
}
```

### 4 · Why it was designed this way

The design principle is a division of labour by what each reviewer type is good at:

| Check type | Best reviewer | Why |
|---|---|---|
| Formatting, import order, naming conventions | ktlint / Spotless | Deterministic, zero judgement, infinite patience |
| Known-bad API usage (`GlobalScope`, `Handler()`, hardcoded strings) | lint / detekt | Pattern matching over the AST, no fatigue |
| ABI changes | `checkKotlinAbi` | Humans cannot reliably read a signature diff |
| Visual regressions | Screenshot tests | Humans do not notice a 4 dp shift |
| Does this state survive process death? | **Human** | Requires knowing what the user would be angry to lose |
| Is this the right module for this code? | **Human** | Requires knowing where the team is going |
| Can this leak? | **Human** | Requires reasoning about lifetimes across files |

Phrasing every human check as a *question the reviewer asks* rather than a rule to verify matters more than it looks. "Does the ViewModel hold a Context?" is answerable by scanning; "what holds a reference to this object, and can it outlive the screen?" forces the reviewer to reason about the lifetime, which is where the bug actually is.

### 5 · 🏗️ How it works internally

**The review checklist, by risk area. Each item is a question, and each maps to a defect class that reaches production.**

**🔴 Lifetime and leaks**
- What holds a reference to this object, and can that holder outlive the screen?
- Is any `Activity`, `Fragment`, `View`, or view binding reachable from something with a longer lifetime — a singleton, a companion object, a static, or a `ViewModel`?
- Is every `register`/`subscribe`/`addListener` matched by a removal in the paired lifecycle callback?
- In a Fragment, is this observing `viewLifecycleOwner` rather than the Fragment's own lifecycle?

**🔴 Main-thread work**
- Could any disk read, JSON or Protobuf decode, cryptographic operation, or network call in this diff run on `Dispatchers.Main`?
- Does the diff add a `runBlocking`, and is the calling thread ever the main thread?
- Is the dispatcher injected, or resolved inside the class where a test cannot replace it?

**🔴 Process death and state restoration**
- If the process is killed while this screen is backgrounded, what does the user lose?
- Is that state in `SavedStateHandle`, `rememberSaveable`, DataStore, or Room — and is there a test that constructs the state holder from a populated `SavedStateHandle`?
- Are Activity Result launchers registered unconditionally during initialisation, so a restored result is not dropped?

**🟠 Permissions**
- Is any new permission in the merged manifest actually needed by this change, or did a library add it?
- Are the denied and permanently-denied paths implemented and reachable in a test?
- Could a narrower contract (Photo Picker, SAF, Credential Manager) replace the permission entirely?

**🟠 Insets and edge-to-edge**
- Is each typed inset applied at exactly one layer, with `consumeWindowInsets` below it?
- Is the IME inset handled so the keyboard cannot cover the field being typed into or its action button?
- Has this been seen on gesture navigation *and* three-button navigation?

**🟠 Accessibility**
- Does every interactive node have a 48 dp target, a `Role`, and a label that says what it does rather than what it is?
- Is every custom gesture also reachable as a semantics custom action or a visible control?
- Are decorative images `contentDescription = null` rather than `""`?

**🟠 Hardcoded and concatenated strings**
- Is every user-visible string from `strings.xml`, and every quantity from a `<plurals>` resource?
- Is any localised string being built by concatenation or Kotlin interpolation rather than positional formatting?

**🔴 R8 and keep rules**
- Does this diff add a type reached only by reflection, `Class.forName`, serialisation, or JNI?
- Are new model types annotated for codegen (`@Serializable`, `@JsonClass(generateAdapter = true)`) rather than relying on reflection?
- If a keep rule was added, is it the narrowest rule that works, and was the minified build actually run?

**🔴 Tests on the risky path**
- What is the riskiest behaviour in this diff, and can it fail a test independently of a device?
- If it involves a `Flow`, is it asserted with Turbine rather than a manual collect and a sleep?
- If it is visual, is there a screenshot baseline, including the 200% font-scale variant?

**Review size.** Diffs above roughly 400 changed lines should be split, and a diff that mixes a refactor with a behaviour change should always be split — the reviewer cannot tell which lines are the behaviour. Where a large mechanical change is unavoidable (a rename, a formatter run), make it a separate commit with no behavioural content so it can be reviewed by reading the command that produced it.

### 6 · ⚠️ Caveats & gotchas

- **A checklist in a PR template gets tick-boxed.** Ticks are cheap. Ask for the *evidence* instead — the trace, the screenshot, the test name — for the two or three items that matter for this diff.
- **"LGTM" on a 900-line diff is not a review.** If a diff is too large to review honestly, the correct review comment is to ask for it to be split.
- **Automated comments crowd out human ones.** A bot that posts twenty style notes buries the one comment about a leak. Make style failures build failures, not comments.
- **The author's context is invisible to the reviewer.** A PR description that states the risky part and what was verified converts a hunt into a check, and it is the single cheapest improvement to review quality.
- **Rubber-stamping is contagious and measurable.** If approvals routinely arrive within a minute of a large diff being opened, the process has stopped functioning regardless of what the template says.
- **Review is not a substitute for design.** A design problem raised in review is being raised at the most expensive possible moment. If reviews keep surfacing structural questions, the team needs design docs, not stricter reviews.

### 7 · 🧠 Misconceptions

- **"More reviewers means better review."** Beyond two, diffusion of responsibility dominates. One reviewer who owns the area plus one specialist when the diff touches a specialist risk area beats five approvals.
- **"Reviewers should catch bugs."** Reviewers catch *design and risk* problems; tests catch bugs. A team that relies on review to catch regressions has a testing problem it is paying for in reviewer hours.
- **"Style comments are harmless."** They consume the reviewer's attention budget and the author's goodwill, both of which are needed for the substantive comment later in the same review.
- **"A green CI means the diff is safe."** CI checks the automated subset. Process death, lifetime, and permission-denial paths are almost never covered by it.
- **"Approving means I agree with everything."** Approval means you believe the risk is acceptable to merge. Making that explicit ("non-blocking:" prefixes) speeds reviews up more than any tooling change.

### 8 · ✅❌ Pros & cons

| Dimension | Risk-area review with mechanical checks automated | Ad-hoc review |
|---|---|---|
| Reviewer time per PR | Lower after automation lands; attention concentrated | Higher and less effective |
| Defect classes caught | Leaks, main-thread work, process death, R8 — the ones that reach production | Whatever is visible in the diff |
| CI time | A few minutes more per PR for lint, detekt, ABI check, screenshots | Minimal |
| Author cycle time | Slightly longer to open (checks must pass) | Faster to open, slower to merge after review churn |
| Consistency | High: the same questions regardless of reviewer | Varies by reviewer and by day |
| Failure mode | Checklist theatre; ticks with no evidence | Style bikeshedding while a leak merges |
| Runtime/binary cost | None | None |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Diff touches lifecycle, threading, or persistence | Full risk-area questions; ask for the process-death test | A general read-through |
| Diff is a formatter or rename | Review the command that produced it, not the lines | Reading 4,000 mechanical lines |
| Diff is a new public library symbol | Read the `.api` diff first; the code second | Reviewing implementation and missing the ABI change |
| Diff is UI-only | Screenshot diff plus the accessibility questions | Reading Compose code for visual correctness |
| Diff exceeds ~400 lines with mixed intent | Ask for a split before reviewing | Approving because splitting is inconvenient |
| The same comment has been made 3+ times across PRs | Write the lint rule; close the loop | Making it a fourth time |
| Hotfix during an incident | Two reviewers, minimal surgical diff, no refactoring | Normal process, or no process |

### 10 · 🔍 How to observe it

- **What automation already covers:** `./gradlew lintRelease detekt checkKotlinAbi`: anything it reports should never appear as a review comment again.
- **Main-thread violations:** `StrictMode` in a `src/debug` source set with `penaltyLog()`, then read logcat while exercising the changed screen.
- **Leaks:** LeakCanary in debug plus `DetectLeaksAfterTestSuccess` on navigation tests, so a retained Activity fails CI rather than appearing in a report nobody opens.
- **Process death:** background the app, `adb shell am kill <package>`, return via Recents.
- **Minification:** build the release variant and exercise the reflective paths; deobfuscate any crash with the archived `mapping.txt`.
- **Review health:** median time-to-first-review, median diff size, and the share of PRs approved in under a minute. The last one is the honest rubber-stamp metric.

### 11 · 📚 References

- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — many review questions here are the per-PR form of one of its tests.
- [Accessibility testing](https://developer.android.com/guide/topics/ui/accessibility/testing) — the manual pass a reviewer should ask for on any UI diff.
- [14 · Performance and Memory](14-performance-and-memory.md) · [13 · Concurrency and Background Work](13-concurrency-and-background-work.md) · [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) · [17 · Testing](17-testing.md)
- Backpack's public [component standards](https://github.com/Skyscanner/backpack-android/blob/main/.github/copilot-instructions.md) end with a checklist per component. It is a good model for turning repeated review questions into written requirements.

---

## Quality gates & release

A **quality gate** is an automatic check that must pass before the work may go on. In the opening, tests ran before each merge, and the rollout table said when to stop.

Not every check can run every time. Trying the app on ten devices takes half an hour, and if you had to wait for that before each small merge, you would find a way around it. So the checks are spread over three moments: before a change is merged (quick ones), before a release (slow ones), and while the release spreads (real users, a few at a time).

Two distinctions matter for Android. A phone that has installed a version keeps it until a higher one arrives, so you cannot take a release back from someone who has it. And a *release* rollout, in which Google Play gives the new app to a share of the users, is different from a *flag* rollout, in which everyone has the app and your server turns the feature on for a share of them.

### 1 · In one line

Pre-merge gates protect `main`, pre-release gates protect the release candidate, and a staged rollout with numeric halt criteria protects users, because a phone that has installed a version cannot be sent back to the one before.

### 2 · The problem it solves

Without staged rollout, a release is a single irreversible event: the entire install base receives a build whose behaviour on real devices you have inferred rather than measured. Emulators do not reproduce OEM behaviour, your test devices are newer than your users' devices, and the config delta between staging and production — flags, remote config, A/B allocations, certificate chains — is exactly where configuration-sensitive bugs live.

The gate structure solves a second problem: which check runs where. Running the full pre-release matrix on every commit makes CI so slow that developers batch changes or route around it; running only fast checks before release ships R8 breakage, because minification is not exercised in debug builds at all.

### 3 · Why it was designed this way

Three separate constraints produce three tiers:

- **Pre-merge is bounded by human attention.** If the checks take longer than people are willing to wait, they start something else and come back late. Five minutes is a common target, not a law. That is enough for lint, the unit tests of changed modules, an ABI check and a comparison of screenshots.
- **Pre-release is bounded by release cadence.** It runs once per candidate, so 20–40 minutes is affordable. That budget buys the things that cannot be afforded per commit: the full instrumented matrix across API levels, Macrobenchmark against the previous baseline, the minified consumer smoke test, and the Play pre-launch report.
- **Rollout is bounded by irreversibility.** Google Play cannot take a version back from a phone. If you halt a rollout, nobody else receives the version, and everyone who has it keeps it. You can also halt a release that has already reached 100%: Play then offers the previous version to people who have not updated, but again not to those who have ([Play Console Help](https://support.google.com/googleplay/android-developer/answer/16285429)). For phones that already have it, the only way is forward, to a higher version code. That single property is why halt criteria must be numeric and agreed *before* the ramp — a threshold argued about while the graph moves is decided by whoever argues hardest.

> 💡 **Play Vitals as outer bounds, not targets:** Google Play measures how an app behaves on users' phones and calls this *Android vitals*. The core vitals include the **user-perceived crash rate** and the **user-perceived ANR rate** (freezes that a user noticed), each with an overall bad-behaviour threshold and a separate per-device-model threshold; exceeding either can reduce your app's visibility on Play. Your internal alert thresholds must be tighter, both because you want to catch a regression before Play notices and because Vitals lags your own SDK-side signal by a day or two.

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
    PR["Pull request"] --> PM["Pre-merge: 5 min"]
    PM --> Main["main"]
    Main --> RC["Release candidate"]
    RC --> PRel["Pre-release: 20-40 min"]
    PRel --> Internal["Internal track"]
    Internal --> Closed["Closed testing"]
    Closed --> Canary["1%"]
    Canary --> Ramp["5 → 25 → 50%"]
    Ramp --> Full["100%"]
    Canary --> Halt["Halt + kill switch + forward hotfix"]
    Ramp --> Halt
    Full --> Monitor["Post-release monitoring"]
```

**Gate placement, and why each check sits where it does:**

| Check | Pre-merge | Pre-release | Why there |
|---|---|---|---|
| Format / lint / detekt | ✅ all modules | Re-run | Fast, deterministic, blocks the cheapest defects |
| Unit tests | Changed modules | Full suite | Full suite exceeds the pre-merge attention budget |
| Instrumented tests | Risk-based subset | Full matrix (min, current, and target API) | Emulator matrices are slow and flaky under per-commit load |
| Screenshot diff | Changed UI | Full visual contract | Per-PR diffs stay reviewable; full run catches cross-cutting theme changes |
| ABI check | Every library PR | Release baseline | An ABI break must never reach `main` |
| Macrobenchmark | No | Against previous release baseline | Needs a physical device and repeated iterations |
| Minified consumer smoke | No | ✅ | R8 behaviour does not exist in debug builds |
| Play pre-launch report | No | ✅ | Requires an uploaded artefact; catches OEM and R8 crashes |
| Security / privacy review | Triggered by risk area | Checklist sign-off | Judgement, not automation |
| `mapping.txt` archived | No | ✅ blocking | Losing it makes the release permanently undecodable |
| Kill switches verified live | No | ✅ | A kill switch never exercised is a kill switch that does not work |

**Google's Core App Quality pillars**, expressed as gates you can actually fail:

| Pillar | What it covers | Actionable gate |
|---|---|---|
| Value | Core journeys work; errors and offline states are clear and recoverable | An end-to-end test per core journey, including the offline and error branches |
| Delight | Fast startup, smooth scrolling, adaptive layouts, state preserved across configuration change and fold | Macrobenchmark startup and frame budgets in CI; state-restoration tests |
| Premium devices | Large screens, foldables, high refresh rates, desktop windowing, no letterboxing | Adaptive-layout tests at compact/medium/expanded; orientation and fold transition tests |
| Safety | Minimal permissions, transparent data handling, crash and ANR rates below the bad-behaviour thresholds | Merged-manifest permission diff; Vitals-based rollout halt criteria |

**Staged rollout with halt criteria.** The percentages are conventional; the halt criteria are what make the stage mean anything.

| Stage | Exposure | Hold | Halt if |
|---|---|---|---|
| Internal | Team devices | 1–2 days | Any crash, data loss, or signing/metadata failure |
| Closed testing | ≤ ~200 testers | 2–3 days | Any data-loss report, or a new crash cluster on a core journey |
| Canary | 1% | ≥ 24 h | Crash-free sessions drop > 0.5 pp below the previous release; ANR rate above the internal SLO; core-journey conversion down > 5% relative; startup p95 > 10% worse |
| Ramp | 5 → 25 → 50% | ≥ 24 h each | Same criteria, **plus** any single device model or API level breaching its own threshold |
| Full | 100% | 48 h watch | Same criteria; prepare a forward hotfix rather than expecting a rollback |

Play's documented bad-behaviour thresholds sit above all of those: user-perceived crash rate above **1.09%** and user-perceived ANR rate above **0.47%** of daily active users (DAU) overall, with a separate limit of **8%** on any single phone model that exists to catch a device-specific failure that is invisible in the aggregate. Two more kinds of core vital are easy to forget. **Excessive partial wake locks** (keeping the phone awake) count as bad above 5% of sessions. **Memory use**, including memory for bitmaps, now has limits as well, and so does the degree of code optimisation. From **15 February 2027** they can affect how visible the app is in the store. The memory limits depend on the phone and are in the [vitals documentation](https://developer.android.com/google/play/vitals). (Checked 27 December 2026.)

**When the canary breaks — the first thirty minutes:**

1. Halt the rollout in Play Console *before* investigating. Halting is free; a further 10% rollout slice is not.
2. Open Android vitals filtered to the new version code only. Blended-version data hides the signal.
3. If a kill switch covers the regressed path, toggle it and watch for 15 minutes; that is usually faster than any code fix.
4. Post version, exposure, crash/ANR rate, top stack trace, and rollout state in the incident channel — that message is what stops five people investigating in parallel.
5. Deobfuscate with the archived `mapping.txt` for that exact `versionCode`. If it was not archived, the stack trace is not decodable and the incident just became much longer.
6. Prepare a minimal, surgical hotfix, run the full pre-release gate on it, and restart the ramp from canary — not from where it was halted.

### 5 · Example

The measurement behind the goal "cold start under 800 ms":

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {

    @get:Rule val benchmarkRule = MacrobenchmarkRule()

    @Test
    fun coldStartup() = benchmarkRule.measureRepeated(
        packageName = "com.example.travel",
        metrics = listOf(StartupTimingMetric()),
        iterations = 10,
        startupMode = StartupMode.COLD,
        // Require, not UseIfAvailable: the test fails if the Baseline Profile is missing,
        // instead of silently measuring a build users will never install.
        compilationMode = CompilationMode.Partial(BaselineProfileMode.Require),
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

Two details carry the weight. `BaselineProfileMode.Require` turns "we forgot to ship the profile" from a silent slowdown into a red test. And this test only *measures*: it stays green however slow the start is. The gate is a second step in CI. It reads the result file that the benchmark writes and fails in two cases: the median is more than 10% above that of the previous release, measured on the same phone, or it is above the budget of 800 ms on the phone for which the budget was set. The first case notices small losses early. The second keeps ten small losses from adding up. On a shared CI machine with changing speed, neither number means anything, so use a real phone that does nothing else.

### 6 · ⚠️ Caveats & gotchas

- **Halting does not repair the phones that already have the version.** Every rollout plan needs a forward-hotfix path, and the kill switch is what buys the time to build it.
- **Vitals lags.** Play's data is typically a day or two behind. Gate the ramp on your own SDK-side crash and ANR signal, and use Vitals to confirm rather than to detect.
- **Aggregate metrics hide device-specific failures.** A crash on one OEM's Android 14 build can be catastrophic for those users and invisible at 0.2% overall. Segment by device model and API level at every stage from canary onwards.
- **A pre-merge gate above five minutes gets routed around.** Developers batch commits, push directly, or stop running it locally. Gate slowness is a correctness problem, not a convenience problem.
- **The pre-launch report is not a test suite.** It is a crawler on a handful of devices. It catches startup crashes, obvious R8 breakage, and some accessibility issues — nothing about your business logic.
- **`mapping.txt` must be archived per `versionCode`, not per branch.** Two builds from the same commit with different build numbers produce different mappings, and using the wrong one produces plausible-looking nonsense.
- **A kill switch that has never been toggled in production does not work.** Exercise it in a rehearsal, on the release branch, before you need it at 2 a.m.

### 7 · 🧠 Misconceptions

- **"Staged rollout is a soak test."** Time alone proves nothing. A stage is only meaningful if a metric can stop it, and someone is watching that metric.
- **"We can roll back if it goes wrong."** Not for phones that have the update. Halting, even at 100%, protects only those that do not have it yet.
- **"Below Play's thresholds means healthy."** 1.09% crash rate is the *visibility penalty* boundary, not a quality target. Your internal SLO should be far below it.
- **"Crash-free sessions is the metric."** ANR rate is a separate core vital with a separate threshold, and an ANR spike with stable crashes is the classic signature of main-thread blocking, a slow migration, or binder contention.
- **"Pre-launch report passing means it is safe."** It exercises a crawl of a few screens on a few devices. It is a smoke test with good device coverage, nothing more.
- **"The release runbook is for the release manager."** It is for whoever is on call at 2 a.m., who has never seen this feature. Write it for them.

### 8 · ✅❌ Pros & cons

| Dimension | Tiered gates + staged rollout | Ship to 100% on green CI |
|---|---|---|
| Blast radius of a bad build | ~1% rollout cohort for ~24 h | 100% within hours |
| Time to full rollout | 4–7 days | Hours |
| CI cost | A few minutes per PR; half an hour or so per release candidate | Minimal |
| Operational cost | Someone must watch dashboards during each ramp | None until the incident |
| Detection | Regressions found at 1% with real device diversity | Found by users, then by support, then by you |
| Hotfix cost | Small: halt, kill switch, forward fix | Large: the whole install base is affected |
| Failure mode | Ramp fatigue — stages advanced without anyone reading the metrics | One bad release defines the quarter |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Regular feature release | Full ladder: internal → closed → 1% → 5/25/50 → 100% | Straight to 100% because CI was green |
| Critical hotfix for an active incident | Start at 0.5–1%, watch for 2–4 h, then accelerate deliberately | Skipping staging entirely under time pressure |
| Change is fully behind a flag | Ship the binary at normal pace; stage the **flag**, not the release | Staging a release whose new code is dormant |
| Server-driven change | Stage on the server; do not couple it to the app release cycle | Waiting for a client release to change a server behaviour |
| Library release | Pre-release gates apply; there is no rollout percentage — publication is global and immutable | Treating a Maven release like an app rollout |
| Very small user base | Vitals will be statistically thin; lean on internal and closed tracks and on SDK-side signal | Trusting a 1% canary that represents twelve sessions |
| Pre-merge gate now exceeds 5 minutes | Move the slowest check to pre-release or to a nightly | Accepting the slowdown and watching people route around it |

### 10 · 🔍 How to observe it

- **Play Console → Android vitals**, filtered to a single version code, with the per-device-model view checked whenever a metric moves without a code change.
- **Pre-launch report** in the Play Console after each candidate upload — the crawler's crashes are usually startup or R8 problems.
- **Your own SDK-side dashboard** (Crashlytics or equivalent) for the ramp decisions, because it is 1–2 days ahead of Vitals.
- **Startup and frame budgets:** Macrobenchmark output in CI, compared against the stored previous-release baseline.
- **Download size:** `bundletool get-size total` on the release AAB, gated against the budget from the design doc.
- **Rollout state:** the halt criteria and the current exposure should be visible on a shared dashboard, not in one person's browser tab.

### 11 · 📚 References

- [Android vitals](https://developer.android.com/google/play/vitals): the core vitals and their limits, overall and per phone model.
- [Halting a fully rolled-out release](https://support.google.com/googleplay/android-developer/answer/16285429) and [staged rollouts](https://support.google.com/googleplay/android-developer/answer/6346149) in Play Console Help.
- [Android quality guidelines](https://developer.android.com/quality) — the four pillars.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — the per-test IDs behind the pillar table above.
- [In-app updates](https://developer.android.com/guide/playcore/in-app-updates) — flexible vs immediate flows, when the release itself needs a client-side push.
- [15 · Crash, ANR, Observability](15-crash-anr-and-observability.md) · [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) · [20 · Firebase and Play Services](20-firebase-and-play-services.md) · [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md) · [29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) (16 KB `.so` pre-release gate)

---

## Accessibility & localisation as process

Two days before the release, the tester sets the font to the largest size. The button "Mark as read" is cut off after "Mark as". In German it is cut off even at the normal size. And with TalkBack, the screen reader for blind users, the button cannot be reached at all.

Each repair is small, but the row has to be drawn again, so the designer is needed, then new pictures, then new translations. If someone had tried large text on the first day, it would have cost five minutes.

This topic shows when each of these checks is cheapest and how to do them without knowing German or being blind. **Localisation** means adapting an app to other languages and regions. **RTL** (right to left) is the writing direction of Arabic and Hebrew, in which the whole layout is mirrored.

### 1 · In one line

Both are definition-of-done items with numeric acceptance criteria, because both are cheap to design in and expensive to retrofit into finished layouts and finished strings.

### 2 · The problem it solves

Treated as end-of-cycle QA tasks, accessibility and localisation fail in the same way and for the same reason: by the time anyone checks, the layouts have already encoded assumptions that are wrong. A row height derived from a 14 sp English label breaks at 200% font scale and breaks again in German. A swipe-only action is unreachable for Switch Access, and making it reachable means adding a control, which means redesigning the row. A sentence assembled by concatenation cannot be translated at all, because word order is not universal — and the fix is a string resource change in every locale.

Late discovery is also *expensive in calendar time* rather than engineering time: translation has a turnaround, and a string change after handoff means either a delayed release or an untranslated screen.

### 3 · Example

Turn on pseudolocale resources for debug builds so the check is one setting away rather than a special build:

```kotlin
// app/build.gradle.kts
android {
    buildTypes.getByName("debug") {
        isPseudoLocalesEnabled = true   // generates en-XA and ar-XB resources for this build type
    }
}
```

Then select the pseudolocale in Settings → System → Languages (developer options enabled). Everything that does not change is hardcoded.

The component side, where both concerns are satisfied by construction rather than by audit:

```kotlin
@Composable
fun NotificationRow(
    notification: NotificationItem,
    onMarkRead: () -> Unit,
    modifier: Modifier = Modifier,
) {
    val readState = stringResource(R.string.state_read)
    val markReadLabel = stringResource(R.string.mark_as_read)
    // Plural resource, not string concatenation: Arabic has six forms, Russian four.
    val unreadLabel = pluralStringResource(
        R.plurals.unread_notifications,
        notification.unreadCount,
        notification.unreadCount,
    )

    Row(
        modifier = modifier
            .fillMaxWidth()
            .minimumInteractiveComponentSize()      // 48 dp floor even when the content is short
            .clickable(
                onClickLabel = stringResource(R.string.open_notification),
                role = Role.Button,
                onClick = { /* open */ },
            )
            // The swipe gesture is invisible to TalkBack and Switch Access unless declared here.
            .semantics {
                stateDescription = if (notification.isRead) {
                    readState
                } else {
                    unreadLabel
                }
                // Offered only when it does something.
                customActions = if (notification.isRead) {
                    emptyList()
                } else {
                    listOf(CustomAccessibilityAction(markReadLabel) { onMarkRead(); true })
                }
            },
        verticalAlignment = Alignment.CenterVertically,
    ) {
        // paddingStart/End equivalents: Compose is direction-aware by default, so this mirrors in ar-XB.
        Text(notification.title, Modifier.padding(start = 16.dp).weight(1f))
    }
}
```

Two things are deliberate: `stateDescription` carries the unread state so it is not communicated by a colour dot alone, and the swipe action is duplicated as a semantics custom action, because a pointer-input gesture does not exist in the semantics tree.

### 4 · Why it was designed this way

The platform gives you deterministic, cheap simulations of both problems — and both were designed specifically so the check can happen before the expensive input arrives.

**Pseudolocales** exist so layout problems can be found *before* translation. `en-XA` adds accents, expands text, and brackets each message unit, which exposes both truncation and message-splitting bugs; `ar-XB` reverses text direction so the whole layout can be checked for mirroring without anyone on the team reading Arabic. Untranslated text stands out immediately, because anything not pseudolocalised is a hardcoded string. Both are ordinary BCP 47 locales, so nothing special is needed to run them.

**Accessibility semantics** are a separate tree from the layout tree for the same reason: they let assistive technology receive a description of *purpose* rather than of pixels. That is why a custom gesture is invisible to TalkBack unless you declare it — the gesture exists in the pointer-input layer, which the semantics tree knows nothing about.

The numeric thresholds are not arbitrary either. 48 dp is about 9 mm on a screen, close to the width of a fingertip, so people without any disability miss smaller targets too. The 4.5:1 and 3:1 contrast ratios come from WCAG's model of contrast sensitivity loss. 200% font scale is the platform's supported maximum, so any layout that breaks below it is broken for a user who is using a documented setting.

### 5 · 🏗️ How it works internally

**Where each check belongs in the cycle.** The left column is the point at which the check is cheapest; every row moved rightwards multiplies its cost.

| Process point | Accessibility | Localisation |
|---|---|---|
| Framing | Which assistive technologies are in scope; is this a compliance requirement? | Which locales; are any RTL; who owns legal/regulatory copy |
| Design | Contrast ≥ 4.5:1 body / ≥ 3:1 large and UI; 48 dp targets; focus order; state announced not just coloured | Layouts that tolerate ~40% text expansion; no text baked into images |
| Implementation | `Role`, `contentDescription`, `stateDescription`, custom actions for every gesture | `strings.xml` only, positional formatting, `<plurals>`, `start`/`end` |
| Test | TalkBack, Switch Access, font scale 200%, automated checks in instrumented tests | `en-XA`, `ar-XB`, longest-translation set, plural quantities |
| Release | Accessibility bugs triaged at the same severity as visual bugs | Translation complete for every declared locale; no fallback text shipped |

**A real accessibility audit — five passes, not one TalkBack run:**

1. **Linear traversal.** Swipe right through the entire screen. Every interactive element receives focus, in reading order; decorative elements and containers receive none.
2. **Roles and state.** Each control announces what it is ("button", "switch") and its current state ("checked", "expanded", "3 unread"). A colour-only state is a failure.
3. **Custom actions.** Swipe-to-dismiss, drag-to-reorder, pull-to-refresh — none of these exist for assistive technology unless declared as semantics custom actions or duplicated as a visible control.
4. **Switch Access scan.** Two-switch scanning reaches every element and traps in none. This finds focus cycles that TalkBack's linear traversal hides.
5. **Font scale 200%.** No clipping, no overlap, no text truncated mid-word in a way that changes meaning. Combined with the largest supported display size, this is the real worst case.

**A real localisation audit:**

1. **`en-XA`.** Anything not accented is a hardcoded string. Anything truncated is a layout bug. Anything appearing as several bracketed fragments is a concatenated sentence.
2. **`ar-XB`.** Layout mirrors: leading icons move right, chevrons point left, progress fills right-to-left. Anything that stays put is using `left`/`right` instead of `start`/`end`.
3. **Longest translations.** German and Finnish routinely run 30–40% longer than English, and compound words do not break on spaces. Ask for a worst-case set before design handoff, not after.
4. **Plurals.** Test quantities 0, 1, 2, and 11. Languages differ in how many plural forms they have — Arabic has six, Russian four — which is precisely why `if (n == 1)` is not a localisation strategy.
5. **Bidi user content.** If users can enter Arabic or Hebrew text into an LTR layout, check that the mixed run renders correctly and that punctuation lands on the right side.

### 6 · ⚠️ Caveats & gotchas

- **`contentDescription = ""` and `null` are different.** `null` removes the node from the accessibility tree (correct for decoration); `""` leaves a focusable node that announces nothing (a trap).
- **An automated accessibility check cannot judge a label.** It verifies presence, size, and contrast. Whether "Button" is a useful description is a human judgement, and it is the one that matters.
- **Pseudolocales do not test translation quality.** They test *layout* and *extraction*. A screen that survives `en-XA` can still be gibberish in French.
- **Compose is direction-aware by default; interop is not.** `padding(start = …)` mirrors, but a `View` in an `AndroidView`, a manual `Canvas` draw, or a hardcoded drawable can all break RTL independently.
- **Font scale and display size are two settings.** Users combine them. Test the worst realistic combination, not each in isolation.
- **Screenshot tests only cover the variants you generate.** An RTL, dark, 200% variant only exists if the test declares it.
- **Non-text contrast is often missed.** Icons, focus indicators, and control borders need ≥ 3:1 as well; a mid-grey icon on white commonly fails.

### 7 · 🧠 Misconceptions

- **"Accessibility means blind users."** It covers low vision, motor impairment (Switch Access, external keyboards), cognitive load, and — through font scale and touch targets — a large fraction of ordinary users in imperfect conditions.
- **"TalkBack works, so we are accessible."** TalkBack is one service. Switch Access finds focus traps that linear traversal never reaches, and font scale finds layout failures neither of them shows.
- **"RTL is only about text direction."** It mirrors layout direction, icon direction, animation direction, and gesture semantics. A back chevron pointing the wrong way is a functional bug.
- **"We only ship English, so localisation does not apply."** String extraction, `<plurals>`, and `start`/`end` still matter — for font scale, for accessibility services, and for the day the product ships a second locale in a quarter rather than a year.
- **"`<plurals>` handles all languages."** It handles the language's *quantity categories*, but only if you use it. `if (count == 1)` is wrong in most languages and unfixable by translators.
- **"We can add accessibility at the end."** Focus order and custom actions are layout decisions. Retrofitting them means changing layouts, which means re-doing visual QA.

### 8 · ✅❌ Pros & cons

| Dimension | Accessibility & localisation as DoD | As an end-of-cycle QA pass |
|---|---|---|
| Engineering cost | A little more work on each screen | A concentrated repair phase, and all pictures checked again |
| Rework | Minimal; layouts are designed for the worst case | Layout changes after design sign-off |
| Release risk | Low | Late-breaking layout bugs; untranslated strings blocking the release |
| Test-matrix size | Larger: RTL, dark, 200% screenshot variants per component | Smaller, and blind to those axes |
| CI time | Screenshot variants multiply run time and baseline storage | Lower |
| Reach | Usable at documented system settings; eligible for accessibility-related store surfaces | Bug reports from users you did not test for |
| Failure mode | Checkbox compliance — labels present, meaningless | Discovering at the freeze that a core action is unreachable |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Any user-facing component | Semantics, 48 dp, contrast, string resources — at implementation time | A pre-release audit |
| Custom gesture (swipe, drag, long-press) | Semantics custom action **and** a visible alternative control | Assuming the gesture is discoverable |
| Design-system component | Screenshot baselines for default, dark, RTL, and 200% font | One default-state baseline |
| Single-locale product | Extraction, plurals, and `start`/`end` still apply | Hardcoded strings "because we only ship English" |
| Adding a second locale | Pseudolocale pass first; it finds the layout bugs before translation money is spent | Sending strings to translation and finding layout bugs afterwards |
| Purely decorative image | `contentDescription = null` | `""`, which leaves a silent focusable node |
| Data-dense screen (charts, tables) | Design a semantics summary; a per-cell announcement is unusable | Labelling every cell |

### 10 · 🔍 How to observe it

- **TalkBack:** Settings → Accessibility → TalkBack, then linear-swipe the whole screen. Turn on *Display speech output* in TalkBack's developer settings to read announcements on screen while testing.
- **Switch Access:** two-switch scanning across the screen; look for elements that cannot be reached or cannot be advanced past.
- **Font scale and display size:** Settings → Display → Font size at maximum, combined with the largest display size.
- **Accessibility Scanner** (Play Store app) for contrast, touch-target, and label findings on a running build; automated accessibility checks in instrumented tests for regression coverage.
- **Pseudolocales:** `isPseudoLocalesEnabled = true` on the debug build type, then select English (XA) or AR (XB) in system language settings.
- **Screenshot baselines:** one variant per component for default, dark, RTL, and 200% font — the regression net that keeps all of the above from silently degrading.

### 11 · 📚 References

- [Accessibility testing](https://developer.android.com/guide/topics/ui/accessibility/testing) — manual (TalkBack, Switch Access), analysis tools, automated Compose testing, and user testing.
- [Pseudolocales](https://developer.android.com/guide/topics/resources/pseudolocales) — what `en-XA` and `ar-XB` simulate, and `pseudoLocalesEnabled` / `isPseudoLocalesEnabled` in the build type.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — accessibility and adaptive-layout tests as release criteria.
- [05 · Compose UI, Performance, Adaptive](05-compose-ui-performance-and-adaptive.md) — semantics, custom actions, and adaptive layout mechanics.
- [06 · App Components, Manifest, Resources](06-app-components-manifest-resources.md) — resource qualifiers, plurals, and ICU formatting.
- WCAG 2.x contrast requirements (4.5:1 body text, 3:1 large text and non-text UI) — cited by name; Material 3's accessibility guidance restates them for Android.

---

## Exercises

**1.** Turn this request into a problem statement with a number, a goal, and one thing you will *not* do. Say which question you would ask first. "The search is slow and people are complaining."

<details>
<summary>Answer</summary>

First question: slow at which moment? Until the first result, while typing, or when scrolling the results? Then measure that. A possible result: "From the last letter typed to the first result takes more than 1.9 s in one search out of ten (last 28 days). Two thirds of that is the server." Goal: "under 1.0 s for nine searches in ten, measured with the same event". Not a goal: "better ranking of the results". Your numbers will differ. What matters is that the goal uses the same measurement as the problem, and that you know which part of the time is yours.

</details>

**2.** Find the weak points in this design: "We cache the user's saved flights in a singleton `HashMap`. When a flight changes, the server sends a push message and we update the map. The screen shows the map."

<details>
<summary>Answer</summary>

The map is lost when Android stops the process, so without a network the screen is empty although the user saved the flights. Push messages may arrive late or not at all, so the map can be wrong for a long time with nothing to correct it. A `HashMap` that several threads change can be damaged. Nothing says how the screen learns of a change, or what happens at sign-out.

A better version: a database table as the source, observed by the screen. The push message only triggers a sync, and a sync also runs when the screen opens. The rows belong to an account and are deleted at sign-out.

</details>

**3.** An inbox has 200,000 daily users. You release to 1%. A new fault crashes the app for one user in 5,000. How many crashes do you expect at 1%, and at 10%? At which stage could you notice it?

<details>
<summary>Answer</summary>

1% is 2,000 people, and 2,000 ÷ 5,000 = 0.4. So probably none. 10% is 20,000 people, and 20,000 ÷ 5,000 = 4. Four identical new crash reports are enough to notice *if* you look for new crash types in this version. The overall crash rate would hardly move: four among the 20,000 people with the new version are 0.02%, and among all 200,000 users 0.002%. That is why a rollout table should name both, new crash types and the rate.

</details>

**4.** Which of these need a design document, which an ADR, which neither? (a) Move all JSON parsing from Gson to kotlinx.serialization. (b) Change the colour of a button. (c) Let users pay with a saved card. (d) Fix a crash when the list is empty. (e) Support only Android 9 and newer from now on.

<details>
<summary>Answer</summary>

(a) An ADR, because it binds all future code and someone will ask why. With many modules, a short plan for the order as well. (b) Neither; a picture in the pull request. (c) A design document, reviewed by security and the backend, because money and private data are involved, and an ADR for the parts that last, such as where card data may never be stored. (d) Neither; a test that fails before the repair. (e) An ADR with the number of users affected and a date for looking at it again.

</details>

**5.** Rewrite each review comment so that it helps: (a) "This is wrong." (b) "Why not use a use case here?" (c) "I don't like this name."

<details>
<summary>Answer</summary>

(a) Say what happens to whom: "If the process ends while this screen is in the background, the entered address is lost, because it is only in the ViewModel. Can you put it in `SavedStateHandle` and add a test?" (b) Say what you fear, or drop it: "The same limit of ten is checked in `CartViewModel`. If it changes, we will forget one. Shall we move it to one place?" (c) Mark it as a matter of taste and offer something: "Optional: `unreadCount` would tell me more than `value`."

</details>

**6.** The new version is at 10%. The crash rate is unchanged, but the ANR rate (screens that stopped responding) rose from 0.20% to 0.55%, almost all of it on one phone model. The feature is behind a flag, but the slow code is a database migration that runs at the first start. What do you do, and does the flag help?

<details>
<summary>Answer</summary>

Halt the release in Play Console first, so that no more phones get this version. The flag does not help: the migration runs with the flag off too, because it belongs to the app version and not to the feature. Phones that have the version keep it. If the migration has finished there, they run normally from now on.

Then find out why that model is slow (old storage? more data?), make the migration smaller or show progress while it runs off the main thread, and release a higher version, starting at 1%. For the next rollout plan: a change to the database cannot be protected by a flag, so it needs slow stages and a test with a large, old database.

</details>

---

## Designing an app from scratch

A travel app is to be built. The designer has drawn eight beautiful screens, and the team starts with the first. In week six someone asks whether a ticket can be shown without a network, at a gate underground. It cannot: the tickets were never stored, the server gives them no stable id, and the start of the app waits for a request.

The screens did not show any of that. For a new app, the order of the decisions matters more than any single one: first what it must be able to do under which conditions, then the data, then one thin path through the whole system, and only then all the screens.

The conditions are called **non-functional requirements**, NFR for short. A *functional* requirement says what the app does ("show my ticket"). A non-functional one says how well and where: without a network, in under a second, on a phone from five years ago, in Arabic. The thin path is called a **walking skeleton**: one real screen, with a real database, a real request and a real release build, and almost no features.

### 1 · In one line

Fix the non-functional constraints and the data contract before anyone draws a screen, then prove the whole stack with one vertical slice before building breadth.

### 2 · The problem it solves

Screen-first design produces an architecture that is discovered rather than chosen. The recognisable sequence: eight screens exist and look right; then the API turns out to return an offset-paginated list that cannot be reconciled with an offline cache; then process death loses the half-filled form because nothing was ever put in `SavedStateHandle`; then someone asks what the startup budget is and the answer is 2.4 s on the device the users actually own. Each of those is cheap to decide in week one and expensive in month four, because by then the UI states have become promises that the backend, the storage layer, and the release process must satisfy.

### 3 · Why it was designed this way

Five pressures of the platform shape an Android app ([chapter 00](00-introduction.md#the-five-forces-that-shaped-every-android-api) introduces them), and none of them is visible in a drawing of a screen: **process death** (your state is gone whenever the user backgrounds the app), **frame deadlines** (16.6 / 11.1 / 8.3 ms depending on the panel), **memory pressure** (`onTrimMemory`, the low-memory killer, per-app heap limits), **the sandbox** (permissions, scoped storage, exported components), and **fragmentation** (API level, OEM, form factor, locale).

Ordering the design around those forces is not bureaucracy; it is the only order in which the decisions are independent. Non-functional requirements constrain the domain model (offline requires stable IDs), the domain model constrains the module topology (what does `:core:data` own?), the topology constrains the navigation graph, and only then do screens have a shape that will not need to be re-derived.

### 4 · 🏗️ How it works internally

```mermaid
flowchart TD
    A["Product framing: users, jobs, success metric"] --> B["Non-functional requirements"]
    B --> C["Domain model + backend contract"]
    C --> D["Architecture + module topology"]
    D --> E["Tech-stack decision record"]
    E --> F["Walking skeleton: one vertical slice"]
    F --> G["Instrumentation from day one"]
    G --> H["Release plan + staged rollout"]
    H -->|production evidence| B
```

Each step produces an artefact that the next step can be checked against — that is what makes the sequence a design process rather than a plan.

| Step | Decision it forces | Artefact | Gate that proves it happened |
|---|---|---|---|
| Product framing | Who, what job, which metric moves | One-page brief | The success metric is instrumented before launch |
| **Non-functional requirements** | `minSdk`, device tier, offline behaviour, cold-start and download-size budgets, privacy posture, accessibility scope, form factors, locale set | Budget table + test matrix | CI has a Macrobenchmark threshold and an APK/AAB size gate |
| Domain model + backend contract | Stable IDs, pagination style, error envelope, versioning, auth, cacheability | Contract doc + fixtures | Contract tests run against staging |
| Architecture + topology | Layer boundaries, module graph, navigation keys | Module graph + ADR | The graph is a DAG and CI fails on a new cycle |
| Tech stack | Every default below, with a reason | Decision record | Each row has a named alternative and a trigger to revisit |
| **Walking skeleton** | Nothing — it proves the seams | One vertical slice in `main` | One end-to-end test passes on a release build |
| Instrumentation | Event taxonomy, crash/ANR reporting, traces, flags | Dashboards | Crash reporting is live before the first internal build |
| Release plan | Tracks, ramp, halt criteria, kill switches, how a corrected version gets out | Runbook | The kill switch was toggled once in a rehearsal |

**Non-functional requirements, concretely.** These are the ones that change the architecture, not the ones that change a config value:

| Requirement | Decide | Architectural consequence if you get it wrong |
|---|---|---|
| `minSdk` / device tier | The 10th-percentile device, not the median | Everything measured on a flagship is a fiction; `java.time` needs desugaring below API 26 |
| Offline behaviour | Read-only cache, or offline writes with an outbox | Offline writes force conflict resolution, idempotency keys, and a sync worker into the domain model |
| Cold-start budget | A number in ms on the named device | Decides whether DI graph construction, SDK init, and first query may be on the startup path |
| Download size budget | A number in MB from `bundletool get-size total` | Decides dynamic feature modules, image formats, and how many SDKs you can afford |
| Privacy posture | What leaves the device, and what the Play Data safety form will say | Decides analytics taxonomy, crash-key redaction, and whether content may be logged at all |
| Accessibility scope | TalkBack + Switch Access + 200% font as a hard floor | Decides semantics work per component, not per release |
| Form factors | Phone / tablet / foldable / desktop windowing | Decides adaptive layout from the start; at `sw≥600dp` on API 36+ orientation locks are ignored anyway |
| Locale scope | Which locales, and whether any are RTL | Decides `start`/`end` discipline, string expansion allowance, and plural handling |

**Tech-stack decision record.** The value is in the last column: a default with no revisit trigger is a habit, not a decision.

| Choice | Default | Why | Revisit when |
|---|---|---|---|
| UI | Compose + Material 3 | State-driven; the platform's active investment | A large existing View codebase, or a rendering-custom surface |
| Architecture | UDF, state holder, repository | Matches Google's architecture recommendations and survives process death | Throwaway prototype |
| DI | Hilt (Dagger KSP) | Compile-time graph, Android component lifetimes built in | KMP shared code, or a graph small enough for manual wiring |
| Persistence | Room + DataStore | Relational queries as `Flow`; typed preferences | Pure cache (files), or KMP-shared storage |
| Networking | OkHttp + Retrofit | Mature, observable via `EventListener` | KMP shared networking → Ktor Client |
| Background | WorkManager | Guaranteed, constraint-aware, survives reboot | Active user-visible work → foreground service |
| Navigation | Nav3 for new Compose work | Typed keys; back stack as state | Fragment-based app, or migration cost exceeds benefit |
| Build | Convention plugins + `libs.versions.toml` | One place to change policy across N modules | Single-module sample |
| Testing | JUnit + Turbine + Compose + Macrobenchmark + screenshots | Layered by risk | — |

**The walking skeleton** is the step teams skip, and it is the one that pays. It proves, before there is anything to lose: that the dependency direction compiles; that the DTO→entity→domain mapping actually round-trips; that a Room migration path exists; that the release build survives R8; that a test can drive the whole slice; and that telemetry arrives in the dashboard. Each of these is quick to repair in the first week and slow once thirty screens depend on it.

### 5 · Example

The whole vertical slice for a travel app, four files, no features:

```kotlin
// :core:database — one table, one observed query.
@Entity(tableName = "trips")
data class TripEntity(
    @PrimaryKey val id: String,             // server-owned stable id: required for offline sync
    val title: String,
    val startDateEpochDay: Long,
)

@Dao
interface TripDao {
    @Query("SELECT * FROM trips ORDER BY startDateEpochDay")
    fun observeTrips(): Flow<List<TripEntity>>

    @Upsert
    suspend fun upsertAll(trips: List<TripEntity>)
}
```

```kotlin
// :core:data — the seam the skeleton exists to prove.
// Room is the single source of truth; the network only writes into it.
class OfflineFirstTripRepository @Inject constructor(
    private val dao: TripDao,
    private val network: TripNetworkDataSource,
    @IoDispatcher private val io: CoroutineDispatcher,
) : TripRepository {

    override fun observeTrips(): Flow<List<Trip>> =
        dao.observeTrips().map { entities -> entities.map(TripEntity::asDomain) }

    override suspend fun sync() = withContext(io) {
        dao.upsertAll(network.fetchTrips().map(NetworkTrip::asEntity))
    }
}
```

```kotlin
// :feature:trips:impl — state holder. Nothing here knows about Room or Retrofit.
@HiltViewModel
class TripListViewModel @Inject constructor(
    repository: TripRepository,
) : ViewModel() {

    val uiState: StateFlow<TripListUiState> =
        repository.observeTrips()
            .map<List<Trip>, TripListUiState>(TripListUiState::Success)
            .stateIn(
                scope = viewModelScope,
                started = SharingStarted.WhileSubscribed(5_000),  // survives rotation without re-collecting
                initialValue = TripListUiState.Loading,
            )
}
```

```kotlin
// :feature:trips:impl — the test through all layers that must pass before screen two exists.
@get:Rule val mainDispatcherRule = MainDispatcherRule()   // viewModelScope needs a Main dispatcher

@Test
fun `network trips reach the ui state through the database`() = runTest {
    val dao = FakeTripDao()                                // starts empty, emits after each upsert
    val network = FakeTripNetworkDataSource(trips = listOf(networkTrip(id = "trip-1")))
    val repository = OfflineFirstTripRepository(dao, network, StandardTestDispatcher(testScheduler))
    val viewModel = TripListViewModel(repository)

    viewModel.uiState.test {
        assertEquals(TripListUiState.Loading, awaitItem())
        assertEquals(TripListUiState.Success(emptyList()), awaitItem())   // the empty table
        repository.sync()
        assertEquals(listOf("trip-1"), (awaitItem() as TripListUiState.Success).trips.map(Trip::id))
    }
}
```

(`MainDispatcherRule` is a small test rule that replaces `Dispatchers.Main`; [chapter 17](17-testing.md) shows it. Keep its default, `StandardTestDispatcher`: with `UnconfinedTestDispatcher` the first value, `Loading`, is replaced before the test can see it. The two fakes are ordinary classes with a list inside.)

That test is the skeleton's contract. Its database is a fake, so add one test on a device that goes through the real one. It fails if the dependency direction is wrong, if the mapping loses a field, if the DAO query does not re-emit, or if `stateIn` is configured so the UI never sees the update.

### 6 · ⚠️ Caveats & gotchas

- **A budget with no CI gate is a wish.** "Cold start under 800 ms" that nobody measures on every release becomes 1.4 s within a quarter, one 30 ms library initialiser at a time.
- **The walking skeleton must go into `main`, not a branch.** A skeleton on a branch is a prototype; its whole value is that subsequent features are forced through the seams it established.
- **Deciding `minSdk` from the Play distribution dashboard is not the same as deciding it from *your* users.** Check your own install base; a global average has no bearing on a regional product.
- **"Offline" is at least three different requirements.** Read stale content, queue writes, and full offline authoring have wildly different costs. Pin down which one before the domain model is written — offline writes force idempotency keys and conflict resolution into the API contract.
- **Instrumentation added later cannot answer questions about the past.** Analytics and crash reporting must exist before the first internal build, because the interesting question after launch is always "was this happening before?".
- **The backend contract is the hardest dependency to change late.** If pagination, error envelopes, and ID stability are not agreed in week one, the mobile app absorbs the mismatch as permanent complexity.

### 7 · 🧠 Misconceptions

- **"Architecture is the module diagram."** The module diagram is an output. The architecture is the set of constraints — dependency direction, state ownership, threading policy, what is allowed to be a source of truth — that generated it.
- **"Start with the login screen."** Login is authentication, session storage, token refresh, error states, and often a third-party SDK. It is one of the *worst* first slices. Pick the thinnest read path instead.
- **"Design non-functional requirements later, once we know the product."** They are cheapest exactly when the product is undefined, because nothing has been built that assumes otherwise.
- **"A walking skeleton is a prototype."** A prototype is thrown away. The skeleton is production code with almost no features, and every later feature reuses its seams.
- **"We'll pick the architecture once we know the scale."** You will pick it implicitly on day two by where you put the first network call. The only choice is whether that decision is written down.

### 8 · ✅❌ Pros & cons

| Dimension | Constraints-first + walking skeleton | Screens-first |
|---|---|---|
| Time to first demo | Slower; there is little to show at first | Fast; several screens early |
| Time to first *shippable* slice | Faster; the shipping path already exists | Much slower; release, R8, and offline work all land at the end |
| Rework risk | Concentrated early, while it is cheap | Concentrated late, when screens encode the assumptions |
| Build/CI cost | Higher up front: module scaffolding, convention plugins, CI gates | Lower up front, then a large one-off migration |
| Runtime/binary cost | Neutral; modularisation can slightly increase method count and R8 time | Neutral |
| Failure mode | Over-engineering the skeleton into a framework nobody needed | Discovering in month four that the API cannot support offline |
| Stakeholder optics | Requires explaining why week one has no UI | Excellent, until the schedule slips at the end |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| New production app, team of any size | Full sequence: NFRs → contract → topology → skeleton | Screens first and architecture "when it settles" |
| Throwaway demo or spike with a deletion date | Single module, hardcoded data, no persistence | Module scaffolding for code that will be deleted |
| New feature inside a mature app | Skip framing and topology; reuse them. Still write NFRs and a thin slice | Re-running the whole app-design process per feature |
| Backend does not exist yet | Design the contract as fixtures and build against a fake data source | Blocking, or coupling to a shape that will change |
| Existing app, no written NFRs | Reverse-engineer them from Vitals and current budgets, then ratchet | Setting aspirational budgets nothing currently meets |
| Multiplatform is likely within a year | Decide the shared-code boundary now (`:shared:domain`), even if unused | Retrofitting a boundary through 40 modules later |

### 10 · 🔍 How to observe it

- **Module graph:** `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`, or a Gradle build scan, to see the real graph rather than the intended one.
- **Startup against budget:** a Macrobenchmark `StartupTimingMetric` run with `CompilationMode.Partial(BaselineProfileMode.Require)`, on the named device, in CI.
- **Download size against budget:** `bundletool get-size total` on the release AAB — the APK on disk is not what users download.
- **Process death:** background the app, then `adb shell am kill <package>` and return via Recents. Rotation does not test this, and swiping from Recents deletes the saved `Bundle` instead of exercising it.
- **Contract drift:** run the contract tests against staging on a schedule, not only in the feature branch that introduced them.

### 11 · 📚 References

- [Architecture recommendations](https://developer.android.com/topic/architecture/recommendations) — Google's own list, tiered "strongly recommended / recommended / optional".
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — the baseline this chapter's NFR table is calibrated against.
- [09 · Architecture and Modularization](09-architecture-and-modularization.md) · [11 · Data and Persistence](11-data-and-persistence.md) · [14 · Performance and Memory](14-performance-and-memory.md)
- [Now in Android](https://github.com/android/nowinandroid/), Google's open-source sample app, is a working example of this structure: `:core:*`, `:feature:*`, and [`build-logic/convention`](https://github.com/android/nowinandroid/tree/main/build-logic/convention) with 16 convention plugins (counted on 27 December 2026).
- The "walking skeleton" term is Alistair Cockburn's; the Android-specific value is that it forces process death, R8, and the release build into week one.

---

## Designing a library or SDK

Everything so far assumed that you can correct a mistake with the next release. If you publish code for other developers, some mistakes stay: once their programs are compiled against your function, you cannot rename it without breaking them. [Chapter 24](24-library-design-and-publishing.md) shows that with a real crash.

So for a library the design comes even earlier and is checked harder. An **SDK** (software development kit) is a library with which others use your service. This topic is about the decisions and their order; the technical side is in chapter 24.

### 1 · In one line

Write down how your library will be called before you build it, treat every public name as a promise, and decide before the first release how long you will support it.

### 2 · The problem it solves

An app's mistakes are correctable in the next release; a library's are not. Once a symbol is published to Maven Central it is immutable and someone has compiled against it, so the cost of a wrong signature is paid by every consumer, forever, in every version you ship afterwards. The failure modes are specific and repeat across ecosystems: a `data class` in the public API whose `copy()` signature becomes ABI; a public constructor that prevents you ever adding a parameter; a third-party type in a return position that pins consumers to your dependency's version; a reflective code path with no `consumerProguardFiles` rule, which works in every debug build and crashes in every consumer's release build.

### 3 · Example

Step 1 is the README, written before any class exists:

```kotlin
// README.md — the call site is the design. If this is awkward, the API is wrong.
val analytics = DeviceAnalytics.create(context)
analytics.record(DeviceEvent.ScreenView(name = "ProductDetail"))
```

Step 2 is the smallest API that makes that call site work, and no more:

```kotlin
// explicitApi() is on, so every visibility is deliberate and reviewable in the .api diff.
public interface DeviceAnalytics {

    /**
     * Records [event]. Safe to call from any thread; the call returns immediately and
     * the write is performed on the library's own dispatcher. Never throws.
     */
    public fun record(event: DeviceEvent)

    public companion object {
        /** Any [context] will do. Only its application context is kept. */
        public fun create(context: Context): DeviceAnalytics =
            RealDeviceAnalytics(context.applicationContext)
    }
}

// Not a data class: copy() and componentN() would become permanent ABI for zero benefit.
public sealed interface DeviceEvent {
    public class ScreenView(public val name: String) : DeviceEvent
    public class Action(public val name: String, public val target: String) : DeviceEvent
}
```

Three deliberate choices are visible: the KDoc states threading and failure behaviour (behavioural contract), `DeviceEvent` avoids `data class` (ABI), and `create` keeps only the application context, so that a caller who passes an Activity does not leak it.

Step 3 — the deprecation, done properly, when the design turns out to be wrong later:

```kotlin
public class ScreenView(public val screen: Screen) : DeviceEvent {

    @Deprecated(
        message = "Screen names are now typed; string names cannot be checked at compile time.",
        // Keeps the caller's own name. A fixed screen here would rewrite every call to the same one.
        replaceWith = ReplaceWith("DeviceEvent.ScreenView(Screen.fromName(name))"),
        level = DeprecationLevel.WARNING,   // WARNING for one minor cycle, then ERROR, then removal
    )
    public constructor(name: String) : this(Screen.fromName(name))

    public val name: String get() = screen.name      // still there for code compiled earlier
}
```

The `WARNING → ERROR → removed` ladder over at least one minor cycle is what makes a deprecation a migration rather than a break. Removing something in a minor version breaks users who trusted the number.

> 🟡 *Java consumers reach an interface companion function as `DeviceAnalytics.Companion.create(...)`. If Java ergonomics are part of the audience decision, verify the generated shape against the Kotlin/Java interop guide before committing to it — this is exactly what the "try the Java call site" gate in the API review is for.*

### 4 · Why it was designed this way

The staged lifecycle — sample → API review → alpha → beta → stable → deprecated → removed — exists because changing an API becomes more expensive at each stage. Alpha changes cost a changelog line. Beta changes cost consumer migrations. Stable changes cost a major version and a migration guide for everyone.

Sample-driven design (write the README call site before the class exists) inverts the usual pressure. Implementation-first design leaks internal structure into signatures: the API ends up shaped like the code that produces it rather than like the problem the consumer has. Writing the call site first makes the consumer's ergonomics the constraint and the implementation the free variable — which is the correct direction, because you can refactor internals forever and cannot refactor signatures at all.

### 5 · 🏗️ How it works internally

```mermaid
stateDiagram-v2
    [*] --> Sample: README call site
    Sample --> APIReview: .api diff + KDoc + Java call site
    APIReview --> Alpha: opt-in marker
    Alpha --> Beta: no casual renames
    Beta --> Stable: support + deprecation policy active
    Stable --> Deprecated: @Deprecated(ReplaceWith)
    Deprecated --> Removed: next major only
```

| Stage | Gate that must pass to leave it | What breaking a consumer costs here |
|---|---|---|
| Audience | Named: Kotlin-only, Java interop required, internal, partner, or public | — |
| Contract | Binary, source, and *behavioural* compatibility promises written down | — |
| Sample | A five-line README usage that a stranger can copy | Nothing yet |
| API review | `.api` diff read line by line; KDoc on every public symbol; the Java call site tried; R8 rules present | Nothing yet |
| Alpha | `@RequiresOptIn` marker; changelog; real feedback from ≥1 external consumer | A changelog line |
| Beta | Renames stop; only additive change and documented breaks | A migration note |
| Stable | Deprecation policy and support window published | A major version |
| Deprecated | `@Deprecated(ReplaceWith(...))` plus a migration guide, for at least one minor cycle | — |
| Removed | Major version only | — |

**What "binary compatible" actually constrains.** An ABI check (`checkKotlinAbi`) keeps a `.api` file that is the ABI in text form; a `-` line on a non-experimental symbol is a break. The non-obvious members that become ABI in Kotlin: every `data class`'s `copy()` and `componentN()`; every default-argument function's synthetic `$default` bridge; every `const val` (inlined into consumers that will never recompile); every public property's getter/setter names; and every interface method (adding one breaks existing implementers unless it has a default body compiled with the right JVM default mode).

**The three compatibility axes, which are frequently confused:**

| Axis | Question | Broken by | Detected by |
|---|---|---|---|
| Source | Does consumer code still compile? | Renames, added required parameters | Consumer build |
| Binary (ABI) | Does already-compiled consumer code still link? | Signature changes, removed members | `checkKotlinAbi` |
| Behavioural | Does it still *do* the same thing? | Changed threads, error handling or order; a changed `const val`, which old programs do not see | Your tests, or the user's incident |

Behavioural compatibility is the one with no tool. It is why the KDoc obligation for a published API is specifically: nullability, threading and dispatcher, cancellation behaviour, and which exceptions escape.

### 6 · ⚠️ Caveats & gotchas

- **`implementation` vs `api` is a consumer-visible decision.** Any type that appears in a public signature must come from an `api` dependency, or consumers get a "cannot access class" error at their compile time, not yours.
- **Consumer R8 rules are your responsibility.** If the library reflects, uses JNI, or deserialises, ship `consumerProguardFiles`. A README section saying "add these rules" guarantees a percentage of consumers crash in release.
- **`flatDir` is not publishing validation.** It skips Gradle module metadata entirely, so it hides exactly the transitive-dependency problems you need to catch. Validate with `publishToMavenLocal()` and a genuinely separate consumer project.
- **Maven Central coordinates are immutable.** There is no unpublish. The recovery path for a bad release is a new patch version plus an announcement, so the pre-publication gate is the only gate that exists.
- **A `const val` change is silent.** Consumers that inlined the old literal keep the old value until they recompile, so the bug appears only in some consumers and only sometimes.
- **Experimental markers are only as good as their enforcement.** `@RequiresOptIn` on a symbol that also appears in a stable signature leaks the experimental type into the stable surface.

### 7 · 🧠 Misconceptions

- **"It compiles, so the API is stable."** Compilation proves source compatibility for *your* code. ABI stability is shown by an ABI check against a committed file; behavioural stability is proven by tests and documentation.
- **"Semantic versioning protects consumers."** SemVer communicates a promise; it enforces nothing. Without an ABI gate in CI, a minor version can and will contain a binary break.
- **"Internal libraries don't need this."** An internal library with 20 consuming modules has the same migration cost as a public one; it just bills the cost to your own team's calendar.
- **"Deprecation means it still works."** It means it still *links*. A deprecation with no `ReplaceWith` and no migration guide is a removal with a delay.
- **"More configuration options make a library more useful."** Every option is a supported combination you must test and cannot remove. A builder with twelve setters has more states than your test matrix.

### 8 · ✅❌ Pros & cons

| Dimension | Staged, sample-driven library design | Ship-and-iterate |
|---|---|---|
| Time to first release | Slower: API review, `.api` baseline, Dokka, POM, signing | Fast |
| Cost of a design error | Bounded — alpha/beta absorb it | Unbounded — paid by every consumer forever |
| CI cost | ABI check, a shrunk test app, screenshots: minutes per PR | Minimal |
| Consumer trust | High; breaking changes are announced and migratable | Erodes after the first silent break |
| Maintenance | Higher: a support window and a deprecation ladder to honour | Lower until consumers pin an old version and stop upgrading |
| Binary cost for consumers | Controlled: narrow keep rules, light transitive graph | Uncontrolled; `-keep class ** { *; }` in consumer rules blocks their shrinking |
| Failure mode | Over-staging: an API stuck in alpha for two years | A stable API that breaks in a patch release |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Public artefact on Maven Central | Full lifecycle, `explicitApi()`, an ABI check, Dokka, consumer rules, deprecation policy | Publishing from a laptop with no ABI baseline |
| Internal shared module, one repo | `explicitApi()`, and an ABI check if several teams use it; skip publishing | Treating it as app code, which is how a 20-module refactor starts |
| Partner SDK with a contract | Everything public requires, plus a support window and a security contact | Public-library process with no named support model |
| Prototype library for one consumer | Keep it `internal`, in the same repo, unpublished | Publishing 0.0.x versions that someone will depend on |
| Wrapping a third-party dependency | Expose your own types only; keep the dependency `implementation` | Re-exporting the third-party type and inheriting its versioning |
| The API needs a breaking change post-1.0 | Add the new API, deprecate the old with `ReplaceWith`, remove at the next major | Changing the existing signature and bumping the minor version |

### 10 · 🔍 How to observe it

- **ABI:** `./gradlew checkKotlinAbi` locally and as a required check; read the `.api` diff in the PR the same way you read code.
- **What consumers actually receive:** `./gradlew :library:dependencies --configuration releaseApiElements` shows the compile classpath your consumers inherit — this is where an `api`→`implementation` mistake becomes visible.
- **Release-build reality:** build a separate consumer project against `publishToMavenLocal()` with code shrinking on, and exercise every reflective path.
- **Published artefact:** after publication, resolve it from `mavenCentral()` in a fresh project with no `mavenLocal()`, and confirm the sources and Dokka jars are navigable in the IDE.
- **Surface growth:** track the line count of the `.api` file per release. Monotonic growth with no removals means nothing is ever being retired.

### 11 · 📚 References

- [24 · Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md) — the full publishing pipeline, POM requirements, and signing.
- [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) — consumer keep rules and minification.
- [21 · The Library Ecosystem](21-library-ecosystem.md) — how consumers evaluate a dependency, which is the other side of this design.
- [Structural patterns · Facade & Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) — wrapping a dependency behind your own type is a Facade, and it is the mechanism that keeps a third-party version out of your ABI.
- Kotlin's ABI validation, explicit API mode and Sonatype's Central Portal are linked in chapter 24, with the exact task names.

---

## Team conventions

Open three modules of a large app. The first is called `feature-login`, the second `inboxFeature`, the third `ui_search`. Each sets the minimum Android version in its own build file, and one of them has a different number. Nobody decided this. Every author copied what was nearest.

A **convention** is an answer that the team gives once so that nobody has to think about it again. It helps only if people can find it, and it lasts only if something checks it. The best place for a convention is therefore not a wiki but a file in the repository, a shared piece of build code, or a test.

### 1 · In one line

Write the team's standard answers down in the repository, and let a machine enforce every one that it can.

### 2 · The problem it solves

Undocumented conventions have a cost that scales with team size and turnover. Every new contributor infers the rules from whichever module they happened to open first, so the codebase drifts into dialects — three ways of naming feature modules, four build files that configure `compileSdk` differently, two competing state-holder shapes. Then upgrades become archaeology: bumping AGP means editing forty build files, and each one has diverged just enough that the edit is not mechanical.

The second, subtler cost is review load. Every convention that lives only in reviewers' heads is re-explained per contributor, per PR, forever — and it is re-explained inconsistently, which is worse than not having the convention.

### 3 · Example

A convention plugin for library modules, simpler than the one in Now in Android but of the same kind. Every module then gets SDK levels, Java version, resource prefix, test options, and lint policy from one file:

```kotlin
// build-logic/convention/src/main/kotlin/AndroidLibraryConventionPlugin.kt
import com.android.build.api.dsl.LibraryExtension
import org.gradle.api.JavaVersion
import org.gradle.api.Plugin
import org.gradle.api.Project
import org.gradle.kotlin.dsl.configure

class AndroidLibraryConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        with(pluginManager) {
            apply("com.android.library")          // since AGP 9 this includes Kotlin support
        }

        extensions.configure<LibraryExtension> {
            compileSdk = 37
            // ":core:network" -> "core_network_". Lint then reports names without the prefix.
            resourcePrefix = path.split(":").drop(1).joinToString("_") { it.replace("-", "_") } + "_"
            defaultConfig {
                minSdk = 26
                consumerProguardFiles("consumer-rules.pro")
            }
            compileOptions {
                sourceCompatibility = JavaVersion.VERSION_17
                targetCompatibility = JavaVersion.VERSION_17
            }
            testOptions.unitTests {
                isIncludeAndroidResources = true
                isReturnDefaultValues = true
            }
            lint {
                checkReleaseBuilds = true
                abortOnError = true
                warningsAsErrors = true
            }
        }
    }
}
```

```kotlin
// build-logic/convention/build.gradle.kts
gradlePlugin {
    plugins {
        register("androidLibrary") {
            id = "myapp.android.library"
            implementationClass = "AndroidLibraryConventionPlugin"
        }
    }
}

// :core:network/build.gradle.kts — the entire build file
plugins { alias(libs.plugins.myapp.android.library) }
```

Flag expiry, enforced by a test rather than by a reminder. This is the single highest-value convention to automate, because flag cleanup is the step every team skips:

```kotlin
// :core:common — the registry. A flag that is not here cannot be read.
enum class FeatureFlag(val key: String, val expiresOn: LocalDate) {
    NOTIFICATIONS_INBOX_V2("notifications_inbox_v2", LocalDate.of(2027, 3, 31)),
    OFFLINE_MAPS("offline_maps", LocalDate.of(2027, 9, 30)),
}
```

```kotlin
// :core:common — the gate. Fails the build the day a flag outlives its plan.
class FeatureFlagExpiryTest {
    @Test
    fun `no feature flag is past its expiry date`() {
        val expired = FeatureFlag.entries.filter { it.expiresOn.isBefore(LocalDate.now()) }
        assertTrue(
            "Expired flags must be deleted with their dead branch, not extended: " +
                expired.joinToString { it.key },
            expired.isEmpty(),
        )
    }
}
```

Gradle skips a test task when none of its inputs changed, and today's date is not one of them. A test that passed yesterday is therefore not run again by itself. Run this one in a daily CI build with `./gradlew :core:common:test --rerun` (in an Android library module the task is `testDebugUnitTest`).

The failure message matters as much as the assertion: it names the required action ("delete, with the dead branch") rather than leaving "extend the date" as the obvious fix.

> Below `minSdk` 26, `java.time` types such as `LocalDate` require core library desugaring — enable it in the convention plugin, or use a `yyyy-MM-dd` string in the registry.

### 4 · Why it was designed this way

The design principle is **single point of change**. A convention is worth writing down in proportion to how many places it would otherwise have to be repeated, and it is worth *encoding* in proportion to how expensive drift is.

That is exactly why convention plugins exist rather than a copy-pasted `build.gradle.kts`. Gradle's included-build plugins let module policy be written once as Kotlin and applied as a plugin ID. Changing `compileSdk` across forty modules becomes one line. The alternative — a shared script plugin or `subprojects { }` in the root build file — either breaks the configuration cache or couples every module to the root project's evaluation order.

The version catalog (`libs.versions.toml`) is the same idea applied to dependencies: one declaration site, type-safe accessors, and version alignment that is visible in a diff instead of scattered across build files.

And the reason a repo-root conventions file (`AGENTS.md`, `CONTRIBUTING.md`, `.github/copilot-instructions.md`) has become common is that it now has two kinds of reader: new engineers and coding agents, programs that write code from a description. Both fail the same way — they infer conventions from the nearest example — and both are fixed by the same artefact.

### 5 · 🏗️ How it works internally

**Real examples in public repositories**, worth reading before you invent your own. All were checked on 27 December 2026:

| File | What it encodes | Why it is a good model |
|---|---|---|
| Now in Android: [`AGENTS.md`](https://github.com/android/nowinandroid/blob/main/AGENTS.md) | Architecture, modules, build and test commands, instrumented-test setup, how to create tests, CI, and where code lives | Short, and every section answers a question a newcomer asks in week one |
| Backpack: [`.github/copilot-instructions.md`](https://github.com/Skyscanner/backpack-android/blob/main/.github/copilot-instructions.md) | Accessibility standards, API design principles, UI tokens and strings, testing requirements, documentation standards, Compose vs View, a component checklist | Each area is written as **Requirements**, so it is checkable rather than aspirational |
| Backpack: [`CONTRIBUTING.md`](https://github.com/Skyscanner/backpack-android/blob/main/CONTRIBUTING.md) | How to add a component, run the tests, publish a local version, and what to do after CI has committed new pictures | Written for someone who does it for the first time, with the commands to copy |
| Now in Android: [`build-logic/convention/`](https://github.com/android/nowinandroid/tree/main/build-logic/convention) | 16 convention plugins: application, library, Compose, feature api and impl, Hilt, Room, lint, Jacoco, Firebase, flavors, test, JVM library, root | Policy as code, split by concern rather than one god-plugin |
| Now in Android: [`gradle/libs.versions.toml`](https://github.com/android/nowinandroid/blob/main/gradle/libs.versions.toml) | Versions, libraries, plugins, and bundles | One diff shows every dependency change in a PR |

They also show how such files age. On that date, Now in Android's `AGENTS.md` said that navigation is handled by "Jetpack Navigation 2", while the app's build file used Navigation 3. A newcomer or a coding assistant who trusts the file would start with the wrong library. State in the file which source wins when it disagrees with the code, and correct the file in the same pull request that changes the code.

**The conventions that are worth having, with the enforcement that makes each one real.** The enforcement column is the point: a convention in the left column with nothing in the right column is a preference.

| Convention | What to decide | Enforced by |
|---|---|---|
| Module & package naming | `:core:*` / `:feature:<name>:{api,impl}` and the package prefix per module | A convention plugin that sets `namespace` and `resourcePrefix` from the Gradle path |
| Resource prefixes | Per-module prefix so resource names cannot collide | `resourcePrefix` in the library convention plugin; AGP warns on violations |
| Version catalog discipline | All versions in `libs.versions.toml`; no inline versions; no dynamic versions | A CI grep for `implementation("` with a version literal; dependency-guard baseline |
| Branching | Trunk-based: short-lived branches off `main`, merged behind flags | Branch protection; a maximum branch-age dashboard |
| Commit messages | Conventional Commits, because the changelog and the version bump are generated from them | A commit-message hook plus a CI check on the PR title |
| PR template | Required fields: risk, what was verified, design doc or ADR link, rollout plan | `.github/pull_request_template.md`; required-field check in CI |
| CODEOWNERS | Which humans must approve which paths | `.github/CODEOWNERS` and branch protection requiring owner review |
| Feature-flag lifecycle | Name format, default, owner, expiry date, and who deletes it | A registry in code plus a test that fails on an expired flag (see the example below) |
| Tech-debt register | One row per item: cost, interest rate, the change it will block | A ticket label plus a standing commitment of one item per sprint |
| Dependency updates | Cadence, who reviews, and what a bump must not change silently | Automated update PRs; merged-manifest diff on every bump |
| Onboarding | What a new engineer must be able to do on day one, day five, day thirty | The `AGENTS.md` build/test commands must work from a clean clone; test them in CI |

**Feature flags deserve their own lifecycle** because they are the convention most often skipped at exactly the step that matters:

| Stage | Owner | Gate |
|---|---|---|
| Created | Feature engineer | Name follows the convention; default documented; **expiry date recorded in code** |
| Development | Feature engineer | All new paths behind the flag; rollout plan written before merge |
| Canary | Engineer + PM | ≤ 5% exposure; telemetry can distinguish the two branches |
| Full rollout | PM + engineer | 100% for ≥ 2 weeks with no regression |
| **Cleanup** | Feature engineer | Old branch deleted, flag removed from remote config, tests updated |
| Kill switch | Platform | Permanent by design, documented in the runbook, exercised in a rehearsal |

### 6 · ⚠️ Caveats & gotchas

- **A convention plugin that does everything gets applied by modules that need a third of it.** Split by concern — `android.library`, `android.library.compose`, `android.library.publish` — the way Now in Android does.
- **Convention plugins need tests.** They break silently on an AGP or Kotlin upgrade, and the symptom appears in an unrelated module. `ProjectBuilder` or a Gradle TestKit integration test is the difference between a five-minute and a five-hour upgrade.
- **No extension point means teams work around the plugin.** A module with a legitimate difference will copy the plugin's contents into its build file, and now you have drift plus a plugin. Provide an explicit opt-out.
- **A conventions file that is not tested rots within a quarter.** The build and test commands in `AGENTS.md` should be exactly the commands CI runs, or they will diverge and mislead the next newcomer.
- **`libs.versions.toml` discipline erodes at the edges.** A single inline version in one module defeats the "one diff shows every change" property. Grep for it in CI.
- **Conventional commits without generation are ceremony.** The format is worth enforcing only if something consumes it — a changelog, a version bump, or release notes.

### 7 · 🧠 Misconceptions

- **"Conventions constrain good engineers."** They remove decisions that carry no information. Nobody's judgement is expressed through the argument order of `compileOptions`.
- **"We'll write the docs once things settle."** Nothing settles. The conventions file is most valuable while things are moving, because that is when inference from existing code is least reliable.
- **"A wiki page is the same thing."** It is not versioned with the code, not reviewed with the code, and not read by anyone in an editor. Conventions belong in the repository.
- **"Convention plugins are just for large teams."** They begin to pay off when you would copy the same block into a third build file, however small the team is.
- **"Feature flags are free."** Every live flag doubles the reasoning and testing surface of the code it guards. Two overlapping flags produce four states, and your test matrix covers one of them.

### 8 · ✅❌ Pros & cons

| Dimension | Encoded conventions | Tribal conventions |
|---|---|---|
| Build maintenance | One file per policy; an AGP bump is one edit | N build files, each subtly different |
| Configuration time | Slightly higher: `build-logic` is an included build that must be configured first | Marginally lower |
| Onboarding | Day-one productivity from `AGENTS.md` and a working command list | Weeks of inference and correction |
| Review load | Falls: mechanical rules are enforced, not discussed | Constant re-explanation, inconsistently |
| Upgrade cost | Concentrated in `build-logic`, where it is testable | Distributed across every module |
| Flexibility | Requires deliberate extension points | Total, including the freedom to drift |
| Failure mode | Over-abstracted plugins that teams route around | Forty dialects and an unupgradable build |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| ≥ 3 modules, ≥ 2 engineers | Convention plugins + version catalog + `AGENTS.md` | Copy-pasting build files |
| Single-module app or sample | Version catalog only | Setting up `build-logic` for one build file |
| Two modules that legitimately differ | An extension point in the plugin | A second near-identical plugin |
| Rule you have explained 3+ times in review | Lint rule or convention-plugin default | A fourth review comment |
| Rule requiring judgement (module boundaries, abstraction) | Write it in the conventions file as guidance and keep it human | Encoding taste as a lint rule and drowning in false positives |
| Feature flag shipped to 100% and stable for two weeks | Delete the flag and the dead branch this sprint | Extending the expiry date |
| Repository read by coding agents | An `AGENTS.md` with commands, architecture, and precedence rules | Assuming inference from code will produce the right conventions |

### 10 · 🔍 How to observe it

- **Is the policy actually centralised?** `git grep -nE 'compileSdk|minSdk' -- '*.gradle.kts'` — every hit outside `build-logic` is drift.
- **Is the catalog respected?** Grep build files for a version literal inside a dependency declaration; the count should be zero.
- **Do the documented commands work?** Run exactly what `AGENTS.md` says, from a clean clone, in CI. This is the only way a conventions file stays true.
- **Are flags being cleaned up?** The expiry test above; plus `git log -S "FeatureFlag." --oneline` to see whether flags are ever actually deleted.
- **Is ownership real?** `.github/CODEOWNERS` coverage against the module list — an unowned module is an unreviewed module.
- **Merged manifest drift:** diff the merged manifest on every dependency bump; that is how a library silently adds a permission or an exported component.

### 11 · 📚 References

- The public files in the table above.
- [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) — convention plugin mechanics, the Variant API, and configuration cache constraints.
- [Architecture recommendations](https://developer.android.com/topic/architecture/recommendations) — the defaults a conventions file should not have to restate.

---

## Organisational anti-patterns

"Just run it again, that test is flaky." Everyone has said it. Six months later a real fault turns the build red, someone runs it again, it happens to pass, and the fault is released.

Nobody made a bad decision there. Running it again took one minute, and finding the cause would have taken an hour. An **anti-pattern** is a solution like this: sensible for the person at that moment, and harmful for everyone over time. This topic lists the common ones and, for each, a way to make the cost visible early.

### 1 · In one line

Each of these habits is sensible for the person who does it today and expensive for someone else later.

### 2 · The problem it solves

Naming these matters because none of them looks like a mistake at the moment it happens. "We'll fix performance later" is a reasonable prioritisation call in week two. Nobody decides to have no owner for the dependency graph; the role simply never exists. A per-module build tweak is a five-minute unblock. Skipping a test because the deadline is Friday is defensible once. The failure is always in the *accumulation*, and accumulation is invisible without a name to count.

### 3 · Why it was designed this way

Each of these has the same structure: an immediate, visible, local benefit, paid for by a delayed, diffuse, global cost. That asymmetry is why they are stable — the person taking the shortcut is rarely the person who pays, and by the time the cost lands, the causal chain is too long to trace back.

Which is why the countermeasure is almost never "try harder". It is to move the cost forward in time so the person making the decision feels it: a CI gate makes the performance regression fail *now*; a flag expiry test makes the uncleaned flag fail *now*; a tech-debt register with an interest estimate makes the cost visible at prioritisation time rather than at incident time.

### 4 · 🏗️ How it works internally

| Anti-pattern | Observable symptom | Why it persists | Countermeasure that moves the cost forward |
|---|---|---|---|
| "We'll fix performance later" | No budget in any design doc; startup drifts up a little each release | Every individual regression is small and arguable | Budgets in the design doc, enforced by a Macrobenchmark CI gate against the previous release |
| No owner for the dependency graph | Surprise transitives, duplicate libraries doing the same job, a permission that appeared from nowhere | Adding a dependency is one line and needs no approval | A named owner in CODEOWNERS for `libs.versions.toml`; merged-manifest and dependency-guard diffs on every bump |
| Snowflake per-module build config | 40 build files, no two alike; an AGP bump takes a week | Editing one build file is faster than editing a plugin | Convention plugins; a CI grep that fails on `compileSdk` outside `build-logic` |
| Tests written after the deadline | Untestable design: hardcoded dispatchers, static singletons, no seams | Tests are the only deliverable with no visible customer | Test strategy in the design doc; dispatcher/clock injection as a hard rule |
| Tolerated flaky tests | "Just re-run it"; real failures hidden in noise | Re-running is faster than diagnosing | Quarantine with a named owner and an expiry date; track flake rate as a metric |
| Feature flags never cleaned up | Branches nobody can delete because nobody knows if they are live | Cleanup has no visible customer either | Expiry date in the flag registry, enforced by a test (see Team conventions) |
| Monolith `:app` | Every change rebuilds everything; ownership is "the Android team" | Splitting a module is a large refactor; adding one file is not | Enforce the module topology at creation time; no new feature code in `:app` |
| Architecture astronautics | Four abstraction layers, one implementation each; use cases that only forward | Abstraction feels like seniority | Walking skeleton first; require a second implementation or a test double before an interface is added |
| Design system as screenshots | Components re-implemented per feature with slightly different padding | No governance, no ownership, no gate | Design tokens as code, screenshot baselines as contracts, and an owning team |
| Release hero culture | One person can ship; releases wait for them | It works, right up until they are on holiday | Runbooks plus rotation; every release rehearsed by someone who did not write the code |
| Accessibility as a QA task | A11y bugs discovered at the freeze, deferred to "next release" | It is invisible to the people writing the code | Accessibility in the definition of done and in the design review |
| Localisation handoff at feature-complete | Strings locked with no time for layout fixes | Translation is someone else's calendar | Pseudolocale gate from day one; translation slots planned alongside development |
| "It compiles, so the API is stable" | A binary break ships in a patch version | Nothing in the build says otherwise | An ABI check with a committed `.api` file, required for every merge |
| ADRs exist but nobody reads them | The same decision relitigated annually | Unindexed and unlinked | An ADR index in the README; ADR links required in PR descriptions that touch the decision |
| Convention plugins too abstract | Teams copy the plugin's contents into their build files to escape it | The plugin had no extension point | Explicit opt-outs; split plugins by concern rather than one god-plugin |
| Design happens in the pull request | Structural comments arrive after days of implementation | Opening a PR is easier than writing a doc | Require a design doc for cross-team, schema-changing, or hard-to-reverse work |
| Tech-debt register that is never scheduled | The list grows; nothing leaves it | Debt items compete with features and always lose | One debt item per sprint, prioritised by interest rate (how much it slows the next change) |
| "Good enough for now" caching | Stale data bugs nobody can reproduce | Caching feels like an implementation detail | TTL, eviction, and conflict-resolution policy written in the design doc before shipping |

### 5 · Example

The flaky-test anti-pattern, concretely, because it is the one that quietly removes CI's authority. This test passes on a fast laptop and sometimes fails on a busy CI machine:

```kotlin
// ❌ Flaky: wall-clock delay against a real dispatcher.
// The failure is blamed on "CI being slow" and the test is re-run.
@Test
fun `search debounces`() = runBlocking {
    val viewModel = SearchViewModel(repository, Dispatchers.Default)
    viewModel.onQueryChanged("kot")
    delay(400)                                    // hope 400 ms is enough
    assertEquals(1, repository.queries.size)
}
```

```kotlin
// ✅ Deterministic: virtual time, injected dispatcher, explicit ordering.
// Cannot pass or fail because of machine load.
@Test
fun `search issues one request for a burst of keystrokes`() = runTest {
    val repository = FakeSearchRepository()
    val viewModel = SearchViewModel(repository, StandardTestDispatcher(testScheduler))

    viewModel.onQueryChanged("k")
    advanceTimeBy(100)
    viewModel.onQueryChanged("ko")
    advanceTimeBy(100)
    viewModel.onQueryChanged("kot")
    advanceTimeBy(300)          // past the 300 ms debounce window
    runCurrent()

    assertEquals(listOf("kot"), repository.queries)
}
```

The organisational point is not the test. It is that the first version *cannot* be made reliable by re-running it, and every re-run teaches the team that a red build is an opinion. The arithmetic is unkind. If 50 tests each fail by chance once in 100 runs, the whole suite passes only 0.99⁵⁰ ≈ 60% of the time, so four builds in ten are red for no reason.

### 6 · ⚠️ Caveats & gotchas

- **Naming an anti-pattern in a retro is not fixing it.** Every row above needs a named owner and a gate; recognition without a mechanism produces a team that can describe its problems precisely and still has them.
- **Some of these are correct decisions under real constraints.** A funded demo with a hard date genuinely should skip modularisation. The anti-pattern is failing to write down that it was a decision, with a date to revisit.
- **Over-correcting produces its own anti-patterns.** The cure for "monolith `:app`" is not eighty modules; the cure for "tests written late" is not a coverage target. Both replace judgement with a number.
- **Countermeasures have a cost you must be willing to pay.** A Macrobenchmark gate fails sometimes for reasons unrelated to your change. If nobody is willing to investigate those, the gate will be disabled and you will have spent the effort for nothing.
- **The register is not a backlog.** A tech-debt register whose items have no estimated interest rate is a list of complaints; prioritisation needs the cost of *not* fixing it.

### 7 · 🧠 Misconceptions

- **"These are cultural problems, not technical ones."** Most are fixed technically. Flag expiry, ABI checks, budget gates, and dependency diffs are all code, and code does not get tired on a Friday.
- **"Senior engineers avoid these naturally."** Seniority makes them faster to *recognise*, not immune. The pressures that create them are structural.
- **"A monolith is always wrong."** A monolith with clear internal boundaries beats forty modules with none. The failure is unclear ownership and rebuild cost, not module count.
- **"Flaky tests are an environment problem."** Almost always they are a determinism problem in the test: a wall clock, a real dispatcher, an unpinned font, an unstubbed animation.
- **"Tech debt is bad code."** Debt is a gap between the current design and what the *current* requirements deserve. Perfectly good code becomes debt when the requirements move.
- **"We'll clean up the flags during the next quiet period."** There is no quiet period. Cleanup happens because a test fails, or it does not happen.

### 8 · ✅❌ Pros & cons

Anti-patterns are not choices to weigh, so this table weighs the *countermeasures* — because they are not free, and pretending otherwise is how they get abandoned.

| Countermeasure | Cost | What it buys | When it is not worth it |
|---|---|---|---|
| Macrobenchmark budget gate | A physical device in CI; occasional investigation of unrelated variance | Startup and frame regressions caught in the PR that caused them | Pre-launch app with no users and no baseline |
| Flag expiry test | A few lines; a build failure someone must act on | Flags are deleted instead of accumulating | Fewer than ~3 flags, all owned by one person |
| An ABI check on a committed `.api` file | A baseline to maintain; a required check | Binary breaks become impossible to merge silently | Application module with no external consumers |
| Convention plugins | An included build; plugin tests; extension points | One-line policy changes across N modules | Fewer than ~3 modules |
| Design docs for risky work | Some author hours per feature | Structural rework moved to the cheapest moment | Reversible, single-screen changes |
| Tech-debt register with interest rates | Estimation effort per item; standing sprint capacity | Debt competes on cost rather than on advocacy | A codebase small enough to hold in one head |
| Release runbook + rotation | Writing it; rehearsing it; more than one person trained | Releases stop depending on one person's availability | Solo developer — though the runbook still helps at 2 a.m. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Incident post-mortem | Map the incident to a row above and add the missing gate | An action item that says "be more careful" |
| Same class of bug twice in a quarter | Add the gate; this is the definition of a systemic gap | Fixing the second instance and moving on |
| Startup or size has drifted with no single cause | Set the budget from today's number and gate it; ratchet down later | Aspirational budgets nothing currently meets |
| CI is routinely red and routinely ignored | Stop the line: quarantine flakes with owners and deadlines before adding any new gate | Adding more checks to a signal nobody trusts |
| Genuine hard deadline | Take the shortcut deliberately, write it in the register with a revisit date | Taking it silently and calling it a decision later |
| Small team, low change rate | Adopt the cheap countermeasures (flag expiry, dependency diff) and skip the rest | Full process ceremony that will be abandoned in a month |

### 10 · 🔍 How to observe it

- **Dependency drift:** `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`, a dependency-guard baseline diff, and a merged-manifest diff on every dependency bump.
- **Build config drift:** `git grep -nE 'compileSdk|minSdk|targetSdk' -- '*.gradle.kts'` — anything outside `build-logic` is a snowflake.
- **Flake rate:** count re-runs per merged PR in your CI provider. Above a few percent, the build is advisory.
- **Flag age:** the expiry test from the Team conventions section, plus `git log -S "FeatureFlag." --oneline` to check whether flags are ever deleted rather than only added.
- **Debt trend:** the size of the detekt/lint baseline files over time, and the count of `TODO(TICKET-…)` comments. Both should be flat or falling.
- **Hero risk:** how many distinct people appear as the release owner in the last six releases. One is a risk, not an achievement.

### 11 · 📚 References

- [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md) · [17 · Testing](17-testing.md) · [14 · Performance and Memory](14-performance-and-memory.md) · [21 · The Library Ecosystem](21-library-ecosystem.md)
- [Android vitals](https://developer.android.com/topic/performance/vitals) — the production signal that makes "we'll fix performance later" measurable rather than arguable.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — several rows above are the process form of one of its tests.
- Now in Android's [`build-logic/convention`](https://github.com/android/nowinandroid/tree/main/build-logic/convention): shared build configuration in practice.

---

## The 30/60/90 plan

You have a new job and a codebase with sixty modules. You could read it from the beginning, and in a month you would have read a lot and be able to say little about it. Or you could measure how long the app takes to start, today. By the evening you would know the three slowest parts, their names, and whom to ask about them.

The plan below consists of small actions of the second kind for your first ninety days. Each leaves something behind: a number, a ticket, a test, a document. In the first month you only look and measure. In the second you turn what you found into automatic checks. In the third you help others to do the same.

### 1 · In one line

One small action every few days for ninety days. Measure first, then make the results permanent, then involve others.

### 2 · The problem it solves

"Get better at Android" is not actionable, so it decays into reading. Reading produces recognition, not capability: you can follow an explanation of `Snapshot` conflict resolution and still not know whether your own app leaks. The gap is that senior capability is mostly *diagnostic* — knowing what your specific codebase does under process death, under R8, at 200% font scale, on a mid-range device — and diagnosis only comes from running the tools against your own code.

The second problem is that improvement without evidence cannot be defended. "We should modularise" loses to a feature every time; "our incremental build is 94 seconds and 78% of it is one module" does not.

### 3 · Why it was designed this way

The three phases are ordered by dependency, not by difficulty:

- **Measure first (days 1–30)** because you cannot prioritise without a baseline, and because a baseline captured before you change anything is the only honest before/after you will ever get. Every action in phase one produces a number or an artefact.
- **Systematise second (days 31–60)** because a fix that is not encoded regresses. This phase converts findings into gates, tests, docs, and plugins — the stage-3-and-4 promotions from the master checklist.
- **Multiply third (days 61–90)** because at senior and staff level your output is other people's output. This phase is about review facilitation, mentoring, and getting a quality metric adopted by people who do not report to you.

> 💡 **Completion rule:** Every entry is dated and produces an artefact, because "read chapter 14" has no completion criterion and "record the three largest retained object sets from a heap dump after a five-minute session" does.

### 4 · 🏗️ How it works internally

**Days 1–30 · Measure and understand.** Output: a baseline document with numbers.

| Day | Action | Chapter | Evidence it produces |
|---|---|---|---|
| 1 | Capture a Perfetto cold-start trace on a physical mid-range device, release build | [14](14-performance-and-memory.md) | The three slowest spans, named, with durations |
| 3 | Read every warning from `./gradlew lintRelease`, not only the errors | [16](16-gradle-build-r8-delivery.md) | A ticket for each finding you cannot explain |
| 5 | Render the module dependency graph and look for cycles and surprise transitives | [09](09-architecture-and-modularization.md) | The real graph, annotated with what should not be there |
| 7 | Map one existing feature onto the layered architecture and mark every violation | [09](09-architecture-and-modularization.md) | A list of UI→data edges that should not exist |
| 10 | Enable `StrictMode` in the debug source set and run the core journey | [13](13-concurrency-and-background-work.md) | A violation count and the worst offender's stack |
| 12 | Attach LeakCanary and navigate the top five screens plus rotation | [14](14-performance-and-memory.md) | Each retained-object path, triaged as leak or cache |
| 14 | Record 28-day Play Vitals: user-perceived crash rate, ANR rate, startup p50/p95 | [15](15-crash-anr-and-observability.md) | The baseline every later claim is measured against |
| 17 | Run the app as a minified release build and exercise every reflective path | [16](16-gradle-build-r8-delivery.md) | Any `ClassNotFoundException`, plus the missing keep rules |
| 20 | Count untested public methods on one feature's ViewModels and rank them by blast radius | [17](17-testing.md) | A risk-ordered list, not a coverage percentage |
| 23 | Use Layout Inspector recomposition counts on the most complex screen | [04](04-compose-internals-and-state.md) | One identified unnecessary recomposition and its cause |
| 26 | Take a heap dump after a five-minute interactive session | [14](14-performance-and-memory.md) | The three largest retained sets, with owners |
| 28 | Trace one past production incident back to a specific mechanism in this guide | [15](15-crash-anr-and-observability.md) | The missing gate that would have caught it |
| 30 | Write the baseline document: current state, target state, one concrete first step | — | The artefact the next 60 days are measured against |

**Days 31–60 · Design and systematise.** Output: gates and documents that outlive you.

| Day | Action | Chapter | Evidence it produces |
|---|---|---|---|
| 32 | Convert your most-repeated review comment into a lint or detekt rule | [16](16-gradle-build-r8-delivery.md) | A rule that fails a deliberately broken branch |
| 34 | Write an ADR for a decision made verbally that has since been questioned | this chapter | ADR-0001, linked from the module README |
| 36 | Write a design doc for an upcoming feature and review it outside your team | this chapter | Reviewer comments that changed the design |
| 38 | Audit dispatcher and clock injection in one feature and fix what is hardcoded | [03](03-coroutines-and-flow.md) · [10](10-dependency-injection.md) | Tests that no longer need `Thread.sleep` |
| 40 | Write a `MigrationTestHelper` test for the oldest untested Room migration | [11](11-data-and-persistence.md) | A test that fails against the broken migration |
| 43 | Run one feature against the OWASP MASVS list and document the gaps | [18](18-security-and-privacy.md) | A findings list with severities and owners |
| 45 | Write a process-death test that constructs the ViewModel from a populated `SavedStateHandle` | [07](07-lifecycle-viewmodel-navigation.md) | A test that fails when the save path is removed |
| 47 | Add `androidx.tracing` sections to the three slow spans from day 1 | [14](14-performance-and-memory.md) | A Perfetto trace where the slow work is attributable |
| 50 | Add the first CI gate from the quality-gates table and prove it fails | this chapter | A red build on a known-bad branch |
| 52 | Run a full TalkBack plus Switch Access pass on the most-used screen | [05](05-compose-ui-performance-and-adaptive.md) | A ticket per unreachable or unlabelled element |
| 55 | Review a published or consumed library against `.api` and POM quality criteria | [24](24-library-design-and-publishing.md) | A list of ABI risks in your own public surface |
| 58 | Run `en-XA` and `ar-XB` pseudolocale passes on two screens | [06](06-app-components-manifest-resources.md) | Truncation and mirroring bugs found before translation |
| 60 | Build a walking skeleton for a feature currently blocked by design uncertainty | this chapter | One vertical slice with an end-to-end test |

**Days 61–90 · Lead and multiply.** Output: changes in what the team does, not what you do.

| Day | Action | Chapter | Evidence it produces |
|---|---|---|---|
| 62 | Facilitate a design review focused on the alternatives section, not the proposal | this chapter | A recorded alternative that was seriously considered |
| 64 | Present the day-14 baseline and propose one numeric quality target for the quarter | [15](15-crash-anr-and-observability.md) | An agreed threshold with a named owner |
| 66 | Lead an accessibility pass on a shipped feature with owners assigned per finding | [05](05-compose-ui-performance-and-adaptive.md) | Tickets in the sprint, not in a document |
| 68 | Run a dependency audit and resolve one version conflict or duplicate library | [21](21-library-ecosystem.md) | A smaller graph and a dependency-guard baseline diff |
| 70 | Write or update `AGENTS.md` to document one convention that is currently tribal | this chapter | A convention a newcomer can follow without asking |
| 73 | Run a release retro after the next production release | this chapter | One process change that would have caught the last incident earlier |
| 75 | Migrate one module's ad-hoc build config into a convention plugin | [16](16-gradle-build-r8-delivery.md) | A build file reduced to a single `plugins { }` block |
| 78 | Compare current startup, frame, and size numbers against the design-doc budgets | [14](14-performance-and-memory.md) | Either a passing gate or a written, owned exception |
| 80 | Mentor someone through writing their first lint rule or ADR, pairing on the review | — | Their artefact, merged, with their name on it |
| 83 | Schedule a cross-functional review (security, accessibility, or data contract) that is currently informal | [18](18-security-and-privacy.md) | A recurring review with a named owner |
| 86 | Write a blameless post-mortem for a bug that reached production this quarter | [15](15-crash-anr-and-observability.md) | A systemic action item, closed |
| 88 | Rehearse the release runbook end to end, including toggling a kill switch | this chapter | A runbook someone else can execute at 2 a.m. |
| 90 | Present one quality initiative to leadership with before/after data from day 14 | — | A funded commitment, or a written reason it was declined |

### 5 · Example

Day 10, done properly. The point is that the tooling lives in the debug source set, so the release build has no copy of it at all. With `if (BuildConfig.DEBUG)` you would depend on the code shrinker to remove it.

```kotlin
// src/debug/kotlin/com/example/travel/debug/StrictModeInitializer.kt
// This file does not exist in the release variant, so nothing can accidentally ship.
class StrictModeInitializer : Initializer<Unit> {

    override fun create(context: Context) {
        StrictMode.setThreadPolicy(
            StrictMode.ThreadPolicy.Builder()
                .detectDiskReads()
                .detectDiskWrites()
                .detectNetwork()
                .penaltyLog()          // start with log; promote one detector at a time to penaltyDeath()
                .build()
        )
        StrictMode.setVmPolicy(
            StrictMode.VmPolicy.Builder()
                .detectActivityLeaks()
                .detectLeakedClosableObjects()
                .detectLeakedRegistrationObjects()
                .penaltyLog()
                .build()
        )
    }

    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}
```

The class does nothing until AndroidX App Startup knows about it ([06](06-app-components-manifest-resources.md#app-startup-androidxstartup)). Register it in a manifest that also exists only for debug builds:

```xml
<!-- src/debug/AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">
    <application>
        <provider
            android:name="androidx.startup.InitializationProvider"
            android:authorities="${applicationId}.androidx-startup"
            android:exported="false"
            tools:node="merge">
            <meta-data
                android:name="com.example.travel.debug.StrictModeInitializer"
                android:value="androidx.startup" />
        </provider>
    </application>
</manifest>
```

Run the core journey, count the violations, and record the number in the day-30 baseline document. `detectAll()` is deliberately avoided: it enables detectors that fire on framework code you do not control, which produces noise and then learned indifference.

### 6 · ⚠️ Caveats & gotchas

- **The dates are a cadence, not a schedule.** Slipping a day is fine; skipping the *measurement* phase is not, because everything after it depends on the baseline.
- **A baseline taken on a debug build is not a baseline.** Debug numbers can invert the ranking of costs entirely, so days 1 and 17 need a release build. Day 26 is the exception: Android Studio can take a heap dump only from a debuggable app. (Perfetto can record a heap graph from a release build whose manifest has `<profileable android:shell="true" />`, on Android 11 and later.) What a debug build retains is still informative; its timings are not.
- **Doing this alone caps the return at 30 days.** Phases two and three require other people to accept a gate and change a habit; budget social effort, not only engineering effort.
- **Findings without tickets evaporate.** Every action above produces an artefact specifically so it survives the week in which you did it.
- **Do not add gates while CI is untrusted.** If builds are routinely red and routinely ignored, day 50 must be preceded by stabilising the existing signal.
- **Some findings will be unfixable this quarter.** Write them in the tech-debt register with an interest estimate rather than carrying them as anxiety.

### 7 · 🧠 Misconceptions

- **"Ninety days makes you senior."** It makes you *evidence-driven* about one codebase. Seniority is that habit repeated across several systems and several incidents.
- **"Reading the guide is the plan."** Reading produces recognition. Every entry above deliberately produces an artefact from your own app, because that is what converts recognition into capability.
- **"Phase three is management work."** Facilitating a design review, writing a post-mortem, and getting a gate adopted are engineering work with a different medium. They are also what distinguishes senior from staff.
- **"I need permission to start."** Days 1–30 are entirely observational: traces, dumps, reports, and reading. Nothing needs approval until you propose a gate.
- **"Skip to the interesting parts."** The interesting parts are the ones your baseline says are interesting. Someone else's ranking of what matters is a guess about your codebase.

### 8 · ✅❌ Pros & cons

| Dimension | Structured 90-day plan | Ad-hoc learning |
|---|---|---|
| Time cost | A few hours per entry; plan about a day a week | Unbounded and invisible |
| Output | Baselines, gates, docs, tests — artefacts that outlive the quarter | Knowledge that fades without application |
| Team effect | Phases two and three change what everyone does | Confined to one person |
| Defensibility | Improvements arrive with before/after numbers | "I think we should…" |
| Risk | Becomes a checklist executed without reflection | Effort drifts to whatever is most recently interesting |
| Prerequisites | A real codebase, a physical device, production dashboards | A browser |
| Runtime/binary cost | The debug-only tooling never ships | None |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| New to a large existing codebase | Days 1–30 verbatim; the baseline *is* your onboarding | Reading the code top to bottom |
| Experienced on this codebase already | Skip to phase two; you have the baseline in your head — write it down anyway | Repeating measurements you can already predict |
| Team already has strong gates | Phase three only: reviews, mentoring, cross-functional process | Adding gates to a well-gated build |
| Pre-launch app with no production data | Substitute local measurements for days 14 and 28; everything else applies | Waiting for production data to start |
| Solo developer | All three phases, but phase three becomes writing things down for future-you | Skipping phase three as "team stuff" |
| In the middle of an incident | Stop. Handle the incident; day 86 will be about it | Running a learning plan during an outage |

### 10 · 🔍 How to observe it

- **Day 1 / day 47:** two Perfetto traces of the same journey; the improvement should be visible as named, shortened spans, not as a feeling.
- **Day 14 / day 90:** the same Vitals view, filtered by version code, for the release before and the release after.
- **Day 3 / day 50:** the lint and detekt baseline file sizes. Falling is the goal; growing means the tool was neutralised.
- **Day 12 / day 60:** LeakCanary findings across the same navigation loop, ideally now asserted in CI so a regression fails the build.
- **Days 32, 50, 70, 75:** each produced an artefact in the repository. `git log --author=<you> -- build-logic/ docs/` is the honest record of phases two and three.

### 11 · 📚 References

- Every row above links to the chapter that explains the mechanism; this section is a schedule, not a source.
- [Android vitals](https://developer.android.com/topic/performance/vitals) — the day-14 and day-90 baseline.
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality) — a good source of additional, concrete phase-one measurements.
- [Accessibility testing](https://developer.android.com/guide/topics/ui/accessibility/testing) — the day-52 pass.
- [26 · Cheatsheet & Interview Bank](26-cheatsheet-and-interview.md) — use it as a self-quiz at day 30, 60, and 90 to find the gaps the plan did not cover.

---

## The master best-practices checklist

This is the reference part of the chapter. The tables collect the most important rules from the other chapters, with a link to the reason for each.

**Do not hand this list to a team as it is.** It has 107 rows, 82 of them marked 🔴, and nobody checks 107 things in a pull request. Go through it once, choose the ten or fifteen that match faults you have really had, and automate as many of those as you can. The first part explains how; the tables follow under *Example*.

### 1 · In one line

A useful checklist item names one failure, can be checked in seconds by a person or a tool, and says where the reason is explained.

### 2 · The problem it solves

Before a written checklist, a team's standards live in whoever reviewed the last PR. Three failures follow. Review quality varies by reviewer and by time of day, so the same mistake ships on Friday that was blocked on Tuesday. Knowledge does not survive attrition — the engineer who remembered that `fallbackToDestructiveMigration()` deletes user data leaves, and the next migration ships without a `MigrationTestHelper` test. And incidents repeat: the same class of bug (a swallowed `CancellationException`, an unregistered receiver, a keep rule that hid an R8 break) recurs because nothing converted the post-mortem into a check.

### 3 · Why it was designed this way

What is scarce is **attention**, not knowledge. A reviewer starts fresh and tires quickly. So the checklist is built to spend that attention on things only a human can judge, and to push everything mechanical into tooling.

Two tiers exist for the same reason. A flat list of a hundred equally-weighted rules is read once and never again, because nothing in it signals where the risk is. Splitting into 🔴 *hard rule* (violation ships a defect) and 🟠 *judgement call* (default with nameable exceptions) makes the list survivable: a reviewer under time pressure can honestly check the 🔴 subset and note that they did.

### 4 · 🏗️ How it works internally

A checklist item has a lifecycle, and its value is decided by how far along that lifecycle it gets. An item that stays at stage 1 is a wish.

| Stage | Form | Enforcement | Cost of a violation |
|---|---|---|---|
| 1 · Tribal | "We don't do that here" | Memory of whoever reviews | Ships whenever that person is on holiday |
| 2 · Written | A row in this table | Human review | Ships when the review is rushed |
| 3 · Detected | Lint, detekt, a unit test, an ABI check | CI reports it | Ships if the check is advisory |
| 4 · Blocking | The same check with `abortOnError`/required status | CI refuses the merge | Cannot ship |
| 5 · Impossible | The API no longer allows it (type, `internal`, sealed, `explicitApi()`) | Compiler | Cannot be written |

The promotion path matters more than the list. Every rule that can be moved from stage 2 to stage 4 buys back reviewer attention permanently, which is why "turn the repeated review comment into a lint rule" is the single highest-leverage process habit in this chapter.

The mapping from rule class to mechanism is fairly mechanical:

- **Structural rules** (no `data class` in a public API, no UI→data dependency edge) → module boundaries, `internal`, `explicitApi()`, and an ABI check ([24](24-library-design-and-publishing.md#enforcing-compatibility-mechanically)).
- **Usage rules** (no `GlobalScope`, no `Handler()` no-arg constructor, no `runBlocking` on main) → lint/detekt rules, `StrictMode` in debug source sets.
- **Evidence rules** (migration tested, process-death tested, startup within budget) → tests and Macrobenchmark thresholds; nothing else can prove them.
- **Judgement rules** (is this the right scope? is this abstraction earning its keep?) → stay human forever. This is what the review time is *for*.

### 5 · Example

First, the shape of a checklist violation. Three 🔴 items are broken in eight lines, and all three are the kind that pass code review when the reviewer is scanning for feature correctness:

```kotlin
// ❌ Violates three hard rules at once.
class InboxViewModel(
    private val repository: NotificationRepository,
) : ViewModel() {

    // 🔴 Mutable state exposed: any caller can push a state the ViewModel never validated.
    val uiState = MutableStateFlow<InboxUiState>(InboxUiState.Loading)

    fun refresh() {
        // 🔴 Dispatcher hardcoded: a test cannot replace it. The choice belongs in the repository.
        viewModelScope.launch(Dispatchers.IO) {
            try {
                uiState.value = InboxUiState.Success(repository.refresh())
            } catch (e: Exception) {
                // 🔴 CancellationException is an Exception: cancellation is swallowed here,
                //    so the screen shows an error every time the user navigates away mid-refresh.
                uiState.value = InboxUiState.Error
            }
        }
    }
}
```

```kotlin
// ✅ Each fix corresponds to one checklist row below.
class InboxViewModel @Inject constructor(
    private val repository: NotificationRepository,         // refresh() leaves the main thread itself
) : ViewModel() {

    private val _uiState = MutableStateFlow<InboxUiState>(InboxUiState.Loading)
    val uiState: StateFlow<InboxUiState> = _uiState.asStateFlow()   // ch09 · read-only outward

    fun refresh() {
        viewModelScope.launch {                             // ch03 · no dispatcher needed here
            _uiState.value = try {
                InboxUiState.Success(repository.refresh())
            } catch (e: CancellationException) {
                throw e                                     // ch03 · rethrow before any broad catch
            } catch (e: IOException) {
                InboxUiState.Error
            }
        }
    }
}
```

The list below is deduplicated from every chapter's own checklist. Each item is one failure with one owner chapter.

#### Kotlin — [01 · Kotlin Language Deep Dive](01-kotlin-language-deep-dive.md)

| Rule | Item |
|---|---|
| 🔴 | Convert every Java platform type (`T!`) to an explicit `T` or `T?` in the first function that receives it, never deep in the call chain. |
| 🔴 | No `else ->` in a `when` over your own sealed hierarchy — it turns "you forgot a case" from a compile error into a silent production bug. |
| 🔴 | Never hold an `Activity`, `Fragment`, `View`, `Context`, or view binding in an `object`, `companion object`, or any process-lifetime singleton. |
| 🔴 | Public `const val` only for values that can never change; `const` is inlined into already-compiled consumers, so changing one breaks callers that never recompiled. |
| 🟠 | Model expected domain failures (404, offline, invalid input) as a sealed outcome — not as exceptions, and not as an untyped `Result<T>` the caller must re-inspect. |
| 🟠 | Prefer compile-time code generation (kotlinx.serialization, Moshi codegen, Room, Hilt) over anything reflective, on every Android surface. |

#### Coroutines & Flow — [03 · Coroutines and Flow](03-coroutines-and-flow.md)

| Rule | Item |
|---|---|
| 🔴 | Rethrow `CancellationException` before catching `Exception` or wrapping work in `runCatching`. |
| 🔴 | Make repository `suspend` APIs main-safe; move blocking work inside the implementation with an injected dispatcher. |
| 🔴 | Collect UI flows with `repeatOnLifecycle(STARTED)` or `collectAsStateWithLifecycle()`, never a bare `lifecycleScope.launch { flow.collect { } }`. |
| 🔴 | Never call `runBlocking` from an Android callback, composable, ViewModel, repository, or Worker. |
| 🔴 | Bound channel and Flow buffering deliberately; `Channel.UNLIMITED` for a user, network, or sensor producer is an OOM with a delay fuse. |
| 🟠 | `SharingStarted.WhileSubscribed(5_000)` for UI state derived from a cold upstream; the 5 s window is what survives a rotation without a re-fetch. |

#### Jetpack Compose — [04 · Compose Internals and State](04-compose-internals-and-state.md) · [05 · Compose UI & Performance](05-compose-ui-performance-and-adaptive.md)

| Rule | Item |
|---|---|
| 🔴 | Treat every composable body as idempotent and side-effect-free; analytics, logging, navigation, and I/O belong in effects, callbacks, or the ViewModel. |
| 🔴 | Give every lazy item a stable, unique, process-death-surviving `key` — never `hashCode()`, never the index. |
| 🔴 | Pair every registration in a `DisposableEffect` with its inverse in `onDispose`. An empty `onDispose { }` is a bug, not a formality. |
| 🔴 | Read fast-changing state (scroll, drag, animation progress, back progress) in `Modifier.offset { }` or `graphicsLayer { }`, never in a composable body. |
| 🔴 | Replace every `onBackPressed()` override with `BackHandler` / `PredictiveBackHandler`; at `targetSdk` 36 the old path is silently dead. |
| 🟠 | Hoist state to the **lowest common ancestor** of its readers and writers — often a parent composable, not automatically the ViewModel. |

#### Architecture & modularisation — [09 · Architecture and Modularization](09-architecture-and-modularization.md)

| Rule | Item |
|---|---|
| 🔴 | Dependency direction is UI → domain → data. A UI module that imports a DAO has no boundary, only a convention. |
| 🔴 | Keep the module graph a DAG; a cycle is not a build problem to work around, it is a missing abstraction. |
| 🔴 | Expose one `UiState` per screen from one `StateFlow`; several independent `StateFlow`s diverge under concurrent updates and the divergence is only visible in production. |
| 🟠 | Feature modules publish a typed navigation key from `:feature:<name>:api`; the implementation lives in `:feature:<name>:impl` and `:app` never sees it. |
| 🟠 | Modularise for ownership, dependency direction, testability, and build time — in that order. Aesthetics is not a reason to split a module. |

#### Dependency injection — [10 · Dependency Injection](10-dependency-injection.md)

| Rule | Item |
|---|---|
| 🔴 | Constructor injection for every class you construct; member injection only for Android classes the framework creates. |
| 🔴 | Never bind an unqualified `String`, `Boolean`, `Int`, or `Long`. Bind a value class, `HttpUrl`, `Duration`, or add a `@Qualifier`. |
| 🔴 | Inject `CoroutineDispatcher` behind `@IoDispatcher`/`@DefaultDispatcher`, and inject `Clock`/`TimeSource` instead of calling `System.currentTimeMillis()` in business logic. |
| 🔴 | Scope for **identity**, not for speed: scope a binding when consumers must observe the same instance, and pick the shortest lifetime that satisfies that. |
| 🟠 | Prefer `@Binds` in an `interface` module over a pass-through `@Provides`; use `@Provides` only when construction needs executable code. |

#### Data & persistence — [11 · Data and Persistence](11-data-and-persistence.md)

| Rule | Item |
|---|---|
| 🔴 | Export Room schemas with `room.schemaLocation`, commit them, and test every migration with `MigrationTestHelper` from every shipped version. |
| 🔴 | `fallbackToDestructiveMigration()` is data loss. It is acceptable only for a cache the user cannot notice losing. |
| 🔴 | Return `Flow<List<T>>` from DAOs (the interfaces that hold your queries) for anything the UI observes; a `suspend fun` query is a one-shot snapshot that will never update. |
| 🔴 | Keep exactly one active DataStore instance per file per process, and never mix single- and multi-process DataStore for the same file. |
| 🟠 | Make sync conflict resolution a product decision written in the design doc, not an implementation detail decided in the repository. |

#### Networking & serialisation — [12 · Networking, Serialization, Images](12-networking-serialization-images.md)

| Rule | Item |
|---|---|
| 🔴 | Set explicit `connectTimeout`, `readTimeout`, `writeTimeout`, **and** `callTimeout`; the first three do not bound a redirect-and-retry chain. |
| 🔴 | `HttpLoggingInterceptor.Level.BODY`, Chucker's real artifact, proxy trust, and debug certificates never reach a release build. |
| 🔴 | Make retried write requests idempotent with a server-supported idempotency key; retry without one duplicates orders. |
| 🔴 | Do not expose wire DTOs as domain or UI models; a field rename on the server should not be a UI change. |
| 🟠 | Certificate pinning only with backup pins, expiry monitoring, a kill switch, and a rehearsed rotation runbook. |

#### Background work — [13 · Concurrency and Background Work](13-concurrency-and-background-work.md)

| Rule | Item |
|---|---|
| 🔴 | Every `Worker` must be idempotent: it reruns after `Result.retry()`, after process death, and after reboot. |
| 🔴 | Pass identifiers through `Data`, never payloads — `Data.MAX_DATA_BYTES` is 10,240 serialized bytes and overflow throws at build time. |
| 🔴 | Use `enqueueUniqueWork`/`enqueueUniquePeriodicWork` with a stable name and a deliberately chosen `ExistingWorkPolicy`. |
| 🔴 | Call `startForeground()` as the first statement of `onStartCommand()` on every path; the time allowed, long documented as 5 s, runs from `startForegroundService()`, and missing it crashes the app. |
| 🟠 | `Result.retry()` only for transient failures. Returning it for a 4xx burns the backoff schedule and the standby-bucket quota permanently. |

#### Performance — [14 · Performance and Memory](14-performance-and-memory.md)

| Rule | Item |
|---|---|
| 🔴 | Measure on release-like, non-debuggable builds on physical mid-range devices. Emulator and debug numbers are not evidence. |
| 🔴 | Ship a Baseline Profile **and verify it applied** with `ProfileVerifier` or `dumpsys package dexopt`; packaging is not the same as ART using it. |
| 🔴 | Budget frames against the panel's refresh period (16.6 / 11.1 / 8.3 ms), never a hard-coded 16 ms. |
| 🔴 | Call `reportFullyDrawn()` on the frame where real content appears — never earlier to improve a dashboard. |
| 🟠 | Guard every performance fix with a CI gate — a Macrobenchmark threshold, a size gate, or a leak assertion — or it is slowly lost again. |

#### Memory — [14 · Performance and Memory](14-performance-and-memory.md)

| Rule | Item |
|---|---|
| 🔴 | Mirror every `register`/`subscribe`/`addListener` with its removal, in the lifecycle callback that pairs with the registration. |
| 🔴 | Size every cache as a fraction of `ActivityManager.getMemoryClass()`, never as a fixed byte count. |
| 🔴 | Never call `System.gc()` in production, never use `SoftReference` as a cache, and never rely on `finalize()`. |
| 🔴 | `debugImplementation` LeakCanary, plus `LeakAssertions`/`DetectLeaksAfterTestSuccess` on core navigation tests so a leak fails CI instead of a dashboard. |
| 🟠 | Diff two heap dumps around a navigation loop before deciding whether growth is a leak or an unbounded cache. |

#### Security & privacy — [18 · Security and Privacy](18-security-and-privacy.md)

| Rule | Item |
|---|---|
| 🔴 | Default every component to `android:exported="false"`; export only with a documented caller and a permission story. |
| 🔴 | Validate every external `Intent`, deep link, file path, ZIP entry, and WebView URL at the trust boundary. |
| 🔴 | Keep secrets server-side: anything in the APK, `BuildConfig`, resources, or an `.so` is extractable. |
| 🔴 | Exclude tokens and secrets from Auto Backup / Data Extraction Rules, and audit `allowBackup` explicitly. |
| 🟠 | Use Play Integrity as a server-verified risk signal at decision points, never as a client-side gate on every launch. |

#### Authentication & identity — [23 · Authentication and Identity](23-authentication-and-identity.md)

| Rule | Item |
|---|---|
| 🔴 | Authorization Code + PKCE for every mobile OAuth flow; the app is a public client and must never ship a client secret. |
| 🔴 | Verify ID tokens on the server — signature, issuer, audience, expiry, nonce, key rotation. A decoded JWT is not a verified one. |
| 🔴 | Refresh tokens in an OkHttp `Authenticator` guarded by a single-flight `Mutex`, not in a normal interceptor. |
| 🔴 | On logout, revoke server-side **and** clear local tokens, cookies, WebView storage, WorkManager jobs, notifications, and caches. |
| 🟠 | Use `BiometricPrompt` with a Keystore `CryptoObject` when the operation must actually be protected; without the `CryptoObject` the prompt is UI. |

#### Testing — [17 · Testing](17-testing.md)

| Rule | Item |
|---|---|
| 🔴 | Classify tests by risk and size, not pyramid aesthetics; the question is "what can fail", not "what ratio looks right". |
| 🔴 | `runTest` with virtual time for coroutine tests; `Thread.sleep` as a synchronisation primitive is a flake generator. |
| 🔴 | Test every Room migration with `MigrationTestHelper`, and every process-death path by constructing the ViewModel from a populated `SavedStateHandle`. |
| 🔴 | Treat flaky tests as bugs with owners and expiry dates. |
| 🟠 | Prefer fakes over mocks at repository/service boundaries; mock only types you own. |

#### Build & Gradle — [16 · Gradle, Build, R8, Delivery](16-gradle-build-r8-delivery.md)

| Rule | Item |
|---|---|
| 🔴 | Never commit signing keystores, `local.properties`, or Play credentials. |
| 🔴 | Centralise versions in `libs.versions.toml`; no dynamic versions (`1.+`, `latest.release`) in anything that ships. |
| 🔴 | Retain and upload every release's `mapping.txt`, keyed to `versionCode`; losing it makes that release permanently undecodable. |
| 🔴 | Validate a minified, release-like build before shipping — R8 breakage is invisible in debug. |
| 🟠 | Use included-build convention plugins for repeated policy, and the AGP Variant API rather than legacy variant mutation. |

#### Release & delivery — this chapter · [16](16-gradle-build-r8-delivery.md) · [20 · Firebase and Play Services](20-firebase-and-play-services.md)

| Rule | Item |
|---|---|
| 🔴 | Write halt criteria, on-call owner, and the hotfix path **before** the rollout starts; a Play rollout cannot be reversed, only halted and superseded. |
| 🔴 | Pair "halt rollout" with a server-side kill switch for every significant new code path. |
| 🔴 | Filter every dashboard by version code during a rollout; blended-version data will mislead you. |
| 🟠 | Set internal SLOs below Play's thresholds, because Vitals lags one to two days behind your own SDK-side signal. |
| 🟠 | Use in-app updates (flexible or immediate) deliberately; an immediate update flow is a blocking UX decision, not a technical default. |

#### Observability — [15 · Crash, ANR, Observability](15-crash-anr-and-observability.md)

| Rule | Item |
|---|---|
| 🔴 | Chain to the previously installed `UncaughtExceptionHandler`; capture, then delegate. Never swallow. |
| 🔴 | Never log PII, tokens, auth headers, full URLs with query parameters, or request/response bodies — `adb logcat` needs no root. |
| 🔴 | Redact before storing, not before uploading: anything in `filesDir` is already personal data on the device. |
| 🟠 | Put event variation in **parameters**, not event names; Google Analytics accepts at most 500 different names per app user. |
| 🟠 | Attach the active feature-flag identifiers to crash keys and traces — it is the only way to attribute a regression to a rollout cohort. |

#### Accessibility — [05 · Compose UI & Adaptive](05-compose-ui-performance-and-adaptive.md)

| Rule | Item |
|---|---|
| 🔴 | Every interactive node needs a 48 dp touch target and a `Role`; `testTag` is not accessibility. |
| 🔴 | Mark decorative images `contentDescription = null`, never `""`. |
| 🔴 | Give every custom gesture a `semantics { customActions }` entry, or it is unreachable for TalkBack and Switch Access. |
| 🔴 | Text contrast ≥ 4.5:1 for body text; ≥ 3:1 for large text and non-text UI elements. |
| 🟠 | Test at font scale 200%, in RTL, in dark theme, in split-screen, and on both gesture and 3-button navigation before calling a screen done. |

#### Localisation — [06 · App Components, Manifest, Resources](06-app-components-manifest-resources.md)

| Rule | Item |
|---|---|
| 🔴 | All user-visible strings in `strings.xml`; a literal in Kotlin is never sent to a translator and cannot be pseudolocale-tested. |
| 🔴 | Never concatenate localised strings — use positional formatting and `<plurals>`/ICU `MessageFormat`. |
| 🔴 | `start`/`end` everywhere, never `left`/`right`; the latter are not mirrored in RTL. |
| 🔴 | Provide default resources for every required string, layout, and drawable; qualifiers are alternatives, not replacements. |
| 🟠 | Run `en-XA` and `ar-XB` pseudolocale builds before handing strings to translation — they find truncation and RTL breakage for free. |

#### Library & API design — [24 · Library & API Design and Publishing](24-library-design-and-publishing.md)

| Rule | Item |
|---|---|
| 🔴 | Commit the `.api` file and check it in every PR (`checkKotlinAbi`); a `-` line on a non-experimental symbol is a binary break. |
| 🔴 | Enable `explicitApi()` on every published module; undeclared visibility defaults to public and leaks surface you never intended to support. |
| 🔴 | Avoid public `data class` — `copy()` and `componentN()` become permanent ABI you cannot evolve. |
| 🔴 | Never republish the same version with different bytes. |
| 🟠 | Ship `consumerProguardFiles` for every reflection/JNI/serialisation pattern in the library rather than asking consumers to paste README rules. |

#### CI/CD & release automation — [27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md)

| Rule | Item |
|---|---|
| 🔴 | Keep PR runners `cache-read-only: true`; only trusted post-merge `main` builds may push to the shared Gradle remote build cache. |
| 🔴 | Isolate signing keystores and Play service-account credentials inside protected release environments — never expose them to PR workflows. |
| 🟠 | Automate staged rollout circuit-breakers (crash rate, ANR rate, and version-filtered Vitals checks) alongside Fastlane / Gradle Play Publisher track promotion. |

#### Media playback & streaming — [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md)

| Rule | Item |
|---|---|
| 🔴 | Release every `ExoPlayer` **before** its `MediaSession` when playback ends; leaked hardware `MediaCodec` instances are a finite device-wide pool. |
| 🔴 | Host background audio/video in a `MediaSessionService` (`foregroundServiceType="mediaPlayback"`), and handle `AudioFocus` loss and ducking explicitly. |
| 🟠 | Use a single process-wide `SimpleCache` instance and a bounded player pool for vertical short-form video feeds — never instantiate one `ExoPlayer` per `LazyColumn` / `VerticalPager` item. |

#### Native C++, custom graphics & device hardware — [29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) · [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md)

| Rule | Item |
|---|---|
| 🔴 | Compile and package every `.so` (including third-party prebuilts) with **16 KB ELF `LOAD` alignment** (the default from NDK r28; with r27 and older pass both `-Wl,-z,max-page-size=16384` and `-Wl,-z,common-page-size=16384`), and verify with `llvm-objdump` / `zipalign` in CI. |
| 🔴 | Never cache a raw `JNIEnv*` across threads or hold a local `jobject` past the native call return; promote cross-call references with `NewGlobalRef` and pair with `DeleteGlobalRef`. |
| 🔴 | Always call `imageProxy.close()` in a `finally` / completion callback in CameraX `ImageAnalysis`, and serialise every BLE `BluetoothGatt` read/write/MTU operation through a command queue. |

### 6 · ⚠️ Caveats & gotchas

- **A checklist that only grows is being ignored.** Track the count. If nothing has ever been removed because it was promoted to a compiler error or a CI gate, the list is a museum.
- **🔴 inflation destroys the tier.** Once a third of the list is "hard", reviewers stop distinguishing and check none of it. Promote to 🔴 only when you can name the defect that ships.
- **Checklists do not catch design errors.** Every item here is local — this file, this PR. The wrong module boundary passes every one of them. That is what design docs and ADRs are for.
- **A per-PR checklist and a per-release checklist are different artefacts.** Mixing them produces a PR template nobody completes and a release gate that misses the release-only checks (minified build, pre-launch report, mapping upload).
- **Sourcing matters.** An item copied from a blog post without a failure attached becomes cargo cult within two hires. Every row above names the chapter that explains the mechanism.

### 7 · 🧠 Misconceptions

- **"More items means higher quality."** A 200-item list is read by nobody. Quality correlates with how many items reached stage 4 (blocking automation), not with list length.
- **"Automation replaces review."** Automation replaces the *mechanical* part of review. Its actual product is reviewer attention that can now be spent on scope, ownership, and failure modes.
- **"If it passed CI, it meets the standard."** CI checks only the items that reached stage 3+. Everything at stage 2 is still enforced by a human who may have been in a hurry.
- **"Hard rules are non-negotiable."** They are non-negotiable *silently*. A documented exception with a reason and a date is a correct use of a hard rule; an undocumented deviation is not.
- **"Best practices are universal."** Almost none are. Nearly every item above is conditioned on the platform's constraints — process death, frame deadlines, the 10 KB `Data` cap, R8. Move the code to a server and half the list evaporates.

### 8 · ✅❌ Pros & cons

| Dimension | With an enforced checklist | Without |
|---|---|---|
| Review time | Shorter once tools do the mechanical part; the reviewer reads design, not formatting | Every review re-derives the standard |
| Defect recurrence | Post-mortem → new gate closes the class | Same class recurs; each incident is treated as novel |
| CI time | A few more minutes before each merge (lint, detekt, ABI check, screenshots) | Faster CI, more faults in production |
| Build config complexity | Convention plugins and baselines to maintain; one more thing that breaks on AGP upgrades | Nothing to maintain, nothing enforced |
| Onboarding | New people learn the rules from the list | New people learn the rules from incidents |
| Failure mode | List rots into ritual if nobody prunes it | Standards vary per reviewer and per day |
| Binary/runtime cost | Zero — every item is a build- or review-time construct | Zero |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Team ≥ 3 engineers, shipping to production | The full tiered list, with 🔴 items promoted to CI gates | Relying on the most experienced reviewer being available |
| Solo developer, pre-launch prototype | The 🔴 subset for data loss, security, and release only | A list of over a hundred rows that you will not read |
| A rule you have explained in review 3+ times | Write a lint/detekt rule or a convention-plugin default | A fourth review comment |
| A rule that needs judgement (module boundary, abstraction) | Keep it human; add it to the design-review prompts instead | Trying to encode taste in a lint rule and getting false positives |
| A rule with no observable failure | Delete it | Keeping it "for consistency" |
| Onboarding an unfamiliar codebase | Read this list first, then the chapter each row links to | Reading the codebase top to bottom |

### 10 · 🔍 How to observe it

- **Is the list actually enforced?** `./gradlew lintRelease detekt checkKotlinAbi`: anything reported here is at stage 3; anything that fails the build is at stage 4.
- **What escaped?** Search your issue tracker for incidents in the last two quarters and map each to a row above. A row that has caught nothing and prevented nothing is a candidate for deletion; an incident that maps to no row is a missing item.
- **Is 🔴 inflated?** Count: `grep -c '^| 🔴' 25-*.md`. When most of a list is 🔴, the colour no longer tells you anything. The list above fails that test, because it joins the hard rules of twenty subjects. Yours should not.
- **Are suppressions growing?** `git log -S "@Suppress" --oneline` and the size of your detekt/lint baseline files over time. A baseline that only grows means the tool was neutralised rather than adopted.

### 11 · 📚 References

- [Android quality guidelines — the four pillars](https://developer.android.com/quality)
- [Core app quality checklist](https://developer.android.com/docs/quality-guidelines/core-app-quality)
- [Architecture recommendations (strongly recommended / recommended / optional)](https://developer.android.com/topic/architecture/recommendations)
- Every chapter of this guide ends with its own `## ✅ Best practices checklist`; this section is the deduplicated union of those, and each row links to the chapter that explains the mechanism.
- Kotlin coding conventions (kotlinlang.org) and the Android Kotlin style guide for the formatting rules this list deliberately omits — those belong in ktlint/Spotless, not in review.

---

## Precise definitions

For looking up. You have met most of these words in the chapter; here they are stated exactly, together with what they are often confused with.

| Term | Precise definition | What it is *not* |
|---|---|---|
| **Definition of ready** | The entry gate: the conditions a work item must satisfy *before* anyone starts it — problem stated, acceptance criteria written, non-functional constraints named, dependencies identified, design doc linked if the change is risky. | Not an estimate, and not "the ticket has a title". |
| **Definition of done** | The exit gate: the conditions a work item must satisfy before it counts as finished — merged, tested at the layer that can actually fail, accessibility and localisation checked, telemetry wired, rollout plan and kill switch decided. | Not "the PR is approved". Approval is one input to done, not done. |
| **Hard rule (🔴)** | A rule whose violation produces a defect class you will ship: data loss, a crash, a leak, a security hole, a broken ABI, or an unshippable release. Deviating requires a documented exception, not a preference. | Not "the way we like it". If a reasonable engineer can deviate without a bug appearing, it is not a hard rule. |
| **Judgement call (🟠)** | A default that is right most of the time and wrong in nameable circumstances. Deviating is allowed when the circumstance is stated in the PR or ADR. | Not a suggestion to ignore silently. The obligation is to say *why*. |
| **Design doc** | A pre-implementation document whose job is to make a decision reviewable while it is still cheap to change: problem, goals/non-goals, constraints, proposal, alternatives, risks. | Not a specification of the code you already wrote. A doc written after the branch exists is documentation, not design. |
| **ADR** (Architecture Decision Record) | A short, immutable record of one decision, its context, and its consequences. Superseded by a new ADR; never edited to say something different. | Not a design doc (which covers a whole feature) and not a wiki page (which is mutable and current). |
| **Walking skeleton** | The thinnest end-to-end slice that exercises every seam of the system — UI event → state holder → repository → network → database → telemetry → release build — with almost no feature content. | Not a prototype (throwaway) and not an MVP (a product scope decision). The skeleton is production code that stays. |
| **Feature flag** | A temporary switch that decouples deploy from release, with an owner and an expiry date. | Not configuration. A switch with no expiry date is either configuration or debt. |
| **Kill switch** | A permanent, deliberately tested remote control that disables one capability during an incident. | Not a feature flag. It has no expiry, and it is exercised in the release runbook rehearsal. |
| **Non-functional requirement (NFR)** | A condition on *how* the app must work: speed, offline behaviour, oldest supported Android version, languages, privacy. | Not a feature. It has no button, which is why it is forgotten. |
| **Staged rollout** | Serving a new release to an increasing fraction of users, with numeric halt criteria agreed *before* the ramp starts. | Not a soak test. Time on a stage is worthless without a metric that can stop it. |
| **SLO** (service level objective) | A target that the team sets for itself, such as "at least 99.8% of daily users see no crash". | Not a limit set by Google Play. Your own target should be stricter. |
| **Halt criteria** | Numeric, pre-agreed thresholds that convert a rollout decision from a debate into a procedure. | Not "if it looks bad". A threshold decided while the graph is moving is decided by whoever argues hardest. |
| **Tech debt** | A deliberate or discovered shortfall between the current design and the design the current requirements deserve, with an estimated interest rate (how much it slows the next change). | Not "code I would have written differently". Debt without a cost estimate cannot be prioritised. |
| **Flaky test** | A test whose result varies without a change in the code under test. It is a defect in the test system with an owner and a deadline, not a nuisance. | Not "an environment problem". Flakiness that is tolerated silently removes CI's authority. |
| **Blameless post-mortem** | An incident write-up whose conclusions are all systemic: a missing gate, an unclear contract, an untested path. | Not a review of an individual's judgement. If the action item is "be more careful", the analysis stopped too early. |

---

## 🧩 Design patterns in play

Process artefacts are not runtime objects, so several of these are deliberately tagged 🟡 *approximate*: the collaboration is real, the participants are documents and tools rather than instances.

| Component | Pattern | Why it qualifies | Participants and wiring |
|---|---|---|---|
| Design-doc template | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡 | The template fixes the invariant sequence of sections; each feature supplies the varying content at fixed hook points | Abstract skeleton = the section list; hooks = problem/constraints/alternatives filled per feature; the reviewer depends on the skeleton, not on the feature |
| ADR | [Memento](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#memento) 🟡 | Captures decision context at a point in time so it can be understood later without exposing the internals that produced it | Memento = the ADR file; Originator = the team's decision state; Caretaker = version control, which stores it without interpreting it |
| Feature flag | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Runtime configuration selects one of two interchangeable implementations behind a fixed call site | Context = the feature entry point; ConcreteStrategy = old path / new path; the selector is the flag service, so callers are unchanged |
| Kill switch | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) 🟡 | A remote operational instruction is reified as a named, transportable request executed elsewhere | Command = "disable capability X"; Invoker = remote-config console; Receiver = the app's feature gate; the client is on-call, not the code |
| Repository in app architecture | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) 🟡 | Presents one coherent data API over DAO, network, DataStore, and sync internals | Facade = the repository interface; Subsystems = DAO / remote data source / worker; Client = ViewModel or use case, which depends only on the facade |
| UDF state rendering | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) 🟡 | UI subscribes to state change notifications — but lifecycle-aware collection, conflation, replay, and cancellation make it strictly richer than GoF Observer | Subject = `StateFlow` in the state holder; Observer = the lifecycle-scoped collector; the dependency points from UI to state holder, never back |
| Convention Gradle plugin | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) + [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) 🟡 | Hides AGP/KGP wiring behind one plugin ID, and applies a fixed configuration skeleton with module-specific values | Facade = the plugin ID; Subsystems = AGP, Kotlin, lint, test options; hook = the module's own `build.gradle.kts` and extension points |
| CODEOWNERS routing | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | A changed path is matched against ordered ownership rules; later rules can override earlier ones | Handlers = the ordered CODEOWNERS entries; Request = the changed file path; the repository host walks the chain and stops at the last match |
| Staged rollout | [State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state) 🟡 | Exposure percentage is a state machine whose transitions are gated by metric predicates, and the same "release" behaves differently in each state | States = internal / closed / 1% / 5–50% / 100% / halted; transition guards = halt criteria; the release is the context object |
| `AGENTS.md` conventions file | Not a GoF pattern 🔴 | Written rules interpreted by humans and tools; there is no runtime object collaboration to describe | Calling it Interpreter is a category error — Interpreter needs a grammar, an AST, and an `interpret` operation over a context |
| PR checklist | Not a GoF pattern 🔴 | A process artefact, not an object structure. It supports Single Responsibility in *process* design, which is a different discipline | Participants are humans and CI jobs; there is no participant that could be substituted at runtime |

```mermaid
flowchart LR
    Doc[Design doc · Template Method] --> Review[Design review]
    Review --> ADR[ADR · Memento]
    ADR --> Conv[Conventions + convention plugins · Facade]
    Conv --> CI[Automated gates]
    CI --> Rollout[Staged rollout · State]
    Rollout --> Obs[Vitals + crash dashboards]
    Obs -->|evidence| Doc
```

The direction of dependency matters: conventions and ADRs live in the repository and are consumed by CI; CI gates the artefact that the rollout system exposes; observability feeds evidence back into the next design doc. The loop is deliberately cyclic because Android production behaviour — OEM, API level, network, locale, assistive technology — is only partially knowable before release.

---

## 🎤 Senior-level questions

1. **Why must non-functional requirements be fixed before UI design, rather than in parallel?**
   - **Answer:** Because UI states become promises. Once a screen shows a list with optimistic mark-read and an offline empty state, the backend must support cursor pagination and idempotent writes, storage must be durable across process death, and the release must be gated on a startup budget that includes the extra initialisation. Deciding offline behaviour, `minSdk`, startup budget, privacy posture, form factors, and locale scope first is not process ceremony — it is the only order in which those decisions are independent of each other. The caveat: a visual prototype can absolutely be built first; the mistake is letting the prototype's assumptions become the contract without anyone deciding they should.

2. **Why is a walking skeleton better than building each layer completely before moving to the next?**
   - **Answer:** A layer-complete approach defers all integration risk to the end, and integration is where Android-specific failures live: dependency direction, DTO mapping, Room migration paths, R8 behaviour, threading, and process-death restore. A skeleton exercises every seam while there is almost nothing to change. The trade-off is real — the first slice takes longer and shows less — and the failure mode is over-building it into a framework. Keep it thin: one query, one repository, one state holder, one test.

3. **A rollout at 25% shows ANRs rising while crash-free sessions are flat. What do you do, and what does that pattern tell you?**
   - **Answer:** Halt first, investigate second; halting is free and each additional percentage point is not. The pattern — ANRs without crashes — points at main-thread blocking rather than a logic error: a slow Room migration on first launch after update, a synchronous disk read added to startup, lock contention, binder stalls into `system_server`, or a broadcast receiver doing work. Filter Vitals by this version code only, then segment by device model and API level, because an ANR concentrated on one OEM's build will be invisible in the aggregate. If a kill switch covers the new path, toggle it and watch for 15 minutes before writing any code. Remember Vitals lags one to two days, so your own SDK-side signal is the one to gate on.

4. **A feature passes QA and fails in production after process death. Where is the design gap?**
   - **Answer:** State ownership was never decided. Values in `remember` are lost even on rotation. A ViewModel survives rotation and not process death. Only `rememberSaveable`, `SavedStateHandle`, DataStore, Room or the server survive that. QA did not catch it because rotation is not process death and swiping from Recents deletes the saved `Bundle` rather than exercising it — the reproduction is backgrounding the app and then `adb shell am kill <package>`. The fix is a written policy per screen: what the user would be angry to lose goes to durable storage, what is merely inconvenient goes to saved state, and the rest is legitimately transient.

5. **Why does an ADR have to be immutable, when a wiki page could just be kept current?**
   - **Answer:** Because the question an ADR answers is "what did we believe when we chose this?", and a current-state document cannot answer it. The most expensive failure ADRs prevent is accidental reversal: an engineer sees a constraint that looks arbitrary, removes it as cleanup, and re-introduces the incident it prevented. That only works if the record preserves the context as it was, including alternatives that were rejected for reasons which may no longer apply. A wiki page edited into its new form erases exactly the information you needed. Superseding rather than editing keeps the timeline intact; the cost is that you must maintain statuses, and a stale "Accepted" ADR is worse than none.

6. **Your team has many flaky tests and developers have started ignoring CI. Diagnose the organisational failure and fix it.**
   - **Answer:** CI has lost authority because it no longer carries information. Flakiness teaches a specific lesson — a red build is an opinion — and once learned it applies to real failures too, so genuine regressions merge. The fix is sequenced: stop adding gates, quarantine every flake with a named owner and a deadline, track flake rate as a visible metric, and rewrite or delete the ones that cannot be stabilised. Technically, nearly all Android flakiness is non-determinism in the test rather than in the environment: wall-clock delays instead of `runTest` virtual time, real dispatchers instead of injected ones, unpinned JDK font metrics under a JVM screenshot renderer, animations not disabled, or non-deterministic dark-mode detection. The trade-off is short-term velocity loss; the alternative is a permanently advisory build.

7. **Why phrase a code-review checklist as questions rather than rules?**
   - **Answer:** A rule ("the ViewModel must not hold a Context") is answered by scanning for a symbol; a question ("what holds a reference to this object, and can that holder outlive the screen?") forces the reviewer to reason about lifetime across files, which is where the defect actually is. Rules also compose badly: the leak you ship is usually a combination — a listener registered in `onCreate`, removed in `onDestroyView`, on an object retained by a singleton — that no single rule names. The counter-argument is real: questions are slower and harder for a junior reviewer, which is exactly why everything mechanical should be automated so the human budget is spent here.

8. **Why centralise Gradle configuration in convention plugins instead of letting each module configure itself?**
   - **Answer:** Because Android build policy is cross-cutting — SDK levels, Java and Kotlin options, desugaring, resource prefixes, lint, test options, Compose setup, publishing — and duplicating it across N modules means an AGP upgrade is N edits against N slightly-drifted files. A convention plugin is a Facade over AGP and KGP plus a Template Method for module configuration: one edit, applied everywhere, in code that can be tested with `ProjectBuilder` or TestKit. Now in Android splits this into sixteen plugins by concern rather than one large one, which matters because a module that needs only library configuration should not inherit Compose and Hilt setup. The failure mode is over-abstraction: without explicit extension points, a module with a legitimate difference copies the plugin's contents into its own build file and you get drift *plus* a plugin.

9. **A team consistently ships features that pass every test and fail in production. What systemic gaps does that indicate?**
   - **Answer:** The test environment does not model production along at least three axes. **Build:** tests run against debug builds, so R8 shrinking, obfuscation, and missing keep rules are never exercised — the fix is a minified smoke test on a real device as a release gate. **Device:** one emulator API level does not represent the user API-level and OEM distribution — the fix is a pre-launch report plus a matrix at min, current, and target API. **Configuration:** flags, remote-config values, A/B allocations, and certificate chains differ between staging and production, and configuration-sensitive bugs only appear when real configuration meets real users — which is precisely what a 1% canary is for. A fourth, often missed: tests run with "Don't keep activities" off and unlimited network, so process death and slow networks are never in the matrix.

10. **A feature flag saved you during an incident, and six months later the codebase is full of dead branches. What went wrong, and what is the mechanism that prevents it?**
    - **Answer:** The flag had no expiry and no owner, so cleanup — the only stage with no visible customer — never happened. Each live flag doubles the reasoning and test surface of the code it guards, and two overlapping flags produce four states of which your tests cover one. The mechanism is to make the flag a typed registry entry with an expiry date and add a unit test that fails once any flag is past it, with a failure message that names deletion (not extension) as the required action. Separately, distinguish a flag from a kill switch: a kill switch is permanent by design, documented in the runbook, and rehearsed — it should never be on the expiry list, and conflating the two is why teams either keep everything forever or delete something they needed at 2 a.m.

11. **How do you decide whether a rule belongs in a lint rule, a test, a review question, or nowhere?**
    - **Answer:** By asking what evidence could prove the rule was violated. If a static pattern proves it (`GlobalScope`, the no-arg `Handler()` constructor, a hardcoded user-visible string), it is a lint or detekt rule — deterministic and free forever. If only runtime behaviour proves it (a migration works, state survives process death, startup is within budget), it must be a test or a benchmark, because no static check can establish it. If the answer depends on where the team is going (is this the right module? does this abstraction earn its keep?), it stays a human review question permanently. And if no evidence could distinguish compliance from violation, the rule is a preference and belongs nowhere — that last case is the most common and the least often admitted.

12. **A phone cannot be sent back to the previous version of an app. What does that change about how you design a release process?**
    - **Answer:** Everything after the upload. Because halting, which is possible even at 100%, protects only people who do not have the build yet, the population already on the bad version is permanent until a higher version code reaches them — so the process optimises for two things: reducing exposure before detection, and shortening time-to-mitigation without a release. Reducing exposure gives you the canary and the ramp with pre-agreed numeric halt criteria, since a threshold argued about while the graph moves is decided by whoever argues hardest. Shortening mitigation gives you a server-side kill switch on every significant new path, because toggling config is minutes and shipping a build is hours or days. It also makes two gates non-negotiable: archiving `mapping.txt` per `versionCode` (without it the stack traces are undecodable exactly when you need them) and rehearsing the kill switch, because one that has never been toggled in production is not known to work.

---

## ✅ Best practices checklist

- [ ] 🔴 Write non-functional requirements — `minSdk`, device tier, offline behaviour, startup and size budgets, privacy posture, accessibility scope, form factors, locales — before any screen design.
- [ ] 🔴 Agree the backend and data contract, including pagination style, error envelope, and ID stability, before building against it.
- [ ] 🟢 Build a walking skeleton in `main` — one vertical slice with an end-to-end test — before building breadth.
- [ ] 🔴 Install crash and ANR reporting, the analytics taxonomy, and performance baselines before the first internal build; they cannot answer questions about the past.
- [ ] 🔴 Require a design doc for cross-team, schema-changing, security-relevant, or hard-to-reverse work; a structured PR description is enough for anything reversible.
- [ ] 🟢 Write an ADR when the decision constrains code that does not exist yet; supersede rather than edit, and keep an index the team can find.
- [ ] 🔴 State every goal with the instrument that will measure it; a goal with no instrument cannot be reviewed after launch.
- [ ] 🟢 Design a library's call site in the README before the implementation, and treat every published symbol as permanent.
- [ ] 🔴 Check every library PR against a committed `.api` file (`checkKotlinAbi`), and deprecate through `WARNING → ERROR → removed` over at least one minor cycle.
- [ ] 🔴 Automate everything mechanical — format, lint, detekt, unit tests, ABI checks, screenshot diffs — so human review is spent on lifetime, threading, process death, permissions, insets, accessibility, minification, and test coverage.
- [ ] 🟠 Split any diff above roughly 400 lines, and always split a refactor from a behaviour change.
- [ ] 🔴 Promote every review comment you have made three times into a lint rule, a convention-plugin default, or a written convention.
- [ ] 🟢 Centralise build policy in convention plugins and versions in `libs.versions.toml`; test the plugins, and give them explicit extension points.
- [ ] 🟢 Keep an `AGENTS.md`-style conventions file in the repository whose build and test commands are exactly what CI runs.
- [ ] 🔴 Give every feature flag an owner and an expiry date in a typed registry, and fail the build when one expires.
- [ ] 🔴 For every feature that stores user data, state in the design what happens at sign-out and with a second account.
- [ ] 🟢 Keep pre-merge gates under five minutes; move anything slower to pre-release or nightly.
- [ ] 🔴 Run a minified release build against a real device as a release gate — R8 behaviour does not exist in debug builds.
- [ ] 🔴 Archive `mapping.txt` per `versionCode`; without it that release's crashes are permanently undecodable.
- [ ] 🔴 Write numeric halt criteria, the on-call owner, and the forward-hotfix path before a rollout starts, and segment metrics by version code and device model at every stage.
- [ ] 🔴 Pair every significant new code path with a server-side kill switch, and rehearse toggling it before you need it.
- [ ] 🔴 Make accessibility and localisation definition-of-done items with numeric criteria: 48 dp targets, 4.5:1 / 3:1 contrast, 200% font scale, `en-XA` and `ar-XB` pseudolocale passes, and RTL.
- [ ] 🔴 Treat flaky tests as defects with owners and deadlines; stop adding gates until the existing signal is trusted again.
- [ ] 🟠 Keep a tech-debt register with an interest estimate per item, and schedule at least one item per sprint.
- [ ] 🟢 After every incident, map it to a missing gate and add that gate; an action item that says "be more careful" means the analysis stopped too early.

---

## Where you are now

You can take a vague request, find the number behind it, and write a page that others can criticise. You know which decisions deserve a permanent note, how to cut the work so that a reviewer can check it, and how to release it so that a fault reaches few people and can be switched off. You also have a way to learn from what went wrong that does not depend on people being more careful.

The habit under all of it is asking a question at the moment when the answer is still cheap. Start with one: before your next feature, write down how you will know that it worked.

The next chapter is for looking things up and for interviews. It gathers the decisions, numbers and questions of the whole guide, with answers you can say aloud.

---

**Previous:** [← 24 · Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md) · **Index:** [README](README.md) · **Next:** [26 · Cheatsheet & Interview Bank →](26-cheatsheet-and-interview.md)
