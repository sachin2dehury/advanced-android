# 23 · Authentication & Identity

> Signing in is a conversation between a person, an app that anyone can take apart, and a server that has to decide whom to believe. This chapter follows that conversation message by message. One question runs through it: **what is the app allowed to claim, and what must the server check for itself?** The app can make signing in pleasant and can prove that it holds a key. It never decides who the user is.

You need coroutines ([03](03-coroutines-and-flow.md)), `ViewModel` and process death ([07](07-lifecycle-viewmodel-navigation.md)) and the basics of OkHttp ([12](12-networking-serialization-images.md)). You do not need any cryptography; the four ideas used here (hash, signature, key pair, encryption) are explained where they first matter.

1. **Start here:** [one user signs in, step by step](#-beginner-mental-model--60-second-intuition).
2. **Keeping a user signed in:** [Why it is hard](#why-mobile-auth-is-hard) · [Token storage](#token-storage) · [Token refresh](#token-refresh) · [After the process dies](#session-restoration-across-process-death)
3. **Ways of signing in:** [Concepts and grants](#auth-concepts) · [OAuth in a browser](#custom-oauth-and-oidc-providers) · [PKCE](#pkce-mechanics) · [Credential Manager](#credential-manager) · [Passkeys](#passkeys-webauthn-and-fido2) · [Google](#sign-in-with-google) · [Biometrics](#biometricprompt)
4. **Leaving and coming back:** [Sign-out](#logout-and-revocation) · [Account recovery](#account-recovery)
5. **Specialist:** [Other mechanisms](#other-identity-mechanisms) · [Enterprise](#enterprise-and-advanced-auth) · [Testing](#testing-auth) · [Failure catalogue](#auth-failure-mode-catalogue)
6. **Check yourself:** [Exercises](#exercises)

For looking things up: [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do parts 1 and 2 and then the one way of signing in that your app uses, leaving out "How it works internally". That is enough to build a sign-in that survives a bad network and a killed process. Read part 4 before you ship, and part 5 when you need it.

Checked in December 2026 against the current documentation, with Credential Manager 1.6.0, Biometric 1.4.0, Browser 1.10.0, DataStore 1.3.0 and OkHttp 5.5.1. The token refresh code and the PKCE calculation were run on a desktop JVM and their output is quoted. The Android samples marked **compiled** were built against API 37 but not run on a device. The other Android samples were checked by reading only. Marks such as 🟡 and 🔴 are explained in the [README](README.md).

> ⚠️ Use the techniques here on your own apps and servers. Where a passage explains an attack, it is there so that you can see what a defence is for.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

Asha uses a reading app called Shelf. It has an app on her phone and a server at `api.shelf.example`. We will sign her in the simplest way first, and then add one thing at a time. Each addition answers a fault you can see. The messages are shortened, but these are the real fields.

### Step 1: a password goes to the server

Asha types her email and password. The app sends them:

```http
POST https://api.shelf.example/login
Content-Type: application/json

{"email": "asha@example.com", "password": "monsoon-lamp-river-42"}
```

Three things protect this message, and none of them is in the app's own code.

**On the way, HTTPS.** The connection is encrypted, and the phone has checked that the other end really is `api.shelf.example`. Someone sharing her café Wi-Fi sees only that a connection was made. This is why you never turn that check off, not even "for testing".

**At the server, a slow hash.** A **hash** is a calculation that turns any text into a fixed-length value and cannot be run backwards. The server must not store the password. It stores the result of a deliberately slow hash (Argon2id, scrypt or bcrypt) together with a random value called a **salt**, which is different for every user:

```text
email              salt      hash of (salt + password)
asha@example.com   9f2c…     $argon2id$v=19$m=…$Yk3v…
```

To check a login, the server repeats the calculation and compares. If the table is stolen, the thief has to guess passwords one at a time, and each guess is slow. The salt means that two users with the same password have different hashes, so one guess cannot be checked against everybody at once.

**At the login page, a limit on guesses.** The server slows down or refuses after repeated failures, and it answers "email or password is wrong" without saying which, so that nobody can use the page to find out who has an account.

The rules for choosing a password have changed. The American standards body NIST, whose [current guidance](https://pages.nist.gov/800-63-4/sp800-63b.html) many companies follow, asks for at least 15 characters when a password is the only thing the user proves, and 8 when there is a second check. It says to compare new passwords with lists of leaked ones, and *not* to demand symbols or force a change every few months, because people answer those rules with `Monsoon1!` and then `Monsoon2!`.

### Step 2: the server answers with something smaller than a password

Asha should not type that again on every screen, and the app should not keep her password. So after checking it, the server hands back something that stands for "this is Asha, signed in on this phone". There are two common kinds.

A **session id** is a long random string that means nothing by itself. The server keeps a table saying that `s_8f1c…` belongs to Asha, and looks it up on every request. To sign her out it deletes the row, and the next request fails.

An **access token** in the form of a **JWT** (JSON Web Token) carries the facts inside it. It is three pieces of text joined by dots:

```text
eyJhbGciOiJSUzI1NiIsImtpZCI6IjcifQ . eyJzdWIiOiJ1XzQyIiwi… . Qm9v…
        header                              facts               signature
```

The first two parts are only *encoded*, in the way that turns bytes into safe characters. Anyone can decode them:

```json
{"alg": "RS256", "kid": "7"}
{"sub": "u_42", "aud": "https://api.shelf.example", "exp": 1798387200}
```

`sub` (subject) is Asha's id, `aud` (audience) says which server the token is for, and `exp` is when it expires, in seconds since 1970. The third part is a **signature**: a value that only the holder of the server's private key can produce, and that anyone with the matching public key can check. Change one character of the facts and it no longer matches.

| | Session id | JWT access token |
|---|---|---|
| To check it, the server | Looks it up in a table | Checks the signature, `aud` and `exp` |
| To cancel it | Delete the row; works at once | It stays good until `exp`, unless the server also keeps a list |
| Suits | One server, or a fast shared table | Many servers that should not all ask one table |

Neither is "the secure one". Shelf uses short-lived access tokens because they are what OAuth, coming in step 5, also uses. The app sends the token with each request:

```http
GET https://api.shelf.example/books
Authorization: Bearer eyJhbGciOi…
```

**Bearer** means that whoever carries it can use it, like a bus ticket. The server does not ask how you came by it. So the rest of this chapter is largely about not letting it be copied, and about making a copy useless quickly.

### Step 3: the token expires, and a second token renews it

If a ticket can be stolen, let it expire soon. Shelf's access tokens last 15 minutes. But then Asha would have to type her password four times an hour.

So the login answer contains two tokens:

```json
{"access_token": "T1", "expires_in": 900, "refresh_token": "R1"}
```

`T1` goes with every request. The **refresh token** `R1` is sent to one address only, and only to get a new pair:

```http
GET /books            Authorization: Bearer T1     → 401 Unauthorized
POST /oauth/token     grant_type=refresh_token&refresh_token=R1
                                                   → {"access_token": "T2", "refresh_token": "R2"}
GET /books            Authorization: Bearer T2     → 200 OK
```

Notice that `R1` was replaced by `R2`. This is **rotation**: each refresh token works once. It gives the server a way to notice theft. If a thief copied `R1` and both of them use it, the second use is of a token that was already spent. The server cannot tell which of the two was Asha, so it cancels everything that came from that login, and she signs in again.

Rotation also sets a trap for you. Suppose Shelf opens with three requests at once and `T1` has expired. Each gets a 401, and each tries to refresh with `R1`. I ran exactly that against a small test server that rotates tokens:

```text
three refreshes, no coordination   codes=[401, 401, 200]  refreshes=3  signedOut=true
one refresh, the others wait       codes=[200, 200, 200]  refreshes=1  signedOut=false
```

In the first line the app looked like a thief to its own server, and Asha was signed out for opening the app. [Token refresh](#token-refresh) has the code for the second line.

### Step 4: the phone stops the app

Asha takes a call, and Android stops Shelf's process. Everything in memory is gone, including `T1`. That is fine for the access token, since a refresh replaces it. The refresh token has to survive, so it goes into a file.

A file raises two questions. Who can read it? Other apps cannot, but someone with full control of the phone can, and so can a backup restored on another phone. So Shelf encrypts it with a key kept in the **Android Keystore**, a system service that holds keys and does the encrypting itself, usually inside separate secure hardware. The app can *use* the key but cannot read it, and neither can a copied file. It also excludes the file from backup.

The other question is what the screen shows while the file is being read. The app does not yet know whether Asha is signed in. If it treats "I don't know yet" as "no", she sees a login page flash past on every start. So there are at least three answers: signed in, signed out, and not known yet. [Token storage](#token-storage) and [Session restoration](#session-restoration-across-process-death) build this.

### Step 5: "Sign in with my library account"

Shelf now wants to let members of the city library sign in with their library account. The bad way is a form inside Shelf that asks for the library password. Asha would be handing one company's password to another, and the library could not add its own second check.

**OAuth 2.0** is the standard way to do it without that. The library's sign-in server is called the **authorization server** or, when it tells you who someone is, the **identity provider** (IdP). Asha types her library password on the *library's* page, in a real browser. Shelf receives only a permission slip.

First the app makes up a long random string, the **verifier**, keeps it, and calculates its hash, the **challenge**. Then it opens the browser at the library:

```text
https://login.library.example/authorize
    ?response_type=code
    &client_id=shelf-android
    &redirect_uri=https://app.shelf.example/oauth/callback
    &scope=openid profile
    &state=Zk91…
    &nonce=pQ7x…
    &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
    &code_challenge_method=S256
```

Asha signs in there. The library sends the browser back to Shelf's address with a short-lived **code**:

```text
https://app.shelf.example/oauth/callback?code=AUTH_99&state=Zk91…
```

Android gives this address to the Shelf app, because the app has proved that it belongs to that website (an **App Link**). The app checks that `state` is the value it sent, and then exchanges the code directly with the library:

```http
POST https://login.library.example/token

grant_type=authorization_code&code=AUTH_99
&client_id=shelf-android
&redirect_uri=https://app.shelf.example/oauth/callback
&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

The library hashes the verifier. If the result equals the challenge it was given at the start, the app that asks for the tokens is the app that began the sign-in, and it answers with tokens. That trick is **PKCE** (Proof Key for Code Exchange, said "pixy").

Why not send the tokens straight back in the address? Because that address passes through the browser, and possibly through another app that claims the same kind of link. A thief who sees `AUTH_99` cannot use it: the verifier never travelled that way, and a hash cannot be reversed.

Each of the odd-looking parameters stops one particular thing:

| Parameter | Without it |
|---|---|
| `code_challenge` / `code_verifier` | Someone who catches the redirect can exchange the code |
| `state` | A link prepared by someone else could finish a sign-in that Asha never started, and leave her in *their* account |
| `nonce` | An old identity token could be presented again as if it were new |
| exact `redirect_uri` | The code could be sent to another address |

`scope=openid` asks for one more thing, an **ID token**: a signed statement by the library that says who signed in. That addition to OAuth is called **OpenID Connect** (OIDC). OAuth on its own is about permission, "this app may read the loan list". OIDC is about identity, "this is member 1187". [PKCE mechanics](#pkce-mechanics) goes through this exchange with an attacker in it.

### Step 6: no password at all

A careful user can still be tricked. A page at `she1f.example`, with a digit one, looks the same as the real one, and she types her password into it. HTTPS does not help; the connection to the wrong site is perfectly encrypted.

A **passkey** removes the thing that can be typed. When Asha creates one, her phone makes a **key pair**: a private key that signs, and a public key that checks signatures. The server gets the public key. To sign in:

```text
server → app      challenge "x7Qf…", for the site shelf.example
phone             looks for a passkey made for shelf.example, asks for her fingerprint or PIN,
                  and signs the challenge with the private key
app → server      the signature
server            checks it with the public key it stored
```

Nothing secret was sent, so there is nothing to steal on the way and nothing useful in the server's database. And the fake page gets nothing, because the phone looks for a passkey belonging to the site that is *asking*. For `she1f.example` there is none. Asha does not have to notice the digit.

Her fingerprint never leaves the phone. It only allows the phone to use the key.

### Step 7: signing out

She taps "Sign out". Deleting the tokens from the phone is the visible part. But a copy of `R2` would still work, so the app first asks the server to cancel it (**revocation**). It then deletes the tokens, stops background jobs that belong to her account, removes her notifications and cached books, and tells the password manager that this session is over. If the network is down, all the local steps must still happen.

One gap remains. An access token already issued stays valid until it expires, here at most 15 minutes, unless the server also checks a list. That is a decision, and someone should have made it on purpose.

### Step 8: the phone falls into a river

Now everything that proved who she was is under water. How does she get back in? If the answer is "we email a link", then anyone who controls her mailbox controls her account, and all the care in step 6 was protecting a side door. If the answer is "you can't", you have lost a customer.

Recovery is a second way of signing in, and it needs the same thought as the first. [Account recovery](#account-recovery) covers it.

### What each step protects against

| Step | The danger it answers | What it does not stop |
|---|---|---|
| HTTPS | Reading or changing messages on the network | A fake site with its own certificate |
| Slow salted hash | A stolen user table becoming a list of passwords | Reuse of a password that leaked elsewhere |
| Short access token | A stolen token working for weeks | Its use before it expires |
| Rotating refresh token | A stolen refresh token going unnoticed | The first use by the thief |
| Encrypted file, no backup | A copied file or a restored backup | An attacker running code inside your app |
| Browser + PKCE + `state` | Handing over passwords; stolen codes; mixed-up sign-ins | A dishonest identity provider |
| Passkey | Fake sites; reused and leaked passwords | A weak way of recovering the account |
| Revocation | Copies of the refresh token after sign-out | Access tokens already issued |

Read down the last column once more. No row is complete on its own, which is why real systems use several.

You now have the whole conversation. The rest of the chapter takes the parts in the order you would build them: keep a user signed in first, then add better ways of signing in, then leave safely.

---

## Why mobile auth is hard

The opening followed one user. This section says what makes the same job harder in an app than on a website, and names the four answers an app can give to "is somebody signed in?". The three sections after it build that.

### 1 · In one line
Your app runs on a computer you do not control. Its owner can inspect it, Android can stop it at any moment, and its user will leave if signing in is a nuisance, so the server has to make every decision that matters.

### 2 · The problem it solves
Picture Shelf at three in the morning. Asha is asleep. A background job wakes up to download tomorrow's chapter. Her access token expired hours ago, the process was stopped in the evening, and there is nobody to type a password. The job has to work anyway, and if it cannot, it must not sign her out.

A website rarely meets this. There, a browser keeps the session cookie, attaches it for you, and separates one site from another. An app has to do that work itself:

- A website can mark a cookie `HttpOnly`, which hides it from the page's own scripts. An app has no such hiding place. Anything your process can read, a person with full control of the phone (**root**) can read too.
- Android stops background processes without warning when memory is short, so "the session is in a field" is not a design.
- Requests happen hours after the last tap, with no human present to sign in again.
- On the web, signing in once can cover several sites, because the browser shares its cookies with the sign-in page. An app is not the browser and cannot see those cookies.

Each mechanism in this chapter exists because one of these comforts is missing.

### 3 · Example
```kotlin
// The four answers to "is somebody signed in?"
sealed interface AuthState {
    /** Cold start: durable store not yet read. UI shows a splash/skeleton, not a login screen. */
    data object Unknown : AuthState

    /**
     * We hold credentials we believe are usable. Not a claim that the server agrees.
     * The token itself is not in here: a data class prints all its fields, and states get logged.
     */
    data class Authenticated(val accountId: String) : AuthState

    /** Server explicitly rejected our refresh token (invalid_grant / revoked). Terminal. */
    data class SignedOut(val reason: SignOutReason) : AuthState

    /**
     * We have credentials but cannot currently reach the server. This is NOT SignedOut.
     * Conflating the two is the most common cause of "the app logs me out on the train".
     */
    data class Offline(val accountId: String) : AuthState
}

enum class SignOutReason { NoSavedSession, UserInitiated, RefreshRejected, PasswordChangedElsewhere, KeyInvalidated }
```

The `Offline` state is the one teams omit. Without it, the only vocabulary available for a network failure during refresh is `SignedOut`, and every tunnel becomes a logout.

### 4 · Why it was designed this way
The forces are in direct tension, and the platform's answer is always to **move the trust decision off the device**:

| Force | Consequence you inherit |
|---|---|
| The device is not trusted | The server must independently verify every assertion. The app's opinion is advisory. |
| The device *is* the only place the user is | A proof that this phone holds a key is worth most when the key sits in secure hardware and cannot be copied. |
| Users won't type | Credential Manager, autofill and federated sign-in exist to remove keystrokes, not to add security. |
| Processes die | Session state must be reconstructible from durable storage plus a server round trip. |
| Networks fail mid-flow | Every auth state machine needs an explicit "unknown" state that isn't "logged out". |

### 5 · 🏗️ How it works internally
Follow that job at 03:00, on a phone that has been offline for six hours. `WorkManager` runs the job, and an OkHttp **interceptor**, a function that every request passes through, attaches the access token:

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

The three branches at the bottom are the whole design. `invalid_grant` is the standard answer for "this refresh token is no longer good". An `IOException` means that no answer arrived at all. Treating both as "refresh failed" is how apps come to sign people out in every tunnel. And the `L` step only works if the refresh token was written somewhere that survives process death but is *not* restored onto a different device — which is why backup exclusion is an auth concern, not a storage concern.

Note what is **absent**: at no point does the client decide the session is valid. A decryptable refresh token means "try", not "signed in".

### 6 · ⚠️ Caveats & gotchas
- **Decide whether an attacker with root matters to you.** On such a phone, tools such as Frida can change what your app does while it runs. A bank has to plan for that; a recipe app usually does not. Renaming your classes does not settle it either way.
- A device clock that is wrong by minutes will make locally-computed `exp` checks lie in both directions. Never treat the device clock as authoritative — see [Token refresh](#token-refresh).
- Android's cloud backup will happily carry a refresh token to a *different* device unless you exclude it. Two phones then share one session, and if tokens rotate, whichever refreshes second signs both out.
- "Remember me" and "keep me signed in" are different features. The first is an identifier hint, the second is a durable credential. Teams routinely ship the second while designing the first.
- A phone with several users or a work profile runs your app once for each, with separate storage. A "global" session singleton is per-profile, which is usually right and occasionally surprising.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The app authenticates the user." | The app *collects* a proof. The server authenticates. On a rooted device the app's success callback is attacker-controlled. |
| "Obfuscation/root detection protects the token." | It raises cost, never sets a floor. Anything the process can decrypt, an attacker with the process can decrypt. Design so the stolen artefact is short-lived and revocable. |
| "HTTPS means the token is safe." | It protects the token on the way. Tokens also leak from logs, crash reports, backups and files. |
| "Sessions should survive forever so users never see a login screen." | A session that never ends cannot be revoked in any meaningful sense. Longevity is a risk budget, and it belongs to the server. |
| "If the user is signed in on the web, the app should be too." | Only if you share a browser session (Custom Tabs) or federate. An app has no access to the browser's cookie jar. |

### 8 · ✅❌ Pros & cons
This section frames the chapter rather than an API, so the trade table is about the *architectural choice* of pushing trust to the server:

| Dimension | ✅ Server-authoritative sessions | ❌ Cost |
|---|---|---|
| Revocation | Instant, global, per-device | Requires a token-state store the server must scale |
| Blast radius of a compromised device | One account, bounded by refresh-token lifetime | Requires rotation + reuse detection to be worth anything |
| Offline UX | Cached data still renders | Every screen needs a stale/unauthenticated variant |
| Latency | One extra round trip on cold start | The slowest starts get slower; show cached content while you wait |
| Engineering complexity | State machine is explicit and testable | Four states, not two; every team under-scopes this |

### 9 · 🎯 When to use / avoid
| Situation | Approach | Use instead when… |
|---|---|---|
| Consumer app, any data worth protecting | Server-issued short access token + rotating refresh token | — |
| Purely local app (offline notes, calculator) | No auth at all; app-level PIN bound to Keystore if needed | You add sync — then you need real accounts |
| Content the user pays for | Server-side entitlement checks on every request | Never gate paid content client-side; see [20 · Firebase & Play](20-firebase-and-play-services.md) |
| Enterprise-managed device | OIDC + settings pushed by the company + optionally a client certificate ([Enterprise](#enterprise-and-advanced-auth)) | — |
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

## Token storage

The session has to outlive the process, so something must be written down. This section is about what, where, and what a thief could do with it.

### 1 · In one line
Keep the access token in memory. Put the refresh token in a file encrypted with a Keystore key and left out of backups. Do not use plain `SharedPreferences` for it, and do not start new code on `EncryptedSharedPreferences`, which is deprecated.

### 2 · The problem it solves
The first version everybody writes is one line: `prefs.edit().putString("refresh", r1).apply()`. Open the file it makes, and there is Asha's token in plain text:

```xml
<!-- /data/data/com.example.shelf/shared_prefs/session.xml -->
<map><string name="refresh">R1</string></map>
```

`SharedPreferences` is an XML file in `/data/data/<pkg>/shared_prefs/`. On a non-rooted device the app sandbox protects it, which is why "it's private storage" was an acceptable answer for years. Three things broke that:

1. **Root and unlocked bootloaders** make the file readable, and the population that runs them overlaps heavily with the population that wants to abuse your service.
2. **Cloud backup** was enabled by default from Android 6. A refresh token written to prefs was, unless excluded, uploaded, and could be restored *onto a different device*, giving two phones one session.
3. **Copying during phone setup** moves the same files directly from the old phone to the new one. (The older `adb backup` command did it over USB. For apps that target API 31 or higher it now leaves the app's data out unless the build is debuggable.)

`EncryptedSharedPreferences` was Jetpack's answer in 2019. It used Tink, Google's cryptography library, to encrypt each value with a data key, and kept that data key encrypted under a second key in the Keystore. (Encrypting a key with another key is called **envelope encryption**.) It worked, but it kept the old `SharedPreferences` behaviour of loading and writing a whole file, and it had problems with several threads and processes.

### 3 · Example
This is the whole of the encrypted store. It was not run on a device. The serializer was run on a desktop JVM with DataStore 1.3.0 and an ordinary key in place of the Keystore: a changed byte gave an empty session, and a Keystore error gave an `IOException` and left the file alone.

```kotlin
@Serializable
data class SavedSession(val accountId: String? = null, val refreshToken: String? = null)

class KeystoreCipher(private val alias: String) {
    fun encrypt(plain: ByteArray): ByteArray {
        val cipher = Cipher.getInstance(TRANSFORMATION)
        cipher.init(Cipher.ENCRYPT_MODE, key())          // the Keystore picks a fresh 12-byte IV
        cipher.updateAAD(alias.encodeToByteArray())      // the label that must match later
        return cipher.iv + cipher.doFinal(plain)
    }

    fun decrypt(blob: ByteArray): ByteArray {
        if (blob.size < IV_BYTES + TAG_BITS / 8) throw BadPaddingException("blob too short")
        val cipher = Cipher.getInstance(TRANSFORMATION)
        cipher.init(Cipher.DECRYPT_MODE, key(), GCMParameterSpec(TAG_BITS, blob, 0, IV_BYTES))
        cipher.updateAAD(alias.encodeToByteArray())
        return cipher.doFinal(blob, IV_BYTES, blob.size - IV_BYTES)   // throws if a byte changed
    }

    /** Finds the key, or creates it on first use. The object is a handle, not the key's bytes. */
    @Synchronized
    private fun key(): SecretKey {
        val keyStore = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
        (keyStore.getKey(alias, null) as? SecretKey)?.let { return it }
        val purposes = KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
        val spec = KeyGenParameterSpec.Builder(alias, purposes)
            .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
            .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
            .setKeySize(256)
            .build()
        return KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
            .apply { init(spec) }
            .generateKey()
    }

    private companion object {
        const val TRANSFORMATION = "AES/GCM/NoPadding"
        const val IV_BYTES = 12
        const val TAG_BITS = 128
    }
}

class SessionSerializer(private val cipher: KeystoreCipher) : Serializer<SavedSession> {
    // Otherwise a field added by a newer build would sign the user out after a rollback.
    private val json = Json { ignoreUnknownKeys = true }

    override val defaultValue = SavedSession()

    override suspend fun readFrom(input: InputStream): SavedSession {
        val blob = input.readBytes()
        if (blob.isEmpty()) return defaultValue
        return try {
            json.decodeFromString<SavedSession>(cipher.decrypt(blob).decodeToString())
        } catch (e: BadPaddingException) {
            // Includes AEADBadTagException: the key is gone or the file was changed.
            throw CorruptionException("session cannot be decrypted", e)
        } catch (e: KeyPermanentlyInvalidatedException) {
            throw CorruptionException("the session key no longer exists", e)
        } catch (e: SerializationException) {
            throw CorruptionException("session is not valid JSON", e)
        } catch (e: GeneralSecurityException) {
            throw IOException("Keystore did not answer", e)      // may work next time: keep the file
        } catch (e: ProviderException) {
            throw IOException("Keystore did not answer", e)      // the unchecked form of the same
        }
    }

    override suspend fun writeTo(t: SavedSession, output: OutputStream) {
        val blob = try {
            cipher.encrypt(json.encodeToString(t).encodeToByteArray())
        } catch (e: GeneralSecurityException) {
            throw IOException("session could not be encrypted", e)
        } catch (e: ProviderException) {
            throw IOException("session could not be encrypted", e)
        }
        output.write(blob)
    }
}

val Context.sessionStore: DataStore<SavedSession> by dataStore(
    fileName = "session.bin",
    serializer = SessionSerializer(KeystoreCipher("session.v1")),
    // Nothing can be recovered, so start with "no session" and let the user sign in again.
    corruptionHandler = ReplaceFileCorruptionHandler { SavedSession() },
)
```

Two kinds of failure are kept apart here. A `CorruptionException` means that these bytes can never be read again, and the handler replaces them with an empty session. An `IOException` means that the Keystore or the disk did not answer *this time*. The file stays, and the caller tries again later. If both ended in "no session", a busy Keystore would sign the user out.

`DataStore` calls the serializer on a background thread, writes to a temporary file and then renames it, so a crash in the middle leaves the old session and not half of a new one. JSON is used here to keep the example small. Protocol Buffers ("Proto DataStore") work the same way and are a good choice when the stored data has many versions. If you would rather not own the encryption code, DataStore 1.3.0 added `androidx.datastore:datastore-tink`, which does the same job with Tink; [chapter 11](11-data-and-persistence.md#encrypted-storage-) shows it.

Backup exclusion, both eras:

```xml
<!-- res/xml/data_extraction_rules.xml — API 31+ -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="file" path="datastore/session.bin" />
    </cloud-backup>
    <device-transfer>
        <exclude domain="file" path="datastore/session.bin" />
    </device-transfer>
</data-extraction-rules>
```

```xml
<!-- res/xml/backup_rules.xml — API 30 and below -->
<full-backup-content>
    <exclude domain="file" path="datastore/session.bin" />
</full-backup-content>
```

```xml
<application
    android:dataExtractionRules="@xml/data_extraction_rules"
    android:fullBackupContent="@xml/backup_rules">
```

The in-memory half, where the access token belongs. It is kept per account so that adding a second account later does not mean rewriting it:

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

### 4 · Why it was designed this way
`androidx.security:security-crypto` **deprecated all of its APIs** as of `1.1.0-alpha07` (April 2025) — the release note reads *"Deprecated all APIs in favour of existing platform APIs and direct use of Android Keystore."* The stable line remains `1.1.0`, so it still compiles; it is deprecated, not deleted.

Why the replacement is better: `EncryptedSharedPreferences` bundled three concerns — key management, serialisation and a storage API — into one type, and you could not fix any of them independently. Splitting them gives you the platform's own Keystore for keys, a typed and transactional store (Proto DataStore) for structure, and an explicit AEAD primitive for the encryption. Each piece is separately testable and separately replaceable, and the Keystore piece is the platform's, so it tracks StrongBox and KeyMint improvements without a library release.

The trade-off is real: you now own about 60 lines that used to be one factory call.

### 5 · 🏗️ How it works internally
Where each thing lives follows from how long it is good for and what a copy would allow:

| Artefact | Storage | Rationale |
|---|---|---|
| Access token | In-memory only (`StateFlow` in an application-scoped holder) | Lifetime is minutes; a refresh reconstructs it. Persisting it adds exposure and buys one saved round trip per cold start |
| Refresh token | Typed DataStore file, encrypted with an Android Keystore key, excluded from backup | Must survive process death; must not survive device transfer |
| ID-token derived display data (name, avatar URL) | Ordinary DataStore or memory | Not a credential; already verified server-side once |
| Server session cookie | OkHttp `CookieJar` / `CookieManager` | Owned by the HTTP stack; must be cleared explicitly on logout |

The encryption used here is **AES-GCM**. AES turns the bytes into unreadable ones with a key. GCM adds a short tag calculated over the result, so that a changed file is *refused* instead of being decrypted into nonsense. Encryption with this built-in check is called **AEAD** (authenticated encryption with associated data). The "associated data" is a label that is not secret but must be the same when decrypting. Here it is the key's name.

Each encryption also needs an **IV** (initialisation vector), a value that must never be used twice with the same key. The Keystore picks it. It is not secret, so it is stored in front of the encrypted bytes:

```text
session.bin:   [ 12 bytes IV ][ encrypted {"accountId":"u_42","refreshToken":"R2"} ][ 16 bytes tag ]
```

```mermaid
flowchart LR
  Repo["Session store"] -->|"plain JSON"| Ser["DataStore serializer"]
  Ser -->|"encrypt these bytes"| KS["Android Keystore<br/>holds the key, does the AES work"]
  KS -->|"IV + encrypted bytes + tag"| Ser
  Ser --> File["session.bin"]
  Excl["data_extraction_rules.xml"] -. "keeps it out of backups" .-> File
```

The key itself never enters your process. On most phones it stays in a separate secure area of the processor, called the **TEE** (trusted execution environment), or in a separate chip (**StrongBox**). A small session file can be encrypted by the Keystore directly, as here. For large files or many values, use envelope encryption, because each Keystore operation has to travel to that secure area and back and is slow; Tink does this for you.

A key can also demand a fingerprint before each use. Do not simply add `setUserAuthenticationRequired(true)` to the key above: the serializer shows no prompt, so every read would fail, and this code would take that for a lost session. The token then has to be decrypted *after* a prompt, with the `Cipher` that the prompt unlocked, as [BiometricPrompt](#biometricprompt) shows, and "locked" needs an answer of its own beside "no session". It is also the wrong choice if background jobs need the token.

**Backup exclusion** is not optional and has two eras. API 31+ uses `data_extraction_rules.xml`, split into `cloud-backup` and `device-transfer` because they are genuinely different decisions — you may want a token to survive a same-device restore but never a transfer to new hardware. Pre-31 uses `fullBackupContent`. Ship both; the manifest names them independently.

An alternative that sidesteps the question entirely: write the file under `Context.noBackupFilesDir`, which is excluded by construction.

### 6 · ⚠️ Caveats & gotchas
- 🔴 Plain `SharedPreferences` for a refresh token is inadequate, and 🔵 `EncryptedSharedPreferences` is now a deprecated API — new code should not adopt it, and existing code should have a migration plan even though it still works.
- Keystore keys can become permanently unusable: a factory reset, a screen-lock removal on some devices, or biometric re-enrolment (if you opted into invalidation). Your read path must handle "cannot decrypt" as *forced sign-in*, never as a crash.
- The DataStore file path in `data_extraction_rules.xml` is relative to the app's files dir and includes the `datastore/` segment. A wrong path fails silently — the file is backed up and nothing warns you.
- `allowBackup="false"` is a blunt instrument: it disables cloud backup for the whole app, degrading the restore experience for everything else. It is also not enough: for apps that target API 31 or higher, phones of some manufacturers still copy the data directly to a new phone. Exclude the file instead.
- Multi-process access to a single DataStore is not supported by the default implementation. If a second process of your app needs the session, ask the main process for it, or use `MultiProcessDataStoreFactory`.
- Do not log the store's contents in debug builds "just while developing". Debug logging of tokens is how tokens end up in bug-report attachments. The usual accident is `Log.d(TAG, "result=$result")`: a `data class` prints every field, so `SavedSession`, `RefreshResult.Success` or `OAuthOutcome.Code` would put a secret into the log. Log only the kind of result, or override `toString()` in classes that carry one.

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
| Correctness | Transactional, typed, coroutine-native; no `apply()`/`commit()` ambiguity | Requires a data class and a Serializer |
| Migration | Can read the legacy store once and re-write encrypted | A one-shot migration path you must write and test |
| Failure handling | Decryption failure is explicit and catchable | You must design the "cannot decrypt" UX |
| Code volume | — | ~60 lines vs 1 line for `EncryptedSharedPreferences` |
| Multi-process | — | The ordinary factory allows one process; a second needs the multi-process factory |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Refresh token, encrypted + backup-excluded | `SharedPreferences`, encrypted or not | Typed DataStore + Keystore encryption |
| Access token in memory | Access token on disk | Refresh it; the round trip is cheaper than the risk |
| `noBackupFilesDir` when you want zero backup nuance | `allowBackup="false"` for the whole app | Per-file exclusion rules |
| Biometric-gated Keystore key for high-value apps | Biometric gating on a background-sync token | A plain Keystore key — background work has no user to prompt |
| Per-account files or proto fields | One global session blob | Key everything by `accountId` from day one |

### 10 · 🔍 How to observe it
- `adb shell run-as <package> xxd files/datastore/session.bin` on a debuggable build prints the file's bytes. If you can read your token on the right-hand side, encryption is not wired up.
- Test the exclusion by doing a real restore: `adb shell bmgr backupnow <package>`, uninstall, install again, and look. The session file must not be there while an ordinary preference file is. A wrong path in the XML gives no warning.
- To test the "key is gone" branch, delete the key's alias (`KeyStore.deleteEntry`) in a debug build, stop the app and start it again. (Without the restart `DataStore` answers from memory and decrypts nothing.) It should report "no session" and not crash. Removing the screen lock is not a test for this key: it does not require user authentication, so it normally survives.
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

With the refresh token safely stored, the next job is to use it: once, at the right moment, and without signing the user out by mistake.

### 1 · In one line
When the server says 401, get a new token once, let everyone else wait for it, and try again. In OkHttp the place for this is an `Authenticator`, and a `Mutex` (a lock for coroutines) makes sure that many 401s cause one refresh.

### 2 · The problem it solves
Step 3 at the start of this chapter ended with an app that signed its own user out by opening. Here is the code that did it, reduced to the part that matters:

```kotlin
// 🔴 Every 401 refreshes on its own.
.authenticator { _, response ->
    if (response.priorResponse != null) return@authenticator null      // already retried once
    runBlocking {
        when (val result = refreshApi.refresh(store.refreshToken)) {
            is Success -> { store.save(result); response.request.withToken(result.access) }
            else       -> { signOut(); null }
        }
    }
}
```

With one request it works. With three at once, the test printed `codes=[401, 401, 200] refreshes=3 signedOut=true`.

Without rotation the extra refreshes are only wasteful. With **rotating refresh tokens** they do damage. Request A refreshes with `R1`, gets `T2/R2`, and the server marks `R1` as spent. Request B has also read `R1` and sends it. The server sees a spent token, answers `invalid_grant`, and, if it watches for reuse as it should, cancels the whole **token family**, meaning every token that came from the same login. Every request now fails, and the app logs the user out. From the outside this presents as "the app randomly signs me out when I open it after a while", which is exactly when parallel requests fire.

### 3 · Example
The work is in one class, so that everything that needs a token waits at the same lock. This code and the interceptor below were run on a desktop JVM with OkHttp 5.5.1 against a local test server.

```kotlin
class TokenRefresher(
    private val session: SessionStore,
    private val refreshApi: RefreshApi,
) {
    private val mutex = Mutex()

    /**
     * Returns an access token other than [staleToken], or null if nobody is signed in.
     * Throws IOException when the server could not be asked; the session is then kept.
     */
    suspend fun freshToken(staleToken: String?): String? = mutex.withLock {
        // The second look: did somebody refresh while we waited for the lock?
        val current = session.cachedAccessToken()
        if (current != null && current != staleToken) return@withLock current

        val refreshToken = session.refreshToken() ?: return@withLock null
        when (val result = refreshApi.refresh(refreshToken)) {
            is RefreshResult.Success -> {
                val saved = session.replaceTokens(refreshToken, result.access, result.refresh)
                if (saved) result.access else null          // signed out meanwhile
            }
            RefreshResult.InvalidGrant -> {                 // the server says the token is dead
                session.endSession(refreshToken)
                null
            }
            is RefreshResult.Transient -> throw result.cause
        }
    }
}

class TokenAuthenticator(
    private val api: HttpUrl,
    private val refresher: TokenRefresher,
) : Authenticator {

    override fun authenticate(route: Route?, response: Response): Request? {
        // Never send our token to another server that happens to answer 401.
        if (!response.request.url.sameServerAs(api)) return null
        // The third 401 in one call: two newer tokens were refused as well.
        if (challengeCount(response) > 2) return null

        // The token this request carried. It is null when the process has just started
        // and no access token was in memory yet; that request needs a refresh too.
        val staleToken = response.request.header("Authorization")?.removePrefix("Bearer ")

        val fresh = try {
            runBlocking { refresher.freshToken(staleToken) }
        } catch (e: IOException) {
            throw e
        } catch (e: Exception) {
            // OkHttp treats only IOException as a failed call. Anything else crashes the app.
            throw IOException("token refresh failed", e)
        } ?: return null
        return response.request.newBuilder().header("Authorization", "Bearer $fresh").build()
    }

    /** OkHttp links each retry to the response before it. Redirects are linked too, so count 401s. */
    private fun challengeCount(response: Response): Int =
        generateSequence(response) { it.priorResponse }.count { it.code == 401 }
}

internal fun HttpUrl.sameServerAs(other: HttpUrl) =
    scheme == other.scheme && host == other.host && port == other.port
```

The names it uses are small interfaces of your own:

```kotlin
/** The session of ONE signed-in account. */
interface SessionStore {
    suspend fun accountId(): String?
    fun cachedAccessToken(): String?
    suspend fun refreshToken(): String?

    /** Saves both tokens together, but only if [expectedRefresh] is still the stored one. */
    suspend fun replaceTokens(expectedRefresh: String, access: String, refresh: String): Boolean

    /** Forgets the session, but only if [expectedRefresh] is still the stored one. */
    suspend fun endSession(expectedRefresh: String)
}

sealed interface RefreshResult {
    data class Success(val access: String, val refresh: String) : RefreshResult
    data object InvalidGrant : RefreshResult
    data class Transient(val cause: IOException) : RefreshResult
}

fun interface RefreshApi { suspend fun refresh(refreshToken: String): RefreshResult }
```

Your `RefreshApi` has to turn **every** answer into one of the three results, and three cases go wrong in practice:

- Only a reply whose error is `invalid_grant` becomes `InvalidGrant`. A 500, a 429 or a wrong `client_id` is not the user's fault, so it becomes `Transient(IOException("refresh: HTTP 503"))`.
- Retrofit reports a refused request as `HttpException`, which is not an `IOException`. If it escapes from an interceptor or an `Authenticator`, the app crashes at the moment when the server refuses a refresh. Read the `Response` yourself or catch the exception.
- A server that does not rotate may leave `refresh_token` out of its answer. Then keep the old one.

[Chapter 12](12-networking-serialization-images.md#authentication--token-refresh) has the complete mapping with Retrofit.

The two "only if" functions close gaps that are easy to miss. The user can sign out while a refresh is on its way. If the answer were saved without looking, the app would be signed in again a second after it was signed out. And a late "this token is dead" must not end a session that began after it.

If your app has several accounts, or lets one user sign out and another in, make one `SessionStore`, one `TokenRefresher` and one client **per login**, and drop them at sign-out. Clients made with `sharedClient.newBuilder()` still share connections, so this is cheap. Otherwise a slow request that began for Asha could be repeated with her brother's token.

The paired interceptor — attaching the token is `Interceptor` work, never `Authenticator` work:

```kotlin
class AuthHeaderInterceptor(
    private val api: HttpUrl,
    private val session: SessionStore,
) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request()
        // The same client may also load images from elsewhere. Those servers must not see the token.
        if (!request.url.sameServerAs(api) || request.header("Authorization") != null) {
            return chain.proceed(request)
        }
        val token = session.cachedAccessToken() ?: return chain.proceed(request)
        return chain.proceed(
            request.newBuilder().header("Authorization", "Bearer $token").build()
        )
    }
}

private const val EXPIRY_BUFFER_MS = 60_000L

/** [expiresAtElapsedMs] was calculated as elapsedRealtime() + expires_in * 1000 when the token arrived. */
fun isExpiringSoon(expiresAtElapsedMs: Long?): Boolean =
    expiresAtElapsedMs == null ||
        expiresAtElapsedMs - SystemClock.elapsedRealtime() < EXPIRY_BUFFER_MS
```

The results:

```text
three calls, token expired      codes=[200, 200, 200]  refreshes=1  signedOut=false  store=T2/R2
first call after process death  code=200  refreshes=1
no network during refresh       java.io.IOException: no network  signedOut=false  store=R1
```

The second line is the case from 03:00. An `Authenticator` that gives up when the request carried no token, which many published versions do, leaves a background job unable to recover after process death.

### 4 · Why it was designed this way
You could try to refresh in an interceptor whenever the token looks old. But only the server knows whether a token is good; it may have been cancelled, or the phone's clock may be wrong. OkHttp therefore has a separate hook that runs when the server has said no:

| | `Interceptor` | `Authenticator` |
|---|---|---|
| Runs | On every request | Only after a 401 (or 407, the same from a proxy) |
| Sees | The request | The failed `Response`, including `priorResponse` chain |
| Returns | A `Response` | A new `Request`, or `null` to give up |
| Right job | Attaching the current token | Obtaining a *new* token and retrying |

In OkHttp's source, `Authenticator` is a `fun interface` whose single method is `@Throws(IOException::class) fun authenticate(route: Route?, response: Response): Request?`. It is **not** a suspending function, and OkHttp's own KDoc documents both the "give up if we already tried" check and a walk over `priorResponse` (there called `responseCount`) for retry limiting.

Because it is not a suspending function, calling suspending refresh code from it needs `runBlocking`, which holds the current thread until the result is there. That is normally something to avoid. Here it is acceptable, for a reason worth being exact about: OkHttp calls `authenticate` on the thread that is running the call. With `enqueue`, which is what Retrofit uses for `suspend` functions, that is one of OkHttp's own background threads. With `execute()` it is *your* thread. So never call `execute()` on the main thread, which Android forbids for network work anyway.

There is a second trap in "holds the current thread". OkHttp's **`Dispatcher`**, the part that runs enqueued calls, allows five at a time to one host by default. Suppose five requests get a 401 and all wait for the refresh, and the refresh is itself an enqueued call to the same host through the same dispatcher. It is number six, so it waits for one of the five, and they wait for it. I ran this with five requests and a `callTimeout` of 3 seconds. After 20 seconds none of the five had finished or failed, and the token server had not received a request: the timeout of a queued call starts only when the call does, and the waiting threads do not notice theirs. With a dispatcher of its own for the refresh, all five succeeded in 21 ms, with one refresh.

```kotlin
val refreshClient = OkHttpClient.Builder()          // NOT apiClient.newBuilder(), which shares the dispatcher
    .callTimeout(10, TimeUnit.SECONDS)
    .build()
```

### 5 · 🏗️ How it works internally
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

The **second look inside the lock** is what makes it work. A `Mutex` alone puts the refreshes in a queue but still performs all of them. In the test, three requests with the lock and without the second look gave three refreshes, one after another. If the code had read `R1` *before* waiting for the lock, the second one would also have presented a spent token.

This arrangement, where many callers share one piece of work, is called **single-flight**. The diagram shows the good case. The others matter as much:

| What happens | What the code does | What the user sees |
|---|---|---|
| Three calls, one expired token | One refresh; the other two find `T2` at the second look | Nothing |
| The new token also gets a 401, for example because the account was suspended | One more refresh; at the third 401 `authenticate` returns `null` | An error, and no endless loop |
| No network during the refresh | `IOException`; the session stays | "You are offline" |
| `invalid_grant` | `endSession`, if that session is still the current one | The sign-in screen |
| The user signed out while the refresh was on its way | `replaceTokens` returns `false`; the new tokens are dropped | Still signed out |

**Loop breaking.** ✅ `challengeCount` walks `response.priorResponse` and counts how often this call was refused. OkHttp's documented version counts every earlier response, which includes redirects, so a redirected call could give up before its first refresh. One refusal of a new token is allowed, because the token borrowed at the second look may have been about to expire. Returning `null` past a threshold is what stops an infinite 401→refresh→401 loop when the server rejects even a freshly-minted token (revoked account, changed password, clock disagreement).

**`invalid_grant` vs `IOException`.** These must not share a branch. `invalid_grant` from the token endpoint is the server saying the refresh token is dead — wipe and sign out. An `IOException` is the network saying nothing at all: throw it, so that the caller sees a network error and not a 401, and keep the session. Conflating them is the "logged out on the train" bug from [Why mobile auth is hard](#why-mobile-auth-is-hard).

**Clock skew.** The `exp` claim is server time; `System.currentTimeMillis()` is user-settable. Device ahead ⇒ you refresh tokens that were still good (wasteful but safe). Device behind ⇒ you send expired tokens and eat avoidable 401s. Three defences: use `expires_in` from the token response and count with `SystemClock.elapsedRealtime()`, which the user cannot change; refresh about 60 seconds early; and believe a 401 whatever your own calculation says.

### 6 · ⚠️ Caveats & gotchas
- The refresh call needs an OkHttp client **without** this `Authenticator`, or a 401 from the token endpoint starts another refresh, and **with its own `Dispatcher`**, for the reason given above.
- Save the access/refresh pair atomically. A crash between the two writes leaves a store that can never refresh again — which looks exactly like a server bug.
- Everything that refreshes, including the code that restores the session at start-up, must go through the same `TokenRefresher`.
- `runBlocking` here is acceptable only because the call already runs on a background thread. All the waiting requests hold a thread each, so give the refresh a short timeout.
- Only a *successful* refresh is shared. If the network is down, the stored token does not change, and each waiting request makes its own attempt, one after another. That signs nobody out, but five requests can wait for five timeouts. If this matters to you, let the waiting requests share the failure too, for example by remembering the last failed attempt for a few seconds.
- The server may rotate the token and the answer may then be lost on the way. The app still holds `R1`, which is now spent, and the next refresh looks like theft. Some authorization servers accept a spent token for a few seconds for this reason. Ask yours for such a grace period; you cannot repair this from the app, and without it the user has to sign in again.
- `challengeCount` includes the 401 that is being handled now, so `> 2` means "two retries with newer tokens were refused too".
- WorkManager parallelism multiplies the concurrency. Workers must use the login's one client, so that they share its `TokenRefresher` and its `Mutex`; a client per worker defeats single-flight entirely.
- On refresh failure inside a Worker, return `Result.retry()` for transient errors and let the forced-sign-out path handle `invalid_grant`. Returning `Result.failure()` for a network blip surfaces an error to a user who isn't there.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "Refresh in an `Interceptor` — it's simpler." | It can: `chain.proceed()` returns the 401. But then you have to close that response, repeat the request and limit the attempts yourself. `Authenticator` is OkHttp's hook for exactly this. Use both, for different jobs. |
| "`authenticate` is a suspend function." | It is not. OkHttp's `Authenticator` is a plain `fun interface` returning `Request?`. Any snippet with `override suspend fun authenticate` does not compile. |
| "`runBlocking` in an `Authenticator` is an anti-pattern." | The method cannot suspend, so something has to wait. It is acceptable if calls run on background threads, as Retrofit's `suspend` functions do, **and** the refresh has its own `Dispatcher`. |
| "A `Mutex` is enough to prevent double refresh." | It puts them in a queue. Without looking again inside the lock you still perform all of them. |
| "A failed refresh means log out." | Only `invalid_grant`-shaped failures do. Network errors must not sign anyone out. |
| "Rotation is optional complexity." | Rotation plus reuse detection is what makes a stolen refresh token detectable. It is also what makes single-flight mandatory. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Single-flight `Authenticator` | ❌ Cost |
|---|---|---|
| Correctness under load | One refresh for N concurrent 401s | Requires the double-check, not just the lock |
| Latency | Waiters get the fresh token without their own round trip | All waiters block on the slowest refresh |
| Compatibility with rotation | Rotated tokens stay consistent | Atomic pair persistence is mandatory |
| Threading | Runs on the call's own background thread | The `runBlocking` bridge looks wrong to reviewers; comment it |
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
- The most useful number to record in this chapter is `refresh_attempts_per_expiry`. It should be exactly 1. Anything above that is the stampede, live in production.
- MockWebServer: enqueue two 401s, one refresh response, two 200s; fire two concurrent calls; assert the refresh server saw exactly one request. See [Testing auth](#testing-auth).
- Log a per-refresh correlation ID plus the mutex wait duration. Long waits mean your token endpoint is now on your app's critical path.
- Structured events for `refresh_success`, `refresh_invalid_grant` and `refresh_transient` as three separate counters — the ratio between the last two is your logout-bug detector.
- OkHttp's `EventListener` gives per-call timing without touching the token; see [12 · Networking](12-networking-serialization-images.md).

### 11 · 📚 References
- OkHttp `Authenticator` source, including its own `responseCount` idiom: <https://github.com/square/okhttp/blob/master/okhttp/src/commonJvmAndroid/kotlin/okhttp3/Authenticator.kt>
- OAuth 2.0 Security BCP on refresh-token rotation and reuse detection (RFC 9700): <https://datatracker.ietf.org/doc/html/rfc9700>
- OAuth 2.0 (RFC 6749) §6, refreshing an access token: <https://datatracker.ietf.org/doc/html/rfc6749>
- Related: [12 · Networking, Serialization & Images](12-networking-serialization-images.md) · [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)

---

## Session restoration across process death

Storage and refresh come together when the app starts again after Android stopped it.

### 1 · In one line
After Android stops the process, rebuild the session from the encrypted file and one refresh. Until you know the answer, show "not known yet", never the sign-in screen.

### 2 · The problem it solves
Android stops background processes routinely; its low-memory killer (LMKD) does not ask. The user then returns through the Recents screen and the system recreates your task, restoring the Activity/Fragment back stack and any `SavedStateHandle` — but not your `Application`-scoped singletons, and certainly not your in-memory access token.

Teams discover this in a predictable order: first the app crashes on `sessionManager.currentUser!!`, so they add a null check; then it shows a login screen to a signed-in user because null was interpreted as signed out; then it flashes the login screen for 200 ms before the durable read completes. The fix for all three is the same — an explicit "not yet known" state — and it belongs in the state machine, not in each screen.

### 3 · Example
```kotlin
@HiltViewModel
class SessionViewModel @Inject constructor(
    private val session: SessionStore,
    private val refresher: TokenRefresher,      // the same one the network client uses
) : ViewModel() {

    private val _state = MutableStateFlow<AuthState>(AuthState.Unknown)
    val state: StateFlow<AuthState> = _state.asStateFlow()

    init { viewModelScope.launch { restore() } }

    private suspend fun restore() {
        // Null means "no saved session". The store also says null when it had to throw the file
        // away because its Keystore key is gone.
        val account = try {
            session.accountId()
        } catch (e: IOException) {
            return      // the disk did not answer: stay in Unknown, and let the screen offer "try again"
        }
        if (account == null) {
            _state.value = AuthState.SignedOut(SignOutReason.NoSavedSession)
            return
        }
        _state.value = try {
            val token = refresher.freshToken(staleToken = null)
            if (token != null) AuthState.Authenticated(account)
            else AuthState.SignedOut(SignOutReason.RefreshRejected)
        } catch (e: IOException) {
            // No answer is NOT signed out. Show cached content and try again later.
            AuthState.Offline(account)
        }
    }
}
```

The screen that follows from it has three branches, not two:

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

### 4 · Why it was designed this way
This is [07 · Lifecycle, ViewModel & Navigation](07-lifecycle-viewmodel-navigation.md)'s process-death problem with a security constraint bolted on: the state you restore is a **credential**, so the usual "just put it in `SavedStateHandle`" answer is wrong.

| Storage | Survives config change | Survives process death | Acceptable for a token? |
|---|---|---|---|
| `ViewModel` field | ✅ | ❌ | ✅ for the access token — losing it is correct |
| `SavedStateHandle` / `Bundle` | ✅ | ✅ | 🔴 No — The `Bundle` is handed to the system process, unencrypted and outside your control |
| Encrypted DataStore | ✅ | ✅ | ✅ for the refresh token |
| Block Store | ✅ | ✅ (and across devices) | 🟠 For an opaque restore token, revalidated server-side |

The `SavedStateHandle` row is the one that catches people. It is the right place for UI state and the wrong place for secrets, because saved state leaves your process and is kept by the system in a form you do not control.

### 5 · 🏗️ How it works internally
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

**The deep-link race.** (A **deep link** is an address or notification that opens a screen in the middle of the app.) A notification tap can launch you directly into an account-scoped screen while `AuthState` is still `Unknown`. If that screen fires its API call immediately, it 401s, triggers a refresh, and races the restoration path — the stampede from [Token refresh](#token-refresh), now on cold start. Gate account-scoped destinations on `AuthState != Unknown` at the navigation layer, once, rather than in every screen.

**What restores and what does not:**

| State | Survives process death? | Why |
|---|---|---|
| Encrypted refresh token | ✅ | It is on disk |
| In-memory access token | ❌ | By design — it is re-derived |
| OkHttp connection pool, DNS cache | ❌ | Rebuilt; costs a few hundred ms on the first call |
| WorkManager enqueued work | ✅ | Persisted in its own database |
| The back stack | ✅ | Restored by the system from saved state |
| An in-flight OAuth flow's `code_verifier` | Only if you persisted it | See [Custom OAuth](#custom-oauth-and-oidc-providers) |

### 6 · ⚠️ Caveats & gotchas
- 🔴 Never put a token in `SavedStateHandle` or an `onSaveInstanceState` `Bundle`. They leave your process unencrypted and are kept where you do not control them.
- The restoration read is disk I/O and possibly a network call. Doing it in `Application.onCreate` blocks cold start; do it in an application-scoped coroutine and let the UI observe.
- Widgets, tiles, app shortcuts and quick-settings entries can invoke your app with no Activity at all. They need the same four states.
- If restoration is triggered from more than one place (a ViewModel and a startup initialiser), share the `TokenRefresher` from [Token refresh](#token-refresh), or you race yourself on your own cold start.
- After a restart and before the first unlock, ordinary app storage is still locked. Only components marked `directBootAware` run then, and for them the token read fails in a way that is not sign-out. Handle `UserManager.isUserUnlocked()` explicitly if you run before unlock.
- "Don't keep activities" reproduces Activity recreation but **not** process death. Use `adb shell am kill` for the real thing.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "`SavedStateHandle` is the right place for session state." | It is right for UI state and wrong for credentials — the system keeps it outside your process, unencrypted. |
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

## Auth concepts

Shelf can now keep a user signed in. The next sections are about getting the first tokens in better ways than a password form, starting with the vocabulary of OAuth and what is inside a token.

### 1 · In one line
Send the user to the identity provider's own page, get back a one-time code, and exchange it with PKCE. Add OpenID Connect when you need to know *who* signed in. Put no secret in the app, and check every token on the server.

### 2 · The problem it solves
You install a budgeting app and it asks for your bank's website password so that it can read your transactions. It can now do anything you can, for ever, and the only way to stop it is to change your password, which also stops every other app you gave it to.

OAuth 2.0 replaced that with a token that is limited in what it allows (its **scope**), expires, and can be cancelled on its own. The four parties have standard names, and the documentation uses them all the time:

| Name in the standard | In the story above |
|---|---|
| Resource owner | Asha |
| Client | The Shelf app |
| Authorization server (IdP, when it signs people in) | `login.library.example`, which signs her in and issues tokens |
| Resource server | The API that accepts the access token |

OAuth 2.0 alone says nothing about *who* the user is. Apps used to guess it: "I called `/userinfo` with this token and got Asha's name, so this must be Asha." But the token may have been issued to another, dishonest app that Asha once used, and then passed on to yours. OpenID Connect added the ID token, which names both the person and the app it was issued to, and is signed. Your server can check both.

### 3 · Example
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
    val aud: String,       // the standard also allows a list here; check what your provider sends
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

### 4 · Why it was designed this way
A **grant** is a way of obtaining tokens. The 2012 standard had several, for the browsers and devices of the time. Two of them should no longer be used, and the reasons explain the design of the one that survived:

| Grant | Status on mobile | Why |
|---|---|---|
| Authorization Code + PKCE | 🟢 The only correct choice | The code arrives via redirect and is useless without the verifier; tokens never touch the URL bar, browser history, or `Referer`. |
| Implicit (`response_type=token`) | 🔴 Dead | Tokens are delivered in the URL **fragment** — leaked to browser history, extensions, and any app that can claim the redirect. No refresh tokens. RFC 9700 advises against it, and the OAuth 2.1 draft leaves it out. |
| Resource Owner Password Credentials (ROPC) | 🔴 Dead | The app sees the plaintext password, defeating the entire purpose of OAuth, and leaving no room for a second factor or another provider. RFC 9700 forbids it, and the OAuth 2.1 draft leaves it out. |
| Client Credentials | 🔴 Never on mobile | Requires a client secret; a public client cannot hold one. |
| Device Authorization Grant (RFC 8628) | 🟠 Correct for TV/Wear/no-browser | Not for phones — you have a browser, use it. |

The constraint that forced PKCE specifically: a public client cannot authenticate itself to the token endpoint, so the token endpoint had no way to tell the real app from an app that had intercepted the redirect. PKCE substitutes a **per-request** proof of possession for the missing **per-client** secret.

### 5 · 🏗️ How it works internally
Here is the exchange from step 5 again, in the form many companies use: the app's own server exchanges the code, because a server *can* keep a secret. Then the server also makes the `nonce`, because the one who made it must be the one who checks it. **JWKS** is the identity provider's published list of public keys; its address is the `jwks_uri` in the provider's **discovery document**, a public file that lists its endpoints. The `kid` in a token says which of the keys to use.

```mermaid
sequenceDiagram
    participant App
    participant Tab as Custom Tab
    participant IdP
    participant Backend
    App->>Backend: start a sign-in
    Backend-->>App: login id and nonce, kept by the backend for a few minutes
    App->>App: create random verifier and state
    App->>App: challenge = BASE64URL of SHA-256 over verifier
    App->>Tab: /authorize?response_type=code&code_challenge&state&nonce
    Tab->>IdP: user authenticates in browser session
    IdP-->>Tab: 302 redirect?code=…&state=…
    Tab-->>App: App Link callback
    App->>App: stop unless state equals the stored state
    App->>Backend: POST login id, code, verifier, redirect_uri
    Backend->>IdP: POST /token with confidential client secret
    IdP->>IdP: SHA-256 over verifier == stored challenge?
    IdP-->>Backend: id_token + access_token + refresh_token
    Backend->>IdP: GET the public keys, address from the discovery document
    Backend->>Backend: verify sig, iss, aud, exp, iat, nonce
    Backend-->>App: app session tokens
```

**JWT structure.** `header.payload.signature`, each segment base64url. The header carries `alg` and `kid`; `kid` selects the key from the IdP's JWKS. Verification order matters:

1. Split and parse — reject anything that is not exactly three segments.
2. Read `kid`, fetch the matching JWKS key (cached, refreshed on unknown `kid`).
3. **Verify the signature with an allow-list of algorithms.** The token's own header says which algorithm to use, and an attacker writes that header. Two old attacks used this: `alg: none`, meaning "no signature needed", and changing RS256 (sign with a private key, check with a public one) to HS256 (one shared key does both), so that the server's *public* key, which everyone has, became the secret.
4. Only then read claims: `iss` exact-match, `aud` == your client ID, `exp`/`iat`/`nbf` with ≤60 s leeway, `nonce` == the one you generated.

Steps 3 and 4 in that order is the whole point. A library that decodes claims before verifying the signature has already lost.

**Token lifetimes** are a risk budget, not a UX setting:

| Artefact | Typical lifetime | Where it lives on Android | The bug people ship |
|---|---|---:|---|
| Authorization code | 30–60 s, single use | Never persisted; in flight only | Retrying the code after process recreation — codes are one-shot |
| Access token | 5–60 min | Memory only | Persisting it "so we don't refresh so often" |
| ID token | Minutes | Verify, extract claims, discard | Trusting the decoded payload in the app |
| Refresh token | Days–months, often rotating | Keystore-wrapped durable store, backup-excluded | Concurrent refresh → rotation → forced logout |

**Scopes** are authorization, not authentication. `scope=openid` is what turns an OAuth request into an OIDC one and is the reason you get an `id_token` at all. Requesting `offline_access` is what gets you a refresh token from many providers.

**One document to know about.** OAuth 2.1 collects this advice into one text: PKCE for the code flow, no implicit grant, no password grant, exact redirect addresses. In December 2026 it was still a [draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/). The advice itself is already current practice through RFC 9700.

**Making a stolen token useless.** A bearer token works for whoever holds it. **DPoP** ([RFC 9449](https://datatracker.ietf.org/doc/html/rfc9449)) ties a token to a key pair instead. The app sends a small signed statement with each request, containing the method, the address and the time, and the server refuses a token that arrives without a signature from the right key. If the private key lives in the Android Keystore, a copied token cannot be used elsewhere. The cost is support on both the authorization server and your API, handling of wrong clocks, and a signature for every request. It is worth asking for in banking and health, and more than most apps need.

### 6 · ⚠️ Caveats & gotchas
- `aud` for a Google ID token verified by your backend is normally the **web/server** client ID, not the Android client ID. This mismatch is the most-reported "backend rejects a token that works fine on device" cause.
- `nonce` is only useful if you *generated* it and *check* it. A nonce echoed back but never compared is decoration.
- Refresh-token rotation with reuse detection means presenting an already-rotated token invalidates the whole family. That is a feature — and it is why [Token refresh](#token-refresh) must be single-flight.
- `sub` is unique only within its issuer, so store the pair `(iss, sub)`. Some providers also give each app a different `sub` for the same person, so do not use it to match users between apps. The same human has a different `sub` at another IdP. Account linking is a server design problem you cannot defer.
- JWTs are not revocable by construction. If you need instant revocation you need either short lifetimes or a server-side lookup — pick deliberately.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "A JWT that decodes is a JWT that's valid." | Decoding is base64. Validity is a signature check and then the checks on its claims. |
| "OAuth 2.0 logs users in." | OAuth 2.0 authorises. OIDC — `scope=openid` plus a verified `id_token` — authenticates. |
| "PKCE is only needed if you don't have a client secret." | RFC 9700 recommends PKCE for **all** clients, confidential ones included. |
| "JWTs are encrypted so it's fine to put the user's email in them." | JWS is signed and world-readable. Anything in the payload is public to whoever holds the token. |
| "Longer access-token lifetimes mean fewer refreshes and better battery." | They mean a longer window in which a stolen token works. A refresh costs one request per token lifetime, not per call. |
| "We can skip `state` because we use PKCE." | They were designed for different attacks: PKCE ties the code to the app that asked, `state` ties the response to the sign-in the user started (the attack is called cross-site request forgery, CSRF). RFC 9700 lets PKCE do both jobs *if* you are sure the server enforces it. Sending `state` as well costs one random value and does not depend on that. |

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

## Custom OAuth and OIDC providers

Now the code for step 5: leave for the browser, come back with an answer.

### 1 · In one line
Open the provider's sign-in page in the user's real browser, shown on top of your app, and get the answer back as a link. Never show it in a `WebView`, a browser component that your own app controls.

### 2 · The problem it solves
Step 5 of the opening is four messages. Turning them into an app is where the work is: building the address, making and checking `state`, opening a browser, catching the link that comes back, surviving a stopped process in between, exchanging the code, reading the errors, renewing tokens and storing them. Each has gone wrong in real apps, and several of those mistakes were security holes. Libraries exist because the list is the same for every app.

The first idea most people have is a `WebView`. It is right there, it shows the page inside your screen, and you can see when the page redirects. That is also what is wrong with it: your app can read every key the user presses. The user cannot tell an honest app from one that is collecting passwords, and the provider cannot either. Google and other large providers therefore refuse to sign people in inside a `WebView`.

A **Custom Tab** is the answer to that. It is the user's own browser (Chrome, Firefox, …) opened inside your task with your toolbar colour. The page runs in the browser's process. Your app cannot read it, the address bar shows who is asking, and a user who is already signed in to the provider in that browser may only need to tap "Continue".

### 3 · Example
```kotlin
// Receives the App Link. singleTask in the manifest, so that a running instance gets
// onNewIntent instead of a second copy being created.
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
        // Other apps can start this activity too, with any link they like.
        val data = intent.data
        if (data == null || data.scheme != "https" || data.authority != "app.shelf.example" ||
            data.path != "/oauth/callback"
        ) {
            finish()
            return
        }
        val error = data.getQueryParameter("error")
        val code = data.getQueryParameter("code")
        val state = data.getQueryParameter("state")

        // Read from durable storage: the process may have been recreated while the user
        // was in the browser, so an in-memory field would be null here.
        val started = pending.load()

        val outcome = when {
            started == null -> OAuthOutcome.NoPendingFlow
            // First of all: does this answer belong to the sign-in we started? An error from a
            // stranger's link must not cancel it either. The comparison takes constant time.
            state == null || !MessageDigest.isEqual(state.toByteArray(), started.state.toByteArray()) ->
                OAuthOutcome.StateMismatch
            error != null -> OAuthOutcome.Denied(error)
            code == null -> OAuthOutcome.Malformed
            else -> OAuthOutcome.Code(code, started.verifier, started.nonce)
        }

        if (outcome != OAuthOutcome.StateMismatch) pending.clear()   // used once
        AuthResultBus.publish(outcome)        // token exchange happens off the UI thread
        finish()
    }
}

sealed interface OAuthOutcome {
    /** [nonce] is compared with the one in the ID token after the exchange. */
    data class Code(val code: String, val verifier: String, val nonce: String) : OAuthOutcome
    data class Denied(val error: String) : OAuthOutcome
    data object Malformed : OAuthOutcome
    data object NoPendingFlow : OAuthOutcome
    data object StateMismatch : OAuthOutcome
}
```

Here the app exchanges the code itself, as a public client. So it keeps the `nonce` and checks, after the exchange, that the ID token contains it and that `iss`, `aud` and `exp` are right. That is enough to talk to the *provider's* API. It does not sign anybody in to *your* server: send the ID token there and let the server verify it, and never send just a user id. If your backend does the exchange, let the backend make and check the nonce, as in the diagram in [Auth concepts](#auth-concepts).

The manifest entry that sends the link to this activity:

```xml
<activity
    android:name=".OAuthRedirectActivity"
    android:exported="true"
    android:launchMode="singleTask">
    <!-- autoVerify: Android checks assetlinks.json on the website before it trusts the claim -->
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="app.shelf.example" android:path="/oauth/callback" />
    </intent-filter>
</activity>
```

`PendingAuthStore` is a small file like the session store above, holding the three values until the answer comes. Here its `save` and `load` are plain blocking calls on a few bytes: `save` must be finished before the browser opens, because the process may be stopped right after. (StrictMode will point them out in a debug build. If you would rather not see that, make both `suspend` functions that do their work in `withContext(Dispatchers.IO)`, and open the browser only after `save` has returned.) `AuthResultBus` stands for however your app hands a result to its repository.

Starting the sign-in. The order matters: save, then leave.

```kotlin
fun startAuthorization(activity: Activity, pending: PendingAuthStore) {
    val verifier = Pkce.codeVerifier()
    val state = Pkce.randomUrlSafe(16)
    val nonce = Pkce.randomUrlSafe(16)

    pending.save(verifier = verifier, state = state, nonce = nonce)  // BEFORE launching

    val authUri = Uri.parse("https://login.library.example/authorize").buildUpon()
        .appendQueryParameter("response_type", "code")
        .appendQueryParameter("client_id", BuildConfig.OAUTH_CLIENT_ID)
        // A verified App Link, not a custom scheme: another app cannot claim it.
        .appendQueryParameter("redirect_uri", "https://app.shelf.example/oauth/callback")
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

The same with an Auth Tab (**compiled** with `androidx.browser` 1.10.0). Register the callback when the activity is created, because the process may be restarted before the answer arrives:

```kotlin
class SignInActivity : ComponentActivity() {
    private val authTab = AuthTabIntent.registerActivityResultLauncher(this) { result ->
        when (result.resultCode) {
            AuthTabIntent.RESULT_OK -> onRedirect(result.resultUri)     // check state, as above
            AuthTabIntent.RESULT_CANCELED -> onAbandoned()
            else -> onVerificationFailed(result.resultCode)             // site and app not linked
        }
    }

    fun open(authorizeUrl: Uri) {
        AuthTabIntent.Builder().build()
            .launch(authTab, authorizeUrl, "app.shelf.example", "/oauth/callback")
    }
}
```

If the browser fell back to a Custom Tab, closing it also gives `RESULT_CANCELED`, even when the link has already reached `OAuthRedirectActivity`. So do not show "cancelled" before checking whether a result came the other way.

**Should you write this yourself?** The steps are shown by hand so that you can see where the security comes from. [AppAuth for Android](https://github.com/openid/AppAuth-Android) does them for you: discovery, PKCE, `state`, the exchange, and an `AuthState` object that you save. Its last release, 0.11.1, is from December 2021. In December 2026 the repository was not archived and still received commits. It works and is widely used, but it does not know about Auth Tab, and a security library without a release in five years is something to decide about on purpose. Many identity providers (Auth0, Okta, Microsoft and others) publish their own Android library; if yours does, compare that first. Whatever you choose, hide it behind an interface of your own.

### 4 · Why it was designed this way
RFC 8252, "OAuth 2.0 for Native Apps", is the design document. Its central rule is to use the browser on the device and not an embedded one:

| Property the system browser has | What you lose in a WebView |
|---|---|
| The site's address, shown by the browser and not by your app | The user has no way to tell your login screen from a fake one |
| Shared cookie jar | No SSO — the user re-authenticates in every app, every time |
| Safe Browsing, HSTS, certificate UI | Nothing; you are the security UI |
| The app cannot read what's typed | The host app can trivially capture credentials |
| IdP policy compliance | Blocked user agent; the flow simply fails |

You cannot restyle the page or hide its address. That is what the user is relying on.

**Auth Tab** is a newer form of Custom Tab made only for signing in (`androidx.browser` 1.9 and later; Chrome 137 and later). You tell it which address the answer will come to. The browser catches that address itself and hands it to a callback in your activity, so no other app can receive it and you need no intent filter for browsers that support it. For an `https` address the browser first checks that the website and your app belong together. When the browser does not support Auth Tab, the same call opens an ordinary Custom Tab, and the answer arrives as a link, so keep that path too.

### 5 · 🏗️ How it works internally
The redirect is the interesting part. There are two ways the authorization response gets back into your process, and they have different threat models:

| Redirect scheme | How it's claimed | Interception risk |
|---|---|---|
| Verified App Link (`https://app.shelf.example/oauth/callback`) | 🟢 Platform verifies your `assetlinks.json` before routing | Another app cannot claim it |
| Custom scheme (`com.example.app:/oauth2redirect`) | Any app declaring the same scheme is a candidate | 🟠 A malicious app can register the same scheme and receive the code |
| Loopback (`http://127.0.0.1:<port>`) | Local listener | Desktop pattern; not idiomatic on Android |

A thief who catches a custom-scheme redirect gets a code that PKCE makes useless. A verified App Link is still better, because the redirect does not reach the thief at all. An Auth Tab with an `https` address gives the same protection inside the browser.

The second subtlety is **process death mid-flow**. The user leaves your app for the browser; the system may kill your process while they type their password. When the redirect arrives, your process is recreated. Anything you kept only in memory (the `code_verifier`, the `state`, the `nonce`) is gone, and the sign-in fails with a confusing "state mismatch". They must be persisted to durable storage *before* the browser is launched. This is the same class of problem as [07 · Lifecycle & process death](07-lifecycle-viewmodel-navigation.md), applied to a security-critical value.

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

### 6 · ⚠️ Caveats & gotchas
- Persist `code_verifier`, `state` and `nonce` to disk before launching the browser, and treat them as single-use. Encrypt them if your threat model includes a rooted device; delete them on completion either way.
- `AuthState` must be re-persisted after every token response, not only after the first. Rotation means the copy on disk goes stale in seconds.
- **With more than one provider, check which one answered.** A dishonest or hacked provider can make your app send it a code that another provider issued (a *mix-up attack*). Store the chosen provider beside `state`. If the answer has an `iss` parameter ([RFC 9207](https://datatracker.ietf.org/doc/html/rfc9207)), compare it with that provider's issuer before the exchange; if a provider does not send one, give each its own redirect address.
- `launchUrl` throws `ActivityNotFoundException` on a phone without a browser. Catch it and say so.
- Prefer the discovery document (`/.well-known/openid-configuration`) over hard-coded endpoints — IdPs move them, and hard-coding turns a server-side migration into an app release.
- Set `launchMode="singleTask"` on the redirect Activity, and handle both `onCreate` and `onNewIntent`. Missing `onNewIntent` produces "the callback only works on a cold start".
- If you must use a custom scheme, make it your package name (`com.example.app:/…`) and rely on PKCE + `state`. Do not use a generic scheme like `myapp://`.
- The Custom Tab can be dismissed by the user with no callback at all. Your state machine needs a "flow abandoned" branch driven by lifecycle, not by a result.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "WebView gives more control, so it's the better engineering choice." | It removes every browser security property and is blocked by major IdPs. It is the one place where less control is the feature. |
| "Custom Tabs are just a WebView with a URL bar." | They are a system-browser instance with the browser's cookie jar, Safe Browsing and certificate handling. Your process cannot read their DOM. |
| "PKCE makes custom schemes safe." | It makes the intercepted *code* useless. The attacker still learns that a login happened and can mount UX attacks. Verified App Links avoid the interception entirely. |
| "`state` is optional now." | Only if you are certain that the server enforces PKCE ([Auth concepts](#auth-concepts)). The app cannot see that, and checking `state` costs one comparison. Send it. |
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
| The provider's own library, or AppAuth | Writing the protocol again without a reason | Your own code only if you test every failure in this section |

### 10 · 🔍 How to observe it
- `adb shell am start -W -a android.intent.action.VIEW -d "https://app.shelf.example/oauth/callback?code=x&state=y"` — proves the redirect routes to your Activity without running the whole flow.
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

The code above calls `Pkce` without showing it. Here it is, with the attack it was invented for.

### 1 · In one line
Before leaving for the browser, send the *hash* of a random string. When you come back for the tokens, send the string itself. Only the app that began the sign-in can do that, so a stolen code is worthless.

### 2 · The problem it solves
Asha has a second app on her phone, a torch app of doubtful origin. Its manifest claims the link type `com.example.shelf:`, the same one Shelf uses. Android lets any app do that. When the library sends the browser to `com.example.shelf:/callback?code=AUTH_99`, the torch app may be the one that opens.

It now has a valid code. Before PKCE (RFC 7636, 2015) nothing stopped it from going to `/token` and exchanging it. A server-side app would be protected by a **client secret**, a password that the program itself sends. But a phone app is a **public client**: whatever is in the APK can be read by anyone who downloads it, in minutes. The identity provider could not tell Shelf from the torch app.

PKCE gives the app a secret that is made fresh for each sign-in and is never in the APK.

### 3 · Example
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

### 4 · Why it was designed this way
PKCE substitutes a **per-authorization** secret for the missing **per-client** secret. The design constraints that produced its exact shape:

| Constraint | Design answer |
|---|---|
| The client can't hold a long-lived secret | Generate a fresh one per authorization request |
| The secret must not travel in the (interceptable) redirect | Send only its hash on the way out; send the secret only on the direct, TLS-protected token call |
| The authorization server must be stateless-ish about it | Store the challenge alongside the pending code; compare on redemption |
| Must work where SHA-256 is unavailable | A `plain` method exists — and is 🔴 pointless, because `plain` puts the verifier in the interceptable request |
| Must not break existing servers | Purely additive parameters |

So the hash travels by the road that others can watch, and the original string travels by the direct, encrypted one.

### 5 · 🏗️ How it works internally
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

#### The attack and the defence, step by step

| Step | Who | What happens | Why it is safe |
|---:|---|---|---|
| **1** | **Legitimate App** | Generates `verifier = "dBjftJeZ4CVP..."` (`32 random bytes`); persists to encrypted store before launching browser. | Survives process death while user is in the Custom Tab. |
| **2** | **Legitimate App** | Computes `challenge = BASE64URL(SHA256(verifier))` = `"E9Melhoa2Owv..."` and sends only `challenge` in `/authorize`. | Even if an attacker snoops the URL, SHA-256 is one-way; `verifier` cannot be reversed. |
| **3 (Attack path)** | **Malicious App** | Intercepts `myapp://callback?code=AUTH_99` via custom-scheme collision and calls `POST /token` with `code=AUTH_99`. | Fails with `400 invalid_grant` because attacker does not possess `verifier`. |
| **4 (Happy path)** | **Legitimate App** | Receives `code=AUTH_99` (ideally via verified App Link so step 3 cannot even intercept), loads `verifier` from store, and calls `POST /token` over TLS with `code=AUTH_99` + `code_verifier`. | IdP hashes `code_verifier`, matches `"E9Melhoa2Owv..."`, and issues tokens. |

**Exactly which attack it closes:** *authorization code interception* — an attacker who observes or captures the redirect (a colliding custom scheme, a logged URL, a shoulder-surfed deep link) cannot redeem the code, because redemption additionally requires a value that only ever travelled over the direct client→token-endpoint TLS connection.

**What it does not close:** an attacker who compromises the *device* and reads your persisted verifier; a malicious app that phishes the user in its own UI; CSRF against the redirect (that is `state`); and a compromised token endpoint. PKCE is one narrow, important guarantee.

**Parameter rules from RFC 7636.** The verifier is 43–128 characters from the unreserved set `[A-Za-z0-9-._~]`; `BASE64URL` here means base64url **without padding**. `S256` is mandatory-to-implement for servers and mandatory-to-use for clients that can compute SHA-256 — which is every Android device.

### 6 · ⚠️ Caveats & gotchas
- `Base64.NO_WRAP` is not optional. Android's `Base64` inserts line breaks by default, and a wrapped challenge is a silent, hard-to-read 400.
- Hash the ASCII bytes. The verifier alphabet is ASCII-only, so `US_ASCII` and `UTF_8` agree — but being explicit documents the spec requirement.
- `code_challenge_method=plain` defeats the purpose: the verifier itself goes through the interceptable channel. If a server only supports `plain`, that is a finding, not a configuration.
- Use a verifier once, for one sign-in, and delete it afterwards. A verifier that is reused or left on disk is a lasting secret again.
- Some IdPs require PKCE only for public clients and silently ignore the parameters otherwise — meaning a misimplemented challenge passes in staging. Test against a server with PKCE enforced.
- `SecureRandom()` with no seeding is correct on Android. Seeding it yourself, or using `Random`, is a downgrade.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "PKCE replaces the client secret." | It replaces the *purpose* the secret served for public clients. Confidential clients should use both — RFC 9700 recommends PKCE for all clients. |
| "PKCE and `state` are redundant." | PKCE binds the code to the requesting instance. `state` binds the response to the request. An enforced PKCE happens to stop both attacks, but the app cannot tell whether it is enforced. Use both. |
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
- Check the messages in a test, not in the log. Let MockWebServer play the token endpoint, and assert that the recorded `/token` body contains `code_verifier`. Assert separately that the `/authorize` address contains `code_challenge` and `code_challenge_method=S256`. A logging interceptor that prints bodies would write the code, the verifier and then the new tokens to the log.
- Deliberately corrupt one character of the verifier in a staging test; the server must return `invalid_grant`. If it returns tokens, PKCE is not enforced server-side and you have a much bigger finding.
- Enable "Don't keep activities" and complete the flow — the only reliable way to catch in-memory verifier storage.

### 11 · 📚 References
- PKCE (RFC 7636), including the Appendix B test vector: <https://datatracker.ietf.org/doc/html/rfc7636>
- PKCE overview: <https://oauth.net/2/pkce/>
- OAuth 2.0 for Native Apps (RFC 8252) — PKCE required for native clients: <https://datatracker.ietf.org/doc/html/rfc8252>
- OAuth 2.0 Security BCP (RFC 9700): <https://datatracker.ietf.org/doc/html/rfc9700>

---

## Credential Manager

OAuth covers sign-in at somebody else's page. For accounts of your own, the phone itself can offer what the user already has.

### 1 · In one line
🟢 Ask Android "does this user have a way to sign in to my app?" and it shows one sheet with their saved password, their passkey or their Google account. The library is `androidx.credentials`.

### 2 · The problem it solves
Asha comes back to Shelf after a year on a new phone. She does not remember whether she used a password, a passkey or Google. Her password manager does. The app only has to ask, once:

```kotlin
val response = credentialManager.getCredential(
    context = activity,
    request = GetCredentialRequest(listOf(GetPasswordOption(), passkeyOption, googleOption)),
)
```

Until 2023 this took five separate APIs: Smart Lock for Passwords, One Tap, Google Sign-In, a FIDO2 client for security keys, and Autofill for the text fields. Each had its own screen, its own way of returning a result and its own errors, and most of them could not handle a passkey.

A **credential provider** is the app that stores the credentials, such as Google Password Manager, 1Password or Bitwarden. The user chooses it in the phone's settings.

### 3 · Example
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

Every branch of `dispatch` ends in a **server call**. `PasswordCredential` gives you a plaintext password that only your server can check; `PublicKeyCredential` gives you an assertion only your server can verify. Nothing here signs the user in locally.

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

The `Activity` is passed into the call and never stored in the ViewModel. There is still a gap: the call waits while the sheet is open, and if the user rotates the phone at that moment, the waiting coroutine holds the old Activity. The current [documentation](https://developer.android.com/identity/sign-in/credential-manager-siwg-implementation) recommends wrapping it, `context = MutableContextWrapper(activity)`. From version 1.7 (still alpha in December 2026) the library then swaps in the new Activity by itself; with 1.6 the wrapper is harmless but does nothing yet.

### 4 · Why it was designed this way
**Fragmentation** is the driving force, and the design consequence is a *broker*, not a library:

| Constraint | Design consequence |
|---|---|
| Passkeys, passwords and federated tokens are structurally different | One request carrying a **list of options**; a polymorphic `Credential` result the app must branch on |
| Third-party password managers must be first-class | Providers are separate apps registered with the system; the app never talks to them directly |
| The app must not see credentials it wasn't offered | The UI is drawn by the system/provider, outside your process — you cannot style it, and that is the point |
| Must work below Android 14 | Jetpack library with a Play-services-backed backport for older API levels |

The app cannot look in advance whether there is anything to show. So "no credential available" is a normal answer and not an error. A new user always gets it.

### 5 · 🏗️ How it works internally
`CredentialManager.create(context)` returns an interface implementation that, on `getCredential`, marshals your `GetCredentialRequest` to the system credential service (or, below the framework version, to a Play-services-backed provider). The system queries every registered credential provider for candidate entries matching your declared options, aggregates them, and shows the bottom sheet. Your process is not involved in enumerating or displaying credentials — it receives only the one the user picked. It needs an **Activity** context, so that the sheet opens on top of your screen.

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

The calls you need:

| Call | Signature (1.6.0) |
|---|---|
| Create | `CredentialManager.create(context)` |
| Get | `suspend getCredential(context: Context, request: GetCredentialRequest): GetCredentialResponse` |
| Clear | `suspend clearCredentialState(request: ClearCredentialStateRequest)` |
| Password option | `GetPasswordOption()` |
| Passkey option | `GetPublicKeyCredentialOption(requestJson = …, clientDataHash = null)` |
| Request | `GetCredentialRequest(credentialOptions = listOf(…))` |
| Failure base | `GetCredentialException`, with `NoCredentialException` as the "nothing to offer" case |

`clearCredentialState` is the one most apps miss: it tells providers to drop the active credential session so the next `getCredential` shows the full set of options rather than fast-pathing the account the user just signed out of. With `ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL` it removes the key that would sign the user in on a new phone ([Account recovery](#account-recovery)).

### 6 · ⚠️ Caveats & gotchas
- ✅ Passing an `Application` context is documented as giving undefined UI-transition behaviour. Use the Activity.
- Not every phone can do everything. Passkeys need a screen lock and a provider that supports them, and on Android 13 and lower the work is done through Google Play services. Add the `credentials-play-services-auth` artifact for those phones, and keep a path that needs none of it.
- Cancel the coroutine and you cancel the UI. If you launch from a composition scope, a configuration change kills the selector mid-flow; use a ViewModel scope when the flow must survive rotation. ✅ This is called out in the official sample.
- `NoCredentialException` is thrown when the request's constraints match nothing — including when `filterByAuthorizedAccounts(true)` finds no previously authorised account. It is a UX branch.
- Save the credential *after* server success, not after the form submits. Saving on submit trains password managers with passwords your server rejected.
- Do not rely on the order of your options to decide what the sheet shows first. The system and the provider decide.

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

One of the options on that sheet deserves a section to itself, because it changes what your server stores.

### 1 · In one line
A passkey is a key pair made for one website or app. The private key stays with the user's password manager and signs a challenge from your server, which holds only the public key. For any other site it does not work.

### 2 · The problem it solves
Passwords fail in four ways at once. People use the same one on several sites. They type it into convincing fake pages. A stolen server table exposes many at a time. And typing one on a phone is miserable. Each remedy fixes one of these and makes another worse: strict rules make them harder to type, and a code by SMS can be typed into the fake page as well.

A passkey removes three of the four by its construction. There is no shared secret to reuse. The server has nothing worth stealing. And the phone looks up the passkey by the name of the site that is asking, so a fake site gets nothing.

Three names appear in all the documentation. **WebAuthn** is the web standard that defines the messages. **FIDO2** is the wider family of standards it belongs to. The site or app that a passkey belongs to is the **relying party** (RP), and its **RP ID** is a domain such as `shelf.example`.

### 3 · Example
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

Two details from version 1.6.0. `CreatePublicKeyCredentialRequest(requestJson, preferImmediatelyAvailableCredentials = true)` fails at once with an exception when this phone cannot make a passkey, instead of offering to use another device; use it for a prompt the user did not ask for. And `CreatePublicKeyCredentialDomException` has a `domError` that tells you *which* WebAuthn error occurred. `InvalidStateError` means that this provider already holds a passkey for this account, so for the user nothing is wrong.

**When a passkey is removed.** If Asha deletes a passkey in Shelf's settings, only the server's public key is gone. Her password manager still offers the passkey, and signing in with it fails. Credential Manager 1.6 can tell the provider: `credentialManager.signalCredentialState(SignalUnknownCredentialRequest(json))`, where the JSON holds your `rpId` and the credential's id. The provider may then hide or remove it.

### 4 · Why it was designed this way
The **security** force dominates, with two hard constraints that shape the whole API:

- *The user must not be able to be tricked into using the credential elsewhere.* Hence RP-ID scoping enforced by the platform, not by the user's judgement, and hence the app→domain binding via Digital Asset Links.
- *The private key must be unextractable.* Hence generation inside the provider (secure hardware where available), and hence the app receiving only JSON — never key material.

Most passkeys are **synced**: the password manager copies them, encrypted, to the user's other devices. A key that died with the phone would be useless to most people. The price is that a passkey no longer proves "this one device", and whoever takes over the password manager's account may get the passkeys too. A passkey on a USB security key is not synced.

### 5 · 🏗️ How it works internally
There are two exchanges, which the standard calls **ceremonies** because a person takes part. In **registration** the phone makes a key pair and sends the public key. In **authentication** it uses the private key to sign a challenge. The **challenge** is a random value that the server makes up each time, so that an old answer cannot be used again.

**Registration:**

```mermaid
sequenceDiagram
    participant App
    participant Server
    participant Provider as Credential provider / secure hardware
    App->>Server: begin registration, already signed in or during sign-up
    Server-->>App: creation options with challenge, rp, user, pubKeyCredParams
    App->>Provider: createCredential with CreatePublicKeyCredentialRequest
    Provider->>Provider: verify user by biometric or PIN, make key pair for rp.id
    Provider-->>App: registrationResponseJson with clientDataJSON and attestationObject
    App->>Server: POST registration response
    Server->>Server: verify type, challenge, origin, rpIdHash, unused credential id
    Server->>Server: store credentialId, public key and signCount for the account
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
    Provider->>Provider: verify user, sign authenticatorData and clientDataHash
    Provider-->>App: authenticationResponseJson with clientDataJSON, authenticatorData, signature
    App->>Server: POST assertion
    Server->>Server: verify type, challenge, origin, rpIdHash, flags, signature, signCount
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
| Flags | UP (user present) set; UV (user verified by fingerprint, face or PIN) set if you required `userVerification: "required"` |
| Credential ID | not already registered to another account |
| Attestation, a certificate that says which kind of authenticator made the key | only if your policy needs it; then validate the certificate chain |

**Authentication** first finds the stored credential by its id, and checks that it belongs to the account named by `userHandle` (or to the account the user typed). It then repeats the checks with `type == "webauthn.get"`, adds a signature check over `authenticatorData ‖ SHA-256(clientDataJSON)` using the stored public key, and checks the sign counter. (`‖` means "followed by".) The **sign counter** was meant to reveal copied keys: a security key adds one each time, so a lower number than last time is suspicious. Synced passkeys are copies on purpose and usually always report `0`. If the stored and the new value are both `0`, there is nothing to learn. Otherwise a new value that is **not higher** than the stored one is a warning to look at, not a reason to lock the user out at once.

**Digital Asset Links.** How does the phone know that the Shelf app may use passkeys of `shelf.example`? The website says so, in a public file that names the app and the certificate it is signed with. It lives at `https://<rp-id>/.well-known/assetlinks.json`, and the relation that authorises credential use is ✅ `delegate_permission/common.get_login_creds`:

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
      "DD:EE:… Play App Signing key SHA-256 …",
      "11:22:… a new app has three of them: list each …"
    ]
  }
}]
```

The phone compares this with the certificate of the **installed** app. Everything installed from Play, from an internal test track as well as from production, is signed by Google with the **Play App Signing** key. The key you sign your upload with is a different one. A file that lists only the upload key gives the well-known "it works when I install it myself and fails from the Store".

Builds from your own computer are signed with a debug key. Do not add that key to the production site: anyone who has the debug key could then make an app that your site vouches for. Use a separate test domain (its own RP ID and its own `assetlinks.json`) for development. If you must install release builds that you signed yourself against production, add the upload key and know that you did. The file must be served as `application/json`, over HTTPS, with no redirect and no authentication.

### 6 · ⚠️ Caveats & gotchas
- The RP ID must be a **domain you control** (not a public ending such as `co.in`), and it must match between the creation options, the request options, and `assetlinks.json`. `app.example.com` and `example.com` are different RP IDs; a passkey created for one will not be offered for the other.
- Asset-link verification is cached by the platform. Fixing a bad `assetlinks.json` does not immediately fix installed devices; test on a clean profile.
- Registration must happen inside an already-authenticated session (or an atomic sign-up). Letting an unauthenticated caller register a passkey against an account is account takeover.
- Do not require attestation unless you have a genuine policy reason and a trust store to validate against. Most consumer providers return `"none"`, and demanding more silently excludes them.
- Passkey **recovery** is the hard part, not registration. A user who loses their provider account loses every passkey in it. Ship a second factor path before you ship passkey-only accounts.
- A user can also sign in on one device with a passkey from another, by scanning a QR code while the two are near each other (checked over Bluetooth). It is slower. Keep that path reachable.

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
- Query the Digital Asset Links API for your domain and the `get_login_creds` relation and confirm that the Play App Signing fingerprint is listed, and that no debug key is. Do this in CI, not by hand.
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

The third option on the sheet is an identity provider that most Android users already have an account with.

### 1 · In one line
The phone already has a Google account on it, so ask Google for a signed statement of who the user is, and let your **server** check that statement before it signs anybody in.

### 2 · The problem it solves
Asha taps "Sign in with Google", picks her account, and is in. No password, no confirmation email. Behind that tap your app receives an ID token, the signed identity statement from step 5, this time from Google.

The older `GoogleSignInClient` mixed up two different things: proving who the user is, and obtaining authorization to call Google APIs on their behalf. Apps that only wanted a login ended up requesting scopes, showing a consent screen listing permissions they never used, and handling `Task<GoogleSignInAccount>` plus `onActivityResult`. It also lived in its own UI, disconnected from the password and passkey flows on the same screen.

Splitting the two — Credential Manager for *authentication*, a separate authorization client for *API scopes* — makes the common case (just log me in) cheap and the rare case (read their Drive) explicit.

### 3 · Example
There are two requests, one for the quiet attempt when the app starts and one for a tap on the button. **Compiled** with Credential Manager 1.6.0 and `googleid` 1.2.1; not run on a device.

```kotlin
suspend fun signInWithGoogle(
    activity: Activity,
    credentialManager: CredentialManager,
    api: AuthApi,
    webClientId: String,          // the WEB client id, not the Android one
    userTappedButton: Boolean,
): SignInResult {
    val nonce = api.freshNonce()  // made by the server, used once

    val option: CredentialOption = if (userTappedButton) {
        // Works even if the user has no Google account on the phone yet, or must sign in again.
        GetSignInWithGoogleOption.Builder(webClientId).setNonce(nonce).build()
    } else {
        GetGoogleIdOption.Builder()
            .setServerClientId(webClientId)
            .setFilterByAuthorizedAccounts(true)   // only accounts that used this app before
            .setAutoSelectEnabled(true)            // one match: no sheet at all
            .setNonce(nonce)
            .build()
    }

    val credential = try {
        credentialManager.getCredential(
            context = MutableContextWrapper(activity),
            request = GetCredentialRequest(listOf(option)),
        ).credential
    } catch (e: NoCredentialException) {
        return SignInResult.NoCredential           // show the button
    } catch (e: GetCredentialCancellationException) {
        return SignInResult.Cancelled
    } catch (e: GetCredentialException) {
        return SignInResult.Error(e.type)
    }

    if (credential !is CustomCredential ||
        credential.type != GoogleIdTokenCredential.TYPE_GOOGLE_ID_TOKEN_CREDENTIAL
    ) return SignInResult.Unknown

    val idToken = try {
        GoogleIdTokenCredential.createFrom(credential.data).idToken
    } catch (e: GoogleIdTokenParsingException) {
        return SignInResult.Error("google_id_token_parse")
    }

    // The app does not look inside the token. It only passes it on.
    return api.exchangeGoogleIdToken(idToken)
}
```

Google calls it a `CustomCredential` because `androidx.credentials` itself knows nothing about Google. The option and the token classes come from a separate library, `com.google.android.libraries.identity.googleid:googleid`.

Server side, in pseudocode that maps to any JWT library:

```kotlin
// Backend. This is the step that actually authenticates the user.
fun verifyGoogleIdToken(idToken: String, expectedNonce: String): GoogleIdentity {
    val jws = jwtParser
        .keyLocator(googleJwksCache)                 // by `kid`; refresh on unknown kid
        .allowedAlgorithms("RS256")                  // never read `alg` from the token
        .requireIssuerIn("https://accounts.google.com", "accounts.google.com")   // Google uses both
        .requireAudience(WEB_CLIENT_ID)              // NOT the Android client id
        .clockSkewSeconds(60)
        .parseSignedClaims(idToken)

    require(jws.payload.nonce == expectedNonce) { "nonce mismatch — possible replay" }
    // The account is found by `sub`. The email is contact data and can change.
    return GoogleIdentity(sub = jws.payload.sub, email = jws.payload.email)
}
```

### 4 · Why it was designed this way
Signing in with Google was made to look and work like the other two ways:

| Constraint | Consequence |
|---|---|
| Sign-in must sit alongside passwords and passkeys | Google becomes one option in the same `GetCredentialRequest`, returned as a `CustomCredential` |
| The bottom sheet is dismissible and can be empty | ✅ Docs recommend implementing **both** the bottom sheet **and** a persistent "Sign in with Google" button |
| Accounts needing re-auth are excluded from the sheet | The button is the only way those users get back in |
| No Google account on the device at all | The sheet does not appear; the button lets the user add one |
| The client cannot be trusted | The ID token is a JWT for your **server** to verify, not a session |

### 5 · 🏗️ How it works internally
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
    App->>CM: request with googleIdOption, serverClientId and nonce
    CM->>GMS: enumerate eligible Google accounts
    GMS-->>CM: bottom sheet, user picks an account
    CM-->>App: CustomCredential holding a Google ID token
    App->>Backend: POST the ID token
    Backend->>Google: fetch/cached JWKS by kid
    Backend->>Backend: verify signature, iss, aud is WEB client id, exp, nonce
    Backend-->>App: app session tokens
```

The two configuration knobs that decide the UX:

| Knob | `true` | `false` |
|---|---|---|
| Filter by authorized accounts | Only accounts that already authorised your app → instant re-sign-in; throws `NoCredentialException` if none | All Google accounts on the device → correct for an explicit button and for first-time sign-up |
| Auto-select | Skips the sheet entirely when exactly one eligible account exists | Always shows the chooser |

The idiomatic sequence: on cold start try filtered + auto-select for a silent return-user path; on `NoCredentialException`, fall back to the explicit button which requests unfiltered.

**Signing-key registration** is where release builds break. Google binds an Android client to the package name and the **SHA-1** fingerprint of the certificate that the installed app is signed with. (Passkeys and App Links use the SHA-256 of the same certificate.) Three kinds of certificate are involved:

| Key | Where it comes from | Symptom if unregistered |
|---|---|---|
| Debug key | `~/.android/debug.keystore` | Sign-in fails only on developer machines |
| Upload key | Your CI keystore | Fails only in a release build that you install yourself, without Play |
| Play App Signing key; a new app has three (two for Android 17, one for older phones) | Generated and held by Google Play, separately for each app | "Works in debug, fails from the Store", on test tracks too: the installed app is signed by a key you never registered |

### 6 · ⚠️ Caveats & gotchas
- 🔴 The legacy Google Sign-In SDK (`GoogleSignInClient`/`GoogleSignInOptions`) is deprecated and superseded by Credential Manager; Google published a dedicated migration guide and its own legacy documentation is now filed under `identity/legacy`. Smart Lock for Passwords and One Tap are likewise 🔵 superseded. Migrate rather than pinning an old Play services version.
- Register the SHA-1 of every certificate that installs of your app really have: always every Play App Signing one, copied from the Play Console and not from your keystore; the debug one in a separate development project; the upload one only if you install such builds. (Firebase also asks for SHA-256 for some of its features.)
- The `aud` your backend expects is normally the **web** client ID. Using the Android client ID here is the most common backend-rejection cause.
- Authentication ≠ authorization. An ID token does not let you call Drive or Gmail. Requesting API scopes is a separate authorization flow, and mixing them into sign-in resurrects exactly the UX problem the split was meant to fix.
- Brand verification affects what users see on the consent screen; unverified apps show a generic name. ✅ Documented as a prerequisite.
- `email` is not a stable key. Users change it, and an address can pass to another person. Find your account record by `sub`. Never attach a Google sign-in to an existing account only because the email matches: first have the user prove that they own the existing account, or someone who once registered your user's address elsewhere can walk in.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "The device returned a token, so the user is authenticated." | The device returned bytes. Authentication happens when your server verifies the signature and claims. |
| "The Android client ID is the audience." | For a backend-verified flow it is the web/server client ID. |
| "Google Sign-In gives me access to their Google data." | It gives identity. API access is a separate authorization grant with its own consent. |
| "It broke in production, so Play Integrity or SafetyNet is blocking us." | Almost always an unregistered Play App Signing fingerprint. Check that first; neither is part of this path, and SafetyNet Attestation no longer exists. |
| "`filterByAuthorizedAccounts(false)` is a security downgrade." | It is a UX choice — it shows all device accounts so new users can sign up. Verification on the server is identical. |
| "Auto-select is a nice default." | It silently signs in without a chooser. Correct for return-user cold start; confusing when the user deliberately tapped a button. |

### 8 · ✅❌ Pros & cons
| Dimension | ✅ Pros | ❌ Cons |
|---|---|---|
| Conversion | Near-zero-friction sign-up; no email verification round trip | Users without a Google account are excluded from that path |
| Reach | Old Android versions are covered through Play services | Nothing on phones without Google Play services |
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
- Compare the SHA-1 of the app signing key in the Play Console with every fingerprint registered in the Google Cloud or Firebase console. Automate the comparison.
- Install the build from the **internal test track**, which Google signs with the app signing key. A release APK from your own computer has another signature. So has a build from *internal app sharing*: Google re-signs those with [a separate key made for that purpose](https://support.google.com/googleplay/android-developer/answer/9844679), so sign-in can fail there although production is fine.
- Log the credential type string returned for the federated option so a provider-side rename shows up as a metric, not a crash.

### 11 · 📚 References
- Sign in with Google on Android: <https://developer.android.com/identity/sign-in/credential-manager-siwg>
- Migrating from legacy Google Sign-In: <https://developer.android.com/identity/sign-in/legacy-gsi-migration>
- Legacy Google Sign-In documentation (now archived under `identity/legacy`): <https://developer.android.com/identity/legacy/gsi>
- Android Credential Manager (Google identity docs): <https://developers.google.com/identity/android-credential-manager>
- Verifying a Google ID token server-side: <https://developers.google.com/identity/gsi/web/guides/verify-google-id-token>
- Announcement of the legacy-API replacement: <https://android-developers.googleblog.com/2024/09/streamlining-android-authentication-credential-manager-replaces-legacy-apis.html>

---

## BiometricPrompt

A fingerprint is often taken for a way to sign in. It is not; the server never hears of it. It confirms something on the phone, which is useful in its own right.

### 1 · In one line
The system's fingerprint or face dialog confirms that the owner of the phone is present. It protects something only if a successful check is what unlocks a key. A dialog followed by `if (success)` can be skipped by anyone who controls your process.

### 2 · The problem it solves
Shelf adds gift cards, and buying one with a saved card should need a fingerprint. The obvious code is this:

```kotlin
override fun onAuthenticationSucceeded(result: AuthenticationResult) {
    buyGiftCard()          // 🟠 nothing connects the fingerprint to this call
}
```

For an honest user it works. But the fingerprint check happened in another process, and all that arrived here is a function call. Somebody who can run code in your process, on a rooted phone or in a modified copy of the app, simply calls `buyGiftCard()`.

The way out is to make the fingerprint *do* something that cannot be faked: unlock a key in the Keystore, which then signs the purchase or decrypts a token. Without the fingerprint there is no signature, whatever the app's code says.

Android had a fingerprint API from version 6 (`FingerprintManager`), but every app drew its own dialog, and face recognition did not fit it. `BiometricPrompt` gives one system dialog for all of them and sorts them by strength.

### 3 · Example
The key, the recovery path and the prompt. **Compiled** with `androidx.biometric` 1.4.0; not run on a device. Encryption is AES-GCM, as in [Token storage](#token-storage).

```kotlin
private const val KEY_ALIAS = "session.refresh.wrapper"

/** Made once, when the user turns the feature on. */
fun createBiometricKey() {
    val purposes = KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
    val spec = KeyGenParameterSpec.Builder(KEY_ALIAS, purposes)
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setKeySize(256)
        .setUserAuthenticationRequired(true)
        .apply {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
                // 0 seconds: ask for EVERY use, and accept strong biometrics only.
                setUserAuthenticationParameters(0, KeyProperties.AUTH_BIOMETRIC_STRONG)
            }
        }
        .apply {
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
                // The default, written out because the recovery path depends on it.
                setInvalidatedByBiometricEnrollment(true)
            }
        }
        .build()

    KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        .apply { init(spec) }
        .generateKey()
}
```

Encrypting with this key also needs a fingerprint, so turning the feature on shows the prompt once. Store the cipher's `iv` next to the encrypted token.

The part that is most often missing is what happens when the key is gone:

```kotlin
sealed interface CipherPrep {
    data class Ready(val crypto: BiometricPrompt.CryptoObject) : CipherPrep
    /** The key no longer exists, so what it encrypted cannot be read by anyone. */
    data object KeyLost : CipherPrep
}

fun prepareDecrypt(iv: ByteArray): CipherPrep {
    val keyStore = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
    return try {
        val key = keyStore.getKey(KEY_ALIAS, null) as? SecretKey ?: return CipherPrep.KeyLost
        val cipher = Cipher.getInstance("AES/GCM/NoPadding")
        // Fails HERE, before any prompt, if a new fingerprint was added.
        cipher.init(Cipher.DECRYPT_MODE, key, GCMParameterSpec(128, iv))
        CipherPrep.Ready(BiometricPrompt.CryptoObject(cipher))
    } catch (e: KeyPermanentlyInvalidatedException) {
        keyStore.deleteEntry(KEY_ALIAS)
        CipherPrep.KeyLost
    } catch (e: UnrecoverableKeyException) {
        keyStore.deleteEntry(KEY_ALIAS)
        CipherPrep.KeyLost
    }
}
```

On `KeyLost`, delete the encrypted token too, explain that the phone's security settings changed, and ask the user to sign in again.

The prompt itself, after asking whether it can work at all. The small functions such as `promptEnrolment` are your own screens:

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

### 4 · Why it was designed this way
The OS owns the sensor, the matching, and the dialog. Your app receives a boolean-ish callback or an unlocked crypto object — never a template, never a raw sample. The constraints:

| Constraint | Design consequence |
|---|---|
| Fingerprint and face data must never leave the secure area (TEE) | Apps get a result, not data |
| Modalities differ enormously in strength | `BIOMETRIC_STRONG` (Class 3, hard to fool), `BIOMETRIC_WEAK` (Class 2) and `DEVICE_CREDENTIAL` (PIN, pattern or password), combined with `or` |
| A success callback is only as trustworthy as the process | `CryptoObject` moves the enforcement into KeyMint, the part of the secure hardware that uses the Keystore's keys |
| Somebody who knows the PIN could add a finger and then open the app | `setInvalidatedByBiometricEnrollment(true)`, the default, makes a biometric-only key useless when a new finger or face is added |
| Old devices can't combine all authenticators | ✅ `DEVICE_CREDENTIAL` alone and `BIOMETRIC_STRONG or DEVICE_CREDENTIAL` are unsupported on API ≤29 |

### 5 · 🏗️ How it works internally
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

**Validity duration.** ✅ `setUserAuthenticationParameters(validityDurationSeconds, allowedAuthenticators)` (API 30+) replaced the older `setUserAuthenticationValidityDurationSeconds(int)`. A duration of `0` means that every single use needs a fresh check, given through a `CryptoObject`. A positive duration opens a time window in which the key can be used without asking again. On API 29 and lower, a key made with `setUserAuthenticationRequired(true)` and no duration already asks every time, for biometrics only.

**Invalidation.** With `setInvalidatedByBiometricEnrollment(true)` (the default, API 24+), adding a new finger or face makes the key unusable for good. This applies to a key like the one above, which accepts only biometrics and asks for every use. A key that also accepts the PIN, or that has a time window, survives a new finger, but not the removal of the screen lock. Critically, the failure surfaces at **`Cipher.init()`** as `KeyPermanentlyInvalidatedException` — *before* the prompt is shown — not in the authentication callback. Code that only handles callback errors will crash instead of recovering.

### 6 · ⚠️ Caveats & gotchas
- `androidx.biometric` 1.4 also offers `registerForAuthenticationResult` and, in `biometric-compose`, `rememberAuthenticationLauncher`. They deliver the result the way activity results are delivered, so a rotation during the prompt is handled for you. Prefer them in new screens.
- `DEVICE_CREDENTIAL` alone, and `BIOMETRIC_STRONG or DEVICE_CREDENTIAL`, are **not supported on Android 10 (API 29) and lower**. Use `KeyguardManager.isDeviceSecure()` to check for a PIN/pattern/password there.
- `setNegativeButtonText` must not be set when `DEVICE_CREDENTIAL` is among the allowed authenticators — the system supplies that button. Setting both throws.
- Use `result.cryptoObject.cipher`, not the `Cipher` you constructed. They are the same object in practice, but the contract is that the result carries the unlocked one.
- `onAuthenticationFailed()` is a *non-match*, not an error. The prompt stays up. Treating it as terminal produces a dialog that closes on the first imperfect finger placement.
- `ERROR_LOCKOUT` (temporary, ~30 s) and `ERROR_LOCKOUT_PERMANENT` (until device-credential auth) need different UX. Both are common on real devices; neither is a crash.
- `ERROR_HW_UNAVAILABLE` is frequently transient — another app holding the sensor, or a device just resumed. Retry or fall back; do not disable the feature permanently.
- On a foldable, unfolding recreates the Activity mid-prompt. Pass the result to the ViewModel at once, and create the prompt again in the new Activity.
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

## Logout and revocation

Everything so far created something on the phone or the server. Signing out has to find all of it again.

### 1 · In one line
Signing out means that nothing on this phone can act for the account or show its data any more, and that the server knows. It has to finish without a network, and doing it twice must do no harm.

### 2 · The problem it solves
Asha lends her tablet to her nephew and signs out first. The sign-in screen appears. Ten minutes later a notification says "Asha, your loan of *Living with Chronic Pain* ends tomorrow", and the widget on the home screen still shows her reading list. The app had deleted the token file and nothing else.

Sign-out is usually written as one line in the class that happened to have the button, while the account's data has meanwhile spread to eight places.

### 3 · Example
```kotlin
class LogoutUseCase @Inject constructor(
    private val sessions: AccountSessionStore,
    private val accessTokens: InMemoryAccessTokens,
    private val revokeApi: RevokeApi,
    private val pushApi: PushApi,                    // your server's list "account -> phone"
    private val workManager: WorkManager,
    private val notificationManager: NotificationManagerCompat,
    private val credentialManager: CredentialManager,
    private val accountCaches: Set<@JvmSuppressWildcards AccountScopedCache>,
    private val sessionState: MutableStateFlow<AuthState>
) {
    /** Idempotent: safe to call on an already-signed-out account. */
    suspend operator fun invoke(accountId: String, reason: SignOutReason) {
        // 1. Best-effort calls to the server, while we still have a token to make them with.
        //    First: no more push messages for this account on this phone.
        //    Then revocation, which must read the token BEFORE it is wiped.
        //    A failure here is logged, never fatal — the server can still expire it.
        //    A short limit: the user is waiting, and the network may be gone.
        try {
            withTimeoutOrNull(3_000) { pushApi.removeThisPhone(accountId) }
        } catch (e: CancellationException) {
            throw e
        } catch (e: Exception) {
            Log.w(TAG, "push address not removed; the server replaces it at the next sign-in", e)
        }
        try {
            sessions.refreshToken(accountId)?.let { token ->
                withTimeoutOrNull(3_000) { revokeApi.revoke(token) }
            }
        } catch (e: CancellationException) {
            throw e
        } catch (e: Exception) {            // no network, or the server answered with an error
            Log.w(TAG, "revoke failed; continuing with local logout", e)
        }

        // 2. Wipe durable + in-memory credentials. Everything after this is cleanup.
        sessions.clearAccount(accountId)
        accessTokens.clear(accountId)

        // 3. Cancel account-scoped background work. By tag, not unique name: unique-name
        //    cancellation misses duplicates enqueued by earlier app versions.
        //    await() waits until the cancelling is recorded. A job that is already running may go on
        //    for a while, so jobs must also check the login before they write anything.
        try {
            workManager.cancelAllWorkByTag("account:$accountId").await()
        } catch (e: CancellationException) {
            throw e
        } catch (e: Exception) {
            Log.w(TAG, "background work not cancelled; continuing with local logout", e)
        }

        // 4. Remove notifications that could reveal the previous account's data.
        accountNotificationIds(accountId).forEach(notificationManager::cancel)

        // 5. Tell credential providers to drop the active session, so the next sign-in
        //    offers the full set of credentials instead of fast-pathing this account.
        //    The second request removes the key that would sign this account in on a new phone.
        //    Two separate attempts, so that a failure of one does not skip the other.
        for (request in listOf(
            ClearCredentialStateRequest(),
            ClearCredentialStateRequest(ClearCredentialStateRequest.TYPE_CLEAR_RESTORE_CREDENTIAL),
        )) {
            try {
                credentialManager.clearCredentialState(request)
            } catch (e: ClearCredentialException) {
                Log.w(TAG, "credential provider did not clear its state", e)
            }
        }

        // 6. WebView state, only if this app showed web pages while signed in. This clears it
        //    for the WHOLE app; with several accounts, give each its own WebView profile instead.
        withContext(Dispatchers.Main) {
            suspendCancellableCoroutine { done ->
                CookieManager.getInstance().removeAllCookies { done.resume(Unit) }
            }
            CookieManager.getInstance().flush()
            WebStorage.getInstance().deleteAllData()
        }

        // 7. Evict account-scoped caches. Each cache registers itself; a new cache added
        //    later is wiped automatically instead of being forgotten in this method.
        //    One that fails must not keep the others, or the sign-out itself, from finishing.
        for (cache in accountCaches) {
            try {
                cache.evict(accountId)
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                Log.e(TAG, "a cache was not cleared: ${cache::class.simpleName}", e)
            }
        }

        // 8. Only now is the state consistent enough to publish.
        sessionState.value = AuthState.SignedOut(reason)
    }

    private companion object { const val TAG = "Logout" }
}

/** Implemented by every account-scoped cache. Membership is enforced by DI, not by memory. */
interface AccountScopedCache { suspend fun evict(accountId: String) }

/** All logins on this phone. The per-login SessionStore of "Token refresh" is a view of one of them. */
interface AccountSessionStore {
    suspend fun refreshToken(accountId: String): String?
    suspend fun clearAccount(accountId: String)
}
```

Start this from a scope that outlives the screen, such as an application-wide one. If it ran in the scope of the settings screen, leaving that screen would stop it half-way.

`Set<AccountScopedCache>` is filled by dependency injection: each cache registers itself ([multibindings](10-dependency-injection.md)). A use case that names every cache is out of date as soon as somebody adds a ninth. This one is not.

### 4 · Why it was designed this way
There is no platform-level "log the user out" primitive, because Android has no concept of your account model. Each subsystem you used has its own teardown, and the design consequence is that **logout is an orchestration**, which means it needs an owner (a use case), an order, and idempotence.

The ordering constraints are real:

| Step | Must come | Why |
|---|---|---|
| Remove the push address from the account | First, best-effort | The server accepts it only from a signed-in user |
| Server revoke | Next, best-effort | Needs the token you are about to delete |
| Local token wipe | After revoke, unconditionally | Must happen even if revoke fails |
| Cancel background work | Right after the wipe | A job that is still running may finish a refresh. `replaceTokens` in [Token refresh](#token-refresh) refuses to save it, because the stored token is gone |
| Clear credential-provider state | Any time after the wipe | Otherwise providers keep fast-pathing the account |
| Emit signed-out | Last | The UI must not navigate before state is consistent |

### 5 · 🏗️ How it works internally
```mermaid
sequenceDiagram
    participant UI
    participant Repo as LogoutUseCase
    participant Server
    participant Store as AccountSessionStore
    participant WM as WorkManager
    participant CM as CredentialManager
    participant Web as CookieManager / WebStorage

    UI->>Repo: logout for this account
    Repo->>Server: remove this phone's push address from the account
    Repo->>Server: POST /oauth2/revoke with refresh_token
    Server-->>Repo: 200 or a timeout, continue either way
    Repo->>Store: clear the account in one write
    Repo->>WM: cancel work tagged with the account
    Repo->>CM: clearCredentialState
    Repo->>Web: remove cookies and web storage
    Repo->>Repo: clear access token and account caches
    Repo-->>UI: SessionState.SignedOut
    UI->>UI: navigate to sign-in, clearing the back stack
```

**Server-side revocation** is RFC 7009: `POST` to the revocation endpoint with `token` and an optional `token_type_hint`. Revoke the **refresh** token — on most authorization servers that invalidates the whole issued family, whereas revoking an access token leaves the refresh token alive. Under rotation, the currently-valid refresh token is the last one issued, which is why the store must be read before it is cleared.

Note that revocation is not required to be synchronous with local logout. RFC 7009 also specifies that the server should return `200` for tokens it does not recognise, which conveniently makes retrying safe.

**WebView state.** ✅ `CookieManager` and `WebStorage` are framework classes with process-wide state. `CookieManager.getInstance().removeAllCookies(callback)` clears cookies and `flush()` forces them to disk; `WebStorage.getInstance().deleteAllData()` removes localStorage/IndexedDB. Both are only relevant if your app actually hosted web content — a pure Custom Tabs flow uses the *browser's* cookie jar, in another process, which you neither can nor should clear.

**Credential-provider state.** ✅ `CredentialManager.clearCredentialState` exists precisely for this moment: it tells providers to drop the active credential session so the next sign-in shows all options rather than instantly re-offering the account the user just left.

### 6 · ⚠️ Caveats & gotchas
- Call `CookieManager` on the main thread. `removeAllCookies` reports back on the calling thread's message queue, and a background thread usually has none.
- `cancelAllWorkByTag` and not `cancelUniqueWork`: unique-name cancellation misses work enqueued under a name your current version no longer uses.
- Push messages follow the phone, not the person. Firebase Cloud Messaging (FCM) delivers to a **Firebase installation ID**, which stands for this installation of the app. (Older code uses a **registration token** and `onNewToken`; those client functions are deprecated but still work.) So at sign-out, remove the pair "Asha → this installation" on your server, and unsubscribe from topics that belong to the account.
- That removal cannot be sent without a network. Let the server keep one user per address, or an explicit list if your app allows several accounts at once, so that the next sign-in replaces Asha. Put the account id in the message's `data`, and let the app ignore a message for somebody who is not signed in. Use data messages for private content: a message with a `notification` part can be shown without your code running.
- `FirebaseMessaging.getInstance().unregister()` stops delivery to the whole installation, so call it only when the **last** account signs out. With automatic registration on, which is the default, the app registers again at its next start. See [20 · Firebase & Play Services](20-firebase-and-play-services.md).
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
- An instrumentation test that signs in, signs out, then asserts: the session store reads back as empty, `WorkManager.getWorkInfosByTag` returns only finished work (`state.isFinished`), no notifications posted, and a subsequent API call gets 401 with no refresh attempt.
- `adb shell dumpsys jobscheduler | Select-String <package>` after logout — surviving jobs are visible there.
- Do not judge by the size of the session file. An empty session is encrypted too, so the file still has some bytes.
- Server-side: assert the revocation endpoint saw the request and that the token family is marked revoked. Client-side success is not evidence.
- Add a debug-only "assert signed out" action that walks every `AccountScopedCache` and fails loudly if any still holds data.

### 11 · 📚 References
- OAuth 2.0 Token Revocation (RFC 7009): <https://datatracker.ietf.org/doc/html/rfc7009>
- `CredentialManager.clearCredentialState`: <https://developer.android.com/reference/androidx/credentials/CredentialManager>
- `CookieManager`: <https://developer.android.com/reference/android/webkit/CookieManager>
- `WebStorage`: <https://developer.android.com/reference/android/webkit/WebStorage>
- `WorkManager`: <https://developer.android.com/reference/androidx/work/WorkManager>

---

## Account recovery

Sign-out is leaving on purpose. This is about being locked out.

### 1 · In one line
Recovery is a second way to sign in, used when the first is lost. Your account is only as safe as the weaker of the two.

### 2 · The problem it solves
Asha's phone is at the bottom of the river. With it went her passkey (unless it was synced), her signed-in session, the app that made her six-digit codes, and possibly her SIM card. She buys a new phone and opens Shelf. What can she still prove?

There are two different situations here, and they need different answers.

**She has a new phone and still controls her Google account and her password manager.** This is ordinary. Her saved password or synced passkey comes back with the password manager. Android can even bring the *session* back without a screen, as shown below.

**She has lost everything that proved who she was.** Now somebody claims to be Asha, and so might a thief. Whatever you accept from her, you accept from the thief too.

### 3 · Example

**A new phone: Restore Credentials.** Right after sign-in, the app asks Android to make a *restore key*. It is a key pair like a passkey, but the user never sees it. It is carried to the next phone when she copies her data during setup, or from an encrypted cloud backup. On the new phone, the app asks for it and signs a challenge from your server. **Compiled** with Credential Manager 1.6.0; not run on a device.

```kotlin
/** After every successful sign-in. Send the result to the server, which stores the public key. */
suspend fun createRestoreKey(activity: Activity, cm: CredentialManager, optionsJson: String): String {
    val request = CreateRestoreCredentialRequest(optionsJson, isCloudBackupEnabled = true)
    val response = cm.createCredential(activity, request) as CreateRestoreCredentialResponse
    return response.responseJson
}

/** First start on a new phone, when there is no session. Null means: show normal sign-in. */
suspend fun useRestoreKey(activity: Activity, cm: CredentialManager, optionsJson: String): String? {
    val request = GetCredentialRequest(listOf(GetRestoreCredentialOption(optionsJson)))
    return try {
        (cm.getCredential(activity, request).credential as? RestoreCredential)?.authenticationResponseJson
    } catch (e: GetCredentialException) {
        null
    }
}
```

The JSON is the same kind that passkeys use, so a server that supports passkeys needs little more. With `isCloudBackupEnabled = true` the call throws `E2eeUnavailableException` when the phone has no encrypted backup; try again with `false`, which still allows a direct copy from phone to phone. There is one restore key per app on a phone. It works on phones and tablets with Android 9 or later and Google Play services, and does not survive uninstalling the app. Delete it on sign-out, as the logout code above does. Otherwise a signed-out account signs itself in on the next phone.

**A forgotten password: the emailed link.** The messages look harmless:

```http
POST /password-reset          {"email": "asha@example.com"}
→ 202 Accepted                "If this address has an account, we have sent a message."

GET  /reset?token=u7Wq…       (she opens the link)
POST /password-reset/confirm  {"token": "u7Wq…", "newPassword": "…"}
```

Each detail on the server is there for a reason. This part is ordinary Kotlin:

```kotlin
class PasswordResets(private val db: ResetTable, private val mail: Mail, private val clock: Clock) {

    // Run this from a queue. The web request only puts the address into the queue and answers 202,
    // for known and unknown addresses alike. Done directly, the extra work for a known address
    // would make the answer slower and give it away. Limit how often one address or network may ask.
    fun request(email: String) {
        val user = db.findUser(email)
        if (user != null) {
            val token = ByteArray(32).also { SecureRandom().nextBytes(it) }
                .let { Base64.getUrlEncoder().withoutPadding().encodeToString(it) }
            // Only the hash is stored: someone who reads this table cannot build the link.
            db.replaceToken(user.id, sha256(token), expiresAt = clock.instant().plusSeconds(15 * 60))
            mail.sendResetLink(email, token)
        }
        // No "unknown address" error: nobody may test which addresses exist.
    }

    fun confirm(token: String, newPassword: String): Boolean {
        // takeToken deletes the row while reading it, so a link works once.
        val row = db.takeToken(sha256(token)) ?: return false
        if (clock.instant() >= row.expiresAt) return false
        db.setPassword(row.userId, slowHash(newPassword))
        db.revokeAllSessions(row.userId)          // whoever was inside is out
        mail.sendPasswordChangedNotice(row.userId)
        return true
    }
}
```

`sha256` is enough for the token because it is 32 random bytes and cannot be guessed. A password can be guessed, so it needs the slow hash from step 1.

### 4 · Why it was designed this way
A strong lock and a weak side door give you a weak building. If Asha signs in with a passkey but anyone with access to her mailbox can add a new one, her account is protected by her mailbox. That may be acceptable for a reading app. For a bank it is not.

So decide the strength of recovery first, from the harm a thief could do, and then choose the methods:

| Method | What it really proves | Weakness | Fits |
|---|---|---|---|
| A second passkey (another device, a security key) | Possession of another strong factor | The user has to set it up beforehand | Every app that offers passkeys |
| Printed recovery codes, each valid once | Possession of a paper made while signed in | Lost, or kept as a screenshot in the photo backup | Accounts with a second factor |
| Link to email | Control of the mailbox today | The mailbox may be the thing that was stolen | Low and medium risk |
| Code by SMS | Control of the phone number today | A thief can talk the operator into moving the number (**SIM swap**); numbers are reassigned | Low risk, or together with something else |
| Another person or an identity document | A human judgement | Slow, costly, and staff can be deceived | High value accounts |
| "Mother's maiden name" | Almost nothing | Findable online | Nothing |

### 5 · 🏗️ How it works internally
Good recovery uses **time and noise** as well as proof. A thief needs to be quick and unnoticed. The owner does not.

```mermaid
flowchart TD
  A["Someone asks to recover the account"] --> B["Tell every known address and signed-in device"]
  B --> C{"Which proof can they give?"}
  C -->|"second passkey or recovery code"| D["Sign in, ask to add a new passkey"]
  C -->|"only email or SMS"| E["Restricted session"]
  E --> F["No payouts, no change of email for 72 hours"]
  F --> G{"Did the owner object?"}
  G -->|"yes"| H["Cancel, close all sessions"]
  G -->|"no"| D
```

After recovery the server closes all other sessions, cancels the refresh tokens, and shows the user which passkeys and devices are on the account, so that she can remove the lost phone.

The same care applies to **changing** a credential. Replacing the email address, removing a passkey and adding a phone number are each a way to take over an account from a phone left unlocked on a table. Ask for a fresh proof first ([step-up](#enterprise-and-advanced-auth)), and send a notice to the *old* address.

### 6 · ⚠️ Caveats & gotchas
- Ask for a second method while the user is happily signed in. On the day it is needed it is too late.
- A reset link that appears in a log, an analytics event or the address sent to another site (the `Referer` header) is a password in the open. Keep the page free of other people's scripts, and exchange the token for a session at once.
- Build the link from a fixed address in the server's configuration. A server that takes the domain from the request's `Host` header can be made to mail Asha a genuine token inside a link to the attacker's site.
- Check the new password against your rules *before* `takeToken`. Otherwise a password that is too short uses up the link.
- Some mail programs open links in advance to check them. If merely opening the link used it up, honest users would find it spent. Use it up when the form is submitted.
- Do not let support staff turn off a second factor because the caller is upset. Give them a procedure with a delay, and record who did it.
- Closing an account is part of the same subject. Google Play requires apps in which users can create an account to let them [ask for its deletion](https://support.google.com/googleplay/android-developer/answer/13327111) both in the app and on the web.

### 7 · 🧠 Misconceptions
| Myth | Reality |
|---|---|
| "With passkeys nobody needs recovery." | People lose the account that syncs them, change platforms, or used a single security key. |
| "Two methods make an account twice as safe." | If *either* one is enough to get in, it is as safe as the weaker. Both are needed together to add safety. |
| "Saying 'no such account' is friendly." | It lets anyone test a list of addresses. Say the same thing in both cases. |
| "The restore key is a backup of the refresh token." | It is a separate key pair. The server can cancel it on its own, and the token itself stays out of backups. |

### 8 · ✅❌ Pros & cons
| Choice | ✅ Gain | ❌ Cost |
|---|---|---|
| Strict recovery | Hard to steal the account | Some real owners are locked out for good |
| Easy recovery | Few support calls | Thieves use it too |
| Delay and notices | The owner can stop a theft | The honest user waits |
| Restore Credentials | No sign-in screen on a new phone | Needs Play services and server work |

### 9 · 🎯 When to use / avoid
| Use | Avoid | Use instead |
|---|---|---|
| Restore Credentials for the normal change of phone | Putting the refresh token in a backup | The restore key |
| Recovery codes when you offer a second factor | A second factor with no way back | Codes shown once, stored as hashes |
| Email link for low-risk accounts | Email alone for money or health data | Email plus a delay, or an identity check |

### 10 · 🔍 How to observe it
- Count recoveries started, finished and cancelled by the owner. A rise in "started" without "finished" can be somebody trying addresses.
- Watch what happens in the hour after a recovery: a new email address and a payout together is the pattern of a theft.
- Practise it yourself with a test account: delete the app's data, pretend the phone is gone, and see whether you can get back in, and what a stranger could do with only your mailbox.

### 11 · 📚 References
- Restore Credentials: <https://developer.android.com/identity/sign-in/restore-credentials>
- NIST SP 800-63B-4, section on account recovery: <https://pages.nist.gov/800-63-4/sp800-63b.html>
- OWASP Forgot Password Cheat Sheet: <https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html>

---

## Other identity mechanisms

The sections above are enough for most apps. From here on, read what you need.

### 1 · In one line
Ready-made sign-in services, codes by SMS, six-digit codes from an app, emailed links and form filling: each solves one narrow problem well.

### 2 · The problem it solves
Not every product wants to run its own sign-in server. A two-person team shipping a social app needs email, Google, Apple and phone sign-in this month, not a token-issuance service. A delivery app in a market where email is uncommon needs phone/OTP. A password-based app that will not migrate to passkeys this quarter still needs its sign-in form to fill in one tap. These mechanisms exist so you do not build each of those from scratch.

### 3 · Example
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
    // replay = 1: a code that arrives before the screen collects is not lost.
    private val received = MutableSharedFlow<String>(replay = 1)
    val codes: SharedFlow<String> = received.asSharedFlow()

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
        ContextCompat.registerReceiver(
            context, receiver,
            IntentFilter(SmsRetriever.SMS_RETRIEVED_ACTION),
            SmsRetriever.SEND_PERMISSION,
            null,
            ContextCompat.RECEIVER_EXPORTED   // the broadcast comes from Play services
        )
        // Times out after ~5 minutes; the SDK stops listening on its own.
        // Ask your server for the SMS only when this Task has succeeded.
        SmsRetriever.getClient(context).startSmsRetriever()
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

`await()` turns a Play services `Task` into a suspending call; it comes from `kotlinx-coroutines-play-services`.

### 4 · Why it was designed this way
Each is a deliberately narrow answer:

- **Firebase Auth** is a hosted identity provider with an Android SDK. It issues OIDC-shaped ID tokens that your backend verifies with the Admin SDK, so you get a token-verification story without operating an IdP. Cross-linked in depth in [20 · Firebase & Play Services](20-firebase-and-play-services.md).
- **SMS Retriever / SMS User Consent** exist because the alternative was `READ_SMS`, a permission that gives an app the user's entire message history to read one six-digit code. ✅ SMS Retriever requires **no SMS permission at all**: it delivers only a message that matches your app's 11-character hash. SMS User Consent is the middle ground — one system prompt, then one message.
- **Magic links** move the credential to the user's existing, already-secured email account. No password to store, phish or leak.
- **Autofill** is a platform service so that credential storage is a user choice (any provider) rather than an app choice.
- **`AccountManager`** predates all of this. It is the AOSP account-and-token store surfaced in Settings → Accounts, designed for sync adapters.
- **Block Store** carries a small secret to a *new device* during setup. For signing in on a new phone, Google now recommends [Restore Credentials](#account-recovery) in its place; Block Store remains for other small secrets and for existing apps.
- **TOTP** (time-based one-time password) is the six-digit code from an authenticator app. It is a second factor that needs no network and no phone number.

### 5 · 🏗️ How it works internally
**Firebase Auth token flow.** `FirebaseUser.getIdToken(forceRefresh)` returns a short-lived (≈1 hour) ID token; the SDK refreshes it transparently. Your backend verifies it with the Firebase Admin SDK — same discipline as [Sign in with Google](#sign-in-with-google): the client's claim that it is signed in means nothing until the server checks the signature. **Custom tokens** invert the direction: your existing backend mints a token that the client exchanges via `signInWithCustomToken`, letting you keep your own user database while using Firebase's client SDKs. **Account linking** attaches a second provider credential to the same UID, which is what stops "I signed in with Google and lost my email account".

**A second factor, and which one.** A second factor helps when the first was stolen, so it must not be stolen in the same way.

| Second factor | Stops a leaked password | Stops a fake sign-in page | Note |
|---|---|---|---|
| Code by SMS or call | Yes | No: the user types it into the fake page, which passes it on | Falls to SIM swap. NIST lists it as a *restricted* method that must be offered together with an alternative |
| TOTP app | Yes | No, for the same reason | Works offline |
| Push message, "Is this you?" | Yes | Partly. People tap Yes to make it stop, so show a number that must be typed | Needs your app on a signed-in phone |
| Passkey or security key | Yes | Yes | Usually replaces the password as well |

TOTP is a small calculation. The server and the phone share a secret, shown once as a QR code. Both divide the current Unix time by 30, and hash the result with the secret:

```text
time 59 s  →  59 / 30 = 1 (whole steps)
HMAC-SHA1("12345678901234567890", 1)  →  shortened to 6 digits  →  287082
```

(**HMAC** is a hash that also takes a secret key.) That is the first test value of [RFC 6238](https://datatracker.ietf.org/doc/html/rfc6238). The server accepts the step before and after, because clocks differ, and must refuse a code that was already used.

**SMS Retriever.** The message must contain your app's 11-character hash string, computed from package name + signing certificate — which means ✅ **the hash differs between debug, upload and Play App Signing keys**, exactly like [SHA fingerprints](#sign-in-with-google), and produces the same "works in debug, silent in production" failure. The flow: start the client, receive the code via a broadcast, extract it, verify server-side.

```mermaid
sequenceDiagram
    participant App
    participant SmsRetriever as SmsRetrieverClient
    participant Backend
    participant Carrier

    App->>SmsRetriever: startSmsRetriever
    App->>Backend: requestOtp with phone
    Backend->>Carrier: send SMS with code and the hash from its own configuration
    Carrier-->>SmsRetriever: message arrives, hash matches
    SmsRetriever-->>App: broadcast with message body
    App->>App: find the six digits
    App->>Backend: verifyOtp with phone and code
    Backend-->>App: session tokens
```

**Autofill.** Two surfaces. Views declare `android:autofillHints`; Compose declares content types through semantics. ✅ Verified for Compose: `Modifier.semantics { contentType = ContentType.Username }`, with `ContentType.NewUsername` / `ContentType.NewPassword` for registration forms, `LocalAutofillManager.current` for the manager, and `commit()` / `cancel()` to tell the framework a save is (or is not) worth offering. Getting `NewPassword` right on a sign-up screen is what makes a password manager offer to *generate and save* rather than fill.

**Block Store.** The calls: `Blockstore.getClient(context)`, `StoreBytesData.Builder().setBytes(...).setKeys(listOf(key))`, `client.storeBytes(request)`, `RetrieveBytesRequest.Builder().setKeys(...)` or `.setRetrieveAll(true)`, `client.retrieveBytes(request)` returning a `blockstoreDataMap`, and `BlockstoreClient.DEFAULT_BYTES_DATA_KEY`. The limits are **16 byte arrays per app, 4 KB each.** Store an opaque restore token, never a refresh token, and always revalidate server-side.

### 6 · ⚠️ Caveats & gotchas
- 🔴 The SMS Retriever app hash is derived from the **signing certificate**. A backend that hard-codes the debug hash sends messages the production app can never receive — and there is no error, just silence.
- 🔴 **The server must not take the hash from the app.** Google's guide forbids putting a hash that the client calculated into the message. Another app could send Asha's number with *its own* hash, and Play services would hand it her code. Keep a short list of permitted hashes on the server.
- **Six digits are only a million possibilities.** The server must let a code live for a few minutes, accept it once, cancel it after about five wrong tries, and limit how many messages one number, address or network can request. Without the last limit, criminals also make your server send thousands of paid messages to numbers they profit from (*SMS pumping*).
- SMS OTP is the weakest common factor: SIM swaps happen, messages can be intercepted in the telephone network, and NIST calls it a restricted method. Acceptable as a *primary* sign-in in markets that demand it; poor as a second factor for high-value accounts.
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
| Restore Credentials to sign in on a new phone | Block Store for refresh tokens | Encrypted DataStore, left out of backups |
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
When a company owns the phone, it chooses the settings, the sign-in provider and sometimes a certificate for the device. And in any app, an important action should ask for a fresh proof. That second idea is called **step-up**.

### 2 · The problem it solves
A hospital gives its nurses 600 phones with Shelf's business edition. Nobody wants 600 people typing a server address. The hospital's device-management system (an **MDM** or **EMM**) should push it, and the app should work at first start.

Consumer sign-in assumes that the user chooses the provider, the account and the device. Enterprise deployments invert all three: IT chooses the identity provider, provisions the device, pushes the server URL and tenant ID, and expects the app to work on first launch without the employee typing configuration. Meanwhile, regulated apps must prove that a *specific* device is authorised — not merely that someone holds a bearer token — and that a fresh human authorised each high-risk action.

### 3 · Example
```kotlin
// --- Managed configuration ---------------------------------------------------------------
class ManagedConfig(private val context: Context) {
    private val restrictions: RestrictionsManager =
        context.getSystemService(Context.RESTRICTIONS_SERVICE) as RestrictionsManager

    fun read(): EnterpriseSettings {
        val b: Bundle = restrictions.applicationRestrictions ?: Bundle.EMPTY   // null: not managed
        return EnterpriseSettings(
            authServerUrl = b.getString(KEY_AUTH_URL),
            tenantId = b.getString(KEY_TENANT),
            // Defaults matter: an unmanaged install has none of these keys.
            requireBiometric = b.getBoolean(KEY_REQUIRE_BIOMETRIC, false)
        )
    }

    /** IT can change policy at any time. Emits the current settings, then every change. */
    fun changes(): Flow<EnterpriseSettings> = callbackFlow {
        val receiver = object : BroadcastReceiver() {
            override fun onReceive(c: Context, i: Intent) { trySend(read()) }
        }
        ContextCompat.registerReceiver(
            context, receiver,
            IntentFilter(Intent.ACTION_APPLICATION_RESTRICTIONS_CHANGED),
            ContextCompat.RECEIVER_NOT_EXPORTED
        )
        try {
            trySend(read())      // after registering, so that no change is missed
            awaitClose()         // waits here until the collector stops
        } finally {
            context.unregisterReceiver(receiver)
        }
    }

    private companion object {
        const val KEY_AUTH_URL = "auth_server_url"
        const val KEY_TENANT = "tenant_id"
        const val KEY_REQUIRE_BIOMETRIC = "require_biometric"
    }
}

// --- Step-up: sign a SERVER-issued challenge, not a local one ----------------------------
// Call it on the main thread. [summary] is what the server will do, for example "Pay £5,000 to R. Sen".
suspend fun stepUp(activity: FragmentActivity, challenge: ByteArray, summary: String): ByteArray? =
    suspendCancellableCoroutine { cont ->
        val signature = Signature.getInstance("SHA256withECDSA").apply {
            // The key was made with setUserAuthenticationRequired(true) and duration 0. initSign
            // works before the prompt; sign() works only after it, for this CryptoObject.
            initSign(keyStorePrivateKey(STEP_UP_KEY_ALIAS))
        }

        val prompt = BiometricPrompt(
            activity,
            ContextCompat.getMainExecutor(activity),
            object : BiometricPrompt.AuthenticationCallback() {
                override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                    val signed = try {
                        result.cryptoObject?.signature?.run { update(challenge); sign() }
                    } catch (e: GeneralSecurityException) {
                        null
                    }
                    cont.resume(signed)
                }
                override fun onAuthenticationError(code: Int, msg: CharSequence) = cont.resume(null)
            }
        )

        prompt.authenticate(
            BiometricPrompt.PromptInfo.Builder()
                .setTitle("Confirm transfer")
                .setSubtitle(summary)          // people must see what they approve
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

To use it, create an `SSLContext` with this key manager and the system's trust managers, and pass its socket factory and the `X509TrustManager` to `OkHttpClient.Builder.sslSocketFactory(factory, trustManager)`. Never pass a trust manager that accepts everything, a common piece of copied code; it turns off the check that HTTPS depends on.

### 4 · Why it was designed this way
Four mechanisms, each against something different. **mTLS** (mutual TLS) means that not only the server but also the phone shows a certificate when the encrypted connection is set up:

| Mechanism | Threat it addresses | Platform surface |
|---|---|---|
| Managed configuration | Employees mistyping server URLs; unsupported settings | `RestrictionsManager` + `app_restrictions.xml` |
| mTLS / certificate auth | Bearer-token theft — a certificate can be hardware-bound | `KeyChain`, `X509KeyManager` |
| App-level PIN | Shared/kiosk devices where the OS lock is shared | Keystore key + `setUserAuthenticationRequired` |
| Step-up auth | A stolen unlocked phone performing a transfer | Re-run `BiometricPrompt`, or a token that states how the user signed in (the claims `acr` and `amr`) |

Managed configuration is a *push* channel rather than a login screen because the whole point is that the employee never configures anything. Certificate auth is stronger than a bearer token for one structural reason: a bearer token is a string that works wherever it is copied, while a private key generated in hardware cannot be copied at all. Step-up exists because session length and operation risk are independent axes — an hour-old session is fine for reading a balance and not fine for moving money.

### 5 · 🏗️ How it works internally
**Managed configuration.** The EMM pushes a bundle; you read it via `RestrictionsManager.getApplicationRestrictions()` and re-read it on `ACTION_APPLICATION_RESTRICTIONS_CHANGED`, since IT can change it at any time. Declare the keys in `res/xml/app_restrictions.xml` so the EMM console can render a form.

**mTLS.** `KeyChain.choosePrivateKeyAlias` shows the system chooser (or, on a managed device, the company's management app grants it silently). You then build an `X509KeyManager` backed by `KeyChain.getPrivateKey` / `getCertificateChain` and hand it to OkHttp's `sslSocketFactory`. Crucially, the private key never leaves the keystore — signing happens inside it.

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

Signing a **server-issued challenge** rather than a local nonce is what turns a UI gate into evidence: the server chose the bytes, so a replayed signature is detectable. The server must also store *what* the challenge was for, here the amount and the account that receives it, accept it once, and carry out exactly that. Otherwise a signature given for £5 could approve £5,000.

### 6 · ⚠️ Caveats & gotchas
- Managed configuration can arrive **after** first launch and can change mid-session. Code that reads it once in `Application.onCreate` will serve a stale tenant ID for the life of the process.
- `KeyChain` calls are blocking and must not run on the main thread.
- A client certificate has an expiry. Renewal is an operations problem you must design for, and expired-certificate failures present as generic TLS handshake errors that are hard to diagnose from a crash report.
- An app-level PIN that is merely compared in Kotlin is theatre. Encrypt the data so that a wrong PIN yields no plaintext, and let the Keystore take part: a key derived from the PIN *alone* is not enough, because a four-digit PIN has 10,000 values and a program tries them all on a copied file. Mix the PIN with the result of a Keystore key (an HMAC, for example), so that guessing is possible only on this phone, and slow down after wrong attempts.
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

Most of this chapter's bugs need an expired token, a bad network or a release build to show themselves. Tests can arrange the first two.

### 1 · In one line
Run the refresh logic against a small fake server on your computer, with several requests at once. Put biometrics and the sign-in sheet behind interfaces, and check the real ones by hand from a short list.

### 2 · The problem it solves
Auth bugs are the hardest to catch by hand because they are timing-dependent, expiry-dependent and device-dependent. The stampede only appears with concurrent requests near expiry; the sign-out loop only appears when the network is flaky; the release-signing failure only appears in a release build on Play. None of those are reachable by tapping through a debug build, so without tests they ship.

### 3 · Example
This ran on a desktop JVM with OkHttp 5.5.1 and its `mockwebserver3` artifact. `FakeStore` is a `SessionStore` from [Token refresh](#token-refresh) that keeps its values in fields; its `endSession` sets `signedOut`.

```kotlin
/** Behaves like a strict server: a refresh token works once, and reuse kills the family. */
class FakeTokenEndpoint : RefreshApi {
    val calls = AtomicInteger()
    var offline = false
    private var valid: String? = "R1"
    private var number = 1

    override suspend fun refresh(refreshToken: String): RefreshResult {
        calls.incrementAndGet()
        delay(100)                                             // long enough to overlap
        if (offline) return RefreshResult.Transient(IOException("no network"))
        return synchronized(this) {
            if (refreshToken != valid) {
                valid = null
                RefreshResult.InvalidGrant
            } else {
                number++
                valid = "R$number"
                RefreshResult.Success("T$number", "R$number")
            }
        }
    }
}

class TokenRefreshTest {
    private val server = MockWebServer()
    private val endpoint = FakeTokenEndpoint()
    private val allArrived = CountDownLatch(3)

    @BeforeTest fun start() {
        server.dispatcher = object : Dispatcher() {
            override fun dispatch(request: RecordedRequest): MockResponse {
                val token = request.headers["Authorization"]?.removePrefix("Bearer ")
                if (token == "T1") {
                    allArrived.countDown()
                    allArrived.await(2, TimeUnit.SECONDS)
                }
                return if (token == null || token == "T1") MockResponse(code = 401)
                else MockResponse(code = 200, body = "ok")
            }
        }
        server.start()
    }

    @AfterTest fun stop() = server.close()

    private fun client(store: FakeStore) = OkHttpClient.Builder()
        .addInterceptor(AuthHeaderInterceptor(server.url("/"), store))
        .authenticator(TokenAuthenticator(server.url("/"), TokenRefresher(store, endpoint)))
        .build()

    private fun OkHttpClient.get(path: String): Int =
        newCall(Request.Builder().url(server.url(path)).build()).execute().use { it.code }

    @Test fun threeExpiredCallsCauseOneRefresh() = runBlocking {
        val client = client(FakeStore(access = "T1", refresh = "R1"))
        val codes = List(3) { i -> async(Dispatchers.IO) { client.get("/$i") } }.awaitAll()
        assertEquals(listOf(200, 200, 200), codes)
        assertEquals(1, endpoint.calls.get())
    }

    @Test fun aCallWithoutATokenStillRefreshes() {            // first request after process death
        assertEquals(200, client(FakeStore(access = null, refresh = "R1")).get("/a"))
    }

    @Test fun noNetworkKeepsTheSession() {
        endpoint.offline = true
        val store = FakeStore(access = null, refresh = "R1")
        assertFailsWith<IOException> { client(store).get("/a") }
        assertFalse(store.signedOut)
    }
}
```

To convince yourself that the first test is worth having, remove the second look inside the lock. The three calls still return 200, but `endpoint.calls` is 3 and the test fails.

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

### 4 · Why it was designed this way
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

### 5 · 🏗️ How it works internally
The most valuable test in this chapter sends several requests *at the same moment* and then checks that there was **exactly one** refresh. A test that sends them one after another passes even when the lock is missing, which is how an app can have a green refresh test and still sign its users out.

Two things in the fake server make the test honest. It answers by looking at the token, not from a fixed list of answers, so the order of requests does not matter. And it holds back the first three 401s until all three requests have arrived, so they really do overlap.

Deterministic time is the other prerequisite. Anything reading `System.currentTimeMillis()` directly is untestable; inject a `Clock` (or a `TimeSource`) so the test can place the token one second before expiry.

### 6 · ⚠️ Caveats & gotchas
- A sequential "two requests" test does not test single-flight. Use `async` on a real dispatcher and make the requests overlap, or the assertion proves nothing.
- Never commit real tokens, client secrets or service-account JSON to test fixtures. Use obviously-fake values (`"T1"`, `"R1"`) so a leak is unambiguous.
- Test accounts must be excluded from production analytics and crash reporting, or your funnel and stability metrics quietly include QA. Tag them server-side, not by email-suffix matching on the client.
- `MockWebServer` uses a real socket, so the pretend clock of `runTest` does not skip its delays. Use `runBlocking` as above and keep delays small. In OkHttp 5 the class lives in the artifact `mockwebserver3`; the older `mockwebserver` artifact with `enqueue(MockResponse().setResponseCode(401))` still exists for JUnit 4 projects.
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
| MockWebServer | Real HTTP with answers you control; catches the refresh race | Real sockets, so real time; small flake surface |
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
- Keep the assertion "exactly one refresh" in the concurrency test. That line guards against the whole class of random sign-outs.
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
Three questions find most sign-in faults: which build, which phone, and who said no, the server or the phone. The table then leads from the symptom to the cause and the fix.

### 2 · The problem it solves
Auth bugs arrive as user reports, not stack traces. "I can't sign in" covers a wrong SHA fingerprint, a missing `assetlinks.json`, a rotated refresh token, a hijacked redirect and a busy fingerprint sensor — five unrelated causes with one symptom. Without a triage structure, every report becomes an open-ended investigation, and the ones that only reproduce on Play-signed release builds get closed as "cannot reproduce".

### 3 · Example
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

### 4 · Why it was designed this way
The catalogue is organised by the three questions that partition the space fastest:

| Question | If the answer is… | The cause is almost certainly… |
|---|---|---|
| **Which build?** | Debug works, release does not | Signing identity: registered fingerprints, `assetlinks.json`, SMS Retriever hash |
| **Which device?** | One device works, another does not | Device state: no screen lock, no enrolled biometric, no Play services, old API level |
| **Which side rejected?** | Server 400/401 vs a client exception | Server = token/claim validation; client = configuration or provider availability |

Each answer rules out most of the table, which is why they come before reading any code.

### 5 · 🏗️ How it works internally
**The catalogue.**

| Symptom | Likely cause | Fix |
|---|---|---|
| Sign-in works in debug, fails in release | The OAuth/Firebase client has the debug or upload SHA registered, but Play App Signing re-signed the build with a different key | Register the SHA-1 of the Play app-signing certificate, from the Play app signing page of the Play Console (*Protected with Play*) |
| Passkey works on one device, fails on another | `assetlinks.json` missing the app-signing SHA-256, an RP ID mismatch, or the second device has no screen lock | Publish the Play App Signing SHA-256 in `assetlinks.json`; confirm the server's `rp.id` is the exact domain; require a screen lock before offering passkeys |
| Passkey registration fails only in the app, works on web | `assetlinks.json` not reachable, wrong `relation`, or served with a redirect/wrong content type | It must be at `https://<domain>/.well-known/assetlinks.json`, HTTPS, no redirect, `application/json`, with `delegate_permission/common.get_login_creds` |
| `BiometricPrompt` returns `ERROR_HW_UNAVAILABLE` | Sensor busy, disabled by policy, or unavailable during a lockout window | Call `canAuthenticate()` before prompting; treat it as transient; fall back to `DEVICE_CREDENTIAL` or password |
| Repeated logouts roughly every token lifetime | Concurrent 401s each refresh; rotation invalidates the family; reuse detection kills the session | Single-flight `Mutex` **with the double-check inside the lock**; see [Token refresh](#token-refresh) |
| Infinite 401 → refresh → 401 loop | Retrying with a token the server will never accept | Count the 401s in the `priorResponse` chain; return `null` past the threshold |
| Users signed out when the train enters a tunnel | Network `IOException` treated as `invalid_grant` | Branch on the error: transient ⇒ keep the session and surface `Offline` |
| OAuth callback opens a different app | Another app registered the same custom scheme | Prefer App Links (`https` + verified `assetlinks.json`); always validate `state`; never rely on the scheme alone |
| IdP shows "this browser is not secure" | The flow runs in a `WebView` | Use Custom Tabs / AppAuth — see [Custom OAuth](#custom-oauth-and-oidc-providers) |
| Backend rejects a valid-looking ID token | `aud` is the Android client ID rather than the **server** client ID, or `iss` isn't checked | Request the token with the server client ID; verify signature, `iss`, `aud`, `exp` and `nonce` server-side |
| Token survives logout | One storage layer was missed — DataStore, in-memory cache, cookies, a widget, a cached OkHttp client | One `LogoutUseCase` that wipes every layer, with DI-collected caches — see [Logout and revocation](#logout-and-revocation) |
| `NoCredentialException` on first launch | No saved credential matched the request; the user has nothing yet | Normal control flow, not an error. Show sign-up / explicit sign-in |
| Key invalidated after enrolling a new fingerprint | `setInvalidatedByBiometricEnrollment(true)` did its job | Catch `KeyPermanentlyInvalidatedException` at `Cipher.init()`, delete the alias, regenerate, re-enrol the secret |
| Session lost after device restore | Keystore-wrapped data is device-bound; backup exclusion is working as designed | Decide the policy explicitly: a restore key ([Account recovery](#account-recovery)) that signs the user in on the new phone, or a clean sign-in |
| Login screen flashes on every cold start | Two-state auth model; `Unknown` collapsed into `SignedOut` | Add the `Unknown` state — see [Session restoration](#session-restoration-across-process-death) |
| OTP never arrives in production only | The SMS Retriever app hash is derived from the signing certificate and differs per build variant | Compute the hash per variant; keep the permitted ones on the backend and never accept one that the app calculated |
| Autofill never offers to fill | No content-type semantics / `autofillHints` on the fields | Add `ContentType.Username` / `NewPassword` or `android:autofillHints` |
| Crash reports contain JWTs | Header or exception-body logging | Redact `Authorization`, `Cookie`, `Set-Cookie` and token bodies in the logging interceptor |
| Clock-skew expiry errors on a handful of devices | Device clock wrong; local `exp` comparison disagrees with the server | Refresh with a ~60 s buffer; treat 401 as authoritative regardless of local time |
| Multi-account data leak between accounts | A global singleton session or cache | Key every store, cache, job tag and notification ID by account ID |

**The escalation ladder** when the table does not resolve it: reproduce on a Play-signed internal-track build → capture the exact server error body (not just the status) → confirm the fingerprint/asset-links/hash triple → check `canAuthenticate()` and Play services availability on the failing device → only then read code.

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
- `keytool -list -v -keystore <store>` and the Play app signing page of the Play Console (under *Protected with Play*) give you the fingerprints to compare against what is registered.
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

## Exercises

Try each one before you open the answer.

**1. Two sign-outs.** A user reports: "Whenever I open the app in the morning, I have to sign in again. During the day it is fine." The server rotates refresh tokens, access tokens last 60 minutes, and the start screen loads four things at once. What do you suspect, what one number would confirm it, and why does it not happen during the day?

<details>
<summary>Answer</summary>

In the morning the access token has expired, so all four requests get a 401 together, and each refreshes. The second refresh presents a spent token, the server takes it for theft and cancels the session. During the day the screens load one after another, so one request refreshes and the next already finds the new token.

The number is refreshes per expiry, on the server: more than one refresh with the *same* refresh token within a second. The fix is one shared lock with a second look inside it. Making access tokens last longer would only make the fault rarer.

</details>

**2. What can the thief do?** Someone copies the file `session.bin` from a phone. Later, someone else copies an access token from a log file. For each: what can they do, for how long, and which decision in this chapter decided that?

<details>
<summary>Answer</summary>

`session.bin` is encrypted with a key that stays in the phone's Keystore, so the copy is unreadable elsewhere. If the thief can also run code as your app on that phone, they can ask the Keystore to decrypt it, and then hold a refresh token until it is used by the real app (which reveals the reuse), expires or is cancelled.

The access token works for anyone until `exp`, in Shelf at most 15 minutes, and signing out does not stop it unless the server also keeps a list. Short lifetimes decided that. Keeping tokens out of logs would have prevented it, and DPoP would have made the copy useless.

</details>

**3. Read the redirect.** Your app starts a sign-in with `state=AAA`. The activity then receives `https://app.shelf.example/oauth/callback?code=XYZ&state=BBB`. A colleague suggests continuing, "because PKCE protects us anyway". What may have happened, and what should the app do?

<details>
<summary>Answer</summary>

This answer does not belong to the sign-in that the app started. It may be left over from an earlier attempt, or it may be a link that somebody prepared with *their* code, hoping that your user ends up signed in to *their* account and saves a card there.

Ignore it, and do not exchange the code. Keep the stored verifier and `state` until they expire: the real answer may still arrive, and otherwise anybody's link could cancel your user's sign-in. The user can also simply start again, which replaces them. If the server really enforces PKCE, the exchange would fail, since the code was made with another challenge. But the app cannot see whether it does, and checking `state` costs one comparison.

</details>

**4. Only in production.** Passkeys work in builds from Android Studio and fail in the version from the Play Store with an error about the relying party. Name the file, the entry and the place where you find the missing value.

<details>
<summary>Answer</summary>

`https://<your domain>/.well-known/assetlinks.json`, in `sha256_cert_fingerprints`. The Play Store signs the app again with its own key (Play App Signing), so the installed app has a different certificate from your upload. Copy the SHA-256 fingerprint of the **app signing key** from the Play app signing page in the Play Console (under *Protected with Play* in December 2026) and add it. The same difference breaks Sign in with Google and SMS Retriever.

</details>

**5. Design a recovery.** Shelf starts paying authors, up to ₹50,000 a month. Until now a forgotten password was reset by an emailed link. What do you change, and what do you leave?

<details>
<summary>Answer</summary>

One good answer: readers keep the email link, because the harm is small. For authors, ask for a passkey and a second one, or printed codes, *before* the first payout. After a recovery by email alone, allow reading and writing but block changes to the bank account and payouts for a few days, and tell all known addresses and devices at once. Changing the bank account always needs a fresh passkey signature, even without a recovery. Give support staff a written procedure with a delay, and record each use.

Check your own version with one question: if I controlled only the author's mailbox, how soon could I be paid, and who would notice first?

</details>

---

## Precise definitions

The short explanations are in the text above. This table is for looking a word up or for wording an argument exactly.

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
   - **Answer:** An Android app is a **public client** — anything shipped in the APK is extractable, so it cannot hold a client secret and therefore cannot authenticate itself to the token endpoint. PKCE substitutes proof of possession for proof of identity: the app generates a random `code_verifier`, sends `S256(verifier)` up front, and presents the verifier at redemption. A stolen authorization code is then useless to anyone who did not generate the verifier. Implicit is dead because it returns tokens in a URL fragment — logged, cached and interceptable, with no way to bind them to the requester; ROPC is dead because it requires the app to handle the raw password, which defeats federation and MFA. RFC 8252 requires PKCE for native apps, and the OAuth security guidance (RFC 9700) says the same.

2. **Why did Google build Credential Manager rather than continue Smart Lock, One Tap, Google Sign-In and FIDO2 separately?**
   - **Answer:** Those four APIs had four call shapes, four result types and four failure modes, and an app that wanted "password or passkey or Google" had to orchestrate all of them and invent its own precedence rules. Worse, passwords, passkeys and federated identity were competing for the same moment in the UI. Credential Manager collapses them into one request carrying several *options*, one bottom sheet, and one typed result — which also lets third-party password managers participate on equal footing with Google, something the old surface could not do. The costs are a broader exception matrix, a hard dependency on an Activity context, and provider capability that varies by device.

3. **A user says sign-in works when your QA team tests it, but fails for everyone on the Play Store. Diagnose it.**
   - **Answer:** Almost certainly a signing-certificate mismatch. Google identity flows bind the OAuth client to `package name + signing certificate fingerprint`. QA sideloads a build signed with the debug or upload key, which is registered; Play App Signing re-signs the uploaded artifact with a *different* key whose fingerprint was never added. The fix is to take the app-signing certificate fingerprint from the Play app signing page of the Play Console and register it — and, if you use passkeys, add it to `assetlinks.json` too, and for SMS Retriever recompute the app hash. Confirm with an internal-testing-track release, never a debug build.

4. **Twenty concurrent API calls after token expiry cause a logout. Walk through exactly what happens and how you fix it.**
   - **Answer:** All twenty requests carry `T1` and all twenty get a 401. Each enters `authenticate()` and captures `staleToken = T1`. Without a lock, twenty refresh calls go out with `R1`. (In the run at the start of this chapter it was three calls, and one of them succeeded before the session was cancelled.) The first succeeds and — under rotation — the server invalidates `R1` and issues `R2`. The remaining nineteen present the now-dead `R1`; a server with reuse detection concludes the token family is compromised and revokes everything, so even `R2` dies and the app force-logs-out. The fix has two parts, and only having the first is the common half-fix: a `Mutex` so refreshes serialise, **and** a re-read inside the lock comparing the store's current token to `staleToken`, so the nineteen waiters recognise that a refresh already happened and reuse `T2` instead of refreshing again.

5. **Why is a biometric success callback not real security, and what makes it real?**
   - **Answer:** `onAuthenticationSucceeded` is a message from system UI into your process. Anything that already controls your process — a repackaged APK, a Frida hook, a debugger — can invoke the same continuation without a finger ever touching the sensor. It is a UI gate. It becomes security when the authentication *unlocks a key*: generate a Keystore key with `setUserAuthenticationRequired(true)`, pass a `Cipher`/`Signature` initialised with it inside a `CryptoObject`, and perform the sensitive operation with the object returned in the result. Now KeyMint — in the TEE or StrongBox, outside your process — refuses to operate without a fresh hardware auth token, and there is no branch to hook. The price is recovery complexity: `KeyPermanentlyInvalidatedException` at `Cipher.init()` after re-enrolment, which you must handle.

6. **How do passkeys actually prevent phishing, as opposed to merely making it harder?**
   - **Answer:** Because the origin is checked by the *authenticator*, not the human. The private key is bound to a relying party ID, and the platform will only sign a challenge when the calling origin matches the RP ID — on Android, established through Digital Asset Links. A phishing site at a lookalike domain cannot get a signature for your RP ID no matter how convincing it is, and there is no reusable secret to type into it anyway. Compare a password, where the only origin check is a human reading a URL bar. The residual attack surface moves to account recovery and to the fallback path, which is why a passkey rollout with a weak "email me a reset link" escape hatch keeps the phishing risk it thought it removed.

7. **Why must the OAuth flow use Custom Tabs rather than a `WebView`, given a `WebView` is easier to style?**
   - **Answer:** Three structural reasons. First, a `WebView` gives the host app `evaluateJavascript` and full navigation control over the IdP's page — so the app *could* read the password, meaning the user is being trained to type credentials into an app-controlled surface. Second, a `WebView` has its own cookie jar, so there is no SSO: the user re-authenticates in every app. Third, major IdPs detect and refuse embedded user agents outright, so the flow simply stops working. Custom Tabs run the real browser in its own process with the origin visible, the browser's cookies and the user's password manager. The styling loss is the intended trade.

8. **`EncryptedSharedPreferences` is deprecated. What replaces it and why is the replacement better?**
   - **Answer:** The `androidx.security:security-crypto` release notes deprecated all APIs in favour of platform APIs and direct Android Keystore use. The replacement is a composition rather than a drop-in: a typed DataStore for transactional storage, an explicit AEAD primitive for encryption, and Android Keystore for the key. It is better because the original bundled key management, serialisation and storage into one type, so you could not fix any of them independently — and it inherited `SharedPreferences`' synchronous whole-file semantics. Splitting them means the Keystore part tracks StrongBox and KeyMint improvements without a library release. It costs about sixty lines that used to be one factory call, and it forces you to decide explicitly what happens when decryption fails — which was always a real case, just an invisible one.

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
    - **Answer:** `Authenticator` is a plain `fun interface` whose method is `authenticate(route: Route?, response: Response): Request?` — synchronous by contract, and invoked on whichever thread is running the call. For `enqueue`, and so for Retrofit's `suspend` functions, that is one of OkHttp's background threads, which is already waiting for the retry decision. Blocking it is acceptable as long as the refresh does not need the same `Dispatcher`; if it does, enough waiting requests leave no room for it, and nothing moves again, not even with a `callTimeout`. For a direct `execute()` it is the caller's thread, so the same code is safe only if nobody calls `execute()` on the main thread. The contradiction people expect comes from the usual rule, which is about the *main* thread. What would be wrong is running such a call on the main thread, or writing `override suspend fun authenticate(...)`, which does not compile against the interface.

---

## ✅ Best practices checklist

Use this before a release. 🔴 marks what must not be missing, 🟠 what usually belongs in a finished app.

- 🔴 Use Authorization Code + PKCE for every OAuth flow; never Implicit, never ROPC.
- 🔴 Treat the app as a public client — no client secrets, API secrets or service-account keys in the APK.
- 🔴 Verify every ID token server-side: signature against the provider's rotating JWKS, `iss`, `aud` (your **server** client ID), `exp`, and `nonce`.
- 🔴 Never trust a JWT you decoded on the device. Client-side decoding is for display only.
- 🔴 Register the fingerprint of the **Play App Signing** certificate everywhere (SHA-1 for Google sign-in, SHA-256 in `assetlinks.json`), keep debug keys to a test project and domain, and try sign-in on a Play test track before each launch.
- 🔴 Use the browser (Auth Tab or Custom Tab) for third-party IdP flows; never a `WebView`.
- 🔴 Bind sensitive operations to a Keystore `CryptoObject`; a biometric callback alone is a UI gate, not security.
- 🔴 Put refresh in an OkHttp `Authenticator` guarded by a `Mutex` **with a re-read inside the lock**, cap retries by counting the 401s, and let nothing but an `IOException` escape from it.
- 🔴 Force sign-out only on `invalid_grant`-shaped failures; never on an `IOException`.
- 🟠 Store the refresh token in an encrypted, backup-excluded file; keep access tokens in memory only.
- 🟠 Do not adopt `EncryptedSharedPreferences` in new code — its APIs are deprecated in favour of platform APIs and direct Keystore use.
- 🟠 Exclude the session file in both `data_extraction_rules.xml` (cloud-backup *and* device-transfer) and `backup_rules.xml`; do not disable backup wholesale.
- 🟠 Model auth as four states — `Unknown`, `Authenticated`, `Offline`, `SignedOut` — and gate deep links on `Unknown`.
- 🟠 Route logout through one idempotent, account-keyed use case that also cancels work, clears credential state, cookies, notifications and caches.
- 🟠 Key every store, cache, job tag and notification ID by account ID from day one, even for a single-account product.
- 🟠 Prefer Credential Manager for passwords, passkeys and Sign in with Google; migrate off the legacy Google Sign-In SDK and Smart Lock.
- 🟠 Treat `NoCredentialException` as normal control flow with an explicit sign-up path, not an error.
- 🟠 Send tokens only to your own API: compare scheme, host and port in the interceptor and in the `Authenticator`. Give the refresh request a client with its own `Dispatcher`.
- 🟠 Decide how an account is recovered before you ship a new way of signing in, and make it no weaker than the harm allows. Create a restore key after sign-in and delete it at sign-out.
- 🟠 Publish `assetlinks.json` with the Play App Signing fingerprint over HTTPS with no redirect before enabling passkeys.
- 🟠 Handle `KeyPermanentlyInvalidatedException` at `Cipher.init()` with a real re-enrolment path; never let a biometric key solely own irreplaceable data.
- 🟠 Check `BiometricManager.canAuthenticate()` before prompting and design a usable non-biometric fallback.
- 🟠 Use App Links with domain verification for OAuth redirects, and validate `state` on every callback.
- 🟠 Use SMS Retriever or SMS User Consent for OTP; never request `READ_SMS`.
- 🟠 Declare autofill content types on every credential field, using `NewUsername`/`NewPassword` on sign-up.
- 🟠 Test 401 → refresh → retry with MockWebServer, including a genuinely **concurrent** test asserting exactly one refresh.
- 🟠 Redact `Authorization`, `Cookie` and token bodies from logs, analytics and crash reports; keep test accounts out of production analytics.

You can now follow a sign-in from the first tap to the last sign-out, say what each message protects, and find the fault when one is missing.

**Next on the [README's route](README.md): [chapter 27](27-cicd-github-actions-jenkins-release.md)**, where a server builds, signs and publishes the app without anybody carrying the keys around. The link below follows the file numbers.

**Previous:** [← 22 · KMP, Form Factors & On-Device AI](22-kmp-and-beyond.md) · **Index:** [README](README.md) · **Next:** [24 · Library & API Design, AAR & Maven Publishing →](24-library-design-and-publishing.md)
