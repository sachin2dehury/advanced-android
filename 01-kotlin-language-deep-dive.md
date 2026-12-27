# 01 · Kotlin Language Deep Dive

> Kotlin is the language your app is written in. This chapter teaches it from the first line, then shows the code the compiler writes on your behalf, because that hidden code explains most surprising crashes, wasted memory and broken library upgrades.

You need no Kotlin to begin, only some experience of programming in any language. The chapter has four parts, and each part needs only the ones before it.

1. **Everyday Kotlin:** [your first programs](#-beginner-mental-model--60-second-intuition) · [Classes and interfaces](#classes-interfaces-and-visibility) · [Null safety](#null-safety-and-platform-types) · [Properties](#properties-and-fields) · [data class](#data-class-and-data-object) · [sealed and enum](#sealed-class-vs-sealed-interface-vs-enum) · [object](#object-and-companion-object) · [Extensions](#extension-functions-and-properties) · [Lambdas](#function-types-sam-conversion-fun-interface-and-invoke) · [Scope functions](#scope-functions) · [Exceptions](#exceptions-result-and-runcatching)
2. **Reusable code and the type system:** [Operators](#operator-overloading-and-conventions) · [Any, Unit, Nothing](#type-system-any-unit-nothing) · [Generics](#generics-variance-star-projection-erasure-and-reified) · [Delegation](#delegation)
3. **What the compiler writes:** [Compilation](#compilation-model-k2fir-ir-bytecode-ksp2-and-kapt) · [inline](#inline-noinline-crossinline-and-reified) · [value class](#value-class-and-jvminline-boxing-rules) · [Contracts](#contracts) · [Annotations](#annotations-and-use-site-targets) · [Reflection](#reflection)
4. **Boundaries and cost:** [Java interop](#java-interop) · [Context parameters](#context-parameters) · [Explicit API mode](#explicit-api-mode) · [Android costs](#android-specific-kotlin-costs)

For practice and lookup: [Exercises](#exercises) · [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading, do Part 1 only**, and in each topic read the opening, the example and the caveats. Skip the sections headed "How it works internally"; they use bytecode, which Part 3 introduces. Then go on to [chapter 02](02-kotlin-stdlib-and-apis.md). Return for Part 2 when you start writing code that other people reuse, and for Parts 3 and 4 when you need to explain a crash, a build failure or a slow start.

A code block that contains `fun main()` is a complete program. Paste it into <https://play.kotlinlang.org> and press Run; the block below it shows what it prints. Those programs were compiled and run with Kotlin 2.5.0, the stable release as of December 2026. Longer Android fragments show only the relevant lines and assume the usual imports.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### Values, variables and functions

Asha orders two teas at ₹20 and a samosa at ₹25. This program works out her bill.

```kotlin
fun main() {
    val customer = "Asha"
    var total = 0
    total = total + 2 * 20
    total += 25
    println("$customer owes ₹$total")
}
```

```text
Asha owes ₹65
```

`fun` declares a **function**, a named piece of code. `main` is the one the computer runs first. `val` gives a value a name that cannot be pointed at anything else later; `var` allows it to change. Use `val` until you need `var`, because a name that never changes is easier to reason about. `$customer` inside a string is replaced by the value.

Every value has a **type**, which says what it is and what you can do with it. `"Asha"` is a `String` (text) and `0` is an `Int` (a whole number). Kotlin worked both out from the right-hand side, which is called **type inference**. You could write `var total: Int = 0` and it would mean the same. Either way the type is fixed: `total = "sixty"` will not compile.

To reuse the calculation, give it inputs and a result:

```kotlin
fun bill(price: Int, count: Int = 1, discountPercent: Int = 0): Int {
    val full = price * count
    return full - full * discountPercent / 100
}

fun main() {
    println(bill(25))
    println(bill(20, 2))
    println(bill(price = 20, count = 5, discountPercent = 10))
}
```

```text
25
40
90
```

`price: Int` is a **parameter**, and the `: Int` after the brackets is the type the function returns. `count: Int = 1` has a **default**, so a caller may leave it out. Naming the arguments, as in the last call, saves the reader from guessing what `20, 5, 10` means. When the body is a single expression you can write it after `=`:

```kotlin
fun double(x: Int) = x * 2
```

A function that returns nothing useful, such as `main`, has the return type `Unit`, which you may leave out.

### Decisions

`if` and `when` choose between branches. Both are **expressions**: they produce a value you can store.

```kotlin
fun deliveryFee(total: Int, isMember: Boolean): Int = when {
    isMember -> 0
    total >= 200 -> 10
    else -> 30
}

fun main() {
    println(deliveryFee(total = 65, isMember = false))
    println(deliveryFee(total = 250, isMember = false))
    val label = if (deliveryFee(65, true) == 0) "Free delivery" else "Paid delivery"
    println(label)
}
```

```text
30
10
Free delivery
```

`when` tries its branches from the top and takes the first that is true. `Boolean` is a type with two values, `true` and `false`. `==` asks "are these equal?", while a single `=` stores a value.

### Lists and loops

```kotlin
fun main() {
    val items = listOf("tea", "samosa", "tea")
    println(items.size)
    println(items[0])
    for (item in items) {
        println("- $item")
    }
    for (i in 1..3) print(i)
}
```

```text
3
tea
- tea
- samosa
- tea
123
```

`listOf` makes a list. Positions start at 0, so the last of three items is `items[2]`, and `items[3]` stops the program with an `IndexOutOfBoundsException`. An **exception** is Kotlin's way of saying "I cannot continue from here"; if no code handles it, an Android app closes with a crash. `for` runs its body once per element, and `1..3` is the range 1, 2, 3.

### Your own types

An item on the menu has a name and a price that belong together. A **class** describes such a type, and each value you create from it is an **object**.

```kotlin
data class Item(val name: String, val price: Int)

fun main() {
    val tea = Item("tea", 20)
    val dearerTea = tea.copy(price = 22)
    println(tea)
    println(dearerTea.price)
    println(tea == Item("tea", 20))
}
```

```text
Item(name=tea, price=20)
22
true
```

`Item("tea", 20)` calls the class's **constructor**, the function that builds an object. `name` and `price` are its **properties**. The word `data` asks the compiler to write some useful functions for you: readable printing, comparison by content and `copy`. [A later section](#data-class-and-data-object) looks at each of them.

### When a value may be missing

Not every order has a discount code. In many languages any variable can hold `null`, meaning "nothing here", and using it by mistake crashes the program. Kotlin makes the possibility part of the type: `String` is never null, `String?` may be.

```kotlin
fun describe(code: String?): String {
    if (code == null) return "No code"
    return "Code has ${code.length} letters"
}

fun main() {
    println(describe("DIWALI"))
    println(describe(null))
    val typed: String? = null
    println(typed?.length)
    println(typed?.length ?: 0)
}
```

```text
Code has 6 letters
No code
null
0
```

Writing `code.length` before the null check would be a compile error. After the check, the compiler knows `code` holds text and lets you use it as a plain `String`; this is a **smart cast**. `?.` means "do this unless it is null, in which case give null". `?:` supplies a replacement when the left side is null.

### Passing behaviour to a function

You often want to say "keep the items that satisfy *this* condition". The condition is itself a small function, written in braces and handed over like any other value. That is a **lambda**.

```kotlin
data class Item(val name: String, val price: Int)

fun main() {
    val menu = listOf(Item("tea", 20), Item("samosa", 25), Item("thali", 120))
    val cheap = menu.filter { item -> item.price < 50 }
    println(cheap.map { it.name })
    println(menu.sumOf { it.price })
}
```

```text
[tea, samosa]
165
```

`filter` calls the lambda once for every item and keeps those for which it returns `true`. `map` builds a new list from the results. When a lambda has one parameter you can leave out its name and call it `it`.

### Checking and converting types

`is` asks what kind of value you have, and a successful check smart-casts it. `as` insists on a type and throws a `ClassCastException` if it is wrong; `as?` gives `null` instead.

```kotlin
fun size(value: Any): Int = when (value) {
    is String -> value.length
    is List<*> -> value.size
    is Int if value > 1000 -> 1000
    is Int -> value
    else -> 0
}

fun main() {
    println(size("chai"))
    println(size(listOf(1, 2, 3)))
    println(size(5000))
    println((42 as Any) as? String)
}
```

```text
4
3
1000
null
```

`Any` is the type every non-null value belongs to. The extra condition after `if` in a `when` branch is a **guard**. `List<*>` means "a list of something"; [Generics](#generics-variance-star-projection-erasure-and-reified) explains why you cannot ask for `List<String>` here.

### The code you do not see

A computer cannot run Kotlin text. The **compiler** translates it into **bytecode**, simple instructions stored in `.class` files. On an ordinary computer a program called the Java Virtual Machine (JVM) runs those. Android uses its own format, **dex**, and its own runtime, **ART**, so the build converts bytecode to dex once more. Bytecode has classes, fields and functions (it calls them **methods**), but no `data`, no default arguments and no `String?`. The compiler has to build those out of plainer parts.

Here is `bill(25)` again, as the Java code you would have to write by hand:

```java
public static int bill(int price, int count, int discountPercent) { … }

// called when some arguments are missing; one bit of `mask` per missing argument
public static int bill$default(int price, int count, int discountPercent, int mask, Object marker) {
    if ((mask & 2) != 0) count = 1;
    if ((mask & 4) != 0) discountPercent = 0;
    return bill(price, count, discountPercent);
}

bill$default(25, 0, 0, 6, null);   // your call bill(25)
```

Each parameter has a number of its own in `mask`: 1 for the first, 2 for the second, 4 for the third. You left out the second and third, so the compiler passes 2 + 4 = 6. The test `(mask & 2) != 0` asks whether the 2 is part of that sum.

You wrote one function and got two. Nobody needs to know that to use a default argument. It matters when you ask why Java code cannot see your default, why an app has more methods than you wrote, or why an old library call fails after an upgrade. The "How it works internally" sections answer that kind of question.

You can look for yourself. In Android Studio open a Kotlin file, choose **Tools ▸ Kotlin ▸ Show Kotlin Bytecode**, then press **Decompile**. The result is Java that does the same work. Treat it as a teaching view: a release build changes the code again before it ships.

### What to carry forward

Everything after this adds detail to these eight ideas: functions, `val` and `var`, expressions, lists, classes, nullable types, lambdas and generated code. If one of them is still unclear, change its program and run it again before going on. Next come classes in full, since almost every later topic is a special kind of class.

---

## Classes, interfaces and visibility

The tea stall now takes cards as well as cash. Both can "pay", but they do it differently, and a card has a balance that nobody outside should change directly.

```kotlin
interface PaymentMethod {
    val label: String
    fun pay(amount: Int): Boolean
}

class Cash : PaymentMethod {
    override val label = "Cash"
    override fun pay(amount: Int) = true
}

class Card(private val lastFour: String, private var balance: Int) : PaymentMethod {
    init {
        require(lastFour.length == 4 && lastFour.all { it in '0'..'9' }) { "Need 4 digits" }
        require(balance >= 0) { "Balance was $balance" }
    }

    override val label: String get() = "Card ending $lastFour"

    override fun pay(amount: Int): Boolean {
        require(amount > 0) { "Amount was $amount" }
        if (amount > balance) return false
        balance -= amount
        return true
    }
}

fun checkout(method: PaymentMethod, amount: Int) {
    val result = if (method.pay(amount)) "paid" else "declined"
    println("${method.label}: $result ₹$amount")
}

fun main() {
    val card = Card("4242", balance = 100)
    checkout(Cash(), 65)
    checkout(card, 65)
    checkout(card, 65)
}
```

```text
Cash: paid ₹65
Card ending 4242: paid ₹65
Card ending 4242: declined ₹65
```

`init` holds code that runs when an object is created. `require` stops with an exception if its condition is false. Together they mean that a card with letters in its number, or a negative balance, cannot exist.

### 1 · In one line
**A class bundles data with the functions that keep it valid; an interface names what a type can do, so callers can depend on the ability instead of on one particular class.**

### 2 · The problem it solves
`checkout` was written once and works with any payment method, including ones added next year. It knows only the **interface** `PaymentMethod`, a list of members that a class promises to provide. A class makes that promise after a colon and marks each member with `override`.

`balance` is `private`, so only code inside `Card` can touch it. The rule "never spend more than the balance" therefore lives in one place. If any screen could write `card.balance = -500`, every screen would have to know the rule.

### 3 · Example
A class can also build on another class. That is **inheritance**, and in Kotlin the author has to allow it with `open` or `abstract`:

```kotlin
abstract class Screen(val title: String) {
    fun show() {                       // same for every screen
        println("== $title ==")
        body()
    }
    protected abstract fun body()      // each screen must supply this
    protected open fun footer() {}     // each screen may replace this
}

class CartScreen(private val itemCount: Int) : Screen("Cart") {
    override fun body() = println("$itemCount items")
}

fun main() {
    CartScreen(3).show()
}
```

```text
== Cart ==
3 items
```

An `abstract` class cannot be created directly, because part of it is missing. Android uses the same shape: you extend `ViewModel` or `Activity`, and the framework calls the functions you override.

### 4 · Why it was designed this way
In Java every class can be extended unless you forbid it. That sounds generous until you change a base class and break a subclass you have never seen. This is called the fragile base class problem. Kotlin turned the default round: classes and functions are **final**, meaning they cannot be extended or overridden, until you write `open`. Allowing inheritance is then a decision someone made and can support.

Kotlin's visibility default went the other way. A declaration is `public` unless you say otherwise, which suits an app and is risky in a library. [Explicit API mode](#explicit-api-mode) deals with that.

| Modifier | Who can use it |
|---|---|
| `private` | The same class, or the same file for a top-level declaration |
| `protected` | The class and its subclasses |
| `internal` | The same **module**, meaning one set of files compiled together, such as `:app` |
| `public` (default) | Everyone |

### 5 · 🏗️ How it works internally
- Creating an object runs property initialisers and `init` blocks **from top to bottom**, in the order they appear in the file. A superclass finishes its own initialisation before the subclass starts.
- A call to an overridable function is a **virtual call**: the runtime looks up the actual class of the object and picks its version. That lookup is why `checkout` prints different labels for `Cash` and `Card`. A call to a final function needs no lookup.
- An interface may contain function bodies. They are compiled as JVM **default methods**, and may use other members of the interface, but an interface cannot store state: it has no fields.
- A class nested inside another is independent by default. Marked `inner`, it keeps a hidden reference to the outer object. On Android that hidden reference can keep a closed screen in memory.

### 6 · ⚠️ Caveats & gotchas
**Do not call an overridable function from a constructor or `init` block.** The subclass has not been initialised yet:

```kotlin
open class Base {
    init { describe() }
    open fun describe() = println("base")
}

class Child : Base() {
    private val name: String = "child"
    override fun describe() = println("name is $name")
}

fun main() {
    Child()
}
```

```text
name is null
```

`Base` runs first and calls the override in `Child`, whose `name` has not been assigned. The type says `String`, and the value is still null. In a custom Android `View` this appears as a crash in a function that the superclass constructor happened to call.

- `private` in a top-level declaration means private to the *file*, so two files can each have their own `private fun format()`.
- `protected` members are visible to Java code in the same package as well, because that is what the JVM's `protected` means.

### 7 · 🧠 Misconceptions
- *"Inheritance is the main way to reuse code."* It ties two classes together for good. If you only want the behaviour, keep the other object in a property and call it, which is **composition**. [Delegation](#delegation) makes that short.
- *"An interface is an abstract class without code."* It may have code. What it cannot have is stored state or a constructor, and a class may implement many interfaces but extend only one class.

### 8 · ✅❌ Pros & cons
| Choice | ✅ Gives you | ❌ Costs you |
|---|---|---|
| Interface | Several implementations, easy test doubles | One more type to read past; pointless with a single implementation nobody replaces |
| Abstract class | Shared state and a fixed sequence of steps | Uses up the only superclass; base changes reach every child |
| Final class | You can change the inside freely | Callers cannot adapt it by subclassing |

### 9 · 🎯 When to use / avoid
Start with a final class and `private` state. Add an interface when a second implementation exists or when a test needs to replace the real one, for example a fake network. Reach for inheritance when a framework demands it, or when the subclasses really are special cases of the parent and you control all of them. If you catch yourself overriding a function just to switch it off, the hierarchy is wrong.

### 10 · 🔍 How to observe it
In Android Studio, the gutter icon beside a member lists its overrides, and **Navigate ▸ Type Hierarchy** shows who extends a class. To see initialisation order, put a `println` in each `init` block and property initialiser and run it once.

### 11 · 📚 References
- <https://kotlinlang.org/docs/classes.html>
- <https://kotlinlang.org/docs/inheritance.html>
- <https://kotlinlang.org/docs/interfaces.html>
- <https://kotlinlang.org/docs/visibility-modifiers.html>

---

## Null safety and platform types

You already have the core: `String` cannot be null, `String?` can, and the compiler makes you deal with the difference. This section covers the biggest gap in that protection, which is values that come from Java code. (Smaller gaps are listed under the caveats.)

Suppose an old Java class in your app has this method:

```java
public class LegacySession {
    public String getUserId() { return null; }   // nobody is logged in
}
```

Java's `String` does not say whether null is possible, so Kotlin cannot know. It lets you choose:

```kotlin
val a: String? = LegacySession().userId   // cautious: you must handle null
val b: String = LegacySession().userId    // trusting: compiles, then crashes here
```

The second line throws `NullPointerException: getUserId(...) must not be null`. The rest of this section is about where such values enter your code and how to stop them at the door.

### 1 · In one line
**The compiler tracks which values may be null and makes you handle them. For values that come
from Java it often does not know, so you must decide, and a wrong decision crashes at run time.**

### 2 · The problem it solves
NPE was the dominant Android crash class in the Java era, and the root cause was that
`String` and "String or null" were the same type. Every defensive `if (x != null)` was
untyped convention. `@Nullable`/`@NonNull` annotations helped tooling but were advisory —
nothing stopped you compiling code that ignored them.

### 3 · Example

```kotlin
// ── BROKEN: an unannotated Java value assigned to a non-null type ─────────
class ProfileHeader(session: LegacySession) {
    // getUserId() is String! — neither "may be null" nor "never null".
    // The compiler will NOT warn here.
    val userId: String = session.userId
    // Crashes at *construction* with "getUserId(...) must not be null". The message
    // names the method, not the real cause: the screen opened before login.
}

// ── FIXED: decide at the boundary, once, and say what went wrong ──────────
class ProfileHeaderFixed(session: LegacySession, intent: Intent) {
    val userId: String = requireNotNull(session.userId) {
        "Profile opened without a logged-in user: check the caller"
    }
    // Android annotates this one, so Kotlin already sees String? and
    // `val referrer: String = …` would not compile. Optional data stays optional.
    val referrer: String? = intent.getStringExtra("referrer")
}

// ── The three "assert non-null" tools are NOT interchangeable ─────────────
fun render(state: UiState?, cached: User?) {
    val forcedState = state!!             // NullPointerException, no message. 🔺
    val fallbackUser = cached ?: User.ANONYMOUS // recover — no throw at all. 🟢
    val verifiedUser = requireNotNull(cached) { // IllegalArgumentException + your message. 🟢
        "cached user must be primed before render()"
    }
    val checkedUser = checkNotNull(cached) // IllegalStateException — for *our own* invariants
}
```

**Which to reach for:** `?:` when a fallback exists · `requireNotNull` when the *caller*
broke a contract (→ `IllegalArgumentException`) · `checkNotNull` when *we* broke our own
state invariant (→ `IllegalStateException`) · `!!` essentially never in shipped code,
because it produces the one exception type with no diagnostic message.

### 4 · Why it was designed this way
Kotlin had to interoperate with a null-unsafe language *without* forcing every Java call to
return `T?`. If `findViewById` returned `View?`, idiomatic interop code would drown in `?.`
and `!!`. The platform type `T!` is the deliberate compromise: **the compiler declines to
have an opinion and transfers the decision to you**, once, at the boundary. To stop that
decision from silently rotting, the compiler injects runtime checks on the Kotlin side of
public APIs so a violation fails *at the boundary* rather than three frames deeper.

### 5 · 🏗️ How it works internally
- Every **public, protected or internal** function with non-null reference parameters starts
  with `Intrinsics.checkNotNullParameter(param, "param")`. (`internal` functions are public in
  the bytecode, so they get the check too.) Private functions have none, because only Kotlin code
  in the same class or file can call them. This is why a Java caller passing `null` gets an NPE
  *at method entry*, naming the parameter.
- Assigning a platform expression to a declared non-null type emits
  `Intrinsics.checkNotNullExpressionValue(value, "expr")`. Same idea, expression side.
- `!!` compiles to `Intrinsics.checkNotNull(value)` — an explicit, self-inflicted version of
  the same check.
- **Platform types are not denotable.** You cannot write `String!` yourself; the compiler
  only infers it. Assign it to `String` or `String?` and the platform-ness disappears.
- **Nullability enhancement:** when a Java declaration carries a recognised nullability
  annotation (`androidx.annotation.Nullable/NonNull`, JSpecify's `@NullMarked`, JSR-305,
  Jetbrains' `@Nullable`), Kotlin *upgrades* the platform type to a real `T` or `T?` and
  enforces it. Kotlin also honours `@NullMarked` at package/module level, which flips the
  default for a whole Java library. This is why some Java APIs feel null-safe and others do not.
- **Generics escape the checks.** `List<String>` from Java is `(Mutable)List<String!>!`. The
  compiler cannot insert a check per element, so a Java-supplied list containing `null`
  crashes at the first element dereference — far from the boundary.
- Cost: each check is a null compare plus a rarely-taken throw path. It is nearly free
  individually, and JIT/R8 remove many of them, but in a per-frame API called thousands of
  times it is measurable — which is why `kotlin.jvm.internal` checks can be disabled with
  `-Xno-param-assertions` / `-Xno-call-assertions` (🔺 rarely correct: you trade a precise
  crash for a vague one).

### 6 · ⚠️ Caveats & gotchas
- **`lateinit` bypasses the type system on purpose.** Reading it early throws
  `UninitializedPropertyAccessException`, not NPE, and the declared type stays non-null the
  whole time.
- **Leaking `this` from a constructor** lets another thread observe a `val` before its
  initialiser ran — the field is genuinely `null` despite a non-null type. Base-class
  constructors calling `open` members are the classic Android version (a `View` subclass
  whose `onDraw`-adjacent field is still null).
- **Reflection and deserialization write fields directly**, bypassing constructors and
  intrinsics. A Gson-populated non-null `String` really can be `null` at runtime;
  kotlinx-serialization and Moshi's code-gen adapter check it, Gson does not.
- **`@Nullable` on a Java *type parameter* is not the same as on the type.**
  `@Nullable List<String>` means the list may be null; `List<@Nullable String>` means the
  elements may be. Older Android SDK stubs are inconsistent here.
- Some Android SDK methods are annotated more loosely than they behave. Treat
  `Fragment.getArguments()`, `Cursor.getString()`, and `Bundle.get*` as genuinely nullable
  regardless of what the stub says.

### 7 · 🧠 Misconceptions
- *"Kotlin apps can't throw NPE."* They throw NPE constantly — via `!!`, platform types,
  Java interop, reflection, uninitialised `this`, and Java generics carrying nulls.
- *"`T!` means `T?`."* It means **unknown**. `T?` forces you to handle null; `T!` lets you
  ignore it. That difference is the entire risk.
- *"The intrinsic check is what makes Kotlin null-safe."* The *type system* makes it safe.
  The intrinsic is only a boundary tripwire for callers who are not type-checked (Java,
  reflection, deserialization).
- *"Passing `-Xno-param-assertions` is free performance."* It removes the diagnostic, not
  the bug: the NPE simply happens later, in a stack frame that no longer names the culprit.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Whole class of crashes moved from runtime to compile time | Two null-safety worlds (Kotlin / platform) that look identical in source |
| Boundary failures name the offending parameter | Intrinsics add a small amount of bytecode to every public method (dex size) |
| Nullability annotations on Java libs upgrade automatically to enforced types | Generic containers from Java are unchecked — `List<String!>!` can hold nulls |
| `?.`/`?:`/`let` make the safe path shorter than the unsafe one | `!!` is exactly as short, and reads as confidence rather than risk |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Normalise every Java/platform value to `T` or `T?` at the boundary | Don't let `T!` flow into domain code — it disables the checker silently |
| `requireNotNull`/`checkNotNull` with a message that names the *caller's* mistake | Don't use `!!` — same crash, zero diagnostics |
| Nullable backing field + non-null accessor for lifecycle-scoped values (view binding) | Don't use `lateinit` for anything that must be cleared again |
| `@NullMarked`/AndroidX annotations on your own Java sources | Don't rely on Gson to honour non-null Kotlin types — it doesn't |

### 10 · 🔍 How to observe it
- Decompile any public function and look for `Intrinsics.checkNotNullParameter` as the first
  instruction — its presence *is* the boundary.
- In Crashlytics/Play Vitals, a `NullPointerException` whose message reads
  `Parameter specified as non-null is null: method …, parameter …` is always a Java or
  reflection caller violating a Kotlin signature.
- Hover a Java call in the IDE: the inferred type is shown as `String!` when it is a platform
  type and `String?` once an annotation has been honoured.
- The IDE inspection *"Function or property has platform type"* flags declarations whose
  inferred type came from Java; raise it to a warning in modules that wrap Java code.

### 11 · 📚 References
- <https://kotlinlang.org/docs/null-safety.html>
- <https://kotlinlang.org/docs/java-interop.html>
- <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- <https://developer.android.com/reference/androidx/annotation/NonNull>

You can now trust a type once a value is inside Kotlin. The next section is about the values themselves: where a class keeps them, and what to do when one is not ready when the object is created.

---

## Properties and fields

A property looks like a stored value, but reading one runs a function. Usually that function just returns the stored value. It does not have to:

```kotlin
class Cart {
    var items = 0
        set(value) {
            require(value >= 0) { "items was $value" }
            field = value
        }
    val isEmpty: Boolean get() = items == 0
}

fun main() {
    val cart = Cart()
    println(cart.isEmpty)
    cart.items = 3
    println(cart.isEmpty)
}
```

```text
true
false
```

`get()` is the **getter**, which runs when you read; `set(value)` is the **setter**, which runs when you assign. `field` is the piece of memory holding the value, called the **backing field**. `isEmpty` has no backing field: it is worked out from `items` each time, so it can never be out of date.

### 1 · In one line
**A property has a function for reading and, for a `var`, one for writing, with a stored field only
if one is needed. How you handle "not ready yet" depends on when the value arrives and whether it
must later be let go.**

### 2 · The problem it solves
Java forced you to choose up front: a public field (fast, but unchangeable later without
breaking callers) or a private field plus getter/setter boilerplate. Converting a field to a
computed value was a **binary-breaking** change, so defensive codebases wrote accessors for
everything. Kotlin makes the property the unit of API and lets the field be an implementation
detail that can appear or disappear.

### 3 · Example

Some Android names appear here. A **Fragment** is a part of a screen with its own life cycle. Its views, the visible pieces, can be destroyed and rebuilt while the Fragment object stays. A **view binding** is a generated object holding references to those views. **Hilt** is a library that fills in properties marked `@Inject` after the object has been created (chapter 10). `lateinit var` says "someone will assign this before it is read", and `by lazy { … }` works the value out on the first read and keeps it. A `StateFlow` holds a value that others can watch (chapter 03).

```kotlin
// ── Backing field: present vs absent ──────────────────────────────────────
class SessionTimer(private val startedAt: Long) {
    val elapsedMs: Long get() = SystemClock.elapsedRealtime() - startedAt   // NO field
    var lastTickMs: Long = 0L                                               // field + get/set
        private set
}

// ── The three "not ready yet" strategies, correctly matched to lifecycles ─
@AndroidEntryPoint
class ProfileFragment : Fragment(R.layout.fragment_profile) {

    @Inject lateinit var analytics: Analytics        // 🟢 set once by Hilt, never cleared

    private val formatter by lazy { NumberFormat.getCurrencyInstance(Locale.getDefault()) }
    //                              🟢 costly to create, lives with the Fragment. It is not
    //                                 thread-safe, so use it on the main thread only.

    private var _binding: FragmentProfileBinding? = null      // 🟢 MUST be cleared
    private val binding get() = checkNotNull(_binding) {
        "binding accessed outside onCreateView..onDestroyView"
    }

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        _binding = FragmentProfileBinding.bind(view)
        binding.name.text = formatter.format(0)
    }
    override fun onDestroyView() {
        _binding = null                              // ← the whole point; lateinit can't do this
        super.onDestroyView()
    }
}
// 🔴 `private lateinit var binding: FragmentProfileBinding` is the classic leak:
//    the Fragment survives its view, and the binding (holding the whole view tree)
//    survives with it until the Fragment is destroyed.

// ── Explicit backing field: writable inside, read-only outside ────────────
class SearchViewModel : ViewModel() {
    val query: StateFlow<String>
        field = MutableStateFlow("")             // the stored object is mutable

    fun onType(text: String) { query.value = text }   // allowed: inside the class
}
// Outside, `viewModel.query` is a plain StateFlow, so other code cannot assign to it.
// It replaces the pair `private val _query` / `val query = _query.asStateFlow()`.
// (Code that casts it back to MutableStateFlow could still write; asStateFlow() prevents that.)

// ── const val: inlined into callers → an ABI hazard ───────────────────────
object ApiConfig {
    const val VERSION = "v3"                // ← copied into every caller's bytecode
    @JvmStatic val timeoutSeconds = 30      // ← read through a getter at runtime
}
// Ship a new library with VERSION = "v4": apps that were not recompiled still send "v3".
// 🟢 For anything that may change, expose a val (accessor) or a resource, not a const.

// ── @Volatile gives visibility, NOT atomicity ─────────────────────────────
class UploadState {
    @Volatile var cancelled = false          // 🟢 correct: single write, many reads
    @Volatile var retries = 0                // 🔴 wrong: `retries++` is read-modify-write
}
// For counters use AtomicInteger, or confine mutation to one thread/dispatcher.

// ── isInitialized: the only safe probe for lateinit ───────────────────────
class Uploader {
    private lateinit var client: OkHttpClient
    fun shutdown() { if (::client.isInitialized) client.dispatcher.executorService.shutdown() }
}
```

### 4 · Why it was designed this way
By making `val x` compile to `getX()`, Kotlin makes "I might compute this later" a free
option — the ABI does not change when you add a custom getter. `@JvmField` is the explicit
opt-out for when you *want* field semantics (interop, or a genuinely hot read).

`lateinit`, `by lazy`, and nullable-backing exist because Android hands you objects whose
construction you do not control: a `Fragment`'s views exist only between `onCreateView` and
`onDestroyView`, and injected dependencies arrive after the constructor. Rather than force
`?` on every such property, Kotlin offers three tools with three different failure modes.

### 5 · 🏗️ How it works internally
- **Backing field** is generated only if at least one accessor is the default one, or if an
  accessor references `field`. `val elapsed: Long get() = SystemClock.uptimeMillis() - start`
  has **no** field and recomputes on every read.
- JVM shape: `private final T name; public T getName()`, plus `setName` for `var`. Properties
  whose name starts with `is` get `isOpen()`/`setOpen()` instead of `getIsOpen()` — for
  **any** type, not just `Boolean`. This bites Java tools that work from getter names.
- **`lateinit var`**: the backing field is a nullable reference initialised to `null`; every
  read compiles to a null check that throws `UninitializedPropertyAccessException` naming the
  property. Restrictions: `var` only, non-null reference types only (**no primitives**), no
  custom accessors, no `by`. `::prop.isInitialized` is the safe probe.
- **`by lazy`**: a `Lazy<T>` object per property (see [Delegation](#delegation)) — one extra
  object, one virtual call per read, and a value that is **never released**.
- **`const val`**: compile-time constant. It becomes `public static final` **and its value is
  copied into every call site's constant pool**. Only `String`, primitives and unsigned numbers,
  only top-level or in an `object`/`companion object`, no custom getter. Since Kotlin 2.5 the
  initialiser may also use calls the compiler can evaluate, such as `"API".lowercase()`.
- **Explicit backing field** (stable since Kotlin 2.4): the field may have a more specific type
  than the property. A ViewModel used to need a private `_state` and a public `state`; now one
  property does both, as the example shows.
- **`@JvmField`**: exposes the backing field directly, removing the accessors. Allowed when the
  property has a backing field, isn't `private`, and isn't `open`/`override`/`const`, and isn't
  delegated. Removing accessors also removes your ability to add one later without breaking Java
  callers.
- **`@Volatile`** applies to the backing field and gives visibility across threads — not
  atomicity of read-modify-write.

**The decision table that actually matters:**

| Situation | Use | Why not the others |
|---|---|---|
| Injected after construction (Hilt field injection), set exactly once, never cleared | `lateinit var` | `by lazy` can't be set from outside; nullable adds noise for a value that is always there after DI |
| Expensive, immutable, needed at most once, lives as long as the owner | `by lazy` | `lateinit` requires someone to remember to assign it |
| **Must be cleared** on a lifecycle boundary (view binding, adapter, listener) | nullable backing field + non-null accessor | `lateinit` cannot be un-initialised; `lazy` never releases |
| Primitive with a sentinel-free "not yet set" state | nullable `Int?` or a `var` with an explicit default | `lateinit` doesn't support primitives at all |
| Value known at compile time, used in annotations or `when` constants | `const val` | Only `const` can be used in an annotation argument |
| Hot field read in a per-frame loop, or a Java-facing field | `@JvmField val` | Accessors are usually inlined by ART, so measure before doing this |

### 6 · ⚠️ Caveats & gotchas
- **`lateinit` in a Fragment for anything view-related is a leak**, because the Fragment
  outlives its view. This is the single most common Android Kotlin memory bug.
- **`const val` changes do not reach already-compiled callers.** This applies across Gradle
  modules too if incremental compilation doesn't recompile the consumer — the "I changed the
  constant and nothing happened" bug.
- **`is`-prefixed property naming** produces `isActive()`/`setActive()`. Gson maps by *field*
  name so it's fine; anything mapping by *getter* name sees `active`, not `isActive`.
- **A custom getter that does work is invisible at the call site.** `user.fullName` looks like
  a field read; if the getter concatenates strings it allocates on every read, including inside
  a `RecyclerView.onBindViewHolder`.
- **`@JvmField` removes your accessors permanently.** Adding a getter later is a binary-breaking
  change for Java callers.
- **Property initialiser order** is top-to-bottom with `init` blocks interleaved; referencing a
  property declared *below* from an initialiser above yields its default (`null`/`0`) with no
  warning in some cases.
- **`by lazy` inside a `@Composable`** is almost always wrong. The function runs again at every
  recomposition and creates a new `Lazy` each time, so nothing is remembered. Use `remember`.

### 7 · 🧠 Misconceptions
- *"A Kotlin property is a field."* It is a getter (and maybe a setter). The field may not
  exist at all.
- *"`lateinit` is the Kotlin way to avoid nullables."* It **is** a nullable field, with the
  null check moved from your code into the accessor and the failure renamed. Its only real
  advantage is that the declared type stays non-null.
- *"`by lazy` and `lateinit` are interchangeable."* `lazy` computes its own value and can never
  be reset or set externally; `lateinit` must be assigned by someone else and can be reassigned.
- *"`const val` is just a faster `val`."* The performance difference is negligible; the
  *inlining into callers* is the real, and hazardous, difference.
- *"`@Volatile` makes a variable thread-safe."* It makes writes visible. `count++` on a
  `@Volatile Int` still loses updates.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Field → computed property is a non-breaking change | Every property costs accessor methods in dex (a 20-property data class is 20+ methods) |
| `lateinit` removes `!!`/`?` noise for DI-injected dependencies | It defers a compile-time error to a runtime exception |
| `by lazy` gives correct, thread-safe one-time init | One `Lazy` object per property, and the value is never released |
| Nullable-backing + non-null accessor is the only pattern that supports clearing | Two declarations per logical property |
| `const val`/`@JvmField` remove indirection where it genuinely matters | Both are ABI commitments that are painful to reverse |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `lateinit var` for DI-injected, set-once, never-cleared dependencies | Never for view bindings, adapters, or anything tied to a view lifecycle |
| `by lazy` for expensive immutable values scoped to the owner's whole life | Use a nullable backing field when the value must be released |
| Nullable `_x` + `val x get() = checkNotNull(_x)` for lifecycle-scoped state | Don't use `!!` in the accessor — you lose the diagnostic message |
| `const val` for genuinely fixed values (`BuildConfig`-style keys, `Bundle` keys) | For anything a future release might change, use a `val` with a getter |
| `@JvmField` for Java-facing constants and measured hot reads | Don't apply it broadly — you permanently lose the ability to add an accessor |
| `@Volatile` for a one-way flag read from many threads | Use `AtomicInteger`/`AtomicReference` (or a `MutableStateFlow`) for anything read-modify-write |

### 10 · 🔍 How to observe it
- Decompile: absence of a `private final` field proves a property is computed; presence of
  `getX()`/`setX()` vs a bare field proves whether `@JvmField` applied.
- LeakCanary watches a Fragment's view after `onDestroyView()`. A retained *view* whose path runs
  through the Fragment's `lateinit` binding field *is* the diagnosis.
- `javap -c` on a caller of a `const val` shows an `LDC` of the literal value, with no
  reference to the declaring class. That is the ABI hazard, visible.
- Memory Profiler ▸ heap dump ▸ instance count of `kotlin.SynchronizedLazyImpl` tells you how
  many `by lazy` properties are alive.

### 11 · 📚 References
- <https://kotlinlang.org/docs/properties.html>
- <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- <https://kotlinlang.org/docs/delegated-properties.html>
- <https://developer.android.com/topic/performance/memory-overview>

You know how one property behaves. Most of the classes you write are a handful of properties and nothing else, and Kotlin has a special kind of class for them.

---

## data class and data object

Compare two objects built from the same values, once with an ordinary class and once with a `data class`:

```kotlin
class PlainItem(val name: String, val price: Int)
data class Item(val name: String, val price: Int)

fun main() {
    println(PlainItem("tea", 20) == PlainItem("tea", 20))
    println(Item("tea", 20) == Item("tea", 20))
    println(setOf(Item("tea", 20), Item("tea", 20)).size)
}
```

```text
false
true
1
```

An ordinary class compares by **identity**: is this the very same object in memory? A data class compares by content, which is what you want for a menu item or a row from a server. The last line matters too. A `Set` holds no duplicates, and it recognises the duplicate through a number called a **hash code** that the compiler also generates. `data` writes that pair, plus readable printing and `copy`, so that they always agree with each other.

### 1 · In one line
**`data` generates `equals`, `hashCode`, `toString`, `copy` and the `componentN` functions, using
only the properties in the primary constructor. In a published library, all of them become part
of what you promise.**

### 2 · The problem it solves
Java value objects required hand-written `equals`/`hashCode`/`toString` (or an IDE that
regenerated them, badly, after every field change). Getting `hashCode` inconsistent with
`equals` silently corrupts every `HashMap` and `HashSet` the object touches — a bug that
shows as "the item is in the list but `contains` says no". Java records (Java 16) solved this
for Java; Kotlin's `data class` shipped years earlier and additionally provides `copy` and
destructuring.

### 3 · Example

```kotlin
// ── ① Body properties are invisible to equals/hashCode/copy/destructuring ─
data class CartItem(val sku: String, val qty: Int) {
    var addedAtMillis: Long = 0L          // NOT part of equality, NOT copied
}
val a = CartItem("SKU-1", 2).apply { addedAtMillis = 1_000 }
val b = CartItem("SKU-1", 2).apply { addedAtMillis = 9_999 }
println(a == b)                 // true  — timestamps differ, objects are "equal"
println(a.copy().addedAtMillis) // 0     — copy() silently drops body state

// ── ② Arrays: structurally identical, never equal ─────────────────────────
data class Thumbnail(val id: String, val bytes: ByteArray)
val t1 = Thumbnail("t", byteArrayOf(1, 2, 3))
val t2 = Thumbnail("t", byteArrayOf(1, 2, 3))
println(t1 == t2)               // false — reference equality on the array

// FIXED: hand-write equals/hashCode when a property is an array
data class ThumbnailFixed(val id: String, val bytes: ByteArray) {
    override fun equals(other: Any?): Boolean {
        if (this === other) return true
        if (other !is ThumbnailFixed) return false
        return id == other.id && bytes.contentEquals(other.bytes)
    }
    override fun hashCode(): Int = 31 * id.hashCode() + bytes.contentHashCode()
}
// 🟢 Better still: don't put a ByteArray in a data class. Store a content hash or a URI.

// ── ③ The copy() hole around a validating factory ─────────────────────────
data class Session private constructor(val token: String, val expiresAt: Long) {
    companion object {
        fun create(token: String, expiresAt: Long): Session {
            require(expiresAt > System.currentTimeMillis()) { "expired token" }
            return Session(token, expiresAt)
        }
    }
}
// val forged = validSession.copy(expiresAt = 0)   // ← bypasses create()'s check
// FIXED: @ConsistentCopyVisibility, or don't use `data` for invariant-carrying types.

// ── ④ Destructuring: unpacking an object into several variables ──────────
data class LatLng(val lat: Double, val lng: Double)
val (lat, lng) = venue.location         // by POSITION: component1(), component2()
// If someone reorders the constructor to (lng, lat), every line like this
// silently swaps meaning. Nothing fails to compile. 🔴
(val lat, val lng) = venue.location     // 🟢 Kotlin 2.5+: by NAME, safe to reorder
(val latitude = lat) = venue.location   // a different variable name, still by name

// ── ⑤ data object for stateless sealed cases ──────────────────────────────
sealed interface SyncState {
    data object Idle : SyncState                    // toString() == "Idle"
    data class Running(val percent: Int) : SyncState
    data class Failed(val cause: Throwable) : SyncState
}
```

### 4 · Why it was designed this way
The generator deliberately uses **only primary-constructor properties**, because those are the
ones the type's identity is declared in terms of. Body properties are treated as derived or
incidental state. That is a defensible rule, and it is also the source of the most common
data-class bug (two "equal" objects with different body state).

`copy()` exists because immutable state plus "change one field" is the dominant pattern in
unidirectional-data-flow UI. It is a *shallow* copy by design: deep copying would require
knowing how to clone arbitrary referenced types.

### 5 · 🏗️ How it works internally

For `data class Point(val x: Int, val y: Int)` the compiler emits exactly these members:

| Generated member | JVM signature | Notes |
|---|---|---|
| `equals` | `public boolean equals(Object other)` | identity fast-path, `instanceof`, then per-property compare |
| `hashCode` | `public int hashCode()` | `result = h(p1); result = result * 31 + h(p2); …` |
| `toString` | `public String toString()` | `"Point(x=" + x + ", y=" + y + ")"` |
| `component1` … `componentN` | `public final int component1()` | one per primary-constructor **property** (a plain parameter without `val`/`var` gets none) |
| `copy` | `public final Point copy(int x, int y)` | full-arity; defaults live in the shim |
| `copy$default` | `public static synthetic Point copy$default(Point, int, int, int mask, Object marker)` | bit-mask fills omitted arguments |

Rules the compiler applies:
- The primary constructor must have ≥ 1 parameter and all of them must be `val`/`var`.
- `data` classes cannot be `abstract`, `open`, `sealed`, or `inner`.
- If you write `equals`/`hashCode`/`toString` yourself (or inherit `final` ones), those are
  used and not generated. You may **not** hand-write `componentN` or `copy`.
- `data object X` generates `toString()` returning `"X"`, a stable `hashCode()`, and an
  `equals()` true for any instance of the type — and **no** `copy`/`componentN`. It exists so
  a sealed hierarchy's stateless cases print and compare like the stateful ones.

**Arrays are the equality landmine.** An array (`Array<T>`, `IntArray`, `ByteArray`) has an `equals` that compares references, and the
generated `equals` uses it. The generated `hashCode` and `toString`, however, *do* look at the
contents. So two data objects holding separate arrays with the same bytes print the same and
have the same hash code, and are still not equal. Everything you check in a log looks right.

**`copy()` and the private-constructor hole.** A `data class` with a `private` primary
constructor still generated a **public** `copy()`, letting any caller bypass your factory and
its invariants. (An **invariant** is a rule that must always hold, such as "the expiry date is in
the future".) Kotlin is closing this: `@ConsistentCopyVisibility` opts a class in to
`copy()` matching the constructor's visibility, `@ExposedCopyVisibility` opts out and keeps
the legacy behaviour, and the compiler warns on the unannotated case. In Kotlin 2.5.0 it is
still a warning, which says it will become an error in a future release.

### 6 · ⚠️ Caveats & gotchas
- **`copy()` is shallow.** A data class holding a `MutableList` shares that list with every
  copy — mutating through the copy mutates the original. In Compose this looks like "state
  changed but nothing recomposed", because the instance is `==` to the previous one.
- **A mutable property inside a data class breaks `HashMap`.** Put the object in a `HashSet`,
  mutate a `var` in the primary constructor, and the object is now in the wrong bucket:
  `contains` returns false for an object the set holds.
- **`Throwable` in a data class:** `Throwable` has reference equality, so
  `Failed(e) == Failed(e2)` is false even for identical messages. For UI state that is usually
  what you want (it forces a re-render), but be deliberate about it.
- **Adding a constructor parameter is binary-breaking** even with a default value, because the
  constructor and `copy` get new signatures and old compiled callers cannot find them. Added in
  the middle, it also shifts every `componentN` after it and breaks positional destructuring.
- **`toString()` leaks PII.** A `data class User(val email: String, val authToken: String)`
  will print both into any log statement that interpolates it. Override `toString()` for
  anything containing credentials or personal data.

### 7 · 🧠 Misconceptions
- *"A data class is immutable."* Only if every property is a `val` **and** every property type
  is itself immutable. `data class S(var x: Int)` is perfectly legal and perfectly mutable.
- *"`copy()` gives me a deep copy."* It calls the constructor with the same references.
- *"Body properties are just not in `toString()`."* They are excluded from `equals`,
  `hashCode`, `toString`, `componentN` **and** `copy` — the last one silently resets them.
- *"Data classes are the right choice for a public API model."* They are the *wrong* default:
  `copy()`, `componentN()`, property order, and the constructor become ABI you can never
  change. Prefer an interface plus an internal implementation, or a builder, for published
  library types.
- *"`data object` is just `object` with a nicer name."* It also gives a stable `toString()`
  and an `equals` that is true across instances — which matters when the object is
  deserialized or crosses a process boundary and is no longer identity-equal.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Correct, consistent `equals`/`hashCode` for free — eliminates a whole bug class | ~6 extra methods per class in dex before R8 (`equals`, `hashCode`, `toString`, N × `componentN`, `copy`, `copy$default`) |
| `copy()` is exactly the shape UDF state updates need | Shallow copies share mutable references; Compose sees "no change" |
| Destructuring reads well for tuples/coordinates | Positional destructuring breaks silently when the constructor is reordered |
| `data object` makes sealed hierarchies print and compare uniformly | Generated members are permanent ABI — the class can never gain a constructor parameter compatibly |
| Excellent for internal DTOs, UI state, and Room entities | `toString()` will happily log secrets |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Internal DTOs, UI state, Room entities, network models | For a **published library** type use an interface + internal impl, or a class with an explicit builder |
| Sealed-hierarchy payload cases (`data class Failed(...)`) | For a type with construction invariants, use a normal class + factory (or `@ConsistentCopyVisibility`) |
| Types whose identity genuinely is "all my constructor fields" | If a property must be excluded from equality, don't put it in the primary constructor — and document why |
| Two- or three-field tuples you destructure locally | For anything with ≥4 fields prefer named access over destructuring |
| `data object` for stateless sealed cases | Plain `object` when you specifically want identity equality |

### 10 · 🔍 How to observe it
- *Show Kotlin Bytecode ▸ Decompile* lists every generated member with its exact signature —
  this is the fastest way to see what you just committed to your ABI.
- `./gradlew updateKotlinAbi`, a check built into the Kotlin Gradle plugin, writes the generated
  surface into an `.api` file that you commit; a diff on that file is your ABI review. The
  section on [explicit API mode](#explicit-api-mode) shows how to turn it on.
- APK Analyzer's *dex ▸ method count* by package shows the aggregate cost of many small data
  classes.
- In Compose, Layout Inspector's recomposition counts plus "state changed but no recomposition"
  is the fingerprint of a shallow-copied mutable field.

### 11 · 📚 References
- <https://kotlinlang.org/docs/data-classes.html>
- <https://kotlinlang.org/docs/object-declarations.html>
- <https://kotlinlang.org/docs/equality.html>
- <https://kotlinlang.org/docs/destructuring-declarations.html>

A data class describes one shape. When a value can have one of several shapes, you need to say so, and let the compiler hold you to it.

---

## sealed class vs sealed interface vs enum

A screen that loads a menu can be in one of three situations: loading, showing items, or showing an error. Only one of them has items and only one has an error message. A **sealed** type says "these are all the possibilities, and each carries its own data":

```kotlin
sealed interface MenuState {
    data object Loading : MenuState
    data class Ready(val items: List<String>) : MenuState
    data class Failed(val reason: String) : MenuState
}

fun text(state: MenuState): String = when (state) {
    MenuState.Loading -> "Please wait"
    is MenuState.Ready -> state.items.joinToString()
    is MenuState.Failed -> "Sorry: ${state.reason}"
}

fun main() {
    println(text(MenuState.Loading))
    println(text(MenuState.Ready(listOf("tea", "samosa"))))
}
```

```text
Please wait
tea, samosa
```

There is no `else`. The compiler knows the full list, so it can check that you covered it. Delete the `Failed` branch and you get an error saying the `when` must be **exhaustive**, meaning it must handle every case. When the options are only names with no data of their own, such as the days of the week, an **enum** is enough.

### 1 · In one line
**An `enum` is a fixed list of named values. A `sealed` type is a fixed list of kinds, each with
its own data. For both, the compiler can check that a `when` covers every case.**

### 2 · The problem it solves
Modelling "the screen is loading, or has content, or failed" with nullable fields produces
impossible states: `data class State(val loading: Boolean, val user: User?, val error: String?)`
has 8 combinations of which 5 are nonsense, and every render site must defensively check all
of them. The Java answer — an `enum` plus a bag of nullable fields, or an abstract class with
manual `instanceof` chains — gives no compile-time guarantee that a new case was handled
everywhere.

### 3 · Example

```kotlin
// ── 🔴 Impossible states, made possible ───────────────────────────────────
data class ProfileFlags(
    val isLoading: Boolean,
    val user: User?,
    val errorMessage: String?,
)   // loading AND error AND user? Nothing prevents it. Every render site guesses.

// ── 🟢 Closed hierarchy: impossible states cannot be constructed ──────────
sealed interface ProfileState {
    data object Loading : ProfileState
    data class Content(val user: User, val isRefreshing: Boolean) : ProfileState
    data class Failed(val cause: Throwable, val retryable: Boolean) : ProfileState
}

@Composable
fun ProfileScreen(state: ProfileState) = when (state) {
    ProfileState.Loading    -> ProgressIndicator()
    is ProfileState.Content -> ProfileBody(state.user, state.isRefreshing)
    is ProfileState.Failed  -> ErrorPanel(state.cause, showRetry = state.retryable)
}   // Add a fourth case → this stops compiling. That is the entire value.

// ── The `else` that throws the guarantee away ─────────────────────────────
fun analyticsName(state: ProfileState) = when (state) {
    ProfileState.Loading -> "loading"
    is ProfileState.Content -> "content"
    else -> "unknown"          // 🔴 a new case silently becomes "unknown" forever
}

// ── Sealed *interface* = a type in two closed families at once ────────────
sealed interface Retryable { val attempt: Int }
sealed interface SyncOutcome {
    data class Success(val syncedAt: Long) : SyncOutcome
    data class NetworkError(override val attempt: Int) : SyncOutcome, Retryable
    data class AuthExpired(val realm: String) : SyncOutcome
}
fun backoff(o: SyncOutcome) = if (o is Retryable) 1L shl o.attempt else 0L

// ── enum: fixed constants, cheap, with free EnumMap/EnumSet ───────────────
enum class ConnectionType { WIFI, CELLULAR, ETHERNET, NONE }

val throughput = EnumMap<ConnectionType, Long>(ConnectionType::class.java)
for (type in ConnectionType.entries) { /* `entries`: cached, no array clone */ }
// ConnectionType.values() would allocate a fresh array on EVERY call. 🔴 in a loop.
```

### 4 · Why it was designed this way
Exhaustiveness requires the compiler to know the **complete** subtype list. That is only
possible if the language restricts where subtypes may be declared. Kotlin originally required
all subclasses in the same *file*; since 1.5 the rule is the same **package and same
compilation module**, which is looser (you can split a large hierarchy across files) while
still being knowable at compile time. `sealed interface` (1.5) exists because a class can only
have one superclass — interfaces let a type belong to several closed families at once, which
is essential for cross-cutting modelling.

### 5 · 🏗️ How it works internally
- A `sealed` class compiles to an **abstract** class with a non-public constructor, so no
  outside code can subclass it. A `sealed interface` gets a compiler-enforced permitted-subtypes
  list; on modern JVM targets this is recorded in the `PermittedSubclasses` attribute, and it is
  also stored in Kotlin `@Metadata` — the FIR `SEALED_CLASS_INHERITORS` phase computes it.
- **Restriction:** direct subtypes must be in the same package *and* the same compilation
  module. Indirect subtypes (a subclass of a subclass) are unrestricted, which is a real hole:
  making a sealed subtype `open` reopens the hierarchy.
- **`when` exhaustiveness.** Since Kotlin 1.7, a non-exhaustive `when` **statement** over a
  sealed type, enum, or `Boolean` is a **compile error**, not a warning — the old "only
  expressions are checked" folklore is out of date. Exhaustiveness is *not* enforced when:
  - you write an `else` branch (it absorbs every future case silently);
  - the subject type isn't sealed/enum/`Boolean` (e.g. an `open class`);
  - the `when` has no subject and is a chain of conditions.

  Cases you have already ruled out do not need repeating. After
  `if (state == ProfileState.Loading) return`, a following `when (state)` may leave out
  `Loading` (stable since Kotlin 2.3).
- **The cross-module trap.** Exhaustiveness is checked at *compile* time against the subtype
  list *then*. If a library adds a sealed subtype and you don't recompile, your already-compiled
  `when` hits the generated fallthrough and throws `kotlin.NoWhenBranchMatchedException` at
  runtime.
- An **`enum`** compiles to a `java.lang.Enum` subclass: one static final field per constant, a
  `private static final MyEnum[] $VALUES` array, and a `<clinit>` that constructs every constant.
  `values()` **clones the array on every call** — `entries` (Kotlin 1.9+) returns a cached
  immutable `EnumEntries` list and should be preferred in loops. Enums also give you `name`,
  `ordinal`, `compareTo`, and free `EnumMap`/`EnumSet` support.
- **Cost comparison:** an enum with 4 constants is 1 class + 4 instances, allocated once in
  `<clinit>`. A sealed hierarchy with 4 subtypes is **5 classes**, and payload-carrying cases
  allocate per instance. In dex-budget terms sealed hierarchies are meaningfully more
  expensive; that is the price of carrying data.

### 6 · ⚠️ Caveats & gotchas
- **`open` subtypes reopen a sealed hierarchy.** `sealed interface S { open class A : S }`
  lets anyone, anywhere, subclass `A`. The `when` still compiles because `is A` covers them —
  but your "closed" model is no longer closed.
- **`enum` `values()` allocates.** Every call clones `$VALUES`. In a per-frame or per-item loop
  that is measurable garbage. Use `entries`.
- **`ordinal` is not a stable ID.** `ordinal` is the position in the list, so storing it means
  that reordering the enum silently reinterprets every stored row. Room stores an enum's `name`
  by default, which survives reordering but not renaming. An explicit `id` property survives both.
- **Sealed + Compose stability:** Compose compares a parameter it cannot prove stable by identity
  and a stable one by `equals`. A `Throwable` in a state object therefore means that a new but
  equal-looking state counts as a change.
- **Java callers may get no exhaustiveness.** To older Java the hierarchy is an ordinary interface
  or abstract class. Java 21's pattern `switch` can check it, provided the Kotlin code was compiled
  for JVM 17 or later, so that the list of subtypes is in the class file.
- **Serialization needs help.** To read a sealed type back, the JSON must say which case it is.
  `kotlinx.serialization` handles this if the parent and every case are `@Serializable`: it adds
  a `"type"` field with the class name, so give each case a `@SerialName` before you rename
  anything. Moshi needs a `PolymorphicJsonAdapterFactory` that lists the cases.

### 7 · 🧠 Misconceptions
- *"A `when` **statement** over a sealed type isn't exhaustiveness-checked."* Outdated —
  since Kotlin 1.7 it is a compile **error**. This is one of the most common stale answers in
  interviews.
- *"Sealed classes are only for UI state."* They are the general encoding of a sum type:
  parse results, navigation commands, payment methods, feature-flag variants.
- *"Adding a sealed subtype is a safe, backwards-compatible change."* It is binary-compatible
  and **source-breaking**, and for consumers you don't rebuild it turns into a runtime
  `NoWhenBranchMatchedException`.
- *"Sealed interfaces are just sealed classes without state."* Sealed interfaces allow
  **multiple** inheritance of closed families and can be implemented by enums, objects, and
  data classes simultaneously.
- *"Enums are free."* Every constant is an object built in `<clinit>`; a large enum touched
  during startup is real class-loading and initialisation work.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Compiler proves every case is handled — refactors surface every call site | Only within the compilation unit; downstream consumers get a runtime failure instead |
| Payload per case eliminates impossible-state combinations | ~1 class per subtype; more dex than an enum + nullable fields |
| `sealed interface` lets a type join several closed families | Java callers get exhaustiveness only with modern Java and JVM targets |
| `enum` is compact, ordered, and gets `EnumMap`/`EnumSet` for free | `values()` clones; `ordinal` is a persistence hazard |
| `data object` cases print and compare like data classes | JSON needs a field that says which case it holds |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Each case carries **different data** → `sealed` | All cases are bare constants → `enum` (cheaper, ordered, `EnumMap`-friendly) |
| A type must belong to two closed families → `sealed interface` | A single family with shared state → `sealed class` with constructor properties |
| Closed sets **inside** your module or app | For a public library API prefer an `enum` plus a documented `UNKNOWN`, or accept that adding cases is breaking |
| `when` **without** `else` in app code, so the compiler tracks new cases | Add `else` only when consuming a *third-party* sealed type you don't control |
| `entries` for enum iteration | Never `values()` in a loop or per-frame path |

### 10 · 🔍 How to observe it
- Add a subtype and rebuild: every non-exhaustive `when` becomes a compile error. That failure
  list *is* the impact analysis.
- Decompile an enum: `$VALUES`, the `<clinit>`, and `values()`'s `clone()` call are all visible.
- APK Analyzer's class list shows one entry per sealed subtype — useful when a hierarchy has
  quietly grown to 30 cases.
- `NoWhenBranchMatchedException` in Crashlytics always means a compiled-against-old-version
  consumer met a new subtype.

### 11 · 📚 References
- <https://kotlinlang.org/docs/sealed-classes.html>
- <https://kotlinlang.org/docs/enum-classes.html>
- <https://kotlinlang.org/docs/classes.html>

`data object Loading` above declared a type with a single instance. The next section looks at `object` on its own.

---

## object and companion object

Sometimes you need exactly one of something, such as the app's list of log tags. `object` declares a class and creates its only instance in one step. A **companion object** is the same idea attached to a class, for things that belong to the type and not to any one object:

```kotlin
object Counter {
    var count = 0
}

class Receipt private constructor(val number: Int) {
    companion object {
        fun next(): Receipt {
            Counter.count++
            return Receipt(Counter.count)
        }
    }
}

fun main() {
    println(Receipt.next().number)
    println(Receipt.next().number)
}
```

```text
1
2
```

The constructor is private, so `Receipt.next()` is the only way to get a receipt. A function that creates objects like this is called a **factory**. (Real receipt numbers need more: this counter starts again when the app restarts, and two threads could get the same number.) In Java you would use `static` members; Kotlin has no `static` keyword, and the differences are what this section is about.

### 1 · In one line
**`object` declares a class with exactly one instance, created safely the first time it is used.
A `companion object` is such an instance attached to another class.**

### 2 · The problem it solves
The Java singleton was hand-written boilerplate with a famously easy-to-get-wrong
double-checked-locking variant (broken before Java 5's memory model fix, and still routinely
written without `volatile`). "Static methods on a class" and "one shared instance" were two
different mechanisms with different syntax, and the static methods could not implement an interface.

### 3 · Example

```kotlin
// ── Basic object: thread-safe lazy singleton, no boilerplate ──────────────
object CrashKeys {
    const val SCREEN = "screen"                 // static final on CrashKeys, inlined
    fun set(key: String, value: String) = Firebase.crashlytics.setCustomKey(key, value)
}

// ── Companion: two classes, one extra allocation ──────────────────────────
class DownloadRequest private constructor(val url: String, val wifiOnly: Boolean) {
    companion object {
        @JvmStatic
        fun wifiOnly(url: String) = DownloadRequest(url, wifiOnly = true)
    }
}
// Java: DownloadRequest.wifiOnly("…")            ← thanks to @JvmStatic
// Java without it: DownloadRequest.Companion.wifiOnly("…")

// ── Objects can implement interfaces — statics cannot ─────────────────────
interface ImageLoaderStrategy { fun load(url: String, into: ImageView) }
object CoilStrategy : ImageLoaderStrategy {
    override fun load(url: String, into: ImageView) { into.load(url) }
}
fun configure(strategy: ImageLoaderStrategy = CoilStrategy) { /* substitutable in tests */ }

// ── 🔴 The leak that survives every screen ────────────────────────────────
object FormCache {
    var lastActivity: Activity? = null           // holds the Activity for the process lifetime
    val listeners = mutableListOf<() -> Unit>()  // lambdas capturing Views live forever
}
// FIXED: keep only application-scoped, non-UI state in objects; scope UI state to
// a ViewModel and clear listener registrations in onDestroy/DisposableEffect.

// ── 🔴 Initialisation-order trap ──────────────────────────────────────────
object Config { val endpoint: String = Defaults.ENDPOINT }
object Defaults { val ENDPOINT: String = Config.endpoint.uppercase() }
// Reading Config.endpoint first starts Defaults, which reads Config.endpoint while it is
// still null, and .uppercase() throws → ExceptionInInitializerError caused by an NPE.
// `const val` (known at compile time) avoids the cycle entirely.
```

### 4 · Why it was designed this way
Kotlin has no `static` keyword — deliberately. Statics are not polymorphic, cannot implement
interfaces, and cannot be mocked or substituted. Making the singleton an **object** means it
can implement interfaces, be passed as a value, be a `Strategy`, and be swapped in tests.
Rather than reinvent lazy initialisation, Kotlin leans on the JVM's class-initialisation
guarantee (JLS §12.4.2): the JVM holds a per-class initialisation lock, so `<clinit>` runs
exactly once, on first active use, safely, with no code from you.

The `companion object` is what fills the "class-level members" gap. Making it a real object
rather than statics keeps the interface-implementation and value-passing properties — at the
cost of one extra class and one extra allocation.

### 5 · 🏗️ How it works internally

For `object Analytics { fun track(name: String) {} }`:
```java
public final class Analytics {
    public static final Analytics INSTANCE;
    static { INSTANCE = new Analytics(); }        // <clinit>, JVM-guaranteed once
    public final void track(String name) { … }
}
```
Java calls it as `Analytics.INSTANCE.track("x")`. With `@JvmStatic`, `track` itself becomes a static
method, `Analytics.track(String)`, and Java can leave out `INSTANCE`. In a *companion*,
`@JvmStatic` instead **adds** a static method to the outer class that calls the companion's.

For `class User { companion object { … } }` the compiler emits **two** classes:
```java
public final class User {
    public static final User$Companion Companion;
    static { Companion = new User$Companion(null); }   // allocation at User's <clinit>
}
public static final class User$Companion { … }
```
Consequences that surprise people:
- Touching **any** static member of `User` triggers `User.<clinit>`, which allocates the
  `Companion` — so a companion holding an expensive `by lazy` is not as lazy as it looks; the
  *object* is eager, only the lazy value is deferred.
- `const val` in a companion is different: it becomes a `public static final` field **on the
  outer class**, with the value inlined into every caller — no `Companion` access at all.
- `@JvmField val` in a companion also lifts the field to the outer class.
- A named companion (`companion object Factory`) changes the Java access path to
  `User.Factory`.
- Companions **can implement interfaces**, which is how `Parcelable.Creator` and
  `KSerializer` companions work.

`<clinit>` is the bytecode name of the code that initialises a class. The runtime executes it
once, when the class is first used.

🧪 Kotlin 2.5.0 adds an experimental alternative without the extra object: a `companion { … }`
block (note: no `object`), whose members become real statics on the JVM. It needs
`-Xcompanion-blocks-and-extensions`, so keep using `companion object` in production for now.

**Initialisation ordering** follows JVM class-init rules: `object`s initialise on first
*active* use (a method call, or a non-`const` field read), depth-first through their
dependencies. If two objects need each other during initialisation, one of them is seen half
built. On one thread that usually ends in an `ExceptionInInitializerError` whose cause is
several calls away from the real problem; with two threads, each can wait for the other forever.

### 6 · ⚠️ Caveats & gotchas
- **Objects live for the whole process**, which on Android outlives every Activity, Fragment,
  and even your "app restart" after `finish()`. Whatever an object refers to stays in memory until
  you clear the reference. That is fine for a cache you meant to keep, and a leak for a screen.
- **Process death resets them.** Android may kill your app in the background and later bring it
  back. The screen gets its saved state; your object is created again with its default values.
  Code that assumed the screen had filled the object earlier now reads empty data. The developer
  option *Don't keep activities* does not reproduce this, because the process stays alive. Use
  `adb shell am kill <package>` while the app is in the background.
- **`<clinit>` runs on whatever thread touched it first**, including the main thread during
  startup. An object whose initialiser reads `SharedPreferences` or opens a database is a
  hidden main-thread disk read.
- **A companion object's members are not statics.** Reflection-based frameworks scanning for
  `static` members will not find `Companion` members unless `@JvmStatic`/`@JvmField` is used.
- **An `object` declared inside another class** is still a process-wide singleton; it does not
  get one instance per outer instance.
- **Testing:** substituting an `object` requires an interface + injection. Mocking frameworks
  can do it (MockK's `mockkObject`) but it is global mutable state during the test run.

### 7 · 🧠 Misconceptions
- *"`object` is Kotlin's `static`."* It is an *instance*. It has a type, can implement
  interfaces, can be passed as an argument, and appears in the heap dump.
- *"A companion object is free."* It is a second class, a second dex class entry, and an
  allocation performed in the outer class's `<clinit>`.
- *"`companion object` members are static."* Only `const val`, `@JvmField`, and `@JvmStatic`
  members produce real statics on the outer class.
- *"`object` needs synchronisation to be thread-safe."* Its *initialisation* is guaranteed by
  the JVM. Its *mutable state* is not — a `var` in an object is exactly as unsafe as any other
  shared mutable field.
- *"`Application` is a Singleton pattern instance."* It is a framework-instantiated component
  with a process-wide lifetime; you do not control its construction, so it is not the GoF
  Singleton.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Correct lazy, thread-safe singleton with zero boilerplate and no `volatile` bug | Process-wide lifetime makes leaks trivially easy and invisible in review |
| Can implement interfaces → substitutable, testable, usable as a Strategy | Global state resists dependency injection and parallel test execution |
| `<clinit>` semantics are a JVM guarantee, not library code | `<clinit>` may run on the main thread at startup, doing hidden I/O |
| `const val`/`@JvmField` give real statics with zero indirection | Companion adds a class + an allocation; `@JvmStatic` in a companion adds forwarder methods |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Stateless helpers, constants, strategy implementations | For anything with dependencies use DI (Hilt `@Singleton`) — it is scoped and testable |
| `companion object` for factories and constants tied to a type | Don't put mutable app state in a companion — use a repository with an injected scope |
| `@JvmStatic` only where Java callers genuinely need `Type.method()` | Don't blanket-annotate — each one is an extra dex method |
| `const val` for compile-time constants used across modules | See [Properties & fields](#properties-and-fields): `const val` is inlined and is an ABI hazard |
| `object` as a Compose `@Stable` holder of immutable configuration | Never hold `Context`/`View`/`Activity`/`Fragment`/view bindings in an object |

### 10 · 🔍 How to observe it
- Decompile: `INSTANCE`, `<clinit>`, `Companion`, and `@JvmStatic` forwarders are all
  explicitly visible.
- **Memory Profiler ▸ heap dump ▸ *Arrange by callstack*** — objects show up as GC roots via
  their class loader; anything they reference is retained. LeakCanary reports these as
  "held by static field".
- Perfetto / systrace at startup: class-init work appears as time inside `<clinit>` frames on
  the main thread.
- Press Home, run `adb shell am kill <pkg>`, then reopen from Recents to expose state that lived
  only in an object.

### 11 · 📚 References
- <https://kotlinlang.org/docs/object-declarations.html>
- <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- <https://developer.android.com/topic/performance/memory-overview>

So far you have added functions to classes you own. Extensions let you do it for classes you do not.

---

## Extension functions and properties

You cannot edit the `Int` class, but you would like to write `65.asRupees()`. An **extension function** lets you call your own function as though it belonged to the type:

```kotlin
fun Int.asRupees(): String = "₹$this"

fun main() {
    println(65.asRupees())
}
```

```text
₹65
```

The type before the dot is the **receiver type**, and inside the function `this` is the value you called it on. `Int` itself has not changed. The compiler turns the call into an ordinary function call with `65` as the first argument, and that one fact explains every rule below.

### 1 · In one line
**An extension is an ordinary function that takes the receiver as its first argument. The
compiler picks it from the declared type, and a real member with the same signature always wins.**

### 2 · The problem it solves
Java's answer to "add behaviour to a type you don't own" was a `StringUtils`-style class of
static methods, which reads inside-out (`TextUtils.isEmpty(name)` instead of
`name.isEmpty()`), does not chain, and does not show up in IDE completion on the receiver.
The alternative — subclassing `String` or `Context` — is impossible or inadvisable.

### 3 · Example

```kotlin
// ══ THE #1 KOTLIN MISCONCEPTION, demonstrated ════════════════════════════
open class Notification
class SilentNotification : Notification()

fun Notification.channelId() = "default"
fun SilentNotification.channelId() = "silent"

val n: Notification = SilentNotification()      // runtime type: SilentNotification
println(n.channelId())                          // prints "default"  ← NOT "silent"
// Resolution used the DECLARED type (Notification). The object's real type is irrelevant.
// Decompiled: NotificationExtKt.channelId((Notification) n)

// FIXED — if you need runtime dispatch, you need a real member:
open class NotificationFixed { open fun channelId() = "default" }
class SilentNotificationFixed : NotificationFixed() { override fun channelId() = "silent" }
val m: NotificationFixed = SilentNotificationFixed()
println(m.channelId())                          // "silent" ✅

// ══ MEMBERS ALWAYS WIN ═══════════════════════════════════════════════════
class Cache { fun clear() = println("member clear") }
fun Cache.clear() = println("extension clear")   // IDE: "shadowed by a member"
Cache().clear()                                  // prints "member clear"
// Real-world version: `list.removeFirst()` used to be a Kotlin extension. Android 15
// (API 35) added a real removeFirst() to java.util.List. Raise compileSdk to 35 and the
// SAME source line now calls the new member, which does not exist on Android 14 and
// older → NoSuchMethodError there. 🟢 Use removeAt(0), or removeFirstOrNull().

// ══ NULLABLE RECEIVER: runs even when `this` is null ═════════════════════
fun CharSequence?.orPlaceholder(): CharSequence = if (isNullOrBlank()) "—" else this
val label: CharSequence = user.nickname.orPlaceholder()   // no ?. needed, no NPE
// Decompiled: StringsKt.orPlaceholder(user.getNickname())  — null is a legal argument.

// ══ SHADOWING BY IMPORT: same call, different behaviour, different file ══
// file: ui/Formatting.kt      →  fun Money.format() = "₹${amount / 100}"
// file: export/Formatting.kt  →  fun Money.format() = amount.toString()
// Whichever is imported wins. Nothing at the call site tells you which. 🔴
// 🟢 Mitigation: give extensions distinct names (`formatForUi`, `formatForCsv`)
//    or make them member functions of an injected Formatter.

// ══ Practical Android extensions that earn their keep ════════════════════
fun Int.dpToPx(resources: Resources) = (this * resources.displayMetrics.density).roundToInt()

// For a second reading: `reified` is explained under Generics, `suspend` in chapter 03.
inline fun <reified T : Parcelable> Intent.parcelableExtra(key: String): T? =
    IntentCompat.getParcelableExtra(this, key, T::class.java)
// The typed platform method arrived in API 33 but has bugs there, so AndroidX uses it from 34.

fun Fragment.repeatOnStarted(block: suspend CoroutineScope.() -> Unit) {
    viewLifecycleOwner.lifecycleScope.launch {
        viewLifecycleOwner.lifecycle.repeatOnLifecycle(Lifecycle.State.STARTED, block)
    }
}
```

### 4 · Why it was designed this way
Kotlin wanted the *call-site ergonomics* of a member (`name.isEmpty()`, chainable, discoverable
by autocomplete) without the *semantics* of one. Actually adding members to a foreign class
would require modifying it — impossible for `java.lang.String` and unsound for the JVM's
method resolution. So extensions are pure syntax over statics, which also means they cost
nothing extra at runtime and cannot break a class's contract, its subclasses, or its
serialization.

The "members always win" rule exists so that a library adding a member function can never be
silently overridden by a consumer's extension — the class's own behaviour is authoritative.

### 5 · 🏗️ How it works internally
- A top-level extension in `StringExt.kt`, package `com.app.util`, compiles to:
  `public final class com.app.util.StringExtKt { public static final boolean isValidEmail(String $this$isValidEmail) }`.
  The receiver is the first parameter, conventionally named `$this$<fnName>`.
- **Resolution is static and happens at compile time** using the *declared* type of the
  expression, plus the set of extensions currently in scope (imports, same package, member
  extensions of the enclosing class). Nothing about the runtime object participates.
- **Members beat extensions.** If a class has a member with a matching signature, the member is
  called and the extension is dead code — the compiler warns that the extension "is shadowed by
  a member" but the build succeeds.
- An extension **property** has no backing field — it can only have accessors. `val View.parentId: Int get() = (parent as? View)?.id ?: View.NO_ID`.
- **Extensions on nullable receivers** are legal and get called *without* a null check:
  `fun String?.orDash(): String = this ?: "—"` compiles to a static taking a possibly-null
  first argument. This is how `?.let` differs from `.orDash()` — the latter runs on `null`.
- **Extension receivers vs dispatch receivers:** an extension declared *inside* a class has
  two receivers. The **dispatch** receiver (the enclosing class instance) *is* virtual; the
  **extension** receiver is not. So `open class Formatter { open fun Money.render(): String }`
  dispatches virtually on `Formatter` and statically on `Money`.
- **Generic extensions with `reified`** are the standard bridging tool
  (`inline fun <reified T> Intent.parcelable(key: String): T?`).
- Extensions are invisible to Java as extensions: Java calls `StringExtKt.isValidEmail(s)`.
  `@file:JvmName("Strings")` renames the facade.

### 6 · ⚠️ Caveats & gotchas
- **Import-based shadowing is invisible at the call site.** Two extensions with the same
  name/receiver in different packages produce different behaviour depending on the import
  block, and code review of a diff rarely shows the import change.
- **Extensions on `Context` that capture it are a leak vector** if the result is stored:
  `fun Context.rememberFormatter() = Formatter(this)` stored in a singleton retains an
  Activity.
- **Extension properties recompute on every access** — no field, no caching. `val List<Item>.total get() = sumOf { it.price }` inside `onBindViewHolder` is an O(n) scan per bind.
- **`this` inside an extension is the receiver, not the enclosing class**, which becomes
  confusing inside a class-declared extension with two receivers; use labelled `this@Outer`.
- **A member added upstream silently disables your extension.** A dependency bump can change
  behaviour with no code change and no warning at the call site (only at the declaration).
- **Top-level extensions cannot be `open`/`override`**, no extension can access `private` members
  of the receiver, and reflection does not list them as members of the receiver type.

### 7 · 🧠 Misconceptions
- *"Extensions add methods to the class."* They add nothing. The class file is untouched; a
  static method exists in a separate facade class.
- *"An extension can override a member."* It cannot. The member always wins, silently.
- *"Extension resolution uses the runtime type."* It uses the **declared/compile-time** type,
  which is exactly the demo above.
- *"Extensions cost more than members."* They are static calls, which are usually *cheaper*
  than virtual calls — the cost is dex methods in a facade class, not dispatch.
- *"A nullable-receiver extension needs `?.`"* It does not — that's its purpose. Writing
  `x?.orDash()` defeats it and returns `null`.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Member-like ergonomics and IDE discoverability on types you don't own | No polymorphism — the most misunderstood behaviour in the language |
| Static dispatch: cheap, inlinable, no vtable | Import-dependent shadowing produces action-at-a-distance bugs |
| Nullable receivers let you handle `null` inside the function | Easy to write an extension that is permanently shadowed by a member |
| Keeps domain types free of framework/UI concerns | Grows into a `Extensions.kt` dumping ground with no cohesion |
| `reified` extensions bridge erased APIs cleanly | Extension properties silently recompute — no caching, no field |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Adapting a framework/third-party type to your codebase's idiom | If behaviour must vary by subtype, use an interface + real members |
| Small, pure, side-effect-free helpers on stable types | For complex logic use an injected collaborator you can test and swap |
| Nullable-receiver defaults (`String?.orEmpty()`-style) | Don't use extensions to fake inheritance on a sealed hierarchy — use `when` |
| `reified` bridging helpers for `Bundle`/`Intent`/JSON | Don't write an extension that duplicates a stdlib member — it will be shadowed |
| Scoping extensions to a package/file so imports are explicit | Avoid one global `Extensions.kt`; group by receiver type in named files |

### 10 · 🔍 How to observe it
- Decompile the caller: an extension call is `StringExtKt.isValidEmail(s)` — a static
  invocation with the receiver as argument. Nothing on `String` changed.
- Ctrl/Cmd-click the call: the IDE navigates to the *statically resolved* declaration. If that
  is not the one you expected, you have a shadowing problem.
- The IDE inspection *"Extension is shadowed by a member"* is a warning by default — raise it
  to an error in strict modules.
- APK Analyzer: extension facades appear as `…Kt` classes; their method count is the real cost.

### 11 · 📚 References
- <https://kotlinlang.org/docs/extensions.html>
- <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- <https://developer.android.com/kotlin/style-guide>

An extension has a receiver, the value before the dot. A lambda can have one too, which is what makes `apply { … }` work. First, lambdas properly.

---

## Function types, SAM conversion, fun interface and invoke

You passed lambdas to `filter` and `map`. A lambda is a value, so it has a type, and you can store it, return it or accept it in your own functions:

```kotlin
fun applyOffer(price: Int, offer: (Int) -> Int): Int = offer(price)

fun percentOff(percent: Int): (Int) -> Int = { price -> price - price * percent / 100 }

fun main() {
    val tenOff: (Int) -> Int = { it - 10 }
    println(applyOffer(120, tenOff))
    println(applyOffer(120, percentOff(25)))
    println(applyOffer(120) { 99 })
}
```

```text
110
90
99
```

`(Int) -> Int` is a **function type**: takes an `Int`, gives an `Int`. A function that accepts or returns another function is a **higher-order function**. `percentOff(25)` returns a lambda that remembers `percent` after `percentOff` has finished; we say the lambda **captures** it. When the last parameter is a function, the braces may go after the round brackets, as in the final line. That is why so much Android code looks like `button.setOnClickListener { … }`.

### 1 · In one line
**A lambda is a value of a function type. Compiled, it is either copied into the function that
uses it (`inline`) or turned into an object whose `invoke` method is your code.**

### 2 · The problem it solves
Java's answer to "pass behaviour" was the anonymous inner class: eight lines of ceremony for
one line of logic, plus a captured-`this` reference that leaks the enclosing Activity. Java 8
lambdas improved the syntax but only for **single-abstract-method interfaces** — you could not
declare a variable of type "function taking an Int and returning a String" without inventing an
interface for it.

### 3 · Example

```kotlin
// ── fun interface: a NAME for a behaviour, with lambda syntax retained ────
fun interface RetryPolicy {
    fun shouldRetry(attempt: Int, cause: Throwable): Boolean
    companion object {
        val NetworkOnly = RetryPolicy { attempt, cause -> attempt < 3 && cause is IOException }
        val Never = RetryPolicy { _, _ -> false }
    }
}
// vs `typealias RetryPolicy = (Int, Throwable) -> Boolean`, which gives you the same
// call syntax but no name in stack traces, no defaults, and no companion.

// ── invoke: a use case that reads like a function ────────────────────────
class ObserveUnreadCount @Inject constructor(private val dao: MessageDao) {
    operator fun invoke(folderId: FolderId): Flow<Int> = dao.unreadCount(folderId.raw)
}
val counts = observeUnreadCount(inbox)         // → observeUnreadCount.invoke(inbox)

// ── Capture shapes, and the one that allocates a box ─────────────────────
fun installCounters(button: Button) {
    val label = button.text.toString()          // val → plain final field
    var clicks = 0                              // var → Ref.IntRef BOX, shared with lambda
    button.setOnClickListener {
        clicks++                                // reads/writes the IntRef's `element`
        Log.d("ui", "$label clicked $clicks times")
    }
    // Roughly:    Ref.IntRef clicks = new Ref.IntRef();
    //             button.setOnClickListener(v -> onClick(clicks, label));
}

// ── 🔴 The Android leak: a lambda capturing `this` outliving the screen ───
class FeedActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        EventBus.register { event -> updateUi(event) }   // captures `this` (FeedActivity)
        //                          ^ the lambda class holds a FeedActivity field.
        //                            EventBus is a singleton → Activity never collected.
    }
    private fun updateUi(e: Event) {}
}
// FIXED: unregister in onDestroy, or scope collection to the lifecycle:
class FeedActivityFixed : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                EventBus.events.collect { updateUi(it) }   // cancelled with the lifecycle
            }
        }
    }
    private fun updateUi(e: Event) {}
}

// ── Keep one instance yourself when it is used often ─────────────────────
private val byName = Comparator<User> { a, b -> a.name.compareTo(b.name) }  // created once
fun sort(list: List<User>) = list.sortedWith(byName)                        // reused each call

// ── Function references ──────────────────────────────────────────────────
val ids  = users.map(User::id)                  // unbound: (User) -> UserId
val send = analytics::track                     // bound: captures `analytics`
val make = ::UserId                             // constructor reference: (String) -> UserId
```

### 4 · Why it was designed this way
Kotlin made function types **first-class**: `(Int) -> String` is a type you can name, store,
return, and compose. On the JVM that has to become *something*, so the compiler maps it to
`kotlin.jvm.functions.FunctionN`. `inline` (see [inline](#inline-noinline-crossinline-and-reified))
then removes the object entirely in the common case.

`fun interface` exists because a bare function type carries no meaning: `(Int, Throwable) -> Boolean`
tells a reader nothing, while `RetryPolicy` does. It gives you a nominal type with
documentation, a name in stack traces, and the ability to add default methods — while keeping
lambda syntax at the call site.

### 5 · 🏗️ How it works internally
- `(A) -> B` is `kotlin.jvm.functions.Function1<A, B>` with a single `invoke(A): B`. Arities
  0–22 are declared; beyond that `FunctionN` with an array is used.
- A **non-inlined** lambda puts your code in a private method and creates an object that calls
  it. Since Kotlin 2.0 the bytecode asks the runtime to build that object's class with an
  instruction called `invokedynamic`. Older versions wrote a class for each lambda, and still do
  with `-Xlambdas=class`.
- **Capture shapes:**

| Captured | Representation |
|---|---|
| `val` / effectively-final local | a `final` field on the lambda class, assigned in its constructor |
| **`var` local** | a `kotlin.jvm.internal.Ref.ObjectRef` / `Ref.IntRef` / … wrapper object; the lambda holds the *box*, so both sides see mutations |
| `this` (member access) | a field holding the enclosing instance — **this is how a lambda leaks an Activity** |
| nothing | no fields. A desktop JVM reuses one instance. Do not count on that on Android: in the check described below, D8 output created a new object each time the line ran |

- **What Android does with it.** ART has no `LambdaMetafactory`, the piece of the JVM that
  builds lambda classes at run time. So D8 and R8 replace each such instruction with a real
  class, at every API level. Replacing a newer feature with older equivalents is called
  **desugaring**. To see it, we compiled a function containing three lambdas with Kotlin 2.5.0.
  D8 (8.10, debug) produced three classes, `LKt$$ExternalSyntheticLambda0` to `…2`. R8
  (release) merged them into one. So count one class per lambda in a debug build and fewer in a
  release build, and measure if it matters.
- **SAM conversion** applies to Java interfaces automatically and to Kotlin interfaces only if
  they are declared `fun interface`. A `fun interface` has exactly one abstract member and may
  have any number of default/`companion` members.
- **`operator fun invoke`** makes any object callable with `()` — a plain convention, not a
  function type. `useCase(userId)` compiles to `useCase.invoke(userId)`.
- **Function references** (`::topLevel`, `obj::method`, `String::length`, `::ClassName` for a
  constructor) create the same kind of object; bound references (`obj::method`) capture the
  receiver.

### 6 · ⚠️ Caveats & gotchas
- **Non-inlined lambdas become dex classes.** A screen with 30 click listeners and callbacks
  is 30 small classes in a debug build. R8 merges many of them for release, so judge the cost
  there and only if start-up or size is a measured problem.
- **Capturing `this` implicitly.** Referencing *any* member (a property, a method, even a
  string resource helper) inside a lambda captures the enclosing instance. There is nothing at
  the call site indicating this.
- **`var` capture costs a `Ref` box** and makes the variable shared mutable state across
  whatever thread runs the lambda.
- **SAM conversion does not apply to Kotlin interfaces** unless declared `fun interface` — a
  frequent "why doesn't the lambda compile here?" moment when migrating an interface.
- **Ambiguity with overloads:** a Java method overloaded on two SAM types cannot be
  disambiguated by a bare lambda; name the type you mean in front of it: `Xxx { … }`.
- **`fun interface` cannot have state** (no constructor properties) and must have exactly one
  abstract member — adding a second abstract member is a breaking change for every lambda call
  site.
- **`typealias` for a function type gives no runtime identity.** `typealias Validator = (Form) -> Boolean`
  and `typealias Sanitiser = (Form) -> Boolean` are the *same* type; you cannot overload on them.

### 7 · 🧠 Misconceptions
- *"Kotlin lambdas use `invokedynamic` on Android, so they need no class."* The bytecode does,
  but D8 and R8 replace it with real classes, which R8 may then merge.
- *"Lambdas always allocate."* Inlined lambdas produce no object at all, and most standard
  collection functions inline theirs. A capturing, non-inlined lambda allocates every time the
  line that creates it runs.
- *"`fun interface` is just a typealias with extra steps."* It is a real nominal type: it can
  have default methods and a companion, appears by name in stack traces and profiler output,
  and can be overloaded on.
- *"`operator fun invoke` makes my class a function type."* It gives call syntax only. The class
  is not assignable to `(A) -> B`.
- *"Method references are free."* `obj::method` allocates a bound reference object, just like a
  capturing lambda.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| First-class function types compose and store without inventing interfaces | Each non-inlined lambda becomes a class in the dex, though R8 merges many |
| Passing one to an inline function costs no object | Capturing `this` is implicit and is a very common source of Android leaks |
| SAM conversion keeps Java-callback interop terse | Only works for Java interfaces and Kotlin `fun interface`s |
| `fun interface` gives a documented, named, stack-trace-visible contract | Adding a second abstract member breaks every lambda call site |
| `operator invoke` makes single-purpose use cases read naturally | Hides the type at the call site; navigation and search get harder |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Bare function types for local, obvious, short-lived callbacks | Use `fun interface` when the behaviour has a domain name or needs defaults |
| `fun interface` for public API callbacks (retry policies, formatters, interceptors) | Don't use it for a contract that may grow a second method — use a normal interface |
| `operator invoke` for single-responsibility use case classes | Don't use it on multi-purpose classes; `repo()` tells the reader nothing |
| Method references (`User::id`) where they read better than a lambda | Bound references (`obj::method`) allocate — avoid in per-item loops |
| Lifecycle-scoped coroutine collection for long-lived callbacks | Never register a `this`-capturing lambda with a process-wide singleton without unregistering |

### 10 · 🔍 How to observe it
- In the decompiled bytecode, look for `invokedynamic` creating a `FunctionN`: each one is a
  lambda that was not inlined.
- APK Analyzer: expand a package in the debug APK and count the `$$ExternalSyntheticLambda…`
  classes, then look at the same package in the release APK to see what R8 merged.
- Decompile a `var`-capturing lambda to see `Ref.IntRef` / `Ref.ObjectRef` construction at the
  capture site.
- LeakCanary's leak trace names the lambda class (`FeedActivity$$ExternalSyntheticLambda0`) and
  its field, such as `f$0`, that holds the Activity. That proves an implicit `this` capture.

### 11 · 📚 References
- <https://kotlinlang.org/docs/lambdas.html>
- <https://kotlinlang.org/docs/fun-interfaces.html>
- <https://developer.android.com/studio/write/java8-support>
- <https://kotlinlang.org/docs/functions.html>

You can now read the signature `fun <T> T.apply(block: T.() -> Unit): T`: an extension on any type, taking a lambda whose receiver is that object. The five scope functions are all variations of it.

---

## Scope functions

Setting up an object often means repeating its name on every line. The five **scope functions** `let`, `run`, `with`, `apply` and `also` run a block of code "inside" an object to avoid that.

```kotlin
class Order {
    var customer = ""
    var total = 0
}

fun main() {
    val order = Order().apply {
        customer = "Asha"        // means this.customer
        total = 65
    }
    val phone: String? = null
    println(order.customer)
    println(phone?.let { "Call $it" } ?: "No phone")
}
```

```text
Asha
No phone
```

`apply` gives you back the object you configured. `let` gives you back whatever the block produced, and `?.` in front means it runs only when there is a value. Learn those two first; the other three are variations.

### 1 · In one line
**Five small functions that run a block on an object. They differ in two ways only: whether the
block calls the object `this` or `it`, and whether you get back the object or the block's result.**

### 2 · The problem it solves
Two recurring shapes of noise. First, configuring an object required a temporary variable and
a repeated name (`Paint p = new Paint(); p.setAntiAlias(true); p.setColor(WHITE);`). Second,
null-safe chaining required either nested `if (x != null)` blocks or repeated `?.` on the same
expression, each re-evaluating it.

### 3 · Example

```kotlin
// ── apply: build-and-configure, returns the receiver ──────────────────────
val titlePaint = Paint().apply {
    isAntiAlias = true
    color = ContextCompat.getColor(context, R.color.title)
    textSize = 48f
}   // type is Paint

// ── also: side effect inside a chain, receiver still flows ────────────────
fun buildRequest(url: String) = Request.Builder().url(url).build()
    .also { Log.d("Net", "→ ${it.method} ${it.url}") }     // returns the Request

// ── let: null-safe TRANSFORM (note it returns something different) ────────
val header: String = user.displayName?.trim()?.takeIf { it.isNotEmpty() }
    ?.let { "Welcome back, $it" }
    ?: "Welcome"

// ── `let` survives a mutable var where a smart cast cannot ───────────────
class Session { var token: String? = null }
fun use(session: Session) {
    // if (session.token != null) session.token.length   // ✗ smart cast impossible: `var`
    session.token?.let { it.length }                     // ✅ `it` is a stable local
}

// ── with: several calls on an existing receiver, returns a result ─────────
val summary = with(order) {
    "${items.size} items · ${total.format()} · ships ${estimatedDelivery.toLocalDate()}"
}

// ── run: receiver access AND a result (apply's sibling) ───────────────────
val isValid = credentials.run { username.isNotBlank() && password.length >= 8 }

// ── run without a receiver: scope a temporary computation ─────────────────
val dispatcher = run {
    val cores = Runtime.getRuntime().availableProcessors()
    Dispatchers.IO.limitedParallelism(cores.coerceIn(2, 8))
}

// ── 🔴 The readability failure everyone eventually writes ─────────────────
val result = data?.let { d ->
    d.items.also { items -> cache.put(d.id, items) }.let { items ->
        items.filter { it.visible }.apply { Log.d("x", "$size visible") }
    }
} ?: emptyList()
// Four scope functions, three shadowed lambda parameters, one unreadable expression.
// 🟢 Rewrite with named locals. Scope functions are for removing noise, not adding it.
val visible = if (data == null) emptyList() else {
    cache.put(data.id, data.items)
    data.items.filter { it.visible }
}
```

### 4 · Why it was designed this way
Rather than five ad-hoc helpers, the design is a **2×2 grid plus one non-extension variant**.
That regularity is why the names are memorable once you learn the axes and confusing when you
learn them one at a time. All five are `inline`, so there is no lambda object, and all five carry a
[contract](#contracts), a note telling the compiler that the block runs exactly once. That is
why you can assign a `val` inside the block and use it afterwards.

### 5 · 🏗️ How it works internally

| Function | Receiver in lambda | Returns | Extension? | Signature shape |
|---|---|---|---|---|
| `let` | `it` (argument) | lambda result | yes | `fun <T, R> T.let(block: (T) -> R): R` |
| `run` | `this` | lambda result | yes | `fun <T, R> T.run(block: T.() -> R): R` |
| `run` (no receiver) | — | lambda result | no | `fun <R> run(block: () -> R): R` |
| `with` | `this` | lambda result | **no** (takes the value as an argument) | `fun <T, R> with(receiver: T, block: T.() -> R): R` |
| `apply` | `this` | **the receiver** | yes | `fun <T> T.apply(block: T.() -> Unit): T` |
| `also` | `it` (argument) | **the receiver** | yes | `fun <T> T.also(block: (T) -> Unit): T` |

**The decision table:**

| You want to… | Use | Because |
|---|---|---|
| Configure a new object and keep it | `apply` | returns the receiver; `this` makes property assignment terse |
| Do a side effect (log/validate) and keep the object in a chain | `also` | returns the receiver; `it` keeps the outer `this` visible |
| Transform a value into a different value | `let` | returns the lambda result; `it` reads clearly for a transformation |
| Run a block against a receiver and return a *result* | `run` | returns the lambda result with `this` access |
| Group several calls on an existing object without an extension call | `with` | takes the receiver as an argument; reads as a block header |
| Null-safe transform | `?.let` | the `?.` short-circuits; the lambda only runs on non-null |
| Scope a temporary computation to a local block | `run { }` (no receiver) | gives a block that is an expression |

**Contracts:** all five declare `callsInPlace(block, InvocationKind.EXACTLY_ONCE)`. That is
what makes this legal:
```kotlin
val config: Config
someValue.let { config = Config(it) }    // compiler knows `config` is assigned exactly once
```
Without the contract, the compiler could not prove single assignment to a `val`.

**Smart-cast interaction:** `it` in `let` is a **new local** of the non-null type, so
`x?.let { it.length }` works even when `x` is a mutable `var` that a smart cast could not
survive. This is `let`'s most under-appreciated property.

### 6 · ⚠️ Caveats & gotchas
- **Nested `it` shadows.** Two nested `let`/`also` blocks both bind `it`; the inner one wins
  silently. Always name the parameter when nesting (`let { user -> … }`).
- **A local variable wins over the receiver's property.** If a local `var name` is in scope, then
  `name = x` inside `apply` changes the local and leaves the object untouched. Write
  `this.name = x` when the names could clash.
- **`?.let` on a whole chain vs on one link.** `a?.b?.let { … }` runs the block if `a?.b` is
  non-null; `a?.let { it.b }` runs it if `a` is non-null and can still yield null.
- **`also` for validation hides the throw.** `.also { require(it.isValid) }` inside a long
  chain makes the failure point hard to locate in a stack trace.
- **`run`/`with` are easy to confuse.** `with(x) { }` and `x.run { }` are semantically the
  same; `with` is not an extension, so it cannot be used null-safely (`x?.run { }` works,
  `with(x?)` does not).
- **`apply` returning the receiver hides mistakes.** If the lambda's last expression computes
  something you meant to return, `apply` discards it — you get the receiver instead, and the
  types often still line up.

### 7 · 🧠 Misconceptions
- *"`let` is for null safety."* `let` is a transform. The null safety comes from `?.` in front
  of it; `x.let { }` on a non-null `x` has nothing to do with nulls.
- *"They cost an object per call."* All five are `inline`; there is no lambda object and no
  extra frame in the compiled code.
- *"`apply` and `also` are interchangeable."* Both return the receiver, but `apply` binds
  `this` (good for assignment) and `also` binds `it` (good when you still need the outer
  `this`, e.g. inside a class's method).
- *"Using scope functions is more idiomatic."* Kotlin's own style guidance favours clarity; a
  named local variable is often better than a chain of scoped blocks.
- *"`run` and `with` differ in what they return."* They return the same thing. They differ in
  *how the receiver is supplied* (extension vs argument).

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Zero runtime cost — all inline | The bytecode is duplicated at each call site, like any inline function |
| `callsInPlace` contracts keep `val` initialisation and smart casts working inside the lambda | The rules are invisible; nothing at the call site explains why one form smart-casts and another doesn't |
| `?.let` gives a stable non-null local where smart casts fail | Nested `it` shadowing produces bugs that compile cleanly |
| Configuration blocks (`apply`) read close to a DSL | Chaining three or more turns into write-only code |
| One consistent 2×2 model to learn | Beginners learn them one at a time and never see the model |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `apply` to configure a freshly constructed object | If the object needs 10+ settings, use a `Builder` or named constructor arguments |
| `?.let` for a null-safe transform producing a different type | Use `?:` when you just need a default — `x ?: default` beats `x?.let { it } ?: default` |
| `also` for a single log/metric/validation inside a chain | If the side effect is important, put it on its own statement so the stack trace names it |
| `with` to group several calls on one existing receiver | Don't nest `with` — use named locals |
| `run { }` (no receiver) to scope a multi-line initialiser expression | Don't use scope functions to avoid a `val` — a named variable is more readable, not less |

### 10 · 🔍 How to observe it
- Decompile any `apply`/`let` call: the lambda body appears inline in the caller with no
  `Function1` class — proof of the zero-cost claim.
- Hover the `it` in a nested chain; the IDE tells you which lambda it belongs to, which is the
  fastest way to spot shadowing.
- The stdlib sources (Ctrl/Cmd-click `let`) show the `contract { callsInPlace(...) }`
  declaration directly.
- IDE inspections *"Scope function can be simplified"* / *"Redundant `let`"* catch the most
  common misuse mechanically.

### 11 · 📚 References
- <https://kotlinlang.org/docs/scope-functions.html>
- <https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.contracts/>
- <https://developer.android.com/kotlin/style-guide>

Everything so far assumed that the work succeeds. The last everyday topic is what to do when it does not.

---

## Exceptions, Result and runCatching

A customer types a quantity. `"2"` is fine, `"two"` is not. `toInt()` reports the problem by **throwing** an exception: it stops immediately, and control jumps to the nearest `catch` that accepts that kind of exception.

```kotlin
fun quantity(text: String): Int =
    try {
        text.toInt()
    } catch (e: NumberFormatException) {
        println("Not a number: $text")
        1
    } finally {
        println("checked $text")
    }

fun main() {
    println(quantity("2"))
    println(quantity("two"))
}
```

```text
checked 2
2
Not a number: two
checked two
1
```

`finally` runs whichever way the block ends, so it is the place to close files. `try` is an expression, so its last value is the result. If nothing catches the exception, the app crashes and the crash report shows the **stack trace**, the list of calls that led there.

Use an exception for something the calling code did not expect. A mistyped quantity is ordinary, so `text.toIntOrNull()`, which returns null instead of throwing, is the better tool here. This section is about making that choice well, and about one mistake that breaks coroutines. A **coroutine**, taught in [chapter 03](03-coroutines-and-flow.md), is a piece of work that can pause and be cancelled. Skim the coroutine paragraphs now and reread them after that chapter.

### 1 · In one line
**Throw when something unexpected happens; return a value that describes the failure when it is
an ordinary outcome. `runCatching` turns every exception into a value, including the one
coroutines use to stop, so keep it out of `suspend` code.**

### 2 · The problem it solves
Java has **checked exceptions**: a method must list what it throws, and callers must catch those
or list them too. They promised compile-time failure handling and delivered three anti-patterns:
`catch (Exception e) {}` swallowing everything, `throws Exception` propagating up every
signature until it meant nothing, and wrapper exceptions that lost the original stack. They
also do not compose with generics or lambdas — `Stream.map` cannot accept a lambda that
throws a checked exception, which is why Java 8's functional interfaces spawned an entire
genre of "unchecked wrapper" utilities.

Meanwhile, *expected* failures (a 404, an invalid form, an offline device) were being modelled
as exceptions, which is control flow via stack unwinding: expensive, non-exhaustive, and
invisible in the type signature.

### 3 · Example

```kotlin
// ══ 🔴 THE BUG: runCatching in suspend code kills cancellation ═══════════
class UserRepository(private val api: UserApi) {
    suspend fun load(id: UserId): Result<User> = runCatching { api.user(id.raw) }
    //                                           ^^^^^^^^^^^ catches Throwable,
    //                                           including CancellationException
}
// Symptom in production: the user leaves the screen and viewModelScope is cancelled.
// The request is aborted, but load() returns a "failure", so the caller logs an error
// and shows "Something went wrong" for a screen the user closed on purpose.

// ══ 🟢 FIX A: explicit try/catch that rethrows cancellation FIRST ════════
suspend fun loadFixed(api: UserApi, id: UserId): Result<User> = try {
    Result.success(api.user(id.raw))
} catch (e: CancellationException) {
    throw e                                  // ← must be first; it IS an Exception
} catch (e: Exception) {
    // Deliberately Exception, not Throwable: OOM/StackOverflow/LinkageError mean
    // the VM state is broken and must not be converted into a domain failure.
    Result.failure(e)
}

// ══ 🟢 FIX B: one shared, cancellation-safe helper ═══════════════════════
suspend inline fun <T> suspendRunCatching(block: () -> T): Result<T> = try {
    Result.success(block())
} catch (e: CancellationException) {
    throw e
} catch (e: Exception) {
    Result.failure(e)
}
// Ban `runCatching` in suspend code with a lint/Detekt rule and use this instead.

// ══ 🟢 FIX C (often best): a sealed outcome for EXPECTED failures ════════
sealed interface UserResult {
    data class Found(val user: User) : UserResult
    data object NotFound : UserResult                    // a 404 is not exceptional
    data class Offline(val cachedAt: Long?) : UserResult
    data class Unexpected(val cause: Throwable) : UserResult
}
// `when (result)` is exhaustive; the caller cannot forget the offline case.
// Contrast with Result<User>, where every caller must re-inspect the Throwable
// to decide whether it was a 404, a timeout, or a parse failure.

// ══ Custom exceptions: specific, contextual, and NOT for UI state ════════
class PaymentDeclinedException(
    val declineCode: String,
    val retryable: Boolean,
    cause: Throwable? = null,
) : Exception("Payment declined: $declineCode", cause)
// 🟢 Carries structured data, preserves `cause`, and is genuinely exceptional.
// 🔴 Do NOT use exceptions for "the form is invalid" — that is expected state.

// ══ Throwable at a documented boundary — the ONE legitimate case ═════════
val previous = Thread.getDefaultUncaughtExceptionHandler()   // Crashlytics' own, if installed
Thread.setDefaultUncaughtExceptionHandler { thread, throwable ->
    // Documented policy: a quick note in a local file, then hand over to the previous
    // handler, which reports the crash and ends the process. We do NOT continue running.
    // Do not also call recordException(): the same crash would be reported twice.
    try { crashNotes.write(throwable) } finally { previous?.uncaughtException(thread, throwable) }
}
```

### 4 · Why it was designed this way
Kotlin's argument, stated by the language designers, is that checked exceptions do not scale:
in a large codebase the `throws` clauses are either over-broad (useless) or churn constantly
(painful), and the empty-catch anti-pattern is the observed result. Removing them makes
*expected* failures a modelling decision instead: return a sealed type or a `Result`.

`Result<T>` is a `@JvmInline value class` over `Any?` — success stores the value directly,
failure stores a `Result.Failure` holder — so it does not allocate a wrapper for the success
path. Kotlin 1.3 did not allow it as a return type; that restriction was removed in 1.5.

### 5 · 🏗️ How it works internally
- `throw` has type `Nothing`, so it is an expression usable anywhere (see
  [Type system](#type-system-any-unit-nothing)).
- Kotlin emits **no** `throws` clauses; `@Throws` adds them for Java (see
  [Java interop](#java-interop)).
- `Result<T>` is `@JvmInline value class Result<out T>(val value: Any?)`. Success stores `T`
  directly; failure stores an internal `Failure(exception)` object. Consequences: it boxes in
  generic and nullable positions like any value class, so `Result<Result<T>>` wraps the inner one.
- **`runCatching { }` is `try { Result.success(block()) } catch (e: Throwable) { Result.failure(e) }`.**
  It catches **`Throwable`** — which includes `CancellationException`, `OutOfMemoryError`,
  `StackOverflowError`, and `LinkageError`.
- **Why catching `CancellationException` is a correctness bug.** Structured concurrency
  implements cancellation by throwing `CancellationException` from suspension points. A
  coroutine is cancelled *cooperatively*: the exception is supposed to travel up through your
  code and end it. If `runCatching` converts it into a `Result.failure`, the coroutine goes on
  and runs the "failure" path. It stops only at the next suspension point, which throws again.
  Everything in between still happens: an error message, a write to a cache, or, in a loop that
  catches each time, another round of work.
- **Why `catch (t: Throwable)` is worse than `catch (e: Exception)`.** `Error`s
  (`OutOfMemoryError`, `StackOverflowError`, `LinkageError`, `VerifyError`) signal that the VM
  or the class loading state is broken. Continuing after one produces corrupted state and
  crash reports blamed on the wrong code. Catch `Exception`; catch `Throwable` only at a
  documented last-chance boundary (a top-level crash handler, a plugin sandbox) that
  immediately reports and terminates.
- `Result` and `runCatching` are **not** coroutine-aware by design; `kotlinx.coroutines`
  deliberately does not provide a "safe runCatching", so the ergonomics push you to write one.

### 6 · ⚠️ Caveats & gotchas
- **`runCatching` is unsafe in *any* suspend function or coroutine body.** This includes
  `Flow.map { runCatching { … } }` and `withContext { runCatching { … } }`.
- **`CancellationException` extends `IllegalStateException`, which extends `Exception`** —
  so `catch (e: Exception)` catches it too. The rethrow clause must come **first**.
- **A timeout is a kind of cancellation.** `withTimeout` throws `TimeoutCancellationException`, a
  subclass of `CancellationException`, so the "rethrow cancellation" rule rethrows timeouts too.
  If a timeout is an outcome you want to handle, use `withTimeoutOrNull` and check for null.
- **`Result.getOrThrow()` inside a coroutine re-throws a swallowed `CancellationException`
  later, in the wrong place**, producing a cancellation that appears to come from unrelated code.
- **`Result` in a public API forces every consumer to unpack a `Throwable`** to decide what
  happened. That is strictly worse than a sealed type for *expected* domain outcomes.
- **`Result` boxes in generic positions** (`List<Result<T>>`, `Flow<Result<T>>`) like any
  value class.
- **`try/finally` and cancellation:** cleanup in a `finally` block inside a cancelled coroutine
  cannot itself suspend — use `withContext(NonCancellable) { }` for suspending cleanup.
- **`@Throws` implies a contract.** Once a Java caller compiles a `catch` against it, removing
  the annotation is a source-breaking change for them.

### 7 · 🧠 Misconceptions
- *"`runCatching` is the idiomatic Kotlin `try/catch`."* It is a `Throwable`-catching helper
  designed for non-coroutine code. In suspend code it is a cancellation bug.
- *"`CancellationException` is an error."* It is a **control-flow signal**. Reporting it to
  Crashlytics pollutes your crash-free rate with normal navigation.
- *"Catching `Throwable` is just being thorough."* It converts VM-level failures into domain
  failures and produces misattributed crash reports.
- *"`Result` is Kotlin's `Either`."* `Result`'s failure side is fixed to `Throwable`. A real
  `Either<DomainError, T>` (or a sealed type) can carry a typed, exhaustive error.
- *"No checked exceptions means Kotlin ignores error handling."* It moves it into the **type
  system** — sealed outcomes, nullable returns, `Result` — instead of the signature.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| No `throws` pollution; lambdas and generics compose freely | Nothing in a signature tells you what a function throws — you must read it or its docs |
| `Result` is a value class: no wrapper allocation on the success path | Boxes in `List<Result<T>>`/`Flow<Result<T>>`, like any value class |
| `runCatching` reads well for genuinely non-cancellable, non-suspend work | Catches `Throwable`, so it is a correctness bug in coroutines and hides `Error`s |
| Sealed outcomes give exhaustive, typed, self-documenting failures | More code to write than `Result`, and adding a case is source-breaking |
| Custom exceptions can carry structured, actionable data | Overusing exceptions for expected states is control flow by stack unwinding |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| **Sealed outcome** types for expected domain failures (404, offline, validation) | Don't throw for expected states — the caller cannot exhaustively handle a `Throwable` |
| `Result`/`runCatching` in **non-suspend** boundary code (parsing, I/O adapters) | Never `runCatching` in suspend code — use a cancellation-safe wrapper |
| `try { } catch (e: CancellationException) { throw e } catch (e: Exception) { }` in coroutines | Don't `catch (t: Throwable)` unless it is a documented last-chance boundary |
| Custom exceptions with structured fields for genuinely exceptional conditions | Don't use exception *type* as a UI state discriminator |
| `@Throws` on Kotlin APIs Java must catch | Don't add `@Throws` speculatively — it becomes a contract |
| `withContext(NonCancellable)` for suspending cleanup in `finally` | Don't do suspending work in a plain `finally` in cancellable code |

### 10 · 🔍 How to observe it
- **Grep for the bug:** `runCatching` inside any `suspend fun` or `flow { }` — a Detekt/lint
  rule banning it in coroutine code catches it at review time.
- **Test it:** launch the work in `runTest`, cancel the job, and assert that nothing after the
  call ran: no error state, no log line. Checking `job.isCancelled` is not enough. It is `true`
  even when the exception was swallowed.
- Crashlytics filtered by `CancellationException`/`JobCancellationException` — any occurrences
  mean cancellation is being reported as a crash somewhere.
- Decompile a `Result`-returning function: the JVM return type is `Object` (the value class's
  underlying type), with `Result.box-impl`/`unbox-impl` at the boundaries.
- `kotlinx-coroutines-debug` / `-Dkotlinx.coroutines.debug` adds coroutine names to stack
  traces, making "which scope was this cancelled from?" answerable.

### 11 · 📚 References
- <https://kotlinlang.org/docs/exceptions.html>
- <https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/run-catching.html>
- <https://developer.android.com/kotlin/coroutines>
- <https://developer.android.com/topic/libraries/architecture/coroutines>

**A first reading can stop here.** You have the Kotlin that most app code is made of. Do exercises [1 to 3](#exercises), then go on to [chapter 02](02-kotlin-stdlib-and-apis.md). Come back for Part 2 when you write code for others to reuse.

---

## Operator overloading and conventions

Adding two amounts with `a + b` is easier to read than `a.plus(b)`. In Kotlin they are the same thing, and you can offer `+` for your own types by writing a function with the right name:

```kotlin
data class Money(val paise: Long) {
    operator fun plus(other: Money) = Money(paise + other.paise)
    operator fun times(count: Int) = Money(paise * count)
}

fun main() {
    val tea = Money(2_000)
    val samosa = Money(2_500)
    println(tea * 2 + samosa)
}
```

```text
Money(paise=6500)
```

`operator` tells the compiler that `plus` may be written as `+`. Multiplication still happens before addition, because you can supply the function but cannot change the grammar. (`2_000` is just 2000; underscores make long numbers easier to read.)

### 1 · In one line
**An operator is another spelling of a function with a fixed name: `a + b` is `a.plus(b)`,
`a[k]` is `a.get(k)`, and `x in c` is `c.contains(x)`.**

### 2 · The problem it solves
Java can only use `+`, `<`, `[]` on built-in types. `BigDecimal` arithmetic reads as
`a.add(b).multiply(c)`; `Duration` maths is a method chain; and every domain numeric type
(`Money`, `Dp`, `Px`, `Bytes`) is verbose exactly where it is used most. Meanwhile C++-style
unrestricted overloading is famously abusable (`<<` for stream output).

### 3 · Example

```kotlin
// ── A domain numeric type where operators genuinely improve the call site ─
@JvmInline
value class Cents(val amount: Long) : Comparable<Cents> {
    operator fun plus(other: Cents) = Cents(amount + other.amount)
    operator fun minus(other: Cents) = Cents(amount - other.amount)
    operator fun times(quantity: Int) = Cents(amount * quantity)
    override fun compareTo(other: Cents) = amount.compareTo(other.amount)
    override fun toString(): String = BigDecimal.valueOf(amount, 2).toPlainString()   // 505 → 5.05
}
val subtotal = lineItems.fold(Cents(0)) { acc, item -> acc + item.price * item.quantity }
if (subtotal > freeShippingThreshold) { /* `>` → compareTo */ }

// ── get/set/contains/iterator on a wrapper over a framework type ─────────
class Args(private val bundle: Bundle) : Iterable<String> {
    operator fun get(key: String): String? = bundle.getString(key)
    operator fun set(key: String, value: String) { bundle.putString(key, value) }
    operator fun contains(key: String) = bundle.containsKey(key)
    override fun iterator(): Iterator<String> = bundle.keySet().iterator()
}
val args = Args(intent.extras ?: Bundle())
args["referrer"] = "push"
args["user_id"]?.let { load(it) }          // the key may exist and still hold null
if ("referrer" in args) Log.v("args", "came from a link")
for (key in args) Log.v("args", key)

// ── rangeTo as an extension on a type you don't own ──────────────────────
// Shown for its shape. The standard library already gives every Comparable type a `..`,
// LocalDate included, so in real code you would leave this one out.
operator fun LocalDate.rangeTo(other: LocalDate) = object : ClosedRange<LocalDate> {
    override val start get() = this@rangeTo
    override val endInclusive get() = other
}
val thisWeek = monday..sunday
if (order.placedOn in thisWeek) { /* ClosedRange.contains */ }

// ── 🔴 THE `+=` TRAP: same syntax, O(n) vs O(1) ─────────────────────────
val mutable: MutableList<Item> = mutableListOf()
var immutable: List<Item> = emptyList()
repeat(10_000) { i ->
    mutable += Item(i)      // → mutable.plusAssign(Item)  — amortised O(1), no copy
    immutable += Item(i)    // → immutable = immutable.plus(Item) — allocates a NEW
}                           //   ArrayList and copies EVERYTHING: 0 + 1 + … + 9,999,
                            //   about 50 million element copies in total. O(n²).
// "O(1)" means the cost of one step stays the same as the list grows; "O(n)" means it
// grows with the length n; "O(n²)" is an O(n) step repeated n times.

// ── 🔴 Operators that hide expensive work ────────────────────────────────
class RemoteConfig {
    operator fun get(key: String): String = blockingFetchFromNetwork(key)  // 🔴
}
// `config["theme"]` looks like a map read and is a network call on the calling thread.
// 🟢 Name it what it is: `suspend fun fetch(key: String): String`.
```

### 4 · Why it was designed this way
Kotlin takes a middle path: **a fixed, closed set of operators**, each mapped to a
**specifically named** function, and each opted into with the `operator` keyword. You cannot
invent `<=>`, you cannot change precedence or associativity, and you cannot accidentally
overload — the name and the keyword are both required. That keeps the reader's model intact:
`+` is always `plus`, and `plus` is always what `+` does.

`componentN` follows the same convention model, which is why destructuring works for data
classes, `Map.Entry`, `Pair`, and anything you add `component1`/`component2` to.

### 5 · 🏗️ How it works internally

| Syntax | Compiles to | Notes |
|---|---|---|
| `a + b` / `a - b` / `a * b` / `a / b` / `a % b` | `a.plus(b)` / `minus` / `times` / `div` / `rem` | |
| `a += b` | `a.plusAssign(b)` if that exists, otherwise `a = a.plus(b)` | if both would work, because `a` is a `var`, it is a compile error |
| `a[i]` / `a[i] = v` | `a.get(i)` / `a.set(i, v)` | any arity: `a[x, y]` → `get(x, y)` |
| `a(x)` | `a.invoke(x)` | |
| `x in c` / `x !in c` | `c.contains(x)` | note the **reversed** receiver |
| `a..b` / `a..<b` | `a.rangeTo(b)` / `a.rangeUntil(b)` | |
| `-a` / `+a` / `!a` | `a.unaryMinus()` / `unaryPlus()` / `not()` | |
| `a++` / `a--` | `a.inc()` / `a.dec()` | must return the receiver's type |
| `a == b` | `a?.equals(b) ?: (b === null)` | **not** `operator`-overloadable separately; override `equals` |
| `a < b` etc. | `a.compareTo(b) < 0` | requires `operator fun compareTo` |
| `val (x, y) = p` | `p.component1()`, `p.component2()` | data classes generate these |
| `for (x in c)` | `c.iterator()`, `hasNext()`, `next()` | `iterator` can be an extension |
| `val p by d` | `d.getValue(…)`, and `d.setValue(…)` for a `var` | see [Delegation](#delegation) |

Key mechanics:
- All of these are **statically resolved** like any other function, including via extensions.
  `operator fun Bundle.contains(key: String) = containsKey(key)` makes `"id" in bundle` work on
  a type you don't own.
- **`plusAssign` vs `plus` is the classic trap.** If a type has both `plus` and `plusAssign`
  and the target is a `var`, the call is ambiguous and the compiler errors. `MutableList` has
  `plusAssign` (mutates) and `plus` (returns a new list) — so `val list: MutableList<T>` with
  `list += x` mutates, while `var list: List<T>` with `list += x` **allocates a whole new list**.
  Inside a loop that is accidentally O(n²).
- **`==` calls `equals`**, with a null-safe wrapper. There is no separate operator to write: `Any`
  already declares `equals` as one, and you override it. `===` is reference identity and cannot be
  overloaded at all.
- **Comparison operators need `compareTo` to be consistent with `equals`**, or sorted
  collections misbehave.

### 6 · ⚠️ Caveats & gotchas
- **`+=` on a `var` of a read-only collection type reallocates.** This is the most common
  accidental O(n²) in Kotlin Android code, and it looks identical to the O(1) version.
- **`contains` has a reversed receiver.** `x in c` is `c.contains(x)`, so to make `in` work for
  a new container you write the function on the *container*, not on `x`.
- **Overloading `compareTo` without `equals` consistency** breaks `TreeSet`/`sortedBy`
  invariants: two objects can be "equal" by `compareTo` and unequal by `equals`.
- **`inc`/`dec` must return the receiver's type**, and `a++` on a `val` does not compile even
  when `inc` exists.
- **`invoke` on a class with several responsibilities** destroys readability and searchability
  — you can no longer grep for the method name.
- **An operator can be `suspend`, and rarely should be.** `suspend operator fun invoke` is common
  on use-case classes and reads well. `suspend operator fun get` also compiles, but
  `config["theme"]` then hides a wait behind something that looks like a map lookup.
- **`==` on floating point depends on the declared type.** If both sides are declared `Double` or
  `Double?`, `NaN == NaN` is `false`, following the IEEE 754 standard. If they are declared `Any` or
  a type parameter `T`, `equals` is used and it is `true` — a genuine surprise in generic code.

### 7 · 🧠 Misconceptions
- *"Kotlin lets you overload any operator."* It is a fixed, closed list of names. You cannot
  invent operators or change precedence.
- *"I can write an `equals(other: Money)` for `==` to call."* `==` always calls the
  `equals(other: Any?)` inherited from `Any`, so that is the one to override.
- *"`+=` always mutates."* It mutates only if `plusAssign` exists and is applicable; otherwise
  it reassigns with `plus`.
- *"Operator functions must be members."* They can be extensions — that's how you add `in`,
  `..`, and `get` to framework types.
- *"`in` checks membership in the left operand."* It calls `contains` on the **right** operand.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Domain arithmetic (`Money`, `Dp`, `Duration`) reads like arithmetic | Cost is invisible: `a + b` can be O(1) or O(n) with identical syntax |
| Fixed name mapping keeps the reader's mental model intact | Requires memorising which name backs which symbol (`rem`, `times`, `rangeUntil`) |
| Extensions let you add operators to framework types | Adds indirection that IDE navigation handles better than `grep` |
| `componentN` + destructuring makes tuple-ish returns pleasant | Positional destructuring breaks silently on reorder |
| Compiler rejects invented operators, so abuse is bounded | `plusAssign`/`plus` ambiguity is a compile error people work around badly |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Value types with genuine arithmetic or ordering semantics | For a domain action (`send`, `apply`, `merge`) use a named function |
| `get`/`set`/`contains` on a genuine container abstraction | Never behind I/O, DB, or network — name the cost |
| `rangeTo`/`contains` for your own range-like types | Don't overload `plus` to mean "combine two unrelated configs" — call it `merge` |
| `invoke` on single-purpose use case classes | Don't add `invoke` to a class with several public methods |
| `MutableList` + `+=` in accumulation loops | Never `var list: List<T>` + `+=` in a loop — use `buildList { }` |

### 10 · 🔍 How to observe it
- Decompile a `+=` on a `List` vs a `MutableList` — one is a `plusAssign` call, the other is
  `CollectionsKt.plus(...)` returning a fresh `ArrayList`, then a field store.
- Ctrl/Cmd-click an operator symbol in the IDE — it navigates to the backing function, which is
  the fastest way to see which one you actually invoked.
- Memory Profiler allocation tracking on a loop using `+=` on a read-only list shows the
  intermediate `ArrayList`s directly.
- IDE inspection *"'operator' modifier is required/redundant"* catches convention-name
  functions that are (or aren't) meant as operators.

### 11 · 📚 References
- <https://kotlinlang.org/docs/operator-overloading.html>
- <https://kotlinlang.org/docs/destructuring-declarations.html>
- <https://kotlinlang.org/docs/equality.html>

Operators work because the compiler knows the type on each side. The next three sections go into the type system itself, starting with its three special types.

---

## Type system: Any, Unit, Nothing

Three special types explain how "everything is an expression" can work. `Any` is the type that every non-null value has. `Unit` is what a function returns when it has nothing to say. `Nothing` is the type of code that never gives a value at all, because it throws or loops forever.

```kotlin
fun fail(message: String): Nothing = throw IllegalStateException(message)

fun lengthOf(name: String?): Int {
    val present = name ?: fail("no name")
    return present.length
}

fun main() {
    println(lengthOf("Asha"))
    println(println("hi"))
}
```

```text
4
hi
kotlin.Unit
```

`present` is a plain `String`. The right side of `?:` never produces a value, so the compiler does not have to allow for one. The last line prints `kotlin.Unit` because `println` returns `Unit`, which is a real object.

### 1 · In one line
**Every non-null value is an `Any`, a function with no result returns the single value `Unit`,
and an expression of type `Nothing` never finishes normally.**

### 2 · The problem it solves
Java's `Object`/`void` pair cannot express "this expression never produces a value". `void`
is not a type you can put in a generic position, and there is no type meaning "this call
does not return". So Java has no way to type `throw` as an expression, and no way to tell
the compiler that `System.exit(0)` ends control flow — every later statement is still
considered reachable.

### 3 · Example

```kotlin
// ① Nothing as "this never returns" — the compiler now knows the rest is dead code
fun crashReporting(message: String): Nothing {
    Firebase.crashlytics.log(message)
    throw IllegalStateException(message)
}

fun openDetail(args: Bundle?) {
    val id = args?.getString("id") ?: crashReporting("Detail opened without an id")
    // `id` smart-casts to String — not String? — because the elvis branch is Nothing.
    load(id)
}

// ② TODO() is Nothing, which is why a stub type-checks against ANY return type
fun computeShippingCost(order: Order): Money = TODO("pricing rules land in Q3")

// ③ Nothing + covariance = a genuinely allocation-free empty list
val noUsers: List<User> = emptyList()    // returns the shared EmptyList object
val noIds:   List<Int>  = emptyList()    // …the very same object

// ④ The trap: null on its own has the type Nothing?, so these hold only null
var current = null                       // type Nothing? — `current = User()` won't compile
val slots   = mutableListOf(null)        // MutableList<Nothing?> — slots.add(User()) won't either
var chosen: User? = null                 // 🟢 say what you mean
val seats   = mutableListOf<User?>(null)
// `val results = listOf()` does not compile at all: "Cannot infer type for type parameter 'T'"

// ⑤ Unit is a value, and in generic positions that value is real
val callbacks = mutableListOf<() -> Unit>()   // Function0<Unit>, returns Unit.INSTANCE
fun runAll() = callbacks.forEach { it() }
```

### 4 · Why it was designed this way
Kotlin makes almost everything an expression (`if`, `when`, `try`, `throw`). For that to
type-check, `throw` needs a type, and it must be a **subtype of everything**, so
`val x: String = cond ?: throw E()` unifies to `String`. That type is `Nothing`. `Unit`
exists for the same reason from the other end: a lambda that "returns nothing" still has to
produce a value for the generic machinery (`Function0<Unit>`), so `Unit` is a real object,
not a void marker.

### 5 · 🏗️ How it works internally
- **`Any`** compiles to `java.lang.Object`, but it declares only `equals`, `hashCode`,
  `toString`. `wait`/`notify`/`getClass` are deliberately *not* on `Any` (you reach them via
  a cast to `Object` or `javaClass`). `Any?` is the true top type including null.
- **`Unit`** is a real singleton: `public object Unit { override fun toString() = "kotlin.Unit" }`
  with a static `Unit.INSTANCE`. In a *simple* function-return position the compiler erases
  it to JVM `void`. In a **generic** position it cannot — `Function0<Unit>` really returns
  the `Unit.INSTANCE` object, and `suspend` functions resume with `Unit.INSTANCE`.
- **`Nothing`** has no constructor and no instances. It is a subtype of every type, so an
  expression of type `Nothing` is assignable anywhere. The compiler uses it for
  **reachability analysis**: after an expression of type `Nothing`, following code is dead
  and the compiler says so.
- **`Nothing?`** has exactly one inhabitant: `null`. That is the type of a bare `null`
  literal before inference resolves it.
- **Variance interaction:** `List<out E>` plus `Nothing` being a subtype of everything means
  the single `EmptyList` object typed `List<Nothing>` is assignable to `List<User>`,
  `List<Int>`, anything. `emptyList()` therefore allocates nothing — it returns that shared
  object. Same for `emptySet()`, `emptyMap()`, and `sequenceOf()`'s empty case.
- **Java translation:** `Nothing` has no Java counterpart (even `java.lang.Void` accepts
  `null`), so a signature mentioning `List<Nothing>` is emitted to Java as the **raw type**
  `List`.

### 6 · ⚠️ Caveats & gotchas
- **`Nothing` in an inferred type is usually a bug signal.** `MutableList<Nothing?>`,
  `Flow<Nothing>`, or `T = Nothing` in an error message means the only value the compiler saw
  was `null`, or none at all. The fix is an explicit type argument, not a cast.
- **`Unit` vs `Any?` in lambda returns:** a lambda whose expected return type is `Unit`
  silently discards its last expression's value. `list.map { sendAnalytics(it) }` compiles
  and builds a `List<Unit>` — this is how "why is my map returning units?" happens.
- **`Nothing?` is not `Nothing`.** `val x: Nothing? = null` is legal; `val y: Nothing = …`
  is impossible to satisfy.
- **`Any` is not `Object`'s full API.** `x.getClass()` doesn't compile — use `x.javaClass`
  or `x::class.java`. Synchronisation helpers (`wait`, `notify`) require `(x as Object)`.
- Returning `Nothing` from a `suspend` function is legal but means "always throws" — combined
  with `CancellationException` handling it is easy to write a helper that silently swallows
  cancellation. See [Exceptions](#exceptions-result-and-runcatching).

### 7 · 🧠 Misconceptions
- *"`Unit` is Kotlin's `void`."* `void` is the absence of a type; `Unit` is a type with
  exactly one value, and a reference to that one object is really passed around in every
  generic and `suspend` position.
- *"`Nothing` is a placeholder / like `Void`."* `Void` is a normal class that accepts `null`.
  `Nothing` is uninhabited and is a **subtype of every type**, which is what powers
  elvis-throw and dead-code detection.
- *"`Any` is the top type."* `Any?` is. `Any` excludes `null`, so `Any` is not a supertype of
  `String?`.
- *"`TODO()` is just a nicer exception."* Its usefulness is its **type**: `Nothing` lets an
  unimplemented function satisfy any declared return type without a fake value.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| `throw`/`return`/`TODO()` usable as expressions → shorter, smart-cast-friendly code | An inferred `Nothing` produces confusing errors far from the real cause |
| `List<Nothing>` + covariance gives shared, zero-allocation empties | Zero-allocation only holds for read-only covariant types, not `MutableList` |
| Compiler-verified unreachable-code detection | `Nothing` cannot be expressed in Java — the signature degrades to a raw type |
| `Unit` unifies "returns nothing" with generics, so `Function0<Unit>` just works | `Unit`-returning lambdas silently swallow the value of their last expression |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `Nothing` return type for a fail-fast helper (`fun invalidState(msg): Nothing`) | Don't declare `Nothing` on anything that can return normally — it becomes a lie the compiler trusts |
| `emptyList()`/`emptySet()` for empty defaults | Don't use `mutableListOf()` as an "empty default" — it allocates per call |
| `Unit` explicitly in generic signatures (`Flow<Unit>` as a tick stream) | Don't use `Any?` where you mean "no meaningful value" |
| `TODO()` for genuinely unwritten branches (it fails loudly) | Don't ship `TODO()` behind a feature flag — it is an unconditional throw |

### 10 · 🔍 How to observe it
- Decompile a function returning `Unit`: the JVM signature is `void`. Now put it behind
  `() -> Unit` and decompile again: the signature is `Object invoke()` returning
  `Unit.INSTANCE`.
- Hover any expression in the IDE — an unexpected `Nothing` or `List<Nothing>` in the type
  hint is the earliest possible warning of failed inference.
- Look for the greyed-out "unreachable code" highlight after a `Nothing`-typed call; if it
  is *not* greyed out, your helper is not actually returning `Nothing`.

### 11 · 📚 References
- <https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-nothing/>
- <https://kotlinlang.org/docs/basic-types.html>
- <https://kotlinlang.org/docs/exceptions.html>
- <https://kotlinlang.org/docs/java-to-kotlin-interop.html>

`emptyList()` relied on `List<Nothing>` being acceptable as any list. Why that is allowed for `List` and forbidden for `MutableList` is the subject of generics.

---

## Generics, variance, star projection, erasure and reified

You have been using generics since `listOf`. `List<String>` is a list that holds strings; the type in angle brackets is a **type argument**. Here is a class of your own that works for any type:

```kotlin
class Box<T>(val content: T)

fun <T> firstOr(items: List<T>, fallback: T): T =
    if (items.isEmpty()) fallback else items[0]

fun main() {
    val box: Box<String> = Box("tea")
    println(box.content.length)
    println(firstOr(listOf(3, 4), 0))
}
```

```text
3
3
```

`T` stands for a type chosen later. The compiler checks that you use it consistently, so `box.content` is known to be a `String` with no cast.

The hard part starts with one question. Every `String` is an `Any`. Is every `List<String>` a `List<Any>`? Is every `MutableList<String>` a `MutableList<Any>`? If the second were allowed, you could do this:

```kotlin
val names: MutableList<String> = mutableListOf("Asha")
val things: MutableList<Any> = names      // does not compile, and here is why:
things.add(42)                            // would put a number into a list of names
val first: String = names[1]              // would crash
```

Reading from a list is safe and writing is not, so Kotlin allows it for the read-only `List` and refuses it for `MutableList`. The rules for deciding this are called **variance**. An `out T` type only hands values out; an `in T` type only takes them in.

### 1 · In one line
**Generics let the compiler check that one piece of code is used consistently with a type you
pick later. At run time that type is gone, which limits what generic code can ask.**

### 2 · The problem it solves
Java has only **use-site** variance: `Box<T>` is invariant, so every API that wants to accept
`Box<Dog>` where `Box<Animal>` is declared must spell `Box<? extends Animal>` at *every*
usage. Wildcards leak into every signature, and getting `? super`/`? extends` wrong is a
classic review argument (`Collections.copy(List<? super T>, List<? extends T>)` is the
canonical eye-chart). Meanwhile `List<String>` and `List<Integer>` are the same class at
runtime, so `instanceof List<String>` was never possible.

### 3 · Example

```kotlin
// ── Declaration-site variance: stated once, correct everywhere ────────────
interface EventSource<out E> { fun latest(): E }              // only produces
interface EventSink<in E> { fun submit(event: E) }            // only consumes

val anySource: EventSource<Any> = object : EventSource<ClickEvent> {
    override fun latest() = ClickEvent(0, 0)
}                                                             // OK: covariance

// ── Star projection: reads are typed by the upper bound, writes are banned ─
fun describe(source: EventSource<*>) {
    val e: Any? = source.latest()      // EventSource<out Any?> ⇒ reads as Any?
}
fun drain(sink: EventSink<*>) {
    // sink.submit(ClickEvent(0, 0))   // ✗ won't compile: EventSink<in Nothing>
}

// ── Erasure: the runtime cannot tell these apart ──────────────────────────
fun handle(payload: Any) {
    // if (payload is List<String>) …  // ✗ compile error
    if (payload is List<*>) {
        val first = payload.firstOrNull()          // Any?
        if (first is String) { /* now, and only now, it's a String */ }
    }
}

// ── reified: the workaround, and its cost ─────────────────────────────────
inline fun <reified T : Parcelable> Bundle.requireParcelable(key: String): T =
    requireNotNull(BundleCompat.getParcelable(this, key, T::class.java)) {
        "Bundle is missing a ${T::class.java.simpleName} under \"$key\""
    }
// T::class.java is substituted with a literal class constant at every call site.
// Cost: the whole body is duplicated per call site — keep reified helpers tiny.

// ── The Java-interop wildcard trap ────────────────────────────────────────
// Emitted to Java as: void install(Set<? extends Interceptor> interceptors)
fun install(interceptors: Set<Interceptor>) = Unit
// Emitted as: void install(Set<Interceptor> interceptors) — matches generated bindings
fun installExact(interceptors: Set<@JvmSuppressWildcards Interceptor>) = Unit
```

### 4 · Why it was designed this way
Kotlin moves the variance decision to the **declaration**, where it is stated once by the
person who knows the type's semantics: a `Producer<out T>` only ever hands `T` out, so
covariance is safe *by construction* and the compiler enforces it (a `T` in an `in` position
is a compile error). Use-site projections remain available for types that are genuinely
invariant (`MutableList`). Erasure was not a choice — it is the JVM's, kept for Java
compatibility — so Kotlin's answer is `reified`, which sidesteps erasure by *copying the
call site* rather than by adding runtime type info.

### 5 · 🏗️ How it works internally

**Declaration-site variance.** `interface Producer<out T> { fun produce(): T }` — the
compiler rejects any `T` in a parameter (`in`) position. `interface Consumer<in T> { fun consume(t: T) }`
rejects `T` in return position. `@UnsafeVariance` is the library escape hatch (used by
`List<out E>.contains(element: @UnsafeVariance E)`), not an app-level tool.

**Star projection — the precise rules.** `Foo<*>` is *not* `Foo<Any?>`; it means "some
specific but unknown argument". For a declaration `Foo<out T : TUpper>`:

| Declaration | `Foo<*>` behaves as | Reading gives | Writing |
|---|---|---|---|
| `Foo<out T : TUpper>` | `Foo<out TUpper>` | `TUpper` | forbidden |
| `Foo<in T>` | `Foo<in Nothing>` | `Any?` | forbidden (nothing is a subtype of `Nothing`) |
| `Foo<T : TUpper>` (invariant) | `Foo<out TUpper>` for reads, `Foo<in Nothing>` for writes | `TUpper` | forbidden |

The unifying idea: **contravariant positions collapse to `in Nothing`**, which is why you can
never write into a star-projected type. For a multi-parameter type each argument is projected
independently: `Map<*, String>` is legal.

**JVM wildcard translation.** Kotlin generates Java wildcards *only where Java needs them*:
for a covariant `Box<out T>`, a **parameter** of type `Box<Base>` is emitted as
`Box<? extends Base>`, but a **return type** is emitted without wildcards (so Java callers
aren't forced to deal with them). A final argument gets no wildcard either: `Set<String>` stays
`Set<String>`, because `String` has no subtypes. `@JvmWildcard` forces one; `@JvmSuppressWildcards` removes
one — which is why Dagger/Hilt multibinding signatures such as
`Set<@JvmSuppressWildcards Interceptor>` exist: without it the Java-facing signature is
`Set<? extends Interceptor>` and does not match the generated binding.

**Bridge methods.** When an override's erased signature differs from the supertype's, the
compiler emits a synthetic `ACC_BRIDGE ACC_SYNTHETIC` method with the *erased* signature that
casts and delegates. `class UserComparator : Comparator<User>` gets both
`compare(User, User)` and a bridge `compare(Object, Object)`. Covariant return overrides do
the same. These are real dex methods and real virtual calls.

**Erasure consequences,** in order of how often they bite:
1. `is List<String>` does not compile — only `is List<*>`.
2. `as List<String>` compiles with an *unchecked cast* warning and throws later, at first use.
3. Two functions differing only in generic arguments clash on the JVM
   (`fun List<String>.ids()` / `fun List<Int>.ids()`) → fix with `@JvmName`.
4. `T::class` is impossible in a normal generic function — the argument is gone.

**`reified`** solves (4) by requiring `inline`: because the body is copied into the caller,
the compiler substitutes the *concrete* type there, so `T::class.java` becomes a literal
class constant. It cannot be used from Java, cannot be recursive over an unknown type, and
does not survive into a non-inline call chain.

### 6 · ⚠️ Caveats & gotchas
- **`@JvmSuppressWildcards` is not cosmetic.** Missing it on a Hilt `@Multibinds`/`@IntoSet`
  collection or a generic Retrofit return type produces a "binding not found" or signature
  mismatch that names a type identical to the one you declared.
- **Unchecked casts fail at *use*, not at cast.** `payload as List<String>` succeeds; the
  `ClassCastException` surfaces in whatever code first treats an element as `String`, often
  in a different class. Read those stack traces from the bottom.
- **`reified` inflates dex.** Each call site is a copy of the whole body. A 40-line reified
  helper called from 60 places is 2,400 lines of duplicated bytecode before R8.
- **Star projection is not a shortcut for `Any?`.** You can add anything to a `MutableList<Any?>`
  and nothing to a `MutableList<*>`, which regularly surprises people who reach for it to "accept
  any list".
- **Bridge methods can be invoked reflectively.** Frameworks scanning `getDeclaredMethods()`
  see both the real method and the bridge; forgetting to filter `Method.isBridge()` produces
  duplicate handler registrations.
- Generic `@JvmInline value class` underlying types map to `Any?` (or the parameter's upper
  bound) in the JVM signature, so they box — see
  [value class](#value-class-and-jvminline-boxing-rules).

### 7 · 🧠 Misconceptions
- *"`MutableList<*>` is `MutableList<Any?>`."* No. The first is a list of *one unknown* type, which
  you may read and not write. The second accepts any element. For the read-only `List` the two
  behave alike, because it has no functions that write.
- *"`out`/`in` are just Java's `extends`/`super`."* Java's are use-site only. Kotlin's are
  declaration-site and are **checked** — you cannot declare `out T` and then consume `T`.
- *"Kotlin generics are reified."* Only `inline fun <reified T>` is, and only at the call
  site. Class type parameters are never reified.
- *"Erasure only matters for reflection."* It also decides overload resolution, JVM signature
  clashes, `when`/`is` capability, and whether `as` is checked or unchecked.
- *"`in T` means input parameter."* It means *contravariant*: the type can be **substituted
  by a supertype**. `sortedWith` takes a `Comparator<in T>`, which is why you can sort a list of
  users with a `Comparator<Any>`.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Variance stated once at declaration; every call site benefits | Concept has no Java equivalent — Java consumers see wildcards they didn't ask for |
| Compiler *proves* variance is sound rather than trusting the author | Retrofitting `out` onto an existing invariant type is a breaking change |
| `reified` recovers type info with zero runtime reflection cost | Body duplication per call site → dex size and cold-start cost |
| Star projection gives a safe "unknown argument" type instead of a raw type | Read-only-ness surprises callers who wanted `Any?` |
| Bridges keep erased overrides working transparently | Extra synthetic methods in the dex method count, visible to reflective scanners |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `out` on any type that only produces (`Flow`, `List`, `EventSource`) | Don't add `out` to a type with a mutating method — it won't compile, and `@UnsafeVariance` is not the fix |
| `reified` for tiny bridging helpers (`Bundle`/`Intent` extras, `Gson.fromJson`) | Don't make a large function `inline` just to reify — pass `Class<T>`/`KClass<T>` instead |
| Star projection for logging/inspection APIs that only read | Don't star-project when you need to write — take `MutableList<T>` with a real parameter |
| `@JvmSuppressWildcards` on generic collections that DI/codegen must match | Don't sprinkle it everywhere — it removes flexibility for genuine Java callers |
| Explicit type tokens (`KClass<T>`) when the type must cross a non-inline boundary | Don't `as List<Something>` on data you didn't construct |

### 10 · 🔍 How to observe it
- Decompile a class implementing `Comparable<User>` — the bridge `compareTo(Object)` with
  `ACC_BRIDGE` is right there, delegating with a cast.
- `javap -s` on the compiled class shows erased descriptors; the generic signature lives in
  the separate `Signature` attribute, which is what Java's compiler and reflection read.
- Turn IDE inspection *"Unchecked cast"* into an error in modules that handle external data.
- For dex impact of `reified` helpers: APK Analyzer's method-count view before/after making a
  helper non-inline.

### 11 · 📚 References
- <https://kotlinlang.org/docs/generics.html>
- <https://kotlinlang.org/docs/inline-functions.html>
- <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- <https://kotlinlang.org/docs/typecasts.html>

Generics reuse one piece of code for many types. Delegation reuses one object's behaviour inside another.

---

## Delegation

To add logging to a list you could extend `ArrayList`, but then you depend on its internals. The alternative is to hold a list and pass each call on to it, which takes dozens of one-line functions. `by` writes them for you:

```kotlin
class LoudList(private val inner: MutableList<String>) : MutableList<String> by inner {
    override fun add(element: String): Boolean {
        println("adding $element")
        return inner.add(element)
    }
}

class Shop {
    val menu: List<String> by lazy {
        println("loading menu")
        listOf("tea", "samosa")
    }
}

fun main() {
    val list = LoudList(mutableListOf())
    list.add("tea")
    println(list.size)
    val shop = Shop()
    println(shop.menu.size)
    println(shop.menu.size)
}
```

```text
adding tea
1
loading menu
2
2
```

`LoudList` passes everything except `add` to `inner`. The second use of `by` is for properties: reading `menu` is passed to a helper object, here one made by `lazy`, which runs its block on the first read and remembers the answer. That is why "loading menu" appears once.

### 1 · In one line
**`by` on a class writes functions that pass each call to another object; `by` on a property
hands reading and writing to a helper object. The object you pass calls to knows nothing of your
overrides.**

### 2 · The problem it solves
"Prefer composition over inheritance" is easy to say and tedious to do: wrapping a 20-method
interface means writing 20 one-line forwarders, and every method added upstream silently
leaves your wrapper stale (or, worse, compiles because the interface has a default). Property
delegation attacks a second kind of boilerplate: lazy initialisation, change observation, and
"read this from a map / preferences / savedState" were all hand-written per property.

### 3 · Example

```kotlin
// ══ CLASS DELEGATION: the self-call trap, broken → fixed ═════════════════
interface Greeter {
    fun greet(name: String): String
    fun greetTwice(name: String): String = "${greet(name)} ${greet(name)}"  // default method
}
class PlainGreeter : Greeter {
    override fun greet(name: String) = "Hello, $name"
}

// BROKEN
class CountingGreeter(private val real: Greeter) : Greeter by real {
    var greetings = 0; private set
    override fun greet(name: String): String { greetings++; return real.greet(name) }
}
val g = CountingGreeter(PlainGreeter())
g.greetTwice("Ada")
println(g.greetings)   // 0  ← expected 2
// Why: greetTwice() was FORWARDED to `real`. Inside PlainGreeter's inherited
// greetTwice, `this` is `real`, so `greet()` resolves to PlainGreeter.greet.
// Your override is never on that dispatch path.

// FIXED — option A: override every member whose default implementation self-calls
class CountingGreeterA(private val real: Greeter) : Greeter by real {
    var greetings = 0; private set
    override fun greet(name: String): String { greetings++; return real.greet(name) }
    override fun greetTwice(name: String) = "${greet(name)} ${greet(name)}"
}
// Fragile: adding a new default method to Greeter silently reintroduces the bug.

// FIXED — option B (🟢 preferred): drop `by` entirely and implement the interface.
// greetTwice() is now inherited with `this` being the wrapper, so it calls your greet().
// A new ABSTRACT member becomes a build error. A new default member is inherited,
// and also calls your overrides.
class CountingGreeterB(private val real: Greeter) : Greeter {
    var greetings = 0; private set
    override fun greet(name: String): String {
        greetings++
        return real.greet(name)
    }
}

// ══ PROPERTY DELEGATION: what the IR lowering actually emits ═════════════
class SearchArgs(private val argMap: Map<String, String>) {
    val query: String by argMap          // reads argMap["query"] via the KProperty name
    val results by lazy { SearchIndex.load() }   // SYNCHRONIZED; retried if it throws
}
// Lowered (simplified, Kotlin 2.5):
//   private final Map argMap;                 // already a field, so `query` needs no other
//   private final Lazy results$delegate;
//   static final KProperty[] $$delegatedProperties = { …"query"… };   // none for `lazy`
//   public final String getQuery() { …looks up argMap by $$delegatedProperties[0].getName()… }
//   public final SearchIndex getResults() { return (SearchIndex) results$delegate.getValue(); }

// ══ provideDelegate: validate at DECLARATION time, not first read ════════
class PrefDelegate<T>(private val key: String, private val default: T) : ReadWriteProperty<Any?, T> {
    override fun getValue(thisRef: Any?, property: KProperty<*>): T = TODO()
    override fun setValue(thisRef: Any?, property: KProperty<*>, value: T) = TODO()
}
class PrefDelegateProvider<T>(private val default: T) {
    operator fun provideDelegate(thisRef: Any?, property: KProperty<*>): PrefDelegate<T> {
        val key = property.name
        require(key in MigratedPreferenceKeys) { "Preference '$key' is not in the migration allowlist" }
        return PrefDelegate(key, default)          // fails at construction, not at first read
    }
}
class Settings { var darkMode: Boolean by PrefDelegateProvider(false) }

// ══ Custom delegate: the minimal shape ═══════════════════════════════════
// Checks that a value was assigned. It does not clear it: for view bindings use the
// nullable backing property from "Properties and fields".
class CheckedProperty<T : Any> : ReadWriteProperty<Fragment, T> {
    private var value: T? = null
    override fun getValue(thisRef: Fragment, property: KProperty<*>): T =
        checkNotNull(value) { "${property.name} read before it was assigned" }
    override fun setValue(thisRef: Fragment, property: KProperty<*>, value: T) { this.value = value }
}
```

### 4 · Why it was designed this way
Class delegation is *pure code generation* — the compiler writes exactly the forwarders you
would have written, no more. It deliberately does **not** rewire the delegate's internal
dispatch, because doing so would require rewriting the delegate's bytecode (which the compiler
may not even have) and would silently change the delegate's own semantics. The trade-off is a
sharp edge, but it is a *predictable* one.

Property delegation is an operator convention (`getValue`/`setValue`) rather than a fixed set
of built-ins, so `lazy`, `Delegates.observable`, map-based delegates, Compose's
`mutableStateOf`, and your own delegates all use one mechanism. `provideDelegate` was added
later because some delegates need to run validation or registration **at declaration time**,
knowing the owner and the property name.

### 5 · 🏗️ How it works internally

**Class delegation.** `class Logging(private val real: Greeter) : Greeter by real` emits, for
every member of `Greeter` you did not override:
```java
public String greet(String name) { return this.real.greet(name); }
```
Key facts:
- The delegate is stored in a synthetic final field; you can only reference it if you also
  declared it as a constructor property.
- Overriding a member replaces the generated forwarder — but **only for calls made through
  your type**. `greetTwice()` running inside `real` calls `real.greet()`, because `this` in
  that frame is `real`. This is not a bug; it is what composition means.
- Default methods of a **Kotlin** interface are forwarded too, so adding a method upstream
  doesn't break compilation — and doesn't get your override either. Default methods of a
  **Java** interface are *not* forwarded: your class inherits the default body, whose calls do
  reach your overrides. The same wrapper can therefore behave differently over a Java interface.

**Property delegation.** With a delegate class of your own, `val userId: String by SavedArg()`
lowers to:
```java
private final SavedArg userId$delegate;                            // ① hidden field
static final KProperty[] $$delegatedProperties = { …"userId"… };   // ② reflective descriptors
public final String getUserId() {                                  // ③ accessor
    return this.userId$delegate.getValue(this, $$delegatedProperties[0]);
}
```
For a `var`, a setter calling `setValue(thisRef, property, value)` is added. The `KProperty`
argument is what lets a delegate know the property's **name** (used by map delegation,
preference delegates, and custom wrappers around Android state holders).

**`provideDelegate`.** If the delegate expression's type declares
`operator fun provideDelegate(thisRef: T, property: KProperty<*>): D`, the compiler calls it
**once, at initialisation**, and stores its result in `$delegate`. That is the hook for
declaration-time validation ("this property name isn't a registered savedState key") and for
registering the property somewhere.

**`lazy` modes** — the details that matter:

| Mode | Locking | Multiple initialisers? | Failure behaviour |
|---|---|---|---|
| `SYNCHRONIZED` (**default**) | The `Lazy` instance is normally **its own lock** (unless you pass an explicit `lock` object) | No | The exception propagates and the value stays uninitialised — the initialiser is **retried** on the next access |
| `PUBLICATION` | None; the first thread to finish sets the value | **Yes** — several may run at once, and all but one result is thrown away | The exception propagates, nothing is stored, and the next access runs the initialiser again |
| `NONE` | None | N/A | Caller must confine access to one thread; unsynchronised access is undefined |

The retry behaviour of `SYNCHRONIZED` is the one people get wrong: a `by lazy { openDatabase() }`
that throws on first access will *try again* next time, which is usually what you want but
means the initialiser must be idempotent.

### 6 · ⚠️ Caveats & gotchas
- **The self-call trap is the headline.** Any interface with default methods that call other
  members will bypass your overrides when used with `by`. `MutableList by`, `Map by`, and
  `CoroutineScope by` are all affected in principle.
- **You cannot reach the delegate unless you named it.** `class A : B by makeB()` gives you no
  reference to the delegate at all.
- **Delegation cannot be used with `open` classes, only interfaces.**
- **A delegated property can cost a field and a `KProperty` descriptor** in
  `$$delegatedProperties`, created when the class is loaded. The compiler leaves out what it can:
  for `by lazy` it generates no descriptor, because `lazy` never looks at the property's name.
- **`by lazy` on a Fragment/Activity property that references views** captures those views
  until the object dies — `lazy` never releases its value.
- **`by viewModels()` / `by lazy` inside a Fragment initialise on first access**, which may be
  before `onCreate` if you touch them in a field initialiser.
- **`by lazy(NONE)` in a Compose or coroutine context is dangerous** — "single-threaded" is not
  a property you can rely on when a `Flow` collector may resume on a different dispatcher
  thread.

### 7 · 🧠 Misconceptions
- *"`by` is inheritance without the boilerplate."* It is **composition**. Virtual dispatch does
  not reach into the delegate; that is precisely the difference.
- *"`lazy` is thread-safe *and* cheap."* The default mode takes a lock on every access path
  until initialised (after which it's a fast field read). `PUBLICATION` avoids the lock but may
  run your initialiser more than once.
- *"A failed `lazy` initialiser caches the failure."* With the default `SYNCHRONIZED` mode it
  does **not** — it retries.
- *"Delegated properties are free syntax sugar."* Each one usually adds an object and a call on
  every read, and for delegates that use the name, a `KProperty` descriptor.
- *"`provideDelegate` runs on every access."* It runs **once**, when the property is
  initialised.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Composition with zero forwarder boilerplate | Self-calls inside the delegate silently skip your overrides |
| New upstream interface methods keep compiling | …and keep bypassing your overrides — a silent behaviour gap |
| One convention (`getValue`/`setValue`) powers `lazy`, `observable`, map-based delegates, and Compose state | Extra field + `KProperty` descriptor + virtual call per property |
| `provideDelegate` moves validation to declaration time | Delegate resolution is invisible in source; you must decompile to see the cost |
| `lazy` gives correct double-checked locking without writing it | Three modes with genuinely different failure/retry semantics that are easy to confuse |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Decorating a **small, self-call-free** interface | Write explicit forwarders when the interface has default methods that self-call |
| `by lazy` for an expensive, immutable, process-lifetime value | Use a nullable backing field when the value must be **cleared** (view bindings) |
| `by lazy(NONE)` only where confinement is enforced (a `@MainThread`-annotated class) | Use the default `SYNCHRONIZED` unless you have measured the lock as a problem |
| `viewModels()`/`lazy`/`Delegates.observable` — well-tested library delegates | Don't write a custom delegate for something a simple `get()` accessor does |
| `provideDelegate` for declaration-time validation or registration | Don't do I/O in `provideDelegate` — it runs during construction |

### 10 · 🔍 How to observe it
- Decompile a delegating class and count the generated forwarders — the ones you did **not**
  override are the risk surface.
- Decompile a class with delegated properties and look for `$$delegatedProperties`, the
  `$delegate` fields, and the `Reflection.property1(...)` calls in `<clinit>`.
- Put a breakpoint inside `getValue` and inspect `property.name` — this is how you confirm a
  name-based delegate is reading the key you think it is.
- For the self-call trap specifically: a unit test asserting your override was invoked
  (`assertEquals(2, counter.greetings)`) is the only reliable detector.

### 11 · 📚 References
- <https://kotlinlang.org/docs/delegation.html>
- <https://kotlinlang.org/docs/delegated-properties.html>
- <https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-lazy/>
- <https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-lazy-thread-safety-mode/>

That completes the language as you write it. Part 3 turns to what the compiler does with it. The aim is practical: to be able to open the generated code and explain what you see.

---

## Compilation model: K2/FIR, IR, bytecode, KSP2 and KAPT

Press Run in Android Studio and several tools work in turn. The Kotlin compiler checks your code and writes bytecode. A dexer turns the bytecode into dex. The result is packed into an APK, the file that is installed. When a build fails, knowing which tool is speaking tells you where to look: "unresolved reference" comes from the first, "duplicate class" from a later one.

| Name | What it does | Sees |
|---|---|---|
| **K2** | The Kotlin compiler since version 2.0. Its first half, the **frontend**, understands the code and reports errors. Its data structure is called **FIR** | Your `.kt` files |
| **IR** | The compiler's internal, simplified form of your program. Features such as default arguments are turned into plain functions here | FIR |
| **KSP** | Lets a library read your code while it is being built and write more code. Room uses it to write database classes. **KAPT** is the older way | Your declarations |
| **D8** | Converts bytecode to dex in debug builds, quickly | Bytecode |
| **R8** | Does D8's job for release builds and also deletes, shrinks and renames code | Bytecode |

```mermaid
flowchart LR
  KT[".kt source"] --> FIR["K2 frontend<br/>finds types, reports errors"]
  FIR --> IR["IR backend<br/>rewrites Kotlin features<br/>as plain functions"]
  IR --> JVM[".class bytecode"]
  JVM --> D8["D8<br/>debug: make dex"]
  JVM --> R8["R8<br/>release: make dex and<br/>shrink, optimise, rename"]
  D8 --> APK["APK / AAB"]
  R8 --> APK
```

D8 and R8 are alternatives. R8 does not run on D8's output; it starts from the same bytecode and does the dexing itself.

### 1 · In one line
**The Kotlin compiler checks your code in its frontend (K2/FIR), rewrites it into simpler code
in its backend (IR) and emits bytecode, which either D8 or R8 then turns into dex.**

### 2 · The problem it solves
Before K2 (Kotlin 2.0, 2024) there were effectively *two* implementations of Kotlin's
semantics: the old compiler frontend and the IDE's own analysis engine. They drifted, so
"the IDE says it's fine, the build disagrees" was a routine bug class, and every new
language feature had to be implemented twice. Compiler plugins (Compose, kotlinx-serialization,
Parcelize) sat on an unstable internal API. A **compiler plugin** is an add-on that runs inside
the compiler and can add members to your classes; Compose is the best-known one.

On the processing side, KAPT solved "run Java annotation processors against Kotlin" by
generating Java **stubs** — synthetic `.java` files with real signatures and dummy bodies such
as `return null;`. It worked, but stub generation is a whole extra
compilation of your module, and the stubs are a lossy projection: nullability is left only as
`@NotNull`/`@Nullable` annotations, and declaration-site variance, default arguments and value
classes do not survive as such.

### 3 · Example

```kotlin
// Greeting.kt — three ordinary-looking Kotlin features
class Greeting(private val prefix: String) {
    fun message(name: String = "Android") = "$prefix, $name"
}

// Tools ▸ Kotlin ▸ Show Kotlin Bytecode ▸ Decompile shows roughly:
//
// public final class Greeting {
//    private final String prefix;
//
//    public Greeting(@NotNull String prefix) {
//       Intrinsics.checkNotNullParameter(prefix, "prefix");   // ① null-safety intrinsic
//       this.prefix = prefix;
//    }
//
//    @NotNull
//    public final String message(@NotNull String name) {
//       Intrinsics.checkNotNullParameter(name, "name");
//       return this.prefix + ", " + name;                     // ② joined with invokedynamic
//    }                                                        //    for JVM target 9+; D8/R8
//                                                             //    turn it into StringBuilder
//    // ③ default-argument shim — bit 0 set means "caller omitted `name`"
//    public static String message$default(Greeting self, String name, int mask, Object marker) {
//       if ((mask & 1) != 0) { name = "Android"; }
//       return self.message(name);
//    }
// }
```

You declared one class and one function. The compiler added a second function, `message$default`,
and two null checks. That is the lesson of this part in one screen.

### 4 · Why it was designed this way
**Resolution** means working out what every name and type in the code refers to. FIR (Front-end
Intermediate Representation) is a tree of your code that is filled in phase by phase, so it can
be resolved a piece at a time. The IDE needs partial answers on every keystroke; the compiler
needs all of them once. One representation serving both is the whole point. IR is a second,
simpler tree that does not depend on the target platform, which is what lets the same Compose
plugin work for JVM, JS, Native, and Wasm.

The D8/R8 split exists because debug builds optimise for *build speed* and release builds
optimise for *artifact size and runtime cost*. Rather than run a shrinker over dex, Google
made R8 a superset of D8 that reads JVM bytecode: it has richer type information there than
it would after dexing.

### 5 · 🏗️ How it works internally

**FIR phases** run in order over the whole module; each phase enriches the tree. These are the
main ones in Kotlin 2.5 (a few small helper phases are left out):

`RAW_FIR` (syntax → FIR) → `IMPORTS` → `SUPER_TYPES` → `SEALED_CLASS_INHERITORS` → `TYPES`
→ `STATUS` (modality/visibility) → `EXPECT_ACTUAL_MATCHING` → `CONTRACTS` →
`IMPLICIT_TYPES_BODY_RESOLVE` (infer declared-but-unwritten return types) → `ANNOTATION_ARGUMENTS`
→ `BODY_RESOLVE` (full expression resolution, smart casts) → checkers/diagnostics.

Compiler plugins register `FirExtension`s (e.g. `FirDeclarationGenerationExtension`,
`FirStatusTransformerExtension`, `FirSupertypeGenerationExtension`) that hook specific
phases. This is how `kotlinx-serialization` can *materialise* a `serializer()` companion
member that you never wrote, and how Parcelize adds `CREATOR`.

**IR backend lowerings** are where most of "why is that in my bytecode?" is answered. Each
lowering is a tree-to-tree pass:

| Lowering | Emits |
|---|---|
| Default arguments | `foo$default(args…, int mask, Object marker)` + the real `foo` |
| Inline functions | The callee's body copied into the caller. On the JVM this happens while bytecode is written (see [inline](#inline-noinline-crossinline-and-reified)) |
| `suspend` | An extra hidden parameter, the `Continuation`, on every suspend function, plus a state-machine class for each one that must resume in the middle. A function whose only suspending call is its last step needs no such class |
| `@JvmInline value class` | Static methods over the underlying type + name mangling |
| `object` / companion | A class with one instance, held in a static field: `INSTANCE` in the object's own class, `Companion` in the outer class |
| Delegated properties | A `$delegate` field + `$$delegatedProperties` array of `KProperty` |
| Covariant overrides | Synthetic **bridge** methods with the erased signature |

**Following one call through the stages.** Take `Greeting("Hi").message()` from the example above, where `message` has the default argument `name = "Android"`.

1. The frontend works out that `message` returns `String` and that neither `prefix` nor `name` can be null.
2. The IR backend sees a default argument and writes a second function, `message$default`, which fills in `"Android"` when bit 0 of its mask is set.
3. Code generation writes the bytecode. It adds a null check at the start of the constructor and of `message`, because Java code could call them.
4. A debug build hands that to D8, and all three methods (constructor, `message`, `message$default`) appear in the dex. In a release build R8 may notice that every caller uses the default. It can then copy the body into the caller, fold the text and drop the methods. Whether it does depends on the rest of the app, which is why you inspect the release dex rather than guess.

**KSP2 vs KAPT.** KSP runs *rounds*: round 1 sees your declarations; any files a processor
writes become input to round 2; this repeats until a round generates nothing new, then a
final `finish()`/`onError()` call runs. KSP2 (the K2-based implementation, and the standard
one now) reads the FIR model directly — it never produces Java stubs, so it sees Kotlin
nullability, variance, and `value class` types as they really are. It can tell that a parameter
*has* a default value, though not what the default expression is.

KAPT instead: compile Kotlin → emit Java stubs → hand stubs to `javac`, which runs the
annotation-processing rounds → compile Kotlin for real → compile generated Java. Stub
generation is the expensive part and it is *not* incremental in the way KSP is.

**The dex path.** After JVM bytecode exists, the AGP variant decides:
- non-optimised / debug → **D8**: dex conversion + Java-8+ language desugaring only.
- optimised / release → **R8**: one pass that desugars, tree-shakes, inlines, merges classes,
  renames, and dexes. AGP 9.3 exposes this through the `optimization { }` DSL, per-variant
  keep-rule source sets (`src/<variant>/keepRules/*.keep`), and an `analyzeReleaseR8Config`
  task for inspecting the effective configuration. A **keep rule** tells R8 not to delete or
  rename something; chapter 16 covers them. (AGP is the Android Gradle Plugin, the part of the
  build that runs these tools.)

### 6 · ⚠️ Caveats & gotchas
- **Decompiled Java is a teaching view, not the shipped artifact.** The IDE decompiler shows
  pre-R8 bytecode. In release, `message$default` may be inlined away, `Greeting` may be
  merged or renamed, and the intrinsic check may be removed if R8 proves the argument non-null.
- **Mixing KSP and KAPT in one module keeps KAPT's cost.** Migrating three of four processors
  to KSP still pays for stub generation. The win only lands when the module is KAPT-free.
- **Compiler-plugin version coupling.** Compose, serialization, and Parcelize plugins are
  built against a specific Kotlin compiler; a Kotlin upgrade can break them before your code
  breaks. Since Kotlin 2.0 the Compose compiler ships *with* Kotlin, which removes one
  version to pin but couples Compose to your Kotlin version.
- **`-jvm-default`, `jvmTarget`, and `languageVersion` are module-scoped.** A
  library compiled with different settings still links; the mismatch shows up as
  `NoSuchMethodError` or `AbstractMethodError` at runtime, not at build time.

### 7 · 🧠 Misconceptions
- *"R8 is the shrinker that runs after D8."* No — R8 replaces D8 on the optimised path and
  reads JVM bytecode, not dex.
- *"K2 makes my app faster."* K2 changes **compile** time and diagnostics. Runtime bytecode
  shape is largely the IR backend's business and is broadly the same.
- *"KSP is just a faster KAPT."* It is a different model. KAPT processors consume
  `javax.lang.model` elements from stubs; KSP processors consume Kotlin symbols. A processor
  must be *rewritten*, which is why KSP support arrives library by library (Room, Moshi and
  Dagger/Hilt have it; Dagger calls its own stable from 2.60) rather than automatically.
- *"Kotlin bytecode is unusual."* It is ordinary JVM bytecode. Everything "Kotlin" about it
  is either a call into `kotlin.jvm.internal.*` or a naming convention.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| One frontend for IDE and compiler → diagnostics stop disagreeing | Compiler-plugin ecosystem must track Kotlin releases |
| IR gives plugins a stable, multi-backend tree | Generated members are invisible in source; you must decompile to audit them |
| KSP2 removes stub generation — typically the single largest build-time win in a KAPT-heavy module | Migration is per-library and needs regenerated-code review |
| R8's single pass sees JVM type info, so it optimises better than a dex-level shrinker could | Release-only optimisation means debug behaviour is not representative |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Read bytecode when a generated member's cost or ABI is in question | Don't read bytecode to make perf decisions — use release dex + Macrobenchmark |
| Move every processor you can to KSP | Don't half-migrate and expect build-time wins; the module still runs KAPT |
| Pin plugin/Kotlin versions together and validate on upgrade | Don't upgrade Kotlin on a release branch without a full clean build and a dex diff |
| Use `optimization { }` / per-variant keep rules for R8 control | Don't add module-wide `-dontoptimize` to fix one crash — narrow the keep rule instead |

### 10 · 🔍 How to observe it
- **Bytecode:** *Tools ▸ Kotlin ▸ Show Kotlin Bytecode*, then the **Decompile** button.
- **Generated sources:** `build/generated/ksp/<variant>/kotlin/` (KSP) and
  `build/tmp/kapt3/stubs/` + `build/generated/source/kapt/` (KAPT).
- **FIR/IR plugin behaviour:** `-Xverbose-phases` style compiler diagnostics and the Kotlin
  Gradle plugin's build report (`kotlin.build.report.output=file`) to see per-phase time.
- **Dex reality:** APK Analyzer on a release AAB, plus `build/outputs/mapping/release/` for
  R8's `mapping.txt`, `usage.txt`, and `seeds.txt`.

### 11 · 📚 References
- <https://kotlinlang.org/docs/k2-compiler-migration-guide.html>
- <https://kotlinlang.org/docs/ksp-overview.html>
- <https://kotlinlang.org/docs/kapt.html>
- <https://developer.android.com/build/migrate-to-ksp>
- <https://developer.android.com/build/shrink-code>

With the stages in place, the next two sections look at the two features whose whole purpose is to change what is generated.

---

## inline, noinline, crossinline and reified

A lambda is normally an object, and calling it is a call through that object. Do this for every element of every list on every frame and the cost shows. `inline` tells the compiler to copy the function's body, with your lambda's code inside it, to the place where you called it:

```kotlin
inline fun repeatTwice(action: () -> Unit) {
    action()
    action()
}

fun firstNegative(numbers: List<Int>): Int? {
    numbers.forEach { n ->
        if (n < 0) return n        // leaves firstNegative itself
    }
    return null
}

fun main() {
    repeatTwice { println("tea") }
    println(firstNegative(listOf(3, -5, -7)))
}
```

```text
tea
tea
-5
```

After inlining, `main` contains `println("tea")` twice, with no lambda object and no call to `repeatTwice`. The `return` in `firstNegative` works for the same reason: the loop body really is part of that function. `forEach`, `map`, `let` and most other standard functions that take a lambda are inline.

### 1 · In one line
**`inline` copies a function's body, and the bodies of the lambdas you pass, into every place
that calls it. That removes the lambda object and allows `return` and `reified` to work, and it
makes the program larger with each call.**

### 2 · The problem it solves
Every non-inlined lambda on the JVM is an object. `list.filter { it.active }` in a naive
implementation allocates a `Function1` instance, and each call to it has to find out which
lambda it was given. When a call site sees many different lambdas it is called **megamorphic**,
and the runtime can no longer guess the target and skip the lookup. For a standard library
built almost entirely out of higher-order functions — which
is the whole point of Kotlin's collection and scope APIs — that would have made idiomatic
code measurably slower than a hand-written `for` loop, on a platform where allocation causes
GC pauses inside a 16.7 ms frame budget.

### 3 · Example

```kotlin
// ── Small, hot, lambda-taking: the textbook case for inline ───────────────
inline fun <T> trace(sectionName: String, block: () -> T): T {
    Trace.beginSection(sectionName)
    return try { block() } finally { Trace.endSection() }
}
// At every call site the compiler emits beginSection / body / endSection inline —
// no Function0 object, and the try/finally is the caller's own.

// ── Non-local return: only possible because the body is physically inlined ─
fun firstFailingValidator(rules: List<Rule>, input: Form): Rule? {
    rules.forEach { rule ->            // forEach is inline
        if (!rule.check(input)) return rule   // returns from firstFailingValidator()
    }
    return null
}
// Becomes an ordinary iterator loop inside firstFailingValidator, and
// `return rule` is a plain return instruction. No exception, no flag.

// ── crossinline: inlined into a *different* call stack, so return is banned ─
inline fun postToMain(crossinline block: () -> Unit): Runnable {
    val r = Runnable { block() }       // block is inlined into Runnable.run(), not here
    Handler(Looper.getMainLooper()).post(r)
    return r
}
// `return` inside block would try to return from postToMain, whose frame is
// long gone by the time run() executes — hence the compile error.

// ── noinline: the lambda must survive as an object ────────────────────────
inline fun <T> withListener(noinline listener: (String) -> Unit, block: () -> T): T {
    EventBus.listeners += listener         // stored in a list → needs a real object
    return try { block() } finally { EventBus.listeners -= listener }
}
// An inlined lambda has no object to store, so without `noinline` the first line
// does not compile. `block` is only called, so it is inlined.

// ── 🔴 Anti-pattern: inline on a large, cold, no-lambda function ──────────
inline fun buildSettingsScreenModel(prefs: SharedPreferences): SettingsModel {
    /* 60 lines of mapping, called from 25 places */
    TODO()
}
// The compiler warns: "Expected performance impact from inlining is insignificant."
// Every call site now carries 60 lines of bytecode. Delete the `inline`.
```

### 4 · Why it was designed this way
Kotlin chose **source-level opt-in** rather than relying on the JIT. On Android that is
decisive: a lot of code (cold start, first frame) runs interpreted or from a baseline profile
before JIT has warmed up, so "the JIT will inline it" is not a plan. Making it a keyword also
gives two features you cannot get any other way: **non-local return** (the lambda body is
physically inside the caller's method, so `return` is a real `return`) and **`reified`** (the
type argument is known at the copied call site).

The modifiers exist because inlining a lambda is not always possible or desirable:
`noinline` keeps a lambda as an object (so you can store or pass it), and `crossinline`
inlines it but forbids non-local return (because it will run on a different call stack).

### 5 · 🏗️ How it works internally
- On the JVM, inlining happens in the compiler backend **while it writes bytecode**: the
  instructions of the inline function, already compiled if it comes from a library, are copied into
  the caller, and the lambda's code is written in place of each call to it. No `FunctionN` object
  is created at all. This is also why the build stops with "Cannot inline bytecode built with JVM
  target …" when a library's inline function was compiled for a newer JVM target than yours.
- **Non-local return** works because after substitution the lambda body is literally inside
  the caller's method body, so `return` lowers to a plain `RETURN` instruction. There is no
  exception and no flag. This is why it is impossible for a non-inline lambda.
- The same goes for `break` and `continue`: since Kotlin 2.2 a lambda passed to an inline
  function may use them to control a loop around the call.
- **`crossinline`** marks a lambda that is inlined into a *different* body (a nested object's
  method, a `Runnable`), where the enclosing function's frame no longer exists. The compiler
  therefore rejects non-local `return` and allows only labelled returns.
- **`noinline`** parameters are compiled as normal `FunctionN` objects and can be stored,
  returned, or passed on. A function with *only* `noinline` lambdas gains nothing from
  `inline` — the compiler warns about exactly this.
- **`reified`** substitutes the concrete type argument at the copy site, so `T::class.java`
  becomes a constant-pool class reference.
- **Public inline functions are ABI.** The body is compiled into every consumer. Changing a
  published inline function's body does not change already-compiled callers, and an inline
  function may not touch non-public API (`@PublishedApi internal` is the escape hatch).
- **Cost model:** inlining trades *N call sites × body size* of bytecode for the removal of
  *N* function objects and *N* virtual calls. For a 3-line body that is obviously a win; for
  a 50-line body called from 80 places it is 4,000 lines of duplicated bytecode, more dex,
  more pages to fault in at startup, and a colder instruction cache.
- Stdlib collection operations (`map`, `filter`, `forEach`, `let`, `apply`, `use`,
  `measureTimeMillis`) are inline for exactly this reason — but note that only the *lambda*
  overhead disappears. `map` still allocates its destination `ArrayList`.

### 6 · ⚠️ Caveats & gotchas
- **Debugging inlined frames is worse.** Breakpoints inside an inline lambda land in the
  caller's frame; the stack trace shows the *caller's* line numbers, not the helper's. This
  is the single most common complaint about heavily inlined DSLs.
- **`inline` + `try/finally` + non-local return interact.** `return` from inside an inlined
  lambda still runs the enclosing `finally` blocks — correct, but easy to reason about wrongly
  when the helper does resource cleanup.
- **Public inline functions freeze their bodies into consumers.** For a published library this
  means a bug fix inside an inline function does not reach apps until they recompile. Treat
  `public inline` as ABI, not implementation.
- **Public inline functions cannot use `private` or `internal` members**, because the body is copied
  into other modules. Mark the member `@PublishedApi internal`, which puts it in the ABI too. A
  private inline function has no such limit.
- **`reified` forces `inline`**, so every reified helper carries the size cost whether or not
  it takes a lambda.
- **`suspend inline` + `crossinline` corner cases:** a `crossinline` lambda invoked inside a
  non-suspending object cannot itself suspend. The error message ("Suspension functions can be
  called only within coroutine body") is confusing because the source looks suspend-capable.

### 7 · 🧠 Misconceptions
- *"`inline` makes code faster."* It removes lambda allocation and one call. It also increases
  code size, which can make cold start and instruction-cache behaviour *worse*. Measure.
- *"Inlining eliminates all allocation in `list.map { }`."* It eliminates the `Function1`. The
  new `ArrayList` for the result is still allocated, per call, per operator in the chain.
- *"R8 will inline it anyway, so the keyword is pointless."* R8 inlines by its own heuristics,
  only in release, and only where it can prove safety. `inline` is a *guarantee*, in every
  build, and is the only route to non-local returns and `reified`.
- *"`crossinline` means 'don't inline'."* It still inlines. It only forbids non-local return.
- *"Marking everything `inline` is free."* The compiler emits a warning for inline functions
  with no functional parameters precisely because it usually isn't.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| No `FunctionN` allocation per call → no GC pressure in per-frame code | Bytecode duplicated at every call site → dex growth, more pages at cold start |
| Enables non-local return, which makes `forEach`/`use`/`run` behave like language constructs | Stack traces and breakpoints attribute to the caller, hurting debuggability |
| Enables `reified`, removing the need for `Class<T>` tokens | Public inline bodies become ABI and cannot be hot-fixed for existing consumers |
| Guaranteed in debug builds too, unlike JIT/R8 inlining | Cannot touch `private` members without widening them to `@PublishedApi` |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Small higher-order utilities (≤ ~10 lines) taking a lambda | For a large body, take the lambda as a normal parameter and accept the object |
| Anything needing `reified` or non-local return | If you only need a type token, pass `KClass<T>`/`Class<T>` to a normal function |
| Per-frame / per-item code paths where allocation shows in the profiler | Cold, once-per-screen code — inlining only costs size there |
| `crossinline` when the lambda escapes into a `Runnable`/listener/object | Use `noinline` when the lambda must be stored — don't fight the compiler with `crossinline` |

### 10 · 🔍 How to observe it
- Decompile a caller of an inline function: the helper's statements appear *in the caller*, and
  no `Function0`/`Function1` class is referenced.
- In the caller's bytecode, an `invokedynamic … Function1` instruction marks a lambda that was
  **not** inlined. In the dex the same lambda appears as a class named
  `…$$ExternalSyntheticLambda0`. (Before Kotlin 2.0 each one was a separate `…$1.class` file.)
- APK Analyzer method count and total dex size, comparing a build with a helper `inline` vs
  not, is the only honest measure of the size trade.
- Allocation Tracker / Memory Profiler in a *release* build: a hot loop that stopped allocating
  `Function1` instances is the visible payoff.

### 11 · 📚 References
- <https://kotlinlang.org/docs/inline-functions.html>
- <https://kotlinlang.org/docs/lambdas.html>
- <https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview>

`inline` removes a lambda object. Value classes remove a wrapper object, with rules of their own about when it comes back.

---

## value class and @JvmInline boxing rules

A user id and an order id are both text. Nothing stops you passing one where the other belongs:

```kotlin
@JvmInline
value class UserId(val raw: String)

@JvmInline
value class OrderId(val raw: String)

fun cancel(order: OrderId) = println("cancelling ${order.raw}")

fun main() {
    val user = UserId("u-42")
    val order = OrderId("o-7")
    cancel(order)
    // cancel(user)      // does not compile: UserId is not OrderId
    println(user.raw)
}
```

```text
cancelling o-7
u-42
```

A `data class` would give the same safety but create an extra object for every id. A **value class** exists in the type checker, while in the compiled code it is usually just the `String` inside. "Usually" is the interesting word. When the compiler cannot use the bare value it wraps it in a real object, which is called **boxing**.

### 1 · In one line
**A value class is a separate type for the compiler and usually just its one inner value in the
compiled code. It becomes a real object when it is used as another type, such as `Any` or a
list element.**

### 2 · The problem it solves
Giving identifiers their own types is the cheapest bug prevention there is: with
`fun pay(to: AccountId, order: OrderId)`, swapping the arguments does not compile, whereas with
`fun pay(to: String, order: String)` it does. (Two parameters of the *same* type can still be
swapped; use named arguments there.) But making `AccountId` an ordinary class means
one heap object per identifier, and Android apps handle thousands of them per screen. Before
value classes the choice was "type safety" or "no allocation". (To **allocate** is to create an object in the
**heap**, the memory shared by the whole app.)

Type aliases are not a substitute: `typealias AccountId = String` is assignment-compatible
with `String`, so it prevents nothing.

### 3 · Example

```kotlin
@JvmInline
value class UserId(val raw: String) {
    init { require(raw.isNotBlank()) { "UserId must not be blank" } }
    val isAnonymous: Boolean get() = raw.startsWith("anon-")
}

// ── UNBOXED: the static type is exactly UserId ────────────────────────────
fun loadProfile(id: UserId): Profile = repository.profile(id)
loadProfile(UserId("u-42"))
// Decompiles to: Profile loadProfile-<hash>(String id)  — the String is passed directly.
// `id.isAnonymous` becomes a static call: UserId.isAnonymous-impl(id)

// ── NULLABLE: depends on what is inside ───────────────────────────────────
var lastViewed: UserId? = UserId("u-42")     // still a String, which may be null
var refund: Cents? = Cents(500L)             // BOXED #1: a long cannot be null

// ── BOXED #2: generic position ────────────────────────────────────────────
val recents: List<UserId> = listOf(UserId("u-1"), UserId("u-2"))
// Each element is boxed on the way in; reading one back unwraps it (unbox-impl).

// ── BOXED #3: Any / interface ─────────────────────────────────────────────
analytics.logEvent("open", mapOf("id" to UserId("u-42")))  // Map<String, Any> → boxed
Log.d("nav", "opening ${UserId("u-42")}")    // NOT boxed: calls the static toString-impl(String)

// ── Letting Java create and pass one ──────────────────────────────────────
@OptIn(ExperimentalStdlibApi::class)
@JvmExposeBoxed
@JvmInline
value class Cents(val amount: Long)          // now `new Cents(500L)` works from Java

// ── 🟢 The design that actually avoids allocation ─────────────────────────
// Keep the value class at the *edges* of hot paths, and store the raw type inside them.
class RecentsCache {
    private val ids = ArrayList<String>()                    // raw storage: no boxing
    fun add(id: UserId) { ids += id.raw }                    // unbox once, at the edge
    fun snapshot(): List<UserId> = ids.map(::UserId)         // box only when handing out
}
```

**What each line compiles to**

| Step | Kotlin Call Site | Static Type Seen by Compiler | Emitted JVM Bytecode Equivalent | Heap Wrapper Allocated? |
|---|---|---|---|---|
| **1** | `val id = UserId("u-42")` | `UserId` (exact non-null) | `String id = UserId.constructor-impl("u-42");` | **No (0 allocs)** — raw `String` reference kept in local slot |
| **2** | `loadProfile(id)` | `UserId` parameter | `loadProfile-hash(id);` | **No (0 allocs)** — passed as raw `String` |
| **3** | `val maybeId: UserId? = null` vs `val maybeCents: Cents? = Cents(500L)` | Nullable `UserId?` (non-null ref carrier) vs `Cents?` (primitive carrier) | `String maybeId = null;` vs `Cents maybeCents = Cents.box-impl(500L);` | **`UserId?`: No** (`null` reference represents `null`); **`Cents?`: Yes (+1 `Cents` box)** because primitive `long` has no `null` bit pattern |
| **4** | `val list = listOf(id)` | `List<UserId>` (erased `List<Object>`) | `CollectionsKt.listOf(UserId.box-impl(id));` | **Yes (+1 `UserId` wrapper)** — generic `T` erases to `Object` |
| **5** | `val first = list[0]` | `UserId` (unboxed at read) | `String first = ((UserId) list.get(0)).unbox-impl();` | **No new alloc** — unboxes wrapper back to raw `String` |

`constructor-impl`, `box-impl` and `unbox-impl` are the real names of the generated functions. The first runs your `init` block and returns the plain value, the second wraps it, the third takes it out.

**Values with more than one property.** Kotlin 2.5.0 adds experimental *full value classes*, enabled with `-Xfull-value-classes`: `value class Complex(val re: Double, val im: Double)`. They promise that identity does not matter, which lets future JVMs store them more cheaply; they are not free on Android today. For several fields in production code, use a `data class`.

### 4 · Why it was designed this way
The compiler *always* keeps a real wrapper class around, and chooses per usage whether to use
it. That choice is forced by the JVM, not by Kotlin: when a value sits in an `Object`, a
generic `T` or an interface variable, the only record of what it is comes from the object itself,
and a bare `Int` or `String` would say the wrong thing. Rather than invent a partial rule set, Kotlin
adopted one rule — *boxed whenever used as another type* — and made referential equality
(`===`) a compile error on value classes, because it would be meaningless when the
representation can flip.

Name **mangling** exists for the same reason: `fun compute(x: UInt)` and `fun compute(x: Int)`
would both erase to `compute(int)`, so the compiler appends a stable hash:
`compute-<hashcode>(int)`.

### 5 · 🏗️ How it works internally
- Exactly one property, initialised in the primary constructor. No backing fields for other
  properties, no `lateinit`, no delegated properties. `init` blocks and secondary constructors
  *are* allowed (so validation works), and members compile to **static** methods taking the
  underlying value.
- The class is always `final` and may implement interfaces but never extend a class.
- Where it is **not** boxed: a parameter, local, return type, or field whose declared type is
  the value class itself.
- Where it **is** boxed — one rule, five faces:

| Usage | Why a wrapper is required |
|---|---|
| `Cents?` (nullable, over a primitive or a nullable type) | A `long` has no spare value to mean null. `UserId?` is the exception: it wraps a non-null `String`, so null fits in the `String` slot and nothing is boxed |
| `<T> id(x: T)` | Generic parameters erase to `Object`; there is no `T`-shaped primitive slot |
| `Any` / any interface it implements | An interface reference must point at an object with a vtable |
| `List<UserId>`, `Map<K, UserId>` | **A consequence of the generic rule**, not a separate one — collections store `T` |
| Reflection, JNI, Java callers | They see JVM signatures; the unboxed form is mangled and often uninvokable |

- If the underlying type is itself generic (`value class Wrapper<T>(val value: T)`), the JVM
  signature maps `T` to `Any?` (or the upper bound). A `Wrapper<Int>` then carries a boxed `Integer`,
  though no `Wrapper` object is needed.
- **`===` is forbidden** on value classes; `==` calls the generated `equals`.
- 🧪 **`@JvmExposeBoxed`** (requires `@OptIn(ExperimentalStdlibApi::class)`, or the module-wide
  `-Xjvm-expose-boxed` compiler option) makes Kotlin emit the boxed constructor and boxed
  function variants so Java can actually call them. It does **not** cover inherited functions —
  you must `override` a default interface method for it to get a boxed variant.
- The pre-2.x way to make one value-class function Java-callable is `@JvmName`, which only
  disables mangling; it does not create a callable constructor.

### 6 · ⚠️ Caveats & gotchas
- **Mangled names break reflection-based frameworks.** A `value class` parameter turns
  `loadProfile` into `loadProfile-abc123`. Anything resolving methods by name (older Gson
  paths, hand-rolled reflection, some test utilities) will not find it.
- **Libraries differ, so check each one.** Room supports value classes in entities since 2.6, but
  only through KSP; with KAPT you need a plain column type. Retrofit has no special support, so
  pass `id.raw`, or cover the call with a test. kotlinx-serialization supports value classes but
  writes the *underlying* value, so the JSON shape is the raw type.
- **Equality is structural, identity is undefined.** Two `UserId("u-1")` instances are `==`
  but `===` won't compile. Anything relying on identity (an `IdentityHashMap`, `WeakHashMap`
  keys) is unsound.
- **`init` validation runs each time you call the constructor**, and not when the compiler boxes
  or unboxes an existing value. Putting a `UserId` in a list and taking it out does not validate
  it again. `rows.map { UserId(it.id) }` over 10,000 rows runs the check 10,000 times, so keep a
  regular expression out of `init` if you convert in bulk.
- **Value classes do not reduce field size in a class.** `class Order(val id: UserId)` stores a
  `String` field — same as before. The win is *not allocating a wrapper*, not memory layout.
- You cannot write your own `equals` or `hashCode` in one: Kotlin 2.5.0 reports these names as
  reserved. If you need special equality, use an ordinary class.

### 7 · 🧠 Misconceptions
- *"Value classes are allocation-free."* Only where the declared type is the value class itself.
  Much real code puts them in collections and `Any`-typed maps, which box.
- *"Collections are a special boxing rule."* They are not a rule; they are the **generic** rule.
  `List<UserId>` is `List<T>`.
- *"`typealias` does the same thing more cheaply."* A type alias is assignment-compatible with
  its underlying type and provides zero safety. A value class is a distinct type.
- *"It's just an `Int` at runtime, so `===` is fine."* `===` is a compile error precisely
  because the representation is not stable across usages.
- *"Java can use it if I add `@JvmName`."* `@JvmName` only turns off mangling for a function.
  Constructing the class from Java needs `@JvmExposeBoxed` / `-Xjvm-expose-boxed`.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Distinct compile-time type with (often) zero wrapper allocation | Boxing is invisible in source — only decompilation tells you |
| `init` validation means that holding a `UserId` proves it was checked | The check runs at every constructor call, which adds up in bulk conversion |
| No memory-layout cost vs the raw type in fields | Mangled JVM names break name-based reflection and confuse Java callers |
| Excellent for IDs, units (`Dp`, `Px`, `Cents`, `Millis`) and typed tokens | Library support (Room, Retrofit, Gson) is per-library and often needs converters |
| `===` banned, so identity bugs are impossible by construction | Cannot participate in class hierarchies; can only implement interfaces |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Identifiers and units that are frequently confused (`UserId` vs `OrderId`, `Dp` vs `Px`) | For a multi-field concept use a `data class` — value classes hold exactly one property |
| Wrapping a primitive in a per-frame/per-item hot path | If the value spends its life in `List<T>`/`Map<K,V>`, the wrapper is allocated anyway — measure before assuming a win |
| Wrappers that prove a value was checked, with `require` in `init` | Don't put expensive validation in `init` if you construct thousands at a time |
| Types that stay inside Kotlin | For a Java-facing API prefer a plain type + `@JvmExposeBoxed` only if you really need the wrapper |

### 10 · 🔍 How to observe it
- Decompile and read the JVM signature: `loadProfile-abc123(String)` means **unboxed**;
  `loadProfile(UserId)` means boxed.
- Look for `UserId.box-impl(…)` / `UserId.unbox-impl(…)` calls in decompiled output — each one
  is an allocation or a field read you didn't write.
- Memory Profiler → *Record allocations* on a release build while scrolling a list; a
  `UserId` class showing thousands of instances proves the boxed path.
- `javap -p` on the compiled class shows both the static `…-impl` methods and the boxed
  constructor.

### 11 · 📚 References
- <https://kotlinlang.org/docs/inline-classes.html>
- <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- <https://kotlinlang.org/docs/equality.html>

Both features change the generated code. A contract changes no generated code at all; it changes what the compiler is willing to believe.

---

## Contracts

Your own checking function does not help the compiler the way `if (x != null)` does. A **contract** passes on what the function knows:

```kotlin
import kotlin.contracts.ExperimentalContracts
import kotlin.contracts.contract

@OptIn(ExperimentalContracts::class)
fun hasText(value: String?): Boolean {
    contract { returns(true) implies (value != null) }
    return value != null && value.isNotBlank()
}

fun main() {
    val name: String? = "Asha"
    if (hasText(name)) println(name.length)
}
```

```text
4
```

Remove the `contract` line and `name.length` stops compiling, because the compiler does not look inside `hasText`. With it, you state: "if I return true, the argument was not null." The compiler believes you without checking. (`@OptIn` says you accept that writing contracts is an experimental feature.)

### 1 · In one line
**A contract is a promise a function makes to the compiler, such as "I run this block exactly
once" or "if I return `true`, the argument was not null". The compiler believes it without
checking.**

### 2 · The problem it solves
Before contracts, the compiler had no way to see through a function call. Two everyday things
broke: (a) `val x: Config` assigned inside a `let`/`run` lambda was reported as "must be
initialised", because the compiler could not know the lambda runs exactly once; and (b) a
custom `if (value.isNotNullOrValid()) value.length` never smart-cast, because only the
*built-in* `!= null` check was understood. Every codebase ended up with `!!` sprinkled after
its own validation helpers.

### 3 · Example

```kotlin
import kotlin.contracts.ExperimentalContracts
import kotlin.contracts.InvocationKind
import kotlin.contracts.contract

// ── ① Without a contract, this doesn't compile ───────────────────────────
inline fun <T> withTrace(name: String, block: () -> T): T {
    Trace.beginSection(name); try { return block() } finally { Trace.endSection() }
}
fun load() {
    val config: AppConfig                 // val, assigned inside a lambda
    // withTrace("load") { config = AppConfig.read() }
    // ✗ "'val' cannot be reassigned" (or, if the function is not inline, "captured
    //   values cannot be initialized because of possible reassignments").
    //   The compiler cannot know that the lambda runs exactly once.
}

// ── ② With callsInPlace, it does ─────────────────────────────────────────
@OptIn(ExperimentalContracts::class)
inline fun <T> tracedSection(name: String, block: () -> T): T {
    contract { callsInPlace(block, InvocationKind.EXACTLY_ONCE) }
    Trace.beginSection(name); try { return block() } finally { Trace.endSection() }
}
fun loadFixed() {
    val config: AppConfig
    tracedSection("load") { config = AppConfig.read() }   // ✅ definitely assigned
    println(config.baseUrl)                                // ✅ usable afterwards
}

// ── ③ returns(true) implies — a custom predicate that smart-casts ────────
@OptIn(ExperimentalContracts::class)
fun Response?.isSuccessfulJson(): Boolean {
    contract { returns(true) implies (this@isSuccessfulJson != null) }
    return this != null && code in 200..299 && contentType == "application/json"
}
fun handle(response: Response?) {
    if (response.isSuccessfulJson()) {
        parse(response.body)        // ✅ smart-cast to Response — no `!!`, no `?.`
    }
}

// ── ④ returns() implies — the shape `require`/`check` use ────────────────
@OptIn(ExperimentalContracts::class)
fun requireLoggedIn(session: Session?): Session {
    contract { returns() implies (session != null) }
    return session ?: throw IllegalStateException("No active session")
}

// ── 🔴 A LYING contract: compiles, then crashes with no explanation ──────
@OptIn(ExperimentalContracts::class)
fun String?.looksValid(): Boolean {
    contract { returns(true) implies (this@looksValid != null) }
    return true                      // ← the lie: returns true even for null
}
fun broken(s: String?) {
    if (s.looksValid()) println(s.length)   // NPE at runtime. The compiler let
}                                            // you write s.length with no check
                                             // BECAUSE you promised it was safe.
```

### 4 · Why it was designed this way
Verifying these properties automatically is, in general, undecidable — proving "this lambda is
invoked exactly once on all paths" requires whole-program analysis. So Kotlin made it a
**declaration** instead: the author asserts the property, the compiler uses it, and the author
is responsible for it being true. That is why the syntax is deliberately restricted (the
`contract { }` block must be the first statement, expressed in a tiny DSL) and why custom
contracts still require opt-in — a lying contract makes the compiler generate code based on a
false assumption, and the resulting NPE has no explanation at the crash site.

### 5 · 🏗️ How it works internally
- A contract is declared as the **first statement** in a function body:
  `contract { … }` from `kotlin.contracts`. It is erased — nothing is emitted into bytecode.
  Contract *information* is stored in Kotlin `@Metadata` and resolved by the FIR `CONTRACTS`
  phase, before body resolution, so later phases can use it.
- **Restrictions:** the function must **not** be `open`/`abstract`/`override` (an override could
  violate the parent's contract), the block must be the very first statement, and only
  references to parameters and simple type/nullability checks are accepted — no arbitrary
  expressions. Property getters and some operators may declare contracts since Kotlin 2.2.20.
- **Effect kinds:**

| Effect | Meaning | Enables |
|---|---|---|
| `callsInPlace(block, EXACTLY_ONCE)` | the lambda runs exactly once before returning | `val` assignment inside the lambda; smart casts survive the call |
| `callsInPlace(block, AT_MOST_ONCE / AT_LEAST_ONCE / UNKNOWN)` | weaker guarantees | partial definite-assignment analysis |
| `returns() implies (x != null)` | if the function returns *normally* (doesn't throw), the condition holds | `require`/`check` style asserts that smart-cast afterwards |
| `returns(true) implies (x is Foo)` | boolean-result refinement | custom predicates that smart-cast |
| `returnsNotNull() implies (…)` | non-null-result refinement | nullable-returning validators |
| `(x != null) implies (returnsNotNull())` | the other direction: a non-null argument gives a non-null result (2.2.20+, extra opt-in) | converters that pass null through |

- The stdlib uses these heavily: `require`/`check`/`requireNotNull`/`checkNotNull` use
  `returns() implies`; `isNullOrEmpty`/`isNullOrBlank` use `returns(false) implies (this != null)`;
  all five scope functions and `synchronized`, `repeat`, and `use` use `callsInPlace`.
- The compiler warns when you ignore a result that matters, for example calling `list.sorted()`
  without using the sorted copy. This **unused return value checker** is stable and on by default
  since Kotlin 2.5. 🧪 The still experimental contract `returnsResultOf(block)` tells it that a
  higher-order function returns its lambda's result, so `x?.customLet { builder.append(it) }` is
  accepted while `x?.customLet { "kotlin.$it" }` is reported.

### 6 · ⚠️ Caveats & gotchas
- **The compiler does not verify your contract.** It is an unchecked assertion. A wrong
  contract produces a crash at a call site that contains no visible mistake.
- **Contracts must be the first statement** — not after a log line, not after a `require`.
  The error message ("contract should be the first statement") is clear
  but the constraint is easy to break during a refactor.
- **Not allowed on `open`/`override`/`abstract` functions**, because a subclass could break the
  promise. This rules out contracts on most interface-based APIs.
- **Library consumers inherit your promise.** Loosening a published function so that its
  contract is no longer true breaks callers that were already compiled against it.
- **Custom contracts require `@OptIn(ExperimentalContracts::class)`.** The *stdlib's* contracts
  are stable and need no opt-in; only writing your own does.
- **Contracts are metadata, so they are Kotlin-only.** A Java caller gets nothing, and a
  contract on an `internal` function does not cross module boundaries usefully.
- **`callsInPlace` on a lambda that you store** is a serious lie — the compiler will allow
  `val` assignment that can then happen twice.

### 7 · 🧠 Misconceptions
- *"Contracts add runtime checks."* They emit **nothing**. They are purely a compile-time
  input to the analyser.
- *"Contracts make my code safer."* They make the compiler *more permissive*. They remove
  checks the compiler would otherwise insist on. Safety comes from the contract being true.
- *"`callsInPlace` guarantees the lambda is called once."* It **asserts** it. Nothing enforces
  it.
- *"Contracts are experimental so nothing uses them."* The stdlib uses them everywhere —
  `let`, `run`, `apply`, `also`, `with`, `require`, `check`, `isNullOrEmpty`, `use`,
  `synchronized`, `repeat`. Only *authoring* them is experimental.
- *"I can express any condition."* The DSL accepts only parameter references with null/type
  checks and boolean returns. `returns(true) implies (list.size > 0)` is not expressible.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Zero runtime cost — nothing is emitted | Zero runtime verification — a wrong contract is undetectable until it crashes |
| Removes `!!` after your own validation helpers | Only expressible for nullability/type/invocation-count, not arbitrary invariants |
| Enables `val` initialisation inside lambdas (real DSL ergonomics) | Cannot be used on `open`/`override` functions |
| Powers the stdlib's smart-cast behaviour you already rely on | Custom authoring still needs `@OptIn`, which spreads through call sites in strict setups |
| Contract info travels in `@Metadata` across modules | Invisible to Java consumers |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `callsInPlace(EXACTLY_ONCE)` on your own inline scoping/DSL builders | Don't declare it if the lambda might be stored, retried, or run on another thread |
| `returns(true) implies (x != null)` on a validation predicate you own and can test | Don't add contracts to functions with subtle control flow — write the check inline instead |
| Internal DSLs and assertion helpers in a shared module | Don't try to encode business invariants — the DSL cannot express them |
| Where it removes a real `!!` from many call sites | If it only saves one `?.`, it isn't worth the unchecked assertion |

### 10 · 🔍 How to observe it
- Delete the `contract { }` block and rebuild: the errors that appear at *call sites*
  (definite-assignment, failed smart casts) are exactly what the contract was buying.
- Decompile the function — the contract block is gone entirely. Its absence in bytecode is the
  proof that it is compile-time only.
- Ctrl/Cmd-click into `kotlin.require` or `kotlin.let` in the stdlib sources to read real
  contract declarations.
- Smart-cast behaviour in the IDE (the green tint / type hint after the `if`) is the direct
  visual confirmation the contract was applied.

### 11 · 📚 References
- <https://kotlinlang.org/api/core/kotlin-stdlib/kotlin.contracts/>
- <https://kotlinlang.org/docs/whatsnew24.html>
- <https://kotlinlang.org/docs/scope-functions.html>

Contracts inform the compiler. Annotations inform other tools, and the difficulty there is putting the label where the tool will look.

---

## Annotations and use-site targets

An **annotation** is a label starting with `@` that you attach to code for some tool to read. It does nothing by itself:

```kotlin
annotation class JsonName(val value: String)

class User(@field:JsonName("user_name") val name: String)

fun main() {
    val field = User::class.java.getDeclaredField("name")
    println(field.getAnnotation(JsonName::class.java)?.value)
}
```

```text
user_name
```

Here `main` plays the tool. A JSON library does the same: it reads the label and uses `user_name` as the key. The question this section answers is what `@field:` is for. One Kotlin property becomes several things in bytecode (a constructor parameter, a field, a getter), and a tool finds the label only if it looks at the right one.

### 1 · In one line
**One Kotlin property becomes several things in bytecode, and a prefix such as `@field:` or
`@get:` says which of them an annotation is attached to.**

### 2 · The problem it solves
`data class User(@SerializedName("user_name") val name: String)` is one Kotlin declaration and
up to four Java elements. Annotation processors and reflective libraries each read a
*different* element: Gson reads fields, Jakarta Bean Validation reads getters or fields, Hilt's
field injection reads fields, Moshi's code-gen reads constructor parameters. Without a way to
target the element, half of these libraries would silently see nothing — and "silently" is the
operative word: a misplaced annotation produces a wrong-JSON-key or an uninjected field, not a
compile error.

### 3 · Example

```kotlin
// ── ① The default is usually right — don't cargo-cult @field: ─────────────
data class UserDto(
    @SerializedName("user_name") val name: String,   // ✅ lands on the FIELD by default
    @SerializedName("avatar_url") val avatarUrl: String?,
)
// Decompiled: @SerializedName("user_name") private final String name;
// Adding @field: here changes nothing. It is a clarity choice, not a fix.

// ── ② When you DO need an explicit target: the getter ────────────────────
class UploadQueue {
    @get:VisibleForTesting                      // Java test code inspects the GETTER
    internal val pendingCount: Int get() = queue.size

    @set:Inject                                  // inject through the SETTER, not the field
    var uploader: Uploader? = null

    private val queue = ArrayDeque<Upload>()
}

// ── ③ @all: — one annotation, every applicable element ───────────────────
data class Registration(
    @all:NotBlank val email: String,     // → param, field, getter
    @all:NotBlank var nickname: String,  // → param, field, getter, setparam
    // also the Kotlin `property`, for annotations whose @Target allows it; Java ones cannot
)

// ── ④ 🔴 The real-world failure: annotating the wrong element ────────────
class ReportBuilder {
    // A validator that reads GETTERS sees nothing here: the default put it on the field.
    @NotBlank val title: String = ""              // 🔴 silently unvalidated
    @get:NotBlank val subtitle: String = ""       // 🟢 now the getter carries it
}
// There is no compile error either way. The symptom is "validation never fires".

// ── ⑤ Retention decides whether reflection can see it at all ─────────────
@Retention(AnnotationRetention.RUNTIME)          // readable by reflective libraries
@Target(AnnotationTarget.FIELD, AnnotationTarget.VALUE_PARAMETER)
annotation class Redact

@Retention(AnnotationRetention.SOURCE)           // erased; only KSP/lint can see it
@Target(AnnotationTarget.CLASS)
annotation class GenerateBuilder

data class Payment(val id: String, @Redact val cardNumber: String)
fun scrub(p: Payment) = Payment::class.java.declaredFields
    .filter { it.isAnnotationPresent(Redact::class.java) }   // only works at RUNTIME retention
    .map { it.name }

// ── ⑥ File-level annotations go before the package directive ─────────────
// @file:JvmName("Payments")
// @file:Suppress("NOTHING_TO_INLINE")
// package com.example.billing
```

### 4 · Why it was designed this way
Kotlin could have picked one element and always used it, but that would break whichever
library expects a different one. Instead the compiler applies a **deterministic default based
on the annotation's own `@Target`**, and offers explicit targets for the cases where the
default is not what a specific processor needs. This is why "always write `@field:`" is bad
advice: it overrides a default that is usually already correct, and it can *break* processors
that read parameters.

### 5 · 🏗️ How it works internally

**Full target list:** `file`, `field`, `property` (**not visible to Java**), `get`, `set`,
`param`, `setparam`, `receiver`, `delegate` (the hidden delegate field), and the `all`
meta-target.

**Default when you specify nothing.** The compiler picks based on the annotation's `@Target`,
choosing **one or more** in this order:
1. `param` — the constructor parameter,
2. `property` — the Kotlin property (invisible to Java),
3. `field` — the backing field, *only if `property` is not applicable*.

If none of the three is applicable, the annotation is an error and you must be explicit.

Worked example from the Kotlin docs, using an annotation targeting both `PARAMETER` and `FIELD`:
```kotlin
data class User(
    val username: String,
    @Email val email: String,           // ⇒ @param:Email AND @field:Email
) {
    @Email val secondaryEmail: String? = null   // ⇒ @field:Email only (not in the ctor)
}
```

**Applying this to the libraries people actually get wrong:**

| Annotation | Its `@Target` | Default landing spot | Do you need `@field:`? |
|---|---|---|---|
| Gson `@SerializedName` | `FIELD`, `METHOD` | the **field** (a Java annotation cannot target Kotlin `property`) | **No** — a plain backed property already puts it there. Use `@field:` only for clarity or to resolve an ambiguity. |
| Moshi `@Json` with `@JsonClass(generateAdapter = true)` | none declared | constructor parameter **and** property; the generated adapter is built from those | **No**, and `@field:` puts it where Moshi's Kotlin support does not look |
| Hilt `@Inject` on a `lateinit var` | `FIELD`, `METHOD`, `CONSTRUCTOR` | the **field** (field injection works) | No for modern Hilt — but `@field:` is harmless and makes the intent explicit |
| Room `@ColumnInfo` on a constructor `val` | `FIELD` | the field | No |
| Jakarta/JSR-380 validators (`@NotBlank`, `@Email`) | usually `METHOD`, `FIELD`, `PARAMETER` | param **and** field | Depends on whether your validator reads getters — then `@get:` |
| `@VisibleForTesting`, `@Deprecated` on a property | property-level | the property | Use `@get:`/`@set:` when you need it on the accessor for Java consumers |

**The `all` meta-target** propagates one annotation to *every* applicable element: `param` (if
in the primary constructor), `property`, `field` (if there is one), `get`, `setparam` (for
`var`), and the Java-only `RECORD_COMPONENT` for `@JvmRecord` classes. Limitations: it does not
propagate to types, extension receivers, or context parameters; `@all:[A B]` is forbidden (write
`@all:A @all:B`); and it cannot be used on delegated properties.

> ✅ Annotation use-site targets — including `@all:` — were promoted to **Stable** in Kotlin
> 2.4.0, alongside context parameters and explicit backing fields.

**Retention** controls visibility: `SOURCE` (compiler/lint only, erased), `BINARY` (in the
class file, invisible to runtime reflection), `RUNTIME` (default; readable via reflection).
KSP and KAPT both work with `SOURCE`+ retention; a runtime-reflective library needs `RUNTIME`.

**Multiple annotations, one target:** `@set:[Inject VisibleForTesting] var collaborator: Collaborator`.

### 6 · ⚠️ Caveats & gotchas
- **Wrong target fails silently.** There is no diagnostic for "this processor didn't see your
  annotation". The symptom is a missing JSON key, an uninjected dependency, or validation that
  never runs.
- **`property`-target annotations are invisible to Java**, so a Java-based processor or
  reflective library will never see them. This is why some libraries insist on `@field:`.
- **Migrating KAPT → KSP can change which element a processor reads.** KSP sees Kotlin
  declarations; KAPT saw a Java stub. Regenerate and diff the generated sources after migrating.
- **`@JvmField` and use-site targets interact.** `@JvmField` removes the accessors, so a
  `@get:`-targeted annotation on the same property has nowhere to go.
- **`@all:` cannot be combined in brackets** and cannot be used on delegated properties.
- **Annotation arguments cannot be nullable** (the JVM cannot store `null` in an annotation
  attribute) and must be primitives, `String`, `KClass`, enums, other annotations, or arrays of
  those.
- **Kotlin's `@Target` and Java's `ElementType` are not identical.** Kotlin's `PROPERTY` has no
  Java counterpart; a Java-declared annotation can never target it.

### 7 · 🧠 Misconceptions
- *"You always need `@field:` for Gson/Moshi/Room."* You usually do **not**. `@SerializedName`
  targets `FIELD`, and a plain backed property already places it on the field. Blanket
  `@field:` can actively break processors (like Moshi's reflective adapter) that read the
  constructor parameter.
- *"The annotation goes on the property, so any tool can find it."* The Kotlin `property`
  target is invisible to Java and to `Class.getDeclaredFields()`.
- *"If it compiles, the processor saw it."* Annotation placement is never a compile error as
  long as *some* target is applicable.
- *"`@all:` is a safe default."* It puts the annotation on five elements; a processor that
  scans multiple elements can now see it multiple times and register duplicates.
- *"Retention doesn't matter if I use KSP."* KSP reads source-level symbols, but any
  *runtime* reflection (Gson, Jackson, hand-rolled) needs `RUNTIME` retention.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Precise control over which JVM element carries the metadata | The rules are non-obvious and the failure mode is silence |
| Default placement is deterministic and documented | The default differs per annotation, because it depends on that annotation's `@Target` |
| `@all:` removes repetition for validation-style annotations | Multiplies the annotation across five elements, which some processors double-count |
| Stable since Kotlin 2.4 — behaviour is now settled | Older codebases carry defensive `@field:` everywhere from the pre-2.4 era |
| `SOURCE` retention keeps codegen-only annotations out of the artifact | Getting retention wrong makes a reflective library silently blind |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Rely on the default when the annotation's `@Target` already names the element you need | Don't add `@field:` reflexively — check the annotation's `@Target` first |
| `@get:` when a Java consumer or a getter-scanning validator must see it | Don't use `@get:` for Gson/Room — they read fields |
| `@param:` when a constructor-parameter-reading processor needs it (some reflective adapters) | Don't use `@param:` on a body property — there is no parameter |
| `@all:` for validation annotations that several layers inspect | Don't use `@all:` with processors that register per-element |
| `SOURCE` retention for pure code-gen markers | Use `RUNTIME` only when something genuinely reflects at runtime |

### 10 · 🔍 How to observe it
- **Decompile.** The annotation appears literally on the field, getter, or parameter. This is
  the only definitive answer and takes 15 seconds.
- Inspect `build/generated/ksp/<variant>/kotlin/` (or `build/generated/source/kapt/`) — if the
  generated adapter/module doesn't mention your property, the processor didn't see it.
- For KAPT specifically, read the stub in `build/tmp/kapt3/stubs/` — that is literally what the
  processor was given.
- A quick runtime probe: `MyClass::class.java.getDeclaredField("x").annotations` vs
  `getDeclaredMethod("getX").annotations`.

### 11 · 📚 References
- <https://kotlinlang.org/docs/annotations.html>
- <https://kotlinlang.org/docs/whatsnew24.html>
- <https://developer.android.com/training/dependency-injection/hilt-android>
- <https://developer.android.com/training/data-storage/room>

Some tools read annotations during the build, others while the app runs. The second kind uses reflection.

---

## Reflection

Normally code names the things it uses. **Reflection** is code that looks up classes, fields and functions while the app is running, by asking the runtime:

```kotlin
class Item(val name: String, val price: Int)

fun main() {
    val item = Item("tea", 20)
    println(item::class.simpleName)
    for (field in item.javaClass.declaredFields) {
        field.isAccessible = true
        println("${field.name} = ${field.get(item)}")
    }
}
```

```text
Item
name = tea
price = 20
```

A library can use this to turn any object into JSON without knowing your classes. The cost is that the compiler and R8 cannot see which fields you will ask for. If R8 renames `price` to `a` in the release build, this prints `a = 20`, and code that asks for `"price"` by name crashes.

### 1 · In one line
**Reflection inspects classes while the app runs. Naming a class with `::class.java` is free;
listing its Kotlin members needs the `kotlin-reflect` library, which is large, slow to start and
works against R8.**

### 2 · The problem it solves
Generic frameworks — JSON parsers, DI containers, ORMs, test runners — need to work with types
they were not compiled against. Reflection is the escape hatch that lets one library serialize
*your* classes. Kotlin adds a second problem: the JVM's reflection API has no idea about
nullability, default parameter values, `data class` `componentN`s, properties (as opposed to
getter/setter pairs), or `object` singletons — all of which live in the `@Metadata` annotation.

### 3 · Example

```kotlin
// ── The cheap forms: use these freely ────────────────────────────────────
startActivity(Intent(this, DetailActivity::class.java))    // class literal — free
val isCompose: Boolean = view::class.java == ComposeView::class.java
Log.d("nav", "handling ${state::class.simpleName}")        // KClass.simpleName — cheap

// ── The expensive form: needs kotlin-reflect, and it shows ───────────────
// dependencies { implementation(kotlin("reflect")) }   // 🔺 rarely correct on Android
fun describe(model: Any) {
    model::class.memberProperties.forEach { p ->         // ← requires kotlin-reflect
        println("${p.name}: ${p.returnType} = ${p.getter.call(model)}")
    }
}
// First call on a class: parse @Metadata protobuf, build KClass/KProperty graph.
// On a cold start this is tens of milliseconds and a burst of allocations.

// ── 🔴 The classic release-only crash ────────────────────────────────────
class AnalyticsRouter {
    fun route(eventName: String) {
        val handler = Class.forName("com.app.analytics.${eventName}Handler")  // 🔴
            .getDeclaredConstructor().newInstance()
    }
}
// Debug: works. Release: R8 renamed `LoginHandler` to `a.b.c` and possibly removed it.
// ClassNotFoundException, only on the Play build, only for some users.

// FIXED — option A (🟢 best): no reflection at all
interface AnalyticsHandler { fun handle(event: Event) }
class AnalyticsRouterFixed @Inject constructor(
    private val handlers: Map<String, @JvmSuppressWildcards Provider<AnalyticsHandler>>,
) { fun route(name: String) = handlers[name]?.get() }

// FIXED — option B: a narrow keep rule (proguard-rules.pro)
//   -keep class com.app.analytics.*Handler { <init>(); }

// ── Prefer generated adapters over reflective ones ───────────────────────
@JsonClass(generateAdapter = true)                 // Moshi: KSP writes a real adapter class
data class UserDto(val id: String, val name: String)

@Serializable                                      // kotlinx.serialization: compiler plugin
data class OrderDto(val id: String, val total: Long)
// Both are compile-time; neither needs kotlin-reflect, neither needs keep rules,
// and both preserve Kotlin nullability and default values that reflection would lose.
```

### 4 · Why it was designed this way
Kotlin deliberately split reflection in two. The **class literal** (`::class`, `KClass`) is in
the standard library and costs essentially nothing — it wraps a `Class` object. Everything that
requires *parsing `@Metadata`* — `KClass.members`, `KFunction.parameters`, `callBy` with
defaults, `KProperty.returnType.isMarkedNullable` — lives in the separate `kotlin-reflect`
artifact, which is a multi-megabyte dependency. That split exists precisely so Android apps can
use `::class.java` freely without shipping the heavy machinery.

### 5 · 🏗️ How it works internally
- `Foo::class.java` → a JVM class literal (an `LDC` of a class constant). Free.
- `Foo::class` → `Reflection.getOrCreateKotlinClass(Foo.class)`. Without `kotlin-reflect` on the
  classpath this returns a **limited** `KClass` implementation that supports `simpleName`,
  `qualifiedName`, `isInstance`, and `java` — and throws
  `KotlinReflectionNotSupportedError` for `members`, `constructors`, `primaryConstructor`, etc.
- `instance::class` gives the **runtime** class; `Foo::class` gives the static one. For a
  proxied or subclassed instance these differ.
- **`@Metadata`.** Every Kotlin class carries a `kotlin.Metadata` annotation holding a
  protobuf-encoded description of the Kotlin-level declarations. `kotlin-reflect` parses it
  lazily on first rich access. This is why the *first* reflective call on a class is
  dramatically more expensive than subsequent ones, and why reflection cost concentrates at
  startup.
- **`kotlin-reflect` size.** It is a substantial artifact (order of ~3 MB of jar, thousands of
  methods) whose whole point is to be reachable from arbitrary types — so R8 cannot shrink much
  of it, and you end up adding broad keep rules to stop it breaking.
- **R8 interaction.** R8 renames and removes anything it cannot prove is used. Reflection by
  name (`Class.forName("com.app.Foo")`, `getDeclaredField("token")`) is invisible to that
  analysis. The consequences are `ClassNotFoundException`/`NoSuchFieldException` **only in
  release builds**, which is the single most common "works in debug, crashes in release" bug.
  Fixes, in order of preference: (1) don't reflect — use code generation; (2) a narrow
  `-keep class com.app.model.** { <init>(...); <fields>; }`; (3) `@Keep` on specific classes; (4) never a
  blanket `-keep class **`.
- **`@Keep`** (`androidx.annotation.Keep`) is honoured by AGP's default R8 configuration and
  prevents removal *and* renaming of the annotated element, which also blocks most optimisation of
  that element.

### 6 · ⚠️ Caveats & gotchas
- **`kotlin-reflect` can arrive transitively.** A JSON library or a logging framework can pull it
  into your release classpath. Check with
  `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`.
- **`::class` on a value class or a lambda is surprising.** A lambda's `::class` is its
  generated class, whose name means nothing; a boxed value class reports the wrapper.
- **`javaClass` vs `::class.java` vs `::class.javaObjectType`** differ for primitives:
  `Int::class.java` is `int.class`, `Int::class.javaObjectType` is `Integer.class`. Passing the
  wrong one to a reflective API fails with a confusing "no such method".
- **Reflection hides uses from R8.** Reflection does not keep its target by itself: a name computed
  at run time needs a keep rule. The rule pins what it matches, and whatever that code uses has to
  stay as well, though R8 may still rename and optimise those parts. One `@Keep` can hold on to a
  surprising amount.
- **Reflective `Field.setAccessible(true)` on platform classes** is restricted on modern Android
  (non-SDK interface restrictions) and will fail or warn depending on API level and list.
- **Enum `values()` via reflection**, annotation scanning at startup, and classpath scanning are
  all things that were normal on the JVM and are wrong on Android — there is no classpath to
  scan and startup budget is measured in tens of milliseconds.

### 7 · 🧠 Misconceptions
- *"Using `::class` means I'm using reflection."* `::class` and `::class.java` are class
  literals. You are only "using reflection" once you touch members, constructors, or types.
- *"`kotlin-reflect` is bundled with Kotlin."* The stdlib is; `kotlin-reflect` is a **separate
  artifact** you must add deliberately.
- *"R8 handles reflection if I use `@Keep`."* `@Keep` stops removal/renaming of what you
  annotate — it does nothing for a class you forgot to annotate, and it limits optimisation of the
  ones you did.
- *"Reflection is only a performance problem."* On Android its bigger costs are **APK size**
  (the library plus everything the keep rules pin) and **release-only correctness**.
- *"Kotlin reflection and Java reflection are the same."* Java reflection cannot see
  properties, nullability, default parameter values, or `object` semantics — those come from
  `@Metadata`.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| `::class.java` is free and idiomatic for `Intent`s, `Class` tokens, and identity checks | Rich reflection needs a multi-MB artifact you should not ship on Android |
| Kotlin reflection recovers nullability, defaults, and property semantics Java can't see | Parsing `@Metadata` is a cold-start cost concentrated exactly where you can't afford it |
| Enables genuinely generic frameworks and tooling | Name-based reflection breaks under R8 in release only |
| Useful in unit tests / debug tooling where size doesn't matter | Keep rules to make it work pin large subgraphs and inflate the APK |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `::class.java` for `Intent`s, `WorkManager` worker classes, `Class` tokens | — this is not "reflection" and needs no justification |
| `::class.simpleName` for logging and analytics labels | Remember R8 renames it in release; use an explicit constant if the string matters |
| Rich reflection in **unit tests**, debug-only tooling, and Gradle plugins | Never in shipped Android code without a measured, documented reason |
| — | JSON: kotlinx.serialization or Moshi **code-gen** instead of Gson's reflective path |
| — | DI: Hilt/Dagger (compile-time graph) instead of a reflective service locator |
| — | Persistence: Room's KSP processor instead of a reflective ORM |

### 10 · 🔍 How to observe it
- `./gradlew :app:dependencies --configuration releaseRuntimeClasspath | grep reflect` (in
  PowerShell, `Select-String` instead of `grep`) tells you whether `kotlin-reflect` is in the
  release artifact at all.
- APK Analyzer: look for the `kotlin.reflect.jvm.internal` package — its presence and size is
  the direct measurement.
- `build/outputs/mapping/release/usage.txt` (what R8 removed) and `seeds.txt` (what your keep
  rules pinned) show the blast radius of each keep rule.
- Reproduce release-only reflection failures by building `assembleRelease` locally with
  `isMinifyEnabled = true` and running the release APK — not the debug one.
- Macrobenchmark cold-start comparison with and without a reflective path is the honest way to
  quantify the startup cost.

### 11 · 📚 References
- <https://kotlinlang.org/docs/reflection.html>
- <https://developer.android.com/build/shrink-code>
- <https://developer.android.com/reference/androidx/annotation/Keep>

You can now follow a Kotlin feature from source to dex. Part 4 applies that at the edges of your code: calls from Java, dependencies between functions, published libraries and the size of the app.

---

## Java interop

Most Android apps contain Java, and so does Android itself. Kotlin and Java classes can call each other, but some Kotlin features have no Java equivalent. Take this function:

```kotlin
object Prices {
    fun format(amount: Int, symbol: String = "₹") = "$symbol$amount"
}
```

From Kotlin you call `Prices.format(20)`. From Java you must write `Prices.INSTANCE.format(20, "₹")`: Java sees an ordinary object held in a field named `INSTANCE`, and has no default arguments. Two annotations fix both:

```kotlin
object Prices {
    @JvmStatic @JvmOverloads
    fun format(amount: Int, symbol: String = "₹") = "$symbol$amount"
}
```

Now Java can write `Prices.format(20)`. If no Java code calls your class, you need none of this section today.

### 1 · In one line
**Java can call any Kotlin class, but it sees the compiled form. A few `@Jvm…` annotations change
that form where a Java caller needs something nicer.**

### 2 · The problem it solves
Every real Android codebase is mixed: legacy Java modules, Java-based libraries, Java
annotation processors, and JNI. A Kotlin API that reads beautifully from Kotlin can be
unusable from Java — default arguments vanish, `object` members require `.INSTANCE`, a
`companion` factory becomes `Type.Companion.create()`, generics sprout wildcards, and a
function that throws `IOException` cannot be caught with a `catch (IOException e)` block.

### 3 · Example

```kotlin
// ── @JvmOverloads: the canonical custom-View constructor ─────────────────
class AvatarView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0,
) : AppCompatImageView(context, attrs, defStyleAttr)
// Generates AvatarView(Context), AvatarView(Context, AttributeSet),
// AvatarView(Context, AttributeSet, int) — which is exactly what the LayoutInflater
// (Java, reflective) needs. WITHOUT it, inflating this view from XML fails at runtime.

// ── @JvmStatic + @JvmField: making a companion usable from Java ──────────
class DownloadWorker(ctx: Context, params: WorkerParameters) : Worker(ctx, params) {
    companion object {
        @JvmField val TAG = "download"              // → public static final String TAG
        const val MAX_ATTEMPTS = 3                  // → static final, inlined into callers
        @JvmStatic fun request(url: String): OneTimeWorkRequest = TODO()
    }
    override fun doWork(): Result = Result.success()
}
// Java: DownloadWorker.request(url);   DownloadWorker.TAG;   DownloadWorker.MAX_ATTEMPTS;
// Without @JvmStatic: DownloadWorker.Companion.request(url);

// ── @Throws: without it, Java cannot catch what you throw ────────────────
class ConfigStore(private val file: File) {
    @Throws(IOException::class)
    fun read(): Config = file.inputStream().use { Config.parse(it) }
}
// Java:  try { store.read(); } catch (IOException e) { … }
//        ← without @Throws this is a COMPILE ERROR in Java:
//          "exception IOException is never thrown in body of corresponding try statement"

// ── @JvmSuppressWildcards: the DI/codegen signature mismatch ─────────────
// Emitted to Java as: Set<? extends Interceptor>  → Dagger binding does not match
fun install(interceptors: Set<Interceptor>) = Unit
// Emitted as: Set<Interceptor>  → matches
fun installExact(interceptors: Set<@JvmSuppressWildcards Interceptor>) = Unit

// ── @file:JvmName + @JvmMultifileClass ───────────────────────────────────
// @file:JvmName("Strings")
// @file:JvmMultifileClass
// package com.app.util
// fun String.slugify(): String = TODO()
// Java: Strings.slugify("Hello World")   (instead of StringUtilKt.slugify, for StringUtil.kt)

// ── 🔴 `internal` is not private to Java ─────────────────────────────────
internal class TokenCache { fun peek(): String? = null }
// Java (same or another module, given the class is on the classpath):
//   new TokenCache().peek();   // compiles — `internal` became public
// 🟢 If it must be inaccessible, put it in a module Java code does not depend on.
```

### 4 · Why it was designed this way
Kotlin's position is that Java interop should be **opt-in and explicit**, not automatic. If
every default argument generated overloads, every Kotlin API would double or triple its method
count — a real cost against the 64K dex limit. So the compiler emits the minimal, correct JVM
shape by default and gives you annotations to widen it exactly where a Java caller exists.

Checked exceptions are the sharpest example: Kotlin removed them because in practice they
produce `catch (Exception ignored) {}` and `throws Exception` signature pollution, and they do
not compose with generics or lambdas. But Java *requires* the `throws` clause to compile a
`catch`, hence `@Throws`.

### 5 · 🏗️ How it works internally

| Annotation / flag | Emits | Cost |
|---|---|---|
| `@JvmOverloads` | one extra overload per default parameter, dropping the defaults one at a time from the right; parameters without a default always stay | N extra methods |
| `@JvmName("x")` | renames the JVM method or, as `@file:JvmName`, the file facade class | none |
| `@JvmMultifileClass` | merges several files into one facade class | none |
| `@JvmStatic` | in a companion, an extra static method on the outer class; in a named `object`, the method itself becomes static | 1 extra method each in a companion |
| `@JvmField` | exposes the backing field, removing the accessors | fewer methods, permanent ABI |
| `@Throws(IOException::class)` | a `throws` clause in the JVM signature | none |
| `@JvmSuppressWildcards` / `@JvmWildcard` | controls generic wildcard emission | none |
| `-jvm-default=…` | how interface bodies are compiled | see below |
| `@IntroducedAt("1.1")` (stable since Kotlin 2.5) | on an optional parameter added later: hidden overloads with the older signatures, so code compiled against the old version keeps working | overloads per version |

**Interface default methods — the three modes:**

| Mode | Behaviour |
|---|---|
| `enable` (**current default**) | Real JVM default methods **plus** compatibility bridges and `DefaultImpls` classes, so older compiled Kotlin keeps working |
| `no-compatibility` | Real JVM default methods **only** — no bridges, no `DefaultImpls`. Correct for new codebases; **breaks binary compatibility** with code compiled against the `DefaultImpls` shape |
| `disable` | 🔵 Legacy: no JVM default methods at all; only `DefaultImpls` |

**Other translation rules that bite:**
- **`internal` becomes `public` in Java bytecode**, with the *name mangled* (`foo$module_name`)
  to prevent accidental cross-module overrides. Public members of an `internal` class are **not**
  mangled and remain callable from Java. So `internal` is not an access guarantee against Java.
- **Property naming:** `var isOpen` → `isOpen()` / `setOpen()`, for **any** type, not just
  `Boolean`.
- **Wildcards:** a covariant `Box<out T>` in a **parameter** position becomes `Box<? extends T>`;
  in a **return** position it does not. See [Generics](#generics-variance-star-projection-erasure-and-reified).
- **`Nothing` has no Java equivalent**, so `List<Nothing>` degrades to the raw type `List`.
- **`KClass` has no automatic conversion from `Class`**; Java must call
  `JvmClassMappingKt.getKotlinClass(Foo.class)`.
- **A class with defaults for *all* constructor parameters gets a no-arg constructor
  automatically**, without `@JvmOverloads`.
- **Value classes are mangled** and need `@JvmName` or 🧪 `@JvmExposeBoxed` to be usable —
  see [value class](#value-class-and-jvminline-boxing-rules).

### 6 · ⚠️ Caveats & gotchas
- **Java can pass `null` into a non-null Kotlin parameter.** The generated
  `Intrinsics.checkNotNullParameter` turns it into an immediate NPE — good — but it is a
  *runtime* failure, and the Java compiler gave no warning.
- **Missing `@JvmOverloads` on a custom View constructor** produces an `InflateException` at
  runtime with a `NoSuchMethodException` cause, because `LayoutInflater` reflects for the
  `(Context, AttributeSet)` constructor.
- **`@JvmOverloads` on a large default-heavy function is a dex bomb** — a function with 6
  defaulted parameters generates 6 extra methods.
- **`@JvmOverloads` on a View passes your default, not the parent's.** The two-argument
  constructor above calls the parent with `defStyleAttr = 0`. For `AppCompatImageView` that is
  harmless. For a button or text field, 0 removes the theme's default style; use the parent's
  value, for example `androidx.appcompat.R.attr.buttonStyle`.
- **`@JvmName` changes the ABI**, can collide with an existing Java method, and renaming again
  later breaks Java callers.
- **Switching `-jvm-default` to `no-compatibility` is a binary-breaking change** for anything
  compiled against the `DefaultImpls` shape.
- **`@JvmField` cannot be applied** to `private`, `open`, `override`, `const`, or delegated
  properties, and removes the ability to add an accessor later.
- **Kotlin `object`s look odd from Java** (`Analytics.INSTANCE.track(...)`), and `Companion` is
  a real, publicly visible nested class.

### 7 · 🧠 Misconceptions
- *"`internal` is invisible to Java."* It compiles to `public` with a mangled name. Java can
  call it; it just looks ugly.
- *"Default arguments work from Java."* They do not — Java sees only the full-arity method
  unless you add `@JvmOverloads` (the compiler-internal `$default` shim is synthetic).
- *"Kotlin has no checked exceptions, so `@Throws` is cosmetic."* Without it, Java code
  **cannot compile** a `catch` for that exception type.
- *"Kotlin's null checks protect Java callers."* They convert a silent bad value into a loud,
  immediate NPE. That is a diagnostic improvement, not prevention.
- *"`@JvmStatic` removes the object."* The object still exists. In a companion the instance method
  does too, with a static one added beside it.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Minimal-by-default JVM surface keeps dex method count down | Every Java-friendliness feature is opt-in and easy to forget until runtime |
| `@JvmOverloads`/`@JvmStatic`/`@JvmField` give precise control | Each one is a permanent ABI commitment for Java consumers |
| `-jvm-default=enable` gives real default methods with a compatibility net | `no-compatibility` is the clean shape but a binary-breaking migration |
| Nullability annotations round-trip so Java tooling sees `@NotNull`/`@Nullable` | Java can still pass `null`; the failure is at runtime |
| `@JvmSuppressWildcards` resolves generic signature mismatches with codegen | Requires understanding wildcard emission rules to use correctly |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `@JvmOverloads` on custom `View` constructors with defaults (XML needs a `(Context, AttributeSet)` constructor; writing it out also works) | Don't apply it to every defaulted function — count the generated methods |
| `@JvmStatic`/`@JvmField` where a Java caller genuinely needs `Type.member` | Skip both in Kotlin-only modules — they only add methods |
| `@Throws` on any Kotlin API a Java caller must `catch` | Don't add it to Kotlin-only APIs; it implies a contract you then own |
| `@JvmSuppressWildcards` on generic collections consumed by Dagger/Hilt/Retrofit | Don't apply it globally — it removes flexibility for real Java callers |
| `-jvm-default=no-compatibility` for **new** Kotlin-only modules | Keep the default `enable` wherever old compiled consumers exist |
| Keeping Java-facing API in a thin, deliberately designed facade module | Don't expose `internal` types and rely on `internal` for security |

### 10 · 🔍 How to observe it
- Write a tiny Java class in `src/test/java` (or a scratch Java file) that calls your API — the
  Java compiler is the definitive test of what your Kotlin surface looks like.
- IntelliJ/Android Studio: *Tools ▸ Kotlin ▸ Show Kotlin Bytecode ▸ Decompile* renders the
  Kotlin as Java, which is exactly the Java-caller view.
- `javap -p -s` on the compiled class lists generated overloads, statics, `DefaultImpls`, and
  `$default` shims with their descriptors.
- The `.api` file written by `./gradlew updateKotlinAbi` is the reviewable record of the surface you
  have committed to.

### 11 · 📚 References
- <https://kotlinlang.org/docs/java-to-kotlin-interop.html>
- <https://kotlinlang.org/docs/java-interop.html>
- <https://kotlinlang.org/docs/gradle-compiler-options.html>
- <https://kotlinlang.org/docs/visibility-modifiers.html>

Interop decides what others see of your functions. The next section is about what your functions need from their surroundings.

---

## Context parameters

Suppose nearly every function in a feature writes to a log. Passing `log` to each one clutters every call. A **context parameter** is a parameter that the compiler fills in from what is already available around the call:

```kotlin
interface Log { fun line(text: String) }

context(log: Log)
fun brew(cups: Int) {
    log.line("brewing $cups")
}

context(log: Log)
fun serve(cups: Int) {
    brew(cups)                 // log is passed along for you
    log.line("served $cups")
}

fun main() {
    val console = object : Log {
        override fun line(text: String) = println("[log] $text")
    }
    context(console) { serve(2) }
}
```

```text
[log] brewing 2
[log] served 2
```

`object : Log { … }` creates a one-off object that implements the interface. Call `serve(2)` outside the `context(console)` block and the compiler reports that no `Log` is available, which a global logger could never tell you.

> ✅ **Stable since Kotlin 2.4.0.** Context parameters were promoted to Stable in 2.4.0 together
> with annotation use-site targets and explicit backing fields. 🧪 Only **explicit context
> arguments** (passing a context by name at the call site, behind `-Xexplicit-context-arguments`)
> remain Experimental.

### 1 · In one line
**A context parameter is an argument the compiler passes for you, taken from what is available
where you make the call.**

### 2 · The problem it solves
Some dependencies are ambient: a logger, a `CoroutineScope`, an analytics tracker, a
`Density`/`LayoutDirection`, a transaction handle, a feature-flag reader. Threading them
explicitly means every intermediate function grows a parameter it does not use; the alternative
— a global singleton or a `ThreadLocal` — destroys testability and makes the dependency
invisible.

Kotlin's earlier answer was the **extension receiver**, but you only get one, and using it for
an ambient dependency consumes the receiver slot you actually wanted for the subject of the
function. `with(scope) { }` and receiver-scoped DSLs are the workaround, and they nest badly.

### 3 · Example

```kotlin
// ══ Before: the dependency is threaded through every signature ═══════════
suspend fun syncAll(api: Api, log: Logger, metrics: Metrics) {
    val users = fetchUsers(api, log, metrics)          // log/metrics only passed through
    val orders = fetchOrders(api, log, metrics)        // …and again
    reconcile(users, orders, log, metrics)             // …and again
}

// ══ After: ambient dependencies become contexts ══════════════════════════
context(log: Logger, metrics: Metrics)
suspend fun syncAll(api: Api) {
    log.d("sync start")
    val users = fetchUsers(api)                        // contexts propagate implicitly
    val orders = fetchOrders(api)
    reconcile(users, orders)
}

context(log: Logger, metrics: Metrics)
suspend fun fetchUsers(api: Api): List<User> {
    val t0 = System.nanoTime()
    return api.users().also { metrics.timing("users", System.nanoTime() - t0) }
}

// Call site: provide the contexts once
suspend fun onRefresh(api: Api) = context(AndroidLogger, FirebaseMetrics) {
    syncAll(api)
}

// ══ Context + extension receiver: both, without conflict ═════════════════
context(density: Density)
fun Dp.toPixels(): Float = with(density) { this@toPixels.toPx() }
//  ^ context = ambient environment        ^ receiver = the subject of the function

// ══ A context-parameterised property must be computed (no backing field) ═
context(prefs: Preferences)
val isDarkMode: Boolean get() = prefs.getBoolean("dark", false)   // 🟢
// context(prefs: Preferences) val cached: Boolean = false        // 🔴 no backing field

// ══ Anonymous context + contextOf<T>() ═══════════════════════════════════
context(_: Transaction)
fun ledgerAppend(entry: Entry) {
    val tx = contextOf<Transaction>()      // retrieve by type when you need the value
    tx.stage(entry)
}

// ══ Testability: the reason to prefer this over a singleton ══════════════
@Test fun `sync reports timing`() = runTest {
    val recorded = RecordingMetrics()
    context(NoopLogger, recorded) { syncAll(FakeApi()) }
    assertTrue(recorded.timings.containsKey("users"))
}
// With a global Metrics singleton this test would need static mocking.
```

### 4 · Why it was designed this way
Context parameters are the successor to the experimental `context receivers` (Kotlin 1.6.20,
never stabilised). The redesign made two decisive changes:

1. **They are named, not anonymous receivers.** `context(users: UserService)` gives the context
   a name, so there is no confusion about which implicit `this` a member call resolves against —
   the single biggest complaint about context receivers.
2. **They are not `this`.** A context parameter does not bring its members into scope
   implicitly, so adding one to a function cannot silently change the resolution of existing
   code inside it.

The design goal is *scoped, statically-resolved, testable* ambient dependencies: unlike a
singleton, the compiler proves the dependency is available; unlike a parameter, callers in a
chain do not have to name it.

### 5 · 🏗️ How it works internally
- Declaration: `context(name: Type) fun f(...)` — the context list precedes `fun`/`val`. Multiple
  contexts are allowed: `context(logger: Logger, tx: Transaction)`.
- **Resolution:** at a call site, the compiler searches the enclosing scopes, nearest first, for a
  value whose type matches each context parameter. An inner `context(…) { }` block therefore hides an
  outer one of the same type. If nothing matches, or two values in the *same* scope do, it is a
  compile error.
- **Providing a context:** `context(value) { … }` introduces one for a block; a function that
  itself declares the same context parameter propagates it automatically.
- `_` declares an **anonymous** context parameter (you need it in scope for propagation but
  never name it); `contextOf<T>()` retrieves a context value by type explicitly.
- **Compilation:** context parameters lower to ordinary leading JVM parameters. There is **no
  runtime cost and no reflection** — the resolution is entirely static, which is exactly why it
  is safe to use on a hot path.
- **Restrictions:** context parameters are not allowed on constructors; a context-parameterised
  property cannot have a backing field or an initialiser (it must be computed); and they cannot
  be used with delegation.
- 🧪 **Explicit context arguments** (`sendNotification(emailSender = smtp)`) let a call site name
  the context when inference is ambiguous — still experimental, behind
  `-Xexplicit-context-arguments`.

### 6 · ⚠️ Caveats & gotchas
- **They are still invisible at the call site.** A reader of `fetchUsers(api)` cannot tell it
  logs and reports metrics without opening the declaration. Keep contexts few and semantically
  obvious.
- **Two matches in the same scope are a compile error**, and you must disambiguate (🧪 explicit
  context arguments, or restructure). A nearer match silently wins over an outer one.
- **They are not `this`.** Members of a context type are *not* implicitly in scope — you use the
  name (`log.d(...)`), unlike with `with(...) { }`.
- **No constructors, no backing fields, no delegation** — the restriction list is real and you
  will hit it when converting existing code.
- **Not a DI container.** They pass what is lexically in scope; they do not build a graph, manage
  lifetimes, or handle scoping. Hilt still owns that.
- **Tooling lag.** Some static-analysis tools, IDE inspections, and code-generation processors
  were written before 2.4 and may not model context parameters correctly yet.
- **Migrating from the old `context receivers`** is not a rename: receivers became named
  parameters and stopped being implicit `this`, so bodies need edits.

### 7 · 🧠 Misconceptions
- *"Context parameters are experimental."* They are **Stable as of Kotlin 2.4.0**. Only explicit
  context *arguments* remain experimental.
- *"They're just renamed context receivers."* The semantics changed: named, not `this`, and
  members are not implicitly in scope.
- *"There's a runtime cost / it uses reflection."* They compile to ordinary leading parameters.
  Zero runtime cost.
- *"They replace dependency injection."* They replace *parameter threading*. Object graph
  construction and lifetime scoping are still DI's job.
- *"More contexts is better."* Each one is an invisible requirement on every caller. Two or
  three is a design; six is a global-state smell with extra steps.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Removes pass-through parameters from intermediate functions | Dependencies become invisible at the call site |
| Compiler-verified availability — unlike a singleton or `ThreadLocal` | Ambiguous types are a hard compile error you must design around |
| Fully testable: swap the context in a `context(...) { }` block | Requires Kotlin 2.4+, so mixed-version codebases can't adopt uniformly |
| Zero runtime cost — lowered to ordinary parameters | Restrictions (no constructors, no backing fields, no delegation) bite during migration |
| Composes with extension receivers instead of competing for the slot | Tooling and processors may not fully model them yet |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Genuinely ambient dependencies: logger, metrics, `Density`, transaction handle | Don't use for the function's *subject* — that's a parameter or receiver |
| Deep call chains where an argument is passed through untouched | Shallow calls — an explicit parameter is clearer |
| Internal/app modules on Kotlin 2.4+ | Public library APIs consumed by older Kotlin, or by Java |
| Scoped DSLs where a receiver slot is already taken | Constructing an object graph — use Hilt/Dagger |
| Test doubles supplied via `context(fake) { }` | Replacing a well-scoped `@Inject` constructor parameter |

### 10 · 🔍 How to observe it
- Decompile: the context parameters appear as **ordinary leading parameters** in the JVM
  signature — proof of the zero-cost claim.
- `javap -s` shows the descriptor with the context types prepended.
- The IDE's *Go to Declaration* on a call is the practical way to discover which contexts a
  function demands.
- Compile errors are the observation mechanism for availability: remove a `context(...) { }`
  wrapper and the call site fails to compile.

### 11 · 📚 References
- <https://kotlinlang.org/docs/context-parameters.html>
- <https://kotlinlang.org/docs/whatsnew24.html>

A context parameter is part of a function's signature, and in a library every public signature is a promise. Explicit API mode makes you write those promises down.

---

## Explicit API mode

When you publish a library, everything `public` is a promise, because other people's code will use it. Kotlin makes declarations public by default, so it is easy to promise something by accident:

```kotlin
class ImageLoader {
    fun load(url: String) = fetch(url)
    fun fetch(url: String) = url.reversed()      // meant as a private helper
}
```

`fetch` is now part of your library. With explicit API mode on, this does not compile. You have to mark the class and `load` as `public` and write `load`'s return type, and mark `fetch` as `private` or `internal`, after which its type may stay inferred. You decide, in writing, what you are promising.

### 1 · In one line
**With explicit API mode on, the compiler rejects any public declaration that does not state its
visibility and its return type.**

### 2 · The problem it solves
Kotlin's defaults are optimised for application code: declarations are `public` unless stated
otherwise, and return types are inferred. In a **library** module both defaults are hazards:

- A helper you forgot to mark `internal` is now public API you must support forever.
- An inferred return type is whatever the implementation happened to produce. Change
  `listOf(...)` to `mutableListOf(...)` and the inferred type goes from `List<T>` to
  `MutableList<T>`. Nobody typed that, and callers can now modify your list.

### 3 · Example

```kotlin
// ══ Without explicit API mode — three accidents, none flagged ════════════
class ImageLoader(private val client: OkHttpClient) {

    fun load(url: String) = client.newCall(Request.Builder().url(url).build())
    //  ^ public by default          ^ inferred return type: okhttp3.Call
    //  You just published OkHttp's Call as part of YOUR API surface.

    fun buildCacheKey(url: String) = url.substringBefore('?').hashCode()
    //  ^ intended as an internal helper — now public API forever

    val defaults = Options(maxSize = 1024)
    //  ^ public mutable-ish surface with an inferred type
}

// ══ With kotlin { explicitApi() } — the compiler forces the decision ═════
public class ImageLoaderFixed(private val client: OkHttpClient) {

    public suspend fun load(url: String): ImageResult =    // 🟢 own type, not OkHttp's
        withContext(Dispatchers.IO) {
            client.newCall(request(url)).execute().use { ImageResult.from(it) }   // reads, then closes
        }

    internal fun buildCacheKey(url: String): Int =         // 🟢 explicitly not API
        url.substringBefore('?').hashCode()

    private fun request(url: String): Request =            // 🟢 implementation detail
        Request.Builder().url(url).build()

    public val defaults: Options = Options(maxSize = 1024) // 🟢 declared type is the contract
}

// ══ What the compiler reports in strict mode ═════════════════════════════
// e: Visibility must be specified in explicit API mode
// e: Return type must be specified in explicit API mode

// ══ Overrides are exempt — visibility is inherited ═══════════════════════
public interface Cache { public fun get(key: String): ByteArray? }
public class DiskCache : Cache {
    override fun get(key: String): ByteArray? = null       // no `public` needed
}

// ══ Migration path for an existing module ════════════════════════════════
// Step 1: kotlin { explicitApiWarning() }   → see the size of the problem
// Step 2: mark helpers `internal`, name the return types
// Step 3: kotlin { explicitApi() }          → lock it in
// Step 4: kotlin { abiValidation() }        → ./gradlew updateKotlinAbi; commit the .api file
//         (needs an @OptIn in the build file; chapter 24 shows it)
```

### 4 · Why it was designed this way
Kotlin would not change the default to `internal` — that would break every existing codebase and
make application code noisier for no benefit. Explicit API mode is the opt-in inverse: modules
that *publish* an API turn it on, modules that don't, don't. It is a per-module Gradle setting
precisely because the trade-off is per-module.

The "explicit return type" half exists because **type inference is an implementation detail**.
Inference is a productivity feature for code nobody else compiles against; for a published API
the type *is* the contract, so it must be written down where a reviewer can see it change.

### 5 · 🏗️ How it works internally
- Enabled in the Kotlin Gradle DSL:
  ```kotlin
  kotlin {
      explicitApi()                                // strict — warnings become errors
      // explicitApiWarning()                      // warnings only, for migration
  }
  ```
  or via the compiler flag `-Xexplicit-api={strict|warning}`.
- **What it requires:**
  1. An explicit visibility modifier on every declaration that would otherwise be public.
  2. An explicit return type on every public function and property.
- **What it exempts:** overrides (visibility is inherited), primary constructors, the
  constructor properties of a `data class`, getters and setters, and anything already
  `internal`/`private`. The constructor properties of an ordinary class are *not* exempt:
  `public class A(val x: Int)` is reported until you write `public val x`.
- **What it does *not* do:** it does not change bytecode, does not add checks, and has **zero
  runtime cost**. It is purely a compile-time discipline.
- **`internal` is not a bytecode guarantee** — it compiles to `public` with a mangled name, so
  Java can still reach it (see [Java interop](#java-interop)). Explicit API mode documents
  intent; module boundaries enforce it.
- **Pair it with an ABI check**, which writes the public surface into an `.api` file under version
  control. Explicit API mode makes the *source* honest; the check makes *changes to the surface*
  visible in code review. It is built into the Kotlin Gradle plugin: `abiValidation()` inside the
  `kotlin {}` block, still behind an opt-in, with the tasks `updateKotlinAbi` and `checkKotlinAbi`.
  Older projects use the separate **binary-compatibility-validator** plugin with `apiDump` and
  `apiCheck`. On AGP 9 that plugin creates no tasks for an Android library, so it checks nothing
  there. [Chapter 24](24-library-design-and-publishing.md) sets up the built-in check step by step.

### 6 · ⚠️ Caveats & gotchas
- **It is verbose in app modules for no benefit.** Nothing compiles against your `:app` module,
  so the discipline buys nothing and costs readability. Enable it on `:core:*`, `:data:*`, and
  published SDK modules.
- **`internal` still compiles to `public`** in bytecode with a mangled name. If a type must be
  unreachable, put it in a module consumers do not depend on.
- **Turning it on mid-project produces hundreds of errors.** Use `explicitApiWarning()` first.
- **Explicit return types can expose types you didn't mean to publish** — writing the type down
  is exactly what reveals that `load()` returns OkHttp's `Call`. That is the feature working,
  but it means adoption often triggers real API redesign, not just annotations.
- **It does not catch everything:** a `data class`'s generated `copy()`/`componentN` are still
  API (see [data class](#data-class-and-data-object)), and `const val` is still inlined into
  consumers (see [Properties and fields](#properties-and-fields)).
- **Not a substitute for a binary-compatibility check.** Explicit API mode says what is public
  *today*; only an `.api` dump in version control tells you when it *changed*.

### 7 · 🧠 Misconceptions
- *"Explicit API mode makes declarations internal by default."* It changes nothing about
  defaults — it **refuses to compile** until you state the visibility yourself.
- *"It has a runtime cost."* None whatsoever; it emits identical bytecode.
- *"`internal` means Java can't touch it."* It becomes `public` with a mangled name.
- *"It guarantees binary compatibility."* It makes the surface explicit. Preventing breaking
  changes needs an ABI check plus review.
- *"Every module should enable it."* App modules gain nothing; the noise is a real cost.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| Accidental public API becomes a compile error | Verbose — every public declaration gains a modifier and a type |
| Return types are written down, so ABI changes appear in the diff | Retrofitting to an existing module is a large mechanical change |
| Forces the "is this really API?" conversation at authoring time | Often surfaces real design problems that need more than annotations |
| Zero runtime cost; pure compile-time discipline | `internal` is still not a bytecode-level guarantee |
| Works well together with an ABI check | Doesn't cover generated members (`copy()`, `componentN`) or `const val` inlining |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Published libraries and SDKs | `:app` and feature modules nothing compiles against |
| Shared `:core`/`:data`/`:domain` modules in a large multi-module app | Prototypes and spike branches |
| Any module whose consumers you cannot atomically recompile | Sample/demo modules |
| Alongside `checkKotlinAbi` in CI | As a *replacement* for a binary-compatibility check |
| `explicitApiWarning()` as the first migration step | Jumping straight to strict mode on a large legacy module |

### 10 · 🔍 How to observe it
- Turn on `explicitApiWarning()` and count the warnings — that number *is* your accidental API
  surface.
- `./gradlew :core:updateKotlinAbi` then read `api/core.api`: every entry is a promise. Diffing this file
  in review is the highest-signal API check available.
- `./gradlew :core:checkKotlinAbi` in CI fails the build on an unreviewed surface change.
- `javap -p` on a release class shows which `internal` members survived and under what mangled
  names.

### 11 · 📚 References
- <https://kotlinlang.org/docs/whatsnew14.html>
- <https://kotlinlang.org/docs/visibility-modifiers.html>
- <https://kotlinlang.org/docs/gradle-compiler-options.html>
- <https://kotlinlang.org/docs/api-guidelines-introduction.html>

The last topic gathers the costs met along the way and shows how to measure them.

---

## Android-specific Kotlin costs

The earlier sections showed what individual features turn into. This one adds up the bill for a phone, where the app has to be downloaded, stored, loaded quickly and run in limited memory.

Three measurements matter, and they are easy to confuse:

- **Download and install size.** How many bytes the user pays for. Most of it is usually images, native libraries and third-party SDKs.
- **Start-up time.** How much code must be loaded and run before the first screen appears.
- **Allocation while running.** How many short-lived objects you create. The **garbage collector** (GC) has to find and free them, and its work competes with drawing.

A feature can be free in one column and expensive in another. `inline` removes an allocation and adds bytes. So the useful question is "which of the three am I trying to improve?", followed by measuring it in a release build.

### 1 · In one line
**Kotlin features turn into classes and methods. R8 removes much of that in a release build, so
measure there, and spend effort only on what the measurement shows.**

### 2 · The problem it solves
This section exists because the JVM's cost model and Android's are different. On a server, an
extra class is nearly free, the JIT has hours to optimise, and startup is rare. On Android:
- the DEX format has a **64K method reference limit per dex file**;
- **every class costs** — class-loading and verification happen during your cold start;
- **APK/AAB size** correlates directly with install conversion;
- there is no long-running JIT warm-up for a screen the user opens once.

Kotlin idioms that cost nothing noticeable on a server may be noticeable here, so measure.

### 3 · Example

```kotlin
// ══ ① Listeners created again for every row that scrolls in ══════════════
class FeedAdapter(private val onClick: (Item) -> Unit) : ListAdapter<Item, VH>(Diff) {
    override fun onBindViewHolder(holder: VH, position: Int) {
        holder.itemView.setOnClickListener { onClick(getItem(position)) }
        holder.share.setOnClickListener { onClick(getItem(position)) }
    }
}
// Two objects per bind, because each lambda captures `position`. It is also a bug:
// if a row above is removed, this row keeps the old position and opens the wrong item.

// 🟢 Set the listener once per ViewHolder and ask for the position when clicked:
class FeedAdapterFixed(private val onClick: (Item) -> Unit) : ListAdapter<Item, VH>(Diff) {
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): VH {
        val holder = VH.inflate(parent)
        val listener = View.OnClickListener {
            val position = holder.bindingAdapterPosition
            if (position != RecyclerView.NO_POSITION) onClick(getItem(position))
        }
        holder.itemView.setOnClickListener(listener)
        holder.share.setOnClickListener(listener)
        return holder
    }
    override fun onBindViewHolder(holder: VH, position: Int) { /* text and images only */ }
}

// ══ ② An empty companion object is a real class ══════════════════════════
class Analytics {
    companion object { }          // 🔴 an entire extra class + instance, for nothing
}
// 🟢 Top-level constants/functions live in a file facade — no companion needed.
const val ANALYTICS_TAG = "analytics"

// ══ ③ Inlining a large function multiplies its body ══════════════════════
inline fun <T> withTiming(label: String, block: () -> T): T {     // 🟠 fine: tiny
    val t0 = SystemClock.elapsedRealtime()
    return try { block() } finally { trace(label, SystemClock.elapsedRealtime() - t0) }
}

inline fun renderReport(data: Report): String {                   // 🔴 wrong: large body,
    /* 200 lines of formatting */                                  //    no lambda parameter
    return TODO()
}
// Inlining is for functions that take lambdas. Inlining a big non-lambda function
// copies 200 lines into every call site → dex bloat and worse code locality.

// ══ ④ @Keep switches off shrinking for a subgraph ════════════════════════
@Keep                                    // 🔴 pins the class AND its members
data class LegacyPayload(
    val id: String,
    val nested: LegacyNested,            // …so LegacyNested must stay in the app too
)
// 🟢 Prefer: don't reflect. Use kotlinx.serialization / Moshi codegen, and keep
// nothing. If you must keep, keep the minimum:
//   -keepclassmembers class com.app.LegacyPayload { <init>(...); <fields>; }

// ══ ⑤ enum vs @IntDef on a genuinely hot, tiny value ═════════════════════
enum class LoadState { Idle, Loading, Error }     // class + $VALUES + values() + valueOf()
// For app-level state this is correct and readable — enums are fine.
// For a large library API surface or a very constrained dex budget, @IntDef is the
// zero-class alternative — at the cost of type safety. Measure before switching.
```

### 4 · Why it was designed this way
Kotlin was designed as a general JVM language, so its abstractions are implemented in the
straightforward JVM way: a lambda is an object, an `object` is a singleton instance, a property
is a getter/setter pair. Android's answer is not to change the language but to **post-process**
it: D8 desugars and dexes, R8 shrinks, optimises, and renames. Understanding the cost model
means understanding what R8 can and cannot remove.

### 5 · 🏗️ How it works internally

| Kotlin construct | What lands in the dex | Practical cost |
|---|---|---|
| Lambda / SAM conversion, not inlined | A synthetic class per lambda in debug, at *every* API level; R8 merges many in release | Class count, dex size, load time |
| Capturing lambda | A new object each time the creating line runs; captured `var`s become `Ref` objects | Allocation on a hot path |
| `object` declaration | A class + a static `INSTANCE` field, initialised in `<clinit>` | One class, one instance |
| `companion object` | A **separate nested class** + instance, even when empty | One extra class per enclosing class |
| Property | `getX()`/`setX()` method pair unless `@JvmField`/`const` | 1–2 methods each |
| `data class` | `equals`, `hashCode`, `toString`, `copy`, `copy$default`, N × `componentN` | ~5 + N methods |
| `inline fun` | Body duplicated at every call site | Code size × call sites |
| `enum class` | A class, a `$VALUES` array, `values()`, `valueOf()`, plus a class per constant with a body | More than an `@IntDef` (plain `Int` constants checked by lint), though R8 can turn simple enums into ints |
| Default arguments | A `$default` synthetic bridge per function | 1 extra method |
| `sealed` hierarchy | One class per subtype | Class count |
| Coroutines `suspend` | A state-machine class per suspend function that has to resume in the middle | Class count |

[Function types](#function-types-sam-conversion-fun-interface-and-invoke) shows the lambda case in detail.

> 🧠 **Reframe — Why Android's post-bytecode pipeline changes the rules:**
> - **Multidex:** Exceeding 64K method references in one dex file historically required the multidex support library; with `minSdk` 21+ the platform loads multiple dex files natively, so the modern cost is not a crash but **size, class-load time, and a harder-to-optimise app**.
> - **R8 is what makes this tractable:** It removes unreachable classes and methods, inlines small ones, merges classes, and renames everything to short names (which shrinks the string pool significantly). Anything you make un-analysable — reflection by name, `@Keep`, broad keep rules — is excluded from all of that.
> - **`@Keep` is a shrinking opt-out:** `androidx.annotation.Keep` (honoured by AGP's default R8 config) prevents removal *and* renaming, and so also inlining and merging of that element. Whatever its code uses has to stay in the app as well, though R8 may still rename and optimise those parts.
> - **Baseline Profiles are the complementary lever:** They don't reduce size; they tell ART which methods to AOT-compile at install time, removing interpretation and JIT from the startup path.

### 6 · ⚠️ Caveats & gotchas

- **Optimising without measuring is the actual mistake.** Use APK Analyzer and Macrobenchmark
  first; most apps' size is dominated by resources, native libs, and third-party SDKs, not by
  Kotlin idioms.
- **Debug builds are not representative.** They are unminified, unoptimised, and often have
  debuggable-only overhead. Every size and startup measurement must be on a **release** build.
- **`@Keep` and broad keep rules compound.** Each keep anchors everything reachable from it;
  `usage.txt`/`seeds.txt` show the real blast radius.
- **Kotlin `object` initialisation runs in `<clinit>`**, which is thread-safe but happens on
  whichever thread touches it first — a heavy `object` initialiser on the main thread is a
  startup stall.
- **Coroutines add a state-machine class per suspend function with suspension points** — not a
  reason to avoid coroutines, but it is where "why do I have so many classes?" often leads.
- **Removing `kotlin-reflect`** is usually a bigger win than any idiom-level micro-optimisation
  (see [Reflection](#reflection)).

### 7 · 🧠 Misconceptions

- *"Multidex means the 64K limit is solved."* It removes the hard failure; the size and
  class-loading costs remain.
- *"`@Keep` is a safe annotation to sprinkle on model classes."* It stops R8 from shrinking and
  renaming them — a size and performance decision, not a safety net.
- *"Kotlin is heavier than Java, so it's bad for Android."* The stdlib is small and R8 removes
  the unused parts; the real costs come from *specific* idioms used carelessly, and Kotlin's
  null-safety and structured concurrency prevent whole classes of production bugs.
- *"Baseline Profiles reduce APK size."* They improve startup by guiding AOT compilation; they
  do not shrink the app (they add a small profile artifact).

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Cons |
|---|---|
| R8 removes most unused Kotlin machinery automatically | Anything reflective or `@Keep`-pinned is excluded from that |
| Kotlin's stdlib is largely `inline`, so unused extensions cost nothing | Overusing `inline` on large bodies bloats dex |
| Idiomatic Kotlin (sealed state, coroutines) prevents costly production bugs | Each idiom materialises as classes/methods you can measure |
| Baseline Profiles recover most cold-start cost | Requires a Macrobenchmark module and CI discipline to keep current |
| APK Analyzer + `usage.txt`/`seeds.txt` make costs directly observable | Requires release builds to measure anything meaningful |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `isMinifyEnabled = true` + `isShrinkResources = true` for every release build | Never ship an unminified release |
| Baseline Profiles for the cold-start and first-scroll path | Don't hand-write profiles — generate them with Macrobenchmark |
| Hoisting a reusable listener/lambda out of a hot `onBind`/composition | Don't hoist every lambda reflexively — measure |
| kotlinx.serialization / Moshi codegen instead of reflective JSON | Avoid `kotlin-reflect` and `Class.forName` in shipped code |
| Narrow `-keepclassmembers` rules where reflection is unavoidable | Never `-keep class ** { *; }`, never blanket `@Keep` |
| `@IntDef` only where an enum is demonstrably on a hot, dex-critical path | Don't replace enums by default — readability usually wins |

### 10 · 🔍 How to observe it
- **APK Analyzer** (*Build ▸ Analyze APK*) on a **release** build: per-dex class counts, method
  counts, and the size of each package. This is the primary tool.
- `./gradlew :app:assembleRelease` then read `build/outputs/mapping/release/`:
  `usage.txt` (removed), `seeds.txt` (pinned by keep rules), `mapping.txt` (renames).
- **Macrobenchmark** `startupCompilationMode` comparisons quantify cold start with and without a
  Baseline Profile.
- `dexdump`/`d8 --help` or Android Studio's dex viewer to inspect synthetic lambda classes
  (`FeedAdapter$$ExternalSyntheticLambda0`) directly.
- **Perfetto/System Trace** for class-loading and `<clinit>` time during startup — the honest
  answer to "is this `object` initialiser expensive?".
- Diff APK size per PR in CI; a size regression check is far more effective than a one-off audit.

### 11 · 📚 References
- <https://developer.android.com/build/shrink-code>
- <https://developer.android.com/studio/write/java8-support>
- <https://developer.android.com/topic/performance/baselineprofiles/overview>
- <https://developer.android.com/topic/performance/vitals/launch-time>
- <https://developer.android.com/build/multidex>

---

## Exercises

Try each one before opening its answer. All of them run as they are in the playground except where a note says otherwise.

**1. Predict, then run.** What does this print, and why?

```kotlin
data class Order(val id: Int, val items: MutableList<String>) {
    var note = ""
}

fun main() {
    val first = Order(1, mutableListOf("tea")).apply { note = "no sugar" }
    val second = first.copy(id = 2)
    second.items += "samosa"
    println(first.items)
    println("[${second.note}]")
    println(first == Order(1, mutableListOf("tea", "samosa")))
}
```

<details>
<summary>Answer</summary>

```text
[tea, samosa]
[]
true
```

`copy` copies the *reference* to the list, so both orders share one list and the samosa appears in the first order too. `note` is declared in the body, so `copy` does not carry it over and `==` ignores it. Fix the sharing by declaring `items: List<String>` and writing `first.copy(id = 2, items = first.items + "samosa")`, which makes a new list.

</details>

**2. Remove the impossible states.** A payment screen uses `data class PayState(val loading: Boolean, val receiptId: String?, val error: String?)`. Name two combinations that make no sense, then design a type that cannot represent them. A failure may or may not be worth retrying.

<details>
<summary>Answer</summary>

`loading = true` with an `error`, and a `receiptId` together with an `error`, are both meaningless, yet nothing prevents them. A sealed type allows only the real situations:

```kotlin
sealed interface PayState {
    data object Ready : PayState
    data object Paying : PayState
    data class Paid(val receiptId: String) : PayState
    data class Failed(val reason: String, val canRetry: Boolean) : PayState
}

fun button(state: PayState): String = when (state) {
    PayState.Ready -> "Pay"
    PayState.Paying -> "Please wait"
    is PayState.Paid -> "Receipt ${state.receiptId}"
    is PayState.Failed -> if (state.canRetry) "Try again" else "Choose another card"
}

fun main() {
    println(button(PayState.Failed("timeout", canRetry = true)))
}
```

```text
Try again
```

`receiptId` is no longer nullable, because only `Paid` has one. If someone adds `PayState.Refunded`, `button` stops compiling until it is handled.

</details>

**3. Which function runs?**

```kotlin
open class Animal { open fun name() = "animal" }
class Dog : Animal() { override fun name() = "dog" }

fun Animal.greet() = "hello ${name()}"
fun Dog.greet() = "woof"

fun main() {
    val pet: Animal = Dog()
    println(pet.greet())
}
```

<details>
<summary>Answer</summary>

It prints `hello dog`. `greet` is an extension, so the compiler chooses it from the declared type, `Animal`. Inside it, `name()` is a member, so the runtime chooses it from the real object, a `Dog`. The call uses both rules in one line.

</details>

**4. (After the `inline` section) Write a retry helper.** Write `retry(times, action)` that runs `action`, returns its result, and tries again when it throws an `IOException`. After the last failure it should throw that exception. Should it be `inline`? What would go wrong if it caught `Throwable`?

<details>
<summary>Answer</summary>

```kotlin
import java.io.IOException

inline fun <T> retry(times: Int, action: (attempt: Int) -> T): T {
    require(times >= 1) { "times was $times" }
    var last: IOException? = null
    for (attempt in 1..times) {
        try {
            return action(attempt)
        } catch (e: IOException) {
            last = e
        }
    }
    throw checkNotNull(last)
}

fun main() {
    val answer = retry(3) { attempt ->
        println("attempt $attempt")
        if (attempt < 3) throw IOException("offline")
        "menu"
    }
    println(answer)
}
```

```text
attempt 1
attempt 2
attempt 3
menu
```

`inline` is a good fit: the body is small, it takes a lambda, and inlining lets the lambda call suspend functions when the caller is itself in a coroutine. Catching `Throwable` would retry programming errors, running out of memory and, in a coroutine, the `CancellationException` that means "stop". A real network retry also waits a little longer between attempts, so that a struggling server is not hit by every phone at once.

</details>

**5. Where is the wrapper object created?** For each line, say whether a `UserId` object is allocated: (a) `val id = UserId("u1")`, (b) `val maybe: UserId? = id`, (c) `val all = listOf(id)`, (d) `val any: Any = id`. Then answer again for `@JvmInline value class Cents(val amount: Long)`.

<details>
<summary>Answer</summary>

For `UserId`, which wraps a `String`: (a) no, (b) **no**, (c) yes, (d) yes. A `String` variable can already hold null, so `UserId?` is compiled as a `String` that may be null. For `Cents`, which wraps a `long`: (a) no, (b) **yes**, (c) yes, (d) yes. A `long` has no spare value to mean null, so a wrapper is needed.

You can check with `javap -p`: a function taking `UserId?` has a `java.lang.String` parameter, and one taking `Cents?` has a `Cents` parameter.

</details>

**6. Find the crash.** This works in the debug build and fails for users with `ClassNotFoundException`. Explain why, and give two fixes in order of preference.

```kotlin
fun handlerFor(event: String): EventHandler =
    Class.forName("com.shop.events.${event}Handler")
        .getDeclaredConstructor().newInstance() as EventHandler
```

<details>
<summary>Answer</summary>

Debug builds use D8, which keeps every class under its own name. Release builds use R8, which renames classes and removes those that no code refers to. The name here is assembled while the app runs, so R8 cannot see that `LoginHandler` is needed.

1. Refer to the classes directly, for example `when (event) { "Login" -> LoginHandler() … }`, or a map built by dependency injection. R8 can follow that, and a typing mistake becomes a compile error.
2. If the names really are only known at run time, add a narrow keep rule: `-keep class com.shop.events.*Handler { <init>(); }`. It keeps those classes and their no-argument constructors, and nothing else.

</details>

---

## Precise definitions

Look words up here when a later chapter or a review comment uses one. Each entry gives the meaning first and then why it matters.

**Erasure.** The compiler checks type arguments such as the `String` in `List<String>`, then drops them, because the JVM stores only `List`. So `x is List<String>` does not compile, and `x as List<String>` compiles with a warning and fails later, when you first use an element of the wrong type.

**Reified.** A type parameter whose real type is still known inside the function, because the function was inlined where that type was written. Only `inline fun <reified T>` can have one. It happens while compiling; the running app gains no new ability.

**Boxing.** Putting a plain value such as an `int` inside an object, because the place it is going accepts only references to objects. It applies to numbers and to value classes, and happens whenever they are used as some other type.

**Binary compatibility (ABI).** Code that was compiled against the old version of a library still runs with the new one, without recompiling. The names and signatures that compiled code refers to are the library's **ABI**, the application binary interface. `copy()`, `componentN()`, `const val` values and the bodies of public inline functions are all part of it.

**Source compatibility.** Code written against the old version still compiles against the new one. The two can differ: adding a case to a sealed type leaves old compiled code linking correctly, but breaks every exhaustive `when` at the next build.

**Platform type (`T!`).** A type that came from Java with no information about null. You see it in IDE hints and cannot write it yourself. The compiler lets you treat it as `T` or as `T?`, and does not warn you if you choose wrongly.

**Declaration-site variance.** Writing `out` or `in` once, on the class: `interface Source<out T>`. Every use then gets the matching subtype rules.

**Use-site variance, or projection.** Writing `out` or `in` where the type is used: `Array<out Number>`. It restricts that one variable or parameter and is the counterpart of Java's `? extends Number`.

**Immutable, read-only and stable.** *Immutable* means the object never changes. *Read-only* means you cannot change it through this reference, though someone else may. *Stable* is Compose's word: `equals` can be trusted, and Compose is told about any change. `List` is read-only, not immutable, and Compose does not treat it as stable.

**Visible, atomic and thread-safe.** A write is *visible* when other threads are sure to see it. An operation is *atomic* when no thread can observe it half done. A class is *thread-safe* when it stays correct however many threads use it at once. `@Volatile` gives the first and not the second, so `count++` can still lose updates.

**Bridge method.** An extra method the compiler adds so that overriding still works after erasure. It has the erased signature, for example `compare(Object, Object)`, and calls the one you wrote.

**Intrinsic check.** A call such as `Intrinsics.checkNotNullParameter` that the compiler puts at the start of a public function, in case Java passes null. It is why a `NullPointerException` can point at the first line of a function that never used the value.

**Module.** A set of Kotlin files compiled together, such as `:app` or `:core:network` in Gradle. `internal` and sealed types use this boundary.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `object` declaration | **Singleton** ✅ | JVM class initialisation creates exactly one process-local `INSTANCE`, guarded by the class-init lock. | Singleton = the generated object class; access point = the static `INSTANCE` field; lifetime owner = the class loader. See [Singleton](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#singleton). |
| `companion object` factory | **Simple (Static) Factory** ✅ — *not* GoF Factory Method | The caller invokes a named creation function instead of a public constructor; there is no abstract creator hierarchy being specialised. | Product = the enclosing class; Creator = the companion object; direction = callers depend on the factory function, not the constructor. See [Simple (Static) Factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#simple-static-factory). |
| Class delegation `by` | **Decorator / Proxy** 🟡 | The wrapper implements the same interface and forwards to a delegate, optionally overriding selected behaviour. It is a Proxy when it only mediates access, a Decorator when it adds behaviour. | Component = the interface; ConcreteComponent = the delegate; Decorator = the delegating class. **Trap:** the delegate's own internal calls do not dispatch to your override. See [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator). |
| Property delegates (`getValue`/`setValue`) | **Proxy** 🟡 | Every read and write to the property is mediated by another object rather than touching a field directly. | Subject = the property contract; Proxy = the delegate instance stored in the `$delegate` field; Client = the generated accessor. |
| `by lazy` | **Virtual Proxy** ✅ | The expensive real subject is not created until the first access, and the proxy stands in for it until then. | Proxy = the `Lazy<T>` instance; RealSubject = the initialised value; Client = the property getter. |
| Higher-order functions & lambdas | **Strategy / Command** ✅ | Behaviour is passed as a value and invoked later or inside a generic algorithm — Strategy when it parameterises an algorithm, Command when it captures a deferred action. | Strategy/Command = the lambda; Context = the caller (`map`, a retry loop, a click handler); Receiver = the captured collaborator. See [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy). |
| Sealed UI state hierarchy | **State** 🟡 | A closed hierarchy enumerates the legal states and rendering dispatches on the current one — but Kotlin's version keeps transitions in the reducer instead of in the state objects. | Context = the screen; States = the sealed subtypes; transition owner = the ViewModel/reducer. See [State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state). |
| `when` over a sealed hierarchy | **Visitor-like** 🟡 | The operation lives outside the variants and must handle every known subtype — but there is no double dispatch and no visitor object; the compiler's exhaustiveness check replaces both. | Elements = the sealed subtypes; "visitor" = the `when` expression; enforcement = the exhaustiveness checker. |
| Extension functions | **Adapter** 🟡 / **Facade** 🟡 | An extension adapts an existing type to the shape your code wants without modifying or subclassing it — statically, at compile time. | Adaptee = the receiver type; Adapter = the static method with a receiver parameter; Client = the call site. **Not polymorphic.** |
| KSP / annotation processors | **Builder / Abstract Factory** 🟡 | The processor reads declarations and emits concrete factories, adapters, and builders that the runtime resolves against an abstract API. | Abstract product = the adapter/component API; Concrete product = the generated class; Creator = the processor. |
| `Result` / sealed outcome types | **Result Object / Either-style discriminated union** 🟡 — **not** Null Object | Success and failure are both represented as ordinary typed values that the caller must discriminate; nothing supplies a neutral "do-nothing" stand-in, which is what Null Object means. | Producer = the use case; Value = `Result<T>` or the sealed outcome subtypes; Handler = the caller's exhaustive `when` or recovery path. |
| `inline fun` + `reified` | **Template Method** 🟡 | The inline function fixes the algorithm's skeleton and the lambda parameter supplies the varying step — resolved statically instead of by subclassing. | Template = the inline function body; hook = the lambda parameter; binding = compile-time substitution, not virtual dispatch. |

```mermaid
flowchart TD
  Component["Component (interface)<br/>+operation()"]
  ConcreteComponent["ConcreteComponent<br/>+operation()"]
  DelegatingWrapper["DelegatingWrapper<br/>-delegate : Component<br/>+operation()"]
  Note["Kotlin 'by' generates one forwarding method per interface member.<br/>The delegate's own internal calls still target the delegate."]

  ConcreteComponent -. "implements" .-> Component
  DelegatingWrapper -. "implements" .-> Component
  DelegatingWrapper -- "by delegate" --> Component
  DelegatingWrapper --- Note
```

---

## 🎤 Senior-level questions

1. **Why was Kotlin rebuilt around the K2/FIR frontend, and what does an Android team actually feel?**
   The old frontend and the IDE analysed code with two different implementations, so diagnostics could disagree and every language feature had to be built twice. FIR is a single, phase-ordered semantic model (raw → imports → supertypes → types → status → implicit-body resolution) shared by both, which is why K2 is both faster and more consistent. What teams feel is: faster analysis, uniform diagnostics — and a hard dependency on every compiler plugin and processor being K2-compatible, which is why a Kotlin upgrade needs a full build validation, not just a version bump.

2. **Why does Kotlin have no checked exceptions, and what replaced them?**
   The design argument is empirical: at scale, `throws` clauses either become so broad they carry no information or they churn on every refactor, and the observed result is `catch (Exception ignored) {}`. They also do not compose with generics or lambdas. Kotlin's replacement is to move *expected* failure into the **type system** — a nullable return, a sealed outcome, or `Result` — so the compiler can check that the caller handled it, while genuinely exceptional conditions stay as unchecked throws.

3. **Why is `@JvmInline value class UserId(val raw: String)` not reliably allocation-free?**
   A value class **boxes whenever it is used as another type**: generic (`List<UserId>`, `T`), an interface or `Any`, or through reflection. Nullable depends on the contents: `UserId?` stays a `String` because a `String` slot can hold null, while a nullable wrapper around a `Long` boxes. Statically-typed direct calls pass the underlying `String` and mangle the method name (`fetch-<hash>`). Collection boxing is not a separate rule — it is generic storage. So the value class buys **type safety first** and a cheaper representation where possible; review where the value *flows*, not how it is declared.

4. **🔍 Diagnose: a Kotlin API declared `fun render(title: String)` is producing NPEs at method entry in production.**
   Kotlin injects `Intrinsics.checkNotNullParameter` at public API boundaries, so the stack trace points at *your* function's first line even though your code never dereferenced anything. The value came from outside the Kotlin nullability system: usually a Java caller or reflection passing null directly. (A platform value that Kotlin code assigns to a `String` is normally checked at that assignment, so the trace points there.) Fix by normalising at the boundary — accept `String?` and validate, or `requireNotNull` with a message that identifies the source — and add a Java-caller test.

5. **🔍 Diagnose: after a screen is closed, network work continues and an error Snackbar is posted to a destroyed view. `job.cancel()` appears to do nothing.**
   Two separate causes give this picture. The error message points to `runCatching` (or a `catch (t: Throwable)`) inside suspend code: cancellation arrives as a `CancellationException` from a suspension point, and catching it lets the coroutine run its failure path until the next suspension. The fix is `catch (e: CancellationException) { throw e }` **before** `catch (e: Exception)`, or a shared `suspendRunCatching` helper, plus a lint rule. If the network transfer itself really continues, the call is not cancellable: it is a blocking call such as OkHttp's `execute()`, or it runs in a scope that nobody cancelled. Retrofit's `suspend` functions abort the request when cancelled.

6. **🔍 Diagnose: a feature works in debug and crashes with `ClassNotFoundException` only in the Play release build.**
   R8 renamed or removed a class that is only referenced by a name computed at runtime (`Class.forName("…${name}Handler")`, a reflective adapter, a `Fragment` instantiated by name). R8's reachability analysis cannot see string-based references. Confirm with `mapping.txt` and `usage.txt` in `build/outputs/mapping/release/`. Fix in preference order: remove the reflection (code generation instead), then a narrow `-keep`, then `@Keep` — never a blanket keep, which silently disables shrinking for a whole subgraph.

7. **🔍 Diagnose: a class-delegation wrapper's override is being ignored — the delegate's internal calls skip it.**
   `class Wrapper(d: Repo) : Repo by d` generates one forwarding method per interface member that calls `d.member()`. When `d`'s *own* implementation of `refresh()` internally calls `this.load()`, `this` is the delegate, not the wrapper, so your `override fun load()` is never reached. This is the same self-call problem inheritance-based decorators have. Fix by making the delegate call out through an injected collaborator, by overriding every entry point that can reach the behaviour, or by wrapping at a boundary where no self-calls exist.

8. **Why do extension functions not participate in polymorphism, and why is that a deliberate choice rather than a limitation?**
   An extension compiles to a **static method** whose first parameter is the receiver; the call is bound from the **compile-time** type and the imports in scope. If extensions dispatched virtually, adding an import could change which implementation ran, and any library could inject behaviour into your class's vtable. The rules that follow — members always win over extensions, and a `Base`-typed variable holding a `Derived` calls the `Base` extension — are the price of that predictability.

9. **A library changed a public `const val` and old apps still observe the old value. Explain.**
   `const val` is a compile-time constant: the *value* is copied into every call site's bytecode. Recompiling the library does not rewrite already-compiled consumers, so they keep the stale literal until they are rebuilt. Anything that can ever change must be a regular `val` with a getter (or a resource / remote config). This is a binary-compatibility hazard, not a caching bug.

10. **Why can an idiomatic public `data class` be a poor library API?**
    The compiler generates `equals`, `hashCode`, `toString`, `copy`, `copy$default`, and one `componentN` per property — all of which become part of your ABI permanently. Adding a property changes `copy()`'s signature and the component count; reordering properties silently changes positional destructuring at every call site; and `copy()` goes round the checks in a factory function even when the constructor is private (checks in `init` do still run). Data classes are excellent for internal DTOs and UI state; a published, evolvable API wants an interface plus a builder or an explicitly-designed class.

11. **When is a `when` over a sealed hierarchy *not* exhaustiveness-checked, and what breaks?**
    Exhaustiveness is only enforced when the compiler knows the full set of subtypes and the `when` is over that type. Since Kotlin 1.7 a non-exhaustive `when` **statement** over a sealed type, enum, or `Boolean` is a compile *error*, not a warning — but writing `else ->` opts out entirely, and a `when` over `Any`, over a non-sealed supertype, or with a subject the compiler smart-casts differently gets no check at all. The failure mode is adding a new state and having it silently fall into `else` in five screens. Do not write `else` in a `when` over your own sealed state.

12. **Why does Kotlin emit `Set<? extends T>` for a parameter but not for a return type, and when does that bite?**
    Kotlin translates declaration-site variance into JVM wildcards only where it improves Java call-site flexibility: covariant type arguments in **parameter** positions become `? extends T`; return types are emitted invariantly so Java callers get a usable type. It bites with code generators that match signatures literally — Dagger/Hilt multibindings are the classic case, where `Set<Interceptor>` on the Kotlin side arrives as `Set<? extends Interceptor>` and fails to match the binding. `@JvmSuppressWildcards` restores the exact type.

13. **`@SerializedName` is on a property and the JSON key is being ignored. Is `@field:` the fix?**
    Usually not — and reaching for `@field:` reflexively is the actual misconception. With no use-site target the compiler chooses by the annotation's own `@Target`, in the order `param → property → field`, and may apply it to more than one. `@SerializedName` targets `FIELD`, and an ordinary backed property already places it there. So look elsewhere first: a custom getter with no backing field, R8 renaming the field with no keep rule, or a reflective adapter reading the constructor parameter. `@field:` is for clarity or when a specific processor demands a specific element.

14. **Why does `lazy` default to `SYNCHRONIZED`, and when is changing it justified?**
    The default guarantees the initialiser runs at most once even under concurrent first access — the `Lazy` instance is normally its own lock. `PUBLICATION` allows several initialisers to run concurrently but publishes exactly one winner, which is only correct when the initialiser is side-effect-free and cheap to duplicate. `NONE` has no synchronisation at all and is only safe under proven single-thread confinement. Also remember that a **failed** initialiser is retried on the next access — a `lazy` block that throws does not cache the failure.

15. **When does `inline` make things worse?**
    `inline` copies the function body — and the bodies of its lambda arguments — into every call site. For a small higher-order utility that is a win: no `Function` object, no indirect call to `invoke`, and non-local returns become possible. For a large body, or a widely-called public function, it multiplies code size, inflates the dex, hurts instruction-cache locality, and can slow cold start. It also freezes the body into consumers' bytecode, so changing an inline function is a binary-compatibility event. Use it for lambda-taking utilities and `reified` APIs; measure anything else.

---

## ✅ Best practices checklist

- [ ] 🔴 Treat every Java platform type (`T!`) as untrusted at the boundary — convert it to an explicit `T` or `T?` in the first function that receives it, never deep in the call chain.
- [ ] 🔴 Rethrow `CancellationException` **before** any broad catch in suspend code; never use bare `runCatching` inside a coroutine.
- [ ] 🔴 Catch `Exception`, not `Throwable`, unless you are at a documented last-chance boundary that reports and then terminates.
- [ ] 🔴 No `!!` in domain or UI logic unless the invariant is proven on the preceding lines and a crash is the intended, documented failure mode — prefer `?:`, `requireNotNull(x) { "why" }`, or restructuring so the type is non-null.
- [ ] 🔴 Never hold an `Activity`, `Fragment`, `View`, `Context`, or view binding in an `object`, a `companion object`, or any process-lifetime singleton.
- [ ] 🔴 Never write `else ->` in a `when` over your own sealed state — it converts "you forgot a case" from a compile error into a silent production bug.
- [ ] 🔴 Don't call a `@JvmInline value class` allocation-free when it is generic, interface- or `Any`-typed, reflected, stored in a collection, or nullable over a primitive — those all box.
- [ ] 🔴 Public `const val` only for values that can never change; anything else must be a `val` with a getter, because `const` is inlined into already-compiled consumers.
- [ ] 🔴 Never use a blanket `@Keep` or `-keep class ** { *; }` — keep the narrowest possible members and verify with `usage.txt`/`seeds.txt`.
- [ ] 🔴 Don't ship `kotlin-reflect` on Android without a measured, written justification; check `releaseRuntimeClasspath` for transitive arrivals.
- [ ] 🔴 Measure size, startup, and behaviour on **release** builds with R8 enabled — debug-build numbers and debug-build correctness both lie.
- [ ] 🟠 Know the default annotation placement (`param → property → field`, chosen from the annotation's own `@Target`) and add `@field:`/`@get:`/`@param:`/`@set:` when a processor needs a *specific* element or for explicit clarity at a public boundary — not as a blanket rule.
- [ ] 🟠 Prefer KSP over KAPT wherever the processor supports it, and diff the generated sources after migrating — the element a processor reads can change.
- [ ] 🟠 Reserve `inline` for small lambda-taking utilities and `reified` APIs; measure dex size and cold start before inlining anything public or large.
- [ ] 🟠 Use `data class` freely for internal models and UI state; design public library types deliberately, because `copy()` and `componentN` become permanent ABI.
- [ ] 🟠 Model expected domain failures (404, offline, invalid input) as a sealed outcome, not as exceptions and not as an untyped `Result<T>` the caller must re-inspect.
- [ ] 🟠 Choose between `lateinit`, `by lazy`, and a nullable `var` deliberately: `lateinit` for framework-injected non-null state, `lazy` for expensive derived values, nullable when absence is genuinely part of the model.
- [ ] 🟠 Add `@JvmOverloads`, `@JvmStatic`, `@JvmField`, and `@Throws` only where a real Java caller needs that shape — each one is extra dex and a permanent ABI commitment. (A `View` used from XML needs a `(Context, AttributeSet)` constructor, which `@JvmOverloads` can generate.)
- [ ] 🟠 Enable `explicitApi()` on library and shared `:core`/`:data` modules — and pair it with `checkKotlinAbi` in CI, since explicit API mode shows what is public but not when it changed.
- [ ] 🟠 Prefer compile-time code generation (kotlinx.serialization, Moshi codegen, Room, Hilt) over anything reflective, on every Android surface.
- [ ] 🟠 Keep contexts and receivers scarce: one or two context parameters is a design, six is global state with extra steps.
- [ ] 🟠 Create listeners once per ViewHolder, not on every `onBindViewHolder` — a capturing lambda allocates each time its line runs, and a captured `position` goes stale.
- [ ] 🟠 When a delegation, annotation-target, or interop question comes up, decompile first (*Tools ▸ Kotlin ▸ Show Kotlin Bytecode ▸ Decompile*) — 15 seconds of bytecode beats 30 minutes of arguing.

---

## Where you are now

After Part 1 you can read and write the Kotlin used in ordinary app code: model data with classes and sealed types, handle missing values without `!!`, pass behaviour as lambdas and deal with failures. That is enough for [chapter 02](02-kotlin-stdlib-and-apis.md), and you should go there now if this was your first reading.

After Part 2 you can design code that others reuse. After Parts 3 and 4 you can say what a Kotlin feature costs, read decompiled code to settle an argument, keep a library compatible, and explain a crash that happens only in the release build.

These six facts prevent the most trouble in real projects:

| Fact | What it saves you from |
|---|---|
| Extensions are chosen from the declared type | An "override" that never runs |
| A value class is wrapped when used as another type | Claiming "no allocation" without checking |
| `runCatching` also catches coroutine cancellation | Error messages after the user has left the screen |
| A `const val` is copied into the code that uses it | An old value surviving a library upgrade |
| KSP reads Kotlin; KAPT reads Java stand-ins | Lost nullability when moving a processor |
| R8 cannot see names built at run time | Crashes only in the Play Store build |

Next is the standard library: the collections, text, numbers, dates and files you use every day, and what they cost when a list gets long or a phone falls asleep.

---

**Previous:** [00 · Introduction ←](00-introduction.md) · **Index:** [README](README.md) · **Next:** [02 · Kotlin Standard Library & Everyday APIs →](02-kotlin-stdlib-and-apis.md)
