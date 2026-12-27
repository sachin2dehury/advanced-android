# 05 · Compose UI, Performance & Adaptive Design

> Chapter 04 explained when a composable runs. This chapter is about the result: screens that fit every window, respond to every kind of input, and are ready before the display asks for the next frame.

You need chapter 04 up to its exercises: state, recomposition, `remember` and `key`, effects, modifiers, and the three phases.

1. **Start here:** [two bug reports](#-beginner-mental-model--60-second-intuition), one about time and one about space.
2. **Build the screen:** [Layout constraints](#layout-constraints-and-custom-layouts) · [Lazy layouts](#lazy-layouts) · [Theming & Material 3](#theming--material-3) · [Text](#text) · [Accessibility](#accessibility) · [Edge-to-edge](#edge-to-edge-mandatory-at-targetsdk-36) · [Adaptive & large screens](#adaptive--large-screens) · [Gestures & input](#gestures--input) · [Animation](#animation) · [Predictive back](#predictive-back-mandatory-at-targetsdk-36)
3. **Make it smooth:** [Deferred reads & the phase model](#deferred-reads--the-phase-model) · [Diagnosing recomposition](#diagnosing-recomposition) · [Common performance bugs](#common-performance-bugs) · [The rendering path](#the-rendering-path) · [Baseline & Startup Profiles](#baseline--startup-profiles-for-compose)
4. **Put it together:** [Compose in a real app](#compose-in-a-real-app) · [Exercises](#exercises)

For looking things up later: [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, take parts 1 and 2 in order and stop at each section's example and caveats. Read part 3 when you have a screen that stutters; it works best with a real problem in front of you. "Under the hood" boxes can always wait.

Platform rules and APIs were checked in December 2026 against Android 16 (API 36) and 17 (API 37), Compose 1.13.1 and Material 3 Adaptive 1.3.0.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

Two bug reports arrive on the same day about the same photo app.

> **Report 1:** "Scrolling is jerky on my phone."
> **Report 2:** "On my tablet the photo is stretched across the whole screen, and the Save button is under the navigation bar."

The first is about **time**. The second is about **space**. Almost everything in this chapter serves one of the two.

### Time: the display does not wait

A 120 Hz display shows a new picture 120 times a second, so there are 1000 ÷ 120 ≈ 8.3 ms between pictures. Each picture is a **frame**. The signal that starts each interval is called **vsync**. Your app has to run the three phases from chapter 04 on the main thread; then a second thread, the **RenderThread**, turns the drawing commands into work for the graphics chip (the **GPU**).

Here is a fast frame and a slow one:

```text
time (ms)     0        8.3       16.7      25
display       | shows A | shows B | shows B | shows C
                                    ↑ C was not ready: B is shown twice

frame B       [compose 1][layout 1][draw 1][render 3]                 6 ms: in time
frame C                 [compose 7       ][layout 2][draw 1][render 3]   13 ms: too late
```

(Real devices prepare a frame or two ahead, which hides small delays. The principle is the same.)

A frame that misses its moment is a **dropped frame**. One of them on a still screen is invisible. Several during a scroll are the jerkiness in report 1, called **jank**.

You can fix a slow frame in only three ways: do less, do it earlier, or do it in a cheaper phase. In frame C the 7 ms of composition is the suspect. The mistake is usually one you saw in chapter 04: a scroll position read in the body of a composable, so that the whole screen runs again for each pixel.

### Space: the parent offers, the child chooses

Now report 2. In Compose no element simply *has* a size. The parent says "you may be between this small and this big", and the child picks a size within that range. A photo told to fill the width does exactly that, whether the window is 360 dp wide on a phone or 1,280 dp on a tablet.

(A **dp**, or density-independent pixel, is a unit that looks about the same size on every screen. 160 dp are roughly one inch.)

So a layout that is right on every device needs two decisions: how each element picks its size, and at which window width the design itself should change, for example from one column to two.

The Save button has a different cause. Since Android 15, apps draw behind the status bar and the navigation bar. The system tells you how much space the bars cover, and your layout must keep important things out of it.

### Where to go from here

| The question | Section |
|---|---|
| Why is this element that big? | [Layout constraints](#layout-constraints-and-custom-layouts) |
| How do I show 5,000 items? | [Lazy layouts](#lazy-layouts) |
| Why is my button under the bar? | [Edge-to-edge](#edge-to-edge-mandatory-at-targetsdk-36) |
| When should one column become two? | [Adaptive & large screens](#adaptive--large-screens) |
| Which part of my frame is slow? | [Deferred reads](#deferred-reads--the-phase-model), then [Diagnosing recomposition](#diagnosing-recomposition) |

---

## Layout constraints and custom layouts

### 1 · In one line
Limits travel down the tree, sizes travel back up, and then each parent places its children.

### 2 · The problem it solves
This square should be 50 dp, but it comes out at 100 dp:

```kotlin
Box(Modifier.size(100.dp).size(50.dp).background(Color.Red))
```

And this name pushes the time off the screen when it is long:

```kotlin
Row {
    Text("Alexandria Constantinopoulos-Whitfield")
    Text("10:42")
}
```

Neither is a bug in Compose. Both become obvious once you can trace the limits.

### 3 · Example — trace a row by hand
**Constraints** are four numbers that a parent gives a child: minimum and maximum width, minimum and maximum height. Take a contact row in a window 360 dp wide:

```kotlin
Row(
    modifier = Modifier.fillMaxWidth().padding(16.dp),
    horizontalArrangement = Arrangement.spacedBy(12.dp),
) {
    Box(Modifier.size(48.dp).background(Color.Gray, CircleShape))   // avatar
    Text(name, Modifier.weight(1f), maxLines = 1, overflow = TextOverflow.Ellipsis)
    Text("10:42")
}
```

```mermaid
flowchart TD
    W["Window<br/>offers width 0 to 360"] --> F["fillMaxWidth<br/>insists on exactly 360"]
    F --> P["padding 16<br/>keeps 32, passes on 328"]
    P --> R["Row<br/>has 328 to share"]
    R -->|"1. measured first"| A["avatar: 48"]
    R -->|"2. measured next"| T["time: needs about 40"]
    R -->|"3. gets what is left"| N["name with weight: 216"]
```

The arithmetic for the name: 328 − 48 − 40 − 2 gaps of 12 = **216 dp**. A `Row` measures children without a weight first and then divides what remains among those with one. So the time always fits, and a long name is cut with "…". Without `weight`, the children are measured in order; the long name takes nearly everything, and the time is squeezed out. That was the second puzzle.

The first puzzle is a chain. `size(100.dp)` tells everything inside it "exactly 100". `size(50.dp)` would like 50, but 50 is outside the limits, so it is pulled up to 100. A size modifier is a *wish within the limits it receives*. Two ways out:

- `requiredSize(50.dp)` ignores the incoming limits. The parent still reserves its own idea of the space, so use it rarely.
- `size(100.dp).wrapContentSize()` removes the minimum, so that content may be smaller than the box and is centred in it.

### 4 · Why it was designed this way
Each child is normally measured **once** per pass. A tree of 500 nodes then costs about 500 measurements, however deeply it is nested. In the older View system some parents measured their children twice, and nesting multiplied that. The price is that a parent cannot peek at a child's size, change its mind and measure again. When you truly need more information, there are special tools, listed below.

### 5 · 🏗️ How it works internally
For each node the layout phase does three things: **measure** the children with some constraints, **decide** its own size, and **place** the children at x and y positions. You can write this yourself. Here is a row of overlapping avatars, as an exercise (in real code, `Arrangement.spacedBy((-10).dp)` on a `Row` does it):

```kotlin
@Composable
fun OverlappingRow(
    overlap: Dp,
    modifier: Modifier = Modifier,
    content: @Composable () -> Unit,
) {
    Layout(content = content, modifier = modifier) { measurables, constraints ->
        // 1. Measure. Children may be smaller than our own minimum.
        val childConstraints = constraints.copy(minWidth = 0, minHeight = 0)
        val placeables = measurables.map { it.measure(childConstraints) }

        // 2. Decide our size, within the limits we were given.
        val overlapPx = overlap.roundToPx()
        val gaps = (placeables.size - 1).coerceAtLeast(0)
        val width = constraints.constrainWidth(placeables.sumOf { it.width } - overlapPx * gaps)
        val height = constraints.constrainHeight(placeables.maxOfOrNull { it.height } ?: 0)

        // 3. Place.
        layout(width, height) {
            var x = 0
            placeables.forEach { placeable ->
                placeable.placeRelative(x, 0)      // mirrored automatically in right-to-left languages
                x += placeable.width - overlapPx
            }
        }
    }
}
```

With three avatars of 40 dp and an overlap of 10 dp, the width is 3 × 40 − 2 × 10 = **100 dp**, and the avatars start at 0, 30 and 60 dp. Calling `measure` twice on the same child throws an exception, which is how the "once" rule is enforced.

**When a parent needs to know more:**

| You need | Tool | Cost |
|---|---|---|
| Two columns as tall as the taller one | `Modifier.height(IntrinsicSize.Min)` on the `Row` | An extra question to every child before measuring |
| Different content in a narrow space | `BoxWithConstraints { if (maxWidth < 400.dp) … }` | Its content is composed during layout |
| To compose something only after measuring something else | `SubcomposeLayout` (lazy lists are built on it) | The most expensive; rarely needed directly |

An **intrinsic size** answers "how tall would you be at this width?" without a real measurement. For a divider between two texts in a `Row`, `height(IntrinsicSize.Min)` asks both texts, takes the taller answer, and lets the divider fill it.

### 6 · ⚠️ Caveats & gotchas
- **Endless space.** A vertically scrolling parent offers its children *infinite* height. `fillMaxHeight()` then has nothing to fill and does nothing, and a `LazyColumn` in there crashes, because it cannot tell how many items are visible.
- **`fillMaxSize()` on a child** makes the child as large as the parent's *maximum*. In a parent that wraps its content, one such child stretches the parent as well.
- **`weight` needs a limit.** In a horizontally scrolling `Row` there is no "remaining space" to divide.
- **Right-to-left languages.** Use `start`/`end` padding and `placeRelative`, not left/right and `place`, unless the position really is physical.
- **`offset` does not move the reserved space.** The element is drawn, and can be tapped, at the new place, but its neighbours are laid out as if it had not moved.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`size(50.dp)` makes it 50 dp." | It asks for 50 within the limits it receives. |
| "Deep nesting is slow in Compose." | Ordinary layouts measure each child once, so depth itself is cheap. Nested intrinsics or subcomposition can still add up. |
| "Changing the size recomposes." | A new measurement needs no recomposition if only the layout phase read the value. |

### 8 · 🎯 When to use / avoid
| Situation | Use | Not |
|---|---|---|
| Side by side, one part flexible | `Row` with `weight(1f)` on that part | Fixed widths that add up on your own phone |
| Limit line length on a wide screen | `Modifier.widthIn(max = 640.dp)` | `fillMaxWidth()` alone |
| Items that wrap onto the next line | `FlowRow` | A custom layout |
| Many constraints between siblings | `ConstraintLayout` for Compose, if nesting becomes unreadable | Using it for speed; Compose does not need that |
| A placement rule nobody provides | `Layout { }` | Offsets computed from `onSizeChanged`, which arrive a frame late |

### 9 · 🔍 How to observe it
Add `Modifier.border(1.dp, Color.Magenta)` at different points in the chain; each border shows the box at that point. To see the limits themselves, print them:

```kotlin
fun Modifier.logConstraints(tag: String) = layout { measurable, constraints ->
    Log.d("layout", "$tag: $constraints")
    val placeable = measurable.measure(constraints)
    layout(placeable.width, placeable.height) { placeable.place(0, 0) }
}
```

The numbers are pixels: on a screen of density 3, a width of 360 dp prints as 1080.

### 10 · 📚 References
- [Constraints and modifier order](https://developer.android.com/develop/ui/compose/layouts/constraints-modifiers)
- [Custom layouts](https://developer.android.com/develop/ui/compose/layouts/custom)
- [Intrinsic measurements](https://developer.android.com/develop/ui/compose/layouts/intrinsic-measurements)

---

## Lazy layouts

### 1 · In one line
A lazy list creates only the rows you can see, plus a few that are about to appear.

### 2 · The problem it solves
A feed has 2,000 posts and the screen shows ten. `Column(Modifier.verticalScroll(…))` creates and measures all 2,000 before the first frame, although 1,990 are invisible. `LazyColumn` creates about a dozen:

```kotlin
LazyColumn {
    item { Header() }
    items(posts, key = { it.id }) { post -> PostRow(post) }
}
```

```text
        row 3   scrolled away, may be kept for reuse
      ┌────────┐
      │ row 4  │
      │ row 5  │  visible: composed, measured, drawn
      │ row 6  │
      └────────┘
        row 7   prepared early, in spare time
        row 8   does not exist yet
```

Two parameters matter more than the rest. **`key`** says which post a row is about, so that its remembered state moves with it (chapter 04). **`contentType`** says what *kind* of row it is. When a row scrolls away, its structure can be refilled for the next row of the same kind instead of being built again.

(`RecyclerView`, the View-system equivalent, reuses rows too, but needs an adapter and code to rebind each one. [Chapter 08](08-view-system-and-recyclerview.md) covers it, including the `DiffUtil`, `ItemDecoration` and `notifyItemRangeChanged` that lazy lists make unnecessary.)

### 3 · Example

The missing-key bug, with its real symptoms, then fixed:

```kotlin
// ❌ BROKEN: no key. Slot identity is positional.
@Composable
fun ContactList(contacts: ImmutableList<Contact>) {
    LazyColumn {
        items(contacts) { contact ->
            var expanded by remember { mutableStateOf(false) }
            ContactRow(contact, expanded, onToggle = { expanded = !expanded })
        }
    }
}
```

Three symptoms, which may arrive as three tickets, and one cause:

| User action | What the user sees | Why |
|---|---|---|
| Expand Alice (index 2), then re-sort by "last active" so Bob lands at index 2 | **Bob's row is expanded, Alice's is collapsed** | `remember { mutableStateOf(false) }` lives in slot *position* 2 and is now read by Bob |
| Delete the first contact while it is expanded | The next contact, now first, appears expanded | The state stayed at position 0 when the data moved up |
| Re-sort with `Modifier.animateItem()` on the row | Rows change their content without sliding | Without keys Compose cannot tell that a row moved |

```kotlin
// ✅ FIXED: key ties slot identity to domain identity; contentType groups reuse pools.
@Composable
fun ContactList(contacts: ImmutableList<Contact>, state: LazyListState = rememberLazyListState()) {
    LazyColumn(state = state) {
        items(
            items = contacts,
            key = { it.id },                                   // stable + unique + immutable
            contentType = { if (it.isPinned) "pinned" else "normal" },
        ) { contact ->
            var expanded by remember { mutableStateOf(false) }
            ContactRow(
                contact = contact,
                expanded = expanded,
                onToggle = { expanded = !expanded },
                modifier = Modifier.animateItem(),             // now animates correctly
            )
        }
    }
}
```

**Paging** means loading a long list from the server page by page. The Paging 3 library does it for Compose lists; [chapter 11](11-data-and-persistence.md) covers the data side. An item is `null` while its page is still loading, so show a placeholder of the same height. The helpers `itemKey` and `itemContentType` also work for those `null` items:

```kotlin
@Composable
fun FeedScreen(viewModel: FeedViewModel) {
    val items = viewModel.feed.collectAsLazyPagingItems()   // Flow<PagingData<FeedEntry>>

    LazyColumn {
        items(
            count = items.itemCount,
            key = items.itemKey { entry -> entry.id },       // handles placeholder indices
            contentType = items.itemContentType { entry -> entry.kind },
        ) { index ->
            when (val entry = items[index]) {                // triggers load-around
                null -> FeedPlaceholder()                    // placeholder slot
                else -> FeedRow(entry)
            }
        }

        when (items.loadState.append) {
            is LoadState.Loading -> item(contentType = "spinner") { AppendSpinner() }
            is LoadState.Error -> item(contentType = "error") { RetryRow(onRetry = items::retry) }
            else -> Unit
        }
    }
}
```

(`Modifier.animateItem()` replaced the older `animateItemPlacement()`.)

### 4 · Why it was designed this way

Two constraints shaped the design:

- **How many rows fit is known only while measuring.** But making a row is composition, which
  normally comes earlier. So a lazy list composes its rows *during* the layout phase, using
  `SubcomposeLayout` from the previous section. It also explains why a `LazyColumn` inside a
  vertically scrolling `Column` crashes: with endless height, "how many fit" has no answer.
- **Position is a poor identity for data.** Without a key, inserting one post at the top moves every
  remembered value to the wrong row. `key` answers "which one is this?" and `contentType` answers
  "what shape is it?". They are separate questions.

### 5 · 🏗️ How it works internally

<details>
<summary><b>Under the hood:</b> one scrolling frame from start to end</summary>

1. **`LazyListState`** holds `firstVisibleItemIndex` and `firstVisibleItemScrollOffset` as snapshot
   state. Scroll deltas from `Modifier.scrollable` update them.
2. The **item provider** (`LazyLayoutItemProvider`) is built from your `LazyListScope` lambda
   (`item {}` / `items(n) {}`). It is an *index → content* function plus `getKey(index)` and
   `getContentType(index)`. Building it does **not** compose anything.
3. The **measure policy** runs inside `SubcomposeLayout`. It walks forward from
   `firstVisibleItemIndex`, subcomposing and measuring items until the visible area is filled.
4. **Slot matching by key.** A `key → previous index` map is maintained between passes. If the data
   set reorders, the runtime finds each key's previous slot and *moves* it, preserving `remember`ed
   state, rather than reusing the slot at that position.
5. **Reuse by `contentType`.** When an item scrolls out, its composition is kept in a reuse pool
   tagged by its content type. A new item of the same content type reuses that composition's node
   structure (`ReusableComposeNode`), so the node tree is patched instead of rebuilt. A *different*
   content type cannot reuse it and pays a full composition.
6. **Prefetch.** Upcoming rows are composed and measured **in spare time before they are needed**. How
   far ahead is set by a *cache window*, by default a part of the visible area. If your rows are taller
   than half the screen, pass a larger one: `LazyColumn(cacheWindow = LazyLayoutCacheWindow(aheadFraction = 1f))`
   (this parameter is stable since Compose 1.13; before that it belonged to the list state). Underneath, a
   `LazyLayoutPrefetchState` queues the work; you meet it only when you build your own lazy layout on
   `LazyLayout`. In the source you will also see `beyondBoundsItemCount`, a number of extra items to lay out
   on each side of the visible ones. It is internal to `LazyColumn`, so use the cache window to tune this. Nested lazy layouts
   (a `LazyRow` inside a `LazyColumn` item) also participate, so a horizontal carousel does not
   compose from scratch the moment it becomes visible.
7. **Draw** records commands for the visible items only.

</details>

`LazyVerticalGrid` and `LazyVerticalStaggeredGrid` share this machinery, adding span resolution
(`GridCells.Fixed`/`Adaptive`/`FixedSize`, `StaggeredGridCells`) and — for the staggered variant —
per-lane offset bookkeeping, which is why staggered grids are more sensitive to unstable item
heights.

**Paging 3** plugs in at layer 2: `collectAsLazyPagingItems()` turns a `Flow<PagingData<T>>` into a
`LazyPagingItems<T>` snapshot-state-backed list that also exposes `loadState`. Its `itemKey`/
`itemContentType` helpers exist because placeholders (`null` items) have no domain key.

### 6 · ⚠️ Caveats & gotchas

- **Keys must be unique, unchanging and storable in a `Bundle`** (an `Int`, `Long` or `String` id). Compose saves lazy item state keyed by
  the item key, so a key that changes across process death loses that state. `hashCode()` of a
  data class is *not* a safe key — collisions are silent state bleed.
- **A duplicate key throws.** Two items with the same key crash the lazy layout at runtime; this is
  the common failure when merging two paged sources.
- **`contentType` with too many distinct values defeats reuse.** One type per *structural shape*,
  not per item. `contentType = { it.id }` is a correctness-neutral, performance-destroying bug.
- **Nested same-axis scrolling.** `LazyColumn` inside `Column(Modifier.verticalScroll())` throws on
  infinite constraints. Use one lazy surface and `item {}` for the static header instead.
- **Fixed-height items are cheaper than measured ones.** A staggered grid with unbounded item heights
  recalculates lane offsets and can produce visible re-layout on fling.
- **`LazyListState.layoutInfo` is snapshot state that changes every scroll tick.** Reading it in
  the body of a composable makes it run on every scrolled pixel. Read it in `derivedStateOf` or
  `snapshotFlow`.
- **Remembered state ends when a row goes far off screen.** Use `rememberSaveable` for an expanded row
  that should still be expanded when the user scrolls back.

### 7 · 🧠 Misconceptions

- 🧠 *"`LazyColumn` is `RecyclerView`."* It recycles compositions, not views, and there is no
  `ViewHolder` bind step — but it also has **no** `RecycledViewPool` you can size or share between
  screens, and no `setHasFixedSize` equivalent.
- 🧠 *"Keys are for animations."* Keys are for **state identity**. Correct animation is a
  side-effect of correct identity.
- 🧠 *"Adding `key` costs performance."* It costs a map lookup per item and saves a full
  re-composition on every reorder. It is effectively always a win for mutable data.
- 🧠 *"Lazy layouts only compose visible items."* They also prepare items just outside the screen. Do not assert "invisible ⇒ not composed" in tests.
- 🧠 *"Paging placeholders are free."* Each placeholder index is a real composed slot; give
  placeholders their own `contentType` so they never reuse a real row's node tree.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| Composition cost | O(visible + prefetch) instead of O(total) — the difference between 12 subtrees and 2,000 | Subcomposition inside measure adds a fixed per-item overhead vs a plain `Column` for **short** lists (< ~10 fixed items, `Column` is cheaper) |
| Memory | Only visible compositions + a bounded reuse pool are retained | Reuse pool + key→index map + saved item state map are all retained per list; a 100k-item paged list retains a growing saved-state map if keys churn |
| Correctness | `key` preserves `remember`, scroll position and item animations across reorders | Duplicate keys throw at runtime; missing keys fail *silently* with wrong-row state |
| Reuse | `contentType` avoids rebuilding node trees for the same shape | Wrong granularity (too many types) silently disables reuse with no warning |
| Paging | Incremental load, `loadState` UI, placeholder support | Placeholders are composed slots; `itemKey`/`itemContentType` indirection is easy to forget |

### 9 · 🎯 When to use / avoid

| Use | Instead use |
|---|---|
| Any list whose length is data-driven or unbounded | — |
| Heterogeneous feed | `LazyColumn` + `contentType` per shape, **not** several stacked `LazyColumn`s |
| Fewer than ~10 items, all always visible | `Column` — no subcomposition overhead, participates in intrinsics |
| Two-dimensional uniform content | `LazyVerticalGrid` with `GridCells.Adaptive(minSize)` — do **not** nest `LazyRow` per row |
| Ragged image walls (Pinterest style) | `LazyVerticalStaggeredGrid`; avoid if item heights are unknown until image decode |
| Server-paged data | Paging 3 + `collectAsLazyPagingItems`; avoid hand-rolled "load more at index N-5" |
| A scrolling screen with one small list inside | One `LazyColumn` with `item {}` sections; never a nested same-axis scroller |

### 10 · 🔍 How to observe it

```kotlin
// Assert what is actually composed, in an instrumented test.
composeTestRule.onNodeWithTag("contact_list")
    .performScrollToIndex(500)
composeTestRule.onAllNodesWithTag("contact_row").fetchSemanticsNodes().size  // ≈ visible + prefetch

// Log the real visible window at runtime (read inside a snapshotFlow, never in composition).
LaunchedEffect(state) {
    snapshotFlow { state.layoutInfo.visibleItemsInfo.map { it.key } }
        .distinctUntilChanged()
        .collect { Log.d("Feed", "visible keys=$it") }
}
```

Perfetto/Macrobenchmark during a fling shows subcomposition and prefetch slices; a missing-key bug
shows up as full item composition on every reorder instead of a placement animation.

### 11 · 📚 References

- [Lists and grids](https://developer.android.com/develop/ui/compose/lists), including item keys and cache windows
- AndroidX Paging 3 documentation: `collectAsLazyPagingItems`, `itemKey`, `itemContentType`
- Cross-chapter: [08 · View System & RecyclerView](08-view-system-and-recyclerview.md) for the
  `RecycledViewPool` comparison; [11 · Data & Persistence](11-data-and-persistence.md) for the
  Paging source side.

---

## Theming & Material 3

### 1 · In one line
Give colours, text styles and shapes names that describe their job, define them once, and let every component look them up.

### 2 · The problem it solves
Someone writes `Text("Total", color = Color(0xFF1A1A1A))`. It looks fine. Three months later a user turns on dark mode and sees near-black text on a near-black background.

The colour should have been described by its *job*: "text that sits on a surface". Material 3 calls that role `onSurface`, and the theme decides which colour it is today:

```kotlin
Surface(color = MaterialTheme.colorScheme.surface) {
    Text("Total", color = MaterialTheme.colorScheme.onSurface)
}
```

Roles come in pairs. Whatever you draw on `primaryContainer` uses `onPrimaryContainer`, and the pair is chosen to be readable. Follow the pairs and dark mode, brand changes and wallpaper-based colours work without touching the component.

**Material 3** is Google's current design system and the library (`androidx.compose.material3`) that implements it. You can use it as it is, theme it, or build your own system by the same method.

### 3 · Example

```kotlin
@Composable
fun AppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),
    // 🟠 Judgement call: dynamic colour is great for consumer apps, wrong for
    //    brand-critical ones. Make it a parameter, not a hard-coded policy.
    dynamicColor: Boolean = true,
    content: @Composable () -> Unit,
) {
    val context = LocalContext.current
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S && darkTheme ->
            dynamicDarkColorScheme(context)
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S ->
            dynamicLightColorScheme(context)
        darkTheme -> BrandDarkColorScheme
        else -> BrandLightColorScheme
    }

    MaterialTheme(
        colorScheme = colorScheme,
        typography = BrandTypography,
        shapes = BrandShapes,
        content = { ProvideBrandTokens(content) },
    )
}

// A custom design system layered on top — the same CompositionLocal mechanism.
@Immutable
data class Spacing(val xs: Dp = 4.dp, val s: Dp = 8.dp, val m: Dp = 16.dp, val l: Dp = 24.dp)

// staticCompositionLocalOf: the value is provided once and never changes ⇒ no read tracking cost.
val LocalSpacing = staticCompositionLocalOf { Spacing() }

// compositionLocalOf: this one DOES change at runtime (user "compact mode" toggle),
// so we want per-reader invalidation rather than recomposing the whole subtree.
val LocalDensityScale = compositionLocalOf { 1.0f }

@Composable
private fun ProvideBrandTokens(content: @Composable () -> Unit) {
    CompositionLocalProvider(
        LocalSpacing provides Spacing(),
        content = content,
    )
}

// Usage — extension property keeps the call site as terse as MaterialTheme's.
val MaterialTheme.spacing: Spacing
    @Composable @ReadOnlyComposable get() = LocalSpacing.current
```

### 4 · Why it was designed this way

`CompositionLocal` was chosen over parameters because theming is *cross-cutting* — every component
needs colour, and threading it through every signature is untenable. It was chosen over a global
singleton because a design system must support nested overrides (a dark-on-light card inside a light
screen) and previews (five themes rendered side by side in one process).

The cost is that theme values are **implicit dependencies**: a composable reading
`MaterialTheme.colorScheme` has a dependency that does not appear in its signature. Compose accepts
that for theming specifically, and pushes back everywhere else.

If you know Views: there, a colour was looked up by attribute (`?attr/colorPrimary`) in the theme of whatever `Context` the view had. The wrong context gave the wrong colours without an error, and a different theme for one part of the screen needed a `ContextThemeWrapper`. Here the lookup is ordinary typed Kotlin, and one part of the screen gets its own theme by being wrapped in another `MaterialTheme`.

Material 3 exists as a separate artifact (`androidx.compose.material3`) from Material 2
(`androidx.compose.material`) rather than a version bump because the token systems are genuinely
different — M3 expands a few key colours into tonal palettes and then into colour *roles*, while M2 had
primary/secondary/surface with manual on-colours. They can coexist in one app during migration, but
mixing them in one screen produces inconsistent elevation and colour semantics.

### 5 · 🏗️ How it works internally

`MaterialTheme(colorScheme, typography, shapes) { content }` puts the theme's values into a `CompositionLocal`
and sets a few others (text style, ripple). `MaterialTheme.colorScheme` reads it. In current versions
that local is a *static* one: reading is cheap, but replacing the theme reruns everything inside it.
That is fine for a dark-mode switch. Do not animate a colour by building a new `colorScheme` for each
frame; animate the one colour where it is used.

- **Colour system.** A few key colours (primary, secondary, tertiary, neutral, neutral-variant and error)
  each expand into a range from dark to light, called a tonal palette; roles (`primary`, `onPrimary`, `primaryContainer`,
  `onPrimaryContainer`, `surface`, `surfaceContainerHighest`, …) select tones per light/dark scheme.
  The "on" pairing is the contrast contract: text on `primaryContainer` must use `onPrimaryContainer`.
- **Dynamic colour** (`dynamicLightColorScheme(context)` / `dynamicDarkColorScheme(context)`) is
  available on **API 31+**. The platform extracts source colours from the wallpaper, builds the tonal
  palettes, and exposes them as system colour resources; the Compose functions read those.
  Because it requires a `Context`, it is a runtime call, and it must be guarded by an SDK check with a
  static fallback scheme.
- **Dark theme.** `isSystemInDarkTheme()` reads the configuration's UI mode as snapshot state, so a
  system theme change recomposes the theme automatically. M3 dark schemes are *not* inverted light
  schemes — surfaces get lighter with elevation via `surfaceContainer*` roles rather than a translucent
  white overlay.
- **Custom design systems.** The same mechanism, your own types:
  `staticCompositionLocalOf` (no recomposition tracking — cheaper, but changing the value recomposes
  the entire content lambda) versus `compositionLocalOf` (tracked — only readers recompose). Use
  `staticCompositionLocalOf` for values that never change after being provided (a brand palette
  object), `compositionLocalOf` for values that change at runtime (a density-derived spacing scale that
  follows a user setting).
- **Material 3 Expressive** is documented by Google as the next evolution of Material Design 3 —
  research-backed updates to theming, components, motion and typography, implemented in the same
  `androidx.compose.material3` artifact and complementing the Android 16 visual style. It is not a
  separate library.

> 🟡 *`material3` 1.5.0 (November 2026) is the first stable release with the expressive components.
> Several of them, such as buttons, menus and floating toolbars, need no opt-in there, but others are still
> marked experimental. Check the annotation of each component you adopt, and the
> [release notes](https://developer.android.com/jetpack/androidx/releases/compose-material3), before
> using it across a codebase.*

### 6 · ⚠️ Caveats & gotchas

- **Dynamic colour can destroy brand identity and can produce low-contrast pairings** if you mix
  dynamic roles with hard-coded brand colours. Either fully dynamic or fully static per surface.
- **`dynamicDarkColorScheme` needs API 31**; on older versions you must fall back, and the fallback must be
  designed, not `lightColorScheme()` defaults.
- **Hard-coded `Color(0xFF…)` inside components** silently opts out of dark theme and dynamic colour.
  Nobody notices until someone enables dark mode.
- **`staticCompositionLocalOf` changing at runtime recomposes the whole `content` lambda** — that is
  the documented trade, not a bug. Choose the variant deliberately.
- **M2 and M3 in one screen** produce two different elevation models (M2 shadow + overlay vs M3 tonal
  `surfaceContainer*`); migrate per screen, not per component.
- **Theme values cannot be read inside a `remember` block**, because that block is not composable. Read
  the value first and use it as a key: `remember(color) { Brush… }`. Without the key, the brush keeps
  the old colour after a theme change.
- **Typography scale ≠ font size.** `MaterialTheme.typography.bodyLarge` carries line height,
  letter spacing and font weight; overriding only `fontSize` breaks vertical rhythm.

### 7 · 🧠 Misconceptions

- 🧠 *"`MaterialTheme` is a `Context` theme."* It is a `CompositionLocal` provider. It has no
  relationship to the Android theme except for interop surfaces (dialogs/windows) which still resolve
  the platform theme.
- 🧠 *"Dynamic colour means the app follows the wallpaper."* It means the *scheme* is derived from
  wallpaper-extracted source colours through the tonal algorithm; the result is a full accessible
  role set, not literal wallpaper colours.
- 🧠 *"Material 3 Expressive is a different library."* Google documents it as the next evolution of
  M3, implemented in Compose Material 3 — the same `androidx.compose.material3` artifact.
- 🧠 *"You must use Material to use Compose."* `androidx.compose.foundation` has no Material
  dependency; a fully custom design system on `CompositionLocal` is a first-class option and is how
  most brand-heavy apps ship.
- 🧠 *"Dark theme is `Color.Black` backgrounds."* M3 dark surfaces are dark greys that get *lighter*
  with elevation; pure black plus tonal elevation produces invisible hierarchy.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| `CompositionLocal` theming | Type-safe, subtree-scoped, previewable, no `Context` plumbing | Implicit dependency invisible in signatures; hard to lint for "component reads a colour it shouldn't" |
| Material 3 | Complete accessible role system, dynamic colour, well-specified components | Large API surface; several APIs behind `ExperimentalMaterial3Api`; opinionated shape/motion defaults you may fight |
| Dynamic colour | Free personalisation; strong OS integration | API 31+ only; brand dilution; contrast must be re-verified per palette |
| Custom design system | Exact brand fidelity; smaller surface | You now own contrast, dark theme, states, elevation and every component |
| `staticCompositionLocalOf` | No read-tracking overhead | Any change recomposes the entire provided subtree |

### 9 · 🎯 When to use / avoid

| Situation | Use | Instead of |
|---|---|---|
| New consumer app | `MaterialTheme` (M3) + optional dynamic colour | Rolling your own component set |
| Strong brand, bespoke components | Custom design system on `CompositionLocal`, reusing M3 tokens where possible | Overriding M3 component internals |
| Value provided once at app start | `staticCompositionLocalOf` | `compositionLocalOf` |
| Value that changes at runtime | `compositionLocalOf` | `staticCompositionLocalOf` |
| Widely-used value that would go through 6 layers | `CompositionLocal` | Parameter drilling |
| A value one child needs | Parameter | `CompositionLocal` — implicit deps are a cost, not a default |
| Fast-moving expressive components | Wrap behind your own composable, then swap centrally | Calling experimental APIs from 200 call sites |

### 10 · 🔍 How to observe it

- **Multipreview**: `@PreviewLightDark` and `@PreviewDynamicColors` render a composable across both
  schemes (and dynamic wallpaper variants) in one pass — the cheapest theming regression check.
- **Accessibility Scanner** / contrast checkers on a dynamic palette — dynamic colour is where
  contrast regressions actually appear.
- `adb shell cmd uimode night yes|no` toggles dark mode without touching the device UI.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/designsystems/material3>
- [Material 3 colour roles](https://m3.material.io/styles/color/roles)
- Cross-chapter: [24 · Library Design & Publishing](24-library-design-and-publishing.md) for shipping
  a design system as an artifact; [Accessibility](#accessibility) below for the contrast obligations
  that a colour scheme creates.

---

## Text

### 1 · In one line
Show text with `Text`. For input, let one `TextFieldState` own what the user types.

### 2 · The problem it solves
This is the text field most tutorials teach:

```kotlin
TextField(value = name, onValueChange = { viewModel.onNameChanged(it) })
```

The keyboard sends a letter, your callback passes it to the ViewModel, the ViewModel updates a flow, the flow reaches the screen, and only then does the field show the letter. If anything on that path is slow or on another thread, the next letter is typed against old text. Fast typists see letters swap places or the cursor jump.

The newer form removes the round trip. The field and your code share one object that holds the text, the cursor and the selection, and edits are applied to it at once:

```kotlin
val name = rememberTextFieldState()
TextField(state = name, label = { Text("Name") })
// read it when you need it: name.text.toString()
```

`rememberTextFieldState` also survives rotation and process death.

### 3 · Example

```kotlin
// ✅ State-based input: TextFieldState is the single owner. No onValueChange,
//    therefore no async round trip and no cursor-jump / reordering class of bug.
@Composable
fun MembershipNumberField(state: TextFieldState = rememberTextFieldState()) {
    TextField(
        state = state,
        label = { Text("Membership number") },
        lineLimits = TextFieldLineLimits.SingleLine,
        keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
        // Runs BEFORE the edit is committed: the state never contains anything invalid.
        inputTransformation = InputTransformation
            .maxLength(16)
            .then { if (!asCharSequence().all(Char::isDigit)) revertAllChanges() },
        // Presentation only: the state stays "1234567812345678"; the user sees groups of 4.
        // No OffsetMapping to write, so backspace behaves correctly by construction.
        outputTransformation = OutputTransformation {
            for (position in listOf(12, 8, 4)) if (length > position) insert(position, " ")
        },
    )
}

// Reading the value where you need it — a snapshot read, so only readers recompose.
@Composable
fun JoinButton(numberState: TextFieldState, onJoin: (String) -> Unit) {
    val digits = numberState.text.toString()
    Button(onClick = { onJoin(digits) }, enabled = digits.length == 16) { Text("Join") }
}

// Validating asynchronously without ever mediating the keystrokes.
@Composable
fun UsernameField(state: TextFieldState, check: suspend (String) -> Boolean) {
    var available by remember { mutableStateOf<Boolean?>(null) }
    LaunchedEffect(state) {
        snapshotFlow { state.text.toString() }
            .collectLatest { name ->             // a new letter cancels the block below
                available = null                 // "not known yet", not the previous answer
                if (name.isEmpty()) return@collectLatest
                delay(400)                       // wait for a pause in typing
                available = check(name)
            }
    }
    TextField(state = state, isError = available == false, label = { Text("Username") })
}
```

```kotlin
// AnnotatedString with a real, accessible link — not a pointerInput hack.
@Composable
fun TermsNotice(onOpen: (String) -> Unit) {
    val text = buildAnnotatedString {
        append("By continuing you accept our ")
        withLink(
            LinkAnnotation.Clickable(
                tag = "terms",
                styles = TextLinkStyles(
                    style = SpanStyle(
                        color = MaterialTheme.colorScheme.primary,
                        textDecoration = TextDecoration.Underline,
                    )
                ),
                linkInteractionListener = { onOpen("https://example.com/terms") },
            )
        ) { append("Terms of Service") }
        append(".")
    }
    Text(text)   // focusable, keyboard-activatable, and announced as a link by TalkBack
}
```

### 4 · Why it was designed this way

The state-based API makes `TextFieldState` the **single owner** of text, selection and composition,
and removes the `onValueChange` callback entirely. That is the whole design: with no callback there
is no place to introduce asynchrony, so the IME and the app cannot disagree. Edits are applied to the
state object synchronously; the app observes rather than mediates.

The transformation split follows from the same reasoning:

- `InputTransformation` runs **before** an edit is stored. It can refuse or change it (maximum length,
  digits only).
- `OutputTransformation` changes only what is **shown**, for example spaces in a card number. The stored
  text has no spaces. The older `VisualTransformation` needed you to supply a table of cursor positions
  (an *offset mapping*) for this, and small mistakes in it made backspace delete the wrong digit.

The `Text`/`BasicText` split exists so that `foundation` has no Material dependency: `BasicText`
provides layout and rendering; `Text` adds theme-derived colour and typography.

### 5 · 🏗️ How it works internally

- **Rendering path for text**: `AnnotatedString` + `TextStyle` → font resolution
  (`FontFamily.Resolver`, which may suspend for downloadable fonts) → shaping → line breaking under the
  incoming `Constraints` → `TextLayoutResult` (per-line metrics, per-character offsets, `getBoundingBox`,
  `getOffsetForPosition`) → draw. Shaping dominates, so `Text` caches the `TextLayoutResult` and reuses
  it when text, style, constraints, density and layout direction are unchanged.
- **`AnnotatedString`** is a `String` plus three range lists: `SpanStyle` ranges (character-level:
  colour, weight, `fontSize`, `textDecoration`), `ParagraphStyle` ranges (block-level: alignment, line
  height, text direction), and generic annotations — including `LinkAnnotation.Url` /
  `LinkAnnotation.Clickable`, which make links first-class: they are focusable, keyboard-activatable
  and exposed to accessibility, which the old `ClickableText` + `pointerInput` approach never was.
- **`TextFieldState`** holds the text, the selection range, and the IME composition range.
  `rememberTextFieldState(initialText)` is `rememberSaveable`-backed, so it survives configuration
  change and process death. Reading it (`state.text`) is a snapshot read; editing goes through
  `state.edit { … }` or the IME pipeline. `SecureTextField` builds on it with obfuscation policy for
  passwords. `TextFieldLineLimits.SingleLine` / `MultiLine(minHeightInLines, maxHeightInLines)`
  replaces the ambiguous `singleLine`/`maxLines`/`minLines` triple, and `KeyboardActionHandler`
  replaces `KeyboardActions`.
- **Fonts.** `FontFamily(Font(R.font.inter_regular, FontWeight.Normal))` for bundled fonts;
  downloadable fonts resolve asynchronously through a provider (Google Fonts) with
  `androidx.compose.ui.text.googlefonts`, requiring a certificate declaration in resources. Async
  resolution means the first frame may render a fallback — budget for it rather than blocking.
- **`autoSize`** shrinks text to fit its constraints instead of ellipsising — useful for headline
  slots with unpredictable localised lengths. For example,
  `Text(title, maxLines = 1, autoSize = TextAutoSize.StepBased(minFontSize = 14.sp, maxFontSize = 28.sp))`
  tries sizes in steps and uses the largest that fits.


**Emoji.** `androidx.emoji2` is auto-initialised via `androidx.startup` and back-ports emoji glyphs on
older API levels. What a reader sees as one character may be stored
as several: the family emoji 👨‍👩‍👧 has a `String.length` of 8. Cutting a string at a fixed `length` can
therefore break an emoji in half.

### 6 · ⚠️ Caveats & gotchas

- **Do not mirror `TextFieldState` into a `ViewModel` `StateFlow` on every keystroke.** That
  re-introduces the exact async round trip the API removed. Hoist the *state object* itself, or read
  it with `snapshotFlow` at a debounce boundary.
- **`rememberTextFieldState` saves the text** with the screen's state. That is wrong for secrets. Do not
  use it for passwords or payment card numbers. Hold a password in `remember { TextFieldState() }`, which is
  never written to the saved state, and accept that it must be typed again after a rotation. For payments, use your payment provider's own component,
  so that the number never passes through your code.
- **`state.text` is a `CharSequence`, not a `String`.** `state.text == "abc"` is false; use
  `state.text.toString()` or `contentEquals`.
- **`InputTransformation` runs on every edit** — keep it cheap and pure; a regex compiled inside it
  runs per keystroke.
- **Downloadable fonts resolve asynchronously**; the first composition renders a fallback, and a
  layout that assumed the final metrics will shift.
- **`maxLines = 1` + `overflow = Ellipsis` on a `Row` with `weight`** is the standard truncation
  pattern; without `weight` the text pushes siblings off-screen instead.
- **Truncating by `String.length` splits emoji and combining marks.** Use `BreakIterator` or a
  grapheme-aware helper.
- **Text is often the most expensive part of a row**, because fitting letters into lines is real work.
  Measure before blaming anything else in a list of long texts.
- **Font scale up to 200 %** is a system setting; fixed-height text containers clip. Test it.

### 7 · 🧠 Misconceptions

- 🧠 *"`BasicTextField` is the modern API and `TextField` is legacy."* The axis is Material vs
  foundation, not old vs new. The old/new axis is `value`/`onValueChange` vs `TextFieldState` — and
  both `TextField` and `BasicTextField` have state-based overloads.
- 🧠 *"`onValueChange` is fine if I update state synchronously."* It is fine *until* something between
  the callback and the render is asynchronous — a `ViewModel` hop, a `Flow`, or a validation call.
  The state-based API removes the possibility rather than the symptom.
- 🧠 *"`OutputTransformation` needs an `OffsetMapping`."* That was `VisualTransformation`'s
  requirement, and its main source of bugs. `OutputTransformation` does not.
- 🧠 *"`Text` and `BasicText` differ in performance."* `Text` resolves theme colour and typography and
  then delegates. The cost is text layout, which is identical.
- 🧠 *"emoji2 is only for old devices."* It also normalises newer emoji sequences; disabling it
  produces tofu for sequences the device font predates.

### 8 · ✅❌ Pros & cons

| Choice | ✅ | ❌ |
|---|---|---|
| State-based `TextField` | No async round trip; survives config change and process death; transformation split removes offset mapping | Migration is a redesign of validation/persistence boundaries, not a rename |
| Value-based `TextField` | Familiar; trivial to bind to an existing `StateFlow<String>` | Reordering/cursor-jump bugs under fast IME input; `VisualTransformation` offset mapping |
| `AnnotatedString` + `LinkAnnotation` | Links are focusable, keyboard-operable and accessible | Building it per recomposition allocates; `remember` it when the inputs are stable |
| `BasicText`/`BasicTextField` | No Material dependency; full control | You supply every decoration, colour and state |
| Downloadable fonts | No APK size cost for the font files | Async first frame; provider certificate config; offline fallback must be designed |
| `autoSize` | Headlines survive long localisations without ellipsis | Re-measures to find a fit; avoid in long lists |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Any new text input | `TextField(state = rememberTextFieldState())` | `value`/`onValueChange` |
| Password entry | `SecureTextField` | `TextField` + `PasswordVisualTransformation` |
| Formatted display (card, phone, currency) | `OutputTransformation` | `VisualTransformation` + hand-written `OffsetMapping` |
| Constraining input | `InputTransformation` | Filtering inside `onValueChange` |
| Line count control | `TextFieldLineLimits` | `singleLine` + `maxLines` + `minLines` |
| Inline links | `LinkAnnotation` in an `AnnotatedString` | `ClickableText` / `pointerInput` on text |
| Fully custom editing surface | `BasicTextField` + your own decoration | Fighting `TextField`'s Material internals |
| Text on a `Canvas` | `rememberTextMeasurer()` + cached `TextLayoutResult` | Measuring inside the draw lambda |

### 10 · 🔍 How to observe it

```kotlin
// Layout facts: line count, per-line bounds, hit-testing offsets.
Text(
    text = title,
    onTextLayout = { layout: TextLayoutResult ->
        Log.d("Text", "lines=${layout.lineCount} didOverflow=${layout.hasVisualOverflow}")
    },
)
```

- **Font scale**: `adb shell settings put system font_scale 2.0` (reset with `1.0`) — the fastest way
  to find clipped text.
- **Locale**: `@Preview(locale = "ar")` shows the right-to-left layout. The pseudo-locale `en-XA` makes
  strings longer to reveal cut-off text: enable `isPseudoLocalesEnabled` for the debug build and choose
  "English (XA)" in the device's language settings.
- **IME behaviour**: test with a predictive/gesture keyboard and a CJK IME — composing-region bugs
  only appear there.
- **Semantics**: `printToLog` shows the text field's editable text and selection as assistive
  technology sees them.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/text/user-input>
- [Text in Compose](https://developer.android.com/develop/ui/compose/text)
- Cross-chapter: [The rendering path](#the-rendering-path) for text measurement cost;
  [18 · Security & Privacy](18-security-and-privacy.md) for password/autofill handling.

---

## Accessibility

### 1 · In one line
Alongside the picture, Compose keeps a description of what each element *means* and what can be done with it. Screen readers, switches, keyboards and tests all use that description.

### 2 · The problem it solves
Turn on TalkBack, Android's screen reader, and swipe through a message list. A careless row is read as four stops: "avatar, image", "Alice", "See you at 6", "2". The listener has to assemble the meaning, and a list of twenty messages takes eighty swipes. The star icon says nothing about being on or off, and swipe-to-delete does not exist at all for someone who cannot see the row.

The description Compose keeps is called the **semantics tree**. `Text` and Material buttons fill it in for you. You add what the program cannot guess: which pieces belong together, what an icon means, and what a gesture does.

```kotlin
Icon(Icons.Default.Delete, contentDescription = "Delete message")   // meaningful
Icon(Icons.Default.Person, contentDescription = null)               // decoration: skip it
```

### 3 · Example

```kotlin
// ❌ BEFORE: the row and the star are separate stops, the texts are read as fragments,
//    the star has no state, and the avatar is described although it adds nothing.
@Composable
fun MessageRowBroken(thread: Thread, onOpen: () -> Unit, onToggleStar: () -> Unit) {
    Row(Modifier.testTag("message_row").clickable { onOpen() }) {
        Image(painterResource(thread.avatar), contentDescription = "avatar")   // decorative!
        Text(thread.sender)
        Text(thread.snippet)
        Text("${thread.unreadCount}")
        Icon(
            imageVector = if (thread.starred) Icons.Filled.Star else Icons.Outlined.StarBorder,
            contentDescription = "star",
            modifier = Modifier.size(24.dp).clickable { onToggleStar() },      // no space reserved
        )
    }
}

// ✅ AFTER: one merged node with a role, a state description and a custom action;
//    the star is a real 48dp toggle; decoration is removed from the tree.
@Composable
fun MessageRow(thread: Thread, onOpen: () -> Unit, onToggleStar: () -> Unit) {
    Row(
        Modifier
            .testTag("message_row")                       // tests only
            .clickable(onClickLabel = "Open conversation") { onOpen() }
            .semantics(mergeDescendants = true) {
                // Composed, human-ordered utterance instead of four fragments.
                contentDescription =
                    "${thread.sender}. ${thread.snippet}. ${thread.unreadCount} unread"
                stateDescription = if (thread.starred) "Starred" else "Not starred"
                customActions = listOf(
                    CustomAccessibilityAction(
                        label = if (thread.starred) "Remove star" else "Add star",
                        action = { onToggleStar(); true },
                    )
                )
            }
    ) {
        Image(
            painter = painterResource(thread.avatar),
            contentDescription = null,                    // decorative ⇒ omitted, not ""
        )
        Column(Modifier.weight(1f)) {
            Text(thread.sender, style = MaterialTheme.typography.titleMedium)
            Text(thread.snippet, maxLines = 1, overflow = TextOverflow.Ellipsis)
        }
        IconToggleButton(                                 // enforces the 48dp target
            checked = thread.starred,
            onCheckedChange = { onToggleStar() },
            modifier = Modifier.clearAndSetSemantics { },  // parent's custom action covers it
        ) {
            Icon(
                imageVector = if (thread.starred) Icons.Filled.Star else Icons.Outlined.StarBorder,
                contentDescription = null,
            )
        }
    }
}

// A custom drawn control needs its semantics written by hand — nothing is inferred.
@Composable
fun VolumeDial(value: Float, onValueChange: (Float) -> Unit) {
    Canvas(
        Modifier
            .size(56.dp)
            .semantics {
                contentDescription = "Volume"
                // A range makes services treat it as an adjustable control, like a slider.
                progressBarRangeInfo = ProgressBarRangeInfo(value, 0f..1f)
                stateDescription = "${(value * 100).roundToInt()} percent"
                setProgress { target -> onValueChange(target.coerceIn(0f, 1f)); true }
            }
    ) { /* draw the dial */ }
}
```

### 4 · Why it was designed this way

In the View system the description came from the views themselves: one node per `View`, with `importantForAccessibility` to leave some out. A chart drawn by a single view was one silent rectangle. Compose has no object per element on the platform side, so the description had to be a tree of its own. The counterpart of `importantForAccessibility="no"` is `null` as the `contentDescription` for a decorative image, or `Modifier.semantics { hideFromAccessibility() }` for something that is on screen but should be passed over.

Separating meaning from rendering has three consequences the API is built around:

- **Merging.** Accessibility services want a row read as one utterance ("Alice, 3 unread messages"),
  not four separate focusable nodes. `semantics(mergeDescendants = true)` (and the `Modifier.clickable`
  default) merges a subtree into one node.
- **Clearing.** Decorative content must be *removed* from the tree, not described. That is why
  `contentDescription = null` on an `Icon` is correct and `""` is not: `null` marks it decorative.
- **Tests and assistive tech share the tree.** `onNodeWithText`, `onNodeWithContentDescription` and
  `assertIsSelected` read the same properties TalkBack does. Writing a test therefore verifies
  accessibility — *if* you assert on semantics rather than on `testTag`.

### 5 · 🏗️ How it works internally

Each `Modifier.semantics { }` contributes a `SemanticsConfiguration` to its `LayoutNode`. Compose
builds a `SemanticsOwner` view of the tree and bridges it to the platform through an
`AccessibilityNodeProvider` on the host `AndroidComposeView`, translating Compose semantics into
`AccessibilityNodeInfo` and platform actions.

| Property / API | Meaning |
|---|---|
| `contentDescription` | Spoken label for a node with no text. `null` ⇒ decorative, omitted from the tree |
| `text` | The visible text (set automatically by `Text`) |
| `stateDescription` | The *state* in words: "selected", "3 of 7", "on" |
| `role = Role.Button` | What kind of control it is; drives the trailing "button"/"switch" utterance and gesture affordances |
| `onClick(label = "Open profile") { }` | Action + the verb TalkBack announces ("double-tap to *open profile*") |
| `customActions` | Actions only reachable by gesture, exposed in TalkBack's local context menu |
| `liveRegion = LiveRegionMode.Polite` | Announce changes without moving focus (validation errors, timers) |
| `heading()` | Enables heading-by-heading navigation |
| `disabled()` / `selected` / `toggleableState` | State that services announce and act on |
| `mergeDescendants = true` | Collapse the subtree into one accessible node |
| `clearAndSetSemantics { }` | Discard the subtree's semantics and substitute your own |
| `testTag` | Test identifier only — **not** exposed as a label to assistive services |

**Touch targets.** The 48 dp minimum is about the size of an adult's fingertip. (By the definition of a dp it
is 7.6 mm; Google's guidance puts it at about 9 mm.) Material components reserve that much space, so a 24 dp `Icon` inside an `IconButton` has room
for a 48 dp target. For a bare 24 dp `Icon(Modifier.clickable { })`, Compose does extend the touchable
area beyond the icon, but it reserves no *space*. Two such icons side by side have overlapping targets,
and taps near the border go to one or the other. Use an `IconButton`, or put
`minimumInteractiveComponentSize()` before the size modifier.

**Merging semantics.** `Modifier.clickable` sets `mergeDescendants = true` implicitly, which is why a
clickable `Row` reads as one node. Nested clickables therefore create nested merged nodes — usually
undesirable; give the inner control `clearAndSetSemantics` or restructure.

**Keyboard and focus.** The same tree serves people with a keyboard, a TV remote or a switch. *Focus* is the element that receives key presses. Everything `clickable` can take focus with Tab and be pressed with Enter. Two things you may have to add are a sensible starting point and a key for a custom action:

```kotlin
@Composable
fun SearchDialog(onClose: () -> Unit) {
    val field = remember { FocusRequester() }
    LaunchedEffect(Unit) { field.requestFocus() }       // start in the text field

    Column(
        Modifier.onPreviewKeyEvent { event ->           // sees keys before the children do
            if (event.key == Key.Escape && event.type == KeyEventType.KeyUp) {
                onClose()
                true                                    // handled: do not pass it on
            } else false
        }
    ) {
        TextField(rememberTextFieldState(), Modifier.focusRequester(field))
        Button(onClick = onClose) { Text("Close") }
    }
}
```

Test it by putting the phone or mouse away and using only Tab, Shift+Tab, Enter and Escape.

### 6 · ⚠️ Caveats & gotchas

- **`contentDescription = ""` is not `null`.** An empty string creates a focusable node that
  announces nothing — a silent trap for the user. `null` removes it.
- **Describing decoration is worse than skipping it.** "Image, avatar, image" is noise.
- **`Modifier.size(24.dp).clickable {}` reserves no room for a finger.** Wrap it in a Material button,
  or give the node 48 dp with a smaller drawn icon.
- **`clearAndSetSemantics` on the wrong node deletes real information** — including text the user
  needs. Use it to suppress *duplication*, not content.
- **`liveRegion` on a frequently-changing value floods the user.** Reserve `Polite` for meaningful
  transitions and never use `Assertive` for routine updates.
- **Custom gestures are invisible.** Drag-to-reorder, swipe-to-delete and pinch have no accessibility
  representation unless you add `customActions`.
- **Colour is not state.** A red border communicating "invalid" needs `stateDescription` or an error
  semantics property as well.
- **`testTag` in production builds** is retained in the semantics tree; it is not a leak, but relying
  on it in tests hides the accessibility gaps those tests would otherwise reveal.

### 7 · 🧠 Misconceptions

- 🧠 *"`testTag` helps accessibility."* It is a test identifier. TalkBack never speaks it and Switch
  Access never targets it.
- 🧠 *"Material components are accessible by default."* They provide roles, minimum target sizes and
  click labels. They cannot know that your row's four `Text`s are one logical item, or that a colour
  means "error".
- 🧠 *"Accessibility is for blind users."* Switch Access, Voice Access, keyboard navigation, large
  font scales and reduced-motion settings all read the same tree. Large text cut off in a
  fixed-height `Row` affects far more people than TalkBack users.
- 🧠 *"Adding `contentDescription` everywhere improves it."* Over-description is a recognised defect:
  each redundant node is another swipe the user must make.
- 🧠 *"You need TalkBack expertise to test."* Turning it on and traversing one screen with swipe-right
  finds most defects in minutes.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| Semantics tree | Works for fully custom-drawn UI where the View system needed `ExploreByTouchHelper` | Nothing is inferred for custom drawing — silence is the default |
| Merging | One natural utterance per row | Implicit merging via `clickable` surprises people; nested clickables produce nested merged nodes |
| Shared with tests | Every semantics assertion doubles as an accessibility check | Only if you assert on semantics; `testTag`-only tests prove nothing |
| `customActions` | Makes gesture-only interactions reachable | Extra API surface per gesture; easily forgotten |
| 48 dp enforcement in Material | Free compliance for standard components | Custom composables get no enforcement and no warning |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| A row that should read as one item | `semantics(mergeDescendants = true) { contentDescription = … }` | Four separate `contentDescription`s |
| Purely decorative image | `contentDescription = null` | `""` or "decorative image" |
| Communicating on/off, selected, progress | `stateDescription` / `toggleableState` / `setProgress` | Colour or icon shape alone |
| A gesture-only action | `customActions` | Nothing — the action is unreachable |
| Locating a node in a test | Prefer `onNodeWithText` / `onNodeWithContentDescription`; use `testTag` to disambiguate | `testTag` as the default locator |
| Suppressing duplicated child semantics | `clearAndSetSemantics { }` on the child | Removing the child's `contentDescription` (breaks reuse) |
| Announcing an async result | `liveRegion = LiveRegionMode.Polite` | Moving focus programmatically |

### 10 · 🔍 How to observe it

```kotlin
// Print the description. Tests use the merged tree by default. Accessibility services receive the
// unmerged one and do their own grouping, so look at both, and confirm with TalkBack itself.
composeTestRule.onRoot(useUnmergedTree = false).printToLog("MERGED")
composeTestRule.onRoot(useUnmergedTree = true).printToLog("UNMERGED")

// Assert on meaning, not on tags.
composeTestRule
    .onNodeWithContentDescription("Alice. See you at 6. 2 unread")
    .assertHasClickAction()
    .assert(SemanticsMatcher.expectValue(SemanticsProperties.StateDescription, "Starred"))
```

Manual passes that find real bugs fast:
- **TalkBack** — swipe right through the screen; count how many stops a single row takes.
- **Accessibility Scanner** (Play Store app) — flags contrast and touch-target failures.
- **Font scale**: `adb shell settings put system font_scale 2.0` — then look for clipped text.
- **Switch Access / keyboard**: Tab through the screen; anything unreachable is a defect.

### 11 · 📚 References

- [Accessibility in Compose](https://developer.android.com/develop/ui/compose/accessibility) and [API defaults, including touch targets](https://developer.android.com/develop/ui/compose/accessibility/api-defaults)
- Cross-chapter: [17 · Testing](17-testing.md) for semantics-based test strategy;
  [Gestures & input](#gestures--input) — every custom gesture owes a `customActions` entry.

---

## Edge-to-edge (mandatory at targetSdk 36)

### 1 · In one line
Your app draws behind the system bars. Android tells you how much they cover, and you add that much padding, once.

### 2 · The problem it solves
You raise `targetSdk` and the title now sits under the clock, while the Save button is half covered by the navigation bar. Nothing in your layout changed. The *window* did: it used to stop at the bars, and now it covers the whole display.

```text
┌──────────────────────┐ ← top of the window
│ 10:42          ▂▄▆ 🔋 │   status bar: 24 dp or more
├──────────────────────┤ ← safe area starts here
│  Title               │
│                      │
│            [ Save ]  │
├──────────────────────┤ ← safe area ends here
│        ━━━━━         │   navigation bar: about 24 dp with gestures, 48 dp with buttons
└──────────────────────┘ ← bottom of the window
```

The amount each side is covered is called an **inset**. The quickest correct fix for a simple screen is one modifier:

```kotlin
Column(Modifier.safeDrawingPadding()) { … }
```

But then a photo or a list also stops short of the bars, and the design looks boxed in. The better result is to let the background reach the edges and keep only text and buttons inside the safe area. The rest of this section is about doing that without adding the same space twice.

**Which versions?** On Android 15, apps that target API 35 are drawn edge to edge, with a temporary opt-out. For apps that target API 36, that opt-out no longer works on Android 16. Calling `enableEdgeToEdge()` gives you the same behaviour on older versions, so you design one layout.

### 3 · Example

A complete single-screen migration, including the double-padding bug shown broken then fixed:

```kotlin
// 1. Activity — enable it before setContent.
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge()            // androidx.activity.enableEdgeToEdge
        super.onCreate(savedInstanceState)
        setContent { AppTheme { ProfileScreen(imageUrl = "https://example.com/ada.jpg") } }
    }
}
```

```kotlin
// 2. ❌ BROKEN — double bottom padding.
// BottomNavigationBar wraps Material's NavigationBar, which adds the system bar's height to itself.
// A bar you draw yourself must do that too, for example with navigationBarsPadding() inside the bar.
@Composable
fun ProfileScreen(imageUrl: String) {
    Scaffold(bottomBar = { BottomNavigationBar() }) { innerPadding ->
        Column(
            Modifier
                .padding(innerPadding)          // includes space for the bottom bar + nav bar
                .navigationBarsPadding()        // ❌ adds the SAME nav-bar inset a second time
                .verticalScroll(rememberScrollState())
        ) {
            ProfileHeader(imageUrl)
            ProfileDetails()
        }
    }
}
```

The symptom is subtle and device-dependent: on a 3-button-navigation device the extra gap is ~48 dp
and obvious; on gesture navigation it is ~24 dp and reads as "slightly wrong spacing" — which is why
it ships.

```kotlin
// 3. ✅ FIXED — apply once, then consume so descendants see zero remaining inset.
@Composable
fun ProfileScreen(imageUrl: String) {
    Scaffold(bottomBar = { BottomNavigationBar() }) { innerPadding ->
        Column(
            Modifier
                .padding(innerPadding)
                .consumeWindowInsets(innerPadding)   // ✅ descendants now see 0 for these insets
                .verticalScroll(rememberScrollState())
        ) {
            ProfileHeader(imageUrl)
            ProfileDetails()
            // A nested component may now safely ask for navigationBarsPadding():
            // it resolves to 0 here, and to the real value if this component is
            // reused on a screen with no Scaffold.
        }
    }
}
```

```kotlin
// 4. A list: it draws under the bar while scrolling, but its last row stops above the bar.
@Composable
fun Inbox(messages: List<Message>) {
    Scaffold { innerPadding ->
        LazyColumn(
            modifier = Modifier.consumeWindowInsets(innerPadding),
            contentPadding = innerPadding,          // padding inside the scrolling content
        ) {
            items(messages, key = { it.id }) { MessageRow(it) }
        }
    }
}
```

```kotlin
// 5. Full-bleed content with only the interactive parts inset — the common
//    "hero image behind the status bar, buttons safe" pattern.
@Composable
fun ProfileHeader(imageUrl: String) {
    Box {
        AsyncImage(                                       // draws behind the status bar
            model = imageUrl,
            contentDescription = null,
            modifier = Modifier.fillMaxWidth().height(280.dp),
        )
        IconButton(
            onClick = { /* back */ },
            modifier = Modifier
                .windowInsetsPadding(                     // sides too: a cutout moves there in landscape
                    WindowInsets.safeDrawing.only(WindowInsetsSides.Top + WindowInsetsSides.Horizontal)
                )
                .padding(8.dp),                           // inset first, then visual padding
        ) { Icon(Icons.AutoMirrored.Filled.ArrowBack, contentDescription = "Back") }
    }
}
```

The picture reaches the top edge only if nothing above it has already used the top inset. Inside the `ProfileScreen` of step 3, `padding(innerPadding)` pushes the whole column below the status bar. For a full-bleed header, apply only the bottom part there, `Modifier.padding(bottom = innerPadding.calculateBottomPadding())`, and consume only that part.

```kotlin
// 6. A chat composer that rides the keyboard animation.
@Composable
fun ChatScreen(messages: ImmutableList<Message>) {
    Column(
        Modifier
            .fillMaxSize()
            .imePadding()                                  // animates with the IME on API 30+
            .navigationBarsPadding()
    ) {
        LazyColumn(Modifier.weight(1f), reverseLayout = true) {
            items(messages, key = { it.id }) { MessageRow(it) }
        }
        MessageComposer()
    }
}
```

Test matrix that actually catches inset bugs: **gesture navigation**, **3-button navigation**,
**display cutout in landscape** (the cutout moves to a side inset), **IME open**, **hardware
keyboard attached** (IME inset is 0 but the app must not assume it), **split-screen**.

### 4 · Why it was designed this way

The inset API is a **consumption chain**, and it has to be, because a window has several inset
*sources* (status bar, navigation bar, IME, display cutout, system gestures, caption bar) and several
independent consumers at different tree depths. A boolean cannot express that. So:

- Insets are **typed** — `WindowInsets.statusBars`, `navigationBars`, `ime`, `displayCutout`,
  `systemGestures` — plus composed aliases: `systemBars` = status + navigation + caption;
  `safeDrawing` = everything you must not draw under; `safeContent` = `safeDrawing` + `safeGestures`.
- Applying an inset **consumes** it for the subtree, so an inner component asking for the same inset
  gets zero. Without consumption semantics, every layer would have to know what its ancestors did.

`enableEdgeToEdge()` exists as an AndroidX Activity API rather than a manifest flag because it also
picks the **system bar icon contrast policy** (light icons on dark content and vice versa,
including the scrim behaviour needed on older API levels), which is a runtime decision.

### 5 · 🏗️ How it works internally

1. `ComponentActivity.enableEdgeToEdge(statusBarStyle, navigationBarStyle)` calls
   `WindowCompat.setDecorFitsSystemWindows(window, false)` and applies the requested
   `SystemBarStyle` (transparent / auto-contrast). It must run before/around `setContent`.
2. The platform dispatches a `WindowInsetsCompat` to the decor view on every layout and on every
   system-bar/IME change.
3. Compose's `WindowInsetsHolder` (installed by the Compose `AndroidComposeView`) turns that into
   snapshot state. `WindowInsets.systemBars` and friends read that state.
4. `Modifier.windowInsetsPadding(insets)` is a **layout modifier**: during measurement it reads the
   *currently unconsumed* portion of `insets`, converts it to padding, and then marks that portion
   consumed for its subtree.
5. `Modifier.consumeWindowInsets(insets)` / `consumeWindowInsets(paddingValues)` marks insets
   consumed **without** adding padding — the tool for "my parent already handled this".
6. `Scaffold` measures the bars you give it, which must handle their own insets (Material's do). It then
   passes `PaddingValues` to the content lambda: the height of a bar where there is one, and
   `contentWindowInsets` where there is none. That padding is *applied by you*; `Scaffold` does not consume it on your
   behalf inside the content lambda, which is precisely where the double-padding bug lives.
7. The **IME** inset (`WindowInsets.ime`) animates with the keyboard on API 30+, so
   `Modifier.imePadding()` produces a smooth, frame-synchronised resize rather than a jump. The
   activity still needs `android:windowSoftInputMode="adjustResize"`.

### 6 · ⚠️ Caveats & gotchas

- **Order matters in the modifier chain.** `Modifier.padding(16.dp).windowInsetsPadding(...)` and
  `Modifier.windowInsetsPadding(...).padding(16.dp)` produce different results; apply insets first,
  then visual padding.
- **`consumeWindowInsets` with the wrong argument is worse than none.** Consuming
  `WindowInsets.safeDrawing` when you only applied `systemBars` hides the cutout inset from children.
- **`Scaffold`'s `innerPadding` must be applied to the content**, not ignored — the most common
  "content under the bottom bar" report is an unused `innerPadding` parameter.
- **`imePadding()` needs `adjustResize`.** With `adjustPan` the window translates and the inset never
  changes.
- **Cutouts are not only at the top.** In landscape the cutout becomes a left/right inset; a
  hard-coded `statusBarsPadding()` does nothing for it. Use `safeDrawing`/`displayCutout`.
- **`safeContent` includes gesture insets** and will add side padding on gesture-nav devices — correct
  for draggable content, excessive for plain text.
- **Dialogs and bottom sheets have their own windows** and their own inset handling; wrapping their
  content in `safeDrawingPadding()` is usually wrong.
- **Colours behind transparent bars must be checked in both themes** — `enableEdgeToEdge()`'s auto
  contrast picks icon colour, not your background.

### 7 · 🧠 Misconceptions

- 🧠 *"`enableEdgeToEdge()` handles insets for me."* It only stops the window reserving space and sets
  bar styling. Every inset decision after that is yours.
- 🧠 *"Edge-to-edge is a visual style."* It is how the window works. For apps targeting API 36 on Android
  16 there is no opting out.
- 🧠 *"`fitsSystemWindows` is the old name for this."* `fitsSystemWindows` consumed *all* insets as
  padding on one View. The Compose model applies *typed* insets at potentially several layers.
- 🧠 *"Applying `navigationBarsPadding()` twice just adds a bit of space."* It adds a full second
  inset, and the resulting layout is off by exactly the nav bar height — a shipped, visible defect.
- 🧠 *"Insets are constant per device."* They change with rotation, multi-window, IME, foldable
  posture and even 3-button vs gesture navigation switched at runtime.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| Typed insets | Express "top here, bottom there"; correct on cutouts and IME | Six-plus inset types to learn; wrong type is a silent layout bug |
| Consumption chain | Components become reusable across screens with different chrome | Double-consumption and under-consumption are both silent; no lint catches them |
| `enableEdgeToEdge()` | One call; handles bar styling and older-API scrims | Must be called before/around `setContent`; does not apply any padding |
| `imePadding()` | Frame-synchronised keyboard motion on API 30+ | Requires `adjustResize`; janky if the composer subtree recomposes per frame |
| `Scaffold` | Handles bars, FAB, snackbar insets | Its `innerPadding` is applied *by you* — the single largest source of double padding |

### 9 · 🎯 When to use / avoid

| Goal | Use | Not |
|---|---|---|
| Whole screen must avoid all system UI | `Modifier.safeDrawingPadding()` | `statusBarsPadding()` alone (misses cutouts) |
| Only the top | `windowInsetsPadding(WindowInsets.safeDrawing.only(WindowInsetsSides.Top))` | `padding(top = 24.dp)` |
| Content already inset by a parent | `consumeWindowInsets(innerPadding)` | Removing the child's inset modifier (breaks reuse elsewhere) |
| Text-input screens | `imePadding()` on the column that must move | `Modifier.padding(bottom = imeHeight)` computed manually |
| Draggable/edge-swipe surfaces | `safeContent` (includes gesture insets) | `safeDrawing` |
| Full-bleed media | No inset on the media; inset only the controls | `safeDrawingPadding()` on the whole screen |

### 10 · 🔍 How to observe it

```bash
# Force 3-button navigation to expose the largest bottom inset
adb shell cmd overlay enable com.android.internal.systemui.navbar.threebutton
# Back to gesture navigation
adb shell cmd overlay enable com.android.internal.systemui.navbar.gestural

# Simulate a display cutout (Developer options → Display cutout also works)
adb shell cmd overlay enable com.android.internal.display.cutout.emulation.tall
```

Then read the values live:

```kotlin
val insets = WindowInsets.safeDrawing.asPaddingValues()
SideEffect { Log.d("Insets", "top=${insets.calculateTopPadding()} bottom=${insets.calculateBottomPadding()}") }
```

Layout Inspector makes double padding visible too: select the content and its parents in turn, and look for
two gaps of the same height at the bottom.

### 11 · 📚 References

- [Window insets in Compose](https://developer.android.com/develop/ui/compose/system/insets) and [which Material components handle insets themselves](https://developer.android.com/develop/ui/compose/system/material-insets)
- Cross-chapter: [06 · App Components, Manifest & Resources](06-app-components-manifest-resources.md)
  for `windowSoftInputMode`; [19 · Platform Internals](19-platform-internals.md) for the window
  manager's inset dispatch.

---

## Adaptive & large screens

### 1 · In one line
Design for the size of the *window*, not the type of device, and change the layout at a few agreed widths.

### 2 · The problem it solves
Your mail app shows a list, and tapping a message opens it. On a tablet the same list is 1,280 dp wide with one short line per row, and you go back and forth between two nearly empty screens. There is room for both side by side.

It is tempting to ask "is this a tablet?". But the tablet may show your app in half the screen, at 640 dp. A foldable is a phone until it is opened. A phone connected to a monitor has a window of any size. The useful question is "how wide is my window *now*?", and it can change while the app is running.

To avoid every team inventing its own numbers, Android defines **window size classes**:

```mermaid
flowchart LR
    C["Compact<br/>under 600 dp<br/>one pane, bottom bar"] --> M["Medium<br/>600 to 839<br/>usually one pane, side rail"]
    M --> E["Expanded<br/>840 to 1199<br/>two panes"]
    E --> L["Large<br/>1200 to 1599<br/>two panes, more space"]
    L --> X["Extra-large<br/>1600 and up<br/>up to three panes"]
```

Height has classes as well: compact is under 480 dp, medium up to 899, expanded from 900. A phone on its side is wide but very short, which leaves little room for a top bar.

```kotlin
val sizeClass = currentWindowAdaptiveInfoV2().windowSizeClass
val twoPanes = sizeClass.isWidthAtLeastBreakpoint(WindowSizeClass.WIDTH_DP_EXPANDED_LOWER_BOUND)
```

(`currentWindowAdaptiveInfoV2` is the form since Material 3 Adaptive 1.3. The older `currentWindowAdaptiveInfo` is deprecated and knows only the first three widths by default.)

**You can no longer refuse.** Apps used to lock themselves to portrait. For apps that target API 36, Android 16 ignores orientation, aspect-ratio and "not resizable" settings on displays whose shorter side is at least 600 dp. Games are exempt. A manifest property, `PROPERTY_COMPAT_ALLOW_RESTRICTED_RESIZABILITY`, postpones the change, but it has no effect once you target API 37.

### 3 · Example

First the general idea in plain Kotlin. The selected message lives *above* both layouts, so changing the window does not lose it:

```kotlin
@Composable
fun MailScreen(threads: List<Thread>) {
    var selectedId by rememberSaveable { mutableStateOf<String?>(null) }
    val wide = currentWindowAdaptiveInfoV2().windowSizeClass
        .isWidthAtLeastBreakpoint(WindowSizeClass.WIDTH_DP_EXPANDED_LOWER_BOUND)

    if (wide) {
        Row {
            ThreadList(threads, onSelect = { selectedId = it }, Modifier.weight(1f))
            ThreadDetail(selectedId, Modifier.weight(2f))
        }
    } else if (selectedId == null) {
        ThreadList(threads, onSelect = { selectedId = it })
    } else {
        BackHandler { selectedId = null }
        ThreadDetail(selectedId)
    }
}
```

Open a message on an unfolded phone and close the phone: the message stays open, now in a single pane. Back returns to the list.

The adaptive library does the same with animation, gaps around a hinge and correct back behaviour:

```kotlin
@OptIn(ExperimentalMaterial3AdaptiveApi::class)
@Composable
fun AdaptiveMailScreen(threads: List<Thread>) {
    val navigator = rememberListDetailPaneScaffoldNavigator<String>()   // the key is a thread id
    val scope = rememberCoroutineScope()

    NavigableListDetailPaneScaffold(
        navigator = navigator,
        listPane = {
            AnimatedPane {
                ThreadList(
                    threads = threads,
                    onSelect = { id ->
                        scope.launch {
                            navigator.navigateTo(ListDetailPaneScaffoldRole.Detail, id)
                        }
                    },
                )
            }
        },
        detailPane = {
            AnimatedPane {
                // null on a wide window before anything is chosen: show a hint, not a blank pane
                ThreadDetail(navigator.currentDestination?.contentKey)
            }
        },
    )
}
```

The app's main destinations need the same treatment. `NavigationSuiteScaffold` shows a bottom bar in a narrow window and a side rail in a wider one, from a single list of items:

```kotlin
@Composable
fun MailApp() {
    var destination by rememberSaveable { mutableStateOf(MailDestination.entries.first()) }

    NavigationSuiteScaffold(
        navigationSuiteItems = {
            MailDestination.entries.forEach { item ->       // an enum with a label and an icon
                item(
                    selected = item == destination,
                    onClick = { destination = item },
                    icon = { Icon(item.icon, contentDescription = null) },
                    label = { Text(item.label) },
                )
            }
        }
    ) {
        MailContent(destination)
    }
}
```

**Changing how many panes fit.** The scaffolds decide with a *directive*: how many panes may stand side by side, how much space goes between them, how wide a pane would like to be, and which areas to avoid, such as a hinge. `calculatePaneScaffoldDirective` works it out from the window, and you can adjust the answer before passing it on (these functions need the same `@OptIn` as above):

```kotlin
val directive = calculatePaneScaffoldDirective(currentWindowAdaptiveInfoV2())
    .copy(defaultPanePreferredWidth = 320.dp)        // a narrower list
val navigator = rememberListDetailPaneScaffoldNavigator<String>(scaffoldDirective = directive)
```

If your content is readable in two narrow panes, `calculatePaneScaffoldDirectiveWithTwoPanesOnMediumWidth` allows two from 600 dp.

Posture-aware layout — tabletop mode splits above/below the hinge:

```kotlin
@Composable
fun VideoScreen(activity: Activity) {
    val layoutInfo by remember(activity) {
        WindowInfoTracker.getOrCreate(activity).windowLayoutInfo(activity)
    }.collectAsStateWithLifecycle(initialValue = null)

    val fold = layoutInfo?.displayFeatures
        ?.filterIsInstance<FoldingFeature>()
        ?.firstOrNull()

    val tabletop = fold?.state == FoldingFeature.State.HALF_OPENED &&
        fold.orientation == FoldingFeature.Orientation.HORIZONTAL

    if (tabletop) {
        // Video above the hinge, controls below — the classic tabletop affordance.
        Column {
            val density = LocalDensity.current
            VideoSurface(Modifier.height(with(density) { fold.bounds.top.toDp() }))
            Spacer(Modifier.height(with(density) { fold.bounds.height().toDp() }))   // the hinge itself
            PlaybackControls(Modifier.weight(1f))
        }
    } else {
        Box { VideoSurface(Modifier.fillMaxSize()); PlaybackControlsOverlay() }
    }
}
```

### 4 · Why it was designed this way

Size classes are deliberately coarse, because designers can draw a few layouts and not one for every
width. Between two breakpoints the layout stretches; at a breakpoint it changes.

The older tool was resource folders such as `layout-sw600dp`. `sw` is the *shorter* side, whichever way
the screen is turned. A phone of 400 × 900 dp has `sw` 400 in both orientations, although on its side
it is 900 dp wide. Folders also cannot describe a half-folded screen, and with Compose the choice is
ordinary Kotlin code.

The Material 3 Adaptive library then encodes the *canonical layouts* rather than leaving every app to
re-derive them, because the hard part is not "am I wide?" — it is navigation and state: which pane is
the navigation target, what happens to the detail pane when the window shrinks, and how the back
stack behaves across those transitions.

### 5 · 🏗️ How it works internally

**Window size class.** `currentWindowAdaptiveInfoV2()` (from `androidx.compose.material3.adaptive`)
returns a `WindowAdaptiveInfo` containing `windowSizeClass` (an
`androidx.window.core.layout.WindowSizeClass`) and posture information. It is backed by snapshot
state derived from the window metrics, so it updates on rotation, fold, and multi-window resize —
and recomposes only the readers.

**Canonical scaffolds** in `androidx.compose.material3.adaptive`:

| Composable | Canonical layout | Behaviour |
|---|---|---|
| `NavigationSuiteScaffold` | App-level navigation | Switches bottom bar ↔ navigation rail (↔ drawer) by size class and posture |
| `ListDetailPaneScaffold` | List-detail | Two side-by-side panes on expanded; one pane on compact/medium, with the pane you navigated to shown |
| `SupportingPaneScaffold` | Supporting pane | Main content + a supporting pane on expanded; main only on compact/medium |

`NavigableListDetailPaneScaffold` and `NavigableSupportingPaneScaffold` add back handling, including the predictive back animation, on top of the plain versions. If your app uses Navigation 3 ([chapter 07](07-lifecycle-viewmodel-navigation.md)), the `adaptive-navigation3` artifact offers the same layouts as scene strategies (`rememberListDetailSceneStrategy`).

**Foldables.** `WindowInfoTracker.getOrCreate(context).windowLayoutInfo(activity)` emits
`WindowLayoutInfo` whose `displayFeatures` may contain a `FoldingFeature` with:
`state` (`FLAT` / `HALF_OPENED`), `orientation` (`HORIZONTAL` / `VERTICAL`),
`occlusionType` (`NONE` / `FULL`) and `bounds`. Tabletop posture is
`state == HALF_OPENED && orientation == HORIZONTAL`; book posture is the vertical equivalent. The
`bounds` matter because a hinge with `occlusionType == FULL` must not have content underneath it.
`currentWindowAdaptiveInfoV2()` reports the posture too so most apps never touch `WindowInfoTracker` directly.

**Multi-window and configuration.** Resizing is a configuration change; if your activity does not
declare `configChanges` for it, the activity is recreated, and state held only in `remember` or in the
Activity is lost (a ViewModel survives). Adaptive
UI therefore forces you to get `rememberSaveable`/`SavedStateHandle` right — a two-pane → one-pane
transition must remember which item was selected.

**Input beyond touch.** Large screens mean keyboard, mouse and stylus:
`Modifier.onKeyEvent`/`onPreviewKeyEvent`, focus traversal via `FocusRequester`/`focusGroup`, hover
via `Modifier.hoverable` and `pointerHoverIcon`, right-click by checking
`event.buttons.isSecondaryPressed` in a `pointerInput` block, stylus pressure through
`PointerInputChange.pressure`, and stylus tilt from the underlying `MotionEvent` (`AXIS_TILT`). Drag-and-drop between apps uses
`Modifier.dragAndDropSource` / `dragAndDropTarget` with `ClipData`-backed transfer.


### 6 · ⚠️ Caveats & gotchas

- **Old portrait assumptions now run in landscape.** Look for camera previews, fixed heights and
  full-width images; they break first.
- **Do not read `Configuration.screenWidthDp` to make pane decisions** — it is the *window*, but the
  size-class API also encodes the breakpoint policy and posture; hand-rolled thresholds drift from
  Material's.
- **State must be hoisted above the panes.** Selection stored inside the detail pane's composition
  disappears when the window shrinks and the pane is removed.
- **A blank detail pane on expanded windows is a bug, not an empty state.** Either select a default
  item or render an informative placeholder.
- **Multi-window resize is a configuration change** and will recreate the activity unless declared —
  plain `remember` is lost. `rememberSaveable`, `SavedStateHandle` and the ViewModel itself survive.
- **Foldable hinge occlusion**: content under a `FULL`-occlusion hinge is invisible, not merely
  divided.
- **Keyboard/mouse are not optional on large screens.** Focus order, Tab traversal, Escape-to-dismiss
  and right-click menus are quality-bar items on ChromeOS and desktop windowing.
- **Test at sizes, not devices.** Resizable emulators and multi-window are the fast path;
  device-name-based branching is always wrong.

### 7 · 🧠 Misconceptions

- 🧠 *"Window size class describes the device."* It describes the **current app window**. In
  split-screen on a tablet your window can be compact.
- 🧠 *"Expanded means tablet."* Expanded means ≥ 840 dp wide — a phone in desktop windowing, a
  ChromeOS window, or an unfolded foldable all qualify.
- 🧠 *"`sw600dp` folders are equivalent."* They look at the shorter side, so they cannot tell a wide,
  short window from a narrow one.
- 🧠 *"Adaptive is a layout problem."* It is a navigation and state-restoration problem wearing a
  layout costume; the pane transitions are where bugs live.
- 🧠 *"Foldables need a special code path."* Most apps need only size classes; posture matters for
  media, camera and dual-pane reading experiences.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| `WindowSizeClass` | A few sizes that designers can deliver; based on the window, so split screen works | Coarse — some layouts genuinely need a continuous breakpoint |
| Adaptive scaffolds | Canonical layouts, pane navigation and back behaviour solved once | Fast-moving API surface with experimental annotations; opinionated pane semantics |
| `FoldingFeature` | Real posture and hinge bounds instead of guesswork | Requires an `Activity`; only meaningful on a small fraction of devices |
| API 36 ignoring orientation locks | Apps use the whole large screen | Existing portrait-only apps break with no code change on their side |
| Multi-window support | Broader usage contexts | Activity recreation on resize unless configured; doubles the state-restoration test matrix |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Top-level navigation that adapts | `NavigationSuiteScaffold` | Manually swapping `NavigationBar`/`NavigationRail` |
| List → detail | `ListDetailPaneScaffold` | Two `NavHost`s side by side |
| Main + contextual side content | `SupportingPaneScaffold` | A `Row` with a hard-coded width fraction |
| A single component that reflows | `BoxWithConstraints` (its own space) | `currentWindowAdaptiveInfoV2()`, which describes the whole window |
| Media/camera on foldables | `FoldingFeature` posture | Size class alone |
| Deciding "tablet or phone" | Nothing — ask about the window instead | `Build.MODEL`, `smallestScreenWidthDp`, `isTablet()` helpers |

### 10 · 🔍 How to observe it

```bash
# Resize the window without a physical device (emulator/desktop windowing)
adb shell wm size 1600x2560
adb shell wm density 320          # 1600 px at density 320 (2 px per dp) = 800 dp: medium
adb shell wm size reset
adb shell wm density reset
```

Android Studio's **resizable emulator** with the foldable/tablet/desktop presets is the practical
tool: it emits real `FoldingFeature`s. In previews, `@PreviewScreenSizes` renders the standard
reference window sizes in one pass. In tests, `DeviceConfigurationOverride.ForcedSize` gives a composable a
window size of your choice, and `StateRestorationTester` checks that the selection survives recreation.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/layouts/adaptive/get-started-with-adaptive-apps>
- [Window size classes](https://developer.android.com/develop/adaptive-apps/guides/use-window-size-classes) and [list-detail layouts](https://developer.android.com/develop/ui/compose/layouts/adaptive/list-detail)
- [Android 16 behaviour changes](https://developer.android.com/about/versions/16/behavior-changes-16), including the orientation rules and the temporary opt-out
- Cross-chapter: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md) for
  saved state across pane changes; [06 · App Components](06-app-components-manifest-resources.md) for
  `configChanges` and manifest attributes.

---

## Gestures & input

### 1 · In one line
Use the ready-made modifier for the gesture whenever there is one. Write your own detector only for a gesture that nothing provides.

### 2 · The problem it solves
You need a button-like card. This reacts to taps:

```kotlin
Modifier.pointerInput(Unit) { detectTapGestures { onOpen() } }
```

So does this:

```kotlin
Modifier.clickable { onOpen() }
```

They look equivalent. The first gives no ripple, cannot be reached with a keyboard, and is invisible to TalkBack. The second handles all three. That is the reason for the rule above.

A **pointer** is a finger, a mouse or a pen. A drag begins only after the pointer has moved a small distance, the **touch slop**, so that a slightly shaky tap is still a tap. When two elements both want a gesture, for example a swipeable row inside a scrolling list, one of them **consumes** the movement, and the other sees that it is taken.

### 3 · Example

A handle for reordering a list: press and hold, then drag. A quick swipe must still scroll the list. Foundation has a detector for exactly this, and we add actions for people who cannot drag:

```kotlin
@Composable
fun ReorderHandle(
    onMove: (dragAmountY: Float) -> Unit,
    onMoveUpByOne: () -> Unit,
    onMoveDownByOne: () -> Unit,
) {
    val latestOnMove by rememberUpdatedState(onMove)
    Box(
        Modifier
            .size(48.dp)                                   // room for a finger
            .pointerInput(Unit) {                          // runs once, so read the latest lambda
                detectDragGesturesAfterLongPress { change, dragAmount ->
                    change.consume()                       // ours now: the list must not scroll
                    latestOnMove(dragAmount.y)
                }
            }
            // Custom gestures are invisible to TalkBack unless you say what they do.
            .semantics {
                contentDescription = "Reorder item"
                customActions = listOf(
                    CustomAccessibilityAction("Move up") { onMoveUpByOne(); true },
                    CustomAccessibilityAction("Move down") { onMoveDownByOne(); true },
                )
            }
    ) { Icon(Icons.Default.DragHandle, contentDescription = null) }
}
```

**When you do need your own detector**, build it from smaller suspend functions. This one calls `onHold` when a press lasts long enough, and does nothing if the finger lifts first or another element takes the gesture:

```kotlin
suspend fun PointerInputScope.detectHold(onHold: () -> Unit) {
    awaitEachGesture {
        val down = awaitFirstDown()
        val longPress = awaitLongPressOrCancellation(down.id)   // null: lifted or taken by others
        if (longPress != null) onHold()
    }
}
```

Read it aloud and it describes the gesture: for each gesture, wait for a finger, wait for a long press, then act. A common hand-written version uses `withTimeoutOrNull(…) { waitForUpOrCancellation() } == null` as the test for "still pressed". It has a bug: `waitForUpOrCancellation()` also returns `null` when the gesture is cancelled, so a scroll is reported as a hold.

**Nested scrolling.** A header should shrink before the list starts to scroll, and grow again when the list is back at the top. The parent sees the movement both before the list (`onPreScroll`) and after it (`onPostScroll`), and answers how much it used:

```kotlin
@Composable
fun CollapsingHeaderScreen(maxHeaderPx: Float, content: @Composable () -> Unit) {
    var headerOffset by remember { mutableFloatStateOf(0f) }

    val connection = remember(maxHeaderPx) {
        object : NestedScrollConnection {
            override fun onPreScroll(available: Offset, source: NestedScrollSource): Offset {
                val delta = available.y
                // Collapse the header before letting the list scroll (upward drags only).
                if (delta >= 0f) return Offset.Zero
                val previous = headerOffset
                headerOffset = (headerOffset + delta).coerceIn(-maxHeaderPx, 0f)
                val consumed = headerOffset - previous
                return Offset(0f, consumed)
            }

            override fun onPostScroll(
                consumed: Offset,
                available: Offset,
                source: NestedScrollSource,
            ): Offset {
                // Dragging down and the list is already at its top: bring the header back.
                if (available.y <= 0f) return Offset.Zero
                val previous = headerOffset
                headerOffset = (headerOffset + available.y).coerceIn(-maxHeaderPx, 0f)
                return Offset(0f, headerOffset - previous)
            }
        }
    }

    Box(Modifier.nestedScroll(connection)) {
        content()                                                     // give the list top padding
        Header(Modifier.graphicsLayer { translationY = headerOffset })   // no recomposition
    }
}
```

With a header of 200 px, drag up by 50 px: the header uses all 50 and the list does not move. After 200 px the header is gone and the list takes the rest. Material's `TopAppBar` with a `scrollBehavior` does this for you.

### 4 · Why it was designed this way

If you know Views: there, a parent claimed a gesture by returning `true` from `onInterceptTouchEvent`, and a child could object with `requestDisallowInterceptTouchEvent`. A horizontal `ViewPager` inside a vertical list inside a collapsing header became a negotiation spread over three classes. Compose replaces those flags with code that waits for events in order.

Two constraints:

- **Composability of gestures.** A detector that is a suspending function can be composed with
  `coroutineScope { launch { … }; launch { … } }` and cancelled structurally, so "detect taps and
  drags simultaneously" is expressible without a shared mutable state machine.
- **Explicit propagation instead of implicit interception.** Compose runs each pointer event through
  three **passes**: `Initial` (parent → child, "I want first refusal"), `Main` (child → parent, the
  normal case) and `Final` (parent → child, "here's what was consumed"). This replaces
  `onInterceptTouchEvent` with a declarative pass choice, and makes "a parent can veto" and "a child
  wins by default" both expressible without flags.

Consumption is the arbitration protocol: calling `change.consume()` marks the change so ancestors
observing on `Main`/`Final` see it as already handled.

### 5 · 🏗️ How it works internally

`Modifier.pointerInput(key1) { … }` creates a `SuspendingPointerInputModifierNode` that runs your
block in a coroutine tied to the node. Inside, `awaitPointerEventScope { }` gives you
`awaitPointerEvent(pass = PointerEventPass.Main)`, which suspends until the next pointer event
reaches this node on that pass.

The high-level detectors are ordinary suspend functions built on that primitive:

| Detector | Built from | Notable behaviour |
|---|---|---|
| `detectTapGestures` | `awaitFirstDown` → `waitForUpOrCancellation` | Distinguishes tap / double-tap / long-press by timing; `onPress` gives you the press-and-release lifecycle |
| `detectDragGestures` | `awaitFirstDown` → `awaitTouchSlopOrCancellation` → `drag` | Does **not** start until touch slop is exceeded |
| `detectTransformGestures` | multi-pointer centroid math | Pan + zoom + rotate in one callback |
| `Modifier.draggable(rememberDraggableState { delta -> })` | `detectDragGestures` on one axis | Adds `startDragImmediately`, `onDragStopped(velocity)` |
| `Modifier.scrollable(rememberScrollableState { })` | `draggable` + fling | Owns fling via `FlingBehavior`, and participates in nested scroll |
| `Modifier.transformable(rememberTransformableState { zoom, pan, rotation -> })` | `detectTransformGestures` | State-based equivalent for pinch surfaces |

**Touch slop** is the distance a pointer must travel before a drag is recognised, so that a slightly
imprecise tap is still a tap. It comes from `LocalViewConfiguration.current.touchSlop` (a density-
and platform-derived value — do not hard-code a dp number). `awaitTouchSlopOrCancellation` returns
the *post-slop* delta, which is why a well-written drag has no visible jump at gesture start.

**Velocity tracking.** `VelocityTracker.addPosition(uptimeMillis, position)` accumulates samples and
`calculateVelocity()` fits a curve to produce px/s. `Modifier.draggable`'s `onDragStopped` and
`scrollable`'s fling already do this for you; you only need a manual tracker in a custom
`pointerInput`.

**Nested scroll.** `Modifier.nestedScroll(connection)` inserts a `NestedScrollConnection` into a
chain. The dispatch order per scroll delta is: parents' `onPreScroll` (outermost first) → the
scrolling child consumes what it can → parents' `onPostScroll` (innermost first). Flings mirror this
with `onPreFling`/`onPostFling` (both `suspend`, so a parent can animate before releasing the fling).
This is how a collapsing toolbar consumes scroll *before* the list gets it.

### 6 · ⚠️ Caveats & gotchas

- **`pointerInput(Unit)` keeps the values from when it started.** If it uses a value that changes, make
  it a key (`pointerInput(itemId)`). If it uses a callback that changes, use `rememberUpdatedState`.
- **Re-keying `pointerInput` cancels an in-flight gesture.** Keying on something that changes during
  the drag (like the drag offset) makes the gesture die mid-stroke.
- **Consuming on `Initial` steals input from every descendant.** Use `Main` unless you deliberately
  need first refusal.
- **Hard-coded slop values break on other densities and on stylus/mouse.** Always read
  `viewConfiguration.touchSlop`.
- **`detectDragGestures` ignores the pre-slop movement** — using `change.position` instead of the
  drag amount produces a visible jump at gesture start.
- **`onPreFling`/`onPostFling` are `suspend`** — long work there stalls the fling.
- **Mouse and stylus are not fingers.** `PointerEvent.changes.first().type` distinguishes
  `PointerType.Mouse`/`Stylus`/`Touch`; hover events only exist for mouse/stylus, and stylus needs
  larger cancel tolerance.
- **A custom gesture with no semantics is unusable by TalkBack, switch access and keyboard.**

### 7 · 🧠 Misconceptions

- 🧠 *"`pointerInput` is the modern way to handle touch."* It is the *low-level* way.
  `clickable`/`draggable`/`scrollable`/`toggleable` already carry semantics, ripple, focus, keyboard
  and accessibility support that a raw `pointerInput` does not.
- 🧠 *"`consume()` is like returning `true` from `onTouchEvent`."* It is per-`PointerInputChange`, not
  per-gesture, and it is advisory: a node observing on `Initial` already saw the event.
- 🧠 *"Nested scroll needs a special parent like `CoordinatorLayout`."* Any node with
  `Modifier.nestedScroll` participates; `scrollable`/lazy layouts are dispatchers and consumers by
  default.
- 🧠 *"Touch slop is a Compose thing."* It is `ViewConfiguration` behaviour shared with the View
  system so gestures feel identical across both.
- 🧠 *"`clickable` gives me a proper 48 dp target."* Compose extends the touch area of a small element,
  but reserves no space, so neighbours can overlap. See [Accessibility](#accessibility).

### 8 · ✅❌ Pros & cons

| Choice | ✅ | ❌ |
|---|---|---|
| High-level modifiers | Semantics, ripple, focus, keyboard, hover, accessibility included; nested-scroll aware | Fixed behaviour; no access to raw pointer stream |
| `pointerInput` + detectors | Any gesture expressible; sequential code instead of a state machine | Zero accessibility by default; one coroutine per node; re-keying cancels gestures |
| `NestedScrollConnection` | Composes cleanly across arbitrary depth; pre/post + fling hooks | Easy to double-consume; `suspend` fling hooks can stall motion |
| Manual `VelocityTracker` | Exact control of the fling handoff | You must reset tracking per gesture or velocities blend across gestures |
| Consuming on `Initial` | Parent can veto | Silently breaks every descendant's interactivity |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Tap / long-press with ripple + a11y | `Modifier.combinedClickable` | `detectTapGestures` |
| Single-axis drag with fling | `Modifier.draggable` + `onDragStopped` | Raw `pointerInput` |
| Scrollable custom surface | `Modifier.scrollable(state, orientation)` | Manual delta accumulation |
| Pinch-zoom/rotate photo viewer | `Modifier.transformable` | `detectTransformGestures` unless you need raw centroid |
| Collapsing toolbar / pull-to-refresh | `NestedScrollConnection` | Reading `LazyListState.firstVisibleItemScrollOffset` in composition |
| Long-press-then-drag reorder | `pointerInput` + `detectDragGesturesAfterLongPress` | A hand-written timeout |
| Anything custom | …plus `semantics { customActions }` | Shipping without it |

### 10 · 🔍 How to observe it

```bash
# Show every touch and its coordinates on device (Developer options equivalent)
adb shell settings put system show_touches 1
adb shell settings put system pointer_location 1
```

In tests, `performTouchInput { down(center); moveBy(Offset(0f, 40f)); up() }` drives the detector
deterministically; `swipeWithVelocity` exercises fling handoff. For accessibility, enable TalkBack
and confirm your `customActions` appear in the local context menu — if they do not, the gesture is
unreachable for those users.

### 11 · 📚 References

- [Understand gestures](https://developer.android.com/develop/ui/compose/touch-input/pointer-input/understand-gestures) and [nested scrolling](https://developer.android.com/develop/ui/compose/touch-input/scroll/nested-scroll-modifiers)
- Cross-chapter: [08 · View System & RecyclerView](08-view-system-and-recyclerview.md) for the
  `onInterceptTouchEvent` model this replaced; [Accessibility](#accessibility) above for the
  semantics half of every custom gesture.

---

## Animation

### 1 · In one line
Say where a value should end up, and Compose moves it there frame by frame. Take direct control only when a finger is involved.

### 2 · The problem it solves
A card should fade in when it becomes selected. Without animation it jumps from 40% to 100%. One function turns the jump into a movement:

```kotlin
val alpha by animateFloatAsState(if (selected) 1f else 0.4f, label = "card alpha")
Card(Modifier.graphicsLayer { this.alpha = alpha }) { … }
```

`animateFloatAsState` returns state whose value changes a little each frame until it reaches the target. The value is read inside `graphicsLayer { }`, in the draw phase, so the card does not recompose sixty times a second.

Now tap twice quickly. Halfway to 100% the target becomes 40% again. The value turns round smoothly from where it is, with the speed it had. The default movement is a **spring**, which always has a current position and speed, so it can change direction at any moment. A **tween** runs for a fixed time instead.

Pick the API by asking what drives the change:

| What drives it | Use |
|---|---|
| A value in your state | `animateFloatAsState`, `animateDpAsState`, `animateColorAsState` |
| Something appears or disappears | `AnimatedVisibility` |
| One content replaces another | `AnimatedContent` |
| Several values that belong to one state | `updateTransition` |
| A finger, or anything you must stop and steer | `Animatable` |

### 3 · Example

Swipe a row to archive it. While the finger is down the row follows it exactly; on release it continues with the finger's speed, either off the screen or back. `Animatable` holds one value and its speed, and starting a new movement on it stops the previous one:

```kotlin
@Composable
fun SwipeToArchive(onArchive: () -> Unit, content: @Composable () -> Unit) {
    val offsetX = remember { Animatable(0f) }          // owns value AND velocity
    val scope = rememberCoroutineScope()
    val threshold = with(LocalDensity.current) { 96.dp.toPx() }
    val latestOnArchive by rememberUpdatedState(onArchive)

    Box(
        Modifier
            .semantics {                               // the same action without a swipe
                customActions = listOf(
                    CustomAccessibilityAction("Archive") { latestOnArchive(); true }
                )
            }
            // Before graphicsLayer on purpose. Positions are measured relative to this node, and a
            // node that moves with the finger would report almost no movement, so almost no speed.
            .pointerInput(Unit) {
                val tracker = VelocityTracker()
                detectHorizontalDragGestures(
                    onDragStart = { tracker.resetTracking() },
                    onHorizontalDrag = { change, delta ->
                        tracker.addPosition(change.uptimeMillis, change.position)
                        // snapTo cancels any in-flight animation and follows the finger exactly.
                        scope.launch { offsetX.snapTo(offsetX.value + delta) }
                    },
                    onDragEnd = {
                        val velocity = tracker.calculateVelocity().x
                        scope.launch {
                            if (offsetX.value < -threshold) {
                                // Continue with the user's real velocity — no visual discontinuity.
                                offsetX.animateTo(-size.width.toFloat(), initialVelocity = velocity)
                                latestOnArchive()
                            } else {
                                offsetX.animateTo(0f, initialVelocity = velocity)
                            }
                        }
                    },
                    onDragCancel = { scope.launch { offsetX.animateTo(0f) } },
                )
            }
            .graphicsLayer { translationX = offsetX.value },   // draw-phase read: no recomposition
        content = { content() },
    )
}
```

Coordinated multi-property change with one source of truth:

```kotlin
enum class CardState { Collapsed, Expanded }

@Composable
fun ExpandableCard(state: CardState) {
    val transition = updateTransition(state, label = "card")
    // All three stay in lockstep because they share one frame-clock-driven transition.
    val corner by transition.animateDp(label = "corner") {
        if (it == CardState.Expanded) 0.dp else 16.dp
    }
    val elevation by transition.animateDp(label = "elevation") {
        if (it == CardState.Expanded) 0.dp else 4.dp
    }
    val scrimAlpha by transition.animateFloat(
        transitionSpec = { tween(durationMillis = 220, easing = FastOutSlowInEasing) },
        label = "scrim",
    ) { if (it == CardState.Expanded) 0.6f else 0f }

    Surface(shape = RoundedCornerShape(corner), tonalElevation = elevation) { /* ... */ }
}
```

### 4 · Why it was designed this way

In the View system an `ObjectAnimator` or `ViewPropertyAnimator` was an object beside your data. Stop it halfway and the view stood at a position your data knew nothing about, and a new animation started without the old one's speed. In Compose the moving value is itself state, so what is on screen and what your code reads are the same number.

The frame clock is the key design choice. `withFrameNanos { }` suspends the calling coroutine until
the next frame callback; on Android the implementation is backed by `Choreographer`. Because every
animation is a coroutine suspended on that clock, three properties fall out for free:

- **Cancellation** is structured — leaving composition cancels the animation scope.
- **Coordination** is automatic — all animations resume in the same frame callback, so they cannot
  drift relative to each other.
- **Testability** — substitute a `TestMonotonicFrameClock` and drive time deterministically instead
  of sleeping.

Spring is the *default* spec (not `tween`) because physically-based motion is interruptible in a way
duration-based motion is not: a spring has a current velocity, so retargeting mid-flight is a
continuous operation, whereas retargeting a `tween` requires restarting a duration.

### 5 · 🏗️ How it works internally

| API | Shape | Interruptible | Use |
|---|---|---|---|
| `animateFloatAsState` / `animateDpAsState` / `animateColorAsState` … | `State<T>`, target-driven | Retargets smoothly (spring keeps velocity) | Declarative state → value |
| `Animatable<T, V>` | Object you own, suspend functions | Fully — `animateTo`, `snapTo`, `stop`, `animateDecay` | Gestures, flings, imperative sequencing |
| `updateTransition(state)` | `Transition<S>` with child `animateX` | Retargets as a group | Several properties driven by one enum/state |
| `AnimatedVisibility` | Enter/exit of a subtree | Reversible mid-flight | Show/hide with enter+exit specs |
| `AnimatedContent` | Swap between contents of `S` | Yes, with `ContentTransform` | Content that *changes*, not just appears |
| `Crossfade` | Simple fade between contents | Yes | The trivial case of `AnimatedContent` |
| `rememberInfiniteTransition` | Never-ending loop | n/a (cancel by leaving composition) | Shimmer, pulsing indicators |
| `Modifier.animateContentSize()` | Animates the node's measured size change | Yes | Expanding cards, growing text |

Under the hood, `animate*AsState` is `Animatable` plus a `LaunchedEffect` that calls `animateTo`
whenever the target changes — which is why it retargets rather than restarts.

**`Animatable` internals.** It holds a value, a velocity vector, optional bounds
(`updateBounds(lower, upper)`), and a mutator mutex. Starting a new animation on the same
`Animatable` **cancels the previous one** through that mutex — this is the mechanism that makes
"user grabs a flying card" work: `stop()` (or a new `animateTo`) cancels the fling, and
`animateDecay(initialVelocity)` can continue from the measured velocity.

**Specs.** `spring(dampingRatio, stiffness)` — no duration, physics-derived; `tween(durationMillis,
delayMillis, easing)` — fixed duration; `keyframes { durationMillis = …; value at ms with easing }` —
explicit waypoints. `AnimationVector` is how arbitrary types animate: a `TwoWayConverter` decomposes
`Dp`/`Color`/`Offset`/`IntSize` into 1–4 floats, animates those, and reassembles.

**`LookaheadScope`** runs a speculative pre-measure pass so children can know their *destination*
size/position before the real pass, which is what makes "animate from where it will be" possible.
`SharedTransitionLayout` builds on it: it provides a `SharedTransitionScope`, and matched
`Modifier.sharedElement(rememberSharedContentState(key = "image"), animatedVisibilityScope)` /
`Modifier.sharedBounds(...)` pairs are animated between an outgoing and incoming composable, with the
element rendered into an overlay so it can escape both parents' clip bounds.
`sharedElement` is for *identical* content (hero image); `sharedBounds` is for *visually different*
content sharing a container (the container-transform pattern, and the recommended choice for `Text`
because it survives font/colour changes).

(These APIs no longer need an opt-in annotation in Compose 1.13.)

### 6 · ⚠️ Caveats & gotchas

- **`Animatable.animateTo` from the wrong scope leaks the animation past the composable's life.** Use
  `rememberCoroutineScope()` (cancelled on leaving composition) or `LaunchedEffect`, never a
  ViewModel scope for view-local motion.
- **`snapTo` inside a drag must be launched, not called** — it is a `suspend` function; calling it
  from a non-suspending gesture callback requires a scope, and each `launch` competes for the
  `Animatable`'s mutex (which is exactly why the finger always wins over an in-flight animation).
- **`rememberInfiniteTransition` keeps a frame callback alive forever.** An off-screen shimmer that
  is still composed keeps waking the frame clock; gate it on visibility.
- **`AnimatedContent` needs a `label` and a sensible `SizeTransform`** or it will jump when the two
  contents differ in size.
- **`Modifier.animateContentSize()` fights `LookaheadScope`-based layouts**; do not stack it with
  shared-element animation on the same node.
- **`tween` for gesture continuation always looks wrong** — it discards velocity. Use `spring` or
  `animateDecay`.
- **Reading an animated value in composition re-arms composition every frame.** Read it in
  `graphicsLayer { }` or `offset { }` (see [deferred reads](#deferred-reads--the-phase-model)).

### 7 · 🧠 Misconceptions

- 🧠 *"`animate*AsState` restarts when the target changes."* It **retargets**: the spring continues
  from the current value and velocity. That is why it looks right under rapid state flipping.
- 🧠 *"`Animatable` is the low-level version of `animateFloatAsState`."* It is the *stateful* version.
  The difference is ownership of value and velocity, not abstraction level.
- 🧠 *"Springs can't be tuned to a duration."* They can be shaped with `dampingRatio`/`stiffness`, and
  Compose exposes named constants; but if you truly need an exact duration (choreographed with audio,
  for example) `tween` is the correct tool.
- 🧠 *"`Crossfade` and `AnimatedContent` are the same."* `Crossfade` fades; `AnimatedContent` composes
  an enter/exit `ContentTransform` **and** animates the size change between contents.
- 🧠 *"Shared element transitions need Navigation."* They need a `SharedTransitionLayout` and a scope
  that provides `AnimatedVisibilityScope` — `AnimatedContent` and `AnimatedVisibility` both qualify.

### 8 · ✅❌ Pros & cons

| API | ✅ | ❌ |
|---|---|---|
| `animate*AsState` | One line; retargets correctly; no scope to manage | No velocity access, no `snapTo`, no bounds — unusable for gestures |
| `Animatable` | Velocity continuity, bounds, decay, mutex-based interruption | You own the coroutine scope and the cancellation semantics; more code |
| `updateTransition` | Multiple properties provably in lockstep; per-property specs; tooling shows the transition | Requires a discrete state type; overkill for one value |
| `AnimatedVisibility` / `AnimatedContent` | Handles enter/exit *and* the disposal timing of the leaving subtree | The leaving content stays composed until the exit finishes — memory and effects live longer than expected |
| `rememberInfiniteTransition` | Trivial looping motion | Keeps a frame callback pending indefinitely; drains battery if not gated |
| `SharedTransitionLayout` | Removes an entire class of manual bounds arithmetic | Overlay/clipping model must be understood; older versions need an opt-in annotation |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Colour/size follows a boolean | `animateColorAsState` / `animateDpAsState` | `Animatable` |
| Finger-tracked motion, fling, retarget with velocity | `Animatable` (+ `VelocityTracker`) | `animate*AsState` |
| Four properties driven by one enum | `updateTransition` | Four independent `animate*AsState` calls that can desync |
| Content replaced by different content | `AnimatedContent` | `Crossfade` when the sizes differ |
| Appear/disappear of a subtree | `AnimatedVisibility` | `if (visible)` + `alpha` — disposal timing breaks the exit |
| Hero image list → detail | `SharedTransitionLayout` + `sharedElement` | Manual `onGloballyPositioned` bounds math |
| Container morph with different content, or `Text` | `sharedBounds` | `sharedElement` |
| Exact duration choreography | `tween`/`keyframes` | `spring` |

### 10 · 🔍 How to observe it

- **Android Studio Animation Preview** inspects `updateTransition`, `AnimatedVisibility` and
  `animate*AsState` in a `@Preview`, with a scrubbable timeline — the fastest way to see a spec that
  is 400 ms when you thought it was 200 ms.
- **Deterministic tests**: `composeTestRule.mainClock.autoAdvance = false` then
  `mainClock.advanceTimeBy(ms)` drives the test frame clock frame by frame.
- **Layout Inspector**: an animation implemented correctly (draw-phase read) shows a *flat*
  recomposition count while it runs.
- `rememberSharedContentState(key).isMatchFound` tells you at runtime whether a shared element
  actually paired — the usual cause of "nothing animates" is a key mismatch.

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/animation/shared-elements>
- [Quick guide to animations](https://developer.android.com/develop/ui/compose/animation/quick-guide) and [value-based animations](https://developer.android.com/develop/ui/compose/animation/value-based)
- Cross-chapter: [Deferred reads](#deferred-reads--the-phase-model) below — why animated values must
  be read in `graphicsLayer`; [17 · Testing](17-testing.md) for the test clock.

---

## Predictive back (mandatory at targetSdk 36)

### 1 · In one line
Tell the system in advance whether you will handle back. It can then show the user where the gesture leads before the finger lifts.

### 2 · The problem it solves
A user edits a note, swipes back by accident, and the edit is gone. The classic protection was to override `onBackPressed()` and show a "Discard changes?" dialog. You raise `targetSdk` to 36, and on Android 16 the dialog never appears. There is no crash and no log line, because `onBackPressed()` is no longer called.

Back is now a movement that the user can watch and abandon. As the finger slides in from the edge, the screen shrinks and shows what is behind it. To choose what to show, Android has to know *at the start* whether your app will use the gesture. So you register a handler and switch it on only when you need it:

```kotlin
BackHandler(enabled = hasUnsavedChanges) { showDiscardDialog = true }
```

With no unsaved changes the handler is off, and back works as usual, preview included.

```mermaid
stateDiagram-v2
    [*] --> Started: finger moves in from the edge
    Started --> Moving: progress 0 → 1
    Moving --> Moving: finger moves
    Moving --> Committed: released far enough
    Moving --> Cancelled: moved back and released
    Committed --> [*]: navigate now
    Cancelled --> [*]: restore the screen
```

### 3 · Example

```kotlin
// ❌ BROKEN at targetSdk 36 — this override is simply never invoked.
class DetailActivity : ComponentActivity() {
    // No warning at runtime, no crash: back just finishes the activity and the
    // unsaved-changes check never runs.
    override fun onBackPressed() {
        if (hasUnsavedChanges) showDiscardDialog() else super.onBackPressed()
    }
}
```

```kotlin
// ✅ Commit-only back: a confirmation gate. No animation needed, so BackHandler is right.
@Composable
fun EditorScreen(hasUnsavedChanges: Boolean, onDiscard: () -> Unit) {
    var showDiscardDialog by remember { mutableStateOf(false) }

    // enabled is snapshot state: when there is nothing to lose, back falls through
    // to the next handler (the navigator) with no extra wiring.
    BackHandler(enabled = hasUnsavedChanges) { showDiscardDialog = true }

    if (showDiscardDialog) {
        AlertDialog(
            onDismissRequest = { showDiscardDialog = false },
            confirmButton = { TextButton(onClick = onDiscard) { Text("Discard") } },
            dismissButton = {
                TextButton(onClick = { showDiscardDialog = false }) { Text("Keep editing") }
            },
            text = { Text("Discard unsaved changes?") },
        )
    }
}
```

```kotlin
// ✅ Progress-driven back: scrub a scale+fade with the finger, reverse on cancel.
@Composable
fun PhotoDetailScreen(onNavigateBack: () -> Unit) {
    val backProgress = remember { Animatable(0f) }
    val scope = rememberCoroutineScope()
    var swipeFromLeft by remember { mutableStateOf(true) }

    PredictiveBackHandler(enabled = true) { progress: Flow<BackEventCompat> ->
        try {
            progress.collect { event ->
                swipeFromLeft = event.swipeEdge == BackEventCompat.EDGE_LEFT
                backProgress.snapTo(event.progress)                // 0f … 1f
            }
            // Flow completed normally ⇒ the user COMMITTED the gesture.
            // Destructive/navigational work belongs here, never inside collect.
            onNavigateBack()
        } catch (cancelled: CancellationException) {
            // The user changed their mind ⇒ restore the screen.
            // This coroutine is already cancelled, so animateTo() here would throw at once.
            // Run the return animation in the composable's own scope.
            scope.launch {
                backProgress.animateTo(0f, spring(stiffness = Spring.StiffnessMediumLow))
            }
            throw cancelled
        }
    }

    Box(
        Modifier
            // Deferred read: progress is read in draw, so the gesture avoids
            // composition/layout work while the finger moves.
            .graphicsLayer {
                val progress = backProgress.value
                val scale = 1f - progress * 0.1f
                scaleX = scale
                scaleY = scale
                alpha = 1f - progress * 0.35f
                // Pivot away from the swiping edge, as the system animation does.
                transformOrigin = TransformOrigin(if (swipeFromLeft) 1f else 0f, 0.5f)
            }
    ) { PhotoDetailContent() }
}
```

### 4 · Why it was designed this way

Predictive back inverts the protocol: the app **registers intent ahead of time** (an enabled callback
means "I will handle back"), so the system knows at gesture *start* whether to animate a preview of
the previous app/activity or let the app animate its own transition. That requires:

- A **registry** (`OnBackPressedDispatcher`) rather than an override chain, so enablement is queryable
  before the gesture begins.
- **Progress delivery**, so the in-app animation can be scrubbed by the finger and reversed if the
  user changes their mind.
- **Cancellation semantics**, because a back gesture can be abandoned. This is the part that breaks
  naive ports: destructive work must not happen at gesture start.

Modelling progress as a `Flow` was the natural fit — the `PredictiveBackHandler` lambda is a
suspending function receiving `Flow<BackEventCompat>`; normal completion means *committed*, a
`CancellationException` means *abandoned*.

### 5 · 🏗️ How it works internally

The details below matter when two handlers compete or when you animate the gesture yourself.

1. `BackHandler(enabled) { … }` and `PredictiveBackHandler(enabled) { … }` (both in
   `androidx.activity.compose`) register an `OnBackPressedCallback` with the
   `LocalOnBackPressedDispatcherOwner`'s dispatcher, keyed to the composable's lifecycle — leaving
   composition unregisters it.
2. Callbacks form a LIFO stack; the *most recently added enabled* callback wins. `enabled` is
   snapshot state, so toggling it re-evaluates who owns back **without** recomposing the dispatcher.
3. On gesture start the platform asks the dispatcher whether an enabled callback exists. If yes, the
   system suppresses its own cross-activity preview and routes progress to the app.
4. Progress events (`BackEventCompat`: `progress` 0f→1f, `swipeEdge`, `touchX`, `touchY`) are emitted
   into the flow as the finger moves.
5. **Commit** → the flow completes normally → the code after `collect` runs.
   **Cancel** → the collecting coroutine is cancelled → your `catch (e: CancellationException)`
   block runs and must restore state.
6. `BackHandler` is the degenerate case: it receives only the commit, with no progress.

**Why legacy code fails silently.** At `targetSdk` 36 the platform does not call
`Activity.onBackPressed()` at all. An app that overrode it gets *no* callback and *no* warning — back
simply finishes the activity. Code that waits for `KeyEvent.KEYCODE_BACK` stops
working too. Search the whole project for both before raising `targetSdk`, including dialogs and old
modules. (The platform's own `OnBackInvokedCallback` does work; most apps use the AndroidX handlers
shown here because they also cover older versions.)

### 6 · ⚠️ Caveats & gotchas

- **Never commit destructive work inside `collect`.** Deleting a draft at progress 0.3 and then having
  the user cancel is data loss with no undo path.
- **An abandoned gesture cancels your coroutine.** The `catch` block may set a value directly, but any
  suspending call in it fails immediately. Launch the return animation in another scope, then rethrow.
- **A permanently `enabled = true` handler blocks exiting the app.** Enablement must track real state;
  `BackHandler(enabled = true) { }` with an empty body is a shipped bug that makes back do nothing.
- **Reading `backProgress` in composition destroys the frame budget** — the whole point is the
  `graphicsLayer` deferred read.
- **Handler order is registration order, LIFO.** Two enabled handlers in the same subtree means the
  inner one wins; this bites when a dialog and its host both register.
- **`android:enableOnBackInvokedCallback` in the manifest** used to switch the new behaviour on. For an
  app targeting API 36, setting it to `false` switches it off for a while and brings the old callbacks
  back. Google describes this as temporary, so use it to gain time and not as the solution.
- **Test the cancel path.** Most predictive-back bugs are in the abandoned-gesture branch, which
  manual testing skips.

### 7 · 🧠 Misconceptions

- 🧠 *"`onBackPressed()` is deprecated but still works."* At `targetSdk` 36 it is **not called**.
  Deprecation warnings are the only hint you get, and code that never had them (a subclass override
  in a legacy module) gets nothing.
- 🧠 *"Predictive back is only an animation."* It is a *contract*: the system needs to know at gesture
  start whether you will handle it, in order to decide what to render behind your window.
- 🧠 *"`PredictiveBackHandler` replaces `BackHandler`."* They coexist. If you have no progress
  animation, `BackHandler` is simpler and correct.
- 🧠 *"Navigation libraries handle this for me."* They handle *their* back stack. App-level concerns —
  unsaved changes, dismissing a custom sheet, exiting a selection mode — remain yours.
- 🧠 *"Cancellation is rare."* On gesture navigation, partial swipes are common; the cancel path runs
  constantly in real usage.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| `BackHandler` | Two lines; lifecycle-scoped; `enabled` composes naturally with state | No progress; cannot animate |
| `PredictiveBackHandler` | Finger-scrubbed, reversible transitions; matches system motion | You own commit/cancel semantics; misuse causes data loss |
| Dispatcher registry | Enablement is queryable *before* the gesture; no override chain | LIFO ordering surprises with nested handlers |
| Progress as a `Flow` | Completion = commit, cancellation = abandon — no extra callbacks | `CancellationException` handling is easy to get wrong |
| Enforcement at targetSdk 36 | Consistent system-wide back behaviour | Silent failure mode for unmigrated code — no crash, no log |

### 9 · 🎯 When to use / avoid

| Situation | Use | Not |
|---|---|---|
| Confirm-before-leaving | `BackHandler(enabled = isDirty)` | `PredictiveBackHandler` |
| Custom screen-exit animation | `PredictiveBackHandler` + `graphicsLayer` | `BackHandler` + a fixed animation |
| Dismissing a bottom sheet / closing search | `BackHandler(enabled = isOpen)` | Intercepting back globally at the activity |
| Popping a navigation destination | Let the navigation library own it | A screen-level handler that duplicates the pop |
| Exiting the app | No handler at all | `BackHandler(enabled = true) { }` |

### 10 · 🔍 How to observe it

```bash
# Which callbacks has the window registered with the system? (AndroidX registers on behalf of
# its dispatcher while a handler is enabled, so your BackHandlers are not listed one by one.)
adb shell dumpsys activity <package> | grep -A 6 "WindowOnBackDispatcher"
```

In instrumented tests, `Espresso.pressBack()` exercises the commit path;
`UiDevice.pressBack()` does the same at the system level. For the cancel path, drive a partial swipe
with `UiDevice.swipe(...)` that stops short of the commit threshold. In a `@Preview`, the predictive
back animation is not simulated — test on a device or emulator with gesture navigation turned on.

### 11 · 📚 References

- [Add support for the predictive back gesture](https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture)
- Cross-chapter: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md) for
  back-stack ownership; [06 · App Components](06-app-components-manifest-resources.md) for the
  manifest-level flags.

---

## Deferred reads & the phase model

### 1 · In one line
Read a fast-changing value in the latest phase that needs it, and the earlier phases do not run at all.

### 2 · The problem it solves
Chapter 04 introduced this with a header picture. Here we put numbers on it. Imagine a header with a title, an image and three buttons, moving with the scroll at 120 frames a second.

If the scroll position is read in the header's body, then the header runs again for every frame. Children whose inputs did not change may be skipped, but the comparisons, the changed modifiers and whatever they lead to in layout and drawing all cost time. Suppose that is 3 ms. On a 120 Hz display that is more than a third of the 8.3 ms you have, spent on something that has not changed except for its position.

If the position is read in `graphicsLayer { }`, Compose changes one number on a drawing that already exists. The cost on the main thread is close to zero.

What you need to know for each modifier is when its lambda runs. Rule of thumb: **parentheses are read now, braces are read later.** `Modifier.offset(x, y)` takes finished values, so somebody read the state during composition. `Modifier.offset { … }` takes a recipe, which runs during layout.

### 3 · Example

A parallax header, before and after, with the measured consequence:

```kotlin
// ❌ BEFORE — every read happens in composition.
@Composable
fun ParallaxHeader(scrollState: ScrollState, maxScroll: Float) {
    val offset = scrollState.value                       // composition read: invalidates this scope
    Box(
        Modifier
            .offset(y = (-offset * 0.5f).dp)             // value overload → composition read
            .alpha(1f - offset / maxScroll)              // value overload → composition read
    ) {
        HeaderContent()                                  // called again each time; skipped if it can be
    }
}

// ✅ AFTER — reads are deferred into the phases that actually need them.
@Composable
fun ParallaxHeader(scrollState: ScrollState, maxScroll: Float) {
    Box(
        Modifier
            .offset {                                    // lambda overload → LAYOUT (placement)
                IntOffset(x = 0, y = (-scrollState.value * 0.5f).roundToInt())
            }
            .graphicsLayer {                             // lambda → DRAW (RenderNode property)
                alpha = 1f - scrollState.value / maxScroll
            }
    ) {
        HeaderContent()                                  // never recomposed while scrolling
    }
}
```

Per-phase consequence of one scroll event:

| Version | Composition | Measure | Placement | Draw record | RenderNode re-render |
|---|---|---|---|---|---|
| Before (value overloads) | ✅ header; children may skip | if sizes change | ✅ | if content changes | ✅ |
| After — `offset { }` only | ❌ | ❌ | ✅ | ❌ | ✅ |
| After — `graphicsLayer { }` only | ❌ | ❌ | ❌ | ❌ | ✅ |

> ⚠️ The optimisation is **negated** if anything inside `HeaderContent()` also reads
> `scrollState.value` in its own body. Deferral is a property of the *read site*, not of the modifier
> chain. One stray composition read re-arms the whole subtree.

Same principle, drag gesture:

```kotlin
// ✅ Only the placement lambda reads dragX.
@Composable
fun DraggableCard(content: @Composable () -> Unit) {
    var dragX by remember { mutableFloatStateOf(0f) }    // FloatState: no autoboxing
    Box(
        Modifier
            .offset { IntOffset(dragX.roundToInt(), 0) }
            .pointerInput(Unit) {
                detectHorizontalDragGestures { _, delta -> dragX += delta }
            },
        content = { content() },
    )
}
```

### 4 · Why it was designed this way

The View system made the same distinction with different method names: `setTranslationY()` changed a property of a finished drawing, while `setLayoutParams()` caused a new layout. In Compose the names are alike and the braces make the difference.

Compose could have made every modifier lazy. It did not, because lambda-based modifiers are strictly
harder to reason about: the value is read at an unspecified later time, so anything captured must
still be valid then. The design instead offers **paired overloads** — `Modifier.offset(x, y)` (value,
read in composition) and `Modifier.offset { IntOffset }` (lambda, read in layout) — and makes the
phase an explicit, opt-in decision at the call site.

Behind this, Compose keeps a separate list of readers for each phase. A state read while a placement
lambda is running is recorded in the placement list, and a change then reruns placement only.

<details>
<summary><b>Under the hood:</b> the names you will see in a stack trace</summary>

The lists are kept by a `SnapshotStateObserver`, wrapped in `OwnerSnapshotObserver`. Each kind of read has its own callback saying what to redo: `onCommitAffectingMeasure` (measure this node), `onCommitAffectingLayout` (place its children), `onCommitAffectingLayoutModifier` (redo a layout modifier such as `offset { }`), `onCommitAffectingLayer` (record the drawing again) and `onCommitAffectingLayerParams` (update the `graphicsLayer` properties only). Reads in a composable's body are tracked separately, by the `Recomposer` and its restart scopes.

</details>

### 5 · 🏗️ How it works internally

| Phase | Runs | Invalidation entry point | Reads registered when you write… |
|---|---|---|---|
| **Composition** | Composable function bodies; emits/updates the `LayoutNode` tree | `RecomposeScope.invalidate()` | any state read directly in a `@Composable` body |
| **Layout — measure** | `MeasurePolicy.measure()`, modifier `LayoutModifierNode`s | `invalidateMeasurement()` | reads inside a `Modifier.layout { }` measure block |
| **Layout — placement** | The `placementBlock` returned by `layout(w, h) { }` | `invalidatePlacement()` | reads inside `Modifier.offset { }` and placement blocks |
| **Draw** | `DrawModifierNode.draw()`, `graphicsLayer` property block | `invalidateDraw()` / layer property set | reads inside `Modifier.drawBehind { }`, `drawWithContent { }`, `graphicsLayer { }` |

The critical asymmetry: **placement is cheap and draw is cheaper**. Re-running a placement block
walks the already-measured children and assigns new positions — no re-measure, no re-composition.
`graphicsLayer { }` is cheaper still: its block sets properties on the node's `RenderNode`
(`translationX`, `alpha`, `scaleX`, `rotationZ`, `clip`, `renderEffect`). Changing a `RenderNode`
property does **not** re-record the display list; the RenderThread re-renders the existing display
list with a new transform. That is why alpha/translation animation via `graphicsLayer` can run at
full frame rate while the UI thread is idle.

Phases still run in order within a frame — you cannot read layout results during composition, which
is why `onGloballyPositioned`/`onSizeChanged` deliver results *after* the fact and writing state from
them can cause an extra frame.

**The same change, read in five places.** `scrollY` goes from 100 to 104 pixels. A tick means that the step runs again:

| Read in | Composition | Measure | Place | Record drawing | Update layer |
|---|---|---|---|---|---|
| the composable's body, `offset(y = …)` | ✓ | maybe | ✓ | maybe | ✓ |
| `Modifier.layout { }`, before `measure` | | ✓ | ✓ | maybe | ✓ |
| `Modifier.offset { }` | | | ✓ | | ✓ |
| `Modifier.drawBehind { }` | | | | ✓ | ✓ |
| `Modifier.graphicsLayer { }` | | | | | ✓ |

"Maybe" means that it depends on whether the new value changes a size or the drawn content. "Record drawing" is making the list of drawing commands; "update layer" is changing a property, such as the position, of a list that already exists. [The rendering path](#the-rendering-path) explains that difference.

### 6 · ⚠️ Caveats & gotchas

- **`Modifier.offset { }` does not affect measurement.** The child keeps its measured size and can be
  drawn outside its parent's bounds unless something clips. Use `Modifier.layout { }` when the parent
  must actually resize.
- **Touches follow a `graphicsLayer`.** If you move a button with `translationX`, it is tapped where it
  appears. A drawing moved inside `drawBehind { }` has no such effect; it is only paint.
- **`mutableStateOf(0f)` autoboxes.** Use `mutableFloatStateOf` / `mutableIntStateOf` for values
  written every frame; that is one avoided allocation per frame per value.
- **Deferring a read does not make the work cheap** — it makes the *invalidated scope* smaller. A
  placement lambda that runs an O(n) layout calculation is still O(n) per frame.
- **`onGloballyPositioned` → `mutableStateOf` → read in composition** creates a one-frame lag and,
  if unguarded, a layout ↔ composition loop.
- **The `padding` value overload is a composition read**, and it is the most common accidental one:
  `Modifier.padding(top = animatedDp)` re-composes; `Modifier.offset { }` does not.

### 7 · 🧠 Misconceptions

- 🧠 *"Deferred reads skip the layout phase."* `offset { }` skips *composition and measure*;
  placement still runs. Only draw-phase reads (`graphicsLayer`) skip layout entirely.
- 🧠 *"`graphicsLayer` is a performance feature."* It is a *phase* feature. It creates or configures
  a render layer, which costs memory and can cost an offscreen buffer — see
  [the rendering path](#the-rendering-path).
- 🧠 *"Compose recomposes the whole screen on any state change."* It invalidates the nearest enclosing
  `RecomposeScope` that read the state. The reason screens *look* like they fully recompose is that
  the read was placed at the top of the screen composable.
- 🧠 *"Phases are threads."* All three run on the UI thread within one frame; only the final
  rendering of recorded display lists moves to the RenderThread.

### 8 · ✅❌ Pros & cons

| Technique | ✅ Gain | ❌ Cost |
|---|---|---|
| `Modifier.offset { }` | Composition + measure skipped; a parallax header goes from one recomposition per frame to none | Content can overflow parent bounds; no effect on measured size; lambda captures must stay valid |
| `Modifier.graphicsLayer { }` | Layout + draw-record skipped; RenderNode property update only | Allocates/uses a render layer; `CompositingStrategy.Offscreen` costs an offscreen buffer (width × height × 4 bytes) |
| Lambda parameters (`() -> Float`) across composable boundaries | The read moves to the leaf | The signature no longer says when the value changes |
| `mutableFloatStateOf` | No boxing on per-frame writes | Only for primitives; no nullable form |
| Reading in `snapshotFlow` instead of composition | Moves observation off the frame path entirely | Adds a coroutine; one-frame latency |

### 9 · 🎯 When to use / avoid

| Goal | Use | Avoid |
|---|---|---|
| Move something visually, size unchanged | `Modifier.offset { }` | `Modifier.padding(animatedDp)` |
| Fade / scale / rotate / blur | `Modifier.graphicsLayer { }` | `Modifier.alpha(value)` in a hot path |
| Parent must resize with the child | `Modifier.layout { }` or `animateContentSize()` | `offset { }` — it does not change measured size |
| Value derived from scroll that changes rarely | `derivedStateOf` in composition | Deferred read of a value the *composition* legitimately needs |
| Reacting to layout results | `onSizeChanged` + `snapshotFlow` | Writing state from `onGloballyPositioned` and reading it in the same composable |

### 10 · 🔍 How to observe it

- **Layout Inspector recomposition counts** on the header node: they should be flat while scrolling.
- **Perfetto with Compose tracing** (`androidx.compose.runtime:runtime-tracing`) shows named slices
  per phase; a correct deferral shows placement slices with no composition slices.
- **Developer Options → "Profile HWUI rendering"** (on-screen bars) separates UI-thread from
  RenderThread cost — a graphicsLayer-only animation shows almost no UI-thread bar.
- Quick sanity check: put `SideEffect { Log.d("Header", "recomposed") }` in the header. If it logs
  while you scroll, the deferral is broken.

### 11 · 📚 References

- [Jetpack Compose phases](https://developer.android.com/develop/ui/compose/phases) and [defer reads as long as possible](https://developer.android.com/develop/ui/compose/performance/bestpractices)
- Cross-chapter: [04 · Compose Internals & State](04-compose-internals-and-state.md) for
  `SnapshotStateObserver`; [Animation](#animation) above for `Animatable` + `graphicsLayer` pairing.

---

## Diagnosing recomposition

### 1 · In one line
Find *which* composable runs too often, then find *why*, then measure whether it mattered. Each step has its own tool.

### 2 · The problem it solves
A chat screen feels slow while typing. A colleague suggests adding `remember` in twelve places. Perhaps one of them helps, and nobody will know which. Compose decides what to skip from facts you cannot see in the source, so guessing works badly. Three tools make those facts visible:

| Question | Tool | Answer looks like |
|---|---|---|
| Which composable runs again? | Layout Inspector in Android Studio | "`MessageRow`: 48 recompositions, 0 skips" |
| Why is it not skipped? | Compose compiler report | "`unstable thread: ChatThread`" |
| Did my fix help the user? | Macrobenchmark, on a release build and a real phone | "The slowest 5% of frames: 14 ms before, 7 ms after" |

(The numbers are examples.)

### 3 · Example

**Symptom:** typing in the reply field of a chat screen is slow. Layout Inspector shows `MessageRow` recomposing on every keystroke, with **zero** skips.

**Step 1 — turn on the reports.** The property name matters; there is no `-Pcompose.metrics.*`
Gradle property. Use the Compose Compiler Gradle plugin DSL:

```kotlin
// app/build.gradle.kts
plugins {
    alias(libs.plugins.android.application)
    // AGP 9 compiles Kotlin itself. Before AGP 9, also apply org.jetbrains.kotlin.android here.
    alias(libs.plugins.compose.compiler)   // org.jetbrains.kotlin.plugin.compose
}

android { /* ... */ }

composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
    // Optional: declare third-party types stable without annotating them.
    stabilityConfigurationFiles.add(
        rootProject.layout.projectDirectory.file("compose_stability.conf")
    )
}
```

**Step 2 — read the report for the suspect.** In `app_debug-composables.txt`:

```text
restartable skippable fun MessageRow(
  stable message: Message
  unstable thread: ChatThread
)
```

(A real report also prints a `scheme(…)` note before `fun`; ignore it.) It says `skippable`, so why was it never skipped? Look at the word before `thread`. An unstable parameter is compared by identity: the row is skipped only if it gets the *very same object* as last time. The classes report says why the type is unstable:

```text
unstable class ChatThread {
  stable val id: String
  stable val draft: String
  unstable val participants: List<User>
  <runtime stability> = Unstable
}
```

**Step 3 — find who makes a new object.** The class contains the text being typed, and the ViewModel does this for each letter:

```kotlin
fun onDraftChanged(text: String) = _thread.update { it.copy(draft = text) }
```

Every letter creates a new `ChatThread`, so every row receives a new object and runs again. The rows do not even use `draft`.

**Step 4 — fix the cause.** Two values that change at different speeds should not live in one object that everybody receives:

```kotlin
data class ChatThread(val id: String, val participants: List<User>)   // changes rarely

class ChatViewModel : ViewModel() {
    val draft = TextFieldState()                                      // changes per letter
}
```

The `ChatThread` object now stays the same while the user types, and the rows are skipped although the class is still "unstable". An even better row would take only what it shows, such as `isGroup: Boolean`.

You could instead make the class stable, with `ImmutableList` or an annotation. In the *original* design that would not have helped, because `draft` really was different each time. It is the right tool when a data source rebuilds small objects with equal contents. For large lists the comparison itself can be expensive; [chapter 04](04-compose-internals-and-state.md#stability--skipping) explains the trade.

**Step 5 — measure again.** Layout Inspector should now show skips rising and recompositions standing still while you type. Then compare a release build before and after with Macrobenchmark. If users could not feel the difference, the change may still be good design, but it was not the slowness they reported.

### 4 · Why it was designed this way

Compose deliberately made skipping an *inference* rather than a declaration, because requiring
`@Stable` on every type would have made adoption impossible and would have pushed a Compose
annotation into pure-Kotlin domain modules. The cost of that choice is opacity — so the compiler
was given an escape hatch that dumps its own inference to disk. It is a **compiler-report**
design: the optimiser explains itself instead of the developer re-deriving it.

The second design decision is that reports are **per module**. Stability inference for a class
defined in another module is resolved from that module's compiled metadata, so a `:core:model`
class compiled without the Compose compiler is inferred conservatively.

### 5 · 🏗️ How it works internally

Three independent instruments, measuring three different things:

**Layout Inspector recomposition counts.** Android Studio attaches to a debuggable process and
enables the runtime's recomposition-count instrumentation. Each composable node accumulates two
counters: *recompositions* (the scope re-executed) and *skips* (the scope was invalidated or
re-entered but all parameters compared equal, so the body was skipped). The counters are attributed
to the composable's position in the tree, which is why a call site invoked from two places shows two
entries.

**Compose compiler reports.** Enabled through the Compose Compiler Gradle plugin's `composeCompiler`
block. At compile time, after stability inference and before code generation, the plugin serialises
its decisions into these files per module:

| File | Contents | Read it for |
|---|---|---|
| `<module>-composables.txt` | Every `@Composable`, tagged `restartable` / `skippable`, with each parameter tagged `stable` / `unstable` | "Why does this never skip?" |
| `<module>-classes.txt` | Every class, tagged `stable` / `unstable`, with per-field inference and a `<runtime stability>` verdict | "Which field poisoned my model?" |
| `<module>-composables.csv` | Machine-readable form of the composables report | CI regression gates |
| `<module>-module.json` (in `metricsDestination`) | Totals, such as how many composables are skippable | Trends over time |

The `<runtime stability>` line matters: a generic class can be `Stable` *if* its type argument is,
so the compiler emits a runtime-parameterised verdict rather than a static one.

**Strong skipping** (default since Kotlin 2.0.20) changes how you read those reports. With strong
skipping on, a composable with unstable parameters is *still* generated as skippable — the runtime
compares unstable parameters by **instance equality** (`===`) instead of `equals`. So `unstable` in
the report no longer means "never skips"; it means "skips only if the caller passes the identical
instance". Lambdas are also remembered automatically, which removes the old class of "the lambda
allocates a new instance every recomposition" bug. This is exactly why the report must be read
together with the Layout Inspector: the report tells you the *contract*, the inspector tells you the
*observed* behaviour.

**Release measurement.** Debug builds run Compose with tooling hooks, no R8, and a cold JIT.
Macrobenchmark with `FrameTimingMetric` runs your flow on a real device against a
release/`profileable` build and reports frame duration percentiles. Only this number is evidence.

### 6 · ⚠️ Caveats & gotchas

- **Reports are generated per variant and per module.** `app_debug-composables.txt` and
  `app_release-composables.txt` can differ; a multi-module app produces one set per Compose module,
  and a class from a non-Compose module is inferred from its bytecode only.
- **The Layout Inspector's own instrumentation costs frames.** Never read frame timing while it is
  attached; use it for counts only.
- **Zero recompositions does not mean zero cost.** Layout, draw, text measurement, image decode and
  GC are invisible to both instruments.
- **Counts are per position, not per composable.** A shared row composable used in two lists shows
  two independent counters, and "the recomposing one" may be the cheap one.
- **`stabilityConfigurationFiles` changes are not always picked up by incremental builds** — if a
  report contradicts the config, do a clean build before filing a bug.

### 7 · 🧠 Misconceptions

- 🧠 *"`unstable` in the report means the composable never skips."* Under strong skipping (default
  since Kotlin 2.0.20) it skips whenever the caller passes the **same instance**. The report shows
  the compile-time contract, not the runtime outcome.
- 🧠 *"High recomposition counts are the bug."* A composable that recomposes 120×/s and does
  nothing but read an `Int` and update a `Text` is fine. The bug is *expensive* recomposition or
  recomposition of a *large subtree*.
- 🧠 *"`@Immutable` makes something fast."* It makes it *skippable*. If your `equals` walks a
  10,000-element list, you replaced recomposition with a comparison that costs more.
- 🧠 *"Profiling in debug is fine, the ratios hold."* They do not. R8 changes inlining and class
  layout; unprofiled cold code runs interpreted. Debug regularly shows costs that vanish in release
  and hides costs that only appear there.

### 8 · ✅❌ Pros & cons

| Instrument | ✅ What it proves | ❌ Real cost |
|---|---|---|
| Layout Inspector counts | Exact node, exact recompose/skip ratio, live | Requires debuggable build; instrumentation perturbs timing; no cost attribution |
| Compiler reports | Root cause at the *type* level; diffable in CI | Adds a serialisation step to every Compose module's compile; several files per module per variant to store; needs a clean build after config edits |
| Strong skipping | Removes a whole bug class (lambda identity) at zero source cost | Makes `unstable` less alarming, so teams stop fixing real stability problems |
| Macrobenchmark `FrameTimingMetric` | Release-shaped truth, percentile distributions | Needs a physical device, a `benchmark` build type, and minutes per run — not an inner-loop tool |

### 9 · 🎯 When to use / avoid

| Use | Instead use / avoid |
|---|---|
| Layout Inspector — to localise *which* node churns | Use Perfetto/Macrobenchmark when the symptom is dropped frames rather than churn |
| Compiler reports — when a node churns and you need the type-level reason | Skip them entirely if recomposition counts are already low; the bug is in layout/draw |
| `stabilityConfigurationFiles` — small third-party types you cannot annotate | For types you own, keep passing the same object, or fix the type itself |
| Macrobenchmark — to accept or reject a fix | Never use debug-build stopwatch numbers as evidence |
| CI gate on `composables.csv` diff | Avoid gating on absolute skippability %; it drives cosmetic annotation churn |

### 10 · 🔍 How to observe it

```bash
# 1. Generate reports (they are written on every Compose module compile once configured)
./gradlew :app:assembleRelease
ls app/build/compose_compiler/

# 2. Composables that can restart but never skip (usually few or none with strong skipping)
grep "^restartable" app/build/compose_compiler/app_release-composables.txt | grep -v skippable

# 3. Parameters compared by identity
grep "unstable " app/build/compose_compiler/app_release-composables.txt | sort | uniq -c | sort -rn
```

Then: **Android Studio → Running Devices / Layout Inspector →** enable *Show Recomposition Counts*.
For frame evidence, run a Macrobenchmark with `FrameTimingMetric` (see
[14 · Performance & Memory](14-performance-and-memory.md)).

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/performance/stability/diagnose>
- <https://developer.android.com/develop/ui/compose/setup-compose-dependencies-and-compiler>
- [Interpreting Compose compiler metrics](https://github.com/JetBrains/kotlin/blob/master/plugins/compose/design/compiler-metrics.md), the description of the report format
- Cross-chapter: [04 · Compose Internals & State](04-compose-internals-and-state.md) for
  `RecomposeScope` invalidation; [14 · Performance & Memory](14-performance-and-memory.md) for
  Macrobenchmark setup.

---

## Common performance bugs

### 1 · In one line
Ten mistakes that turn up again and again, each with the symptom you will notice, the cause and the fix.

### 2 · The problem it solves
Compose makes the wrong thing look innocent. Nobody writes "run this whole screen again for each scrolled pixel" on purpose, but reading `scrollState.value` one function too high does exactly that, and nothing in the code warns you. Use this section as a checklist after the inspector has told you *where* the problem is.

### 3 · Why it was designed this way

None of these are bugs in Compose. They are the price of two deliberate trade-offs:

1. **Automatic dependency tracking.** Compose records state reads implicitly, so you never wire an
   observer manually — and equally, you never *see* how wide the dependency is. The invalidation
   granularity is exactly the enclosing `RecomposeScope`, and the tree position of that scope is a
   design decision you make by choosing where to read.
2. **A single source language for three phases.** Composition, layout and draw are all written in
   Kotlin inside the same function, so nothing syntactically stops you doing draw-shaped work in
   composition. The phase model is a convention enforced by *which lambda you write in*, not by
   the type system.

### 4 · 🏗️ How it works internally

| # | Symptom you observe | Mechanism | Fix |
|---|---|---|---|
| 1 | Rows recompose although their data did not change | An unstable parameter that is a **new object** on every run | Keep the same object (`remember`, or build it in the ViewModel); see [Diagnosing recomposition](#diagnosing-recomposition) |
| 2 | A row with an `onClick` recomposes for no visible reason | The lambda captures an object that is new on every run, so the lambda is new too | Capture an id instead of the object |
| 3 | Typing in a field re-renders a list 300 rows long | State read **too high**: the `TextFieldState`/`String` is read in the screen-level composable that also emits the list | Pass a *lambda* (`() -> String`) or move the read into the leaf that renders it |
| 4 | A "scroll to top" button makes the screen recompose during a scroll | `state.firstVisibleItemIndex > 0` read in the body reruns it at every new first item (`firstVisibleItemScrollOffset` would be every pixel) | `remember { computedStateOf { … } }` (1.13+) or `derivedStateOf` |
| 5 | `derivedStateOf` present, no improvement, extra allocation | **`derivedStateOf` misuse**: wrapping a computation whose result changes as often as its input (`derivedStateOf { user.name }`), or forgetting `remember` so a new derived state is created every composition | Delete it. `derivedStateOf` pays only when output changes *strictly less often* than input |
| 6 | Recomposition never settles; the frame loop pins a core | **Backwards write**: the body writes state that was already read, so it is out of date again at once | Move the write into an event handler, `LaunchedEffect`, or `SideEffect` |
| 7 | An expensive `remember` recomputes every frame | Unnecessary/unstable `remember` **key**: `remember(modifier)`, `remember(lambda)`, or a key that is a freshly-allocated object | Key on identity (`item.id`), or on nothing when the value is position-scoped |
| 8 | Scrolling a "short" list is fine in dev, dies with real data | Non-lazy `Column(Modifier.verticalScroll())` composes and measures **all** children | `LazyColumn`; see [Lazy layouts](#lazy-layouts) |
| 9 | Frame time spikes on first display of each item | Expensive work in composition: sorting, `SimpleDateFormat`, regex, `Bitmap` decode, JSON parse inside the composable body | Move to the ViewModel/repository; or `remember(key)` the result |
| 10 | Steady scroll, sawtooth GC, jank every ~2 s | **Allocations in draw**: `Path()`, `Brush.linearGradient()`, `Paint()`, `TextLayoutResult` created inside `Modifier.drawBehind { }` — that lambda runs per frame | `Modifier.drawWithCache { onDrawBehind { } }`; `rememberTextMeasurer()` |

Bug 6 is easy to write and hard to see. In `Text("$count"); count++` inside a body, the text reads
`count` and the next line changes it. The scope is out of date again, so it runs on the next frame, and
changes it again. Nothing crashes. The phone gets warm, and Layout Inspector shows a counter that climbs
while nobody touches the screen.

### 5 · Example

Bug #4 and #5 side by side — the same API, opposite errors:

```kotlin
@Composable
fun ProductList(products: ImmutableList<Product>, state: LazyListState) {
    // ❌ #4 UNDER-USE: ProductList recomposes each time another product reaches the top.
    val showScrollToTop = state.firstVisibleItemIndex > 0

    // ✅ FIX for #4: readers run again only when the Boolean changes.
    //    (In Compose 1.13+, computedStateOf is the lighter choice for a test like this.)
    val showScrollToTopFixed by remember {
        derivedStateOf { state.firstVisibleItemIndex > 0 }
    }

    // ❌ #5 MISUSE: the output changes exactly as often as the input. This adds a
    //    DerivedSnapshotState object, a dependency record, and an extra read indirection
    //    for zero benefit. Just write `products.size`.
    val count by remember(products) { derivedStateOf { products.size } }

    // ❌ #5 MISUSE (worse): no remember → a new DerivedSnapshotState every composition,
    //    so the cached previous result is never reused. Strictly slower than no wrapper.
    val total = derivedStateOf { products.sumOf { it.priceCents } }.value

    Box {
        LazyColumn(state = state) {
            items(products, key = { it.id }) { ProductRow(it) }
        }
        AnimatedVisibility(visible = showScrollToTopFixed) { ScrollToTopButton(state) }
    }
}
```

And bug #6, broken → fixed:

```kotlin
// ❌ Backwards write: `selected` is read by this scope (via the if) and written by it.
@Composable
fun FilterChips(filters: List<Filter>, selected: MutableState<Filter?>) {
    if (selected.value == null) {
        selected.value = filters.first()   // write during composition to a value read above
    }
    // ...
}

// ✅ Fixed: derive the effective value instead of mutating, and let the caller own defaults.
@Composable
fun FilterChips(filters: ImmutableList<Filter>, selected: Filter?, onSelect: (Filter) -> Unit) {
    val effective = selected ?: filters.firstOrNull()
    // If a real default must be *committed*, do it once, off the composition path:
    LaunchedEffect(filters) {
        if (selected == null) filters.firstOrNull()?.let(onSelect)
    }
    // ...
}
```

### 6 · ⚠️ Caveats & gotchas

- **Strong skipping fixed most of bug #2 and none of bug #3.** A lambda whose captures are unchanged is
  now reused, so only a lambda that captures a *new* object still counts as changed. It does nothing about
  reading state at the wrong tree depth.
- **`derivedStateOf` results are cached but recomputed lazily on read** — the computation runs on the
  reading thread, inside whatever phase read it. A heavy derivation is still heavy.
- **`remember` is not a cache with eviction.** A `remember` inside a `LazyColumn` item lives as long
  as the item is composed, and dies when it scrolls out of the reuse window. Do not use it for
  values you need to survive that.
- **Bug #10 hides behind "the GPU is slow".** Allocation-driven jank shows as periodic spikes at a
  fixed cadence, not as a uniformly slow frame. Check the memory profiler's allocation graph shape.
- **Fixing #8 by adding `LazyColumn` inside another scrolling container** produces an infinite-height
  constraint crash or silently composes everything. Only one scroller per axis.

### 7 · 🧠 Misconceptions

- 🧠 *"`derivedStateOf` is a performance win."* It is a *frequency reducer*. Applied where input and
  output frequencies match, it is strictly a loss — an extra object, an extra dependency edge, and a
  read indirection.
- 🧠 *"Wrapping everything in `remember` makes it faster."* `remember` costs a slot-table entry and a
  key comparison, and pins the value in memory for the scope's lifetime. `remember { 2 + 2 }` is
  slower than `2 + 2`.
- 🧠 *"Passing a lambda always causes recomposition."* Since strong skipping, the compiler remembers
  every lambda in a composable and reuses it while its captured values are the same. Passing `onClick = { viewModel.select(id) }` is
  no longer an automatic defect.
- 🧠 *"An infinite recomposition loop throws or logs."* It does not. It looks like a hot core and a
  warm phone. Only the Layout Inspector's ever-climbing counter reveals it.

### 8 · ✅❌ Pros & cons

| Fix | ✅ Gain | ❌ Cost |
|---|---|---|
| Same object instead of a rebuilt one | Works for unstable types as well, and comparing costs nothing | You must know where the object is created |
| Stable types (`ImmutableList`) | Equal but rebuilt data is skipped | Every element is compared on each pass; slow for large lists |
| Lambda-passing (`() -> String`) instead of value-passing | Moves the read to the leaf; the parent stops recomposing | A little harder to read |
| `derivedStateOf` | Collapses N high-frequency ticks into M semantic changes | One `DerivedSnapshotState` object + dependency set per instance; useless or harmful when N ≈ M |
| Hoisting work into the ViewModel | Composition stays cheap; work becomes cancellable and testable | Requires a stable UI-model type; risks re-deriving on every emission if not cached there too |
| `drawWithCache` | Removes per-frame allocation; kills sawtooth GC | Cache is invalidated on size change; holding `Path`/`Brush` increases retained memory per node |

### 9 · 🎯 When to use / avoid

| Situation | Do this | Not this |
|---|---|---|
| High-frequency source, low-frequency consumer (scroll → boolean) | `remember { derivedStateOf { } }` | Direct read in composition |
| Same frequency in and out | Plain expression | `derivedStateOf` |
| Value must survive config change / process death | ViewModel + `SavedStateHandle`, `rememberSaveable` | `remember` |
| Expensive pure transform of a parameter | `remember(param) { transform(param) }` | Recomputing in the body, or hoisting into a ViewModel that then re-derives per emission |
| Per-frame drawing objects | `drawWithCache` / `rememberTextMeasurer` | `drawBehind { Path() … }` |
| Default selection for a nullable state | Derive locally, or commit in `LaunchedEffect` | Write during composition |

### 10 · 🔍 How to observe it

| Bug class | Instrument | Signature in the tool |
|---|---|---|
| #1–#3, #7 | Layout Inspector recomposition counts | Counter climbs on an ancestor while leaves are stable |
| #4, #5 | Compiler report + counts | Node recomposes at scroll frequency |
| #6 | Layout Inspector | Counter climbs with **no user input** |
| #9 | Android Studio CPU profiler, "Java/Kotlin Method Trace" during scroll | App frames dominated by non-Compose stack frames |
| #10 | Memory profiler allocation graph, or Perfetto with `Modifier` trace markers enabled | Sawtooth allocation, periodic GC bars aligned with dropped frames |

### 11 · 📚 References

- <https://developer.android.com/develop/ui/compose/performance/stability/diagnose>
- [Compose performance best practices](https://developer.android.com/develop/ui/compose/performance/bestpractices)
- Cross-chapter: [04 · Compose Internals & State](04-compose-internals-and-state.md) — snapshot
  read/write tracking and the backwards-write rule.

---

## The rendering path

### 1 · In one line
After your three phases, another thread and the graphics chip still have work to do, and a frame can be late there even when nothing recomposed.

### 2 · The problem it solves
Scrolling stutters, and Layout Inspector shows no recomposition at all. Where did the time go? A frame is not finished when your draw code returns:

```mermaid
flowchart LR
    subgraph UI["Main thread"]
      A["Composition"] --> B["Layout"] --> C["Draw: record commands"]
    end
    subgraph RT["RenderThread"]
      D["Turn commands into GPU work"]
    end
    subgraph GPU["GPU"]
      E["Fill the pixels"]
    end
    C --> D --> E --> F["Display"]
```

Your drawing code does not paint. It writes a list of commands: "rectangle here, this text there". The list is called a **display list** and lives in a **render node**. The RenderThread hands it to the GPU, which fills the pixels.

This split makes some changes nearly free. A render node also has properties such as position, transparency and scale. Moving a finished drawing means changing one property; the list is not written again. That is what `graphicsLayer { translationY = … }` does.

It also creates three new ways to be late: writing the list is slow (new objects on every frame), the list is expensive to fill (the same pixel painted many times), or something must be painted into a separate picture first.

### 3 · Example

```kotlin
// ❌ BEFORE: a new Brush and Path on every draw, and the text is laid out again each time.
@Composable
fun PriceBadge(label: String, progress: () -> Float) {
    val measurer = rememberTextMeasurer()
    Box(
        Modifier
            .size(120.dp, 40.dp)
            .drawBehind {
                val brush = Brush.horizontalGradient(listOf(Color.Cyan, Color.Blue))
                val path = Path().apply {
                    moveTo(0f, size.height); lineTo(size.width * progress(), 0f); lineTo(0f, 0f); close()
                }
                drawPath(path, brush)
                drawText(measurer.measure(label), topLeft = Offset(8f, 8f))
            }
    )
}

// ✅ AFTER: the outer block runs when the size changes; only onDrawBehind runs per frame.
@Composable
fun PriceBadge(label: String, progress: () -> Float) {
    val measurer = rememberTextMeasurer()
    val layout = remember(label, measurer) { measurer.measure(label) }
    Box(
        Modifier
            .size(120.dp, 40.dp)
            .drawWithCache {
                val brush = Brush.horizontalGradient(listOf(Color.Cyan, Color.Blue))
                val path = Path().apply {
                    moveTo(0f, size.height); lineTo(size.width, 0f); lineTo(0f, 0f); close()
                }
                onDrawBehind {
                    // Stretch the finished path instead of building a new one.
                    // (The gradient is squeezed with it, a small visual difference from the version above.)
                    scale(scaleX = progress(), scaleY = 1f, pivot = Offset.Zero) {
                        drawPath(path, brush)
                    }
                    drawText(layout, topLeft = Offset(8f, 8f))
                }
            }
    )
}
```

`progress` is a function in both versions, and that matters. If it were a plain `Float`, each new value would recompose the badge and create a new `drawWithCache` block, and the cache would be thrown away on every frame.

Layer decision, made explicitly:

```kotlin
// 🟢 Worth a layer: the whole subtree fades as one unit, so an offscreen buffer
//    prevents the "each child fades independently and shows through the others" artefact.
Modifier.graphicsLayer {
    alpha = fadeProgress
    compositingStrategy = CompositingStrategy.Offscreen
}

// 🔺 Rarely correct: a layer on every row of a long list. Each one is a RenderNode
//    plus potentially a buffer; the scroll translation was already free without it.
```

### 4 · Why it was designed this way

What limits the GPU is mostly moving pixels through memory. A 1080 × 2400 screen has 2,592,000 pixels.
At 4 bytes each and 120 frames a second, painting it *once* per frame is about 1.24 GB per second. Paint
each pixel twice, a background over a background, and it doubles. Painting a pixel more than once is
called **overdraw**. So the design goal is to minimise
*fragments written*, not draw calls. That is why:

- `graphicsLayer` defaults to `CompositingStrategy.Auto` — allocate an offscreen buffer only when
  the effect requires it (`alpha < 1f` with overlapping content, `renderEffect`, `compositingStrategy
  = Offscreen`).
- `clipToBounds` is *not* on by default. Content may draw outside its box, which shadows and badges rely
  on; you ask for clipping when you want it.
- Text layout is cached aggressively, because shaping is CPU-bound and dwarfs rasterisation.

### 5 · 🏗️ How it works internally

**Compose → RenderNode.** Each `LayoutNode` that owns a layer (because a `graphicsLayer` modifier is
present, or because the runtime inserted one) has an associated `RenderNode`
(`GraphicsLayerOwnerLayer` on modern API levels; `RenderNodeLayer`/`ViewLayer` historically).
`DrawModifierNode.draw()` writes into a `Canvas` that records into that node's display list.

**Two kinds of invalidation:**

| Change | What re-runs | Cost |
|---|---|---|
| `RenderNode` **property** (`translationX`, `alpha`, `scaleX`, `rotationZ`, `clipToBounds`) | Nothing on the UI thread; RenderThread re-renders existing display lists | ~free |
| `RenderNode` **content** (`invalidateDraw()`) | Draw modifier re-executes, display list re-recorded, then re-rendered | UI thread work + upload |

**RenderThread → GPU.** The RenderThread syncs the dirty display lists from the UI thread (a short
blocking handoff), translates them to Skia/`SkiaRecordingCanvas` operations, and submits to the GPU.
A frame misses its deadline if *either* thread overruns, which is why UI-thread-only profiling lies.

Key rendering mechanics that dominate frame time after composition and layout finish:

- **Overdraw.** Every opaque pixel written more than once is wasted bandwidth. In Compose the usual
  sources are: a `Surface` with a background inside another `Surface` with a background; a full-screen
  `Box(Modifier.background(...))` behind an opaque `Scaffold`; and scrim/gradient overlays drawn over
  already-opaque content.
- **`clipToBounds` and layers.** `Modifier.clipToBounds()` sets the clip on the layer, cheap and
  rectangular. A rounded-corner or circle clip costs a little more per pixel and is normally fine. A clip to an
  arbitrary path can need a mask or an extra pass. If the content does not reach the corners, draw a rounded
  *background* and do not clip at all.
- **`drawWithCache`.** `Modifier.drawBehind { }` executes its lambda **every draw**. `drawWithCache { }`
  executes its *outer* block only when size or read state changes, and its `onDrawBehind`/
  `onDrawWithContent` block per draw — so `Path`, `Brush`, and shader objects are built once.
- **Text measurement.** Text is the most expensive common Compose operation: font resolution → shaping
  (HarfBuzz) → line breaking → `TextLayoutResult`. `Text()` caches its layout across recompositions
  when style/constraints/text are unchanged. If you measure text manually in a draw or layout lambda,
  `rememberTextMeasurer()` returns a `TextMeasurer` with an internal LRU cache — without it you re-shape
  every frame.

> 🎨 **Going beyond standard modifiers — Custom `Canvas`, AGSL Shaders & Hardware Surfaces:** When UI effects require custom geometry, `BlendMode` offscreen compositing, per-pixel GPU math (**AGSL `RuntimeShader` & `RenderEffect`**), or live hardware surfaces (**CameraX** viewfinders, **BLE**, **NFC**), jump to [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md).

> 💡 **Why release + R8 + Baseline Profiles is mandatory before judging any of this:** Compose is a
> library of many small methods on the hot path. In a debug build, none of it is AOT-compiled for your
> call graph; ART interprets, then JITs after enough invocations. R8 additionally inlines, removes dead
> composable branches, and changes DEX layout. A Baseline Profile pre-compiles the startup and
> scroll-critical methods so the first frames are not interpreted. The practical consequence: **debug
> Compose can be several times slower than release on first-run paths**, and the *ranking* of costs
> differs, not just the magnitude. A conclusion drawn in debug is not evidence.

### 6 · ⚠️ Caveats & gotchas

- **`alpha` on a container with overlapping children is not the same as alpha on each child.** The
  correct-looking result needs an offscreen buffer; that buffer is `w × h × 4` bytes of GPU memory
  and a bandwidth round trip.
- **`Modifier.shadow()` / high `elevation` in a scrolling list** re-renders shadow geometry per frame
  and is a frequent unexplained-jank source on low-end GPUs.
- **`clip` with a complex path on large content** can force an extra pass. Prefer drawing a
  rounded *background* over clipping when the content does not actually overflow.
- **`Brush.linearGradient` created at composition time is still fine**; the sin is creating it inside
  the per-frame draw lambda.
- **`TextMeasurer`'s cache is keyed by text + style + constraints + density + layout direction.**
  Changing any of them per frame (e.g. animating font size) defeats it entirely.
- **RenderThread cost is invisible to the Android Studio CPU profiler's default view.** Use Perfetto,
  the on-screen GPU rendering bars, or `FrameTimingMetric`.
- **`drawWithCache` invalidates on size change** — a node that resizes every frame gets no caching.

### 7 · 🧠 Misconceptions

- 🧠 *"Fewer recompositions ⇒ fewer dropped frames."* Recomposition is only the first stage. Frames are
  routinely lost to overdraw, image decode, text shaping, GC, and GPU queueing with zero
  recomposition.
- 🧠 *"`graphicsLayer` always helps."* It helps when it converts content invalidation into property
  updates. It hurts when it adds a buffer for content that was going to be re-recorded anyway.
- 🧠 *"Compose creates a RenderNode per composable."* It creates layers where semantics require one.
  A plain `Text` inside a `Column` does not own a layer.
- 🧠 *"Overdraw is a legacy View problem."* Nested `Surface`s and full-bleed backgrounds make it just
  as easy in Compose; the Developer Options overdraw debug view still works and still applies.
- 🧠 *"Baseline Profiles are a startup-only optimisation."* They cover any method you exercise in the
  generator flow, including scroll and animation paths.

### 8 · ✅❌ Pros & cons

| Decision | ✅ | ❌ |
|---|---|---|
| `graphicsLayer` for transform/alpha animation | Animation becomes a RenderThread property update; UI thread free | One `RenderNode` per layer; `Offscreen` strategy costs a `w×h×4` byte buffer + bandwidth |
| `drawWithCache` | Removes per-frame allocation; stops sawtooth GC | Retains cached `Path`/`Brush`/shader per node for the node's lifetime |
| `rememberTextMeasurer` + cached `TextLayoutResult` | Skips shaping (the dominant text cost) | Cache keyed on style+constraints; animated text properties bypass it |
| `clipToBounds()` | Cheap rectangular scissor; prevents overdraw of offscreen content | Prevents intentional overflow (shadows, tooltips, badge overhang) |
| Judging perf only in release+R8+Baseline Profile | The only numbers that describe user experience | Slow inner loop: build + install + benchmark run measured in minutes |

### 9 · 🎯 When to use / avoid

| Situation | Do | Don't |
|---|---|---|
| Fading a group as one unit | `graphicsLayer { alpha; compositingStrategy = Offscreen }` | Apply `.alpha()` to each child |
| Translating/scaling during scroll or drag | `graphicsLayer { }` / `offset { }` lambdas | Recompose with new dp values |
| Custom decoration behind content | `drawWithCache { onDrawBehind { } }` | `drawBehind { }` with allocations |
| Text drawn on a `Canvas` | `rememberTextMeasurer()` + cached `TextLayoutResult` | `measurer.measure()` inside the draw lambda |
| Rounded avatar in a long list | `Modifier.clip(CircleShape)` on the small image only | Clip the whole row |
| Deciding whether an optimisation worked | Macrobenchmark `FrameTimingMetric` on release | Debug-build stopwatch or "feels smoother" |

### 10 · 🔍 How to observe it

```bash
# On-screen: Developer options → Debug GPU overdraw (blue=1×, green=2×, pink=3×, red=4×+)
adb shell setprop debug.hwui.overdraw show
adb shell setprop debug.hwui.overdraw false

# Frame-by-frame breakdown including RenderThread and GPU completion
adb shell dumpsys gfxinfo <package> framestats
```

For attribution use Perfetto: the `Choreographer#doFrame` slice on the UI thread, the
`DrawFrame` slice on RenderThread, and the FrameTimeline track showing which side missed. In
Macrobenchmark, `FrameTimingMetric` reports `frameDurationCpuMs` percentiles against a release build.

### 11 · 📚 References

- [Graphics modifiers in Compose](https://developer.android.com/develop/ui/compose/graphics/draw/modifiers)
- Cross-chapter: [14 · Performance & Memory](14-performance-and-memory.md) for Perfetto and HWUI in
  depth; [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) for why R8 changes the
  numbers; [12 · Networking, Serialization & Images](12-networking-serialization-images.md) for
  image decode cost in lists; [30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)](30-graphics-shaders-camera-and-connectivity.md)
  for custom `Canvas` pipelines, AGSL `RuntimeShader`s, and hardware viewfinders.

---

## Baseline & Startup Profiles for Compose

### 1 · In one line
A Baseline Profile is a list of the functions your app needs early, shipped with the app so that the phone can translate them to machine code before the first launch.

### 2 · The problem it solves
Your app scrolls smoothly on your desk, yet reviews say "slow when I first open it". Both are true. An Android app is delivered as bytecode, not as machine code. **ART**, the Android Runtime, can *interpret* bytecode one instruction at a time, which is slow, or compile it to machine code, which takes time once and is then fast. Without a hint, ART begins by interpreting, notices which functions are used often, and compiles those while the app runs and later when the phone is idle.

So the first start and the first scroll are the slowest a user will ever see. Compose feels this more than Views do, because the View classes are part of Android and are already compiled on the device, while Compose is a library inside your app.

A **Baseline Profile** removes the guessing. You record which functions run while a test opens the app and scrolls the list, and the list travels with the app. Android's documentation puts the gain at about 30% faster code execution from the first launch for the parts that are covered.

### 3 · Example

```kotlin
// :baselineprofile module — generates the rules by driving the real journey.
@RunWith(AndroidJUnit4::class)
class FeedBaselineProfile {
    @get:Rule val rule = BaselineProfileRule()

    @Test
    fun generate() = rule.collect(packageName = "com.example.app") {
        pressHome()
        startActivityAndWait()                       // cold start path
        // Exercise the Compose paths you care about: composition, layout, draw, prefetch.
        // NOTE: UiAutomator's By.res() only finds Compose nodes if the app opts in with
        // Modifier.semantics { testTagsAsResourceId = true } at the root.
        device.findObject(By.res("feed_list")).also { list ->
            list.setGestureMargin(device.displayWidth / 5)
            repeat(3) { list.fling(Direction.DOWN) }
        }
        device.findObject(By.res("feed_row")).click()  // detail screen composition
        device.waitForIdle()
    }
}

// :macrobenchmark module — proves the effect on frames.
@RunWith(AndroidJUnit4::class)
class FeedScrollBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test fun scrollNoCompilation() = scroll(CompilationMode.None())

    @Test fun scrollWithBaselineProfile() = scroll(
        CompilationMode.Partial(baselineProfileMode = BaselineProfileMode.Require)
    )

    private fun scroll(mode: CompilationMode) = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(FrameTimingMetric()),
        compilationMode = mode,
        startupMode = StartupMode.WARM,
        iterations = 10,
    ) {
        startActivityAndWait()
        device.findObject(By.res("feed_list")).fling(Direction.DOWN)
        device.waitForIdle()
    }
}
```

Runtime side — the profile must be installable:

```kotlin
// app/build.gradle.kts
dependencies {
    // Installs the profile on API 24–27 and when the app does not come from Play.
    implementation("androidx.profileinstaller:profileinstaller:<version>")
}
```

### 4 · Why it was designed this way

The trade-off is install time and storage versus runtime speed. Full AOT (`speed`) compilation of a
large app is slow to install and bloats storage; pure JIT is fast to install and slow to run.
Profile-guided compilation is the middle: compile only what a *representative user journey*
actually executes. That is why the profile is generated by running a **Macrobenchmark test**, not by
static analysis — the tool needs the dynamic call set, including the reflective and interface-dispatch
paths a static analyser cannot see.

How the profile reaches the phone depends on the version. From Android 9 (API 28), Google Play delivers
it with the app, and the listed functions are compiled during installation. On Android 7 to 8.1 (API 24
to 27), the AndroidX `profileinstaller` library installs it on the first run. The library also helps when
the app does not come from Play.

### 5 · 🏗️ How it works internally

1. A `:baselineprofile` Gradle module runs a Macrobenchmark that drives the critical journey
   (cold start → scroll the feed → open a detail screen).
2. The instrumentation captures ART's profile for those interactions and emits a
   **human-readable rules file** (`baseline-prof.txt`) of class and method descriptors with flags
   (`H` hot, `S` startup, `P` post-startup).
3. The AGP `baselineprofile` plugin merges that file into the release artifact as
   `assets/dexopt/baseline.prof` (binary form) plus its metadata.
4. ART compiles the listed methods: during installation from Play on API 28+, or after the first run
   through `androidx.profileinstaller` on API 24–27 and for installs from elsewhere.
5. **Startup Profiles** are a related but distinct output: they additionally drive **DEX layout**, so
   startup-critical classes are placed together in the DEX files, reducing page faults and improving
   locality during the launch sequence. Baseline Profiles say *what to compile*; startup profiles
   also influence *where it lives*.

`FrameTimingMetric` on the measurement side reads the platform's frame timeline for the measured
package and reports `frameDurationCpuMs` (and overrun) percentiles — P50/P90/P95/P99 — across
iterations. `StartupTimingMetric` reports `timeToInitialDisplay`/`timeToFullDisplay`.

`CompilationMode` in the benchmark controls what you are measuring: `CompilationMode.None()` (worst
case, no AOT), `CompilationMode.Partial(baselineProfileMode = BaselineProfileMode.Require)` (what
users get), `CompilationMode.Full()` (upper bound). Comparing `None` vs `Partial` is how you quantify
the profile's value.

### 6 · ⚠️ Caveats & gotchas

- **A profile generated from an unrepresentative journey is dead weight.** If your generator only
  cold-starts and never scrolls, the scroll path stays interpreted.
- **Emulators are acceptable for generation on recent AGP but not for measurement.** Frame timing
  numbers from an emulator are meaningless.
- **`BaselineProfileMode.Require` fails the test if the profile was not applied** — that is the point;
  `Warn` silently measures the wrong thing.
- **Record the profile on a build without R8.** The rules must contain your real names. The Gradle plugin
  sets up such a build, and since AGP 8.2 R8 translates the rules when it renames things for the release.
  A profile still ages as the code changes, so record a new one for each release.
- **Verify on device**: `adb shell dumpsys package dexopt | grep -A1 <package>` should show a
  profile-guided compilation reason, not `verify`.
- **Do not benchmark a debuggable build.** Use a `benchmark` build type with `debuggable = false`
  and `profileable`.

### 7 · 🧠 Misconceptions

- 🧠 *"Baseline Profiles replace R8."* They are orthogonal: R8 decides *what code exists*, the
  profile decides *what is AOT-compiled*. Both, or your release numbers are neither.
- 🧠 *"Only startup benefits."* Any method in the profile benefits — scroll, animation, first
  navigation. This is why the generator should fling the list.
- 🧠 *"Compose ships its own profile so I don't need one."* AndroidX libraries do ship profiles for
  their own code; your app code, your composables, and your call graph through the libraries are not
  covered.
- 🧠 *"Cloud Profiles make this unnecessary."* They arrive later, cover only some users, and do
  nothing for the first release of a new version.
- 🧠 *"`FrameTimingMetric` measures the GPU."* It reports frame durations from the platform frame
  timeline — use `dumpsys gfxinfo`/Perfetto if you need the RenderThread/GPU split.

### 8 · ✅❌ Pros & cons

| Aspect | ✅ | ❌ |
|---|---|---|
| Runtime | Removes interpretation from covered paths — the largest single win available to a Compose app's first-run experience | Benefit is bounded by journey coverage; uncovered screens are unchanged |
| Binary size | Rules file is text, compiled form is compact | Still adds an asset + metadata to every release APK/AAB |
| Install | From Play on API 28+, compiled during installation | On API 24–27 the first run is still slow; it helps afterwards |
| Build/CI | Fully automatable with the `baselineprofile` plugin | Generation requires a device/emulator in CI and adds minutes per release build |
| Confidence | `CompilationMode.None` vs `Partial` is a real A/B | Requires a stable physical device; noisy shared CI hardware invalidates percentiles |

### 9 · 🎯 When to use / avoid

| Use | Instead / avoid |
|---|---|
| Every production Compose app | — this is not optional at release quality |
| Journey covering start + primary list scroll + primary detail | Not a 40-step exhaustive script: profile size and generation time grow, marginal benefit falls |
| `CompilationMode.Partial(Require)` for release-representative numbers | `CompilationMode.None()` only as the *baseline* arm of a comparison |
| `StartupTimingMetric` for launch work | `FrameTimingMetric` for scroll/animation work — do not mix the two into one verdict |
| Regenerate per release in CI | Hand-editing `baseline-prof.txt` |

### 10 · 🔍 How to observe it

```bash
# Did the profile actually get applied on device?
adb shell dumpsys package dexopt | grep -A 2 com.example.app
# Look for a profile-guided status rather than "verify".

# Confirm the profile is inside the artifact
unzip -l app-release.aab | grep -i baseline
```

Macrobenchmark writes JSON + a Perfetto trace per iteration into the module's build output; open the
trace to see which frames overran and on which thread.

### 11 · 📚 References

- [Baseline Profiles overview](https://developer.android.com/topic/performance/baselineprofiles/overview), with the behaviour per Android version
- Cross-chapter: [14 · Performance & Memory](14-performance-and-memory.md) — full Macrobenchmark and
  startup-metric treatment; [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md) —
  the `baselineprofile` plugin and release wiring. This section deliberately covers only the
  **Compose-specific** angle: what to put in the generator journey and why Compose needs it more
  than a View app does.

---

## Compose in a real app

### 1 · In one line
Split every screen into a part that fetches and a part that shows. Previews, tests and reuse all follow from that split.

### 2 · The problem it solves
You want to see the order screen in Android Studio's preview, but it needs a `ViewModel`, which needs a repository, which needs a network. So nobody previews it, and the empty state has been broken for two months without anyone noticing.

The cure is to cut the screen in two:

```kotlin
@Composable
fun OrderRoute(viewModel: OrderViewModel = viewModel()) {              // fetches
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    OrderScreen(state, onRetry = viewModel::retry, onSelect = viewModel::select)
}

@Composable
fun OrderScreen(state: OrderUiState, onRetry: () -> Unit, onSelect: (OrderId) -> Unit) { … }   // shows
```

`OrderScreen` needs only data. You can preview it loading, empty, failed or with 200 orders, and test it without a network.

### 3 · Example

```kotlin
// Screen split so the UI is a pure function of data: previewable AND testable.
@Composable
fun OrderRoute(viewModel: OrderViewModel = hiltViewModel()) {   // Hilt supplies it: chapter 10
    val state by viewModel.uiState.collectAsStateWithLifecycle()
    OrderScreen(state = state, onRetry = viewModel::retry, onSelect = viewModel::select)
}

@Composable
fun OrderScreen(state: OrderUiState, onRetry: () -> Unit, onSelect: (OrderId) -> Unit) {
    when (state) {
        OrderUiState.Loading -> CircularProgressIndicator()
        is OrderUiState.Error -> ErrorPane(state.message, onRetry)
        is OrderUiState.Ready -> OrderList(state.orders, onSelect)
    }
}

// One provider, every meaningful state — including the ones QA never files bugs for.
class OrderStateProvider : PreviewParameterProvider<OrderUiState> {
    override val values = sequenceOf(
        OrderUiState.Loading,
        OrderUiState.Error("No connection"),
        OrderUiState.Ready(orders = persistentListOf()),                 // empty
        OrderUiState.Ready(orders = persistentListOf(sampleOrder)),      // single
        OrderUiState.Ready(orders = List(20) { sampleOrder }.toImmutableList()),
    )
}

// A custom multipreview: one annotation, the whole matrix.
@PreviewLightDark
@PreviewFontScale
@PreviewScreenSizes
annotation class AppPreviews

@AppPreviews
@Composable
private fun OrderScreenPreview(
    @PreviewParameter(OrderStateProvider::class) state: OrderUiState,
) {
    AppTheme { OrderScreen(state = state, onRetry = {}, onSelect = {}) }
}
```

```kotlin
// A MapView needs every lifecycle call (start, resume, pause, stop, destroy, save, low memory), not
// only onCreate. Google's maps-compose library does this for you; use it if you can.
@Composable
fun RouteMap(route: Route, modifier: Modifier = Modifier) {
    val mapView = rememberMapViewWithLifecycle()      // your helper that forwards those calls
    AndroidView(
        modifier = modifier,
        factory = { mapView },
        update = { view -> view.drawRoute(route) },   // must be safe to run twice
    )
}
```

### 4 · Why it was designed this way

Compose deliberately does **not** own navigation, dependency injection or data. The runtime's only
contract is "state in, UI out", which is what allows a Compose screen to be hosted by an `Activity`,
a `Fragment`, a `ComposeView` inside a `RecyclerView` row, or a wearable surface. The cost of that
neutrality is that integration is your design decision, and the most common production defects live
exactly there.

Previews are a consequence of the same property: because a composable is a function of its
parameters, it is renderable without a device — but only if the parameters are *data*, not a
`ViewModel` or a `Context`. That constraint is why "make it previewable" and "make it testable" are
the same refactor.

### 5 · 🏗️ How it works internally

**Navigation.** Navigation 3 models the back stack as an observable **list of keys** that you own,
with a display composable rendering entries for those keys. Because the back stack is ordinary state,
adaptive multi-pane layouts can render *more than one* entry at a time — the structural problem Nav2
could not solve. Detailed API and migration are in
[07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md); the Compose-side
obligations are: keys must be `Saveable`, screen state must be hoisted to a `ViewModel` scoped to the
entry, and pane transitions must not lose selection.

**Previews.** `@Preview` is processed by the tooling, which composes the function in a
`ComposeViewAdapter` inside the IDE's rendering sandbox. `@PreviewParameter(MyProvider::class)`
supplies a `Sequence<T>` of states, producing one render per element. **Multipreview** is just an
annotation annotated with several `@Preview`s — built-ins include `@PreviewLightDark`,
`@PreviewFontScale`, `@PreviewScreenSizes` and `@PreviewDynamicColors`, and you can define your own.

**Interop.** `AndroidView(factory = { … }, update = { … })` hosts a View inside Compose (`MapView`,
`PlayerView`, `AdView`); `ComposeView` hosts Compose inside a View hierarchy. The `update` lambda runs
on every recomposition where its read state changed, so it must be idempotent. A `ComposeView` inside
a `RecyclerView` works with the default `ViewCompositionStrategy` (the rule for when a Composition ends), which knows about recycling. In a Fragment's
view, set `DisposeOnViewTreeLifecycleDestroyed` ([chapter 04](04-compose-internals-and-state.md#view-interop) explains why).

**Screenshot testing.** Renders composables to bitmaps and diffs against golden images — see
[17 · Testing](17-testing.md). Note that Paparazzi and Roborazzi are community projects, not official
Google tooling.

### 6 · ⚠️ Caveats & gotchas

- **A `@Preview` that takes a `ViewModel` is not a preview** — it needs a container and often a
  `Context`. Preview the stateless composable; the route composable is untestable by design.
- **`AndroidView`'s `update` runs on every relevant recomposition.** Non-idempotent work there
  (adding a listener, starting an animation) accumulates.
- **Many `ComposeView`s in a `RecyclerView`** each have their own Composition. Keep the default strategy,
  and move to a `LazyColumn` when you convert the screen.
- **`remember` does not survive process death.** Anything the user would be annoyed to lose needs
  `rememberSaveable` or a `SavedStateHandle`.
- **Previews render without real fonts, insets or window metrics** in some configurations; an
  edge-to-edge layout can look correct in preview and wrong on device.
- **Screenshot tests fail on font/renderer changes**, not only on real regressions; budget for golden
  churn when upgrading AGP, the BOM, or the JDK.
- **A preview per state ×  multipreview matrix multiplies render count** — a 5-state provider under
  `@PreviewScreenSizes` + `@PreviewLightDark` is dozens of renders and will slow the IDE.

### 7 · 🧠 Misconceptions

- 🧠 *"Previews are tests."* They render; they assert nothing. Only screenshot tests with goldens
  catch regressions.
- 🧠 *"Compose replaces Fragments/Activities."* It replaces the *view layer*. Activities remain the
  process/lifecycle/window unit; edge-to-edge, predictive back and insets are all activity-level.
- 🧠 *"Interop is a temporary migration cost."* Maps, video players, ads, web views and camera
  previews are permanently View-based for most apps.
- 🧠 *"Navigation 3 is Nav2 with a new API."* Nav2's back stack is owned by the library; Nav3's is
  owned by you, which is what makes multi-pane and adaptive back behaviour expressible.
- 🧠 *"Hoisting state to a ViewModel makes UI testable."* It makes the *screen* untestable in
  isolation unless you also keep a stateless composable underneath.

### 8 · ✅❌ Pros & cons

| Practice | ✅ | ❌ |
|---|---|---|
| Route/screen split | Previewable, screenshot-testable, unit-testable UI | One extra composable per screen; boilerplate in a large app |
| `@PreviewParameter` | Every state rendered including the ones nobody clicks to | Providers are code you must maintain alongside the model |
| Multipreview | Theme × font-scale × size matrix in one annotation | Render count explodes; IDE responsiveness suffers |
| Screenshot tests | Catches design-system regressions across every screen | Golden churn on toolchain upgrades; storage per image; flaky across renderers |
| `AndroidView` interop | Reuse mature View components | Idempotency and disposal are yours; two layout systems in one tree |
| `rememberSaveable` | Survives config change and process death | Only `Bundle`-compatible types without a custom `Saver`; large values are a `TransactionTooLarge` risk |

### 9 · 🎯 When to use / avoid

| Need | Use | Not |
|---|---|---|
| Screen that a designer will review | Stateless composable + `@PreviewParameter` | Preview of the route composable |
| Theme/typography regression safety | Screenshot tests over key screens | More previews |
| Transient UI state (expanded, tab) | `remember` / `rememberSaveable` | ViewModel state |
| State that must survive process death | `SavedStateHandle` / `rememberSaveable` | `remember` |
| Maps, video, ads, camera | `AndroidView` | Reimplementing in Compose |
| Incremental migration of a Fragment | `ComposeView` + `DisposeOnViewTreeLifecycleDestroyed` | A big-bang rewrite |
| Multi-pane adaptive navigation | Nav3's owned back stack (see ch07) | Two coordinated `NavHost`s |

### 10 · 🔍 How to observe it

```kotlin
// Checks that rememberSaveable is used where it should be: the content is saved and built again.
@Test fun queryIsRestored() {
    val restorationTester = StateRestorationTester(composeTestRule)
    restorationTester.setContent { SearchScreen() }          // owns its query in rememberSaveable
    composeTestRule.onNode(hasSetTextAction()).performTextInput("pixel")
    restorationTester.emulateSavedInstanceStateRestore()
    composeTestRule.onNodeWithText("pixel").assertExists()
}
```

This test does not kill the process. A `ViewModel` stays alive through it, so it can pass although the ViewModel's own state would be lost. Check that separately on a device:

```bash
# Real process death, on device
adb shell am kill com.example.app        # then reopen from Recents
```

Android Studio's **Compose Preview → Interactive** and **Animation Preview** exercise state and
motion without a device. **Layout Inspector** on a running app shows the composition hierarchy
including `AndroidView` boundaries, which is how you find a leaked interop composition.

### 11 · 📚 References

- [Preview your UI](https://developer.android.com/develop/ui/compose/tooling/previews)
- Cross-chapter: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md) —
  Nav3 in full; [17 · Testing](17-testing.md) — screenshot and semantics testing;
  [09 · Architecture & Modularization](09-architecture-and-modularization.md) — the UI-state
  contract that makes the route/screen split work.

---

## Exercises

**1. Trace the sizes.** The window is 400 dp wide. How wide is each text?

```kotlin
Row(Modifier.fillMaxWidth().padding(horizontal = 20.dp)) {
    Text("A", Modifier.weight(1f))
    Text("B", Modifier.width(60.dp))
    Text("C", Modifier.weight(2f))
}
```

**2. Read a frame.** On a 90 Hz phone a trace shows, for one frame: composition 2 ms, layout 1 ms, draw 1 ms, RenderThread 9 ms. Is it in time? Would fewer recompositions help? What would you look at?

**3. Find the double space.** A screen has a gap above the navigation bar that is too large, by 24 dp with gestures and 48 dp with buttons. What do those two numbers tell you?

```kotlin
Scaffold(bottomBar = { MyBar() }) { padding ->
    LazyColumn(Modifier.padding(padding).navigationBarsPadding()) { … }
}
```

**4. Choose the layout.** For each window say which size class it is and what you would show for a mail app: (a) a phone of 412 × 915 dp; (b) the same phone on its side; (c) a tablet window of 640 × 800 dp in split screen; (d) a desktop window of 1,300 × 850 dp.

**5. Review this code.** Find four problems.

```kotlin
@Composable
fun Photo(url: String, scroll: ScrollState, onDelete: () -> Unit) {
    Box(
        Modifier
            .offset(y = (scroll.value / 2).dp)
            .pointerInput(Unit) { detectTapGestures(onLongPress = { onDelete() }) }
    ) {
        AsyncImage(url, contentDescription = "")
    }
}
```

**6. Build it.** Make a list-detail screen for ten notes without the adaptive library: one pane under 840 dp, two panes above. The selected note must survive resizing and process death, and Back must return to the list in the one-pane layout. Test it in the resizable emulator.

<details>
<summary>Answers</summary>

**1.** 400 − 40 of padding = 360. B takes 60 first, which leaves 300. A gets one third of it, 100 dp, and C two thirds, 200 dp.

**2.** 1000 ÷ 90 ≈ 11.1 ms. Main thread and RenderThread together take 13 ms, so by the simple budget it is late. (On a real device the two overlap with neighbouring frames, so a single one may survive; a run of them will not.) Composition is 2 ms, so fewer recompositions would barely help. Look at what makes rendering expensive: overdraw, large images or shadows, blur, clipping, or layers drawn separately.

**3.** They are the heights of the navigation bar in the two modes, so its inset is applied twice. `padding` from the `Scaffold` already covers the bar, and `MyBar` should add the system inset to itself (Material's `NavigationBar` does). Remove `navigationBarsPadding()` here. For a list, the better form is `contentPadding = padding` together with `Modifier.consumeWindowInsets(padding)`.

**4.** (a) Compact: one pane, bottom bar. (b) 915 dp wide is expanded, but 412 dp high is compact height. Two panes fit in width, but each shows only a few lines, so check with real content; hide the top bar at least. (c) Medium: one pane with a side rail. That it is a tablet does not matter. (d) Large: two panes with a comfortable list width, and limit the line length of the message.

**5.** The scroll value is read in the body; use `offset { }` or `graphicsLayer { }`, and mind that pixels are being used as dp. `pointerInput(Unit)` keeps the first `onDelete`, so after a change of `url` it may delete the wrong photo; use `rememberUpdatedState`. The long press cannot be reached with TalkBack or a keyboard; use `combinedClickable(onLongClick = …, onLongClickLabel = "Delete photo")` or add a custom action. `contentDescription = ""` should describe the photo, or be `null` if it is decoration. (A fifth: deleting on a long press without confirmation or undo.)

**6.** The `MailScreen` example in [Adaptive & large screens](#adaptive--large-screens) has the structure. Check these: `selectedId` is `rememberSaveable` and sits above the `if`; the detail pane shows a hint when nothing is selected; `BackHandler` exists only in the one-pane branch. Then select a note, resize across 840 dp in both directions, press Home, run `adb shell am kill <package>`, and reopen from Recents.

</details>

---

## Precise definitions

Exact wording for bug reports, reviews and interviews. Terms from chapter 04 (recomposition, stable, immutable, skippable) are [defined there](04-compose-internals-and-state.md#precise-definitions).

**Frame deadline.** The time available for one frame: 16.7 ms at 60 Hz, 11.1 ms at 90 Hz, 8.3 ms at 120 Hz. It covers the main thread, the RenderThread and the GPU. *Not* the time your draw code takes.

**Dropped frame.** A frame that was not ready at its scheduled moment, so the previous one was shown again. *Not* always visible.

**Jank.** Unevenness that a person notices, caused by dropped frames during movement. *Not* a synonym for "slow": a screen that takes a second to load without moving is slow, not janky.

**Frozen frame.** A frame that took about 700 ms or longer (the threshold in Android vitals). *Not* an ANR, which is Android's verdict that the app has not answered input for about five seconds.

**Relayout.** Measuring or placing nodes again. It can happen without recomposition, for example when `Modifier.offset { }` reads a changed value.

**Redraw.** Recording a node's drawing commands again. Changing a layer property such as `alpha` or `translationX` does *not* need this; the existing commands are shown differently.

**Deferred read.** Reading state in a lambda that runs during layout or drawing, so that only that phase runs again. It removes no work from the phase that does run.

**Constraints.** The minimum and maximum width and height that a parent allows a child.

**Inset.** How far the system (bars, keyboard, camera cutout) covers one side of the window.

**Window size class.** A named range of window widths or heights, used to decide when a layout changes shape. It describes the window at this moment, not the device.

A good diagnosis names the phase. "The list janks" is a complaint. "The header reads the scroll position in composition, so it runs again every frame" is something you can fix.

---

## 🧩 Design patterns in play

Cross-links go to the sibling guide:
[Creational](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) ·
[Structural](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ·
[Behavioral](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md)

**`AnimationSpec` (`spring` / `tween` / `keyframes`): Strategy ✅ canonical.** Interchangeable algorithms behind one interface, selected at the call site without changing the animation machinery. *Strategy*: `AnimationSpec<T>`. *Concrete strategies*: `SpringSpec`, `TweenSpec`, `KeyframesSpec`. *Context*: `Animatable`/`Transition`, which holds a spec and delegates value computation to it. Dependency points **from** the animation **to** the spec; specs know nothing about who uses them.

**`WindowSizeClass` layout branching: Strategy ✅ canonical.** The layout algorithm (single pane / rail+pane / two panes) is selected by a runtime classification rather than compiled-in conditionals on device identity. *Context*: your screen composable. *Strategy selector*: `currentWindowAdaptiveInfoV2().windowSizeClass`. *Concrete strategies*: the pane scaffolds. Selection is re-evaluated on every window change because the size class is snapshot state.

**`NestedScrollConnection` chain: Chain of Responsibility ✅ canonical.** A scroll delta is offered to each ancestor in turn; each consumes what it wants and passes on the remainder. *Handlers*: each `NestedScrollConnection` in the modifier chain. *Request*: the `Offset` delta. *Chain order*: `onPreScroll` outermost→innermost, `onPostScroll` innermost→outermost. Unlike classic CoR, the request is *partially* consumed rather than terminated. Same family as touch dispatch and OkHttp interceptors.

**`WindowInsets` apply-and-consume: Chain of Responsibility 🟡 approximate.** Each layer handles part of the inset and passes the unconsumed remainder down — but propagation is parent→child through layout, not a linear handler list. *Handlers*: nodes with `windowInsetsPadding`/`consumeWindowInsets`. *Request*: the typed inset value. *Termination*: full consumption yields zero to descendants.

**`Modifier` chain: Decorator ✅ canonical.** Each modifier wraps the behaviour of what follows, preserving the `Modifier` type, so chains compose arbitrarily. *Component*: `Modifier`. *Decorators*: `Modifier.Element` implementations (`PaddingElement`, `DrawBehindElement`, …) materialised as `Modifier.Node`s. *Order is semantic*: `padding().background()` differs from `background().padding()` because each wraps the rest of the chain.

**Lazy layout item reuse (`contentType`): Object Pool ✅ canonical.** Retired item compositions are kept in a pool keyed by content type and handed back out instead of being rebuilt. *Pool*: the lazy layout's reusable-composition store. *Key*: `contentType`. *Client*: the measure policy. Same family as `RecycledViewPool` and `Message.obtain()`, but pooling *compositions*, not views.

**Lazy layout item `key`: Identity Map 🟡 approximate.** A key→slot map preserves per-item state across reordering; it is not a GoF pattern, it is the identity-map idea from data mapping. *Map*: key → previous index/slot. *Identified object*: the item's composition and its `remember`ed state.

**`CompositionLocal` (theme, density, insets): Service Locator 🟡 approximate — and explicitly not Dependency Injection.** Values are looked up implicitly by consumers rather than passed in; scoped by tree position. *Registry*: the composition's local map. *Provider*: `CompositionLocalProvider`. *Consumer*: any composable reading `.current`. It resembles a scoped Service Locator; calling it DI is wrong — nothing is injected into the consumer's signature.

**`derivedStateOf`: Observer + memoised projection 🟡 approximate.** Observes upstream snapshot state and re-publishes only when its computed output changes; closest classic relative is a cached computed property. *Subject*: the upstream state objects (recorded automatically). *Observer/Subject*: the `DerivedSnapshotState`. *Observers*: whoever reads it. Not the GoF Observer — registration is implicit via snapshot read recording.

**`PredictiveBackHandler` progress `Flow`: Observer ✅ canonical.** The system publishes gesture progress; the composable subscribes; unsubscription is coroutine cancellation. *Subject*: `OnBackPressedDispatcher` + the platform gesture. *Observer*: the collecting coroutine. *Detach*: leaving composition or gesture cancellation.

**`Animatable`: State machine + Command 🟡 approximate.** `animateTo`/`snapTo`/`animateDecay`/`stop` are commands mutating one owned animated value; the mutex enforces one active command. *Receiver*: `Animatable`'s value + velocity. *Commands*: its suspend functions. *Arbiter*: the internal mutator mutex, which cancels the previous command.

**`TwoWayConverter` (`Dp` ↔ `AnimationVector1D`): Adapter ✅ canonical.** Converts an arbitrary type into the float-vector interface the animation engine requires, and back. *Target*: `AnimationVector`. *Adaptee*: `Dp`, `Color`, `Offset`, `IntSize`. *Adapter*: `TwoWayConverter`. This **is** the GoF Adapter, unlike `RecyclerView.Adapter`, which is not.

**`rememberSaveable` + `Saver`: Memento ✅ canonical.** State is externalised to an opaque bundle-compatible representation and later restored, without exposing internals to the caretaker. *Originator*: the composable's state. *Memento*: the saved value. *Caretaker*: `SaveableStateRegistry` → `Bundle`. Same family as `onSaveInstanceState`.

**`TextMeasurer` / `drawWithCache`: Flyweight + cache ✅ canonical.** Expensive intrinsic objects (shaped text layouts, `Path`, `Brush`) are created once and shared across frames. *Flyweight factory*: `TextMeasurer`'s internal LRU / the `drawWithCache` build block. *Flyweights*: `TextLayoutResult`, `Path`, `Brush`. *Extrinsic state*: the per-frame draw parameters.

**`SemanticsModifier` tree: Bridge 🟡 approximate.** A meaning abstraction is kept separate from the rendering implementation so either can vary independently. *Abstraction*: the semantics tree. *Implementor*: the platform `AccessibilityNodeProvider`. Also readable as an Adapter at the platform boundary.

**Baseline Profile generation → consumption: Profiling-guided optimisation ✅ (not GoF).** A representative execution produces the input to a later optimisation decision. *Producer*: `BaselineProfileRule` journey. *Artifact*: the rules file. *Consumer*: ART at install / `ProfileInstaller` at first run.

---

## 🎤 Senior-level questions

1. **Why did Compose make skipping an *inference* rather than something you declare, and what did
   that cost?**
   Requiring `@Stable` on every model type would have forced a Compose dependency into pure-Kotlin
   domain modules and made incremental adoption impossible. Inference keeps domain code Compose-free,
   at the cost of opacity — you cannot see from the source whether `MessageRow` skips. The compiler
   reports are the compensating mechanism: the optimiser dumps its own reasoning to disk. Strong
   skipping (default since Kotlin 2.0.20) later reduced the blast radius by comparing unstable
   parameters with instance equality and memoising lambdas, so an unstable type now degrades
   skipping rather than disabling it.

2. **Why is a spring the default animation spec instead of a duration-based tween?**
   Because interruption is the common case, not the exception. A spring carries velocity, so
   retargeting mid-flight is continuous — the user grabs a moving card and it follows without a
   visual discontinuity. A tween has no velocity; retargeting means restarting a duration, which
   produces the "snap then re-animate" artefact that made `ObjectAnimator` interruptions look broken.
   The trade-off is that a spring has no exact duration, so choreography against audio or video
   still needs `tween`/`keyframes`.

3. **Why is predictive back a *contract* rather than an animation API?**
   The system must decide at gesture *start* whether to render a preview of the previous
   activity/home behind your window. That is only possible if it can ask "will this app consume
   back?" before anything happens — which requires a queryable registry of enabled callbacks
   (`OnBackPressedDispatcher`), not an override chain resolved after the fact. Progress delivery and
   cancellation then follow, because a scrubbed gesture can be abandoned. At `targetSdk` 36 the
   legacy path is not merely deprecated: `onBackPressed()` is not called at all.

4. **Production: typing in a search field makes a 300-row list drop frames. Recomposition counts on
   the rows are high. Diagnose it.**
   Two things must both be true for the rows to run. The parent runs on each keystroke, because it reads
   the query, and the rows are not skipped, because some argument is a new object each time. First move
   the read of the query into the field's own composable or a `TextFieldState`, so that the parent stops
   running. Then look at the report: an `unstable` parameter is compared by identity, so find who
   creates the new object, often a `copy()` or a `filter` in the body, and keep the same one. If the
   list really is filtered by the query, it must change; then debounce the filtering and do it off the
   main thread. Finish with `FrameTimingMetric` on a release build.

5. **Production: a `LazyColumn` shows the wrong expanded row after the user changes sort order, and
   the reorder animation flashes instead of sliding. One bug or two?**
   One. Both symptoms come from missing or unstable item `key`s. Without a key, slot identity is
   positional, so `remember { mutableStateOf(false) }` at position 2 is inherited by whatever item
   lands at position 2 after the sort. The same key map drives item animations: with no keys Compose
   cannot tell that a row moved, so nothing slides. Fix with `items(list, key = { it.id })` — the key must be stable, unique and
   survive process death, so a `hashCode()` is not acceptable.

6. **Production: scrolling janks, but recomposition counts are near zero. Where do you look next?**
   Recomposition is only the first stage. Check, in order: draw-phase allocations (memory profiler
   shows a sawtooth with GC bars aligned to the dropped frames); overdraw (Developer options
   overdraw view — nested `Surface`s and full-bleed backgrounds); text shaping (many styled `Text`s
   per row, or a `TextMeasurer` call inside a draw lambda); image decode on the main thread; and
   RenderThread/GPU cost, which the Studio CPU profiler does not show — use Perfetto's FrameTimeline
   or `dumpsys gfxinfo framestats` to see which side missed the deadline.

7. **Explain the difference between `Modifier.offset(x, y)` and `Modifier.offset { }` in terms of
   invalidation, and when the lambda form buys you nothing.**
   The value overload reads state during composition, so a changing offset invalidates the enclosing
   `RecomposeScope` — composition, then layout, then draw. The lambda overload is invoked during the
   placement pass, so the read registers against the layout observer: placement re-runs, composition
   and measure do not. It buys nothing if the same state is also read in the composable body — one
   stray composition read re-arms the whole subtree. It also buys nothing when the value changes
   only once per user action, where the extra indirection is pure cost.

8. **When does `graphicsLayer` make things *worse*?**
   When it converts a cheap operation into a buffered one. `compositingStrategy = Offscreen`, or an
   `alpha < 1f` on content with overlapping children, allocates a `w × h × 4` byte render target and
   adds a bandwidth round trip. Applying a layer per row of a long list creates a `RenderNode` per
   row for a translation that scrolling already handled for free. The rule: a layer pays when it
   turns *content* invalidation into *property* updates that recur every frame; it costs when the
   content was going to be re-recorded anyway or the animation is momentary.

9. **Why must Compose performance conclusions come from a release build with R8 and a Baseline
   Profile?**
   Compose executes a large number of small library methods per frame. In debug, none of them are
   AOT-compiled for your call graph, so early frames are interpreted and later ones JIT-compiled;
   tooling hooks and assertions add further overhead. R8 changes inlining, dead-code removal and DEX
   layout, and a Baseline Profile pre-compiles the startup and scroll paths. The consequence is not
   just a constant factor: the *ranking* of costs changes, so a debug-derived optimisation can target
   something that does not exist in release.

10. **`derivedStateOf` is described both as a fix and as a misuse. State the rule precisely.**
    It pays exactly when the output changes strictly less often than the input. Scroll
    position → "show scroll-to-top" is the typical win: readers run twice instead of hundreds of times.
    Since Compose 1.13, `computedStateOf` does this without storing a result and is recommended for
    simple calculations; `derivedStateOf` remains for heavy ones that are read several times. `derivedStateOf { products.size }` changes as
    often as `products`, so it adds a `DerivedSnapshotState`, a dependency set and a read indirection
    for nothing. And without `remember`, a new derived state is allocated every composition and the
    cache is never hit — strictly worse than the plain expression.

11. **Production: a chat screen has a double gap above the keyboard, but only on some devices.
    Diagnose it.**
    Two layers applied the same inset. Typically `Scaffold` supplied `innerPadding` (which already
    accounts for the bottom bar and navigation bar), the content applied it, and a descendant also
    called `navigationBarsPadding()` or `imePadding()`. It is device-dependent because the nav-bar
    inset is ~48 dp with 3-button navigation and ~24 dp with gestures — small enough on gestures to
    read as "slightly odd spacing" and ship. The fix is to decide which layer owns each inset, apply
    it there, and call `consumeWindowInsets(innerPadding)` so descendants see zero. Verify across
    gesture nav, 3-button nav, IME open, hardware keyboard and landscape cutout.

12. **What exactly changed at API 36 for orientation and resizability, and what does it mean for a
    Compose codebase?**
    On displays with `sw ≥ 600dp`, `android:screenOrientation` and `resizeableActivity="false"` are
    ignored for apps that target API 36, so a portrait-locked phone app now runs in landscape and in any
    window size on tablets and foldables. Games are exempt, and a manifest property can postpone the
    change until you target API 37. For Compose that means every screen must branch on
    `currentWindowAdaptiveInfoV2().windowSizeClass` rather than device identity, selection state must
    be hoisted so it survives a two-pane → one-pane transition, and resize must be treated as a
    routine configuration change with `rememberSaveable`/`SavedStateHandle` coverage. It is a
    state-restoration problem as much as a layout one.

13. **Why is `TextFieldState` preferred over `value`/`onValueChange`, given both can be made to
    work?**
    Because `onValueChange` makes the app the round-trip owner of every keystroke: IME → callback →
    app state (possibly asynchronous) → recomposition. Any asynchrony in that path lets the IME's
    text and the app's diverge, producing reordered characters, cursor jumps and destroyed CJK
    composing regions. `TextFieldState` owns text, selection and composing region in one object with
    no callback, so the divergence is not expressible. It also splits `VisualTransformation` into
    `InputTransformation` (pre-commit) and `OutputTransformation` (presentation only), removing the
    hand-written `OffsetMapping` that caused the "backspace deletes the wrong digit" bug.

14. **Why is `testTag` insufficient for both accessibility and good tests?**
    `testTag` is a semantics property that assistive services ignore — TalkBack never speaks it,
    Switch Access never targets it. A custom control needs `contentDescription`, `Role`,
    `stateDescription` and actions to be operable at all. For tests, locating by `testTag` proves
    only that a node with that tag exists; locating by text, content description, role and state
    asserts the same contract assistive technology depends on, so the test doubles as an
    accessibility check. Use `testTag` to disambiguate identical nodes, not as the default locator.

15. **A colleague proposes marking every domain model `@Immutable` to "make Compose fast". What is
    wrong with that?**
    `@Immutable` is a promise the compiler cannot verify: it asserts no public property will ever
    change. Applied to a class with a `var` or a mutable-backed collection, Compose will skip
    recomposition and render stale UI, with no crash and no tool pointing at the annotation. It also
    does not make anything fast by itself — it makes composables *skippable*, and if `equals` walks a
    large structure the comparison can cost more than the recomposition it avoids. The better plan
    is to use only `val`s, keep passing the same object while nothing changed, and annotate only small
    types that are often rebuilt with equal contents, after measuring.

---

## ✅ Best practices checklist

- [ ] 🔴 Judge every performance claim on a **release build with R8 and a Baseline Profile**; debug
      numbers are not evidence and can invert the ranking of costs.
- [ ] 🔴 Enable Compose compiler reports via the `composeCompiler { reportsDestination;
      metricsDestination }` DSL — there is no `-Pcompose.metrics.*` Gradle property.
- [ ] 🔴 Give every lazy item a **stable, unique, process-death-surviving `key`**; never `hashCode()`,
      never the index.
- [ ] 🔴 Give heterogeneous lazy feeds a `contentType` per **structural shape** — never per item id.
- [ ] 🔴 Never use `Column(verticalScroll())` for a data-driven list, and never nest two scrollers on
      the same axis.
- [ ] 🔴 Read fast-changing state (scroll, drag, animation progress, back progress) in
      `Modifier.offset { }` or `graphicsLayer { }`, never in a composable body.
- [ ] 🔴 Never allocate `Path`, `Brush`, `Paint` or a text layout inside a per-frame draw lambda; use
      `drawWithCache` and `rememberTextMeasurer`.
- [ ] 🔴 Never write snapshot state during composition that the same pass already read — move it to an
      event handler or `LaunchedEffect`.
- [ ] 🔴 Call `enableEdgeToEdge()` before/around `setContent`, apply each typed inset at exactly one
      layer, and `consumeWindowInsets` so descendants see zero.
- [ ] 🔴 Replace every `onBackPressed()` override with `BackHandler` / `PredictiveBackHandler`; at
      `targetSdk` 36 the old path is silently dead.
- [ ] 🔴 Commit destructive or navigational work only **after** the predictive-back flow completes;
      never inside `collect`.
- [ ] 🔴 Branch on `currentWindowAdaptiveInfoV2().windowSizeClass`, never on device model,
      `Build.MODEL`, or `smallestScreenWidthDp`.
- [ ] 🔴 Reserve at least **48 dp** for everything the user can touch, and give it a `Role`; `testTag` is not
      accessibility.
- [ ] 🔴 Mark decorative images `contentDescription = null`, never `""`.
- [ ] 🔴 Give every custom gesture a `semantics { customActions }` entry — otherwise it is unreachable
      for TalkBack and Switch Access.
- [ ] 🔴 Use state-based `TextField(state = rememberTextFieldState())` for all new input;
      `InputTransformation` to constrain, `OutputTransformation` to format.
- [ ] 🔴 Hoist anything the user would be annoyed to lose into `rememberSaveable` or a
      `SavedStateHandle`, and verify with `StateRestorationTester`.
- [ ] 🟠 Use `computedStateOf` (1.13+) or `derivedStateOf` only when the output changes less often than
      the input, and always inside `remember`.
- [ ] 🟠 Keep passing the same object while its data is unchanged. Use `ImmutableList` or `@Immutable`
      for small data that is often rebuilt, and measure before using them on large lists.
- [ ] 🟠 Use `Animatable` for gesture-driven or interruptible motion; `animate*AsState` for simple
      target values; `updateTransition` when several properties must stay in lockstep.
- [ ] 🟠 Add `graphicsLayer` only where it converts recurring content invalidation into property
      updates; measure before and after.
- [ ] 🟠 Reach for high-level gesture modifiers (`clickable`, `draggable`, `scrollable`,
      `transformable`) before `pointerInput`; key `pointerInput` on the values its lambda reads.
- [ ] 🟠 Wrap fast-moving Material 3 / adaptive / shared-element APIs behind your own composables so
      an experimental-API change is a one-file edit.
- [ ] 🟠 Split every screen into a stateful route and a stateless composable, and give the stateless
      one a `@PreviewParameter` provider covering loading, error, empty, one and many.
- [ ] 🟠 Test at font scale 2.0, in RTL, in dark theme, in split-screen, on gesture **and** 3-button
      navigation before calling a screen done.

---

## Where you are now

You can work out why an element has its size, show long lists, keep content clear of the system bars, reshape a screen for a wide window, animate and handle gestures without shutting anyone out, and, when a frame is late, name the phase or thread responsible before changing any code.

If you stopped after part 2, come back to part 3 the first time a screen stutters. Bring a release build and a real phone.

**Next on the [README's route](README.md): [chapter 09](09-architecture-and-modularization.md)**, which leaves the screen and asks how the code behind it should be divided. If your app has XML layouts, read [chapter 08](08-view-system-and-recyclerview.md) first. If you came here straight from 04, chapters [06](06-app-components-manifest-resources.md) and [07](07-lifecycle-viewmodel-navigation.md) explain the Activity and the ViewModel that this one took for granted. The link below follows the file numbers. Performance continues in [chapter 14](14-performance-and-memory.md), testing in [chapter 17](17-testing.md), and custom drawing in [chapter 30](30-graphics-shaders-camera-and-connectivity.md).

**Previous:** [← 04 · Compose Internals & State](04-compose-internals-and-state.md) · **Index:** [README](README.md) · **Next:** [06 · App Components, Manifest & Resources →](06-app-components-manifest-resources.md)
