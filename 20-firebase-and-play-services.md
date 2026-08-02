# 20 · Firebase & Google Play Services

> Firebase and Google Play services are Android's pragmatic answer to fragmentation: ship powerful capabilities outside OS releases, then make app engineers pay attention to availability, consent, cost, and vendor boundaries.

**In this chapter:** [Google Play services](#what-google-play-services-actually-is) · [Firebase setup](#firebase-setup-bom-google-services-plugin-json-initialization) · [Analytics](#firebase-analytics--ga4-events-limits-debugview-typed-abstraction) · [Crashlytics](#crashlytics-jvmndk-crashes-mapping-symbols-non-fatals) · [Performance Monitoring](#firebase-performance-monitoring-field-traces-plugin-cost-sampling) · [Remote Config](#remote-config-fetch-activate-real-time-flags-ab-testing) · [FCM](#firebase-cloud-messaging-architecture-tokens-message-types-doze) · [Firestore / RTDB / Storage](#firestore-realtime-database-cloud-storage-rules-app-check) · [Billing](#play-billing-library-products-purchases-acknowledgement-server-truth) · [Costs](#costs-and-risks-of-building-on-googles-stack)

| Honesty tag | Use in this chapter |
|---|---|
| ✅ Canonical | Official Firebase/Play behavior. |
| 🟢 Do this | BoM, typed abstractions, WorkManager handoff, server-side verification. |
| 🟠 Depends | GMS requirement, ML packaging, Firebase data product choice, integrity enforcement. |
| 🔴 Anti-pattern | Client-only security, cold-start config blocking, notification-callback assumptions. |
| 🔵 Historical | SafetyNet migration, Firebase ML history, monolithic Play services habits. |

| Five force | Firebase / Play example |
|---|---|
| Memory pressure | modular artifacts, method count, startup providers, ML model packaging |
| Frame deadline | cold-start init, non-blocking Remote Config, Performance Monitoring |
| Process lifecycle | FCM callbacks, WorkManager, Crashlytics after restart, Billing resume recovery |
| Security sandbox | Auth tokens, rules, App Check, Play Integrity, purchase verification |
| Fragmentation | GMSCore outside OS releases, non-GMS devices, Play tracks, Firebase BoM |---

## What Google Play services actually is

**In one line:** Google Play services is a privileged, separately updated APK providing platform-like APIs outside the OS release cycle.

### The problem it solves

What Google Play services actually is exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | com.google.android.gms is a privileged separately-updated APK on certified devices. |
| Mechanic | Client libraries talk to GMSCore services, often by Binder. |
| Mechanic | It is Googles answer to fragmentation. |
| Mechanic | GoogleApiAvailability checks missing/outdated/disabled states. |
| Mechanic | Non-GMS devices include AOSP/de-Googled, Huawei HMS, and many China-market devices. |
| Mechanic | play-services-* artifacts are modular; depend only on needed APIs. |
| Mechanic | SDKs add methods, resources, manifest components, and startup cost. |
| Mechanic | Design graceful degradation for GMS-free devices. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Do not block core app launch unless GMS is truly required.
- ⚠️ Outdated Play services may offer resolution UI.
- ⚠️ GMS behavior is not pure AOSP.
- ⚠️ Monolithic dependencies bloat apps.
- ⚠️ Market coverage is a product decision.

### 🧠 Misconceptions

- 🧠 Play services is not the OS.
- 🧠 Firebase does not erase non-GMS reality.
- 🧠 Capability checks beat assumptions.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://developers.google.com/android/guides/overview>
- <https://developers.google.com/android/guides/setup>
- <https://developers.google.com/android/reference/com/google/android/gms/common/GoogleApiAvailability>

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Firebase setup: BoM, google-services plugin, json, initialization

**In one line:** Use the Firebase BoM, know that the plugin generates resources, and treat FirebaseInitProvider as startup work.

### The problem it solves

Firebase setup: BoM, google-services plugin, json, initialization exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Firebase BoM aligns compatible SDK versions. |
| Mechanic | The BoM does not add libraries; each dependency is still declared. |
| Mechanic | google-services plugin parses google-services.json. |
| Mechanic | The plugin generates resources such as project IDs and API keys. |
| Mechanic | google-services.json is project config, not a secret authorization boundary. |
| Mechanic | FirebaseInitProvider can auto-initialize before Application.onCreate. |
| Mechanic | Manual FirebaseApp.initializeApp supports consent-gated startup. |
| Mechanic | Multiple FirebaseApp instances support multiple projects. |

```mermaid
flowchart LR
Gradle[Gradle build]-->Plugin[google-services plugin]
Plugin-->Json[google-services.json]
Json-->Res[generated resources]
Res-->Apk[APK/AAB]
Apk-->Provider[FirebaseInitProvider before Application]
Provider-->App[FirebaseApp initialized]
App-->SDK[Product SDKs]
```
### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Provider startup can hurt cold start.
- ⚠️ Debug/release should use distinct config strategy.
- ⚠️ KTX artifact history changed; follow current migration docs.
- ⚠️ API keys still need rules/App Check/quotas.
- ⚠️ Do not pin individual Firebase versions casually.

### 🧠 Misconceptions

- 🧠 BoM is not a dependency bundle.
- 🧠 Auto init is convenience with cost.
- 🧠 Client config is not security.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/android/learn-more>
- <https://firebase.google.com/docs/android/setup>
- <https://developers.google.com/android/guides/google-services-plugin>

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Firebase Analytics / GA4: events, limits, DebugView, typed abstraction

**In one line:** Analytics is a governed event+parameter model; production apps should hide it behind typed event classes.

### The problem it solves

Firebase Analytics / GA4: events, limits, DebugView, typed abstraction exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Events have names and parameters. |
| Mechanic | Automatically collected events exist. |
| Mechanic | logEvent records custom events. |
| Mechanic | setUserProperty and setUserId attach user dimensions. |
| Mechanic | There are limits including 500 distinct event types and 25 user properties. |
| Mechanic | DebugView uses adb setprop debug.firebase.analytics.app. |
| Mechanic | BigQuery export is for serious analysis. |
| Mechanic | Consent mode and AD_ID permission matter. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Do not log PII without policy/consent.
- ⚠️ Dynamic event names destroy governance.
- ⚠️ Console aggregation is not raw truth.
- ⚠️ Taxonomy needs owners/review.
- ⚠️ Cross-link product observability to chapter 15.

### 🧠 Misconceptions

- 🧠 Analytics is not just logEvent.
- 🧠 User ID is not a device ID.
- 🧠 Business logic must not depend on analytics delivery.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/analytics>
- <https://firebase.google.com/docs/analytics/events>
- <https://firebase.google.com/docs/analytics/debugview>
- 15-crash-anr-and-observability.md

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Crashlytics: JVM/NDK crashes, mapping, symbols, non-fatals

**In one line:** Crashlytics is useful only when release mappings/symbols and custom context are automated and disciplined.

### The problem it solves

Crashlytics: JVM/NDK crashes, mapping, symbols, non-fatals exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | SDK captures uncaught JVM crashes. |
| Mechanic | NDK integration captures native crashes. |
| Mechanic | R8 mapping upload deobfuscates stacks. |
| Mechanic | Native symbol upload makes C/C++ readable. |
| Mechanic | mappingFileUploadEnabled controls mapping upload behavior. |
| Mechanic | uploadCrashlyticsSymbolFileRelease style tasks upload symbols. |
| Mechanic | Custom keys/logs add bounded context. |
| Mechanic | recordException is for meaningful non-fatals. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Do not log secrets.
- ⚠️ Missing mapping makes reports weak.
- ⚠️ Non-fatal spam hides real issues.
- ⚠️ Collection may need consent.
- ⚠️ Crashlytics and Play Vitals differ.

### 🧠 Misconceptions

- 🧠 Crashlytics does not fix crashes.
- 🧠 Keys are dimensions, not dump files.
- 🧠 Upload artifacts in CI.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/crashlytics/get-started?platform=android>
- <https://firebase.google.com/docs/crashlytics/ndk-reports>
- <https://firebase.google.com/docs/crashlytics/customize-crash-reports>

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Firebase Performance Monitoring: field traces, plugin cost, sampling

**In one line:** Performance Monitoring gives sampled field trends; Macrobenchmark and Perfetto still diagnose root cause.

### The problem it solves

Firebase Performance Monitoring: field traces, plugin cost, sampling exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Automatic traces cover app start/screens/network where supported. |
| Mechanic | Custom Trace records named spans and counters. |
| Mechanic | HttpMetric records manual network timing. |
| Mechanic | Build-time instrumentation plugin can add compile cost. |
| Mechanic | Many teams disable instrumentation for debug builds. |
| Mechanic | Sampling and aggregation apply. |
| Mechanic | Field data complements lab data. |
| Mechanic | Trace names must be bounded and non-PII. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Automatic traces may not match product flows.
- ⚠️ Sampling hides rare issues.
- ⚠️ Plugin overhead matters in CI.
- ⚠️ Perfetto is needed for root cause.
- ⚠️ Use release-like builds.

### 🧠 Misconceptions

- 🧠 Field telemetry is not a benchmark.
- 🧠 Dynamic trace names ruin aggregation.
- 🧠 Use chapter 14 for perf depth.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/perf-mon>
- <https://firebase.google.com/docs/perf-mon/custom-code-traces?platform=android>
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Remote Config: fetch, activate, real-time, flags, A/B Testing

**In one line:** Remote Config is a remotely managed parameter system for safe product flags, not security or cold-start blocking.

### The problem it solves

Remote Config: fetch, activate, real-time, flags, A/B Testing exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Defaults can live in XML/in-app code. |
| Mechanic | Fetch downloads templates subject to cache/minimumFetchInterval. |
| Mechanic | Activate makes fetched values visible. |
| Mechanic | minimumFetchInterval controls normal fetch frequency and throttling risk. |
| Mechanic | Real-time Remote Config keeps a foreground HTTP invalidation connection. |
| Mechanic | Real-time invalidation fetch bypasses cache/minimum interval. |
| Mechanic | Conditions, percentage rollouts, A/B Testing, and personalization exist. |
| Mechanic | Feature flags need owners and cleanup. |

```mermaid
flowchart LR
Defaults[XML/in-app defaults]-->Active[active config]
Server[Remote Config template]-->Fetch[fetch subject to cache/minimumFetchInterval]
Fetch-->Fetched[fetched inactive]
Fetched-->Activate[activate]
Activate-->Active
Server-->RT[real-time HTTP invalidation while foreground]
RT-->Fetch2[fetch bypasses minimum interval]
Fetch2-->Fetched
```
### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Never gate security on Remote Config.
- ⚠️ Do not block cold start on fetchAndActivate 🔴.
- ⚠️ First run may use stale/default config.
- ⚠️ Flag combinations need tests.
- ⚠️ Check status dashboard during incidents.

### 🧠 Misconceptions

- 🧠 Remote Config is not always instant.
- 🧠 Feature flags are not free.
- 🧠 Security belongs on server/rules.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/remote-config>
- <https://firebase.google.com/docs/remote-config/real-time>
- <https://status.firebase.google.com/>
- <https://firebase.google.com/docs/ab-testing>

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Firebase Cloud Messaging: architecture, tokens, message types, Doze

**In one line:** FCM is a battery-saving shared push channel; enqueue durable work and understand notification/data behavior.

### The problem it solves

Firebase Cloud Messaging: architecture, tokens, message types, Doze exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | App server sends to FCM token/topic/condition. |
| Mechanic | Play services holds one persistent connection for all apps on GMS devices. |
| Mechanic | Registration tokens rotate via onNewToken. |
| Mechanic | Tokens are not stable identifiers. |
| Mechanic | Notification messages in background are handled by the system. |
| Mechanic | onMessageReceived is not called for background notification-only messages. |
| Mechanic | Data messages provide app callback with limited execution window. |
| Mechanic | FCM -> WorkManager is the reliable processing pattern. |

```mermaid
sequenceDiagram
participant S as App server
participant F as FCM backend
participant G as Play services shared connection
participant A as App/FirebaseMessagingService
participant W as WorkManager
S->>F: send token/topic priority ttl collapse_key payload <= 4KB
F->>G: deliver when connectivity and policy allow
alt notification message while background
G->>G: system displays notification
else data message or foreground
G->>A: onMessageReceived brief execution window
A->>W: enqueue durable work
end
```
### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Payload limit is small, commonly 4 KB.
- ⚠️ High priority is for urgent user-visible work and Doze.
- ⚠️ TTL and collapse keys express expiry/replacement.
- ⚠️ POST_NOTIFICATIONS is required on API 33+ for notification display.
- ⚠️ Non-GMS needs other push.

### 🧠 Misconceptions

- 🧠 FCM is not instant guaranteed delivery.
- 🧠 A token is a route, not identity.
- 🧠 Do not run long work in callback.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/cloud-messaging/android/client>
- <https://firebase.google.com/docs/cloud-messaging/concept-options>
- <https://firebase.google.com/docs/cloud-messaging/android/receive>
- <https://developer.android.com/develop/ui/views/notifications/notification-permission>

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Firestore, Realtime Database, Cloud Storage, rules, App Check

**In one line:** Choose Firebase data products by data shape and enforce authorization in rules/backends, not client code.

### The problem it solves

Firestore, Realtime Database, Cloud Storage, rules, App Check exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Firestore stores documents/collections with offline listeners. |
| Mechanic | Realtime Database syncs a JSON tree. |
| Mechanic | Cloud Storage stores files/blobs with resumable transfer. |
| Mechanic | Listeners cost reads, bandwidth, battery. |
| Mechanic | Security rules are the actual client-access authorization layer. |
| Mechanic | Client code is UX validation only. |
| Mechanic | Cloud Functions can trigger from db/storage/auth events. |
| Mechanic | App Check reduces backend abuse. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Offline persistence can show stale data.
- ⚠️ Rules need emulator tests.
- ⚠️ App Check is not user auth.
- ⚠️ Cost surprises are common.
- ⚠️ Cross-link data modeling to chapter 11.

### 🧠 Misconceptions

- 🧠 Hiding UI does not secure data.
- 🧠 Realtime listeners are not free.
- 🧠 Server/rules own truth.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/firestore>
- <https://firebase.google.com/docs/database>
- <https://firebase.google.com/docs/storage/android/start>
- <https://firebase.google.com/docs/rules>
- 11-data-and-persistence.md

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Firebase Auth and Credential Manager integration

**In one line:** Firebase Auth manages providers and ID tokens; servers and rules must verify tokens and model account linking.

### The problem it solves

Firebase Auth and Credential Manager integration exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Providers include Google, email, phone, custom, and more. |
| Mechanic | FirebaseUser represents client-side current user. |
| Mechanic | ID tokens are signed JWTs for backend/rules. |
| Mechanic | getIdToken(forceRefresh) refreshes when claims change. |
| Mechanic | Custom tokens bridge your backend identity. |
| Mechanic | Account linking merges providers. |
| Mechanic | Credential Manager handles passkeys/password/federated UX. |
| Mechanic | Chapter 23 owns auth depth. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Do not trust client-supplied UID.
- ⚠️ Anonymous users can be lost if not linked.
- ⚠️ Phone auth has abuse/cost constraints.
- ⚠️ Claims require token refresh.
- ⚠️ Backend must verify tokens.

### 🧠 Misconceptions

- 🧠 FirebaseUser is not server proof.
- 🧠 Linking is not an edge case.
- 🧠 Authorization is separate from sign-in.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/auth/android/start>
- <https://firebase.google.com/docs/auth/admin/verify-id-tokens>
- <https://firebase.google.com/docs/auth/android/account-linking>
- <https://developer.android.com/identity/sign-in/credential-manager>
- 23-authentication-and-identity.md

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## App Distribution and Test Lab

**In one line:** App Distribution moves builds to testers; Test Lab samples device fragmentation with instrumentation and Robo tests.

### The problem it solves

App Distribution and Test Lab exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | App Distribution manages pre-release tester groups. |
| Mechanic | Release notes and build metadata matter. |
| Mechanic | Test Lab runs physical/virtual device matrices. |
| Mechanic | Robo tests explore UI automatically. |
| Mechanic | Instrumentation tests assert behavior. |
| Mechanic | Videos/logs help triage. |
| Mechanic | Matrices can be scheduled or release-gated. |
| Mechanic | Fragmentation sampling is the point. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Robo cannot prove business correctness.
- ⚠️ Matrices can be costly/slow.
- ⚠️ Tester groups need hygiene.
- ⚠️ Billing/integrity may differ by track.
- ⚠️ Use chapter 17 for testing depth.

### 🧠 Misconceptions

- 🧠 Device farms sample, not eliminate risk.
- 🧠 Distribution plumbing is not QA.
- 🧠 Keep smoke matrices focused.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/docs/app-distribution>
- <https://firebase.google.com/docs/test-lab>
- <https://firebase.google.com/docs/test-lab/android/robo-ux-test>
- 17-testing.md

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Play Billing Library: products, purchases, acknowledgement, server truth

**In one line:** Play Billing is a client flow plus a server entitlement ledger; acknowledge within 3 days and verify server-side.

### The problem it solves

Play Billing Library: products, purchases, acknowledgement, server truth exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Current major is Play Billing Library 9.x as of 2026 release notes. |
| Mechanic | Products include one-time products and subscriptions. |
| Mechanic | BillingClient manages Play billing service connection. |
| Mechanic | queryProductDetails fetches product/offer details. |
| Mechanic | Purchase flow returns purchase tokens. |
| Mechanic | Purchases must be acknowledged within 3 days or auto-refunded/revoked. |
| Mechanic | queryPurchasesAsync on resume recovers state. |
| Mechanic | Server verification via Play Developer API plus RTDN is source of truth. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Client-only unlock is forgeable.
- ⚠️ Consumables vs non-consumables matter.
- ⚠️ Grace period/account hold/proration need handling.
- ⚠️ License tester behavior differs.
- ⚠️ A callback is not entitlement.

### 🧠 Misconceptions

- 🧠 Server ledger is trustworthy.
- 🧠 RTDN drives durable state.
- 🧠 Auto-refund is real if ack missed.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://developer.android.com/google/play/billing>
- <https://developer.android.com/google/play/billing/release-notes>
- <https://developer.android.com/google/play/billing/lifecycle/one-time>
- <https://developer.android.com/google/play/billing/security>
- <https://developer.android.com/google/play/billing/rtdn-reference>

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Play Integrity API: SafetyNet migration and anti-abuse

**In one line:** Play Integrity replaces SafetyNet Attestation for app/device/request risk signals, verified server-side.

### The problem it solves

Play Integrity API: SafetyNet migration and anti-abuse exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | SafetyNet Attestation is deprecated/ended migration path 🔴. |
| Mechanic | Standard requests are current low-latency default for many actions. |
| Mechanic | Classic requests remain for infrequent sensitive cases. |
| Mechanic | requestHash/nonce bind verdicts to actions. |
| Mechanic | Verdicts include app, device, account, and optional risk signals. |
| Mechanic | Server verifies tokens and applies policy. |
| Mechanic | Telemetry-first rollout avoids bricking legitimate users. |
| Mechanic | Use with other anti-abuse signals. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Do not enforce only in client.
- ⚠️ Verdicts can be unavailable/ambiguous.
- ⚠️ GMS/Play dependency matters.
- ⚠️ Quota/latency matter.
- ⚠️ Integrity is not authentication.

### 🧠 Misconceptions

- 🧠 SafetyNet is legacy.
- 🧠 Risk response should be graduated.
- 🧠 Cross-link chapter 18.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://developer.android.com/google/play/integrity/overview>
- <https://developer.android.com/google/play/integrity/migrate>
- <https://developer.android.com/google/play/integrity/standard>
- 18-security-and-privacy.md

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Play Console and delivery APIs: review, updates, referrer, feature delivery, tracks

**In one line:** Play APIs mediate reviews, updates, attribution, dynamic delivery, staged rollouts, and release tracks under policy.

### The problem it solves

Play Console and delivery APIs: review, updates, referrer, feature delivery, tracks exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | ReviewManager asks Play to show review UI. |
| Mechanic | Review quotas are opaque; no incentives/custom positive gating. |
| Mechanic | In-App Updates offer flexible vs immediate flows. |
| Mechanic | AppUpdateManager reports availability/staleness. |
| Mechanic | Install Referrer provides attribution signal. |
| Mechanic | Feature/Asset Delivery uses AAB dynamic modules/packs. |
| Mechanic | App Set ID is developer-scoped and privacy-sensitive. |
| Mechanic | Tracks include internal, closed, open, production. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Immediate updates can ruin UX.
- ⚠️ Install referrer is not security.
- ⚠️ Dynamic modules may be absent.
- ⚠️ Staged rollout needs halt/rollback runbook.
- ⚠️ Play controls review UI.

### 🧠 Misconceptions

- 🧠 Staged rollout is blast-radius control, not magic rollback.
- 🧠 Pre-launch reports are risk signals.
- 🧠 Cross-link chapter 16.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://developer.android.com/guide/playcore/in-app-review>
- <https://developer.android.com/guide/playcore/in-app-updates>
- <https://developer.android.com/google/play/installreferrer>
- <https://developer.android.com/guide/playcore/feature-delivery>
- 16-gradle-build-r8-delivery.md

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Other Google APIs: ML Kit, Maps, Wallet, Nearby, Health Connect, Credential Manager

**In one line:** Google APIs offer product leverage, but require packaging, quota, policy, and fallback decisions.

### The problem it solves

Other Google APIs: ML Kit, Maps, Wallet, Nearby, Health Connect, Credential Manager exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | ML Kit supports on-device vision/text/barcode/translation and more. |
| Mechanic | Bundled ML models ship in the app for immediate/offline use. |
| Mechanic | Unbundled models are delivered by Google Play services for smaller APK and auto updates. |
| Mechanic | Dynamic model downloads exist for large model families. |
| Mechanic | Maps SDK and Places require keys, quotas, billing. |
| Mechanic | Wallet/Passes, Nearby, Block Store, App Actions, Shortcuts, Glance Widgets exist. |
| Mechanic | Health Connect mediates health data with permissions/policy. |
| Mechanic | Credential Manager belongs in chapter 23. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Unbundled ML may not be available at first use.
- ⚠️ Maps/Places pricing surprises happen.
- ⚠️ Health/Wallet require policy review.
- ⚠️ Non-GMS fallback may be needed.
- ⚠️ ML Kit is not Firebase-only now.

### 🧠 Misconceptions

- 🧠 Google APIs are not automatically free.
- 🧠 Packaging choice is product criteria.
- 🧠 Cross-link 22 for widgets/forms/beyond.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://developers.google.com/ml-kit>
- <https://developers.google.com/ml-kit/tips/installation-paths>
- <https://developers.google.com/maps/documentation/android-sdk>
- <https://developer.android.com/health-and-fitness/guides/health-connect>
- 22-kmp-and-beyond.md

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |
---

## Costs and risks of building on Googles stack

**In one line:** Firebase and Play services are high leverage but must be isolated because cost, privacy, GMS coverage, size, and lock-in are product risks.

### The problem it solves

Costs and risks of building on Googles stack exists because Android apps need infrastructure that is difficult to build correctly in every product: fragmentation workarounds, analytics, crash reporting, push, config, auth, billing, testing, ML, maps, and release operations.

### Why it was designed this way

The design is driven mostly by **fragmentation**, then by **battery**, **process lifecycle**, **security sandbox**, and **startup/frame deadline**. Google can update GMSCore and Firebase SDKs outside OS releases, but apps must handle devices, markets, consent regimes, and costs where those services are missing or constrained.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Vendor lock-in appears when SDK types leak everywhere. |
| Mechanic | Pricing surprises come from reads, functions, maps, places, storage. |
| Mechanic | Privacy obligations include consent, deletion, export, and data inventory. |
| Mechanic | Non-GMS markets may break push/maps/integrity/auth assumptions. |
| Mechanic | SDKs add methods, resources, providers, and startup work. |
| Mechanic | Outages require graceful degradation/runbooks. |
| Mechanic | Abstractions should wrap analytics, push, auth, config, billing, data. |
| Mechanic | Domain models should stay vendor-neutral. |


### Example

``kotlin
// 🔴 Wrong: vendor SDK call is scattered through product code.
Firebase.analytics.logEvent("clicked", Bundle())
``

``kotlin
// 🟢 Right: domain code depends on an interface; adapter owns Firebase/Play details.
sealed interface ProductEvent { data object CheckoutStarted : ProductEvent }
interface Analytics { fun track(event: ProductEvent) }
``

### ⚠️ Caveats & gotchas

- ⚠️ Over-abstracting one-line helpers wastes effort.
- ⚠️ Budgets/quotas must exist before scale.
- ⚠️ Consent is more than a dialog.
- ⚠️ Fallback can be explicit product scoping.
- ⚠️ Vendor SDK choice is product/legal/ops too.

### 🧠 Misconceptions

- 🧠 Abstraction only helps if domain is not vendor-shaped.
- 🧠 Thin adapters beat globals.
- 🧠 Balanced verdict: pragmatic, not free.

### ✅❌ Pros & cons

| Side | Reality |`n|---|---|
| ✅ Pro | High leverage: managed infrastructure, consoles, SDKs, and Play-integrated UX. |
| ✅ Pro | Often solves fragmentation by updating outside OS releases. |
| ❌ Con | Vendor lock-in, privacy review, cost, startup, method count, and market coverage risk. |
| ❌ Con | Trusted decisions still require server/rules verification. |

### 🎯 When to use / when to avoid

| Use / avoid | Decision rule |`n|---|---|
| Use | Use when the Google/Firebase service materially reduces product or ops risk. |
| Use | Put SDKs behind interfaces and runtime capability checks. |
| Avoid | Avoid client-only trust for security, billing, or authorization. |
| Avoid | Avoid cold-start blocking and unbounded SDK adoption. |

### 🔍 How to observe it

| Question | Tool or command |`n|---|---|
| SDK state | Logcat tags, generated resources, and dependency tree. |
| Backend state | Firebase/Play Console, BigQuery, RTDN, delivery reports, status dashboard. |
| Device state | GoogleApiAvailability and com.google.android.gms package state. |
| Tests | Emulators for rules, fakes for abstractions, release-like builds. |
| Docs | firebase.google.com, developer.android.com/google/play, developers.google.com/android/guides. |

### 📚 References

- <https://firebase.google.com/pricing>
- <https://firebase.google.com/support/privacy>
- <https://status.firebase.google.com/>
- 09-architecture-and-modularization.md

### Deep-dive prompts

| Lens | Ask this | Rule |`n|---|---|---|
| Boundary | What is client SDK vs server/rules truth? | Never trust the client alone. |
| Consent | What data is collected before opt-in? | Gate initialization/collection deliberately. |
| Cost | Reads, functions, maps, places, storage, methods, startup. | Set quotas and budgets. |
| Fallback | What happens on non-GMS, offline, throttled, first run? | Graceful degradation. |
| Lifecycle | What if process dies after callback? | Resume query / WorkManager / backend ledger. |
| Governance | Who owns taxonomy/flags/products? | Clean up and document. |

---

## Decision matrix for Firebase and Play services

| Area | Why it exists | Observe | Avoid |`n|---|---|---|---|
| What Google Play services actually is | Google Play services is a privileged, separately updated APK providing platform-like APIs outside the OS release cycle. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Firebase setup | Use the Firebase BoM, know that the plugin generates resources, and treat FirebaseInitProvider as startup work. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Firebase Analytics / GA4 | Analytics is a governed event+parameter model; production apps should hide it behind typed event classes. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Crashlytics | Crashlytics is useful only when release mappings/symbols and custom context are automated and disciplined. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Firebase Performance Monitoring | Performance Monitoring gives sampled field trends; Macrobenchmark and Perfetto still diagnose root cause. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Remote Config | Remote Config is a remotely managed parameter system for safe product flags, not security or cold-start blocking. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Firebase Cloud Messaging | FCM is a battery-saving shared push channel; enqueue durable work and understand notification/data behavior. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Firestore, Realtime Database, Cloud Storage, rules, App Check | Choose Firebase data products by data shape and enforce authorization in rules/backends, not client code. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Firebase Auth and Credential Manager integration | Firebase Auth manages providers and ID tokens; servers and rules must verify tokens and model account linking. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| App Distribution and Test Lab | App Distribution moves builds to testers; Test Lab samples device fragmentation with instrumentation and Robo tests. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Play Billing Library | Play Billing is a client flow plus a server entitlement ledger; acknowledge within 3 days and verify server-side. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Play Integrity API | Play Integrity replaces SafetyNet Attestation for app/device/request risk signals, verified server-side. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Play Console and delivery APIs | Play APIs mediate reviews, updates, attribution, dynamic delivery, staged rollouts, and release tracks under policy. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Other Google APIs | Google APIs offer product leverage, but require packaging, quota, policy, and fallback decisions. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |
| Costs and risks of building on Googles stack | Firebase and Play services are high leverage but must be isolated because cost, privacy, GMS coverage, size, and lock-in are product risks. | Console/logcat/dependency tree/status dashboard | SDK globals, client-only trust, missing fallback |

---

## Verification drill-down

| Prompt | Detail to verify | Rule |`n|---|---|---|
| 1.1 What Google Play services actually is | com.google.android.gms is a privileged separately-updated APK on certified devices. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.2 What Google Play services actually is | Client libraries talk to GMSCore services, often by Binder. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.3 What Google Play services actually is | It is Googles answer to fragmentation. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.4 What Google Play services actually is | GoogleApiAvailability checks missing/outdated/disabled states. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.5 What Google Play services actually is | Non-GMS devices include AOSP/de-Googled, Huawei HMS, and many China-market devices. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.6 What Google Play services actually is | play-services-* artifacts are modular; depend only on needed APIs. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.7 What Google Play services actually is | SDKs add methods, resources, manifest components, and startup cost. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.8 What Google Play services actually is | Design graceful degradation for GMS-free devices. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.9 What Google Play services actually is | Do not block core app launch unless GMS is truly required. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 1.10 What Google Play services actually is | Outdated Play services may offer resolution UI. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.1 Firebase setup | Firebase BoM aligns compatible SDK versions. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.2 Firebase setup | The BoM does not add libraries; each dependency is still declared. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.3 Firebase setup | google-services plugin parses google-services.json. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.4 Firebase setup | The plugin generates resources such as project IDs and API keys. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.5 Firebase setup | google-services.json is project config, not a secret authorization boundary. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.6 Firebase setup | FirebaseInitProvider can auto-initialize before Application.onCreate. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.7 Firebase setup | Manual FirebaseApp.initializeApp supports consent-gated startup. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.8 Firebase setup | Multiple FirebaseApp instances support multiple projects. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.9 Firebase setup | Provider startup can hurt cold start. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 2.10 Firebase setup | Debug/release should use distinct config strategy. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.1 Firebase Analytics / GA4 | Events have names and parameters. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.2 Firebase Analytics / GA4 | Automatically collected events exist. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.3 Firebase Analytics / GA4 | logEvent records custom events. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.4 Firebase Analytics / GA4 | setUserProperty and setUserId attach user dimensions. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.5 Firebase Analytics / GA4 | There are limits including 500 distinct event types and 25 user properties. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.6 Firebase Analytics / GA4 | DebugView uses adb setprop debug.firebase.analytics.app. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.7 Firebase Analytics / GA4 | BigQuery export is for serious analysis. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.8 Firebase Analytics / GA4 | Consent mode and AD_ID permission matter. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.9 Firebase Analytics / GA4 | Do not log PII without policy/consent. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 3.10 Firebase Analytics / GA4 | Dynamic event names destroy governance. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.1 Crashlytics | SDK captures uncaught JVM crashes. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.2 Crashlytics | NDK integration captures native crashes. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.3 Crashlytics | R8 mapping upload deobfuscates stacks. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.4 Crashlytics | Native symbol upload makes C/C++ readable. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.5 Crashlytics | mappingFileUploadEnabled controls mapping upload behavior. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.6 Crashlytics | uploadCrashlyticsSymbolFileRelease style tasks upload symbols. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.7 Crashlytics | Custom keys/logs add bounded context. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.8 Crashlytics | recordException is for meaningful non-fatals. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.9 Crashlytics | Do not log secrets. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 4.10 Crashlytics | Missing mapping makes reports weak. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.1 Firebase Performance Monitoring | Automatic traces cover app start/screens/network where supported. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.2 Firebase Performance Monitoring | Custom Trace records named spans and counters. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.3 Firebase Performance Monitoring | HttpMetric records manual network timing. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.4 Firebase Performance Monitoring | Build-time instrumentation plugin can add compile cost. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.5 Firebase Performance Monitoring | Many teams disable instrumentation for debug builds. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.6 Firebase Performance Monitoring | Sampling and aggregation apply. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.7 Firebase Performance Monitoring | Field data complements lab data. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.8 Firebase Performance Monitoring | Trace names must be bounded and non-PII. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.9 Firebase Performance Monitoring | Automatic traces may not match product flows. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 5.10 Firebase Performance Monitoring | Sampling hides rare issues. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.1 Remote Config | Defaults can live in XML/in-app code. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.2 Remote Config | Fetch downloads templates subject to cache/minimumFetchInterval. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.3 Remote Config | Activate makes fetched values visible. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.4 Remote Config | minimumFetchInterval controls normal fetch frequency and throttling risk. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.5 Remote Config | Real-time Remote Config keeps a foreground HTTP invalidation connection. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.6 Remote Config | Real-time invalidation fetch bypasses cache/minimum interval. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.7 Remote Config | Conditions, percentage rollouts, A/B Testing, and personalization exist. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.8 Remote Config | Feature flags need owners and cleanup. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.9 Remote Config | Never gate security on Remote Config. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 6.10 Remote Config | Do not block cold start on fetchAndActivate 🔴. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.1 Firebase Cloud Messaging | App server sends to FCM token/topic/condition. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.2 Firebase Cloud Messaging | Play services holds one persistent connection for all apps on GMS devices. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.3 Firebase Cloud Messaging | Registration tokens rotate via onNewToken. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.4 Firebase Cloud Messaging | Tokens are not stable identifiers. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.5 Firebase Cloud Messaging | Notification messages in background are handled by the system. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.6 Firebase Cloud Messaging | onMessageReceived is not called for background notification-only messages. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.7 Firebase Cloud Messaging | Data messages provide app callback with limited execution window. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.8 Firebase Cloud Messaging | FCM -> WorkManager is the reliable processing pattern. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.9 Firebase Cloud Messaging | Payload limit is small, commonly 4 KB. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 7.10 Firebase Cloud Messaging | High priority is for urgent user-visible work and Doze. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.1 Firestore, Realtime Database, Cloud Storage, rules, App Check | Firestore stores documents/collections with offline listeners. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.2 Firestore, Realtime Database, Cloud Storage, rules, App Check | Realtime Database syncs a JSON tree. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.3 Firestore, Realtime Database, Cloud Storage, rules, App Check | Cloud Storage stores files/blobs with resumable transfer. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.4 Firestore, Realtime Database, Cloud Storage, rules, App Check | Listeners cost reads, bandwidth, battery. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.5 Firestore, Realtime Database, Cloud Storage, rules, App Check | Security rules are the actual client-access authorization layer. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.6 Firestore, Realtime Database, Cloud Storage, rules, App Check | Client code is UX validation only. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.7 Firestore, Realtime Database, Cloud Storage, rules, App Check | Cloud Functions can trigger from db/storage/auth events. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.8 Firestore, Realtime Database, Cloud Storage, rules, App Check | App Check reduces backend abuse. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.9 Firestore, Realtime Database, Cloud Storage, rules, App Check | Offline persistence can show stale data. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 8.10 Firestore, Realtime Database, Cloud Storage, rules, App Check | Rules need emulator tests. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.1 Firebase Auth and Credential Manager integration | Providers include Google, email, phone, custom, and more. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.2 Firebase Auth and Credential Manager integration | FirebaseUser represents client-side current user. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.3 Firebase Auth and Credential Manager integration | ID tokens are signed JWTs for backend/rules. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.4 Firebase Auth and Credential Manager integration | getIdToken(forceRefresh) refreshes when claims change. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.5 Firebase Auth and Credential Manager integration | Custom tokens bridge your backend identity. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.6 Firebase Auth and Credential Manager integration | Account linking merges providers. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.7 Firebase Auth and Credential Manager integration | Credential Manager handles passkeys/password/federated UX. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.8 Firebase Auth and Credential Manager integration | Chapter 23 owns auth depth. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.9 Firebase Auth and Credential Manager integration | Do not trust client-supplied UID. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 9.10 Firebase Auth and Credential Manager integration | Anonymous users can be lost if not linked. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.1 App Distribution and Test Lab | App Distribution manages pre-release tester groups. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.2 App Distribution and Test Lab | Release notes and build metadata matter. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.3 App Distribution and Test Lab | Test Lab runs physical/virtual device matrices. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.4 App Distribution and Test Lab | Robo tests explore UI automatically. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.5 App Distribution and Test Lab | Instrumentation tests assert behavior. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.6 App Distribution and Test Lab | Videos/logs help triage. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.7 App Distribution and Test Lab | Matrices can be scheduled or release-gated. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.8 App Distribution and Test Lab | Fragmentation sampling is the point. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.9 App Distribution and Test Lab | Robo cannot prove business correctness. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 10.10 App Distribution and Test Lab | Matrices can be costly/slow. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.1 Play Billing Library | Current major is Play Billing Library 9.x as of 2026 release notes. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.2 Play Billing Library | Products include one-time products and subscriptions. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.3 Play Billing Library | BillingClient manages Play billing service connection. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.4 Play Billing Library | queryProductDetails fetches product/offer details. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.5 Play Billing Library | Purchase flow returns purchase tokens. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.6 Play Billing Library | Purchases must be acknowledged within 3 days or auto-refunded/revoked. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.7 Play Billing Library | queryPurchasesAsync on resume recovers state. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.8 Play Billing Library | Server verification via Play Developer API plus RTDN is source of truth. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.9 Play Billing Library | Client-only unlock is forgeable. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 11.10 Play Billing Library | Consumables vs non-consumables matter. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.1 Play Integrity API | SafetyNet Attestation is deprecated/ended migration path 🔴. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.2 Play Integrity API | Standard requests are current low-latency default for many actions. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.3 Play Integrity API | Classic requests remain for infrequent sensitive cases. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.4 Play Integrity API | requestHash/nonce bind verdicts to actions. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.5 Play Integrity API | Verdicts include app, device, account, and optional risk signals. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.6 Play Integrity API | Server verifies tokens and applies policy. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.7 Play Integrity API | Telemetry-first rollout avoids bricking legitimate users. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.8 Play Integrity API | Use with other anti-abuse signals. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.9 Play Integrity API | Do not enforce only in client. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 12.10 Play Integrity API | Verdicts can be unavailable/ambiguous. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.1 Play Console and delivery APIs | ReviewManager asks Play to show review UI. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.2 Play Console and delivery APIs | Review quotas are opaque; no incentives/custom positive gating. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.3 Play Console and delivery APIs | In-App Updates offer flexible vs immediate flows. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.4 Play Console and delivery APIs | AppUpdateManager reports availability/staleness. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.5 Play Console and delivery APIs | Install Referrer provides attribution signal. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.6 Play Console and delivery APIs | Feature/Asset Delivery uses AAB dynamic modules/packs. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.7 Play Console and delivery APIs | App Set ID is developer-scoped and privacy-sensitive. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.8 Play Console and delivery APIs | Tracks include internal, closed, open, production. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.9 Play Console and delivery APIs | Immediate updates can ruin UX. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 13.10 Play Console and delivery APIs | Install referrer is not security. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.1 Other Google APIs | ML Kit supports on-device vision/text/barcode/translation and more. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.2 Other Google APIs | Bundled ML models ship in the app for immediate/offline use. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.3 Other Google APIs | Unbundled models are delivered by Google Play services for smaller APK and auto updates. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.4 Other Google APIs | Dynamic model downloads exist for large model families. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.5 Other Google APIs | Maps SDK and Places require keys, quotas, billing. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.6 Other Google APIs | Wallet/Passes, Nearby, Block Store, App Actions, Shortcuts, Glance Widgets exist. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.7 Other Google APIs | Health Connect mediates health data with permissions/policy. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.8 Other Google APIs | Credential Manager belongs in chapter 23. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.9 Other Google APIs | Unbundled ML may not be available at first use. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 14.10 Other Google APIs | Maps/Places pricing surprises happen. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.1 Costs and risks of building on Googles stack | Vendor lock-in appears when SDK types leak everywhere. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.2 Costs and risks of building on Googles stack | Pricing surprises come from reads, functions, maps, places, storage. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.3 Costs and risks of building on Googles stack | Privacy obligations include consent, deletion, export, and data inventory. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.4 Costs and risks of building on Googles stack | Non-GMS markets may break push/maps/integrity/auth assumptions. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.5 Costs and risks of building on Googles stack | SDKs add methods, resources, providers, and startup work. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.6 Costs and risks of building on Googles stack | Outages require graceful degradation/runbooks. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.7 Costs and risks of building on Googles stack | Abstractions should wrap analytics, push, auth, config, billing, data. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.8 Costs and risks of building on Googles stack | Domain models should stay vendor-neutral. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.9 Costs and risks of building on Googles stack | Over-abstracting one-line helpers wastes effort. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| 15.10 Costs and risks of building on Googles stack | Budgets/quotas must exist before scale. | Verify with official docs, release notes, console state, and a fake/real integration test. |
| Firebase/Play verification 1658 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1659 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1660 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1661 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1662 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1663 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1664 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1665 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1666 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1667 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1668 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1669 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1670 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1671 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1672 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1673 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1674 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1675 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1676 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1677 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1678 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1679 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1680 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1681 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1682 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1683 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1684 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1685 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1686 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1687 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1688 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1689 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1690 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1691 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1692 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1693 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1694 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1695 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1696 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1697 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1698 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1699 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1700 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1701 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1702 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1703 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1704 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1705 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1706 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1707 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1708 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1709 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1710 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1711 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1712 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1713 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1714 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1715 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1716 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1717 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1718 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1719 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1720 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1721 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1722 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1723 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1724 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1725 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1726 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1727 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1728 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1729 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1730 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1731 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1732 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1733 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1734 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1735 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1736 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1737 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1738 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1739 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1740 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1741 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1742 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1743 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1744 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1745 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1746 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1747 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1748 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1749 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1750 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1751 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1752 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1753 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1754 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1755 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1756 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1757 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1758 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1759 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1760 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1761 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1762 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1763 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1764 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1765 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1766 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1767 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1768 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1769 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1770 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1771 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1772 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1773 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1774 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1775 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1776 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1777 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1778 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1779 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1780 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1781 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1782 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1783 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1784 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1785 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1786 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1787 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1788 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1789 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1790 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1791 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1792 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1793 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1794 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1795 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1796 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1797 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1798 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
| Firebase/Play verification 1799 | Re-check official docs, quotas, consent, GMS availability, and backend truth before relying on this behavior. | Product infrastructure needs evidence. |
---

## ✅ Best practices checklist

- Use the Firebase BoM; do not pin individual Firebase artifact versions unless deliberately overriding.
- Depend only on the Firebase and Play services artifacts you actually use.
- Check Google Play services availability for optional GMS features and design a non-GMS fallback or explicit product stance.
- Keep Firebase auto-initialization and ContentProvider startup cost visible in startup traces.
- Use manual initialization or collection flags when consent gates analytics/crash/performance collection.
- Wrap analytics in a typed, governed interface; never scatter string event names through UI code.
- Upload Crashlytics R8 mapping and native symbols automatically for every release build.
- Use Firebase Performance Monitoring for field trends and Macrobenchmark/Perfetto for root cause.
- Ship Remote Config defaults and fetch asynchronously; never block cold start on `fetchAndActivate`.
- Never use Remote Config as authorization, entitlement, or a security boundary.
- Treat FCM tokens as rotating routing tokens, not stable user identifiers.
- For FCM background processing, enqueue WorkManager and keep payloads small.
- Remember background notification messages are handled by the system; do not expect `onMessageReceived` for notification-only messages.
- Test Firestore/Storage security rules with emulators; client code is not authorization.
- Manage listeners with lifecycle and cost in mind; broad realtime listeners can become expensive.
- Verify Firebase Auth ID tokens server-side; never trust a client-supplied UID as proof.
- For Play Billing, verify purchase tokens server-side and acknowledge/consume within 3 days.
- Query purchases on resume and process Real-time Developer Notifications on your backend.
- Migrate SafetyNet-era checks to Play Integrity and enforce risk decisions server-side with telemetry-first rollout.
- Respect In-App Review quotas and policy; never incentivize reviews or promise the dialog appears.
- Use staged rollouts with Crashlytics/Play Vitals monitoring and a halt/rollback runbook.
- Choose ML Kit bundled vs Play-services-delivered models based on offline guarantee vs APK size.
- Set quotas, budgets, privacy inventory, deletion flows, and status runbooks before scaling Firebase/Google APIs.
- Keep domain models vendor-neutral at SDK boundaries so Firebase/Play can be tested, mocked, or replaced.

**Next:** [21 · The Library Ecosystem →](21-library-ecosystem.md)
