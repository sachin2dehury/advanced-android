# EXECUTION PLAN v2 — "Advanced Android" guide completion

**Location:** `D:\MacBook\advanced-android`
**Status:** awaiting your validation. **No execution until you approve.**
*(Working artifact — deleted before hand-off.)*

---

## PART 0 — Answering a question you asked that I never answered

> M8: *"anything you are adding from your side ?"*

Here is exactly what I added beyond your list:

| Added | Why | Keep? |
|---|---|---|
| `00-introduction.md` | The "five forces" mental model that makes the rest derivable rather than memorised | your call |
| `19-platform-internals.md` | Zygote, Binder, ART, GC, LMKD, rendering pipeline — the layer beneath every API you listed | your call |
| `21-library-ecosystem.md` | How to *evaluate* a library, plus CameraX and Media3 (no other home) | your call |
| `22-kmp-and-beyond.md` | KMP, foldables/Wear/TV/Auto, Glance widgets, on-device AI (Gemini Nano, ML Kit, LiteRT) | your call |
| `26-cheatsheet-and-interview.md` | Decision tables, "numbers to know", graded interview bank | your call |
| Sections in existing chapters | Media3/ExoPlayer, Apollo GraphQL, Okio, adaptive layouts, predictive back, edge-to-edge | your call |

From the Google-sample gap analysis you asked for (M8): CameraX, Media3, Credential Manager,
design-system governance, screenshot testing, `dependency-guard`.

**Say the word and I drop any of these.**

---

## PART 1 — Your 71 topics → chapter mapping (for you to validate)

| Your topics | Chapter |
|---|---|
| app component · manifest · resources · localisation · activity · intent · fragment · services · broadcast · content provider · process · app start up · deeplinking | **06** (deeplink also **07**) |
| navigation · viewmodel · livedata | **07** |
| view · viewgroups · viewbinding · recyclerview · airbnb epoxy · lottie | **08** |
| architecture · multimodule | **09** |
| hilt · dagger · koin | **10** |
| room · data store · shared pref · encrypted shared pref · paging · firestore | **11** |
| retrofit · okhttp · ktor · moshi · gson · coil · glide · stetho | **12** |
| coroutines · flow | **03** |
| work manager · jobscheduler · alarm · notification · executors · threads · **handlers** | **13** |
| benchmarking · leakcanary · memory leaks · performance optimisation | **14** |
| anr and crash · crashlytics · analytics · firebase perf · timber · custom crash lib | **15** |
| gradle · gradle plugin · build cache · proguard · r8 · app bundles · kapt/ksp · lints · ktlint | **16** |
| testing | **17** |
| security · permission · location | **18** |
| firebase · remoteconfig | **20** |
| camera x | **21** |
| compose | **04, 05** |
| kotlin + its apis | **01, 02** |
| auth apis | **23** |
| maven publish · aar creation & consumption · lib design | **24** |
| best practices · app design process | **25** |

Machine-verified: **87/87** searched terms present.

---

## PART 2 — Measured state

27 chapters · 2.37 MB · 35,679 lines.

| Verdict | Count | Chapters |
|---|---|---|
| **DONE** | 5 | 03, 11, 12, 18, 23 |
| **EXEMPT** | 2 | 00 (intro), 26 (cheatsheet — reference format by design) |
| **NEEDS WORK** | 20 | 01, 02, 04, 05, 06, 07, 08, 09, 10, 13, 14, 15, 16, 17, 19, 20, 21, 22, 24, 25 |

### Root causes of the damage — and the prevention

| Defect | Cause | Prevention |
|---|---|---|
| Lines repeated up to 99× | Agents padded to hit line targets | **No line targets.** Padding is a hard gate |
| Required blocks deleted | Agents saw duplicates → deleted instead of rewriting | Rule: **rewrite per topic, never delete structure** |
| Fabricated Nav3 API | No verification requirement | **Never invent a signature** → prose + `🟡 verify` |
| Non-compiling code | No compile-sanity check | Code gate + independent duck pass |
| Sustained API failures | 18 concurrent agents on 100–300 KB files | **Max 5 concurrent** |
| Wrong model | My error | Opus 5 pinned in every dispatch |

---

## PART 3 — Definition of Done (machine-checked)

### Per `## ` topic — all 11 elements, each **topic-specific**

| # | Element | Your requirement |
|---|---|---|
| 1 | One-line summary | M1 |
| 2 | **Concepts / precise definition** | M1, M10 |
| 3 | **Problem it solves** | M4 |
| 4 | **Why it was designed this way** | M4 |
| 5 | 🏗️ **How it works internally** | M4, M10, M12 |
| 6 | **Example** — real, commented, compiles | M4 |
| 7 | ⚠️ **Caveats & gotchas** | M1 |
| 8 | 🧠 **Misconceptions** | M1 |
| 9 | ✅❌ **Pros & cons** — table, real costs | M1 |
| 10 | 🎯 **When to use / avoid** — table, names the alternative | M1 |
| 11 | 📚 **Refs / links** | M1, M12 |

### Per chapter

| Gate | Threshold |
|---|---|
| `🧩 Design patterns in play` | present **+ why it qualifies + how components link** (M10) |
| `🎤 Senior-level questions` | 8–15 at senior depth (M11) |
| `✅ Best practices checklist` | 10–25 specific items (M8) |
| Padding | < 50 lines repeating 4+ times |
| Sources | Google docs first; blog sources cited where relevant (M3) |
| Code | compiles as written; zero invented signatures |
| Links | relative links + anchors resolve (GitHub slug rules) |
| Version baseline | API 37 / AGP 9.3 / Kotlin 2.4.10 / Nav3 / KSP2 |
| `**Next:**` chain | 00→…→25→26 intact |

---

## PART 4 — Execution: two passes per chapter

**Pass A — Build** (Opus 5 · 1 agent : 1 file · 5 concurrent)
Restore/complete all 11 elements per topic; strip padding; fix facts and code.

**Pass B — Rubber duck** (Opus 5 · 1 agent : 1 file) ← *missing from v1*
An independent agent grills the finished chapter for factual errors, invented APIs,
non-compiling code, stale-for-2026 claims, thin internals, wrong pattern mappings, broken
links — and **applies fixes**, not just reports them.

You asked for rubber duck three times (M1, M13, M28). Every chapter now gets it.

| Wave | Chapters | Notes |
|---|---|---|
| **1** | 07, 08, 13, 14, 15 | Heaviest damage. ch13 = handlers (M9); ch15 = custom crash lib (M13) |
| **2** | 19, 20, 21, 01, 06 | ch01 Kotlin (M5); ch06 components/manifest/resources/localisation (M6) |
| **3** | 16, 17, 24, 25, 10 | ch16 gradle plugin + build cache (M7); ch24 maven/AAR (M8); ch25 design process (M8) |
| **4** | 02, 04, 05, 09, 22 | ch02 Kotlin APIs (M5); Compose; architecture; KMP |
| **5** | duck pass over all 20 | independent verification |
| **6** | final gate · README index refresh · delete `PLAN.md` | |

---

## PART 5 — Final verification (I run these, not the agents)

1. Per-chapter gate table — 11 elements vs `## ` topic count.
2. Padding detector across all 27.
3. 87-topic presence re-check.
4. Link + anchor + `**Next:**` chain resolution.
5. Cross-chapter contradiction scan (Nav3, DataStore, KSP, Coil/Glide, Hilt).
6. README topic index refreshed against final headings.

**No completion claim until 25/25 non-exempt chapters pass every gate.**

---

## PART 6 — What I need from you

1. **Part 0** — keep or drop the chapters I added?
2. **Part 1** — anything mis-filed or still missing from your list?
3. **ch00 + ch26 exempt** from per-topic blocks — agreed?
4. Then say go, and I run waves 1→6.
