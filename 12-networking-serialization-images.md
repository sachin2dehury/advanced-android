# 12 · Networking, Serialization & Images

> A network call is not `api.getUser()`. It is DNS, a TCP handshake, a TLS handshake, a pooled socket, a dispatcher queue, five interceptors, a parser that decides whether your Kotlin nullability survives contact with the wire, and — for images — a decoder that can allocate 48 MB before you notice. This chapter is about the machinery underneath the one-liner.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) · [OkHttp architecture](#okhttp-architecture) · [Interceptor chain](#the-interceptor-chain) · [Connections](#connection-pooling--transport) · [Dispatcher](#dispatcher--concurrency) · [Timeouts & retries](#timeouts--retries) · [HTTP caching](#http-caching) · [Auth & refresh](#authentication--token-refresh) · [TLS & pinning](#tls--certificate-pinning-) · [Retrofit](#retrofit-internals) · [Ktor](#ktor-client-) · [kotlinx.serialization](#kotlinxserialization-) · [Moshi](#moshi-) · [Gson](#gson-) · [Binary formats](#binary-formats-protobuf-grpc-cbor-flatbuffers) · [Bitmap memory](#bitmap-memory-fundamentals) · [Coil 3](#coil-3-) · [Glide/Picasso/Fresco](#glide-picasso--fresco) · [Debugging](#network-debugging) · [Connectivity](#connectivity--resilience) · [Definitions](#precise-definitions) · [Patterns](#-design-patterns-in-play) · [Questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine ordering a framed poster from an international print shop:
> - **Retrofit / Ktor API interface** is the **order form** you fill out in plain Kotlin (`api.getUser("42")`). It moves zero bytes over the internet; it simply translates your function call into a shipping slip (`Request`).
> - **OkHttp** is the **global courier network**: it manages the dispatch queue (`Dispatcher`), checks the local warehouse first (`CacheInterceptor`), keeps open cargo flights warm between cities so planes don't have to taxi from scratch on every package (`ConnectionPool` + HTTP/2 multiplexing), and handles customs/redirection (`RetryAndFollowUpInterceptor`).
> - **Serialization (`kotlinx.serialization` / Moshi)** is the **customs inspector** who opens the cardboard box of raw UTF-8 bytes (`BufferedSource`) and verifies that every required part is present and non-null before assembling your Kotlin `data class`. (Using **Gson** is like hiring an inspector who skips the instruction manual via `Unsafe.allocateInstance` and hands you a chair missing a leg that collapses only when someone sits on it.)
> - **Image Loading (Coil / Glide)** is the **framing studio**: if a 4000 × 3000 poster arrives for a 200 × 150 wall frame, it **downsamples** the print before unrolling it onto the table, saving 48 MB of RAM from ever being allocated.

Use this 4-layer map to keep the networking stack straight:

| Layer | Responsibility | Canonical Android Choice | #1 Rule to Remember |
|---|---|---|---|
| **1. Transport & Socket Pool** | DNS, TCP/TLS handshakes, HTTP/2 multiplexing, interceptors, disk cache | **OkHttp** (or **Cronet** for HTTP/3 QUIC) | Construct **one** `OkHttpClient` singleton per process; derive variants with `.newBuilder()`. |
| **2. HTTP API Declaration** | Turn Kotlin methods + annotations into `Request`s and parse `Response`s | **Retrofit** (Android/JVM) or **Ktor Client** (KMP) | Never call `.string()` or `.bytes()` on large responses; stream with Okio `BufferedSource`. |
| **3. Wire Serialization** | Convert JSON / Protobuf bytes ↔ typed Kotlin objects | **`kotlinx.serialization`** or **Moshi (KSP codegen)** | Avoid reflection-only **Gson** in Kotlin; it bypasses constructors, defaults, and null-safety. |
| **4. Image Pipeline** | Fetch, downsample, decode, memory-cache, and render bitmaps | **Coil 3** (Compose-first / KMP) or **Glide** (View-heavy) | Always decode at the target UI display size (`AsyncImage`), never at `Size.ORIGINAL`. |

---

## OkHttp architecture

🟢 **Canonical:** Retrofit, Coil's OkHttp fetcher, Ktor's OkHttp engine, gRPC's `grpc-okhttp` transport and Firebase all terminate here. Learning OkHttp is learning Android networking.

### 1 · In one line
`OkHttpClient` is an expensive, immutable, shareable container for a thread pool, a connection pool and a cache, which turns an immutable `Request` into an immutable `Response` by pushing a one-shot `Call` through an ordered interceptor list.

### 2 · The problem it solves
Before OkHttp, Android had `HttpURLConnection` (buggy enough that Google shipped device-specific workarounds and told developers to disable connection reuse on Froyo) and Apache `HttpClient` (removed in API 23). Neither gave you a hook to add an auth header to every request, neither pooled connections predictably across HTTP versions, and neither could be swapped for a test server. Every app re-implemented gzip, redirects, retries, cookies and TLS configuration — badly, and differently per app.

### 3 · Why it was designed this way
Three constraints forced the shape:

- **Radios are the battery cost.** Waking the cellular radio dominates a request's energy budget, so connection reuse and multiplexing must be the default, not an option. That demands a long-lived pool, which demands a long-lived client object.
- **Policy is not transport.** Auth, logging, metrics and caching all want to see every request, but none of them belong inside socket code. A chain of composable `Interceptor`s pushes that outward.
- **Android's TLS/proxy/DNS surface is a mess.** Devices ship different providers, different cipher suites and different trust stores. OkHttp owns its own `ConnectionSpec`, ALPN handling and route selection rather than trusting the platform stack.

### 4 · 🏗️ How it works internally
`OkHttpClient` implements `Call.Factory` and `WebSocket.Factory`. It is immutable; the fields that make it expensive are the ones you must not duplicate:

| Field | What it holds | Cost of a second copy |
|---|---|---|
| `dispatcher` | `ExecutorService` + running/queued call deques | A second thread pool and a second set of concurrency limits |
| `connectionPool` | Idle keep-alive sockets | Zero connection reuse between the two clients — full TCP+TLS per call |
| `cache` | `DiskLruCache` over a directory | **Corruption**: two `Cache` instances on one directory is unsupported |
| `routeDatabase` | Failed-route memory | Repeated attempts down routes already known bad |

`newBuilder()` exists precisely for this: it produces a derived client that **shares** the dispatcher, pool and cache while overriding interceptors or timeouts.

A `Call` (`RealCall`) is one-shot. `execute()` blocks the calling thread; `enqueue()` hands it to the dispatcher. Calling either twice throws `IllegalStateException` — use `call.clone()`. Both paths converge on `getResponseWithInterceptorChain()`, which assembles the list and runs it.

`Request` and `Response` are immutable value types built through Builders, with `newBuilder()` for copy-on-write edits. `Headers` is an ordered `name, value, name, value` string list with case-insensitive lookup — it deliberately allows duplicates, because `Set-Cookie` requires them.

The asymmetry that causes most bugs: **`Request` is reusable, `Response` is not.** `ResponseBody` is a one-shot stream over the socket. Reading it twice throws; not closing it keeps the connection out of the pool until the connection is garbage-collected, at which point OkHttp logs `A connection to … was leaked. Did you forget to close a response body?`.

### 5 · Example

```kotlin
// ONE client per process. Everything else derives from it.
@Provides @Singleton
fun okHttpClient(cache: Cache, metrics: NetworkMetrics): OkHttpClient =
    OkHttpClient.Builder()
        .cache(cache)
        .connectTimeout(10.seconds.toJavaDuration())
        .readTimeout(10.seconds.toJavaDuration())
        .callTimeout(30.seconds.toJavaDuration())   // the only whole-call bound
        .eventListenerFactory { call -> MetricsEventListener(call, metrics) }
        .build()

// A long-poll endpoint needs a different read timeout — do NOT build a second client.
val longPollClient = okHttpClient.newBuilder()
    .readTimeout(120.seconds.toJavaDuration())
    .build() // shares dispatcher + connectionPool + cache with the parent

// Streaming a download: never call bytes()/string() on a large body.
suspend fun downloadTo(url: String, target: File) = withContext(Dispatchers.IO) {
    val request = Request.Builder().url(url).build()
    okHttpClient.newCall(request).execute().use { response ->   // use{} closes the body
        if (!response.isSuccessful) error("HTTP ${response.code}")
        target.sink().buffer().use { sink ->
            sink.writeAll(response.body!!.source())              // Okio streams, constant memory
        }
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Every `Response` must be closed**, including ones you decide to ignore. `use {}` on the `Response` closes the body. A leaked body pins a pooled connection until GC.
- Building an `OkHttpClient` per screen, per repository or per Retrofit instance silently disables all pooling. It is the single most common OkHttp performance bug.
- Two `OkHttpClient`s must never point a `Cache` at the same directory.
- `Response.body` is nullable in Kotlin only because of `Response.Builder` construction in tests and cache internals; on a real network response it is non-null, but `!!` still deserves a comment.
- `Headers` values must be ASCII; a non-ASCII `User-Agent` or a token containing a newline throws `IllegalArgumentException` at build time. Header injection is prevented, not sanitised.
- OkHttp 5.x requires Android API 21+ and pulls in Okio 3.x (Kotlin/Multiplatform). A stale Okio on the classpath produces `NoSuchMethodError` at runtime, not at build time.

### 7 · 🧠 Misconceptions
- *"Retrofit is my HTTP client."* Retrofit is a reflection-driven request builder and response parser. Every byte moves under OkHttp. When latency is wrong, instrument OkHttp, not Retrofit.
- *"`OkHttpClient` is heavyweight so I should create it lazily per call."* It is heavyweight precisely because it should be created **once**. Lazy per-call creation is the anti-pattern the cost is warning you about.
- *"`OkHttpClient` needs shutting down."* Normally no — its threads are daemon threads with a 60 s keep-alive. For a JVM tool or a test that must exit promptly, call `dispatcher.executorService.shutdown()`, `connectionPool.evictAll()` and `cache?.close()`.
- *"Immutable `Request` means thread-safe usage everywhere."* The `Request` is; the `Call` is not, and `ResponseBody` definitely is not.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Binary size | ~800 KB–1 MB with Okio before R8; heavily used code so shrinking is effective |
| ✅ Connection reuse | Pooled sockets remove a full TCP+TLS handshake (2 RTT typical) per request |
| ✅ Testability | `MockWebServer` is a real HTTP server, not a mock object |
| ❌ Allocation | Every call allocates a chain of interceptor objects, an `Exchange`, and Okio buffers (8 KiB segments, pooled) |
| ❌ Sharp edges | Body-closing and single-client discipline are unenforced by the type system |
| ❌ Protocol ceiling | HTTP/1.1 and HTTP/2 only — see [Connection pooling & transport](#connection-pooling--transport) |

### 9 · 🎯 When to use / avoid

| Situation | Choice |
|---|---|
| Any Android HTTP traffic | OkHttp — directly or under Retrofit/Ktor/Coil |
| You need HTTP/3 / QUIC today | **Cronet** (`play-services-cronet`), not OkHttp |
| KMP shared networking code | Ktor Client with the OkHttp engine on Android, Darwin on iOS |
| Tiny single-request utility, no dependencies allowed | `java.net.HttpURLConnection` — but you own redirects, gzip and retries |
| Bulk background upload with guaranteed delivery | OkHttp *inside* a WorkManager worker; see [Connectivity & resilience](#connectivity--resilience) |

### 10 · 🔍 How to observe it
- `client.connectionPool.connectionCount()` and `idleConnectionCount()` — if `connectionCount` climbs monotonically, you are leaking bodies.
- Enable OkHttp's own logging: `java.util.logging.Logger.getLogger(OkHttpClient::class.java.name)` at `FINE` prints the connection-leak warnings with the allocation stack trace.
- `EventListener` for real timings (see [Timeouts & retries](#timeouts--retries)).
- Android Studio **Network Inspector** shows OkHttp traffic on a debuggable process without any interceptor.

### 11 · 📚 References
- <https://github.com/square/okhttp>
- <https://github.com/square/okhttp/blob/master/docs/features/calls.md>
- <https://github.com/square/okhttp/blob/master/docs/features/connections.md>
- <https://github.com/square/okio>
- <https://developer.android.com/develop/connectivity/cronet>
- <https://developer.android.com/topic/performance/network-xfer>

> 🟡 *Square's `square.github.io/okhttp/` documentation site returns 404 as of this writing; the maintained copy of the feature docs lives in the repository under `docs/features/`.*

---

## The interceptor chain

✅ **Canonical Chain of Responsibility.** Understanding the ordering is the difference between an auth header that works and one that silently doesn't.

### 1 · In one line
`RealInterceptorChain` is a recursive, index-carrying chain in which each `Interceptor` may rewrite the request, call `chain.proceed()` exactly once (or zero times to short-circuit, or several times to retry), and rewrite the response on the way back.

### 2 · The problem it solves
Cross-cutting HTTP concerns are ordered and interdependent. Auth must run before caching decides freshness. Gzip must be added after the cache decides it needs the network but before the socket is written. Logging wants to see either the app's intent *or* the wire bytes, and those are different things. A flat list of callbacks cannot express "run before redirects" versus "run per redirect"; a chain can.

### 3 · Why it was designed this way
A chain gives every participant the same power as the core: read, rewrite, short-circuit, retry. OkHttp's own behaviour is implemented as interceptors in the same list as yours, which is why the built-ins are described in the docs rather than hidden. The cost is that ordering becomes semantics — the two registration methods (`addInterceptor` / `addNetworkInterceptor`) exist solely to place you on the correct side of the retry-and-cache boundary.

### 4 · 🏗️ How it works internally
`RealCall.getResponseWithInterceptorChain()` builds one list, in this order:

```mermaid
flowchart TB
    subgraph app["addInterceptor — once per logical call"]
        A["Your application interceptors"]
    end
    A --> R["RetryAndFollowUpInterceptor<br/>redirects · 401/407 · 408 · 503 · REFUSED_STREAM<br/>MAX_FOLLOW_UPS = 20"]
    R --> B["BridgeInterceptor<br/>Host · Connection · Content-Length<br/>Accept-Encoding: gzip · cookies · User-Agent<br/>transparent gunzip on the way back"]
    B --> C["CacheInterceptor<br/>CacheStrategy: serve · revalidate · go to network"]
    C -->|cache hit| OUT[Response]
    C -->|needs network| CN["ConnectInterceptor<br/>acquires an Exchange from the pool"]
    subgraph net["addNetworkInterceptor — once per network exchange"]
        N["Your network interceptors"]
    end
    CN --> N
    N --> S["CallServerInterceptor<br/>writes request · reads response via Okio"]
    S --> OUT
```

> 🌍 **Real-world analogy:** Think of `RealInterceptorChain` as a **5-desk airport security and boarding corridor**. You walk in holding a simple boarding pass (`Request("GET https://api.example.com/v1/feed")`).
> 1. **Desk 1 (`RetryAndFollowUpInterceptor`)** is the **rebooking agent**: if your flight is redirected to another gate (`302`) or needs passport re-verification (`401`), they loop you back through the corridor up to 20 times without you leaving the terminal.
> 2. **Desk 2 (`BridgeInterceptor`)** is the **luggage wrapper**: they stamp your ticket with `Host`, `User-Agent`, `Cookie`, and `Accept-Encoding: gzip`, and when you return from your trip, they automatically unzip your vacuum-sealed luggage (`GzipSource`) before handing it back.
> 3. **Desk 3 (`CacheInterceptor`)** is the **duty-free locker**: if what you asked for is already sitting fresh in a locker at the departure gate, they hand it to you immediately and you never board the plane (`Connect` and `CallServer` never run!). If the locker item is stale with an `ETag`, they staple `If-None-Match` to your ticket.
> 4. **Desk 4 (`ConnectInterceptor`)** is the **jetbridge dispatcher**: they check `ConnectionPool` for an already-parked Boeing 787 (`RealConnection` with an active HTTP/2 session) or taxi a new one via DNS + TCP + TLS.
> 5. **Desk 5 (`CallServerInterceptor`)** is the **cargo loader** who actually writes the HTTP frames onto the socket and reads the response headers and body stream back.

#### Step-by-Step Dry Run: Tracing `GET https://api.example.com/v1/feed` Through the 5 Built-In Interceptors

Suppose the app calls `client.newCall(Request("GET https://api.example.com/v1/feed")).execute()`, the disk cache holds a **stale** entry (`ETag: "v11"`, expired 10s ago), the `ConnectionPool` holds 1 warm HTTP/2 connection to `api.example.com:443`, and the server returns `200 OK` with a gzipped JSON body:

| Stage & Direction | Interceptor (`index`) | Request Headers Entering / Mutated | Connection Pool & Cache State | Response Leaving Stage |
|---|---|---|---|---|
| **0 → Outbound** | `AuthAppInterceptor` (`index = 0`, `addInterceptor`) | Adds `Authorization: Bearer eyJ...` | Pool untouched; `chain.connection() == null` | Awaits `chain.proceed(authedReq)` |
| **1 → Outbound** | `RetryAndFollowUpInterceptor` (`index = 1`) | `Authorization: Bearer eyJ...` | Initializes `ExchangeFinder`; `followUpCount = 0` | Awaits `chain.proceed(req)` (ready to loop on `3xx`/`401`/socket drop) |
| **2 → Outbound** | `BridgeInterceptor` (`index = 2`) | Adds `Host: api.example.com`, `Connection: Keep-Alive`, `Accept-Encoding: gzip`, `User-Agent: okhttp/5.x` (`transparentGzip = true`) | Pool untouched | Awaits `chain.proceed(networkReq)` |
| **3 → Outbound** | `CacheInterceptor` (`index = 3`) | Looks up URL in `DiskLruCache` → finds stale entry (`ETag: "v11"`). Adds `If-None-Match: "v11"` | Disk cache read hit (stale); `CacheStrategy` requires network revalidation | Awaits `chain.proceed(conditionalReq)` |
| **4 → Outbound** | `ConnectInterceptor` (`index = 4`) | Unchanged (`Authorization`, `Host`, `Accept-Encoding: gzip`, `If-None-Match: "v11"`) | **Pool hit!** Acquires existing `RealConnection(h2, TLSv1.3)` and opens a new `Http2ExchangeCodec` stream (`0 RTT` handshake) | Awaits `chain.proceed(req)` with `chain.connection() != null` |
| **5 → Outbound** | `WireAuditNetworkInterceptor` (`index = 5`, `addNetworkInterceptor`) | Sees all OkHttp-injected headers (`Accept-Encoding: gzip`, `If-None-Match: "v11"`) and `connection().protocol() == HTTP_2` | Stream active on pooled socket | Awaits `chain.proceed(req)` |
| **6 ⇄ Wire** | `CallServerInterceptor` (`index = 6`) | Writes HTTP/2 `HEADERS` frame to socket; reads response `HEADERS` (`200 OK`, `Content-Encoding: gzip`, `ETag: "v12"`) | Socket stream open; wraps raw socket source in `ResponseBody` | Returns raw `200 OK` (body stream is still gzip-compressed) |
| **3 ← Inbound** | `CacheInterceptor` (`index = 3`) | — | Writes new `200 OK` headers + wraps body stream in a tee-sink so bytes write to `DiskLruCache` as caller reads them | Passes `200 OK` (`Content-Encoding: gzip`) upward |
| **2 ← Inbound** | `BridgeInterceptor` (`index = 2`) | — | Because `transparentGzip == true` and response has `Content-Encoding: gzip`, wraps source in `GzipSource` | Strips `Content-Encoding` & `Content-Length` headers; caller receives decompressed JSON stream |

`proceed()` is deliberately small: it constructs a copy of itself with `index + 1` and invokes `interceptors[index].intercept(next)`. The recursion *is* the chain. It also asserts that each interceptor called `proceed` at most once per exchange and that the returned response has a non-null body.

The two registration sites produce genuinely different views:

| Axis | Application interceptor (`addInterceptor`) | Network interceptor (`addNetworkInterceptor`) |
|---|---|---|
| Invocations per `Call` | Exactly **once** | **Once per network request** — every redirect and every retry |
| Cache hit that never touches the network | **Runs** | **Does not run** |
| Sees redirects | No — sees only the final response | Yes — sees each 3xx individually |
| `chain.connection()` | `null` | Non-null: IP address, `Handshake`, negotiated `Protocol` |
| Request body encoding | The app's original body | The wire body, including gzip and chunked framing |
| OkHttp-injected headers (`If-None-Match`, `Accept-Encoding`, `Host`) | Not visible | Visible |
| May short-circuit without `proceed()` | Yes | Technically yes, but you are lying to the connection layer |
| Right for | Auth headers, app-level retry, domain error mapping, request tagging | Wire metrics, protocol/cipher assertions, cache-hit accounting |

The gzip detail is worth internalising: `BridgeInterceptor` adds `Accept-Encoding: gzip` **only if you did not set it yourself**, and only then does it transparently wrap the response body in a `GzipSource`. A network interceptor therefore sees compressed bytes. And if you set `Accept-Encoding: gzip` manually in an application interceptor, OkHttp hands you the compressed body and you must decompress it — a classic "why is my JSON binary garbage" bug.

### 5 · Example

```kotlin
// APPLICATION interceptor: runs once, sees the app's intent, survives redirects.
class AuthHeaderInterceptor(private val tokens: TokenStore) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val original = chain.request()
        // Do not attach the bearer token to the refresh endpoint or to @Url downloads
        // that point at a CDN — that is how tokens end up in third-party access logs.
        if (original.tag(NoAuth::class.java) != null) return chain.proceed(original)

        val request = original.newBuilder()
            .header("Authorization", "Bearer ${tokens.accessTokenBlocking()}")
            .build()
        return chain.proceed(request)
    }
}

// NETWORK interceptor: runs per exchange, has a Connection, sees the wire.
class WireMetricsInterceptor(private val metrics: NetworkMetrics) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val response = chain.proceed(chain.request())
        val connection = chain.connection()!!   // never null in a network interceptor
        metrics.recordExchange(
            protocol = connection.protocol(),                       // HTTP_1_1 or HTTP_2
            cipher = connection.handshake()?.cipherSuite?.javaName,
            reusedConnection = response.sentRequestAtMillis == response.receivedResponseAtMillis,
            code = response.code,
        )
        return response
    }
}

// BROKEN: this "logging" interceptor consumes the one-shot body.
class BrokenLoggingInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val response = chain.proceed(chain.request())
        Log.d("HTTP", response.body!!.string())  // ❌ body is now drained; the caller gets ""
        return response
    }
}

// FIXED: peek a bounded prefix, or re-wrap the bytes you consumed.
class SafeLoggingInterceptor(private val limit: Long = 8 * 1024) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val response = chain.proceed(chain.request())
        Log.d("HTTP", response.peekBody(limit).string())  // ✅ peekBody buffers a copy
        return response
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- `chain.proceed()` **must** be called at most once per exchange unless you are intentionally retrying — and if you retry, you must close the previous response body first.
- An application interceptor that performs a *blocking* network call (a token refresh, for example) occupies a dispatcher thread and can deadlock against `maxRequestsPerHost` if the refresh goes to the same host. See [Authentication & token refresh](#authentication--token-refresh).
- Interceptor order within your own list matters: the first added is the outermost. A retry interceptor added after a logging interceptor will not have its retries logged.
- Network interceptors do not run for cache hits — cache-hit rate measured from a network interceptor will look like 0 %, and cache-hit rate measured from an application interceptor requires `response.cacheResponse != null`.
- `chain.withReadTimeout(...)` and friends only work from an **application** interceptor; they adjust the timeout for the rest of that call.

### 7 · 🧠 Misconceptions
- *"Application interceptors see everything."* They do not see redirects, retries, `Accept-Encoding`, `If-None-Match`, `Host`, or the connection. That is the whole point of the split.
- *"Network interceptors are just application interceptors that run later."* They run a different number of times. A network interceptor that increments a counter is counting exchanges, not calls.
- *"Adding an interceptor is free."* Every application interceptor runs on the caller's blocking thread; anything slow in there is latency added to every request in the app.
- *"The interceptor chain is a middleware pipeline like a server framework's."* It is closer to Chain of Responsibility with a mandatory delegate: there is no "next()" that can be skipped safely without producing a response yourself.

### 8 · ✅❌ Pros & cons

| Axis | Cost / benefit |
|---|---|
| ✅ Composability | New behaviour needs no OkHttp fork; libraries (Chucker, Stetho, Firebase Performance) ship as interceptors |
| ✅ Testability | An `Interceptor` is a pure function `Chain -> Response`; unit-testable with a fake chain |
| ❌ Allocation | One `RealInterceptorChain` per interceptor per exchange — small but on the hot path |
| ❌ Ordering is invisible | Nothing in the type system says "this must run before caching" |
| ❌ Debuggability | A short-circuiting interceptor produces responses that never happened; stack traces get deep |

### 9 · 🎯 When to use / avoid

| Need | Use |
|---|---|
| Attach a header to every request | Application interceptor |
| Recover from a 401 challenge | `Authenticator`, **not** an interceptor — see [Authentication & token refresh](#authentication--token-refresh) |
| Measure DNS/TLS/TTFB timings | `EventListener`, not an interceptor — an interceptor cannot see sub-phases |
| Assert the negotiated protocol or cipher | Network interceptor (`chain.connection()`) |
| Rewrite `Cache-Control` on responses from a server you don't control | Network interceptor — an application interceptor is too late for `CacheInterceptor` |
| Redact or capture payloads | Application interceptor, debug builds only |

### 10 · 🔍 How to observe it
- Add a trivial interceptor at both registration sites that logs a counter; request a URL that 302-redirects. The application counter increments once, the network counter twice. That five-minute experiment is worth more than any table.
- `chain.connection()?.protocol()` in a network interceptor tells you whether HTTP/2 actually negotiated.
- `response.networkResponse` / `response.cacheResponse` / `response.priorResponse` on the final `Response` reconstruct the whole chain after the fact.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/interceptors.md>
- <https://github.com/square/okhttp/blob/master/docs/features/caching.md>
- <https://github.com/square/okhttp/blob/master/docs/features/events.md>

---

## Connection pooling & transport

🟢 **The layer that actually determines latency.** Most "slow API" complaints are handshake cost, not server time.

### 1 · In one line
OkHttp keeps idle sockets in a `ConnectionPool`, picks among candidate `Route`s (address × proxy × IP × TLS mode), races IPv6 and IPv4 connections, and multiplexes concurrent streams over a single HTTP/2 connection — so that the second request to a host costs roughly one round trip instead of four.

### 2 · The problem it solves
A cold HTTPS request costs, in round trips: DNS (0–1, often cached), TCP `SYN`/`SYN-ACK` (1), TLS 1.3 handshake (1) or TLS 1.2 (2), then the request itself (1). On a 4G link with 60 ms RTT that is ~240 ms before a byte of JSON moves; on a poor mobile link with 300 ms RTT it is well over a second. Doing that per request — which is what `Connection: close` and per-call clients produce — is the difference between a snappy app and an app users call "slow" without knowing why.

### 3 · Why it was designed this way
The pool trades **memory and open file descriptors** for **round trips and radio wakeups**. The defaults (5 idle connections, 5-minute keep-alive) are tuned for a phone talking to a handful of hosts, not a server talking to thousands. Route selection with a failure memory exists because mobile networks fail *partially*: an IPv6 route can be black-holed while IPv4 works, a proxy can be reachable but broken, and a captive portal can accept TCP and reject TLS. A client that gives up on the first failed route is a client that appears offline on half the world's networks.

### 4 · 🏗️ How it works internally

**`Address` → `Route` → `Connection`.** An `Address` is everything that makes two requests eligible to share a connection: hostname, port, `Dns`, `SocketFactory`, `SSLSocketFactory`, `HostnameVerifier`, `CertificatePinner`, proxy authenticator, the protocol list and the `ConnectionSpec` list. Change any of those between clients and they cannot share sockets — this is another reason a second `OkHttpClient` with a different `CertificatePinner` gets zero reuse.

A `Route` is `Address + Proxy + InetSocketAddress`. `RouteSelector` enumerates the cross product (each proxy × each resolved IP); `RouteDatabase` remembers routes that recently failed and deprioritises them for subsequent attempts.

- **Pooling.** `ConnectionPool(maxIdleConnections = 5, keepAliveDuration = 5, TimeUnit.MINUTES)` is the default. A cleanup task on OkHttp's `TaskRunner` evicts the connection that has been idle longest once either bound is exceeded. HTTP/2 connections are exempt from the *idle count* in the useful sense — one connection serves many concurrent streams, so a busy HTTP/2 host uses one descriptor, not five.
- **Fast fallback (Happy Eyeballs).** Modern OkHttp starts a connection attempt to the first candidate address and, after a short delay, starts a second attempt to an address from the other IP family in parallel, taking whichever completes first. This is what stops a broken IPv6 path from costing a full connect timeout. It is enabled by default in OkHttp 5.
- **HTTP/2 multiplexing.** Negotiated via ALPN during the TLS handshake. Many logical requests become interleaved `DATA`/`HEADERS` frames on one TCP connection, with HPACK header compression and per-stream flow control. The server advertises `SETTINGS_MAX_CONCURRENT_STREAMS`; exceeding it queues streams client-side. **Connection coalescing**: if a second hostname resolves to an IP already served by an open HTTP/2 connection *and* that connection's certificate is valid for the new hostname, OkHttp reuses it — one socket for `api.example.com` and `cdn.example.com`.

**TLS.** `ConnectionSpec` bundles a TLS version list and a cipher suite list:

| Spec | Contents | Use |
|---|---|---|
| `RESTRICTED_TLS` | TLS 1.3 / 1.2 with a conservative suite list | High-security apps talking to servers you control |
| `MODERN_TLS` | Default; current versions and suites | Almost everything |
| `COMPATIBLE_TLS` | Adds older suites | Legacy servers you cannot fix |
| `CLEARTEXT` | No TLS | `http://` — blocked by Android's `NetworkSecurityPolicy` unless explicitly permitted |

Session resumption (TLS 1.2 session tickets, TLS 1.3 PSK) collapses a repeat handshake from 2 RTT to 1 RTT, and TLS 1.3 0-RTT can eliminate it for idempotent requests. This is handled by the platform `SSLSocket`/session cache — you get it by *not* creating a new `SSLSocketFactory` per request.

**HTTP/3 / QUIC.** OkHttp's stable releases do **not** implement an HTTP/3 client. On Android the supported route to HTTP/3 is **Cronet** (Chrome's network stack, shipped via Google Play services), which speaks QUIC. Cronet also exposes an OkHttp-compatible interceptor bridge in some distributions, but the two are separate stacks with separate pools and separate caches.

> 🟡 *Protocol support moves; check the OkHttp CHANGELOG for your exact version before promising HTTP/3 to anyone.*

### 5 · Example

```kotlin
// Tuning the pool for an app that talks to two hosts on HTTP/2:
// the default 5 idle connections is already generous — raising it wastes descriptors.
val client = OkHttpClient.Builder()
    .connectionPool(ConnectionPool(maxIdleConnections = 5, keepAliveDuration = 5, TimeUnit.MINUTES))
    // Force HTTP/1.1 only when you are debugging a suspected h2 framing bug:
    // .protocols(listOf(Protocol.HTTP_1_1))
    .connectionSpecs(listOf(ConnectionSpec.RESTRICTED_TLS))  // refuse to fall back to weak suites
    .build()

// Prove reuse and protocol from a network interceptor.
class ConnectionAudit : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val connection = chain.connection()!!
        val handshake = connection.handshake()
        Log.d(
            "net",
            "route=${connection.route().socketAddress} " +
                "protocol=${connection.protocol()} " +          // h2 or http/1.1
                "tls=${handshake?.tlsVersion} " +
                "cipher=${handshake?.cipherSuite?.javaName}",
        )
        return chain.proceed(chain.request())
    }
}

// Pool health, sampled periodically — a monotonically rising count means leaked bodies.
fun poolSnapshot(client: OkHttpClient) =
    "connections=${client.connectionPool.connectionCount()} " +
        "idle=${client.connectionPool.idleConnectionCount()}"
```

### 6 · ⚠️ Caveats & gotchas
- A pooled connection can be closed by the server (or an NAT timeout) between the moment you take it and the moment you write to it. OkHttp handles this by retrying on a fresh connection — which is why `retryOnConnectionFailure` matters and why a non-idempotent POST can be sent twice. See [Timeouts & retries](#timeouts--retries).
- **Mobile IP changes break pooled connections.** Wi-Fi→LTE handover invalidates every socket; requests in flight fail with `SocketException`/`SocketTimeoutException`, not with a clean "network changed" signal.
- HTTP/2 head-of-line blocking still exists at the **TCP** layer: one lost packet stalls every multiplexed stream on that connection. This is exactly the problem QUIC solves and OkHttp cannot.
- Connection coalescing means a request to host B can fail because host A's connection died. Rare, confusing, and correct behaviour.
- `ConnectionSpec.RESTRICTED_TLS` can break connectivity to older servers or corporate TLS-inspecting middleboxes. Roll it out behind a flag.
- Each pooled connection is a file descriptor. Android's per-process FD limit (commonly 1024) is shared with bitmaps, sockets and files — pool tuning is not free.

### 7 · 🧠 Misconceptions
- *"HTTP/2 means unlimited parallelism."* Three separate limits apply: OkHttp's `Dispatcher`, the server's `SETTINGS_MAX_CONCURRENT_STREAMS`, and HTTP/2 flow-control windows.
- *"Keep-alive keeps the radio awake."* It keeps a *socket* alive. The radio drops to a low-power state independently; reusing the socket is what avoids the expensive full-power ramp on the next request.
- *"DNS is free because Android caches it."* The JVM's positive DNS cache TTL is configurable and often short, and the first lookup on a cold network is a real round trip. `EventListener.dnsStart/dnsEnd` will show you.
- *"TLS 1.3 removed handshakes."* It removed one round trip from the full handshake and enables 0-RTT resumption. There is still a handshake.
- *"OkHttp supports HTTP/3 because `Protocol` mentions QUIC."* An enum constant is not an implementation.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Latency | Warm connection ≈ 1 RTT vs ≈ 4 RTT cold — often the single biggest client-side win |
| ✅ Battery | Fewer radio ramp-ups; fewer handshakes means less CPU on crypto |
| ✅ Resilience | Route failure memory + fast fallback survive broken IPv6 and flaky proxies |
| ❌ Memory | Each connection holds Okio segment buffers and TLS session state |
| ❌ File descriptors | Bounded but real; competes with bitmaps and database handles |
| ❌ Protocol ceiling | No HTTP/3; TCP head-of-line blocking remains |
| ❌ Debug difficulty | "It's slow on some networks" requires `EventListener` data to even start |

### 9 · 🎯 When to use / avoid

| Situation | Do this instead |
|---|---|
| Default app networking | Leave the pool alone; the defaults are good |
| Many hosts, few requests each | Lower `maxIdleConnections` — idle sockets to hosts you won't revisit are waste |
| One host, heavy concurrency, HTTP/2 server | Pool size barely matters; tune the `Dispatcher` instead |
| Need HTTP/3, 0-RTT and connection migration | Cronet — accept a second network stack and cache |
| Long-lived push/streaming channel | A WebSocket (`OkHttpClient.newWebSocket`) or gRPC stream, not polling |
| Adaptive video/audio playback (HLS/DASH, byte-range preloading, DRM) | Media3 ExoPlayer backed by `OkHttpDataSource.Factory` — see [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) for `LoadControl` buffering, Reels/TikTok `SimpleCache` preloading, `SurfaceView` vs `TextureView`, `MediaSessionService`, `AudioFocus`, and Widevine DRM |
| Corporate networks with TLS inspection | Do **not** ship `RESTRICTED_TLS` without field testing |

### 10 · 🔍 How to observe it
- `EventListener` gives you `dnsStart/End`, `connectStart/End`, `secureConnectStart/End`, `connectionAcquired/Released`. If `connectStart` fires on most calls, you are not pooling.
- `chain.connection()!!.protocol()` from a network interceptor confirms ALPN negotiated h2.
- `adb shell ss -tnp` (or `netstat`) on a rooted/emulator device shows established sockets per process.
- Android Studio **Network Inspector** shows per-request timing bands.
- Server side: check whether your CDN/load balancer terminates HTTP/2 and how long it keeps idle connections — a 30 s server keep-alive against a 5-minute client keep-alive means most of your "pooled" connections are already dead.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/connections.md>
- <https://github.com/square/okhttp/blob/master/docs/features/https.md>
- <https://developer.android.com/develop/connectivity/cronet>
- <https://developer.android.com/topic/performance/network-xfer>

---

## `Dispatcher` & concurrency

🟠 **The most surprising default in Android networking:** `maxRequestsPerHost = 5`.

### 1 · In one line
`Dispatcher` owns the executor and the admission policy for asynchronous calls: at most **64 in flight overall** and **5 in flight per host**, with everything else parked in a ready queue — which is why "my 20 parallel requests are slow" is usually not the network's fault.

### 2 · The problem it solves
Unbounded client concurrency is an attack on your own backend and your own battery. Twenty simultaneous requests to one host open twenty connections (on HTTP/1.1), ramp the radio to full power, exhaust the server's per-client connection budget and — if the server rate-limits — produce a burst of 429s that your retry logic then amplifies. Some bound is mandatory. The library picks one so that apps that never think about it are still well-behaved.

### 3 · Why it was designed this way
The limits mirror browser behaviour: browsers historically capped HTTP/1.1 connections at ~6 per origin for the same reasons. Five is deliberately *conservative* because a phone's uplink, radio power budget and the typical mobile backend are all smaller than a desktop's. The global 64 exists to stop a fan-out across many hosts (think an image grid pulling from a dozen CDNs) from saturating the device.

Crucially the bound is on **admission**, not on threads: the executor itself is unbounded, so a call that is admitted never waits for a thread.

### 4 · 🏗️ How it works internally

`Dispatcher` keeps three collections:

| Collection | Contents |
|---|---|
| `readyAsyncCalls` | Enqueued `AsyncCall`s waiting for a slot |
| `runningAsyncCalls` | `AsyncCall`s currently executing |
| `runningSyncCalls` | Calls started with `execute()` |

The default executor is a `ThreadPoolExecutor` with **core size 0, maximum size `Int.MAX_VALUE`, 60-second keep-alive and a `SynchronousQueue`**, named `OkHttp Dispatcher`. Because the queue never holds work, the pool creates a thread per admitted call and reaps idle threads after a minute. The *dispatcher*, not the pool, is the backpressure mechanism.

`promoteAndExecute()` walks `readyAsyncCalls` and promotes a call when `runningAsyncCalls.size < maxRequests` **and** the per-host counter is `< maxRequestsPerHost`. The per-host counter is an `AtomicInteger` shared by all `AsyncCall`s with the same `url.host` — note **host only**: scheme, port and path are not part of the key, so `https://api.example.com` and `http://api.example.com:8080` share a budget.

Two behaviours catch people out:

1. **Synchronous calls are not subject to `maxRequests`.** `execute()` registers in `runningSyncCalls` and runs immediately on the caller's thread. Only `enqueue()` is throttled. Retrofit `suspend` functions use `enqueue`, so they *are* throttled; a blocking `Call<T>.execute()` on your own thread pool is not.
2. **WebSockets consume dispatcher slots.** `RealWebSocket` enqueues its connection call.

`idleCallback` fires when both running collections empty — useful for tests and for "wait until networking is quiescent" instrumentation.

### 5 · Example

```kotlin
// The measurement that ends the argument: are calls queued, or is the server slow?
class DispatcherProbe(private val dispatcher: Dispatcher) {
    fun snapshot() = buildString {
        append("running=").append(dispatcher.runningCallsCount())
        append(" queued=").append(dispatcher.queuedCallsCount())
        append(" perHostLimit=").append(dispatcher.maxRequestsPerHost)
        // queuedCallsCount() > 0 with a fast network means you are hitting the admission limit.
    }
}

// Raising the limit is legitimate ONLY when the host is HTTP/2 and the server agrees.
// Do it on a derived client so it applies to the image traffic and not to the API traffic.
val imageDispatcher = Dispatcher().apply {
    maxRequests = 64
    maxRequestsPerHost = 12   // measured against the CDN's documented limits, not guessed
}
val imageClient = apiClient.newBuilder()
    .dispatcher(imageDispatcher)          // separate admission policy…
    .build()                              // …but note: newBuilder() would otherwise share it

// Deterministic tests: block until all networking settles.
suspend fun awaitIdle(dispatcher: Dispatcher) = suspendCancellableCoroutine { cont ->
    dispatcher.idleCallback = Runnable { if (cont.isActive) cont.resume(Unit) }
    if (dispatcher.runningCallsCount() == 0 && dispatcher.queuedCallsCount() == 0) {
        dispatcher.idleCallback = null
        if (cont.isActive) cont.resume(Unit)
    }
}
```

### 6 · ⚠️ Caveats & gotchas
- **Raising `maxRequestsPerHost` without checking the server is how you cause your own 429 storm.** Measure server-side p99 under the new concurrency before shipping.
- Calls waiting in `readyAsyncCalls` are **not yet started**, so their `connectTimeout` and `readTimeout` have not begun. Only `callTimeout` covers queue time — a queued call with no `callTimeout` can wait indefinitely.
- The unbounded executor means a bug that enqueues thousands of calls creates thousands of *queued* calls (cheap) but, if you also raise `maxRequests`, thousands of *threads* (not cheap: ~1 MB of stack reservation each).
- A blocking application interceptor (token refresh, disk read, `runBlocking` on a `Mutex`) holds a dispatcher slot for its whole duration. Five of those to the same host deadlock that host.
- Image loading and API calls sharing one client share the per-host budget. If your images and your API are on the same host, a scrolling list can starve your API calls.
- `Dispatcher` is shared by `newBuilder()`-derived clients unless you explicitly set a new one.

### 7 · 🧠 Misconceptions
- *"64 and 5 are thread-pool sizes."* They are admission limits. The pool is unbounded.
- *"HTTP/2 removes the per-host limit."* It removes the need for many *connections*; the dispatcher still admits only 5 concurrent calls per host by default.
- *"`Dispatchers.IO` controls my OkHttp concurrency."* `Dispatchers.IO` bounds the coroutines that *call into* OkHttp. Once `enqueue()` happens, OkHttp's own dispatcher decides. Two independent limits, frequently confused.
- *"Queued calls will time out and free the queue."* Not unless `callTimeout` is set.
- *"Cancelling the coroutine drains the queue."* It does cancel the underlying `Call`, which removes it from the ready queue — but only if the cancellation actually propagates; a `Call<T>.execute()` on a plain thread ignores coroutine cancellation entirely.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Safe by default | Apps that never touch it do not DDoS their own backend |
| ✅ Cheap queuing | A queued `AsyncCall` is one small object; no thread is parked |
| ✅ Per-client tuning | `newBuilder()` + a fresh `Dispatcher` isolates image traffic from API traffic |
| ❌ Invisible | Nothing logs "your call is queued"; it just looks like latency |
| ❌ Wrong for some workloads | A media app fetching 30 thumbnails from one CDN is throttled by a browser-era default |
| ❌ Asymmetric | Sync and async calls obey different rules |
| ❌ Unbounded threads | Raising `maxRequests` raises thread count 1:1 |

### 9 · 🎯 When to use / avoid

| Situation | Action |
|---|---|
| Typical app, mixed traffic | Leave defaults; set `callTimeout` so queue time is bounded |
| Image grid from a CDN | Separate client via `newBuilder().dispatcher(…)`, raise per-host to a measured value |
| Backend is HTTP/1.1 behind a small connection pool | **Lower** the limits — queuing on the client beats 502s from the server |
| Need strict ordering or single-flight | Do it in your repository with a `Mutex`/`Semaphore`; the dispatcher gives no ordering guarantee |
| Bulk background sync | WorkManager + a modest per-host limit; do not race foreground traffic |

### 10 · 🔍 How to observe it
- Poll `runningCallsCount()` / `queuedCallsCount()` on a debug timer and log it — queued > 0 with a healthy network is the diagnosis.
- `EventListener.callStart` → `connectionAcquired` gap: a long gap with no `dnsStart` means the call sat in the ready queue.
- Thread dumps show `OkHttp Dispatcher` threads; their count approximates concurrent admitted calls.
- Server access logs: if concurrency plateaus at exactly 5 per client, you have found it.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/calls.md>
- <https://github.com/square/okhttp/blob/master/docs/features/events.md>
- <https://github.com/square/okhttp>

---

## Timeouts & retries

🔴 **Hard rule:** if you set only `readTimeout`, your call has no upper bound.

### 1 · In one line
OkHttp's `connect`/`read`/`write` timeouts each bound a *phase* and reset on progress; only `callTimeout` bounds the entire call including DNS, queueing, redirects and body transfer — and it is **off by default**.

### 2 · The problem it solves
"Nothing happened for two minutes and then the spinner disappeared" is a mobile-specific failure. Networks do not fail cleanly; they stall. A socket that delivers one byte every nine seconds satisfies a 10-second read timeout forever. A request that redirects four times, each taking 8 seconds, satisfies every per-phase timeout and takes 32 seconds. Without a whole-call bound, "timeout" is a property of the *slowest single operation*, not of the user's wait.

### 3 · Why it was designed this way
Per-phase timeouts come from the socket API: `SO_TIMEOUT` bounds a single `read()`. Okio models this faithfully with `Timeout` objects attached to each `Source`/`Sink`. That is the honest primitive — but it is a transport concept, and users experience calls. `callTimeout` was added later as an explicit, opt-in wall-clock bound implemented with a scheduled cancellation on the `AsyncTimeout` watchdog. It defaults to 0 (disabled) because turning it on retroactively would have broken legitimate long-poll and large-upload use cases.

### 4 · 🏗️ How it works internally

| Timeout | Default | Bounds | Resets on |
|---|---|---|---|
| `connectTimeout` | 10 s | TCP connect **and** the TLS handshake for one route attempt | Each new route attempt gets a fresh budget |
| `readTimeout` | 10 s | A single read from the socket | **Every byte received** |
| `writeTimeout` | 10 s | A single write to the socket | **Every byte sent** |
| `callTimeout` | **0 = none** | `newCall()` → response body fully consumed, including DNS, queue time, all redirects, all retries | Never |
| `pingInterval` | 0 = off | HTTP/2 and WebSocket keep-alive pings; a missed pong fails the connection | — |

Because `connectTimeout` applies **per route attempt**, a host with four addresses and a broken network can spend up to ~4 × `connectTimeout` before failing — another reason `callTimeout` is not optional.

**Retries.** `retryOnConnectionFailure` is `true` by default, and `RetryAndFollowUpInterceptor` implements it. It retries *transport* failures, not application failures:

- Route/connect failures → try the next route.
- A pooled connection that turned out to be dead → reconnect and resend.
- HTTP/2 `REFUSED_STREAM` → resend (the server explicitly says it did not process the request).
- HTTP `408 Request Timeout` and `503` with `Retry-After: 0` → follow up.
- 3xx redirects and 401/407 challenges → follow up, bounded by `MAX_FOLLOW_UPS = 20`.

It never retries a 5xx that isn't in that list, and it never retries because the response body was bad. Application-level retry is your job.

**The idempotency hazard.** A retried request whose body was already partially written is only resent if the `RequestBody` is replayable (`isOneShot() == false`). But the deeper problem is semantic: when a connection dies after the server committed a `POST /payments` and before the response reached the client, the client cannot distinguish that from "the server never saw it". Retrying creates a duplicate charge. The only correct fix is server-supported **idempotency keys** — a client-generated key stored *before* the first attempt and resent unchanged on every retry, so the server collapses duplicates.

**`EventListener`** is the measurement API. One listener instance per call (via `EventListener.Factory`) so you can hold per-call state without synchronisation; a listener set with `eventListener(...)` instead is shared across all calls and **must** be thread-safe. Callbacks cover `callStart`, `proxySelectStart/End`, `dnsStart/End`, `connectStart`, `secureConnectStart/End`, `connectEnd/Failed`, `connectionAcquired/Released`, `requestHeadersStart/End`, `requestBodyStart/End`, `responseHeadersStart/End`, `responseBodyStart/End`, `cacheHit`/`cacheMiss`/`cacheConditionalHit`, `canceled`, `callEnd`/`callFailed`.

### 5 · Example

```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(10.seconds.toJavaDuration())
    .readTimeout(10.seconds.toJavaDuration())
    .writeTimeout(10.seconds.toJavaDuration())
    .callTimeout(30.seconds.toJavaDuration())   // ← the one people forget
    .retryOnConnectionFailure(true)
    .build()

// Idempotency key generated ONCE and persisted, so every retry — including one after
// process death — carries the same key. Generating it inside the retry loop is the bug.
suspend fun submitPayment(draft: PaymentDraft): PaymentResult {
    val key = draft.idempotencyKey                       // stored with the draft in Room
    repeat(MAX_ATTEMPTS) { attempt ->
        try {
            val response = api.createPayment(idempotencyKey = key, body = draft.toRequest())
            when {
                response.isSuccessful -> return PaymentResult.Ok(response.body()!!)
                response.code() in 500..599 -> Unit       // fall through to backoff
                else -> return PaymentResult.Rejected(response.code())
            }
        } catch (e: IOException) {
            if (attempt == MAX_ATTEMPTS - 1) throw e
        }
        // Full jitter: random within the window, not "backoff plus a bit of noise".
        val window = min(MAX_BACKOFF_MS, BASE_MS shl attempt)
        delay(Random.nextLong(window))
    }
    error("unreachable")
}

// Per-phase timings for the p99 investigation you will eventually have to do.
class MetricsEventListener(private val call: Call, private val sink: NetworkMetrics) : EventListener() {
    private var dnsStartNs = 0L
    private var connectStartNs = 0L
    private var headersStartNs = 0L

    override fun dnsStart(call: Call, domainName: String) { dnsStartNs = System.nanoTime() }
    override fun dnsEnd(call: Call, domainName: String, inetAddressList: List<InetAddress>) {
        sink.dns(System.nanoTime() - dnsStartNs)
    }
    override fun connectStart(call: Call, address: InetSocketAddress, proxy: Proxy) {
        connectStartNs = System.nanoTime()
    }
    override fun connectEnd(call: Call, address: InetSocketAddress, proxy: Proxy, protocol: Protocol?) {
        sink.connect(System.nanoTime() - connectStartNs, protocol)
    }
    override fun responseHeadersStart(call: Call) { headersStartNs = System.nanoTime() }
    override fun responseHeadersEnd(call: Call, response: Response) {
        sink.timeToFirstByte(System.nanoTime() - headersStartNs, response.code)
    }
    override fun callFailed(call: Call, ioe: IOException) { sink.failure(ioe.javaClass.simpleName) }
}
```

### 6 · ⚠️ Caveats & gotchas
- `callTimeout` cancels the call; the caller sees `InterruptedIOException` with the message `timeout`, **not** `SocketTimeoutException`. Error-mapping code that only catches `SocketTimeoutException` will misclassify it.
- A long-poll or SSE endpoint needs `readTimeout(0)` (infinite) or a large value, and must **not** inherit a short `callTimeout`. Derive a separate client with `newBuilder()`.
- `retryOnConnectionFailure(true)` plus a non-idempotent POST plus a replayable body equals possible duplicate side effects. Either use idempotency keys or set `retryOnConnectionFailure(false)` on a dedicated client for write endpoints.
- Retrying on `HttpException` for a 5xx without backoff turns a partial outage into a self-inflicted DDoS. Always jitter.
- `EventListener` callbacks run on OkHttp's threads; doing I/O or acquiring contended locks in them adds latency to every call.
- Timeouts do not cover the parser. A 20 MB JSON body that arrives fast and parses for 3 seconds is inside every timeout and still janks the app.

### 7 · 🧠 Misconceptions
- *"`readTimeout` is the request timeout."* It is the maximum gap between bytes. A trickle keeps it alive forever.
- *"Retries make the app resilient."* Retries make the app resilient **and** make the backend's bad day worse. Backoff with full jitter and a retry budget are part of the feature, not an optimisation.
- *"Exponential backoff means `base * 2^n` exactly."* That synchronises every client to the same retry instants. Full jitter — `random(0, min(cap, base * 2^n))` — is what actually decorrelates clients.
- *"OkHttp retries 500s."* It does not, except the specific `408`/`503 Retry-After` follow-ups.
- *"Cancelling a coroutine cancels a running parse."* It cancels the `Call`; a converter already running on a thread finishes unless it checks for cancellation.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Honest primitives | Per-phase timeouts map exactly to socket behaviour |
| ✅ `callTimeout` | One line gives a real user-visible bound |
| ✅ `EventListener` | Free, payload-safe, production-safe telemetry |
| ❌ Bad default | `callTimeout = 0` means most apps have no whole-call bound |
| ❌ Retry safety is manual | The library cannot know whether your POST is idempotent |
| ❌ Exception taxonomy | `InterruptedIOException` vs `SocketTimeoutException` vs `ConnectException` all reach the UI as "network error" unless you map them |

### 9 · 🎯 When to use / avoid

| Need | Setting |
|---|---|
| Interactive request behind a spinner | `callTimeout` 15–30 s; shorter than the user's patience |
| Large upload/download | Long or zero `callTimeout`, keep `write`/`read` timeouts; report progress instead |
| Long-poll / SSE / WebSocket | `readTimeout(0)`, `pingInterval` 30–60 s, no `callTimeout` |
| Payment or any write | Idempotency key + `retryOnConnectionFailure(false)` on that client, or server-side dedupe |
| Deferred bulk sync | WorkManager's `BackoffPolicy.EXPONENTIAL` — see [Connectivity & resilience](#connectivity--resilience) |
| Blanket "retry 3 times" in an interceptor | Avoid; it hides real failures and multiplies load |

### 10 · 🔍 How to observe it
- Histogram `dnsEnd-dnsStart`, `connectEnd-connectStart`, `responseHeadersStart-requestHeadersEnd` (TTFB) and `callEnd-callStart` from `EventListener`. Whichever tail is fat is your problem.
- Count `callFailed` by exception class — `InterruptedIOException` is *your* timeout, `SocketTimeoutException` is a phase timeout, `UnknownHostException` is DNS.
- Emulator/device network throttling plus a `MockWebServer` `SocketPolicy` reproduces stalls deterministically in tests.
- Server access logs cross-referenced with an idempotency key reveal how many retries actually reach the backend.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/calls.md>
- <https://github.com/square/okhttp/blob/master/docs/features/events.md>
- <https://github.com/square/okio>
- <https://developer.android.com/topic/performance/network-xfer>

---

## HTTP caching

🟠 **Useful for transport. Wrong for offline.** The distinction decides your whole data layer.

### 1 · In one line
OkHttp's `Cache` is an RFC-compliant HTTP cache over a `DiskLruCache`, keyed by URL, driven entirely by server headers — which makes it excellent at eliminating redundant bytes and useless as a source of truth.

### 2 · The problem it solves
Mobile apps re-request the same resources constantly: the same config JSON on every cold start, the same avatar on every screen, the same list on every pull-to-refresh. Without a cache, each of those is a full round trip. With HTTP caching, an unchanged resource costs either zero bytes (fresh) or a ~200-byte conditional request and a `304 Not Modified` (stale but valid).

### 3 · Why it was designed this way
HTTP caching is a **shared, standardised contract** between server and client. The server knows how long its data stays valid; the client knows nothing. Putting freshness in headers means CDNs, proxies, browsers and mobile clients all agree without app-specific code. OkHttp implements the standard rather than inventing a policy, which is exactly right for transport — and exactly why it cannot serve as an app's offline model, since the standard has no concept of *your* entities.

### 4 · 🏗️ How it works internally

`Cache(directory: File, maxSize: Long)` wraps a `DiskLruCache` on an Okio `FileSystem`. Each entry stores two "files": metadata (URL, request method, varied request headers, response code, response headers, TLS handshake, timestamps) and the body. **Only `GET` responses are cached**; other methods invalidate matching entries instead.

`CacheInterceptor` asks `CacheStrategy.Factory` for a decision, producing a pair:

| `networkRequest` | `cacheResponse` | Meaning |
|---|---|---|
| `null` | non-null | **Fresh hit** — return from disk, never touch the network |
| non-null (with `If-None-Match`/`If-Modified-Since`) | non-null | **Conditional** — revalidate; a `304` reuses the stored body and merges headers |
| non-null | `null` | **Miss** — normal network fetch, store if cacheable |
| `null` | `null` | `only-if-cached` with nothing stored → synthetic `504 Unsatisfiable Request` |

Freshness comes from `Cache-Control: max-age`, `Expires`, or a heuristic based on `Last-Modified`. Validators are `ETag` (→ `If-None-Match`) and `Last-Modified` (→ `If-Modified-Since`). `Vary` headers are honoured: a response varying on `Accept-Language` stores one entry per language and matches on the varied request headers.

Client-side directives you actually use:

- `CacheControl.FORCE_CACHE` — `only-if-cached, max-stale=Int.MAX_VALUE`: never hit the network, return `504` if nothing is stored.
- `CacheControl.FORCE_NETWORK` — `no-cache`: always revalidate.
- `CacheControl.Builder().maxStale(7, TimeUnit.DAYS).build()` — accept stale data up to a bound.

Because `CacheInterceptor` sits *below* application interceptors and *above* network interceptors, response-rewriting to fix a server that forgot `Cache-Control` must be done in a **network** interceptor — an application interceptor runs after the caching decision is already made.

### 5 · Example

```kotlin
val cache = Cache(directory = File(context.cacheDir, "http"), maxSize = 20L * 1024 * 1024)

val client = OkHttpClient.Builder()
    .cache(cache)
    // The server sends no Cache-Control on a config endpoint we know is stable for 10 minutes.
    // This MUST be a network interceptor: CacheInterceptor has already run by the time an
    // application interceptor sees the response.
    .addNetworkInterceptor { chain ->
        val response = chain.proceed(chain.request())
        if (chain.request().url.encodedPath == "/v1/config" &&
            response.header("Cache-Control") == null
        ) {
            response.newBuilder()
                .header("Cache-Control", "max-age=600")
                .build()
        } else {
            response
        }
    }
    .build()

// Explicit per-request policy, e.g. rendering a screen instantly then refreshing.
suspend fun config(preferCache: Boolean): Config {
    val request = Request.Builder()
        .url("https://api.example.com/v1/config")
        .cacheControl(if (preferCache) CacheControl.FORCE_CACHE else CacheControl.FORCE_NETWORK)
        .build()
    client.newCall(request).execute().use { response ->
        if (response.code == 504) return config(preferCache = false)   // nothing cached
        return json.decodeFromString(response.body!!.string())
    }
}

// Distinguishing what actually happened — essential for measuring hit rate.
fun Response.cacheOutcome(): String = when {
    networkResponse == null && cacheResponse != null -> "fresh-hit"
    networkResponse?.code == 304 -> "conditional-hit"
    cacheResponse == null && networkResponse != null -> "miss"
    else -> "unknown"
}
```

### 6 · ⚠️ Caveats & gotchas
- **Two `Cache` instances on one directory corrupt it.** One `Cache` per directory per process, and never across processes (`:remote` service processes included).
- Responses to authenticated requests are frequently marked `private`/`no-store` by the server — so the endpoints you most want cached are often the ones that aren't.
- The cache is **not encrypted**. Cached response bodies sit in `cacheDir` in plaintext. Anything sensitive needs `Cache-Control: no-store` from the server, or a `CacheControl` on the request, or encrypted app-level storage.
- Rewriting `Cache-Control` to cache something the server said not to cache is a correctness *and* privacy decision, not an optimisation. Do it for `/config`, never for `/me`.
- `cacheDir` is reclaimable by the system at any time. A cache-only design can be empty at the worst moment.
- Query-string cache-busting (`?t=…`) defeats the cache entirely — every URL is a distinct key.
- Coil 3 **does not respect cache-control headers by default** for its own disk cache; that is a deliberate change from Coil 2. See [Coil 3](#coil-3-).

### 7 · 🧠 Misconceptions
- *"The HTTP cache gives me offline mode."* It gives you *some* URLs that *may* still be stored, with no query capability, no partial updates, no observability, no relationships, and LRU eviction you don't control. Offline is a **database** feature.
- *"`FORCE_CACHE` + `max-stale` is basically a repository."* You cannot ask it "give me the 20 most recent unread items"; you can only ask "do you have exactly this URL".
- *"304 responses are free."* They cost a full round trip — DNS/connect are usually pooled away, but the request/response exchange happens. On a 300 ms RTT link, a conditional hit is still 300 ms.
- *"Adding a `Cache` makes things faster automatically."* Without server `Cache-Control`/`ETag`, OkHttp's heuristic freshness rarely applies and the hit rate is near zero.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Bytes saved | A fresh hit is 0 bytes and 0 RTT; a conditional hit is ~200 bytes |
| ✅ Zero app code | Works for every endpoint at once, including images and third-party SDK traffic on the same client |
| ✅ Standards-based | The same headers work for CDNs and browsers |
| ❌ Not queryable | URL-keyed blob store; no joins, no filters, no ordering |
| ❌ Not observable | No `Flow` of changes; UI cannot react to cache updates |
| ❌ Not encrypted | Plaintext in `cacheDir` |
| ❌ Server-dependent | Zero control if the backend sends no cache headers |
| ❌ Disk cost | Counts against app storage; competes with image disk caches |

### 9 · 🎯 When to use / avoid

| Requirement | Use |
|---|---|
| Reduce repeat bytes for static/semi-static endpoints | OkHttp `Cache` — the correct tool |
| App must work with no network, showing real data | **Room as source of truth**; see [11 · Data & Persistence](11-data-and-persistence.md) |
| UI must update reactively when data changes | Room + `Flow`, not HTTP caching |
| Images | The image loader's own `DiskCache` (Coil/Glide), which is size-and-key aware |
| Video / audio streaming (HLS, DASH, MP4 byte-range, Reels/TikTok prefetch) | Media3 `SimpleCache` + `CacheDataSource.Factory` over `OkHttpDataSource.Factory` (OkHttp `Cache` cannot serve partial `206` byte ranges); see [28 · Media Playback, ExoPlayer (Media3) & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) |
| Auth-scoped personal data | Neither — store it deliberately, encrypted, with a logout wipe |
| A single small config blob | HTTP cache, or DataStore if you need it to survive `cacheDir` clearing |

### 10 · 🔍 How to observe it
- `cache.hitCount()`, `cache.networkCount()`, `cache.requestCount()` — the three numbers that tell you whether caching is doing anything at all.
- `EventListener.cacheHit` / `cacheMiss` / `cacheConditionalHit` for per-call attribution.
- `response.cacheResponse` / `response.networkResponse` (see `cacheOutcome()` above).
- `curl -I` against your endpoint to see whether the server actually emits `Cache-Control`/`ETag`.
- Android Studio **Network Inspector** shows which requests hit the network.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/caching.md>
- <https://github.com/square/okhttp/blob/master/docs/features/interceptors.md>
- <https://developer.android.com/topic/performance/network-xfer>

---

## Authentication & token refresh

🔴 **The concurrent-401 stampede is the single most common production auth bug in Android.** It logs users out at random and is nearly impossible to reproduce on one device.

### 1 · In one line
Use an **`Interceptor`** to attach the current token proactively and an **`Authenticator`** to react to a `401` challenge — and guard the refresh with a `Mutex` plus a "did someone already refresh?" check, or N concurrent 401s become N refreshes and a rotated refresh-token logout.

### 2 · The problem it solves
Access tokens expire mid-session. The naive fix — "check expiry before each request, refresh if needed" — fails because clocks skew, because the server may reject a token you believe is valid, and because it serialises every request behind an expiry check. The naive *reactive* fix — "catch 401, refresh, retry" in an interceptor — fails because it recurses (the refresh call itself gets a 401), and because when six requests are in flight, all six get a 401 at the same instant.

With refresh-token rotation (the norm for OAuth 2 public clients), the second concurrent refresh presents a refresh token that the first refresh just invalidated. The server responds `invalid_grant`, the client interprets that as "session dead", and the user is logged out — during normal use, on a good network, unreproducibly.

### 3 · Why it was designed this way
OkHttp separates the two because they answer different questions. An `Interceptor` answers *"what headers should this request carry?"* and runs on every request. An `Authenticator` answers *"the server rejected this; can you produce a request that will succeed?"* and is invoked by `RetryAndFollowUpInterceptor` only on `401` (or `407` for proxies). Because the `Authenticator` is part of the follow-up machinery, its returned `Request` is retried by OkHttp itself, on the same call, with `priorResponse` linked — which gives you a built-in loop counter.

### 4 · 🏗️ How it works internally

```mermaid
sequenceDiagram
    participant C as Coroutine A/B/C
    participant I as AuthHeaderInterceptor
    participant S as Server
    participant A as TokenAuthenticator
    participant M as Mutex
    C->>I: request
    I->>S: Authorization: Bearer <expired>
    S-->>I: 401
    Note over A: RetryAndFollowUpInterceptor invokes Authenticator
    A->>M: withLock (A wins, B and C block)
    A->>S: POST /oauth/token (refresh)
    S-->>A: new access + rotated refresh
    A->>M: release
    Note over A: B and C enter, see stored token != the one they sent → reuse it, no second refresh
    A-->>S: retry with new token
    S-->>C: 200
```

Key mechanics:

- `Authenticator.authenticate(route: Route?, response: Response): Request?` — return `null` to give up (OkHttp then returns the `401` to the caller).
- It is called on an OkHttp **background** thread, synchronously. `runBlocking` inside it is acceptable — you are already off the main thread — but it occupies a dispatcher slot for the duration.
- **Loop breaking** uses `response.priorResponse`: walk the chain and count how many prior responses exist. If the count exceeds a small bound, return `null`. Without this, a server that returns `401` even for a fresh token produces up to `MAX_FOLLOW_UPS` (20) refreshes per call.
- **Single-flight** uses a `Mutex`. The critical detail is the check *inside* the lock: compare the token that the failed request actually sent (`response.request.header("Authorization")`) with the token currently in the store. If they differ, someone else already refreshed while you waited — reuse theirs and return immediately.
- The refresh call itself must **not** go through the same `Authenticator` or the same auth `Interceptor`, or a failing refresh triggers a refresh. Use a separate, derived `OkHttpClient` (via `newBuilder()`, so pooling is preserved) with no authenticator.

### 5 · Example

```kotlin
/**
 * Single-flight token refresh. Every element here is load-bearing:
 *  - Mutex: only one refresh at a time.
 *  - The staleness check inside the lock: waiters do not refresh again.
 *  - responseCount: breaks 401 loops when the server rejects even fresh tokens.
 *  - refreshClient: a derived client with NO authenticator, so refresh cannot recurse.
 */
class TokenAuthenticator(
    private val tokenStore: TokenStore,
    private val refreshApi: RefreshApi,
    private val onSessionExpired: () -> Unit,
) : Authenticator {

    private val refreshMutex = Mutex()

    override fun authenticate(route: Route?, response: Response): Request? {
        // 1. Break loops: >2 prior 401s on this call means refreshing is not the answer.
        if (responseCount(response) > 2) {
            onSessionExpired()
            return null
        }

        // 2. What token did the request that just failed actually use?
        val failedToken = response.request.header("Authorization")
            ?.removePrefix("Bearer ")
            ?: return null   // request was unauthenticated; a 401 here is a server/API problem

        val newToken = runBlocking {
            refreshMutex.withLock {
                // 3. THE GUARD. While we waited for the lock another thread may have refreshed.
                //    If the stored token already differs from the one that failed, reuse it.
                val current = tokenStore.accessToken()
                if (current != null && current != failedToken) return@withLock current

                // 4. We are the single flight. Perform the refresh.
                val refreshToken = tokenStore.refreshToken() ?: return@withLock null
                when (val result = refreshApi.refresh(refreshToken)) {
                    is RefreshResult.Success -> {
                        tokenStore.save(result.access, result.refresh)  // rotation-safe: store both
                        result.access
                    }
                    is RefreshResult.Invalid -> {          // invalid_grant → session really is dead
                        tokenStore.clear()
                        onSessionExpired()
                        null
                    }
                    is RefreshResult.Transient -> null     // 5xx or network failure: fail this call, keep the session
                }
            }
        } ?: return null

        return response.request.newBuilder()
            .header("Authorization", "Bearer $newToken")
            .build()
    }

    private fun responseCount(response: Response): Int {
        var count = 1
        var prior = response.priorResponse
        while (prior != null) { count++; prior = prior.priorResponse }
        return count
    }
}

// Wiring. Note the refresh client is DERIVED, so it shares the pool but has no authenticator.
@Provides @Singleton
fun authenticatedClient(
    base: OkHttpClient,
    tokenStore: TokenStore,
    onSessionExpired: SessionExpiredHandler,
): OkHttpClient {
    val refreshApi = Retrofit.Builder()
        .baseUrl(AUTH_BASE_URL)
        .client(base.newBuilder().build())      // no authenticator, no auth interceptor
        .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
        .build()
        .create(RefreshApi::class.java)

    return base.newBuilder()
        .addInterceptor(AuthHeaderInterceptor(tokenStore))   // proactive: attach current token
        .authenticator(TokenAuthenticator(tokenStore, refreshApi, onSessionExpired::invoke))
        .build()
}
```

### 6 · ⚠️ Caveats & gotchas
- Without the staleness check inside the lock, the `Mutex` only *serialises* the stampede — you still perform N refreshes, just one after another, and rotation still kills you. **The check is the fix; the mutex only makes the check meaningful.**
- The `Authenticator` runs while holding a dispatcher slot. If the refresh endpoint is on the same host and five calls are simultaneously refreshing, you can exhaust `maxRequestsPerHost = 5` and deadlock. The staleness check keeps concurrent refreshes to one, which is also what prevents this.
- `Authenticator` is **not** called for `403`. Many APIs return `403` for an expired token; if yours does, you need an interceptor-based path instead — and then you must implement loop-breaking yourself.
- Distinguish `invalid_grant` (session genuinely dead → log out) from a `5xx`/network failure during refresh (transient → fail the call, keep the session). Treating the latter as logout signs users out during backend incidents.
- Token storage must survive process death and be cleared on logout. `androidx.security:security-crypto` is deprecated — use Proto DataStore with Tink/Keystore. See [23 · Authentication & Identity](23-authentication-and-identity.md).
- Never attach the `Authorization` header to `@Url` requests pointing at third-party CDNs — tag such requests and skip them in the interceptor.

### 7 · 🧠 Misconceptions
- *"An interceptor that catches 401 and retries is the same thing."* It recurses (the refresh call gets a 401 too), it has no `priorResponse` chain to bound the loop, and it must reimplement the retry that OkHttp already does.
- *"`@Synchronized` on the authenticate method solves the race."* It serialises, but every waiter still refreshes when it gets in. And it blocks OkHttp threads rather than suspending.
- *"Checking token expiry before each request avoids all of this."* Clock skew, server-side revocation and mid-flight expiry all still produce 401s. Proactive refresh is an optimisation on top of reactive handling, never a replacement.
- *"The `Authenticator` retries for me, so I don't need retry logic."* It retries the *authenticated* request once per follow-up. It does nothing for 5xx or network failures.
- *"Ktor's `Auth` plugin removes the problem."* It moves it. Verify your Ktor version's `refreshTokens` concurrency behaviour before assuming it de-duplicates.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Correctness | `Authenticator` + mutex + staleness check is the known-correct pattern; it survives 6 concurrent 401s |
| ✅ Transparent | Callers never see a 401; the retry happens inside the same `Call` |
| ✅ Bounded | `priorResponse` gives a free, reliable loop counter |
| ❌ Blocking | `runBlocking` on an OkHttp thread; a slow auth server holds a dispatcher slot |
| ❌ Two mechanisms | Interceptor *and* authenticator must stay in sync about the header name and the token source |
| ❌ Untestable by accident | The bug only appears with ≥2 concurrent expired-token requests — you must write that test deliberately |

### 9 · 🎯 When to use / avoid

| Situation | Approach |
|---|---|
| The server returns `401` for a bearer token | `Interceptor` (attach) + `Authenticator` (refresh) — the standard |
| Server returns `403` for expiry | Interceptor-based refresh with your own loop guard; push back on the API design |
| API key / HMAC signing, no expiry | Interceptor only; there is nothing to refresh |
| Proxy authentication | `proxyAuthenticator(...)`, driven by `407` |
| Refresh must show UI (re-consent, MFA) | Do **not** do it in the `Authenticator`; fail the call and route to an app-level session state machine |
| Multiple backends with different tokens | One client per auth domain, derived with `newBuilder()`; do not multiplex tokens in one authenticator |

### 10 · 🔍 How to observe it
- Instrument the refresh call itself: count refreshes per session. A healthy app refreshes roughly once per access-token lifetime; a stampede shows as bursts of 3–10.
- Log `responseCount(response)` — a value > 1 means a refresh did not fix the 401.
- Correlate `invalid_grant` responses with logout events; a spike means rotation is racing.
- Test with `MockWebServer`: enqueue `401, 401, 401` then a token response, fire three concurrent requests, and assert the refresh endpoint was hit **exactly once**. This is the test that catches the bug.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/interceptors.md>
- <https://github.com/square/okhttp/blob/master/docs/features/calls.md>
- <https://ktor.io/docs/client-auth.html>
- [23 · Authentication & Identity](23-authentication-and-identity.md) — token storage, passkeys, Credential Manager

---

## TLS & certificate pinning 🟠

🟠 **A judgement call that is frequently misapplied.** Pinning has bricked more apps than it has saved.

### 1 · In one line
For apps targeting API 24+, Android does not trust user-installed CAs by default; `networkSecurityConfig` expresses trust policy declaratively with an expiry-based safety valve, and OkHttp's `CertificatePinner` adds a stricter, expiry-less constraint on top of normal chain validation — which is precisely why it is an operational hazard.

### 2 · The problem it solves
TLS trusts ~100+ root CAs. Any one of them can issue a certificate for your domain. Historically some did — through compromise (DigiNotar, 2011), through misissuance, or through corporate/state middleboxes deliberately installed in the trust store. For an app handling payments or health data, "any CA on earth can impersonate my backend" is a real threat. Pinning narrows trust to keys you actually control.

### 3 · Why it was designed this way
Android's answer came in two layers.

**Platform layer (API 24+):** apps targeting Nougat or later do **not** trust user-added CAs by default. This was a deliberate breaking change — it killed casual MITM of third-party apps, and it broke every developer's Charles proxy setup, which is why `<debug-overrides>` exists and applies only when the APK is debuggable.

**Declarative layer:** `network_security_config.xml` puts trust policy in a resource rather than in code, so it is reviewable, per-domain, and inspectable by security tooling. It includes `expiration` on a `<pin-set>` — pins **stop being enforced** after that date. That fail-open behaviour is a feature: it converts "app permanently bricked" into "app temporarily unpinned".

**Library layer:** `CertificatePinner` is code, applies to one `OkHttpClient`, and has **no expiry**. More precise, more dangerous.

### 4 · 🏗️ How it works internally

A pin is `sha256/` + base64 of the SHA-256 of the certificate's **Subject Public Key Info** (SPKI), not of the certificate itself. Pinning the key rather than the cert means a renewal that reuses the key does not break the pin.

Verification order matters: OkHttp runs the platform `X509TrustManager` **first** (full chain validation, hostname verification, revocation as configured), and only then checks that at least one certificate in the validated chain matches a pin. Pinning is an **additional** constraint — it cannot make an invalid chain valid.

A pin may target any element of the chain:

| Pin target | Rotation risk | Notes |
|---|---|---|
| Leaf certificate key | **Highest** — breaks on every key change | Only with an explicit rotation runbook |
| Intermediate CA | Moderate | Survives leaf renewals; breaks if your CA changes intermediates (they do, without notice) |
| Root CA | Lowest | Narrows trust from ~100 CAs to 1 — most of the benefit, little of the risk |

`network_security_config.xml` supports `<base-config>` and per-`<domain-config>` overrides, `cleartextTrafficPermitted`, `<trust-anchors>` (`system`, `user`, or a bundled `@raw/…` certificate), `<pin-set expiration="YYYY-MM-DD">` and `<debug-overrides>`. Cleartext HTTP has been disallowed by default since `targetSdk` 28; `NetworkSecurityPolicy.getInstance().isCleartextTrafficPermitted` reports the effective policy at runtime.

### 5 · Example

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors><certificates src="system" /></trust-anchors>
    </base-config>

    <domain-config>
        <domain includeSubdomains="true">api.example.com</domain>
        <!-- expiration is the safety valve CertificatePinner does not have:
             after this date pins stop being enforced instead of bricking clients. -->
        <pin-set expiration="2027-06-30">
            <pin digest="SHA-256">k3aPZ9y1Wl0mV5Yy1lQ0m4mHhOQ4mQd0fWJZ1p2b3c4=</pin>  <!-- current -->
            <pin digest="SHA-256">Q1x9bZ8v0aA2sD3fG4hJ5kL6mN7pQ8rS9tU0vW1xY2z=</pin>  <!-- BACKUP: next key,
                 generated and pinned BEFORE it is deployed. Shipping one pin is how apps brick. -->
        </pin-set>
    </domain-config>

    <!-- Applies ONLY to debuggable builds. Charles/Proxyman need this. -->
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />
            <certificates src="system" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

```kotlin
// The OkHttp equivalent. Note: no expiry, so this is the higher-risk option.
val pinner = CertificatePinner.Builder()
    .add("api.example.com", "sha256/k3aPZ9y1Wl0mV5Yy1lQ0m4mHhOQ4mQd0fWJZ1p2b3c4=")
    .add("api.example.com", "sha256/Q1x9bZ8v0aA2sD3fG4hJ5kL6mN7pQ8rS9tU0vW1xY2z=")  // backup
    .build()

val client = OkHttpClient.Builder()
    .certificatePinner(if (remoteConfig.pinningEnabled) pinner else CertificatePinner.DEFAULT)
    //                    ^ the kill switch. Pinning without one is a bet you cannot unwind.
    .build()

// Discovering the real pins: OkHttp's failure message contains the chain's actual pins.
// Deliberately pin a wrong value once, run the request, and read them out of the exception:
//   javax.net.ssl.SSLPeerUnverifiedException: Certificate pinning failure!
//     Peer certificate chain:
//       sha256/…=: CN=api.example.com
//       sha256/…=: CN=Example Intermediate CA
// Copy the INTERMEDIATE line for a safer pin than the leaf.
```

### 6 · ⚠️ Caveats & gotchas
- **A single pin with no backup is a scheduled outage.** When the key rotates, every installed version fails until users update — and they cannot update if your app is how they reach you.
- `CertificatePinner` has **no expiration**. If you use it instead of `<pin-set expiration>`, you must supply the kill switch yourself, and the kill switch has to be delivered over a channel that pinning does not break.
- Pins must be deployed **before** the certificate they match. Generate the next key pair early, pin its SPKI, then rotate.
- Certificate transparency and short-lived certificates (90 days and shrinking) make leaf pinning progressively worse. Pin the intermediate or the root.
- Pinning breaks corporate TLS-inspecting proxies. Enterprise deployments will file bugs you cannot fix.
- `<debug-overrides>` is ignored in release builds — but `CertificatePinner` is not, so remember to gate it by build type too.
- `includeSubdomains="true"` also covers subdomains you did not think about, including ones a CDN provisions for you.
- Cleartext: `cleartextTrafficPermitted="false"` blocks plain `http://` *and* any redirect that lands on it, which surfaces as a confusing `CleartextNotPermittedException`.

### 7 · 🧠 Misconceptions
- *"Pinning replaces certificate validation."* It is applied **after** the platform trust manager succeeds. A self-signed certificate does not become acceptable because you pinned it.
- *"Pinning stops reverse engineering."* An attacker with the device can patch the APK, hook `CertificatePinner`, or use Frida. Pinning raises cost for a *network* attacker; it does nothing against a *device* attacker.
- *"User CAs are trusted, so mobile is easy to MITM."* Not since API 24 — that is why proxy setup requires `<debug-overrides>` and a debuggable build.
- *"The `<pin-set>` expiration date is when the certificate expires."* It is when **enforcement** stops. Set it to a date you are confident you will have shipped an update by.
- *"Pinning is a best practice."* It is a *situational* practice. For most consumer apps, HTTPS with a modern `ConnectionSpec`, Certificate Transparency monitoring on the server side, and no user-CA trust give nearly all of the benefit with none of the outage risk.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Threat reduction | Removes ~100 CAs from your attack surface; defeats casual and corporate MITM |
| ✅ Declarative option | NSC is reviewable, per-domain, and has fail-open expiry |
| ❌ Outage risk | The failure mode is *total loss of connectivity for every installed client* |
| ❌ Operational burden | Pin inventory, rotation calendar, backup pins, staged rollout, monitoring, kill switch |
| ❌ Third-party breakage | Ad SDKs, analytics and CDNs on domains you do not control |
| ❌ No device-attacker benefit | Trivially bypassed on a rooted/instrumented device |
| ❌ Support cost | Enterprise proxy users become unsupportable |

**Verdict: 🟠** — worth it for banking, payments, health and messaging apps *with* a security team and a rotation runbook. For everything else, the expected cost of a mis-rotation exceeds the expected benefit.

### 9 · 🎯 When to use / avoid

| Situation | Recommendation |
|---|---|
| Consumer app, standard REST backend | **No pinning.** Enforce TLS, `cleartextTrafficPermitted="false"`, no user CAs |
| Banking / payments / health / secure messaging | Pin the **intermediate or root**, with a backup pin, NSC `expiration`, and a remote kill switch |
| You control the CA (private PKI) | Bundle the root via `<trust-anchors><certificates src="@raw/…"/>` — cleaner than pinning |
| You need to MITM your own traffic in dev | `<debug-overrides>` + debuggable build; never a release-visible flag |
| Third-party SDK domains | Never pin — you do not control their rotation |
| No on-call rotation process | Do not pin. You will not notice the outage until reviews do |

### 10 · 🔍 How to observe it
- A pin failure throws `SSLPeerUnverifiedException` with the message `Certificate pinning failure!` and prints the peer's actual chain pins — that message is also the supported way to *discover* your pins.
- Log and alert on `SSLPeerUnverifiedException` **rate** in crash/analytics reporting. A step change means a rotation you missed.
- `NetworkSecurityPolicy.getInstance().isCleartextTrafficPermitted(host)` at runtime confirms the effective config.
- `openssl s_client -connect api.example.com:443 -showcerts` prints the live chain so you can compute SPKI hashes independently of the app.
- Test on a release build with a proxy running: it should fail. If it succeeds, your config is not doing what you think.

### 11 · 📚 References
- <https://developer.android.com/privacy-and-security/security-config>
- <https://developer.android.com/privacy-and-security/security-ssl>
- <https://developer.android.com/reference/android/security/NetworkSecurityPolicy>
- <https://github.com/square/okhttp/blob/master/docs/features/https.md>

---

## Retrofit internals

✅ **Canonical:** a `java.lang.reflect.Proxy` over your interface, plus a per-method metadata cache, plus two SPIs.

### 1 · In one line
`Retrofit.create(Api::class.java)` returns a JDK dynamic proxy whose `InvocationHandler` looks up (or lazily parses, then caches) a `ServiceMethod` per `Method`, uses it to build an OkHttp `Request`, and hands the `Response` to a `Converter` and a `CallAdapter`.

### 2 · The problem it solves
Hand-written HTTP clients repeat the same five steps per endpoint: build a URL with encoded path and query parameters, set headers, serialise a body, execute, parse. That code is mechanical, easy to get subtly wrong (double-encoding a path segment, forgetting a `Content-Type`), and impossible to review at a glance. An annotated interface makes the HTTP contract *readable as a contract* — a reviewer can diff `@GET("v1/users/{id}")` against the API spec without reading any implementation.

### 3 · Why it was designed this way
Retrofit deliberately does **not** implement HTTP. It is a thin adapter that keeps OkHttp as the real client, so everything you learn about pooling, interceptors, caching and timeouts still applies.

The dynamic-proxy choice predates annotation processing being ubiquitous: it works with zero build configuration and no generated sources, at the cost of runtime reflection on first use. The two SPIs — `Converter.Factory` (bytes ↔ objects) and `CallAdapter.Factory` (OkHttp `Call` → whatever your codebase returns) — exist so that Retrofit never has to know about kotlinx.serialization, Moshi, RxJava, coroutines or your `Result` type.

### 4 · 🏗️ How it works internally

**Proxy creation.** `create()` calls `Proxy.newProxyInstance(service.classLoader, arrayOf<Class<*>>(service), handler)`. The handler special-cases `Object` methods and Java default methods, and otherwise routes to `loadServiceMethod(method).invoke(args)`.

**Metadata caching.** `loadServiceMethod` uses a `ConcurrentHashMap<Method, ServiceMethod<*>>` with double-checked locking. The first call to each endpoint parses annotations; every subsequent call is a map lookup. `Retrofit.Builder().validateEagerly(true)` moves all that parsing to `create()` time — useful in debug builds to fail fast on a malformed annotation, wasteful in release.

**Parsing.** `ServiceMethod.parseAnnotations` runs two passes:

1. `RequestFactory.parseAnnotations` reads the method annotations (`@GET`, `@POST`, `@Headers`, `@Multipart`, `@FormUrlEncoded`, `@Streaming`) and builds a `ParameterHandler[]` — one entry per parameter, each knowing how to write itself into a `Request.Builder` (`@Path` does path-segment encoding, `@Query` does query encoding, `@Body` invokes a converter, `@Part` appends to a `MultipartBody.Builder`).
2. `HttpServiceMethod.parseAnnotations` inspects the **generic** return type to select a `CallAdapter` and a response `Converter`.

**Suspend support.** Retrofit detects that the last parameter is a `Continuation<T>`, strips it, and treats the real return type as `T`. It then picks `SuspendForResponse` (for `Response<T>`) or `SuspendForBody` (for bare `T`), which bridge to coroutines with `suspendCancellableCoroutine` + `Call.enqueue` + `invokeOnCancellation { call.cancel() }`. This is why cancelling the calling coroutine cancels the HTTP call — and why a Retrofit suspend function is subject to the OkHttp [`Dispatcher`](#dispatcher--concurrency) limits, since it uses `enqueue`.

**Return type semantics:**

| Signature | Non-2xx | Null body | Cancellation | Use when |
|---|---|---|---|---|
| `suspend fun f(): T` | throws `HttpException` | throws `NullPointerException` if `T` is non-nullable (e.g. a `204`) | Coroutine cancel → `Call.cancel()` | Happy path only; exceptions carry the error |
| `suspend fun f(): Response<T>` | returns; `isSuccessful == false` | `body()` is `null` — handle it | Same | You need headers, status codes, or to parse the error body |
| `suspend fun f(): Unit` | throws `HttpException` | fine | Same | Fire-and-forget writes with a `204` |
| `fun f(): Call<T>` | `Response` carries the code | `body()` null | `call.cancel()` manually | Java interop, manual control |
| `fun f(): Flow<T>` | via a custom `CallAdapter` | — | Flow collection cancel | Only with a deliberate adapter; Retrofit has no built-in Flow adapter for one-shot calls |

**Error bodies are one-shot.** `HttpException.response()?.errorBody()` is a live `ResponseBody`; read it once, with `use {}`, and store the parsed result.

**`@Url`.** A parameter annotated `@Url` supplies the whole URL and cannot be combined with a relative path in the method annotation. It can appear among the parameters like any other parameter. An absolute `@Url` such as `https://cdn.example.com/x` escapes your API host entirely — which is why the auth interceptor must be able to opt out (see [Authentication & token refresh](#authentication--token-refresh)).

**`@Streaming`.** Without it, Retrofit buffers the **entire** body when your declared return type is a raw `ResponseBody`. With it, you get a live `ResponseBody` whose `source()`/`byteStream()` you must consume and close yourself. This is the difference between a 200 MB download working and OOMing. It does **not** change how a normal typed converter reads a JSON/XML payload.

**R8.** Retrofit ships its own shrinker rules inside the artifact (`META-INF/proguard/retrofit2.pro`), so **R8 users get them automatically**; only legacy ProGuard users must add them manually. What R8 cannot infer is your *models*: Retrofit reads `Method.getGenericReturnType()`, so the `Signature` attribute must survive, and your converter's reflection or generated adapters must still find their fields. Reflection-based converters (Gson, `moshi-kotlin` reflective) need explicit keep rules for every DTO; codegen converters (Moshi KSP, kotlinx.serialization) largely do not.

### 5 · Example

```kotlin
interface PaymentsApi {
    // Response<T>: we need the status code and the error body.
    @POST("v1/payments")
    suspend fun createPayment(
        @Header("Idempotency-Key") idempotencyKey: String,
        @Body request: CreatePaymentRequest,
    ): Response<CreatePaymentResponse>

    // @Streaming + @Url: an arbitrary CDN URL, streamed, never buffered.
    // NoAuth tag so AuthHeaderInterceptor does not leak our bearer token to the CDN.
    @Streaming
    @GET
    suspend fun downloadReceipt(@Url url: String, @Tag tag: NoAuth = NoAuth): Response<ResponseBody>

    @Multipart
    @POST("v1/receipts")
    suspend fun uploadReceipt(
        @Part("payment_id") paymentId: RequestBody,
        @Part file: MultipartBody.Part,
    ): Response<Unit>
}

// Parsing an error body correctly: one shot, closed, mapped to a domain type.
suspend fun create(request: CreatePaymentRequest, key: String): PaymentResult {
    val response = api.createPayment(key, request)
    if (response.isSuccessful) {
        return PaymentResult.Created(response.body() ?: return PaymentResult.EmptyBody)
    }
    val apiError = response.errorBody()?.use { body ->
        runCatching { json.decodeFromString<ApiError>(body.string()) }.getOrNull()
    }
    return PaymentResult.Rejected(response.code(), apiError?.message ?: "HTTP ${response.code()}")
}

// Streaming a download to disk with real cancellation.
suspend fun saveReceipt(url: String, target: File) = withContext(Dispatchers.IO) {
    val response = api.downloadReceipt(url)
    if (!response.isSuccessful) error("HTTP ${response.code()}")
    response.body()!!.use { body ->
        target.sink().buffer().use { sink -> sink.writeAll(body.source()) }
    }
}

@Provides @Singleton
fun retrofit(client: OkHttpClient, json: Json): Retrofit = Retrofit.Builder()
    .baseUrl("https://api.example.com/")            // MUST end with '/'
    .client(client)
    .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
    .validateEagerly(BuildConfig.DEBUG)             // fail fast in debug, lazy in release
    .build()
```

### 6 · ⚠️ Caveats & gotchas
- **`baseUrl` must end with `/`**, and a leading `/` on a relative path discards the base path. `baseUrl("https://x.com/api/")` + `@GET("/v1/a")` hits `https://x.com/v1/a`, not `/api/v1/a`. Retrofit throws for a base URL without a trailing slash; the path rule is silent.
- Mocking the interface in tests verifies nothing about URLs, encoding, headers or converters — all the parts that break. Use `MockWebServer`, which is a real HTTP server.
- `Response<T>` with `T` non-nullable and a `204 No Content` gives `body() == null`; the bare-`T` variant throws. Model `204` endpoints as `Response<Unit>`.
- `@Query` values are URL-encoded; `@Path` values are *path-segment* encoded (so a `/` in a path parameter is escaped). Use `@Path(value = "x", encoded = true)` only when you genuinely have a pre-encoded segment.
- Retrofit 3 requires Java 8+ / Android API 21+. It sits on OkHttp; a mismatched OkHttp/Okio version is a runtime `NoSuchMethodError`.
- One `Retrofit` instance per base URL is fine and cheap — but they should all share one `OkHttpClient`.
- `@Body` on a `GET` throws at parse time. Some APIs want it; they are wrong, and you will need `@HTTP(method = "GET", hasBody = true)`.

### 7 · 🧠 Misconceptions
- *"Retrofit generates code."* It does not. It builds a runtime proxy and parses annotations reflectively on first invocation. (kotlinx.serialization and Moshi codegen generate code; Retrofit does not.)
- *"Reflection makes Retrofit slow."* Parsing happens once per method and is then cached. Steady-state overhead is a `ConcurrentHashMap` lookup and a few allocations — irrelevant next to a network round trip.
- *"Retrofit handles retries and caching."* Those are OkHttp's, and they are configured on the client, not the interface.
- *"`Response<T>` is always better."* It forces every call site to branch. Bare `T` plus a single `HttpException` mapper is cleaner when you have a uniform error model; use `Response<T>` where headers or the error body actually matter.
- *"R8 will break Retrofit."* Retrofit's own rules ship in the artifact. What breaks is *your DTOs* under a reflective converter — a serialization problem, not a Retrofit problem.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Readability | The interface *is* the API documentation; diffable against the spec |
| ✅ Zero build config | No KSP/KAPT step; adding an endpoint is one method |
| ✅ Testability | `MockWebServer` exercises the real stack: URL building, headers, converter, OkHttp |
| ✅ Binary size | Small (~120 KB order of magnitude before shrinking); no generated per-endpoint classes |
| ❌ Runtime reflection | First call per method parses annotations; `Signature` must survive R8 |
| ❌ Errors are runtime errors | A malformed annotation fails on first invocation, not at compile time (mitigate with `validateEagerly` in debug) |
| ❌ JVM-only | Dynamic proxies do not exist in Kotlin/Native or JS — no KMP common code |
| ❌ No built-in error model | You design `Result`/sealed error mapping yourself |

### 9 · 🎯 When to use / avoid

| Situation | Choice |
|---|---|
| Android/JVM REST or JSON API | **Retrofit** — the default |
| Shared KMP networking | [Ktor Client](#ktor-client-); Retrofit cannot run in common code |
| GraphQL | Apollo Kotlin — typed queries and normalised cache, not hand-rolled Retrofit POSTs |
| gRPC / protobuf RPC | `grpc-kotlin` + `grpc-okhttp`; see [Binary formats](#binary-formats-protobuf-grpc-cbor-flatbuffers) |
| Highly dynamic endpoints (paths built at runtime) | `@Url`, or raw OkHttp — annotations stop paying off |
| One or two HTTP calls in a library | Raw OkHttp; do not impose Retrofit on your consumers |

### 10 · 🔍 How to observe it
- `MockWebServer.takeRequest()` returns the `RecordedRequest`: assert `path`, `method`, `getHeader(...)` and `body.readUtf8()`. This is where encoding bugs surface.
- `validateEagerly(true)` in debug converts "runtime crash on an untested endpoint" into "crash at DI graph construction".
- Run a **minified release** instrumentation test that parses a real payload — the only reliable way to catch converter keep-rule problems.
- OkHttp's `EventListener` and the Network Inspector show what Retrofit actually sent.

### 11 · 📚 References
- <https://github.com/square/retrofit>
- <https://github.com/square/retrofit/blob/trunk/README.md>
- <https://github.com/square/okhttp/blob/master/docs/features/r8_proguard.md>
- <https://github.com/square/okhttp/blob/master/docs/features/calls.md>

> 🟡 *`square.github.io/retrofit/` returns 404 as of this writing; the README in the repository is the current entry point.*

---

## Ktor Client 🟠

🟠 **Depends entirely on whether you have a KMP requirement.** It is not a better Retrofit for Android-only apps; it is a *portable* one.

### 1 · In one line
Ktor Client is a coroutine-native HTTP client built from a swappable `HttpClientEngine` plus an ordered plugin pipeline, whose reason to exist on Android is that it compiles into Kotlin Multiplatform common code — which Retrofit's dynamic proxies never can.

### 2 · The problem it solves
A KMP project wants one networking layer in `commonMain`. Retrofit cannot go there: `java.lang.reflect.Proxy` does not exist on Kotlin/Native or Kotlin/JS. Before Ktor, the alternatives were `expect`/`actual` declarations wrapping Retrofit on Android and something else on iOS — two implementations, two sets of bugs, and no shared tests.

### 3 · Why it was designed this way
Two constraints:

- **Common code cannot use JVM reflection**, so the API is function calls with reified type parameters (`client.get(url).body<User>()`) instead of an annotated interface. The type information comes from `typeOf<T>()` and is resolved by `ContentNegotiation` at runtime.
- **Every platform has a different transport.** The `HttpClientEngine` abstraction keeps OkHttp on Android/JVM, `NSURLSession` (Darwin) on Apple platforms, `fetch` on JS, and a pure-Kotlin CIO engine as a fallback.

Plugins rather than interceptors because the pipeline has *named phases*, so a plugin can declare "I run in the `Transform` phase" without knowing what else is installed — a necessity when plugins ship from different modules.

### 4 · 🏗️ How it works internally

`HttpClient(engineFactory) { config }` builds a client that owns an engine, a `CoroutineScope`, an `Attributes` bag and several pipelines:

| Pipeline | Phases (outermost first) | Typical residents |
|---|---|---|
| `HttpRequestPipeline` | `Before` → `State` → `Transform` → `Render` → `Send` | `DefaultRequest`, `ContentNegotiation` (serialise body) |
| `HttpSendPipeline` | `Before` → `State` → `Monitoring` → `Engine` | `HttpRequestRetry`, `Auth`, `HttpCache` |
| `HttpReceivePipeline` | `Before` → `State` → `After` | `Logging` |
| `HttpResponsePipeline` | `Receive` → `Parse` → `Transform` → `State` → `After` | `ContentNegotiation` (deserialise body) |

Plugins are installed with `install(Plugin) { config }` and, since Ktor 2.2, custom ones are written with `createClientPlugin("Name") { onRequest { … }; onResponse { … } }` rather than by implementing the raw `HttpClientPlugin` interface.

The plugins you will actually configure:

| Plugin | Purpose | Notable options |
|---|---|---|
| `ContentNegotiation` | Body ↔ object via a format | `json(Json { ignoreUnknownKeys = true })` |
| `Logging` | Request/response logging | `level = LogLevel.HEADERS`; **never `BODY` in release** |
| `Auth` | `bearer`/`basic`/`digest` providers | `loadTokens`, `refreshTokens`, `sendWithoutRequest` |
| `HttpTimeout` | Bounds | `requestTimeoutMillis` (whole request), `connectTimeoutMillis`, `socketTimeoutMillis` |
| `HttpRequestRetry` | Retry policy | `retryOnServerErrors(maxRetries)`, `exponentialDelay()`, `modifyRequest {}` |
| `HttpCache` | RFC caching | In-memory by default; a persistent store must be supplied |
| `Resources` | Type-safe URLs from `@Resource` classes | The nearest thing to Retrofit's declarative contract |
| `DefaultRequest` | Base URL and shared headers | `url(...)`, `header(...)` |

`HttpTimeout.requestTimeoutMillis` is the analogue of OkHttp's `callTimeout` — and unlike OkHttp, Ktor makes you install a plugin to get *any* of them, so forgetting it means no timeouts at all.

On Android the OkHttp engine delegates to a real `OkHttpClient`, so **everything in this chapter about pooling, dispatcher limits and interceptors still applies** — you configure it inside `engine { config { … } }` or `engine { addInterceptor(…) }`.

`HttpClient` owns a coroutine scope and must be `close()`d (or scoped to a DI singleton for the process lifetime). Leaking one per screen leaks its engine and pool, exactly like leaking an `OkHttpClient`.

### 5 · Example

```kotlin
// commonMain — this compiles for Android, iOS, JVM, JS and WASM.
class ProfileApi(private val client: HttpClient) {
    suspend fun profile(userId: String): ProfileDto =
        client.get("users/$userId") { accept(ContentType.Application.Json) }.body()

    suspend fun updateProfile(userId: String, body: ProfileDto): ProfileDto =
        client.put("users/$userId") { setBody(body) }.body()
}

// androidMain — the engine and its OkHttp configuration are platform-specific.
actual fun httpClient(tokens: TokenStore): HttpClient = HttpClient(OkHttp) {
    engine {
        config { retryOnConnectionFailure(true) }
        addInterceptor(WireMetricsInterceptor(metrics))   // plain OkHttp interceptors still work
    }
    install(ContentNegotiation) {
        json(Json { ignoreUnknownKeys = true; explicitNulls = false })
    }
    install(HttpTimeout) {
        requestTimeoutMillis = 30_000     // ← without this plugin there are NO timeouts
        connectTimeoutMillis = 10_000
        socketTimeoutMillis = 10_000
    }
    install(HttpRequestRetry) {
        retryOnServerErrors(maxRetries = 3)
        exponentialDelay()                // jittered backoff; do not retry non-idempotent writes
    }
    install(Auth) {
        bearer {
            loadTokens { tokens.bearerTokens() }
            refreshTokens { tokens.refresh(oldTokens?.refreshToken) }
            sendWithoutRequest { request -> request.url.host == "api.example.com" }
        }
    }
    install(Logging) {
        level = if (isDebug) LogLevel.HEADERS else LogLevel.NONE
    }
    defaultRequest { url("https://api.example.com/v1/") }
}
```

> 🟡 *Verify your Ktor version's `refreshTokens` concurrency behaviour before relying on it to de-duplicate simultaneous refreshes; the [stampede failure mode](#authentication--token-refresh) applies to any client.*

### 6 · ⚠️ Caveats & gotchas
- **No `HttpTimeout` plugin means no timeouts.** This is the most common Ktor production incident.
- Engines are genuinely different: Darwin does not honour every OkHttp-ish setting, CIO has its own TLS stack, and the JS engine cannot set some headers at all. Test on every target you ship.
- The failure model differs from Retrofit: by default a non-2xx does **not** throw. Install `HttpCallValidator` (`expectSuccess = true`) if you want `ClientRequestException`/`ServerResponseException`.
- `response.body<T>()` can only be consumed once for streaming bodies; call it once and keep the result.
- `HttpRequestRetry` will happily retry a `POST`. Restrict it (`retryIf { … }`) or you get duplicate writes — the same idempotency problem as [Timeouts & retries](#timeouts--retries).
- The DSL is open-ended enough that two engineers will configure clients differently. Establish one factory function and forbid ad-hoc `HttpClient { }` construction.
- Binary size on Android: the Ktor client plus an engine plus kotlinx.serialization is generally *larger* than Retrofit + OkHttp + kotlinx.serialization, because the OkHttp engine includes OkHttp anyway.

### 7 · 🧠 Misconceptions
- *"Ktor replaces OkHttp on Android."* With the OkHttp engine it *is* OkHttp, wrapped. Your dispatcher limits and connection pool are unchanged.
- *"Coroutine-native means no concurrency bugs."* Token refresh races, retry storms and cancellation leaks are protocol-level problems, not threading problems.
- *"Ktor is more modern, so it is better."* It is more portable. For an Android-only app with a working Retrofit layer, migrating is cost with no user-visible benefit.
- *"Plugins are ordered by installation order."* They are ordered by **pipeline phase**. Two plugins in the same phase are ordered by installation, but a `Send`-phase plugin always runs inside a `Before`-phase one.
- *"Ktor client and Ktor server share code."* They share the pipeline concept and some primitives, not the API.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ KMP | One networking layer for Android, iOS, JVM, JS, WASM — the entire reason to choose it |
| ✅ Coroutine-native | Suspend functions all the way down; no adapter layer |
| ✅ Plugin model | Phase-based composition; custom plugins are a few lines with `createClientPlugin` |
| ✅ Reuses OkHttp | Android keeps every OkHttp capability |
| ❌ Binary size | Larger than Retrofit + OkHttp on Android for the same functionality |
| ❌ Unsafe defaults | No timeouts, no error throwing, until you install plugins |
| ❌ Less declarative | No annotated interface unless you adopt the `Resources` plugin |
| ❌ Engine variance | Per-platform behaviour differences require per-platform tests |

### 9 · 🎯 When to use / avoid

| Situation | Choice |
|---|---|
| KMP app sharing business logic across Android + iOS | **Ktor** — Retrofit is not an option |
| Android-only app, Retrofit already in place | Stay on Retrofit; migration is pure cost |
| New Android-only app, team knows Ktor well | Either is defensible; Ktor buys optionality for later KMP |
| Library published for Android consumers | Neither — expose an interface and let consumers supply the client |
| You need HTTP/3 | Neither; Cronet |
| Server-side Kotlin sharing DTOs with the app | Ktor client + kotlinx.serialization shares the DTOs cleanly |

**Retrofit vs Ktor, honestly:**

| Dimension | Retrofit 3 | Ktor Client |
|---|---|---|
| Platforms | Android/JVM only | Android, iOS, JVM, JS, WASM |
| API style | Annotated interface, declarative | Function calls + DSL (or `Resources` for typed URLs) |
| Underlying transport | OkHttp, always | Pluggable; OkHttp on Android |
| Timeouts | Client-level, sane defaults | Plugin; **none** if not installed |
| Errors | Throws `HttpException` for bare `T` | Does not throw unless `expectSuccess = true` |
| Serialization | Converter SPI (kotlinx, Moshi, Gson, protobuf, scalars) | `ContentNegotiation` (kotlinx, Jackson, Gson) |
| Compile-time safety | Annotations validated at runtime | Types checked at compile time; URLs are strings unless `Resources` |
| Binary size on Android | Smaller | Larger |
| Ecosystem on Android | Very large; most tutorials and SDKs assume it | Growing; strongest in KMP projects |
| **Pick it when** | Android-only, REST, want the smallest thing that works | You have (or will have) a shared KMP module |

### 10 · 🔍 How to observe it
- `install(Logging) { level = LogLevel.HEADERS }` in debug; never `BODY` in a build that reaches users.
- On Android, the OkHttp engine means the Network Inspector, `EventListener` and Chucker all still work — attach them via `engine { addInterceptor(…) }`.
- Ktor emits events through `HttpClient.monitor` (`HttpRequestCreated`, `HttpResponseReceived`) for metrics without payloads.
- Test each engine: `MockEngine` for logic, a real engine per platform for transport behaviour.

### 11 · 📚 References
- <https://ktor.io/docs/client-create-new-application.html>
- <https://ktor.io/docs/client-engines.html>
- <https://ktor.io/docs/client-plugins.html>
- <https://ktor.io/docs/client-serialization.html>
- <https://ktor.io/docs/client-auth.html>
- <https://ktor.io/docs/client-timeout.html>
- <https://ktor.io/docs/client-retry.html>

---

## kotlinx.serialization 🟢

🟢 **Default for new Kotlin code.** Compiler-plugin generated serializers, no reflection on the hot path, KMP everywhere.

### 1 · In one line
The `kotlinx-serialization` compiler plugin generates a `KSerializer<T>` per `@Serializable` class at compile time, so encoding and decoding are ordinary Kotlin code that respects constructors, defaults and nullability — with `Json { }` flags as the explicit knobs for wire compatibility.

### 2 · The problem it solves
Reflection-based JSON on Kotlin is structurally unsound: it sets fields directly, so `val`, non-null types, `init` blocks and default parameter values are all bypassed. On Android it is also expensive (class scanning at runtime) and fragile under R8 (field names are the wire contract, and R8 renames fields). And none of it works in Kotlin/Native.

### 3 · Why it was designed this way
Kotlin's type system knows, at compile time, exactly which properties a class has, whether they are nullable, and whether they have defaults. A compiler plugin can therefore emit a serializer that *uses the real constructor* — which is the only way to preserve Kotlin's invariants. Doing it in the compiler rather than in an annotation processor also means it works uniformly across JVM, Native, JS and WASM, where annotation processing and reflection do not.

The trade-off accepted: you must apply a Gradle plugin, serializable types must be known at compile time (no arbitrary `Any`), and third-party classes you do not own need explicit serializers.

### 4 · 🏗️ How it works internally

For `@Serializable data class User(val id: String, val name: String = "anon")` the plugin generates:

- A nested `object $serializer : KSerializer<User>` (plus a `Companion` exposing `serializer()`).
- A `SerialDescriptor` describing the element names, their types, their indices and which are optional.
- `serialize(encoder, value)` → `encoder.beginStructure(descriptor)`, then `encodeStringElement(descriptor, 0, value.id)` etc., then `endStructure`.
- `deserialize(decoder)` → a loop over `decodeElementIndex(descriptor)` until `CompositeDecoder.DECODE_DONE`, accumulating a **bitmask** of which elements were seen, then invoking a synthetic constructor. Missing required elements throw `MissingFieldException`; missing optional elements take their declared default.

The `Encoder`/`Decoder` interfaces are format-agnostic — `Json`, `ProtoBuf`, `Cbor` and `Properties` all implement them, which is why one `@Serializable` class works across formats.

**`Json { }` — the flags that decide your wire compatibility:**

| Flag | Default | Effect | When to change it |
|---|---|---|---|
| `ignoreUnknownKeys` | `false` (throws) | Silently drop fields the client doesn't know | **Always `true`** for a server you don't version-lock |
| `coerceInputValues` | `false` | `null` for a non-nullable property with a default → use the default; unknown enum with a default → use the default | When a legacy server sends `null` for fields it shouldn't |
| `explicitNulls` | `true` | Nulls are written, and a missing key for a nullable property without a default is an error | Set `false` to omit nulls on output and treat missing ≡ null |
| `encodeDefaults` | `false` | Properties equal to their default are omitted from output | `true` when the server requires every field present |
| `isLenient` | `false` | Accept unquoted keys/strings | Almost never; it hides server bugs |
| `classDiscriminator` | `"type"` | Key used for polymorphic dispatch | When the API uses `"kind"` or `"@type"` |
| `namingStrategy` | `null` | e.g. `JsonNamingStrategy.SnakeCase` | Convenient, but `@SerialName` is explicit and greppable |
| `decodeEnumsCaseInsensitive` | `false` | Tolerate `"ACTIVE"` vs `"active"` | Only for APIs you cannot fix |

**Polymorphism.** A `sealed` hierarchy gets a generated `SealedClassSerializer`: subclasses are known at compile time, and the JSON carries a discriminator (`{"type":"Circle","radius":2.0}`). Open hierarchies need explicit registration in a `SerializersModule`. When the payload has no discriminator key (the type is implied by which fields are present), `JsonContentPolymorphicSerializer` lets you inspect the `JsonElement` and choose.

**`JsonElement`** (`JsonObject`, `JsonArray`, `JsonPrimitive`, `JsonNull`) is the escape hatch for genuinely dynamic payloads: `Json.parseToJsonElement(text)`, then `Json.decodeFromJsonElement(serializer, element)`.

**R8.** The runtime artifacts ship consumer shrinker rules, and generated serializers are referenced statically from the class they belong to, so the common path shrinks cleanly. The risky path is **reflective lookup** — `serializer(typeOf<T>())` on an obfuscated generic type, or `Json.encodeToString(value)` where `value`'s static type is `Any`. Prefer passing the serializer explicitly in those cases. Never use an obfuscatable class name as a discriminator value: always `@SerialName("circle")`.

### 5 · Example

```kotlin
@Serializable
data class FeedItemDto(
    val id: String,
    val title: String,
    @SerialName("published_at") val publishedAt: Instant,   // needs a serializer for Instant
    @SerialName("author_name") val authorName: String = "Unknown",
    val tags: List<String> = emptyList(),
)

// Discriminated union. @SerialName values are the WIRE contract — never let R8 pick them.
@Serializable
@JsonClassDiscriminator("kind")
sealed interface FeedEvent {
    @Serializable @SerialName("post")    data class Post(val item: FeedItemDto) : FeedEvent
    @Serializable @SerialName("removal") data class Removal(val id: String) : FeedEvent
}

// Custom serializer for a type you do not own.
object InstantIso8601Serializer : KSerializer<Instant> {
    override val descriptor = PrimitiveSerialDescriptor("Instant", PrimitiveKind.STRING)
    override fun serialize(encoder: Encoder, value: Instant) = encoder.encodeString(value.toString())
    override fun deserialize(decoder: Decoder): Instant = Instant.parse(decoder.decodeString())
}

val json = Json {
    ignoreUnknownKeys = true    // the server will add fields; do not crash on them
    coerceInputValues = true    // legacy nulls fall back to declared defaults
    explicitNulls = false       // omit nulls on the wire; missing == null on the way in
    encodeDefaults = false
    serializersModule = SerializersModule { contextual(InstantIso8601Serializer) }
}

// Retrofit wiring.
val converter = json.asConverterFactory("application/json".toMediaType())

// Dynamic payload: keep the unknown part as a JsonElement instead of Map<String, Any?>.
@Serializable
data class Envelope(val type: String, val payload: JsonElement)

fun decodePayload(envelope: Envelope): FeedEvent = when (envelope.type) {
    "feed" -> json.decodeFromJsonElement(FeedEvent.serializer(), envelope.payload)
    else -> error("unsupported envelope ${envelope.type}")
}
```

### 6 · ⚠️ Caveats & gotchas
- `ignoreUnknownKeys = false` is the **default** and it throws `SerializationException` on any new server field. Every production `Json` instance should set it to `true`.
- `explicitNulls = true` (the default) means a *missing* key for a nullable property with no default is an error, which surprises people migrating from Gson/Moshi.
- `coerceInputValues` only helps properties that **have a default**. A non-nullable property with no default still throws on `null`.
- Reuse one `Json` instance. Constructing `Json { }` per call rebuilds the configuration and the serializers module.
- Generic types need their serializers threaded through: `ListSerializer(User.serializer())`, or the reified `Json.decodeFromString<List<User>>(text)`.
- Enum values are matched by `@SerialName` (or the constant name). An unknown enum value throws unless you provide a default and enable `coerceInputValues`.
- `@Serializable` on a class with a non-serializable property fails at **compile** time — a feature, but it means third-party types force you to write serializers or mark them `@Transient`.
- Value classes and `object`s serialize in ways that surprise: an `object` becomes `{}`.

### 7 · 🧠 Misconceptions
- *"kotlinx.serialization uses no reflection at all."* Property access uses generated code — no reflection. But `serializer(KType)` lookup for generic/contextual resolution does use limited runtime type information. Pass explicit serializers on hot or obfuscated paths.
- *"The compiler plugin is the Kotlin serialization *library*."* Two pieces: the Gradle/compiler plugin (`org.jetbrains.kotlin.plugin.serialization`) generates code; the runtime artifacts (`kotlinx-serialization-json` etc.) provide the formats. Both are required.
- *"`@Serializable` classes are safe to use as domain models."* They are wire models. Coupling your domain to the server's shape means every API change ripples into your UI.
- *"Sealed-class polymorphism works out of the box for any hierarchy."* Only for `sealed` types whose subclasses the compiler can see. Open hierarchies and cross-module subclasses need a `SerializersModule`.
- *"kotlinx ProtoBuf is a drop-in protobuf replacement."* It is experimental and does not read `.proto` schemas; field numbers come from `@ProtoNumber`. See [Binary formats](#binary-formats-protobuf-grpc-cbor-flatbuffers).

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Kotlin correctness | Uses the real constructor: defaults apply, non-null means non-null, `init` runs |
| ✅ Build cost | Compiler plugin, not KAPT — no separate stub-generation round |
| ✅ R8 | Generated serializers are statically referenced; consumer rules ship in the artifact |
| ✅ KMP | The only serious option for `commonMain` |
| ✅ Multi-format | One `@Serializable` class works for JSON, CBOR, protobuf, properties |
| ❌ Build plugin required | Extra Gradle plugin; version must track the Kotlin version |
| ❌ Third-party types | Classes you don't own need custom or contextual serializers |
| ❌ Compile-time only | No serializing an arbitrary runtime `Any` |
| ❌ Unforgiving defaults | `ignoreUnknownKeys = false` bites everyone once |

### 9 · 🎯 When to use / avoid

| Situation | Choice |
|---|---|
| New Kotlin project, any target | **kotlinx.serialization** |
| KMP `commonMain` | kotlinx.serialization — nothing else qualifies |
| Proto DataStore / on-device schema | kotlinx or protobuf-javalite; see [Binary formats](#binary-formats-protobuf-grpc-cbor-flatbuffers) |
| Existing Android/JVM codebase deeply on Moshi | [Moshi](#moshi-) with KSP codegen — migrating for its own sake is not worth it |
| You must serialise arbitrary runtime types | Neither; redesign, or isolate a reflective library at that one boundary |
| Java-only module | Moshi or Jackson; kotlinx targets Kotlin |

### 10 · 🔍 How to observe it
- Golden-file tests: keep a real captured payload per endpoint in `src/test/resources` and assert it decodes. This catches server drift better than any hand-written fixture.
- A negative test per DTO: feed `{}` and assert either a sensible default or `MissingFieldException` — whichever you intended.
- Run decoding tests against a **minified release** build to catch discriminator/obfuscation problems.
- Count `SerializationException`s in production telemetry by endpoint, **without** logging the payload.
- `Json.encodeToString(...)` round-trip tests catch `encodeDefaults`/`explicitNulls` surprises.

### 11 · 📚 References
- <https://kotlinlang.org/docs/serialization.html>
- <https://github.com/Kotlin/kotlinx.serialization>
- <https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/json.md>
- <https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/polymorphism.md>
- <https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/serializers.md>
- <https://kotlinlang.org/api/kotlinx.serialization/kotlinx-serialization-json/kotlinx.serialization.json/-json/>

---

## Moshi ✅

✅ **Excellent on Android/JVM — with KSP codegen, not reflection.** The choice of adapter mode is the whole decision.

### 1 · In one line
Moshi is an Okio-native JSON library whose `JsonAdapter<T>` can be produced three ways — built-in, reflective (`kotlin-reflect`), or **KSP-generated** — and only the generated path is small, fast and R8-safe.

### 2 · The problem it solves
Gson's reflective object construction quietly violates Kotlin's type system (see [Gson](#gson-)). Moshi was written by the same people who wrote Gson's successor requirements: strict null handling, a streaming API over Okio so parsing never materialises the whole document as a `String`, and adapters that are ordinary composable objects rather than magic.

### 3 · Why it was designed this way
`JsonAdapter<T>` is a two-method interface (`fromJson(JsonReader)`, `toJson(JsonWriter, T?)`), which makes every customisation a *composition* rather than a configuration flag. `Moshi` itself is a lookup: given a `Type` and a set of annotations, walk the registered `JsonAdapter.Factory` list and return the first adapter that claims it. That design is why `@ToJson`/`@FromJson` methods, `PolymorphicJsonAdapterFactory`, `nullSafe()` and `Types.newParameterizedType` all compose without special cases.

Building on Okio means the reader pulls tokens directly from the `BufferedSource` that OkHttp already has — no intermediate `String`, no double allocation of a large body.

### 4 · 🏗️ How it works internally

**Adapter resolution.** `moshi.adapter(type, annotations)` iterates factories in registration order (yours first, then built-ins, then the reflective/`ClassJsonAdapter` fallback). Results are cached per `(type, annotations)`.

**The three modes:**

| Mode | How it resolves | Kotlin defaults/nullability | Cost |
|---|---|---|---|
| Built-in | `StandardJsonAdapters` for primitives, `String`, `Collection`, `Map`, enums | n/a | Free |
| **KSP codegen** | `@JsonClass(generateAdapter = true)` → a generated `UserJsonAdapter` class found by naming convention | **Enforced** — calls the real constructor, applies defaults | Compile-time only; zero reflection at runtime |
| Reflective Kotlin | `KotlinJsonAdapterFactory` from `moshi-kotlin`, using `kotlin-reflect` | Enforced | `kotlin-reflect` is a multi-MB dependency; slow first use; needs keep rules |
| Reflective Java (`ClassJsonAdapter`) | Field reflection, last-resort fallback | **Not enforced** — this is Gson-like behaviour | Silent Kotlin unsoundness |

> ⚠️ **The last row is the trap:** If you forget `@JsonClass(generateAdapter = true)` **and** do not register `KotlinJsonAdapterFactory`, Moshi falls back to Java field reflection (`ClassJsonAdapter`) on your Kotlin class and you silently lose the null-safety guarantee you chose Moshi for. KSP codegen makes this a compile-time concern instead.

- **Null safety.** A generated adapter throws `JsonDataException` when a non-null property receives `null` or is absent with no default — with a message naming the property and the JSON path (`$.user.name`). That message is the single most useful thing Moshi does.
- **Custom adapters.** `@ToJson`/`@FromJson` methods on a plain object registered with `Moshi.Builder().add(MyAdapters)`. Moshi matches them by signature, and they can delegate: a `@FromJson fun fromJson(delegate: UserJson): User` performs a two-stage conversion.
- **Polymorphism.** `PolymorphicJsonAdapterFactory.of(Shape::class.java, "type").withSubtype(Circle::class.java, "circle").withDefaultValue(Unknown)` — the `withDefaultValue`/`withFallbackJsonAdapter` part is what stops a new server-side subtype from crashing old clients.
- **Generics and erasure.** `moshi.adapter<List<User>>(Types.newParameterizedType(List::class.java, User::class.java))`, or the reified `moshi.adapter<List<User>>()` extension from `moshi-kotlin`.
- **Qualifiers.** A `@JsonQualifier annotation class Iso8601` lets two `Date` fields use different adapters — the mechanism Moshi uses instead of per-field adapter configuration.

### 5 · Example

```kotlin
@JsonClass(generateAdapter = true)   // ← KSP generates FeedItemDtoJsonAdapter at compile time
data class FeedItemDto(
    val id: String,
    val title: String,
    @Json(name = "published_at") val publishedAt: Instant,
    @Json(name = "author_name") val authorName: String = "Unknown",
    @Json(ignore = true) val localOnly: Boolean = false,
)

// A qualifier so only THIS field uses epoch-seconds while other Instants use ISO-8601.
@Retention(AnnotationRetention.RUNTIME) @JsonQualifier annotation class EpochSeconds

object InstantAdapters {
    @ToJson fun toIso(value: Instant): String = value.toString()
    @FromJson fun fromIso(value: String): Instant = Instant.parse(value)

    @ToJson @EpochSeconds fun toEpoch(value: Instant): Long = value.epochSecond
    @FromJson fun fromEpoch(@EpochSeconds value: Long): Instant = Instant.ofEpochSecond(value)
}

val moshi = Moshi.Builder()
    .add(InstantAdapters)
    .add(
        PolymorphicJsonAdapterFactory.of(FeedEvent::class.java, "kind")
            .withSubtype(FeedEvent.Post::class.java, "post")
            .withSubtype(FeedEvent.Removal::class.java, "removal")
            .withDefaultValue(FeedEvent.Unknown),   // ← forward compatibility, not optional
    )
    .build()

// Streaming straight off OkHttp's source: no intermediate String for a large body.
fun parseFeed(body: ResponseBody): List<FeedItemDto> {
    val type = Types.newParameterizedType(List::class.java, FeedItemDto::class.java)
    val adapter: JsonAdapter<List<FeedItemDto>> = moshi.adapter(type)
    return body.source().use { source -> adapter.fromJson(source) } ?: emptyList()
}

// Retrofit wiring.
val converter = MoshiConverterFactory.create(moshi)
```

```kotlin
// build.gradle.kts — codegen, not reflection.
plugins { id("com.google.devtools.ksp") }
dependencies {
    implementation("com.squareup.moshi:moshi:<version>")
    ksp("com.squareup.moshi:moshi-kotlin-codegen:<version>")
    // Do NOT also add moshi-kotlin (the kotlin-reflect one) unless you specifically need it.
}
```

### 6 · ⚠️ Caveats & gotchas
- **Forgetting `@JsonClass(generateAdapter = true)`** silently falls back to Java field reflection, which does not enforce Kotlin nullability. Enforce it with a lint rule or a test that asserts every DTO resolves to a generated adapter.
- Adding both `moshi-kotlin` (reflective) and the codegen processor pulls `kotlin-reflect` into your APK for no benefit. Pick one.
- `adapter.fromJson(...)` returns `T?` — it is `null` for the JSON literal `null`. Kotlin call sites need to handle that explicitly.
- Without `withDefaultValue`/`withFallbackJsonAdapter`, an unknown polymorphic subtype throws — a new server enum value crashes every shipped client.
- Adapters are **not** lenient by default: trailing commas, `NaN` and unquoted keys throw. Use `.lenient()` only for a specific known-bad source.
- `Types.newParameterizedType` with the wrong raw type produces a confusing "no adapter for" error at runtime, not compile time.
- No Kotlin Multiplatform support — Moshi is JVM/Android.

### 7 · 🧠 Misconceptions
- *"Moshi is Gson with a better API."* The difference is semantic, not stylistic: Moshi's generated adapters call constructors and enforce nullability; Gson's reflective path does not.
- *"Codegen means KAPT."* Moshi's codegen runs on **KSP**. In a KSP2 world this matters: adding Moshi does not drag KAPT into your build.
- *"`@Json(name=)` is optional if I use a naming strategy."* Moshi has no global naming strategy; `@Json(name=)` is how you map wire names, and being explicit is a feature.
- *"Moshi is slower than Gson because of adapters."* Generated adapters plus Okio streaming are typically faster than Gson's reflection, and allocate less.
- *"`fromJson(String)` and `fromJson(BufferedSource)` are equivalent."* The `String` overload materialises the whole document in memory. For a multi-MB body that is the difference between working and OOM.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Kotlin safety | Generated adapters enforce non-null and apply defaults; errors name the JSON path |
| ✅ Okio streaming | Parses directly from OkHttp's `BufferedSource` — no intermediate `String` |
| ✅ KSP, not KAPT | No stub generation; incremental and fast |
| ✅ Composable | Qualifiers, `@ToJson`/`@FromJson`, delegating adapters, factories |
| ✅ R8 | Generated adapters are statically referenced; minimal keep rules |
| ❌ No KMP | JVM/Android only |
| ❌ Silent fallback | Missing `@JsonClass` degrades to unsound Java reflection without a warning |
| ❌ Two artifacts, one right answer | `moshi-kotlin` vs `moshi-kotlin-codegen` confuses teams; the reflective one costs megabytes |
| ❌ Verbose generics | `Types.newParameterizedType` where kotlinx uses reified types |

### 9 · 🎯 When to use / avoid

| Situation | Choice |
|---|---|
| Android/JVM app already on Moshi | Stay; move any reflective adapters to KSP codegen |
| New Android-only app, team knows Moshi | Moshi + KSP is a completely defensible default |
| New app that might go KMP | [kotlinx.serialization](#kotlinxserialization-) |
| Mixed Java/Kotlin models | Moshi handles both; kotlinx targets Kotlin |
| Streaming a huge JSON array incrementally | Moshi's `JsonReader` directly — it is a proper pull parser |
| Migrating off Gson | Moshi is the smaller migration (annotation names and semantics are closer than kotlinx) |

### 10 · 🔍 How to observe it
- A unit test that asserts `moshi.adapter(Dto::class.java)::class.java.simpleName` ends with `JsonAdapter` (the generated class), proving codegen ran and no reflective fallback occurred.
- `JsonDataException` messages include the JSON path — log the path, never the payload.
- Inspect `build/generated/ksp/**/…JsonAdapter.kt` to see exactly what runs; it is readable Kotlin.
- APK analyzer: if you see `kotlin.reflect.**` in a release build, the reflective adapter path leaked in.
- Golden-payload tests on a minified release build.

### 11 · 📚 References
- <https://github.com/square/moshi>
- <https://github.com/square/okio>
- <https://github.com/square/retrofit>

---

## Gson 🔴

🔴 **Do not use for new Kotlin code.** It can produce a `null` in a non-null Kotlin property, and the crash lands far from the parse.

### 1 · In one line
Gson predates Kotlin: when a class has no usable no-argument constructor it falls back to `sun.misc.Unsafe.allocateInstance`, creating the object **without running any constructor**, which means Kotlin default values never apply and non-null properties can hold `null`.

### 2 · The problem it solves
In 2008 Gson solved a real Java problem: turn a `Map`/POJO graph into JSON and back with no schema, no code generation and no configuration. For Java beans with nullable fields and no invariants, it is fine and still widely deployed. The problem is that Kotlin's guarantees are *constructor-enforced*, and Gson's fast path deliberately skips constructors.

### 3 · Why it was designed this way
Gson's `ConstructorConstructor` tries, in order: a declared no-arg constructor, a registered `InstanceCreator`, a known collection/map default — and finally `UnsafeAllocator`. That last fallback exists because Java classes often lack a no-arg constructor, and refusing to deserialise them would have made Gson useless in 2008. Field values are then assigned reflectively, bypassing `final`, bypassing validation, bypassing everything.

Nothing about this was a mistake for Java. It is simply incompatible with a language whose null-safety is enforced at construction time.

### 4 · 🏗️ How it works internally

`Gson.fromJson` resolves a `TypeAdapter<T>` through a factory list, ending at `ReflectiveTypeAdapterFactory`. That factory:

1. Asks `ConstructorConstructor` for an `ObjectConstructor<T>`. For a Kotlin `data class` with only a parameterised constructor, this becomes `UnsafeAllocator` → `Unsafe.allocateInstance(clazz)`.
2. Builds a map of JSON name → `BoundField`, using `Field.getName()` (or `@SerializedName`).
3. Reads the document, calling `field.set(instance, value)` for each match. **Absent fields are simply never set** — they retain the zero value from `allocateInstance`: `null` for references, `0` for numbers, `false` for booleans.

Concretely:

```kotlin
data class User(val id: String, val name: String = "unknown", val age: Int = 18)

val user = Gson().fromJson("""{"id":"u1"}""", User::class.java)
// user.id   == "u1"
// user.name == null   ← declared String (non-null) with a default. Both guarantees violated.
// user.age  == 0      ← the default 18 never ran, because the constructor never ran.
user.name.length       // NullPointerException, thrown wherever this value is finally used —
                       // typically in a Composable, three layers away from the parse.
```

The same mechanism means `init` blocks never run, `require(...)` validation is skipped, and `equals`/`hashCode`/`copy` operate on a state the constructor would have rejected.

**Erasure and `TypeToken`.** `List<User>::class.java` is `List`, so Gson needs the reified-through-a-subclass trick: `object : TypeToken<List<User>>() {}.type`. Get it wrong and you silently receive `List<LinkedTreeMap<String, Any>>` — a `ClassCastException` at the first use.

**R8.** Gson reads `Field.getName()`, so **field names are the wire contract** and R8 renames them. Gson ships consumer rules for its own internals (including `TypeToken` subclasses), but your model classes must either be kept explicitly or annotate every field with `@SerializedName`. A minified release build that returns all-null objects is the classic symptom.

### 5 · Example

```kotlin
// ❌ BROKEN: silent Kotlin unsoundness under Gson.
data class ProfileDto(
    val id: String,
    val displayName: String = "Anonymous",
    val followers: Int = 0,
)
val broken = Gson().fromJson("""{"id":"u1","displayName":null}""", ProfileDto::class.java)
// broken.displayName is null; broken.followers is 0, not the default.

// ✅ FIX 1 (preferred): stop using Gson for Kotlin models.
@Serializable
data class ProfileDtoKx(
    val id: String,
    @SerialName("displayName") val displayName: String = "Anonymous",
    val followers: Int = 0,
)

// ✅ FIX 2: if Gson is fixed by a legacy SDK boundary, validate at that boundary and never
// let a Gson-produced object escape into the codebase.
class GsonProfileSource(private val gson: Gson) {
    fun parse(raw: String): Profile {
        // Platform types from Gson are effectively nullable — treat them as such.
        val dto: ProfileDto? = gson.fromJson(raw, ProfileDto::class.java)
        requireNotNull(dto) { "empty profile payload" }
        return Profile(
            id = requireNotNull(dto.id) { "missing id" },
            displayName = dto.displayName ?: "Anonymous",   // yes, this ?: is necessary
            followers = dto.followers,
        )
    }
}

// Generic types still need TypeToken because of erasure.
val listType = object : TypeToken<List<ProfileDto>>() {}.type
val profiles: List<ProfileDto> = gson.fromJson(rawList, listType)
```

```proguard
# If Gson must stay: your models are the wire contract, so keep their members
# (or annotate every field with @SerializedName, which is more robust).
-keepclassmembers class com.example.network.dto.** { <fields>; }
-keepattributes Signature, *Annotation*
```

### 6 · ⚠️ Caveats & gotchas
- The failure is **silent and delayed**. Parsing succeeds; the NPE happens later, in unrelated code, on a device you don't have.
- It works perfectly in debug and on well-formed payloads. It fails on the payload variant you didn't test and on the minified build you ship.
- Kotlin's compiler cannot warn you: the property's type says non-null, so it inserts no null check on reads.
- R8 renaming fields turns every model into all-nulls. Keep rules or `@SerializedName` on every field are mandatory.
- Gson's date handling is locale/timezone sensitive by default and has bitten many apps; register an explicit adapter.
- `Gson` instances are thread-safe and should be shared; constructing one per parse is pure waste.
- Kotlin's `data class` `copy()` on an Unsafe-constructed instance propagates the invalid state.

> 🟡 *Gson has continued to receive releases; if you are on a recent version, check its release notes for any Kotlin-constructor handling before assuming the `Unsafe` path is unavoidable. The safe assumption for planning purposes is that it is.*

### 7 · 🧠 Misconceptions
- *"It works in my app, so the problem is theoretical."* It works because your payloads have always contained every field. The first `null` or omitted field from a server change is the incident.
- *"Adding `@SerializedName` fixes nullability."* It fixes *R8 renaming*. It does nothing about constructors or defaults.
- *"A `data class` with default values is safe."* Defaults are constructor parameters. No constructor, no defaults.
- *"Making everything nullable in the DTO fixes it."* It makes the unsoundness *visible*, which is a genuine improvement — but you have now hand-written the null handling that Moshi/kotlinx generate for you.
- *"Gson is faster because it's simple."* Reflection per field, no streaming-first design, and `Unsafe` allocation are not a performance advantage over generated adapters.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Ubiquity | Present in countless SDKs and legacy code; everyone can read it |
| ✅ Zero setup | No plugin, no processor, no annotations required |
| ✅ Java suitability | For nullable Java POJOs with no invariants it is genuinely fine |
| 🔴 Kotlin unsoundness | Non-null properties can be `null`; defaults silently skipped |
| ❌ R8 fragility | Field names are the contract; every model needs keeping or `@SerializedName` |
| ❌ Erasure ergonomics | `TypeToken` boilerplate for every generic type |
| ❌ Deferred failures | Crashes far from the cause; hard to attribute in Crashlytics |
| ❌ No KMP | JVM only |

### 9 · 🎯 When to use / avoid

| Situation | Choice |
|---|---|
| New Kotlin project | **Never.** [kotlinx.serialization](#kotlinxserialization-) or [Moshi](#moshi-) |
| Third-party SDK that hands you a `Gson` | Confine it: parse at the boundary, validate, convert to your own types immediately |
| Large legacy codebase on Gson | Make every DTO property nullable + explicitly defaulted, add keep rules, then migrate module by module |
| Java-only module with plain POJOs | Acceptable; Moshi or Jackson are still better |
| Parsing untrusted or highly variable JSON | Not Gson — you want a parser that *fails loudly* on shape violations |

### 10 · 🔍 How to observe it
- Write the diagnostic test: `assertNull(gson.fromJson("""{"id":"x"}""", Dto::class.java).nonNullProperty)`. If it passes, your codebase has the bug.
- Grep for `Gson()` construction and for `fromJson` call sites; each is a boundary that needs validation.
- Enable strict null checks at the boundary — treat every Gson result as a platform type and `requireNotNull` it.
- Run a **minified release** parse test: all-null results mean missing keep rules.
- Search Crashlytics for NPEs on properties whose types are non-null; that pattern is nearly diagnostic of reflective deserialisation.

### 11 · 📚 References
- <https://github.com/google/gson>
- <https://github.com/google/gson/blob/main/UserGuide.md>
- <https://github.com/square/moshi>
- <https://kotlinlang.org/docs/serialization.html>

---

## Binary formats: Protobuf, gRPC, CBOR, FlatBuffers

🟠 **Right answer for schemas, storage and RPC — wrong answer for debuggability.**

### 1 · In one line
Binary formats replace self-describing text keys with **numeric field tags** defined by a schema, trading human readability for size, parse speed and enforced, versioned evolution rules.

### 2 · The problem it solves
JSON pays for its readability on every message: field names repeat in every object, numbers are decimal strings, and there is no schema, so "the server added a field of the wrong type" is a runtime discovery. On a metered mobile connection with a list of 500 items, the key names alone can be a third of the payload. And for on-device storage (`DataStore`), a schemaless text format gives you no migration story at all.

### 3 · Why it was designed this way
Protobuf's central design decision is that **the field number, not the field name, is the identity**. That single choice gives forward and backward compatibility as a property of the format: an old client reading a new message skips unknown tags; a new client reading an old message uses declared defaults. Names can be renamed freely; numbers can never be reused. The schema file is the contract, and code generation makes violations compile errors instead of runtime surprises.

`protobuf-javalite` exists because the full `protobuf-java` runtime carries descriptors, reflection, text format and the dynamic message machinery — none of which a mobile client needs, all of which cost method count and APK size.

### 4 · 🏗️ How it works internally

**Wire format.** Each field is a varint tag (`field_number << 3 | wire_type`) followed by the value. Wire types: varint (0), 64-bit (1), length-delimited (2, for strings/bytes/embedded messages), 32-bit (5). Because the tag is a varint, **field numbers 1–15 use a single tag byte and 16–2047 use two** — put your hottest, most repeated fields in 1–15.

**Evolution rules that are actually enforceable:**

| Change | Safe? | Why |
|---|---|---|
| Add a new field with a new number | ✅ | Old readers skip unknown tags |
| Rename a field | ✅ | Names are not on the wire |
| Delete a field | ⚠️ | Only with `reserved 4; reserved "old_name";` so the number is never reused |
| **Reuse a deleted field number** | 🔴 | Old messages decode into the new field with the old meaning — silent data corruption |
| Change a field's type | 🔴 | Except between compatible varint types; assume no |
| Change `optional` ↔ `repeated` | 🔴 | Different wire semantics |

Unknown fields are **preserved** on round-trip in proto3 (since 3.5), so a proxy or a cache can pass through data it does not understand.

**`protobuf-javalite` vs `protobuf-java`:** lite drops descriptors, reflection, `TextFormat`, `DynamicMessage` and much of the `toString` machinery. Generated classes still have builders and full accessors. For Android, lite is the correct choice and is what Proto DataStore uses — which is exactly why `DataStore<T>` needs a `Serializer<T>` with a `defaultValue`: the generated `getDefaultInstance()` gives a well-defined empty state, something JSON cannot provide.

**gRPC on Android.** HTTP/2 + protobuf, with generated stubs. `grpc-okhttp` is the Android transport (OkHttp's HTTP/2 implementation), `grpc-kotlin` generates suspend and `Flow`-returning stubs for unary and streaming RPCs. The engineering realities:

- A `ManagedChannel` is the expensive, long-lived object (the gRPC analogue of `OkHttpClient`); create one, shut it down (`shutdown()` + `awaitTermination`) on process teardown.
- Deadlines are per-call and **mandatory in practice**: `stub.withDeadlineAfter(30, SECONDS)`. Without one, a hung RPC hangs forever.
- Binary size is the main objection — `grpc-okhttp` + `grpc-stub` + `protobuf-javalite` + generated code is a meaningful APK increase compared to Retrofit + kotlinx over the same OkHttp.
- Streaming maps naturally to `Flow`, which is where gRPC genuinely beats REST.

**CBOR** (RFC 8949) is "binary JSON": self-describing, schemaless, no code generation. It is what WebAuthn/COSE use, so you will meet it in passkey work ([23 · Authentication & Identity](23-authentication-and-identity.md)). `kotlinx-serialization-cbor` encodes the same `@Serializable` classes. It saves bytes over JSON but gives none of protobuf's schema guarantees.

**FlatBuffers** stores data in its final in-memory layout, so you read a field by following an offset with **zero parsing and zero allocation**. Right for large, read-mostly, randomly-accessed data (game assets, big reference tables) where you touch a few fields of a huge buffer. Wrong for typical API payloads: the API is awkward, the buffers are larger than protobuf, and you pay schema/tooling cost for a benefit you will not measure.

**`Parcelable` is not a serialization format.** It is an IPC marshalling mechanism. `Parcel`'s byte layout is explicitly not stable across Android releases, so persisting a `Parcel` to disk is a documented mistake. It is also bounded by the ~1 MB Binder transaction buffer shared per process. Use it for `Intent` extras and saved state; use protobuf/JSON for anything durable.

### 5 · Example

```protobuf
// user.proto — the contract. Field numbers are permanent.
syntax = "proto3";
package com.example.sync;
option java_package = "com.example.sync.proto";
option java_multiple_files = true;

message UserPrefs {
  // 1..15 = one tag byte. Put the hot, frequently-repeated fields here.
  string user_id       = 1;
  Theme  theme         = 2;
  bool   analytics_opt_in = 3;

  reserved 4;                    // was `legacy_flag`, deleted in v2.
  reserved "legacy_flag";        // never reuse 4 — old messages would decode into the new field.

  repeated string muted_topics = 5;
  int64  updated_at_epoch_ms   = 16;   // cold field, two tag bytes, fine.

  enum Theme { THEME_UNSPECIFIED = 0; LIGHT = 1; DARK = 2; SYSTEM = 3; }
}
```

```kotlin
// Proto DataStore: the generated default instance IS the migration story.
object UserPrefsSerializer : Serializer<UserPrefs> {
    override val defaultValue: UserPrefs = UserPrefs.getDefaultInstance()

    override suspend fun readFrom(input: InputStream): UserPrefs =
        try {
            UserPrefs.parseFrom(input)
        } catch (e: InvalidProtocolBufferException) {
            throw CorruptionException("Cannot read UserPrefs", e)
        }

    override suspend fun writeTo(t: UserPrefs, output: OutputStream) = t.writeTo(output)
}

val Context.userPrefs: DataStore<UserPrefs> by dataStore(
    fileName = "user_prefs.pb",
    serializer = UserPrefsSerializer,
)

// gRPC: one channel for the process, a deadline on every call.
@Provides @Singleton
fun channel(): ManagedChannel =
    AndroidChannelBuilder.forAddress("grpc.example.com", 443)
        .context(appContext)          // reacts to connectivity changes
        .build()

class SyncClient(channel: ManagedChannel) {
    private val stub = SyncServiceGrpcKt.SyncServiceCoroutineStub(channel)

    suspend fun push(prefs: UserPrefs): PushAck =
        stub.withDeadlineAfter(30, TimeUnit.SECONDS).push(prefs)   // deadline is not optional

    fun updates(userId: String): Flow<UserPrefs> =
        stub.subscribe(subscribeRequest { this.userId = userId })   // server streaming → Flow
}
```

### 6 · ⚠️ Caveats & gotchas
- **Reusing a field number is unrecoverable data corruption**, and it is silent. `reserved` exists to make it a compile error; use it every time you delete a field.
- proto3 scalar fields have no "was it set?" — `0`, `""` and `false` are indistinguishable from absent. Use `optional` (reintroduced in proto3) or a wrapper message when you need tri-state.
- Enum value `0` must be the unspecified/default. A server sending a new enum value decodes as `UNRECOGNIZED` on lite clients — handle it or you crash on `when` exhaustiveness.
- Binary payloads are invisible in Charles/Chucker without a decoder. Budget for that before choosing protobuf for a debuggability-sensitive API.
- gRPC adds real APK size and a second connection/retry/deadline model that does not share OkHttp's `Dispatcher` semantics.
- Mixing `protobuf-java` and `protobuf-javalite` on one classpath produces duplicate-class build failures. Pick lite and enforce it with a dependency constraint.
- Never persist a `Parcel`, and never send more than a few hundred KB through a Binder transaction.

### 7 · 🧠 Misconceptions
- *"Protobuf is smaller so it is always faster."* The size win is real (commonly 30–60 % vs JSON, more with many repeated keys), but on a warm connection the difference is often smaller than one RTT of jitter. Choose protobuf for the **schema and evolution guarantees** first.
- *"Field names don't matter in protobuf."* They don't on the wire, but they are the generated API. Renaming is source-breaking for every consumer.
- *"`Parcelable` is faster than JSON so I'll cache with it."* It is faster *for IPC*. Persisting it is documented as unsupported and breaks on OS upgrade.
- *"gRPC replaces REST for mobile."* It is a strong fit for streaming and for internal service-to-service traffic. For a public mobile API, browser support, CDN caching, debuggability and proxy compatibility usually still favour HTTP+JSON.
- *"kotlinx `ProtoBuf` is protobuf."* It writes a compatible wire format from `@ProtoNumber` annotations, but it is experimental and does not consume `.proto` schemas — so it is not interoperable with a protoc-generated contract unless you keep the numbers in sync by hand.
- *"CBOR is protobuf with less setup."* CBOR has no schema and therefore none of protobuf's evolution guarantees.

### 8 · ✅❌ Pros & cons

| Axis | Protobuf/gRPC | CBOR | FlatBuffers |
|---|---|---|---|
| Payload size | 30–60 % smaller than JSON | Modestly smaller than JSON | Larger than protobuf |
| Parse cost | Fast, allocates message objects | Fast | **Zero** — direct offset access |
| Schema & evolution | ✅ Enforced by field numbers | ❌ None | ✅ Schema, with its own rules |
| Codegen required | ✅ `protoc` + Gradle plugin | ❌ | ✅ `flatc` |
| APK size | +lite runtime; +gRPC is significant | Small (kotlinx module) | Small runtime, awkward API |
| Debuggability | ❌ Opaque without tooling | ❌ Opaque | ❌ Opaque |
| Android fit | ✅ Proto DataStore, gRPC | Niche (WebAuthn/COSE) | Niche (large read-mostly data) |

### 9 · 🎯 When to use / avoid

| Requirement | Choice |
|---|---|
| Typed, migratable on-device preferences/state | **Proto DataStore** (protobuf-javalite) — see [11 · Data & Persistence](11-data-and-persistence.md) |
| Public mobile API, external consumers, CDN caching | HTTP + JSON with kotlinx.serialization |
| Internal API you control on both ends, streaming needed | gRPC + protobuf |
| Bandwidth-critical payloads on metered networks | Protobuf |
| Human-editable configuration | JSON or YAML — never a binary format |
| Passkeys / WebAuthn attestation objects | CBOR (you will be decoding, not choosing) |
| Multi-MB read-mostly asset tables, random access | FlatBuffers |
| Passing data between Activities/processes | `Parcelable`/`Bundle`, under 1 MB, never persisted |

### 10 · 🔍 How to observe it
- `protoc --decode_raw < payload.bin` prints field numbers and values without the schema — the fastest way to inspect an unknown protobuf body.
- gRPC: `ManagedChannel.getState(false)` for connectivity, and channelz/logging for RPC-level detail; deadline exceeded surfaces as `StatusRuntimeException` with `DEADLINE_EXCEEDED`.
- Measure real payload sizes with an OkHttp network interceptor recording `response.body.contentLength()` before deciding protobuf is worth the debuggability cost.
- APK Analyzer for the size delta after adding gRPC.
- Proto DataStore: read the `.pb` file off the device with `adb` and `protoc --decode` it against your schema.

### 11 · 📚 References
- <https://protobuf.dev/>
- <https://protobuf.dev/reference/java/java-generated/>
- <https://grpc.io/docs/languages/kotlin/>
- <https://developer.android.com/reference/android/os/Parcelable>
- <https://github.com/Kotlin/kotlinx.serialization>

---

## Bitmap memory fundamentals

🔴 **The arithmetic every Android engineer must be able to do in their head.** Image OOMs are not mysterious; they are multiplication.

### 1 · In one line
A decoded bitmap costs `width × height × bytesPerPixel` — **`ARGB_8888` = 4 B/px, `RGB_565` = 2 B/px** — so a 4000 × 3000 photo is 48 MB regardless of the 2 MB JPEG it came from, and the only real fix is to decode it smaller.

### 2 · The problem it solves
JPEG/WebP/AVIF are compressed *for transport*. The GPU and the `Canvas` need uncompressed pixels. The compression ratio between the two is typically 10–30×, which means file size is a useless proxy for memory cost — and it is exactly the proxy every developer's intuition reaches for. A gallery of twenty "small, 1.5 MB" photos is a gigabyte of pixels if you decode them at full resolution.

### 3 · Why it was designed this way
Android exposed the sizing decision to the developer (`BitmapFactory.Options`) rather than hiding it, because only the app knows the display size — and the decoder must know the target size *before* it allocates, since resizing after decode means paying full cost anyway. That is why the canonical pattern is a **two-pass decode**: read the bounds cheaply, compute a sample size, then decode for real.

The pixel-storage location has moved twice. Before Android 3.0 pixels lived in native memory with manual `recycle()`; from 3.0 to 7.1 they lived on the Java heap (which is why `OutOfMemoryError` from bitmaps was the defining Android crash of that era); **since Android 8.0 (API 26) they are back in native memory**, tracked by `NativeAllocationRegistry` and freed by GC without explicit recycling.

### 4 · 🏗️ How it works internally

| `Bitmap.Config` | Bytes/px | 1080 × 2400 full screen | Notes |
|---|---:|---:|---|
| `ALPHA_8` | 1 | 2.6 MB | Mask only, no colour |
| `RGB_565` | 2 | 5.2 MB | No alpha; visible banding on gradients |
| `ARGB_8888` | 4 | **10.4 MB** | The default; what you get unless you ask otherwise |
| `RGBA_F16` | 8 | 20.7 MB | Wide gamut / HDR |
| `HARDWARE` | 4 (in graphics memory) | 10.4 MB, not on the Java heap | API 26+; immutable, no `getPixels`, cannot be drawn into |

Worked examples worth memorising:

- 4000 × 3000 (12 MP camera photo) `ARGB_8888` = **48 MB**.
- The same photo into a 48 dp avatar at 3× density (144 px) needs **81 KB** — a factor of ~600.
- A `LazyColumn` holding 20 undownsampled 12 MP photos in a memory cache = 960 MB. This is the bug.

**`Bitmap.Config.HARDWARE`** (API 26+) stores pixels in graphics memory as an immutable `GraphicBuffer`, shared with the GPU. It removes Java-heap and native-heap pressure and makes drawing cheaper (no upload per frame). The costs: it cannot be mutated, `getPixels()`/`copyPixelsToBuffer` fail, it cannot be used as a `Canvas` target or with `inBitmap`, and each one consumes a **file descriptor** — which is why image loaders cap how many they create. It is not free memory; it is memory in a different accounting bucket that still counts toward the device's total and toward your app's graphics footprint.

**Two-pass decoding:**

1. `BitmapFactory.Options().apply { inJustDecodeBounds = true }` → decode returns `null` but populates `outWidth`, `outHeight`, `outMimeType`. No pixels are allocated.
2. Compute `inSampleSize` — the decoder honours **powers of two** and rounds down to the nearest one, so `inSampleSize = 3` behaves as 2. Then decode with `inJustDecodeBounds = false`.

`inSampleSize = 4` divides both dimensions by 4, so memory drops by **16×**. That quadratic relationship is the whole game.

Other relevant options: `inPreferredConfig` (request `RGB_565` for opaque photos), `inBitmap` (reuse an existing mutable bitmap's allocation — since API 19 the only requirement is that the new bitmap's byte count fits the reused one's `getAllocationByteCount()`), `inScaled`/`inDensity`/`inTargetDensity` (density-aware scaling), `inPremultiplied`.

**`ImageDecoder`** (API 28+) is the modern replacement for `BitmapFactory`: `ImageDecoder.decodeBitmap(source) { decoder, info, _ -> decoder.setTargetSize(w, h) }` performs the sizing in one pass with the exact size (not just powers of two), supports animated GIF/WebP via `decodeDrawable` → `AnimatedImageDrawable`, and handles HEIF. `decodeDrawable` produces hardware bitmaps by default.

### 5 · Example

```kotlin
/** The arithmetic, made explicit. Keep this in your head, not in a utility class. */
fun bitmapBytes(width: Int, height: Int, config: Bitmap.Config): Long =
    width.toLong() * height * when (config) {
        Bitmap.Config.ALPHA_8 -> 1
        Bitmap.Config.RGB_565 -> 2
        Bitmap.Config.RGBA_F16 -> 8
        else -> 4                       // ARGB_8888 and HARDWARE
    }
// bitmapBytes(4000, 3000, ARGB_8888) == 48_000_000

/** Canonical two-pass decode. Every image loader does a more sophisticated version of this. */
fun decodeSampled(file: File, reqWidth: Int, reqHeight: Int): Bitmap? {
    // Pass 1: bounds only. inJustDecodeBounds allocates nothing and returns null.
    val bounds = BitmapFactory.Options().apply { inJustDecodeBounds = true }
    BitmapFactory.decodeFile(file.path, bounds)

    // Pass 2: decode at a size we can afford.
    val opts = BitmapFactory.Options().apply {
        inSampleSize = calculateInSampleSize(bounds.outWidth, bounds.outHeight, reqWidth, reqHeight)
        inPreferredConfig = Bitmap.Config.RGB_565   // opaque photo: halve the memory
    }
    return BitmapFactory.decodeFile(file.path, opts)
}

/** The decoder rounds DOWN to a power of two, so compute one directly. */
fun calculateInSampleSize(srcW: Int, srcH: Int, reqW: Int, reqH: Int): Int {
    var sampleSize = 1
    while (srcH / (sampleSize * 2) >= reqH && srcW / (sampleSize * 2) >= reqW) {
        sampleSize *= 2      // 1, 2, 4, 8… each step is a 4× memory reduction
    }
    return sampleSize
}

/** API 28+: exact target size in a single pass, no power-of-two rounding. */
@RequiresApi(Build.VERSION_CODES.P)
fun decodeExact(file: File, targetW: Int, targetH: Int): Bitmap =
    ImageDecoder.decodeBitmap(ImageDecoder.createSource(file)) { decoder, info, _ ->
        val scale = maxOf(info.size.width / targetW, info.size.height / targetH, 1)
        decoder.setTargetSize(info.size.width / scale, info.size.height / scale)
        decoder.allocator = ImageDecoder.ALLOCATOR_SOFTWARE   // only if you must read/mutate pixels
    }
```

### 6 · ⚠️ Caveats & gotchas
- **File size tells you nothing about memory.** A 200 KB PNG can be 8000 × 8000 (256 MB decoded). Always check `outWidth`/`outHeight` first.
- `inSampleSize` is rounded down to a power of two by `BitmapFactory`. Requesting 3 gives you 2 — and twice the memory you budgeted.
- Hardware bitmaps consume file descriptors. Thousands of them exhaust the per-process FD limit and manifest as unrelated `IOException`s on file or socket operations.
- Never call `bitmap.recycle()` on a bitmap owned by Coil or Glide. The loader may still have it in a cache and will hand a recycled bitmap to the next request.
- `RGB_565` has no alpha channel. Using it for images with transparency produces black backgrounds; using it for gradients produces visible banding.
- On a `Canvas`, drawing a large bitmap scaled down still uploads the full texture. Downsample at decode time, not at draw time.
- `Bitmap.createScaledBitmap` allocates the source **and** the destination — briefly holding both.
- Vector drawables and `Painter`s have no bitmap cost at all; for icons, do not decode a PNG.

### 7 · 🧠 Misconceptions
- *"Hardware bitmaps are free memory."* They move the allocation to graphics memory. It still counts toward the device's memory, still shows in the profiler's *Graphics* category, and still triggers `onTrimMemory`.
- *"`OutOfMemoryError` means the device is out of RAM."* Pre-API-26 it meant the Java heap limit (often 128–512 MB, set per device) was exceeded. Since API 26 bitmaps are native, so bitmap pressure shows up as low-memory kills rather than clean OOMs — often *harder* to diagnose.
- *"Compose `Image` handles sizing for me."* `Modifier.size()` constrains layout, not decode. A full-resolution `ImageBitmap` in a 48 dp box is still full resolution in memory.
- *"`inSampleSize = 2` halves memory."* It halves each dimension, so it **quarters** memory.
- *"I should recycle bitmaps to be safe."* Since API 26 `recycle()` is essentially a no-op-with-risk for loader-owned bitmaps. Let the loader and GC do it.
- *"Loading at screen resolution is fine."* It is fine for one full-screen image. It is not fine for a scrolling list of them.

### 8 · ✅❌ Pros & cons

| Decision | ✅ Gain | ❌ Cost |
|---|---|---|
| Downsample at decode | Quadratic memory reduction; faster decode; less GC | Slight quality loss if you undershoot the display size |
| `RGB_565` instead of `ARGB_8888` | 50 % memory | No alpha; banding on gradients; wrong for UI assets |
| `HARDWARE` config | Off the Java/native heap; cheaper to draw | Immutable; no pixel access; consumes FDs; API 26+ |
| `inBitmap` reuse | Fewer allocations, less GC churn in lists | Requires a pool and mutable bitmaps; incompatible with `HARDWARE` |
| `ImageDecoder` | Exact sizing, animated formats, one pass | API 28+; different API surface from `BitmapFactory` |
| Let a loader do it | Correct by default, with caches and cancellation | A dependency, and a configuration surface to learn |

### 9 · 🎯 When to use / avoid

| Situation | Approach |
|---|---|
| Any network or file image in a list | [Coil 3](#coil-3-) or [Glide](#glide-picasso--fresco) — never hand-rolled |
| Full-screen photo viewer with zoom | Decode a downsampled version for display; use `BitmapRegionDecoder` for zoomed tiles |
| Icons and simple shapes | Vector drawables / Compose `Painter` — zero bitmap cost |
| Opaque photos, memory-constrained device | `RGB_565` |
| Anything with transparency | `ARGB_8888`; `RGB_565` is not an option |
| You need to read or edit pixels | **Not** `HARDWARE`; use `ALLOCATOR_SOFTWARE` / `inPreferredConfig` |
| Generating a thumbnail once and caching it | Decode sampled, save the small file, never re-decode the original |

### 10 · 🔍 How to observe it
- Android Studio **Memory Profiler**: the *Graphics* and *Native* categories are where bitmaps live since API 26. A rising Graphics number during scroll is undownsampled images.
- `bitmap.allocationByteCount` — the real allocation, which can exceed `byteCount` for a reused bitmap.
- `Debug.getNativeHeapAllocatedSize()` sampled around an image-heavy screen.
- Capture a heap dump and look at bitmap counts and dimensions — `outWidth`/`outHeight` far larger than any view is the smoking gun.
- Perfetto: decode work shows as long `Bitmap` / decoder slices on a background thread; if it appears on the main thread, that is your jank.
- `adb shell dumpsys meminfo <package>` — the *Graphics* line.

### 11 · 📚 References
- <https://developer.android.com/topic/performance/graphics/load-bitmap>
- <https://developer.android.com/topic/performance/graphics/manage-memory>
- <https://developer.android.com/reference/android/graphics/Bitmap.Config>
- <https://developer.android.com/reference/android/graphics/BitmapFactory.Options>
- <https://developer.android.com/reference/android/graphics/Bitmap>

---

## Coil 3 🟢

🟢 **Default for new Compose apps.** Kotlin-first, coroutine-native, and in 3.x a genuine Kotlin Multiplatform library.

### 1 · In one line
Coil is a coroutine-native image loader whose `ImageLoader` executes an `ImageRequest` through a mapper → key → memory cache → disk cache → fetcher → decoder → transform pipeline, with Compose integration (`AsyncImage`, `SubcomposeAsyncImage`, `rememberAsyncImagePainter`) as a first-class target rather than an add-on.

### 2 · The problem it solves
Glide and Picasso were designed for `ImageView` and the View lifecycle. In Compose there is no `View` to attach to, no `onDetachedFromWindow` to cancel on, and the size a composable will be measured at is not known when the request starts. Bolting a View-era loader onto Compose produces either requests that never cancel or images decoded at the wrong size. Coil was rewritten around coroutines and composition, so cancellation is structured concurrency and sizing comes from Compose constraints.

### 3 · Why it was designed this way
Three decisions define Coil 3:

- **Coroutines as the concurrency model**, so a request is a suspending function and cancellation is free — leaving composition cancels the job, which cancels the fetch and the decode.
- **Multiplatform**, using Skiko/Skia off Android. This forced `Drawable` to be replaced by a Coil-owned `Image` interface and `Context` by `PlatformContext` in common code.
- **Networking is opt-in.** `coil-core` no longer loads network images by default; you add `coil-network-okhttp` or `coil-network-ktor3`. This is a deliberate change so consumers can pick their HTTP stack, or ship no network dependency at all for local-only images.

### 4 · 🏗️ How it works internally

Artifacts (group `io.coil-kt.coil3`, package `coil3`):

| Artifact | Contents |
|---|---|
| `coil` | `coil-core` + the Android system decoders |
| `coil-core` | The engine. **No network support.** |
| `coil-compose` / `coil-compose-core` | `AsyncImage`, `SubcomposeAsyncImage`, `rememberAsyncImagePainter` |
| `coil-network-okhttp` / `coil-network-ktor3` | The network fetcher; one is required for `http(s)://` |
| `coil-gif`, `coil-svg`, `coil-video` | Optional decoders (`gif`/`video` remain Android-only) |

Request execution: **mappers** normalise the model (`String` → `Uri`), **keyers** produce the memory-cache key from model + size + transformations, the **memory cache** (a weak-reference layer plus an LRU of strong references) is checked, then the **disk cache** (`DiskCache`, an Okio `DiskLruCache`), then a **`Fetcher`** produces bytes or a drawable, then a **`Decoder`** turns them into an `Image`, then `Transformation`s run.

First-party fetchers and decoders are registered automatically through a **service loader**, which is why adding `coil-svg` to the classpath is sufficient; disable with `ImageLoader.Builder.serviceLoaderEnabled(false)`.

**Sizing** is the part that determines your memory bill:

- `AsyncImage` resolves size from the Compose layout constraints, so a 48 dp box decodes a 48 dp image.
- `rememberAsyncImagePainter` in Coil 3 **defaults to `Size.ORIGINAL`** — its `SizeResolver` no longer waits for the first `onDraw`. If you use it without supplying a size, you decode the original resolution. This is the single most important Coil 3 behaviour change to know.
- `SubcomposeAsyncImage` measures using subcomposition, which gives accurate constraints for `loading`/`error` slots but is **measurably slower** — avoid it inside hot `LazyColumn`/`LazyGrid` items.
- `Precision.EXACT` vs `Precision.INEXACT` decides whether the decoded bitmap must match the requested size exactly (a cache-key concern: `INEXACT` allows reusing a slightly larger cached bitmap).
- `maxBitmapSize` defaults to 4096 × 4096 as an accidental-OOM guard; set it to `Size.ORIGINAL` only deliberately.

**Caching.** `MemoryCache` is sized by `maxSizePercent(context, 0.25)` by default. `DiskCache` is an Okio LRU. Note that **Coil 3 does not respect HTTP cache-control headers by default** — a deliberate change from Coil 2, configurable through the network artifact. `ImageRequest.Builder.memoryCachePolicy`/`diskCachePolicy`/`networkCachePolicy` take `CachePolicy.ENABLED`/`READ_ONLY`/`WRITE_ONLY`/`DISABLED`.

**Other Coil 3 changes worth knowing:** `Coil` → `SingletonImageLoader`; `ImageLoaderFactory` → `SingletonImageLoader.Factory`; `Parameters` → `Extras` (identity-based, no string keys); `AsyncImagePainter.state` is now a `StateFlow`; a file's last-modified timestamp is no longer part of the cache key by default (it required a main-thread disk read).

### 5 · Example

```kotlin
// Application: one ImageLoader for the process, configured once.
class App : Application(), SingletonImageLoader.Factory {
    override fun newImageLoader(context: PlatformContext): ImageLoader =
        ImageLoader.Builder(context)
            .memoryCache {
                MemoryCache.Builder().maxSizePercent(context, 0.25).build()
            }
            .diskCache {
                DiskCache.Builder()
                    .directory(cacheDir.resolve("image_cache").toOkioPath())
                    .maxSizeBytes(256L * 1024 * 1024)
                    .build()
            }
            .crossfade(true)
            .build()
}

// ✅ AsyncImage: size comes from the layout constraints, so a 48 dp avatar decodes at 48 dp.
@Composable
fun Avatar(url: String?, modifier: Modifier = Modifier) {
    AsyncImage(
        model = ImageRequest.Builder(LocalPlatformContext.current)
            .data(url)
            .crossfade(true)
            .precision(Precision.INEXACT)   // allow cache reuse at a near-enough size
            .build(),
        contentDescription = stringResource(R.string.cd_avatar),
        contentScale = ContentScale.Crop,
        modifier = modifier.size(48.dp).clip(CircleShape),
    )
}

// ❌ rememberAsyncImagePainter without a size: Coil 3 defaults to Size.ORIGINAL,
//    so this decodes the full-resolution image into a 48 dp box.
val bad = rememberAsyncImagePainter(model = url)

// ✅ Same API, sized explicitly.
@Composable
fun SizedPainterAvatar(url: String) {
    val density = LocalDensity.current
    val px = with(density) { 48.dp.roundToPx() }
    val painter = rememberAsyncImagePainter(
        model = ImageRequest.Builder(LocalPlatformContext.current)
            .data(url)
            .size(px, px)       // ← required; do not rely on inference here
            .build(),
    )
    Image(painter, contentDescription = null, modifier = Modifier.size(48.dp))
}
```

```kotlin
// build.gradle.kts — coil-core has NO network support; the network artifact is required.
dependencies {
    implementation("io.coil-kt.coil3:coil-compose:<version>")
    implementation("io.coil-kt.coil3:coil-network-okhttp:<version>")   // reuse your OkHttpClient
}
```

### 6 · ⚠️ Caveats & gotchas
- **`coil-core` alone cannot load `http(s)://` URLs.** Missing the network artifact produces a failed request, not a build error. This is the most common Coil 2 → 3 migration bug.
- `rememberAsyncImagePainter` defaults to `Size.ORIGINAL`. Supply a size or use `AsyncImage`.
- `SubcomposeAsyncImage` costs subcomposition per item; do not use it as the default in lists.
- Cache-control headers are ignored by default in Coil 3; if you relied on server-driven expiry, configure it explicitly.
- Coil 3 changed Maven coordinates (`io.coil-kt` → `io.coil-kt.coil3`) and package (`coil` → `coil3`) so both majors can coexist — which means a transitive dependency can silently pull Coil 2 alongside your Coil 3.
- `maxBitmapSize` caps output at 4096 × 4096 by default; a deliberately huge image is downsampled rather than faithfully decoded.
- Sharing your API `OkHttpClient` with the image loader means images and API calls share the [`Dispatcher`](#dispatcher--concurrency) per-host budget. Usually you want `newBuilder()` with a separate dispatcher.
- `Drawable` is `Image` in common code; Android-specific code needs `Drawable.asImage()` / `Image.asDrawable(resources)`.

### 7 · 🧠 Misconceptions
- *"Coil is just Glide with a Kotlin API."* Different architecture: coroutine-scoped cancellation, composition-driven sizing, a service-loader component registry, and a multiplatform core.
- *"Coil 3 is Compose-only."* It works with `ImageView` via `ImageView.load(url)` and with any `Target`. Compose is the first-class integration, not the only one.
- *"The disk cache gives me offline images."* It gives you *recently used* images subject to LRU eviction, in a directory the system can reclaim. Genuinely offline media needs deliberate storage.
- *"`Modifier.size(48.dp)` guarantees a 48 dp decode."* Only via `AsyncImage`'s constraint-based `SizeResolver`. A painter with `Size.ORIGINAL` ignores it.
- *"Coil is smaller than Glide, so it is always the right pick."* If your app is `RecyclerView`-based with heavy `BitmapPool` reuse tuning, Glide's View-era machinery may still serve you better.

### 8 · ✅❌ Pros & cons

| Axis | Reality |
|---|---|
| ✅ Compose-native | `AsyncImage` is restartable and skippable; sizing comes from constraints |
| ✅ Cancellation | Structured concurrency — leaving composition cancels fetch and decode |
| ✅ KMP | Android, JVM, iOS, macOS, JS, WASM from one source set |
| ✅ Modular | Pay only for the decoders and the network stack you use |
| ✅ Reuses OkHttp | `coil-network-okhttp` shares your interceptors and pool if you let it |
| ❌ Migration cost | Coil 2 → 3 changed coordinates, package, network defaults and painter sizing |
| ❌ Sharp default | `rememberAsyncImagePainter` at `Size.ORIGINAL` is an easy memory bug |
| ❌ Smaller ecosystem | Fewer StackOverflow answers than Glide; fewer third-party integrations |
| ❌ No `BitmapPool` | No `inBitmap` reuse equivalent to Glide's; matters most on low-end devices |

### 9 · 🎯 When to use / avoid

| Situation | Choice |
|---|---|
| New Compose app | **Coil 3** |
| KMP app sharing UI (Compose Multiplatform) | Coil 3 — the only mainstream option |
| Existing View-based app on Glide | Stay on [Glide](#glide-picasso--fresco); migration is cost with no user benefit |
| Local-only images (resources, files), no network | `coil-core` alone — genuinely no network dependency |
| Extremely low-end device fleet, `RecyclerView`, allocation-bound | Glide's `BitmapPool` may still win; measure |
| Loading one image, once, no caching needed | `ImageDecoder` directly; a loader is overkill |

### 10 · 🔍 How to observe it
- `ImageLoader.Builder.logger(DebugLogger())` prints the resolved size, cache key and which cache serviced each request — the fastest way to confirm you are not decoding at original size.
- `imageLoader.memoryCache?.size` / `maxSize` for cache pressure; `AsyncImagePainter.state` (a `StateFlow`) for per-image `Loading`/`Success`/`Error` with the `DataSource` that served it.
- Memory Profiler *Graphics* category during a scroll — flat means sizing is right.
- Perfetto for decode/transform slices correlated with dropped frames.
- APK Analyzer to confirm which `coil3` artifacts actually shipped.

### 11 · 📚 References
- <https://coil-kt.github.io/coil/>
- <https://coil-kt.github.io/coil/compose/>
- <https://coil-kt.github.io/coil/network/>
- <https://coil-kt.github.io/coil/image_loaders/>
- <https://coil-kt.github.io/coil/image_pipeline/>
- <https://coil-kt.github.io/coil/upgrading_to_coil3/>
- <https://developer.android.com/develop/ui/compose/graphics/images/loading>

---

## Glide, Picasso & Fresco

✅ **Glide's signature idea — the lifecycle-aware `RequestManager` — is still the best answer for View-based apps.**

### 1 · In one line
`Glide.with(fragment)` returns a `RequestManager` bound to that lifecycle, so requests pause on `onStop`, resume on `onStart` and are cleared on `onDestroy` **without the developer writing any cancellation code** — an idea that predates and outlives the library's other features.

### 2 · The problem it solves
In a `RecyclerView`, a cell is recycled while its image request is in flight. Without lifecycle binding you get three bugs at once: the wrong image flashes into a reused cell, work continues for a screen the user has left, and the `Target` holds a reference to a detached `View`. Every app that hand-rolled image loading wrote — and got wrong — the same cancellation logic.

Glide also attacked the pre-API-26 reality that bitmaps lived on the Java heap: `BitmapPool` reuse via `inBitmap` meant a scrolling list allocated almost nothing after the first screenful, which on a 2015 device was the difference between smooth and unusable.

### 3 · Why it was designed this way
Glide's answer to lifecycle was structural rather than API-based: `RequestManagerRetriever` attaches an **invisible, headless fragment** (or a lifecycle observer, depending on what you pass to `with()`) to the host, and that fragment forwards lifecycle events to the `RequestManager`. The developer opts in simply by choosing the right argument to `with()` — which is also the failure mode, because `Glide.with(applicationContext)` gets **no lifecycle at all**.

`BitmapPool` exists because `inBitmap` requires *someone* to keep mutable bitmaps around, bucketed by allocation size. Glide made that a first-class subsystem sized from a `MemorySizeCalculator` that accounts for screen size and device memory class.

### 4 · 🏗️ How it works internally

**Lifecycle.** `Glide.with(activity | fragment | view | context)`:

| Argument | Lifecycle scope | Behaviour |
|---|---|---|
| `Fragment` / `Activity` | That component | Pause on stop, resume on start, clear on destroy |
| `View` | The View's host fragment/activity, found by walking up | Same, plus cancel on detach |
| `Context` that is an `Activity` | That activity | Same |
| **`applicationContext`** | **None** | **Requests never auto-cancel.** Only for genuinely process-scoped work |

**Engine.** A request key is built from model, width, height, transformations, options and signature. Lookup order: `ActiveResources` (a weak-reference map of resources currently in use) → `LruResourceCache` (memory) → `DiskLruCacheWrapper` (disk) → fetch. Reference counting on `EngineResource` is what lets Glide know when a bitmap can return to the pool.

**`DiskCacheStrategy`:**

| Value | Stores | Use |
|---|---|---|
| `AUTOMATIC` (default) | `DATA` for remote sources, `RESOURCE`/`NONE` for local | Correct almost always |
| `DATA` | The original pre-decode bytes | Re-transform later at different sizes from one cached download |
| `RESOURCE` | The decoded and transformed result | Fastest re-display at the same size; larger per-size cost |
| `ALL` | Both | Costly; only when you both re-transform and re-display heavily |
| `NONE` | Nothing | Signed URLs, one-shot images, or content that must not persist |

**`BitmapPool`.** `LruBitmapPool` sized by `MemorySizeCalculator`. On API 19+ `SizeConfigStrategy` buckets bitmaps by `(allocationByteCount, config)`, because `inBitmap` since API 19 only requires the new bitmap to *fit*. Recycled bitmaps go back to the pool instead of to the GC. Hardware bitmaps cannot participate — which is why Glide's hardware-bitmap support and its pool are in tension, and why `HardwareConfigState` limits how many hardware bitmaps exist at once (they consume file descriptors).

**Other machinery:** `RequestOptions`/`RequestBuilder` (`override(w, h)`, `placeholder`, `error`, `format(DecodeFormat.PREFER_RGB_565)`, `signature(ObjectKey(version))`, `transform(...)`); `thumbnail(0.25f)` fires a parallel quarter-size request that displays first and is replaced by the full one; `preload()` warms the cache ahead of scroll; a custom `ModelLoader<Model, Data>` teaches Glide to load your own model type (an authenticated internal URI, for example), registered via an `@GlideModule AppGlideModule`/`LibraryGlideModule`.

**Picasso 🔵.** Square's original loader: `Picasso.get().load(url).into(imageView)`. Simple, small, `ImageView`-centric. No Compose integration. The repository is **not archived but has seen no release activity since 2024** — treat it as dormant: fine to maintain, not a choice for new work.

**Fresco 🔵.** Facebook's pipeline with `SimpleDraweeView` and `DraweeHierarchy`. Its historical advantage was storing bitmaps in **ashmem** (purgeable native memory) when Android kept bitmaps on the Java heap — a large win on Android 4.x–7.x that **API 26 made largely moot** by moving all bitmap pixels to native memory. It remains actively maintained and is still strong on progressive JPEG, animated formats and aggressive memory control, at a significant APK-size cost and with an API that does not resemble anything else in the ecosystem.

### 5 · Example

```kotlin
// ✅ Lifecycle-bound: pauses on stop, cancels on destroy, no manual cleanup.
fun ImageView.bindPoster(url: String, version: String) {
    Glide.with(this)                                   // View → finds the host lifecycle
        .load(url)
        .diskCacheStrategy(DiskCacheStrategy.AUTOMATIC)
        .signature(ObjectKey(version))                 // cache-bust when the server version changes
        .thumbnail(0.25f)                              // show a quarter-size image immediately
        .override(width.coerceAtLeast(1), height.coerceAtLeast(1))
        .centerCrop()
        .placeholder(R.drawable.poster_placeholder)
        .error(R.drawable.poster_error)
        .into(this)
}

// ❌ No lifecycle: requests continue after the screen is gone and the target leaks.
fun ImageView.bindLeaky(url: String) {
    Glide.with(context.applicationContext).load(url).into(this)
}

// Prefetch the next page so images are warm before the user scrolls to them.
fun preloadPage(context: Context, urls: List<String>, widthPx: Int, heightPx: Int) {
    val manager = Glide.with(context)
    urls.forEach { url -> manager.load(url).preload(widthPx, heightPx) }
}

// Custom ModelLoader: teach Glide to load an authenticated internal media id.
class MediaIdLoader(private val tokens: TokenStore) : ModelLoader<MediaId, InputStream> {
    override fun handles(model: MediaId) = true
    override fun buildLoadData(model: MediaId, width: Int, height: Int, options: Options) =
        ModelLoader.LoadData(
            ObjectKey("${model.id}:$width:$height"),
            AuthenticatedMediaFetcher(model, tokens, width, height),
        )
}
```

### 6 · ⚠️ Caveats & gotchas
- **`Glide.with(applicationContext)` disables the feature you chose Glide for.** Always pass the `View`, `Fragment` or `Activity`.
- Calling `Glide.with()` after `onDestroy` throws `IllegalArgumentException` ("You cannot start a load for a destroyed activity") — a common crash from callbacks that outlive the screen.
- Glide's annotation processor (`AppGlideModule`/`GlideApp` generation) is a Java annotation processor, so a Kotlin project needs KAPT for it. In a KSP2-standard build that is a real friction point; you can avoid it entirely by using `Glide.with(...)` + `RequestOptions` and skipping generated `GlideApp`.
- `BitmapPool` reuse requires **mutable** bitmaps, so it is mutually exclusive with hardware bitmaps for the same image.
- Never `recycle()` a Glide-owned bitmap; the pool may hand it out again.
- `signature()` is the only reliable cache-buster for a URL whose content changed. Appending `?t=` defeats the disk cache and re-downloads every time.
- Glide's APK contribution is larger than Coil's, and it brings its own disk cache separate from OkHttp's.
- Fresco's `SimpleDraweeView` requires `Fresco.initialize()` before any view inflates — a common startup crash after adding it.

### 7 · 🧠 Misconceptions
- *"Glide is obsolete because Compose exists."* Glide remains excellent for `RecyclerView`/`View` apps, and its `BitmapPool` still helps on low-end devices. Its weakness is Compose ergonomics, not correctness.
- *"`DiskCacheStrategy.ALL` is the safest choice."* It stores both the original *and* every transformed variant — often several times the disk of `AUTOMATIC` for no benefit.
- *"Fresco is better because of ashmem."* That advantage was against the Java-heap bitmap era. Since API 26 all bitmaps are in native memory.
- *"Picasso is maintained because the repo isn't archived."* No releases since 2024. Treat it as dormant.
- *"`thumbnail()` doubles my network traffic."* `thumbnail(0.25f)` reuses the same source; with `DiskCacheStrategy.DATA` the bytes are downloaded once and decoded twice.
- *"Glide's memory cache is the same as its bitmap pool."* The cache holds *results* keyed by request; the pool holds *empty allocations* ready to be decoded into. Different subsystems.

### 8 · ✅❌ Pros & cons

| Axis | Coil 3 🟢 | Glide ✅ | Picasso 🔵 | Fresco 🔵 |
|---|---|---|---|---|
| Primary UI target | Compose (also Views) | Views (Compose via a separate integration) | `ImageView` only | `SimpleDraweeView` |
| Concurrency model | Coroutines | Executors + callbacks | Executors + callbacks | Own executor pipeline |
| Lifecycle handling | Composition scope + `LifecycleOwner` | **`RequestManager` — the reference implementation** | Tag-based cancellation on the `ImageView` | Drawee attach/detach |
| Bitmap reuse | No pool | **`BitmapPool` + `inBitmap`** | No pool | Own native pools |
| KMP | ✅ Android, JVM, iOS, macOS, JS, WASM | ❌ | ❌ | ❌ |
| APK size | Smallest of the four | Larger | Small | Largest |
| Maintenance (Aug 2026) | Active | Active | **Dormant — no releases since 2024** | Active |
| Animated formats | `coil-gif` (Android) | GIF/WebP built in | ❌ | Best-in-class, progressive JPEG |
| Build friction | KSP-free, no processor | KAPT for `AppGlideModule` (optional) | None | Requires explicit `initialize()` |
| **Recommendation** | **New Compose/KMP apps** | **View-heavy or allocation-bound apps** | Maintain only | Only for progressive JPEG / extreme memory control |

### 9 · 🎯 When to use / avoid

| Situation | Choice |
|---|---|
| New Compose app | [Coil 3](#coil-3-) |
| Existing `RecyclerView`-heavy app already on Glide | **Stay on Glide.** Migration buys nothing users can see |
| Very low-end device fleet, scroll allocation is the bottleneck | Glide — measure `BitmapPool` hit rate before and after |
| Compose Multiplatform | Coil 3; nothing else qualifies |
| Progressive JPEG over slow networks is a product requirement | Fresco |
| Legacy app on Picasso | Migrate to Coil (Compose) or Glide (Views) when you next touch that code |
| Mixed View + Compose codebase mid-migration | Coil handles both (`ImageView.load` and `AsyncImage`) — one loader, one cache |

### 10 · 🔍 How to observe it
- `Glide.get(context).setMemoryCategory(MemoryCategory.LOW)` in a debug build to see how the UI degrades under memory pressure.
- Glide request listeners (`.listener(object : RequestListener<Drawable> { … })`) report `DataSource.MEMORY_CACHE` / `DATA_DISK_CACHE` / `RESOURCE_DISK_CACHE` / `REMOTE` — that is your cache-hit measurement.
- `adb shell setprop log.tag.Glide VERBOSE` enables Glide's own logging, including size resolution.
- Memory Profiler *Graphics*/*Native* during a fast scroll; a flat line means the pool and sizing are doing their job.
- Systrace/Perfetto for decode slices; if they land on the main thread you have a `Target` misuse.

### 11 · 📚 References
- <https://bumptech.github.io/glide/>
- <https://bumptech.github.io/glide/doc/caching.html>
- <https://bumptech.github.io/glide/doc/configuration.html>
- <https://bumptech.github.io/glide/doc/targets.html>
- <https://square.github.io/picasso/>
- <https://github.com/facebook/fresco>
- <https://developer.android.com/topic/performance/graphics/manage-memory>

---

## Network debugging

🔴 **`HttpLoggingInterceptor.Level.BODY` in anything users can reach is a data-protection incident, not a debugging convenience.**

### 1 · In one line
Debug with **Chucker** (an OkHttp interceptor plus an in-app viewer), inspect with **Android Studio's Network Inspector** (Stetho is archived), proxy with **Charles/Proxyman** through `<debug-overrides>` — and instrument production with `EventListener` timings only, never payloads.

### 2 · The problem it solves
"The API call failed" is a claim, not a diagnosis. The failure could be DNS, TLS, a proxy, a stale token, a cache decision, a redirect losing a header, a converter rejecting a field, or a backend bug — and each has a different owner. Without payload-level and timing-level visibility, engineers guess, and QA reports become unactionable. But the same visibility, shipped to production, exports users' personal data into logs.

### 3 · Why it was designed this way
The tooling deliberately splits into two categories with different risk profiles.

**Payload-visible tools** (Chucker, `HttpLoggingInterceptor.BODY`, MITM proxies) require an interceptor or a trust-store change, so they are easy to gate on build type — and Android makes the gating structural: `<debug-overrides>` in the network security config applies **only** when the APK is debuggable, so a proxy setup physically cannot ship.

**Payload-blind tools** (`EventListener`, Perfetto) see timings and outcomes but never bodies, which is why they are the only ones appropriate for production telemetry.

Stetho occupied a third category — a Chrome DevTools bridge for network, view hierarchy and databases — and Google absorbed all three capabilities into Android Studio's App Inspection (Network Inspector, Layout Inspector, Database Inspector). Stetho's repository is **archived**.

### 4 · 🏗️ How it works internally

| Tool | Mechanism | Ships in release? | Sees payloads? |
|---|---|---|---|
| **Chucker** | OkHttp interceptor → persists transactions locally, shows a notification and an in-app UI | **No** — pair `library` (`debugImplementation`) with `library-no-op` (`releaseImplementation`) | Yes |
| **Network Inspector** (Android Studio) | Studio agent attached to a debuggable process; no app code | N/A — tooling | Yes |
| **`HttpLoggingInterceptor`** | Interceptor writing to a `Logger` | Only at `NONE`/`BASIC` | At `BODY`, yes |
| **Charles / Proxyman** | MITM proxy; requires the app to trust a user CA | No — `<debug-overrides>` is debuggable-only | Yes, decrypted |
| **`EventListener`** | Per-call OkHttp callbacks | **Yes** — the production instrument | **No** |
| **Perfetto / `Trace`** | System-wide tracing | Yes (systrace sections) | No |
| **Stetho 🔴** | Chrome DevTools bridge | Archived — do not adopt | Yes |

**`HttpLoggingInterceptor` levels:** `NONE` → `BASIC` (request line, response line, duration, size) → `HEADERS` (+ all headers) → `BODY` (+ full bodies). Two independent reasons `BODY` is dangerous: it logs PII, tokens, cookies and payment data; and it **buffers the entire body into memory** to log it, so a 50 MB download becomes a 50 MB allocation. Use `redactHeader("Authorization")` and `redactHeader("Cookie")` even at `HEADERS`.

**Where you attach matters.** As an *application* interceptor, `HttpLoggingInterceptor` shows the app's intent and runs once. As a *network* interceptor it shows the wire, including gzipped bodies and every redirect — see [The interceptor chain](#the-interceptor-chain).

**Proxying a pinned app.** A MITM proxy presents a certificate signed by its own CA. Since apps targeting API 24+ do not trust user CAs by default, you need `<debug-overrides><trust-anchors><certificates src="user"/>`. If you also use `CertificatePinner`, the proxy still fails — pinning is code, not config, so gate it on `BuildConfig.DEBUG` too. See [TLS & certificate pinning](#tls--certificate-pinning-).

### 5 · Example

```kotlin
// Interceptor stack, correctly gated. The debug-only pieces are supplied by a
// build-variant source set so the release variant cannot even reference them.
@Provides @Singleton
fun okHttpClient(
    debugInterceptors: Set<@JvmSuppressWildcards Interceptor>,   // empty in release
    metrics: NetworkMetrics,
): OkHttpClient = OkHttpClient.Builder()
    .apply { debugInterceptors.forEach(::addInterceptor) }
    .addInterceptor(
        HttpLoggingInterceptor().apply {
            // BASIC logs a request line and a duration. Never BODY outside a debug build.
            level = if (BuildConfig.DEBUG) HttpLoggingInterceptor.Level.BASIC
                    else HttpLoggingInterceptor.Level.NONE
            redactHeader("Authorization")
            redactHeader("Cookie")
            redactHeader("Set-Cookie")
        },
    )
    // EventListener is the PRODUCTION instrument: timings and outcomes, never payloads.
    .eventListenerFactory { call -> MetricsEventListener(call, metrics) }
    .build()
```

```kotlin
// src/debug/java — Chucker exists only in the debug source set.
@Module @InstallIn(SingletonComponent::class)
object DebugNetworkModule {
    @Provides @IntoSet
    fun chucker(@ApplicationContext context: Context): Interceptor =
        ChuckerInterceptor.Builder(context)
            .maxContentLength(250_000L)
            .redactHeaders("Authorization", "Cookie", "Set-Cookie")
            .alwaysReadResponseBody(false)   // true breaks streaming downloads
            .build()
}
```

```gradle
// build.gradle.kts — the no-op artifact keeps call sites compiling without shipping the UI.
dependencies {
    debugImplementation("com.github.chuckerteam.chucker:library:<version>")
    releaseImplementation("com.github.chuckerteam.chucker:library-no-op:<version>")
}
```

```xml
<!-- res/xml/network_security_config.xml — debug-overrides applies ONLY to debuggable builds. -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors><certificates src="system" /></trust-anchors>
    </base-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />   <!-- Charles / Proxyman CA -->
            <certificates src="system" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

### 6 · ⚠️ Caveats & gotchas
- **Staging is not safe.** Staging environments routinely carry real or realistic user data, and staging builds are often shared with people outside engineering. Apply release-grade redaction there too.
- Chucker persists captured traffic **on the device** in app storage. On a shared QA device that is a data-retention problem even in a debug build.
- `alwaysReadResponseBody(true)` in Chucker buffers streaming responses, breaking `@Streaming` downloads and inflating memory.
- The Network Inspector requires a debuggable process; it cannot diagnose a release-only bug. Reproduce with a `debuggable` release-signed build instead.
- A MITM proxy changes the TLS characteristics of the connection. Bugs that only reproduce *through* the proxy are often proxy bugs.
- `HttpLoggingInterceptor` at `HEADERS` still logs `Set-Cookie` and any custom auth header you forgot to redact.
- Perfetto/`Trace` sections have a cost; wrap them in `Trace.isEnabled()` or keep them in debug.
- Logging in an `EventListener` runs on OkHttp threads and adds latency to every call.

### 7 · 🧠 Misconceptions
- *"Logs stay on the device."* `adb logcat` is readable by any app with the right permissions on older platforms, bug-report attachments include logs, and crash reporters upload breadcrumbs. Treat logs as published.
- *"Redacting the `Authorization` header is enough."* Tokens appear in URLs (`?access_token=`), in bodies, in `Set-Cookie`, and in error payloads that echo the request.
- *"Stetho still works, so it's fine."* The repository is archived. An unmaintained debug bridge with broad process access is a supply-chain liability.
- *"A successful HTTP 200 means the feature works."* Between a 200 and a rendered screen sit parsing, database writes, paging and image decoding — each of which can fail silently. Trace the whole path.
- *"The Network Inspector shows everything OkHttp does."* It shows requests; it does not show dispatcher queuing, connection reuse or route selection. `EventListener` does.

### 8 · ✅❌ Pros & cons

| Tool | ✅ | ❌ |
|---|---|---|
| Chucker | Zero-friction in-app inspection; QA can screenshot a request | Payloads persisted on device; must be no-op'd in release |
| Network Inspector | No app code, no dependency, always current | Debuggable processes only; no queue/route visibility |
| `HttpLoggingInterceptor` | One line; works everywhere including CI logs | `BODY` is a PII leak and buffers whole bodies |
| Charles / Proxyman | Rewrite, throttle, fault-inject, replay | Requires user-CA trust, breaks pinning, alters TLS |
| `EventListener` | Production-safe, per-phase timings, payload-blind | You must design the metric schema yourself |
| Perfetto | Connects network to frames and jank | Steep learning curve |

### 9 · 🎯 When to use / avoid

| Need | Tool |
|---|---|
| QA reports "it failed", needs the actual payload | Chucker in the internal build |
| Local development, quick look at requests | Network Inspector |
| CI logs must show which endpoint was hit | `HttpLoggingInterceptor.BASIC` |
| Reproduce a server error you cannot trigger | Charles/Proxyman rewrite rules or `MockWebServer` |
| Production p99 latency investigation | `EventListener` histograms |
| "Response arrives fast but the screen is slow" | Perfetto across response → parse → DB → frame |
| Anything at all in a release build | `EventListener` and aggregate metrics — nothing that touches a body |

### 10 · 🔍 How to observe it
- Verify the release build is clean: search the minified APK's strings for your log tags, and assert in a release unit test that the logging level resolves to `NONE`.
- A lint rule or CI grep for `Level.BODY` outside `src/debug`.
- Confirm the no-op Chucker artifact is what shipped, via APK Analyzer.
- `adb shell dumpsys package <pkg> | grep -i debuggable` to confirm the build flavour under test.
- Alert on the rate of `SerializationException`, `SSLPeerUnverifiedException` and `callFailed` by exception class — the payload-free version of "something is wrong".

### 11 · 📚 References
- <https://github.com/ChuckerTeam/chucker>
- <https://developer.android.com/studio/debug/network-profiler>
- <https://developer.android.com/topic/performance/tracing>
- <https://developer.android.com/privacy-and-security/security-config>
- <https://github.com/facebook/stetho> — archived; retained here only so the deprecation is traceable
- <https://github.com/square/okhttp/blob/master/docs/features/events.md>

---

## Connectivity & resilience

🔴 **`isConnected` does not mean "has internet".** Captive portals are the reason `NET_CAPABILITY_VALIDATED` exists.

### 1 · In one line
Treat connectivity as a set of *capabilities* that change mid-call — validated, metered, roaming, VPN — observed through `NetworkCallback`, and make the app resilient with jittered backoff, request deduplication, idempotency keys and WorkManager for anything that must eventually happen.

### 2 · The problem it solves
The device says "connected to Wi-Fi". The Wi-Fi is a hotel captive portal that returns a login page with HTTP 200 for every request. Your JSON parser fails, your error message says "please check your connection", and the user is staring at four bars of signal. Variants of this are everywhere: corporate Wi-Fi with a proxy, a metered hotspot where a 200 MB prefetch costs real money, a VPN that drops mid-upload, and a train tunnel that turns a 3-second call into a 90-second one.

The second half of the problem is delivery. An in-memory retry loop dies with the process. "Upload this photo" must survive the user leaving the app, the process being killed, and the device rebooting.

### 3 · Why it was designed this way
Android moved from a poll-and-ask API (`getActiveNetworkInfo()`, deprecated in API 29) to a callback-and-capability API for two reasons. Polling wastes battery and is always racy — the answer can be stale before you use it. And a single boolean cannot express what apps actually need to know: a network can have internet but be metered, be validated but be a VPN, or be connected but blocked for your app by Data Saver.

`NET_CAPABILITY_VALIDATED` exists because the framework performs an actual connectivity probe (the captive-portal check). `NET_CAPABILITY_INTERNET` is only a *claim* by the network; `VALIDATED` is a *measurement* by the system.

WorkManager owns guaranteed delivery because it persists work to a database and reschedules across process death and reboot — something no in-process retry can do.

### 4 · 🏗️ How it works internally

**Capabilities that matter:**

| Capability | Meaning |
|---|---|
| `NET_CAPABILITY_INTERNET` | The network *claims* to provide internet |
| **`NET_CAPABILITY_VALIDATED`** | The system probed and confirmed it — the one you want |
| `NET_CAPABILITY_NOT_METERED` | Not billed by volume |
| `NET_CAPABILITY_TEMPORARILY_NOT_METERED` | Carrier has temporarily lifted metering |
| `NET_CAPABILITY_NOT_ROAMING` | Not roaming |
| `NET_CAPABILITY_NOT_VPN` | Not a VPN transport |
| `NET_CAPABILITY_CAPTIVE_PORTAL` | A portal was detected |

`registerDefaultNetworkCallback(cb)` (API 24+) tracks the network the system would use for your app; `registerNetworkCallback(request, cb)` tracks any network matching a `NetworkRequest`. Callbacks (`onAvailable`, `onCapabilitiesChanged`, `onLinkPropertiesChanged`, `onLosing`, `onLost`, `onBlockedStatusChanged`) are delivered on a binder thread unless you supply a `Handler`/`Executor` — **do no work in them**. `ACCESS_NETWORK_STATE` is required.

- **Backoff with full jitter.** The naive `base * 2^attempt` synchronises every client that failed at the same moment, so they all retry at the same instant and re-create the outage. Full jitter — `delay = random(0, min(cap, base * 2^attempt))` — spreads them. This is not a refinement; it is the difference between backoff working and not.
- **Request deduplication.** Two screens asking for the same resource at the same moment should produce one network call. A `Mutex`-guarded map of in-flight `Deferred`s (or a `Flow` shared with `SharingStarted.WhileSubscribed(5_000)`) collapses them.
- **WorkManager** for guaranteed delivery: `Constraints` (`setRequiredNetworkType(NetworkType.CONNECTED | UNMETERED | NOT_ROAMING)`, `setRequiresBatteryNotLow`), `setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 10, SECONDS)` (minimum backoff 10 s, maximum 5 h), `Result.retry()`, and unique work with an `ExistingWorkPolicy` so a double-tap does not enqueue two uploads. `Data` payloads are capped at ~10 KB — pass a row id, not a payload. Details in [13 · Concurrency & Background Work](13-concurrency-and-background-work.md).
- **Cleartext.** Blocked by default since `targetSdk` 28. A redirect from `https://` to `http://` fails with `CleartextNotPermittedException`, which reads like a bug in your app and is usually a bug in the server's redirect.

### 5 · Example

```kotlin
/** Connectivity as a capability Flow, not a boolean. VALIDATED, not just connected. */
class ConnectivityObserver(context: Context) {
    private val cm = context.getSystemService(ConnectivityManager::class.java)

    data class NetworkStatus(
        val validated: Boolean,
        val metered: Boolean,
        val roaming: Boolean,
    )

    val status: Flow<NetworkStatus> = callbackFlow {
        val callback = object : ConnectivityManager.NetworkCallback() {
            override fun onCapabilitiesChanged(network: Network, caps: NetworkCapabilities) {
                trySend(
                    NetworkStatus(
                        // INTERNET is a claim; VALIDATED is a measurement. Use VALIDATED.
                        validated = caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_VALIDATED),
                        metered = !caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_NOT_METERED),
                        roaming = !caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_NOT_ROAMING),
                    ),
                )
            }
            override fun onLost(network: Network) {
                trySend(NetworkStatus(validated = false, metered = false, roaming = false))
            }
        }
        cm.registerDefaultNetworkCallback(callback)
        awaitClose { cm.unregisterNetworkCallback(callback) }
    }.distinctUntilChanged()
        .conflate()
}

/** Single-flight deduplication: N simultaneous callers, one network request. */
class DedupingFetcher<K : Any, V>(private val scope: CoroutineScope) {
    private val mutex = Mutex()
    private val inFlight = mutableMapOf<K, Deferred<V>>()

    suspend fun fetch(key: K, block: suspend () -> V): V {
        val deferred = mutex.withLock {
            inFlight[key] ?: scope.async { block() }.also { inFlight[key] = it }
        }
        return try {
            deferred.await()
        } finally {
            mutex.withLock { if (inFlight[key] === deferred) inFlight.remove(key) }
        }
    }
}

/** Guaranteed delivery. The Data payload is an id, not the photo — Data is capped at ~10 KB. */
fun enqueueUpload(context: Context, localPhotoId: String) {
    val request = OneTimeWorkRequestBuilder<UploadPhotoWorker>()
        .setInputData(workDataOf("photo_id" to localPhotoId))
        .setConstraints(
            Constraints.Builder()
                .setRequiredNetworkType(NetworkType.UNMETERED)   // respect the user's data plan
                .setRequiresBatteryNotLow(true)
                .build(),
        )
        .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 10, TimeUnit.SECONDS)
        .build()

    WorkManager.getInstance(context).enqueueUniqueWork(
        "upload-$localPhotoId",
        ExistingWorkPolicy.KEEP,       // a double-tap must not enqueue two uploads
        request,
    )
}
```

### 6 · ⚠️ Caveats & gotchas
- **A pre-flight connectivity check is always racy.** The network can drop between the check and the call. Check to *decide policy* (defer a 200 MB prefetch on metered), never to *skip error handling*.
- `VALIDATED` can be revoked while a call is in flight — you still fail mid-request.
- `NetworkCallback`s are delivered on a binder thread. Doing disk or network work there blocks the system's callback dispatch.
- Forgetting `unregisterNetworkCallback` leaks the callback and the object graph it captures. `callbackFlow { … awaitClose { … } }` handles this correctly.
- WorkManager's minimum backoff is 10 s and periodic work has a 15-minute floor. It is not a low-latency retry mechanism.
- WorkManager `Data` is limited to ~10 KB; exceeding it throws.
- Metered ≠ unusable. A user on a generous plan will be annoyed if you refuse to load their photo. Make it a preference, not a hard rule.
- Debug-only cleartext or proxy exceptions must never reach a release manifest.
- Retrying a `POST` on network failure without an idempotency key duplicates writes — see [Timeouts & retries](#timeouts--retries).

### 7 · 🧠 Misconceptions
- *"`isConnected == true` means requests will work."* Captive portals, DNS failures, blocked ports and firewalled proxies all satisfy "connected".
- *"`NET_CAPABILITY_INTERNET` is the internet check."* That is the network's *claim*. `VALIDATED` is the system's *verification*.
- *"WorkManager is for all network calls."* It is for **deferrable** work that must eventually complete. A user tapping "Send" and watching a spinner needs a foreground request.
- *"Exponential backoff is enough."* Without jitter, every client retries in lockstep and re-creates the thundering herd.
- *"Cancelling the coroutine is enough to be a good citizen."* It stops your work; it does not stop the retry storm from the other 10,000 devices that failed at the same second.
- *"Offline mode means caching HTTP responses."* Offline means a local source of truth you can query — see [HTTP caching](#http-caching) and [11 · Data & Persistence](11-data-and-persistence.md).

### 8 · ✅❌ Pros & cons

| Approach | ✅ | ❌ |
|---|---|---|
| `NetworkCallback` + capabilities | Push-based, battery-friendly, expresses metered/roaming/validated | Binder-thread callbacks; must unregister; still racy against in-flight calls |
| Backoff + full jitter | Protects the backend and the battery; decorrelates clients | Slower worst-case recovery; needs a retry budget or it never gives up |
| Idempotency keys | The only correct fix for duplicate writes | Requires server support and durable key storage |
| Request deduplication | Fewer calls, less battery, no duplicate parses | A shared failure now fails all callers together |
| WorkManager | Survives process death and reboot; constraint-aware | High latency; 10 KB `Data` cap; not for interactive requests |
| Local source of truth | The UI always has something to show | Real design work: merge policy, conflict resolution, staleness |

### 9 · 🎯 When to use / avoid

| Requirement | Approach |
|---|---|
| User tapped a button and is waiting | Foreground request; bounded `callTimeout`; show a real error |
| Photo/video upload that must eventually complete | WorkManager + unique work + idempotency key |
| Large prefetch (offline maps, podcast episodes) | WorkManager with `NetworkType.UNMETERED` + a user preference |
| Show an "offline" banner | `NET_CAPABILITY_VALIDATED` from a `NetworkCallback`, debounced |
| Decide whether to autoplay video | `NOT_METERED` + `TEMPORARILY_NOT_METERED` + user setting |
| Two screens requesting the same data | Deduplicate; or share one `Flow` with `WhileSubscribed(5_000)` |
| Real-time bidirectional data | WebSocket or gRPC streaming, with reconnect + jitter |
| Retry a `POST` | Only with an idempotency key. Otherwise, surface the failure |

### 10 · 🔍 How to observe it
- `adb shell svc wifi disable` / `svc data disable`, and the emulator's cellular controls, to force transitions mid-request.
- `adb shell dumpsys connectivity` shows every network with its capabilities including `VALIDATED`.
- `adb shell cmd netpolicy set restrict-background true` to test Data Saver behaviour.
- Charles/Proxyman throttling presets simulate 2G/3G/lossy links far more realistically than turning Wi-Fi off.
- WorkManager: `adb shell dumpsys jobscheduler`, the Background Task Inspector in Android Studio, and `WorkManager.getWorkInfosForUniqueWorkLiveData`.
- Metrics: retry count per operation, terminal failure rate, time-to-success for deferred work, and the ratio of `VALIDATED == false` sessions.

### 11 · 📚 References
- <https://developer.android.com/develop/connectivity/network-ops/reading-network-state>
- <https://developer.android.com/reference/android/net/ConnectivityManager>
- <https://developer.android.com/reference/android/net/NetworkCapabilities>
- <https://developer.android.com/topic/libraries/architecture/workmanager/how-to/define-work>
- <https://developer.android.com/reference/androidx/work/Constraints>
- <https://developer.android.com/privacy-and-security/security-config>

---

## Precise definitions

Definitions engineers routinely conflate, with the consequence that follows from getting each one wrong.

| Term | Precise definition | Not the same as | Consequence in this chapter |
|---|---|---|---|
| **Safe (HTTP method)** | The method is not *intended* to change server state: `GET`, `HEAD`, `OPTIONS`, `TRACE`. | Idempotent | A safe method can be retried freely and cached. `POST` is neither safe nor idempotent. |
| **Idempotent (HTTP method)** | Performing it N times has the same server-visible effect as performing it once: `GET`, `HEAD`, `PUT`, `DELETE`, `OPTIONS`, `TRACE`. | Safe — `DELETE` is idempotent but not safe | OkHttp's `retryOnConnectionFailure` can resend a request whose body was already written. For `POST` that means a duplicate charge unless an **idempotency key** makes it idempotent. |
| **Idempotency key** | A client-generated, durably stored identifier sent unchanged with every attempt, letting the server collapse duplicates. | A request id or trace id | Must be generated *before* the first attempt and persisted, or a retry after process death generates a new key and duplicates the write. |
| **Cache** | A discardable copy of data that exists to make a repeat access cheaper. Losing it costs latency only. | Source of truth | `cacheDir` can be cleared by the system at any moment. An app that shows nothing when the cache is empty has mislabelled its storage. |
| **Source of truth (SSoT)** | The one authoritative local representation the UI reads from, updated by writers and observed by readers. | Cache | Room + `Flow` is an SSoT; OkHttp's `Cache` is not, because it is URL-keyed, unqueryable and unobservable. |
| **Serialization** | Converting an in-memory object graph into a byte or character sequence that can be reconstructed. | Marshalling | kotlinx.serialization, Moshi and Gson do this. Format and schema evolution are serialization concerns. |
| **Marshalling** | Packing data into a transport-specific representation for a boundary — typically IPC — including any handles/descriptors the boundary understands. | Serialization | `Parcelable` marshals for Binder; its layout is not stable across Android releases, so it must never be persisted. |
| **Fresh vs stale vs valid (cache)** | *Fresh*: within its `max-age`. *Stale*: past it. *Valid*: the server confirmed the stored copy is still current (a `304`). | — | A stale entry can still be served after revalidation. `max-stale` accepts staleness *without* revalidation. |
| **Connected vs validated (network)** | *Connected*: a link-layer association exists. *Validated*: the system's probe reached the internet through it. | — | Captive portals are connected and not validated. Branch on `NET_CAPABILITY_VALIDATED`. |
| **Downsampling vs scaling** | *Downsampling* decodes fewer pixels than the source contains. *Scaling* resizes pixels already decoded. | — | Downsampling saves memory; scaling has already paid the full allocation. |
| **Memory cache vs bitmap pool** | A *memory cache* holds finished results keyed by request. A *bitmap pool* holds empty allocations to decode into. | — | Glide has both; Coil has a memory cache and no pool. |
| **Application vs network interceptor** | Position relative to `RetryAndFollowUpInterceptor` and `CacheInterceptor`. | Registration order | Determines invocation count, redirect visibility, cache-hit visibility and `Connection` access. |

---

## 🧩 Design patterns in play

| Component | Pattern | Why it qualifies | Participants & wiring |
|---|---|---|---|
| OkHttp interceptor chain | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) ✅ | Each handler may act, short-circuit, or delegate to the next; the client does not know how many handlers exist. | **Handler** = `Interceptor`; **Chain/context** = `RealInterceptorChain` (holds the list plus an index); **Request/Response** = the message; **Owner** = `OkHttpClient`, which builds the list. Direction: `RealCall` → chain → each `Interceptor` → `chain.proceed()` → the next chain instance. |
| OkHttp `Authenticator` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | The 401-recovery algorithm is a replaceable object chosen at client-construction time. | **Context** = `RetryAndFollowUpInterceptor`; **Strategy** = `Authenticator`; **Concrete** = `TokenAuthenticator`; **Collaborators** = `TokenStore`, `RefreshApi`. The context owns the strategy; the strategy knows nothing about the context. |
| `ConnectionPool` | [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#object-pool) ✅ | Expensive-to-create sockets are retained after use and handed out again rather than reconstructed. | **Pool** = `ConnectionPool`; **Reusable** = `RealConnection`; **Client** = `ExchangeFinder`/`ConnectInterceptor`; **Eviction** = a `TaskRunner` cleanup task bounded by idle count and keep-alive. |
| Glide `BitmapPool` | [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#object-pool) ✅ | Mutable bitmap allocations are recycled into `inBitmap` rather than re-allocated. | **Pool** = `LruBitmapPool` sized by `MemorySizeCalculator`; **Reusable** = `Bitmap`; **Key strategy** = `SizeConfigStrategy` (`allocationByteCount` + `Config`); **Client** = the decoder. |
| `Request.Builder` · `OkHttpClient.Builder` · `ImageRequest.Builder` | [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder) ✅ | Many optional parameters are assembled step by step, then frozen into an immutable product. | **Builder** = `*.Builder`; **Product** = the immutable `Request`/`OkHttpClient`/`ImageRequest`; `newBuilder()` provides Prototype-style copy-on-write derivation. |
| Retrofit service interface | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy) ✅ | A stand-in object with the same interface as the "real" service intercepts every call and forwards it elsewhere — a literal `java.lang.reflect.Proxy`. | **Subject** = your `@GET`-annotated interface; **Proxy** = the JDK dynamic proxy; **Handler** = Retrofit's `InvocationHandler`; **Real subject** = OkHttp's `Call.Factory`; **Metadata** = the cached `ServiceMethod`. |
| Retrofit `Converter.Factory` / `CallAdapter.Factory` | [Abstract Factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory) 🟡 | Factories produce families of related products (request and response converters) selected by type and annotations — but there is no fixed product family interface, so it is factory-list dispatch rather than textbook Abstract Factory. | **Factory** = `Converter.Factory`; **Products** = `Converter<ResponseBody, T>` and `Converter<T, RequestBody>`; **Client** = `Retrofit`, iterating registered factories in order. |
| Ktor plugin pipeline | [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility) 🟡 | Phase-ordered handlers process a request/response context — a chain, but ordered by declared phase rather than by list position. | **Pipeline** = `HttpRequestPipeline`/`HttpResponsePipeline`; **Handlers** = plugins installed into named phases; **Context** = the request/response context; **Terminal** = `HttpClientEngine`. |
| `KSerializer<T>` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | The encode/decode algorithm for a type is a first-class object supplied to the format. | **Context** = `Json`/`ProtoBuf`/`Cbor`; **Strategy** = `KSerializer<T>`; **Concrete** = the compiler-generated `$serializer` or a hand-written one; **Registry** = `SerializersModule`. |
| Moshi `JsonAdapter` | [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter) ✅ | It converts one interface (a `JsonReader` token stream) into another (a Kotlin object), letting incompatible interfaces work together. | **Target** = the Kotlin type; **Adapter** = `JsonAdapter<T>`; **Adaptee** = `JsonReader`/`JsonWriter`; **Factory** = `JsonAdapter.Factory` resolving by `(Type, annotations)`. |
| Coil `Fetcher` / `Decoder` / `Transformation` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Each pipeline stage is a pluggable algorithm selected per request by a registry. | **Context** = `ImageLoader`; **Strategies** = `Fetcher`, `Decoder`, `Transformation`, `Keyer`, `Mapper`; **Registry** = `ComponentRegistry` (populated by a service loader); **Product** = `Image`. |
| Glide `RequestManager` | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade) ✅ | One fluent entry point hides Engine, `ModelLoader` registry, `BitmapPool`, disk cache, `Target` and lifecycle wiring. | **Facade** = `RequestManager`; **Subsystems** = `Engine`, `Registry`, `LruBitmapPool`, `DiskLruCacheWrapper`; **Client** = `View`/`Fragment`; **Retriever** = `RequestManagerRetriever`, which attaches the lifecycle observer. |
| `ConnectivityManager.NetworkCallback` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) ✅ | The app registers to receive push notifications of subject state changes and can deregister. | **Subject** = `ConnectivityManager`; **Observer** = `NetworkCallback`; **Events** = `onAvailable`/`onCapabilitiesChanged`/`onLost`; **Unsubscribe** = `unregisterNetworkCallback`. |
| OkHttp `EventListener` | [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer) 🟡 | It receives a stream of lifecycle events — but it is created per `Call` by a factory rather than subscribing to a shared mutable subject, so there is no add/remove protocol. | **Subject** = `Call`; **Observer** = `EventListener`; **Creator** = `EventListener.Factory`; **Events** = DNS/connect/TLS/headers/body/cache timings. |
| `WorkRequest` + `Worker` | [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command) ✅ | A request object encapsulates an action plus its parameters and constraints, decoupling the issuer from the executor and allowing it to be queued and persisted. | **Command** = `WorkRequest` (+ `Data`, `Constraints`, `BackoffPolicy`); **Receiver** = your `Worker`; **Invoker** = the WorkManager scheduler; **Persistence** = the internal Room database. |
| `BackoffPolicy` / `CachePolicy` / `DiskCacheStrategy` | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy) ✅ | Interchangeable, named policy objects selected at request-construction time. | **Context** = WorkManager / `ImageRequest` / Glide `RequestBuilder`; **Strategy** = the enum/policy value; **Effect** = retry timing, cache read/write permission, what gets stored on disk. |
| `BitmapFactory` | **Static factory — *not* the GoF Factory Method** 🟡 | `decodeFile`/`decodeStream`/`decodeResource` are static creation functions. Factory Method requires a subclass to override a creation operation; `BitmapFactory` cannot be subclassed meaningfully. | **Creator** = the static methods; **Product** = `Bitmap`; **Configuration** = `BitmapFactory.Options` (which *is* a parameter object, not a Builder). |

```mermaid
classDiagram
    class OkHttpClient
    class Dispatcher
    class ConnectionPool
    class Cache
    class Interceptor
    class RealInterceptorChain
    class Authenticator
    class EventListenerFactory
    OkHttpClient o-- Dispatcher : owns (admission policy)
    OkHttpClient o-- ConnectionPool : owns (object pool)
    OkHttpClient o-- Cache : owns (optional)
    OkHttpClient o-- Interceptor : owns ordered list
    OkHttpClient o-- Authenticator : delegates 401 (strategy)
    OkHttpClient o-- EventListenerFactory : creates one observer per Call
    RealInterceptorChain --> Interceptor : intercept(next)
    Interceptor --> RealInterceptorChain : proceed() or short-circuit
```

---

## 🎤 Senior-level questions

| Question | What a strong answer contains |
|---|---|
| **Why is OkHttp built as an interceptor chain rather than a set of callbacks?** | HTTP's cross-cutting concerns are *ordered and interdependent*: auth must precede caching, gzip must follow the cache decision, retries must wrap everything. Chain of Responsibility gives every participant — including OkHttp's own `RetryAndFollowUp`, `Bridge`, `Cache`, `Connect` and `CallServer` — the same three powers: rewrite, short-circuit, delegate. Callbacks cannot express "run before redirects" versus "run per redirect", which is exactly the distinction between application and network interceptors. The cost is that ordering carries semantics that the type system cannot enforce. |
| **Why does Retrofit use a dynamic proxy instead of generating code?** | It needs zero build configuration and no generated source per endpoint, so adding a method to an interface is the entire change. Annotations are parsed once per `Method` into a cached `ServiceMethod`, so steady-state cost is a `ConcurrentHashMap` lookup. The trade-offs are that malformed annotations fail at first invocation rather than at compile time (mitigate with `validateEagerly` in debug), that R8 must preserve generic signatures, and that dynamic proxies do not exist on Kotlin/Native — which is precisely why Ktor exists for KMP. |
| **Why did Android stop trusting user-installed CAs at API 24, and what did that break?** | It closed a real attack: any app or user could install a CA and silently MITM every app on the device. Post-Nougat, apps trust only the system store unless they opt in. What it broke was every developer's Charles/Proxyman setup, which is why `<debug-overrides>` exists and applies *only* to debuggable builds — the security property cannot be shipped away by accident. |
| **Why is `explicitNulls = true` the kotlinx.serialization default when it surprises everyone?** | Because the default preserves information: it distinguishes "the server sent `null`" from "the server omitted the key", and refuses to guess. Setting it to `false` collapses those into one, which is convenient and lossy. The library chose the strict default so that opting into lossiness is a visible decision, in the same spirit as `ignoreUnknownKeys = false`. |
| **Diagnose: 20 image requests fire on scroll; the network is fast but images arrive slowly and in batches.** | Check `Dispatcher.queuedCallsCount()`. The defaults are `maxRequests = 64` and `maxRequestsPerHost = 5`, so 20 images from one CDN run five at a time regardless of bandwidth. Also confirm images and API traffic are not sharing a client (and therefore the per-host budget). Fix: derive an image-specific client with `newBuilder().dispatcher(...)` and a measured per-host limit, verify the CDN is HTTP/2, and set `callTimeout` so queued calls are bounded. Do not raise the limit before checking the server's own concurrency budget. |
| **Diagnose: users are randomly logged out during normal use; you cannot reproduce it.** | Concurrent-401 refresh stampede. Several requests hold the same expired token, all get `401` simultaneously, and each triggers a refresh. With refresh-token rotation the second refresh presents a token the first just invalidated, the server returns `invalid_grant`, and the client treats that as session death. Fix: a `Mutex` around refresh **plus** a check inside the lock comparing the token the failed request sent (`response.request.header("Authorization")`) with the currently stored token — if they differ, someone already refreshed, so reuse theirs. Add `responseCount(response)` loop-breaking via `priorResponse`, and distinguish `invalid_grant` from transient 5xx. Regression test: three concurrent 401s must produce exactly one refresh call in `MockWebServer`. |
| **Diagnose: a release build returns objects with all-null fields; debug works perfectly.** | R8 renamed the model fields, and a reflection-based converter (Gson, or Moshi's Java reflective fallback) uses field names as the wire contract. Either keep the DTOs, annotate every field with `@SerializedName`/`@Json(name=)`, or — the real fix — move to a codegen or compiler-plugin serializer whose adapters are statically referenced. The process lesson is that networking and parsing tests must run against a **minified release** build; a green debug suite proves nothing here. |
| **Diagnose: an app in a hotel shows "connected" but every request fails with a parse error.** | Captive portal. The portal answers every request with an HTML login page and HTTP 200, so the HTTP layer succeeds and the JSON parser fails. `isConnected` and `NET_CAPABILITY_INTERNET` are both true — `NET_CAPABILITY_INTERNET` is only the network's *claim*. Branch on `NET_CAPABILITY_VALIDATED`, which reflects the system's actual connectivity probe, and surface "sign in to this network" rather than "check your connection". Every request still needs error handling because validation can be revoked mid-call. |
| **Diagnose: a photo grid OOMs on a 3 GB device but is fine on your test phone.** | The images are being decoded at source resolution. Do the arithmetic: 4000 × 3000 × 4 bytes = 48 MB per image, and a memory cache of twenty is 960 MB. Confirm with the Memory Profiler's *Graphics*/*Native* categories and a heap dump showing bitmap dimensions far larger than any view. Common causes: `rememberAsyncImagePainter` without a size (Coil 3 defaults to `Size.ORIGINAL`), a Glide `Target` with no `override()`, or `Modifier.size()` mistaken for a decode constraint. Fix by sizing the request, using `AsyncImage`, and reducing the memory-cache percentage. |
| **Diagnose: WorkManager retries created duplicate server-side objects.** | The retry policy worked; the operation was not idempotent. A network failure after the server commits but before the response reaches the client is indistinguishable from a failure before commit. Fix with a client-generated idempotency key persisted **with the pending operation** before the first attempt, so a retry after process death sends the same key. Generating the key inside the worker is the bug, because each execution generates a new one. Without server-side dedupe support, automatic retry of a side-effecting `POST` is simply unsafe. |
| **Why is certificate pinning a judgement call rather than a best practice?** | It narrows trust from ~100 CAs to keys you control, which genuinely defeats CA compromise and corporate MITM. But the failure mode is total: an unrotated pin means every installed client loses connectivity until they update, and they may need the app to do so. It also transfers a permanent operational obligation (pin inventory, rotation calendar, backup pins, staged rollout, monitoring, kill switch) onto the app team, is trivially bypassed on a rooted device, and breaks enterprise proxies. For most consumer apps, TLS with a modern `ConnectionSpec`, no user-CA trust, and server-side Certificate Transparency monitoring deliver most of the benefit at none of the outage risk. |
| **Why does Gson violate Kotlin's type system, and why doesn't the compiler catch it?** | When a class has no usable no-arg constructor Gson falls back to `Unsafe.allocateInstance`, producing an instance with every field zeroed, then assigns fields reflectively. The constructor never runs, so default parameter values never apply and non-null invariants are never checked; an absent or `null` JSON field leaves a non-null Kotlin property holding `null`. The compiler cannot warn, because the declared type says non-null, so it emits no null check on reads — and the NPE surfaces wherever the value is finally used, often in a Composable several layers away. Moshi's generated adapters and kotlinx.serialization both call the real constructor, which is the whole difference. |
| **When is Ktor Client the right choice over Retrofit on Android, honestly?** | When you have, or will have, a Kotlin Multiplatform module: Retrofit's dynamic proxies cannot exist in `commonMain`. For an Android-only app, Ktor is larger on Android (its OkHttp engine includes OkHttp anyway), has no timeouts until you install `HttpTimeout`, does not throw on non-2xx unless you enable `expectSuccess`, and gives up the annotated-interface contract unless you adopt the `Resources` plugin. "More modern" is not a reason; portability is. |
| **Why should offline live in a database rather than the HTTP cache?** | The HTTP cache is URL-keyed, opaque, unqueryable, unobservable, unencrypted, evicted by LRU you do not control, and stored in a directory the system can reclaim. You cannot ask it "the 20 most recent unread items", cannot update one field, and cannot expose a `Flow` the UI reacts to. A database gives an SSoT with queries, partial updates, reactive observation and explicit merge semantics. Keep the HTTP cache for what it is genuinely good at: eliminating redundant bytes on the wire. |
| **Why does OkHttp separate `connectTimeout`/`readTimeout` from `callTimeout`, and which do you set?** | The per-phase timeouts map faithfully onto socket semantics — `readTimeout` bounds a single read and resets on every byte — which is the honest transport-level primitive. But users experience *calls*, and a trickling body, four redirects or a queued dispatcher call all satisfy every per-phase timeout while taking a minute. `callTimeout` is the wall-clock bound over DNS, queueing, redirects, retries and body transfer. It defaults to 0 (disabled) so it never retroactively broke long-poll and large-upload apps. Set all four, and derive a separate client via `newBuilder()` for streaming endpoints. |

---

## ✅ Best practices checklist

**Client construction**

- 🔴 Exactly **one** `OkHttpClient` per process. Derive variants with `newBuilder()` so they share the dispatcher, connection pool and cache.
- 🔴 Never point two `Cache` instances at the same directory.
- 🔴 Set `connectTimeout`, `readTimeout`, `writeTimeout` **and** `callTimeout`. `callTimeout` defaults to none, and it is the only whole-call bound.
- 🟠 Give image traffic its own `Dispatcher` via `newBuilder()` so a scrolling grid cannot starve API calls of the per-host budget.

**Requests and responses**

- 🔴 Close every `ResponseBody` — use `response.use { }`. A leaked body pins a pooled connection until GC.
- 🔴 Stream large payloads with Retrofit `@Streaming` or Okio `Source`/`Sink`; never call `string()`/`bytes()` on an unbounded body.
- 🔴 Make every retried write idempotent with a server-supported idempotency key generated and persisted **before** the first attempt.
- 🔴 Use full jitter for backoff: `random(0, min(cap, base * 2^attempt))`, not `base * 2^attempt`.
- 🟠 Set `retryOnConnectionFailure(false)` on a client dedicated to non-idempotent writes if the server has no dedupe support.

**Interceptors and auth**

- 🔴 Use an `Interceptor` to attach the token and an `Authenticator` to refresh it. Never refresh inside a normal interceptor.
- 🔴 Guard refresh with a `Mutex` **and** an inside-the-lock check that the stored token still equals the one that failed. The check is the fix; the mutex only makes it meaningful.
- 🔴 Break 401 loops by counting `response.priorResponse`; return `null` past a small bound.
- 🔴 Route the refresh call through a derived client with **no** authenticator and no auth interceptor.
- 🔴 Never attach `Authorization` to `@Url` requests aimed at third-party hosts; tag them and skip.
- 🟠 Distinguish `invalid_grant` (log out) from a transient 5xx during refresh (fail the call, keep the session).

**TLS and privacy**

- 🔴 `cleartextTrafficPermitted="false"` in the base config; put user-CA trust only inside `<debug-overrides>`.
- 🔴 Never ship `HttpLoggingInterceptor.Level.BODY`, Chucker's real artifact, proxy trust or debug certificates in a release build. Treat staging as production for redaction.
- 🔴 Redact `Authorization`, `Cookie`, `Set-Cookie`, API keys, emails, phone numbers and payment/health data everywhere, including error paths.
- 🟠 Pin only with backup pins, an `expiration` in the network security config, a remote kill switch, staged rollout and alerting on `SSLPeerUnverifiedException` rate — otherwise do not pin.

**Serialization**

- 🔴 Use kotlinx.serialization (KMP or new Kotlin code) or Moshi with **KSP codegen**. Do not add Gson to new Kotlin code.
- 🔴 Set `ignoreUnknownKeys = true` on every production `Json` instance; the default throws on any new server field.
- 🔴 Give polymorphic hierarchies an explicit fallback (`withDefaultValue` / a default subtype) so a new server subtype does not crash shipped clients.
- 🔴 Use `@SerialName`/`@Json(name=)` for wire names and discriminator values; never let R8 choose your wire contract.
- 🔴 Never expose wire DTOs as domain or UI models.
- 🟠 Reuse one `Json`/`Moshi` instance; construct it once in DI.
- 🟠 In protobuf, `reserved` every deleted field number and name. Reusing a number is silent data corruption.

**Images**

- 🔴 Decode at display size. Use `AsyncImage`, or supply an explicit `size(...)` — `rememberAsyncImagePainter` defaults to `Size.ORIGINAL` in Coil 3.
- 🔴 Add `coil-network-okhttp` (or `coil-network-ktor3`): `coil-core` cannot load `http(s)://` URLs.
- 🔴 Never call `recycle()` on a bitmap owned by an image loader.
- 🔴 Pass a `View`, `Fragment` or `Activity` to `Glide.with()` — never `applicationContext`, which disables lifecycle cancellation entirely.
- 🟠 Avoid `SubcomposeAsyncImage` inside hot `LazyColumn`/`LazyGrid` items; the subcomposition cost is measurable.
- 🟠 Use `RGB_565` only for opaque photos; it has no alpha and bands on gradients.

**Caching, connectivity and delivery**

- 🔴 Treat the HTTP cache as a transport optimisation. Offline state belongs in Room or Proto DataStore.
- 🔴 Branch on `NET_CAPABILITY_VALIDATED`, not `isConnected`. Every request still needs full error handling regardless.
- 🔴 Unregister every `NetworkCallback`; prefer `callbackFlow { … awaitClose { … } }`.
- 🟠 Use WorkManager only for deferrable work that must eventually complete, with unique work and constraints; pass ids in `Data`, never payloads (~10 KB cap).
- 🟠 Deduplicate identical in-flight requests with a `Mutex`-guarded `Deferred` map or a shared `Flow`.

**Verification**

- 🔴 Test Retrofit APIs with `MockWebServer` — method, path, query encoding, headers, body and error payloads. Mocking the interface verifies none of these.
- 🔴 Run serialization and networking tests against a **minified release** build; a green debug suite proves nothing about R8.
- 🔴 Write the concurrency regression test: three simultaneous 401s must produce exactly **one** refresh request.
- 🟠 Capture `EventListener` timings (DNS, connect, TLS, TTFB, total) and failure counts by exception class in production.
- 🟠 Keep a golden captured payload per endpoint in test resources and assert it still decodes; this is how you detect server drift.

---

**Previous:** [← 11 · Data & Persistence](11-data-and-persistence.md) · **Index:** [README](README.md) · **Next:** [13 · Concurrency, Background Work & Platform Limits →](13-concurrency-and-background-work.md)
