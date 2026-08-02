# 08 · The Classic View System & RecyclerView

> Most real apps are hybrid. Know the classic View system to maintain, migrate, and understand why Compose is shaped the way it is.

**In this chapter:** [View internals](#view-internals) · [Custom views](#custom-views) · [Binding evolution](#findviewbyid--view-binding--data-binding--compose) · [RecyclerView](#recyclerview-deep-dive) · [Epoxy](#airbnb-epoxy-) · [Lottie](#lottie-) · [Other View-world essentials](#other-view-world-essentials) · [Compose interop](#compose--view-interop)

---

```mermaid
flowchart TD
requestLayout --> traversal[ViewRootImpl traversal]
traversal --> measure
measure --> layout
layout --> draw
draw --> rendernode[RenderNode/display list]
invalidate --> draw
Choreographer --> traversal
```

## View internals

**In one line:** The View system is a retained tree that measures, lays out, and draws on the main thread through ViewRootImpl and Choreographer.

### 🏗️ How it works internally
- MeasureSpec packs mode and size into an Int: EXACTLY, AT_MOST, UNSPECIFIED.
- Nested weighted LinearLayouts and RelativeLayouts can trigger double or cascading measurement; ConstraintLayout flattens hierarchy but solving constraints still costs.
- requestLayout bubbles layout dirtiness; invalidate redraws pixels; postInvalidate is thread-safe invalidation.
- Hardware acceleration records display lists in RenderNodes; setLayerType can trade GPU memory for animation speed.
- ViewStub, merge, and include reduce inflation/hierarchy cost when used deliberately.

### MeasureSpec bit-packing and weighted LinearLayout double-measurement trace

`MeasureSpec` encodes both a mode and a size into one 32-bit `Int`: the top 2 bits are the mode (`EXACTLY`=0b10, `AT_MOST`=0b01, `UNSPECIFIED`=0b00) and the lower 30 bits are the pixel size. Parent ViewGroups create MeasureSpecs and pass them to children via `child.measure(widthMeasureSpec, heightMeasureSpec)`.

**Worked trace — `LinearLayout` with two `layout_weight="1"` children, parent is 360 dp wide at 3 density = 1080px:**

1. `LinearLayout.onMeasure` is called with `EXACTLY 1080`.
2. **First pass (shrink pass):** every child with `layout_weight > 0` and `layout_width = 0dp` is measured with `EXACTLY 0` to claim zero width first. Children without weight are measured normally.
3. Remaining space = 1080 − 0 − 0 = 1080 px. Each child's share = 1080 × (1/2) = 540 px.
4. **Second pass (distribution pass):** the two weighted children are measured again, this time with `EXACTLY 540`. This is the double measurement.
5. If those children are themselves `LinearLayout` with more weighted children, steps 2–4 repeat recursively — measurement cost grows multiplicatively.
6. `ConstraintLayout` avoids this: it solves constraints algebraically in one pass using a linear constraint solver, so nesting ConstraintLayouts does not multiply traversal depth the way weighted `LinearLayout` nesting does.

**Observation:** open Layout Inspector → Layout → click "Measure counts"; any count > 1 on a subtree node is a double-measure. `Perfetto` with the `ViewRootImpl.performTraversals` track shows total traversal time per frame.

### Example
```kotlin
override fun onMeasure(w:Int,h:Int){ setMeasuredDimension(resolveSize(idealW,w), resolveSize(idealH,h)) }
```

### 📚 References
- <https://developer.android.com/guide/topics/ui/how-android-draws>
- <https://developer.android.com/topic/performance/rendering>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

## Custom views

**In one line:** Custom Views are contracts with measuring, drawing, state saving, touch dispatch, and accessibility.

### 🏗️ How it works internally
- onMeasure must call setMeasuredDimension; onLayout positions children in ViewGroups; onDraw draws only.
- Custom attrs live in attrs.xml; obtainStyledAttributes resolves theme/style/XML and must be recycled.
- View hierarchy saved state requires a stable android:id and BaseSavedState wrapping super state.
- Touch dispatch goes dispatchTouchEvent down, onInterceptTouchEvent at ViewGroups, then onTouchEvent bubbles up.
- GestureDetector and ViewConfiguration touch slop prevent accidental gesture theft; ViewCompat accessibility fills semantic gaps.

### Touch dispatch walkthrough: scroll inside scroll conflict

**Scenario:** a horizontal `RecyclerView` (carousel) is inside a vertical `NestedScrollView`. The user swipes diagonally — which one scrolls?

**Dispatch sequence for `ACTION_DOWN`:**
1. `NestedScrollView.dispatchTouchEvent` → calls `onInterceptTouchEvent`. Returns `false` for `DOWN` (waits to see direction).
2. `RecyclerView.dispatchTouchEvent` → calls `RecyclerView.onInterceptTouchEvent`. Returns `false` for `DOWN`.
3. `RecyclerView.onTouchEvent` receives `DOWN`, saves the pointer start position.

**On `ACTION_MOVE` (horizontal delta > touch slop):**
4. `NestedScrollView.onInterceptTouchEvent` computes vertical delta < touch slop → returns `false`.
5. `RecyclerView.onInterceptTouchEvent` computes horizontal delta > touch slop → calls `parent.requestDisallowInterceptTouchEvent(true)`. This sets a flag on every ancestor so their `onInterceptTouchEvent` is skipped for the remainder of this gesture.
6. `RecyclerView` now owns the gesture and scrolls horizontally.

**On `ACTION_MOVE` (vertical delta > touch slop, before horizontal slop crossed):**
4. `NestedScrollView.onInterceptTouchEvent` computes vertical delta > slop → returns `true`. `NestedScrollView` steals the event stream; `RecyclerView` receives a synthetic `ACTION_CANCEL`.
5. `NestedScrollView.onTouchEvent` scrolls vertically.

**`requestDisallowInterceptTouchEvent` is the escape hatch:** when `RecyclerView` calls it, every ancestor sets an internal `FLAG_DISALLOW_INTERCEPT` bit. This bit is cleared on `ACTION_UP` or `ACTION_CANCEL`, resetting the chain for the next gesture.

```kotlin
// Child custom view that needs to own horizontal swipe inside a vertical parent:
override fun onTouchEvent(e: MotionEvent): Boolean {
    when (e.actionMasked) {
        MotionEvent.ACTION_DOWN -> parent.requestDisallowInterceptTouchEvent(true)
        MotionEvent.ACTION_UP, MotionEvent.ACTION_CANCEL ->
            parent.requestDisallowInterceptTouchEvent(false)
    }
    return gestureDetector.onTouchEvent(e)
}
```

### Example
```kotlin
override fun onTouchEvent(e: MotionEvent): Boolean { if(e.action==ACTION_DOWN) parent.requestDisallowInterceptTouchEvent(true); return true }
```

### 📚 References
- <https://developer.android.com/develop/ui/views/layout/custom-views/custom-drawing>
- <https://developer.android.com/develop/ui/views/touch-and-input/gestures/viewgroup>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

## findViewById → View Binding → Data Binding → Compose

**In one line:** Binding evolved from unsafe runtime lookup to generated type safety to declarative state.

### 🏗️ How it works internally
- findViewById solved ID lookup but caused casts, nulls, and boilerplate.
- View Binding generates *Binding classes, handles include/merge, and is the recommended View-era default.
- Fragment binding leak pattern: keep _binding nullable and clear it in onDestroyView.
- 🔵 Data Binding uses <layout>, expressions, BindingAdapter, two-way binding; Google now generally discourages new use due to KAPT build cost, opaque errors, and logic in XML.
- 🔴 Kotlin synthetics are removed; Compose removes lookup by making UI a function of state.

### ViewBinding leak: broken → fixed

Fragment views are destroyed before the Fragment itself when the Fragment goes on the back stack. Holding the binding past `onDestroyView` keeps a reference to the destroyed view tree, preventing GC.

```kotlin
// ❌ Broken — binding outlives the view
class ItemFragment : Fragment(R.layout.fragment_item) {
    private lateinit var binding: FragmentItemBinding  // strong reference, never cleared

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        binding = FragmentItemBinding.bind(view)
        binding.title.text = "Hello"
    }
    // No onDestroyView — binding keeps view tree alive until Fragment is destroyed
}

// ✅ Fixed — binding cleared in onDestroyView
class ItemFragment : Fragment(R.layout.fragment_item) {
    private var _binding: FragmentItemBinding? = null
    private val binding get() = checkNotNull(_binding)

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        _binding = FragmentItemBinding.bind(view)
        binding.title.text = "Hello"
    }

    override fun onDestroyView() {
        _binding = null   // ← releases view tree; Fragment object itself lives on
        super.onDestroyView()
    }
}
```

**Why this matters:** LeakCanary will report `FragmentItemBinding → TextView → Context` as a leak after back-stack navigation. The root cause is `_binding` (or any view reference) captured in a property that outlives `onDestroyView`.

### Example
```kotlin
private var _binding: ScreenBinding? = null; override fun onDestroyView(){ _binding=null; super.onDestroyView() }
```

### 📚 References
- <https://developer.android.com/topic/libraries/view-binding>
- <https://developer.android.com/topic/libraries/data-binding>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

## RecyclerView deep dive

**In one line:** RecyclerView separates Adapter, LayoutManager, Recycler, pool, animator, and decorations to scroll huge lists.

### 🏗️ How it works internally
- Architecture: Adapter ↔ LayoutManager ↔ ItemAnimator ↔ Recycler ↔ RecycledViewPool ↔ ItemDecoration.
- Four-level cache: attached/changed scrap, mCachedViews default 2 position-keyed no rebind, ViewCacheExtension, RecycledViewPool type-keyed requires rebind.
- onCreateViewHolder inflates rarely; onBindViewHolder must fully reset state; payloads enable partial bind.
- Stable IDs, item view types, setHasFixedSize, setItemViewCacheSize, GapWorker prefetch, and setInitialPrefetchItemCount tune reuse.
- DiffUtil uses Myers diff; areItemsTheSame is identity, areContentsTheSame visual equality, getChangePayload partial updates; mutating lists in place breaks diffs.

### RecyclerView item cache trace: one item scrolling off and back

**Setup:** `LinearLayoutManager`, vertical scroll, 20 items visible. User scrolls item at position 5 off the top.

1. **LayoutManager asks Recycler for position 5's holder** during pre-layout. It's in `mAttachedScrap` (still attached while layout is happening). No rebind needed.
2. **After layout completes**, position 5 is now off screen. `Recycler.recycleViewHolderInternal` checks `mCachedViews`.
3. `mCachedViews` has capacity 2 (default). If below capacity, the holder is added with its **position** as the key. **`onBindViewHolder` is NOT called** when later retrieved by the same position.
4. **User scrolls back.** `LayoutManager` requests position 5. Recycler finds it in `mCachedViews[position=5]`. Returns it directly — **`onBindViewHolder` does NOT run**. This is the no-rebind fast path.
5. If the user had scrolled further and pushed position 5 out of `mCachedViews` (eviction happens FIFO), the holder moves to `RecycledViewPool` keyed by **`viewType`**. Any pooled holder from the same type can be returned. **`onBindViewHolder` MUST run.**
6. If the pool is empty, `onCreateViewHolder` inflates a new holder.

| Cache tier | Key | `onBind`? | Notes |
|---|---|---|---|
| attached/changed scrap | holder reference | no | In-layout predictive animation |
| `mCachedViews` (size 2) | position | no | Recently offscreen; exact position match |
| `ViewCacheExtension` | app-defined | app-defined | Rare specialist use |
| `RecycledViewPool` | viewType | **yes** | Cross-list sharing; must rebind |

**Diagnostic:** enable `RecyclerView.setDebugAssertionsEnabled(true)` in debug builds; add a counter in `onBindViewHolder` — if it fires for items that never left the screen, check for redundant `notifyDataSetChanged` calls.

### DiffUtil in-place mutation bug: broken → fixed

```kotlin
data class Item(val id: Long, var name: String)  // ← mutable field

// ❌ Broken — mutating the existing list item before submitting
val items = currentList.toMutableList()
items[3] = items[3].copy()           // still the same object in the old snapshot
items[3].name = "Updated"            // mutates the object in BOTH old and new snapshots
adapter.submitList(items)
// DiffUtil sees: areContentsTheSame(old[3], new[3]) → old[3] and new[3] ARE THE SAME OBJECT
// → returns true → no update dispatched → row 3 stays stale on screen

// ✅ Fixed — immutable item, new list, new object
data class Item(val id: Long, val name: String)  // ← immutable

val newItems = currentList.map { if (it.id == targetId) it.copy(name = "Updated") else it }
adapter.submitList(newItems)
// DiffUtil: areItemsTheSame(id == id) → true; areContentsTheSame("Old" != "Updated") → false
// → dispatches notifyItemChanged for position 3 → row updates correctly
```

**Root cause:** `DiffUtil` compares the object references (and their state) captured at the moment `submitList` calls the background diff. If you mutate the original item object, both the "old snapshot" reference and the "new list" reference point to the same mutated object, so `areContentsTheSame` always sees identical state.

### Example
```kotlin
class A: ListAdapter<Row,VH>(DIFF){ override fun onBindViewHolder(h:VH,p:Int,payloads:MutableList<Any>){ if(payloads.isEmpty()) h.bind(getItem(p)) else h.bindPayload(payloads) } }
```

### 📚 References
- <https://developer.android.com/reference/androidx/recyclerview/widget/DiffUtil>
- <https://developer.android.com/reference/androidx/recyclerview/widget.RecyclerView.RecycledViewPool>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

## Airbnb Epoxy 🟡

**In one line:** Epoxy gave View apps declarative models, generated adapters, diffing, heterogeneous lists, and carousels before Compose.

### 🏗️ How it works internally
- EpoxyController.buildModels declares row models; @EpoxyModelClass/codegen creates typed models and equality.
- EpoxyRecyclerView is RecyclerView underneath, so pools, nested carousel prefetch, and bind costs still matter.
- KSP is recommended by Epoxy docs over KAPT, but any codegen adds build surface.
- 2026 verdict: maintain existing Epoxy-heavy codebases; prefer Compose lazy lists for new Compose-first UI.
- Web verification: GitHub project remains available with activity, but it is no longer the center of modern Android UI guidance.

### Example
```kotlin
class C: EpoxyController(){ override fun buildModels(){ loadingRow { id("loading") } } }
```

### 📚 References
- <https://github.com/airbnb/epoxy>
- <https://github.com/airbnb/epoxy/wiki>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

## Lottie ✅

**In one line:** Lottie renders Bodymovin JSON from After Effects as runtime vector animation in Views and Compose.

### 🏗️ How it works internally
- Internals: parses composition JSON into layers, shapes, masks, keyframes, images, then renders Canvas operations.
- LottieAnimationView is View API; LottieAnimation/rememberLottieComposition is Compose API.
- Caching compositions avoids parse work; large JSON, many paths/layers, merge paths, masks, images, and software layers can jank.
- Prefer AnimatedVectorDrawable for small icon morphs and Compose/View property animations for simple UI motion.
- Memory review includes JSON size, image assets, layer count, and repeated looping cost.

### Example
```kotlin
val comp by rememberLottieComposition(LottieCompositionSpec.RawRes(R.raw.success)); LottieAnimation(comp)
```

### 📚 References
- <https://github.com/airbnb/lottie-android>
- <https://airbnb.io/lottie/#/android>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

## Other View-world essentials

**In one line:** ViewPager2, MotionLayout, CoordinatorLayout, Snackbar/Toast, SwipeRefreshLayout, and WebView are common migration boundaries.

### 🏗️ How it works internally
- ViewPager2 is built on RecyclerView; ViewPager is historical.
- MotionLayout is ConstraintLayout plus progress/keyframes; great for complex View motion but not simple fades.
- CoordinatorLayout Behavior and AppBarLayout coordinate nested scrolling; powerful and opaque.
- Snackbar is in-app/actionable; Toast is restricted on API 30+ and not for critical state.
- WebView is Chromium in your app: process/security/evaluateJavascript/WebViewAssetLoader/Safe Browsing matter.

### ViewStub and ConstraintLayout flattening: before/after

**Problem:** an error state in a list item is always inflated even when hidden, and a nested `LinearLayout` inside `RelativeLayout` doubles measure passes.

```xml
<!-- ❌ Before: always inflates error view; nested layout causes extra measure pass -->
<RelativeLayout ...>
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        <ImageView android:id="@+id/icon" ... />
        <TextView android:id="@+id/title" ... />
    </LinearLayout>
    <TextView
        android:id="@+id/error"
        android:visibility="gone"     <!-- inflated but hidden: still costs inflate time -->
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_below="@id/title" />
</RelativeLayout>

<!-- ✅ After: flat ConstraintLayout; ViewStub defers error inflation -->
<androidx.constraintlayout.widget.ConstraintLayout ...>
    <ImageView
        android:id="@+id/icon"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" ... />
    <TextView
        android:id="@+id/title"
        app:layout_constraintStart_toEndOf="@id/icon"
        app:layout_constraintTop_toTopOf="parent" ... />
    <ViewStub
        android:id="@+id/error_stub"
        android:layout="@layout/item_error_state"
        app:layout_constraintTop_toBottomOf="@id/title"
        app:layout_constraintStart_toStartOf="parent" ... />
</androidx.constraintlayout.widget.ConstraintLayout>
```

```kotlin
// Inflate ViewStub only when error state is actually needed
binding.errorStub.setOnInflateListener { _, inflated ->
    val errorView = ItemErrorStateBinding.bind(inflated)
    errorView.message.text = "Failed to load"
}
binding.errorStub.inflate()   // called only on error; zero cost on happy path
```

**Hierarchy depth before:** `RelativeLayout` → `LinearLayout` → `ImageView` + `TextView` + `TextView` (3 levels, double-measure on `LinearLayout` because `RelativeLayout` measures twice).  
**Hierarchy depth after:** `ConstraintLayout` → `ImageView` + `TextView` + stub placeholder (2 levels, single-pass constraint solve, error view never allocated on happy path).

**Observation:** use Layout Inspector → "View count" and "Measure count" tabs; Perfetto `View.measure` trace events show measure count per traversal.

### Example
```kotlin
webView.settings.javaScriptEnabled = false; WebView.setWebContentsDebuggingEnabled(BuildConfig.DEBUG)
```

### 📚 References
- <https://developer.android.com/develop/ui/views/animations/motionlayout>
- <https://developer.android.com/develop/ui/views/layout/webapps>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

## Compose ↔ View interop

**In one line:** Interop is the strangler-fig migration layer: ComposeView in XML, AndroidView in Compose, and explicit disposal/theming.

### 🏗️ How it works internally
- ComposeView hosts Compose in View trees; set ViewCompositionStrategy, especially in Fragments/RecyclerView.
- AndroidView hosts Views in Compose; factory creates once, update handles recomposition.
- Theming bridge from MDC/AppCompat to Compose Material is approximate; verify typography, color, insets, ripples.
- Migration order: stabilize ViewModel/Flow state, replace leaf widgets/rows, migrate screen body, then navigation.
- Cross-link: 04-compose-internals-and-state.md for composition, state, and recomposition internals.

### Example
```kotlin
composeView.setViewCompositionStrategy(ViewCompositionStrategy.DisposeOnViewTreeLifecycleDestroyed)
```

### 📚 References
- <https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views>
- <https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/views-in-compose>
- <https://developer.android.com/develop/ui/views/layout/recyclerview>

---

**Previous:** [07 · Lifecycle, ViewModel, Navigation & Process Death ←](07-lifecycle-viewmodel-navigation.md)
## Diagrams and cache maps

### Touch dispatch
```mermaid
sequenceDiagram
participant A as Activity
participant P as Parent ViewGroup
participant C as Child View
A->>P: dispatchTouchEvent(ACTION_DOWN)
P->>P: onInterceptTouchEvent?
P->>C: child dispatchTouchEvent
C->>C: onTouchEvent
C-->>P: handled false?
P->>P: parent onTouchEvent bubbles
```

### RecyclerView cache hierarchy
```mermaid
flowchart TD
Recycler --> Scrap[mAttachedScrap/mChangedScrap]
Recycler --> Cached[mCachedViews position keyed no rebind]
Recycler --> Extension[ViewCacheExtension]
Recycler --> Pool[RecycledViewPool type keyed rebind]
Pool --> Shared[shared across nested RecyclerViews]
```

| Cache | Key | Rebind | Best use |
|---|---|---|---|
| Attached/changed scrap | visible holder/position | usually no | predictive animations and relayout |
| mCachedViews | position | no | recently offscreen holders |
| ViewCacheExtension | custom | app-defined | rare specialist caches |
| RecycledViewPool | viewType | yes | cross-list sharing and nested carousels |

## Quick decision tables
| Need | Default | Avoid |
|---|---|---|
| Simple new list in Compose | LazyColumn/LazyVerticalGrid | New Epoxy/RecyclerView unless interop requires |
| Existing View list | RecyclerView + ListAdapter | ScrollView of rows |
| Complex legacy heterogeneous View screen | Maintain Epoxy if already invested | Adding codegen library for one simple list |
| Rich designer animation | Lottie after asset review | Huge looping JSON as background |
| Small icon morph | AnimatedVectorDrawable | Lottie for two-path icon |
| Web content | Hardened WebView | JS bridge to untrusted origin |
| Migrate old screen | ComposeView leaf-first | Rewrite navigation/state first |

## Final hybrid-app checklist
- [ ] Measure/layout cost traced
- [ ] No nested RecyclerView without shared pool/prefetch
- [ ] No RecyclerView inside ScrollView
- [ ] DiffUtil uses immutable snapshots
- [ ] Payload binds tested
- [ ] Stable IDs audited
- [ ] Fragment bindings cleared
- [ ] Custom Views have ids when saving state
- [ ] Accessibility Scanner clean
- [ ] RTL and font scale tested
- [ ] WebView origins allowlisted
- [ ] No unsafe JavaScript bridge
- [ ] Lottie assets size-reviewed
- [ ] Epoxy model IDs stable
- [ ] ComposeView disposal strategy set
- [ ] AndroidView factory stable
- [ ] Theme bridge visually compared
- [ ] Insets tested in hybrid screens
- [ ] Release build scroll trace captured
- [ ] Low-end device smoke test done
- [ ] ViewPager2 over ViewPager
- [ ] Toast not used for critical actions
- [ ] MotionLayout justified
- [ ] Coordinator behavior documented
- [ ] LeakCanary run after navigation

## 🔬 Precise definitions & deeper internals

| Term | Rigorous definition | Informal gloss |
|---|---|---|
| **Measure** | Pass where parent constraints are converted into child measured widths/heights via `MeasureSpec`. | Decide desired sizes. |
| **Layout** | Pass where final child bounds are assigned with `layout(l,t,r,b)`. | Put views in places. |
| **Draw** | Pass where views record/render pixels into Canvas/display lists. | Paint. |
| **Jank** | A frame misses its intended vsync deadline, producing uneven motion. | Stutter. |
| **Frozen frame** | A very long frame, commonly 700 ms+ in vitals contexts. | UI appears stuck. |
| **ANR** | The system reports the app unresponsive because the main thread or a critical callback did not respond within a timeout. | Not just “slow UI”. |
| **Backpressure** | A producer emits faster than the consumer can process, requiring buffering, dropping, conflation, or slowing the producer. | Scroll/update overload. |
| **Idempotent bind** | Rebinding the same holder with the same item always produces the same visual state regardless of previous holder contents. | Reset everything. |
| **Memory leak vs churn** | Leak retains dead objects; churn allocates too much temporary garbage. | Different profiler signatures. |

### End-to-end: a View traversal

1. A mutation calls `requestLayout()` or `invalidate()`.
2. `ViewRootImpl` marks traversal/dirty state and asks `Choreographer` for a frame callback.
3. On vsync, `Choreographer#doFrame` runs input, animation, traversal, and commit callbacks.
4. Measure starts at the root with packed `MeasureSpec`s. Parents call child `measure()`, children compute measured dimensions, and parents may remeasure for weights/constraints.
5. Layout assigns final bounds. A child can have measured size different from final position; layout does not draw.
6. Draw traverses invalidated parts, calls `draw()`/`onDraw()`, records or updates `RenderNode` display lists under hardware acceleration, and hands work to RenderThread/GPU.
7. If the main thread misses the frame deadline, the user sees jank even if the GPU is fast.

### End-to-end: RecyclerView obtaining a row

1. `LayoutManager` asks `Recycler` for a holder for adapter position N.
2. Recycler first checks attached/changed scrap during layout and predictive animations.
3. It then checks `mCachedViews`, a small position-keyed cache that can return a valid holder without rebinding.
4. If no cached holder fits, optional `ViewCacheExtension` can provide one.
5. Then `RecycledViewPool` returns a holder by `viewType`; this holder must be rebound because it may represent any item of that type.
6. If the pool is empty, Adapter `onCreateViewHolder()` inflates/constructs a new holder.
7. Adapter `onBindViewHolder()` must make the holder idempotently match current item data; payload binds may update only changed subparts.
8. On detach/recycle, transient state, listeners, async image requests, and animations must be reset or cancelled.

### End-to-end: DiffUtil/ListAdapter

1. `submitList(newList)` captures the previous list reference and the new list reference.
2. `AsyncListDiffer` computes a diff off the main thread using `DiffUtil`'s Myers-style edit script algorithm.
3. `areItemsTheSame()` answers identity; `areContentsTheSame()` answers visual equality; `getChangePayload()` describes partial changes.
4. The result is posted to the main thread and dispatched as adapter update operations.
5. If you mutate the old list or item objects in place, old and new snapshots may look identical and the diff cannot detect changes.

---

## 🧩 Design patterns in play

```mermaid
flowchart LR
    RecyclerView --> Adapter
    RecyclerView --> LayoutManager
    RecyclerView --> ItemAnimator
    RecyclerView --> Recycler
    Recycler --> Pool[RecycledViewPool]
    ComposeView --> Composition
    AndroidView --> View
```

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `View` / `ViewGroup` | [Composite](../android-design-patterns/04-structural-patterns.md#composite) ✅ | A single View and a ViewGroup containing children are treated uniformly by traversal. | Component = `View`; Composite = `ViewGroup`; Leaf = non-container View; Client = `ViewRootImpl` traversal. |
| Touch dispatch | [Chain of Responsibility](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility) ✅ | `dispatchTouchEvent` passes the event down the tree; each node may handle or pass it along; `onTouchEvent` bubbles up when unhandled; `onInterceptTouchEvent` lets a ViewGroup claim events early. | Handlers = View/ViewGroup chain; request = `MotionEvent`; sender = `ViewRootImpl`; escape hatch = `requestDisallowInterceptTouchEvent`. |
| View lifecycle hooks | [Template Method](../android-design-patterns/05-behavioral-patterns.md#template-method) ✅ | Framework owns traversal and calls overridable hooks. | Algorithm = `ViewRootImpl` traversal; Hooks = `onMeasure`, `onLayout`, `onDraw`; Concrete = custom View. |
| `MeasureSpec` handling | [Protocol Object](../android-design-patterns/01-oop-concepts.md) 🟡 | Packed ints encode a parent-child sizing protocol; not a GoF pattern. | Sender = parent ViewGroup; Message = `MeasureSpec`; Receiver = child View. |
| `LayoutManager` | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | RecyclerView delegates item positioning/recycling policy to interchangeable layout algorithms. | Context = `RecyclerView`; Strategy = `LayoutManager`; Concrete = Linear/Grid/Staggered/custom. |
| `ItemAnimator` | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | Change animation behavior is replaceable without changing Adapter or LayoutManager. | Context = RecyclerView; Strategy = `ItemAnimator`; Data = pre/post layout info. |
| `ItemDecoration` | [Decorator](../android-design-patterns/04-structural-patterns.md#decorator) 🟡 | It adds drawing/offset behavior around items, but not by wrapping each View object. | Decorator = `ItemDecoration`; Component = item views; Owner = RecyclerView. |
| `RecyclerView.Adapter` | **Not GoF Adapter** 🟡 | Despite the name, it is closer to Factory + data source + binder; it does not adapt one interface to another Target. | Factory = `onCreateViewHolder`; Binder = `onBindViewHolder`; Data source = adapter item methods; Client = RecyclerView. |
| `DiffUtil.ItemCallback` | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | App supplies identity/content comparison policy to a generic diff algorithm. | Context = `DiffUtil`; Strategy = `ItemCallback`; Inputs = old/new items. |
| `RecycledViewPool` | [Object Pool](../android-design-patterns/03-creational-patterns.md#object-pool) ✅ | Holders are reused by type to reduce allocation/inflation. | Pool = `RecycledViewPool`; Pooled objects = ViewHolders; Client = Recycler. |
| View Binding generated classes | [Generated Facade](../android-design-patterns/04-structural-patterns.md#facade) 🟡 | Binding class provides a typed facade over a view hierarchy. | Facade = `*Binding`; Subsystem = views found by ID; Client = Fragment/holder. |
| Data Binding `BindingAdapter` | [Adapter](../android-design-patterns/04-structural-patterns.md#adapter) ✅ | A function adapts XML attributes to arbitrary View setter logic. | Target = XML attribute; Adapter = `@BindingAdapter`; Adaptee = View/custom API. |
| Epoxy controller | [Builder](../android-design-patterns/03-creational-patterns.md#builder) 🟡 | `buildModels()` incrementally declares a list of model objects; it is declarative builder-like, not classic immutable builder only. | Builder = `EpoxyController`; Products = Epoxy models; Director = RecyclerView/Epoxy runtime. |
| Lottie composition cache | [Flyweight](../android-design-patterns/04-structural-patterns.md#flyweight) 🟡 | Parsed composition data is shared/reused while playback state is external. | Flyweight = `LottieComposition`; Extrinsic state = progress/speed; Client = View/Composable. |
| `AndroidView` interop | [Adapter](../android-design-patterns/04-structural-patterns.md#adapter) ✅ | It adapts an imperative View into Compose's declarative tree. | Target = Compose node; Adaptee = Android `View`; Adapter = `AndroidView` factory/update. |
| `BitmapFactory` naming note | Static factory, **not Factory Method** 🟡 | SDK “Factory” names often mean static creation helpers rather than subclass-overridable factory methods. | Creator = static methods; no polymorphic Creator hierarchy. |

---

## 🎤 Senior-level questions

### 1. Why do nested weighted `LinearLayout`s cause performance problems?
Weights require a parent to measure children once to determine remaining space and again to distribute weighted space. When weighted containers are nested, those repeated passes multiply, and each pass can cascade through many children. The mechanism is parent-driven `MeasureSpec` negotiation, not drawing. ConstraintLayout can flatten the tree, but very complex constraints and `wrap_content` chains still need profiling.

### 2. What is the exact difference between `requestLayout()` and `invalidate()`?
`requestLayout()` says measured size or position may be invalid, so it bubbles toward the root and schedules a traversal that can include measure, layout, and draw. `invalidate()` says pixels are dirty but geometry is still valid, so it schedules drawing. `postInvalidate()` is the cross-thread-safe way to request invalidation. Using `requestLayout()` inside per-frame animations burns layout budget unnecessarily; prefer translation/alpha/render properties when geometry is unchanged.

### 3. Production bug: checkboxes in a RecyclerView randomly show the wrong checked state. Diagnose it.
A recycled holder is carrying stale state because `onBindViewHolder()` is not idempotent. RecyclerView may return holders from the pool by view type, so every visible property, listener, image request, animation, and enabled/selected state must be reset from the current item. Also avoid using captured `position`; use `bindingAdapterPosition` carefully and handle `NO_POSITION`. Stable IDs do not fix incomplete binding.

### 4. Why is `RecyclerView.Adapter` not really the GoF Adapter pattern?
The GoF Adapter converts one interface into another expected interface. `RecyclerView.Adapter` is named historically, but it primarily acts as a data source, ViewHolder factory, and binder for RecyclerView. `onCreateViewHolder()` creates products, `onBindViewHolder()` applies data, and item count/type/id methods describe the data set. This misleading name matters because design discussions should focus on factory/binding/recycling contracts, not Target/Adaptee mapping.

### 5. Production bug: DiffUtil does not update a changed row, but `submitList()` was called. What is likely wrong?
The old list or item objects were probably mutated in place, so DiffUtil compared two references that already contained the new values. DiffUtil requires stable old/new snapshots during the background diff. `areItemsTheSame()` should compare durable identity, while `areContentsTheSame()` should compare visible content. Use immutable item data classes and submit a new list instance.

### 6. Why does sharing a `RecycledViewPool` help nested horizontal lists?
Nested carousels often contain the same row view types across many parent rows. Without a shared pool, each inner RecyclerView inflates its own holders, causing repeated `onCreateViewHolder()` work during scroll. A shared `RecycledViewPool` lets holders of the same view type move across carousels, though every pooled holder still requires rebind. This only helps when view types and layouts are compatible.

### 7. When would you disable RecyclerView change animations?
Default change animations can cause blinking, extra pre/post layout work, and jank for frequently updating rows such as timers, progress, or live prices. If payload binds already update small subviews, change animations may add cost without user value. Disable change animations or customize `ItemAnimator` after measuring. The caveat is that removing animation can reduce visual continuity for true inserts/removes.

### 8. Why is Data Binding discouraged for many new screens while View Binding is still fine?
View Binding only generates typed references to views, so it has small conceptual and build overhead. Data Binding adds an expression language, BindingAdapters, observable invalidation, and code generation/processing that can produce opaque errors and encourage logic in XML. It remains useful in legacy architectures built around it, but Compose or View Binding is usually clearer for new work. The trade-off is developer velocity versus build/debug complexity.

### 9. Production security incident: a WebView screen allowed account takeover. What do you inspect first?
Inspect origin allowlisting, `javaScriptEnabled`, `addJavascriptInterface`, file/content URL access, mixed content, and whether untrusted pages can call native bridge methods. WebView is not just a View; it is a browser engine with app privileges at the bridge boundary. Prefer `WebViewAssetLoader` for local assets and expose the smallest possible JS interface only to trusted origins. Enable Safe Browsing and debug only in debug builds.

### 10. Why can Compose inside RecyclerView be slower than a Compose `LazyColumn`?
ComposeView in a holder creates an interop boundary: RecyclerView still measures/recycles Views while Compose manages composition/state inside each holder. Disposal strategy, composition reuse, and saved state must match holder lifecycle, or you get churn or leaks. `LazyColumn` lets Compose own the whole lazy layout and slot reuse model. Use Compose-in-RecyclerView as a migration step, not automatically as the final architecture.

### 11. Production bug: a custom View loses state after rotation even though `onSaveInstanceState()` is implemented. Why?
View hierarchy state is mapped by view ID. If the custom View has no stable `android:id`, Android cannot associate the saved parcel with the recreated instance. Also ensure custom `BaseSavedState` wraps and restores `superState`, otherwise parent View state is lost. Finally, avoid saving large data in view state; save IDs and reload durable data.

### 12. Why is Lottie not always better than AnimatedVectorDrawable or Compose animation?
Lottie parses JSON into a composition of layers, paths, keyframes, masks, and sometimes images, then renders frames through Canvas. For rich designer illustrations that is valuable, but for simple icon morphs or alpha/translation it adds parsing, memory, and per-frame vector cost. AnimatedVectorDrawable is resource-native for small vector transitions, while Compose/View property animations are cheaper for simple UI state. The senior decision is asset complexity versus runtime budget.

## ✅ Best practices checklist

- [ ] [Hard rule] Do not allocate objects in hot `onDraw()` or `onBindViewHolder()` paths.
- [ ] [Hard rule] Use `requestLayout()` only when size/position can change; use `invalidate()` for redraw-only changes.
- [ ] [Hard rule] Recycle every `TypedArray` from `obtainStyledAttributes()` in a `finally` block or equivalent.
- [ ] [Hard rule] Give custom stateful Views stable IDs so hierarchy state can restore.
- [ ] [Hard rule] Clear Fragment View Binding references in `onDestroyView()`.
- [ ] [Hard rule] Do not put `RecyclerView` inside `ScrollView`; use RecyclerView as the scrolling container or `ConcatAdapter`.
- [ ] [Hard rule] Submit immutable list snapshots to `ListAdapter`/`AsyncListDiffer`; never mutate submitted lists in place.
- [ ] [Hard rule] Make `onBindViewHolder()` idempotent and reset all recycled view state.
- [ ] [Hard rule] Use stable IDs only when IDs are globally unique and stable for the item lifetime.
- [ ] [Hard rule] Harden WebView: allowlist origins, avoid unsafe JS bridges, prefer `WebViewAssetLoader`, and enable debugging only in debug builds.
- [ ] [Judgement call] Share `RecycledViewPool`s for nested carousels when view types align.
- [ ] [Judgement call] Prefer View Binding or Compose for new UI; keep Data Binding only where legacy architecture justifies it.
- [ ] [Judgement call] Maintain existing Epoxy screens when stable; prefer Compose lazy lists for new Compose-first screens.
- [ ] [Judgement call] Use Lottie for rich designer motion after asset review; prefer AnimatedVectorDrawable or Compose animation for simple motion.
- [ ] [Judgement call] Use Compose/View interop as a staged migration boundary with explicit disposal and theming rules.

**Next:** [09 · App Architecture & Modularization →](09-architecture-and-modularization.md)

