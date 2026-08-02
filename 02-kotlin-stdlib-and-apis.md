# 02 · Kotlin Standard Library & Everyday APIs

> The standard library is where advanced Android bugs often hide: not because the APIs
> are bad, but because their allocation, laziness, mutability, time, and I/O semantics
> are easy to forget when a call site reads like English.

**In this chapter:**
[Collections](#collections-read-only-views-builders-and-backing-implementations) · [Operator costs](#operator-catalogue-with-allocation-cost-analysis) · [Cost table](#collection-operator-cost-table) · [Sequences](#sequences) · [Android collections](#android-memory-optimised-collections) · [Immutable collections](#kotlinxcollectionsimmutable-and-compose-stability) · [Arrays](#arrays-and-primitive-arrays) · [Strings](#strings-and-text) · [Equality](#equality) · [Numbers](#numbers) · [Ranges](#ranges-and-progressions) · [Result](#result-and-runcatching) · [Time](#kotlintime-and-android-clocks) · [Dates](#dates-desugaring-and-kotlinx-datetime) · [Concurrency](#concurrency-primitives-and-jmm-basics) · [I/O](#io-and-okio) · [Misc APIs](#misc-high-value-apis)

> ✅ **Canonical:** official Kotlin and Android docs are the first reference.  
> 🟠 **Depends:** collection performance depends on input size, hotness, and release optimization.  
> 🧪 **Alpha caveat:** `kotlinx.collections.immutable` should be checked against release notes before public API exposure.

---

## Collections: read-only views, builders and backing implementations

### In one line
**Kotlin read-only collections are interfaces over possibly mutable backing data, not deep immutable structures.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary: eager vs lazy, view vs immutable, wall clock vs monotonic, File vs Uri.
- It keeps this advanced guide from re-explaining basic syntax and instead focuses on production failure modes.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make “small” APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- List vs MutableList: read-only API vs write API
- val: freezes reference not contents
- listOf: optimized small/empty implementations
- mutableListOf: usually ArrayList backing
- buildList/buildMap: mutable builder then read-only result
- LinkedHashMap: insertion-order map used by many builders
- Map.Entry: do not store mutable-map entries as durable snapshots
- snapshot: `toList()` shallow-copies only outer list

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| List vs MutableList | read-only API vs write API |
| val | freezes reference not contents |
| listOf | optimized small/empty implementations |
| mutableListOf | usually ArrayList backing |
| buildList/buildMap | mutable builder then read-only result |
| LinkedHashMap | insertion-order map used by many builders |
| Map.Entry | do not store mutable-map entries as durable snapshots |
| snapshot | `toList()` shallow-copies only outer list |

### Example
```kotlin
val backing = mutableListOf("A")
val exposed: List<String> = backing
backing += "B"           // exposed now observes B
val snapshot = backing.toList() // shallow outer copy
```

### ⚠️ Caveats & gotchas
- List vs MutableList: this is where production bugs usually hide; test the boundary case.
- val: this is where production bugs usually hide; test the boundary case.
- listOf: this is where production bugs usually hide; test the boundary case.
- mutableListOf: this is where production bugs usually hide; test the boundary case.
- buildList/buildMap: this is where production bugs usually hide; test the boundary case.
- Debug/device-local observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not reflection, blocking I/O, or wrong clock choices.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent across Kotlin code | Hidden cost unless you know the operator/API |
| Usually excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM mutability, erasure, time, and I/O traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the expressive stdlib form in clear, non-hot code | Avoid chains/regex/I/O/formatting in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when the model demands it | Avoid cargo-cult micro-optimizing cold paths |
| Use tests around edge cases: empty, duplicate, overflow, DST, Turkish locale, cancellation | Avoid relying on happy-path examples only |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.
- Heap dumps or debugger concrete-class inspection for collection backing implementations.

### 📚 References
- <https://kotlinlang.org/docs/collections-overview.html>
- <https://developer.android.com/develop/ui/compose/performance/stability/fix>

---

## Operator catalogue with allocation cost analysis

### In one line
**Most eager `Iterable` operators allocate result collections; chains allocate one result per materializing stage.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary: eager vs lazy, view vs immutable, wall clock vs monotonic, File vs Uri.
- It keeps this advanced guide from re-explaining basic syntax and instead focuses on production failure modes.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make “small” APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- map: new list
- filter: new list
- flatMap: new list plus inner iteration
- fold/reduce: accumulator, reduce throws empty
- groupBy: LinkedHashMap plus list per key
- associateBy: map and later duplicate wins
- partition: two lists
- chunked/windowed: window lists
- zip: list of pairs/results
- distinctBy: set plus list
- sortedBy: copy plus sort
- any/all/none/firstOrNull: short-circuit no result list

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| map | new list |
| filter | new list |
| flatMap | new list plus inner iteration |
| fold/reduce | accumulator, reduce throws empty |
| groupBy | LinkedHashMap plus list per key |
| associateBy | map and later duplicate wins |
| partition | two lists |
| chunked/windowed | window lists |
| zip | list of pairs/results |
| distinctBy | set plus list |
| sortedBy | copy plus sort |
| any/all/none/firstOrNull | short-circuit no result list |

### Example
```kotlin
val names = users
    .filter { it.active }          // list 1
    .map { it.name.trim() }        // list 2
    .distinctBy { it.lowercase() } // set + list 3
    .sortedBy { it }               // copied sorted list 4
```

### ⚠️ Caveats & gotchas
- map: this is where production bugs usually hide; test the boundary case.
- filter: this is where production bugs usually hide; test the boundary case.
- flatMap: this is where production bugs usually hide; test the boundary case.
- fold/reduce: this is where production bugs usually hide; test the boundary case.
- groupBy: this is where production bugs usually hide; test the boundary case.
- Debug/device-local observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not reflection, blocking I/O, or wrong clock choices.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent across Kotlin code | Hidden cost unless you know the operator/API |
| Usually excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM mutability, erasure, time, and I/O traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the expressive stdlib form in clear, non-hot code | Avoid chains/regex/I/O/formatting in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when the model demands it | Avoid cargo-cult micro-optimizing cold paths |
| Use tests around edge cases: empty, duplicate, overflow, DST, Turkish locale, cancellation | Avoid relying on happy-path examples only |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.
- Heap dumps or debugger concrete-class inspection for collection backing implementations.

### 📚 References
- <https://kotlinlang.org/docs/collection-operations.html>
- <https://developer.android.com/topic/performance/memory-overview>

---

## Collection operator cost table

### In one line
**A cost table prevents fluent collection chains from hiding maps, sets, windows and sorted copies.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary: eager vs lazy, view vs immutable, wall clock vs monotonic, File vs Uri.
- It keeps this advanced guide from re-explaining basic syntax and instead focuses on production failure modes.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make “small” APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- map allocates List: one output per input
- filter allocates List: may be smaller
- groupBy allocates Map+lists: high overhead
- associateBy allocates Map: duplicate keys overwrite
- chunked/windowed allocate windows: use transform overloads when possible
- sortedBy allocates copy: O(n log n)
- sumOf: primitive or BigDecimal accumulator
- first vs firstOrNull: throw vs nullable
- any/all/none: short-circuit
- reduce vs fold: empty behavior differs

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| map allocates List | one output per input |
| filter allocates List | may be smaller |
| groupBy allocates Map+lists | high overhead |
| associateBy allocates Map | duplicate keys overwrite |
| chunked/windowed allocate windows | use transform overloads when possible |
| sortedBy allocates copy | O(n log n) |
| sumOf | primitive or BigDecimal accumulator |
| first vs firstOrNull | throw vs nullable |
| any/all/none | short-circuit |
| reduce vs fold | empty behavior differs |

### Example
| Operator | Allocates | Short-circuits |
|---|---:|---:|
| `map` | List | ❌ |
| `groupBy` | Map + lists | ❌ |
| `sortedBy` | copied list | ❌ |
| `any` | none | ✅ |
| `firstOrNull` | none | ✅ |

### ⚠️ Caveats & gotchas
- map allocates List: this is where production bugs usually hide; test the boundary case.
- filter allocates List: this is where production bugs usually hide; test the boundary case.
- groupBy allocates Map+lists: this is where production bugs usually hide; test the boundary case.
- associateBy allocates Map: this is where production bugs usually hide; test the boundary case.
- chunked/windowed allocate windows: this is where production bugs usually hide; test the boundary case.
- Debug/device-local observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not reflection, blocking I/O, or wrong clock choices.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent across Kotlin code | Hidden cost unless you know the operator/API |
| Usually excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM mutability, erasure, time, and I/O traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the expressive stdlib form in clear, non-hot code | Avoid chains/regex/I/O/formatting in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when the model demands it | Avoid cargo-cult micro-optimizing cold paths |
| Use tests around edge cases: empty, duplicate, overflow, DST, Turkish locale, cancellation | Avoid relying on happy-path examples only |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.
- Heap dumps or debugger concrete-class inspection for collection backing implementations.

### 📚 References
- <https://kotlinlang.org/docs/collection-transformations.html>
- <https://kotlinlang.org/docs/collection-filtering.html>

---

## Sequences

### In one line
**Sequences process one element through a lazy pipeline, avoiding intermediates but adding iterator and virtual-call overhead.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary: eager vs lazy, view vs immutable, wall clock vs monotonic, File vs Uri.
- It keeps this advanced guide from re-explaining basic syntax and instead focuses on production failure modes.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make “small” APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- asSequence: wraps iterable in lazy pipeline
- intermediate ops: store upstream and lambda
- terminal ops: pull elements
- wins: large, infinite, short-circuit pipelines
- loses: small lists due to megamorphic/iterator overhead
- generateSequence: stateful next function
- terminal vs intermediate: no work until terminal
- Sequence vs Flow: synchronous vs suspend/asynchronous stream

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| asSequence | wraps iterable in lazy pipeline |
| intermediate ops | store upstream and lambda |
| terminal ops | pull elements |
| wins | large, infinite, short-circuit pipelines |
| loses | small lists due to megamorphic/iterator overhead |
| generateSequence | stateful next function |
| terminal vs intermediate | no work until terminal |
| Sequence vs Flow | synchronous vs suspend/asynchronous stream |

### Example
```kotlin
val firstAdult = people.asSequence()
    .filter { it.age >= 18 }
    .map { it.name.trim() }
    .firstOrNull { it.isNotEmpty() }
```

| Iterable | Sequence | Flow |
|---|---|---|
| eager sync collections | lazy sync pull | async suspend stream |

### ⚠️ Caveats & gotchas
- asSequence: this is where production bugs usually hide; test the boundary case.
- intermediate ops: this is where production bugs usually hide; test the boundary case.
- terminal ops: this is where production bugs usually hide; test the boundary case.
- wins: this is where production bugs usually hide; test the boundary case.
- loses: this is where production bugs usually hide; test the boundary case.
- Debug/device-local observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not reflection, blocking I/O, or wrong clock choices.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent across Kotlin code | Hidden cost unless you know the operator/API |
| Usually excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM mutability, erasure, time, and I/O traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the expressive stdlib form in clear, non-hot code | Avoid chains/regex/I/O/formatting in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when the model demands it | Avoid cargo-cult micro-optimizing cold paths |
| Use tests around edge cases: empty, duplicate, overflow, DST, Turkish locale, cancellation | Avoid relying on happy-path examples only |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.
- Heap dumps or debugger concrete-class inspection for collection backing implementations.

### 📚 References
- <https://kotlinlang.org/docs/sequences.html>
- <https://kotlinlang.org/docs/flow.html>

---

## Android memory-optimised collections

### In one line
**ArrayMap, ArraySet and SparseArray trade hash nodes and boxing for compact arrays and binary search.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary: eager vs lazy, view vs immutable, wall clock vs monotonic, File vs Uri.
- It keeps this advanced guide from re-explaining basic syntax and instead focuses on production failure modes.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make “small” APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- HashMap cost: node object per entry and boxed primitive keys/values
- ArrayMap: hash int array plus key/value object array
- ArraySet: compact set array storage
- SparseArray: int keys without Integer boxing
- SparseIntArray: int to int without boxing
- LongSparseArray: long keys
- trade-off: O(log n) lookup and array shifts
- threshold: small collections often win, large/churn-heavy maps often lose

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| HashMap cost | node object per entry and boxed primitive keys/values |
| ArrayMap | hash int array plus key/value object array |
| ArraySet | compact set array storage |
| SparseArray | int keys without Integer boxing |
| SparseIntArray | int to int without boxing |
| LongSparseArray | long keys |
| trade-off | O(log n) lookup and array shifts |
| threshold | small collections often win, large/churn-heavy maps often lose |

### Example
```kotlin
val holders = SparseArray<ViewHolder>(16)
holders.put(viewType, holder)
val existing = holders.get(viewType)
```

### ⚠️ Caveats & gotchas
- HashMap cost: this is where production bugs usually hide; test the boundary case.
- ArrayMap: this is where production bugs usually hide; test the boundary case.
- ArraySet: this is where production bugs usually hide; test the boundary case.
- SparseArray: this is where production bugs usually hide; test the boundary case.
- SparseIntArray: this is where production bugs usually hide; test the boundary case.
- Debug/device-local observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not reflection, blocking I/O, or wrong clock choices.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent across Kotlin code | Hidden cost unless you know the operator/API |
| Usually excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM mutability, erasure, time, and I/O traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use the expressive stdlib form in clear, non-hot code | Avoid chains/regex/I/O/formatting in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when the model demands it | Avoid cargo-cult micro-optimizing cold paths |
| Use tests around edge cases: empty, duplicate, overflow, DST, Turkish locale, cancellation | Avoid relying on happy-path examples only |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.
- Heap dumps or debugger concrete-class inspection for collection backing implementations.

### 📚 References
- <https://developer.android.com/reference/android/util/SparseArray>
- <https://developer.android.com/reference/androidx/collection/ArrayMap>

---

## kotlinx.collections.immutable and Compose stability

### In one line
**Persistent immutable collections give real immutable interfaces and structural sharing; Compose can treat them as stable.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- ImmutableList: immutable read contract
- PersistentList: update returns new version with shared nodes
- structural sharing: only changed path allocates
- builder: batch mutation then persistent result
- Compose: docs say compiler supports Kotlinx Immutable Collections and normal List is unstable
- alpha caveat: README has alpha badge, verify release notes
- stability: elements must also obey immutable/stable contracts
- Compose rationale: stable immutable inputs enable skipping recomposition

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| ImmutableList | immutable read contract |
| PersistentList | update returns new version with shared nodes |
| structural sharing | only changed path allocates |
| builder | batch mutation then persistent result |
| Compose | docs say compiler supports Kotlinx Immutable Collections and normal List is unstable |
| alpha caveat | README has alpha badge, verify release notes |
| stability | elements must also obey immutable/stable contracts |
| Compose rationale | stable immutable inputs enable skipping recomposition |

### Example
```kotlin
@Immutable
data class FeedState(val cards: ImmutableList<Card> = persistentListOf())
fun FeedState.add(card: Card) = copy(cards = cards.add(card))
```
```mermaid
flowchart LR
  OldRoot --> SharedNode
  NewRoot --> SharedNode
  NewRoot --> ChangedPath
```

### ⚠️ Caveats & gotchas
- ImmutableList: this is where production bugs usually hide; test the boundary case.
- PersistentList: this is where production bugs usually hide; test the boundary case.
- structural sharing: this is where production bugs usually hide; test the boundary case.
- builder: this is where production bugs usually hide; test the boundary case.
- Compose: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://developer.android.com/develop/ui/compose/performance/stability/fix>
- <https://github.com/Kotlin/kotlinx.collections.immutable>

---

## Arrays and primitive arrays

### In one line
**`IntArray` is primitive storage; `Array<Int>` is boxed reference storage.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- IntArray: JVM int[] compact and fast
- Array<Int>: Integer[] references and boxing
- arrayOfNulls: nullable reference array
- covariance hazard: Java arrays can fail with ArrayStoreException
- conversions: toList boxes/copies
- Android hot paths: pixels, audio, sensors, crypto, native buffers
- mutability: arrays fixed-size but elements mutable

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| IntArray | JVM int[] compact and fast |
| Array<Int> | Integer[] references and boxing |
| arrayOfNulls | nullable reference array |
| covariance hazard | Java arrays can fail with ArrayStoreException |
| conversions | toList boxes/copies |
| Android hot paths | pixels, audio, sensors, crypto, native buffers |
| mutability | arrays fixed-size but elements mutable |

### Example
```kotlin
val pixels: IntArray = IntArray(width * height)
val boxed: Array<Int> = Array(width * height) { 0 } // boxed Int references
```

### ⚠️ Caveats & gotchas
- IntArray: this is where production bugs usually hide; test the boundary case.
- Array<Int>: this is where production bugs usually hide; test the boundary case.
- arrayOfNulls: this is where production bugs usually hide; test the boundary case.
- covariance hazard: this is where production bugs usually hide; test the boundary case.
- conversions: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/docs/arrays.html>
- <https://developer.android.com/topic/performance/memory-overview>

---

## Strings and text

### In one line
**Strings are immutable UTF-16 values; efficient Android text means builders, cached Regex, CharSequence, and correct Locale.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- interning: literals shared by class loader
- StringBuilder/buildString: repeated append without intermediate strings
- templates: compile to builder/concat mechanisms
- Regex: compile once and cache
- trimIndent/trimMargin: process multiline text
- split/joinToString: allocate lists/strings
- String.format: locale-aware and heavier
- CharSequence: String, Spannable, Editable
- Turkish-i: use Locale.ROOT for protocol casing

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| interning | literals shared by class loader |
| StringBuilder/buildString | repeated append without intermediate strings |
| templates | compile to builder/concat mechanisms |
| Regex | compile once and cache |
| trimIndent/trimMargin | process multiline text |
| split/joinToString | allocate lists/strings |
| String.format | locale-aware and heavier |
| CharSequence | String, Spannable, Editable |
| Turkish-i | use Locale.ROOT for protocol casing |

### Example
```kotlin
private val USER_RE = Regex("^[a-zA-Z0-9_]{3,20}$")
fun key(raw: String) = raw.trim().lowercase(Locale.ROOT)
val msg = buildString { append("Hi "); append(name) }
```

### ⚠️ Caveats & gotchas
- interning: this is where production bugs usually hide; test the boundary case.
- StringBuilder/buildString: this is where production bugs usually hide; test the boundary case.
- templates: this is where production bugs usually hide; test the boundary case.
- Regex: this is where production bugs usually hide; test the boundary case.
- trimIndent/trimMargin: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/docs/strings.html>
- <https://developer.android.com/reference/java/lang/CharSequence>

---

## Equality

### In one line
**`==` calls equals, `===` checks identity, and hashCode is not a stable persistent identifier.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- ==: null-safe structural equality
- ===: reference identity
- data class arrays: ByteArray equals by reference
- equals/hashCode contract: equal objects need equal hash
- mutable keys: changing key field breaks HashMap
- process stability: hashCode may differ across process/version
- Compose/diffing: equality correctness drives UI updates
- persist IDs: use durable domain IDs, never hashCode alone

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| == | null-safe structural equality |
| === | reference identity |
| data class arrays | ByteArray equals by reference |
| equals/hashCode contract | equal objects need equal hash |
| mutable keys | changing key field breaks HashMap |
| process stability | hashCode may differ across process/version |
| Compose/diffing | equality correctness drives UI updates |
| persist IDs | use durable domain IDs, never hashCode alone |

### Example
```kotlin
data class Photo(val bytes: ByteArray)
println(Photo(byteArrayOf(1)) == Photo(byteArrayOf(1))) // false
```

### ⚠️ Caveats & gotchas
- ==: this is where production bugs usually hide; test the boundary case.
- ===: this is where production bugs usually hide; test the boundary case.
- data class arrays: this is where production bugs usually hide; test the boundary case.
- equals/hashCode contract: this is where production bugs usually hide; test the boundary case.
- mutable keys: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/docs/equality.html>
- <https://docs.oracle.com/javase/8/docs/api/java/lang/Object.html#hashCode-->

---

## Numbers

### In one line
**Kotlin numeric primitives overflow like JVM primitives; money needs minor-unit Long or BigDecimal, never Double.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- overflow: Int wraps two-complement by default
- checked math: Math.addExact when needed
- UInt: unsigned interpretation for protocols/bit domains
- floating point: binary precision cannot represent decimal money
- BigDecimal: construct from String/minor units
- toIntOrNull: safe parsing
- kotlin.math vs Math: idiomatic wrappers plus Java interop
- Android storage: parcel/db columns should match numeric range

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| overflow | Int wraps two-complement by default |
| checked math | Math.addExact when needed |
| UInt | unsigned interpretation for protocols/bit domains |
| floating point | binary precision cannot represent decimal money |
| BigDecimal | construct from String/minor units |
| toIntOrNull | safe parsing |
| kotlin.math vs Math | idiomatic wrappers plus Java interop |
| Android storage | parcel/db columns should match numeric range |

### Example
```kotlin
@JvmInline value class MoneyMinor(val cents: Long)
val count = input.toIntOrNull() ?: error("bad int")
val overflow = Int.MAX_VALUE + 1 // wraps
```

### ⚠️ Caveats & gotchas
- overflow: this is where production bugs usually hide; test the boundary case.
- checked math: this is where production bugs usually hide; test the boundary case.
- UInt: this is where production bugs usually hide; test the boundary case.
- floating point: this is where production bugs usually hide; test the boundary case.
- BigDecimal: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/docs/numbers.html>
- <https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.text/to-int-or-null.html>

---

## Ranges and progressions

### In one line
**Ranges store start/end/step, not all values; use inclusive and open-ended forms deliberately.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- ..: inclusive range
- `..<`: open-ended range
- until: excludes upper bound
- downTo: descending progression
- step: positive step value
- in: calls contains
- loop lowering: primitive progressions compile efficiently
- off-by-one: `0..size` is wrong for indices
- custom contains: can hide cost if abused

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| .. | inclusive range |
| `..<` | open-ended range |
| until | excludes upper bound |
| downTo | descending progression |
| step | positive step value |
| in | calls contains |
| loop lowering | primitive progressions compile efficiently |
| off-by-one | `0..size` is wrong for indices |
| custom contains | can hide cost if abused |

### Example
```kotlin
for (i in 0..<items.size) bind(items[i])
if (percent in 0..100) save(percent)
```

### ⚠️ Caveats & gotchas
- ..: this is where production bugs usually hide; test the boundary case.
- `..<`: this is where production bugs usually hide; test the boundary case.
- until: this is where production bugs usually hide; test the boundary case.
- downTo: this is where production bugs usually hide; test the boundary case.
- step: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/docs/ranges.html>
- <https://kotlinlang.org/docs/operator-overloading.html#in-operator>

---

## Result and runCatching

### In one line
**`Result` is a value-class carrier for local success/failure, but sealed errors fit domain decisions better.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- Result internals: success value or failure wrapper
- runCatching: catches Throwable including CancellationException
- API positions: Kotlin supports common use but Java interop is awkward
- sealed errors: exhaustive UI/product decisions
- map/recover: inline transformations
- cancellation trap: rethrow in suspend paths
- decision table: Result for low-level wrapping, sealed for domain outcomes
- Android UI: never show raw Throwable messages as product copy

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| Result internals | success value or failure wrapper |
| runCatching | catches Throwable including CancellationException |
| API positions | Kotlin supports common use but Java interop is awkward |
| sealed errors | exhaustive UI/product decisions |
| map/recover | inline transformations |
| cancellation trap | rethrow in suspend paths |
| decision table | Result for low-level wrapping, sealed for domain outcomes |
| Android UI | never show raw Throwable messages as product copy |

### Example
```kotlin
suspend fun safe(): Result<User> = try {
    Result.success(api.user())
} catch (e: CancellationException) {
    throw e
} catch (t: Throwable) {
    Result.failure(t)
}
```

### ⚠️ Caveats & gotchas
- Result internals: this is where production bugs usually hide; test the boundary case.
- runCatching: this is where production bugs usually hide; test the boundary case.
- API positions: this is where production bugs usually hide; test the boundary case.
- sealed errors: this is where production bugs usually hide; test the boundary case.
- map/recover: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-result/>
- <https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/run-catching.html>
- <https://kotlinlang.org/docs/cancellation-and-timeouts.html>

---

## kotlin.time and Android clocks

### In one line
**Use monotonic time for elapsed duration and wall clock for human timestamps.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- Duration: value class encoded in Long
- measureTime: monotonic measurement
- TimeSource.Monotonic: elapsed intervals
- System.nanoTime: monotonic arbitrary origin
- elapsedRealtime: Android elapsed time including deep sleep
- currentTimeMillis: wall clock and can jump
- mapping: timeouts use elapsedRealtime, benchmarks use nanoTime/TimeSource, timestamps use Instant/wall clock
- bug source: subtracting currentTimeMillis for timeouts

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| Duration | value class encoded in Long |
| measureTime | monotonic measurement |
| TimeSource.Monotonic | elapsed intervals |
| System.nanoTime | monotonic arbitrary origin |
| elapsedRealtime | Android elapsed time including deep sleep |
| currentTimeMillis | wall clock and can jump |
| mapping | timeouts use elapsedRealtime, benchmarks use nanoTime/TimeSource, timestamps use Instant/wall clock |
| bug source | subtracting currentTimeMillis for timeouts |

### Example
```kotlin
val took = measureTime { repository.refresh() }
val start = SystemClock.elapsedRealtime()
val expired = SystemClock.elapsedRealtime() - start > timeoutMs
```

### ⚠️ Caveats & gotchas
- Duration: this is where production bugs usually hide; test the boundary case.
- measureTime: this is where production bugs usually hide; test the boundary case.
- TimeSource.Monotonic: this is where production bugs usually hide; test the boundary case.
- System.nanoTime: this is where production bugs usually hide; test the boundary case.
- elapsedRealtime: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/docs/time-measurement.html>
- <https://developer.android.com/reference/android/os/SystemClock>

---

## Dates, desugaring and kotlinx-datetime

### In one line
**Use java.time with core library desugaring for Android JVM apps and kotlinx-datetime for KMP.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- desugar: D8/R8 bytecode transformation plus bundled desugar_jdk_libs implementations
- java.time: immutable Instant, LocalDate, ZonedDateTime
- kotlinx-datetime: multiplatform API
- Calendar/SimpleDateFormat: mutable and SimpleDateFormat not thread-safe
- time zones: ZoneId rules required
- DST: gaps/overlaps make local scheduling hard
- storage: distinguish instant vs local recurring event
- desugaring specifics: API calls rewritten to app-bundled library on older devices

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| desugar | D8/R8 bytecode transformation plus bundled desugar_jdk_libs implementations |
| java.time | immutable Instant, LocalDate, ZonedDateTime |
| kotlinx-datetime | multiplatform API |
| Calendar/SimpleDateFormat | mutable and SimpleDateFormat not thread-safe |
| time zones | ZoneId rules required |
| DST | gaps/overlaps make local scheduling hard |
| storage | distinguish instant vs local recurring event |
| desugaring specifics | API calls rewritten to app-bundled library on older devices |

### Example
```kotlin
android { compileOptions { isCoreLibraryDesugaringEnabled = true } }
val date = Instant.now().atZone(ZoneId.of("Asia/Kolkata")).toLocalDate()
```

### ⚠️ Caveats & gotchas
- desugar: this is where production bugs usually hide; test the boundary case.
- java.time: this is where production bugs usually hide; test the boundary case.
- kotlinx-datetime: this is where production bugs usually hide; test the boundary case.
- Calendar/SimpleDateFormat: this is where production bugs usually hide; test the boundary case.
- time zones: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://developer.android.com/studio/write/java8-support>
- <https://developer.android.com/studio/write/java8-support-table>
- <https://github.com/Kotlin/kotlinx-datetime>

---

## Concurrency primitives and JMM basics

### In one line
**Visibility, atomicity and happens-before still matter under coroutines and Android callbacks.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- @Volatile: visibility not compound atomicity
- synchronized: monitor mutual exclusion and happens-before
- AtomicInteger/Reference: CAS atomic ops
- ConcurrentHashMap: concurrent structure not value safety
- CopyOnWriteArrayList: many readers few writers
- ThreadLocal: per-thread values and pool leaks
- atomicfu: multiplatform atomics
- JMM: reorderings legal without happens-before
- ch03 link: coroutine-native Mutex, StateFlow, channels build on these realities

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| @Volatile | visibility not compound atomicity |
| synchronized | monitor mutual exclusion and happens-before |
| AtomicInteger/Reference | CAS atomic ops |
| ConcurrentHashMap | concurrent structure not value safety |
| CopyOnWriteArrayList | many readers few writers |
| ThreadLocal | per-thread values and pool leaks |
| atomicfu | multiplatform atomics |
| JMM | reorderings legal without happens-before |
| ch03 link | coroutine-native Mutex, StateFlow, channels build on these realities |

### Example
```kotlin
@Volatile private var token: String? = null
private val count = AtomicInteger(0)
fun increment(): Int = count.incrementAndGet()
```

### ⚠️ Caveats & gotchas
- @Volatile: this is where production bugs usually hide; test the boundary case.
- synchronized: this is where production bugs usually hide; test the boundary case.
- AtomicInteger/Reference: this is where production bugs usually hide; test the boundary case.
- ConcurrentHashMap: this is where production bugs usually hide; test the boundary case.
- CopyOnWriteArrayList: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html>
- <https://developer.android.com/topic/performance/threads>
- <https://github.com/Kotlin/kotlinx-atomicfu>

---

## I/O and Okio

### In one line
**Close resources with `use`, prefer Okio for efficient buffered I/O, and treat Uri as Android storage boundary.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- use: inline try/finally close for Closeable
- Okio Buffer: segmented buffer and segment pool
- Source/Sink: composable streaming abstractions
- File: app/private filesystem paths
- Uri: content/document/media/cloud provider handles
- ParcelFileDescriptor: Linux FD crossing Binder
- scoped storage: do not convert arbitrary Uri to path
- main thread: blocking I/O causes jank/ANR

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| use | inline try/finally close for Closeable |
| Okio Buffer | segmented buffer and segment pool |
| Source/Sink | composable streaming abstractions |
| File | app/private filesystem paths |
| Uri | content/document/media/cloud provider handles |
| ParcelFileDescriptor | Linux FD crossing Binder |
| scoped storage | do not convert arbitrary Uri to path |
| main thread | blocking I/O causes jank/ANR |

### Example
```kotlin
resolver.openInputStream(uri)?.source()?.buffer().use { source ->
    requireNotNull(source) { "Cannot open $uri" }
    sink.writeAll(source)
}
```

### ⚠️ Caveats & gotchas
- use: this is where production bugs usually hide; test the boundary case.
- Okio Buffer: this is where production bugs usually hide; test the boundary case.
- Source/Sink: this is where production bugs usually hide; test the boundary case.
- File: this is where production bugs usually hide; test the boundary case.
- Uri: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.io/use.html>
- <https://square.github.io/okio/>
- <https://developer.android.com/training/data-storage/shared/documents-files>

---

## Misc high-value APIs

### In one line
**Small stdlib APIs are powerful but need precise semantics in production Android code.**

### The problem it solves
- It turns everyday Kotlin APIs into explicit engineering trade-offs instead of style preferences.
- It prevents small allocation, mutability, time, parsing, and I/O mistakes from becoming Android jank or data bugs.
- It gives code reviews a shared vocabulary for hidden costs and edge cases.
- It focuses on production failure modes rather than beginner syntax.

### Why it was designed this way
- Kotlin stdlib is intentionally thin over JVM/Android primitives, so it inherits their strengths and traps.
- Readable APIs are favored, but they do not hide allocation, boxing, copying, or blocking work.
- Android memory pressure and frame deadlines make small APIs relevant in hot paths.
- Compatibility with Java collections, time APIs, and I/O explains many edge cases.

### 🏗️ How it works internally
- typealias: no new type, only nickname
- buildList/buildMap/buildString: temporary builders
- require/check/error: IllegalArgumentException, IllegalStateException, Nothing
- assert: off by default on Android/JVM unless enabled
- lazy modes: synchronized/publication/none
- takeIf/takeUnless: receiver or null
- repeat: indexed loop helper
- TODO: throws NotImplementedError and returns Nothing
- comparators: compareBy/thenBy allocate if rebuilt
- random/UUID: random and string formatting cost

### Mechanics / cost table
| Mechanic | Android production meaning |
|---|---|
| typealias | no new type, only nickname |
| buildList/buildMap/buildString | temporary builders |
| require/check/error | IllegalArgumentException, IllegalStateException, Nothing |
| assert | off by default on Android/JVM unless enabled |
| lazy modes | synchronized/publication/none |
| takeIf/takeUnless | receiver or null |
| repeat | indexed loop helper |
| TODO | throws NotImplementedError and returns Nothing |
| comparators | compareBy/thenBy allocate if rebuilt |
| random/UUID | random and string formatting cost |

### Example
```kotlin
typealias UserName = String // not type safe
@JvmInline value class UserId(val raw: String)
val port = input.toIntOrNull()?.takeIf { it in 1..65535 } ?: error("bad port")
```

### ⚠️ Caveats & gotchas
- typealias: this is where production bugs usually hide; test the boundary case.
- buildList/buildMap/buildString: this is where production bugs usually hide; test the boundary case.
- require/check/error: this is where production bugs usually hide; test the boundary case.
- assert: this is where production bugs usually hide; test the boundary case.
- lazy modes: this is where production bugs usually hide; test the boundary case.
- Debug observations are not enough for performance claims; use release builds.
- A read-only or fluent API is not automatically immutable, lazy, non-blocking, or allocation-free.

### 🧠 Misconceptions
- “Stdlib means free.” Many APIs allocate collections, boxes, regex state, comparators, windows, strings, or descriptors.
- “Readable means correct.” Locale, time zone, mutability, and cancellation bugs can be very readable.
- “Android will optimize it.” R8 and ART optimize analyzable code, not wrong models.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Concise and consistent | Hidden cost unless you know the API |
| Excellent for non-hot app logic | Can allocate or block in UI paths |
| Interops with Java/Android libraries | Inherits JVM traps |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use in clear non-hot code | Avoid in bind, draw, or recomposition without profiling |
| Use explicit loops, primitive arrays, persistent collections, or platform APIs when needed | Avoid cargo-cult micro-optimizing cold paths |
| Test empty, duplicate, overflow, DST, Turkish locale, and cancellation edges | Avoid happy-path-only examples |

### 🔍 How to observe it
- Android Studio Memory Profiler allocation recording.
- Perfetto/Macrobenchmark for startup, frame, and blocking work.
- Unit tests for edge cases plus release builds for R8/desugaring behavior.

### 📚 References
- <https://kotlinlang.org/docs/type-aliases.html>
- <https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/require.html>
- <https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-lazy-thread-safety-mode/>

---

---

## Collections internals: ArrayList, HashMap, LinkedHashMap and listOf()

### In one line
**Kotlin collections on Android are mostly JVM/Android collection implementations behind Kotlin interfaces; the concrete backing class determines memory, iteration order, growth, and mutation cost.**

### The problem it solves
- Kotlin gives you a safer read-only API surface without forcing a brand-new collection runtime.
- Android code can interoperate with Java, framework APIs, Room, Retrofit, Moshi, and Compose without adapters everywhere.
- The cost is that a simple `List<T>` type hides whether the runtime object is empty singleton, singleton list, `ArrayList`, persistent list, or a mutable Java list.

### Why it was designed this way
- **Fragmentation & compatibility:** Kotlin/JVM must work with decades of Java collection APIs.
- **Memory pressure:** stdlib uses tiny optimized implementations for empty/singleton collections instead of always allocating `ArrayList`.
- **Frame deadline:** `ArrayList` gives cache-friendly indexed iteration; `HashMap` gives average O(1) lookup; `LinkedHashMap` gives predictable order.

### 🏗️ How it works internally
- `ArrayList` stores elements in a backing object array plus a `size` field. Appends are amortized O(1): most appends write into free capacity; occasional appends allocate a larger array and copy existing elements.
- On the JDK/ART collection implementation, growth is commonly around **1.5×** old capacity for `ArrayList`, but treat the exact factor as implementation detail.
- `HashMap` stores an array of buckets. Each bucket points to a `Node` chain containing key, value, hash, and next pointer.
- When many keys collide in one bucket, modern Java `HashMap` can treeify that bucket into a red-black tree after thresholds are met, improving worst-case lookup from O(n) toward O(log n). On Android, exact behavior depends on runtime/API implementation; do not rely on treeification for normal app design.
- `LinkedHashMap` adds before/after links across entries. In insertion-order mode it remembers insert order; in access-order mode reads move entries, enabling LRU-style caches.
- Kotlin `listOf()` may return specialized empty/singleton implementations for 0 or 1 elements; larger lists are usually backed by an array/list implementation. The API promise is read-only, not a specific class.
- Kotlin's `EmptyList` is a singleton and allocation-free at call sites after class initialization; singleton lists avoid an array for the common one-element case.
- `Map.Entry` from iterators is a view into map state. Some implementations can reuse or invalidate entry objects during iteration; copy key/value if you need a durable snapshot.

### Example
```kotlin
// ❌ Leaks mutation through a read-only type.
private val mutableRows = ArrayList<Row>()
val rows: List<Row> = mutableRows

// ✅ Snapshot when publishing state.
fun publishRows(): List<Row> = mutableRows.toList()

// ✅ Access-order LinkedHashMap for a tiny LRU cache.
val cache = object : LinkedHashMap<String, Bitmap>(16, 0.75f, true) {
    override fun removeEldestEntry(eldest: MutableMap.MutableEntry<String, Bitmap>): Boolean =
        size > 32
}
```

### ⚠️ Caveats & gotchas
- `toList()` is shallow. If `Row` contains mutable fields, the snapshot still observes those inner mutations.
- Pre-sizing an `ArrayList` avoids repeated growth copies when you know the final size.
- `HashMap` iteration order is not API-stable; if order matters, use `LinkedHashMap` or a sorted structure.
- `LinkedHashMap` in access-order mode (constructed as `LinkedHashMap(16, 0.75f, true)` — Kotlin does not support named-argument form for Java constructors) mutates order on read. That means a `get()` is structurally meaningful and can matter for concurrent iteration.
- `listOf()` return classes are implementation details. Never branch on concrete class names.

### 🧠 Misconceptions
- "`List` means immutable." It is a **read-only interface** — the interface exposes no mutating methods, but the backing object may still be a mutable `ArrayList` whose contents can change through another reference. For a true immutability guarantee, snapshot with `toList()` or use a persistent immutable collection.
- “`ArrayList.add` is always O(1).” It is amortized O(1); growth points allocate and copy.
- “`HashMap` has one object.” It has the table plus per-entry nodes, and boxed keys/values when primitives are used through generics.
- “`LinkedHashMap` is only for insertion order.” Access-order mode is the basis of many LRU caches.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| `ArrayList` is compact and cache-friendly for indexed iteration | Growth copies can appear as allocation spikes |
| `HashMap` gives average O(1) lookup | Per-entry `Node` objects and boxed primitive keys cost memory |
| `LinkedHashMap` gives deterministic order | Extra links increase per-entry memory |
| `listOf()` optimizes empty/singleton cases | Concrete implementation is not contractual |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use `ArrayList(capacity)` when building a known-size list | Avoid repeated appends to default lists in hot paths when size is known |
| Use `LinkedHashMap` when order is part of behavior | Avoid `HashMap` when order-sensitive tests or UI depend on iteration order |
| Use `Map.Entry` only inside the iteration unless docs guarantee stability | Copy `entry.key` and `entry.value` for durable snapshots |
| Use persistent immutable collections for shared Compose state | Avoid assuming `List` gives Compose immutability guarantees |

### 🔍 How to observe it
- In debugger, inspect `list::class.java.name` for learning, but do not depend on it.
- Use Memory Profiler to compare `ArrayList` growth spikes with and without pre-sizing.
- Use heap dumps to see `HashMap$Node` objects and boxed `Integer` keys.
- Add tests that mutate the original backing collection after publishing a `List` to catch leaked mutability.

### 📚 References
- <https://kotlinlang.org/docs/collections-overview.html>
- <https://developer.android.com/topic/performance/memory-overview>
- <https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html>
- <https://docs.oracle.com/javase/8/docs/api/java/util/HashMap.html>
- <https://docs.oracle.com/javase/8/docs/api/java/util/LinkedHashMap.html>

---

## Exhaustive collection operator allocation table

### In one line
**Eager `Iterable` operators favor clarity and immediate results; each materializing stage usually allocates a fresh collection.**

### The problem it solves
- Kotlin makes transformations readable, but Android hot paths need allocation visibility.
- Teams need to know which calls short-circuit, which allocate maps/lists/sets, and which throw on empty input.
- Without a cost model, a harmless-looking pipeline can add GC pressure during scrolling or recomposition.

### Why it was designed this way
- Eager operators are predictable: after a call returns, you own a concrete result independent of the source iterator.
- Inline operator bodies reduce lambda overhead, but they intentionally do not promise stream fusion.
- Laziness is available through `Sequence`; asynchronous streams are `Flow` territory in [03 · Coroutines & Flow](03-coroutines-and-flow.md).

### 🏗️ How it works internally
| Operator | Main allocation | Passes | Short-circuits? | Production note |
|---|---:|---:|---:|---|
| `map` | `ArrayList<R>` | 1 | ❌ | Often pre-sizes from collection size |
| `mapNotNull` | `ArrayList<R>` | 1 | ❌ | Filters and maps in one pass |
| `filter` | `ArrayList<T>` | 1 | ❌ | Unknown output size, append growth possible |
| `filterNotNull` | `ArrayList<T>` | 1 | ❌ | Common platform-type cleanup |
| `flatMap` | `ArrayList<R>` plus inner iterables | many | ❌ | Can explode output size |
| `fold` | accumulator only | 1 | ❌ | Allocation depends on accumulator type |
| `reduce` | accumulator only | 1 | ❌ | Throws on empty input |
| `groupBy` | `LinkedHashMap<K, MutableList<V>>` | 1 | ❌ | Map plus one list per key |
| `associateBy` | `LinkedHashMap<K,V>` | 1 | ❌ | Later duplicate key wins |
| `associateWith` | `LinkedHashMap<T,V>` | 1 | ❌ | Stores original item as key |
| `partition` | two `ArrayList`s | 1 | ❌ | Better than two filters when both sides needed |
| `chunked` | list of lists | 1 | ❌ | Window lists allocate |
| `windowed` | list of windows | 1 | ❌ | High allocation for sliding windows |
| `zip` | `ArrayList<Pair<A,B>>` or transform list | 1 | stops at shorter | Pair overload allocates Pair objects |
| `distinct` | `LinkedHashSet`, then result list | 1 | ❌ | Preserves encounter order via `LinkedHashSet` (Kotlin 2.x impl); `distinctBy` uses `HashSet` + `ArrayList` |
| `distinctBy` | `HashSet<K>` + `ArrayList<T>` | 1 | ❌ | Key extraction per element |
| `sorted` / `sortedBy` | copied mutable list/array | O(n log n) | ❌ | Sort copy, not in-place source mutation |
| `sumOf` | accumulator | 1 | ❌ | `BigDecimal`/`BigInteger` variants allocate |
| `any` | none | ≤1 pass | ✅ | Prefer over `filter { }.isNotEmpty()` |
| `all` | none | ≤1 pass | ✅ | Stops on first false |
| `none` | none | ≤1 pass | ✅ | Stops on first true |
| `first` | none | ≤1 pass | ✅ | Throws if missing |
| `firstOrNull` | none | ≤1 pass | ✅ | Models absence safely |
| `last` with predicate | none | up to 1 pass | partially | May scan all |
| `count` with predicate | none | 1 | ❌ | Prefer SQL/count source for huge data |

### Example
```kotlin
// ❌ Four materializing stages on Iterable.
val visibleNames = users
    .filter { it.visible }          // 1: ArrayList<User>
    .map { it.name.trim() }         // 2: ArrayList<String>
    .filter { it.isNotEmpty() }     // 3: ArrayList<String>
    .sortedBy { it.lowercase() }    // 4: copied mutable list for sort

// 🟠 Lazy fix: removes intermediate lists, but adds iterator-chain dispatch.
val visibleNamesLazy = users.asSequence()
    .filter { it.visible }
    .map { it.name.trim() }
    .filter { it.isNotEmpty() }
    .sortedBy { it.lowercase() }    // terminal-ish sort still materializes
    .toList()

// ✅ Hot-path fix: explicit fused loop, then one sort.
val fused = ArrayList<String>(users.size)
for (user in users) {
    if (!user.visible) continue
    val name = user.name.trim()
    if (name.isNotEmpty()) fused += name
}
fused.sortBy { it.lowercase() }
```

### Measured-style comparison
| Input shape | Eager chain | Sequence | Fused loop |
|---|---|---|---|
| 20 items, cold settings screen | Usually clearest and fast enough | Often slower from dispatch overhead | Overkill |
| 5,000 items, 4 transforms | Multiple intermediate lists | Often fewer allocations | Usually fastest but verbose |
| `firstOrNull` after filters | Allocates if written as `filter().firstOrNull()` | Pulls until first match | Fast and explicit |
| `sortedBy` at end | Must materialize for sorting | Still materializes for sorting | One mutable result plus sort |

### ⚠️ Caveats & gotchas
- `asSequence()` is not magic fusion for stateful terminal operations like sorting/grouping.
- `groupBy` and `windowed` are allocation-heavy by design; prefer database/query-side aggregation for large persisted data.
- `reduce` on empty input is a production crash waiting to happen unless emptiness is impossible and tested.
- `associateBy` silently overwrites duplicates; use `groupBy` or explicit duplicate checks when duplicates are bugs.

### 🧠 Misconceptions
- “One line means one pass.” A chain is often multiple passes plus multiple outputs.
- “Inline means no allocation.” Inline can remove lambda objects; result collections remain.
- “Sequence is always the fix.” For small data, sequence overhead can exceed saved allocation.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Eager operators are readable and deterministic | Materializing chains allocate intermediate collections |
| Sequence reduces intermediate collections | Iterator/lambda dispatch overhead can dominate small inputs |
| Fused loops are fastest in hot paths | More verbose and easier to get wrong |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use eager chains for small non-hot transformations | Avoid them in per-frame/per-bind paths without profiling |
| Use `any`, `none`, `firstOrNull` for short-circuit queries | Avoid `filter { }.isNotEmpty()` |
| Use sequences for large lazy pipelines | Avoid sequences for tiny lists by default |
| Use fused loops for measured hotspots | Avoid rewriting clear code before measurement |

### 🔍 How to observe it
- Run allocation recording and look for `ArrayList`, `LinkedHashMap`, `HashSet`, and `Pair` bursts.
- Benchmark eager vs sequence vs fused loop with realistic item counts in release builds.
- Use heap dumps after repeated scroll/recompose paths to find avoidable temporary collections.

### 📚 References
- <https://kotlinlang.org/docs/collection-operations.html>
- <https://kotlinlang.org/docs/sequences.html>
- <https://developer.android.com/topic/performance/memory-overview>
---

## Sequences internals: iterator chains, constrainOnce and stateful operations

### In one line
**A `Sequence` is a synchronous pull pipeline: terminal operations ask the last iterator for one item, which asks upstream iterators until a value emerges or the source ends.**

### The problem it solves
- Eager collection chains allocate intermediate lists even when the final operation needs only one element.
- Some sources are naturally unbounded or expensive to compute up front.
- Android repositories and parsers often need lazy CPU transformations without coroutine `Flow` semantics.

### Why it was designed this way
- **Memory pressure:** laziness avoids materializing every intermediate result.
- **Simplicity:** unlike `Flow`, `Sequence` stays synchronous and does not require suspension, dispatchers, or cancellation machinery.
- **Compatibility:** it works over ordinary `Iterator`/`Iterable` sources.

### 🏗️ How it works internally
- `asSequence()` wraps an `Iterable` so a terminal operation can request an iterator later.
- Stateless intermediate operations (`map`, `filter`) create wrapper sequences that hold an upstream sequence and a lambda.
- A terminal operation (`toList`, `firstOrNull`, `sumOf`) pulls values through nested iterators.
- Small collections can be slower because every element crosses multiple iterator objects and virtual `hasNext`/`next` calls. The JIT/R8 cannot always inline across the whole chain, especially through polymorphic wrappers.
- Stateful intermediate operations (`distinct`, `sorted`, `chunked`, `windowed`) must keep memory: a set of seen keys, a sorted buffer, or window state.
- `constrainOnce()` wraps a sequence so a second iteration throws. This protects one-shot sources where repeating would be wrong or impossible.

### Example
```kotlin
val firstLargePng = files.asSequence()
    .filter { it.extension == "png" }      // stateless wrapper
    .map { decodeHeader(it) }              // stateless wrapper
    .firstOrNull { it.width > 2_000 }      // terminal short-circuits

val oneShot = generateSequence { reader.readLine() }.constrainOnce()
```

### ⚠️ Caveats & gotchas
- A sequence does not move work off the main thread. If the upstream blocks, the main thread still blocks.
- `sortedBy` on a sequence must read all elements before it can emit sorted output.
- `constrainOnce()` is a correctness tool, not a performance tool.
- Reusing a sequence variable can be misleading if the source is mutable and changes between terminal calls.

### 🧠 Misconceptions
- “Lazy means asynchronous.” `Sequence` is lazy but synchronous.
- “No intermediate lists means always faster.” Iterator-chain dispatch can dominate small lists.
- “Stateful sequence operations are memory-free.” They keep sets, buffers, or windows.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Avoids intermediate lists for stateless chains | More virtual dispatch per element |
| Supports infinite/generated sources | Not lifecycle-aware or cancellable like Flow |
| Short-circuits naturally | Stateful operations still buffer |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use for large pipelines with multiple stateless stages | Avoid for tiny lists where eager code is clearer and faster |
| Use for `firstOrNull`/`any` after expensive transforms | Avoid if a direct loop is clearer in a hot path |
| Use `Flow` for asynchronous database/network/UI streams | Avoid blocking I/O inside a sequence on the main thread |
| Use `constrainOnce()` for one-shot readers | Avoid iterating one-shot sequences twice in tests or logs |

### 🔍 How to observe it
- Add logging inside each stage to see one element flow through all stages before the next element.
- Allocation profiler: compare fewer `ArrayList`s with more iterator/wrapper objects.
- Benchmark small (10–50), medium (1k), and large (100k) inputs separately; the crossover point is workload-specific.

### 📚 References
- <https://kotlinlang.org/docs/sequences.html>
- <https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.sequences/constrain-once.html>

---

## ArrayMap and SparseArray internals

### In one line
**Android compact collections store keys, hashes, and values in arrays to reduce object count; they trade memory for binary-search and shifting costs.**

### The problem it solves
- `HashMap<Integer, X>` boxes integer keys and stores one node object per entry.
- Many Android framework/app maps are tiny: view IDs, state buckets, resource metadata, adapter view types.
- On low-memory devices, object count and GC pressure can matter more than theoretical O(1) lookup.

### Why it was designed this way
- **Memory pressure:** parallel primitive/object arrays avoid per-entry node allocations.
- **Cache locality:** arrays are dense and often faster for small N despite O(log n) lookup.
- **Android-specific workloads:** small maps are common inside UI/framework code.

### 🏗️ How it works internally
- `ArrayMap` stores an `int[]` of sorted hashes and an `Object[]` containing alternating keys and values.
- Lookup binary-searches the hash array, then scans adjacent equal-hash entries to compare keys.
- Insert finds the sorted position and shifts later hashes/key-values to make room.
- Remove shifts elements back and may shrink storage depending on implementation and size.
- AndroidX `SimpleArrayMap`/`ArrayMap` no longer maintains the old 4/8-element caches from earlier platform versions; any pooling behaviour is platform/version-specific. For better general performance on modern targets, AndroidX now recommends **`MutableScatterMap`** (open-addressing hash table, fewer allocations than `ArrayMap`).
- `SparseArray<E>` stores sorted `int[] keys` and `Object[] values`, avoiding `Integer` key boxing entirely.
- `SparseIntArray` avoids boxing both key and value for `int -> int` mappings.
- Java `Integer` boxing has a cache for values typically in `-128..127`; outside that range, boxing can allocate new `Integer` objects unless optimized. Even cached boxes are still references and generic-map entries still need nodes.

### Concrete memory comparison
| Shape | Per-entry objects | Primitive boxing | Lookup |
|---|---:|---:|---|
| `HashMap<Integer, X>` | `Node` per entry + table | `Integer` key, cached only for -128..127 | average O(1) |
| `SparseArray<X>` | no entry node | no key boxing | O(log n) binary search |
| `ArrayMap<Int, X>` | no entry node | key stored as object in object array | O(log n) hash search |
| `SparseIntArray` | no entry node | no key or value boxing | O(log n) |

### Example
```kotlin
// ✅ Compact int-key map for small Android lookup tables.
val viewTypeToLayout = SparseIntArray().apply {
    put(TYPE_HEADER, R.layout.row_header)
    put(TYPE_MESSAGE, R.layout.row_message)
}

// 🟠 Large, frequently-mutated index: HashMap may win.
val usersByRemoteId = HashMap<Int, User>(20_000)
```

### ⚠️ Caveats & gotchas
- Array shifting makes frequent middle insert/remove expensive as N grows.
- Do not rely on insertion order from `ArrayMap`; sorted hashes/keys are implementation details.
- `SparseArray` keys are sorted numeric keys, not insertion order.
- For new code on modern targets consider `MutableScatterMap` (AndroidX `collection` artifact) which uses open-addressing and avoids `ArrayMap`'s shifting cost.

### 🧠 Misconceptions
- “O(log n) means worse.” For tiny N, lower allocation and better locality can win.
- “SparseArray is obsolete in Kotlin.” Kotlin generics still box primitive keys in `Map<Int, T>`.
- “ArrayMap is a drop-in faster HashMap.” It is a memory-optimized small-map alternative.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Fewer objects and less boxing | Slower for large maps or heavy churn |
| Dense arrays improve locality | Insert/remove can shift arrays |
| Great for small Android framework-style maps | Android-specific API surface |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use `SparseArray`/`SparseIntArray` for small int-key maps | Avoid `HashMap<Int, T>` in tiny memory-sensitive maps |
| Use `ArrayMap` for small object-key maps | Avoid for huge indexes or high mutation rates |
| Use `HashMap` for large, frequently-mutated data | Avoid compact collections when algorithmic cost dominates |

### 🔍 How to observe it
- Heap dump: compare `HashMap$Node` and `Integer` counts against `SparseArray` arrays.
- Benchmark lookup/insert/remove by size: 4, 16, 64, 512, 10k.
- Inspect AndroidX collection sources when exact growth/cache policy matters.

### 📚 References
- <https://developer.android.com/reference/android/util/SparseArray>
- <https://developer.android.com/reference/androidx/collection/ArrayMap>
- <https://developer.android.com/topic/performance/memory-overview>
---

## kotlin.time Duration internals

### In one line
**`Duration` is a value class encoding a signed shifted payload plus a low-bit unit discriminator into one `Long`, giving unit-safe time arithmetic without ordinary object allocation.**

### The problem it solves
- Raw `Long` milliseconds lose units and invite bugs like passing seconds to a millis API.
- `java.time.Duration` is excellent but object-based; Kotlin wanted a lightweight multiplatform duration type.
- Android hot paths and metrics code benefit from unit safety without wrapper allocation.

### Why it was designed this way
- **Memory pressure:** value-class representation can pass one primitive-like value in direct usage.
- **Correctness:** APIs can say `Duration` instead of `Long`, making units explicit.
- **Multiplatform:** the same API works across JVM, Native, JS, and Android.

### 🏗️ How it works internally
- `Duration` is a Kotlin value class over a single `Long` representation.
- The representation uses a **signed shifted payload** (`rawValue shr 1` = magnitude) plus a low-bit unit discriminator (`0` = nanoseconds, `1` = milliseconds), plus special infinity encodings. Small durations use nanosecond precision; large ones fall back to millisecond range. Operations normalize and saturate according to `Duration` rules.
- Direct use can avoid allocation because the underlying value is passed like a primitive in many JVM positions.
- Boxing can still occur when a `Duration` is nullable, generic, stored in `Any`, reflected, or placed in generic collections.
- `measureTime` uses a monotonic time source and returns a `Duration`, separating elapsed time from wall-clock time.

### Example
```kotlin
val timeout: Duration = 750.milliseconds
val took: Duration = measureTime { repository.refresh() }

if (took > timeout) {
    Log.w("Refresh", "Slow refresh: $took")
}

// ❌ Unit ambiguity.
fun retryAfter(delay: Long) { /* millis? seconds? nanos? */ }

// ✅ Unit-safe.
fun retryAfter(delay: Duration) { /* convert at platform boundary */ }
```

### ⚠️ Caveats & gotchas
- `Duration` being a value class does not mean it never boxes; generic and nullable positions can box.
- Converting to whole milliseconds/nanoseconds can truncate or saturate; choose conversion deliberately.
- `Duration` measures an amount of time, not a calendar date or wall-clock timestamp.

### 🧠 Misconceptions
- “`Duration` is just a Long millis.” It carries encoded precision and unit-safe operations.
- “Value class means zero allocation everywhere.” Boxing rules still apply.
- “Duration can replace dates.” Dates need calendars, zones, and civil-time rules.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Unit-safe API surface | Must convert at Java/Android API boundaries |
| Allocation-free in many direct paths | Boxes in generic/nullable contexts |
| Works with monotonic measurement APIs | Not a timestamp or time-zone model |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use `Duration` for timeouts, intervals, retry delays, metrics | Avoid raw `Long` unless API boundary requires it |
| Use `measureTime` for elapsed code timing | Avoid wall-clock timestamps for durations |
| Use `Instant`/`LocalDate`/`ZonedDateTime` for dates | Avoid using Duration for calendar scheduling |

### 🔍 How to observe it
- Decompile direct and generic `Duration` usage to see value-class boxing boundaries.
- Benchmark conversion-heavy code only in release builds.
- Search code for raw `Long` parameters named `timeout`, `delay`, or `duration`.

### 📚 References
- <https://kotlinlang.org/docs/time-measurement.html>
- <https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.time/-duration/>

---

## Android clocks: currentTimeMillis, uptimeMillis and elapsedRealtime

### In one line
**Use wall clock for human time, uptime for Handler-style scheduling, and elapsed realtime for device-elapsed deadlines that must include deep sleep.**

### The problem it solves
- Android has multiple clocks because “time” means different things: civil timestamp, CPU-awake uptime, or elapsed time since boot including sleep.
- Wrong clock choices cause flaky timeouts, broken token expiry checks, delayed alarms, and impossible bug reports after NTP/user time changes.
- Testing time bugs is hard unless the clock choice is explicit.

### Why it was designed this way
- **Battery:** devices sleep; some timers should pause during deep sleep and others should not.
- **User control & networking:** wall clock can change due to user settings, network time, time zone, or daylight-saving rules.
- **Framework compatibility:** `Handler` and `AlarmManager` expose different time bases because they serve different scheduling needs.

### 🏗️ How it works internally
| Clock | Includes deep sleep? | Can jump? | Typical users | Wrong-choice bug |
|---|---:|---:|---|---|
| `System.currentTimeMillis()` | N/A wall time | ✅ user/NTP changes | timestamps, server expiry instants | timeout becomes negative/huge after clock change |
| `SystemClock.uptimeMillis()` | ❌ no | ❌ monotonic while awake | `Handler`, `MessageQueue`, UI delays | deadline pauses during deep sleep unexpectedly |
| `SystemClock.elapsedRealtime()` | ✅ yes | ❌ monotonic since boot | elapsed deadlines, `AlarmManager.ELAPSED_REALTIME` | using uptime makes background timeout too long |
| `System.nanoTime()` | platform monotonic | ❌ | short elapsed measurements | meaningless as timestamp |

- `Handler.postDelayed` and `MessageQueue` scheduling are based on uptime; deep sleep delays execution further.
- `AlarmManager` has wall-clock (`RTC`, `RTC_WAKEUP`) and elapsed-realtime (`ELAPSED_REALTIME`, `ELAPSED_REALTIME_WAKEUP`) alarm types.
- Time zone changes do not change `currentTimeMillis()` itself because it is UTC epoch millis, but they change local rendering and calendar interpretation.
- NTP/user clock changes do affect `currentTimeMillis()` and any duration computed by subtracting wall-clock values.

### Example
```kotlin
// ❌ Timeout breaks if wall clock changes.
val startedWall = System.currentTimeMillis()
fun expiredBad() = System.currentTimeMillis() - startedWall > 30_000

// ✅ Timeout includes deep sleep.
val startedElapsed = SystemClock.elapsedRealtime()
fun expired() = SystemClock.elapsedRealtime() - startedElapsed > 30_000

// ✅ UI post: Handler uses uptime semantics.
mainHandler.postDelayed({ showHint() }, 500)
```

### ⚠️ Caveats & gotchas
- Token expiration from a server timestamp is wall-clock/`Instant` logic, not elapsed realtime logic.
- Retry delay while the app is alive is usually elapsed duration; user-visible scheduled reminders need calendar/wall-clock semantics.
- `uptimeMillis` pauses in deep sleep, so it is wrong for “30 minutes since sync attempt even if device slept.”

### 🧠 Misconceptions
- “Millis are millis.” The time base matters more than the unit.
- “Time zone changes alter epoch millis.” They alter local interpretation, not the UTC instant.
- “Handler delays are real elapsed time.” They are based on uptime and can be extended by deep sleep.

### ✅❌ Pros & cons
| ✅ Clock choice | ❌ If misused |
|---|---|
| `currentTimeMillis` gives interoperable timestamps | Bad duration math after wall-clock jumps |
| `uptimeMillis` matches UI/message scheduling | Sleep pauses deadlines |
| `elapsedRealtime` is robust for elapsed deadlines | Not meaningful to users as a date |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use `currentTimeMillis`/`Instant` for persisted timestamps | Avoid for measuring elapsed time |
| Use `uptimeMillis` for UI loop scheduling that should pause in sleep | Avoid for network/cache deadlines across sleep |
| Use `elapsedRealtime` for timeouts, cooldowns, and alarms since boot | Avoid displaying it to users |
| Use `AlarmManager.RTC*` for wall-clock calendar alarms | Use `ELAPSED_REALTIME*` for elapsed alarms |

### 🔍 How to observe it
- Change device time manually and watch wall-clock timeout tests fail.
- Put emulator/device to sleep and compare uptime vs elapsed realtime deltas.
- Inspect `Handler` delayed messages in traces when debugging delayed UI work.

### 📚 References
- <https://developer.android.com/reference/android/os/SystemClock>
- <https://developer.android.com/reference/android/os/Handler>
- <https://developer.android.com/reference/android/app/AlarmManager>
---

## Core library desugaring internals

### In one line
**Core library desugaring lets older Android devices run selected newer Java APIs by rewriting bytecode to call a bundled backport library.**

### The problem it solves
- Android platform APIs are tied to OS versions, but apps need modern APIs like `java.time`, `java.util.function`, streams, and newer collection helpers on older devices.
- Raising `minSdk` just to use modern Java APIs is often unacceptable.
- Library dependencies may use newer Java APIs even when your app code does not.

### Why it was designed this way
- **Fragmentation:** the OS cannot be updated everywhere, so the build tool rewrites app bytecode.
- **Compatibility:** D8/R8 can transform class files before dexing, allowing calls to target bundled implementations.
- **Delivery trade-off:** your APK/AAB carries extra code rather than requiring the platform to provide it.

### 🏗️ How it works internally
- D8/R8 performs desugar transformations while converting JVM bytecode to dex.
- Language desugaring handles bytecode patterns for features such as lambdas/default interface methods where possible.
- **Core library desugaring** additionally rewrites calls to supported Java library APIs to implementations shipped in `desugar_jdk_libs`.
- The build includes a separate dex contribution from the desugar library. This increases app size and method count, though R8 can remove unused parts.
- Supported APIs include a subset of `java.time`, `java.util.stream`, `java.util.function`, newer `Collection`/`Map` helpers, optionals, and selected concurrent/atomic additions depending on AGP/desugar version.
- It does not magically provide every new JDK API or VM feature. Unsupported APIs such as some `MethodHandle` patterns still require newer minSdk or alternative libraries.

### Example
```kotlin
// build.gradle.kts
android {
    compileOptions {
        isCoreLibraryDesugaringEnabled = true
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
}

dependencies {
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:<check-latest>")
}

val tomorrow = LocalDate.now(ZoneId.of("Asia/Kolkata")).plusDays(1)
```

### ⚠️ Caveats & gotchas
- Desugaring has an APK/method-size cost; check release artifacts after enabling.
- Supported API lists are versioned. Do not assume every desktop JDK API exists on Android.
- Reflection/JNI/native code does not get the same source-level illusion as normal rewritten bytecode.
- Library dependencies can force desugaring needs even if app code avoids those APIs.

### 🧠 Misconceptions
- “Desugaring updates Android.” It rewrites and bundles app code; it does not change the OS.
- “If it compiles, every API level behaves identically.” Backports can have limitations; test old API devices.
- “Desugaring is free.” It adds code and build complexity.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Modern Java APIs on old devices | APK/method-size overhead |
| Avoids many legacy date/time APIs | Supported subset, not full JDK |
| Works through normal Gradle/D8 pipeline | Needs old-device testing |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use for `java.time` in Android apps below native API support | Avoid legacy `Calendar`/`SimpleDateFormat` for new code |
| Use when dependencies require supported Java 8+ APIs | Avoid unsupported JDK APIs unless minSdk allows them |
| Use release APK analysis after enabling | Avoid assuming no size impact |

### 🔍 How to observe it
- Inspect APK Analyzer for desugar library dex/classes.
- Run tests on the oldest supported API level.
- Check Android's official desugaring API support table before using a new Java API.

### 📚 References
- <https://developer.android.com/studio/write/java8-support>
- <https://developer.android.com/studio/write/java8-support-table>
- <https://github.com/google/desugar_jdk_libs>

---

## Okio internals: Buffer, Segment, Source, Sink and Timeout

### In one line
**Okio is a segmented buffered I/O layer: it moves ownership of 8 KiB segments instead of repeatedly copying byte arrays.**

### The problem it solves
- `java.io` streams are composable but easy to layer poorly, causing tiny reads/writes and extra copying.
- Network, file, and serialization libraries need a common efficient byte abstraction.
- Android apps need predictable allocation behavior for large responses, images, cache files, and uploads.

### Why it was designed this way
- **Memory pressure:** reuse fixed-size segments through a pool instead of allocating many byte arrays.
- **Performance:** moving segment ownership can be O(1), while copying bytes is O(n).
- **Library ecosystem:** OkHttp, Retrofit-adjacent stacks, and Moshi integrations benefit from one I/O substrate.

### 🏗️ How it works internally
- `Buffer` is a collection of linked `Segment` objects.
- A `Segment` holds an **8 KiB** byte array plus position/limit pointers and links to neighboring segments.
- `SegmentPool` recycles detached segments to reduce allocation churn.
- When writing from one buffer to another, Okio can move whole segments instead of copying bytes when segment ownership rules allow it.
- `Source` is a readable stream abstraction; `Sink` is a writable stream abstraction.
- `BufferedSource` and `BufferedSink` add buffering operations such as `readUtf8Line`, `readByteArray`, `writeUtf8`, and `emit`.
- `Timeout` and `AsyncTimeout` model operation deadlines and timeouts, which OkHttp uses around sockets and calls.
- OkHttp's request/response bodies are built on Okio sources and sinks, so understanding Okio explains much of OkHttp's efficiency.

### Example
```kotlin
fun copy(resolver: ContentResolver, uri: Uri, sink: BufferedSink) {
    resolver.openInputStream(uri)?.source()?.buffer().use { source ->
        requireNotNull(source) { "Cannot open $uri" }
        sink.writeAll(source) // streams through Okio buffers/segments
    }
}

val bodyText = response.body.source().use { it.readUtf8() }
```

### ⚠️ Caveats & gotchas
- `readUtf8()` on a huge body still materializes the whole string; streaming APIs only help if you use them incrementally.
- Segment pooling reduces allocation but does not make blocking I/O safe on the main thread.
- Do not hold buffers indefinitely if they retain large segment chains.
- Timeouts must be set at the correct layer; a timeout object existing does not enforce policy unless used by the source/sink/call.

### 🧠 Misconceptions
- “Okio is only for OkHttp.” It is a general-purpose I/O library.
- “Buffer means one giant byte array.” Okio buffers are segmented.
- “Pooling means no memory cost.” Pooled segments still occupy memory while retained by the pool.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Efficient segment movement and pooling | Extra abstraction if you only read tiny private files |
| Common substrate for OkHttp ecosystem | Blocking if used on main thread |
| Rich UTF-8/binary APIs | Whole-body reads can still allocate huge objects |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use Okio for network, cache, binary, and streaming I/O | Avoid for trivial one-line tiny file reads where stdlib is enough |
| Use `BufferedSource`/`BufferedSink` for incremental processing | Avoid `readByteArray`/`readUtf8` for unbounded inputs |
| Use timeouts for network/socket boundaries | Avoid assuming coroutine cancellation automatically closes every raw stream |

### 🔍 How to observe it
- Profile allocations during large copies; Okio should show fewer large byte-array copies than naïve loops.
- Inspect OkHttp response bodies: they expose Okio `BufferedSource`.
- Use StrictMode to catch accidental disk/network I/O on the main thread.

### 📚 References
- <https://square.github.io/okio/>
- <https://square.github.io/okhttp/>
- <https://developer.android.com/reference/android/os/StrictMode>
---

## Java Memory Model deep dive: happens-before, safe publication, DCL and CAS

### In one line
**Thread safety is not “the code looks sequential”; it is a set of happens-before edges that make writes visible and operations atomic enough for the invariant.**

### The problem it solves
- Android mixes main thread, binder threads, executors, coroutines, Room pools, WorkManager, and callbacks.
- Race bugs often appear only on specific devices, CPU loads, or release optimizations.
- Developers frequently confuse visibility, atomicity, ordering, and mutual exclusion.

### Why it was designed this way
- CPUs and compilers reorder work for speed unless synchronization constrains them.
- The Java Memory Model defines which reorderings are legal and which synchronization actions publish data safely.
- Android ART follows JVM memory semantics, so Kotlin/JVM code must respect the same rules.

### 🏗️ How it works internally
- A **happens-before** edge means writes before the edge become visible to reads after the edge.
- `synchronized` creates happens-before from monitor exit to a later monitor enter on the same lock.
- `volatile` creates happens-before from a write to a later read of the same volatile field.
- Thread start and join create happens-before edges: writes before `Thread.start()` are visible to the started thread; writes in a thread are visible after `join()` returns.
- Safe publication means an object reference is made visible only after construction is complete, through a volatile, lock, final field guarantee, class initialization, or thread-safe collection.
- Broken double-checked locking without `volatile` can publish a reference before constructor writes are visible to another thread.
- `AtomicReference.compareAndSet(expected, update)` uses CAS: update only if the current reference equals the expected reference atomically.
- CAS loops can suffer from **ABA**: value changes A → B → A, so CAS sees A and succeeds even though an intermediate change happened. Version stamps or `AtomicStampedReference` solve ABA when it matters.

### Example
```kotlin
// ❌ Broken: instance can be observed without fully visible constructor writes.
class BadSingleton private constructor() {
    companion object {
        private var instance: BadSingleton? = null
        fun get(): BadSingleton {
            if (instance == null) instance = BadSingleton()
            return instance!!
        }
    }
}

// ✅ Volatile + synchronized double-check, though Kotlin object is simpler.
class SafeSingleton private constructor() {
    companion object {
        @Volatile private var instance: SafeSingleton? = null
        fun get(): SafeSingleton = instance ?: synchronized(this) {
            instance ?: SafeSingleton().also { instance = it }
        }
    }
}

val current = AtomicReference<State>(State.Idle)
fun transition(expect: State, next: State): Boolean = current.compareAndSet(expect, next)
```

### ⚠️ Caveats & gotchas
- `@Volatile var count` does not make `count++` atomic; increment is read-modify-write.
- Locking on public objects, strings, or class objects can create accidental lock sharing.
- `ConcurrentHashMap` protects map structure, not invariants inside mutable values.
- CAS loops must handle retry, starvation, and ABA when identity can cycle.

### 🧠 Misconceptions
- “Coroutines remove data races.” Coroutines structure concurrency; shared mutable JVM state still needs synchronization.
- “Volatile makes an object thread-safe.” It publishes the reference/field, not all compound invariants.
- “If a race never reproduces in debug, it is fine.” Debug timing can hide release reorderings and races.

### ✅❌ Pros & cons
| ✅ Primitive | ❌ Cost / risk |
|---|---|
| `synchronized` is simple and strong | Blocking and deadlock risk |
| `volatile` is lightweight visibility | No compound atomicity |
| Atomics are lock-free for simple state | CAS loops and ABA complexity |
| Concurrent collections avoid external locks | Do not protect mutable values' invariants |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use Kotlin `object` or class initialization for simple singletons | Avoid hand-written DCL unless necessary |
| Use `AtomicInteger`/`AtomicReference` for simple counters/state swaps | Avoid volatile compound updates |
| Use `synchronized` for small critical sections | Avoid blocking the main thread |
| Use coroutine `Mutex`, `StateFlow`, actors, or confinement in coroutine-heavy code | Avoid mixing primitives without one ownership model |

### 🔍 How to observe it
- Write stress tests with thousands of iterations and multiple threads; one run is not evidence.
- Use thread dumps/ANR traces to find blocked monitors.
- Use StrictMode to catch main-thread disk/network work that often accompanies bad locking.
- Add invariants/assertions around concurrent state transitions in debug builds.

### 📚 References
- <https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html>
- <https://developer.android.com/topic/performance/threads>
- <https://docs.oracle.com/javase/8/docs/api/java/util/concurrent/atomic/AtomicReference.html>

---

## Kotlin stdlib on Android: hidden costs

### In one line
**The Kotlin standard library is small enough to use by default, but specific features can grow dex, keep code alive, allocate wrappers, or slow hot loops.**

### The problem it solves
- Teams often debate “Kotlin overhead” vaguely instead of identifying concrete costs.
- Android release artifacts care about method count, dex size, class loading, R8 reachability, and allocation pressure.
- Debug builds make many stdlib costs look different from optimized release builds.

### Why it was designed this way
- Kotlin favors expressive reusable functions, many of which are inline to reduce lambda overhead.
- The stdlib is a shared dependency; R8 can remove unused pieces when code is analyzable.
- Some features, especially reflection and generic abstractions, cannot be optimized away if dynamic access keeps them reachable.

### 🏗️ How it works internally
- Most common stdlib functions compile to static helper methods or inline call-site code.
- Inline functions can reduce call/lambda overhead but duplicate bytecode at every call site, increasing dex size when bodies are large or heavily used.
- `kotlin-reflect` is a separate, much larger artifact than the base stdlib. It brings metadata parsing and many reflection classes; avoid shipping it accidentally.
- `Iterable` loops go through iterators; arrays and primitive arrays can compile to tighter indexed loops and avoid boxing.
- `Sequence` chains can allocate wrapper sequences/iterators and add virtual dispatch.
- Function references and non-inline lambdas can allocate objects, especially when capturing lifecycle objects.
- R8 can inline, remove unused stdlib calls, and optimize lambdas only when reflection/keep rules/dynamic loading do not obscure reachability.

### Example
```kotlin
// ❌ Hot numeric loop through Iterable<Int>: iterator + boxing risk.
fun sumSlow(values: Iterable<Int>): Int = values.sum()

// ✅ Hot numeric buffer: primitive array, tight loop.
fun sumFast(values: IntArray): Int {
    var total = 0
    for (value in values) total += value
    return total
}

// ❌ Accidental production reflection dependency.
val names = model::class.members.map { it.name }
```

### ⚠️ Caveats & gotchas
- Do not rewrite expressive stdlib code in cold paths just to look “performant.” Measure first.
- Watch for accidental `kotlin-reflect` from libraries or debug helpers leaking into release runtime.
- Inline APIs in public libraries are copied into callers; changing behavior has compatibility implications.
- `Iterable<Int>` can box; `IntArray` is the right shape for pixels, audio, sensors, and tight numeric loops.

### 🧠 Misconceptions
- “Kotlin stdlib is the performance problem.” Usually the problem is a specific pattern: reflection, boxing, eager chains, or hot-path allocation.
- “R8 removes all overhead.” R8 cannot remove code kept by reflection or broad keep rules.
- “Inline always shrinks code.” Inline can grow dex by duplicating bodies.

### ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Expressive APIs reduce bugs | Some patterns allocate or box |
| R8 optimizes analyzable stdlib usage | Reflection and keep rules limit shrinking |
| Inline removes many lambda calls | Dex growth for large inline bodies |
| Primitive arrays provide efficient hot loops | Less ergonomic than collections |

### 🎯 When to use / avoid
| Use | Avoid / use something else |
|---|---|
| Use stdlib idioms by default in non-hot code | Avoid premature rewrites based on folklore |
| Use primitive arrays for measured numeric hotspots | Avoid `Iterable<Int>` in tight numeric loops |
| Use code generation instead of reflection in app runtime | Avoid `kotlin-reflect` unless measured and justified |
| Use APK Analyzer and R8 reports after dependency changes | Avoid judging from source code alone |

### 🔍 How to observe it
- Run `./gradlew :app:dependencies` to find `kotlin-reflect` in release runtime classpath.
- Use APK Analyzer to inspect dex size and method contribution after stdlib-heavy changes.
- Use Memory Profiler for lambda, iterator, collection, and boxing allocations.
- Compare hot loops with `Iterable<T>`, `Array<T>`, and primitive arrays in release benchmarks.

### 📚 References
- <https://developer.android.com/build/shrink-code>
- <https://developer.android.com/studio/profile/apk-analyzer>
- <https://kotlinlang.org/docs/reflection.html>
- <https://kotlinlang.org/docs/inline-functions.html>
## Chapter review map

| Topic | Production rule |
|---|---|
| Read-only collections | Say read-only view, not immutable, unless using real immutable/persistent types. |
| Eager operators | Every materializing stage deserves attention in hot paths. |
| Sequences | Use for large/lazy/short-circuit work, not tiny-list cargo culting. |
| ArrayMap/SparseArray | Small-size memory win, large-size/churn trade-off. |
| Time | Monotonic for elapsed, wall clock for human timestamps. |
| Dates | Model instant vs local date/time explicitly; test DST. |
| I/O | `Uri` is the Android boundary; `File` is not universal storage. |

**Previous:** [01 · Kotlin Language Deep Dive ←](01-kotlin-language-deep-dive.md)  

## 🔬 Precise definitions and end-to-end call paths

| Term | Precise definition | Android/stdlib implication |
|---|---|---|
| **Hot path** | Code executed frequently enough that allocation/dispatch affects frame time, startup, battery, or throughput. | `onBind`, drawing, recomposition, parsers, and image loops deserve allocation scrutiny. |
| **Cold path** | Code executed rarely or outside user-visible latency. | Prefer readable stdlib chains unless measurement says otherwise. |
| **Backpressure** | A consumer can slow or signal a producer so work does not accumulate unboundedly. | `Sequence` is lazy pull but not asynchronous backpressure; `Flow` handles suspend/cancellation in [03](03-coroutines-and-flow.md). |
| **Idempotence** | Repeating an operation produces the same externally visible result as doing it once. | `LazyThreadSafetyMode.PUBLICATION` initializers must be idempotent because more than one thread may run them. |
| **Blocking vs suspending** | Blocking occupies a thread until completion; suspending releases the coroutine's thread while waiting. | `File`/Okio calls are blocking unless wrapped by an async API; do not run them on the main thread. |
| **Thread-safe vs atomic** | Thread-safe preserves invariants under concurrency; atomic means one operation is indivisible. | `ConcurrentHashMap` is thread-safe structurally, but `map[key]!!.count++` is not atomic for the value. |
| **Stable vs immutable** | Immutable data cannot change after construction; stable data has change behavior the Compose compiler/runtime can reason about. | `ImmutableList` can help Compose stability; ordinary `List` is only a read-only interface. |
| **Memory leak vs retention vs churn** | Leak is unintended strong reachability; retention is longer-than-needed reachability; churn is rapid allocation/free. | Collection chains usually create churn; static caches can create retention; captured contexts can leak. |
| **ANR vs jank vs frozen frame** | ANR is app non-response for a platform timeout; jank is missed frame deadlines; frozen frame is a very long rendered frame. | Blocking I/O and large allocations can cause all three depending on duration and thread. |

**End-to-end: `users.filter { }.map { }.firstOrNull()`.** The first eager operator creates a destination `ArrayList` and loops the source. The second operator loops that intermediate list and creates another `ArrayList`. `firstOrNull` then scans the second list and can short-circuit only after the earlier allocations already happened. Rewriting as `asSequence().filter { }.map { }.firstOrNull()` pulls one element through the chain at a time, avoiding intermediate lists but adding iterator-wrapper dispatch.

**End-to-end: reading a `Uri` through Okio.** `ContentResolver.openInputStream(uri)` obtains a platform stream, `source()` adapts it to Okio `Source`, and `buffer()` wraps it in a `RealBufferedSource` backed by a segmented `Buffer`. Reads fill 8 KiB `Segment`s, and writes to another `Buffer`/`Sink` can move segment ownership instead of copying byte arrays. `use {}` closes the source in `finally`, while the work remains blocking unless you call it from an I/O dispatcher or background thread.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Collection builders (`buildList`, `buildMap`, `buildString`) | **Builder** ✅ | A mutable construction phase produces an immutable/read-only result. | Builder = mutable receiver; Product = returned collection/string; Director = lambda. See [Builder](../android-design-patterns/03-creational-patterns.md#builder-pattern). |
| `Comparator` / `compareBy` / `thenBy` | **Strategy** ✅ | Ordering behavior is injected into sorting instead of hardcoded. | Context = sort operation; Strategy = comparator/lambda; Client wires comparator to collection. See [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy-pattern). |
| `Sequence` pipeline | **Iterator** ✅ + **Pipeline** 🟡 | Terminal operation pulls values through chained iterators. | Iterator = each sequence wrapper's iterator; Client = terminal op; Source = upstream iterable. See [Iterator](../android-design-patterns/05-behavioral-patterns.md#iterator-pattern). |
| `use {}` | **Execute Around Method** 🟡 | Resource acquisition/cleanup surrounds caller-provided work. | Context = `Closeable`; Command = lambda; framework code owns `finally` close. |
| `lazy` | **Virtual Proxy** ✅ | Placeholder defers creating the real value until first access. | Proxy = `Lazy<T>`; RealSubject = initialized value; Client = property getter. See [Proxy](../android-design-patterns/04-structural-patterns.md#proxy-pattern). |
| `Result` / sealed failure | **Result Object** 🟡 | Outcome is represented as a value instead of control flow. | Product = success/failure value; Client = caller recovery; not a GoF pattern but common functional pattern. |
| `ArrayMap` / `SparseArray` | **Flyweight-like storage** 🟡 | Shared dense arrays replace many per-entry objects. | Flyweight state = arrays; logical entries = index positions; not canonical GoF Flyweight because entries are not exposed shared objects. |
| Okio `Source` → `BufferedSource` | **Decorator** ✅ | Buffering wraps a source while preserving read behavior. | Component = `Source`; Decorator = `BufferedSource`; ConcreteComponent = stream/file/socket source. See [Decorator](../android-design-patterns/04-structural-patterns.md#decorator-pattern). |
| Okio `Timeout` | **Policy / Strategy** 🟡 | Timeout behavior is attached to I/O operations as a policy object. | Context = Source/Sink/Call; Strategy = Timeout/AsyncTimeout; Client configures deadline. |
| `ThreadLocal` | **Registry-like Context** 🟡 | Per-thread lookup replaces explicit parameter passing. | Registry = ThreadLocal map in Thread; Client = code on same thread; caveat = pooled-thread leaks. |

```mermaid
flowchart LR
  Source[Source] --> Buffered[BufferedSource decorator]
  Buffered --> Buffer[Buffer]
  Buffer --> Segment[8 KiB Segment]
  Segment --> Pool[SegmentPool]
```

---

## 🎤 Senior-level questions

1. **Why is `List<T>` not an immutability guarantee, and why did Kotlin design it that way?**  
   `List<T>` is a read-only interface: callers cannot mutate through that reference, but the backing object can be a mutable `ArrayList`. Kotlin chose this for Java interop and covariance without replacing the JVM collection ecosystem. If state must be immutable across layers or Compose stability boundaries, snapshot or use persistent immutable collections.

2. **A RecyclerView bind path allocates heavily after a refactor to `filter().map().sortedBy()`. Diagnose it.**  
   Each eager `Iterable` stage materializes a destination collection, and `sortedBy` copies before sorting. Inline removes some lambda overhead but not the lists. Confirm with allocation profiling, then either move work out of bind, precompute in the ViewModel, use a fused loop, or use `Sequence` only if data size and terminal behavior justify it.

3. **Why can `Sequence` be slower than eager lists for small inputs?**  
   A sequence builds a chain of iterator wrappers and each element crosses multiple virtual `hasNext`/`next` calls. The compiler cannot always inline and fuse the full chain through polymorphic sequence objects. For small lists, the avoided allocations may be cheaper than the added dispatch, so benchmark realistic sizes.

4. **Why do `SparseArray` and `ArrayMap` exist when `HashMap` is O(1)?**  
   `HashMap<Integer, X>` uses a bucket array plus per-entry nodes and boxed integer keys, while `SparseArray` stores primitive keys and values in dense parallel arrays. For small maps, lower object count and better locality can beat O(1) hashing constants. For large or mutation-heavy maps, `HashMap` often wins.

5. **A timeout bug appears when users manually change device time. What clock was probably used incorrectly?**  
   The code likely subtracted `System.currentTimeMillis()` values to measure elapsed duration. Wall clock can jump due to user or network time changes, so elapsed timeouts should use `SystemClock.elapsedRealtime()` or a monotonic `TimeSource`. Wall clock remains correct for persisted timestamps and server token expiry; auth-specific token handling belongs in [Authentication & Identity](23-authentication-and-identity.md).

6. **What does core library desugaring actually do, and what are its limits?**  
   D8/R8 rewrites supported newer Java API calls to implementations packaged from `desugar_jdk_libs`, adding dex code to the app. It enables subsets such as `java.time`, `java.util.function`, streams, and newer collection helpers on older API levels. It does not update the OS or support every JDK API, so check the support table and test old devices.

7. **Why is Okio often faster than naïve `java.io` copying?**  
   Okio's `Buffer` is a linked list of 8 KiB `Segment`s, and whole segments can be moved between buffers instead of copying bytes. `SegmentPool` reduces allocation churn, while `BufferedSource`/`BufferedSink` provide high-level operations over the same storage. The caveat is that I/O is still blocking unless the surrounding API dispatches it off the main thread.

8. **A double-checked singleton sometimes sees partially initialized state. What is the mechanism?**  
   Without `volatile`, the reference write can become visible before constructor writes are safely published under the Java Memory Model. Another thread observes non-null and skips locking, then reads stale/default fields. Use Kotlin `object`, class initialization, or `@Volatile` plus synchronized double-checking.

9. **When should you replace `Iterable<Int>` with `IntArray`?**  
   Use `IntArray` for measured numeric hot paths such as pixels, audio samples, sensor data, crypto, or tight parsers. `Iterable<Int>` can involve iterator dispatch and boxed `Integer` values, which add memory traffic. For ordinary domain lists, collections are usually clearer and fast enough.

## ✅ Best practices checklist

- [ ] **Hard rule:** Say “read-only view” for `List`, `Set`, and `Map`; say “immutable” only for real immutable or persistent collections.
- [ ] **Hard rule:** Do not mutate a collection after publishing it as UI state; snapshot it or use persistent immutable collections.
- [ ] **Hard rule:** Do not run multi-stage allocating collection chains in `onBind`, `draw`, Compose recomposition, or animation paths without profiling.
- [ ] **Hard rule:** Use `firstOrNull`, `toIntOrNull`, and nullable results when absence or parse failure is expected; reserve throwing variants for exceptional failures.
- [ ] **Hard rule:** Never store money in `Float` or `Double`; use minor-unit `Long` or `BigDecimal` with explicit currency/rounding rules.
- [ ] **Hard rule:** Use monotonic clocks (`TimeSource.Monotonic`, `System.nanoTime`, `SystemClock.elapsedRealtime`) for elapsed time; never use `currentTimeMillis` for timeouts.
- [ ] **Hard rule:** Treat `Uri` as the Android storage boundary; do not convert arbitrary content/document/media `Uri`s into `File` paths.
- [ ] **Hard rule:** Close every `Closeable` with `use {}` or an equally explicit ownership contract.
- [ ] **Hard rule:** Rethrow `CancellationException` from `runCatching`-style wrappers in suspend code.
- [ ] **Hard rule:** Do not rely on `assert` for production validation on Android; use `require`, `check`, or `error`.
- [ ] **Judgement call:** Use eager collection operators for clear non-hot code; switch to fused loops, database queries, or sequences only when data size/hotness justifies it.
- [ ] **Judgement call:** Use `Sequence` for large, infinite, or short-circuit pipelines; avoid it for tiny lists unless readability improves.
- [ ] **Judgement call:** Use `ArrayMap`, `ArraySet`, and `SparseArray` for small memory-sensitive Android maps/sets; benchmark before replacing large `HashMap`s.
- [ ] **Judgement call:** Use `ImmutableList`/persistent collections for Compose state that needs stability and structural sharing; hide alpha APIs behind module boundaries if necessary.
- [ ] **Judgement call:** Use primitive arrays (`IntArray`, `FloatArray`) for numeric buffers; use collections for domain lists.
- [ ] **Judgement call:** Cache `Regex`, comparators, and repeated format helpers in hot paths.
- [ ] **Judgement call:** Use `Locale.ROOT` for protocol/database/auth keys and user locale only for user-visible language.
- [ ] **Judgement call:** Model dates as `Instant`, `LocalDate`, or zoned local time according to intent; test DST and time-zone edges.
- [ ] **Judgement call:** Use Okio for substantial streaming/binary I/O; keep simple Kotlin I/O helpers for small private files.

**Next:** [03 · Coroutines & Flow →](03-coroutines-and-flow.md)






