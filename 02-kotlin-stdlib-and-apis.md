# 02 · Kotlin Standard Library & Everyday APIs

> The standard library is the set of functions and types that comes with Kotlin: lists, text, numbers, ranges, time, files. This chapter teaches the ones you will use every day, then what each of them costs, because on a phone a one-line expression can create thousands of objects or give a different answer after the device has slept.

You need [Part 1 of chapter 01](01-kotlin-language-deep-dive.md): functions, classes, null, lambdas and data classes. The chapter has three parts.

1. **Everyday tools:** [your first look at collections](#-beginner-mental-model--60-second-intuition) · [Collections](#collections-read-only-vs-immutable) · [Collection operators](#collection-operators--their-allocation-cost) · [Equality](#equality--hashing) · [Strings](#strings--text) · [Numbers](#numbers) · [Ranges](#ranges--progressions) · [Small useful functions](#misc-high-value-apis)
2. **Failures, time and files:** [Result](#result--runcatching) · [Durations](#kotlintime-duration--timesource) · [The three clocks](#the-three-android-clocks) · [Dates](#dates-javatime-desugaring--kotlinx-datetime) · [Files and streams](#io-kotlinio-closeable--okio)
3. **Large lists, several threads and small apps:** [Sequences](#sequences) · [Arrays](#arrays--primitive-arrays) · [Android's compact collections](#androids-memory-optimised-collections) · [Persistent collections](#kotlinxcollectionsimmutable--compose-stability) · [Threads and shared data](#concurrency-primitives--the-jmm) · [Hidden costs](#kotlin-stdlibs-hidden-costs-on-android)

For practice and lookup: [Exercises](#exercises) · [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading, do Part 1 and Part 2**, reading the opening, the example and the caveats of each topic and skipping "How it works internally". Then go to [chapter 03](03-coroutines-and-flow.md). Part 3 makes most sense after chapters 03 and 04, when you have a slow list or two threads to worry about.

As in chapter 01, a block containing `fun main()` is a complete program that was compiled and run with Kotlin 2.5.0. You can paste it into <https://play.kotlinlang.org>. Statements about cost describe which objects are created. They are not benchmarks; how much it matters depends on your data and device.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### Three kinds of collection

A tea stall needs to keep its orders in the sequence they arrived, know which tables are occupied, and look up a price by name. Those are three different jobs, and Kotlin has a collection for each.

```kotlin
fun main() {
    val orders = listOf("tea", "samosa", "tea")
    val occupiedTables = setOf(4, 7, 4)
    val prices = mapOf("tea" to 20, "samosa" to 25)

    println(orders)
    println(occupiedTables)
    println(7 in occupiedTables)
    println(prices["tea"])
    println(prices["coffee"])
}
```

```text
[tea, samosa, tea]
[4, 7]
true
20
null
```

A **list** keeps order and allows repeats. A **set** holds each value once, so the second `4` disappeared. A **map** finds a **value** by its **key**; `"tea" to 20` is one such pair. Asking for a key that is not there gives `null`, so the type of `prices["tea"]` is `Int?`.

### Collections you can change

Those three cannot be edited. The versions that can be are called `MutableList`, `MutableSet` and `MutableMap`:

```kotlin
fun main() {
    val orders = mutableListOf("tea")
    orders.add("samosa")
    orders += "thali"
    orders.remove("tea")
    println(orders)

    val stock = mutableMapOf("tea" to 10)
    stock["tea"] = stock.getValue("tea") - 1
    stock["samosa"] = 6
    println(stock)
}
```

```text
[samosa, thali]
{tea=9, samosa=6}
```

`orders` is a `val`, and we still changed the list. `val` means the *name* always refers to the same list. It says nothing about what the list contains.

### Asking questions of a list

Most work with collections is one of four jobs: keep some elements, change each one, combine them into one answer, or group them.

```kotlin
data class Sale(val item: String, val price: Int, val table: Int)

fun main() {
    val sales = listOf(
        Sale("tea", 20, table = 4),
        Sale("thali", 120, table = 7),
        Sale("samosa", 25, table = 4),
    )
    println(sales.filter { it.price < 50 }.map { it.item })
    println(sales.sumOf { it.price })
    println(sales.groupBy { it.table }.mapValues { (_, list) -> list.sumOf { it.price } })
    println(sales.maxByOrNull { it.price }?.item)
}
```

```text
[tea, samosa]
165
{4=45, 7=120}
thali
```

Read the third line in steps. `groupBy` makes a map from table number to the sales at that table: `{4=[tea, samosa], 7=[thali]}`. `mapValues` keeps each key and replaces the list with its total, 20 + 25 = 45. In `(_, list)`, the underscore says "I do not need the key".

`maxByOrNull` may return null, because an empty list has no largest element. Function names ending in `OrNull` are the versions that do not crash on such input.

### What a chain does behind the scenes

`filter` finishes completely and produces a new list before `map` starts. For three sales that costs nothing worth noticing. For 5,000 rows, on every frame while the user scrolls, it creates large temporary lists that have to be cleaned up again. The cleaner is the **garbage collector** (GC), and its work takes time from drawing. The screen shows a new frame 60 to 120 times a second, so there are only 8 to 16 milliseconds for each.

Code that runs that often is called a **hot path**. Nearly every warning about cost in this chapter applies to hot paths only. Everywhere else, write the version that is easiest to read.

### What to carry forward

Choose the collection by the job, prefer the kind that cannot be changed, and use the `OrNull` functions when "nothing" is a normal answer. The first topic asks what "cannot be changed" really promises, which is less than most people think.

---

## Collections: read-only vs immutable

You hand a list to another part of the app. It cannot add to it, because the type is `List`. Watch what happens anyway:

```kotlin
class Kitchen {
    private val queue = mutableListOf("tea")
    val visible: List<String> = queue

    fun accept(order: String) { queue += order }
}

fun main() {
    val kitchen = Kitchen()
    val seen = kitchen.visible
    val copy = kitchen.visible.toList()
    kitchen.accept("samosa")
    println(seen)
    println(copy)
}
```

```text
[tea, samosa]
[tea]
```

`seen` grew although nobody changed it through `seen`. `visible` and `queue` are two names for one list, and only one of the names allows editing. A `List` is **read-only**: *you* cannot change it through this name. It is not **immutable**, which would mean that nobody can. `toList()` made a separate list, a **snapshot**.

### 1 · In one line
**A `List` lets you read and not write, but whoever holds the same object as a `MutableList` can
still change it under you.**

### 2 · The problem it solves
Java has exactly one `java.util.List`, and it has `add()`. Every Java API that wanted to hand out
"look, don't touch" data had three bad options: copy defensively on every call (`new ArrayList<>(x)`
per getter — the classic Android `getItems()` allocation), wrap in
`Collections.unmodifiableList()` (a runtime `UnsupportedOperationException` instead of a compile
error), or document "please don't mutate this" and hope. (To **mutate** is to change in place.)
Kotlin moved the distinction into the type
system: `List` and `MutableList` are two interfaces over the same runtime objects, so the compiler
rejects `readOnlyList.add(x)` at build time, with **zero** wrapper allocation and full Java interop.

### 3 · Example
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

// ✅ LRU = "least recently used": a cache that drops the entry nobody has asked for longest.
//    `accessOrder = true` moves an entry to the end whenever it is read. Note the 3-arg
//    Java constructor:
//    LinkedHashMap(accessOrder = true) does NOT compile — Kotlin cannot use
//    named arguments for a Java constructor, and the constructor has no defaults.
class ThumbnailLru(maxEntries: Int) : LinkedHashMap<String, Bitmap>(16, 0.75f, true) {
    private val max = maxEntries
    override fun removeEldestEntry(eldest: MutableMap.MutableEntry<String, Bitmap>) = size > max
}

// ❌ Storing entries beyond the loop — hazardous on ArrayMap (an Android map from Part 3),
//    misleading on HashMap.
val stale: List<Map.Entry<String, Int>> = counters.entries.toList()

// ✅ Copy the data out of the entry while you are still inside the iteration.
val snapshotPairs: List<Pair<String, Int>> = counters.map { (k, v) -> k to v }
```

### 4 · Why it was designed this way
The constraint was **Java interop with no runtime cost**. Kotlin/JVM had to keep passing real
`java.util.ArrayList` instances to Retrofit, Room, Moshi, and every framework API. A genuinely
immutable collection hierarchy would have needed conversions at every boundary. The trade-off Kotlin
accepted: you get compile-time protection on *your* reference and covariance
(`List<out E>`, so `List<Dog>` is a `List<Animal>`), but you get **no** guarantee about the object.
Real immutability was pushed out to a separate library —
[`kotlinx.collections.immutable`](#kotlinxcollectionsimmutable--compose-stability).

### 5 · 🏗️ How it works internally
The names below are Java classes. Kotlin has almost no collection classes of its own; it gives
Java's a better interface.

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
  them "read-only" for exactly this reason. A `toList()` copy is independent of later changes to the
  original; only a persistent collection cannot be changed at all.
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
| `HashMap` | Average O(1) get/put | One `Node` (~24 B on Android) per entry + boxing for primitive keys |
| `LinkedHashMap` | Deterministic order; access-order enables LRU in ~5 lines | Two extra references per entry (~8 B on Android) |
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

You know what kind of list you are holding. The next topic is about working with it.

---

## Collection operators & their allocation cost

You have used `filter`, `map` and `groupBy`. The library has over a hundred such functions, and picking the right one is mostly a matter of knowing it exists:

```kotlin
fun main() {
    val prices = listOf(20, 120, 25, 60)
    val (cheap, dear) = prices.partition { it < 50 }
    println("$cheap $dear")
    println(prices.any { it > 100 })
    println(prices.sortedDescending().take(2))
    println(prices.fold(0) { sum, price -> sum + price })
    println(prices.chunked(3))
    println(listOf("tea", "samosa").zip(prices))
}
```

```text
[20, 25] [120, 60]
true
[120, 60]
225
[[20, 120, 25], [60]]
[(tea, 20), (samosa, 120)]
```

`fold` starts with 0 and feeds each price into the running result; `sumOf` is a special case of it. `partition` splits a list in two in one pass, and `any` stops at the first match. An operator that builds its whole result straight away is called **eager**. All of these are.

### 1 · In one line
**An operator on a list that returns a collection builds that collection in full, so a chain of
four operators builds four, one after another.**

### 2 · The problem it solves
Before the stdlib, transforming a list meant a hand-written loop with a mutable accumulator: verbose,
easy to get wrong (off-by-one, forgetting to reset state), and impossible to read at a glance. The
operators made intent explicit — `partition` says "split", not "two lists and an if". The
price is that the cost model became invisible: nothing in `.filter { }.map { }` hints that two
`ArrayList`s were born.

### 3 · Example
```kotlin
data class Contact(val id: Long, val displayName: String, val starred: Boolean)

// ❌ Four materialising stages. Fine on a settings screen, expensive per bind.
fun starredNamesEager(contacts: List<Contact>): List<String> = contacts
    .filter { it.starred }                    // 1: ArrayList<Contact>
    .map { it.displayName.trim() }            // 2: ArrayList<String>
    .distinctBy { it.lowercase() } // 3: HashSet<String> + ArrayList<String>
    .sortedBy { it.lowercase() }   // 4: String[] copy + Comparator

// 🟢 Lazy (asSequence() is explained in Part 3): no list for filter and map. distinctBy still keeps a set, and the sort a list.
fun starredNamesLazy(contacts: List<Contact>): List<String> = contacts.asSequence()
    .filter { it.starred }
    .map { it.displayName.trim() }
    .distinctBy { it.lowercase() }
    .sortedBy { it.lowercase() }   // still a Sequence, but it must collect and sort all
    .toList()                                 // this is what starts the work

// 🟢 Measured hot path only: one fused loop, one sort, one comparator hoisted out.
private val BY_LOWERCASE = compareBy<String> { it.lowercase() }

fun starredNamesFused(contacts: List<Contact>): List<String> {
    val seen = HashSet<String>(contacts.size)
    val out = ArrayList<String>(contacts.size)
    for (c in contacts) {
        if (!c.starred) continue
        val name = c.displayName.trim()
        if (seen.add(name.lowercase())) out += name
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

### 4 · Why it was designed this way
Kotlin chose **eager and predictable** over **lazy and fused**. When `filter` returns, you own a
concrete `List` that no longer depends on the source iterator — so mutating the source afterwards
cannot corrupt your result, and you can index into it. Java 8 `Stream` chose the opposite and pays
for it with a stream-pipeline object graph per call, which is why Android avoided it for years.
Kotlin's compromise: operators are `inline`, so the *lambda* costs nothing (no `Function1` object, no
megamorphic call), but the *result collection* is real. Laziness is opt-in via
[`asSequence()`](#sequences); asynchrony is `Flow`, covered in
[03 · Coroutines & Flow](03-coroutines-and-flow.md).

### 5 · 🏗️ How it works internally
"Allocates" means *besides* the elements themselves. "Passes" is how often the input is walked.
Operators that take a lambda are `inline`, so the lambda itself creates no object. Many have a
`...To(destination)` version, such as `mapTo(list)`, that fills a collection you supply.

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
| `windowed(n, step)` | outer list + one list per window | 1 | ❌ | By default only full windows: `windowed(3)` on 1,000 elements makes 998 lists of 3 |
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
times. `asSequence()` removes the lists for `filter` and `map`. `distinctBy` still needs its set, and
the sort still has to collect everything.

### 6 · ⚠️ Caveats & gotchas
- `reduce`, `first`, `last`, `single`, `max`/`min` (non-`OrNull`) all throw on empty input. Empty
  lists arrive on first launch, after a filter, and in the "user has no data" state.
- `associateBy` on non-unique keys **silently drops** rows. If duplicates are a bug, use `groupBy`
  and assert every value has size 1.
- `sortedBy { it.someExpensiveCall() }` re-evaluates the selector on **every comparison** —
  O(n log n) invocations. Pre-compute the key (`map { it to key(it) }`) or use a cached field.
- `sortedBy` returns a new list; `sortBy` sorts a `MutableList` in place. Calling `sortedBy` and
  discarding the result does nothing useful. Kotlin 2.5 warns about it ("unused return value of
  'sortedBy'"); older versions say nothing.
- `flatMap { it.children }` produces as many elements as all the inner lists together: 100 parents
  with 100 children each give a list of 10,000.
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

`distinct`, `groupBy` and `associateBy` all decide whether two values are the same. That decision has rules of its own.

---

## Equality & hashing

A set refuses duplicates and a map finds a value by its key. Both depend on one question: when are two objects the same?

```kotlin
class Table(val number: Int)
data class Seat(val table: Int, val chair: Int)

fun main() {
    println(Seat(4, 1) == Seat(4, 1))
    println(Seat(4, 1) === Seat(4, 1))
    println(Table(4) == Table(4))

    val guests = mapOf(Seat(4, 1) to "Asha")
    println(guests[Seat(4, 1)])
}
```

```text
true
false
false
Asha
```

`==` asks "equal?" by calling the object's `equals` function. `===` asks "the very same object?". `Table` is an ordinary class, whose inherited `equals` is just `===`.

The map did not compare your key with every key it holds. It first asked for the key's **hash code**, a number worked out from the contents, and used that number to choose one small group, a **bucket**, to search. So two equal objects must have the same hash code. Otherwise the map looks in the wrong bucket and reports that the key is not there.

### 1 · In one line
**`==` compares contents through `equals()`, `===` asks for the same object, and `hashCode()` is a
number for finding things quickly in memory, never something to store.**

### 2 · The problem it solves
Java's `==` on objects compares references, so `"a" == "a"` being sometimes true (interned literals)
and sometimes false (runtime-built strings) has burned every Java developer once. Kotlin renamed the
operators: `==` is structural (and null-safe), `===` is referential. That single change removes the
most common Java equality bug — but it also means `==` now runs *your* `equals`, so a wrong `equals`
silently breaks everything that relies on it: `HashMap`, `distinct`, and Compose's comparison of
stable parameters.

### 3 · Example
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
val fileName = "thumb_${user.hashCode()}.png"     // may differ after the next launch
// ✅ Persist a stable domain identifier or a real content hash.
val fileName = "thumb_${user.id}.png"
val contentKey = MessageDigest.getInstance("SHA-256").digest(bytes).toHexString()
```

### 4 · Why it was designed this way
Structural equality is what application code almost always wants, so Kotlin made it the short
operator and pushed identity to the rarer `===`. `a == b` compiles to
`a?.equals(b) ?: (b === null)` — the null handling is generated, which is why you never write
`a != null && a.equals(b)` in Kotlin. `data class` then generates `equals`/`hashCode` from the
**primary constructor properties only**, because that is the only set the compiler can see is part of
the value. Both decisions are good defaults with one sharp edge each: overriding `equals` without
`hashCode`, and arrays as constructor properties.

### 5 · 🏗️ How it works internally
- `a == b` → `a?.equals(b) ?: (b === null)`. When both operands are statically primitive
  (`Int`, `Double`…), it compiles to a primitive comparison with **no** boxing and no `equals` call.
- `a === b` compares references; on primitives it is the same as `==`. Comparing boxed values with
  `===` is the −128..127 `Integer`-cache trap: `val a: Int? = 127; val b: Int? = 127; a === b` is
  `true`, while at `128` it is `false`. Kotlin 2.5 warns that such a comparison is prohibited.
- **The contract** (`java.lang.Object`): `equals` must be reflexive, symmetric, transitive, and
  consistent; `x.equals(null)` is false; and **equal objects must have equal hash codes**. The reverse
  is not required — unequal objects may collide. Violating it does not throw; it makes `HashMap.get`
  return `null` for a key that is demonstrably in the map.
- **`hashCode` in a hash map.** `HashMap` spreads the hash (`h xor (h ushr 16)`) and masks it to a
  bucket index. Two equal objects with different hashes land in different buckets, so lookup fails.
  Two unequal objects with the same hash just share a bucket and are separated by `equals`.
- **The data-class-with-array trap.** `data class` generates `equals` by calling `equals` on each
  property. `Array`/`ByteArray` inherit `Object.equals` — **identity**. So two `data class` instances
  built from byte arrays with identical contents are unequal. The generated `hashCode` does use the
  contents, so the lookup goes to the right bucket and then fails the `equals` test. Every cache
  keyed on them misses 100 % of the time while looking completely correct.
- **Floating point has two different equalities**, and Kotlin documents which one applies. When both
  operands are **declared** as `Float`/`Double`, or their nullable forms, the rules of the IEEE 754
  standard for binary fractions apply: `NaN` ("not a number", the result of 0.0 / 0.0) is not equal to
  itself, and `-0.0 == 0.0`. When the declared type is something else — `Any`, a generic `T`, or an
  element compared inside a collection — `equals`/`compareTo` are used instead, which
  define `NaN` as **equal to itself** and `-0.0` as **less than** `0.0`. Hence
  `listOf(Double.NaN).contains(Double.NaN)` is `true` while `Double.NaN == Double.NaN` is `false`.
- **`hashCode` stability.** `String.hashCode()` is *specified* (`s[0]*31^(n-1) + …`) and therefore
  stable across processes and devices — but it is a 32-bit value for which collisions are easy to
  construct. `Int` and a few others are specified as well. In general there is no such promise: `Object.hashCode()` is identity-based (ART generates and
  caches a per-object value, different every process), `Enum.hashCode()` is identity-based, and any
  generated `hashCode` that mixes in one of those inherits the instability. Persisting a hash code as
  a database primary key, a cache filename, or a sync token produces data that silently stops matching
  after a process restart or an OS upgrade.

### 6 · ⚠️ Caveats & gotchas
- `data class` uses **only the primary-constructor properties**. A property declared in the body is
  excluded from `equals`/`hashCode`/`toString`/`copy` — which is sometimes exactly what you want and
  always worth a comment.
- A `data class` that inherits from an open class with its own `equals` does **not** call it. Equality
  is generated from the constructor properties. The exception is an inherited `equals` marked `final`:
  then nothing is generated and the inherited one is used.
- Overriding `equals` without `hashCode` compiles fine and breaks every hash-based structure. Let the
  IDE generate both, or make the class a `data class`.
- `Set<Double>` and `Map<Double, T>` are usable but subtle because of the `equals` semantics above.
  Never use floating-point values as map keys derived from arithmetic.
- Compose compares stable parameters with `equals`, and most `DiffUtil` callbacks (the code that
  tells a list which rows changed) are written to call it. A wrong `equals` therefore shows up as
  "the UI rebinds everything" or "the UI never updates" — rarely as an equality bug.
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
- Test two separately built keys with the same contents: they must be equal and have equal hash
  codes. That catches the array trap at once. Checking only the general contract (reflexive,
  symmetric, transitive) does not, because comparing by identity satisfies it.
- Round-trip test: `map[key] = v; assertEquals(v, map[copyOfKey])`. This is the single test that would
  have caught every bug in this section.
- Debug a "cache never hits" report by logging `hashCode()` and `==` for two supposedly-equal keys.
  Same hash code and `==` false points to an array inside a data class. Different hash codes point
  to a key that was changed after it was stored, or to a class without its own `hashCode`.
- For hash *stability*, log the value, kill the process (`adb shell am force-stop`), relaunch, and log
  again. Identity-based hash codes will differ.
- Compose: enable compiler metrics or Layout Inspector recomposition counts — "everything recomposes"
  usually means an unstable or incorrect `equals`.

### 11 · 📚 References
- [Kotlin — Equality (`==`, `===`, floating-point rules)](https://kotlinlang.org/docs/equality.html)
- [Android reference — `java.lang.Object` (`equals`/`hashCode` contract)](https://developer.android.com/reference/java/lang/Object)
- [Android reference — `java.util.HashMap`](https://developer.android.com/reference/java/util/HashMap)
- [Kotlin — Numbers (floating-point comparison)](https://kotlinlang.org/docs/numbers.html)

The most common key of all is a piece of text, which brings its own idea of what "the same" means.

---

## Strings & text

Text is a sequence of characters, and most jobs need one call:

```kotlin
fun main() {
    val line = "  tea, samosa ,thali "
    val items = line.split(",").map { it.trim() }
    println(items)
    println(items.joinToString(" + "))
    println("samosa".replaceFirstChar { it.uppercase() })
    println("Table 7".substringAfter("Table ").toInt() + 1)
    println("tea".padEnd(8, '.') + "20")
    println("👍".length)
}
```

```text
[tea, samosa, thali]
tea + samosa + thali
Samosa
8
tea.....20
2
```

A `String` can never be changed. Each of these calls returns a new one. The last line is the surprise: one thumb, length 2. Text is stored in units of 16 bits, and there are more characters in the world than 16 bits can number, so an emoji takes two units or more. Cutting text at a fixed length can therefore cut an emoji in half.

### 1 · In one line
**A `String` never changes, and its `length` counts 16-bit units, which is not always the number of
characters the user sees.**

### 2 · The problem it solves
Text on a phone must be simultaneously: cheap to concatenate in a loop, safe to share across threads,
comparable and hashable for use as a map key, styleable (bold spans, click spans, emoji), and correct
in Turkish, Thai, and Arabic. No single representation does all of that, so the JVM/Android stack
splits the job: `String` for immutable values, `StringBuilder` for mutation, `CharSequence` for the
common read interface (so a `TextView` accepts a `SpannableString` and a `String` alike), `Regex` for
matching, and `Locale` for anything culture-sensitive.

### 3 · Example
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

// 🔴 The Turkish-i bug, in Java code on a phone set to Turkish:
//    "TITLE".toLowerCase().equals("title")        → false, because it became "tıtle"
// ✅ Kotlin's lowercase() gives the same result on every phone.
if (header.lowercase() == "content-type") { /* … */ }
if (header.equals("content-type", ignoreCase = true)) { /* … */ }   // no new String either
// ✅ User-facing text uses the user's language, which you have to ask for.
val shouted = message.uppercase(Locale.getDefault())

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

### 4 · Why it was designed this way
`String` immutability is what makes it safe to intern, cache the hash code, share across threads
without synchronisation, and use as a `HashMap` key. The consequence is that `a + b` must allocate,
which is why `StringBuilder` exists and why the compiler rewrites concatenation. UTF-16 is a 1990s
decision that predates code points above U+FFFF; every "why is `"👍".length == 2`" bug traces back to
it. Android APIs take `CharSequence` rather than `String` specifically so styled and editable text can
flow through the same call without a conversion.

### 5 · 🏗️ How it works internally
- **Interning.** String *literals* are interned: the constant pool guarantees one instance per
  distinct literal per class loader, so `"ok" === "ok"` is `true`. Runtime-built strings are not:
  `StringBuilder().append("o").append("k").toString() === "ok"` is `false`. `String.intern()` exists
  but is a global table — using it to "save memory" on user data is a classic way to create
  unbounded retention.
- **Concatenation lowering.** Kotlin's `"$a-$b"` does not call `+` repeatedly. On JVM target 9+ the
  compiler emits an `invokedynamic` to `java.lang.invoke.StringConcatFactory`, which lets the runtime
  build an optimal concatenation (often a single right-sized array). On JVM target 1.8 it lowers to a
  `StringBuilder` chain. Either way, **one concatenation is efficient; concatenating inside a loop is
  not** — each iteration produces a fresh `String` and the total is O(n²). Android has no
  `StringConcatFactory`, so D8 and R8 turn the `invokedynamic` form back into a `StringBuilder`.
- **`StringBuilder`/`buildString`.** A growable `char[]`/`byte[]` (default capacity 16, growing
  ~2×+2) with `toString()` doing the single final copy. `buildString { }` is an inline wrapper that
  creates the builder, runs your block, and calls `toString()`. `buildString(capacity)` avoids the
  growth copies when you can estimate the size.
- **`trimIndent()` / `trimMargin()`** on a plain literal are worked out by the compiler, so they cost
  nothing at run time. On text with `$` templates in it, or any other computed text, they run each time: split into lines, compute the
  minimal common indent (or find the margin prefix), drop it, rejoin. That is a full scan plus a list
  of lines plus a new string **on every call**. Hoist multi-line templates into a `val` or a top-level
  constant rather than re-trimming inside a loop.
- **`Regex` compiles a `java.util.regex.Pattern`.** (On Android that class is a front for the native
  ICU library, so rare details of the syntax differ from a desktop JVM.) Compilation parses the pattern —
  orders of magnitude more expensive than matching a short input. There is **no** compilation cache
  in the JDK or in Kotlin, so `Regex("…")` inside a function recompiles every call. Both
  engines **backtrack**, so nested quantifiers over a long non-matching input
  (`(a+)+b` classic) explode exponentially — a real DoS vector when the pattern or the input comes
  from the network. Prefer possessive quantifiers, anchoring, and length limits on untrusted input.
- **`split` differs from Java's.** `String.split(vararg delimiters: String)` in Kotlin is a **literal**
  split — no regex compilation. `split(regex: Regex)` is the regex form. Java's
  `String.split(String)` is always regex, which is why the Java version is slower and surprises people
  with `"a.b".split(".")`. Both create one `String` per part, plus a list in Kotlin or an array in Java.
- **`CharSequence`** is the read-only interface (`length`, `get`, `subSequence`) implemented by
  `String`, `StringBuilder`, `SpannableString`, `SpannableStringBuilder`, and `Editable`. Android APIs
  accept `CharSequence` so a `TextView` can render spans; `TextView.getText()` returning
  `CharSequence` is why `textView.text.toString()` is everywhere.
- **Code units vs code points vs graphemes.** `String.length` counts UTF-16 **code units**. A
  character outside the BMP (most emoji, many CJK extensions) is a surrogate **pair** — two code
  units, one code point. A user-perceived character (**grapheme cluster**) can be many code points:
  a family emoji is several emoji joined by ZWJs; `é` may be `e` + combining acute. Iterate code
  points with `codePointAt`/`offsetByCodePoints`; iterate graphemes with
  `BreakIterator.getCharacterInstance()`. A naïve `substring(0, 10)` can split a surrogate pair and
  leave half an emoji at the end. On screen that half shows as an empty box or as U+FFFD, the
  *replacement character*, a question mark in a black diamond. Written to a file or sent to a
  server as UTF-8, it becomes a plain `?`, and the original can no longer be recovered.
- **Locale-sensitive case mapping.** A **locale** is a language and region, such as `hi-IN`. Turkish
  has two letters i: the capital of `i` is `İ`, and the small form of `I` is `ı`, without a dot. In
  Java, `"TITLE".toLowerCase()` follows the phone's language, so on a Turkish phone it gives
  `"tıtle"`, and comparing it with `"title"` fails. This *Turkish-i bug* broke real HTTP clients,
  SQL keyword checks and file-extension comparisons. Kotlin's own `lowercase()` and `uppercase()`
  use the same rules on every phone and do not have the bug. (The older Kotlin `toLowerCase()`,
  now deprecated, did.) For text shown to the user, pass the locale: `uppercase(Locale.getDefault())`.

### 6 · ⚠️ Caveats & gotchas
- `String.format("%.2f", value)` uses the **default locale**: on a German device it produces `1,50`.
  For machine-readable output use `String.format(Locale.ROOT, …)`; for the UI, prefer
  `NumberFormat`/`DecimalFormat` or `android.icu` formatters.
- `trimIndent()` on a string with `$` templates runs each time. Hoist it out of loops.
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
- **"`lowercase()` follows the phone's language."** Kotlin's does not; Java's `toLowerCase()` does.
  `String.format` and `"%.2f".format(x)` do too, in both languages.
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
| Comparing protocol/DB keywords | `lowercase()` / `equals(other, ignoreCase = true)` | Java's `toLowerCase()` without a locale |
| Displaying text to the user | Default locale, `NumberFormat`, `DateTimeFormatter` with a locale | `Locale.ROOT` (renders "wrong" for the user) |
| Validating user input against a pattern | A hoisted `private val … = Regex(…)` | `Regex(…)` inside the function |
| Matching a fixed delimiter | `split(",")` / `startsWith` / `contains` | `split(Regex(","))` |
| Truncating for a preview | `BreakIterator.getCharacterInstance()` | `take(n)` / `substring(0, n)` |
| Untrusted input against a complex pattern | Anchor, bound the length, avoid nested quantifiers | Backtracking-prone patterns on unbounded input |
| Passing styled text through your own APIs | `CharSequence` parameters | `String` parameters (spans die at the boundary) |

### 10 · 🔍 How to observe it
- **Set the device/emulator to Turkish** (`adb shell setprop persist.sys.locale tr-TR` on a debuggable
  build, or Settings → Languages) and run the test suite. Case-mapping bugs in Java code and
  libraries surface at once. Do the same with German to catch decimal-separator bugs.
- Add a Unicode fixture to your test data — an emoji ZWJ sequence, a combining accent, and an RTL
  string — and assert your truncation and length logic.
- **CPU Profiler** on a typing screen: `Pattern.compile` frames mean an un-hoisted `Regex`;
  `StringBuilder.<init>` storms mean per-keystroke string building.
- Regex safety: run the pattern against a long non-matching input in a unit test with a timeout. If
  it hangs, you have catastrophic backtracking.
- Lint's `DefaultLocale` check flags `String.format` and Java's `toLowerCase()` without an explicit
  locale — turn it into an error rather than a warning.

### 11 · 📚 References
- [Kotlin — Strings](https://kotlinlang.org/docs/strings.html)
- [Android reference — `java.lang.CharSequence`](https://developer.android.com/reference/java/lang/CharSequence)
- [Android reference — `java.lang.StringBuilder`](https://developer.android.com/reference/java/lang/StringBuilder)
- [Android reference — `java.util.regex.Pattern`](https://developer.android.com/reference/java/util/regex/Pattern)
- [Android reference — `java.text.BreakIterator`](https://developer.android.com/reference/java/text/BreakIterator)
- [Android reference — `java.util.Locale`](https://developer.android.com/reference/java/util/Locale)
- [Android — Localize your app](https://developer.android.com/guide/topics/resources/localization)
- [Kotlin API — `kotlin.text.Regex`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.text/-regex/)

Text that users type often has to become a number. That is where the next set of surprises starts.

---

## Numbers

```kotlin
fun main() {
    println(7 / 2)
    println(7 / 2.0)
    println(1 / 2 * 100)
    println(100 * 1 / 2)
    println(Int.MAX_VALUE + 1)
    println(0.1 + 0.2)
}
```

```text
3
3.5
0
50
-2147483648
0.30000000000000004
```

None of these is a bug in Kotlin, and each has caused bugs in apps. Dividing two whole numbers drops the fraction, so `1 / 2` is 0 before the multiplication happens. An `Int` has 32 bits, so its largest value is 2,147,483,647, and one more wraps round to the smallest. This is called **overflow**. `0.1` cannot be written exactly in binary, just as 1/3 cannot be written exactly in decimal, so a tiny error creeps in. The rest of this section is about when each one matters and what to use instead.

### 1 · In one line
**An `Int` that grows too large silently wraps round, and a `Double` cannot hold most decimal
fractions exactly, so choose the type by what an error would cost.**

### 2 · The problem it solves
Kotlin removed Java's *implicit widening* conversions (`int` → `long` happens automatically in Java)
because they hide precision loss, and it removed Java's separate boxed types from the source language
so `Int` is `int` when it can be and `Integer` when it must be. What it deliberately did **not**
change is the arithmetic itself: two's-complement wrap-around and IEEE 754 binary floating point. That
compatibility choice means every classic JVM numeric bug is still reachable from idiomatic Kotlin.

### 3 · Example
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

// ✅ Option A — minor units, the smallest coin: paise or cents. Exact and cheap.
//    (A `value class` is a light wrapper around one value; chapter 01, Part 3.)
@JvmInline value class Money(val minorUnits: Long) {          // paise / cents
    operator fun plus(other: Money) = Money(Math.addExact(minorUnits, other.minorUnits))
    fun format(locale: Locale, currency: Currency): String =
        NumberFormat.getCurrencyInstance(locale).apply {
            val digits = currency.defaultFractionDigits        // 2 for INR, 0 for JPY
            this.currency = currency
            minimumFractionDigits = digits                     // not set by `currency`: a Japanese
            maximumFractionDigits = digits                     // locale would otherwise drop paise
        }.format(BigDecimal.valueOf(minorUnits, currency.defaultFractionDigits))
}

// ✅ Option B — BigDecimal for percentage/tax maths. NOTE the String constructor.
val price = BigDecimal("19.99")                 // ✅ exact
val wrong = BigDecimal(19.99)                   // 🔴 19.989999999999998436805981327779591083526611328125
val tax = price.multiply(BigDecimal("0.18")).setScale(2, RoundingMode.HALF_UP)

// ✅ Parsing untrusted input: null instead of an exception, then range-check.
val port = raw.toIntOrNull()?.takeIf { it in 1..65535 }
    ?: return Result.failure(IllegalArgumentException("Invalid port: $raw"))

// ⚠️ Negative modulus: % truncates toward zero, mod() does not.
val bucket = (hash % BUCKETS)              // 🔴 can be negative → IndexOutOfBounds
val bucketSafe = hash.mod(BUCKETS)         // ✅ always in 0 until BUCKETS

// ⚠️ Dividing a Double by zero does not throw. 0.0 / 0 is NaN ("not a number"), and
//    roundToInt() throws on it. 5.0 / 0 is Infinity, which becomes 2147483647.
val percent = if (total == 0) 0 else (100.0 * done / total).roundToInt()   // decide it yourself
```

### 4 · Why it was designed this way
Checked arithmetic on every operation would cost a branch per op and break Java interop, so the JVM —
and therefore Kotlin — wraps by default and offers `Math.addExact`-style checked variants for the rare
call sites that need them. `UInt` was added as a `value class` rather than a real primitive because
the JVM has no unsigned integer types: the representation is the same `Int`, and the *operations* are
swapped for unsigned intrinsics. That is why `UInt` is nearly free in a local variable and expensive
in a `List<UInt>`.

### 5 · 🏗️ How it works internally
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
  untrusted input). `toIntOrNull(radix)` handles hex. Text such as `"3000000000"`, too large for an
  `Int`, throws or gives null in the same way. Converting a `Long` is different: `3_000_000_000L.toInt()`
  silently drops the high bits and gives -1294967296. Use `Math.toIntExact(x)` if it must fit.
- **`kotlin.math` vs `java.lang.Math`.** `kotlin.math` is the multiplatform surface; on JVM its
  functions map to the same intrinsics `Math` uses, with Kotlin-idiomatic names and extension form
  (`x.pow(n)`, `hypot`, `sign`, `truncate`, `roundToInt`). Two behavioural differences worth knowing:
  `roundToInt()` **throws** `IllegalArgumentException` on `NaN` (whereas `Math.round(Double.NaN)` is
  `0` — silently wrong), and `Int.mod()`/`floorDiv()` give the *mathematical* modulus while `%` and
  `/` truncate toward zero: `-7 % 3 == -1` but `(-7).mod(3) == 2`. Index and bucket arithmetic on
  possibly-negative values wants `mod`, not `%`.

### 6 · ⚠️ Caveats & gotchas
- Integer division truncates: `1 / 2 == 0`. `(count / total) * 100` is `0` until `count` reaches `total` — convert to
  `Double`/`Float` **before** dividing, or multiply first.
- `Int` arithmetic promoted to `Long` too late does not help: `a * b` overflows *before* the
  assignment to a `Long`. Widen an operand first.
- `Float` has ~7 decimal digits of precision. Accumulating frame deltas or scroll offsets in `Float`
  visibly drifts on long sessions; `Double` for accumulation, `Float` only at the graphics boundary.
- `BigDecimal.equals` compares **scale too**: `BigDecimal("1.0") != BigDecimal("1.00")`. Use
  `compareTo(other) == 0`, and never put un-normalised `BigDecimal`s in a `Set`.
- Dividing `BigDecimal`s has two versions. `a.divide(b)` throws `ArithmeticException` when the result
  never ends, as in 1 ÷ 3. Kotlin's `a / b` rounds silently to `a`'s number of decimals, so
  `BigDecimal("1") / BigDecimal("3")` is 0. For money, always write the scale and the rounding:
  `a.divide(b, 2, RoundingMode.HALF_UP)`.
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

Many whole-number bugs are off by one at the end of a loop. Ranges make the ends visible.

---

## Ranges & progressions

```kotlin
fun main() {
    val items = listOf("tea", "samosa", "thali")
    for (i in 0..<items.size) println("$i ${items[i]}")
    println((1..10 step 3).toList())
    println((3 downTo 1).toList())
    println(45 in 1..100)
    println((5..1).toList())
}
```

```text
0 tea
1 samosa
2 thali
[1, 4, 7, 10]
[3, 2, 1]
true
[]
```

`..` includes both ends, and `..<` leaves out the last. Since positions start at 0, the positions of a list of size 3 are `0..<3`. Writing `0..3` would ask for a fourth element that is not there. A range that starts above its end is empty; it does not count down.

### 1 · In one line
**A range stores its two ends and a step, not all the values between them, and looping over one is
as fast as counting by hand.**

### 2 · The problem it solves
`for (int i = 0; i < n; i++)` is four places to make an off-by-one error and gives no reusable value.
Ranges make the *interval* a first-class thing you can name, pass, and test membership against
(`percent in 0..100`), while the compiler still emits the same counted loop. The addition of `..<`
(stable since Kotlin 1.9) closed the last readability gap: `0..<size` is visibly half-open, whereas
`0 until size` reads as an infix function and `0..size - 1` invites the classic bug.

### 3 · Example
```kotlin
// ❌ The classic off-by-one. It crashes even for an empty list, which has no items[0].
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

// ✅ A range in a variable costs one small object. The loop itself is still a counting loop.
val r = 0..<n
for (i in r) hot(i)
// ✅ In the header there is not even that.
for (i in 0..<n) hot(i)
```

### 4 · Why it was designed this way
The design has to satisfy two conflicting goals: ranges must be **objects** (so `in`, `contains`,
`reversed`, and generic `ClosedRange<T>` work) and iteration must be **free** (so `for (i in 0..<n)`
is not slower than the Java loop it replaces). Kotlin resolves this in the compiler: a range used
directly in a `for` header is turned into a counting loop and never created; a range stored in a
variable or passed around is a real `IntRange` object. Progressions store a **normalised** `last` so
that iteration is a simple compare-and-add with no modulo per step.

### 5 · 🏗️ How it works internally
- `IntRange : IntProgression : Iterable<Int>` holds three `Int`s: `first`, `last`, `step`. `LongRange`
  and `CharRange` mirror it. `ClosedFloatingPointRange<Double>` exists for `in` tests but is **not**
  iterable — there is no "next double".
- **Last-element normalisation.** For `first..end step s`, the stored `last` is the largest reachable
  value ≤ `end` (or ≥ for a descending progression), computed once at construction as
  `end - (end - first) mod s` (using a non-negative modulo). So `(1..10 step 3).last == 10` and
  `(1..11 step 3).last == 10`. The loop then checks once whether the range is empty, and otherwise
  does: use `i`; stop if `i == last`; add `step`; repeat. It also means `(1..11 step 3).reversed()` starts at **10**, not 11.
- **Loop lowering.** `for (i in 0..<n)`, `for (i in a downTo b)`, `for (i in list.indices)`, and
  `for ((i, v) in array.withIndex())` are all recognised patterns: the compiler emits an index loop
  with no `IntRange`, no iterator, and no boxing. (`withIndex()` on a *list* still uses the list's
  iterator, but creates no object per element.) If the range comes from a variable or parameter
  whose type is `IntRange`, the object exists, but the compiler still reads its ends and counts:
  no iterator and no boxing. (Checked in the bytecode of Kotlin 2.5.0.) When the range is treated as
  a general `Iterable<Int>`, as in `(0..<n).sumOf { }`, an iterator object appears. Boxing starts when
  the numbers go somewhere that holds only objects, such as the list that `(0..<n).map { }` builds.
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
- `IntRange` implements `Iterable<Int>`, so every collection operator applies. Those that return a
  collection **box** its elements: `(0..<n).map { }` produces `List<Integer>`. Use `IntArray(n) { }`
  for numeric output.

### 6 · ⚠️ Caveats & gotchas
- `a..b` with `a > b` is **empty**, not reversed. `for (i in 10..1)` runs zero times — use `downTo`.
- `step` on a `downTo` progression takes a **positive** value; passing a negative one throws at
  runtime, not compile time.
- `(0..<n)` requires `rangeUntil` support; on very old Kotlin versions only `until` exists. With the
  2.x baseline both are available and `..<` is preferred.
- A `Long` can be tested against an `IntRange`, and the answer is right: `5_000_000_000L in 1..10` is
  `false`. Do not convert it with `toInt()` first, which drops the high bits and can turn a value
  that is far too large into one that passes.
- `CharRange` (`'a'..'z'`) is Latin-only thinking: it does not match `é`, Cyrillic, or full-width
  forms. For real validation use `Character.isLetter`/`isDigit` or a regex with Unicode classes.
- `(1..1_000_000).toList()` allocates a million boxed `Integer`s. Ranges are cheap; *materialising*
  them is not.

### 7 · 🧠 Misconceptions
- **"A range holds all its values."** It holds three integers. `(0..Int.MAX_VALUE)` is one small object.
- **"`0..size` is the indices."** It is one too many. `0..<size` / `indices` are the indices.
- **"`10..1` counts down."** It is empty. `downTo` counts down.
- **"`(1..11 step 3).last` is 11."** It is 10 — the last *reachable* element.
- **"`for (i in range)` is slower than a counting loop."** It *is* a counting loop. At most one
  `IntRange` object exists, when the range was made somewhere else.
- **"Ranges are only for loops."** `in` for validation is arguably their better use: `code in 500..599`
  is self-documenting and free.

### 8 · ✅❌ Pros & cons
| Aspect | ✅ Benefit | ❌ Cost |
|---|---|---|
| Range in a `for` header | Zero allocation; the same code as a Java counted loop | None; a range from a variable adds one object in total |
| Range as a value | Nameable, passable, testable interval; `in` reads like the spec | One small object; operators that build a list box its elements |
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
| Hot inner loop | `for (i in 0..<n)` | `(0..<n).forEach { }`, which goes through an iterator |

### 10 · 🔍 How to observe it
- **Show Kotlin Bytecode → Decompile** on a function with a `for (i in 0..<n)` header: the Java shows
  `for (int i = 0; i < n; ++i)` and no `IntRange` anywhere. Move the range to a `val` and look again:
  an `IntRange` appears, followed by the same counting loop. Then try `(0..<n).forEach { }`, where
  an iterator appears.
- Unit-test the boundaries: empty list, single element, `size`, `size - 1`. Off-by-one bugs only fail
  at the edges.
- Allocation profiler on a numeric hot loop: `java.lang.Integer` allocations mean a `map` over a range or
  another list of boxed numbers.
- Assert the normalisation once in a test (`assertEquals(10, (1..11 step 3).last)`) if your code
  depends on `last` or `reversed()`.

### 11 · 📚 References
- [Kotlin — Ranges and progressions](https://kotlinlang.org/docs/ranges.html)
- [Kotlin — Collection operations (`indices`, `withIndex`)](https://kotlinlang.org/docs/collection-operations.html)
- [Kotlin — Coding conventions](https://kotlinlang.org/docs/coding-conventions.html)

The last topic of Part 1 gathers the small functions that hold everyday code together.

---

## Misc high-value APIs

This topic collects small functions that you will meet in almost every file.

```kotlin
class Order(val items: List<String>) {
    var paid = false

    fun serve(table: Int) {
        require(table in 1..20) { "no table $table" }
        check(paid) { "order is not paid" }
        println("serving $items at $table")
    }
}

fun main() {
    val vegetarian = true
    val order = Order(buildList {
        add("tea")
        if (!vegetarian) add("omelette")
        repeat(2) { add("samosa") }
    })
    try {
        order.serve(4)
    } catch (e: IllegalStateException) {
        println("refused: ${e.message}")
    }
    order.paid = true
    order.serve(4)
}
```

```text
refused: order is not paid
serving [tea, samosa, samosa] at 4
```

`require` checks what the caller passed in, and throws `IllegalArgumentException`. `check` checks the object's own condition, and throws `IllegalStateException`. The two names tell whoever reads the crash report whose mistake it was. `buildList` gives you a list you can edit inside the braces and a read-only one afterwards.

### 1 · In one line
**Small helpers for checking input, building collections, sorting, naming types and making ids. Most
are simple; `assert`, `typealias` and `Random` each promise less than their names suggest.**

### 2 · The problem it solves
Every codebase re-implements the same handful of things: building a collection then freezing it,
validating arguments, naming an ugly generic type, comparing objects by several keys, generating an
ID, doing something N times. The stdlib provides all of them; the value of knowing them is not
brevity, it is avoiding the subtly wrong hand-rolled version — the `require` that should have been a
`check`, the `Comparator` that allocates in a hot loop, the `Random` used for a security token.

### 3 · Example
```kotlin
// 🔴 typealias gives a NAME, not a TYPE. This compiles and ships the bug.
typealias UserId = String
typealias OrderId = String
fun cancel(order: OrderId) { /* … */ }
val user: UserId = "u_42"
cancel(user)                       // 🔴 compiles happily — same type

// ✅ value class: same runtime representation, real compile-time safety.
@JvmInline value class OrderIdVc(val value: String)

// 🔴 assert on Android: checked in debug builds, ignored in release, where users are.
//    The expensive call may still run there, for nothing.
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

### 4 · Why it was designed this way
Kotlin's design principle here is *pragmatism through inlining*: almost all of these are `inline`
functions, so `takeIf`, `repeat`, `require`, and `buildList` compile to the same bytecode you would
have written by hand — no lambda object, no call overhead. That is what makes it reasonable to prefer
the expressive form. The contract functions (`require`/`check`/`error`) additionally carry
`contract { returns() implies ... }` so the compiler propagates smart-casts and unreachability out of
them, which is why `require(x != null)` narrows `x` for the rest of the function.

### 5 · 🏗️ How it works internally
- **`typealias`** is a **compile-time alias only**. It creates no class, no wrapper, and no type
  safety: `typealias UserId = String` means a `UserId` and any other `String` are the same type to the
  compiler, and you can pass one where the other is expected. It erases to the underlying type in
  signatures. For actual safety use a `@JvmInline value class` — see
  [01 · Kotlin Language Deep Dive](01-kotlin-language-deep-dive.md).
- **`buildList`/`buildMap`/`buildSet`/`buildString`** allocate the mutable builder, run your block,
  and return it **read-only** (the returned `List` is the builder, marked as no longer writable — a
  further `(it as MutableList).add` throws `UnsupportedOperationException`; `buildString` returns an
  ordinary `String`). No defensive copy is
  made, so this is cheaper than `mutableListOf(...).toList()`. It is *structurally frozen*, not deeply
  immutable — the elements are still whatever they were.
- **`require`/`requireNotNull`** throw `IllegalArgumentException` (caller's fault); **`check`/
  `checkNotNull`** throw `IllegalStateException` (this object's fault); **`error(msg)`** throws
  `IllegalStateException` and is typed `Nothing`, so it works as an expression in `else ->` branches.
  The first four take the message as a **lambda** so it is only built when the check fails.
- **`assert`** is the trap. On a desktop JVM it does nothing unless the program is started with
  `-ea`. On Android the build decides: the Android Gradle Plugin tells D8 to switch assertions on in
  **debuggable** builds, and in release they are off. (Checked in AGP 8.13. On much older versions
  they were off everywhere.) So the check runs on your desk and not for your users. Also,
  `assert(expr)` takes `expr` as an **ordinary Boolean argument**, so in release **the condition may
  still be evaluated** and its result ignored. Only the *message* is a lambda. Use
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
- **`UUID.randomUUID()`** is a **version-4** UUID drawn from `SecureRandom`, so it is
  materially more expensive than an incrementing counter. Common Kotlin code can use
  `kotlin.uuid.Uuid`, stable since Kotlin 2.4; with 2.5.0, `Uuid.random()`, `generateV4()` and
  `generateV7()` compile without an opt-in too. `randomUUID()` also allocates a `UUID` plus, on
  `toString()`, a 36-char `String`. Fine per request; wrong inside a per-item loop or a
  `RecyclerView` binder.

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
- `x.takeIf { }` on a nullable `x` runs the condition even when `x` is null. Write `x?.takeIf { }` to
  skip it.
- `TODO()` in a `when` branch or an overridden method type-checks perfectly and only fails when a user
  hits that path.
- `UUID.fromString` is lenient in surprising ways on some platforms; validate untrusted input rather
  than assuming a round-trip.

### 7 · 🧠 Misconceptions
- **"`assert` protects my users."** It is active in debug builds with current tools and off in
  release, so it protects only the developer.
- **"`typealias` creates a distinct type."** It creates a name. Use `value class` for safety.
- **"`buildList` returns an immutable list."** Read-only and structurally frozen; elements remain
  mutable.
- **"`require` and `check` are interchangeable."** They document *whose* fault it is and throw
  different exception types — worth keeping straight in crash triage.
- **"`lazy` is free."** It allocates a `Lazy` per property per instance and, by default, synchronises
  the first read.
- **"`Random` is random enough for tokens."** It is not a CSPRNG.
- **"`UUID.randomUUID()` is cheap."** It is `SecureRandom`-backed and creates several objects.

### 8 · ✅❌ Pros & cons
| API | ✅ Use it for | ❌ Watch out for |
|---|---|---|
| `typealias` | Shortening `Map<String, List<Pair<Int, Foo>>>`, naming function types | Zero type safety; invisible to Java |
| `buildList`/`buildMap`/`buildString` | Conditional construction with no defensive copy | Read-only ≠ immutable; cast-and-mutate throws |
| `require`/`check`/`error` | Fail fast with intent-revealing exception types; smart-cast propagation | Message expressions can be expensive on the failure path |
| `assert` | 🔺 A debug-only sanity check | Off in release; its condition may still be evaluated |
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
- Search the codebase for `assert(` outside tests. For each one ask whether users need the check. If
  they do, make it `check` or `require`; if not, make sure the condition is cheap.
- Add `-Xlint`-style CI grep for `TODO()` outside test sources; it is the cheapest possible guard.
- **Profile a sort**: put a counter in a comparator selector and log it after sorting 10 000 items —
  the ~n log n count is the argument for precomputing keys.
- **Memory Profiler / allocation tracking** during scrolling shows `UUID` and `String` churn
  immediately if IDs are generated per bind.
- Decompile (Tools → Kotlin → Show Kotlin Bytecode → Decompile) a function using `takeIf` on an `Int`
  to see the `Integer.valueOf` boxing that the source hides.
- For `lazy`, log the initialiser. If it prints twice, either there are two owner objects, the first
  attempt threw, or the mode is `PUBLICATION` or `NONE` and two threads arrived together.

### 11 · 📚 References
- [Kotlin — Type aliases](https://kotlinlang.org/docs/type-aliases.html)
- [Kotlin — Inline functions](https://kotlinlang.org/docs/inline-functions.html)
- [Kotlin — Inline value classes](https://kotlinlang.org/docs/inline-classes.html)
- [Kotlin API — `LazyThreadSafetyMode`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-lazy-thread-safety-mode/)
- [Kotlin — Exceptions](https://kotlinlang.org/docs/exceptions.html)
- [Kotlin — Coding conventions](https://kotlinlang.org/docs/coding-conventions.html)
- [Android reference — `java.util.UUID`](https://developer.android.com/reference/java/util/UUID)

That completes Part 1. Part 2 deals with the world outside your code: calls that fail, clocks that jump, dates and files.

---

## Result & runCatching

[Chapter 01](01-kotlin-language-deep-dive.md#exceptions-result-and-runcatching) explained when to throw and when to return a failure. `Result` is the library's ready-made container for "a value, or the exception that prevented it":

```kotlin
fun parse(text: String): Result<Int> = runCatching { text.toInt() }

fun main() {
    println(parse("12").getOrElse { 0 })
    println(parse("twelve").getOrElse { 0 })
    println(parse("12").map { it * 2 })
    parse("twelve").onFailure { println("bad input: ${it::class.simpleName}") }
}
```

```text
12
0
Success(24)
bad input: NumberFormatException
```

Here we turn failures into something a screen can show, look at why `Result` suits the edge of your app better than its middle, and meet the traps in its helper functions.

### 1 · In one line
**`Result<T>` holds either a value or the exception that prevented it. It suits the place where your
code calls something that throws, and it needs care in coroutines.**

### 2 · The problem it solves
A function that throws says nothing about it in its type, so callers forget. `Result<T>` makes "succeeded or failed" a
value you must unwrap — without the allocation of a sealed-class hierarchy for the common success
case.

### 3 · Example
```kotlin
// 🔴 Breaks structured concurrency: cancellation becomes a "failure" and the
//    coroutine keeps going after its Job is cancelled.
suspend fun loadProfileBad(id: UserId): Result<Profile> = runCatching { api.profile(id) }

// ✅ Rethrow cancellation, catch other exceptions. Make this the ONLY wrapper you use.
suspend inline fun <T> suspendRunCatching(block: () -> T): Result<T> = try {
    Result.success(block())
} catch (e: CancellationException) {
    throw e                                   // let the coroutine stop
} catch (e: Exception) {                      // not Throwable: let OutOfMemoryError crash
    Result.failure(e)
}

suspend fun loadProfile(id: UserId): Result<Profile> =
    suspendRunCatching { api.profile(id) }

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

### 4 · Why it was designed this way
The constraint was **no allocation on the success path**. A sealed `Success`/`Failure` hierarchy costs
one wrapper object per call, which is unacceptable for a general-purpose stdlib type used in inline
functions. So `Result` is `@JvmInline value class Result<out T>(private val value: Any?)`: on success
the field *is* your value and, in any position the compiler can keep unboxed, there is no wrapper at
all. Failure needs a marker so a legitimately-returned `Throwable` is distinguishable from a thrown
one, hence the internal `Result.Failure(exception)` class — failures allocate, successes usually do
not. The corollary is deliberate: `Result` is a **generic** failure carrier with no domain vocabulary,
which is why it should not become your app's error model.

### 5 · 🏗️ How it works internally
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
  is JVM-level friction: a *member* function that returns `Result` gets a **mangled** JVM name, one
  with a hash suffix, and every such function returns a plain `Object` to Java, with none of
  `Result`'s helpers. That makes them awkward to call from Java and to find by name through
  reflection. Offer Java callers a different function.
- **The `CancellationException` trap** is explained in
  [chapter 01](01-kotlin-language-deep-dive.md#exceptions-result-and-runcatching): `runCatching`
  also catches the exception that tells a coroutine to stop, so the code after it runs on, up to the
  next suspension point. **Always rethrow `CancellationException`**, in hand-written `catch` blocks
  as well.
- **`Result` vs sealed classes.** `Result` says *something threw*. A UI needs to say *what to render*:
  offline banner, retry button, "session expired → re-auth", or a field-level validation message.
  A sealed hierarchy makes those cases exhaustive in a `when`, so adding `RateLimited` becomes a
  compile error at every call site. `Result` is right at the **boundary** (wrapping a throwing
  third-party call); a sealed type is right in the **domain**.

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
- Java callers see an `Object`, and often a mangled name, for functions returning `Result`. If a
  module has Java consumers, return a sealed type or a nullable + exception instead.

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
| Wrapping a throwing third-party/platform call | `suspendRunCatching { }` at that one boundary (plain `runCatching` if the code never suspends) | `runCatching` in suspend code |
| Errors the UI must distinguish | Sealed interface with a case per rendering decision | `Result<T>` plus `when (throwable)` at every call site |
| Suspend function that can fail | Rethrow `CancellationException`, then map to a domain type | Bare `runCatching` |
| Multiple simultaneous validation failures | A type carrying `List<ValidationError>` | `Result` (one throwable only) |
| Exposing UI state | `StateFlow<ScreenState>` with explicit `Loading`/`Error` cases | `StateFlow<Result<T>>` |
| Truly exceptional, unrecoverable conditions | Let it throw; report via crash reporting — see [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md) | Converting programmer errors into `Result.failure` |
| Module consumed from Java | Sealed type or nullable return | `Result` (mangled JVM names) |

### 10 · 🔍 How to observe it
- **Write the cancellation test.** In `runTest`, give the repository a fake API that signals when it
  is called and then waits in `awaitCancellation()`. Launch `repo.load()`, wait for the signal, call
  `job.cancelAndJoin()`, and assert that the code after the failure did not run. Without the signal
  the test can pass because the job was cancelled before it started.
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

A failed call is often tried again after a pause, and a pause needs a unit.

---

## kotlin.time: Duration & TimeSource

`retry(30)`: thirty what? A `Duration` carries its unit with it.

```kotlin
import kotlin.time.Duration
import kotlin.time.Duration.Companion.minutes
import kotlin.time.Duration.Companion.seconds
import kotlin.time.measureTime

fun brew(time: Duration) = println("brewing for $time, or ${time.inWholeSeconds} seconds")

fun main() {
    brew(3.minutes + 30.seconds)
    println(90.seconds > 1.minutes)
    val taken = measureTime { Thread.sleep(20) }
    println(taken < 5.seconds)
}
```

```text
brewing for 3m 30s, or 210 seconds
true
true
```

`3.minutes` is an extension property on `Int`. Passing a plain `30` to `brew` does not compile, so the caller has to say what it means.

### 1 · In one line
**A `Duration` is an amount of time that knows its unit, stored in a single `Long`, so it is as cheap
as passing a number and cannot be confused with one.**

### 2 · The problem it solves
`fun retry(delay: Long)` is an API that cannot be used correctly without reading the source. Is it
millis, seconds, or nanos? Android is full of both conventions — `Handler.postDelayed` takes millis,
`AlarmManager` takes millis, `System.nanoTime()` returns nanos, `WorkManager` takes a
`TimeUnit` alongside the number. Every unit mismatch is a bug that compiles. `java.time.Duration`
solved the unit problem but allocates an object per value and is not multiplatform. `kotlin.time`
solves both.

### 3 · Example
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

### 4 · Why it was designed this way
Two constraints pulled in opposite directions: **unit safety** (needs a type) and **no allocation**
(needs a primitive). A `value class` over `Long` satisfies both, but a single `Long` cannot hold both
nanosecond precision and a multi-century range — 2⁶³ nanoseconds is only ~292 years, and losing
nanosecond precision would make `Duration` useless for benchmarking. The resolution is the
**dual-unit encoding**: small durations are stored in nanoseconds; once the magnitude exceeds the
nanosecond window, the same `Long` stores milliseconds instead, extending the range to millions of
years at coarser precision. One bit says which.

### 5 · 🏗️ How it works internally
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
  `TimeSource.Monotonic.markNow()` / `elapsedNow()`, so they create no lambda object.
  `measureTimedValue` returns a small `TimedValue` object holding the result and the time.
- **Conversions are explicit and lossy on purpose:** `inWholeMilliseconds` truncates toward zero,
  `toDouble(DurationUnit.SECONDS)` keeps fractions, `toIsoString()` produces `PT1M30S`. There is no
  implicit `Duration` → `Long`, which is the whole point.

### 6 · ⚠️ Caveats & gotchas
- **On Android, `TimeSource.Monotonic` excludes deep sleep** because it is `System.nanoTime()`, which
  uses the same clock as `uptimeMillis`. For a deadline that must survive the device sleeping, use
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
| `measureTime` | Inline, no lambda object, returns a typed result | Measures elapsed time while the device is awake, including time spent waiting; it is not processor time |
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
- Prove the deep-sleep behaviour: take a `markNow()`, unplug the phone, leave it for ten minutes
  with the screen off, then compare `elapsedNow()` with the change in
  `SystemClock.elapsedRealtime()`. They differ by the time the phone slept.
- Use `TestTimeSource` in unit tests and advance it explicitly — a test that calls `Thread.sleep` is
  both slow and flaky.

### 11 · 📚 References
- [Kotlin — Time measurement (`Duration`, `TimeSource`, `measureTime`)](https://kotlinlang.org/docs/time-measurement.html)
- [Kotlin API — `kotlin.time.Duration`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.time/-duration/)
- [Kotlin — Inline value classes](https://kotlinlang.org/docs/inline-classes.html)
- [Android reference — `SystemClock` (`nanoTime` is uptime-based)](https://developer.android.com/reference/android/os/SystemClock)

`TimeSource.Monotonic` stops while an Android phone sleeps. The next topic explains why, and which clock to use instead.

---

## The three Android clocks

Your app downloads the menu and wants to use that copy for five minutes. So it notes the time, and later compares. Which clock should it read?

- `System.currentTimeMillis()` is the **wall clock**, the time shown on the screen. The user can change it, and so can the network. If someone sets the phone back an hour, your five minutes become sixty-five.
- `SystemClock.uptimeMillis()` counts milliseconds since the phone started, but **stops while the phone is in deep sleep**. A phone that slept in a pocket all night can report that three minutes have passed.
- `SystemClock.elapsedRealtime()` also counts since the phone started, and keeps counting during sleep. Nobody can change it. This is the right one here.

**Deep sleep** is the state in which the processor itself is switched off to save the battery. A phone enters it many times a day, though rarely while it is connected to your computer, which is why this bug is missed in testing.

### 1 · In one line
**Use the wall clock for moments you store or show, `elapsedRealtime` for "how long since…", and
`uptimeMillis` for small delays on a screen that is on.**

### 2 · The problem it solves
A phone has to answer three genuinely different questions with the word "time": *what date is it*
(must track the user, the network, and time zones — so it must be allowed to jump), *how long until
this UI callback should run* (should pause when the CPU is off, or the device would wake up to run
animations), and *how much real time has passed* (must survive the device sleeping for six hours in a
pocket). One clock cannot do all three. Android exposes all three and lets you pick — which is why
picking wrong is such a common bug.

### 3 · Example
```kotlin
// 🔴 Wall clock for elapsed time. Breaks when the network corrects the clock and when
//    the user changes it. The timeout either fires at once or much too late.
//    (A daylight-saving change does not matter: this value is UTC.)
private val startedWall = System.currentTimeMillis()
fun isExpiredBad() = System.currentTimeMillis() - startedWall > 30_000

// 🔴 Uptime for a cache TTL ("time to live", how long a copy counts as fresh).
//    The device sleeps 8 hours in a pocket; the cache is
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

// ✅ Alarms: pick the base that matches the promise you made the user. Exact alarms also
//    need a permission on Android 12+ (SCHEDULE_EXACT_ALARM or USE_EXACT_ALARM), so
//    check alarmManager.canScheduleExactAlarms() first.
alarmManager.setExactAndAllowWhileIdle(
    AlarmManager.RTC_WAKEUP,                                   // the next 08:00, once
    nextEightAmMillis, morningIntent,                          // when it fires, set tomorrow's
)
alarmManager.set(
    AlarmManager.ELAPSED_REALTIME_WAKEUP,                       // "2 hours from now"
    SystemClock.elapsedRealtime() + 2 * 60 * 60 * 1000, snoozeIntent,
)
// Use a different PendingIntent for each: setting a second alarm with an equal one
// replaces the first. All alarms are erased by a reboot, so set them again afterwards.

// ✅ Micro-benchmark: nanoTime / TimeSource, and only within one awake session.
val took = measureTime { parser.parse(payload) }
```

| You wrote | It survives a clock change | It survives deep sleep | Bug you shipped |
|---|:---:|:---:|---|
| `currentTimeMillis` delta for a timeout | ❌ | ✅ | Timeout fires instantly (clock jumped forward) or never (jumped back); flaky only for users whose clock drifts |
| `uptimeMillis` delta for a cache lifetime / cooldown | ✅ | ❌ | Stale data served for hours; a one-minute cooldown lasts all night |
| `elapsedRealtime` shown to the user as a date | ✅ | ✅ | "Last synced at 3:47" where 3:47 is time since boot |
| `nanoTime` persisted across launches | ✅ | ❌ | Meaningless after reboot; its starting point is not defined |
| `RTC` alarm for "2 hours from now" | ❌ | ✅ | Reminder fires early/late after the clock is corrected or changed by hand |
| `ELAPSED_REALTIME` alarm for "8 a.m." | ✅ | ✅ | Fires at the wrong time of day once the clock or time zone changes |

### 4 · Why it was designed this way
**Battery.** Deep sleep — CPU off, display dark — is the single largest power saving on a phone. A
`Handler` deadline that fired during deep sleep would require waking the device to run a UI animation
nobody can see, so the message queue is deliberately built on a clock that *stops*. Conversely a cache
TTL or a rate limiter must not be gameable by the device sleeping, so those need a clock that *keeps
counting*. And interoperating with servers and calendars requires a clock that can be corrected by
NTP — which necessarily means it can move backwards. Three requirements, three clocks.

### 5 · 🏗️ How it works internally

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
  Q -->|"A UI delay that may pause during deep sleep"| U["SystemClock.uptimeMillis<br/>Handler.postDelayed"]
  Q -->|"Real elapsed time, even if the device slept"| E["SystemClock.elapsedRealtime<br/>ELAPSED_REALTIME alarms"]
  Q -->|"Nanosecond code timing, same process, awake"| N["System.nanoTime / TimeSource.Monotonic<br/>measureTime"]
```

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
| `uptimeMillis` | `Handler` scheduling, UI delays, animation pacing, battery-friendly pauses | Cache lifetimes, cooldowns, session timeouts — all last longer when the device sleeps |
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
- **See deep sleep:** log `uptimeMillis` and `elapsedRealtime`, unplug the phone, leave it for ten
  minutes with the screen off, and log both again. The difference between the two increases is the
  time it slept. A USB cable usually keeps the processor awake. `adb shell dumpsys deviceidle
  force-idle` tests something else: Doze, the rules that postpone background work.
- `adb shell "dumpsys alarm | grep <your package>"` lists your scheduled alarms with their type and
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

A clock gives you a moment. People think in days, months and time zones.

---

## Dates: java.time, desugaring & kotlinx-datetime

"The order was placed at 6 pm" can mean two things: a point in time that is the same for everyone in the world, or what the clock on the wall said. They need different types.

```kotlin
import java.time.Instant
import java.time.LocalDate
import java.time.ZoneId

fun main() {
    val placed = Instant.parse("2026-12-27T12:30:00Z")
    println(placed.atZone(ZoneId.of("Asia/Kolkata")).toLocalTime())
    println(placed.atZone(ZoneId.of("America/New_York")).toLocalTime())

    val billDate = LocalDate.of(2027, 1, 31)
    println(billDate.plusMonths(1))
}
```

```text
18:00
07:30
2027-02-28
```

An `Instant` is a point in time, and the `Z` marks **UTC**, the world's reference time. A `ZoneId` supplies the rules that turn it into local time. India is 5 hours 30 minutes ahead of UTC, so 12:30 there is 18:00. A `LocalDate` is a day on the calendar with no time and no place, like a birthday. Adding a month to 31 January gives the last day of February, which arithmetic on milliseconds would get wrong.

### 1 · In one line
**Use `java.time`, with a different type for a moment, a calendar day and a local time. On phones
older than Android 8 the build tools add the missing classes to your app.**

### 2 · The problem it solves
`java.util.Date` is mutable, has a deprecated API surface, and stores a moment while pretending to be
a date. `Calendar` is mutable, zero-indexed for months, and impossible to reason about across DST.
`SimpleDateFormat` is mutable **and** not thread-safe, which produced one of the most common
"impossible" Android crashes for a decade. `java.time` (JSR-310) fixed all of this in Java 8 — but
Android only got it natively at API 26, and apps supporting older devices could not use it. Core
library desugaring removed that constraint entirely.

### 3 · Example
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
    coreLibraryDesugaring("com.android.tools:desugar_jdk_libs:2.1.5")   // December 2026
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

// ⚠️ DST (daylight saving time): some countries move the clock forward in spring and back
//    in autumn. A local time can then be SKIPPED or happen TWICE.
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
    fun nextTrigger(now: Instant = Instant.now()): Instant {
        val date = now.atZone(zone).toLocalDate()
        val today = date.atTime(at).atZone(zone).toInstant()
        // Start again from the local date. Adding a day to an already adjusted time would
        // carry a 02:30 → 03:30 daylight-saving shift into tomorrow as well.
        return if (today > now) today else date.plusDays(1).atTime(at).atZone(zone).toInstant()
    }
}
// Policy: a skipped time fires an hour later that day; a repeated time fires the first time.
```

### 4 · Why it was designed this way
The OS cannot be updated on devices already in the field, so Google moved the problem into the build
tool: since the app's dex is generated on the developer's machine anyway, D8/R8 can **rewrite the
references** and ship the implementation inside the APK. The trade is explicit — your app carries
extra dex instead of the platform carrying the code — and it is the same mechanism that lets libraries
you depend on use modern Java APIs without forcing your `minSdk` up. `java.time` itself is designed
around a strict separation that the old API blurred: a *machine* moment (`Instant`), a *civil* date or
time (`LocalDate`, `LocalDateTime`), and a *zoned* combination (`ZonedDateTime`) — because those three
behave completely differently across DST and time-zone changes.

### 5 · 🏗️ How it works internally
**Desugaring** means replacing something new with older equivalents while the app is being built.
You need it here only if your `minSdk`, the oldest Android version you support, is below 26.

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
  desugaring below API 26. `Instant` and `Clock` now live in the standard library, in the
  `kotlin.time` package, and are stable since Kotlin 2.3. If an old import of
  `kotlinx.datetime.Instant` no longer compiles after an upgrade, change it to `kotlin.time.Instant`.
- **`SimpleDateFormat` thread-safety.** It holds a mutable `Calendar` field that `format`/`parse`
  mutate. A `static` instance shared across threads produces interleaved output, dates off by years,
  or an `ArrayIndexOutOfBoundsException` from deep inside `DigitList` — a crash with no application
  frame in the stack. `DateTimeFormatter` is immutable and thread-safe by design; a `static val` of
  one is correct.

### 6 · ⚠️ Caveats & gotchas
- **Test on a real legacy-API device or emulator image**, not just your API 36 device. The
  limitations above are documented for devices below API 26.
- `LocalDateTime` has **no time zone**. Two `LocalDateTime`s are not comparable as moments. Storing
  one for a deadline is a bug that only shows up when the user travels.
- Governments change daylight-saving rules, sometimes with weeks of notice. If you store only a local
  time and a zone name for a future event, the moment it stands for moves with the rules. That is
  right for "the meeting is at 9:30 in Delhi" and wrong for "the token expires". Decide which one you
  mean: store local time + zone ID for the first, an `Instant` for the second.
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
| `kotlinx-datetime` | Multiplatform, small, Kotlin-idiomatic | Smaller API; still below version 1.0 (0.9.1 in December 2026); needs desugaring below API 26 |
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

The last topic of Part 2 is where all of this gets saved.

---

## I/O: kotlin.io, Closeable & Okio

Input and output (I/O) means moving data between your app and something outside its memory, such as a file or the network. An open file must be closed again, even if an exception interrupts the work. `use` does that:

```kotlin
import java.io.File

fun main() {
    val file = File.createTempFile("orders", ".txt")
    file.bufferedWriter().use { out ->
        out.write("tea\n")
        out.write("samosa\n")
    }
    println(file.readLines())
    println(file.useLines { lines -> lines.count { it.startsWith("s") } })
    file.delete()
}
```

```text
[tea, samosa]
1
```

`use` runs the block and closes the file whichever way the block ends. `readLines` loads the entire file into a list. `useLines` hands you one line at a time and closes the file at the end, so it also works for a file larger than memory. All of this blocks the thread that calls it, so in an app it belongs on a background thread.

### 1 · In one line
**`use {}` closes a file whatever happens. For anything large, stream it piece by piece; Okio is the
library that does this with little copying.**

### 2 · The problem it solves
`java.io` is composable but pushes every decision onto the caller: forget a `BufferedInputStream` and
you make one `read()` syscall per byte; nest four decorators and you copy the same bytes four times;
write the `try/finally` wrong and you leak a **file descriptor** (FD), the number the system uses for
an open file (Android's per-process FD limit is finite
and `EMFILE` crashes are opaque). Meanwhile Android added a second problem: since scoped storage, most
user content is behind a `content://` `Uri` you cannot turn into a `File` path, so path-based code
simply stops working.

### 3 · Example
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

// ✅ Stream through Okio: constant memory, little copying. Okio is a separate library
//    (implementation("com.squareup.okio:okio:3.19.0"), import okio.*). A Source is
//    something you read from and a Sink something you write to. Without Okio,
//    `input.copyTo(output)` from kotlin.io also streams, in 8 KB steps.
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

// ✅ Keep access to a document across reboots. Only for a Uri from ACTION_OPEN_DOCUMENT
//    (the OpenDocument contract). For a Uri that does not offer it, such as one shared by
//    another app, this throws SecurityException: copy the content while you have access.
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

### 4 · Why it was designed this way
`use {}` exists because Kotlin has no `try-with-resources` statement — it is an **inline extension
function** instead, which gives the same guarantee with no new syntax and no lambda allocation. Okio
was designed around a different observation: the expensive part of stream processing is not the I/O,
it is the **copying** between the many `byte[]`s that decorator stacks create. If buffers are built
from fixed-size, poolable, *relinkable* segments, then "move these bytes from buffer A to buffer B"
becomes a pointer reassignment instead of an `arraycopy`. That is a data-structure decision, not an
I/O one, and it is why Okio also underpins OkHttp's framing, Moshi's JSON reading, and Coil's
decoding.

### 5 · 🏗️ How it works internally
- **`use {}`** is roughly: run the block in `try`; remember any exception; in `finally`, if there was
  **no** exception, call `close()` normally (so a failure there **propagates**); if there **was** one,
  call `close()` inside a nested `try` and attach any close failure via
  `originalException.addSuppressed(closeException)`. Consequences: you never lose the interesting
  exception to a noisy `close()`, and `Throwable.suppressed` is where the close failure went — a
  crash report showing only the read error may still have the disk-full error hiding in `suppressed`.
- **`kotlin.io` helpers** — `readText`, `readLines`, `readBytes` — all hold the whole file in
  memory. `useLines`, `forEachLine`, `bufferedReader().use { }` are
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
- **`File` vs `Uri` vs `ParcelFileDescriptor`.** A `File` works for any path your app may read, which
  in practice means its own directories (`filesDir`, `cacheDir`, app-specific external dirs). A `content://` `Uri` is a handle
  into another app's `ContentProvider`; you open it with
  `ContentResolver.openInputStream`/`openFileDescriptor`. If the Uri came from the document picker
  you can keep the permission across reboots with `takePersistableUriPermission`. `ParcelFileDescriptor` is the
  actual Linux file descriptor passed across Binder — it is what lets another process hand you a
  readable/writable FD without copying the file, and it is what you close to release it.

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
- `use {}` accepts a **null** receiver: the block still runs, with `it` being null, and nothing is
  closed. `openInputStream(uri).use { it?.readBytes() }` therefore hides a file that could not be
  opened. Check for null first.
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
| `use {}` | Guaranteed close; inline (no lambda object); suppressed-exception handling built in | A null receiver is passed on silently; does not interrupt a blocked read on cancellation |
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
| User-selected content | `ContentResolver.openInputStream(uri)`; keep access with `takePersistableUriPermission` only if it was offered | Converting the `Uri` to a `File` path |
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
- `adb shell "run-as <package> ls /proc/<pid>/fd | wc -l"` (debug build; the shell user may not look
  into another app's process directly) while exercising the screen — a monotonically climbing FD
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

**A first reading can stop here.** Do exercises [1 to 5](#exercises), then continue with [chapter 03](03-coroutines-and-flow.md). Return for Part 3 when a list is slow, a profiler shows many small objects, or two threads share data.

---

## Sequences

Find the first dish that costs over ₹100, where looking up a price is slow. The program prints each lookup:

```kotlin
val menu = listOf("tea" to 20, "thali" to 120, "biryani" to 180)

fun slowPrice(item: Pair<String, Int>): Int {
    println("  looking up ${item.first}")
    return item.second
}

fun main() {
    println("list:")
    println(menu.map { slowPrice(it) }.first { it > 100 })
    println("sequence:")
    println(menu.asSequence().map { slowPrice(it) }.first { it > 100 })
}
```

```text
list:
  looking up tea
  looking up thali
  looking up biryani
120
sequence:
  looking up tea
  looking up thali
120
```

On a list, `map` processes everything before `first` begins. On a **sequence**, the last step asks for one element, which travels through the whole chain before the next is started, so the work stops at the first match. Doing nothing until a result is requested is called **lazy** evaluation.

### 1 · In one line
**A sequence passes one element at a time through the whole chain, and does so only when the last
step asks for it.**

### 2 · The problem it solves
Two concrete failures of eager chains. First, `hugeList.map { expensive(it) }.first { it.ok }` runs
`expensive` on **every** element to find the first match. Second, some sources have no size at all —
lines of a file, a paging cursor, `generateSequence` over a backoff schedule — and cannot be
**materialised**, that is, held in memory as a whole. Sequences give short-circuiting (stopping as
soon as the answer is known) and unbounded sources without dragging in coroutines.

### 3 · Example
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

**Step-by-step dry run: `listOf(10, 25, 40, 50).filter { it > 20 }.map { it * 2 }.first()` — Eager `Iterable` vs Lazy `Sequence`**

| Step | Eager `Iterable` (`list.filter.map.first`) | Lazy `Sequence` (`list.asSequence().filter.map.first`) | Allocation & Work Ledger |
|---|---|---|---|
| **1. `filter { it > 20 }`** | Walks all 4 elements (`10, 25, 40, 50`); allocates `ArrayList` `[25, 40, 50]`. | Creates `FilteringSequence` wrapper object. **0 elements tested.** | **Iterable:** 4 predicate calls + 1 `ArrayList` alloc.<br/>**Sequence:** 1 tiny wrapper object. |
| **2. `map { it * 2 }`** | Walks all 3 filtered items (`25, 40, 50`); allocates `ArrayList` `[50, 80, 100]`. | Creates `TransformingSequence` wrapper object. **0 elements mapped.** | **Iterable:** 3 transform calls + 1 `ArrayList` alloc.<br/>**Sequence:** 1 tiny wrapper object. |
| **3. `first()` pull #1** | Reads index `0` from the second `ArrayList` (`50`) and discards both intermediate lists. | Pulls `10` → fails `filter` (`10 > 20` is false). Immediately pulls next element `25`. | **Sequence:** 1st element rejected in place; 0 list allocations. |
| **4. `first()` pull #2** | *(Already finished in Step 3 after doing all work upfront.)* | Pulls `25` → passes `filter` → `map` computes `50` → `first()` returns `50` and **stops**. Elements `40` and `50` are never touched! | **Total Calls:** Iterable = 7 ops + 2 lists; Sequence = 3 ops + 0 lists. |

### 4 · Why it was designed this way
`Sequence` is deliberately **not** `Flow`. It has no suspension, no dispatcher, no cancellation, no
backpressure protocol — one interface with one method, `iterator()`. That minimalism is why it works
over any `Iterable`, costs nothing to create, and is usable from non-suspending code such as a
`RecyclerView.Adapter` or a `ContentProvider`. The cost of that minimalism is the whole performance
caveat below: because every stage is a separate object implementing the same interface, the call site
`iterator.next()` sees many receiver types and the JIT cannot inline through it.

### 5 · 🏗️ How it works internally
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
  receiver types the JIT (the part of the runtime that compiles busy code while the app runs)
  stops inlining and looks the method up each time. (b) *The lambdas are real objects*: `map` and
  `filter` on a sequence are ordinary functions, not `inline`, because each has to keep its lambda
  for later. On a list your lambda's code is copied into the loop; here it is called through an
  object, once per element per stage. For 20 elements and two stages that is about 40 indirect
  calls to avoid two small `ArrayList`s. That is usually a loss.
- `generateSequence(seed) { next }` builds a `GeneratorSequence` that is replayable — every
  `iterator()` restarts from `seed`. The **no-seed** overload `generateSequence { nextFunction }` is
  different: the stdlib already wraps it in `constrainOnce()`, because the lambda is inherently
  stateful (it is usually reading from something). **Calling `.constrainOnce()` on it again is
  redundant.**
- `constrainOnce()` returns a `ConstrainedOnceSequence` holding the upstream in an `AtomicReference`;
  the first `iterator()` takes it and nulls the field, and a second call throws `IllegalStateException`.
  It is a correctness guard, not an optimisation.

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
- Benchmark three sizes — 20, 1 000, 100 000 — in a **release** build. Timings from a debug
  build do not carry over, because its code is not optimised.
- Verify laziness with `constrainOnce()` in a test: if the code under test iterates twice, it throws.

### 11 · 📚 References
- [Kotlin — Sequences](https://kotlinlang.org/docs/sequences.html)
- [Kotlin API — `constrainOnce()`](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.sequences/constrain-once.html)
- [Kotlin API — `generateSequence()` (both overloads)](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.sequences/generate-sequence.html)
- [Kotlin — Inline functions](https://kotlinlang.org/docs/inline-functions.html)
- [Android — Macrobenchmark overview](https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview)

Sequences avoid temporary collections. Arrays avoid the object around each number.

---

## Arrays & primitive arrays

You can write a whole app with lists. Arrays appear when an Android API wants one, or when you hold a very large number of numbers, such as the pixels of a photo.

```kotlin
fun main() {
    val levels = IntArray(4)
    levels[2] = 9
    println(levels.toList())
    println(levels.sum())
    println(intArrayOf(1, 2) == intArrayOf(1, 2))
    println(intArrayOf(1, 2).contentEquals(intArrayOf(1, 2)))
}
```

```text
[0, 0, 9, 0]
9
false
true
```

An array has a fixed length, and you can always replace its elements. `IntArray` stores the numbers themselves side by side, 4 bytes each. A `List<Int>` stores references to number objects, which take several times the memory. The third line is a trap: `==` on arrays asks whether they are the same array. The compiler warns about it here, but not when the arrays are inside another object.

### 1 · In one line
**`IntArray` holds the numbers themselves, 4 bytes each; `Array<Int>` holds references to number
objects of about 16 bytes each.**

### 2 · The problem it solves
Generics on the JVM are erased to `Object`, so a `List<Int>` or `Array<Int>` cannot hold raw `int`s —
every element must be boxed. For a 1080p bitmap that is 2 073 600 `Integer` objects instead of one
8 MB `int[]`. Kotlin's specialised array types (`IntArray`, `LongArray`, `FloatArray`, `DoubleArray`,
`ByteArray`, `ShortArray`, `CharArray`, `BooleanArray`) exist purely so you can express "primitive
array" in a language whose generic arrays cannot.

### 3 · Example
```kotlin
// ✅ One int[] — the only sane shape for pixel data.
val pixels = IntArray(bitmap.width * bitmap.height)
bitmap.getPixels(pixels, 0, bitmap.width, 0, 0, bitmap.width, bitmap.height)

// ❌ Same data as objects. At 1920×1080, 2,073,600 pixels need about 8 MB of references plus
//    about 33 MB of Integer objects, against 8 MB for the IntArray above.
val boxedPixels: Array<Int> = pixels.toTypedArray()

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

### 4 · Why it was designed this way
Kotlin deliberately did **not** unify arrays with `List`, and deliberately made `Array<T>`
**invariant**, both to fix a Java design flaw. Java arrays are covariant (`Object[] a = new String[1]`
compiles), which means every array store needs a runtime type check and can throw
`ArrayStoreException`. Kotlin's invariance moves that error to compile time inside Kotlin code. The
cost is ergonomic: nine separate array types, no shared supertype with `List`, and manual conversions.
That is the trade Kotlin accepted to keep primitive arrays as fast as Java's.

### 5 · 🏗️ How it works internally
- `IntArray(n)` → `new int[n]`, zero-filled, one object, `4n + 16` bytes-ish. `Array<Int>(n) { 0 }` →
  `new Integer[n]` plus up to n `Integer` objects (values −128..127 come from the shared cache).
- `arrayOfNulls<T>(n)` produces `Array<T?>` backed by `Object[]`/`T[]` filled with `null`. It is the
  only way to make a reference array without an initialiser lambda — `Array<T>(n) { … }` requires one
  because Kotlin's type system will not hand you an array of non-null `T` full of nulls.
- **Array covariance hazard.** Kotlin's `Array<T>` is invariant: given `val names = arrayOf("x")`,
  the line `val a: Array<Any> = names` does not compile. (`val a: Array<Any> = arrayOf("x")` does,
  because it creates an array of `Any` from the start.) But the JVM array *object* is still covariant, and Java code (or a platform type
  returned from Java) can hand you a `String[]` typed as `Object[]`; storing an `Int` into it throws
  `ArrayStoreException` at runtime. The use-site projection `Array<out T>` (used by
  `arrayOf`'s own signature and by many stdlib functions) is read-only for exactly this reason.
- `Array<T>` and primitive arrays share **no** supertype: `IntArray` is not an `Array<Int>` and not a
  `Collection`. That is why the stdlib duplicates every operator for each array type.
- `IntArray.toList()` copies and boxes every element. `IntArray.asList()` makes no copy: it is a
  view that reads through to the array and boxes an element each time you ask for one.
- **Equality is identity.** `intArrayOf(1) == intArrayOf(1)` is `false`. Use `contentEquals` /
  `contentHashCode`, or `contentDeepEquals` for nested arrays. This is the root cause of the
  [data-class-with-array trap](#equality--hashing).
- `vararg x: Int` is an `IntArray` parameter; the spread operator `*array` **copies** the array at the
  call site, so `f(*big)` in a loop is a hidden O(n) allocation per call.
- Arrays are fixed-size but their **elements are always mutable**, even in a `val`. There is no
  read-only array type.

### 6 · ⚠️ Caveats & gotchas
- `Array<Int>` in a public API signature is almost always a mistake — reviewers read it as "array of
  ints" and it is "array of boxed Integer references".
- An array in a `data class` breaks `equals`, which compares the reference. The generated `hashCode`
  and `toString` use the contents, so two unequal objects look identical in a log. The compiler
  will not warn you; the IDE may. (Printing a bare array gives something like `[I@1a2b3c`; use
  `contentToString()`.)
- `arrayOf<Int>(…)` silently produces `Integer[]`. Only the specialised constructors/factories
  (`intArrayOf`, `IntArray(n)`) give you primitives.
- Arrays have no `add` or `remove`. `array + element` creates a new, longer array each time.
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
| `IntArray`/`FloatArray`/`ByteArray` | 1 to 8 bytes per element depending on the type, no per-element object, JNI/`ByteBuffer`-compatible, tight indexed loops | Fixed size; no collection API; a separate type for each primitive |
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

Android applies the same idea, plain arrays instead of many objects, to maps.

---

## Android's memory-optimised collections

A `HashMap` with ten entries is more than twenty objects: a table, one small **node** per entry, and an object for each number used as a key. For a big map that is a fair price for fast lookup. Android's framework uses thousands of tiny maps, so it has its own types that keep keys and values in two plain arrays:

```kotlin
val layoutFor = SparseIntArray()              // Int → Int, no objects per entry
layoutFor.put(TYPE_HEADER, R.layout.header)
layoutFor.put(TYPE_ITEM, R.layout.item)
layoutFor.get(viewType, R.layout.unknown)     // second argument: value if missing
```

To find a key it keeps the keys sorted and repeatedly halves the part it still has to search, which is a **binary search**. Eight keys need at most four comparisons.

Most app code never needs these types. Read on when a memory profile shows many `HashMap` nodes, or when you meet `SparseArray` in existing code.

### 1 · In one line
**`ArrayMap`, `ArraySet` and the `SparseArray` family store a small map in two arrays, which means
far fewer objects and slower inserts.**

### 2 · The problem it solves
A `HashMap<Integer, ViewHolder>` with 10 entries is not one object. It is: the `HashMap`, a
`Node[]` table of 16, ten `HashMap$Node` objects (~24 B each on Android: header, hash, three references), and
ten boxed `java.lang.Integer` keys for any value outside the −128..127 cache. That is ~22 objects and
several hundred bytes to store ten int→object pairs. Multiply by every view-type map, resource
cache, attribute map, and per-item state bag in a framework, and object *count* — which drives GC
mark time, not just heap size — becomes the dominant cost. On entry-level devices with small heaps
this was the difference between smooth scrolling and visible GC pauses.

### 3 · Example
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

// ✅ remove() drops the reference to the Bitmap immediately and leaves an empty slot,
//    which a later size() or insertion tidies up. Removing many in a row is cheap.
private val thumbs = SparseArray<Bitmap>()
fun evict(id: Int) = thumbs.remove(id)

// 🟠 20 000 entries with heavy churn: every put() arraycopies. Use a hash map.
private val usersByRemoteId = HashMap<Long, User>(20_000)   // or MutableScatterMap
```

### 4 · Why it was designed this way
The constraint was **object count and boxing on a device where GC pauses are user-visible**, and the
observation that the overwhelming majority of framework maps are *tiny* (view IDs, adapter view
types, attribute lookups, per-child layout state). For n = 8, an O(log n) binary search over a dense
`int[]` costs ~3 compares in cache-resident memory; an O(1) hash lookup costs a hash, a mask, a
pointer chase to a `Node`, and an `equals`. Google chose the algorithmically "worse" structure
because at small n the constant factors and the allocation savings dominate. It is a deliberate
memory-for-CPU trade, documented as such.

### 5 · 🏗️ How it works internally
- **`ArrayMap` / `SimpleArrayMap`** hold two arrays: `int[] mHashes` (sorted) and `Object[] mArray`
  where key *i* is at `2*i` and value *i* at `2*i + 1`. `get` binary-searches `mHashes`, then walks
  outward from the hit comparing keys with `equals` to resolve hash collisions. `put` finds the
  insertion index and `System.arraycopy`s everything after it — **O(n) per insert**. Growth is
  amortised like `ArrayList`.
- **`ArraySet`** is the same idea with a single `Object[]`.
- **`SparseArray<E>`** holds `int[] mKeys` (sorted) and `Object[] mValues`. There is no boxing of the
  key at all — this is its main advantage over `ArrayMap<Int, E>`, which stores keys as objects.
- **`SparseArray` tombstones.** `remove`/`delete` does **not** shift the arrays. It overwrites the
  value with a private marker object, `DELETED`, and sets `mGarbage = true`. Your value is released
  at once; the slot stays. The arrays are tidied later, in `gc()`, which is triggered by `size()`,
  `keyAt()`, `valueAt()`, `indexOfKey()`, and growth. So `size()` after deletions can cost O(n).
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
  memory-minimal choice for genuinely small maps and for Java-`Map`-interface interop. The same
  artifact has versions for primitive keys and values, such as `MutableIntObjectMap` and
  `MutableIntIntMap`, which box nothing and also work in multiplatform code.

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
- **"O(log n) is worse than O(1), so `HashMap` always wins."** At n ≤ ~100, at most seven compares in
  one small array cost about as much as a hash + pointer chase, and you saved n node allocations. Big-O describes the tail,
  not the common case.
- **"Kotlin doesn't box, so `Map<Int, T>` is fine."** Kotlin generics are erased to `Object` exactly
  like Java's. `Map<Int, T>` boxes every key outside −128..127.
- **"`ArrayMap` is a faster `HashMap`."** It is a *smaller* one. Its inserts are strictly worse.
- **"`remove()` shrinks the arrays."** It releases the value and leaves the slot. The arrays are
  compacted later and never get shorter.
- **"`ArrayMap` still pools its arrays, so allocation is free."** That was old platform behaviour;
  current AndroidX does not. Never build a performance argument on it.

### 8 · ✅❌ Pros & cons
| Structure | ✅ Pros | ❌ Cons |
|---|---|---|
| `SparseArray` / `SparseIntArray` | No boxing, no entry objects, dense arrays, great locality | O(log n) get, O(n) insert, ascending-key order only, not a `Map` |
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

Those types save memory by being changed in place. The next ones take the opposite approach: they never change.

---

## kotlinx.collections.immutable & Compose stability

The first topic left a problem open. To be safe you publish a new list for every change, and copying a 1,000-element list to add one item seems wasteful. A **persistent** list gives you a new list that reuses most of the old one:

```kotlin
// implementation("org.jetbrains.kotlinx:kotlinx-collections-immutable:0.5.2")
val before = persistentListOf("tea", "samosa")
val after = before.adding("thali")
println(before)        // [tea, samosa]
println(after)         // [tea, samosa, thali]
```

"Persistent" has nothing to do with saving to disk. It means that the old version persists, unchanged, after you make the new one. This is a separate library from JetBrains, not part of the standard library. Its second use is in Compose, the UI toolkit of chapter 04, which can then compare two lists by content.

### 1 · In one line
**A `PersistentList` never changes, and making a changed copy is cheap because the copy reuses most
of the original's internal pieces.**

### 2 · The problem it solves
Once you accept that [`List` is only read-only](#collections-read-only-vs-immutable), publishing
immutable UI state means copying: `state.copy(items = state.items + newItem)` allocates a whole new
array every keystroke. For a 1 000-item list that is 1 000 reference copies per emission. The
alternative — sharing a mutable list — reintroduces exactly the aliasing bug. Persistent collections
break the dilemma: real immutability *and* cheap derivation.

### 3 · Example
```kotlin
// build.gradle.kts
// implementation("org.jetbrains.kotlinx:kotlinx-collections-immutable:0.5.2")   // December 2026

// ❌ Unstable parameter: compared with ===, so this recomposes whenever the
//    parent rebuilds the list, even if the contents are identical.
@Composable
fun ChipRow(tags: List<String>) { /* … */ }

// ✅ Stable parameter: compared with equals(), so an equal list skips.
@Composable
fun ChipRow(tags: ImmutableList<String>) { /* … */ }

// ✅ State holder: no defensive copies, no aliasing. Appending shares structure;
//    removingAll still has to look at every card, so it is O(n).
data class FeedState(
    val cards: PersistentList<Card> = persistentListOf(),
    val dismissed: PersistentSet<CardId> = persistentSetOf(),
)

class FeedViewModel : ViewModel() {
    private val _state = MutableStateFlow(FeedState())
    val state: StateFlow<FeedState> = _state.asStateFlow()

    fun dismiss(id: CardId) = _state.update { s ->
        s.copy(
            cards = s.cards.removingAll { it.id == id },  // a new list
            dismissed = s.dismissed.adding(id),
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
  subgraph v2["list v2 = v1.adding(x)"]
    R2[root'] --> A
    R2 --> B2["node B' 32-40"]
  end
  A -.->|shared, not copied| A
```

### 4 · Why it was designed this way
The design comes from Clojure's persistent vectors and Bagwell's HAMT. The constraint is that
immutability must not cost O(n) per edit, or nobody will use it in a UI loop. The solution is a
**tree with a very wide branching factor (32)**: a list of one million elements is only four levels
deep, so replacing one element rewrites four nodes and shares everything else. Kotlin split the API
into two contracts on purpose: `ImmutableList` is *only* a promise ("this will never change"), while
`PersistentList` adds the derivation operators (`adding`, `removing`, `replacingAt`, `mutate`) that return new
instances. You can accept `ImmutableList` in an API without forcing the tree implementation.

### 5 · 🏗️ How it works internally
- **`ImmutableList<E> : List<E>`** — no new methods, just the guarantee. **`PersistentList<E> : ImmutableList<E>`**
  adds `adding(e): PersistentList<E>`, `removingAt`, `replacingAt`, `addingAll`, and
  `builder()`/`mutate { }`. Before version 0.5.0 these were called `add`, `removeAt`, `set` and
  `addAll`. The old names still compile with a deprecation warning. They were changed because
  `list.add(x)` looked like an edit, and forgetting to use the result was an easy mistake.
- `persistentListOf()` returns a compact small-vector implementation while the size fits in one node
  (32 elements); beyond that it becomes a **bit-partitioned vector trie**: 32-way branching, index
  bits consumed 5 at a time, tail optimisation so appends usually touch only the tail node.
- `persistentHashMapOf()` / `persistentHashSetOf()` use a **CHAMP/HAMT** trie — a hash-array-mapped trie
  with a bitmap per node, so a node stores only its occupied slots. `persistentMapOf()` and
  `persistentSetOf()` keep insertion order as well, at some extra cost per entry.
- **Structural sharing:** `old.adding(x)` allocates the path from root to the changed leaf — roughly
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
  strong skipping already made the composable skippable. (A **composable** is a UI function in
  Compose. *Skipping* means not running it again because its inputs did not change.)
- **Comparing contents costs time too.** `equals()` on two different 5,000-element lists has to walk
  them. Android's own guidance warns that for large collections, and for models used in lazy
  lists, this can be slower than `===` or than simply running the function again.
- **`buildList` is not a substitute.** Its result is read-only and structurally frozen, **not deeply
  immutable**, and its runtime type is not on the compiler's stable list.

### 6 · ⚠️ Caveats & gotchas
- 🧪 The library is still versioned **below 1.0**. Binary compatibility is not guaranteed across
  releases — do not expose its types in the public API of a library you publish to other teams
  without pinning and testing. Inside an app module it is fine.
- Stability is **not transitive by magic**: `ImmutableList<MutableThing>` is a stable container of
  unstable elements. `equals()` on the list calls `equals()` on the elements, so a mutable element
  with identity equality still forces recomposition.
- Per-element overhead is higher than `ArrayList` — trie nodes plus indirection. For a 5-element
  list, `persistentListOf` is *more* memory than `listOf`. The win is derivation, not storage.
- `PersistentList.adding` in a tight loop is n tree rewrites. Use `mutate { }` / `builder()`.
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
| Derivation | `adding`/`replacingAt` ~O(log₃₂ n) with sharing | Each edit still allocates the root-to-leaf path; removing from the middle has to shift what follows |
| Correctness | True immutability — safe to share across threads and layers with no defensive copies | Pre-1.0 API surface (🧪) |
| Compose | Known-stable → parameters compared by `equals()` | Element types must also be stable or the comparison is worthless |
| Memory | Versions share nodes instead of duplicating arrays | Higher constant per element than `ArrayList` at small n |
| Ergonomics | Reads like a normal `List`; `mutate { }` for batches | Extra dependency; `toPersistentList()` conversions at boundaries |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Instead of |
|---|---|---|
| Short or rarely changing list in Compose UI state | `ImmutableList` in the composable signature, `PersistentList` in the state class | `List` + hoping `===` holds |
| Frequent incremental edits to shared state | `PersistentList` / `PersistentMap` | `state.copy(items = items + x)` (O(n) per edit) |
| Bulk build then publish once | `persistentListOf().mutate { }` or build an `ArrayList` and `toPersistentList()` | N sequential `adding` calls |
| Local, single-threaded, never published | `ArrayList` / `buildList` | Persistent collections (pure overhead here) |
| Public API of a published library | Plain `List`, or convert at the boundary | Exposing pre-1.0 `kotlinx.collections.immutable` types |
| Numeric buffer with random access in a loop | `IntArray` — see [Arrays](#arrays--primitive-arrays) | Any trie-backed structure |

### 10 · 🔍 How to observe it
- **Compose compiler metrics**: enable the compiler's reports in the `composeCompiler { }` block and
  read the generated `*-composables.txt` — each parameter is marked `stable`/`unstable` and each
  function `skippable`/`restartable`. This is the ground truth, not intuition.
- **Layout Inspector → Recomposition counts**: switch the parameter type from `List` to
  `ImmutableList` and watch the count for the unchanged subtree stop climbing.
- Prove independence in a test: build `a = persistentListOf(…)`, `b = a.adding(x)`, and assert that
  `a.size` is unchanged. Sharing of the inner nodes is not visible through the API; measure it.
- Memory Profiler: compare allocation volume for `list + item` vs `persistentList.adding(item)` at
  n = 10 000 — the eager copy allocates an array of 10 000 refs, the persistent add allocates a
  handful of nodes.

### 11 · 📚 References
- [kotlinx.collections.immutable (GitHub)](https://github.com/Kotlin/kotlinx.collections.immutable)
- [Android — Strong skipping mode](https://developer.android.com/develop/ui/compose/performance/stability/strongskipping)
- [Android — Fix stability issues](https://developer.android.com/develop/ui/compose/performance/stability/fix)
- [Kotlin — Collections overview](https://kotlinlang.org/docs/collections-overview.html)

Data that never changes is safe to share between threads. The next topic is about data that does change.

---

## Concurrency primitives & the JMM

Two threads each add 1 to a counter 100,000 times. The total should be 200,000:

```kotlin
import java.util.concurrent.atomic.AtomicInteger
import kotlin.concurrent.thread

var plain = 0
val atomic = AtomicInteger()

fun main() {
    val workers = List(2) {
        thread {
            repeat(100_000) {
                plain++
                atomic.incrementAndGet()
            }
        }
    }
    workers.forEach { it.join() }
    println("atomic: ${atomic.get()}")
    println("plain is at most 200000: ${plain <= 200_000}")
}
```

```text
atomic: 200000
plain is at most 200000: true
```

Print `plain` itself and you will usually see less, a different number each time. `plain++` is three steps: read the value, add one, write it back. If both threads read 57, both write 58, and one addition is lost. This is a **race**: the result depends on who gets there first. `AtomicInteger` performs the three steps as one that cannot be interrupted.

There is a second, stranger problem. Processors and compilers keep copies of values and reorder work, so one thread may not *see* what another has written. The **Java Memory Model** (JMM) is the set of rules for when it is guaranteed to.

### 1 · In one line
**When two threads share data that changes, you must arrange that updates do not overlap and that
each thread is guaranteed to see what the other wrote.**

### 2 · The problem it solves
An Android app is multi-threaded whether you designed it that way or not: the main thread, binder
threads delivering `ContentProvider`/`Service`/AIDL calls, the Room transaction executor, OkHttp's
dispatcher pool, WorkManager's executor, `Dispatchers.Default`/`IO`, and every callback from a
platform service. Shared mutable state between any two of them is a data race unless something
establishes ordering. The Java Memory Model exists because "it worked on my device" is not a
correctness argument on hardware with weak memory ordering — which is every ARM device.

### 3 · Example
```kotlin
// 🔴 No lock: two threads can both see null, and each creates its own cache.
class BadCache private constructor(val store: MutableMap<String, ByteArray>) {
    companion object {
        private var instance: BadCache? = null
        fun get(): BadCache = instance ?: BadCache(HashMap()).also { instance = it }
    }
}

// ✅ Simplest correct singleton: class initialisation happens once and is visible to
//    all threads. That protects the CREATION. The contents need their own protection,
//    which is why this is a ConcurrentHashMap.
object MemoryCache { val store = ConcurrentHashMap<String, ByteArray>() }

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
counters["taps"] = AtomicInteger()
counters.getValue("taps").let { it.set(it.get() + 1) }  // race: another thread can add in between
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

### 4 · Why it was designed this way
CPUs reorder loads and stores, keep values in registers, and buffer writes; compilers hoist, sink,
and eliminate reads. All of that is essential for performance and all of it is invisible to
single-threaded code. Rather than forbidding it, the JMM specifies exactly which reorderings are
observable and defines synchronisation actions that create **happens-before** edges. The design gives
you a small vocabulary — `volatile`, monitors, `final`, thread start/join, atomics — that you compose
to get the guarantees you need, and pays nothing for code that does not use it. ART implements the
same model, so everything here applies unchanged on Android.

### 5 · 🏗️ How it works internally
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
  [03 · Coroutines & Flow](03-coroutines-and-flow.md). 🧪 The stdlib has its own
  `kotlin.concurrent.atomics` package since Kotlin 2.1; in 2.5.0 it is still experimental.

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
- Coroutines do not remove data races. `Dispatchers.Default` is a *pool*, so two coroutines on it run
  in parallel. Keeping the data on one thread, or on a dispatcher limited to one task at a time, does
  remove them — for steps that do not suspend. An update that suspends halfway can still be
  interleaved with another, and needs a `Mutex` or a redesign.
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
| Shared mutable app state in coroutine code | `StateFlow` / `MutableStateFlow.update { }`, or confine to one thread | Ad-hoc locks scattered across suspend functions |
| Compound map update | `ConcurrentHashMap.compute`/`merge`/`computeIfAbsent` | `get` then `put` |
| Per-request context on pooled threads | Coroutine context elements | `ThreadLocal` without `remove()` |
| Multiplatform atomics | `kotlinx.atomicfu` | `java.util.concurrent.atomic` in `commonMain` |

### 10 · 🔍 How to observe it
- **Stress test in a release build**: N threads × 100 000 iterations against the shared structure,
  asserting the invariant at the end. Run it in CI. One passing run proves nothing; a failing run
  proves everything.
- **ANR traces** (in the Play Console, or in the `anr` folder of an `adb bugreport` archive) show `waiting to lock <0x…> held by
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

The last topic steps back from single calls and looks at what the library adds to your app as a whole.

---

## Kotlin stdlib's hidden costs on Android

[Chapter 01](01-kotlin-language-deep-dive.md#android-specific-kotlin-costs) added up what language features cost. This topic does the same for the library, and ends with how to measure it, because most worries about the size of Kotlin come from measuring the wrong build.

The one number to know: a debug APK contains the whole library, and a release APK contains only the parts your app reaches, because R8 deletes the rest.

### 1 · In one line
**The library is large, your app uses a small part, and R8 removes the rest. Measure the release
build, avoid `kotlin-reflect`, and keep inline functions short.**

### 2 · The problem it solves
On the JVM, "one more library" costs disk. On Android it costs **APK size, dex method references,
class-loading time at startup, and memory for the loaded classes** — on devices with 2 GB of RAM and
slow storage. The historical 65 536 method-reference limit per dex file made this visceral; multidex
solved the hard limit but not the cost. Understanding what the stdlib actually contributes lets you
argue from numbers instead of folklore.

### 3 · Example
```kotlin
// ⚠️ Inline with no lambda: the compiler warns — you get code duplication and no benefit.
inline fun rupees(paise: Long): String = "₹${paise / 100}"   // 🔴 drop `inline`

// ✅ Inline earns its keep when it removes a lambda allocation (and enables reified).
inline fun <T> measured(tag: String, block: () -> T): T {
    val start = System.nanoTime()
    return try { block() } finally { Log.d(tag, "${(System.nanoTime() - start) / 1_000_000}ms") }
}
// ⚠️ …but if `measured` is 40 lines and called from 200 sites, that's 200 copies.
//    Keep inline bodies small and put the bulk in a function that is not inline. A public
//    inline function may not call a private one, so that function needs @PublishedApi internal.
inline fun <T> measuredSmall(tag: String, block: () -> T): T {
    val start = System.nanoTime()
    return try { block() } finally { reportDuration(tag, start) }
}
@PublishedApi internal fun reportDuration(tag: String, start: Long) { /* the long part */ }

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
# gradle.properties — the default since AGP 8.0; make sure nobody has set it to false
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

### 4 · Why it was designed this way
Kotlin deliberately pushes work to compile time — inlining lambdas to avoid allocation, generating
`equals`/`hashCode`/`copy` for data classes, synthesising null checks, boxing bridges, and
`DefaultImpls` for interface defaults. Each of these trades **code size** for **runtime speed and
safety**, which is the right trade only because R8 exists to delete whatever you did not use. The
whole toolchain is designed as a pair: a generous, generative front end and an aggressive
whole-program shrinker at the back. Judging Kotlin's cost without running R8 measures the wrong half.

### 5 · 🏗️ How it works internally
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
  and lambdas passed to functions that are not inline (a small class each in debug builds; R8 merges
  many of them).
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

### 6 · ⚠️ Caveats & gotchas
- **Never judge size or method count from a debug build.** Debug is unminified and unshrunk, so its
  numbers say little about what users download.
- Over-broad `-keep` rules can keep most of a library in the app. Audit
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

## Exercises

Try each before opening the answer.

**1. Report the day.** Given `data class Sale(val item: String, val price: Int, val table: Int)`, write one function that returns the names of the items sold at least twice, most often sold first.

<details>
<summary>Answer</summary>

```kotlin
data class Sale(val item: String, val price: Int, val table: Int)

fun popular(sales: List<Sale>): List<String> =
    sales.groupingBy { it.item }
        .eachCount()
        .filterValues { it >= 2 }
        .entries
        .sortedByDescending { it.value }
        .map { it.key }

fun main() {
    val sales = listOf("tea", "samosa", "tea", "thali", "samosa", "tea")
        .map { Sale(it, price = 20, table = 1) }
    println(popular(sales))
    println(popular(emptyList()))
}
```

```text
[tea, samosa]
[]
```

`groupingBy { }.eachCount()` counts without first building a list for each item, which `groupBy { }.mapValues { it.value.size }` would do. Test the empty list every time: it is what a new user has.

</details>

**2. Find the bug.** This cache never returns anything. Why, and what would you change?

```kotlin
data class PhotoKey(val digest: ByteArray, val size: Int)
val cache = HashMap<PhotoKey, String>()
```

<details>
<summary>Answer</summary>

The generated `equals` compares the arrays with `==`, which asks whether they are the same array object. A key built later from the same bytes has the same hash code and prints the same text, and is still not equal, so the lookup fails. Use a key whose parts compare by content: turn the digest into a `String` with `digest.toHexString()`, or use Okio's `ByteString`. If you must keep the array, override `equals` with `contentEquals` and `hashCode` with `contentHashCode`.

</details>

**3. Split a bill fairly.** ₹100 is shared by 3 people. Write a function that works in paise, loses nothing, and gives any extra paise to the first people. Why not `100.0 / 3`?

<details>
<summary>Answer</summary>

```kotlin
fun split(totalPaise: Long, people: Int): List<Long> {
    require(totalPaise >= 0) { "total was $totalPaise" }
    require(people > 0) { "people was $people" }
    val share = totalPaise / people
    val extra = (totalPaise % people).toInt()
    return List(people) { i -> if (i < extra) share + 1 else share }
}

fun main() {
    val shares = split(100_00, 3)
    println(shares)
    println(shares.sum())
}
```

```text
[3334, 3333, 3333]
10000
```

₹100 is 10,000 paise. 10,000 divided by 3 is 3,333 with 1 left over, and the first person pays it. With `100.0 / 3`, each person sees ₹33.33, and three times that is ₹99.99: one paisa has vanished from the accounts.

</details>

**4. Choose the clock.** For each, name the clock or type: (a) a "resend code" button that is disabled for 60 seconds, (b) "last synced" shown to the user, (c) a hint that appears half a second after the screen opens, (d) a birthday, (e) measuring how long a function takes.

<details>
<summary>Answer</summary>

(a) `SystemClock.elapsedRealtime()`: it cannot be cheated by changing the time and it counts during sleep. The server must enforce the limit too. (b) An `Instant`, stored in UTC and shown in the user's time zone. (c) A coroutine `delay` or `Handler.postDelayed`. (d) `LocalDate`: an `Instant` would change the day for someone in another time zone. (e) `measureTime { }`, repeated many times if the function is fast.

</details>

**5. Repair the formatter.** `fun price(paise: Long) = "₹${paise / 100}.${paise % 100}"` prints ₹5.5 for 505 paise. Fix it. Then say why you would still not use it to show prices to users.

<details>
<summary>Answer</summary>

505 paise is ₹5 and 5 paise, so the second part must always have two digits:

```kotlin
fun price(paise: Long): String {
    require(paise >= 0) { "paise was $paise" }
    return "₹${paise / 100}.${(paise % 100).toString().padStart(2, '0')}"
}

fun main() {
    println(price(505))
    println(price(12_345_678))
}
```

```text
₹5.05
₹123456.78
```

An Indian reader expects ₹1,23,456.78, a German reader a comma before the decimals. On Android, `NumberFormat.getCurrencyInstance(locale)` knows these rules. (Desktop Java, which the playground and plain unit tests use, groups Indian amounts in threes: ₹123,456.78. So do not be surprised if a test disagrees with the phone.) The locale decides how the number looks; set the currency and its number of decimals separately, as in the `Money` example, or a reader in Japan sees your rupees as yen. Keep the hand-written version for logs and files that a program will read.

</details>

**6. (Part 3) Sequence or list?** For each, choose and give the reason: (a) 12 tabs, `map` then `filter`; (b) a 200 MB log file, counting lines that contain "ERROR"; (c) 50,000 contacts, `map { }.sortedBy { }.first()`.

<details>
<summary>Answer</summary>

(a) A list. The two temporary lists are tiny, and a sequence adds a wrapper object and indirect calls for every step. (b) A sequence, through `File.useLines { }`, so that only one line is in memory at a time. (c) Neither helps. `sortedBy` has to see every element, so a sequence would collect them all as well. You do not need sorting to find the smallest: use `minByOrNull { }`, which makes one pass and keeps one element.

</details>

---

## Precise definitions

Many bugs in this chapter come from using one of these words when another is meant.

**Read-only.** You cannot change the object *through this reference*. `List` has no `add`. Whoever holds the same object as a `MutableList` still can.

**Immutable.** Nobody can change the object after it is created. Most lists you meet are not immutable, including the result of `listOf(a, b, c)`, whose slots can still be replaced after a cast.

**Structurally frozen.** The size and slots cannot change, but the objects inside may have `var` properties of their own. The result of `buildList { }` is like this.

**Persistent.** Immutable, with a cheap way to make a changed copy that shares the unchanged parts with the original. It does not mean "saved to disk".

**Stable.** Compose's word for a type whose `equals` it can trust, and whose changes it is told about. It is a promise to the compiler, while immutability is a fact about the object.

**Atomic.** Happening as a single step that no other thread can see half done. `n++` is not atomic, even when `n` is `@Volatile`.

**Visibility.** Whether a value written by one thread is guaranteed to be seen by another. It needs a *happens-before* edge, a link in the memory model such as releasing and then taking the same lock.

**Thread-safe.** Correct however many threads use it at once. `ConcurrentHashMap` is thread-safe as a map; the objects you store in it are your responsibility.

**Reentrant.** Describes a lock that the thread already holding it can take again. Java's `synchronized` is reentrant. The coroutine `Mutex` is not, so taking it twice waits forever.

**Monotonic.** Describes a clock that never goes backwards. It may still pause: Android's `uptimeMillis` is monotonic and stops during deep sleep.

**Hot path.** Code that runs so often that small costs add up: drawing a frame, binding a list row, parsing a large file.

**Churn.** Creating and discarding many objects quickly. It keeps the garbage collector busy. A **leak** is the opposite problem: objects that are never released.

**Big-O.** A way to say how work grows with the number of elements n. O(1) stays the same, O(log n) grows by one step each time n doubles, O(n) grows in proportion, and O(n²) grows four times when n doubles. *Amortised* O(1) means that an occasional expensive step is paid for by many cheap ones.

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
- **Where they lose:** On small collections and short chains. Each intermediate operation wraps the previous one in another `Sequence` object with its own `Iterator`, so every element crosses several virtual `hasNext`/`next` calls. Those call sites become **megamorphic** (many receiver types), which defeats inline caching, and the lambdas are real objects, because sequence operators cannot be `inline` the way `Iterable.map { }` is.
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

**9. Why is `assert` a poor choice on Android?**
- **It is on where you do not need it:** ART itself never enables assertions. With current tools the build switches them on in debuggable builds and off in release, so a broken invariant stops the developer and passes silently for users. Second, `assert(condition)` takes the condition as an ordinary `Boolean` argument, so in release the condition may still be evaluated and thrown away; only the *message* is a lambda.
- **What to use instead:** Anything worth enforcing should be `check` (this object's state, `IllegalStateException`) or `require` (the caller's arguments, `IllegalArgumentException`).

**10. Your app supports `minSdk` 23 and uses `java.time`. What actually makes that work, and what should you test?**
- **How desugaring works:** During dexing, D8/R8 **retargets** your `java.time.*` references to bundled **`j$.time.*`** implementations shipped inside the APK, and inserts conversions where values cross into platform APIs that expect the real types on API 26+.
- **What to test on a pre-26 device:** Locale-sensitive formatting for non-Latin locales (some locale categories differ from the platform's CLDR data), non-ISO chronologies (Hijri/Japanese/Buddhist formatting is incomplete), historical `ZoneRules` (pre-1970 transitions may be missing), and future DST projection (`nextTransition` / transition-rule lists can come back empty). Also check the release APK size — the backport is real dex.

**11. Why does Compose care about `PersistentList`, and what exactly does strong skipping change?**
- **Instance vs value comparison:** Since Kotlin 2.0.20 strong skipping is on by default, so all restartable composables become skippable and the question is no longer *whether* a composable can skip but *how its parameters are compared*. Unstable parameters are compared by **instance equality (`===`)**, stable ones by **`Object.equals()`**.
- **Why `PersistentList` wins:** A `List` is unstable, so a freshly-built-but-equal list is a different instance and forces recomposition. `PersistentList` is on the compiler's list of stable types, so it is compared by value — and its structural sharing makes "unchanged" versions genuinely identical anyway. Thus persistent collections **restore value comparison and stability**, not just "enable skipping".

**12. When are `ArrayMap`/`SparseArray` actually the right choice, and when are they a cargo cult?**
- **The trade-off:** They win at small sizes because they avoid `HashMap`'s per-entry `Node` allocation and, for `SparseArray`, the autoboxing of `Integer` keys — two parallel arrays plus binary search instead. The trade is O(log n) lookup and O(n) insertion in the middle, so as `n` grows the constant-factor saving is overtaken by the algorithmic one ("hundreds of entries at most", measured on device).
- **Modern caveats:** Current AndroidX `SimpleArrayMap`/`ArrayMap` no longer keep the old small-array caches older articles describe, and AndroidX now recommends `MutableScatterMap` for general-purpose performance work. Using `ArrayMap` for a 10 000-entry cache because "it's the Android one" is the cargo cult.

**13. Why must you never persist a `hashCode()`?**
- **Process-scoped contract:** `Object.hashCode()`'s default is identity-based and varies per process. Even for value types the contract only requires consistency *within* a single execution — `String.hashCode` happens to be specified, but nothing else is, and library implementations change between versions.
- **The production failure:** Persisting a hash as a cache key, a dedup key, or a database ID produces a store that silently misses or collides after an app update or a process restart. If you need a stable digest, choose one explicitly (SHA-256 over a defined serialisation) and version it.

**14. `runCatching` swallowed a coroutine cancellation and your ViewModel hung. What happened?**
- **The mechanism:** `runCatching` catches `Throwable`, and coroutine cancellation is delivered as a `CancellationException` — a `Throwable`. The job stays cancelled, but its code runs on until the next suspension point throws again. A single swallowed cancellation therefore shows a false error. A **hang** needs a loop: `while (true) { runCatching { poll() } }` catches every new cancellation and never ends, so whoever waits for that job, through `join()`, `await()` or the parent scope, waits forever.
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
- 🔴 **Never rely on `assert` to protect users.** It is off in release builds. Use `check` / `require`.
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
- 🔴 **Never use Java's `toLowerCase()`, or `String.format`, without a locale for text a program will
  read.** Kotlin's `lowercase()` is safe; pass `Locale.ROOT` to the others.
- 🔴 **Never use `==` on a `data class` containing an array** unless you wrote its `equals` and
  `hashCode`. Prefer a `List` or a `ByteString`.
- 🔴 **Never judge APK size or method count from a debug build.** Measure a minified release.
- 🟠 **Hoist collection pipelines out of `onBind`/`onDraw`/recomposition.** Each stage allocates a
  list per call.
- 🟠 **Reach for `asSequence()` when the chain is long, the collection is large, or a terminal
  short-circuits** — and measure rather than applying it by reflex to small lists.
- 🟠 **Prefer `ArrayMap`/`SparseArray` for small, hot, integer-keyed maps**; measure before assuming,
  and consider `MutableScatterMap` for general performance work.
- 🟠 **Consider `ImmutableList` for short lists passed to composables**, so they are compared by
  value under strong skipping. For long lists, measure first.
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
- 🟠 **Keep `inline` function bodies small** and delegate the bulk to a non-inline function
  (`@PublishedApi internal` if the inline one is public).
- 🟠 **Avoid `kotlin-reflect`**; prefer KSP code generation or `reified` + `::class.java`.
- 🟠 **Use `entries` instead of `values()`** for enums in loops.
- 🟠 **Enable StrictMode in debug** with `detectLeakedClosableObjects()` and `penaltyDeath()`.

---

## Where you are now

After Parts 1 and 2 you can choose the right collection and operator, compare and format text and money correctly, pick a clock and a date type on purpose, and read files without leaking them. That covers most of the non-visual code in an app.

After Part 3 you can explain why a scrolling list creates garbage, decide with a measurement whether a sequence or a primitive array would help, publish state that cannot change under its reader, and argue about shared data from the memory model instead of from luck.

Next is chapter 03, Coroutines & Flow. Reading files and calling servers takes time, and everything here did it by making the caller wait. The next chapter shows how to wait without freezing the screen.

---

**Previous:** [01 · Kotlin Language Deep Dive ←](01-kotlin-language-deep-dive.md) · **Index:** [README](README.md) · **Next:** [03 · Coroutines & Flow →](03-coroutines-and-flow.md)
