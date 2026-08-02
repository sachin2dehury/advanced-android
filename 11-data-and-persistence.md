# 11 · Data & Persistence

> Persistence is where Android's five forces collide: the process can die, the UI thread cannot block, the sandbox protects files, storage may be low, and data must survive app upgrades.

**In this chapter:** [Choosing storage](#choosing-storage) · [`SharedPreferences`](#sharedpreferences-) · [DataStore](#datastore-) · [Room deep dive](#room-deep-dive) · [Encrypted preferences and files](#encryptedsharedpreferences--encryptedfile-) · [Paging 3](#paging-3) · [Files & storage](#files--storage) · [Firestore & cloud data](#firestore--cloud-data) · [Sync & offline-first](#sync--offline-first)

---

## Choosing storage

🟢 **Do this:** choose by data shape, consistency, query pattern, and ownership — not by familiarity.

### In one line
Use the smallest persistence layer that gives the durability, concurrency, observability, and query semantics you actually need.

### The problem it solves
- Android gives many storage APIs because user-owned media, private app settings, relational offline data, caches, and cloud-synced records have different failure modes.
- The wrong choice becomes an ANR, privacy leak, migration failure, data loss, or surprise cloud bill.

### Why it was designed this way
- **Process lifecycle:** memory is not storage; the process can die before your singleton flushes.
- **Frame deadline:** disk and database I/O must not steal the UI thread's 8-16 ms budget.
- **Security sandbox:** private app bytes and user-visible bytes have different access models.
- **Fragmentation:** libraries wrap platform behavior so old devices still work.

### Decision table

| Storage | Best for | Size | Shape | Concurrency | Encryption | Querying | Avoid when |
|---|---|---:|---|---|---|---|---|
| `SharedPreferences` 🔵 | Legacy primitive flags | KB | XML key/value | Process-local map; broken multi-process | None built in | By key | New app settings, secrets, structured data |
| Preferences DataStore 🟢 | Small async settings | KB-low MB | Key/value | Single-writer coroutine store | Add Tink/Keystore or datastore-tink where appropriate | By key | Joins, FTS, large lists |
| Proto/typed DataStore 🟢 | Typed snapshots | KB-low MB | Schema object | Transactional `updateData` | Serializer layer | Whole object | Partial updates, large collections |
| Room/SQLite 🟢 | Local source of truth | MB-GB | Tables | SQLite single writer + WAL readers | SQLCipher | SQL, FTS, paging | Huge blobs, tiny flags |
| Files | Documents, JSON exports, ML models | Any | Bytes | You coordinate | Tink/Keystore/custom | Filename metadata | Need relational queries |
| `MediaStore` | User media | MB-GB | Provider row + bytes | Platform provider | Platform/user storage | Columns | Private app data |
| Cache dirs | Re-creatable data | Any | Bytes | You coordinate | Usually no | Filename metadata | Irreplaceable data |
| Cloud | Cross-device collaboration | Any | Provider-specific | Server-side | TLS + auth rules | Provider model | Primary UI state without offline plan |

### Example

```kotlin
// Decision wrapper: call sites should not know whether settings are XML, DataStore, or Room.
interface SettingsStore {
    val theme: Flow<Theme>
    suspend fun setTheme(theme: Theme)
}
```

### ⚠️ Caveats & gotchas
- Do not store bitmap/video/file bytes in Room unless you have a measured, narrow reason.
- Do not trust cache dirs for user data.
- Do not confuse app sandbox privacy with cryptographic secrecy.

### 🧠 Misconceptions
- "Newer API always replaces older API" — no: `MediaStore`, Room, DataStore, and files solve different ownership/query problems.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| A storage decision table prevents defaulting to Room for everything | Requires understanding data shape up front |
| Ownership-driven APIs match Android privacy policy | Migrations become explicit work |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| During design review before writing repositories | After a storage mistake is already shipped |

### 🔍 How to observe it
- StrictMode and Perfetto for main-thread disk I/O.
- Database Inspector for Room.
- Device File Explorer for app-private files.
- Firebase dashboards for cloud read/write cost.

### 📚 References
- <https://developer.android.com/training/data-storage>
- <https://developer.android.com/topic/performance/vitals/anr>
- <https://developer.android.com/privacy-and-security/keystore>

---

## `SharedPreferences` 🔵

🔵 **Historical:** maintain it when legacy dependencies require it; do not choose it for new app-owned settings.

### In one line
`SharedPreferences` is a synchronous XML-backed in-memory map whose `apply()` is asynchronous-looking but can still block lifecycle transitions through `QueuedWork`.

### The problem it solves
- Early Android needed a tiny durable key/value API for primitives without SQLite ceremony.
- It solved "remember this checkbox" before coroutines, Flow, schema migration, and strict startup performance budgets.

### Why it was designed this way
- The design favors compatibility and a simple mental model: load one XML file, keep a process-local map, rewrite after edits.
- It predates the modern frame-deadline mindset; today those same sync reads/writes are the problem.

### How it works internally
- `SharedPreferencesImpl` lazily parses the whole XML file into an in-memory `HashMap` on first access.
- First access can block the caller, including the main thread, waiting for disk read and XML parse.
- `Editor.apply()` calls `commitToMemory()` first, so later `getX()` reads the new in-memory value immediately.
- `apply()` schedules disk write asynchronously, but Android tracks pending writes in `QueuedWork`; Activity/service lifecycle transitions can wait for them, a real ANR source.
- `commit()` performs synchronous disk I/O and returns a success boolean.
- No schema/type safety, no good corruption model, no transactional multi-key domain model.
- `MODE_MULTI_PROCESS` is 🔴 broken in practice: each process has its own cache and file-observer races cannot give linearizability.

### Example

```kotlin
class LegacyFlagStore(context: Context) {
    // ❌ First access may parse XML on whichever thread constructs this class.
    private val prefs = context.getSharedPreferences("legacy_flags", Context.MODE_PRIVATE)

    fun wrong() {
        // ❌ Synchronous disk I/O on caller thread.
        prefs.edit().putBoolean("seen", true).commit()
    }

    fun lessBad() {
        // 🟡 Updates memory now, schedules disk later; lifecycle may still wait via QueuedWork.
        prefs.edit().putBoolean("seen", true).apply()
    }

    fun read(): Boolean = prefs.getBoolean("seen", false)
}
```

### ⚠️ Caveats & gotchas
- First read can be a hidden startup disk read.
- `apply()` can surface as ANR during pause/stop/service transitions.
- `commit()` is main-thread poison unless you are in a measured, tiny, non-UI path.
- No type safety: key reuse can become runtime failure.
- No encryption and no real multi-process correctness.

### 🧠 Misconceptions
- "`apply()` cannot block" — it returns quickly, but lifecycle waits can still block later.
- "A boolean is too small to matter" — the whole file is parsed and rewritten, not just one key.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Tiny API, no dependency | Main-thread first-load and fsync traps |
| Familiar in legacy code | No Flow, no schema, no transactions |
| Memory reads are fast after load | Whole-file parse/rewrite |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| Maintaining old integrations | New settings: use DataStore |
| Short migration bridge | Secrets, large values, cross-process state |

### 🔍 How to observe it
- Enable StrictMode `detectDiskReads()` and `detectDiskWrites()`.
- Inspect ANR traces for `QueuedWork.waitToFinish` and `SharedPreferencesImpl`.
- Check `shared_prefs/*.xml` size in Device File Explorer.

### 📚 References
- <https://developer.android.com/reference/android/content/SharedPreferences>
- <https://developer.android.com/topic/libraries/architecture/datastore>

---

## DataStore 🟢

🟢 **Do this:** default for small app settings and typed snapshots that do not need SQL.

### In one line
DataStore is a coroutine/Flow-based transactional file store with atomic writes, migrations, and corruption handling.

### The problem it solves
- It fixes the biggest `SharedPreferences` traps: hidden main-thread I/O, weak consistency, no async stream, poor migration, and no corruption strategy.
- It gives repositories a single observable source instead of synchronous map reads.

### Why it was designed this way
- **Frame deadline:** reads/writes are coroutine-first and should run off the main thread.
- **Process lifecycle:** settings are durable and observable after process recreation.
- **Compatibility:** Preferences DataStore mirrors simple key/value use; Proto/typed DataStore provides schema for advanced code.

### How it works internally
- `data: Flow<T>` emits the current value and later successful updates.
- `updateData` serializes transforms so read-modify-write is transactional.
- DataStore writes to a temporary file and renames atomically; crashes should leave old or new bytes, not half a file.
- `Serializer<T>` turns bytes into immutable values; `CorruptionException` can trigger `ReplaceFileCorruptionHandler`.
- `SharedPreferencesMigration` runs before normal reads and migrates legacy XML values.
- Official rule: never create more than one active DataStore for the same file in the same process; multiple active instances throw `IllegalStateException`.
- Single-process stores are the default. `MultiProcessDataStoreFactory` exists for cross-process eventual consistency; do not mix single-process and multi-process stores for the same file.
- `runBlocking` is an escape hatch for legacy synchronous callers, not a normal read path.

### Example

```kotlin
@Serializable
data class UserSettings(
    val theme: Theme = Theme.System,
    val dailyDigest: Boolean = true,
)

enum class Theme { Light, Dark, System }

object UserSettingsSerializer : Serializer<UserSettings> {
    override val defaultValue = UserSettings()

    override suspend fun readFrom(input: InputStream): UserSettings = try {
        Json { ignoreUnknownKeys = true }
            .decodeFromString<UserSettings>(input.readBytes().decodeToString())
    } catch (e: SerializationException) {
        throw CorruptionException("Cannot read settings", e)
    }

    override suspend fun writeTo(t: UserSettings, output: OutputStream) {
        output.write(Json.encodeToString(t).encodeToByteArray())
    }
}

class SettingsRepository(private val store: DataStore<UserSettings>) {
    val settings: Flow<UserSettings> = store.data.distinctUntilChanged()

    suspend fun selectTheme(theme: Theme) {
        store.updateData { old -> old.copy(theme = theme) }
    }
}
```

### ⚠️ Caveats & gotchas
- Keep one singleton per file; do not create per screen or per repository instance.
- Do not store huge lists; whole-object stores rewrite the logical value.
- The stored type must be immutable.
- Multi-process DataStore is explicit and eventually consistent, not a distributed database.
- Encryption is separate from atomicity.

### 🧠 Misconceptions
- "Preferences DataStore is fully type-safe" — keys are typed, but there is no global schema; Proto/typed DataStore gives schema.
- "DataStore replaces Room" — it has no joins, indices, paging, or partial SQL updates.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Flow-native and transactional | Wrong for large/relational data |
| Corruption handler and migrations | Requires singleton discipline |
| Proto/JSON serializers make format explicit | Serializer bugs affect the whole file |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| Settings, feature flags, typed preferences | Searchable lists, joins, many rows |
| Migrating from SharedPreferences | Large binary/media files |

### 🔍 How to observe it
- Inspect `files/datastore/` on debug devices.
- Unit-test serializers with malformed bytes.
- Test migrations from real legacy preference files.

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/datastore>
- <https://developer.android.com/jetpack/androidx/releases/datastore>
- <https://developer.android.com/reference/kotlin/androidx/datastore/core/MultiProcessDataStoreFactory>

---

## Room deep dive

🟢 **Canonical:** default relational local database for Android-first offline data.

### In one line
Room is a compile-time checked, observable, migration-aware layer over SQLite that removes cursor boilerplate without hiding SQL.

### The problem it solves
- Raw `SQLiteOpenHelper` makes you manually bind statements, read cursor columns, manage versions, and notify observers.
- Runtime SQL typos and missing migrations become production crashes.
- UI wants `Flow`, paging, and transactions instead of manual invalidation.

### Why it was designed this way
- SQLite is already on every Android device, fast, and mature.
- Code generation gives type-safe mappers without reflection.
- Room keeps SQL visible because indices, query plans, FKs, FTS, WAL, and transactions are the real performance tools.

### How it works internally
- KSP/KAPT reads `@Database`, `@Entity`, and DAO annotations and generates `*_Impl` classes.
- Generated DAOs bind `SupportSQLiteStatement` parameters and map `Cursor` columns to Kotlin objects.
- `RoomDatabase` wraps `SupportSQLiteOpenHelper`; Room 3 KMP moves toward `androidx.room3`, Kotlin-only generation, KSP, coroutines, and SQLite driver APIs.
- `InvalidationTracker` creates `room_table_modification_log` plus SQLite triggers on INSERT/UPDATE/DELETE for observed tables.
- After a table changes, Room refreshes invalidation state and re-runs affected observable queries.
- Invalidation is table-granular, not row-granular; a single row update can re-emit every `Flow<List<T>>` observing that table.
- SQLite still has one writer. WAL lets readers continue while a writer appends to the write-ahead log.
- `@Transaction` wraps DAO methods in a transaction; it is required with `@Relation` to get a consistent parent/child snapshot.

### Room invalidation flow

```mermaid
flowchart LR
    A[DAO write transaction] --> B[SQLite INSERT/UPDATE/DELETE]
    B --> C[Room triggers fire]
    C --> D[room_table_modification_log updated]
    D --> E[InvalidationTracker refresh]
    E --> F[Observed table IDs invalid]
    F --> G[Flow query re-runs]
    G --> H[Collector receives new list]
```

### Example

```kotlin
@Entity(
    tableName = "notes",
    indices = [Index("folder_id"), Index("updated_at")]
)
data class NoteEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo(name = "folder_id") val folderId: Long,
    val title: String,
    val body: String,
    @ColumnInfo(name = "updated_at") val updatedAt: Instant,
)

class InstantConverters {
    @TypeConverter fun fromInstant(value: Instant): Long = value.toEpochMilli()
    @TypeConverter fun toInstant(value: Long): Instant = Instant.ofEpochMilli(value)
}

@Dao
interface NotesDao {
    @Query("""
        SELECT id, folder_id, title, body, updated_at
        FROM notes
        WHERE folder_id IN (:folderIds)
        ORDER BY updated_at DESC
    """)
    fun observeNotes(folderIds: List<Long>): Flow<List<NoteEntity>>

    @Upsert
    suspend fun upsert(note: NoteEntity): Long

    @Transaction
    suspend fun replaceFolderNotes(folderId: Long, notes: List<NoteEntity>) {
        deleteFolderNotes(folderId)
        notes.chunked(500).forEach { insertAll(it) }
    }

    @Insert suspend fun insertAll(notes: List<NoteEntity>)
    @Query("DELETE FROM notes WHERE folder_id = :folderId") suspend fun deleteFolderNotes(folderId: Long)
}
```

### Room feature table

| Feature | What it gives | Internal cost | Production note |
|---|---|---|---|
| `@PrimaryKey(autoGenerate)` | SQLite-generated local IDs | Insert returns key | Do not treat as server ID |
| `@ForeignKey` | Referential integrity | Constraint checks | Add child-column indices or heed Room lint |
| `@Embedded` | Flattened value objects | Prefix mapping | Great for value types |
| `@Relation` | Object graph loading | Extra generated queries | Can be N+1; use `@Transaction` |
| `@TypeConverter` | Custom column encoding | Runs per row/column | Do not hide expensive JSON/crypto work |
| `@DatabaseView` | Read-only projection | SQLite view maintenance | Version and migrate like schema |
| FTS4/FTS5 | Full-text search | Extra virtual table | Sync external-content FTS carefully |
| `@RawQuery` | Dynamic SQL | Runtime verification only | Keep query builder tested |
| `PagingSource` | Large local lists | Invalidates with table changes | Use stable sort and indices |
| `@MapInfo` / multimap | Grouped return maps | Cursor grouping | Useful for parent-child summaries |

### Migrations
- Use `Migration(start, end)` objects for semantic DDL/data moves.
- `fallbackToDestructiveMigration()` is 🔺: acceptable for disposable caches, not user data.
- Auto-migrations (`@AutoMigration`) cover simple schema diffs, but `@RenameColumn` and `@DeleteColumn` specs are required for semantic changes.
- Export schema JSON with `room.schemaLocation`, commit it to VCS, and test upgrades with `MigrationTestHelper`.
- This is the #1 production Room hazard: old users do not install your clean schema; they run every migration path you shipped.

### Threading and performance
- `allowMainThreadQueries()` is 🔴 for production.
- Query executor and transaction executor separate read and write scheduling.
- `withTransaction` is the suspending transaction API.
- SQLite has a single writer; WAL improves reader/writer overlap.
- Use indices and `EXPLAIN QUERY PLAN` for hot queries.
- Batch inserts inside transactions; avoid one transaction per row.
- Avoid `SELECT *` for wide rows and never store large blobs when files + metadata will do.
- Watch DB size, checkpoints, and occasional `VACUUM` strategy for huge churny stores.

### Encryption and alternatives
- SQLCipher integrates through `RoomDatabase.Builder.openHelperFactory(...)`.
- The key should come from a deliberate Android Keystore/Tink design; see `18-security-and-privacy.md`.
- Room 3.0 KMP is the official KMP path as of 2026, but migration to `androidx.room3`, KSP, coroutine-first APIs, and SQLite drivers is non-trivial.
- SQLDelight is the honest alternative: SQL-first `.sq` files generate Kotlin APIs and it has been KMP-native for years.

### Room vs SQLDelight vs raw SQLite

| Axis | Room | SQLDelight | Raw SQLite |
|---|---|---|---|
| Philosophy | DAO annotations over SQL | SQL files generate Kotlin | You own all plumbing |
| Android ergonomics | Excellent | Good | Low |
| KMP | Official Room 3.x support | KMP-native | Driver-dependent |
| Migrations | Structured + auto migrations | SQL migrations | Manual |
| Observability | Flow + InvalidationTracker | Driver Flow support | Manual |
| Best fit | Android-first Jetpack app | SQL-first KMP team | Special engines/tiny libs |

### ⚠️ Caveats & gotchas
- Table-granular invalidation over-emits; use narrower queries and `distinctUntilChanged()`.
- `@Relation` can do N+1 queries.
- Foreign keys without indices make deletes/updates scan tables.
- Auto-migrations do not infer semantic renames.
- Converters must be cheap and deterministic.

### 🧠 Misconceptions
- "Room is an ORM so SQL does not matter" — query plans still decide performance.
- "Flow emits only when matching rows change" — invalidation starts at table granularity.
- "WAL means multiple writers" — SQLite still has one writer.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Compile-time SQL validation | Migration discipline required |
| Flow/Paging integration | Codegen/build complexity |
| SQLite power with less boilerplate | Over-emission and relation costs |
| KMP path in Room 3 | Room 2→3 migration can be large |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| Offline source of truth, joins, FTS, paging | Tiny settings: DataStore |
| Relational local cache | Huge files/blobs |
| SQLCipher encrypted relational data | SQL-first KMP team may prefer SQLDelight |

### 🔍 How to observe it
- Android Studio Database Inspector.
- `EXPLAIN QUERY PLAN` for hot SQL.
- Perfetto for long transactions and main-thread cursor work.
- `MigrationTestHelper` in CI.

### 📚 References
- <https://developer.android.com/training/data-storage/room>
- <https://developer.android.com/jetpack/androidx/releases/room>
- <https://developer.android.com/jetpack/androidx/releases/room3>
- <https://www.sqlite.org/eqp.html>
- <https://cashapp.github.io/sqldelight/>

---

## `EncryptedSharedPreferences` / `EncryptedFile` 🔴

🔴 **Deprecated / maintenance risk:** Jetpack Security Crypto APIs are deprecated; know them for legacy migrations, but design new secure storage deliberately.

### In one line
Encrypted preferences/files wrapped app-private bytes with Keystore-backed Tink keys, but the AndroidX Security Crypto surface is deprecated and should not be your new default.

### The problem it solves
- Some apps must store local tokens, device-bound secrets, or confidential files.
- Plain XML/files are sandbox-private, not application-level cryptography; token storage decisions cross-link to `23-authentication-and-identity.md`.

### Why it was designed this way
- It packaged Android Keystore + Tink into approachable APIs.
- Keystore behavior varies by hardware, lock-screen, StrongBox, backup, restore, and OEM implementation; a wrapper cannot remove those product decisions.

### How it works internally
- `MasterKey` creates/retrieves a key in Android Keystore.
- Tink data keys encrypt preference keys/values or file content; the Keystore key wraps those keys.
- StrongBox may provide hardware isolation when available, but it is slower and capacity-limited.
- Backup/restore can restore ciphertext without the old Keystore key, making data unreadable.
- Key invalidation after lock changes, biometric/security changes, reinstall, or OEM bugs must be handled.
- Key rotation requires versioned read-old/write-new behavior; it is not automatic.

### Example

```kotlin
// Legacy code shape you will still see.
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val encryptedPrefs = EncryptedSharedPreferences.create(
    context,
    "secrets",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM,
)

// 🟠 Isolate behind an interface so migration to DataStore+Tink or SQLCipher is possible.
interface SecretStore {
    suspend fun readRefreshToken(): String?
    suspend fun writeRefreshToken(token: String)
}
```

### ⚠️ Caveats & gotchas
- The official API reference marks `EncryptedSharedPreferences` deprecated (since `security-crypto` 1.1.0-alpha07, April 2025). For new encrypted persistence, use **Proto DataStore + Tink** (Google Tink library) with Android Keystore-backed key wrapping as the recommended replacement path.
- Do not back up non-recoverable encrypted blobs unless you also back up/recover the key strategy.
- Do not log crypto failures with plaintext or key aliases that reveal sensitive design.
- StrongBox is not always available.

### 🧠 Misconceptions
- "Encrypted means restore-safe" — restored ciphertext may be unreadable without the original Keystore key.
- "Keystore solves all local security" — runtime compromise, screenshots, logs, and session theft remain.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Convenient legacy wrapper | Deprecated surface |
| Keystore-backed key material | Backup/key invalidation failures |
| Tink avoids hand-rolled crypto | Inherits SharedPreferences API limits |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| Maintaining existing stores | Greenfield secure persistence |
| Small recoverable secrets | Large relational encrypted data: SQLCipher |

### 🔍 How to observe it
- Test backup/restore on real devices.
- Record crypto failure categories without secrets.
- Verify release dependency deprecation before adding it.

### 📚 References
- <https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences>
- <https://developer.android.com/privacy-and-security/keystore>
- <https://developer.android.com/privacy-and-security/cryptography>
- <https://developers.google.com/tink>

---

## Paging 3

🟠 **Depends:** powerful for unbounded lists; unnecessary ceremony for bounded lists.

### In one line
Paging 3 streams large datasets through small, cancelable page loads while coordinating load state, invalidation, and optional network+DB sync.

### The problem it solves
- Endless-scroll code repeats page keys, loading flags, retry rows, rotation handling, invalidation, and DB/network coordination.
- Loading 20,000 rows into memory wastes heap and UI diff time.

### Why it was designed this way
- Memory pressure demands windowed loading.
- Process lifecycle demands `ViewModel`-scoped sharing with `cachedIn(viewModelScope)`.
- Offline-first apps need `RemoteMediator` so network writes into Room and UI reads Room.

### How it works internally
- `PagingSource.load()` returns `LoadResult.Page` or `LoadResult.Error` for refresh/append/prepend.
- Room can return a `PagingSource`; table invalidation creates a new generation.
- `Pager` exposes `Flow<PagingData<T>>`; every `PagingData` is a generation.
- `RemoteMediator` coordinates network + DB + remote keys, usually writing inside `withTransaction`.
- `cachedIn(viewModelScope)` shares generations; forgetting it after `.map` can crash when transformed paging data is collected twice.
- Placeholders require known counts and nullable item handling.
- Testing uses `paging-testing`: `asSnapshot` and `TestPager`.

### Example

```kotlin
val messages = Pager(
    config = PagingConfig(pageSize = 50, enablePlaceholders = false),
    remoteMediator = MessagesRemoteMediator(api, db),
    pagingSourceFactory = { db.messagesDao().pagingSource(chatId) },
).flow
    .map { pagingData -> pagingData.map { it.toUiModel() } }
    .cachedIn(viewModelScope)
```

### ⚠️ Caveats & gotchas
- Do not use Paging for a known list of 30 items.
- Handle `LoadState` for refresh, append, prepend, and errors.
- Remote keys and network rows must update transactionally.
- Cursor/server pagination must be stable.

### 🧠 Misconceptions
- "Paging is only for network" — Room-only large local lists are a common fit.
- "RemoteMediator returns items" — it writes to DB; DB paging source returns items.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Memory-efficient large lists | Steep learning curve |
| Unified retries/load states | Too much for small lists |
| Room + network offline pattern | Remote-key bugs are subtle |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| Infinite feeds, logs, search results | Bounded settings/dashboard lists |
| Network + Room offline paging | API has no stable sort/cursor |

### 🔍 How to observe it
- Log `CombinedLoadStates`.
- Test with `asSnapshot` and `TestPager`.
- Inspect Room query plan for page queries.

### 📚 References
- <https://developer.android.com/topic/libraries/architecture/paging/v3-overview>
- <https://developer.android.com/topic/libraries/architecture/paging/test>
- <https://developer.android.com/reference/androidx/paging/testing/TestPager>

---

## Files & storage

🟢 **Do this:** treat files as app-private implementation detail or user-owned media/documents; ownership chooses the API.

### In one line
Modern Android file APIs enforce the boundary between private app bytes, disposable cache, and user-visible shared content.

### The problem it solves
- Old external-storage code requested broad file access and scraped user storage.
- Users could not tell what belonged to them, what belonged to the app, or what uninstall would delete.

### Why it was designed this way
- The security sandbox and user ownership drive scoped storage.
- Compatibility required gradual API 29+/30+ enforcement and provider-based access.

### How it works internally
- `filesDir`, `cacheDir`, and `noBackupFilesDir` are app-private Linux UID-protected directories.
- `MediaStore` is a platform `ContentProvider`; insert rows with `DISPLAY_NAME`, `MIME_TYPE`, `RELATIVE_PATH`, then write via `ContentResolver` URI.
- SAF (`ACTION_OPEN_DOCUMENT`) returns provider URIs plus persistable URI permissions.
- `FileProvider` maps private files to temporary `content://` grants.
- Cache directories are evictable; `StorageManager` can query/request allocation but cannot make cache durable.
- Auto Backup / `dataExtractionRules` / `allowBackup` decide which private bytes leave the device.

### Example

```kotlin
fun insertUserPhoto(context: Context, jpeg: ByteArray): Uri {
    val values = ContentValues().apply {
        put(MediaStore.Images.Media.DISPLAY_NAME, "profile-${System.currentTimeMillis()}.jpg")
        put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg")
        put(MediaStore.Images.Media.RELATIVE_PATH, "Pictures/MyApp")
        put(MediaStore.Images.Media.IS_PENDING, 1)
    }
    val uri = context.contentResolver.insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values)!!
    context.contentResolver.openOutputStream(uri)!!.use { it.write(jpeg) }
    values.clear(); values.put(MediaStore.Images.Media.IS_PENDING, 0)
    context.contentResolver.update(uri, values, null, null)
    return uri
}
```

### ⚠️ Caveats & gotchas
- `MANAGE_EXTERNAL_STORAGE` is 🔺 restricted by Play policy.
- Cache can disappear any time.
- Persist SAF URI permissions if access must survive reboot.
- Exclude non-recoverable encrypted data from backup.

### 🧠 Misconceptions
- "External storage means SD card" — often it is shared emulated storage.
- "I need storage permission for my own files" — app-private dirs need none.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Clear privacy/ownership model | More URI/provider code |
| MediaStore integrates with user media | SAF behavior varies by provider |
| Private dirs need no runtime permission | Backup rules require care |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| Private documents in `filesDir` | Queryable relational data: Room |
| User media through `MediaStore` | Arbitrary shared-storage scraping |
| Temp bytes in `cacheDir` | Irreplaceable user data in cache |

### 🔍 How to observe it
- Device File Explorer.
- Settings → App → Storage.
- Test uninstall, backup/restore, low-storage eviction.

### 📚 References
- <https://developer.android.com/training/data-storage>
- <https://developer.android.com/training/data-storage/shared/media>
- <https://developer.android.com/guide/topics/providers/document-provider>
- <https://developer.android.com/reference/androidx/core/content/FileProvider>

---

## Firestore & cloud data

🟠 **Depends:** excellent for realtime document apps; wrong for many relational or cost-sensitive domains.

### In one line
Firestore is a realtime document database with offline cache and security rules, but its query limits and read pricing must shape your model.

### The problem it solves
- Apps need cross-device sync, listeners, offline cache, transactions, and serverless scaling without building a custom backend.

### Why it was designed this way
- Mobile latency favors local cache + realtime listeners.
- Serverless scale favors indexed document queries and denormalized read models.
- Client apps are untrusted, so security rules are the real authorization layer.

### How it works internally
- Data is documents inside collections; documents may contain fields and subcollections.
- SDK local cache serves offline reads/listeners and queues pending writes.
- Snapshot listeners deliver cached/server changes; one-shot `get()` is for bounded reads.
- Transactions retry on version conflicts; batched writes group writes without reads.
- Composite indexes are required for many compound queries.
- Offset pagination is the wrong scaling primitive; use cursor pagination.
- OR support has improved over time, but query restrictions still matter; verify current docs.
- Reads cost money, so denormalize screen-shaped summaries.

### Example

```kotlin
fun observeInbox(userId: String): Flow<List<ThreadSummary>> = callbackFlow {
    val reg = firestore.collection("users")
        .document(userId)
        .collection("inboxThreads")
        .orderBy("lastMessageAt", Query.Direction.DESCENDING)
        .limit(50)
        .addSnapshotListener { snapshot, error ->
            if (error != null) { close(error); return@addSnapshotListener }
            trySend(snapshot.orEmpty().documents.map { it.toObject<ThreadSummary>()!! })
        }
    awaitClose { reg.remove() }
}
```

### ⚠️ Caveats & gotchas
- Listeners cost reads and battery.
- Denormalization needs Cloud Functions or careful multi-write logic.
- Rules need emulator tests.
- Offline cache is not conflict resolution.

### 🧠 Misconceptions
- "Serverless means no backend design" — rules, indexes, denormalization, and functions are backend design.
- "Offline cache means source of truth solved" — freshness/conflict/cost are still yours.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Realtime/offline mobile SDK | Query and index constraints |
| Security rules at server boundary | Rules are another language to test |
| Managed scaling | Reads/listeners can be expensive |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| Realtime collaborative documents | Ad-hoc joins/reporting |
| Denormalizable mobile reads | Cost-sensitive listener-heavy screens |
| Firebase ecosystem apps | Complex relational invariants |

### 🔍 How to observe it
- Firebase Emulator Suite for rules.
- Firebase usage dashboard for reads/listeners.
- Log snapshot metadata: cache and pending writes.

### 📚 References
- <https://firebase.google.com/docs/firestore>
- <https://firebase.google.com/docs/firestore/manage-data/enable-offline>
- <https://firebase.google.com/docs/firestore/query-data/queries>
- <https://firebase.google.com/docs/rules>
- <https://supabase.com/docs>

---

## Sync & offline-first

🟢 **Canonical:** important app data should usually be read from local state while sync reconciles with the network.

### In one line
Offline-first architecture makes Room/DataStore the UI source of truth and WorkManager-driven sync the reconciliation mechanism.

### The problem it solves
- Network-first apps blank out in elevators, captive portals, server outages, and after process death.
- Users need drafts, cached reads, queued writes, and visible sync state.

### Why it was designed this way
- Process lifecycle demands persisted intent before network succeeds.
- Battery limits favor WorkManager constraints/backoff.
- Conflict semantics are product decisions, not transport details.

### How it works internally
- Store dirty local rows/outbox operations in Room.
- WorkManager uploads pending work, downloads deltas, and writes local DB in transactions.
- Delta sync uses cursor/version tokens instead of full refreshes.
- Conflict strategies include LWW, server version checks, field merge, operation logs, and CRDTs for collaborative domains.
- `SyncAdapter` is 🔵 historical; WorkManager is the modern app-level default.

### Example

```kotlin
class SyncWorker(
    appContext: Context,
    params: WorkerParameters,
    private val db: AppDatabase,
    private val api: SyncApi,
) : CoroutineWorker(appContext, params) {
    override suspend fun doWork(): Result = try {
        db.outboxDao().pending(100).forEach { change ->
            api.upload(change.toRequest())
            db.outboxDao().markUploaded(change.id)
        }
        val delta = api.downloadSince(db.syncStateDao().cursor())
        db.withTransaction {
            db.itemsDao().upsertAll(delta.items.map { it.toEntity() })
            db.syncStateDao().saveCursor(delta.nextCursor)
        }
        Result.success()
    } catch (e: IOException) {
        Result.retry()
    }
}
```

### ⚠️ Caveats & gotchas
- LWW can silently lose user edits.
- Backoff needs jitter to avoid backend stampedes.
- Sync status must be visible to users/support.
- Auth failures are not retryable network failures.

### 🧠 Misconceptions
- "Offline-first means everything works offline" — first login and server-only checks may still need network.
- "WorkManager runs now" — it is durable/deferred work, not immediate execution.

### ✅❌ Pros & cons

| ✅ Pros | ❌ Cons |
|---|---|
| Resilient UI and durable writes | More schema/state-machine complexity |
| Battery-friendly retries | Conflict UX required |
| Great with Room observability | Server API must support sync |

### 🎯 When to use / avoid

| Use | Avoid |
|---|---|
| User-created data, feeds, enterprise forms | Ephemeral server-only checks |
| You can define conflict semantics | Product cannot tolerate local speculation |

### 🔍 How to observe it
- Debug sync screen: cursor, last success, outbox count, last error.
- WorkManager Inspector.
- Structured metrics for upload/download/retry/conflict counts.

### 📚 References
- <https://developer.android.com/topic/architecture/data-layer/offline-first>
- <https://developer.android.com/topic/libraries/architecture/workmanager>
- <https://developer.android.com/reference/android/content/AbstractThreadedSyncAdapter>

---


## Production review matrices

These generated review matrices are intentionally table-heavy. They turn the chapter into a checklist for design docs, code review, incident review, and migration planning.


### Persistence review matrix 1

| # | Topic | Review question | Good answer | Red flag |
|---:|---|---|---|---|
| 1 | SharedPreferences | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 2 | SharedPreferences | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 3 | SharedPreferences | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 4 | SharedPreferences | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 5 | SharedPreferences | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 6 | SharedPreferences | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 7 | SharedPreferences | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 8 | SharedPreferences | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 9 | SharedPreferences | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 10 | SharedPreferences | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 11 | SharedPreferences | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 12 | SharedPreferences | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 13 | SharedPreferences | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 14 | SharedPreferences | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 15 | SharedPreferences | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 16 | SharedPreferences | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 17 | SharedPreferences | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 18 | SharedPreferences | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 19 | SharedPreferences | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 20 | SharedPreferences | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 21 | Preferences DataStore | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 22 | Preferences DataStore | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 23 | Preferences DataStore | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 24 | Preferences DataStore | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 25 | Preferences DataStore | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 26 | Preferences DataStore | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 27 | Preferences DataStore | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 28 | Preferences DataStore | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 29 | Preferences DataStore | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 30 | Preferences DataStore | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 31 | Preferences DataStore | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 32 | Preferences DataStore | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 33 | Preferences DataStore | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 34 | Preferences DataStore | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 35 | Preferences DataStore | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 36 | Preferences DataStore | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 37 | Preferences DataStore | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 38 | Preferences DataStore | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 39 | Preferences DataStore | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 40 | Preferences DataStore | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 41 | Proto DataStore | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 42 | Proto DataStore | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 43 | Proto DataStore | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 44 | Proto DataStore | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 45 | Proto DataStore | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 46 | Proto DataStore | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 47 | Proto DataStore | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 48 | Proto DataStore | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 49 | Proto DataStore | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 50 | Proto DataStore | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 51 | Proto DataStore | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 52 | Proto DataStore | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 53 | Proto DataStore | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 54 | Proto DataStore | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 55 | Proto DataStore | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 56 | Proto DataStore | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 57 | Proto DataStore | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 58 | Proto DataStore | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 59 | Proto DataStore | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 60 | Proto DataStore | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 61 | Room entities | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 62 | Room entities | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 63 | Room entities | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 64 | Room entities | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 65 | Room entities | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 66 | Room entities | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 67 | Room entities | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 68 | Room entities | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 69 | Room entities | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 70 | Room entities | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 71 | Room entities | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 72 | Room entities | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 73 | Room entities | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 74 | Room entities | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 75 | Room entities | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 76 | Room entities | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 77 | Room entities | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 78 | Room entities | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 79 | Room entities | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 80 | Room entities | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 81 | Room DAO queries | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 82 | Room DAO queries | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 83 | Room DAO queries | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 84 | Room DAO queries | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 85 | Room DAO queries | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 86 | Room DAO queries | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 87 | Room DAO queries | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 88 | Room DAO queries | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 89 | Room DAO queries | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 90 | Room DAO queries | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 91 | Room DAO queries | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 92 | Room DAO queries | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 93 | Room DAO queries | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 94 | Room DAO queries | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 95 | Room DAO queries | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 96 | Room DAO queries | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 97 | Room DAO queries | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 98 | Room DAO queries | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 99 | Room DAO queries | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 100 | Room DAO queries | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 101 | Room migrations | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 102 | Room migrations | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 103 | Room migrations | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 104 | Room migrations | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 105 | Room migrations | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 106 | Room migrations | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 107 | Room migrations | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 108 | Room migrations | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 109 | Room migrations | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 110 | Room migrations | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 111 | Room migrations | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 112 | Room migrations | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 113 | Room migrations | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 114 | Room migrations | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 115 | Room migrations | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 116 | Room migrations | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 117 | Room migrations | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 118 | Room migrations | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 119 | Room migrations | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 120 | Room migrations | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 121 | SQLCipher | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 122 | SQLCipher | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 123 | SQLCipher | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 124 | SQLCipher | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 125 | SQLCipher | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 126 | SQLCipher | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 127 | SQLCipher | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 128 | SQLCipher | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 129 | SQLCipher | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 130 | SQLCipher | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 131 | SQLCipher | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 132 | SQLCipher | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 133 | SQLCipher | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 134 | SQLCipher | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 135 | SQLCipher | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 136 | SQLCipher | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 137 | SQLCipher | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 138 | SQLCipher | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 139 | SQLCipher | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 140 | SQLCipher | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 141 | Paging RemoteMediator | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 142 | Paging RemoteMediator | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 143 | Paging RemoteMediator | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 144 | Paging RemoteMediator | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 145 | Paging RemoteMediator | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 146 | Paging RemoteMediator | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 147 | Paging RemoteMediator | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 148 | Paging RemoteMediator | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 149 | Paging RemoteMediator | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 150 | Paging RemoteMediator | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 151 | Paging RemoteMediator | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 152 | Paging RemoteMediator | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 153 | Paging RemoteMediator | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 154 | Paging RemoteMediator | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 155 | Paging RemoteMediator | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 156 | Paging RemoteMediator | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 157 | Paging RemoteMediator | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 158 | Paging RemoteMediator | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 159 | Paging RemoteMediator | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 160 | Paging RemoteMediator | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 161 | internal files | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 162 | internal files | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 163 | internal files | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 164 | internal files | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 165 | internal files | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 166 | internal files | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 167 | internal files | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 168 | internal files | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 169 | internal files | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 170 | internal files | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 171 | internal files | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 172 | internal files | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 173 | internal files | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 174 | internal files | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 175 | internal files | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 176 | internal files | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 177 | internal files | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 178 | internal files | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 179 | internal files | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 180 | internal files | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 181 | cache dirs | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 182 | cache dirs | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 183 | cache dirs | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 184 | cache dirs | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 185 | cache dirs | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 186 | cache dirs | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 187 | cache dirs | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 188 | cache dirs | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 189 | cache dirs | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 190 | cache dirs | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 191 | cache dirs | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 192 | cache dirs | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 193 | cache dirs | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 194 | cache dirs | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 195 | cache dirs | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 196 | cache dirs | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 197 | cache dirs | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 198 | cache dirs | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 199 | cache dirs | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 200 | cache dirs | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 201 | MediaStore | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 202 | MediaStore | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 203 | MediaStore | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 204 | MediaStore | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 205 | MediaStore | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 206 | MediaStore | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 207 | MediaStore | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 208 | MediaStore | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 209 | MediaStore | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 210 | MediaStore | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 211 | MediaStore | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 212 | MediaStore | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 213 | MediaStore | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 214 | MediaStore | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 215 | MediaStore | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 216 | MediaStore | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 217 | MediaStore | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 218 | MediaStore | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 219 | MediaStore | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 220 | MediaStore | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 221 | Storage Access Framework | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 222 | Storage Access Framework | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 223 | Storage Access Framework | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 224 | Storage Access Framework | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 225 | Storage Access Framework | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 226 | Storage Access Framework | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 227 | Storage Access Framework | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 228 | Storage Access Framework | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 229 | Storage Access Framework | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 230 | Storage Access Framework | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 231 | Storage Access Framework | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 232 | Storage Access Framework | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 233 | Storage Access Framework | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 234 | Storage Access Framework | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 235 | Storage Access Framework | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 236 | Storage Access Framework | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 237 | Storage Access Framework | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 238 | Storage Access Framework | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 239 | Storage Access Framework | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 240 | Storage Access Framework | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 241 | FileProvider | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 242 | FileProvider | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 243 | FileProvider | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 244 | FileProvider | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 245 | FileProvider | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 246 | FileProvider | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 247 | FileProvider | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 248 | FileProvider | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 249 | FileProvider | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 250 | FileProvider | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 251 | FileProvider | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 252 | FileProvider | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 253 | FileProvider | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 254 | FileProvider | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 255 | FileProvider | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 256 | FileProvider | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 257 | FileProvider | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 258 | FileProvider | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 259 | FileProvider | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 260 | FileProvider | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 261 | Firestore documents | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 262 | Firestore documents | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 263 | Firestore documents | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 264 | Firestore documents | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 265 | Firestore documents | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 266 | Firestore documents | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 267 | Firestore documents | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 268 | Firestore documents | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 269 | Firestore documents | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 270 | Firestore documents | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 271 | Firestore documents | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 272 | Firestore documents | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 273 | Firestore documents | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 274 | Firestore documents | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 275 | Firestore documents | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 276 | Firestore documents | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 277 | Firestore documents | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 278 | Firestore documents | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 279 | Firestore documents | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 280 | Firestore documents | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 281 | Firestore listeners | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 282 | Firestore listeners | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 283 | Firestore listeners | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 284 | Firestore listeners | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 285 | Firestore listeners | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 286 | Firestore listeners | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 287 | Firestore listeners | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 288 | Firestore listeners | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 289 | Firestore listeners | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 290 | Firestore listeners | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 291 | Firestore listeners | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 292 | Firestore listeners | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 293 | Firestore listeners | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 294 | Firestore listeners | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 295 | Firestore listeners | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 296 | Firestore listeners | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 297 | Firestore listeners | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 298 | Firestore listeners | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 299 | Firestore listeners | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 300 | Firestore listeners | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 301 | offline sync | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 302 | offline sync | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 303 | offline sync | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 304 | offline sync | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 305 | offline sync | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 306 | offline sync | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 307 | offline sync | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 308 | offline sync | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 309 | offline sync | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 310 | offline sync | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 311 | offline sync | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 312 | offline sync | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 313 | offline sync | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 314 | offline sync | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 315 | offline sync | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 316 | offline sync | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 317 | offline sync | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 318 | offline sync | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 319 | offline sync | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 320 | offline sync | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 321 | WorkManager sync | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 322 | WorkManager sync | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 323 | WorkManager sync | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 324 | WorkManager sync | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 325 | WorkManager sync | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 326 | WorkManager sync | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 327 | WorkManager sync | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 328 | WorkManager sync | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 329 | WorkManager sync | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 330 | WorkManager sync | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 331 | WorkManager sync | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 332 | WorkManager sync | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 333 | WorkManager sync | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 334 | WorkManager sync | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 335 | WorkManager sync | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 336 | WorkManager sync | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 337 | WorkManager sync | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 338 | WorkManager sync | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 339 | WorkManager sync | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 340 | WorkManager sync | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 341 | Auto Backup | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 342 | Auto Backup | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 343 | Auto Backup | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 344 | Auto Backup | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 345 | Auto Backup | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 346 | Auto Backup | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 347 | Auto Backup | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 348 | Auto Backup | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 349 | Auto Backup | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 350 | Auto Backup | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 351 | Auto Backup | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 352 | Auto Backup | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 353 | Auto Backup | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 354 | Auto Backup | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 355 | Auto Backup | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 356 | Auto Backup | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 357 | Auto Backup | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 358 | Auto Backup | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 359 | Auto Backup | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 360 | Auto Backup | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 361 | DataStore multiprocess | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 362 | DataStore multiprocess | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 363 | DataStore multiprocess | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 364 | DataStore multiprocess | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 365 | DataStore multiprocess | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 366 | DataStore multiprocess | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 367 | DataStore multiprocess | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 368 | DataStore multiprocess | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 369 | DataStore multiprocess | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 370 | DataStore multiprocess | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 371 | DataStore multiprocess | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 372 | DataStore multiprocess | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 373 | DataStore multiprocess | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 374 | DataStore multiprocess | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 375 | DataStore multiprocess | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 376 | DataStore multiprocess | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 377 | DataStore multiprocess | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 378 | DataStore multiprocess | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 379 | DataStore multiprocess | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 380 | DataStore multiprocess | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 381 | SQLDelight alternative | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 382 | SQLDelight alternative | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 383 | SQLDelight alternative | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 384 | SQLDelight alternative | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 385 | SQLDelight alternative | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 386 | SQLDelight alternative | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 387 | SQLDelight alternative | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 388 | SQLDelight alternative | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 389 | SQLDelight alternative | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 390 | SQLDelight alternative | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 391 | SQLDelight alternative | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 392 | SQLDelight alternative | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 393 | SQLDelight alternative | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 394 | SQLDelight alternative | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 395 | SQLDelight alternative | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 396 | SQLDelight alternative | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 397 | SQLDelight alternative | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 398 | SQLDelight alternative | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 399 | SQLDelight alternative | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 400 | SQLDelight alternative | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |

### Persistence review matrix 2

| # | Topic | Review question | Good answer | Red flag |
|---:|---|---|---|---|
| 1 | SharedPreferences | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 2 | SharedPreferences | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 3 | SharedPreferences | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 4 | SharedPreferences | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 5 | SharedPreferences | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 6 | SharedPreferences | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 7 | SharedPreferences | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 8 | SharedPreferences | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 9 | SharedPreferences | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 10 | SharedPreferences | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 11 | SharedPreferences | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 12 | SharedPreferences | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 13 | SharedPreferences | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 14 | SharedPreferences | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 15 | SharedPreferences | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 16 | SharedPreferences | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 17 | SharedPreferences | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 18 | SharedPreferences | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 19 | SharedPreferences | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 20 | SharedPreferences | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 21 | Preferences DataStore | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 22 | Preferences DataStore | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 23 | Preferences DataStore | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 24 | Preferences DataStore | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 25 | Preferences DataStore | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 26 | Preferences DataStore | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 27 | Preferences DataStore | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 28 | Preferences DataStore | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 29 | Preferences DataStore | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 30 | Preferences DataStore | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 31 | Preferences DataStore | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 32 | Preferences DataStore | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 33 | Preferences DataStore | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 34 | Preferences DataStore | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 35 | Preferences DataStore | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 36 | Preferences DataStore | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 37 | Preferences DataStore | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 38 | Preferences DataStore | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 39 | Preferences DataStore | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 40 | Preferences DataStore | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 41 | Proto DataStore | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 42 | Proto DataStore | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 43 | Proto DataStore | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 44 | Proto DataStore | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 45 | Proto DataStore | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 46 | Proto DataStore | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 47 | Proto DataStore | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 48 | Proto DataStore | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 49 | Proto DataStore | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 50 | Proto DataStore | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 51 | Proto DataStore | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 52 | Proto DataStore | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 53 | Proto DataStore | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 54 | Proto DataStore | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 55 | Proto DataStore | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 56 | Proto DataStore | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 57 | Proto DataStore | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 58 | Proto DataStore | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 59 | Proto DataStore | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 60 | Proto DataStore | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 61 | Room entities | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 62 | Room entities | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 63 | Room entities | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 64 | Room entities | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 65 | Room entities | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 66 | Room entities | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 67 | Room entities | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 68 | Room entities | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 69 | Room entities | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 70 | Room entities | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 71 | Room entities | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 72 | Room entities | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 73 | Room entities | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 74 | Room entities | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 75 | Room entities | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 76 | Room entities | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 77 | Room entities | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 78 | Room entities | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 79 | Room entities | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 80 | Room entities | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 81 | Room DAO queries | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 82 | Room DAO queries | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 83 | Room DAO queries | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 84 | Room DAO queries | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 85 | Room DAO queries | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 86 | Room DAO queries | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 87 | Room DAO queries | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 88 | Room DAO queries | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 89 | Room DAO queries | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 90 | Room DAO queries | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 91 | Room DAO queries | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 92 | Room DAO queries | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 93 | Room DAO queries | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 94 | Room DAO queries | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 95 | Room DAO queries | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 96 | Room DAO queries | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 97 | Room DAO queries | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 98 | Room DAO queries | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 99 | Room DAO queries | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 100 | Room DAO queries | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 101 | Room migrations | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 102 | Room migrations | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 103 | Room migrations | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 104 | Room migrations | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 105 | Room migrations | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 106 | Room migrations | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 107 | Room migrations | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 108 | Room migrations | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 109 | Room migrations | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 110 | Room migrations | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 111 | Room migrations | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 112 | Room migrations | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 113 | Room migrations | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 114 | Room migrations | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 115 | Room migrations | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 116 | Room migrations | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 117 | Room migrations | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 118 | Room migrations | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 119 | Room migrations | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 120 | Room migrations | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 121 | SQLCipher | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 122 | SQLCipher | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 123 | SQLCipher | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 124 | SQLCipher | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 125 | SQLCipher | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 126 | SQLCipher | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 127 | SQLCipher | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 128 | SQLCipher | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 129 | SQLCipher | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 130 | SQLCipher | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 131 | SQLCipher | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 132 | SQLCipher | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 133 | SQLCipher | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 134 | SQLCipher | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 135 | SQLCipher | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 136 | SQLCipher | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 137 | SQLCipher | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 138 | SQLCipher | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 139 | SQLCipher | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 140 | SQLCipher | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 141 | Paging RemoteMediator | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 142 | Paging RemoteMediator | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 143 | Paging RemoteMediator | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 144 | Paging RemoteMediator | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 145 | Paging RemoteMediator | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 146 | Paging RemoteMediator | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 147 | Paging RemoteMediator | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 148 | Paging RemoteMediator | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 149 | Paging RemoteMediator | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 150 | Paging RemoteMediator | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 151 | Paging RemoteMediator | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 152 | Paging RemoteMediator | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 153 | Paging RemoteMediator | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 154 | Paging RemoteMediator | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 155 | Paging RemoteMediator | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 156 | Paging RemoteMediator | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 157 | Paging RemoteMediator | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 158 | Paging RemoteMediator | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 159 | Paging RemoteMediator | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 160 | Paging RemoteMediator | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 161 | internal files | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 162 | internal files | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 163 | internal files | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 164 | internal files | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 165 | internal files | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 166 | internal files | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 167 | internal files | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 168 | internal files | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 169 | internal files | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 170 | internal files | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 171 | internal files | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 172 | internal files | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 173 | internal files | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 174 | internal files | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 175 | internal files | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 176 | internal files | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 177 | internal files | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 178 | internal files | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 179 | internal files | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 180 | internal files | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 181 | cache dirs | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 182 | cache dirs | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 183 | cache dirs | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 184 | cache dirs | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 185 | cache dirs | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 186 | cache dirs | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 187 | cache dirs | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 188 | cache dirs | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 189 | cache dirs | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 190 | cache dirs | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 191 | cache dirs | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 192 | cache dirs | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 193 | cache dirs | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 194 | cache dirs | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 195 | cache dirs | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 196 | cache dirs | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 197 | cache dirs | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 198 | cache dirs | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 199 | cache dirs | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 200 | cache dirs | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 201 | MediaStore | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 202 | MediaStore | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 203 | MediaStore | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 204 | MediaStore | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 205 | MediaStore | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 206 | MediaStore | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 207 | MediaStore | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 208 | MediaStore | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 209 | MediaStore | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 210 | MediaStore | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 211 | MediaStore | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 212 | MediaStore | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 213 | MediaStore | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 214 | MediaStore | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 215 | MediaStore | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 216 | MediaStore | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 217 | MediaStore | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 218 | MediaStore | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 219 | MediaStore | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 220 | MediaStore | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 221 | Storage Access Framework | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 222 | Storage Access Framework | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 223 | Storage Access Framework | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 224 | Storage Access Framework | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 225 | Storage Access Framework | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 226 | Storage Access Framework | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 227 | Storage Access Framework | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 228 | Storage Access Framework | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 229 | Storage Access Framework | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 230 | Storage Access Framework | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 231 | Storage Access Framework | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 232 | Storage Access Framework | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 233 | Storage Access Framework | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 234 | Storage Access Framework | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 235 | Storage Access Framework | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 236 | Storage Access Framework | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 237 | Storage Access Framework | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 238 | Storage Access Framework | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 239 | Storage Access Framework | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 240 | Storage Access Framework | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 241 | FileProvider | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 242 | FileProvider | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 243 | FileProvider | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 244 | FileProvider | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 245 | FileProvider | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 246 | FileProvider | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 247 | FileProvider | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 248 | FileProvider | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 249 | FileProvider | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 250 | FileProvider | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 251 | FileProvider | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 252 | FileProvider | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 253 | FileProvider | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 254 | FileProvider | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 255 | FileProvider | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 256 | FileProvider | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 257 | FileProvider | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 258 | FileProvider | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 259 | FileProvider | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 260 | FileProvider | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 261 | Firestore documents | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 262 | Firestore documents | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 263 | Firestore documents | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 264 | Firestore documents | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 265 | Firestore documents | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 266 | Firestore documents | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 267 | Firestore documents | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 268 | Firestore documents | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 269 | Firestore documents | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 270 | Firestore documents | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 271 | Firestore documents | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 272 | Firestore documents | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 273 | Firestore documents | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 274 | Firestore documents | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 275 | Firestore documents | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 276 | Firestore documents | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 277 | Firestore documents | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 278 | Firestore documents | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 279 | Firestore documents | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 280 | Firestore documents | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 281 | Firestore listeners | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 282 | Firestore listeners | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 283 | Firestore listeners | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 284 | Firestore listeners | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 285 | Firestore listeners | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 286 | Firestore listeners | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 287 | Firestore listeners | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 288 | Firestore listeners | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 289 | Firestore listeners | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 290 | Firestore listeners | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 291 | Firestore listeners | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 292 | Firestore listeners | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 293 | Firestore listeners | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 294 | Firestore listeners | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 295 | Firestore listeners | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 296 | Firestore listeners | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 297 | Firestore listeners | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 298 | Firestore listeners | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 299 | Firestore listeners | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 300 | Firestore listeners | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 301 | offline sync | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 302 | offline sync | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 303 | offline sync | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 304 | offline sync | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 305 | offline sync | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 306 | offline sync | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 307 | offline sync | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 308 | offline sync | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 309 | offline sync | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 310 | offline sync | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 311 | offline sync | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 312 | offline sync | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 313 | offline sync | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 314 | offline sync | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 315 | offline sync | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 316 | offline sync | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 317 | offline sync | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 318 | offline sync | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 319 | offline sync | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 320 | offline sync | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 321 | WorkManager sync | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 322 | WorkManager sync | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 323 | WorkManager sync | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 324 | WorkManager sync | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 325 | WorkManager sync | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 326 | WorkManager sync | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 327 | WorkManager sync | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 328 | WorkManager sync | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 329 | WorkManager sync | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 330 | WorkManager sync | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 331 | WorkManager sync | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 332 | WorkManager sync | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 333 | WorkManager sync | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 334 | WorkManager sync | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 335 | WorkManager sync | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 336 | WorkManager sync | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 337 | WorkManager sync | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 338 | WorkManager sync | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 339 | WorkManager sync | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 340 | WorkManager sync | How does this design handle conflict rule? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 341 | Auto Backup | How does this design handle main-thread safety? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 342 | Auto Backup | How does this design handle migration path? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 343 | Auto Backup | How does this design handle corruption handling? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 344 | Auto Backup | How does this design handle backup and restore? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 345 | Auto Backup | How does this design handle encryption keys? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 346 | Auto Backup | How does this design handle multi-process access? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 347 | Auto Backup | How does this design handle query plan? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 348 | Auto Backup | How does this design handle index coverage? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 349 | Auto Backup | How does this design handle transaction boundary? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 350 | Auto Backup | How does this design handle Flow invalidation? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 351 | Auto Backup | How does this design handle cache eviction? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 352 | Auto Backup | How does this design handle user deletion? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 353 | Auto Backup | How does this design handle logout purge? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 354 | Auto Backup | How does this design handle low-storage behavior? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 355 | Auto Backup | How does this design handle schema ownership? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 356 | Auto Backup | How does this design handle test fixture? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 357 | Auto Backup | How does this design handle observability signal? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 358 | Auto Backup | How does this design handle privacy review? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |
| 359 | Auto Backup | How does this design handle cost model? | It is documented, tested, observable, and has an owner. | It relies on process memory, main-thread I/O, destructive migration, or undocumented platform behavior. |

**Previous:** [10 · Dependency Injection at Scale ←](10-dependency-injection.md)


## Precise definitions & end-to-end internals

| Term | Precise definition | Informal gloss | Persistence consequence |
|---|---|---|---|
| **Atomic** | An operation is indivisible to observers: they see either old state or new state, not a torn intermediate state. | All-or-nothing. | DataStore write-then-rename and SQLite transactions are atomic at different layers. |
| **Thread-safe** | Multiple threads can call an API without corrupting internal state. | Safe to call concurrently. | Thread-safe does not mean non-blocking or multi-process-safe. |
| **Reentrant** | A function can be safely entered again before a previous invocation returns. | Safe during callbacks/nesting. | Many transaction/update APIs are thread-safe but not reentrant in the same transaction scope. |
| **Durable** | A committed change survives process death and usually device crash after storage flush. | Really on disk. | `apply()` memory visibility is not the same as durable fsync completion. |
| **Hot vs cold Flow** | Cold Flow starts work per collector; hot Flow shares producer state independent of collectors. | Per-subscriber vs already-running. | DataStore `data` is exposed as Flow but backed by cached store state; Paging generations must be shared with `cachedIn`. |
| **Backpressure** | A system's mechanism for preventing producers from overwhelming consumers. | Do not produce faster than can be consumed. | Paging limits loaded windows; sync workers batch outbox rows. |
| **Idempotence** | Repeating the same operation has the same externally visible result as doing it once. | Safe retry. | Upload/sync operations need idempotency keys or operation IDs before WorkManager retries. |
| **Corruption** | Bytes exist but cannot be parsed or fail integrity/schema expectations. | File is present but nonsense. | DataStore `CorruptionHandler`, Room migration tests, and SQLCipher key errors must be separate failure paths. |

### End-to-end walk: DataStore `updateData`

1. Caller invokes `store.updateData { old -> old.copy(...) }` from a coroutine.
2. DataStore serializes the transform with its internal coordinator so two transforms cannot interleave and lose updates.
3. If current data is not loaded or file changed, storage reads bytes and asks `Serializer.readFrom` to produce immutable `T`.
4. The transform receives the latest `T`; the result must be a new immutable value.
5. `Serializer.writeTo` writes bytes to a scratch/temporary file.
6. Storage replaces the old file with the new file atomically, usually via rename semantics.
7. In-memory cached state updates and collectors of `data` receive the new value.
8. If parsing throws `CorruptionException`, the configured `CorruptionHandler` may replace data; other exceptions surface to collectors/callers.

### End-to-end walk: Room observable query

1. KSP generates DAO implementation code for `fun observeNotes(): Flow<List<NoteEntity>>`.
2. On collection, Room registers observed table IDs with `InvalidationTracker`.
3. Generated code schedules the SQL query on the query executor, binds parameters into `SupportSQLiteStatement`, runs SQLite, and maps a `Cursor` row-by-row.
4. A write transaction changes a table; Room-created SQLite triggers mark `room_table_modification_log`.
5. `InvalidationTracker` refreshes invalidated table IDs and tells active observers.
6. Room re-runs the full query and emits a new list, even if only one row changed.
7. UI-level `distinctUntilChanged`, narrower projections, and stable `DiffUtil`/Compose keys absorb over-emission.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Room DAO | [Data Access Object](../android-design-patterns/06-architectural-patterns.md) ✅ | DAO hides persistence mechanics while exposing domain-shaped operations. | Client = repository, DAO interface = boundary, generated `*_Impl` = concrete data access object, `RoomDatabase` owns/wires DAO instances. |
| Room entity mapping | [Data Mapper](../android-design-patterns/06-architectural-patterns.md) ✅ | Generated adapters move data between rows and objects without entities owning SQL behavior. | Mapper = generated insertion/query adapters, Data source = SQLite cursor/statement, Domain-ish object = `@Entity`. |
| Room `InvalidationTracker` | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | Observers subscribe to table invalidation, but notification is table-granular and trigger-backed, not object-property-level. | Subject = `InvalidationTracker`, Observers = Flow/LiveData query observers, Signal = invalidated table IDs, Wiring = `RoomDatabase` owns tracker. |
| DataStore `Serializer<T>` | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) ✅ | DataStore delegates byte encoding/decoding to a replaceable algorithm. | Context = `DataStore<T>`, Strategy = `Serializer<T>`, Concrete strategies = protobuf/kotlinx/custom serializers. |
| DataStore migrations | [Command](../android-design-patterns/05-behavioral-patterns.md#command) 🟡 | `DataMigration<T>` packages a migration action that DataStore invokes at controlled time. | Invoker = DataStore initialization, Command = `DataMigration`, Receiver = old storage/current data. |
| `SharedPreferences.Editor` | Builder-like command buffer 🟡 | It records mutations fluently, then applies/commits them as one memory change set; it is not a full GoF Builder because it mutates external storage. | Client = caller, Buffer = `EditorImpl`, Receiver = `SharedPreferencesImpl` map/file. |
| `FileProvider` | [Proxy](../android-design-patterns/04-structural-patterns.md#proxy) ✅ | It exposes controlled `content://` access to private files instead of direct file paths. | Proxy = `FileProvider`, Real subject = private `File`, Client = receiving app, Access control = URI grant. |
| Paging `RemoteMediator` | [Mediator](../android-design-patterns/05-behavioral-patterns.md#mediator) ✅ | It coordinates network, database, remote keys, and load types without UI knowing those collaborators. | Mediator = `RemoteMediator`, Colleagues = API, Room DAO, remote-key DAO, Pager. |
| Repository over Room/DataStore/cloud | [Repository](../android-design-patterns/06-architectural-patterns.md) ✅ | It presents domain operations and hides whether data comes from DB, DataStore, or network. | Client = ViewModel/use case, Repository = facade, Data sources = DAO/DataStore/API. |
| Firestore listeners | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) ✅ | Snapshot listeners receive changes until registration is removed. | Subject = Firestore query/document, Observer = listener callback, Subscription = `ListenerRegistration`. |
| WorkManager sync request | [Command](../android-design-patterns/05-behavioral-patterns.md#command) ✅ | A `WorkRequest` captures deferred work, constraints, input, and retry policy. | Command = `WorkRequest`, Receiver = `Worker`, Invoker = WorkManager scheduler, Queue = WorkManager DB. |

```mermaid
flowchart LR
    VM[ViewModel] --> Repo[Repository]
    Repo --> DAO[Room DAO]
    Repo --> Store[DataStore]
    Repo --> Api[Cloud API]
    DAO --> DB[(SQLite)]
    Store --> File[(Atomic file)]
    Worker[WorkManager Worker] --> Repo
    DB --> Tracker[InvalidationTracker]
    Tracker --> VM
```

---

## 🎤 Senior-level questions

| Question | Model answer |
|---|---|
| Why was DataStore designed around `Flow` and `updateData` instead of synchronous getters? | `SharedPreferences` made disk I/O look like a map read, which encouraged main-thread blocking and lifecycle `QueuedWork` ANRs. DataStore exposes `data: Flow<T>` so reads compose with lifecycle-aware collection and backpressure. `updateData` serializes read-modify-write transforms, preventing lost updates that multiple `Editor` instances could cause. The caveat is that DataStore is still a file store: large collections and partial queries belong in Room. |
| Diagnose: users report ANRs when leaving a screen that only writes a preference with `apply()`. What mechanism do you inspect? | Inspect ANR traces for `QueuedWork.waitToFinish` and `SharedPreferencesImpl`. `apply()` returns after updating memory, but the disk write is registered with `QueuedWork`; lifecycle transitions such as Activity pause or service stop can wait for pending work. If flash storage is slow or the XML file is large, the wait can block the main thread. Move to DataStore, shrink/migrate the file, and use StrictMode/Perfetto to verify. |
| Why does Room invalidate `Flow<List<T>>` at table granularity instead of row granularity? | Room uses SQLite triggers plus `room_table_modification_log` to track table modifications cheaply and portably. Tracking exact row predicates for arbitrary SQL would require query analysis and per-row dependency tracking that SQLite does not provide at Room's abstraction level. The trade-off is over-emission: any write to an observed table can re-run a query. Use narrower queries, projections, `distinctUntilChanged`, and efficient diffing. |
| Diagnose: a Room migration works on fresh installs but crashes for old users upgrading from version 4 to 9. What went wrong? | Fresh installs create the latest schema directly and do not exercise migrations. Old users run a chain of `Migration` and `@AutoMigration` steps from their installed version. Missing schema JSON, untested intermediate migrations, renamed columns without specs, or forgotten indices/FKs can fail only on upgrade. Use exported schemas committed to VCS and `MigrationTestHelper` for every shipped start version. |
| When would you choose SQLDelight over Room in 2026? | Choose SQLDelight when the team wants SQL-first `.sq` files as the source of truth, strong KMP sharing, and generated Kotlin APIs across platforms. Room is usually smoother for Android-first Jetpack apps because DAOs, invalidation, Paging, and Android Studio tooling are deeply integrated. Room 3 adds official KMP, but migration and ecosystem maturity may differ by project. The decision is organizational as much as technical. |
| Explain the difference between thread-safe, atomic, and durable using DataStore and SQLite. | Thread-safe means concurrent callers do not corrupt internal state; DataStore and Room are designed for safe concurrent access through their coordinators/executors. Atomic means observers see all-or-nothing updates, such as a SQLite transaction or DataStore file replacement. Durable means the committed data survives process/device failure after the relevant flush semantics. `SharedPreferences.apply()` gives immediate memory visibility but not immediate durable completion. |
| Diagnose: a `Flow<List<Message>>` from Room re-emits and recomposes a whole screen when one unrelated message changes. What do you change? | The cause is Room table-level invalidation, not row-level matching. First narrow the query to the exact conversation/projection needed and avoid `SELECT *`. Then add `distinctUntilChanged` on stable DTOs, use paging for large lists, and ensure UI diffing has stable keys. If the table mixes unrelated domains, consider schema separation or materialized views. |
| Why is `@Relation` not a free object graph loader? | Room implements relations by issuing generated follow-up queries to assemble parent/child objects. That is convenient but can become N+1 work for large graphs. `@Transaction` is required so parent and child reads see a consistent snapshot. For hot paths, explicit joins, DTO projections, or denormalized summaries are often better. |
| Diagnose: after device restore, encrypted preferences throw unrecoverable crypto exceptions. Why? | The ciphertext was backed up, but the Android Keystore key that wrapped the data key did not restore in the same usable form. Keystore keys are device/security-state bound, and lock-screen or hardware changes can invalidate them. Exclude such ciphertext from backup or make it server-recoverable. For token storage, design the re-auth path explicitly; see `23-authentication-and-identity.md`. |
| Why is Firestore denormalization often correct rather than a smell? | Firestore charges by reads and serves indexed document queries, not joins. A normalized SQL-like model can require many document reads per screen and many listeners. Duplicating thread summaries or counters can be cheaper and faster if Cloud Functions/rules keep them consistent. The caveat is write amplification and consistency complexity. |
| Diagnose: WorkManager sync duplicated a purchase submission after retry. What design property was missing? | The write was not idempotent. WorkManager correctly retries after process death or network failure, but the server must recognize duplicate attempts using an idempotency key or operation ID. Store the operation ID in the local outbox before the first attempt and include it in every retry. Without server support, retries of side-effecting operations are unsafe. |
| Why is `MANAGE_EXTERNAL_STORAGE` rarely correct? | Scoped storage is designed so apps access their own files freely and user-owned media/documents through `MediaStore` or SAF. `MANAGE_EXTERNAL_STORAGE` bypasses that model and is restricted by Play policy to core file-management/security use cases. Requesting it for convenience is a privacy and review risk. Most apps should use `RELATIVE_PATH`, document intents, or `FileProvider`. |

---

## ✅ Best practices checklist

- **Hard rule:** Use DataStore instead of `SharedPreferences` for new app-owned settings.
- **Hard rule:** Never call `SharedPreferences.commit()` or first-load large preference files on the main thread.
- **Hard rule:** Keep exactly one active DataStore instance per file per process.
- **Hard rule:** Do not mix single-process and multi-process DataStore for the same file.
- **Hard rule:** Export Room schemas with `room.schemaLocation` and commit them to VCS.
- **Hard rule:** Test Room migrations with `MigrationTestHelper` from every shipped schema version.
- **Hard rule:** Treat `fallbackToDestructiveMigration()` as data loss; use it only for disposable caches.
- **Hard rule:** Never ship `allowMainThreadQueries()` in production.
- **Hard rule:** Add indices for foreign-key child columns and hot `WHERE`/`ORDER BY` paths.
- **Hard rule:** Store large files on disk and keep only metadata/URIs in Room.
- **Hard rule:** Exclude non-recoverable encrypted blobs from Auto Backup or provide a recovery path; see `23-authentication-and-identity.md` for token-storage recovery rules.
- **Hard rule:** Use `FileProvider`/URI grants instead of sharing `file://` paths.
- **Hard rule:** Do not request `MANAGE_EXTERNAL_STORAGE` unless the app's Play-policy-approved core purpose requires it.
- **Judgement call:** Use Proto/typed DataStore when schema and type evolution matter more than ad-hoc flexibility.
- **Judgement call:** Use Paging 3 only for genuinely large or unbounded lists; load bounded lists directly.
- **Judgement call:** Use Room as the offline source of truth when UI must survive network loss.
- **Judgement call:** Denormalize Firestore data around read paths because reads cost money.
- **Judgement call:** Make sync conflict resolution a product decision, not a repository implementation detail.
- **Hard rule:** Surface sync status, last success time, pending outbox count, and last failure reason in debug/support tooling.
- **Hard rule:** Run StrictMode or Perfetto checks for storage paths that execute during startup, navigation, or lifecycle transitions.

**Next:** [12 · Networking, Serialization & Images →](12-networking-serialization-images.md)





