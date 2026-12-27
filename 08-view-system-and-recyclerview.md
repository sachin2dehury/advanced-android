# 08 · The Classic View System & RecyclerView

> Before Compose, every Android screen was a tree of objects that you changed by hand. Most apps in the shops still are, so most Android jobs still need it. It is also the best way to see why Compose works as it does.

You need the Activity from chapter 06, and the lifecycle and Fragments from chapters 06 and 07. Compose (04 and 05) helps with the comparisons and is needed only for the interop section. You do not need to have used XML layouts before. On the [README's route](README.md) this chapter is optional: read it after 05 if your app has XML layouts, and otherwise when you first meet one.

1. **Start here:** [a width of zero, and a star that will not go away](#-beginner-mental-model--60-second-intuition). The two bugs explain most of the chapter.
2. **One screen:** [Rendering pipeline](#the-view--viewgroup-rendering-pipeline) · [Layout containers](#layout-containers) · [View Binding](#view-binding) · [Custom views](#custom-views) · [Touch dispatch](#touch-dispatch) · [Hardware acceleration](#hardware-acceleration--rendernodes)
3. **Lists:** [RecyclerView architecture](#recyclerview-architecture) · [The four-level cache](#the-four-level-view-cache) · [DiffUtil](#diffutil--listadapter) · [Performance](#recyclerview-performance) · [LayoutManagers](#layoutmanagers--helpers)
4. **Around them:** [Other essentials](#other-view-world-essentials) (paging, collapsing headers, web pages, system bars) · [Compose interop](#compose--view-interop)
5. **Libraries you may inherit:** [Data Binding](#data-binding-) · [Epoxy](#airbnb-epoxy-) · [Lottie](#lottie-)
6. **Test yourself:** [Exercises](#exercises)

For looking things up later: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1, then the pipeline, layout containers, View Binding and the first three sections on lists, reading subsections 1 to 3 of each, and then the exercises. That is enough to work in an existing View app. Read custom views, touch and hardware acceleration when you have to draw something yourself, and part 5 only if your app uses those libraries.

Checked in December 2026 against RecyclerView 1.4.0, ConstraintLayout 2.2.2, Webkit 1.18.0, Epoxy 5.2.1 and Lottie 6.7.1.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The first bug: a width of zero

A **View** is an object that occupies a rectangle on the screen: a text, a button, an image. You usually describe a screen in an XML file, `res/layout/activity_welcome.xml`:

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

    <Button
        android:id="@+id/start"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Start" />
</LinearLayout>
```

`match_parent` means "as large as my parent allows"; `wrap_content` means "as large as I need". The Activity loads the file and then works with the objects:

```kotlin
class WelcomeActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_welcome)

        val title = findViewById<TextView>(R.id.title)
        title.text = "Welcome back"
        Log.d("Size", "width = ${title.width}")
    }
}
```

The screen shows "Welcome back". The log says `width = 0`. How can a text that you can see have no width?

### Step 1: the tree

`setContentView` read the XML and created one object for each tag. This is called **inflating** the layout. The result is a tree:

```mermaid
flowchart TD
    L["LinearLayout (a ViewGroup)"] --> T["TextView: title"]
    L --> B["Button: start"]
```

A View that contains others is a **ViewGroup**. At this moment the objects exist and have their text, but nobody has decided where anything goes. That happens later, in three steps, just before a frame is drawn.

### Step 2: measure, "how big would you like to be?"

Say the window is 1080 × 2400 pixels and 16 dp is 48 pixels on this phone. Android starts at the top of the tree and asks each View for a size, telling it the limit:

1. The window tells the `LinearLayout`: *you are exactly 1080 × 2400.*
2. The `LinearLayout` takes off its padding, 48 on each side, and tells the title: *at most 984 wide, at most 2304 high.* The title said `wrap_content`, so it is free to choose, up to that.
3. The title measures its letters and answers: *420 × 64.*
4. The `Button` said `match_parent` for its width, so it is told: *exactly 984 wide, and at most 2240 high* (64 is used up). It answers *984 × 144*.

Limits travel down and sizes travel up. "Exactly", "at most" and a third form, "no limit", are the three kinds of **`MeasureSpec`**.

### Step 3: layout, "then you go here"

Now every size is known, and the parent places its children. The title gets the rectangle from (48, 48) to (468, 112). The button goes below it, from (48, 112) to (1032, 256).

**Only now** does `title.width` become 420. In `onCreate` this had not happened yet, so it was still 0. If you need a real size, ask to be told when it exists:

```kotlin
title.doOnLayout { view -> Log.d("Size", "width = ${view.width}") }   // width = 420
```

### Step 4: draw, "write down how you look"

Each View now describes its looks as drawing commands: this text, here, in black. The list of commands goes to a separate thread, which has the graphics chip turn it into pixels.

Measure, layout and draw together are a **traversal**. On a 60 Hz screen a new frame is due every 16.7 milliseconds, and on a 120 Hz screen every 8.3. A frame that takes longer is late, and the user sees a stutter, called **jank**.

### Step 5: changing something

Views are not rebuilt like composables. You keep the object and change it, and the View tells Android what has become out of date:

| You change | It asks for | What runs again |
|---|---|---|
| the text, so its size may change | `requestLayout()` | measure, layout and draw |
| only the colour | `invalidate()` | draw only |

If you change ten things in a row, Android does not run ten traversals. It makes a note, and does the work once, for the next frame.

### The second bug: a star that will not go away

A contact list has 1,000 people. Creating 1,000 rows would take seconds, and only about ten fit on the screen. **`RecyclerView`** creates enough rows to fill the screen plus a few more. When a row scrolls off the top, it is used again at the bottom for another person.

You write an **adapter** with two important methods: one creates a row, the other fills a row with a person.

```kotlin
class PeopleAdapter(private val people: List<Person>) : RecyclerView.Adapter<PeopleAdapter.Row>() {

    // A ViewHolder keeps the row's views, so they are looked up only once.
    class Row(view: View) : RecyclerView.ViewHolder(view) {
        val name: TextView = view.findViewById(R.id.name)
        val star: View = view.findViewById(R.id.star)
    }

    override fun getItemCount() = people.size

    // Called about a dozen times, whatever the length of the list.
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): Row =
        Row(LayoutInflater.from(parent.context).inflate(R.layout.row_person, parent, false))

    // Called every time a row is about to show another person.
    override fun onBindViewHolder(holder: Row, position: Int) {
        val person = people[position]
        holder.name.text = person.name
        if (person.favourite) holder.star.visibility = View.VISIBLE       // ← the bug
    }
}
```

Only Asha is a favourite. Scroll down, and strangers have stars.

Asha's row went off the top and came back at the bottom for Ravi. Its name was changed to "Ravi". Nobody turned the star off, so it is still there from Asha. Every row carries the marks of its previous owner. So **set everything, every time**:

```kotlin
holder.star.visibility = if (person.favourite) View.VISIBLE else View.GONE
```

This one rule prevents most list bugs you will ever meet.

To see it run, put a `RecyclerView` with the id `people` in the layout and connect the pieces in `onCreate`. The id also lets Android restore the scroll position after a rotation.

```kotlin
val list = findViewById<RecyclerView>(R.id.people)
list.layoutManager = LinearLayoutManager(this)      // rows in one column
list.adapter = PeopleAdapter(people)
```

### The whole model

| You saw | Its name | What to read for more |
|---|---|---|
| Sizes going down and up | measure, `MeasureSpec` | [Rendering pipeline](#the-view--viewgroup-rendering-pipeline) |
| Rectangles assigned | layout | [Rendering pipeline](#the-view--viewgroup-rendering-pipeline) |
| Commands recorded, drawn elsewhere | display list, `RenderThread` | [Hardware acceleration](#hardware-acceleration--rendernodes) |
| "Something is out of date" | `invalidate()`, `requestLayout()` | [Rendering pipeline](#the-view--viewgroup-rendering-pipeline) |
| Rows used again | recycling | [RecyclerView](#recyclerview-architecture), [the cache](#the-four-level-view-cache) |

---

## The View & ViewGroup rendering pipeline

🟢 **Do this:** learn `performTraversals` once; almost every View-system performance question reduces to "how many times did measure run, and why?"

### 1 · In one line
When something on the screen changes, Android walks the tree of views up to three times before the next frame: measure (sizes), layout (positions), draw (appearance).

### 2 · The problem it solves
You animate a progress bar by changing its width sixty times a second. It works on your phone and stutters on a cheap one. A colleague changes one line, and it is smooth.

The difference is how much of the tree had to be walked. Your version asked for a new *layout* each time, so every view in the window might have to be measured again. Your colleague's asked only for a new *drawing* of one view.

To make that choice well you need to know what the system does with a change. The design solves three problems:

- A view can say "my size may have changed" without knowing who its parents are.
- Many requests before the next frame are **collected into one** walk of the tree.
- The walk always starts at the same root, a class called `ViewRootImpl`, so there is one place that knows when a frame is complete.

If nothing in your window changed, no walk happens at all. The screen can go on refreshing 120 times a second with the picture it already has.

### 3 · Example
The progress bar, drawn by hand in a small custom view. `onDraw` receives a `Canvas`, the object on which you draw. Compare what each setter asks for.

```kotlin
// A progress bar that is animated 60 times per second.
class FrameBudgetGauge(context: Context) : View(context) {

    private val barPaint = Paint(Paint.ANTI_ALIAS_FLAG)
    @Volatile
    private var fraction = 0f

    // ❌ Broken: setting layoutParams triggers requestLayout() -> a measure+layout pass from
    //    the root on every frame, when the bar could be drawn shorter in a view of fixed size.
    fun setFractionBroken(value: Float) {
        layoutParams = layoutParams.also { it.width = (parentWidth * value).toInt() }
    }

    // ✅ Fixed: the view keeps its size, only pixels are stale -> draw pass only.
    fun setFraction(value: Float) {
        fraction = value.coerceIn(0f, 1f)
        invalidate()
    }

    // ✅ Also fixed, from a worker thread (e.g. a decoder reporting progress).
    fun setFractionFromBackgroundThread(value: Float) {
        fraction = value.coerceIn(0f, 1f)
        postInvalidate()          // posts through the attached view root; safe off the UI thread
    }

    override fun onDraw(canvas: Canvas) {
        canvas.drawRect(0f, 0f, width * fraction, height.toFloat(), barPaint)
    }

    private val parentWidth get() = (parent as View).width
}
```

### 4 · Why it was designed this way
The forcing constraint is that **a child's size can depend on its parent's constraint, and a parent's size can depend on its children's desired sizes** — a two-way dependency. Android resolves it by splitting the problem in two:

- **Measure** is top-down constraint propagation plus bottom-up size reporting. Parents may call `measure()` on a child more than once to converge (weights, `wrap_content` parents, constraint chains).
- **Layout** is a single top-down assignment of final bounds once all sizes are known.

The cost of this choice is that one frame may measure a view many times. If a parent measures its child twice, and that child is a parent that also measures twice, the innermost view is measured four times. With five such levels it is 2 × 2 × 2 × 2 × 2 = 32 times, that is, O(2ⁿ) in nesting depth. Compose's single-pass intrinsic-measurement rule ("a layout may measure each child only once") is a direct rejection of this trade-off.

### 5 · 🏗️ How it works internally

**`MeasureSpec` bit packing** — from `android.view.View.MeasureSpec`:

```text
bit 31 30 | 29 ............................ 0
   mode   |            size (30 bits)
UNSPECIFIED = 0 << 30   (0b00)
EXACTLY     = 1 << 30   (0b01)
AT_MOST     = 2 << 30   (0b10)
```

In AOSP, `MODE_SHIFT = 30` and `MODE_MASK = 0x3 << MODE_SHIFT` (`0xC0000000`). `makeMeasureSpec(size, mode)` packs; `getMode(spec)` applies that mask, and `getSize(spec)` keeps the low 30 bits. One `Int` replaces an allocated object.

**Scheduling.** `requestLayout()` sets `PFLAG_FORCE_LAYOUT | PFLAG_INVALIDATED` on the view and walks `mParent.requestLayout()` up to `ViewRootImpl`, which calls `scheduleTraversals()`. `Choreographer` is the class that receives the screen's "ready for the next frame" signal, **vsync**. `scheduleTraversals()` posts a `CALLBACK_TRAVERSAL` to it, and puts a **sync barrier** in the main thread's queue, so that ordinary messages wait and cannot delay the frame. On the next vsync, `Choreographer.doFrame` runs its callback queues in fixed order: **input → animation → insets animation → traversal → commit**.

**The traversal.** `performTraversals()` calls `performMeasure()` → `performLayout()` → `performDraw()`, each wrapped in a `Trace` section named `measure`, `layout`, `draw` under `Choreographer#doFrame`. For a window with `wrap_content` dimensions, `measureHierarchy()` may run the whole measure pass **two or three times** with progressively relaxed specs before it settles.

**Weighted `LinearLayout` — the real double measurement.** In `measureVertical()`:

1. **Pass 1** iterates children. A child with `layout_height="0dp"` *and* `layout_weight > 0` is **skipped** when the parent's own spec is `EXACTLY` (`skippedMeasure = true`). Every other child — including weighted children with a non-zero base height, and *all* weighted children when the parent spec is `AT_MOST`/`UNSPECIFIED` — is measured now.
2. `delta = heightSize - mTotalLength` is the leftover space.
3. **Pass 2** redistributes the delta and re-measures weighted children. For targetSdk ≥ 28, `sRemeasureWeightedChildren` is enabled, so weighted children measured in pass one are measured again even when the delta is zero.

At the chapter's targetSdk floor (36), a `0dp` + weight child under an `EXACTLY` parent is normally measured once because pass one skipped it. Weighted children under `AT_MOST`/`UNSPECIFIED`, or with a non-zero base size under `EXACTLY`, are measured twice. Nesting such containers can multiply calls down the leaf path.

**`RelativeLayout` calls `measure()` twice for every non-`GONE` child.** `onMeasure()` walks `mSortedHorizontalChildren` calling `measureChildHorizontal()`, then walks `mSortedVerticalChildren` calling `measureChild()` — because a child's vertical position can depend on a sibling whose height is not yet known. `View.measure()` can satisfy the second call from its measurement cache, so this guarantees two calls, not necessarily two `onMeasure()` executions.

**The three invalidation verbs.**

| Call | Dirty flag set | Bubbles to | Passes that run | Thread |
|---|---|---|---|---|
| `requestLayout()` | `PFLAG_FORCE_LAYOUT` | root (`ViewRootImpl`) | measure + layout, then draw for views whose bounds changed. If yours may keep its bounds, call `invalidate()` as well | UI only |
| `invalidate()` | `PFLAG_DIRTY` + dirty rect | nearest ancestor that can absorb it | draw only | UI only |
| `postInvalidate()` | — (posts invalidation work) | through the attached view root | draw only, later event-loop cycle | any thread while attached |

`requestLayout()` is not recursively re-entrant. A request made during the first layout pass can cause a second measure/layout pass in the same traversal; requests made during that second pass are posted to a later traversal.

In words, the three modes are: `EXACTLY 1080px`, "be this size"; `AT_MOST 1080px`, "choose, up to this"; `UNSPECIFIED`, "how big would you be if nothing stopped you?" Measuring twice happens when a parent must first ask what everyone would like, to find out how much space is left, and then tell some of them their real size.

#### Step-by-Step Dry Run: `performTraversals()` for a Row Inside a Vertical `LinearLayout`

Suppose a screen root (`1080 × 2400 px`) contains a vertical `LinearLayout` (`match_parent` width, `wrap_content` height) with a `TextView` child whose text just changed via `titleView.text = "Breaking News"`:

| Step | Component & Method | Input State / `MeasureSpec` | Action & State Transition | Output / Verdict |
|---|---|---|---|---|
| **1. Dirty propagation** | `TextView.setText()` → `requestLayout()` | `mPrivateFlags` clean | Sets `PFLAG_FORCE_LAYOUT \| PFLAG_INVALIDATED` on `TextView`, `LinearLayout`, and up to `ViewRootImpl`. Schedules `CALLBACK_TRAVERSAL` on `Choreographer`. | Coalesced: 5 more `requestLayout()` calls before vsync produce 0 extra traversals. |
| **2. Measure downward** | `LinearLayout.onMeasure()` → `measureChildWithMargins()` | Parent width: `EXACTLY 1080px`; Parent height: `AT_MOST 2400px` | Combines parent `MeasureSpec` with child's `LayoutParams` (`WRAP_CONTENT`) and its own padding (16px on each side, so 32px in each direction), producing child width `AT_MOST 1048px`, height `AT_MOST 2368px`. | Calls `TextView.measure(wSpec, hSpec)`. |
| **3. Measure upward** | `TextView.onMeasure()` | `wSpec = AT_MOST 1048`, `hSpec = AT_MOST 2368` | Shapes `"Breaking News"` via `BoringLayout`/`StaticLayout` (`420 × 64 px`) and calls `setMeasuredDimension(420, 64)`. `LinearLayout` finishes and calls `setMeasuredDimension(1080, 96)`. | `measuredWidth`/`measuredHeight` are now populated; `width`/`height` are still the old frame's values. |
| **4. Layout** | `LinearLayout.onLayout()` → `TextView.layout(16, 16, 436, 80)` | `measuredWidth = 420`, `measuredHeight = 64` | Assigns final coordinates `mLeft=16, mTop=16, mRight=436, mBottom=80`. | `TextView.width` (`mRight - mLeft = 420`) and `height` (`64`) are now live. |
| **5. Draw (record)** | `ViewRootImpl.performDraw()` → `TextView.draw(RecordingCanvas)` | `PFLAG_DIRTY` set on `TextView` | Records glyph draw commands into `TextView`'s `RenderNode` display list and clears `PFLAG_DIRTY`. Unchanged siblings keep their existing `RenderNode`s. | `RenderThread` syncs the updated `RenderNode` tree and submits the frame to the GPU. |

### 6 · ⚠️ Caveats & gotchas
- `measuredWidth` is **not** `width`. Before the layout pass completes, `width` is `0`; reading it in `onMeasure` or in a constructor gives garbage. Use `doOnLayout { }` (core-ktx) or `OnGlobalLayoutListener` if you need real bounds.
- `requestLayout()` from inside `onMeasure`/`onLayout` is not recursive. During the first layout pass it may trigger a second pass in the same traversal; a request during that second pass is deferred, so an unconditional request can still create a traversal loop.
- `View.post { }` and `postDelayed` while unattached queue work on the view's run queue and transfer it to the UI handler on attach. If the view never attaches again, the work never runs; for delayed work, the delay is scheduled when that queue is transferred.
- `UNSPECIFIED` does **not** mean "as big as you want" to every widget: `TextView` treats it as "measure the full text", `ScrollView` passes it to children, and `RecyclerView` lays out **every item**.
- Setting `visibility = GONE` triggers `requestLayout()`; `INVISIBLE` triggers only `invalidate()`. Toggling `GONE` in a scroll listener is a per-frame layout.

### 7 · 🧠 Misconceptions
- **"`EXACTLY` is `0b10`."** No — `EXACTLY` is `1 << 30` (`0b01`) and `AT_MOST` is `2 << 30` (`0b10`). Getting these backwards silently inverts custom `onMeasure` logic.
- **"Measure runs once per view per frame."** Parents legitimately call `measure()` repeatedly. `RelativeLayout` issues two calls per non-`GONE` child (the second can hit `View.measure()`'s cache), and a `wrap_content` window can add another whole pass.
- **"`invalidate()` is cheaper than `requestLayout()` because it draws less."** It is cheaper because it *skips two passes entirely* — the drawing work is identical.
- **"`postInvalidate()` makes a view thread-safe."** It only marshals the invalidation. Any field the draw pass reads must still be published safely; a plain `var` written from a worker thread is a data race regardless.
- **"ConstraintLayout is always faster."** It removes nesting, which is usually the dominant cost — but its solver runs multiple child measurements for `wrap_content` dimensions inside constraint chains and ratios. For a two-child row, `LinearLayout` is cheaper.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Coalescing means 1,000 `setText()` calls in one frame cost one traversal. | All of it is on the main thread; an 8 ms measure pass at 120 Hz is a dropped frame. |
| `MeasureSpec` as a packed `Int` = zero allocation per child per pass. | Two-way size dependency permits O(2ⁿ) measurement; nothing in the API prevents it. |
| Retained tree means unchanged subtrees cost ~nothing to re-draw (display lists are reused). | Retained mutable state means the tree and your model can silently diverge. |
| `Choreographer`'s fixed callback order makes input→animation→layout ordering deterministic. | The frame barrier means a slow traversal delays *all* main-thread messages, not just UI. |
| Inflation is data-driven from XML resources, so configuration variants are free. | XML inflation is reflection + `XmlPullParser` at runtime: ~1–3 ms for a non-trivial layout. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Pixels changed, bounds did not | `invalidate()` | `requestLayout()` |
| Animating position/scale/alpha | `translationX/Y`, `scaleX/Y`, `alpha` (RenderNode properties, no re-record) | animating `layoutParams` or `padding` |
| Deep nesting with weights | flatten to `ConstraintLayout` | adding another `LinearLayout` wrapper |
| Two children in a row, fixed sizes | `LinearLayout` | `ConstraintLayout` (solver overhead dominates) |
| Need real bounds after inflation | `view.doOnLayout { }` | reading `view.width` immediately |
| New screen, no legacy constraint | Compose (single-pass measurement by construction) | a new custom `ViewGroup` |

### 10 · 🔍 How to observe it
- **Perfetto / `systrace`:** record with the `view` and `gfx` categories. Look for `Choreographer#doFrame` and the nested `traversal` → `measure` / `layout` / `draw` slices. Slice *count* under one `doFrame` tells you how many measure passes ran.
- **`adb shell dumpsys gfxinfo <package> framestats`** emits raw frame-timeline timestamps such as `IntendedVsync`, `DrawStart`, `SyncQueued`, `IssueDrawCommandsStart`, and `FrameCompleted`; derive phase durations from timestamp differences.
- **Developer Options → Profile HWUI rendering → On screen as bars**: the bar's segments map to input/animation/measure+layout/draw/GPU.
- **Android Studio Layout Inspector** shows the live hierarchy and each view's measured vs laid-out bounds — use it to find depth, not timing.
- Wrap a suspect subtree in `Trace.beginSection("MyRow.measure")` / `endSection()` inside `onMeasure` to get named slices.

### 11 · 📚 References
- <https://developer.android.com/guide/topics/ui/how-android-draws>
- <https://developer.android.com/reference/android/view/View.MeasureSpec>
- <https://developer.android.com/reference/android/view/Choreographer>
- <https://developer.android.com/topic/performance/rendering>
- <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/view/ViewRootImpl.java>

---

## Layout containers

### 1 · In one line
Containers are the views that arrange other views. This section is about choosing one, and about not creating views you do not need.

### 2 · The problem it solves
A shopping app's product row looks simple, but the list stutters. Inside there are six containers nested in one another, because each developer who added something wrapped it in another box. There is also a "Sold out" panel that hardly any row ever shows, created for every one of them.

The common containers are:

| Container | Arranges its children |
|---|---|
| `LinearLayout` | in one row or one column; `layout_weight` shares out leftover space |
| `FrameLayout` | on top of one another |
| `RelativeLayout` | relative to each other (older; measures every child twice) |
| `ConstraintLayout` | by rules such as "start of A at end of B", in one flat container |

Three tools remove waste:

1. **`<include>`** uses one layout file inside another, so that the same toolbar is not copied into 30 files.
2. **`<merge>`** drops the outermost container of an included file when it would only sit inside an identical one.
3. **`ViewStub`** is an empty placeholder that creates its content only when you ask for it, such as an error panel.

Depth itself matters because some containers measure their children twice, and nesting multiplies that. `ConstraintLayout` avoids it by keeping everything at one level.

### 3 · Example
One row, before and after. (The two XML snippets leave out the `xmlns` lines that every real file has on its root.) The Kotlin code then shows the "Sold out" idea with an error panel: created the first time it is needed, and hidden afterwards.

Flattening a real list item and deferring its error state:

```xml
<!-- ❌ Before: RelativeLayout (2 measure() calls per non-GONE child) wrapping a LinearLayout,
     plus an always-inflated error TextView that 95% of sessions never show. -->
<RelativeLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <LinearLayout
        android:id="@+id/row"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        <ImageView android:id="@+id/icon"  android:layout_width="40dp" android:layout_height="40dp" />
        <TextView  android:id="@+id/title" android:layout_width="0dp"  android:layout_height="wrap_content" android:layout_weight="1" />
    </LinearLayout>

    <TextView
        android:id="@+id/error"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@id/row"
        android:visibility="gone" />
</RelativeLayout>
```

```xml
<!-- ✅ After: one flat ConstraintLayout, error state behind a ViewStub. -->
<androidx.constraintlayout.widget.ConstraintLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content">

    <ImageView
        android:id="@+id/icon"
        android:layout_width="40dp"
        android:layout_height="40dp"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/title"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintStart_toEndOf="@id/icon"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <!-- An invisible line below whichever is taller, the icon or the title. -->
    <androidx.constraintlayout.widget.Barrier
        android:id="@+id/row_bottom"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:barrierDirection="bottom"
        app:constraint_referenced_ids="icon,title" />

    <ViewStub
        android:id="@+id/error_stub"
        android:inflatedId="@+id/error_container"
        android:layout="@layout/item_error_state"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        app:layout_constraintTop_toBottomOf="@id/row_bottom"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

```kotlin
// Inflate at most once, and keep a reference to the *inflated* binding, not the stub.
private var errorBinding: ItemErrorStateBinding? = null

fun showError(message: String) {
    if (errorBinding == null) {
        // setOnInflateListener fires exactly once, during inflate().
        binding.errorStub.setOnInflateListener { _, inflated ->
            errorBinding = ItemErrorStateBinding.bind(inflated)
        }
        binding.errorStub.inflate()      // throws IllegalStateException if called twice
    }
    errorBinding?.root?.isVisible = true
    errorBinding?.message?.text = message
}

fun hideError() {
    // The stub is gone from the tree after inflate(); hide the inflated container instead.
    errorBinding?.root?.isVisible = false
}
```

**Depth before:** `RelativeLayout` → `LinearLayout` → 2 leaves, plus a sibling `TextView`. `RelativeLayout` issues two `measure()` calls per child; the weighted `LinearLayout` can issue two more to its weighted child → up to 4 calls on `title` (with measurement-cache hits potentially avoiding some `onMeasure()` executions).
**Depth after:** `ConstraintLayout` → icon, title, a `Barrier` that draws nothing, and a 0×0 stub. Child remeasurement still depends on constraints and `wrap_content`, but the nested RelativeLayout × weighted-LinearLayout multiplication is gone.

### 4 · Why it was designed this way
`ViewStub` is a zero-size, invisible `View` that draws nothing and measures to `0×0`. It exists as a *placeholder in the parent's child list* so that when it inflates, the real content lands at exactly the right index with the right layout params without manual index/parameter bookkeeping.

`ConstraintLayout` replaces much recursive parent/child negotiation with a container-level linear constraint solve. A flatter hierarchy avoids multiplicative nested measure policies, but neither the solver nor child measurement is free; `wrap_content`, chains, ratios, and virtual layouts can require additional measurements and solver passes.

### 5 · 🏗️ How it works internally

**`<include>`** is handled by `LayoutInflater.parseInclude()`. It inflates the target layout and then, if the `<include>` tag carries **both** `layout_width` and `layout_height`, generates layout params from the *include tag's* attributes and applies them to the inflated root. An `android:id` on the `<include>` tag **overrides** the included root's own id. With only one of the two, *every* `layout_…` attribute on the `<include>` tag is ignored, margins included, and the included root keeps its own. It is a silent source of "my included view is the wrong size".

**`<merge>`** makes `LayoutInflater` skip creating a root view entirely and add the children directly to the supplied parent. It therefore requires `inflate(resource, parent, attachToRoot = true)`; inflating a `<merge>` layout with a null parent throws `InflateException`.

**`ViewStub`** overrides `onMeasure` to `setMeasuredDimension(0, 0)` and `draw()` to do nothing. `inflate()` records the parent/index, removes the stub, inflates `android:layout` with the stub's layout params, inserts the result at that index, and retains only a weak reference to the inflated view. A stub can be inflated **once**; calling `inflate()` again through a retained, now-parentless stub throws `IllegalStateException`. `setVisibility(VISIBLE)` on a not-yet-inflated stub also triggers inflation.

**`ConstraintLayout`'s measure loop** lives in the `BasicMeasure` helper. When a child's measured dimensions affect constraints, the container may measure it again and re-run solver work. `Guideline`, `Barrier`, and `Group` do not draw content; helpers still add solver/bookkeeping work. `Flow` is a `VirtualLayout` that performs measurement and arrangement calculations, so calling every helper "free" or "never measured" is incorrect.

### 6 · ⚠️ Caveats & gotchas
- After `inflate()`, `findViewById(R.id.error_stub)` returns **null** — the stub removed itself. Use `android:inflatedId` and look that up, or keep the reference the inflate listener hands you.
- `ViewStub` is not a toggle. There is no "un-inflate". Hiding means setting the inflated view's visibility.
- A `ViewStub` inside a `RecyclerView` item is usually a mistake: the stub inflates on the *first* item that needs it and the holder is then recycled for items that don't. Use a separate view type or keep the view inflated and toggle visibility.
- `<merge>` layouts cannot be previewed correctly without `tools:parentTag`. A generated merge binding exposes `inflate(inflater, parent)` (which attaches) and `bind(view)`, not the normal three-argument inflate overload.
- An `<include>` with only `layout_width` (or only `layout_height`) silently drops **both** overrides.
- `ConstraintLayout` `match_parent` on a child is not an error but is usually a bug — use `0dp` (`match_constraint`) with start/end constraints.
- Circular constraints and `wrap_content` chains can make the solver iterate; a very large `ConstraintLayout` (50+ children, many barriers) can be slower than a shallow nested layout.

### 7 · 🧠 Misconceptions
- **"`ViewStub` saves memory."** It saves *inflation time and object allocation* on the path where the content is not needed. Once inflated it costs exactly the same as a normal view.
- **"`<merge>` improves performance on its own."** It removes one `ViewGroup` level. That matters when the removed level was a measuring container; it is noise when it was not.
- **"Flat is always faster."** A 60-child flat `ConstraintLayout` with barriers and ratios can be slower than a 3-deep nested layout. Depth is a proxy for cost, not the cost itself.
- **"`GONE` views are free."** They are skipped in measure and layout, but they were still inflated, still allocated, still hold references, and are still found by `findViewById`. (TalkBack does skip them.)
- **"`<include>` copies the layout at build time."** It is resolved at inflation time by `LayoutInflater`, at runtime, with full resource-qualifier resolution.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| `ViewStub`: only the tiny stub is allocated; the deferred subtree has no inflation/allocation cost on the common path. | `ViewStub`: one-shot, id disappears after inflation, awkward inside recycled items. |
| `<merge>`: removes a whole measure/layout level with no code change. | `<merge>`: no design-time preview without `tools:parentTag`; constrained View Binding API. |
| `<include>`: single source of truth for shared UI, with full qualifier support. | `<include>`: layout-param override rules are subtle and fail silently. |
| `ConstraintLayout`: flat hierarchy avoids multiplicative nested container policies. | `ConstraintLayout`: adds a library/solver, and large or helper-heavy containers can be slower. |
| All four are pure resource/XML changes — no architectural commitment. | All four are XML-only; none help a Compose screen, so effort here is not portable. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Error/empty/upsell state shown in <20% of sessions | `ViewStub` | `visibility="gone"` on the real view |
| Included layout root duplicates the parent container type | `<merge>` | a nested `LinearLayout`/`FrameLayout` |
| Same toolbar/footer in many screens | `<include>` | copy-paste, or a custom `ViewGroup` |
| Nested weighted `LinearLayout`s, 3+ deep | `ConstraintLayout` | more nesting |
| One row: icon + text, fixed proportions | `LinearLayout` | `ConstraintLayout` |
| Alignment across a variable-width column | `Barrier` | a fixed-width spacer view |
| Show/hide a set of related views together | `Group` (`referencedIds`) | toggling each view's visibility |
| Building a brand-new screen | Compose `Row`/`Column`/`Box` | any of the above |

### 10 · 🔍 How to observe it
- **Layout Inspector** → select the root: the component tree depth and node count are shown directly. Anything deeper than ~10 levels in a list item deserves review.
- **Perfetto**: count `inflate` and `measure` slices per `Choreographer#doFrame`. Fewer `measure` slices after flattening is the proof the change worked.
- **Android Studio Layout Editor → Layout Validation** renders the layout across screen sizes; combined with lint's `TooDeepLayout` / `MergeRootFrame` / `UselessParent` checks it catches most structural waste statically.
- Log the difference: `Trace.beginSection("inflateItem")` around `LayoutInflater.inflate` for your list item and compare the slice duration before/after.
- `adb shell dumpsys activity <activity>` reports the view hierarchy for a running activity.

### 11 · 📚 References
- <https://developer.android.com/develop/ui/views/layout/improving-layouts/loading-ondemand>
- <https://developer.android.com/develop/ui/views/layout/improving-layouts/reusing-layouts>
- <https://developer.android.com/reference/android/view/ViewStub>
- <https://developer.android.com/develop/ui/views/layout/constraint-layout>
- <https://developer.android.com/develop/ui/views/layout/declaring-layout>

---

## View Binding

### 1 · In one line
View Binding generates a class for each layout file, with one correctly typed field for each view that has an id. It replaces `findViewById`.

### 2 · The problem it solves
`findViewById<TextView>(R.id.title)` can go wrong in ways the compiler does not see:

1. **Wrong type.** The view is an `ImageView`, and the app crashes with a `ClassCastException`.
2. **Wrong layout.** `R.id.title` exists, but in *another* layout. The result is null, and the crash comes somewhere else.
3. **Only sometimes there.** The view is in `layout/` but was forgotten in `layout-land/`, so the app crashes only when the phone is turned.
4. **Repetition.** Twelve views need twelve lines that say nothing.

With View Binding, `activity_order.xml` becomes a class `ActivityOrderBinding`, with a field `title` of type `TextView`. A view that is missing from one version of the layout becomes nullable, so the compiler makes you deal with it. Turn it on with `buildFeatures { viewBinding = true }`.

Two older answers appear in old code. ButterKnife removed only the repetition. Kotlin's "synthetics" let you write `title.text` directly, but made it even easier to use a view from the wrong layout.

### 3 · Example
A Fragment, wrong and right. The binding holds the whole view tree, and a Fragment can outlive its views (chapter 06), so the Fragment must let go of it. After that, a row in a list, where the problem does not exist.

```kotlin
// ❌ Broken: the binding (and therefore the whole destroyed view tree) outlives onDestroyView().
class OrderDetailFragment : Fragment(R.layout.fragment_order_detail) {

    private lateinit var binding: FragmentOrderDetailBinding   // strong ref, never cleared

    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?,
    ) {
        binding = FragmentOrderDetailBinding.bind(view)
        binding.title.text = "Order #1042"
    }
    // No onDestroyView -> after navigating forward, LeakCanary reports:
    //   FragmentOrderDetailBinding -> MaterialTextView -> ContextThemeWrapper -> Activity
}
```

```kotlin
// ✅ Fixed: nullable backing field, cleared in onDestroyView; accessor fails loudly if misused.
class OrderDetailFragment : Fragment(R.layout.fragment_order_detail) {

    private var _binding: FragmentOrderDetailBinding? = null
    private val binding get() = checkNotNull(_binding) {
        "Binding accessed outside onViewCreated..onDestroyView"
    }

    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?,
    ) {
        _binding = FragmentOrderDetailBinding.bind(view)

        binding.title.text = "Order #1042"

        // Collect on viewLifecycleOwner, NOT on the Fragment's own lifecycle: the Fragment
        // lifecycle outlives the view, so a Fragment-scoped collector would touch a null binding.
        viewLifecycleOwner.lifecycleScope.launch {
            viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.state.collect { binding.status.text = it.statusLabel }
            }
        }
    }

    override fun onDestroyView() {
        _binding = null      // releases the entire destroyed view tree for GC
        super.onDestroyView()
    }
}
```

```kotlin
// ViewHolder usage: bind() on an inflated row, and keep the binding on the holder,
// whose lifetime is exactly the row view's lifetime.
class OrderViewHolder(private val binding: ItemOrderBinding) :
    RecyclerView.ViewHolder(binding.root) {

    fun bind(order: Order) {
        binding.title.text = order.title
        binding.amount.text = order.formattedAmount
    }

    companion object {
        fun create(parent: ViewGroup) = OrderViewHolder(
            ItemOrderBinding.inflate(LayoutInflater.from(parent.context), parent, false),
        )
    }
}
```

### 4 · Why it was designed this way
The design constraint was **zero runtime cost and zero configuration**. So View Binding:

- generates **plain Java classes** at build time from the merged resources — no annotation processor, no reflection, no runtime library beyond a tiny `ViewBinding` interface;
- derives nullability from resource-qualifier analysis rather than from annotations, because that is the only source of truth for "does this id exist in every variant?";
- deliberately does **not** provide an expression language, observability, or two-way binding. Those are Data Binding's job, and bundling them is exactly what made Data Binding expensive.

The result is a feature you enable with one Gradle flag that costs a few generated classes and nothing at runtime.

### 5 · 🏗️ How it works internally

Enabling `buildFeatures { viewBinding = true }` makes AGP scan every layout in the module and emit one class per layout into the build directory, named by upper-camel-casing the file name plus `Binding` (`fragment_order_detail.xml` → `FragmentOrderDetailBinding`).

Each generated class provides:

| Member | Behaviour |
|---|---|
| `inflate(LayoutInflater)` | Inflates with no parent. **Not generated for `<merge>` roots.** |
| `inflate(LayoutInflater, ViewGroup?, Boolean)` | Normal-layout overload that lets the caller choose attachment. It is not generated for a `<merge>` root. |
| `inflate(LayoutInflater, ViewGroup)` | `<merge>`-root overload; requires a parent and attaches the inflated children to it. |
| `bind(View)` | Binds an already-inflated hierarchy — the form to use with `Fragment(@LayoutRes)` and `RecyclerView` holders. |
| `getRoot()` | The layout's root view. For a `<merge>` layout this is the *parent* you passed in. |
| one field per `android:id` | Typed to the declared widget class. |

**Nullability.** A view whose id appears in **every** configuration variant of the layout is generated as a non-null field. A view present in only some variants (e.g. a tablet-only side panel in `layout-sw600dp/`) is generated as `@Nullable`, so Kotlin forces you to handle its absence.

**`<include>`.** An `<include>` **with** an `android:id` produces a nested field typed as the included layout's binding class, so `binding.toolbar.title` works. An `<include>` without an id produces no field at all.

**Opting out.** `tools:viewBindingIgnore="true"` on a layout root skips generation for layouts that will never be bound (pure `<merge>` fragments used only as includes, design-time-only layouts).

**The Fragment lifetime problem.** A `Fragment` object outlives its `View`. When a Fragment goes onto the back stack, `onDestroyView()` runs and the view hierarchy is released, but the Fragment instance stays alive in the `FragmentManager`. A binding field on the Fragment holds every view in that destroyed hierarchy — and each view holds a `Context`. That is the single most common leak in View-based Android code.

### 6 · ⚠️ Caveats & gotchas
- The leak above is the default outcome, not an edge case: any `lateinit var binding` on a Fragment leaks the moment the Fragment goes on the back stack.
- Collecting flows or observing `LiveData` with the **Fragment's** `lifecycleScope` instead of `viewLifecycleOwner.lifecycleScope` produces a callback that fires after `onDestroyView` and throws on `binding`.
- `<merge>`-rooted bindings have neither the one-argument nor the normal three-argument inflate overload. Use the generated `inflate(inflater, parent)`, which attaches the children.
- View Binding generates a class for **every** layout in the module, including ones only ever used as `<include>` targets. On a large module that is real (if small) build output; use `tools:viewBindingIgnore` to trim it.
- Ids that exist in only some configuration variants become nullable — a compile error that is *correct* and usually reveals a real landscape/tablet bug.
- View Binding does not exist for dynamically created views. `addView`-built UI still needs manual references.
- A binding is not a lifecycle owner. Clearing `_binding` does not cancel coroutines, image loads, or animations you started; do that separately.

### 7 · 🧠 Misconceptions
- **"View Binding is Data Binding without the `<layout>` tag."** They share almost no machinery. View Binding is a code generator with no runtime; Data Binding has an expression compiler, a `ViewDataBinding` runtime, and dirty-flag invalidation.
- **"View Binding slows the build."** It adds source generation, not annotation processing. The cost is closer to generating `R.java` than to running KAPT.
- **"`lateinit` is fine if I'm careful."** The problem is not the null check, it is the *strong reference*. `lateinit` guarantees the leak; nullable + clear guarantees the fix.
- **"Clearing the binding in `onDestroy()` is equivalent."** `onDestroy()` runs when the *Fragment* dies, which for a back-stack Fragment may be many screens later — that is exactly the leak window.
- **"Generated fields are `findViewById` under the hood, so it's the same cost."** `bind()` runs `findViewById` once per id at bind time and then never again; the naive pattern re-looked-up on every access.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Compile-time type and null safety derived from the actual layout variants. | One generated class per layout: more build output and more classes in the dex. |
| No annotation processor, no reflection, no measurable runtime cost. | No expressions, no observability — pure view references only. |
| `<include>`/`<merge>` handled correctly, including nested binding fields. | `<merge>` layouts have a restricted API that surprises people. |
| Enabled with a single Gradle flag; incremental adoption, no code migration required. | Does not solve the Fragment lifetime problem — it makes it *easier to hit*. |
| Works identically in Activities, Fragments, `ViewHolder`s, and custom `ViewGroup`s. | Irrelevant to Compose, so effort here is not portable forward. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Any View-based screen written today | View Binding | `findViewById`, ButterKnife, synthetics |
| Fragment holding a binding | nullable field + `onDestroyView` clear, or a `viewLifecycleOwner`-aware delegate | `lateinit var binding` |
| RecyclerView row | binding on the `ViewHolder` | binding on the adapter |
| You need `@{viewModel.title}` expressions in XML | reconsider; set values in Kotlin | enabling Data Binding for this alone |
| Layout used only as an `<include>` target | `tools:viewBindingIgnore="true"` | letting a class be generated |
| Brand-new screen with no View constraint | Compose | View Binding |

### 10 · 🔍 How to observe it
- **LeakCanary** is the definitive check: navigate forward and back, and look for a retained `*Binding` in the leak trace. The trace names the exact field.
- Inspect the generated source under `app/build/generated/data_binding_base_class_source_out/…` (View Binding shares this output tree) to confirm nullability decisions and `<include>` field types.
- Android Studio's **Build → Analyze APK** shows how many `*Binding` classes made it into the dex.
- Lint's `LifecycleOwner` / `FragmentLiveDataObserve` checks catch the "wrong lifecycle owner" variant of the bug statically.
- **Don't keep activities** can stress activity/view recreation, but it is not a leak detector. Use LeakCanary and tests that deliver callbacks after `onDestroyView()` to verify binding access fails or is cancelled correctly.

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/view-binding>
- <https://developer.android.com/topic/libraries/view-binding/migration>
- <https://developer.android.com/develop/ui/views/layout/improving-layouts/reusing-layouts>

---

## Custom views

### 1 · In one line
A custom view is a class of your own that measures and draws itself. You write one when no existing widget looks or behaves as you need.

### 2 · The problem it solves
You need a row of five stars that shows a rating, on six screens. You could nest five `ImageView`s in a `LinearLayout` each time. Or you could write one class, `StarRatingView`, and use it like any other tag.

There are three good reasons to write one: drawing that no widget offers (a chart, a sound wave), an arrangement that no container offers (words that flow like text), and a component whose inner workings should not be repeated on every screen.

What surprises people is how much a normal `View` does for you that you now have to do yourself. Five things are yours:

1. **Measure:** say how big you want to be, within the limit you are given.
2. **Layout:** place your children, if you have any.
3. **Draw:** including leaving room for padding, which nobody else will do.
4. **Save your state,** or the rating is lost on rotation.
5. **Accessibility:** tell a screen reader what you are.

Leave one out, and it still looks right on your desk. The bug appears for a user with large text, or after a rotation, or with TalkBack.

### 3 · Example
The star view. An **attribute** such as `app:starCount="5"` is declared in `res/values/attrs.xml` and read in `init`. `Paint` holds the colour and style, and `Path` the outline of a star. The attributes and a default style have to exist first:

```xml
<!-- res/values/attrs.xml -->
<resources>
    <declare-styleable name="StarRatingView">
        <attr name="starCount" format="integer" />
        <attr name="starColor" format="color" />
        <attr name="rating" format="integer" />
    </declare-styleable>

    <!-- Values used when neither the layout nor the theme sets them. parent="" is needed:
         otherwise the dots in the name make it look for a style called Widget.App. -->
    <style name="Widget.App.StarRating" parent="">
        <item name="starColor">#FFC107</item>
    </style>
</resources>
```

In the class, `Paint` and `Path` are created once, because `onDraw` may run 120 times a second. The long part at the end saves the rating. The view only shows a rating; it does not react to touch, and a finished version would also set a `contentDescription` such as "3 of 5 stars".

```kotlin
class StarRatingView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0,
) : View(context, attrs, defStyleAttr) {

    // Allocated once. Never allocate Paint/Path/Rect inside onDraw().
    private val starPaint = Paint(Paint.ANTI_ALIAS_FLAG)
    private val starPath = Path()

    private var starCount: Int = 5
    private val starSizePx = (24 * resources.displayMetrics.density).toInt()

    var onRatingChanged: ((Int) -> Unit)? = null

    var rating: Int = 0
        set(value) {
            val clamped = value.coerceIn(0, starCount)
            if (field != clamped) {
                field = clamped
                invalidate()          // pixels only — bounds are unchanged
                onRatingChanged?.invoke(clamped)
            }
        }

    init {
        val a = context.obtainStyledAttributes(
            attrs, R.styleable.StarRatingView, defStyleAttr, R.style.Widget_App_StarRating,
        )
        try {
            starCount = a.getInt(R.styleable.StarRatingView_starCount, 5)
            starPaint.color = a.getColor(R.styleable.StarRatingView_starColor, Color.YELLOW)
            rating = a.getInt(R.styleable.StarRatingView_rating, 0)
        } finally {
            a.recycle()   // return this finite pooled object promptly
        }
    }

    override fun onMeasure(widthMeasureSpec: Int, heightMeasureSpec: Int) {
        val desiredWidth = starSizePx * starCount + paddingLeft + paddingRight
        val desiredHeight = starSizePx + paddingTop + paddingBottom
        // resolveSize honours the parent's EXACTLY / AT_MOST / UNSPECIFIED contract.
        setMeasuredDimension(
            resolveSize(maxOf(desiredWidth, suggestedMinimumWidth), widthMeasureSpec),
            resolveSize(maxOf(desiredHeight, suggestedMinimumHeight), heightMeasureSpec),
        )
    }

    override fun onDraw(canvas: Canvas) {
        var left = paddingLeft.toFloat()
        repeat(starCount) { index ->
            starPaint.alpha = if (index < rating) 255 else 60
            buildStarPath(left, paddingTop.toFloat(), starSizePx.toFloat())
            canvas.drawPath(starPath, starPaint)
            left += starSizePx
        }
    }

    private fun buildStarPath(left: Float, top: Float, size: Float) {
        starPath.rewind()   // clear geometry while retaining internal storage
        val cx = left + size / 2f
        val cy = top + size / 2f
        val outer = size / 2f
        val inner = outer * 0.382f
        repeat(10) { i ->
            val radius = if (i % 2 == 0) outer else inner
            val angle = -Math.PI / 2 + i * Math.PI / 5
            val x = cx + (kotlin.math.cos(angle) * radius).toFloat()
            val y = cy + (kotlin.math.sin(angle) * radius).toFloat()
            if (i == 0) starPath.moveTo(x, y) else starPath.lineTo(x, y)
        }
        starPath.close()
    }

    // --- State persistence: requires android:id on the instance in XML ---

    override fun onSaveInstanceState(): Parcelable =
        SavedState(super.onSaveInstanceState()).also { it.rating = rating }

    override fun onRestoreInstanceState(state: Parcelable?) {
        val saved = state as? SavedState ?: return super.onRestoreInstanceState(state)
        super.onRestoreInstanceState(saved.superState)   // never drop the super state
        rating = saved.rating
    }

    private class SavedState : BaseSavedState {
        var rating: Int = 0

        constructor(superState: Parcelable?) : super(superState)

        constructor(source: Parcel, loader: ClassLoader?) : super(source, loader) {
            rating = source.readInt()
        }

        override fun writeToParcel(out: Parcel, flags: Int) {
            super.writeToParcel(out, flags)
            out.writeInt(rating)
        }

        companion object {
            @JvmField
            val CREATOR: Parcelable.ClassLoaderCreator<SavedState> =
                object : Parcelable.ClassLoaderCreator<SavedState> {
                override fun createFromParcel(source: Parcel) = SavedState(source, null)

                override fun createFromParcel(source: Parcel, loader: ClassLoader?) =
                    SavedState(source, loader)

                override fun newArray(size: Int) = arrayOfNulls<SavedState>(size)
            }
        }
    }
}
```

```xml
<!-- Without android:id this view's rating is silently lost on rotation and process death. -->
<com.example.ui.StarRatingView
    android:id="@+id/review_rating"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:starCount="5" />
```

### 4 · Why it was designed this way
The framework needs to call *your* code at four points in a traversal it owns, so the design is **Template Method**: `View` implements `measure()`, `layout()`, and `draw()` (final or effectively final orchestration) and calls the overridable hooks `onMeasure()`, `onLayout()`, `onDraw()`. That is why `onMeasure` must call `setMeasuredDimension()` — the framework needs a result from a hook it cannot return a value from, and it throws `IllegalStateException` if you forget.

State saving is keyed by `android:id` because `dispatchSaveInstanceState` writes into a `SparseArray<Parcelable>` indexed by view id, then walks children. There is no other stable identity a view has across process death — object identity is gone, and position in the tree is not stable across configuration changes.

`obtainStyledAttributes` returns a **pooled** `TypedArray` because attribute resolution happens for every view of every inflated layout; allocating one per view was measurable in 2010 and is still measurable in a `RecyclerView` that inflates 30 rows.

### 5 · 🏗️ How it works internally

- **Constructor chain.** `LayoutInflater` calls the `(Context, AttributeSet)` constructor via reflection. The 3-arg `(Context, AttributeSet, int defStyleAttr)` and 4-arg `(…, int defStyleRes)` forms exist for style resolution. `obtainStyledAttributes(attrs, styleable, defStyleAttr, defStyleRes)` resolves in precedence: **direct XML attribute → `style="…"` on the tag → the theme style named by `defStyleAttr` → `defStyleRes` → base theme values**. If none supplies an attribute, the fallback argument to `TypedArray.get*()` applies; `<declare-styleable>` itself does not define runtime defaults. `@JvmOverloads` generates the 1- and 2-arg forms.
- **Measurement helpers.** `resolveSize(size, spec)` implements the standard contract: `EXACTLY` → return the spec size; `AT_MOST` → return `min(size, specSize)`; `UNSPECIFIED` → return `size`. `resolveSizeAndState` additionally sets `MEASURED_STATE_TOO_SMALL` so parents can react. `getSuggestedMinimumWidth()` folds in `android:minWidth` and the background drawable's intrinsic width.
- **State persistence.** `View.saveHierarchyState` → `dispatchSaveInstanceState(container)` → `onSaveInstanceState()`. The result is stored as `container.put(mID, state)`. Three conditions must all hold: the view has an id, saving is enabled (`android:saveEnabled`), and the returned `Parcelable` is non-null. `BaseSavedState.EMPTY_STATE` is a valid stored value. `BaseSavedState` exists to chain the superclass's state — failing to wrap and restore `superState` silently drops `TextView`'s text selection, `View`'s focus, and everything else up the hierarchy.
- **Compound `ViewGroup` child ID collisions.** For a compound custom `ViewGroup` whose children have ids (e.g. an internal `EditText` reused in three places on one screen), the child ids collide in the single `SparseArray`. `dispatchFreezeSelfOnly()`/`dispatchThawSelfOnly()` restrict saving to the container itself, which then persists its children's state inside its own parcel.
- **Drawing order.** `draw()` runs: background → (optional `saveLayer` for fading edges) → `onDraw()` → `dispatchDraw()` (children) → decorations (scrollbars, foreground). Overriding `onDraw` in a `ViewGroup` works only if `setWillNotDraw(false)` — `ViewGroup` sets `WILL_NOT_DRAW` by default.

### 6 · ⚠️ Caveats & gotchas
- Forgetting `setMeasuredDimension()` in `onMeasure` throws `IllegalStateException: onMeasure() did not set the measured dimension` — but only when that branch executes, so a conditional early return ships fine and crashes in one locale.
- Ignoring `MeasureSpec` and always calling `setMeasuredDimension(desired, desired)` produces a view that overflows its parent, breaks `wrap_content` parents, and looks correct only on the developer's device.
- Not recycling a `TypedArray` does not produce a typical retained-object leak; it removes that object from a small reuse pool and increases later allocation pressure.
- `onSaveInstanceState` runs for **every** instance of the view id in the hierarchy. Duplicate ids (common with `<include>` used twice without id overrides) make one instance's state overwrite the other's.
- Registering listeners (sensors, broadcast receivers, `Flow` collection) in the constructor leaks. Register in `onAttachedToWindow`, unregister in `onDetachedFromWindow`.
- `ViewGroup` subclasses do not call `onDraw` unless `setWillNotDraw(false)`.
- A custom-drawn view without appropriate accessibility semantics may be unlabeled or expose only one coarse node to TalkBack. Separate virtual regions need actions/node metadata, commonly via `ExploreByTouchHelper`.
- Padding is yours to honour. The framework stores `paddingLeft/Top/Right/Bottom` but never applies it to your drawing.

### 7 · 🧠 Misconceptions
- **"`onMeasure` sets the view's size."** It reports a *desired* size. The parent's `layout()` call decides the actual bounds, and it may ignore you.
- **"`onSaveInstanceState` is called because the view is stateful."** It is called because the view has an id and save is enabled. No id → the method is never invoked.
- **"Returning `super.onSaveInstanceState()` is enough."** For `View` it returns `BaseSavedState.EMPTY_STATE` unless a superclass has state, so your fields are simply not saved.
- **"`invalidate()` in a property setter is wasteful."** It is required. Without it the field changes and the screen does not.
- **"Custom views must extend `View`."** Extending the closest stock widget (`AppCompatTextView`, `FrameLayout`) inherits accessibility, RTL, theming, and state handling you would otherwise reimplement badly.
- **"`onDraw` allocations are fine, GC is fast."** Allocating in `onDraw` at 120 Hz produces sustained allocation pressure precisely while the user is scrolling — the worst possible moment for a GC pause.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| One view can replace a 6-deep nested hierarchy: fewer objects, one measure, one draw. | You own measurement, RTL, padding, theming, state, and accessibility — all of it. |
| Direct `Canvas` access allows drawing no widget composition can produce. | No preview/tooling help; `isInEditMode()` branches are needed for the Layout Editor. |
| Reusable across the app and across modules with a clean `<declare-styleable>` API. | Custom attrs are global resource names; two libraries with the same attr name conflict. |
| Zero per-item allocation once `Paint`/`Path` are hoisted out of `onDraw`. | Easy to regress: one `String.format` in `onDraw` re-introduces per-frame garbage. |
| Testable in isolation with Robolectric/Paparazzi-style screenshot tests. | Behaviour differs subtly across API levels (text metrics, shadow rendering, ripple). |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Chart, waveform, custom progress arc | custom `View` + `onDraw` | nested views + `Bitmap` compositing |
| Adding one behaviour to a stock widget | extend `AppCompatTextView`/`MaterialButton` | extend `View` from scratch |
| Novel child-positioning rule | custom `ViewGroup` + `onMeasure`/`onLayout` | absolute positioning inside a `FrameLayout` |
| Grouping existing widgets for reuse | `<merge>` + a `ConstraintLayout` subclass | a full custom-drawn view |
| Static illustration | `VectorDrawable` | custom `onDraw` path code |
| Designer-authored motion | Lottie (see below) | hand-coded `Canvas` animation |
| New codebase, no View requirement | a Compose `Canvas`/`Layout` | any of the above |

### 10 · 🔍 How to observe it
- **Allocation tracking:** Android Studio Profiler → Memory → Record allocations, then scroll. Any allocation attributed to `onDraw` is a defect.
- **`Trace.beginSection`** inside `onMeasure`/`onDraw` gives named Perfetto slices so you can attribute frame time to a specific custom view.
- **Accessibility Scanner** (Play Store app) and `adb shell settings put secure enabled_accessibility_services …` with TalkBack verify the accessibility contract.
- **Layout Inspector** shows your view's measured vs actual bounds side by side — the fastest way to confirm you honoured `MeasureSpec`.
- Rotate the device and use **Developer Options → Don't keep activities** to exercise configuration/activity recreation, then separately test actual process kill and saved-state restoration.

### 11 · 📚 References
- <https://developer.android.com/develop/ui/views/layout/custom-views/create-view>
- <https://developer.android.com/develop/ui/views/layout/custom-views/custom-drawing>
- <https://developer.android.com/reference/android/view/View.BaseSavedState>
- <https://developer.android.com/reference/android/content/res/TypedArray>
- <https://developer.android.com/reference/android/view/View>

---

## Touch dispatch

### 1 · In one line
When a finger touches the screen, Android has to decide which of the views under it receives the movement. It offers the touch to the views from the top of the tree down, and a parent can still take it over later.

### 2 · The problem it solves
A horizontal row of photos sits inside a page that scrolls vertically. You put a finger on a photo and move. Did you mean to scroll the photos or the page? At the moment of touching, nobody can know. It becomes clear only after the finger has moved a little.

A touch is therefore not one event but a stream: `DOWN`, then many `MOVE`s, then `UP`. If something interrupts it, `CANCEL` comes instead. (Each is a `MotionEvent`.) Three methods decide who gets it:

- **`dispatchTouchEvent`** passes the event on. You rarely change it.
- **`onInterceptTouchEvent`**, only in containers, asks the parent: "do you want to take this over from your child?"
- **`onTouchEvent`** is where a view uses the event. Returning `true` means "it is mine".

The rule for the start: a view that does not return `true` for `DOWN` receives nothing more of that gesture. The rule for later: when a parent takes over, the child receives one `CANCEL`, and should put itself back as if nothing had happened.

The parent waits until the finger has moved a certain distance before deciding. That distance, the **touch slop**, exists because no finger keeps perfectly still, and without it no tap would ever be a tap.

### 3 · Example
The photos inside the page, first as a table of events, then as a custom view that behaves correctly inside a scrolling parent. `requestDisallowInterceptTouchEvent(true)` is how a child tells its parents: "this one is mine now, do not take it".

The scroll-inside-scroll conflict, traced and then fixed:

**Setup:** a horizontal `RecyclerView` carousel inside a vertical `NestedScrollView`. The user swipes diagonally.

| Step | Event | What happens |
|---|---|---|
| 1 | `DOWN` | `NestedScrollView.onInterceptTouchEvent` returns `false` — it cannot know direction yet. |
| 2 | `DOWN` | `RecyclerView.onInterceptTouchEvent` records the pointer and returns `false`; the event reaches an item child. The RecyclerView subtree handles the `DOWN`, so it is the outer parent's touch target. |
| 3a | `MOVE`, `dx > slop` first | `RecyclerView.onInterceptTouchEvent` detects a horizontal drag, disallows ancestor interception, cancels its item-child target, and handles scrolling. |
| 3b | `MOVE`, `dy > slop` first | `NestedScrollView.onInterceptTouchEvent` returns `true`. `RecyclerView` receives `ACTION_CANCEL`, aborts its fling, and the parent scrolls vertically. |
| 4 | `UP` / `CANCEL` | `resetTouchState()` clears the disallow flag and the touch targets on every ancestor. |

```kotlin
// A custom pannable view that must own horizontal drags inside a vertical scrolling parent.
class PannableTimelineView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
) : View(context, attrs) {

    private val touchSlop = ViewConfiguration.get(context).scaledTouchSlop  // never hardcode 8dp
    private var downX = 0f
    private var downY = 0f
    private var owningGesture = false

    private val gestureDetector = GestureDetector(context, object : GestureDetector.SimpleOnGestureListener() {
        override fun onDown(e: MotionEvent) = true    // required, or nothing else fires
        override fun onScroll(e1: MotionEvent?, e2: MotionEvent, dx: Float, dy: Float): Boolean {
            if (!owningGesture) return false
            scrollBy(dx.toInt(), 0)
            return true
        }
    })

    override fun onTouchEvent(event: MotionEvent): Boolean {
        if (!isEnabled) return false
        when (event.actionMasked) {
            MotionEvent.ACTION_DOWN -> {
                downX = event.x
                downY = event.y
                owningGesture = false
                // Do not disallow interception yet: the parent must remain free to claim
                // a vertical drag, even though this view consumes DOWN as a touch target.
            }
            MotionEvent.ACTION_MOVE -> if (!owningGesture) {
                val dx = abs(event.x - downX)
                val dy = abs(event.y - downY)
                // ✅ Claim only once the gesture is provably horizontal.
                if (dx > touchSlop && dx > dy) {
                    owningGesture = true
                    parent.requestDisallowInterceptTouchEvent(true)
                }
            }
            MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL -> {
                owningGesture = false
                parent.requestDisallowInterceptTouchEvent(false)
            }
        }
        gestureDetector.onTouchEvent(event)
        return true   // after consuming DOWN, remain a well-behaved target until UP/CANCEL
    }
}
```

### 4 · Why it was designed this way
The chain is **Chain of Responsibility** with a twist: a normal chain passes a request along until someone handles it; Android's chain also lets an *upstream* node revoke a downstream handler mid-stream. That revocation is the `ACTION_CANCEL` event — the contract that lets a child clean up (release its pressed state, stop its fling) when a parent takes over.

`touchSlop` exists because human fingers do not hold still. If any movement counted as a drag, no tap would ever register. The threshold is device-specific (`ViewConfiguration.get(context).scaledTouchSlop`, ~8 dp) and must never be hardcoded.

### 5 · 🏗️ How it works internally

**Entry.** `InputDispatcher` → `ViewRootImpl.processPointerEvent` → `DecorView.dispatchTouchEvent` → `Activity.dispatchTouchEvent` → `Window.superDispatchTouchEvent` → the `ViewGroup` tree.

**`ViewGroup.dispatchTouchEvent`, in order:**

1. On `ACTION_DOWN`: `cancelAndClearTouchTargets()` + `resetTouchState()` — this clears `FLAG_DISALLOW_INTERCEPT` and the previous gesture's touch targets. **Every gesture starts from a clean slate.**
2. Compute `intercepted`: on `DOWN`, or while a child touch target already exists, call `onInterceptTouchEvent(ev)` unless `FLAG_DISALLOW_INTERCEPT` is set. If a non-`DOWN` arrives with no child target, `intercepted = true` because the parent is already handling the stream.
3. If not intercepted, a `DOWN` (and an eligible split `POINTER_DOWN`) searches children in **reverse draw order** (topmost first), hit-tests with `isTransformedTouchPointInView`, and calls `dispatchTransformedTouchEvent`. A child that handles the pointer is recorded as a `TouchTarget`; split multi-touch can produce several targets.
4. If no child claimed the `DOWN`, the `ViewGroup` dispatches to **itself** — `super.dispatchTouchEvent` → its own `onTouchEvent`.
5. For subsequent events, deliver to the recorded targets. If the parent now intercepts, it sends `ACTION_CANCEL` to the target and clears it, then handles the rest itself.
6. On `ACTION_UP`/`ACTION_CANCEL`: `resetTouchState()` again.

- **`View.dispatchTouchEvent`** checks in this order: `mOnTouchListener` (if the view is `ENABLED` and the listener returns `true`, the event is consumed and **`onTouchEvent` never runs**), then `onTouchEvent(ev)`. A consuming listener therefore prevents the view's normal touch handling from synthesizing a click for that stream.
- **The `DOWN` commitment.** Returning `false` from `onTouchEvent` for `ACTION_DOWN` removes the view from the entire gesture — it will not receive `MOVE` or `UP`. This is the single most common custom-view touch bug.
- **`requestDisallowInterceptTouchEvent(true)`** sets `FLAG_DISALLOW_INTERCEPT` on the parent and recurses to *its* parent, so the whole ancestor chain stops calling `onInterceptTouchEvent` for the rest of this stream. Cleared by `resetTouchState()` on `UP`/`CANCEL` and again on the next `DOWN`.
- **`GestureDetector`** is a state machine over the raw stream: it tracks the down event, a `Handler` for `TAP`/`LONG_PRESS` timeouts (`ViewConfiguration.getTapTimeout()`, `getLongPressTimeout()`, 400 ms by default on current versions and adjustable by the user, `getDoubleTapTimeout()` ≈ 300 ms), and a `VelocityTracker` for flings. Feed it every event from `onTouchEvent` and let it call back into `SimpleOnGestureListener`. The `androidx.core.view.GestureDetectorCompat` wrapper is no longer needed — use the platform `GestureDetector`.
- **Nested scrolling** is the cooperative alternative to stealing. `NestedScrollingChild3`/`NestedScrollingParent3` let a child *offer* scroll deltas to its parent before consuming them (`dispatchNestedPreScroll`) and offer the leftovers afterwards (`dispatchNestedScroll`). `RecyclerView`, `NestedScrollView`, `SwipeRefreshLayout`, `MotionLayout`, and `CoordinatorLayout` behaviours all implement it. This is how a collapsing toolbar consumes the first 200 px of a list scroll without any interception at all.

### 6 · ⚠️ Caveats & gotchas
- Returning `false` for `ACTION_DOWN` opts out of the entire stream. Symptom: "`onTouchEvent` only ever sees `DOWN`."
- `OnTouchListener` returning `true` suppresses `onTouchEvent`, including the touch-to-click synthesis for that stream. Prefer `OnClickListener` for taps and call `performClick()` from custom touch handlers; do not infer that accessibility actions are categorically disabled.
- `requestDisallowInterceptTouchEvent(true)` without a matching `false` on `UP`/`CANCEL` is usually harmless (the next `DOWN` resets it) but masks bugs; clear it explicitly.
- Use `event.actionMasked`, not `event.action`. `action` packs the pointer index for `POINTER_DOWN`/`POINTER_UP`, so `event.action == ACTION_POINTER_DOWN` fails for pointer index > 0.
- `MotionEvent` objects are **recycled**. Storing one past the callback is undefined; copy with `MotionEvent.obtain(event)` and `recycle()` it yourself if you must retain it.
- `View.setOnClickListener` sets `isClickable = true`, so the child normally consumes `DOWN`; this does **not** prevent an ancestor from intercepting a later `MOVE` and sending the child `ACTION_CANCEL`.
- `ACTION_CANCEL` must reset pressed/hover/drag state. Views that only handle `UP` stay visually stuck when a parent steals the gesture.
- Touch targets smaller than 48 dp fail accessibility guidance; use `TouchDelegate` to expand the hit rect without changing layout.

### 7 · 🧠 Misconceptions
- **"`onInterceptTouchEvent` is called for every event."** It is skipped entirely once `FLAG_DISALLOW_INTERCEPT` is set, and skipped for non-`DOWN` events once the parent itself has become the handler.
- **"Intercepting means the child never sees the event."** The child sees exactly one more event: `ACTION_CANCEL`.
- **"Children are hit-tested in XML order."** They are hit-tested in **reverse draw order** — the visually topmost child wins, which `elevation` and `bringToFront()` can change.
- **"`requestDisallowInterceptTouchEvent` blocks only the direct parent."** It recurses to the window root.
- **"`GestureDetector` handles everything."** It does not detect drags before slop, does not handle multi-pointer, and its `onScroll` gives you *deltas since the last event*, not since the down.
- **"Nested scrolling and interception are the same mechanism."** They are independent: nested scrolling negotiates *how much* scroll each party consumes; interception decides *who receives the events at all*.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| One mechanism handles taps, drags, flings, and multi-touch across arbitrary nesting. | Behaviour is spread over 4 methods on 2 classes; reasoning requires the whole chain. |
| Interception lets ancestors adapt to intent revealed mid-gesture. | Debugging is stateful: a bug depends on events 200 ms earlier. |
| `ACTION_CANCEL` gives a clean, mandatory teardown point. | Widely ignored, producing stuck pressed states and orphaned flings. |
| Zero allocation in the hot path — `MotionEvent`s come from a pool. | That pooling makes retaining events unsafe and non-obvious. |
| Nested scrolling adds cooperative negotiation without breaking the old contract. | Two overlapping systems now exist; mixing them produces subtle double-consumption bugs. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Child must own one axis inside a scrolling parent | `requestDisallowInterceptTouchEvent(true)` after slop | intercepting in the child's parent |
| Parent must take over when a drag starts | `onInterceptTouchEvent` returning `true` past slop | consuming in `onTouchEvent` |
| Toolbar should collapse as a list scrolls | `NestedScrollingParent3` / `CoordinatorLayout.Behavior` | touch interception |
| Simple tap/long-press/double-tap/fling | `GestureDetector` + `SimpleOnGestureListener` | hand-rolled timing in `onTouchEvent` |
| Pinch/rotate | `ScaleGestureDetector` | manual pointer math |
| Small icon needs a bigger hit area | `TouchDelegate` | padding that changes the layout |
| Simply reacting to a tap | `setOnClickListener` | `setOnTouchListener` |
| New Compose UI | `pointerInput` + `detectDragGestures` / `nestedScroll` | porting the View dispatch model |

### 10 · 🔍 How to observe it
- **Developer Options → Pointer location** overlays the raw pointer stream, coordinates, and velocity — the ground truth for "did the system even see my drag?".
- Log `MotionEvent.actionToString(event.actionMasked)` in `dispatchTouchEvent`, `onInterceptTouchEvent`, and `onTouchEvent` of each level; the printed order **is** the chain.
- **`adb shell dumpsys input`** shows the input dispatcher state, current touch window, and pending events — useful for "the wrong window is getting my touches".
- **Perfetto** with the `input` category correlates `InputDispatcher` delivery with the frame it affected, which is how you prove an input-to-frame latency problem.
- `adb shell getevent -lt` prints raw kernel input events with timestamps when you suspect hardware/driver behaviour.

### 11 · 📚 References
- <https://developer.android.com/develop/ui/views/touch-and-input/gestures/viewgroup>
- <https://developer.android.com/develop/ui/views/touch-and-input/gestures/detector>
- <https://developer.android.com/develop/ui/views/touch-and-input/gestures/scroll>
- <https://developer.android.com/reference/android/view/ViewConfiguration>

---

## Hardware acceleration & `RenderNode`s

### 1 · In one line
Views do not paint pixels. They record drawing commands, and another thread has the graphics chip carry them out. Moving or fading a view can therefore skip your drawing code altogether.

### 2 · The problem it solves
A card slides across the screen in a quarter of a second. Its content does not change; only its position does. Early Android redrew the card's text and pictures on the main thread for every frame of that slide, and it was not smooth.

Suppose instead the card's drawing commands were written down once, in a **display list**. To move the card, you change one number, "x = 40", and play the same list again at the new place. Your `onDraw` does not run at all.

That is what Android does. Each view has a `RenderNode`, which holds its display list and a few properties beside it: position, scale, rotation, transparency. A separate thread, the **`RenderThread`**, plays the lists back on the graphics chip (the **GPU**).

So there are two kinds of change, and the difference decides whether an animation is smooth. Changing `translationX`, `scaleX`, `rotation` or `alpha` changes a number. Changing the text or the size means recording again, and perhaps a whole layout.

### 3 · Example
Four short cases. A **layer** is a finished picture of a view kept in graphics memory. It is useful while a complicated view fades, and a waste at any other time.

```kotlin
// Cross-fading a complex header. The subtree is expensive to re-record, so promote it to a
// hardware layer for the duration of the animation only.
fun crossFadeHeader(header: ViewGroup) {
    header.animate()
        .alpha(0f)
        .setDuration(200)
        .withLayer()          // enables LAYER_TYPE_HARDWARE for the animation, then clears it
        .start()
}

// A row with NO background, whose children never overlap. (With a background, the children
// lie on top of it, and fading them separately would look different.)
class FlatRowView(context: Context, attrs: AttributeSet?) : LinearLayout(context, attrs) {
    // Tells the framework it may apply alpha per-child without an off-screen saveLayer buffer.
    override fun hasOverlappingRendering(): Boolean = false
}

// ❌ Anti-pattern: a permanent hardware layer on a view whose content changes every frame.
//    Every content change forces a full re-render into the layer texture *and* a re-composite.
// scrollingList.setLayerType(View.LAYER_TYPE_HARDWARE, null)

// ✅ Removing theme overdraw: the window background is invisible behind an opaque root.
class MainActivity : AppCompatActivity(R.layout.activity_main) {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        window.setBackgroundDrawable(null)   // one less full-screen fill per frame
    }
}
```

### 4 · Why it was designed this way
The constraint is that mobile GPUs are fast at compositing textured quads and slow at state changes and off-screen buffer switches. So the framework:

- keeps a `RenderNode` per view so the *structure* mirrors the view tree and unchanged subtrees are simply replayed;
- promotes the properties that animations mutate most (`translationX/Y/Z`, `scaleX/Y`, `rotation`, `alpha`, `elevation`, clip) into `RenderNode` fields the RenderThread can read directly;
- moves replay to `RenderThread` (API 21+) so the UI thread can be busy without stalling an already-recorded frame — this is what makes `ViewPropertyAnimator` and `RippleDrawable` survive a janky UI thread.

The price is memory: every display list is retained, and every explicit layer is a real off-screen buffer.

### 5 · 🏗️ How it works internally

- **Recording.** `View.draw(Canvas)` under hardware acceleration is handed a `RecordingCanvas` obtained from the view's `RenderNode`. Every `drawRect`/`drawText`/`drawBitmap` appends to the display list rather than touching pixels. `ViewGroup.dispatchDraw` recurses; a child whose `PFLAG_DIRTY` is clear is **not** re-recorded — its existing display list is referenced by the parent's.
- **Property vs content invalidation.** Setting `view.translationX = 40f` calls `RenderNode.setTranslationX()` and then `invalidateViewProperty()`, which marks the frame dirty **without** setting `PFLAG_INVALIDATED`. No `onDraw` runs. Setting `view.text = "…"` sets `PFLAG_DIRTY`, so `onDraw` re-records.
- **Layers.** `setLayerType(LAYER_TYPE_HARDWARE, paint)` sets `RenderNode.setUseCompositingLayer(true)`: the subtree renders once into an FBO-backed texture of roughly `width × height × 4` bytes, and subsequent transform/alpha changes just re-composite that texture. That is a large win for a cross-fade of a complex subtree and a large loss if the content changes every frame — each change forces a full re-render into the layer. `ViewPropertyAnimator.withLayer()` exists precisely because the correct usage is "enable, animate, disable".
- **Software layers.** `LAYER_TYPE_SOFTWARE` renders the subtree into a `Bitmap` on the UI thread and disables hardware acceleration for it — a legitimate escape hatch for unsupported canvas ops, and a common accidental cause of jank.
- **Implicit layers.** `View.setAlpha()` on a view whose `hasOverlappingRendering()` returns `true` forces `Canvas.saveLayer()` — an off-screen buffer per frame — because drawing overlapping children at 50% alpha individually looks different from drawing the composed result at 50%. Overriding `hasOverlappingRendering()` to return `false` on a view you know has non-overlapping children removes that buffer entirely.
- **Overdraw.** Each opaque draw over an already-written pixel is wasted fill-rate. The usual culprits are (1) the theme's `windowBackground` under an opaque root, (2) a container background under an item background under a text background, and (3) large translucent scrims.

### 6 · ⚠️ Caveats & gotchas
- A hardware layer is capped by the GPU's maximum texture size. A view larger than that (long scrolling content, very wide tables) silently falls back or renders incorrectly.
- `LAYER_TYPE_HARDWARE` on a `RecyclerView` or `ScrollView` is almost always wrong: content changes every frame, so you pay for the layer *and* the re-render.
- `Canvas.saveLayer()` inside `onDraw` introduces off-screen compositing for that draw. Keep its bounds tight and avoid it in hot paths when clipping or direct blend operations can produce the same result.
- Software-only canvas ops force `LAYER_TYPE_SOFTWARE` on the subtree. Check the platform's hardware-acceleration support table before using an exotic op in a hot path.
- `Bitmap.Config.HARDWARE` (API 26+) bitmaps live in graphics memory and have **no** `getPixels()`. Any code path that reads pixels (a blur, a palette extraction) must request a software bitmap.
- Elevation/shadows are rendered by the RenderThread from the view's outline. A large `elevation` on a large view is real per-frame GPU work, not a static image.

### 7 · 🧠 Misconceptions
- **"A display list is a cached bitmap."** It is a command list. Replaying it still rasterizes on the GPU; what is saved is the *recording*, not the fill.
- **"`setLayerType(HARDWARE)` makes things faster."** It makes *re-compositing* faster and *content updates* slower. It is a trade, not an optimization.
- **"Hardware acceleration means the UI thread is free."** The UI thread still runs measure, layout, and display-list recording. Only replay moved to `RenderThread`.
- **"Overdraw shows up as high CPU."** It shows up as GPU fill-rate saturation — the `Execute` and GPU segments of `gfxinfo`, not the `Draw` segment.
- **"Every view has a layer."** Every view has a `RenderNode`. Only views with `setLayerType` (or an implicit `saveLayer`) have a *layer*.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Transform/alpha animations cost a property write, not a re-record. | GPU memory grows with retained display lists and every explicit layer (`w × h × 4` bytes). |
| Unchanged subtrees can be replayed without UI-thread display-list re-recording. | Replay still consumes RenderThread/GPU time, and display-list memory appears as native/graphics memory. |
| `RenderThread` insulates already-recorded frames from a busy UI thread. | Debugging a RenderThread stall requires Perfetto, not a Java stack trace. |
| Shadows, ripples, and rounded clipping are GPU-side and cheap on the UI thread. | Fill-rate is finite: full-screen translucent scrims on a low-end GPU are a hard jank source. |
| Escape hatch (`LAYER_TYPE_SOFTWARE`) keeps unsupported ops working. | That escape hatch silently returns a subtree to UI-thread rasterization. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Cross-fade / slide of a complex static subtree | `animate().withLayer()` | a permanent `setLayerType(HARDWARE)` |
| Continuously changing content | leave layers off | any explicit layer |
| Container with non-overlapping children that you fade | override `hasOverlappingRendering() = false` | accepting the implicit `saveLayer` |
| 3–4× overdraw on the list background | remove `windowBackground` + redundant container backgrounds | tuning the item layout |
| Need to read animation pixels (blur, palette) | software `Bitmap.Config.ARGB_8888` | `Config.HARDWARE` |
| An op the GPU pipeline does not support | isolate it in the smallest possible view with `LAYER_TYPE_SOFTWARE` | putting the software layer on the screen root |

### 10 · 🔍 How to observe it
- **Developer Options → Debug GPU overdraw:** no tint = 1×, blue = 2×, green = 3×, pink = 4×, red = 5×+. Target blue/green for scrolling content.
- **`adb shell dumpsys gfxinfo <package>`** reports total frames, jank statistics, and timing percentiles. With `framestats` it emits raw frame-timeline timestamp columns, from which stage durations can be calculated.
- **Perfetto** with the `gfx` and `hwui` categories shows the `RenderThread` track, `DrawFrame` slices, and `syncFrameState` stalls.
- **`adb shell setprop debug.hwui.profile true`** enables HWUI profiling data collection for `gfxinfo`.
- Layout Inspector's 3D view makes stacked opaque backgrounds (the overdraw cause) visually obvious.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/hardware-accel>
- <https://developer.android.com/reference/android/graphics/RenderNode>
- <https://developer.android.com/topic/performance/rendering/overdraw>

---

## RecyclerView architecture

### 1 · In one line
`RecyclerView` shows a long list with a small number of row views. It only coordinates; other objects supply the rows, place them, animate them and decorate them.

### 2 · The problem it solves
The older widget, `ListView`, did all of this in one class. Each shortcut caused its own kind of bug:

| `ListView` behaviour | Consequence |
|---|---|
| `getView(position, convertView, parent)` both created *and* filled rows | Keeping the row's views in a holder was only a convention. Apps that skipped it searched for every view on every scroll. |
| `convertView` could be `null` at any time | Every adapter needed two paths, and the reuse path was easy to break without noticing. |
| One store of old rows | Lists with several kinds of row needed manual bookkeeping, and two lists could not share. |
| `notifyDataSetChanged()` was in practice the only update call | Every visible row was filled again, with no idea what had changed. |
| Vertical only | A grid meant another widget, `GridView`, with its own rules. |
| Dividers were a property of the list | Headers and uneven spacing needed tricks. |
| No animation | Rows appeared and vanished abruptly. |

`RecyclerView` gives each job to a separate object that you can replace:

- the **`Adapter`** knows the data, and creates and fills rows (you write this one);
- the **`ViewHolder`** is one row with its views (you write this too);
- the **`LayoutManager`** decides where rows go: a column, a grid;
- the **`ItemAnimator`** animates changes, and **`ItemDecoration`**s draw dividers and spacing;
- the **`Recycler`** keeps rows that have left the screen, for reuse.

### 3 · Example
The adapter from the opening, as you would write it at work. It extends `ListAdapter`, which finds out by itself what changed between two lists; the comparison object `OrderDiff` is written like the one in [DiffUtil](#diffutil--listadapter). `Order` here is a `data class` with `id`, `title`, `formattedAmount`, `isRefund` and `thumbnailUrl`. `load` and `dispose` come from Coil, an image-loading library.

```kotlin
// A minimal, correct adapter: creation and binding are structurally separated, and the
// bind path resets every mutable property so a recycled holder cannot leak old state.
class OrderAdapter(
    private val onClick: (orderId: String) -> Unit,
) : ListAdapter<Order, OrderAdapter.OrderViewHolder>(OrderDiff) {

    // Called rarely: only when no holder of this viewType is available anywhere in the caches.
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): OrderViewHolder {
        val inflater = LayoutInflater.from(parent.context)
        return OrderViewHolder(ItemOrderBinding.inflate(inflater, parent, false), onClick)
    }

    // Called for every item that scrolls into view from the pool. Must be idempotent.
    override fun onBindViewHolder(holder: OrderViewHolder, position: Int) =
        holder.bind(getItem(position))

    override fun onViewRecycled(holder: OrderViewHolder) {
        holder.clear()      // cancel image loads / animations before the holder is pooled
    }

    class OrderViewHolder(
        private val binding: ItemOrderBinding,
        onClick: (String) -> Unit,
    ) : RecyclerView.ViewHolder(binding.root) {

        private var currentId: String? = null

        init {
            // Listener attached ONCE at creation, reading the current position at click time.
            binding.root.setOnClickListener {
                val position = bindingAdapterPosition
                if (position != RecyclerView.NO_POSITION) currentId?.let(onClick)
            }
        }

        fun bind(order: Order) {
            currentId = order.id
            binding.title.text = order.title
            binding.amount.text = order.formattedAmount
            // Reset EVERY mutable property, including ones only some items set:
            binding.badge.isVisible = order.isRefund
            binding.root.alpha = 1f
            binding.thumbnail.load(order.thumbnailUrl)
        }

        fun clear() {
            binding.thumbnail.dispose()   // coil: cancel the in-flight request
            binding.root.animate().cancel()
        }
    }

}
```

### 4 · Why it was designed this way
The organising principle is **Strategy everywhere, with `RecyclerView` as the context that owns the frame budget**. `RecyclerView` itself knows how to: run the two-phase layout, drive scrolling and flinging, dispatch nested scrolling, and hand views to and from the `Recycler`. It knows nothing about *where* items go (`LayoutManager`), *what* they show (`Adapter`), *how* changes animate (`ItemAnimator`), or *what* is drawn between them (`ItemDecoration`).

The mandatory `ViewHolder` is the other key decision. Separate `onCreateViewHolder` and `onBindViewHolder` methods make creation-versus-binding explicit and make the fast path easy to review. The API cannot stop application code from inflating inside `onBindViewHolder`, but doing so is a visible contract violation rather than the default shape.

The cost of this decomposition is a much larger API surface and more required setup than `ListView` (which needed one `ArrayAdapter` line). That was judged worth it because the failure modes it removes are the ones that cause jank.

### 5 · 🏗️ How it works internally

**Collaborators and ownership:**

```mermaid
flowchart TD
    RV[RecyclerView] --> A[Adapter]
    RV --> LM[LayoutManager]
    RV --> IA[ItemAnimator]
    RV --> ID["ItemDecoration list"]
    RV --> R[Recycler]
    LM -->|asks for views by position| R
    R --> S["mAttachedScrap / mChangedScrap"]
    R --> C["mCachedViews"]
    R --> E[ViewCacheExtension]
    R --> P[RecycledViewPool]
    R -->|creates / binds via| A
    RV --> CH[ChildHelper]
    RV --> AH[AdapterHelper]
    RV --> GW[GapWorker]
```

- **`Adapter`** owns the data set and produces/binds holders. It notifies via `AdapterDataObserver`.
- **`AdapterHelper`** batches, reorders, splits, and postpones pending `notifyItem*` operations while translating positions between pre-layout and post-layout coordinates; it does not promise a mathematically minimal edit script.
- **`ChildHelper`** sits between `LayoutManager` and `RecyclerView.addView/removeView`, keeping "hidden" views (mid-animation) attached to the window but invisible to the `LayoutManager`'s index arithmetic.
- **`Recycler`** is the view supply. `LayoutManager` never inflates; it calls `recycler.getViewForPosition(i)`.
- **`GapWorker`** is a shared, per-thread prefetcher that fills idle time at the end of a frame.

**The three-step layout.** `dispatchLayout()` runs:

1. **`dispatchLayoutStep1` (pre-layout).** Processes pending adapter updates, and if predictive animations will run, lays out with the **old** item count and records an `ItemHolderInfo` (bounds) for every visible holder into `mViewInfoStore`.
2. **`dispatchLayoutStep2` (real layout).** Calls `mLayout.onLayoutChildren(recycler, state)` with the new data set. The `LayoutManager` typically starts with `detachAndScrapAttachedViews(recycler)` — moving all current children into `mAttachedScrap` — then re-requests each position it wants.
3. **`dispatchLayoutStep3` (post-layout).** Records the new bounds, diffs against the pre-layout info, and hands appear/disappear/persist/change triples to the `ItemAnimator`.

This two-coordinate-space design is what makes *predictive* animations possible: an item inserted at position 0 can animate in from off-screen because step 1 knew where the old position 0 was.

**`State`** carries the cross-step data: `itemCount`, `isPreLayout()`, `willRunPredictiveAnimations()`, and a `SparseArray` for `LayoutManager` scratch data.

### 6 · ⚠️ Caveats & gotchas
- Attaching a click listener inside `onBindViewHolder` allocates a new lambda per bind and captures a **stale position**. Attach once in the holder's `init` and read `bindingAdapterPosition` at click time.
- `bindingAdapterPosition` returns `NO_POSITION` (-1) between a `notifyItem*` call and the next layout pass. Every use must guard for it.
- With `ConcatAdapter`, `bindingAdapterPosition` is the position within the *child* adapter and `absoluteAdapterPosition` is within the concatenation. Mixing them up produces off-by-N bugs that only appear when a header is present.
- Setting a `LayoutManager` after the `Adapter` is fine, but omitting it leaves the list empty and logs `E/RecyclerView: No layout manager attached; skipping layout`.
- A full `notifyItemChanged(position)` may trigger `DefaultItemAnimator`'s change path and visible cross-fade during scrolling. A meaningful non-null payload lets the animator reuse the holder and supports a partial bind.
- Calling `notifyDataSetChanged()` invalidates attached and cached holders and forces visible content to rebind. `mCachedViews` is cleared immediately when the adapter lacks stable IDs; with stable IDs, invalid cached holders may remain for ID-based reuse, but still require validation/rebinding.
- A `ViewHolder` must not hold a reference to the `Adapter`'s data list; it holds views. Data lives in the adapter.
- An adapter holds a reference to every `RecyclerView` it is attached to. If a Fragment keeps the adapter in a field, the old view tree stays in memory while the Fragment is on the back stack. Create the adapter in `onViewCreated`, or set `recyclerView.adapter = null` in `onDestroyView`.
- **The list jumps to the top after a rotation.** RecyclerView restores its scroll position at the first layout. If your data arrives a moment later, that first layout is empty and the position is lost. Set `adapter.stateRestorationPolicy = PREVENT_WHEN_EMPTY`, and it waits until there is at least one item.

### 7 · 🧠 Misconceptions
- **"`RecyclerView.Adapter` is the GoF Adapter pattern."** It is not. It does not convert one interface into another expected interface; it is a **Factory Method** (`onCreateViewHolder`) plus a data source (`getItemCount`/`getItemViewType`/`getItemId`) plus a binder (`onBindViewHolder`).
- **"`onCreateViewHolder` is called once per item."** It is called once per *holder that could not be supplied from any cache* — typically screen-count + a few per view type, no matter how many items exist.
- **"RecyclerView recycles views."** It recycles **`ViewHolder`s**. The distinction matters: the holder carries the flags (`FLAG_BOUND`, `FLAG_INVALID`, `FLAG_UPDATE`) that decide whether a rebind is required.
- **"`LayoutManager` only positions views."** It also decides *which* positions exist on screen, drives scrolling (`scrollVerticallyBy`), owns scroll-state saving, and supplies prefetch hints.
- **"RecyclerView replaced ListView because it is faster."** It is not intrinsically faster at drawing. It is faster in practice because its API makes the slow patterns hard to write.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Every collaborator is replaceable, so a custom layout or animation does not fork the widget. | Setup requires 4+ objects; the "show a list of strings" case is far more code than `ArrayAdapter`. |
| Mandatory `ViewHolder` structurally prevents per-bind `findViewById`. | Nothing enforces *idempotent* binding — the remaining foot-gun. |
| Granular `notifyItem*` + predictive animations preserve scroll position and give free animations. | The pre-layout/post-layout coordinate split is genuinely hard to reason about when writing a custom `LayoutManager`. |
| Multi-tier caching plus a shareable pool makes nested and cross-screen reuse possible. | Four caches with different keys and rebind semantics is a real source of "why did/didn't it rebind?" confusion. |
| `androidx` library, so fixes ship independent of the platform. | An extra dependency, and behaviour differs subtly between library versions. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Any scrolling collection of repeated items | `RecyclerView` + `ListAdapter` | `ListView`, `GridView` |
| Fewer than ~10 fixed, non-repeating rows | `LinearLayout` inside a `NestedScrollView` | `RecyclerView` (setup cost exceeds the benefit) |
| Header/footer around a list | `ConcatAdapter` | multiple view types, or `RecyclerView` in a `ScrollView` |
| Paged/remote data | Paging 3 `PagingDataAdapter` | manual scroll-listener pagination |
| Swipeable full-screen pages | `ViewPager2` | a horizontal `RecyclerView` + `PagerSnapHelper` you wire yourself |
| New Compose screen | `LazyColumn` / `LazyVerticalGrid` | `RecyclerView` inside a `ComposeView` |

### 10 · 🔍 How to observe it
- **Perfetto / system trace** shows RecyclerView slices including `RV OnLayout`, `RV Scroll`, `RV Prefetch`, and `RV Nested Prefetch`. Current RecyclerView source names create/bind slices dynamically as `RV onCreateViewHolder type=0x…` and `RV onBindViewHolder type=0x…`.
- Count `onCreateViewHolder` calls in a debug build. On a steady scroll they should plateau at roughly (visible items + cache + prefetch) per view type.
- `recyclerView.recycledViewPool.getRecycledViewCount(viewType)` reports live pool occupancy per type.
- In RecyclerView 1.4.0/current, debug-only startup code can call `RecyclerView.setDebugAssertionsEnabled(true)` for additional consistency checks; it can affect performance/stability and is not a substitute for tracing.
- **Layout Inspector** on a running list shows exactly how many item views are attached — more than screenful + a few means recycling is not happening.
- Add a counter in `onBindViewHolder`; binds for items that never left the screen indicate redundant `notifyDataSetChanged()` calls.

### 11 · 📚 References
- <https://developer.android.com/develop/ui/views/layout/recyclerview>
- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView>
- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Adapter>
- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.LayoutManager>
- <https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:recyclerview/recyclerview/src/main/java/androidx/recyclerview/widget/RecyclerView.java>

---

## The four-level view cache

### 1 · In one line
When RecyclerView needs a row it looks in several places, from "exactly this row, still filled in" to "any row of the right kind". Only if all of them are empty does it create a new one.

### 2 · The problem it solves
Scroll down one row and back up again. The row that left is wanted again at once, with the same content. Filling it a second time would be wasted work. Now scroll down a hundred rows. The rows that left will come back for *different* items, and there it is enough to have an empty form of the right kind.

So there are two different wishes, and one store cannot serve both:

- "Give me *position 7* again, just as it was." Kept with its content, found by position. Small, because the content may include large images.
- "Give me *any product row*." Content does not matter, found by kind of row (**view type**).

RecyclerView has four levels:

1. **Scrap:** rows taken off for an instant during a layout and put straight back.
2. **`mCachedViews`:** the last couple of rows to leave the screen (2 by default), still filled in.
3. **`ViewCacheExtension`:** a hook for apps with special needs. Almost nobody uses it.
4. **`RecycledViewPool`:** up to 5 rows of each view type, to be filled again. Several lists can share one pool.

### 3 · Example
This is the star bug again, in a list of orders. Notice *when* it shows. Scroll back one row and everything is right, because that row came from level 2. Scroll far and it goes wrong, because the row came from level 4. A bug that appears only after a long scroll is almost always this one.

```kotlin
// The bug this cache design produces, and its fix.

// ❌ Broken: bind() only sets the badge when the item has one. A holder that comes from
//    mCachedViews still shows its own old item (fine), but a holder from the POOL was last
//    used by some other item, perhaps a refund, and still shows that badge.
fun bindBroken(order: Order) {
    binding.title.text = order.title
    if (order.isRefund) {
        binding.badge.isVisible = true
        binding.badge.text = "REFUND"
    }
    // no else -> the recycled holder's stale badge survives
}

// ✅ Fixed: idempotent. Every mutable property is assigned unconditionally on every bind.
fun bind(order: Order) {
    binding.title.text = order.title
    binding.badge.isVisible = order.isRefund
    binding.badge.text = if (order.isRefund) "REFUND" else ""
    binding.root.alpha = 1f                    // reset anything an animation may have changed
    binding.checkbox.setOnCheckedChangeListener(null)   // detach before setting state...
    binding.checkbox.isChecked = order.isSelected       // ...so the listener does not fire
    binding.checkbox.setOnCheckedChangeListener { _, checked -> onToggle(order.id, checked) }
}
```

### 4 · Why it was designed this way
The two keys are the whole design:

- **Position/ID-keyed, data-intact** (scrap and `mCachedViews`): a valid bound holder can skip `onBindViewHolder`. Update/invalid/unbound flags still force binding.
- **Type-keyed, binding metadata reset** (`RecycledViewPool`): "this is a compatible container" → inflation is saved and binding is redone. RecyclerView resets holder flags/positions, not every property in the item view, so an idempotent bind must overwrite stale visual state. The type-only key makes the pool shareable across RecyclerViews.

`mCachedViews` is small by default (**2**) because a cached holder retains its entire view tree *and* its bound data (bitmaps, strings, drawables). It is a memory-for-CPU trade, and 2 was chosen as the point where the trade is nearly always positive.

### 5 · 🏗️ How it works internally

`Recycler.tryGetViewHolderForPositionByDeadline(position, dryRun, deadlineNs)` searches in this exact order:

| # | Source | Key | Binding before use | When it hits |
|---|---|---|---|---|
| 0 | `mChangedScrap` | position, then stable `itemId` in pre-layout | Usually skipped for an already-bound pre-layout holder; flags decide | Pre-layout only |
| 1 | `mAttachedScrap` | position | Skipped only when the holder remains valid and bound | During a layout pass after detach-and-scrap |
| 2 | hidden views (`ChildHelper`) | position | Flags decide after the hidden child is detached and scrapped | Views hidden from LayoutManager bookkeeping |
| 3 | `mCachedViews` | position | Normally skipped for a valid bound hit; update/invalid flags force it | Recently scrolled off screen |
| 4 | stable-ID lookup in scrap/cache | `itemId` + `viewType` | Flags decide | Position lookup missed and stable IDs are enabled |
| 5 | `ViewCacheExtension` | app-defined | RecyclerView may bind the returned holder if necessary | Only if one is installed |
| 6 | `RecycledViewPool` | `viewType` | **Yes** before the holder is returned for layout | Everything else |
| 7 | `Adapter.createViewHolder` | — | **Yes** | Pool empty for this type |

After the search, the holder is bound if `holder.isBound()` is false, or `holder.needsUpdate()`, or `holder.isInvalid()`.

**`mCachedViews` details.** Requested default capacity `DEFAULT_CACHE_SIZE = 2`, changed with `setItemViewCacheSize(int)`. The *effective* limit is larger than what you request: `updateViewCacheSize()` adds the layout manager's observed prefetch count, so prefetched holders do not evict genuinely-cached ones. Eviction moves the oldest eligible entry to the pool. Position hits are validated against offset position/type and holder flags before use.

**`RecycledViewPool` details.** Internally a `SparseArray<ScrapData>`, one entry per `viewType`, each holding an `ArrayList<ViewHolder>` capped at `DEFAULT_MAX_SCRAP = 5` (per type, changeable with `setMaxRecycledViews(viewType, max)`). Each `ScrapData` also tracks running-average create and bind times; `GapWorker` uses them for deadline-bound work (immediate tasks bypass the deadline). Holders entering the pool go through `holder.resetInternal()`, so a pool hit is rebound before use.

**What blocks recycling.** `recycleViewHolderInternal()` normally cannot recycle a holder when:

- `holder.isRecyclable()` is false (`setIsRecyclable(false)` was called and not balanced), or
- `holder.itemView.hasTransientState()` is true — commonly because an animation or widget-specific transient operation is active.

For transient state, `Adapter.onFailedToRecycleView()` can explicitly opt into recycling. Otherwise a running item animation commonly excludes the holder until the state clears, which can make creation spike.

**`notifyDataSetChanged()`** calls `markKnownViewsInvalid()`, setting `FLAG_INVALID | FLAG_UPDATE` on attached and cached holders. If the adapter does **not** have stable IDs, `recycleAndClearCachedViews()` then empties `mCachedViews` into the pool. With stable IDs the invalid cached holders may remain available for ID-based matching, but invalid/update flags still require rebinding.

#### Step-by-Step Dry Run: 4-Level Cache Lookup (`Scrap` → `Cache` → `ViewCacheExtension` → `RecycledViewPool` → `onCreateViewHolder`)

**Illustrative trace:** vertical `LinearLayoutManager`, ~8 rows visible (`positions 0..7`), requested cache size 2 (`mCachedViews` max = 2), single `viewType = 0`, no updates or stable IDs, and prefetch ignored so the tier transitions are visible:

| Step & User Action | `mAttachedScrap` (during layout) | `mCachedViews` (max 2, pos-keyed) | `RecycledViewPool` (max 5, type-keyed) | Tier Hit for Incoming Position | `onCreateViewHolder`? | `onBindViewHolder`? |
|---|---|---|---|---|---|---|
| **1. Initial layout (`pos 0..7`)** | Empty | Empty | Empty | Tier 0–6 miss → **Tier 7 (`createViewHolder`)** | ✅ ×8 (`VH@0..VH@7`) | ✅ ×8 (`FLAG_BOUND` set) |
| **2. Re-layout in place (e.g., child resize)** | `VH@0..VH@7` detached into `mAttachedScrap` | Empty | Empty | **Tier 1 (`mAttachedScrap`)** hits `pos 0..7` | ❌ | **❌ — skipped** (valid & bound) |
| **3. Scroll down 1 row (`pos 0` exits, `pos 8` enters)** | Empty | `[pos 0: VH@0]` (1/2 full) | Empty | Misses Scrap, Cache, Extension, Pool → **Tier 7 (`createViewHolder`)** | ✅ ×1 (`VH@8`) | ✅ ×1 (binds `pos 8`) |
| **4. Scroll back up 1 row (`pos 8` exits, `pos 0` returns)** | Empty | `[pos 8: VH@8]` (`VH@0` reclaimed!) | Empty | **Tier 3 (`mCachedViews`)** exact hit on `pos 0` (`VH@0`) | ❌ | **❌ — skipped** (`VH@0` still valid & bound to `pos 0`) |
| **5. Scroll down 4 rows, one after another (`pos 8, 9, 10, 11` enter; `pos 0, 1, 2, 3` exit)** | Empty | Holds the newest 2 off-screen: `[pos 2: VH@2, pos 3: VH@3]` | `VH@0` goes in when `pos 2` leaves, and is taken out again for `pos 11`. `VH@1` goes in last: `[type 0: VH@1]` | `pos 8`: **Tier 3 (`mCachedViews`)** hit (`VH@8`); `pos 9` and `pos 10`: the pool is still empty, so **Tier 7** creates `VH@9` and `VH@10`; `pos 11`: **Tier 6 (`RecycledViewPool`)** hit `VH@0` | ✅ ×2 (`VH@9`, `VH@10`) | `pos 8`: ❌; `pos 9, 10, 11`: ✅ ×3 (a pool hit has `FLAG_BOUND` cleared, so it **must rebind**) |
| **6. `notifyDataSetChanged()` called** | All attached marked `FLAG_INVALID \| FLAG_UPDATE` | Flushed into `RecycledViewPool` (no stable IDs) | Holds up to 5 flushed holders (`max = 5` per type; overflow holders are dropped!) | 5 visible rows pull from **Tier 6 (`RecycledViewPool`)**; remaining 3 fall through to **Tier 7 (`createViewHolder`)** | ✅ ×3 (pool overflowed at 5; 5 reused, 3 re-created!) | ✅ ×8 (every visible row rebinds) |

Count the holders after step 5: `VH@0` to `VH@10`, eleven in all, eight on the screen, two cached, one in the pool. From here, scrolling on in the same direction creates **no more**: every row that leaves pushes one into the pool, and every row that enters takes one out. That is the plateau you look for when you count `onCreateViewHolder` calls.

#### Sharing a pool between lists

A page with twenty horizontal rows of products has twenty inner lists. Each has its own pool, so each creates its own rows. They can share one.

```kotlin
// Sharing the pool across nested carousels. The shared pool is what matters. Returning
// children on detach makes rows of an off-screen carousel available to others at once.
class CarouselRowViewHolder(
    private val binding: ItemCarouselBinding,
    sharedPool: RecyclerView.RecycledViewPool,
) : RecyclerView.ViewHolder(binding.root) {

    init {
        binding.innerList.apply {
            layoutManager = LinearLayoutManager(context, RecyclerView.HORIZONTAL, false).apply {
                initialPrefetchItemCount = 4          // prefetch inner items with the outer row
                recycleChildrenOnDetach = true        // return attached inner children on detach
            }
            setRecycledViewPool(sharedPool)
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- A valid bound holder returned from `mCachedViews` is normally not rebound. Update/invalid flags can force a bind, so code must not rely on either outcome to repair ad-hoc view state.
- Increasing `setItemViewCacheSize` retains fully-bound holders — including their bitmaps. On an image-heavy list a cache size of 20 is a real memory regression.
- For nested carousels, `recycleChildrenOnDetach = true` returns attached inner children promptly when the inner list detaches. Ordinary recycling can still populate a shared pool without it, but detached outer rows otherwise retain their inner children instead of making them immediately shareable.
- Shared pools require each numeric view type to mean a compatible holder/layout across participating adapters. Reusing `viewType = 0` for incompatible layouts can hand an adapter the wrong holder.
- `setIsRecyclable(false)` must be balanced with `setIsRecyclable(true)`. The call is reference-counted; an unbalanced `false` permanently removes that holder from reuse.
- Item views with a running `ViewPropertyAnimator` have transient state and cannot be recycled. Cancel animations in `onViewDetachedFromWindow`/`onViewRecycled`.
- `ViewCacheExtension` must return a view with a valid `ViewHolder`; RecyclerView documents that it may bind the returned view when necessary. The extension must not attach the view itself or bypass holder invariants.

### 7 · 🧠 Misconceptions
- **"Cached and pooled are the same thing."** They differ: a valid cache hit is position-keyed and normally keeps its binding; a pool hit is type-keyed, reset, and rebound before use.
- **"The pool is checked first because it's biggest."** It is checked **last**. It is the fallback when no position-keyed tier can supply the view.
- **"`mCachedViews` holds 2 views total."** It holds 2 *per `RecyclerView`* by default, plus extra slots reserved for prefetch — and each entry retains an entire bound view tree.
- **"`setHasStableIds(true)` prevents rebinding."** It adds an ID-keyed lookup and improves identity across structural/full-refresh changes; invalid or updated holders still rebind, and pool hits rebind.
- **"If `onBindViewHolder` isn't called, RecyclerView is broken."** Not being called is the *optimisation*. The bug is your code assuming it always runs.
- **"Bigger caches are always better."** Cached holders retain bitmaps and are never rebound; a large cache trades memory for a fast path that only helps oscillating scrolls.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Small back-and-forth scrolls can cost **zero** binds when valid holders remain cached. | Four tiers with different keys and flag-dependent binding is genuinely hard to teach. |
| Pool sharing eliminates repeated inflation across nested carousels and even across screens. | Shared numeric view types must represent compatible holders; detach policy affects when nested children reach the pool. |
| Per-type create/bind timing averages let the prefetcher make budget-aware decisions. | Those averages are internal; you cannot query them directly. |
| Inflation — the expensive part — is preserved even when data must be re-bound. | Cached holders retain their bitmaps: memory grows with `setItemViewCacheSize`. |
| Transient-state and `isRecyclable` guards prevent recycling a view mid-animation. | The same guards silently disable recycling entirely when animations are not cancelled. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Repeat back-scrolls show avoidable binds | raise `setItemViewCacheSize` modestly, then remeasure memory/binds | blindly raising the pool size |
| Nested horizontal carousels of the same row type | shared `RecycledViewPool` + `recycleChildrenOnDetach = true` | per-carousel pools |
| Many rows of one type in a long list | `setMaxRecycledViews(type, n)` above the default 5 | increasing the item view cache |
| Image-heavy rows | keep the cache small; cancel loads in `onViewRecycled` | a large item view cache |
| Row content changed but item identity did not | `notifyItemChanged(pos, payload)` | `notifyDataSetChanged()` |
| A view that must never be recreated (e.g. a live video surface) | `ViewCacheExtension` (rare, and you own the binding) | `setIsRecyclable(false)` forever |
| Everything else | leave the defaults alone and measure first | speculative cache tuning |

### 10 · 🔍 How to observe it
- Log in `onCreateViewHolder` and `onBindViewHolder` with the position and `viewType`. The **pattern** is diagnostic: creates that never plateau = recycling is blocked; binds on scroll-back = pool path; no binds on scroll-back = cache path.
- `recyclerView.recycledViewPool.getRecycledViewCount(viewType)` before and after a scroll shows whether the pool is actually filling — the fastest way to prove a shared-pool misconfiguration.
- **Perfetto**: continuous `RV onCreateViewHolder type=0x…` slices during a steady scroll mean holder creation is not plateauing (often because recycling is blocked).
- Layout Inspector: attached child count far above screenful confirms the same thing from the other direction.
- Temporarily override `onViewRecycled` to log; a holder that never arrives there is being blocked by `hasTransientState()` or `isRecyclable == false`.

### 11 · 📚 References
- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.Recycler>
- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.RecycledViewPool>
- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.ViewCacheExtension>
- <https://developer.android.com/develop/ui/views/layout/recyclerview-custom>
- <https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:recyclerview/recyclerview/src/main/java/androidx/recyclerview/widget/RecyclerView.java>

---

## `DiffUtil` & `ListAdapter`

### 1 · In one line
`DiffUtil` compares an old list with a new one and works out what was added, removed, moved or changed. `ListAdapter` does this for you in the background and updates the screen.

### 2 · The problem it solves
Your order list refreshes. One order of 50 changed from "Packed" to "Shipped". You have two ways to tell RecyclerView:

- **`notifyDataSetChanged()`**, "everything may be different". It is always correct, but every visible row is filled again, nothing is animated (unless the adapter has stable IDs), and the whole list may flicker.
- **`notifyItemChanged(17)`**, "only this one". It is exact, but you have to work out the numbers yourself. One mistake, and the app crashes later with `Inconsistency detected. Invalid item position`, in code that is not yours.

`DiffUtil` works out the numbers. You hand over the new list and answer two questions about any pair of items: *is it the same order?* and *does it look the same?*

### 3 · Example
Two updates that silently do nothing, then the one that works. The reason is the same in both: `DiffUtil` compares *old* with *new*, and if you change the old object itself, there is no old left to compare with. The second block is the comparison object.

```kotlin
// ❌ Broken #1: mutating the item instance. Old and new snapshots reference the SAME object.
data class MutableShipment(val id: String, var status: String)   // ← 'var' is the smell

fun markShippedBroken(
    adapter: ListAdapter<MutableShipment, *>,
    orderId: String,
) {
    val updated = adapter.currentList.toMutableList() // new List, SAME element objects
    updated.first { it.id == orderId }.status = "SHIPPED"
    adapter.submitList(updated)
    // areContentsTheSame(old[i], new[i]) -> old[i] === new[i] -> true -> nothing dispatched.
}

// Immutable production model used below.
data class Shipment(
    val id: String,
    val status: String,
    val createdAtEpochMillis: Long,
)

// ❌ Broken #2: submitting the same list instance. AsyncListDiffer short-circuits on identity.
// Assume `shipments` was submitted previously and retained by the caller.
fun refreshBroken(
    adapter: ListAdapter<Shipment, *>,
    shipments: MutableList<Shipment>,
) {
    shipments.sortBy { it.createdAtEpochMillis } // mutates the list the adapter already holds
    adapter.submitList(shipments)            // newList === currentList -> no diff at all
}

// ✅ Fixed: immutable items, a genuinely new list, new element instances for changed rows.
fun markShipped(
    adapter: ListAdapter<Shipment, *>,
    orderId: String,
) {
    val updated = adapter.currentList.map { order ->
        if (order.id == orderId) order.copy(status = "SHIPPED") else order
    }
    adapter.submitList(updated)
    // areItemsTheSame(id == id) -> true
    // areContentsTheSame("PENDING" != "SHIPPED") -> false
    // getChangePayload -> PAYLOAD_STATUS -> notifyItemChanged(i, PAYLOAD_STATUS) -> partial bind
}
```

```kotlin
private const val PAYLOAD_STATUS = "status"

object ShipmentDiff : DiffUtil.ItemCallback<Shipment>() {

    // Identity: the durable key, never the content, never the position.
    override fun areItemsTheSame(oldItem: Shipment, newItem: Shipment): Boolean =
        oldItem.id == newItem.id

    // Visual equality. Safe here ONLY because Shipment is a data class of value types.
    // If Shipment held a lambda or a non-data class, `==` would be identity and always false.
    override fun areContentsTheSame(oldItem: Shipment, newItem: Shipment): Boolean =
        oldItem == newItem

    override fun getChangePayload(oldItem: Shipment, newItem: Shipment): Any? = when {
        oldItem.copy(status = newItem.status) == newItem -> PAYLOAD_STATUS
        else -> null                    // null = full rebind, which is the safe default
    }
}

// Custom executor when diffing large lists, so the default shared background thread
// is not monopolised by one screen.
private val differConfig = AsyncDifferConfig.Builder(ShipmentDiff)
    .setBackgroundThreadExecutor(Dispatchers.Default.asExecutor())
    .build()

abstract class ShipmentAdapter<VH : RecyclerView.ViewHolder> :
    ListAdapter<Shipment, VH>(differConfig)
```

### 4 · Why it was designed this way
Myers' algorithm finds the shortest edit script between two sequences in **O(N + D²)** time, where N is the total length and D is the length of the edit script, using O(N) space. That complexity profile is the reason it was chosen: for the common case where a list changes a little (D is small), it is close to linear. For the pathological case where everything changed, D approaches N and the cost approaches O(N²) — which is why diffing must not run on the main thread.

Move detection is optional (`calculateDiff(cb, detectMoves = true)`) because it adds an O(MN) pass over the M added and N removed items.

The three-callback split exists because the questions are genuinely different:

| Callback | Question | Consequence of a wrong answer |
|---|---|---|
| `areItemsTheSame` | "Are these the same *entity*?" | Wrong → items are removed+inserted instead of updated; animations look like the list churned. |
| `areContentsTheSame` | "Does it *look* identical?" | Wrong (always true) → updates never show. Wrong (always false) → everything rebinds. |
| `getChangePayload` | "*What* changed?" | Returning `null` → full rebind and a cross-fade instead of a partial update. |

`ListAdapter` wraps `AsyncListDiffer`, which owns the snapshot discipline: it captures the old and new list references, runs the diff on a background executor, and posts the result back — but only if no newer `submitList` has superseded it.

### 5 · 🏗️ How it works internally

`submitList(newList)` in `AsyncListDiffer`:

1. Increments a generation counter. Any in-flight diff whose generation no longer matches is discarded on completion — this is what makes rapid successive submissions safe.
2. **Short-circuits if `newList === currentList`** (the same object identity). No diff runs, no updates dispatch, the commit callback fires immediately.
3. Handles the trivial cases directly: null → list is `notifyItemRangeInserted`; list → null is `notifyItemRangeRemoved`.
4. Otherwise posts to the background executor: `DiffUtil.calculateDiff(callback)` builds a `DiffResult` holding the edit script plus a status array.
5. Posts back to the main thread and calls `diffResult.dispatchUpdatesTo(adapterListUpdateCallback)`, which turns the script into `notifyItemRangeInserted/Removed/Moved/Changed` calls — the `Changed` calls carrying whatever `getChangePayload` returned.

`currentList` returns an **unmodifiable** view of the last submitted list. `getItem(position)` reads from it. Because the differ swaps `currentList` on the main thread at dispatch time, `getItem` is always consistent with what the adapter has told `RecyclerView`.

**Why in-place mutation breaks it.** The diff compares the *old snapshot reference* with the *new list reference*. If both contain the **same object instance** and you mutated that instance, then `areContentsTheSame(old[i], new[i])` compares an object with itself: always equal, so no update is dispatched, and the row on screen keeps whatever it was last bound with.

### 6 · ⚠️ Caveats & gotchas
- `submitList(sameInstance)` is a **no-op**. If you keep your own mutable list, submit it, sort it and submit it again, nothing happens. (`currentList` itself is unmodifiable; trying to sort it throws.)
- `currentList` is unmodifiable; `toMutableList()` gives a new list but **the same element objects**. Only `copy()` on the changed elements makes the diff work.
- `areContentsTheSame` using `==` on a class that is not a `data class` (or holds a lambda, a `Bitmap`, or a `Flow`) falls back to identity and returns `false` for every item — a full rebind disguised as a diff.
- `getItemCount()` reflects `currentList`, which changes **after** the background diff completes. Code that submits a list and immediately reads `itemCount` sees the old value; use the `submitList(list, commitCallback)` overload.
- Diffing a 10,000-item list where everything changed is O(N²)-ish and will visibly lag behind user input even on a background thread. That is Paging 3's domain.
- `detectMoves = true` (used by `AsyncListDiffer`/`ListAdapter`) adds an O(MN) pass over additions and removals; for very large, pre-sorted lists, a custom differ that disables move detection can be cheaper.
- `ItemTouchHelper` drag-and-drop fights `ListAdapter`: the helper moves views immediately while the differ dispatches asynchronously. Update your source list on drop and submit once, or suppress the differ during the drag.
- A `ViewHolder` click listener that captured `getItem(position)` at bind time holds a stale item after a diff. Capture the id, re-read at click time.

### 7 · 🧠 Misconceptions
- **"`DiffUtil` needs stable ids."** It needs `areItemsTheSame`. Stable ids are a separate, `RecyclerView`-level mechanism.
- **"`areItemsTheSame` should compare contents."** No — that is `areContentsTheSame`'s job. Comparing contents in `areItemsTheSame` turns every edit into a remove+insert.
- **"`ListAdapter` diffs on the main thread."** It diffs on a background executor and only *dispatches* on the main thread.
- **"Myers is O(N)."** It is O(N + D²) time / O(N) space, degrading toward quadratic as the edit script grows. It is fast because real lists change little, not because the algorithm is linear.
- **"`data class` equality is always right for `areContentsTheSame`."** Only if every property is a value type that affects rendering. A `timestamp` field that changes every second makes every item unequal; a lambda property makes every item unequal forever.
- **"If the row didn't update, `DiffUtil` is buggy."** In practice it is always one of: same list instance, same element instance, or `areContentsTheSame` returning `true` for a real change.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Correct granular updates without hand-written index bookkeeping. | Requires a discipline (immutable items, new lists) the type system does not enforce. |
| Diff runs off the main thread; only dispatch touches the UI thread. | Large or fully-changed lists still cost O(N²)-ish work and lag behind input. |
| Free insert/remove/move animations, and scroll position is preserved. | Move detection adds O(MN) work over added and removed items. |
| Payload support gives partial binds and removes update flicker. | `getChangePayload` is easy to get subtly wrong, and a wrong answer means no update. |
| Generation counting makes rapid successive submissions safe. | Rapid submissions also mean the UI may be one generation behind what you just set. |
| `AsyncDifferConfig` lets you control the executor. | Default shared executor is per-process, so several busy lists contend. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| Any list backed by an in-memory collection | `ListAdapter` + `DiffUtil.ItemCallback` | `RecyclerView.Adapter` + `notifyDataSetChanged()` |
| Need diffing on a non-`ListAdapter` adapter | `AsyncListDiffer` directly | `DiffUtil.calculateDiff` on the main thread |
| Paged/remote data, unbounded size | Paging 3 `PagingDataAdapter` (diffs internally) | `ListAdapter` over an ever-growing list |
| Single field ticking frequently | `getChangePayload` + 3-arg bind | full-item equality |
| Data classes with a volatile field (e.g. `lastSeenAt`) | exclude it from `areContentsTheSame` | plain `==` |
| Drag-and-drop reordering | update the source list on drop, then `submitList` once | per-`onMove` `submitList` calls |
| Compose list | `LazyColumn` with a stable `key` | any of the above |

### 10 · 🔍 How to observe it
- Use the `submitList(list, commitCallback)` overload and log in the callback — it fires once the submission has been handled. It does not prove that a diff ran: for the same list instance, or to and from null, it fires without one.
- Log inside `areItemsTheSame`/`areContentsTheSame`. Zero invocations means the identity short-circuit fired (same list instance). Invocations with `areContentsTheSame == true` for a row you changed means in-place mutation.
- **Perfetto**: the diff appears on the differ's background executor; `dispatchUpdatesTo` and resulting `RV onBindViewHolder type=0x…` slices appear on the main thread.
- Enable `DefaultItemAnimator` briefly: correct diffs produce clean insert/remove/move animations. A "whole list flashes" animation means `areItemsTheSame` is comparing contents.
- Macrobenchmark the update path (`FrameTimingMetric` around a data refresh) to catch a regression from `notifyDataSetChanged()` sneaking back in.

### 11 · 📚 References
- <https://developer.android.com/reference/androidx/recyclerview/widget/DiffUtil>
- <https://developer.android.com/reference/androidx/recyclerview/widget/ListAdapter>
- <https://developer.android.com/reference/androidx/recyclerview/widget/AsyncListDiffer>

---

## RecyclerView performance

### 1 · In one line
A list stutters when too much happens between two frames. Usually it is one of these: creating rows while scrolling, slow filling, filling too many rows, or a list that has been told to be endlessly tall.

### 2 · The problem it solves
At 60 Hz there are 16.7 ms for a frame, and at 120 Hz 8.3 ms. While the user scrolls, that time has to cover placing the new row, creating it if none can be reused, filling it, measuring it, drawing, and everything else your app is doing. One layout that takes 12 ms to inflate is enough for a visible stutter, just when the finger is on the screen.

There are only two remedies. **Do less:** fill only the part that changed, reuse more, prepare text and dates beforehand. Or **do it earlier:** RecyclerView already uses the spare time at the end of one frame to prepare the rows for the next, and calls it **prefetch**.

### 3 · Example
A "like" counter that changes often should not reload the author's picture. The **payload** says "only the likes changed". Then the settings for a busy list, and finally the most expensive mistake of all: a list inside a scrolling page, with the correct structure below it.

```kotlin
// Payload-based partial bind: a like-count tick must not re-decode the avatar.
private const val PAYLOAD_LIKES = "likes"

class PostAdapter : ListAdapter<Post, PostViewHolder>(PostDiff) {

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int) = PostViewHolder(
        ItemPostBinding.inflate(LayoutInflater.from(parent.context), parent, false),
    )

    override fun onBindViewHolder(holder: PostViewHolder, position: Int) =
        holder.bindFull(getItem(position))                    // full bind: images, text, state

    override fun onBindViewHolder(
        holder: PostViewHolder,
        position: Int,
        payloads: MutableList<Any>,
    ) {
        if (payloads.isEmpty()) {
            super.onBindViewHolder(holder, position, payloads)  // delegates to the 2-arg form
            return
        }
        // Handle only the payloads this adapter understands; otherwise fall back to a full bind.
        if (payloads.all { it == PAYLOAD_LIKES }) {
            holder.bindLikeCount(getItem(position).likeCount)
        } else {
            super.onBindViewHolder(holder, position, payloads)
        }
    }
}

object PostDiff : DiffUtil.ItemCallback<Post>() {
    override fun areItemsTheSame(oldItem: Post, newItem: Post) = oldItem.id == newItem.id
    override fun areContentsTheSame(oldItem: Post, newItem: Post) = oldItem == newItem

    // Returning a non-null payload here makes DiffUtil dispatch a partial change AND makes
    // ItemAnimator reuse the holder instead of cross-fading -> no flicker.
    override fun getChangePayload(oldItem: Post, newItem: Post): Any? =
        if (oldItem.copy(likeCount = newItem.likeCount) == newItem) PAYLOAD_LIKES else null
}
```

```kotlin
// Configuring a list for a heavy feed.
recyclerView.apply {
    layoutManager = LinearLayoutManager(context)
    adapter = postAdapter

    // Safe ONLY because this RecyclerView's height is match_parent, independent of content.
    setHasFixedSize(true)

    // Keep the default cache until a trace proves repeat binds are material.
    // Any larger value must be justified against retained row/image memory.

    // Live-updating rows (prices, timers) flicker with the default change animation.
    itemAnimator = DefaultItemAnimator().apply { supportsChangeAnimations = false }
}
```

```xml
<!-- ❌ 🔴 The classic anti-pattern: UNSPECIFIED height means every item is laid out at once. -->
<androidx.core.widget.NestedScrollView
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <LinearLayout android:orientation="vertical" ...>
        <include layout="@layout/profile_header" />
        <androidx.recyclerview.widget.RecyclerView
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:nestedScrollingEnabled="false" />   <!-- hides the symptom, keeps the cost -->
    </LinearLayout>
</androidx.core.widget.NestedScrollView>
```

```kotlin
// ✅ Fix: one RecyclerView, header supplied by a ConcatAdapter. Recycling works again.
recyclerView.layoutManager = LinearLayoutManager(this)
recyclerView.adapter = ConcatAdapter(ProfileHeaderAdapter(profile), postAdapter)
```

### 4 · Why it was designed this way
`GapWorker` is the most interesting piece. Its premise: after a scroll frame's traversal finishes, there is usually **leftover time** before the next vsync — and the app knows which items are about to become visible. So RecyclerView posts a `Runnable` that, before the deadline, creates and binds the *next* holders and parks them in the cache/pool. When those items actually scroll in, the work is already done.

The pool tracks running-average create and bind times per view type so deadline-bound prefetch can avoid work unlikely to fit before `deadlineNs`. This is not a no-jank guarantee: tasks marked "immediate" (needed for the next frame) are passed `FOREVER_NS` and may perform create/bind work even when it exceeds the remaining gap.

Payloads exist for a different reason: a "like count changed" update should not re-decode an avatar. Passing a payload both skips the full bind *and* tells `ItemAnimator` to reuse the same holder instead of cross-fading two — which is why payloads also eliminate the update flicker.

### 5 · 🏗️ How it works internally

- **Payloads.** `notifyItemChanged(position, payload)` adds the payload to the holder's payload list. `RecyclerView` then calls the 3-arg `onBindViewHolder(holder, position, payloads)`; the base implementation ignores payloads and delegates to the 2-arg form, so you must override the 3-arg version. Separately, `ItemAnimator.canReuseUpdatedViewHolder(holder, payloads)` returns `true` when the payload list is non-empty, so the animator updates the existing view in place instead of running a change animation between an old and a new holder.
- **`setHasStableIds(true)`.** Makes `Recycler` fall back to an `itemId`-keyed lookup in `mAttachedScrap` and `mCachedViews` when the position lookup misses. It lets `DefaultItemAnimator` recognise moves across a `notifyDataSetChanged`. It requires `getItemId()` to return a value that is unique **and** stable for the item's lifetime — `position.toLong()` is the classic wrong answer and is strictly worse than no stable ids.
- **`getItemViewType`.** The pool's key. Too many types fragments the pool (each type has its own 5-slot bucket); too few forces conditional binding that is harder to keep idempotent.
- **`setHasFixedSize(true)`.** Tells `RecyclerView` that adapter content changes cannot change the RecyclerView's own bounds, allowing an update fast path. Use it only when the parent/layout contract fixes those bounds; do not use it for a `wrap_content` dimension that genuinely depends on adapter content.
- **`GapWorker`.** A thread-local `Runnable` posted during scrolling. It collects targets from `LayoutManager.collectAdjacentPrefetchPositions(dx, dy, state, registry)`, plus `collectInitialPrefetchPositions` for nested RecyclerViews about to appear. Its task comparator puts non-null tasks first, then immediate tasks, then higher view velocity, then shorter item distance. Non-immediate work is deadline-checked using pool timing averages; immediate work uses `FOREVER_NS`. Prefetched holders land in `mCachedViews` or the pool.
- **`setInitialPrefetchItemCount(n)`** on a nested `LinearLayoutManager` tells `GapWorker` how many of the inner list's items to prefetch when the outer row is about to appear. Set it to roughly the number of inner items visible at once.

> ⚠️ **The trap — 🔴 `RecyclerView` inside a `ScrollView`/`NestedScrollView` with `wrap_content`:** The parent measures the `RecyclerView` with an `UNSPECIFIED` height spec, which means "how tall are you if unconstrained?". `LinearLayoutManager` answers by laying out and measuring **every item in the adapter**. Recycling is completely defeated: a 500-item list inflates 500 rows at once. `nestedScrollingEnabled="false"` makes the scroll *feel* right, which is why the anti-pattern survives — it hides the symptom while the cost remains.

### 6 · ⚠️ Caveats & gotchas
- The 3-arg `onBindViewHolder` **must** call `super` (or the 2-arg form) when `payloads` is empty, or full binds silently stop happening.
- `getChangePayload` is only consulted when `areItemsTheSame` is `true` **and** `areContentsTheSame` is `false`. If `areContentsTheSame` is wrong, payloads never fire.
- A false `setHasFixedSize(true)` assertion can leave the RecyclerView or parent with stale bounds after data changes, with no API error explaining the mismatch.
- `setItemViewCacheSize(20)` on an image-heavy list retains 20 bound rows with their bitmaps. Measure the heap before shipping it.
- Prefetch only helps when `onCreateViewHolder`/`onBindViewHolder` are fast. A 15 ms immediate bind may be forced with `FOREVER_NS` and move jank earlier rather than remove it; fix the bind.
- Setting `initialPrefetchItemCount` on the outer manager does not configure an inner carousel. Set it on each nested `LinearLayoutManager` whose first visible items should be prepared with the outer row.
- Running a `ViewPropertyAnimator` on an item view sets transient state and removes that holder from recycling until the animation ends or is cancelled.
- Reading `SharedPreferences`, formatting dates with a fresh `SimpleDateFormat`, or doing string concatenation inside `onBindViewHolder` are all real, measurable, per-row costs. Precompute them into the item model.

### 7 · 🧠 Misconceptions
- **"`setHasFixedSize(true)` makes items the same size."** It asserts the **`RecyclerView`'s own** size does not depend on adapter content. Item sizes are irrelevant to it.
- **"`setHasStableIds(true)` improves performance."** With `ListAdapter`/`DiffUtil` it usually changes nothing, and a wrong `getItemId` actively breaks animations and can show the wrong row.
- **"`nestedScrollingEnabled="false"` fixes RecyclerView-in-ScrollView."** It fixes the scrolling *feel*. Every item is still laid out. The cost is unchanged.
- **"Prefetch is off by default."** `GapWorker` prefetch has been on by default since RecyclerView 25.x. `setInitialPrefetchItemCount` tunes the nested case; it does not enable prefetch.
- **"More view types means better reuse."** Each type gets its own pool bucket, so more types means more inflation and less sharing.
- **"`notifyDataSetChanged()` is fine for small lists."** It invalidates known holders and forfeits granular update information. Without stable IDs it also flushes `mCachedViews`; with stable IDs, cached holders may remain for ID matching but still need rebinding.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Payload binds turn a 3 ms full bind into a ~0.05 ms text update, and remove change flicker. | Requires a correct `getChangePayload` plus a 3-arg override; a mistake means no update at all. |
| `GapWorker` can move upcoming work into otherwise-idle end-of-frame time. | Immediate tasks can ignore the deadline; a slow create/bind can still cause jank. |
| `setItemViewCacheSize` eliminates rebinds on oscillating scroll. | Retains bound rows including bitmaps — direct heap cost. |
| `setHasFixedSize` removes a full `requestLayout()` per data change. | Wrong usage silently corrupts layout with no diagnostic. |
| `setHasStableIds` enables move animations across a full refresh. | A wrong id is worse than none: wrong content, wrong animations. |
| `ConcatAdapter` removes the RecyclerView-in-ScrollView anti-pattern entirely. | Position semantics split into `bindingAdapterPosition` vs `absoluteAdapterPosition`. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| One field of an item changed | `notifyItemChanged(pos, payload)` + 3-arg bind | `notifyItemChanged(pos)` or `notifyDataSetChanged()` |
| Whole list replaced | `ListAdapter.submitList(newList)` | `notifyDataSetChanged()` |
| `RecyclerView` height is `match_parent` | `setHasFixedSize(true)` | leaving it off |
| `RecyclerView` height is `wrap_content` | leave `setHasFixedSize` off | setting it "for performance" |
| Header/footer/multiple sections | `ConcatAdapter` | `RecyclerView` inside `NestedScrollView` |
| Nested horizontal carousels | shared pool + `initialPrefetchItemCount` on the inner LM | default per-carousel config |
| High-frequency row updates (prices, timers) | payloads + `supportsChangeAnimations = false` | `itemAnimator = null` (loses insert/remove animation too) |
| Rows with images | cancel the request in `onViewRecycled`; keep the cache small | a large item view cache |
| Row bind still >2 ms after all of the above | move formatting into the item model / a background mapper | more cache tuning |

### 10 · 🔍 How to observe it
- **Perfetto** during a scroll: measure `RV onBindViewHolder type=0x…` and `RV onCreateViewHolder type=0x…`. A healthy feed shows creation plateauing after warm-up and binds comfortably inside the device's frame budget.
- **Macrobenchmark** with `FrameTimingMetric` and a `scroll` action gives a regression-testable P50/P90/P99 frame duration for the list — the only credible way to prove a fix.
- **`adb shell dumpsys gfxinfo <package> framestats`** before/after gives the jank percentage for a manual scroll.
- **JankStats** (AndroidX) attributes janky frames to app-defined state, so you can tag "feed scrolling" and see production jank rates.
- Android Studio **CPU Profiler → system trace**, filtered to the main thread, shows exactly which method inside `onBindViewHolder` dominates.
- Add a Baseline Profile covering the scroll path; a missing profile makes the first scroll of a fresh install interpret-and-JIT every bind (see `16-gradle-build-r8-delivery.md`).

### 11 · 📚 References
- <https://developer.android.com/develop/ui/views/layout/recyclerview-custom>
- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView>
- <https://developer.android.com/reference/androidx/recyclerview/widget/LinearLayoutManager>
- <https://developer.android.com/topic/performance/rendering>

---

## LayoutManagers & helpers

### 1 · In one line
The `LayoutManager` decides where rows go, so the same list can be a column, a grid or a wall of uneven tiles. Four helpers add spacing, swiping, snapping and joined lists.

### 2 · The problem it solves
The designer wants invoices in a grid of three, a header across the full width, equal gaps, a "loading" row at the end, and swipe to archive.

With older widgets, each of these was a different class or a trick, such as putting a fake "header" item into your data, after which every position was off by one. With RecyclerView they are separate objects that you attach:

- **`GridLayoutManager`** makes the grid, and lets some items span several columns.
- **`ItemDecoration`** adds gaps, lines or anything else drawn around items.
- **`ItemTouchHelper`** handles swiping and dragging.
- **`SnapHelper`** makes a scroll stop neatly on an item.
- **`ConcatAdapter`** joins several adapters into one list, so the header has an adapter of its own and your data stays clean.

### 3 · Example
That invoice screen. The detail to watch is *position*. In a joined list each item has two: its place in the whole list, and its place in its own adapter.

```kotlin
class InvoiceListFragment : Fragment(R.layout.fragment_invoice_list) {

    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?,
    ) {
        val binding = FragmentInvoiceListBinding.bind(view)
        val list = binding.invoiceList

        // Local, not fields of the Fragment: an attached adapter refers to its list, so an
        // adapter kept in a field would keep the destroyed views alive on the back stack.
        val headerAdapter = InvoiceHeaderAdapter()
        val invoiceAdapter = InvoiceAdapter(::onInvoiceClicked)
        val footerAdapter = LoadStateFooterAdapter()

        list.layoutManager = GridLayoutManager(requireContext(), SPAN_COUNT).apply {
            spanSizeLookup = object : GridLayoutManager.SpanSizeLookup() {
                override fun getSpanSize(position: Int): Int {
                    // `position` is a MERGED position. Asking invoiceAdapter about it
                    // directly would be off by the header adapter's item count.
                    val invoiceStart = headerAdapter.itemCount
                    val invoiceEnd = invoiceStart + invoiceAdapter.itemCount
                    // Headers and the footer occupy the full width; invoices take one span.
                    return if (position in invoiceStart until invoiceEnd) 1 else SPAN_COUNT
                }
            }.also { it.isSpanIndexCacheEnabled = true }
        }

        list.adapter = ConcatAdapter(
            ConcatAdapter.Config.Builder()
                .setIsolateViewTypes(true)
                .setStableIdMode(ConcatAdapter.Config.StableIdMode.NO_STABLE_IDS)
                .build(),
            headerAdapter, invoiceAdapter, footerAdapter,
        )

        list.addItemDecoration(
            GutterDecoration(spacingPx = resources.getDimensionPixelSize(R.dimen.list_gutter))
        )

        ItemTouchHelper(ArchiveSwipeCallback(
            canSwipe = { holder -> holder.bindingAdapter === invoiceAdapter },
            onArchive = { holder ->
                // bindingAdapterPosition, NOT absoluteAdapterPosition: the header
                // adapter shifts absolute positions by one.
                val index = holder.bindingAdapterPosition
                if (index in invoiceAdapter.currentList.indices) {
                    viewModel.archive(invoiceAdapter.currentList[index].id)
                }
            },
        )).attachToRecyclerView(list)
    }

    private companion object { const val SPAN_COUNT = 3 }
}

private class GutterDecoration(private val spacingPx: Int) : RecyclerView.ItemDecoration() {
    override fun getItemOffsets(
        outRect: Rect,
        view: View,
        parent: RecyclerView,
        state: RecyclerView.State,
    ) {
        // Half on each side, so two neighbours together make one full gap. Give the list
        // itself the other half as padding, and the outer edges match.
        val half = spacingPx / 2
        outRect.set(half, half, half, half)
    }
}

private class ArchiveSwipeCallback(
    private val canSwipe: (RecyclerView.ViewHolder) -> Boolean,
    private val onArchive: (RecyclerView.ViewHolder) -> Unit,
) : ItemTouchHelper.SimpleCallback(0, ItemTouchHelper.END) {

    override fun getSwipeDirs(
        recyclerView: RecyclerView,
        viewHolder: RecyclerView.ViewHolder,
    ): Int = if (canSwipe(viewHolder)) {
        super.getSwipeDirs(recyclerView, viewHolder)
    } else {
        0
    }

    override fun onMove(
        recyclerView: RecyclerView,
        viewHolder: RecyclerView.ViewHolder,
        target: RecyclerView.ViewHolder,
    ): Boolean = false

    override fun onSwiped(viewHolder: RecyclerView.ViewHolder, direction: Int) {
        onArchive(viewHolder)
    }
}
```

### 4 · Why it was designed this way

Composition over inheritance, applied ruthlessly. The team had watched `ListView` become unextendable: every feature request meant another protected method or another boolean flag, and subclasses broke on every platform release because they depended on internal layout ordering.

The `LayoutManager` contract is deliberately *imperative*, not declarative. It is handed a `Recycler` and told "fill the visible area"; it calls `getViewForPosition()`, measures, lays out, and calls `recycleView()` on anything it no longer wants. That is much harder to implement than a declarative "here is where item N goes" API — but it is the only shape that supports infinite lists, variable item sizes, and sideways/circular/curved layouts without the framework knowing anything about them.

The helpers use public RecyclerView extension points rather than subclassing the widget. `SnapHelper` installs an `OnFlingListener` plus a scroll listener. `ItemTouchHelper` is an `ItemDecoration` and registers its own internal `OnItemTouchListener`. `ConcatAdapter` (originally `MergeAdapter`) came much later, in 2020, after many home-grown adapter-composition implementations.

### 5 · 🏗️ How it works internally

**The three shipped LayoutManagers**

| Manager | Geometry | Notable machinery |
| --- | --- | --- |
| `LinearLayoutManager` | One row or column | `reverseLayout`, `stackFromEnd`, `findFirst/LastVisibleItemPosition()`, `findFirst/LastCompletelyVisibleItemPosition()`; `AnchorInfo` chooses the pivot child to lay out from after a data change |
| `GridLayoutManager` | Extends `LinearLayoutManager`; fixed span count | `SpanSizeLookup` maps position → span size (that is how a full-width header lives in a 3-column grid); set `setSpanIndexCacheEnabled(true)` or the lookup is re-run for every position on every pass |
| `StaggeredGridLayoutManager` | N lanes, independent item heights | Tracks per-lane offsets; `setGapStrategy(GAP_HANDLING_MOVE_ITEMS_BETWEEN_SPANS)` re-shuffles items to close holes after a removal; `LayoutParams.setFullSpan(true)` makes one item cross all lanes |

The `LayoutManager` API you actually implement when writing your own is small and brutal: `onLayoutChildren(Recycler, State)`, `canScrollVertically()/canScrollHorizontally()`, `scrollVerticallyBy()/scrollHorizontallyBy()`, `generateDefaultLayoutParams()`. Inside `scrollVerticallyBy()` you are expected to `offsetChildrenVertical()`, then add newly-revealed views from the `Recycler` and recycle the ones that scrolled off. Nothing does it for you.

**`SnapHelper`** attaches via `attachToRecyclerView()`, which registers an `OnFlingListener` and a scroll listener. Three methods drive it:

- `findSnapView(LayoutManager)` — which child is the current snap target?
- `calculateDistanceToFinalSnap(LayoutManager, View)` — returns `int[2]` (dx, dy) to smooth-scroll by.
- `findTargetSnapPosition(LayoutManager, velocityX, velocityY)` — where should a *fling* land?

`LinearSnapHelper` snaps the child nearest the container centre and lets a fling travel multiple items. `PagerSnapHelper` snaps the same way but clamps a fling to exactly one item — that is the entire difference, and it is why `ViewPager2` uses `PagerSnapHelper`.

**`ItemTouchHelper`** extends `ItemDecoration` and owns an internal `OnItemTouchListener`. Your `ItemTouchHelper.Callback` returns movement flags per view holder (`makeMovementFlags(dragDirs, swipeDirs)`); the helper intercepts through that listener, elevates/draws the selected child, and calls `onMove()` (drag) and `onSwiped()` (swipe). `onMove()` fires continuously during a drag, so a manually-managed adapter updates its working order there; `ListAdapter` needs the coordinated snapshot approach described below.

**`ItemDecoration`** has three hooks:

| Hook | When | Use for |
| --- | --- | --- |
| `getItemOffsets()` | During measure/layout — the returned `Rect` becomes extra insets around the child | Spacing, gutters, reserving room for a sticky header |
| `onDraw()` | Before children are drawn | Backgrounds, dividers, zebra striping |
| `onDrawOver()` | After children are drawn | Sticky headers, swipe-reveal backgrounds, scroll indicators |

**`ConcatAdapter`** wraps N adapters and presents them as one. Two configuration knobs matter:

- `isolateViewTypes` (default `true`) — each wrapped adapter's local type is remapped into a distinct global type and therefore a distinct pool bucket, so two local `viewType = 0` values do not collide. Set it to `false` only when adapters deliberately use compatible shared types.
- `stableIdMode` — `NO_STABLE_IDS` (default), `ISOLATED_STABLE_IDS`, or `SHARED_STABLE_IDS`. You cannot get stable-ID animations across a `ConcatAdapter` unless you opt in.

Because a wrapped adapter no longer knows its offset in the merged list, `ViewHolder` exposes two positions: `bindingAdapterPosition` (position within *your* adapter — the one you index your list with) and `absoluteAdapterPosition` (position within the whole `ConcatAdapter`). Using the wrong one is the number-one `ConcatAdapter` bug.

### 6 · ⚠️ Caveats & gotchas

- **`bindingAdapterPosition` vs `absoluteAdapterPosition`.** Inside a `ConcatAdapter`, `absoluteAdapterPosition` is the merged index and `bindingAdapterPosition` is the local one. Indexing `currentList` with the absolute position silently archives the wrong invoice as soon as a header exists. Both can return `NO_POSITION` (-1) during a pending layout — always guard.
- **Movement flags apply to every holder unless filtered.** A `SimpleCallback` constructed with `swipeDirs = END` also enables headers and footers. Override `getSwipeDirs()`/`getMovementFlags()` and check `viewHolder.bindingAdapter` or holder type before indexing a child adapter.
- **`GridLayoutManager.SpanSizeLookup` is not cached by default.** Every layout pass calls `getSpanSize()` and `getSpanIndex()` for every position from 0 up to the target. On a 5,000-item grid with an expensive lookup that is measurably slow. `isSpanIndexCacheEnabled = true` fixes it, but you must then invalidate the cache (`invalidateSpanIndexCache()`) whenever spans change.
- **`ItemTouchHelper` + `ListAdapter` fight each other.** During a drag the helper calls your `onMove()` again and again, and expects *you* to move the item and call `notifyItemMoved()`. With a `ListAdapter` the data belongs to `AsyncListDiffer`, which knows nothing of your manual call, so the next `submitList()` compares with an old list and either undoes the move or animates one that never happened. For a list that can be reordered, the simplest answer is a plain `RecyclerView.Adapter` that owns a mutable list: swap the two items in it and call `notifyItemMoved()` in `onMove()`, hold back updates from outside while a drag is in progress, and save the final order once in `clearView()`.
- **`ItemDecoration.getItemOffsets()` runs on every measure of every child.** Allocating a `Paint`, a `Rect`, or reading a dimension resource in there costs you frames. Hoist everything into the decoration's constructor.
- **`StaggeredGridLayoutManager` re-shuffles.** With `GAP_HANDLING_MOVE_ITEMS_BETWEEN_SPANS`, items visibly jump lanes after a removal or a rotation. It is not a bug; it is the gap strategy doing its job. If the jumping is unacceptable, use `GAP_HANDLING_NONE` and accept the holes.
- **Nested `RecyclerView`s do not share a pool automatically.** Give compatible inner lists the same `RecycledViewPool`. `ConcatAdapter.isolateViewTypes` prevents collisions among children of one ConcatAdapter, but it does not create a process-wide type namespace across separate adapters sharing a pool; the emitted numeric types must still map to compatible holders.
- **A RecyclerView can have only one `OnFlingListener`.** Moving the same `SnapHelper` to another RecyclerView detaches it from the old one automatically; attachment throws when the destination already has a different fling listener.
- **`findLastVisibleItemPosition()` describes currently laid-out children.** It is not a promise about pending adapter updates or the next layout; do not use it as durable data identity.

### 7 · 🧠 Misconceptions

- **"I need a custom `LayoutManager` for a horizontal carousel."** No — `LinearLayoutManager(context, HORIZONTAL, false)` is a carousel. You need a custom `LayoutManager` for genuinely novel geometry (arcs, cover-flow, physics), and it is one of the hardest things to write correctly in Android: you own scrolling, recycling, predictive animations, accessibility ordering and saved state.
- **"`ItemDecoration` is only for dividers."** It is a general "draw in the RecyclerView's canvas, aligned to children" hook. Sticky headers, section indexes, swipe-reveal backgrounds, timeline rails and page indicators are all `ItemDecoration`s.
- **"`ConcatAdapter` merges the data."** It merges *adapters*. Each wrapped adapter keeps its own list, own view types, own `onBindViewHolder`. That is the point — a header adapter and a paging adapter stay independently testable.
- **"`SnapHelper` makes RecyclerView a ViewPager."** `PagerSnapHelper` gives you the paging *feel*, not the paging *contract* — no `FragmentStateAdapter`, no `TabLayoutMediator`, no page-change callbacks with settling states. Use `ViewPager2` if you want those.
- **"Setting `spanCount` responsively means recreating the LayoutManager."** `GridLayoutManager.spanCount` is a settable property; change it in a configuration change and call `requestLayout()`.
- **"`ItemTouchHelper` handles the persistence."** It hands you a callback. Reordering the backing list, persisting the new order, and handling the failure case are all yours.

### 8 · ✅❌ Pros & cons

| ✅ Advantage | ❌ Real cost |
| --- | --- |
| One widget covers list, grid, staggered grid and carousel | Four collaborator objects to learn, each with its own lifecycle and attach/detach rules |
| Extension points are the *same* public API the framework uses | Nothing is free: dividers, snapping and drag are all opt-in code you write or wire |
| `ConcatAdapter` removes the "fake header row" anti-pattern | Introduces the `bindingAdapterPosition`/`absoluteAdapterPosition` split, a permanent source of off-by-N bugs |
| `SpanSizeLookup` handles mixed-width grids declaratively | Uncached lookups are O(n) per layout pass; cache invalidation becomes your problem |
| `ItemTouchHelper` gives Material swipe/drag physics for free | Conflicts with `ListAdapter`'s async diffing; requires manual suppression during drags |
| Custom `LayoutManager` is genuinely unlimited | Correct implementations must handle recycling, predictive animations, saved state and accessibility — budget days, not hours |

### 9 · 🎯 When to use / avoid

| Situation | Verdict | Alternative if avoiding |
| --- | --- | --- |
| Vertical or horizontal list | ✅ `LinearLayoutManager` | — |
| Uniform grid, some full-width rows | ✅ `GridLayoutManager` + `SpanSizeLookup` | `StaggeredGridLayoutManager` only if heights genuinely vary |
| Photo wall with varying aspect ratios | ✅ `StaggeredGridLayoutManager` | `GridLayoutManager` with centre-cropped fixed cells if the jumping is unacceptable |
| Full-screen swipeable pages | 🟡 `PagerSnapHelper` for feel only | `ViewPager2` when you need fragments, tabs or page callbacks |
| Header + content + load-state footer | ✅ `ConcatAdapter` | Multiple view types in one adapter if the sections are trivially small |
| Dividers, gutters, sticky headers | ✅ `ItemDecoration` | Padding/margins in the item layout for simple uniform spacing |
| Swipe-to-delete, drag-to-reorder | ✅ `ItemTouchHelper` | An explicit "Edit" mode with buttons when discoverability matters more than gesture polish |
| Arc, cover-flow or physics-driven layout | 🟡 Custom `LayoutManager` | Compose `LazyLayout`, which expresses custom layout far more cheaply |
| A new screen in a Compose codebase | ❌ Avoid all of it | `LazyColumn`/`LazyVerticalGrid` + `rememberSnapFlingBehavior` |

### 10 · 🔍 How to observe it

- `layoutManager.findFirstVisibleItemPosition()` / `findLastVisibleItemPosition()` logged from a scroll listener tells you exactly what the manager thinks is on screen — the fastest way to confirm a "blank row" is a data problem, not a layout problem.
- Perfetto: `RV OnLayout` slices show layout cost per pass; a `SpanSizeLookup` hot spot shows up as time inside `RV OnLayout` that scales with list length rather than with visible-item count.
- `adapter.stateRestorationPolicy` combined with `RecyclerView.getLayoutManager()?.onSaveInstanceState()` — dump it on rotation to diagnose "list jumps to top after config change".
- For `ConcatAdapter` position bugs, log `holder.bindingAdapterPosition`, `holder.absoluteAdapterPosition` and `holder.bindingAdapter` together in the click listener; the mismatch is immediately visible.
- `ItemTouchHelper` misbehaviour: log every `onMove(from, to)` and every `submitList` call with a sequence number. Interleaved output proves the diffing conflict.

### 11 · 📚 References

- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.LayoutManager>
- <https://developer.android.com/reference/androidx/recyclerview/widget/LinearLayoutManager>
- <https://developer.android.com/reference/androidx/recyclerview/widget/GridLayoutManager>
- <https://developer.android.com/reference/androidx/recyclerview/widget/StaggeredGridLayoutManager>
- <https://developer.android.com/reference/androidx/recyclerview/widget/SnapHelper>
- <https://developer.android.com/reference/androidx/recyclerview/widget/ItemTouchHelper>
- <https://developer.android.com/reference/androidx/recyclerview/widget/RecyclerView.ItemDecoration>
- <https://developer.android.com/reference/androidx/recyclerview/widget/ConcatAdapter>

---

## Other View-world essentials

### 1 · In one line
Five things you will meet in almost any established app: `ViewPager2` for swiping between pages, `MotionLayout` for designed motion, `CoordinatorLayout` for views that react to one another, window insets for the system bars, and `WebView` for web pages, which needs the most care.

### 2 · The problem it solves
Each exists because doing it by hand was a page of arithmetic, or a risk:

- **Swiping between tabs** needs pages created and destroyed at the right time, and a swipe that settles on exactly one of them.
- **A header that shrinks into a small bar as you scroll** changes several properties together, in step with the finger.
- **A button that moves up when a message appears at the bottom** depends on a view that is not its parent.
- **The status bar and the keyboard cover part of your window**, and your content has to move out of the way.
- **A help page or terms of use is a web page.** Showing it inside your app is easy. Four wrong lines of settings let a web page read your app's files or call your code.

### 3 · Example
A help screen with swipeable tabs and one web view, set up defensively: it shows only files shipped inside the app, sends every other link to the browser, and gives the page no way to call your code. (Insets have an example of their own under the internals.)

```kotlin
class HelpCentreActivity : AppCompatActivity() {

    private lateinit var binding: ActivityHelpCentreBinding

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        binding = ActivityHelpCentreBinding.inflate(layoutInflater)
        setContentView(binding.root)

        binding.pager.adapter = HelpSectionAdapter(this)
        TabLayoutMediator(binding.tabs, binding.pager) { tab, position ->
            tab.text = getString(HelpSection.entries[position].titleRes)
        }.attach()

        configureWebView(binding.articleWebView)
    }

    private fun configureWebView(webView: WebView) {
        val assetLoader = WebViewAssetLoader.Builder()
            .addPathHandler("/assets/", WebViewAssetLoader.AssetsPathHandler(this))
            .build()

        webView.webViewClient = object : WebViewClient() {
            override fun shouldInterceptRequest(
                view: WebView,
                request: WebResourceRequest,
            ): WebResourceResponse? {
                if (!isAppAssetUri(request.url)) return emptyWebResponse()
                return assetLoader.shouldInterceptRequest(request.url) ?: emptyWebResponse()
            }

            override fun shouldOverrideUrlLoading(
                view: WebView,
                request: WebResourceRequest,
            ): Boolean = handleNavigation(request.url)

            @Suppress("DEPRECATION")
            override fun shouldOverrideUrlLoading(view: WebView, url: String): Boolean =
                handleNavigation(Uri.parse(url))

            private fun handleNavigation(uri: Uri): Boolean {
                // Only our exact HTTPS origin may stay in this WebView.
                if (isAppAssetUri(uri)) {
                    return false
                }
                // Hand ordinary web links to the browser; block script/custom schemes.
                if (uri.scheme.equals("http", ignoreCase = true) ||
                    uri.scheme.equals("https", ignoreCase = true)
                ) {
                    startActivity(Intent(Intent.ACTION_VIEW, uri))
                }
                return true
            }
        }

        with(webView.settings) {
            javaScriptEnabled = true          // required by the help content
            domStorageEnabled = true
            allowFileAccess = false
            allowContentAccess = false
            mixedContentMode = WebSettings.MIXED_CONTENT_NEVER_ALLOW
            // No addJavascriptInterface: nothing here needs a native bridge.
        }

        WebView.setWebContentsDebuggingEnabled(BuildConfig.DEBUG)

        webView.loadUrl("https://$APP_ASSETS_HOST/assets/help/index.html")
    }

    private fun isAppAssetUri(uri: Uri): Boolean =
        uri.scheme.equals("https", ignoreCase = true) &&
            uri.host.equals(APP_ASSETS_HOST, ignoreCase = true) &&
            (uri.port == -1 || uri.port == 443)

    private fun emptyWebResponse() =
        WebResourceResponse("text/plain", "UTF-8", ByteArrayInputStream(ByteArray(0)))

    private companion object { const val APP_ASSETS_HOST = "appassets.androidplatform.net" }
}

class HelpSectionAdapter(activity: FragmentActivity) : FragmentStateAdapter(activity) {
    override fun getItemCount(): Int = HelpSection.entries.size
    override fun createFragment(position: Int): Fragment =
        HelpSectionFragment.newInstance(HelpSection.entries[position])
}
```

### 4 · Why it was designed this way

- **`ViewPager2` is built on RecyclerView.** Its internal RecyclerView, layout manager, and snap helper provide RTL/vertical orientation, recycling, and granular adapter updates without a separate pager engine. `FragmentStateAdapter` replaces `FragmentStatePagerAdapter` and caps non-primary fragments below `RESUMED`.
- **`MotionLayout` extends `ConstraintLayout`** because the whole idea is to interpolate between two `ConstraintSet`s. Motion becomes "the layout at 0% and the layout at 100%, plus optional `KeyFrame`s in between" — a declaration, not a script.
- **`Behavior` is attached to the *child*, not the parent.** `CoordinatorLayout` delegates measurement, layout, nested-scroll and dependency handling to a `Behavior` object set on a child's `LayoutParams`. That inverts the usual container relationship so a widget can bring its own coordination logic (which is how `BottomSheetBehavior`, `AppBarLayout.Behavior` and `FloatingActionButton.Behavior` ship as self-contained pieces).
- **`WebView` is deliberately locked down by default** — JavaScript off, file access restricted, no JS bridge — because every one of those defaults exists in response to a real CVE class. `androidx.webkit` then adds forward-compatible features with runtime capability checks, because `WebView` updates independently of the OS via Play.

### 5 · 🏗️ How it works internally

#### `ViewPager2`

| Piece | Role |
| --- | --- |
| Internal `RecyclerView` | Owns recycling and scrolling |
| `LinearLayoutManager` | Horizontal or vertical page stacking |
| `PagerSnapHelper` | Clamps a fling to exactly one page |
| `FragmentStateAdapter` | Creates fragments per position, saves/restores their state, drives lifecycle |
| `TabLayoutMediator` | Two-way sync with a Material `TabLayout` (you must call `attach()`) |
| `registerOnPageChangeCallback` | `onPageScrolled` / `onPageSelected` / `onPageScrollStateChanged` |
| `setPageTransformer` | Per-page transform callback, given `position` in page units |

`offscreenPageLimit` defaults to `OFFSCREEN_PAGE_LIMIT_DEFAULT`, meaning "let RecyclerView decide" — pages are recycled normally. Setting it to a positive number forces that many pages to stay alive on each side, which is occasionally necessary (a page with an expensive `WebView`) and usually a memory mistake.

#### `MotionLayout`

A `MotionScene` XML file declares one or more `<Transition>` elements. Each transition names a `constraintSetStart`, a `constraintSetEnd`, a duration, optional `<OnSwipe>`/`<OnClick>` triggers, and `<KeyFrameSet>` entries. `KeyPosition` moves a view along a non-linear path at a given progress; `KeyAttribute` animates alpha/rotation/scale/elevation at a progress point; `KeyCycle` adds oscillation. At runtime `MotionLayout` interpolates every constrained attribute between the two `ConstraintSet`s, driven either by an animation (`transitionToEnd()`) or directly by touch (`<OnSwipe>`) with `progress` in `0f..1f`. `app:motionDebug="SHOW_PATH"` draws the computed motion paths on screen.

#### `CoordinatorLayout` + `Behavior`

Two mechanisms, often confused:

1. **Dependency** — `Behavior.layoutDependsOn(parent, child, dependency)` returns true for views this child cares about; `onDependentViewChanged()` then fires whenever that view moves or resizes, and you reposition the child. This is how a FAB rides up above a snackbar.
2. **Nested scroll** — `onStartNestedScroll` / `onNestedPreScroll` / `onNestedScroll` let a `Behavior` consume scroll deltas from a scrolling child before or after the child does. This is how `AppBarLayout` collapses as a `RecyclerView` scrolls (via `scrollFlags` on the collapsing child and `app:layout_behavior="@string/appbar_scrolling_view_behavior"` on the list).

`BottomSheetBehavior` is a `Behavior` that owns a `ViewDragHelper`, a set of states (`STATE_COLLAPSED/EXPANDED/HALF_EXPANDED/HIDDEN/DRAGGING/SETTLING`), and the peek-height logic.

#### Window insets: the status bar, the navigation bar and the keyboard

An app that targets API 35 or higher draws **edge to edge** on Android 15 and later: its window covers the whole screen, including the area behind the status bar and the navigation bar. For apps that target API 36, on Android 16 and later, there is no way to opt out. If you do nothing, your toolbar sits under the clock and your last list item under the navigation bar.

The system tells your views how much of each edge is covered. Those distances are the **window insets**. They travel down the view tree, and you decide which view makes room:

```kotlin
class MessagesActivity : AppCompatActivity(R.layout.activity_messages) {
    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge()                       // the same behaviour on older versions too
        super.onCreate(savedInstanceState)

        val list = findViewById<RecyclerView>(R.id.messages)
        list.clipToPadding = false               // rows may scroll through the padding
        val own = Insets.of(                     // androidx.core.graphics.Insets: the XML's padding
            list.paddingLeft, list.paddingTop, list.paddingRight, list.paddingBottom,
        )
        ViewCompat.setOnApplyWindowInsetsListener(list) { view, insets ->
            val covered = insets.getInsets(
                WindowInsetsCompat.Type.systemBars() or
                    WindowInsetsCompat.Type.displayCutout() or    // the camera hole
                    WindowInsetsCompat.Type.ime()                 // the keyboard
            )
            view.updatePadding(
                own.left + covered.left, own.top + covered.top,
                own.right + covered.right, own.bottom + covered.bottom,
            )
            insets                               // pass them on unchanged
        }
    }
}
```

`or` takes the larger of the values on each edge, so when the keyboard opens the bottom padding grows from the height of the navigation bar to the height of the keyboard. With `clipToPadding = false` the rows still slide behind the bars while scrolling, but the last one can be scrolled clear of them.

Three mistakes are common. *Adding* the inset to the current padding makes it grow each time the listener runs; always calculate from the original value, as `own` does here. Returning `WindowInsetsCompat.CONSUMED` stops the insets, so views further down never hear of them. And `android:fitsSystemWindows="true"`, the older switch, makes a plain view replace its own padding with the insets, so the padding from your XML disappears. Material's `BottomNavigationView` makes room for the navigation bar by itself. `AppBarLayout` does so for the status bar only if you set `android:fitsSystemWindows="true"` on it; it is built to handle that switch.

#### `WebView` security surface

| Setting | Default | Risk when enabled |
| --- | --- | --- |
| `javaScriptEnabled` | `false` | Required for most real content; enables every XSS-derived attack path |
| `addJavascriptInterface(obj, name)` | none | Exposes annotated `@JavascriptInterface` methods to *any* page loaded — including one reached by an open redirect |
| `allowFileAccess` / `allowFileAccessFromFileURLs` / `allowUniversalAccessFromFileURLs` | restricted on modern API levels | A `file://` page reading your app's private storage, or making cross-origin requests |
| `allowContentAccess` | `true` | `content://` provider access from web content |
| `mixedContentMode` | `MIXED_CONTENT_NEVER_ALLOW` on modern targets | HTTP subresources on an HTTPS page |
| `setWebContentsDebuggingEnabled(true)` | `false` | Full remote DevTools access to the WebView in release builds |
| Safe Browsing | on by default via manifest | Disabling removes malicious-URL interception |

`WebViewAssetLoader` is the correct way to serve local assets: it maps a path under an `https://appassets.androidplatform.net/` origin to your `assets`/`res` directories, so local content runs under a real HTTPS origin with normal same-origin rules instead of `file://`. `WebViewFeature.isFeatureSupported(...)` gates `androidx.webkit` APIs, because the WebView implementation updates through Play independently of the OS version.

### 6 · ⚠️ Caveats & gotchas

- **`TabLayoutMediator` does nothing until you call `attach()`.** Forgetting it produces an empty `TabLayout` with no error.
- **Dynamic FragmentStateAdapter pages need stable, unique IDs.** The default position IDs suit a static page set; for removals/reordering, override both `getItemId()` and `containsItem()` consistently.
- **Nesting a `ViewPager2` inside another horizontally-scrolling parent** re-creates the scroll-inside-scroll conflict from the touch-dispatch section; you need `requestDisallowInterceptTouchEvent` or the inner page's own interception logic.
- **`offscreenPageLimit` multiplies memory.** Setting it to 3 keeps seven pages alive. Only do it when a page is genuinely too expensive to recreate.
- **`MotionLayout` and `RecyclerView` scroll interplay is fragile.** A `MotionLayout` driving a collapsing header from a nested list needs the list marked as the motion target correctly; getting it wrong produces a header that jitters or refuses to collapse. `CoordinatorLayout` + `AppBarLayout` remains the more predictable choice for the plain collapsing-toolbar case.
- **`MotionScene` is not previewable in every state.** The Motion Editor helps, but complex `KeyCycle` work still requires on-device iteration.
- **`Behavior.onDependentViewChanged()` runs during layout.** Doing anything heavy — or calling `requestLayout()` on the parent — invites layout loops.
- **`addJavascriptInterface` is exposed to every frame in the WebView and does not provide a trustworthy caller-origin parameter.** Do not claim you can validate origin inside each annotated call. Keep the WebView restricted to trusted content and a minimal API, or prefer `WebViewCompat.addWebMessageListener` with explicit `allowedOriginRules` where supported.
- **`shouldOverrideUrlLoading` is not a security boundary on its own.** It does not cover subresources, iframes, or XHR. Also validate in `shouldInterceptRequest`, and never rely on string prefixes (`https://example.com.evil.test` passes a naive test) — parse and compare scheme, host, and port.
- **`setWebContentsDebuggingEnabled(true)` exposes WebView contents to DevTools-capable debugging clients.** Do not enable it in production; gate it on `BuildConfig.DEBUG`.
- **Toast behaviour is restricted and system-standardised on modern Android**, especially for background apps; custom toast views are deprecated. For contextual feedback in a visible screen, prefer a `Snackbar` (and `CoordinatorLayout` can coordinate it with a FAB).

### 7 · 🧠 Misconceptions

- **"`ViewPager2` is `ViewPager` with bug fixes."** It is a completely different implementation — a `RecyclerView` underneath — with a different adapter contract. Migration is a rewrite of the adapter, not a class-name swap.
- **"`MotionLayout` replaces the animation framework."** It choreographs *layout* transitions within one `ConstraintLayout`. Property animation, transitions between screens, and drawable animation are all still separate tools.
- **"`CoordinatorLayout` is a layout container like `LinearLayout`."** It is a `FrameLayout` with a dependency and nested-scroll dispatch system bolted on. Using it purely for stacking is overhead with no benefit.
- **"HTTPS makes the WebView safe."** HTTPS protects the transport. It does nothing about a JS bridge, `file://` access, or content injected by the page itself.
- **"`WebView` inherits the app's cookie/session isolation."** `CookieManager` is process-wide across WebViews; a second WebView sees the first one's cookies unless you manage them explicitly.
- **"Disabling JavaScript makes a WebView secure."** It removes the largest attack class, but file access, content-provider access and intent handling in `shouldOverrideUrlLoading` remain.

### 8 · ✅❌ Pros & cons

| ✅ Advantage | ❌ Real cost |
| --- | --- |
| `ViewPager2` gets RTL, vertical paging, recycling, and granular updates from RecyclerView | Migration from `ViewPager` is an adapter rewrite; `PagerAdapter` code does not port |
| `FragmentStateAdapter` handles page lifecycle correctly | `getItemId`/`containsItem` must be overridden together or state restoration breaks |
| `MotionLayout` expresses complex choreography declaratively | XML-heavy, hard to unit test, and awkward when motion depends on runtime data |
| `CoordinatorLayout` `Behavior`s ship self-contained (bottom sheet, app bar, FAB) | Custom `Behavior`s run inside layout — easy to create layout loops |
| `WebView` renders arbitrary web content with a Play-updated engine | The largest attack surface in the app; every setting is a decision with a CVE behind it |
| `WebViewAssetLoader` gives local content a real HTTPS origin | Extra plumbing versus the (unsafe) `file://` shortcut |
| `androidx.webkit` adds features with runtime capability checks | Every feature needs an `isFeatureSupported` guard and a fallback path |

### 9 · 🎯 When to use / avoid

| Situation | Verdict | Alternative if avoiding |
| --- | --- | --- |
| Swipeable tabs backed by fragments | ✅ `ViewPager2` + `FragmentStateAdapter` + `TabLayoutMediator` | `HorizontalPager` in a Compose screen |
| Existing `ViewPager` screen, no active work planned | 🟡 Leave it | Migrate when you touch it anyway |
| Any new paging UI | ❌ Avoid `ViewPager` 🔵 | `ViewPager2`, or Compose `HorizontalPager` |
| Plain collapsing toolbar over a list | ✅ `CoordinatorLayout` + `AppBarLayout` | `MotionLayout` only if the motion is genuinely custom |
| Multi-property, path-based, swipe-driven choreography | ✅ `MotionLayout` | Compose `updateTransition` / `AnchoredDraggable` |
| Motion that depends on runtime data (variable item counts) | ❌ Avoid `MotionLayout` | Property animators, or Compose animation |
| Bottom sheet | ✅ `BottomSheetBehavior` (or `BottomSheetDialogFragment`) | `ModalBottomSheet` in Compose |
| Showing your own help/legal content | ✅ `WebView` + `WebViewAssetLoader`, JS bridge omitted | Native screens if the content is small and stable |
| Showing third-party or user-supplied URLs | ❌ Avoid an in-app `WebView` | Custom Tabs — separate process, browser security model, shared cookies |
| OAuth / login flows | ❌ Never in a plain `WebView` | Custom Tabs / `AppAuth`; providers increasingly block WebView sign-in |

See `18-security-and-privacy.md` for the full `WebView` threat model and Custom Tabs guidance.

### 10 · 🔍 How to observe it

- `ViewPager2`: register an `OnPageChangeCallback` and log `onPageScrollStateChanged` — `DRAGGING → SETTLING → IDLE` transitions reveal snap and interception problems immediately.
- Fragment page lifecycle: enable `FragmentManager` debug logging (`FragmentManager.enableDebugLogging(true)` in debug builds) and confirm only the current page reaches `RESUMED`.
- `MotionLayout`: `app:motionDebug="SHOW_PATH"` renders motion paths and progress on device; `setTransitionListener` logs `onTransitionStarted/Change/Completed/Trigger` with progress values.
- `CoordinatorLayout`: log `onDependentViewChanged` invocations — a flood means you are triggering layout from inside layout.
- `WebView`: `chrome://inspect` with `setWebContentsDebuggingEnabled(BuildConfig.DEBUG)` gives full DevTools in debug builds; a `WebChromeClient.onConsoleMessage` override surfaces page errors in Logcat.
- Verify WebView hardening in review, not at runtime: grep the codebase for `addJavascriptInterface`, `allowUniversalAccessFromFileURLs`, `setWebContentsDebuggingEnabled(true)` and `MIXED_CONTENT_ALWAYS_ALLOW`.

### 11 · 📚 References

- <https://developer.android.com/reference/androidx/viewpager2/widget/ViewPager2>
- <https://developer.android.com/reference/androidx/constraintlayout/motion/widget/MotionLayout>
- <https://developer.android.com/develop/ui/views/animations/motionlayout>
- <https://developer.android.com/reference/androidx/coordinatorlayout/widget/CoordinatorLayout>
- <https://developer.android.com/develop/ui/views/layout/webapps>
- <https://developer.android.com/develop/ui/views/layout/webapps/webview>
- <https://developer.android.com/reference/androidx/webkit/WebViewAssetLoader>
- <https://developer.android.com/privacy-and-security/security-best-practices>

---

## Compose ↔ View interop

### 1 · In one line
You can put Compose inside a View (`ComposeView`) and a View inside Compose (`AndroidView`), so an old app can move to Compose one piece at a time.

### 2 · The problem it solves
Your app has 80 screens in XML. Rewriting them all before the next release is impossible, and a half-finished rewrite cannot be released. You want to write *one new card* in Compose today, inside an old screen, and carry on tomorrow. And when a screen is entirely Compose, it may still need a map or a camera preview that exists only as a View.

Both directions work, and both sides can share one `ViewModel`. There is one question the two worlds answer differently: **when is it over?** Compose holds remembered values and running effects, and must know when to let go of them. Inside a Compose app, the parent composable decides. Inside a view tree nobody does, so you have to say. That setting is the `ViewCompositionStrategy`, and in a Fragment the default is not the right one.

### 3 · Example
A Fragment whose whole content is Compose, then a composable that wraps an old map view. In `AndroidView`, `factory` creates the view once, `update` runs when state changes, and `onRelease` cleans up.

```kotlin
class OrderSummaryFragment : Fragment() {

    private val viewModel: OrderSummaryViewModel by viewModels()

    override fun onCreateView(
        inflater: LayoutInflater,
        container: ViewGroup?,
        savedInstanceState: Bundle?,
    ): View = ComposeView(requireContext()).apply {
        // Tie disposal to this Fragment view's lifecycle rather than relying on
        // window-detach timing.
        setViewCompositionStrategy(
            ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed
        )
        setContent {
            AppTheme {
                val state by viewModel.state.collectAsStateWithLifecycle()
                OrderSummaryScreen(
                    state = state,
                    onConfirm = viewModel::confirm,
                )
            }
        }
    }
}

// The other direction: a legacy map view inside a Compose screen.
@Composable
fun DeliveryMap(
    route: DeliveryRoute,
    modifier: Modifier = Modifier,
) {
    AndroidView(
        modifier = modifier,
        factory = { context ->
            LegacyMapView(context).apply { onCreate() }
        },
        update = { mapView ->
            mapView.drawRoute(route.points)
        },
        onRelease = { mapView ->
            mapView.onDestroy()
        },
    )
}
```

### 4 · Why it was designed this way

**Compositions need a lifecycle owner, and Views do not have one intrinsically.** A composition holds coroutines (`LaunchedEffect`), remembered state, and subscriptions. Something must decide when to tear all of that down. In pure Compose, the composition's parent decides. Inside a View hierarchy there is no such parent — so `ComposeView` needs an explicit policy, and that is `ViewCompositionStrategy`.

**The default is safe for most hosts, not lifecycle-exact for Fragments.** `DisposeOnDetachedFromWindowOrReleasedFromPool` disposes when the view detaches unless it belongs to a pooling container; pooled content is disposed when the container releases it. Fragment view-lifecycle destruction does not necessarily have the same timing as window detach, so official guidance uses `DisposeOnViewTreeLifecycleDestroyed`.

**`AndroidView` is a controlled bridge, not an escape hatch.** `factory` runs once per hosted View instance; `update` reruns when observed state changes; `onReset` enables reuse and `onRelease` handles final teardown. That separates creation from state application.

**`ViewTree*Owner` propagation.** `ComposeView` reads `ViewTreeLifecycleOwner`, `ViewTreeViewModelStoreOwner` and `ViewTreeSavedStateRegistryOwner` off its parent view tree. That is why a `ComposeView` in a Fragment "just works" with `viewModel()` — and why one added to a raw `WindowManager`-added view does not.

### 5 · 🏗️ How it works internally

**Compose inside a View**

`AbstractComposeView` is the base; `ComposeView` is the concrete subclass with a `setContent { }` method. On attach it locates or creates a `Recomposer` for the window (the `WindowRecomposer`), creates a `Composition` parented to it, and composes your content. Layout and draw are then delegated: the `AbstractComposeView`'s `onMeasure`/`onLayout`/`draw` drive the Compose layout and drawing of the subtree, so the composition participates in the normal View measure/layout/draw pass described at the top of this chapter.

`ViewCompositionStrategy` options:

| Strategy | Disposes when | Use for |
| --- | --- | --- |
| `DisposeOnDetachedFromWindowOrReleasedFromPool` (default) | View detaches from window, *or* is released from a pooling container | Almost everything, including RecyclerView items |
| `DisposeOnDetachedFromWindow` | View detaches from window | Legacy behaviour; wrong inside pooling containers |
| `DisposeOnLifecycleDestroyed(lifecycle)` / `DisposeOnViewTreeLifecycleDestroyed` | The (view tree) `Lifecycle` reaches `DESTROYED` | **Fragments** |

**The Fragment lifecycle mismatch.** A window-detach strategy can dispose earlier than the Fragment view lifecycle and recreate composition state on reattach. Conversely, if view-lifecycle destruction precedes detach in a particular transaction/container path, disposal can be later than the desired boundary and retain references longer. `DisposeOnViewTreeLifecycleDestroyed` deterministically ties disposal to the Fragment's view lifecycle; the default is not a guarantee of a leak, but it is the wrong boundary to rely on here.

**The RecyclerView case.** Under `DisposeOnDetachedFromWindow`, temporary detach/recycling can dispose item compositions and force setup again. The pooling-container mechanism (`androidx.customview:customview-poolingcontainer`) lets RecyclerView preserve a composition while its item remains pooled and dispose it when the item is actually released. The default strategy honours this. A custom pooling container sets `isPoolingContainer = true` and must call `callPoolingContainerOnRelease()` when it permanently discards children.

**Views inside Compose**

`AndroidView` takes four relevant lambdas:

| Parameter | Runs | Purpose |
| --- | --- | --- |
| `factory` | Once when a hosted View instance is created | Construct the `View` |
| `update` | On every recomposition that reads changed state | Push state into the view's setters |
| `onReset` | When the node is reused in a lazy list | Return the view to a neutral state |
| `onRelease` | When the node leaves the composition | Cancel, unregister, null out references |

`AndroidViewBinding` does the same thing for an inflated View Binding layout, which is the fastest way to embed an existing XML screen fragment inside a Compose screen.

A Compose scrollable hosted under a cooperating View parent (such as `CoordinatorLayout`) needs `Modifier.nestedScroll(rememberNestedScrollInteropConnection())` to bridge Compose deltas into the View nested-scrolling protocol. Do not generalise that requirement to every `AndroidView`; the needed direction and host determine the interop hook.

**Theme and resources** cross the boundary through `LocalContext`; a Compose theme does not automatically match the View theme, so a migrating app usually needs a bridged theme (values duplicated in both, or generated from a common token source). The Accompanist theme adapters that used to do this are 🔴 deprecated.

### 6 · ⚠️ Caveats & gotchas

- **Fragments should use `DisposeOnViewTreeLifecycleDestroyed`.** It gives the composition the same deterministic destruction boundary as the Fragment's view, instead of relying on detach timing.
- **A `ComposeView` added to a window without `ViewTree*Owner`s crashes or misbehaves.** `viewModel()`, `collectAsStateWithLifecycle()` and `rememberSaveable` all need those owners. Views added directly via `WindowManager`, or inside some third-party containers, need them set manually.
- **`update` is not `LaunchedEffect`.** It runs on the applier thread during the apply phase of recomposition, synchronously, every time a state it reads changes. Doing work there that triggers another state write causes an infinite recomposition loop.
- **Capture lifetime still matters.** Listeners installed on the hosted View can retain captured objects until reset/release. A ViewModel reference is not inherently a leak, but capturing a Fragment view, binding, or short-lived Activity object can be.
- **`onRelease` is the final-reuse boundary.** It is invoked when that View instance has exited the composition hierarchy and will not be reused, so free its resources there. It is not an Activity/Fragment pause callback; use lifecycle observation as well when a resource must stop earlier.
- **Compose inside RecyclerView items is not free.** Even with pooling honoured, each item hosts its own composition. Nested `LazyColumn`-in-`RecyclerView`-in-`ComposeView` stacks are a known performance trap; measure before shipping a list where every row is a `ComposeView`.
- **A Compose scrollable under `CoordinatorLayout` needs the interop connection.** Apply `Modifier.nestedScroll(rememberNestedScrollInteropConnection())` or the View app bar will not consume its scroll deltas.
- **Two theming systems.** Colours, typography and shape must be kept in sync manually now that the Accompanist theme adapters are 🔴 deprecated; a shared token source (a generated Kotlin file plus generated XML) is the maintainable answer.
- **Tooling boundaries.** Layout Inspector shows the Compose tree inside a `ComposeView`, but View-based tests (Espresso) need `ComposeTestRule` handoff to assert on Compose content; `onView` will not find composables.

### 7 · 🧠 Misconceptions

- **"Interop is a performance disaster."** A window normally shares a recomposer, but each `ComposeView` still owns a composition. One root boundary is usually modest; dozens of per-row compositions require measurement.
- **"You must migrate a whole screen at once."** A `ComposeView` can host a single widget in the middle of an XML layout. Leaf-first migration is the recommended order precisely because it is low risk.
- **"`AndroidView` re-creates the view on every recomposition."** A retained instance reuses the same View; `update` reruns while `factory` runs only when an instance must be created.
- **"`ViewCompositionStrategy` is only an optimisation."** It is a correctness boundary. The wrong one can dispose too early, retain references too long, or defeat pooling.
- **"Migrating means Compose Navigation immediately."** Navigation should be migrated *last* — it is the highest-blast-radius change and the one that forces a big-bang cutover. Migrate state, then the design system, then leaf widgets, then screen bodies, then navigation.
- **"Compose and Views can't share a ViewModel."** They share it trivially — same `ViewModelStoreOwner`, same instance. Shared state is usually the *easiest* part of interop.

### 8 · ✅❌ Pros & cons

| ✅ Advantage | ❌ Real cost |
| --- | --- |
| Incremental, shippable migration instead of a big-bang rewrite | Two UI toolkits, two theming systems and two testing APIs live in the codebase simultaneously |
| `ComposeView` works anywhere a `View` works, including RecyclerView items | Each `ComposeView` is a composition; per-item compositions in long lists cost real time and memory |
| `AndroidView` keeps irreplaceable View widgets (maps, camera preview, ads, charts) usable | `factory`/`update` split is a new discipline; capture bugs leak in the reverse direction |
| ViewModels, coroutines and navigation state cross the boundary unchanged | Nested scroll, insets and theming do *not* cross for free |
| `AndroidViewBinding` embeds an entire XML layout in one line | Encourages postponing migration of the embedded layout indefinitely |
| `ViewCompositionStrategy` makes disposal explicit and controllable | A silent, non-crashing correctness footgun for anyone who does not know it exists |

### 9 · 🎯 When to use / avoid

| Situation | Verdict | Alternative if avoiding |
| --- | --- | --- |
| Migrating an existing app to Compose | ✅ Interop, leaf-first | A full rewrite — almost never justifiable |
| New screen in a mostly-View app | ✅ `ComposeView` at the Fragment root with the view-lifecycle strategy | A new XML screen if the team has no Compose experience yet |
| Map, camera preview, ad view, third-party chart | ✅ `AndroidView` | Waiting for a Compose-native equivalent that may never arrive |
| Every row of a long RecyclerView | 🟡 Measure first | Migrate the whole list to `LazyColumn` in one step instead |
| Embedding an entire legacy XML screen temporarily | ✅ `AndroidViewBinding` | Rewriting the screen if it is small |
| Compose scrollable under a View `AppBarLayout` | ✅ `rememberNestedScrollInteropConnection()` | Moving the app bar into Compose too |
| Theming bridge | 🟡 Shared token source | Duplicating values by hand and accepting drift (Accompanist adapters are 🔴 deprecated) |
| Navigation layer | ❌ Migrate last | Keep Fragment/Navigation-component navigation until screens are Compose |

See `04-compose-internals-and-state.md` for what happens inside the composition once the boundary is crossed.

### 10 · 🔍 How to observe it

- Layout Inspector shows the View hierarchy and, inside a `ComposeView`, the Compose node tree with recomposition counts — the fastest way to confirm the boundary is where you think it is.
- LeakCanary is the definitive check for the `ViewCompositionStrategy` mistake: navigate away from a Fragment hosting a `ComposeView` and back several times; a retained `Composition` or view-lifecycle reference is the signal.
- Perfetto: composition and recomposition work appears on the main thread under the frame's `traversal`/`draw` slices; a `ComposeView`-per-row list shows the cost multiplied per bind.
- Compose's recomposition-count tooling (Layout Inspector's recomposition counts, or the `Modifier` debug flags) reveals whether `update` in an `AndroidView` is running more often than intended.
- Log in `factory` and `onRelease` with an instance hash; a factory that runs on every scroll means pooling is not being honoured.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views>
- <https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views#compose-in-recyclerview>
- <https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/views-in-compose>
- <https://developer.android.com/reference/kotlin/androidx/compose/ui/platform/ViewCompositionStrategy>
- <https://developer.android.com/develop/ui/compose/migrate/strategy>

---

## Data Binding 🔵

### 1 · In one line
Data Binding lets you write small expressions in the XML, such as `android:text="@{order.title}"`, and updates the view when the value changes. It is still supported, but not recommended for new screens.

### 2 · The problem it solves
In 2015 a screen with 40 views needed 40 lines of `titleView.text = order.title`, and again on every update. Data Binding moved them into the layout: the layout says what it shows, and generated code keeps it current. A form field could even write back into your object, with `@={}`.

It was a real step forward. What went wrong was not the idea but working with it. Mistakes in an expression are reported in generated code, logic hidden in XML cannot be tested, and builds became slower. Compose later offered the same idea in Kotlin, with a compiler that understands it.

You will need this section when you inherit an app that uses it.

### 3 · Example
Three pieces: functions that teach the XML new attributes, a layout that uses them, and the same decision moved out of the XML into Kotlin, where a test can reach it. `StarRatingView` is the custom view from earlier in the chapter.

```kotlin
// A BindingAdapter is the one part of Data Binding that ages well: it is just a typed
// extension point for an XML attribute, and it is unit-testable.
@BindingAdapter(value = ["imageUrl", "imagePlaceholder"], requireAll = false)
fun ImageView.bindImageUrl(imageUrl: String?, placeholder: Drawable?) {
    load(imageUrl) {                      // coil-kt
        placeholder(placeholder)
        crossfade(true)
    }
}

// Two-way binding for a custom view needs all three pieces; getting one wrong loops forever.
@BindingAdapter("rating")
fun StarRatingView.setRatingValue(value: Int) {
    if (rating != value) rating = value   // ← the guard that prevents the write/read/write loop
}

@InverseBindingAdapter(attribute = "rating", event = "ratingAttrChanged")
fun StarRatingView.getRatingValue(): Int = rating

@BindingAdapter("ratingAttrChanged")
fun StarRatingView.setRatingListener(listener: InverseBindingListener?) {
    onRatingChanged = listener?.let { inverse -> { _: Int -> inverse.onChange() } }
}
```

```xml
<!-- The layout root must be <layout>; everything else is the ordinary hierarchy. -->
<layout xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:app="http://schemas.android.com/apk/res-auto">

    <data>
        <import type="android.view.View" />
        <variable name="review" type="com.example.reviews.ReviewUiState" />
    </data>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical">

        <ImageView
            android:layout_width="48dp"
            android:layout_height="48dp"
            app:imageUrl="@{review.avatarUrl}"
            app:imagePlaceholder="@{@drawable/avatar_placeholder}" />

        <!-- ❌ This is the pattern to avoid: presentation logic that no test can reach. -->
        <TextView
            android:id="@+id/verified_badge"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:visibility="@{review.verified ? View.VISIBLE : View.GONE}"
            android:text="@string/verified" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@{review.body}" />
    </LinearLayout>
</layout>
```

```kotlin
// ✅ The same decision, in Kotlin, where it is testable and refactorable.
// UiState is produced by the ViewModel; the view only renders it. Remove the
// android:visibility expression from the XML when you do this.
data class ReviewUiState(
    val avatarUrl: String?,
    val body: String,
    val verified: Boolean,
) {
    val badgeVisible: Boolean get() = verified   // one place, unit-testable
}

binding.verifiedBadge.isVisible = state.badgeVisible
```

> 🔴 **Kotlin synthetics are gone.** `kotlin-android-extensions` (`import kotlinx.android.synthetic.main.activity_main.*`) was deprecated in Kotlin 1.4.20 and removed in Kotlin 1.8. Synthetic references were not lifecycle-aware and did not model layout-variant nullability safely. View Binding replaced them with a generated class scoped to one layout and its actual variants.

### 4 · Why it was designed this way
Two constraints shaped it:

- **Expressions must be evaluated without reflection**, because reflection on every field read at 60 Hz is unacceptable. So the expressions are *compiled*: the annotation processor parses `@{user.firstName}` and emits Java that calls `user.getFirstName()` directly.
- **A property change must not re-run every expression in the layout.** So the generated class keeps a `long mDirtyFlags` bitmask, one bit per binding expression dependency, and `executeBindings()` re-evaluates only the flagged expressions.

That requires knowing the type of every variable at compile time, so Data Binding relies on AGP's generated-code pipeline rather than runtime reflection. It has not moved to KSP. On AGP 9's built-in Kotlin, do not apply the incompatible `org.jetbrains.kotlin.kapt` plugin merely because Data Binding is enabled; processors that independently still require KAPT use AGP's `com.android.legacy-kapt` compatibility plugin.

### 5 · 🏗️ How it works internally

**Layout compilation.** A layout whose root is `<layout>` is processed in two stages. AGP strips the `<data>` block and the `@{}` expressions, writes a plain layout with generated `android:tag` values identifying each bound view, and emits a "layout info" XML. The annotation processor then reads that info and generates `FragmentOrderBinding` extends `ViewDataBinding`, whose constructor uses `mapBindings()` to resolve every view from those tags in a single traversal.

**Invalidation.** Each `<variable>` and each observable property gets a bit in `mDirtyFlags`. `setUser(user)` sets the variable's bit and calls `requestRebind()`, which posts a `Choreographer` frame callback (or a `Handler` message on older APIs). Multiple property changes in the same frame therefore coalesce into **one** `executeBindings()` call. `executeBindings()` tests each flag and calls only the affected setters.

**Observability sources** — three, all funnelling into the same flags:

| Source | Mechanism |
|---|---|
| `BaseObservable` + `@Bindable` | `notifyPropertyChanged(BR.firstName)` sets the matching bit |
| `ObservableField<T>` / `ObservableInt` | the field itself is a `BaseObservable` |
| `LiveData` / `StateFlow` via `binding.lifecycleOwner` | the binding registers as an observer and sets the bit on emission |

**`@BindingAdapter`.** A `static`/top-level function annotated `@BindingAdapter("imageUrl")` claims the XML attribute `app:imageUrl` for the receiver view type. The generated code calls it directly. Multi-attribute adapters (`@BindingAdapter(value = ["imageUrl", "placeholder"], requireAll = false)`) let one adapter see several attributes at once.

**Two-way binding (`@={}`)** needs a triple: a `@BindingAdapter` to write the view, an `@InverseBindingAdapter` to read it, and an `@InverseBindingMethod`/listener to know *when* it changed. For stock widgets the framework ships these; for custom views you write all three, and a mistake produces an infinite write→read→write loop.

**Why Google's guidance moved on.** Honest reasons, in order of impact:

1. **Generated-code cost.** Data Binding cannot use KSP, and its layout/expression compilation adds generated sources and build tasks. Measure the actual Data Binding tasks in your build rather than assuming that the ordinary Kotlin KAPT plugin was applied to the whole module. (Epoxy's KSP processor does not support its Data Binding-backed model path.)
2. **Opaque errors.** A typo in an expression surfaces as a Java compile error inside generated code, pointing at a line number in a file you did not write.
3. **Logic in XML.** `@{user.isPremium ? View.VISIBLE : View.GONE}` is untestable, unrefactorable, and invisible to your unit tests.
4. **No null-safety.** Expressions are evaluated with Java semantics; Kotlin's type system does not extend into the XML.
5. **Compose exists.** Everything Data Binding gave you — declarative UI as a function of observable state — Compose gives with a real type system and real tooling.

### 6 · ⚠️ Caveats & gotchas
- Forgetting `binding.lifecycleOwner = viewLifecycleOwner` means `LiveData` in expressions never updates — and there is no error, just a static UI.
- Setting `binding.lifecycleOwner = this` in a **Fragment** (instead of `viewLifecycleOwner`) reintroduces the classic Fragment leak, this time inside the binding runtime.
- Binding execution is normally scheduled. If `onBindViewHolder` must synchronously measure or otherwise inspect values just assigned through Data Binding, call `executePendingBindings()` first; it is not universally required for every row bind.
- Expressions with side effects run on every rebind, including rebinds caused by unrelated flags.
- `@BindingAdapter` attributes are visible across module dependencies. Overlapping names/signatures can make adapter selection ambiguous or bind to a more-specific overload than expected; namespace custom attributes deliberately.
- Two-way binding without an equality guard in the setter produces an infinite rebind loop that presents as 100% main-thread CPU.
- Data Binding and View Binding can coexist in one module. With AGP 9 built-in Kotlin, use `com.android.legacy-kapt` only for separate annotation processors that still need KAPT; enabling Data Binding alone is not a reason to apply it.

### 7 · 🧠 Misconceptions
- **"Data Binding uses reflection."** It does not. Expressions are compiled to direct calls; that is the whole point of the annotation processor.
- **"Data Binding is deprecated."** It is not deprecated — it is *de-emphasised*. It still builds, still ships, still receives compatibility fixes. Google's guidance simply points new work elsewhere.
- **"Two-way binding gives you MVVM."** It gives you a data path. Without a `ViewModel` that owns state, `@={}` just moves mutable state into the XML.
- **"Every property change re-runs the whole layout."** The dirty-flag bitmask means only flagged expressions re-evaluate, and only once per frame.
- **"You need `<layout>` to use `@BindingAdapter`."** True — binding adapters are only invoked by generated binding code. There is no way to use them from View Binding.
- **"Migrating off Data Binding means rewriting the screen."** Usually it means deleting `<layout>`/`<data>`, moving expressions into Kotlin, and switching to View Binding — mechanical, and it can be done one layout at a time.

### 8 · ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Compiled expressions: no reflection, direct setter calls. | No KSP path; layout/expression code generation adds opaque build work and generated sources. |
| Dirty-flag invalidation coalesces N property changes into one binding pass per frame. | Errors surface inside generated Java, not your source. |
| Two-way binding removes a `TextWatcher` per form field. | Two-way binding for custom views needs three coordinated annotations and loops if wrong. |
| `@BindingAdapter` is a clean, testable extension point for XML attributes. | Adapters are globally scoped by attribute name; cross-module collisions are silent. |
| Automatic `LiveData`/observable wiring removes manual observer boilerplate. | Wrong lifecycle owner reintroduces the Fragment view leak inside the runtime. |
| Mature, stable, still supported. | Logic in XML is untestable and invisible to refactoring tools. |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Instead of |
|---|---|---|
| New View-based screen | View Binding + Kotlin | enabling Data Binding |
| New screen, no legacy constraint | Compose | Data Binding |
| Existing app already fully on Data Binding | keep it; migrate opportunistically per layout | a big-bang rewrite |
| You want a reusable XML attribute (`app:imageUrl`) | a custom view property, or set it in Kotlin | adopting Data Binding for one adapter |
| Long forms with many two-way fields, already in Data Binding | keep `@={}` | hand-rolling `TextWatcher`s |
| Module build time dominated by Data Binding tasks | migrate Data Binding layouts incrementally | guessing from aggregate KAPT time |
| Any layout logic more complex than a null check | a `UiState` property in the ViewModel | a ternary in XML |

### 10 · 🔍 How to observe it
- Read the generated binding under `app/build/generated/data_binding_base_class_source_out/…` and the `executeBindings()` body — the `mDirtyFlags` tests show exactly which expressions re-run for a given property.
- **`./gradlew assembleDebug --scan`** (or `--profile`) attributes time to the actual Data Binding and compilation tasks; compare the same module with and without representative Data Binding layouts instead of assuming a `kaptDebugKotlin` task exists.
- An infinite two-way loop shows as a permanently busy main thread in the CPU profiler with `ViewDataBinding.executeBindings` on top of the stack.
- Log inside a `@BindingAdapter` to confirm it is actually being invoked — a silently unused adapter usually means an attribute-name mismatch.
- LeakCanary catches the `binding.lifecycleOwner = this` Fragment variant with `ViewDataBinding` in the retention path.

### 11 · 📚 References
- <https://developer.android.com/topic/libraries/data-binding>
- <https://developer.android.com/topic/libraries/data-binding/binding-adapters>
- <https://developer.android.com/topic/libraries/data-binding/two-way>
- <https://developer.android.com/topic/libraries/view-binding/migration>
- <https://developer.android.com/build/migrate-to-built-in-kotlin>

---

## Airbnb Epoxy 🔵

### 1 · In one line
Epoxy is a library on top of RecyclerView. You list the pieces of a screen in one function, `buildModels()`, and it works out the row types and the changes. For new screens, Compose is usually simpler.

### 2 · The problem it solves
A holiday listing shows photos, a title, the host, a grid of amenities, reviews and a map, all in one scrolling page. In plain RecyclerView each kind of piece needs a number, a branch when a row is created, a branch when it is filled, and a rule for comparing it. Adding one piece means editing five places. Airbnb had hundreds of such screens.

With Epoxy each piece is a small class, a **model**, that knows its layout and its data. The screen is a function that lists models in order. When the data changes, the function runs again, and Epoxy compares the new list of models with the old one. If that reminds you of Compose, it should. It is the same idea, some years earlier, built on Views.

### 3 · Example
One model, and the controller that lists the screen. `listingHeader`, `reviewRow` and `loadingRow` are functions that Epoxy generates from your models. `id(…)` gives each piece an identity, like `key` in Compose. The models for the photos, reviews and loading row are written in the same way and left out here.

```kotlin
@EpoxyModelClass(layout = R.layout.item_listing_header)
abstract class ListingHeaderModel : EpoxyModelWithHolder<ListingHeaderModel.Holder>() {

    @EpoxyAttribute lateinit var title: String
    @EpoxyAttribute var superhost: Boolean = false

    // Listeners must be marked DoNotHash, or a new lambda instance on every
    // buildModels() would make equals() false and force a needless rebind.
    @EpoxyAttribute(EpoxyAttribute.Option.DoNotHash)
    var onShareClicked: (() -> Unit)? = null

    override fun bind(holder: Holder) {
        holder.title.text = title
        holder.badge.isVisible = superhost
        holder.share.setOnClickListener { onShareClicked?.invoke() }
    }

    override fun unbind(holder: Holder) {
        holder.share.setOnClickListener(null)
    }

    class Holder : EpoxyHolder() {
        lateinit var title: TextView
        lateinit var badge: ImageView
        lateinit var share: Button
        override fun bindView(itemView: View) {
            title = itemView.findViewById(R.id.title)
            badge = itemView.findViewById(R.id.superhost_badge)
            share = itemView.findViewById(R.id.share)
        }
    }
}

class ListingController(
    private val onShare: () -> Unit,
    private val onReviewClicked: (String) -> Unit,
) : TypedEpoxyController<ListingUiState>() {

    override fun buildModels(state: ListingUiState) {
        listingHeader {
            id("header", state.listingId)
            title(state.title)
            superhost(state.isSuperhost)
            onShareClicked(onShare)
        }

        carousel {
            id("photos", state.listingId)
            models(state.photos.map { photo ->
                ListingPhotoModel_().id(photo.id).url(photo.url)
            })
        }

        state.reviews.forEach { review ->
            reviewRow {
                id(review.id)
                author(review.author)
                body(review.body)
                onClick { _ -> onReviewClicked(review.id) }
            }
        }

        if (state.isLoadingMore) {
            loadingRow { id("loading") }
        }
    }
}

// In the fragment:
// epoxyRecyclerView.setController(controller)
// controller.setData(uiState)
```

### 4 · Why it was designed this way

Three deliberate decisions:

**Models are value objects with generated `equals`/`hashCode`.** Diffing only works if "is this model unchanged?" is cheap and correct. Rather than trusting developers to write `equals`, Epoxy's annotation processor generates it from `@EpoxyAttribute`-marked fields. This is the load-bearing design choice: correct diffing falls out of codegen instead of discipline.

**`buildModels()` is a re-run, not a mutation.** The controller re-declares the whole list on every state change, and Epoxy diffs. That is a declarative UI model built on an imperative widget — years before Compose. It trades CPU (rebuilding model objects) for correctness (you can never forget a `notifyItemChanged`).

**Codegen over reflection.** Every alternative that reached for reflection paid for it at runtime on Android's constrained devices. Epoxy pays at build time instead — which is also its biggest cost today.

### 5 · 🏗️ How it works internally

**The model layer.** Two authoring styles:

- `@EpoxyModelClass` on an abstract `EpoxyModel<V>` subclass, with `@EpoxyAttribute` on each data field. The processor generates a concrete `<Name>Model_` with fluent setters, `equals`, `hashCode`, and a generated extension function for the DSL.
- `@ModelView` on a custom `View` subclass, with `@ModelProp` on setter methods and `@CallbackProp` on nullable listener setters. The processor synthesises the model class from the view — no model class written by hand at all.

Key runtime and build mechanics:

- **Generated naming.** Generated classes are named with a trailing underscore (`ListingHeaderModel_`, `ListingPhotoModel_`) precisely so the DSL reads as a builder call.
- **The controller.** `EpoxyController.buildModels()` is your declaration site. You never call it directly; you call `requestModelBuild()` and the controller schedules it. `TypedEpoxyController<T>` (and its 2- and 3-argument variants) adds `setData(...)`, which stores the data and requests a build in one step.
- **The diffing pipeline.** After `buildModels()` produces a new list, the controller compares it with the previous list. Models are matched by their stable `id` (assigned explicitly via `id(...)` or derived from the data); content equality comes from the generated `equals`. The result is dispatched as granular `notifyItemInserted/Removed/Moved/Changed` calls to the internal adapter. Epoxy also supports moving both the model-building and the diffing work off the main thread by supplying background handlers to the controller — configured through the async-utility helpers rather than by overriding anything.
- **View types come from layout resources.** `getItemViewType()` returns the model's layout resource id, so two models sharing a layout automatically share pool entries. No integer constants, no collisions.
- **`EpoxyRecyclerView`** is a `RecyclerView` subclass with Airbnb-oriented defaults: a shared (unbounded by default) `RecycledViewPool` across instances in the same activity, automatic adapter removal after detach by default, a `withModels { }` convenience DSL, and item-spacing helpers. The shared pool is cleared when the activity is destroyed, not on every detach. `Carousel` extends it for horizontal rows and exposes `numViewsToShowOnScreen`.
- **`EpoxyVisibilityTracker`** attaches to a RecyclerView and delivers percentage-visibility callbacks per model — the impression-tracking primitive Airbnb needed for analytics.
- **KSP vs KAPT.** Epoxy supports KSP, and 5.2.0 added KSP2 support; 5.2.1 fixed multiple-processing-round issues in that KSP2 path. One documented gap remains: Epoxy models backed by Android Data Binding are not supported by Epoxy's KSP processor. Such models need Epoxy's KAPT path (with `com.android.legacy-kapt` under AGP 9 built-in Kotlin), while non-Data-Binding models can use KSP.

### 6 · ⚠️ Caveats & gotchas

- **Every model needs a stable, unique id.** Duplicate ids throw during a model build (`IllegalStateException`); position-derived ids make identity shift on insertion. Use a domain id, optionally namespaced with `id(prefix, entityId)`.
- **Lambdas break `equals` unless marked `DoNotHash`.** A `{ onShare() }` literal is a fresh instance on every `buildModels()`, so the generated `equals` returns false and every model rebinds on every state change. This is the single most common Epoxy performance bug.
- **`buildModels()` runs a lot.** It must be pure and cheap: no I/O, no formatting-heavy work, no allocation of large objects. Any expensive derivation belongs in the ViewModel, before `setData()`.
- **Build-time cost is real.** Epoxy generates code across the model layer. Its KAPT path incurs stub-generation overhead; KSP/KSP2 avoids that path for supported model styles, but not for Epoxy's Data Binding-backed models.
- **Epoxy Data Binding models are not supported by its KSP processor.** If those models remain, keep the compatible KAPT path for them or replace the model style before completing a KSP-only migration.
- **`unbind()` is not guaranteed to be symmetric with `bind()` in every recycling path.** Treat it as a best-effort cleanup hook: clear listeners and cancel image loads there, but do not put correctness-critical state teardown in it alone.
- **Nested carousels need pool sharing.** `EpoxyRecyclerView` shares a pool by activity context; plain nested `RecyclerView`s inside Epoxy models do not. Mixing the two silently loses the sharing.
- **Project status.** The GitHub repository is not archived. Release 5.2.0 added KSP2 support in November 2025 and 5.2.1 fixed KSP2 processing-round issues in January 2026. Release cadence is modest, but the public evidence does not support labelling it "maintenance mode" or abandoned.

### 7 · 🧠 Misconceptions

- **"Epoxy replaces RecyclerView."** It *wraps* it. Underneath is a normal `RecyclerView`, a normal adapter, a normal `RecycledViewPool`. Every performance rule from the cache and performance sections still applies — Epoxy just generates the boilerplate.
- **"Epoxy is slow simply because it rebuilds models."** Pure model construction is usually cheaper than inflation/binding, but it is not free and depends on the work inside `buildModels()`. Broken equality that causes unnecessary rebinding is often the larger runtime cost.
- **"Epoxy does its own diffing algorithm."** It does its own *matching* by model id and equality, then dispatches standard granular notifications. It is a diff, not a rendering engine.
- **"It is archived or abandoned."** It is neither: the repository is not archived and shipped 5.2.1 in January 2026. The concrete limitation to plan around is the unsupported Data Binding model path in Epoxy's KSP processor, not an invented project-status label.
- **"Groupie is the modern alternative."** Groupie is a lighter, runtime-only (no codegen) library for the same problem — `Item`/`Group` classes registered with a `GroupieAdapter`. It is simpler to adopt and has no build-time cost, but you write `equals`/`getId` yourself, and it is likewise a View-system solution in a Compose world. It is a reasonable choice if you need heterogeneous lists *today* in a View codebase and cannot afford annotation processing.

### 8 · ✅❌ Pros & cons

| ✅ Advantage | ❌ Real cost |
| --- | --- |
| Heterogeneous lists without hand-written view types, casts or `when` chains | Code generation across the model layer — measurable build-time tax |
| Generated `equals`/`hashCode` makes correct diffing the default | Silent correctness cliff when a field is a lambda and `DoNotHash` is forgotten |
| Declarative `buildModels()` — add a section in one line | New DSL, new lifecycle (`bind`/`unbind`/`onViewAttached`), new mental model to teach |
| `@ModelView` generates models from plain custom views | Two authoring styles in one codebase unless you standardise |
| Built-in visibility tracking for impressions | Non-trivial API surface for something Compose does with `onGloballyPositioned` |
| Shared pools and carousel support out of the box | `EpoxyRecyclerView`'s implicit activity-scoped pool sharing is surprising when it misfires |
| Battle-tested at Airbnb scale; repository active through 5.2.1 | Data Binding-backed models block a KSP-only Epoxy processor setup |

### 9 · 🎯 When to use / avoid

| Situation | Verdict | Alternative if avoiding |
| --- | --- | --- |
| Existing Airbnb-style codebase already on Epoxy | ✅ Keep it; migrate screen-by-screen to Compose | — |
| New heterogeneous screen in a View-only codebase, annotation processing acceptable | 🟡 Defensible | `ConcatAdapter` + a sealed-class adapter; or Groupie for zero build cost |
| New project in 2026 | ❌ Avoid | `LazyColumn` — declarative lists are native now |
| Module you are actively migrating to KSP2 | ❌ Avoid if models use Data Binding | Rewrite those models without `<layout>`, or move the screen to Compose |
| Build times already a pain point | ❌ Avoid | Groupie (runtime-only) or plain RecyclerView |
| You need impression/visibility analytics on a View list | 🟡 `EpoxyVisibilityTracker` is genuinely convenient | A custom `OnScrollListener` computing visible rects |
| Simple homogeneous list | ❌ Overkill | `ListAdapter` + `DiffUtil` |

### 10 · 🔍 How to observe it

- Log inside `bind()`/`unbind()` with the model id. Bind calls firing on models whose data did not change is the `DoNotHash` bug, visible in one scroll.
- Enable Epoxy's debug logging on the controller (`setDebugLoggingEnabled(true)` in debug builds) to print the diff operations — insertions, removals, moves and changes — per build.
- Perfetto: trace `buildModels()` explicitly if needed, then correlate updates with `RV onBindViewHolder type=0x…` slices to see whether the diff avoided rebinds.
- Build-time impact: run `./gradlew assembleDebug --scan` or `--profile` and compare the Epoxy KSP/KAPT task duration for the UI module.
- Generated sources land in the module's build output under the KSP/KAPT generated directory — read the generated `*Model_` to confirm which fields participate in `equals`.

### 11 · 📚 References

- <https://github.com/airbnb/epoxy>
- <https://github.com/airbnb/epoxy/releases/tag/5.2.1>
- <https://github.com/airbnb/epoxy/wiki>
- <https://github.com/airbnb/epoxy/wiki/Configuration>
- <https://github.com/lisawray/groupie>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

## Lottie ✅

### 1 · In one line
Lottie plays animations that a designer made in Adobe After Effects. The animation is a data file, not a video.

### 2 · The problem it solves
The designer has made a lovely two-second tick for "Payment successful". How do you get it into the app?

As a video it is large and has a solid background. As a series of images it is larger still, and blurred on some screens. Rebuilt by hand in code, it takes days, never quite matches, and must be done again when the designer changes it. Android's own `AnimatedVectorDrawable` could play it, but no design tool exported to it in a useful way.

Lottie takes the middle road. A plug-in called Bodymovin exports the animation as a **description**: these shapes, these colours, at these moments. The library reads the description and draws it on the screen, sharp at any size. You can pause it, reverse it, or tie it to a finger. Pictures or masses of recorded movement in the file take most of those advantages away.

### 3 · Example
The tick, first in a View screen and then in Compose. `R.raw.checkout_success` is the exported file in `res/raw/`.

```kotlin
// View system
class CheckoutSuccessFragment : Fragment(R.layout.fragment_checkout_success) {

    override fun onViewCreated(
        view: View,
        savedInstanceState: Bundle?,
    ) {
        val binding = FragmentCheckoutSuccessBinding.bind(view)

        with(binding.successAnimation) {
            setAnimation(R.raw.checkout_success)
            repeatCount = 0
            // Retint the tick to the app's brand colour without a new export.
            addValueCallback(
                KeyPath("Tick", "**"),
                LottieProperty.COLOR_FILTER,
            ) { SimpleColorFilter(requireContext().getColor(R.color.brand_green)) }

            addAnimatorListener(object : AnimatorListenerAdapter() {
                override fun onAnimationEnd(animation: Animator) {
                    findNavController().navigate(CheckoutSuccessFragmentDirections.toOrder())
                }
            })
            playAnimation()
        }
    }
}

// Compose
@Composable
fun CheckoutSuccessAnimation(
    modifier: Modifier = Modifier,
    onFinished: () -> Unit,
) {
    val composition by rememberLottieComposition(
        LottieCompositionSpec.RawRes(R.raw.checkout_success),
    )
    val progress by animateLottieCompositionAsState(
        composition = composition,
        iterations = 1,
    )
    val currentOnFinished by rememberUpdatedState(onFinished)

    // Wait once for the end, instead of restarting an effect on every frame.
    LaunchedEffect(Unit) {
        snapshotFlow { progress }.first { it >= 1f }
        currentOnFinished()
    }

    LottieAnimation(
        composition = composition,
        progress = { progress },
        modifier = modifier.size(160.dp),
    )
}
```

### 4 · Why it was designed this way

- **JSON, not a binary format.** Bodymovin's output is a plain, versioned, human-inspectable description. That made cross-platform parity feasible — the same file drives Android, iOS, Web and React Native — and let the format evolve without a compiler toolchain.
- **Runtime interpretation, not codegen.** Lottie could have generated Kotlin drawing code at build time. It does not, because the whole value proposition is that a designer can drop in a new JSON file and ship it — including over the network, from a CDN, without an app release.
- **Rendering onto `Canvas` with the standard 2D primitives.** Using `Path`, `Paint`, `Matrix`, `saveLayer` and friends means Lottie inherits hardware acceleration and works on every API level the library supports, rather than requiring a custom GPU pipeline.
- **A separate Compose artifact.** `lottie-compose` is not a wrapper around `LottieAnimationView`; it is a Compose-idiomatic API over the same composition/drawable core, so state hoisting and recomposition work naturally.

> 💡 **Project maintenance note:** As stated in the project's own README, Lottie for Android is maintained on nights and weekends. It is widely used and stable, but you should not expect enterprise-grade response times on issues.

### 5 · 🏗️ How it works internally

**The pipeline**

```mermaid
flowchart LR
    AE["After Effects composition"] -->|Bodymovin export| JSON["animation.json / .lottie"]
    JSON -->|LottieCompositionFactory parse| COMP["LottieComposition<br/>layers · shapes · masks · keyframes"]
    COMP --> DRAW["LottieDrawable"]
    DRAW -->|"Canvas ops: Path, Paint, Matrix, saveLayer"| SURF["View / Compose canvas"]
    DRAW -->|frame ticks| ANIM["ValueAnimator-driven progress 0f..1f"]
    ANIM --> DRAW
```

- **Parsing.** `LottieCompositionFactory` reads the JSON (from `res/raw`, `assets`, a `URL`, an `InputStream` or a `.lottie` zip) and produces a `LottieComposition`: the frame rate, start/end frame, bounds, and a list of layer models. Parsing is off the main thread and returns a `LottieTask` you observe; the Compose API wraps this as `rememberLottieComposition(LottieCompositionSpec.RawRes(...))`.
- **The layer model.** Bodymovin emits several layer kinds — shape layers (the common case), image layers, text layers, solid layers, null layers used purely as transform parents, and precomps (a composition nested inside another). Each layer carries a transform (anchor, position, scale, rotation, opacity), an in/out frame range, an optional parent index, optional masks, and an optional matte relationship with the layer below.
- **Shapes and keyframes.** A shape layer contains shape groups: paths (`ShapePath`), primitives (rectangle, ellipse, polystar), fills, strokes, gradients, trim paths, and transform modifiers. Every animatable property is stored as either a static value or a keyframe list with interpolators. At draw time Lottie evaluates each property at the current frame, builds the `Path`, applies the accumulated `Matrix` from the layer's parent chain, and issues `canvas.drawPath(path, paint)`.
- **Masks and mattes** are implemented with `canvas.saveLayer()` plus `PorterDuffXfermode` — the same technique you would use by hand, and the same cost: an off-screen buffer per masked layer.
- **Animation driving.** `LottieDrawable` owns a `ValueAnimator` producing a normalised progress in `0f..1f`, mapped to a frame. `LottieAnimationView` is a thin `AppCompatImageView` subclass that hosts the drawable and exposes XML attributes (`lottie_rawRes`, `lottie_autoPlay`, `lottie_loop`, `lottie_speed`). In Compose, `animateLottieCompositionAsState` produces the progress and `LottieAnimation(composition, progress)` draws it — progress is hoisted state, so you can drive it from a gesture or a transition.
- **Caching.** `LottieCompositionFactory` keeps a small in-memory LRU of parsed compositions keyed by the string you supply (`rawRes_123`, an asset name, or a URL). Network animations additionally use a disk cache. `LottieCompositionFactory.clearCache(context)` empties it. Re-parsing a large composition is the expensive part; the cache is what makes repeated use cheap.
- **Dynamic properties.** `KeyPath` + `addValueCallback` lets you retarget a named layer's colour, opacity or transform at runtime — the mechanism behind "tint this animation to the user's theme colour" without a new export.

### 6 · ⚠️ Caveats & gotchas

- **JSON size is APK size and parse time.** A carelessly exported composition can be megabytes: designers leave in hidden layers, uncompressed embedded bitmaps, and thousands of auto-generated keyframes from a converted raster sequence. Always inspect the file size and layer count before shipping; ask for a re-export rather than accepting a 3 MB "animation".
- **Layer and path complexity drive per-frame cost, not file size alone.** Static geometry can be cached, but animated properties/paths must be evaluated and visible content still produces Canvas work each frame.
- **Masks and mattes use off-screen layer compositing.** Their buffers/blends add fill and memory cost over the affected bounds, so several large masked or matted layers can miss frame budget despite simple-looking artwork.
- **Hardware vs software is composition- and device-dependent.** Hardware is generally faster. Software mode rasterises through Lottie's bitmap path and can win for some mask/matte-heavy compositions, but an animation still redraws as progress changes — the work is not done "once." `RenderMode.AUTOMATIC` uses heuristics (including mask/matte count and old-API limitations); benchmark before overriding it.
- **Merge paths are experimental and off by default.** They use API-19+ path operations and are not restricted to software rendering. In Views call `enableMergePathsForKitKatAndAbove(true)` (or the corresponding XML attribute); in Compose pass `enableMergePaths = true` to `LottieAnimation`. Enable them only for assets that need them and verify the output.
- **Infinite background animations are a battery and jank tax.** A looping animation keeps a `Choreographer` callback and the whole draw pipeline awake indefinitely. Pause it when the view is not visible — and in a RecyclerView item, pause in `onViewDetachedFromWindow`.
- **After Effects support is not complete.** Expressions, some effects, and certain text/3D features may be omitted or differ. Lottie Android 6.7.0 added **initial** 3D-animation support, so neither "all 3D works" nor "3D is unsupported" is accurate. Review the exported asset on target devices.
- **Text layers need font mapping.** Fonts referenced by the composition must be provided via `setFontAssetDelegate`/`fontMap`, or Lottie falls back and the layout shifts.
- **Cache keys are yours to manage.** Loading the same URL with different cache keys parses twice; loading different content with the same key serves stale animation.
- **In lists, Lottie animations must be cancelled on recycle.** An animating drawable held by a recycled view holder keeps ticking and keeps a reference to the item.

### 7 · 🧠 Misconceptions

- **"Lottie renders a video."** It evaluates a composition and issues Canvas drawing operations each frame; image layers may still draw decoded bitmaps. It does not decode a video frame stream, and only the vector portions scale losslessly.
- **"Lottie is always cheaper than a GIF."** Cheaper in *bytes*, usually. Not necessarily cheaper in *CPU/GPU per frame* — a complex composition with mattes can cost far more per frame than blitting decoded bitmaps.
- **"It runs on the GPU, so it's free."** Path rasterisation is real work, and every mask/matte adds an off-screen layer. Hardware acceleration changes where the work happens, not whether it happens.
- **"`AnimatedVectorDrawable` is obsolete."** For a small, engineer-authored, state-driven icon transition (play↔pause, hamburger↔back, checkbox tick), AVD is smaller, has zero dependencies, integrates with drawable state and is cheaper per frame. Lottie wins when a *designer* authors the motion and it is non-trivial.
- **"`rememberLottieComposition` blocks."** It returns a `LottieCompositionResult` immediately with a `null` composition and updates when parsing finishes. Rendering `LottieAnimation` with a null composition simply draws nothing — handle the empty state rather than assuming it is ready.
- **"Setting `progress` manually and running the animator can be combined."** They fight: the animator overwrites your value on the next tick. Drive it one way or the other.

### 8 · ✅❌ Pros & cons

| ✅ Advantage | ❌ Real cost |
| --- | --- |
| Designer-authored motion ships as an asset — no engineer reimplementation | Quality depends entirely on export hygiene; a bad export is a performance incident |
| Vector-only exports can be compact, scalable, and alpha-preserving | Embedded images/keyframe bloat erase the size benefit; path cost scales with complexity |
| Same JSON on Android, iOS, Web — one source of truth | Feature gaps remain; 3D support is explicitly initial rather than complete |
| Scrubbable, reversible, speed-controllable, state-drivable | Mixing manual `progress` with the animator produces fighting updates |
| Runtime tinting/retargeting via `KeyPath` + `addValueCallback` | `KeyPath` strings are stringly-typed against the designer's layer names — renames break silently |
| Animations can be updated over the network without an app release | Introduces caching, versioning and failure-mode handling you must design |
| First-class Compose artifact (`lottie-compose`) | Two APIs to keep straight in a mixed codebase |
| Mature, widely deployed | Maintained "nights and weekends" — no SLA on issues |

### 9 · 🎯 When to use / avoid

| Situation | Verdict | Alternative if avoiding |
| --- | --- | --- |
| Designer-authored celebration, onboarding illustration, empty-state motion | ✅ Lottie | Static illustration if motion is decorative only |
| Small state-driven icon morph (play↔pause, check tick) | ❌ Avoid | `AnimatedVectorDrawable`, or `animate*AsState` in Compose |
| Simple fade / slide / scale of existing UI | ❌ Avoid | `ViewPropertyAnimator`, `MotionLayout`, or Compose transitions |
| Animation that must change without an app release | ✅ Lottie from a CDN with a disk cache | Remote-config-driven static assets |
| Animation inside every RecyclerView row | 🟡 Only if tiny, and pause on detach | A static drawable; animate only the focused row |
| Continuous background/ambient animation | ❌ Avoid | A short loop played on interaction, or a static asset |
| Complex composition with many mattes on low-end devices | 🟡 Measure both render modes first | Ask for a simplified re-export |
| Compose-only codebase | ✅ `lottie-compose` | Compose's own animation APIs for anything an engineer can express |

### 10 · 🔍 How to observe it

- Check the raw asset first: file size on disk, and open the JSON to count entries in the `layers` array. That two-minute check catches most Lottie performance incidents before they ship.
- Perfetto/`Choreographer` trace during playback: look for `draw` slices growing while the animation runs. `saveLayer` pressure shows up as a spike in GPU work per frame.
- `adb shell dumpsys gfxinfo <package> framestats` before/during the animation gives you a direct frame-time comparison.
- GPU overdraw debug (Developer options → Debug GPU overdraw) reveals mattes and stacked semi-transparent layers.
- A/B `RenderMode.HARDWARE` vs `RenderMode.SOFTWARE` on the target low-end device and measure — the answer is composition-specific and counter-intuitive often enough to be worth the test.
- Log `composition.duration`, `composition.bounds` and layer count after parsing to confirm you loaded the asset you think you did.

### 11 · 📚 References

- <https://github.com/airbnb/lottie-android>
- <https://github.com/airbnb/lottie-android/releases/tag/v6.7.0>
- <https://airbnb.io/lottie/>
- <https://airbnb.io/lottie/#/android>
- <https://airbnb.io/lottie/#/android-compose>
- <https://developer.android.com/reference/android/graphics/drawable/AnimatedVectorDrawable>
- <https://developer.android.com/develop/ui/views/graphics/vector-drawable-resources>

---

## Exercises

**1. Do the arithmetic.** A vertical `LinearLayout` is exactly 1000 px wide and at most 1600 px high, with 20 px padding on every side. Its children are an `ImageView`, `match_parent` × 300 px, and a `TextView`, `wrap_content` × `wrap_content`, whose text needs 640 × 90 px. Write the limits each child receives, and all three final rectangles, if the `LinearLayout` itself has `layout_height="wrap_content"` and is placed at (0, 0).

**2. `invalidate()` or `requestLayout()`?** A custom chart view changes (a) the colour of its line; (b) its data, in the same area; (c) the size of its axis labels, in a view whose height is `wrap_content`; (d) its position during a slide-in animation.

**3. Find three bugs.**

```kotlin
override fun onBindViewHolder(holder: TaskHolder, position: Int) {
    val task = tasks[position]
    holder.title.text = task.title
    if (task.isLate) holder.title.setTextColor(Color.RED)
    holder.done.setOnCheckedChangeListener { _, checked -> onDone(tasks[position], checked) }
    holder.done.isChecked = task.isDone
}
```

**4. Count the rows.** Ten rows fit on the screen. The adapter has 2,000 items of one view type. Roughly how many times is `onCreateViewHolder` called while scrolling from top to bottom, and how many times `onBindViewHolder`? What would the first number be if the `RecyclerView` were inside a `NestedScrollView` with `wrap_content` height?

**5. Why does nothing change?** The user taps a heart. The heart does not fill until the phone is rotated.

```kotlin
fun onHeart(id: String) {
    val item = adapter.currentList.first { it.id == id }
    item.liked = !item.liked
    adapter.submitList(adapter.currentList.toList())
}
```

**6. Build it.** Write a screen with a `RecyclerView` of 200 generated names, a star that is tapped on and off, and a `ListAdapter`. Log every create and bind. Then check three things: the number of creates stops growing; one tap binds only that row; and after a rotation the list is where it was.

<details>
<summary>Answers</summary>

**1.** The inside is 1000 − 40 = 960 wide and at most 1600 − 40 = 1560 high. The image receives *exactly 960* × *exactly 300*. The text receives *at most 960* × *at most 1560 − 300 = 1260*, and answers 640 × 90. The `LinearLayout` needs 20 + 300 + 90 + 20 = 430, which is below its limit, so it is (0, 0) to (1000, 430). The image is (20, 20) to (980, 320), and the text (20, 320) to (660, 410).

**2.** (a) `invalidate()`. (b) `invalidate()`. (c) `requestLayout()`, because the height the view wants may change, and `invalidate()` as well, because a new layout does not promise a new drawing if the size turns out the same. (d) Neither; animate `translationX`, which is a property of the `RenderNode`.

**3.** First, red is never undone, so recycled rows stay red; set the colour in both cases. Second, the listener is replaced *before* `isChecked` is set, but it is live when `isChecked` changes, so filling a recycled row reports a change the user never made. Set the listener to `null`, then the value, then the listener. Third, `position` is captured when the row is filled, and is wrong after items are inserted or removed above. Use `holder.bindingAdapterPosition` at the moment of the tap, and check for `NO_POSITION`.

**4.** Creates: the ten visible rows plus a few for the cache, the pool and prefetch, so somewhere around 12 to 16, whatever the length of the list. Binds: about 2,000, one for each row that comes into view. Inside the `NestedScrollView`: all 2,000 created and bound before the first frame, because the list is asked how tall it would be without a limit.

**5.** The item object is changed in place. The old and the new list contain the *same* object, so `DiffUtil` compares it with itself and finds no difference. Rotation fills every row again, which hides the bug. Make `liked` a `val`, and submit `currentList.map { if (it.id == id) it.copy(liked = !it.liked) else it }`.

**6.** One solution. The layout is a `RecyclerView` with the id `people`, and a row has a `TextView` `name` and an `ImageView` `star`.

```kotlin
data class Friend(val id: Int, val name: String, val starred: Boolean)

class FriendsViewModel : ViewModel() {
    private val _friends = MutableStateFlow(List(200) { Friend(it, "Friend $it", false) })
    val friends: StateFlow<List<Friend>> = _friends.asStateFlow()

    // A new list, and a new object for the one that changed.
    fun toggle(id: Int) = _friends.update { all ->
        all.map { if (it.id == id) it.copy(starred = !it.starred) else it }
    }
}

object FriendDiff : DiffUtil.ItemCallback<Friend>() {
    override fun areItemsTheSame(oldItem: Friend, newItem: Friend) = oldItem.id == newItem.id
    override fun areContentsTheSame(oldItem: Friend, newItem: Friend) = oldItem == newItem
}

class FriendsAdapter(private val onStar: (Int) -> Unit) :
    ListAdapter<Friend, FriendsAdapter.Row>(FriendDiff) {

    class Row(view: View) : RecyclerView.ViewHolder(view) {
        val name: TextView = view.findViewById(R.id.name)
        val star: ImageView = view.findViewById(R.id.star)
    }

    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): Row {
        Log.d("List", "create")
        val view = LayoutInflater.from(parent.context).inflate(R.layout.row_friend, parent, false)
        return Row(view).also { row ->
            row.star.setOnClickListener {
                val position = row.bindingAdapterPosition
                if (position != RecyclerView.NO_POSITION) onStar(getItem(position).id)
            }
        }
    }

    override fun onBindViewHolder(holder: Row, position: Int) {
        Log.d("List", "bind $position")
        val friend = getItem(position)
        holder.name.text = friend.name
        holder.star.alpha = if (friend.starred) 1f else 0.2f      // set in both cases
    }
}

class FriendsActivity : AppCompatActivity(R.layout.activity_friends) {
    private val viewModel: FriendsViewModel by viewModels()

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val friendsAdapter = FriendsAdapter(viewModel::toggle).apply {
            stateRestorationPolicy = RecyclerView.Adapter.StateRestorationPolicy.PREVENT_WHEN_EMPTY
        }
        findViewById<RecyclerView>(R.id.people).apply {
            layoutManager = LinearLayoutManager(this@FriendsActivity)
            adapter = friendsAdapter
        }
        lifecycleScope.launch {
            repeatOnLifecycle(Lifecycle.State.STARTED) {
                viewModel.friends.collect(friendsAdapter::submitList)
            }
        }
    }
}
```

The first tap may also log one extra create. That is the default change animation, which fades from the old row to a second one and therefore needs a second holder. If creates keep growing, something prevents recycling; look for an animation still running on a row. If one tap binds every row, look at `areContentsTheSame`: the item is probably not a `data class`. If the position is lost, the data arrived after the first layout; set `stateRestorationPolicy = PREVENT_WHEN_EMPTY`, and keep the list in a `ViewModel`.

</details>

---

## Precise definitions

A reference list, to come back to. These words have exact meanings in the framework's source, and everyday use is often looser.

**Measure pass.** Each parent turns its own limit into a `MeasureSpec` for each child, and each child reports the size it wants through `setMeasuredDimension()`. The result is `measuredWidth` and `measuredHeight`, not the final bounds.

**Layout pass.** Parents assign the **final bounds** by calling `child.layout(l, t, r, b)`. The result is `left`, `top`, `width` and `height`. Often confused with measure.

**Draw pass.** Drawing commands are recorded. With hardware acceleration they go into a `RenderNode`'s display list, and **no pixels are produced on the UI thread**.

**`MeasureSpec`.** One 32-bit `Int` that holds a 2-bit mode (`UNSPECIFIED`, `EXACTLY`, `AT_MOST`) and a 30-bit size. It is a message from parent to child, not a property of the child.

**`RenderNode`.** A native object that holds a View's recorded display list, plus its position, scale, rotation, alpha, clip and elevation. Those properties can change **without recording the list again**.

**Display list.** The stored sequence of drawing commands produced by `View.draw()`. It is a list of instructions, not a picture.

**Layer (`setLayerType`).** An off-screen picture (a GPU texture or a `Bitmap`) into which part of the tree is drawn. Every view has a `RenderNode`; only some have a layer.

**Overdraw.** How many times one pixel is painted in a single frame. It is not the same as "too many views".

**Scrap.** A `ViewHolder` detached for a moment **during a layout pass**, and normally put straight back. If nobody asks for it, it is recycled. It is kept in `mAttachedScrap` or `mChangedScrap`.

**Cached (`mCachedViews`).** A `ViewHolder` that keeps its data and is found by adapter position. A valid hit normally skips `onBindViewHolder`; an update or invalid flag can force a bind.

**Recycled.** A `ViewHolder` returned to the `RecycledViewPool`. Its internal record is cleared, it is found only by `viewType`, and it is always bound again. The *views* are not cleaned; your binding must overwrite them.

**Idempotent bind.** `onBindViewHolder(holder, position)` gives the same look whatever the holder showed before. That needs every changeable property to be set, not only the ones that apply to this item.

**Stable ID.** A `long` from the adapter that identifies an *item* through changes and reordering. It is not the position, nor a hash of the contents.

**Payload.** An object passed through `notifyItemChanged(position, payload)` that says *which part* of an item changed. It reaches the three-argument `onBindViewHolder`.

**Predictive item animation.** RecyclerView lays out twice, once with the old data and once with the new, so that `ItemAnimator` can move items to and from places that were never on the screen together.

**Touch slop.** The distance in pixels a finger must move before the gesture counts as a drag and not a tap: `ViewConfiguration.scaledTouchSlop`, about 8 dp.

**Vsync.** The signal that says the screen is ready for its next frame.

**Jank.** A visible stutter, caused by one or more frames missing their deadline during motion: 16.7 ms at 60 Hz, 11.1 ms at 90 Hz, 8.3 ms at 120 Hz.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
| --- | --- | --- | --- |
| `View` / `ViewGroup` hierarchy | [Composite](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#composite) ✅ | `ViewGroup` *is-a* `View` and contains `View`s, so measure/layout/draw/touch recurse uniformly over leaves and containers with one interface. | Component = `View`, Composite = `ViewGroup`, Leaf = `TextView`/`ImageView`, Client = `ViewRootImpl` |
| Touch dispatch chain | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) ✅ | Recursive `dispatchTouchEvent` offers the request to eligible descendants while each ancestor can intercept or fall back to its own handler; a handled stream establishes the touch target. | Handlers = each `ViewGroup`/`View`, Request = `MotionEvent`, Successor link = parent/child edge, Terminator = a handler returning `true` |
| `RecyclerView.LayoutManager` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Positioning is a swappable algorithm object; `RecyclerView` keeps recycling and delegates all geometry. Swap linear→grid at runtime with no widget change. | Context = `RecyclerView`, Strategy = `LayoutManager`, Concrete = `LinearLayoutManager`/`GridLayoutManager`/`StaggeredGridLayoutManager` |
| `RecycledViewPool` | [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#object-pool) ✅ | Expensive `ViewHolder`s are kept for reuse instead of being garbage-collected, with an explicit per-type capacity and an explicit return path. | Pool = `RecycledViewPool`, Reusable = `ViewHolder`, Client = `Recycler`, Capacity policy = `setMaxRecycledViews(type, n)` |
| `RecyclerView.Adapter` | [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) ❌ **not** GoF Adapter | It does not make an incompatible interface usable by a client — nothing is being adapted *to* an expected interface. It creates view holders on demand and binds data into them. Closest fit is [Factory Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#factory-method) for `onCreateViewHolder` plus a data-source/binder role for `onBindViewHolder`. Name is historical (`ListAdapter` in `android.widget`). | Creator = `Adapter`, Factory method = `onCreateViewHolder`, Product = `ViewHolder`, Binder = `onBindViewHolder`, Data source = the backing list |
| `View` lifecycle hooks (`onMeasure`/`onLayout`/`onDraw`) | [Template Method](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#template-method) ✅ | `measure()`, `layout()` and `draw()` are fixed orchestration; subclasses override designated `on*` hooks and honour contracts such as calling `setMeasuredDimension()` and preserving relevant superclass widget behaviour. | Template = `measure`/`layout`/`draw`, Hooks = `onMeasure`/`onLayout`/`onDraw`, Concrete = every custom view |
| `ItemAnimator` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Change-animation policy is a replaceable object; `DefaultItemAnimator` is one implementation and setting `null` is another (no animations). | Context = `RecyclerView`, Strategy = `ItemAnimator`, Concrete = `DefaultItemAnimator`/custom |
| `DiffUtil.ItemCallback` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Identity and content equality are supplied as an algorithm object rather than baked into the list or the item type. | Context = `AsyncListDiffer`/`ListAdapter`, Strategy = `ItemCallback<T>`, Operations = `areItemsTheSame`/`areContentsTheSame`/`getChangePayload` |
| `ItemDecoration` | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) 🟡 | It adds visual responsibility (offsets, dividers, sticky headers) around items without changing them — decorator *in spirit*. But it does not wrap and re-implement the decorated object's interface; it is a registered draw/measure participant, so it fails the structural test. | Decorated = item views, Decorator = `ItemDecoration`, Hooks = `getItemOffsets`/`onDraw`/`onDrawOver` |
| Generated `*Binding` class | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) 🟡 | It presents one simple, typed surface over inflation plus a set of `findViewById` calls. It is generated rather than hand-designed and adds no behaviour, so it is a thin facade at best. | Facade = `FragmentXBinding`, Subsystem = `LayoutInflater` + `findViewById` + the view tree |
| `@BindingAdapter` | [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) ✅ | This one genuinely is GoF Adapter: it makes an arbitrary data type usable by an XML attribute whose expected interface (a setter with a specific signature) does not otherwise exist. | Target = the XML attribute contract, Adaptee = your data type/setter, Adapter = the static `@BindingAdapter` function |
| `EpoxyController.buildModels()` | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) 🟡 | Successive DSL calls assemble a complex product (the model list) step by step and a separate step produces the result. But there is no `Director`/product-representation separation, so it is builder-shaped DSL rather than textbook Builder. | Builder = `EpoxyController`, Steps = generated `*Model_` DSL calls, Product = the ordered model list |
| `LottieCompositionFactory` cache | [Flyweight](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#flyweight) 🟡 | One parsed `LottieComposition` is shared by every drawable that plays it, splitting intrinsic (layers, shapes, keyframes) from extrinsic state (current progress, colour filters). Sharing is a cache policy rather than an enforced factory invariant. | Flyweight = `LottieComposition`, Factory = `LottieCompositionFactory`, Extrinsic state = `LottieDrawable` progress and dynamic properties |
| `AndroidView` composable | [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) ✅ | It makes a mutable, imperative `View` usable by a client that expects a declarative composable node — a genuine interface translation across two incompatible systems. | Target = Compose node contract, Adaptee = `android.view.View`, Adapter = `AndroidView` with `factory`/`update`/`onRelease` |
| `ViewCompositionStrategy` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Disposal timing is a pluggable policy object, which is exactly why choosing the wrong one is a correctness bug rather than a tuning mistake. | Context = `AbstractComposeView`, Strategy = `ViewCompositionStrategy`, Concrete = pool-aware / window-detach / view-lifecycle |
| `View.MeasureSpec` | Protocol object 🟡 (not GoF) | A packed `int` carrying (mode, size) down the tree. It is a domain-specific encoding for performance, not a catalogue pattern — calling it Flyweight or Value Object is a stretch. | Producer = parent `ViewGroup`, Consumer = child `onMeasure`, Encoding = 2 mode bits + 30 size bits |
| Compose ↔ View boundary as a whole | Strangler Fig 🟡 (migration pattern, not GoF) | New Compose implementations grow around the old View screens until the old ones can be deleted. It is an architectural migration strategy, listed here because the interop APIs exist to enable it. | Host = existing View app, New growth = `ComposeView` islands, Removal = XML layout deleted once its Compose replacement ships |

Legend: ✅ textbook fit · 🟡 partial / pattern-shaped · ❌ commonly claimed but wrong.

---

## 🎤 Senior-level questions

1. **Why does a nested weighted `LinearLayout` hierarchy get exponentially slower, and why did the framework accept that design?**
   A weighted child cannot be finalised until the parent knows leftover space, so `measureVertical()` has a redistribution pass. At this chapter's targetSdk, a `0dp` + weight child under an `EXACTLY` parent is skipped initially and normally measured once; under `AT_MOST`/`UNSPECIFIED`, or with a non-zero base size, it is measured in both passes. Nesting those cases multiplies calls. `RelativeLayout` unconditionally issues two `measure()` calls per non-`GONE` child (horizontal then vertical dependency passes), although `View.measure()` may satisfy the second from its cache rather than invoke `onMeasure()` again. The framework accepted two-way size negotiation when hierarchies were shallow; flattening usually avoids the multiplication.

2. **`requestLayout()` vs `invalidate()` vs `postInvalidate()` — when does each one actually cost you a frame?**
   `invalidate()` marks pixels dirty and schedules drawing without requesting measure/layout. `requestLayout()` marks layout state and walks upward to `ViewRootImpl`; changing size-affecting content needs it. `postInvalidate()` posts invalidation work and is safe to call off-main while the view is attached, but it does not make fields shared with `onDraw()` thread-safe. A layout request is not recursively re-entrant: during the first layout pass it may cause a second pass in the same traversal, while a request during that second pass is posted later. Unconditional requests from layout callbacks can therefore loop.

3. **Diagnose: a checkbox in a RecyclerView row shows as checked on rows the user never touched, and the wrong rows change as they scroll.**
   `onBindViewHolder` sets state conditionally — `if (item.isSelected) checkbox.isChecked = true` with no `else`. When a holder comes back from the `RecycledViewPool` it carries the previous item's checked state, and nothing resets it. Rule: **binding must be total and idempotent** — every mutable property of the holder must be assigned on every bind, unconditionally. Secondary cause: setting the listener before setting the value, so `setChecked` fires the listener for the recycled row and writes into your model. Fix: null the listener, set the value, then install the listener. Third cause, subtler: capturing `position` in the listener instead of reading `bindingAdapterPosition` at click time.

4. **Why is `RecyclerView.Adapter` not the GoF Adapter pattern, and does it matter?**
   GoF Adapter converts one existing interface into another the client expects, so two incompatible things can work together. `RecyclerView.Adapter` converts nothing — it *creates* view holders (`onCreateViewHolder`, a factory method), *binds* data into them, and *reports* size and view types. There is no adaptee whose interface is being translated. The honest description is Factory Method plus a data-source/binder role. It matters because the misnomer teaches juniors the wrong definition of Adapter, and because it obscures the real design: the adapter is the *creation and binding* policy, which is exactly why it must be cheap, total and side-effect-free.

5. **Why does the `mCachedViews` level exist at all, given the pool below it?**
   Because they answer different questions. `mCachedViews` keeps recently detached, bound holders keyed by position (with stable-ID fallback); a valid holder requested again can skip binding. Update, invalid, or unbound flags still force a bind. `RecycledViewPool` is keyed by view type; holders are reset on entry and rebound before use. The requested cache default is 2, with extra effective allowance for observed prefetch. The distinction explains why scroll reversal is often bind-free without making "cache never rebinds" a valid rule.

6. **Diagnose: `DiffUtil` reports no changes even though the data clearly changed.**
   Almost always in-place mutation. The old list and the new list are the same `List` instance, or contain the same item instances, mutated in place. `DiffUtil` then compares each object with itself: `areContentsTheSame` returns true, zero changes are dispatched, and the UI never updates. The second-order version: the items are `data class`es but hold a mutable property, so `equals` is stale-safe but the property was changed after the snapshot. Fix: immutable items and a genuinely new list (`currentList.map { … }` producing copies) on every emission. The tell-tale symptom is "it updates correctly after a rotation" — because rotation forces a fresh bind, bypassing the diff.

7. **Why did the team design the `ViewCompositionStrategy` default the way they did, and what breaks in a Fragment?**
   The default is `DisposeOnDetachedFromWindowOrReleasedFromPool`: it preserves composition while an item remains in a pooling container and disposes when the item is released. A Fragment's view lifecycle is a different boundary from window detach, so detach timing can dispose earlier than desired or retain references longer than the view lifecycle in some container/transaction paths. `DisposeOnViewTreeLifecycleDestroyed` is the deterministic Fragment choice. The default does not guarantee a leak; the problem is that its trigger is not the Fragment view's lifecycle.

8. **Diagnose: a horizontally-scrolling carousel inside a vertically-scrolling list "sticks" — you can't scroll the outer list once your finger starts on a carousel item.**
   Look first for custom touch code that calls `requestDisallowInterceptTouchEvent(true)` on `DOWN` or before horizontal intent exceeds slop. A horizontal RecyclerView's own drag detection is axis-aware, but an item listener or wrapper can lock out the vertical ancestor too early. Disallow interception only after horizontal delta dominates, reset gesture state on `UP`/`CANCEL`, and remember that the framework also clears the disallow flag on the next `DOWN`.

9. **Two nested RecyclerViews with the same row layout still inflate hundreds of views. Why, and what is the fix?**
   Every RecyclerView starts with its own pool, so N carousels do not share holders by default. Give compatible inner lists one pool, ensure each numeric view type denotes the same holder/layout contract across all participating adapters (including separate ConcatAdapter instances), and tune the per-type default maximum of 5 only if measurements show misses.

10. **Why did Google discourage Data Binding after promoting it, and what is the honest technical case?**
    Three reasons, all real. **Build/generated-code cost**: Data Binding adds layout-expression compilation and has no KSP path; measure its actual tasks rather than claiming AGP 9 automatically applies the ordinary Kotlin KAPT plugin to the module. Separate processors that still need KAPT use `com.android.legacy-kapt` with built-in Kotlin. **Opaque errors**: expression mistakes surface in generated code. **Logic in XML**: expressions are hard to test, debug, and refactor. View Binding preserves typed references with a much smaller mechanism, while Compose supplies declarative UI in Kotlin. Kotlin synthetics were removed; Data Binding remains supported but de-emphasised.

11. **Diagnose: a custom view's state (a toggle, a scroll offset) is lost on rotation even though `onSaveInstanceState` is implemented.**
    The view may have no `android:id`, saving may be disabled, or `onSaveInstanceState()` may return null; hierarchy state is stored in a `SparseArray` keyed by id. Another common bug is failing to wrap and restore `superState`, or shipping a malformed `CREATOR`. A loader-aware constructor plus `Parcelable.ClassLoaderCreator` is the robust form when nested parcelables may need the correct class loader, but a plain correct `Creator` is not inherently broken. Duplicate child ids can also overwrite one another.

12. **When is Lottie the wrong tool, and what makes `AnimatedVectorDrawable` better in those cases?**
    Lottie is right when a designer authors non-trivial motion in After Effects and you want it to ship as an asset. For a small engineer-authored morph, `AnimatedVectorDrawable` has no library dependency and typically less machinery; drive it directly or place it in an animated state-list drawable when state transitions should select animations. If the motion is simpler still, an `ObjectAnimator` or Compose animation is easier to own.

13. **A screen migrated to Compose inside a RecyclerView row got *slower*. Why?**
    Each row now hosts its own composition and pays composition setup for each created holder; pooling avoids needless disposal but does not remove that cost. Do not assume this is faster or slower than XML without measurement. When feasible, migrating the collection as a whole to `LazyColumn` removes the per-row toolkit boundary. If row-level interop is necessary, verify pooling and benchmark the actual device mix.

14. **Why does disabling change animations sometimes fix "flickering" rows, and what is the real bug you are hiding?**
    `DefaultItemAnimator` runs change animations by cross-fading the old holder against a new one, which requires either a second holder or `setSupportsChangeAnimations(false)`. Flicker appears when you dispatch `notifyItemChanged` for items that did not actually change — usually because `areContentsTheSame` compares object identity, or because a `getChangePayload` opportunity is being missed and the whole row rebinds. Turning animations off makes the symptom invisible while the wasted rebinds continue. Fix the diff first; disable change animations only when the design genuinely calls for instant updates.

15. **Why is `RecyclerView` inside a `ScrollView` catastrophic, and what is the correct structure?**
    Wrapping a `RecyclerView` in a vertically scrolling parent with content-dependent height can give it an unbounded vertical spec, causing the layout manager to lay out the full adapter to report height. The correct structure is usually one RecyclerView with header/content sections (for example, `ConcatAdapter`). Disabling nested scrolling on the child may change gesture feel, but it does not fix unbounded measurement.

---

## ✅ Best practices checklist

- 🔴 Avoid nested weighted `LinearLayout`s where weighted children are measured in both passes (`AT_MOST`/`UNSPECIFIED` or non-zero base sizes); those calls multiply down the hierarchy.
- 🔴 Handle window insets on every screen: at `targetSdk` 36 the app always draws behind the system bars.
- 🔴 Never place a `RecyclerView` inside a `ScrollView`, and never give it `wrap_content` height under an unbounded parent — it measures every item and defeats recycling.
- 🔴 Make `onBindViewHolder` **total and idempotent**: assign every mutable property on every bind, with no bare `if` and no `else`-less conditional state.
- 🔴 Read `bindingAdapterPosition` (or `absoluteAdapterPosition` for a `ConcatAdapter`'s merged index) at click time; never capture the `position` parameter in a listener.
- 🔴 Null the fragment's `_binding` in `onDestroyView` — the view outlives nothing, but the Fragment outlives its view, and the binding holds the whole tree.
- 🔴 Set `ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed` on every `ComposeView` hosted by a Fragment.
- 🔴 Give any custom view that saves state an `android:id`, or its `onSaveInstanceState` result is silently discarded.
- 🔴 Always `recycle()` a `TypedArray` from `obtainStyledAttributes` (or use `use { }`).
- 🔴 Avoid `addJavascriptInterface`; it exposes the object to every frame without trustworthy caller-origin data. Prefer an origin-scoped Web Message listener or strictly trusted content.
- 🔴 Gate `WebView.setWebContentsDebuggingEnabled` on `BuildConfig.DEBUG`; it enables DevTools inspection of WebView contents.
- 🔴 Never load third-party or user-supplied URLs, or run OAuth flows, in an in-app `WebView` — use Custom Tabs.
- 🔴 Submit a genuinely new list to `ListAdapter`/`AsyncListDiffer`; in-place mutation makes `DiffUtil` report no changes.
- 🔴 Allocate nothing in `onDraw`, `onMeasure`, `onLayout` or `getItemOffsets` — hoist `Paint`, `Rect`, `Path` and formatters into the constructor.
- 🟠 Prefer `invalidate()` over `requestLayout()` whenever the change cannot affect size; measure the difference with a trace if unsure.
- 🟠 Use `ViewStub` for genuinely rare subtrees (error states, empty states, expandable detail) rather than `View.GONE`.
- 🟠 Reach for `merge` when an included layout's root would duplicate its parent's container type.
- 🟠 Set `setHasStableIds(true)` only when the ids are genuinely stable and unique; a wrong id is worse than no id.
- 🟠 Use `getChangePayload` for partial binds on rows where only one field changes frequently (a like count, a progress bar).
- 🟠 Share a `RecycledViewPool` only across lists with compatible numeric view-type contracts; raise per-type limits only after measuring misses.
- 🟠 Enable `isSpanIndexCacheEnabled` on any `GridLayoutManager` with a non-trivial `SpanSizeLookup`.
- 🟠 For drag-to-reorder, let the adapter own the working order; hold back outside updates while a drag is in flight, and save the final order once on `clearView`.
- 🟠 Set `setHasFixedSize(true)` only when the RecyclerView's own dimensions genuinely cannot change with content.
- 🟠 Audit Lottie assets before shipping: check the file size and the layer count, and pause looping animations when the view is detached.
- 🟠 Measure `RenderMode.HARDWARE` against `RenderMode.SOFTWARE` for any Lottie composition with masks or mattes; the winner is composition-specific.
- 🟠 Prefer `AnimatedVectorDrawable` or a Compose animation over Lottie for small engineer-authored, state-driven icon transitions.
- 🟠 Treat `setLayerType(LAYER_TYPE_HARDWARE)` as a temporary state around an animation, not a permanent property — it costs a texture the whole time it is set.
- 🟠 Migrate to Compose leaf-first: shared state, then design system, then widgets, then screen bodies, then navigation last.
- 🟠 Replace a whole list with `LazyColumn` rather than putting a `ComposeView` in every RecyclerView row.
- 🟠 Prefer View Binding over Data Binding for new View screens; Data Binding has no KSP path, and Epoxy's KSP processor does not support Data Binding-backed models.
- 🟠 Verify layout and list changes with a trace (`Choreographer#doFrame`, `RV onBindViewHolder type=0x…`, `RV onCreateViewHolder type=0x…`) rather than by eye.

---

You can now follow a change from `text = …` to pixels, write a list that neither lies nor stutters, and join old Views to new Compose code. If you came here from the screens stage of the [README's route](README.md), continue with [chapter 09](09-architecture-and-modularization.md), which asks how the code *behind* a screen should be divided, so that a growing app stays possible to change.

**Previous:** [← 07 · Lifecycle, ViewModel, Navigation & Process Death](07-lifecycle-viewmodel-navigation.md) · **Index:** [README](README.md) · **Next:** [09 · App Architecture & Modularization →](09-architecture-and-modularization.md)
