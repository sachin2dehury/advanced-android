# 11 · Data & Persistence

> An app's memory is borrowed. Whatever the user would miss has to be written somewhere else before the process ends, and written so that a crash halfway, a second screen saving at the same moment, or next year's version of the app cannot ruin it.

You need Kotlin classes and null safety ([01](01-kotlin-language-deep-dive.md)), `suspend` functions and `Flow` ([03](03-coroutines-and-flow.md)), what a ViewModel survives ([07](07-lifecycle-viewmodel-navigation.md)) and the idea of a repository ([09](09-architecture-and-modularization.md)). You do not need to know SQL.

1. **Start here:** [a note that disappears](#-beginner-mental-model--60-second-intuition), repaired step by step until it survives.
2. **The core:** [Choosing storage](#choosing-storage) · [DataStore](#datastore-) · [Room architecture](#room-architecture) · [Entities & relations](#entities--relations) · [DAO patterns](#dao-patterns) · [How a `Flow` learns of changes](#rooms-invalidationtracker) · [Room migrations](#room-migrations) · [Threading & performance](#room-threading--performance) · [Files & storage](#files--storage) · [Offline-first & sync](#offline-first--sync) · [Exercises](#exercises)
3. **When you need it:** [Paging 3](#paging-3) long lists · [Encrypted storage](#encrypted-storage-) secrets · [`SharedPreferences`](#sharedpreferences-) older apps · [Firestore](#firestore--cloud-data) a cloud database · [SQLDelight](#sqldelight) the alternative to Room

For looking things up later: [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do parts 1 and 2 and skip the sections marked 🏗️, except in *Offline-first & sync*, where that section is the lesson. Come back to the others when something surprises you.

**Versions, checked in December 2026:** Room 3.0.3 (`androidx.room3`, stable since July 2026) and Room 2.8.5 (`androidx.room`), which most existing apps still use; DataStore 1.3.0; Paging 3.5.3; WorkManager 2.12.0; SQLDelight 2.4.1. Code is written for Room 3, with the Room 2 form noted where it differs. Timings come from a Windows laptop with a fast SSD. A phone is slower, but the comparisons hold.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The bug: a note that disappears

Here is a tiny notes app. The ViewModel keeps the notes in a list:

```kotlin
class NotesViewModel : ViewModel() {
    private val _notes = MutableStateFlow(emptyList<String>())
    val notes: StateFlow<List<String>> = _notes

    fun add(text: String) { _notes.update { it + text } }
}
```

Add three notes and rotate the phone. They are still there, because a ViewModel survives rotation (chapter 07). Now press Home, run `adb shell am kill your.package.name`, and open the app again. The list is empty.

The notes lived in the memory of the app's process. Android stopped the process to get memory back, as it is allowed to do at any time, and everything in it went away. To survive that, the notes have to be on the phone's **flash storage**, the part that keeps its contents when the power is off. Putting data there is called **persistence**.

The rest of this lesson saves the notes in the simplest way that could work, and then repairs what goes wrong. Each repair is something Android already offers, and each one is a section of this chapter.

### Step 1: write it to a file

Every app gets a private folder. `context.filesDir` tells you where it is, usually `/data/user/0/your.package.name/files`. No permission is needed, other apps cannot look inside, and Android deletes the folder when the app is uninstalled.

```kotlin
class NoteFile(context: Context) {
    private val file = File(context.filesDir, "notes.txt")

    fun load(): List<String> = if (file.exists()) file.readLines() else emptyList()

    private fun save(notes: List<String>) = file.writeText(notes.joinToString("\n"))

    suspend fun add(note: String) = withContext(Dispatchers.IO) {
        val current = load()      // read everything
        save(current + note)      // write everything
    }
}
```

`withContext(Dispatchers.IO)` moves the work off the main thread. Reading memory takes nanoseconds; reading a file can take milliseconds, and much longer when the phone is busy, so it must not hold up a frame.

The ViewModel now loads when it is created and saves when the user does:

```kotlin
init { viewModelScope.launch { _notes.value = withContext(Dispatchers.IO) { noteFile.load() } } }

fun add(text: String) = viewModelScope.launch {
    noteFile.add(text)
    _notes.update { it + text }
}
```

(One line per note, so a note must not contain a line break. This format is only for the lesson.)

Add two notes, kill the app as before, and look at the file from your computer. (`run-as` lets you into the private folder of a debug build.)

```text
$ adb shell run-as your.package.name cat files/notes.txt
Buy milk
Call Asha
```

The notes survive. For one user doing one thing at a time, this works.

### Step 2: two saves at once

You type a note and tap Save. In the same instant, a second part of the app, perhaps a widget or a background import, saves one too. Each call to `add` reads the whole list and then writes the whole list:

| Time | Your screen | The import | File afterwards |
|---|---|---|---|
| 1 | reads `[]` | | empty |
| 2 | | reads `[]` | empty |
| 3 | writes `[Buy milk]` | | `Buy milk` |
| 4 | | writes `[Call Asha]` | `Call Asha` |

"Buy milk" was saved correctly and then overwritten by someone who had not seen it. There is no error message. This is a **lost update**, one kind of **race condition**: the result depends on who happens to be faster.

It also shows the cure. The mistake was that each side handed over a *finished list* based on an old reading. If each hands over a *change* ("add this note to whatever is there now"), and one owner applies the changes one after another, nothing can be lost.

### Step 3: the phone dies halfway

`writeText` first empties the file and then fills it. If the process is killed in between, the file is empty or cut off in the middle of a line. That is a **torn write**, and it destroyed the old notes as well as the new one.

The repair is an old trick. Write the new version to a *different* file, make sure it has really reached the flash, and then rename it over the old one. The file system does a rename as a single step: afterwards the name points either to the complete old file or to the complete new one. A change that either happens completely or not at all is called **atomic**.

"Really reached the flash" needs its own step. When you write, the operating system usually keeps the bytes in memory for a while and writes them out later. The call `fsync` ("synchronise this file") waits until the storage hardware has them. It is slow compared with everything around it, and you will meet it again below.

### Step 4: DataStore does both

You could write that code yourself. **DataStore** is the Jetpack library that already contains it: one owner per file, changes applied in order, temporary file, `fsync`, rename.

```kotlin
val Context.settings: DataStore<Preferences> by preferencesDataStore(name = "settings")
val NOTES = stringSetPreferencesKey("notes")

suspend fun addNote(context: Context, note: String) {
    context.settings.edit { current ->                       // current = what is stored now
        current[NOTES] = (current[NOTES] ?: emptySet()) + note
    }
}

fun notes(context: Context): Flow<Set<String>> =
    context.settings.data.map { it[NOTES] ?: emptySet() }    // emits again after every change
```

(A set has no order and holds each text only once. It is enough to show the idea; the real notes move to a better place in the next step.)

You pass `edit` a function that turns the current contents into the new ones. I tried a hundred coroutines doing this at once, and all hundred changes were there at the end. With "read, then write" in the style of step 2, two were enough to lose one.

DataStore has one limit that decides where you use it: the *whole* file is read into memory and written again for every change. That is fine for twenty settings. For 10,000 notes of 1 KB, correcting one letter rewrites 10 MB.

### Step 5: a file that can change in the middle

For the notes themselves you want a file in which one item can be found and changed without touching the rest. That is what a **database** is. Android includes one called **SQLite**. It is not a server; it is code inside your app that manages one file.

A database keeps **tables**. A table has named columns, and each item is a **row**. You give it instructions in a language called **SQL**:

```sql
CREATE TABLE notes (
    id         INTEGER PRIMARY KEY,     -- a number that identifies the row
    folder     TEXT    NOT NULL,        -- NOT NULL: this may not be missing
    title      TEXT    NOT NULL,
    updated_at INTEGER NOT NULL
);

INSERT INTO notes (folder, title, updated_at) VALUES
    ('Home', 'Buy milk', 100), ('Work', 'Plan Q1', 250), ('Home', 'Fix tap', 300);

UPDATE notes SET title = 'Buy oat milk' WHERE id = 1;

SELECT title FROM notes WHERE folder = 'Home' ORDER BY updated_at DESC;
-- Fix tap
-- Buy oat milk
```

Read the last one aloud: give me the titles, from the notes table, of the rows whose folder is Home, newest first. You say what you want and SQLite works out how to get it.

How does it avoid reading everything? The file is divided into **pages** of 4 KB. To change a row, SQLite rewrites the few pages involved. To *find* rows quickly, you can ask it to keep an **index**, a second, sorted list like the one at the back of a book:

```sql
CREATE INDEX notes_by_folder ON notes (folder, updated_at);
```

Without it, the query above looks at every row. With it, SQLite jumps to "Home" and reads only those entries, which are already in date order. The price is that every insert now has to update the index too.

Writing SQL into strings and turning rows into Kotlin objects by hand is tedious and easy to get wrong. **Room** is the Jetpack library that checks your SQL while the app is being built and writes the conversion code for you.

### Step 6: all or nothing, for several changes

Suppose the folders have a table of their own, `folders`, with a `name`. The user deletes the folder "Home". Two things must happen: its notes go, and the folder goes. If the app dies between the two, you have a folder without notes, or notes belonging to a folder that no longer exists.

A **transaction** groups several changes so that they become one atomic change:

```sql
BEGIN;
DELETE FROM notes   WHERE folder = 'Home';
DELETE FROM folders WHERE name   = 'Home';
COMMIT;                        -- from here on, both are true
```

How can a crash be undone when pages in the middle of the file have already changed? SQLite writes a second file beside the database, and there are two ways to use it.

* **Rollback journal**, the older way. Before changing a page, copy the *old* page to the side file. After a crash, copy the old pages back. While the changed pages are being put into the main file, nobody else can read it.
* **Write-ahead log (WAL)**, which Room uses on nearly all phones. Leave the main file alone and append the *new* pages to the side file, called `notes.db-wal`. Readers go on seeing the old version until the commit. From time to time the collected pages are copied into the main file, which is called a **checkpoint**.

I let one connection hold the file at that moment (`BEGIN EXCLUSIVE` for the journal, an open write transaction for WAL) and had a second one read:

| | What the reader got | What a second writer got |
|---|---|---|
| Rollback journal | `database is locked` | `database is locked` |
| WAL | the old contents, at once | `database is locked` |

So with WAL a list can scroll while a sync is writing. There is still only **one writer at a time**.

Transactions also decide how fast you can write, because every commit has to be made safe. Five thousand notes inserted through Room on my laptop took 945 ms one by one and 37 ms inside one transaction. Your phone will give other numbers; exercise 6 has you measure them.

### Step 7: next year's version

Version 1 of your app stored the folder as text in each note. Version 2 wants a separate `folders` table. When a user updates, the new code is installed and the *old file stays*. Your new code opens a database with yesterday's shape.

The shape, meaning the tables, columns and indexes, is called the **schema**. A **migration** is a piece of code that changes a file from schema 1 to schema 2 without losing what is in it. SQLite stores a version number in the file, so Room can tell that a migration is needed. If you did not write one, Room refuses to open the file and the app crashes:

```text
java.lang.IllegalStateException: A migration from 1 to 2 was required but not found.
```

New installations never see this, because they start with an empty file in the newest shape. That is why it is usually found by users and not by the developer.

### Step 8: the second copy

Finally the notes should also appear on the user's tablet, so there is a copy on a server. The user writes a note in a train tunnel. What should happen?

If the app waits for the server, it shows a spinner until the tunnel ends. The better order is: save the note in the local database at once and mark it `PENDING`; show it, because the screen reads the database; send it when there is a connection; mark it `SYNCED` when the server confirms.

That leaves three questions you will be able to answer by the end of the chapter:

* The server stored the note but its reply was lost, so the app sends it again. How does the server know it is the same note? (The phone gives it a unique id *before* the first attempt.)
* The user edits the note while the old text is being uploaded. What is marked as `SYNCED`?
* The same note was changed on the tablet. Whose text wins?

### The whole model

| You saw | Its name | Section |
|---|---|---|
| Where should this piece of data live? | choosing storage | [Choosing storage](#choosing-storage) |
| One owner, changes applied in order, atomic file | DataStore | [DataStore](#datastore-) |
| Tables, rows, SQL checked at build time | SQLite and Room | [Room architecture](#room-architecture), [Entities](#entities--relations), [DAOs](#dao-patterns) |
| Changing the shape without losing data | migration | [Room migrations](#room-migrations) |
| Many readers, one writer, one commit | WAL, transactions | [Threading & performance](#room-threading--performance) |
| Works in the tunnel | offline-first | [Offline-first & sync](#offline-first--sync) |

If you only want to know where to put something today:

| What you have | Use | Why not the others |
|---|---|---|
| A few settings, under about 50 keys | **DataStore** | The older `SharedPreferences` can freeze the main thread; a database is more than you need |
| Items you filter, sort, join or scroll through | **Room** (or **SQLDelight**) | DataStore rewrites everything on each change and has no indexes |
| Pictures, PDFs, models: anything around 1 MB or more | A **file** in `filesDir` or `cacheDir`, with its path in Room | Large values make a database slow, and Android's classic database reader cannot return a row over 2 MB |
| Photos, videos and exports that belong to the user | **`MediaStore`** or the **system file picker** | Your private folder is deleted when the app is uninstalled |

---

## Choosing storage

🟢 **Do this:** choose by data shape, ownership, and query pattern — not by what the last project used.

### 1 · In one line
Pick the smallest storage that gives you the safety, the searching and the lifetime this data needs. Everything beyond that is something you will have to migrate later.

### 2 · The problem it solves
An app that shows receipts has a theme setting, 40,000 receipts, a scanned photo for each of them, and an "export to PDF" button. Put all four in the same place and at least three of them go wrong:

* The theme is read while the app starts. Opening a database just for that delays the first screen.
* The receipts are searched by date and amount. In a single file, every new receipt would rewrite all 40,000.
* A photo of 3 MB stored *inside* the database does get written, and then the app crashes when it reads the row back, because the classic Android database reader passes results through a buffer of 2 MB (called a `CursorWindow`).
* The PDF belongs to the user. In your private folder it disappears with the app.

There is no single storage API because these needs really differ. Teams that skip the question tend to use `SharedPreferences` for everything small and Room for everything else. The first leads to slow starts and freezes, and the second to databases full of images.

### 3 · Example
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
    override suspend fun setTheme(theme: Theme) { store.updateData { it.copy(theme = theme) } }
}
```

The interface is not ceremony. When you find out next year that settings must sync between devices, only `DataStoreSettings` changes.

### 4 · Why it was designed this way
Four pressures force the split:

- **The process can end.** Whatever has not been written before the user leaves may be gone when they return.
- **The next frame is due.** You have 16.7 ms at 60 Hz and 8.3 ms at 120 Hz. Opening a database for the first time does not fit in that, so the API must be asynchronous or the work must be done elsewhere.
- **Someone owns the data.** Android gives each app its own Linux user id, so your private files are closed to other apps. That area of files and permissions is called the app's **sandbox**. The user's photos and documents are not yours. You reach them through a system component that checks permission, and they stay when your app goes.
- **Cloud databases send a bill.** Some charge for each document read. That changes how you arrange the data more than any Android API does.

### 5 · 🏗️ How it works internally
Five questions decide most cases. Answer them in order.

| Question | If yes | If no |
|---|---|---|
| Must the user or another app see these bytes? | `MediaStore`, the system file picker, or `FileProvider` | your private storage |
| Do you need *some* of the items, by condition, order or text search? | Room | a file or DataStore |
| Is there more data than you want to rewrite on each change? | Room, or separate files | DataStore |
| Must several changes succeed or fail together? | a Room transaction, or one DataStore object | anything will do |
| May it be lost, because you can get it again? | `cacheDir` | `filesDir` or a database, and decide about backup |

The table compares every option in this chapter. Come back to it when you have read the sections; the terms in the last columns are explained there.

| Storage | Best for | Practical size | How it handles two users at once | Encryption | Search |
|---|---|---|---|---|---|
| `SharedPreferences` 🔵 | Old settings you inherited | KB | in one process only | none built in | by key |
| Preferences DataStore 🟢 | A few settings | KB to a few hundred KB | one writer, changes in order | `datastore-tink` | by key |
| Typed DataStore 🟢 | A settings *object* that will grow new fields | the same | the same | `datastore-tink` | the whole object |
| Room / SQLite 🟢 | The app's own data | MB to GB | one writer, many readers | SQLCipher | SQL, indexes, full text, paging |
| `filesDir` | Exports, models, images you own | any | your job | Tink | by file name |
| `cacheDir` | Anything you can fetch again | any | your job | rarely worth it | by file name |
| `MediaStore` | The user's photos, video, audio, downloads | MB to GB | the system's job | by the system | by column |
| System file picker (SAF) | Documents the user chose | any | the provider's job | the provider's job | none |
| Cloud (Firestore and others) | Several devices or users | any | on the server | in transit, plus access rules | the provider's own |

Avoid each of them outside its row: DataStore for long lists, Room for large images or a single switch, private files when you need to search, `cacheDir` for anything irreplaceable, the cloud when you have no plan for being offline or for the cost.

### 6 · ⚠️ Caveats & gotchas
- **Storing file bytes in SQLite is the most common sizing mistake.** Keep the bytes in a file and put the path, size and a checksum in the row. A column of raw bytes is called a **BLOB**. Small ones, such as a thumbnail of a few KB, are fine.
- **`cacheDir` is not "slower `filesDir`".** The platform deletes it under storage pressure, with no notification and no ordering guarantee relative to your reads.
- **Private is not the same as encrypted by you.** On a **rooted** phone (one where the owner has gained administrator rights), in a backup, or in a debug build, someone can read your files. Decide who you are protecting against before you add encryption ([Encrypted storage](#encrypted-storage-)).
- **"It's just one boolean" is how `SharedPreferences` files reach 300 KB.** The unit of work is the whole file, not the key.
- **Every store you add is a migration surface.** Two stores means two schema histories, two corruption paths, and two backup decisions.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The newest API replaces the older ones." | DataStore replaced `SharedPreferences`. Nothing replaced Room, `MediaStore`, or files — they answer different questions. |
| "Room is the safe default, it scales down fine." | Opening a Room database means opening the file, setting up the write-ahead log and checking that the schema matches. For three switches that is only start-up cost. |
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
- `StrictMode.ThreadPolicy.Builder().detectDiskReads().detectDiskWrites().penaltyDeath()` in debug builds turns every accidental main-thread store access into a crash you see at once, instead of an "app not responding" (ANR) report from a user.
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

## DataStore 🟢

🟢 **Do this:** the default for your app's own settings, and for any small object that does not need searching.

### 1 · In one line
DataStore keeps one small value in one file, lets you watch it as a `Flow`, and applies changes one after another so that none is lost.

### 2 · The problem it solves
A settings screen has a "mute this conversation" switch. A notification has a Mute button that does the same. The user mutes one conversation in the app at the moment a second one is muted from the notification. With "read the set, add an id, write the set", one of the two can vanish, as in step 2 of the opening.

DataStore was written to replace `SharedPreferences`, the settings API that Android has had from the start. You will meet the old one in every older app, and its problems explain DataStore's design:

| With `SharedPreferences` | With DataStore |
|---|---|
| The first read waits for the file, on whatever thread you are on | `data` is a `Flow`; reading suspends and does not block |
| A write started with `apply()` can hold up the main thread when the user leaves the screen | Writing happens in a coroutine, and nothing waits for it on the main thread |
| Two editors that read first and write later lose updates | `updateData` applies changes in order |
| A damaged file gives an empty map or a wrong-type crash | You get a `CorruptionException` and choose what happens |
| Moving to a new format is up to you | `DataMigration` runs before the first read |
| Several processes: claimed, but broken | One process by default; a separate implementation for several |

There are two flavours. **Preferences DataStore** stores separate keys, as in step 4. **Typed DataStore** stores one object of your own class, and you supply a small **serializer** that turns the object into bytes and back. Use the typed one when the settings belong together or will grow.

### 3 · Example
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
    // coerceInputValues does the same for an enum value it does not know: the property
    // gets its default. Without it, one new theme would count as damage and reset ALL settings.
    private val json = Json {
        ignoreUnknownKeys = true
        coerceInputValues = true
        encodeDefaults = true
    }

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
    // Copy the old switch once, then remove it from the old file.
    produceMigrations = { ctx ->
        listOf(
            // Name the keys. By default ALL keys in the old file are removed afterwards.
            SharedPreferencesMigration(ctx, "legacy_prefs", keysToMigrate = setOf("dark")) { old, current ->
                if (old.getBoolean("dark", false)) current.copy(theme = Theme.Dark) else current
            },
        )
    },
)

class SettingsRepository(private val store: DataStore<UserSettings>) {
    // ❌ store.data alone crashes the collector on an IOException.
    // ✅ catch IOException (recoverable read failure) but let programming
    //    errors through, so they are not silently swallowed.
    val settings: Flow<UserSettings> = store.data
        .catch { e -> if (e is IOException) emit(UserSettings()) else throw e }
        .distinctUntilChanged()

    // updateData is the transaction. Read-modify-write inside the lambda is safe;
    // reading store.data.first() and then calling updateData is NOT — that is a
    // lost-update race with any concurrent writer.
    suspend fun mute(threadId: String) {
        store.updateData { it.copy(mutedThreadIds = it.mutedThreadIds + threadId) }
    }
}
```

After `mute("t42")` on a fresh install, the file `files/datastore/user_settings.json` contains:

```json
{"theme":"System","dailyDigestHourUtc":null,"mutedThreadIds":["t42"]}
```

`@Serializable` and `Json` come from the kotlinx.serialization library, which chapter 12 teaches. All you need here is that one line turns the object into this text and another turns it back.

If the file is cut off, for example to `{"theme":"Da`, `readFrom` throws, the handler writes a new file with the default settings, and everything goes on. Without a handler the damaged file stays. `CorruptionException` is a kind of `IOException`, so the `catch` above would show defaults, but every later read fails again and nothing can be saved until the user clears the app's data.

The `catch` has a limit too: it emits the defaults and then the flow *ends*, so that screen no longer sees changes. If a read can fail for a passing reason, put `retry(2) { it is IOException && it !is CorruptionException }` before it.

### 4 · Why it was designed this way
The central decision is **one writer, one file, one immutable value**. It explains both the strengths and the limits.

- One writer makes "read, change, write" safe without locks in your code.
- One *whole* value means there is no such thing as changing a part. That is why DataStore cannot be a database.
- One writer per file also means two DataStore objects for the same file can never be right, so DataStore throws an exception instead of letting them race.
- An **immutable** value, one that is never changed after it is created, lets DataStore hand the same object to many readers and compare old with new to see whether anything has to be written.

### 5 · 🏗️ How it works internally
**The queue.** Every update goes into one queue, and a single coroutine works through it. A component that owns some state and handles messages one at a time is called an **actor**; in the source it is `SimpleActor`. `data` is backed by an in-memory state that starts as `UnInitialized` and becomes `Data(value, hashCode, version)` after the first read, or `ReadException` if that failed. A new collector gets the current value first and then later ones; if it is slow it may skip some in between, but it always reaches the newest. Read errors are thrown into the collector, which is why the example uses `catch`.

**A write**, `updateData { old -> new }`, goes like this:

1. Wait for your turn in the queue. This is what makes it a transaction.
2. If the file has not been read yet, read it with `Serializer.readFrom`.
3. Run your function on the latest value.
4. If the result equals the old value (`==`), stop. Nothing is written.
5. Otherwise write to a scratch file beside the real one, `fsync` it (`fd.sync()` in the source), and rename it over the real one.
6. Publish the new value to everyone collecting `data`.

**One instance per file.** DataStore keeps a list of the files that are open in this process. A second instance fails on its first read or write:

```text
java.lang.IllegalStateException: There are multiple DataStores active for the same file: …
```

The delegates `by preferencesDataStore(...)` and `by dataStore(...)` at the top level of a file prevent this. They create the store once and return the same one afterwards.

**The two flavours compared.**

| | Preferences DataStore | Typed DataStore |
|---|---|---|
| Value | `Preferences`, a map with typed keys | your own immutable class |
| Stored as | a protobuf format defined by the library | whatever your `Serializer` writes, for example JSON or protobuf |
| Keys | `booleanPreferencesKey("x")`, `stringSetPreferencesKey("y")` and so on | the properties of the class |
| What the compiler checks | each key by itself; two modules can still disagree about `"x"` | the whole object |
| A field added later | you handle the missing key at each read | the default value in the class |
| Default | given at each read | `Serializer.defaultValue`, in one place |

(**Protobuf** is a compact binary format with numbered fields. Chapter 12 [explains it](12-networking-serialization-images.md#binary-formats-protobuf-grpc-cbor-flatbuffers).)

**Migrations.** A `DataMigration<T>` has three functions: `shouldMigrate(currentData)`, `migrate(currentData)` and `cleanUp()`. They run before the first value is emitted, so nobody ever sees the old state. `SharedPreferencesMigration` is a ready-made one. It reads the old XML file, hands you the values, and removes the migrated keys afterwards; when none are left it deletes the file.

**Damaged files.** If your `readFrom` throws `CorruptionException`, the store calls the handler you configured. `ReplaceFileCorruptionHandler { … }` writes a replacement and goes on. Any *other* exception goes to the caller, so your serializer has to translate its parsing errors into `CorruptionException`.

**Several processes.** `MultiProcessDataStoreFactory.create(...)` uses file locks and a shared version counter so that writers in different processes take turns. Never open the same file with both kinds.

**Newer additions.** Since 1.2 a store can live in device-protected storage, which is readable before the first unlock after a restart (`deviceProtectedDataStore()`). Version 1.3 (October 2026) added `DataStore.Builder`, which Google now recommends over `DataStoreFactory`, and encryption in `datastore-tink`.

### 6 · ⚠️ Caveats & gotchas
- **A second instance for the same file throws.** This bites hardest with a DI graph that provides `DataStore` unscoped, and in instrumented tests that construct a store per test method against the same filename. Scope it as a singleton; give each test a unique file.
- **`data` is a cold `Flow` that can throw.** An `IOException` from the underlying read is delivered to the collector. Without `catch`, a transient read failure crashes the collecting scope.
- **The whole value is rewritten on every update.** A `Set<String>` of 50,000 IDs means serialising 50,000 IDs to mute one thread. That is the boundary where you move to Room.
- **Keep the function you pass to `updateData` short.** While it runs, every other update waits, so no network calls or database reads in it. Calling `updateData` on the same store from inside it throws `IllegalStateException` (early versions simply hung).
- **An older build keeps the file readable but not complete.** `ignoreUnknownKeys` skips the fields it does not know, and its next `updateData` writes the file without them. Keep anything you cannot lose on a rollback in Room or on the server.
- **Flush what you write.** In versions before 1.4, still in alpha as of December 2026, a serializer that wraps the stream in a buffered writer and does not call `flush()` can leave a file with missing bytes after a sudden power loss. The serializer above writes a byte array directly, so it is not affected.
- **The class must really be immutable.** If it holds a `MutableList` and you change that list, the old value changes too. DataStore then compares it with itself, finds no difference, and writes nothing.
- **`runBlocking { store.data.first() }` is a legacy bridge, not a read API.** It reintroduces exactly the main-thread block DataStore was built to remove.
- **Nothing is encrypted unless you ask for it.** See [Encrypted storage](#encrypted-storage-).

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
| Migrating off `SharedPreferences` → `SharedPreferencesMigration` | Secrets → encrypt them first, see [Encrypted storage](#encrypted-storage-) |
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

🟢 **Canonical:** the usual way to keep structured data on the phone.

### 1 · In one line
Room lets you write SQL in Kotlin, checks it while the app is being built, and generates the code that runs it and turns rows into objects.

### 2 · The problem it solves
This is how the notes screen reads its data with Android's built-in classes alone:

```kotlin
val cursor = db.rawQuery("SELECT * FROM notes WHERE folder = ?", arrayOf("Home"))
while (cursor.moveToNext()) {
    val title = cursor.getString(cursor.getColumnIndex("titel"))   // a typo
}
```

A `Cursor` is a pointer that moves through the result row by row. The typo compiles. When a user opens the screen, `getColumnIndex` returns -1 and `getString(-1)` crashes. The same class of mistake hides in the SQL text, in the hand-written upgrade code, and in the plumbing that has to tell the screen that something changed. All four are mistakes a compiler could have seen.

With Room you declare three things:

* an **entity**: a class that describes a table,
* a **DAO** (data access object): an interface with one function per query,
* a **database** class that lists both.

```kotlin
@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val folder: String,
    val title: String,
)

@Dao
interface NotesDao {
    @Query("SELECT * FROM notes WHERE folder = :folder")
    fun inFolder(folder: String): Flow<List<NoteEntity>>

    @Insert suspend fun insert(note: NoteEntity)
}

@Database(entities = [NoteEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() { abstract fun notes(): NotesDao }
```

Write `titel` in that query and the *build* fails with a "no such column" error. You never write the class behind `NotesDao`; Room generates it.

### 3 · Example
The build file, for an Android-only module. The versions are those of December 2026:

```kotlin
plugins {
    id("com.google.devtools.ksp")
    id("androidx.room3")
}
room3 { schemaDirectory("$projectDir/schemas") }    // commit this folder, see Migrations

dependencies {
    implementation("androidx.room3:room3-runtime:3.0.3")
    ksp("androidx.room3:room3-compiler:3.0.3")
    implementation("androidx.sqlite:sqlite-bundled:2.7.1")
}
```

Now the app's real tables. A note belongs to a folder, and a list shows only part of each note. (The two entity classes are in the [next section](#entities--relations).)

```kotlin
data class NoteSummary(val id: Long, val title: String, val updatedAt: Long)

@Dao
interface NotesDao {
    // A Flow: runs now, and again whenever the notes table changes.
    // "AS updatedAt" gives the column the name of the property it should fill.
    @Query("""
        SELECT id, title, updated_at AS updatedAt FROM notes
        WHERE folder_id = :folderId ORDER BY updated_at DESC
    """)
    fun observeSummaries(folderId: Long): Flow<List<NoteSummary>>

    // suspend: runs once and returns.
    @Query("SELECT COUNT(*) FROM notes WHERE folder_id = :folderId")
    suspend fun countIn(folderId: Long): Int
}

@Database(entities = [NoteEntity::class, FolderEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun notes(): NotesDao
}

fun buildDatabase(context: Context): AppDatabase =
    Room.databaseBuilder<AppDatabase>(context, "notes.db")
        .setDriver(BundledSQLiteDriver())
        .build()                    // later: .addMigrations(…), see Room migrations
```

Create the database **once** and share it, for example as a singleton in your dependency injection (chapter 10). Building it does not open the file. That happens at the first query, which is also when migrations run.

On Room 2.x the same code uses `androidx.room`, needs no driver, and accepts `fun countIn(…): Int` without `suspend`. That version runs on whatever thread calls it, and throws if that is the main thread.

### 4 · Why it was designed this way
Room is defined by three things it refuses to do.

- **It does not hide the SQL.** Tools called **ORMs** (object-relational mappers) invent the queries for you. On a phone, a missing index can turn a 3 ms query into a 300 ms one, and you can only repair a query that you can see.
- **It does not use reflection for your data.** Reflection means examining classes while the app runs. It is slow at start-up, and it breaks when R8, the release build's optimiser, renames things. Room writes ordinary Kotlin during the build, which you can read and step through.
- **It does not load things behind your back.** In some ORMs, reading a property silently runs another query. In a list of 100 items that becomes 101 queries, known as the **N+1 problem**. In Room every query is one you can point to. `@Relation` ([Entities & relations](#entities--relations)) adds queries of its own, but you ask for it and can see them.

### 5 · 🏗️ How it works internally
**During the build.** Room is a processor for **KSP** (Kotlin Symbol Processing), a tool that lets libraries read your code and write more of it while compiling. For each `@Query` it parses the SQL, looks up the tables and columns in your entities, and checks that the result fits the return type. A wrong column is an error. A selected column that no property uses is a warning. Then it writes `NotesDao_Impl` and `AppDatabase_Impl`, and a JSON file describing the schema.

**When the database is opened.** Room has calculated a fingerprint of your schema, the **identity hash**, and compares it with the one stored in the file, in a table called `room_master_table`. If the version numbers differ it looks for a migration. If the version is the same and the fingerprint is not, you changed an entity and forgot to raise the version, and Room says so: *"Room cannot verify the data integrity. Looks like you've changed schema but forgot to update the version number."*

**Two generations exist, and you will meet both.**

| | Room 2.x (2.8.5) | Room 3.x (3.0.3, first stable July 2026) |
|---|---|---|
| Package and artifact | `androidx.room` | `androidx.room3` |
| Where it runs | Android first; other platforms since 2.7 | Android, iOS, desktop, web |
| How it talks to SQLite | `SupportSQLite`, a wrapper over Android's `SQLiteDatabase` and `Cursor`; drivers optional since 2.7 | only through a **`SQLiteDriver`** |
| DAO functions | may block the calling thread | `suspend`, or return a `Flow` or similar |
| Code generation | KSP or the older KAPT, Kotlin or Java | KSP only, Kotlin only |
| Transactions | `withTransaction { }` | `withWriteTransaction { }`, `withReadTransaction { }` |
| `Migration.migrate` | gets a `SupportSQLiteDatabase` | `suspend`, gets an `SQLiteConnection` |
| Type converters | `@TypeConverter` | `@ColumnTypeConverter` |
| `PagingSource` from a DAO | built in with `room-paging` | needs `@DaoReturnTypeConverters(PagingSourceDaoReturnTypeConverter::class)` |

Because the names are different, both can be in one app. That matters: WorkManager uses Room 2.x internally.

A **driver** is the piece that actually runs SQL. `BundledSQLiteDriver` brings its own recent SQLite, the same on every phone, and adds native code to your app. `AndroidSQLiteDriver` uses the SQLite that came with the phone, whose version depends on the Android release.

This is the shape of the 2.x runtime, for reading stack traces:

```text
RoomDatabase
  └── SupportSQLiteOpenHelper  →  android.database.sqlite.SQLiteDatabase
NotesDao_Impl
  ├── EntityInsertionAdapter<T>      puts the properties into an INSERT
  ├── EntityDeletionOrUpdateAdapter<T>
  ├── SharedSQLiteStatement          a compiled statement, kept for reuse
  └── @Query functions               run the SQL, read a Cursor
```

In 3.x (and in 2.x with a driver) the generated code prepares an `SQLiteStatement`, fills in values with `bindText` and `bindLong`, moves through the result with `step()`, and reads with `getText(i)`. With the bundled driver there is no `Cursor`, and so no 2 MB limit per row.

**Kotlin Multiplatform** projects need one more declaration, because iOS and the web cannot look a class up by name: `@ConstructedBy(AppDatabaseConstructor::class)` on the database, and an `expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase>`, whose other half Room generates. In an Android-only module leave both out. `expect` does not even compile there.

### 6 · ⚠️ Caveats & gotchas
- **A crash about the schema is not a damaged file.** The data is intact; your code and the file disagree about the shape. The option `fallbackToDestructiveMigration()` makes the crash go away by deleting the user's data.
- **Room 2 → Room 3 is a breaking migration, not a version bump.** New group, new package, no KAPT, no blocking DAOs, no `SupportSQLite`. Budget it as a project, and consider migrating to the `SQLiteDriver` APIs on Room 2.7+/2.8 *first*, which is what Google recommends.
- **Do not mix the packages.** With WorkManager in the app, both `androidx.room` and `androidx.room3` are offered by auto-import. An entity annotated from one and used in a database from the other produces confusing build errors.
- **`@Database(version = N)` and the exported schema must move together.** Bumping the version without exporting the schema removes your ability to test the migration later.
- **The bundled driver adds native code to your APK.** That is the price of deterministic SQLite behaviour across OS versions; measure it against your size budget.
- **Room verifies SQL against your entities, not against the device's SQLite.** A function only present in newer SQLite compiles fine and fails at runtime on older devices — unless you use `BundledSQLiteDriver`.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Room is an ORM, so I don't need SQL." | Room deliberately does the opposite of hiding SQL. Query plans and indices decide your p95, and Room hands you both. |
| "Room uses reflection at runtime." | It generates code at build time. That is why it is R8-friendly and debuggable. |
| "Room 3 is just Room 2 with a version bump." | Different Maven group, different package, KSP-only, coroutine-only DAOs, and a completely different SQLite backend. |
| "`SupportSQLite` is the Android SQLite API." | It was Room's own layer over the framework's `SQLiteDatabase`, so that another engine such as SQLCipher could be plugged in. In Room 3 the `SQLiteDriver` does that job; `room3-sqlite-wrapper` helps old code across. |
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
- **Database Inspector** (App Inspection in Android Studio) shows a live database and runs SQL on it. It works only with Android's own SQLite, on API 26 and later. With `BundledSQLiteDriver` it sees nothing. Then either use `AndroidSQLiteDriver` in debug builds, or close the app, copy the file with `adb`, and open it in any SQLite tool.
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

## Entities & relations

### 1 · In one line
Annotations on ordinary Kotlin classes describe your tables, their indexes and the links between them, and Room creates the tables from that.

### 2 · The problem it solves
Notes belong to folders. If each note stores the folder's *name*, renaming "Work" means changing 300 notes, and a typing error creates a second folder. So the folder gets a table of its own, and each note stores the folder's id:

| folders | | | notes | | |
|---|---|---|---|---|---|
| **id** | **name** | | **id** | **folder_id** | **title** |
| 1 | Home | | 1 | 1 | Buy milk |
| 2 | Work | | 2 | 2 | Plan Q1 |
| | | | 3 | 1 | Fix tap |

`folder_id` is a **foreign key**: a column whose value must be the id of a row in another table. The folder is the *parent* and its notes are the *children*. A query that puts the two together again is a **join**:

```sql
SELECT n.title, f.name FROM notes n JOIN folders f ON f.id = n.folder_id;
-- Buy milk | Home
-- Plan Q1  | Work
-- Fix tap  | Home
```

By hand, the `CREATE TABLE` text, the column names in queries, the upgrade code and the Kotlin classes are four descriptions of the same thing, and they drift apart. In Room the Kotlin class is the only one.

### 3 · Example
```kotlin
@Entity(tableName = "folders")
data class FolderEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val name: String,
)

@Entity(
    tableName = "notes",
    foreignKeys = [ForeignKey(
        entity = FolderEntity::class,
        parentColumns = ["id"],
        childColumns = ["folder_id"],
        onDelete = ForeignKey.CASCADE,
    )],
    // Finds a folder's notes, newest first. It also covers the foreign key, because
    // folder_id is its first column. ❌ With no index on folder_id you get only a
    // WARNING, and then every folder delete reads the whole notes table.
    indices = [Index(value = ["folder_id", "updated_at"])],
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
    // Room 3 names. In Room 2.x: parentColumn = "id", entityColumn = "folder_id".
    @Relation(parentColumns = ["id"], entityColumns = ["folder_id"])
    val notes: List<NoteEntity>,
)

@Dao
interface FolderDao {
    // ❌ BROKEN: @Relation without @Transaction. Room runs the parent query and
    //    the child query separately; a concurrent write between them yields a
    //    folder paired with notes that never coexisted. Room emits a warning
    //    here — it is telling you about a real consistency bug.
    @Query("SELECT * FROM folders")
    suspend fun brokenFoldersWithNotes(): List<FolderWithNotes>

    // ✅ FIXED: one snapshot for both queries.
    @Transaction
    @Query("SELECT * FROM folders")
    suspend fun foldersWithNotes(): List<FolderWithNotes>

    // ✅ If the screen only shows "Work (12)", let the database count.
    //    LEFT JOIN keeps folders without notes; GROUP BY makes one row per folder.
    @Query("""
        SELECT f.id AS folderId, f.name AS folderName, COUNT(n.id) AS noteCount
        FROM folders f LEFT JOIN notes n ON n.folder_id = f.id
        GROUP BY f.id ORDER BY f.name
    """)
    fun observeFolderCounts(): Flow<List<FolderCount>>
}

data class FolderCount(val folderId: Long, val folderName: String, val noteCount: Int)

// ❌ A converter that does real work runs once for every row you read.
class SlowConverters {
    @ColumnTypeConverter fun fromTags(json: String): List<String> = Json.decodeFromString(json)
    @ColumnTypeConverter fun toTags(tags: List<String>): String = Json.encodeToString(tags)
}
// ✅ If you need to filter on tags, they are not a converted column —
//    they are a `note_tags` table with an index.
```

### 4 · Why it was designed this way
Room does not load related objects when you touch a property ([Room architecture](#room-architecture)). Then how do you get a folder *with* its notes? You declare it with `@Relation`, and Room runs one extra query for the children immediately, where you can see it.

Two queries raise a new question: what if someone writes between them? You would get a folder from before the change with notes from after it, a combination that never existed. `@Transaction` makes both read the same version of the database, and that is why Room warns when it is missing.

### 5 · 🏗️ How it works internally
| Annotation | SQLite artifact / generated code | Crucial runtime detail |
|---|---|---|
| **`@Entity`** | `CREATE TABLE` DDL + row↔object mappers | `Int`/`Long`/`Boolean` → `INTEGER`, `Float`/`Double` → `REAL`, `String` → `TEXT`, `ByteArray` → `BLOB`. Kotlin nullability maps directly to `NOT NULL`. |
| **`@PrimaryKey(autoGenerate = true)`** | `INTEGER PRIMARY KEY AUTOINCREMENT` | Every SQLite table has a hidden row number, `rowid`, and an `INTEGER PRIMARY KEY` is another name for it. `AUTOINCREMENT` adds one guarantee, that the id of a deleted row is never used again, and costs an extra write per insert. |
| **`@ForeignKey`** | `FOREIGN KEY … ON DELETE CASCADE` | SQLite refuses a note whose folder does not exist. `CASCADE` means that deleting a folder deletes its notes. **SQLite does not index the child column for you**, so without your index, deleting one folder reads the whole notes table. Room warns; treat the warning as an error. |
| **`@Embedded`** | the nested object's properties become columns of the same table | No second table and no join. `prefix` avoids clashes between column names. |

**`@Relation`** is the interesting one. For the folder example below, Room generates a function that:
1. runs the parent query,
2. collects the distinct parent keys into an in-memory map,
3. issues **one** child query with `WHERE folder_id IN (?, ?, …)`,
4. groups the children back onto their parents.

So 20 folders with their notes cost **two** queries, not 21. SQLite limits how many `?` values one statement may have, 999 in older versions, so Room asks for at most 999 parents at a time: 5,000 folders cost 1 + 6 queries. If the child class itself contains a `@Relation`, that adds another round.

The remaining annotations, for when you need them:

- **`@Junction`** is for many-to-many links, such as notes and tags. A third table holds the pairs (`note_id`, `tag_id`), and you name it here.
- **A type converter** is a pair of functions for a type SQLite does not know, for example `Instant` to `Long`. The annotation is `@TypeConverter` in Room 2 and `@ColumnTypeConverter` in Room 3. It runs for every row read, so a converter that parses JSON or decrypts makes long lists slow.
- **`@DatabaseView`** gives a `SELECT` a name, so that other queries can use it like a table. You cannot write to it, and because it belongs to the schema, changing it needs a migration.
- **Full-text search** uses a special table that indexes *words*. `@Fts4` exists since Room 2.1 and `@Fts5` since Room 3.0. With `contentEntity` the search table does not store the text a second time, and Room creates **triggers**, small rules inside the database that run on each insert, update or delete, to keep it up to date.

```kotlin
@Fts4(contentEntity = NoteEntity::class)
@Entity(tableName = "notes_fts")
data class NoteFts(val title: String, val body: String)

// In the DAO. "milk*" also finds "milkshake".
@Query("""
    SELECT notes.id, notes.title, notes.updated_at AS updatedAt FROM notes
    JOIN notes_fts ON notes.id = notes_fts.rowid
    WHERE notes_fts MATCH :query
""")
suspend fun search(query: String): List<NoteSummary>
```

`MATCH` has a small language of its own, so text typed by the user cannot go in as it is. A single `"` ends in `malformed MATCH expression`, and a word like `OR` or a `-` is taken as an operator. Remove the quotes and make the whole input one phrase. (This form is for FTS4. In FTS5 the star stands after the closing quote.)

```kotlin
fun ftsPhrase(input: String) = "\"" + input.replace("\"", " ").trim() + "*\""     // milk-sh  →  "milk-sh*"
```

### 6 · ⚠️ Caveats & gotchas
- **`@Relation` without `@Transaction` is a correctness bug, not a style issue.** Room warns; the warning means "these two queries can see two different databases".
- **Foreign keys without a child index turn cascading deletes into table scans.** This is the most common Room performance bug that never shows up in a single-row benchmark.
- **Generated ids are local.** Two phones that are offline both create note number 57. For data that syncs, either use a random id (a **UUID**) made on the phone as the primary key, or keep the server's id in a separate `remote_id` column that is null until the row has synced.
- **Converters are on the read hot path.** JSON, `Instant` parsing, and especially decryption in a `@TypeConverter` multiply by row count.
- **Nested `@Relation`s compound.** Parent → child → grandchild is three fetch phases plus two grouping passes, all in memory, all before your first row is delivered.
- **`@DatabaseView` is schema.** Changing its SQL changes the schema hash and needs a migration like any table.
- **External-content FTS tables drift.** If rows are written by a path that bypasses the generated sync triggers (a migration, a raw query), search silently returns stale results.
- **`@Embedded` with two fields of the same type needs a `prefix`,** or Room fails at compile time with a column-name collision — which is the good outcome; the bad one is two different `@Embedded` classes that happen to share names across versions.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`@Relation` is always N+1." | It is two queries, plus one for every further 999 parents, plus another round for each nested relation. |
| "`@ForeignKey` creates an index." | It creates a constraint. SQLite indexes the *parent* key (it must be unique) and nothing on the child side. |
| "`autoGenerate` is required for a primary key." | Only if you want SQLite to allocate the value. A natural key (a server UUID) as `@PrimaryKey val id: String` is often the better model for synced data. |
| "`@Embedded` creates a join." | It creates columns. There is no second table. |
| "A `@TypeConverter` is free." | It is a function call per row per column, inside the read loop. |
| "FTS gives fuzzy search." | It finds words, word beginnings and phrases, not misspellings. FTS5's trigram tokenizer (`TOKENIZER_TRIGRAM` in Room 3) finds parts of words; tolerance for typing errors needs a different design. |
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
| A list showing aggregates (counts, latest timestamp) | one `@Query` with `JOIN`/`GROUP BY` into a small result class | `@Relation` then counting in memory |
| A value object reused across entities | `@Embedded` | a separate table with a 1:1 join |
| Attributes you need to *filter or sort* by | a real column, or a child table with an index | a `@TypeConverter`-serialised list |
| Text search over a large corpus | `@Fts4`/`@Fts5` | `LIKE '%term%'`, which cannot use an index |
| Identity of a synced record | a natural/server key, or a local rowid **plus** an indexed `remote_id` | `autoGenerate` alone |

### 10 · 🔍 How to observe it
- Set the KSP option `allWarningsAsErrors` to `true`, so that the missing-index and missing-`@Transaction` warnings cannot be ignored.
- Read the generated `__fetchRelationship…` function to see how many child queries a `@Relation` produces.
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
In a DAO, the *return type* you write decides whether a query runs once, keeps watching, or loads page by page.

### 2 · The problem it solves
Your list of messages does not refresh when a new one arrives. Leaving the screen and coming back shows it. The query is right; the function is

```kotlin
@Query("SELECT * FROM messages WHERE chat_id = :chatId")
suspend fun messages(chatId: Long): List<MessageEntity>
```

`suspend` means "run once and give me the answer". The screen asked once. Change it to `fun messages(chatId: Long): Flow<List<MessageEntity>>` and Room runs the query again each time the table changes.

The other everyday bugs are about *writing*: an "insert or replace" that deletes attachments, and an update that puts back an old value. The example shows the wrong and the right version of each.

### 3 · Example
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

    // ✅ Unbounded list: loaded page by page. In Room 3 the DAO also needs
    //    @DaoReturnTypeConverters(PagingSourceDaoReturnTypeConverter::class).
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

    // ✅ @Upsert changes the row in place: no delete, so no cascade.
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
    //    Delete only what the server says is gone. "Delete all, insert all" would take
    //    the attachments with it, and any message that has not been sent yet.
    @Transaction
    suspend fun applyChanges(changed: List<MessageEntity>, deletedIds: List<Long>) {
        upsertAll(changed)
        deletedIds.chunked(900).forEach { deleteByIds(it) }
    }

    @Query("DELETE FROM messages WHERE id IN (:ids)")
    suspend fun deleteByIds(ids: List<Long>)
}

// ---------- dynamic filtering, done safely ----------
@Dao
interface MessageSearchDao {
    // observedEntities tells the Flow which tables to watch. Room 3 refuses to
    // compile without it. Name the wrong tables and the list never refreshes.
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
The `REPLACE` bug is easy to miss, so I ran it: a note with one attachment, saved again through `@Upsert`, still had one attachment. Saved through `@Insert(onConflict = REPLACE)`, it had none.

`RoomRawQuery` exists since Room 2.7. Older code uses `SimpleSQLiteQuery`.

### 4 · Why it was designed this way
When Room generates code, all it can see is the function's signature, so it puts the decision there. From `Flow<T>` it knows that it must watch the tables, and from a plain `Int` without `suspend` it knows, in Room 3, that it must refuse.

`@RawQuery` is awkward on purpose. It runs SQL you put together while the app is running, which Room cannot check, so you must build a query object and take responsibility.

### 5 · 🏗️ How it works internally
| Annotation | Generated shape | The detail that matters |
|---|---|---|
| `@Insert` | an `INSERT` | `onConflict` says what happens if the key exists: fail (the default), ignore, or replace. **`REPLACE` deletes the old row and inserts a new one**, so `ON DELETE CASCADE` deletes its children too. |
| `@Update` | `UPDATE … WHERE id = ?` | Writes **all** columns. An object you read a while ago puts its old values back. |
| `@Delete` | `DELETE … WHERE id = ?` | Can return the number of deleted rows. |
| `@Upsert` | insert, or update if the key exists | The row is changed in place, so its children stay. Up to Room 3.0 it tries the insert and, on a conflict, updates. Room 3.1 (release candidate, December 2026) uses SQLite's own `ON CONFLICT DO UPDATE` where available. |
| `@Query` | the checked statement and the mapping code | `:name` is replaced safely by the parameter. `IN (:list)` becomes one `?` per item and is **not** split up for you. |
| `@Transaction` | begin and commit around the function | Needed for `@Relation` and for functions with several statements. |
| `@RawQuery` | runs a query object | Not checked. For a `Flow` you must name the tables in `observedEntities`. |
| Returning `Map<A, List<B>>` | one join | Room groups the rows in memory. `@MapColumn` names the column to use as the key. |
| Returning `PagingSource<Int, T>` | a query with `LIMIT` and `OFFSET` | See [Paging 3](#paging-3). |

**Return-type semantics.**

| Return type | Threading | Invalidation | Use for |
|---|---|---|---|
| `suspend fun … : T` | on Room's own threads; the caller suspends | none | one-shot reads and all writes |
| `fun … : Flow<T>` | on Room's own threads, while someone collects | runs again when a table changes | screen state |
| `fun … : PagingSource<Int, T>` | Paging drives it | invalidates the current generation | unbounded lists |
| `fun … : T` (blocking) | **caller's thread** | none | 🔴 rejected in Room 3; in 2.x it throws unless `allowMainThreadQueries()` |

**Queries that depend on the user's choices.** For a screen with filters and sorting you have two options. Usually the best is one checked `@Query` for each combination, since there are only a handful. Otherwise build a `RoomRawQuery` with `?` placeholders and bind the values.

Never paste user input into the SQL text. If the search box contains `' OR 1=1 --`, then `"… WHERE title = '$input'"` becomes a query that returns every row. That is **SQL injection**. A bound value is always treated as text and never as SQL.

### 6 · ⚠️ Caveats & gotchas
- **`OnConflictStrategy.REPLACE` deletes the row.** Its children go with it, and if the primary key is not an `INTEGER`, the hidden `rowid` changes too, which breaks full-text tables that point to it. Use `@Upsert`.
- **`@Upsert` looks at the primary key only.** Suppose `remote_id` has a unique index, and the server sends a row under a *new* primary key whose `remote_id` is already in the table. The insert fails, the update finds no row with that primary key, and up to Room 3.0 nothing is written and nothing is reported. Room 3.1 throws an `SQLiteException` instead (on SQLite 3.24 and newer). Look up the local id by `remote_id` first, or make the synced id the primary key.
- **`@Update` writes the whole row.** With a background sync running, "read the row, change it, `@Update`" is the lost update from step 2 again. Write `UPDATE … SET read = 1` for the field you mean.
- **`@RawQuery` cannot check `observedEntities` against your SQL.** If the query also reads a table you did not list, changes to that table go unnoticed. `@RawQuery` is for reading only; for dynamic writes use `useWriterConnection { }`.
- **`IN (:list)` has a maximum length.** SQLite before 3.32 (Android 11 and older, unless you use the bundled driver) allows 999 values and newer versions 32,766. One more and the query fails with `too many SQL variables`. Split long lists with `chunked(900)` inside a transaction.
- **A `suspend` DAO function does not create a transaction.** Two `suspend` calls in a row are two transactions and two invalidations.
- **For a transaction across several DAOs**, use `withWriteTransaction { }` on the database (`withTransaction { }` in Room 2.x) in your repository.
- **Select only the columns you need.** Reading whole rows and dropping most of them in Kotlin has already paid for reading them. Choosing columns in SQL is called a **projection**.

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
- In Room 2.x, `RoomDatabase.Builder.setQueryCallback(callback, executor)` logs every statement with its values. It is very useful in debug builds.

### 11 · 📚 References
- Accessing data with Room DAOs: <https://developer.android.com/training/data-storage/room/accessing-data>
- Async queries and return types: <https://developer.android.com/training/data-storage/room/async-queries>
- `@Upsert`: <https://developer.android.com/reference/androidx/room/Upsert> · `@RawQuery`: <https://developer.android.com/reference/androidx/room/RawQuery> · `@MapColumn`: <https://developer.android.com/reference/androidx/room/MapColumn>
- `RoomDatabase.Builder` (query callback, executors): <https://developer.android.com/reference/kotlin/androidx/room3/RoomDatabase.Builder>
- SQLite `UPSERT`: <https://www.sqlite.org/lang_upsert.html>

---

## Room's `InvalidationTracker`

This section answers one question: how does a `Flow` from Room know that something changed, and why does it sometimes emit when nothing you can see did?

### 1 · In one line
Room puts small rules into SQLite that note *which table* was written to, and then runs every watched query on that table again.

### 2 · The problem it solves
The "Work" screen watches the notes in folder 1. A background sync adds notes to folder 2. I counted what the `Flow` for folder 1 emitted:

| What happened | Emissions so far | After `distinctUntilChanged()` |
|---|---|---|
| Started collecting, then one note added to folder 1 | 2 | 2 |
| Five separate inserts into folder 2 | 7 | 2 |
| 500 notes added to folder 1 in one transaction | 8 | 3 |

Five changes to *another* folder woke this screen five times, each time with an identical list. Five hundred changes in one transaction woke it once. Both facts follow from how Room finds out about changes.

SQLite has no "tell me when this query's answer changes" feature. Without help, an app has to ask again and again, or remember to notify the screen after every write.

### 3 · Example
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
    fun observeSummaries(folderId: Long): Flow<List<NoteSummary>>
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
    // No flowOn(Dispatchers.IO) needed: Room already runs the query on its own threads.
}

// ✅ FIX 4 — batch. Inside one transaction the trigger dirties the row once and
// the tracker refreshes once, so 500 inserts produce ONE emission, not 500.
suspend fun importNotes(db: AppDatabase, notes: List<NoteEntity>) {
    db.withWriteTransaction { db.notes().insertAll(notes) }   // withTransaction in Room 2.x
}
```

### 4 · Why it was designed this way
The signal has to come from inside SQLite, because only SQLite sees every write on the connection. The tool it offers is the **trigger**: a rule of the form "after an insert into this table, also do that".

A trigger knows its table. It cannot cheaply know whether the changed row would appear in your particular `SELECT`, with its conditions and joins. So Room settles for "something in `notes` changed" and reports too much rather than too little. An unnecessary signal costs one query. A missing one would leave wrong data on the screen, in a way nobody could reproduce. Marking a result as out of date is called **invalidation**.

### 5 · 🏗️ How it works internally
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

These names come from the Room 3 source. They are internal, so do not build on them, but you will recognise them in logs.

#### Step-by-Step Dry Run: `InvalidationTracker` Shadow Table & `Flow` Re-Emission

`notes` has `table_id = 0`. Screen A collects `observeSummaries(folderId = 3)`. A sync inserts a note into folder 99.

| Step | What runs | `invalidated` for `notes` | What screen A has |
|---|---|---|---|
| 1. Screen A starts collecting | Room creates the triggers and runs the `SELECT` for the first time | 0 | `[Note 1, Note 2]` |
| 2. The sync inserts | `INSERT INTO notes …`; in the same transaction the trigger sets the flag | 0 → 1 | unchanged |
| 3. The transaction commits | Room schedules a check | 1 | unchanged |
| 4. The check | reads the tables with `invalidated = 1`, sets them back to 0, and wakes everyone watching `notes` | 1 → 0 | unchanged |
| 5. Screen A's query runs again | the same `SELECT … WHERE folder_id = 3`; Room knows the table, not the folder | 0 | `[Note 1, Note 2]` once more |
| 6. `distinctUntilChanged()` | compares the two lists with `equals` | 0 | nothing is emitted, nothing recomposes |

If step 2 had inserted 500 notes in one transaction, the flag would have been set by the first and left alone by the other 499. That is why the third row of the table above shows a single emission.

**Consequences that follow directly from the mechanism:**
- **Watching makes writes only slightly dearer.** Each changed row runs a trigger that updates one small row, and does nothing if the flag is already set.
- **Granularity is the table.** `UPDATE notes SET read = 1 WHERE id = 9` invalidates the `notes` table, so a `Flow` selecting only folder 3's notes re-runs and re-emits an identical list.
- **Triggers exist only while observed.** An unobserved table carries zero write overhead.
- **Multi-process needs help.** Triggers write to a `TEMP` table, which is per-connection. `RoomDatabase.Builder.enableMultiInstanceInvalidation()` starts a `MultiInstanceInvalidationService` that relays invalidations between processes over Binder; without it, process B never learns that process A wrote.
- **The tracking table is temporary.** It belongs to the connection and is not in your schema. `Builder.setInMemoryTrackingMode(false)` keeps it in the database file instead, which is rarely needed.

### 6 · ⚠️ Caveats & gotchas
- **`SELECT *` plus `distinctUntilChanged()` is a trap when any column maps to a `ByteArray`.** Kotlin `data class` equality uses `Array.equals`, which is referential, so every re-query produces a "different" value and the dedupe never fires.
- **Only writes through this Room database are noticed.** SQL run through `useWriterConnection` counts. Another process, or a second connection you opened yourself on the same file, does not.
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
| "Two `RoomDatabase` instances in one process share invalidation." | They do not, unless multi-instance invalidation is enabled. Make the database a singleton. |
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
- With Android's own SQLite driver, the Database Inspector's live updates show which queries run again when you write to an unrelated row.
- To watch the raw signal without a query: `db.invalidationTracker.createFlow("notes")` emits the names of changed tables. (Room 2.x also has `addObserver`; Room 3 removed it.)

### 11 · 📚 References
- Room async queries (`Flow`, `LiveData`, coroutines): <https://developer.android.com/training/data-storage/room/async-queries>
- Room release notes (invalidation and multi-instance changes): <https://developer.android.com/jetpack/androidx/releases/room>
- `InvalidationTracker` source lives in `androidx.room3` / `androidx.room` in the AndroidX repository (`room3/room3-runtime/src/commonMain/kotlin/androidx/room3/InvalidationTracker.kt`) — read it rather than trusting any blog, including this one.
- SQLite `CREATE TRIGGER`: <https://www.sqlite.org/lang_createtrigger.html>

---

## Room migrations

🔴 **The part of this chapter where mistakes cost the most.** A bad migration deletes the user's data, or crashes the app at every start.

### 1 · In one line
When your tables change shape, a migration changes the files already on users' phones, step by step, without losing what is in them.

### 2 · The problem it solves
Version 1 of the notes app stored each folder's name inside the note. Version 2 gives folders their own table. You change the entities, uninstall the app from your phone, install the new build, and it works.

Your users do not uninstall. They update, and the new code opens the old file:

| In the file (version 1) | Your code expects (version 2) |
|---|---|
| `notes(id, title, body, folder_name)` | `notes(id, folder_id, title, body)` |
| | `folders(id, name)` |

Room compares version numbers, finds no instructions for getting from 1 to 2, and stops with an `IllegalStateException`. The app crashes at each start, and the only thing the user can do is clear its data, which deletes the notes.

The older `SQLiteOpenHelper` had one function for this, `onUpgrade(db, old, new)`, and no way to test it, because nobody had a version 1 database any more. Room adds what was missing: a **record of each version's schema**, saved as a JSON file during the build, and a **test helper** that can create a database from that record.

### 3 · Example
This is a smaller notes app, so that the SQL stays readable. It goes from version 1 to 2 (folders get their own table) and then to 3 (`body` is renamed to `content`). I ran the migrations with Room 3.0.3 on a desktop JVM; the output is below.

```kotlin
// The entities as they are in version 3. In version 2, `content` was still called `body`;
// in version 1 there was one table, notes(id, title, body, folder_name).
@Entity(tableName = "folders")
data class FolderEntity(@PrimaryKey(autoGenerate = true) val id: Long = 0, val name: String)

@Entity(
    tableName = "notes",
    foreignKeys = [ForeignKey(
        entity = FolderEntity::class,
        parentColumns = ["id"], childColumns = ["folder_id"], onDelete = ForeignKey.CASCADE,
    )],
    indices = [Index("folder_id")],
)
data class NoteEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    @ColumnInfo(name = "folder_id") val folderId: Long,
    val title: String,
    val content: String,
)
// ---------- 1 → 2: Room cannot work this out, so write it ----------
val MIGRATION_1_2 = object : Migration(1, 2) {
    override suspend fun migrate(connection: SQLiteConnection) {
        // The new parent table, filled with the names that are in use.
        connection.execSQL("""
            CREATE TABLE IF NOT EXISTS `folders` (
                `id` INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
                `name` TEXT NOT NULL)
        """)
        connection.execSQL("INSERT INTO folders (name) SELECT DISTINCT folder_name FROM notes")

        // notes needs a foreign key, which ALTER TABLE cannot add: build a new table.
        connection.execSQL("""
            CREATE TABLE IF NOT EXISTS `notes_new` (
                `id` INTEGER PRIMARY KEY AUTOINCREMENT NOT NULL,
                `folder_id` INTEGER NOT NULL,
                `title` TEXT NOT NULL,
                `body` TEXT NOT NULL,
                FOREIGN KEY(`folder_id`) REFERENCES `folders`(`id`)
                    ON UPDATE NO ACTION ON DELETE CASCADE)
        """)
        connection.execSQL("""
            INSERT INTO notes_new (id, folder_id, title, body)
            SELECT n.id, f.id, n.title, n.body
            FROM notes n JOIN folders f ON f.name = n.folder_name
        """)
        connection.execSQL("DROP TABLE notes")
        connection.execSQL("ALTER TABLE notes_new RENAME TO notes")
        // Indexes belong to the schema too. Forget this line and Room refuses the result.
        connection.execSQL("CREATE INDEX IF NOT EXISTS `index_notes_folder_id` ON `notes` (`folder_id`)")
    }
}

// ---------- 2 → 3: a rename; Room writes the SQL, you state the intention ----------
@Database(
    entities = [NoteEntity::class, FolderEntity::class],
    version = 3,
    autoMigrations = [AutoMigration(from = 2, to = 3, spec = Migration2To3::class)],
)
abstract class NotesDatabase : RoomDatabase()

@RenameColumn(tableName = "notes", fromColumnName = "body", toColumnName = "content")
class Migration2To3 : AutoMigrationSpec
```

You do not have to invent the `CREATE` statements. Copy them from `schemas/…/2.json`, where Room has written exactly what it expects.

Now the test. It runs on a phone or emulator, and the `schemas` folder must be among the test's assets, which the Room Gradle plugin arranges:

```kotlin
private val instrumentation = InstrumentationRegistry.getInstrumentation()

@get:Rule
val helper = MigrationTestHelper(
    instrumentation = instrumentation,
    file = instrumentation.targetContext.getDatabasePath("migration-test.db"),
    driver = BundledSQLiteDriver(),
    databaseClass = NotesDatabase::class,
)

@Test
fun notesKeepTheirFolders() = runTest {
    helper.createDatabase(1).let { db ->               // a real version 1 file
        db.execSQL("""
            INSERT INTO notes (id, title, body, folder_name) VALUES
                (1, 'Buy milk', '2 litres', 'Home'),
                (2, 'Plan', 'Q1', 'Work'),
                (3, 'Bread', '', 'Home')
        """)
        db.close()
    }

    val db = helper.runMigrationsAndValidate(2, listOf(MIGRATION_1_2))   // migrates AND checks
    db.prepare("""
        SELECT n.title, f.name FROM notes n JOIN folders f ON f.id = n.folder_id ORDER BY n.id
    """).use { row ->
        while (row.step()) println("${row.getText(0)} -> ${row.getText(1)}")   // assert in real code
    }
    db.close()
}
```

```text
Buy milk -> Home
Plan -> Work
Bread -> Home
```

A tempting shortcut is `ALTER TABLE notes ADD COLUMN folder_id INTEGER NOT NULL DEFAULT 0` and nothing else. The helper rejects it with `Migration didn't properly handle: notes`, because the old column is still there and the foreign key and index are missing. It would also have put every note into folder 0, which does not exist.

If you leave out the spec for 2 → 3, the *build* stops:

```text
AutoMigration Failure: Please declare an interface extending 'AutoMigrationSpec',
and annotate with the @RenameColumn or @DeleteColumn annotation to specify the change
```

In Room 2.x a `Migration` overrides `migrate(db: SupportSQLiteDatabase)` without `suspend`, and the test helper works with file names and `SupportSQLiteDatabase`.

### 4 · Why it was designed this way
Room could open the old file and hope. A query for `folder_id` would then fail somewhere later, or worse, code would write half-correct rows. Stopping at once is rude but safe, and you will see it on your own phone as long as you update instead of reinstalling.

**Automatic migrations** came later, because most changes can be worked out from the two JSON files: a new table, a new column, a new index. What they cannot tell is what you *meant*. If `body` is gone and `content` has appeared, did you rename the column, or delete one and add another? The first keeps the text and the second loses it. Room does not guess. The build fails until you say which it is, in a small class called an `AutoMigrationSpec`.

### 5 · 🏗️ How it works internally
**Finding the way.** The file contains a version number (`PRAGMA user_version`). Room looks for steps from there to the version in your code. With 1→2, 2→3 and 3→4 it runs all three for someone who skipped updates. If you also register a direct `Migration(1, 4)`, it takes the longest jump it can. After the last step Room compares the actual tables with what it expects, and rolls everything back with an exception if they differ. All steps run inside a transaction, so a crash halfway leaves the old version.

**Automatic migration.** `AutoMigration(from = 2, to = 3)` needs the JSON files of both versions. For renamed or deleted tables and columns you add a spec with `@RenameColumn`, `@DeleteColumn`, `@RenameTable` or `@DeleteTable`. Its `onPostMigrate` function can repair data afterwards.

**Manual migration.** You write the SQL. SQLite's `ALTER TABLE` can add a column, rename a table and, in newer versions, rename or drop a column (3.25 and 3.35; Android 11 has 3.28). It cannot change a column's type or add a foreign key. For those there is a standard recipe, used in the example below: create a new table, copy the rows, drop the old table, rename the new one.

**The JSON files.** With the Room Gradle plugin you set `schemaDirectory(...)`. Without it you pass the processor option `room.schemaLocation`, and you must also tell Gradle through a `CommandLineArgumentProvider` that the folder is an input and output of the task, or cached builds will skip writing it. **Commit these files.** They are the only record of what version 1 looked like.

**Testing.** `MigrationTestHelper` creates a database at an old version from the JSON file. You insert some rows with SQL, run the migration, and it checks that the resulting tables match the next JSON file exactly. Then you check your rows.

**Starting again from nothing.** These builder options delete data instead of migrating it:

| Option | When it deletes | Use it for |
|---|---|---|
| `fallbackToDestructiveMigration(dropAllTables = true)` | whenever a step is missing, and also on a downgrade | 🔺 a database that is only a cache |
| `fallbackToDestructiveMigrationFrom(true, 1, 2)` | only when coming from the listed versions | 🟠 abandoning an early test version |
| `fallbackToDestructiveMigrationOnDowngrade(true)` | when an older app opens a newer file | 🟠 caches; it is still a loss |

`dropAllTables = true` also removes tables that Room did not create.

**Starting with data.** If the app ships with contents, such as a list of cities, put a finished database file in the assets and call `createFromAsset("cities.db")`. It is copied the first time the database is opened, and it must have exactly the schema Room expects.

### 6 · ⚠️ Caveats & gotchas
- **New installations never run migrations.** They create the newest schema directly, so reinstalling on your own phone tests nothing.
- **`fallbackToDestructiveMigration()` added "to fix a crash"** works for testers and deletes the data of real users.
- **Not committing the schema JSON is unrecoverable.** Once version 4 has shipped and its JSON is gone, you cannot construct a v4 database to test against; you can only guess.
- **The right shape can hold the wrong data.** `runMigrationsAndValidate` checks tables and columns. Whether each note is in its own folder is for your test to check.
- **Foreign keys are not enforced during a migration.** Room switches them on after the last step. A wrong copy can therefore leave notes that point to a folder that does not exist, and the check of tables and columns still passes. In the test, run `PRAGMA foreign_key_check`: every row it returns is an orphan.
- **Check that every row arrived.** The `JOIN` in the copy step silently drops a note without a matching folder. Compare `COUNT(*)` before and after.
- **Migrations run at the first query after the update.** Copying 200,000 rows takes seconds, and everything that needs the database waits. Show something on the screen meanwhile.
- **Read the spec in code review.** A renamed column, and a deleted one with a new one beside it, look the same in the JSON difference. Only the spec shows which was meant.
- **Downgrades happen** — staged rollouts get halted, users sideload older builds. Decide `fallbackToDestructiveMigrationOnDowngrade` deliberately rather than discovering it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Auto-migrations remove the need for tests." | They remove the need to write DDL. Whether the generated DDL preserves the data you care about is still a question only a test answers. |
| "The schema crash means the database is corrupt." | The shape does not match and there is no way across. The data is intact, so do not delete it. |
| "I only need a migration from the previous version." | Users skip versions. Someone on v3 installs today's v9 and runs 3→4→…→9 in one launch. |
| "Room will pick 4→5→6 automatically, so 4→6 is redundant." | Room will use a direct `Migration(4, 6)` if you register one, and a single well-tested jump is often cheaper and safer than a long chain. |
| "Schema JSON is a build artifact; `.gitignore` it." | It is source. It is the only historical record of shipped schemas. |
| "A migration is DDL." | The DDL is the easy half. Backfilling, de-duplicating, and re-linking rows is the half that loses data. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Identity-hash check | Catches every mismatch before any query runs | The crash is user-visible if it escapes QA |
| Auto-migrations | No hand-written `CREATE` and `ALTER` statements (**DDL**, data definition language) for the common cases | Ambiguous changes fail the *build*, which is good but blocks you until you write a spec |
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
Room is as fast as SQLite, and two habits matter most: put related writes into one transaction, and check that your queries use an index.

### 2 · The problem it solves
A sync downloads 5,000 notes and saves them one after another. It takes ages and the list flickers the whole time. Then a user with 50,000 notes reports that opening a folder takes a second. Both are common, and both have a cause you can see.

*The slow import.* Each single insert is its own transaction. SQLite has to make each one safe and Room has to notify the screen, 5,000 times.

*The slow folder.* Without a suitable index, SQLite looks at all 50,000 rows. You can ask it for its plan by putting `EXPLAIN QUERY PLAN` before a query:

```text
EXPLAIN QUERY PLAN SELECT id FROM notes WHERE title = 'x'
  SCAN notes                                     ← reads every row

EXPLAIN QUERY PLAN SELECT id, title FROM notes WHERE folder_id = 1 ORDER BY updated_at DESC
  SEARCH notes USING INDEX index_notes_folder_id_updated_at (folder_id=?)      ← jumps to them
```

### 3 · Example
```kotlin
// ❌ SLOW: 5,000 transactions, and up to 5,000 times "notes changed".
suspend fun importSlow(dao: NotesDao, notes: List<NoteEntity>) {
    notes.forEach { dao.upsert(it) }
}

// ✅ FAST: a list function is one transaction, and the screen is told once.
suspend fun importFast(dao: NotesDao, notes: List<NoteEntity>) = dao.upsertAll(notes)

// ✅ Several calls that belong together: make the transaction yourself.
// Only for a table that is a mere copy of the server's: this also deletes unsent rows.
suspend fun replaceEverything(db: AppDatabase, notes: List<NoteEntity>) {
    db.withWriteTransaction {          // Room 2.x: withTransaction
        db.notes().deleteAll()
        db.notes().upsertAll(notes)    // an exception here also undoes the delete
    }
}

// ❌ Every other writer in the app waits for the server.
suspend fun bad(db: AppDatabase, api: NotesApi) = db.withWriteTransaction {
    db.notes().upsertAll(api.download())
}

// ✅ Download first, then open the transaction.
suspend fun good(db: AppDatabase, api: NotesApi) {
    val notes = api.download()
    db.withWriteTransaction { db.notes().upsertAll(notes) }
}

fun buildDatabase(context: Context): AppDatabase =
    Room.databaseBuilder<AppDatabase>(context, "notes.db")
        .setDriver(BundledSQLiteDriver())
        .setQueryCoroutineContext(Dispatchers.IO)
        // 🔴 Never ship .allowMainThreadQueries(). In Room 2.x it turns a crash you would
        // fix today into a frozen screen on a user's slow phone.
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
    @Query("DELETE FROM notes") suspend fun deleteAll()
}
```

With Room 3.0.3 on my laptop, 5,000 notes took 945 ms one by one, 37 ms one by one inside a transaction, and 14 ms with a list function.

### 4 · Why it was designed this way
Room could hide SQLite's rules behind a lock and call itself thread-safe. It shows them to you instead, because they decide how long your users wait: **one writer at a time, many readers, and with WAL neither side waits for the other.** So Room gives you suspending functions that never run on the main thread, a transaction function, and no pretence that two writes can happen at once.

### 5 · 🏗️ How it works internally
**Threads.** `suspend` and `Flow` functions run on threads that belong to Room, so you do not need `withContext(Dispatchers.IO)` around them. In Room 3 you can choose the threads with `setQueryCoroutineContext(...)`; in 2.x with `setQueryExecutor` and `setTransactionExecutor`. If you give 2.x your own transaction executor, use it for nothing else: a transaction keeps a thread until it ends, and an unrelated slow task in the same pool holds up every write.

**A transaction and its coroutine.** `withWriteTransaction { … }` reserves the single write connection and remembers in the coroutine's context that this block owns it. DAO calls inside find it there, even after a `withContext`. What you must not do inside is wait for something slow. A network call within the block keeps every other writer waiting until the reply arrives.

**How a commit is made safe.** The setting is called `synchronous`. With `FULL`, each commit waits for `fsync`. With `NORMAL` in WAL mode, which Room uses, a commit is appended to the log and `fsync` happens at the checkpoint. If your *app* crashes, nothing committed is lost in either mode. If the *phone* loses power, `NORMAL` may lose the last few commits, though the database stays intact. A thousand single inserts on my laptop:

| Mode | 1,000 single commits | 1,000 rows in one transaction |
|---|---|---|
| rollback journal, `FULL` | 7,528 ms | 7 ms |
| WAL, `FULL` | 2,037 ms | 3 ms |
| WAL, `NORMAL` | 47 ms | 1 ms |

This was SQLite called from Python on one laptop, measured once, so take the size of the gaps and not the numbers. Exercise 6 has you repeat it on a phone.

**The WAL file.** New pages collect in `notes.db-wal` until a checkpoint copies them into `notes.db`. This happens by itself after a number of pages (1,000 in standard SQLite, 100 in Android's built-in one) and when the database is closed. After writing 15,000 small notes, my folder held a `notes.db` of 0.35 MB and a `notes.db-wal` of 4.1 MB; after closing there was one file of 1 MB. Two consequences:

- Copying only `notes.db` as a "backup" can miss most of the data. Close the database first, or run `PRAGMA wal_checkpoint(TRUNCATE)`.
- A reader that never finishes stops the log from being reset, so it keeps growing. That is the usual reason for a database that is 40 MB on disk with 3 MB of data.

**Indexes and the plan.** SQLite normally uses one index per table in a query. What the plan lines mean:

| Line | Meaning |
|---|---|
| `SCAN notes` | Reads the whole table. In a query that runs often, this is almost always the problem |
| `SEARCH notes USING INDEX …` | Uses the index, then looks up each row |
| `USE TEMP B-TREE FOR ORDER BY` | Found the rows but has to sort them. Add the sort column to the index |
| `SEARCH … USING COVERING INDEX …` | Everything needed is in the index itself. The best case |

An index on several columns works from the left, like a phone book sorted by surname and then first name. `(folder_id, updated_at)` serves "folder 1, newest first" and "folder 1", but not "everything changed today". Put the columns compared with `=` first and the one you sort by last.

**Prepared statements.** SQLite translates each SQL text into a small program before running it. Room keeps the translated form and only fills in new values. SQL that you put together differently each time has to be translated each time.

**`CursorWindow`.** With Android's own SQLite classes, results travel through a 2 MB buffer. One row larger than that throws an exception. The bundled driver does not use the buffer.

### 6 · ⚠️ Caveats & gotchas
- **`allowMainThreadQueries()` 🔴 disables the one guardrail that catches this class of bug at development time.** There is no legitimate production use.
- **A long read transaction prevents WAL checkpointing.** The `-wal` file grows; disk usage balloons; and the fix is to shorten the read, not to disable WAL.
- **Keep transactions short.** No network calls, no waiting for the user, no heavy calculation inside.

- **Indices are not free.** Each one is written on every insert/update of the indexed columns and adds file size. Add them from measured query plans, not speculatively.
- **Deleting rows does not shrink the file.** SQLite keeps the empty pages and reuses them. The command `VACUUM` writes a new, compact file. It takes time and needs about as much free space as the database, so run it rarely and never on the main thread.
- **`SELECT *` with a `ByteArray` column pulls every byte** into the result even when nothing reads it.
- **Cancelling a coroutine may not stop the query.** With a driver, which includes all of Room 3, a statement that is running finishes first. Room 2.x without a driver passes the cancellation on to SQLite for `suspend` queries. In neither case count on a cancelled *write* not having happened.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "WAL means multiple writers." | WAL means readers do not block a writer. There is still exactly **one** writer. |
| "Room queries run on a background thread automatically." | `suspend` and `Flow` DAO functions do. A blocking DAO function runs on the caller's thread — 2.x throws on the main thread; 3.x rejects blocking DAOs at compile time. |
| "Adding indices makes the database faster." | It makes matching *reads* faster and every *write* slower. It is a trade you should measure. |
| "A transaction is for correctness only." | It is also the single biggest throughput lever, because it amortises `fsync`. |
| "The database file shrinks when I delete rows." | SQLite marks pages free and reuses them. The file shrinks only on `VACUUM` (or with `auto_vacuum` configured up front). |
| "`withContext` inside a transaction leaves the transaction." | DAO calls inside still use the transaction's connection, because it travels in the coroutine context. In Room 2.x, *blocking* DAO calls on another thread do not, and can wait for ever. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Threading model | Main-thread access is rejected by default | Custom executors in 2.x are easy to misconfigure |
| WAL | Readers never block on a writer; big latency win on read-heavy UIs | `-wal` growth needs checkpointing; extra files to manage and back up |
| Transactions | Atomicity plus a large throughput win | Hold one too long and you serialise every writer behind it |
| Indices | Turn scans into searches; covering indices avoid table lookups | Write amplification and file growth |
| Statement caching | Repeated DAO calls re-bind instead of re-compile | Dynamic SQL defeats it entirely |
| Observability | `EXPLAIN QUERY PLAN`, Database Inspector, the query callback in 2.x | None of it is on by default |

### 9 · 🎯 When to use / avoid
| Situation | Do | Don't |
|---|---|---|
| Writing more than ~10 rows | one list function or one transaction | loop over single writes |
| A query in a `LazyColumn`'s scroll path | check `EXPLAIN QUERY PLAN`, add a composite index | assume the planner will figure it out |
| A column over ~100 KB | store the bytes in `filesDir`, keep path + hash in the row | a BLOB column |
| Read-heavy UI with a background sync | keep WAL on, keep read transactions short | disable WAL to "simplify" |
| A legacy blocking call you must keep | move it behind a `suspend` wrapper on `Dispatchers.IO` | `allowMainThreadQueries()` |
| Database file much larger than the data | investigate WAL checkpointing first, then consider `VACUUM` off the main thread | schedule `VACUUM` on every launch |

### 10 · 🔍 How to observe it
- `EXPLAIN QUERY PLAN` from inside a debug build works with every driver. `SCAN` on a query that runs often is what you are looking for:

  ```kotlin
  suspend fun explain(db: AppDatabase, sql: String): List<String> =
      db.useReaderConnection { connection ->
          connection.usePrepared("EXPLAIN QUERY PLAN $sql") { row ->
              buildList { while (row.step()) add(row.getText(3)) }
          }
      }
  ```
- Room 2.x: `RoomDatabase.Builder.setQueryCallback({ sql, args -> Log.d("RoomSQL", "$sql $args") }, executor)` logs every statement with its values.
- Perfetto with an app trace section around the repository call shows transaction duration and whether it overlaps a frame.
- `adb shell run-as <pkg> ls -l databases/` shows the sizes of `.db`, `.db-wal` and `.db-shm`.
- `StrictMode` `detectDiskReads()` still catches the paths Room does not own — such as a `SQLiteOpenHelper` a third-party SDK opens.

### 11 · 📚 References
- Room async queries and threading: <https://developer.android.com/training/data-storage/room/async-queries>
- `RoomDatabase.Builder` (executors, journal mode, query callback): <https://developer.android.com/reference/kotlin/androidx/room3/RoomDatabase.Builder>
- SQLite write-ahead logging: <https://www.sqlite.org/wal.html>
- `EXPLAIN QUERY PLAN`: <https://www.sqlite.org/eqp.html> · Query planner: <https://www.sqlite.org/queryplanner.html> · Index optimisation overview: <https://www.sqlite.org/optoverview.html>
- Database Inspector: <https://developer.android.com/studio/inspect/database>

---

## Files & storage

🟢 **Do this:** ask who owns the bytes. Yours go into your private folder. The user's go where the user can find them after your app is gone.

### 1 · In one line
Android offers three places for files: your app's private folders, the shared photo and media collections, and documents the user picks. The first needs no permission, and usually the other two do not either.

### 2 · The problem it solves
A user makes a PDF with your app, looks for it in the Files app, and cannot find it. Months later he uninstalls your app and the PDF is gone for good. It was saved in `filesDir`: private, and deleted with the app.

The opposite mistake used to be normal. Before Android 10, an app that asked for "storage permission" could read *everything* in shared storage, including other apps' files and all photos, and uninstalled apps left folders behind that nobody could identify. **Scoped storage**, introduced in Android 10 (API 29) and enforced from Android 11 (API 30), ended that.

Most apps need just these three calls:

```kotlin
File(context.filesDir, "export.pdf")                             // mine
MediaStore …                                                     // a photo I give to the user
rememberLauncherForActivityResult(PickVisualMedia()) { uri -> }  // a photo the user gives to me
```

### 3 · Example
```kotlin
// ---------- Letting the user choose a photo: no permission needed ----------
@Composable
fun AttachPhotoButton(onPicked: (Uri) -> Unit) {
    val picker = rememberLauncherForActivityResult(PickVisualMedia()) { uri ->
        if (uri != null) onPicked(uri)      // null: the user closed the picker
    }
    Button(onClick = { picker.launch(PickVisualMediaRequest(PickVisualMedia.ImageOnly)) }) {
        Text("Attach photo")
    }
}

// The URI may stop working later, so copy the picture if you need to keep it.
suspend fun copyToPrivate(context: Context, uri: Uri, target: File) = withContext(Dispatchers.IO) {
    context.contentResolver.openInputStream(uri)!!.use { input ->
        target.outputStream().use { output -> input.copyTo(output) }
    }
}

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

    var published = false
    try {
        resolver.openOutputStream(uri)?.use { it.write(jpeg) } ?: throw IOException("No output stream")
        val updated = resolver.update(uri, ContentValues().apply {
            put(MediaStore.Images.Media.IS_PENDING, 0)
        }, null, null)
        if (updated != 1) throw IOException("Could not publish $uri")
        published = true
        uri
    } finally {
        // Whatever went wrong: a hidden, half-written item is garbage the user cannot remove.
        if (!published) resolver.delete(uri, null, null)
    }
}

// ---------- Keeping SAF access across reboots ----------
class DocumentPicker(private val context: Context) {
    // `result` is the Intent the picker returned. Its flags say what was granted; asking
    // to keep more than that throws a SecurityException.
    fun onPicked(uri: Uri, result: Intent) {
        val granted = result.flags and
            (Intent.FLAG_GRANT_READ_URI_PERMISSION or Intent.FLAG_GRANT_WRITE_URI_PERMISSION)
        context.contentResolver.takePersistableUriPermission(uri, granted)
    }

    // Grants are a finite resource. Release what you no longer need.
    fun releaseStale(keep: Set<Uri>) {
        context.contentResolver.persistedUriPermissions
            .filterNot { it.uri in keep }
            .forEach { grant ->
                var flags = 0
                if (grant.isReadPermission) flags = flags or Intent.FLAG_GRANT_READ_URI_PERMISSION
                if (grant.isWritePermission) flags = flags or Intent.FLAG_GRANT_WRITE_URI_PERMISSION
                context.contentResolver.releasePersistableUriPermission(grant.uri, flags)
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

### 4 · Why it was designed this way
The platform separated *who owns a file* from *where it lies*.

- **Yours**: in folders tied to your app's Linux user id. No permission, since nobody else is affected, and removed when the app is.
- **The user's**: in shared collections managed by a system component. You reach what you created or what the user handed to you, and it stays when your app goes.

The change came in two steps so that apps had time to adapt. Android 10 let an app opt out with `requestLegacyExternalStorage`, and Android 11 ignores that flag for apps that target it. You will still find both branches in old code.

### 5 · 🏗️ How it works internally
**App-private directories** (no permission, ever):

| Accessor | Path shape | Backed up? | Deleted on uninstall | Use for |
|---|---|---|---|---|
| `filesDir` | `/data/user/<u>/<pkg>/files` | yes, per your rules | yes | durable app data |
| `cacheDir` | `…/<pkg>/cache` | no | yes | re-creatable data; **the OS may delete it at any time** |
| `noBackupFilesDir` | `…/<pkg>/no_backup` | **no** | yes | data that must not restore onto another device |
| `codeCacheDir` | `…/<pkg>/code_cache` | no | yes | compiled/generated code; cleared on app update |
| `getExternalFilesDir(type)` | `…/Android/data/<pkg>/files` | optionally | yes | large app data. Since Android 11 other apps, including most file managers, cannot open it |
| `getExternalCacheDir()` | `…/Android/data/<pkg>/cache` | no | yes | large disposable data |

(`<u>` is the number of the user on the phone, normally 0, and `<pkg>` your package name.)

A shared file is not addressed by its path but by a **`content://` URI**: an address that a system component, a `ContentProvider` (chapter 06), turns into bytes after checking that you may have them.

**The photo picker** is the right way to let the user choose pictures or videos. The system shows its own screen and gives you URIs for just the chosen items. You ask for *no permission at all*. `ActivityResultContracts.PickVisualMedia` in `androidx.activity` uses it and falls back to the document picker where it is missing. Use this unless your app is itself a gallery.

**`MediaStore`** is the system's index of photos, videos and audio. To save a picture for the user, you insert a row with a name, a type and a folder such as `Pictures/Receipts`, and you get a URI to write to. `IS_PENDING = 1` hides the item until you have finished. Your app may always read and change what it created itself. For other apps' media you need `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO` or `READ_MEDIA_AUDIO` (one general permission before API 33), and the user must confirm changes (`MediaStore.createWriteRequest`). Google Play limits the photo and video permissions to apps that need them as a central function.

**The Storage Access Framework (SAF)** is for all other files. `ACTION_OPEN_DOCUMENT`, `ACTION_CREATE_DOCUMENT` and `ACTION_OPEN_DOCUMENT_TREE` open the system file picker. The file may be on the phone, in Google Drive or on a USB stick; your code is the same. Access normally ends with your process. `takePersistableUriPermission` keeps it across restarts. An app can hold 512 such grants (128 before Android 11), so release the ones you no longer need.

**`FileProvider`** works in the other direction. It gives one of *your* private files a `content://` URI, which you can send to another app with a temporary permission. Sending the plain path as a `file://` URI throws `FileUriExposedException` since Android 7.

**`MANAGE_EXTERNAL_STORAGE`** ("All files access") restores broad access. It is gated behind a Settings toggle *and* Google Play policy, which restricts it to apps whose core purpose requires it — file managers, backup/restore tools, anti-virus, and a small number of similar categories. Requesting it for convenience is a review risk with a real chance of removal.

**When the phone is full**, the system deletes files from cache folders without telling you. Apps that use more than their share, which you can read with `StorageManager.getCacheQuotaBytes()`, lose theirs first. Before a large download, `getAllocatableBytes()` tells you how much space the system could make for you, and `allocateBytes()` asks it to do so. `setCacheBehaviorGroup` and `setCacheBehaviorTombstone` let you say that a folder should be deleted as a unit, or that files should be emptied and not removed.

**Backup.** Unless you change it, Android copies your app's files, databases and settings to the user's Google account, up to 25 MB per app, and to a new phone when the user moves. Over 25 MB, the cloud copy is skipped altogether. Since Android 12, `android:dataExtractionRules` controls this, with **separate rules for the cloud and for moving to a new phone**. Excluding a file from one does not exclude it from the other. For Android 11 and older you also need `android:fullBackupContent`.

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
| "I need `READ_MEDIA_IMAGES` to attach a photo." | The photo picker needs no permission. |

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
| a photo the user wants to attach | the photo picker, then copy it | asking for permission to read all photos |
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
- Photo picker: <https://developer.android.com/training/data-storage/shared/photo-picker>
- Storage overview: <https://developer.android.com/training/data-storage> · App-specific storage: <https://developer.android.com/training/data-storage/app-specific>
- Shared storage: <https://developer.android.com/training/data-storage/shared> · Media: <https://developer.android.com/training/data-storage/shared/media> · Documents & other files (SAF): <https://developer.android.com/training/data-storage/shared/documents-files>
- Storage updates in Android 11 (scoped-storage enforcement): <https://developer.android.com/about/versions/11/privacy/storage> · Android 10 privacy changes: <https://developer.android.com/about/versions/10/privacy/changes>
- All files access and its policy gate: <https://developer.android.com/training/data-storage/manage-all-files>
- `FileProvider`: <https://developer.android.com/reference/androidx/core/content/FileProvider> · `MediaStore.MediaColumns`: <https://developer.android.com/reference/android/provider/MediaStore.MediaColumns> · `StorageManager`: <https://developer.android.com/reference/android/os/storage/StorageManager>
- `DocumentsProvider` guide: <https://developer.android.com/guide/topics/providers/document-provider>
- Back up user data with Auto Backup: <https://developer.android.com/identity/data/autobackup> · Android 12 backup/restore changes: <https://developer.android.com/about/versions/12/backup-restore> · Testing backup: <https://developer.android.com/guide/topics/data/testingbackup>

---

## Offline-first & sync

🟢 **Do this:** the screen reads the local database, and the network's job is to keep that database up to date.

### 1 · In one line
The app always reads and writes its own database, and a separate job, which may run later and may be repeated, brings that database and the server into agreement.

### 2 · The problem it solves
A courier marks a parcel as delivered in a basement with no signal. In an app that talks to the server directly, he sees a spinner, then an error, and he has to remember to try again upstairs. In a list app of the same kind, the list empties when the connection drops, though it was on the screen a second ago.

Each screen in such an app needs its own loading, error, retry and "is this old?" logic. If the screens read a local database instead, there is no network in them at all. What remains is one hard job in one place: the sync.

### 3 · Example
The row remembers more than the text. Read the comments first; each column answers one of the questions above.

```kotlin
enum class SyncState { SYNCED, PENDING, FAILED }

@Entity(tableName = "notes")
data class NoteEntity(
    @PrimaryKey val id: String,             // UUID made on the phone, before any request
    val title: String,
    val body: String,
    val syncState: SyncState = SyncState.PENDING,
    val localRev: Long = 0,                 // +1 on every local edit
    val serverVersion: Long? = null,        // the server version our text is based on
    val baseTitle: String = "",             // the text of that version, for merging
    val baseBody: String = "",
)

@Dao
interface NotesDao {
    @Query("SELECT * FROM notes ORDER BY title")
    fun observeAll(): Flow<List<NoteEntity>>

    @Insert suspend fun insert(note: NoteEntity)

    @Query("""
        UPDATE notes SET title = :title, body = :body,
            localRev = localRev + 1, syncState = 'PENDING'
        WHERE id = :id
    """)
    suspend fun edit(id: String, title: String, body: String)

    @Query("SELECT * FROM notes WHERE syncState = 'PENDING'")
    suspend fun pending(): List<NoteEntity>

    // SYNCED only if the user has not edited the note since we sent it.
    @Query("""
        UPDATE notes SET serverVersion = :version, baseTitle = :title, baseBody = :body,
            syncState = CASE WHEN localRev = :sentRev THEN 'SYNCED' ELSE syncState END
        WHERE id = :id
    """)
    suspend fun confirmUpload(id: String, sentRev: Long, version: Long, title: String, body: String)

    // Put merged text on top of the server's version. The row stays PENDING and is sent again.
    @Query("""
        UPDATE notes SET title = :title, body = :body, serverVersion = :version,
            baseTitle = :baseTitle, baseBody = :baseBody, localRev = localRev + 1
        WHERE id = :id AND localRev = :sentRev
    """)
    suspend fun rebase(
        id: String, sentRev: Long, title: String, body: String,
        version: Long, baseTitle: String, baseBody: String,
    ): Int                                  // number of rows changed: 0 if edited meanwhile

    // The merged note and the copy of the other version belong together: both or neither.
    @Transaction
    suspend fun applyMerge(sent: NoteEntity, title: String, body: String, server: NoteDto, copy: NoteEntity?) {
        val changed = rebase(sent.id, sent.localRev, title, body, server.version, server.title, server.body)
        if (changed == 1 && copy != null) insert(copy)
    }

    @Query("UPDATE notes SET syncState = 'FAILED' WHERE id = :id AND localRev = :sentRev")
    suspend fun markFailed(id: String, sentRev: Long)

    @Query("SELECT id FROM notes WHERE syncState != 'SYNCED'")
    suspend fun unsyncedIds(): List<String>

    @Upsert suspend fun upsertAll(notes: List<NoteEntity>)

    @Query("DELETE FROM notes WHERE id = :id AND syncState = 'SYNCED'")
    suspend fun deleteIfSynced(id: String)

    @Query("SELECT cursor FROM sync_state WHERE name = 'notes'") suspend fun cursor(): String?
    @Upsert suspend fun saveCursor(cursor: SyncCursor)      // a two-column table: name, cursor

    // Rows and bookmark in one transaction. If the bookmark were saved alone, a crash
    // would make us skip these changes for ever.
    @Transaction
    suspend fun applyDelta(upserts: List<NoteDto>, deletedIds: List<String>, nextCursor: String) {
        val unsynced = unsyncedIds().toSet()
        upsertAll(upserts.filter { it.id !in unsynced }.map { it.toEntity() })   // keep local edits
        deletedIds.forEach { deleteIfSynced(it) }                                // tombstones
        saveCursor(SyncCursor("notes", nextCursor))
    }
}
```

The sync itself. `NoteDto` is the note as the server sends it: id, title, body and version.

```kotlin
/** Null means that both sides changed the text and a person's work is at stake. */
fun merge(base: String, mine: String, theirs: String): String? = when {
    mine == theirs -> mine
    mine == base -> theirs        // only the server changed it
    theirs == base -> mine        // only we changed it
    else -> null
}

class NotesSync(private val dao: NotesDao, private val api: NotesApi) {

    /** True when nothing is left to send. A merged note has to be sent again, hence the rounds. */
    suspend fun push(): Boolean {
        repeat(3) {
            for (note in dao.pending()) {
                when (val result = api.put(note.id, note.title, note.body, note.serverVersion)) {
                    is PushResult.Accepted ->
                        dao.confirmUpload(note.id, note.localRev, result.version, note.title, note.body)
                    is PushResult.Conflict -> resolve(note, result.server)        // HTTP 409
                    PushResult.Rejected -> dao.markFailed(note.id, note.localRev) // shown to the user
                }
            }
            if (dao.pending().isEmpty()) return true
        }
        return false
    }

    suspend fun pull() {
        val delta = api.changes(since = dao.cursor())
        dao.applyDelta(delta.upserts, delta.deletedIds, delta.nextCursor)
    }

    private suspend fun resolve(mine: NoteEntity, server: NoteDto) {
        val title = merge(mine.baseTitle, mine.title, server.title)
        val body = merge(mine.baseBody, mine.body, server.body)
        // Both changed the same text: keep the other version as a separate note to compare.
        val copy = if (title == null || body == null) {
            NoteEntity(UUID.randomUUID().toString(), "${server.title} (other device)", server.body)
        } else {
            null
        }
        dao.applyMerge(mine, title ?: mine.title, body ?: mine.body, server, copy)
    }
}

class SyncWorker(
    context: Context, params: WorkerParameters, private val sync: NotesSync,
) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result = try {
        val allSent = sync.push()
        sync.pull()
        if (allSent) Result.success() else Result.retry()
    } catch (e: IOException) {
        // No connection or no reply: try again later. `api` must also turn an HTTP 5xx or 429
        // into an IOException. Any other exception ends this job as failed.
        Result.retry()
    }
}

class NotesRepository(private val dao: NotesDao, private val workManager: WorkManager) {
    val notes: Flow<List<Note>> = dao.observeAll().map { rows -> rows.map { it.toDomain() } }

    suspend fun edit(id: String, title: String, body: String) {
        dao.edit(id, title, body)      // the screen updates from the Flow at once
        requestSync()
    }

    /** Also call this when the app starts, if any row is PENDING. See below. */
    fun requestSync() {
        workManager.enqueueUniqueWork(
            "sync-notes",
            ExistingWorkPolicy.APPEND_OR_REPLACE,
            OneTimeWorkRequestBuilder<SyncWorker>()
                .setConstraints(Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build())
                .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
                .build(),
        )
    }
}
```

(Giving a worker constructor parameters needs a `WorkerFactory`; Hilt has one. See chapters 10 and 13.)

**The gap between the two lines in `edit`.** Your note is in your database and the job in WorkManager's. If the process dies in between, the note stays `PENDING` and no job exists. No transaction can cover two databases, so repair it afterwards: when the app starts, look for pending rows and call `requestSync()`, and add a periodic sync, say once a day, as a safety net. The pending rows are the truth, and the job is only a reminder.

I ran the DAO and `NotesSync` against a pretend server and provoked the awkward cases:

| What happened | Result |
|---|---|
| The user changed "2 litres" to "3 litres" while "2 litres" was being uploaded | The row stayed `PENDING`, and the next round sent "3 litres" |
| A pull arrived before "3 litres" had been sent | The local "3 litres" was kept |
| The server stored the note but the reply was lost; the push ran again | Still one note on the server |
| The tablet changed the title, the phone the body | One note with both changes |
| Both changed the body | The phone's text, plus a second note "(other device)" with the other |

The third row needs help from the server: when it receives exactly the text it already has, it must answer "accepted" and not "conflict".

**Why `APPEND_OR_REPLACE`?** `KEEP` looks right, because you do not want ten syncs for ten edits. But with `KEEP` a request is ignored while a sync is *running*, and that sync may already have read its list of pending notes. Your last edit then waits until something else starts a sync. An appended sync that finds nothing to do ends in a moment. The price: appended work waits for the work before it, so while a failed sync sits out its waiting time, which can grow to five hours, a new edit waits too. For a "Sync now" button, call `push()` and `pull()` directly instead of queueing one more job, and guard them with a `Mutex` shared with the worker so that two syncs never overlap.

### 4 · Why it was designed this way
Three ideas do the work.

- **One source of truth.** One place holds the version that counts on this phone, and every screen watches it. This is the **single source of truth**, often written SSoT. Two copies that are both "the" data will disagree sooner or later.
- **Data goes round in one direction.** A change is written to the database, queued, sent, and the answer is written to the database again. The screen never sees the server's reply, only the database change that the reply caused.
- **Sync is a job, not a request.** It must survive the end of the process and a lost connection, so it belongs in `WorkManager` ([chapter 13](13-concurrency-and-background-work.md)), which stores its list of jobs in a database of its own. A coroutine in a ViewModel would end with the process.

The hardest part is not technical. "Two people changed the same thing; what now?" is a question about the product, and somebody has to decide it.

### 5 · 🏗️ How it works internally
**Reading.** `DAO → Flow<List<Entity>> → your own model → StateFlow` in the ViewModel, with `stateIn(scope, SharingStarted.WhileSubscribed(5_000), initial)` so that rotation does not run the query again. No network anywhere in that line.

**Refreshing.** A worker, or a coroutine started by pull-to-refresh, downloads and writes to the database in one transaction. It returns nothing except whether it worked. The screens notice through their `Flow`s.

**Writing.** Showing a change before the server has confirmed it is called an **optimistic update**.

1. Write the row locally, marked `PENDING`, with an id made on the phone. A **UUID**, a random 128-bit number, is unique without asking anyone.
2. Queue the upload.
3. When the server accepts it, store the server's version number and mark the row `SYNCED`, *unless the user has edited it again in the meantime*.
4. If the server refuses it for good, mark it `FAILED` and show that. Never drop it silently.

**Sending twice.** If the reply is lost, the phone cannot know whether the server did the work, so it sends again. That is only safe if repeating the request has the same effect as sending it once. Such an operation is called **idempotent**. "Store note 7f3a with this text" can be repeated. "Add a note with this text" cannot, and the second attempt creates a duplicate. The id made on the phone is what turns the second into the first.

**Downloading only what is new.** After the first time you do not want everything. The server gives you a **cursor**, a bookmark such as "change number 8,812", and next time you ask for what came after it. This is a **delta sync**. The bookmark must come from the server, because phone clocks are often wrong. Deleted rows need attention: a deleted note simply does not appear among the changes. So the server must report "note 7f3a was deleted". Such a marker is called a **tombstone**. In the other direction, a note the user deletes while offline must stay in the table, marked as deleted, until the server knows.

**Conflicts.** Three honest strategies:

| Strategy | How it works | Good for | What goes wrong |
|---|---|---|---|
| **Last write wins** | The later change replaces the earlier one | A "read" mark, a colour choice | One person's text disappears without a trace |
| **Version check** | You send the version you started from; if the server has a newer one it refuses (HTTP `409`) | Anything a person typed | You need rules for merging, or a screen that asks |
| **The server decides** | You send what you *want* ("add 1", "mark as paid") and the server works out the result | Stock, money, anything with rules | A richer API and more work on the server |

When the server refuses, you can often still combine both changes. Keep the text both sides started from, the **base**. If only one side differs from the base, take that side. If both differ, a person's work is at stake, so keep both. This **three-way merge** is what Git does too. For several people typing in one document at the same moment there are special data structures, **CRDTs**, which are more than most apps need.

**When to try again.** Wait longer after each failure (**exponential backoff**: 30 s, 60 s, 120 s …) and require a connection (`NetworkType.CONNECTED`). WorkManager does both. It does not add **jitter**, a random part in the waiting time, so when a server comes back after an outage many phones may arrive together. If you have very many users, add a random initial delay.

**Seeing that it works.** Sync fails quietly by nature. Store the time of the last success and the last error, show them on a debug screen, and measure how many phones have not synced for 24 hours. That number shows a broken sync before the support mails do.

### 6 · ⚠️ Caveats & gotchas
- **Client clocks are wrong.** They drift, they are user-settable, and they move backwards. Any LWW decision made on client time will eventually discard the newer edit. Use server timestamps or a server-assigned version.
- **A delta sync without tombstones never deletes anything.** The bug shows up months later as rows that reappear on a fresh install.
- **A full pull that overwrites rows will destroy unsynced local edits.** The pull must preserve `PENDING` rows.
- **Auto-generated primary keys break offline creation.** The row must have an identity before the server sees it — use a client UUID.
- **`ExistingWorkPolicy.REPLACE` cancels a running sync**, perhaps after the server has accepted a change and before you have noted it. `KEEP` can miss the newest edit, as explained above.
- **Test with a second edit during the upload.** Marking a row as synced by id alone loses that edit, and nobody notices for weeks.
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
| "If the request succeeded, the data is synced." | Only when the local row says so. If the app dies in between, it sends the note again, which is harmless only if the request is idempotent. |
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
- `adb shell dumpsys jobscheduler | findstr <pkg>` (`grep` on Mac and Linux) to see whether your sync job is scheduled, deferred, or dropped. In code, `workManager.getWorkInfosForUniqueWorkFlow("sync-notes")` tells you the same.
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

## Exercises

These use only the sections above. Try each one before opening the answers.

**1. Choose the place.** For each, name the storage and say in one sentence why: (a) the selected sort order of a list; (b) 8,000 contacts with search; (c) the user's scanned passport; (d) thumbnails downloaded for a list; (e) a video the user edited in your app and wants to post elsewhere; (f) the text of a half-written comment.

**2. Find the lost update.** Two people tap "like" on two phones, and the app also has a double-tap shortcut. Which of these three can lose a like, and why?

```kotlin
suspend fun likeA(id: Long) { val post = dao.get(id); dao.update(post.copy(likes = post.likes + 1)) }

@Query("UPDATE posts SET likes = likes + 1 WHERE id = :id") suspend fun likeB(id: Long)

suspend fun likeC(id: Long) = db.withWriteTransaction {
    val post = dao.get(id); dao.update(post.copy(likes = post.likes + 1))
}
```

**3. Read the plan.** A screen shows unread messages of one chat, newest first:

```sql
SELECT id, preview FROM messages WHERE chat_id = ? AND read = 0 ORDER BY sent_at DESC
```

`EXPLAIN QUERY PLAN` prints `SEARCH messages USING INDEX index_messages_chat_id (chat_id=?)` and `USE TEMP B-TREE FOR ORDER BY`. What does each line tell you, and which single index would remove the second one?

**4. Plan a migration.** `users` has a column `name` ("Asha Rao"). Version 5 replaces it with `first_name` and `last_name`, both required. Can this be an automatic migration? List the steps, and name one row of test data that a careless migration would damage.

**5. The restored phone.** Users who move to a new phone report that the app forgets that they were logged in, and some report a crash at the first start. The token was stored encrypted with a key from the Android Keystore. Explain both reports. (Read [Encrypted storage](#encrypted-storage-) first.)

**6. Build it.** Write the notes app: folders and notes in Room 3, a list that watches one folder, a sort order in DataStore, and a "delete folder" that removes its notes. Check it in four ways: kill the process and reopen; import 5,000 notes and time it with and without a transaction; look at the plan of the list query; and rename a column with a tested migration.

<details>
<summary>Answers</summary>

**1.** (a) DataStore: one small setting. (b) Room: many items, searched. (c) A file in your private storage, encrypted if your threat model asks for it and excluded from backup, with its details in Room. It should not go into `MediaStore`, where other apps with photo access can see it. (d) `cacheDir`, or the image loader's own cache: you can download them again. (e) `MediaStore`, because it belongs to the user and has to survive your app. (f) `rememberSaveable` or `SavedStateHandle` if losing it after days is acceptable; a draft row in Room if it is not.

**2.** `likeA` can. Two calls may both read 10 and both write 11. `likeB` is safe, because the reading and adding happen inside one SQL statement. `likeC` is safe on this phone, because the second write transaction waits until the first has finished. None of them helps with the *other* phone. For that the server must do the adding and not accept a total. If it stores "user X likes post Y" and allows each such pair only once, a repeated request does no harm either.

**3.** The first line: the index on `chat_id` finds the chat's messages, but SQLite must look at each one to check `read`. The second: the result has to be sorted. An index on `(chat_id, read, sent_at)` has the columns compared with `=` first and the sort column last, so it finds the unread ones directly and in order. Whether it is worth it depends on how long the chats are, since every insert now updates that index.

**4.** No. Room can add and delete columns but cannot know how to split a name. Create the new table, copy with a rule for splitting, drop the old one, rename, recreate the indexes. SQL can do it with `instr` and `substr`, or read the rows and split them in Kotlin. Test rows that hurt: "Madonna" has no space, so `instr` returns 0, and the obvious `substr(name, 1, instr(name, ' ') - 1)` gives an empty *first* name while the whole name lands in `last_name`. No error is reported. Decide the rule beforehand, for instance the name in `first_name` and an empty `last_name`. Also "Ana Maria de Souza" (where does the last name begin?) and an empty name.

**5.** Backup copied the encrypted file to the new phone. The key stayed behind, because Keystore keys never leave the device. So the file cannot be decrypted. Where the app treats that as "no token", the user has to log in again. Where it lets the exception through, it crashes, and it will do so at each start. Exclude the file from cloud backup *and* device transfer, and handle a failed decryption as "logged out" in any case.

**6.** Checks: after `adb shell am kill` both the notes and the sort order are still there; the import should be many times faster in one transaction; the plan should say `SEARCH … USING INDEX` with no `TEMP B-TREE`; `MigrationTestHelper` should pass with rows inserted at the old version. Deleting the folder needs either `ForeignKey.CASCADE` or one transaction with two deletes.

</details>

That completes the first reading. You can now decide where data belongs, store it so that crashes and simultaneous saves cannot damage it, change its shape between versions, and keep it usable without a connection. The sections that follow are for particular needs: long lists, secrets, old settings code, a cloud database, and an alternative to Room.

---

## Paging 3

🟠 **Depends:** the right tool for lists without an end, and a lot of machinery for a list of 200.

### 1 · In one line
Paging 3 loads a long list in pieces as the user scrolls, can drop pieces that are far away, and reloads when the data changes.

### 2 · The problem it solves
A chat has 50,000 messages. `Flow<List<Message>>` would load all of them into memory to show twelve. So you add `LIMIT 50`, and when the user reaches the end you load 50 more. Then the details arrive. Two fast scrolls start the same request twice. An error in page 7 needs a "try again" row. Rotation starts again at page 1. A new message arrives and every page after it is off by one.

Everyone who writes this by hand solves the same six problems and usually gets two of them wrong. Paging 3 is those solutions in one library. It has the steepest learning curve in Jetpack, so use it only when the list really is long.

The parts, in the order in which data flows:

* A **`PagingSource`** knows how to load one page, given a key such as "from row 50". Room can generate one from a query.
* A **`Pager`** decides *when* to load, and offers the result as `Flow<PagingData<T>>`.
* **`LazyPagingItems`** hands the loaded items to a `LazyColumn` and reports which positions are being shown.
* A **`RemoteMediator`** is optional. When the local rows run out, it fetches more from the server and *stores them in the database*.

### 3 · Example
Without a server, this is all there is. The DAO returns a `PagingSource` and the ViewModel builds a `Pager` on it:

```kotlin
val messages: Flow<PagingData<MessageEntity>> =
    Pager(PagingConfig(pageSize = 40)) { db.messages().pagingSource(chatId) }
        .flow
        .cachedIn(viewModelScope)
```

With a server behind the database it grows. The mediator also stores the server's bookmark for the next page:

```kotlin
@OptIn(ExperimentalPagingApi::class)     // RemoteMediator is still marked experimental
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
            // Keep at most about 200 items in memory. By default nothing is ever dropped.
            maxSize = 200,
        ),
        remoteMediator = MessagesRemoteMediator(chatId, api, db),
        pagingSourceFactory = { db.messages().pagingSource(chatId) },
    ).flow
        // BEFORE cachedIn: runs once per generation, shared by all collectors.
        .map { paging -> paging.map { it.toUiModel() } }
        // cachedIn is what makes rotation free and makes double collection legal.
        .cachedIn(viewModelScope)

    // ❌ BROKEN: transforming AFTER cachedIn and then exposing the SAME flow to
    //    two collectors re-runs the transformation per collector. Without any cachedIn,
    //    rotation loads everything again from the first page.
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
            // This table must be a mere copy of the server's list: a refresh empties it.
            // Unsent messages and attachments need tables that do not depend on it.
            db.withWriteTransaction {
                if (loadType == LoadType.REFRESH) {
                    db.messages().deleteForChat(chatId)
                    db.remoteKeys().clear(chatId)
                    // Only a refresh makes the newest messages current. An append does not.
                    db.syncState().touch(chatId, System.currentTimeMillis())
                }
                db.messages().upsertAll(page.items.map { it.toEntity() })
                db.remoteKeys().save(RemoteKey(chatId, page.nextCursor))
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
        // Only when there is nothing to show. Offline, the stored messages stay visible.
        refresh is LoadState.Error && items.itemCount == 0 ->
            ErrorState(refresh.error) { items.retry() }
        // Empty is NOT "itemCount == 0" alone — that is also true while loading.
        refresh is LoadState.NotLoading && items.itemCount == 0 -> EmptyState()
        else -> LazyColumn {
            if (refresh is LoadState.Error) item { RetryRow("Could not refresh") { items.retry() } }
            items(count = items.itemCount, key = items.itemKey { it.id }) { index ->
                items[index]?.let { MessageRow(it) }   // null only when placeholders are on
            }
            when (items.loadState.append) {
                is LoadState.Loading -> item { AppendSpinner() }
                is LoadState.Error -> item { RetryRow("Could not load more") { items.retry() } }
                is LoadState.NotLoading -> Unit
            }
        }
    }
}
```

### 4 · Why it was designed this way
Two decisions explain the unusual shape.

- **`PagingData` is not a list but a stream of events**: "these 40 items were added at the end", "those were dropped", "loading failed". That is how far-away pages can leave memory, if you set `maxSize`. It also means that a second listener cannot simply join later and understand the stream, which is why `cachedIn` exists.
- **`RemoteMediator` does not return any items.** It writes them to the database, and the `PagingSource` that reads the database notices. So there is one list and not two to keep in agreement, as in [Offline-first & sync](#offline-first--sync).

### 5 · 🏗️ How it works internally
**Generations.** The loaded pages of one `PagingSource` are called a **generation**. When the data changes, Room declares the source invalid (see [Room's `InvalidationTracker`](#rooms-invalidationtracker)). The `Pager` then asks your factory for a new source and starts a new generation around the current scroll position.

**`PagingSource.load`.** Called with `LoadParams.Refresh`, `.Prepend`, or `.Append`. You return `LoadResult.Page(data, prevKey, nextKey, itemsBefore, itemsAfter)`, `LoadResult.Error`, or `LoadResult.Invalid` (meaning "my snapshot is stale, throw this generation away"). `getRefreshKey(state)` maps the user's current position back to a key for the next refresh.

**`cachedIn` — the rule and the reason.** `PagingData` transformations (`map`, `filter`, `insertSeparators`) are applied **per collector, per event**. Without caching, two things go wrong. Each new collection of `pager.flow`, for example after a rotation, starts loading from the beginning. And if the *same `PagingData` object* reaches a second collector, for example through a `StateFlow` that repeats its last value, that one fails with `IllegalStateException: Attempt to collect twice from pageEventFlow`. `cachedIn(viewModelScope)` collects once, remembers the loaded pages, and gives every collector its own view of them:
- rotation re-collects from the cache instead of re-fetching page one, and
- transformations placed **before** `cachedIn` run once, while transformations placed **after** it run per collector.

So put conversions that are the same for everyone *before* `cachedIn`, and work that depends on the state of one screen *after* it.

- **`RemoteMediator.load(loadType, state)`** returns `MediatorResult.Success(endOfPaginationReached)` or `MediatorResult.Error`. `initialize()` returns `LAUNCH_INITIAL_REFRESH` or `SKIP_INITIAL_REFRESH` — the hook where you decide whether the local cache is fresh enough to skip a network round trip on launch. Remote keys (the server cursor for each page) must be written in the **same transaction** as the rows, or a crash between the two leaves the keys and the data disagreeing, which manifests as pages that repeat or vanish.
- **`LoadState`.** There are three kinds of loading: `refresh` (the first page, or starting again), `prepend` (before the first item) and `append` (after the last). Each is `Loading`, `Error(throwable)` or `NotLoading(endOfPaginationReached)`. They are also available separately for the `source` and the `mediator`. The list is empty when `refresh` is `NotLoading` *and* `itemCount == 0`. A count of 0 alone is also true while loading.
- **Placeholders.** `enablePlaceholders = true` requires the `PagingSource` to report `itemsBefore`/`itemsAfter` (Room's generated source can, because it knows `COUNT(*)`); items not yet loaded arrive as `null`. It gives a correctly sized scrollbar and no layout jump, at the cost of nullable item types throughout the UI. Network sources usually cannot supply counts, so placeholders are usually off.
- **UI integration.** In Compose, `collectAsLazyPagingItems()` returns `LazyPagingItems<T>`; you index it inside a `LazyColumn` and supply a stable key via `itemKey`. Accessing an index is what triggers loading.

### 6 · ⚠️ Caveats & gotchas
- **Forgetting `cachedIn` compiles and works until the screen is rotated.** Then the list starts again at the first page, or, if the `PagingData` was kept in a `StateFlow`, crashes. A test that collects once does not notice.
- **Transform order around `cachedIn` changes both cost and correctness.** Work placed after it runs per collector.
- **Remote keys and rows must share a transaction.** Otherwise a crash mid-write corrupts pagination in a way that only a cache wipe fixes.
- **Room `PagingSource` + table invalidation means any write to the table restarts the generation.** A background sync writing continuously can make a list feel like it is constantly reloading.
- **An unstable order on the server repeats and drops items.** If two rows have the same `updated_at`, the server may return them in either order, and one can appear on two pages. Sort by `updated_at, id`.
- **`initialLoadSize` defaults to 3 × `pageSize`.** That is three pages of work before the first frame; tune it deliberately.
- **`itemKey` matters.** Without a stable key, Compose recomposes and loses scroll state across generations.
- **Placeholders make every item nullable** through your entire UI layer. That is a large ergonomic cost for a scrollbar.
- **Paging does not deduplicate items for you.** If the server returns an item on two pages, it appears twice.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Paging is for network lists." | A 50,000-row local Room table is an equally good fit, with no network involved. |
| "`RemoteMediator` returns the items to show." | It writes to the database. The `PagingSource` over that database produces the items. |
| "`cachedIn` is a performance optimisation." | Without it, a second collection loads everything again or fails. Rotation is a second collection. |
| "`PagingData` is a list." | It is a stream of page events for one generation. There is no `size`, and it cannot be replayed without a cache. |
| "`itemCount == 0` means empty." | It is also 0 while the initial refresh is loading. The empty state needs `refresh is NotLoading` as well. |
| "Placeholders are free scroll-bar accuracy." | They require item counts from the source and make every item nullable downstream. |
| "Paging 3 is easy once you've read the docs." | It is the steepest-learning-curve library in Jetpack. For a bounded list, a plain `Flow<List<T>>` is the better engineering decision. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Memory | Loads only what is scrolled to; with `maxSize`, far pages are dropped again | Bookkeeping (keys, generations, states) has real cognitive cost |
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
- Room loads pages with `LIMIT` and `OFFSET` added to your query. Run that form through `EXPLAIN QUERY PLAN` to confirm that an index covers it. (In Room 2.x, `setQueryCallback` shows the exact queries.)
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

## Encrypted storage 🔴

🔴 **The Jetpack library that most articles recommend, `androidx.security:security-crypto`, is deprecated.** Its last version, 1.1.0 of 30 July 2025, marks all of `EncryptedSharedPreferences`, `EncryptedFile` and `MasterKey` as deprecated, *"in favour of existing platform APIs and direct use of Android Keystore."* You need to recognise it in older apps. Since October 2026 the shortest replacement is DataStore's own encryption, `androidx.datastore:datastore-tink`.

### 1 · In one line
Android already encrypts your app's files. You add your own encryption for a few special values, mainly to tie them to this device or to the user's fingerprint, and then you must plan for the day the key is gone.

### 2 · The problem it solves
Your app keeps a **refresh token**, a long secret that lets it obtain new access without asking for the password. Whoever has it can act as the user. Where might a stranger get it?

* From a backup that was restored on another phone.
* From a phone whose owner, or a thief, has administrator rights.
* From a debug build someone connects to a computer.

For most data these risks are acceptable. For this value you want the stored form to be useless without a key that never leaves the phone.

The words you need: **encrypting** turns readable data (**plaintext**) into unreadable data (**ciphertext**) using a **key**. The **Android Keystore** is a system service that creates and uses keys but never gives them out; on most phones a separate, protected part of the hardware does it. **Authenticated encryption (AEAD)** also detects when someone has changed the ciphertext. **Tink** is Google's library that offers this in a form that is hard to misuse. Doing it yourself with the low-level `Cipher` class goes wrong in well-known ways: using the same start value (IV) twice, choosing a mode that shows patterns (ECB), putting the key in the app itself.

### 3 · Example
```kotlin
// build.gradle.kts: implementation("androidx.datastore:datastore-tink:1.3.0") and
//                   implementation("com.google.crypto.tink:tink-android:1.24.0")

@Serializable
data class Secrets(val refreshToken: String? = null)

object SecretsSerializer : Serializer<Secrets> {
    // Without this, going back to an older build would log the user out over one new field.
    private val json = Json { ignoreUnknownKeys = true }
    override val defaultValue = Secrets()
    override suspend fun readFrom(input: InputStream): Secrets = try {
        json.decodeFromString(input.readBytes().decodeToString())
    } catch (e: SerializationException) {
        throw CorruptionException("secrets are unreadable", e)
    }
    override suspend fun writeTo(t: Secrets, output: OutputStream) {
        output.write(json.encodeToString(t).encodeToByteArray())
    }
}

/** The data key lives in a preferences file, wrapped by a Keystore key. Not for the main thread. */
fun createAead(context: Context): Aead {
    AeadConfig.register()
    return AndroidKeysetManager.Builder()
        .withSharedPref(context, "secrets_keyset", "secrets_keyset_prefs")
        .withKeyTemplate(KeyTemplate.createFrom(PredefinedAeadParameters.AES256_GCM))
        .withMasterKeyUri("android-keystore://secrets_master_key")
        .build()
        .keysetHandle
        .getPrimitive(RegistryConfiguration.get(), Aead::class.java)
}

fun createSecretsStore(context: Context, scope: CoroutineScope): DataStore<Secrets> =
    DataStoreFactory.create(
        serializer = AeadSerializer(
            aead = createAead(context),
            wrappedSerializer = SecretsSerializer,
            // Not secret, but checked: ciphertext from another file will not decrypt here.
            associatedData = "secrets_v1".encodeToByteArray(),
        ),
        // The key is gone or the file is damaged: start empty, and the app asks for a login.
        corruptionHandler = ReplaceFileCorruptionHandler { Secrets() },
        scope = scope,
        produceFile = { File(context.noBackupFilesDir, "secrets.bin") },
    )
```

If the Keystore key itself has disappeared, `createAead` throws a `GeneralSecurityException` before DataStore is involved. Catch it there, delete both files, and treat the user as logged out.

The file lies in `noBackupFilesDir`, which is never copied to the cloud or to a new phone. The key file is in `shared_prefs`, which *is* copied, so exclude it in the backup rules:

```xml
<!-- res/xml/data_extraction_rules.xml, named in the manifest by android:dataExtractionRules -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="secrets_keyset_prefs.xml" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="sharedpref" path="secrets_keyset_prefs.xml" />
    </device-transfer>
</data-extraction-rules>
```

Android 11 and older ignore this file. If your `minSdk` is 30 or lower, put the same `<exclude>` line into a second file whose root is `<full-backup-content>`, and name that one in `android:fullBackupContent`.

This is what you will see in older apps. Do not start with it:

```kotlin
// 🔴 Deprecated since 2025.
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM).build()
val prefs = EncryptedSharedPreferences.create(
    context, "secrets", masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM,
)
```

To move an existing app over, put both behind one interface. Read from the new store. If it is empty, try the old one, write the value to the new store, and delete the old file. Treat an exception from the old store as "no value".

### 4 · Why it was designed this way
The deprecated library hid the key behind one class, `MasterKey`. That was convenient, but it also hid decisions that no library can make for you:

- **The key is tied to the device.** It is not in any backup. Restore the ciphertext on a new phone and there is nothing to open it with.
- **The key can be destroyed.** Removing the screen lock deletes keys that require the user to authenticate. Enrolling a new fingerprint invalidates keys tied to biometrics (`setInvalidatedByBiometricEnrollment`). What should the app do then: ask for a new login, download again, or drop the data?
- **Changing keys is work.** You have to read with the old one and write with the new one, so the ciphertext must say which was used.
- **StrongBox**, a separate security chip (API 28+), is safer, slower, and not in every phone. Check for it.

**What does Android protect already?** With **file-based encryption** (FBE), supported since Android 7 and required for phones that launched with Android 10 or later, your files are encrypted with a key that depends on the user's screen lock. This is called **credential-encrypted (CE)** storage. After a restart nobody can read it until the user has unlocked the phone *once*. From then on the key stays in memory, so locking the screen again does not close the files. They are protected in a phone that is switched off, and much less so in one that is merely locked.

**What your own encryption adds:**

- a backup or a copied file is useless on another device,
- one value can require the user to authenticate each time (`setUserAuthenticationRequired`),
- someone with the files, but without the ability to run code as your app, cannot read them,
- you can meet a rule that demands encryption by the application.

**What it does not add:** protection while your app is running, since the plaintext is then in its memory; protection from screenshots, logs, or a malicious library inside your app; or any help after the server has been broken into.

### 5 · 🏗️ How it works internally
**Two keys, not one.** The Keystore is slow and handles small amounts of data. So Tink creates a *data key* that encrypts your data, and the Keystore key encrypts only the data key. This is called **wrapping**. The wrapped data key can lie in an ordinary file, because without the Keystore it is useless.

**In DataStore.** A `Serializer` turns your object into bytes. `AeadSerializer` from `datastore-tink` wraps your serializer: it encrypts what yours produced, and decrypts before yours reads. Atomic writing, the `Flow` and the corruption handler go on working. If decryption fails, `AeadSerializer` throws `CorruptionException`, so "the key is gone" arrives at the same handler as "the file is damaged". That is what you want.

**The deprecated library**, for reading old code: `MasterKey` creates an AES-256-GCM key in the Keystore. `EncryptedSharedPreferences` encrypts the *names* so that the same name always gives the same ciphertext (AES-256-SIV), because it must find them again, and the *values* so that it never does (AES-256-GCM). `EncryptedFile` uses Tink's streaming encryption.

**Before the first unlock.** An alarm app has to work after a restart at night. Android offers it **device-encrypted (DE)** storage, through `createDeviceProtectedStorageContext()`, whose key does not depend on the user. It is weaker, so no secrets there.

**A whole database.** **SQLCipher** is a version of SQLite that encrypts every page. In Room 3 you pass its `SQLCipherDriver` to `setDriver(...)`, and in Room 2 its `SupportOpenHelperFactory` to `openHelperFactory(...)`. It costs app size (native code), some work for each page read, and you still have to keep its password safe, usually by wrapping it with a Keystore key. A wrong password produces "file is not a database", which looks exactly like damage.

### 6 · ⚠️ Caveats & gotchas
- **Backup is the most common failure.** The ciphertext is restored and the key is not. Users see a crash or a lost login on their new phone. Exclude the data, or be able to get it again from the server.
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
| "`EncryptedSharedPreferences` is still the recommended way to store tokens." | It was deprecated in April 2025 (1.1.0-alpha07). Use DataStore with `datastore-tink`, or Tink and the Keystore directly. |
| "Without app-level encryption, my data is in plaintext on disk." | On current phones the system encrypts it. Your own encryption adds particular properties to particular values. |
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
| SQLCipher | Whole-database encryption, for Room 2 and 3 | APK size (native libs), per-page cost, opaque to tooling |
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

## `SharedPreferences` 🔵

🔵 **Legacy:** keep it working where it already exists; never choose it for new data. Understanding *why* it fails is still required — it is the single most common source of the "we ANR on backgrounding" bug.

### 1 · In one line
Android's original settings storage: one XML file that is read completely into memory, with a write function that looks harmless and can freeze the app when the user leaves a screen.

### 2 · The problem it solves
Google Play reports that your app "is not responding" on some phones when people leave the settings screen. The main thread in the report looks like this, and none of your code is in it:

```text
at android.app.QueuedWork.waitToFinish
at android.app.ActivityThread.handleStopActivity
```

All that screen does is save a switch:

```kotlin
prefs.edit().putBoolean("dark", true).apply()
```

`apply()` is documented as asynchronous, and it does return at once. This section explains where the waiting comes from. You need it because nearly every older app and many libraries still use this API.

To be fair, it solved a real problem in 2008. The alternatives were to invent a file format or to open a database for a check box. Two lines of code were enough, and there were no coroutines yet.

### 3 · Example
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
        // 3. apply() returns fast, but the main thread waits for the write
        //    when the Activity stops.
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

### 4 · Why it was designed this way
Everything follows from one wish: **reading should look like reading a map.** `prefs.getBoolean("dark", false)` returns a value at once. For that the whole file has to be in memory, so the first access must read and parse all of it. For the same reason a change of one key writes the whole file again.

Then writing: `commit()` writes and waits. `apply()` was added so that the caller does not have to. But the process may be killed after the user leaves, so Android must make sure at some point that the write has happened. It chose the moment when the screen stops, and it waits there, on the main thread.

### 5 · 🏗️ How it works internally
**Loading.** `getSharedPreferences(name, mode)` starts reading the file on a background thread and returns at once. Every getter then waits until that has finished (`awaitLoadedLocked()`). So the first `getBoolean` blocks the calling thread for as long as reading and parsing take, and during app start that is usually the main thread.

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

(A **latch** is a gate that threads wait at until someone opens it. Here it opens when the file has been written.)

**The freeze.** `ActivityThread`, the class that carries out lifecycle changes on the main thread, calls `QueuedWork.waitToFinish()` when an Activity **stops**, and when a Service receives a start command or stops. (For apps written for Android 2.x it was `onPause`, which is why older articles say so.) That call writes all pending changes and waits for them. With slow storage and a file of hundreds of kilobytes it can take seconds, at the moment the user leaves.

(`commit()` normally writes on the calling thread. If other writes are already waiting, it hands its own to the queue and waits for it. When several `apply()` calls are waiting, Android writes only the newest state.)

**Durability.** `writeToFile` does not rewrite in place. It renames the existing file to `<name>.xml.bak`, writes the new document, `fsync`s, then deletes the backup. On the next load, an existing `.bak` file means the previous write was interrupted, and it is restored. That is a real crash-consistency mechanism — the file is either old or new, not torn.

**What it does not have.** There is no check of types: reading a key as text that was written as a number throws `ClassCastException`. `apply()` cannot report an error. The only way to watch for changes is `OnSharedPreferenceChangeListener`, which is called on the main thread. And it does not work across processes. `MODE_MULTI_PROCESS` has been deprecated since API 23, because each process keeps its own copy in memory.

### 6 · ⚠️ Caveats & gotchas
- **`apply()` is not "fire and forget".** The main thread waits for it when the Activity stops.
- **First access is a hidden startup cost.** Any library that touches preferences in its `androidx.startup` initialiser or `ContentProvider` moves the parse into cold start.
- **`commit()` on the main thread is unconditional main-thread I/O.** There is no fast path.
- **Do not change the map that `getAll()` returns**, or a set from `getStringSet()`. The documentation forbids it, and the stored data may become inconsistent.
- **A change listener can fall silent.** `SharedPreferences` holds listeners only weakly, so one that nothing else refers to is removed by the garbage collector. Keep it in a property, and unregister it.
- **Multi-process is broken, not slow.** Two processes each cache the file; writes in one are not visible in the other in any defined way.
- **File size compounds.** Every `apply()` rewrites the entire document, so a 200 KB preferences file costs 200 KB of write amplification per boolean toggle.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`apply()` cannot cause an ANR." | The main thread waits for it when an Activity stops. The report names your app. |
| "`commit()` is safe because it returns a `Boolean`." | The `Boolean` is the whole problem — it can only be produced by blocking on the disk write. |
| "Writing one key writes one key." | The unit of persistence is the entire XML document. |
| "It's thread-safe, so it's concurrency-safe." | Two editors that change *different* keys are fine. Two that read the *same* key, change the value and write it lose one of the changes, as in step 2 of the opening. |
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
| Observation | `OnSharedPreferenceChangeListener` exists | Weakly held, no `Flow`, delivered on the main thread |

### 9 · 🎯 When to use / avoid
| Use it when | Avoid — use instead |
|---|---|
| A third-party SDK owns the file and you only read it | New app settings → **Preferences DataStore** |
| You are writing the migration *away* from it | A settings object with evolution → **typed/Proto DataStore** |
| — | A value needed before the first unlock → `deviceProtectedDataStore()` (DataStore 1.2+) |
| — | Secrets → [Encrypted storage](#encrypted-storage-) |
| — | Anything queried, listed, or joined → **Room** |
| — | Cross-process state → a `ContentProvider` or `MultiProcessDataStore` |

### 10 · 🔍 How to observe it
- Search ANR traces for `QueuedWork.waitToFinish` — its presence in a main-thread stack is a direct diagnosis, not a hint.
- `StrictMode` `detectDiskReads()`/`detectDiskWrites()` with `penaltyLog()` names the exact call site during development.
- `adb shell run-as <pkg> ls -l shared_prefs/` shows file sizes; anything above a few KB is a write-amplification problem.
- Perfetto: the file is read on a thread named `SharedPreferencesImpl-load`; the main thread is seen *waiting* at the same time.

### 11 · 📚 References
- `SharedPreferences`: <https://developer.android.com/reference/android/content/SharedPreferences>
- DataStore (including the migration path): <https://developer.android.com/topic/libraries/architecture/datastore>
- ANR guidance: <https://developer.android.com/topic/performance/vitals/anr>
- `StrictMode`: <https://developer.android.com/reference/android/os/StrictMode>

---

## Firestore & cloud data

🟠 **Depends:** superb when your data model is documents you read by key, actively harmful when it is relational data you need to query flexibly.

### 1 · In one line
Firestore is a database on Google's servers with an Android library that keeps a local copy, sends your changes when there is a connection, and tells you when someone else changes something.

### 2 · The problem it solves
Two people share a shopping list. One ticks "milk" in the shop, and the tick should appear on the other's phone within a second. To build that yourself you need a server, an API, a login, a sync protocol and a connection that stays open. Firestore gives you all of it for a library and a file of access rules. For a small team without a backend that is months of work saved.

The data looks like this. A **document** is a set of named values, like a JSON object. A **collection** is a list of documents. A document can have collections of its own (**subcollections**).

```text
lists                      collection
  └─ family42              document  { name: "Family", members: ["asha", "ravi"] }
       └─ items            subcollection
            ├─ a1          document  { text: "Milk",  done: true }
            └─ a2          document  { text: "Bread", done: false }
```

It feels like a local database until you meet three facts: you pay for every document read, you can only ask certain questions, and anyone can talk to it directly, so its **security rules**, and not your app, decide who may see what.

### 3 · Example
```kotlin
// ---------- Reading: one-shot vs listener is a COST decision ----------
/** unsent = shown on this phone, not yet confirmed by the server. */
data class OrdersState(val orders: List<Order>, val unsent: Boolean, val fromCache: Boolean)

class OrdersRepository(private val db: FirebaseFirestore) {

    // Realtime, and billed for every changed document for as long as it is open.
    fun observeOpenOrders(userId: String): Flow<OrdersState> = callbackFlow {
        val registration = db.collection("orders")
            .whereEqualTo("userId", userId)
            .whereEqualTo("status", "OPEN")
            .orderBy("createdAt", Query.Direction.DESCENDING)
            // Needs a COMPOSITE index on (userId, status, createdAt DESC).
            // Without it the query fails at runtime with a console link to create it.
            .limit(50)
            // INCLUDE: also call us when a pending write is confirmed.
            .addSnapshotListener(MetadataChanges.INCLUDE) { snapshot, error ->
                if (error != null) { close(error); return@addSnapshotListener }
                if (snapshot == null) return@addSnapshotListener
                trySend(
                    OrdersState(
                        orders = snapshot.toObjects(Order::class.java),
                        unsent = snapshot.metadata.hasPendingWrites(),
                        fromCache = snapshot.metadata.isFromCache,
                    ),
                )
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

    // The block may run several times: no logging, no analytics, nothing outside the transaction.
    // Reading courierId first is what stops two couriers from taking the same order.
    suspend fun claim(orderId: String, courierId: String) {
        db.runTransaction { txn ->
            val ref = db.collection("orders").document(orderId)
            val snap = txn.get(ref)
            // Still open? It may have been cancelled a second ago.
            if (snap.getString("status") != "OPEN" || snap.getString("courierId") != null) {
                throw AlreadyClaimed(orderId)
            }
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
                    && request.resource.data.createdAt == request.time   // serverTimestamp()
                    // The phone chose this number. Never charge it: your server works out the price.
                    && request.resource.data.total is number
                    && request.resource.data.keys().hasOnly(
                         ['userId','status','createdAt','total']);

      // List what MAY change. A list of what may not is out of date with the next new field.
      // The customer may cancel an open order, and nothing else.
      allow update: if request.auth != null
                    && resource.data.userId == request.auth.uid
                    && resource.data.status == 'OPEN'
                    && request.resource.data.status == 'CANCELLED'
                    && request.resource.data.diff(resource.data)
                          .affectedKeys().hasOnly(['status']);

      // A courier may claim a free order, for himself. The "courier" claim is set by your server.
      allow get: if request.auth != null && request.auth.token.courier == true;
      allow update: if request.auth != null && request.auth.token.courier == true
                    && resource.data.status == 'OPEN'
                    && resource.data.get('courierId', null) == null
                    && request.resource.data.courierId == request.auth.uid
                    && request.resource.data.status == 'CLAIMED'
                    && request.resource.data.diff(resource.data)
                          .affectedKeys().hasOnly(['courierId', 'status']);

      allow delete: if false;   // only your server deletes
    }
  }
}
// ❌ The default "allow read, write: if true" test rule shipped to production is
//    a full database dump for anyone who reads your APK. Firebase emails you
//    about it; treat that email as an incident, not a notification.
```

### 4 · Why it was designed this way
One promise explains most of the restrictions: **a query costs as much as its result, not as much as the collection.** Finding 20 orders is equally fast among a thousand and among a billion. That works only if every query is answered from an index, so Firestore refuses the ones it cannot answer that way:

- **No joins and no text search such as `LIKE`.**
- **`OR` is possible but limited**, to 30 alternatives after the query has been written out in full.
- **Queries on several fields need a composite index** that you create. If it is missing, the query fails *while the app runs*, and the error contains a link that creates it.
- **You page with a cursor, not a number.** `startAfter(lastDocument)` jumps to the right place. `offset(1000)` reads the first 1,000 documents, and you pay for them.

(This describes the Standard edition. The newer **Enterprise edition** runs queries without an index by reading the whole collection, offers joins and text functions, and charges differently. Check which one your project uses.)

So you store the data in the form in which you will read it. If each order in a list shows the shop's name, copy the name into the order. Storing something in several places on purpose is called **denormalization**. In exchange, when the shop changes its name you have to update all the copies.

### 5 · 🏗️ How it works internally
**Limits of the data model** (December 2026). A subcollection is *not* loaded with its document, which keeps deep structures cheap. A document may have 1 MiB, subcollections may nest 100 deep, maps and arrays 20 levels. Of an indexed value only the first 1,500 bytes count.

**Offline.** On Android the local copy is on by default. It holds the documents you have received and a queue of your changes. Reads and writes use it at once, and the queue is sent when there is a connection. Two flags in `metadata` tell you what you are looking at: `isFromCache` (not confirmed to be current) and `hasPendingWrites` (contains a change of yours that the server has not confirmed).

When *you* write something, your own listener is called immediately, with `hasPendingWrites = true`. When the server confirms, only that flag changes, and by default you are **not** called again. To be told, ask for `MetadataChanges.INCLUDE`. (You do get a second call if the server filled in a value, such as a server timestamp.) So never skip events with pending writes. If you do, and have not asked for `INCLUDE`, the user's own change does not appear until something else in the result changes.

The cache is size-bounded: the default threshold is **100 MB**, configurable down to a 1 MB minimum or set to `CACHE_SIZE_UNLIMITED` to disable cleanup. Beyond the threshold, Firestore periodically evicts older unused documents. Conflict resolution for the offline queue is **last-write-wins per document**.

- **Listeners vs one-shot gets.** `addSnapshotListener` opens a persistent stream and bills you for the initial result set plus every subsequent changed document. `get()` bills the result set once. `get(Source.CACHE)` reads only locally and bills nothing. A listener left attached to a large collection across a long-lived screen is the most common Firestore cost incident.
- **Transactions and batches.** `runTransaction` reads and then writes atomically. If someone else changes the data meanwhile, it runs your block **again**, so the block must not do anything else, such as show a message or log an event. Transactions need a connection. A `WriteBatch` writes several documents atomically without reading, and works offline. Limits in December 2026: 18 MiB per request, 270 seconds per transaction (60 when idle), and 500 *field transformations* such as `increment` on one document. The often quoted "500 writes per batch" is no longer in the published list.

- **Security rules** run on the server, on every request, and are the only authorization boundary that exists. The client SDK is fully controllable by an attacker: it is an HTTPS API with a well-known shape. Rules can read other documents with `get()`/`exists()`, but those reads are themselves billed and count toward the rules' own evaluation limits.
- **Counting.** `count()`, `sum()` and `average()` run on the server and cost one read per 1,000 index entries. Counting 25,000 orders costs 25 reads instead of 25,000. If you show the number constantly, keep a counter instead.

### 6 · ⚠️ Caveats & gotchas
- **An unremoved `addSnapshotListener` keeps billing and keeps a reference.** Always tie it to a lifecycle or a `callbackFlow`'s `awaitClose`.
- **Do not drop events with `hasPendingWrites`.** They are the user's own changes. Use the flag to show "sending", and `MetadataChanges.INCLUDE` to learn when it is done.
- **Awaiting a write while offline waits until there is a connection.** `set(...).await()` completes when the *server* confirms. The local copy has changed already, so do not hold up the screen for it.
- **`offset()` bills the skipped documents.** Cursor-paginate, always.
- **Transaction lambdas re-run.** Side effects inside them will be duplicated.
- **A missing composite index is a *runtime* failure**, not a build failure — and it will only appear once the query runs with the filter combination that needs it.
- **Deleting a document does not delete its subcollections.** They become orphaned and remain billed as stored data.
- **Array `whereArrayContains` is limited to one such clause per query**, and `whereIn`/`whereArrayContainsAny` have a documented cap on the number of values.
- **Attaching a listener again can cost the whole result again.** With the offline copy enabled, that happens when it was disconnected for more than 30 minutes; without it, every time.
- **Firestore has no schema.** A field that is a string on 99% of documents and a number on the rest will break both queries and your deserialization, silently.
- **Rules cannot express "the user may read fields A and B but not C."** Rules gate documents, not fields; split the document if you need field-level access control.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "I validate on the client, so the data is safe." | The client SDK talks to a public API. Only security rules constrain what is actually written. |
| "Offline support means it works like a local database." | It works like a *cache with a mutation queue*. Queries still need indexes; conflicts are last-write-wins. |
| "Firestore scales, so I don't need to think about cost." | Firestore scales on *throughput*. Cost scales with document reads, and a badly shaped listener can be thousands of times more expensive than the same feature done right. |
| "Batches are limited to 500 writes." | The published limits are a request size (18 MiB) and 500 *field transformations per document*. |
| "Denormalization is a hack." | It is the documented design approach. The trade is fan-out writes for cheap reads. |
| "Firestore replaces Room." | It replaces your *backend*. You still frequently want a local relational store for queries Firestore cannot express. |
| "Realtime Database is just the old Firestore." | Different products: RTDB is one JSON tree with lower per-operation latency and bandwidth-based pricing; Firestore has richer queries and operation-based pricing. |

### 8 · ✅❌ Pros & cons
| Aspect | ✅ | ❌ |
|---|---|---|
| Time to first feature | No backend, no API design, no sync protocol | You have adopted a data model you cannot change later without a migration |
| Offline | On by default, with a durable mutation queue | Last-write-wins only; no domain-aware merge |
| Realtime | Listeners are trivial to wire up | Trivial to leave attached and expensive |
| Queries | Guaranteed to scale with result size | No joins, no `LIKE`, limited `OR`; composite indexes are mandatory (Standard edition) |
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

## SQLDelight

🟠 **Depends:** the better choice when SQL is the primary language of your data layer or you are targeting Kotlin Multiplatform with an established codebase; Room is the better default on Android-only.

### 1 · In one line
With SQLDelight you write plain `.sql`-style files, and it generates the Kotlin code that calls them. Room goes the other way: you write Kotlin with SQL inside.

### 2 · The problem it solves
Your query has grown to 40 lines with three joins. In Room it sits inside a Kotlin string in an annotation. In SQLDelight it sits in a file of its own, with highlighting, completion and errors at the right line:

```sql
selectTitles:
SELECT id, title FROM note ORDER BY updated_at DESC LIMIT :limit;
```

During the build this becomes a function `selectTitles(limit)` whose result has an `id` and a `title` of the right types.

It was also made early on for **Kotlin Multiplatform**, where the same data code runs on Android, iOS and the desktop. For years it was the only good choice there, so many such projects use it. Room 3 now covers those platforms too.

### 3 · Example
```sql
-- src/commonMain/sqldelight/com/example/data/Note.sq
-- This file IS the schema. Every statement below is compiled against it.
import com.example.data.SyncState;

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

-- For rows that come from the server. The WHERE at the end protects unsent local edits.
upsertFromServer:
INSERT INTO note(id, title, body, updated_at, sync_state)
VALUES (?, ?, ?, ?, 'SYNCED')
ON CONFLICT(id) DO UPDATE SET
    title = excluded.title,
    body = excluded.body,
    updated_at = excluded.updated_at,
    sync_state = excluded.sync_state
WHERE note.sync_state = 'SYNCED';

deleteIfSynced:
DELETE FROM note WHERE id = ? AND sync_state = 'SYNCED';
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
    delta.deletedIds.forEach { db.noteQueries.deleteIfSynced(it) }
    delta.upserts.forEach { db.noteQueries.upsertFromServer(it.id, it.title, it.body, it.updatedAt) }
}
```
`ON CONFLICT … DO UPDATE` needs SQLite 3.24, and `AndroidSqliteDriver` uses the phone's own SQLite, which is older than that before Android 11 (API 30). With a lower `minSdk`, write an `UPDATE` followed by an `INSERT OR IGNORE` in one transaction.

`asFlow` and `mapToList` come from the separate artifact `app.cash.sqldelight:coroutines-extensions`.

### 4 · Why it was designed this way
Cash App, a payment app, built it because their developers thought in SQL and lost information by describing it with annotations. Three things follow:

- **The SQL is the original.** By default the `CREATE TABLE` in the `.sq` file is the current schema, and `1.sqm`, `2.sqm` and so on are the migrations. A Gradle task checks that the two agree. With `deriveSchemaFromMigrations = true` there are only the migration files and the schema is calculated from them, so the two cannot differ.
- **Every statement is compiled against that schema.** A wrong column is a build error.
- **The generated code talks to a `SqlDriver`.** Another platform means another driver.

### 5 · 🏗️ How it works internally
A Gradle plugin parses each `.sq` file. Table definitions become Kotlin data classes; labelled statements become functions on a generated `Queries` interface. `SELECT` statements return a `Query<T>` with `executeAsList()`, `executeAsOne()`, `executeAsOneOrNull()`, and — with the coroutines extension — `asFlow().mapToList(context)`. Change notification is by **table**, tracked by the driver, so a `Flow` re-runs its query when a statement writes to a table it reads. That is the same granularity trade-off as Room's `InvalidationTracker` (§[Room's `InvalidationTracker`](#rooms-invalidationtracker)) — over-emission is possible and `distinctUntilChanged` is the same remedy.

Column adapters map SQL types to Kotlin types (an `enum`, an `Instant`), declared where the table is defined. A query that selects only some columns gets a type of its own. Drivers exist for Android (`AndroidSqliteDriver`), the desktop (JDBC), Apple platforms and the web. The current version is 2.4.1 (October 2026).

**Room on several platforms.** Room 3 runs on Android, iOS, desktop and web through the `SQLiteDriver` interface, so "SQLDelight is the only choice for Kotlin Multiplatform" is no longer true. For a team that already knows Room, that settles the question.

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
| Schema definition | `CREATE TABLE` in `.sq` files, checked against or derived from the migrations | `@Entity` classes; schema JSON exported for verification |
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
- `AndroidSqliteDriver` uses Android's own SQLite, so the Database Inspector works (API 26+). The file can also be copied with `adb` and opened with any SQLite tool.
- Use `EXPLAIN QUERY PLAN` on the SQL directly, since the SQL is already written out in full.

### 11 · 📚 References
- SQLDelight documentation: <https://sqldelight.github.io/sqldelight/> · Release notes: <https://github.com/sqldelight/sqldelight/blob/master/CHANGELOG.md>
- Room in Kotlin Multiplatform: <https://developer.android.com/kotlin/multiplatform/room> · `androidx.sqlite` in KMP: <https://developer.android.com/kotlin/multiplatform/sqlite>
- Modernizing Room (the 3.0 direction): <https://developer.android.com/blog/posts/modernizing-the-room>
- SQLite `UPSERT`: <https://www.sqlite.org/lang_upsert.html> · Query planner: <https://www.sqlite.org/queryplanner.html>

---

## Precise definitions

Exact wording for reviews and interviews. Most of these terms were introduced earlier.

**Source of truth.** The one copy whose value counts for a piece of data. All others can be thrown away without asking anyone. An offline-first app has a *local* one for what the screen shows and a *remote* one for what is finally valid, so say which is which for each field and not for the app as a whole.

**Cache.** A copy kept only to save time or money. Losing it makes the app slower and loses nothing. A table called "cache" that holds the only copy of an unsent draft is not a cache; it is a source of truth without a backup plan.

**Durable.** The write survives the end of the process and, once it has been flushed to storage, a power failure. `SharedPreferences.apply()` makes a change *visible* at once and durable at some later time.

**Ephemeral.** Expected to disappear: memory when the process ends, `cacheDir` whenever the system needs space, even while your app is running.

**Atomic.** Others see the old state or the new one, never something in between. DataStore gets this for a *file* by renaming, SQLite for a *transaction* with its journal or write-ahead log.

**Transaction.** Several operations that succeed or fail together, *and* that others cannot see half-finished.

**Batch.** Several operations sent together for speed. Whether they also succeed or fail together depends on the API. A Firestore `WriteBatch` is atomic; an HTTP request with 100 rows usually is not.

**Idempotent.** Doing it again has the same effect as doing it once. It makes retries safe, and it has to be designed in, usually with an id made before the first attempt.

**Corruption.** The bytes are there but cannot be read or break a rule of the format. It needs its own handling, apart from "missing" and "wrong key". DataStore reports `CorruptionException`, SQLite `SQLITE_CORRUPT`. SQLCipher with a wrong password looks like corruption and is not.

**Table-granular invalidation.** The signal says "table X changed", not "row 42 changed". It is why a `Flow` from Room can emit although nothing you selected is different.

---

## 🧩 Design patterns in play

If you know the classic design patterns, this list connects them to this chapter; if not, skip it. Several popular labels are wrong. Tags: ✅ fits exactly · 🟡 fits roughly · 🟠 often named differently.

The pattern names link to the companion guide: [creational](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md), [structural](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md), [behavioral](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) and [architectural](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md) patterns.

**Room `@Dao` interface + generated `*_Impl`: ✅ Data Access Object.** You declare intent; KSP writes the statement binding and result reading. The interface is the seam that lets tests substitute a fake without touching SQL. *Participants:* client = repository; boundary = your `@Dao` interface; concrete DAO = generated `*_Impl`; `RoomDatabase` owns and wires the instances. *Note:* but not GoF — DAO is from the J2EE/PoEAA catalogue, not Design Patterns.

**Generated insertion/query adapters: ✅ [Data Mapper](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md).** The entity has no knowledge of SQL and the SQL has no knowledge of Kotlin types. The generated code is the only thing that knows both. *Participants:* mapper = generated adapter; data source = SQLite statement/result; in-memory object = `@Entity`.

**`InvalidationTracker`: 🟡 [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer).** Registration and notification are textbook Observer. What is *not* textbook: the subject cannot say which rows changed, so every observer of a table is notified for every write to it. Over-emission is inherent, not a bug. *Participants:* subject = `InvalidationTracker`; observers = `Flow`/`LiveData`/`PagingSource` query observers; signal = a set of invalidated **table ids**; transport = temp triggers + `room_table_modification_log`. *Note:* table-granular, trigger-backed.

**`RoomDatabase.Builder`: ✅ [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder).** Many optional parameters (migrations, callbacks, journal mode, executors, driver), validation at `build()`, immutable result. The canonical case. *Participants:* builder + immutable product.

**`Migration` objects / `AutoMigrationSpec`: ✅ [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command).** Each migration is a reified, stored, replayable action. Room composes a *path* of commands from the installed version to the current one — which is exactly why an untested intermediate step breaks only for upgrading users. *Participants:* command = a `Migration` with `startVersion`/`endVersion`; invoker = the open helper on version mismatch; receiver = the database connection.

**`openHelperFactory` (2.x) / `SQLiteDriver` (3.x): ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy).** The whole storage engine is a swappable policy behind one interface. That single seam is what makes encryption-at-rest and multiplatform possible without changing any DAO. *Participants:* context = `RoomDatabase`; strategy = the factory/driver; concrete = framework SQLite, bundled SQLite, SQLCipher.

**`@TypeConverter` / `@ColumnTypeConverter`: 🟠 registered mapping function.** Adapter adapts an *interface* so an existing object fits a client that expects another type. A `@TypeConverter` implements no interface and adapts no object — it is a value-conversion function the code generator looks up by type. Calling it Adapter obscures the real constraint: conversion is by **type**, so two different meanings sharing one type collide. *Participants:* a static-ish function pair registered on the database. *Note:* not the GoF Adapter.

**DataStore `Serializer<T>`: ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy).** Byte encoding is fully delegated. This is why encryption composes so cleanly: a `Serializer` that wraps another `Serializer` is also a **[Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator)**. *Participants:* context = `DataStore<T>`; strategy = `Serializer<T>`; concrete = protobuf, kotlinx-serialization, an encrypting decorator.

**DataStore `CorruptionHandler`: ✅ Strategy.** Recovery policy is injected rather than hard-coded, so "reset to defaults" and "re-fetch from server" are the same code with a different object. *Participants:* context = the read path; strategy = `ReplaceFileCorruptionHandler` or your own.

**`DataMigration<T>` / `SharedPreferencesMigration`: 🟡 [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command).** Command-shaped, but it also carries a `shouldMigrate` predicate, so it is a guarded command rather than a plain one. *Participants:* invoker = DataStore's first-access initialisation; command = `DataMigration`; receiver = old storage + current data.

**`SharedPreferences.Editor`: 🟠 command buffer.** It looks like Builder because it chains — but Builder *constructs a new product*. `Editor` accumulates mutations and applies them to **pre-existing external state**. That difference is the whole reason `apply()` has durability semantics and a `build()` never does. *Participants:* client = caller; buffer = `EditorImpl`'s pending-change map; receiver = `SharedPreferencesImpl`'s in-memory map + file. *Note:* explicitly not Builder.

**`FileProvider`: ✅ [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) (protection proxy).** The canonical protection proxy: same conceptual operation (read these bytes), interposed authorisation, and the client never learns the real path. *Participants:* proxy = `FileProvider`; real subject = a private `File`; client = the receiving app; access control = a URI grant with flags and a lifetime.

**Paging `RemoteMediator`: 🟠 Strategy.** GoF Mediator exists so *colleagues that would otherwise reference each other* talk through a hub. Here the API and the DAO never knew about each other, and the `Pager` **calls into** the mediator at boundary conditions — a pluggable load policy. Reading it as Strategy predicts the API correctly (one method, a result enum, no colleague registration); reading it as Mediator does not. *Participants:* context = the `Pager`'s fetcher; strategy = your `RemoteMediator`; the `PagingSource` is unaware it exists. *Note:* named "Mediator", but the participants are Strategy's.

**`PagingSource` + generations: 🟡 [Iterator](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#iterator).** A cursor over a collection too large to materialise, with keys as the position. Unlike a GoF Iterator it is bidirectional, asynchronous, and explicitly invalidatable — `LoadResult.Invalid` has no counterpart in the classic pattern. *Participants:* `load(LoadParams) → LoadResult` with `prevKey`/`nextKey`.

**Repository over Room / DataStore / cloud: ✅ [Repository](https://github.com/sachin2dehury/android-design-patterns/blob/main/06-architectural-patterns.md).** Presents domain operations, hides which store answered. In offline-first this is also where "the database is the single source of truth" is *enforced*, not merely intended. *Participants:* client = ViewModel/use case; repository = the boundary; sources = DAO, DataStore, API, `WorkManager`.

**Firestore `addSnapshotListener`: ✅ Observer.** Textbook, including the classic hazard: the subject holds the observer until you unregister, so a forgotten `remove()` leaks memory *and* money. *Participants:* subject = a query or document; observer = the callback; subscription handle = `ListenerRegistration`.

**Sync `WorkRequest`: ✅ Command.** The command outlives the process because it is **data in a database**, not a closure on a heap. That is how sync survives the end of the process and a reboot. After the user force-stops the app, Android runs none of its jobs until it is opened again; then WorkManager schedules them anew. *Participants:* command = a serialised `WorkRequest`; store = WorkManager's own Room database; invoker = the scheduler; receiver = your `Worker`.

**Room `@DatabaseView`: 🟡 [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) over a query.** It simplifies a complex subsystem behind one name, which is Facade-shaped, but it is a *data* facade rather than an object one, and it adds no behaviour. *Participants:* a named, reusable projection that DAOs select from.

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

🧠 **Structural insight:** every durable mechanism here is the same idea at a different scale — **write the change somewhere that survives the process, then let an owner drain and observe it**. DataStore writes to a temp file and renames; SQLite writes to a WAL and checkpoints; WorkManager writes the job to its own database; the sync writes a `PENDING` row before it touches the network. In each case the atomic step is a single filesystem or database operation, and everything else — retry, observation, rollback — is built on the fact that *that one step either happened or did not*.

---

## 🎤 Senior-level questions

For your second visit. Answer aloud before you read on.

1. **Why was DataStore designed around `Flow` and `updateData` rather than synchronous getters and an `Editor`?**

   Two distinct failures in `SharedPreferences` drove both halves. `getX()` made disk I/O look like a map read, so the first access on the main thread blocked on parsing the whole file, and `apply()` looked async but still blocked at lifecycle transitions via `QueuedWork.waitToFinish()`. Exposing `data: Flow<T>` makes the asynchrony visible in the type, so it cannot be called incorrectly. Separately, two `Editor` instances doing read-modify-write lose updates because neither sees the other's change; `updateData` takes a *transform*, serialises transforms per file, and therefore composes correctly under concurrency. The honest caveat is that DataStore is still a whole-file store — it is a better `SharedPreferences`, not a small database.

2. **Diagnose: users report ANRs when leaving a screen whose only storage work is a preference write with `apply()`.**

   Look for `QueuedWork.waitToFinish` and `SharedPreferencesImpl$EditorImpl` in the ANR trace. `apply()` updates the in-memory map, returns immediately, and hands the disk write to `QueuedWork` — but `ActivityThread` **waits for that queue to drain** when an Activity stops and when a Service is started or stopped, on the main thread. If the file is large, storage is slow, or many writes are pending, that wait becomes the ANR. Confirm with StrictMode's disk-write detection and a Perfetto trace across the transition; fix by moving to DataStore, and in the interim by shrinking the file and batching writes into a single `Editor`.

3. **Why does Room invalidate `Flow` queries at table granularity instead of row granularity?**

   Because of what SQLite can tell it cheaply and portably. Room creates temp `AFTER INSERT/UPDATE/DELETE` triggers per observed table that set an `invalidated` flag in a temp log table; a refresh reads the flagged table ids and notifies observers. Row-level precision would require Room to analyse arbitrary user SQL, determine which rows each query depends on, and re-evaluate those predicates for every write — an analysis SQLite does not offer and Room could not do correctly for `@RawQuery`. The consequence you must design for is over-emission: any write to an observed table re-runs every query on it. Mitigate with narrower queries, projections instead of `SELECT *`, `distinctUntilChanged` on a value-equal type, and stable keys so the UI diffs cheaply.

4. **Diagnose: a migration works on every fresh install and in QA, but crashes for users upgrading from version 4 to version 9.**

   Fresh installs never run migrations — `onCreate` builds the current schema directly, so the entire migration path is untested by that route. Upgrading users execute the *chain* 4→5→…→9, and any single missing or wrong step fails. Common causes: a `Migration` object that was written but never added to `addMigrations`; a step that builds a table without an index, foreign key or `NOT NULL` that the final schema expects, which Room's check after the migration catches; or hand-written SQL such as `DROP COLUMN` that works in the SQLite of the test phone and not in the older one of the user's. The prevention is structural, not diagnostic: export schema JSON via `room.schemaLocation`, **commit it to VCS**, and run `MigrationTestHelper` tests from every version you have ever shipped.

5. **Why is `@Relation` not a free object-graph loader — and what does `@Transaction` actually prevent?**

   Room implements a one-to-many `@Relation` as a *separate* query for the children, keyed by the collected parent keys — so the common case is two queries, not N+1. Beyond 999 parents Room adds one child query per further 999, and each nested relation adds another round, but it never becomes one query per parent. `@Transaction` matters because those queries are separate statements: without it, a write between the parent query and the child query yields an object graph that never existed in the database — parents from before the write, children from after. Room warns about this at compile time, and the warning is not advisory.

6. **Explain thread-safe, atomic, and durable using DataStore and SQLite as the examples.**

   *Thread-safe* means concurrent callers cannot corrupt internal state: DataStore serialises transforms per file; Room routes work through its executors and SQLite's own locking. *Atomic* means observers see all-or-nothing: DataStore writes a temp file and **renames** it over the target, and rename is atomic on POSIX filesystems; SQLite gives the same guarantee for a transaction via its journal or WAL. *Durable* means the data survives process or device failure after commit — which requires the write to have reached stable storage, not just the page cache. The instructive contrast is `SharedPreferences.apply()`: it gives you immediate *visibility* in memory with no durability guarantee at the moment it returns, and that gap is precisely where its ANR behaviour lives.

7. **Diagnose: a `Flow<List<Message>>` re-emits and recomposes an entire screen whenever any unrelated message changes.**

   This is table-granular invalidation behaving exactly as designed (see above), so the fix is never "make Room smarter". Narrow the query so fewer writes are relevant; project only the columns the UI uses, so the emitted type is small and value-equal; add `distinctUntilChanged` so an identical result set does not propagate; give the list stable keys so recomposition is scoped to changed rows. If a single table genuinely mixes unrelated domains that are written at different rates, splitting the table is the structural fix. Confirm the diagnosis first by logging the emissions, or the queries with `setQueryCallback` in Room 2.x: if the same query runs on every background sync, that is the mechanism.

8. **Diagnose: after a device restore, reading encrypted preferences throws an unrecoverable crypto exception on first launch.**

   The ciphertext was backed up; the Android Keystore key that wrapped the data key was not — Keystore keys are device- and security-state-bound and never leave the device. The restored app therefore has data it can never decrypt, and every launch fails identically. There are exactly three correct designs: exclude the ciphertext from **both** `<cloud-backup>` and `<device-transfer>` in `dataExtractionRules`, store it in `noBackupFilesDir`, or make the value server-recoverable so a failed decrypt simply triggers re-authentication. Whichever you choose, the decrypt failure must be a handled, non-fatal path — routed through a `CorruptionHandler` if you are using DataStore — not an exception that escapes.

9. **Why is `SharedPreferences` multi-process mode broken rather than merely discouraged?**

   `MODE_MULTI_PROCESS` predates the current implementation and only ever caused a **re-read of the file on `getSharedPreferences()`**; it provided no locking, no change notification across processes, and no protection against two processes writing concurrently. Since each process caches the whole file in its own memory, last-writer-wins silently discards the other process's changes, and listeners never fire across the boundary. It is deprecated for that reason. The correct multi-process answers are `MultiProcessDataStoreFactory`, or one process that owns the data and offers it through a `ContentProvider` or another form of IPC. A provider's methods may be called by several threads at once, so it still has to make its changes atomic itself.

10. **When would you choose SQLDelight over Room today, and what changed recently?**

   Choose SQLDelight when SQL is the primary language of your data layer — complex analytical queries, a schema owned by a backend team, or a team that would rather read `.sq` files than annotated entities — or when you already have a KMP codebase on it. What changed is that **Room 3.0 is now the official Kotlin Multiplatform path**, built on the `androidx.sqlite` `SQLiteDriver` abstraction with Kotlin-only, KSP-only, coroutines-first generation. So "SQLDelight is the only KMP option" is no longer a valid argument. For Android-first apps the decision now turns almost entirely on tooling and relation ergonomics, where Room still leads.

11. **Why is Firestore denormalization the intended design rather than a smell?**

   Firestore guarantees that query cost scales with the size of the *result*, not the collection — which is only possible if every query is served from an index, which in turn is why there are no joins, no `LIKE`, and no arbitrary `OR`. Given that, assembling a screen from normalised documents means many reads, and reads are what you are billed for. Duplicating a thread summary or a denormalised counter turns a screen into one read. The cost you accept is write amplification and the consistency work to keep copies correct — usually a Cloud Function, so the fan-out is server-authoritative rather than trusted to clients.

12. **Diagnose: a `WorkManager`-driven sync submitted the same purchase twice after a retry.**

   The operation was not idempotent, and `WorkManager` did exactly what it promises: it retried after a failure it could not distinguish from a transient one. The classic sequence is that the server processed the request, the response was lost, the worker returned `Result.retry()`, and the second attempt created a second purchase. The fix is an **idempotency key** generated and persisted locally *before* the first attempt — the same client UUID that identifies the local row — sent on every attempt, with the server returning the original result for a repeat key. Without server-side support, retries of side-effecting operations are unsafe and no client-side change makes them safe.

13. **Why does `cachedIn` exist, and what breaks without it?**

   `PagingData` is a stream of page *events* — inserts, drops, state changes — belonging to one generation of loaded pages. That is what allows far-away pages to be dropped from memory, and it is also why the stream cannot meaningfully be replayed: collecting a delta stream twice is not defined. Without `cachedIn`, a second collection (which every configuration change causes) starts loading from the first page again, and handing the same `PagingData` instance to a second collector throws an `IllegalStateException`. `cachedIn(viewModelScope)` multicasts events into a scope-bound cache, so rotation re-reads the cache instead of re-fetching page one. It also creates a rule people miss: transformations *before* `cachedIn` run once per generation, transformations *after* it run per collector.

14. **What does application-level encryption actually buy you on a device that already has File-Based Encryption?**

   Less than most teams assume, and it is worth being precise. On current phones app-private storage is Credential Encrypted with a key that depends on the screen lock, so in a phone that is switched off, or not yet unlocked since its last start, your files are unreadable. After the first unlock the key stays in memory, so a merely locked phone is less well protected. App-level crypto adds four specific things: protection against **backup and device-transfer exfiltration**, **binding a value to user authentication** via `setUserAuthenticationRequired` so it is unreadable until the user re-authenticates, defence against a **rooted device or a legitimate backup agent** reading your files, and a **compliance artefact** where policy demands application-layer encryption. It buys nothing against a compromised running process, because the plaintext is in your heap by definition. And `androidx.security:security-crypto` is deprecated, so use Tink with the Keystore, most simply through DataStore's `datastore-tink`.

15. **Why does WAL mode help, and when does it not?**

   The rollback journal writes original pages elsewhere and changes the database file in place, so readers are shut out while that happens, at the latest during the commit. WAL inverts this: writers append to a separate write-ahead log, and each reader sees the last commit from before it started, taken from the main file and the log together, so **readers and one writer proceed concurrently**. That is why Room enables it by default on supported configurations. What it does not change is that SQLite still allows only **one writer at a time** — WAL removes reader/writer contention, not writer/writer contention. It also introduces `-wal` and `-shm` sidecar files (so copying just the `.db` can lose committed data) and a checkpointing cost that can grow if long-lived readers prevent the WAL from being truncated.

---

## ✅ Best practices checklist

**Choosing and configuring storage**
- [ ] 🔴 **Hard rule:** Use DataStore, not `SharedPreferences`, for every new app-owned setting — and in surviving `SharedPreferences` code, never call `commit()` on the main thread or let the *first* access to a large file happen there.
- [ ] 🔴 **Hard rule:** Keep exactly one `DataStore` instance per file per process; never mix `SingleProcessDataStore` and `MultiProcessDataStore` on one file; never use `MODE_MULTI_PROCESS`.
- [ ] 🔴 **Hard rule:** Give every typed DataStore a `CorruptionHandler`. Without one, a damaged file makes every read and write fail until the user clears the app's data.
- [ ] 🟠 **Judgement call:** Anything you need to *query*, *sort*, *join*, or *paginate* belongs in Room however small it looks today; use Proto DataStore when type evolution matters and Preferences DataStore for a handful of independent flags.

**Room correctness**
- [ ] 🔴 **Hard rule:** Export schema JSON with `room.schemaLocation`, **commit it to version control**, and test every migration with `MigrationTestHelper` from every version you have ever shipped — fresh installs never exercise migrations.
- [ ] 🔴 **Hard rule:** Treat `fallbackToDestructiveMigration()` 🔺 as *deleting user data*; acceptable only for a genuinely disposable cache, and only as a recorded decision.
- [ ] 🔴 **Hard rule:** Put `@Transaction` on every DAO method that has an `@Relation` or issues more than one statement.
- [ ] 🔴 **Hard rule:** Never ship `allowMainThreadQueries()` 🔴 (Room 2.x).
- [ ] 🔴 **Hard rule:** No network calls inside a database transaction; every other writer waits for them.
- [ ] 🟠 **Judgement call:** Prefer `@Upsert` over `@Insert(onConflict = REPLACE)` — `REPLACE` is DELETE-then-INSERT, so it fires `ON DELETE CASCADE` and destroys child rows. Use auto-migrations for purely structural change and hand-written `Migration` objects the moment data must be transformed.

**Room performance**
- [ ] 🔴 **Hard rule:** Index every foreign-key child column and every column used in a hot `WHERE`, `JOIN`, or `ORDER BY`.
- [ ] 🔴 **Hard rule:** Batch bulk writes into a single transaction — per-row transactions are the most common cause of a slow sync.
- [ ] 🔴 **Hard rule:** Store large files on disk and keep only the path, URI, or metadata in the database.
- [ ] 🟠 **Judgement call:** Verify index usage with `EXPLAIN QUERY PLAN` instead of assuming, project the columns you need rather than `SELECT *` (especially with `BLOB` columns), and add `distinctUntilChanged` to `Flow` queries with expensive consumers — invalidation is table-granular and will over-emit.

**Files, backup, and encryption**
- [ ] 🔴 **Hard rule:** Never hand a `file://` URI to another app — use `FileProvider` with an explicit, time-limited URI grant.
- [ ] 🔴 **Hard rule:** Exclude non-recoverable ciphertext from **both** `<cloud-backup>` and `<device-transfer>` (or put it in `noBackupFilesDir`), and handle Keystore key invalidation as a designed recovery path rather than an uncaught exception.
- [ ] 🔴 **Hard rule:** Start no new work on `androidx.security:security-crypto` — every API in it is deprecated. Use `datastore-tink`, or Tink with the Android Keystore directly.
- [ ] 🔴 **Hard rule:** Do not request `MANAGE_EXTERNAL_STORAGE` 🔺 unless your app's Play-policy-qualifying core purpose requires it.
- [ ] 🟢 Let users attach pictures through the photo picker, which needs no permission.
- [ ] 🟠 **Judgement call:** Treat anything in `cacheDir` as data the OS may delete between two lines of your code; persist the SAF grants you will reuse and release the ones you will not.

**Sync and cloud**
- [ ] 🔴 **Hard rule:** Make every sync operation idempotent with a client-generated key persisted *before* the first attempt — `WorkManager` will retry, and duplicate side effects are on you.
- [ ] 🔴 **Hard rule:** Never let a pull overwrite rows with unsynced local edits, and mark a row as synced only if it has not been edited since it was sent.
- [ ] 🔴 **Hard rule:** Represent deletes as tombstones. Without them, deleted rows live on the client forever.
- [ ] 🔴 **Hard rule:** Treat Firestore security rules as the authorization layer, test them in the Local Emulator Suite, and never ship the open test rules.
- [ ] 🔴 **Hard rule:** Remove every Firestore snapshot listener when its scope ends — a forgotten listener leaks memory and money simultaneously.
- [ ] 🟠 **Judgement call:** Record the conflict policy (LWW, versioning, or server-authoritative) as a written product decision, and order sync on server time or a server-assigned version — never on the client clock.
- [ ] 🟠 **Judgement call:** Use Paging 3 only for genuinely large or unbounded lists. Convert items first, then call `cachedIn(viewModelScope)`, then expose the flow.

**Observability**
- [ ] 🔴 **Hard rule:** Run StrictMode with disk-read and disk-write detection in debug builds over the paths that execute during startup, navigation, and lifecycle transitions — and surface sync status (last success time, pending outbox count, last failure reason) in debug or support tooling, with an alert on the age of the last successful sync.

---

## Where you are now

You can take a piece of data and say who owns it, how long it must live, how it is searched, and what happens if two writers or a crash get in the way. That decides between DataStore, Room, files and the shared collections, and the rest is detail you can look up here.

Return to *Room migrations* before the first release that changes a table, to *Encrypted storage* before you store a login, and to *Paging 3* when a list grows past a few hundred items.

One half of offline-first was only sketched: how the request reaches the server, what can go wrong on the way, and how the reply becomes a Kotlin object. That is chapter 12. Chapter 13 then shows how to schedule the sync so that it really runs.

**Previous:** [← 10 · Dependency Injection at Scale](10-dependency-injection.md) · **Index:** [README](README.md) · **Next:** [12 · Networking, Serialization & Images →](12-networking-serialization-images.md)
