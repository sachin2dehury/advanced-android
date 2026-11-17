# 02 · Kotlin Standard Library & Everyday APIs

> The standard library is where advanced Android bugs hide. Not because the APIs are bad, but
> because their allocation, laziness, mutability, time base, and I/O semantics are invisible at
> the call site — `list.filter { }.map { }` reads like English and allocates like a loop nest.

**In this chapter:**
[Definitions](#precise-definitions) · [Collections](#collections-read-only-vs-immutable) · [Operator costs](#collection-operators--their-allocation-cost) · [Sequences](#sequences) · [Android collections](#androids-memory-optimised-collections) · [Persistent collections](#kotlinxcollectionsimmutable--compose-stability) · [Arrays](#arrays--primitive-arrays) · [Strings](#strings--text) · [Equality](#equality--hashing) · [Numbers](#numbers) · [Ranges](#ranges--progressions) · [Result](#result--runcatching) · [kotlin.time](#kotlintime-duration--timesource) · [Android clocks](#the-three-android-clocks) · [Dates](#dates-javatime-desugaring--kotlinx-datetime) · [Concurrency](#concurrency-primitives--the-jmm) · [I/O](#io-kotlinio-closeable--okio) · [Misc APIs](#misc-high-value-apis) · [Hidden costs](#kotlin-stdlibs-hidden-costs-on-android)

> ✅ **Canonical:** kotlinlang.org and developer.android.com are the first references throughout.
> 🟠 **Depends:** every allocation claim below is about *shape*, not a benchmark. Crossover points
> depend on input size, hotness, device, and whether R8 optimised the call site.
> 🧪 **Pre-1.0:** `kotlinx.collections.immutable` is still versioned below 1.0 — check its release
> notes before exposing its types in a published library's public API.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine preparing a 4-course meal in a kitchen.
> - **Eager `Iterable` operators (`list.filter { }.map { }`)** work like a **batch catering line**: the chef washes *all* 1,000 potatoes and puts them into a giant plastic tub (`ArrayList #1`), then peels *all* 800 good potatoes and puts them into a second tub (`ArrayList #2`), then slices *all* 800 into a third tub (`ArrayList #3`). It is simple and fast for 5 potatoes, but for 10,000 potatoes inside a 16 ms frame budget, you run out of counter space (heap churn) and spend all your time washing tubs (GC pauses).
> - **Lazy `Sequence` operators (`list.asSequence().filter { }.map { }`)** work like a **single-piece sushi conveyor**: you pick up *one* potato, check it, peel it, slice it, and hand it straight to the customer before touching potato #2. No intermediate plastic tubs are ever allocated, and if the customer only wanted the `first()` slice, the other 999 potatoes stay in the sack untouched.

### Compass: How to read this chapter if you're new
1. **Separate "can *I* mutate it?" from "can *anyone* mutate it?":** Start with [Collections: read-only vs immutable](#collections-read-only-vs-immutable) to understand why `List<T>` in Kotlin is just a "look, don't touch" sign on a potentially live `ArrayList`.
2. **Count the hidden tubs (`ArrayList`s) in your chains:** Read [Collection operators & their allocation cost](#collection-operators--their-allocation-cost) and [Sequences](#sequences) together to know when an innocent two-line transform allocates four intermediate collections.
3. **Bookmark the Android-specific traps:** Pay special attention to [The three Android clocks](#the-three-android-clocks) (why `System.currentTimeMillis()` breaks timers) and [Result & `runCatching`](#result--runcatching) (why catching `Throwable` breaks coroutine cancellation).

---

## Precise definitions

Getting these words right is not pedantry — most of the bugs in this chapter are caused by a
team using one word when they mean another.

| Term | Precise definition | The trap it prevents |
|---|---|---|
| **Read-only** | **Plain English:** A variable whose type hides `.add()` and `.remove()`, even though the actual list in memory might still be modified by someone else. Formally, a *reference type* that exposes no mutating members (`kotlin.collections.List`). | The object behind the reference can still be a `java.util.ArrayList` that someone else mutates. Read-only ≠ a guarantee about the object. |
| **Immutable** | **Plain English:** An object whose contents are locked forever the moment it is created—nobody can change it through any reference. Formally, the *object* cannot change observable state after construction, through any reference. | On the JVM, multi-element `listOf(a, b, c)` is read-only but implemented as a fixed-size list backed by an array; `buildList { }` is *structurally frozen*, yet its elements can still mutate. |
| **Persistent** | **Plain English:** An immutable collection that creates "updated copies" almost for free by recycling 99% of the old structure's internal tree nodes. Formally, immutable **plus** cheap "modified copy" operations that structurally share unchanged nodes (`PersistentList.add` returns a new list in ~O(log₃₂ n)). | Assuming immutability implies O(n) copies, and therefore avoiding it. |
| **Structurally frozen** | **Plain English:** The list's length and slots are locked, but the objects sitting inside those slots can still have their own `var` fields changed. Formally, size and element *slots* cannot change; the elements themselves may be mutable objects. | Calling `buildList` "immutable" and then mutating a `data class` inside it. |
| **Stable (Compose)** | **Plain English:** A promise to the Compose compiler that this type's `.equals()` check is trustworthy, so Compose can safely skip redrawing unchanged UI. Formally, a type whose change behaviour the Compose compiler can reason about, so equality comparison is meaningful for skipping. | Confusing stability (a compiler contract) with immutability (a runtime property). |
| **Thread-safe** | **Plain English:** Multiple threads can call methods on this object at the same time without corrupting its internal data. Formally, all invariants of the object hold under concurrent access without external synchronisation. | `ConcurrentHashMap` is thread-safe *as a map*; `map[k]!!.count++` is still a race. |
| **Atomic** | **Plain English:** An operation that happens as a single uninterruptible flash—no other thread can catch it halfway through. Formally, a single operation is indivisible — no other thread can observe a half-completed state. | `@Volatile var n` gives visibility, not atomicity: `n++` is read‑modify‑write. |
| **Reentrant** | **Plain English:** A lock that remembers which thread holds it, allowing that same thread to lock it again (e.g., in a helper function) without freezing itself. Formally, the *same owner* (thread, for a JVM monitor) can acquire a lock it already holds without deadlocking itself. | Java `synchronized` is reentrant; `kotlinx.coroutines.sync.Mutex` is **not** — re-locking it inside a held section deadlocks the coroutine. |
| **Visibility** | **Plain English:** Ensuring that when Thread A updates a variable, Thread B actually sees the new value instead of a stale CPU-cached copy. Formally, a write by thread A is guaranteed observable by thread B (requires a happens-before edge). | "It works on my Pixel" — visibility failures are architecture- and optimiser-dependent. |
| **Monotonic** | **Plain English:** A stopwatch that only ticks forward at a steady pace and ignores user clock changes or timezone jumps. Formally, a clock that never moves backwards and is not affected by user/NTP time changes. | Using `System.currentTimeMillis()` for elapsed time. |
| **Hot path** | **Plain English:** Code that runs so frequently (like every scroll frame or list row bind) that even tiny memory allocations add up to visible lag. Formally, code whose allocation/dispatch cost lands inside a frame budget (16.6/11.1/8.3 ms), startup, or a tight parser loop. | Optimising cold code; ignoring `onBindViewHolder`. |
| **Churn** | **Plain English:** Creating and throwing away thousands of temporary objects per second, forcing the Garbage Collector to pause your app to clean up. Formally, rapid allocate-and-discard pressure (not a leak). | Blaming a "memory leak" for GC pauses caused by a collection chain. |

---

## Collections: read-only vs immutable

### 1 · In one line
**`List` is a read-only *interface*, not an immutable *object*: it removes mutating methods from
your reference while the underlying `ArrayList` can still be changed by whoever else holds it.**

### 2 · The problem it solves
Java has exactly one `java.util.List`, and it has `add()`. Every Java API that wanted to hand out
"look, don't touch" data had three bad options: copy defensively on every call (`new ArrayList<>(x)`
per getter — the classic Android `getItems()` allocation), wrap in
`Collections.unmodifiableList()` (a runtime `UnsupportedOperationException` instead of a compile
error), or document "please don't mutate this" and hope. Kotlin moved the distinction into the type
system: `List` and `MutableList` are two interfaces over the same runtime objects, so the compiler
rejects `readOnlyList.add(x)` at build time, with **zero** wrapper allocation and full Java interop.

### 3 · Why it was designed this way
The constraint was **Java interop with no runtime cost**. Kotlin/JVM had to keep passing real
`java.util.ArrayList` instances to Retrofit, Room, Moshi, and every framework API. A genuinely
immutable collection hierarchy would have needed conversions at every boundary. The trade-off Kotlin
accepted: you get compile-time protection on *your* reference and covariance
(`List<out E>`, so `List<Dog>` is a `List<Animal>`), but you get **no** guarantee about the object.
Real immutability was pushed out to a separate library —
[`kotlinx.collections.immutable`](#kotlinxcollectionsimmutable--compose-stability).

### 4 · 🏗️ How it works internally
- **`listOf()` is three different things.** With zero arguments it returns the `EmptyList` singleton
  (allocation-free after class init). With one argument it delegates to
  `java.util.Collections.singletonList`. With several it delegates to `elements.asList()`, which on
  JVM is `java.util.Arrays.asList(...)` — a **fixed-size view over the vararg array**. All three are
  implementation details; never branch on the concrete class.
- **`mutableListOf()`** is a plain `java.util.ArrayList`. There is no Kotlin list runtime.
- **`ArrayList` growth.** A backing `Object[]` plus an `int size`. `add` writes into spare capacity —
  O(1). When full it allocates a larger array (OpenJDK/ART grow by ~1.5×: `old + (old shr 1)`) and
  `System.arraycopy`s. Cost is *amortised* O(1): most appends are free, occasional ones are O(n) and
  show up in the allocation profiler as a spike. `ArrayList(expectedSize)` removes them.
- **`HashMap`.** A `Node<K,V>[] table` where each `Node` holds `hash`, `key`, `value`, `next`.
  Default capacity 16, load factor 0.75, resize doubles the table and rehashes. When one bin grows
  past `TREEIFY_THRESHOLD` (8) **and** the table is at least `MIN_TREEIFY_CAPACITY` (64), that bin is
  converted to a red-black tree, so a collision attack degrades to O(log n) instead of O(n); below 64
  the map just resizes instead. Bins untreeify around 6. Treat this as a safety net, not a design
  budget.
- **`LinkedHashMap`** subclasses `HashMap` and threads a doubly-linked list (`before`/`after`) through
  the entries. Insertion-order by default; the three-argument constructor enables **access order**,
  which is what makes an LRU possible via `removeEldestEntry`. This is why `groupBy`, `associateBy`,
  and `toMutableSet` all produce `LinkedHashMap`/`LinkedHashSet` — Kotlin guarantees *encounter order*
  for those operators.
- **`buildList { }`** allocates an internal `ListBuilder` (an `ArrayList` in disguise), runs your
  block against a `MutableList`, then flips an internal read-only flag and returns itself. The result
  is **structurally frozen**: a cast back to `MutableList` throws `UnsupportedOperationException` on
  mutation. It is *not* deeply immutable — the elements are whatever you put in.
- **`Map.Entry` is a view, not a snapshot.** For `HashMap` each `next()` yields the real `Node`, so
  reading `entry.value` later sees the *current* value. `androidx.collection.ArrayMap` is worse: its
  entry-set iterator implements `Map.Entry` **itself** and returns the same cursor object from every
  `next()`, so `arrayMap.entries.toList()` gives you N references to one mutating object.

### 5 · Example
```kotlin
// ❌ Read-only type, mutable object. The caller's "snapshot" changes under them.
class MessageStore {
    private val backing = mutableListOf<Message>()
    val messages: List<Message> = backing        // same object, narrower type

    fun receive(m: Message) { backing += m }
}

val store = MessageStore()
val beforeRefresh = store.messages               // NOT a snapshot
store.receive(Message("hi"))
check(beforeRefresh.size == 0)                   // 💥 fails: size is 1

// ✅ Publish a real snapshot. toList() copies the outer list...
val safeSnapshot = store.messages.toList()

// ...but it is SHALLOW. If Message has a var, the copy still observes the mutation.
data class Message(val text: String) { var readFlag = false }

// ✅ Correct access-order LRU. Note the 3-arg Java constructor:
//    LinkedHashMap(accessOrder = true) does NOT compile — Kotlin cannot use
//    named arguments for a Java constructor, and the constructor has no defaults.
class ThumbnailLru(maxEntries: Int) : LinkedHashMap<String, Bitmap>(16, 0.75f, true) {
    private val max = maxEntries
    override fun removeEldestEntry(eldest: MutableMap.MutableEntry<String, Bitmap>) = size > max
}

// ❌ Storing entries beyond the loop — hazardous on ArrayMap, misleading on HashMap.
val stale: List<Map.Entry<String, Int>> = counters.entries.toList()

// ✅ Copy the data out of the entry while you are still inside the iteration.
val snapshotPairs: List<Pair<String, Int>> = counters.map { (k, v) -> k to v }
```

### 6 · ⚠️ Caveats & gotchas
- `listOf(a, b, c)` is backed by `Arrays.asList` — a **fixed-size** list. `(listOf(1,2) as MutableList).add(3)`
  throws `UnsupportedOperationException`; `set(0, 9)` may silently succeed and write through to the
  array. Never cast a read-only collection to its mutable interface.
- `toList()`, `toSet()`, and `copy()` are all **shallow**. Deep immutability requires immutable
  element types, and `data class copy()` shares every reference field.
- `HashMap` iteration order is unspecified and changes with capacity. A test that passes because of
  incidental order will fail after the map grows past a resize threshold.
- Mutating a key's `hashCode`-relevant field after insertion strands the entry: it is in the map but
  unreachable by `get`, and `containsKey` returns false while `size` still counts it.
- Access-order `LinkedHashMap` mutates on **read**, so `get()` inside an iteration throws
  `ConcurrentModificationException`, and it is not thread-safe even for read-only-looking code.
- Pre-sizing with `ArrayList(n)` sets *capacity*, not size. `ArrayList(100)[0]` throws
  `IndexOutOfBoundsException` — the list is still empty.

### 7 · 🧠 Misconceptions
- **"`List` means immutable."** It means read-only *through this reference*. Kotlin's own docs call
  them "read-only" for exactly this reason. Only a snapshot or a persistent collection is immutable.
- **"`val list` makes the contents constant."** `val` freezes the *reference*. `val xs = mutableListOf<Int>(); xs += 1` compiles.
- **"`ArrayList.add` is O(1)."** It is amortised O(1); individual appends at a growth boundary are O(n)
  plus a fresh array allocation.
- **"`HashMap` is one object."** It is a table array, one `Node` per entry, and — for `Map<Int, T>` —
  a boxed `Integer` per key outside the −128..127 cache.
- **"`buildList` gives me an immutable list."** It gives a structurally frozen one. Mutable elements
  stay mutable.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Read-only interfaces | Compile-time protection, **zero** wrapper allocation, covariance | No runtime guarantee; a leaked `MutableList` reference defeats it |
| `ArrayList` backing | Cache-friendly indexed access; ~4 bytes/slot + header | Growth copies allocate a new array and `arraycopy` the old |
| `HashMap` | Average O(1) get/put | One `Node` (~32 B) per entry + boxing for primitive keys |
| `LinkedHashMap` | Deterministic order; access-order enables LRU in ~5 lines | Two extra references per entry (~16 B) |
| `listOf()` specialisation | Empty and single-element cases cost nothing extra | Concrete class is not contractual — never depend on it |
| Defensive `toList()` | Real snapshot of the outer list | O(n) copy per call; shallow |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Exposing state from a ViewModel | `StateFlow<List<T>>` where each emission is a fresh list, or `PersistentList` | Exposing a `List` field aliasing a live `MutableList` |
| Building a list of known size | `ArrayList<T>(size)` then append, or `buildList(size) { }` | Repeated `+=` on a default-capacity list in a loop |
| Order matters for UI or tests | `LinkedHashMap` / `linkedMapOf` (or `groupBy`, which already returns one) | `HashMap` plus a "it seems stable" assumption |
| Small bounded in-memory cache | Access-order `LinkedHashMap` + `removeEldestEntry`, or `androidx.collection.LruCache` | A `HashMap` you occasionally `clear()` |
| Need a true immutability guarantee across layers | `PersistentList` / `ImmutableList` | `buildList` or `Collections.unmodifiableList` |
| Iterating a map | Destructure `for ((k, v) in map)` | Storing `Map.Entry` objects past the loop |

### 10 · 🔍 How to observe it
- **Prove the aliasing bug in a unit test:** hold the published `List`, mutate the private backing
  list, assert the published one is unchanged. It will fail until you snapshot.
- **Android Studio Memory Profiler → Record allocations**, scroll the screen, then sort by count:
  `java.util.HashMap$Node` and `java.lang.Integer` totals tell you whether to switch to
  [Android's compact collections](#androids-memory-optimised-collections).
- **Growth spikes:** record allocations around a bulk load and look for repeated `Object[]` of
  increasing length — that is `ArrayList` growth; add a capacity hint and re-record.
- In the debugger, `list::class.java.name` shows `Arrays$ArrayList` vs `ArrayList` vs
  `SingletonList` — useful for learning, never for branching.

### 11 · 📚 References
- [Kotlin — Collections overview (read-only vs mutable)](https://kotlinlang.org/docs/collections-overview.html)
- [Kotlin — Constructing collections (`listOf`, `buildList`)](https://kotlinlang.org/docs/constructing-collections.html)
- [Android reference — `java.util.ArrayList`](https://developer.android.com/reference/java/util/ArrayList)
- [Android reference — `java.util.HashMap`](https://developer.android.com/reference/java/util/HashMap)
- [Android reference — `java.util.LinkedHashMap`](https://developer.android.com/reference/java/util/LinkedHashMap)
- [Android — Manage your app's memory](https://developer.android.com/topic/performance/memory-overview)

---

## Collection operators & their allocation cost

### 1 · In one line
**Every eager `Iterable` operator that returns a collection allocates one — a four-operator chain
allocates four intermediates before the terminal call sees a single element.**

### 2 · The problem it solves
Before the stdlib, transforming a list meant a hand-written loop with a mutable accumulator: verbose,
easy to get wrong (off-by-one, forgetting to reset state), and impossible to read at a glance. The
operator vocabulary made intent explicit — `partition` says "split", not "two lists and an if". The
price is that the cost model became invisible: nothing in `.filter { }.map { }` hints that two
`ArrayList`s were born.

### 3 · Why it was designed this way
Kotlin chose **eager and predictable** over **lazy and fused**. When `filter` returns, you own a
concrete `List` that no longer depends on the source iterator — so mutating the source afterwards
cannot corrupt your result, and you can index into it. Java 8 `Stream` chose the opposite and pays
for it with a stream-pipeline object graph per call, which is why Android avoided it for years.
Kotlin's compromise: operators are `inline`, so the *lambda* costs nothing (no `Function1` object, no
megamorphic call), but the *result collection* is real. Laziness is opt-in via
[`asSequence()`](#sequences); asynchrony is `Flow`, covered in
[03 · Coroutines & Flow](03-coroutines-and-flow.md).

### 4 · 🏗️ How it works internally
Every operator below is `inline` on `Iterable<T>` and delegates to a `...To(destination)` overload.
"Allocates" means *besides* the elements themselves.

| Operator | Allocates | Passes | Short-circuits | Internal detail worth knowing |
|---|---|---:|:---:|---|
| `map` | `ArrayList<R>` | 1 | ❌ | Pre-sized from `collectionSizeOrDefault(10)` — no growth copies for a `Collection` source |
| `mapNotNull` | `ArrayList<R>` | 1 | ❌ | `mapNotNullTo`; **not** pre-sized (output size unknown) |
| `filter` / `filterNot` | `ArrayList<T>` | 1 | ❌ | Not pre-sized; can grow several times for large inputs |
| `filterIsInstance` | `ArrayList<R>` | 1 | ❌ | One `instanceof` per element; erased type arg |
| `flatMap` | `ArrayList<R>` + every inner `Iterable` | 1 + inner | ❌ | Output size is unbounded relative to input |
| `fold` | accumulator only | 1 | ❌ | The cheapest way to aggregate; no result collection |
| `reduce` | accumulator only | 1 | ❌ | **Throws `UnsupportedOperationException` on an empty source** — use `reduceOrNull` |
| `groupBy` | `LinkedHashMap` + one `ArrayList` **per key** | 1 | ❌ | The most allocation-heavy common operator |
| `associateBy` | `LinkedHashMap` | 1 | ❌ | Pre-sized via `mapCapacity`; **later duplicate key silently wins** |
| `associateWith` | `LinkedHashMap` | 1 | ❌ | Element is the key, lambda result is the value |
| `partition` | two `ArrayList`s | 1 | ❌ | One pass — strictly better than `filter` + `filterNot` |
| `chunked(n)` | outer list + one list per chunk | 1 | ❌ | Literally `windowed(n, n, partialWindows = true)` |
| `windowed(n, step)` | outer list + one list per window | 1 | ❌ | `⌈size/step⌉` inner lists — sliding windows are brutal |
| `zip` | `ArrayList` sized `min(a, b)` + a `Pair` per element | 1 | stops at shorter | The `transform` overload skips the `Pair`s entirely |
| `distinct` | `LinkedHashSet` **then** `ArrayList` | 1 | ❌ | Implemented as `toMutableSet().toList()`; `toMutableSet` is a `LinkedHashSet`, which is why **encounter order is preserved** |
| `distinctBy` | `HashSet<K>` + `ArrayList<T>` | 1 | ❌ | Plain `HashSet` (order comes from the output list, not the set) + one key extraction per element |
| `sorted` / `sortedBy` | `toTypedArray()` copy, then `Arrays.asList` view | O(n log n) | ❌ | Sorts a *copy*; source is untouched. `sortedBy` also allocates a `Comparator` unless hoisted |
| `sumOf` | accumulator | 1 | ❌ | Free for `Int`/`Long`/`Double`; the `BigDecimal` overload allocates per addition |
| `any` / `all` / `none` | **nothing** | ≤1 | ✅ | `any {}` beats `filter {}.isNotEmpty()` by one whole list |
| `first` / `firstOrNull` | **nothing** | ≤1 | ✅ | `first` throws `NoSuchElementException`; prefer the `OrNull` form when absence is normal |
| `count { }` | **nothing** | 1 | ❌ | `count()` without a predicate is O(1) on a `Collection` |

**The chain.** `users.filter { }.map { }.distinctBy { }.sortedBy { }` on 1 200 users with 1 000 active:

1. `filter` → `ArrayList` (~1 000 elements, grown from 10 → several array copies)
2. `map` → `ArrayList` pre-sized to 1 000
3. `distinctBy` → `HashSet<String>` **and** `ArrayList<String>`
4. `sortedBy` → `String[]` copy + a `Comparator` object; result is an `Arrays.asList` view

That is **four intermediate collections plus a set plus an array**, and the input is walked four
times. `asSequence()` collapses it to one walk and one terminal list.

### 5 · Example
```kotlin
data class Contact(val id: Long, val displayName: String, val starred: Boolean)

// ❌ Four materialising stages. Fine on a settings screen, expensive per bind.
fun starredNamesEager(contacts: List<Contact>): List<String> = contacts
    .filter { it.starred }                    // 1: ArrayList<Contact>
    .map { it.displayName.trim() }            // 2: ArrayList<String>
    .distinctBy { it.lowercase(Locale.ROOT) } // 3: HashSet<String> + ArrayList<String>
    .sortedBy { it.lowercase(Locale.ROOT) }   // 4: String[] copy + Comparator

// 🟢 Lazy: one walk, zero intermediate lists (the sort still buffers — it must).
fun starredNamesLazy(contacts: List<Contact>): List<String> = contacts.asSequence()
    .filter { it.starred }
    .map { it.displayName.trim() }
    .distinctBy { it.lowercase(Locale.ROOT) }
    .sortedBy { it.lowercase(Locale.ROOT) }   // terminal-ish: buffers, sorts, returns a List
    .toList()

// 🟢 Measured hot path only: one fused loop, one sort, one comparator hoisted out.
private val BY_LOWERCASE = compareBy<String> { it.lowercase(Locale.ROOT) }

fun starredNamesFused(contacts: List<Contact>): List<String> {
    val seen = HashSet<String>(contacts.size)
    val out = ArrayList<String>(contacts.size)
    for (c in contacts) {
        if (!c.starred) continue
        val name = c.displayName.trim()
        if (seen.add(name.lowercase(Locale.ROOT))) out += name
    }
    out.sortWith(BY_LOWERCASE)                // in-place, no extra copy
    return out
}

// ❌ Allocates a whole list to ask a yes/no question.
if (contacts.filter { it.starred }.isNotEmpty()) showStarredSection()
// ✅ Allocates nothing and stops at the first match.
if (contacts.any { it.starred }) showStarredSection()

// ❌ Crashes on an empty list — and empty lists always happen eventually.
val newest = contacts.reduce { a, b -> if (a.id > b.id) a else b }
// ✅
val newestOrNull = contacts.maxByOrNull { it.id }
```

### 6 · ⚠️ Caveats & gotchas
- `reduce`, `first`, `last`, `single`, `max`/`min` (non-`OrNull`) all throw on empty input. Empty
  lists arrive on first launch, after a filter, and in the "user has no data" state.
- `associateBy` on non-unique keys **silently drops** rows. If duplicates are a bug, use `groupBy`
  and assert every value has size 1.
- `sortedBy { it.someExpensiveCall() }` re-evaluates the selector on **every comparison** —
  O(n log n) invocations. Pre-compute the key (`map { it to key(it) }`) or use a cached field.
- `sortedBy` returns a new list; `sortBy` sorts a `MutableList` in place. Calling `sortedBy` and
  discarding the result is a silent no-op the compiler will not flag.
- `flatMap { it.children }` on a tree quietly becomes O(n²) when children lists overlap.
- Inline operators eliminate the *lambda* allocation, not the *result* allocation. "It's inline so
  it's free" is the single most common mis-reading of this API surface.

### 7 · 🧠 Misconceptions
- **"One expression means one pass."** A four-operator chain is four passes over four different
  collections.
- **"`distinct()` uses a `HashSet`, so order is lost."** `distinct()` uses `toMutableSet()`, which is a
  **`LinkedHashSet`** — encounter order is preserved. It is `distinctBy` that uses a plain `HashSet`
  (its output order still comes from the result `ArrayList`, so both are order-preserving; only the
  memory shape differs).
- **"`asSequence()` always wins."** For a 20-element list the iterator dispatch usually costs more
  than the saved allocation. See [Sequences](#sequences).
- **"`sorted()` mutates my list."** It sorts a copy. Your source list is untouched.
- **"`groupBy` is just a map."** It is a map **plus one `ArrayList` per distinct key** — on
  high-cardinality data that is thousands of objects.

### 8 · ✅❌ Pros & cons
| Approach | ✅ Pros | ❌ Cons |
|---|---|---|
| Eager operator chain | Most readable; result is independent of the source; debuggable stage by stage | One collection per materialising stage; N passes; GC churn in hot paths |
| `asSequence()` chain | One pass, no intermediate lists, natural short-circuit | Iterator-wrapper objects + megamorphic `hasNext`/`next`; slower below ~a few hundred elements |
| Fused manual loop | Fewest allocations and passes; usually fastest | Verbose; easy to introduce off-by-one and state bugs; harder to review |
| Push the work to the data source | Zero client-side allocation; the index does the work | Requires SQL/API support; more moving parts |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Small list, cold path (settings, one-shot mapping) | Eager chain — readability wins | Premature `asSequence()` |
| Existence / first-match query | `any`, `none`, `firstOrNull`, `indexOfFirst` | `filter { }.isNotEmpty()` / `filter { }.first()` |
| Both halves of a predicate needed | `partition { }` | `filter { }` + `filterNot { }` (two passes, two lists) |
| Big list, ≥3 stateless stages, hot path | `asSequence()` … `toList()` | Eager chain inside `onBindViewHolder` |
| Aggregating over thousands of rows from Room | `@Query` with `GROUP BY` / `COUNT` — see [11 · Data & Persistence](11-data-and-persistence.md) | `dao.getAll().groupBy { }` |
| Profiler proves this chain is the hotspot | Fused loop with pre-sized destinations | Rewriting every chain in the codebase on principle |

### 10 · 🔍 How to observe it
- **Memory Profiler → Record Java/Kotlin allocations**, exercise the screen, sort by *Allocations*.
  `ArrayList`, `Object[]`, `LinkedHashMap$Entry`, `HashSet`, and `Pair` at the top means a collection
  chain, not a leak.
- Look at the **allocation call stack** column — it names the exact `filter`/`map` call site because
  inline functions keep the caller's line numbers.
- **Macrobenchmark** the screen with `FrameTimingMetric` before and after the rewrite. If P90 frame
  time does not move, revert to the readable version.
- `./gradlew assembleRelease` + APK Analyzer to confirm your "optimised" fused loops did not just add
  dex for no measurable gain.

### 11 · 📚 References
- [Kotlin — Collection operations overview](https://kotlinlang.org/docs/collection-operations.html)
- [Kotlin — Collection transformations](https://kotlinlang.org/docs/collection-transformations.html)
- [Kotlin — Filtering collections](https://kotlinlang.org/docs/collection-filtering.html)
- [Kotlin API — `Iterable.distinct()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.collections/distinct.html)
- [Kotlin — Inline functions](https://kotlinlang.org/docs/inline-functions.html)
- [Android — Memory Profiler](https://developer.android.com/studio/profile/memory-profiler)

---

## Sequences

### 1 · In one line
**A `Sequence` is a synchronous *pull* pipeline: the terminal operator asks the last iterator for one
element, which asks its upstream, all the way to the source — so no stage ever materialises a list.**

### 2 · The problem it solves
Two concrete failures of eager chains. First, `hugeList.map { expensive(it) }.first { it.ok }` runs
`expensive` on **every** element to find the first match. Second, some sources have no size at all —
lines of a file, a paging cursor, `generateSequence` over a backoff schedule — and cannot be
materialised. Sequences give short-circuiting and unbounded sources without dragging in coroutines.

### 3 · Why it was designed this way
`Sequence` is deliberately **not** `Flow`. It has no suspension, no dispatcher, no cancellation, no
backpressure protocol — one interface with one method, `iterator()`. That minimalism is why it works
over any `Iterable`, costs nothing to create, and is usable from non-suspending code such as a
`RecyclerView.Adapter` or a `ContentProvider`. The cost of that minimalism is the whole performance
caveat below: because every stage is a separate object implementing the same interface, the call site
`iterator.next()` sees many receiver types and the JIT cannot inline through it.

### 4 · 🏗️ How it works internally
- `asSequence()` returns a trivial `Sequence` whose `iterator()` delegates to the source's iterator.
  It allocates one small object and does **no** work.
- Each **stateless intermediate** operator wraps the upstream: `map` → `TransformingSequence`,
  `filter` → `FilteringSequence`, `take` → `TakeSequence`, `flatMap` → `FlatteningSequence`. Each
  stores the upstream sequence and the lambda. Still no work.
- The **terminal** operator (`toList`, `firstOrNull`, `sumOf`, `forEach`, `count`) calls `iterator()`
  down the chain, building one iterator object per stage, then pulls. One element travels the entire
  chain before the next one starts.
- **Stateful intermediates** must buffer: `distinct` keeps a `HashSet` of seen keys, `sorted` buffers
  **everything** into a list and sorts it before emitting the first element, `chunked`/`windowed` hold
  window state. A "lazy" chain ending in `sorted()` is only lazy up to the sort.
- **Why they lose on small inputs — the two real mechanisms.** (a) *Megamorphic dispatch*: the
  `hasNext()`/`next()` call site inside the pull loop is shared by `FilteringSequence$iterator`,
  `TransformingSequence$iterator`, and every other wrapper. Once a call site sees more than two
  receiver types the JIT stops inlining and emits a virtual dispatch. (b) *No cross-chain inlining*:
  the intermediate operators are `inline` only in the sense that the **lambda** is stored — the
  per-element work is behind an interface boundary, so R8/ART cannot fuse `filter`+`map` into one
  loop body the way they can for an eager `inline` chain. For 20 elements you pay 20 × (chain depth)
  virtual calls to avoid allocating two small `ArrayList`s. That is usually a loss.
- `generateSequence(seed) { next }` builds a `GeneratorSequence` that is replayable — every
  `iterator()` restarts from `seed`. The **no-seed** overload `generateSequence { nextFunction }` is
  different: the stdlib already wraps it in `constrainOnce()`, because the lambda is inherently
  stateful (it is usually reading from something). **Calling `.constrainOnce()` on it again is
  redundant.**
- `constrainOnce()` returns a `ConstrainedOnceSequence` holding the upstream in an `AtomicReference`;
  the first `iterator()` takes it and nulls the field, and a second call throws `IllegalStateException`.
  It is a correctness guard, not an optimisation.

### 5 · Example
```kotlin
// ✅ Short-circuit over an expensive transform: decodeHeader runs until the first match, not 5000×.
fun firstLargeImage(files: List<File>): ImageHeader? = files.asSequence()
    .filter { it.extension == "png" }   // FilteringSequence   — nothing runs yet
    .map { decodeHeader(it) }           // TransformingSequence — nothing runs yet
    .firstOrNull { it.width > 2_000 }   // terminal: pulls until a match, then stops

// 🔺 Anti-pattern: sequence over a tiny list. Three wrapper objects + megamorphic
//    dispatch to avoid two 4-element ArrayLists. Measurably slower.
val labels = tabs.asSequence().map { it.title }.filter { it.isNotBlank() }.toList()
// 🟢 For 4 tabs, just do this:
val labelsFast = tabs.map { it.title }.filter { it.isNotBlank() }

// ✅ One-shot source. generateSequence WITHOUT a seed is already constrained to
//    a single iteration — do NOT add .constrainOnce(), it is redundant.
fun BufferedReader.logLines(): Sequence<String> = generateSequence { readLine() }

// ✅ Replayable source (seed overload). THIS is where constrainOnce() has a job,
//    if you must guarantee a caller cannot iterate the schedule twice.
val backoff = generateSequence(1.seconds) { it * 2 }.take(5)   // replayable
val oneShotBackoff = backoff.constrainOnce()                    // second iteration throws

// ⚠️ "Lazy" only up to the sort: sorted() drains the entire upstream first.
val sortedLazy = hugeList.asSequence().map { it.name }.sorted().first()  // buffers everything
```

| | `Iterable` | `Sequence` | `Flow` |
|---|---|---|---|
| Evaluation | Eager, per stage | Lazy, per element | Lazy, per element |
| Execution | Synchronous | Synchronous | **Suspending** |
| Intermediates | One collection per stage | Wrapper objects only | Operator objects only |
| Short-circuits | Only at terminal ops | Yes, through the whole chain | Yes |
| Cancellation | n/a | n/a (no cooperative cancellation) | Structured, via `Job` |
| Backpressure | n/a | Pull is inherently demand-driven | Suspending `emit` |
| Threading | Caller's thread | Caller's thread | `flowOn` / dispatchers |
| Use for | Ordinary domain lists | Large/infinite CPU pipelines | Anything async or lifecycle-scoped |

> 🌍 **Real-world analogy:** `Iterable` is a **factory assembly line with storage bins between every station**—Station 1 processes all 1,000 parts into Bin A before Station 2 even wakes up. `Sequence` is a **bucket brigade**—Person 3 asks Person 2 for *one* bucket, Person 2 asks Person 1 for *one* bucket, and as soon as the fire is out (`first { }`), everyone stops immediately without pumping the rest of the pond.

**Step-by-step dry run: `listOf(10, 25, 40, 50).filter { it > 20 }.map { it * 2 }.first()` — Eager `Iterable` vs Lazy `Sequence`**

| Step | Eager `Iterable` (`list.filter.map.first`) | Lazy `Sequence` (`list.asSequence().filter.map.first`) | Allocation & Work Ledger |
|---|---|---|---|
| **1. `filter { it > 20 }`** | Walks all 4 elements (`10, 25, 40, 50`); allocates `ArrayList` `[25, 40, 50]`. | Creates `FilteringSequence` wrapper object. **0 elements tested.** | **Iterable:** 4 predicate calls + 1 `ArrayList` alloc.<br/>**Sequence:** 1 tiny wrapper object. |
| **2. `map { it * 2 }`** | Walks all 3 filtered items (`25, 40, 50`); allocates `ArrayList` `[50, 80, 100]`. | Creates `TransformingSequence` wrapper object. **0 elements mapped.** | **Iterable:** 3 transform calls + 1 `ArrayList` alloc.<br/>**Sequence:** 1 tiny wrapper object. |
| **3. `first()` pull #1** | Reads index `0` from the second `ArrayList` (`50`) and discards both intermediate lists. | Pulls `10` → fails `filter` (`10 > 20` is false). Immediately pulls next element `25`. | **Sequence:** 1st element rejected in place; 0 list allocations. |
| **4. `first()` pull #2** | *(Already finished in Step 3 after doing all work upfront.)* | Pulls `25` → passes `filter` → `map` computes `50` → `first()` returns `50` and **stops**. Elements `40` and `50` are never touched! | **Total Calls:** Iterable = 7 ops + 2 lists; Sequence = 3 ops + 0 lists. |

> 🔗 **Curiosity Bridge:** Sequences eliminate intermediate `ArrayList`s during transformations, but what about the collections you *keep* in memory long-term—like caches, lookup tables, and UI state? Next, let's see how Android's compact collections (`ArrayMap`, `SparseArray`, `ScatterMap`) and `PersistentList` trade CPU instructions for dramatically lower heap footprints.

### 6 · ⚠️ Caveats & gotchas
- **A sequence does not move work off the main thread.** If `decodeHeader` blocks, the main thread
  blocks — laziness only changes *when*, never *where*.
- Iterating a sequence twice re-runs the whole chain. If the source is a network cursor or a reader,
  the second pass may return nothing or throw. If it is pure, you just paid twice.
- `sorted`, `distinct`, `groupBy`, `chunked`, and `windowed` all buffer. Never call `sorted()` on an
  infinite sequence.
- `Sequence` has no `size`. `count()` consumes the whole thing, so `if (seq.count() > 0)` both drains
  the sequence and is slower than `seq.any()`.
- Debugging is harder: a breakpoint in `map { }` fires interleaved with `filter { }`, not in stage
  order. That interleaving *is* the proof laziness is working.

### 7 · 🧠 Misconceptions
- **"Lazy means asynchronous."** `Sequence` is lazy and 100 % synchronous. `Flow` is the async one.
- **"Sequences are faster."** They allocate less. Below roughly a few hundred elements with a shallow
  chain, less allocation loses to more dispatch. Benchmark at your real N.
- **"`generateSequence { }` needs `constrainOnce()`."** The no-seed overload already applies it. The
  *seeded* overload is the replayable one.
- **"Stateful sequence operators are still O(1) memory."** `sorted()` holds the entire input.
- **"`asSequence()` fuses everything."** It removes *intermediate collections*. It does not fuse the
  per-element work into a single loop body — that is exactly what makes it slower on small inputs.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Memory | No intermediate collections for stateless stages | One wrapper + one iterator object per stage per iteration |
| CPU | Short-circuiting skips work entirely | Megamorphic `hasNext`/`next`; no cross-stage inlining |
| Sources | Handles infinite and generated sources | No `size`, no random access, no re-use guarantee |
| Semantics | Simple: one interface, one method | No cancellation, no threading, no backpressure protocol |
| Readability | Identical operator names to `Iterable` | Hides that `sorted()` silently buffers everything |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Thousands of items, ≥3 stateless stages | `asSequence()` … `toList()` | Eager chain |
| Expensive transform + `first`/`any`/`take(n)` | Sequence — the transform runs only until the match | `map { }.first { }` |
| Reading a large file line by line | `File.useLines { it.filter { … }.toList() }` | `readLines()` (whole file in memory) |
| Infinite / generated series (backoff, pagination keys) | `generateSequence(seed) { … }` | A `while (true)` loop with manual state |
| Under ~100 elements | Plain eager operators | `asSequence()` cargo cult |
| Anything async, cancellable, or lifecycle-bound | `Flow` — see [03 · Coroutines & Flow](03-coroutines-and-flow.md) | Blocking sequence on the main thread |
| Chain ends in `sorted()` / `groupBy` on huge data | Aggregate at the data source (SQL) | Buffering the whole set in the sequence |

### 10 · 🔍 How to observe it
- Put a `println` (or a `Log.d`) in every stage and run the eager and lazy versions side by side. Eager
  prints all stage-1 lines, then all stage-2; lazy interleaves `1,2,3 · 1,2,3`. That is the whole
  concept in one run.
- Memory Profiler: the lazy version shows **fewer `ArrayList`/`Object[]`** and **more**
  `TransformingSequence$iterator$1` / `FilteringSequence$iterator$1` objects. If the second column
  grows faster than the first shrinks, the sequence is a loss.
- Benchmark three sizes — 20, 1 000, 100 000 — in a **release** build. Debug builds disable R8 and
  systematically flatter sequences.
- Verify laziness with `constrainOnce()` in a test: if the code under test iterates twice, it throws.

### 11 · 📚 References
- [Kotlin — Sequences](https://kotlinlang.org/docs/sequences.html)
- [Kotlin API — `constrainOnce()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.sequences/constrain-once.html)
- [Kotlin API — `generateSequence()` (both overloads)](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.sequences/generate-sequence.html)
- [Kotlin — Inline functions](https://kotlinlang.org/docs/inline-functions.html)
- [Android — Macrobenchmark overview](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)

---
## Android's memory-optimised collections

### 1 · In one line
**`ArrayMap`, `ArraySet`, and the `SparseArray` family replace per-entry hash nodes and boxed keys
with two parallel arrays plus a binary search — trading O(1) lookup for far fewer objects.**

### 2 · The problem it solves
A `HashMap<Integer, ViewHolder>` with 10 entries is not one object. It is: the `HashMap`, a
`Node[]` table of 16, ten `HashMap$Node` objects (~32 B each with header, hash, two refs, next), and
ten boxed `java.lang.Integer` keys for any value outside the −128..127 cache. That is ~22 objects and
several hundred bytes to store ten int→object pairs. Multiply by every view-type map, resource
cache, attribute map, and per-item state bag in a framework, and object *count* — which drives GC
mark time, not just heap size — becomes the dominant cost. On entry-level devices with small heaps
this was the difference between smooth scrolling and visible GC pauses.

### 3 · Why it was designed this way
The constraint was **object count and boxing on a device where GC pauses are user-visible**, and the
observation that the overwhelming majority of framework maps are *tiny* (view IDs, adapter view
types, attribute lookups, per-child layout state). For n = 8, an O(log n) binary search over a dense
`int[]` costs ~3 compares in cache-resident memory; an O(1) hash lookup costs a hash, a mask, a
pointer chase to a `Node`, and an `equals`. Google chose the algorithmically "worse" structure
because at small n the constant factors and the allocation savings dominate. It is a deliberate
memory-for-CPU trade, documented as such.

### 4 · 🏗️ How it works internally
- **`ArrayMap` / `SimpleArrayMap`** hold two arrays: `int[] mHashes` (sorted) and `Object[] mArray`
  where key *i* is at `2*i` and value *i* at `2*i + 1`. `get` binary-searches `mHashes`, then walks
  outward from the hit comparing keys with `equals` to resolve hash collisions. `put` finds the
  insertion index and `System.arraycopy`s everything after it — **O(n) per insert**. Growth is
  amortised like `ArrayList`.
- **`ArraySet`** is the same idea with a single `Object[]`.
- **`SparseArray<E>`** holds `int[] mKeys` (sorted) and `Object[] mValues`. There is no boxing of the
  key at all — this is its main advantage over `ArrayMap<Int, E>`, which stores keys as objects.
- **`SparseArray` tombstones.** `remove`/`delete` does **not** shift the arrays. It writes a private
  `DELETED` sentinel into `mValues[i]` and sets `mGarbage = true`. Compaction happens lazily inside
  `gc()`, which is triggered by `size()`, `keyAt()`, `valueAt()`, `indexOfKey()`, and growth. Two
  consequences: (a) a deleted entry keeps its **value object alive** until the next compaction — a
  real retention source if the values are Bitmaps or Views; (b) `size()` is not free after deletions.
- **`SparseIntArray` / `SparseLongArray` / `SparseBooleanArray`** hold two *primitive* arrays and box
  nothing at all. `LongSparseArray` does the same for `long` keys.
- **The `Integer` cache.** `Integer.valueOf` returns cached instances for **−128..127** only.
  Autoboxing a view ID, a timestamp, or a remote ID allocates. This is why `Map<Int, T>` is a much
  worse deal than it looks in Kotlin, where the boxing is invisible in source.
- **Pooling is version-specific — do not rely on it.** The old `android.util.ArrayMap` kept static
  free-lists (`mBaseCache`, `mTwiceBaseCache`) of discarded 4- and 8-entry arrays. Current AndroidX
  `SimpleArrayMap`/`ArrayMap` (rewritten in Kotlin for KMP) **no longer keep those caches**. 🟡 Any
  claim about array pooling is platform- and version-specific; verify against the version you ship.
- **What AndroidX recommends now.** For general-purpose performance the `androidx.collection`
  artifact ships **`ScatterMap`/`MutableScatterMap`** (and `ObjectList`, `ScatterSet`) — an
  open-addressing hash table with metadata bytes, no per-entry node objects, and no `ArrayMap`
  shifting cost. It is the modern default for a fast map that is not tiny; `ArrayMap` remains the
  memory-minimal choice for genuinely small maps and for Java-`Map`-interface interop.

### 5 · Example
```kotlin
// ❌ 10 Node objects + 10 boxed Integers (view IDs are far outside the Integer cache).
private val layoutForViewType = HashMap<Int, Int>()

// ✅ Two int[] arrays. Zero objects per entry, zero boxing.
private val layoutForViewType = SparseIntArray(8).apply {
    put(TYPE_HEADER,  R.layout.row_header)
    put(TYPE_MESSAGE, R.layout.row_message)
}
val layoutRes = layoutForViewType.get(viewType, R.layout.row_unknown)  // default avoids 0

// ✅ Small object-keyed map, e.g. per-feature flags on a config screen.
private val overrides = ArrayMap<String, Boolean>(8)

// ⚠️ Tombstone retention: after remove(), the Bitmap is still strongly reachable
//    until the next compaction pass. Call size() (or clear()) if it matters.
private val thumbs = SparseArray<Bitmap>()
fun evict(id: Int) {
    thumbs.remove(id)      // writes DELETED sentinel; value NOT released yet
    thumbs.size()          // triggers gc() → compacts and drops the reference
}

// 🟠 20 000 entries with heavy churn: every put() arraycopies. Use a hash map.
private val usersByRemoteId = HashMap<Long, User>(20_000)   // or MutableScatterMap
```

### 6 · ⚠️ Caveats & gotchas
- **Insertion cost is O(n).** Building a 5 000-entry `ArrayMap` by repeated `put` is O(n²) in
  `arraycopy`. These are lookup structures for small, mostly-static maps.
- `SparseArray.get(key)` returns `null` for a missing key; `SparseIntArray.get(key)` returns **`0`**,
  which is indistinguishable from a stored `0`. Always use the two-argument `get(key, defaultValue)`.
- `SparseArray` iterates in **ascending key order**, never insertion order. Code that assumed
  insertion order will reorder your UI.
- `ArrayMap` order is by *hash*, which is arbitrary and unstable across runs for objects with
  identity hash codes.
- `SparseArray` implements no standard collection interface — no `Map`, no `Iterable`. Use the
  `androidx.core` KTX extensions (`forEach`, `keyIterator`, `valueIterator`, `contains`) rather than
  writing index loops.
- These are `androidx.collection` / `android.util` types: they leak Android into modules you may
  later want to share with KMP or unit-test on the JVM. `SparseArray` in particular is unavailable in
  plain JVM unit tests without Robolectric.

### 7 · 🧠 Misconceptions
- **"O(log n) is worse than O(1), so `HashMap` always wins."** At n ≤ ~100, three cache-resident
  compares beat a hash + pointer chase, and you saved n node allocations. Big-O describes the tail,
  not the common case.
- **"Kotlin doesn't box, so `Map<Int, T>` is fine."** Kotlin generics are erased to `Object` exactly
  like Java's. `Map<Int, T>` boxes every key outside −128..127.
- **"`ArrayMap` is a faster `HashMap`."** It is a *smaller* one. Its inserts are strictly worse.
- **"`remove()` frees the value."** `SparseArray` writes a tombstone; the value stays reachable until
  compaction.
- **"`ArrayMap` still pools its arrays, so allocation is free."** That was old platform behaviour;
  current AndroidX does not. Never build a performance argument on it.

### 8 · ✅❌ Pros & cons
| Structure | ✅ Pros | ❌ Cons |
|---|---|---|
| `SparseArray` / `SparseIntArray` | No boxing, no entry objects, dense arrays, great locality | O(log n) get, O(n) insert, ascending-key order only, not a `Map`, tombstones retain values |
| `ArrayMap` / `ArraySet` | No entry nodes; implements `Map`/`Set`; good for ≤ a few hundred entries | O(n) insert/remove; hash-ordered; entry-set iterator reuses one object |
| `HashMap` | O(1) average; standard; predictable at any size | One `Node` + boxed primitive keys per entry |
| `MutableScatterMap` | Open addressing, no per-entry nodes, AndroidX's modern perf recommendation | Not a `java.util.Map`; newer API surface; less familiar to reviewers |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Small `int`→object map (view types, resource IDs, per-child state) | `SparseArray` | `HashMap<Int, T>` |
| Small `int`→`int` map | `SparseIntArray` | `HashMap<Int, Int>` (two boxes per entry) |
| Small object-keyed map that must be a `Map` | `ArrayMap` | `HashMap` for ≤ ~100 mostly-static entries |
| Large or write-heavy map | `HashMap`, or `MutableScatterMap` when you don't need the `Map` interface | `ArrayMap` (O(n) inserts) |
| Bounded cache with eviction | `androidx.collection.LruCache` | Hand-rolled `SparseArray` + manual eviction |
| Module that must stay platform-neutral / KMP | `HashMap` / `MutableScatterMap` (`androidx.collection` is multiplatform) | `android.util.SparseArray` |

### 10 · 🔍 How to observe it
- **Heap dump → Analyzer**, filter by class: compare counts of `java.util.HashMap$Node` and
  `java.lang.Integer` before and after switching. A drop in *object count* is the win you are buying.
- Instrument a microbenchmark at n = 4, 16, 64, 256, 1 024 for get/put/remove. The crossover is
  workload-specific; publish your numbers in the PR rather than citing folklore.
- To confirm tombstone retention, hold a heap dump after `remove()` without calling `size()` — the
  value is still referenced by the `mValues` array.
- Read the actual sources when growth/caching policy matters: AndroidX `collection` is open source and
  its release notes document the Kotlin rewrite.

### 11 · 📚 References
- [Android reference — `SparseArray`](https://developer.android.com/reference/android/util/SparseArray)
- [Android reference — `SparseIntArray`](https://developer.android.com/reference/android/util/SparseIntArray)
- [Android reference — `androidx.collection.ArrayMap`](https://developer.android.com/reference/androidx/collection/ArrayMap)
- [Android reference — `androidx.collection.SimpleArrayMap`](https://developer.android.com/reference/androidx/collection/SimpleArrayMap)
- [Android reference — `androidx.collection.ArraySet`](https://developer.android.com/reference/androidx/collection/ArraySet)
- [Android reference — `androidx.collection.MutableScatterMap`](https://developer.android.com/reference/kotlin/androidx/collection/MutableScatterMap)
- [AndroidX `collection` package summary](https://developer.android.com/reference/kotlin/androidx/collection/package-summary)
- [AndroidX Collection release notes](https://developer.android.com/jetpack/androidx/releases/collection)
- [Android reference — `java.lang.Integer` (valueOf cache)](https://developer.android.com/reference/java/lang/Integer)

---

## kotlinx.collections.immutable & Compose stability

### 1 · In one line
**`PersistentList` gives you a genuinely immutable collection whose "modified copy" shares almost all
of its internal nodes with the original, so `add` is ~O(log₃₂ n) instead of O(n).**

### 2 · The problem it solves
Once you accept that [`List` is only read-only](#collections-read-only-vs-immutable), publishing
immutable UI state means copying: `state.copy(items = state.items + newItem)` allocates a whole new
array every keystroke. For a 1 000-item list that is 1 000 reference copies per emission. The
alternative — sharing a mutable list — reintroduces exactly the aliasing bug. Persistent collections
break the dilemma: real immutability *and* cheap derivation.

### 3 · Why it was designed this way
The design comes from Clojure's persistent vectors and Bagwell's HAMT. The constraint is that
immutability must not cost O(n) per edit, or nobody will use it in a UI loop. The solution is a
**tree with a very wide branching factor (32)**: a list of one million elements is only four levels
deep, so replacing one element rewrites four nodes and shares everything else. Kotlin split the API
into two contracts on purpose: `ImmutableList` is *only* a promise ("this will never change"), while
`PersistentList` adds the derivation operators (`add`, `remove`, `set`, `mutate`) that return new
instances. You can accept `ImmutableList` in an API without forcing the tree implementation.

### 4 · 🏗️ How it works internally
- **`ImmutableList<E> : List<E>`** — no new methods, just the guarantee. **`PersistentList<E> : ImmutableList<E>`**
  adds `add(e): PersistentList<E>`, `removeAt`, `set`, `addAll`, and `builder()`/`mutate { }`.
- `persistentListOf()` returns a compact small-vector implementation while the size fits in one node
  (32 elements); beyond that it becomes a **bit-partitioned vector trie**: 32-way branching, index
  bits consumed 5 at a time, tail optimisation so appends usually touch only the tail node.
- `persistentHashMapOf()` / `persistentSetOf()` use a **CHAMP/HAMT** trie — a hash-array-mapped trie
  with a bitmap per node, so a node stores only its occupied slots.
- **Structural sharing:** `old.add(x)` allocates the path from root to the changed leaf — roughly
  log₃₂ n nodes — and points every other child at the *same* objects the old list references. Both
  versions remain valid and independent forever.
- `mutate { }` / `builder()` batch many edits against a transient structure and freeze once, so
  building a 10 000-element list is not 10 000 tree rewrites.
- **Why Compose wants them — stated precisely.** Since **Kotlin 2.0.20, strong skipping is on by
  default**. With strong skipping, *all restartable composables become skippable*, and the runtime
  decides whether to skip by comparing each parameter with its previous value:
  **unstable parameters are compared using instance equality (`===`)**, **stable parameters using
  `Object.equals()`**. `kotlin.collections.List` is unstable (the compiler cannot prove an arbitrary
  `List` won't change), so a `List` parameter only skips when the *identical object* is passed again —
  a `data class copy()` that rebuilds the list breaks it. `ImmutableList`/`PersistentList` are on the
  compiler's known-stable list, so they are compared by `equals()`. The accurate claim is therefore:
  persistent collections **restore value-based comparison and stability**, not "enable skipping" —
  strong skipping already made the composable skippable.
- **`buildList` is not a substitute.** Its result is read-only and structurally frozen, **not deeply
  immutable**, and its runtime type is not on the compiler's stable list.

### 5 · Example
```kotlin
// build.gradle.kts
// implementation("org.jetbrains.kotlinx:kotlinx-collections-immutable:<check-release-notes>")

// ❌ Unstable parameter: compared with ===, so this recomposes whenever the
//    parent rebuilds the list, even if the contents are identical.
@Composable
fun ChipRow(tags: List<String>) { /* … */ }

// ✅ Stable parameter: compared with equals(), so an equal list skips.
@Composable
fun ChipRow(tags: ImmutableList<String>) { /* … */ }

// ✅ State holder: O(log32 n) derivation, no defensive copies, no aliasing.
data class FeedState(
    val cards: PersistentList<Card> = persistentListOf(),
    val dismissed: PersistentSet<CardId> = persistentSetOf(),
)

class FeedViewModel : ViewModel() {
    private val _state = MutableStateFlow(FeedState())
    val state: StateFlow<FeedState> = _state.asStateFlow()

    fun dismiss(id: CardId) = _state.update { s ->
        s.copy(
            cards = s.cards.removeAll { it.id == id },  // new list, shares untouched nodes
            dismissed = s.dismissed.add(id),
        )
    }

    // ✅ Batch: one freeze instead of N tree rewrites.
    fun appendPage(page: List<Card>) = _state.update { s ->
        s.copy(cards = s.cards.mutate { it.addAll(page) })
    }
}

// ❌ Looks immutable, is not: read-only + structurally frozen, and Card is mutable.
val frozen = buildList { addAll(page) }   // still an unstable List<Card> to Compose
```

```mermaid
flowchart LR
  subgraph v1["list v1 (size 40)"]
    R1[root] --> A[node A 0-31]
    R1 --> B[node B 32-39]
  end
  subgraph v2["list v2 = v1.add(x)"]
    R2[root'] --> A
    R2 --> B2["node B' 32-40"]
  end
  A -.->|shared, not copied| A
```

### 6 · ⚠️ Caveats & gotchas
- 🧪 The library is still versioned **below 1.0**. Binary compatibility is not guaranteed across
  releases — do not expose its types in the public API of a library you publish to other teams
  without pinning and testing. Inside an app module it is fine.
- Stability is **not transitive by magic**: `ImmutableList<MutableThing>` is a stable container of
  unstable elements. `equals()` on the list calls `equals()` on the elements, so a mutable element
  with identity equality still forces recomposition.
- Per-element overhead is higher than `ArrayList` — trie nodes plus indirection. For a 5-element
  list, `persistentListOf` is *more* memory than `listOf`. The win is derivation, not storage.
- `PersistentList.add` in a tight loop is n tree rewrites. Use `mutate { }` / `builder()`.
- Random access is O(log₃₂ n), not O(1). Irrelevant for UI, relevant for numeric inner loops.
- `@Immutable`/`@Stable` are **promises you make to the compiler**. Annotating a class that actually
  mutates produces stale UI with no error — a genuinely nasty class of bug.

### 7 · 🧠 Misconceptions
- **"Persistent collections enable skipping."** Strong skipping (default since Kotlin 2.0.20) already
  makes restartable composables skippable. What persistent collections change is *how the parameter
  is compared*: `equals()` instead of `===`.
- **"`ImmutableList` and `PersistentList` are the same."** `ImmutableList` is only a contract;
  `PersistentList` adds the copy-with-sharing operators.
- **"Immutable means every operation copies everything."** That is the whole point of structural
  sharing: only the path to the change is rebuilt.
- **"`buildList`/`toList` gives me Compose stability."** They return ordinary `List` — still unstable
  to the compiler.
- **"Marking the class `@Immutable` fixes my recomposition."** Only if it is actually immutable.
  Otherwise you have replaced a performance problem with a correctness one.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Derivation | `add`/`remove`/`set` ~O(log₃₂ n) with sharing | Each edit still allocates the root-to-leaf path |
| Correctness | True immutability — safe to share across threads and layers with no defensive copies | Pre-1.0 API surface (🧪) |
| Compose | Known-stable → parameters compared by `equals()` | Element types must also be stable or the comparison is worthless |
| Memory | Versions share nodes instead of duplicating arrays | Higher constant per element than `ArrayList` at small n |
| Ergonomics | Reads like a normal `List`; `mutate { }` for batches | Extra dependency; `toPersistentList()` conversions at boundaries |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| List inside Compose UI state | `ImmutableList` in the composable signature, `PersistentList` in the state class | `List` + hoping `===` holds |
| Frequent incremental edits to shared state | `PersistentList` / `PersistentMap` | `state.copy(items = items + x)` (O(n) per edit) |
| Bulk build then publish once | `persistentListOf().mutate { }` or build an `ArrayList` and `toPersistentList()` | N sequential `add` calls |
| Local, single-threaded, never published | `ArrayList` / `buildList` | Persistent collections (pure overhead here) |
| Public API of a published library | Plain `List`, or convert at the boundary | Exposing pre-1.0 `kotlinx.collections.immutable` types |
| Numeric buffer with random access in a loop | `IntArray` — see [Arrays](#arrays--primitive-arrays) | Any trie-backed structure |

### 10 · 🔍 How to observe it
- **Compose compiler metrics**: enable the compiler's reports in the `composeCompiler { }` block and
  read the generated `*-composables.txt` — each parameter is marked `stable`/`unstable` and each
  function `skippable`/`restartable`. This is the ground truth, not intuition.
- **Layout Inspector → Recomposition counts**: switch the parameter type from `List` to
  `ImmutableList` and watch the count for the unchanged subtree stop climbing.
- Prove sharing in a test: build `a = persistentListOf(…)`, `b = a.add(x)`, assert
  `a[0] === b[0]` and that `a.size` is unchanged.
- Memory Profiler: compare allocation volume for `list + item` vs `persistentList.add(item)` at
  n = 10 000 — the eager copy allocates an array of 10 000 refs, the persistent add allocates a
  handful of nodes.

### 11 · 📚 References
- [kotlinx.collections.immutable (GitHub)](https://github.com/Kotlin/kotlinx.collections.immutable)
- [Android — Strong skipping mode](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)
- [Android — Fix stability issues](https://developer.android.com/develop/ui/compose/performance/stability/fix)
- [Kotlin — Collections overview](https://kotlinlang.org/docs/collections-overview.html)

---

## Arrays & primitive arrays

### 1 · In one line
**`IntArray` compiles to a JVM `int[]`; `Array<Int>` compiles to `Integer[]` — same source shape,
roughly 4 bytes per element versus a 16-byte object plus a reference.**

### 2 · The problem it solves
Generics on the JVM are erased to `Object`, so a `List<Int>` or `Array<Int>` cannot hold raw `int`s —
every element must be boxed. For a 1080p bitmap that is 2 073 600 `Integer` objects instead of one
8 MB `int[]`. Kotlin's specialised array types (`IntArray`, `LongArray`, `FloatArray`, `DoubleArray`,
`ByteArray`, `ShortArray`, `CharArray`, `BooleanArray`) exist purely so you can express "primitive
array" in a language whose generic arrays cannot.

### 3 · Why it was designed this way
Kotlin deliberately did **not** unify arrays with `List`, and deliberately made `Array<T>`
**invariant**, both to fix a Java design flaw. Java arrays are covariant (`Object[] a = new String[1]`
compiles), which means every array store needs a runtime type check and can throw
`ArrayStoreException`. Kotlin's invariance moves that error to compile time inside Kotlin code. The
cost is ergonomic: nine separate array types, no shared supertype with `List`, and manual conversions.
That is the trade Kotlin accepted to keep primitive arrays as fast as Java's.

### 4 · 🏗️ How it works internally
- `IntArray(n)` → `new int[n]`, zero-filled, one object, `4n + 16` bytes-ish. `Array<Int>(n) { 0 }` →
  `new Integer[n]` plus up to n `Integer` objects (values −128..127 come from the shared cache).
- `arrayOfNulls<T>(n)` produces `Array<T?>` backed by `Object[]`/`T[]` filled with `null`. It is the
  only way to make a reference array without an initialiser lambda — `Array<T>(n) { … }` requires one
  because Kotlin's type system will not hand you an array of non-null `T` full of nulls.
- **Array covariance hazard.** Kotlin's `Array<T>` is invariant, so `val a: Array<Any> = arrayOf("x")`
  does not compile. But the JVM array *object* is still covariant, and Java code (or a platform type
  returned from Java) can hand you a `String[]` typed as `Object[]`; storing an `Int` into it throws
  `ArrayStoreException` at runtime. The declaration-site `out` projection `Array<out T>` (used by
  `arrayOf`'s own signature and by many stdlib functions) is read-only for exactly this reason.
- `Array<T>` and primitive arrays share **no** supertype: `IntArray` is not an `Array<Int>` and not a
  `Collection`. That is why the stdlib duplicates every operator for each array type.
- `IntArray.toList()` boxes every element into an `ArrayList<Integer>`. `IntArray.asList()` does not
  exist — the conversion is inherently lossy in performance terms.
- **Equality is identity.** `intArrayOf(1) == intArrayOf(1)` is `false`. Use `contentEquals` /
  `contentHashCode`, or `contentDeepEquals` for nested arrays. This is the root cause of the
  [data-class-with-array trap](#equality--hashing).
- `vararg x: Int` is an `IntArray` parameter; the spread operator `*array` **copies** the array at the
  call site, so `f(*big)` in a loop is a hidden O(n) allocation per call.
- Arrays are fixed-size but their **elements are always mutable**, even in a `val`. There is no
  read-only array type.

### 5 · Example
```kotlin
// ✅ One int[] — the only sane shape for pixel data.
val pixels = IntArray(bitmap.width * bitmap.height)
bitmap.getPixels(pixels, 0, bitmap.width, 0, 0, bitmap.width, bitmap.height)

// ❌ Same data, ~2M Integer objects and 2M references. Will OOM on a mid-range device.
val boxedPixels: Array<Int> = Array(bitmap.width * bitmap.height) { 0 }

// ✅ Audio and sensor buffers are primitive by nature.
val samples = ShortArray(bufferSizeInShorts)
audioRecord.read(samples, 0, samples.size)
val gravity = FloatArray(3)          // SensorEvent.values is a FloatArray

// ✅ Reference array that starts empty.
val holders: Array<ViewHolder?> = arrayOfNulls(spanCount)

// ❌ Array equality is identity — this cache never hits.
data class CacheKey(val salt: ByteArray, val version: Int)
// ✅ Either override equals/hashCode with contentEquals/contentHashCode…
data class CacheKey(val salt: ByteArray, val version: Int) {
    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        if (other !is CacheKey) return false
        return version == other.version && salt.contentEquals(other.salt)
    }
    override fun hashCode(): Int = 31 * salt.contentHashCode() + version
}
// …or, simpler and safer, use a value type that already has value equality:
//    okio.ByteString, or a hex String, or List<Byte> if the size is small.

// ⚠️ Spread copies. Inside a loop this allocates a fresh IntArray every iteration.
fun log(vararg codes: Int) { /* … */ }
repeat(1_000) { log(*errorCodes) }   // 1 000 array copies
```

### 6 · ⚠️ Caveats & gotchas
- `Array<Int>` in a public API signature is almost always a mistake — reviewers read it as "array of
  ints" and it is "array of boxed Integer references".
- `IntArray` in a `data class` breaks `equals`, `hashCode`, **and** `toString` (which prints
  `[I@1a2b3c`). The compiler will not warn you; the IDE may.
- `arrayOf<Int>(…)` silently produces `Integer[]`. Only the specialised constructors/factories
  (`intArrayOf`, `IntArray(n)`) give you primitives.
- `.size` on an array vs `.size` on a collection look identical, but arrays have no `isEmpty()` on
  older API surfaces of some Java types — and no `add`/`remove` at all.
- Copying: `copyOf(newSize)` allocates; `copyInto` writes into an existing destination and is the
  allocation-free form for hot loops.
- Arrays cross the JNI/`ByteBuffer` boundary directly; boxed arrays do not, and every framework API
  that takes bulk data (`Bitmap.getPixels`, `AudioTrack.write`, `MessageDigest.digest`,
  `Parcel.writeIntArray`) takes a primitive array.

### 7 · 🧠 Misconceptions
- **"`Array<Int>` and `IntArray` are the same with different syntax."** One is `Integer[]`, the other
  `int[]`. Roughly a 5× memory difference plus GC pressure.
- **"Kotlin arrays are covariant like Java's."** `Array<T>` is invariant in Kotlin; the covariance
  hazard only reaches you through Java interop or `Array<out T>` positions.
- **"`val myArray` makes it read-only."** `val` freezes the reference. `myArray[0] = 9` compiles.
- **"Arrays are always faster than lists."** For domain objects, `ArrayList<T>` is the same
  `Object[]` underneath plus a size field, with a far better API. Primitive arrays win; reference
  arrays rarely do.
- **"`==` on arrays compares contents."** It compares references. `contentEquals` compares contents.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| `IntArray`/`FloatArray`/`ByteArray` | ~4–8 bytes/element, no per-element object, JNI/`ByteBuffer`-compatible, tight indexed loops | Fixed size; no collection API; nine separate types |
| `Array<T>` | Fixed-layout reference storage; required by `vararg` and some Java APIs | Same memory as `ArrayList` with a worse API; identity equality |
| `Array<Int>` | — | Boxes every element; almost never what you want |
| Invariance | `ArrayStoreException` becomes a compile error in Kotlin code | Cannot pass `Array<String>` where `Array<Any>` is expected without `out` |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Pixels, audio samples, sensor values, crypto bytes | `IntArray` / `ShortArray` / `FloatArray` / `ByteArray` | `List<Int>` or `Array<Int>` |
| Binary data you will compare, hash, or use as a map key | `okio.ByteString` (immutable, value equality) | `ByteArray` in a `data class` |
| Fixed-size slot table (span heads, per-column state) | `arrayOfNulls<T>(n)` | `MutableList<T?>` you must pre-fill |
| Ordinary domain collection | `List<T>` / `ArrayList<T>` | `Array<T>` — you gain nothing and lose the API |
| Repeatedly forwarding a `vararg` | Pass the array as a normal parameter | `f(*array)` in a loop (copies each call) |
| Growing a primitive buffer | `ByteArrayOutputStream`, `okio.Buffer`, or `copyInto` into a pre-sized array | `array + element` (allocates a new array per element) |

### 10 · 🔍 How to observe it
- **Memory Profiler → allocations**: a spike of `java.lang.Integer` next to an `Object[]` is a boxed
  array. `int[]` shows as a single large allocation.
- Decompile (**Tools → Kotlin → Show Kotlin Bytecode → Decompile**) and read the field type: `int[]`
  versus `Integer[]` settles every argument in one look.
- Add a unit test asserting `contentEquals` semantics for any array-bearing key type — it fails
  immediately if someone reintroduces the `data class` default.
- APK Analyzer: primitive-array-heavy code often *shrinks* dex because boxing helpers disappear.

### 11 · 📚 References
- [Kotlin — Arrays (incl. primitive-type arrays)](https://kotlinlang.org/docs/arrays.html)
- [Android reference — `java.lang.Integer`](https://developer.android.com/reference/java/lang/Integer)
- [Android — Manage your app's memory](https://developer.android.com/topic/performance/memory-overview)
- [Kotlin — Equality](https://kotlinlang.org/docs/equality.html)

---

## Strings & text

### 1 · In one line
**A `String` is an immutable sequence of UTF-16 *code units* — which is not characters, not code
points, and not what the user calls "one letter".**

### 2 · The problem it solves
Text on a phone must be simultaneously: cheap to concatenate in a loop, safe to share across threads,
comparable and hashable for use as a map key, styleable (bold spans, click spans, emoji), and correct
in Turkish, Thai, and Arabic. No single representation does all of that, so the JVM/Android stack
splits the job: `String` for immutable values, `StringBuilder` for mutation, `CharSequence` for the
common read interface (so a `TextView` accepts a `SpannableString` and a `String` alike), `Regex` for
matching, and `Locale` for anything culture-sensitive.

### 3 · Why it was designed this way
`String` immutability is what makes it safe to intern, cache the hash code, share across threads
without synchronisation, and use as a `HashMap` key. The consequence is that `a + b` must allocate,
which is why `StringBuilder` exists and why the compiler rewrites concatenation. UTF-16 is a 1990s
decision that predates code points above U+FFFF; every "why is `"👍".length == 2`" bug traces back to
it. Android APIs take `CharSequence` rather than `String` specifically so styled and editable text can
flow through the same call without a conversion.

### 4 · 🏗️ How it works internally
- **Interning.** String *literals* are interned: the constant pool guarantees one instance per
  distinct literal per class loader, so `"ok" === "ok"` is `true`. Runtime-built strings are not:
  `StringBuilder().append("o").append("k").toString() === "ok"` is `false`. `String.intern()` exists
  but is a global table — using it to "save memory" on user data is a classic way to create
  unbounded retention.
- **Concatenation lowering.** Kotlin's `"$a-$b"` does not call `+` repeatedly. On JVM target 9+ the
  compiler emits an `invokedynamic` to `java.lang.invoke.StringConcatFactory`, which lets the runtime
  build an optimal concatenation (often a single right-sized array). On JVM target 1.8 it lowers to a
  `StringBuilder` chain. Either way, **one concatenation is efficient; concatenating inside a loop is
  not** — each iteration produces a fresh `String` and the total is O(n²).
- **`StringBuilder`/`buildString`.** A growable `char[]`/`byte[]` (default capacity 16, growing
  ~2×+2) with `toString()` doing the single final copy. `buildString { }` is an inline wrapper that
  creates the builder, runs your block, and calls `toString()`. `buildString(capacity)` avoids the
  growth copies when you can estimate the size.
- **`trimIndent()` / `trimMargin()`** are ordinary runtime functions: split into lines, compute the
  minimal common indent (or find the margin prefix), drop it, rejoin. That is a full scan plus a list
  of lines plus a new string **on every call**. Hoist multi-line templates into a `val` or a top-level
  constant rather than re-trimming inside a loop.
- **`Regex` compiles a `java.util.regex.Pattern`.** Compilation parses the pattern into a node graph —
  orders of magnitude more expensive than matching a short input. There is **no** compilation cache
  in the JDK or in Kotlin, so `Regex("…")` inside a function recompiles every call. Java's matching
  engine is a **backtracking** NFA, so nested quantifiers over a long non-matching input
  (`(a+)+b` classic) explode exponentially — a real DoS vector when the pattern or the input comes
  from the network. Prefer possessive quantifiers, anchoring, and length limits on untrusted input.
- **`split` differs from Java's.** `String.split(vararg delimiters: String)` in Kotlin is a **literal**
  split — no regex compilation. `split(regex: Regex)` is the regex form. Java's
  `String.split(String)` is always regex, which is why the Java version is slower and surprises people
  with `"a.b".split(".")`. Both allocate a `List<String>` plus one `String` per part.
- **`CharSequence`** is the read-only interface (`length`, `get`, `subSequence`) implemented by
  `String`, `StringBuilder`, `SpannableString`, `SpannableStringBuilder`, and `Editable`. Android APIs
  accept `CharSequence` so a `TextView` can render spans; `TextView.getText()` returning
  `CharSequence` is why `textView.text.toString()` is everywhere.
- **Code units vs code points vs graphemes.** `String.length` counts UTF-16 **code units**. A
  character outside the BMP (most emoji, many CJK extensions) is a surrogate **pair** — two code
  units, one code point. A user-perceived character (**grapheme cluster**) can be many code points:
  a family emoji is several emoji joined by ZWJs; `é` may be `e` + combining acute. Iterate code
  points with `codePointAt`/`offsetByCodePoints`; iterate graphemes with
  `BreakIterator.getCharacterInstance()`. Naïve `substring(0, 10)` splits surrogate pairs and renders
  `�`.
- **Locale-sensitive case mapping.** `lowercase()`/`uppercase()` without a `Locale` use the **default
  locale**. In Turkish (`tr`), `"I".lowercase()` is `"ı"` (dotless) and `"i".uppercase()` is `"İ"`.
  So `header.lowercase() == "content-type"` fails on a Turkish device — the classic *Turkish-i bug*,
  which historically broke real HTTP clients, SQL keyword checks, and file-extension comparisons. Use
  `lowercase(Locale.ROOT)` for anything machine-facing, and the user's locale only for display.

### 5 · Example
```kotlin
// ❌ O(n²): one new String per iteration.
var csv = ""
for (tag in tags) csv += "$tag,"

// ✅ One builder, one final copy. Pre-size when you can estimate.
val csv = buildString(tags.size * 8) {
    tags.forEachIndexed { i, tag -> if (i > 0) append(','); append(tag) }
}
// ✅ Or just:
val csv = tags.joinToString(",")

// ❌ Recompiles the Pattern on every keystroke.
fun isValidHandle(input: String) = input.matches(Regex("^[a-zA-Z0-9_]{3,20}$"))
// ✅ Compile once.
private val HANDLE = Regex("^[a-zA-Z0-9_]{3,20}$")
fun isValidHandle(input: String) = HANDLE.matches(input)

// 🔴 The Turkish-i bug: fails on a device set to Turkish.
if (header.lowercase() == "content-type") { /* never runs in tr-TR */ }
// ✅ Machine-facing text is locale-independent.
if (header.lowercase(Locale.ROOT) == "content-type") { /* … */ }
// ✅ User-facing text uses the user's locale.
val shouted = message.uppercase()   // default locale is correct HERE

// ❌ Splits a surrogate pair → renders as a replacement character.
val preview = caption.take(20)
// ✅ Truncate on grapheme boundaries so emoji and combining marks survive.
fun CharSequence.takeGraphemes(max: Int): String {
    val it = BreakIterator.getCharacterInstance()
    it.setText(this.toString())
    var end = it.first(); var count = 0
    while (count < max && it.next() != BreakIterator.DONE) { end = it.current(); count++ }
    return this.substring(0, end)
}

// ⚠️ Keep spans alive: toString() throws styling away.
fun bind(styled: CharSequence) { titleView.text = styled }        // ✅ spans preserved
fun bindBad(styled: CharSequence) { titleView.text = styled.toString() }  // ❌ plain text
```

### 6 · ⚠️ Caveats & gotchas
- `String.format("%.2f", value)` uses the **default locale**: on a German device it produces `1,50`.
  For machine-readable output use `String.format(Locale.ROOT, …)`; for the UI, prefer
  `NumberFormat`/`DecimalFormat` or `android.icu` formatters.
- `trimIndent()` in a `const`-looking property is still a runtime call. Hoist it out of loops.
- `Regex` objects are immutable and thread-safe, but a `Matcher`/`MatchResult` is **not** — never
  share one across threads.
- `substring` on modern JVMs/ART **copies** (it has not shared the backing array since Java 7), so
  slicing a large string repeatedly is O(n) each time, not free.
- `"".equals(s)` vs `s.isEmpty()` vs `s.isBlank()` are three different questions; `isBlank()` is the
  one that catches `" "` and `"\u00A0"` from user input.
- Comparing user-visible text with `==` ignores Unicode normalisation: `"café"` in NFC and NFD are
  different strings. Normalise with `java.text.Normalizer` before comparing or hashing.
- `toString()` on a `SpannableStringBuilder` in a `TextWatcher` allocates a fresh copy on every
  keystroke — a common source of typing jank.

### 7 · 🧠 Misconceptions
- **"`String.length` is the number of characters."** It is the number of UTF-16 code units. `"👍".length == 2`,
  and a ZWJ family emoji can be 11.
- **"All strings are interned."** Only literals and explicitly `intern()`ed strings.
- **"`+` in a loop is fine, the compiler optimises it."** The compiler optimises *one* concatenation
  expression. A loop is n separate expressions and n strings.
- **"`lowercase()` is a pure function."** It depends on the JVM default locale, which is device state.
- **"`Regex` is cached like in some scripting languages."** Neither the JDK nor Kotlin caches
  compiled patterns. You must hoist them yourself.
- **"`CharSequence` is just a slower `String`."** It is the interface that lets styled, editable, and
  plain text share one API — which is precisely why Android uses it.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Immutability | Thread-safe, cacheable hash, safe map key, internable | Every edit allocates |
| `StringBuilder`/`buildString` | O(n) building; one final copy | Growth copies without a capacity hint; not thread-safe |
| `invokedynamic` concat (JVM 9+) | Runtime picks an optimal strategy; less bytecode than builder chains | Only helps a single expression, never a loop |
| `Regex` | Expressive, immutable, thread-safe | Expensive compile; backtracking blow-ups on adversarial input |
| `CharSequence` | Spans, `Editable`, and `String` share one API | `toString()` silently discards styling |
| UTF-16 | Compact for BMP text; native to the JVM and Android | Surrogate pairs; length ≠ characters ≠ graphemes |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Building text in a loop | `buildString(capacity) { }` or `joinToString` | `+=` in a loop |
| Comparing protocol/DB/auth tokens | `lowercase(Locale.ROOT)` / `equals(other, ignoreCase = true)` | `lowercase()` with the default locale |
| Displaying text to the user | Default locale, `NumberFormat`, `DateTimeFormatter` with a locale | `Locale.ROOT` (renders "wrong" for the user) |
| Validating user input against a pattern | A hoisted `private val … = Regex(…)` | `Regex(…)` inside the function |
| Matching a fixed delimiter | `split(",")` / `startsWith` / `contains` | `split(Regex(","))` |
| Truncating for a preview | `BreakIterator.getCharacterInstance()` | `take(n)` / `substring(0, n)` |
| Untrusted input against a complex pattern | Anchor, bound the length, avoid nested quantifiers | Backtracking-prone patterns on unbounded input |
| Passing styled text through your own APIs | `CharSequence` parameters | `String` parameters (spans die at the boundary) |

### 10 · 🔍 How to observe it
- **Set the device/emulator to Turkish** (`adb shell setprop persist.sys.locale tr-TR` on a debuggable
  build, or Settings → Languages) and run the test suite. Every default-locale case-mapping bug
  surfaces at once. Do the same with German to catch decimal-separator bugs.
- Add a Unicode fixture to your test data — an emoji ZWJ sequence, a combining accent, and an RTL
  string — and assert your truncation and length logic.
- **CPU Profiler** on a typing screen: `Pattern.compile` frames mean an un-hoisted `Regex`;
  `StringBuilder.<init>` storms mean per-keystroke string building.
- Regex safety: run the pattern against a long non-matching input in a unit test with a timeout. If
  it hangs, you have catastrophic backtracking.
- Lint's `DefaultLocale` check flags `lowercase()`/`String.format` without an explicit locale — turn
  it into an error rather than a warning.

### 11 · 📚 References
- [Kotlin — Strings](https://kotlinlang.org/docs/strings.html)
- [Android reference — `java.lang.CharSequence`](https://developer.android.com/reference/java/lang/CharSequence)
- [Android reference — `java.lang.StringBuilder`](https://developer.android.com/reference/java/lang/StringBuilder)
- [Android reference — `java.util.regex.Pattern`](https://developer.android.com/reference/java/util/regex/Pattern)
- [Android reference — `java.text.BreakIterator`](https://developer.android.com/reference/java/text/BreakIterator)
- [Android reference — `java.util.Locale`](https://developer.android.com/reference/java/util/Locale)
- [Android — Localize your app](https://developer.android.com/guide/topics/resources/localization)
- [Kotlin API — `kotlin.text.Regex`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/-regex/)

---
## Equality & hashing

### 1 · In one line
**`==` calls `equals()`, `===` compares references, and `hashCode()` is a within-process bucketing
hint that you must never persist.**

### 2 · The problem it solves
Java's `==` on objects compares references, so `"a" == "a"` being sometimes true (interned literals)
and sometimes false (runtime-built strings) has burned every Java developer once. Kotlin renamed the
operators: `==` is structural (and null-safe), `===` is referential. That single change removes the
most common Java equality bug — but it also means `==` now runs *your* `equals`, so a wrong `equals`
silently corrupts `HashMap`, `distinct`, `DiffUtil`, and Compose skipping.

### 3 · Why it was designed this way
Structural equality is what application code almost always wants, so Kotlin made it the short
operator and pushed identity to the rarer `===`. `a == b` compiles to
`a?.equals(b) ?: (b === null)` — the null handling is generated, which is why you never write
`a != null && a.equals(b)` in Kotlin. `data class` then generates `equals`/`hashCode` from the
**primary constructor properties only**, because that is the only set the compiler can see is part of
the value. Both decisions are good defaults with one sharp edge each: overriding `equals` without
`hashCode`, and arrays as constructor properties.

### 4 · 🏗️ How it works internally
- `a == b` → `a?.equals(b) ?: (b === null)`. When both operands are statically primitive
  (`Int`, `Double`…), it compiles to a primitive comparison with **no** boxing and no `equals` call.
- `a === b` compares references; on primitives it is the same as `==`. Comparing boxed values with
  `===` is the −128..127 `Integer`-cache trap: `val a: Int? = 127; val b: Int? = 127; a === b` is
  `true`, while at `128` it is `false`.
- **The contract** (`java.lang.Object`): `equals` must be reflexive, symmetric, transitive, and
  consistent; `x.equals(null)` is false; and **equal objects must have equal hash codes**. The reverse
  is not required — unequal objects may collide. Violating it does not throw; it makes `HashMap.get`
  return `null` for a key that is demonstrably in the map.
- **`hashCode` in a hash map.** `HashMap` spreads the hash (`h xor (h ushr 16)`) and masks it to a
  bucket index. Two equal objects with different hashes land in different buckets, so lookup fails.
  Two unequal objects with the same hash just share a bucket and are separated by `equals`.
- **The data-class-with-array trap.** `data class` generates `equals` by calling `equals` on each
  property. `Array`/`ByteArray` inherit `Object.equals` — **identity**. So two `data class` instances
  built from byte arrays with identical contents are unequal, their hash codes differ, and every cache
  keyed on them misses 100 % of the time while looking completely correct.
- **Floating point has two different equalities**, and Kotlin documents which one applies. When both
  operands are **statically** known to be `Float`/`Double`, IEEE 754 rules apply: `NaN != NaN`, and
  `-0.0 == 0.0`. When the operands are **not** statically floating-point — `Any`, a generic `T`, a
  nullable `Double?`, or anything inside a collection — `equals`/`compareTo` are used instead, which
  define `NaN` as **equal to itself** and `-0.0` as **less than** `0.0`. Hence
  `listOf(Double.NaN).contains(Double.NaN)` is `true` while `Double.NaN == Double.NaN` is `false`.
- **`hashCode` stability.** `String.hashCode()` is *specified* (`s[0]*31^(n-1) + …`) and therefore
  stable across processes and devices — but it is a 31-bit-ish value with trivially constructible
  collisions. Everything else is not stable: `Object.hashCode()` is identity-based (ART generates and
  caches a per-object value, different every process), `Enum.hashCode()` is identity-based, and any
  generated `hashCode` that mixes in one of those inherits the instability. Persisting a hash code as
  a database primary key, a cache filename, or a sync token produces data that silently stops matching
  after a process restart or an OS upgrade.

### 5 · Example
```kotlin
// 🔴 The array trap. Looks correct, caches never hit, DiffUtil rebinds everything.
data class ThumbKey(val digest: ByteArray, val size: Int)

val a = ThumbKey(byteArrayOf(1, 2, 3), 128)
val b = ThumbKey(byteArrayOf(1, 2, 3), 128)
check(a == b)        // 💥 false — ByteArray.equals is identity
cache[a] = bitmap
cache[b]             // 💥 null

// ✅ Fix 1 — use a value type with real value equality.
data class ThumbKey(val digest: ByteString, val size: Int)   // okio.ByteString

// ✅ Fix 2 — hand-write equals/hashCode with contentEquals/contentHashCode.
class ThumbKey(val digest: ByteArray, val size: Int) {
    override fun equals(other: Any?) = other is ThumbKey &&
        size == other.size && digest.contentEquals(other.digest)
    override fun hashCode() = 31 * digest.contentHashCode() + size
}

// 🔴 Mutable key: the entry becomes unreachable without any exception.
data class Draft(var title: String)
val drafts = hashMapOf(Draft("untitled") to 1)
val key = drafts.keys.first()
key.title = "renamed"            // hashCode changed
check(drafts[key] == 1)          // 💥 false — wrong bucket
check(drafts.size == 1)          // still 1: the entry is there, just unreachable

// ⚠️ Two different float equalities, both correct, both surprising.
println(Double.NaN == Double.NaN)                 // false  — static Double, IEEE 754
println(listOf(Double.NaN).contains(Double.NaN))  // true   — equals() inside a collection
println(0.0 == -0.0)                              // true   — IEEE 754
println(setOf(0.0).contains(-0.0))                // false  — equals() distinguishes them

// 🔴 Never persist a hash code.
val fileName = "thumb_${user.hashCode()}.png"     // different next process launch
// ✅ Persist a stable domain identifier or a real content hash.
val fileName = "thumb_${user.id}.png"
val contentKey = MessageDigest.getInstance("SHA-256").digest(bytes).toHexString()
```

### 6 · ⚠️ Caveats & gotchas
- `data class` uses **only the primary-constructor properties**. A property declared in the body is
  excluded from `equals`/`hashCode`/`toString`/`copy` — which is sometimes exactly what you want and
  always worth a comment.
- A `data class` that inherits from an open class with its own `equals` does **not** call it. Equality
  is generated from the constructor properties, full stop.
- Overriding `equals` without `hashCode` compiles fine and breaks every hash-based structure. Let the
  IDE generate both, or make the class a `data class`.
- `Set<Double>` and `Map<Double, T>` are usable but subtle because of the `equals` semantics above.
  Never use floating-point values as map keys derived from arithmetic.
- Compose skipping and `DiffUtil.areContentsTheSame` both call `equals`. A wrong `equals` therefore
  shows up as "the UI rebinds everything" or "the UI never updates" — rarely as an equality bug.
- `hashCode()` on a large collection is O(n) and recomputed each call; caching a hash-keyed lookup
  on a big list in a hot loop is quietly expensive.

### 7 · 🧠 Misconceptions
- **"`==` compares references like in Java."** In Kotlin `==` is `equals()`; `===` is the reference
  comparison.
- **"`data class` gives me correct equality."** It gives you *generated* equality over constructor
  properties, which is wrong for arrays and dangerous for `var`s used as keys.
- **"Equal hash codes mean equal objects."** Collisions are legal and expected. The contract runs the
  other way.
- **"`hashCode` is a unique ID."** It is 32 bits, collides by design, and — outside `String` — is not
  stable across processes.
- **"`NaN != NaN` always."** Inside collections and generic code, `equals` says `NaN == NaN`.
- **"Making the key a `data class` is enough for a cache."** Only if every property has value
  equality — arrays and mutable properties break it.

### 8 · ✅❌ Pros & cons
| Choice | ✅ Pros | ❌ Cons |
|---|---|---|
| `data class` equality | Zero boilerplate; correct for immutable value properties | Wrong for arrays; brittle with `var`; excludes body properties |
| Hand-written `equals`/`hashCode` | Full control; correct array/collection handling | Must be kept in sync as fields are added; easy to break symmetry |
| Identity equality (default `Any`) | Cheapest possible; correct for entity/handle types | Useless for caches, `distinct`, and Compose value comparison |
| `ByteString` / value-class keys | Value equality, immutability, and a readable `toString` | An extra dependency or wrapper type at the boundary |
| Persisting a stable domain ID | Survives process death, upgrades, and devices | Requires the domain to actually have one |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Value object used as a map key or in a `Set` | `data class` of immutable, value-equal properties | Any `var` or array property |
| Binary payload identity | `okio.ByteString` or a hex `String` | `ByteArray` inside a `data class` |
| Entity with a database identity | Compare by `id` in a hand-written `equals` | Comparing every column |
| Cache filename / sync key / DB primary key | Domain ID, UUID, or a content digest | `hashCode()` |
| Comparing floating-point results | `abs(a - b) < epsilon`, or fixed-point / `BigDecimal` | `==` on computed `Double`s |
| Checking "is this literally the same object?" | `===` | `==` with a hand-written `equals` |
| `DiffUtil` | `areItemsTheSame` = ID, `areContentsTheSame` = `equals` | The same check for both |

### 10 · 🔍 How to observe it
- Write the four contract tests for every key type: reflexive, symmetric, transitive, and
  `a == b ⇒ a.hashCode() == b.hashCode()`. They are three lines each and catch the array trap
  immediately.
- Round-trip test: `map[key] = v; assertEquals(v, map[copyOfKey])`. This is the single test that would
  have caught every bug in this section.
- Debug a "cache never hits" report by logging `key.hashCode()` for two supposedly-equal keys. Two
  different values with `==` returning false is the array/mutable-key signature.
- For hash *stability*, log the value, kill the process (`adb shell am force-stop`), relaunch, and log
  again. Identity-based hash codes will differ.
- Compose: enable compiler metrics or Layout Inspector recomposition counts — "everything recomposes"
  usually means an unstable or incorrect `equals`.

### 11 · 📚 References
- [Kotlin — Equality (`==`, `===`, floating-point rules)](https://kotlinlang.org/docs/equality.html)
- [Android reference — `java.lang.Object` (`equals`/`hashCode` contract)](https://developer.android.com/reference/java/lang/Object)
- [Android reference — `java.util.HashMap`](https://developer.android.com/reference/java/util/HashMap)
- [Kotlin — Numbers (floating-point comparison)](https://kotlinlang.org/docs/numbers.html)

---

## Numbers

### 1 · In one line
**Kotlin's numeric types are JVM primitives with JVM semantics: `Int` wraps silently on overflow,
`Double` cannot represent `0.10`, and neither is acceptable for money.**

### 2 · The problem it solves
Kotlin removed Java's *implicit widening* conversions (`int` → `long` happens automatically in Java)
because they hide precision loss, and it removed Java's separate boxed types from the source language
so `Int` is `int` when it can be and `Integer` when it must be. What it deliberately did **not**
change is the arithmetic itself: two's-complement wrap-around and IEEE 754 binary floating point. That
compatibility choice means every classic JVM numeric bug is still reachable from idiomatic Kotlin.

### 3 · Why it was designed this way
Checked arithmetic on every operation would cost a branch per op and break Java interop, so the JVM —
and therefore Kotlin — wraps by default and offers `Math.addExact`-style checked variants for the rare
call sites that need them. `UInt` was added as a `value class` rather than a real primitive because
the JVM has no unsigned integer types: the representation is the same `Int`, and the *operations* are
swapped for unsigned intrinsics. That is why `UInt` is nearly free in a local variable and expensive
in a `List<UInt>`.

### 4 · 🏗️ How it works internally
- **Overflow is silent.** `Int` is 32-bit two's complement: `Int.MAX_VALUE + 1 == Int.MIN_VALUE`. No
  exception, no warning. `Long` overflows at ~9.22 × 10¹⁸ — reachable when multiplying nanosecond
  timestamps or byte counts. `Math.addExact`/`multiplyExact`/`toIntExact` throw `ArithmeticException`
  instead; use them where an overflow would be a correctness disaster (billing, quotas, offsets).
- **`UInt` lowering.** `@JvmInline value class UInt(private val data: Int)`. Arithmetic compiles to the
  same machine ops where they coincide (add, subtract, multiply, bitwise) and to unsigned intrinsics
  where they don't (`Integer.divideUnsigned`, `remainderUnsigned`, `compareUnsigned`,
  `toUnsignedString`). `UIntArray` is an `int[]` underneath. **Boxing** happens exactly where any
  value class boxes: nullable (`UInt?`), generic (`List<UInt>`), `Any`, or reflective positions.
- **Floating point.** `Double` is 64-bit IEEE 754 with a 53-bit significand, so it stores binary
  fractions. `0.1` is not representable, so `0.1 + 0.2 == 0.30000000000000004`. Accumulating cents in
  a `Double` drifts; the drift is deterministic but device-independent only in the sense that everyone
  gets the same wrong answer.
- **Money.** Two correct representations: **minor units in a `Long`** (cents, paise, satoshi — exact
  integer arithmetic, trivially serialisable, needs an explicit currency and scale alongside it) or
  **`BigDecimal`** (arbitrary precision, explicit `RoundingMode`, required for tax/interest maths).
  `BigDecimal` is an object per value and per operation, so it is a domain-layer type, not a hot-loop
  type. The classic bug is `BigDecimal(0.1)` — the `double` constructor faithfully preserves the
  binary error and gives `0.1000000000000000055511…`. Use `BigDecimal("0.1")` or
  `BigDecimal.valueOf(0.1)`.
- **Parsing.** `"12x".toInt()` throws `NumberFormatException`; `"12x".toIntOrNull()` returns `null`
  without constructing an exception (no stack trace fill-in — measurably cheaper in a loop over
  untrusted input). `toIntOrNull(radix)` handles hex. `toInt()` on a value that fits in a `Long` but
  not an `Int` also throws, so validating range is a separate step.
- **`kotlin.math` vs `java.lang.Math`.** `kotlin.math` is the multiplatform surface; on JVM its
  functions map to the same intrinsics `Math` uses, with Kotlin-idiomatic names and extension form
  (`x.pow(n)`, `hypot`, `sign`, `truncate`, `roundToInt`). Two behavioural differences worth knowing:
  `roundToInt()` **throws** `IllegalArgumentException` on `NaN` (whereas `Math.round(Double.NaN)` is
  `0` — silently wrong), and `Int.mod()`/`floorDiv()` give the *mathematical* modulus while `%` and
  `/` truncate toward zero: `-7 % 3 == -1` but `(-7).mod(3) == 2`. Index and bucket arithmetic on
  possibly-negative values wants `mod`, not `%`.

### 5 · Example
```kotlin
// 🔴 Silent overflow. No exception; the progress bar jumps to a negative value.
val totalBytes: Int = fileCount * bytesPerFile      // wraps past 2 147 483 647
// ✅ Use Long, or fail loudly at the boundary.
val totalBytes: Long = fileCount.toLong() * bytesPerFile
val checked: Int = Math.multiplyExact(fileCount, bytesPerFile)   // throws instead of lying

// 🔴 Money in Double: the total drifts and the user sees ₹0.01 discrepancies.
var cart = 0.0
repeat(3) { cart += 0.1 }
println(cart == 0.3)        // false — 0.30000000000000004

// ✅ Option A — minor units. Exact, cheap, serialises as an integer.
@JvmInline value class Money(val minorUnits: Long) {          // paise / cents
    operator fun plus(other: Money) = Money(Math.addExact(minorUnits, other.minorUnits))
    fun format(locale: Locale, currency: Currency): String =
        NumberFormat.getCurrencyInstance(locale).apply { this.currency = currency }
            .format(BigDecimal.valueOf(minorUnits, currency.defaultFractionDigits))
}

// ✅ Option B — BigDecimal for percentage/tax maths. NOTE the String constructor.
val price = BigDecimal("19.99")                 // ✅ exact
val wrong = BigDecimal(19.99)                   // 🔴 19.989999999999998436805981327779591083526611328125
val taxed = price.multiply(BigDecimal("0.18")).setScale(2, RoundingMode.HALF_UP)

// ✅ Parsing untrusted input: null instead of an exception, then range-check.
val port = raw.toIntOrNull()?.takeIf { it in 1..65535 }
    ?: return Result.failure(IllegalArgumentException("Invalid port: $raw"))

// ⚠️ Negative modulus: % truncates toward zero, mod() does not.
val bucket = (hash % BUCKETS)              // 🔴 can be negative → IndexOutOfBounds
val bucketSafe = hash.mod(BUCKETS)         // ✅ always in 0 until BUCKETS

// ⚠️ roundToInt throws on NaN — which is usually what you want.
val progress = (done.toDouble() / total).roundToInt()   // total == 0 → NaN → throws loudly
```

### 6 · ⚠️ Caveats & gotchas
- Integer division truncates: `1 / 2 == 0`. `(count / total) * 100` is always `0` — convert to
  `Double`/`Float` **before** dividing, or multiply first.
- `Int` arithmetic promoted to `Long` too late does not help: `a * b` overflows *before* the
  assignment to a `Long`. Widen an operand first.
- `Float` has ~7 decimal digits of precision. Accumulating frame deltas or scroll offsets in `Float`
  visibly drifts on long sessions; `Double` for accumulation, `Float` only at the graphics boundary.
- `BigDecimal.equals` compares **scale too**: `BigDecimal("1.0") != BigDecimal("1.00")`. Use
  `compareTo(other) == 0`, and never put un-normalised `BigDecimal`s in a `Set`.
- `BigDecimal` division without a `RoundingMode`/`MathContext` throws `ArithmeticException` for
  non-terminating results (1 / 3).
- `UInt` in a public API is awkward from Java (mangled names) and boxes in collections. Prefer `Long`
  when the only requirement is "non-negative and larger than `Int`".
- `Double.toString()` is locale-independent, but `String.format("%f")` is not — see
  [Strings & text](#strings--text).

### 7 · 🧠 Misconceptions
- **"Kotlin checks overflow."** It does not. `Int.MAX_VALUE + 1` compiles and wraps.
- **"`Double` is fine if I round at the end."** Rounding a drifted accumulation just rounds the wrong
  number.
- **"`UInt` is a real unsigned primitive."** It is a `value class` over `Int` with unsigned
  *operations*; the storage is identical.
- **"`BigDecimal` is always correct."** `BigDecimal(0.1)` is not, and `equals` comparing scale
  surprises everyone once.
- **"`%` gives the modulus."** It gives the *remainder*, which is negative for negative operands.
- **"`kotlin.math` is a slow wrapper."** On JVM it maps to the same intrinsics as `java.lang.Math`.

### 8 · ✅❌ Pros & cons
| Representation | ✅ Pros | ❌ Cons |
|---|---|---|
| `Int` / `Long` | Fastest; no allocation; primitive arrays; direct DB/`Parcel` mapping | Silent overflow; no fractional values |
| `Double` / `Float` | Fast, hardware-supported, right for geometry/physics/graphics | Cannot represent decimal fractions exactly; `NaN`/`-0.0` edge cases |
| Minor-unit `Long` (money) | Exact, cheap, trivially stored and transmitted | You must carry currency + scale separately; overflow still possible |
| `BigDecimal` (money) | Arbitrary precision; explicit rounding; correct for tax/interest | Object per value **and per operation**; `equals` includes scale; slow in loops |
| `UInt`/`ULong` | Correct protocol/bit-field semantics; unboxed locally | Boxes in generics/nullable; awkward Java interop |
| Checked (`Math.*Exact`) | Turns a silent corruption into a crash you can fix | A branch per operation; wrong for genuinely wrapping arithmetic (hashes) |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Currency amounts | Minor-unit `Long` in a `value class`, or `BigDecimal` for tax/interest | `Double` or `Float` — ever |
| Byte counts, durations in nanos, timestamps | `Long` | `Int` (overflows around 2 GB / 2.1 s of nanos) |
| Percentages / progress | Convert to `Double` before dividing, then `roundToInt()` | `(done / total) * 100` on `Int`s |
| Parsing user or network input | `toIntOrNull()` / `toLongOrNull()` + explicit range check | `toInt()` inside a `try/catch` |
| Bit fields, protocol headers, checksums | `UInt`/`ULong`, or `Int` with `and`/`shl`/`ushr` | Signed comparisons on protocol values |
| Bucket / index arithmetic on hashes | `value.mod(size)` | `value % size` |
| Geometry, animation, sensors | `Float`/`Double` | `BigDecimal` (allocations in a frame loop) |
| An overflow would corrupt user data | `Math.addExact` / `multiplyExact` | Silent wrap |

### 10 · 🔍 How to observe it
- Property-test the boundaries directly: `Int.MAX_VALUE`, `Int.MIN_VALUE`, `Long.MAX_VALUE`, `0`, `-1`,
  `NaN`, `Double.MIN_VALUE`. Most numeric bugs live exactly there.
- For money, assert on the **minor-unit integer**, never on a formatted string or a `Double`.
- `println(BigDecimal(0.1))` once, in a scratch test — seeing the 55-digit expansion is more
  persuasive than any explanation.
- Memory Profiler on a screen that does `BigDecimal` maths in a list: `java.math.BigDecimal` and
  `BigInteger` allocation counts tell you whether the arithmetic belongs in the domain layer instead.
- Lint / detekt rules exist for `Double`-typed properties named `price`, `amount`, `total` — worth
  adding to a codebase that handles payments.

### 11 · 📚 References
- [Kotlin — Numbers (types, conversions, floating-point comparison)](https://kotlinlang.org/docs/numbers.html)
- [Kotlin — Unsigned integer types](https://kotlinlang.org/docs/unsigned-integer-types.html)
- [Kotlin — Inline value classes](https://kotlinlang.org/docs/inline-classes.html)
- [Android reference — `java.math.BigDecimal`](https://developer.android.com/reference/java/math/BigDecimal)
- [Android reference — `java.util.Locale`](https://developer.android.com/reference/java/util/Locale)

---

## Ranges & progressions

### 1 · In one line
**A range is three numbers — `first`, `last`, `step` — not a materialised sequence of values, and in a
`for` header it compiles to a plain counted loop with no object at all.**

### 2 · The problem it solves
`for (int i = 0; i < n; i++)` is four places to make an off-by-one error and gives no reusable value.
Ranges make the *interval* a first-class thing you can name, pass, and test membership against
(`percent in 0..100`), while the compiler still emits the same counted loop. The addition of `..<`
(stable since Kotlin 1.9) closed the last readability gap: `0..<size` is visibly half-open, whereas
`0 until size` reads as an infix function and `0..size - 1` invites the classic bug.

### 3 · Why it was designed this way
The design has to satisfy two conflicting goals: ranges must be **objects** (so `in`, `contains`,
`reversed`, and generic `ClosedRange<T>` work) and iteration must be **free** (so `for (i in 0..<n)`
is not slower than the Java loop it replaces). Kotlin resolves this in the compiler: a range used
directly in a `for` header is *lowered* to an index loop and never allocated; a range stored in a
variable or passed around is a real `IntRange` object. Progressions store a **normalised** `last` so
that iteration is a simple compare-and-add with no modulo per step.

### 4 · 🏗️ How it works internally
- `IntRange : IntProgression : Iterable<Int>` holds three `Int`s: `first`, `last`, `step`. `LongRange`
  and `CharRange` mirror it. `ClosedFloatingPointRange<Double>` exists for `in` tests but is **not**
  iterable — there is no "next double".
- **Last-element normalisation.** For `first..end step s`, the stored `last` is the largest reachable
  value ≤ `end` (or ≥ for a descending progression), computed once at construction as
  `end - (end - first) mod s` (using a non-negative modulo). So `(1..10 step 3).last == 10` and
  `(1..11 step 3).last == 10` — iteration is then `while (i != last) { …; i += step }` with no
  per-step bound arithmetic. It also means `(1..11 step 3).reversed()` starts at **10**, not 11.
- **Loop lowering.** `for (i in 0..<n)`, `for (i in a downTo b)`, `for (i in list.indices)`, and
  `for ((i, v) in list.withIndex())` are all recognised patterns: the compiler emits an index loop
  with no `IntRange`, no iterator, and no boxing. Assign the range to a variable first
  (`val r = 0..<n; for (i in r)`) and you may get a real object plus an `IntProgressionIterator` that
  **boxes** each `Int` through `Iterator<Integer>.next()`. Keep the range in the header.
- **Operators.** `..` → `rangeTo` (inclusive both ends). `..<` → `rangeUntil` (inclusive start,
  exclusive end). `until` → the older infix function, same meaning as `..<`. `downTo` → a descending
  progression with `step = -1`. `step` → returns a **new** progression; the argument must be
  **positive** even when descending (direction comes from the progression, and a non-positive step
  throws `IllegalArgumentException`).
- **`in` → `contains`.** For `IntRange` in a condition the compiler inlines it to
  `first <= x && x <= last`. For a custom `ClosedRange<T>` it is a real virtual call to your
  `compareTo`, so `in` over an expensive comparable is not free.
- **Empty progressions are legal, not errors.** `(1..0)` is empty, `isEmpty()` is true, and
  `for (i in 1..0)` runs zero times. `(0..<0)` likewise. This is why `0..<list.size` is safe on an
  empty list while `0..list.size - 1` becomes `0..-1` — also empty, but only by accident.
- `IntRange` implements `Iterable<Int>`, so every collection operator applies — and every one of them
  **boxes**: `(0..<n).map { }` produces `List<Integer>`. Use `IntArray(n) { }` for numeric output.

### 5 · Example
```kotlin
// ❌ The classic off-by-one, and it only crashes when the list is non-empty.
for (i in 0..items.size) bind(items[i])           // IndexOutOfBoundsException on the last pass
// ✅ Half-open, visibly so.
for (i in 0..<items.size) bind(items[i])
// ✅ Or let the stdlib say it.
for (i in items.indices) bind(items[i])
for ((index, item) in items.withIndex()) bind(index, item)

// ✅ Ranges as validation — reads like the spec and allocates nothing.
require(percent in 0..100) { "percent out of range: $percent" }
val isRetryable = response.code in 500..599
val isTeen = age in 13..19

// ✅ Descending and stepped. Note: step is POSITIVE even when going down.
for (i in items.lastIndex downTo 0) removeAt(i)          // safe backwards removal
for (i in 10 downTo 0 step 2) countdown(i)               // 10, 8, 6, 4, 2, 0
// 🔴 step must be positive:
// for (i in 10 downTo 0 step -2)  →  IllegalArgumentException at runtime

// ⚠️ Progression normalisation: last is the last REACHABLE value, not the bound.
println((1..11 step 3).toList())        // [1, 4, 7, 10]
println((1..11 step 3).last)            // 10, not 11
println((1..11 step 3).reversed().first())  // 10

// ⚠️ Non-iterable but perfectly valid for membership tests.
val acceptable = 0.0..1.0
println(0.5 in acceptable)              // true
// for (x in acceptable) — does not compile: Double ranges have no iterator

// 🔺 Hidden boxing: this is List<Integer>, n objects.
val squares: List<Int> = (0..<n).map { it * it }
// ✅ Primitive output for numeric work.
val squaresFast = IntArray(n) { it * it }

// 🔺 Range hoisted out of the header: allocates an IntRange and an iterator that boxes.
val r = 0..<n
for (i in r) hot(i)
// ✅ Keep it in the header so the compiler emits a counted loop.
for (i in 0..<n) hot(i)
```

### 6 · ⚠️ Caveats & gotchas
- `a..b` with `a > b` is **empty**, not reversed. `for (i in 10..1)` runs zero times — use `downTo`.
- `step` on a `downTo` progression takes a **positive** value; passing a negative one throws at
  runtime, not compile time.
- `(0..<n)` requires `rangeUntil` support; on very old Kotlin versions only `until` exists. With the
  2.x baseline both are available and `..<` is preferred.
- `IntRange.contains(Long)` and cross-type `in` checks may not do what you expect — there are typed
  overloads, and a `Long` against an `IntRange` can silently take a slower generic path.
- `CharRange` (`'a'..'z'`) is Latin-only thinking: it does not match `é`, Cyrillic, or full-width
  forms. For real validation use `Character.isLetter`/`isDigit` or a regex with Unicode classes.
- `(1..1_000_000).toList()` allocates a million boxed `Integer`s. Ranges are cheap; *materialising*
  them is not.

### 7 · 🧠 Misconceptions
- **"A range holds all its values."** It holds three integers. `(0..Int.MAX_VALUE)` is 12 bytes.
- **"`0..size` is the indices."** It is one too many. `0..<size` / `indices` are the indices.
- **"`10..1` counts down."** It is empty. `downTo` counts down.
- **"`(1..11 step 3).last` is 11."** It is 10 — the last *reachable* element.
- **"`for (i in range)` allocates."** Not when the range is written in the header; it is lowered to a
  counted loop. It does allocate when the range comes from a variable or a function return.
- **"Ranges are only for loops."** `in` for validation is arguably their better use: `code in 500..599`
  is self-documenting and free.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Range in a `for` header | Zero allocation; identical codegen to a Java counted loop | Only when written inline — hoisting to a `val` loses it |
| Range as a value | Nameable, passable, testable interval; `in` reads like the spec | One small object; `Iterable<Int>` operators box |
| `..<` / `until` | Half-open intent is visible; matches `size`/`length` semantics | Two spellings for one concept in existing codebases |
| Progression normalisation | Iteration is compare-and-add, no modulo per step | `last` ≠ the bound you wrote, which surprises on `reversed()` |
| `ClosedRange<T>` for non-ints | `in` works for `Double`, `String`, `LocalDate`, any `Comparable` | Not iterable; `contains` is a real virtual call |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Iterating indices | `for (i in items.indices)` or `0..<items.size` | `0..items.size - 1` |
| Needing index **and** value | `for ((i, v) in items.withIndex())` | Manual counter, or indexing inside a for-each |
| Counting down / removing while iterating | `for (i in items.lastIndex downTo 0)` | Forward iteration with `removeAt` (index shift bugs) |
| Validating a bound | `require(x in min..max)` | `if (x < min \|\| x > max)` |
| Continuous bounds (float, date, string) | `ClosedRange` + `in` (`0.0..1.0`, `start..end`) | Manual two-sided comparisons |
| Producing numeric data | `IntArray(n) { }` / `IntArray(n).indices` | `(0..<n).map { }` (boxes every element) |
| Hot inner loop | Range inline in the header | A hoisted `val range` |

### 10 · 🔍 How to observe it
- **Show Kotlin Bytecode → Decompile** on a function with a `for (i in 0..<n)` header: the Java shows
  `for (int i = 0; i < n; ++i)` and no `IntRange` anywhere. Hoist the range to a `val` and re-decompile
  — the `IntRange` and iterator appear. This is a two-minute experiment that ends the argument.
- Unit-test the boundaries: empty list, single element, `size`, `size - 1`. Off-by-one bugs only fail
  at the edges.
- Allocation profiler on a numeric hot loop: `java.lang.Integer` allocations mean a boxed progression
  iterator or a `map` over a range.
- Assert the normalisation once in a test (`assertEquals(10, (1..11 step 3).last)`) if your code
  depends on `last` or `reversed()`.

### 11 · 📚 References
- [Kotlin — Ranges and progressions](https://kotlinlang.org/docs/ranges.html)
- [Kotlin — Collection operations (`indices`, `withIndex`)](https://kotlinlang.org/docs/collection-operations.html)
- [Kotlin — Coding conventions](https://kotlinlang.org/docs/coding-conventions.html)

---

## Result & runCatching

### 1 · In one line
**`Result<T>` is a `value class` over a single `Any?` field — success stores the value directly,
failure stores a `Result.Failure` wrapper — and `runCatching` will happily swallow the
`CancellationException` that keeps your coroutines correct.**

### 2 · The problem it solves
Exceptions are a poor fit for *expected* failures. A network call that fails is not exceptional; it is
one of two normal outcomes. Modelling it with `try/catch` means the failure is invisible in the type,
callers forget to handle it, and the compiler cannot help. `Result<T>` makes "succeeded or failed" a
value you must unwrap — without the allocation of a sealed-class hierarchy for the common success
case.

### 3 · Why it was designed this way
The constraint was **no allocation on the success path**. A sealed `Success`/`Failure` hierarchy costs
one wrapper object per call, which is unacceptable for a general-purpose stdlib type used in inline
functions. So `Result` is `@JvmInline value class Result<out T>(private val value: Any?)`: on success
the field *is* your value and, in any position the compiler can keep unboxed, there is no wrapper at
all. Failure needs a marker so a legitimately-returned `Throwable` is distinguishable from a thrown
one, hence the internal `Result.Failure(exception)` class — failures allocate, successes usually do
not. The corollary is deliberate: `Result` is a **generic** failure carrier with no domain vocabulary,
which is why it should not become your app's error model.

### 4 · 🏗️ How it works internally
- `Result<T>` wraps one field. `isSuccess` is `value !is Failure`; `getOrNull()` returns `value as T`
  or `null`; `exceptionOrNull()` unwraps `Failure.exception`.
- `Result.Failure` is a small internal class holding the `Throwable`. It exists solely so that
  `Result.success(someThrowable)` and `Result.failure(someThrowable)` are distinguishable.
- **Boxing.** Like every value class, `Result` stays unboxed only in positions where the compiler can
  keep it: a local, a direct return that is immediately consumed. It **boxes** when nullable
  (`Result<T>?`), generic (`List<Result<T>>`, `Flow<Result<T>>`), stored as `Any`, or crossing a
  reflective boundary. A `Flow<Result<Response>>` allocates a `Result` box per emission.
- **Return-position rules.** Kotlin 1.3 forbade `Result` as a function return type entirely; **that
  restriction was lifted in Kotlin 1.5** and returning `Result` is ordinary Kotlin today. What remains
  is JVM-level friction: value classes **mangle** the JVM method name (a hash suffix) so that
  overloads don't clash, which makes such functions awkward to call from Java and to reference by name
  in reflection-driven frameworks. Add `@JvmName` at Java-facing boundaries.
- **The `CancellationException` trap.** `runCatching` catches `Throwable`. In a coroutine,
  cancellation is delivered *as* a `CancellationException` thrown from the suspension point. If
  `runCatching` swallows it and returns `Result.failure(…)`, the coroutine body keeps running after
  its `Job` is cancelled, the UI shows an error for a screen the user already left, cleanup runs in
  the wrong order, and structured concurrency is broken in a way that is nearly impossible to diagnose
  from a crash report. **Always rethrow `CancellationException`.** The same applies to hand-written
  `catch (t: Throwable)` and to `try/catch` around `withContext`.
- **`Result` vs sealed classes.** `Result` says *something threw*. A UI needs to say *what to render*:
  offline banner, retry button, "session expired → re-auth", or a field-level validation message.
  A sealed hierarchy makes those cases exhaustive in a `when`, so adding `RateLimited` becomes a
  compile error at every call site. `Result` is right at the **boundary** (wrapping a throwing
  third-party call); a sealed type is right in the **domain**.

### 5 · Example
```kotlin
// 🔴 Breaks structured concurrency: cancellation becomes a "failure" and the
//    coroutine keeps going after its Job is cancelled.
suspend fun loadProfileBad(id: UserId): Result<Profile> = runCatching { api.profile(id) }

// ✅ Rethrow cancellation, catch everything else. Make this the ONLY wrapper you use.
suspend inline fun <T> runCatchingCancellable(block: () -> T): Result<T> = try {
    Result.success(block())
} catch (c: CancellationException) {
    throw c                                   // let structured concurrency do its job
} catch (t: Throwable) {
    Result.failure(t)
}

suspend fun loadProfile(id: UserId): Result<Profile> =
    runCatchingCancellable { api.profile(id) }

// ✅ Result at the BOUNDARY, sealed type in the DOMAIN.
sealed interface ProfileState {
    data class Loaded(val profile: Profile) : ProfileState
    data object Offline : ProfileState
    data object SessionExpired : ProfileState
    data class Failed(val retryable: Boolean) : ProfileState
}

fun Result<Profile>.toState(): ProfileState = fold(
    onSuccess = { ProfileState.Loaded(it) },
    onFailure = { t ->
        when {
            t is IOException                       -> ProfileState.Offline
            t is HttpException && t.code() == 401  -> ProfileState.SessionExpired
            t is HttpException && t.code() in 500..599 -> ProfileState.Failed(retryable = true)
            else                                   -> ProfileState.Failed(retryable = false)
        }
    },
)
// Adding a new state is now a compile error in every `when` that renders it.

// ⚠️ mapCatching re-introduces the trap: it wraps the transform in runCatching.
val parsed = result.mapCatching { Json.decodeFromString<Profile>(it) }   // 🔴 in suspend code

// 🔴 Never show a Throwable message as product copy.
errorText.text = result.exceptionOrNull()?.message      // "Unable to resolve host …"
// ✅ Map to a string resource via the domain state.
errorText.setText(state.messageRes)

// ⚠️ Boxing: every emission allocates a Result box.
val stream: Flow<Result<Profile>> = flow { emit(loadProfile(id)) }
```

### 6 · ⚠️ Caveats & gotchas
- `runCatching`, `mapCatching`, and `recoverCatching` **all** catch `Throwable`, so all three need the
  cancellation guard in suspend code. Ban bare `runCatching` in suspend functions with a detekt/lint
  rule.
- Catching `Throwable` also swallows `OutOfMemoryError`, `StackOverflowError`, and `LinkageError` —
  errors your process cannot meaningfully continue from, now converted into a silent "failure" state.
- `Result` carries **one** `Throwable`. Multiple validation errors need a list, which means a sealed
  or accumulating type.
- `getOrThrow()` inside a `catch` block re-throws the original with the original stack trace — good —
  but `getOrNull()!!` gives you an `NPE` with no cause. Use `getOrElse`.
- A `Result` in a `StateFlow` is a design smell: `StateFlow` requires an initial value and conflates,
  so "the last thing that failed" sticks around after the retry succeeds unless you overwrite it.
- Java callers see mangled method names for functions returning `Result`. If a module has Java
  consumers, return a sealed type or a nullable + exception instead.

### 7 · 🧠 Misconceptions
- **"`Result` cannot be a return type."** That was Kotlin 1.3. Lifted in 1.5; the remaining issue is
  JVM name mangling for Java interop.
- **"`Result` is allocation-free."** The *success* path usually is. Failures allocate a `Failure`, and
  any generic/nullable position boxes the `Result` itself.
- **"`runCatching` is the safe way to call suspend code."** It is the standard way to *break*
  cancellation. Wrap it or write the `try/catch` explicitly.
- **"`Result` replaces exceptions."** It relocates them into a value. The exception object is still
  created, with its stack trace, on the failure path.
- **"`Result` is Kotlin's `Either`."** It is fixed to `Throwable` on the left. `Either<DomainError, T>`
  from Arrow, or your own sealed type, is what you want for typed domain errors.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Value-class representation | No wrapper on the success path in unboxed positions | Boxes in `Flow`/`List`/nullable/`Any` positions |
| `fold`/`map`/`recover` | Composable, inline, no lambda objects | Encourages long chains that hide which failure you're handling |
| Boundary wrapping | Turns a throwing third-party API into a value | Loses the type of the failure — everything is `Throwable` |
| `runCatching` | One-liner | Catches `CancellationException` **and** `Error`s |
| Sealed domain errors | Exhaustive `when`; adding a case breaks compilation at every site | One class per case; more code; conversion at the boundary |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Wrapping a throwing third-party/platform call | `runCatchingCancellable { }` at that one boundary | `runCatching` (swallows cancellation) |
| Errors the UI must distinguish | Sealed interface with a case per rendering decision | `Result<T>` plus `when (throwable)` at every call site |
| Suspend function that can fail | Rethrow `CancellationException`, then map to a domain type | Bare `runCatching` |
| Multiple simultaneous validation failures | A type carrying `List<ValidationError>` | `Result` (one throwable only) |
| Exposing UI state | `StateFlow<ScreenState>` with explicit `Loading`/`Error` cases | `StateFlow<Result<T>>` |
| Truly exceptional, unrecoverable conditions | Let it throw; report via crash reporting — see [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md) | Converting programmer errors into `Result.failure` |
| Module consumed from Java | Sealed type or nullable return | `Result` (mangled JVM names) |

### 10 · 🔍 How to observe it
- **Write the cancellation test.** `runTest { val job = launch { repo.load() }; job.cancelAndJoin() }`
  with a log line after the `runCatching` — if it prints, the cancellation was swallowed.
- Grep the codebase: `runCatching` inside a `suspend fun` is almost always a bug. A detekt rule or a
  simple CI grep is worth more than a code-review convention.
- Log `result.exceptionOrNull()?.javaClass?.simpleName` in staging for a week; the histogram tells you
  which sealed cases you actually need instead of guessing.
- Decompile a function returning `Result<T>` to see the mangled JVM name and the `Object` return type —
  useful before promising a Java-facing API.

### 11 · 📚 References
- [Kotlin API — `Result`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-result/)
- [Kotlin API — `runCatching`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/run-catching.html)
- [Kotlin — Cancellation and timeouts](https://kotlinlang.org/docs/cancellation-and-timeouts.html)
- [Kotlin — Exceptions](https://kotlinlang.org/docs/exceptions.html)
- [Kotlin — Inline value classes](https://kotlinlang.org/docs/inline-classes.html)

---

## kotlin.time: Duration & TimeSource

### 1 · In one line
**`Duration` is a `value class` packing a *signed shifted payload* and a one-bit unit discriminator
into a single `Long` — `rawValue shr 1` is the magnitude, `rawValue and 1` selects nanoseconds (0) or
milliseconds (1).**

### 2 · The problem it solves
`fun retry(delay: Long)` is an API that cannot be used correctly without reading the source. Is it
millis, seconds, or nanos? Android is full of both conventions — `Handler.postDelayed` takes millis,
`AlarmManager` takes millis, `System.nanoTime()` returns nanos, `WorkManager` takes a
`TimeUnit` alongside the number. Every unit mismatch is a bug that compiles. `java.time.Duration`
solved the unit problem but allocates an object per value and is not multiplatform. `kotlin.time`
solves both.

### 3 · Why it was designed this way
Two constraints pulled in opposite directions: **unit safety** (needs a type) and **no allocation**
(needs a primitive). A `value class` over `Long` satisfies both, but a single `Long` cannot hold both
nanosecond precision and a multi-century range — 2⁶³ nanoseconds is only ~292 years, and losing
nanosecond precision would make `Duration` useless for benchmarking. The resolution is the
**dual-unit encoding**: small durations are stored in nanoseconds; once the magnitude exceeds the
nanosecond window, the same `Long` stores milliseconds instead, extending the range to millions of
years at coarser precision. One bit says which.

### 4 · 🏗️ How it works internally
- `@JvmInline value class Duration internal constructor(private val rawValue: Long)`.
- **The encoding.** The low bit is the **unit discriminator**: `0` = nanoseconds, `1` = milliseconds.
  The value is `rawValue shr 1` — an **arithmetic** right shift, so the payload is an ordinary signed
  two's-complement number. This is **not** sign-magnitude: there is no separate sign bit and no
  absolute-value payload. Positive and negative infinity are represented by the extreme values of the
  millisecond encoding, which is why `Duration.INFINITE` compares greater than every finite duration
  and arithmetic **saturates** at infinity rather than overflowing.
- **Precision boundary.** While the magnitude fits the nanosecond window (roughly ±146 years), the
  nanosecond encoding is used and `inWholeNanoseconds` is exact. Beyond it, construction switches to
  milliseconds and sub-millisecond precision is *not retained*. Operations normalise the result and
  pick the appropriate encoding.
- **Allocation.** In a local, a parameter, or a direct return, `Duration` is a bare `long` in the
  bytecode. It **boxes** exactly where value classes box: `Duration?`, `List<Duration>`,
  `Flow<Duration>`, `Any`, reflection.
- **`TimeSource.Monotonic`** produces a `ValueTimeMark` — itself a value class over a `Long` reading —
  so `markNow()` allocates nothing and `mark.elapsedNow()` is a subtraction. On JVM/Android the
  underlying reading is `System.nanoTime()`. **That matters on Android**: per the platform docs,
  `System.nanoTime()` is based on `SystemClock.uptimeMillis()`, which **stops during deep sleep**. So
  `TimeSource.Monotonic` measures *awake* time, not wall-clock elapsed time — see
  [The three Android clocks](#the-three-android-clocks).
- `measureTime { }` and `measureTimedValue { }` are inline wrappers around
  `TimeSource.Monotonic.markNow()` / `elapsedNow()`. They add no allocation and no lambda object.
- **Conversions are explicit and lossy on purpose:** `inWholeMilliseconds` truncates toward zero,
  `toDouble(DurationUnit.SECONDS)` keeps fractions, `toIsoString()` produces `PT1M30S`. There is no
  implicit `Duration` → `Long`, which is the whole point.

### 5 · Example
```kotlin
// ❌ Unit-ambiguous API. Every caller guesses; some guess wrong.
fun scheduleRetry(delay: Long) { /* millis? seconds? */ }
scheduleRetry(30)          // 30 ms or 30 s? The compiler cannot help.

// ✅ Unit-safe, allocation-free in this position, and readable at the call site.
fun scheduleRetry(delay: Duration) {
    handler.postDelayed(::retry, delay.inWholeMilliseconds)   // convert AT the boundary
}
scheduleRetry(30.seconds)
scheduleRetry(1.minutes + 30.seconds)

// ✅ Benchmarking: measureTime allocates nothing and returns a typed value.
val elapsed: Duration = measureTime { database.rebuildSearchIndex() }
if (elapsed > 500.milliseconds) Log.w(TAG, "Index rebuild slow: $elapsed")   // "1.2s"

// ✅ Keeping the result AND the timing.
val (rows, took) = measureTimedValue { dao.loadAll() }

// ✅ Manual marks for interval timing across an async boundary.
val started = TimeSource.Monotonic.markNow()      // ValueTimeMark — no allocation
suspendingWork()
telemetry.record("work_ms", started.elapsedNow().inWholeMilliseconds)

// ⚠️ Boxing: nullable and generic positions allocate a Duration object per value.
val timeouts: List<Duration> = listOf(1.seconds, 2.seconds)   // boxed
val maybe: Duration? = null                                    // boxed when non-null

// ⚠️ Saturation, not overflow.
println(Duration.INFINITE + 1.seconds)   // Infinity — no wrap, no exception

// 🔴 Wrong tool: Duration is an amount of time, not a point in time.
val deadline = 30.days                    // ❌ this is not "30 days from now"
val deadlineInstant = Instant.now().plus(30, ChronoUnit.DAYS)   // ✅ see the Dates section
```

### 6 · ⚠️ Caveats & gotchas
- **On Android, `TimeSource.Monotonic` excludes deep sleep** because it is `System.nanoTime()`, which
  uses the uptime base. For a deadline that must survive the device sleeping, use
  `SystemClock.elapsedRealtime()`.
- `inWholeMilliseconds` **truncates**: `1500.microseconds.inWholeMilliseconds == 1`. Round explicitly
  if truncation would under-count a timeout.
- Durations above ~146 years silently lose sub-millisecond precision. Irrelevant for apps, relevant if
  you use `Duration` as a general numeric container.
- `Duration.toString()` is human-oriented (`1.5s`, `2d 3h`) and its exact format is not an API
  contract. Never parse it or send it over the wire — use `toIsoString()` or an explicit unit.
- Negative durations are legal and often indicate a bug (a `TimeMark` compared against a later one in
  the wrong order). Assert `>= Duration.ZERO` where it matters.
- `Duration` interoperates with `java.time.Duration` only through explicit conversion
  (`toJavaDuration()` / `toKotlinDuration()`); they are different types.

### 7 · 🧠 Misconceptions
- **"`Duration` is sign-magnitude with a sign bit."** It is a signed shifted payload
  (`rawValue shr 1`, arithmetic shift) plus a low-bit unit discriminator, with special encodings for
  ±infinity.
- **"`Duration` is just a `Long` of millis."** It carries the unit and switches precision; the
  operations are unit-checked.
- **"Value class ⇒ never allocates."** It allocates in nullable, generic, and `Any` positions like
  every other value class.
- **"`TimeSource.Monotonic` is real elapsed time."** On Android it is *awake* time — deep sleep is
  excluded.
- **"`Duration` can express a deadline."** It is an amount, not an instant. Add it to an `Instant` or
  a `TimeMark`.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Unit safety | `30.seconds` cannot be mistaken for `30.milliseconds`; the compiler enforces it | Explicit conversion at every Java/Android API boundary |
| Single-`Long` encoding | No allocation in unboxed positions; cheap arithmetic | Precision drops to millis beyond ~146 years; encoding is opaque in a debugger |
| `TimeSource`/`TimeMark` | Allocation-free interval timing; injectable in tests (`TestTimeSource`) | On Android, monotonic ≠ includes deep sleep |
| `measureTime` | Inline, no lambda object, returns a typed result | Measures the *calling thread's* awake time only |
| Multiplatform | Same API on JVM, Android, Native, JS | Not interchangeable with `java.time.Duration` without conversion |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Timeouts, retry delays, intervals, TTLs in your own APIs | `Duration` parameters | `Long` + a naming convention |
| Timing a block of code | `measureTime { }` / `measureTimedValue { }` | `System.currentTimeMillis()` deltas |
| Interval timing across suspension points | `TimeSource.Monotonic.markNow()` + `elapsedNow()` | Storing a raw `nanoTime` `Long` |
| Deadline that must count time spent in deep sleep | `SystemClock.elapsedRealtime()` | `TimeSource.Monotonic` / `nanoTime` |
| Testing time-dependent logic | `TestTimeSource` (or the coroutines test scheduler) | `Thread.sleep` in tests |
| A point in time (expiry, "created at") | `java.time.Instant` — see [Dates](#dates-javatime-desugaring--kotlinx-datetime) | `Duration` |
| Serialising a duration | `inWholeMilliseconds` or `toIsoString()` | `toString()` |

### 10 · 🔍 How to observe it
- Decompile a function taking a `Duration` parameter: the JVM signature is `(J)V` — a bare `long`.
  Change the parameter to `Duration?` and it becomes `(Lkotlin/time/Duration;)V`. That is the boxing
  boundary, visible in ten seconds.
- Print `Duration.INFINITE.toString()` and `(-1).seconds.toString()` to see the saturation and
  negative handling before you rely on either.
- Prove the deep-sleep behaviour: take a `markNow()`, put the device into Doze
  (`adb shell dumpsys deviceidle force-idle`), wait, then compare `elapsedNow()` against
  `SystemClock.elapsedRealtime()` deltas. They diverge.
- Use `TestTimeSource` in unit tests and advance it explicitly — a test that calls `Thread.sleep` is
  both slow and flaky.

### 11 · 📚 References
- [Kotlin — Time measurement (`Duration`, `TimeSource`, `measureTime`)](https://kotlinlang.org/docs/time-measurement.html)
- [Kotlin API — `kotlin.time.Duration`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.time/-duration/)
- [Kotlin — Inline value classes](https://kotlinlang.org/docs/inline-classes.html)
- [Android reference — `SystemClock` (`nanoTime` is uptime-based)](https://developer.android.com/reference/android/os/SystemClock)

---
## The three Android clocks

### 1 · In one line
**`currentTimeMillis` is the wall clock and can jump; `uptimeMillis` stops in deep sleep and is what
`Handler` uses; `elapsedRealtime` keeps counting through deep sleep and is the default answer for
"how long since…".**

### 2 · The problem it solves
A phone has to answer three genuinely different questions with the word "time": *what date is it*
(must track the user, the network, and time zones — so it must be allowed to jump), *how long until
this UI callback should run* (should pause when the CPU is off, or the device would wake up to run
animations), and *how much real time has passed* (must survive the device sleeping for six hours in a
pocket). One clock cannot do all three. Android exposes all three and lets you pick — which is why
picking wrong is such a common bug.

### 3 · Why it was designed this way
**Battery.** Deep sleep — CPU off, display dark — is the single largest power saving on a phone. A
`Handler` deadline that fired during deep sleep would require waking the device to run a UI animation
nobody can see, so the message queue is deliberately built on a clock that *stops*. Conversely a cache
TTL or a rate limiter must not be gameable by the device sleeping, so those need a clock that *keeps
counting*. And interoperating with servers and calendars requires a clock that can be corrected by
NTP — which necessarily means it can move backwards. Three requirements, three clocks.

### 4 · 🏗️ How it works internally

| Clock | Base | Deep sleep | Can jump? | Resets on reboot | Used by |
|---|---|:---:|:---:|:---:|---|
| `System.currentTimeMillis()` | UTC epoch millis | n/a | ✅ user, NTP, carrier | n/a | Timestamps, `AlarmManager.RTC*`, `java.time.Instant.now()` |
| `SystemClock.uptimeMillis()` | Since boot, **awake only** | ⏸ stops | ❌ monotonic | ✅ | `Handler`/`MessageQueue`, `Thread.sleep`, `Object.wait`, **`System.nanoTime()`** |
| `SystemClock.elapsedRealtime()` | Since boot, **including sleep** | ▶ counts | ❌ monotonic | ✅ | `AlarmManager.ELAPSED_REALTIME*`, timeouts, cooldowns |
| `System.nanoTime()` | The **uptime** base (per Android docs) | ⏸ stops | ❌ monotonic | ✅ | Micro-benchmarks, `kotlin.time.TimeSource.Monotonic` |

- **`Handler.postDelayed(r, delayMillis)`** computes `SystemClock.uptimeMillis() + delayMillis` and
  inserts the `Message` into `MessageQueue` sorted by that absolute `when`. `Looper` then blocks in
  `epoll_wait` with a timeout derived from the head message. Because the base is uptime, a device that
  deep-sleeps for an hour mid-delay runs your callback an hour *later* in wall-clock terms — the delay
  is "500 ms of awake time", not "500 ms".
- **`System.nanoTime()` on Android shares the uptime base.** The `SystemClock` documentation states
  this explicitly: `uptimeMillis()` "is the basis for most interval timing such as
  `Thread.sleep(millis)`, `Object.wait(millis)`, and `System.nanoTime()`". Therefore **Kotlin/JVM's
  `TimeSource.Monotonic`, which is `nanoTime` underneath, also excludes deep sleep on Android.** For
  nanosecond precision *including* sleep, use `SystemClock.elapsedRealtimeNanos()`.
- **Time-zone changes do not move `currentTimeMillis()`** — it is UTC epoch millis. What changes is
  the *local rendering* (`ZonedDateTime`, calendar fields, formatters). Users flying between time
  zones break date logic, not epoch logic. NTP and manual clock changes *do* move it, in either
  direction.
- **`AlarmManager`** exposes the split directly: `RTC`/`RTC_WAKEUP` fire against the wall clock (right
  for "8 a.m. reminder"), `ELAPSED_REALTIME`/`ELAPSED_REALTIME_WAKEUP` fire against elapsed realtime
  (right for "2 hours from now"). Non-`WAKEUP` variants do not wake the device and simply fire late.
- `SystemClock.sleep(ms)` is `Thread.sleep` without the `InterruptedException` — convenient and, on
  the main thread, an ANR generator.

```mermaid
flowchart TD
  Q{"What are you measuring?"} -->|"A date/time a human or server understands"| W["System.currentTimeMillis / Instant<br/>RTC alarms"]
  Q -->|"A UI delay that should pause when the screen is off"| U["SystemClock.uptimeMillis<br/>Handler.postDelayed"]
  Q -->|"Real elapsed time, even if the device slept"| E["SystemClock.elapsedRealtime<br/>ELAPSED_REALTIME alarms"]
  Q -->|"Nanosecond code timing, same process, awake"| N["System.nanoTime / TimeSource.Monotonic<br/>measureTime"]
```

### 5 · Example
```kotlin
// 🔴 Wall clock for elapsed time. Breaks when NTP corrects the clock, when the
//    user changes it, and at DST transitions on some devices. The timeout either
//    fires instantly or never.
private val startedWall = System.currentTimeMillis()
fun isExpiredBad() = System.currentTimeMillis() - startedWall > 30_000

// 🔴 Uptime for a cache TTL. Device sleeps 8 hours in a pocket; the cache is
//    still "fresh" because uptime barely moved.
private val cachedAtUptime = SystemClock.uptimeMillis()
fun isStaleBad() = SystemClock.uptimeMillis() - cachedAtUptime > 5 * 60_000

// ✅ Elapsed realtime: counts through deep sleep, immune to clock changes.
private val cachedAtElapsed = SystemClock.elapsedRealtime()
fun isStale() = SystemClock.elapsedRealtime() - cachedAtElapsed > 5 * 60_000

// ✅ Wall clock is CORRECT here — a server-issued expiry is a point in civil time.
fun isTokenExpired(expiresAt: Instant): Boolean = Instant.now().isAfter(expiresAt)
//    (…and this is exactly why a device with a badly-set clock sees "session expired".
//     Trust the server's clock: compare against the Date header, not the device's.)

// ✅ Uptime is CORRECT here — a UI hint that should not wake the device.
mainHandler.postDelayed({ showSwipeHint() }, 500)

// ✅ Alarms: pick the base that matches the promise you made the user.
alarmManager.setExactAndAllowWhileIdle(
    AlarmManager.RTC_WAKEUP,                                   // "every day at 08:00"
    nextEightAmMillis, pendingIntent,
)
alarmManager.set(
    AlarmManager.ELAPSED_REALTIME_WAKEUP,                       // "2 hours from now"
    SystemClock.elapsedRealtime() + 2 * 60 * 60 * 1000, pendingIntent,
)

// ✅ Micro-benchmark: nanoTime / TimeSource, and only within one awake session.
val took = measureTime { parser.parse(payload) }
```

| You wrote | It survives a clock change | It survives deep sleep | Bug you shipped |
|---|:---:|:---:|---|
| `currentTimeMillis` delta for a timeout | ❌ | ✅ | Timeout fires instantly (clock jumped forward) or never (jumped back); flaky only for users whose clock drifts |
| `uptimeMillis` delta for a cache TTL / rate limit | ✅ | ❌ | Stale data served for hours; rate limiter resets by rebooting or letting the phone sleep |
| `elapsedRealtime` shown to the user as a date | ✅ | ✅ | "Last synced at 3:47" where 3:47 is time since boot |
| `nanoTime` persisted across launches | ✅ | ❌ | Meaningless after reboot; the origin is arbitrary and process-relative |
| `RTC` alarm for "2 hours from now" | ❌ | ✅ | Reminder fires early/late after a time-zone or NTP change |
| `ELAPSED_REALTIME` alarm for "8 a.m." | ✅ | ✅ | Fires at the wrong time of day after any reboot |

### 6 · ⚠️ Caveats & gotchas
- `elapsedRealtime` **resets on reboot**, so a value persisted to disk is garbage after a restart. If
  a deadline must survive reboot, store a wall-clock `Instant` and accept the clock-jump risk, or
  store both and cross-check.
- Deep sleep is not the same as the screen being off. A device holding a wake lock, charging, or
  running a foreground service may never enter deep sleep, which is exactly why these bugs do not
  reproduce on a plugged-in test device.
- Doze and App Standby defer non-`WAKEUP` alarms and background work well past their nominal time.
  See [13 · Concurrency & Background Work](13-concurrency-and-background-work.md) for the scheduling
  side.
- `Handler.postDelayed` is a **minimum** delay: the message runs when the main thread gets to it. A
  long frame or a blocked main thread pushes it later. It is not a timer.
- Never derive a duration by subtracting two `Instant`s obtained from *different devices* — including
  "server issued at" minus "device received at". The two clocks are unrelated.
- `SystemClock.currentThreadTimeMillis()` measures **CPU time of the current thread**, not elapsed
  time — useful for detecting a thread that is blocked rather than busy.

### 7 · 🧠 Misconceptions
- **"Millis are millis."** The *base* matters far more than the unit. Three clocks return millis and
  mean three different things.
- **"Monotonic means it includes real time."** `uptimeMillis` and `nanoTime` are monotonic **and**
  stop in deep sleep. Monotonic only promises "never goes backwards".
- **"Changing the time zone changes `currentTimeMillis`."** It changes local interpretation only; the
  UTC epoch value is unaffected.
- **"`postDelayed(…, 1000)` runs in one second."** It runs after one second of *uptime*, at the
  earliest, once the main thread is free.
- **"`nanoTime` is a high-resolution wall clock."** Its origin is arbitrary. Only *differences* within
  one process, one awake session, are meaningful.
- **"`elapsedRealtime` is safe to persist."** It resets to ~0 on every reboot.

### 8 · ✅❌ Pros & cons
| Clock | ✅ Right for | ❌ What breaks if misused |
|---|---|---|
| `currentTimeMillis` / `Instant` | Persisted timestamps, server correlation, calendar alarms, anything a human reads | Any duration maths — a clock correction makes deltas negative or huge |
| `uptimeMillis` | `Handler` scheduling, UI delays, animation pacing, battery-friendly pauses | Cache TTLs, rate limits, session timeouts — all extendable by letting the device sleep |
| `elapsedRealtime` | Timeouts, cooldowns, TTLs, "time since last sync", elapsed alarms | Displaying to users; persisting across reboot |
| `nanoTime` / `TimeSource.Monotonic` | Micro-benchmarks, in-process interval timing, tracing spans | Timestamps, cross-process correlation, anything spanning deep sleep |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Cache TTL / rate limit / session idle timeout | `SystemClock.elapsedRealtime()` deltas | `currentTimeMillis` or `uptimeMillis` |
| "Show this hint 500 ms after the screen appears" | `Handler.postDelayed` (uptime) or a coroutine `delay` | An `AlarmManager` alarm |
| Token expiry from a server | Compare `Instant.now()` against the server's `expiresAt`; refresh proactively — see [23 · Authentication & Identity](23-authentication-and-identity.md) | Elapsed-realtime deltas |
| Daily reminder at a wall-clock time | `AlarmManager.RTC_WAKEUP` (and re-arm on `ACTION_TIME_CHANGED` / `ACTION_TIMEZONE_CHANGED` / `BOOT_COMPLETED`) | `ELAPSED_REALTIME` |
| "Remind me in 2 hours" | `AlarmManager.ELAPSED_REALTIME_WAKEUP` | `RTC` |
| Timing a code block | `measureTime { }` / `nanoTime` | `currentTimeMillis` (millisecond granularity, jumps) |
| Deferrable background work with constraints | WorkManager — see [13 · Concurrency & Background Work](13-concurrency-and-background-work.md) | Hand-rolled alarms |
| A deadline that must survive reboot | Persist an `Instant`; on boot, recompute | Persist `elapsedRealtime` |

### 10 · 🔍 How to observe it
- **Force the bug:** `adb shell su 0 date …` or Settings → set the time forward an hour, then exercise
  your timeout. Wall-clock-based timeouts fail immediately.
- **Force deep sleep:** `adb shell dumpsys deviceidle force-idle`, wait, then
  `adb shell dumpsys deviceidle unforce`. Log `uptimeMillis` and `elapsedRealtime` before and after —
  the divergence is the whole lesson in two numbers.
- `adb shell dumpsys alarm | grep <your package>` lists your scheduled alarms with their type and
  trigger time — the fastest way to confirm you used the base you meant to.
- `adb shell dumpsys power` and `dumpsys batterystats` show wake locks and sleep history when a device
  never seems to enter deep sleep in testing.
- Inject a `Clock`/`TimeSource` abstraction instead of calling the statics directly, so tests can
  advance time and CI can prove the choice.

### 11 · 📚 References
- [Android reference — `SystemClock` (the canonical three-clock explanation)](https://developer.android.com/reference/android/os/SystemClock)
- [Android reference — `Handler`](https://developer.android.com/reference/android/os/Handler)
- [Android reference — `AlarmManager`](https://developer.android.com/reference/android/app/AlarmManager)
- [Kotlin — Time measurement](https://kotlinlang.org/docs/time-measurement.html)

---

## Dates: java.time, desugaring & kotlinx-datetime

### 1 · In one line
**`java.time` is available on every Android device via **core library desugaring**, which rewrites your
`java.*` references to bundled `j$.*` classes at dex time — with documented gaps on legacy devices you
must test for.**

### 2 · The problem it solves
`java.util.Date` is mutable, has a deprecated API surface, and stores a moment while pretending to be
a date. `Calendar` is mutable, zero-indexed for months, and impossible to reason about across DST.
`SimpleDateFormat` is mutable **and** not thread-safe, which produced one of the most common
"impossible" Android crashes for a decade. `java.time` (JSR-310) fixed all of this in Java 8 — but
Android only got it natively at API 26, and apps supporting older devices could not use it. Core
library desugaring removed that constraint entirely.

### 3 · Why it was designed this way
The OS cannot be updated on devices already in the field, so Google moved the problem into the build
tool: since the app's dex is generated on the developer's machine anyway, D8/R8 can **rewrite the
references** and ship the implementation inside the APK. The trade is explicit — your app carries
extra dex instead of the platform carrying the code — and it is the same mechanism that lets libraries
you depend on use modern Java APIs without forcing your `minSdk` up. `java.time` itself is designed
around a strict separation that the old API blurred: a *machine* moment (`Instant`), a *civil* date or
time (`LocalDate`, `LocalDateTime`), and a *zoned* combination (`ZonedDateTime`) — because those three
behave completely differently across DST and time-zone changes.

### 4 · 🏗️ How it works internally
- **Enable it** with `compileOptions { isCoreLibraryDesugaringEnabled = true }` plus a
  `coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:<version>")` dependency.
- **The mechanism is retargeting.** During dexing, D8/R8 rewrites references to supported `java.*`
  types and members so they point at **`j$.*`** implementations (`java.time.LocalDate` →
  `j$.time.LocalDate`). This rewriting touches type references, method invocations, field
  descriptors — everything in the class file — so your source is unchanged but the dex is visibly
  different.
- **The backport ships as additional dex** in the APK, increasing size and method count. R8 shrinks
  the unused parts, but "enable desugaring" is never free; measure the release artifact.
- **API boundaries need conversion.** On devices where the platform *does* provide the real
  `java.time` (API 26+), a `j$.time.LocalDate` you created must be converted before being handed to a
  platform API that expects `java.time.LocalDate`. D8 inserts the wrapper/conversion calls
  automatically at those boundaries — which is why the illusion holds at the source level but the dex
  contains adapter classes you did not write.
- **Documented limitations on legacy devices** (test them, don't assume): locale-sensitive formatting
  can differ for some **locale categories** because the backport does not carry the full CLDR data the
  platform has; **non-ISO chronologies** (Hijri, Japanese imperial, Thai Buddhist) have incomplete
  formatting support; **historical `ZoneRules`** — transitions before roughly 1970 — may be missing or
  approximate; and **transition-rule lists** used to project future DST changes can come back empty
  for some zones, so "next DST change" logic silently returns nothing.
- **Reflection and JNI do not participate.** Code that looks up `"java.time.LocalDate"` by name at
  runtime finds nothing on a legacy device — the class there is `j$.time.LocalDate`. Serialization
  frameworks that resolve types reflectively need explicit adapters.
- **`kotlinx-datetime`** is the multiplatform option: `LocalDate`, `LocalDateTime`, `TimeZone`,
  `DateTimePeriod`, and `Clock.System.now()`, with a deliberately smaller API surface than `java.time`
  (no chronologies, fewer formatters). On JVM/Android it delegates to `java.time`, so it still needs
  desugaring below API 26. 🟡 The `Instant`/`Clock` types have been migrating from `kotlinx-datetime`
  into the `kotlin.time` package of the stdlib — check which is current for your Kotlin version before
  choosing an import.
- **`SimpleDateFormat` thread-safety.** It holds a mutable `Calendar` field that `format`/`parse`
  mutate. A `static` instance shared across threads produces interleaved output, dates off by years,
  or an `ArrayIndexOutOfBoundsException` from deep inside `DigitList` — a crash with no application
  frame in the stack. `DateTimeFormatter` is immutable and thread-safe by design; a `static val` of
  one is correct.

### 5 · Example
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
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:<check current release>")
}
```

```kotlin
// 🔴 The decade-old crash: shared mutable formatter.
object Dates {
    val ISO = SimpleDateFormat("yyyy-MM-dd", Locale.US)   // 🔴 not thread-safe
}
// Two threads calling Dates.ISO.parse(...) → garbage dates or AIOOBE in DigitList.

// ✅ DateTimeFormatter is immutable and thread-safe — a static val is correct.
private val ISO_DATE: DateTimeFormatter = DateTimeFormatter.ISO_LOCAL_DATE

// ✅ Model the three concepts separately — this is the whole point of java.time.
val createdAt: Instant = Instant.now()                       // a machine moment, UTC
val userBirthday: LocalDate = LocalDate.of(1990, 5, 17)      // a civil date, no zone
val meeting: ZonedDateTime = LocalDateTime.of(2026, 8, 3, 9, 30)
    .atZone(ZoneId.of("Asia/Kolkata"))                       // civil time + rules

// ✅ Store the moment, render in the user's zone. Never store the rendering.
val displayed = createdAt.atZone(ZoneId.systemDefault())
    .format(DateTimeFormatter.ofLocalizedDateTime(FormatStyle.MEDIUM))

// ⚠️ DST: a local time can be SKIPPED (spring forward) or AMBIGUOUS (fall back).
//    atZone() silently resolves it — which is fine for display and wrong for alarms.
val zone = ZoneId.of("America/New_York")
val skipped = LocalDateTime.of(2026, 3, 8, 2, 30).atZone(zone)  // 02:30 does not exist
// ✅ Be explicit about which offset you meant.
val rules = zone.rules
val validOffsets = rules.getValidOffsets(LocalDateTime.of(2026, 3, 8, 2, 30))  // empty list
if (validOffsets.isEmpty()) rescheduleToNextValidTime()

// ⚠️ Legacy-device gap: transition rules can be empty under desugaring.
val nextDst = zone.rules.nextTransition(Instant.now())   // 🟡 may be null on old devices

// ✅ A recurring civil event is NOT an Instant. Store LocalTime + ZoneId + recurrence,
//    and recompute the Instant each time — otherwise the alarm drifts across DST.
data class DailyReminder(val at: LocalTime, val zone: ZoneId) {
    fun nextTrigger(now: ZonedDateTime = ZonedDateTime.now(zone)): Instant {
        val today = now.toLocalDate().atTime(at).atZone(zone)
        return (if (today > now) today else today.plusDays(1)).toInstant()
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Test on a real legacy-API device or emulator image**, not just your API 36 device. Every
  desugaring limitation above only manifests below API 26.
- `LocalDateTime` has **no time zone**. Two `LocalDateTime`s are not comparable as moments. Storing
  one for a deadline is a bug that only shows up when the user travels.
- Storing a `ZonedDateTime` as a string keeps the zone *name*; if the IANA rules for that zone change
  (governments change DST policy every year), the stored moment silently shifts. Store the `Instant`
  plus the zone ID separately when both matter.
- `Instant.now()` reads the **wall clock** — see [The three Android clocks](#the-three-android-clocks).
  It jumps.
- `Period` (calendar-aware: months, days) and `Duration` (exact: seconds, nanos) are not
  interchangeable. "One month" is not 30 days.
- The `desugar_jdk_libs` artifact has variants (`desugar_jdk_libs`, `_minimal`, `_nio`) with different
  API coverage and size. Picking the minimal one to save dex can remove APIs a dependency needs.
- Enabling desugaring changes the build for **every** module — check `analyzeReleaseR8Config` and the
  APK size delta in the same PR.

### 7 · 🧠 Misconceptions
- **"Desugaring updates Android."** It rewrites *your app's* dex and bundles the implementation. The
  OS is untouched.
- **"If it compiles it behaves identically on all API levels."** The backport has documented gaps in
  locale data, chronologies, and historical/future zone rules.
- **"Desugaring is free."** It adds dex, methods, and build time. Measure the release APK.
- **"`kotlinx-datetime` removes the need for desugaring."** On JVM/Android it delegates to
  `java.time`, so below API 26 you still need it.
- **"`SimpleDateFormat` is fine if I only format."** `format` mutates the internal `Calendar` too.
- **"`LocalDate` is a timestamp."** It is a civil date with no zone and no moment attached.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Core library desugaring | Modern `java.time` on every supported device; dependencies can use Java 8+ APIs | Extra dex + method refs; conversion shims at boundaries; legacy-device gaps |
| `java.time` | Immutable, thread-safe, models instant/local/zoned separately, huge API | Large API surface; easy to pick the wrong type; needs desugaring below API 26 |
| `kotlinx-datetime` | Multiplatform, small, Kotlin-idiomatic | Smaller API; still needs desugaring on Android; 🟡 `Instant`/`Clock` are migrating into the stdlib |
| `SimpleDateFormat`/`Calendar` | Available since API 1 | 🔴 Mutable, not thread-safe, error-prone — legacy only |
| `DateTimeFormatter` | Immutable and thread-safe; safe as a `static val` | Pattern letters differ subtly from `SimpleDateFormat` |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| A moment in time (created-at, expiry, event log) | `Instant` (store epoch millis/seconds) | `LocalDateTime`, or a formatted string |
| A birthday, an invoice date, a due date | `LocalDate` | `Instant` (shifts across time zones) |
| A recurring wall-clock event (daily reminder) | `LocalTime` + `ZoneId` + recurrence; recompute each occurrence | A precomputed list of `Instant`s (drifts across DST) |
| Formatting for the UI | `DateTimeFormatter.ofLocalizedDate*` with the user's locale/zone | Hard-coded patterns like `"dd/MM/yyyy"` |
| Machine-readable serialisation | `Instant.toString()` (ISO-8601) or epoch millis | Locale-dependent formatting |
| Kotlin Multiplatform module | `kotlinx-datetime` — see [22 · KMP & Beyond](22-kmp-and-beyond.md) | `java.time` in `commonMain` |
| Android-only app, `minSdk` < 26 | `java.time` + core library desugaring | Raising `minSdk` just for dates |
| Any new code | `java.time` types | `Date`, `Calendar`, `SimpleDateFormat` |

### 10 · 🔍 How to observe it
- **APK Analyzer** on the release build before and after enabling desugaring: the extra
  `classes*.dex` with `j$/time/...` packages is the backport, and the method-count delta is what you
  paid.
- Run the date test suite on an **API 24/25 emulator** with a non-Latin locale (`ja-JP`, `ar-EG`,
  `th-TH`) and a zone with historical oddities. That is where the documented gaps appear.
- Reproduce the `SimpleDateFormat` bug deliberately: hammer one static instance from 8 threads in a
  unit test. It fails within a few hundred iterations — a useful artefact for a code-review argument.
- Check Google's Java 8+ API desugaring **support table** before adopting any new JDK API; it is the
  authoritative list of what is backported.
- Test DST explicitly: `America/New_York` on 2026-03-08 (spring forward) and 2026-11-01 (fall back).

### 11 · 📚 References
- [Android — Java 8+ API desugaring support](https://developer.android.com/studio/write/java8-support)
- [Android — Java 8+ APIs available through desugaring (support table)](https://developer.android.com/studio/write/java8-support-table)
- [`desugar_jdk_libs` (GitHub)](https://github.com/google/desugar_jdk_libs)
- [Android reference — `java.time` package summary](https://developer.android.com/reference/java/time/package-summary)
- [Android reference — `java.text.SimpleDateFormat`](https://developer.android.com/reference/java/text/SimpleDateFormat)
- [kotlinx-datetime (GitHub)](https://github.com/Kotlin/kotlinx-datetime)
- [kotlinx-datetime API docs](https://kotlinlang.org/api/kotlinx-datetime/)

---

## Concurrency primitives & the JMM

### 1 · In one line
**Thread safety is not "the code looks sequential" — it is a set of *happens-before* edges, and
without one, a write on a binder thread may never become visible to the main thread.**

### 2 · The problem it solves
An Android app is multi-threaded whether you designed it that way or not: the main thread, binder
threads delivering `ContentProvider`/`Service`/AIDL calls, the Room transaction executor, OkHttp's
dispatcher pool, WorkManager's executor, `Dispatchers.Default`/`IO`, and every callback from a
platform service. Shared mutable state between any two of them is a data race unless something
establishes ordering. The Java Memory Model exists because "it worked on my device" is not a
correctness argument on hardware with weak memory ordering — which is every ARM device.

### 3 · Why it was designed this way
CPUs reorder loads and stores, keep values in registers, and buffer writes; compilers hoist, sink,
and eliminate reads. All of that is essential for performance and all of it is invisible to
single-threaded code. Rather than forbidding it, the JMM specifies exactly which reorderings are
observable and defines synchronisation actions that create **happens-before** edges. The design gives
you a small vocabulary — `volatile`, monitors, `final`, thread start/join, atomics — that you compose
to get the guarantees you need, and pays nothing for code that does not use it. ART implements the
same model, so everything here applies unchanged on Android.

### 4 · 🏗️ How it works internally
- **Happens-before** is the whole model: if action A happens-before action B, then everything A wrote
  is visible to B. Without such an edge, the compiler and CPU may reorder freely and B may see stale
  values *forever* — a read hoisted out of a loop never re-reads memory.
- **The edges you get for free:** monitor exit → subsequent monitor enter on the same lock; a
  `volatile` write → a subsequent `volatile` read of that field; `Thread.start()` → everything in the
  started thread; everything in a thread → a successful `join()`; static initialiser → any use of the
  class (which is why Kotlin `object` is a correct, lock-free singleton).
- **`@Volatile`** gives **visibility and ordering**, not atomicity. `@Volatile var n = 0; n++` is
  read-modify-write: two threads can both read 5 and both write 6.
- **`synchronized`** gives mutual exclusion **and** the happens-before edge. JVM monitors are
  **reentrant** — the owning thread may re-enter a block it already holds without deadlocking itself
  (the monitor keeps an owner and a recursion count). This is why nested `synchronized(this)` calls
  work. `kotlinx.coroutines.sync.Mutex` is deliberately **non-reentrant**: a coroutine that locks a
  `Mutex` it already holds deadlocks, because "the same coroutine" is not a concept the lock can
  cheaply identify across suspension.
- **Atomics** (`AtomicInteger`, `AtomicLong`, `AtomicReference`) provide lock-free
  read-modify-write via CAS. Two things bite: **`compareAndSet(expected, update)` compares reference
  identity (`===`), not `equals()`** — an "equal" but distinct object fails the CAS, which is usually
  what you want but is surprising the first time; and **ABA** — the value goes A → B → A between your
  read and your CAS, the CAS succeeds, and you have silently missed an intervening change. Use a
  version stamp or `AtomicStampedReference` when identity can cycle.
- **Safe publication & the final-field freeze.** The JMM guarantees that all writes to `final` fields
  in a constructor are visible to any thread that reads the object reference *after* construction
  completes — **provided the constructor does not leak `this`**. Registering a listener, starting a
  thread, or storing `this` in a static from inside the constructor publishes a partially-constructed
  object and voids the guarantee. For **non-final** fields there is no such promise; you need
  `volatile`, a lock, or class-initialisation.
- **Broken double-checked locking** is the canonical failure: without `volatile`, the reference
  assignment may become visible before the constructor's writes, so a second thread sees a non-null
  reference to an object with default-valued fields.
- **`ConcurrentHashMap`** makes the *map structure* thread-safe and gives you atomic
  `compute`/`merge`/`putIfAbsent`. It does **not** make the *values* safe: `map[k]!!.count++` is a
  race. `CopyOnWriteArrayList` copies the whole array on every write — correct for
  listener registries (many reads, rare writes), catastrophic for anything write-heavy.
- **`ThreadLocal`** on a **pooled** thread is a leak: the value lives as long as the thread, and
  Android's binder/executor threads outlive your `Activity`. Always `remove()` in a `finally`.
- **KMP/coroutine-native alternatives:** `kotlinx.atomicfu` for multiplatform atomics; coroutine
  `Mutex`, `StateFlow`, and `Channel` for structured coordination — see
  [03 · Coroutines & Flow](03-coroutines-and-flow.md). 🟡 The stdlib has been growing a
  `kotlin.concurrent.atomics` package; check its stability status for your Kotlin version.

### 5 · Example
```kotlin
// 🔴 Broken DCL: another thread can see a non-null reference to a half-built object.
class BadCache private constructor(val store: MutableMap<String, ByteArray>) {
    companion object {
        private var instance: BadCache? = null                  // 🔴 no @Volatile
        fun get(): BadCache = instance ?: BadCache(HashMap()).also { instance = it }
    }
}

// ✅ Simplest correct singleton: class initialisation is a happens-before edge,
//    performed once by the JVM/ART with no locking cost after the first use.
object DiskCache { val store = HashMap<String, ByteArray>() }

// ✅ If you genuinely need lazy + parameters, this is the correct DCL.
class ImageCache private constructor(context: Context) {
    companion object {
        @Volatile private var instance: ImageCache? = null      // ✅ volatile is required
        fun get(context: Context): ImageCache =
            instance ?: synchronized(this) {
                instance ?: ImageCache(context.applicationContext).also { instance = it }
            }
    }
}

// 🔴 Visibility, not atomicity. Two threads can both produce 6 from 5.
@Volatile private var retries = 0
fun onFailure() { retries++ }
// ✅
private val retries = AtomicInteger(0)
fun onFailure() = retries.incrementAndGet()

// ⚠️ CAS compares IDENTITY, not equals(). Both of these are data class instances
//    that are `==`, yet the CAS fails — because they are different objects.
val state = AtomicReference<Session>(Session("anon"))
val equalButDistinct = Session("anon")
check(state.get() == equalButDistinct)                  // true  (equals)
check(!state.compareAndSet(equalButDistinct, Session("user")))   // CAS FAILED (===)
// ✅ CAS against the reference you actually read.
val observed = state.get()
state.compareAndSet(observed, observed.copy(id = "user"))

// 🔴 Leaking `this` from the constructor voids the final-field freeze guarantee:
//    the listener can be invoked on another thread before `config` is assigned.
class Uploader(bus: EventBus) {
    private val config: Config
    init {
        bus.register(this)          // 🔴 `this` escapes before construction completes
        config = Config.load()
    }
}
// ✅ Construct fully, then publish.
class Uploader private constructor(private val config: Config) {
    companion object {
        fun create(bus: EventBus) = Uploader(Config.load()).also { bus.register(it) }
    }
}

// 🔴 Thread-safe map, unsafe value.
val counters = ConcurrentHashMap<String, AtomicInteger>()
counters["taps"]!!.set(counters["taps"]!!.get() + 1)    // race
// ✅ Atomic per-key update.
counters.computeIfAbsent("taps") { AtomicInteger() }.incrementAndGet()
// or, without the inner object:
val plainCounters = ConcurrentHashMap<String, Int>()
plainCounters.merge("taps", 1, Int::plus)

// 🔴 ThreadLocal on a pooled thread: the value outlives the Activity.
private val requestScope = ThreadLocal<UserSession>()
// ✅
try { requestScope.set(session); handle() } finally { requestScope.remove() }
```

### 6 · ⚠️ Caveats & gotchas
- Races reproduce far less often in **debug** builds: the interpreter/JIT does fewer optimisations and
  the timing differs. "It only happens in production" is the signature of a memory-model bug.
- `synchronized(this)` on a public object lets *anyone* lock you. Lock on a `private val lock = Any()`.
- Locking on a `String` literal or a boxed `Int` in the cache range locks a **shared, interned**
  object — an accidental global lock.
- Holding a lock across a suspension point or a blocking I/O call converts a fast critical section
  into an ANR. Never `synchronized { networkCall() }` on the main thread.
- `CopyOnWriteArrayList` writes are O(n) *with an allocation*; a "concurrent" list mutated in a loop is
  quadratic.
- Coroutines do not remove data races. Confinement to a single dispatcher does, but
  `Dispatchers.Default` is a *pool* — two coroutines on it run in parallel.
- `Collections.synchronizedMap` guards each call, not compound operations:
  `if (!map.containsKey(k)) map[k] = v` is still a race.

### 7 · 🧠 Misconceptions
- **"`@Volatile` makes it thread-safe."** It makes a single read or write visible and ordered. Compound
  updates still race.
- **"Coroutines eliminate races."** They structure *concurrency*. Shared mutable JVM state still needs
  the same primitives.
- **"`ConcurrentHashMap` makes my data thread-safe."** It makes the map thread-safe. Your values are
  your problem.
- **"`Mutex` is like `synchronized`."** `synchronized` is reentrant; coroutine `Mutex` is not — the
  second acquire deadlocks.
- **"CAS compares values."** It compares references. Two `equals` objects fail the CAS.
- **"`final` fields are always safely published."** Only if the constructor does not leak `this`.
- **"If I can't reproduce it in 1 000 runs, it's fixed."** Concurrency bugs are probabilistic; the fix
  must be an argument about happens-before edges, not a test result.

### 8 · ✅❌ Pros & cons
| Primitive | ✅ Gives you | ❌ Costs / risks |
|---|---|---|
| `@Volatile` | Visibility + ordering for one field; no locking | No compound atomicity; every read is a real memory read |
| `synchronized` | Mutual exclusion + happens-before; reentrant; simple | Blocks the thread; deadlock and lock-ordering risk; ANR on Main |
| `AtomicInteger`/`AtomicReference` | Lock-free RMW; scales under contention | CAS retry loops; ABA; identity-based comparison |
| `ConcurrentHashMap` | Thread-safe structure; atomic `compute`/`merge` | Higher memory than `HashMap`; values still unguarded |
| `CopyOnWriteArrayList` | Lock-free reads; perfect for listener lists | Every write copies the entire array |
| `ThreadLocal` | Per-thread context with no parameter plumbing | Leaks on pooled threads; invisible coupling |
| Kotlin `object` | Correct, lock-free lazy singleton via class init | Eager relative to first *use of the class*; not parameterisable |
| Coroutine `Mutex`/`StateFlow` | Suspends instead of blocking; structured | **Non-reentrant**; no help for plain shared JVM state |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Lazy singleton | Kotlin `object`, or `by lazy` | Hand-written double-checked locking |
| Singleton needing a `Context` | `@Volatile` + `synchronized` DCL, or a DI graph — see [10 · Dependency Injection](10-dependency-injection.md) | Non-volatile DCL |
| Counter / flag / simple state swap | `AtomicInteger` / `AtomicReference` | `@Volatile` + `++` |
| One-shot visibility flag written once, read often | `@Volatile` | `synchronized` on every read |
| Listener registry | `CopyOnWriteArrayList` | `ArrayList` + `synchronized` on every read |
| Shared mutable app state in coroutine code | `StateFlow` / `MutableStateFlow.update { }`, or confine to one dispatcher | Ad-hoc locks scattered across suspend functions |
| Compound map update | `ConcurrentHashMap.compute`/`merge`/`computeIfAbsent` | `get` then `put` |
| Per-request context on pooled threads | Coroutine context elements | `ThreadLocal` without `remove()` |
| Multiplatform atomics | `kotlinx.atomicfu` | `java.util.concurrent.atomic` in `commonMain` |

### 10 · 🔍 How to observe it
- **Stress test in a release build**: N threads × 100 000 iterations against the shared structure,
  asserting the invariant at the end. Run it in CI. One passing run proves nothing; a failing run
  proves everything.
- **ANR traces** (`/data/anr/traces.txt`, or the Play Console) show `waiting to lock <0x…> held by
  thread N` — that is your deadlock or your main-thread lock contention, with both stacks.
- **StrictMode** (`detectDiskReads`, `detectNetwork`, `detectCustomSlowCalls`, `penaltyDeath` in debug)
  catches the blocking work that usually accompanies bad locking.
- **Perfetto / systrace**: a main thread in `Blocked` state with a long monitor-contention slice is
  visually unmistakable.
- Add `check(Looper.myLooper() == Looper.getMainLooper())` (or the inverse) as an invariant at the top
  of thread-affine functions — it converts a silent race into an immediate, attributable crash.
- LeakCanary catches the `ThreadLocal`-on-a-pooled-thread retention pattern.

### 11 · 📚 References
- [JLS 17 — Threads and Locks (the Java Memory Model)](https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html)
- [Android — Threads and processes / performance](https://developer.android.com/topic/performance/threads)
- [Android reference — `java.util.concurrent.atomic` package](https://developer.android.com/reference/java/util/concurrent/atomic/package-summary)
- [Android reference — `AtomicReference` (identity-based CAS)](https://developer.android.com/reference/java/util/concurrent/atomic/AtomicReference)
- [Android reference — `ConcurrentHashMap`](https://developer.android.com/reference/java/util/concurrent/ConcurrentHashMap)
- [Android reference — `CopyOnWriteArrayList`](https://developer.android.com/reference/java/util/concurrent/CopyOnWriteArrayList)
- [Android reference — `ThreadLocal`](https://developer.android.com/reference/java/lang/ThreadLocal)
- [kotlinx-atomicfu (GitHub)](https://github.com/Kotlin/kotlinx-atomicfu)

---

## I/O: kotlin.io, Closeable & Okio

### 1 · In one line
**`use {}` guarantees the close (and attaches a failing `close()` as a *suppressed* exception), while
Okio moves 8 KiB `Segment`s between buffers instead of copying bytes — which is most of why OkHttp is
fast.**

### 2 · The problem it solves
`java.io` is composable but pushes every decision onto the caller: forget a `BufferedInputStream` and
you make one `read()` syscall per byte; nest four decorators and you copy the same bytes four times;
write the `try/finally` wrong and you leak a file descriptor (Android's per-process FD limit is finite
and `EMFILE` crashes are opaque). Meanwhile Android added a second problem: since scoped storage, most
user content is behind a `content://` `Uri` you cannot turn into a `File` path, so path-based code
simply stops working.

### 3 · Why it was designed this way
`use {}` exists because Kotlin has no `try-with-resources` statement — it is an **inline extension
function** instead, which gives the same guarantee with no new syntax and no lambda allocation. Okio
was designed around a different observation: the expensive part of stream processing is not the I/O,
it is the **copying** between the many `byte[]`s that decorator stacks create. If buffers are built
from fixed-size, poolable, *relinkable* segments, then "move these bytes from buffer A to buffer B"
becomes a pointer reassignment instead of an `arraycopy`. That is a data-structure decision, not an
I/O one, and it is why Okio also underpins OkHttp's framing, Moshi's JSON reading, and Coil's
decoding.

### 4 · 🏗️ How it works internally
- **`use {}`** is roughly: run the block in `try`; remember any exception; in `finally`, if there was
  **no** exception, call `close()` normally (so a failure there **propagates**); if there **was** one,
  call `close()` inside a nested `try` and attach any close failure via
  `originalException.addSuppressed(closeException)`. Consequences: you never lose the interesting
  exception to a noisy `close()`, and `Throwable.suppressed` is where the close failure went — a
  crash report showing only the read error may still have the disk-full error hiding in `suppressed`.
- **`kotlin.io` helpers** — `readText`, `readLines`, `readBytes`, `writeText`, `copyTo` — all
  materialise the whole payload in memory. `useLines`, `forEachLine`, `bufferedReader().use { }` are
  the streaming forms. `File.copyTo` uses an 8 KiB buffer by default; `walk`/`walkTopDown` return a
  lazy `Sequence<File>`.
- **Okio `Segment`.** A fixed **8 KiB** (`Segment.SIZE = 8192`) `ByteArray` plus `pos`/`limit`
  indices, `owner`/`shared` flags, and `prev`/`next` links. A `Buffer` is a circularly-linked list of
  segments plus a `size`.
- **Why moves beat copies.** `Buffer.write(source, byteCount)` can **unlink a whole segment from the
  source and link it into the destination** — O(1), no byte touched — when the segment is fully
  consumed and not shared. When only part is needed, Okio splits the segment (creating a shared view
  with copy-on-write semantics) rather than copying the payload. `ByteString`/`SegmentedByteString`
  extend the same idea to immutable data, so `snapshot()` of a large buffer shares segments.
- **`SegmentPool`** recycles detached segments in a small, fixed-capacity, thread-sharded free list, so
  a steady-state stream allocates approximately **zero** byte arrays after warm-up. Pooled segments do
  still occupy memory while the pool holds them.
- **`Source`/`Sink`** are the two-method abstractions (`read(Buffer, Long)`, `write(Buffer, Long)`);
  `BufferedSource`/`BufferedSink` add the rich API (`readUtf8Line`, `readByteString`, `select`,
  `writeUtf8`, `emit`, `flush`) on top of an internal `Buffer`. `Timeout`/`AsyncTimeout` attach
  deadlines; `AsyncTimeout` runs a single watchdog thread that interrupts overdue operations, which is
  how OkHttp enforces socket timeouts without a thread per call.
- **`File` vs `Uri` vs `ParcelFileDescriptor`.** `File` is valid only inside your app's own
  directories (`filesDir`, `cacheDir`, app-specific external dirs). A `content://` `Uri` is a handle
  into another app's `ContentProvider`; you open it with
  `ContentResolver.openInputStream`/`openFileDescriptor` and you must persist the *permission*
  (`takePersistableUriPermission`) if you want it to survive a reboot. `ParcelFileDescriptor` is the
  actual Linux file descriptor passed across Binder — it is what lets another process hand you a
  readable/writable FD without copying the file, and it is what you close to release it.

### 5 · Example
```kotlin
// ✅ use {} — closes on every path, and a failing close() is attached as suppressed.
val config = File(context.filesDir, "config.json").bufferedReader().use { it.readText() }

// ⚠️ What "suppressed" means in practice: the read error is what you see, the
//    close error is preserved rather than discarded.
try {
    sink.use { it.write(payload) }              // both write and close can throw
} catch (e: IOException) {
    Log.e(TAG, "write failed", e)
    e.suppressed.forEach { Log.e(TAG, "…and close failed", it) }   // ENOSPC often lives here
}

// 🔴 Whole-file read of user-selected content: a 2 GB video OOMs instantly.
val bytes = resolver.openInputStream(uri)!!.readBytes()

// ✅ Stream through Okio: constant memory, segment moves instead of byte copies.
fun importDocument(resolver: ContentResolver, uri: Uri, destination: File) {
    val source = resolver.openInputStream(uri)
        ?: throw FileNotFoundException("Cannot open $uri")
    source.source().buffer().use { input ->
        destination.sink().buffer().use { output ->
            output.writeAll(input)              // moves segments; does not copy bytes
        }
    }
}

// ✅ Line-by-line over a large log without loading it: lazy Sequence, closed by useLines.
val errorCount = File(context.cacheDir, "app.log").useLines { lines ->
    lines.count { it.contains("FATAL") }
}

// ✅ Persist access to a user-picked Uri across reboots.
resolver.takePersistableUriPermission(uri, Intent.FLAG_GRANT_READ_URI_PERMISSION)

// ✅ ParcelFileDescriptor: hand a real FD to a native/media component, then close it.
resolver.openFileDescriptor(uri, "r")?.use { pfd ->
    mediaExtractor.setDataSource(pfd.fileDescriptor)
}

// 🔴 Do not do this. A content:// Uri is not a path, and this "works" only for
//    the handful of providers that happen to expose one.
val path = uri.path                            // meaningless for most providers
File(path!!).readBytes()                       // FileNotFoundException / SecurityException

// 🔴 Blocking I/O on the main thread — StrictMode will tell you, users will feel it.
fun onCreate() { val json = file.readText() }
// ✅
suspend fun load() = withContext(Dispatchers.IO) { file.readText() }
```

### 6 · ⚠️ Caveats & gotchas
- **Okio does not make I/O non-blocking.** `writeAll` on the main thread is exactly as janky as
  `InputStream.read`. Dispatch it — see [03 · Coroutines & Flow](03-coroutines-and-flow.md).
- `readUtf8()` / `readByteArray()` on a `BufferedSource` materialise the **entire** remaining stream.
  Streaming APIs only help if you actually stream.
- An OkHttp `ResponseBody` may be consumed **once** and must be closed. Reading it twice, or forgetting
  to close it, leaks a connection out of the pool — see
  [12 · Networking, Serialization & Images](12-networking-serialization-images.md).
- Holding a `Buffer` alive holds its whole segment chain. A "small" cached buffer that once held a
  50 MB response retains those segments until it is cleared.
- `use {}` on a **nullable** receiver silently does nothing if the receiver is `null` — check for null
  before, not inside.
- Coroutine cancellation does **not** close a raw stream. A cancelled coroutine blocked in `read()`
  stays blocked until the read returns; use `withContext` + `use`, or explicit timeouts.
- Nested `use {}` blocks close inner-first, which is correct — but if the outer resource wraps the
  inner one, closing the outer usually closes the inner too, and double-close on some streams throws.
- `context.cacheDir` can be cleared by the system at any time; never treat it as durable storage.

### 7 · 🧠 Misconceptions
- **"`use {}` swallows exceptions from `close()`."** It attaches them as `suppressed` when the block
  already threw, and **propagates** them when it did not.
- **"Okio is an OkHttp implementation detail."** It is a standalone I/O library used by Moshi, Coil,
  Wire, and plenty of app code.
- **"A `Buffer` is one big byte array."** It is a linked list of 8 KiB segments — which is precisely
  what makes O(1) moves possible.
- **"Pooling means the memory is free."** Pooled segments are retained memory; the saving is
  allocation *churn*, not footprint.
- **"A `Uri` is a path."** It is a handle into a provider. `uri.path` is not a filesystem path.
- **"Segment moves mean zero copying always."** Partial reads split segments and *may* copy; the
  guarantee is "far fewer copies", not "none".

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| `use {}` | Guaranteed close; inline (no lambda object); suppressed-exception handling built in | Silent no-op on a null receiver; does not interrupt a blocked read on cancellation |
| `kotlin.io` one-liners | Extremely readable for small app-private files | `readText`/`readBytes` load everything into memory |
| Okio `Buffer`/`Segment` | O(1) segment moves; pooled allocation; rich UTF-8/binary API | Extra dependency and concepts for trivial file reads |
| `SegmentPool` | Near-zero allocation in steady state | Retains pooled memory; not a substitute for backpressure |
| `Timeout`/`AsyncTimeout` | One watchdog thread enforces deadlines for many sockets | A `Timeout` object does nothing unless the source/sink actually consults it |
| `Uri` + `ContentResolver` | Works with SAF, MediaStore, cloud providers, other apps | No path; permissions must be persisted; more code than `File` |
| `ParcelFileDescriptor` | Real FD across Binder with no copy | Must be closed explicitly; FD leaks crash the process with `EMFILE` |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Small app-private config/cache file | `File(...).readText()` / `writeText` in `use {}` | Pulling in Okio for 200 bytes |
| Large or unbounded input (uploads, media, logs) | Okio `BufferedSource`/`BufferedSink`, streaming | `readBytes()` / `readUtf8()` |
| Line-oriented processing | `useLines { }` (lazy `Sequence`, auto-closed) | `readLines()` (whole file in memory) |
| User-selected content | `ContentResolver.openInputStream(uri)` + `takePersistableUriPermission` | Converting the `Uri` to a `File` path |
| Passing a file to a native/media component | `ParcelFileDescriptor` via `openFileDescriptor` | Copying the file into your own directory first |
| Structured app data | Room or Proto DataStore — see [11 · Data & Persistence](11-data-and-persistence.md) | Hand-rolled file formats |
| Any I/O on the main thread | `withContext(Dispatchers.IO)` | Doing it in `onCreate` and hoping |
| Network bodies | OkHttp's `BufferedSource`, consumed once, inside `use {}` | Buffering the whole body to a `String` "just to log it" |

### 10 · 🔍 How to observe it
- **StrictMode** in debug with `detectDiskReads()`, `detectDiskWrites()`, `detectNetwork()`,
  `detectLeakedClosableObjects()`, and `penaltyDeath()`. The leaked-closable detector is the one that
  finds the `use {}` you forgot — it reports the **allocation** stack of the unclosed resource.
- **Memory Profiler** during a large copy: the Okio path shows a small, stable set of `byte[8192]`
  allocations (the pool warming up) instead of growing byte-array copies.
- `adb shell ls -l /proc/<pid>/fd | wc -l` while exercising the screen — a monotonically climbing FD
  count is a leak, and `EMFILE` is what you crash with if you ignore it.
- **Perfetto**: main-thread slices sitting in `read`/`write`/`fsync` are exactly the jank StrictMode
  is warning about.
- Log `e.suppressed` in your I/O error handling once; you will find close-time errors you have been
  discarding.

### 11 · 📚 References
- [Kotlin API — `use`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.io/use.html)
- [Okio — README (GitHub)](https://github.com/square/okio/blob/master/README.md)
- [Okio — documentation folder](https://github.com/square/okio/blob/master/docs/index.md)
- [Okio — `Segment` source](https://github.com/square/okio/blob/master/okio/src/commonMain/kotlin/okio/Segment.kt)
- [Okio — `SegmentPool` source](https://github.com/square/okio/blob/master/okio/src/commonMain/kotlin/okio/SegmentPool.kt)
- [Android — Access documents and other files from shared storage](https://developer.android.com/training/data-storage/shared/documents-files)
- [Android reference — `ContentResolver`](https://developer.android.com/reference/android/content/ContentResolver)
- [Android reference — `ParcelFileDescriptor`](https://developer.android.com/reference/android/os/ParcelFileDescriptor)
- [Android reference — `StrictMode`](https://developer.android.com/reference/android/os/StrictMode)

---
## Misc high-value APIs

### 1 · In one line
**A cluster of small stdlib tools whose failure modes are disproportionate to their size — chiefly
that `assert` is disabled by default on Android *and* always evaluates its condition, and that
`typealias` gives you a name with no type safety.**

### 2 · The problem it solves
Every codebase re-implements the same handful of things: building a collection then freezing it,
validating arguments, naming an ugly generic type, comparing objects by several keys, generating an
ID, doing something N times. The stdlib provides all of them; the value of knowing them is not
brevity, it is avoiding the subtly wrong hand-rolled version — the `require` that should have been a
`check`, the `Comparator` that allocates in a hot loop, the `Random` used for a security token.

### 3 · Why it was designed this way
Kotlin's design principle here is *pragmatism through inlining*: almost all of these are `inline`
functions, so `takeIf`, `repeat`, `require`, and `buildList` compile to the same bytecode you would
have written by hand — no lambda object, no call overhead. That is what makes it reasonable to prefer
the expressive form. The contract functions (`require`/`check`/`error`) additionally carry
`contract { returns() implies ... }` so the compiler propagates smart-casts and unreachability out of
them, which is why `require(x != null)` narrows `x` for the rest of the function.

### 4 · 🏗️ How it works internally
- **`typealias`** is a **compile-time alias only**. It creates no class, no wrapper, and no type
  safety: `typealias UserId = String` means a `UserId` and any other `String` are the same type to the
  compiler, and you can pass one where the other is expected. It erases to the underlying type in
  signatures. For actual safety use a `@JvmInline value class` — see
  [01 · Kotlin Language Deep Dive](01-kotlin-language-deep-dive.md).
- **`buildList`/`buildMap`/`buildSet`/`buildString`** allocate the mutable builder, run your block,
  and return it **read-only** (the returned `List` is the builder, marked as no longer writable — a
  further `(it as MutableList).add` throws `UnsupportedOperationException`). No defensive copy is
  made, so this is cheaper than `mutableListOf(...).toList()`. It is *structurally frozen*, not deeply
  immutable — the elements are still whatever they were.
- **`require`/`requireNotNull`** throw `IllegalArgumentException` (caller's fault); **`check`/
  `checkNotNull`** throw `IllegalStateException` (this object's fault); **`error(msg)`** throws
  `IllegalStateException` and is typed `Nothing`, so it works as an expression in `else ->` branches.
  All take the message as a **lambda** so it is only built when the check fails.
- **`assert`** on Kotlin/JVM is the trap: assertions are controlled by the JVM `-ea` flag, and **ART
  never enables them** — so on Android the assertion body never runs, in debug *or* release. Worse,
  `assert(expr)` takes `expr` as an **ordinary Boolean argument**, so **the condition is always
  evaluated** — you pay its cost and get none of its checking. Only the *message* is a lambda. Use
  `check`/`require` for anything you actually want enforced.
- **`lazy`** defaults to `LazyThreadSafetyMode.SYNCHRONIZED` — a `@Volatile` field plus double-checked
  locking, correct on any thread. `PUBLICATION` allows concurrent initialisation but publishes only
  one winner. `NONE` removes all synchronisation and is only safe when access is confined to one
  thread. Each `by lazy` creates one `Lazy` object per property per instance.
- **`takeIf`/`takeUnless`** are inline and return `T?`, which makes them elegant in an `?:` chain but
  a **boxing** hazard for primitives (`Int` → `Int?` → `java.lang.Integer`) and a readability hazard
  when chained more than once.
- **`repeat(n) { }`** is inline and compiles to a plain `for` loop with an `Int` index — free.
- **`TODO()`** returns `Nothing` and throws `NotImplementedError` at runtime. It type-checks
  anywhere, which is exactly why it ships to production; make it a lint/CI failure, not a habit.
- **`compareBy`/`thenBy`** build a `Comparator` chain; each `thenBy` wraps the previous comparator in
  another object, and the selector lambdas run on **every comparison** — O(n log n) selector
  invocations. In a hot sort, precompute the key or use `sortedWith(compareBy { ... })` once rather
  than rebuilding the comparator inside a loop. `compareByDescending`, `thenByDescending`, and
  `nullsFirst`/`nullsLast` cover the rest.
- **`Random`** — `kotlin.random.Random` is a seeded PRNG and is **not** cryptographically secure. For
  tokens, nonces, or anything an attacker sees, use `java.security.SecureRandom`. `Random(seed)` gives
  reproducible sequences for tests.
- **`UUID.randomUUID()`** is a **version-4** UUID drawn from `SecureRandom`, so it can block on entropy
  and is materially more expensive than an incrementing counter. It also allocates a `UUID` plus, on
  `toString()`, a 36-char `String`. Fine per request; wrong inside a per-item loop or a
  `RecyclerView` binder.

### 5 · Example
```kotlin
// 🔴 typealias gives a NAME, not a TYPE. This compiles and ships the bug.
typealias UserId = String
typealias OrderId = String
fun cancel(order: OrderId) { /* … */ }
val user: UserId = "u_42"
cancel(user)                       // 🔴 compiles happily — same type

// ✅ value class: same runtime representation, real compile-time safety.
@JvmInline value class OrderIdVc(val value: String)

// 🔴 assert on Android: the condition IS evaluated (you pay for it) and the
//    assertion is NEVER checked (you get nothing). Silent in debug and release.
assert(expensiveIntegrityCheck(state)) { "corrupt state" }
// ✅ Enforce it, or delete it.
check(state.isValid) { "corrupt state: $state" }
require(count >= 0) { "count must be >= 0 but was $count" }   // caller's fault
val cfg = requireNotNull(config) { "config must be set before start()" }
val label = when (kind) {
    Kind.A -> "a"
    Kind.B -> "b"
    else -> error("unhandled kind: $kind")        // Nothing — type-checks as String
}

// ✅ buildList: build mutably, return read-only, no defensive copy.
val actions: List<Action> = buildList {
    add(Action.Refresh)
    if (user.isAdmin) add(Action.Delete)
    addAll(plugins.map(Plugin::action))
}
// ⚠️ Structurally frozen, not deeply immutable:
(actions as MutableList).add(Action.Nuke)   // throws UnsupportedOperationException
actions[0].mutableField = "changed"         // …but elements are untouched by this

// ✅ lazy: pick the mode deliberately.
private val db by lazy { Room.databaseBuilder(...).build() }                  // SYNCHRONIZED
private val fmt by lazy(LazyThreadSafetyMode.NONE) { DecimalFormat("#,###") } // main-thread only

// ⚠️ takeIf boxes primitives and gets unreadable when chained.
val port: Int? = rawPort.takeIf { it in 1..65535 }        // Int?  → boxed
// ✅ clearer, unboxed
val port2 = if (rawPort in 1..65535) rawPort else DEFAULT_PORT

// ⚠️ Comparator selectors run on EVERY comparison — O(n log n) times.
val slow = items.sortedWith(compareBy({ it.name.lowercase() }, { it.createdAt }))
// ✅ Precompute the expensive key once per element.
val fast = items
    .map { it to it.name.lowercase() }
    .sortedWith(compareBy({ (_, key) -> key }, { (item, _) -> item.createdAt }))
    .map { (item, _) -> item }
// ✅ Multi-key with explicit null handling and direction:
val ordered = users.sortedWith(
    compareByDescending<User> { it.score }
        .thenBy(nullsLast()) { it.nickname }
        .thenBy { it.id }
)

// 🔴 Not secure. kotlin.random.Random is a PRNG.
val sessionToken = Random.nextLong().toString()
// ✅
val secure = ByteArray(32).also { SecureRandom().nextBytes(it) }

// ⚠️ UUID.randomUUID() draws from SecureRandom — do not call it per row.
override fun onBindViewHolder(h: VH, i: Int) { h.tag = UUID.randomUUID() }  // 🔴
```

### 6 · ⚠️ Caveats & gotchas
- `typealias` in a public API leaks: consumers see the underlying type, and Java callers never see the
  alias at all.
- Casting a `buildList` result back to `MutableList` to mutate it throws at runtime, not compile time.
- `require`/`check` messages are lambdas — but the *expression inside* still allocates the string when
  the check fails, so avoid heavyweight rendering of large objects.
- `by lazy` inside a `@Composable` is wrong; use `remember` — see
  [04 · Compose Internals & State](04-compose-internals-and-state.md).
- `lazy(NONE)` accessed from two threads can run the initialiser twice and hand different instances
  to different callers.
- `takeIf { }` on a nullable receiver still runs the predicate on a non-null value only via `?.`;
  `null.takeIf { }` does not compile without the safe call.
- `TODO()` in a `when` branch or an overridden method type-checks perfectly and only fails when a user
  hits that path.
- `UUID.fromString` is lenient in surprising ways on some platforms; validate untrusted input rather
  than assuming a round-trip.

### 7 · 🧠 Misconceptions
- **"`assert` works in debug builds."** It is disabled on Android in *all* builds, while still
  evaluating its condition.
- **"`typealias` creates a distinct type."** It creates a name. Use `value class` for safety.
- **"`buildList` returns an immutable list."** Read-only and structurally frozen; elements remain
  mutable.
- **"`require` and `check` are interchangeable."** They document *whose* fault it is and throw
  different exception types — worth keeping straight in crash triage.
- **"`lazy` is free."** It allocates a `Lazy` per property per instance and, by default, synchronises
  the first read.
- **"`Random` is random enough for tokens."** It is not a CSPRNG.
- **"`UUID.randomUUID()` is cheap."** It is `SecureRandom`-backed and can block on entropy.

### 8 · ✅❌ Pros & cons
| API | ✅ Use it for | ❌ Watch out for |
|---|---|---|
| `typealias` | Shortening `Map<String, List<Pair<Int, Foo>>>`, naming function types | Zero type safety; invisible to Java |
| `buildList`/`buildMap`/`buildString` | Conditional construction with no defensive copy | Read-only ≠ immutable; cast-and-mutate throws |
| `require`/`check`/`error` | Fail fast with intent-revealing exception types; smart-cast propagation | Message expressions can be expensive on the failure path |
| `assert` | 🔴 Nothing on Android | Never checked; condition always evaluated |
| `lazy` | Deferring expensive construction, thread-safely by default | Per-property allocation; wrong mode = duplicate init; wrong in Compose |
| `takeIf`/`takeUnless` | One-step conditional in an `?:` chain | Boxes primitives; unreadable when chained |
| `repeat` | Fixed-count loops, fully inlined | Nothing — it is a `for` loop |
| `TODO()` | Marking genuinely unfinished work during development | Type-checks anywhere; ships silently |
| `compareBy`/`thenBy` | Declarative multi-key ordering | Selectors run per comparison; comparator chain allocates |
| `Random` | Simulation, jitter, shuffling, tests (seedable) | Not cryptographically secure |
| `UUID.randomUUID()` | Request IDs, idempotency keys, file names | `SecureRandom` cost; 36-char string allocation |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Domain identifiers that must not be mixed up | `@JvmInline value class` | `typealias` |
| Conditional list/map construction | `buildList { }` / `buildMap { }` | `mutableListOf()` then `.toList()` |
| Validating a public function's arguments | `require` / `requireNotNull` | `assert` or a silent `return` |
| Validating this object's own state | `check` / `checkNotNull` | `require` |
| Exhaustive `when` fallthrough | `else -> error("…")` | `else -> {}` (hides new cases) |
| Invariants you want enforced in production | `check` | `assert` |
| Expensive object built at most once per instance | `by lazy` | Manual null-check field |
| Compose-scoped memoisation | `remember` / `rememberSaveable` | `by lazy` |
| Sorting by several keys | `compareBy { }.thenBy { }` | Hand-written `Comparator` with nested `if`s |
| Sorting a large list by an expensive key | Precompute keys, then sort | Recomputing inside the selector |
| Security tokens, nonces, salts | `SecureRandom` — see [18 · Security & Privacy](18-security-and-privacy.md) | `kotlin.random.Random` |
| Stable ID for a list item | The domain's own ID | `UUID.randomUUID()` per bind |

### 10 · 🔍 How to observe it
- Grep the codebase for `assert(` — every hit is dead code that still costs its condition. Add a lint
  rule or a detekt/ktlint custom rule so new ones cannot land.
- Add `-Xlint`-style CI grep for `TODO()` outside test sources; it is the cheapest possible guard.
- **Profile a sort**: put a counter in a comparator selector and log it after sorting 10 000 items —
  the ~n log n count is the argument for precomputing keys.
- **Memory Profiler / allocation tracking** during scrolling shows `UUID` and `String` churn
  immediately if IDs are generated per bind.
- Decompile (Tools → Kotlin → Show Kotlin Bytecode → Decompile) a function using `takeIf` on an `Int`
  to see the `Integer.valueOf` boxing that the source hides.
- For `lazy`, log the initialiser; if it prints twice you chose `NONE` on a multi-threaded path.

### 11 · 📚 References
- [Kotlin — Type aliases](https://kotlinlang.org/docs/type-aliases.html)
- [Kotlin — Inline functions](https://kotlinlang.org/docs/inline-functions.html)
- [Kotlin — Inline value classes](https://kotlinlang.org/docs/inline-classes.html)
- [Kotlin API — `LazyThreadSafetyMode`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-lazy-thread-safety-mode/)
- [Kotlin — Exceptions](https://kotlinlang.org/docs/exceptions.html)
- [Kotlin — Coding conventions](https://kotlinlang.org/docs/coding-conventions.html)
- [Android reference — `java.util.UUID`](https://developer.android.com/reference/java/util/UUID)

---

## Kotlin stdlib's hidden costs on Android

### 1 · In one line
**Kotlin's expressiveness is paid for in dex: inline functions duplicate code at every call site,
`kotlin-reflect` is megabytes, and R8 is the only reason the bill stays small — so measure the release
artifact, never the debug one.**

### 2 · The problem it solves
On the JVM, "one more library" costs disk. On Android it costs **APK size, dex method references,
class-loading time at startup, and memory for the loaded classes** — on devices with 2 GB of RAM and
slow storage. The historical 65 536 method-reference limit per dex file made this visceral; multidex
solved the hard limit but not the cost. Understanding what the stdlib actually contributes lets you
argue from numbers instead of folklore.

### 3 · Why it was designed this way
Kotlin deliberately pushes work to compile time — inlining lambdas to avoid allocation, generating
`equals`/`hashCode`/`copy` for data classes, synthesising null checks, boxing bridges, and
`DefaultImpls` for interface defaults. Each of these trades **code size** for **runtime speed and
safety**, which is the right trade only because R8 exists to delete whatever you did not use. The
whole toolchain is designed as a pair: a generous, generative front end and an aggressive
whole-program shrinker at the back. Judging Kotlin's cost without running R8 measures the wrong half.

### 4 · 🏗️ How it works internally
- **Dex method references.** A single `.dex` file can reference at most 65 536 methods; exceeding it
  requires multidex (native since API 21, so it is a size/startup issue now, not a build failure).
  `kotlin-stdlib` contributes several thousand method refs before shrinking — but R8 typically removes
  the vast majority, because a normal app touches a small fraction of it.
- **Inline functions duplicate bytecode.** Every call site of an `inline` function gets a full copy of
  the body. That is why `let/run/apply/also/use/repeat/require` cost no allocation — and why a large
  `inline` function called from 200 places is 200 copies in your dex. `reified` generics *require*
  inlining, so `inline fun <reified T> ...` cannot avoid it. The compiler warns about inlining
  functions with no lambda parameters precisely because the size cost buys nothing there.
- **`kotlin-reflect` is a separate, large artifact** (megabytes of dex) and is largely
  **shrinker-hostile**: reflective access is invisible to R8, so keeping it working means keep-rules
  that retain far more than the reflected members. Kotlin's *lightweight* reflection (`::class`,
  `javaClass`, simple `KClass` operations) is in the stdlib and does **not** pull in `kotlin-reflect`;
  it is `KClass.memberProperties`, `callBy`, `createInstance`, and friends that do. Most DI and
  serialization libraries deliberately use code generation (KSP) instead — see
  [10 · Dependency Injection](10-dependency-injection.md) and
  [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).
- **What else generates code you did not write:** `data class` (`equals`, `hashCode`, `toString`,
  `copy`, `componentN` per property), `enum class` (`values()` clones the backing array on **every**
  call — use `entries` instead), sealed hierarchies, `object` singletons (`INSTANCE` + clinit),
  lambdas that capture (an anonymous class or invokedynamic each), and non-inlined higher-order
  functions (a `Function0`/`Function1` instance per call site).
- **`Iterable` vs arrays in hot loops.** `for (x in list)` allocates an `Iterator` per traversal and
  dispatches virtually; `for (i in array.indices)` on an `IntArray` compiles to a plain indexed loop
  with no iterator, no boxing, and no megamorphic call. On a per-frame path (`onDraw`, a
  `RecyclerView` binder, a physics step) that difference is real; everywhere else it is noise. Extension
  operators on `Iterable` additionally allocate a result collection per stage — see
  [Collection operators & their allocation cost](#collection-operators--their-allocation-cost).
- **R8** does shrinking (tree-shaking unreachable code), optimisation (inlining, class merging,
  outlining, enum unboxing), and obfuscation in one pass, driven by `-keep` rules. Every over-broad
  keep rule (`-keep class com.myapp.** { *; }`) disables shrinking for that subtree, which is how apps
  end up "proving" that Kotlin is bloated.
- **Startup cost** is class loading and verification, not just size: fewer, smaller classes on the
  critical path measurably improves cold start. Baseline Profiles address the JIT side; see
  [14 · Performance & Memory](14-performance-and-memory.md).

### 5 · Example
```kotlin
// ⚠️ Inline with no lambda: the compiler warns — you get code duplication and no benefit.
inline fun formatCurrency(v: Long): String = "₹${v / 100}.${v % 100}"   // 🔴 drop `inline`

// ✅ Inline earns its keep when it removes a lambda allocation (and enables reified).
inline fun <T> measured(tag: String, block: () -> T): T {
    val start = System.nanoTime()
    return try { block() } finally { Log.d(tag, "${(System.nanoTime() - start) / 1_000_000}ms") }
}
// ⚠️ …but if `measured` is 40 lines and called from 200 sites, that's 200 copies.
//    Keep inline bodies small; delegate the bulk to a non-inline private function.
inline fun <T> measuredSmall(tag: String, block: () -> T): T {
    val start = System.nanoTime()
    return try { block() } finally { reportDuration(tag, start) }   // non-inline
}

// 🔴 enum values() clones the array on every call.
fun parse(raw: String) = Status.values().firstOrNull { it.wire == raw }
// ✅ `entries` returns a cached immutable list (Kotlin 1.9+).
fun parseFast(raw: String) = Status.entries.firstOrNull { it.wire == raw }

// 🔴 kotlin-reflect for something the compiler already knows.
fun <T : Any> nameOfSlow(kClass: KClass<T>) = kClass.memberProperties.map { it.name } // pulls reflect
// ✅ Lightweight reflection stays in the stdlib.
inline fun <reified T> tagOf(): String = T::class.java.simpleName

// ⚠️ Hot loop: iterator + boxing vs indexed primitive access.
fun sumSlow(values: List<Int>): Long {           // Iterator alloc + Integer unboxing per element
    var total = 0L
    for (element in values) total += element
    return total
}
fun sumFast(values: IntArray): Long {            // no iterator, no boxing
    var total = 0L
    for (i in values.indices) total += values[i]
    return total
}
// (Only worth doing on a measured per-frame path. Elsewhere prefer the readable form.)
```

```properties
# gradle.properties / build.gradle.kts — the only honest measurement setup
android.enableR8.fullMode=true
```
```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true        // 🔴 measuring size without this is meaningless
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Never judge size or method count from a debug build.** Debug is unminified and unshrunk; the
  numbers are 2–4× the truth.
- Over-broad `-keep` rules are the number-one cause of large release APKs. Audit
  `build/outputs/mapping/release/` — R8 emits `configuration.txt` (the full effective rule set) and
  `usage.txt` (what it removed).
- `kotlin-reflect` frequently arrives **transitively**. Run `./gradlew :app:dependencies` and look for
  it before assuming you are not shipping it.
- Removing the stdlib is not an option and not the point — it is a dependency of the language. The
  actionable levers are R8 configuration, avoiding `kotlin-reflect`, and not inlining large functions.
- Inlining interacts with coroutines: an `inline` function containing a `suspend` lambda still
  allocates continuation objects; inlining does not make suspension free.
- App Bundles mean users download a *split*, not your universal APK. Measure the delivered size with
  the bundle tool or the Play Console, not `ls -l` on the APK.
- `values()` → `entries` matters mainly inside loops; one call in `onCreate` is irrelevant.

### 7 · 🧠 Misconceptions
- **"Kotlin makes APKs much bigger than Java."** After R8, the stdlib contribution is small for a
  normal app. Unshrunk comparisons are meaningless.
- **"`inline` is always faster."** It trades dex size for allocation; on a cold-start path more code
  can be *slower* to load and verify.
- **"Reflection is reflection."** `::class.java.simpleName` is cheap and shrinker-visible;
  `kotlin-reflect`'s full metadata API is neither.
- **"Multidex is a problem to be solved."** Native since API 21; the real concern is startup and size.
- **"Sequences/arrays everywhere will speed up my app."** These micro-optimisations matter on measured
  hot paths only; applied globally they hurt readability for no gain.
- **"R8 will fix it."** R8 removes *unreachable* code. Anything a keep rule retains, or anything
  reached reflectively, stays.

### 8 · ✅❌ Pros & cons
| Feature | ✅ Benefit | ❌ Dex/runtime cost |
|---|---|---|
| `inline` + lambdas | No `Function` allocation, non-local return, `reified` | Body duplicated at every call site |
| `data class` | Correct `equals`/`hashCode`/`copy`/destructuring for free | ~5 + N generated methods per class |
| `enum class` | Type-safe constants, exhaustive `when` | Class + instances; `values()` clones per call |
| `kotlin-reflect` | Full runtime metadata (property names, call-by-name) | Megabytes of dex; hostile to shrinking |
| Sequences | Lazy, low intermediate allocation on big pipelines | Iterator objects and megamorphic dispatch on small ones |
| `Iterable` extensions | Extremely readable pipelines | Intermediate collection per stage |
| Primitive arrays in hot loops | No boxing, no iterator, contiguous memory | Verbose; fixed size; only worth it when measured |
| R8 full mode | Aggressive shrinking, optimisation, obfuscation | Needs correct keep rules; harder stack traces without mapping upload |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Measuring app size or method count | Minified **release** build, via APK Analyzer / bundletool | A debug APK |
| Writing a small higher-order utility | `inline` it | Leaving the `Function` allocation |
| Writing a large higher-order utility | Keep the inline shell tiny; delegate to a non-inline body | Inlining 100 lines everywhere |
| Needing property names / dynamic construction | KSP code generation | `kotlin-reflect` |
| Needing just a class name or `T::class` | `inline fun <reified T>` + `::class.java` | `kotlin-reflect` |
| Per-frame numeric loop | `IntArray`/`FloatArray` with an indexed loop | `List<Int>` with operator chains |
| Ordinary business logic | Idiomatic collection operators | Premature micro-optimisation |
| Enum lookup in a loop | `entries` (or a prebuilt `Map`) | `values()` per call |
| Shrinking regressions | Diff `usage.txt`/`configuration.txt` between releases | Guessing which rule caused it |

### 10 · 🔍 How to observe it
- **APK Analyzer** (Build → Analyze APK, or `apkanalyzer`): per-dex method counts, per-package
  contribution, and a diff between two APKs. This is the primary instrument for every claim in this
  section.
- `./gradlew :app:assembleRelease` then inspect `app/build/outputs/mapping/release/usage.txt` (removed
  code) and `configuration.txt` (the effective keep rules, including rules injected by libraries).
- `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` to prove whether
  `kotlin-reflect` is on the classpath and which dependency pulled it in.
- **Macrobenchmark** `startup` with `StartupMode.COLD` before/after a dependency or keep-rule change —
  size changes that matter usually show up in class loading.
- Android Vitals / Play Console for real-world **download and install size**, which is what users
  actually experience with App Bundles.
- Compare bytecode: Tools → Kotlin → Show Kotlin Bytecode on a file using `inline` heavily, to see the
  duplication concretely.

### 11 · 📚 References
- [Android — Shrink, obfuscate, and optimize your app (R8)](https://developer.android.com/build/shrink-code)
- [Android — Reduce your app size](https://developer.android.com/topic/performance/reduce-apk-size)
- [Android — Analyze your build with APK Analyzer](https://developer.android.com/studio/debug/apk-analyzer)
- [Android — Macrobenchmark overview](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)
- [Kotlin — Inline functions](https://kotlinlang.org/docs/inline-functions.html)
- [Kotlin — Reflection](https://kotlinlang.org/docs/reflection.html)

---
## 🧩 Design patterns in play

The stdlib is a catalogue of classical patterns with the ceremony removed — Kotlin's language
features (lambdas, inline functions, extension receivers, delegation) collapse most GoF structures
into a single function. Recognising them is what lets you argue about a stdlib API in design terms
rather than trivia.

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `buildList` / `buildMap` / `buildString` | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) | Stepwise mutable construction behind a scoped receiver, then a read-only product handed back | Builder = `MutableList` receiver · Director = your lambda · Product = read-only `List` |
| Okio `SegmentPool` | [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#object-pool) | Fixed-capacity free list of 8 KiB `Segment`s recycled across buffers instead of reallocated | Pool = `SegmentPool` · Reusable = `Segment` · Client = `Buffer` |
| Kotlin `object` / `by lazy` | [Singleton](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#singleton) | One instance guaranteed by class initialisation (an implicit happens-before edge), no locking after first use | Singleton = the `object` · Guard = clinit / `Lazy` |
| `Comparator` · `compareBy` · `thenBy` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) | Ordering is an interchangeable algorithm object passed into `sortedWith` | Strategy = `Comparator` · Context = the sort · Concrete = each selector chain |
| `Sequence` / `Iterator` | [Iterator](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#iterator) | Sequential access to a possibly-infinite aggregate without exposing its representation | Iterator = `Iterator<T>` · Aggregate = `Sequence<T>` · Client = terminal operation |
| `use { }` | Execute Around 🟡 | Not GoF, but the canonical name: fixed acquire/release bracket with a caller-supplied middle | Bracket = `use` · Resource = `Closeable` · Body = the lambda |
| `by lazy` as a deferred-initialisation stand-in | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) (virtual) 🟡 | The `Lazy` object stands in for the real value and materialises it on first access | Proxy = `Lazy<T>` · RealSubject = `T` · Client = property reader |
| Okio `BufferedSource` / `BufferedSink` | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) | Wraps a `Source`/`Sink` and adds buffering plus a richer API while preserving the interface | Component = `Source` · Decorator = `RealBufferedSource` · Concrete = socket/file source |
| `ArrayMap` / `SparseArray` / `Integer` cache | [Flyweight](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#flyweight) 🟡 | Intrinsic state shared or elided (no per-entry `Node`, cached small `Integer`s) to cut per-object overhead | Flyweight = cached box / packed array slot · Factory = `Integer.valueOf` · Client = the map |
| `Result` / `runCatching` | Result Object 🟡 | Not GoF; success-or-failure modelled as a value in the return position instead of control flow | Value = `Result<T>` · Producer = `runCatching` · Consumer = `fold`/`getOrElse` |
| Okio `Timeout` / `AsyncTimeout` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) 🟡 | A pluggable deadline policy consulted by the source/sink rather than hard-coded into it | Strategy = `Timeout` · Context = `Source`/`Sink` · Concrete = `AsyncTimeout` watchdog |
| `ThreadLocal` | Registry 🟡 | Not GoF; a well-known lookup keyed implicitly by the current thread | Registry = `ThreadLocal<T>` · Key = the thread · Value = per-thread context |
| `PersistentList` structural sharing | [Flyweight](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#flyweight) 🟡 | Versions share unchanged trie nodes; only the path to the change is copied | Shared state = unchanged nodes · Client = each version |
| `Iterable` → `Sequence` → `Iterable` conversions | [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) | `asSequence()`/`toList()` convert between two traversal contracts without changing the data | Adapter = `asSequence` · Adaptee = `Iterable` · Target = `Sequence` |

> 🟡 The last-column claims marked 🟡 are *pattern-shaped*, not names the library authors used. Say
> "this is Strategy-shaped" in a design review, not "the authors implemented Strategy".

---

## 🎤 Senior-level questions

**1. `List` in Kotlin is called "read-only", not "immutable". Why does that distinction matter in practice?**
- **The core mechanics:** `List<T>` is an interface without mutators; it is not a guarantee about the object. `mutableListOf<Int>()` returns an `ArrayList`; assigning it to a `List` variable, or returning it from a function typed `List`, hands out a reference that the holder can still cast back to `MutableList` — and, more commonly, that *you* still hold and mutate. The consumer sees a collection changing underneath them.
- **The production & Compose impact:** Real immutability requires either a defensive copy, `buildList` (structurally frozen), or a `PersistentList`. In Compose, a `List` parameter is unstable to the compiler precisely because read-only does not mean unchanging.

**2. Why is `distinct()` order-preserving when a `Set` is unordered?**
- **The implementation detail:** `distinct()` is implemented as `toMutableSet().toList()`, and Kotlin's `toMutableSet()` returns a **`LinkedHashSet`**, which maintains a doubly-linked list through its entries in insertion order. You get set semantics with encounter order preserved, at the cost of two link fields per entry.
- **How `distinctBy` differs:** `distinctBy` takes a different route — a `HashSet` for the seen keys plus an `ArrayList` for the output — which also preserves order, but through the list, not the set.

**3. Sequences are lazy, so when do they lose?**
- **Where they lose:** On small collections and short chains. Each intermediate operation wraps the previous one in another `Sequence` object with its own `Iterator`, so every element crosses several virtual `hasNext`/`next` calls. Those call sites become **megamorphic** (many receiver types), which defeats inline caching, and the lambdas cannot be inlined across the chain boundary the way `Iterable.map { }`'s can.
- **The crossover rule:** For a 20-element list with two operations, the eager version allocates two small arrays and runs two tight monomorphic loops — and wins. Sequences pay off when the collection is large, the source is infinite, the chain is long, or a short-circuiting terminal (`first`, `any`, `take`) lets you skip most of the work.

**4. Why was `Duration` designed as a value class over a single `Long` rather than two fields or a sign-magnitude encoding?**
- **Zero-allocation representation:** A `value class` over one `Long` means a `Duration` in a local variable, parameter, or return position is *just a long* — no allocation, no indirection, no GC pressure — which matters because durations appear in hot paths like frame timing and timeouts.
- **Bit-level encoding:** One `Long` cannot hold both nanosecond precision and a multi-century range, so the encoding spends the **low bit as a unit discriminator** (0 = nanoseconds, 1 = milliseconds) and stores the magnitude in `rawValue shr 1`. Because that shift is arithmetic, the payload is ordinary two's-complement signed — **not** sign-magnitude — so negative durations need no special case, and comparison and negation stay cheap. Infinities are reserved extreme millisecond encodings, and arithmetic saturates to them instead of overflowing.

**5. Why does Android ship three clocks instead of one good one?**
- **Three incompatible requirements:** A calendar clock must be correctable by NTP and the user, so it must be allowed to jump. A UI scheduling clock must *stop* during deep sleep, or the device would wake to run animations nobody can see — so `Handler.postDelayed` is built on `uptimeMillis`. An elapsed-time clock must keep counting through deep sleep, or every TTL and rate limit would be defeatable by letting the phone sleep — hence `elapsedRealtime`.
- **The Android-specific trap:** `System.nanoTime()` (and therefore Kotlin's `TimeSource.Monotonic`) uses the **uptime** base, so the "obviously correct monotonic clock" also excludes deep sleep.

**6. 🔍 Diagnose this: a `RecyclerView` scrolls smoothly on your Pixel but stutters on a 3-year-old mid-range device, and the Memory Profiler shows heavy allocation during scroll.**
- **Root causes in `onBindViewHolder`:** In order of frequency: collection operator chains inside `onBindViewHolder` (each `filter`/`map` stage allocates a new `ArrayList` per bind — hoist it out or switch to `asSequence()`), autoboxing from `Map<Int, T>`/`List<Int>` (each miss outside the `Integer` cache range allocates), `String` building or `SimpleDateFormat`/`DecimalFormat` construction per row, `UUID.randomUUID()` per bind, and regex compilation inside the binder.
- **How to verify:** All of these are invisible on a fast device with a big heap and obvious on a slow one. Confirm with allocation tracking scoped to the scroll, then verify the fix with a Macrobenchmark `FrameTimingMetric`, not by feel.

**7. 🔍 Diagnose this: a value written by a background thread is never seen by the main thread — no crash, no exception, the UI just shows the old value forever, and only on some devices.**
- **Why it happens:** That is a visibility bug, not a logic bug. Without a happens-before edge between the write and the read, the JIT may hoist the read out of the loop into a register and the CPU may keep the write in a store buffer; the reader can legally observe the stale value indefinitely. "Only on some devices" is the giveaway — ARM's weaker memory ordering exposes it where x86 emulators do not, and debug builds optimise less.
- **The fix:** Add an ordering edge: `@Volatile` for a single field, `synchronized` for a compound update, an `Atomic*` for read-modify-write, or — preferably — hand the value across a `StateFlow`/`Channel` so the framework provides the edge. Note that a stress test passing 1 000 times proves nothing; the argument must be about the edge.

**8. `AtomicReference.compareAndSet` returns `false` even though the objects are `equals`. Why?**
- **Identity vs equality:** CAS is defined on **reference identity** (`===`), not `equals()`. This is not an oversight: the whole point of CAS is to detect that *nothing swapped the slot* since you read it, and only identity can answer that cheaply and race-free. You must CAS against the exact reference you read (`val seen = ref.get(); ref.compareAndSet(seen, seen.copy(...))`).
- **Two failure modes:** Passing a freshly-constructed "equal" expected value always fails, and **ABA** — if the slot goes A → B → A your CAS succeeds while silently missing the intervening change. Use a version counter or `AtomicStampedReference` when values can recur.

**9. Why is `assert` worse than useless on Android?**
- **Dead code that still costs CPU:** First, JVM assertions require the `-ea` flag and **ART never enables them**, so the assertion body never runs in debug *or* release — it is dead code. Second, `assert(condition)` takes the condition as an ordinary `Boolean` argument, so **the condition is always evaluated** even though the result is discarded; only the *message* is a lambda.
- **What to use instead:** You pay the cost and get no checking. Anything worth asserting should be `check` (this object's state, `IllegalStateException`) or `require` (the caller's arguments, `IllegalArgumentException`).

**10. Your app supports `minSdk` 23 and uses `java.time`. What actually makes that work, and what should you test?**
- **How desugaring works:** During dexing, D8/R8 **retargets** your `java.time.*` references to bundled **`j$.time.*`** implementations shipped inside the APK, and inserts conversions where values cross into platform APIs that expect the real types on API 26+.
- **What to test on a pre-26 device:** Locale-sensitive formatting for non-Latin locales (some locale categories differ from the platform's CLDR data), non-ISO chronologies (Hijri/Japanese/Buddhist formatting is incomplete), historical `ZoneRules` (pre-1970 transitions may be missing), and future DST projection (`nextTransition` / transition-rule lists can come back empty). Also check the release APK size — the backport is real dex.

**11. Why does Compose care about `PersistentList`, and what exactly does strong skipping change?**
- **Instance vs value comparison:** Since Kotlin 2.0.20 strong skipping is on by default, so all restartable composables become skippable and the question is no longer *whether* a composable can skip but *how its parameters are compared*. Unstable parameters are compared by **instance equality (`===`)**, stable ones by **`Object.equals()`**.
- **Why `PersistentList` wins:** A `List` is unstable, so a freshly-built-but-equal list is a different instance and forces recomposition. `PersistentList` is annotated stable, so it is compared by value — and its structural sharing makes "unchanged" versions genuinely identical anyway. Thus persistent collections **restore value comparison and stability**, not just "enable skipping".

**12. When are `ArrayMap`/`SparseArray` actually the right choice, and when are they a cargo cult?**
- **The trade-off:** They win at small sizes because they avoid `HashMap`'s per-entry `Node` allocation and, for `SparseArray`, the autoboxing of `Integer` keys — two parallel arrays plus binary search instead. The trade is O(log n) lookup and O(n) insertion in the middle, so as `n` grows the constant-factor saving is overtaken by the algorithmic one ("hundreds of entries at most", measured on device).
- **Modern caveats:** Current AndroidX `SimpleArrayMap`/`ArrayMap` no longer keep the old small-array caches older articles describe, and AndroidX now recommends `MutableScatterMap` for general-purpose performance work. Using `ArrayMap` for a 10 000-entry cache because "it's the Android one" is the cargo cult.

**13. Why must you never persist a `hashCode()`?**
- **Process-scoped contract:** `Object.hashCode()`'s default is identity-based and varies per process. Even for value types the contract only requires consistency *within* a single execution — `String.hashCode` happens to be specified, but nothing else is, and library implementations change between versions.
- **The production failure:** Persisting a hash as a cache key, a dedup key, or a database ID produces a store that silently misses or collides after an app update or a process restart. If you need a stable digest, choose one explicitly (SHA-256 over a defined serialisation) and version it.

**14. `runCatching` swallowed a coroutine cancellation and your ViewModel hung. What happened?**
- **The mechanism:** `runCatching` catches `Throwable`, and coroutine cancellation is delivered as a `CancellationException` — a `Throwable`. Catching it breaks structured concurrency: the coroutine's cancellation is never propagated, `join`/`await` may never complete, and the parent scope waits forever.
- **The fix:** Rethrow it explicitly (`catch (e: CancellationException) { throw e }`, or a `runCatching` wrapper that does so), and generally prefer a sealed result type at architectural boundaries where the failure modes are known. See [03 · Coroutines & Flow](03-coroutines-and-flow.md).

**15. When does `System.currentTimeMillis()` beat `elapsedRealtime()`?**
- **Civil time vs elapsed duration:** Whenever the value must mean something outside this boot of this device: a server-issued expiry, a "created at" you persist, a timestamp correlated with backend logs, a calendar alarm. Elapsed realtime is meaningless across reboots and across devices.
- **Rule of thumb:** Use **wall clock for points in civil time you store or share; monotonic clocks for durations you measure.** When a wall-clock comparison is security-relevant (token expiry), trust the server's clock rather than the device's.

---

## ✅ Best practices checklist

- 🔴 **Never treat `List` as immutable.** Return `buildList { }`, a defensive copy, or a
  `PersistentList` when the consumer must not observe changes.
- 🔴 **Never persist `hashCode()`** — not as a cache key, a dedup key, or an ID. Use an explicit,
  versioned digest.
- 🔴 **Never use `Double`/`Float` for money.** Use `BigDecimal` or a minor-unit `Long`.
- 🔴 **Never use `assert` on Android.** It is disabled in every build while still evaluating its
  condition. Use `check` / `require`.
- 🔴 **Never let `runCatching` swallow `CancellationException`.** Rethrow it, or use a sealed error
  type at boundaries.
- 🔴 **Never use `currentTimeMillis` deltas for timeouts, TTLs, or rate limits.** Use
  `SystemClock.elapsedRealtime()`.
- 🔴 **Never persist `elapsedRealtime`/`uptimeMillis`/`nanoTime` values** — they reset on reboot and
  their origin is arbitrary.
- 🔴 **Never share a `SimpleDateFormat` across threads.** Use `java.time` + `DateTimeFormatter`.
- 🔴 **Never rely on `@Volatile` for compound updates** (`count++`). Use an atomic or a lock.
- 🔴 **Never leak `this` from a constructor** — it voids the final-field freeze guarantee and
  publishes a half-built object.
- 🔴 **Never use `kotlin.random.Random` for anything security-relevant.** Use `SecureRandom`.
- 🔴 **Never call `lowercase()`/`uppercase()` for machine comparison without a fixed locale.**
  `lowercase(Locale.ROOT)` — the Turkish-i bug is real.
- 🔴 **Never use `==` on a `data class` containing an array.** Override `equals`/`hashCode` or use a
  `List`.
- 🔴 **Never judge APK size or method count from a debug build.** Measure a minified release.
- 🟠 **Hoist collection pipelines out of `onBind`/`onDraw`/recomposition.** Each stage allocates a
  list per call.
- 🟠 **Reach for `asSequence()` when the chain is long, the collection is large, or a terminal
  short-circuits** — and measure rather than applying it by reflex to small lists.
- 🟠 **Prefer `ArrayMap`/`SparseArray` for small, hot, integer-keyed maps**; measure before assuming,
  and consider `MutableScatterMap` for general performance work.
- 🟠 **Use `PersistentList` for Compose state** so parameters are compared by value under strong
  skipping.
- 🟠 **Use primitive arrays in measured hot numeric loops** and idiomatic collections everywhere else.
- 🟠 **Compile `Regex` once into a `val`**, never inside a loop or a bind.
- 🟠 **Prefer `..<` over `until`** for exclusive ranges, and `indices` over manual bounds.
- 🟠 **Choose the `AlarmManager` base to match the promise**: `RTC_WAKEUP` for wall-clock events,
  `ELAPSED_REALTIME_WAKEUP` for "in N hours".
- 🟠 **Test date logic on a pre-API-26 device** with a non-Latin locale and a DST boundary when using
  core library desugaring.
- 🟠 **Close everything with `use { }`**, and log `Throwable.suppressed` — close-time failures hide
  there.
- 🟠 **Stream large or user-selected content with Okio**; never `readBytes()` a `content://` `Uri`.
- 🟠 **Always `remove()` a `ThreadLocal`** in a `finally` — pooled threads outlive your components.
- 🟠 **Keep `inline` function bodies small** and delegate the bulk to a non-inline private function.
- 🟠 **Avoid `kotlin-reflect`**; prefer KSP code generation or `reified` + `::class.java`.
- 🟠 **Use `entries` instead of `values()`** for enums in loops.
- 🟠 **Enable StrictMode in debug** with `detectLeakedClosableObjects()` and `penaltyDeath()`.

---

**Previous:** [01 · Kotlin Language Deep Dive ←](01-kotlin-language-deep-dive.md) · **Index:** [README](README.md) · **Next:** [03 · Coroutines & Flow →](03-coroutines-and-flow.md)
