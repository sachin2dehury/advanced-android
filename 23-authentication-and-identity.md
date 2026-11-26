# 23 · Authentication & Identity

> Authentication on mobile is a negotiation between user patience, hostile clients, expiring tokens, process death, and identity-provider rules. Every design decision in this chapter reduces to one question: **what is the app allowed to assert, and what must the server prove for itself?** The app can improve UX and demonstrate possession of a key. It can never decide who the user is.

**In this chapter:**
[Definitions](#precise-definitions) · [Why it's hard](#why-mobile-auth-is-hard) · [Concepts](#auth-concepts) · [Credential Manager](#credential-manager) · [Passkeys](#passkeys-webauthn-and-fido2) · [Sign in with Google](#sign-in-with-google) · [Custom OAuth/OIDC](#custom-oauth-and-oidc-providers) · [PKCE](#pkce-mechanics) · [BiometricPrompt](#biometricprompt) · [Token storage](#token-storage) · [Token refresh](#token-refresh) · [Logout](#logout-and-revocation) · [Process death](#session-restoration-across-process-death) · [Other mechanisms](#other-identity-mechanisms) · [Enterprise](#enterprise-and-advanced-auth) · [Testing](#testing-auth) · [Failure modes](#auth-failure-mode-catalogue) · [Patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

| Honesty tag | Meaning in this chapter |
|---|---|
| ✅ Canonical | Verified against current official documentation or library source. |
| 🟢 Do this | Credential Manager, PKCE, Custom Tabs, `CryptoObject`-bound Keystore keys, single-flight refresh. |
| 🟠 Depends | Passkey-first vs password-first rollout, Firebase vs custom IdP, restore policy, multi-account. |
| 🔴 Deprecated / anti-pattern | Implicit grant, ROPC, WebView IdP login, legacy Google Sign-In, callback-only biometrics. |
| 🔵 Legacy | `AccountManager`, `EncryptedSharedPreferences`, Smart Lock for Passwords, One Tap. |
| 🟡 Approximate | Where an API surface is still moving and you must check release notes before shipping. |

> ⚠️ **Auth APIs move faster than any other area of Android.** Signatures in this chapter that could not be confirmed against a primary source at time of writing carry an explicit 🟡 marker. Treat those as shapes, not as copy-paste code.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Think of mobile authentication like checking into an international hotel:
> - **Sign-in (`ID Token` / Passkey assertion)** is showing your passport at the front desk once so the hotel verifies who you are.
> - **Access Token** is the plastic room keycard that expires after 15 minutes—you tap it on every elevator and door (`API call`), and keeping it in your pocket (`in-memory`) is fast and disposable.
> - **Refresh Token** is your signed hotel registration voucher locked inside the in-room wall safe (`Android Keystore` + encrypted `DataStore`). When your plastic keycard expires, you bring the voucher to the front desk (`Token Endpoint`) to print a fresh keycard without asking the guest to show their passport again.

| If you are new to mobile auth, start with this question | Jump to | Core rule to remember |
|---|---|---|
| *"How should a modern Android app sign users in?"* | [Credential Manager](#credential-manager) & [Passkeys](#passkeys-webauthn-and-fido2) | One bottom sheet handles passkeys, passwords, and Google Sign-In. |
| *"Why can't I just use a normal OAuth client secret?"* | [PKCE mechanics](#pkce-mechanics) | Every APK can be decompiled; PKCE replaces a static secret with a per-login cryptographic proof. |
| *"Where do I store tokens safely across process death?"* | [Token storage](#token-storage) | Access token in memory (`StateFlow`); refresh token AEAD-encrypted on disk, excluded from cloud backup. |
| *"Why do users get randomly logged out on flaky networks?"* | [Token refresh](#token-refresh) | Never confuse a network `IOException` with `400 invalid_grant`, and guard concurrent 401 refreshes with a `Mutex`. |

---

## Precise definitions

| Term | Precise definition | Informal gloss | Why it matters to a senior engineer |
|---|---|---|---|
| **Authentication** | Establishing *which* principal is making a request, to a stated level of assurance. | "Who are you?" | It produces an identity, not a permission. It always terminates on a server that trusts something other than the client's word. |
| **Authorization** | Deciding whether an authenticated (or anonymous) principal may perform a specific operation on a specific resource. | "May you do this?" | OAuth 2.0 is an **authorization** framework. Using it for authentication without OIDC on top is the single most common architectural error in this space. |
| **Identity** | The durable account record on your server that authentication resolves to. | "The row in `users`." | Google account, phone number and email are *identifiers*, not identity. Account linking and recycled phone numbers break any design that conflates them. |
| **Credential** | A secret or key material a principal holds: a password, a private key, a client certificate. | "The thing you have or know." | Credentials are what Credential Manager brokers. They are never sent to your server verbatim in a passkey flow. |
| **Assertion** | A signed, time-bounded statement about an authentication event, produced by an authenticator or IdP. | "Proof of a login that happened." | A WebAuthn assertion and an OIDC `id_token` are both assertions. Both are worthless until the *signature and claims* are verified server-side. |
| **Token** | A bearer artefact granting access for a bounded time and scope. Possession alone is sufficient to use it. | "The ticket." | Because possession is sufficient, storage and transport are the whole security story. |
| **Access token** | A token presented to a resource server to authorise API calls. Audience = the API. | "The API key for this session." | Short-lived by design. Persisting it to disk buys nothing and costs exposure. |
| **Refresh token** | A long-lived token presented only to the token endpoint to mint new access tokens. Audience = the authorization server. | "The renewal coupon." | The only long-lived secret on the device. It is the entire target of local-storage hardening. |
| **ID token** | An OIDC JWT asserting *who authenticated*, with `iss`, `aud`, `sub`, `exp`, `iat` and usually `nonce`. | "The identity receipt." | It is not an API credential. Sending it as a bearer token to your own API is a design smell unless your API explicitly validates it as such. |
| **JWT** | A base64url-encoded `header.payload.signature` triple. Signed (JWS), **not encrypted**, unless it is a JWE. | "A readable, signed blob." | Decoding is not verification. Anyone can mint a JWT whose payload says `admin: true`. |
| **Public client** | An OAuth client that cannot keep a secret — every installed mobile app. | "Anything shipped to a user." | Determines the whole flow: no client secret, PKCE mandatory. |
| **Relying Party (RP)** | In WebAuthn, the service a credential is scoped to, identified by an **RP ID** (a registrable domain). | "The site the passkey belongs to." | Phishing resistance *is* RP-ID scoping. On Android the app→RP-ID binding is `assetlinks.json`. |
| **Ceremony** | A protocol run spanning user, client and server — WebAuthn registration or authentication. | "One full round trip with a human in it." | The term exists because the human step is part of the security argument, not decoration. |
| **Step-up authentication** | Requiring a stronger or fresher factor for a specific sensitive operation. | "Confirm it's really you, now." | This is what `BiometricPrompt` is for. It is not initial sign-in. |
| **Single-flight** | A concurrency discipline where N concurrent callers needing the same result cause exactly one underlying operation. | "One refresh, everyone waits." | With rotating refresh tokens, violating this produces spurious logouts under load. |

---

## Why mobile auth is hard

### 1 · In one line
A mobile client is an untrusted computer you shipped to an adversary, with no storage the owner cannot eventually reach, a process the OS may kill at any moment, and a user who will abandon your product rather than type a password.

### 2 · The problem it solves
Server-side session design had a comfortable set of assumptions that mobile invalidates one by one. A web session is an opaque cookie the browser holds and the server owns; the browser enforces origin isolation; the session dies with the tab. On Android:

- There is no `HttpOnly`. Anything your process can read, a rooted device's owner can read.
- The process is killed by LMKD without warning, so "the session lives in a field" is not a design.
- Requests happen in the background, hours after the last UI interaction, when the access token has long expired and no human is present to re-authenticate.
- The web's redirect-based SSO model assumed one shared cookie jar. An app is not a browser and does not have one.

Every mechanism in this chapter — PKCE, passkeys, Keystore-bound keys, `Authenticator` refresh, Block Store — exists because one of those assumptions failed.

### 3 · Why it was designed this way
The forces are in direct tension, and the platform's answer is always to **move the trust decision off the device**:

| Force | Consequence you inherit |
|---|---|
| The device is not trusted | The server must independently verify every assertion. The app's opinion is advisory. |
| The device *is* the only place the user is | Possession proofs (passkeys, Keystore keys) must be hardware-backed to mean anything. |
| Users won't type | Credential Manager, autofill and federated sign-in exist to remove keystrokes, not to add security. |
| Processes die | Session state must be reconstructible from durable storage plus a server round trip. |
| Networks fail mid-flow | Every auth state machine needs an explicit "unknown" state that isn't "logged out". |

### 4 · 🏗️ How it works internally
Walk one concrete path — a background sync at 03:00 on a device that has been offline for six hours:

```mermaid
flowchart TD
  W["WorkManager worker wakes"] --> R["Repository builds request"]
  R --> I["OkHttp Interceptor attaches in-memory access token"]
  I -->|token is null - process was killed| L["Load session from durable store"]
  L --> D{"Refresh token present<br/>and decryptable?"}
  D -->|No| F["Emit SignedOut - worker returns success, no user-visible error"]
  D -->|Yes| X["Token endpoint: refresh"]
  X -->|200| S["Store rotated pair atomically, retry request"]
  X -->|400 invalid_grant| W2["Wipe session, emit SignedOut, cancel account work"]
  X -->|IOException| RT["Result.retry with backoff — do NOT log out"]
```

The three branches at the bottom are the whole design. Collapsing `invalid_grant` and `IOException` into one "refresh failed" path is how apps ship the classic "logs me out whenever I'm on the tube" bug. And the `L` step only works if the refresh token was written somewhere that survives process death but is *not* restored onto a different device — which is why backup exclusion is an auth concern, not a storage concern.

Note what is **absent**: at no point does the client decide the session is valid. A decryptable refresh token means "try", not "signed in".

### 5 · Example
```kotlin
// The auth state a mobile app actually needs. Three states is a bug; four is the minimum.
sealed interface AuthState {
    /** Cold start: durable store not yet read. UI shows a splash/skeleton, not a login screen. */
    data object Unknown : AuthState

    /** We hold credentials we believe are usable. Not a claim that the server agrees. */
    data class Authenticated(val accountId: String, val accessToken: String?) : AuthState

    /** Server explicitly rejected our refresh token (invalid_grant / revoked). Terminal. */
    data class SignedOut(val reason: SignOutReason) : AuthState

    /**
     * We have credentials but cannot currently reach the server. This is NOT SignedOut.
     * Conflating the two is the most common cause of "the app logs me out on the train".
     */
    data class Offline(val accountId: String) : AuthState
}

enum class SignOutReason { UserInitiated, RefreshRejected, PasswordChangedElsewhere, KeyInvalidated }
```

The `Offline` state is the one teams omit. Without it, the only vocabulary available for a network failure during refresh is `SignedOut`, and every tunnel becomes a logout.

### 6 · ⚠️ Caveats & gotchas
- **Root/`frida` is a real threat model for some apps and a distraction for others.** Deciding which you are is a product call; pretending obfuscation solves it is not.
- A device clock that is wrong by minutes will make locally-computed `exp` checks lie in both directions. Never treat the device clock as authoritative — see [Token refresh](#token-refresh).
- Android's cloud backup will happily carry a refresh token to a *different* device unless you exclude it. That is a session-fixation vector, not a convenience.
- "Remember me" and "keep me signed in" are different features. The first is an identifier hint, the second is a durable credential. Teams routinely ship the second while designing the first.
- Multi-user and work-profile devices run your app as separate UIDs with separate storage. A "global" session singleton is per-profile, which is usually right and occasionally surprising.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The app authenticates the user." | The app *collects* a proof. The server authenticates. On a rooted device the app's success callback is attacker-controlled. |
| "Obfuscation/root detection protects the token." | It raises cost, never sets a floor. Anything the process can decrypt, an attacker with the process can decrypt. Design so the stolen artefact is short-lived and revocable. |
| "HTTPS means the token is safe." | TLS protects it in flight. Every real incident in this area is about storage, logs, and backups. |
| "Sessions should survive forever so users never see a login screen." | A session that never ends cannot be revoked in any meaningful sense. Longevity is a risk budget, and it belongs to the server. |
| "If the user is signed in on the web, the app should be too." | Only if you share a browser session (Custom Tabs) or federate. An app has no access to the browser's cookie jar. |

### 8 · ✅❌ Pros & cons
This section frames the chapter rather than an API, so the trade table is about the *architectural choice* of pushing trust to the server:

| Dimension | ✅ Server-authoritative sessions | ❌ Cost |
|---|---|---|
| Revocation | Instant, global, per-device | Requires a token-state store the server must scale |
| Blast radius of a compromised device | One account, bounded by refresh-token lifetime | Requires rotation + reuse detection to be worth anything |
| Offline UX | Cached data still renders | Every screen needs a stale/unauthenticated variant |
| Latency | One extra round trip on cold start | Cold-start p95 grows; mitigate with optimistic rendering |
| Engineering complexity | State machine is explicit and testable | Four states, not two; every team under-scopes this |

### 9 · 🎯 When to use / avoid
| Situation | Approach | Use instead when… |
|---|---|---|
| Consumer app, any data worth protecting | Server-issued short access token + rotating refresh token | — |
| Purely local app (offline notes, calculator) | No auth at all; app-level PIN bound to Keystore if needed | You add sync — then you need real accounts |
| Content the user pays for | Server-side entitlement checks on every request | Never gate paid content client-side; see [20 · Firebase & Play](20-firebase-and-play-services.md) |
| Enterprise-managed device | OIDC + managed configuration + optional mTLS | Consumer flows when an EMM is present |
| "We'll add auth later" | Design the account model now; ship anonymous IDs that can be *upgraded* | Never retrofit multi-account onto a global singleton |

### 10 · 🔍 How to observe it
- Instrument the `AuthState` transition graph as a metric. Count `Authenticated → SignedOut(RefreshRejected)` separately from `Authenticated → Offline`. If the first spikes, you have a server or rotation bug; if the second does, you have a connectivity story to tell product.
- `adb shell am kill <package>` between screens to force process death and confirm restoration. See [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md).
- `adb shell bmgr backupnow <package>` then inspect the backup set to confirm no token material is included.
- Grep release logs and crash payloads for `Authorization`, `Bearer`, `eyJ` (the base64url prefix of every JWT header) — as a CI check, not a manual one.

### 11 · 📚 References
- Android security best practices: <https://developer.android.com/privacy-and-security/security-best-practices>
- Android security tips (storage, permissions, IPC): <https://developer.android.com/privacy-and-security/security-tips>
- OAuth 2.0 for Native Apps (RFC 8252) — the public-client constraint on installed apps: <https://datatracker.ietf.org/doc/html/rfc8252>
- OAuth 2.0 Security Best Current Practice (RFC 9700): <https://datatracker.ietf.org/doc/html/rfc9700>

---

## Auth concepts

### 1 · In one line
Use **OAuth 2.0 Authorization Code + PKCE** for delegation and **OIDC** on top when you need identity; ship no client secret; verify every token server-side.

### 2 · The problem it solves
Before OAuth, "let this app act as me" meant giving the app your password — the pattern now called ROPC. Every integration became a password-harvesting surface, and revoking one app meant changing your password everywhere. OAuth 2.0 replaced the password with a scoped, revocable, expiring token issued by an authorization server.

OAuth 2.0 alone, however, says nothing about *who* the user is. Apps inferred identity from "the token worked when I called `/userinfo`", which is forgeable by a malicious app that obtained a token for a different client. OIDC added a signed `id_token` with a fixed claim set and an audience, making identity a verifiable statement rather than an inference.

### 3 · Why it was designed this way
The grant-type zoo exists because 2012's browser and mobile constraints differed. Two of those grants are now 🔴 dead on mobile, and knowing *why* is standard senior interview material:

| Grant | Status on mobile | Why |
|---|---|---|
| Authorization Code + PKCE | 🟢 The only correct choice | The code arrives via redirect and is useless without the verifier; tokens never touch the URL bar, browser history, or `Referer`. |
| Implicit (`response_type=token`) | 🔴 Dead | Tokens are delivered in the URL **fragment** — leaked to browser history, extensions, and any app that can claim the redirect. No refresh tokens. Removed from OAuth 2.1 and RFC 9700. |
| Resource Owner Password Credentials (ROPC) | 🔴 Dead | The app sees the plaintext password, defeating the entire purpose of OAuth, blocking MFA and federated IdPs. Removed from OAuth 2.1. |
| Client Credentials | 🔴 Never on mobile | Requires a client secret; a public client cannot hold one. |
| Device Authorization Grant (RFC 8628) | 🟠 Correct for TV/Wear/no-browser | Not for phones — you have a browser, use it. |

The constraint that forced PKCE specifically: a public client cannot authenticate itself to the token endpoint, so the token endpoint had no way to tell the real app from an app that had intercepted the redirect. PKCE substitutes a **per-request** proof of possession for the missing **per-client** secret.

### 4 · 🏗️ How it works internally
The full identity handshake, and where each artefact is verified:

```mermaid
sequenceDiagram
    participant App
    participant Tab as Custom Tab
    participant IdP
    participant Backend
    App->>App: verifier = 64 random bytes; state, nonce = random
    App->>App: challenge = BASE64URL of SHA-256 over verifier
    App->>Tab: /authorize?response_type=code&code_challenge&state&nonce
    Tab->>IdP: user authenticates in browser session
    IdP-->>Tab: 302 redirect?code=…&state=…
    Tab-->>App: App Link callback
    App->>App: state == stored state? else abort CSRF
    App->>Backend: POST code, verifier, redirect_uri
    Backend->>IdP: POST /token with confidential client secret
    IdP->>IdP: SHA-256 over verifier == stored challenge?
    IdP-->>Backend: id_token + access_token + refresh_token
    Backend->>IdP: GET /.well-known/jwks.json keyed by kid
    Backend->>Backend: verify sig, iss, aud, exp, iat, nonce
    Backend-->>App: app session tokens
```

**JWT structure.** `header.payload.signature`, each segment base64url. The header carries `alg` and `kid`; `kid` selects the key from the IdP's JWKS. Verification order matters:

1. Split and parse — reject anything that is not exactly three segments.
2. Read `kid`, fetch the matching JWKS key (cached, refreshed on unknown `kid`).
3. **Verify the signature with an allow-list of algorithms.** Never trust `alg` from the token itself — the classic attack sets `alg: none` or downgrades RS256 to HS256 using the public key as the HMAC secret.
4. Only then read claims: `iss` exact-match, `aud` == your client ID, `exp`/`iat`/`nbf` with ≤60 s leeway, `nonce` == the one you generated.

Steps 3 and 4 in that order is the whole point. A library that decodes claims before verifying the signature has already lost.

**Token lifetimes** are a risk budget, not a UX setting:

| Artefact | Typical lifetime | Where it lives on Android | The bug people ship |
|---|---|---:|---|
| Authorization code | 30–60 s, single use | Never persisted; in flight only | Retrying the code after process recreation — codes are one-shot |
| Access token | 5–60 min | Memory only | Persisting it "so we don't refresh so often" |
| ID token | Minutes | Verify, extract claims, discard | Trusting the decoded payload in the app |
| Refresh token | Days–months, often rotating | Keystore-wrapped durable store, backup-excluded | Concurrent refresh → rotation → forced logout |

**Scopes** are authorization, not authentication. `scope=openid` is what turns an OAuth request into an OIDC one and is the reason you get an `id_token` at all. Requesting `offline_access` is what gets you a refresh token on most IdPs.

### 5 · Example
```kotlin
// What the CLIENT is allowed to do with an id_token: read non-authoritative display hints,
// after the server has already verified it. Never gate access on this.
private val json = Json { ignoreUnknownKeys = true }

@Serializable
data class IdTokenClaims(
    val sub: String,
    val email: String? = null,
    @SerialName("email_verified") val emailVerified: Boolean = false,
    val name: String? = null,
    val exp: Long,
    val aud: String,
    val iss: String
)

/**
 * DECODE ONLY. This performs no signature check and is deliberately named to say so.
 * Use it for rendering an avatar while the server round trip is in flight — nothing else.
 */
fun decodeIdTokenUnverified(idToken: String): IdTokenClaims? = runCatching {
    val parts = idToken.split('.')
    require(parts.size == 3) { "Not a JWS compact serialization" }
    val payload = Base64.decode(parts[1], Base64.URL_SAFE or Base64.NO_PADDING or Base64.NO_WRAP)
    json.decodeFromString<IdTokenClaims>(payload.toString(Charsets.UTF_8))
}.getOrNull()
```

The broken version this replaces, which shipped in more apps than anyone would like:

```kotlin
// 🔴 BROKEN — this is an authorization decision made from unverified attacker-controlled input.
fun isAdmin(idToken: String): Boolean =
    decodeIdTokenUnverified(idToken)?.email?.endsWith("@yourcompany.com") == true
```

An attacker mints `{"email":"ceo@yourcompany.com"}` with an empty signature and the app agrees. The fix is not "also check the signature in the app" — it is that the app must not make this decision at all. The server issues a session that already encodes the entitlement.

### 6 · ⚠️ Caveats & gotchas
- `aud` for a Google ID token verified by your backend is normally the **web/server** client ID, not the Android client ID. This mismatch is the most-reported "backend rejects a token that works fine on device" cause.
- `nonce` is only useful if you *generated* it and *check* it. A nonce echoed back but never compared is decoration.
- Refresh-token rotation with reuse detection means presenting an already-rotated token invalidates the whole family. That is a feature — and it is why [Token refresh](#token-refresh) must be single-flight.
- `sub` is unique per `(issuer, client)`. It is stable for your app, but the same human gets a different `sub` from a different IdP. Account linking is a server design problem you cannot defer.
- JWTs are not revocable by construction. If you need instant revocation you need either short lifetimes or a server-side lookup — pick deliberately.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "A JWT that decodes is a JWT that's valid." | Decoding is base64. Validity is a signature check plus five claim checks. |
| "OAuth 2.0 logs users in." | OAuth 2.0 authorises. OIDC — `scope=openid` plus a verified `id_token` — authenticates. |
| "PKCE is only needed if you don't have a client secret." | RFC 9700 recommends PKCE for **all** clients, confidential ones included. |
| "JWTs are encrypted so it's fine to put the user's email in them." | JWS is signed and world-readable. Anything in the payload is public to whoever holds the token. |
| "Longer access-token lifetimes mean fewer refreshes and better battery." | They mean a longer window in which a stolen token works. Refresh cost is one request per hour, not per call. |
| "We can skip `state` because we use PKCE." | Different attacks. PKCE binds the code to the client; `state` binds the *response* to the request the user started (CSRF). Both are required. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Authorization Code + PKCE + OIDC | ❌ Cost |
|---|---|---|
| Security | Codes are single-use and bound to the instance; tokens never enter the URL bar | Four moving parts (`state`, `nonce`, verifier, redirect) that must all be right |
| Interoperability | Every serious IdP speaks it; discovery document removes hand-configuration | Provider quirks in `offline_access`, rotation and revocation are real |
| Client complexity | AppAuth handles the protocol | +~200 KB and a persisted `AuthState` you must encrypt |
| Server complexity | JWKS caching, claim validation, token store | Real engineering; do not hand-roll the verifier |
| Revocation | Refresh-token revoke kills the family | Access tokens remain valid until `exp` unless you add introspection |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Any third-party or enterprise IdP | Implicit or ROPC grants | Authorization Code + PKCE, always |
| OIDC when you need a user identity | OAuth-only flows plus a `/userinfo` call as "login" | `scope=openid` and verify the `id_token` |
| Backend-mediated code exchange | Shipping a client secret to do it in-app | Public client + PKCE, or exchange on your server |
| Device Grant on Wear OS / TV | Device Grant on a phone | The system browser via Custom Tabs |
| Long-lived refresh with rotation | Long-lived *access* tokens | Short access token + single-flight refresh |

### 10 · 🔍 How to observe it
- Paste an `id_token` into your IdP's own token inspector, or run your backend verifier in a unit test with a deliberately mangled `aud` and confirm it fails closed.
- `curl https://idp.example.com/.well-known/openid-configuration` to read the real endpoints instead of hard-coding them; the same document tells you which `code_challenge_methods_supported` values exist.
- Log the *claim that failed* on the server (`aud_mismatch`, `exp`, `sig`), never the token. That one field turns a week of triage into a minute.
- MockWebServer with an expired-then-refreshed token — see [Testing auth](#testing-auth).

### 11 · 📚 References
- OAuth 2.0 (RFC 6749): <https://datatracker.ietf.org/doc/html/rfc6749>
- OAuth 2.0 for Native Apps (RFC 8252): <https://datatracker.ietf.org/doc/html/rfc8252>
- OAuth 2.0 Security BCP (RFC 9700): <https://datatracker.ietf.org/doc/html/rfc9700>
- JWT (RFC 7519): <https://datatracker.ietf.org/doc/html/rfc7519>
- OpenID Connect Core: <https://openid.net/specs/openid-connect-core-1_0.html>
- PKCE overview: <https://oauth.net/2/pkce/>
- Google ID token verification: <https://developers.google.com/identity/gsi/web/guides/verify-google-id-token>

---

## Credential Manager

### 1 · In one line
🟢 `androidx.credentials` is the single system-mediated entry point for passwords, passkeys and federated sign-in; the app declares which credential *types* it accepts and the OS plus the user's credential provider decides what to offer.

### 2 · The problem it solves
By 2022 an Android sign-in screen could plausibly need five mutually ignorant APIs: Smart Lock for Passwords for saved passwords, One Tap for a Google account chooser, `GoogleSignInClient` for the classic Google button, `Fido2ApiClient` for security keys, and the Autofill framework for the actual text fields. Each had its own result plumbing (`startIntentSenderForResult`, `onActivityResult`, `Task<T>`, callbacks), its own UI, and its own failure vocabulary. Users saw three different chrome styles on one screen; developers wrote three integration paths and tested one.

Worse, none of them could offer a passkey, because passkeys did not fit the "return me a username and password" shape any of them assumed.

### 3 · Why it was designed this way
**Fragmentation** is the driving force, and the design consequence is a *broker*, not a library:

| Constraint | Design consequence |
|---|---|
| Passkeys, passwords and federated tokens are structurally different | One request carrying a **list of options**; a polymorphic `Credential` result the app must branch on |
| Third-party password managers must be first-class | Providers are separate apps registered with the system; the app never talks to them directly |
| The app must not see credentials it wasn't offered | The UI is drawn by the system/provider, outside your process — you cannot style it, and that is the point |
| Must work below Android 14 | Jetpack library with a Play-services-backed backport for older API levels |

Because the UI is out-of-process, "no credential available" is a *normal outcome*, not an error — and that single fact is what most integrations get wrong.

### 4 · 🏗️ How it works internally
`CredentialManager.create(context)` returns an interface implementation that, on `getCredential`, marshals your `GetCredentialRequest` to the system credential service (or, below the framework version, to a Play-services-backed provider). The system queries every registered credential provider for candidate entries matching your declared options, aggregates them, and shows the bottom sheet. Your process is not involved in enumerating or displaying credentials — it receives only the one the user picked. ✅ Verified: the official sample passes an **Activity** context precisely so the selector launches in the same activity stack.

```mermaid
flowchart LR
  Repo[Your repository] -->|GetCredentialRequest| CM[CredentialManager]
  CM -->|Binder| Sys[System credential service]
  Sys --> P1[Google Password Manager]
  Sys --> P2[Third-party password manager]
  Sys --> P3[Platform passkey provider]
  P1 & P2 & P3 --> Sheet[System bottom sheet]
  Sheet -->|user picks one| CM
  CM -->|GetCredentialResponse.credential| Repo
  Repo --> Server[Your backend verifies]
```

The verified core surface:

| Call | Signature (✅ verified against the reference docs) |
|---|---|
| Create | `CredentialManager.create(context)` |
| Get | `suspend getCredential(context: Context, request: GetCredentialRequest): GetCredentialResponse` |
| Clear | `suspend clearCredentialState(request: ClearCredentialStateRequest)` |
| Password option | `GetPasswordOption()` |
| Passkey option | `GetPublicKeyCredentialOption(requestJson = …, clientDataHash = null)` |
| Request | `GetCredentialRequest(credentialOptions = listOf(…))` |
| Failure base | `GetCredentialException`, with `NoCredentialException` as the "nothing to offer" case |

`clearCredentialState` is the one most apps miss: it tells providers to drop the active credential session so the next `getCredential` shows the full set of options rather than fast-pathing the account the user just signed out of. ✅ It also accepts `ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL` to clear an on-device restore credential.

### 5 · Example
```kotlin
class SignInRepository @Inject constructor(
    private val credentialManager: CredentialManager,
    private val authApi: AuthApi
) {
    /**
     * [activity] — must be an Activity context. The system selector is launched into the
     * caller's activity stack; an Application context gives undefined UI behaviour.
     */
    suspend fun attemptSignIn(activity: Activity): SignInResult {
        val request = GetCredentialRequest(
            credentialOptions = listOf(
                GetPasswordOption(),
                GetPublicKeyCredentialOption(
                    requestJson = authApi.beginPasskeyAuthentication(),
                    clientDataHash = null // non-null only for browsers doing origin-based requests
                )
            )
        )

        return try {
            dispatch(credentialManager.getCredential(activity, request).credential)
        } catch (e: NoCredentialException) {
            // Expected on first launch. Show sign-up UI, NOT an error dialog.
            SignInResult.NoCredential
        } catch (e: GetCredentialCancellationException) {
            SignInResult.Cancelled
        } catch (e: GetCredentialException) {
            SignInResult.Error(e::class.simpleName ?: "GetCredentialException")
        }
    }

    private suspend fun dispatch(credential: Credential): SignInResult = when (credential) {
        is PasswordCredential ->
            authApi.signInWithPassword(credential.id, credential.password)
        is PublicKeyCredential ->
            authApi.completePasskeyAuthentication(credential.authenticationResponseJson)
        // Federated credentials arrive as CustomCredential; branch on the type string.
        is CustomCredential -> handleFederated(credential)
        else -> SignInResult.Unknown
    }
}

sealed interface SignInResult {
    data class Session(val accountId: String) : SignInResult
    data object NoCredential : SignInResult
    data object Cancelled : SignInResult
    data class Error(val exceptionType: String) : SignInResult
    data object Unknown : SignInResult
}
```

Note the shape of `dispatch`: every branch ends in a **server call**. `PasswordCredential` gives you a plaintext password that only your server can check; `PublicKeyCredential` gives you an assertion only your server can verify. Nothing here signs the user in locally.

Driving it from Compose, where `LocalContext.current` resolves to the host Activity:

```kotlin
@Composable
fun SignInScreen(viewModel: SignInViewModel = hiltViewModel()) {
    val activity = LocalContext.current as Activity
    val state by viewModel.uiState.collectAsStateWithLifecycle()

    LaunchedEffect(Unit) { viewModel.attemptSilentSignIn(activity) }

    when (state) {
        is SignInUiState.Loading -> FullScreenProgress()
        is SignInUiState.NeedsExplicitChoice -> ExplicitSignInOptions(
            onGoogle   = { viewModel.explicitGoogleSignIn(activity) },
            onPasskey  = { viewModel.registerPasskey(activity) },
            onPassword = viewModel::showPasswordForm
        )
        is SignInUiState.SignedIn -> SignedInContent()
    }
}
```

The `Activity` is passed **into** the call and never stored on the ViewModel. `getCredential` is a suspend function that completes before the composition leaves, so nothing outlives the screen.

### 6 · ⚠️ Caveats & gotchas
- ✅ Passing an `Application` context is documented as giving undefined UI-transition behaviour. Use the Activity.
- ✅ Sign in with Google via Credential Manager is documented as working on **Android 4.4 / API 19+**. Passkey support depends on the device having a credential provider that can create them, which in practice means modern devices and an up-to-date provider — 🟡 verify your own minimum against the `androidx.credentials` release notes rather than assuming a fixed API level.
- Cancel the coroutine and you cancel the UI. If you launch from a composition scope, a configuration change kills the selector mid-flow; use a ViewModel scope when the flow must survive rotation. ✅ This is called out in the official sample.
- `NoCredentialException` is thrown when the request's constraints match nothing — including when `filterByAuthorizedAccounts(true)` finds no previously authorised account. It is a UX branch.
- Save the credential *after* server success, not after the form submits. Saving on submit trains password managers with passwords your server rejected.
- 🟡 Option ordering may influence which entry a provider surfaces first. Verify against current release notes before relying on it.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Credential Manager authenticates the user." | It brokers a credential. Password → your server checks it. Passkey → your server verifies the assertion. Google → your server verifies the ID token. |
| "It replaces Autofill." | They are complementary and integrated: Credential Manager entries can appear in the autofill UI. Text fields still need `autofillHints` / `ContentType` semantics. |
| "`NoCredentialException` means something broke." | It means nothing matched. Show sign-up. Reporting it as a crash pollutes your error budget. |
| "I can customise the bottom sheet." | No. It is drawn out-of-process precisely so your app cannot influence what the user sees when choosing a credential. |
| "One call handles sign-in and sign-up." | Get and Create are separate APIs with separate UX. A combined 'auth button' that guesses is a worse experience than two explicit paths. |
| "Signing out means deleting my tokens." | Also call `clearCredentialState`, or providers may keep fast-pathing the account the user just left. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| UX | One consistent, system-drawn sheet across all credential types | Zero visual control; you cannot A/B the sheet |
| Code | One request/response shape replaces four legacy result plumbings | Result is polymorphic — an exhaustive `when` plus an `Unknown` branch is mandatory |
| Reach | Jetpack + backport covers old API levels for federated sign-in | Passkey capability varies by device and installed provider |
| Binary size | Small library; providers live in other apps | Federated options pull in an additional Google identity artifact |
| Error handling | Typed exception hierarchy | The hierarchy is large; catching `GetCredentialException` broadly hides real bugs |
| Testability | — | `CredentialManager` needs the system service; you must abstract it to unit test — see [Testing auth](#testing-auth) |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Every new sign-in and sign-up entry point | Legacy One Tap / Smart Lock / `GoogleSignInClient` | Credential Manager — the legacy APIs are 🔴 superseded |
| Offering password + passkey + Google in one sheet | Assuming the sheet always appears | Also render a persistent explicit button |
| Silent re-auth on cold start | Silent re-auth after an explicit sign-out | `clearCredentialState`, then explicit UI |
| Passkey upgrade prompts after password sign-in | Forcing passkey creation before you have fallback + support | Offer it; never require it |
| WebView-based apps | Assuming Credential Manager can't reach WebView content | It has documented WebView support |

### 10 · 🔍 How to observe it
- Log the **credential class name** and the **exception class name**, never payloads. `PasswordCredential`/`PublicKeyCredential`/`CustomCredential:<type>` is enough to diagnose most reports.
- Test the matrix that actually breaks: no provider installed, provider present but empty, multiple accounts, provider locked, passkey-only account, and a device with an old Play services version.
- `adb shell settings get secure autofill_service` and the system Passwords & accounts settings show which provider is active.
- Compare `filterByAuthorizedAccounts` true vs false on a device where the account exists but has never authorised your app — the difference is exactly `NoCredentialException` vs a populated sheet.

### 11 · 📚 References
- Credential Manager overview: <https://developer.android.com/identity/credential-manager>
- `CredentialManager` reference (verified signatures): <https://developer.android.com/reference/androidx/credentials/CredentialManager>
- `androidx.credentials` package summary: <https://developer.android.com/reference/androidx/credentials/package-summary>
- `NoCredentialException`: <https://developer.android.com/reference/androidx/credentials/exceptions/NoCredentialException>
- Release notes (check before shipping): <https://developer.android.com/jetpack/androidx/releases/credentials>
- Credential Manager in WebView: <https://developer.android.com/identity/sign-in/credential-manager-webview>
- Credential Manager + autofill: <https://developer.android.com/identity/autofill/credential-manager-autofill>
- Acting as a credential provider: <https://developer.android.com/identity/sign-in/credential-provider>

---

## Passkeys, WebAuthn and FIDO2

### 1 · In one line
A passkey is a **discoverable public-key credential scoped to a relying-party ID**: the private key never leaves the provider's secure storage, the server stores only a public key, and phishing fails because the credential refuses to sign for the wrong RP.

### 2 · The problem it solves
Passwords fail on four independent axes at once: they are reused across sites, phishable by anyone who can render a convincing login page, breachable in bulk from server-side databases, and miserable to type on a phone. Every mitigation layered on top — password rules, rotation policies, breach lists, SMS OTP — addresses one axis and worsens the UX on another.

FIDO2/WebAuthn removes three axes structurally. There is no shared secret to reuse, nothing to breach on the server, and the browser/OS refuses to produce an assertion for an origin that does not match the credential's RP ID, so a pixel-perfect phishing page gets nothing.

### 3 · Why it was designed this way
The **security** force dominates, with two hard constraints that shape the whole API:

- *The user must not be able to be tricked into using the credential elsewhere.* Hence RP-ID scoping enforced by the platform, not by the user's judgement, and hence the app→domain binding via Digital Asset Links.
- *The private key must be unextractable.* Hence generation inside the provider (secure hardware where available), and hence the app receiving only JSON — never key material.

The trade-off Google and FIDO accepted: **syncable** passkeys. A hardware-bound key that dies with the phone is unusable for consumers, so providers sync passkeys through the user's account. This weakens the "one device" story in exchange for making recovery possible at all, and it is why the sign counter is no longer a reliable clone detector.

### 4 · 🏗️ How it works internally
Two ceremonies. Both are "server issues a challenge, provider signs it, server verifies" — the difference is that registration creates a key pair and authentication uses one.

**Registration:**

```mermaid
sequenceDiagram
    participant App
    participant Server
    participant Provider as Credential provider / secure hardware
    App->>Server: begin registration (authenticated session or sign-up context)
    Server-->>App: PublicKeyCredentialCreationOptions JSON (challenge, rp, user, pubKeyCredParams)
    App->>Provider: createCredential(CreatePublicKeyCredentialRequest)
    Provider->>Provider: verify user (biometric/PIN), generate key pair, bind to rp.id
    Provider-->>App: registrationResponseJson (clientDataJSON + attestationObject)
    App->>Server: POST registration response
    Server->>Server: verify type=webauthn.create, challenge, origin, rpIdHash, credential-id uniqueness
    Server->>Server: store credentialId + public key + signCount against the account
    Server-->>App: registered
```

**Authentication:**

```mermaid
sequenceDiagram
    participant App
    participant Server
    participant Provider as Credential provider
    App->>Server: begin authentication - passkeys are discoverable
    Server-->>App: PublicKeyCredentialRequestOptions JSON with challenge and rpId
    App->>Provider: getCredential with GetPublicKeyCredentialOption
    Provider->>Provider: user verification; private key signs authenticatorData + clientDataHash
    Provider-->>App: authenticationResponseJson with clientDataJSON, authenticatorData, signature
    App->>Server: POST assertion
    Server->>Server: verify type=webauthn.get, challenge, origin, rpIdHash, UV flag, signature, signCount
    Server-->>App: session established
```

**The JSON field names** (✅ these are WebAuthn Level 3 spec terms, not Android inventions). Creation options carry `challenge`, `rp` (`id`, `name`), `user` (`id`, `name`, `displayName`), `pubKeyCredParams` (`{type: "public-key", alg: -7}` = ES256, `-257` = RS256), `authenticatorSelection` (`residentKey`, `userVerification`), `attestation`, `timeout`. The response carries `clientDataJSON` and `attestationObject` on registration; `clientDataJSON`, `authenticatorData`, `signature` and `userHandle` on authentication.

**What the server must verify — registration:**

| Check | Value |
|---|---|
| `type` in `clientDataJSON` | exactly `"webauthn.create"` |
| `challenge` | matches the server-issued, single-use challenge |
| `origin` | `https://yourdomain.com` for web, or `android:apk-key-hash:<base64url SHA-256 of signing cert>` for a native Android client |
| `rpIdHash` in `authenticatorData` | SHA-256 of your RP ID |
| Flags | UP set; UV set if you required `userVerification: "required"` |
| Credential ID | not already registered to another account |
| Attestation | only if your policy needs it — parse the `fmt`, validate the trust path |

**Authentication** repeats those with `type == "webauthn.get"`, adds a signature check over `authenticatorData ‖ SHA-256(clientDataJSON)` using the stored public key, and checks the sign counter. 🟡 On synced passkeys the counter is commonly always `0`; a *decrease* from a previously non-zero value is the only meaningful signal, and treating `0` as an error will break most consumer providers.

**Digital Asset Links.** The Android→RP-ID binding lives at `https://<rp-id>/.well-known/assetlinks.json`, and the relation that authorises credential use is ✅ `delegate_permission/common.get_login_creds`:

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
      "AA:BB:… debug key SHA-256 …",
      "11:22:… upload key SHA-256 …",
      "DD:EE:… Play App Signing key SHA-256 …"
    ]
  }
}]
```

All three fingerprints matter because the platform checks the fingerprint of the **installed** APK. Play App Signing re-signs your upload with a different key, so an `assetlinks.json` containing only the upload fingerprint produces the classic "works in internal testing, fails in production" report. The file must be served as `application/json`, over HTTPS, with no redirect and no authentication.

### 5 · Example
```kotlin
suspend fun registerPasskey(
    activity: Activity,
    credentialManager: CredentialManager,
    api: PasskeyApi
): PasskeyResult {
    // The server owns the challenge, the RP ID, the user handle and the algorithm list.
    // The client must not construct any of them.
    val creationOptionsJson: String = api.beginRegistration()

    val request = CreatePublicKeyCredentialRequest(requestJson = creationOptionsJson)

    return try {
        val response = credentialManager.createCredential(activity, request)
                as? CreatePublicKeyCredentialResponse
            ?: return PasskeyResult.Failure("unexpected-response-type")

        // registrationResponseJson carries clientDataJSON + attestationObject.
        api.completeRegistration(response.registrationResponseJson)
        PasskeyResult.Success
    } catch (e: CreateCredentialCancellationException) {
        PasskeyResult.Cancelled                  // user dismissed — offer again later, don't nag now
    } catch (e: CreateCredentialException) {
        // Includes the DOM-error subtype; "InvalidStateError" means this authenticator already
        // holds a credential for this account, which is a success-shaped outcome for the user.
        PasskeyResult.Failure(e::class.simpleName ?: "CreateCredentialException")
    }
}

sealed interface PasskeyResult {
    data object Success : PasskeyResult
    data object Cancelled : PasskeyResult
    data class Failure(val code: String) : PasskeyResult
}
```

> 🟡 *`CreatePublicKeyCredentialRequest` has additional optional constructor parameters (including one controlling whether only immediately-available credentials are acceptable, and one carrying a client data hash for browser-style origin requests), and `CreatePublicKeyCredentialDomException` exposes the WebAuthn DOM error type. Their exact names could not be confirmed against a primary source for this pass — verify against the current `androidx.credentials` release notes before relying on them.*

### 6 · ⚠️ Caveats & gotchas
- The RP ID must be a **registrable domain** you control, and it must match between the creation options, the request options, and `assetlinks.json`. `app.example.com` and `example.com` are different RP IDs; a passkey created for one will not be offered for the other.
- Asset-link verification is cached by the platform. Fixing a bad `assetlinks.json` does not immediately fix installed devices; test on a clean profile.
- Registration must happen inside an already-authenticated session (or an atomic sign-up). Letting an unauthenticated caller register a passkey against an account is account takeover.
- Do not require attestation unless you have a genuine policy reason and a trust store to validate against. Most consumer providers return `"none"`, and demanding more silently excludes them.
- Passkey **recovery** is the hard part, not registration. A user who loses their provider account loses every passkey in it. Ship a second factor path before you ship passkey-only accounts.
- Cross-device (QR/BLE) flows exist and are slower; if you optimise for the on-device case, make sure the fallback is still reachable.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "A passkey is a fingerprint." | The biometric unlocks the provider locally. The credential is an asymmetric key pair; the server never sees biometric data. |
| "Passkeys mean I don't need a server." | They need *more* server: challenge issuance, CBOR/COSE parsing, signature verification, credential lifecycle. Use a maintained WebAuthn library. |
| "The sign counter detects cloned credentials." | For hardware authenticators, sometimes. For synced passkeys it is usually 0 and detects nothing. |
| "Attestation proves the device is secure." | It proves an authenticator model, if you validate the trust path. Most consumer flows correctly ignore it. |
| "One passkey per account is enough." | Users have multiple devices and providers. Support multiple credentials per account and list them in settings. |
| "Passkeys are phishing-proof because users can't be tricked." | They are phishing-resistant because the *platform* refuses to sign for a mismatched RP ID. Remove that binding — e.g. a WebView login — and the property is gone. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Security | Phishing-resistant by construction; nothing breachable stored server-side | The guarantee depends entirely on correct server verification |
| UX | One tap plus a biometric; no typing, no OTP wait | New mental model; users ask "where is my password?" |
| Server cost | No password hashing, no breach-list checks | CBOR/COSE parsing, challenge store, credential lifecycle, support tooling |
| Client cost | Small — the app just forwards JSON | Two ceremonies, several new failure states, asset-link hosting and CI checks |
| Support load | Falls over time as adoption grows | Rises sharply at rollout: "it worked on my other phone" |
| Rollout risk | Additive — can coexist with passwords | Signing-key/asset-link mistakes only surface in production builds |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Consumer apps with a real account system | As the *only* factor before recovery is designed | Passkey + password or federated fallback |
| Upgrade prompt after a successful password sign-in | Blocking prompt on first launch | Offer after the user has value in the account |
| High-value accounts (finance, health) | Hand-rolled WebAuthn verification | A maintained server-side WebAuthn library |
| Apps that already own a web domain | Apps with no domain to bind an RP ID to | Federated sign-in via Credential Manager |
| Alongside Restore Credentials for device migration | Assuming a synced passkey exists on a new device | Always keep a non-passkey path reachable |

### 10 · 🔍 How to observe it
- Query the Digital Asset Links API for your domain and the `get_login_creds` relation and confirm every one of your signing fingerprints is listed. Do this in CI, not by hand.
- Server-side, log the *failed check name* (`challenge`, `origin`, `rpIdHash`, `signature`, `counter`) per failed ceremony. Without it, passkey failures are indistinguishable from each other.
- Test on: a clean device, a restored device, a device with a third-party provider, and a device with no provider.
- `adb shell pm get-app-links <package>` shows the platform's verification state for your domains, which is the same binding path asset links use.

### 11 · 📚 References
- Passkeys on Android: <https://developer.android.com/identity/passkeys>
- Credential Manager overview: <https://developer.android.com/identity/credential-manager>
- Restore Credentials (device migration): <https://developer.android.com/identity/sign-in/restore-credentials>
- Web Authentication Level 3 (field names, verification steps): <https://www.w3.org/TR/webauthn-3/>
- FIDO Alliance passkeys: <https://fidoalliance.org/passkeys/>
- Digital Asset Links: <https://developers.google.com/digital-asset-links>
- Asset Links getting started: <https://developers.google.com/digital-asset-links/v1/getting-started>

---

## Sign in with Google

### 1 · In one line
Request a Google ID token through Credential Manager, then **verify it on your server** — audience, issuer, expiry, signature and nonce — because everything the device tells you about the sign-in is unverified until then.

### 2 · The problem it solves
The legacy `GoogleSignInClient` conflated two different things: proving who the user is, and obtaining authorization to call Google APIs on their behalf. Apps that only wanted a login ended up requesting scopes, showing a consent screen listing permissions they never used, and handling `Task<GoogleSignInAccount>` plus `onActivityResult`. It also lived in its own UI, disconnected from the password and passkey flows on the same screen.

Splitting the two — Credential Manager for *authentication*, a separate authorization client for *API scopes* — makes the common case (just log me in) cheap and the rare case (read their Drive) explicit.

### 3 · Why it was designed this way
✅ The documented rationale for the current shape is UX symmetry plus recency assurance: a Google ID token can carry information about when the user last authenticated with Google on that device, which account-security systems can use as a risk signal. The design consequences:

| Constraint | Consequence |
|---|---|
| Sign-in must sit alongside passwords and passkeys | Google becomes one option in the same `GetCredentialRequest`, returned as a `CustomCredential` |
| The bottom sheet is dismissible and can be empty | ✅ Docs recommend implementing **both** the bottom sheet **and** a persistent "Sign in with Google" button |
| Accounts needing re-auth are excluded from the sheet | The button is the only way those users get back in |
| No Google account on the device at all | The sheet does not appear; the button lets the user add one |
| The client cannot be trusted | The ID token is a JWT for your **server** to verify, not a session |

### 4 · 🏗️ How it works internally
The federated option is not part of `androidx.credentials` itself — it ships in a Google identity artifact and is surfaced through the generic `CustomCredential` channel, identified by a type string. That indirection is what lets Credential Manager carry federated credentials from any provider without knowing about them.

```mermaid
sequenceDiagram
    participant App
    participant CM as CredentialManager
    participant GMS as Google identity provider
    participant Backend
    participant Google as Google JWKS
    App->>Backend: request a fresh nonce
    Backend-->>App: nonce (bound to a short-lived server record)
    App->>CM: GetCredentialRequest(googleIdOption with serverClientId + nonce)
    CM->>GMS: enumerate eligible Google accounts
    GMS-->>CM: bottom sheet; user picks an account
    CM-->>App: CustomCredential(type = google id token)
    App->>Backend: POST { idToken }
    Backend->>Google: fetch/cached JWKS by kid
    Backend->>Backend: verify sig, iss=accounts.google.com, aud=WEB client id, exp, nonce
    Backend-->>App: app session tokens
```

The two configuration knobs that decide the UX:

| Knob | `true` | `false` |
|---|---|---|
| Filter by authorized accounts | Only accounts that already authorised your app → instant re-sign-in; throws `NoCredentialException` if none | All Google accounts on the device → correct for an explicit button and for first-time sign-up |
| Auto-select | Skips the sheet entirely when exactly one eligible account exists | Always shows the chooser |

The idiomatic sequence: on cold start try filtered + auto-select for a silent return-user path; on `NoCredentialException`, fall back to the explicit button which requests unfiltered.

**Signing-key registration** is where release builds break. Google binds a client configuration to `(package name, signing certificate fingerprint)`. You have up to three certificates in play:

| Key | Where it comes from | Symptom if unregistered |
|---|---|---|
| Debug key | `~/.android/debug.keystore` | Sign-in fails only on developer machines |
| Upload key | Your CI keystore | Fails on internal-testing builds you upload but Play re-signs |
| Play App Signing key | Generated/held by Google Play | ✅ The classic "works in debug, fails in production" — the installed APK is signed by a key you never registered |

### 5 · Example
```kotlin
// Shape of the federated sign-in path. Google's ID-token option types live in the
// Google identity artifact, not in androidx.credentials itself.
suspend fun signInWithGoogle(activity: Activity, api: AuthApi): SignInResult {
    val nonce = api.freshNonce()  // server-generated, single-use, bound to a server record

    val option = buildGoogleIdOption(
        serverClientId = BuildConfig.GOOGLE_WEB_CLIENT_ID, // WEB client id, not the Android one
        filterByAuthorizedAccounts = true,                 // silent path first
        autoSelectEnabled = true,
        nonce = nonce
    )

    val response = try {
        CredentialManager.create(activity)
            .getCredential(activity, GetCredentialRequest(credentialOptions = listOf(option)))
    } catch (e: NoCredentialException) {
        return SignInResult.NoCredential   // → render the explicit button, unfiltered
    }

    val credential = response.credential as? CustomCredential
        ?: return SignInResult.Unknown

    val idToken = extractGoogleIdToken(credential)
        ?: return SignInResult.Unknown

    // The ONLY thing the client does with the token is post it. No decoding, no trust.
    return api.exchangeGoogleIdToken(idToken)
}
```

> 🟡 *`buildGoogleIdOption` and `extractGoogleIdToken` stand in for the Google identity library's option builder and ID-token credential parser. Those class and method names sit in a Google-owned artifact whose exact current surface could not be confirmed against a primary source in this pass — take the names from the Sign in with Google guide and pin them behind a single wrapper like this one so a rename touches one file.*

Server side, in pseudocode that maps to any JWT library:

```kotlin
// Backend. This is the step that actually authenticates the user.
fun verifyGoogleIdToken(idToken: String, expectedNonce: String): GoogleIdentity {
    val jws = jwtParser
        .keyLocator(googleJwksCache)                 // by `kid`; refresh on unknown kid
        .allowedAlgorithms("RS256")                  // never read `alg` from the token
        .requireIssuer("https://accounts.google.com")
        .requireAudience(WEB_CLIENT_ID)              // NOT the Android client id
        .clockSkewSeconds(60)
        .parseSignedClaims(idToken)

    require(jws.payload.nonce == expectedNonce) { "nonce mismatch — possible replay" }
    require(jws.payload.emailVerified) { "unverified email" }
    return GoogleIdentity(sub = jws.payload.sub, email = jws.payload.email)
}
```

### 6 · ⚠️ Caveats & gotchas
- 🔴 The legacy Google Sign-In SDK (`GoogleSignInClient`/`GoogleSignInOptions`) is deprecated and superseded by Credential Manager; Google published a dedicated migration guide and its own legacy documentation is now filed under `identity/legacy`. Smart Lock for Passwords and One Tap are likewise 🔵 superseded. Migrate rather than pinning an old Play services version.
- ✅ Register **all three** SHA-1/SHA-256 fingerprints (debug, upload, Play App Signing). The Play Console shows the app-signing certificate; copy it from there, not from your keystore.
- The `aud` your backend expects is normally the **web** client ID. Using the Android client ID here is the most common backend-rejection cause.
- Authentication ≠ authorization. An ID token does not let you call Drive or Gmail. Requesting API scopes is a separate authorization flow, and mixing them into sign-in resurrects exactly the UX problem the split was meant to fix.
- Brand verification affects what users see on the consent screen; unverified apps show a generic name. ✅ Documented as a prerequisite.
- `email` is not a stable key. Users change Google account emails. Key your account records on `sub`.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The device returned a token, so the user is authenticated." | The device returned bytes. Authentication happens when your server verifies the signature and claims. |
| "The Android client ID is the audience." | For a backend-verified flow it is the web/server client ID. |
| "Google Sign-In gives me access to their Google data." | It gives identity. API access is a separate authorization grant with its own consent. |
| "It broke in production, so Play Integrity or SafetyNet is blocking us." | Almost always an unregistered Play App Signing fingerprint. Check that first; SafetyNet was fully shut down in January 2025 and is not in this path. |
| "`filterByAuthorizedAccounts(false)` is a security downgrade." | It is a UX choice — it shows all device accounts so new users can sign up. Verification on the server is identical. |
| "Auto-select is a nice default." | It silently signs in without a chooser. Correct for return-user cold start; confusing when the user deliberately tapped a button. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Conversion | Near-zero-friction sign-up; no email verification round trip | Users without a Google account are excluded from that path |
| Reach | ✅ Documented support from API 19+ | Requires Play services; nothing on non-GMS devices |
| Security | Google carries MFA, risk signals and recency data you don't have to build | You inherit a dependency on another company's account lifecycle |
| Ops | No password storage, no reset flow, no breach exposure | Signing-key and client-ID configuration is a production-only failure mode |
| Migration | Sits in the same sheet as passwords and passkeys | Migrating off legacy GSI touches every sign-in call site |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Consumer apps wanting fast onboarding | As the only sign-in option | Also offer password/passkey/email |
| Bottom sheet **and** a persistent button | Bottom sheet only | ✅ Docs explicitly recommend both |
| Filtered + auto-select on cold start | Auto-select behind an explicit button tap | Unfiltered, no auto-select for explicit intent |
| Nonce on every request | Reusing or ignoring the nonce | Fresh server-generated nonce, checked server-side |
| Server-side verification with a Google library | Decoding the JWT in the app to get a user id | Post the token; let the server return the identity |

### 10 · 🔍 How to observe it
- Backend logs must name the failing claim (`aud`, `iss`, `exp`, `nonce`, `sig`). One field, most of your triage.
- Compare the SHA-256 in the Play Console's App Signing page against every fingerprint registered in the Google Cloud/Firebase console. Automate the comparison.
- Install the exact production artifact via internal app sharing (which is signed with the app-signing key) rather than a locally built APK — a locally built release APK does not reproduce the production signing identity.
- Log the credential type string returned for the federated option so a provider-side rename shows up as a metric, not a crash.

### 11 · 📚 References
- Sign in with Google on Android: <https://developer.android.com/identity/sign-in/credential-manager-siwg>
- Migrating from legacy Google Sign-In: <https://developer.android.com/identity/sign-in/legacy-gsi-migration>
- Legacy Google Sign-In documentation (now archived under `identity/legacy`): <https://developer.android.com/identity/legacy/gsi>
- Android Credential Manager (Google identity docs): <https://developers.google.com/identity/android-credential-manager>
- Verifying a Google ID token server-side: <https://developers.google.com/identity/gsi/web/guides/verify-google-id-token>
- Announcement of the legacy-API replacement: <https://android-developers.googleblog.com/2024/09/streamlining-android-authentication-credential-manager-replaces-legacy-apis.html>

---

## Custom OAuth and OIDC providers

### 1 · In one line
Use **AppAuth for Android** driving a **Custom Tab**; embedding the IdP's login page in a `WebView` is 🔴 wrong on security, SSO and compatibility grounds simultaneously.

### 2 · The problem it solves
Hand-rolling OAuth on Android means writing, and getting right: URL construction, `state` generation and comparison, PKCE, browser launching, redirect capture across process death, token exchange, error mapping, token refresh, and persistence of the resulting state. Every one of those has a documented failure mode; several are security-critical. AppAuth exists because that list is the same for every app and nobody should write it twice.

The WebView question has a separate history. WebView was the obvious choice in 2013 — you control the whole surface, you can capture the redirect trivially, and there's no app switch. Then IdPs discovered that a WebView login is indistinguishable, from the user's side, from a phishing screen that a malicious app drew. Google, Microsoft, Apple and GitHub now detect and block embedded user agents in OAuth flows.

### 3 · Why it was designed this way
RFC 8252 ("OAuth 2.0 for Native Apps") is the design document, and its central claim is that native apps should use the **system browser**, not an embedded one. The reasons compose:

| Property the system browser has | What you lose in a WebView |
|---|---|
| Visible, unspoofable origin in the URL bar | The user has no way to tell your login screen from a fake one |
| Shared cookie jar | No SSO — the user re-authenticates in every app, every time |
| Safe Browsing, HSTS, certificate UI | Nothing; you are the security UI |
| The app cannot read what's typed | The host app can trivially capture credentials |
| IdP policy compliance | Blocked user agent; the flow simply fails |

Custom Tabs were the reconciliation: a system-browser instance rendered *inline* from your app, keeping the cookie jar and the URL bar, giving up only visual customisation. Giving up that customisation is the security property, not a limitation.

### 4 · 🏗️ How it works internally
The redirect is the interesting part. There are two ways the authorization response gets back into your process, and they have different threat models:

| Redirect scheme | How it's claimed | Interception risk |
|---|---|---|
| Verified App Link (`https://app.example.com/callback`) | 🟢 Platform verifies your `assetlinks.json` before routing | Another app cannot claim it |
| Custom scheme (`com.example.app:/oauth2redirect`) | Any app declaring the same scheme is a candidate | 🟠 A malicious app can register the same scheme and receive the code |
| Loopback (`http://127.0.0.1:<port>`) | Local listener | Desktop pattern; not idiomatic on Android |

Custom-scheme interception is exactly the attack PKCE closes — the interceptor gets a code it cannot exchange. But `state` still matters, and a verified App Link is still strictly better because the redirect never reaches the attacker at all.

The second subtlety is **process death mid-flow**. The user leaves your app for the browser; the system may kill your process while they type their password. When the redirect arrives, your process is recreated. Anything you kept only in memory — the `code_verifier`, the `state`, the `nonce` — is gone, and the flow fails with a confusing "state mismatch". They must be persisted to durable storage *before* the browser is launched. This is the same class of problem as [07 · Lifecycle & process death](07-lifecycle-viewmodel-navigation.md), applied to a security-critical value.

```mermaid
flowchart LR
  A["Repository"] -->|persist verifier+state+nonce| S["Durable store (Encrypted)"]
  A -->|CustomTabsIntent| B["System browser"]
  B -->|user authenticates| I["IdP"]
  I -->|302 redirect| B
  B -->|App Link intent| R["Redirect Activity singleTask"]
  R -->|read verifier+state| S
  R -->|delegate| A
  A -->|POST /token| I
  A -->|persist AuthState| S
```

AppAuth's `AuthState` is the serialisable aggregate of "the last authorization response, the last token response, and any error" — it is the thing you persist, and it must be re-persisted after **every** token response because refresh rotation changes it.

### 5 · Example
```kotlin
// Redirect Activity. singleTask in the manifest so an already-running task gets onNewIntent
// rather than a second instance.
class OAuthRedirectActivity : AppCompatActivity() {

    private val pending: PendingAuthStore by lazy { PendingAuthStore(applicationContext) }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        handleCallback(intent)
    }

    override fun onNewIntent(intent: Intent) {
        super.onNewIntent(intent)
        setIntent(intent)
        handleCallback(intent)
    }

    private fun handleCallback(intent: Intent) {
        val data = intent.data
        val error = data?.getQueryParameter("error")
        val code = data?.getQueryParameter("code")
        val state = data?.getQueryParameter("state")

        // Read from durable storage: the process may have been recreated while the user
        // was in the browser, so an in-memory field would be null here.
        val expectedState = pending.state
        val verifier = pending.codeVerifier

        val outcome = when {
            error != null -> OAuthOutcome.Denied(error)
            code == null || state == null -> OAuthOutcome.Malformed
            expectedState == null || verifier == null -> OAuthOutcome.NoPendingFlow
            // Constant-time compare: state is a secret-ish value compared against attacker input.
            !MessageDigest.isEqual(state.toByteArray(), expectedState.toByteArray()) ->
                OAuthOutcome.StateMismatch
            else -> OAuthOutcome.Code(code, verifier)
        }

        pending.clear()                       // single-use, whatever happened
        AuthResultBus.publish(outcome)        // token exchange happens off the UI thread
        finish()
    }
}

sealed interface OAuthOutcome {
    data class Code(val code: String, val verifier: String) : OAuthOutcome
    data class Denied(val error: String) : OAuthOutcome
    data object Malformed : OAuthOutcome
    data object NoPendingFlow : OAuthOutcome
    data object StateMismatch : OAuthOutcome
}
```

Launching the flow, with the persist-before-leaving discipline made explicit:

```kotlin
fun startAuthorization(activity: Activity, pending: PendingAuthStore) {
    val verifier = Pkce.codeVerifier()
    val state = Pkce.randomUrlSafe(16)
    val nonce = Pkce.randomUrlSafe(16)

    pending.save(verifier = verifier, state = state, nonce = nonce)  // BEFORE launching

    val authUri = Uri.parse("https://idp.example.com/oauth2/authorize").buildUpon()
        .appendQueryParameter("response_type", "code")
        .appendQueryParameter("client_id", BuildConfig.OAUTH_CLIENT_ID)
        // A verified App Link, not a custom scheme: another app cannot claim it.
        .appendQueryParameter("redirect_uri", "https://app.example.com/oauth/callback")
        .appendQueryParameter("scope", "openid profile email offline_access")
        .appendQueryParameter("state", state)
        .appendQueryParameter("nonce", nonce)
        .appendQueryParameter("code_challenge", Pkce.challengeS256(verifier))
        .appendQueryParameter("code_challenge_method", "S256")
        .build()

    CustomTabsIntent.Builder()
        .setShowTitle(true)
        .build()
        .launchUrl(activity, authUri)
}
```

> 🟡 *AppAuth's own types — `AuthorizationServiceConfiguration`, `AuthorizationRequest.Builder`, `AuthorizationService`, `AuthState`, `AuthorizationResponse.fromIntent` — are stable and widely used, but their current signatures were not confirmed against a primary source in this pass. The manual construction above is shown because it makes the security-relevant steps visible; in production prefer AppAuth, which does all of this plus discovery, token exchange and `AuthState` bookkeeping.*

### 6 · ⚠️ Caveats & gotchas
- Persist `code_verifier`, `state` and `nonce` to disk before launching the browser, and treat them as single-use. Encrypt them if your threat model includes a rooted device; delete them on completion either way.
- `AuthState` must be re-persisted after every token response, not only after the first. Rotation means the copy on disk goes stale in seconds.
- Prefer the discovery document (`/.well-known/openid-configuration`) over hard-coded endpoints — IdPs move them, and hard-coding turns a server-side migration into an app release.
- `launchMode="singleTask"` on the redirect Activity, and handle both `onCreate` and `onNewIntent`. Missing `onNewIntent` produces "the callback only works on a cold start".
- If you must use a custom scheme, make it your package name (`com.example.app:/…`) and rely on PKCE + `state`. Do not use a generic scheme like `myapp://`.
- The Custom Tab can be dismissed by the user with no callback at all. Your state machine needs a "flow abandoned" branch driven by lifecycle, not by a result.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "WebView gives more control, so it's the better engineering choice." | It removes every browser security property and is blocked by major IdPs. It is the one place where less control is the feature. |
| "Custom Tabs are just a WebView with a URL bar." | They are a system-browser instance with the browser's cookie jar, Safe Browsing and certificate handling. Your process cannot read their DOM. |
| "PKCE makes custom schemes safe." | It makes the intercepted *code* useless. The attacker still learns that a login happened and can mount UX attacks. Verified App Links avoid the interception entirely. |
| "`state` is optional now." | `state` is CSRF protection for the response; PKCE is proof-of-possession for the code. Neither substitutes for the other. |
| "AppAuth is only for OIDC." | It implements plain OAuth 2.0 too; OIDC discovery and `id_token` handling are additions on top. |
| "I can do the token exchange on the UI thread since it's just one call." | It is network I/O in an Activity that may be finishing. Hand the code to a scoped background component. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ AppAuth + Custom Tabs | ❌ Cost |
|---|---|---|
| Correctness | RFC 8252-conformant; PKCE, `state`, discovery handled | You still own persistence and the redirect Activity |
| SSO | Shares the browser session — one login across your apps and the web | An app switch is visible to the user |
| Compatibility | Works with every conformant IdP | Some enterprise IdPs still ship WebView-only quirks |
| Binary size | Small library plus `androidx.browser` | Two more dependencies than "just a WebView" |
| UX control | Toolbar colour, share/menu items | Cannot restyle the page or hide the URL |
| Debuggability | Real browser devtools over `chrome://inspect` | Failures inside the IdP's page are outside your logs |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Any third-party or enterprise OIDC provider | `WebView` for IdP login | Custom Tabs, always 🔴 |
| Verified App Links for the callback | Generic custom schemes | `https://` App Link, or package-name-scoped scheme |
| Backend-mediated code exchange | Shipping a client secret | Public client + PKCE |
| Discovery document | Hard-coded endpoints | `/.well-known/openid-configuration` |
| AppAuth | Hand-rolled OAuth in a new project | AppAuth; hand-rolling is only defensible for a non-conformant IdP |

### 10 · 🔍 How to observe it
- `adb shell am start -W -a android.intent.action.VIEW -d "https://app.example.com/oauth/callback?code=x&state=y"` — proves the redirect routes to your Activity without running the whole flow.
- `adb shell pm get-app-links <package>` reports the verification state for each declared host. `verified` is the only acceptable value.
- Enable "Don't keep activities" in developer options and run the full flow. If it breaks, your verifier/state persistence is in memory.
- `chrome://inspect` attaches devtools to the Custom Tab, which is how you diagnose IdP-side errors you otherwise only see as a generic redirect failure.
- Your IdP's own admin logs name the exact rejection (`redirect_uri_mismatch`, `invalid_grant`) far more precisely than the client ever will.

### 11 · 📚 References
- AppAuth for Android: <https://github.com/openid/AppAuth-Android>
- AppAuth project: <https://appauth.io>
- OAuth 2.0 for Native Apps (RFC 8252) — external user-agent and redirect handling: <https://datatracker.ietf.org/doc/html/rfc8252>
- Android Custom Tabs: <https://developer.chrome.com/docs/android/custom-tabs>
- Verifying App Links: <https://developer.android.com/training/app-links/verify-android-applinks>
- Deep links and App Links: <https://developer.android.com/guide/navigation/design/deep-link>

---

## PKCE mechanics

### 1 · In one line
`code_challenge = BASE64URL(SHA-256(code_verifier))` sent at `/authorize`, `code_verifier` sent at `/token` — a per-request proof of possession that makes a stolen authorization code worthless.

### 2 · The problem it solves
Before PKCE (RFC 7636, 2015), the authorization code flow on mobile had a hole with no clean fix. The code arrives via a redirect URI. On Android, a custom URI scheme is claimed by declaration, not by ownership — any installed app can declare `com.example.app` in an intent filter. If two apps claim it, the system may route the redirect to the wrong one, or present a chooser the user clicks through.

A confidential client would be safe: the token endpoint requires the client secret, which the attacker doesn't have. A mobile app is a public client. The secret, if shipped, is in the APK, and extracting it is a `unzip` and a `strings` away. So the token endpoint had no way to distinguish the real app from the interceptor.

### 3 · Why it was designed this way
PKCE substitutes a **per-authorization** secret for the missing **per-client** secret. The design constraints that produced its exact shape:

| Constraint | Design answer |
|---|---|
| The client can't hold a long-lived secret | Generate a fresh one per authorization request |
| The secret must not travel in the (interceptable) redirect | Send only its hash on the way out; send the secret only on the direct, TLS-protected token call |
| The authorization server must be stateless-ish about it | Store the challenge alongside the pending code; compare on redemption |
| Must work where SHA-256 is unavailable | A `plain` method exists — and is 🔴 pointless, because `plain` puts the verifier in the interceptable request |
| Must not break existing servers | Purely additive parameters |

The asymmetry is the whole trick: the hash goes out through the untrusted channel, the preimage goes out through the trusted one.

### 4 · 🏗️ How it works internally
```mermaid
sequenceDiagram
    participant App
    participant Evil as Malicious app
    participant Tab as Custom Tab
    participant IdP

    App->>App: verifier = 43–128 chars of high entropy
    App->>App: challenge = BASE64URL of SHA-256 over ASCII verifier
    App->>Tab: /authorize?code_challenge=challenge&code_challenge_method=S256
    Tab->>IdP: user authenticates
    IdP->>IdP: store code to challenge mapping with S256
    IdP-->>Tab: redirect ?code=ABC
    Tab-->>Evil: redirect intercepted via custom-scheme collision
    Evil->>IdP: POST /token with code=ABC and no verifier
    IdP-->>Evil: 400 invalid_grant
    Tab-->>App: redirect also/instead delivered
    App->>IdP: POST /token with code=ABC and code_verifier=verifier
    IdP->>IdP: BASE64URL of SHA-256 over verifier == stored challenge?
    IdP-->>App: tokens
```

#### 🔍 Step-by-Step Dry Run: PKCE vs. Custom-Scheme Interception

| Step | Actor | State / Payload | Why the Invariant Holds |
|---:|---|---|---|
| **1** | **Legitimate App** | Generates `verifier = "dBjftJeZ4CVP..."` (`32 random bytes`); persists to encrypted store before launching browser. | Survives process death while user is in the Custom Tab. |
| **2** | **Legitimate App** | Computes `challenge = BASE64URL(SHA256(verifier))` = `"E9Melhoa2Owv..."` and sends only `challenge` in `/authorize`. | Even if an attacker snoops the URL, SHA-256 is one-way; `verifier` cannot be reversed. |
| **3 (Attack path)** | **Malicious App** | Intercepts `myapp://callback?code=AUTH_99` via custom-scheme collision and calls `POST /token` with `code=AUTH_99`. | Fails with `400 invalid_grant` because attacker does not possess `verifier`. |
| **4 (Happy path)** | **Legitimate App** | Receives `code=AUTH_99` (ideally via verified App Link so step 3 cannot even intercept), loads `verifier` from store, and calls `POST /token` over TLS with `code=AUTH_99` + `code_verifier`. | IdP hashes `code_verifier`, matches `"E9Melhoa2Owv..."`, and issues tokens. |

**Exactly which attack it closes:** *authorization code interception* — an attacker who observes or captures the redirect (a colliding custom scheme, a logged URL, a shoulder-surfed deep link) cannot redeem the code, because redemption additionally requires a value that only ever travelled over the direct client→token-endpoint TLS connection.

**What it does not close:** an attacker who compromises the *device* and reads your persisted verifier; a malicious app that phishes the user in its own UI; CSRF against the redirect (that is `state`); and a compromised token endpoint. PKCE is one narrow, important guarantee.

**Parameter rules from RFC 7636.** The verifier is 43–128 characters from the unreserved set `[A-Za-z0-9-._~]`; `BASE64URL` here means base64url **without padding**. `S256` is mandatory-to-implement for servers and mandatory-to-use for clients that can compute SHA-256 — which is every Android device.

### 5 · Example
```kotlin
object Pkce {
    /**
     * RFC 7636 §4.1 — 64 random bytes yields an 86-character unpadded base64url string,
     * comfortably inside the 43..128 range and well above the 256-bit entropy floor.
     * URL_SAFE + NO_PADDING + NO_WRAP is exactly the "base64url, no padding, one line" the
     * spec requires; forgetting NO_WRAP inserts a newline and every request 400s.
     */
    fun codeVerifier(): String = randomUrlSafe(64)

    /** RFC 7636 §4.2 — S256. The verifier is hashed as ASCII, not UTF-16 or platform default. */
    fun challengeS256(verifier: String): String {
        val digest = MessageDigest.getInstance("SHA-256")
            .digest(verifier.toByteArray(Charsets.US_ASCII))
        return Base64.encodeToString(digest, BASE64_FLAGS)
    }

    fun randomUrlSafe(byteCount: Int): String {
        val bytes = ByteArray(byteCount).also { SecureRandom().nextBytes(it) }
        return Base64.encodeToString(bytes, BASE64_FLAGS)
    }

    private const val BASE64_FLAGS = Base64.URL_SAFE or Base64.NO_PADDING or Base64.NO_WRAP
}
```

The three bugs this replaces, all of which have shipped:

```kotlin
// 🔴 1. Padding and line wrapping left on — server sees "abc=\n" and rejects the challenge.
Base64.encodeToString(digest, Base64.URL_SAFE)

// 🔴 2. Hashing the challenge instead of the verifier, or sending the verifier as the challenge.
//       Works against a server that doesn't enforce S256; fails against one that does.
val challenge = Pkce.challengeS256(Pkce.challengeS256(verifier))

// 🔴 3. Verifier held only in memory. Process death during the browser step loses it and the
//       user sees "sign-in failed" with no explanation. Persist before launching.
private var verifier: String? = null
```

Verifying your implementation against the spec's own test vector is a two-line unit test and worth writing:

```kotlin
@Test fun `S256 matches RFC 7636 appendix B vector`() {
    val verifier = "dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk"
    assertEquals("E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM", Pkce.challengeS256(verifier))
}
```

### 6 · ⚠️ Caveats & gotchas
- `Base64.NO_WRAP` is not optional. Android's `Base64` inserts line breaks by default, and a wrapped challenge is a silent, hard-to-read 400.
- Hash the ASCII bytes. The verifier alphabet is ASCII-only, so `US_ASCII` and `UTF_8` agree — but being explicit documents the spec requirement.
- `code_challenge_method=plain` defeats the purpose: the verifier itself goes through the interceptable channel. If a server only supports `plain`, that is a finding, not a configuration.
- The verifier is single-use and flow-scoped. Reusing one across flows, or leaving it on disk after completion, converts a transient secret into a persistent one.
- Some IdPs require PKCE only for public clients and silently ignore the parameters otherwise — meaning a misimplemented challenge passes in staging. Test against a server with PKCE enforced.
- `SecureRandom()` with no seeding is correct on Android. Seeding it yourself, or using `Random`, is a downgrade.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "PKCE replaces the client secret." | It replaces the *purpose* the secret served for public clients. Confidential clients should use both — RFC 9700 recommends PKCE for all clients. |
| "PKCE and `state` are redundant." | PKCE binds the code to the requesting instance. `state` binds the response to the request. Different attacks; both required. |
| "PKCE encrypts the authorization code." | Nothing is encrypted. The code is still a bearer value in the redirect; PKCE makes it non-redeemable without the verifier. |
| "The verifier can be derived from the challenge." | Only by inverting SHA-256. That is the security argument. |
| "A 43-character verifier is fine because the spec allows it." | The spec's minimum is a length, not an entropy floor. 43 characters of low entropy is guessable; use 32+ random bytes. |
| "AppAuth does PKCE, so I don't need to understand it." | You still choose the redirect scheme and own the persistence, and both are where PKCE deployments actually fail. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Security | Closes code interception completely, for free | Narrow: does nothing about a compromised device |
| Cost | One SHA-256 and 64 random bytes per flow — microseconds | Adds a value that must survive process death |
| Compatibility | Additive parameters; ignored by servers that don't support it | "Ignored" also means a broken client passes CI against a lax server |
| Complexity | ~15 lines, or zero with AppAuth | Three encoding footguns (padding, wrapping, charset) |
| Auditability | Failure is a clean `invalid_grant` | The error does not distinguish wrong verifier from expired code |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Every mobile authorization code flow | `plain` challenge method | `S256`, always |
| 32+ random bytes from `SecureRandom` | Deriving the verifier from device or user data | Fresh randomness per flow |
| Durable, encrypted, single-use storage | Keeping the verifier in a ViewModel field | Persist before launching the browser |
| AppAuth's built-in PKCE | Hand-rolling when a library is available | AppAuth |
| Also on server-side/confidential clients | Skipping PKCE because "we have a secret" | RFC 9700 recommends it for all clients |

### 10 · 🔍 How to observe it
- Unit-test against the RFC 7636 Appendix B vector, as above. It catches every encoding mistake in one assertion.
- `adb shell setprop log.tag.OkHttp VERBOSE` with a debug-only logging interceptor shows the outbound `/token` body — verify `code_verifier` and `code_challenge_method` are present, then delete the interceptor from release builds.
- Deliberately corrupt one character of the verifier in a staging test; the server must return `invalid_grant`. If it returns tokens, PKCE is not enforced server-side and you have a much bigger finding.
- Enable "Don't keep activities" and complete the flow — the only reliable way to catch in-memory verifier storage.

### 11 · 📚 References
- PKCE (RFC 7636), including the Appendix B test vector: <https://datatracker.ietf.org/doc/html/rfc7636>
- PKCE overview: <https://oauth.net/2/pkce/>
- OAuth 2.0 for Native Apps (RFC 8252) — PKCE required for native clients: <https://datatracker.ietf.org/doc/html/rfc8252>
- OAuth 2.0 Security BCP (RFC 9700): <https://datatracker.ietf.org/doc/html/rfc9700>

---

## BiometricPrompt

### 1 · In one line
`androidx.biometric` shows the system authentication dialog; it becomes **real security** only when the protected operation runs through a `CryptoObject` backed by a Keystore key with `setUserAuthenticationRequired(true)` — otherwise it is a UI gate.

### 2 · The problem it solves
Two problems, a decade apart. First: apps wanted quick re-authentication for sensitive local actions without asking for the account password each time, and every vendor shipped a different fingerprint API. `FingerprintManager` (API 23) unified the sensor but left the UI to apps, so every app drew its own dialog — inconsistent, and an obvious phishing surface.

Second: face and iris arrived, `FingerprintManager` was the wrong name and the wrong abstraction, and the platform needed a security *class* system because a 2D face unlock is not equivalent to a capacitive fingerprint. `BiometricPrompt` plus the AndroidX wrapper gave a system-drawn dialog, modality-agnostic API, and an explicit strength taxonomy.

### 3 · Why it was designed this way
The OS owns the sensor, the matching, and the dialog. Your app receives a boolean-ish callback or an unlocked crypto object — never a template, never a raw sample. The constraints:

| Constraint | Design consequence |
|---|---|
| Biometric templates must never leave the TEE | Apps get a result, not data |
| Modalities differ enormously in strength | ✅ `BIOMETRIC_STRONG` (Class 3) / `BIOMETRIC_WEAK` (Class 2) / `DEVICE_CREDENTIAL`, combinable with bitwise-or |
| A success callback is only as trustworthy as the process | `CryptoObject` moves enforcement into KeyMint, below the app |
| Re-enrolment could otherwise silently grant access to a new finger | ✅ `setInvalidatedByBiometricEnrollment(true)` — the default — permanently invalidates the key |
| Old devices can't combine all authenticators | ✅ `DEVICE_CREDENTIAL` alone and `BIOMETRIC_STRONG or DEVICE_CREDENTIAL` are unsupported on API ≤29 |

### 4 · 🏗️ How it works internally
**The distinction that matters.** Without a `CryptoObject`, the flow is: system dialog → success callback → your code calls `showSecretScreen()`. Everything after the callback is ordinary control flow in your process. Anyone who can execute code in that process — a hooking framework on a rooted device, a compromised dependency, a debugger — can call `showSecretScreen()` directly. The biometric check is decoration.

With a `CryptoObject`, the protected operation *is* a cryptographic operation on a key that KeyMint refuses to use without a fresh hardware-attested authentication token:

```mermaid
flowchart TD
  A[Cipher.init with Keystore key] --> B{Key requires auth?}
  B -->|yes| C[CryptoObject wraps the initialised Cipher]
  C --> D[BiometricPrompt.authenticate promptInfo, cryptoObject]
  D --> E[Biometric subsystem matches in TEE]
  E -->|match| F[KeyMint receives HardwareAuthToken]
  F --> G[result.cryptoObject.cipher is usable]
  G --> H[cipher.doFinal decrypts the refresh token]
  E -->|no match / bypassed callback| I[doFinal throws — key never unlocked]
```

Path `I` is the point. An attacker who fakes the callback still holds a `Cipher` that KeyMint will not operate. The enforcement boundary moved from the Android process boundary to KeyMint / the secure element.

**Validity duration.** ✅ `setUserAuthenticationParameters(validityDurationSeconds, allowedAuthenticators)` (API 30+) replaced the older `setUserAuthenticationValidityDurationSeconds(int)`. A duration of `0` means *every single use* requires a fresh authentication and mandates a `CryptoObject`; a positive duration creates a time window during which the key can be used repeatedly without re-prompting, and permits `DEVICE_CREDENTIAL`. 🟡 The older single-argument method still exists for pre-30 compatibility and is deprecated — verify the exact deprecation level against the `KeyGenParameterSpec.Builder` reference for the API levels you support.

**Invalidation.** ✅ With `setInvalidatedByBiometricEnrollment(true)` (the default, API 24+), enrolling a new biometric permanently destroys the key material. Critically, the failure surfaces at **`Cipher.init()`** as `KeyPermanentlyInvalidatedException` — *before* the prompt is shown — not in the authentication callback. Code that only handles callback errors will crash instead of recovering.

### 5 · Example
```kotlin
private const val KEY_ALIAS = "session.refresh.wrapper"

/** Generated once, when the user opts into biometric unlock for this feature. */
fun createBiometricKey() {
    val spec = KeyGenParameterSpec.Builder(
        KEY_ALIAS,
        KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
    )
        .setBlockModes(KeyProperties.BLOCK_MODE_CBC)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_PKCS7)
        .setUserAuthenticationRequired(true)
        // 0 seconds => auth required for EVERY use, and a CryptoObject is mandatory.
        .setUserAuthenticationParameters(0, KeyProperties.AUTH_BIOMETRIC_STRONG)
        // Default is true; stated explicitly because the recovery path depends on it.
        .setInvalidatedByBiometricEnrollment(true)
        .build()

    KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        .apply { init(spec) }
        .generateKey()
}

private fun cipher(): Cipher = Cipher.getInstance(
    KeyProperties.KEY_ALGORITHM_AES + "/" +
        KeyProperties.BLOCK_MODE_CBC + "/" +
        KeyProperties.ENCRYPTION_PADDING_PKCS7
)

private fun secretKey(): SecretKey =
    KeyStore.getInstance("AndroidKeyStore")
        .apply { load(null) }
        .getKey(KEY_ALIAS, null) as SecretKey
```

The recovery path — the half that gets omitted:

```kotlin
sealed interface CipherPrep {
    data class Ready(val crypto: BiometricPrompt.CryptoObject) : CipherPrep
    /** Key material is irrecoverably gone. The ciphertext it protected is now undecryptable. */
    data object KeyInvalidated : CipherPrep
}

fun prepareDecrypt(iv: ByteArray): CipherPrep = try {
    // KeyPermanentlyInvalidatedException is thrown HERE, at init — not in the callback.
    CipherPrep.Ready(
        BiometricPrompt.CryptoObject(
            cipher().apply { init(Cipher.DECRYPT_MODE, secretKey(), IvParameterSpec(iv)) }
        )
    )
} catch (e: KeyPermanentlyInvalidatedException) {
    // New biometric enrolled (or all removed). Wipe both halves and force a real re-auth.
    KeyStore.getInstance("AndroidKeyStore").apply { load(null) }.deleteEntry(KEY_ALIAS)
    encryptedBlobStore.clear()
    CipherPrep.KeyInvalidated
} catch (e: UnrecoverableKeyException) {
    KeyStore.getInstance("AndroidKeyStore").apply { load(null) }.deleteEntry(KEY_ALIAS)
    encryptedBlobStore.clear()
    CipherPrep.KeyInvalidated
}
```

And the prompt itself, gated on the documented availability check:

```kotlin
fun unlock(activity: FragmentActivity, crypto: BiometricPrompt.CryptoObject, onOk: (Cipher) -> Unit) {
    when (BiometricManager.from(activity)
        .canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG)) {
        BiometricManager.BIOMETRIC_SUCCESS -> Unit
        BiometricManager.BIOMETRIC_ERROR_NONE_ENROLLED -> return promptEnrolment(activity)
        BiometricManager.BIOMETRIC_ERROR_NO_HARDWARE -> return fallbackToPassword()
        BiometricManager.BIOMETRIC_ERROR_HW_UNAVAILABLE -> return retryLaterOrPassword()
        else -> return fallbackToPassword()
    }

    val prompt = BiometricPrompt(
        activity,
        ContextCompat.getMainExecutor(activity),
        object : BiometricPrompt.AuthenticationCallback() {
            override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                // Use result.cryptoObject.cipher — NOT the one you passed in.
                result.cryptoObject?.cipher?.let(onOk) ?: fallbackToPassword()
            }
            override fun onAuthenticationError(code: Int, msg: CharSequence) {
                // ERROR_LOCKOUT / ERROR_LOCKOUT_PERMANENT are distinct from user cancellation.
                handleBiometricError(code, msg)
            }
            override fun onAuthenticationFailed() {
                // A non-matching sample. The dialog stays up; do not dismiss or count this
                // as a failure yourself — the framework owns the retry budget.
            }
        }
    )

    val info = BiometricPrompt.PromptInfo.Builder()
        .setTitle("Confirm it's you")
        .setSubtitle("Unlock your saved session")
        // With a CryptoObject and a STRONG-only key, DEVICE_CREDENTIAL cannot be combined here.
        .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG)
        .setNegativeButtonText("Use password instead")
        .build()

    prompt.authenticate(info, crypto)
}
```

**Enforcement boundaries, side by side:**

| Usage | Enforced by | Bypassed by |
|---|---|---|
| Callback only, no `CryptoObject` | Your process's control flow | Any code execution in your process — hooking, patched APK, debugger |
| `CryptoObject` + Keystore key, `BIOMETRIC_STRONG` | KeyMint / TEE / StrongBox | Compromising the secure hardware |

### 6 · ⚠️ Caveats & gotchas
- ✅ `DEVICE_CREDENTIAL` alone, and `BIOMETRIC_STRONG or DEVICE_CREDENTIAL`, are **not supported on Android 10 (API 29) and lower**. Use `KeyguardManager.isDeviceSecure()` to check for a PIN/pattern/password there.
- `setNegativeButtonText` must not be set when `DEVICE_CREDENTIAL` is among the allowed authenticators — the system supplies that button. Setting both throws.
- Use `result.cryptoObject.cipher`, not the `Cipher` you constructed. They are the same object in practice, but the contract is that the result carries the unlocked one.
- `onAuthenticationFailed()` is a *non-match*, not an error. The prompt stays up. Treating it as terminal produces a dialog that closes on the first imperfect finger placement.
- `ERROR_LOCKOUT` (temporary, ~30 s) and `ERROR_LOCKOUT_PERMANENT` (until device-credential auth) need different UX. Both are common on real devices; neither is a crash.
- `ERROR_HW_UNAVAILABLE` is frequently transient — another app holding the sensor, or a device just resumed. Retry or fall back; do not disable the feature permanently.
- On a foldable, unfolding recreates the Activity mid-prompt. Host the prompt so that the callback lands somewhere that survives — a retained component, not the Activity itself.
- A 🔵 `BIOMETRIC_WEAK` authenticator cannot unlock a `AUTH_BIOMETRIC_STRONG` key at all. Choosing WEAK for "better compatibility" silently disables your crypto path.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Biometric success means the user is authenticated." | It means the device matched a local template. Your server knows nothing about it. Biometrics are step-up, never account authentication. |
| "I can read the fingerprint to send to my server." | Apps never receive templates or samples. There is no API, by design. |
| "A `CryptoObject` is a nice-to-have." | It is the difference between a UI gate and a security control. For payments or token decryption it is required. |
| "`KeyPermanentlyInvalidatedException` arrives in the error callback." | It is thrown at `Cipher.init()`, before the prompt. Handle it where you build the crypto object. |
| "Face unlock and fingerprint are equivalent." | They may be Class 2 vs Class 3. Only Class 3 (`BIOMETRIC_STRONG`) can gate a strong Keystore key. |
| "`setUserAuthenticationValidityDurationSeconds` is the current API." | Superseded by `setUserAuthenticationParameters(duration, authenticators)` on API 30+, which also lets you name which authenticators count. |
| "Emulator testing is enough." | The emulator exercises the dialog and callbacks. It does not exercise real KeyMint enforcement or enrolment invalidation. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Security | Hardware-enforced when key-bound; templates never exposed | Worthless without `CryptoObject` for anything an attacker wants |
| UX | Sub-second re-auth; consistent system dialog | Zero styling; the negative button wording is largely yours only |
| Complexity | ~20 lines for the callback-only version | The correct version adds key generation, IV storage, invalidation recovery |
| Reach | `androidx.biometric` back-ports the modern dialog | Authenticator-combination limits below API 30 |
| Failure modes | Explicit `canAuthenticate()` status codes | Six status codes and ~10 error codes that all need distinct handling |
| Testability | Emulator covers the UI path | KeyMint behaviour and enrolment invalidation need physical devices |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Unlocking a stored refresh token | As the primary account sign-in | Credential Manager for sign-in; biometrics for step-up |
| Authorising a payment or transfer | Callback-only gating of that payment | `CryptoObject` + `BIOMETRIC_STRONG` |
| Revealing a stored secret in-app | `BIOMETRIC_WEAK` for key-backed flows | `BIOMETRIC_STRONG`, with device credential as an explicit alternative |
| `DEVICE_CREDENTIAL` fallback on devices with no sensor | Combining it with a STRONG-only key | A separate key with a validity duration, or a password path |
| Time-windowed keys for a "session unlock" feature | A validity window on a payment-authorising key | Duration `0` — fresh auth per operation |

### 10 · 🔍 How to observe it
- Enumerate every `canAuthenticate()` status on real hardware: no sensor, sensor present but nothing enrolled, enrolled, and sensor busy.
- Emulator → Extended Controls → Fingerprint drives the success/error callbacks deterministically for UI tests.
- To reproduce invalidation: on a physical device, enrol an additional fingerprint after generating the key, then call `Cipher.init()` — it must throw `KeyPermanentlyInvalidatedException`.
- `adb shell dumpsys biometric` reports sensor state and current strength classification.
- Log `KeyPermanentlyInvalidatedException`, `ERROR_LOCKOUT` and user cancellation as three separate metrics. Aggregated into one "biometric failed" counter they tell you nothing.

### 11 · 📚 References
- Biometric authentication guide (verified API surface): <https://developer.android.com/identity/sign-in/biometric-auth>
- `BiometricManager` reference: <https://developer.android.com/reference/androidx/biometric/BiometricManager>
- `KeyGenParameterSpec.Builder` reference: <https://developer.android.com/reference/android/security/keystore/KeyGenParameterSpec.Builder>
- Android Keystore, user authentication requirements: <https://developer.android.com/privacy-and-security/keystore>
- `androidx.biometric` release notes: <https://developer.android.com/jetpack/androidx/releases/biometric>
- Biometric classes (Class 1/2/3) in the CDD: <https://source.android.com/docs/compatibility/cdd>
- Platform biometric architecture: <https://source.android.com/docs/security/features/biometric>

---

## Token storage

### 1 · In one line
Access tokens live in memory only; the refresh token is the one durable secret, and it belongs in a Keystore-wrapped file that is excluded from backup — **not** in `SharedPreferences`, and **not** in `EncryptedSharedPreferences`, whose entire API is now deprecated.

### 2 · The problem it solves
`SharedPreferences` is an XML file in `/data/data/<pkg>/shared_prefs/`. On a non-rooted device the app sandbox protects it, which is why "it's private storage" was an acceptable answer for years. Three things broke that:

1. **Root and unlocked bootloaders** make the file readable, and the population that runs them overlaps heavily with the population that wants to abuse your service.
2. **Cloud backup** was enabled by default from Android 6. A refresh token written to prefs was, unless excluded, uploaded and restorable *onto a different device* — a session-fixation path nobody designed.
3. **`adb backup`** and device-transfer flows made the same data reachable without root on many devices.

`EncryptedSharedPreferences` was the Jetpack answer in 2019: Tink-based envelope encryption with a Keystore-held master key. It worked, but it kept the `SharedPreferences` API (synchronous, whole-file, no transactions) and accumulated concurrency and multi-process sharp edges.

### 3 · Why it was designed this way
✅ **Verified, and this is a P1 fact:** `androidx.security:security-crypto` **deprecated all of its APIs** as of `1.1.0-alpha07` (April 2025) — the release note reads *"Deprecated all APIs in favour of existing platform APIs and direct use of Android Keystore."* The stable line remains `1.1.0`, so it still compiles; it is deprecated, not deleted.

Why the replacement is better: `EncryptedSharedPreferences` bundled three concerns — key management, serialisation and a storage API — into one type, and you could not fix any of them independently. Splitting them gives you the platform's own Keystore for keys, a typed and transactional store (Proto DataStore) for structure, and an explicit AEAD primitive for the encryption. Each piece is separately testable and separately replaceable, and the Keystore piece is the platform's, so it tracks StrongBox and KeyMint improvements without a library release.

The trade-off is real: you now write ~40 lines that used to be one factory call.

### 4 · 🏗️ How it works internally
Three tiers, chosen by lifetime and sensitivity:

| Artefact | Storage | Rationale |
|---|---|---|
| Access token | In-memory only (`StateFlow` in an application-scoped holder) | Lifetime is minutes; a refresh reconstructs it. Persisting it adds exposure and buys one saved round trip per cold start |
| Refresh token | Proto DataStore file, AEAD-encrypted with a key wrapped by Android Keystore, backup-excluded | Must survive process death; must not survive device transfer |
| ID-token derived display data (name, avatar URL) | Ordinary DataStore or memory | Not a credential; already verified server-side once |
| Server session cookie | OkHttp `CookieJar` / `CookieManager` | Owned by the HTTP stack; must be cleared explicitly on logout |

The encryption itself is envelope encryption, which is what `EncryptedSharedPreferences` did internally and what you now assemble yourself:

```mermaid
flowchart LR
  KS["Android Keystore<br/>hardware-backed key"] -->|wraps| DEK["Data encryption key"]
  DEK -->|AEAD encrypt| Blob["session_tokens.pb ciphertext"]
  Blob --> DS["Proto DataStore Serializer"]
  DS --> Repo["SessionStore"]
  Excl["data_extraction_rules.xml"] -.excludes.-> Blob
```

The Keystore key never leaves secure hardware; only the wrapped DEK and the ciphertext hit the filesystem. Add `setUserAuthenticationRequired(true)` to that Keystore key and you have combined this with [BiometricPrompt](#biometricprompt) — the refresh token becomes undecryptable without a fresh biometric.

**Backup exclusion** is not optional and has two eras. API 31+ uses `data_extraction_rules.xml`, split into `cloud-backup` and `device-transfer` because they are genuinely different decisions — you may want a token to survive a same-device restore but never a transfer to new hardware. Pre-31 uses `fullBackupContent`. Ship both; the manifest names them independently.

An alternative that sidesteps the question entirely: write the file under `Context.noBackupFilesDir`, which is excluded by construction.

### 5 · Example
```kotlin
// AEAD-encrypted Proto DataStore for the one durable secret.
// The DEK is generated once and wrapped by an AndroidKeyStore key; only ciphertext is written.
class EncryptedSessionSerializer(
    private val aead: Aead
) : Serializer<SessionProto> {

    override val defaultValue: SessionProto = SessionProto.getDefaultInstance()

    override suspend fun readFrom(input: InputStream): SessionProto {
        val ciphertext = input.readBytes()
        if (ciphertext.isEmpty()) return defaultValue
        return try {
            SessionProto.parseFrom(aead.decrypt(ciphertext, ASSOCIATED_DATA))
        } catch (e: GeneralSecurityException) {
            // Key rotated, hardware reset, or file tampered with. There is nothing to recover:
            // return empty and let the auth state machine force a fresh sign-in.
            defaultValue
        } catch (e: InvalidProtocolBufferException) {
            throw CorruptionException("session store corrupt", e)
        }
    }

    override suspend fun writeTo(t: SessionProto, output: OutputStream) {
        output.write(aead.encrypt(t.toByteArray(), ASSOCIATED_DATA))
    }

    private companion object {
        // Binds the ciphertext to its purpose: a blob lifted into another file won't decrypt.
        val ASSOCIATED_DATA = "session/v1".toByteArray(Charsets.UTF_8)
    }
}

val Context.sessionStore: DataStore<SessionProto> by dataStore(
    fileName = "session_tokens.pb",
    serializer = EncryptedSessionSerializer(aead = SessionCrypto.aead(this))
)
```

> 🟡 *`Aead`, `AeadConfig` and keyset handling come from Tink, whose Android keyset-management API surface has changed across releases. The `Serializer` contract above (`defaultValue`, `readFrom`, `writeTo`, `CorruptionException`) is DataStore's and is stable; treat the Tink wiring inside `SessionCrypto` as a shape and verify it against the Tink release you pin.*

Backup exclusion, both eras:

```xml
<!-- res/xml/data_extraction_rules.xml — API 31+ -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="file" path="datastore/session_tokens.pb" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="file" path="datastore/session_tokens.pb" />
    </device-transfer>
</data-extraction-rules>
```

```xml
<!-- res/xml/backup_rules.xml — API 30 and below -->
<full-backup-content>
    <exclude domain="file" path="datastore/session_tokens.pb" />
</full-backup-content>
```

```xml
<application
    android:dataExtractionRules="@xml/data_extraction_rules"
    android:fullBackupContent="@xml/backup_rules">
```

The in-memory half, which is where the access token actually belongs:

```kotlin
@Singleton
class InMemoryAccessTokens @Inject constructor() {
    private val tokens = MutableStateFlow<Map<String, AccessToken>>(emptyMap())

    fun current(accountId: String): AccessToken? = tokens.value[accountId]
    fun put(accountId: String, token: AccessToken) { tokens.update { it + (accountId to token) } }
    fun clear(accountId: String) { tokens.update { it - accountId } }

    /** Process death empties this by construction — which is the intended behaviour. */
    fun clearAll() { tokens.value = emptyMap() }
}
```

### 6 · ⚠️ Caveats & gotchas
- 🔴 Plain `SharedPreferences` for a refresh token is inadequate, and 🔵 `EncryptedSharedPreferences` is now a deprecated API — new code should not adopt it, and existing code should have a migration plan even though it still works.
- Keystore keys can become permanently unusable: a factory reset, a screen-lock removal on some devices, or biometric re-enrolment (if you opted into invalidation). Your read path must handle "cannot decrypt" as *forced sign-in*, never as a crash.
- The DataStore file path in `data_extraction_rules.xml` is relative to the app's files dir and includes the `datastore/` segment. A wrong path fails silently — the file is backed up and nothing warns you.
- `allowBackup="false"` is a blunt instrument: it disables backup for the whole app, degrading the restore experience for everything else. Exclude the file instead.
- Multi-process access to a single DataStore is not supported by the default implementation. If a `:remote` process needs the session, route it through IPC rather than opening the same file.
- Do not log the store's contents in debug builds "just while developing". Debug logging of tokens is how tokens end up in bug-report attachments.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`EncryptedSharedPreferences` is the recommended way to store tokens." | It was. Its APIs are deprecated in favour of platform APIs and direct Android Keystore use. |
| "Encrypting on the device stops a rooted attacker." | It stops offline file inspection. A rooted attacker who runs your process can ask your code to decrypt. Value comes from short lifetimes and revocability. |
| "Private app storage is enough — no other app can read it." | True for non-rooted devices *and* true only until backup carries it off-device. |
| "`allowBackup=false` is the secure default." | It is a product regression for the other 99% of your data. Exclude the sensitive file. |
| "Storing the access token saves a network call." | It saves one refresh per cold start and adds a permanent disk exposure of a bearer credential. |
| "Keystore keys are permanent." | They are device-bound and destructible by events outside your control. Every read must have a failure branch. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ DataStore + Keystore-wrapped AEAD | ❌ Cost |
|---|---|---|
| Security | Hardware-backed key; ciphertext at rest; optional biometric gate | Only as good as the backup exclusion beside it |
| Correctness | Transactional, typed, coroutine-native; no `apply()`/`commit()` ambiguity | Requires a proto schema and a Serializer |
| Migration | Can read the legacy store once and re-write encrypted | A one-shot migration path you must write and test |
| Failure handling | Decryption failure is explicit and catchable | You must design the "cannot decrypt" UX |
| Code volume | — | ~40 lines vs 1 line for `EncryptedSharedPreferences` |
| Multi-process | — | Not supported; needs IPC if you have a second process |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Refresh token, encrypted + backup-excluded | `SharedPreferences`, encrypted or not | Proto DataStore + Keystore-wrapped AEAD |
| Access token in memory | Access token on disk | Refresh it; the round trip is cheaper than the risk |
| `noBackupFilesDir` when you want zero backup nuance | `allowBackup="false"` for the whole app | Per-file exclusion rules |
| Biometric-gated Keystore key for high-value apps | Biometric gating on a background-sync token | A plain Keystore key — background work has no user to prompt |
| Per-account files or proto fields | One global session blob | Key everything by `accountId` from day one |

### 10 · 🔍 How to observe it
- `adb shell run-as <package> ls -R files/datastore` on a debuggable build, then `xxd` the file — if you can read a JWT in it, encryption is not wired up.
- `adb shell bmgr backupnow <package>` and inspect the resulting backup set for your file name. This is the only way to be sure the exclusion path string is right.
- On a device with a screen lock, remove the lock and re-read the store: this reproduces the Keystore-invalidation branch that otherwise only appears in production crash reports.
- Assert in an instrumentation test that `sessionStore.data.first()` is empty after `clearAccount()` **and** that the file's ciphertext changed on disk.

### 11 · 📚 References
- `androidx.security` release notes — the deprecation note: <https://developer.android.com/jetpack/androidx/releases/security>
- Android Keystore system: <https://developer.android.com/privacy-and-security/keystore>
- Keystore user-authentication requirements: <https://developer.android.com/privacy-and-security/keystore#UserAuthentication>
- DataStore: <https://developer.android.com/topic/libraries/architecture/datastore>
- Tink: <https://developers.google.com/tink> and <https://github.com/tink-crypto/tink-java>
- Auto Backup and extraction rules: <https://developer.android.com/guide/topics/data/autobackup>
- Related: [11 · Data & Persistence](11-data-and-persistence.md) · [18 · Security & Privacy](18-security-and-privacy.md)

---

## Token refresh

### 1 · In one line
Refresh belongs in an OkHttp `Authenticator` — ✅ `fun authenticate(route: Route?, response: Response): Request?`, non-suspending, called after a 401 — guarded by a `Mutex` so that N concurrent 401s produce exactly one refresh.

### 2 · The problem it solves
An access token expires at an arbitrary moment. If your app has eight requests in flight when it does, eight of them get a 401 at once. The naive fix — "refresh in an interceptor when the token looks old" — fails on two counts: it cannot see the server's opinion (only the 401 can), and it races with itself.

With **rotating refresh tokens** the race stops being merely wasteful and becomes destructive. Request A refreshes with `R1`, gets `T2/R2`, and the server invalidates `R1`. Request B, holding a stale copy of `R1`, refreshes too. The server sees a reused token, returns `invalid_grant`, and — if it implements reuse detection, as it should — invalidates the entire token family. Every request now fails, and the app logs the user out. From the outside this presents as "the app randomly signs me out when I open it after a while", which is exactly when parallel requests fire.

### 3 · Why it was designed this way
OkHttp's `Authenticator` exists as a distinct hook from `Interceptor` because retry-with-credentials is a different concern from request decoration:

| | `Interceptor` | `Authenticator` |
|---|---|---|
| Runs | On every request | Only after a 401/407 challenge |
| Sees | The request | The failed `Response`, including `priorResponse` chain |
| Returns | A `Response` | A new `Request`, or `null` to give up |
| Right job | Attaching the current token | Obtaining a *new* token and retrying |

✅ Verified from OkHttp's source: `Authenticator` is a `fun interface` whose single method is `@Throws(IOException::class) fun authenticate(route: Route?, response: Response): Request?`. It is **not** a suspending function, and OkHttp's own KDoc documents both the "give up if we already tried" check and the `responseCount` walk over `priorResponse` for retry limiting.

That non-suspending signature is the awkward part of the design, and pretending otherwise produces broken sample code. `authenticate` is invoked on OkHttp's own I/O thread, synchronously, and it is *expected* to block — it is already off the main thread by construction. So bridging to suspending refresh code with `runBlocking` here is correct, and is one of the few places in an Android codebase where that is true.

### 4 · 🏗️ How it works internally
```mermaid
sequenceDiagram
    participant A as Request A
    participant B as Request B
    participant Auth as TokenAuthenticator
    participant M as Mutex
    participant IdP
    participant Store as SessionStore

    A->>Auth: 401, was sent with T1
    B->>Auth: 401, was sent with T1
    Note over Auth: both capture oldToken = T1
    Auth->>M: A acquires
    Auth->>Store: read current — still T1, so refresh is genuinely needed
    Auth->>IdP: POST /token (refresh_token = R1)
    IdP-->>Auth: T2 + rotated R2
    Auth->>Store: atomic save(T2, R2)
    Auth->>M: A releases
    Auth->>M: B acquires
    Auth->>Store: read current — now T2
    Note over Auth: T2 != oldToken(T1) → another thread already refreshed. Do NOT refresh.
    Auth-->>A: retry with T2
    Auth-->>B: retry with T2
```

The **double-check inside the lock** is the entire mechanism, and omitting it is the classic bug: a `Mutex` alone serialises the two refreshes but still performs both, so B still presents the rotated-away `R1`.

#### Step-by-Step Dry-Run Trace: 3 Concurrent `401 Unauthorized` Calls Through Single-Flight `TokenAuthenticator`

Suppose `SessionStore` holds expired `access_v1` and rotating `refresh_v1`. The user opens the app after an hour and three parallel screen calls (`Call A: GET /v1/feed`, `Call B: GET /v1/profile`, `Call C: POST /v1/cart`) fire at the exact same millisecond:

| Step | Thread / Actor | `refreshMutex` & `SessionStore` State | Check Inside `TokenAuthenticator` | Outbound Network Action & Verdict |
|---:|---|---|---|---|
| **0 · Dispatch** | OkHttp I/O threads `T-A`, `T-B`, `T-C` | Unlocked; store = `(access_v1, refresh_v1)` | `AuthHeaderInterceptor` attaches `Bearer access_v1` to all 3 requests | All 3 calls hit the API simultaneously; backend rejects all 3 with **`401 Unauthorized`** |
| **1 · Challenge entry** | `T-A`, `T-B`, `T-C` enter `authenticate()` | `T-A` acquires `refreshMutex`; `T-B` and `T-C` block their OkHttp threads inside `runBlocking` while their inner coroutines suspend on `refreshMutex` | All 3 verify `responseCount == 1 < 2` and capture `staleToken = "access_v1"` from their failed `response.request` | Zero duplicate refresh requests sent while `T-B` and `T-C` wait |
| **2 · Single refresh** | `T-A` (inside `withLock`) | Locked by `T-A`; store reads `current = "access_v1"` | `current == staleToken` (`"access_v1" == "access_v1"`) → **refresh required** | `T-A` calls `POST /oauth/token` with `refresh_v1` on the bare client → IdP rotates token family, invalidates `refresh_v1`, returns `(access_v2, refresh_v2)` → `T-A` atomically saves pair, unlocks `refreshMutex`, and replays `GET /v1/feed` with `Bearer access_v2` → **`200 OK`** |
| **3 · First waiter wakes** | `T-B` (acquires `refreshMutex`) | Locked by `T-B`; store now reads `current = "access_v2"` | `current != staleToken` (`"access_v2" != "access_v1"`) → **already refreshed by `T-A`!** | **0 `/oauth/token` calls** (avoids sending dead `refresh_v1` and triggering RFC 9700 reuse-detection family wipe); unlocks `refreshMutex` and replays `GET /v1/profile` with `Bearer access_v2` → **`200 OK`** |
| **4 · Second waiter wakes** | `T-C` (acquires `refreshMutex`) | Locked by `T-C`; store reads `current = "access_v2"` | `current != staleToken` (`"access_v2" != "access_v1"`) → **already refreshed!** | **0 `/oauth/token` calls**; unlocks `refreshMutex` and replays `POST /v1/cart` with `Bearer access_v2` → **`200 OK`** (`refresh_attempts_per_expiry == 1`) |
| **5 · Loop guard (edge case)** | Any thread if `Bearer access_v2` *also* returns `401` (account suspended) | Unlocked | `responseCount(response)` walks `priorResponse` chain → **`2 >= MAX_ATTEMPTS`** | Returns `null` immediately instead of looping `401 -> refresh -> 401` forever |

**Loop breaking.** ✅ OkHttp's documented `responseCount` idiom walks `response.priorResponse` to count how many times this call has already been retried. Returning `null` past a threshold is what stops an infinite 401→refresh→401 loop when the server rejects even a freshly-minted token (revoked account, changed password, clock disagreement).

**`invalid_grant` vs `IOException`.** These must not share a branch. `invalid_grant` from the token endpoint is the server saying the refresh token is dead — wipe and sign out. An `IOException` is the network saying nothing at all — return `null`, let the call fail, keep the session. Conflating them is the "logged out on the train" bug from [Why mobile auth is hard](#why-mobile-auth-is-hard).

**Clock skew.** The `exp` claim is server time; `System.currentTimeMillis()` is user-settable. Device ahead ⇒ you refresh tokens that were still good (wasteful but safe). Device behind ⇒ you send expired tokens and eat avoidable 401s. Three defences: refresh proactively with a ~60 s buffer, treat any 401 as authoritative regardless of what your local `exp` says, and never widen leeway beyond the ~30–60 s that servers typically allow.

### 5 · Example
```kotlin
/**
 * Single-flight token refresh.
 *
 * `authenticate` is NOT a suspend function (OkHttp's Authenticator is a plain fun interface)
 * and is invoked on an OkHttp I/O thread, never the main thread. Blocking here is therefore
 * both necessary and safe — this is one of the few legitimate uses of runBlocking on Android.
 */
class TokenAuthenticator @Inject constructor(
    private val session: SessionStore,
    private val refreshApi: RefreshApi,
    private val signOut: ForceSignOut
) : Authenticator {

    private val refreshMutex = Mutex()

    override fun authenticate(route: Route?, response: Response): Request? {
        // OkHttp's documented retry-limiting idiom: walk priorResponse.
        if (responseCount(response) >= MAX_ATTEMPTS) return null

        // The token this particular request actually carried when it 401'd.
        val staleToken = response.request.header("Authorization")
            ?.removePrefix("Bearer ")
            ?: return null

        val fresh = runBlocking {
            refreshMutex.withLock {
                // Double-check inside the lock. If another thread already refreshed while we
                // waited, the store holds a different token — reuse it instead of burning the
                // (already rotated) refresh token a second time.
                val current = session.accessToken()
                if (current != null && current != staleToken) return@withLock current

                val refreshToken = session.refreshToken() ?: return@withLock null
                when (val result = refreshApi.refresh(refreshToken)) {
                    is RefreshResult.Success -> {
                        session.save(result.access, result.refresh) // atomic pair write
                        result.access
                    }
                    // Server says the refresh token is dead. Terminal — wipe and sign out.
                    is RefreshResult.InvalidGrant -> { signOut(SignOutReason.RefreshRejected); null }
                    // Network failure says nothing about validity. Keep the session, fail the call.
                    is RefreshResult.Transient -> null
                }
            }
        } ?: return null

        return response.request.newBuilder()
            .header("Authorization", "Bearer $fresh")
            .build()
    }

    private fun responseCount(response: Response): Int =
        generateSequence(response) { it.priorResponse }.count()

    private companion object { const val MAX_ATTEMPTS = 2 }
}
```

The paired interceptor — attaching the token is `Interceptor` work, never `Authenticator` work:

```kotlin
class AuthHeaderInterceptor @Inject constructor(
    private val session: SessionStore
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        if (request.header("Authorization") != null) return chain.proceed(request) // already set
        val token = session.cachedAccessToken() ?: return chain.proceed(request)
        return chain.proceed(
            request.newBuilder().header("Authorization", "Bearer $token").build()
        )
    }
}

private const val EXPIRY_BUFFER_MS = 60_000L

/** Proactive check. Deliberately conservative: unknown expiry counts as expiring. */
fun isExpiringSoon(expiresAtMs: Long?): Boolean =
    expiresAtMs == null || expiresAtMs - System.currentTimeMillis() < EXPIRY_BUFFER_MS
```

Note the header the retried request carries: `"Bearer $fresh"`. Emitting a redacted placeholder here — a mistake that has appeared in published snippets — produces a request that 401s forever.

### 6 · ⚠️ Caveats & gotchas
- The refresh call itself must use an OkHttp client **without** this `Authenticator`, or a 401 from the token endpoint recurses.
- Save the access/refresh pair atomically. A crash between the two writes leaves a store that can never refresh again — which looks exactly like a server bug.
- If a proactive interceptor and the `Authenticator` both refresh, they must share the same `Mutex` instance, or you have reintroduced the race with extra steps.
- `runBlocking` here is correct only because `authenticate` is already on an OkHttp I/O thread. The same call from an interceptor on the main thread is a bug.
- `MAX_ATTEMPTS` counts the whole chain including the original response, so `>= 2` means "we already retried once".
- WorkManager parallelism multiplies the concurrency. Workers must share the singleton `OkHttpClient` so they share the `Mutex`; a per-worker client defeats single-flight entirely.
- On refresh failure inside a Worker, return `Result.retry()` for transient errors and let the forced-sign-out path handle `invalid_grant`. Returning `Result.failure()` for a network blip surfaces an error to a user who isn't there.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Refresh in an `Interceptor` — it's simpler." | An interceptor cannot see the server's 401 verdict and has no `priorResponse` chain to limit retries. Use both, for different jobs. |
| "`authenticate` is a suspend function." | It is not. OkHttp's `Authenticator` is a plain `fun interface` returning `Request?`. Any snippet with `override suspend fun authenticate` does not compile. |
| "`runBlocking` in an `Authenticator` is an anti-pattern." | It is the correct bridge here: the method is synchronous by contract and already off the main thread. |
| "A `Mutex` is enough to prevent double refresh." | It serialises them. Without re-reading the token inside the lock you still perform both, and the second one burns a rotated token. |
| "A failed refresh means log out." | Only `invalid_grant`-shaped failures do. Network errors must not sign anyone out. |
| "Rotation is optional complexity." | Rotation plus reuse detection is what makes a stolen refresh token detectable. It is also what makes single-flight mandatory. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Single-flight `Authenticator` | ❌ Cost |
|---|---|---|
| Correctness under load | One refresh for N concurrent 401s | Requires the double-check, not just the lock |
| Latency | Waiters get the fresh token without their own round trip | All waiters block on the slowest refresh |
| Compatibility with rotation | Rotated tokens stay consistent | Atomic pair persistence is mandatory |
| Threading | Runs off the main thread by construction | The `runBlocking` bridge looks wrong to reviewers; comment it |
| Observability | One counter (`refresh_attempts`) tells you if it's working | Failures inside `authenticate` are easy to swallow silently |
| Testability | MockWebServer scripts it exactly | Needs genuinely concurrent tests, not sequential ones |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| OAuth/OIDC bearer tokens over OkHttp | Refreshing per-call in a repository | One `Authenticator` on the shared client |
| Proactive refresh sharing the same `Mutex` | A second, independent refresh path | One code path, one lock |
| `Result.retry()` in Workers on transient failure | `Result.failure()` on a network blip | Backoff; the token is probably fine |
| Forced sign-out only on `invalid_grant` | Sign-out on any refresh failure | Distinguish the two explicitly |
| A separate bare client for the token endpoint | Reusing the authenticated client to refresh | Recursion otherwise |

### 10 · 🔍 How to observe it
- The single highest-value metric in this chapter: `refresh_attempts_per_expiry`. It should be exactly 1. Anything above that is the stampede, live in production.
- MockWebServer: enqueue two 401s, one refresh response, two 200s; fire two concurrent calls; assert the refresh server saw exactly one request. See [Testing auth](#testing-auth).
- Log a per-refresh correlation ID plus the mutex wait duration. Long waits mean your token endpoint is now on your app's critical path.
- Structured events for `refresh_success`, `refresh_invalid_grant` and `refresh_transient` as three separate counters — the ratio between the last two is your logout-bug detector.
- OkHttp's `EventListener` gives per-call timing without touching the token; see [12 · Networking](12-networking-serialization-images.md).

### 11 · 📚 References
- OkHttp `Authenticator` source, including the `responseCount` idiom: <https://github.com/square/okhttp/blob/master/okhttp/src/commonJvmAndroid/kotlin/okhttp3/Authenticator.kt>
- OAuth 2.0 Security BCP on refresh-token rotation and reuse detection (RFC 9700): <https://datatracker.ietf.org/doc/html/rfc9700>
- OAuth 2.0 (RFC 6749) §6, refreshing an access token: <https://datatracker.ietf.org/doc/html/rfc6749>
- Related: [12 · Networking, Serialization & Images](12-networking-serialization-images.md) · [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)

---

## Logout and revocation

### 1 · In one line
Logout is an **idempotent state transition across every layer that held account-scoped state** — server revocation, token wipe, cookie and WebStorage clearing, job cancellation, notification removal, cache eviction and credential-provider state — and it must complete even when the network does not.

### 2 · The problem it solves
The failure this prevents is specific and serious: the user taps "Sign out", the UI shows a login screen, and a valid refresh token is still on disk, a background sync still runs with the old credentials, cached account data still renders in a widget, and a notification from the previous account arrives ten minutes later. On a shared or resold device that is a data breach with a sign-in screen painted over it.

It happens because logout is usually written as one line in whichever class the ticket touched, while account-scoped state has meanwhile spread to eight owners.

### 3 · Why it was designed this way
There is no platform-level "log the user out" primitive, because Android has no concept of your account model. Each subsystem you used has its own teardown, and the design consequence is that **logout is an orchestration**, which means it needs an owner (a use case), an order, and idempotence.

The ordering constraints are real:

| Step | Must come | Why |
|---|---|---|
| Server revoke | First, best-effort | Needs the token you are about to delete |
| Local token wipe | After revoke, unconditionally | Must happen even if revoke fails |
| Cancel background work | After the wipe | A worker that starts before the wipe would refresh and re-persist |
| Clear credential-provider state | Any time after the wipe | Otherwise providers keep fast-pathing the account |
| Emit signed-out | Last | The UI must not navigate before state is consistent |

### 4 · 🏗️ How it works internally
```mermaid
sequenceDiagram
    participant UI
    participant Repo as LogoutUseCase
    participant Server
    participant Store as SessionStore
    participant WM as WorkManager
    participant CM as CredentialManager
    participant Web as CookieManager / WebStorage

    UI->>Repo: logout(accountId)
    Repo->>Server: POST /oauth2/revoke with refresh_token
    Server-->>Repo: 200 — or timeout; either way, continue
    Repo->>Store: clearAccount(accountId) atomic wipe
    Repo->>WM: cancelAllWorkByTag("account:accountId")
    Repo->>CM: clearCredentialState(ClearCredentialStateRequest)
    Repo->>Web: removeAllCookies + flush; WebStorage.deleteAllData
    Repo->>Repo: InMemoryAccessTokens.clear(accountId); evict account caches
    Repo-->>UI: SessionState.SignedOut
    UI->>UI: navigate to sign-in, clearing the back stack
```

**Server-side revocation** is RFC 7009: `POST` to the revocation endpoint with `token` and an optional `token_type_hint`. Revoke the **refresh** token — on most authorization servers that invalidates the whole issued family, whereas revoking an access token leaves the refresh token alive. Under rotation, the currently-valid refresh token is the last one issued, which is why the store must be read before it is cleared.

Note that revocation is not required to be synchronous with local logout. RFC 7009 also specifies that the server should return `200` for tokens it does not recognise, which conveniently makes retrying safe.

**WebView state.** ✅ `CookieManager` and `WebStorage` are framework classes with process-wide state. `CookieManager.getInstance().removeAllCookies(callback)` clears cookies and `flush()` forces them to disk; `WebStorage.getInstance().deleteAllData()` removes localStorage/IndexedDB. Both are only relevant if your app actually hosted web content — a pure Custom Tabs flow uses the *browser's* cookie jar, in another process, which you neither can nor should clear.

**Credential-provider state.** ✅ `CredentialManager.clearCredentialState` exists precisely for this moment: it tells providers to drop the active credential session so the next sign-in shows all options rather than instantly re-offering the account the user just left.

### 5 · Example
```kotlin
class LogoutUseCase @Inject constructor(
    private val sessionStore: SessionStore,
    private val accessTokens: InMemoryAccessTokens,
    private val revokeApi: RevokeApi,
    private val workManager: WorkManager,
    private val notificationManager: NotificationManagerCompat,
    private val credentialManager: CredentialManager,
    private val accountCaches: Set<@JvmSuppressWildcards AccountScopedCache>,
    private val sessionState: MutableStateFlow<AuthState>
) {
    /** Idempotent: safe to call on an already-signed-out account. */
    suspend operator fun invoke(accountId: String, reason: SignOutReason) {
        // 1. Best-effort server revocation. Must read the token BEFORE wiping it.
        //    A failure here is logged, never fatal — the server can still expire it.
        runCatching { sessionStore.refreshToken(accountId)?.let { revokeApi.revoke(it) } }
            .onFailure { Log.w(TAG, "revoke failed; continuing with local logout", it) }

        // 2. Wipe durable + in-memory credentials. Everything after this is cleanup.
        sessionStore.clearAccount(accountId)
        accessTokens.clear(accountId)

        // 3. Cancel account-scoped background work. By tag, not unique name: unique-name
        //    cancellation misses duplicates enqueued by earlier app versions.
        workManager.cancelAllWorkByTag("account:$accountId")

        // 4. Remove notifications that could reveal the previous account's data.
        accountNotificationIds(accountId).forEach(notificationManager::cancel)

        // 5. Tell credential providers to drop the active session, so the next sign-in
        //    offers the full set of credentials instead of fast-pathing this account.
        runCatching { credentialManager.clearCredentialState(ClearCredentialStateRequest()) }

        // 6. WebView state — only meaningful if this app hosted web content.
        withContext(Dispatchers.Main) {
            CookieManager.getInstance().apply {
                removeAllCookies(null)
                flush()
            }
            WebStorage.getInstance().deleteAllData()
        }

        // 7. Evict account-scoped caches. Each cache registers itself; a new cache added
        //    later is wiped automatically instead of being forgotten in this method.
        accountCaches.forEach { it.evict(accountId) }

        // 8. Only now is the state consistent enough to publish.
        sessionState.value = AuthState.SignedOut(reason)
    }

    private companion object { const val TAG = "Logout" }
}

/** Implemented by every account-scoped cache. Membership is enforced by DI, not by memory. */
interface AccountScopedCache { suspend fun evict(accountId: String) }
```

> 🟡 *`ClearCredentialStateRequest`'s constructor takes a request-type argument in current releases (the documented constant `TYPE_CLEAR_RESTORE_CREDENTIAL` selects clearing an on-device restore credential). Verify the exact constructor and default against the `androidx.credentials` release notes for the version you pin.*

The `Set<AccountScopedCache>` multibinding is the design point. A `LogoutUseCase` that names each cache explicitly rots the moment someone adds a ninth cache; one that collects them through DI cannot.

### 6 · ⚠️ Caveats & gotchas
- ✅ `CookieManager` must be touched on the main thread. Calling it from a background dispatcher is a real crash on some OEM builds.
- `cancelAllWorkByTag` and not `cancelUniqueWork`: unique-name cancellation misses work enqueued under a name your current version no longer uses.
- Do not clear the FCM registration token on logout unless it is genuinely per-account. It is a device-level routing address; deleting it breaks push for every account and forces a re-registration. Unsubscribe from account topics instead — see [20 · Firebase & Play Services](20-firebase-and-play-services.md).
- Logout must be safe to call twice, and safe to call while a refresh is in flight. The refresh path must check that the account still exists before persisting anything.
- If the user is signing out because a *different* account is being switched to, do not `clearAll()` — that is the multi-account data-loss bug.
- Notification cancellation must be selective. `cancelAll()` in a multi-account app removes the other account's notifications too.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Logout is `prefs.edit().clear()`." | It is eight subsystems. The preference file is the one everybody remembers. |
| "If revocation fails, logout failed." | Local logout must complete regardless. The server can expire the token on its own schedule. |
| "Clearing tokens stops background sync." | A worker already running keeps its in-memory client. Cancel by tag as well. |
| "A pure Custom Tabs app needs to clear cookies." | Those cookies live in the browser's process. You cannot clear them, and clearing your own does nothing. That is a *feature* — SSO is why you used Custom Tabs. |
| "Deleting tokens signs the user out of the credential provider too." | No. Call `clearCredentialState`, or the provider keeps offering the same account. |
| "Multi-account logout is the same code with a loop." | It is the same code *parameterised by account id*. Anything global is the bug. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Orchestrated `LogoutUseCase` | ❌ Cost |
|---|---|---|
| Correctness | One place to audit; DI-collected caches can't be forgotten | Requires every cache to implement an interface |
| Security | No surviving credential, job, cookie or notification | Every new subsystem must be wired in |
| Resilience | Completes offline | Revocation may need a server-side retry queue |
| Multi-account | Account-keyed by construction | More parameters everywhere; no global singletons allowed |
| Testability | Assertable end state per subsystem | The test is long — it must assert eight things |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| One `LogoutUseCase` for every sign-out path | Ad-hoc clearing in a ViewModel | The single use case, injected |
| DI multibinding for caches | An explicit list of caches | `Set<AccountScopedCache>` |
| Revoke the refresh token | Revoking only the access token | Refresh revocation kills the family |
| `cancelAllWorkByTag("account:$id")` | `cancelAllWork()` | Account-scoped tags |
| Forced logout on `invalid_grant` | Forced logout on any network failure | The `Offline` state |

### 10 · 🔍 How to observe it
- An instrumentation test that signs in, signs out, then asserts: session file empty, `WorkManager.getWorkInfosByTag` returns only cancelled work, no notifications posted, and a subsequent API call gets 401 with no refresh attempt.
- `adb shell dumpsys jobscheduler | Select-String <package>` after logout — surviving jobs are visible there.
- `adb shell run-as <package> ls files/datastore` and confirm the session file is gone or empty.
- Server-side: assert the revocation endpoint saw the request and that the token family is marked revoked. Client-side success is not evidence.
- Add a debug-only "assert signed out" action that walks every `AccountScopedCache` and fails loudly if any still holds data.

### 11 · 📚 References
- OAuth 2.0 Token Revocation (RFC 7009): <https://datatracker.ietf.org/doc/html/rfc7009>
- `CredentialManager.clearCredentialState`: <https://developer.android.com/reference/androidx/credentials/CredentialManager>
- `CookieManager`: <https://developer.android.com/reference/android/webkit/CookieManager>
- `WebStorage`: <https://developer.android.com/reference/android/webkit/WebStorage>
- `WorkManager`: <https://developer.android.com/reference/androidx/work/WorkManager>

---

## Session restoration across process death

### 1 · In one line
The session must be reconstructible from durable storage plus one server round trip, because the process that held it in memory can be killed at any moment — and the UI must render an **Unknown** state while that reconstruction happens, not a login screen.

### 2 · The problem it solves
Android kills backgrounded processes routinely; LMKD does not ask. The user then returns via the recents screen and the system recreates your task, restoring the Activity/Fragment back stack and any `SavedStateHandle` — but not your `Application`-scoped singletons, and certainly not your in-memory access token.

Teams discover this in a predictable order: first the app crashes on `sessionManager.currentUser!!`, so they add a null check; then it shows a login screen to a signed-in user because null was interpreted as signed out; then it flashes the login screen for 200 ms before the durable read completes. The fix for all three is the same — an explicit "not yet known" state — and it belongs in the state machine, not in each screen.

### 3 · Why it was designed this way
This is [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md)'s process-death problem with a security constraint bolted on: the state you restore is a **credential**, so the usual "just put it in `SavedStateHandle`" answer is wrong.

| Storage | Survives config change | Survives process death | Acceptable for a token? |
|---|---|---|---|
| `ViewModel` field | ✅ | ❌ | ✅ for the access token — losing it is correct |
| `SavedStateHandle` / `Bundle` | ✅ | ✅ | 🔴 No — `Bundle`s are written to disk by the system, unencrypted, outside your control |
| Encrypted DataStore | ✅ | ✅ | ✅ for the refresh token |
| Block Store | ✅ | ✅ (and across devices) | 🟠 For an opaque restore token, revalidated server-side |

The `SavedStateHandle` row is the one that catches people. It is the canonical answer for UI state and the wrong answer for secrets: saved-instance-state is persisted by the system in a location and format you do not control.

### 4 · 🏗️ How it works internally
Cold start after process death, in order:

```mermaid
sequenceDiagram
    participant Sys as System
    participant App as Application
    participant VM as SessionViewModel
    participant Store as Encrypted DataStore
    participant Api

    Sys->>App: process created, Activity recreated from saved state
    App->>VM: AuthState = Unknown
    VM->>VM: UI renders splash/skeleton — NOT a login screen
    VM->>Store: read refresh token (suspend, off main thread)
    alt no token / undecryptable
        Store-->>VM: null → AuthState.SignedOut
    else token present
        Store-->>VM: refresh token
        VM->>Api: refresh
        alt 200
            Api-->>VM: new access token → AuthState.Authenticated
        else invalid_grant
            Api-->>VM: AuthState.SignedOut(RefreshRejected)
        else IOException
            Api-->>VM: AuthState.Offline — render cached content
        end
    end
```

**The deep-link race.** A notification tap can launch you directly into an account-scoped screen while `AuthState` is still `Unknown`. If that screen fires its API call immediately, it 401s, triggers a refresh, and races the restoration path — the stampede from [Token refresh](#token-refresh), now on cold start. Gate account-scoped destinations on `AuthState != Unknown` at the navigation layer, once, rather than in every screen.

**What restores and what does not:**

| State | Survives process death? | Why |
|---|---|---|
| Encrypted refresh token | ✅ | It is on disk |
| In-memory access token | ❌ | By design — it is re-derived |
| OkHttp connection pool, DNS cache | ❌ | Rebuilt; costs a few hundred ms on the first call |
| WorkManager enqueued work | ✅ | Persisted in its own database |
| The back stack | ✅ | Restored by the system from saved state |
| An in-flight OAuth flow's `code_verifier` | Only if you persisted it | See [Custom OAuth](#custom-oauth-and-oidc-providers) |

### 5 · Example
```kotlin
@HiltViewModel
class SessionViewModel @Inject constructor(
    private val sessionStore: SessionStore,
    private val refreshApi: RefreshApi
) : ViewModel() {

    private val _state = MutableStateFlow<AuthState>(AuthState.Unknown)
    val state: StateFlow<AuthState> = _state.asStateFlow()

    init { viewModelScope.launch { restore() } }

    private suspend fun restore() {
        // Reading an encrypted DataStore can fail outright if the Keystore key is gone
        // (factory reset, lock removed, biometric re-enrolment). That is sign-out, not a crash.
        val refresh = runCatching { sessionStore.refreshToken() }.getOrNull()
        if (refresh == null) {
            _state.value = AuthState.SignedOut(SignOutReason.RefreshRejected)
            return
        }
        _state.value = when (val r = refreshApi.refresh(refresh)) {
            is RefreshResult.Success -> {
                sessionStore.save(r.access, r.refresh)
                AuthState.Authenticated(sessionStore.accountId(), r.access)
            }
            is RefreshResult.InvalidGrant ->
                AuthState.SignedOut(SignOutReason.RefreshRejected)
            // Offline is NOT signed out. Cached content still renders; retry on connectivity.
            is RefreshResult.Transient ->
                AuthState.Offline(sessionStore.accountId())
        }
    }
}
```

The UI contract that makes it correct — three branches, not two:

```kotlin
@Composable
fun RootNavHost(session: SessionViewModel = hiltViewModel()) {
    val state by session.state.collectAsStateWithLifecycle()

    when (state) {
        // Do NOT show a login screen here. A signed-in user would see it flash on every
        // cold start — the single most-reported symptom of a two-state auth model.
        AuthState.Unknown -> SplashScaffold()
        is AuthState.SignedOut -> AuthNavGraph()
        is AuthState.Authenticated,
        is AuthState.Offline -> MainNavGraph(offline = state is AuthState.Offline)
    }
}
```

And the deep-link gate, applied once at the navigation layer:

```kotlin
// A notification tap can arrive before restoration finishes. Hold the destination until
// AuthState is known, then either navigate or route to sign-in with a return target.
LaunchedEffect(pendingDeepLink, state) {
    val link = pendingDeepLink ?: return@LaunchedEffect
    when (state) {
        AuthState.Unknown -> Unit                          // wait; do not navigate, do not fetch
        is AuthState.SignedOut -> navigateToSignIn(returnTo = link)
        else -> { navController.navigate(link); consumeDeepLink() }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- 🔴 Never put a token in `SavedStateHandle` or an `onSaveInstanceState` `Bundle`. The system persists those unencrypted in storage you do not control.
- The restoration read is disk I/O and possibly a network call. Doing it in `Application.onCreate` blocks cold start; do it in an application-scoped coroutine and let the UI observe.
- Widgets, tiles, app shortcuts and quick-settings entries can invoke your app with no Activity at all. They need the same three-state contract.
- If restoration is triggered from more than one place (a ViewModel and a startup initialiser), share the single-flight `Mutex` from [Token refresh](#token-refresh) or you race yourself on your own cold start.
- Direct Boot: with `directBootAware` components, credential-encrypted storage is unavailable before first unlock, so the token read fails in a way that is not sign-out. Handle `UserManager.isUserUnlocked()` explicitly if you run before unlock.
- "Don't keep activities" reproduces Activity recreation but **not** process death. Use `adb shell am kill` for the real thing.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`SavedStateHandle` is the right place for session state." | It is right for UI state and wrong for credentials — the system writes it to disk unencrypted. |
| "Process death is rare, so we handle it later." | It is the *normal* path for any app the user returns to after an hour. |
| "Two states — signed in or signed out — is enough." | Then `Unknown` collapses into `SignedOut` and every cold start flashes a login screen. |
| "Restoring the token means the session is valid." | It means it is worth trying. Validity is the server's answer to your refresh call. |
| "Don't keep activities tests process death." | It tests Activity recreation only. Singletons survive. Use `am kill`. |
| "Restore is instant because DataStore is fast." | DataStore is async by design and decryption is real work. Budget for a visible splash and design it. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Four-state restoration | ❌ Cost |
|---|---|---|
| UX | No login-screen flash; offline users keep their content | An extra UI state to design and test |
| Correctness | One place decides; screens just observe | Every entry point must respect the gate |
| Cold start | One refresh call, shared with everything else | Adds a round trip before the first authenticated fetch |
| Security | Nothing sensitive in `Bundle`s or saved state | Encrypted-store read must handle key loss |
| Testability | `am kill` + a scripted refresh is a real end-to-end test | Genuinely awkward to automate in CI |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Encrypted DataStore for the refresh token | `SavedStateHandle` for tokens | Durable encrypted storage |
| `Unknown` state on cold start | Defaulting to `SignedOut` | Explicit `Unknown` + splash |
| A navigation-layer deep-link gate | Per-screen auth checks | One gate at the graph root |
| `Offline` state distinct from `SignedOut` | One "not authenticated" state | Four states |
| Block Store for cross-*device* restore | Assuming a restored token is valid | Revalidate server-side always |

### 10 · 🔍 How to observe it
- `adb shell am kill <package>` with the app backgrounded, then reopen from recents. This is the only faithful reproduction.
- Developer options → "Don't keep activities" catches the weaker Activity-recreation class of bug; run both.
- Log every `AuthState` transition with a cold-start correlation ID. `Unknown → Authenticated` should appear exactly once per launch.
- Measure time-in-`Unknown` as a startup metric; if it exceeds a few hundred milliseconds you are blocking on the network and should render cached content optimistically.
- Test a notification deep link into an account screen immediately after `am kill` — that is where the gate actually gets exercised.

### 11 · 📚 References
- Processes and app lifecycle: <https://developer.android.com/guide/components/activities/process-lifecycle>
- Saving UI state: <https://developer.android.com/topic/libraries/architecture/saving-states>
- DataStore: <https://developer.android.com/topic/libraries/architecture/datastore>
- Block Store, for cross-device restore: <https://developer.android.com/identity/block-store>
- Related: [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md)

---

## Other identity mechanisms

### 1 · In one line
Beyond OAuth and passkeys sit Firebase Auth, phone/OTP via SMS Retriever, magic links, Autofill, the legacy `AccountManager` and Block Store — each solving a narrow problem well and a general one badly.

### 2 · The problem it solves
Not every product wants to run an authorization server. A two-person team shipping a social app needs email, Google, Apple and phone sign-in this month, not a token-issuance service. A delivery app in a market where email is uncommon needs phone/OTP. A password-based app that will not migrate to passkeys this quarter still needs its sign-in form to fill in one tap. These mechanisms exist so you do not build each of those from scratch.

### 3 · Why it was designed this way
Each is a deliberately narrow answer:

- **Firebase Auth** is a hosted identity provider with an Android SDK. It issues OIDC-shaped ID tokens that your backend verifies with the Admin SDK, so you get a token-verification story without operating an IdP. Cross-linked in depth in [20 · Firebase & Play Services](20-firebase-and-play-services.md).
- **SMS Retriever / SMS User Consent** exist because the alternative was `READ_SMS`, a permission that gives an app the user's entire message history to read one six-digit code. ✅ SMS Retriever requires **no SMS permission at all**: it delivers only a message that matches your app's 11-character hash. SMS User Consent is the middle ground — one system prompt, then one message.
- **Magic links** move the credential to the user's existing, already-secured email account. No password to store, phish or leak.
- **Autofill** is a platform service so that credential storage is a user choice (any provider) rather than an app choice.
- **`AccountManager`** predates all of this. It is the AOSP account-and-token store surfaced in Settings → Accounts, designed for sync adapters.
- **Block Store** solves a different problem entirely: carrying a session to a *new device* during setup, so the user does not re-authenticate on a phone they just restored.

### 4 · 🏗️ How it works internally
**Firebase Auth token flow.** `FirebaseUser.getIdToken(forceRefresh)` returns a short-lived (≈1 hour) ID token; the SDK refreshes it transparently. Your backend verifies it with the Firebase Admin SDK — same discipline as [Sign in with Google](#sign-in-with-google): the client's claim that it is signed in means nothing until the server checks the signature. **Custom tokens** invert the direction: your existing backend mints a token that the client exchanges via `signInWithCustomToken`, letting you keep your own user database while using Firebase's client SDKs. **Account linking** attaches a second provider credential to the same UID, which is what stops "I signed in with Google and lost my email account".

**SMS Retriever.** The message must contain your app's 11-character hash string, computed from package name + signing certificate — which means ✅ **the hash differs between debug, upload and Play App Signing keys**, exactly like [SHA fingerprints](#sign-in-with-google), and produces the same "works in debug, silent in production" failure. The flow: start the client, receive the code via a broadcast, extract it, verify server-side.

```mermaid
sequenceDiagram
    participant App
    participant SmsRetriever as SmsRetrieverClient
    participant Backend
    participant Carrier

    App->>SmsRetriever: startSmsRetriever()
    App->>Backend: requestOtp(phone, appHash)
    Backend->>Carrier: send SMS containing code + appHash
    Carrier-->>SmsRetriever: message arrives, hash matches
    SmsRetriever-->>App: broadcast with message body
    App->>App: extract code (regex)
    App->>Backend: verifyOtp(phone, code)
    Backend-->>App: session tokens
```

**Autofill.** Two surfaces. Views declare `android:autofillHints`; Compose declares content types through semantics. ✅ Verified for Compose: `Modifier.semantics { contentType = ContentType.Username }`, with `ContentType.NewUsername` / `ContentType.NewPassword` for registration forms, `LocalAutofillManager.current` for the manager, and `commit()` / `cancel()` to tell the framework a save is (or is not) worth offering. Getting `NewPassword` right on a sign-up screen is what makes a password manager offer to *generate and save* rather than fill.

**Block Store.** ✅ Verified surface: `Blockstore.getClient(context)`, `StoreBytesData.Builder().setBytes(...).setKeys(listOf(key))`, `client.storeBytes(request)`, `RetrieveBytesRequest.Builder().setKeys(...)` or `.setRetrieveAll(true)`, `client.retrieveBytes(request)` returning a `blockstoreDataMap`, and `BlockstoreClient.DEFAULT_BYTES_DATA_KEY`. ✅ Hard limits: **16 byte arrays per app, 4 KB each.** Store an opaque restore token, never a refresh token, and always revalidate server-side.

### 5 · Example
```kotlin
// --- Firebase Auth: attach a verified ID token to every request ------------------------
suspend fun authorizedHeader(): String? {
    val user = FirebaseAuth.getInstance().currentUser ?: return null
    // forceRefresh = false lets the SDK serve a cached token until it nears expiry.
    val token = user.getIdToken(false).await().token ?: return null
    return "Bearer $token"   // server MUST verify this with the Admin SDK
}

// --- SMS Retriever: OTP with no SMS permission -----------------------------------------
class OtpRetriever(private val context: Context) {
    private val received = MutableSharedFlow<String>(extraBufferCapacity = 1)

    private val receiver = object : BroadcastReceiver() {
        override fun onReceive(ctx: Context, intent: Intent) {
            if (intent.action != SmsRetriever.SMS_RETRIEVED_ACTION) return
            val status = intent.extras?.get(SmsRetriever.EXTRA_STATUS) as? Status ?: return
            if (status.statusCode != CommonStatusCodes.SUCCESS) return
            val body = intent.extras?.getString(SmsRetriever.EXTRA_SMS_MESSAGE).orEmpty()
            OTP_PATTERN.find(body)?.value?.let(received::tryEmit)
        }
    }

    fun start() {
        // Times out after ~5 minutes; the SDK stops listening on its own.
        SmsRetriever.getClient(context).startSmsRetriever()
        ContextCompat.registerReceiver(
            context, receiver,
            IntentFilter(SmsRetriever.SMS_RETRIEVED_ACTION),
            SmsRetriever.SEND_PERMISSION,
            null,
            ContextCompat.RECEIVER_EXPORTED   // the broadcast comes from Play services
        )
    }

    fun stop() = runCatching { context.unregisterReceiver(receiver) }

    private companion object { val OTP_PATTERN = Regex("\\b\\d{6}\\b") }
}

// --- Compose autofill: sign-up form ----------------------------------------------------
@Composable
fun SignUpForm(state: SignUpState, onSubmit: () -> Unit) {
    val autofill = LocalAutofillManager.current

    TextField(
        value = state.email,
        onValueChange = state::onEmail,
        modifier = Modifier.semantics { contentType = ContentType.NewUsername }
    )
    TextField(
        value = state.password,
        onValueChange = state::onPassword,
        // NewPassword (not Password) is what makes managers OFFER TO GENERATE and save.
        modifier = Modifier.semantics { contentType = ContentType.NewPassword },
        visualTransformation = PasswordVisualTransformation()
    )
    Button(onClick = {
        onSubmit()
        autofill?.commit()   // tell the framework this credential is worth saving
    }) { Text("Create account") }
}

// --- Block Store: an opaque restore token that survives device transfer -----------------
suspend fun storeRestoreToken(context: Context, token: ByteArray) {
    require(token.size <= 4 * 1024) { "Block Store entries are capped at 4 KB" }
    val request = StoreBytesData.Builder()
        .setBytes(token)
        .setKeys(listOf(RESTORE_KEY))
        .build()
    Blockstore.getClient(context).storeBytes(request).await()
}

suspend fun readRestoreToken(context: Context): ByteArray? {
    val request = RetrieveBytesRequest.Builder().setKeys(listOf(RESTORE_KEY)).build()
    return Blockstore.getClient(context).retrieveBytes(request).await()
        .blockstoreDataMap[RESTORE_KEY]?.bytes   // opaque — the server decides if it's valid
}

private const val RESTORE_KEY = "session_restore_v1"
```

> 🟡 *`FirebaseUser.getIdToken(Boolean)` and `signInWithCustomToken` are long-stable, but the exact `await()` extensions come from `kotlinx-coroutines-play-services`; the SMS User Consent API's current entry points are documented separately from SMS Retriever. Verify both against the artifact versions you pin.*

### 6 · ⚠️ Caveats & gotchas
- 🔴 The SMS Retriever app hash is derived from the **signing certificate**. A backend that hard-codes the debug hash sends messages the production app can never receive — and there is no error, just silence.
- SMS OTP is the weakest common factor: SIM-swap and SS7 interception are real, and NIST has discouraged SMS as an out-of-band authenticator for years. Acceptable as a *primary* sign-in in markets that demand it; poor as a second factor for high-value accounts.
- Magic links open in whichever browser handles the URL, which may not be the one holding a session. Verify the link server-side and require the request to originate from the same device where practical.
- Firebase ID tokens are ~1 hour. `getIdToken(false)` may return a cached token close to expiry; pass `true` only when you have just changed claims — force-refreshing per request is a self-inflicted rate limit.
- 🔵 `AccountManager` still works and still appears in Settings → Accounts, but it requires an authenticator service, a sync adapter mindset and XML configuration. Use it only if you genuinely need a system-visible account (device sync, other apps reading your account list).
- Block Store's 4 KB / 16-entry limits are per app. A JWT can exceed 4 KB once you add claims — another reason to store an opaque handle instead.
- Restoring anything from Block Store on a new device without server revalidation is a session-transfer vulnerability, not a feature.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Firebase Auth means you don't need server-side verification." | The client SDK proves nothing to *your* backend. Verify the ID token with the Admin SDK. |
| "SMS OTP requires `READ_SMS`." | SMS Retriever needs no SMS permission; User Consent needs only a one-time prompt. |
| "Phone auth is more secure than a password." | It moves the attack to the carrier. SIM swap is a routine attack. |
| "Autofill works automatically." | Only if you declare content types. An undeclared field is invisible to providers. |
| "`ContentType.Password` is right for a sign-up form." | `NewPassword` is. It is what triggers generate-and-save. |
| "Block Store can hold my refresh token." | 4 KB, and it crosses devices. Store an opaque handle and revalidate. |
| "`AccountManager` is the Android way to do accounts." | It was, for sync adapters. Credential Manager is the modern entry point. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Firebase Auth | Multi-provider in days; hosted; linking built in | Vendor lock-in; per-MAU pricing; your backend still verifies tokens |
| SMS Retriever | Zero permissions; no manual code entry | Signing-hash fragility; SIM-swap risk; per-message cost |
| Magic links | No password anywhere | Email deliverability; cross-browser handoff; slow |
| Autofill | Big conversion win for a few lines | Silently no-ops if hints are missing; provider-dependent UX |
| `AccountManager` 🔵 | System-visible accounts; other apps can enumerate | Heavy boilerplate; effectively legacy |
| Block Store | Genuine new-device continuity | 4 KB/16 entries; Play services only; must revalidate |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Firebase Auth for small teams / fast multi-provider | Firebase Auth when you already run an IdP | Your own OIDC + AppAuth |
| SMS Retriever where phone is the identity | SMS as a second factor for high-value accounts | Passkeys or TOTP |
| Autofill hints on every credential field | Shipping a form with no hints | `ContentType` / `autofillHints` |
| Block Store for a revalidated restore handle | Block Store for refresh tokens | Encrypted DataStore |
| `AccountManager` 🔵 for system-visible accounts | `AccountManager` for a normal app login | Credential Manager |

### 10 · 🔍 How to observe it
- Print the SMS Retriever app hash for each variant at build time and diff it against what the backend sends. This one check prevents the entire class of silent-OTP failures.
- `adb shell settings get secure autofill_service` shows the active provider; switch providers and re-test — behaviour differs.
- Firebase console → Authentication → Users shows provider linkage per UID; use it to confirm account linking rather than trusting the client.
- Decode a Firebase ID token at a JWT debugger (never with production data) and confirm `aud` is your project ID and `iss` is `https://securetoken.google.com/<project>`.
- Block Store: `storeBytes` then `retrieveBytes` in an instrumentation test; verify the round trip and that oversized payloads fail loudly rather than truncating.

### 11 · 📚 References
- Firebase Authentication: <https://firebase.google.com/docs/auth>
- Managing users / `getIdToken`: <https://firebase.google.com/docs/auth/android/manage-users>
- Verifying ID tokens (Admin SDK): <https://firebase.google.com/docs/auth/admin/verify-id-tokens>
- SMS Retriever API: <https://developers.google.com/identity/sms-retriever/overview>
- SMS User Consent API: <https://developers.google.com/identity/sms-retriever/user-consent/overview>
- Autofill hints and optimisation: <https://developer.android.com/identity/autofill/autofill-optimize>
- Compose autofill: <https://developer.android.com/develop/ui/compose/text/autofill>
- Block Store: <https://developer.android.com/identity/block-store>
- Related: [20 · Firebase & Play Services](20-firebase-and-play-services.md)

---

## Enterprise and advanced auth

### 1 · In one line
Managed apps get configuration pushed by an MDM, authenticate with client certificates through `KeyChain`, gate local access with a Keystore-bound PIN and demand **step-up** re-authentication before operations whose blast radius is large.

### 2 · The problem it solves
Consumer auth assumes the user chooses the provider, the account and the device. Enterprise deployments invert all three: IT chooses the identity provider, provisions the device, pushes the server URL and tenant ID, and expects the app to work on first launch without the employee typing configuration. Meanwhile, regulated apps must prove that a *specific* device is authorised — not merely that someone holds a bearer token — and that a fresh human authorised each high-risk action.

### 3 · Why it was designed this way
Four mechanisms, four distinct threat models:

| Mechanism | Threat it addresses | Platform surface |
|---|---|---|
| Managed configuration | Employees mistyping server URLs; unsupported settings | `RestrictionsManager` + `app_restrictions.xml` |
| mTLS / certificate auth | Bearer-token theft — a certificate can be hardware-bound | `KeyChain`, `X509KeyManager` |
| App-level PIN | Shared/kiosk devices where the OS lock is shared | Keystore key + `setUserAuthenticationRequired` |
| Step-up auth | A stolen unlocked phone performing a transfer | Re-run `BiometricPrompt`, or an ACR/AMR-constrained token |

Managed configuration is a *push* channel rather than a login screen because the whole point is that the employee never configures anything. Certificate auth is stronger than a bearer token for one structural reason: a bearer token is a string that works wherever it is copied, while a private key generated in hardware cannot be copied at all. Step-up exists because session length and operation risk are independent axes — an hour-old session is fine for reading a balance and not fine for moving money.

### 4 · 🏗️ How it works internally
**Managed configuration.** The EMM pushes a bundle; you read it via `RestrictionsManager.getApplicationRestrictions()` and re-read it on `ACTION_APPLICATION_RESTRICTIONS_CHANGED`, since IT can change it at any time. Declare the keys in `res/xml/app_restrictions.xml` so the EMM console can render a form.

**mTLS.** `KeyChain.choosePrivateKeyAlias` shows the system chooser (or, on a managed device, is silently pre-granted by the DPC). You then build an `X509KeyManager` backed by `KeyChain.getPrivateKey` / `getCertificateChain` and hand it to OkHttp's `sslSocketFactory`. Crucially, the private key never leaves the keystore — signing happens inside it.

**Step-up.** Two variants, and the difference matters. *Local* step-up re-runs `BiometricPrompt` with a `CryptoObject` and proves a human is present. *Remote* step-up asks the IdP for a token with a stronger `acr`/`amr` claim, which is what an OIDC-based backend can actually enforce. Local step-up alone is a client-side check — useful UX, no server guarantee.

```mermaid
flowchart TD
  A["User taps 'Transfer £5,000'"] --> B{"Sensitive?"}
  B -- no --> Z["Proceed with current token"]
  B -- yes --> C{"Auth age < 5 min?"}
  C -- yes --> Z
  C -- no --> D["BiometricPrompt with CryptoObject"]
  D -- success --> E["Sign a server-issued challenge with the Keystore key"]
  E --> F["Server verifies signature + freshness → high-assurance token"]
  F --> Z
  D -- failed/cancelled --> G["Abort — no partial state"]
```

Signing a **server-issued challenge** rather than a local nonce is what turns a UI gate into evidence: the server chose the bytes, so a replayed signature is detectable.

### 5 · Example
```kotlin
// --- Managed configuration ---------------------------------------------------------------
class ManagedConfig(private val context: Context) {
    private val restrictions: RestrictionsManager =
        context.getSystemService(Context.RESTRICTIONS_SERVICE) as RestrictionsManager

    fun read(): EnterpriseSettings {
        val b: Bundle = restrictions.applicationRestrictions
        return EnterpriseSettings(
            authServerUrl = b.getString(KEY_AUTH_URL),
            tenantId = b.getString(KEY_TENANT),
            // Defaults matter: an unmanaged install gets no bundle at all.
            requireBiometric = b.getBoolean(KEY_REQUIRE_BIOMETRIC, false)
        )
    }

    /** IT can change policy at any time; re-read rather than caching at startup. */
    fun observe(scope: CoroutineScope, onChange: (EnterpriseSettings) -> Unit) {
        val receiver = object : BroadcastReceiver() {
            override fun onReceive(c: Context, i: Intent) = onChange(read())
        }
        ContextCompat.registerReceiver(
            context, receiver,
            IntentFilter(Intent.ACTION_APPLICATION_RESTRICTIONS_CHANGED),
            ContextCompat.RECEIVER_NOT_EXPORTED
        )
    }

    private companion object {
        const val KEY_AUTH_URL = "auth_server_url"
        const val KEY_TENANT = "tenant_id"
        const val KEY_REQUIRE_BIOMETRIC = "require_biometric"
    }
}

// --- Step-up: sign a SERVER-issued challenge, not a local one ----------------------------
suspend fun stepUp(activity: FragmentActivity, challenge: ByteArray): ByteArray? =
    suspendCancellableCoroutine { cont ->
        val signature = Signature.getInstance("SHA256withECDSA").apply {
            // Key was generated with setUserAuthenticationRequired(true); this init only
            // succeeds once BiometricPrompt has authorised this exact CryptoObject.
            initSign(keyStorePrivateKey(STEP_UP_KEY_ALIAS))
        }

        val prompt = BiometricPrompt(
            activity,
            ContextCompat.getMainExecutor(activity),
            object : BiometricPrompt.AuthenticationCallback() {
                override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                    val signed = result.cryptoObject?.signature?.run {
                        update(challenge); sign()
                    }
                    cont.resume(signed)
                }
                override fun onAuthenticationError(code: Int, msg: CharSequence) = cont.resume(null)
            }
        )

        prompt.authenticate(
            BiometricPrompt.PromptInfo.Builder()
                .setTitle("Confirm transfer")
                .setSubtitle("Authenticate to authorise this payment")
                .setNegativeButtonText("Cancel")
                .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG)
                .setConfirmationRequired(true)
                .build(),
            BiometricPrompt.CryptoObject(signature)
        )
        cont.invokeOnCancellation { prompt.cancelAuthentication() }
    }
```

mTLS wiring, at the level that is stable:

```kotlin
// KeyChain never hands out the raw private key material — signing happens inside the store.
fun clientCertKeyManager(context: Context, alias: String): X509KeyManager =
    object : X509ExtendedKeyManager() {
        override fun chooseClientAlias(t: Array<String>?, i: Array<Principal>?, s: Socket?) = alias
        override fun getCertificateChain(a: String?) = KeyChain.getCertificateChain(context, alias)
        override fun getPrivateKey(a: String?) = KeyChain.getPrivateKey(context, alias)
        override fun getClientAliases(k: String?, i: Array<Principal>?) = arrayOf(alias)
        override fun chooseServerAlias(k: String?, i: Array<Principal>?, s: Socket?) = null
        override fun getServerAliases(k: String?, i: Array<Principal>?) = null
    }
```

> 🟡 *`KeyChain.choosePrivateKeyAlias` parameters and the exact `SSLContext`/`X509TrustManager` plumbing for OkHttp's `sslSocketFactory(factory, trustManager)` vary by API level and OkHttp version. Treat the above as structure and verify against the `KeyChain` reference and your OkHttp release.*

### 6 · ⚠️ Caveats & gotchas
- Managed configuration can arrive **after** first launch and can change mid-session. Code that reads it once in `Application.onCreate` will serve a stale tenant ID for the life of the process.
- `KeyChain` calls are blocking and must not run on the main thread.
- A client certificate has an expiry. Renewal is an operations problem you must design for, and expired-certificate failures present as generic TLS handshake errors that are hard to diagnose from a crash report.
- An app-level PIN that is merely compared in Kotlin is theatre. Bind it to a Keystore key — derive a key from the PIN or gate a Keystore key on it — so that a wrong PIN yields no plaintext.
- Step-up that only flips a local boolean is bypassable by anyone who can attach a debugger. The server must see evidence: a signature over its challenge, or a token with a stronger `acr`.
- A work profile means two instances of your app with entirely separate storage. Do not assume a single account store per device.
- On managed devices, biometric enrolment may be prohibited by policy; `canAuthenticate()` can return `BIOMETRIC_ERROR_NONE_ENROLLED` permanently and your fallback must be usable, not a dead end.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Managed config is read once at startup." | It changes at runtime. Register for `ACTION_APPLICATION_RESTRICTIONS_CHANGED`. |
| "mTLS is just a fancier bearer token." | The key is non-exportable and hardware-bound; a bearer token is a copyable string. |
| "An app PIN adds security on top of the device lock." | Only if it gates a Keystore key. A `==` comparison adds none. |
| "Step-up auth means showing BiometricPrompt again." | That is the UX. The security is the server verifying a signature over its own challenge. |
| "Enterprise auth is the same code with more config." | Different threat model, different failure modes, different support burden. |
| "Work profile apps share the personal profile's accounts." | They are separate installs with separate storage. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Managed configuration | Zero-touch setup; IT-controlled policy | Only on managed devices; needs an EMM to test against |
| mTLS | Device-bound, non-exportable credential | Certificate lifecycle, renewal, and opaque handshake failures |
| App PIN + Keystore | Works on shared devices; independent of the OS lock | Another secret to recover; user friction |
| Step-up | Limits blast radius of a stolen session | Extra round trip and prompt on the highest-value flows |
| Overall | Unlocks regulated and enterprise markets | Substantially larger test matrix and support cost |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Managed config for EMM-deployed apps | Managed config for consumer settings | In-app settings + DataStore |
| mTLS where device identity is required | mTLS for a consumer app | OAuth + PKCE |
| App PIN on shared/kiosk devices | App PIN as a substitute for the device lock | `DEVICE_CREDENTIAL` in `BiometricPrompt` |
| Step-up on money movement, credential change, data export | Step-up on every screen | Session-level auth for ordinary reads |
| Server-verified step-up evidence | A client-side boolean | Signature over a server challenge |

### 10 · 🔍 How to observe it
- Test managed configuration with the Test DPC app; push a changed bundle mid-session and confirm the app reacts without a restart.
- `adb shell dumpsys device_policy` shows the active policies and owner on a managed device.
- For mTLS, capture the handshake with a proxy you control and confirm the client certificate is actually presented — a misconfigured `KeyManager` silently falls back to no certificate and the server rejects it as "anonymous".
- Log step-up as a distinct analytics event with the operation name; the ratio of step-up prompts to completed sensitive operations is your friction metric.
- In a work profile, install both instances and confirm their session stores are independent — a shared store is a data-separation failure.

### 11 · 📚 References
- Android Enterprise developer documentation: <https://developer.android.com/work>
- `RestrictionsManager`: <https://developer.android.com/reference/android/content/RestrictionsManager>
- `KeyChain`: <https://developer.android.com/reference/android/security/KeyChain>
- Android Keystore, user-authentication-bound keys: <https://developer.android.com/privacy-and-security/keystore>
- Security best practices: <https://developer.android.com/privacy-and-security/security-best-practices>
- Related: [18 · Security & Privacy](18-security-and-privacy.md)

---

## Testing auth

### 1 · In one line
Test the state machine and the HTTP behaviour — 401 → refresh → retry, single-flight under concurrency, `invalid_grant` → sign-out — with MockWebServer and fakes; accept that biometrics and credential-provider UI can only be tested through an abstraction plus a small manual matrix.

### 2 · The problem it solves
Auth bugs are the hardest to catch by hand because they are timing-dependent, expiry-dependent and device-dependent. The stampede only appears with concurrent requests near expiry; the sign-out loop only appears when the network is flaky; the release-signing failure only appears in a release build on Play. None of those are reachable by tapping through a debug build, so without tests they ship.

### 3 · Why it was designed this way
Split the surface by what is actually controllable:

| Layer | Testable? | Tool |
|---|---|---|
| Token refresh, retry, single-flight | ✅ Fully | MockWebServer + `runTest` |
| Auth state machine | ✅ Fully | Plain unit tests over a fake store |
| Logout completeness | ✅ Mostly | Instrumentation + fakes asserting each subsystem |
| Credential Manager flows | 🟠 Behind an interface | Fake `CredentialSource` |
| `BiometricPrompt` | 🔴 Not really | Abstraction + manual matrix |
| Play App Signing / SHA registration | 🔴 No | Internal-testing track release |

The reason `BiometricPrompt` resists automation is architectural, not incidental: authentication is performed by system UI in another process, backed by hardware whose whole purpose is being un-spoofable. The emulator's synthetic fingerprint (`adb emu finger touch 1`) exercises the happy path but not `CryptoObject` semantics against real KeyMint, and not `KeyPermanentlyInvalidatedException` on re-enrolment. So you abstract it, unit-test everything on your side of the interface, and keep a short manual checklist for the rest.

### 4 · 🏗️ How it works internally
The single most valuable test in this chapter is the concurrency one, and its shape matters. Enqueue two 401s, one refresh response and two 200s; launch two coroutines; join; then assert the refresh endpoint received **exactly one** request. A sequential test passes even when single-flight is broken, which is why so many codebases have a green refresh test and a live stampede.

Deterministic time is the other prerequisite. Anything reading `System.currentTimeMillis()` directly is untestable; inject a `Clock` (or a `TimeSource`) so the test can place the token one second before expiry.

### 5 · Example
```kotlin
class TokenRefreshTest {
    private lateinit var api: MockWebServer
    private lateinit var authServer: MockWebServer

    @Before fun setUp() {
        api = MockWebServer().apply { start() }
        authServer = MockWebServer().apply { start() }
    }

    @After fun tearDown() { api.shutdown(); authServer.shutdown() }

    @Test
    fun `single 401 triggers one refresh and the request is retried with the new token`() = runTest {
        api.enqueue(MockResponse().setResponseCode(401))
        authServer.enqueue(MockResponse().setResponseCode(200).setBody(REFRESH_BODY))
        api.enqueue(MockResponse().setResponseCode(200).setBody("""{"ok":true}"""))

        val client = clientWithAuthenticator(store = fakeStore(access = "T1", refresh = "R1"))
        val response = client.newCall(Request.Builder().url(api.url("/data")).build()).execute()

        assertEquals(200, response.code)
        assertEquals(1, authServer.requestCount)

        api.takeRequest()   // first attempt, carried the stale token
        val retried = api.takeRequest()
        assertEquals("Bearer T2", retried.getHeader("Authorization"))
    }

    @Test
    fun `concurrent 401s cause exactly one refresh`() = runTest {
        repeat(2) { api.enqueue(MockResponse().setResponseCode(401)) }
        authServer.enqueue(
            MockResponse().setResponseCode(200).setBody(REFRESH_BODY).setBodyDelay(200, MILLISECONDS)
        )
        repeat(2) { api.enqueue(MockResponse().setResponseCode(200).setBody("""{"ok":true}""")) }

        val client = clientWithAuthenticator(store = fakeStore(access = "T1", refresh = "R1"))
        // Must be genuinely concurrent — a sequential loop passes even when the lock is missing.
        val calls = List(2) {
            async(Dispatchers.IO) {
                client.newCall(Request.Builder().url(api.url("/data/$it")).build()).execute().code
            }
        }
        assertEquals(listOf(200, 200), calls.awaitAll())

        // The whole point: N concurrent 401s, ONE refresh.
        assertEquals(1, authServer.requestCount)
    }

    @Test
    fun `invalid_grant signs the user out and does not retry forever`() = runTest {
        api.enqueue(MockResponse().setResponseCode(401))
        authServer.enqueue(
            MockResponse().setResponseCode(400).setBody("""{"error":"invalid_grant"}""")
        )

        val signOut = RecordingForceSignOut()
        val client = clientWithAuthenticator(fakeStore("T1", "R1"), signOut = signOut)
        val response = client.newCall(Request.Builder().url(api.url("/data")).build()).execute()

        assertEquals(401, response.code)          // the call fails, as it should
        assertTrue(signOut.wasCalled)             // and the session is terminated
        assertEquals(1, authServer.requestCount)  // no refresh loop
    }

    @Test
    fun `network failure during refresh does NOT sign the user out`() = runTest {
        api.enqueue(MockResponse().setResponseCode(401))
        authServer.enqueue(MockResponse().setSocketPolicy(SocketPolicy.DISCONNECT_AT_START))

        val signOut = RecordingForceSignOut()
        val client = clientWithAuthenticator(fakeStore("T1", "R1"), signOut = signOut)
        runCatching { client.newCall(Request.Builder().url(api.url("/d")).build()).execute() }

        assertFalse(signOut.wasCalled)  // offline is not signed out
    }

    private companion object {
        const val REFRESH_BODY =
            """{"access_token":"T2","refresh_token":"R2","expires_in":3600}"""
    }
}
```

The abstraction that makes the untestable parts testable:

```kotlin
/** Production wraps CredentialManager; tests supply a fake. Nothing else knows the difference. */
interface CredentialSource {
    suspend fun signIn(activity: Activity): SignInOutcome
}

sealed interface SignInOutcome {
    data class Password(val id: String, val password: String) : SignInOutcome
    data class Passkey(val responseJson: String) : SignInOutcome
    data class GoogleId(val idToken: String) : SignInOutcome
    data object NoCredential : SignInOutcome
    data class Failed(val cause: Throwable) : SignInOutcome
}

class FakeCredentialSource(private val outcome: SignInOutcome) : CredentialSource {
    var invocations = 0; private set
    override suspend fun signIn(activity: Activity): SignInOutcome {
        invocations++
        return outcome
    }
}

/** Same trick for biometrics: the ViewModel depends on this, never on BiometricPrompt. */
interface BiometricGate {
    suspend fun authenticate(activity: FragmentActivity, purpose: Purpose): GateResult
}
```

### 6 · ⚠️ Caveats & gotchas
- A sequential "two requests" test does not test single-flight. Use `async` on a real dispatcher and a delayed refresh response, or the assertion is meaningless.
- Never commit real tokens, client secrets or service-account JSON to test fixtures. Use obviously-fake values (`"T1"`, `"R1"`) so a leak is unambiguous.
- Test accounts must be excluded from production analytics and crash reporting, or your funnel and stability metrics quietly include QA. Tag them server-side, not by email-suffix matching on the client.
- `MockWebServer` gives you a real socket, so `runTest`'s virtual time does not skip real network delays. Keep delays small and be explicit about dispatchers.
- Emulator biometrics: enrol first, then `adb emu finger touch 1`. It never reproduces `KeyPermanentlyInvalidatedException` faithfully; that needs a physical device and a re-enrolment.
- Passkeys need a real device with a screen lock plus a live `assetlinks.json` reachable over HTTPS. There is no offline unit test for a WebAuthn ceremony.
- Robolectric can host `BiometricPrompt` classes but cannot authenticate. Assert that you *called* it; assert nothing about the result.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "We have a refresh test, so refresh works." | If it isn't concurrent, it doesn't test the bug that actually happens. |
| "Biometrics can be tested on the emulator." | The happy path can. `CryptoObject` against real KeyMint and invalidation cannot. |
| "Espresso can drive the Credential Manager sheet." | It is system UI in another process. Use UI Automator at best; prefer an abstraction. |
| "Integration tests against the real IdP are the gold standard." | They are flaky, rate-limited and slow. Use them as a small smoke suite, not the main suite. |
| "Testing logout means asserting the token is gone." | It means asserting all eight subsystems are clean. |
| "Release-signing failures would show up in tests." | They cannot. Only an internal-testing-track release exercises Play App Signing. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| MockWebServer | Scripts exact status/timing sequences; catches the stampede | Real sockets, so real time; small flake surface |
| Fakes behind interfaces | Fast, deterministic, no device | The interface must not leak provider types |
| Instrumentation | Exercises real storage and Keystore | Slow; needs devices in CI |
| Manual matrix | The only way to cover biometrics/passkeys/signing | Costs time every release; needs discipline |
| Overall | Catches the expensive bugs before users do | Auth tests are a real, ongoing investment |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| MockWebServer for 401/refresh/retry | Hitting the real IdP in unit tests | Scripted responses |
| Concurrent tests for single-flight | Sequential "two calls" tests | `async` + delayed refresh |
| `CredentialSource` / `BiometricGate` fakes | Mocking `CredentialManager` directly | Own interface, own fake |
| Injected `Clock` | `System.currentTimeMillis()` in production code | A `Clock` you can advance |
| Internal-track release for signing checks | Assuming debug behaviour matches release | A real Play-signed build |

### 10 · 🔍 How to observe it
- Assert `authServer.requestCount == 1` in the concurrency test. That single line is the regression guard for the whole stampede class.
- Add a CI job that runs the auth test suite with `--tests '*Auth*' --tests '*Token*'` so it is fast enough to gate every PR.
- Track flakiness on auth tests specifically; a newly flaky refresh test usually means a real race, not a bad test.
- Keep a written release checklist for what cannot be automated: sign-in on a Play-signed internal build, passkey create + use on two devices, biometric re-enrolment recovery, logout completeness.
- Verify test-account exclusion by querying analytics for known test UIDs after a QA cycle; if they appear, the exclusion is not working.

### 11 · 📚 References
- MockWebServer: <https://github.com/square/okhttp/tree/master/mockwebserver>
- Testing on Android: <https://developer.android.com/training/testing>
- Related: [17 · Testing](17-testing.md) · [12 · Networking, Serialization & Images](12-networking-serialization-images.md)

---

## Auth failure-mode catalogue

### 1 · In one line
Auth failures are diagnosable from three signals — **which build**, **which device**, and **which side rejected** — and the table below maps symptom to cause to fix for the failures that actually reach production.

### 2 · The problem it solves
Auth bugs arrive as user reports, not stack traces. "I can't sign in" covers a wrong SHA fingerprint, a missing `assetlinks.json`, a rotated refresh token, a hijacked redirect and a busy fingerprint sensor — five unrelated causes with one symptom. Without a triage structure, every report becomes an open-ended investigation, and the ones that only reproduce on Play-signed release builds get closed as "cannot reproduce".

### 3 · Why it was designed this way
The catalogue is organised by the three questions that partition the space fastest:

| Question | If the answer is… | The cause is almost certainly… |
|---|---|---|
| **Which build?** | Debug works, release does not | Signing identity: SHA-256 fingerprint, `assetlinks.json`, SMS Retriever hash |
| **Which device?** | One device works, another does not | Device state: no screen lock, no enrolled biometric, no Play services, old API level |
| **Which side rejected?** | Server 400/401 vs a client exception | Server = token/claim validation; client = configuration or provider availability |

Those three cut the search space by roughly an order of magnitude each, which is why they come before reading any code.

### 4 · 🏗️ How it works internally
**The catalogue.**

| Symptom | Likely cause | Fix |
|---|---|---|
| Sign-in works in debug, fails in release | The OAuth/Firebase client has the debug or upload SHA registered, but Play App Signing re-signed the build with a different key | Register **all three** fingerprints — debug, upload, and the Play app-signing certificate from Play Console → Setup → App integrity |
| Passkey works on one device, fails on another | `assetlinks.json` missing the app-signing SHA-256, an RP ID mismatch, or the second device has no screen lock | Publish every signing fingerprint in `assetlinks.json`; confirm the server's `rp.id` is the exact domain; require a screen lock before offering passkeys |
| Passkey registration fails only in the app, works on web | `assetlinks.json` not reachable, wrong `relation`, or served with a redirect/wrong content type | It must be at `https://<domain>/.well-known/assetlinks.json`, HTTPS, no redirect, `application/json`, with `delegate_permission/common.get_login_creds` |
| `BiometricPrompt` returns `ERROR_HW_UNAVAILABLE` | Sensor busy, disabled by policy, or unavailable during a lockout window | Call `canAuthenticate()` before prompting; treat it as transient; fall back to `DEVICE_CREDENTIAL` or password |
| Repeated logouts roughly every token lifetime | Concurrent 401s each refresh; rotation invalidates the family; reuse detection kills the session | Single-flight `Mutex` **with the double-check inside the lock**; see [Token refresh](#token-refresh) |
| Infinite 401 → refresh → 401 loop | Retrying with a token the server will never accept | Cap retries via `responseCount(response)`; return `null` past the threshold |
| Users signed out when the train enters a tunnel | Network `IOException` treated as `invalid_grant` | Branch on the error: transient ⇒ keep the session and surface `Offline` |
| OAuth callback opens a different app | Another app registered the same custom scheme | Prefer App Links (`https` + verified `assetlinks.json`); always validate `state`; never rely on the scheme alone |
| IdP shows "this browser is not secure" | The flow runs in a `WebView` | Use Custom Tabs / AppAuth — see [Custom OAuth](#custom-oauth-and-oidc-providers) |
| Backend rejects a valid-looking ID token | `aud` is the Android client ID rather than the **server** client ID, or `iss` isn't checked | Request the token with the server client ID; verify signature, `iss`, `aud`, `exp` and `nonce` server-side |
| Token survives logout | One storage layer was missed — DataStore, in-memory cache, cookies, a widget, a cached OkHttp client | One `LogoutUseCase` that wipes every layer, with DI-collected caches — see [Logout and revocation](#logout-and-revocation) |
| `NoCredentialException` on first launch | No saved credential matched the request; the user has nothing yet | Normal control flow, not an error. Show sign-up / explicit sign-in |
| Key invalidated after enrolling a new fingerprint | `setInvalidatedByBiometricEnrollment(true)` did its job | Catch `KeyPermanentlyInvalidatedException` at `Cipher.init()`, delete the alias, regenerate, re-enrol the secret |
| Session lost after device restore | Keystore-wrapped data is device-bound; backup exclusion is working as designed | Decide the policy explicitly: Block Store for an opaque, server-revalidated handle, or a clean re-auth path |
| Login screen flashes on every cold start | Two-state auth model; `Unknown` collapsed into `SignedOut` | Add the `Unknown` state — see [Session restoration](#session-restoration-across-process-death) |
| OTP never arrives in production only | The SMS Retriever app hash is derived from the signing certificate and differs per build variant | Compute the hash per variant; have the backend select it by build |
| Autofill never offers to fill | No content-type semantics / `autofillHints` on the fields | Add `ContentType.Username` / `NewPassword` or `android:autofillHints` |
| Crash reports contain JWTs | Header or exception-body logging | Redact `Authorization`, `Cookie`, `Set-Cookie` and token bodies in the logging interceptor |
| Clock-skew expiry errors on a handful of devices | Device clock wrong; local `exp` comparison disagrees with the server | Refresh with a ~60 s buffer; treat 401 as authoritative regardless of local time |
| Multi-account data leak between accounts | A global singleton session or cache | Key every store, cache, job tag and notification ID by account ID |

**The escalation ladder** when the table does not resolve it: reproduce on a Play-signed internal-track build → capture the exact server error body (not just the status) → confirm the fingerprint/asset-links/hash triple → check `canAuthenticate()` and Play services availability on the failing device → only then read code.

### 5 · Example
```kotlin
/**
 * Turns opaque auth failures into a single, greppable diagnostic line.
 * Deliberately logs no credential material — only the classification.
 */
fun classify(error: Throwable): AuthDiagnosis = when (error) {
    // Not an error: the user simply has no matching credential yet.
    is NoCredentialException ->
        AuthDiagnosis("no_credential", "Show explicit sign-in/sign-up", fatal = false)

    // Keystore key destroyed by biometric re-enrolment. Recoverable, but needs re-enrolment
    // of the wrapped secret — surfaces at Cipher.init(), not in the biometric callback.
    is KeyPermanentlyInvalidatedException ->
        AuthDiagnosis("key_invalidated", "Delete alias, regenerate, re-enrol secret", fatal = false)

    // Network. Says nothing about token validity — must NOT sign the user out.
    is IOException ->
        AuthDiagnosis("transient_network", "Retry with backoff; stay signed in", fatal = false)

    is HttpException -> when {
        error.code() == 400 && error.errorBodyContains("invalid_grant") ->
            AuthDiagnosis("refresh_rejected", "Force sign-out", fatal = true)
        error.code() == 401 ->
            AuthDiagnosis("token_rejected", "Refresh once, then sign out", fatal = false)
        else -> AuthDiagnosis("http_${error.code()}", "Inspect server error body", fatal = false)
    }

    else -> AuthDiagnosis("unknown", "Capture build variant + device state", fatal = false)
}

data class AuthDiagnosis(val code: String, val action: String, val fatal: Boolean)

/** Emit the three triage facts with every auth failure so reports are actionable. */
fun report(diagnosis: AuthDiagnosis, context: Context) {
    analytics.log(
        "auth_failure",
        mapOf(
            "code" to diagnosis.code,
            "build" to BuildConfig.BUILD_TYPE,
            "signing_sha256" to signingCertSha256(context).takeLast(8), // suffix only
            "biometric_status" to BiometricManager.from(context)
                .canAuthenticate(BiometricManager.Authenticators.BIOMETRIC_STRONG),
            "play_services" to GoogleApiAvailability.getInstance()
                .isGooglePlayServicesAvailable(context)
        )
    )
}
```

Logging the **last eight characters** of the signing fingerprint is the trick that collapses the single most expensive failure class: one glance at a report tells you whether the failing install was signed by the key you registered.

### 6 · ⚠️ Caveats & gotchas
- The single most common root cause in this table is signing identity, and it is invisible in debug builds by construction. Test sign-in on an internal-track release before every launch.
- `assetlinks.json` is cached by Google's verification infrastructure. After fixing it, re-verification is not instantaneous — do not conclude the fix failed within minutes.
- Never log tokens while diagnosing, even temporarily. Debug logging is how tokens end up in bug-report attachments and support tickets.
- A generic "sign-in failed" toast destroys diagnosability. Carry an internal code even when the user-facing message stays friendly.
- Devices without Play services (some markets, some AOSP builds) fail Google-specific paths entirely; detect and offer another route rather than showing an error.
- Emulators lack real biometric hardware and some passkey capabilities — an emulator-only failure is often not a bug.
- Correlate client and server logs with a request ID. Without one, "the server rejected it" and "the client never sent it" are indistinguishable.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "It works on my device, so it works." | Your device has your debug key, your Google account, an enrolled fingerprint and Play services. |
| "The user is on an old app version." | Check the signing fingerprint before the version. It is the more common cause. |
| "Auth failures are IdP problems." | The overwhelming majority are configuration on your side: fingerprints, redirect URIs, asset links, audiences. |
| "A 401 means the token is invalid." | It may mean a clock disagreement, a wrong audience, or a revoked *account*. Read the error body. |
| "We'll add diagnostics when we see failures." | You will then be blind exactly when you need sight. Instrument first. |
| "`ERROR_HW_UNAVAILABLE` means broken hardware." | It is usually transient — sensor busy, lockout window, or policy. Retry and fall back. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ A structured catalogue | ❌ Cost |
|---|---|---|
| Triage speed | Minutes instead of days for known failures | Must be maintained as APIs change |
| Support quality | Front-line staff can resolve common cases | Needs writing and training |
| Instrumentation | Three logged facts resolve most reports | Extra analytics events and payload discipline |
| Coverage | Covers what actually happens in production | Novel failures still need real investigation |
| Privacy | Codes and truncated fingerprints only | Requires review that nothing sensitive leaks |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Triage by build → device → rejecting side | Reading code first | The three questions |
| Internal-track release for signing checks | Concluding from a debug build | A Play-signed build |
| Internal error codes alongside friendly text | A single generic failure message | Coded diagnostics |
| Truncated fingerprint in telemetry | Logging tokens to diagnose | Classification only |
| Treating `NoCredentialException` as UX | Showing it as an error | A sign-up path |

### 10 · 🔍 How to observe it
- Dashboard `auth_failure` by `code` × `build` × app version. A spike confined to one build type is a signing problem, full stop.
- `adb shell dumpsys package <package> | Select-String -Context 0,10 "Domain verification"` shows App Links verification state on-device.
- `keytool -list -v -keystore <store>` and Play Console → Setup → App integrity give you the fingerprints to compare against what is registered.
- `curl -sSI https://<domain>/.well-known/assetlinks.json` — check for `200`, `application/json`, and no redirect.
- Log `canAuthenticate()` status codes as a distribution; a large `BIOMETRIC_ERROR_NONE_ENROLLED` share means your biometric-only flow has no viable path for a big slice of users.
- Correlate a client request ID into server logs so both halves of a failure are one search.

### 11 · 📚 References
- App Links verification: <https://developer.android.com/training/app-links/verify-android-applinks>
- Digital Asset Links: <https://developers.google.com/digital-asset-links/v1/getting-started>
- `BiometricManager` status codes: <https://developer.android.com/reference/androidx/biometric/BiometricManager>
- Verifying Google ID tokens: <https://developers.google.com/identity/gsi/web/guides/verify-google-id-token>
- Related: [17 · Testing](17-testing.md) · [16 · Gradle, Build, R8 & Delivery](16-gradle-build-r8-delivery.md)

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| OkHttp token refresh path | **Chain of Responsibility** ✅ ([Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility)) | Interceptors and the authenticator form an ordered handler list; each may decorate, retry, short-circuit or delegate to the next. | Handler = `Interceptor`/`Authenticator`; Context = `Chain`/`Response`; Request = `Request`; Client = `OkHttpClient`, which owns the ordering. |
| `GetCredentialRequest` assembly | **Builder** ✅ ([Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder)) | Heterogeneous credential options are accumulated and frozen into an immutable request. | Product = `GetCredentialRequest`; Parts = `GetPasswordOption`, `GetPublicKeyCredentialOption`, Google ID options; Director = the sign-in repository. |
| Credential option selection | **Strategy** ✅ ([Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy)) | Password, passkey and federated options are interchangeable ways of proving the same identity; the provider picks a viable one at runtime. | Strategy = credential option; Context = provider UI; Result = a typed `Credential` subclass. |
| `CredentialManager` | **Facade** 🟡 ([Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade)) | One API over password managers, platform passkeys, federated identity and provider UI. Facade-*like* only: the providers retain genuine behaviour rather than being passive subsystems. | Facade = `CredentialManager`; Subsystems = credential providers, Play services, platform; Client = the auth repository. |
| AppAuth `AuthState` | **State** ✅ ([State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#state)) | Behaviour differs by state — needs authorization, has a valid token, needs refresh, failed — and transitions are driven by protocol responses. | State = `AuthState`; Context = the auth repository; Transitions = authorization/token responses. |
| OAuth redirect delivery | **Command** 🟡 ([Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command)) | The redirect `Intent` is a deferred, serialisable request that triggers token exchange when delivered. Not pure GoF: the OS, not your code, constructs and dispatches it. | Message = redirect `Intent`; Receiver = redirect Activity; Invoker = the system's intent resolver. |
| `BiometricPrompt` callbacks | **Observer** 🟡 ([Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer)) | The app registers for success/error/failure events emitted by system UI. Callback-based and single-subscriber, so not a general observable. | Subject = the system prompt session; Observer = `AuthenticationCallback`; Event = `AuthenticationResult`. |
| `KeyGenParameterSpec.Builder` | **Builder** ✅ | Key authorisations are declared incrementally and frozen before the key exists — they can never be widened afterwards. | Product = `KeyGenParameterSpec`; Receiver = Keystore/KeyMint; Client = the security module. |
| `LogoutUseCase` + `Set<AccountScopedCache>` | **Composite** 🟡 ([Composite](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#composite)) | Many caches are treated uniformly through one `evict(accountId)` call. Composite-*like*: the collection is flat and DI-assembled rather than a recursive tree. | Component = `AccountScopedCache`; Composite = the injected `Set`; Client = `LogoutUseCase`. |
| Compose autofill semantics | **Declarative metadata** 🟡, *not* GoF Adapter | `Modifier.semantics { contentType = … }` annotates nodes so the framework can match fields. Despite "adapting" UI to autofill, no object wraps an incompatible interface. | Metadata owner = the semantics node; Consumer = the autofill framework; Client = the text field. |

```mermaid
flowchart LR
    Repo[AuthRepository] --> Builder[GetCredentialRequest builder]
    Builder --> Req[GetCredentialRequest]
    Repo --> CM[CredentialManager - facade-like]
    CM --> Provider[Credential provider - strategy]
    Provider --> Cred[Typed Credential]
    Cred --> Backend[Server verifier - the actual authority]
```

⚠️ **Naming trap:** OkHttp's `Authenticator` is not "the authentication system" — it is a retry hook for HTTP challenges, and it is the *only* place in this chapter where blocking is correct. Likewise `CredentialManager` is a facade over *credential retrieval*, not an authority on identity: your backend remains the only thing that decides who the user is.

---

## 🎤 Senior-level questions

1. **Why is Authorization Code with PKCE the only correct OAuth flow for a mobile app?**
   - **Answer:** An Android app is a **public client** — anything shipped in the APK is extractable, so it cannot hold a client secret and therefore cannot authenticate itself to the token endpoint. PKCE substitutes proof of possession for proof of identity: the app generates a random `code_verifier`, sends `S256(verifier)` up front, and presents the verifier at redemption. A stolen authorization code is then useless to anyone who did not generate the verifier. Implicit is dead because it returns tokens in a URL fragment — logged, cached and interceptable, with no way to bind them to the requester; ROPC is dead because it requires the app to handle the raw password, which defeats federation and MFA. RFC 8252 and the OAuth 2.0 Security BCP both say this explicitly.

2. **Why did Google build Credential Manager rather than continue Smart Lock, One Tap, Google Sign-In and FIDO2 separately?**
   - **Answer:** Those four APIs had four call shapes, four result types and four failure modes, and an app that wanted "password or passkey or Google" had to orchestrate all of them and invent its own precedence rules. Worse, passwords, passkeys and federated identity were competing for the same moment in the UI. Credential Manager collapses them into one request carrying several *options*, one bottom sheet, and one typed result — which also lets third-party password managers participate on equal footing with Google, something the old surface could not do. The costs are a broader exception matrix, a hard dependency on an Activity context, and provider capability that varies by device.

3. **A user says sign-in works when your QA team tests it, but fails for everyone on the Play Store. Diagnose it.**
   - **Answer:** Almost certainly a signing-certificate mismatch. Google identity flows bind the OAuth client to `package name + signing certificate fingerprint`. QA sideloads a build signed with the debug or upload key, which is registered; Play App Signing re-signs the uploaded artifact with a *different* key whose SHA-256 was never added. The fix is to take the app-signing certificate fingerprint from Play Console → Setup → App integrity and register it alongside the debug and upload fingerprints — and, if you use passkeys, add it to `assetlinks.json` too, and for SMS Retriever recompute the app hash. Confirm with an internal-testing-track release, never a debug build.

4. **Twenty concurrent API calls after token expiry cause a logout. Walk through exactly what happens and how you fix it.**
   - **Answer:** All twenty requests carry `T1` and all twenty get a 401. Each enters `authenticate()` and captures `staleToken = T1`. Without a lock, twenty refresh calls go out with `R1`. The first succeeds and — under rotation — the server invalidates `R1` and issues `R2`. The remaining nineteen present the now-dead `R1`; a server with reuse detection concludes the token family is compromised and revokes everything, so even `R2` dies and the app force-logs-out. The fix has two parts, and only having the first is the common half-fix: a `Mutex` so refreshes serialise, **and** a re-read inside the lock comparing the store's current token to `staleToken`, so the nineteen waiters recognise that a refresh already happened and reuse `T2` instead of refreshing again.

5. **Why is a biometric success callback not real security, and what makes it real?**
   - **Answer:** `onAuthenticationSucceeded` is a message from system UI into your process. Anything that already controls your process — a repackaged APK, a Frida hook, a debugger — can invoke the same continuation without a finger ever touching the sensor. It is a UI gate. It becomes security when the authentication *unlocks a key*: generate a Keystore key with `setUserAuthenticationRequired(true)`, pass a `Cipher`/`Signature` initialised with it inside a `CryptoObject`, and perform the sensitive operation with the object returned in the result. Now KeyMint — in the TEE or StrongBox, outside your process — refuses to operate without a fresh hardware auth token, and there is no branch to hook. The price is recovery complexity: `KeyPermanentlyInvalidatedException` at `Cipher.init()` after re-enrolment, which you must handle.

6. **How do passkeys actually prevent phishing, as opposed to merely making it harder?**
   - **Answer:** Because the origin is checked by the *authenticator*, not the human. The private key is bound to a relying party ID, and the platform will only sign a challenge when the calling origin matches the RP ID — on Android, established through Digital Asset Links. A phishing site at a lookalike domain cannot get a signature for your RP ID no matter how convincing it is, and there is no reusable secret to type into it anyway. Compare a password, where the only origin check is a human reading a URL bar. The residual attack surface moves to account recovery and to the fallback path, which is why a passkey rollout with a weak "email me a reset link" escape hatch keeps the phishing risk it thought it removed.

7. **Why must the OAuth flow use Custom Tabs rather than a `WebView`, given a `WebView` is easier to style?**
   - **Answer:** Three structural reasons. First, a `WebView` gives the host app `evaluateJavascript` and full navigation control over the IdP's page — so the app *could* read the password, meaning the user is being trained to type credentials into an app-controlled surface. Second, a `WebView` has its own cookie jar, so there is no SSO: the user re-authenticates in every app. Third, major IdPs detect and refuse embedded user agents outright, so the flow simply stops working. Custom Tabs run the real browser in its own process with the origin visible, the browser's cookies and the user's password manager. The styling loss is the intended trade.

8. **`EncryptedSharedPreferences` is deprecated. What replaces it and why is the replacement better?**
   - **Answer:** The `androidx.security:security-crypto` release notes deprecated all APIs in favour of platform APIs and direct Android Keystore use. The replacement is a composition rather than a drop-in: Proto DataStore for typed transactional storage, an explicit AEAD primitive for encryption, and Android Keystore for the key. It is better because the original bundled key management, serialisation and storage into one type, so you could not fix any of them independently — and it inherited `SharedPreferences`' synchronous whole-file semantics. Splitting them means the Keystore part tracks StrongBox and KeyMint improvements without a library release. It costs roughly forty lines that used to be one factory call, and it forces you to decide explicitly what happens when decryption fails — which was always a real case, just an invisible one.

9. **Where exactly does `KeyPermanentlyInvalidatedException` surface, and what is the correct recovery?**
   - **Answer:** Not in the biometric callback — at `Cipher.init()` (or `Signature.initSign()`), *before* you ever show the prompt, because that is where KeyMint is asked to use the key. It means the key's authorisations are no longer satisfiable: a new biometric was enrolled and the key was created with `setInvalidatedByBiometricEnrollment(true)` (the default from API 24), or the screen lock was removed. Recovery is to delete the alias, generate a fresh key, and re-derive whatever the key protected — which is only possible if the protected data is recoverable another way. That is the design constraint people miss: never let a biometric-bound key be the sole custodian of something irreplaceable. Gate the *refresh token* with it, not the user's only copy of their data.

10. **How should logout work in a multi-account app, and what usually gets missed?**
    - **Answer:** As one idempotent, account-parameterised use case that runs in order: read the refresh token, best-effort server revoke, atomically wipe the durable and in-memory tokens, cancel `WorkManager` work by an `account:$id` tag, clear credential-provider state, clear WebView cookies and storage if you host web content, evict account-scoped caches, then publish `SignedOut`. What gets missed is everything that is not the token file: a running worker holding an in-memory client, notifications from the previous account, a home-screen widget still rendering cached data, and the credential provider instantly re-offering the account the user just left. The multi-account failure specifically is any global `clearAll()` — every store, cache, job tag and notification ID must be keyed by account from day one, because retrofitting that later means auditing every call site.

11. **What does `NoCredentialException` mean, and how should the UI treat it?**
    - **Answer:** It means no credential satisfied the request's constraints — no saved password of the right type, no passkey for this RP, no authorised Google account. It is not a system failure and usually is not an error at all: it is the normal state of a first-time user. Treat it as control flow that routes to explicit sign-up or a visible sign-in button, never as a red toast. The idiomatic pattern is to try the fast path first (authorised accounts only), catch this exception, and fall back to the broad path on an explicit user action. Log the exception *type* and the flow state, never the request contents.

12. **How does token refresh interact with `WorkManager`, and what must a worker do differently?**
    - **Answer:** Workers use the same `OkHttpClient` and therefore the same `Authenticator` and the same `Mutex` — which is exactly why the client must be a singleton. A per-worker client silently reintroduces the stampede with more parallelism than the foreground ever had. The behavioural difference is failure handling: no user is watching, so a transient refresh failure must return `Result.retry()` and let backoff handle it, not `Result.failure()`, which surfaces an error state to nobody. Only `invalid_grant` should escalate to forced sign-out, and after a sign-out the logout path must cancel the account's work by tag — otherwise a worker enqueued before logout wakes up, refreshes, and re-persists a session the user just ended.

13. **Why is an `Unknown` auth state necessary, and what breaks without it?**
    - **Answer:** Because reading the encrypted store and validating with the server are both asynchronous, so at the instant the process starts you genuinely do not know whether the user is signed in. With only two states, "not yet loaded" collapses into "signed out" and every cold start flashes a login screen at an authenticated user — the most-reported symptom of a two-state model. It also breaks deep links: a notification tap navigates to an account screen, which fires a request with no token, 401s, and races the restoration path. Four states fix both — `Unknown` renders a splash and gates navigation, `SignedOut` shows auth, `Authenticated` proceeds, and `Offline` (distinct from signed out) renders cached content when the refresh fails for network reasons.

14. **Your app has a `CryptoObject`-bound biometric flow. A user enrols a new fingerprint and now cannot open the app at all. Is that correct behaviour?**
    - **Answer:** The invalidation is correct and deliberate — it is what stops an attacker who compels a device unlock from adding their own fingerprint and inheriting access to keys the owner authorised. What is incorrect is the dead end. The app must catch the exception at `Cipher.init()`, explain that security settings changed, and route to a full re-authentication that re-derives the key material: sign in with the password or passkey, obtain a fresh refresh token, generate a new Keystore key, and re-wrap. If that path does not exist, the biometric key was made the sole custodian of something it should never have solely owned.

15. **When is `runBlocking` acceptable in an OkHttp `Authenticator`, and why is that not a contradiction?**
    - **Answer:** `Authenticator` is a plain `fun interface` whose method is `authenticate(route: Route?, response: Response): Request?` — synchronous by contract, and invoked by OkHttp on its own I/O thread as part of a call that is already blocked waiting for a retry decision. There is no main thread to starve and no coroutine to suspend into, so bridging to suspending refresh code with `runBlocking` is the correct implementation rather than a workaround. The contradiction people expect comes from the usual rule, which is about the *main* thread. What would genuinely be wrong is the same bridge inside an `Interceptor` invoked from a main-thread call, or writing `override suspend fun authenticate(...)`, which does not compile against the interface.

---

## ✅ Best practices checklist

- 🔴 Use Authorization Code + PKCE for every OAuth flow; never Implicit, never ROPC.
- 🔴 Treat the app as a public client — no client secrets, API secrets or service-account keys in the APK.
- 🔴 Verify every ID token server-side: signature against the provider's rotating JWKS, `iss`, `aud` (your **server** client ID), `exp`, and `nonce`.
- 🔴 Never trust a JWT you decoded on the device. Client-side decoding is for display only.
- 🔴 Register debug, upload **and** Play app-signing SHA-256 fingerprints with every identity client, and re-verify before each launch.
- 🔴 Use Custom Tabs or AppAuth for third-party IdP flows; never a `WebView`.
- 🔴 Bind sensitive operations to a Keystore `CryptoObject`; a biometric callback alone is a UI gate, not security.
- 🔴 Put refresh in an OkHttp `Authenticator` guarded by a `Mutex` **with a re-read inside the lock**, and cap retries with `responseCount`.
- 🔴 Force sign-out only on `invalid_grant`-shaped failures; never on an `IOException`.
- 🟠 Store the refresh token in an encrypted, backup-excluded file; keep access tokens in memory only.
- 🟠 Do not adopt `EncryptedSharedPreferences` in new code — its APIs are deprecated in favour of platform APIs and direct Keystore use.
- 🟠 Exclude the session file in both `data_extraction_rules.xml` (cloud-backup *and* device-transfer) and `backup_rules.xml`; do not disable backup wholesale.
- 🟠 Model auth as four states — `Unknown`, `Authenticated`, `Offline`, `SignedOut` — and gate deep links on `Unknown`.
- 🟠 Route logout through one idempotent, account-keyed use case that also cancels work, clears credential state, cookies, notifications and caches.
- 🟠 Key every store, cache, job tag and notification ID by account ID from day one, even for a single-account product.
- 🟠 Prefer Credential Manager for passwords, passkeys and Sign in with Google; migrate off the legacy Google Sign-In SDK and Smart Lock.
- 🟠 Treat `NoCredentialException` as normal control flow with an explicit sign-up path, not an error.
- 🟠 Publish `assetlinks.json` with every signing fingerprint over HTTPS with no redirect before enabling passkeys.
- 🟠 Handle `KeyPermanentlyInvalidatedException` at `Cipher.init()` with a real re-enrolment path; never let a biometric key solely own irreplaceable data.
- 🟠 Check `BiometricManager.canAuthenticate()` before prompting and design a usable non-biometric fallback.
- 🟠 Use App Links with domain verification for OAuth redirects, and validate `state` on every callback.
- 🟠 Use SMS Retriever or SMS User Consent for OTP; never request `READ_SMS`.
- 🟠 Declare autofill content types on every credential field, using `NewUsername`/`NewPassword` on sign-up.
- 🟠 Test 401 → refresh → retry with MockWebServer, including a genuinely **concurrent** test asserting exactly one refresh.
- 🟠 Redact `Authorization`, `Cookie` and token bodies from logs, analytics and crash reports; keep test accounts out of production analytics.

**Previous:** [← 22 · KMP, Form Factors & On-Device AI](22-kmp-and-beyond.md) · **Index:** [README](README.md) · **Next:** [24 · Library & API Design, AAR & Maven Publishing →](24-library-design-and-publishing.md)
