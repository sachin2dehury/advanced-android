# 18 · Security & Privacy

> Security on Android is not a library you add — it is the **shape of the operating system**. A Linux UID per app, an SELinux domain per process, a caller identity stamped on every Binder transaction, a permission model that the user can revoke mid-session, hardware-backed keys, and a store policy that audits what you declare. This chapter walks that stack from the kernel boundary up to Play Data safety, and then catalogues the attacks that actually land on real apps.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) · [Security model](#the-android-security-model) · [Protection levels](#permission-protection-levels) · [Runtime permissions](#runtime-permissions) · [Permission lifecycle](#permission-lifecycle--special-access) · [Package visibility](#package-visibility-filtering) · [Location](#location-precision-background-and-the-fused-provider) · [Camera & mic](#camera-microphone--privacy-indicators) · [Data at rest](#data-at-rest-storage-scopes-and-backup) · [Keystore](#android-keystore) · [Encrypted storage libraries](#encrypted-storage-libraries) · [Data in transit](#data-in-transit-tls-and-network-security-config) · [Vulnerability catalogue](#the-vulnerability-catalogue) · [Secrets in the APK](#secrets-in-the-apk) · [Anti-tamper & integrity](#anti-tamper--integrity) · [Privacy & compliance](#privacy--compliance) · [Testing & tooling](#security-testing--tooling) · [Precise definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Best practices](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Think of Android's security architecture like a **high-security apartment tower**:
> - **Linux UID + SELinux Sandbox** is **your apartment's steel door and keycard floor lock** — every app lives in its own locked unit (`/data/user/0/<pkg>`) assigned at move-in (install time). Even if a burglar breaks a window inside Apartment 10123, the building's physical walls (kernel DAC + SELinux MAC) stop them from walking into Apartment 10124 before any building receptionist (Android framework) is even awake.
> - **Binder Identity + Permissions** are **the intercom and visitor pass system** — apps cannot reach into each other's rooms; they must call through the lobby intercom (`Binder`), which automatically displays the caller's real apartment number (`Binder.getCallingUid()`) on a tamper-proof screen and checks whether the resident granted a pass (`Runtime Permissions` + `AppOps`).
> - **Android Keystore (TEE / StrongBox)** is **a bank vault with a mechanical glovebox** — you never take the gold master key out of the vault into your apartment. Instead, you slide your locked envelope through a slot (`Cipher.doFinal`), a guard inside the armoured vault checks your fingerprint receipt (`HardwareAuthToken`), unlocks the envelope inside the vault, and slides only the opened letter back to you.
> - **Play Integrity & Server Verification** are **armoured-car background checks** — because an attacker who owns the physical building can saw through their own apartment door (root/Frida), your backend server never trusts a note written by the tenant ("I promise I'm not rooted"); it demands a cryptographically signed inspection certificate straight from the building authority (Google Play Integrity API).

Use this 5-row compass to route any Android security or privacy decision:

| Security question you are facing | Right mechanism to reach for | Fatal mistake to avoid |
|---|---|---|
| **"How do I encrypt tokens or sensitive local files at rest?"** | **Android Keystore (`AES/GCM/NoPadding`) + Tink / DataStore** in `noBackupFilesDir` (and excluded in `data_extraction_rules.xml`) | Hardcoding keys in Kotlin/C++, or using deprecated `EncryptedSharedPreferences` (`androidx.security:security-crypto`) for new work. |
| **"How do I ask for Camera / Location without trapping the user?"** | **`ActivityResultContracts.RequestPermission`** + persisted `"has_requested"` flag + graceful degraded UI (e.g., Photo Picker or Coarse Location) | Assuming `shouldShowRequestPermissionRationale() == false` means "never asked" (it also returns `false` when permanently denied!). |
| **"How do I expose an Activity, Service, or BroadcastReceiver safely?"** | Default `android:exported="false"`; if exported, verify caller via `signature` permission / `Binder.getCallingUid()`, use `FLAG_IMMUTABLE` on `PendingIntent`s, and allowlist deep-link targets | Trusting `Intent` extras from untrusted callers or forwarding an unvalidated `Intent` extra to `startActivity()` (Intent Redirection). |
| **"Where do I store a third-party secret API key?"** | **On your backend server**, accessed via short-lived per-user tokens | Putting real secrets in `BuildConfig`, `local.properties`, NDK `.so` strings, or XOR byte arrays — `apktool` and `strings` extract all of them in minutes. |
| **"How do I protect network traffic from MITM proxies?"** | **HTTPS (`TLS 1.3`) + strict `network_security_config.xml`** (`cleartextTrafficPermitted="false"`, user CAs trusted only in `<debug-overrides>`) | Shipping certificate pins without a backup pin, expiration date, and rotation runbook (which bricks every installed app when a cert rotates early). |

| Honesty tag | Meaning in this chapter |
|---|---|
| ✅ Canonical | Documented on developer.android.com or source.android.com. |
| 🟡 Approximate | OEM-, hardware- or module-dependent, or a policy that moves. Verify on your fleet. |
| 🔵 Historical | `adb backup`, `signatureOrSystem`, `onRequestPermissionsResult`, SafetyNet. |
| 🔴 Anti-pattern | `sharedUserId`, mutable `PendingIntent`, `addJavascriptInterface` to remote content, secrets in the APK. |
| 🟢 Do this · 🟠 Depends · 🔺 Rarely correct | Recommendation strength. |

Four constraints explain nearly every decision below. Keep them in view:

| Constraint | Mechanism it forced |
|---|---|
| Every app is mutually untrusted, on one user account | per-app UID, SELinux MLS categories, per-transaction Binder identity, package visibility filtering |
| The user cannot audit code, only outcomes | runtime permissions, AppOps, privacy indicators, one-time grants, auto-reset, Privacy Dashboard |
| The client device is attacker-controlled | non-exportable Keystore keys, server-verified Play Integrity, "no secrets in the APK" |
| Compatibility cannot break a decade of apps | `targetSdk`-gated behaviour changes instead of hard removals; `exported`, `FLAG_IMMUTABLE` and `RECEIVER_EXPORTED` became mandatory only at specific target levels |

> Adjacent chapters: process/Zygote/Binder/SELinux mechanics live in [19 · Platform Internals](19-platform-internals.md); tokens, biometrics and Credential Manager live in [23 · Authentication & Identity](23-authentication-and-identity.md); CameraX in [21 · Library Ecosystem](21-library-ecosystem.md); R8 and signing configuration in [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).

---

## The Android security model

🟢 **Do this:** when you say "app A cannot read app B's data", say *why* — it is a kernel decision made before a single line of framework code runs.

### 1 · In one line
Each installed app gets a distinct Linux **UID** and runs in its own **SELinux** domain, so isolation is enforced by the kernel through discretionary access control (**DAC**, file ownership) plus mandatory access control (**MAC**, SELinux labels) — the framework's permission system is a *second*, separate layer on top.

### 2 · The problem it solves
Every pre-Android mobile platform tried to contain untrusted code with a language-level or signature-level mechanism, and every one of them leaked. J2ME MIDlets were confined by a bytecode verifier plus a signing tier; Symbian used capability-signed binaries; the desktop JVM used `SecurityManager`, a stack-walking permission interpreter so complex that it was eventually deprecated for removal in JDK 17. All of them share one flaw: the confinement is implemented *by the same runtime the attacker is running inside*. One verifier bug, one reflection hole, one native library and the boundary is gone. Android needed a boundary that survives a framework bug, a JNI call, and an app compiled against an eight-year-old SDK.

### 3 · Why it was designed this way
The trade-off is **reuse an existing enforcement point instead of inventing one**. Linux already had a per-process credential model with kernel-side file checks that cost nothing at runtime — so Android spends one UID per app rather than writing a security interpreter. The cost is that *sharing must become explicit*: two apps cannot simply agree on a directory, they must go through Binder, a `ContentProvider`, or a URI grant. The second design decision came later: DAC alone gives root total authority, and vendor daemons run as root. SELinux MAC (permissive in Android 4.3, fully enforcing for all domains in 5.0) closed that by labelling every process and file, so even `init` needs an explicit allow rule.

### 4 · 🏗️ How it works internally

| Layer | Enforcer | What it actually decides |
|---|---|---|
| Linux UID/GID | Kernel DAC | Ownership of `/data/user/<userId>/<package>`; a `open()` from another UID fails with `EACCES` in the syscall |
| SELinux | Kernel MAC (`avc`) | Domain `untrusted_app` + per-app MLS categories; blocks even a root-owned or mislabelled path |
| seccomp-bpf | Kernel | App processes get a reduced syscall table installed by Zygote at fork time |
| Binder | Binder driver + framework | Stamps sender euid/pid on every transaction; `Binder.getCallingUid()` is not forgeable by the caller |
| PackageManagerService | `system_server` | Declared permissions, protection levels, grant state, signature comparison |
| AppOps | `system_server` | A *second*, per-UID, per-operation mode checked at use time |
| Verified Boot (AVB) | Bootloader + dm-verity | System/vendor partitions are hash-verified before Android starts; rollback protection blocks downgrade to a patched-out image |
| APK signing | `installd` / PackageManager | v2 block-level integrity (7.0), v3 rotation lineage (9), v3.1 SDK-targeted rotation (13), v4 incremental-install stream (11) |

The UID arithmetic matters when you read a bug report: an app UID is `userId * 100000 + appId`, with third-party `appId`s allocated from 10000 upward. `10123` therefore means *appId 123 on user 0*; `1010123` means the same app in work profile user 10 — a different UID, a different data directory, a different set of grants.

Walk the canonical denial end to end. App A (UID 10123) calls `File("/data/user/0/com.example.b/files/session.json").readText()`:

1. Kotlin → `FileInputStream` → libc `open()` → `openat` syscall. Nothing Android-specific has happened yet.
2. The kernel resolves the path. `/data/user/0/com.example.b` is owned by UID 10124 with mode `0700`. The DAC check fails; the syscall returns `EACCES`. **The framework was never consulted.**
3. Suppose the directory were world-readable (which `MODE_WORLD_READABLE` used to allow, and which throws `SecurityException` since API 24 🔵). The file is labelled `u:object_r:app_data_file:s0:c124,c0,c512,c768`; App A runs as `u:r:untrusted_app:s0:c123,c0,c512,c768`. The MLS categories do not dominate, so the SELinux `avc` denies the read and logs `avc: denied { read } ... scontext=u:r:untrusted_app`.
4. Only when App A instead sends an `Intent` or binds a service does framework policy engage: the Binder driver stamps UID 10123 on the transaction, and the target's `system_server` service calls `checkPermission(perm, pid, uid)` against the PackageManagerService grant table, then `AppOpsManager.noteOp()` for the operation mode.

```mermaid
flowchart TB
    boot["Verified Boot / AVB + dm-verity"] --> init["init"]
    init --> z["Zygote (preloaded ART + framework)"]
    init --> ss["system_server<br/>policy decision point"]
    z -->|"fork → setuid + seccomp + SELinux context"| a["App A · UID 10123<br/>untrusted_app:s0:c123,…"]
    z --> b["App B · UID 10124<br/>untrusted_app:s0:c124,…"]
    a -. "open() → EACCES (DAC), avc denied (MAC)" .-> bd["/data/user/0/com.example.b/"]
    a -->|"Binder txn carries euid/pid"| ss
    ss --> pm["PackageManagerService<br/>permissions + signatures"]
    ss --> ops["AppOpsManager<br/>per-op runtime mode"]
```

### 5 · Example
```kotlin
// Everything here is decided by the kernel or PackageManagerService.
// Nothing your app declares at runtime can change it.
fun describeSandbox(context: Context): String {
    val uid = Process.myUid()          // e.g. 10123
    val userId = uid / 100_000         // 0 = primary user, 10+ = work profile / secondary
    val appId = uid % 100_000          // stable per package on this device
    return "uid=$uid user=$userId appId=$appId dataDir=${context.dataDir}"
}

// The ONLY trustworthy statement about who is calling an exported component.
// Extras are attacker-controlled; the Binder driver stamps the UID.
class CompanionSyncService : Service() {

    private val binder = object : Binder() {
        override fun onTransact(code: Int, data: Parcel, reply: Parcel?, flags: Int): Boolean {
            val callerUid = Binder.getCallingUid()
            if (!isSignedByUs(callerUid)) {
                throw SecurityException("uid=$callerUid is not part of our signing lineage")
            }
            return super.onTransact(code, data, reply, flags)
        }
    }

    override fun onBind(intent: Intent): IBinder = binder

    private fun isSignedByUs(uid: Int): Boolean =
        packageManager.getPackagesForUid(uid).orEmpty().any { candidate ->
            packageManager.checkSignatures(candidate, packageName) ==
                PackageManager.SIGNATURE_MATCH
        }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`sharedUserId` is 🔴 deprecated** (API 29). It makes two packages share one UID and one data directory, which breaks the "one package, one sandbox" invariant that everything else assumes. Worse, it is nearly irreversible: dropping it changes the app's UID, so the old data directory is orphaned. `android:sharedUserMaxSdkVersion` (API 33) exists precisely so that *new installs* can leave the shared UID behind while existing installs keep it.
- `adb shell run-as <package>` works only for a debuggable build of that package. It is a debugging convenience, not a hole in the model.
- A rooted device or a kernel exploit sits *below* the boundary. Hardware-backed Keystore and server-side verification raise the cost; they do not restore the guarantee.
- `/proc` is largely closed since Android 9–10: you can read your own process, not the process list. Code that enumerated `/proc` to detect other apps silently sees only itself.
- Work profiles, secondary users and cloned apps are separate UIDs with separate storage. "It works for me" from a primary-user device proves nothing about a managed profile.

### 7 · 🧠 Misconceptions
- *"Permissions are the sandbox."* The sandbox exists before any permission is granted. Permissions are controlled *exceptions* for reaching platform services and other apps' data; revoking them all still leaves your app fully isolated.
- *"SELinux only matters for system apps."* Every third-party app runs in `untrusted_app`, and the per-app MLS categories are what stop two same-domain apps reading each other's files.
- *"Apps signed with the same key automatically share data."* They do not. A shared signature only enables `signature`-level permissions and (deprecated) `sharedUserId`; the file systems stay separate.
- *"Verified Boot protects my app's data."* It protects the *system image* from offline modification. It says nothing about your app's files, and it is a signal Play Integrity reports rather than a control you invoke.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Zero marginal runtime cost — a UID check is a pointer comparison in the kernel | Sharing requires IPC ceremony: provider, Binder, or URI grant, each with its own failure modes |
| Survives framework bugs, JNI, reflection and ancient `targetSdk` values | Diagnosing a denial spans four subsystems (DAC, MAC, permissions, AppOps) with four different log formats |
| Per-UID storage means "delete the app, delete the data" is genuinely true | 1 UID per app caps installable third-party apps at ~10 000 per user (appId range) — 🟡 rarely hit, but real |
| Signature-based trust needs no server | Play App Signing means the *installed* signature is not your local one; every fingerprint-bound integration must register three keys (debug, upload, Play) |

### 9 · 🎯 When to use / avoid
| Rely on the sandbox when… | Use something else when… |
|---|---|
| Storing ordinary app-private files — `filesDir` is already UID-private | The threat model includes a rooted or forensically imaged device → add Keystore-wrapped encryption ([Android Keystore](#android-keystore)) |
| Two of your own apps must talk → `signature` permission + `Binder.getCallingUid()` | You were reaching for `sharedUserId` 🔴 → use a signature-permission-protected `ContentProvider` or bound service |
| Handing a single file to another app → `FileProvider` + a temporary URI grant | You need to share a whole directory → redesign; there is no safe "shared folder" primitive |
| You need to know *who* called you → Binder identity | You were about to trust a package name from an `Intent` extra 🔺 — it is attacker-supplied |

### 10 · 🔍 How to observe it
- `adb shell ps -A -o USER,PID,NAME | Select-String your.package` — the UID your process actually runs as.
- `adb shell dumpsys package your.package` — `userId=`, signatures, declared/granted permissions, `dataDir`, backup state, in one dump.
- `adb shell ls -lZ /data/user/0/` — the SELinux label and MLS categories per app directory (requires root or an emulator image).
- `adb logcat | Select-String "avc: denied"` — SELinux denials, including ones your app causes indirectly through a system service.
- `adb shell id` inside `run-as your.package` — confirms the UID/GID/context of a debuggable build.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/risks>
- AOSP *Security-Enhanced Linux in Android*, *Verified Boot*, and *Application Sandbox* (source.android.com) — cited by name; see also [19 · Platform Internals](19-platform-internals.md).
- Android developer guide, *APK signature scheme v2/v3/v4* — cited by name; configuration in [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).

---

## Permission protection levels

🟢 **Do this:** read the protection level before you read the permission name. It tells you who can grant it, whether the user can take it back, and whether you will ever get it at all.

### 1 · In one line
`protectionLevel` decides the *grant authority* for a permission — the installer (`normal`), the user at runtime (`dangerous`), a matching signing certificate (`signature`), the system-partition allowlist (`privileged`), or a permission plus a separate AppOps mode (the "appop" flavour).

### 2 · The problem it solves
Android 1.0 had exactly one model: declare permissions, show the whole list at install, let the user accept or walk away. That produced two failures at once. Users accepted everything because refusing meant not having the app, so consent carried no information. And developers over-declared, because there was no cost to asking. Meanwhile, genuinely system-only capabilities (dialling, installing packages, reading the device identity of another user) needed a level that no third-party app could ever reach, no matter how convincingly it explained itself.

### 3 · Why it was designed this way
The trade-off is **granting authority versus friction**. Not every permission deserves a dialog: `INTERNET` is asked for by nearly every app, and prompting for it would train users to tap "allow" reflexively — so it stays `normal` and install-time. Permissions with a direct privacy consequence became `dangerous` and moved to runtime in Android 6.0. Permissions that only make sense between apps that trust each other became `signature`, where the *cryptographic* fact of a shared signing key replaces the user's judgement. And a fourth category exists because some capabilities are too coarse to be a boolean: usage stats and exact alarms are gated by a permission *plus* a per-app toggle in Settings, which is AppOps.

### 4 · 🏗️ How it works internally

`PackageManagerService` parses `<permission>` and `<uses-permission>` at install and stores protection levels in package state. Grant resolution then follows the level:

| Level | Granted by | Revocable? | Examples | Notes |
|---|---|---|---|---|
| `normal` | Installer, automatically | ❌ (only by uninstall) | `INTERNET`, `VIBRATE`, `ACCESS_NETWORK_STATE` | Still must be declared, still shows in Play listings, still must appear in Data safety if it drives collection |
| `dangerous` | The user, at runtime | ✅ | `CAMERA`, `RECORD_AUDIO`, `ACCESS_FINE_LOCATION`, `READ_CONTACTS`, `POST_NOTIFICATIONS`* | Subject to denial, revoke, one-time grants and auto-reset |
| `signature` | Certificate match with the declaring package | ❌ | Your own cross-app APIs; many platform-internal permissions | The strongest option you fully control |
| `signature\|privileged` | Signature match **or** priv-app allowlist on the system partition | ❌ | Telephony/carrier/system controls | Unreachable for Play-distributed apps |
| `signatureOrSystem` 🔵 | Legacy alias | ❌ | — | Superseded by `signature\|privileged`; do not write new manifests with it |
| Permission + AppOps ("appop") | Permission declared, mode toggled in Settings | ✅ | `PACKAGE_USAGE_STATS`, `SCHEDULE_EXACT_ALARM`, `SYSTEM_ALERT_WINDOW` | `checkSelfPermission()` alone is not enough; see [Permission lifecycle](#permission-lifecycle--special-access) |

\* `POST_NOTIFICATIONS` is a runtime `dangerous` permission from API 33. Older mental models often treat notifications as effectively install-time, which is no longer true.

**Permission groups** are the part that trips people up. A group (`android.permission-group.LOCATION`, `…CONTACTS`, `…CAMERA`) is a *UI clustering hint*: it lets the system show one dialog when an app asks for closely related permissions in the same request. In the pre-Android-10 implementation, granting one member of a group effectively granted its siblings, and a great deal of app code was written assuming that. That behaviour was removed: since Android 10/11 the grant is recorded per permission, and code that requested `READ_EXTERNAL_STORAGE` and then quietly used `WRITE_EXTERNAL_STORAGE` began failing. The API surface says so explicitly — *don't assume any system behavior… a permission group merely helps the system minimize the number of system dialogs*.

Custom permissions live in the same table. If you declare one with `protectionLevel="signature"` and another app declares a permission with the *same name* first, install order decides whose definition wins — the classic "custom permission squatting" problem, mitigated in modern Android by refusing to install a package that redefines a permission owned by a differently-signed package.

### 5 · Example
```kotlin
// Manifest (app "com.example.suite.main") — a cross-app API only our own signed
// apps may reach. Signature level means no user prompt and no way for a repackaged
// clone to obtain it, because it is not signed with our key.
//
// <permission
//     android:name="com.example.suite.permission.READ_LEDGER"
//     android:protectionLevel="signature" />
//
// <provider
//     android:name=".LedgerProvider"
//     android:authorities="com.example.suite.ledger"
//     android:exported="true"
//     android:readPermission="com.example.suite.permission.READ_LEDGER" />

// Consumer app declares <uses-permission android:name="com.example.suite.permission.READ_LEDGER" />
// and gets it silently at install *only* if the signing certificates match.

fun readLedgerFromCompanion(context: Context): Cursor? =
    runCatching {
        context.contentResolver.query(
            "content://com.example.suite.ledger/entries".toUri(),
            arrayOf("id", "amount_minor", "posted_at"),
            null, null, "posted_at DESC"
        )
    }.onFailure { error ->
        // SecurityException here means the signature check failed — usually because
        // the installed build was signed by the Play app-signing key while the
        // companion was sideloaded with the upload key.
        Log.w("Ledger", "companion query rejected", error)
    }.getOrNull()
```

### 6 · ⚠️ Caveats & gotchas
- **Play App Signing breaks naive `signature` assumptions.** Locally you install two apps signed with your upload key and everything works; from Play both are signed with the *app signing key* — which is fine — but a mixed install (one sideloaded, one from Play) silently fails the signature match. This is the most common "works on my machine" signature bug.
- Declaring a `dangerous` permission you never request is not free: it appears in the Play listing, may trigger a sensitive-permissions declaration form, and inflates your Data safety obligations.
- A `signature` permission protects *entry*, not *protocol*. A companion app you signed can still be driven by an attacker who found a bug in it. Validate inputs behind the permission gate too.
- `normal` permissions cannot be revoked, so they are not a "safe" place to put anything the user might object to — they are simply not *asked* about.
- Custom permission names must be namespaced under your package. A generic name like `com.app.PERMISSION` invites collisions and squatting.

### 7 · 🧠 Misconceptions
- *"Granting one permission in a group grants the rest."* No longer true, and code that depends on it fails on modern devices. Request every permission you actually use.
- *"`signature` means Google verifies it."* It means the *declaring* and *using* packages have matching signing certificates. No third party is involved.
- *"`privileged` is something I can apply for."* Only for apps preinstalled on the system partition and listed in the device's priv-app allowlist. A Play-distributed app cannot obtain it.
- *"`normal` permissions are invisible to users."* They are visible in the Play listing and in App info, and store policy still applies to what you do with them.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| One attribute encodes the entire grant policy — readable in a manifest diff | Four different failure modes (never granted, revoked, AppOps-denied, downgraded) look similar at the call site |
| `signature` gives cryptographic cross-app trust with zero user friction and zero server | Only works if *you* control both signing keys; Play App Signing adds a third key to reason about |
| `normal` avoids prompt fatigue for genuinely low-risk capabilities | "Low risk" is a platform judgement, not yours — `INTERNET` is `normal` and is also how data leaves the device |
| Custom permissions let a modular app expose an internal API safely | Name collisions and install-order semantics are a real (if now mitigated) hazard |

### 9 · 🎯 When to use / avoid
| Choose this level when… | Use the alternative when… |
|---|---|
| `signature` — two apps you sign must exchange data | You do not control both keys → use an authenticated backend or a user-mediated share `Intent` |
| `dangerous` — the capability touches user data and the user should decide | A system contract exists that needs no permission at all → Photo Picker, `TakePicture`, Credential Manager |
| `normal` — the capability is a platform basic (network, vibration) | You are hiding a privacy-relevant capability behind a low level to avoid a prompt 🔺 |
| Custom permission — you ship a suite or a plugin surface | It is a single app → `exported="false"` is simpler and stronger |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package your.package` — the `requested permissions:` and `install permissions:`/`runtime permissions:` sections show the level and grant state.
- `adb shell pm list permissions -g -d` — every `dangerous` permission on the device, grouped.
- `adb shell pm list permissions -f | Select-String -Context 0,6 your.custom.PERMISSION` — confirms your custom permission's parsed protection level.
- `apkanalyzer manifest permissions app-release.apk` — what actually shipped, after manifest merging pulled in library permissions you never wrote.

### 11 · 📚 References
- <https://developer.android.com/training/permissions/requesting>
- Android developer guide, *Permissions on Android* (`guide/topics/permissions/overview`) and the `<permission>` manifest element reference — cited by name.

---

## Runtime permissions

🟢 **Do this:** treat a permission as observable state that can change between two lines of code, and keep your own record of whether you have ever asked.

### 1 · In one line
Runtime permissions are requested through an `ActivityResultContracts.RequestPermission` launcher, checked again before *every* protected call, and their rationale state is genuinely ambiguous — `shouldShowRequestPermissionRationale()` returns `false` both for "never asked" and for "permanently denied", so you must persist your own "have I asked?" flag to tell them apart.

### 2 · The problem it solves
Before Android 6.0, a grant was a fact established at install and never revisited: your code could read `CAMERA` at any time and the only failure mode was "the app is not installed". Runtime permissions made grants revocable, which broke the assumption that a check performed at startup stays true. The original API — `ActivityCompat.requestPermissions()` with an `int` request code, answered in `onRequestPermissionsResult()` 🔵 — then created its own problems: request codes are a global namespace inside an Activity, so two libraries could collide; the callback lands on the Activity even when the requester was a nested Fragment or a Composable; and process death between request and result loses the correlation entirely.

### 3 · Why it was designed this way
`ActivityResultContracts` exists because the request-code protocol could not be made lifecycle-safe. The Activity Result API moves registration to a **registry keyed by a string**, saved into the Activity's saved-instance state, so a request survives process death and is redelivered to the right owner. Registration must happen before `STARTED` — which is why `registerForActivityResult` is a field initialiser, not something you call inside a click handler. The three-state rationale problem is a *deliberate privacy trade-off*, not an oversight: if `shouldShowRequestPermissionRationale()` returned a distinct "permanently denied" value, an app could detect the user's hard refusal and nag through other channels, and it would also leak state about a permission the app has never asked for. The platform chose to keep that fact hidden and let apps that need the distinction track their own history.

### 4 · 🏗️ How it works internally

`ActivityResultRegistry` allocates a request code from a random range, maps it to your string key, and stores `key → callback` in memory plus `key → requestCode` in saved state. `launch()` calls through to `ActivityCompat.requestPermissions()`, which sends an `Intent` to the system permission controller (a separate, updatable APK — `com.google.android.permissioncontroller` on GMS devices). The dialog runs in **that** process, so no amount of overlay trickery in your process can pre-answer it. The user's decision is written into PackageManagerService grant state and often a matching AppOps mode, then returned to your Activity, which routes it back through the registry to your callback.

The three-state table is the part to internalise:

| Actual state | `checkSelfPermission` | `shouldShowRequestPermissionRationale` | Your persisted "asked" flag | Correct UX |
|---|---|---|---|---|
| Granted | `PERMISSION_GRANTED` | (irrelevant) | any | Proceed |
| Never asked | `PERMISSION_DENIED` | **`false`** | `false` | Brief inline explanation, then request |
| Denied once (soft) | `PERMISSION_DENIED` | **`true`** | `true` | Show rationale, offer to request again |
| Permanently denied / policy-blocked | `PERMISSION_DENIED` | **`false`** | `true` | Stop requesting. Deep-link to app settings |

Note the collision on row 2 and row 4: the platform returns the same `false`. Only your own flag separates them, and the flag must survive process death — `SharedPreferences`/DataStore, not a `ViewModel` field. On Android 11+ the "permanently denied" state is also reached *implicitly*: two denials in a row are treated as "don't ask again" without the user ever ticking a box.

```mermaid
flowchart TD
    Start["User taps protected action"] --> CheckGrant{"checkSelfPermission == GRANTED?"}
    CheckGrant -- "yes" --> Proceed["Run feature (re-check on ON_RESUME)"]
    CheckGrant -- "no" --> CheckRat{"shouldShowRequestPermissionRationale?"}
    CheckRat -- "true (denied once)" --> ShowRat["Show rationale sheet -> launch()"]
    CheckRat -- "false (ambiguous!)" --> CheckHist{"Persisted wasEverRequested?"}
    CheckHist -- "false (never asked)" --> FirstAsk["launch() 1st dialog -> mark requested in callback"]
    CheckHist -- "true (locked out)" --> Locked["Permanently denied: open App Settings"]
    Locked --> ReturnResume["User returns -> ON_RESUME re-evaluates"]
    ReturnResume --> CheckGrant
```

> 🌍 **Real-world analogy:** Think of `shouldShowRequestPermissionRationale()` like asking a receptionist **"Should I explain why I'm here before knocking on the director's door?"**
> - Before you have ever knocked, the receptionist says **"No (`false`) — just knock!"**
> - After the director turns you away once, the receptionist says **"Yes (`true`) — explain why it's urgent before knocking again."**
> - After the director bans you permanently (two denials on Android 11+), the receptionist *again* says **"No (`false`)"** — because explaining at the door is now pointless! Unless you kept your own notebook recording that you already knocked once (`wasEverRequested = true`), you cannot tell a polite first visit apart from a permanent ban.

**Step-by-step dry run — tracing the Runtime Permission & Rationale state machine across 5 user actions (Android 11+):**

| Step & User Action | `checkSelfPermission(CAMERA)` | `shouldShowRequestPermissionRationale(CAMERA)` | Persisted `wasEverRequested` | Computed `PermissionState` | What the OS & App do next |
|---|---|---|---|---|---|
| **1 · Fresh install, user taps "Scan Receipt"** | `PERMISSION_DENIED` | `false` | `false` | **`NEVER_ASKED`** | App calls `requestCamera.launch(CAMERA)`. System `permissioncontroller` process displays the 1st OS dialog (`While using the app` / `Only this time` / `Don't allow`). |
| **2 · User taps "Don't allow" (1st denial), then taps "Scan" again** | `PERMISSION_DENIED` | **`true`** | `true` (saved in callback) | **`DENIED_SOFT`** | App sees `true`, shows an in-app rationale sheet explaining *why* the camera is needed to scan receipts, and offers a "Continue" button that launches the 2nd OS dialog. |
| **3 · User taps "Don't allow" a 2nd time, then taps "Scan" again** | `PERMISSION_DENIED` | **`false`** (OS locked after 2 denials!) | `true` | **`DENIED_PERMANENTLY`** | Calling `launch()` now would silently return `false` without showing any dialog. Because `wasEverRequested == true` and `rationale == false`, app shows a "Open Settings" button (`ACTION_APPLICATION_DETAILS_SETTINGS`). |
| **4 · User grants permission in Settings (or picks "Only this time")** | `PERMISSION_GRANTED` | `false` | `true` | **`GRANTED`** | Activity resumes; `ON_RESUME` observer re-evaluates `permissionState()`, sees `GRANTED`, and starts the camera preview. |
| **5 · User later revokes Camera in OS Settings (or auto-reset fires after 90 days)** | `PERMISSION_DENIED` | `false` / `true` | `true` | **`DENIED_SOFT` / `DENIED_PERMANENTLY`** | OS terminates the app process on permission revocation so stale in-memory flags cannot survive; on next launch, persisted `wasEverRequested` in DataStore/Preferences remains intact. |

`RequestMultiplePermissions` returns a `Map<String, Boolean>`. It is the right contract when permissions are genuinely co-required (camera + microphone for video capture), and the wrong one when they are independently useful, because a single dialog sequence for five permissions reads as a permission wall.

### 5 · Example
```kotlin
// The app-owned state that makes the three-state problem tractable.
class PermissionHistory(private val prefs: SharedPreferences) {
    fun markRequested(permission: String) {
        prefs.edit().putBoolean(KEY_PREFIX + permission, true).apply()
    }
    fun wasEverRequested(permission: String): Boolean =
        prefs.getBoolean(KEY_PREFIX + permission, false)

    private companion object { const val KEY_PREFIX = "perm_requested_" }
}

enum class PermissionState { GRANTED, NEVER_ASKED, DENIED_SOFT, DENIED_PERMANENTLY }

fun Activity.permissionState(permission: String, history: PermissionHistory): PermissionState = when {
    ContextCompat.checkSelfPermission(this, permission) == PackageManager.PERMISSION_GRANTED ->
        PermissionState.GRANTED
    // true only after a soft denial, so it is unambiguous when it is true…
    ActivityCompat.shouldShowRequestPermissionRationale(this, permission) ->
        PermissionState.DENIED_SOFT
    // …and ambiguous when false, which is why we consult our own record.
    history.wasEverRequested(permission) -> PermissionState.DENIED_PERMANENTLY
    else -> PermissionState.NEVER_ASKED
}

class ScanReceiptActivity : ComponentActivity() {

    private val history by lazy {
        PermissionHistory(getSharedPreferences("permissions", Context.MODE_PRIVATE))
    }

    // Registration happens at construction time — required by the Activity Result contract.
    private val requestCamera = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        history.markRequested(Manifest.permission.CAMERA)
        if (granted) startScanner() else showDegradedManualEntry()
    }

    fun onScanClicked() {
        when (permissionState(Manifest.permission.CAMERA, history)) {
            PermissionState.GRANTED -> startScanner()
            PermissionState.NEVER_ASKED -> requestCamera.launch(Manifest.permission.CAMERA)
            PermissionState.DENIED_SOFT -> showRationale(
                onContinue = { requestCamera.launch(Manifest.permission.CAMERA) },
                onDismiss = ::showDegradedManualEntry
            )
            // Launching again here would be a no-op dialog the user never sees:
            // it looks to them like the button is broken.
            PermissionState.DENIED_PERMANENTLY -> showSettingsHandoff()
        }
    }

    private fun showSettingsHandoff() {
        startActivity(
            Intent(
                Settings.ACTION_APPLICATION_DETAILS_SETTINGS,
                Uri.fromParts("package", packageName, null)
            )
        )
    }
}
```

```kotlin
// Compose: the launcher must be remembered, and the grant re-checked on every
// resume because Settings can revoke it while your app is in the background.
@Composable
fun MicrophoneGate(
    onGranted: () -> Unit,
    content: @Composable (requestMic: () -> Unit) -> Unit
) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    var granted by remember {
        mutableStateOf(
            ContextCompat.checkSelfPermission(context, Manifest.permission.RECORD_AUDIO) ==
                PackageManager.PERMISSION_GRANTED
        )
    }

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { result ->
        granted = result
        if (result) onGranted()
    }

    // Auto-reset, one-time expiry and Settings revocation all happen while you are stopped.
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event ->
            if (event == Lifecycle.Event.ON_RESUME) {
                granted = ContextCompat.checkSelfPermission(
                    context, Manifest.permission.RECORD_AUDIO
                ) == PackageManager.PERMISSION_GRANTED
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
    }

    content { if (granted) onGranted() else launcher.launch(Manifest.permission.RECORD_AUDIO) }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Re-check before every use, not once at startup.** Auto-reset, one-time grant expiry, the Settings app, device policy and the global camera/mic toggles can all revoke between your check and your call.
- Calling `launch()` when the permission is permanently denied does nothing visible. The callback fires with `false` immediately and the user sees a button that appears broken — always branch on state first.
- `registerForActivityResult` must be called before the owner reaches `STARTED`. Registering it inside a click listener throws `IllegalStateException`.
- Two consecutive denials on Android 11+ auto-promote to "don't ask again" without any checkbox. Your second request may be your last.
- **Accompanist Permissions** (`com.google.accompanist:accompanist-permissions`) is a thin Compose wrapper over exactly the code above, exposing `PermissionState` with `status` (`Granted`/`Denied(shouldShowRationale)`). Accompanist has been progressively wound down as its modules graduated into AndroidX, and the permissions module carries the same three-state ambiguity in its `shouldShowRationale` flag — it does not solve the problem, it renames it. 🟡 *Verify the module's current maintenance status against the Accompanist repository before adding it; `rememberLauncherForActivityResult` has no extra dependency and no migration risk.*
- Backgrounded requests are dropped. If the user leaves while the dialog is up, expect no callback until they return, and handle the "no answer yet" state.

### 7 · 🧠 Misconceptions
- *"`shouldShowRequestPermissionRationale()` tells me whether the user chose 'don't ask again'."* It does not. `false` covers both "never asked" and "permanently denied", plus device-policy blocks. This is by design.
- *"A granted permission stays granted while my process lives."* It does not — Settings revocation kills your process on many devices precisely *because* the framework cannot safely leave the old grant cached, but one-time and downgraded grants can change without a restart.
- *"`onRequestPermissionsResult` is the standard API."* 🔵 It is the pre-AndroidX-Activity-1.2 mechanism. Activity Result contracts replaced it because request codes are not lifecycle- or process-death-safe.
- *"Requesting several permissions at once is more efficient."* It reads as a permission wall, and it forfeits the strongest signal you have: asking at the moment the user tapped the feature that needs it.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Contracts survive process death and route to the correct owner (Fragment, Composable, nested graph) | Registration must happen eagerly — a small but real constraint on where the code can live |
| Contextual asks measurably raise grant rates versus first-launch walls | Every feature now needs a designed denied state, roughly doubling UI states for permission-backed screens |
| No dependency: `androidx.activity` ships the contracts you need | Distinguishing the third state costs you a persisted flag and a migration if you add it late |
| The dialog runs in the permission controller process, immune to in-app overlay attacks | You cannot style, pre-empt, or A/B test the dialog itself |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `RequestPermission` for a single capability triggered by a user action | Requesting on `onCreate` of the launcher Activity 🔴 |
| `RequestMultiplePermissions` when the permissions are genuinely co-required (camera + mic) | Bundling unrelated permissions to "get it over with" 🔺 |
| A persisted history flag when you need a Settings handoff | Inferring permanent denial from a counter in a `ViewModel` — it dies with the process |
| `rememberLauncherForActivityResult` in Compose | Adding Accompanist Permissions purely for `shouldShowRationale` — you get the same ambiguity plus a dependency |
| No permission at all: `PickVisualMedia`, `TakePicture`, `CreateDocument`, Credential Manager | Requesting `READ_MEDIA_IMAGES` to let the user pick one avatar |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package your.package | Select-String -Context 0,20 "runtime permissions"` — grant state plus the internal flags including `USER_FIXED`, which is the "don't ask again" bit.
- `adb shell pm revoke your.package android.permission.CAMERA` and `pm grant …` — reproduce every state without touching the UI.
- `adb shell appops get your.package` — the second gate; a permission can read as granted here and still be `ignore`d.
- Android Studio's **App Inspection → App Permissions**, and the device's Privacy Dashboard for the user-facing view.

### 11 · 📚 References
- <https://developer.android.com/training/permissions/requesting>
- Android developer guide, *Request runtime permissions* → *Handle permission denial*, and the `androidx.activity` Activity Result APIs guide — cited by name.

---

## Permission lifecycle & special access

🟢 **Do this:** assume every grant has an expiry you did not set, and route "special access" through Settings with an explicit explanation of what the user is about to enable.

### 1 · In one line
A grant is not permanent: **one-time permissions** (API 30+) expire when your app stops using them, **auto-reset of unused app permissions** (API 30+, backported to API 23 through Google Play services) revokes everything for apps the user has not opened in months, and a set of high-risk capabilities are not requestable at all — they are toggled by the user in a Settings screen you can only *navigate to*.

### 2 · The problem it solves
Runtime permissions fixed the *initial* consent problem and created a decay problem. Users grant location to a food-delivery app once, use it twice, and the grant survives for years on a phone they have long stopped thinking about. Meanwhile a second class of capabilities — drawing over other apps, reading every file on the device, waking the device at an exact instant, reading which apps the user opens — are so powerful that a one-tap dialog is the wrong interaction entirely: overlay permission in particular is the precondition for tapjacking and for a whole family of credential-stealing malware.

### 3 · Why it was designed this way
Two different mechanisms for two different risks. **Time-bounded grants** (one-time, auto-reset) attack *staleness*: they cost the user nothing, they only affect apps that are not currently earning the access, and they degrade gracefully because the app can simply ask again. **Settings-mediated special access** attacks *deception*: by forcing the user to leave your app, find a toggle in system UI, and flip it, the platform removes the possibility that your app framed the decision misleadingly — and it makes overlay-based attacks require a level of user commitment that ordinary tricks cannot manufacture. Auto-reset was backported to API 23 through Play services because the users most at risk are on the oldest devices, and a platform-only fix would have reached the wrong half of the fleet.

### 4 · 🏗️ How it works internally

**One-time permissions** (Android 11+): choosing "Only this time" for location, camera or microphone records a grant with a one-time flag. The permission controller watches your process state; when your app leaves the foreground and its relevant components stop, a timer starts, and when it fires the permission is revoked *and your process is killed* to guarantee no cached handle survives. The observable consequence is a process death that looks like a background kill but is triggered by the permission subsystem.

**Auto-reset** (Android 11+, backported): the permission controller tracks last-used time per package. After a few months of non-use it revokes all runtime permissions and shows the user a notification. The app is not uninstalled and its data is untouched; the next launch simply sees `PERMISSION_DENIED` everywhere. Apps whose whole purpose is background operation can ask the user to exempt them, which is what `IntentCompat.createManageUnusedAppRestrictionsIntent()` opens.

`PackageManagerCompat.getUnusedAppRestrictionsStatus()` normalises the three implementations (Play-services backport for API 23–29, platform API 30, and the API 31+ variant that also hibernates the app) into one `ListenableFuture<Int>`.

**Special access** capabilities are declared in the manifest but not granted by a dialog:

| Capability | Manifest permission | Check | Settings intent | Prefer instead |
|---|---|---|---|---|
| Draw over other apps | `SYSTEM_ALERT_WINDOW` | `Settings.canDrawOverlays(ctx)` | `ACTION_MANAGE_OVERLAY_PERMISSION` | In-app UI, `Bubbles`, notifications |
| All-files access | `MANAGE_EXTERNAL_STORAGE` | `Environment.isExternalStorageManager()` | `ACTION_MANAGE_ALL_FILES_ACCESS_PERMISSION` | Photo Picker, SAF, MediaStore |
| Exact alarms | `SCHEDULE_EXACT_ALARM` | `AlarmManager.canScheduleExactAlarms()` (API 31+) | `ACTION_REQUEST_SCHEDULE_EXACT_ALARM` | WorkManager, inexact alarms; `USE_EXACT_ALARM` only for clock/calendar apps |
| Usage statistics | `PACKAGE_USAGE_STATS` | `AppOpsManager` mode for `OPSTR_GET_USAGE_STATS` | `ACTION_USAGE_ACCESS_SETTINGS` | Your own consented in-app analytics |
| Install other APKs | `REQUEST_INSTALL_PACKAGES` | `PackageManager.canRequestPackageInstalls()` | `ACTION_MANAGE_UNKNOWN_APP_SOURCES` | Play in-app updates |
| Notification listening | `BIND_NOTIFICATION_LISTENER_SERVICE` | enabled-listeners setting string | `ACTION_NOTIFICATION_LISTENER_SETTINGS` | Rarely justified; heavy Play scrutiny |

All of these are AppOps-backed, which is why the check is a *capability query* rather than `checkSelfPermission()`: the permission is held, the operation mode is what changes.

### 5 · Example
```kotlin
// Special access: never launch the Settings screen cold. Explain, then navigate,
// then re-check on resume — there is no result callback for these screens that
// you can trust, because the user may change the toggle and press Home.
class ExactAlarmGate(private val activity: ComponentActivity) {

    private val alarmManager = activity.getSystemService(AlarmManager::class.java)

    fun canScheduleExact(): Boolean =
        Build.VERSION.SDK_INT < Build.VERSION_CODES.S || alarmManager.canScheduleExactAlarms()

    fun openSettings() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            activity.startActivity(
                Intent(
                    Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM,
                    Uri.fromParts("package", activity.packageName, null)
                )
            )
        }
    }
}

// Auto-reset / hibernation: only ask for an exemption if background operation is
// the product, and say so in the dialog. Most apps should simply re-request.
suspend fun autoResetStatus(context: Context): Int =
    PackageManagerCompat.getUnusedAppRestrictionsStatus(context).await()

fun handleAutoResetStatus(activity: Activity, status: Int) {
    when (status) {
        UnusedAppRestrictionsConstants.ERROR,
        UnusedAppRestrictionsConstants.FEATURE_NOT_AVAILABLE,
        UnusedAppRestrictionsConstants.DISABLED -> Unit // nothing to do
        UnusedAppRestrictionsConstants.API_30_BACKPORT,
        UnusedAppRestrictionsConstants.API_30,
        UnusedAppRestrictionsConstants.API_31 -> {
            // Only reached when restrictions are ENABLED for this app.
            activity.startActivity(
                IntentCompat.createManageUnusedAppRestrictionsIntent(
                    activity, activity.packageName
                )
            )
        }
    }
}
```

> `ListenableFuture.await()` above is `androidx.concurrent:concurrent-futures-ktx`. Without it, use `addListener(runnable, ContextCompat.getMainExecutor(context))`.

### 6 · ⚠️ Caveats & gotchas
- **One-time grants kill your process on expiry.** A crash reporter will show this as a background death with no stack trace. Check `dumpsys package` grant flags before hunting a memory bug.
- There is no reliable `ActivityResult` for special-access Settings screens. Some OEMs return immediately, some never return. Re-check the capability in `ON_RESUME` instead of trusting a result code.
- `SCHEDULE_EXACT_ALARM` is auto-granted on some upgrade paths and denied by default on others, and Play requires a declaration justifying it. `USE_EXACT_ALARM` (API 33) is auto-granted but restricted by policy to alarm-clock and calendar-class apps.
- `MANAGE_EXTERNAL_STORAGE` triggers a Play policy review with a high rejection rate. Almost every use case is served by SAF, the Photo Picker or MediaStore.
- Auto-reset is *silent from your app's perspective*. Your next launch simply finds everything denied, including permissions the user granted enthusiastically two years ago.
- 🟡 OEM battery managers add their own, undocumented revocation and restriction layers. Behaviour on a Pixel does not predict behaviour on every device.

### 7 · 🧠 Misconceptions
- *"Auto-reset only affects Android 11+."* It is backported to API 23 through Google Play services on GMS devices, so it reaches most of the fleet.
- *"One-time permission lasts until the user reboots."* It lasts until your app stops using the capability and leaves the foreground, then a short timer.
- *"`SYSTEM_ALERT_WINDOW` is granted automatically if I declare it."* It was auto-granted for sideloaded apps on some old versions 🔵; on modern Android the user must flip it in Settings, and Play restricts what you may use it for.
- *"Special access permissions can be requested with `requestPermissions()`."* They cannot. The call succeeds and grants nothing.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Stale grants decay without any user effort — a large real-world privacy win | Your app must handle "everything was granted, now nothing is" as a normal state, not an error |
| Special-access friction genuinely blocks overlay and all-files malware | Legitimate uses (accessibility tools, file managers, launchers) pay a steep conversion cost |
| `PackageManagerCompat` normalises three different implementations behind one call | Adds `androidx.core` + a `ListenableFuture` bridge for what is conceptually one boolean |
| Settings handoff removes any chance your UI framed the decision misleadingly | No result callback you can rely on; you must poll on resume |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Re-request naturally at the next feature use after auto-reset | Prompting the user to disable auto-reset because it is convenient for you 🔺 |
| Request an auto-reset exemption when background operation *is* the product (fitness tracking, family safety) | Requesting it for a shopping app |
| `SCHEDULE_EXACT_ALARM` for user-visible, user-set moments (alarm, medication reminder) | Exact alarms for polling or sync → WorkManager; see [13 · Concurrency & Background Work](13-concurrency-and-background-work.md) |
| SAF / Photo Picker / MediaStore for file access | `MANAGE_EXTERNAL_STORAGE` for anything short of a genuine file manager 🔴 |
| Overlay permission for a genuine floating-window product | Overlay for onboarding coach marks — use in-app UI |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package your.package | Select-String "ONE_TIME|USER_FIXED|AUTO_REVOKE"` — the grant flags behind the state you are seeing.
- `adb shell cmd appops get your.package` — every AppOps mode including the special-access ones.
- `adb shell cmd appops set your.package SCHEDULE_EXACT_ALARM ignore` — reproduce a denial without navigating Settings.
- `adb shell dumpsys usagestats | Select-String your.package` — the last-used data that drives auto-reset.
- Settings → App info → *Unused app settings* on the device shows the user-facing state.

### 11 · 📚 References
- <https://developer.android.com/training/permissions/requesting>
- Android developer guide, *Request one-time permissions*, *Unused app restrictions* (`topic/performance/app-hibernation`), and the `Settings` intent-action reference — cited by name.
- Play Console policy pages for `MANAGE_EXTERNAL_STORAGE`, exact alarms and `SYSTEM_ALERT_WINDOW` — cited by name; they change more often than the platform docs.

---

## Package visibility filtering

🟢 **Do this:** if you call `resolveActivity`, `queryIntentActivities`, `getPackageInfo` or `getInstalledPackages`, write the matching `<queries>` entry in the same commit.

### 1 · In one line
Since API 30, `PackageManager` shows your app a *filtered* view of installed packages: anything you did not declare in `<queries>`, that does not handle an intent you declared, and that is not automatically visible, simply appears not to exist — which turns into `resolveActivity()` returning `null` and `getPackageInfo()` throwing `NameNotFoundException`.

### 2 · The problem it solves
`getInstalledPackages()` used to return every app on the device to any caller, with no permission at all. That list is an extraordinarily good fingerprint: the combination of banking apps, dating apps, health apps, messaging apps and regional apps on a device is close to unique and is highly sensitive on its own — it reveals religion, sexuality, medical conditions and financial relationships. Ad SDKs collected it routinely. There was no way to use `PackageManager` for its legitimate purpose ("can anything handle this PDF?") without also handing over the full inventory.

### 3 · Why it was designed this way
The trade-off is **declared need versus silent enumeration**. Android could have made the whole API permission-gated, but a `dangerous` permission for "see other apps" would have been meaningless to users and universally granted. Instead the platform inverted it: you declare *what you need to see*, statically, in the manifest, where Play policy review and any auditor can read it. The escape hatch, `QUERY_ALL_PACKAGES`, is deliberately a policy problem rather than a technical one — it works, but Play restricts it to apps whose core function genuinely requires broad awareness (device management, antivirus, some launchers and accessibility tools) and rejects the rest.

### 4 · 🏗️ How it works internally

`PackageManagerService` computes a per-app **visibility set** at install/update time (`AppsFilter`), and every query is filtered through it. A package is visible to you if any of these hold:

| Rule | Example |
|---|---|
| It is *your* package | always |
| You declared it by name in `<queries><package …>` | `com.example.partner` |
| It handles an intent you declared in `<queries><intent>` | anything matching `ACTION_VIEW` + `https` |
| It exposes a provider authority you declared in `<queries><provider>` | `com.android.contacts` |
| You hold `QUERY_ALL_PACKAGES` | everything (policy-gated) |
| It is automatically visible | the installer of your app, apps that started your components, sync adapters, accessibility/IME/wallpaper/print services, and apps you have an open Binder connection to |

Because the *automatic* rules cover most inter-app flows that already happened, the failures are concentrated in one place: **speculative capability checks before a user action**. The classic pattern that broke:

```kotlin
// Pre-API-30 idiom. On API 30+ this returns null for anything not in <queries>,
// so the button is hidden even though the app is installed and would have worked.
if (intent.resolveActivity(packageManager) != null) showOpenInMapsButton()
```

The failure is silent and inverted — you do not get a `SecurityException`, you get a `null` that reads as "the user does not have that app". Teams then ship a build where the payment/maps/share button quietly disappears for Android 11+ users only.

### 5 · Example
```xml
<!-- AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <queries>
        <!-- We open https links in a browser or Custom Tab. -->
        <intent>
            <action android:name="android.intent.action.VIEW" />
            <data android:scheme="https" />
        </intent>

        <!-- We hand receipts to any app that can view a PDF. -->
        <intent>
            <action android:name="android.intent.action.VIEW" />
            <data android:mimeType="application/pdf" />
        </intent>

        <!-- A specific first-party companion app. -->
        <package android:name="com.example.suite.scanner" />

        <!-- A provider we read through a signature-protected authority. -->
        <provider android:authorities="com.example.suite.ledger" />
    </queries>

</manifest>
```

```kotlin
// 🟢 Prefer "try and handle failure" over "ask and then act": it is correct on every
// API level, it survives a missing <queries> entry, and it removes a TOCTOU window
// where the app is uninstalled between the check and the launch.
fun openReceipt(context: Context, receipt: Uri): Boolean = try {
    context.startActivity(
        Intent(Intent.ACTION_VIEW)
            .setDataAndType(receipt, "application/pdf")
            .addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    )
    true
} catch (e: ActivityNotFoundException) {
    Log.i("Receipts", "no PDF viewer visible to this app", e)
    false
}

// When you genuinely need to know in advance (to render a chooser row), query —
// and use the non-deprecated flags overload on API 33+.
fun pdfViewers(context: Context): List<ResolveInfo> {
    val intent = Intent(Intent.ACTION_VIEW).setType("application/pdf")
    return if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        context.packageManager.queryIntentActivities(
            intent, PackageManager.ResolveInfoFlags.of(PackageManager.MATCH_DEFAULT_ONLY.toLong())
        )
    } else {
        @Suppress("DEPRECATION")
        context.packageManager.queryIntentActivities(intent, PackageManager.MATCH_DEFAULT_ONLY)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- The failure mode is a **`null` or an empty list, not an exception**. Nothing in logcat points at package visibility unless you know to look for it.
- Manifest merging pulls `<queries>` from libraries. Your effective query set is larger than what you wrote — check the merged manifest, and check it again after a dependency bump.
- `QUERY_ALL_PACKAGES` requires a Play declaration and is rejected for most app categories. Adding it "to unblock the release" is how a release gets blocked.
- Visibility affects more than resolution: `getPackageInfo()` throws `NameNotFoundException`, `getLaunchIntentForPackage()` returns `null`, and `bindService()` to an invisible package fails.
- Instant apps and some enterprise configurations tighten this further.
- Test on an **API 30+ device with a clean install**. An in-place upgrade from an older build can mask the problem.

### 7 · 🧠 Misconceptions
- *"`<queries>` is a permission."* It is a declaration of *what you need to see*. It grants no capability and shows no user-facing prompt.
- *"Only `getInstalledPackages()` is affected."* Every resolution and lookup API is filtered, including implicit intent resolution results.
- *"If the target app started me, I still need to declare it."* You do not — being started by an app makes it automatically visible to you for that interaction.
- *"`QUERY_ALL_PACKAGES` is a technical switch."* It is a Play policy commitment with an annual re-declaration.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Removes the single best device fingerprint from every SDK on the device | Silent, inverted failures that look like "user doesn't have that app" |
| `<queries>` is statically reviewable — an auditor can read your intent surface in a diff | Adds a manifest artefact that must be maintained alongside every new integration |
| Automatic visibility rules cover most legitimate flows without any declaration | The rules are numerous enough that "why can I see this one?" is a genuine question |
| Pushes apps toward `try`/`ActivityNotFoundException`, which is correct on all API levels anyway | Chooser-style UIs that must enumerate handlers really do need the declaration |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `<intent>` queries for capability-based flows ("anything that views a PDF") | `<package>` for each of 30 possible viewers — brittle and unmaintainable |
| `<package>` for a named first-party companion or a specific partner integration | Listing competitors' packages to detect them 🔴 — this is exactly what the feature blocks |
| `try { startActivity() } catch (ActivityNotFoundException)` as the default idiom | `resolveActivity() != null` as a gate on showing UI |
| `QUERY_ALL_PACKAGES` only for device management, security or launcher apps with a Play-approved declaration | Adding it to fix a `null` you could have fixed with three lines of `<queries>` |

### 10 · 🔍 How to observe it
- Build → **Analyze APK** → `AndroidManifest.xml`, or `apkanalyzer manifest print app-release.apk` — see the *merged* `<queries>`, including library contributions.
- `app/build/outputs/logs/manifest-merger-release-report.txt` — which dependency added which query.
- `adb shell dumpsys package queries` — the computed visibility sets, including `queries via package name` and `queries via intent`.
- `adb shell pm list packages` from the shell shows everything; from your app the same query is filtered — the difference *is* the feature.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/risks>
- Android developer guide, *Package visibility filtering on Android* (`training/package-visibility`) and *Declaring package visibility needs* — cited by name.
- Play Console policy, *QUERY_ALL_PACKAGES permission* — cited by name.

---

## Location: precision, background, and the fused provider

🟢 **Do this:** design the feature for *approximate, foreground, one-shot* location first, and treat precise and background as separate escalations that each need their own justification.

### 1 · In one line
Location is split along three independent axes — **coarse vs fine** (which the *user* can override downward since API 31), **foreground vs background** (which requires a mandatory two-step request and a Play policy review), and **one-shot vs continuous** (which decides whether you spend milliamps or watts).

### 2 · The problem it solves
A location trace is the highest-entropy identifier a phone can produce: four approximate points are enough to re-identify most people in an anonymised mobility dataset, and a continuous trace reveals home, workplace, place of worship and clinic visits. Yet the original API was a single boolean-ish permission and a `LocationManager` that either polled GPS at full power or gave you nothing. Apps that needed "roughly which city" paid the same privacy and battery price as turn-by-turn navigation, and the user saw the same prompt for both.

### 3 · Why it was designed this way
Each split solves a different failure. **Coarse/fine** existed from the start but was undermined by apps requesting fine "just in case" — so Android 12 moved the choice to the user with the Precise/Approximate toggle *inside the dialog*, which means your manifest no longer determines what you get. **Background** was separated in Android 10 because "while using the app" is a boundary users understand and continuous background tracking is the abuse case; the two-step flow exists because a single dialog offering permanent background access next to a one-time option is a dark pattern by construction. **Fused location** exists because doing this well requires sensor fusion — GNSS, Wi-Fi scans, cell towers, Bluetooth beacons, the accelerometer and a cache — plus cross-app batching so that ten apps asking for location cost roughly what one does.

### 4 · 🏗️ How it works internally

`FusedLocationProviderClient` (Google Play services, `com.google.android.gms:play-services-location`) is a client to a system-wide fusion engine, not a wrapper over GPS. It combines:

| Source | Accuracy | Cost | Notes |
|---|---|---|---|
| GNSS (GPS/Galileo/GLONASS/BeiDou) | 3–10 m outdoors | High; ~30 s cold TTFF | Useless indoors; the reason `PRIORITY_HIGH_ACCURACY` is expensive |
| Wi-Fi scan against Google's AP database | 20–50 m | Low–medium | Works indoors; degrades where the database is thin |
| Cell tower | 100 m–3 km | Very low | Effectively free — the modem already knows |
| Bluetooth beacons | 1–10 m | Low | Venue-specific |
| Accelerometer/gyro dead reckoning | drifts | Free | Bridges tunnels and gaps |
| Cache / other apps' requests | — | Free | The batching win: your request may be answered by a fix another app already paid for |

`Priority` selects the fusion budget rather than a specific sensor:

| `Priority` | Rough behaviour | Typical use |
|---|---|---|
| `PRIORITY_HIGH_ACCURACY` | Will use GNSS | Navigation, ride-hail pickup |
| `PRIORITY_BALANCED_POWER_ACCURACY` | Wi-Fi/cell, ~100 m block level | "Stores near me" |
| `PRIORITY_LOW_POWER` | City block to city | Weather, regional content |
| `PRIORITY_PASSIVE` | Never initiates a fix; receives what others request | Opportunistic enrichment |

**Precision downgrade (API 31+).** If you request `ACCESS_FINE_LOCATION`, the dialog offers Precise and Approximate. Choosing Approximate grants `ACCESS_COARSE_LOCATION` only, and the service applies a *deterministic* grid fuzz — the same approximate location is returned for the same real area, so the value is stable rather than jittering, and you cannot average many samples to recover precision. Practical consequence: **declare and request both permissions together**, and read the granted state at runtime rather than assuming your manifest.

**The two-step background flow.** On API 30+, including `ACCESS_BACKGROUND_LOCATION` in the *same* request array as the foreground permissions causes the whole request to be denied. The required sequence is: request foreground → confirm granted → explain to the user, in your own UI, exactly what happens in the background → request `ACCESS_BACKGROUND_LOCATION` alone, which opens the system Settings page where the user picks "Allow all the time". Play additionally requires a background-location declaration and a review with a video demonstrating the feature; the review rejects any use that could be satisfied by foreground or one-shot access.

**Geofencing** registers regions with Play services, which evaluates them against fixes it is already computing. The limit is **100 geofences per app, per device user**. Delivery is opportunistic: Doze, battery saver, radio loss, reboot (registrations do not survive it — re-register on `BOOT_COMPLETED`) and OEM background restrictions all delay or drop transitions. Treat a geofence event as a *hint that arrives eventually*, not a timer.

### 5 · Example
```kotlin
// One-shot, balanced-power location — the right default for "content near me".
// getCurrentLocation() may return a fresh fix or a recent cached one, and it
// stops as soon as it has an answer; requestLocationUpdates() keeps a subscription
// alive and is what actually drains the battery.
suspend fun currentCityLevelLocation(
    client: FusedLocationProviderClient
): Location? {
    val request = CurrentLocationRequest.Builder()
        .setPriority(Priority.PRIORITY_BALANCED_POWER_ACCURACY)
        .setDurationMillis(10_000)        // give up rather than hang the UI
        .setMaxUpdateAgeMillis(60_000)    // a one-minute-old fix is fine for this feature
        .build()

    val cancellation = CancellationTokenSource()
    return try {
        client.getCurrentLocation(request, cancellation.token).await()
    } finally {
        cancellation.cancel()
    }
}

// Continuous updates for an active navigation session. Note this belongs in a
// foreground service with android:foregroundServiceType="location".
fun navigationUpdates(client: FusedLocationProviderClient, callback: LocationCallback) {
    val request = LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, 2_000L)
        .setMinUpdateDistanceMeters(5f)
        .setWaitForAccurateLocation(true)
        .build()
    client.requestLocationUpdates(request, callback, Looper.getMainLooper())
}
```

```kotlin
// The permission side: precision is runtime state, not a manifest fact.
enum class LocationPrecision { NONE, APPROXIMATE, PRECISE }

fun Context.locationPrecision(): LocationPrecision = when {
    ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_FINE_LOCATION) ==
        PackageManager.PERMISSION_GRANTED -> LocationPrecision.PRECISE
    ContextCompat.checkSelfPermission(this, Manifest.permission.ACCESS_COARSE_LOCATION) ==
        PackageManager.PERMISSION_GRANTED -> LocationPrecision.APPROXIMATE
    else -> LocationPrecision.NONE
}

class LocationPermissionFlow(activity: ComponentActivity) {

    // Step 1: both foreground permissions in ONE request, so the API-31+ dialog
    // shows the Precise/Approximate toggle instead of two sequential prompts.
    private val foreground = activity.registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { grants ->
        val any = grants[Manifest.permission.ACCESS_COARSE_LOCATION] == true ||
            grants[Manifest.permission.ACCESS_FINE_LOCATION] == true
        if (any) onForegroundGranted() else onLocationUnavailable()
    }

    // Step 2: background is requested ALONE and only after foreground succeeded.
    // Bundling it with step 1 on API 30+ causes the whole request to be denied.
    private val background = activity.registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted -> onBackgroundResult(granted) }

    fun start() = foreground.launch(
        arrayOf(
            Manifest.permission.ACCESS_COARSE_LOCATION,
            Manifest.permission.ACCESS_FINE_LOCATION
        )
    )

    fun escalateToBackgroundAfterExplaining() {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
            background.launch(Manifest.permission.ACCESS_BACKGROUND_LOCATION)
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`lastLocation` can be `null` or hours old.** It is a cache, not a request; on a freshly booted device it is empty. Never render a map from it without a freshness check.
- Requesting `ACCESS_FINE_LOCATION` alone on API 31+ still shows the toggle, and a user who picks Approximate leaves you with `ACCESS_FINE_LOCATION` **denied**. If your code branches on fine-only, the feature dies silently.
- `ACCESS_BACKGROUND_LOCATION` bundled with foreground permissions on API 30+ denies the entire request — no dialog, no explanation.
- Geofence registrations are lost on reboot and are subject to the 100-per-app limit; adding the 101st fails the whole `addGeofences` call.
- Mock locations (`ALLOW_MOCK_LOCATION` / developer settings) are trivially enabled. `Location.isMock` (API 31+, `isFromMockProvider()` before) tells you, but a rooted device can defeat it — never make a value decision from client location alone.
- Without Google Play services (China-market builds, de-Googled devices, Huawei), `FusedLocationProviderClient` is unavailable. The platform `LocationManager` with `GPS_PROVIDER`/`NETWORK_PROVIDER`, or `getCurrentLocation()` on API 30+, is the fallback — fewer conveniences, no cross-app batching, worse indoor accuracy.
- Foreground-service location needs `android:foregroundServiceType="location"` **and** the matching `FOREGROUND_SERVICE_LOCATION` permission (API 34+), and Android 14+ enforces the type strictly.
- Activity Recognition (`ACTIVITY_RECOGNITION`) is a separate runtime permission and is separately privacy-sensitive; it is frequently forgotten in Data safety declarations.

### 7 · 🧠 Misconceptions
- *"Maps need fine location."* Discovery, search and delivery-address flows work well on approximate plus a user-entered address. Fine is for *positioning yourself on the map in real time*.
- *"Approximate location is randomised per call."* It is deterministic within a grid area, specifically so that repeated sampling cannot recover the precise value.
- *"Background location means my app runs in the background."* It means *location may be delivered* while you are not in the foreground — which still requires a foreground service, geofence, or work that the power manager permits.
- *"Geofences are reliable timers."* They are opportunistic, evaluated against fixes the system already has, and routinely delayed by minutes under Doze.
- *"Denying location is rare."* It is not, and location-denied is the state your UI will spend the most time in for many app categories.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Fused provider is dramatically more battery-efficient than raw GNSS — cell/Wi-Fi fixes cost near zero | Hard dependency on Google Play services; needs a `LocationManager` fallback for GMS-free markets |
| Geofencing removes polling entirely for enter/exit semantics | 100-geofence cap, reboot loss, and non-deterministic delivery under Doze |
| `getCurrentLocation()` is one-shot and self-cancelling — no leaked subscription | Callers must handle a `null` result and a timeout path |
| Approximate + one-shot is often a *better* product (faster, works indoors) as well as more private | Product and design must accept uncertainty, which is a conversation, not a code change |
| Play's background review keeps competitors honest too | Weeks of review latency and a demo video for every release that changes the flow |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Coarse + `getCurrentLocation()` for "near me", weather, regional pricing | `requestLocationUpdates` at high accuracy for a one-off lookup 🔴 |
| Fine + foreground service (`location` type) for navigation and fitness tracking | Fine location for analytics or ad targeting — a Play policy and GDPR problem |
| Background only when the value is continuous and user-visible (family safety, geofenced automation) | Background to "improve recommendations" 🔺 — it will not pass review |
| `GeofencingClient` for enter/exit automation, re-registered on `BOOT_COMPLETED` | A periodic worker polling location every 15 minutes |
| Platform `LocationManager` when the build must run without GMS | Assuming `FusedLocationProviderClient` exists everywhere |

### 10 · 🔍 How to observe it
- `adb emu geo fix <lon> <lat>` (emulator console) or Android Studio's **Extended controls → Location**, including route playback for geofence testing.
- `adb shell dumpsys location` — active requests, providers, and which packages are subscribed at which priority.
- `adb shell cmd appops get your.package COARSE_LOCATION FINE_LOCATION` — the AppOps modes, including the API 31+ downgrade.
- Battery Historian or Perfetto for GNSS/radio wakeups and wakelocks attributable to your package; see [14 · Performance & Memory](14-performance-and-memory.md).
- The device's Privacy Dashboard → Location shows the user exactly what your app accessed and when.

### 11 · 📚 References
- <https://developer.android.com/training/permissions/requesting>
- Android developer guide, *Request location permissions*, *Request location updates*, and *Create and monitor geofences* — cited by name.
- Google Play services reference for `FusedLocationProviderClient`, `CurrentLocationRequest` and `Priority` (developers.google.com/android/reference) — cited by name.
- Play Console policy, *Location permissions / background location access* — cited by name.

---

## Camera, microphone & privacy indicators

🟢 **Do this:** if you do not need to render a live preview or analyse frames yourself, do not hold the camera permission at all — delegate to `TakePicture` or the Photo Picker.

### 1 · In one line
Since API 31 the system shows a green indicator whenever camera or microphone is in use and offers device-wide kill switches for both, so sensor access is now *visible* and *revocable mid-operation* — which makes delegated capture (`ActivityResultContracts.TakePicture`, `PickVisualMedia`) the correct default for anything that is not a live pipeline.

### 2 · The problem it solves
For a decade, an app with `CAMERA` or `RECORD_AUDIO` could open the sensor at any moment while it was running, and the only signal to the user was whatever the app chose to show. The "is my phone listening to me?" folk belief exists because the platform gave users no way to answer the question. Separately, the most common reason apps requested `CAMERA` was not a camera feature at all — it was "let the user attach a photo", which does not need the permission.

### 3 · Why it was designed this way
Two complementary mechanisms. **Indicators** are cheap, always-on and unforgeable because they are drawn by SystemUI outside your window; they change the economics of covert access without breaking a single legitimate app. **Global toggles** are the harder guarantee: a hardware-adjacent switch that the platform honours even for privileged apps. The design choice that surprises developers is what happens when a toggle is off — rather than failing your API call with a clean exception (which would let apps detect and nag), the platform hands you an *empty stream*: blank frames or silence, plus a system dialog offering the user the chance to re-enable. 🟡 *Exact behaviour varies by device and API level; test with the toggle off rather than assuming an exception path.*

The third piece is delegation. `ACTION_IMAGE_CAPTURE` has existed forever, but it was unreliable because apps depended on the thumbnail in the result `Intent` extras. The `TakePicture` contract fixed the contract shape: *you* supply a `content://` output URI, the camera app writes full-resolution bytes to it, and you get a boolean. No permission, no preview surface, no CameraX dependency.

### 4 · 🏗️ How it works internally

| Signal | Since | Where it lives | What your code sees |
|---|---|---|---|
| Green camera/mic indicator | API 31 | SystemUI, drawn over all windows | Nothing — you cannot detect or suppress it |
| Global camera/mic toggles | API 31 | `SensorPrivacyManager` in `system_server`, surfaced in Quick Settings | Blank frames / silence, plus a system re-enable dialog 🟡 |
| Privacy Dashboard | API 31 | Permission controller | Your package listed against a 24-hour access timeline |
| Clipboard access toast | API 33 | SystemUI | Nothing; but background clipboard reads become visible to the user |
| `FLAG_SECURE` | Long-standing | `WindowManager` → SurfaceFlinger | Screenshot/recents/recording of that window is blocked |

The delegated-capture path is worth walking because the `FileProvider` half is where it goes wrong:

1. You create a file in **your own** `cacheDir`/`filesDir` — never external storage — and wrap it as a `content://` URI via `FileProvider.getUriForFile()`.
2. `TakePicture().launch(uri)` builds `ACTION_IMAGE_CAPTURE` with `EXTRA_OUTPUT` set to that URI and adds `FLAG_GRANT_WRITE_URI_PERMISSION`.
3. ActivityManager records a temporary grant from your UID to the camera app's UID for *that exact URI*, valid for the lifetime of the task.
4. The camera app opens the URI through `ContentResolver`, which reaches your `FileProvider`, which opens the underlying file **as your UID** and returns a file descriptor over Binder. The camera app never learns your path.
5. When the task finishes, the grant lapses. The camera app holding the URI string can no longer open it.

### 5 · Example
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- res/xml/file_paths.xml — narrow by construction. One directory, one purpose.
     A <root-path> here would expose the entire app sandbox through the provider. -->
<paths>
    <cache-path name="captures" path="captures/" />
</paths>
```

```xml
<!-- AndroidManifest.xml -->
<provider
    android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false"
    android:grantUriPermissions="true">
    <meta-data
        android:name="android.support.FILE_PROVIDER_PATHS"
        android:resource="@xml/file_paths" />
</provider>
```

```kotlin
class ReceiptCaptureActivity : ComponentActivity() {

    private var pendingCapture: Uri? = null

    // No CAMERA permission is declared or requested anywhere in this file.
    private val takePicture = registerForActivityResult(
        ActivityResultContracts.TakePicture()
    ) { saved ->
        val uri = pendingCapture
        pendingCapture = null
        if (saved && uri != null) uploadReceipt(uri) else showCaptureFailed()
    }

    // Existing media: the Photo Picker needs no READ_MEDIA_* permission and returns
    // a single-item read grant instead of access to the whole gallery.
    private val pickReceipt = registerForActivityResult(
        ActivityResultContracts.PickVisualMedia()
    ) { uri -> uri?.let(::uploadReceipt) }

    fun onCaptureClicked() {
        val dir = File(cacheDir, "captures").apply { mkdirs() }
        val file = File(dir, "receipt-${System.currentTimeMillis()}.jpg")
        val uri = FileProvider.getUriForFile(this, "$packageName.fileprovider", file)
        pendingCapture = uri
        takePicture.launch(uri)
    }

    fun onChooseExistingClicked() {
        pickReceipt.launch(
            PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly)
        )
    }
}
```

```kotlin
// For screens that genuinely must not be captured. FLAG_SECURE is per-window:
// dialogs, PopupWindows and a Compose ModalBottomSheet in its own window are NOT
// covered by the Activity's flag and must set it themselves.
class CardDetailsActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        window.setFlags(WindowManager.LayoutParams.FLAG_SECURE, WindowManager.LayoutParams.FLAG_SECURE)
        super.onCreate(savedInstanceState)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **A black preview is not always your bug.** With the global camera toggle off, the platform can hand you blank frames rather than an error. Surface a "camera is turned off for all apps" hint instead of a spinner.
- `ACTION_IMAGE_CAPTURE` without `EXTRA_OUTPUT` returns a low-resolution thumbnail in the result extras on many devices and nothing on others. Always pass an output URI — which is exactly what the `TakePicture` contract enforces.
- A `<root-path>` entry in `file_paths.xml` exposes your whole sandbox to any URI you hand out. Use the narrowest element (`cache-path`, `files-path`) and a dedicated subdirectory.
- `FLAG_SECURE` blocks screenshots, recents thumbnails and screen recording. It does not block a second phone pointed at the screen, a rooted device, or accessibility services reading the view tree.
- On API 34+, `FOREGROUND_SERVICE_CAMERA` / `FOREGROUND_SERVICE_MICROPHONE` and the matching `foregroundServiceType` are mandatory for background capture, and the type is enforced.
- CameraX configuration, use cases and lifecycle binding are out of scope here — see [21 · Library Ecosystem](21-library-ecosystem.md). This section is about *whether you should hold the permission at all*.

### 7 · 🧠 Misconceptions
- *"I need storage permission to save a captured photo."* You do not. Write to your own `cacheDir`/`filesDir` and share it as a `content://` URI; write to `MediaStore` if the user should keep it in their gallery.
- *"Indicators mean the platform will stop covert access."* They make it *visible*. A user who is not looking still misses it; the deterrent is reputational, not technical.
- *"`FLAG_SECURE` protects the data."* It protects the *pixels of one window*. The bytes behind them are as exposed as ever.
- *"The Photo Picker is just a nicer gallery intent."* It runs out-of-process and returns a scoped, revocable grant to the selected items only — the permission model is fundamentally different from `READ_MEDIA_IMAGES`.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Delegated capture removes a `dangerous` permission, a Data safety line, and a whole class of review questions | You cannot control capture UI, resolution defaults, or add overlays/guides |
| Photo Picker grants are per-item and revocable; no gallery-wide access | No custom multi-select UX beyond what the contract exposes |
| No CameraX/Camera2 dependency or preview surface lifecycle to manage | An extra process launch (~hundreds of ms) per capture |
| Indicators and toggles apply to your competitors too — they raise the floor | Your app can be silently handed blank frames, which needs its own UI state |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `TakePicture` for avatars, receipts, document attachments | Holding `CAMERA` and building a preview for a one-shot photo 🔴 |
| `PickVisualMedia` for choosing existing photos/videos | `READ_MEDIA_IMAGES` + a custom gallery grid |
| `CAMERA`/`RECORD_AUDIO` when frames or audio are the product: QR scanning, AR, video calls, voice notes | Requesting them speculatively at first launch |
| `FLAG_SECURE` on payment, credential, and health detail screens | `FLAG_SECURE` app-wide — it breaks legitimate user screenshots and support flows |
| A foreground service with the correct `foregroundServiceType` for ongoing capture | Background capture without a service 🔴 — it will not run on modern Android |

### 10 · 🔍 How to observe it
- `adb shell cmd appops get your.package CAMERA RECORD_AUDIO` — including the `duration` and `time` of the last access.
- `adb shell dumpsys media.camera | Select-String your.package` — active camera clients and who evicted whom.
- Device Settings → Privacy → **Privacy Dashboard** → Camera/Microphone — the user's view of your access history.
- Quick Settings camera/mic toggles — flip them off and run your capture path; that state must be tested, not assumed.
- Play **pre-launch report** flags unexpected sensor access on the crawled build.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/risks>
- Android developer guide, *Photo picker*, *Take photos* (`training/camera/photobasics`), and *Privacy dashboard / privacy indicators* in the Android 12 behaviour-changes page — cited by name.
- `androidx.core.content.FileProvider` reference and *Setting up file sharing* — cited by name.

---

## Data at rest: storage scopes and backup

🟢 **Do this:** decide the backup disposition of every file *when you create it*, not after an incident. `noBackupFilesDir` and an explicit `<exclude>` are one line each.

### 1 · In one line
Your app's files are already UID-private and already encrypted at the filesystem level — so the realistic threats to data at rest are **backup exfiltration** (Auto Backup or device transfer carrying a refresh token to an attacker-controlled restore), **after-first-unlock forensic extraction**, and your own code writing secrets somewhere shared.

### 2 · The problem it solves
Auto Backup was enabled by default from Android 6.0 with `allowBackup` defaulting to `true`, and it silently uploads up to 25 MB of your app's data — including `SharedPreferences` — to the user's Google Drive, transparently to you. Combine that with the near-universal habit of storing a long-lived refresh token in `SharedPreferences`, and you get the concrete attack: an attacker with access to the victim's Google account (or, historically 🔵, physical access plus `adb backup`, which required no root at all on pre-Android-6 devices) restores the app onto a device they control and inherits an authenticated session. No exploit, no root, no malware — a supported platform feature used as designed.

### 3 · Why it was designed this way
Auto Backup defaults to on because the alternative — users losing their data on every device upgrade — was a much larger, much more common harm than token theft. The platform's answer was not to disable backup but to make exclusion *declarative and reviewable*: `fullBackupContent` (API 23) and then `dataExtractionRules` (API 31). The split in API 31 is the interesting design decision: cloud backup and **device-to-device transfer** have genuinely different threat models. D2D transfer happens between two physically present devices during setup and is a much stronger channel than a Google Drive blob, so the platform lets you exclude a secret from cloud backup while still transferring it directly — which preserves the good upgrade experience without the exfiltration path.

### 4 · 🏗️ How it works internally

**What is already encrypted.** Android has used **file-based encryption (FBE)** since 7.0, required since 10. Each user has two storage classes: *Device Encrypted* (DE), available from boot, and *Credential Encrypted* (CE), which is unlocked only after the user's first unlock. `filesDir` is CE. So the "encrypt my app's files" story is narrower than it sounds: before first unlock the data is already unreadable, and after first unlock the keys are in memory and an attacker with code execution as your UID sees plaintext regardless. App-level encryption buys you protection against **backup/restore to another device**, **`adb backup`-style extraction on debuggable builds**, and **defence in depth against your own mistakes** — not much more. Be honest about that in design reviews.

**Storage scopes:**

| Location | API | Backed up by default | Removed on uninstall | Right for | Wrong for |
|---|---|---|---|---|---|
| `filesDir` | `context.filesDir` | ✅ (unless excluded) | ✅ | Durable app state | Tokens, unless excluded and wrapped |
| `cacheDir` | `context.cacheDir` | ❌ | ✅ (and evictable under pressure) | Recomputable data | Anything you cannot regenerate |
| `noBackupFilesDir` | `context.noBackupFilesDir` | ❌ never | ✅ | Device-bound tokens, install IDs, Keystore-wrapped blobs | User content the user expects back |
| External app-specific | `getExternalFilesDir()` | ✅ (unless excluded) | ✅ | Large media, offline video | Secrets — historically readable by other apps 🔵 |
| `MediaStore` | `ContentResolver` | user-owned | ❌ | Photos/videos the user keeps | App-private blobs |
| SAF (`ACTION_OPEN_DOCUMENT`) | persisted URI grant | n/a | ❌ | User documents in user-chosen locations | Hidden app state |

**Backup rule files.** API 31+ reads `android:dataExtractionRules`; API 30 and below read `android:fullBackupContent`. If you support both, **you must ship and maintain both**, because the older file is simply ignored on new devices and vice versa. `domain` values are `sharedpref`, `file`, `database`, `external`, `root`, `device_file`, `device_root`.

### 5 · Example
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- res/xml/data_extraction_rules.xml — API 31+.
     Cloud backup must never carry the session; device-to-device transfer is a
     stronger channel, but a refresh token still should not survive a transfer
     the user did not authenticate for, so we exclude it from both. -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="auth.xml" />
        <exclude domain="file" path="session/" />
        <exclude domain="database" path="analytics-queue.db" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="sharedpref" path="auth.xml" />
        <exclude domain="file" path="session/" />
    </device-transfer>
</data-extraction-rules>
```

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- res/xml/backup_rules.xml — API 30 and below. Same intent, different schema.
     Shipping only one of these two files is the most common backup bug. -->
<full-backup-content>
    <exclude domain="sharedpref" path="auth.xml" />
    <exclude domain="file" path="session/" />
</full-backup-content>
```

```xml
<!-- AndroidManifest.xml — declare BOTH; the platform picks by API level. -->
<application
    android:allowBackup="true"
    android:dataExtractionRules="@xml/data_extraction_rules"
    android:fullBackupContent="@xml/backup_rules">
    <!-- … -->
</application>
```

```kotlin
// The simplest correct answer for anything device-bound: put it somewhere Auto
// Backup structurally cannot reach, instead of relying on an exclude rule that a
// later refactor might not update.
class SessionStore(context: Context) {
    private val sessionDir = File(context.noBackupFilesDir, "session").apply { mkdirs() }
    private val tokenFile = File(sessionDir, "refresh.bin")

    // Bytes here are still Keystore-wrapped — see the Keystore section.
    fun write(wrapped: ByteArray) = tokenFile.writeBytes(wrapped)
    fun read(): ByteArray? = tokenFile.takeIf(File::exists)?.readBytes()
    fun clear() { tokenFile.delete() }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`allowBackup="false"` is a blunt instrument.** It also disables device-to-device transfer, which users notice and complain about. Prefer targeted excludes; reserve the global off-switch for apps where restore is meaningless (banking, enterprise MDM).
- Shipping `dataExtractionRules` without `fullBackupContent` leaves API ≤30 devices backing up everything. Both files, or an explicit `minSdk` that makes the old one unnecessary.
- Backup is **not** a guarantee your data comes back — it is best-effort, capped (~25 MB per app for Auto Backup), and skipped for large or frequently-changing files. Never treat restore as a data-migration mechanism.
- A Keystore-wrapped blob that *does* get backed up is useless after restore (the key never left the source device) — which is safe but produces a confusing "logged out with corrupt state" bug unless you detect the failure and clear cleanly.
- Anything under `getExternalFilesDir()` is on a volume with a weaker historical isolation story and is visible to file managers with all-files access. Not for secrets.
- `MODE_WORLD_READABLE`/`MODE_WORLD_WRITEABLE` throw `SecurityException` since API 24 🔵. If you find them in old code, the file they created may still exist on upgraded devices.

### 7 · 🧠 Misconceptions
- *"Encrypting my files protects them from malware on the device."* Malware running as your UID (or as root) sees exactly what your process sees. Encryption at rest protects *bytes at rest*, not a running process.
- *"FBE means I do not need to think about data at rest."* FBE covers the device-lost-while-locked case. It does nothing about backup, and little about after-first-unlock extraction.
- *"`cacheDir` is just a folder I chose to call cache."* The system deletes it under storage pressure, without warning and without your process running.
- *"`allowBackup="false"` is the secure default."* It is the *simple* default. It costs users their data on device upgrade, which is a real harm you are trading against a specific threat.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Targeted excludes cost one XML line and close the highest-impact real-world attack | Two files to maintain while `minSdk` < 31; drift between them is invisible until an incident |
| `noBackupFilesDir` is structurally safe — no rule to forget to update | Data there is genuinely gone on device change; you must design the re-auth flow |
| Cloud/device-transfer split preserves upgrade UX while closing the cloud path | One more concept for reviewers to get right |
| FBE already covers the lost-locked-device case with zero app effort | Encourages the belief that no further work is needed |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `noBackupFilesDir` for tokens, install IDs and any device-bound secret | `SharedPreferences` in the default backed-up location for a refresh token 🔴 |
| Explicit `<exclude>` for a file you must keep in `filesDir` | Relying on "we don't back up much anyway" |
| `allowBackup="false"` for banking/enterprise apps where restore is a liability | As a reflex on a consumer app — you are deleting user data on upgrade |
| `MediaStore` for user-owned photos; SAF for user-chosen documents | External app-specific storage for anything sensitive |
| Room/DataStore in `filesDir` with excludes for the sensitive tables | Encrypting *everything* "to be safe" — measure the CPU and startup cost first |

### 10 · 🔍 How to observe it
- `adb shell dumpsys package your.package | Select-String -Context 0,3 "backup"` — the effective backup agent and enabled state.
- `adb shell bmgr list transports`, `adb shell bmgr backupnow your.package`, then wipe and restore on a test device — the only way to actually verify your exclude rules.
- **Analyze APK** → `res/xml/` — confirms which rule files shipped, after manifest merging.
- `adb shell run-as your.package ls -la files no_backup cache` — on a debuggable build, what is actually where.
- `adb shell cmd device_config get storage_native_boot …` and `dumpsys storaged` for volume-level context.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/risks>
- Android developer guide, *Back up user data with Auto Backup*, *Configure data backup and restore*, and the `<data-extraction-rules>` element reference — cited by name.
- AOSP *File-Based Encryption* (source.android.com) — cited by name.

---

## Android Keystore

🟢 **Do this:** use Keystore to hold a *key that wraps* your secret, keep the ciphertext in ordinary app storage, and check `KeyInfo` for the security level rather than assuming hardware backing.

### 1 · In one line
Android Keystore generates and uses keys inside a separate system process — and, on nearly all modern devices, inside the **TEE** or a discrete **StrongBox** secure element — so raw key material never enters your app's address space. An attacker who fully owns your process can still ask Keystore to use that key while they control the app; what they cannot do is extract the key bytes themselves.

### 2 · The problem it solves
Before Keystore, an app that wanted to encrypt local data had to have the key somewhere: hardcoded in the APK (extractable with `strings`), derived from a device identifier (recoverable by anyone who can read the same identifier), or derived from a user password (which most apps did not have). Every scheme reduced to "the key is next to the ciphertext", which is not encryption, it is obfuscation. Worse, there was no way to bind a cryptographic operation to *user presence* — no way to say "this signature may only happen within 30 seconds of a fingerprint".

### 3 · Why it was designed this way
The design decision is **move the operation, not the key**. Rather than handing your process a key to use, Keystore keeps the key and exposes an *operation handle*: you feed plaintext in and get ciphertext out, across a process (and often a hardware) boundary. That single inversion is what makes "the attacker owns your process but cannot steal the key" true. Authorizations — purposes, block modes, digests, padding, user-auth requirements, validity windows, usage counts — are bound **at generation time and are immutable**, because a mutable authorization would just be another thing an attacker with your process could change. StrongBox exists because the TEE shares the main CPU and its attack surface; a separate chip with its own CPU, RAM, secure storage and true RNG resists physical and side-channel attacks the TEE cannot.

### 4 · 🏗️ How it works internally

| Layer | Role |
|---|---|
| `java.security.KeyStore` with provider `"AndroidKeyStore"` | JCA façade; entries are aliases, never key bytes |
| `keystore2` / Keystore daemon | System process that owns the key blobs and enforces per-app namespacing |
| KeyMint HAL (formerly Keymaster) | TEE implementation performing the crypto; returns operation handles |
| StrongBox KeyMint | Optional discrete secure element: own CPU, secure storage, true RNG, secure timer, tamper resistance |
| Gatekeeper / BiometricManager | Issues hardware auth tokens that KeyMint verifies for `setUserAuthenticationRequired` keys |

Call path for an authenticated decrypt:

1. `KeyGenerator.getInstance("AES", "AndroidKeyStore").init(spec)` sends the authorization list to `keystore2` → KeyMint. Key material is created **in** the TEE/SE (or in software on a device without hardware support) and never returned.
2. `Cipher.getInstance("AES/GCM/NoPadding").init(DECRYPT_MODE, key, GCMParameterSpec(...))` asks KeyMint to begin an operation. For a key with `setUserAuthenticationRequired(true)`, KeyMint checks for a valid hardware auth token; if none exists, `init` throws `UserNotAuthenticatedException`.
3. Your app runs `BiometricPrompt`, the biometric subsystem produces a signed auth token, and KeyMint accepts operations within the configured window.
4. `doFinal()` streams ciphertext to the secure world and plaintext back. **Plaintext is in your process; the key never is.**
5. `KeyInfo.getSecurityLevel()` (API 31+) reports `SECURITY_LEVEL_SOFTWARE`, `…TRUSTED_ENVIRONMENT` or `…STRONGBOX` — the honest answer to "is this actually hardware-backed on this device?"

**Key attestation** asks the device to produce a certificate chain, rooted in a Google-signed attestation key, that describes the key's authorizations and the device's boot state. Your *server* validates the chain — that is the whole point, since a client-side check of an attestation certificate proves nothing. The challenge (max 128 bytes) binds the attestation to a specific server request.

> 🌍 **Real-world analogy:** Think of **TEE vs StrongBox Keystore** like **a locked safe inside the hotel manager's office (TEE)** versus **an independent Swiss bank vault across the street with its own armed guards and backup generator (StrongBox)**:
> - In both cases, your app only holds a **claim ticket** (`KeyStore` alias `"session_wrapping_key_v1"`), never the physical key.
> - The **TEE (Trusted Execution Environment)** runs on the same main SoC processor as Android but in an isolated hardware mode (ARM TrustZone).
> - **StrongBox** is a physically separate security coprocessor (like Google Titan M2) with its own CPU, RAM, true random-number generator, and physical tamper sensors.

**Step-by-step dry run — tracing a biometric-bound Keystore key lifecycle across App Process, `keystore2`, Biometrics, and KeyMint (TEE/StrongBox):**

| Step & Event | App Process (Untrusted UID) | `keystore2` System Daemon & Biometric Subsystem | KeyMint HAL (TEE / StrongBox Hardware) | Result / Exception if violated |
|---|---|---|---|---|
| **1 · Key generation (`KeyGenerator.generateKey()`)** | Passes `KeyGenParameterSpec` (`AES-256-GCM`, `userAuthRequired = true`, `timeout = 30s`, `invalidatedByBiometricEnrollment = true`). | `keystore2` namespaces the alias by `(UID, alias)` and forwards parameters to KeyMint. | Generates 256-bit AES key inside hardware RNG, binds immutable authorization tags (including current biometric Secure User ID `SID`), and returns an **encrypted key blob** wrapped by the hardware root key. | `keystore2` writes the encrypted key blob to disk; app receives a `SecretKey` handle containing **0 key bytes**. |
| **2 · Unauthenticated decrypt attempt (`Cipher.init`)** | Calls `cipher.init(DECRYPT_MODE, secretKey, gcmSpec)` before user has authenticated. | `keystore2` loads the encrypted blob and asks KeyMint to open an operation handle, passing cached auth tokens. | KeyMint checks for a `HardwareAuthToken` signed within the last `30s` matching the key's required `SID`. None found! | 💥 Throws **`UserNotAuthenticatedException`** back to the app process. |
| **3 · Biometric authentication (`BiometricPrompt.authenticate`)** | Shows system `BiometricPrompt` UI. | Fingerprint sensor matches template inside TEE; the biometric HAL's trusted app in the TEE (or `Gatekeeper` for PIN/pattern/password) signs a timestamped `HardwareAuthToken` with the shared HMAC key and delivers it to `keystore2`. | Hardware clock timestamp & `SID` recorded in the signed token. | App receives `onAuthenticationSucceeded()` callback. |
| **4 · Authorised decrypt (`Cipher.init` + `doFinal`)** | Retries `cipher.init(...)` and passes `iv + ciphertext` to `cipher.doFinal()`. | `keystore2` attaches the fresh `HardwareAuthToken` to the KeyMint `begin()` / `finish()` calls. | KeyMint verifies the token's HMAC + `< 30s` timestamp, unwraps the key blob in secure RAM, verifies the 128-bit GCM auth tag, and returns plaintext. | ✅ App receives decrypted `ByteArray` in memory; raw AES key never left TEE/StrongBox. |
| **5 · User enrolls a new fingerprint in OS Settings** | App later calls `cipher.init(...)` with the existing alias. | OS biometric subsystem updates the enrolled template set, rotating the biometric Secure User ID (`SID_new ≠ SID_old`). | KeyMint sees the key blob's bound `SID_old` no longer matches the device's active `SID_new` and permanently refuses to unwrap the blob. | 💥 Throws **`KeyPermanentlyInvalidatedException`**. App catches it, calls `keyStore.deleteEntry(alias)`, clears old ciphertext, and asks user to sign in once to mint a fresh key. |

### 5 · Example
```kotlin
private const val SESSION_KEY_ALIAS = "session_wrapping_key_v1"

// Symmetric wrapping key. AES-GCM, 256-bit, requires recent strong authentication.
// Every authorization here is frozen at generation time and cannot be relaxed later.
fun getOrCreateSessionKey(): SecretKey {
    val keyStore = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
    (keyStore.getEntry(SESSION_KEY_ALIAS, null) as? KeyStore.SecretKeyEntry)
        ?.let { return it.secretKey }

    val spec = KeyGenParameterSpec.Builder(
        SESSION_KEY_ALIAS,
        KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
    )
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setKeySize(256)
        .setUserAuthenticationRequired(true)
        // API 30+: (timeoutSeconds, allowed authenticator types).
        // timeout 0 would mean "one authentication per single use" (CryptoObject).
        .setUserAuthenticationParameters(
            30,
            KeyProperties.AUTH_BIOMETRIC_STRONG or KeyProperties.AUTH_DEVICE_CREDENTIAL
        )
        // Enrolling a new fingerprint invalidates this key: an attacker who knows
        // the PIN cannot enrol their own biometric and inherit the session.
        .setInvalidatedByBiometricEnrollment(true)
        .build()

    return KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        .apply { init(spec) }
        .generateKey()
}

// Encrypt: let the provider generate the IV. Passing your own is rejected under the
// default IND-CPA requirement, and reusing an IV with GCM is catastrophic.
fun wrap(plaintext: ByteArray): ByteArray {
    val cipher = Cipher.getInstance("AES/GCM/NoPadding")
        .apply { init(Cipher.ENCRYPT_MODE, getOrCreateSessionKey()) }
    return cipher.iv + cipher.doFinal(plaintext)   // iv is 12 bytes for GCM
}

fun unwrap(blob: ByteArray): ByteArray {
    val cipher = Cipher.getInstance("AES/GCM/NoPadding").apply {
        init(
            Cipher.DECRYPT_MODE,
            getOrCreateSessionKey(),
            GCMParameterSpec(128, blob, 0, 12)
        )
    }
    return cipher.doFinal(blob, 12, blob.size - 12)
}
```

```kotlin
// Asymmetric, attested, StrongBox-preferred with a mandatory fallback.
// StrongBox is optional hardware: FEATURE_STRONGBOX_KEYSTORE tells you it exists,
// but a specific algorithm/size combination can still be unsupported, which
// surfaces as StrongBoxUnavailableException at generation time.
@RequiresApi(Build.VERSION_CODES.P)
fun createAttestedDeviceKey(alias: String, serverChallenge: ByteArray): KeyPair {
    fun spec(strongBox: Boolean) = KeyGenParameterSpec.Builder(
        alias,
        KeyProperties.PURPOSE_SIGN or KeyProperties.PURPOSE_VERIFY
    )
        .setAlgorithmParameterSpec(ECGenParameterSpec("secp256r1"))
        .setDigests(KeyProperties.DIGEST_SHA256)
        .setAttestationChallenge(serverChallenge)  // ≤ 128 bytes, binds attestation to a request
        .setIsStrongBoxBacked(strongBox)
        .build()

    val generator = KeyPairGenerator.getInstance(
        KeyProperties.KEY_ALGORITHM_EC, "AndroidKeyStore"
    )
    return try {
        generator.initialize(spec(strongBox = true))
        generator.generateKeyPair()
    } catch (e: StrongBoxUnavailableException) {
        Log.i("Keystore", "StrongBox unavailable for EC P-256; falling back to TEE", e)
        generator.initialize(spec(strongBox = false))
        generator.generateKeyPair()
    }
}

// Report, don't assume. On a device without hardware support this returns
// SECURITY_LEVEL_SOFTWARE and your threat model changes accordingly.
@RequiresApi(Build.VERSION_CODES.S)
fun securityLevelOf(key: SecretKey): Int =
    (SecretKeyFactory.getInstance(key.algorithm, "AndroidKeyStore")
        .getKeySpec(key, KeyInfo::class.java) as KeyInfo).securityLevel
```

### 6 · ⚠️ Caveats & gotchas
- **Keys are invalidated by lock-screen changes.** Removing the screen lock, or (with `setInvalidatedByBiometricEnrollment(true)`) enrolling a new biometric, permanently invalidates auth-bound keys. Subsequent use throws `KeyPermanentlyInvalidatedException` — catch it, delete the alias, clear the wrapped data and re-authenticate. Apps that do not handle this ship a permanent crash loop for the subset of users who changed their fingerprint.
- **Keystore blobs do not survive backup/restore.** They are device-bound by design. Restoring an app to a new device leaves ciphertext with no key. Detect and clear, rather than crashing on a decrypt failure.
- StrongBox supports a restricted algorithm set (RSA-2048, AES-128/256, ECDSA/ECDH P-256, HMAC-SHA256, 3DES). Ask for something outside it and you get `StrongBoxUnavailableException` — always code the fallback.
- StrongBox operations are noticeably slower than TEE operations (a discrete low-power chip over a serial bus). Do not put StrongBox on a hot path; use it for a wrapping key or a signing key, not per-row encryption. 🟡 *Latency is device-specific — measure.*
- `setUnlockedDeviceRequired(true)` had real bugs on Android 12–14 (keys deleted when the lock screen was removed; biometric unlock not re-authorising). Prefer it only on API 35+, or combine it with `setUserAuthenticationRequired(true)` which is unaffected by the first two.
- Never supply your own IV for GCM. The default `setRandomizedEncryptionRequired(true)` rejects caller IVs on encryption precisely because IV reuse under GCM leaks the authentication key.
- Concurrency: Keystore operation slots are a finite resource. Sharing one `Cipher` across threads produces sporadic, hard-to-reproduce failures.

### 7 · 🧠 Misconceptions
- *"Keystore stores my token."* It stores **keys**. Store the token as ciphertext in ordinary app storage and keep only the wrapping key in Keystore. Keystore is not a general-purpose secret store and has no size guarantees for arbitrary data.
- *"Keystore keys are always hardware-backed."* They are hardware-backed *when the device supports the requested key configuration*. `KeyInfo.getSecurityLevel()` is the only honest answer, and it can say `SECURITY_LEVEL_SOFTWARE`.
- *"Key attestation proves my app is genuine."* It attests the *key and the device boot state*. App identity and integrity is the Play Integrity API's job, and both must be verified server-side.
- *"`setUserAuthenticationRequired` makes the data unreadable without a fingerprint."* It makes the *key operation* require recent authentication. Anything you already decrypted into memory is unaffected.
- *"TEE and StrongBox are the same thing with different names."* The TEE is a mode of the main CPU; StrongBox is a separate chip with its own CPU, storage and RNG. Different attack surface, different performance.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Key material is non-exportable even from a fully compromised app process | Every operation crosses a process (and usually a hardware) boundary — orders of magnitude slower than in-process AES |
| Authorizations are immutable and enforced outside your app | Immutable also means unfixable: a wrong `KeyGenParameterSpec` requires a new alias and a data migration |
| `setUserAuthenticationRequired` gives cryptographic, not cosmetic, biometric gating | `KeyPermanentlyInvalidatedException` and `UserNotAuthenticatedException` are mandatory error paths, not edge cases |
| StrongBox resists physical attacks the TEE does not | Optional hardware, restricted algorithms, materially slower — always needs a fallback path |
| Attestation gives a server-verifiable statement about the key and device | Requires backend certificate-chain validation and revocation handling |
| No dependency: it is the platform | 🟡 OEM KeyMint quality varies; obscure failures on specific devices are a real support cost |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| A wrapping key for a refresh token or local database key | Storing the token *in* Keystore as if it were a vault |
| `setUserAuthenticationRequired` + `BiometricPrompt` for "unlock to pay/view" | A biometric check whose result is only a boolean in your code 🔺 — trivially patched out |
| StrongBox for a long-lived device identity or signing key | StrongBox for per-record encryption on a scroll path |
| Attestation when a server must trust a device-bound key | Attestation as an anti-piracy check — see [Anti-tamper & integrity](#anti-tamper--integrity) |
| Software fallback on devices reporting `SECURITY_LEVEL_SOFTWARE` | Refusing to run — you will lock out a long tail of real users |

### 10 · 🔍 How to observe it
- `KeyInfo.getSecurityLevel()` (API 31+) or `isInsideSecureHardware()` on older targets — hardware backing, per key, per device.
- `context.packageManager.hasSystemFeature(PackageManager.FEATURE_STRONGBOX_KEYSTORE)` — StrongBox presence before you try.
- `adb shell cmd package has-feature android.hardware.strongbox_keystore` — the same check from the shell, useful in a device matrix script.
- `adb logcat -s keystore2:* KeyMint:*` — Keystore daemon errors that surface in your app as opaque `ProviderException`s.
- Parse the attestation certificate chain from `KeyStore.getCertificateChain(alias)` and decode the attestation extension **on your server** to see the enforced authorization list.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/keystore>
- <https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder>
- Android developer guide, *Verify hardware-backed key pairs with key attestation*, and AOSP *Hardware-backed Keystore* / *StrongBox* (source.android.com) — cited by name.
- Biometric prompt integration is covered in [23 · Authentication & Identity](23-authentication-and-identity.md).

---

## Encrypted storage libraries

🟢 **Do this:** for new code, wrap your own bytes with a Keystore key behind a DataStore `Serializer`. Do not start a new integration with `EncryptedSharedPreferences`.

### 1 · In one line
`androidx.security:security-crypto` — `EncryptedSharedPreferences` and `EncryptedFile` — is **deprecated**; the replacement path is DataStore (Proto or a typed JSON serializer) with encryption applied in a `Serializer`, using an Android Keystore key directly or Google **Tink** for key management, and SQLCipher for whole-database encryption under Room.

### 2 · The problem it solves
Writing AES-GCM correctly by hand is a minefield: IV generation and uniqueness, authentication tags, key rotation, atomic replacement of a file mid-write, and thread safety. `EncryptedSharedPreferences` (2019) packaged all of that behind the `SharedPreferences` interface so that migrating an app was a one-line change — deterministic AES-SIV for keys so lookups still work, AES-GCM for values, and a Keystore-backed master key. It solved a genuine problem and was widely adopted.

### 3 · Why it was designed this way
Two structural problems finished it. First, it inherited `SharedPreferences`' **synchronous, main-thread-blocking** API: every read decrypts, and the first read of a file decrypts *everything*, on whatever thread you called it from — with a Keystore round-trip per operation. That is the same design flaw that produced DataStore as the replacement for `SharedPreferences` generally (see [11 · Data & Persistence](11-data-and-persistence.md)); layering crypto on top made it worse, not better. Second, it shipped a bundled, shaded Tink, which produced a long tail of R8/ProGuard and protobuf conflicts, and it had no clean key-rotation story. The AndroidX team's answer was to stop maintaining a crypto-flavoured wrapper over a deprecated API and point apps at the composable pieces instead: Keystore for the key, Tink if you want managed AEAD and rotation, DataStore for async, transactional, corruption-safe persistence.

> 🟡 *Verify the exact deprecation wording and any successor artifact against the current AndroidX security release notes before writing a migration ADR; the artifact still resolves and still works, so this is a "stop starting" rather than a "stop using" decision.*

### 4 · 🏗️ How it works internally

| Option | Key management | API shape | Status |
|---|---|---|---|
| `EncryptedSharedPreferences` | `MasterKey` (Keystore AES-256-GCM) wrapping Tink keysets; AES-SIV for pref keys, AES-GCM for values | Synchronous `SharedPreferences` | 🔴 Deprecated |
| `EncryptedFile` | Same `MasterKey`; Tink streaming AEAD | `openFileInput`/`openFileOutput` streams | 🔴 Deprecated |
| DataStore + Keystore `Cipher` in a `Serializer` | You own the alias and the authorizations | `suspend` + `Flow`, transactional writes | 🟢 Recommended |
| DataStore + Tink `Aead` | Tink keyset, itself wrapped by a Keystore key; supports rotation | Same, plus managed rotation | 🟢 When you need rotation/AAD |
| SQLCipher under Room | Passphrase-derived key (PBKDF2), page-level encryption | `openHelperFactory` on `Room.databaseBuilder` | 🟠 Whole-database only |

Why the `Serializer` is the right seam: DataStore already guarantees a single writer, atomic file replacement via a temp file plus rename, and a `Flow` that re-emits on change. Encryption plugged in at the `Serializer` inherits all of that for free — no partially-written ciphertext, no torn reads, no main-thread decryption. Encryption bolted on *around* a storage API has to reimplement each of those.

**SQLCipher** encrypts the SQLite file at page level, so indexes, WAL and free pages are covered too — the thing application-level column encryption cannot do. The cost is real: every page read decrypts, so cold queries are measurably slower and the memory profile changes. It also does nothing about rows already materialised in your process; a `Cursor`'s contents and Room's returned objects are plaintext in RAM.

### 5 · Example
```kotlin
// 🟢 The replacement path: DataStore + an Android Keystore key, applied in the
// Serializer so writes stay atomic and reads stay off the main thread.
@Serializable
data class SessionState(
    val refreshToken: String = "",
    val expiresAtEpochSeconds: Long = 0L
)

class KeystoreSessionSerializer(
    private val keyProvider: () -> SecretKey
) : Serializer<SessionState> {

    override val defaultValue = SessionState()

    override suspend fun readFrom(input: InputStream): SessionState {
        val bytes = input.readBytes()
        if (bytes.isEmpty()) return defaultValue
        return try {
            val cipher = Cipher.getInstance(TRANSFORMATION).apply {
                init(
                    Cipher.DECRYPT_MODE,
                    keyProvider(),
                    GCMParameterSpec(TAG_BITS, bytes, 0, IV_BYTES)
                )
            }
            val plaintext = cipher.doFinal(bytes, IV_BYTES, bytes.size - IV_BYTES)
            Json.decodeFromString(plaintext.decodeToString())
        } catch (e: GeneralSecurityException) {
            // Key invalidated by a lock-screen change, or the blob was restored from
            // a backup onto a device whose Keystore never had this key. Neither is
            // recoverable: fail to the signed-out state instead of crash-looping.
            throw CorruptionException("session blob is undecryptable", e)
        }
    }

    override suspend fun writeTo(t: SessionState, output: OutputStream) {
        val cipher = Cipher.getInstance(TRANSFORMATION)
            .apply { init(Cipher.ENCRYPT_MODE, keyProvider()) }
        output.write(cipher.iv)                       // provider-generated, 12 bytes
        output.write(cipher.doFinal(Json.encodeToString(t).encodeToByteArray()))
    }

    private companion object {
        const val TRANSFORMATION = "AES/GCM/NoPadding"
        const val IV_BYTES = 12
        const val TAG_BITS = 128
    }
}

// DataStore handles the CorruptionException above via the corruption handler,
// and guarantees a single writer per file across the process.
val Context.sessionStore: DataStore<SessionState> by dataStore(
    fileName = "session.pb",
    serializer = KeystoreSessionSerializer(::getOrCreateSessionKey),
    corruptionHandler = ReplaceFileCorruptionHandler { SessionState() }
)
```

```kotlin
// 🔵 The legacy shape, for reading an existing integration during migration.
// The 5-argument overload taking Context first is the modern one; the older
// overload taking a master-key alias String is deprecated.
@Suppress("DEPRECATION")
fun legacyEncryptedPrefs(context: Context): SharedPreferences {
    val masterKey = MasterKey.Builder(context)
        .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
        .build()
    return EncryptedSharedPreferences.create(
        context,
        "secure_prefs",
        masterKey,
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
    )
}

// Migration: read once, write to DataStore, then clear. Do it lazily on first
// access rather than at startup — decrypting the whole prefs file blocks.
suspend fun migrateSession(context: Context) {
    val legacy = legacyEncryptedPrefs(context)
    val token = legacy.getString("refresh_token", null) ?: return
    context.sessionStore.updateData { it.copy(refreshToken = token) }
    legacy.edit().remove("refresh_token").apply()
}
```

> **SQLCipher for Room:** SQLCipher for Android ships a `SupportSQLiteOpenHelper.Factory` that you pass to `Room.databaseBuilder(...).openHelperFactory(...)` along with a passphrase (which you should derive from, or wrap with, a Keystore key rather than hardcode). 🟡 *The artifact coordinates and factory class name changed between the older `net.zetetic:android-database-sqlcipher` and the current `net.zetetic:sqlcipher-android` — verify against the SQLCipher release notes rather than copying a snippet from an old blog post.*

### 6 · ⚠️ Caveats & gotchas
- **`EncryptedSharedPreferences` blocks.** `getString()` decrypts synchronously; the first access loads and decrypts the file. Calling it in `Application.onCreate()` or during composition is a measurable startup and jank regression.
- It is **not multi-process safe**. Two processes (a `:remote` service, a widget provider) writing the same encrypted prefs file corrupts it.
- A Keystore key invalidated by a lock-screen change makes every stored value undecryptable. Without a `CorruptionException`/`ReplaceFileCorruptionHandler` path you get a crash loop at startup — the single most common production failure of encrypted local storage.
- Backing up an encrypted blob whose key is device-bound produces "restored but broken" state. Exclude it (see [Data at rest](#data-at-rest-storage-scopes-and-backup)) or handle the decrypt failure as sign-out.
- Encryption **does not** protect against a compromised process, an attacker with your UID, or a screen-reading accessibility service. It protects bytes on disk.
- Adding Tink adds a protobuf-shaded dependency and R8 keep rules; budget for the APK size and a `-keep` review.
- SQLCipher changes query latency and memory. Benchmark before committing a large existing database to it.

### 7 · 🧠 Misconceptions
- *"`EncryptedSharedPreferences` makes my token safe."* It makes the token unreadable *at rest*. On a rooted device, or from any code running as your UID, decryption is one call away because the key is available to your app by construction.
- *"Deprecated means it stops working."* The artifact resolves and functions. Deprecated means no new features, no active maintenance, and no reason to start a new integration with it.
- *"Encrypting the database means encrypting the data."* SQLCipher encrypts *pages*. Rows in a `Cursor`, in Room entities, in your `ViewModel` and in a heap dump are plaintext.
- *"DataStore is encrypted."* It is not. Encryption is something you add in a `Serializer`; DataStore supplies atomicity, a single writer and `Flow`, not confidentiality.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| DataStore + Keystore: async, single-writer, atomic, corruption-handled, no extra dependency | You write the `Serializer` and own IV/tag/format decisions — about 30 lines that must be right |
| Tink adds managed key rotation and AAD binding | ~hundreds of KB plus shaded protobuf and R8 keep rules |
| `EncryptedSharedPreferences` still migrates an existing app in one line | Blocking API, no multi-process support, deprecated, and no rotation story |
| SQLCipher covers indexes, WAL and free pages — everything column encryption misses | Per-page decrypt cost on every cold read; a real latency and memory change |
| Keystore invalidation forces you to design the re-auth path | If you skip it, the failure is a startup crash loop, not a graceful degradation |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| DataStore + Keystore `Serializer` for a small number of secrets (tokens, keys, device identity) | `EncryptedSharedPreferences` in new code 🔴 |
| Tink `Aead` when you need key rotation or associated-data binding | Tink for a single static key — Keystore alone is smaller and simpler |
| SQLCipher when a regulator or customer contract requires database-level encryption | SQLCipher "for safety" on a cache database — pay the cost only for a reason |
| Keeping the existing `EncryptedSharedPreferences` integration on a stable, low-change app | A rushed migration with no data-loss plan — the failure mode is silent sign-out for every user |
| Plain DataStore/Room for non-sensitive data | Encrypting everything; you are buying latency, not security |

### 10 · 🔍 How to observe it
- `adb shell run-as your.package cat files/session.pb | Format-Hex` (debuggable build) — if you can read a token, the encryption is not where you think it is.
- Android Studio **Profiler → CPU**, record app startup — synchronous `EncryptedSharedPreferences` decryption shows up as a main-thread block with Keystore frames.
- **App Inspection → Database Inspector** — it cannot open a SQLCipher database, which is a quick confirmation the encryption is active.
- `./gradlew :app:dependencies --configuration releaseRuntimeClasspath` — whether Tink arrived transitively and in what version.
- Force key invalidation: change the device screen lock, then relaunch. The correct behaviour is a clean sign-out, not a crash.

### 11 · 📚 References
- <https://developer.android.com/jetpack/androidx/releases/security>
- <https://developer.android.com/reference/androidx/security/crypto/EncryptedSharedPreferences>
- <https://developer.android.com/privacy-and-security/keystore>
- Google Tink documentation, and the AndroidX DataStore guide — cited by name; DataStore internals are covered in [11 · Data & Persistence](11-data-and-persistence.md).

---

## Data in transit: TLS and Network Security Config

🟢 **Do this:** ship `cleartextTrafficPermitted="false"` in the base config, put your proxy CA in `debug-overrides`, and treat certificate pinning as an *operational* decision, not a security one.

### 1 · In one line
Network Security Config is a declarative XML policy — cleartext, trust anchors, debug-only CAs, certificate transparency, pinning, and (API 37) Encrypted Client Hello — that the platform enforces below your networking library, so it cannot be bypassed by a build flavour or a forgotten `if (BuildConfig.DEBUG)`.

### 2 · The problem it solves
Before API 24, the standard way to make a debug proxy work was to install a trust-all `X509TrustManager` or a hostname verifier that returned `true`, guarded by a debug flag. That pattern has shipped to production more times than anyone can count, and it turns every coffee-shop Wi-Fi into a full man-in-the-middle. Worse, until Android 7.0 apps trusted the **user-installed CA store** by default, which meant any app-analysis tool, any enterprise MDM, and any user tricked into installing a profile could transparently read every app's traffic.

### 3 · Why it was designed this way
Two decisions. First, **move trust policy out of code**: a declarative file cannot be reached by a conditional, is reviewable in a diff, and is enforced by the platform's TLS stack rather than by whichever HTTP client a given module happens to use. Second, `debug-overrides` is keyed to `android:debuggable`, which build tools set automatically and which **app stores refuse to accept** — so the debug-only trust anchor is structurally unable to reach production. That is a stronger guarantee than any code-level flag, because it does not depend on the developer remembering anything.

The user-CA change in API 24 was the other half: apps targeting Android 7.0+ trust only the *system* CA store by default. An enterprise or debugging CA installed by the user no longer silently applies. Apps targeting Android 6.0 and lower still trust the user store — which is why an ancient `targetSdk` is itself a transport-security problem.

### 4 · 🏗️ How it works internally

`ApplicationInfo.networkSecurityConfigRes` points at the XML; the framework parses it into a policy object consulted by the platform TLS implementation (**Conscrypt**, a BoringSSL-backed JCA provider). OkHttp, Retrofit, `HttpURLConnection`, WebView and Cronet all end up in Conscrypt, so the policy applies uniformly.

| Element | Effect | Caveat |
|---|---|---|
| `cleartextTrafficPermitted="false"` | `NetworkOnMainThreadException`-style hard failure on any `http://` request | Some SDK endpoints and OEM captive-portal flows still use cleartext; scope with `domain-config` rather than globally re-enabling |
| `<trust-anchors><certificates src="system"/>` | Platform CA store only | `src="user"` re-enables user CAs — 🔴 in release |
| `<debug-overrides>` | Extra anchors trusted **only** when `android:debuggable="true"` | Cannot ship to Play; the safest way to run Charles/Proxyman/mitmproxy |
| `<certificateTransparency enabled="…">` | Requires certificates to be in public CT logs | Available from **API 36**; on Android 16 it is **disabled by default and opted into** with `enabled="true"`. CT verification is **not** performed on connections using custom trust anchors |
| `<pin-set>` | Restricts a domain to specific SPKI hashes | Availability risk; see below |
| Encrypted Client Hello | Encrypts the SNI in the TLS handshake | **API 37+**, and only takes effect if your networking library has adopted ECH |

**Pinning** deserves its own paragraph because it is the most commonly over-applied control in mobile security. A pin binds a domain to the SHA-256 hash of a certificate's Subject Public Key Info. It removes the "any of ~150 public CAs can mint a certificate for your domain" risk. It also means that if your certificate is rotated, your CDN changes its chain, or you must re-key after an incident, **every installed client stops working and the fix requires an app update through review**. Certificate Transparency now covers much of the original threat (mis-issuance becomes publicly detectable), and short-lived tokens plus server-side anomaly detection cover more. Pin when you have first-party control of the endpoint, a rotation runbook, backup pins for the *next* key, an expiry date on the pin set, and telemetry that tells you before users do. Otherwise do not.

### 5 · Example
```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- res/xml/network_security_config.xml -->
<network-security-config>

    <!-- No cleartext anywhere, system anchors only. This is the whole baseline. -->
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>

    <!-- One legacy partner endpoint that is still HTTP, scoped as narrowly as
         possible instead of weakening the base config. -->
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="false">legacy-callback.partner.example</domain>
    </domain-config>

    <!-- Pinning, with a backup pin for the next key and a hard expiry so a
         forgotten pin set fails open rather than bricking the app forever. -->
    <domain-config>
        <domain includeSubdomains="true">api.example.com</domain>
        <pin-set expiration="2027-06-30">
            <pin digest="SHA-256">k3aBcD1eFgHiJkLmNoPqRsTuVwXyZ0123456789abcd=</pin>
            <pin digest="SHA-256">Qw8ErTyUiOpAsDfGhJkLzXcVbNm0123456789abcdef=</pin>
        </pin-set>
    </domain-config>

    <!-- Trusted ONLY when android:debuggable=true. Play rejects debuggable APKs,
         so this cannot reach production regardless of build-script mistakes. -->
    <debug-overrides>
        <trust-anchors>
            <certificates src="@raw/debug_proxy_ca" />
            <certificates src="system" />
        </trust-anchors>
    </debug-overrides>

</network-security-config>
```

```xml
<!-- AndroidManifest.xml -->
<application android:networkSecurityConfig="@xml/network_security_config">
    <!-- … -->
</application>
```

```kotlin
// 🔴 The pattern that keeps shipping to production. There is no safe version of
// this: the flag is in code, and code gets refactored, inlined and copy-pasted.
val unsafe = OkHttpClient.Builder()
    .sslSocketFactory(trustAllFactory(), trustAllManager())
    .hostnameVerifier { _, _ -> true }
    .build()

// 🟢 Nothing in code. Trust policy lives in XML; the client stays boring.
val client = OkHttpClient.Builder()
    .addInterceptor(AuthInterceptor(tokenProvider))
    .eventListener(object : EventListener() {
        // Observability instead of overrides: see the negotiated protocol and the
        // chain the platform actually accepted, without weakening anything.
        override fun secureConnectEnd(call: Call, handshake: Handshake?) {
            Log.d("TLS", "cipher=${handshake?.cipherSuite} tls=${handshake?.tlsVersion}")
        }
    })
    .build()

// If you pin, pin in ONE place. Duplicating pins in both NSC and OkHttp means a
// rotation must land in two files, and missing one is an outage.
val pinnedClient = OkHttpClient.Builder()
    .certificatePinner(
        CertificatePinner.Builder()
            .add("api.example.com", "sha256/k3aBcD1eFgHiJkLmNoPqRsTuVwXyZ0123456789abcd=")
            .add("api.example.com", "sha256/Qw8ErTyUiOpAsDfGhJkLzXcVbNm0123456789abcdef=")
            .build()
    )
    .build()
```

> The pin digests above are illustrative placeholders. Real pins are produced from your own certificate chain — OkHttp will print the correct expected pins in the `SSLPeerUnverifiedException` message when a pin mismatches, which is the intended way to obtain them.

### 6 · ⚠️ Caveats & gotchas
- **Pinning failures are indistinguishable from an outage to your users** and cannot be fixed remotely. Always set `expiration` on a `<pin-set>` so a forgotten pin degrades to normal TLS instead of a permanent brick.
- Pin the **SPKI**, and include the backup key you will rotate to. Pinning a leaf certificate guarantees an incident at renewal.
- Pinning a CDN or third-party endpoint you do not control is close to guaranteed breakage — they rotate on their schedule, not yours.
- CT is **not** verified on connections that use custom trust anchors, so adding a corporate CA silently disables it for that domain.
- `debug-overrides` requires `android:debuggable="true"`. It does nothing in a release build, which is the point, and which is why "my proxy works in debug but not on the release candidate" is expected behaviour, not a bug.
- Cleartext blocking can break third-party SDKs at runtime, in code paths you do not own. Test the *release* config against every SDK-driven flow, not just your own API.
- WebView and Cronet honour the config, but a native (NDK) HTTP stack that talks to sockets directly does not.
- 🟡 ECH (API 37) only applies when the networking library has adopted it. Declaring it does not, on its own, encrypt your SNI.

### 7 · 🧠 Misconceptions
- *"Pinning is strictly more secure."* It trades a low-probability CA-compromise risk for a much higher-probability self-inflicted availability risk. For most consumer apps that is a bad trade.
- *"Android trusts user-installed CAs."* Not for apps targeting API 24+. This is why an analysis proxy "stops working" on a modern app without a `debug-overrides` entry or a rooted device.
- *"HTTPS means the data is safe."* It means the transport is authenticated and confidential. Token handling, replay protection, response validation and what your SDKs send are all separate problems.
- *"Certificate transparency is on by default from Android 16."* On API 36 it is **opt-in** via `<certificateTransparency enabled="true"/>`. 🟡 *Default behaviour varies by API level — check the current table before relying on it.*
- *"Network Security Config is only for debugging."* It is the platform's production trust policy; the debug feature is one element of it.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Declarative, diff-reviewable, and enforced below every HTTP client in the process | Misconfiguration surfaces at runtime as an opaque `SSLHandshakeException`, not at build time |
| `debug-overrides` is structurally unable to reach production | Release-build proxying requires a rooted device or a dedicated debuggable variant |
| Cleartext blocking catches SDKs sending plaintext you never knew about | Which is also how it breaks your build on a Friday |
| CT and ECH arrive as platform features with no library changes for your code | CT is silently skipped under custom anchors; ECH needs library adoption |
| Pinning genuinely defeats a rogue CA | Rotation is an app-update-latency problem, i.e. days to weeks |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `cleartextTrafficPermitted="false"` in `base-config` — always | Global cleartext to unblock one legacy endpoint → scope it with `domain-config` |
| `debug-overrides` for Charles/Proxyman/mitmproxy | A trust-all `X509TrustManager` behind `BuildConfig.DEBUG` 🔴 |
| Pinning for a first-party API where you own rotation and have a runbook | Pinning a CDN, an analytics endpoint, or anything a vendor rotates 🔺 |
| One pinning mechanism (NSC **or** OkHttp), never both | Duplicated pins in two files that must be updated together |
| `EventListener`/`Handshake` for TLS observability | Disabling verification "temporarily" to diagnose a handshake failure |

### 10 · 🔍 How to observe it
- `apkanalyzer manifest print app-release.apk` plus **Analyze APK** → `res/xml/` — confirms the config that actually shipped.
- OkHttp `EventListener.secureConnectEnd` — negotiated TLS version, cipher suite and peer chain, without weakening anything.
- `openssl s_client -connect api.example.com:443 -servername api.example.com` — the server's real chain, and the source of correct SPKI pins.
- Android Lint checks for insecure `HostnameVerifier`/`TrustManager` implementations; Play **pre-launch report** flags cleartext and trust issues on the uploaded artifact.
- `adb logcat | Select-String "NetworkSecurityConfig|Conscrypt"` — the platform logs which config it applied per domain.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/security-config>
- Android developer guide, *Android's Certificate Transparency policy*, and the OkHttp `CertificatePinner` documentation — cited by name; HTTP-client design is covered in [12 · Networking, Serialization & Images](12-networking-serialization-images.md).

---

## The vulnerability catalogue

🟢 **Do this:** read this section as a list of *attacks*, not a list of APIs. For each row, ask "who can reach this component, and what do they control?"

### 1 · In one line
Almost every real Android app vulnerability is a **confused deputy**: some other app persuades yours to use a privilege it has and the attacker does not — through an exported component, a mutable `PendingIntent`, a forwarded `Intent`, an unverified deep link, an over-broad `FileProvider`, a WebView bridge, or an unvalidated path/query/archive entry.

### 2 · The problem it solves
Android's IPC surface is unusually rich: any app can send an `Intent` to any exported component, resolve a `content://` URI, claim a custom scheme, or hold a `PendingIntent` your app created. That richness is the platform's best feature and its biggest liability. Historically the defaults were permissive — `exported` defaulted to `true` for any component with an `<intent-filter>`, `PendingIntent`s were mutable by default, and `addJavascriptInterface` exposed *every public method by reflection* to any JavaScript in the WebView, which was straightforward remote code execution on Android below 4.2 🔵.

### 3 · Why it was designed this way
The permissive defaults were not carelessness; they were 2008-era assumptions about a small, mostly cooperative app ecosystem, preserved afterwards by the compatibility rule that Android does not break installed apps. The platform's actual strategy has been to make the safe choice **mandatory at a specific `targetSdk`**, which is a decade-long migration rather than a flag day: `android:exported` became mandatory to declare at API 31, `FLAG_IMMUTABLE`/`FLAG_MUTABLE` became mandatory at API 31, `RECEIVER_EXPORTED`/`RECEIVER_NOT_EXPORTED` became mandatory for dynamic receivers at API 34. Each one converts a silently-wrong default into a build error for apps that move forward, while leaving old installs working.

### 4 · 🏗️ How it works internally

| # | Attack | How it actually works | Fix |
|---:|---|---|---|
| 1 | Exported Activity | Any app calls `startActivity` on your internal screen with crafted extras, skipping your auth gate | `android:exported="false"`; if exported, re-check session and validate every extra |
| 2 | Exported Service | Attacker binds or starts it and drives privileged work as your UID | Non-exported, or `signature` permission + `Binder.getCallingUid()` |
| 3 | Unprotected receiver | Spoofed broadcast triggers "sync now", "log out", "apply config" | Non-exported, or a `signature` permission on the receiver |
| 4 | Ambiguous dynamic receiver | `registerReceiver` without export flags is exported on some versions | `ContextCompat.registerReceiver(..., RECEIVER_NOT_EXPORTED)`; mandatory API 34+ |
| 5 | **Mutable `PendingIntent`** | The holder calls `fillIn()` to set action/data/component/extras, then your app executes it **as your UID** — full confused deputy | `FLAG_IMMUTABLE`; mandatory to state at API 31+ |
| 6 | **Intent redirection** | Your Activity reads a nested `Intent` from an extra and `startActivity()`s it — attacker points it at your own non-exported components | Never forward a received `Intent`. Rebuild an explicit one from validated primitives |
| 7 | `Intent.parseUri` | An `intent://` URI encodes component, flags and extras | Strip `component`/`selector`/flags, allowlist the scheme, or don't parse at all |
| 8 | **Deep-link hijacking** | A malicious app registers the same `myapp://` scheme; the chooser (or worse, no chooser) sends the OAuth code to the attacker | **App Links** with `android:autoVerify="true"` + `assetlinks.json` — a cryptographic domain binding no other app can claim |
| 9 | `file://` sharing | Leaks your real path, and throws `FileUriExposedException` on API 24+ | `FileProvider` + `content://` + `FLAG_GRANT_READ_URI_PERMISSION` |
| 10 | Over-broad `FileProvider` | `<root-path>` maps the whole sandbox; one leaked URI reaches any file | Narrowest `<paths>` element, one dedicated subdirectory per purpose |
| 11 | `addJavascriptInterface` | Pre-4.2 exposed all public methods reflectively → RCE. Still exposes your annotated bridge to whatever the page loads | Do not bridge remote content. `@JavascriptInterface`, own-origin only, or Custom Tabs |
| 12 | WebView file access | `file://` page reads local files; `setAllowFileAccessFromFileURLs`/`…UniversalAccess…` widen it to a cross-origin read primitive | `allowFileAccess=false`, both file-URL flags `false`, serve assets via `WebViewAssetLoader` over `https://appassets.androidplatform.net` |
| 13 | Unvalidated `shouldOverrideUrlLoading` | Page redirects to `javascript:`, `intent://`, or an attacker host inside your authenticated WebView | Scheme + host allowlist; hand everything else to Custom Tabs |
| 14 | Mixed content | HTTPS page loads an HTTP script that an on-path attacker rewrites | `MIXED_CONTENT_NEVER_ALLOW` |
| 15 | SQL injection | String-concatenated `rawQuery`/`@RawQuery` — usually a "sort by" or "filter" parameter | Bound parameters; for identifiers that cannot be bound (column names), an allowlist |
| 16 | **Zip Slip** | An archive entry named `../../../databases/app.db` escapes the extraction directory and overwrites app files | Canonicalise the output path and require it to start with the canonical target directory + separator |
| 17 | Insecure deserialization | `ObjectInputStream`/`Serializable` gadget chains; a `Parcelable` mismatch (Android 13 mitigated bundle re-parcelling) | JSON/protobuf with a schema; never Java serialization on untrusted input |
| 18 | `Runtime.exec` | Shell metacharacters in an interpolated command | Avoid entirely; if unavoidable, argument arrays and a strict allowlist |
| 19 | Clipboard leak | OTPs and tokens land on a clipboard readable by the foreground app and synced across devices | Don't copy secrets; if you must, `ClipDescription.EXTRA_IS_SENSITIVE` (API 33+) |
| 20 | Screen capture | Recents thumbnails, screen recording, screenshots of card/credential screens | `FLAG_SECURE` on the specific window (including dialogs and sheets) |
| 21 | **Tapjacking** | An overlay covers your "Confirm payment" button; the touch passes through to your view | `android:filterTouchesWhenObscured="true"` on sensitive controls; check `FLAG_WINDOW_IS_OBSCURED` |
| 22 | Task hijacking / **StrandHogg** | A malicious activity declares your `taskAffinity` (or abuses `allowTaskReparenting`) and appears inside your task, so its phishing screen looks like yours | `android:taskAffinity=""` on sensitive activities; avoid `singleTask` + default affinity; verify the flow, not the visual |

Two of these deserve the full walk-through, because they are the ones that recur.

**Mutable `PendingIntent` (confused deputy).** A `PendingIntent` is a token that lets *another* process ask the system to perform an operation **as you**. If it is mutable and the base `Intent` is under-specified (no component, or an action with no explicit target), the holder calls `Intent.fillIn()` to supply the missing action, data, categories and extras, then triggers it. Your app — with your UID, your permissions, your URI grants — performs the attacker's operation. The classic exploitation is a notification `PendingIntent` with an implicit base intent: the attacker fills in `component` pointing at a non-exported Activity of yours and gains access to a screen the platform would otherwise have refused them.

**Deep-link hijacking.** `myapp://oauth/callback` is claimed by string match. A malicious app declaring the identical `<intent-filter>` participates in resolution; depending on defaults and the number of handlers, it may receive the authorization code directly or via a chooser the user does not understand. Verified **App Links** solve this cryptographically: `https://example.com/.well-known/assetlinks.json` lists your package name and signing-certificate SHA-256, the platform fetches and verifies it at install, and no other app can claim that domain. If verification fails your links silently fall back to the browser — which is why `adb shell pm get-app-links` belongs in your release checklist.

### 5 · Example
```kotlin
// ── 5 · PendingIntent ────────────────────────────────────────────────────────
// 🔴 Implicit base intent + mutable: the holder can retarget this at any of our
// components, including non-exported ones, and it runs as us.
val unsafe = PendingIntent.getActivity(
    context, 0, Intent(ACTION_OPEN_ORDER), PendingIntent.FLAG_MUTABLE
)

// 🟢 Explicit component, immutable, minimal extras.
val safe = PendingIntent.getActivity(
    context,
    orderId.hashCode(),
    Intent(context, OrderDetailActivity::class.java).putExtra(EXTRA_ORDER_ID, orderId),
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
)

// ── 6 · Intent redirection ───────────────────────────────────────────────────
// 🔴 Forwards an attacker-controlled nested Intent. This is the single most
// common Android confused-deputy bug found by static analysis.
fun onCreateBad(intent: Intent) {
    startActivity(intent.getParcelableExtra<Intent>("next")!!)
}

// 🟢 Extract primitives, validate them, build an explicit Intent ourselves.
fun onCreateGood(intent: Intent) {
    val orderId = intent.getStringExtra("order_id")
        ?.takeIf { it.matches(Regex("^[A-Z0-9-]{1,40}$")) }
        ?: return finish()
    startActivity(
        Intent(this, OrderDetailActivity::class.java).putExtra(EXTRA_ORDER_ID, orderId)
    )
}
```

```kotlin
// ── 16 · Zip Slip ────────────────────────────────────────────────────────────
// An entry named "../../databases/app.db" resolves outside targetDir and lets an
// attacker overwrite your database, your shared_prefs, or a loaded .so.
fun ZipInputStream.extractInto(targetDir: File) {
    val root = targetDir.canonicalFile
    generateSequence { nextEntry }.forEach { entry ->
        val out = File(root, entry.name).canonicalFile
        if (!out.path.startsWith(root.path + File.separator)) {
            throw SecurityException("zip entry escapes target dir: ${entry.name}")
        }
        if (entry.isDirectory) {
            out.mkdirs()
        } else {
            out.parentFile?.mkdirs()
            out.outputStream().use { copyTo(it) }
        }
        closeEntry()
    }
}
```

```kotlin
// ── 11–14 · WebView hardening ────────────────────────────────────────────────
// Only for content YOU own. Third-party content belongs in a Custom Tab, where
// the browser's sandbox, Safe Browsing and update cadence are not your problem.
@Suppress("DEPRECATION") // allow*FileURLs are deprecated (API 30) but must still be set false
fun WebView.hardenForOwnContent(allowedHosts: Set<String>) {
    val assetLoader = WebViewAssetLoader.Builder()
        .addPathHandler("/assets/", WebViewAssetLoader.AssetsPathHandler(context))
        .build()

    settings.apply {
        javaScriptEnabled = true
        domStorageEnabled = true
        allowFileAccess = false                  // no file:// reads
        allowContentAccess = false               // no content:// reads
        allowFileAccessFromFileURLs = false      // no cross-file reads
        allowUniversalAccessFromFileURLs = false // no file -> https reads
        mixedContentMode = WebSettings.MIXED_CONTENT_NEVER_ALLOW
    }
    // No addJavascriptInterface() here. If a bridge is unavoidable, annotate the
    // methods with @JavascriptInterface, expose the smallest possible surface, and
    // only ever load first-party content into this WebView.

    webViewClient = object : WebViewClient() {
        override fun shouldInterceptRequest(
            view: WebView,
            request: WebResourceRequest
        ): WebResourceResponse? = assetLoader.shouldInterceptRequest(request.url)

        override fun shouldOverrideUrlLoading(
            view: WebView,
            request: WebResourceRequest
        ): Boolean {
            val url = request.url
            val allowed = url.scheme == "https" && url.host in allowedHosts
            if (!allowed) {
                // Everything else — including javascript: and intent: — leaves.
                CustomTabsIntent.Builder().build().launchUrl(view.context, url)
            }
            return !allowed
        }
    }
}
```

```kotlin
// ── 15 · SQL injection in Room ───────────────────────────────────────────────
@Dao
interface InvoiceDao {

    // 🟢 Bound parameters. Room generates the prepared statement.
    @Query("SELECT * FROM invoice WHERE customer LIKE :needle ORDER BY issued_at DESC")
    suspend fun search(needle: String): List<Invoice>

    // 🟠 @RawQuery is the only way to sort by a runtime column, and SQLite cannot
    // bind identifiers — so the column name MUST come from an allowlist, never
    // from user input or a restored preference string.
    @RawQuery
    suspend fun sortedBy(query: SupportSQLiteQuery): List<Invoice>
}

private val SORTABLE = setOf("issued_at", "amount_minor", "customer")

suspend fun InvoiceDao.sortedSafely(column: String, descending: Boolean): List<Invoice> {
    require(column in SORTABLE) { "unsupported sort column: $column" }
    val direction = if (descending) "DESC" else "ASC"
    return sortedBy(SimpleSQLiteQuery("SELECT * FROM invoice ORDER BY $column $direction"))
}
```

```kotlin
// ── 19 · Clipboard · 21 · Tapjacking ─────────────────────────────────────────
fun copyOneTimeCode(context: Context, code: String) {
    val clip = ClipData.newPlainText("code", code)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        // Keeps the value out of clipboard previews and cross-device sync.
        clip.description.extras = PersistableBundle().apply {
            putBoolean(ClipDescription.EXTRA_IS_SENSITIVE, true)
        }
    }
    context.getSystemService(ClipboardManager::class.java).setPrimaryClip(clip)
}

// Refuse touches that arrived through an overlay window. Set this on every
// irreversible control: confirm payment, delete account, grant access.
fun Button.protectFromOverlays() {
    filterTouchesWhenObscured = true
}
```

```xml
<!-- 8 · App Links. https://example.com/.well-known/assetlinks.json must list this
     package name and the SHA-256 of the *Play app-signing* certificate, or
     verification fails and links silently open in the browser instead. -->
<activity android:name=".DeepLinkActivity" android:exported="true">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="example.com" android:pathPrefix="/orders" />
    </intent-filter>
</activity>
```

### 6 · ⚠️ Caveats & gotchas
- `android:exported="false"` stops *entry*; it does not validate your protocol. An exported Activity that only your own launcher reaches can still be driven by a bug in your own code.
- `FLAG_IMMUTABLE` freezes the operation but not the *target*. An immutable `PendingIntent` wrapping an implicit intent still resolves at trigger time to whatever app matches then.
- Notification actions, `AlarmManager`, `MediaSession`, `AppWidget` and Bubbles all create `PendingIntent`s. It is easy to fix the obvious one and miss five.
- App Links verification fails silently. The most common cause is a fingerprint mismatch after enabling Play App Signing — `assetlinks.json` must list the **Play app-signing** SHA-256, not your upload key's.
- `WebViewAssetLoader` serves under `https://appassets.androidplatform.net`, which means your local content has a real https origin and normal same-origin rules apply — this is the point, and it is why it replaces `file://` loading.
- Safe Browsing is enabled by default in WebView on modern Android, but a WebView loading only first-party content still needs the hardening above; Safe Browsing is not an allowlist.
- `taskAffinity=""` changes back-stack behaviour. Test recents, back navigation and "open from notification" after applying it.
- Android 12 blocked touches that pass through untrusted overlays by default, which mitigates but does not retire tapjacking — older devices and permitted overlay types remain.

### 7 · 🧠 Misconceptions
- *"`FileProvider` is safe by definition."* It is safe *with narrow paths*. A `<root-path>` entry makes it a full-sandbox read primitive for anyone holding one URI.
- *"R8 protects against these."* Obfuscation renames symbols. Every attack in this table works against obfuscated code, because they go through the platform's own APIs.
- *"Deep links are just navigation."* An unverified custom scheme is an *authentication* surface the moment an OAuth code or magic link travels over it.
- *"Only exported components are reachable."* Intent redirection reaches non-exported components *through your own app*, which is precisely why it is the highest-value bug class.
- *"WebView is fine if I control the page."* You control the page until it loads a third-party script, an ad, or a redirect. `shouldOverrideUrlLoading` allowlisting is what keeps "content you own" true.
- *"Custom Tabs are less secure because they are outside my app."* They are more secure: a separately-sandboxed, independently-updated browser with its own Safe Browsing, and no bridge into your process.

### 8 · ✅❌ Pros & cons
| ✅ Pros of the hardened defaults | ❌ Costs |
|---|---|
| `exported`, `FLAG_IMMUTABLE` and `RECEIVER_EXPORTED` are now build-time errors, not silent defaults | Every `targetSdk` bump surfaces a batch of manifest and `PendingIntent` work |
| App Links give a cryptographic domain binding no competitor can claim | Requires serving a JSON file, and re-verifying after any signing-key change |
| Custom Tabs move browser security out of your process entirely | Less UI control; no JS bridge; cannot read the page |
| `WebViewAssetLoader` gives local assets a real https origin | A migration away from every `file:///android_asset/` URL you have |
| `filterTouchesWhenObscured` is one attribute per sensitive control | Legitimate overlays (some accessibility tools, screen dimmers) can break the control |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `exported="false"` as the default on every component | Exporting a component "so QA can launch it" 🔴 — ship a debug-only variant instead |
| Explicit + immutable `PendingIntent` everywhere | `FLAG_MUTABLE` unless an API (e.g. direct-reply, some `MediaSession` flows) genuinely requires fill-in |
| Rebuild intents from validated primitives | `startActivity(intent.getParcelableExtra("next"))` 🔴 |
| Verified App Links for anything carrying an auth code | Custom schemes for OAuth callbacks 🔺 |
| Custom Tabs for third-party web content | WebView + `addJavascriptInterface` for remote content 🔴 |
| Room bound parameters; allowlists for identifiers | Concatenating any user-influenced string into SQL |
| `FLAG_SECURE` + `filterTouchesWhenObscured` on payment/credential screens | Assuming Android 12's overlay-touch blocking covers your whole install base |

### 10 · 🔍 How to observe it
- `apkanalyzer manifest print app-release.apk` — every exported component, permission and intent filter in the *merged, shipped* manifest.
- `adb shell dumpsys package your.package | Select-String -Context 2,2 "exported=true"` — the same list as the system sees it.
- `adb shell am start -n your.package/.SomeActivity --es order_id "../../etc/passwd"` and `adb shell am broadcast -a your.action` — fuzz your own exported surface from the shell.
- `adb shell pm get-app-links your.package` and `adb shell pm verify-app-links --re-verify your.package` — App Links verification state, the fastest way to diagnose "my deep link opens the browser".
- Android Lint: `UnsafeIntentLaunch`, `MutableImplicitPendingIntent`, `UnsafeProtectedBroadcastReceiver`, `JavascriptInterface`, `SetJavaScriptEnabled`, `WorldReadableFiles`.
- `jadx -d review app-release.apk` then read your own `AndroidManifest.xml` and WebView setup as an attacker would.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/risks>
- Android developer guide, *App security best practices*, *Intent redirection*, *PendingIntent security*, *WebView best practices*, and `WebViewAssetLoader` — cited by name.
- OWASP **MASVS**/**MASTG** (mas.owasp.org) — cited by name; see [Security testing & tooling](#security-testing--tooling).

---

## Secrets in the APK

🟢 **Do this:** assume every byte you ship is readable. Design so that nothing in the APK is worth stealing.

### 1 · In one line
There is no way to hide a secret in an APK: `BuildConfig` fields, string resources, `local.properties`-injected values, obfuscated constants and native `.so` strings are all recoverable in minutes with standard tools — the only real answers are server-side secrets, short-lived per-user tokens, and attestation.

### 2 · The problem it solves
Every mobile team hits the same wall: an SDK requires an API key, or a legacy backend expects an HMAC over the request with a shared secret. The natural move is to put it in `BuildConfig` from `local.properties` so it is at least out of version control — and this feels like progress, because the secret is no longer in a Git diff. It is, however, still in the APK, and the APK is on hundreds of thousands of devices, any one of which can be an attacker's.

### 3 · Why it was designed this way
It is not a design flaw, it is arithmetic. Code that uses a value must be able to *produce* that value at runtime; anything the process can compute, an attacker who owns the process can compute. Encrypting the secret moves the problem to the decryption key; splitting it across resources moves it to the reassembly code; putting it in the NDK moves it to `strings` and a disassembler; obfuscating it raises the time cost from seconds to hours. None of those changes the outcome, and Android does not pretend otherwise — the platform's investment went into mechanisms that *do not require* a client secret: OAuth with **PKCE** (a per-request secret generated on device and never reused), Play Integrity (a Google-signed statement your server verifies), and key attestation (a hardware statement about a key the client cannot exfiltrate).

### 4 · 🏗️ How it works internally

| Hiding place | What it compiles to | How it is recovered | Time |
|---|---|---|---|
| `BuildConfig.API_SECRET` | `static final String` in `classes.dex` | `strings classes.dex`, or `jadx` prints the field | seconds |
| `res/values/strings.xml` | `resources.arsc` entry | `apktool d` or **Analyze APK** | seconds |
| `local.properties` → Gradle → `BuildConfig` | identical to row 1 | identical | seconds |
| Assets / raw resources | file in the APK zip | unzip | seconds |
| Split into constants and concatenated | R8 usually **constant-folds it back** | `jadx` shows the folded literal | seconds |
| XOR/AES with a key in the same APK | two literals instead of one | read both, run the algorithm | minutes |
| NDK `.so` string | bytes in `.rodata` | `strings libnative.so`, or Ghidra/IDA | minutes |
| Fetched at runtime from your server | in memory, and in the response | Frida hook, or a proxy on a rooted device | minutes |

Note the R8 row specifically, because it is the one teams get wrong: R8 is an *optimiser*. Splitting a key into fragments and joining them at runtime is exactly the pattern its constant propagation is designed to collapse — the optimised build often contains the *whole literal in one place* where the source did not. Obfuscation renames identifiers; it does not encrypt data, and `-dontobfuscate` versus full mode changes nothing about string literals.

**What to do instead**, in order of preference:

1. **Move the operation server-side.** If a request must be signed with a shared secret, sign it on your server and have the client call your endpoint.
2. **Per-user, short-lived tokens.** An access token that lives 15 minutes and is bound to a session is worth stealing for 15 minutes.
3. **PKCE** for OAuth: the client generates a random verifier per authorization request, so there is no static client secret to steal ([23 · Authentication & Identity](23-authentication-and-identity.md)).
4. **Attestation** for device-bound identity: a Keystore key the client cannot export, plus Play Integrity for app/device state, both verified by your server.
5. **Server-side key restriction** for third-party keys you genuinely must ship (Maps, Places, some analytics). Restrict the key in the vendor's console to your package name + signing SHA-256, and set quotas and alerts. The key remains extractable; restricting it makes the extraction worthless.

### 5 · Example
```kotlin
// build.gradle.kts — 🔴 The pattern that feels safe and is not.
// The value is out of Git and inside every installed APK.
android {
    defaultConfig {
        val secret = project.findProperty("apiSecret") as String? ?: ""
        buildConfigField("String", "API_SECRET", "\"$secret\"")   // → static final String
    }
}
```

```kotlin
// 🔴 Client-side request signing with a shipped secret. Anyone who runs `strings`
// on classes.dex can now forge requests that your server cannot distinguish
// from a genuine client.
fun signRequest(body: String): String =
    Mac.getInstance("HmacSHA256")
        .apply { init(SecretKeySpec(BuildConfig.API_SECRET.toByteArray(), "HmacSHA256")) }
        .doFinal(body.toByteArray())
        .joinToString("") { "%02x".format(it) }

// 🟢 The client proves *who the user is* with a short-lived token, and proves
// *what the app and device are* with a server-verified integrity token. Neither
// is a static secret, and both are useless to an attacker after they expire.
class ApiClient(
    private val tokens: TokenProvider,      // 15-minute access tokens, refreshed on 401
    private val integrity: IntegrityGate    // see the next section
) {
    suspend fun submitPayment(request: PaymentRequest): PaymentResult {
        val integrityToken = integrity.tokenFor(action = "submit_payment")
        return api.submitPayment(
            authorization = "Bearer ${tokens.freshAccessToken()}",
            integrityToken = integrityToken,   // the server verifies this, not the app
            body = request
        )
    }
}

// 🟠 Third-party keys you genuinely cannot avoid shipping. Keep them out of Git,
// accept that they ship, and make them worthless by restricting them upstream:
// vendor console → restrict to package name + release signing SHA-256 + quota + alert.
private val mapsApiKey: String get() = BuildConfig.MAPS_API_KEY
```

```powershell
# Prove it to yourself — and to whoever is arguing for the NDK approach.
./gradlew :app:assembleRelease
apkanalyzer dex packages app/build/outputs/apk/release/app-release.apk |
    Select-String "BuildConfig"

# Every string literal in the shipped dex, including your "hidden" one:
jadx -d review app/build/outputs/apk/release/app-release.apk
Select-String -Path review\sources\**\BuildConfig.java -Pattern "SECRET|KEY|TOKEN"

# And the native "hiding place":
unzip -o app-release.apk "lib/*" -d unpacked
strings unpacked/lib/arm64-v8a/libnative.so | Select-String -Pattern "[A-Za-z0-9+/]{32,}"
```

### 6 · ⚠️ Caveats & gotchas
- `local.properties` keeps a secret out of **Git**, not out of the **APK**. Those are different problems and only one of them is solved.
- R8 constant-folds split secrets back together. Verify with `jadx` rather than assuming the mangling survived.
- CI logs, Gradle scans, crash reports and analytics breadcrumbs leak secrets too. `--info`/`--debug` Gradle output prints `buildConfigField` values.
- A secret fetched at runtime is *still* readable — with a proxy on a rooted device or a Frida hook. Runtime fetching helps with *rotation*, not confidentiality.
- Rotating a shipped secret means an app update plus the tail of users who never update. Assume any shipped secret is compromised for the lifetime of the oldest supported version.
- Some SDKs genuinely require a client-side key (Maps, Places, some analytics). That is fine — restrict it upstream and monitor quota anomalies as your detection mechanism.

### 7 · 🧠 Misconceptions
- *"The NDK hides it."* `strings libnative.so` finds it in one command. Native code raises the cost of *understanding logic*, not of *reading data*.
- *"R8/ProGuard encrypts strings."* Neither does. R8 renames identifiers and removes unused code; string literals survive verbatim, and often get *consolidated*.
- *"It is safe because it is in `local.properties`."* That controls what is in version control, nothing else.
- *"Root detection prevents extraction."* Extraction happens on the attacker's device, offline, from a downloaded APK. Your app is not running.
- *"Nobody will bother."* APK-scanning bots do this at ecosystem scale, continuously, and secret-scanning services find live cloud keys in published apps every day.

### 8 · ✅❌ Pros & cons
| ✅ Pros of the server-side model | ❌ Costs |
|---|---|
| The secret never leaves infrastructure you control, and rotates without an app release | A backend endpoint (and its latency, availability and cost) for what used to be a local function |
| Short-lived tokens shrink the value of a theft to minutes | Refresh, revocation, clock-skew and offline behaviour all become your problem — see [23 · Authentication & Identity](23-authentication-and-identity.md) |
| PKCE removes the client secret from OAuth entirely | Every IdP integration must be checked for actual PKCE support |
| Upstream key restriction makes an extracted third-party key useless | Depends on the vendor offering package + fingerprint restriction |
| Offline features must be designed deliberately rather than by accident | Some genuinely offline flows become harder |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Server-side signing for anything that authenticates the *app* | Client-side HMAC with a shipped shared secret 🔴 |
| Short-lived access tokens + refresh bound to a device key | Long-lived API keys in `BuildConfig` |
| PKCE for every OAuth authorization-code flow | A static OAuth client secret in a mobile app 🔴 |
| Play Integrity + Keystore attestation when the server must trust the client's environment | Any client-side "am I genuine?" check as an access gate |
| Shipping a *restricted* third-party key when the SDK requires it | Obfuscating, XOR-ing or NDK-hiding that key and calling it secured 🔺 |

### 10 · 🔍 How to observe it
- `apkanalyzer dex packages app-release.apk` and **Analyze APK** → `classes.dex` → `BuildConfig` — see your own constants.
- `jadx -d review app-release.apk`, then grep the decompiled sources for `SECRET|KEY|TOKEN|PASSWORD|https://`.
- `apktool d app-release.apk` — `res/values/strings.xml` and `resources.arsc` in readable form.
- `strings lib/arm64-v8a/*.so` — the NDK "hiding place", in one command.
- A secret-scanning step in CI over the built artifact (not just the source tree) — this is the check that actually catches regressions.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/risks>
- <https://developer.android.com/google/play/integrity/overview>
- Android developer guide, *App security best practices* → *Store data securely* / *Use secure network protocols*, and *Remove unused code and resources* (R8) — cited by name; build configuration in [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).

---

## Anti-tamper & integrity

🟢 **Do this:** send the integrity token to your server, verify it there, and log verdict distributions for weeks before you block anything.

### 1 · In one line
**Play Integrity** returns a Google-signed statement about your app binary, the device, and the user's Play entitlement, which your **server** verifies and uses as one risk input — every client-side root check, emulator check or signature check is advisory, because the attacker controls the client.

### 2 · The problem it solves
Authentication answers "who is the user?"; it says nothing about "is this my app, unmodified, on a real device?" That gap is where mobile fraud lives: repackaged APKs with the ad SDK stripped or the paywall removed, emulator farms creating accounts, modified game clients, and scripted API abuse that never runs a UI at all. Historically apps answered with client-side detection — checking for `su`, for the Magisk package, for `ro.build.tags=test-keys`, for emulator device properties — and every one of those checks lives inside the binary the attacker is already modifying. Patching out an `if` statement in smali is a beginner exercise.

### 3 · Why it was designed this way
The only trustworthy statement about a client must be produced by something the client does not control and verified by something the attacker does not control. Play Integrity does both: the verdict is assembled by Google Play services using signals your app cannot see, signed by Google, and validated by **your backend**. The nonce (classic) or request hash (standard) binds the verdict to a specific action so it cannot be captured and replayed against a different request. This is also why the API deliberately gives you no client-side "is it valid?" call — offering one would invite exactly the design it exists to prevent.

**SafetyNet Attestation was fully shut down on 31 January 2025** 🔴. It is not deprecated-but-working; the endpoints are gone. Any code path still calling it is dead, and Play Integrity is the only supported replacement.

### 4 · 🏗️ How it works internally

| Verdict field | Answers | Notes |
|---|---|---|
| `appIntegrity` | Is this my unmodified binary, recognised by Play? | The core anti-repackaging signal |
| `deviceIntegrity` | Genuine, certified Android device (or Google Play Games for PC)? | `MEETS_STRONG_INTEGRITY` additionally indicates recent security updates (Android 13+) |
| `accountDetails` | Did this user install/pay for the app on Play? | Licensing and entitlement |
| `appAccessRiskVerdict` | Are apps running that can capture the screen, draw overlays, or control the device? | Opt-in; useful against accessibility-abuse malware |
| `playProtectVerdict` | Is Play Protect on, and has it found risky apps? | Opt-in |
| `recentDeviceActivity` | Anomalously high request volume from this device? | Opt-in; automation signal |
| `deviceRecall` (beta) | Have I flagged this device before, across reinstalls and resets? | Opt-in; repeat-abuse signal |

**Standard vs classic requests.** Standard requests warm up once, then return in a few hundred milliseconds using on-device caching, with Google handling replay protection; they are the right choice for routine checks and can be made per user action. Classic requests initiate a fresh assessment, take a few seconds, use more battery and data, and leave replay mitigation to you — they are for infrequent, high-value one-off checks. The default quota is **10,000 requests per day across all installs**, raisable on request. A classic request per API call will exhaust that immediately and add seconds of latency; if you were planning to cache a classic token, make a standard request instead.

**Server-side verification** is the whole product. Your backend must: decode the token through Google's verification endpoint (or the supported server-side flow), then check the package name, the certificate SHA-256 digest, the nonce/request hash binding, the timestamp freshness, and only then the verdicts. Skipping any of those turns the token into a bearer string that can be lifted from one device and replayed from a script.

```mermaid
flowchart TD
    Warm["1. Warm up StandardIntegrityTokenProvider"] --> Action["2. User triggers high-value action"]
    Action --> Hash["3. Hash canonical payload (SHA-256 requestHash)"]
    Hash --> Mint["4. Play Services mints encrypted integrity token"]
    Mint --> Send["5. App sends payload + token to your backend"]
    Send --> Decrypt["6. Backend decrypts token via Google Play API"]
    Decrypt --> Verify{"7. Pkg + Play Cert + Hash + Freshness OK?"}
    Verify -- "mismatch / stale" --> Reject["Reject or Step-Up (replay / repackage)"]
    Verify -- "valid binding" --> Risk["8. Score app + device verdicts with velocity"]
```

#### Step-by-Step Dry-Run State Trace: Play Integrity Standard Request, Request-Hash Binding & Backend Verification

| Step | Actor & Location | Input / State | Output / Verification Check | Attack Blocked / Failure Mode Handled |
|---:|---|---|---|---|
| **1 · Warmup** | App (`onStart` or screen entry) → Play Services | Calls `prepareIntegrityToken(cloudProjectNumber)` once per session | Returns warm `StandardIntegrityTokenProvider` handle cached in memory | Eliminates multi-second cold attestation latency on the user's tap |
| **2 · Action & Digest** | App (`submitPayment`) | Canonical string `"transfer\|acct=A91\|amt=250.00\|ccy=USD\|ts=1795675000"` | Computes `requestHash = sha256Hex(canonicalPayload)` (`"8f4c...2a"`) | Binds the upcoming verdict to *exact* business parameters, not just "some request" |
| **3 · Token Mint** | App → Play Services (on-device cache + Google attestation key) | `provider.request(StandardIntegrityTokenRequest.builder().setRequestHash(requestHash).build())` | Opaque encrypted + Google-signed JWE/JWS `integrityToken` (app **cannot** read it) | Prevents client-side smali patching — there is no boolean `isGenuine` inside the APK to flip |
| **4 · Courier Transit** | App → Your Backend (`POST /v1/payments`) | Sends JSON body `{acct, amt, ccy, ts}` + `X-Integrity-Token` header (`null` if GMS unavailable/offline) | Backend recomputes `expectedHash = sha256Hex(canonicalBody)` from the HTTP body it actually received | If `integrityToken == null`, backend routes to **step-up auth** (3DS / passkey) instead of crashing GMS-free users |
| **5 · Envelope Checks** | Your Backend → Google `decodeIntegrityToken` API | Unpacks `tokenPayloadExternal` on server | Verifies: `requestPackageName == "com.example.pay"`, `certificateSha256Digest` matches **Play App Signing** cert, `requestHash == expectedHash`, `timestampMillis` within `≤ 120 s` | **Blocks token harvesting & replay**: a token stolen from a clean Pixel for a `$1` transfer fails `requestHash` when replayed on `$10,000`, and repackaged APKs fail the cert SHA-256 check |
| **6 · Risk Verdict** | Your Backend Risk Engine | Reads `appIntegrity.appRecognitionVerdict = PLAY_RECOGNIZED`, `deviceIntegrity.deviceRecognitionVerdict = [MEETS_DEVICE_INTEGRITY]`, `accountDetails.appLicensingVerdict = LICENSED` | Combines verdicts with account age & velocity → `ALLOW`, `STEP_UP`, or `DENY` | Treats root/unrecognized builds as weighted risk signals rather than brittle single-boolean lockouts |

**Realism about the rest.** Root and emulator detection raise the attacker's cost from "download and patch" to "download, patch, and defeat the detector" — hours, not weeks, and public bypass tooling exists for every well-known library. R8 obfuscation raises reverse-engineering cost meaningfully but is not a boundary. **APK Signature Scheme v3** adds a signing-lineage so you can rotate keys without losing signature-based trust; **v4** produces a separate signature file enabling incremental installs. Neither prevents anyone from reading your code — they establish *identity*, which is exactly what `appIntegrity` then attests.

### 5 · Example
```kotlin
// Classic request — shown because its API shape is small and stable. For routine
// checks prefer the STANDARD request flow: warm up a token provider once with
// prepareIntegrityToken(cloudProjectNumber), then request per action with a
// requestHash instead of a nonce. 🟡 Verify the standard-request builder names
// against the current Play Integrity release before wiring it up.
class IntegrityGate(private val context: Context, private val api: RiskApi) {

    suspend fun tokenFor(action: String): String {
        // The nonce MUST come from the server: it binds this token to one action,
        // one session and one moment, and the server keeps it in a replay cache.
        val nonce = api.issueIntegrityNonce(action)

        val manager = IntegrityManagerFactory.create(context)
        val request = IntegrityTokenRequest.builder()
            .setNonce(nonce)
            .build()

        return manager.requestIntegrityToken(request).await().token()
    }
}

// 🔴 What NOT to do with it. Any decision made here is a decision made inside the
// binary the attacker just recompiled.
fun badGate(token: String) {
    if (!token.contains("MEETS_DEVICE_INTEGRITY")) blockUser()   // trivially patched
}

// 🟢 The client is a courier. It forwards the token unmodified and obeys whatever
// the server decides — allow, step-up (re-auth / 3DS / CAPTCHA), or deny.
suspend fun submitPayment(request: PaymentRequest, gate: IntegrityGate): PaymentResult {
    val token = runCatching { gate.tokenFor("submit_payment") }.getOrNull()
    // A missing token is itself a signal, not a crash: GMS-free devices, offline
    // users and quota exhaustion all produce one, and none of them is fraud.
    return api.submitPayment(request, integrityToken = token)
}
```

Server-side sequence, in order — every step is mandatory:

1. Issue a nonce (or request hash) bound to `{action, accountId, timestamp}`; store it in a short-TTL replay cache.
2. Receive the token, decode it via Google's verification endpoint.
3. Check `requestDetails.requestPackageName` equals your package.
4. Check the certificate SHA-256 digest matches your Play app-signing certificate.
5. Check the nonce/request hash matches an unconsumed cache entry; consume it.
6. Check `timestampMillis` freshness against your allowed skew.
7. *Then* read `appIntegrity`, `deviceIntegrity` and any opt-in verdicts.
8. Combine with account reputation, velocity and business rules → allow / step-up / rate-limit / deny.

### 6 · ⚠️ Caveats & gotchas
- **A missing or failed verdict is not fraud.** GMS-free devices, offline users, quota exhaustion, Play services outages and enterprise-managed devices all fail. Blocking on absence will lock out legitimate users, disproportionately in specific markets.
- The default quota is 10,000 requests/day across all installs. Calling it on every request is both a quota and a latency mistake.
- Classic requests add seconds of latency and real battery cost. Use them rarely.
- Play App Signing means the certificate digest your server expects is the **Play app-signing** certificate, not your upload key. Getting this wrong makes every production verdict fail while every internal build passes.
- Verdicts describe the *app and device context*, not the user's intent. A `MEETS_STRONG_INTEGRITY` device operated by a fraudster is still a fraudster.
- Root/emulator detection libraries produce false positives on custom ROMs, developer devices, and some OEM firmware. Measure your false-positive rate before enforcement.
- 🟡 Rollout advice: log verdicts for weeks, segment by market and device tier, and pick thresholds from your own distribution — published thresholds do not transfer between apps.

### 7 · 🧠 Misconceptions
- *"Play Integrity blocks rooted devices."* It reports device state. What to do about a rooted device is a business decision, and blocking all of them excludes a lot of legitimate power users.
- *"I can check the verdict in the app."* Then the attacker can remove the check. Client-side parsing is for telemetry and UX only.
- *"SafetyNet still works as a fallback."* It was fully shut down on 31 January 2025.
- *"Strong integrity means a trustworthy user."* It means the app/device context met a bar. Account takeover, social engineering and insider abuse all pass it.
- *"R8 makes my app hard to reverse."* It makes it *tedious*. `jadx` on an R8'd APK still yields readable control flow; only the names are gone.
- *"Signature checks in my app prove it wasn't repackaged."* An attacker who repackages the app also edits the constant you compare against.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| A Google-signed statement your server can verify — not something the client asserts | Requires backend work: nonce issuance, replay cache, verification, decisioning |
| Standard requests are a few hundred ms and cached — usable per user action | Warm-up call and a Cloud project number to configure |
| Nonce/request-hash binding defeats capture-and-replay | Only if the server actually checks it; skipping this is the most common implementation bug |
| Opt-in verdicts (screen capture, overlays, Play Protect, hyperactivity) add real anti-abuse signal | More verdicts means more false-positive surface to tune |
| Works across phones, tablets, TV, Auto, Wear, XR, ChromeOS and Play Games for PC | Play/GMS dependency: no verdict at all on de-Googled or non-Play distribution |
| Signing lineage (v3) lets you rotate keys without losing signature trust | Rotation is a one-way, carefully-planned operation |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Standard requests before high-value server actions: payment, withdrawal, account recovery, reward claim | A classic request on every API call 🔴 — quota and latency both fail |
| Server-side risk decisioning combining verdicts with account and velocity signals | A single verdict as a boolean allow/deny |
| Telemetry-first rollout: log, segment, then enforce | Shipping enforcement on day one and discovering your false-positive rate from support tickets |
| R8 + native code to raise reverse-engineering cost as defence in depth | Treating obfuscation as a security boundary 🔺 |
| Graceful degradation (read-only mode, step-up auth) when no verdict is available | Hard-failing users without Play services |

### 10 · 🔍 How to observe it
- Play Console → **App integrity** — verdict distributions and API usage against quota for your real install base.
- Log verdicts server-side with device tier, market, app version and outcome, then compare against your own fraud/chargeback events before setting thresholds.
- `adb shell pm dump your.package | Select-String "signatures|versionCode"` — the identity your server should be validating.
- `apksigner verify --print-certs --verbose app-release.apk` — the SHA-256 digest to configure server-side; run it on the **Play-signed** artifact, not your upload build.
- `jadx -d review app-release.apk` on your own release — the honest measure of how much your obfuscation actually bought.

### 11 · 📚 References
- <https://developer.android.com/google/play/integrity/overview>
- Android developer guide, *Play Integrity API* setup and *Verdicts* pages, and *Migrate from SafetyNet Attestation* — cited by name.
- Android developer guide, *APK signature scheme v3/v4* and `apksigner` — cited by name; see [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md).

---

## Privacy & compliance

🟢 **Do this:** write down, per data element, *why you collect it, where it goes, and when it is deleted* — then make the Play Data safety form a copy of that document rather than a separate creative exercise.

### 1 · In one line
Android has deliberately removed every reliable device identifier for ordinary apps — `ANDROID_ID` has been scoped per app-signing-key since API 26, hardware IDs need privileged permissions since API 29, and the Advertising ID needs the `AD_ID` permission since API 33 — so identity must come from an account, a purpose-scoped resettable ID, or nothing.

### 2 · The problem it solves
For years the ecosystem ran on stable hardware identifiers: IMEI, serial number, MAC address and a device-wide `ANDROID_ID`. They were perfect for tracking precisely because a user could never change them — uninstalling the app, resetting the ad ID, clearing data and signing out all left the identifier intact. Cross-app profiles were built by joining on IMEI across SDKs embedded in unrelated apps, and users had no control at all. Simultaneously, GDPR and its successors made "we collect it because we can" a legal liability rather than a design default.

### 3 · Why it was designed this way
The platform's answer was **scoping plus resettability** rather than outright removal, because some uses are legitimate. `ANDROID_ID` still exists, but since API 26 its value is a function of `(app signing key, user, device)` — two apps from different developers on the same device see *different* values, so it cannot be used to join across developers, while remaining stable for a single developer's fraud and analytics needs. The Advertising ID stayed device-wide because ads genuinely need cross-app reach, but was made resettable and, from API 33, gated behind a normal permission (`com.google.android.gms.permission.AD_ID`) so that its use is declared and auditable — and if the user opts out of personalisation, reading it returns zeros. App Set ID splits the difference: stable across apps *from the same developer* and useless across developers.

### 4 · 🏗️ How it works internally

| Identifier | Scope | Resets when | Right for | Wrong for |
|---|---|---|---|---|
| IMEI / serial / MAC | Device, permanent | never | Carrier/device-owner apps only (needs `READ_PRIVILEGED_PHONE_STATE` or device-owner since API 29) | Anything a normal app does 🔴 |
| `Settings.Secure.ANDROID_ID` | **(signing key, user, device)** since API 26 | factory reset; signing-key change | Local analytics, per-developer fraud hints | Cross-developer identity, "the device ID" |
| Advertising ID | Device-wide (Play services) | user reset; zeros when opted out | Ads, attribution — with consent | Auth, security, fraud identity 🔴 |
| App Set ID | All apps from one developer account | all of that developer's apps uninstalled, or ~13 months of non-use | Cross-app analytics and anti-fraud inside your own portfolio | A user identifier |
| Firebase installation ID (FID) | One app install | reinstall, clear data | Messaging targeting, config, per-install state | Long-term user identity |
| Your own account ID | User, chosen by you | account deletion | Everything that is genuinely about the user | Anonymous analytics |

**The `AD_ID` permission (API 33+).** Apps targeting API 33+ that read the Advertising ID must declare `<uses-permission android:name="com.google.android.gms.permission.AD_ID" />`. It is a `normal` permission — no dialog — but manifest merging means an ads SDK can add it *for you*, which changes your Data safety obligations without a line of your code changing. Check the merged manifest.

**Regulatory mapping for engineers** — the parts that turn into code, not policy prose:

| Requirement | What it means in the codebase |
|---|---|
| Purpose limitation | Every collected field has a named purpose in code review; no "log everything and decide later" |
| Lawful basis / consent | A consent record with timestamp and version, checked *before* the first SDK initialisation — not after |
| Data minimisation | Coarse over precise, bucketed over exact, hashed-and-salted over raw where it still serves the purpose |
| Right of access / portability | An export path that can actually produce one user's data |
| Right to erasure | A deletion path that reaches analytics, crash reporting and backups — and Play now requires an in-app account-deletion route |
| Retention | A TTL per data class, enforced server-side, not "we keep it forever" |
| Transparency | Play **Data safety** declarations that match observed SDK behaviour |

**Play Data safety** is declared per data type: collected, shared, processed ephemerally, required or optional, encrypted in transit, deletable on request. The declaration must cover **third-party SDK behaviour**, not just your own code — an analytics SDK that sends coarse location makes location a collected type for you. The Play SDK Index is the practical starting point for auditing what your dependencies do.

**Privacy Sandbox on Android** (SDK Runtime, Topics, Protected Audience, Attribution Reporting) aims to replace cross-app identifiers with on-device, aggregated signals. 🟡 *Its timelines and scope have moved repeatedly; verify the current status on the Privacy Sandbox for Android site before making roadmap commitments, and do not build a business case on an announced date. First-party, consented data remains the durable option.*

### 5 · Example
```kotlin
// App Set ID: stable across YOUR apps, useless to anyone else. The right choice
// for portfolio analytics and anti-fraud correlation — and it needs no permission.
suspend fun appSetId(context: Context): String =
    AppSet.getClient(context).appSetIdInfo.await().id

// ANDROID_ID: scoped to (signing key, user, device) since API 26. Fine as a local
// install-scoped key; NOT a device identifier, and it changes if the signing key
// changes — which is exactly what happens when you migrate to Play App Signing.
@SuppressLint("HardwareIds")
fun scopedInstallId(context: Context): String =
    Settings.Secure.getString(context.contentResolver, Settings.Secure.ANDROID_ID)

// Consent gating: SDKs must not initialise before consent exists. Doing this in
// Application.onCreate() "and asking later" is the most common GDPR bug in
// Android codebases, because initialisation is when the first beacon fires.
class AnalyticsBootstrap(private val consent: ConsentRepository) {
    suspend fun startIfPermitted() {
        val state = consent.current()             // persisted, versioned, timestamped
        if (state.analyticsGranted && state.policyVersion == CURRENT_POLICY_VERSION) {
            Analytics.initialise(collectAdvertisingId = state.adsGranted)
        }
    }
}
```

```kotlin
// PII redaction for logs, analytics and crash breadcrumbs. Apply it at the sink,
// not at each call site: the leak is always in the one call site you missed.
private val REDACTIONS: List<Pair<Regex, String>> = listOf(
    Regex("""(?i)(bearer\s+)[A-Za-z0-9._~+/-]{8,}={0,2}""") to "$1<token>",
    Regex("""[\w.+-]+@[\w-]+\.[\w.]{2,}""") to "<email>",
    Regex("""\b-?\d{1,3}\.\d{4,},\s*-?\d{1,3}\.\d{4,}\b""") to "<latlng>",
    Regex("""\b\d{13,19}\b""") to "<pan>"
)

fun redact(message: String): String =
    REDACTIONS.fold(message) { acc, (pattern, replacement) -> pattern.replace(acc, replacement) }

class RedactingTree : Timber.DebugTree() {
    override fun log(priority: Int, tag: String?, message: String, t: Throwable?) {
        super.log(priority, tag, redact(message), t)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **`ANDROID_ID` changes when the signing key changes.** Migrating to Play App Signing, or rotating with a v3 lineage, gives every user a new value — which silently resets any state you keyed on it.
- The `AD_ID` permission can arrive through manifest merging from an ads or attribution SDK. Your Data safety form is then wrong through no code change of your own.
- Advertising ID returns a zeroed value when the user opts out. Code that treats "all zeros" as a valid ID creates one giant merged user.
- Data safety declarations are audited against observed behaviour. A mismatch is an app-removal risk, not a warning.
- Crash reporters capture breadcrumbs, custom keys, log tails and sometimes screenshots. Those are collection paths and belong in your declaration and your redaction strategy — see [15 · Crash, ANR & Observability](15-crash-anr-and-observability.md).
- Hashing an email or a phone number does **not** anonymise it: the input space is small enough to brute-force, and it is still personal data under GDPR. Salting with a per-user secret helps; hashing alone does not.
- Play requires an in-app **account deletion** path (and a web-accessible one) for apps that allow account creation. Deleting the row is not enough — the deletion has to propagate.

### 7 · 🧠 Misconceptions
- *"There must be one reliable device ID."* There is not, deliberately. Any technique that reconstructs one — fingerprinting, ID bridging after a reset — violates Play policy.
- *"Hashed data is anonymous."* Pseudonymous at best; still personal data if it can be linked back.
- *"Data safety is about my code."* It is about *everything your app does*, including every SDK.
- *"Consent means a dialog at first launch."* Consent means a *record* — versioned, timestamped, withdrawable — and no collection before it exists.
- *"IP addresses aren't personal data."* Under GDPR they generally are.
- *"Privacy Sandbox will replace the Advertising ID on a known date."* 🟡 The timeline has moved more than once. Plan for first-party consented data.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Scoped identifiers make cross-developer tracking structurally impossible, not merely discouraged | Attribution, cohort analysis and cross-app fraud detection all get genuinely harder |
| App Set ID covers the legitimate "my own portfolio" case without a permission | Resets when the last of your apps is uninstalled — cohorts break |
| Minimisation shrinks breach blast radius and audit scope | Product loses data it *could* have used; every field needs an argument |
| Data safety + SDK Index make third-party behaviour visible and comparable | Auditing every SDK is real, recurring work each release |
| Redaction at the sink is one class and catches every call site | Regex-based redaction is imperfect; typed events beat free-text logs |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| Your own account ID for anything genuinely about the user | Device identifiers as a user proxy |
| App Set ID for portfolio analytics and anti-fraud | Advertising ID for fraud or auth 🔴 — a policy violation |
| Advertising ID only for ads/attribution, with consent and the `AD_ID` declaration | Reading it unconditionally at startup |
| `ANDROID_ID` as a local, install-scoped key | Treating it as a device identifier or a stable primary key |
| Firebase installation ID for messaging and remote config | FID as a user identifier — it resets on reinstall |
| Coarse/bucketed/aggregated telemetry | Precise location or raw PII in analytics 🔴 |

### 10 · 🔍 How to observe it
- `apkanalyzer manifest permissions app-release.apk | Select-String "AD_ID"` — whether an SDK added it for you.
- `app/build/outputs/logs/manifest-merger-release-report.txt` — which dependency contributed which permission.
- Play Console → **App content → Data safety**, and the **Play SDK Index** for per-SDK declared behaviour.
- A proxy (Charles/mitmproxy on a debug build with `debug-overrides`) against a full user journey — the only reliable way to see what your SDKs actually send.
- `Select-String -Path .\app\src -Pattern "ANDROID_ID|getDeviceId|getImei|AdvertisingIdClient" -Recurse` — the identifier surface in your own code.
- Device Settings → Privacy → **Privacy Dashboard**, and Play pre-launch report privacy warnings.

### 11 · 📚 References
- <https://developer.android.com/identity/user-data-ids>
- Android developer guide, *Best practices for unique identifiers*, and the Play Console help pages for *Data safety* and *Advertising ID* — cited by name.
- Privacy Sandbox on Android documentation — cited by name; 🟡 status and timeline change, check before committing.

---

## Security testing & tooling

🟢 **Do this:** run your tooling against the **release artifact**, not the source tree. The build changes what ships, and what ships is what the attacker has.

### 1 · In one line
Security testing on Android is artifact-first — `apkanalyzer` for the merged manifest and dex, `jadx`/`apktool` to read your own app as an attacker does, MobSF for a broad static/dynamic sweep, dependency scanning for known CVEs, and **OWASP MASVS/MASTG** as the checklist that stops it becoming a random walk.

### 2 · The problem it solves
Source review misses the things that only exist after the build: manifest merging pulls in permissions, `<queries>` and exported components from dependencies you never read; R8 changes what code is present; resource shrinking and `resources.arsc` hold strings that are not in your `res/`; the signing config decides which certificate the world sees. A team can review every file in `src/` and still ship an exported debug Activity, a `QUERY_ALL_PACKAGES` permission from an SDK, and an API key in `BuildConfig`.

### 3 · Why it was designed this way
Artifact inspection is not a preference, it is a consequence of the toolchain: the APK/AAB is the only place where all the inputs have been resolved. That is why Google's own tooling (`apkanalyzer`, Analyze APK, the Play pre-launch report) operates on the built artifact, and why the third-party ecosystem does too. **MASVS** exists for the other half of the problem — without a framework, mobile security review degenerates into whatever the reviewer happened to think of. MASVS defines verification *categories* (storage, crypto, auth, network, platform interaction, code quality, resilience, privacy) and MASTG supplies the concrete tests, so coverage becomes reviewable rather than anecdotal.

### 4 · 🏗️ How it works internally

| Tool | Layer | What it actually reads | Caveat |
|---|---|---|---|
| `apkanalyzer` / **Analyze APK** | Static, official | Merged binary manifest, dex method/class tree, `resources.arsc`, signature | Ships with the SDK; no findings engine, it shows you facts |
| `jadx` | Static, decompile | dex → readable Java/Kotlin-ish source | The single best way to see what your obfuscation bought |
| `apktool` | Static, resources | Decodes `resources.arsc` and binary XML to text; smali | Repackaging requires re-signing |
| `apksigner verify --print-certs` | Static, identity | The certificate chain and scheme versions actually applied | Run on the Play-signed artifact for the real answer |
| **MobSF** | Static + dynamic | Manifest, dex, secrets patterns, network config, runtime instrumentation | High false-positive rate; every finding needs triage |
| Frida / objection | Dynamic | Hooks running methods on a rooted device/emulator | The attacker's tool; use it to test your own assumptions |
| drozer | Dynamic, IPC | Exercises exported components, providers, intents | Older but still the most direct IPC fuzzer |
| Play **pre-launch report** | Dynamic, automated | Crawls the uploaded build on real devices | A smoke test, not an audit |
| Dependency scanning (Gradle version catalog + advisories, OWASP dependency-check, Dependabot) | Supply chain | Known CVEs in declared and transitive dependencies | Reachability matters — a CVE in unused code is not the same risk |
| Android **Lint** | Static, source | `UnsafeIntentLaunch`, `MutableImplicitPendingIntent`, `SetJavaScriptEnabled`, `WorldReadableFiles`, trust-manager checks | Cheap, runs in CI, catches the classics |
| **MASVS / MASTG** | Framework | — | Requires scoping to your threat model or it is enormous |

**Threat modelling** is the step that makes all of this cheap, and it is four questions, not a document template:

1. **Assets** — what is worth stealing? (session tokens, PII, offline content, in-app currency, the ability to act as the user)
2. **Entry points** — where can input arrive? (exported components, deep links, `PendingIntent`s, `ContentProvider`s, WebView content, network responses, restored backups, notification actions)
3. **Trust boundaries** — where does data cross from untrusted to trusted? (every one of those entry points; every IPC hop; the network)
4. **Abuse cases** — for each asset × entry point, what does a malicious *app on the same device* do? A malicious *network*? A *rooted user*? A *stolen unlocked phone*?

Run that once per feature. It takes twenty minutes and it produces the list that the tools then verify.

### 5 · Example
```powershell
# ── Artifact-level review pass — run this on every release candidate ───────────
./gradlew :app:bundleRelease :app:assembleRelease
$apk = "app/build/outputs/apk/release/app-release.apk"

# 1. Exported components, permissions and the effective queries — after merging.
apkanalyzer manifest print $apk
apkanalyzer manifest permissions $apk

# 2. Identity: which certificate and which signature schemes actually applied.
apksigner verify --print-certs --verbose $apk

# 3. What an attacker sees. Read your own manifest, WebView setup and BuildConfig.
jadx -d review $apk
Select-String -Path review\sources -Recurse -Pattern "SECRET|API_KEY|PASSWORD|BEGIN RSA"

# 4. Resources and raw XML that never existed in res/ as text.
apktool d $apk -o unpacked
Get-Content unpacked\res\xml\network_security_config.xml

# 5. Dex composition: unexpected packages are unexpected dependencies.
apkanalyzer dex packages $apk | Select-Object -First 40

# 6. Known CVEs in the dependency graph.
./gradlew :app:dependencies --configuration releaseRuntimeClasspath > deps.txt
```

```kotlin
// A regression test for the manifest facts you care about. Cheap, fast, and it
// fails the build when a dependency quietly exports something in six months.
@RunWith(AndroidJUnit4::class)
class ManifestSecurityTest {

    private val context: Context = ApplicationProvider.getApplicationContext()

    @Test
    fun noUnexpectedExportedActivities() {
        val info = context.packageManager.getPackageInfo(
            context.packageName,
            PackageManager.GET_ACTIVITIES or PackageManager.MATCH_DISABLED_COMPONENTS
        )
        val exported = info.activities.orEmpty()
            .filter { it.exported }
            .map { it.name }
            .toSet()

        assertEquals(
            setOf(
                "com.example.app.LauncherActivity",
                "com.example.app.DeepLinkActivity"
            ),
            exported
        )
    }

    @Test
    fun cleartextTrafficIsDisabled() {
        assertFalse(context.applicationInfo.flags and ApplicationInfo.FLAG_DEBUGGABLE != 0)
        assertFalse(NetworkSecurityPolicy.getInstance().isCleartextTrafficPermitted)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Do not upload a confidential release APK to a hosted scanner** without approval. It is your unreleased product and, on some services, your findings become someone else's data.
- Scanner *count* is not risk. A hundred informational findings and one exported provider are not the same thing; triage by exploitability and by what the asset is worth.
- The Play pre-launch report crawls a subset of your UI on a small device set. It is a smoke test.
- Reverse-engineering *other people's* APKs may breach their terms of service or local law. Read your own.
- Dependency scanners report CVEs in code paths you may never call. Investigate reachability before treating every advisory as a release blocker — and before ignoring one.
- Lint's security checks are off by default in some configurations. Promote the ones above to `error` in `lint.xml` so they gate CI.
- MASVS/MASTG is large. Scope it to your threat model — the L1 profile plus the resilience section is a realistic starting point for a consumer app.

### 7 · 🧠 Misconceptions
- *"Play pre-launch report covers security."* It catches crashes, some accessibility issues and a few obvious warnings on a handful of devices.
- *"A clean scanner run means the app is secure."* Automated tools find known patterns. Logic flaws — an authorization check on the wrong object, a state machine that can be re-entered — are found by people.
- *"R8 stops decompilation."* `jadx` produces readable code from an R8'd APK. Names are gone; structure is not.
- *"Security testing happens before release."* The artifact changes every release. This is a per-release gate, ideally in CI.
- *"Penetration testing replaces threat modelling."* A pen test without a threat model tests what the tester happened to try.

### 8 · ✅❌ Pros & cons
| ✅ Pros | ❌ Costs |
|---|---|
| Artifact inspection finds release-only problems that no source review can | Requires a release build and a secure-handling process for it |
| `apkanalyzer` + Lint + a manifest instrumentation test is a CI gate you can build in a day | Only covers what you thought to assert |
| MASVS turns "did we check everything?" into a reviewable list | Full coverage is heavy; needs scoping to be useful |
| Dependency scanning catches supply-chain issues you would never find by reading | Noisy; reachability analysis is manual |
| `jadx` on your own app is the most persuasive artefact in any "let's hide the key" debate | Reading decompiled output is slow work |

### 9 · 🎯 When to use / avoid
| Use | Avoid / use instead |
|---|---|
| `apkanalyzer` + `apksigner` + Lint on every release candidate in CI | A manual review that happens when someone remembers |
| MASVS/MASTG for finance, health, identity and children's apps | Full MASTG on an internal tool — scope it |
| MobSF/drozer/Frida in a lab, on your own builds | Uploading unreleased artifacts to public scanners 🔴 |
| An instrumentation test asserting the exported surface | Trusting that nobody will add `exported="true"` in a hurry |
| Threat modelling per feature, before the tools run | Running tools and calling the output a threat model |

### 10 · 🔍 How to observe it
- `apkanalyzer manifest print`, `apkanalyzer dex packages`, `apkanalyzer files list` — three commands that answer most "what shipped?" questions.
- `./gradlew :app:lintRelease` with security checks promoted to `error` in `lint.xml`.
- `app/build/outputs/logs/manifest-merger-release-report.txt` — the provenance of every merged manifest element.
- Play Console → **Pre-launch report** → Security & trust warnings, and → **App integrity** for signing and integrity state.
- `adb shell am start` / `am broadcast` / `content query` against your own exported surface — the cheapest IPC fuzzing available.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/risks>
- Android Studio guide, *Analyze your build with APK Analyzer* / `apkanalyzer` command-line reference, and the Android Lint checks reference — cited by name.
- OWASP **MASVS** and **MASTG** (mas.owasp.org), and the MobSF project documentation — cited by name.
- Play Console help, *Use the pre-launch report to identify issues* — cited by name; CI wiring is covered in [17 · Testing](17-testing.md).

---

## Precise definitions

Security discussions go wrong when two people use one word for two things. These are the distinctions that matter in design review.

| Term | Precise meaning | Commonly confused with |
|---|---|---|
| **Authentication** | Proving *who* the principal is (credential, biometric, token exchange) | Authorization — a signed-in user is not an entitled user |
| **Authorization** | Deciding *what* an already-identified principal may do, per object | Authentication — most real breaches are authz bugs on an authenticated session |
| **Confidentiality** | Nobody unauthorised can *read* it (encryption) | Integrity — AES-CBC without a MAC keeps the plaintext secret and lets an attacker flip bits |
| **Integrity** | Nobody can *change* it undetected (MAC, AEAD, signature) | Confidentiality — a signed plaintext is tamper-evident but fully readable |
| **Authenticity** | The data came from the claimed origin (signature, AEAD with a shared key) | Integrity — integrity alone says "unchanged", not "from whom" |
| **Obfuscation** | Renaming and restructuring to raise *reading* cost. Reversible by definition — the CPU must be able to run it | Encryption — obfuscation has no key and no security proof |
| **Encryption** | A keyed, invertible transform whose security rests on the key, not the algorithm | Encoding (Base64) and hashing (SHA-256), which are neither keyed nor secret |
| **Hashing** | One-way, keyless digest. Fine for integrity, useless as anonymisation of low-entropy inputs | Encryption — a hash cannot be reversed *by you either* |
| **Permission** | A manifest-declared capability, enforced by the framework and (for many) the kernel | AppOps — a per-app, per-operation runtime toggle that can revoke behaviour the permission still nominally grants |
| **App sandbox** | Kernel-enforced isolation: a distinct Linux UID per app, plus an SELinux domain | "The app can't access that" as a framework convention — the sandbox is a kernel guarantee |
| **DAC** | Discretionary Access Control — UID/GID file ownership; the owner may relax it | MAC — which the owner *cannot* relax |
| **MAC** | Mandatory Access Control — SELinux policy applied regardless of file ownership | DAC — `chmod 777` still fails against a denying SELinux domain |
| **Exported component** | Reachable by other apps' Intents; every input is attacker-controlled | "Public" in the Kotlin sense — visibility modifiers are irrelevant to IPC |
| **URI permission grant** | A temporary, revocable, per-URI read/write capability handed to a specific package via `FLAG_GRANT_*_URI_PERMISSION` | A permission — grants are transient and scoped to one URI |
| **Attestation** | A statement about a key or a device, signed by hardware or by Google, verifiable by a remote party | Detection — a local check the client could simply remove |
| **Nonce** | A server-issued, single-use value binding a response to one request | A random number the client generated — which proves nothing |
| **Certificate pinning** | Restricting accepted server certificates to a specific key set, overriding normal CA trust | TLS — TLS already authenticates the server; pinning narrows *which* authentication is acceptable |
| **Encryption at rest** | Data unreadable without a key when the storage medium is examined offline | Protection from a rooted device or from the running app's own process, which it does not provide |
| **Secret** | A value whose disclosure breaks security, and which therefore cannot ship in a client | An API key with no privileges, which is an identifier, not a secret |

**End-to-end call paths worth remembering:**

- **A dangerous-permission read.** App calls a framework API → the system service checks the permission via `PackageManager`/`AppOpsManager` → the check happens in the **system server**, not in your process → for storage/location/camera the kernel or the HAL also enforces at the UID/SELinux layer. Two independent boundaries, which is why revoking a permission at runtime works even for an app that is already running.
- **A cross-app file share.** App A calls `FileProvider.getUriForFile` → puts the `content://` URI in an Intent with `FLAG_GRANT_READ_URI_PERMISSION` → ActivityManager records a transient grant for the resolved package → App B opens the URI → `ContentResolver` checks the grant, not the filesystem → App A's `filesDir` is never exposed and the grant dies with the task.
- **An HTTPS request.** OkHttp builds the socket → the platform `TrustManager` applies the effective **Network Security Config** for the domain (trust anchors, cleartext policy, pin set, debug overrides) → certificate chain validated → optional pin comparison against the SPKI hashes → only then does your interceptor chain see a response. Everything about trust is decided before your code runs.
- **A Keystore signing operation.** App asks for a `Signature`/`Cipher` handle → keystore2 (formerly `keystore`) mediates → **KeyMint** in the TEE (or StrongBox on a discrete secure element) performs the operation on key material that has never been in your process → auth-bound keys additionally require a fresh biometric/LSKF result to be presented before use.

---

## 🧩 Design patterns in play

Tagged ✅ where the mapping is canonical, 🟡 where it is an approximation. Full treatments live in the companion guide.

| Android mechanism | Pattern | Why |
|---|---|---|
| Framework permission enforcement in the system server | **Protection Proxy** ✅ | A stand-in that mediates access and applies an access-control decision before forwarding to the real subject — [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) |
| `FileProvider` exposing `content://` for a `File` | **Adapter** ✅ | Converts a filesystem path into the `ContentProvider` interface the rest of the system speaks — [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) |
| `KeyGenParameterSpec.Builder`, `LocationRequest.Builder`, `IntegrityTokenRequest.builder()` | **Builder** ✅ | Many optional, interdependent parameters; a validated immutable product at `build()` — [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) |
| `NetworkSecurityConfig` selecting trust anchors per domain | **Strategy** ✅ | Interchangeable trust-evaluation algorithms selected by configuration, not by branching in code — [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) |
| `ActivityResultContracts.RequestPermission` | **Command** ✅ + callback | The request is reified as an object, handed to a launcher, and survives process death — [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) |
| A `SecurityGateway` wrapping Keystore, pinning and integrity behind one app-facing type | **Facade** ✅ | One coherent interface over several awkward subsystems — [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) |
| `<pin-set>`, `data_extraction_rules.xml`, backup rules | **Policy Object** 🟡 | Declarative externalised policy consulted by the framework; **not** a GoF pattern — closest to [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) expressed as data |
| Server-side verdict pipeline (decode → package → cert → nonce → freshness → verdicts) | **Chain of Responsibility** 🟡 | Ordered handlers each able to reject; unlike GoF, every stage must pass rather than one handling it — [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) |
| `EncryptedSharedPreferences` / an encrypting DataStore `Serializer` | **Decorator** 🟡 | Adds encryption around an existing storage interface without changing its contract — [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#decorator) |

> `AppOpsManager` is **not** an Observer: it is a per-app operation-mode table the system consults. `PermissionChecker` is a static utility, **not** a Factory. `SecurityManager` in the JDK sense does not exist on Android at all.

---

## 🎤 Senior-level questions

**1. Why is "an app cannot read another app's data" a kernel guarantee rather than a framework rule?**
> Because each app is installed under a distinct Linux UID and runs in its own SELinux domain. `/data/data/<pkg>` is owned by that UID with no world access, so `open()` from another app fails in the kernel — the framework never gets a chance to be bypassed. That is why root, which sidesteps the kernel check, breaks the model entirely, and why `sharedUserId` (which deliberately collapses two apps into one UID) is deprecated: it removed the boundary the whole design rests on.

**2. Why were runtime permissions designed so `shouldShowRequestPermissionRationale` returns `false` in two opposite situations?**
> The API only answers one question: "would the system show a dialog with value if you asked now?" Before the first request the answer is no (just ask), and after a permanent denial the answer is also no (asking is a no-op). The platform deliberately does not expose "permanently denied", because that would let apps detect and harass users who said no. The consequence for you is that the tri-state must be reconstructed from app-owned state — persist "we have requested this permission at least once" and combine it with the live `checkSelfPermission` result and the rationale flag.

**3. Diagnose: after raising `targetSdk` to 30, `resolveActivity()` started returning `null` for an app we know is installed, but only on some devices.**
> Package visibility filtering. From API 30, apps you have not declared in `<queries>` (and that do not match one of the automatic-visibility rules) are invisible to `queryIntentActivities`/`resolveActivity`/`getPackageInfo`. It is device-dependent because visibility is automatic if the other app is a launcher-visible dependency, shares a signature, or has already interacted with you. Fix: declare a `<queries>` entry for the specific intent or package, and stop using `resolveActivity` as a guard — call `startActivity` in a `try`/`catch (ActivityNotFoundException)`, which works regardless of visibility.

**4. Diagnose: our map feature degraded to city-block accuracy for a subset of users after we raised `targetSdk` to 31+, with no permission denial in the logs.**
> On API 31+ the runtime dialog offers **Approximate** even when you requested `ACCESS_FINE_LOCATION`, and the user can pick it. The grant then contains `ACCESS_COARSE_LOCATION` only — `checkSelfPermission(ACCESS_FINE_LOCATION)` returns denied while coarse is granted, so a coarse-only check sees a success. You must request the coarse/fine pair, inspect the returned map, and design a working coarse mode. Requesting fine alone on API 31+ is a manifest error the tooling flags.

**5. When is certificate pinning worth its operational hazard, and what makes it dangerous?**
> Pinning defends against a mis-issued or attacker-controlled CA and against enterprise MITM proxies. The hazard is that a pin is a hard failure with no recovery path in the field: if the server's key rotates and the shipped app has no matching backup pin, every installed version breaks until users update — and you cannot ship a fix to an app that can no longer reach your API. It is worth it for finance/health/identity apps, with at least one backup pin, an expiration date on the pin set, a documented rotation runbook, and server-side monitoring of pinning failures. For most apps, a strict Network Security Config (no cleartext, no user CAs) gets the majority of the benefit with none of the outage risk.

**6. Why did `FLAG_IMMUTABLE` become mandatory on API 31+, and what was the actual attack?**
> A mutable `PendingIntent` runs with *your* app's identity but lets the receiving app fill in blank fields of the wrapped Intent via `Intent.fillIn()`. A malicious receiver could point it at one of your non-exported components, or at a `content://` URI, and your app would then perform that action on its behalf — the confused-deputy pattern. Immutability removes the fill-in capability entirely. When you genuinely need the recipient to supply data, use `FLAG_IMMUTABLE` plus a fully-specified explicit Intent, and if you truly need mutability, set an explicit component and validate every extra on receipt.

**7. Diagnose: our signature-level permission works in debug but silently fails for Play-installed users.**
> Play App Signing. Your locally-built APK is signed with the upload key; the artifact users install is re-signed by Google with the app-signing key. Any comparison against a hardcoded fingerprint, and any signature-permission relationship with a sibling app signed by a different key, breaks in production only. Read the app-signing certificate SHA-256 from Play Console → App integrity and use *that* everywhere — including the digest your Play Integrity server-side check compares.

**8. Diagnose: users report "Sign in again" loops after changing their screen lock or enrolling a new fingerprint.**
> Keys generated with `setUserAuthenticationRequired(true)` and `setInvalidatedByBiometricEnrollment(true)` are permanently invalidated when biometric enrolment changes; keys requiring a secure lock screen are invalidated when the lock is removed. Using them then throws `KeyPermanentlyInvalidatedException`. The bug is treating that as a fatal error. The correct handling is to catch it, delete the key alias, clear the ciphertext it protected, and route the user through a normal re-authentication — one prompt, not a loop.

**9. Why does local encryption of an auth token not solve the "stolen token" problem?**
> Because the process that decrypts must hold the key, and on a compromised device the attacker is inside that process. Encryption at rest protects against offline examination of storage — a pulled backup, a lost device, an over-broad `ContentProvider` — not against an attacker with code execution as your UID. The real mitigations are on the server: short token lifetimes, refresh-token rotation with reuse detection, device binding via a Keystore key with `setUserAuthenticationRequired`, and server-side revocation. Encrypt anyway (it costs little), but do not price the risk as if it were solved.

**10. How do you write a deep-link entry point that is safe to expose?**
> Treat every extra and every path segment as attacker input. Verify the link at the platform level with App Links (`autoVerify="true"` plus a hosted `assetlinks.json`) so a custom scheme cannot be squatted; then, inside the Activity, validate the target against an allowlist rather than reflecting it. Never take a `Uri`/`Intent` from an extra and `startActivity` it — that is intent redirection, and Lint's `UnsafeIntentLaunch` flags it. Never let a deep link perform a state-changing action without an authenticated, deliberate user step.

**11. Why is a client-side root check ineffective, and what replaces it?**
> The check is a branch inside the binary the attacker is modifying; patching it out is a beginner-level smali edit, and public bypass frameworks automate it. What replaces it is a statement produced outside the client and verified outside the client: **Play Integrity**, with a server-issued nonce, verified server-side against your package name and Play app-signing certificate digest, and used as one input to a risk decision. Client-side detection remains useful only as telemetry.

**12. Diagnose: a security report says our app writes files outside its target directory when importing a user-supplied archive.**
> Zip Slip. `ZipEntry.getName()` is attacker-controlled and may contain `../` sequences, so naive `File(destDir, entry.name)` resolves outside `destDir`. The fix is to canonicalise (`File.canonicalFile`/`canonicalPath`) the resolved target and reject anything whose path does not start with the canonicalised destination *plus* the separator — plus enforcing an entry-count and uncompressed-size budget to avoid zip bombs.

**13. `androidx.security:security-crypto` is deprecated. What is the migration, and what must not change?**
> The library was a thin wrapper: Tink for the primitives, Keystore for the master key. Migrating means owning those two pieces directly — a Keystore AES-GCM key (or Tink) and your own encrypting `Serializer` in front of DataStore. What must not change is the threat model: this protects data at rest against offline access, not against a compromised device. Migration must also read the legacy store with the old five-argument `EncryptedSharedPreferences.create` overload once and re-write into the new one, because there is no automatic conversion. 🟡 Verify the current status and recommended replacement on the AndroidX security release page before starting.

**14. Where do you put an API key that the app must send, and why is every "hiding" technique wrong?**
> Nowhere in the app, if it is genuinely a secret. `BuildConfig`, string resources, `local.properties`-injected values, obfuscated constants and native `.so` strings are all in the artifact and all recoverable — R8 will even constant-fold your "computed" key back into a literal. If a value must be secret, the operation that needs it belongs on your server, behind an endpoint authenticated with a short-lived per-user token. If the value only identifies your app (a Maps key, a Firebase config), it is not a secret — restrict it by package name and signing certificate on the provider's side and stop trying to hide it.

**15. Why does Android no longer offer a reliable device identifier, and what do you use instead?**
> Because a stable, unresettable, cross-app identifier is a tracking primitive with no user control, which is exactly what the platform set out to remove. `ANDROID_ID` was scoped to `(signing key, user, device)` in API 26; hardware IDs became privileged in API 29; the Advertising ID needs the `AD_ID` permission from API 33 and returns zeros when the user opts out. Use an account ID for user identity, App Set ID for correlation across your own portfolio, the Firebase installation ID for per-install state — and accept that attempting to rebuild a stable device ID by fingerprinting is a Play policy violation.

---

## ✅ Best practices checklist

🔴 hard rule · 🟠 judgement call

1. 🔴 Set `android:exported` explicitly on every component with an intent filter; default to `false` and justify every `true` in review.
2. 🔴 Create every `PendingIntent` with `FLAG_IMMUTABLE`; if you need mutability, set an explicit component and validate every extra.
3. 🔴 Never `startActivity`/`startService` an `Intent` or `Uri` taken from an extra — validate against an allowlist and keep Lint's `UnsafeIntentLaunch` at `error`.
4. 🔴 Pass `RECEIVER_EXPORTED`/`RECEIVER_NOT_EXPORTED` on every runtime `registerReceiver` (API 34+ enforces it).
5. 🔴 Share files only through `FileProvider` with per-URI grants; never put a `file://` URI in an Intent.
6. 🔴 Canonicalise and prefix-check every extracted archive entry, and cap entry count and uncompressed size.
7. 🔴 Never build SQL by string concatenation — use bound parameters, and allowlist any dynamic identifier in `@RawQuery`.
8. 🔴 Never call `addJavascriptInterface` for content you do not control; use `WebViewAssetLoader` for local assets and Custom Tabs for third-party URLs.
9. 🔴 Ship a Network Security Config that forbids cleartext and does not trust user CAs; confine any relaxation to `<debug-overrides>`.
10. 🔴 Verify Play Integrity tokens **server-side** — package name, app-signing certificate digest, nonce/request hash, freshness, then verdicts.
11. 🔴 Keep no secret in the APK: no keys in `BuildConfig`, resources, obfuscated constants or native libraries. Server-side or nothing.
12. 🔴 Declare `dataExtractionRules` (API 31+) *and* `fullBackupContent`, and exclude every credential, token and key-derived file.
13. 🔴 Handle `KeyPermanentlyInvalidatedException` by deleting the alias, clearing its ciphertext, and re-authenticating — never by looping.
14. 🔴 Request `ACCESS_BACKGROUND_LOCATION` only in a second, separate request after foreground location is already granted.
15. 🟠 Declare the narrowest `<queries>` you need; treat `QUERY_ALL_PACKAGES` as requiring a Play-policy justification you can defend.
16. 🟠 Request `ACCESS_COARSE_LOCATION` alone unless precision is genuinely required, and always ship a working approximate-location mode.
17. 🟠 Reconstruct the permission tri-state from app-owned "has been requested" state plus `checkSelfPermission` and the rationale flag — re-check on every resume.
18. 🟠 Use `ActivityResultContracts` (or `rememberLauncherForActivityResult`) rather than `onRequestPermissionsResult`.
19. 🟠 Prefer the photo picker and `ACTION_IMAGE_CAPTURE` over holding camera/storage permissions when you do not need a live preview.
20. 🟠 Set `FLAG_SECURE` on windows showing credentials, payment details or health data, and mark sensitive clipboard content with `EXTRA_IS_SENSITIVE` (API 33+).
21. 🟠 Set `filterTouchesWhenObscured` on destructive and consent-granting controls.
22. 🟠 Store credentials in `Context.noBackupFilesDir` or Keystore-wrapped, never in plain `SharedPreferences`.
23. 🟠 Use `setIsStrongBoxBacked(true)` with a `StrongBoxUnavailableException` fallback rather than assuming availability.
24. 🟠 Pin certificates only with a backup pin, an expiration date, a rotation runbook, and server-side failure monitoring.
25. 🟠 Verify App Links with `autoVerify="true"` and a hosted `assetlinks.json`; never rely on an unverified custom scheme for anything sensitive.
26. 🟠 Redact PII at the logging/analytics sink, not at each call site, and audit crash-reporter breadcrumbs and custom keys.
27. 🟠 Gate every SDK's *initialisation* behind consent — initialisation is when the first beacon fires.
28. 🟠 Keep the Play Data safety declaration a derivative of an owned data inventory that includes third-party SDK behaviour.
29. 🟠 Run `apkanalyzer`, `apksigner verify --print-certs` and `lintRelease` on every release candidate in CI, with an instrumentation test asserting the exported surface.
30. 🟠 Threat-model each feature — assets, entry points, trust boundaries, abuse cases — before reaching for tools.

---

**Previous:** [← 17 · Testing](17-testing.md) · **Index:** [README](README.md) · **Next:** [19 · Android Platform Internals →](19-platform-internals.md)
