# 11 · Data & Persistence

> Persistence is where five Android forces collide: the process can die at any moment, the UI thread cannot block, the sandbox decides who owns the bytes, storage can be reclaimed under you, and every byte you write becomes a schema you must migrate for years. Every API in this chapter is a different answer to "which of those five do I optimise for?"

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) · [Precise definitions](#precise-definitions) · [Choosing storage](#choosing-storage) · [`SharedPreferences`](#sharedpreferences-) · [DataStore](#datastore-) · [Room architecture](#room-architecture) · [`InvalidationTracker`](#rooms-invalidationtracker) · [Entities & relations](#entities--relations) · [DAO patterns](#dao-patterns) · [Room migrations](#room-migrations) · [Room threading & performance](#room-threading--performance) · [Encrypted storage](#encrypted-storage-) · [Paging 3](#paging-3) · [Files & storage](#files--storage) · [Firestore & cloud data](#firestore--cloud-data) · [Offline-first & sync](#offline-first--sync) · [SQLDelight](#sqldelight) · [Design patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

> **Version baseline for this chapter (August 2026).** Room **3.0.1** (`androidx.room3`) is the current stable line: KMP, KSP-only, Kotlin-only code generation, coroutine-first DAOs, and the `androidx.sqlite` `SQLiteDriver` API instead of `SupportSQLite`. Room **2.8.x** is the last 2.x line and is what the overwhelming majority of shipping apps still run, so both generation models are described below. DataStore is **1.2.1**, Paging is **3.4.2**, and `androidx.security:security-crypto` reached **1.1.0 stable on 30 July 2025 with every API already deprecated**.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Think of your app's storage options like ways to keep records in a busy restaurant:
> - **In-Memory (`ViewModel` state)** is a **waiter's scratchpad** — instant to read, wiped the moment the waiter goes home (process death).
> - **`SharedPreferences` (Legacy)** is a **single paper ledger pinned to the kitchen door** — anyone reading the first line has to wait while the whole sheet is unrolled, and when the restaurant closes for the night (`onStop`), the manager forces everyone to stand still at the door until every queued pencil mark is erased and rewritten (`QueuedWork.waitToFinish()` → ANR).
> - **DataStore** is a **locked drop-box with atomic ledger swap** — updates happen in the back office on a fresh sheet of paper that is atomically swapped into the frame (`write-to-temp-then-rename`), and observers receive a live feed (`Flow<T>`) whenever the sheet changes.
> - **Room / SQLite (WAL mode)** is a **library card catalogue with an append-only transaction log** — dozens of patrons (`SELECT` readers) can browse the shelves simultaneously while one librarian appends new entries to the Write-Ahead Log (`-wal`), and a bell (`InvalidationTracker`) rings whenever a shelf's table changes.
> - **`MediaStore` / SAF** is the **public city archive** — files placed here belong to the citizen (user), survive even if your restaurant goes out of business (app uninstall), and require explicit counter slips (`content://` URIs) to access.

If you are choosing where a piece of data belongs today, start with this 4-row compass:

| Data shape & need | Right default today | Why not the alternatives? |
|---|---|---|
| **Small settings / feature flags (< 50 keys, no partial query)** | **DataStore** (Preferences or Typed Proto/JSON) | `SharedPreferences` blocks on cold reads and lifecycle transitions; Room is overkill for a single object. |
| **Structured collection you filter, sort, join, or paginate** | **Room** (or **SQLDelight** on SQL-first / KMP teams) | DataStore rewrites the entire file on every update and has no indexes. |
| **Large binary payloads (> 1 MB images, PDFs, ML models, cache)** | **`filesDir` / `cacheDir`**, with only the path + metadata in Room | SQLite `BLOB` rows bloat page cache and hit Android's 2 MB `CursorWindow` ceiling in Room 2.x. |
| **User-owned photos, videos, exports that must survive uninstall** | **`MediaStore` / Storage Access Framework (SAF)** | App-private `filesDir` and `getExternalFilesDir()` are deleted when the user uninstalls your app. |

---

## Precise definitions

Most persistence arguments are vocabulary arguments. These are the words that decide the design.

| Term | Precise definition | Where the confusion bites |
|---|---|---|
| **Source of truth (SSoT)** | The one store whose value is *authoritative* for a given piece of data. Every other copy is derived and may be discarded without asking anyone. | An offline-first app has a **local** SSoT for reads and a **remote** SSoT for durability. Naming which is which per field — not per app — is the whole design. |
| **Cache** | A derived copy that exists purely for latency or cost, and whose loss is a performance event, not a data-loss event. | Room used as "the cache" but holding the only copy of an unsent draft is not a cache; it is an undeclared SSoT with no backup story. |
| **Durable** | The write survives process death, and after the storage layer's flush semantics, device power loss. | `SharedPreferences.apply()` gives immediate *memory visibility*, not durability. The two are separated by an unbounded amount of time. |
| **Ephemeral** | The value is expected to be gone after process death (in-memory) or after the system needs space (`cacheDir`). | `cacheDir` is ephemeral **by contract**: the platform may delete it while your app is running. |
| **Atomic** | Observers see the old state or the new state, never a torn intermediate. | DataStore achieves it with write-to-temp-then-rename at the *file* level; SQLite achieves it with a journal/WAL at the *transaction* level. They are different layers and neither implies the other. |
| **Transaction** | A set of operations with all-or-nothing commit semantics **and** an isolation guarantee against concurrent readers. | Room's `withTransaction` is a transaction. |
| **Batch** | A set of operations submitted together for throughput. Rollback and isolation are *not* implied. | A Firestore `WriteBatch` is atomic; an OkHttp "batch upload" of 100 rows usually is not. Do not assume "batch" means "transaction" — check the specific API. |
| **Idempotent** | Repeating the operation produces the same externally visible result as performing it once. | The property that makes `WorkManager` retries safe. It must be designed in (operation IDs), not hoped for. |
| **Corruption** | Bytes exist but cannot be parsed, or violate an integrity/schema invariant. | It needs a *separate* failure path from "missing" and from "wrong key". DataStore models it as `CorruptionException`; SQLite as `SQLITE_CORRUPT`; SQLCipher's "wrong passphrase" looks like corruption and is not. |
| **Table-granular invalidation** | An observation signal that says "something in table X changed", not "row 42 changed". | Room's model. It is why a `Flow<List<T>>` re-emits for edits your query does not select. |

---

## Choosing storage

🟢 **Do this:** choose by data shape, ownership, and query pattern — not by what the last project used.

### 1 · In one line
Pick the smallest store that provides the durability, concurrency, observability, and query semantics you actually need, because every capability you take on becomes a migration you must maintain.

### 2 · The problem it solves
There is no single Android storage API because the constraints genuinely differ. A boolean flag read during `Application.onCreate()` cannot afford a SQLite open. A 40,000-row message table cannot live in a single protobuf that is rewritten on every insert. A user's exported PDF must survive uninstall and be visible in Files; your HTTP cache must not. Before the decision table existed as a habit, teams defaulted to `SharedPreferences` for everything small and Room for everything else, and both defaults produced production incidents: startup disk reads on the main thread at one end, and 2 MB rows that would not fit in a `CursorWindow` at the other.

### 3 · Why it was designed this way
Four constraints force the split:

- **Process lifecycle.** Memory is not storage. Anything not written before `onStop` may not exist after the user returns.
- **Frame deadline.** 16.6 ms at 60 Hz, 8.3 ms at 120 Hz. A cold SQLite open plus a schema check does not fit, so the API must be asynchronous or must be moved off the critical path.
- **Ownership and the sandbox.** App-private bytes are protected by a Linux UID. User-owned media and documents are mediated by a `ContentProvider` and by the user, because the user must be able to keep the file after uninstalling your app.
- **Cost.** Cloud stores bill per read. That single fact reshapes the data model more than any Android API does.

### 4 · 🏗️ How it works internally
The decision reduces to five orthogonal questions. Answer them in order; the first "no" usually eliminates half the options.

| Question | If yes → | If no → |
|---|---|---|
| Does another process or the user need to see these bytes? | `MediaStore`, SAF, `FileProvider` | app-private storage |
| Do I need to query a *subset* by predicate, join, sort, or full-text? | Room / SQLite | key-value or a file |
| Is the working set bigger than what I can rewrite on every edit? | Room / files | DataStore |
| Must a multi-key update be all-or-nothing? | Room transaction, or one DataStore object | not `SharedPreferences` |
| Is loss acceptable? | `cacheDir` | `filesDir` / database + backup rules |

**The decision table:**

| Storage | Best for | Practical size | Shape | Concurrency model | Encryption story | Query capability | Avoid when |
|---|---|---|---|---|---|---|---|
| `SharedPreferences` 🔵 | Legacy primitive flags you inherited | KB | XML key/value | Process-local `HashMap`; multi-process 🔴 broken | none built in | by key only | Anything new |
| Preferences DataStore 🟢 | Small async settings | KB → low MB | typed keys, no schema | single-writer coroutine actor | wrap with Tink yourself | by key only | Joins, FTS, large lists |
| Typed (Proto/JSON) DataStore 🟢 | A settings *object* with schema evolution | KB → low MB | one immutable value | transactional `updateData` | encrypt inside the `Serializer` | whole-object only | Partial updates of large collections |
| Room / SQLite 🟢 | Local source of truth | MB → GB | relational tables | one writer, many readers (WAL) | SQLCipher | SQL, indices, FTS, paging | Large blobs, single booleans |
| Files (`filesDir`) | Exports, models, snapshots you own | any | opaque bytes | you coordinate | Tink / `EncryptedFile` 🔴 | filename + metadata only | You need predicates |
| `cacheDir` | Re-creatable bytes | any | opaque bytes | you coordinate | rarely worth it | filename only | The data is irreplaceable |
| `MediaStore` | User photos, video, audio, downloads | MB → GB | provider row + bytes | platform provider | platform FBE | by column | App-internal data |
| SAF | Documents the user chose | any | provider URIs | provider-defined | provider-defined | none | You need enumeration or bulk access |
| Cloud (Firestore/…) | Cross-device, multi-user | any | provider-specific | server-side | TLS + rules | provider model | You have no offline plan or no cost model |

### 5 · Example
```kotlin
// The one abstraction worth having: call sites express intent, not storage.
// This is what makes "we picked wrong" a one-module change instead of a rewrite.
interface SettingsStore {
    val theme: Flow<Theme>
    suspend fun setTheme(theme: Theme)
}

// ❌ WRONG: the storage decision has leaked into the domain.
//    Every caller now knows there is a DataStore, knows the key name,
//    and any migration to Room touches every call site.
class BadViewModel(private val dataStore: DataStore<Preferences>) {
    val theme = dataStore.data.map { Theme.valueOf(it[stringPreferencesKey("theme")] ?: "System") }
}

// ✅ RIGHT: one owner per store, exposed as a domain contract.
class DataStoreSettings(private val store: DataStore<UserSettings>) : SettingsStore {
    override val theme: Flow<Theme> = store.data.map { it.theme }.distinctUntilChanged()
    override suspend fun setTheme(theme: Theme) = store.updateData { it.copy(theme = theme) }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Storing file bytes in SQLite is the single most common sizing mistake.** Store the bytes on disk and the path/URI plus metadata in the row. In Room 2.x the framework `Cursor` path also enforces a hard **2 MB `CursorWindow`**, so a wide row of blobs throws at read time, not at write time.
- **`cacheDir` is not "slower `filesDir`".** The platform deletes it under storage pressure, with no notification and no ordering guarantee relative to your reads.
- **Sandbox privacy is not cryptography.** A rooted device, a full backup, or a debuggable build all bypass UID isolation. Choose encryption for a stated threat model, not for reassurance.
- **"It's just one boolean" is how `SharedPreferences` files reach 300 KB.** The unit of work is the whole file, not the key.
- **Every store you add is a migration surface.** Two stores means two schema histories, two corruption paths, and two backup decisions.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The newest API replaces the older ones." | DataStore replaced `SharedPreferences`. Nothing replaced Room, `MediaStore`, or files — they answer different questions. |
| "Room is the safe default, it scales down fine." | A `RoomDatabase` open costs a file open, a journal/WAL setup, and an identity-hash check against `room_master_table`. For three booleans that is pure startup cost. |
| "DataStore is a database." | It is one file holding one value, rewritten in full on every update. There is no partial write and no index. |
| "If it's in the app sandbox, it's private." | Private from *other apps*. Not from backup, not from `adb` on a debuggable build, not from a rooted device. |
| "We'll decide storage later, the repository hides it." | The repository hides the *API*. It cannot hide a schema you already shipped to users. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Explicit decision table | Kills the "Room for everything" default and its startup cost | Requires knowing the data shape before the first sprint |
| Ownership-driven APIs | Matches the platform's privacy model, so Play review is predictable | More provider/URI code than a raw `File` |
| Small store for small data | Startup stays cheap; no schema to migrate | Two stores means two backup/corruption/migration stories |
| Interface at the boundary | A wrong choice becomes a contained rewrite | One more indirection to read through |

### 9 · 🎯 When to use / avoid
| Situation | Choose | Instead of |
|---|---|---|
| < ~50 typed settings, read as a stream | typed DataStore | Room (open cost), `SharedPreferences` (main-thread risk) |
| Anything you filter, sort, join, or page | Room | a big JSON file you re-parse |
| Bytes the user should keep after uninstall | `MediaStore` / SAF | `getExternalFilesDir()`, which is deleted on uninstall |
| A 30 MB downloaded ML model | `filesDir` + a Room/DataStore row for version + checksum | a BLOB column |
| Data that must exist on the user's other device | cloud + a local mirror | local-only with a "we'll sync later" ticket |

### 10 · 🔍 How to observe it
- `StrictMode.ThreadPolicy.Builder().detectDiskReads().detectDiskWrites().penaltyDeath()` in debug builds turns every accidental main-thread store access into a reproducible crash instead of a field ANR.
- Perfetto with the `disk` and `binder` categories shows *which* store is on the critical path during startup, and for how long.
- Android Studio's **App Inspection → Database Inspector** for live Room contents and ad-hoc queries; **Device Explorer** for `shared_prefs/`, `files/`, `databases/`, and `cache/` sizes.
- `adb shell dumpsys diskstats` and Settings → Apps → Storage for the totals users actually see.

### 11 · 📚 References
- Data and file storage overview: <https://developer.android.com/training/data-storage>
- App-specific storage: <https://developer.android.com/training/data-storage/app-specific>
- Data layer / source of truth: <https://developer.android.com/topic/architecture/data-layer/offline-first>
- ANR vitals (why main-thread I/O matters): <https://developer.android.com/topic/performance/vitals/anr>
- `StrictMode`: <https://developer.android.com/reference/android/os/StrictMode>

---

## `SharedPreferences` 🔵

🔵 **Legacy:** keep it working where it already exists; never choose it for new data. Understanding *why* it fails is still required — it is the single most common source of the "we ANR on backgrounding" bug.

### 1 · In one line
`SharedPreferences` is a whole-file XML document parsed into a process-local `HashMap`, whose `apply()` looks asynchronous but is joined at lifecycle transitions by `QueuedWork.waitToFinish()` — which is a genuine, still-shipping ANR source.

### 2 · The problem it solves
In 2008 the alternatives were "write your own file format" or "open a SQLite database for a checkbox". `SharedPreferences` gave a durable typed key-value map with a two-line API and no schema ceremony, at a time when there were no coroutines, no `Flow`, no `ViewModel`, no StrictMode, and no 16 ms frame budget in anyone's head. It is not a bad design for 2008; it is a design whose assumptions all expired.

### 3 · Why it was designed this way
The whole API follows from one decision: **make reads look like map lookups**. That forces the entire file into memory, which forces a full parse on first access, which forces the write to be a full serialise-and-replace. Once reads are synchronous, writes must offer a synchronous option too (`commit()`), and once `apply()` exists to hide the write latency, the platform needs *somewhere* to guarantee the write actually lands before the process can be killed — which is exactly what `QueuedWork` is, and exactly why it blocks.

### 4 · 🏗️ How it works internally
**Load.** `Context.getSharedPreferences(name, mode)` returns a per-process, per-name cached `SharedPreferencesImpl`. Construction kicks off `startLoadFromDisk()` on a background thread, but every getter calls `awaitLoadedLocked()`, which blocks on the instance monitor until the parse completes. So the *first* `getBoolean` on a cold instance is a disk read plus an XML pull-parse on the calling thread — and if that call happens in `Application.onCreate()` or a `ContentProvider` initialiser, it is on the main thread during startup.

**Write path.**

```text
edit()            → EditorImpl (an in-memory diff: mModified + mClear)
  ↓
commitToMemory()  → applies the diff to mMap, bumps memoryStateGeneration,
                    and returns a MemoryCommitResult carrying a CountDownLatch
  ↓  apply()                                   ↓  commit()
QueuedWork.addFinisher(awaitCommit)         enqueueDiskWrite(mcr, null)
QueuedWork.queue(writeToDiskRunnable)       → runs writeToFile on the CALLING thread
  ↓                                            ↓
returns immediately                          blocks, returns Boolean
```

**The ANR.** `ActivityThread` calls `QueuedWork.waitToFinish()` on the main thread while handling `pauseActivity`, `stopActivity`, `stopService`, and `serviceArgs`. That call drains every pending `apply()` write. On a device with slow or busy flash, or with a preference file that has grown to hundreds of kilobytes, this is unbounded main-thread work at exactly the moment the user is leaving your screen. The stack signature in an ANR trace is `android.app.QueuedWork.waitToFinish` above `SharedPreferencesImpl$EditorImpl$...`.

**Durability.** `writeToFile` does not rewrite in place. It renames the existing file to `<name>.xml.bak`, writes the new document, `fsync`s, then deletes the backup. On the next load, an existing `.bak` file means the previous write was interrupted, and it is restored. That is a real crash-consistency mechanism — the file is either old or new, not torn.

**What it does not have.** No schema, no type registry (`getString` on a key written as an `Int` throws `ClassCastException` at runtime), no error channel from `apply()`, no observation primitive other than `OnSharedPreferenceChangeListener` (which delivers on the thread that performed the write and holds a strong reference you must unregister), and no working multi-process mode — `MODE_MULTI_PROCESS` has been deprecated since API 23 because each process holds its own `mMap` and the reload is racy by construction.

### 5 · Example
```kotlin
// ❌ BROKEN in four distinct ways.
class LegacyFlags(context: Context) {
    // 1. Constructed on the main thread during startup → first getter blocks
    //    on the XML parse of the whole file.
    private val prefs = context.getSharedPreferences("legacy_flags", Context.MODE_PRIVATE)

    fun markSeen() {
        // 2. commit() performs the disk write on the calling thread and blocks.
        prefs.edit().putBoolean("onboarding_seen", true).commit()
    }

    fun markSeenAsync() {
        // 3. apply() returns fast, but the write is registered with QueuedWork
        //    and will be joined on the main thread at the next pause/stop.
        prefs.edit().putBoolean("onboarding_seen", true).apply()
    }

    // 4. No type safety: if anything ever wrote "onboarding_seen" as an Int,
    //    this throws ClassCastException at runtime, in production, on read.
    fun seen(): Boolean = prefs.getBoolean("onboarding_seen", false)
}

// ✅ The only two legitimate shapes in 2026.

// (a) Migrate. SharedPreferencesMigration reads the legacy file exactly once,
//     copies the keys into DataStore, then deletes the XML file.
val Context.settings: DataStore<Preferences> by preferencesDataStore(
    name = "settings",
    produceMigrations = { ctx -> listOf(SharedPreferencesMigration(ctx, "legacy_flags")) },
)

// (b) If a third-party SDK forces SharedPreferences on you, at least keep the
//     load off the main thread and off the startup critical path.
class BridgedFlags(private val context: Context, scope: CoroutineScope) {
    private val prefs: Deferred<SharedPreferences> = scope.async(Dispatchers.IO, CoroutineStart.LAZY) {
        context.getSharedPreferences("legacy_flags", Context.MODE_PRIVATE)
            .also { it.getBoolean("onboarding_seen", false) } // force the parse here, on IO
    }

    suspend fun seen(): Boolean = prefs.await().getBoolean("onboarding_seen", false)
}
```

### 6 · ⚠️ Caveats & gotchas
- **`apply()` is not "fire and forget".** It is "fire, and be joined by the main thread the next time an Activity pauses or a Service stops". This is the mechanism behind a large share of "ANR in `onPause`" reports that have no application frames in the trace.
- **First access is a hidden startup cost.** Any library that touches preferences in its `androidx.startup` initialiser or `ContentProvider` moves the parse into cold start.
- **`commit()` on the main thread is unconditional main-thread I/O.** There is no fast path.
- **`getAll()` returns the live internal map's contents and is not safe to mutate**; more importantly it forces you to hand-check every value type.
- **`OnSharedPreferenceChangeListener` is held weakly by nothing.** `SharedPreferencesImpl` keeps a `WeakHashMap`, so a listener with no other strong reference is silently collected and your callback simply stops firing. Keep a field reference *and* unregister.
- **Multi-process is broken, not slow.** Two processes each cache the file; writes in one are not visible in the other in any defined way.
- **File size compounds.** Every `apply()` rewrites the entire document, so a 200 KB preferences file costs 200 KB of write amplification per boolean toggle.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`apply()` cannot cause an ANR." | It defers the write to `QueuedWork`, which the main thread drains in `ActivityThread`'s pause/stop handling. The ANR is real and is reported against your app. |
| "`commit()` is safe because it returns a `Boolean`." | The `Boolean` is the whole problem — it can only be produced by blocking on the disk write. |
| "Writing one key writes one key." | The unit of persistence is the entire XML document. |
| "It's thread-safe, so it's concurrency-safe." | `SharedPreferencesImpl` is internally synchronised, but two `Editor` instances built from the same snapshot still lose updates: last `commitToMemory()` wins per key. There is no read-modify-write transaction. |
| "`MODE_MULTI_PROCESS` makes it work across processes." | It has been deprecated since API 23 precisely because it does not. |
| "Migrating is risky; the file works." | `SharedPreferencesMigration` is a first-party, one-shot, tested path that deletes the XML afterwards. Staying is the riskier option. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| API size | Two lines to read or write; no dependency, no codegen | No schema, no types across versions, no error channel |
| Read latency | Post-load reads are `HashMap` lookups — genuinely fast | The *first* read is a blocking parse of the whole file |
| Durability | Real crash-consistency via the `.bak` rename dance | `apply()` durability is unbounded in time and joined on the main thread |
| Write cost | Fine for a handful of keys | O(file) per key change; write amplification grows silently |
| Concurrency | Internally synchronised | Lost updates between editors; multi-process 🔴 broken |
| Observation | `OnSharedPreferenceChangeListener` exists | Weakly held, no `Flow`, delivered on the writer's thread |

### 9 · 🎯 When to use / avoid
| Use it when | Avoid — use instead |
|---|---|
| A third-party SDK owns the file and you only read it | New app settings → **Preferences DataStore** |
| You are writing the migration *away* from it | A settings object with evolution → **typed/Proto DataStore** |
| A single value must be readable in Direct Boot before first unlock, via `createDeviceProtectedStorageContext()` | Secrets → **Tink + Keystore** (§[Encrypted storage](#encrypted-storage-)) |
| — | Anything queried, listed, or joined → **Room** |
| — | Cross-process state → a `ContentProvider` or `MultiProcessDataStore` |

### 10 · 🔍 How to observe it
- Search ANR traces for `QueuedWork.waitToFinish` — its presence in a main-thread stack is a direct diagnosis, not a hint.
- `StrictMode` `detectDiskReads()`/`detectDiskWrites()` with `penaltyLog()` names the exact call site during development.
- `adb shell run-as <pkg> ls -l shared_prefs/` shows file sizes; anything above a few KB is a write-amplification problem.
- Perfetto: the parse appears as a long `open`/`read` slice on the main thread during startup.

### 11 · 📚 References
- `SharedPreferences`: <https://developer.android.com/reference/android/content/SharedPreferences>
- DataStore (including the migration path): <https://developer.android.com/topic/libraries/architecture/datastore>
- ANR guidance: <https://developer.android.com/topic/performance/vitals/anr>
- `StrictMode`: <https://developer.android.com/reference/android/os/StrictMode>

---
## DataStore 🟢

🟢 **Do this:** the default for app-owned settings and any small typed snapshot that does not need SQL.

### 1 · In one line
DataStore is a single-writer, coroutine-native file store that turns "read a setting" into a `Flow` and "change a setting" into a serialised read-modify-write transaction, with atomic replacement and an explicit corruption path.

### 2 · The problem it solves
It exists to fix `SharedPreferences` point by point, and the mapping is exact:

| `SharedPreferences` failure | DataStore's answer |
|---|---|
| Blocking first read on the calling thread | `data: Flow<T>` — collection is a suspending, cancellable operation |
| `apply()` joined by `QueuedWork` on the main thread | writes complete in a coroutine; nothing joins the main thread |
| Lost updates between two `Editor`s | `updateData` serialises transforms through one actor |
| Torn file on crash | write to a temp file, `fsync`, then rename |
| Unparseable file → `ClassCastException` or silent empty map | `CorruptionException` → a `CorruptionHandler` you chose |
| No migration story | `DataMigration` / `SharedPreferencesMigration` run before the first read |
| Multi-process "supported" but broken | single-process by default; `MultiProcessDataStore` is a deliberate opt-in |

### 3 · Why it was designed this way
The core decision is **one writer, one file, one immutable value**. That is what makes `updateData` a real transaction without needing locks at the call site, and it is also the source of every DataStore limitation. Because the value is whole, there is no partial write — so DataStore cannot be a database, and Google says so explicitly. Because there is exactly one writer, the "multiple instances for the same file" case cannot be made correct, so it is an exception rather than a silent race. Because the value is immutable, `updateData`'s transform can be re-run safely, which is what allows the actor to serialise conflicting transforms instead of rejecting them.

### 4 · 🏗️ How it works internally
**The actor.** `SingleProcessDataStore` owns a message queue (`SimpleActor`) processing two message types: `Read` and `Update`. Both run one at a time. `data` is backed by a `MutableStateFlow<State<T>>` that moves `UnInitialized → Data(value, hashCode, version)` (or `ReadException`). Collectors of `data` receive the current value on subscription and every subsequent successful write — errors from reads are re-thrown into the collector, which is why `data` needs a `catch` operator if you want a fallback rather than a crashing UI.

**The write.** `updateData { old -> new }`:
1. Take the actor's turn (this is the transaction boundary).
2. Ensure the current value is loaded — read the file and call `Serializer.readFrom`.
3. Run your transform against the latest value.
4. If the result `==` the current value, return without touching disk.
5. Otherwise `Serializer.writeTo` into a scratch file next to the target, flush the stream's `FileDescriptor` (`fd.sync()`), then `renameTo` the real path. On POSIX, rename within a directory is atomic, so a crash leaves the old file or the new file — never half of either.
6. Publish the new value into the state flow; every collector of `data` sees it.

**Instance uniqueness.** DataStore keeps a process-wide set of active file paths. A second active instance for the same file throws `IllegalStateException` on read or update, with a message naming the file. This is not a lint suggestion — it is the documented rule ("Never create more than one instance of `DataStore` for a given file in the same process"), and it is why the `by preferencesDataStore(...)`/`by dataStore(...)` property delegates exist: they bind the instance to the `Context` receiver so you get one per process by construction.

**Preferences vs typed.**

| | Preferences DataStore | Typed (Proto / kotlinx.serialization) DataStore |
|---|---|---|
| Value type | `Preferences` — a typed-key map | your own immutable class |
| Wire format | a protobuf defined by the library (`PreferencesProto`) | whatever your `Serializer` writes |
| Keys | `booleanPreferencesKey("x")`, `stringPreferencesKey`, `stringSetPreferencesKey`, … | field names in your schema |
| Type safety | per key, at the call site; nothing prevents two modules disagreeing about `"x"` | whole-object, checked by the compiler |
| Schema evolution | you handle absent keys manually | protobuf field rules, or `@Serializable` defaults + `ignoreUnknownKeys` |
| Default value | supplied at each read | `Serializer.defaultValue`, in one place |

**Migrations.** `DataMigration<T>` has `shouldMigrate(currentData)`, `migrate(currentData)`, and `cleanUp()`. They run as initialisation tasks *before* the first value is emitted, inside the actor, so a collector never observes the pre-migration value. `SharedPreferencesMigration` is the prebuilt one: it reads the named XML file, hands you the keys, and deletes the file in `cleanUp()`.

**Corruption.** If `Serializer.readFrom` throws `CorruptionException`, the configured handler runs. `ReplaceFileCorruptionHandler { produceNewData(it) }` writes a replacement value and continues. Any *other* exception from `readFrom` propagates to the caller — so wrapping your parse failures in `CorruptionException` is what activates the recovery path at all.

**Multi-process.** `MultiProcessDataStoreFactory.create(...)` uses file locking plus a shared version file so that cross-process writers serialise. It gives eventual consistency across processes, not a distributed transaction, and mixing it with a single-process store on the same file is explicitly unsupported.

### 5 · Example
```kotlin
@Serializable
data class UserSettings(
    val theme: Theme = Theme.System,
    val dailyDigestHourUtc: Int? = null,
    val mutedThreadIds: Set<String> = emptySet(),
)

enum class Theme { Light, Dark, System }

object UserSettingsSerializer : Serializer<UserSettings> {
    override val defaultValue = UserSettings()

    // ignoreUnknownKeys is what makes a downgrade (or a staged rollout that
    // rolls back) survivable: an older build must tolerate newer fields.
    private val json = Json { ignoreUnknownKeys = true; encodeDefaults = true }

    override suspend fun readFrom(input: InputStream): UserSettings =
        try {
            json.decodeFromString(UserSettings.serializer(), input.readBytes().decodeToString())
        } catch (e: SerializationException) {
            // Wrapping in CorruptionException is REQUIRED for the
            // CorruptionHandler below to ever run. Any other exception escapes.
            throw CorruptionException("user_settings.json is unreadable", e)
        }

    override suspend fun writeTo(t: UserSettings, output: OutputStream) {
        output.write(json.encodeToString(UserSettings.serializer(), t).encodeToByteArray())
    }
}

// ONE instance per file per process. The property delegate enforces it.
val Context.userSettings: DataStore<UserSettings> by dataStore(
    fileName = "user_settings.json",
    serializer = UserSettingsSerializer,
    corruptionHandler = ReplaceFileCorruptionHandler { UserSettings() },
    produceMigrations = { ctx -> listOf(LegacyPrefsMigration(ctx)) },
)

class SettingsRepository(private val store: DataStore<UserSettings>) {
    // ❌ store.data alone will CRASH the collector on an IOException.
    // ✅ catch IOException (recoverable read failure) but let programming
    //    errors through, so they are not silently swallowed.
    val settings: Flow<UserSettings> = store.data
        .catch { e -> if (e is IOException) emit(UserSettings()) else throw e }
        .distinctUntilChanged()

    // updateData is the transaction. Read-modify-write inside the lambda is safe;
    // reading store.data.first() and then calling updateData is NOT — that is a
    // lost-update race with any concurrent writer.
    suspend fun mute(threadId: String) =
        store.updateData { it.copy(mutedThreadIds = it.mutedThreadIds + threadId) }
}
```

### 6 · ⚠️ Caveats & gotchas
- **A second instance for the same file throws.** This bites hardest with a DI graph that provides `DataStore` unscoped, and in instrumented tests that construct a store per test method against the same filename. Scope it as a singleton; give each test a unique file.
- **`data` is a cold `Flow` that can throw.** An `IOException` from the underlying read is delivered to the collector. Without `catch`, a transient read failure crashes the collecting scope.
- **The whole value is rewritten on every update.** A `Set<String>` of 50,000 IDs means serialising 50,000 IDs to mute one thread. That is the boundary where you move to Room.
- **`updateData` runs your transform inside the lock — keep it pure.** Network calls, database reads, or another `updateData` on the same store from inside the transform will stall or deadlock the actor.
- **The type must be genuinely immutable.** A `data class` holding a `MutableList` breaks DataStore's equality-based "no change, no write" optimisation *and* lets a collector mutate a value another collector is reading.
- **`runBlocking { store.data.first() }` is a legacy bridge, not a read API.** It reintroduces exactly the main-thread block DataStore was built to remove.
- **Encryption is not included.** Atomicity and confidentiality are separate concerns; see §[Encrypted storage](#encrypted-storage-).

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Preferences DataStore is type-safe." | Individual keys are typed; there is no schema. Two modules can still disagree about what `"theme"` means. Only the typed/Proto flavour gives you a compiler-checked shape. |
| "DataStore replaces Room." | No indices, no predicates, no joins, no partial update, no paging. It replaces `SharedPreferences`. |
| "Reading `data.first()` then writing is fine." | That is a check-then-act race. The transactional API is `updateData`. |
| "Proto means Protocol Buffers are mandatory." | The typed flavour needs a `Serializer<T>`; protobuf, kotlinx.serialization JSON, or anything else works. Protobuf is *recommended* mainly because it makes immutability and schema evolution the default. |
| "Atomic write means my data is safe from corruption." | Atomic replacement protects against *torn* files. It does not protect against a serializer that writes a value it cannot read back — that is what `CorruptionHandler` and serializer round-trip tests are for. |
| "Multi-process DataStore is just a config flag." | It is a different implementation with different consistency guarantees, and mixing the two on one file is unsupported. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Threading | Coroutine-native; nothing to accidentally call on the main thread | Legacy synchronous callers need an explicit `runBlocking` bridge |
| Consistency | `updateData` is a real serialised transaction | Serialisation is whole-value: cost is O(value) per write |
| Failure handling | Explicit `CorruptionException` + handler | A serializer bug corrupts the entire file, not one key |
| Observation | `Flow` out of the box, with change-suppression via value equality | `data` can throw into the collector |
| Build cost | Preferences flavour is dependency-only | Proto flavour adds the protobuf Gradle plugin and codegen to the build |
| Scale | Perfect up to a few hundred KB | Wrong past that; there is no partial read or write |

### 9 · 🎯 When to use / avoid
| Use DataStore when | Avoid — use instead |
|---|---|
| App settings, feature-flag overrides, onboarding state, last-sync cursor | Lists you filter or sort → **Room** |
| A typed settings object you will evolve for years → typed/Proto flavour | Data larger than you can rewrite per edit → **Room** or **files** |
| Migrating off `SharedPreferences` → `SharedPreferencesMigration` | Secrets → **Tink + Keystore**, then store the ciphertext here |
| A value that must be observed as state by the UI | Bytes you stream (images, models) → **files** |
| Deliberate cross-process settings → `MultiProcessDataStoreFactory` | Anything needing IPC-grade consistency → a `ContentProvider` |

### 10 · 🔍 How to observe it
- `adb shell run-as <pkg> ls -l files/datastore/` — the real files, and the temp file if a write was interrupted.
- Unit-test the `Serializer` directly: round-trip, then feed it truncated and garbage bytes and assert a `CorruptionException`.
- Instrument the migration with a *real* captured `shared_prefs/*.xml` from a production build, not a synthetic one.
- Log `store.data` emissions in debug builds; an emission storm means your value type's `equals` is not doing what you think.

### 11 · 📚 References
- DataStore guide (including the "use DataStore correctly" rules): <https://developer.android.com/topic/libraries/architecture/datastore>
- `DataStore` API: <https://developer.android.com/reference/kotlin/androidx/datastore/core/DataStore>
- `MultiProcessDataStoreFactory`: <https://developer.android.com/reference/kotlin/androidx/datastore/core/MultiProcessDataStoreFactory>
- DataStore release notes: <https://developer.android.com/jetpack/androidx/releases/datastore>

---

## Room architecture

🟢 **Canonical:** the default relational store for Android-first offline data.

### 1 · In one line
Room is a compile-time SQL verifier and code generator over SQLite: it removes the cursor/statement boilerplate of `SQLiteOpenHelper` without hiding the SQL, because the SQL is where the performance lives.

### 2 · The problem it solves
`SQLiteOpenHelper` gives you a database and nothing else. Every DAO written against it repeats the same four hazards: a query string that is only validated when a user runs it; `cursor.getString(cursor.getColumnIndex("title"))` where a typo returns `-1` and then throws; version bumps in `onUpgrade` with hand-rolled `ALTER TABLE` and no test; and manual `ContentObserver` plumbing so the UI knows something changed. Every one of these is a *runtime* failure of something a compiler could have known.

Room's premise: annotate the SQL, verify it at build time against the schema you declared, and generate the binding and mapping code that nobody enjoys writing.

### 3 · Why it was designed this way
Three trade-offs define Room, and each one is a deliberate refusal:

- **It refuses to hide SQL.** A classic ORM generates queries from object graphs. On a device where a missing index turns a 3 ms query into a 300 ms one, the query text is the thing you must be able to see and tune. So `@Query` takes SQL, and Room's job is to *check* it, not to write it.
- **It refuses reflection.** Reflective mappers cost startup time and defeat R8. Annotation processing produces plain Kotlin that R8 can shrink and that you can step through in the debugger.
- **It refuses to be lazy.** There is no lazy-loading proxy, so there is no "N+1 happened because you touched a getter". Every query Room issues is a query you can see in the generated source. `@Relation` (§[Entities & relations](#entities--relations)) is the one place it issues extra queries, and it is opt-in and visible.

### 4 · 🏗️ How it works internally
**Build time.** KSP reads `@Database`, `@Entity`, `@Dao`, and `@Query`. For each `@Query` it parses the SQL with a real SQLite grammar, resolves the table and column names against the entity schema, and checks that the projected columns can populate the return type. A misspelled column is a compile error; a column in the result that has no matching field is a warning you can promote to an error with `room.expandProjection`-era options and the `-Xlint`-style processor args documented in the release notes. It emits `<Database>_Impl` and `<Dao>_Impl` classes, plus (when configured) a JSON snapshot of the schema.

**Room 2.x runtime — what most shipping apps run today.**

```text
RoomDatabase
  └── SupportSQLiteOpenHelper (FrameworkSQLiteOpenHelperFactory by default)
        └── android.database.sqlite.SQLiteDatabase
DAO_Impl
  ├── EntityInsertionAdapter<T>     → binds fields into a SupportSQLiteStatement
  ├── EntityDeletionOrUpdateAdapter<T>
  ├── SharedSQLiteStatement          → cached, reusable prepared statements
  └── @Query methods                 → db.query(RoomSQLiteQuery) → Cursor
                                       column indices resolved once via
                                       CursorUtil.getColumnIndexOrThrow
```

`RoomOpenHelper` runs on first open: it compares a compile-time **identity hash** of the schema with the value stored in `room_master_table`. A mismatch with no matching `Migration` is the `IllegalStateException` every Android developer has seen — *"Room cannot verify the data integrity… you must either provide a Migration or call fallbackToDestructiveMigration"*.

**Room 3.x runtime.** `SupportSQLite` is gone. Room 3 is built on the multiplatform `androidx.sqlite` driver API: you supply a `SQLiteDriver` (`BundledSQLiteDriver` ships its own SQLite build for identical behaviour on every platform and OS version; `AndroidSQLiteDriver` uses the platform's). Generated DAOs prepare an `SQLiteStatement`, `bindText`/`bindLong`/`bindBlob` by index, `step()`, and read with `getText(i)`/`getLong(i)`. There is no `Cursor` and therefore no `CursorWindow` in the bundled path. The database class must be annotated `@ConstructedBy(...)` pointing at a `RoomDatabaseConstructor`, because platforms like iOS and Wasm have no reflective class loading to find `_Impl`.

**What changed with Room 3, precisely:** new Maven group (`androidx.room3:room3-*`) and package (`androidx.room3.*`) so it can coexist with 2.x during migration; Kotlin-only code generation; KSP only (KAPT and Java annotation processing dropped); and **DAO functions must be `suspend` or return a reactive type** — blocking DAO functions are disallowed. `Migration.migrate` now takes an `SQLiteConnection` and is a `suspend` function. Room 2.8 shipped `androidx.room:room-sqlite-wrapper` to let a SupportSQLite-dependent codebase move incrementally.

### 5 · Example
```kotlin
// ---- Room 3.x (androidx.room3) ----
@Database(entities = [NoteEntity::class, FolderEntity::class], version = 3)
@TypeConverters(InstantConverters::class)
@ConstructedBy(AppDatabaseConstructor::class)   // required: no reflection on KMP targets
abstract class AppDatabase : RoomDatabase() {
    abstract fun notes(): NotesDao
}

// Room's KSP processor generates the actual object; you declare the expect.
@Suppress("NO_ACTUAL_FOR_EXPECT")
expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase>

fun buildDatabase(context: Context): AppDatabase =
    Room.databaseBuilder<AppDatabase>(context, context.getDatabasePath("notes.db").absolutePath)
        // The bundled driver removes "works on my API level" SQLite differences.
        .setDriver(BundledSQLiteDriver())
        .addMigrations(MIGRATION_2_3)
        .build()

// In Room 3, DAO functions are suspend or return a reactive type. Never blocking.
@Dao
interface NotesDao {
    @Query("SELECT id, folder_id, title, updated_at FROM notes WHERE folder_id = :folderId ORDER BY updated_at DESC")
    fun observeSummaries(folderId: Long): Flow<List<NoteSummary>>

    @Query("SELECT COUNT(*) FROM notes WHERE folder_id = :folderId")
    suspend fun countIn(folderId: Long): Int
}

// ---- Room 2.x, for reference: the same DAO is legal without suspend ----
// @Dao interface LegacyNotesDao {
//     @Query("SELECT COUNT(*) FROM notes") fun count(): Int   // compiles in 2.x,
// }                                                           // rejected in 3.x
```
> 🟡 *`@ConstructedBy` + the `expect object` shape is the KMP idiom; on an Android-only module the constructor object is still required by Room 3. Verify the exact declaration against the current Room 3 release notes for your version.*

### 6 · ⚠️ Caveats & gotchas
- **The identity-hash crash is a schema mismatch, not corruption.** It means the compiled schema differs from the one on the device and no `Migration` covers the gap. Adding `fallbackToDestructiveMigration()` "to fix the crash" converts it into silent data loss.
- **Room 2 → Room 3 is a breaking migration, not a version bump.** New group, new package, no KAPT, no blocking DAOs, no `SupportSQLite`. Budget it as a project, and consider migrating to the `SQLiteDriver` APIs on Room 2.7+/2.8 *first*, which is what Google recommends.
- **Transitive Room versions matter.** Libraries that depend on Room (WorkManager, historically) pull in the 2.x artifact. The separate `room3` group exists specifically so this no longer forces a lockstep upgrade — but check your dependency tree before assuming you are on one line.
- **`@Database(version = N)` and the exported schema must move together.** Bumping the version without exporting the schema removes your ability to test the migration later.
- **The bundled driver adds native code to your APK.** That is the price of deterministic SQLite behaviour across OS versions; measure it against your size budget.
- **Room verifies SQL against your entities, not against the device's SQLite.** A function only present in newer SQLite compiles fine and fails at runtime on older devices — unless you use `BundledSQLiteDriver`.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Room is an ORM, so I don't need SQL." | Room deliberately does the opposite of hiding SQL. Query plans and indices decide your p95, and Room hands you both. |
| "Room uses reflection at runtime." | It generates code at build time. That is why it is R8-friendly and debuggable. |
| "Room 3 is just Room 2 with a version bump." | Different Maven group, different package, KSP-only, coroutine-only DAOs, and a completely different SQLite backend. |
| "`SupportSQLite` is the Android SQLite API." | It was Room's own abstraction over the framework `SQLiteDatabase`, created so third-party engines like SQLCipher could be substituted. Room 3 replaced it with `androidx.sqlite`. |
| "Room manages threads for me, so my queries are safe." | It *refuses* main-thread queries by default and gives you executors. Choosing the right dispatcher and transaction boundary is still your job (§[Room threading & performance](#room-threading--performance)). |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Correctness | SQL, column names, and return-type mapping all checked at compile time | The check is against your declared entities, not the device's SQLite version |
| Build time | KSP is materially faster than KAPT and incremental | Still annotation processing: a schema change invalidates DAO regeneration |
| Runtime | Generated Kotlin, zero reflection, R8-shrinkable | Adds runtime + generated code to the DEX; the bundled driver adds native libs |
| Ecosystem | First-party Paging, Flow, WorkManager, Database Inspector integration | Ties you to the Jetpack release cadence |
| Portability | Room 3 runs on Android, iOS, JVM, JS, Wasm | Getting there from 2.x is a real migration |
| Debuggability | You can read the generated `_Impl` and see every query issued | The generated code is verbose; large DAOs produce large classes |

### 9 · 🎯 When to use / avoid
| Use Room when | Avoid — use instead |
|---|---|
| You need a local relational source of truth with predicates, joins, or FTS | A handful of settings → **DataStore** |
| You want compile-time-verified SQL and generated mappers | SQL-first team, KMP from day one → **SQLDelight** (§[SQLDelight](#sqldelight)) |
| You want Paging, `Flow`, and Database Inspector to just work | Large opaque payloads → **files**, with a Room row for metadata |
| You need deterministic SQLite behaviour across OS versions → `BundledSQLiteDriver` | An embedded engine Room does not support → raw `androidx.sqlite` driver |

### 10 · 🔍 How to observe it
- **Read the generated code.** `build/generated/ksp/<variant>/kotlin/...` contains `<Dao>_Impl`. Every query Room issues is literally there. This is the fastest way to settle an argument about what Room "actually does".
- **Database Inspector** (App Inspection) attaches to the live database, lists tables including Room's own `room_master_table`, and runs ad-hoc SQL.
- `adb shell setprop log.tag.SQLiteStatements VERBOSE` on a debuggable build/emulator surfaces statement-level logging.
- The exported schema JSON in your `schemas/` directory is the authoritative record of what shipped in each version.

### 11 · 📚 References
- Save data with Room: <https://developer.android.com/training/data-storage/room>
- Room 3.0 announcement (breaking changes and rationale): <https://developer.android.com/blog/posts/modernizing-the-room>
- Room 3 release notes: <https://developer.android.com/jetpack/androidx/releases/room3>
- Room 2.x release notes: <https://developer.android.com/jetpack/androidx/releases/room>
- Room on KMP (including migrating off SupportSQLite): <https://developer.android.com/kotlin/multiplatform/room>
- `androidx.sqlite` driver APIs: <https://developer.android.com/kotlin/multiplatform/sqlite>

---

## Room's `InvalidationTracker`

🟡 **Approximate Observer:** it is a genuine subject/observer relationship, but the signal is "a table changed", never "your rows changed".

### 1 · In one line
`InvalidationTracker` implements observable queries with a temporary bookkeeping table plus SQLite `AFTER INSERT/UPDATE/DELETE` triggers on each observed table, which is why a `Flow` from Room re-emits for writes your query does not select.

### 2 · The problem it solves
SQLite has no change-notification API. Before Room, "refresh the list when the data changes" meant either polling, or routing every write through a `ContentProvider` so you could call `notifyChange` and let a `ContentObserver` fire — which forced an IPC-shaped abstraction on purely local data. Room needed a mechanism that works for *any* write path, including writes issued by a `@RawQuery`, by a migration, or by a second `RoomDatabase` instance in another process.

### 3 · Why it was designed this way
The constraint is that the notification must come from **inside SQLite**, because that is the only place that sees every write. SQLite's only in-engine hook is the TRIGGER. Triggers are per-table and per-statement; there is no efficient way to express "fire only if the changed row would match this arbitrary `SELECT`". Doing so would require Room to evaluate every observer's `WHERE` clause against every changed row — the exact per-row dependency tracking a query planner does not expose.

So Room chose the cheap, portable, always-correct-in-one-direction option: **over-notify**. A false "something changed" costs a re-query. A missed notification would be a stale UI bug that is unreproducible. Given that trade, over-emission is the right default — but it is a *default*, and the chapter's job is to tell you how to pay less for it.

### 4 · 🏗️ How it works internally
Room assigns each table an integer ID at compile time. On the first observer, the tracker sets up bookkeeping:

```sql
-- 1. A TEMP table: per-connection, dropped automatically, never in your schema.
CREATE TEMP TABLE IF NOT EXISTS room_table_modification_log (
    table_id    INTEGER PRIMARY KEY,
    invalidated INTEGER NOT NULL DEFAULT 0);

-- 2. Registering a table to observe.
INSERT OR IGNORE INTO room_table_modification_log VALUES(0, 0);

-- 3. One TEMP trigger per (table × operation) — three per observed table.
CREATE TEMP TRIGGER IF NOT EXISTS `room_table_modification_trigger_notes_UPDATE`
AFTER UPDATE ON `notes`
BEGIN
    UPDATE room_table_modification_log SET invalidated = 1
    WHERE table_id = 0 AND invalidated = 0;
END;
```

After a write (and at the end of a transaction), the tracker runs its refresh:

```sql
SELECT * FROM room_table_modification_log WHERE invalidated = 1;
```

…collects the invalidated `table_id`s, resets them to `0`, and notifies every `Observer` registered for those tables. A `Flow` query observer responds by re-executing the *entire* query and emitting the new result. When the last observer for a table goes away, the triggers are dropped (`DROP TRIGGER IF EXISTS \`room_table_modification_trigger_notes_UPDATE\``).

> ✅ The table name `room_table_modification_log`, its `table_id`/`invalidated` columns, and the trigger name pattern `room_table_modification_trigger_<table>_<INSERT|UPDATE|DELETE>` are read from the current `androidx.room3` `InvalidationTracker` source. They are **implementation details** — do not write code that depends on them; they are useful for reading `SQLiteStatements` logs and for understanding cost.

> 🌍 **Real-world analogy:** `InvalidationTracker` works like a hotel's **aisle-level mailbox flag** rather than a per-envelope tracking system. Every time a mail carrier drops *any* letter into Aisle 0 (`notes` table), a mechanical tripwire (`AFTER INSERT TRIGGER`) flips Aisle 0's red flag up (`SET invalidated = 1 WHERE table_id = 0 AND invalidated = 0`). If the carrier drops 499 more letters into Aisle 0 during the same delivery bag (transaction), the flag is already up so the tripwire is a no-op. Once the carrier closes the bag (`END TRANSACTION`), the front desk checks which aisle flags are raised, lowers them back to `0`, and tells every guest waiting on Aisle 0 ("Room 101", "Room 102") to walk over and check their box. Even if the new letter was for Room 102, Room 101 still walks over and checks — which is why table-granular invalidation needs `distinctUntilChanged()` to avoid waking the UI when Room 101's mail hasn't actually changed.

#### Step-by-Step Dry Run: `InvalidationTracker` Shadow Table & `Flow` Re-Emission

Suppose `notes` has `table_id = 0`. Screen A collects `observeSummaries(folderId = 3)` (`Flow<List<NoteSummary>>`), and a background sync inserts a note into **folder 99** (`INSERT INTO notes (id, folder_id, title, updated_at) VALUES (42, 99, 'Shopping', 1754000000)`):

| Step | Actor / Thread | SQL / Runtime Operation | `room_table_modification_log` `(table_id=0, invalidated)` | Screen A `Flow` State | Why this happens |
|---|---|---|---|---|---|
| **1 (Subscribe)** | `Flow` collector (`Dispatchers.IO`) | `invalidationTracker.addObserver("notes")` → runs `CREATE TEMP TRIGGER ... AFTER INSERT ON notes` + initial `SELECT ... WHERE folder_id = 3` | `(0, 0)` | Emits initial list `[Note#1, Note#2]` | First collection installs triggers for `table_id = 0` and immediately queries current state. |
| **2 (Begin Write)** | Sync coroutine (`Dispatchers.IO`) | `db.notes().insert(noteInFolder99)` begins implicit transaction; executes `INSERT INTO notes ...` | `(0, 0)` → **`(0, 1)`** | `[Note#1, Note#2]` | SQLite fires `room_table_modification_trigger_notes_INSERT` inside the same transaction, flipping `invalidated` from `0` to `1`. |
| **3 (End Write)** | Sync coroutine (`Dispatchers.IO`) | Transaction commits; Room's post-commit hook schedules `refreshRunnable` | `(0, 1)` | `[Note#1, Note#2]` | The write is durable on disk; invalidation check runs asynchronously after commit. |
| **4 (Refresh)** | Tracker executor | Runs `SELECT * FROM room_table_modification_log WHERE invalidated = 1` and `UPDATE ... SET invalidated = 0` | **`(0, 0)`** (reset) | `[Note#1, Note#2]` | Tracker discovers `table_id = 0` was dirtied, clears the flag, and invokes all observers registered on `"notes"`. |
| **5 (Re-Query)** | `Flow` observer (`Dispatchers.IO`) | Re-executes `SELECT id, title, updated_at FROM notes WHERE folder_id = 3` | `(0, 0)` | Computes `[Note#1, Note#2]` | Tracker only knows *table 0* changed, not *which `folder_id`*, so it must re-run the `SELECT`. |
| **6 (Dedupe)** | Downstream `.distinctUntilChanged()` | Compares new `[Note#1, Note#2]` with previous `[Note#1, Note#2]` via `data class` `.equals()` | `(0, 0)` | **Suppressed** (zero UI recomposition) | Because `NoteSummary` uses primitive fields and `distinctUntilChanged()` is applied, the false-positive table wake-up stops before reaching the main thread. |

**Consequences that follow directly from the mechanism:**
- **Cost is per write, not per observer.** The trigger is a single `UPDATE` of one row, and the `AND invalidated = 0` guard means repeated writes within one batch do not repeatedly dirty the row.
- **Granularity is the table.** `UPDATE notes SET read = 1 WHERE id = 9` invalidates the `notes` table, so a `Flow` selecting only folder 3's notes re-runs and re-emits an identical list.
- **Triggers exist only while observed.** An unobserved table carries zero write overhead.
- **Multi-process needs help.** Triggers write to a `TEMP` table, which is per-connection. `RoomDatabase.Builder.enableMultiInstanceInvalidation()` starts a `MultiInstanceInvalidationService` that relays invalidations between processes over Binder; without it, process B never learns that process A wrote.
- **In-memory databases** need `Builder.setInMemoryTrackingMode(...)`-style configuration for tracking to behave; the tracking table is still `room_table_modification_log`.

### 5 · Example
```kotlin
@Dao
interface NotesDao {
    // ❌ OVER-EMITS: any write to `notes` re-runs this and pushes a new list,
    //    even when the changed row belongs to another folder — and even when
    //    the list is byte-for-byte identical.
    @Query("SELECT * FROM notes WHERE folder_id = :folderId ORDER BY updated_at DESC")
    fun observeNotesBroad(folderId: Long): Flow<List<NoteEntity>>

    // ✅ FIX 1 — project only the columns the screen renders. A narrow, stable
    //    DTO makes structural equality cheap and meaningful.
    @Query("""
        SELECT id, title, updated_at AS updatedAt
        FROM notes WHERE folder_id = :folderId ORDER BY updated_at DESC
    """)
    fun observeSummaries(folderId: Long): Flow<NoteSummary>
}

data class NoteSummary(val id: Long, val title: String, val updatedAt: Long)

class NotesRepository(private val dao: NotesDao) {
    fun summaries(folderId: Long): Flow<List<NoteSummary>> =
        dao.observeSummaries(folderId)
            // ✅ FIX 2 — distinctUntilChanged() collapses identical re-emissions.
            // This works ONLY because NoteSummary is a data class of primitives:
            // structural equality is real. On NoteEntity with a ByteArray field
            // it would silently never dedupe (arrays use identity equals).
            .distinctUntilChanged()
            // ✅ FIX 3 — conflate() drops intermediate results during a burst of
            // writes; the collector always sees the newest state, not every step.
            .conflate()
            .flowOn(Dispatchers.IO)
}

// ✅ FIX 4 — batch. Inside one transaction the trigger dirties the row once and
// the tracker refreshes once, so 500 inserts produce ONE emission, not 500.
suspend fun importNotes(db: AppDatabase, notes: List<NoteEntity>) {
    db.withTransaction { db.notes().insertAll(notes) }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`SELECT *` plus `distinctUntilChanged()` is a trap when any column maps to a `ByteArray`.** Kotlin `data class` equality uses `Array.equals`, which is referential, so every re-query produces a "different" value and the dedupe never fires.
- **Writes made outside Room bypass the triggers only if they bypass the connection.** SQL run through `@RawQuery` or `runInTransaction` on the same connection *does* fire triggers; a separate process, or a separate `SQLiteDatabase` opened by hand, does not.
- **`enableMultiInstanceInvalidation()` is not free.** It adds a bound service and Binder traffic on every invalidation. Enable it only if you genuinely have two processes.
- **The first observer pays trigger-creation cost.** Registering and unregistering observers rapidly (e.g. a `Flow` collected per list item) creates and drops triggers repeatedly. Collect once, high up.
- **A `Flow` from Room emits on registration.** The first emission is the current state, not a change. Code that treats every emission as "the user changed something" will misfire on rotation and process restore.
- **Invalidation is asynchronous.** `insert()` returning does not mean the collector has already seen the new value. Tests must await the emission, not assert immediately after the write.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Room emits only when my query's rows change." | It emits when any observed *table* is written. Row-level matching does not exist. |
| "It polls the database." | It does not. Writes push, via a trigger, into a temp table the tracker reads on refresh. |
| "Triggers on every table make writes slow." | Triggers are created only for tables that currently have observers, and each fires one guarded single-row `UPDATE`. |
| "`distinctUntilChanged()` fixes over-emission." | It suppresses the *emission*, not the *query*. The SQL still re-runs; you saved recomposition, not I/O. Narrower queries save both. |
| "Two `RoomDatabase` instances in one process share invalidation." | They do — via the same tracker only if it is the same instance. Two separate instances on one file is a bug in its own right; make the database a singleton. |
| "`room_table_modification_log` is part of my schema and needs migrating." | It is a `TEMP` table, created per connection at runtime and never exported. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Correctness | Never misses a write on the tracked connection — the safe direction to err | Over-emits by design |
| Write cost | One guarded single-row `UPDATE` per observed table per statement | Non-zero on very hot write paths with many observed tables |
| Portability | Pure SQLite triggers; works identically on every driver | Cannot express row-level predicates |
| Multi-process | Solvable with `enableMultiInstanceInvalidation()` | Requires a bound service and IPC per invalidation |
| Ergonomics | `Flow`/`LiveData`/`PagingSource` all just work | The re-query is invisible, so accidental `SELECT *` costs are easy to miss |

### 9 · 🎯 When to use / avoid
| Situation | Do this | Not this |
|---|---|---|
| A screen observing a filtered list | Narrow `@Query` projection into a DTO + `distinctUntilChanged()` | `SELECT *` into an entity and diff in the UI |
| Bulk import or sync writing thousands of rows | One `withTransaction` → one invalidation | Row-by-row inserts → one invalidation batch per statement |
| A value you read once (e.g. a count for a decision) | `suspend fun` — no observer, no triggers | A `Flow` you `.first()` |
| Two processes sharing one database | `enableMultiInstanceInvalidation()` | Assuming triggers cross process boundaries |
| A list of 10,000 rows | `PagingSource` — invalidation re-fetches pages, not the whole list | `Flow<List<T>>` |

### 10 · 🔍 How to observe it
- On an emulator or debuggable build, `adb shell setprop log.tag.SQLiteStatements VERBOSE` shows the `CREATE TEMP TRIGGER`, the trigger's `UPDATE`, and the `SELECT * FROM room_table_modification_log WHERE invalidated = 1` refresh in logcat. This makes the whole mechanism visible in about thirty seconds.
- Attach a counter to the `Flow` (`.onEach { emissions++ }`) and compare it against the number of writes; the ratio is your over-emission factor.
- In the Database Inspector, enable live updates and watch which queries re-run when you write to an unrelated row.
- `RoomDatabase.invalidationTracker.addObserver(object : InvalidationTracker.Observer("notes") { … })` gives you the raw signal for diagnostics without a query attached.

### 11 · 📚 References
- Room async queries (`Flow`, `LiveData`, coroutines): <https://developer.android.com/training/data-storage/room/async-queries>
- Room release notes (invalidation and multi-instance changes): <https://developer.android.com/jetpack/androidx/releases/room>
- `InvalidationTracker` source lives in `androidx.room3` / `androidx.room` in the AndroidX repository (`room3/room3-runtime/src/commonMain/kotlin/androidx/room3/InvalidationTracker.kt`) — read it rather than trusting any blog, including this one.
- SQLite `CREATE TRIGGER`: <https://www.sqlite.org/lang_createtrigger.html>

---
## Entities & relations

### 1 · In one line
Room's entity annotations are a schema DSL: they generate the `CREATE TABLE` statement, the indices, the foreign-key constraints, and the row↔object mappers — and `@Relation` is the one place Room will issue queries you did not write.

### 2 · The problem it solves
Hand-written SQLite schemas drift. The `CREATE TABLE` lives in `onCreate`, the column names live as string constants in the DAO, the `ALTER TABLE`s live in `onUpgrade`, and nothing checks that the three agree. Loading a parent with its children means writing two queries, two cursor loops, and a grouping pass — per relationship, per screen. Room makes the Kotlin class the single declaration and derives the rest.

### 3 · Why it was designed this way
Room refuses to be a lazy-loading ORM (§[Room architecture](#room-architecture)), which creates a specific problem: how do you load an object graph without lazy proxies? The answer is `@Relation` — a **declaration** that Room satisfies with additional, eagerly-issued, visible queries. That is a conscious trade: you get an N+1 risk, but it is a *bounded, inspectable* N+1 rather than an unbounded one that fires whenever some UI code touches a getter. The requirement that `@Relation` methods carry `@Transaction` follows immediately: two separate queries without a transaction can observe two different database states.

### 4 · 🏗️ How it works internally

| Annotation | SQLite artifact / generated code | Crucial runtime detail |
|---|---|---|
| **`@Entity`** | `CREATE TABLE` DDL + row↔object mappers | `Int`/`Long`/`Boolean` → `INTEGER`, `Float`/`Double` → `REAL`, `String` → `TEXT`, `ByteArray` → `BLOB`. Kotlin nullability maps directly to `NOT NULL`. |
| **`@PrimaryKey(autoGenerate = true)`** | `INTEGER PRIMARY KEY AUTOINCREMENT` | In SQLite, `INTEGER PRIMARY KEY` is already an alias for `rowid`. `AUTOINCREMENT` adds only one guarantee — never reuse a deleted ID — at the cost of an extra `sqlite_sequence` table write per insert. |
| **`@ForeignKey`** | `FOREIGN KEY … ON DELETE CASCADE` (`PRAGMA foreign_keys = ON`) | **SQLite does not auto-index the child column.** Without an index on the child column, deleting one parent scans the entire child table. Treat `RoomWarnings.MISSING_INDEX_ON_FOREIGN_KEY_CHILD_COLUMN` as a build error. |
| **`@Embedded`** | Flattens nested fields into the parent table's columns (with optional `prefix`) | Zero join and zero extra table — purely a source-level grouping convenience for value objects like `Address` or `AuditStamp`. |

**`@Relation`** is the interesting one. For `@Relation(parentColumn = "id", entityColumn = "folder_id")`, Room generates a `__fetchRelationship…` method that:
1. runs the parent query,
2. collects the distinct parent keys into an in-memory map,
3. issues **one** child query with `WHERE folder_id IN (?, ?, …)`,
4. groups the children back onto their parents.

> ⚠️ **Where the hidden N+1 appears:** The common `@Relation` case is 2 queries, not N+1. The N+1 appears when the parent set exceeds SQLite's host-parameter limit (`SQLITE_MAX_VARIABLE_NUMBER` — historically 999 on older Android builds, 32766 on newer SQLite): Room chunks the `IN` clause and issues one child query per chunk. Nested relations multiply: a `@Relation` whose entity itself contains a `@Relation` adds another level of fetches.

- **`@Junction`** handles many-to-many by naming the cross-reference entity, generating a three-way `IN` fetch.
- **`@TypeConverter`** registers a static-shaped function pair for an unsupported type. It runs **per row, per column**, inside the cursor/statement read loop. A converter that parses JSON or decrypts a value is therefore doing that work once per row of every query that touches the column — which is how "the list screen got slow after we added encrypted notes" happens.
- **`@DatabaseView`** creates a real SQLite `VIEW`. It participates in invalidation (Room tracks the underlying tables) and can be used as the `entity` of a `@Query`, but it is read-only and it is part of the schema, so it is versioned and migrated like a table.
- **FTS (`@Fts4` / `@Fts5`)** creates a virtual table. `contentEntity` makes it an *external content* table, which stores no copy of the text but requires you to keep it in sync — Room generates triggers for the content-table case. FTS4 has been available since Room 1.x; FTS5 support and its tokenizers depend on the SQLite build, which is another argument for `BundledSQLiteDriver`.

### 5 · Example
```kotlin
@Entity(
    tableName = "notes",
    foreignKeys = [ForeignKey(
        entity = FolderEntity::class,
        parentColumns = ["id"],
        childColumns = ["folder_id"],
        onDelete = ForeignKey.CASCADE,
    )],
    // ❌ Omitting this index compiles with only a WARNING, and then every
    //    folder delete scans the whole notes table. Treat that warning as an error.
    indices = [Index("folder_id"), Index(value = ["updated_at"])],
)
data class NoteEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo(name = "folder_id") val folderId: Long,
    val title: String,
    val body: String,
    @ColumnInfo(name = "updated_at") val updatedAt: Long,
    // The server's ID is NOT the primary key: it is null until the row syncs.
    @ColumnInfo(name = "remote_id", index = true) val remoteId: String? = null,
    @Embedded(prefix = "audit_") val audit: AuditStamp,
)

data class AuditStamp(val createdBy: String, val createdAtMillis: Long)

data class FolderWithNotes(
    @Embedded val folder: FolderEntity,
    @Relation(parentColumn = "id", entityColumn = "folder_id")
    val notes: List<NoteEntity>,
)

@Dao
interface FolderDao {
    // ❌ BROKEN: @Relation without @Transaction. Room runs the parent query and
    //    the child query separately; a concurrent write between them yields a
    //    folder paired with notes that never coexisted. Room emits a warning
    //    here — it is telling you about a real consistency bug.
    @Query("SELECT * FROM folders")
    fun brokenFoldersWithNotes(): List<FolderWithNotes>

    // ✅ FIXED: one snapshot for both queries.
    @Transaction
    @Query("SELECT * FROM folders")
    fun foldersWithNotes(): List<FolderWithNotes>

    // ✅ For a hot path, skip @Relation entirely: one query, one projection,
    //    no in-memory grouping, no IN-clause chunking.
    @Query("""
        SELECT f.id AS folderId, f.name AS folderName, COUNT(n.id) AS noteCount
        FROM folders f LEFT JOIN notes n ON n.folder_id = f.id
        GROUP BY f.id ORDER BY f.name
    """)
    fun observeFolderCounts(): Flow<List<FolderCount>>
}

data class FolderCount(val folderId: Long, val folderName: String, val noteCount: Int)

// ❌ A converter that does real work runs once PER ROW PER COLUMN.
class SlowConverters {
    @TypeConverter fun fromTags(json: String): List<String> = Json.decodeFromString(json)
    @TypeConverter fun toTags(tags: List<String>): String = Json.encodeToString(tags)
}
// ✅ If you need to filter on tags, they are not a converted column —
//    they are a `note_tags` table with an index.
```

### 6 · ⚠️ Caveats & gotchas
- **`@Relation` without `@Transaction` is a correctness bug, not a style issue.** Room warns; the warning means "these two queries can see two different databases".
- **Foreign keys without a child index turn cascading deletes into table scans.** This is the most common Room performance bug that never shows up in a single-row benchmark.
- **`autoGenerate = true` IDs are local.** Treating a Room rowid as the server's identity breaks the moment two devices insert offline. Keep a separate, indexed, nullable `remote_id`.
- **Converters are on the read hot path.** JSON, `Instant` parsing, and especially decryption in a `@TypeConverter` multiply by row count.
- **Nested `@Relation`s compound.** Parent → child → grandchild is three fetch phases plus two grouping passes, all in memory, all before your first row is delivered.
- **`@DatabaseView` is schema.** Changing its SQL changes the schema hash and needs a migration like any table.
- **External-content FTS tables drift.** If rows are written by a path that bypasses the generated sync triggers (a migration, a raw query), search silently returns stale results.
- **`@Embedded` with two fields of the same type needs a `prefix`,** or Room fails at compile time with a column-name collision — which is the good outcome; the bad one is two different `@Embedded` classes that happen to share names across versions.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`@Relation` is always N+1." | The normal case is **2** queries — parent, then one `IN`-clause child query. It degrades to N+1 only when the parent key set exceeds the SQLite host-parameter limit and Room chunks it, or when relations are nested. |
| "`@ForeignKey` creates an index." | It creates a constraint. SQLite indexes the *parent* key (it must be unique) and nothing on the child side. |
| "`autoGenerate` is required for a primary key." | Only if you want SQLite to allocate the value. A natural key (a server UUID) as `@PrimaryKey val id: String` is often the better model for synced data. |
| "`@Embedded` creates a join." | It creates columns. There is no second table. |
| "A `@TypeConverter` is free." | It is a function call per row per column, inside the read loop. |
| "FTS gives fuzzy search." | FTS gives tokenised prefix and phrase matching, not fuzzy/typo matching. Trigram or edit-distance matching needs a different design. |
| "`AUTOINCREMENT` and `autoGenerate` are the same thing everywhere." | `autoGenerate` maps to SQLite `AUTOINCREMENT`, whose only guarantee over the default rowid behaviour is non-reuse of deleted IDs — at the cost of an extra table write. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Schema declaration | One source of truth; `CREATE TABLE`, indices, and mappers all derived | Annotation-heavy classes that mix persistence with data shape |
| `@Relation` | Object graphs without lazy proxies; every query is visible | Extra round trips, in-memory grouping, and chunking above the parameter limit |
| `@Embedded` | Value objects with zero runtime cost | Prefix collisions are a compile-time puzzle on refactors |
| Type converters | Any Kotlin type can be persisted | Per-row cost, and converted columns cannot be indexed or filtered usefully |
| FTS | Real full-text search inside SQLite | Extra virtual table, extra size, external-content sync is your problem |
| Foreign keys | Referential integrity enforced by the engine | Cascade performance depends entirely on indices you must add yourself |

### 9 · 🎯 When to use / avoid
| Need | Use | Instead of |
|---|---|---|
| A parent with a handful of children, shown together | `@Transaction` + `@Relation` | two DAO calls stitched in Kotlin |
| A list showing aggregates (counts, latest timestamp) | one `@Query` with `JOIN`/`GROUP BY` into a DTO | `@Relation` then counting in memory |
| A value object reused across entities | `@Embedded` | a separate table with a 1:1 join |
| Attributes you need to *filter or sort* by | a real column, or a child table with an index | a `@TypeConverter`-serialised list |
| Text search over a large corpus | `@Fts4`/`@Fts5` | `LIKE '%term%'`, which cannot use an index |
| Identity of a synced record | a natural/server key, or a local rowid **plus** an indexed `remote_id` | `autoGenerate` alone |

### 10 · 🔍 How to observe it
- Turn Room's warnings into errors in your KSP configuration so `MISSING_INDEX_ON_FOREIGN_KEY_CHILD_COLUMN` and the missing-`@Transaction` warning cannot be ignored.
- Read the generated `__fetchRelationship…` method to see exactly how many child queries a `@Relation` produces and where the chunking threshold sits.
- `EXPLAIN QUERY PLAN` on the child delete path: `SCAN notes` means the index is missing; `SEARCH notes USING INDEX index_notes_folder_id` means it is present.
- The exported schema JSON lists every index and foreign key that actually shipped — diff it across versions in code review.

### 11 · 📚 References
- Defining data with Room entities: <https://developer.android.com/training/data-storage/room/defining-data>
- Defining relationships between objects: <https://developer.android.com/training/data-storage/room/relationships>
- Referencing complex data (`@TypeConverter`): <https://developer.android.com/training/data-storage/room/referencing-data>
- `@Relation`: <https://developer.android.com/reference/androidx/room/Relation> · `@Transaction`: <https://developer.android.com/reference/androidx/room/Transaction> · `@Embedded`: <https://developer.android.com/reference/androidx/room/Embedded> · `@DatabaseView`: <https://developer.android.com/reference/androidx/room/DatabaseView> · `@Fts4`: <https://developer.android.com/reference/androidx/room/Fts4>
- SQLite foreign keys (including the index caveat): <https://www.sqlite.org/foreignkeys.html>
- SQLite FTS: <https://www.sqlite.org/fts5.html>

---

## DAO patterns

### 1 · In one line
A Room DAO's *return type* is the API contract — `suspend` for one-shot reads, `Flow` for observation, `PagingSource` for unbounded lists — and choosing the wrong one is how blocking calls, over-emission, and unbounded memory use get into a codebase.

### 2 · The problem it solves
Data-access code written by hand accumulates three problems: it blocks (because the easiest signature is a synchronous one), it duplicates (five variants of "get notes" differing only in a `WHERE` clause), and it leaks SQL semantics into callers (`insert` returning `-1` for a conflict that the caller silently ignores). Room's DAO annotations exist to make the correct signature the shortest one to write, and — in Room 3 — to make the incorrect one impossible.

### 3 · Why it was designed this way
Room encodes the async model in the **return type** rather than in a separate threading API, because the return type is the only thing the code generator can see at compile time. That single decision is what lets Room reject `fun count(): Int` at build time in 3.x, generate a `Flow` wired to `InvalidationTracker` for `Flow<T>`, and generate an invalidating `PagingSource` for `PagingSource<Int, T>` — all from a signature. It is also why `@RawQuery` is deliberately awkward: it is the one construct where Room *cannot* verify anything, so the API makes you build a `SupportSQLiteQuery`/`RoomRawQuery` object rather than pass a string.

### 4 · 🏗️ How it works internally

| Annotation | Generated shape | The detail that matters |
|---|---|---|
| `@Insert` | an insert adapter bound to a prepared `INSERT` | `onConflict` maps to `INSERT OR REPLACE`/`OR IGNORE`/`OR ABORT`. **`REPLACE` is DELETE-then-INSERT**, so it fires `ON DELETE CASCADE` on children and changes the rowid. |
| `@Update` | `UPDATE … WHERE pk = ?` from the entity | Updates **all** columns. Round-tripping a stale entity silently reverts fields another writer changed. |
| `@Delete` | `DELETE … WHERE pk = ?` | Returns the affected-row count when declared to. |
| `@Upsert` | attempts insert, falls back to update on conflict | Not SQLite's `ON CONFLICT DO UPDATE`; Room implements the fallback. Unlike `@Insert(REPLACE)` it does **not** delete the row, so cascades do not fire and the rowid is preserved. This is usually what you actually wanted. |
| `@Query` | a prepared statement + a generated result mapper | Verified at compile time. `:param` binds a parameter; `IN (:list)` is expanded and chunked. |
| `@Transaction` | wraps the body in begin/commit | Required for `@Relation` and for multi-statement DAO methods. |
| `@RawQuery` | executes a query object built at runtime | **No compile-time verification.** `observedEntities` must be supplied for `Flow` returns, or invalidation never fires. |
| multimap returns | `Map<A, List<B>>` from a join | Room groups the cursor. `@MapColumn` disambiguates when both sides expose the same column name. |
| `PagingSource<Int, T>` | a `LimitOffsetPagingSource`-style generated source | Registers with `InvalidationTracker`; a table write invalidates it and Paging starts a new generation. |

**Return-type semantics.**

| Return type | Threading | Invalidation | Use for |
|---|---|---|---|
| `suspend fun … : T` | runs on Room's query executor, suspends the caller | none | one-shot reads and all writes |
| `fun … : Flow<T>` | cold; collection runs on the query executor | re-queries on table invalidation | screen state |
| `fun … : PagingSource<Int, T>` | Paging drives it | invalidates the current generation | unbounded lists |
| `fun … : T` (blocking) | **caller's thread** | none | 🔴 rejected in Room 3; in 2.x it throws unless `allowMainThreadQueries()` |

**Dynamic queries.** Room cannot verify SQL it does not see, so a filter/sort UI has exactly two honest options: enumerate the finite set of queries as separate verified `@Query` methods (preferred — it is usually a handful), or build a `SupportSQLiteQuery`/`RoomRawQuery` with bound parameters and accept that you now own correctness. String-concatenating user input into either is SQL injection; bind parameters instead.

### 5 · Example
```kotlin
@Dao
interface MessagesDao {

    // ---------- reads ----------

    // ✅ Observation: Flow + a narrow projection.
    @Query("""
        SELECT id, sender_id AS senderId, preview, sent_at AS sentAt
        FROM messages WHERE chat_id = :chatId ORDER BY sent_at DESC LIMIT 100
    """)
    fun observeRecent(chatId: Long): Flow<List<MessagePreview>>

    // ✅ One-shot: suspend. No observer registered, so no triggers created.
    @Query("SELECT COUNT(*) FROM messages WHERE chat_id = :chatId AND read = 0")
    suspend fun unreadCount(chatId: Long): Int

    // ✅ Unbounded list: PagingSource, generated and invalidation-aware.
    @Query("SELECT * FROM messages WHERE chat_id = :chatId ORDER BY sent_at DESC")
    fun pagingSource(chatId: Long): PagingSource<Int, MessageEntity>

    // ✅ Multimap: one query, grouped by Room. @MapColumn resolves the ambiguity
    //    when both tables would contribute a column with the same name.
    @Query("""
        SELECT c.id AS chatId, m.* FROM chats c
        JOIN messages m ON m.chat_id = c.id WHERE m.sent_at > :since
    """)
    suspend fun recentByChat(since: Long): Map<@MapColumn("chatId") Long, List<MessageEntity>>

    // ---------- writes ----------

    // ❌ @Insert(REPLACE) is DELETE + INSERT. If `attachments` has
    //    ON DELETE CASCADE against messages, re-syncing a message DELETES its
    //    attachments. This is one of Room's nastiest silent data-loss bugs.
    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun replaceAll(messages: List<MessageEntity>)

    // ✅ @Upsert updates in place: no delete, no cascade, rowid preserved.
    @Upsert
    suspend fun upsertAll(messages: List<MessageEntity>)

    // ❌ @Update writes EVERY column from the entity you pass. Read a row,
    //    hold it while a sync updates `read`, then @Update → you just reverted it.
    @Update
    suspend fun update(message: MessageEntity)

    // ✅ Update exactly the field you own.
    @Query("UPDATE messages SET read = 1 WHERE id = :id")
    suspend fun markRead(id: Long)

    // ---------- multi-statement ----------

    // ✅ @Transaction on a DAO method with a body: both statements commit or
    //    neither does, and the observer sees ONE invalidation, not two.
    @Transaction
    suspend fun replaceChat(chatId: Long, messages: List<MessageEntity>) {
        deleteForChat(chatId)
        messages.chunked(500).forEach { upsertAll(it) }
    }

    @Query("DELETE FROM messages WHERE chat_id = :chatId")
    suspend fun deleteForChat(chatId: Long)
}

// ---------- dynamic filtering, done safely ----------
@Dao
interface MessageSearchDao {
    // observedEntities is MANDATORY for a Flow-returning @RawQuery.
    // Omit it and the Flow emits once and never again — a bug that looks like
    // "the list doesn't refresh" and has no stack trace.
    @RawQuery(observedEntities = [MessageEntity::class])
    fun searchRaw(query: RoomRawQuery): Flow<List<MessageEntity>>
}

fun buildSearch(chatId: Long, unreadOnly: Boolean, ascending: Boolean): RoomRawQuery {
    val where = buildString {
        append("chat_id = ?")
        if (unreadOnly) append(" AND read = 0")
    }
    val order = if (ascending) "ASC" else "DESC"   // whitelisted, never user text
    return RoomRawQuery(
        sql = "SELECT * FROM messages WHERE $where ORDER BY sent_at $order",
        onBindStatement = { it.bindLong(1, chatId) },   // values are BOUND, never interpolated
    )
}
```
> 🟡 *`RoomRawQuery` is the Room 3 / `androidx.sqlite`-era type; on Room 2.x the equivalent is `SimpleSQLiteQuery`/`SupportSQLiteQuery`. Confirm the type for the Room version you are on.*

### 6 · ⚠️ Caveats & gotchas
- **`OnConflictStrategy.REPLACE` deletes the row.** Cascades fire, the rowid changes, and any table referencing it by rowid loses the link. Use `@Upsert`.
- **`@Update` is whole-entity.** In any app with background sync, read-modify-write through `@Update` is a lost-update race. Write targeted `UPDATE … SET col = ?` queries for fields you own.
- **`@RawQuery` returning `Flow` without `observedEntities` never re-emits.** There is no warning at runtime; the list just goes stale.
- **`IN (:list)` with a huge list gets chunked**, and each chunk is a separate statement — so `WHERE id IN (:tenThousandIds)` is not one query.
- **A `suspend` DAO function does not create a transaction.** Two `suspend` calls in a row are two transactions and two invalidations.
- **`@Transaction` on a `suspend` function with a body requires the coroutine to stay on Room's transaction context.** Switching dispatchers inside the body (`withContext(Dispatchers.IO) { … }`) can move work off the transaction's thread confinement; use `RoomDatabase.withTransaction` at the repository level when you need to compose across DAOs.
- **Returning an entity from a `Flow` and then mapping in the collector still pays the full `SELECT` cost.** Project in SQL, not in Kotlin.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`@Upsert` is just `@Insert(REPLACE)` with a nicer name." | `REPLACE` deletes then inserts (cascades fire, rowid changes). `@Upsert` updates in place. They differ in observable behaviour. |
| "`suspend` makes it a transaction." | It makes it non-blocking. Transactions are `@Transaction` or `withTransaction`. |
| "`@RawQuery` is for performance." | It is for queries whose *shape* is unknown at compile time. It is strictly less safe and no faster. |
| "Room parameterises everything, so injection is impossible." | Bound `:params` are safe. `@RawQuery` with a concatenated string is exactly as injectable as any other SQL. |
| "Returning `Flow<List<Entity>>` is the default good practice." | It is the default for *screen state*. For a one-shot decision it registers triggers and an observer you immediately throw away. |
| "Multimap returns run multiple queries." | They run one query; Room groups the result set in memory. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Compile-time verification | Column and table typos fail the build | Only for `@Query`; `@RawQuery` opts out entirely |
| Return-type-driven async | The right signature is the shortest one; 3.x rejects blocking DAOs | Migrating a 2.x codebase means touching every blocking DAO function |
| Conflict strategies | Declarative and generated | `REPLACE`'s delete semantics are a genuine footgun |
| Paging integration | One signature gets you an invalidating `PagingSource` | Ties DAO shape to a UI library |
| Multimap / `@MapColumn` | Removes hand-written grouping loops | Grouping happens in memory; large result sets are still fully materialised |
| Generated code | Readable, steppable, R8-friendly | Verbose; a 40-method DAO produces a large `_Impl` |

### 9 · 🎯 When to use / avoid
| Need | Use | Instead of |
|---|---|---|
| Screen state from the database | `Flow` + narrow projection | a `suspend` read polled on resume |
| A single decision value | `suspend fun` | `Flow(...).first()` |
| Insert-or-update a synced row | `@Upsert` | `@Insert(onConflict = REPLACE)` |
| Update one field | targeted `@Query` `UPDATE` | `@Update` with a whole entity |
| 3–8 filter/sort combinations | that many verified `@Query` methods | one `@RawQuery` string builder |
| Genuinely open-ended query shape | `@RawQuery` with bound params and `observedEntities` | string concatenation |
| Lists that can grow without bound | `PagingSource` | `Flow<List<T>>` with a `LIMIT` you keep raising |

### 10 · 🔍 How to observe it
- Open the generated `<Dao>_Impl` and count the statements a method issues. Every argument about DAO cost ends there.
- Database Inspector → run the same SQL by hand and compare row counts and timing.
- Wrap DAO calls in a debug-only `TimingInterceptor`-style repository decorator to get p50/p95 per query name into your existing telemetry.
- `RoomDatabase.Builder.setQueryCallback(callback, executor)` logs every executed statement and its bound arguments — the single most useful Room debugging tool most teams never enable.

### 11 · 📚 References
- Accessing data with Room DAOs: <https://developer.android.com/training/data-storage/room/accessing-data>
- Async queries and return types: <https://developer.android.com/training/data-storage/room/async-queries>
- `@Upsert`: <https://developer.android.com/reference/androidx/room/Upsert> · `@RawQuery`: <https://developer.android.com/reference/androidx/room/RawQuery> · `@MapColumn`: <https://developer.android.com/reference/androidx/room/MapColumn>
- `RoomDatabase.Builder` (query callback, executors): <https://developer.android.com/reference/kotlin/androidx/room3/RoomDatabase.Builder>
- SQLite `UPSERT`: <https://www.sqlite.org/lang_upsert.html>

---

## Room migrations

🔴 **The highest-severity area in this chapter.** A migration bug does not degrade the experience; it deletes the user's data or crashes the app on launch with no recovery path.

### 1 · In one line
Room refuses to open a database whose schema hash does not match the compiled one, so every schema change needs either a `Migration`, an `@AutoMigration`, or an explicit decision to destroy user data.

### 2 · The problem it solves
`SQLiteOpenHelper.onUpgrade(db, old, new)` hands you two integers and total freedom. In practice teams wrote `if (old < 2) { … }` chains that were never tested from every shipped version, because there was no mechanism to *construct* an old database to test against. Room adds two things `SQLiteOpenHelper` never had: a machine-readable record of what each version's schema actually was (the exported JSON), and a test helper that can materialise any of those versions on a real device and run your migration against it.

### 3 · Why it was designed this way
The identity-hash check exists because the alternative — opening a mismatched database — corrupts data slowly and invisibly. Room chose to **fail loudly at open time**, before a single query runs. That is why the crash message is a paragraph long and names both options: it is a design decision that a hard crash in QA is better than a subtle corruption in production.

Auto-migrations were added later for a narrower reason: most schema changes are mechanically derivable (add a column, add a table, add an index). Room can diff two exported schema JSONs and generate the DDL. What it cannot derive is **intent**: a column that vanished from version 4 and a new one that appeared could be a rename or could be a delete plus an add, and those have opposite data outcomes. Hence `AutoMigrationSpec` with `@RenameColumn`, `@DeleteColumn`, `@RenameTable`, `@DeleteTable` — you supply only the intent, Room supplies the SQL.

### 4 · 🏗️ How it works internally
**Identity hash.** At build time Room hashes the normalised schema and stores it in the generated `_Impl`. At open time it reads the stored hash from `room_master_table`. Match → proceed. Mismatch → look for a migration path from the file's `user_version` to the compiled version.

**Path finding.** Room composes a path from the registered `Migration` objects and auto-migrations. `Migration(3, 5)` is legal and preferred over `3→4→5` when it exists; Room picks the available route and will also consider downgrade paths if you registered them. No route → `IllegalStateException`.

**Auto-migration.** Room diffs the exported JSON for `from` and `to`. Unambiguous changes generate DDL directly. Ambiguous ones fail the build with a message telling you which `AutoMigrationSpec` annotation to add. `onPostMigrate` on the spec is the hook for data fix-ups after the structural change.

**Manual migration (Room 3).**

```kotlin
val MIGRATION_2_3 = object : Migration(2, 3) {
    override suspend fun migrate(connection: SQLiteConnection) {
        connection.execSQL("ALTER TABLE notes ADD COLUMN pinned INTEGER NOT NULL DEFAULT 0")
    }
}
```
In Room 2.x the same object overrides `migrate(db: SupportSQLiteDatabase)` and is not `suspend`. Both are `Migration(startVersion, endVersion)`.

**Schema export.** Room writes one JSON file per version. With the Room Gradle plugin (`androidx.room3` / `androidx.room`) you configure `schemaDirectory(...)`; without it you pass the `room.schemaLocation` processor argument, and Gradle needs a `CommandLineArgumentProvider` so the directory is registered as a task input/output — otherwise incremental and cached builds silently skip regeneration. **These JSON files must be committed.** They are the only record of what version 4 looked like, and without them `MigrationTestHelper` cannot create it.

**Testing.** `MigrationTestHelper` (in `androidx.room3:room3-testing` / `androidx.room:room-testing`) reads the exported JSON, creates a database at version N, lets you insert representative rows with raw SQL, then runs `runMigrationsAndValidate(name, N+1, validateDroppedTables, migration)` which applies your migration **and** verifies the resulting schema matches the exported version N+1 exactly. That schema validation is the part hand-written tests always miss.

**Destructive fallbacks.**

| Builder call | Effect | Verdict |
|---|---|---|
| `fallbackToDestructiveMigration(dropAllTables)` | any missing path → drop everything, recreate | 🔺 data loss; disposable caches only |
| `fallbackToDestructiveMigrationFrom(dropAllTables, 1, 2)` | destructive only from listed versions | 🟠 the honest way to abandon a broken early schema |
| `fallbackToDestructiveMigrationOnDowngrade(dropAllTables)` | handles a user moving to an older build | 🟠 reasonable for caches; still data loss |

The `dropAllTables` boolean was added because the older overloads left views and other objects behind; the newer signatures make the intent explicit.

### 5 · Example
```kotlin
// ---------- 1. Auto-migration with intent, for a rename ----------
@Database(
    entities = [NoteEntity::class],
    version = 4,
    autoMigrations = [
        AutoMigration(from = 2, to = 3),                                // add a column: derivable
        AutoMigration(from = 3, to = 4, spec = Migration3To4::class),   // a rename: NOT derivable
    ],
)
@ConstructedBy(AppDatabaseConstructor::class)
abstract class AppDatabase : RoomDatabase() { abstract fun notes(): NotesDao }

// Without this spec, Room sees "body disappeared, content appeared" and would
// generate DROP + ADD — silently deleting every note's text.
@RenameColumn(tableName = "notes", fromColumnName = "body", toColumnName = "content")
class Migration3To4 : AutoMigrationSpec

// ---------- 2. Manual migration, for a split that Room cannot infer ----------
val MIGRATION_1_2 = object : Migration(1, 2) {
    override suspend fun migrate(connection: SQLiteConnection) {
        connection.execSQL("""
            CREATE TABLE IF NOT EXISTS folders (
                id INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
                name TEXT NOT NULL)
        """)
        // Data migration, not just DDL: preserve what users already typed.
        connection.execSQL("INSERT INTO folders (name) SELECT DISTINCT folder_name FROM notes")
        connection.execSQL("ALTER TABLE notes ADD COLUMN folder_id INTEGER NOT NULL DEFAULT 0")
        connection.execSQL("""
            UPDATE notes SET folder_id =
              (SELECT f.id FROM folders f WHERE f.name = notes.folder_name)
        """)
    }
}

// ---------- 3. The test that makes any of this trustworthy ----------
@RunWith(AndroidJUnit4::class)
class NotesMigrationTest {
    @get:Rule
    val helper = MigrationTestHelper(
        instrumentation = InstrumentationRegistry.getInstrumentation(),
        databaseClass = AppDatabase::class,
    )

    @Test
    fun migrate1To2_preservesFolderNames() {
        // Creates v1 from the COMMITTED schema JSON. This is impossible
        // without the exported schemas.
        helper.createDatabase(TEST_DB, 1).use { db ->
            db.execSQL("INSERT INTO notes (id, title, body, folder_name) VALUES (1,'a','b','Work')")
        }

        // Runs the migration AND validates the result against the v2 schema JSON.
        helper.runMigrationsAndValidate(TEST_DB, 2, true, MIGRATION_1_2).use { db ->
            db.query("SELECT folder_id FROM notes WHERE id = 1").use { c ->
                assertTrue(c.moveToFirst())
                assertNotEquals(0, c.getLong(0))   // the note was actually re-linked
            }
        }
    }

    private companion object { const val TEST_DB = "migration-test.db" }
}
```
> 🟡 *`MigrationTestHelper`'s constructor and result types differ between `room-testing` (2.x, `SupportSQLiteDatabase`) and `room3-testing` (3.x, `SQLiteConnection`). Check the signature for your artifact before copying this verbatim.*

### 6 · ⚠️ Caveats & gotchas
- **Fresh installs never run migrations.** They create the latest schema directly. A migration suite that only ever runs on your own device — which always has the newest build — is untested by construction.
- **`fallbackToDestructiveMigration()` added "to fix a crash" is a data-loss incident with a delay fuse.** It ships, works in QA, and destroys real data in the field.
- **Not committing the schema JSON is unrecoverable.** Once version 4 has shipped and its JSON is gone, you cannot construct a v4 database to test against; you can only guess.
- **`ALTER TABLE` in SQLite is limited.** There is no `DROP COLUMN` on older SQLite versions and no `MODIFY COLUMN` at all, so many changes require the create-new-table → copy → drop-old → rename dance. Room's auto-migration does this for you; hand-written migrations must do it correctly, *inside* a transaction.
- **A migration that succeeds structurally can still be semantically wrong.** `runMigrationsAndValidate` checks the schema, not your data. Assert on rows too.
- **Migrations run on the thread that opens the database.** A long data migration on first launch after an update is a startup regression and, if it happens on the main thread, an ANR.
- **`@RenameColumn` vs delete+add is invisible in a diff review.** The schema JSON diff looks identical. Only the spec class records the intent.
- **Downgrades happen** — staged rollouts get halted, users sideload older builds. Decide `fallbackToDestructiveMigrationOnDowngrade` deliberately rather than discovering it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Auto-migrations remove the need for tests." | They remove the need to write DDL. Whether the generated DDL preserves the data you care about is still a question only a test answers. |
| "The identity-hash crash means the database is corrupt." | It means the schema does not match and no migration path covers the gap. The data is intact. |
| "I only need a migration from the previous version." | Users skip versions. Someone on v3 installs today's v9 and runs 3→4→…→9 in one launch. |
| "Room will pick 4→5→6 automatically, so 4→6 is redundant." | Room will use a direct `Migration(4, 6)` if you register one, and a single well-tested jump is often cheaper and safer than a long chain. |
| "Schema JSON is a build artifact; `.gitignore` it." | It is source. It is the only historical record of shipped schemas. |
| "A migration is DDL." | The DDL is the easy half. Backfilling, de-duplicating, and re-linking rows is the half that loses data. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Identity-hash check | Catches every mismatch before any query runs | The crash is user-visible if it escapes QA |
| Auto-migrations | Eliminates hand-written DDL for the common cases | Ambiguous changes fail the *build*, which is good but blocks you until you write a spec |
| Exported schema JSON | Makes historical versions testable and reviewable | One more file per version to commit and review |
| `MigrationTestHelper` | Validates the resulting schema against the exported one | Instrumented test — needs a device/emulator, so it is slower CI |
| Destructive fallback | An honest escape hatch for genuine caches | Indistinguishable in code from "we gave up"; reviewers must catch it |

### 9 · 🎯 When to use / avoid
| Change | Use | Not |
|---|---|---|
| Add a nullable column or a new table | `@AutoMigration` | a hand-written `ALTER TABLE` |
| Rename or drop a column/table | `@AutoMigration` + `AutoMigrationSpec` | letting Room infer it |
| Split/merge tables, backfill, de-duplicate | a manual `Migration` with data statements | auto-migration, which cannot express intent |
| A pure HTTP cache with no user data | 🟠 `fallbackToDestructiveMigration(dropAllTables = true)` | pretending it holds user data |
| An early version that shipped to 50 internal testers | 🟠 `fallbackToDestructiveMigrationFrom(true, 1)` | destroying data for all versions |
| Anything holding user-authored content | a tested `Migration` | any destructive option, ever |

### 10 · 🔍 How to observe it
- **CI gate:** an instrumented test that runs every shipped start version to the current one. Parameterise over the JSON files present in `schemas/` so adding a version automatically adds a test case.
- Review the `schemas/*.json` diff in every PR that touches an entity — it is the schema change, stated precisely.
- Add a breadcrumb before `Room.databaseBuilder(...).build()` and after the first query so a crash during migration is attributable in Crashlytics rather than appearing as a generic startup crash.
- Manually: install the previous production APK, use the app to create real data, then install the new build over it. This catches things no unit test will.

### 11 · 📚 References
- Migrating Room databases (auto-migrations, specs, schema export, testing): <https://developer.android.com/training/data-storage/room/migrating-db-versions>
- `AutoMigrationSpec`: <https://developer.android.com/reference/kotlin/androidx/room/migration/AutoMigrationSpec>
- `MigrationTestHelper` (Room 3): <https://developer.android.com/reference/kotlin/androidx/room3/testing/MigrationTestHelper>
- Room release notes (destructive-migration signature changes): <https://developer.android.com/jetpack/androidx/releases/room>
- Prepopulating a database: <https://developer.android.com/training/data-storage/room/prepopulate>

---

## Room threading & performance

### 1 · In one line
Room's performance is SQLite's performance: one writer at a time, indices decide everything, and the two levers that matter most are the transaction boundary and `EXPLAIN QUERY PLAN`.

### 2 · The problem it solves
`SQLiteOpenHelper` let you query from anywhere, so a decade of Android apps shipped cursor reads on the main thread. Room's default is the opposite: a blocking DAO call on the main thread throws `IllegalStateException` immediately and by name. The library also owns its executors, so "which thread does this run on" has a definite answer instead of depending on the caller.

### 3 · Why it was designed this way
Room could have wrapped everything in a lock and called it thread-safe. Instead it exposes SQLite's actual concurrency model, because that model is what your p95 is made of: **one writer, many readers, and readers block writers unless WAL is on**. Hiding that would let you write code whose contention behaviour you cannot reason about. So Room gives you two separate executors (query and transaction), a suspending transaction API that keeps the transaction on one thread, and nothing that pretends SQLite is multi-writer.

### 4 · 🏗️ How it works internally
**Executors.** `RoomDatabase.Builder.setQueryExecutor(...)` and `setTransactionExecutor(...)`. They default to a shared `ArchTaskExecutor` IO pool. They are separate for a reason: a transaction *occupies* a thread for its whole duration, and if transactions and queries shared one small pool, a long transaction could starve every read. If you supply your own, keep the transaction executor dedicated to Room work. A single-threaded executor is legal, but it serialises all writes; sharing it with unrelated long-running tasks can make the whole database appear hung.

**`withTransaction`.** `RoomDatabase.withTransaction { … }` installs a `TransactionElement` in the coroutine context and confines the block to a thread acquired from the transaction executor. That is what makes suspending calls inside a transaction safe: any DAO call in the block that hits the same database is routed to the transaction's thread. It is also why calling `withContext(Dispatchers.IO)` inside the block, and then querying, is dangerous — you have left the transaction's confinement.

**SQLite concurrency.**

| Journal mode | Readers during a write | Writers | Notes |
|---|---|---|---|
| rollback journal (`DELETE`) | ❌ blocked | 1 | The old default |
| **WAL** | ✅ concurrent | still **1** | Room's default on API 16+ / when supported |

WAL works by appending changes to a `-wal` file; readers use a snapshot from before the write. This buys **reader/writer concurrency**, not multi-writer. The `-wal` file grows until a **checkpoint** folds it back into the main database — which happens automatically (passive checkpoint at ~1000 pages by default) or on close. A long-running read transaction blocks checkpointing, so the `-wal` file grows without bound; this is the usual cause of "the database file is 40 MB but the data is 3 MB".

**Indices and the planner.** SQLite picks at most one index per table per query (plus automatic indices it may build on the fly for a join, which it warns about). `EXPLAIN QUERY PLAN` output reads:
- `SCAN notes` — full table scan. Almost always the bug.
- `SEARCH notes USING INDEX index_notes_folder_id (folder_id=?)` — index used.
- `USE TEMP B-TREE FOR ORDER BY` — the sort is not covered by an index; add a composite index matching the `WHERE` + `ORDER BY` column order.
- `SEARCH … USING COVERING INDEX …` — best case: the index alone satisfies the query, no table lookup.

**Batching.** Each implicit transaction costs an `fsync`. Inserting 5,000 rows one statement at a time is 5,000 durability barriers; the same inserts inside one `withTransaction` is one. This is routinely a 10–100× difference and is the first thing to check when "sync is slow".

**Prepared-statement caching.** Generated DAO code holds `SharedSQLiteStatement`-style cached statements so repeated calls re-bind rather than re-compile. `@RawQuery` and dynamically built SQL defeat this — every distinct SQL string is a fresh compile.

**`CursorWindow`.** In the Room 2.x framework `Cursor` path, results are shuttled through a 2 MB `CursorWindow`; a single row larger than the window throws, and a page of rows larger than it forces repeated refills as you iterate. The `androidx.sqlite` driver path used by Room 3 steps statements directly and does not use `CursorWindow`.
> 🟡 *Whether a given Room 3 setup touches `CursorWindow` depends on the driver (`BundledSQLiteDriver` does not; the Android platform driver wraps framework SQLite). Verify for your configuration before relying on it.*

### 5 · Example
```kotlin
// ❌ SLOW: 5,000 implicit transactions, 5,000 fsyncs, 5,000 invalidations.
suspend fun importSlow(dao: NotesDao, notes: List<NoteEntity>) {
    notes.forEach { dao.upsert(it) }
}

// ✅ FAST: one transaction, one durability barrier, ONE invalidation emission.
//    Chunking keeps each statement's bind list under the host-parameter limit
//    and keeps peak memory bounded.
suspend fun importFast(db: AppDatabase, notes: List<NoteEntity>) {
    db.withTransaction {
        notes.chunked(500).forEach { db.notes().upsertAll(it) }
    }
}

// ❌ DEADLOCK RISK: leaving the transaction's thread confinement mid-transaction.
suspend fun bad(db: AppDatabase) = db.withTransaction {
    withContext(Dispatchers.IO) { db.notes().countAll() }   // no longer on the txn thread
}

// ✅ Stay inside. withTransaction already runs off the main thread.
suspend fun good(db: AppDatabase) = db.withTransaction { db.notes().countAll() }

fun buildDatabase(context: Context, appScope: CoroutineScope): AppDatabase =
    Room.databaseBuilder<AppDatabase>(context, "notes.db")
        .setDriver(BundledSQLiteDriver())
        // 🔴 NEVER in production. It converts a crash you would have fixed in QA
        //    into a silent frame drop or ANR on a user's slow device.
        // .allowMainThreadQueries()
        .setQueryCoroutineContext(Dispatchers.IO)
        .build()

@Dao
interface NotesDao {
    // ❌ SELECT * pulls `body` (potentially large TEXT) for a list that shows
    //    only the title. On Room 2.x this is also what overflows CursorWindow.
    @Query("SELECT * FROM notes WHERE folder_id = :id ORDER BY updated_at DESC")
    fun listBad(id: Long): Flow<List<NoteEntity>>

    // ✅ Project exactly the columns rendered. With
    //    Index(value = ["folder_id", "updated_at"]) on the entity, this becomes
    //    SEARCH ... USING INDEX with no TEMP B-TREE for the ORDER BY.
    @Query("SELECT id, title, updated_at AS updatedAt FROM notes WHERE folder_id = :id ORDER BY updated_at DESC")
    fun listGood(id: Long): Flow<List<NoteSummary>>

    @Upsert suspend fun upsert(note: NoteEntity)
    @Upsert suspend fun upsertAll(notes: List<NoteEntity>)
    @Query("SELECT COUNT(*) FROM notes") suspend fun countAll(): Int
}
```
> 🟡 *`setQueryCoroutineContext` is the Room 3 coroutine-first configuration; Room 2.x uses `setQueryExecutor`/`setTransactionExecutor`. Check your version's `RoomDatabase.Builder`.*

### 6 · ⚠️ Caveats & gotchas
- **`allowMainThreadQueries()` 🔴 disables the one guardrail that catches this class of bug at development time.** There is no legitimate production use.
- **A long read transaction prevents WAL checkpointing.** The `-wal` file grows; disk usage balloons; and the fix is to shorten the read, not to disable WAL.
- **A custom transaction executor shared with unrelated long-running tasks stalls every writer behind the slowest task.** Keep it dedicated to Room, and do not escape the transaction context with `withContext(...)` mid-transaction.
- **`ORDER BY` without a matching index costs a full sort of the result set** — visible as `USE TEMP B-TREE FOR ORDER BY`. A composite index must list the equality columns first, then the sort column.
- **Indices are not free.** Each one is written on every insert/update of the indexed columns and adds file size. Add them from measured query plans, not speculatively.
- **`VACUUM` rewrites the entire database file.** It reclaims space after large deletes but needs roughly the database's size in free space and must not run on the main thread. `PRAGMA auto_vacuum` must be set before the database has content.
- **`SELECT *` with a `ByteArray` column pulls every byte** into the result even when nothing reads it.
- **Room's suspend DAO functions are cancellable, but the SQLite statement in flight is not.** Cancelling a coroutine does not abort a running query.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "WAL means multiple writers." | WAL means readers do not block a writer. There is still exactly **one** writer. |
| "Room queries run on a background thread automatically." | `suspend` and `Flow` DAO functions do. A blocking DAO function runs on the caller's thread — 2.x throws on the main thread; 3.x rejects blocking DAOs at compile time. |
| "Adding indices makes the database faster." | It makes matching *reads* faster and every *write* slower. It is a trade you should measure. |
| "A transaction is for correctness only." | It is also the single biggest throughput lever, because it amortises `fsync`. |
| "The database file shrinks when I delete rows." | SQLite marks pages free and reuses them. The file shrinks only on `VACUUM` (or with `auto_vacuum` configured up front). |
| "`withTransaction` runs on `Dispatchers.IO`." | It runs on a thread from Room's transaction executor and confines the block there. That confinement is the point. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Threading model | Main-thread access is rejected by default; executors are explicit | Custom executors are easy to misconfigure into a deadlock |
| WAL | Readers never block on a writer; big latency win on read-heavy UIs | `-wal` growth needs checkpointing; extra files to manage and back up |
| Transactions | Atomicity plus a large throughput win | Hold one too long and you serialise every writer behind it |
| Indices | Turn scans into searches; covering indices avoid table lookups | Write amplification and file growth |
| Statement caching | Repeated DAO calls re-bind instead of re-compile | Dynamic SQL defeats it entirely |
| Observability | `EXPLAIN QUERY PLAN`, `setQueryCallback`, Database Inspector | None of it is on by default |

### 9 · 🎯 When to use / avoid
| Situation | Do | Don't |
|---|---|---|
| Writing more than ~10 rows | wrap in `withTransaction`, chunk at ~500 | loop over single writes |
| A query in a `LazyColumn`'s scroll path | check `EXPLAIN QUERY PLAN`, add a composite index | assume the planner will figure it out |
| A column over ~100 KB | store the bytes in `filesDir`, keep path + hash in the row | a BLOB column |
| Read-heavy UI with a background sync | keep WAL on, keep read transactions short | disable WAL to "simplify" |
| A legacy blocking call you must keep | move it behind a `suspend` wrapper on `Dispatchers.IO` | `allowMainThreadQueries()` |
| Database file much larger than the data | investigate WAL checkpointing first, then consider `VACUUM` off the main thread | schedule `VACUUM` on every launch |

### 10 · 🔍 How to observe it
- `EXPLAIN QUERY PLAN <your sql>` in the Database Inspector's query console. `SCAN` on a hot query is the finding.
- `RoomDatabase.Builder.setQueryCallback { sql, args -> Log.d("RoomSQL", sql) }` — every statement with its bindings, in order.
- Perfetto with an app trace section around the repository call shows transaction duration and whether it overlaps a frame.
- `PRAGMA wal_checkpoint(TRUNCATE)` in the inspector, plus `ls -l databases/` to see `.db`, `.db-wal`, and `.db-shm` sizes.
- `StrictMode` `detectDiskReads()` still catches the paths Room does not own — such as a `SQLiteOpenHelper` a third-party SDK opens.

### 11 · 📚 References
- Room async queries and threading: <https://developer.android.com/training/data-storage/room/async-queries>
- `RoomDatabase.Builder` (executors, journal mode, query callback): <https://developer.android.com/reference/kotlin/androidx/room3/RoomDatabase.Builder>
- SQLite write-ahead logging: <https://www.sqlite.org/wal.html>
- `EXPLAIN QUERY PLAN`: <https://www.sqlite.org/eqp.html> · Query planner: <https://www.sqlite.org/queryplanner.html> · Index optimisation overview: <https://www.sqlite.org/optoverview.html>
- Database Inspector: <https://developer.android.com/studio/inspect/database>

---
## Encrypted storage 🔴

🔴 **`androidx.security:security-crypto` is deprecated.** `security-crypto` reached **1.1.0 stable on 30 July 2025 with every API already marked deprecated** — the deprecation landed in `1.1.0-alpha07` (9 April 2025) with the release-note rationale *"Deprecated all APIs in favour of existing platform APIs and direct use of Android Keystore."* `EncryptedSharedPreferences`, `EncryptedFile`, and `MasterKey` are all in scope. Know them for migrations; do not start new work on them.

### 1 · In one line
Android already encrypts app-private storage at rest with File-Based Encryption, so application-level crypto is a *defence-in-depth and key-binding* decision — and the Jetpack wrapper that made it easy is deprecated, leaving Tink + Android Keystore (with Proto DataStore or files for storage) as the supported path.

### 2 · The problem it solves
Some data must be unreadable even to something that can read your app's files: a refresh token in a backup that got restored onto a different device, a health record on a device shared inside a family, a cached document under a compliance regime that mandates application-layer encryption. Rolling your own AES/GCM over `Cipher` is where the classic mistakes live — a reused IV, ECB mode, a key stored in the APK, no authentication tag. Jetpack Security packaged Google Tink and the Android Keystore behind a `SharedPreferences`-shaped API so that the easy path was also the correct one.

### 3 · Why it was designed this way
Jetpack Security's bet was that hiding key management behind `MasterKey` would make it safe. What it hid instead was a set of product decisions that a wrapper cannot make for you:

- **Keystore keys are device-bound.** They do not leave the device and are not part of any backup. Restore ciphertext onto a new device and the key that wraps its data key is simply not there.
- **Keys can be invalidated by security-state changes.** Lock-screen removal, and biometric enrolment changes for keys created with `setInvalidatedByBiometricEnrollment`, permanently destroy the key. The correct response is product-specific: re-authenticate, re-download, or drop the cache.
- **Key rotation is not automatic.** Rotating means reading with the old key and writing with the new one, which means versioning your ciphertext.
- **StrongBox** (a separate secure element, API 28+) is not universally available, is slower, and has limited key capacity, so it must be a feature check, not an assumption.

None of those are library problems. So the library was deprecated in favour of using the primitives directly, where the decisions are visible.

**The honest baseline: what does app-level encryption actually buy you?** Android has used **File-Based Encryption** since Android 7. App-private storage lives in Credential Encrypted (CE) storage, whose key is derived from the user's lock-screen credential and is only available after the first unlock following boot. So on a locked, non-rooted, verified-boot device, your `filesDir` is *already* encrypted at rest with a key you do not control and an attacker cannot trivially extract.

What app-level encryption adds is narrower and worth stating plainly:
- protection of specific values against **backup/restore and D2D transfer** exfiltration,
- **key binding to user authentication** (`setUserAuthenticationRequired`), so a value is unreadable until the user authenticates again — something FBE alone does not give per-item,
- defence against **other processes that legitimately obtain your files** (a rooted device, a device-admin backup agent, a debuggable build),
- a compliance artefact when a policy requires application-layer encryption regardless of platform behaviour.

What it does **not** buy: protection from a compromised running process (the plaintext is in your heap by definition), from screenshots or logs, from a malicious library inside your own APK, or from a stolen session on the server side.

### 4 · 🏗️ How it works internally
**The deprecated wrapper.** `MasterKey` creates or retrieves an AES-256-GCM key in the Android Keystore under a fixed alias. Tink generates *data* keys and stores that keyset, wrapped by the Keystore key, in a preferences file. `EncryptedSharedPreferences` then encrypts keys deterministically (AES-256-SIV, so the same preference key always yields the same ciphertext and lookup still works) and values non-deterministically (AES-256-GCM). `EncryptedFile` uses Tink's streaming AEAD for file content.

**The replacement path.** Same primitives, assembled explicitly:
1. Generate an AEAD keyset with Tink (`AesGcmKeyManager` / `AeadConfig`).
2. Wrap that keyset with an Android Keystore key via Tink's `AndroidKeystoreKmsClient`, so the keyset at rest is unreadable without the device-bound key.
3. Store the resulting ciphertext wherever you already store data — typically inside a DataStore `Serializer`, which gives you atomic replacement and corruption handling *for free* around the encrypted bytes.

The nice property of doing it in the `Serializer` is that encryption composes with everything DataStore already provides: the `CorruptionException` path now also covers "the key is gone", which is exactly the failure you must design for.

**Direct Boot.** Data needed before first unlock must live in Device Encrypted storage, reached via `Context.createDeviceProtectedStorageContext()`. DE storage is protected by a key not derived from the user credential, so it is available at boot — and correspondingly weaker. Never put secrets there.

**SQLCipher.** For a whole encrypted database, SQLCipher is the established option: it is a SQLite fork that transparently encrypts pages. On Room 2.x you plug it in with `RoomDatabase.Builder.openHelperFactory(SupportOpenHelperFactory(passphraseBytes))`. Its costs are real: a larger APK (native libraries per ABI), a per-page decrypt cost on every read, and the passphrase becomes a key-management problem you solve with the Keystore anyway. A wrong passphrase surfaces as a "file is not a database" error that is indistinguishable from corruption unless you handle it explicitly.
> 🟡 *Room 3 removed `SupportSQLite`, so SQLCipher integration there depends on a driver-level or wrapper-based approach rather than `openHelperFactory`. Verify the current integration story against SQLCipher's and Room's own documentation before planning this work.*

### 5 · Example
```kotlin
// ---------- 🔴 The deprecated shape, for recognition during migration ----------
// val masterKey = MasterKey.Builder(context)
//     .setKeyScheme(MasterKey.KeyScheme.AES256_GCM).build()
// val prefs = EncryptedSharedPreferences.create(
//     context, "secrets", masterKey,
//     EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
//     EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM)

// ---------- ✅ Encryption inside a DataStore Serializer ----------
// Storage concerns (atomic write, corruption handling, Flow) stay with DataStore.
// Crypto concerns (AEAD, key wrapping) stay with Tink + Keystore.
class TinkAeadSerializer<T>(
    private val delegate: Serializer<T>,
    private val aead: Aead,
) : Serializer<T> {

    override val defaultValue: T get() = delegate.defaultValue

    override suspend fun readFrom(input: InputStream): T {
        val ciphertext = input.readBytes()
        if (ciphertext.isEmpty()) return defaultValue
        val plaintext = try {
            aead.decrypt(ciphertext, ASSOCIATED_DATA)
        } catch (e: GeneralSecurityException) {
            // THE case that matters: the Keystore key is gone (restore onto a new
            // device, lock-screen removed, biometrics re-enrolled). Surfacing it as
            // CorruptionException routes it to the CorruptionHandler, which resets
            // to defaults — and the app then re-authenticates. It is NOT a crash.
            throw CorruptionException("Encryption key unavailable; secrets must be re-established", e)
        }
        return delegate.readFrom(ByteArrayInputStream(plaintext))
    }

    override suspend fun writeTo(t: T, output: OutputStream) {
        val plaintext = ByteArrayOutputStream().also { delegate.writeTo(t, it) }.toByteArray()
        output.write(aead.encrypt(plaintext, ASSOCIATED_DATA))
    }

    private companion object {
        // Associated data is authenticated but not encrypted: it binds the
        // ciphertext to this file, so a blob cannot be swapped in from elsewhere.
        val ASSOCIATED_DATA = "user_secrets_v1".toByteArray()
    }
}

// ❌ WRONG: excluded from nothing. Auto Backup uploads the ciphertext, the
//    Keystore key does not travel with it, and every restored user gets a
//    permanent decryption failure on first launch.
// ✅ RIGHT: keep non-recoverable ciphertext out of backups entirely.
```
```xml
<!-- res/xml/data_extraction_rules.xml — API 31+ replaced fullBackupContent.
     cloud-backup and device-transfer are configured SEPARATELY: excluding
     from one does not exclude from the other. -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="file" path="datastore/user_secrets.pb" />
        <exclude domain="sharedpref" path="secrets.xml" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="file" path="datastore/user_secrets.pb" />
    </device-transfer>
</data-extraction-rules>
```
> 🟡 *Tink's exact factory/KMS-client class names have changed across Tink major versions. Build the `Aead` per the Tink documentation for the version you depend on rather than copying names from any guide.*

### 6 · ⚠️ Caveats & gotchas
- **Backup + Keystore is the number-one production failure.** Ciphertext restores; the key does not. Users see a hard failure on first launch after switching devices. Exclude the data, or make it server-recoverable.
- **`allowBackup` and `dataExtractionRules` are different switches with different scopes.** API 31+ splits cloud backup from device-to-device transfer; configure both.
- **Key invalidation is a normal event, not an exception path.** Removing the lock screen destroys keys created as auth-bound. Your code must have a defined recovery, not a crash.
- **Deprecated does not mean removed** — `security-crypto` 1.1.0 still works. But it will not gain fixes, and its Tink version is frozen relative to what you would choose today.
- **Never log crypto failures with the plaintext, the key alias, or the associated data.** The failure category is enough.
- **StrongBox must be feature-detected** (`FEATURE_STRONGBOX_KEYSTORE`) and fall back gracefully; it is also markedly slower per operation.
- **SQLCipher makes the whole database opaque to Database Inspector**, which changes how you debug for the rest of the project's life.
- **Encryption defeats compression and delta updates** for the encrypted bytes. A large encrypted file syncs and backs up as a whole every time.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`EncryptedSharedPreferences` is still the recommended way to store tokens." | It has been deprecated since April 2025. The supported direction is the platform primitives — Keystore, with Tink for AEAD — over modern storage. |
| "Without app-level encryption, my data is in plaintext on disk." | Android has used File-Based Encryption since Android 7; CE storage is already encrypted with a credential-derived key. App-level crypto adds specific properties, not "encryption where there was none". |
| "Encrypted means restore-safe." | It means the opposite. Encryption bound to a device key makes restore *less* safe unless you plan for it. |
| "Keystore protects my key from a rooted device." | Hardware-backed Keystore keeps the key material out of reach, but a rooted device can ask *your app* to perform the decryption. Keystore protects the key, not the plaintext. |
| "SQLCipher and a Keystore passphrase means the database is safe at runtime." | While the database is open, the pages are decrypted in your process's memory. |
| "AES is AES; the mode doesn't matter much." | Mode and IV handling are the whole thing. Use an authenticated mode (GCM) with unique IVs — which is exactly what Tink enforces so you cannot get it wrong. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Threat coverage | Real protection against backup exfiltration and offline file access | Zero protection against a compromised running process |
| Key management | Hardware-backed, non-exportable, optionally auth-bound | Device-bound: restore, lock-screen changes, and re-enrolment destroy access |
| Jetpack wrapper | Made the correct primitives one call away | 🔴 Deprecated; inherits every `SharedPreferences` limitation on top |
| Tink directly | Modern AEAD, misuse-resistant API, key rotation support | You now own assembly, versioning, and rotation |
| SQLCipher | Whole-database encryption with a familiar API | APK size (native libs), per-page cost, opaque to tooling, Room 3 story unclear |
| Cost of doing nothing | FBE already covers a lot | Nothing survives a restore-to-new-device scenario you never designed |

### 9 · 🎯 When to use / avoid
| Situation | Do | Not |
|---|---|---|
| A refresh token | Keystore-wrapped AEAD, excluded from backup, with a defined re-auth path | `EncryptedSharedPreferences` 🔴 |
| A cache of public content | rely on FBE; skip app-level crypto | encrypting for reassurance and paying the cost forever |
| Health/financial records under policy | Tink + Keystore for values, or SQLCipher for the whole DB | hand-rolled `Cipher` code |
| Data that must be readable before first unlock (Direct Boot) | DE storage via `createDeviceProtectedStorageContext()`, non-secret data only | putting secrets in DE storage |
| Existing `EncryptedSharedPreferences` in production | migrate behind an interface, read-old/write-new, with a fallback if the key is gone | a big-bang rewrite that assumes decryption always succeeds |
| A value that must require user presence | a Keystore key with `setUserAuthenticationRequired(true)` | checking a biometric result and then reading an unbound key |

### 10 · 🔍 How to observe it
- **Test restore, not just backup.** `adb shell bmgr backupnow <pkg>` then wipe and restore, or use a second device with D2D transfer. This is the only way to catch the Keystore/backup failure before users do.
- Remove and re-add the device lock screen, and re-enrol a fingerprint, then relaunch — this reproduces key invalidation deterministically.
- Count crypto failures by *category* (key missing, key invalidated, data corrupt) in your existing telemetry, never with payloads.
- `adb shell dumpsys package <pkg> | findstr /i backup` to confirm what your manifest actually declares.
- Confirm your dependency's deprecation status in the AndroidX release notes before adding it, rather than after.

### 11 · 📚 References
- Security library release notes (the deprecation entry): <https://developer.android.com/jetpack/androidx/releases/security>
- `EncryptedSharedPreferences` (deprecated): <https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences> · `EncryptedFile`: <https://developer.android.com/reference/androidx/security/crypto/EncryptedFile>
- Android Keystore system: <https://developer.android.com/privacy-and-security/keystore>
- `KeyGenParameterSpec.Builder` (auth binding, StrongBox): <https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder>
- Platform cryptography guidance: <https://developer.android.com/privacy-and-security/cryptography>
- Google Tink: <https://developers.google.com/tink>
- File-Based Encryption (CE vs DE): <https://source.android.com/docs/security/features/encryption/file-based> · Direct Boot: <https://developer.android.com/privacy-and-security/direct-boot>
- SQLCipher for Android: <https://www.zetetic.net/sqlcipher/sqlcipher-for-android/>
- Token-storage design continues in [23 · Authentication & Identity](23-authentication-and-identity.md).

---

## Paging 3

🟠 **Depends:** the right answer for unbounded lists, and disproportionate ceremony for anything bounded.

### 1 · In one line
Paging 3 turns "load a page, track its state, survive rotation, invalidate on write, and reconcile network with database" into a small set of types — at the price of a learning curve that is genuinely steep and worth acknowledging before you adopt it.

### 2 · The problem it solves
Every hand-written endless-scroll implementation re-derives the same six mechanisms, and gets at least two of them wrong: page-key bookkeeping, a `isLoading` flag that races with fast scrolling, duplicate requests when two scroll events fire in the same frame, retry-and-error rows, surviving configuration change without re-fetching page one, and — for offline-capable apps — deciding whether the list renders from the network or the database. Add "the database changed, so page 3 is now wrong" and it stops being a UI problem and becomes a cache-coherence problem.

### 3 · Why it was designed this way
Two decisions explain the whole API shape:

- **`PagingData` is a stream of events, not a list.** It carries insert/drop/state events for a *generation* of loaded pages. That is what allows loaded pages to be dropped from memory when they scroll far out of view, and what makes `PagingData` fundamentally not re-collectable — replaying a stream of deltas twice is meaningless. That single property is why `cachedIn` exists.
- **`RemoteMediator` writes to the database; it does not return items.** In an offline-first app the database must be the single source of truth (§[Offline-first & sync](#offline-first--sync)). If the mediator returned items, you would have two lists to reconcile. Instead it fetches, writes into Room inside a transaction, and Room's `PagingSource` invalidation delivers the new data to the UI through the same path a local edit would take.

### 4 · 🏗️ How it works internally
**Generations.** A `Pager` builds a `PagingSource` from your factory and drives it through an internal page fetcher. That fetcher plus its loaded pages is a **generation**. When the `PagingSource` invalidates — Room does this on table invalidation (§[Room's `InvalidationTracker`](#rooms-invalidationtracker)) — the fetcher creates a *new* `PagingSource` and a new generation, using the current position as the initial key so the user's scroll position is approximately preserved.

**`PagingSource.load`.** Called with `LoadParams.Refresh`, `.Prepend`, or `.Append`. You return `LoadResult.Page(data, prevKey, nextKey, itemsBefore, itemsAfter)`, `LoadResult.Error`, or `LoadResult.Invalid` (meaning "my snapshot is stale, throw this generation away"). `getRefreshKey(state)` maps the user's current position back to a key for the next refresh.

**`cachedIn` — the rule and the reason.** `PagingData` transformations (`map`, `filter`, `insertSeparators`) are applied **per collector, per event**. Collecting the same `Flow<PagingData<T>>` twice — which happens on every configuration change if the flow is not cached — attempts to collect the underlying page-event flow twice and fails with an `IllegalStateException` about collecting twice from the page-event flow. `cachedIn(viewModelScope)` multicasts the events into a replayable cache tied to a `CoroutineScope`, so:
- rotation re-collects from the cache instead of re-fetching page one, and
- transformations placed **before** `cachedIn` run once, while transformations placed **after** it run per collector.

Hence the ordering rule: put expensive, deterministic mapping *before* `cachedIn`; put presentation-only work (separators that depend on UI state) *after*.

> 💡 **Mental model for `RemoteMediator` vs `PagingSource`:** `RemoteMediator` never hands items to the UI. It is a background stock clerk that fetches boxes from the delivery truck (network) and stacks them onto the warehouse shelves (Room) inside a single transaction. `PagingSource` is the front-of-house conveyor belt reading exclusively from those shelves; when the stock clerk finishes stacking a pallet, `InvalidationTracker` rings the bell and a new `PagingSource` generation streams the updated shelf contents to the screen.

- **`RemoteMediator.load(loadType, state)`** returns `MediatorResult.Success(endOfPaginationReached)` or `MediatorResult.Error`. `initialize()` returns `LAUNCH_INITIAL_REFRESH` or `SKIP_INITIAL_REFRESH` — the hook where you decide whether the local cache is fresh enough to skip a network round trip on launch. Remote keys (the server cursor for each page) must be written in the **same transaction** as the rows, or a crash between the two leaves the keys and the data disagreeing, which manifests as pages that repeat or vanish.
- **`LoadState`.** `CombinedLoadStates` exposes `refresh`, `prepend`, `append`, each `Loading`, `NotFound`-style `NotLoading(endOfPaginationReached)`, or `Error(throwable)`, and separately for `source` (the `PagingSource`) and `mediator` (the `RemoteMediator`). "Show the empty state" is correctly expressed as *refresh is `NotLoading`, not an error, and `itemCount == 0`* — not as "the list is empty".
- **Placeholders.** `enablePlaceholders = true` requires the `PagingSource` to report `itemsBefore`/`itemsAfter` (Room's generated source can, because it knows `COUNT(*)`); items not yet loaded arrive as `null`. It gives a correctly sized scrollbar and no layout jump, at the cost of nullable item types throughout the UI. Network sources usually cannot supply counts, so placeholders are usually off.
- **UI integration.** In Compose, `collectAsLazyPagingItems()` returns `LazyPagingItems<T>`; you index it inside a `LazyColumn` and supply a stable key via `itemKey`. Accessing an index is what triggers loading.

### 5 · Example
```kotlin
class MessagesViewModel(db: AppDatabase, api: MessagesApi, chatId: Long) : ViewModel() {

    val messages: Flow<PagingData<MessageUiModel>> = Pager(
        config = PagingConfig(
            pageSize = 40,
            // prefetchDistance defaults to pageSize; raise it for fast scrolling.
            prefetchDistance = 20,
            // Placeholders need a count. Room's PagingSource can supply one,
            // but every item type in the UI then becomes nullable.
            enablePlaceholders = false,
            // initialLoadSize defaults to 3 * pageSize. Oversized initial loads
            // are a common "first frame is slow" cause.
            initialLoadSize = 80,
        ),
        remoteMediator = MessagesRemoteMediator(chatId, api, db),
        pagingSourceFactory = { db.messages().pagingSource(chatId) },
    ).flow
        // BEFORE cachedIn: runs once per generation, shared by all collectors.
        .map { paging -> paging.map { it.toUiModel() } }
        // cachedIn is what makes rotation free and makes double collection legal.
        .cachedIn(viewModelScope)

    // ❌ BROKEN: transforming AFTER cachedIn and then exposing the SAME flow to
    //    two collectors re-runs the transformation per collector; and without any
    //    cachedIn at all, the second collection throws
    //    "Attempt to collect twice from pageEventFlow".
}

@OptIn(ExperimentalPagingApi::class)
class MessagesRemoteMediator(
    private val chatId: Long,
    private val api: MessagesApi,
    private val db: AppDatabase,
) : RemoteMediator<Int, MessageEntity>() {

    override suspend fun initialize(): InitializeAction {
        val lastSync = db.syncState().lastSyncMillis(chatId) ?: return InitializeAction.LAUNCH_INITIAL_REFRESH
        val fresh = System.currentTimeMillis() - lastSync < TimeUnit.MINUTES.toMillis(5)
        return if (fresh) InitializeAction.SKIP_INITIAL_REFRESH else InitializeAction.LAUNCH_INITIAL_REFRESH
    }

    override suspend fun load(
        loadType: LoadType,
        state: PagingState<Int, MessageEntity>,
    ): MediatorResult {
        val cursor: String? = when (loadType) {
            LoadType.REFRESH -> null
            LoadType.PREPEND -> return MediatorResult.Success(endOfPaginationReached = true)
            LoadType.APPEND -> db.remoteKeys().cursorFor(chatId)
                ?: return MediatorResult.Success(endOfPaginationReached = true)
        }

        return try {
            val page = api.messages(chatId, cursor, state.config.pageSize)
            // ONE transaction for rows + keys. Split them and a crash between the
            // two writes leaves pagination permanently inconsistent.
            db.withTransaction {
                if (loadType == LoadType.REFRESH) {
                    db.messages().deleteForChat(chatId)
                    db.remoteKeys().clear(chatId)
                }
                db.messages().upsertAll(page.items.map { it.toEntity() })
                db.remoteKeys().save(RemoteKey(chatId, page.nextCursor))
                db.syncState().touch(chatId, System.currentTimeMillis())
            }
            MediatorResult.Success(endOfPaginationReached = page.nextCursor == null)
        } catch (e: IOException) {
            MediatorResult.Error(e)      // surfaced as loadState.mediator.append
        } catch (e: HttpException) {
            MediatorResult.Error(e)
        }
    }
}

@Composable
fun MessagesList(items: LazyPagingItems<MessageUiModel>) {
    val refresh = items.loadState.refresh
    when {
        refresh is LoadState.Loading && items.itemCount == 0 -> FullScreenSpinner()
        refresh is LoadState.Error -> ErrorState(refresh.error) { items.retry() }
        // Empty is NOT "itemCount == 0" alone — that is also true while loading.
        refresh is LoadState.NotLoading && items.itemCount == 0 -> EmptyState()
        else -> LazyColumn {
            items(count = items.itemCount, key = items.itemKey { it.id }) { index ->
                items[index]?.let { MessageRow(it) }   // null only when placeholders are on
            }
            if (items.loadState.append is LoadState.Loading) item { AppendSpinner() }
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Forgetting `cachedIn` fails at *runtime*, on rotation, with an exception about collecting the page-event flow twice.** It is the single most common Paging bug and it will not appear in a test that collects once.
- **Transform order around `cachedIn` changes both cost and correctness.** Work placed after it runs per collector.
- **Remote keys and rows must share a transaction.** Otherwise a crash mid-write corrupts pagination in a way that only a cache wipe fixes.
- **Room `PagingSource` + table invalidation means any write to the table restarts the generation.** A background sync writing continuously can make a list feel like it is constantly reloading.
- **An unstable server sort duplicates and drops items.** Cursor pagination over a mutable `ORDER BY updated_at` needs a tiebreaker (`updated_at, id`) or pages overlap.
- **`initialLoadSize` defaults to 3 × `pageSize`.** That is three pages of work before the first frame; tune it deliberately.
- **`itemKey` matters.** Without a stable key, Compose recomposes and loses scroll state across generations.
- **Placeholders make every item nullable** through your entire UI layer. That is a large ergonomic cost for a scrollbar.
- **Paging does not deduplicate items for you.** If the server returns an item on two pages, it appears twice.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Paging is for network lists." | A 50,000-row local Room table is an equally good fit, with no network involved. |
| "`RemoteMediator` returns the items to show." | It writes to the database. The `PagingSource` over that database produces the items. |
| "`cachedIn` is a performance optimisation." | It is a correctness requirement whenever the flow is collected more than once — which rotation guarantees. |
| "`PagingData` is a list." | It is a stream of page events for one generation. There is no `size`, and it cannot be replayed without a cache. |
| "`itemCount == 0` means empty." | It is also 0 while the initial refresh is loading. The empty state needs `refresh is NotLoading` as well. |
| "Placeholders are free scroll-bar accuracy." | They require item counts from the source and make every item nullable downstream. |
| "Paging 3 is easy once you've read the docs." | It is the steepest-learning-curve library in Jetpack. For a bounded list, a plain `Flow<List<T>>` is the better engineering decision. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Memory | Bounded working set regardless of dataset size; far pages are dropped | Bookkeeping (keys, generations, states) has real cognitive cost |
| Correctness | Request deduplication, retry, and rotation survival are handled | `cachedIn` and transform ordering are runtime-only failures |
| Offline-first | `RemoteMediator` + Room is a genuinely good architecture | Remote-key bugs are subtle and usually only reproduce with real network flakiness |
| Compose integration | `collectAsLazyPagingItems()` is a two-line adoption | `LoadState` handling is verbose and easy to get subtly wrong |
| Testing | `asSnapshot { }` and `TestPager` are first-class | Testing a `RemoteMediator` still needs a fake API plus an in-memory database |
| Fit | Excellent above a few hundred items | Disproportionate below that; a plain list is less code and fewer bugs |

### 9 · 🎯 When to use / avoid
| Situation | Use | Instead of |
|---|---|---|
| A feed, chat history, search results, or log viewer | Paging 3 | `Flow<List<T>>` with a growing `LIMIT` |
| A large local table with no network | `Pager` over Room's `PagingSource` only | Paging + a `RemoteMediator` you do not need |
| Network + local cache that must work offline | `RemoteMediator` writing into Room | caching pages in memory in the ViewModel |
| ≤ a few hundred items, bounded by the domain | a plain `Flow<List<T>>` | Paging 3 |
| An API with offset-only pagination and mutable ordering | fix the API (cursors + a tiebreaker) first | building on a source that cannot paginate stably |

### 10 · 🔍 How to observe it
- `items.loadState` logged as a whole in debug builds shows exactly which of source/mediator × refresh/prepend/append is stuck.
- `paging-testing`: `flow.asSnapshot { scrollTo(index) }` gives you the realised list after simulated scrolling; `TestPager` drives a `PagingSource` directly so you can assert on `LoadResult` without any UI.
- `RoomDatabase.Builder.setQueryCallback` shows the `LIMIT`/`OFFSET` queries Room's generated paging source issues — this is how you confirm your index covers them.
- Count generations by logging in `pagingSourceFactory`; a factory called repeatedly means something is invalidating the table on every sync tick.

### 11 · 📚 References
- Paging library overview: <https://developer.android.com/topic/libraries/architecture/paging/v3-overview>
- Loading and displaying paged data: <https://developer.android.com/topic/libraries/architecture/paging/v3-paged-data>
- Transforming data streams (and where `cachedIn` belongs): <https://developer.android.com/topic/libraries/architecture/paging/v3-transform>
- Network + database with `RemoteMediator`: <https://developer.android.com/topic/libraries/architecture/paging/v3-network-db>
- Managing and presenting load states: <https://developer.android.com/topic/libraries/architecture/paging/load-state>
- Testing: <https://developer.android.com/topic/libraries/architecture/paging/test> · `TestPager`: <https://developer.android.com/reference/androidx/paging/testing/TestPager>
- `PagingSource`: <https://developer.android.com/reference/kotlin/androidx/paging/PagingSource> · `RemoteMediator`: <https://developer.android.com/reference/kotlin/androidx/paging/RemoteMediator> · `LazyPagingItems`: <https://developer.android.com/reference/kotlin/androidx/paging/compose/LazyPagingItems>

---

## Files & storage

🟢 **Do this:** let *ownership* choose the API. Bytes the user should keep are user bytes; everything else is yours and lives in the sandbox.

### 1 · In one line
Scoped storage — introduced in **API 29** and **enforced from API 30** — replaced "the app can read the whole SD card" with three explicit contracts: app-private directories that need no permission, `MediaStore` for user media, and SAF for user-chosen documents.

### 2 · The problem it solves
Under legacy `READ/WRITE_EXTERNAL_STORAGE`, a single permission grant let any app enumerate and read every other app's files on shared storage. The user-visible consequences were concrete: uninstalling an app left orphaned directories at the root of shared storage forever, users could not tell which files belonged to which app, and any app with the permission could quietly index the user's entire photo library. There was also no way to say "this file belongs to the user" versus "this file is my cache".

### 3 · Why it was designed this way
The platform separated **ownership** from **location**:

- Files the app owns live in an app-private directory keyed to the app's Linux UID. No permission is required — nobody else can read them, and the OS deletes them on uninstall.
- Files the *user* owns live in shared collections, mediated by `MediaStore` or a `DocumentsProvider`. The app gets access to what it created, or to what the user explicitly picked, and the file survives uninstall.

Enforcement was staged deliberately: API 29 introduced scoped storage with `requestLegacyExternalStorage` as an opt-out so the ecosystem could migrate; API 30 ignores that flag. That two-release ramp is the platform's standard compatibility pattern and it is why so much surviving code still contains legacy branches.

### 4 · 🏗️ How it works internally
**App-private directories** (no permission, ever):

| Accessor | Path shape | Backed up? | Deleted on uninstall | Use for |
|---|---|---|---|---|
| `filesDir` | `/data/user/<u>/<pkg>/files` | yes, per your rules | yes | durable app data |
| `cacheDir` | `…/<pkg>/cache` | no | yes | re-creatable data; **the OS may delete it at any time** |
| `noBackupFilesDir` | `…/<pkg>/no_backup` | **no** | yes | data that must not restore onto another device |
| `codeCacheDir` | `…/<pkg>/code_cache` | no | yes | compiled/generated code; cleared on app update |
| `getExternalFilesDir(type)` | `…/Android/data/<pkg>/files` | optionally | yes | large app data; visible to the user via a file manager |
| `getExternalCacheDir()` | `…/Android/data/<pkg>/cache` | no | yes | large disposable data |

**`MediaStore`** is a platform `ContentProvider` over an index of media. You `insert` a row with `DISPLAY_NAME`, `MIME_TYPE`, and `RELATIVE_PATH` (e.g. `Pictures/MyApp`) — you never construct a filesystem path. The provider decides where the bytes live and hands you a `content://` URI to write through. `IS_PENDING = 1` during the write hides the half-written item from other apps; clearing it publishes. An app can always read and modify the media *it* created; touching other apps' media needs `READ_MEDIA_IMAGES`/`VIDEO`/`AUDIO` (API 33+ split the old blanket permission) and, for edits, a user-confirmed `MediaStore.createWriteRequest`.

**SAF** covers everything that is not media. `ACTION_OPEN_DOCUMENT`/`ACTION_CREATE_DOCUMENT`/`ACTION_OPEN_DOCUMENT_TREE` show the system picker; the user's choice returns a URI backed by a `DocumentsProvider` (local storage, Drive, a USB drive — the app cannot tell and should not care). Access lasts for the process unless you call `contentResolver.takePersistableUriPermission(uri, flags)`, which survives reboot. There is a per-app cap on persisted grants, so long-lived apps must release grants they no longer need.
> 🟡 *The exact persisted-URI-grant cap has changed across releases. Treat it as "a few hundred" and release stale grants rather than relying on a specific number.*

**`FileProvider`** goes the other way: it publishes selected app-private files as `content://` URIs so you can share them with another app via `Intent` + `FLAG_GRANT_READ_URI_PERMISSION`. Sending a `file://` URI instead throws `FileUriExposedException` on API 24+.

**`MANAGE_EXTERNAL_STORAGE`** ("All files access") restores broad access. It is gated behind a Settings toggle *and* Google Play policy, which restricts it to apps whose core purpose requires it — file managers, backup/restore tools, anti-virus, and a small number of similar categories. Requesting it for convenience is a review risk with a real chance of removal.

**Cache eviction.** `cacheDir` and `getExternalCacheDir()` are reclaimed by the OS under storage pressure, oldest-app-first, without notifying you. `StorageManager.getAllocatableBytes()` reports how much space could be freed for you by evicting other apps' caches, and `allocateBytes()` asks the system to actually do it before a large download. `setCacheBehaviorGroup`/`setCacheBehaviorTombstone` let you influence how a directory is treated.

**Backup.** Auto Backup uploads app data to the user's cloud account within a documented per-app quota (25 MB at the time of writing) and also drives device-to-device transfer. `android:dataExtractionRules` (API 31+) replaced `android:fullBackupContent` and — importantly — configures **cloud backup and device transfer separately**, so an `<exclude>` in one does not apply to the other.

### 5 · Example
```kotlin
// ---------- Saving a user-visible photo (API 29+) ----------
suspend fun saveUserPhoto(context: Context, jpeg: ByteArray): Uri = withContext(Dispatchers.IO) {
    val resolver = context.contentResolver
    val values = ContentValues().apply {
        put(MediaStore.Images.Media.DISPLAY_NAME, "receipt-${System.currentTimeMillis()}.jpg")
        put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg")
        // RELATIVE_PATH, never an absolute path. The provider owns the layout.
        put(MediaStore.Images.Media.RELATIVE_PATH, "${Environment.DIRECTORY_PICTURES}/Receipts")
        // Hides the item until the bytes are fully written.
        put(MediaStore.Images.Media.IS_PENDING, 1)
    }

    val uri = resolver.insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values)
        ?: error("MediaStore rejected the insert")

    try {
        resolver.openOutputStream(uri)?.use { it.write(jpeg) } ?: error("No output stream")
        resolver.update(uri, ContentValues().apply {
            put(MediaStore.Images.Media.IS_PENDING, 0)
        }, null, null)
        uri
    } catch (e: IOException) {
        // Leaving a pending row behind is a leak the user can never clean up.
        resolver.delete(uri, null, null)
        throw e
    }
}

// ---------- Keeping SAF access across reboots ----------
class DocumentPicker(private val context: Context) {
    fun onPicked(uri: Uri) {
        context.contentResolver.takePersistableUriPermission(
            uri,
            Intent.FLAG_GRANT_READ_URI_PERMISSION or Intent.FLAG_GRANT_WRITE_URI_PERMISSION,
        )
    }

    // Grants are a finite resource. Release what you no longer need.
    fun releaseStale(keep: Set<Uri>) {
        context.contentResolver.persistedUriPermissions
            .map { it.uri }
            .filterNot { it in keep }
            .forEach {
                context.contentResolver.releasePersistableUriPermission(
                    it,
                    Intent.FLAG_GRANT_READ_URI_PERMISSION or Intent.FLAG_GRANT_WRITE_URI_PERMISSION,
                )
            }
    }
}

// ---------- Asking for space before a large download ----------
suspend fun ensureSpace(context: Context, needed: Long): Boolean = withContext(Dispatchers.IO) {
    val sm = context.getSystemService(StorageManager::class.java)
    val uuid = sm.getUuidForPath(context.cacheDir)
    // Includes space the system COULD reclaim from other apps' caches.
    if (sm.getAllocatableBytes(uuid) < needed) return@withContext false
    sm.allocateBytes(uuid, needed)   // actually performs the eviction
    true
}

// ❌ WRONG: a file:// URI to another app throws FileUriExposedException (API 24+).
// val share = Intent(Intent.ACTION_SEND).putExtra(Intent.EXTRA_STREAM, Uri.fromFile(f))

// ✅ RIGHT: FileProvider + an explicit, temporary grant.
fun shareExport(context: Context, export: File): Intent {
    val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", export)
    return Intent(Intent.ACTION_SEND).apply {
        type = "application/pdf"
        putExtra(Intent.EXTRA_STREAM, uri)
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`cacheDir` can vanish mid-session.** Code that writes then reads later must handle the file being gone, not assume it.
- **`getExternalFilesDir()` is deleted on uninstall.** It is *not* where user documents belong, despite living under a path the user can browse.
- **A pending `MediaStore` row that is never cleared is invisible garbage** the user cannot delete. Always clean up on failure.
- **`MANAGE_EXTERNAL_STORAGE` 🔺 is a Play policy risk**, not just a permission. Apps have been removed for requesting it without a qualifying purpose.
- **SAF URIs are opaque and provider-defined.** Do not parse them, do not assume a filesystem path, and expect a `SecurityException` after a reboot if you never persisted the grant.
- **`FileProvider` needs correct `<paths>` XML**; a mismatch is an `IllegalArgumentException` at share time, not at build time.
- **Backup rules for cloud and device transfer are separate.** Excluding from `<cloud-backup>` alone still transfers the data via D2D.
- **Media scanning is not instant.** A file written directly to shared storage (legacy path) is not in `MediaStore` until scanned; use the provider so it is indexed at insert.
- **`READ_MEDIA_*` split at API 33 and gained a "selected photos" partial-access mode at API 34**, so the permission result is no longer a simple yes/no.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "External storage means an SD card." | On almost all modern devices it is emulated storage on the same physical flash. "External" describes the access model, not the hardware. |
| "I need a storage permission to save my own files." | App-private directories require no permission at all, and `MediaStore` inserts of your own media do not either. |
| "Scoped storage arrived with Android 11." | It arrived with **API 29** (Android 10) and became **unavoidable** at API 30 when `requestLegacyExternalStorage` began to be ignored. |
| "`getExternalFilesDir()` is 'user storage'." | It is app-scoped storage that happens to be browsable. It disappears on uninstall. |
| "SAF is just a file picker." | It is a provider abstraction: the URI may be backed by cloud storage with no local bytes at all. |
| "Auto Backup covers everything unless I disable it." | It has a quota, excludes `noBackupFilesDir` and caches, and — since API 31 — has separate cloud and device-transfer rule sets. |
| "`FileProvider` is only for sharing." | It is the general mechanism for exposing private files as URIs, including to a `PdfRenderer` or an editing intent. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Privacy model | Users can finally reason about who has their files | Every legacy file path in your codebase needs a URI rewrite |
| Permissions | Most apps need none for their own data | The `READ_MEDIA_*` matrix (33 split, 34 partial access) is genuinely fiddly |
| Uninstall hygiene | The OS cleans app-scoped storage automatically | Also means `getExternalFilesDir()` is wrong for user documents |
| `MediaStore` | Media is indexed, thumbnailed, and visible in system apps | Provider round trips are slower than direct file I/O |
| SAF | Works transparently across local, USB, and cloud providers | Provider behaviour varies; capabilities are not uniform |
| Caches | The OS reclaims space without killing your app | Data can vanish at any moment, silently |

### 9 · 🎯 When to use / avoid
| The bytes are… | Put them in | Not |
|---|---|---|
| your app's durable data | `filesDir` (+ a database row for metadata) | shared storage |
| re-downloadable | `cacheDir` / `getExternalCacheDir()` | `filesDir`, which counts against backup and never gets reclaimed |
| non-recoverable and device-bound (encrypted blobs) | `noBackupFilesDir` + explicit `<exclude>` rules | anywhere Auto Backup can reach |
| a photo/video/recording the user made | `MediaStore` + `RELATIVE_PATH` | `getExternalFilesDir()` |
| a document the user chose | SAF + `takePersistableUriPermission` | a remembered absolute path |
| something you send to another app | `FileProvider` + a URI grant | `Uri.fromFile()` |
| genuinely everything on the device | 🔺 `MANAGE_EXTERNAL_STORAGE` — only with a Play-qualifying core purpose | convenience |

### 10 · 🔍 How to observe it
- **Device Explorer** in Android Studio for the real `files/`, `cache/`, `databases/`, `no_backup/` contents and sizes.
- `adb shell dumpsys diskstats` and Settings → Apps → *your app* → Storage for what the user sees.
- `adb shell content query --uri content://media/external/images/media --projection _display_name:relative_path:is_pending` to confirm your inserts landed correctly and nothing is stuck pending.
- Backup round trip: `adb shell bmgr backupnow <pkg>`, wipe data, restore, and verify the exclusions did what you intended.
- Fill the device to near-full and confirm your app behaves when `cacheDir` is emptied under it.

### 11 · 📚 References
- Storage overview: <https://developer.android.com/training/data-storage> · App-specific storage: <https://developer.android.com/training/data-storage/app-specific>
- Shared storage: <https://developer.android.com/training/data-storage/shared> · Media: <https://developer.android.com/training/data-storage/shared/media> · Documents & other files (SAF): <https://developer.android.com/training/data-storage/shared/documents-files>
- Storage updates in Android 11 (scoped-storage enforcement): <https://developer.android.com/about/versions/11/privacy/storage> · Android 10 privacy changes: <https://developer.android.com/about/versions/10/privacy/changes>
- All files access and its policy gate: <https://developer.android.com/training/data-storage/manage-all-files>
- `FileProvider`: <https://developer.android.com/reference/androidx/core/content/FileProvider> · `MediaStore.MediaColumns`: <https://developer.android.com/reference/android/provider/MediaStore.MediaColumns> · `StorageManager`: <https://developer.android.com/reference/android/os/storage/StorageManager>
- `DocumentsProvider` guide: <https://developer.android.com/guide/topics/providers/document-provider>
- Back up user data with Auto Backup: <https://developer.android.com/identity/data/autobackup> · Android 12 backup/restore changes: <https://developer.android.com/about/versions/12/backup-restore> · Testing backup: <https://developer.android.com/guide/topics/data/testingbackup>

---
## Firestore & cloud data

🟠 **Depends:** superb when your data model is documents you read by key, actively harmful when it is relational data you need to query flexibly.

### 1 · In one line
Firestore is a hosted document database whose client SDK doubles as an offline cache and a realtime sync engine — which makes it feel like a local database until you hit its query model, its pricing model, or the fact that **security rules, not your client code, are the authorization layer**.

### 2 · The problem it solves
For a team without a backend, Firestore collapses "design an API, run servers, implement auth, build a sync protocol, handle offline" into a client library and a rules file. Writes made offline are queued and replayed; listeners push server changes to every connected client; the same code path serves cached and live data. For collaborative and realtime products, that is a large amount of infrastructure you do not build.

### 3 · Why it was designed this way
Every constraint follows from one commitment: **query cost must scale with the size of the result set, not the size of the collection.** Firestore refuses to run any query it cannot serve from an index. That single rule explains the whole shape of the API:

- **No `OR` across arbitrary fields, no `LIKE`, no joins, no aggregate `GROUP BY`** — none of those can be served by a simple index scan.
- **Composite indexes are mandatory and explicit**: a query filtering on one field and ordering by another needs an index that the console will offer to create for you, from a link in the error message.
- **Inequality filters were historically restricted to a single field**, because a range scan can only be efficient on one dimension of an index.
- **Cursor pagination, not offset.** `startAfter(lastDocumentSnapshot)` jumps straight into the index. `offset(n)` still *reads and bills* the n documents it skips — so offset pagination gets linearly more expensive as the user scrolls.

Denormalization is not a workaround here; it is the intended design. You store the data in the shape you read it, and you accept fan-out writes to keep the copies consistent.

### 4 · 🏗️ How it works internally
**The data model.** A database holds *collections*; a collection holds *documents* (keyed maps); a document may hold *subcollections*. Subcollections are not fetched with the parent — that is what makes deep nesting cheap. Documented limits worth designing against: a document is capped at **1 MiB**, subcollections may nest **100** deep, maps/arrays **20** levels, and an indexed field value over **1,500 bytes** is truncated (queries touching truncated values may return inconsistent results).

**Offline persistence.** On Android it is **enabled by default**. The SDK keeps a local cache of every document it has received, plus a queue of local mutations. Reads are served from the cache immediately; writes apply to the cache immediately and are sent when connectivity returns. `DocumentSnapshot.metadata` tells you the truth: `isFromCache` (this came from the local cache) and `hasPendingWrites` (this value includes a local write the server has not acknowledged). A listener typically fires **twice** for a local write — once optimistically from cache with `hasPendingWrites = true`, once after the server confirms. UI that treats the second emission as a change will flicker.

The cache is size-bounded: the default threshold is **100 MB**, configurable down to a 1 MB minimum or set to `CACHE_SIZE_UNLIMITED` to disable cleanup. Beyond the threshold, Firestore periodically evicts older unused documents. Conflict resolution for the offline queue is **last-write-wins per document**.

- **Listeners vs one-shot gets.** `addSnapshotListener` opens a persistent stream and bills you for the initial result set plus every subsequent changed document. `get()` bills the result set once. `get(Source.CACHE)` reads only locally and bills nothing. A listener left attached to a large collection across a long-lived screen is the most common Firestore cost incident.
- **Transactions and batches.** `runTransaction` reads then writes atomically, retrying on contention — and the transaction block **can execute more than once**, so it must be free of side effects. `WriteBatch` is atomic but does not read. The current documented limits are a **10 MiB maximum API request size**, a **270-second transaction time limit** with 60-second idle expiry, and a maximum of **500 field transformations on a single document** in one commit or transaction.

> 🟡 *Many older articles state a hard "500 writes per batch/transaction" rule. The published limits table now expresses this as a request-size limit plus a 500-**field-transformation**-per-document limit. Check the quotas page for your SDK version before designing around a specific number, and batch conservatively regardless.*

- **Security rules** run on the server, on every request, and are the only authorization boundary that exists. The client SDK is fully controllable by an attacker: it is an HTTPS API with a well-known shape. Rules can read other documents with `get()`/`exists()`, but those reads are themselves billed and count toward the rules' own evaluation limits.
- **Aggregation.** `count()`, `sum()`, and `average()` aggregation queries exist and are billed by index entries scanned rather than by documents returned — much cheaper than fetching a collection to count it, but not free, and not a substitute for a maintained counter at high cardinality.

### 5 · Example
```kotlin
// ---------- Reading: one-shot vs listener is a COST decision ----------
class OrdersRepository(private val db: FirebaseFirestore) {

    // Realtime, and billed for every changed document for as long as it is open.
    fun observeOpenOrders(userId: String): Flow<List<Order>> = callbackFlow {
        val registration = db.collection("orders")
            .whereEqualTo("userId", userId)
            .whereEqualTo("status", "OPEN")
            .orderBy("createdAt", Query.Direction.DESCENDING)
            // Needs a COMPOSITE index on (userId, status, createdAt DESC).
            // Without it the query fails at runtime with a console link to create it.
            .limit(50)
            .addSnapshotListener { snapshot, error ->
                if (error != null) { close(error); return@addSnapshotListener }
                if (snapshot == null) return@addSnapshotListener

                // Local echoes arrive first. Suppress the optimistic emission if
                // the UI must not flicker between local and server values.
                if (snapshot.metadata.hasPendingWrites) return@addSnapshotListener

                trySend(snapshot.toObjects(Order::class.java))
            }
        awaitClose { registration.remove() }   // NOT removing this is the classic leak
    }

    // Cursor pagination. offset(n) would read AND BILL the n skipped documents.
    suspend fun page(userId: String, after: DocumentSnapshot?): QuerySnapshot {
        var q = db.collection("orders")
            .whereEqualTo("userId", userId)
            .orderBy("createdAt", Query.Direction.DESCENDING)
            .limit(20)
        if (after != null) q = q.startAfter(after)
        return q.get().await()
    }

    // Counting without downloading: billed by index entries scanned.
    suspend fun openOrderCount(userId: String): Long =
        db.collection("orders")
            .whereEqualTo("userId", userId)
            .whereEqualTo("status", "OPEN")
            .count()
            .get(AggregateSource.SERVER)
            .await()
            .count

    // Transactions RETRY. The lambda must be pure — no logging side effects,
    // no analytics events, no mutation of anything outside the transaction.
    suspend fun claim(orderId: String, courierId: String) {
        db.runTransaction { txn ->
            val ref = db.collection("orders").document(orderId)
            val snap = txn.get(ref)
            if (snap.getString("courierId") != null) throw AlreadyClaimed(orderId)
            txn.update(ref, mapOf("courierId" to courierId, "status" to "CLAIMED"))
            null
        }.await()
    }
}
```
```javascript
// firestore.rules — THE authorization layer. Client-side checks are UX, not security.
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    match /orders/{orderId} {
      allow read: if request.auth != null
                  && resource.data.userId == request.auth.uid;

      // Validate SHAPE as well as identity: rules are also your schema.
      allow create: if request.auth != null
                    && request.resource.data.userId == request.auth.uid
                    && request.resource.data.status == 'OPEN'
                    && request.resource.data.keys().hasOnly(
                         ['userId','status','createdAt','total','courierId']);

      // Never allow the client to write server-authoritative fields.
      allow update: if request.auth != null
                    && resource.data.userId == request.auth.uid
                    && !request.resource.data.diff(resource.data)
                          .affectedKeys().hasAny(['total','createdAt']);

      allow delete: if false;   // deletion happens server-side only
    }
  }
}
// ❌ The default "allow read, write: if true" test rule shipped to production is
//    a full database dump for anyone who reads your APK. Firebase emails you
//    about it; treat that email as an incident, not a notification.
```

### 6 · ⚠️ Caveats & gotchas
- **An unremoved `addSnapshotListener` keeps billing and keeps a reference.** Always tie it to a lifecycle or a `callbackFlow`'s `awaitClose`.
- **Listeners fire twice for local writes.** Read `metadata.hasPendingWrites` rather than debouncing by time.
- **`offset()` bills the skipped documents.** Cursor-paginate, always.
- **Transaction lambdas re-run.** Side effects inside them will be duplicated.
- **A missing composite index is a *runtime* failure**, not a build failure — and it will only appear once the query runs with the filter combination that needs it.
- **Deleting a document does not delete its subcollections.** They become orphaned and remain billed as stored data.
- **Array `whereArrayContains` is limited to one such clause per query**, and `whereIn`/`whereArrayContainsAny` have a documented cap on the number of values.
- **Reads are billed even when served offline in some paths** — and every listener re-attachment after a process death re-reads the result set.
- **Firestore has no schema.** A field that is a string on 99% of documents and a number on the rest will break both queries and your deserialization, silently.
- **Rules cannot express "the user may read fields A and B but not C."** Rules gate documents, not fields; split the document if you need field-level access control.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "I validate on the client, so the data is safe." | The client SDK talks to a public API. Only security rules constrain what is actually written. |
| "Offline support means it works like a local database." | It works like a *cache with a mutation queue*. Queries still need indexes; conflicts are last-write-wins. |
| "Firestore scales, so I don't need to think about cost." | Firestore scales on *throughput*. Cost scales with document reads, and a badly shaped listener can be thousands of times more expensive than the same feature done right. |
| "Batches are limited to 500 writes." | The published limits are now a 10 MiB request size and 500 *field transformations per document*. Design for a request-size budget, not a folklore number. |
| "Denormalization is a hack." | It is the documented design approach. The trade is fan-out writes for cheap reads. |
| "Firestore replaces Room." | It replaces your *backend*. You still frequently want a local relational store for queries Firestore cannot express. |
| "Realtime Database is just the old Firestore." | Different products: RTDB is one JSON tree with lower per-operation latency and bandwidth-based pricing; Firestore has richer queries and operation-based pricing. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Time to first feature | No backend, no API design, no sync protocol | You have adopted a data model you cannot change later without a migration |
| Offline | On by default, with a durable mutation queue | Last-write-wins only; no domain-aware merge |
| Realtime | Listeners are trivial to wire up | Trivial to leave attached and expensive |
| Queries | Guaranteed to scale with result size | No joins, no `LIKE`, no arbitrary `OR`; composite indexes are mandatory |
| Security | Server-side rules with a real test story (emulator) | Rules are a second language with their own failure modes and no field-level granularity |
| Cost | Generous free tier (1 GiB stored, 50k reads/day) | Bills per document read — a fan-out UI can multiply that without warning |
| Lock-in | Deep integration with the rest of Firebase | Export exists, but the query model does not port to anything relational |

### 9 · 🎯 When to use / avoid
| Situation | Firestore? |
|---|---|
| Chat, collaboration, presence, live dashboards | ✅ this is the sweet spot |
| A small team with no backend and a document-shaped domain | ✅ |
| Data read by key or by a small, known set of query shapes | ✅ |
| Reporting, analytics, ad-hoc queries, joins across entities | ❌ use a relational backend |
| Full-text search | ❌ Firestore has none; pair with a search service |
| Strict field-level authorization | ❌ rules gate documents; restructure or move server-side |
| Very high read volume on shared documents | ❌ per-read pricing dominates; add a cache/CDN or a different store |
| A local-only feature (settings, cache, drafts) | ❌ Room or DataStore; do not round-trip the cloud for local state |

### 10 · 🔍 How to observe it
- The **Firebase console Usage tab** breaks down reads/writes/deletes per day — the first place to look when a bill jumps.
- **The Firebase Local Emulator Suite** runs Firestore and your rules locally, and rules unit tests run against it in CI. Untested rules are the norm and they should not be.
- Enable Firestore debug logging (`FirebaseFirestore.setLoggingEnabled(true)`) to see the actual listener registrations and query streams in a debug build.
- Log `snapshot.metadata.isFromCache` / `hasPendingWrites` while developing offline behaviour; it removes all guesswork about which emission you are looking at.
- The **index usage** view in the console shows which composite indexes exist and which are unused — unused indexes still cost storage and slow writes.

### 11 · 📚 References
- Firestore overview: <https://firebase.google.com/docs/firestore>
- Enable offline data: <https://firebase.google.com/docs/firestore/manage-data/enable-offline>
- Perform simple and compound queries: <https://firebase.google.com/docs/firestore/query-data/queries> · Paginate with query cursors: <https://firebase.google.com/docs/firestore/query-data/query-cursors> · Index types: <https://firebase.google.com/docs/firestore/query-data/index-overview>
- Get data / one-shot vs listener: <https://firebase.google.com/docs/firestore/query-data/get-data> · Transactions and batched writes: <https://firebase.google.com/docs/firestore/manage-data/transactions>
- Aggregation queries: <https://firebase.google.com/docs/firestore/solutions/aggregation>
- Quotas and limits: <https://firebase.google.com/docs/firestore/quotas> · Pricing: <https://firebase.google.com/docs/firestore/pricing> · Best practices: <https://firebase.google.com/docs/firestore/best-practices>
- Security rules: <https://firebase.google.com/docs/rules> · Local Emulator Suite: <https://firebase.google.com/docs/emulator-suite>
- Firestore vs Realtime Database: <https://firebase.google.com/docs/database/rtdb-vs-firestore>

---

## Offline-first & sync

🟢 **Do this:** the local database is the single source of truth; the network is a process that refreshes it. Never the other way round.

### 1 · In one line
Offline-first means the UI reads only from local storage and never awaits the network, while a separate, retryable, observable process reconciles that storage with the server — which turns "handle the error" into "schedule the work".

### 2 · The problem it solves
The network-first app has a failure mode for every screen: a spinner that never resolves, a list that empties on a flaky connection, a form that loses the user's input when the request fails, a "pull to refresh" that is the only way to get data. Each screen re-implements loading, error, retry, and staleness, differently. Offline-first removes the class of problem rather than handling each instance: if the UI reads from Room, there is no network state in the UI at all — only data, and separately, sync status.

### 3 · Why it was designed this way
Three principles do the work:

- **Single source of truth.** Exactly one place holds the canonical local state. Every reader observes it; every writer writes through it. Two caches always diverge; one cannot.
- **Unidirectional data flow.** Writes go local → queue → server → local. The UI never sees the server response directly; it sees the database change that the response caused. That is what makes optimistic updates and rollback expressible.
- **Sync is deferrable work, not a request.** Because it must survive process death, connectivity loss, and Doze, it belongs to `WorkManager` (§[13 · Concurrency & Background Work](13-concurrency-and-background-work.md)), not to a coroutine in a ViewModel.

The consequence senior engineers under-appreciate: offline-first is a *product* decision before it is a technical one, because it forces you to answer "what happens when two devices edited the same thing?" — and there is no generic answer.

### 4 · 🏗️ How it works internally
**Read path.** `DAO → Flow<List<Entity>> → map to domain → StateFlow` in the ViewModel. No network in the chain at all. `stateIn(scope, SharingStarted.WhileSubscribed(5_000), initial)` keeps it alive across configuration change without re-querying.

**Refresh path.** A `WorkManager` worker (or a repository-scoped coroutine for foreground refresh) fetches and writes to Room in a transaction. Room's `InvalidationTracker` then pushes the change to every observer. The refresh does not return data to the caller — its only output is a database write and a success/failure result.

**Write path with optimistic update.**
1. Write locally with a **pending** marker and a client-generated ID (a UUID, so the row exists before the server assigns anything).
2. Enqueue a unique `WorkRequest` for the upload.
3. On success, replace the local row with the server's canonical version and clear the marker.
4. On permanent failure, either roll back the local row or mark it failed and surface it — but **never** silently drop it.

The pending marker is what makes the UI honest: the item appears immediately *and* is visibly unconfirmed.

**Delta sync.** Full syncs do not scale. The server exposes a change cursor — a monotonically increasing version, or an `updated_since` timestamp taken from *server* time (client clocks are wrong and can move backwards). The client stores the last cursor and asks only for changes since then. Deletes must be represented explicitly as **tombstones**; otherwise a deleted row simply never appears in the delta and lives forever on the client.

**Conflict resolution.** Three honest options:

| Strategy | How it works | Good for | Fails at |
|---|---|---|---|
| **Last-write-wins** | Compare timestamps, newest wins | Independent, low-stakes fields (a read flag, a UI preference) | Concurrent edits — one user's work vanishes with no trace |
| **Version / optimistic concurrency** | Client sends the version it read; server rejects with `409` if it moved | Anything the user typed | Requires a real conflict UI, or an auto-merge policy |
| **Server-authoritative** | Client proposes an *intent* ("add 1", "mark paid"); server computes state | Counters, money, anything with invariants | Needs a richer API than CRUD; more server work |

Field-level merge is the pragmatic middle ground: apply LWW **per field** rather than per row, so two users editing different fields of the same record do not clobber each other. CRDTs solve this properly and are almost always more machinery than a mobile app needs.

**Backoff and scheduling.** `BackoffPolicy.EXPONENTIAL` with a `NetworkType.CONNECTED` constraint. Add **jitter** — a synchronised retry across a million clients after an outage is a self-inflicted thundering herd. Use `enqueueUniqueWork` with `ExistingWorkPolicy.KEEP` so a user hammering refresh does not queue ten syncs.

**Observability.** Sync fails silently by design, which means you must build the visibility yourself: a `last_sync_at` and `last_sync_error` row you can render in a debug screen, `WorkManager`'s `getWorkInfosForUniqueWorkLiveData` for state, and a metric for "devices whose last successful sync is older than 24 h". That last metric is the one that catches a broken sync before support tickets do.

### 5 · Example
```kotlin
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey val id: String,               // client-generated UUID, stable forever
    val title: String,
    val body: String,
    val updatedAt: Long,                      // SERVER time when known
    val syncState: SyncState = SyncState.PENDING,
    val serverVersion: Long? = null,          // for optimistic concurrency
)

enum class SyncState { SYNCED, PENDING, FAILED }

class NotesRepository(
    private val db: AppDatabase,
    private val api: NotesApi,
    private val workManager: WorkManager,
) {
    // The ONLY read path. No network, no loading state, no error state.
    val notes: Flow<List<Note>> = db.notes().observeAll()
        .map { rows -> rows.map(NoteEntity::toDomain) }
        .distinctUntilChanged()

    suspend fun save(note: Note) {
        // 1. Local write is immediate and complete. The UI updates from the Flow.
        db.notes().upsert(note.toEntity(syncState = SyncState.PENDING))
        // 2. Upload is deferrable work that survives process death.
        workManager.enqueueUniqueWork(
            "sync-notes",
            ExistingWorkPolicy.KEEP,          // don't queue ten syncs for ten edits
            OneTimeWorkRequestBuilder<SyncNotesWorker>()
                .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
                .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
                .build(),
        )
    }
}

class SyncNotesWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {

    override suspend fun doWork(): Result {
        val pending = db.notes().pending()
        for (note in pending) {
            when (val outcome = push(note)) {
                is Pushed   -> db.notes().markSynced(note.id, outcome.version, outcome.updatedAt)
                is Conflict -> resolve(note, outcome.server)   // 409: server moved on
                is Retry    -> return Result.retry()           // exponential backoff + jitter
                is Fatal    -> db.notes().markFailed(note.id)  // visible, never silently dropped
            }
        }

        // Delta pull: ask only for what changed since the last SERVER cursor.
        val cursor = db.syncState().cursor("notes")
        val delta = try { api.changes(since = cursor) } catch (e: IOException) { return Result.retry() }

        db.withTransaction {
            // Tombstones are mandatory — without them, deletes never propagate.
            db.notes().deleteByIds(delta.deletedIds)
            // Never overwrite a row the user has edited but not yet uploaded.
            db.notes().upsertAllPreservingPending(delta.upserts.map { it.toEntity() })
            db.syncState().setCursor("notes", delta.nextCursor, System.currentTimeMillis())
        }
        return Result.success()
    }

    private suspend fun resolve(local: NoteEntity, server: NoteDto) {
        // Field-level LWW: two users editing different fields don't clobber
        // each other. Whole-row LWW would silently discard one of the edits.
        val merged = local.copy(
            title = if (local.updatedAt > server.updatedAt) local.title else server.title,
            body  = if (local.updatedAt > server.updatedAt) local.body  else server.body,
            serverVersion = server.version,
            syncState = SyncState.PENDING,   // re-push the merge
        )
        db.notes().upsert(merged)
    }
}

// ❌ WRONG: the network in the read path. Every screen now needs loading and
//    error states, and the app is unusable on a train.
// suspend fun getNotes(): List<Note> = api.notes().also { db.notes().upsertAll(it) }
```

### 6 · ⚠️ Caveats & gotchas
- **Client clocks are wrong.** They drift, they are user-settable, and they move backwards. Any LWW decision made on client time will eventually discard the newer edit. Use server timestamps or a server-assigned version.
- **A delta sync without tombstones never deletes anything.** The bug shows up months later as rows that reappear on a fresh install.
- **A full pull that overwrites rows will destroy unsynced local edits.** The pull must preserve `PENDING` rows.
- **Auto-generated primary keys break offline creation.** The row must have an identity before the server sees it — use a client UUID.
- **`ExistingWorkPolicy.REPLACE` cancels a sync that may be mid-transaction.** `KEEP` or `APPEND_OR_REPLACE` is usually what you want.
- **Retry without jitter is a coordinated attack on your own backend** after any outage.
- **"Failed permanently" needs a UI.** A note that will never upload and shows no indication is worse than an error dialog.
- **Sync workers writing continuously invalidate Room tables continuously**, which restarts Paging generations and re-emits Flows. Batch writes into one transaction per sync pass.
- **Test the offline path explicitly.** Airplane mode, then force-stop, then relaunch, then reconnect — most sync bugs live in exactly that sequence.
- **Migrating an existing network-first app is a rewrite of the read path**, not an added cache. Half-migrated apps have two sources of truth, which is the worst of both.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Offline-first means caching responses." | It means the UI reads *only* local storage. A response cache still leaves network state in the UI. |
| "I'll add a Room cache later." | The read path, the ID strategy, and the conflict policy all change. It is a redesign, not an addition. |
| "Last-write-wins is fine for now." | It is fine until two devices edit the same record — and then it deletes a user's work with no record that it happened. |
| "`WorkManager` guarantees my sync runs promptly." | It guarantees eventual execution under constraints. Doze, App Standby buckets, and OEM restrictions all delay it. |
| "If the request succeeded, the data is synced." | Only once the local row is marked synced *and* that write committed. A crash in between leaves a duplicate on retry unless the write is idempotent. |
| "Sync failures are rare, so logging them is enough." | They are common, invisible, and silent. Without a metric on last-successful-sync age you find out from support. |
| "Firestore/CouchDB gives me sync for free." | They give you *transport and merge defaults*. The domain conflict policy is still yours. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| UX | Instant reads; the app works on a plane, a lift, a rural road | Users see stale data and need to understand what "syncing" means |
| Architecture | Loading/error states disappear from most screens | One well-defined hard problem (conflicts) replaces many small ones |
| Reliability | Writes survive process death and connectivity loss | Idempotency and retry-safety become mandatory on both ends |
| Server load | Delta sync and batching cut request volume sharply | Requires cursor/version support your API may not have |
| Testability | The repository is testable with an in-memory DB and a fake API | The interesting bugs need real interruption sequences, not unit tests |
| Cost of adoption | Pays off permanently once done | Expensive to retrofit; a half-migration is worse than neither |

### 9 · 🎯 When to use / avoid
| Situation | Offline-first? |
|---|---|
| Notes, tasks, messaging, field-service, logistics | ✅ non-negotiable |
| Any app used on transit, in buildings, or in low-coverage regions | ✅ |
| Content apps where stale data is acceptable | ✅ with a clear freshness indicator |
| Banking balances, live prices, seat availability | 🔺 cache for display, but never let a stale value drive a transaction |
| Anything where showing stale data is a safety or legal problem | ❌ read-through with an explicit offline state |
| A thin client over a workflow the server fully owns | ❌ the complexity buys little |

### 10 · 🔍 How to observe it
- A **debug sync screen**: last successful sync, last error, pending row count per table, current `WorkInfo` state. Costs an afternoon; pays back forever.
- `adb shell dumpsys jobscheduler | findstr <pkg>` to see whether your sync job is scheduled, deferred, or dropped.
- Force the constrained path: `adb shell cmd deviceidle force-idle`, then confirm the sync still eventually runs.
- Track **age of last successful sync** as a distribution, not an average. The p99 is where the broken devices are.
- Reproduce the interruption sequence deliberately: airplane mode → edit → force-stop → relaunch → reconnect.
- Use the `nowinandroid` sample as a reference implementation of this exact architecture.

### 11 · 📚 References
- Offline-first data layer guide: <https://developer.android.com/topic/architecture/data-layer/offline-first>
- `WorkManager` overview: <https://developer.android.com/topic/libraries/architecture/workmanager> · Defining work and constraints: <https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work>
- Now in Android (reference implementation): <https://github.com/android/nowinandroid>
- Room async queries (the read path): <https://developer.android.com/training/data-storage/room/async-queries>
- Scheduling and process-death behaviour: [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)
- Repository and unidirectional data flow: [06 · Architectural Patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md)

---

## SQLDelight

🟠 **Depends:** the better choice when SQL is the primary language of your data layer or you are targeting Kotlin Multiplatform with an established codebase; Room is the better default on Android-only.

### 1 · In one line
SQLDelight inverts Room's direction — you write `.sq` files containing real SQL, and the compiler generates type-safe Kotlin from them, verifying every statement against your schema at build time rather than validating annotated strings.

### 2 · The problem it solves
Room's model is Kotlin-first: you declare `@Entity` classes and annotate query strings. The annotation processor does verify those strings, but SQL is still a string embedded in Kotlin, with no editor support beyond what the plugin provides, and complex queries fight the annotation format. SQLDelight's model is SQL-first: the `.sq` file *is* the source of truth, the schema is defined in `CREATE TABLE` statements you actually wrote, and the generated Kotlin is a consequence of it. For Kotlin Multiplatform it has an additional advantage of history — it was designed for multiplatform from early on, with drivers for Android, JVM, Native, and JS.

### 3 · Why it was designed this way
Cash App built it because their data layer was fundamentally SQL, and mapping that through annotations lost information. Three consequences follow:

- **The schema lives in migration files.** `1.sqm`, `2.sqm`, … are applied in order, and the compiler derives the current schema from them. There is no possibility of the schema and the migrations disagreeing, because there is only one description of the schema.
- **Every statement is compiled against that schema.** A typo, a wrong column, a type mismatch — all build errors, in the SQL itself, with the SQL editor highlighting them.
- **Generated code is plain Kotlin with a `SqlDriver` interface.** Swapping the driver swaps the platform, which is what makes multiplatform work without a special mode.

### 4 · 🏗️ How it works internally
A Gradle plugin parses each `.sq` file. Table definitions become Kotlin data classes; labelled statements become functions on a generated `Queries` interface. `SELECT` statements return a `Query<T>` with `executeAsList()`, `executeAsOne()`, `executeAsOneOrNull()`, and — with the coroutines extension — `asFlow().mapToList(context)`. Change notification is by **table**, tracked by the driver, so a `Flow` re-runs its query when a statement writes to a table it reads. That is the same granularity trade-off as Room's `InvalidationTracker` (§[Room's `InvalidationTracker`](#rooms-invalidationtracker)) — over-emission is possible and `distinctUntilChanged` is the same remedy.

Column adapters map SQL types to Kotlin types (an `enum`, an `Instant`, a serialized object), declared where the table is defined. Custom projections let a query return a purpose-built type rather than the table's row type. Drivers include `AndroidSqliteDriver` (over the Android framework SQLite), a JVM JDBC driver, and native drivers for Apple platforms.

**Room's multiplatform answer.** Room 3.0 is now the official Kotlin Multiplatform path: it is built on the `androidx.sqlite` `SQLiteDriver` abstraction with a bundled SQLite for non-Android targets, generates Kotlin only, and requires `@ConstructedBy` with an `expect object : RoomDatabaseConstructor<T>` because reflection is unavailable on some targets. So "SQLDelight is the only KMP option" is no longer true — which changes the comparison materially, and in Room's favour for teams already invested in it.

### 5 · Example
```sql
-- src/commonMain/sqldelight/com/example/data/Note.sq
-- This file IS the schema. Every statement below is compiled against it.

CREATE TABLE note (
    id          TEXT    NOT NULL PRIMARY KEY,
    title       TEXT    NOT NULL,
    body        TEXT    NOT NULL,
    updated_at  INTEGER NOT NULL,
    -- A column adapter maps this TEXT column to a Kotlin enum, checked at compile time.
    sync_state  TEXT    AS SyncState NOT NULL
);

CREATE INDEX note_updated_at ON note(updated_at DESC);

selectAll:
SELECT * FROM note ORDER BY updated_at DESC;

selectPending:
SELECT * FROM note WHERE sync_state = 'PENDING';

-- A custom projection: returns a generated type, not the row type.
selectTitles:
SELECT id, title FROM note ORDER BY updated_at DESC LIMIT :limit;

upsert:
INSERT INTO note(id, title, body, updated_at, sync_state)
VALUES (?, ?, ?, ?, ?)
ON CONFLICT(id) DO UPDATE SET
    title = excluded.title,
    body = excluded.body,
    updated_at = excluded.updated_at,
    sync_state = excluded.sync_state;

deleteById:
DELETE FROM note WHERE id = ?;
```
```kotlin
// Generated: NoteQueries, Note (data class), Database.
val driver: SqlDriver = AndroidSqliteDriver(Database.Schema, context, "notes.db")
val db = Database(driver, noteAdapter = Note.Adapter(sync_stateAdapter = SyncStateAdapter))

// Flow over a query; re-runs when a statement writes to `note`.
// Table-granular, exactly like Room — dedupe if the query is expensive.
val notes: Flow<List<Note>> = db.noteQueries.selectAll()
    .asFlow()
    .mapToList(Dispatchers.IO)
    .distinctUntilChanged()

// Transactions are a driver-level block, not a DAO annotation.
db.transaction {
    delta.deletedIds.forEach { db.noteQueries.deleteById(it) }
    delta.upserts.forEach { db.noteQueries.upsert(it.id, it.title, it.body, it.updatedAt, PENDING) }
}
```
> 🟡 *Coroutine-extension artefact names and the exact `mapToList` signature (whether it takes a `CoroutineContext`) have changed across SQLDelight major versions. Check the docs for the version you depend on.*

### 6 · ⚠️ Caveats & gotchas
- **Migrations are files, not code**, so anything requiring a data transformation beyond `ALTER TABLE` needs care — and, as with Room, the migration must be *tested*, not merely written.
- **No annotation-driven relations.** `@Relation`'s convenience does not exist; you write the `JOIN` and map the result. That is a feature if you like SQL and a cost if you do not.
- **The Gradle plugin is part of your build's critical path.** Version skew between the plugin, the runtime, and the coroutine extensions is a common source of confusing failures.
- **Table-granular invalidation, same as Room.** SQLDelight does not solve over-emission either.
- **Smaller ecosystem.** Paging integration, tooling, and Stack Overflow coverage are all thinner than Room's.
- **The Android Studio plugin is essential** for `.sq` editing, and its release cadence is tied to a third party rather than to Google.
- **Threading is yours.** There is no `allowMainThreadQueries()`-style guard rail; a blocking `executeAsList()` on the main thread will simply block it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "SQLDelight is the only way to use SQLite in KMP." | Room 3.0 is the official KMP path for Room, built on `androidx.sqlite`. Both are viable now. |
| "SQLDelight is an ORM." | It is the opposite of an ORM: it generates Kotlin *from* SQL rather than SQL from objects. |
| "Room does not verify my SQL." | Room verifies queries at compile time too. The difference is the authoring experience and where the schema is defined. |
| "SQLDelight's Flows are more precise than Room's." | Both invalidate at table granularity. |
| "Switching is a mechanical translation." | Entities, relations, converters, migrations, and the Paging integration all change shape. Budget it as a real migration. |

### 8 · ✅❌ Pros & cons

**SQLDelight vs Room, dimension by dimension:**

| Dimension | SQLDelight | Room |
|---|---|---|
| Authoring | `.sq` files; SQL is the source of truth, with editor support | Kotlin classes + annotated query strings |
| Schema definition | Derived from migration files — cannot drift | `@Entity` classes; schema JSON exported for verification |
| Compile-time checking | Every statement, against the file-defined schema | Every query, against the entity-defined schema |
| Relations | Write the `JOIN` yourself | `@Relation` / `@Embedded` do it for you |
| Multiplatform | Designed for it; drivers for JVM, Native, JS | Room 3.0 is the official KMP path |
| Reactive queries | `asFlow().mapToList()`, table-granular | `Flow` return types, table-granular |
| Paging | Supported, less integrated | `PagingSource` generated directly by the DAO |
| Tooling | Third-party IDE plugin | Database Inspector, first-party Studio support |
| Ecosystem | Smaller, Cash App-led | Very large; the Android default |
| Best when | Your team thinks in SQL; complex queries dominate | Android-first; you want the shortest path and the deepest tooling |

### 9 · 🎯 When to use / avoid
| Situation | Choose |
|---|---|
| Android-only app, standard entity/relation modelling | **Room** |
| A team fluent in SQL, with complex analytical queries | **SQLDelight** |
| New KMP project with no existing data layer | either — evaluate both; Room 3.0 is a real option now |
| Existing KMP codebase already on SQLDelight | **stay** — migration cost far exceeds the benefit |
| You want `@Relation`, Paging, and Database Inspector out of the box | **Room** |
| The schema is owned by a backend team that hands you SQL | **SQLDelight** |
| Simple key/value or preferences | **neither** — DataStore (§[DataStore 🟢](#datastore-)) |

### 10 · 🔍 How to observe it
- Generated sources land under the module's `build/generated/sqldelight/…` — read them once; the mapping is very direct and demystifies the whole library.
- Verify migrations by running the generated `Schema.migrate` against a database created at the older version, in a test, exactly as you would with Room's `MigrationTestHelper`.
- The `AndroidSqliteDriver` produces an ordinary SQLite file, so `adb pull` and any SQLite CLI work for inspection — Database Inspector's live view is the thing you give up.
- Use `EXPLAIN QUERY PLAN` on the SQL directly, since the SQL is already written out in full.

### 11 · 📚 References
- SQLDelight documentation: <https://sqldelight.github.io/sqldelight/> · Current release docs: <https://sqldelight.github.io/sqldelight/2.1.0/>
- Android SQLite driver: <https://sqldelight.github.io/sqldelight/2.1.0/android_sqlite/> · Multiplatform: <https://sqldelight.github.io/sqldelight/2.1.0/multiplatform_sqlite/>
- Room in Kotlin Multiplatform: <https://developer.android.com/kotlin/multiplatform/room> · `androidx.sqlite` in KMP: <https://developer.android.com/kotlin/multiplatform/sqlite>
- Modernizing Room (the 3.0 direction): <https://developer.android.com/blog/posts/modernizing-the-room>
- SQLite `UPSERT`: <https://www.sqlite.org/lang_upsert.html> · Query planner: <https://www.sqlite.org/queryplanner.html>

---
## 🧩 Design patterns in play

The persistence stack is not one pattern; it is a small vocabulary of recognisable shapes. Treat the labels as a way to reason about the code, not as a claim that AndroidX was written from a catalogue — several of the most useful ones here are **not** GoF patterns at all. For the pattern definitions themselves, cross-read the sibling guide: [Creational patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md), [Structural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md), [Behavioral patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md), [Architectural patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md).

| Machinery | Pattern | Honesty | Participants | How the components are linked |
|---|---|---|---|---|
| Room `@Dao` interface + generated `*_Impl` | **Data Access Object** | ✅ *but not GoF* — DAO is from the J2EE/PoEAA catalogue, not *Design Patterns* | client = repository; boundary = your `@Dao` interface; concrete DAO = generated `*_Impl`; `RoomDatabase` owns and wires the instances | You declare intent; KSP writes the statement binding and result reading. The interface is the seam that lets tests substitute a fake without touching SQL. |
| Generated insertion/query adapters | **[Data Mapper](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md)** | ✅ | mapper = generated adapter; data source = SQLite statement/result; in-memory object = `@Entity` | The entity has no knowledge of SQL and the SQL has no knowledge of Kotlin types. The generated code is the only thing that knows both. |
| `InvalidationTracker` | **[Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer)** | 🟡 *table-granular, trigger-backed* | subject = `InvalidationTracker`; observers = `Flow`/`LiveData`/`PagingSource` query observers; signal = a set of invalidated **table ids**; transport = temp triggers + `room_table_modification_log` | Registration and notification are textbook Observer. What is *not* textbook: the subject cannot say which rows changed, so every observer of a table is notified for every write to it. Over-emission is inherent, not a bug. |
| `RoomDatabase.Builder` | **[Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder)** | ✅ | builder + immutable product | Many optional parameters (migrations, callbacks, journal mode, executors, driver), validation at `build()`, immutable result. The canonical case. |
| `Migration` objects / `AutoMigrationSpec` | **[Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command)** | ✅ | command = a `Migration` with `startVersion`/`endVersion`; invoker = the open helper on version mismatch; receiver = the database connection | Each migration is a reified, stored, replayable action. Room composes a *path* of commands from the installed version to the current one — which is exactly why an untested intermediate step breaks only for upgrading users. |
| `openHelperFactory` (2.x) / `SQLiteDriver` (3.x) | **[Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy)** | ✅ | context = `RoomDatabase`; strategy = the factory/driver; concrete = framework SQLite, bundled SQLite, SQLCipher | The whole storage engine is a swappable policy behind one interface. That single seam is what makes encryption-at-rest and multiplatform possible without changing any DAO. |
| `@TypeConverter` | **registered mapping function** | 🟠 *not the GoF Adapter* | a static-ish function pair registered on the database | Adapter adapts an *interface* so an existing object fits a client that expects another type. A `@TypeConverter` implements no interface and adapts no object — it is a value-conversion function the code generator looks up by type. Calling it Adapter obscures the real constraint: conversion is by **type**, so two different meanings sharing one type collide. |
| DataStore `Serializer<T>` | **[Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy)** | ✅ | context = `DataStore<T>`; strategy = `Serializer<T>`; concrete = protobuf, kotlinx-serialization, an encrypting decorator | Byte encoding is fully delegated. This is why encryption composes so cleanly: a `Serializer` that wraps another `Serializer` is also a **[Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator)**. |
| DataStore `CorruptionHandler` | **Strategy** | ✅ | context = the read path; strategy = `ReplaceFileCorruptionHandler` or your own | Recovery policy is injected rather than hard-coded, so "reset to defaults" and "re-fetch from server" are the same code with a different object. |
| `DataMigration<T>` / `SharedPreferencesMigration` | **[Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command)** | 🟡 | invoker = DataStore's first-access initialisation; command = `DataMigration`; receiver = old storage + current data | Command-shaped, but it also carries a `shouldMigrate` predicate, so it is a guarded command rather than a plain one. |
| `SharedPreferences.Editor` | **command buffer** | 🟠 *explicitly not Builder* | client = caller; buffer = `EditorImpl`'s pending-change map; receiver = `SharedPreferencesImpl`'s in-memory map + file | It looks like Builder because it chains — but Builder *constructs a new product*. `Editor` accumulates mutations and applies them to **pre-existing external state**. That difference is the whole reason `apply()` has durability semantics and a `build()` never does. |
| `FileProvider` | **[Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy)** (protection proxy) | ✅ | proxy = `FileProvider`; real subject = a private `File`; client = the receiving app; access control = a URI grant with flags and a lifetime | The canonical protection proxy: same conceptual operation (read these bytes), interposed authorisation, and the client never learns the real path. |
| Paging `RemoteMediator` | **Strategy** | 🟠 *named "Mediator", but the participants are Strategy's* | context = the `Pager`'s fetcher; strategy = your `RemoteMediator`; the `PagingSource` is unaware it exists | GoF Mediator exists so *colleagues that would otherwise reference each other* talk through a hub. Here the API and the DAO never knew about each other, and the `Pager` **calls into** the mediator at boundary conditions — a pluggable load policy. Reading it as Strategy predicts the API correctly (one method, a result enum, no colleague registration); reading it as Mediator does not. |
| `PagingSource` + generations | **[Iterator](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#iterator)** | 🟡 | `load(LoadParams) → LoadResult` with `prevKey`/`nextKey` | A cursor over a collection too large to materialise, with keys as the position. Unlike a GoF Iterator it is bidirectional, asynchronous, and explicitly invalidatable — `LoadResult.Invalid` has no counterpart in the classic pattern. |
| Repository over Room / DataStore / cloud | **[Repository](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md)** | ✅ | client = ViewModel/use case; repository = the boundary; sources = DAO, DataStore, API, `WorkManager` | Presents domain operations, hides which store answered. In offline-first this is also where "the database is the single source of truth" is *enforced*, not merely intended. |
| Firestore `addSnapshotListener` | **Observer** | ✅ | subject = a query or document; observer = the callback; subscription handle = `ListenerRegistration` | Textbook, including the classic hazard: the subject holds the observer until you unregister, so a forgotten `remove()` leaks memory *and* money. |
| Sync `WorkRequest` | **Command** | ✅ | command = a serialised `WorkRequest`; store = WorkManager's own Room database; invoker = the scheduler; receiver = your `Worker` | The command outlives the process because it is **data in a database**, not a closure on a heap. That is the entire mechanism behind "sync survives force-stop and reboot". |
| Room `@DatabaseView` | **[Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade)** over a query | 🟡 | a named, reusable projection that DAOs select from | It simplifies a complex subsystem behind one name, which is Facade-shaped, but it is a *data* facade rather than an object one, and it adds no behaviour. |

> ⚠️ **Naming traps in this chapter.** (1) `RemoteMediator` is not a Mediator. (2) `SharedPreferences.Editor` is not a Builder. (3) `@TypeConverter` is not an Adapter. (4) "DAO" is a real, well-defined pattern — but it comes from the enterprise-patterns literature, not from GoF, so looking for it in a GoF catalogue and failing does not mean it is not a pattern.

```mermaid
flowchart LR
    VM[ViewModel] -->|observes| Repo[Repository]
    Repo -->|Flow| DAO[Room DAO]
    Repo -->|Flow| Store[DataStore]
    Repo -->|enqueue| WM[WorkManager]
    Repo -->|PagingData| Pager
    WM --> Worker[Sync Worker]
    Worker -->|writes in one txn| DAO
    Worker -->|delta pull| Api["Cloud API / Firestore"]
    Pager --> PS[PagingSource]
    PS --> DAO
    Pager -.->|boundary loads| RM[RemoteMediator]
    RM --> Api
    RM -->|rows + remote keys| DAO
    DAO --> Driver["SQLiteDriver / OpenHelper"]
    Driver --> DB["SQLite file + WAL"]
    Store --> Ser[Serializer]
    Ser --> AtomicFile["Atomic write-then-rename"]
    DB -.->|triggers| Tracker[InvalidationTracker]
    Tracker -.->|invalidated table ids| DAO
```

🧠 **Structural insight:** every durable mechanism here is the same idea at a different scale — **write the change somewhere that survives the process, then let an owner drain and observe it**. DataStore writes to a temp file and renames; SQLite writes to a WAL and checkpoints; WorkManager writes a `WorkSpec` to its own database; the sync outbox writes a `PENDING` row before it ever touches the network. In each case the atomic step is a single filesystem or database operation, and everything else — retry, observation, rollback — is built on the fact that *that one step either happened or did not*.

---

## 🎤 Senior-level questions

| Question | Senior answer |
|---|---|
| **Why was DataStore designed around `Flow` and `updateData` rather than synchronous getters and an `Editor`?** | Two distinct failures in `SharedPreferences` drove both halves. `getX()` made disk I/O look like a map read, so the first access on the main thread blocked on parsing the whole file, and `apply()` looked async but still blocked at lifecycle transitions via `QueuedWork.waitToFinish()`. Exposing `data: Flow<T>` makes the asynchrony visible in the type, so it cannot be called incorrectly. Separately, two `Editor` instances doing read-modify-write lose updates because neither sees the other's change; `updateData` takes a *transform*, serialises transforms per file, and therefore composes correctly under concurrency. The honest caveat is that DataStore is still a whole-file store — it is a better `SharedPreferences`, not a small database. |
| **Diagnose: users report ANRs when leaving a screen whose only storage work is a preference write with `apply()`.** | Look for `QueuedWork.waitToFinish` and `SharedPreferencesImpl$EditorImpl` in the ANR trace. `apply()` updates the in-memory map, returns immediately, and hands the disk write to `QueuedWork` — but `ActivityThread` **waits for that queue to drain** at lifecycle transitions such as pause, stop, and service dispatch, on the main thread. If the file is large, storage is slow, or many writes are pending, that wait becomes the ANR. Confirm with StrictMode's disk-write detection and a Perfetto trace across the transition; fix by moving to DataStore, and in the interim by shrinking the file and batching writes into a single `Editor`. |
| **Why does Room invalidate `Flow` queries at table granularity instead of row granularity?** | Because of what SQLite can tell it cheaply and portably. Room creates temp `AFTER INSERT/UPDATE/DELETE` triggers per observed table that set an `invalidated` flag in a temp log table; a refresh reads the flagged table ids and notifies observers. Row-level precision would require Room to analyse arbitrary user SQL, determine which rows each query depends on, and re-evaluate those predicates for every write — an analysis SQLite does not offer and Room could not do correctly for `@RawQuery`. The consequence you must design for is over-emission: any write to an observed table re-runs every query on it. Mitigate with narrower queries, projections instead of `SELECT *`, `distinctUntilChanged` on a value-equal type, and stable keys so the UI diffs cheaply. |
| **Diagnose: a migration works on every fresh install and in QA, but crashes for users upgrading from version 4 to version 9.** | Fresh installs never run migrations — `onCreate` builds the current schema directly, so the entire migration path is untested by that route. Upgrading users execute the *chain* 4→5→…→9, and any single missing or wrong step fails. Common causes: a `Migration` object that was written but never added to `addMigrations`, an intermediate step that creates a table without the index the final schema expects (Room's schema validation compares the *whole* identity hash, including indices), a renamed column without a `@RenameColumn` spec, or `@DeleteColumn` on a version of SQLite without native `DROP COLUMN` support requiring a table rebuild. The prevention is structural, not diagnostic: export schema JSON via `room.schemaLocation`, **commit it to VCS**, and run `MigrationTestHelper` tests from every version you have ever shipped. |
| **Why is `@Relation` not a free object-graph loader — and what does `@Transaction` actually prevent?** | Room implements a one-to-many `@Relation` as a *separate* query for the children, keyed by the collected parent keys — so the common case is two queries, not N+1. The N+1 shape appears when relations nest (a parent with children that themselves have relations) or when the parent key set exceeds SQLite's host-parameter limit and Room must chunk the child query into batches. `@Transaction` matters because those queries are separate statements: without it, a write between the parent query and the child query yields an object graph that never existed in the database — parents from before the write, children from after. Room warns about this at compile time, and the warning is not advisory. |
| **Explain thread-safe, atomic, and durable using DataStore and SQLite as the examples.** | *Thread-safe* means concurrent callers cannot corrupt internal state: DataStore serialises transforms per file; Room routes work through its executors and SQLite's own locking. *Atomic* means observers see all-or-nothing: DataStore writes a temp file and **renames** it over the target, and rename is atomic on POSIX filesystems; SQLite gives the same guarantee for a transaction via its journal or WAL. *Durable* means the data survives process or device failure after commit — which requires the write to have reached stable storage, not just the page cache. The instructive contrast is `SharedPreferences.apply()`: it gives you immediate *visibility* in memory with no durability guarantee at the moment it returns, and that gap is precisely where its ANR behaviour lives. |
| **Diagnose: a `Flow<List<Message>>` re-emits and recomposes an entire screen whenever any unrelated message changes.** | This is table-granular invalidation behaving exactly as designed (see above), so the fix is never "make Room smarter". Narrow the query so fewer writes are relevant; project only the columns the UI uses, so the emitted type is small and value-equal; add `distinctUntilChanged` so an identical result set does not propagate; give the list stable keys so recomposition is scoped to changed rows. If a single table genuinely mixes unrelated domains that are written at different rates, splitting the table is the structural fix. Confirm the diagnosis first with `setQueryCallback` — if you see the same query re-running on every background sync tick, that is the mechanism. |
| **Diagnose: after a device restore, reading encrypted preferences throws an unrecoverable crypto exception on first launch.** | The ciphertext was backed up; the Android Keystore key that wrapped the data key was not — Keystore keys are device- and security-state-bound and never leave the device. The restored app therefore has data it can never decrypt, and every launch fails identically. There are exactly three correct designs: exclude the ciphertext from **both** `<cloud-backup>` and `<device-transfer>` in `dataExtractionRules`, store it in `noBackupFilesDir`, or make the value server-recoverable so a failed decrypt simply triggers re-authentication. Whichever you choose, the decrypt failure must be a handled, non-fatal path — routed through a `CorruptionHandler` if you are using DataStore — not an exception that escapes. |
| **Why is `SharedPreferences` multi-process mode broken rather than merely discouraged?** | `MODE_MULTI_PROCESS` predates the current implementation and only ever caused a **re-read of the file on `getSharedPreferences()`**; it provided no locking, no change notification across processes, and no protection against two processes writing concurrently. Since each process caches the whole file in its own memory, last-writer-wins silently discards the other process's changes, and listeners never fire across the boundary. It is deprecated for that reason. The correct multi-process answers are a `ContentProvider` (which the system serialises), `MultiProcessDataStoreFactory`, or a single-owner process with IPC. |
| **When would you choose SQLDelight over Room today, and what changed recently?** | Choose SQLDelight when SQL is the primary language of your data layer — complex analytical queries, a schema owned by a backend team, or a team that would rather read `.sq` files than annotated entities — or when you already have a KMP codebase on it. What changed is that **Room 3.0 is now the official Kotlin Multiplatform path**, built on the `androidx.sqlite` `SQLiteDriver` abstraction with Kotlin-only, KSP-only, coroutines-first generation. So "SQLDelight is the only KMP option" is no longer a valid argument. For Android-first apps the decision now turns almost entirely on tooling and relation ergonomics, where Room still leads. |
| **Why is Firestore denormalization the intended design rather than a smell?** | Firestore guarantees that query cost scales with the size of the *result*, not the collection — which is only possible if every query is served from an index, which in turn is why there are no joins, no `LIKE`, and no arbitrary `OR`. Given that, assembling a screen from normalised documents means many reads, and reads are what you are billed for. Duplicating a thread summary or a denormalised counter turns a screen into one read. The cost you accept is write amplification and the consistency work to keep copies correct — usually a Cloud Function, so the fan-out is server-authoritative rather than trusted to clients. |
| **Diagnose: a `WorkManager`-driven sync submitted the same purchase twice after a retry.** | The operation was not idempotent, and `WorkManager` did exactly what it promises: it retried after a failure it could not distinguish from a transient one. The classic sequence is that the server processed the request, the response was lost, the worker returned `Result.retry()`, and the second attempt created a second purchase. The fix is an **idempotency key** generated and persisted locally *before* the first attempt — the same client UUID that identifies the local row — sent on every attempt, with the server returning the original result for a repeat key. Without server-side support, retries of side-effecting operations are unsafe and no client-side change makes them safe. |
| **Why does `cachedIn` exist, and what breaks without it?** | `PagingData` is a stream of page *events* — inserts, drops, state changes — belonging to one generation of loaded pages. That is what allows far-away pages to be dropped from memory, and it is also why the stream cannot meaningfully be replayed: collecting a delta stream twice is not defined. Without `cachedIn`, a second collection (which every configuration change causes) throws an `IllegalStateException` about collecting twice from the page-event flow. `cachedIn(viewModelScope)` multicasts events into a scope-bound cache, so rotation re-reads the cache instead of re-fetching page one. It also creates a rule people miss: transformations *before* `cachedIn` run once per generation, transformations *after* it run per collector. |
| **What does application-level encryption actually buy you on a device that already has File-Based Encryption?** | Less than most teams assume, and it is worth being precise. Since Android 7, app-private storage lives in Credential Encrypted storage whose key derives from the lock-screen credential, so on a locked, non-rooted device your files are already encrypted at rest. App-level crypto adds four specific things: protection against **backup and device-transfer exfiltration**, **binding a value to user authentication** via `setUserAuthenticationRequired` so it is unreadable until the user re-authenticates, defence against a **rooted device or a legitimate backup agent** reading your files, and a **compliance artefact** where policy demands application-layer encryption. It buys nothing against a compromised running process, because the plaintext is in your heap by definition. And `androidx.security:security-crypto` is deprecated, so the path is Tink plus the Keystore directly. |
| **Why does WAL mode help, and when does it not?** | The rollback journal writes original pages elsewhere and mutates the database file in place, so a writer excludes readers. WAL inverts this: writers append to a separate write-ahead log and readers continue reading the last committed snapshot from the main file, so **readers and one writer proceed concurrently**. That is why Room enables it by default on supported configurations. What it does not change is that SQLite still allows only **one writer at a time** — WAL removes reader/writer contention, not writer/writer contention. It also introduces `-wal` and `-shm` sidecar files (so copying just the `.db` can lose committed data) and a checkpointing cost that can grow if long-lived readers prevent the WAL from being truncated. |

---

## ✅ Best practices checklist

**Choosing and configuring storage**
- [ ] 🔴 **Hard rule:** Use DataStore, not `SharedPreferences`, for every new app-owned setting — and in surviving `SharedPreferences` code, never call `commit()` on the main thread or let the *first* access to a large file happen there.
- [ ] 🔴 **Hard rule:** Keep exactly one `DataStore` instance per file per process; never mix `SingleProcessDataStore` and `MultiProcessDataStore` on one file; never use `MODE_MULTI_PROCESS`.
- [ ] 🔴 **Hard rule:** Give every Proto DataStore a `CorruptionHandler` — an unhandled `CorruptionException` is a permanent crash loop that only a reinstall clears.
- [ ] 🟠 **Judgement call:** Anything you need to *query*, *sort*, *join*, or *paginate* belongs in Room however small it looks today; use Proto DataStore when type evolution matters and Preferences DataStore for a handful of independent flags.

**Room correctness**
- [ ] 🔴 **Hard rule:** Export schema JSON with `room.schemaLocation`, **commit it to version control**, and test every migration with `MigrationTestHelper` from every version you have ever shipped — fresh installs never exercise migrations.
- [ ] 🔴 **Hard rule:** Treat `fallbackToDestructiveMigration()` 🔺 as *deleting user data*; acceptable only for a genuinely disposable cache, and only as a recorded decision.
- [ ] 🔴 **Hard rule:** Put `@Transaction` on every DAO method that has an `@Relation` or issues more than one statement.
- [ ] 🔴 **Hard rule:** Never ship `allowMainThreadQueries()` 🔴.
- [ ] 🟠 **Judgement call:** Prefer `@Upsert` over `@Insert(onConflict = REPLACE)` — `REPLACE` is DELETE-then-INSERT, so it fires `ON DELETE CASCADE` and destroys child rows. Use auto-migrations for purely structural change and hand-written `Migration` objects the moment data must be transformed.

**Room performance**
- [ ] 🔴 **Hard rule:** Index every foreign-key child column and every column used in a hot `WHERE`, `JOIN`, or `ORDER BY`.
- [ ] 🔴 **Hard rule:** Batch bulk writes into a single transaction — per-row transactions are the most common cause of a slow sync.
- [ ] 🔴 **Hard rule:** Store large files on disk and keep only the path, URI, or metadata in the database.
- [ ] 🟠 **Judgement call:** Verify index usage with `EXPLAIN QUERY PLAN` instead of assuming, project the columns you need rather than `SELECT *` (especially with `BLOB` columns), and add `distinctUntilChanged` to `Flow` queries with expensive consumers — invalidation is table-granular and will over-emit.

**Files, backup, and encryption**
- [ ] 🔴 **Hard rule:** Never hand a `file://` URI to another app — use `FileProvider` with an explicit, time-limited URI grant.
- [ ] 🔴 **Hard rule:** Exclude non-recoverable ciphertext from **both** `<cloud-backup>` and `<device-transfer>` (or put it in `noBackupFilesDir`), and handle Keystore key invalidation as a designed recovery path rather than an uncaught exception.
- [ ] 🔴 **Hard rule:** Start no new work on `androidx.security:security-crypto` — every API in it is deprecated. Use the Android Keystore with Tink, over DataStore or files.
- [ ] 🔴 **Hard rule:** Do not request `MANAGE_EXTERNAL_STORAGE` 🔺 unless your app's Play-policy-qualifying core purpose requires it.
- [ ] 🟠 **Judgement call:** Treat anything in `cacheDir` as data the OS may delete between two lines of your code; persist the SAF grants you will reuse and release the ones you will not.

**Sync and cloud**
- [ ] 🔴 **Hard rule:** Make every sync operation idempotent with a client-generated key persisted *before* the first attempt — `WorkManager` will retry, and duplicate side effects are on you.
- [ ] 🔴 **Hard rule:** Never let a pull overwrite rows with unsynced local edits, and represent deletes as tombstones — without them, deleted rows live on the client forever.
- [ ] 🔴 **Hard rule:** Treat Firestore security rules as the authorization layer, test them in the Local Emulator Suite, and never ship the open test rules.
- [ ] 🔴 **Hard rule:** Remove every Firestore snapshot listener when its scope ends — a forgotten listener leaks memory and money simultaneously.
- [ ] 🟠 **Judgement call:** Record the conflict policy (LWW, versioning, or server-authoritative) as a written product decision, and order sync on server time or a server-assigned version — never on the client clock.
- [ ] 🟠 **Judgement call:** Use Paging 3 only for genuinely large or unbounded lists — and when you do, `cachedIn` before transforming and before exposing the flow.

**Observability**
- [ ] 🔴 **Hard rule:** Run StrictMode with disk-read and disk-write detection in debug builds over the paths that execute during startup, navigation, and lifecycle transitions — and surface sync status (last success time, pending outbox count, last failure reason) in debug or support tooling, with an alert on the age of the last successful sync.

---

**Previous:** [← 10 · Dependency Injection at Scale](10-dependency-injection.md) · **Index:** [README](README.md) · **Next:** [12 · Networking, Serialization & Images →](12-networking-serialization-images.md)
