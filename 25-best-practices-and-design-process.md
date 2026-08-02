# 25 · Best Practices & Design Process

> Senior Android work is less about memorising APIs and more about choosing constraints early, making trade-offs explicit, and building a process that catches mistakes before users do.

**In this chapter:** [Master checklist](#master-best-practices-checklist) · [Designing an app](#designing-an-app-from-scratch) · [Designing a feature](#designing-a-feature) · [Designing a library](#designing-a-librarysdk) · [ADRs](#architecture-decision-records-adrs) · [Code review](#code-review) · [Team conventions](#team-conventions) · [Quality gates and release](#quality-gates-and-release-process) · [Accessibility and localisation](#accessibility-and-localisation-as-process) · [Anti-patterns](#common-organisational-anti-patterns) · [30/60/90 plan](#a-306090-self-improvement-plan)

---

## Master best-practices checklist

**In one line:** best practices are executable constraints: a good checklist is specific enough that a reviewer, test, or tool can say pass/fail.

| Tag | Meaning |
|---|---|
| 🔴 Hard rule | Correctness, security, reliability, or release risk. |
| 🟠 Judgement call | Allowed when documented. |
| 🟢 Do this | Current default. |
| 🔺 Rarely correct | Needs explicit justification. |

### Kotlin

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🟠 | Avoid hidden global mutable state for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🟢 | Measure the risky path in release builds for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🟠 | Handle process death and configuration changes for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🟢 | Use single source of truth and UDF where state changes for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🔴 | Validate security and privacy before launch for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🟠 | Write tests before risky behavior becomes broad for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🟢 | Automate mechanical checks in CI for Kotlin. | 01-kotlin-language-deep-dive.md |
| 🔴 | Document judgement calls in ADRs for Kotlin. | 01-kotlin-language-deep-dive.md |

### coroutines

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for coroutines. | 03-coroutines-and-flow.md |
| 🟠 | Avoid hidden global mutable state for coroutines. | 03-coroutines-and-flow.md |
| 🟢 | Measure the risky path in release builds for coroutines. | 03-coroutines-and-flow.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for coroutines. | 03-coroutines-and-flow.md |
| 🟠 | Handle process death and configuration changes for coroutines. | 03-coroutines-and-flow.md |
| 🟢 | Use single source of truth and UDF where state changes for coroutines. | 03-coroutines-and-flow.md |
| 🔴 | Validate security and privacy before launch for coroutines. | 03-coroutines-and-flow.md |
| 🟠 | Write tests before risky behavior becomes broad for coroutines. | 03-coroutines-and-flow.md |
| 🟢 | Automate mechanical checks in CI for coroutines. | 03-coroutines-and-flow.md |
| 🔴 | Document judgement calls in ADRs for coroutines. | 03-coroutines-and-flow.md |

### Compose

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for Compose. | 04-compose-internals-and-state.md |
| 🟠 | Avoid hidden global mutable state for Compose. | 04-compose-internals-and-state.md |
| 🟢 | Measure the risky path in release builds for Compose. | 04-compose-internals-and-state.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for Compose. | 04-compose-internals-and-state.md |
| 🟠 | Handle process death and configuration changes for Compose. | 04-compose-internals-and-state.md |
| 🟢 | Use single source of truth and UDF where state changes for Compose. | 04-compose-internals-and-state.md |
| 🔴 | Validate security and privacy before launch for Compose. | 04-compose-internals-and-state.md |
| 🟠 | Write tests before risky behavior becomes broad for Compose. | 04-compose-internals-and-state.md |
| 🟢 | Automate mechanical checks in CI for Compose. | 04-compose-internals-and-state.md |
| 🔴 | Document judgement calls in ADRs for Compose. | 04-compose-internals-and-state.md |

### architecture

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for architecture. | 09-architecture-and-modularization.md |
| 🟠 | Avoid hidden global mutable state for architecture. | 09-architecture-and-modularization.md |
| 🟢 | Measure the risky path in release builds for architecture. | 09-architecture-and-modularization.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for architecture. | 09-architecture-and-modularization.md |
| 🟠 | Handle process death and configuration changes for architecture. | 09-architecture-and-modularization.md |
| 🟢 | Use single source of truth and UDF where state changes for architecture. | 09-architecture-and-modularization.md |
| 🔴 | Validate security and privacy before launch for architecture. | 09-architecture-and-modularization.md |
| 🟠 | Write tests before risky behavior becomes broad for architecture. | 09-architecture-and-modularization.md |
| 🟢 | Automate mechanical checks in CI for architecture. | 09-architecture-and-modularization.md |
| 🔴 | Document judgement calls in ADRs for architecture. | 09-architecture-and-modularization.md |

### DI

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for DI. | 10-dependency-injection.md |
| 🟠 | Avoid hidden global mutable state for DI. | 10-dependency-injection.md |
| 🟢 | Measure the risky path in release builds for DI. | 10-dependency-injection.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for DI. | 10-dependency-injection.md |
| 🟠 | Handle process death and configuration changes for DI. | 10-dependency-injection.md |
| 🟢 | Use single source of truth and UDF where state changes for DI. | 10-dependency-injection.md |
| 🔴 | Validate security and privacy before launch for DI. | 10-dependency-injection.md |
| 🟠 | Write tests before risky behavior becomes broad for DI. | 10-dependency-injection.md |
| 🟢 | Automate mechanical checks in CI for DI. | 10-dependency-injection.md |
| 🔴 | Document judgement calls in ADRs for DI. | 10-dependency-injection.md |

### data

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for data. | 11-data-and-persistence.md |
| 🟠 | Avoid hidden global mutable state for data. | 11-data-and-persistence.md |
| 🟢 | Measure the risky path in release builds for data. | 11-data-and-persistence.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for data. | 11-data-and-persistence.md |
| 🟠 | Handle process death and configuration changes for data. | 11-data-and-persistence.md |
| 🟢 | Use single source of truth and UDF where state changes for data. | 11-data-and-persistence.md |
| 🔴 | Validate security and privacy before launch for data. | 11-data-and-persistence.md |
| 🟠 | Write tests before risky behavior becomes broad for data. | 11-data-and-persistence.md |
| 🟢 | Automate mechanical checks in CI for data. | 11-data-and-persistence.md |
| 🔴 | Document judgement calls in ADRs for data. | 11-data-and-persistence.md |

### networking

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for networking. | 12-networking-serialization-images.md |
| 🟠 | Avoid hidden global mutable state for networking. | 12-networking-serialization-images.md |
| 🟢 | Measure the risky path in release builds for networking. | 12-networking-serialization-images.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for networking. | 12-networking-serialization-images.md |
| 🟠 | Handle process death and configuration changes for networking. | 12-networking-serialization-images.md |
| 🟢 | Use single source of truth and UDF where state changes for networking. | 12-networking-serialization-images.md |
| 🔴 | Validate security and privacy before launch for networking. | 12-networking-serialization-images.md |
| 🟠 | Write tests before risky behavior becomes broad for networking. | 12-networking-serialization-images.md |
| 🟢 | Automate mechanical checks in CI for networking. | 12-networking-serialization-images.md |
| 🔴 | Document judgement calls in ADRs for networking. | 12-networking-serialization-images.md |

### background work

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for background work. | 13-concurrency-and-background-work.md |
| 🟠 | Avoid hidden global mutable state for background work. | 13-concurrency-and-background-work.md |
| 🟢 | Measure the risky path in release builds for background work. | 13-concurrency-and-background-work.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for background work. | 13-concurrency-and-background-work.md |
| 🟠 | Handle process death and configuration changes for background work. | 13-concurrency-and-background-work.md |
| 🟢 | Use single source of truth and UDF where state changes for background work. | 13-concurrency-and-background-work.md |
| 🔴 | Validate security and privacy before launch for background work. | 13-concurrency-and-background-work.md |
| 🟠 | Write tests before risky behavior becomes broad for background work. | 13-concurrency-and-background-work.md |
| 🟢 | Automate mechanical checks in CI for background work. | 13-concurrency-and-background-work.md |
| 🔴 | Document judgement calls in ADRs for background work. | 13-concurrency-and-background-work.md |

### performance

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for performance. | 14-performance-and-memory.md |
| 🟠 | Avoid hidden global mutable state for performance. | 14-performance-and-memory.md |
| 🟢 | Measure the risky path in release builds for performance. | 14-performance-and-memory.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for performance. | 14-performance-and-memory.md |
| 🟠 | Handle process death and configuration changes for performance. | 14-performance-and-memory.md |
| 🟢 | Use single source of truth and UDF where state changes for performance. | 14-performance-and-memory.md |
| 🔴 | Validate security and privacy before launch for performance. | 14-performance-and-memory.md |
| 🟠 | Write tests before risky behavior becomes broad for performance. | 14-performance-and-memory.md |
| 🟢 | Automate mechanical checks in CI for performance. | 14-performance-and-memory.md |
| 🔴 | Document judgement calls in ADRs for performance. | 14-performance-and-memory.md |

### memory

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for memory. | 14-performance-and-memory.md |
| 🟠 | Avoid hidden global mutable state for memory. | 14-performance-and-memory.md |
| 🟢 | Measure the risky path in release builds for memory. | 14-performance-and-memory.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for memory. | 14-performance-and-memory.md |
| 🟠 | Handle process death and configuration changes for memory. | 14-performance-and-memory.md |
| 🟢 | Use single source of truth and UDF where state changes for memory. | 14-performance-and-memory.md |
| 🔴 | Validate security and privacy before launch for memory. | 14-performance-and-memory.md |
| 🟠 | Write tests before risky behavior becomes broad for memory. | 14-performance-and-memory.md |
| 🟢 | Automate mechanical checks in CI for memory. | 14-performance-and-memory.md |
| 🔴 | Document judgement calls in ADRs for memory. | 14-performance-and-memory.md |

### security

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for security. | 18-security-and-privacy.md |
| 🟠 | Avoid hidden global mutable state for security. | 18-security-and-privacy.md |
| 🟢 | Measure the risky path in release builds for security. | 18-security-and-privacy.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for security. | 18-security-and-privacy.md |
| 🟠 | Handle process death and configuration changes for security. | 18-security-and-privacy.md |
| 🟢 | Use single source of truth and UDF where state changes for security. | 18-security-and-privacy.md |
| 🔴 | Validate security and privacy before launch for security. | 18-security-and-privacy.md |
| 🟠 | Write tests before risky behavior becomes broad for security. | 18-security-and-privacy.md |
| 🟢 | Automate mechanical checks in CI for security. | 18-security-and-privacy.md |
| 🔴 | Document judgement calls in ADRs for security. | 18-security-and-privacy.md |

### auth

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for auth. | 23-authentication-and-identity.md |
| 🟠 | Avoid hidden global mutable state for auth. | 23-authentication-and-identity.md |
| 🟢 | Measure the risky path in release builds for auth. | 23-authentication-and-identity.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for auth. | 23-authentication-and-identity.md |
| 🟠 | Handle process death and configuration changes for auth. | 23-authentication-and-identity.md |
| 🟢 | Use single source of truth and UDF where state changes for auth. | 23-authentication-and-identity.md |
| 🔴 | Validate security and privacy before launch for auth. | 23-authentication-and-identity.md |
| 🟠 | Write tests before risky behavior becomes broad for auth. | 23-authentication-and-identity.md |
| 🟢 | Automate mechanical checks in CI for auth. | 23-authentication-and-identity.md |
| 🔴 | Document judgement calls in ADRs for auth. | 23-authentication-and-identity.md |

### testing

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for testing. | 17-testing.md |
| 🟠 | Avoid hidden global mutable state for testing. | 17-testing.md |
| 🟢 | Measure the risky path in release builds for testing. | 17-testing.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for testing. | 17-testing.md |
| 🟠 | Handle process death and configuration changes for testing. | 17-testing.md |
| 🟢 | Use single source of truth and UDF where state changes for testing. | 17-testing.md |
| 🔴 | Validate security and privacy before launch for testing. | 17-testing.md |
| 🟠 | Write tests before risky behavior becomes broad for testing. | 17-testing.md |
| 🟢 | Automate mechanical checks in CI for testing. | 17-testing.md |
| 🔴 | Document judgement calls in ADRs for testing. | 17-testing.md |

### build

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for build. | 16-gradle-build-r8-delivery.md |
| 🟠 | Avoid hidden global mutable state for build. | 16-gradle-build-r8-delivery.md |
| 🟢 | Measure the risky path in release builds for build. | 16-gradle-build-r8-delivery.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for build. | 16-gradle-build-r8-delivery.md |
| 🟠 | Handle process death and configuration changes for build. | 16-gradle-build-r8-delivery.md |
| 🟢 | Use single source of truth and UDF where state changes for build. | 16-gradle-build-r8-delivery.md |
| 🔴 | Validate security and privacy before launch for build. | 16-gradle-build-r8-delivery.md |
| 🟠 | Write tests before risky behavior becomes broad for build. | 16-gradle-build-r8-delivery.md |
| 🟢 | Automate mechanical checks in CI for build. | 16-gradle-build-r8-delivery.md |
| 🔴 | Document judgement calls in ADRs for build. | 16-gradle-build-r8-delivery.md |

### release

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for release. | 16-gradle-build-r8-delivery.md |
| 🟠 | Avoid hidden global mutable state for release. | 16-gradle-build-r8-delivery.md |
| 🟢 | Measure the risky path in release builds for release. | 16-gradle-build-r8-delivery.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for release. | 16-gradle-build-r8-delivery.md |
| 🟠 | Handle process death and configuration changes for release. | 16-gradle-build-r8-delivery.md |
| 🟢 | Use single source of truth and UDF where state changes for release. | 16-gradle-build-r8-delivery.md |
| 🔴 | Validate security and privacy before launch for release. | 16-gradle-build-r8-delivery.md |
| 🟠 | Write tests before risky behavior becomes broad for release. | 16-gradle-build-r8-delivery.md |
| 🟢 | Automate mechanical checks in CI for release. | 16-gradle-build-r8-delivery.md |
| 🔴 | Document judgement calls in ADRs for release. | 16-gradle-build-r8-delivery.md |

### observability

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for observability. | 15-crash-anr-and-observability.md |
| 🟠 | Avoid hidden global mutable state for observability. | 15-crash-anr-and-observability.md |
| 🟢 | Measure the risky path in release builds for observability. | 15-crash-anr-and-observability.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for observability. | 15-crash-anr-and-observability.md |
| 🟠 | Handle process death and configuration changes for observability. | 15-crash-anr-and-observability.md |
| 🟢 | Use single source of truth and UDF where state changes for observability. | 15-crash-anr-and-observability.md |
| 🔴 | Validate security and privacy before launch for observability. | 15-crash-anr-and-observability.md |
| 🟠 | Write tests before risky behavior becomes broad for observability. | 15-crash-anr-and-observability.md |
| 🟢 | Automate mechanical checks in CI for observability. | 15-crash-anr-and-observability.md |
| 🔴 | Document judgement calls in ADRs for observability. | 15-crash-anr-and-observability.md |

### accessibility

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🟠 | Avoid hidden global mutable state for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🟢 | Measure the risky path in release builds for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🟠 | Handle process death and configuration changes for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🟢 | Use single source of truth and UDF where state changes for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🔴 | Validate security and privacy before launch for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🟠 | Write tests before risky behavior becomes broad for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🟢 | Automate mechanical checks in CI for accessibility. | 05-compose-ui-performance-and-adaptive.md |
| 🔴 | Document judgement calls in ADRs for accessibility. | 05-compose-ui-performance-and-adaptive.md |

### localisation

| Rule | Checklist item | Explained in |
|---|---|---|
| 🔴 | Make public contracts explicit and documented for localisation. | 06-app-components-manifest-resources.md |
| 🟠 | Avoid hidden global mutable state for localisation. | 06-app-components-manifest-resources.md |
| 🟢 | Measure the risky path in release builds for localisation. | 06-app-components-manifest-resources.md |
| 🔴 | Inject time, dispatchers, IDs, and context-sensitive dependencies for localisation. | 06-app-components-manifest-resources.md |
| 🟠 | Handle process death and configuration changes for localisation. | 06-app-components-manifest-resources.md |
| 🟢 | Use single source of truth and UDF where state changes for localisation. | 06-app-components-manifest-resources.md |
| 🔴 | Validate security and privacy before launch for localisation. | 06-app-components-manifest-resources.md |
| 🟠 | Write tests before risky behavior becomes broad for localisation. | 06-app-components-manifest-resources.md |
| 🟢 | Automate mechanical checks in CI for localisation. | 06-app-components-manifest-resources.md |
| 🔴 | Document judgement calls in ADRs for localisation. | 06-app-components-manifest-resources.md |

---

## Designing an app from scratch

**In one line:** design constraints, data contract, architecture, observability, and release path before painting screens.

```mermaid
flowchart TD
    A[Product framing] --> B[Non-functional requirements first]
    B --> C[Domain model and backend contract]
    C --> D[Architecture and module topology]
    D --> E[Tech-stack decision record]
    E --> F[Walking skeleton vertical slice]
    F --> G[Instrumentation from day one]
    G --> H[Release plan and staged rollout]
    H --> I[Operate, learn, iterate]
```

| Step | Decision | Observable gate |
|---|---|---|
| Product framing | Users, jobs-to-be-done, success metrics, constraints | Product brief. |
| NFR first | minSdk, offline, startup, size, privacy, a11y, form factors, l10n | Budgets and test matrix. |
| Domain/backend contract | IDs, pagination, errors, versioning, auth, caching | Contract tests. |
| Architecture | Chapter 09 guidance, module graph, navigation graph | ADR + dependency graph. |
| Tech stack | Table of choices and reasons | Decision record. |
| Walking skeleton | One vertical slice UI → VM → repo → network → DB | End-to-end test. |
| Instrumentation | Crash, analytics taxonomy, performance, flags | Dashboards. |
| Release | Tracks, staged rollout, kill switches, rollback | Runbook. |

### Tech-stack decision record

| Choice | Default | Reason | When different |
|---|---|---|---|
| UI | Compose + Material 3 | State-driven modern UI | Legacy SDK/View embedding. |
| Architecture | UDF + VM + repositories | Official guidance | Tiny prototype. |
| DI | Hilt | Android standard | KMP/manual/Koin need. |
| Persistence | Room + DataStore | Relational + prefs/proto | Pure cache/KMP. |
| Network | OkHttp + Retrofit/Ktor | Mature/observable | KMP may prefer Ktor. |
| Background | WorkManager | Deferrable guaranteed work | Foreground service for active user-visible work. |
| Testing | JUnit/Compose/Macrobenchmark/screenshots | Layered confidence | Rendering/game custom harness. |
| Build | Convention plugins + version catalog | Consistency | Small sample. |

---

## Designing a feature

**In one line:** a feature design doc turns ambiguity into reviewable decisions before code hardens them.

```mermaid
flowchart LR
    Problem --> Goals --> Constraints --> Proposal --> Alternatives --> Risks --> Review --> Slice[Shippable increments behind flags] --> Verify[Tests + telemetry + rollout]
```

````markdown
# Feature design: <feature name>

## Problem
<What user/business/technical problem are we solving? Include evidence.>

## Goals
- <Measurable goal 1>

## Non-goals
- <Out of scope>

## Constraints
- Users/devices:
- Offline/latency:
- Privacy/security/compliance:
- Accessibility/localisation:
- Release deadline/dependencies:

## Proposed design
### User experience
<Flow, states, errors, empty/loading, permissions, offline.>
### Architecture
<Modules, screens, ViewModels/state holders, repositories/use cases.>
### Data model
```kotlin
// Domain model sketch
```
### API changes
```http
GET /v1/example?cursor=<cursor>
```
### Migration/rollout
<Flags, staged rollout, kill switch, compatibility.>
### Telemetry
<Events, traces, redaction.>
### Testing strategy
<Unit, UI, screenshot/a11y, integration, performance, R8.>

## Alternatives considered
| Alternative | Why rejected |
|---|---|
| <A> | <Reason> |

## Risks / open questions / timeline
| Item | Owner | Date | Exit criteria |
|---|---|---|---|
| <item> | <owner> | <date> | <criteria> |
````

| Review etiquette do | Avoid |
|---|---|
| Review problem before solution | Bikeshedding names first. |
| Ask for alternatives | Treating proposal as inevitable. |
| Separate blockers from preferences | Vague dislike. |
| Record decisions in ADRs | Relitigating. |
| Invite backend/QA/a11y/security/release/support | Android-only review for cross-functional risk. |

| Increment | Behind flag | Validation |
|---|---|---|
| API contract + fake UI | Yes | Contract tests. |
| Read-only vertical slice | Yes | UI + integration. |
| Write path | Yes | Idempotency/retry tests. |
| Offline/error states | Yes | Airplane/process death. |
| Rollout | Remote flag | Telemetry + staged rollout. |

---

## Designing a library/SDK

**In one line:** audience and contract first; implementation second; publication and support model always. See [24 · Library & API Design, AAR & Maven Publishing](24-library-design-and-publishing.md).

```mermaid
stateDiagram-v2
    [*] --> Sample
    Sample --> APIReview
    APIReview --> Alpha
    Alpha --> Beta
    Beta --> Stable
    Stable --> Deprecated
    Deprecated --> Removed
```

| Stage | Gate |
|---|---|
| Audience | Kotlin, Java, internal, public, partner? |
| Contract | Binary/source/behavior documented. |
| Sample | README has 5-line usage. |
| API review | `.api` diff, KDoc, Java, R8, resources. |
| Alpha | Opt-in, changelog, feedback. |
| Beta | No casual renames. |
| Stable | Support and deprecation policy. |
| Deprecation | ReplaceWith + migration guide. |

---

## Architecture Decision Records (ADRs)

**In one line:** an ADR preserves why a decision was made, so future engineers can change it consciously.

```markdown
# ADR-0001: <Decision title>

## Status
Proposed | Accepted | Superseded | Deprecated
## Context
<Forces, constraints, incidents, product goals.>
## Decision
<Decision in one or two paragraphs.>
## Consequences
### Positive
- <Benefit>
### Negative
- <Cost>
### Neutral/operational
- <Tooling/process/doc impact>
## Alternatives considered
| Alternative | Pros | Cons | Why not chosen |
|---|---|---|---|
| <A> | <Pros> | <Cons> | <Reason> |
## Review date
<date>
```

```markdown
# ADR-0042: Adopt Nav3 for new Compose features

## Status
Accepted
## Context
The app is Compose-first and new features need typed navigation keys, process-death state handling, and clearer feature API/implementation boundaries.
## Decision
New Compose features expose typed navigation keys from `:feature:<name>:api` and implement screens in `:feature:<name>:impl` using Navigation 3. The app module owns the top-level graph.
## Consequences
Positive: stronger boundaries and typed contracts. Negative: mixed Nav2/Nav3 migration period.
## Alternatives considered
Stay on Nav2: stable but legacy for new baseline. Custom router: maximum control but high maintenance.
```

---

## Code review

**In one line:** humans review design, risk, and user impact; automation reviews formatting, lint, API diffs, and mechanical checks.

| Area | Question |
|---|---|
| Lifecycle | Does state survive rotation/process death? |
| Leaks | Any Activity/View context retained? |
| Main thread | Disk/network/crypto/JSON on main? |
| Permissions | Denial and rationale path tested? |
| Insets | Edge-to-edge/IME handled? |
| Predictive back | Modern APIs used? |
| Accessibility | Labels, roles, touch targets, contrast, focus? |
| Localisation | No hardcoded/concatenated strings? |
| R8 | Release-minified path works? |
| Tests | Risky path covered? |
| Security | Inputs validated and no PII logs? |
| Observability | Events/traces redacted? |
| Build | Version catalog/convention? |
| Performance | Budgets preserved? |

```markdown
## Android PR checklist
- [ ] Linked design doc/ADR or explained small reversible change.
- [ ] Tested configuration change and process death where relevant.
- [ ] Checked main-thread work with StrictMode/traces where risky.
- [ ] Checked accessibility labels, roles, touch targets, contrast, focus.
- [ ] Checked localisation: strings, plurals, RTL, pseudolocale/long text.
- [ ] Added/updated tests for riskiest behavior.
- [ ] Ran smallest relevant validation and pasted results.
- [ ] Considered R8/consumer rules if reflection/serialization/JNI changed.
- [ ] Updated docs/release notes/migration notes if behavior changed.
- [ ] Added telemetry/redaction and rollout/kill-switch plan for risky changes.
```

---

## Team conventions

**In one line:** conventions are an API for contributors; write them down and enforce mechanically.

| File | Practice to copy |
|---|---|
| `D:\Repos\nowinandroid\AGENTS.md` | Project summary, architecture, modules, commands, tests, CI. |
| `D:\Repos\Android\.github\copilot-instructions.md` | Workflow rules and documentation precedence. |
| `D:\Repos\backpack-android\.github\copilot-instructions.md` | Accessibility, API, tokens, tests, docs, demo app. |
| `D:\Repos\nowinandroid\build-logic\convention\` | Convention plugins for SDK/lint/devices/features. |
| `D:\Repos\nowinandroid\gradle\libs.versions.toml` | Central version/plugin catalog. |

- [ ] **Module/package naming:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Resource prefixes:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Version catalog discipline:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Branch/trunk strategy:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Conventional commits:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **PR templates:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **CODEOWNERS:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Feature flag lifecycle:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Tech-debt register:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Onboarding docs:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **AGENTS/copilot-instructions file:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Dependency update cadence:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Release roles:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Security review triggers:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Accessibility DOD:** documented, owned, and enforced by tooling or CODEOWNERS.
- [ ] **Localisation DOD:** documented, owned, and enforced by tooling or CODEOWNERS.

---

## Quality gates and release process

**In one line:** pre-merge gates protect main; pre-release gates protect users; post-release gates protect trust.

| Gate | Pre-merge | Pre-release |
|---|---|---|
| Format/static | Always | Re-run. |
| Unit tests | Changed modules | Full suite. |
| Instrumented | Risk-based | Critical journeys. |
| Screenshots | Changed UI | Full visual contract. |
| API check | Every library PR | Release baseline. |
| Security/privacy | Triggered | Checklist. |
| Performance | Risk-based | Startup/frame/size baseline. |
| Play pre-launch | Usually no | Yes. |

| Google Core App Quality pillar | Actionable gate |
|---|---|
| Value | Core journeys work, offline/error states clear. |
| Delight | Fast startup, smooth UI, adaptive layouts. |
| Premium devices | Large screens/foldables/high refresh/hardware. |
| Safety | Permissions minimal, data transparent, crashes/ANRs below thresholds. |

| Stage | Percentage | Observation | Halt criteria |
|---|---|---|---|
| Internal | team | 1-2 days | Any blocker/data loss. |
| Closed | testers | 2-3 days | Crash/ANR/support blocker. |
| Canary | 1% | 24h | Crash-free/vitals/KPI regression. |
| Ramp | 5→25→50% | 24h each | Threshold breach. |
| Full | 100% | ongoing | Hotfix if severe. |

**Android Vitals halt thresholds (Play Console "bad behaviour" limits):** crash rate >1.09% of daily sessions, ANR rate >0.47% of daily sessions. Also watch startup-time regressions and excessive wake-locks. Halt criteria must be agreed in writing before rollout begins — not decided reactively. Hotfix process: revert flag or halt rollout first, then fix, then re-stage from Canary.

```mermaid
flowchart LR
    Merge-->Nightly-->Internal-->Prelaunch-->Canary[1%]-->Ramp[5/25/50]-->Full[100]
    Canary-->Halt[Halt + hotfix]
    Ramp-->Halt
    Full-->Monitor
```

---

## Accessibility and localisation as process

**In one line:** accessibility and localisation fail when treated as end-of-sprint tasks.

| Process point | Accessibility | Localisation |
|---|---|---|
| Framing | Assistive-tech users and success paths | Supported locales/legal copy. |
| Design | Contrast (≥4.5:1 text, ≥3:1 UI), 48 dp touch targets, focus order, semantics | Expansion, plurals, RTL. |
| Implementation | Semantics/View labels/Switch Access | Resources/format APIs/no concatenation. |
| Testing | TalkBack, Switch Access, font scale 200%, automated checks | Pseudolocale `en-XA` (stretched LTR), `ar-XB` (RTL), long text, RTL layouts. |
| Release | A11y bugs triaged as quality bugs | Translation complete. |

---

## Common organisational anti-patterns

**In one line:** process debt becomes technical debt, then product risk.

| Anti-pattern | Symptom | Countermeasure |
|---|---|---|
| We will fix performance later | Budgets missing | Set budgets in design doc. |
| No dependency graph owner | Random transitives/cycles | CODEOWNERS + convention owner. |
| Snowflake build config | Modules differ | Convention plugins. |
| Tests after deadline | Untestable design | Test strategy in design. |
| Flaky tests tolerated | CI loses trust | Owner + deadline. |
| Flags never cleaned | Permanent complexity | Expiry + cleanup. |
| Monolith `:app` | Slow/unclear ownership | Feature/core modules. |
| Architecture astronautics | Too many abstractions | Walking skeleton. |
| Design system as screenshots | No governance | Standards + lint + snapshots. |
| Release hero culture | One person can ship | Runbooks + rehearsals. |

---

## A 30/60/90 self-improvement plan

**In one line:** improve by building one observable habit per month: measure, design, then lead.
- Day 1: Inspect one feature through a chapter lens and record one evidence-backed improvement.
- Day 2: Inspect one feature through a chapter lens and record one evidence-backed improvement.
- Day 3: Inspect one feature through a chapter lens and record one evidence-backed improvement.
- Day 31: Convert one repeated review comment into a checklist, lint rule, convention plugin, ADR, dashboard, or CI gate.
- Day 32: Convert one repeated review comment into a checklist, lint rule, convention plugin, ADR, dashboard, or CI gate.
- Day 33: Convert one repeated review comment into a checklist, lint rule, convention plugin, ADR, dashboard, or CI gate.
- Day 61: Lead one cross-functional improvement: design review, release retro, accessibility pass, API review, dependency cleanup, or performance budget.
- Day 62: Lead one cross-functional improvement: design review, release retro, accessibility pass, API review, dependency cleanup, or performance budget.
- Day 63: Lead one cross-functional improvement: design review, release retro, accessibility pass, API review, dependency cleanup, or performance budget.

| Source | Why durable |
|---|---|
| Android Developers Blog | Platform/library source. |
| AndroidX release notes | Compatibility and channel signal. |
| Jake Wharton | Kotlin/Gradle/API design. |
| Chris Banes | Compose/UI/performance. |
| Zach Klippenstein | Compose/runtime/state. |
| Romain Guy | Rendering/performance. |
| Ian Lake | Lifecycle/Navigation. |
| Manuel Vivo | Architecture/coroutines. |
| ProAndroidDev | Practitioner articles; verify. |
| Now in Android series | Google sample evolution. |
| Android Weekly | Ecosystem signal. |
| Kotlin Weekly | Language/library evolution. |

---

## Copy-pasteable process templates

```markdown
# Feature kickoff: <name>
- User/job:
- Success metric:
- Non-functional constraints:
- API/data contract owner:
- Architecture/module impact:
- Telemetry/privacy:
- Accessibility/localisation:
- Rollout flag/kill switch:
- Tests required:
- Open risks:
```

```markdown
# Release readiness: <version>
## Build identity
- Version name/code:
- Git SHA/tag:
- Release branch:
## Gates
- [ ] Unit tests passed
- [ ] Instrumented tests passed
- [ ] Lint/static analysis passed
- [ ] API check passed
- [ ] Screenshot tests passed
- [ ] Macrobenchmark/startup reviewed
- [ ] R8/minified smoke passed
- [ ] Play pre-launch report reviewed
- [ ] Privacy/security review completed if needed
## Rollout
- Initial percentage:
- Halt criteria:
- Owner on call:
- Kill switches verified:
- Hotfix process ready:
## Monitoring
- Crash dashboard:
- ANR dashboard:
- Vitals:
- KPI dashboard:
- Support channel:
```

### Domain definition-of-done matrix

| Domain | DOD item | Required evidence |
|---|---|---|
| Architecture | No business logic in UI layer | Unit test covering ViewModel/use-case boundary; no Activity/Fragment dependency in domain module. |
| Coroutines | No GlobalScope usage | `apiCheck`/grep; code review. |
| Performance | Startup budget preserved | Macrobenchmark trace; baseline profile included. |
| Security | No PII in logs | Security/privacy checklist signed off; log search in staging. |
| Accessibility | All interactive elements labelled | TalkBack manual pass; automated `AccessibilityChecks` run in CI. |
| Localisation | All user-visible strings extracted | No hardcoded strings in diff; pseudolocale build passes layout review. |
| Testing | Risky path has a test | Test in PR covering new/changed behaviour. |
| Release | Staged rollout gate | Rollout plan, halt criteria, on-call, and kill-switch documented before merge. |

### Staff-engineer review prompts
- **Prompt 001 (coroutines):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 002 (Compose):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 003 (architecture):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 004 (DI):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 005 (data):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 006 (networking):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 007 (background work):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 008 (performance):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 009 (memory):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 010 (security):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 011 (auth):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 012 (testing):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 013 (build):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 014 (release):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 015 (observability):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 016 (accessibility):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 017 (localisation):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
- **Prompt 018 (Kotlin):** What assumption would fail on a low-end device, after process death, under poor network, with TalkBack, in RTL, in a minified release build, or during staged rollout?
---

## 🏗️ Precise definitions and process internals

**In one line:** engineering process is a control system: define contracts, add feedback loops, and make failures observable before they reach users.

### Precise definitions teams often use loosely

| Term | Precise definition | Informal gloss | Common misuse |
|---|---|---|---|
| **Cold stream** | A producer that starts work separately for each collector/subscriber. In Kotlin `Flow`, code inside `flow {}` typically runs per collection. | "Nothing happens until collected." | Calling any `Flow` cold even after `shareIn`/`stateIn`. |
| **Hot stream** | A producer that exists independently of any one collector and may emit even while nobody is collecting. `StateFlow` and `SharedFlow` are hot. | "It is already running/stateful." | Assuming hot streams replay everything; replay is configured separately. |
| **Structured concurrency** | Child work is owned by a parent scope; lifetime, cancellation, and failure propagation are bounded by that scope. | "No orphan coroutines." | Launching in `GlobalScope` and calling it structured because it uses coroutines. |
| **Backpressure** | A system's defined response when producers generate work faster than consumers can process it: suspend, buffer, drop, conflate, or fail. | "What happens when downstream is slower." | Saying UI click debouncing is the same as full stream backpressure. |
| **Idempotence** | Retrying the same effective operation yields the same externally visible state or an equivalent result by contract. | "Safe retry." | Calling duplicate network POSTs idempotent without idempotency keys. |
| **Thread-safe** | Correct under concurrent access according to stated invariants and memory visibility. | "Concurrent access is OK." | Confusing with atomic or reentrant. |
| **Reentrant** | Safe to enter again before a previous invocation completes, often through callbacks. | "Can be called while already running." | Assuming thread-safe locks imply reentrant API semantics. |
| **Atomic** | Observers cannot see intermediate state; the operation appears indivisible. | "All-or-nothing step." | Treating a series of synchronized calls as one atomic transaction. |
| **Stable (Compose)** | The Compose compiler/runtime can assume reads are predictable: same inputs produce same observable results and changes are notified. | "Recomposition can skip safely." | Equating stable with immutable. |
| **Immutable** | State cannot change after construction through any visible or hidden mutable reference. | "Cannot change." | Marking a class immutable while it holds a mutable list. |
| **Memory leak** | Objects remain reachable longer than intended due to an unintended reference path. | "GC cannot collect it." | Calling every high allocation rate a leak. |
| **Retention** | Object is intentionally or accidentally kept alive for some period. | "It is still referenced." | Treating all retention as a leak. |
| **Churn** | High allocation/free rate causing GC pressure without necessarily retaining objects. | "Too many short-lived objects." | Diagnosing churn with leak tools only. |
| **ANR** | Android reports Application Not Responding when the main thread or broadcast/service execution misses platform time limits. | "The OS declared us unresponsive." | Calling any slow frame an ANR. |
| **Jank** | Missed frame deadlines causing uneven visual motion. | "Dropped/late frames." | Calling a five-second main-thread stall merely jank. |
| **Frozen frame** | A frame taking very long, commonly hundreds of milliseconds, visible as a freeze. | "A big visual stall." | Confusing with process-wide ANR. |
| **AOT/JIT/interpreted** | AOT compiles ahead of execution, JIT compiles hot code at runtime, interpreted executes bytecode without native compilation. | "When code becomes machine code." | Assuming release Android code is purely AOT or purely interpreted. |
| **Blocking vs suspending** | Blocking occupies a thread while waiting; suspending parks a coroutine continuation and frees the thread. | "Thread wait vs coroutine wait." | Calling any asynchronous API non-blocking when it blocks an internal thread pool. |

### How a design doc works internally as a feedback loop

1. A problem statement narrows the observable failure or opportunity, preventing solution-first architecture.
2. Goals/non-goals define a boundary, which reviewers can compare against proposed modules and APIs.
3. Constraints encode the five Android forces: process death, frame deadlines, memory, sandbox, fragmentation.
4. The proposed design names owned components: screen/state holder, repository, data source, worker, navigation key, feature flag, and telemetry event.
5. Alternatives make the decision falsifiable: reviewers can see what was rejected and why.
6. Risks become work items with owners and dates, not vague concerns.
7. Rollout and telemetry close the loop: production data confirms or rejects the design assumptions.

This is effectively a control loop. The design doc is the model, CI/review are pre-merge sensors, staged rollout is the actuator, and crash/vitals/support dashboards are production sensors. A team without these feedback paths relies on memory and heroics.

### Walking skeleton: concrete end-to-end path

When you build the first vertical slice, the goal is not feature completeness; it is validating the seams. A button in Compose emits an event to a ViewModel/state holder. The ViewModel calls a use case or repository through an interface. The repository calls a fake or real network data source, writes normalized data to Room/DataStore, and exposes state as `Flow`/`StateFlow`. The UI collects lifecycle-aware state, renders loading/success/error, and telemetry records the journey. CI runs unit tests for transformations, integration tests for persistence/network boundaries, UI tests for state rendering, and release/minified smoke if R8 is involved.

### Release pipeline internals

A healthy release pipeline is a set of gates with different failure scopes. Pre-merge checks optimize for fast feedback and protecting `main`. Pre-release checks optimize for confidence across variants, devices, minification, Play policy, pre-launch reports, screenshots, and performance baselines. Staged rollout changes only the exposure percentage while dashboards watch crash-free sessions, ANRs, vitals, startup, and product KPIs. Halt criteria must be numeric or operationally explicit; otherwise the rollout decision becomes politics.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Technical design doc | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) 🟡 | The template fixes required sections while each feature fills in concrete details. | Template = doc outline, hook implementations = feature-specific goals/design/tests; reviewers depend on the template contract. |
| ADR | [Memento](../android-design-patterns/05-behavioral-patterns.md#memento) 🟡 | It captures decision context at a point in time so future teams can restore rationale. | Memento = ADR file, Originator = team decision state, Caretaker = repository/history. |
| Feature flag rollout | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Runtime config selects old/new behavior without changing callers. | Context = feature entry point, Strategy = enabled/disabled implementation, Owner = flag service/config. |
| Kill switch | [Command](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | A remote operational instruction triggers a bounded mitigation action. | Command = disable capability, Receiver = app/server feature, Invoker = remote config/ops console. |
| Repository in app architecture | [Facade](../android-design-patterns/04-structural-patterns.md#facade) 🟡 | It exposes a simpler data API over network, database, cache, and sync internals. | Facade = repository, Subsystems = DAO/network/DataStore/worker, Client = ViewModel/use case. |
| UDF state rendering | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | UI observes state changes from a stream, but lifecycle-aware collection and coroutine cancellation make it richer than classic GoF Observer. | Subject = `StateFlow`/state holder, Observer = composable collector, Notification = emitted state. |
| Convention Gradle plugins | [Facade](../android-design-patterns/04-structural-patterns.md#facade) + [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) 🟡 | A plugin hides repeated Gradle wiring and applies a standard build template to modules. | Facade = plugin ID, Subsystems = AGP/Kotlin/lint/test options, Concrete module = plugin consumer. |
| CODEOWNERS review routing | [Chain of Responsibility](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | Review responsibility is routed through matching ownership rules; several owners may be required. | Handler = matching owner rule, Request = changed file, Coordinator = repository host. |
| PR checklist | [Checklist is not a GoF pattern](../android-design-patterns/02-solid-principles.md) 🔴 | It is a process artifact, not an object collaboration pattern, though it supports Single Responsibility and Open/Closed process design. | Participants are humans/tools, not runtime objects. |
| `AGENTS.md` / `copilot-instructions.md` | [Interpreter](../android-design-patterns/05-behavioral-patterns.md#interpreter) 🟡 | The file encodes project rules that tools/agents interpret into behavior. | Grammar/rules = instructions, Interpreter = agent/tool, Context = repository task. |

```mermaid
flowchart LR
    Doc[Design doc template] --> Review[Design review]
    Review --> ADR[ADR memento]
    ADR --> Conventions[Team conventions]
    Conventions --> CI[Automated gates]
    CI --> Rollout[Strategy: staged rollout]
    Rollout --> Observability[Observer-like dashboards]
    Observability --> ADR
```

The wiring direction matters: conventions and ADRs live in the repository, CI consumes them, rollout systems act on release decisions, and observability feeds new decisions back into docs. The process is deliberately cyclic because Android production behavior is only partially knowable before release.

---

## 🎤 Senior-level questions

**Q:** Why should non-functional requirements be defined before UI design?  
**A:** Android architecture is constrained by process death, frame deadlines, memory pressure, security, and fragmentation. Offline behavior, startup budget, supported form factors, privacy, and accessibility determine data ownership, module boundaries, caching, telemetry, and test strategy. If you design screens first, you often discover too late that the API contract cannot support pagination, retry, or offline state. The mechanism is architectural coupling: UI states become promises that backend, storage, and release systems must satisfy. The caveat is that prototypes can be visual first, but production design needs constraints before commitment.

**Q:** Why is a walking skeleton better than building all screens first?  
**A:** A walking skeleton validates the seams: UI event, ViewModel/state holder, repository, network, database, telemetry, tests, and release build. It reveals bad assumptions about dependency direction, serialization, migrations, threading, and R8 while the feature is still cheap to change. Building all screens first optimizes visible progress but defers integration risk. The trade-off is that the first slice feels slower because it builds infrastructure. The caveat is to keep the skeleton thin; it is not permission to over-engineer a framework.

**Q:** A feature works in QA but fails after process death in production. Diagnose the design gap.  
**A:** The likely gap is state ownership. The UI or ViewModel may hold transient state that should have been persisted in SavedStateHandle, DataStore, Room, or server state. Android may kill the process after backgrounding, then recreate the Activity with only saved instance state and persistent storage available. Reproduce with "Don't keep activities," process-kill tests, or `adb shell am kill`, then audit what state is reconstructible. The caveat is that not every transient UI detail deserves persistence; persist only state required for correctness or user trust.

**Q:** Why is UDF described as Observer-like but not merely GoF Observer?  
**A:** In UDF, UI observes state streams and sends events upward, which resembles Subject/Observer. But Android implementations add lifecycle-aware collection, coroutine cancellation, replay/state semantics, and often immutable state reduction. `StateFlow` is hot and always has a current value; a cold `Flow` starts work per collector. The trade-off is predictability and testability at the cost of boilerplate and careful state modelling. The caveat is that blindly wrapping everything in streams can hide one-shot events and backpressure issues.

**Q:** A rollout at 25% shows ANRs rising but crash-free sessions stable. What do you do?  
**A:** Halt or pause the rollout if ANRs exceed the agreed threshold, even if crashes are stable. ANRs indicate responsiveness failures, often main-thread blocking, broadcast/service timeouts, lock contention, or binder stalls. Use Play Vitals, traces, logs, and release diffs to correlate the spike with code paths; inspect startup, WorkManager, database migrations, and network-on-main risks. A kill switch may mitigate the feature while a hotfix is prepared. The caveat is to compare against baseline and device segmentation because low-end devices may reveal regressions first.

**Q:** Why are ADRs useful even when the team remembers the decision today?  
**A:** Team memory is not durable across hiring, incidents, migrations, and reorganizations. An ADR captures context, alternatives, trade-offs, and review date at the time of decision. It prevents future engineers from interpreting the final code as if it were the only possible design. The mechanism is documentation as a memento stored with the repository. The caveat is ADRs must be short and maintained; stale ADRs should be superseded, not worshipped.

**Q:** A team has many flaky tests and developers ignore CI. Diagnose the organizational failure.  
**A:** CI has lost authority because it no longer provides a reliable signal. Flaky tests create learned helplessness: developers rerun instead of diagnosing, and real failures hide in noise. The fix is process ownership: quarantine with an owner and deadline, track flake rate, remove or rewrite tests that cannot be stabilized, and keep main protected by trustworthy gates. The trade-off is short-term velocity loss to restore long-term delivery confidence. The caveat is not to delete coverage blindly; preserve the behavior at a more reliable layer when possible.

**Q:** Why should accessibility and localisation be definition-of-done criteria rather than QA tasks?  
**A:** They affect design, data models, copy, layout, semantics, and testing from the start. TalkBack labels, focus order, touch targets, plural rules, text expansion, RTL, and pseudolocale behavior cannot be bolted on cheaply after UI is complete. The mechanism is that layouts and state machines encode assumptions about text length, direction, and interaction modality. The trade-off is earlier design effort for fewer late rewrites and better quality. The caveat is to scope supported locales and assistive-tech testing realistically, then make that scope explicit.

**Q:** A feature flag fixed an incident, but six months later the codebase is full of stale branches. What went wrong?  
**A:** The flag lifecycle lacked ownership and expiry. Feature flags are runtime Strategy selection, but each branch doubles testing and reasoning paths while it remains. After rollout or experiment failure, the team must remove the old path, delete config, update tests, and close telemetry. The mechanism is technical debt from permanent conditional behavior. The caveat is that true operational kill switches may remain, but they should be few, documented, and exercised.

**Q:** Why centralize Gradle conventions instead of letting every module configure itself?  
**A:** Android builds have many cross-cutting constraints: SDK levels, lint, Java/Kotlin options, desugaring, resource prefixes, test devices, Compose setup, and dependency scopes. Convention plugins act as a facade/template over AGP and Kotlin Gradle Plugin APIs, reducing drift and making upgrades tractable. Now in Android's `build-logic\convention` is a concrete example of encoding module policy as code. The trade-off is learning Gradle plugin code and keeping build logic tested. The caveat is not to hide legitimate module differences; expose explicit extension points.

---

## ✅ Best practices checklist

- [ ] 🔴 Define product goals, users, success metrics, and constraints before architecture.
- [ ] 🔴 Write non-functional requirements first: minSdk, offline, startup, size, privacy, accessibility, form factors, localisation.
- [ ] 🔴 Design backend/data contracts before UI.
- [ ] 🟢 Build a walking skeleton vertical slice before broad UI implementation.
- [ ] 🟢 Install crash/ANR reporting, analytics taxonomy, performance baselines, and feature flags from day one.
- [ ] 🔴 Require a technical design doc for risky or cross-team features.
- [ ] 🟢 Use ADRs for durable architecture/build/security/data/release decisions.
- [ ] 🟢 Split work into shippable increments behind flags with kill switches.
- [ ] 🔴 Make accessibility and localisation part of definition-of-done.
- [ ] 🟢 Centralize build conventions in convention plugins and dependency versions in `libs.versions.toml`.
- [ ] 🟢 Maintain PR templates, CODEOWNERS, and an `AGENTS.md`/`copilot-instructions.md`-style convention file.
- [ ] 🔴 Automate mechanical checks: format, lint, tests, API checks, screenshot tests, dependency checks.
- [ ] 🟢 Keep human review focused on design, lifecycle, leaks, threading, process death, security, accessibility, and release risk.
- [ ] 🔴 Treat flaky tests as production debt with owner and deadline.
- [ ] 🔴 Use staged rollouts with explicit halt criteria and monitored vitals.
- [ ] 🟢 Rehearse hotfix and rollback paths before you need them.
- [ ] 🔴 Clean up feature flags after rollout or failed experiments.
- [ ] 🟠 Modularize for ownership, dependency direction, testability, and build time — not aesthetics.
- [ ] 🔴 Keep a tech-debt register and pay down debt deliberately.
- [ ] 🟢 Use durable sources: official Android docs, AndroidX release notes, Kotlin docs, and high-signal practitioners.

**Next:** [26 · Cheatsheet & Interview Bank →](26-cheatsheet-and-interview.md)

