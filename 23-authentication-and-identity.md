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

### Complete sign-in flow: request construction, result dispatch, and Compose wiring

A production sign-in call composes all three option types and handles every credential type the system can return via a sealed type. The `when` branch must be exhaustive: unknown `CustomCredential` subtypes should be treated as `SignInResult.Unknown` rather than crashing.

```kotlin
class SignInRepository @Inject constructor(
    private val context: Application,
    private val serverApi: AuthApi
) {
    private val credentialManager = CredentialManager.create(context)

    suspend fun attemptSignIn(): SignInResult {
        val request = GetCredentialRequest.Builder()
            .addCredentialOption(GetPasswordOption())
            .addCredentialOption(
                GetPublicKeyCredentialOption(
                    requestJson = serverApi.fetchPasskeyChallenge()
                )
            )
            .addCredentialOption(
                GetGoogleIdOption.Builder()
                    .setServerClientId(BuildConfig.GOOGLE_SERVER_CLIENT_ID)
                    .setFilterByAuthorizedAccounts(true)
                    .setAutoSelectEnabled(true)
                    .setNonce(serverApi.fetchNonce())
                    .build()
            )
            .build()

        return try {
            dispatch(credentialManager.getCredential(context, request).credential)
        } catch (e: NoCredentialException) {
            SignInResult.NoCredential
        } catch (e: GetCredentialCancellationException) {
            SignInResult.Cancelled
        } catch (e: GetCredentialException) {
            SignInResult.Error(e)
        }
    }

    private fun dispatch(credential: Credential): SignInResult = when (credential) {
        is PasswordCredential ->
            SignInResult.Password(username = credential.id, password = credential.password)
        is PublicKeyCredential ->
            SignInResult.Passkey(assertionJson = credential.authenticationResponseJson)
        is CustomCredential -> when (credential.type) {
            GoogleIdTokenCredential.TYPE_GOOGLE_ID_TOKEN_CREDENTIAL ->
                SignInResult.Google(
                    idToken = GoogleIdTokenCredential.createFrom(credential.data).idToken
                )
            else -> SignInResult.Unknown
        }
        else -> SignInResult.Unknown
    }
}

sealed interface SignInResult {
    data class Password(val username: String, val password: String) : SignInResult
    data class Passkey(val assertionJson: String) : SignInResult
    data class Google(val idToken: String) : SignInResult
    data object NoCredential : SignInResult   // normal UX branch → show explicit UI
    data object Cancelled : SignInResult
    data class Error(val cause: GetCredentialException) : SignInResult
    data object Unknown : SignInResult
}
```

`getCredential` requires an `Activity` context internally (for the bottom-sheet UI). Passing `Application` context directly will throw; the idiomatic approach is to pass the `Activity` reference through the call stack, or drive the call from a Composable via `LocalContext.current` which resolves to the host Activity:

```kotlin
@Composable
fun SignInScreen(viewModel: SignInViewModel = hiltViewModel()) {
    val context = LocalContext.current
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    // Drive Credential Manager call once, react to state.
    LaunchedEffect(uiState.pendingSignIn) {
        if (uiState.pendingSignIn) viewModel.signIn(context)
    }

    when {
        uiState.noCredential -> ExplicitSignInOptions(
            onPasswordSignIn = viewModel::startPasswordFlow,
            onPasskeyRegister = viewModel::startPasskeyRegistration,
            onGoogleSignIn    = viewModel::startExplicitGoogleSignIn
        )
        uiState.loading -> Box(Modifier.fillMaxSize(), Alignment.Center) {
            CircularProgressIndicator()
        }
        uiState.signedIn -> SignedInContent(user = uiState.user!!)
        else -> { /* idle */ }
    }
}

class SignInViewModel @Inject constructor(
    private val signInRepository: SignInRepository,
    private val sessionManager: SessionManager
) : ViewModel() {

    private val _uiState = MutableStateFlow(SignInUiState())
    val uiState: StateFlow<SignInUiState> = _uiState.asStateFlow()

    fun triggerSignIn() = _uiState.update { it.copy(pendingSignIn = true) }

    fun signIn(context: Context) {
        viewModelScope.launch {
            _uiState.update { it.copy(loading = true, pendingSignIn = false) }
            when (val result = signInRepository.attemptSignIn()) {
                is SignInResult.Password  -> sessionManager.signInWithPassword(
                    result.username, result.password
                )
                is SignInResult.Passkey   -> sessionManager.verifyAssertion(result.assertionJson)
                is SignInResult.Google    -> sessionManager.verifyGoogleIdToken(result.idToken)
                SignInResult.NoCredential -> _uiState.update { it.copy(
                    loading = false, noCredential = true
                )}
                SignInResult.Cancelled    -> _uiState.update { it.copy(loading = false) }
                is SignInResult.Error     -> _uiState.update { it.copy(
                    loading = false, error = result.cause.message
                )}
                SignInResult.Unknown      -> _uiState.update { it.copy(loading = false) }
            }
        }
    }
}
```

`NoCredentialException` is the expected branch on a new install before any credential has been saved. The app must respond with an explicit sign-up screen, not an error dialog. After a successful sign-up or sign-in, save the credential back with `CreatePasswordRequest` or `CreatePublicKeyCredentialRequest` so future launches hit the fast path.

> 🟡 *Verify option ordering against current `androidx.credentials` release notes: providers may weight the first listed option as the default prompt display.*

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

### Client-side registration ceremony in full

The stub above compresses three distinct steps. In a real flow the app must orchestrate the server challenge request, the credential creation, and the server attestation response:

```kotlin
// Step 1 — The server returns a WebAuthn PublicKeyCredentialCreationOptions JSON:
// {
//   "challenge": "YXNkZjEyMzQ...(base64url)...",
//   "rp": { "id": "yourdomain.com", "name": "Your App" },
//   "user": { "id": "dXNlci0xMjM...", "name": "alice@example.com", "displayName": "Alice" },
//   "pubKeyCredParams": [{ "type": "public-key", "alg": -7 }],
//   "authenticatorSelection": {
//     "residentKey": "required",
//     "userVerification": "required"
//   },
//   "timeout": 60000,
//   "attestation": "none"
// }

suspend fun fullPasskeyRegistration(
    context: Context,
    credentialManager: CredentialManager,
    serverApi: PasskeyApi
): PasskeyRegistrationResult {
    // Step 1: Fetch creation options from server (includes server-generated challenge).
    val creationOptionsJson = serverApi.beginRegistration()

    // Step 2: Ask the credential provider to create the key pair and an attestation.
    val createRequest = CreatePublicKeyCredentialRequest(
        requestJson = creationOptionsJson,
        // Prefer a credential that is immediately available for sign-in (no QR/BLE roaming).
        preferImmediatelyAvailableCredentials = false
    )

    val createResponse = try {
        credentialManager.createCredential(context, createRequest)
            as? CreatePublicKeyCredentialResponse
            ?: return PasskeyRegistrationResult.Failure("Unexpected credential type")
    } catch (e: CreatePublicKeyCredentialDomException) {
        // DomError codes: "InvalidStateError" means key already registered on this device.
        return PasskeyRegistrationResult.Failure("DOM error: ${e.domError.type}")
    } catch (e: CreateCredentialCancellationException) {
        return PasskeyRegistrationResult.Cancelled
    } catch (e: CreateCredentialException) {
        return PasskeyRegistrationResult.Failure(e.message ?: "Unknown")
    }

    // Step 3: Send the attestation response JSON back to the server.
    // registrationResponseJson contains clientDataJSON, attestationObject, credentialId.
    return serverApi.completeRegistration(createResponse.registrationResponseJson)
}

sealed interface PasskeyRegistrationResult {
    data object Success : PasskeyRegistrationResult
    data object Cancelled : PasskeyRegistrationResult
    data class Failure(val reason: String) : PasskeyRegistrationResult
}
```

`preferImmediatelyAvailableCredentials = true` restricts creation to a provider that can create the key immediately (no cross-device flow). Set `false` when you want to support USB security keys or cross-device registration; set `true` for the most common on-device passkey UX.

> 🟡 *Verify `CreatePublicKeyCredentialRequest` constructor parameters against current `androidx.credentials` release; the `preferImmediatelyAvailableCredentials` parameter was added in a later alpha.* in each ceremony

A passkey is only phishing-resistant if the server performs rigorous cryptographic verification. Trusting the client JSON without re-checking the fields listed below is equivalent to trusting a self-signed assertion.

**Registration ceremony — server checks:**

| Field | What to check |
|---|---|
| `type` in `clientDataJSON` | Must equal `"webauthn.create"` |
| `challenge` | Matches the server-issued challenge (single-use, not replayed) |
| `origin` | Must equal `https://yourdomain.com` (web) **or** `android:apk-key-hash:<base64url-sha256-of-signing-cert>` (Android) |
| `rpId` hash in `authData` | SHA-256 of the RP ID matches expected value |
| Credential ID | Not already registered to another user |
| Attestation (if required) | Format, statement, and trust path meet the RP policy |
| Public key | Stored in association with the user account and credential ID |

**Authentication ceremony — server checks:**

| Field | What to check |
|---|---|
| `type` in `clientDataJSON` | Must equal `"webauthn.get"` |
| `challenge` | Matches fresh server-issued challenge |
| `origin` and `rpIdHash` | Correct values (unchanged from registration) |
| Credential ID | Registered to the claimed user account |
| User-verification flag | Set if the flow required `userVerification: "required"` |
| Signature | Verifies over `rpIdHash ‖ flags ‖ counter ‖ clientDataHash` with stored public key |
| Sign counter | Strictly greater than stored value (synced passkeys may send 0; a decrease may indicate cloning) |

### Digital Asset Links binding

Android's credential providers verify that the app is the legitimate client for a given web RP ID via a `assetlinks.json` file hosted on the server at the path `.well-known/assetlinks.json`. The relation `delegate_permission/common.get_login_creds` is the specific permission that authorises passkey usage.

```json
[{
  "relation": [
    "delegate_permission/common.get_login_creds",
    "delegate_permission/common.handle_all_urls"
  ],
  "target": {
    "namespace": "android_app",
    "package_name": "com.example.app",
    "sha256_cert_fingerprints": [
      "AA:BB:CC:...(debug key SHA-256)...",
      "11:22:33:...(upload key SHA-256)...",
      "DD:EE:FF:...(Play app-signing key SHA-256)..."
    ]
  }
}]
```

The file must be served with `Content-Type: application/json`, must not redirect, and must be reachable without authentication. All three fingerprints are needed because Android validates the fingerprint of the installed APK signature, and Play App Signing re-signs your APK with a different key from your upload key.

To verify the binding before pushing to production:

```
https://digitalassetlinks.googleapis.com/v1/statements:list
  ?source.web.site=https://yourdomain.com
  &relation=delegate_permission/common.get_login_creds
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

### PKCE: why it closes the authorization-code interception attack

Without PKCE, any app that registers the same custom URI scheme on the device can receive the redirect and exchange the authorization code for tokens — the token endpoint has no way to distinguish the legitimate app from the attacker. PKCE closes this by binding the code to the app instance that started the flow:

```mermaid
sequenceDiagram
    participant App
    participant CustomTab as Custom Tab / Browser
    participant IdP
    participant Backend

    App->>App: Generate code_verifier (random 64 bytes)
    App->>App: code_challenge = BASE64URL(SHA-256(verifier))
    App->>App: Persist verifier + state before leaving process
    App->>CustomTab: /authorize?code_challenge=…&state=…
    CustomTab->>IdP: User authenticates
    IdP-->>CustomTab: Redirect: ?code=ABC&state=…
    CustomTab-->>App: App Link / custom scheme callback
    App->>App: Validate state matches stored value
    App->>Backend: POST /token { code, code_verifier, redirect_uri }
    Backend->>IdP: POST /token (or Backend directly to IdP)
    IdP->>IdP: SHA-256(verifier) == stored challenge?
    IdP-->>Backend: access_token / id_token / refresh_token
    Backend-->>App: App session tokens
```

1. Before opening the browser, the app generates a 43–128 character high-entropy random `code_verifier`.
2. It derives `code_challenge = BASE64URL(SHA-256(ASCII(code_verifier)))`.
3. The authorization request sends `code_challenge` and `code_challenge_method=S256`.
4. The token endpoint stores the challenge alongside the pending code, and accepts the code **only** with the original verifier. An interceptor that captured the redirect URI has the code but not the verifier, so token exchange fails.

```kotlin
object PkceGenerator {
    /**
     * Generates a cryptographically random code_verifier per RFC 7636 §4.1.
     * Length is 64 bytes → 86-character Base64URL (within the 43–128 requirement).
     */
    fun codeVerifier(): String {
        val bytes = ByteArray(64)
        SecureRandom().nextBytes(bytes)
        return Base64.encodeToString(bytes, Base64.URL_SAFE or Base64.NO_PADDING or Base64.NO_WRAP)
    }

    /** S256 code_challenge derived from the verifier per RFC 7636 §4.2. */
    fun codeChallenge(verifier: String): String {
        val digest = MessageDigest.getInstance("SHA-256")
            .digest(verifier.toByteArray(Charsets.US_ASCII))
        return Base64.encodeToString(digest, Base64.URL_SAFE or Base64.NO_PADDING or Base64.NO_WRAP)
    }
}
```

AppAuth for Android generates `code_verifier` and `code_challenge` automatically when you call `AuthorizationRequest.Builder.setCodeVerifier()` (no-arg version). The manual implementation above is useful for custom token endpoints or understanding the underlying mechanic.

### Full Custom Tabs launch and redirect handling

```kotlin
// Build the request and launch the Custom Tab:
fun launchAuthorizationRequest(activity: Activity, authState: AuthState) {
    val verifier  = PkceGenerator.codeVerifier()
    val challenge = PkceGenerator.codeChallenge(verifier)
    val state     = Base64.encodeToString(
        ByteArray(16).also { SecureRandom().nextBytes(it) },
        Base64.URL_SAFE or Base64.NO_PADDING or Base64.NO_WRAP
    )

    // Persist verifier + state before leaving the app:
    authState.pendingVerifier = verifier
    authState.pendingState    = state

    val authUri = Uri.parse("https://idp.example.com/oauth2/authorize").buildUpon()
        .appendQueryParameter("response_type",         "code")
        .appendQueryParameter("client_id",             BuildConfig.OAUTH_CLIENT_ID)
        .appendQueryParameter("redirect_uri",          "https://app.example.com/oauth/callback")
        .appendQueryParameter("scope",                 "openid profile email offline_access")
        .appendQueryParameter("state",                 state)
        .appendQueryParameter("code_challenge",        challenge)
        .appendQueryParameter("code_challenge_method", "S256")
        .appendQueryParameter("nonce",                 generateNonce())
        .build()

    CustomTabsIntent.Builder().build().launchUrl(activity, authUri)
}
```

```kotlin
// Manifest: OAuthRedirectActivity handles the verified App Link callback.
// android:launchMode="singleTask" ensures onNewIntent fires if the task is already running.
class OAuthRedirectActivity : AppCompatActivity() {

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        handleCallback(intent)
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handleCallback(intent)
    }

    private fun handleCallback(intent: Intent) {
        val code  = intent.data?.getQueryParameter("code")
        val state = intent.data?.getQueryParameter("state")
        val error = intent.data?.getQueryParameter("error")

        when {
            error != null -> {
                finishWithResult(OAuthResult.UserDenied(error))
            }
            code == null || state == null -> {
                finishWithResult(OAuthResult.Invalid)
            }
            state != authState.pendingState -> {
                // CSRF: state mismatch — do not proceed.
                finishWithResult(OAuthResult.StateMismatch)
            }
            else -> {
                // Token exchange must happen in a background context,
                // never on the UI thread. Delegate via an intent or ViewModel.
                TokenExchangeService.enqueue(code, authState.pendingVerifier!!)
                finishWithResult(OAuthResult.CodeReceived)
            }
        }
        finish()
    }
}
```

### Token exchange

The backend (not the Android app) should exchange the authorization code for tokens whenever possible. This keeps the client secret off the device entirely. If the Android app must exchange directly (e.g., AppAuth with a public client), it sends `code`, `code_verifier`, `redirect_uri`, and `client_id` to the token endpoint. The token endpoint verifies the verifier against the stored challenge before issuing tokens.

### Why WebView is unsafe for IdP login

| Issue | Consequence |
|---|---|
| App controls the WebView renderer | Can intercept form submissions, read typed credentials, and capture cookies. |
| No address bar | Users cannot confirm the origin; phishing apps use WebView deliberately. |
| No shared SSO cookies | Browser session cookies are invisible; users must re-authenticate on every launch. |
| IdP user-agent blocking | Google, Microsoft, Apple, and GitHub detect and block `WebView` user agents in OAuth flows. |
| Trains users to trust app-controlled login UIs | Undermines OS-level phishing warnings. |

Custom Tabs preserve all browser security properties — the URL bar, HTTPS indicator, safe-browsing warnings, and shared session cookies — while still launching inline from your app. The reduced visual customisation is intentional.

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

### Key-backed biometrics: full Keystore-bound flow

A biometric success callback with no `CryptoObject` is process-level control flow. Any code running in the same process — including a dynamically loaded library or a compromised dependency — can invoke the post-success function without going through the biometric check. Key-backed biometrics fix this at the hardware level: the `Cipher.doFinal()` call inside the critical operation physically cannot succeed unless KeyMint received a valid, recent authentication token from the biometric subsystem.

**Step 1 — Generate the Keystore key at feature-enrolment time:**

```kotlin
fun createBiometricKey(keyAlias: String) {
    val spec = KeyGenParameterSpec.Builder(
        keyAlias,
        KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
    )
        .setBlockModes(KeyProperties.BLOCK_MODE_CBC)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_PKCS7)
        .setKeySize(256)
        // Require the user to authenticate on every use (timeout = 0 seconds):
        .setUserAuthenticationRequired(true)
        .setUserAuthenticationParameters(0, KeyProperties.AUTH_BIOMETRIC_STRONG)
        // When true (the default), enrolling a new fingerprint/face invalidates the key:
        .setInvalidatedByBiometricEnrollment(true)
        .build()

    KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        .apply { init(spec) }
        .generateKey()
}
```

**Step 2 — Wrap a Cipher with the Keystore key and build the `CryptoObject`:**

```kotlin
fun buildEncryptCryptoObject(keyAlias: String): BiometricPrompt.CryptoObject {
    val keyStore = KeyStore.getInstance("AndroidKeyStore").also { it.load(null) }
    val key = keyStore.getKey(keyAlias, null) as SecretKey
    val cipher = Cipher.getInstance(
        "${KeyProperties.KEY_ALGORITHM_AES}/${KeyProperties.BLOCK_MODE_CBC}" +
        "/${KeyProperties.ENCRYPTION_PADDING_PKCS7}"
    )
    cipher.init(Cipher.ENCRYPT_MODE, key)
    return BiometricPrompt.CryptoObject(cipher)
}

fun buildDecryptCryptoObject(keyAlias: String, iv: ByteArray): BiometricPrompt.CryptoObject {
    val keyStore = KeyStore.getInstance("AndroidKeyStore").also { it.load(null) }
    val key = keyStore.getKey(keyAlias, null) as SecretKey
    val cipher = Cipher.getInstance(
        "${KeyProperties.KEY_ALGORITHM_AES}/${KeyProperties.BLOCK_MODE_CBC}" +
        "/${KeyProperties.ENCRYPTION_PADDING_PKCS7}"
    )
    cipher.init(Cipher.DECRYPT_MODE, key, IvParameterSpec(iv))
    return BiometricPrompt.CryptoObject(cipher)
}
```

**Step 3 — Show the prompt and use the unlocked Cipher:**

```kotlin
fun showBiometricUnlock(
    activity: FragmentActivity,
    cryptoObject: BiometricPrompt.CryptoObject,
    onUnlocked: (Cipher) -> Unit,
    onFailed: (Int, CharSequence) -> Unit
) {
    val executor = ContextCompat.getMainExecutor(activity)
    val prompt = BiometricPrompt(activity, executor,
        object : BiometricPrompt.AuthenticationCallback() {
            override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                // result.cryptoObject?.cipher is the hardware-unlocked Cipher.
                result.cryptoObject?.cipher?.let(onUnlocked)
                    ?: onFailed(-1, "CryptoObject unavailable")
            }
            override fun onAuthenticationError(code: Int, msg: CharSequence) = onFailed(code, msg)
            override fun onAuthenticationFailed() { /* partial attempt; prompt stays visible */ }
        }
    )
    val info = BiometricPrompt.PromptInfo.Builder()
        .setTitle("Authenticate to continue")
        .setSubtitle("Use your registered biometric")
        .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG)
        .setNegativeButtonText("Use password instead")
        .build()
    prompt.authenticate(info, cryptoObject)
}

// Encrypt a refresh token after successful authentication:
fun encryptWithUnlockedCipher(cipher: Cipher, plaintext: String): EncryptedBlob {
    val ciphertext = cipher.doFinal(plaintext.toByteArray(Charsets.UTF_8))
    return EncryptedBlob(ciphertext = ciphertext, iv = cipher.iv)
}

// Decrypt when re-authenticating:
fun decryptWithUnlockedCipher(cipher: Cipher, blob: EncryptedBlob): String =
    String(cipher.doFinal(blob.ciphertext), Charsets.UTF_8)

data class EncryptedBlob(val ciphertext: ByteArray, val iv: ByteArray)
```

**Step 4 — Handle `KeyPermanentlyInvalidatedException` after re-enrolment:**

Android invalidates the key when new biometrics are enrolled or all biometrics are removed (because `setInvalidatedByBiometricEnrollment(true)` is the default). The exception surfaces during `Cipher.init()`, not during authentication.

```kotlin
sealed interface CipherPrep {
    data class Ready(val cryptoObject: BiometricPrompt.CryptoObject) : CipherPrep
    data object KeyInvalidated : CipherPrep
}

fun prepareDecryptCipher(keyAlias: String, blob: EncryptedBlob): CipherPrep {
    return try {
        CipherPrep.Ready(buildDecryptCryptoObject(keyAlias, blob.iv))
    } catch (e: KeyPermanentlyInvalidatedException) {
        // The private key material is irrecoverably gone.
        // Delete the stored ciphertext and the key entry; re-enable after re-auth.
        deleteKeyEntry(keyAlias)
        clearStoredEncryptedBlob()
        CipherPrep.KeyInvalidated
    } catch (e: UnrecoverableKeyException) {
        deleteKeyEntry(keyAlias)
        clearStoredEncryptedBlob()
        CipherPrep.KeyInvalidated
    }
}

fun deleteKeyEntry(alias: String) {
    KeyStore.getInstance("AndroidKeyStore").also { it.load(null) }.deleteEntry(alias)
}
```

When `KeyInvalidated` is returned, show a re-enrolment screen that requires the user to verify their identity through an alternative factor (password, OTP) before regenerating the key and re-encrypting the token. Never silently degrade to a callback-only path.

**The distinction that matters:**

| Biometric usage | Enforcement boundary | Attacker model bypassed |
|---|---|---|
| Callback-only (no `CryptoObject`) | Android process boundary | Defeated by code-level hook or shell access |
| `CryptoObject` + Keystore key | Android KeyMint / Secure Element | Requires compromised hardware security module |

Even the strongest biometric check without a `CryptoObject` is a UI gate. If the guarded action is authorising a payment or decrypting a stored token, use the `CryptoObject` path.

⚠️ **Caveats & gotchas**
- A success callback without `CryptoObject` is only a UI gate; malware in your process can call the post-success function.
- Handle `KeyPermanentlyInvalidatedException` after new biometric enrollment when `setInvalidatedByBiometricEnrollment(true)` (the default) is set; recover by prompting re-enrollment or disabling the key-bound feature.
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
                // KEY CHECK: if the stored token has already changed since this 401
                // fired, another concurrent thread already refreshed successfully.
                // Re-use the new token rather than refreshing again (which would
                // consume the rotated refresh token and cause a second logout).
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

### Token storage decision

The right storage tier depends on the token's sensitivity, lifetime, and restore requirements.

| Token | Recommended storage | Rationale |
|---|---|---|
| Access token | In-memory (`StateFlow`, application-scoped object) | Short-lived; re-acquired from refresh; disk exposure unnecessary |
| Refresh token | DataStore + Tink AEAD, backup-excluded | Must survive process death; must not survive device wipe or backup |
| ID-token claims (display name, avatar URL) | Non-sensitive DataStore or in-memory | Not a security credential; verify server-side once |
| Session cookie (server-rendered apps) | `CookieManager` / OkHttp `CookieJar` | Managed by HTTP stack; must be cleared on logout |

`androidx.security:security-crypto` (`EncryptedSharedPreferences`, `EncryptedFile`) is on maintenance mode as of 2024 — no new features, and some wrapping approaches have known subtleties. Google's current guidance for new code is DataStore combined with Tink AEAD.

> 🟡 *Verify current `security-crypto` maintenance/deprecation status in the Jetpack release notes before starting a new project.*

```kotlin
// Minimal DataStore + Tink refresh-token store:
val Context.tokenDataStore: DataStore<Prefs> by dataStore(
    fileName = "session_tokens.pb",
    serializer = object : Serializer<Prefs> {
        private val aead: Aead = TinkConfig.run {
            register()
            val handle = KeysetHandle.generateNew(AeadKeyTemplates.AES256_GCM)
            handle.getPrimitive(Aead::class.java)
        }
        override val defaultValue: Prefs = Prefs.getDefaultInstance()
        override suspend fun readFrom(input: InputStream): Prefs =
            Prefs.parseFrom(aead.decrypt(input.readBytes(), byteArrayOf()))
        override suspend fun writeTo(t: Prefs, output: OutputStream) =
            output.write(aead.encrypt(t.toByteArray(), byteArrayOf()))
    }
)
```

Backup exclusion in `res/xml/data_extraction_rules.xml` (API 31+):

```xml
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="file" path="datastore/session_tokens.pb"/>
    </cloud-backup>
    <device-transfer>
        <exclude domain="file" path="datastore/session_tokens.pb"/>
    </device-transfer>
</data-extraction-rules>
```

For pre-API-31 devices add the equivalent `fullBackupContent` rule and set `android:allowBackup="false"` for the component if your policy requires it.

### Clock skew handling

Access tokens carry an `exp` claim in Unix epoch seconds. When the device clock is ahead of the server clock, tokens appear expired before the server considers them stale, causing spurious refresh calls. When it is behind, locally cached tokens are passed to the server past their true expiry, resulting in unexpected 401s.

Defensive strategies:

1. **Refresh early**: treat a token as expiring when it has fewer than `EXPIRY_BUFFER_SECONDS` (60 s is common) remaining according to the device clock.
2. **Honour server rejections unconditionally**: a 401 on a token that looks fresh from the device means the server disagrees; treat it as expiry and refresh rather than returning the cache.
3. **Server leeway**: most OIDC servers accept ±30–60 s clock difference. Do not assume more.

```kotlin
private const val EXPIRY_BUFFER_MS = 60_000L

fun isAccessTokenExpiringSoon(expirationTimeMs: Long?): Boolean {
    if (expirationTimeMs == null) return true
    return expirationTimeMs - System.currentTimeMillis() < EXPIRY_BUFFER_MS
}
```

The `TokenAuthenticator` already handles the live-401 path. A pre-flight interceptor checks `isAccessTokenExpiringSoon()` before sending the request, triggering a proactive refresh through the same single-flight `Mutex` to avoid racing the `Authenticator`.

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

## Logout and revocation done properly

Logout is not deleting one preference key. It is an idempotent state transition that touches every layer of the application that held account-scoped state. Partial logout — where the user believes they are signed out but a refresh token or cache is still valid — is a security defect, not a minor UX omission.

### The complete logout sequence

```mermaid
sequenceDiagram
    participant UI
    participant AuthRepo
    participant Server
    participant TokenStore
    participant WorkManager
    participant WebView
    participant CookieManager

    UI->>AuthRepo: logout()
    AuthRepo->>Server: POST /oauth2/revoke { token: refreshToken }
    Server-->>AuthRepo: 200 OK (or network failure — proceed anyway)
    AuthRepo->>TokenStore: clearAll()
    AuthRepo->>WorkManager: cancelAllWorkByTag("account_sync")
    AuthRepo->>WebView: WebStorage.getInstance().deleteAllData()
    AuthRepo->>CookieManager: CookieManager.getInstance().removeAllCookies(null)
    AuthRepo->>AuthRepo: clear in-memory access token
    AuthRepo-->>UI: emit SignedOut state
    UI->>UI: navigate to sign-in screen, clear back stack
```

### Code

```kotlin
class LogoutUseCase @Inject constructor(
    private val tokenStore: TokenStore,
    private val authApi: AuthApi,
    private val workManager: WorkManager,
    private val notificationManager: NotificationManager
) {
    suspend operator fun invoke(accountId: String) {
        // 1. Revoke on the server first (best-effort — do not block local logout on failure).
        try {
            val refresh = tokenStore.getRefreshToken(accountId)
            if (refresh != null) authApi.revokeToken(refresh)
        } catch (e: IOException) {
            // Log the failure; do not abort logout.
        }

        // 2. Wipe local token storage atomically.
        tokenStore.clearAccount(accountId)

        // 3. Cancel background work scoped to this account.
        workManager.cancelAllWorkByTag("account:$accountId")

        // 4. Clear notifications that may reveal account data.
        notificationManager.cancelAll()

        // 5. Clear WebView cookies and local storage (main thread required for CookieManager).
        withContext(Dispatchers.Main) {
            CookieManager.getInstance().apply {
                removeAllCookies(null)
                flush()
            }
            WebStorage.getInstance().deleteAllData()
        }

        // 6. Clear in-memory access token held by the networking layer.
        InMemoryTokenCache.clear(accountId)

        // 7. Emit signed-out state — the UI observes and navigates.
        SessionStateHolder.emit(SessionState.SignedOut(accountId))
    }
}
```

### Multi-account correctness

When the app supports multiple accounts, every piece of account-scoped state must be keyed by `accountId`:
- Token store entries (`tokenStore.clearAccount(accountId)` not `tokenStore.clearAll()`).
- WorkManager tags include the account ID so cancellation does not affect other accounts.
- Notification channels or notification IDs include the account ID.
- DataStore file paths or proto fields are keyed per account.

A common bug: a shared `Map<String, Any>` cache in a singleton ViewModel is not keyed by account and leaks data from the logged-out account to any newly signed-in account.

### Server-side revocation

The OAuth 2.0 Token Revocation endpoint (`RFC 7009`) accepts a `token` parameter with an optional `token_type_hint`. Revoke the **refresh token** (not the access token); revoking the refresh token typically invalidates the entire token family on most servers. If the server uses refresh-token rotation, the last-issued refresh token is the active one.

Revocation failing due to a network error is not a reason to skip local logout. Local logout must complete regardless; the server can enforce expiry independently.

### WebView and Custom Tabs cleanup

If your app has ever shown a WebView with IdP login pages or used Custom Tabs that set session cookies, those cookies persist in the app's cookie jar. `CookieManager.removeAllCookies()` clears them. `WebStorage.getInstance().deleteAllData()` removes IndexedDB and localStorage used by WebView pages. Both are needed only if WebView was used; a pure-Custom-Tabs flow uses the browser's cookie store (outside your process) and no explicit clear is needed in your app.

⚠️ **Caveats & gotchas**
- Logout must be idempotent: calling it twice on an already-signed-out account must not crash.
- Server revocation 4xx/5xx must not block local logout; log and continue.
- `CookieManager` requires the main thread.
- Clear push notification registration tokens only if they are per-account; shared device tokens should be re-subscribed after the next sign-in.
- WorkManager periodic work must use `cancelAllWorkByTag`; cancelling by unique name misses duplicates from earlier installs.

🧠 **Misconception:** Logout is calling `clearPreferences()` — no; it must revoke server tokens, cancel jobs, clear cookies, clear notifications, and wipe all account-scoped caches.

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

### MockWebServer scenarios for all critical auth paths

The test above verifies single-flight refresh under concurrency. Here are the other essential scenarios:

```kotlin
// Scenario: refresh token has expired — expect forced logout.
@Test
fun expiredRefreshTokenForcesLogout() = runTest {
    server.enqueue(MockResponse().setResponseCode(401))
    refreshServer.enqueue(MockResponse().setResponseCode(401)) // refresh rejected

    api.callA()

    assertTrue(sessionStore.isSignedOut)
    assertEquals(0, server.takeRequest().let { 1 }) // original call
}

// Scenario: access token expires between request build and send — expect transparent refresh + retry.
@Test
fun proactiveRefreshBeforeExpiredRequest() = runTest {
    sessionStore.setAccessTokenExpiry(System.currentTimeMillis() - 1_000) // already expired
    refreshServer.enqueue(MockResponse().setBody(refreshJson("T2", "R2")))
    server.enqueue(MockResponse().setBody("""{"status":"ok"}"""))

    val result = api.callA()

    assertEquals("ok", result.status)
    assertEquals(1, refreshServer.requestCount)
}

// Scenario: network offline during refresh — expect no crash and transient error.
@Test
fun networkOfflineDuringRefreshDoesNotCrash() = runTest {
    server.enqueue(MockResponse().setResponseCode(401))
    refreshServer.enqueue(
        MockResponse().setSocketPolicy(SocketPolicy.DISCONNECT_AT_START)
    )

    val result = runCatching { api.callA() }
    assertTrue(result.isFailure)
    assertFalse(sessionStore.isSignedOut) // should not log out on network error
}
```

### Fake credential providers for unit tests

`CredentialManager.getCredential()` requires a system service and an Activity context, making it untestable in pure unit tests. Extract an interface:

```kotlin
interface CredentialSource {
    suspend fun getCredential(context: Context, request: GetCredentialRequest): GetCredentialResponse
    suspend fun createCredential(context: Context, request: CreateCredentialRequest): CreateCredentialResponse
}

// Production:
class SystemCredentialSource @Inject constructor() : CredentialSource {
    private val manager = CredentialManager.create(context)
    override suspend fun getCredential(context: Context, request: GetCredentialRequest) =
        manager.getCredential(context, request)
    // ...
}

// Test fake:
class FakeCredentialSource(private val result: Credential) : CredentialSource {
    override suspend fun getCredential(context: Context, request: GetCredentialRequest) =
        GetCredentialResponse(result)
    // ...
}

// In a test:
val source = FakeCredentialSource(PasswordCredential("user@example.com", "hunter2"))
val repo   = SignInRepository(source, fakeServerApi)
val result = repo.attemptSignIn()
assertTrue(result is SignInResult.Password)
```

### Limits of biometric testing

| What can be tested | How |
|---|---|
| `BiometricPrompt` UI callback (success/error/cancel) | Android Emulator → Extended Controls → Fingerprint → Enrolled, then trigger auth |
| `BiometricManager.canAuthenticate()` return values | Emulator with no biometrics enrolled returns `BIOMETRIC_ERROR_NONE_ENROLLED` |
| `CryptoObject` creation and Cipher wrapping | Unit test with robolectric Keystore shadow |
| Actual KeyMint hardware authentication | Physical device only — cannot be faked in emulator or unit tests |
| `KeyPermanentlyInvalidatedException` | Physical device: enrol new fingerprint while test is running |

For automated CI, test everything up to the `CryptoObject` creation. Acceptance tests that verify end-to-end key-backed biometric behaviour require physical devices on a device farm.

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
| Token survives logout | clearPreferences missed storage layer | Use `LogoutUseCase` that wipes all: DataStore, memory cache, cookies, jobs |
| Passkey works on one device, fails on another | Play app-signing SHA-256 not in `assetlinks.json`; or RP ID mismatch | Add all signing cert fingerprints; double-check `rpId` in server challenge |
| `BiometricPrompt` returns `ERROR_HW_UNAVAILABLE` | Sensor temporarily busy or disabled | Check `BiometricManager.canAuthenticate()`; retry or fall back to device credential |
| Refresh loop: repeated logouts every ~60 minutes | Refresh token rotated; duplicate refresh uses old token; server rejects it | Add single-flight `Mutex` in `Authenticator`; check "already refreshed" by comparing token value |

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

**Q:** What is the difference between `GetGoogleIdOption` with `filterByAuthorizedAccounts(true)` vs `false`?  
**A:** `filterByAuthorizedAccounts(true)` returns only Google accounts already authorised for this app, enabling a fast one-tap re-sign-in. If no authorized accounts exist, the request throws `NoCredentialException`. `filterByAuthorizedAccounts(false)` shows all Google accounts on the device, including new ones, which is appropriate for an explicit "sign in with Google" button. A common pattern: first try `true`, fall back to `false` on `NoCredentialException` with a button press.

**Q:** How do you safely pass the `Activity` context to Credential Manager without leaking it?  
**A:** `getCredential()` needs the `Activity` for the bottom-sheet UI but must not be stored in a ViewModel or repository. The Compose idiom is to pass `LocalContext.current` from a `LaunchedEffect` driven by ViewModel state — the context is captured only for the duration of the coroutine. If using fragments, pass the `Activity` reference down through the call and do not store it beyond the scope. Because `getCredential` is a suspend function, it completes before the scope exits.

**Q:** When should `setAutoSelectEnabled(true)` be used in `GetGoogleIdOption`?  
**A:** Only when a single authorised account exists and the user experience calls for silent re-authentication — for example, re-launching after a cold start for a previously signed-in user. Auto-select skips the bottom sheet entirely. Do not enable it during an explicit sign-in flow triggered by a button press, because the user may want to choose a different account; the unexpected silent sign-in is confusing.

**Q:** Describe how token refresh interacts with WorkManager background sync tasks.  
**A:** WorkManager tasks that call authenticated APIs use the same OkHttp client (with the `Authenticator`) as foreground calls. A 401 in a background sync triggers the same single-flight refresh path. The challenge is that WorkManager may run multiple parallel workers; the `Mutex` inside `TokenAuthenticator` ensures only one refresh proceeds. On refresh failure the `Authenticator` returns `null`, WorkManager receives an `IOException` or 401 result, and the worker should return `Result.retry()` with exponential backoff — not `Result.failure()`, which would surface an error state to the user while they are not watching. After a forced logout from the foreground, any in-flight WorkManager tasks should be cancelled via `WorkManager.cancelAllWorkByTag("account:$accountId")` as part of the logout flow.

**Q:** Walk through exactly what happens during a concurrent-401 refresh stampede and how the Authenticator prevents it.  
**A:** Suppose requests A and B both return 401 carrying token T1. Both threads enter `authenticate()`, both read `oldToken = T1`, and both compete for the `refreshMutex`. Thread A wins, sees `session.accessToken == T1` (still the old value), calls the refresh endpoint, stores T2/R2, and releases the lock. Thread B then acquires the lock, reads `session.accessToken = T2`. Because `T2 != oldToken (T1)`, the `takeIf { it != oldToken }` guard returns T2 immediately — no second refresh is issued. Both requests retry with T2. Without this guard, thread B would still hold the old refresh token R1 (or a stale copy) and attempt to exchange it; the server has already rotated R1 → R2, so B's call fails with a 400, the `Authenticator` returns `null`, and the request fails — which is why refresh stampedes appear as sporadic logouts under concurrent API load.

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


