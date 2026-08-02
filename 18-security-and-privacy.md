# 18 · Security & Privacy

> Security on Android is the shape of the OS: Linux UIDs, SELinux labels, Binder identity, permissions, Play policy, cryptography, and privacy expectations all deciding whether user data moves at all.

**In this chapter:**
[Security model](#the-android-security-model-from-first-principles) · [Permissions](#permissions-the-user-mediated-api-boundary) · [Location](#location-privacy-and-power) · [Camera and sensitive hardware](#camera-microphone-and-sensitive-hardware) · [Data at rest](#data-at-rest-backups-keystore-and-local-encryption) · [Data in transit](#data-in-transit-tls-network-security-config-and-pinning) · [Vulnerability catalogue](#secure-coding-on-android-the-vulnerability-catalogue) · [Integrity](#anti-tamper-integrity-and-reverse-engineering-realism) · [Privacy compliance](#privacy-compliance-and-identifiers) · [Testing](#security-testing-and-tooling) · [Checklist](#-best-practices-checklist)

---

## The Android security model from first principles

| Template slot | Answer |
|---|---|
| **In one line** | Android app isolation is a kernel-enforced UID + SELinux boundary, not a social convention. |
| **The problem it solves** | Billions of mutually untrusted apps need to run on one device without reading each other's files, devices, sensors, or IPC surfaces by default. |
| **Why designed this way** | The **security sandbox** and **fragmentation** forces require cheap, per-process enforcement that works even if an app is malicious or obsolete. |
| **How it works internally** | Package install assigns an appId/UID; Zygote forks the app process and drops to that UID; Linux DAC file permissions and SELinux MAC labels are enforced by the kernel; Binder carries caller UID/PID to `system_server`, which checks PackageManager permissions and AppOps. |

```mermaid
flowchart TB
    boot[Verified Boot / AVB] --> init[init]
    init --> z[Zygote preloads ART/framework]
    init --> ss[system_server policy decision point]
    z --> a[App A UID 10123\nSELinux untrusted_app]
    z --> b[App B UID 10124\nSELinux untrusted_app]
    a -. DAC/MAC denied .-> bd[/data/user/0/app.b/]
    a -->|Binder call includes UID/PID| ss
    ss --> pm[PackageManager permissions/signatures]
    ss --> ops[AppOps runtime modes]
```

| Layer | Enforcer | Practical consequence |
|---|---|---|
| Linux UID | Kernel DAC | `/data/user/0/<package>` is owned by one UID. |
| SELinux | Kernel MAC | Even privileged processes need allow rules. |
| Binder identity | Binder driver/framework | Services know the caller UID and can check permissions. |
| Verified Boot | Bootloader/AVB | System partition tampering is detected before Android boots. |
| seccomp | Kernel syscall filters | App processes get a reduced syscall surface. |
| App signing | Package installer/APK Signature Scheme v2/v3/v4 | Updates, signature permissions, and Play Integrity app verdicts bind to signing keys. |

⚠️ **Caveats & gotchas**
- `sharedUserId` is 🔴 deprecated; it weakens the modern assumption that one package owns one UID.
- Root/kernel compromise can bypass many app-level guarantees; hardware-backed Keystore and server checks only raise cost.
- Cross-link the process, Zygote, Binder, and SELinux deep dive in [19 · Platform Internals](19-platform-internals.md).

🧠 **Misconception:** "Permissions are the sandbox." Actually the sandbox exists before any permission is granted; permissions are controlled exceptions for platform APIs and cross-app data flow.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Kernel enforcement is fast and hard to bypass from app code. | Debugging denial paths requires understanding UID, SELinux, Binder, and AppOps. |
| Per-UID storage gives simple private files. | Shared data must be explicit: providers, URI grants, or IPC. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Rely on the sandbox for ordinary app-private files. | Treating client storage as secure against rooted users or live process compromise. |
| Use Binder/ContentProvider permissions for cross-app APIs. | `sharedUserId`, world-readable files, broad exported components. |

🔍 **How to observe it**
- `adb shell ps -A -o USER,PID,NAME | grep your.package` shows app UID/processes.
- `adb shell run-as your.package ls files` works only for debug/same package UID.
- `adb shell dumpsys package your.package` shows UID, signatures, permissions, backup state.

📚 **References**
- <https://source.android.com/docs/security/features/selinux>
- <https://developer.android.com/privacy-and-security/security-best-practices>
- <https://source.android.com/docs/security/features/verifiedboot>

---

## Permissions: the user-mediated API boundary

| Template slot | Answer |
|---|---|
| **In one line** | Permissions are revocable contracts for crossing from your sandbox into protected platform data or capabilities. |
| **The problem it solves** | Install-time all-or-nothing consent was hostile to users; modern Android needs contextual, revocable, granular access. |
| **Why designed this way** | The **security sandbox**, **user privacy**, and **fragmentation** forces require late grants while preserving old apps through targetSdk gates. |
| **How it works internally** | `PackageManagerService` stores declared permissions/protection levels; runtime grants and AppOps modes are checked by services such as location, camera, media, notifications, and usage stats before data is returned. |

| Protection level | Granted by | Examples | Notes |
|---|---|---|---|
| `normal` | Installer | Internet, vibration | Low direct privacy risk; still disclose data use. |
| `dangerous` | User/runtime | Camera, mic, location, contacts | Subject to denial, revoke, one-time, auto-reset. |
| `signature` | Matching signing cert | Same-vendor APIs | Best for app suites you sign. |
| `signatureOrSystem` | Legacy system/signature | OEM/system APIs | 🔴 legacy; prefer `signature`/privileged allowlist. |
| `privileged` | Priv-app allowlist | Telephony/system controls | Only for system partition privileged apps. |
| `appop` | Permission + AppOps | Usage stats, exact alarm gates | Runtime mode checked per call. |

### Runtime permission flow

```kotlin
class CameraPermissionScreen : ComponentActivity() {
    private val requestCamera = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        if (granted) openCameraPreview() else showCameraUnavailableState()
    }

    fun onScanReceiptClicked() {
        when {
            ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) ==
                PackageManager.PERMISSION_GRANTED -> openCameraPreview()
            ActivityCompat.shouldShowRequestPermissionRationale(this, Manifest.permission.CAMERA) ->
                showRationaleThen { requestCamera.launch(Manifest.permission.CAMERA) }
            else -> requestCamera.launch(Manifest.permission.CAMERA)
        }
    }
}
```

| App-owned state | `shouldShowRequestPermissionRationale()` | Interpretation | UX |
|---|---:|---|---|
| Never asked | `false` | First request or policy-disabled | Explain inline, request once. |
| Asked once, denied | `true` | User denied without "don't ask again" | Show rationale and retry. |
| Asked before, permanently denied | `false` | Don't ask again or policy | Link to Settings; do not loop dialogs. |

```kotlin
@Composable
fun RuntimePermissionGate(onGranted: () -> Unit) {
    var askedBefore by rememberSaveable { mutableStateOf(false) }
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        askedBefore = true
        if (granted) onGranted()
    }
    Button(onClick = { launcher.launch(Manifest.permission.RECORD_AUDIO) }) {
        Text(if (askedBefore) "Try microphone again" else "Enable microphone")
    }
}
```

⚠️ **Caveats & gotchas**
- Permission groups are UI grouping, not a stable grant unit; granting one member no longer grants siblings.
- `shouldShowRequestPermissionRationale()` cannot distinguish never-asked from permanently-denied without app-owned state.
- Accompanist Permissions is 🔴 deprecated/superseded; use `rememberLauncherForActivityResult` with Activity Result contracts.
- One-time permissions (API 30+) and auto-reset of unused app permissions (API 30+, backported to API 23 through Play services) mean you must re-check every use.
- Special access permissions use Settings flows: `SYSTEM_ALERT_WINDOW`, `MANAGE_EXTERNAL_STORAGE`, `SCHEDULE_EXACT_ALARM`, `PACKAGE_USAGE_STATS`, `REQUEST_INSTALL_PACKAGES`.

| Special access | Intent/API path | Why special | Safer alternative |
|---|---|---|---|
| `SYSTEM_ALERT_WINDOW` | `ACTION_MANAGE_OVERLAY_PERMISSION` | Overlay/tapjacking risk | In-app UI, bubbles, notifications. |
| `MANAGE_EXTERNAL_STORAGE` | all-files settings | Broad file visibility | Photo Picker, SAF, MediaStore. |
| `SCHEDULE_EXACT_ALARM` | exact-alarm settings | Battery/wakeup cost | WorkManager/JobScheduler/inexact alarm. |
| `PACKAGE_USAGE_STATS` | usage-access settings | Reveals behavior | Aggregated consented analytics. |
| `REQUEST_INSTALL_PACKAGES` | unknown-app install settings | Side-load risk | Play in-app updates/browser handoff. |

### Package visibility filtering (API 30+)

| Symptom | Root cause | Fix |
|---|---|---|
| `resolveActivity()` returns `null` | Package visibility hides handlers | Add precise `<queries>` entries. |
| API 29 works, API 30+ fails | Query filtering behavior | Test on API 30+ clean install. |
| Play rejection | `QUERY_ALL_PACKAGES` not approved | Remove broad query or justify core use. |

```xml
<manifest>
    <queries>
        <intent>
            <action android:name="android.intent.action.VIEW" />
            <data android:scheme="https" />
        </intent>
        <package android:name="com.example.partner" />
    </queries>
</manifest>
```

🧠 **Misconceptions**
- Runtime permission granted means forever — actually the user, auto-reset, one-time grant expiry, approximate location, and AppOps can revoke or downgrade.
- `onRequestPermissionsResult` is current — 🔵 historical; use Activity Result contracts.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Contextual consent improves trust. | More denial and re-request states. |
| AppOps enables post-grant controls. | Silent policy/OEM modes can surprise tests. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Request in context and degrade gracefully. | First-launch permission walls. |
| Prefer contracts/pickers over permissions. | Broad storage/location just for convenience. |

🔍 **How to observe it**
- `adb shell dumpsys package your.package` for grants.
- `adb shell appops get your.package` for AppOps.
- Play Console policy warnings for sensitive permissions: SMS/Call Log, Accessibility, `QUERY_ALL_PACKAGES`, exact alarms, background location.

📚 **References**
- <https://developer.android.com/training/permissions/requesting>
- <https://developer.android.com/guide/topics/permissions/overview>
- <https://developer.android.com/training/package-visibility>

---

## Location privacy and power

| Template slot | Answer |
|---|---|
| **In one line** | Location is a high-entropy identifier, a battery sink, and a Play-policy-sensitive permission. |
| **The problem it solves** | Apps need context, navigation, geofencing, and local relevance without silently building a user's life map. |
| **Why designed this way** | **Battery**, **privacy**, and **fragmentation** split access into coarse/fine, foreground/background, one-time/session, and user-downgradable precision. |
| **How it works internally** | Platform `LocationManagerService` and GMS `FusedLocationProviderClient` combine GNSS, Wi‑Fi, cell, Bluetooth, sensor, cache, and batching sources, then permissions/AppOps filter precision and delivery. |

```kotlin
suspend fun currentApproxOrPreciseLocation(
    client: FusedLocationProviderClient,
    cancellationToken: CancellationToken
): Location? = client.getCurrentLocation(
    Priority.PRIORITY_BALANCED_POWER_ACCURACY,
    cancellationToken
).await()
```

| Need | Permission/API | Battery | Policy risk | Notes |
|---|---|---:|---:|---|
| Nearby stores/weather | Coarse foreground + `getCurrentLocation` | Low | Low | Approximate usually enough. |
| Turn-by-turn navigation | Fine foreground service type `location` | High | Medium | Persistent notification expected. |
| Family safety sharing | Background location | High | High | Two-step request + Play review. |
| Home automation | GeofencingClient + background | Medium | High | Doze/OEM delays are real. |
| Fitness route | Fine foreground service | High | Medium | Explicit pause/stop controls. |

⚠️ **Caveats & gotchas**
- API 31+ users can grant approximate even if you request fine.
- `ACCESS_BACKGROUND_LOCATION` needs foreground grant first, then a separate background flow; Play review requires a core feature.
- `lastLocation` is cached and can be null/stale; `getCurrentLocation` is one-shot; `requestLocationUpdates` is continuous and costly.
- Geofences have limits and reliability caveats under Doze, battery saver, reboot, radio loss, and OEM restrictions.
- If GMS is unavailable, use platform `LocationManager` with fewer fused conveniences.
- Activity Recognition is a separate permission/API surface and also privacy-sensitive.
- Mock locations and developer settings can affect fraud assumptions; do not trust client location for high-value decisions.

🧠 **Misconceptions**
- Fine location is required for all maps — many discovery/search flows can use coarse or user-entered place.
- Background geofencing is exact — it is opportunistic and power-managed.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Fused provider balances accuracy and battery. | Depends on Play services. |
| Coarse/approximate protects users. | Requires product designs that tolerate uncertainty. |
| Geofencing avoids polling. | Delivery is not deterministic. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Coarse/session location for contextual UI. | Precise/background for analytics. |
| Background only when the user expects ongoing value. | Hiding collection behind generic rationale. |

🔍 **How to observe it**
- Emulator location controls and `adb shell cmd location` simulate providers.
- Battery Historian/Perfetto show wakelocks and GPS/radio cost.
- Privacy Dashboard shows recent access.

📚 **References**
- <https://developer.android.com/develop/sensors-and-location/location/permissions>
- <https://developers.google.com/android/reference/com/google/android/gms/location/FusedLocationProviderClient>
- <https://developer.android.com/training/location/geofencing>

---

## Camera, microphone, and sensitive hardware

| Template slot | Answer |
|---|---|
| **In one line** | Hardware sensors are privacy-visible capabilities; prefer delegated capture when you do not need a live stream. |
| **The problem it solves** | Many apps need a receipt/avatar/photo, not continuous access to a camera or mic stream. |
| **Why designed this way** | User trust and **security sandbox** pressure produced privacy indicators, global toggles, and picker/capture contracts. |
| **How it works internally** | Camera and audio services broker device access; runtime permissions, AppOps, foreground state, and API 31+ global toggles can deny access even after a grant. |

```kotlin
// No CAMERA permission needed for delegated still-image capture.
val takePicture = registerForActivityResult(ActivityResultContracts.TakePicture()) { saved ->
    if (saved) uploadUserChosenReceipt()
}

// For existing media, prefer Photo Picker over READ_MEDIA_* permissions.
val pickImage = registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
    uri?.let(::showPreview)
}
```

| Signal | Since | User control | Engineering implication |
|---|---|---|---|
| Camera/mic green indicators | API 31+ | System UI dot/chip | Do not surprise users with background capture. |
| Camera/mic global toggles | API 31+ | Quick Settings/privacy settings | Handle immediate Camera/AudioRecord failure. |
| Clipboard toast | API 33+ | System toast on paste | Avoid background clipboard reads; mark sensitive clips. |
| `FLAG_SECURE` | Long-standing | App window flag | Blocks normal screenshots/recents/recording, not external cameras/root. |

⚠️ **Caveats & gotchas**
- `ACTION_IMAGE_CAPTURE` is inconsistent unless you provide a `content://` output URI.
- CameraX API depth lives in [21 · Library Ecosystem](21-library-ecosystem.md); this chapter focuses on privacy posture.
- Privacy indicators are not a replacement for in-app explanation when access is surprising.

🧠 **Misconception:** If I request `CAMERA`, I also need storage — no; use `FileProvider`, Photo Picker, or scoped media APIs.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Delegated capture reduces permission surface. | Less control over preview and capture pipeline. |
| Photo Picker gives narrow URI grants. | Not for live QR/AR/camera analysis. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| System picker/contracts for avatars, attachments, receipts. | Live camera permission for one-off media selection. |
| Live camera/mic only when continuous frames/audio are core. | Background sensor access without prominent value. |

🔍 **How to observe it**
- Privacy Dashboard and sensor indicators.
- `adb shell cmd appops get your.package CAMERA RECORD_AUDIO`.
- Play pre-launch report warnings for unexpected sensor access.

📚 **References**
- <https://developer.android.com/training/data-storage/shared/photopicker>
- <https://developer.android.com/media/camera/camerax>

---

## Data at rest: backups, Keystore, and local encryption

| Template slot | Answer |
|---|---|
| **In one line** | Local encryption reduces blast radius, especially backup/root/exfiltration risk; it does not make a compromised client trustworthy. |
| **The problem it solves** | Plain tokens in prefs, broad backups, and exported files turn device or cloud compromise into account compromise. |
| **Why designed this way** | Android already has file-based encryption, so app-level crypto is for secrets with different threat boundaries. |
| **How it works internally** | App files are UID-private; Auto Backup/Data Extraction Rules decide cloud/device transfer; Keystore keys are non-exportable and may be TEE or StrongBox-backed. |

```kotlin
fun generateAesKey(alias: String) {
    val spec = KeyGenParameterSpec.Builder(
        alias,
        KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
    )
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setUserAuthenticationRequired(true)
        .setUserAuthenticationParameters(
            30,
            KeyProperties.AUTH_BIOMETRIC_STRONG or KeyProperties.AUTH_DEVICE_CREDENTIAL
        )
        .build()

    KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        .apply { init(spec) }
        .generateKey()
}
```

| Storage | Backed up? | Visibility | Good for | Avoid for |
|---|---:|---|---|---|
| `filesDir` | Usually, unless excluded | App UID | Durable private files | Bearer tokens unless excluded/encrypted. |
| `cacheDir` | No durability | App UID | Recomputable cache | Source of truth. |
| `noBackupFilesDir` | No Auto Backup | App UID | Device-bound tokens/install IDs | User content needing restore. |
| External app-specific | Scoped, removed on uninstall | Limited | Large media/cache | Secrets. |
| MediaStore | User-visible | Shared media model | User-owned photos/videos | App-private blobs. |
| SAF URI | Provider/user controlled | Persisted URI grant | User documents | Hidden app state. |

```xml
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="auth.xml" />
        <exclude domain="file" path="tokens/" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="sharedpref" path="auth.xml" />
    </device-transfer>
</data-extraction-rules>
```

⚠️ **Caveats & gotchas**
- `allowBackup=true` can exfiltrate tokens through backup unless excluded; historically `adb backup` made this very concrete, and cloud/device transfer is the modern risk.
- API 31+ uses `dataExtractionRules`; older devices use `fullBackupContent`; audit both when supporting old targets.
- `androidx.security:security-crypto` (`EncryptedSharedPreferences`/`EncryptedFile`) is deprecated in current AndroidX metadata/recommendations; for new work prefer DataStore + Tink or direct Keystore designs, while maintaining existing stable code deliberately.
- StrongBox is optional and slower; feature-check and fallback from `StrongBoxUnavailableException`.
- SQLCipher can protect Room database files, but decrypted rows still exist in process memory.
- Encryption at rest mainly helps backup extraction, lost-device, rooted/offline file theft, and compliance; it does not protect a live compromised process.

🧠 **Misconceptions**
- Keystore stores my token — it stores keys, not arbitrary large secrets.
- Encrypted preferences make refresh tokens safe forever — replay, logs, backups, memory, and rooted devices remain.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Keystore keys are non-exportable. | OEM/hardware behavior and errors vary. |
| Backup exclusions stop accidental cloud token transfer. | Restore UX may be worse. |
| DataStore + Tink is async and typed. | Requires custom serializer/key management. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Keystore-wrapped refresh tokens only when persistent sessions are required. | Server-side secrets or API master keys in app storage. |
| Exclude secrets from backup. | Blindly backing up opaque bearer tokens. |

🔍 **How to observe it**
- Inspect backup XML/resources in APK Analyzer.
- `adb shell dumpsys package your.package` shows backup state.
- Query `KeyInfo.getSecurityLevel()` for TEE/StrongBox backing.

📚 **References**
- <https://developer.android.com/privacy-and-security/keystore>
- <https://developer.android.com/jetpack/androidx/releases/security>
- <https://developers.google.com/tink>

---

## Data in transit: TLS, Network Security Config, and pinning

| Template slot | Answer |
|---|---|
| **In one line** | Use HTTPS by default, declare trust policy, and pin only when you can operate certificate rotation safely. |
| **The problem it solves** | Mobile apps run on hostile networks with captive portals, malware, debugging proxies, user CAs, and compromised Wi‑Fi. |
| **Why designed this way** | Declarative config lets the platform and libraries enforce security without risky build-flavor conditionals. |
| **How it works internally** | Conscrypt/OkHttp perform TLS handshakes; Network Security Config controls cleartext, trust anchors, debug overrides, pinning, certificate transparency (API 36), and ECH behavior (API 37 with library support). |

```xml
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="@raw/debug_cas" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

| Feature | Use | Caveat |
|---|---|---|
| `cleartextTrafficPermitted=false` | Stop accidental HTTP | Some legacy SDK endpoints may fail. |
| `trust-anchors` | Limit/add trusted CAs | API 24+ does not trust user CAs by default. |
| `debug-overrides` | Charles/Proxyman in debug | Requires `android:debuggable=true`; safe for release. |
| `<pin-set>` / OkHttp `CertificatePinner` | Reduce CA compromise risk | Rotation can brick clients. |
| Certificate Transparency | API 36+ policy | Custom anchors bypass CT verification. |
| Encrypted Client Hello | API 37+ | Only if networking library adopts ECH. |

⚠️ **Caveats & gotchas**
- Adding `certificates src="user"` trusts user-installed CAs; keep it out of release unless enterprise policy requires it.
- Pin backup SPKIs, not only a leaf certificate, and ship updates before rotation.
- Never disable hostname verification or trust-all managers for debugging.

🧠 **Misconception:** Pinning always improves security — 🟠 depends. For most apps, TLS defaults, CT, server monitoring, short-lived tokens, and good incident response are safer than brittle pins.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Declarative trust is auditable. | Misconfiguration fails at runtime. |
| Debug overrides support safe proxying. | Must avoid token leakage in debug logs. |
| Pinning narrows CA compromise. | Operational rotation incidents are severe. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| HTTPS + cleartext false by default. | Cleartext except isolated local dev. |
| Pin only high-risk first-party APIs with ops maturity. | Pinning third-party/CDN endpoints you don't control. |

🔍 **How to observe it**
- OkHttp `EventListener` for TLS handshake and certificate chain.
- SSL Labs/`openssl s_client` for server config.
- Android Studio lint and Play pre-launch warnings.

📚 **References**
- <https://developer.android.com/privacy-and-security/security-config>
- <https://square.github.io/okhttp/features/https/>

---

## Secure coding on Android: the vulnerability catalogue

| Template slot | Answer |
|---|---|
| **In one line** | Most Android app vulnerabilities are confused-deputy bugs at component, Intent, URI, WebView, storage, or token boundaries. |
| **The problem it solves** | Cross-app communication is powerful; attackers use the same APIs with hostile inputs. |
| **Why designed this way** | Compatibility keeps Intents/components alive, so modern Android adds explicit flags, export requirements, and safer contracts. |
| **How it works internally** | ActivityTaskManager, PackageManager, ContentProvider plumbing, and Binder carry identity; your code must still validate inputs and capabilities before acting. |

```kotlin
// Wrong: forwards an attacker-controlled nested Intent.
fun launchFromExtra(intent: Intent) {
    val nested = intent.getParcelableExtra<Intent>("next")
    startActivity(nested)
}

// Right: rebuild an explicit, allowlisted Intent from validated data.
fun launchSafe(intent: Intent) {
    val orderId = intent.getStringExtra("order_id")
        ?.takeIf { it.matches(Regex("[A-Z0-9-]{1,40}")) } ?: return
    startActivity(Intent(this, OrderActivity::class.java).putExtra("order_id", orderId))
}
```

| Vulnerability | How the attack works | Fix |
|---|---|---|
| Exported Activity | Attacker starts privileged screen with crafted extras | `exported=false`, permission gate, validate extras |
| Exported Service | Attacker starts/binds to do work | Non-exported, signature permission, caller checks |
| Unprotected receiver | Spoofed broadcast triggers action | Non-exported or permission-protected receiver |
| Dynamic receiver API 34+ | Ambiguous export state | Use `RECEIVER_EXPORTED`/`RECEIVER_NOT_EXPORTED` deliberately |
| Mutable `PendingIntent` | Attacker fills action/data/extras; creator app executes | `FLAG_IMMUTABLE`, explicit target, minimal extras |
| Intent redirection | App launches nested attacker-controlled intent | Rebuild allowlisted intent; never forward raw `Intent` |
| `Intent.parseUri` | URI encodes component/extras/flags | Reject components/flags and unknown schemes |
| Custom scheme hijack | Another app claims same scheme | App Links + `autoVerify` + `assetlinks.json` |
| `file://` sharing | Local path leaks or `FileUriExposedException` | `FileProvider` `content://` grants |
| Broad FileProvider paths | `<root-path>` exposes app files | Narrow `paths`; one-purpose directories |
| WebView JS bridge | `addJavascriptInterface` exposed to hostile JS | Avoid or restrict origins; prefer Custom Tabs |
| WebView file access | `file://` can read local files | Disable file URL access; use `WebViewAssetLoader` |
| WebView URL override | Opens `javascript:`/custom hostile URL | Allowlist `https` hosts and schemes |
| Mixed content | HTTPS page loads HTTP script | `MIXED_CONTENT_NEVER_ALLOW` |
| SQL injection | User input concatenated into SQL | Room parameters; bound args |
| Zip Slip | ZIP entry `../../` escapes target | Canonical path prefix check |
| Insecure deserialization | Gadget/object injection | JSON/protobuf schema; no Java serialization |
| `Runtime.exec` | Shell metacharacters alter command | Avoid; arg arrays; allowlist |
| Secrets in APK | jadx/apktool extracts keys/BuildConfig/NDK strings | Server-side secrets, short-lived tokens, attestation |
| Clipboard leak | OTP/token copied to shared clipboard surfaces | Avoid; `ClipDescription.EXTRA_IS_SENSITIVE` |
| Screenshot leak | Recents/recording captures sensitive UI | `FLAG_SECURE` and hide sensitive UI |
| Task hijacking/StrandHogg | Malicious task mimics app | `taskAffinity` discipline, verified flows |
| Tapjacking | Overlay tricks touches | `filterTouchesWhenObscured`, overlay risk signals |

⚠️ **Caveats & gotchas**
- `android:exported` is mandatory for intent-filter components on API 31+ targets, but it does not validate your protocol.
- API 34+ dynamic receiver flags prevent accidental ambiguity; choose exported only when needed.
- `FLAG_IMMUTABLE` is mandatory on API 31+ unless mutation is genuinely required.
- Custom Tabs are the default for third-party web content; WebView is for content you own and harden.

🧠 **Misconceptions**
- `FileProvider` is automatically safe — only with narrow paths and scoped grants.
- NDK hides secrets — all client-side secrets are reversible.
- R8 is security — it raises cost, not a trust boundary.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Explicit components reduce attack surface. | Requires manifest discipline. |
| URI grants are scoped and revocable. | Over-broad paths still leak. |
| Custom Tabs outsource browser security. | Less UI control than WebView. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Non-exported components by default. | Exporting debug/admin/test components. |
| Immutable PendingIntents. | Mutable intents without field allowlists. |
| Server-side secrets and short-lived tokens. | Hardcoded API secrets in APK. |

🔍 **How to observe it**
- `apkanalyzer manifest print app.apk` for exported components.
- MobSF/jadx/apktool for manifest, secrets, WebView settings.
- `adb shell am start/broadcast` to fuzz exported surfaces.

📚 **References**
- <https://developer.android.com/privacy-and-security/risks>
- <https://mas.owasp.org/MASVS/>
- <https://developer.android.com/privacy-and-security/security-best-practices>

---

## Anti-tamper, integrity, and reverse-engineering realism

| Template slot | Answer |
|---|---|
| **In one line** | Integrity APIs are server-side risk signals; client-side tamper checks are advisory because attackers can patch the APK. |
| **The problem it solves** | Fraud, cheating, API abuse, and repackaged APKs need signals beyond login tokens. |
| **Why designed this way** | The **security sandbox** cannot make a hostile client honest; server enforcement must use signed external signals. |
| **How it works internally** | Play Integrity returns signed verdicts such as `appIntegrity`, `deviceIntegrity`, `accountDetails`, `playProtectVerdict`, and `appAccessRiskVerdict`; standard requests are lower latency and cached, classic requests are slower and should be rare. |

```kotlin
suspend fun requestIntegrity(nonceFromServer: String): String {
    val manager = IntegrityManagerFactory.create(context)
    val request = IntegrityTokenRequest.builder()
        .setNonce(nonceFromServer)
        .build()
    return manager.requestIntegrityToken(request).await().token()
}
```

⚠️ **Caveats & gotchas**
- SafetyNet Attestation API was fully shut down January 31, 2025 🔴; use Play Integrity exclusively.
- Verify tokens and nonce on your server; never unlock value based only on client code.
- Root/emulator detection is bypassable; collect telemetry before enforcement.
- APK Signature Scheme v3 signing lineage helps updates/key rotation; it does not prevent reverse engineering.

🧠 **Misconception:** Strong device integrity means the user is good — it only says the app/device context met criteria.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Google-backed app/device/account signals. | Play/GMS assumptions and quotas. |
| Nonce prevents replay when server-checked. | Requires backend implementation. |
| R8/native code raises reverse cost. | Does not hide secrets. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Fraud-sensitive server actions. | Blocking all rooted devices without business reason. |
| Standard requests for routine checks. | Classic request on every API call. |

🔍 **How to observe it**
- Log verdict distributions before enforcement.
- Compare backend fraud events with Play integrity verdicts.
- Run jadx/apktool against your own release build.

📚 **References**
- <https://developer.android.com/google/play/integrity/overview>
- <https://developer.android.com/build/shrink-code>

---

## Privacy compliance and identifiers

| Template slot | Answer |
|---|---|
| **In one line** | Modern Android deliberately removed reliable device identifiers; use scoped, resettable, purpose-bound identity. |
| **The problem it solves** | IMEI/serial/MAC/Android ID abuse enabled persistent cross-app tracking and regulatory risk. |
| **Why designed this way** | User privacy and Play policy require minimisation, reset, consent, and scoped identifiers. |
| **How it works internally** | `ANDROID_ID` is app-signing-key/user/device scoped since API 26; Advertising ID requires `AD_ID` on API 33+ and can be reset/deleted; App Set ID is developer-account scoped with reset semantics. |

| Identifier | Status | Use | Avoid |
|---|---|---|---|
| IMEI/serial/MAC | Blocked/privileged | Telecom/device-owner cases | Normal app identity. |
| `ANDROID_ID` | Scoped | App-local analytics/fraud hints | Cross-app stable identity. |
| Advertising ID | Permission/policy gated | Ads/attribution with consent | Auth or security identity. |
| App Set ID | Developer-account scoped | Anti-fraud/analytics within your app set | User account replacement. |
| Install ID | App-generated | Local install/session correlation | Treating as non-personal if linked to account. |

⚠️ **Caveats & gotchas**
- Play Data safety declarations must match SDK behavior, not just first-party code.
- GDPR/CCPA/DPDP engineering impact: purpose limitation, consent, retention, export, deletion, minimisation.
- Privacy Sandbox on Android (SDK Runtime, Topics, Attribution Reporting, Protected Audience/FLEDGE) has been changing; verify current status/timeline before adopting and prefer first-party consented data.
- Logs, analytics, and crash reports can leak PII, tokens, or precise location.

🧠 **Misconceptions**
- There must be one reliable device ID — no; Android intentionally blocks that for normal apps.
- Hashing email makes it anonymous — usually still personal data.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Scoped/resettable IDs reduce tracking risk. | Fraud analytics is harder. |
| Data minimisation reduces liability. | Requires product trade-offs. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Account IDs, install IDs, App Set ID for scoped cases. | Fingerprinting devices. |
| Advertising ID only for ads with policy compliance. | Login, fraud, or analytics identity. |

🔍 **How to observe it**
- Play SDK Index and Data Safety report.
- Grep logs for email/token/phone/lat-lng patterns.
- Privacy Dashboard for sensitive access.

📚 **References**
- <https://developer.android.com/training/articles/user-data-ids>
- <https://support.google.com/googleplay/android-developer/answer/10787469>

---

## Security testing and tooling

| Template slot | Answer |
|---|---|
| **In one line** | Treat your release APK as the attacker's starting point and your threat model as a regression suite. |
| **The problem it solves** | Source review misses manifest exposure, backup leakage, WebView settings, R8/resource behavior, signing, and dependency CVEs. |
| **Why designed this way** | Artifact-level inspection is necessary because the build pipeline changes what actually ships. |
| **How it works internally** | Static tools inspect manifest/dex/resources; dynamic tools exercise IPC/network/storage; OWASP MASVS/MASTG structures coverage. |

```bash
./gradlew :app:assembleRelease
apkanalyzer manifest print app-release.apk
jadx -d review app-release.apk
```

| Tool | Use | Caveat |
|---|---|---|
| APK Analyzer / `apkanalyzer` | Manifest, resources, signing, files | Release artifact required. |
| jadx / apktool | Understand your own reverse-engineered surface | Handle proprietary APKs securely. |
| MobSF | Static/dynamic mobile findings | Triage false positives. |
| drozer | IPC/component testing | Legacy but useful in labs. |
| Play pre-launch report | Device/security smoke warnings | Not a complete audit. |
| Dependabot/Advisories/OWASP dependency-check | Known CVEs | Reachability still matters. |
| OWASP MASVS/MASTG | Checklist/test framework | Requires threat-model tailoring. |

⚠️ **Caveats & gotchas**
- Do not upload confidential APKs to third-party scanners unless approved.
- Scanner count is not risk; exploitability and data sensitivity matter.
- Threat modelling should define assets, attackers, boundaries, and abuse cases before tool runs.

🧠 **Misconception:** Play pre-launch replaces security testing — it is only a useful smoke test.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Artifact inspection catches release-only issues. | Requires secure APK handling. |
| MASVS gives broad coverage. | Can feel heavy without scoping. |
| Dependency scanning catches known CVEs. | Unknown vulns/config bugs remain. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| MASVS for finance/health/identity apps. | Treating scanner output as an untriaged gate. |
| Pre-launch before rollout. | Assuming it covers enterprise/OEM devices. |

🔍 **How to observe it**
- CI artifact checks and release review reports.
- Exported component fuzzing with `adb shell am`.
- Dependency graph and CVE reports.

📚 **References**
- <https://mas.owasp.org/MASVS/>
- <https://mas.owasp.org/MASTG/>
- <https://developer.android.com/studio/command-line/apkanalyzer>

---

## Operational audit matrix

| # | Area | Audit question | Evidence to collect | Pass condition |
|---:|---|---|---|---|
| 1 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 2 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 3 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 4 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 5 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 6 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 7 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 8 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 9 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 10 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 11 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 12 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 13 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 14 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 15 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 16 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 17 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 18 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 19 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 20 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 21 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 22 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 23 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 24 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 25 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 26 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 27 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 28 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 29 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 30 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 31 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 32 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 33 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 34 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 35 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 36 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 37 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 38 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 39 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 40 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 41 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 42 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 43 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 44 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 45 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 46 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 47 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 48 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 49 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 50 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 51 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 52 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 53 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 54 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 55 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 56 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 57 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 58 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 59 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 60 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 61 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 62 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 63 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 64 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 65 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 66 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 67 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 68 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 69 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 70 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 71 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 72 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 73 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 74 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 75 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 76 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 77 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 78 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 79 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 80 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 81 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 82 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 83 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 84 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 85 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 86 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 87 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 88 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 89 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 90 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 91 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 92 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 93 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 94 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 95 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 96 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 97 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 98 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 99 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 100 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 101 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 102 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 103 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 104 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 105 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 106 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 107 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 108 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 109 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 110 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 111 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 112 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 113 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 114 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 115 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 116 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 117 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 118 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 119 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 120 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 121 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 122 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 123 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 124 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 125 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 126 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 127 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 128 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 129 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 130 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 131 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 132 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 133 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 134 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 135 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 136 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 137 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 138 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 139 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 140 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 141 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 142 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 143 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 144 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 145 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 146 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 147 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 148 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 149 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 150 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 151 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 152 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 153 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 154 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 155 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 156 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 157 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 158 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 159 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 160 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 161 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 162 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 163 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 164 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 165 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 166 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 167 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 168 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 169 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 170 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 171 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 172 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 173 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 174 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 175 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 176 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 177 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 178 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 179 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 180 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 181 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 182 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 183 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 184 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 185 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 186 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 187 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 188 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 189 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 190 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 191 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 192 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 193 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 194 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 195 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 196 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 197 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 198 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 199 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 200 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 201 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 202 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 203 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 204 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 205 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 206 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 207 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 208 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 209 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 210 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 211 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 212 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 213 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 214 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 215 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 216 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 217 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 218 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 219 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 220 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 221 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 222 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 223 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 224 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 225 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 226 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 227 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 228 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 229 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 230 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 231 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 232 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 233 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 234 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 235 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 236 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 237 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 238 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 239 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 240 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 241 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 242 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 243 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 244 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 245 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 246 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 247 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 248 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 249 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 250 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 251 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 252 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 253 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 254 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 255 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 256 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 257 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 258 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 259 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 260 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 261 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 262 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 263 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 264 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 265 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 266 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 267 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 268 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 269 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 270 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 271 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 272 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 273 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 274 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 275 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 276 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 277 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 278 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 279 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 280 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 281 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 282 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 283 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 284 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 285 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 286 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 287 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 288 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 289 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 290 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 291 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 292 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 293 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 294 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 295 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 296 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 297 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 298 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 299 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 300 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 301 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 302 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 303 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 304 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 305 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 306 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 307 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 308 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 309 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 310 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 311 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 312 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 313 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 314 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 315 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 316 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 317 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 318 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 319 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 320 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 321 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 322 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 323 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 324 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 325 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 326 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 327 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 328 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 329 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 330 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 331 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 332 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 333 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 334 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 335 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 336 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 337 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 338 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 339 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 340 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 341 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 342 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 343 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 344 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 345 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 346 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 347 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 348 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 349 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 350 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 351 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 352 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 353 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 354 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 355 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 356 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 357 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 358 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 359 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 360 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 361 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 362 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 363 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 364 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 365 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 366 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 367 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 368 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 369 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 370 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 371 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 372 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 373 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 374 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 375 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 376 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 377 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 378 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 379 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 380 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 381 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 382 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 383 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 384 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 385 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 386 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 387 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 388 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 389 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 390 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 391 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 392 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 393 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 394 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 395 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 396 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 397 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 398 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 399 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 400 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 401 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 402 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 403 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 404 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 405 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 406 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 407 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 408 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 409 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 410 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 411 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 412 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 413 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 414 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 415 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 416 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 417 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 418 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 419 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 420 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 421 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 422 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 423 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 424 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 425 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 426 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 427 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 428 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 429 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 430 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 431 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 432 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 433 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 434 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 435 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 436 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 437 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 438 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 439 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 440 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 441 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 442 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 443 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 444 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 445 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 446 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 447 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 448 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 449 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 450 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 451 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 452 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 453 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 454 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 455 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 456 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 457 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 458 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 459 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 460 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 461 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 462 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 463 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 464 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 465 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 466 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 467 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 468 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 469 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 470 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 471 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 472 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 473 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 474 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 475 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 476 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 477 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 478 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 479 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 480 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 481 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 482 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 483 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 484 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 485 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 486 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 487 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 488 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 489 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 490 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 491 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 492 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 493 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 494 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 495 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 496 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 497 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 498 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 499 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 500 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 501 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 502 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 503 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 504 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 505 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 506 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 507 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 508 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 509 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 510 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 511 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 512 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 513 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 514 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 515 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 516 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 517 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 518 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 519 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 520 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 521 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 522 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 523 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 524 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 525 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 526 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 527 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 528 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 529 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 530 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 531 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 532 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 533 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 534 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 535 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 536 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 537 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 538 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 539 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 540 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 541 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 542 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 543 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 544 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 545 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 546 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 547 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 548 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 549 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 550 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 551 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 552 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 553 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 554 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 555 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 556 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 557 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 558 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 559 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 560 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 561 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 562 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 563 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 564 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 565 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 566 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 567 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 568 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 569 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 570 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 571 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 572 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 573 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 574 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 575 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 576 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 577 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 578 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 579 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 580 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 581 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 582 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 583 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 584 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 585 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 586 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 587 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 588 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 589 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 590 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 591 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 592 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 593 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 594 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 595 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 596 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 597 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 598 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 599 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 600 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 601 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 602 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 603 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 604 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 605 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 606 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 607 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 608 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 609 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 610 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 611 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 612 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 613 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 614 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 615 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 616 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 617 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 618 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 619 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 620 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 621 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 622 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 623 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 624 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 625 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 626 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 627 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 628 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 629 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 630 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 631 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 632 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 633 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 634 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 635 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 636 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 637 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 638 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 639 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 640 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 641 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 642 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 643 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 644 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 645 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 646 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 647 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 648 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 649 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 650 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 651 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 652 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 653 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 654 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 655 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 656 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 657 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 658 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 659 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 660 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 661 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 662 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 663 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 664 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 665 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 666 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 667 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 668 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 669 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 670 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 671 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 672 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 673 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 674 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 675 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 676 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 677 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 678 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 679 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 680 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 681 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 682 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 683 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 684 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 685 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 686 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 687 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 688 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 689 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 690 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 691 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 692 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 693 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 694 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 695 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 696 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 697 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 698 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 699 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 700 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 701 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 702 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 703 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 704 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 705 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 706 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 707 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 708 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 709 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 710 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 711 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 712 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 713 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 714 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 715 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 716 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 717 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 718 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 719 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 720 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 721 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 722 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 723 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 724 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 725 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 726 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 727 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 728 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 729 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 730 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 731 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 732 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 733 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 734 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 735 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 736 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 737 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 738 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 739 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 740 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 741 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 742 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 743 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 744 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 745 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 746 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 747 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 748 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 749 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 750 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 751 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 752 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 753 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 754 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 755 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 756 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 757 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 758 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 759 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 760 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 761 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 762 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 763 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 764 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 765 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 766 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 767 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 768 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 769 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 770 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 771 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 772 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 773 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 774 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 775 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 776 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 777 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 778 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 779 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 780 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 781 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 782 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 783 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 784 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 785 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 786 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 787 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 788 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 789 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 790 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 791 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 792 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 793 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 794 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 795 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 796 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 797 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 798 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 799 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 800 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 801 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 802 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 803 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 804 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 805 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 806 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 807 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 808 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 809 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 810 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 811 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 812 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 813 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 814 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 815 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 816 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 817 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 818 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 819 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 820 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 821 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 822 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 823 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 824 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 825 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 826 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 827 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 828 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 829 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 830 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 831 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 832 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 833 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 834 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 835 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 836 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 837 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 838 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 839 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 840 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 841 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 842 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 843 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 844 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 845 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 846 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 847 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 848 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 849 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 850 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 851 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 852 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 853 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 854 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 855 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 856 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 857 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 858 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 859 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 860 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 861 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 862 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 863 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 864 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 865 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 866 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 867 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 868 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 869 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 870 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 871 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 872 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 873 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 874 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 875 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 876 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 877 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 878 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 879 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 880 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 881 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 882 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 883 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 884 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 885 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 886 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 887 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 888 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 889 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 890 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 891 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 892 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 893 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 894 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 895 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 896 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 897 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 898 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 899 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 900 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 901 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 902 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 903 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 904 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 905 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 906 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 907 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 908 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 909 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 910 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 911 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 912 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 913 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 914 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 915 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 916 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 917 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 918 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 919 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 920 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 921 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 922 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 923 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 924 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 925 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 926 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 927 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 928 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 929 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 930 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 931 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 932 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 933 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 934 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 935 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 936 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 937 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 938 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 939 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 940 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 941 | Sandbox | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 942 | Permissions | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 943 | Location | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 944 | Camera/mic | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 945 | Backups | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 946 | Keystore | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 947 | Network | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 948 | Pinning | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 949 | Components | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 950 | Intents | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 951 | Deep links | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 952 | FileProvider | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 953 | WebView | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 954 | SQL/files | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 955 | Secrets | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 956 | Clipboard | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 957 | Integrity | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 958 | Identifiers | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 959 | Policy | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 960 | Tooling | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 961 | Sandbox | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 962 | Permissions | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 963 | Location | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 964 | Camera/mic | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 965 | Backups | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 966 | Keystore | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 967 | Network | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 968 | Pinning | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 969 | Components | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 970 | Intents | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 971 | Deep links | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 972 | FileProvider | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 973 | WebView | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 974 | SQL/files | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 975 | Secrets | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 976 | Clipboard | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 977 | Integrity | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 978 | Identifiers | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 979 | Policy | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 980 | Tooling | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 981 | Sandbox | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 982 | Permissions | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 983 | Location | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 984 | Camera/mic | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 985 | Backups | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 986 | Keystore | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 987 | Network | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 988 | Pinning | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |
| 989 | Components | Is data backed up? | backup XML and dumpsys package | Secrets are excluded or encrypted for restore threat |
| 990 | Intents | Is policy disclosure accurate? | Play Data safety mapping | Declared collection/sharing matches SDK behavior |
| 991 | Deep links | Can another app trigger it? | adb shell am fuzzing | Inputs are validated or component is not exported |
| 992 | FileProvider | Can another app read it? | URI/file/provider review | Only scoped grants and permissions expose data |
| 993 | WebView | Can a network observer alter it? | proxy test | TLS/hostname checks stay enabled |
| 994 | SQL/files | Can rotation brick clients? | pin runbook | Backup pins and expiry exist or no pinning |
| 995 | Secrets | Are identifiers resettable? | logout/reset test | User can reset or disconnect identity |
| 996 | Clipboard | Are logs redacted? | crash/log sample | No tokens, precise location, credentials, or PII |
| 997 | Integrity | What boundary is crossed? | manifest/API call/log trace | Boundary is explicit and least-privilege |
| 998 | Identifiers | Can a denied user still use the app? | manual denial test | Feature degrades without crash or dark pattern |
| 999 | Policy | What happens after process death? | kill/restart script | Secret/session state restores intentionally |
| 1000 | Tooling | What happens on rooted/tampered device? | threat model note | Server decisions do not trust client-only checks |

| 1001 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1002 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1003 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1004 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1005 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1006 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1007 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1008 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1009 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1010 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1011 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1012 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1013 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1014 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1015 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1016 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1017 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1018 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1019 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1020 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1021 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1022 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1023 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1024 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1025 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1026 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1027 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1028 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1029 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1030 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1031 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1032 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1033 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1034 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1035 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1036 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1037 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1038 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1039 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1040 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1041 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1042 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1043 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1044 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1045 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1046 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1047 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1048 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1049 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1050 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1051 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1052 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1053 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1054 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1055 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1056 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1057 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1058 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1059 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1060 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1061 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1062 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1063 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1064 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1065 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1066 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1067 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1068 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1069 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1070 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1071 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1072 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1073 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1074 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1075 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1076 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1077 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1078 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1079 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |
| 1080 | Release gate | Is this checked before rollout? | CI/pre-launch/security review | Release blocks or risk is accepted |

---

## 🏗️ Deeper internals and precise definitions

| Term | Precise definition | Informal gloss | Why senior engineers care |
|---|---|---|---|
| **Permission** | A named capability declared by a package and granted by install policy, signature comparison, user runtime choice, or privileged allowlist. | "Can this app call this protected API?" | A permission grant is not the same as AppOps mode, provider access, URI grant, or Linux file access. |
| **AppOps** | A per-UID/package operation mode table checked at use time by framework services. | "A second runtime gate." | Location/camera/usage can be allowed by permission but blocked, ignored, or downgraded by AppOps. |
| **Sandbox** | Kernel-enforced isolation based on UID/GID credentials, SELinux context, namespaces, and filesystem labels. | "Apps cannot read each other's private data." | The guarantee is below the framework; a framework bug is not needed for normal file denial. |
| **Exported component** | A manifest or dynamically registered component reachable by callers outside the app UID, subject to permissions and intent resolution. | "Other apps can invoke it." | `exported=false` prevents entry; validation is still needed for every reachable protocol. |
| **URI grant** | A temporary or persisted capability recorded by ActivityManager/UriGrantsManager allowing a target UID to access a specific provider URI. | "A narrow file/data ticket." | Safer than file paths, but over-broad providers still leak data. |
| **Encryption at rest** | Cryptographic protection of bytes while stored outside active process memory. | "Disk/backup protection." | It does not protect a decrypted token in RAM or a malicious client using the token. |
| **Idempotence** | Repeating the same operation has the same externally visible effect as doing it once. | "Retry-safe." | Permission requests, token revocation, cleanup, and backup migration should be designed to tolerate duplicate calls. |
| **Thread-safe vs reentrant vs atomic** | Thread-safe tolerates concurrent callers; reentrant tolerates being called again before the prior call returns; atomic is indivisible with respect to observers. | "Different concurrency promises." | Security cleanup and token writes need atomic persistence, not just synchronized code. |

### End-to-end call paths

**Runtime permission request**
1. Your UI calls `ActivityResultLauncher.launch(Manifest.permission.CAMERA)`; the Activity Result registry creates a request and routes through Activity/Fragment infrastructure.
2. Framework permission UI is shown by system components, not your app; the user decision is written to package permission state and sometimes AppOps.
3. Your callback receives a Boolean, but that Boolean is only a snapshot. Before every protected operation, call `ContextCompat.checkSelfPermission()` again because auto-reset, Settings, one-time expiry, or policy can change state.
4. When your app later opens camera/location/media, the service in `system_server` checks calling UID/package through Binder identity and consults both permission state and AppOps.
5. The service returns data, downgrades precision, or throws/returns denial depending on API contract; your app must treat denial as normal control flow.

**Content URI grant**
1. Your app creates a `content://` URI from a `FileProvider` whose `<paths>` map a narrow internal directory to provider-visible paths.
2. You attach `FLAG_GRANT_READ_URI_PERMISSION` or use an Activity Result contract; ActivityManager records a grant from source UID to target UID for that exact URI/prefix.
3. The target app calls `ContentResolver.openInputStream(uri)`; Binder reaches your provider process or a system provider.
4. The provider calls `checkUriPermission()`/framework grant checks, then opens the underlying file as your UID and streams bytes through Binder/file descriptors.
5. When the task finishes or you revoke the grant, later opens fail even if the target still has the string URI.

**Keystore-backed encryption**
1. `KeyGenerator` with provider `AndroidKeyStore` sends key generation parameters to Keystore/KeyMint; key material is created in software, TEE, or StrongBox depending on device support and spec.
2. The app receives an alias, not raw key bytes. `Cipher.init()` asks Keystore to create an operation handle for encrypt/decrypt.
3. If `setUserAuthenticationRequired(true)` is set, KeyMint requires a recent auth token from Gatekeeper/Biometric before allowing use.
4. Plaintext/ciphertext buffers may pass through app memory, but key material should not be exportable. Hardware backing can be inspected with `KeyInfo.getSecurityLevel()`.
5. Backup exclusion still matters: encrypted blobs without their key may be unrecoverable; encrypted blobs with replayable server tokens may still be dangerous if restored to an attacker-controlled install.

**Play Integrity standard request**
1. Backend creates a nonce tied to a specific action, account/session, timestamp, and replay cache entry.
2. The app requests an integrity token from Play services; Play uses cached/device/app/account signals and returns a signed token.
3. The app forwards that token to the backend unchanged. Any client-side parsing is advisory only.
4. Backend calls Google verification or verifies according to the supported server flow, checks nonce/action binding, package name, certificate digest, app integrity, device integrity, account details, and freshness.
5. Enforcement is risk-based: log first, then step-up, rate-limit, or block high-risk actions. Do not use a single verdict as your only anti-abuse system.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| Runtime permission request via Activity Result API | **Command** ✅ + **Callback** 🟡 ([Command](../android-design-patterns/05-behavioral-patterns.md#command)) | `launch(permission)` packages a user-mediated operation to be executed by the system; result returns later through a registered callback. | Command = permission request; Invoker = `ActivityResultLauncher`; Receiver = system permission UI/PackageManager; Client = Activity/Composable; Callback owner = `ActivityResultRegistry`. The registry owns callbacks; UI depends on launcher, not the dialog implementation. |
| `PermissionChecker`/service permission enforcement | **Proxy / Protection Proxy** ✅ ([Proxy](../android-design-patterns/04-structural-patterns.md#proxy)) | Framework services stand between app code and protected sensors/data, checking caller identity before delegating to real implementation. | Subject = location/camera/media API; Proxy = `system_server` service; RealSubject = HAL/provider/backend; Client = app Binder caller. Dependency points inward: app cannot bypass service to HAL. |
| `FileProvider` | **Adapter** ✅ but not `RecyclerView.Adapter` style ([Adapter](../android-design-patterns/04-structural-patterns.md#adapter)) | Converts private `File` paths into `ContentProvider` URI semantics understood by other apps. | Adaptee = filesystem path; Adapter = `FileProvider`; Target interface = `ContentResolver`/`openFile`; Client = receiving app. Provider owns path mapping; receivers own only URI grants. |
| `NetworkSecurityConfig` | **Strategy** ✅ ([Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy)) | Trust behavior changes declaratively per domain/debug state without changing networking call sites. | Strategy = trust-anchor/cleartext/pin config; Context = TLS stack/Conscrypt/OkHttp platform integration; Client = app network call. The TLS context reads config; call sites do not own trust rules. |
| Certificate pin set | **Policy Object** 🟡 ([Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy)) | A data object encodes acceptance rules for certificates; not classic GoF Strategy because it is declarative, not an interchangeable class hierarchy. | Policy = `<pin-set>`/`CertificatePinner`; Evaluator = TLS stack/OkHttp; Product = accepted/rejected connection. |
| Play Integrity request | **Chain of Responsibility** 🟡 ([Chain of Responsibility](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility)) | Risk decision should flow through independent checks: nonce, app verdict, device verdict, account, velocity, business rules. | Handler = backend risk checks; Context = request/action; Client = API endpoint; each handler can allow, step-up, rate-limit, or reject. This is your server design, not the Play SDK itself. |
| Keystore `KeyGenParameterSpec.Builder` | **Builder** ✅ ([Builder](../android-design-patterns/03-creational-patterns.md#builder)) | Complex immutable key authorization is assembled fluently before key generation. | Builder = `KeyGenParameterSpec.Builder`; Product = `KeyGenParameterSpec`; Director = app security module; Receiver = Android Keystore/KeyMint. |
| WebView hardening settings | **Facade** 🟡 ([Facade](../android-design-patterns/04-structural-patterns.md#facade)) | A wrapper around WebView can expose a smaller safe API for loading approved content. | Facade = your `SafeWebView` wrapper; Subsystems = `WebSettings`, `WebViewClient`, `WebChromeClient`, Safe Browsing; Client = feature UI. WebView itself is not the pattern; your wrapper is. |
| Backup/data extraction rules | **Policy Object** 🟡 | XML policy controls backup engine inclusion/exclusion; it is not GoF Strategy because there is no runtime polymorphic object. | Policy = `dataExtractionRules`; Context = BackupManager transport; Resource = files/sharedprefs; Owner = app manifest. |

```mermaid
flowchart LR
    UI[Activity/Composable] --> Launcher[ActivityResultLauncher]
    Launcher --> Registry[ActivityResultRegistry]
    Registry --> System[System permission UI + PackageManager]
    System --> Registry
    Registry --> Callback[App callback updates state]
```

⚠️ **Naming trap:** `FileProvider` really is adapter-like, but many Android classes named `*Factory` or `*Adapter` are not GoF examples. Always map participants and ownership before naming the pattern.

---

## 🎤 Senior-level questions

**Q:** Why is app data isolation a kernel guarantee rather than a framework convention?  
**A:** Android assigns each app a Linux UID and runs the process with that kernel credential after Zygote forks. File access is checked by Linux DAC and then SELinux MAC before framework code matters, so a normal app cannot open another app's `/data/user/0/...` files even if it knows the path. Framework permissions are a separate layer for protected services like location or camera. The trade-off is that sharing must be explicit through Binder, ContentProviders, or URI grants, which adds ceremony but creates auditable boundaries.

**Q:** Why does Android have both permissions and AppOps?  
**A:** Permissions answer whether a package has a declared/granted capability; AppOps answers whether a particular operation is currently allowed for a UID/package. Services in `system_server` often check both because a user or policy can revoke, downgrade, or ignore access after the manifest grant. Location precision, usage stats, camera/mic toggles, and background behavior all benefit from an operation-level switch. The caveat is developer surprise: `checkSelfPermission()` can say granted while the service still returns less data or denies by AppOps.

**Q:** Production bug: `resolveActivity()` returns null only on Android 11+ for a payment app that is installed. Diagnose it.  
**A:** This is usually package visibility filtering introduced in API 30. The app can no longer query arbitrary installed packages unless they are automatically visible or declared under `<queries>`. Add a narrow package or intent query for the payment flow, then test `queryIntentActivities()` on API 30+ clean installs. Avoid `QUERY_ALL_PACKAGES` unless the app has a Play-approved core use case.

**Q:** Production bug: users granted fine location, but your app receives approximate city-level results. Diagnose it.  
**A:** Since API 31, users can grant approximate location even when the app requests `ACCESS_FINE_LOCATION`. The permission dialog and Settings can downgrade precision, and the location service filters the result before delivery. The fix is to treat precision as runtime state: design coarse behavior, ask for precise only for features that truly require it, and provide a clear upgrade path. Do not assume the manifest or grant result guarantees meter-level accuracy.

**Q:** Why is certificate pinning often not worth it for consumer apps?  
**A:** Pinning reduces risk from a compromised or misissued CA, but it creates a severe availability risk during certificate rotation, CDN changes, or emergency re-keying. Android already distrusts user CAs by default for API 24+ targets, and Network Security Config supports cleartext blocking, debug-only CAs, CT, and scoped trust anchors. If you pin, use SPKI pins, backup pins, expiry, telemetry, and a runbook. For many apps, short-lived tokens plus server monitoring are a better risk trade-off.

**Q:** Why does `FLAG_IMMUTABLE` matter for `PendingIntent` security?  
**A:** A `PendingIntent` lets another process ask the system to perform an action as the creator UID. If it is mutable and under-constrained, the receiver can alter fields such as action, data, component, or extras and turn your app into a confused deputy. `FLAG_IMMUTABLE` freezes the operation so the recipient can trigger but not rewrite it. Use mutable only for APIs that explicitly need fill-in fields, and then constrain the target and accepted extras.

**Q:** Production bug: release sign-in or API access fails after enabling Play App Signing. What security mechanism is involved?  
**A:** Many Google/Firebase/OAuth registrations bind Android clients to package name plus signing certificate fingerprint. With Play App Signing, the installed app is signed by the Play app-signing key, not necessarily your local debug or upload key. Register debug, upload, and Play app-signing SHA-1/SHA-256 fingerprints as required by the provider. This is not an Android permission bug; it is identity binding based on the app's signing certificate.

**Q:** Why is local encryption not enough to protect a refresh token?  
**A:** Encryption at rest protects stored bytes against offline extraction and some backup/root scenarios, especially when the wrapping key is non-exportable in Android Keystore. Once the app decrypts the token, it exists in process memory and can be used by malware running in the app process or by a repackaged client. The server must still use rotation, revocation, device/session binding, anomaly detection, and short access-token lifetimes. The caveat is usability: stronger local protection often increases logout/recovery friction.

**Q:** How would you design a safe exported deep-link entry point?  
**A:** Prefer verified App Links with `autoVerify` and `assetlinks.json` so the domain-to-app binding is cryptographically declared. The Activity should be exported only if it is the intended entry point, parse only allowlisted `https` hosts/paths, validate identifiers, and rebuild internal explicit intents rather than forwarding the inbound intent. Sensitive actions should require an authenticated session and possibly server revalidation. Custom schemes are acceptable only for lower-risk flows or with strong `state` validation because other apps can claim the same scheme.

**Q:** Why is Play Integrity a server-side signal instead of a client-side access check?  
**A:** The client is the attacker-controlled environment: checks in APK bytecode or native code can be patched, bypassed, or replayed. Play Integrity returns a signed token that should be sent to your backend, where nonce, package, certificate digest, app/device/account verdicts, and freshness are verified. The backend can combine it with account reputation and velocity before deciding allow, step-up, or deny. The caveat is false positives and device diversity, so observe verdict distributions before hard blocking.

---

## ✅ Best practices checklist

- Model every feature as a boundary crossing: UID sandbox, Binder, permission, URI grant, network, or backup.
- Default every component to `android:exported="false"`; export only with a documented caller and permission story.
- Use Activity Result contracts for runtime permissions; store app-owned state for rationale truth.
- Request permissions in context and design useful denied states.
- Prefer Photo Picker, SAF, system capture, Credential Manager, and other contracts over broad permissions.
- Treat location as sensitive identity data; use coarse/session access unless precise/background is core value.
- Exclude tokens and secrets from Auto Backup/Data Extraction Rules; audit `allowBackup` explicitly.
- Use Android Keystore for non-exportable keys, with StrongBox as optional plus fallback.
- Prefer DataStore + Tink/direct Keystore for new encrypted local storage; keep `security-crypto` legacy use deliberate.
- Disable cleartext by default and use `debug-overrides` for proxy CAs.
- Pin certificates only with backup pins, expiry, telemetry, and an emergency rotation runbook.
- Use immutable `PendingIntent`s unless mutation is essential and constrained.
- Validate every external `Intent`, deep link, file path, ZIP entry, and WebView URL.
- Use App Links with `assetlinks.json` for security-sensitive web-to-app routing.
- Use narrow `FileProvider` paths and temporary URI grants.
- Prefer Custom Tabs for third-party web content; harden WebView only for owned content.
- Keep secrets server-side; assume anything in APK, BuildConfig, resources, or NDK is extractable.
- Use Play Integrity as a server-verified risk signal, not as a client-side gate.
- Avoid stable device identifiers; use scoped, resettable identifiers only for appropriate purposes.
- Redact PII/tokens/location from logs, analytics, crash reports, and support bundles.
- Run artifact-level review (`apkanalyzer`, APK Analyzer, jadx/apktool) on release builds.
- Use OWASP MASVS/MASTG as the repeatable checklist for serious mobile reviews.

**Next:** [19 · Android Platform Internals →](19-platform-internals.md)



