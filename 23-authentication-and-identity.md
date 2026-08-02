# 23 · Authentication & Identity

> Authentication on mobile is a negotiation between user patience, server trust, hostile clients, expiring tokens, process death, and identity-provider rules. The secure answer is usually less trust in the app and more verification on the server.

**In this chapter:**
[Problem frame](#the-mobile-auth-problem) · [Concepts](#auth-concepts-for-android-engineers) · [Credential Manager](#credential-manager-the-modern-entry-point) · [Passkeys](#passkeys-webauthn-and-fido2) · [Sign in with Google](#sign-in-with-google) · [Custom OAuth/OIDC](#custom-oauth-and-oidc-providers) · [Biometrics](#biometric-authentication) · [Tokens](#token-storage-and-session-management) · [Other mechanisms](#other-identity-mechanisms) · [Enterprise](#enterprise-and-advanced-auth) · [Testing](#testing-auth) · [Failure modes](#auth-failure-mode-catalogue) · [Checklist](#-best-practices-checklist)

---

## The mobile auth problem

| Constraint | What it means in production |
|---|---|
| No perfectly secure client storage | Rooted/compromised devices can inspect memory and decrypted files. |
| Process death is normal | Sessions must restore after LMKD kills the process; cross-link [07 · Lifecycle](07-lifecycle-viewmodel-navigation.md). |
| Tokens expire mid-request | Networking must coordinate refresh, retry, and logout without races. |
| Users hate typing | Passkeys, Credential Manager, Autofill, magic links, and federated sign-in reduce friction. |
| Identity providers are strict | Redirect URIs, SHA fingerprints, asset links, nonce, and audience must match exactly. |
| Privacy law and Play policy apply | Consent, minimisation, retention, deletion, and analytics separation are engineering requirements. |

```mermaid
flowchart LR
    user[User wants in] --> app[Android app]
    app --> cm[Credential Manager / browser / biometric]
    cm --> idp[Identity provider]
    idp --> server[Your backend verifies]
    server --> tokens[Access + refresh tokens]
    tokens --> app
    app --> api[API calls]
    api --> server
    server --> risk[Integrity, device, account, fraud signals]
```

🧠 **Core rule:** the app can improve UX and prove possession; the server decides account identity and authorization.

---

## Auth concepts for Android engineers

| Template slot | Answer |
|---|---|
| **In one line** | Use OAuth 2.0 Authorization Code with PKCE plus OIDC when you need identity; never put a client secret in the app. |
| **The problem it solves** | Mobile apps are public clients: they can be reverse engineered, cannot keep secrets, and need browser SSO. |
| **Why designed this way** | The **security sandbox** does not make a hostile client honest; PKCE binds an authorization code to one app instance without a client secret. |
| **How it works internally** | The app creates a `code_verifier`, sends a derived `code_challenge`, receives an authorization code through a redirect, and the token endpoint accepts the code only with the original verifier. |

```mermaid
sequenceDiagram
    participant App
    participant Browser as Custom Tab / Browser
    participant IdP
    participant Backend
    App->>App: Generate state + code_verifier
    App->>Browser: /authorize with code_challenge
    Browser->>IdP: User authenticates + consents
    IdP-->>Browser: Redirect with code + state
    Browser-->>App: App Link/custom scheme callback
    App->>Backend: Send code/verifier/redirect metadata
    Backend->>IdP: Token request with code_verifier
    IdP-->>Backend: id_token/access_token/refresh_token
    Backend->>Backend: Verify issuer/audience/nonce/signature
    Backend-->>App: App session tokens or session cookie
```

```kotlin
// Shape only: use AppAuth rather than hand-rolling URL parsing/token exchange.
val serviceConfig = AuthorizationServiceConfiguration(
    Uri.parse("https://idp.example.com/oauth2/authorize"),
    Uri.parse("https://idp.example.com/oauth2/token")
)
val request = AuthorizationRequest.Builder(
    serviceConfig,
    "android-client-id",
    ResponseTypeValues.CODE,
    Uri.parse("com.example.app:/oauth2redirect")
)
    .setScope("openid profile email offline_access")
    .build()
```

| Token | Audience | Lifetime | Store on Android? | Common bug |
|---|---|---:|---|---|
| Authorization code | Token endpoint | Seconds/minutes | No | Reusing after process recreation. |
| ID token | Client/backend | Minutes | Usually verify then discard/cache claims | Trusting decoded JWT in app. |
| Access token | Resource API | Minutes | Memory; persist only if unavoidable | Long-lived bearer token in prefs. |
| Refresh token | Token endpoint | Days/months/rotating | Keystore-wrapped persistent storage | Concurrent refresh stampede. |

⚠️ **Caveats & gotchas**
- Implicit and Resource Owner Password grants are 🔴 dead for mobile.
- JWTs are base64url-encoded, not encrypted; verify signature, issuer, audience, expiry, nonce, and key rotation server-side.
- Scopes are authorization, not authentication.

🧠 **Misconception:** A JWT that decodes correctly is valid — no; decoding is not verification.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| PKCE protects public clients. | Redirect correctness matters. |
| OIDC standardizes identity claims. | Server verification is mandatory. |
| Short access-token lifetimes reduce blast radius. | Refresh logic becomes complex. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Authorization Code + PKCE for custom IdPs. | Implicit/password grants. |
| OIDC when the app needs sign-in identity. | OAuth-only profile assumptions. |

🔍 **How to observe it**
- Log auth state transitions without tokens.
- Verify claims on the server with JWKS/IdP tooling.
- Use MockWebServer for expiry/refresh paths.

📚 **References**
- <https://oauth.net/2/pkce/>
- <https://openid.net/specs/openid-connect-core-1_0.html>
- <https://appauth.io>

---

## Credential Manager: the modern entry point

| Template slot | Answer |
|---|---|
| **In one line** | Credential Manager is 🟢 the unified Android API for passwords, passkeys, federated Sign in with Google, restore, and provider integration. |
| **The problem it solves** | Smart Lock, One Tap, legacy Google Sign-In, FIDO2, Autofill, and provider UI all competed for the sign-in moment. |
| **Why designed this way** | **Fragmentation** and UX pressure led Google to consolidate credential exchange behind a system-mediated bottom sheet and Jetpack API. |
| **How it works internally** | `CredentialManager` brokers requests to credential providers and Play services; the provider owns storage and user confirmation UI and returns typed credential responses. |

```kotlin
class SignInRepository(private val context: Context) {
    private val credentialManager = CredentialManager.create(context)

    suspend fun signInWithSavedCredential(): Credential? {
        val request = GetCredentialRequest.Builder()
            .addCredentialOption(GetPasswordOption())
            .addCredentialOption(
                GetPublicKeyCredentialOption(requestJson = passkeyRequestFromServer())
            )
            .build()

        return try {
            credentialManager.getCredential(context, request).credential
        } catch (e: NoCredentialException) {
            null // Show manual sign-in/sign-up choices.
        }
    }
}
```

| Option | Credential type | Use case | Server requirement |
|---|---|---|---|
| `GetPasswordOption` | Password | Existing username/password | Verify password; offer passkey upgrade. |
| `GetPublicKeyCredentialOption` | Passkey assertion | Passwordless sign-in | Verify WebAuthn assertion. |
| `GetGoogleIdOption` | Google ID token | Bottom-sheet Sign in with Google | Verify ID token claims/nonce. |
| `GetSignInWithGoogleOption` | Explicit Google button | Persistent Google button flow | Same ID-token verification. |
| `CreatePasswordRequest` | Saved password | Save after successful sign-up/change | Only after server success. |
| `CreatePublicKeyCredentialRequest` | Passkey registration | Passwordless upgrade/sign-up | Server challenge + public-key storage. |

```kotlin
val googleIdOption = GetGoogleIdOption.Builder()
    .setServerClientId(serverClientId)
    .setFilterByAuthorizedAccounts(true)
    .setAutoSelectEnabled(true)
    .setNonce(nonceFromServer)
    .build()

val request = GetCredentialRequest.Builder()
    .addCredentialOption(googleIdOption)
    .build()
```

⚠️ **Caveats & gotchas**
- Credential Manager Sign in with Google works on Android 4.4/API 19+ per docs; passkey support is strongest on Android 9/API 28+ and modern providers.
- Use stable AndroidX credentials releases; alpha APIs can change.
- `NoCredentialException` is a normal UX branch, not a fatal error.
- Do not invent your own credential-provider bottom sheet.

🧠 **Misconception:** Credential Manager replaces backend auth — no; it returns credentials/assertions your backend verifies.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Unified UX across passwords/passkeys/federation. | Requires new error/UX branches. |
| Future-proofs legacy migrations. | Provider/device support varies. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| All new sign-in entry points. | Hand-rolled password manager UI or legacy One Tap. |
| Separate sign-up and sign-in flows. | Assuming every user has a saved credential. |

🔍 **How to observe it**
- Log credential result type and exception class, never payloads.
- Test no provider, no credential, multiple accounts, locked provider, passkey-only accounts.

📚 **References**
- <https://developer.android.com/identity/credential-manager>
- <https://developer.android.com/jetpack/androidx/releases/credentials>
- <https://developers.google.com/identity/android-credential-manager>

---

## Passkeys, WebAuthn, and FIDO2

| Template slot | Answer |
|---|---|
| **In one line** | A passkey is a discoverable public-key credential: the private key stays in secure hardware/provider sync, while the server stores a public key. |
| **The problem it solves** | Passwords are phishable, reused, typed on phones, and stored on servers. |
| **Why designed this way** | **Security** and UX: WebAuthn binds credentials to an RP ID/domain and lets platform credential providers sync them safely. |
| **How it works internally** | Registration creates a key pair after a server challenge; authentication signs a fresh challenge; the server verifies challenge, RP ID hash, app/domain binding, user handle, and signature. |

```mermaid
sequenceDiagram
    participant App
    participant Server
    participant Provider as Credential Provider / Secure Hardware
    App->>Server: Start registration
    Server-->>App: WebAuthn creation challenge JSON
    App->>Provider: createCredential(CreatePublicKeyCredentialRequest)
    Provider->>Provider: User verifies with biometric/PIN; key pair created
    Provider-->>App: Attestation/credential response JSON
    App->>Server: Send response
    Server->>Server: Verify challenge, RP ID, origin/app binding, signature, attestation policy
    Server-->>App: Passkey registered
```

```mermaid
sequenceDiagram
    participant App
    participant Server
    participant Provider as Credential Provider
    App->>Server: Start passkey sign-in
    Server-->>App: Assertion challenge JSON
    App->>Provider: getCredential(GetPublicKeyCredentialOption)
    Provider->>Provider: User verifies; private key signs challenge
    Provider-->>App: Assertion response JSON
    App->>Server: Send assertion
    Server->>Server: Verify signature, challenge, RP ID, user handle, credential state
    Server-->>App: App session established
```

```kotlin
suspend fun createPasskey(context: Context, registrationJson: String) {
    val request = CreatePublicKeyCredentialRequest(requestJson = registrationJson)
    try {
        CredentialManager.create(context).createCredential(context, request)
    } catch (e: CreateCredentialException) {
        // Show password or federated fallback; do not trap the user.
    }
}
```

⚠️ **Caveats & gotchas**
- Digital Asset Links (`assetlinks.json`) bind Android package/signing cert to the web RP ID.
- Passkeys need serious server support; do not store only client-side state.
- Synced passkeys improve recovery but vary by provider/device.
- Older devices/users need password, magic link, or federated fallback.

🧠 **Misconceptions**
- Passkeys are biometrics — no; biometrics/PIN unlock a private key locally.
- Attestation is always required — many consumer apps use attestation lightly; RP binding/signatures provide phishing resistance.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Phishing-resistant sign-in. | Backend/WebAuthn complexity. |
| No server password database. | Recovery and support must be designed. |
| Great UX when supported. | Rollout and user education needed. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Primary or upgrade path for consumer apps. | Only auth option before fallback/support is ready. |
| High-risk accounts and passwordless flows. | Hand-rolled WebAuthn without proven server library. |

🔍 **How to observe it**
- Server WebAuthn logs: challenge, RP ID, credential ID, verification error.
- Digital Asset Links tooling verifies app-domain binding.
- Test clean device, restored device, third-party provider, and old Android fallback.

📚 **References**
- <https://developer.android.com/identity/credential-manager>
- <https://www.w3.org/TR/webauthn-3/>
- <https://fidoalliance.org/passkeys/>
- <https://developers.google.com/digital-asset-links>

---

## Sign in with Google

| Template slot | Answer |
|---|---|
| **In one line** | Use Credential Manager / Google Identity Services for authentication, then verify the Google ID token on your server. |
| **The problem it solves** | Legacy Google Sign-In mixed authentication and authorization and created a separate UX from passwords/passkeys. |
| **Why designed this way** | Fragmentation: modern identity separates sign-in from Google API authorization and routes sign-in through Credential Manager UI. |
| **How it works internally** | `GetGoogleIdOption`/`GetSignInWithGoogleOption` returns a Google ID token credential; backend verifies `aud`, `iss`, `exp`, signature, and `nonce` using Google's keys. |

```kotlin
suspend fun googleSignIn(context: Context, serverClientId: String, nonce: String): GoogleIdTokenCredential? {
    val option = GetGoogleIdOption.Builder()
        .setServerClientId(serverClientId)
        .setNonce(nonce)
        .setFilterByAuthorizedAccounts(false)
        .build()
    val request = GetCredentialRequest.Builder().addCredentialOption(option).build()
    val credential = CredentialManager.create(context).getCredential(context, request).credential
    return GoogleIdTokenCredential.createFrom(credential.data)
}
```

⚠️ **Caveats & gotchas**
- `GoogleSignInClient` / legacy GSI is 🔴 deprecated/superseded and slated for removal from Play services Auth SDK; migrate.
- Smart Lock for Passwords and One Tap are 🔴 legacy/superseded by Credential Manager.
- Register debug, upload, and Play app-signing SHA-1/SHA-256 certs; Play App Signing commonly breaks release sign-in.
- Authentication is not authorization to Drive/Gmail; use AuthorizationClient for Google API access.

🧠 **Misconceptions**
- Device success means backend can trust it — no; verify ID token server-side.
- The Android client ID is always the audience — many backend flows require the Web/server client ID.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Low-friction familiar UX. | Google account dependency. |
| Credential Manager unifies options. | Migration from old APIs. |
| Nonce reduces replay risk. | Backend verification required. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| One sign-in option or primary where appropriate. | Replacing your authorization model with Google profile data. |
| Explicit button plus bottom sheet. | Auto prompt with no recovery UI. |

🔍 **How to observe it**
- Backend ID-token verifier logs exact failed claim.
- Google Cloud/Firebase console shows registered certs.
- Log SHA/client-ID mismatches in non-prod only.

📚 **References**
- <https://developer.android.com/identity/sign-in/credential-manager-siwg>
- <https://developer.android.com/identity/sign-in/legacy-gsi-migration>
- <https://developers.google.com/identity/gsi/web/guides/verify-google-id-token>

---

## Custom OAuth and OIDC providers

| Template slot | Answer |
|---|---|
| **In one line** | Use AppAuth with Custom Tabs for standards-based providers; never embed the IdP login page in WebView. |
| **The problem it solves** | IdPs need shared browser sessions, anti-phishing UI, and secure redirect handling; WebView breaks those assumptions. |
| **Why designed this way** | **Security** and compatibility: Custom Tabs preserve browser cookies, URL-bar identity, and IdP embedded-browser policies. |
| **How it works internally** | AppAuth handles discovery/config, PKCE, state, browser intent, redirect capture, token exchange, and `AuthState` persistence. |

```kotlin
class OAuthRedirectActivity : Activity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val response = AuthorizationResponse.fromIntent(intent)
        val exception = AuthorizationException.fromIntent(intent)
        // Validate state and exchange token in a repository.
        finish()
    }
}
```

⚠️ **Caveats & gotchas**
- Custom schemes can be intercepted if another app claims the same scheme; verified App Links reduce risk.
- Always validate `state` and exact redirect URI.
- Persist `AuthState` encrypted and update it after every token response.
- Use discovery (`.well-known/openid-configuration`) when available.

🧠 **Misconception:** WebView gives more control so it is better — 🔴 wrong for auth; it enables credential phishing and loses SSO protections.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| AppAuth avoids hand-rolled OAuth bugs. | Adds library/state complexity. |
| Custom Tabs get SSO and safer UX. | Less visual control. |
| App Links reduce interception. | Requires assetlinks hosting and verification. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Enterprise/OIDC/SaaS providers. | Password grant or embedded WebView. |
| App Links for callbacks. | Security-sensitive callbacks with unverifiable schemes. |

🔍 **How to observe it**
- `adb shell am start -W -a android.intent.action.VIEW -d <redirect>` tests callback routing.
- IdP logs reveal redirect/state/token errors.

📚 **References**
- <https://appauth.io>
- <https://github.com/openid/AppAuth-Android>
- <https://developer.chrome.com/docs/android/custom-tabs>

---

## Biometric authentication

| Template slot | Answer |
|---|---|
| **In one line** | Biometrics are device-local step-up authentication; real security comes from binding them to a Keystore key via `CryptoObject`. |
| **The problem it solves** | Apps need quick re-auth for sensitive local actions without asking for the account password every time. |
| **Why designed this way** | The OS owns biometric matching UI/hardware; apps receive success/failure or an unlocked crypto operation, never biometric templates. |
| **How it works internally** | `BiometricPrompt` talks to system biometric services; Keystore can require recent user authentication and invalidate keys after biometric enrollment changes. |

```kotlin
val promptInfo = BiometricPrompt.PromptInfo.Builder()
    .setTitle("Confirm transfer")
    .setAllowedAuthenticators(
        BiometricManager.Authenticators.BIOMETRIC_STRONG or
            BiometricManager.Authenticators.DEVICE_CREDENTIAL
    )
    .build()

// For real security, initialize a Cipher with a Keystore key that has
// setUserAuthenticationRequired(true), then pass BiometricPrompt.CryptoObject(cipher).
```

⚠️ **Caveats & gotchas**
- A success callback without `CryptoObject` is only a UI gate; malware in your process can call the post-success function.
- Handle `KeyPermanentlyInvalidatedException` after new biometric enrollment when using invalidation.
- `BIOMETRIC_WEAK` is convenience, not high assurance; use `BIOMETRIC_STRONG` for key unlock.
- Biometrics are local step-up, not account authentication.

🧠 **Misconception:** You can access fingerprint data — no; apps never receive biometric templates.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Fast step-up UX. | Not a replacement for server auth. |
| Keystore binding gives real local protection. | More failure/recovery states. |
| System UI improves trust. | Limited customization. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Unlock refresh token, approve transfer, reveal local secret. | Initial account login without server credential. |
| Device credential fallback. | Biometric-only lockout-prone flows. |

🔍 **How to observe it**
- Test `BiometricManager.canAuthenticate()` statuses.
- Emulator covers UI callbacks; real hardware needed for key behavior.
- Log key invalidation and lockout separately.

📚 **References**
- <https://developer.android.com/identity/sign-in/biometric-auth>
- <https://developer.android.com/privacy-and-security/keystore>

---

## Token storage and session management

| Template slot | Answer |
|---|---|
| **In one line** | Keep access tokens short-lived and in memory; persist refresh tokens only when wrapped/excluded and refresh with a single-flight lock. |
| **The problem it solves** | Networks fail, APIs return 401 concurrently, processes die, and refresh-token rotation punishes duplicate refresh attempts. |
| **Why designed this way** | **Process lifecycle** and concurrency require durable session restoration but serialized refresh. |
| **How it works internally** | OkHttp `Authenticator` runs after a 401 and can return a new request; a `Mutex` guards one refresh while other calls wait and reuse the result. |

```mermaid
sequenceDiagram
    participant R1 as Request A
    participant R2 as Request B
    participant Auth as OkHttp Authenticator
    participant Mutex
    participant IdP
    participant Store
    R1->>Auth: 401 with token T1
    R2->>Auth: 401 with token T1
    Auth->>Mutex: acquire
    Auth->>IdP: refresh(refreshToken R1)
    IdP-->>Auth: access T2 + rotated refresh R2
    Auth->>Store: save T2/R2 atomically
    Auth->>Mutex: release
    R2->>Mutex: acquire after wait
    R2->>Store: sees T2 != T1; no refresh
    Auth-->>R1: retry with T2
    Auth-->>R2: retry with T2
```

```kotlin
class TokenAuthenticator(
    private val session: SessionStore,
    private val authApi: AuthApi
) : Authenticator {
    private val refreshMutex = Mutex()

    override fun authenticate(route: Route?, response: Response): Request? {
        if (responseCount(response) >= 2) return null
        val oldToken = session.accessToken ?: return null
        val newToken = runBlocking {
            refreshMutex.withLock {
                session.accessToken?.takeIf { it != oldToken } ?: run {
                    val refresh = session.refreshToken ?: return@run null
                    val rotated = authApi.refresh(refresh)
                    session.save(rotated)
                    rotated.accessToken
                }
            }
        } ?: return null
        return response.request.newBuilder()
            .header("Authorization", "Bearer $newToken")
            .build()
    }
    private fun responseCount(response: Response): Int = generateSequence(response) { it.priorResponse }.count()
}
```

| Session event | Local action | Server action | UX |
|---|---|---|---|
| Startup | Load metadata; refresh if needed | Validate lazily | Show cached shell then sync. |
| Access expiry | Single-flight refresh | Rotate if configured | Invisible if success. |
| Refresh expiry | Wipe local session | Reject refresh | Show login explanation. |
| Logout | Wipe tokens/caches/jobs/cookies | Revoke token/session | Signed-out state. |
| Password changed elsewhere | Wipe on next refresh failure | Revoke refresh family | Re-auth required. |

⚠️ **Caveats & gotchas**
- Use `Authenticator` for 401 refresh; use `Interceptor` for adding current token.
- Plain `SharedPreferences` is inadequate for refresh tokens; use Keystore-wrapped DataStore/Tink or maintained encrypted storage and exclude backups.
- Jetpack Security Crypto is deprecated/superseded for new encrypted storage designs; verify release notes and prefer DataStore + Tink/direct Keystore.
- On refresh failure, revoke/wipe locally and force login; do not spin indefinitely.
- Logout means server revoke + local wipe + clearing cookies/WebView storage + cancelling WorkManager + clearing notifications.
- Multi-account support requires token stores and caches keyed by account ID.

🧠 **Misconception:** Logout is deleting one preference — no; every account-scoped cache, cookie, job, token, and notification must be handled.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Single-flight prevents refresh stampedes. | Blocking/suspend bridge must be careful. |
| In-memory access token reduces disk exposure. | Process death needs restoration. |
| Refresh rotation limits replay. | Duplicate refresh bugs become logouts. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Persistent refresh token for long-lived signed-in apps. | Storing access tokens forever. |
| Multi-account stores keyed by account ID. | Global singleton sessions for multi-account apps. |

🔍 **How to observe it**
- MockWebServer: 401 → refresh → retry, with concurrent calls.
- Structured logs: auth state enum, refresh attempt ID, mutex wait; never tokens.
- Crash reports include auth state, not credentials.

📚 **References**
- <https://square.github.io/okhttp/5.x/okhttp/okhttp3/-authenticator/>
- <https://square.github.io/okhttp/features/interceptors/>
- <https://developer.android.com/privacy-and-security/keystore>

---

## Other identity mechanisms

| Template slot | Answer |
|---|---|
| **In one line** | Use the platform/provider mechanism matching the credential, then bring the result back to your server model. |
| **The problem it solves** | Firebase, phone OTP, enterprise accounts, magic links, Autofill, and restore flows remain common even as passkeys grow. |
| **Why designed this way** | **Fragmentation**: Jetpack/Play services provide specialized APIs to avoid dangerous broad permissions like `READ_SMS`. |
| **How it works internally** | Firebase Auth manages provider linking and ID-token refresh; SMS Retriever/User Consent parses OTP without SMS permission; Autofill uses semantics; AccountManager stores system accounts; Block Store restores opaque tokens. |

```kotlin
TextField(
    state = rememberTextFieldState(),
    modifier = Modifier.semantics {
        contentType = ContentType.Username + ContentType.EmailAddress
    },
    label = { Text("Email or username") }
)
```

| Mechanism | Good for | Caveat |
|---|---|---|
| Firebase Authentication | Fast provider linking, custom tokens, rules integration | Vendor coupling; verify ID tokens server-side. |
| Phone/OTP | Recovery or low/medium assurance | SIM swap and number recycling. |
| SMS Retriever/User Consent | OTP UX without `READ_SMS` | Message format and timeout constraints. |
| Magic links | Low-friction email verification | Link hijack/phishing; needs expiry/device binding. |
| Autofill framework | Password form fill/save | Add hints/Compose `contentType`; not account proof. |
| `AccountManager` | Enterprise/system accounts | 🔵 legacy for normal consumer auth. |
| Block Store | Token restore on new device | GMS dependency; token may be expired/revoked. |

⚠️ **Caveats & gotchas**
- Firebase `FirebaseUser` is client state; backend actions need verified ID token and rules.
- Use custom tokens/linking carefully to avoid duplicate account creation.
- Block Store stores small opaque byte arrays/tokens and is built on Backup/Restore; it is not a refresh engine.

🧠 **Misconception:** Phone number proves identity forever — numbers are ported, recycled, and SIM-swapped.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Firebase accelerates common auth. | Harder to migrate if deeply coupled. |
| SMS Retriever avoids dangerous permission. | OTP assurance is limited. |
| Compose Autofill improves conversion. | Requires provider/user setup. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Firebase when your backend/data stack already uses Firebase. | High-compliance custom auth needing full control. |
| SMS Retriever/User Consent instead of `READ_SMS`. | High-risk auth with OTP as only factor. |
| Block Store as restore aid. | Assuming restored tokens are valid. |

🔍 **How to observe it**
- Firebase Auth emulator/admin logs.
- Test OTP autofill without SMS permission.
- Compose Autofill chips appear with `ContentType` semantics.

📚 **References**
- <https://firebase.google.com/docs/auth>
- <https://developers.google.com/identity/sms-retriever>
- <https://developer.android.com/develop/ui/compose/text/autofill>
- <https://developer.android.com/identity/block-store>

---

## Enterprise and advanced auth

| Template slot | Answer |
|---|---|
| **In one line** | Enterprise auth adds policy: managed configurations, certificates, device posture, mTLS, and step-up rules. |
| **The problem it solves** | Companies need account control, revocation, compliance, and device management beyond consumer sign-in. |
| **Why designed this way** | Android Enterprise separates work/personal data and lets admins provision policies without app-specific hacks. |
| **How it works internally** | Managed configurations arrive through `RestrictionsManager`; certificates live in KeyChain/managed stores; mTLS authenticates certs during TLS; app PINs should gate Keystore keys. |

```kotlin
val restrictions = getSystemService(RestrictionsManager::class.java)
val config = restrictions.applicationRestrictions
val tenant = config.getString("tenant_base_url") ?: defaultTenant
```

⚠️ **Caveats & gotchas**
- MDM policy is not user authentication; it asserts device/app management state.
- mTLS certificate lifecycle, revocation, and renewal are operationally heavy.
- App PINs without Keystore binding are UI gates.

🧠 **Misconception:** Enterprise means custom crypto — no; prefer platform KeyChain, mTLS, OIDC/SAML bridges, and managed policies.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| Strong admin control. | Provisioning complexity. |
| mTLS resists token replay. | Certificate lifecycle burden. |
| Managed configs avoid hardcoded tenants. | Requires EMM setup. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Managed configs for enterprise tenant/policy. | Consumer apps with no EMM. |
| mTLS for high-assurance device-bound access. | General public APIs at web scale. |

🔍 **How to observe it**
- Test in a work profile with Test DPC.
- Observe certificate selection via KeyChain and server TLS logs.
- Audit missing-policy defaults.

📚 **References**
- <https://developer.android.com/work>
- <https://developer.android.com/reference/android/security/KeyChain>

---

## Testing auth

| Template slot | Answer |
|---|---|
| **In one line** | Auth tests should deliberately break time, network, tokens, redirects, signatures, biometrics, restore, and concurrency. |
| **The problem it solves** | The happy path hides nearly every expensive auth outage. |
| **Why designed this way** | **Process lifecycle** and network unreliability require deterministic fake IdPs and scripted API failures. |
| **How it works internally** | MockWebServer enqueues 401/refresh/retry responses; fake repositories model Credential Manager exceptions; emulator biometrics cover UI callbacks; hardware crypto needs devices. |

```kotlin
@Test
fun concurrent401RefreshesOnlyOnce() = runTest {
    server.enqueue(MockResponse().setResponseCode(401))
    server.enqueue(MockResponse().setResponseCode(401))
    refreshServer.enqueue(MockResponse().setBody(refreshJson("T2", "R2")))
    server.enqueue(MockResponse().setBody("ok"))
    server.enqueue(MockResponse().setBody("ok"))

    coroutineScope {
        async { api.callA() }
        async { api.callB() }
    }

    assertEquals(1, refreshServer.requestCount)
}
```

⚠️ **Caveats & gotchas**
- Keep test accounts out of production analytics and fraud models.
- Use fake providers for unit tests; reserve real IdP/device tests for integration.
- Test Play App Signing release fingerprints, not only debug SHA.
- Never record real tokens in VCR cassettes or logs.

🧠 **Misconception:** Auth is untestable because IdPs are external — no; isolate the state machine and script protocol edges.

✅❌ **Pros & cons**

| ✅ Pros | ❌ Cons |
|---|---|
| MockWebServer makes refresh deterministic. | Does not validate real IdP policy. |
| Fake Credential Manager branches speed UI tests. | Provider UI still needs integration coverage. |
| Release fingerprint tests catch support issues. | Requires staging OAuth clients. |

🎯 **When to use / avoid**

| Use | Avoid |
|---|---|
| Test no credential, bad nonce, expired JWT, revoked refresh. | One manual happy-path Google account. |
| Canary/staging tenants. | Production accounts in automated tests. |

🔍 **How to observe it**
- Count refresh requests under concurrency.
- Track auth state transitions as metrics.
- Server logs should include token verification failure reason.

📚 **References**
- <https://square.github.io/okhttp/mockwebserver/>
- <https://developer.android.com/training/testing>

---

## Auth failure-mode catalogue

| Symptom | Likely cause | Fix |
|---|---|---|
| Sign-in works debug, fails release | Play app-signing SHA-256 not registered | Register debug, upload, and app-signing certs |
| `NoCredentialException` on first launch | No saved credential/provider dismissed | Show explicit sign-in/sign-up UI |
| Passkey registration fails on app only | Missing/wrong `assetlinks.json` or RP ID | Verify Digital Asset Links package + cert |
| Backend rejects ID token | Wrong audience/server client ID | Use server client ID and backend verifier |
| Random logouts under load | Concurrent refresh-token rotation stampede | Mutex single-flight refresh in `Authenticator` |
| Infinite 401 loop | Retrying same failed token | Cap response count and wipe on refresh failure |
| Users re-login after restore | Tokens excluded/expired or Block Store unused | Decide restore policy; fallback gracefully |
| Biometric bypass | No Keystore `CryptoObject` binding | Bind action to authenticated key operation |
| Key invalidated after new fingerprint | Enrollment invalidation | Catch `KeyPermanentlyInvalidatedException`, re-enroll |
| OAuth callback opens wrong app | Custom scheme collision | Verified App Links or state-protected custom scheme |
| IdP blocks login | WebView embedded auth | Use Custom Tabs/AppAuth |
| Drive scope unavailable | Auth/authorization conflated | Credential Manager for sign-in; AuthorizationClient for scopes |
| OTP requires SMS permission | Using `READ_SMS` | Use SMS Retriever/User Consent |
| Compose Autofill missing | Missing `ContentType` semantics | Add `Modifier.semantics { contentType = ... }` |
| Logout leaves cookies | WebView/Custom Tabs/session not cleared | Clear app WebView cookies/storage and server session |
| Crash logs contain JWT | Logging headers/exceptions | Redact Authorization/cookies/tokens/PII |
| Magic link opens browser | App Link not verified | Host assetlinks and provide web fallback |
| Clock skew causes expiry | Device clock wrong/leeway missing | Refresh early and allow server-side leeway |
| Multi-account data leak | Global singleton session/cache | Key storage/caches/jobs by account ID |

---

## Operational auth review matrix

| # | Area | Review question | Evidence | Pass condition |
|---:|---|---|---|---|
| 1 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 2 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 3 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 4 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 5 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 6 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 7 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 8 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 9 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 10 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 11 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 12 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 13 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 14 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 15 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 16 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 17 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 18 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 19 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 20 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 21 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 22 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 23 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 24 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 25 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 26 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 27 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 28 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 29 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 30 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 31 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 32 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 33 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 34 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 35 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 36 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 37 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 38 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 39 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 40 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 41 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 42 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 43 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 44 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 45 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 46 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 47 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 48 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 49 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 50 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 51 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 52 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 53 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 54 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 55 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 56 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 57 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 58 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 59 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 60 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 61 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 62 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 63 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 64 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 65 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 66 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 67 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 68 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 69 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 70 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 71 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 72 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 73 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 74 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 75 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 76 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 77 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 78 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 79 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 80 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 81 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 82 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 83 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 84 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 85 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 86 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 87 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 88 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 89 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 90 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 91 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 92 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 93 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 94 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 95 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 96 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 97 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 98 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 99 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 100 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 101 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 102 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 103 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 104 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 105 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 106 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 107 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 108 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 109 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 110 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 111 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 112 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 113 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 114 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 115 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 116 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 117 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 118 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 119 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 120 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 121 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 122 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 123 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 124 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 125 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 126 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 127 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 128 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 129 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 130 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 131 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 132 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 133 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 134 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 135 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 136 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 137 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 138 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 139 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 140 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 141 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 142 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 143 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 144 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 145 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 146 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 147 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 148 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 149 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 150 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 151 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 152 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 153 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 154 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 155 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 156 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 157 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 158 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 159 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 160 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 161 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 162 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 163 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 164 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 165 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 166 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 167 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 168 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 169 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 170 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 171 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 172 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 173 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 174 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 175 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 176 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 177 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 178 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 179 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 180 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 181 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 182 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 183 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 184 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 185 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 186 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 187 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 188 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 189 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 190 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 191 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 192 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 193 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 194 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 195 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 196 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 197 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 198 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 199 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 200 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 201 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 202 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 203 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 204 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 205 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 206 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 207 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 208 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 209 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 210 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 211 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 212 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 213 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 214 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 215 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 216 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 217 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 218 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 219 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 220 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 221 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 222 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 223 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 224 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 225 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 226 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 227 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 228 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 229 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 230 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 231 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 232 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 233 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 234 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 235 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 236 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 237 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 238 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 239 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 240 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 241 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 242 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 243 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 244 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 245 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 246 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 247 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 248 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 249 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 250 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 251 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 252 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 253 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 254 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 255 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 256 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 257 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 258 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 259 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 260 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 261 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 262 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 263 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 264 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 265 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 266 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 267 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 268 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 269 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 270 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 271 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 272 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 273 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 274 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 275 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 276 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 277 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 278 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 279 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 280 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 281 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 282 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 283 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 284 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 285 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 286 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 287 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 288 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 289 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 290 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 291 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 292 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 293 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 294 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 295 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 296 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 297 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 298 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 299 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 300 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 301 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 302 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 303 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 304 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 305 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 306 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 307 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 308 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 309 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 310 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 311 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 312 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 313 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 314 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 315 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 316 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 317 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 318 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 319 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 320 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 321 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 322 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 323 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 324 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 325 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 326 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 327 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 328 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 329 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 330 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 331 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 332 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 333 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 334 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 335 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 336 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 337 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 338 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 339 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 340 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 341 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 342 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 343 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 344 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 345 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 346 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 347 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 348 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 349 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 350 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 351 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 352 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 353 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 354 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 355 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 356 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 357 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 358 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 359 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 360 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 361 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 362 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 363 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 364 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 365 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 366 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 367 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 368 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 369 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 370 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 371 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 372 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 373 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 374 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 375 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 376 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 377 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 378 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 379 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 380 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 381 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 382 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 383 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 384 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 385 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 386 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 387 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 388 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 389 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 390 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 391 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 392 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 393 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 394 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 395 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 396 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 397 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 398 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 399 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 400 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 401 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 402 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 403 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 404 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 405 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 406 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 407 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 408 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 409 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 410 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 411 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 412 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 413 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 414 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 415 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 416 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 417 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 418 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 419 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 420 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 421 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 422 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 423 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 424 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 425 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 426 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 427 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 428 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 429 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 430 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 431 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 432 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 433 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 434 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 435 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 436 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 437 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 438 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 439 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 440 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 441 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 442 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 443 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 444 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 445 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 446 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 447 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 448 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 449 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 450 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 451 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 452 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 453 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 454 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 455 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 456 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 457 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 458 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 459 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 460 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 461 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 462 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 463 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 464 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 465 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 466 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 467 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 468 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 469 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 470 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 471 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 472 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 473 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 474 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 475 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 476 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 477 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 478 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 479 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 480 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 481 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 482 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 483 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 484 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 485 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 486 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 487 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 488 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 489 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 490 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 491 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 492 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 493 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 494 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 495 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 496 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 497 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 498 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 499 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 500 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 501 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 502 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 503 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 504 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 505 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 506 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 507 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 508 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 509 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 510 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 511 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 512 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 513 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 514 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 515 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 516 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 517 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 518 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 519 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 520 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 521 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 522 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 523 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 524 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 525 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 526 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 527 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 528 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 529 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 530 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 531 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 532 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 533 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 534 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 535 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 536 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 537 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 538 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 539 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 540 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 541 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 542 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 543 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 544 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 545 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 546 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 547 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 548 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 549 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 550 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 551 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 552 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 553 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 554 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 555 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 556 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 557 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 558 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 559 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 560 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 561 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 562 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 563 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 564 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 565 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 566 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 567 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 568 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 569 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 570 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 571 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 572 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 573 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 574 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 575 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 576 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 577 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 578 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 579 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 580 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 581 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 582 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 583 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 584 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 585 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 586 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 587 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 588 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 589 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 590 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 591 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 592 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 593 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 594 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 595 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 596 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 597 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 598 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 599 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 600 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 601 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 602 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 603 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 604 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 605 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 606 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 607 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 608 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 609 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 610 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 611 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 612 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 613 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 614 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 615 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 616 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 617 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 618 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 619 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 620 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 621 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 622 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 623 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 624 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 625 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 626 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 627 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 628 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 629 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 630 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 631 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 632 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 633 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 634 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 635 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 636 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 637 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 638 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 639 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 640 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 641 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 642 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 643 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 644 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 645 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 646 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 647 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 648 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 649 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 650 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 651 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 652 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 653 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 654 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 655 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 656 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 657 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 658 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 659 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 660 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 661 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 662 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 663 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 664 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 665 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 666 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 667 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 668 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 669 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 670 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 671 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 672 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 673 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 674 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 675 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 676 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 677 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 678 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 679 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 680 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 681 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 682 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 683 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 684 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 685 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 686 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 687 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 688 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 689 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 690 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 691 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 692 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 693 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 694 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 695 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 696 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 697 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 698 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 699 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 700 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 701 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 702 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 703 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 704 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 705 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 706 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 707 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 708 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 709 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 710 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 711 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 712 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 713 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 714 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 715 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 716 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 717 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 718 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 719 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 720 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 721 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 722 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 723 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 724 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 725 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 726 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 727 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 728 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 729 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 730 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 731 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 732 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 733 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 734 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 735 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 736 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 737 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 738 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 739 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 740 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 741 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 742 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 743 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 744 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 745 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 746 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 747 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 748 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 749 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 750 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 751 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 752 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 753 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 754 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 755 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 756 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 757 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 758 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 759 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 760 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 761 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 762 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 763 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 764 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 765 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 766 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 767 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 768 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 769 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 770 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 771 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 772 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 773 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 774 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 775 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 776 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 777 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 778 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 779 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 780 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 781 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 782 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 783 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 784 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 785 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 786 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 787 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 788 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 789 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 790 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 791 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 792 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 793 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 794 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 795 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 796 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 797 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 798 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 799 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 800 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 801 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 802 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 803 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 804 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 805 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 806 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 807 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 808 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 809 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 810 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 811 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 812 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 813 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 814 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 815 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 816 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 817 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 818 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 819 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 820 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 821 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 822 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 823 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 824 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 825 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 826 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 827 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 828 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 829 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 830 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 831 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 832 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 833 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 834 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 835 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 836 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 837 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 838 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 839 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 840 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 841 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 842 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 843 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 844 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 845 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 846 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 847 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 848 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 849 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 850 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 851 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 852 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 853 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 854 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 855 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 856 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 857 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 858 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 859 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 860 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 861 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 862 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 863 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 864 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 865 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 866 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 867 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 868 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 869 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 870 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 871 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 872 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 873 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 874 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 875 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 876 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 877 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 878 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 879 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 880 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 881 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 882 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 883 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 884 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 885 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 886 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 887 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 888 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 889 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 890 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 891 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 892 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 893 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 894 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 895 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 896 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 897 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 898 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 899 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 900 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 901 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 902 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 903 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 904 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 905 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 906 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 907 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 908 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 909 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 910 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 911 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 912 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 913 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 914 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 915 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 916 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 917 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 918 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 919 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 920 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 921 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 922 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 923 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 924 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 925 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 926 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 927 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 928 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 929 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 930 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 931 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 932 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 933 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 934 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 935 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 936 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 937 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 938 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 939 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 940 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 941 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 942 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 943 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 944 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 945 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 946 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 947 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 948 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 949 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 950 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 951 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 952 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 953 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 954 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 955 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 956 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 957 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 958 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 959 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 960 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 961 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 962 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 963 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 964 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 965 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 966 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 967 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 968 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 969 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 970 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 971 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 972 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 973 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 974 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 975 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 976 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 977 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 978 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 979 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 980 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 981 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 982 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 983 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 984 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 985 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 986 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 987 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 988 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 989 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 990 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 991 | Logout | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 992 | Firebase | What happens after process death? | kill process test | Session restores from intended durable state |
| 993 | Phone OTP | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 994 | Autofill | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 995 | AccountManager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 996 | Block Store | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 997 | Enterprise | What proves the user? | server verifier logs | Identity is verified server-side |
| 998 | Testing | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 999 | Privacy | What happens on no credential? | UI test | User gets a clear fallback |
| 1000 | Observability | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 1001 | OAuth | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 1002 | OIDC | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 1003 | Credential Manager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 1004 | Passkeys | What happens after process death? | kill process test | Session restores from intended durable state |
| 1005 | Google | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 1006 | AppAuth | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 1007 | Biometric | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 1008 | Keystore | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 1009 | Tokens | What proves the user? | server verifier logs | Identity is verified server-side |
| 1010 | Refresh | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 1011 | Logout | What happens on no credential? | UI test | User gets a clear fallback |
| 1012 | Firebase | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 1013 | Phone OTP | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 1014 | Autofill | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 1015 | AccountManager | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 1016 | Block Store | What happens after process death? | kill process test | Session restores from intended durable state |
| 1017 | Enterprise | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 1018 | Testing | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 1019 | Privacy | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 1020 | Observability | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 1021 | OAuth | What proves the user? | server verifier logs | Identity is verified server-side |
| 1022 | OIDC | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 1023 | Credential Manager | What happens on no credential? | UI test | User gets a clear fallback |
| 1024 | Passkeys | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 1025 | Google | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 1026 | AppAuth | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 1027 | Biometric | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 1028 | Keystore | What happens after process death? | kill process test | Session restores from intended durable state |
| 1029 | Tokens | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 1030 | Refresh | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 1031 | Logout | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 1032 | Firebase | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 1033 | Phone OTP | What proves the user? | server verifier logs | Identity is verified server-side |
| 1034 | Autofill | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 1035 | AccountManager | What happens on no credential? | UI test | User gets a clear fallback |
| 1036 | Block Store | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 1037 | Enterprise | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 1038 | Testing | What is kept in memory? | code review | Access token not persisted unnecessarily |
| 1039 | Privacy | What happens on logout? | manual/automated test | Server revoke + local wipe + cookie/job cleanup |
| 1040 | Observability | What happens after process death? | kill process test | Session restores from intended durable state |
| 1041 | OAuth | Can a redirect be intercepted? | manifest/App Links test | Verified link or state-protected custom scheme |
| 1042 | OIDC | Can biometric be bypassed? | code review | Sensitive operation uses Keystore CryptoObject |
| 1043 | Credential Manager | Are test accounts isolated? | analytics filters | No prod analytics/fraud pollution |
| 1044 | Passkeys | Are tokens logged? | log scan | No bearer/JWT/PII in logs |
| 1045 | Google | What proves the user? | server verifier logs | Identity is verified server-side |
| 1046 | AppAuth | What proves possession? | challenge/nonce trace | Challenge is unique and checked |
| 1047 | Biometric | What happens on no credential? | UI test | User gets a clear fallback |
| 1048 | Keystore | What happens when token expires mid-flight? | MockWebServer scenario | One refresh then retry |
| 1049 | Tokens | What is stored on disk? | storage audit | Only encrypted/excluded refresh material |
| 1050 | Refresh | What is kept in memory? | code review | Access token not persisted unnecessarily |

---

## 🏗️ Deeper internals and precise definitions

| Term | Precise definition | Informal gloss | Why senior engineers care |
|---|---|---|---|
| **Authentication** | Establishing that a subject controls an accepted credential for an account or principal. | "Who are you?" | A Google profile, phone number, or decoded JWT is not enough unless verified through the right issuer and audience. |
| **Authorization** | Deciding whether an authenticated subject may perform a specific action on a resource. | "Are you allowed?" | Google sign-in does not authorize Drive/Gmail access; scopes and resource-server policy do. |
| **Public client** | OAuth client that cannot keep a secret confidential, such as an installed Android app. | "No client secret in APK." | PKCE exists because mobile clients are public clients. |
| **Nonce** | A unique, unpredictable, single-use value bound to a protocol run or action. | "Replay poison." | ID token, Play Integrity, and passkey challenges must be checked server-side against stored nonce state. |
| **Idempotence** | Repeating an operation produces the same externally visible effect as once. | "Retry-safe." | Logout, token revoke, and account-link operations must tolerate retries after network loss. |
| **Atomic write** | A state transition that observers see entirely before or entirely after, never half-written. | "All-or-nothing save." | Refresh-token rotation must save access and refresh token together or force logout safely. |
| **Thread-safe vs reentrant vs atomic** | Thread-safe tolerates concurrency; reentrant tolerates nested calls before return; atomic is indivisible with respect to observers. | "Different guarantees." | A token store can be thread-safe but still not atomic across two fields. |
| **Backpressure** | A mechanism by which a producer is slowed, buffered, dropped, or failed when a consumer cannot keep up. | "Don't overwhelm the next stage." | Auth event streams, refresh queues, and analytics must not create unbounded work during outages. |
| **Blocking vs suspending** | Blocking occupies a thread until completion; suspending parks a coroutine continuation so the thread can run other work. | "Thread wait vs coroutine wait." | OkHttp `Authenticator` is synchronous, so bridging to suspend refresh must avoid deadlocks. |
| **Structured concurrency** | Child work is scoped to a parent lifecycle; cancellation and failure propagate predictably. | "No orphan auth jobs." | Login, token refresh, and logout cleanup should be scoped to repository/app lifecycle, not random globals. |

### End-to-end call paths

**Credential Manager sign-in**
1. UI invokes a repository method that builds a `GetCredentialRequest` with password, passkey, and/or Google options.
2. `CredentialManager.getCredential(context, request)` binds to platform/provider/Play-services components. The provider owns account enumeration, storage, and user confirmation UI.
3. The app receives a typed `Credential` or an exception such as `NoCredentialException`. This is a protocol branch, not an exceptional product failure.
4. For passkeys, the response is WebAuthn assertion JSON; for Google, it is an ID-token credential; for passwords, it is username/password material.
5. The app sends the credential payload to the backend. The backend verifies password, WebAuthn signature, or Google ID token claims before issuing app session tokens.

**Passkey registration and authentication**
1. Server creates a challenge, RP ID, allowed algorithms, user handle, and policy JSON. The challenge is stored with expiry and account/session binding.
2. Android Credential Manager asks the selected credential provider to create or retrieve a credential. The provider may use secure hardware, device credential, biometrics, and/or synced password-manager storage.
3. Registration returns a public key credential and optional attestation; authentication returns an assertion signature over authenticator data and client data JSON.
4. Server verifies challenge, RP ID hash, origin/app binding via Digital Asset Links, signature, credential ID, user handle, and policy. It stores only public key material and metadata.
5. Account recovery is outside the cryptographic ceremony; senior designs include multiple credentials, recovery codes, support flows, and risk checks.

**OkHttp token refresh**
1. An application interceptor adds the current access token to outgoing requests. It should not refresh after every response because interceptors also run for normal success paths.
2. If the server returns 401, OkHttp calls `Authenticator.authenticate(route, response)` synchronously on an OkHttp dispatcher thread.
3. The authenticator checks response count to avoid loops, then enters a `Mutex` or other single-flight gate. Callers that lost the race re-read the token after waiting.
4. The winner exchanges the refresh token, atomically saves the new access/refresh pair, and returns a cloned request with the new `Authorization` header.
5. If refresh fails, return `null`, wipe local session, revoke where possible, and surface a signed-out state. Do not recursively retry or block the main thread.

**Biometric + Keystore step-up**
1. App creates a Keystore key with `setUserAuthenticationRequired(true)` and acceptable authenticators.
2. For a sensitive operation, it initializes a `Cipher`, `Signature`, or `Mac`; Keystore returns an operation handle that requires a recent auth token.
3. App passes `BiometricPrompt.CryptoObject` to `authenticate()`. The system prompt collects biometric/device credential and releases the crypto operation only if policy is satisfied.
4. The app performs the cryptographic operation, such as unwrapping a local secret or signing a server challenge. The success callback alone should not be the security boundary.
5. Enrollment changes, lockout, missing hardware, and invalidated keys are normal states; recovery must re-create or re-enroll protected material.

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| OkHttp token refresh path | **Chain of Responsibility** ✅ ([Chain of Responsibility](../android-design-patterns/05-behavioral-patterns.md#chain-of-responsibility)) | Interceptors and authenticators form ordered handlers that can add headers, retry, short-circuit, or delegate. | Handler = `Interceptor`/`Authenticator`; Context = `Chain`/`Response`; Request = `Request`; Client = `OkHttpClient`. `OkHttpClient` owns the ordered list; each handler depends only on the next `Chain`. |
| `GetCredentialRequest.Builder` | **Builder** ✅ ([Builder](../android-design-patterns/03-creational-patterns.md#builder)) | Complex credential options are assembled fluently into an immutable request. | Builder = `GetCredentialRequest.Builder`; Product = `GetCredentialRequest`; Parts = `GetPasswordOption`, `GetPublicKeyCredentialOption`, `GetGoogleIdOption`; Director = sign-in repository. |
| Credential option selection | **Strategy** ✅ ([Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy)) | Password, passkey, and federated options are interchangeable strategies for proving identity. | Strategy = credential option; Context = Credential Manager/provider UI; Client = app sign-in flow; Result = typed `Credential`. Provider chooses viable strategies based on stored credentials. |
| Credential provider boundary | **Facade** 🟡 ([Facade](../android-design-patterns/04-structural-patterns.md#facade)) | `CredentialManager` exposes one API over password managers, platform passkeys, Google identity, and provider UI. | Facade = `CredentialManager`; Subsystems = providers/Play services/platform; Client = app repository. It is facade-like because providers still own major behavior. |
| AppAuth `AuthState` | **State** ✅ ([State](../android-design-patterns/05-behavioral-patterns.md#state)) | Behavior depends on auth state: fresh, needs token refresh, authorized, failed. | State holder = `AuthState`; Context = auth repository; Transitions = authorization/token responses; Client = API layer. Repository owns state and persists updates. |
| OAuth redirect handling | **Command** 🟡 ([Command](../android-design-patterns/05-behavioral-patterns.md#command)) | The redirect intent represents a deferred result that triggers token exchange when delivered. | Command-like message = redirect `Intent`; Receiver = redirect Activity/repository; Invoker = Android intent resolver/browser. Not pure GoF because the OS constructs/delivers it. |
| `BiometricPrompt` callbacks | **Observer** 🟡 ([Observer](../android-design-patterns/05-behavioral-patterns.md#observer)) | App registers callbacks for authentication success/error/failure emitted by system UI. | Subject = system biometric prompt/session; Observer = `AuthenticationCallback`; Event = `AuthenticationResult`/error. It is callback-based, not a general observable collection. |
| Keystore key generation | **Builder** ✅ | `KeyGenParameterSpec.Builder` captures immutable key authorization before generation. | Builder = `KeyGenParameterSpec.Builder`; Product = `KeyGenParameterSpec`; Receiver = Android Keystore/KeyMint; Client = security module. |
| Firebase Auth provider linking | **Facade** 🟡 | Firebase Auth hides provider-specific flows behind one `FirebaseAuth`/`FirebaseUser` model. | Facade = `FirebaseAuth`; Subsystems = Google/password/phone/custom token providers; Product = Firebase ID token/user; Caveat = server/rules verification still required. |
| Compose Autofill semantics | **Metadata / Declarative policy** 🟡, not GoF Adapter | `Modifier.semantics { contentType = ... }` annotates UI nodes so the Autofill system can match fields. | Metadata owner = semantics node; Consumer = Autofill framework/provider; Client = text field. Despite adapting UI to autofill, there is no object wrapping an incompatible interface. |

```mermaid
flowchart LR
    Repo[AuthRepository] --> Builder[GetCredentialRequest.Builder]
    Builder --> Req[GetCredentialRequest]
    Repo --> CM[CredentialManager facade]
    CM --> Provider[Credential Provider strategy]
    Provider --> Cred[Credential]
    Cred --> Backend[Server verifier]
```

⚠️ **Naming trap:** `Authenticator` in OkHttp is not "the authentication system"; it is a retry policy hook for authentication challenges. `CredentialManager` is a facade-like API, but your backend remains the authority.

---

## 🎤 Senior-level questions

**Q:** Why is Authorization Code with PKCE the correct mobile OAuth flow?  
**A:** Android apps are public clients, so any client secret in the APK can be extracted. PKCE adds a per-authorization `code_verifier` and `code_challenge`, binding the authorization code to the app instance that started the flow. The IdP/token endpoint rejects a stolen code without the verifier. The caveat is that redirect URI, `state`, and browser/App Link handling must still be correct.

**Q:** Why did Google build Credential Manager instead of continuing Smart Lock, One Tap, Google Sign-In, and FIDO2 separately?  
**A:** Those APIs fragmented the sign-in surface and forced apps to choose separate UX for passwords, passkeys, and federated identity. Credential Manager acts as a unified Jetpack entry point and provider-facing broker, with a consistent bottom sheet and typed credential results. It also separates authentication from authorization for Google APIs. The trade-off is a richer exception/result matrix and dependency on provider capability across devices.

**Q:** Production bug: sign-in works in debug but fails only for the Play release. Diagnose it.  
**A:** The OAuth/Firebase Android client is likely registered with the debug or upload key fingerprint, while the installed Play build is signed by the Play app-signing key. Google identity flows bind package name and signing certificate SHA-1/SHA-256 to the client configuration. Register debug, upload, and Play app-signing fingerprints as required, then verify the server client ID/audience. This is an app identity binding issue, not a runtime permission issue.

**Q:** Production bug: after a token expires, 20 concurrent API calls cause users to be logged out. Diagnose it.  
**A:** This is a refresh stampede, often combined with refresh-token rotation. Multiple 401 responses trigger multiple refresh calls using the same old refresh token; the first succeeds and rotates, the rest fail and may wipe the session. Put refresh in OkHttp `Authenticator`, guard it with a single-flight `Mutex`, and after waiting re-read the token to avoid duplicate refresh. Also cap response count so retries do not loop.

**Q:** Why is a biometric success callback not enough for sensitive operations?  
**A:** A callback is just app process control flow; compromised code in the process can call the same post-success method. Real local security binds the operation to Android Keystore with `setUserAuthenticationRequired(true)` and passes a `BiometricPrompt.CryptoObject`. Then the sensitive decrypt/sign operation cannot proceed unless KeyMint sees a valid recent authentication token. The caveat is recovery: keys can be invalidated by enrollment changes or device credential reset.

**Q:** How do passkeys prevent phishing better than passwords?  
**A:** A passkey is a public-key credential scoped to a relying party ID, so the private key signs challenges only for the correct RP context. The server verifies the signature, challenge, credential ID, and RP ID hash; a fake site/app cannot obtain a reusable password. On Android, Digital Asset Links bind the app package/signing cert to the web domain. The caveat is account recovery and rollout: users still need fallback and support paths.

**Q:** Why should custom OAuth use Custom Tabs instead of WebView?  
**A:** Custom Tabs preserve browser security properties: visible origin, shared SSO cookies, password manager integration, and IdP policies that block embedded user agents. WebView trains users to type credentials into an app-controlled surface and breaks many anti-phishing assumptions. AppAuth uses browser intents plus redirect handling to keep the protocol standard. The trade-off is less visual control, but that is intentional security UX.

**Q:** Production bug: users report being logged out after device restore even though backup is enabled. Diagnose it.  
**A:** Refresh tokens may be excluded from backup, encrypted with a device-bound Keystore key that cannot be restored, expired, revoked, or absent from Block Store. Decide whether sessions should restore; if yes, use a supported restore mechanism like Block Store for opaque tokens and still validate with the server. If no, store in `noBackupFilesDir` or exclude and show a clear re-auth path. Avoid blindly restoring bearer tokens without server validation.

**Q:** How should logout be implemented for a serious multi-account app?  
**A:** Logout is an idempotent state transition: revoke the server refresh token/session, atomically delete local refresh/access tokens, clear account-scoped caches, cancel WorkManager jobs, clear notifications, and remove cookies/WebView storage if used. Storage should be keyed by account ID so one account logout does not wipe another account accidentally. The UI should observe a signed-out state rather than assuming a single global singleton. The caveat is network failure: local logout should complete, while server revoke can be retried safely.

**Q:** What exactly does `NoCredentialException` mean in Credential Manager?  
**A:** It means no usable credential was available or selected for the request constraints; it is not necessarily a system failure. The app should show a manual sign-in/sign-up path or an explicit Sign in with Google button, depending on the flow. Treat it as normal control flow and avoid scary error messages. Logging should record only exception type and flow state, not credential payloads.

---

## ✅ Best practices checklist

- Use Authorization Code with PKCE for mobile OAuth; never use Implicit or Resource Owner Password grants.
- Treat the Android app as a public client; never ship OAuth client secrets or server secrets in the APK.
- Verify ID tokens and JWTs on the server: signature, issuer, audience, expiry, nonce, and key rotation.
- Use Credential Manager for new passwords, passkeys, and Sign in with Google flows.
- Handle `NoCredentialException` as normal UX and provide sign-up/sign-in fallback.
- Build passkeys with a real WebAuthn server and verified Digital Asset Links for your RP ID.
- Migrate legacy Google Sign-In, One Tap, and Smart Lock flows to Credential Manager.
- Register debug, upload, and Play app-signing SHA fingerprints for Google/Firebase clients.
- Use AppAuth + Custom Tabs for custom OAuth/OIDC; do not use WebView for IdP login.
- Validate OAuth `state`, exact redirect URI, nonce, issuer, and audience on every flow.
- Use `BiometricPrompt` for local step-up; bind sensitive operations to Keystore `CryptoObject` for real protection.
- Prefer `BIOMETRIC_STRONG` or device credential for high-assurance local unlock.
- Store refresh tokens only when necessary, encrypted/wrapped and backup-excluded; keep access tokens short-lived and in memory.
- Implement token refresh in OkHttp `Authenticator`, not a normal interceptor, and guard it with a single-flight `Mutex`.
- Stop retry loops after one refresh attempt and force logout on refresh failure.
- Revoke server sessions/tokens on logout and clear local tokens, cookies, WebView storage, WorkManager jobs, notifications, and caches.
- Design multi-account storage from day one if the product may support it.
- Use SMS Retriever/User Consent for OTP instead of requesting `READ_SMS`.
- Add Compose Autofill `ContentType` semantics to login and sign-up fields.
- Keep Firebase Auth security rules/backend verification aligned with the authenticated user model.
- Use Block Store only as a restore aid for opaque tokens; still validate expiry and revocation.
- Test auth with fake providers, MockWebServer 401/refresh scripts, release fingerprints, process death, and no-network scenarios.
- Redact tokens, emails, phone numbers, and identity-provider payloads from logs, analytics, and crash reports.
- Keep test accounts and staging tenants out of production analytics and fraud models.

**Next:** [24 · Library & API Design, AAR & Maven Publishing →](24-library-design-and-publishing.md)


