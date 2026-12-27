# 12 · Networking, Serialization & Images

> One line, `api.getUser()`, hides a search for the server's address, a handshake, a queue, a conversion into Kotlin and at least five ways to fail. This chapter follows a single request through all of it, so that you know where to look when one is slow, lost or misunderstood.

You need `suspend` functions and cancellation ([03](03-coroutines-and-flow.md)), a ViewModel ([07](07-lifecycle-viewmodel-navigation.md)) and the idea of a repository ([09](09-architecture-and-modularization.md)). [Chapter 11](11-data-and-persistence.md) explains where the data goes once it has arrived. You do not need to know anything about networks.

1. **Start here:** [one request, from the tap to the screen](#-beginner-mental-model--60-second-intuition), and then through its failures.
2. **The core:** [Retrofit](#retrofit-internals) · [kotlinx.serialization](#kotlinxserialization-) · [OkHttp](#okhttp-architecture) · [Timeouts & retries](#timeouts--retries) · [Connections](#connection-pooling--transport) · [The queue](#dispatcher--concurrency) · [Interceptors](#the-interceptor-chain) · [HTTP caching](#http-caching) · [Login & token refresh](#authentication--token-refresh) · [TLS & pinning](#tls--certificate-pinning-) · [Connectivity & live updates](#connectivity--resilience) · [Debugging](#network-debugging) · [Bitmap memory](#bitmap-memory-fundamentals) · [Coil 3](#coil-3-) · [Exercises](#exercises)
3. **When you meet them:** [Glide, Picasso, Fresco](#glide-picasso--fresco) · [Ktor](#ktor-client-) · [Moshi](#moshi-) · [Gson](#gson-) · [Protobuf, gRPC and other binary formats](#binary-formats-protobuf-grpc-cbor-flatbuffers)

For looking things up later: [Definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1, then the summary, the problem, the example and the caveats of each section in part 2, and the exercises. Skip the sections marked 🏗️, except in *Authentication & token refresh* when you build a login.

**Versions, checked in December 2026:** OkHttp 5.5.1, Retrofit 3.0.0, kotlinx.serialization 1.13.0, Coil 3.7.0, Glide 5.0.10, Ktor 3.6.3, Moshi 1.15.2, Gson 2.15.0. Behaviour described with "I tried" or "in my test" was run with these versions on a laptop, so the times are examples and not what a phone will show.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### The bug: a tap that crashes

The user taps an article in a list and your app should fetch its text from a server. The shortest code that could do it:

```kotlin
Button(onClick = {
    val text = URL("https://jsonplaceholder.typicode.com/posts/1").readText()
    show(text)
}) { Text("Open") }
```

The tap crashes the app with `NetworkOnMainThreadException`. `readText()` waits for the answer, the click runs on the main thread, and while that thread waits, nothing on the screen can move. Android refuses to allow it. (Before that, you would have seen a `SecurityException`, because an app needs `<uses-permission android:name="android.permission.INTERNET" />` in its manifest. It is granted without asking the user.)

Moving the work to another thread, with `withContext(Dispatchers.IO)` in a coroutine, cures the crash. But then the train enters a tunnel, the server is down, or the answer looks different from what you expected, and this one line has no answer to any of it. To write code that does, you need to see what happens on the wire. We follow this one request from the tap to the screen, and then let it fail.

### Step 1: what is actually sent

The server used here is a public one for practising. You can talk to it from a terminal with `curl`, a program that sends one request and prints the answer (`-v` shows the details, `--http1.1` picks the readable version of the protocol):

```text
$ curl -v --http1.1 https://jsonplaceholder.typicode.com/posts/1

> GET /posts/1 HTTP/1.1                                ← what I want: method, path, version
> Host: jsonplaceholder.typicode.com                   ← headers: one name and value per line
> User-Agent: curl/8.23.0
> Accept: */*
>                                                      ← an empty line ends the request

< HTTP/1.1 200 OK                                      ← how it went: the status code
< Content-Type: application/json; charset=utf-8        ← what kind of data follows
< Cache-Control: max-age=43200                         ← you may keep this for 12 hours
< etag: W/"124-yiKdLzqO5gfBrJFrcdJ8Yq0LGnU"            ← a fingerprint of this version
<                                                      ← an empty line, then the body
{
  "userId": 1,
  "id": 1,
  "title": "sunt aut facere repellat provident…",
  "body": "quia et suscipit…"
}
```

(I left out some headers.) This is **HTTP**, the language of the web: one **request**, one **response**, both made of a first line, some **headers** and an optional **body**.

The **method** says what you want to do. `GET` reads. `POST` sends something new, `PUT` replaces, `PATCH` changes a part, `DELETE` removes. The **status code** says how it went, and its first digit tells you most of it:

| Code | Meaning | Examples |
|---|---|---|
| 2xx | It worked | 200 with a body, 204 without |
| 3xx | Look elsewhere, or use what you have | 301 moved, 304 your copy is still good |
| 4xx | The request is wrong; repeating it unchanged will not help | 401 not logged in, 403 not allowed, 404 not there, 429 too many requests |
| 5xx | The server has a problem; later it may work | 500 error, 503 overloaded |

The body here is **JSON**, a text format for data. `{ }` holds named values, `[ ]` a list.

### Step 2: where the time goes

Before the first byte of the request can travel, the two computers have to find each other and agree on encryption. I measured this request from my laptop:

| Phase | What happens | Time |
|---|---|---|
| **DNS** | "What is the numeric address of `jsonplaceholder.typicode.com`?" | 18 ms |
| **TCP** connection | "Are you there?" "Yes." A channel in which bytes arrive complete and in order | 17 ms |
| **TLS** handshake | The server proves who it is, and both agree on keys. This is the *s* in `https` | 31 ms |
| Request and waiting | The request goes out, the server works, the first byte comes back | 21 ms |
| Body | 292 bytes | under 1 ms |
| | **Total** (the lines are rounded) | **about 86 ms** |

Three quarters of the time went into getting ready. The unit behind these numbers is the **round trip**: the time for a message to reach the server and an answer to come back. Here it was about 17 ms. On a mobile network 60 ms is normal and 300 ms is not rare, and since the preparation takes three round trips or more, it grows with it.

So the most useful thing an HTTP library can do is *not hang up*. I made two requests in a row with OkHttp, the library Android apps normally use. The first had its connection ready after 285 ms, on a program just started. The second had it after 0.8 ms, because the connection was still open.

### Step 3: from text to an object

You do not want to search a string for `"title"`. You want a Kotlin object. Three libraries share the work:

```kotlin
@Serializable                                            // 1. kotlinx.serialization: JSON ↔ object
data class PostDto(val id: Int, val userId: Int, val title: String, val body: String)

interface PostsApi {                                     // 2. Retrofit: a function call → a request
    @GET("posts/{id}")
    suspend fun post(@Path("id") id: Int): PostDto
}

val client = OkHttpClient()                              // 3. OkHttp: connections, sending, receiving

val api: PostsApi = Retrofit.Builder()
    .baseUrl("https://jsonplaceholder.typicode.com/")
    .client(client)
    .addConverterFactory(
        Json { ignoreUnknownKeys = true }.asConverterFactory("application/json".toMediaType()),
    )
    .build()
    .create(PostsApi::class.java)
```

`api.post(1)` fills 1 into the path, OkHttp sends the request you saw above, the coroutine is suspended until the answer arrives, and the JSON becomes `PostDto(id=1, userId=1, title=…)`. You can call it from `viewModelScope.launch` without choosing a thread.

A class like this, whose only purpose is to match what travels over the network, is called a **DTO** (data transfer object). Turn it into a class of your own before the rest of the app sees it, so that a change on the server stays in one place.

### Step 4: when it fails

There are more ways to fail than to succeed. I provoked them with the code above:

| What went wrong | What you get |
|---|---|
| No connection, or the name does not exist | `UnknownHostException`, an `IOException` |
| The server accepts the connection and then says nothing | after 10 seconds `SocketTimeoutException`, also an `IOException` |
| `api.post(99999)`: there is no such post | `HttpException: HTTP 404` |
| The server is misconfigured and answers with a web *page*, and status 200 | `SerializationException`: *Expected start of the object '{', but had '<' instead* |

The user needs different things in each case, so turn the exceptions into a small set of outcomes, in one place:

```kotlin
sealed interface LoadResult<out T> {
    data class Success<T>(val value: T) : LoadResult<T>
    data object Offline : LoadResult<Nothing>                  // no answer: offer "try again"
    data class Refused(val code: Int) : LoadResult<Nothing>    // the server said no
    data object Unreadable : LoadResult<Nothing>               // an answer we do not understand
}

suspend fun <T> load(block: suspend () -> T): LoadResult<T> = try {
    LoadResult.Success(block())
} catch (e: IOException) {
    LoadResult.Offline
} catch (e: HttpException) {
    LoadResult.Refused(e.code())
} catch (e: IllegalArgumentException) {      // SerializationException is one of these
    LoadResult.Unreadable
}
```

The last branch catches the parent class on purpose. A date such as `"tomorrow"` in a field of type `Instant` arrives as a plain `IllegalArgumentException`, and so does a `require(…)` that fails in your class. With `SerializationException` alone, one bad date from the server would crash the app.

It does not catch `Exception`. That would also catch `CancellationException`, and the coroutine could no longer be stopped when the user leaves (chapter 03).

### Step 5: the failure you cannot see

Now a request that *changes* something: `POST /payments`. After ten seconds you get a timeout. Did the payment happen?

```mermaid
sequenceDiagram
    participant A as App
    participant S as Server
    A->>S: POST /payments, 500 rupees
    S->>S: stores the payment
    S--xA: 201 Created is lost in the tunnel
    Note over A: SocketTimeoutException
    A->>S: try again?
```

You cannot know. "The server never got it" and "the answer never came back" look the same from the phone. Trying again may charge the user twice, and not trying again may mean he has not paid.

The way out is to give the payment a number *before* the first attempt and send the same number each time, so that the server can say "I have that one already". It is called an **idempotency key**, and chapter 11 used the same idea for notes. Reading with `GET` changes nothing and can be repeated freely.

### Step 6: the same few wishes, for every request

With twenty endpoints, you notice that every request needs the same things. Each has a place in the libraries:

* *Send the login token with everything.* A piece of code through which all requests pass, called an **interceptor**.
* *The token has expired; get a new one and carry on.* An **`Authenticator`**.
* *Do not download what has not changed.* The server sent a fingerprint, the `etag`. Next time the phone asks "has it changed since that one?" and may get `304`, with no body. That is **HTTP caching**.
* *Make sure this really is our server*, even against a forged certificate: **certificate pinning**, which few apps need.
* *Show me what was sent.* **Network Inspector** in Android Studio.

### Step 7: pictures

A photo is a request like any other, with a surprise at the end. The file that arrives has 2 MB. To draw it, the phone needs every pixel as a colour, 4 bytes each: 4,000 × 3,000 × 4 = **48 MB**. Twenty of those in a list, and the app is stopped for using too much memory.

The avatar on the screen is only 144 pixels wide. Decoded at that size it needs 83 KB. So an **image loader** such as Coil asks how large the picture will be shown, decodes it that small, and keeps the result for next time.

### The whole model

| Layer | What it does | Usual choice | Remember |
|---|---|---|---|
| Your interface | a function call becomes a request | **Retrofit** (Android) or **Ktor** (several platforms) | Handle "no answer", "refused" and "unreadable" separately |
| Conversion | JSON becomes an object | **kotlinx.serialization**, or Moshi | Tolerate fields you do not know |
| Transport | DNS, connections, TLS, cache, timeouts | **OkHttp** | One client for the whole app |
| Pictures | download, shrink, decode, keep | **Coil 3**, or Glide | Decode at the size shown |

The chapter now takes these layers one at a time, starting with the one you touch most.

---

## Retrofit internals

✅ **Canonical:** the usual way to describe an HTTP API in an Android app.

### 1 · In one line
You describe each endpoint as a function in an interface, and Retrofit turns calls to it into HTTP requests and the answers into objects.

### 2 · The problem it solves
Without it, one endpoint looks like this:

```kotlin
suspend fun searchPosts(query: String): List<PostDto> = withContext(Dispatchers.IO) {
    val request = Request.Builder().url("https://api.example.com/posts?q=$query").build()
    client.newCall(request).execute().use { response ->
        if (!response.isSuccessful) throw IOException("HTTP ${response.code}")
        json.decodeFromString(response.body.string())
    }
}
```

Search for `salt & pepper` and the server receives `q=salt `, because `&` separates parameters in a URL and has to be written as `%26`. With forty endpoints you write the same steps forty times and make this mistake somewhere. With Retrofit:

```kotlin
@GET("posts")
suspend fun searchPosts(@Query("q") query: String): List<PostDto>
```

It encodes the value, sends the request, checks the status and converts the body. A colleague can compare the line with the API's documentation at a glance.

### 3 · Example
```kotlin
interface PaymentsApi {
    // Response<T>: we need the status code and the error body.
    @POST("v1/payments")
    suspend fun createPayment(
        @Header("Idempotency-Key") idempotencyKey: String,
        @Body request: CreatePaymentRequest,
    ): Response<CreatePaymentResponse>

    // @Streaming + @Url: any address, here on a CDN (a network of file servers near the
    // users). A successful body is streamed; error bodies are still read into memory.
    // NoAuth: this request carries no login. AuthHeaderInterceptor (see The interceptor
    // chain) also checks the address, so our token never reaches the CDN.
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

// Streaming a download to disk. The file appears under its real name only when complete.
suspend fun saveReceipt(url: String, target: File) = withContext(Dispatchers.IO) {
    val response = api.downloadReceipt(url)
    val body = response.body()
    if (!response.isSuccessful || body == null) throw IOException("HTTP ${response.code()}")
    val partial = File(target.path + ".part")
    try {
        body.use {
            partial.sink().buffer().use { sink ->
                val source = body.source()
                while (source.read(sink.buffer, 8_192) != -1L) {
                    sink.emitCompleteSegments()
                    ensureActive()           // stop here if the coroutine was cancelled
                }
            }
        }
        if (!partial.renameTo(target)) throw IOException("Cannot write $target")
    } finally {
        partial.delete()                     // does nothing after a successful rename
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

### 4 · Why it was designed this way
Retrofit does not speak HTTP. It hands everything to OkHttp, so what you configure there (timeouts, interceptors, cache) applies.

It also knows nothing about JSON. A **converter** turns bodies into objects, and you choose one: kotlinx.serialization, Moshi or another. A second kind of plug-in, the **call adapter**, decides what a function may return.

There is no generated class behind your interface. Retrofit creates the object while the app runs, using a feature of Java called a **dynamic proxy**: an object that implements any interface and sends every call to one single function. That needs no build step. In exchange, a mistake in an annotation shows up only when the function is first called.

### 5 · 🏗️ How it works internally
**Proxy creation.** `create()` calls `Proxy.newProxyInstance(service.classLoader, arrayOf<Class<*>>(service), handler)`. The handler special-cases `Object` methods and Java default methods, and otherwise routes to `loadServiceMethod(method).invoke(args)`.

**Metadata caching.** `loadServiceMethod` uses a `ConcurrentHashMap<Method, ServiceMethod<*>>` with double-checked locking. The first call to each endpoint parses annotations; every subsequent call is a map lookup. `Retrofit.Builder().validateEagerly(true)` moves all that parsing to `create()` time — useful in debug builds to fail fast on a malformed annotation, wasteful in release.

**Parsing.** `ServiceMethod.parseAnnotations` runs two passes:

1. `RequestFactory.parseAnnotations` reads the method annotations (`@GET`, `@POST`, `@Headers`, `@Multipart`, `@FormUrlEncoded`, `@Streaming`) and builds a `ParameterHandler[]` — one entry per parameter, each knowing how to write itself into a `Request.Builder` (`@Path` does path-segment encoding, `@Query` does query encoding, `@Body` invokes a converter, `@Part` appends to a `MultipartBody.Builder`).
2. `HttpServiceMethod.parseAnnotations` inspects the **generic** return type to select a `CallAdapter` and a response `Converter`.

**Suspend support.** The compiler gives each `suspend` function a hidden last parameter, a `Continuation<T>` (chapter 03). Retrofit sees it and concludes that the real return type is `T`. It then picks `SuspendForResponse` (for `Response<T>`) or `SuspendForBody` (for bare `T`), which bridge to coroutines with `suspendCancellableCoroutine` + `Call.enqueue` + `invokeOnCancellation { call.cancel() }`. This is why cancelling the calling coroutine cancels the HTTP call — and why a Retrofit suspend function is subject to the OkHttp [`Dispatcher`](#dispatcher--concurrency) limits, since it uses `enqueue`.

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

**R8.** Retrofit ships its own shrinker rules inside the artifact (`META-INF/proguard/retrofit2.pro`), so **R8 users get them automatically**; only legacy ProGuard users must add them manually. What R8 cannot infer is your *models*: Retrofit reads `Method.getGenericReturnType()`, so the `Signature` attribute must survive, and your converter's reflection or generated adapters must still find their fields. (R8 is the tool that shrinks and renames code in release builds. **Reflection** means looking up classes and fields by name while the app runs, which fails when the name has been changed.) Converters based on reflection need keep rules for every DTO; those that generate code, such as Moshi with KSP and kotlinx.serialization, largely do not.

### 6 · ⚠️ Caveats & gotchas
- **`baseUrl` must end with `/`, and paths should not begin with one.** `baseUrl("https://x.com/api/")` with `@GET("/v1/a")` calls `https://x.com/v1/a`, without `api`. Retrofit throws if the base URL lacks the slash, but says nothing about the path.
- Mocking the interface in tests verifies nothing about URLs, encoding, headers or converters — all the parts that break. Use `MockWebServer`, which is a real HTTP server.
- `Response<T>` with `T` non-nullable and a `204 No Content` gives `body() == null`; the bare-`T` variant throws. Model `204` endpoints as `Response<Unit>`.
- `@Query` values are URL-encoded; `@Path` values are *path-segment* encoded (so a `/` in a path parameter is escaped). Use `@Path(value = "x", encoded = true)` only when you genuinely have a pre-encoded segment.
- Retrofit 3.0.0 (May 2025) is still the current release and is binary compatible with 2.x. It was built against OkHttp 4.12 and works with OkHttp 5. Declare the OkHttp version yourself.
- One `Retrofit` instance per base URL is fine and cheap — but they should all share one `OkHttpClient`.
- `@Body` on a `GET` throws, and OkHttp refuses a `GET` with a body however you build it. If an API asks for one, it has to change, for example to `POST`.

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

## kotlinx.serialization 🟢

🟢 **The default for new Kotlin code.**

### 1 · In one line
Put `@Serializable` on a class, and the compiler writes the code that turns its objects into JSON and back.

### 2 · The problem it solves
On Monday the server team adds a field `"badge"` to the user object. On Tuesday nobody can open the app. Nothing in it uses `badge`. The JSON library met a name it did not know and threw an exception, which is its default:

```text
Encountered an unknown key 'badge' at path: $
Use 'ignoreUnknownKeys = true' in 'Json {}' builder … to ignore unknown keys.
```

So reading JSON is a matter of agreeing on what to do when the two sides differ. Four differences come up again and again: a field you do not know, a field that is missing, a `null` where you expected a value, and a new value in a fixed list. For each you decide between failing and continuing. This library lets you decide, and never does the worst thing, which is to continue with an object that breaks Kotlin's rules (see [Gson](#gson-) for that).

### 3 · Example
```kotlin
@Serializable
data class FeedItemDto(
    val id: String,
    val title: String,
    @SerialName("published_at") val publishedAt: Instant,   // kotlin.time.Instant is supported
    @SerialName("author_name") val authorName: String = "Unknown",
    val tags: List<String> = emptyList(),
)

// Several kinds of event in one list. The field "kind" says which one it is.
// The @SerialName values are part of the agreement with the server.
@OptIn(ExperimentalSerializationApi::class)
@Serializable
@JsonClassDiscriminator("kind")
sealed interface FeedEvent {
    @Serializable @SerialName("post")    data class Post(val item: FeedItemDto) : FeedEvent
    @Serializable @SerialName("removal") data class Removal(val id: String) : FeedEvent
    @Serializable data object Unknown : FeedEvent      // for kinds this version does not know
}

// Your own conversion, for a type the library does not know.
// Report bad input as a SerializationException. LocalDate's own DateTimeParseException is not
// an IllegalArgumentException, so error handling for JSON would miss it and the app would crash.
object LocalDateSerializer : KSerializer<LocalDate> {              // java.time.LocalDate
    override val descriptor = PrimitiveSerialDescriptor("LocalDate", PrimitiveKind.STRING)
    override fun serialize(encoder: Encoder, value: LocalDate) = encoder.encodeString(value.toString())
    override fun deserialize(decoder: Decoder): LocalDate = try {
        LocalDate.parse(decoder.decodeString())
    } catch (e: DateTimeParseException) {
        throw SerializationException("Not a date", e)
    }
}

@Serializable
data class TaskDto(val id: String, @Serializable(with = LocalDateSerializer::class) val due: LocalDate)

val json = Json {
    ignoreUnknownKeys = true    // the server will add fields; do not crash on them
    coerceInputValues = true    // null or an unknown enum value → the property's default
    explicitNulls = false       // leave nulls out when writing; missing means null when reading
    serializersModule = SerializersModule {
        // An event kind that did not exist when this app was built becomes Unknown.
        polymorphicDefaultDeserializer(FeedEvent::class) { FeedEvent.Unknown.serializer() }
    }
}

// Retrofit wiring.
val converter = json.asConverterFactory("application/json".toMediaType())

// Dynamic payload: keep the unknown part as a JsonElement instead of Map<String, Any?>.
@Serializable
data class Envelope(val type: String, val payload: JsonElement)

fun decodePayload(envelope: Envelope): FeedEvent = when (envelope.type) {
    "feed" -> json.decodeFromJsonElement(FeedEvent.serializer(), envelope.payload)
    else -> FeedEvent.Unknown
}
```

What the settings do, tried with `FeedItemDto`:

| JSON | `Json` as it comes | `json` from above |
|---|---|---|
| an extra field | exception | ignored |
| no `published_at` | `Field 'published_at' is required …` | the same: it has no default |
| no `author_name` | `"Unknown"` | `"Unknown"` |
| `"author_name": null` | exception at `$.author_name` | `"Unknown"` |
| `{"kind":"poll"}` as a `FeedEvent` | exception | `Unknown` |

`$.author_name` is a **JSON path**: `$` is the whole document, and the rest leads to the place.

### 4 · Why it was designed this way
Kotlin knows at compile time which properties a class has, which may be null and which have defaults. A **compiler plugin** can use that to write code that calls the *real constructor*. So defaults apply, `init` blocks run, and `String` really is not null. And because no Java features are involved, it works on every platform Kotlin runs on.

The price: you apply a Gradle plugin, the class must be known when compiling, and for classes from other libraries you write the conversion yourself.

### 5 · 🏗️ How it works internally
For `@Serializable data class User(val id: String, val name: String = "anon")` the plugin generates:

- A nested `object $serializer : KSerializer<User>` (plus a `Companion` exposing `serializer()`).
- A `SerialDescriptor`, a list of the names, their types, their positions, and which may be missing.
- `serialize(encoder, value)` → `encoder.beginStructure(descriptor)`, then `encodeStringElement(descriptor, 0, value.id)` etc., then `endStructure`.
- `deserialize(decoder)` → a loop over `decodeElementIndex(descriptor)` until `CompositeDecoder.DECODE_DONE`, noting in the bits of a number which ones it has seen. Then it calls the constructor. If a required one is missing it throws `MissingFieldException`; the others get their defaults.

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
| Code shared with iOS or the web (KMP) | kotlinx.serialization — nothing else qualifies |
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

## OkHttp architecture

🟢 **Canonical:** Retrofit, Coil's OkHttp fetcher and Ktor's OkHttp engine all end here. Learning OkHttp is learning Android networking.

### 1 · In one line
OkHttp keeps connections to servers open and sends your requests over them. The whole app should share one `OkHttpClient`, because that object *is* the set of open connections.

### 2 · The problem it solves
Your app feels slow, though the server answers in 40 ms. In the code, each repository builds its own client:

```kotlin
class ProfileRepository { private val client = OkHttpClient() }
class FeedRepository    { private val client = OkHttpClient() }
```

A connection can only be reused by the client that opened it. With two clients, the profile request cannot use the connection that the feed has just opened to the same server. It does DNS, TCP and TLS again. If a client is created for each call, *every* request pays the full price.

Before OkHttp the choice was `HttpURLConnection`, whose bugs differed between Android versions, and Apache's client, removed in Android 6. Neither let you add a header to every request or test against a pretend server. Today most of the ecosystem rests on OkHttp: Retrofit always uses it, Ktor and Coil usually do on Android.

### 3 · Example
```kotlin
// ONE client per process. Everything else derives from it.
@Provides @Singleton
fun okHttpClient(cache: Cache, metrics: NetworkMetrics): OkHttpClient =
    OkHttpClient.Builder()
        .cache(cache)
        .connectTimeout(10.seconds)
        .readTimeout(10.seconds)
        .callTimeout(30.seconds)                     // off unless you set it
        .eventListenerFactory { call -> MetricsEventListener(call, metrics) }
        .build()

// A long-poll endpoint needs a different read timeout — do NOT build a second client.
val longPollClient = okHttpClient.newBuilder()
    .readTimeout(120.seconds)
    .callTimeout(0.seconds)     // 0 = no limit; otherwise the 30 s above still apply
    .build()                    // shares dispatcher + connectionPool + cache with the parent

// Streaming a download: never call bytes()/string() on a large body.
// (The Retrofit section has a version that can be cancelled and leaves no half file.)
suspend fun downloadTo(url: String, target: File) = withContext(Dispatchers.IO) {
    val request = Request.Builder().url(url).build()
    okHttpClient.newCall(request).execute().use { response ->   // use{} closes the body
        if (!response.isSuccessful) error("HTTP ${response.code}")
        target.sink().buffer().use { sink ->
            sink.writeAll(response.body.source())                // piece by piece, constant memory
        }
    }
}
```

### 4 · Why it was designed this way
Three pressures shaped it:

- **The radio costs battery.** Switching the mobile radio to full power for a request costs more than sending the bytes. Fewer connections, used for longer, save energy, so a long-lived object has to hold them.
- **Rules are not transport.** Login, logging and measuring want to see every request but have nothing to do with sockets. (A **socket** is the operating system's object for one connection.) The interceptor chain keeps them apart.
- **Phones differ.** Encryption libraries and trusted certificates vary between devices, so OkHttp makes its own decisions about versions and routes.

### 5 · 🏗️ How it works internally
An `OkHttpClient` cannot be changed after it is built. It holds four things that you do not want twice:

| Field | What it holds | Cost of a second copy |
|---|---|---|
| `dispatcher` | the queue of calls and the threads that run them | A second set of threads and limits |
| `connectionPool` | open connections that are not in use right now | No reuse between the two clients |
| `cache` | stored responses in a folder | **Damage**, if both use the same folder |
| `routeDatabase` | which addresses failed recently | Failing addresses are tried again |

When one part of the app needs other settings, call `client.newBuilder()`. The new client **shares** all four and changes only what you say.

A **`Call`** is one request being carried out. `execute()` waits for the answer on the current thread; `enqueue()` uses OkHttp's threads and calls you back. A `Call` can run once; `call.clone()` gives you a fresh one.

`Request` and `Response` cannot be changed either; `newBuilder()` makes an altered copy. Headers are kept in order, their names ignore upper and lower case, and one name may occur several times, as `Set-Cookie` does.

**A `Request` can be used again, a `Response` cannot.** The response body is not a string in memory. It is the open connection itself, from which the bytes are read as they arrive. So you can read it once, and you must close it. Until you do, the connection cannot be used for anything else. If you forget, OkHttp notices when the garbage collector removes the object, and logs `A connection to … was leaked. Did you forget to close a response body?`

### 6 · ⚠️ Caveats & gotchas
- **Every `Response` must be closed**, including ones you decide to ignore. `use {}` on the `Response` closes the body. A leaked body pins a pooled connection until GC.
- Building an `OkHttpClient` per screen, per repository or per Retrofit instance silently disables all pooling. It is the single most common OkHttp performance bug.
- Two `OkHttpClient`s must never point a `Cache` at the same directory.
- `Response.body` is never null since OkHttp 5. Code written for OkHttp 4 has `body!!` everywhere; there it was nullable in the type but not for a real response.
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
| ❌ No HTTP/3 | HTTP/1.1 and HTTP/2 only, see [Connection pooling & transport](#connection-pooling--transport) |

### 9 · 🎯 When to use / avoid
| Situation | Choice |
|---|---|
| Any Android HTTP traffic | OkHttp — directly or under Retrofit/Ktor/Coil |
| You need HTTP/3 today | **Cronet**, or Android's built-in `HttpEngine` (API 34+), not OkHttp |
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

## Timeouts & retries

🔴 **Hard rule:** if you set only `readTimeout`, your call has no upper bound.

### 1 · In one line
OkHttp's usual timeouts limit how long *nothing* may happen, not how long a request may take. The one that limits the whole request, `callTimeout`, is off until you set it.

### 2 · The problem it solves
A user in a lift sees the spinner for two minutes. You had set a timeout of ten seconds.

`readTimeout` means "at most ten seconds *without a single byte*". A connection so bad that it delivers a few bytes every nine seconds never breaks that rule. Neither does a request that is redirected four times at eight seconds each. Networks on phones rarely fail clearly. They mostly get stuck.

### 3 · Example
```kotlin
val client = OkHttpClient.Builder()
    .connectTimeout(10.seconds)
    .readTimeout(10.seconds)
    .writeTimeout(10.seconds)
    .callTimeout(30.seconds)                    // ← the one people forget
    .retryOnConnectionFailure(true)
    .build()

// Idempotency key generated ONCE and persisted, so every retry — including one after
// process death — carries the same key. Generating it inside the retry loop is the bug.
suspend fun submitPayment(draft: PaymentDraft): PaymentResult {
    val key = draft.idempotencyKey                       // stored with the draft in Room
    var mayHaveHappened = false                          // an earlier attempt could have worked
    repeat(MAX_ATTEMPTS) { attempt ->
        try {
            val response = api.createPayment(idempotencyKey = key, request = draft.toRequest())
            when {
                response.isSuccessful -> return response.body()
                    ?.let { PaymentResult.Ok(it) }
                    ?: PaymentResult.Unknown             // accepted, but no receipt: ask later
                // The server's problem, or "too many requests": try again.
                // (For 429 and 503, wait at least as long as its Retry-After header says.)
                response.code() == 429 -> Unit
                response.code() in 500..599 -> mayHaveHappened = true
                // Another 4xx: repeating is useless. But a 401 now says nothing about the attempt
                // before it. "Rejected" would invite the user to pay a second time.
                mayHaveHappened -> return PaymentResult.Unknown
                else -> return PaymentResult.Rejected(response.code())
            }
        } catch (e: IOException) {
            mayHaveHappened = true    // no answer; with the same key it is safe to ask again
        }
        if (attempt < MAX_ATTEMPTS - 1) {
            // Wait up to 1 s, then up to 2 s, 4 s, …, at most 30 s. The random part
            // ("jitter") keeps thousands of phones from coming back in the same instant.
            val window = min(30_000L, 1_000L shl attempt)
            delay(Random.nextLong(window))
        }
    }
    return PaymentResult.Unknown      // say "we are checking", never "it failed"
}

// Times for each phase, to find out where slow requests spend their time.
class MetricsEventListener(private val call: Call, private val sink: NetworkMetrics) : EventListener() {
    private var dnsStartNs = 0L
    // OkHttp may try two addresses at once, on different threads, so keep one start per address.
    private val connectStartNs = ConcurrentHashMap<InetSocketAddress, Long>()
    private var requestSentNs = 0L

    override fun dnsStart(call: Call, domainName: String) { dnsStartNs = System.nanoTime() }
    override fun dnsEnd(call: Call, domainName: String, inetAddressList: List<InetAddress>) {
        sink.dns(System.nanoTime() - dnsStartNs)
    }
    override fun connectStart(call: Call, address: InetSocketAddress, proxy: Proxy) {
        connectStartNs[address] = System.nanoTime()
    }
    override fun connectEnd(call: Call, address: InetSocketAddress, proxy: Proxy, protocol: Protocol?) {
        connectStartNs.remove(address)?.let { sink.connect(System.nanoTime() - it, protocol) }
    }
    override fun connectFailed(
        call: Call, address: InetSocketAddress, proxy: Proxy, protocol: Protocol?, ioe: IOException,
    ) {
        connectStartNs.remove(address)
    }
    // Roughly the time to first byte (TTFB): from "request sent" to "headers received". The start is the end of
    // the headers, or of the body if there is one, so the later call simply overwrites it.
    override fun requestHeadersEnd(call: Call, request: Request) { requestSentNs = System.nanoTime() }
    override fun requestBodyEnd(call: Call, byteCount: Long) { requestSentNs = System.nanoTime() }
    override fun responseHeadersEnd(call: Call, response: Response) {
        sink.timeToFirstByte(System.nanoTime() - requestSentNs, response.code)
    }
    override fun callFailed(call: Call, ioe: IOException) { sink.failure(ioe.javaClass.simpleName) }
}
```

### 4 · Why it was designed this way
The timeouts for connecting, reading and writing come from the socket, which can only say "this one read took too long". That is precise, and not what the user experiences. `callTimeout` was added later as a limit for the whole call. It is off by default, because turning it on would have broken existing apps with large uploads or requests that wait on purpose.

### 5 · 🏗️ How it works internally
| Timeout | Default | Bounds | Resets on |
|---|---|---|---|
| `connectTimeout` | 10 s | the TCP connection to one address | Each new address gets the full time |
| `readTimeout` | 10 s | waiting for data, also during the TLS handshake | **Every time data arrives** |
| `writeTimeout` | 10 s | waiting until data can be sent | **Every time data is sent** |
| `callTimeout` | **0 = none** | everything from leaving the queue to the end of the body: DNS, connecting, redirects, retries | Never |
| `pingInterval` | 0 = off | HTTP/2 and WebSocket keep-alive pings; a missed pong fails the connection | — |

A server that accepted the connection and then stayed silent during the TLS handshake was given up after the *read* timeout in my test (3 s), not after the connect timeout (1 s). And a server with four unreachable addresses can cost up to four connect timeouts. Set `callTimeout`.

**Retries.** `retryOnConnectionFailure` is `true` by default, and `RetryAndFollowUpInterceptor` implements it. It retries *transport* failures, not application failures:

- Route/connect failures → try the next route.
- A pooled connection that turned out to be dead → reconnect and resend.
- HTTP/2 `REFUSED_STREAM` → resend (the server explicitly says it did not process the request).
- HTTP `408 Request Timeout` and `503` with `Retry-After: 0` → follow up.
- 3xx redirects and 401/407 challenges → follow up, bounded by `MAX_FOLLOW_UPS = 20`.

It never retries a 5xx that isn't in that list, and it never retries because the response body was bad. Application-level retry is your job.

**OkHttp may send your POST twice.** I let a test server read a complete `POST /pay` and then close the connection without answering:

| The connection was… | What the server received | What the app saw |
|---|---|---|
| open from an earlier request | `POST /pay`, then `POST /pay` **again** | `200 OK`, as if nothing had happened |
| new | one `POST /pay` | `IOException: unexpected end of stream` |
| new, and the server answered too slowly | one `POST /pay` | `SocketTimeoutException` |

In the first case OkHttp assumed that the old connection had died before the request arrived, which is usually true and was wrong here. It does this unless you set `retryOnConnectionFailure(false)` or the body can only be sent once (`isOneShot()`).

In the other two cases *you* have to decide, and you do not know what the server did. So give each payment an **idempotency key**: an id created and stored before the first attempt, sent with every attempt, by which the server recognises a repetition. The server has to support it. Without that, no code on the phone makes the retry safe.

**`EventListener`** is the measurement API. One listener instance per call (via `EventListener.Factory`) so you can hold per-call state without synchronisation; a listener set with `eventListener(...)` instead is shared across all calls and **must** be thread-safe. Callbacks cover `callStart`, `proxySelectStart/End`, `dnsStart/End`, `connectStart`, `secureConnectStart/End`, `connectEnd/Failed`, `connectionAcquired/Released`, `requestHeadersStart/End`, `requestBodyStart/End`, `responseHeadersStart/End`, `responseBodyStart/End`, `cacheHit`/`cacheMiss`/`cacheConditionalHit`, `canceled`, `callEnd`/`callFailed`.

### 6 · ⚠️ Caveats & gotchas
- `callTimeout` cancels the call; the caller sees `InterruptedIOException` with the message `timeout`, **not** `SocketTimeoutException`. Error-mapping code that only catches `SocketTimeoutException` will misclassify it.
- An endpoint that keeps the connection open on purpose (**long polling**, where the server waits until it has news, or server-sent events) needs a `readTimeout` of 0 or a large value, and must **not** inherit a short `callTimeout`. Derive a separate client with `newBuilder()`.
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
| ✅ `callTimeout` | One line limits the whole call, apart from the time in the queue |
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
- Histogram `dnsEnd-dnsStart`, `connectEnd-connectStart`, `responseHeadersEnd` minus the end of the request (roughly TTFB, the time to first byte) and `callEnd-callStart` from `EventListener`. Whichever tail is fat is your problem.
- Count `callFailed` by exception class — `InterruptedIOException` is *your* timeout, `SocketTimeoutException` is a phase timeout, `UnknownHostException` is DNS.
- `MockWebServer`, OkHttp's real HTTP server for tests, can delay or cut off answers: `MockResponse.Builder().headersDelay(…)`, or `.onResponseStart(SocketEffect.CloseSocket())` in the `mockwebserver3` package. Older code uses `SocketPolicy`.
- Server access logs cross-referenced with an idempotency key reveal how many retries actually reach the backend.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/calls.md>
- <https://github.com/square/okhttp/blob/master/docs/features/events.md>
- <https://github.com/square/okio>
- <https://developer.android.com/topic/performance/network-xfer>

---

## Connection pooling & transport

🟢 **The layer that actually determines latency.** Most "slow API" complaints are handshake cost, not server time.

### 1 · In one line
Opening a connection takes several round trips and using an open one takes a single one, so OkHttp keeps finished connections for five minutes in case you need them again.

### 2 · The problem it solves
Users in the city are happy and users in the countryside call your app slow. The server is equally fast for both. The difference is the round trip: 20 ms on good Wi-Fi, perhaps 300 ms on a weak mobile signal. A first request needs:

| Step | Round trips | at 60 ms | at 300 ms |
|---|---|---|---|
| DNS (often known already) | 0 to 1 | 60 ms | 300 ms |
| TCP | 1 | 60 ms | 300 ms |
| TLS 1.3 (TLS 1.2 needs 2) | 1 | 60 ms | 300 ms |
| The request itself | 1 | 60 ms | 300 ms |
| **Together** | **4** | **240 ms** | **1.2 s** |
| On an open connection | 1 | 60 ms | 300 ms |

A client that opens a new connection for each request makes the second user wait 1.2 seconds every time.

### 3 · Example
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

### 4 · Why it was designed this way
Keeping a connection costs some memory and one **file descriptor**, a slot in the process's limited list of open files and sockets. The default, up to five unused connections for five minutes, suits a phone that talks to a few servers.

Mobile networks also fail *partly*. A server usually has several addresses, and one may be unreachable while another works. A client that gives up at the first failure looks offline when it is not. So OkHttp remembers which addresses failed and tries the others.

### 5 · 🏗️ How it works internally
**When two requests can share a connection.** They must have the same `Address`: host, port, DNS, certificate checks, proxy and protocol settings. A derived client with a different `CertificatePinner` therefore does not share connections, although it uses the same pool.

A `Route` is one concrete way to an address: this numeric IP, through this proxy. `RouteSelector` lists them all, and `RouteDatabase` puts the ones that failed recently at the end.

- **The pool.** `ConnectionPool(maxIdleConnections = 5, keepAliveDuration = 5, TimeUnit.MINUTES)` is the default. When there are more, the one unused for longest is closed.
- **Two address families at once.** Many servers have an old-style (IPv4) and a new-style (IPv6) address. OkHttp 5 tries one, and shortly afterwards the other as well, and keeps whichever connects first. The idea is known as *Happy Eyeballs*. Without it, a broken IPv6 network would cost a full timeout.
- **HTTP/2.** In HTTP/1.1 a connection carries one request at a time, so ten parallel requests need ten connections. HTTP/2 cuts messages into numbered pieces (**frames**) and mixes the pieces of many requests on *one* connection, which is called **multiplexing**. It also compresses repeated headers. The two sides agree on the version during the TLS handshake (through an extension named ALPN). The server says how many requests it accepts at once.
- **One connection for two names.** If `cdn.example.com` leads to the same address as an open HTTP/2 connection for `api.example.com`, and the certificate covers both, OkHttp uses it for both (**coalescing**).

**TLS.** `ConnectionSpec` bundles a TLS version list and a cipher suite list:

| Spec | Contents | Use |
|---|---|---|
| `RESTRICTED_TLS` | TLS 1.3 / 1.2 with a conservative suite list | High-security apps talking to servers you control |
| `MODERN_TLS` | Default; current versions and suites | Almost everything |
| `COMPATIBLE_TLS` | Adds older suites | Legacy servers you cannot fix |
| `CLEARTEXT` | No TLS | `http://` — blocked by Android's `NetworkSecurityPolicy` unless explicitly permitted |

(A **cipher suite** is a named combination of encryption methods.) When you reconnect to a server you have visited before, TLS can use what was agreed last time and skip part of the work, in TLS 1.2 a whole round trip. This is called **session resumption**. It works as long as you do not create a new `SSLSocketFactory` for each request.

**HTTP/3** does not use TCP at all. TCP delivers bytes strictly in order, so one lost packet holds up *all* requests on an HTTP/2 connection. HTTP/3 runs on **QUIC**, which handles each request separately, needs one round trip less to start, and survives a change from Wi-Fi to mobile data. OkHttp (5.5.1, October 2026) does not support it. On Android you get it from **Cronet**, Chrome's network code as a library, or from the same code built into Android 14 and later as `android.net.http.HttpEngine`. Both have their own connections and cache, separate from OkHttp's.

**Hiding the server's name.** The first message of a TLS handshake contains the server's name in readable form. **Encrypted Client Hello (ECH)** encrypts it. Android 17 supports it for apps with `targetSdk` 37, and OkHttp 5.5 can use it if you configure a DNS that provides the keys, such as its `DnsOverHttps`.

### 6 · ⚠️ Caveats & gotchas
- A pooled connection can be closed by the server (or an NAT timeout) between the moment you take it and the moment you write to it. OkHttp handles this by retrying on a fresh connection — which is why `retryOnConnectionFailure` matters and why a non-idempotent POST can be sent twice. See [Timeouts & retries](#timeouts--retries).
- **Mobile IP changes break pooled connections.** Wi-Fi→LTE handover invalidates every socket; requests in flight fail with `SocketException`/`SocketTimeoutException`, not with a clean "network changed" signal.
- HTTP/2 head-of-line blocking still exists at the **TCP** layer: one lost packet stalls every multiplexed stream on that connection. This is exactly the problem QUIC solves and OkHttp cannot.
- Connection coalescing means a request to host B can fail because host A's connection died. Rare, confusing, and correct behaviour.
- `ConnectionSpec.RESTRICTED_TLS` can break connectivity to older servers or corporate TLS-inspecting middleboxes. Roll it out behind a flag.
- Each open connection uses a file descriptor. A process may have 1,024 of them on older Android versions and 32,768 since Android 9, shared with files and some bitmaps.

### 7 · 🧠 Misconceptions
- *"HTTP/2 means unlimited parallelism."* Three separate limits apply: OkHttp's `Dispatcher`, the server's `SETTINGS_MAX_CONCURRENT_STREAMS`, and HTTP/2 flow-control windows.
- *"Keep-alive keeps the radio awake."* It keeps a *socket* alive. The radio drops to a low-power state independently; reusing the socket is what avoids the expensive full-power ramp on the next request.
- *"DNS is free because Android caches it."* The JVM's positive DNS cache TTL is configurable and often short, and the first lookup on a cold network is a real round trip. `EventListener.dnsStart/dnsEnd` will show you.
- *"TLS 1.3 removed handshakes."* It removed one round trip from the full handshake and enables 0-RTT resumption. There is still a handshake.
- *"OkHttp supports HTTP/3 because `Protocol` lists it."* The constant is a name. There is no implementation behind it.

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
| Need HTTP/3 and connections that survive a network change | Cronet or `HttpEngine`; accept a second set of connections and a second cache |
| The server must send news by itself | A WebSocket or server-sent events, see [Connectivity & resilience](#connectivity--resilience) |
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
OkHttp runs at most 5 requests to the same server at once, and 64 in total. The others wait in a queue, and nothing tells you that they do.

### 2 · The problem it solves
A screen loads 11 thumbnails from one server, each taking about a second. You start all 11 at the same moment and expect them after one second. I measured when they arrived:

```text
0, 1, 2, 3, 4   after 1.2 s
5, 6, 7, 8, 9   after 2.3 s
10              after 3.4 s
```

The network was idle most of the time. Only five were allowed to run, five more waited 1.2 seconds, and the last one 2.3.

There has to be *some* limit. Without one, a scrolling list could send a hundred requests to your own server, which would then refuse some with `429 Too Many Requests`, and your retries would make it worse. But you should know that the limit exists.

### 3 · Example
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

// For tests: wait until all networking has finished.
suspend fun awaitIdle(dispatcher: Dispatcher) {
    while (dispatcher.runningCallsCount() + dispatcher.queuedCallsCount() > 0) delay(10)
}
```

### 4 · Why it was designed this way
Browsers used to open about six connections per site for the same reason. OkHttp's five is deliberately modest. The total of 64 keeps an app that talks to many servers from overloading the phone.

The limit applies to how many calls may *start*, not to threads. A call that is allowed to start always gets a thread at once.

### 5 · 🏗️ How it works internally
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
2. **WebSockets are treated separately.** Opening one goes through the queue and counts towards the total, but an open WebSocket does not use up one of the five places for its host.

`idleCallback` is called when nothing is running any more. There is only one, so setting it replaces whoever set it before.

### 6 · ⚠️ Caveats & gotchas
- **Raising `maxRequestsPerHost` without checking the server is how you cause your own 429 storm.** Before shipping, measure how the slowest 1% of requests (the **p99**) behave on the server with the higher limit.
- **No OkHttp timeout covers the time in the queue**, not even `callTimeout`. In the measurement above I had set `callTimeout` to 1.5 seconds, and the calls that took 2.3 and 3.4 seconds in all still succeeded, because the clock starts when a call leaves the queue. To limit the user's whole wait, put `withTimeout(…)` around the suspending call.
- The unbounded executor means a bug that enqueues thousands of calls creates thousands of *queued* calls (cheap) but, if you also raise `maxRequests`, thousands of *threads* (not cheap: ~1 MB of stack reservation each).
- A blocking application interceptor (token refresh, disk read, `runBlocking` on a `Mutex`) holds a dispatcher slot for its whole duration. Five of those to the same host deadlock that host.
- Image loading and API calls sharing one client share the per-host budget. If your images and your API are on the same host, a scrolling list can starve your API calls.
- `Dispatcher` is shared by `newBuilder()`-derived clients unless you explicitly set a new one.

### 7 · 🧠 Misconceptions
- *"64 and 5 are thread-pool sizes."* They are admission limits. The pool is unbounded.
- *"HTTP/2 removes the per-host limit."* It removes the need for many *connections*; the dispatcher still admits only 5 concurrent calls per host by default.
- *"`Dispatchers.IO` controls my OkHttp concurrency."* `Dispatchers.IO` bounds the coroutines that *call into* OkHttp. Once `enqueue()` happens, OkHttp's own dispatcher decides. Two independent limits, frequently confused.
- *"Queued calls will time out and free the queue."* They do not. See above.
- *"Cancelling the coroutine drains the queue."* A cancelled `Call` stays in OkHttp's queue until its turn comes and then fails at once, without using the network. A `Call<T>.execute()` on a plain thread does not notice that a coroutine was cancelled at all.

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
| Typical app, mixed traffic | Leave the defaults |
| Image grid from a CDN | Separate client via `newBuilder().dispatcher(…)`, raise per-host to a measured value |
| Backend is HTTP/1.1 behind a small connection pool | **Lower** the limits — queuing on the client beats 502s from the server |
| Need strict ordering or single-flight | Do it in your repository with a `Mutex`/`Semaphore`; the dispatcher gives no ordering guarantee |
| Bulk background sync | WorkManager + a modest per-host limit; do not race foreground traffic |

### 10 · 🔍 How to observe it
- Poll `runningCallsCount()` / `queuedCallsCount()` on a debug timer and log it — queued > 0 with a healthy network is the diagnosis.
- `EventListener.dispatcherQueueStart` and `dispatcherQueueEnd` (OkHttp 5.2+) tell you exactly how long a call waited.
- Thread dumps show `OkHttp Dispatcher` threads; their count approximates concurrent admitted calls.
- Server access logs: if concurrency plateaus at exactly 5 per client, you have found it.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/calls.md>
- <https://github.com/square/okhttp/blob/master/docs/features/events.md>
- <https://github.com/square/okhttp>

---

## The interceptor chain

✅ **Canonical Chain of Responsibility.** Understanding the ordering is the difference between an auth header that works and one that silently doesn't.

### 1 · In one line
Every request passes through a row of small functions on its way out and through the same row on its way back. You can add your own, and each may change the request, answer it itself, or change the response.

### 2 · The problem it solves
All forty of your endpoints need `Authorization: Bearer …`. Putting it into each function is forty chances to forget it. An interceptor does it once:

```kotlin
val client = OkHttpClient.Builder()
    .addInterceptor { chain ->
        val request = chain.request().newBuilder()
            .header("Authorization", "Bearer $token")
            .build()
        chain.proceed(request)          // hand it on, wait for the response, return it
    }
    .build()
```

`chain.proceed(...)` runs everything after this point, down to the network, and returns the response. What you write before it happens on the way out, what you write after it on the way back.

Order matters. Something that measures time must be outside something that retries. Something that wants to see the compressed bytes must stand after the place where compression is added. That is why there are two ways to register an interceptor, and picking the wrong one is the usual mistake.

### 3 · Example
```kotlin
// APPLICATION interceptor: runs once, sees the app's intent, survives redirects.
class AuthHeaderInterceptor(private val api: HttpUrl, private val tokens: TokenStore) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val original = chain.request()
        // The token goes to our own server and nowhere else. An @Url download from a CDN would
        // put it into somebody else's access log. Checking the address is safer than relying on
        // everyone to remember the NoAuth tag, which is for public endpoints on our own server.
        val url = original.url
        val ours = url.scheme == api.scheme && url.host == api.host && url.port == api.port
        if (!ours || original.tag(NoAuth::class.java) != null) return chain.proceed(original)

        val session = tokens.current() ?: return chain.proceed(original)     // not logged in
        val request = original.newBuilder()
            .header("Authorization", "Bearer ${session.accessToken}")
            .tag(SessionId::class.java, SessionId(session.id))   // needed for the refresh, later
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
            millis = response.receivedResponseAtMillis - response.sentRequestAtMillis,
            code = response.code,
        )
        return response
    }
}

// BROKEN: this "logging" interceptor consumes the one-shot body.
class BrokenLoggingInterceptor : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val response = chain.proceed(chain.request())
        Log.d("HTTP", response.body.string())    // ❌ the body can be read once; the caller fails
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

### 4 · Why it was designed this way
OkHttp's own behaviour is built from the same parts. Following redirects, adding standard headers, caching, connecting and sending are five interceptors in the same list as yours. `addInterceptor` puts yours before them and `addNetworkInterceptor` between "connect" and "send". The price of this design is that the order carries meaning which the compiler cannot check.

### 5 · 🏗️ How it works internally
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

#### Step-by-Step Dry Run: Tracing `GET https://api.example.com/v1/feed` Through the 5 Built-In Interceptors

The phone has an old copy of the feed with the fingerprint `"v11"`, which expired ten seconds ago. A connection to the server is still open. The feed has changed since. (**gzip** is a compression format; servers send text compressed when the client says it can read it.)

On the way out:

| | Interceptor | What it does to the request |
|---|---|---|
| 1 | yours, from `addInterceptor` | adds `Authorization: Bearer …` |
| 2 | `RetryAndFollowUpInterceptor` | nothing yet; it waits to repeat the rest if a redirect, a 401 or a broken connection comes back |
| 3 | `BridgeInterceptor` | adds what the protocol needs: `Host`, `User-Agent`, cookies, and `Accept-Encoding: gzip` |
| 4 | `CacheInterceptor` | finds the expired copy and adds `If-None-Match: "v11"`, "send it only if it is not this version". A copy that was still fresh would be returned here, and nothing below would run |
| 5 | `ConnectInterceptor` | takes the open connection from the pool, with no handshake |
| 6 | yours, from `addNetworkInterceptor` | sees everything added above, and the connection itself |
| 7 | `CallServerInterceptor` | writes the request to the connection and reads the status and headers: `200 OK`, `etag: "v12"`, compressed body |

On the way back, in the opposite order: the cache stores the new version while you read it, the bridge unpacks the compression and removes the headers that describe it, and your interceptor from step 1 sees a plain `200` with readable JSON. If the feed had *not* changed, the server would have answered `304` with an empty body, and the cache would have returned its stored copy as if it had just arrived.

**How the chain works.** `proceed()` creates a copy of the chain that points at the next interceptor and calls it. That call returns only when everything below has finished, so the way back is simply the functions returning.

The two registration sites produce genuinely different views:

| Axis | Application interceptor (`addInterceptor`) | Network interceptor (`addNetworkInterceptor`) |
|---|---|---|
| Invocations per `Call` | Exactly **once** | **Once per network request** — every redirect and every retry |
| Cache hit that never touches the network | **Runs** | **Does not run** |
| Sees redirects | No — sees only the final response | Yes — sees each 3xx individually |
| `chain.connection()` | `null` | Non-null: IP address, `Handshake`, negotiated `Protocol` |
| Response body | Already unpacked | As sent, usually compressed with gzip |
| OkHttp-injected headers (`If-None-Match`, `Accept-Encoding`, `Host`) | Not visible | Visible |
| May answer without calling `proceed()` | Yes | No: `IllegalStateException`, "must call proceed() exactly once" |
| May call `proceed()` twice, to retry | Yes, after closing the first response | No, the same exception |
| Right for | Auth headers, app-level retry, error mapping, request tagging | Measuring real transfers, checking protocol and cipher, repairing cache headers |

The gzip detail is worth internalising: `BridgeInterceptor` adds `Accept-Encoding: gzip` **only if you did not set it yourself**, and only then does it transparently wrap the response body in a `GzipSource`. A network interceptor therefore sees compressed bytes. And if you set `Accept-Encoding: gzip` manually in an application interceptor, OkHttp hands you the compressed body and you must decompress it — a classic "why is my JSON binary garbage" bug.

### 6 · ⚠️ Caveats & gotchas
- **Throw only `IOException` from an interceptor or an `Authenticator`.** Any other exception, such as an `IllegalStateException` or Retrofit's `HttpException`, is reported to the caller as an `IOException` *and* thrown again on OkHttp's own thread, which crashes the app. No `try` around your suspending call can catch that.
- To retry in an application interceptor, close the previous response first. Otherwise OkHttp throws `cannot make a new request because the previous response is still open`.
- An application interceptor that waits for *another* request, such as a token refresh, can block the whole app. See [Authentication & token refresh](#authentication--token-refresh).
- Interceptor order within your own list matters: the first added is the outermost. A retry interceptor added after a logging interceptor will not have its retries logged.
- Network interceptors do not run for cache hits — cache-hit rate measured from a network interceptor will look like 0 %, and cache-hit rate measured from an application interceptor requires `response.cacheResponse != null`.
- `chain.withReadTimeout(...)` and similar functions work only in an **application** interceptor and change that one call. Since OkHttp 5.4 an interceptor can override almost any client setting this way, such as the cache or DNS.

### 7 · 🧠 Misconceptions
- *"Application interceptors see everything."* They do not see redirects, retries, `Accept-Encoding`, `If-None-Match`, `Host`, or the connection. That is the whole point of the split.
- *"Network interceptors are just application interceptors that run later."* They run a different number of times. A network interceptor that increments a counter is counting exchanges, not calls.
- *"Adding an interceptor is free."* Anything slow in it, such as reading a file, is added to every request in the app.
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

## HTTP caching

🟠 **Useful for transport. Wrong for offline.** The distinction decides your whole data layer.

### 1 · In one line
The server says how long an answer may be kept and gives it a fingerprint. OkHttp stores it and next time either skips the request or asks "still the same?". This saves time and data, and it does not make your app work offline.

### 2 · The problem it solves
Your app downloads a 50 KB configuration at each start. It changes twice a year. With a cache folder and a server that sends the right headers, there are three possibilities:

```text
First time            → GET /config
                      ← 200 OK, Cache-Control: max-age=600, ETag: "v1", 50 KB

Within 10 minutes     (nothing is sent; the stored copy is used)

Later                 → GET /config, If-None-Match: "v1"
                      ← 304 Not Modified, no body         the stored copy is used
                      ← 200 OK, ETag: "v2", 50 KB         or: it has changed
```

`max-age=600` means "good for 600 seconds". During that time the copy is **fresh**, afterwards it is **stale**. Asking whether a stale copy is still right is called **revalidation**.

### 3 · Example
```kotlin
val cache = Cache(directory = File(context.cacheDir, "http"), maxSize = 20L * 1024 * 1024)

val client = OkHttpClient.Builder()
    .cache(cache)
    // The server sends no Cache-Control on a config endpoint we know is stable for 10 minutes.
    // This MUST be a network interceptor: CacheInterceptor has already run by the time an
    // application interceptor sees the response.
    .addNetworkInterceptor { chain ->
        val response = chain.proceed(chain.request())
        // Only a real answer. Otherwise a 404 or a redirect would also be kept for 10 minutes.
        if (response.code == 200 &&
            chain.request().url.encodedPath == "/v1/config" &&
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
    return withContext(Dispatchers.IO) {
        client.newCall(request).execute().use { response ->
            when {
                response.isSuccessful -> json.decodeFromString<Config>(response.body.string())
                response.code == 504 && preferCache -> null      // nothing stored
                else -> error("HTTP ${response.code}")
            }
        }
    } ?: config(preferCache = false)
}

// Distinguishing what actually happened — essential for measuring hit rate.
fun Response.cacheOutcome(): String = when {
    networkResponse == null && cacheResponse != null -> "from-cache"   // fresh, or stale but allowed
    networkResponse?.code == 304 -> "conditional-hit"
    cacheResponse == null && networkResponse != null -> "miss"
    else -> "unknown"
}
```

### 4 · Why it was designed this way
Only the server knows how long its data stays true, so the rules travel in its headers. They are a standard, and browsers, proxies and the servers of a **CDN** (a network of machines near the users that hold copies) follow the same ones. OkHttp implements the standard and adds no opinion.

That is also the limit. The standard knows URLs, and nothing about your notes, users or orders.

### 5 · 🏗️ How it works internally
`Cache(directory: File, maxSize: Long)` wraps a `DiskLruCache` on an Okio `FileSystem`. Each entry stores two "files": metadata (URL, request method, varied request headers, response code, response headers, TLS handshake, timestamps) and the body. **Only `GET` responses are cached**; other methods invalidate matching entries instead.

`CacheInterceptor` asks `CacheStrategy.Factory` for a decision, producing a pair:

| `networkRequest` | `cacheResponse` | Meaning |
|---|---|---|
| `null` | non-null | **Fresh hit** — return from disk, never touch the network |
| non-null (with `If-None-Match`/`If-Modified-Since`) | non-null | **Conditional** — revalidate; a `304` reuses the stored body and merges headers |
| non-null | `null` | **Miss** — normal network fetch, store if cacheable |
| `null` | `null` | `only-if-cached` with nothing stored → synthetic `504 Unsatisfiable Request` |

Freshness comes from `Cache-Control: max-age`, `Expires`, or a heuristic based on `Last-Modified`. Validators are `ETag` (→ `If-None-Match`) and `Last-Modified` (→ `If-Modified-Since`). The header `Vary: Accept-Language` says that the answer depends on that request header. OkHttp uses its copy only if the header is the same again. It keeps one copy per URL, so switching the language replaces the old one.

Client-side directives you actually use:

- `CacheControl.FORCE_CACHE` — `only-if-cached, max-stale=Int.MAX_VALUE`: never hit the network, return `504` if nothing is stored.
- `CacheControl.FORCE_NETWORK` — `no-cache`: ignore the stored copy and download everything again. OkHttp does not even send the fingerprint. If you want "ask, but let me keep my copy if it is right", use `CacheControl.Builder().maxAge(0.seconds).build()`.
- `CacheControl.Builder().maxStale(7, TimeUnit.DAYS).build()` — accept stale data up to a bound.

Because `CacheInterceptor` sits *below* application interceptors and *above* network interceptors, response-rewriting to fix a server that forgot `Cache-Control` must be done in a **network** interceptor — an application interceptor runs after the caching decision is already made.

### 6 · ⚠️ Caveats & gotchas
- **Two `Cache` instances on one directory corrupt it.** One `Cache` per directory per process, and never across processes (`:remote` service processes included).
- Personal data is often marked `no-store`, and then OkHttp does not keep it. `private` only forbids *shared* caches such as a CDN; OkHttp's own cache may keep it.
- **The cache knows the URL and not the user.** If `/me` was stored for Asha and is still fresh, the next person who logs in on this phone gets Asha's answer. A different `Authorization` header does not prevent it. Call `cache.evictAll()` at logout, on a background thread, and ask the server team for `no-store` on personal data. Image loaders have caches of their own, so clear those too.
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
An interceptor puts the login token on every request. When the server answers "401, that token has expired", an `Authenticator` gets a new one, once, even if ten requests fail at the same moment.

### 2 · The problem it solves
Some of your users are logged out at random. It happens on good networks, never on your phone, and nobody can say what they did.

After login an app usually gets two secrets. The **access token** goes with every request and expires after, say, 15 minutes. The **refresh token** lives longer and is used only to get a new access token. For safety, many servers accept each refresh token *once*: with the new access token they send a new refresh token, and the old one is dead. That is called **rotation**.

Now a user opens the app after an hour. The home screen sends five requests at once with the same expired token:

| Time | Request A | Request B |
|---|---|---|
| 1 | gets 401 | gets 401 |
| 2 | sends refresh token R1 | |
| 3 | | sends refresh token R1 too |
| 4 | gets a new token and R2 | the server: "R1 was used already" (`invalid_grant`) |
| 5 | | the app: "the session is over", and logs out |

It needs two requests that fail within the same moment. On your phone the token was fresh.

### 3 · Example
```kotlin
data class SessionId(val value: String)          // a new one at every login
class Session(val id: String, val accessToken: String, val refreshToken: String)

sealed interface RefreshResult {
    class Success(val access: String, val refresh: String) : RefreshResult
    data object Invalid : RefreshResult          // the server says: this session is over
    data object Transient : RefreshResult        // no usable answer; says nothing about the session
}

@Serializable
class TokenDto(
    @SerialName("access_token") val access: String,
    @SerialName("refresh_token") val refresh: String? = null,     // missing: keep the old one
)

@Serializable class OAuthError(val error: String)

interface TokenEndpoint {
    @FormUrlEncoded
    @POST("oauth/token")
    suspend fun refresh(
        @Field("refresh_token") refreshToken: String,
        @Field("client_id") clientId: String,
        @Field("grant_type") grantType: String = "refresh_token",
    ): Response<TokenDto>
}

/** Turns every possible answer into one of the three results, so that nothing is thrown. */
class RefreshApi(private val endpoint: TokenEndpoint, private val clientId: String, private val json: Json) {
    suspend fun refresh(refreshToken: String): RefreshResult = try {
        val response = endpoint.refresh(refreshToken, clientId)
        val tokens = response.body()
        val error = response.errorBody()?.use { json.decodeFromString<OAuthError>(it.string()).error }
        when {
            tokens != null -> RefreshResult.Success(tokens.access, tokens.refresh ?: refreshToken)
            error == "invalid_grant" -> RefreshResult.Invalid
            else -> RefreshResult.Transient      // 5xx, 429, a wrong client_id: not the user's fault
        }
    } catch (e: IOException) {
        RefreshResult.Transient
    } catch (e: IllegalArgumentException) {      // an answer that is not the JSON we expect
        RefreshResult.Transient
    }
}

interface TokenStore {
    /**
     * From memory. Load it from storage before the first call is sent, also in a background job.
     * A call that goes out earlier carries no login, and its 401 is not repaired below.
     */
    fun current(): Session?
    /** Saves only if this session is still the current one. */
    suspend fun replaceTokens(sessionId: String, access: String, refresh: String): Boolean
    suspend fun clear(sessionId: String)
}

/**
 * Only one token refresh at a time. Every element here is needed:
 *  - Mutex: only one refresh at a time.
 *  - The staleness check inside the lock: waiters do not refresh again.
 *  - challengeCount: breaks 401 loops when the server rejects even fresh tokens.
 *  - the session id: if the user has logged out or switched accounts while this request was
 *    on its way, it must not be repeated with somebody else's token.
 *  - the refresh client: no authenticator, so refresh cannot recurse, and its own
 *    Dispatcher, so it never waits behind the calls that are waiting for it.
 */
class TokenAuthenticator(
    private val tokenStore: TokenStore,
    private val refreshApi: RefreshApi,
    private val onSessionExpired: () -> Unit,
) : Authenticator {

    private val refreshMutex = Mutex()

    override fun authenticate(route: Route?, response: Response): Request? {
        // 1. Which session and token did the failed request use? None: a 401 is not our business.
        val sessionId = response.request.tag(SessionId::class.java)?.value ?: return null
        val failedToken = response.request.header("Authorization")?.removePrefix("Bearer ") ?: return null

        // 2. This is the third 401 in one call: two newer tokens were refused as well. (One
        //    refusal can be bad luck, when the token we borrowed in step 3 had just expired.)
        //    The caller gets the 401; that alone does not prove that the session is over.
        if (challengeCount(response) > 2) return null

        val newToken = try {
            runBlocking {
                refreshMutex.withLock {
                    val session = tokenStore.current()
                    if (session == null || session.id != sessionId) return@withLock null   // other account

                    // 3. THE GUARD. While we waited for the lock another call may have refreshed.
                    if (session.accessToken != failedToken) return@withLock session.accessToken

                    // 4. We are the one that refreshes.
                    when (val result = refreshApi.refresh(session.refreshToken)) {
                        is RefreshResult.Success ->            // rotation: always store both tokens
                            if (tokenStore.replaceTokens(sessionId, result.access, result.refresh)) {
                                result.access
                            } else {
                                null
                            }
                        RefreshResult.Invalid -> {             // invalid_grant: the session is over
                            tokenStore.clear(sessionId)
                            onSessionExpired()
                            null
                        }
                        // 5xx or network failure: keep the session. The caller sees a network error,
                        // not a 401 that it could mistake for "signed out".
                        RefreshResult.Transient -> throw IOException("token refresh got no usable answer")
                    }
                }
            }
        } catch (e: IOException) {
            throw e
        } catch (e: Exception) {
            // Such as a failing Keystore. OkHttp takes only IOException for a failed call;
            // anything else crashes the app.
            throw IOException("token refresh failed", e)
        } ?: return null

        return response.request.newBuilder()
            .header("Authorization", "Bearer $newToken")
            .build()
    }

    // Redirects are in this chain too, so count only the 401s.
    private fun challengeCount(response: Response): Int =
        generateSequence(response) { it.priorResponse }.count { it.code == 401 }
}

// Wiring. The refresh client is DERIVED, so it shares the open connections.
@Provides @Singleton
fun authenticatedClient(
    base: OkHttpClient,
    tokenStore: TokenStore,
    onSessionExpired: SessionExpiredHandler,
): OkHttpClient {
    val tokenEndpoint = Retrofit.Builder()
        .baseUrl(AUTH_BASE_URL)
        // `base` has no authenticator and no auth interceptor.
        .client(base.newBuilder().dispatcher(Dispatcher()).callTimeout(15.seconds).build())
        .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
        .build()
        .create(TokenEndpoint::class.java)
    val refreshApi = RefreshApi(tokenEndpoint, CLIENT_ID, json)

    return base.newBuilder()
        .addInterceptor(AuthHeaderInterceptor(API_BASE_URL.toHttpUrl(), tokenStore))   // proactive: attach current token
        .authenticator(TokenAuthenticator(tokenStore, refreshApi, onSessionExpired::invoke))
        .build()
}
```

### 4 · Why it was designed this way
OkHttp has two places for two questions. An interceptor answers *"what should this request carry?"* and runs each time. An `Authenticator` answers *"the server refused; what request would it accept?"* and runs only after a 401 (or a 407 from a proxy). It returns a new request, which OkHttp sends as part of the same call, or `null` to give up. The caller sees only the final result.

Checking the expiry time before each request saves a failed attempt, but does not replace this. Clocks differ, and the server can withdraw a token at any time.

### 5 · 🏗️ How it works internally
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
- It is an ordinary function on one of OkHttp's threads and not a `suspend` one, so `runBlocking` is acceptable here. While it waits, its call keeps one of the five places for that host.
- **Only one refresh.** A `Mutex` (a lock for coroutines, chapter 03) lets one through at a time. The important part is the question asked *inside* the lock: is the stored token still the one that failed? If not, somebody has refreshed while you waited, so use theirs.
- **No endless loop.** If the server refuses even the fresh token, you would refresh again and again, up to OkHttp's limit of 20 follow-ups. `response.priorResponse` leads to the earlier answers of the same call; count the 401s and give up at the third.
- **The refresh request needs a client without this authenticator.** Otherwise a failing refresh would start a refresh.
- **It also needs its own `Dispatcher`, if the login server is the same host.** Here is why. Five requests fail and all five wait in the authenticator, one for the refresh and four for the lock. They hold all five places for that host. The refresh is number six and waits in the queue for a place that never becomes free. I tried it:

| Requests failing at once | Refresh client | Result |
|---|---|---|
| 4 | shares the dispatcher | all succeed, one refresh, 0.5 s |
| **5** | shares the dispatcher | **nothing ever finishes** |
| 5 | has its own dispatcher | all succeed, one refresh, 0.4 s |

### 6 · ⚠️ Caveats & gotchas
- Without the staleness check inside the lock, the `Mutex` only *serialises* the stampede — you still perform N refreshes, just one after another, and rotation still kills you. **The check is the fix; the mutex only makes the check meaningful.**
- Give the refresh call a `callTimeout`. While it runs, every request that got a 401 waits for it.
- `Authenticator` is **not** called for `403`. Many APIs return `403` for an expired token; if yours does, you need an interceptor-based path instead — and then you must implement loop-breaking yourself.
- Distinguish `invalid_grant` (session genuinely dead → log out) from a `5xx`/network failure during refresh (transient → fail the call with an `IOException`, keep the session). Treating the latter as logout signs users out during backend incidents.
- **The reply to a refresh can get lost too.** The server has then already replaced R1 by R2, and the phone only knows R1. The next refresh sends R1 and is refused, and with strict rotation the server may end the whole session, because a used token looks stolen. The phone cannot repair this. Ask the server team for a short grace period in which the previous refresh token still works, and expect a login as the last resort.
- Tokens must survive the end of the process and be deleted at logout. Chapter 11 shows [how to store them encrypted](11-data-and-persistence.md#encrypted-storage-), chapter [23](23-authentication-and-identity.md) the whole login.
- Never attach the `Authorization` header to requests that go to someone else's server, such as `@Url` downloads from a CDN. Let the interceptor compare scheme, host and port with your own.
- **Redirects.** When a redirect leads to another host, port or scheme, OkHttp removes `Authorization`, and *only* that header. A secret in a header of your own, such as `X-Api-Key`, is sent on to the new address. Put such a secret into `Authorization`, or set `followRedirects(false)` on the client that carries it.

### 7 · 🧠 Misconceptions
- *"An interceptor that catches 401 and retries is the same thing."* It recurses (the refresh call gets a 401 too), it has no `priorResponse` chain to bound the loop, and it must reimplement the retry that OkHttp already does.
- *"`@Synchronized` on the authenticate method solves the race."* It serialises, but every waiter still refreshes when it gets in. And it blocks OkHttp threads rather than suspending.
- *"Checking token expiry before each request avoids all of this."* Clock skew, server-side revocation and mid-flight expiry all still produce 401s. Proactive refresh is an optimisation on top of reactive handling, never a replacement.
- *"The `Authenticator` retries for me, so I don't need retry logic."* It retries the *authenticated* request once per follow-up. It does nothing for 5xx or network failures.
- *"Ktor's `Auth` plugin removes the problem."* Ktor 3's plugin does guard the refresh with a lock. You still have to tell a dead session from a server error, and store the new refresh token.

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
- Log `challengeCount(response)`. A value above 1 means that a refresh did not cure the 401.
- Correlate `invalid_grant` responses with logout events; a spike means rotation is racing.
- Test with `MockWebServer`: answer the old token with 401 after a short delay, send **six** requests at once, and check that all succeed and the refresh endpoint was called **exactly once**. With three requests you would miss the blocked dispatcher.

### 11 · 📚 References
- <https://github.com/square/okhttp/blob/master/docs/features/interceptors.md>
- <https://github.com/square/okhttp/blob/master/docs/features/calls.md>
- <https://ktor.io/docs/client-auth.html>
- [23 · Authentication & Identity](23-authentication-and-identity.md) — token storage, passkeys, Credential Manager

---

## TLS & certificate pinning 🟠

🟠 **A judgement call that is frequently misapplied.** Pinning has bricked more apps than it has saved.

### 1 · In one line
HTTPS already checks that you are talking to the right server. Pinning adds a stricter check of your own, "and it must be one of *these* keys", and if you forget to update it, your app stops working for everyone.

### 2 · The problem it solves
You are in a café and open your banking app. How does the phone know that the machine answering is the bank and not someone else on the same Wi-Fi?

The server shows a **certificate**: a document that says "this public key belongs to `bank.example`", signed by a **certificate authority (CA)**. The phone has a list of roughly a hundred authorities it trusts. Usually the authority signs an *intermediate* certificate, and that one signs the server's own (the **leaf**), so the phone checks a **chain** of signatures up to one of its trusted **roots**.

The weak point: *any* of those authorities could sign a certificate for your bank. It has happened. DigiNotar was broken into in 2011 and issued false certificates for Google. An attacker with such a certificate can sit in the middle and read everything, which is called a **man-in-the-middle attack**.

**Pinning** means that the app contains a fingerprint of the key it expects and refuses all others, however well they are signed. The cost becomes visible when the bank changes its key and the installed apps still expect the old one.

### 3 · Example
The file takes effect only if the manifest names it: `<application android:networkSecurityConfig="@xml/network_security_config" …>`.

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
// The OkHttp equivalent. No expiry, so this is the riskier option.
// (The pins in both examples are invented; yours come from your own certificates.)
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

### 4 · Why it was designed this way
Android has three layers.

**What the platform does without you.** Apps that target Android 7 (API 24) or higher do not trust certificates that the *user* has installed. That stops an attacker who talks someone into installing one. It also stops debugging tools that decrypt your traffic, and therefore `<debug-overrides>` exists, which counts only in debuggable builds.

**Certificate Transparency.** Authorities must enter each certificate in public logs, where the owner of a domain can spot a false one. An app can insist on proof that this was done. On Android 16 you switch that on, and for apps that target Android 17 (API 37) it is on by default. It closes most of the gap that pinning was invented for, without keys that can go out of date in your app.

**Pinning**, in two forms. In the **network security configuration**, an XML file, pins can have an `expiration` date, after which they are *no longer enforced*. An app that nobody updates then becomes a little less strict instead of useless. OkHttp's `CertificatePinner` does the same in code, for one client, and has no such date.

### 5 · 🏗️ How it works internally
A pin is a SHA-256 fingerprint of the certificate's *public key* (its **Subject Public Key Info**, SPKI), written in base64. Certificates are renewed often. If the renewal keeps the key, the pin still fits.

Verification order matters: OkHttp runs the platform `X509TrustManager` **first** (full chain validation, hostname verification, revocation as configured), and only then checks that at least one certificate in the validated chain matches a pin. Pinning is an **additional** constraint — it cannot make an invalid chain valid.

A pin may target any element of the chain:

| Pin target | Rotation risk | Notes |
|---|---|---|
| Leaf certificate key | **Highest** — breaks on every key change | Only with an explicit rotation runbook |
| Intermediate CA | Moderate | Survives leaf renewals; breaks if your CA changes intermediates (they do, without notice) |
| Root CA | Lowest | Narrows trust from ~100 CAs to 1 — most of the benefit, little of the risk |

`network_security_config.xml` supports `<base-config>` and per-`<domain-config>` overrides, `cleartextTrafficPermitted`, `<trust-anchors>` (`system`, `user`, or a bundled `@raw/…` certificate), `<pin-set expiration="YYYY-MM-DD">` and `<debug-overrides>`. Cleartext HTTP has been disallowed by default since `targetSdk` 28; `NetworkSecurityPolicy.getInstance().isCleartextTrafficPermitted` reports the effective policy at runtime.

### 6 · ⚠️ Caveats & gotchas
- **A single pin with no backup is a scheduled outage.** When the key rotates, every installed version fails until users update — and they cannot update if your app is how they reach you.
- `CertificatePinner` has **no expiration**. If you use it instead of `<pin-set expiration>`, you must supply the kill switch yourself, and the kill switch has to be delivered over a channel that pinning does not break.
- Pins must be deployed **before** the certificate they match. Generate the next key pair early, pin its SPKI, then rotate.
- Certificates live ever shorter. Public ones may be valid for at most 200 days since March 2026, 100 days from March 2027 and 47 days from March 2029. If each renewal brings a new key, a pin on the leaf breaks every time. Pin the intermediate or the root.
- Pinning breaks corporate TLS-inspecting proxies. Enterprise deployments will file bugs you cannot fix.
- `<debug-overrides>` is ignored in release builds — but `CertificatePinner` is not, so remember to gate it by build type too.
- `includeSubdomains="true"` also covers subdomains you did not think about, including ones a CDN provisions for you.
- `cleartextTrafficPermitted="false"` blocks unencrypted `http://` and also a redirect that leads there. In OkHttp the error is `UnknownServiceException: CLEARTEXT communication to … not permitted by network security policy`.

### 7 · 🧠 Misconceptions
- *"Pinning replaces certificate validation."* It is applied **after** the platform trust manager succeeds. A self-signed certificate does not become acceptable because you pinned it.
- *"Pinning stops reverse engineering."* An attacker with the device can patch the APK, hook `CertificatePinner`, or use Frida. Pinning raises cost for a *network* attacker; it does nothing against a *device* attacker.
- *"User CAs are trusted, so mobile is easy to MITM."* Not since API 24 — that is why proxy setup requires `<debug-overrides>` and a debuggable build.
- *"The `<pin-set>` expiration date is when the certificate expires."* It is when **enforcement** stops. Set it to a date you are confident you will have shipped an update by.
- *"Pinning is a best practice."* It is a *situational* practice. For most consumer apps, normal HTTPS, no trust in user certificates, and Certificate Transparency (checked on the phone from Android 16 if you switch it on, by default when you target Android 17, and monitored by your server team) give nearly all of the benefit with none of the outage risk.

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

## Connectivity & resilience

🔴 **"Connected" does not mean "has internet".**

### 1 · In one line
Ask Android what the current network can do, treat the answer as a hint, and build requests so that a lost connection costs a delay and never data.

### 2 · The problem it solves
A guest in a hotel sees full Wi-Fi bars. Your app says "Something went wrong". The hotel's network lets nothing through until the guest has accepted its terms on a login page. (Such a network is called a **captive portal**.) It cannot show that page in place of your server's answer, because it does not have your server's certificate, so your `https` request fails with a certificate error or a timeout. The connection check in your code said "connected", which was true.

There are quieter versions of this. A phone's hotspot costs the user money by the megabyte, and your app downloads 200 MB of maps in advance. The change from Wi-Fi to mobile data at the front door breaks every open connection.

The other half of the problem is *delivery*. "Upload this photo" has to work even if the user closes the app now. A loop that retries in memory ends with the process.

### 3 · Example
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
        // With no network at all, no callback comes. Say so ourselves; a callback overrides it.
        if (cm.activeNetwork == null) {
            trySend(NetworkStatus(validated = false, metered = false, roaming = false))
        }
        cm.registerDefaultNetworkCallback(callback)
        awaitClose { cm.unregisterNetworkCallback(callback) }
    }.distinctUntilChanged()
        .conflate()
}

sealed interface SocketEvent {
    data object Opened : SocketEvent
    data class Message(val text: String) : SocketEvent
}

class SocketRefused(code: Int) : Exception("HTTP $code")      // not an IOException, so not retried

/**
 * A WebSocket as a Flow. Every kind of ending, also a polite one, arrives as an IOException,
 * except when the server refuses the connection, for example with 401 or 403.
 */
fun OkHttpClient.socketEvents(url: String): Flow<SocketEvent> = callbackFlow {
    val socket = newWebSocket(
        Request.Builder().url(url).build(),
        object : WebSocketListener() {
            override fun onOpen(webSocket: WebSocket, response: Response) { trySend(SocketEvent.Opened) }
            override fun onMessage(webSocket: WebSocket, text: String) { trySend(SocketEvent.Message(text)) }
            override fun onClosing(webSocket: WebSocket, code: Int, reason: String) {
                webSocket.close(1000, null)                      // answer the server's goodbye
                close(IOException("closed by server: $code"))
            }
            override fun onFailure(webSocket: WebSocket, t: Throwable, response: Response?) {
                val code = response?.code ?: 0
                close(
                    when {
                        code in 400..499 && code != 408 && code != 429 -> SocketRefused(code)
                        t is IOException -> t
                        else -> IOException(t)
                    },
                )
            }
        },
    )
    awaitClose { socket.cancel() }
}.buffer(Channel.UNLIMITED)      // the default buffer holds 64; trySend would drop the rest

/**
 * `loadMissed` asks the server for everything after the newest message we have stored.
 * It runs AFTER the socket is open. Messages that arrive meanwhile wait in the buffer, so
 * there is no gap. A message may come twice; store them by id and the second changes nothing.
 */
fun chat(client: OkHttpClient, loadMissed: suspend () -> List<String>): Flow<String> =
    client.newBuilder().pingInterval(30.seconds).build()
        .socketEvents("wss://api.example.com/chat")
        .transform { event ->
            when (event) {
                SocketEvent.Opened -> loadMissed().forEach { emit(it) }
                is SocketEvent.Message -> emit(event.text)
            }
        }
        .retryWhen { cause, attempt ->
            if (cause !is IOException) return@retryWhen false
            delay(Random.nextLong(min(30_000L, 1_000L shl attempt.toInt().coerceAtMost(5))))
            true       // connect again, for as long as we are collected. SocketRefused reaches the collector
        }

/** Several callers ask for the same thing at the same time; one request is sent. */
class DedupingFetcher<K : Any, V>(private val scope: CoroutineScope) {   // needs a SupervisorJob
    private val mutex = Mutex()
    private val inFlight = mutableMapOf<K, Deferred<V>>()

    suspend fun fetch(key: K, block: suspend () -> V): V {
        val shared = mutex.withLock {
            inFlight[key] ?: scope.async { block() }.also { request ->
                inFlight[key] = request
                // Forget it when the REQUEST is done, not when the first caller leaves.
                request.invokeOnCompletion {
                    scope.launch { mutex.withLock { if (inFlight[key] === request) inFlight.remove(key) } }
                }
            }
        }
        return shared.await()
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

### 4 · Why it was designed this way
The old API answered one question, "is there a connection?", and only at the moment you asked. Android replaced it (`getActiveNetworkInfo()` has been deprecated since API 29) with **callbacks** and **capabilities**: you are told when something changes, and you see separately whether the network costs money, whether it is a VPN, and whether it reaches the internet.

For the last one there are two capabilities, and the difference is the hotel. `NET_CAPABILITY_INTERNET` means that the network *says* it offers internet. `NET_CAPABILITY_VALIDATED` means that Android has *tried* and reached a test server.

### 5 · 🏗️ How it works internally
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

`registerDefaultNetworkCallback(cb)` (API 24+) follows the network your app is using; `registerNetworkCallback(request, cb)` follows any network that fits a description. The callbacks (`onAvailable`, `onCapabilitiesChanged`, `onLinkPropertiesChanged`, `onLosing`, `onLost`, `onBlockedStatusChanged`) run on one background thread that all callbacks in your app share, unless you pass a `Handler`. So do nothing slow in them. The manifest needs `ACCESS_NETWORK_STATE`.

Reaching a device in the user's *home* network, such as a printer, is a separate matter. For apps that target Android 17 it needs the permission `ACCESS_LOCAL_NETWORK`.

- **Backoff with full jitter.** The naive `base * 2^attempt` synchronises every client that failed at the same moment, so they all retry at the same instant and re-create the outage. Full jitter — `delay = random(0, min(cap, base * 2^attempt))` — spreads them. This is not a refinement; it is the difference between backoff working and not.
- **Request deduplication.** Two screens asking for the same resource at the same moment should produce one network call. A `Mutex`-guarded map of in-flight `Deferred`s (or a `Flow` shared with `SharingStarted.WhileSubscribed(5_000)`) collapses them.
- **WorkManager** for guaranteed delivery: `Constraints` (`setRequiredNetworkType(NetworkType.CONNECTED | UNMETERED | NOT_ROAMING)`, `setRequiresBatteryNotLow`), `setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 10, SECONDS)` (minimum backoff 10 s, maximum 5 h), `Result.retry()`, and unique work with an `ExistingWorkPolicy` so a double-tap does not enqueue two uploads. `Data` payloads are capped at ~10 KB — pass a row id, not a payload. Details in [13 · Concurrency & Background Work](13-concurrency-and-background-work.md).
- **Unencrypted `http://`** has been blocked by default since `targetSdk` 28. If a server redirects from `https://` to `http://`, the request fails with "CLEARTEXT communication … not permitted". That looks like your mistake and is usually the server's.

**When the server has to speak first.** Everything so far starts with a question from the phone. For chat messages or live scores, asking every few seconds (**polling**) wastes battery and is still late. There are three better ways:

| Need | Use | How it works |
|---|---|---|
| News while the screen is open, in one direction | **Server-sent events (SSE)** | An ordinary `GET` whose answer never ends; each event is a few lines of text |
| Both sides talk, with the screen open | **WebSocket** | Starts as HTTP, then becomes a channel for messages both ways |
| News while the app is closed | **Push messages (FCM)** | Google's service keeps one connection for all apps ([chapter 20](20-firebase-and-play-services.md#cloud-messaging-fcm)) |

A connection that stays open will break, at the latest when the user leaves the house. So the code has three duties: notice it (`pingInterval` sends a small message regularly, and a missing reply counts as broken), reconnect with growing random delays, and *catch up*, because messages sent in between are lost. After each reconnect, ask with a normal request for everything since the last message you have.

### 6 · ⚠️ Caveats & gotchas
- **A pre-flight connectivity check is always racy.** The network can drop between the check and the call. Check to *decide policy* (defer a 200 MB prefetch on metered), never to *skip error handling*.
- `VALIDATED` can be revoked while a call is in flight — you still fail mid-request.
- All `NetworkCallback`s of your app share one thread. Slow work in one delays the others.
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
| `NetworkCallback` + capabilities | You are told of changes; saves battery; shows metered, roaming and validated separately | Must be unregistered; can still be out of date when a request starts |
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

## Network debugging

🔴 **Never let a build that users can get write complete requests and responses to the log.** They contain passwords, tokens and personal data.

### 1 · In one line
While developing, look at real requests with Android Studio's Network Inspector or the in-app viewer Chucker. In production, record only times and results, never contents.

### 2 · The problem it solves
A tester writes: "Profile doesn't load." It could be the network, an expired token, a server error, a field that changed its type, or a mistake in your own code. Each has a different person to fix it, and without seeing the request you can only guess.

The quickest look needs no code. Run the app from Android Studio, open **View ▸ Tool Windows ▸ App Inspection ▸ Network Inspector**, and tap through the app. Select a request to see its headers and body. If there is a request with status 200 and the screen is still empty, the problem is after the network. If there is no request at all, it is before.

The same view into *users'* traffic would be a privacy incident. So there are two kinds of tools, and the important skill is to keep them apart.

### 3 · Example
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

The release build has no such module, and Dagger would complain that nobody provides the `Set<Interceptor>`. Declare once, in `src/main`, that the set may be empty:

```kotlin
@Module @InstallIn(SingletonComponent::class)
interface NetworkInterceptorsModule {
    @Multibinds fun debugInterceptors(): Set<Interceptor>
}
```

```gradle
// build.gradle.kts — the no-op artifact keeps call sites compiling without shipping the UI.
dependencies {
    debugImplementation("com.github.chuckerteam.chucker:library:<version>")
    releaseImplementation("com.github.chuckerteam.chucker:library-no-op:<version>")
}
```

For a proxy, the network security configuration must accept its certificate in debug builds. (The manifest has to name this file, see [TLS & certificate pinning](#tls--certificate-pinning-).)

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

### 4 · Why it was designed this way
**Tools that see contents**: Network Inspector, Chucker, `HttpLoggingInterceptor` at level `BODY`, and proxies such as Charles or Proxyman. A proxy is a program on your computer that the phone sends its traffic through; it decrypts and displays it. Such a tool needs either a debuggable app or an extra trusted certificate, and `<debug-overrides>` in the network security configuration makes sure that a release build ignores that certificate.

**Tools that see only times and results**: `EventListener` and Perfetto. Only these belong in a release build.

(Stetho, which older articles recommend, showed similar things in Chrome. Its repository is archived and Android Studio does all of it.)

### 5 · 🏗️ How it works internally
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
- `Request.toCurl()` (OkHttp 5.2+) turns a request into a `curl` command that a backend colleague can run. It contains the headers, so remove the token first.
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

## Bitmap memory fundamentals

🔴 **One multiplication explains nearly every crash caused by pictures.**

### 1 · In one line
A picture in memory takes `width × height × 4` bytes, whatever the size of its file, so the only real remedy is to decode it smaller.

### 2 · The problem it solves
Your gallery works on your phone and crashes on your colleague's. The photos are "small", 1.5 MB each. There are twenty on the screen, so 30 MB, which is nothing.

But a file is compressed for travelling. To draw it, the phone needs each point as a colour: one byte each for red, green, blue and transparency. A 12-megapixel photo has 4,000 × 3,000 points:

```text
4,000 × 3,000 × 4 bytes =  48,000,000 bytes = 48 MB
× 20 photos             = 960,000,000 bytes, almost 1 GB
```

The file size tells you nothing about this. A 200 KB image of a single colour may have 8,000 × 8,000 points and need 256 MB.

Now look at what is shown: avatars 48 dp wide, 144 pixels on a screen with 3 pixels per dp. That needs 144 × 144 × 4 = 82,944 bytes. Decoding at full size uses almost 600 times as much for the same result.

### 3 · Example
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

/** API 28+: one pass, and any size, not only halves. Fits inside targetW × targetH. */
@RequiresApi(Build.VERSION_CODES.P)
fun decodeToFit(file: File, targetW: Int, targetH: Int): Bitmap =
    ImageDecoder.decodeBitmap(ImageDecoder.createSource(file)) { decoder, info, _ ->
        val scale = minOf(
            targetW.toFloat() / info.size.width,
            targetH.toFloat() / info.size.height,
            1f,                                        // never enlarge
        )
        decoder.setTargetSize(
            (info.size.width * scale).toInt().coerceAtLeast(1),
            (info.size.height * scale).toInt().coerceAtLeast(1),
        )
        decoder.allocator = ImageDecoder.ALLOCATOR_SOFTWARE   // only if you must read/mutate pixels
    }
```

### 4 · Why it was designed this way
Only the app knows how large a picture will be shown, and the decoder must know it *before* it starts. Scaling down afterwards is too late, because the full size has been in memory already. So Android's classic API works in two passes: read the dimensions from the start of the file without decoding, work out a factor, then decode for real.

Where the pixels are stored has changed. Up to Android 2.3 they were in native memory, outside the Java heap, and had to be released by hand with `recycle()`. From 3.0 to 7.1 they were on the Java heap, whose limit made `OutOfMemoryError` the typical crash of those years. Since Android 8.0 they are in native memory again. The small Java object that stands for the picture tells the garbage collector how much native memory hangs on it (through `NativeAllocationRegistry`), and that memory is released with it.

### 5 · 🏗️ How it works internally
| `Bitmap.Config` | Bytes/px | 1080 × 2400 full screen | Notes |
|---|---:|---:|---|
| `ALPHA_8` | 1 | 2.6 MB | Mask only, no colour |
| `RGB_565` | 2 | 5.2 MB | No alpha; visible banding on gradients |
| `ARGB_8888` | 4 | **10.4 MB** | The default; what you get unless you ask otherwise |
| `RGBA_F16` | 8 | 20.7 MB | Wide gamut / HDR |
| `HARDWARE` | 4 (in graphics memory) | 10.4 MB, not on the Java heap | API 26+; immutable, no `getPixels`, cannot be drawn into |

Worked examples worth memorising:

- 4000 × 3000 (12 MP camera photo) `ARGB_8888` = **48 MB**.
- Half the width and half the height = a quarter of the pixels = 12 MB.
- One full screen, 1080 × 2400 = 10.4 MB.

**`Bitmap.Config.HARDWARE`** (API 26+) stores pixels in graphics memory as an immutable `GraphicBuffer`, shared with the GPU. It removes Java-heap and native-heap pressure and makes drawing cheaper (no upload per frame). The costs: it cannot be mutated, `getPixels()`/`copyPixelsToBuffer` fail, it cannot be used as a `Canvas` target or with `inBitmap`, and each one consumes a **file descriptor** — which is why image loaders cap how many they create. It is not free memory; it is memory in a different accounting bucket that still counts toward the device's total and toward your app's graphics footprint.

**Two-pass decoding:**

1. `BitmapFactory.Options().apply { inJustDecodeBounds = true }` → decode returns `null` but populates `outWidth`, `outHeight`, `outMimeType`. No pixels are allocated.
2. Compute `inSampleSize` — the decoder honours **powers of two** and rounds down to the nearest one, so `inSampleSize = 3` behaves as 2. Then decode with `inJustDecodeBounds = false`.

`inSampleSize = 4` divides both dimensions by 4, so memory drops by **16×**. That quadratic relationship is the whole game.

Other relevant options: `inPreferredConfig` (request `RGB_565` for opaque photos), `inBitmap` (reuse an existing mutable bitmap's allocation — since API 19 the only requirement is that the new bitmap's byte count fits the reused one's `getAllocationByteCount()`), `inScaled`/`inDensity`/`inTargetDensity` (density-aware scaling), `inPremultiplied`.

**`ImageDecoder`** (API 28+) is the modern replacement for `BitmapFactory`: `ImageDecoder.decodeBitmap(source) { decoder, info, _ -> decoder.setTargetSize(w, h) }` performs the sizing in one pass with the exact size (not just powers of two), supports animated GIF/WebP via `decodeDrawable` → `AnimatedImageDrawable`, and handles HEIF. Both functions normally produce hardware bitmaps unless you choose another allocator.

### 6 · ⚠️ Caveats & gotchas
- **A photo lies on its side.** Cameras often store the picture as the sensor saw it and add a note, the EXIF orientation, that says how to turn it. `BitmapFactory` ignores the note. Read it with `ExifInterface` from `androidx.exifinterface` and rotate the bitmap. Coil and Glide do this for you.
- **File size tells you nothing about memory.** A 200 KB PNG can be 8000 × 8000 (256 MB decoded). Always check `outWidth`/`outHeight` first.
- `inSampleSize` is rounded down to a power of two by `BitmapFactory`. Requesting 3 gives you 2 — and twice the memory you budgeted.
- Hardware bitmaps consume file descriptors. Thousands of them exhaust the per-process FD limit and manifest as unrelated `IOException`s on file or socket operations.
- Never call `bitmap.recycle()` on a bitmap owned by Coil or Glide. The loader may still have it in a cache and will hand a recycled bitmap to the next request.
- `RGB_565` has no alpha channel. Using it for images with transparency produces black backgrounds; using it for gradients produces visible banding.
- On a `Canvas`, drawing a large bitmap scaled down still uploads the full texture. Downsample at decode time, not at draw time.
- `Bitmap.createScaledBitmap` allocates the source **and** the destination — briefly holding both.
- For icons use vector drawables. They need no large source picture, though Android may keep a small drawn copy at the size shown.

### 7 · 🧠 Misconceptions
- *"Hardware bitmaps are free memory."* They move the allocation to graphics memory. It still counts toward the device's memory, still shows in the profiler's *Graphics* category, and still triggers `onTrimMemory`.
- *"`OutOfMemoryError` means the device is out of RAM."* Pre-API-26 it meant the Java heap limit (often 128–512 MB, set per device) was exceeded. Since API 26 bitmaps are native, so bitmap pressure shows up as low-memory kills rather than clean OOMs — often *harder* to diagnose.
- *"Compose `Image` handles sizing for me."* `Modifier.size()` constrains layout, not decode. A full-resolution `ImageBitmap` in a 48 dp box is still full resolution in memory.
- *"`inSampleSize = 2` halves memory."* It halves each dimension, so it **quarters** memory.
- *"I should recycle bitmaps to be safe."* `recycle()` frees the pixels at once, whoever still needs them, and drawing the bitmap afterwards throws `Canvas: trying to use a recycled bitmap`. For a large bitmap that you made yourself and are certainly finished with, it is a fair way to release memory early. In all other cases let the loader and the garbage collector do it.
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
| Icons and simple shapes | Vector drawables; no full-size source picture is decoded |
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

🟢 **The default for new Compose apps.**

### 1 · In one line
Give Coil a URL and a place on the screen, and it downloads the picture, decodes it at the size of that place, shows it, and remembers it for next time.

### 2 · The problem it solves
```kotlin
AsyncImage(
    model = "https://example.com/asha.jpg",
    contentDescription = "Asha",
    modifier = Modifier.size(48.dp),
)
```

Written by hand, this would be a download, a two-pass decode, a store for finished pictures, another for downloaded files, and stopping all of it when the row scrolls away. Get the last part wrong, and a slow picture appears in a row that now shows somebody else.

Older loaders such as Glide were built for `ImageView`. In Compose there is no such object, and the size of a place is known only when the layout has been measured. Coil fits both: a request is a coroutine, which ends when the composable leaves the screen, and the size comes from Compose's layout.

### 3 · Example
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

### 4 · Why it was designed this way
Three decisions define Coil 3:

- **Coroutines as the concurrency model**, so a request is a suspending function and cancellation is free — leaving composition cancels the job, which cancels the fetch and the decode.
- **Multiplatform**, using Skiko/Skia off Android. This forced `Drawable` to be replaced by a Coil-owned `Image` interface and `Context` by `PlatformContext` in common code.
- **Networking is opt-in.** `coil-core` no longer loads network images by default; you add `coil-network-okhttp` or `coil-network-ktor3`. This is a deliberate change so consumers can pick their HTTP stack, or ship no network dependency at all for local-only images.

### 5 · 🏗️ How it works internally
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

**Caching.** Unless you set it, the `MemoryCache` may use 20 % of the memory Android allows the app (15 % on low-memory phones). The 0.25 in the example is a choice. `DiskCache` is an Okio LRU. Note that **Coil 3 does not respect HTTP cache-control headers by default** — a deliberate change from Coil 2, configurable through the network artifact. `ImageRequest.Builder.memoryCachePolicy`/`diskCachePolicy`/`networkCachePolicy` take `CachePolicy.ENABLED`/`READ_ONLY`/`WRITE_ONLY`/`DISABLED`.

**Other Coil 3 changes worth knowing:** `Coil` → `SingletonImageLoader`; `ImageLoaderFactory` → `SingletonImageLoader.Factory`; `Parameters` → `Extras` (identity-based, no string keys); `AsyncImagePainter.state` is now a `StateFlow`; a file's last-modified timestamp is no longer part of the cache key by default (it required a main-thread disk read).

### 6 · ⚠️ Caveats & gotchas
- **`coil-core` alone cannot load `http(s)://` URLs.** Missing the network artifact produces a failed request, not a build error. This is the most common Coil 2 → 3 migration bug.
- `rememberAsyncImagePainter` defaults to `Size.ORIGINAL`. Supply a size or use `AsyncImage`.
- `SubcomposeAsyncImage` costs subcomposition per item; do not use it as the default in lists.
- **Private pictures stay on the phone after logout.** Clear both caches then: `imageLoader.memoryCache?.clear()` and, on a background thread, `imageLoader.diskCache?.clear()`.
- Cache-control headers are ignored by default in Coil 3; if you relied on server-driven expiry, configure it explicitly.
- Coil 3 changed Maven coordinates (`io.coil-kt` → `io.coil-kt.coil3`) and package (`coil` → `coil3`) so both majors can coexist — which means a transitive dependency can silently pull Coil 2 alongside your Coil 3.
- `maxBitmapSize` caps output at 4096 × 4096 by default; a deliberately huge image is downsampled rather than faithfully decoded.
- Sharing your API `OkHttpClient` with the image loader means images and API calls share the [`Dispatcher`](#dispatcher--concurrency) per-host budget. Usually you want `newBuilder()` with a separate dispatcher.
- In shared code, `Drawable` is called `Image`. Android code converts with `Drawable.asImage()` and `Image.asDrawable(resources)`.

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

## Exercises

**1. Read the conversation.** The app sends this and gets the answer below. What happened, what should the app show, and should it repeat the request?

```text
> GET /v1/orders?page=2 HTTP/1.1
> Host: api.example.com
> Authorization: Bearer eyJhbGci…

< HTTP/1.1 429 Too Many Requests
< Retry-After: 30
< Content-Type: application/json
<
{"error":"rate_limited"}
```

**2. Do the sum.** A user has a round trip of 200 ms. A screen needs one request to `api.example.com` and then, with its result, one to `cdn.example.com`. DNS is not cached, TLS is 1.3, and the two hosts cannot share a connection. The server needs 50 ms each time. How long until the second answer begins? What if both came from the same host?

**3. Find three mistakes.**

```kotlin
class NewsRepository {
    suspend fun news(): List<NewsDto> = withContext(Dispatchers.IO) {
        val client = OkHttpClient()
        val response = client.newCall(Request.Builder().url(URL).build()).execute()
        Json.decodeFromString(response.body.string())
    }
}
```

**4. What will the user see?** The server adds a new kind of notification, `{"kind":"poll", …}`. The app of last month reads the list with kotlinx.serialization, `ignoreUnknownKeys = true` and a sealed interface of three kinds. What happens, and why does `ignoreUnknownKeys` not help?

**5. Decide about the retry.** For each, say whether the app may repeat it automatically after a timeout, and what you would need: (a) `GET /feed`; (b) `PUT /profile` with the complete profile; (c) `POST /comments`; (d) `DELETE /comments/17`; (e) `POST /likes/increment`.

**6. How much memory?** A grid shows 3 columns on a screen 1,080 pixels wide, with 12 square pictures visible. The originals have 3,000 × 3,000 points. Compare the memory for decoding at full size and at the size shown.

**7. Build it.** Write an app with a list from `https://jsonplaceholder.typicode.com/posts` and a detail screen. Give it five states: loading, content, offline with "Try again", "not available" for a 404, and a general "something is wrong on our side" for an answer the app cannot read. Then check: airplane mode; the path `/posts/99999`; rotation during loading; and a test with `MockWebServer` that answers with an HTML page and status 200.

<details>
<summary>Answers</summary>

**1.** The server is limiting how often this app or user may ask. Nothing is wrong with the request or the login. The answer says when to come back: after 30 seconds. Keep showing page 1, wait at least that long, add a small random extra, and try once more. Repeating at once makes it worse. If you see this often, look for a request that runs in a loop.

**2.** First request: DNS 200 + TCP 200 + TLS 200 + request 200 + server 50 = 850 ms. The second goes to another host, so the same again: 850 ms. Together 1.7 s. On the same host the second needs only 200 + 50 = 250 ms, so 1.1 s together. If the server could send both parts in one answer, it would be 850 ms or little more.

**3.** (a) A new client for each call, so no connection is ever reused. (b) The status is not checked. A 500 with an error page goes into the JSON parser and is reported as a parsing error. (c) `Json` with its default settings fails on the first field the server adds. Also worth saying: `execute()` in `withContext` keeps running when the coroutine is cancelled, while a Retrofit `suspend` function would be cancelled. `string()` does close the body, so there is no leak here; as soon as you add an early `return` or `throw` before it, you need `use { }`.

**4.** An exception for the *whole list*, so the user sees no notifications at all. `ignoreUnknownKeys` is about unknown *fields*. Here an unknown *type* is requested. Register a default with `polymorphicDefaultDeserializer`, as in the example, and leave out items of kind `Unknown`.

**5.** (a) Yes; it changes nothing. (b) Yes; replacing twice with the same content has the same result. If the profile may have been changed elsewhere in between, send the version as well. (c) Not without an idempotency key or an id made on the phone; otherwise the comment may appear twice. (d) Yes; afterwards it is gone either way. The second attempt may answer 404, which you should treat as success. (e) No. Ask for a different API: "user X likes post Y", which can be repeated.

**6.** Full size: 3,000 × 3,000 × 4 = 36 MB each, 432 MB for twelve. At the size shown: 1,080 ÷ 3 = 360 pixels, 360 × 360 × 4 = 518,400 bytes, 6.2 MB for twelve. That is about 70 times less.

**7.** Airplane mode: `UnknownHostException`, so "offline", and "Try again" works once the connection is back. `/posts/99999`: `HttpException` with code 404, so "not available", without a retry button. Rotation: no second request, because the ViewModel keeps the coroutine. The HTML page: `api.post(1)` throws `SerializationException`, which must lead to the fifth state and not to "offline", because the user cannot repair it by looking for a better network.

</details>

That completes the first reading. You can follow a request from the tap to the pixels, say which layer a failure comes from, and set up the client, the conversion, the login and the images so that ordinary failures stay small. The sections that follow describe tools you may meet instead of the ones above.

---

## Glide, Picasso & Fresco

✅ **Glide's signature idea — the lifecycle-aware `RequestManager` — is still the best answer for View-based apps.**

### 1 · In one line
Glide is the image loader for apps built from Views. You tell it which screen a request belongs to, and it stops the work when that screen goes away.

### 2 · The problem it solves
You scroll fast through a `RecyclerView` list of people. For a moment, each row shows the wrong face. The list reuses the row views that have scrolled away (chapter 08), and the download for the *previous* person finishes after the row has been given to the next.

```kotlin
Glide.with(fragment).load(person.photoUrl).into(holder.photo)
```

`into(view)` cancels whatever was loading for this view before. `with(fragment)` ties the request to the screen: it pauses when the screen is hidden and is dropped when it is destroyed. Everyone who wrote this by hand wrote the same cancelling code, and usually got it wrong.

Glide also reuses the *memory* of pictures that are no longer shown for the next ones. On phones before Android 8, where pictures were on the Java heap, that made the difference between smooth and unusable.

### 3 · Example
```kotlin
// ✅ Lifecycle-bound: pauses on stop, cancels on destroy, no manual cleanup.
fun ImageView.bindPoster(url: String, smallUrl: String, version: String) {
    Glide.with(this)                                   // View → finds the host lifecycle
        .load(url)
        .diskCacheStrategy(DiskCacheStrategy.AUTOMATIC)
        .signature(ObjectKey(version))                 // cache-bust when the server version changes
        .thumbnail(Glide.with(this).load(smallUrl).centerCrop())   // a small file, shown first
        .centerCrop()                                  // size: Glide waits for the view's layout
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

### 4 · Why it was designed this way
Glide finds out about the screen's lifecycle by itself. Older versions added an **invisible fragment** to the screen; newer ones observe the lifecycle of AndroidX activities and fragments directly. The developer opts in simply by choosing the right argument to `with()` — which is also the failure mode, because `Glide.with(applicationContext)` gets **no lifecycle at all**.

`BitmapPool` exists because `inBitmap` requires *someone* to keep mutable bitmaps around, bucketed by allocation size. Glide made that a first-class subsystem sized from a `MemorySizeCalculator` that accounts for screen size and device memory class.

### 5 · 🏗️ How it works internally
**Lifecycle.** `Glide.with(activity | fragment | view | context)`:

| Argument | Lifecycle scope | Behaviour |
|---|---|---|
| `Fragment` / `Activity` | That component | Pause on stop, resume on start, clear on destroy |
| `View` | The View's host fragment/activity, found by walking up | Same as that host |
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

**Other machinery:** `RequestOptions`/`RequestBuilder` (`override(w, h)`, `placeholder`, `error`, `format(DecodeFormat.PREFER_RGB_565)`, `signature(ObjectKey(version))`, `transform(...)`); `thumbnail(otherRequest)` starts a second, smaller request that is shown until the full one is ready (the older `thumbnail(0.25f)` is deprecated); `preload()` warms the cache ahead of scroll; a custom `ModelLoader<Model, Data>` teaches Glide to load your own model type (an authenticated internal URI, for example), registered via an `@GlideModule AppGlideModule`/`LibraryGlideModule`.

**Picasso 🔵.** Square's first loader: `Picasso.get().load(url).into(imageView)`. Simple and small, for `ImageView` only. The last stable release, 2.71828, is from 2018, and version 3 never got past alpha. Fine to keep in an old app, not a choice for new work.

**Fresco 🔵.** Facebook's pipeline with `SimpleDraweeView` and `DraweeHierarchy`. Its historical advantage was storing bitmaps in **ashmem** (purgeable native memory) when Android kept bitmaps on the Java heap — a large win on Android 4.x–7.x that **API 26 made largely moot** by moving all bitmap pixels to native memory. It remains actively maintained and is still strong on progressive JPEG, animated formats and aggressive memory control, at a significant APK-size cost and with an API that does not resemble anything else in the ecosystem.

### 6 · ⚠️ Caveats & gotchas
- **`Glide.with(applicationContext)` disables the feature you chose Glide for.** Always pass the `View`, `Fragment` or `Activity`.
- Calling `Glide.with()` after `onDestroy` throws `IllegalArgumentException` ("You cannot start a load for a destroyed activity") — a common crash from callbacks that outlive the screen.
- A custom `AppGlideModule` is found through generated code. Use the KSP processor, `com.github.bumptech.glide:ksp`, instead of the older `compiler` artifact, which needs KAPT. The KSP one does not generate the `GlideApp` class; call `Glide.with(...)`. Without a custom module you need neither.
- `BitmapPool` reuse requires **mutable** bitmaps, so it is mutually exclusive with hardware bitmaps for the same image.
- Never `recycle()` a Glide-owned bitmap; the pool may hand it out again.
- `signature()` is the only reliable cache-buster for a URL whose content changed. Appending `?t=` defeats the disk cache and re-downloads every time.
- Glide's APK contribution is larger than Coil's, and it brings its own disk cache separate from OkHttp's.
- Fresco's `SimpleDraweeView` requires `Fresco.initialize()` before any view inflates — a common startup crash after adding it.

### 7 · 🧠 Misconceptions
- *"Glide is obsolete because Compose exists."* Glide remains excellent for `RecyclerView`/`View` apps, and its `BitmapPool` still helps on low-end devices. Its weakness is Compose ergonomics, not correctness.
- *"`DiskCacheStrategy.ALL` is the safest choice."* It stores both the original *and* every transformed variant — often several times the disk of `AUTOMATIC` for no benefit.
- *"Fresco is better because of ashmem."* That advantage was against the Java-heap bitmap era. Since API 26 all bitmaps are in native memory.
- *"Picasso is maintained because the repo isn't archived."* There has been no stable release since 2018.
- *"`thumbnail()` with the same URL costs nothing extra."* On the first load it can cost a second download. The two requests have different sizes, so Glide treats them as separate and starts both before either has filled the disk cache. For pictures from the network, give the thumbnail the address of a smaller file.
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
| Maintenance (Dec 2026) | Active (3.7.0) | Active (5.0.10) | **Dormant: last stable release 2018** | Active (3.10.0) |
| Animated formats | `coil-gif` (Android) | GIF/WebP built in | ❌ | Best-in-class, progressive JPEG |
| Build friction | No processor | KSP for `AppGlideModule` (optional) | None | Requires explicit `initialize()` |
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

## Ktor Client 🟠

🟠 **Depends on whether you share code with other platforms.** For an Android-only app it is not better than Retrofit. It works in more places.

### 1 · In one line
Ktor is an HTTP client written entirely in Kotlin, which works on Android, iOS, the desktop and the web, so that one networking layer can serve all of them.

### 2 · The problem it solves
Your company starts an iPhone app and wants to use the same Kotlin code for its data (**Kotlin Multiplatform**, KMP; the shared part lies in a folder named `commonMain`). Retrofit cannot come along. It creates its objects with `java.lang.reflect.Proxy`, and there is no Java on an iPhone.

In Ktor you call functions instead of describing an interface, and nothing in them is tied to Java:

```kotlin
val post: PostDto = client.get("https://jsonplaceholder.typicode.com/posts/1").body()
```

### 3 · Example
```kotlin
// commonMain — this compiles for Android, iOS, JVM, JS and WASM.
class ProfileApi(private val client: HttpClient) {
    suspend fun profile(userId: String): ProfileDto =
        client.get("users/$userId") { accept(ContentType.Application.Json) }.body()

    suspend fun updateProfile(userId: String, body: ProfileDto): ProfileDto =
        client.put("users/$userId") {
            contentType(ContentType.Application.Json)    // without it there is no conversion to JSON
            setBody(body)
        }.body()
}

// androidMain — the engine and its OkHttp configuration are platform-specific.
actual fun httpClient(tokens: TokenStore): HttpClient = HttpClient(OkHttp) {
    engine {
        config { retryOnConnectionFailure(true) }
        addNetworkInterceptor(WireMetricsInterceptor(metrics))   // plain OkHttp interceptors still work
    }
    install(ContentNegotiation) {
        json(Json { ignoreUnknownKeys = true; explicitNulls = false })
    }
    install(HttpTimeout) {
        requestTimeoutMillis = 30_000     // ← without this plugin nothing limits the whole request
        connectTimeoutMillis = 10_000
        socketTimeoutMillis = 10_000
    }
    install(HttpRequestRetry) {
        // Only reads. A repeated POST may create something twice.
        retryIf(maxRetries = 3) { request, response ->
            request.method == HttpMethod.Get && response.status.value in 500..599
        }
        retryOnExceptionIf(maxRetries = 3) { request, cause ->
            request.method == HttpMethod.Get && cause is IOException
        }
        exponentialDelay()                // waits longer each time, with a random part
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

The `Auth` plugin guards the refresh with a lock, so several 401s lead to one refresh. The other points under [Authentication & token refresh](#authentication--token-refresh) apply here as well. Two more belong to Ktor:

- **It keeps the tokens in memory.** After a logout or a change of account the client goes on using the old ones until you call `client.clearAuthTokens()`.
- **`sendWithoutRequest` decides only about the first attempt.** If you call a full address on another server and it answers 401, the plugin repeats the request *with your token*. Use a second client without `Auth` for servers that are not yours.

### 4 · Why it was designed this way
Two facts shaped it. Shared code cannot use Java's reflection, so types are passed along by the compiler (`body<PostDto>()`). And each platform has its own way to reach the network, so Ktor has exchangeable **engines**: OkHttp on Android, Apple's `NSURLSession` on iOS, `fetch` in the browser, and CIO, which is written in Kotlin.

Everything beyond sending is a **plugin** that you install: JSON, logging, login, retries, *even timeouts and errors*. A plugin says in which phase of a request it runs, so plugins from different sources can work together.

### 5 · 🏗️ How it works internally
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

`HttpTimeout.requestTimeoutMillis` corresponds to OkHttp's `callTimeout`. Without the plugin you get whatever the engine does by default: with the OkHttp engine, a silent server was given up after 10 seconds in my test (OkHttp's read timeout), and nothing limited the whole request. Other engines have other defaults. Install the plugin, so that all platforms behave the same.

On Android the OkHttp engine delegates to a real `OkHttpClient`, so **everything in this chapter about pooling, dispatcher limits and interceptors still applies** — you configure it inside `engine { config { … } }` or `engine { addInterceptor(…) }`.

`HttpClient` owns a coroutine scope and must be `close()`d (or scoped to a DI singleton for the process lifetime). Leaking one per screen leaks its engine and pool, exactly like leaking an `OkHttpClient`.

### 6 · ⚠️ Caveats & gotchas
- **Without `HttpTimeout`, timeouts are whatever the engine happens to do**, and none covers the whole request.
- Engines are genuinely different: Darwin does not honour every OkHttp-ish setting, CIO has its own TLS stack, and the JS engine cannot set some headers at all. Test on every target you ship.
- **A 500 is not an exception.** Unlike in Retrofit, `client.get(…)` returns normally with `status = 500`, and `.body<T>()` then fails on the error page. Set `expectSuccess = true` to get `ClientRequestException` for 4xx and `ServerResponseException` for 5xx.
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
| ❌ Unsafe defaults | No limit for a whole request and no exception for errors, until you configure them |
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
| Timeouts | OkHttp's defaults, plus `callTimeout` if you set it | The engine's defaults, or the plugin |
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

## Moshi ✅

✅ **A good choice on Android, if you let it generate code.** In new projects kotlinx.serialization has the edge, because it also works on other platforms.

### 1 · In one line
Moshi turns JSON into objects with small converters called adapters, which it can generate for your classes during the build.

### 2 · The problem it solves
You will meet Moshi in many apps written between about 2018 and 2024, often as the replacement for Gson. It was written because Gson could put `null` into a Kotlin property that is not nullable. For the same bad JSON, Moshi stops and tells you where:

```text
JsonDataException: Non-null value 'name' was null at $.name
JsonDataException: Required value 'id' missing at $
```

It also reads directly from the connection's stream, so a large answer is never held in memory as one string.

### 3 · Example
```kotlin
// Here Instant is java.time.Instant, which Moshi does not know, hence the adapters below.
@JsonClass(generateAdapter = true)   // ← KSP generates FeedItemDtoJsonAdapter at compile time
data class FeedItemDto(
    val id: String,
    val title: String,
    @Json(name = "published_at") val publishedAt: Instant,
    @Json(name = "author_name") val authorName: String = "Unknown",
    @Json(ignore = true) val localOnly: Boolean = false,
)

// A qualifier so only THIS field uses epoch-seconds while other Instants use ISO-8601.
// Without @Retention, on purpose: with Kotlin 2.5.0, KSP 2.3.16 and Moshi 1.15.2 the generator
// failed on a property whose qualifier had an explicit @Retention. RUNTIME is the default anyway.
@JsonQualifier annotation class EpochSeconds

object InstantAdapters {
    @ToJson fun toIso(value: Instant): String = value.toString()
    @FromJson fun fromIso(value: String): Instant = Instant.parse(value)

    // The qualifier stands on the Instant: a parameter when writing, the result when reading.
    @ToJson fun toEpoch(@EpochSeconds value: Instant): Long = value.epochSecond
    @FromJson @EpochSeconds fun fromEpoch(value: Long): Instant = Instant.ofEpochSecond(value)
}

sealed interface FeedEvent {
    @JsonClass(generateAdapter = true) data class Post(val item: FeedItemDto) : FeedEvent
    @JsonClass(generateAdapter = true) data class Removal(val id: String) : FeedEvent
    data object Unknown : FeedEvent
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
    implementation("com.squareup.moshi:moshi-adapters:<version>")   // PolymorphicJsonAdapterFactory
    ksp("com.squareup.moshi:moshi-kotlin-codegen:<version>")
    // Do NOT also add moshi-kotlin (the kotlin-reflect one) unless you specifically need it.
}
```

### 4 · Why it was designed this way
`JsonAdapter<T>` is a two-method interface (`fromJson(JsonReader)`, `toJson(JsonWriter, T?)`), which makes every customisation a *composition* rather than a configuration flag. `Moshi` itself is a lookup: given a `Type` and a set of annotations, walk the registered `JsonAdapter.Factory` list and return the first adapter that claims it. That design is why `@ToJson`/`@FromJson` methods, `PolymorphicJsonAdapterFactory`, `nullSafe()` and `Types.newParameterizedType` all compose without special cases.

Building on Okio means the reader pulls tokens directly from the `BufferedSource` that OkHttp already has — no intermediate `String`, no double allocation of a large body.

### 5 · 🏗️ How it works internally
**Adapter resolution.** `moshi.adapter(type, annotations)` iterates factories in registration order (yours first, then built-ins, then the reflective/`ClassJsonAdapter` fallback). Results are cached per `(type, annotations)`.

**The three modes:**

| Mode | How it resolves | Kotlin defaults/nullability | Cost |
|---|---|---|---|
| Built-in | `StandardJsonAdapters` for primitives, `String`, `Collection`, `Map`, enums | n/a | Free |
| **KSP codegen** | `@JsonClass(generateAdapter = true)` → a generated `UserJsonAdapter` class found by naming convention | **Enforced** — calls the real constructor, applies defaults | Compile-time only; zero reflection at runtime |
| Reflective Kotlin | `KotlinJsonAdapterFactory` from `moshi-kotlin`, which examines the class at run time | Enforced | A large extra dependency (`kotlin-reflect` in 1.x); slow first use; needs keep rules |
| Java classes | `ClassJsonAdapter` sets fields directly | n/a | Refuses Kotlin classes |

> **If you forget the annotation**, Moshi does not guess. On first use of the class it throws `IllegalArgumentException: Cannot serialize Kotlin type … Please use KotlinJsonAdapterFactory … or use code gen`. That happens at run time and only on that screen, so test each DTO once.

- **Null safety.** A generated adapter throws `JsonDataException` when a non-null property receives `null` or is absent with no default — with a message naming the property and the JSON path (`$.user.name`). That message is the single most useful thing Moshi does.
- **Custom adapters.** `@ToJson`/`@FromJson` methods on a plain object registered with `Moshi.Builder().add(MyAdapters)`. Moshi matches them by signature, and they can delegate: a `@FromJson fun fromJson(delegate: UserJson): User` performs a two-stage conversion.
- **Polymorphism.** `PolymorphicJsonAdapterFactory.of(Shape::class.java, "type").withSubtype(Circle::class.java, "circle").withDefaultValue(Unknown)` — the `withDefaultValue`/`withFallbackJsonAdapter` part is what stops a new server-side subtype from crashing old clients.
- **Generics and erasure.** `moshi.adapter<List<User>>(Types.newParameterizedType(List::class.java, User::class.java))`, or the reified `moshi.adapter<List<User>>()` extension from `moshi-kotlin`.
- **Qualifiers.** A `@JsonQualifier annotation class Iso8601` lets two `Date` fields use different adapters — the mechanism Moshi uses instead of per-field adapter configuration.

### 6 · ⚠️ Caveats & gotchas
- **Forgetting `@JsonClass(generateAdapter = true)`** crashes when the class is first used, perhaps on a screen nobody tested. Write one test that asks Moshi for an adapter for every DTO.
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
| ❌ Late failure | A missing `@JsonClass` is noticed only at run time |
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

🔴 **Do not use it for new Kotlin code.** You need this section because older apps and some SDKs still do.

### 1 · In one line
Gson can create a Kotlin object without calling its constructor, so a property declared as `String` can hold `null`, and the crash comes later, somewhere else.

### 2 · The problem it solves
The crash report says `NullPointerException` in the profile screen, at `user.name.length`. But `name` is a `String`, not a `String?`, and it even has a default value. How can it be null?

```kotlin
data class User(val id: String, val name: String = "unknown", val age: Int = 18)

val user = Gson().fromJson("""{"id":"u1"}""", User::class.java)
println(user)          // User(id=u1, name=null, age=0)
user.name.length       // NullPointerException, on whichever screen uses it first
```

The server left out `name`, and both promises were broken: the default was not used, and the property is null. Nothing failed when the JSON was read.

### 3 · Example
```kotlin
// ❌ BROKEN: silent Kotlin unsoundness under Gson.
data class ProfileDto(
    val id: String,
    val displayName: String = "Anonymous",
    val followers: Int = -1,          // -1 = unknown
)
val broken = Gson().fromJson("""{"id":"u1","displayName":null}""", ProfileDto::class.java)
// broken.displayName is null; broken.followers is 0, not -1: "nobody follows her".

// ✅ FIX 1 (preferred): stop using Gson for Kotlin models.
@Serializable
data class ProfileDtoKx(
    val id: String,
    @SerialName("displayName") val displayName: String = "Anonymous",
    val followers: Int = -1,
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
# If Gson must stay: your models are the wire contract, so keep their fields AND constructors.
# With <fields> alone R8 sees nothing that creates the class, makes it abstract, and the
# release crashes (chapter 16). More robust: @SerializedName on every field. Gson 2.11 and
# newer has rules of its own for such classes.
-keepclassmembers class com.example.network.dto.** {
    <init>(...);
    <fields>;
}
-keepattributes Signature, *Annotation*
```

### 4 · Why it was designed this way
Gson was written in 2008 for Java, where any reference may be null and classes often have no constructor without parameters. To be useful it had to create such objects anyway. So if it finds no constructor without parameters, it asks Java's internal `Unsafe` class for a piece of memory of the right size and fills in the fields. No constructor runs. In Java that rarely matters. In Kotlin the constructor is where defaults and checks live.

### 5 · 🏗️ How it works internally
`Gson.fromJson` resolves a `TypeAdapter<T>` through a factory list, ending at `ReflectiveTypeAdapterFactory`. That factory:

1. Asks `ConstructorConstructor` for an `ObjectConstructor<T>`. For a Kotlin `data class` with only a parameterised constructor, this becomes `UnsafeAllocator` → `Unsafe.allocateInstance(clazz)`.
2. Builds a map of JSON name → `BoundField`, using `Field.getName()` (or `@SerializedName`).
3. Reads the document, calling `field.set(instance, value)` for each match. **Absent fields are simply never set** — they retain the zero value from `allocateInstance`: `null` for references, `0` for numbers, `false` for booleans.

There is an exception that makes the bug harder to see. If *every* parameter has a default, Kotlin also produces a constructor without parameters, Gson uses it, and the defaults apply: `data class User(val id: String = "x", val name: String = "unknown")` read from `{}` gives `name=unknown`. Add one required parameter and the defaults of all the others stop working. And a `null` that is written in the JSON gets into a non-null property in either case.

For the same reason `init` blocks never run, `require(...)` validation is skipped, and `equals`/`hashCode`/`copy` operate on a state the constructor would have rejected.

**Erasure and `TypeToken`.** `List<User>::class.java` is `List`, so Gson needs the reified-through-a-subclass trick: `object : TypeToken<List<User>>() {}.type`. With plain `List::class.java` you get a list of maps, and a `ClassCastException` when you first treat one as a `User`.

**R8.** Gson reads `Field.getName()`, so **field names are the wire contract** and R8 renames them. Gson ships consumer rules for its own internals (including `TypeToken` subclasses), but your model classes must either be kept explicitly or annotate every field with `@SerializedName`. A minified release build that returns all-null objects is the classic symptom.

### 6 · ⚠️ Caveats & gotchas
- The failure is **silent and delayed**. Parsing succeeds; the NPE happens later, in unrelated code, on a device you don't have.
- It works perfectly in debug and on well-formed payloads. It fails on the payload variant you didn't test and on the minified build you ship.
- Kotlin's compiler cannot warn you: the property's type says non-null, so it inserts no null check on reads.
- R8 renaming fields turns every model into all-nulls. Keep rules or `@SerializedName` on every field are mandatory.
- Gson's date handling is locale/timezone sensitive by default and has bitten many apps; register an explicit adapter.
- `Gson` instances are thread-safe and should be shared; constructing one per parse is pure waste.
- Kotlin's `data class` `copy()` on an Unsafe-constructed instance propagates the invalid state.

All of this was tried with Gson 2.15.0, the current version in December 2026. `GsonBuilder().disableJdkUnsafe()` makes Gson throw instead of skipping the constructor, which at least shows you the affected classes.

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
Instead of writing field names as text, binary formats write a number for each field, which makes messages smaller and gives strict rules for changing them. You can no longer read them by eye.

### 2 · The problem it solves
A list of 500 products repeats `"product_name"`, `"price_in_paise"` and `"available"` 500 times. The names can take more room than the values. And nothing written down says that `price_in_paise` is a number, until the day it arrives as `"1999"` in quotation marks.

**Protocol Buffers** (protobuf), from Google, solve both with a **schema**, a file that both sides share:

```protobuf
message Product {
  string name = 1;
  int64 price_in_paise = 2;
}
```

A generator makes Kotlin or Java classes from it. In the message, the name is replaced by the number. The price field for 1,999 is three bytes: `10 CF 0F`. The first says "field 2, a whole number", the other two are the value.

### 3 · Example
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
    // Without a handler, a damaged file makes every later read fail (chapter 11).
    corruptionHandler = ReplaceFileCorruptionHandler { UserPrefs.getDefaultInstance() },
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

### 4 · Why it was designed this way
**The number is the identity of the field.** From this one decision comes everything else. An old app skips numbers it does not know. A new app uses the default for numbers that are missing. You may rename a field, since the name is not sent. You must never use a number for something else.

On Android use `protobuf-javalite`, a smaller version without the parts that a phone does not need.

### 5 · 🏗️ How it works internally
**The bytes.** Each field starts with a **tag** that combines its number and its kind: `number × 8 + kind`. Kinds are whole number (0), 64-bit (1), "length, then bytes" (2, for text and nested messages) and 32-bit (5). For field 2 with a whole number that is 2 × 8 + 0 = 16, in hexadecimal `10`. Whole numbers are stored as a **varint**, 7 bits per byte, with the eighth bit meaning "more follows": 1,999 = 15 × 128 + 79 becomes `CF 0F`. Since tags are varints too, **fields 1 to 15 need one byte and 16 to 2,047 need two**. Give the small numbers to the fields you repeat most.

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

**gRPC on Android.** gRPC uses protobuf not only for data but for the functions as well: the schema lists what can be called, and the generated code (a **stub**) makes a call to the server look like a local `suspend` function, or a `Flow` if the server sends many answers. It runs over HTTP/2. On Android the transport is `grpc-okhttp`, which contains its own copy of OkHttp's HTTP/2 code and does *not* use your `OkHttpClient`. What to know:

- A `ManagedChannel` is the expensive, long-lived object (the gRPC analogue of `OkHttpClient`); create one, shut it down (`shutdown()` + `awaitTermination`) on process teardown.
- Deadlines are per-call and **mandatory in practice**: `stub.withDeadlineAfter(30, SECONDS)`. Without one, a hung RPC hangs forever.
- Binary size is the main objection — `grpc-okhttp` + `grpc-stub` + `protobuf-javalite` + generated code is a meaningful APK increase compared to Retrofit + kotlinx over the same OkHttp.
- Streaming maps naturally to `Flow`, which is where gRPC genuinely beats REST.

**CBOR** (RFC 8949) is "binary JSON": self-describing, schemaless, no code generation. It is what WebAuthn/COSE use, so you will meet it in passkey work ([23 · Authentication & Identity](23-authentication-and-identity.md)). `kotlinx-serialization-cbor` encodes the same `@Serializable` classes. It saves bytes over JSON but gives none of protobuf's schema guarantees.

**FlatBuffers** stores data in its final in-memory layout, so you read a field by following an offset with **zero parsing and zero allocation**. Right for large, read-mostly, randomly-accessed data (game assets, big reference tables) where you touch a few fields of a huge buffer. Wrong for typical API payloads: the API is awkward, the buffers are larger than protobuf, and you pay schema/tooling cost for a benefit you will not measure.

**`Parcelable` is not a serialization format.** It is an IPC marshalling mechanism. `Parcel`'s byte layout is explicitly not stable across Android releases, so persisting a `Parcel` to disk is a documented mistake. It is also bounded by the ~1 MB Binder transaction buffer shared per process. Use it for `Intent` extras and saved state; use protobuf/JSON for anything durable.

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

## Precise definitions

Terms that are often confused, and why the difference matters.

**Safe (HTTP method).** Not meant to change anything on the server: `GET`, `HEAD`, `OPTIONS`, `TRACE`. It may be repeated freely. Whether the answer may also be *cached* is another question; in practice that means `GET`.

**Idempotent (HTTP method).** Doing it several times leaves the server in the same state as doing it once: the safe methods, plus `PUT` and `DELETE`. `DELETE` is idempotent but not safe. `POST` is neither, so a repeated one may create a duplicate.

**Idempotency key.** An id made on the phone, stored before the first attempt and sent unchanged with each, by which the server recognises a repetition. It is not a request id for tracing. If you create a new one per attempt, it is useless.

**Cache.** A copy you can throw away; losing it costs time. *Not* a source of truth. An app that shows nothing when its cache is empty has given it the wrong name.

**Source of truth.** The one local copy the screen reads and all writers update. Room with a `Flow` can be one. OkHttp's cache cannot: it knows only URLs, and you can neither search nor watch it.

**Serialization.** Turning objects into bytes or text from which they can be built again. The format and its changes over time matter.

**Marshalling.** Packing data to cross a boundary, usually between processes, including things only the system understands, such as open files. `Parcelable` does this for Binder. Its layout may change with each Android version, so never store it.

**Fresh, stale, valid.** *Fresh*: within its `max-age`. *Stale*: past it. *Valid*: the server has confirmed it with a `304`. `max-stale` accepts a stale copy *without* asking.

**Connected and validated.** *Connected*: the phone has joined a network. *Validated*: Android reached the internet through it. A captive portal is connected and not validated.

**Downsampling and scaling.** *Downsampling* decodes fewer pixels than the file has. *Scaling* changes pixels that are already decoded, so the full memory has been used.

**Memory cache and bitmap pool.** The *cache* holds finished pictures, found by request. The *pool* holds empty memory for the next picture. Glide has both, Coil only the cache.

**Application and network interceptor.** Before or after OkHttp's own redirect and cache steps. This decides how often it runs, whether it sees redirects and cache hits, and whether it can look at the connection.

---

## 🧩 Design patterns in play

If you know the classic design patterns, this list connects them to this chapter; if not, skip it. ✅ fits exactly · 🟡 fits roughly.

**OkHttp interceptor chain: ✅ [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility).** Each handler may act, short-circuit, or delegate to the next; the client does not know how many handlers exist. *Participants:* Handler = `Interceptor`; Chain/context = `RealInterceptorChain` (holds the list plus an index); Request/Response = the message; Owner = `OkHttpClient`, which builds the list. Direction: `RealCall` → chain → each `Interceptor` → `chain.proceed()` → the next chain instance.

**OkHttp `Authenticator`: ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy).** The 401-recovery algorithm is a replaceable object chosen at client-construction time. *Participants:* Context = `RetryAndFollowUpInterceptor`; Strategy = `Authenticator`; Concrete = `TokenAuthenticator`; Collaborators = `TokenStore`, `RefreshApi`. The context owns the strategy; the strategy knows nothing about the context.

**`ConnectionPool`: ✅ [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#object-pool).** Expensive-to-create sockets are retained after use and handed out again rather than reconstructed. *Participants:* Pool = `ConnectionPool`; Reusable = `RealConnection`; Client = `ExchangeFinder`/`ConnectInterceptor`; Eviction = a `TaskRunner` cleanup task bounded by idle count and keep-alive.

**Glide `BitmapPool`: ✅ [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#object-pool).** Mutable bitmap allocations are recycled into `inBitmap` rather than re-allocated. *Participants:* Pool = `LruBitmapPool` sized by `MemorySizeCalculator`; Reusable = `Bitmap`; Key strategy = `SizeConfigStrategy` (`allocationByteCount` + `Config`); Client = the decoder.

**`Request.Builder` · `OkHttpClient.Builder` · `ImageRequest.Builder`: ✅ [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#builder).** Many optional parameters are assembled step by step, then frozen into an immutable product. *Participants:* Builder = `*.Builder`; Product = the immutable `Request`/`OkHttpClient`/`ImageRequest`; `newBuilder()` provides Prototype-style copy-on-write derivation.

**Retrofit service interface: ✅ [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#proxy).** A stand-in object with the same interface as the "real" service intercepts every call and forwards it elsewhere — a literal `java.lang.reflect.Proxy`. *Participants:* Subject = your `@GET`-annotated interface; Proxy = the JDK dynamic proxy; Handler = Retrofit's `InvocationHandler`; Real subject = OkHttp's `Call.Factory`; Metadata = the cached `ServiceMethod`.

**Retrofit `Converter.Factory` / `CallAdapter.Factory`: 🟡 [Abstract Factory](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md#abstract-factory).** Factories produce families of related products (request and response converters) selected by type and annotations — but there is no fixed product family interface, so it is factory-list dispatch rather than textbook Abstract Factory. *Participants:* Factory = `Converter.Factory`; Products = `Converter<ResponseBody, T>` and `Converter<T, RequestBody>`; Client = `Retrofit`, iterating registered factories in order.

**Ktor plugin pipeline: 🟡 [Chain of Responsibility](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#chain-of-responsibility).** Phase-ordered handlers process a request/response context — a chain, but ordered by declared phase rather than by list position. *Participants:* Pipeline = `HttpRequestPipeline`/`HttpResponsePipeline`; Handlers = plugins installed into named phases; Context = the request/response context; Terminal = `HttpClientEngine`.

**`KSerializer<T>`: ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy).** The encode/decode algorithm for a type is a first-class object supplied to the format. *Participants:* Context = `Json`/`ProtoBuf`/`Cbor`; Strategy = `KSerializer<T>`; Concrete = the compiler-generated `$serializer` or a hand-written one; Registry = `SerializersModule`.

**Moshi `JsonAdapter`: ✅ [Adapter](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#adapter).** It converts one interface (a `JsonReader` token stream) into another (a Kotlin object), letting incompatible interfaces work together. *Participants:* Target = the Kotlin type; Adapter = `JsonAdapter<T>`; Adaptee = `JsonReader`/`JsonWriter`; Factory = `JsonAdapter.Factory` resolving by `(Type, annotations)`.

**Coil `Fetcher` / `Decoder` / `Transformation`: ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy).** Each pipeline stage is a pluggable algorithm selected per request by a registry. *Participants:* Context = `ImageLoader`; Strategies = `Fetcher`, `Decoder`, `Transformation`, `Keyer`, `Mapper`; Registry = `ComponentRegistry` (populated by a service loader); Product = `Image`.

**Glide `RequestManager`: ✅ [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md#facade).** One fluent entry point hides Engine, `ModelLoader` registry, `BitmapPool`, disk cache, `Target` and lifecycle wiring. *Participants:* Facade = `RequestManager`; Subsystems = `Engine`, `Registry`, `LruBitmapPool`, `DiskLruCacheWrapper`; Client = `View`/`Fragment`; Retriever = `RequestManagerRetriever`, which attaches the lifecycle observer.

**`ConnectivityManager.NetworkCallback`: ✅ [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer).** The app registers to receive push notifications of subject state changes and can deregister. *Participants:* Subject = `ConnectivityManager`; Observer = `NetworkCallback`; Events = `onAvailable`/`onCapabilitiesChanged`/`onLost`; Unsubscribe = `unregisterNetworkCallback`.

**OkHttp `EventListener`: 🟡 [Observer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#observer).** It receives a stream of lifecycle events — but it is created per `Call` by a factory rather than subscribing to a shared mutable subject, so there is no add/remove protocol. *Participants:* Subject = `Call`; Observer = `EventListener`; Creator = `EventListener.Factory`; Events = DNS/connect/TLS/headers/body/cache timings.

**`WorkRequest` + `Worker`: ✅ [Command](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#command).** A request object encapsulates an action plus its parameters and constraints, decoupling the issuer from the executor and allowing it to be queued and persisted. *Participants:* Command = `WorkRequest` (+ `Data`, `Constraints`, `BackoffPolicy`); Receiver = your `Worker`; Invoker = the WorkManager scheduler; Persistence = the internal Room database.

**`BackoffPolicy` / `CachePolicy` / `DiskCacheStrategy`: ✅ [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md#strategy).** Interchangeable, named policy objects selected at request-construction time. *Participants:* Context = WorkManager / `ImageRequest` / Glide `RequestBuilder`; Strategy = the enum/policy value; Effect = retry timing, cache read/write permission, what gets stored on disk.

**`BitmapFactory`: 🟡 Static factory — *not* the GoF Factory Method.** `decodeFile`/`decodeStream`/`decodeResource` are static creation functions. Factory Method requires a subclass to override a creation operation; `BitmapFactory` cannot be subclassed meaningfully. *Participants:* Creator = the static methods; Product = `Bitmap`; Configuration = `BitmapFactory.Options` (which *is* a parameter object, not a Builder).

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

For your second visit. Answer aloud before you read on.

1. **Why is OkHttp built as an interceptor chain rather than a set of callbacks?**

   HTTP's cross-cutting concerns are *ordered and interdependent*: auth must precede caching, gzip must follow the cache decision, retries must wrap everything. Chain of Responsibility gives every participant — including OkHttp's own `RetryAndFollowUp`, `Bridge`, `Cache`, `Connect` and `CallServer` — the same three powers: rewrite, short-circuit, delegate. Callbacks cannot express "run before redirects" versus "run per redirect", which is exactly the distinction between application and network interceptors. The cost is that ordering carries semantics that the type system cannot enforce.

2. **Why does Retrofit use a dynamic proxy instead of generating code?**

   It needs zero build configuration and no generated source per endpoint, so adding a method to an interface is the entire change. Annotations are parsed once per `Method` into a cached `ServiceMethod`, so steady-state cost is a `ConcurrentHashMap` lookup. The trade-offs are that malformed annotations fail at first invocation rather than at compile time (mitigate with `validateEagerly` in debug), that R8 must preserve generic signatures, and that dynamic proxies do not exist on Kotlin/Native — which is precisely why Ktor exists for KMP.

3. **Why did Android stop trusting user-installed CAs at API 24, and what did that break?**

   It closed a real attack: any app or user could install a CA and silently MITM every app on the device. Post-Nougat, apps trust only the system store unless they opt in. What it broke was every developer's Charles/Proxyman setup, which is why `<debug-overrides>` exists and applies *only* to debuggable builds — the security property cannot be shipped away by accident.

4. **Why is `explicitNulls = true` the kotlinx.serialization default when it surprises everyone?**

   Because the default preserves information: it distinguishes "the server sent `null`" from "the server omitted the key", and refuses to guess. Setting it to `false` collapses those into one, which is convenient and lossy. The library chose the strict default so that opting into lossiness is a visible decision, in the same spirit as `ignoreUnknownKeys = false`.

5. **Diagnose: 20 image requests fire on scroll; the network is fast but images arrive slowly and in batches.**

   Check `Dispatcher.queuedCallsCount()`. The defaults are `maxRequests = 64` and `maxRequestsPerHost = 5`, so 20 images from one CDN run five at a time regardless of bandwidth. Also confirm images and API traffic are not sharing a client (and therefore the per-host budget). Fix: derive an image-specific client with `newBuilder().dispatcher(...)` and a measured per-host limit, and verify the CDN is HTTP/2. No OkHttp timeout covers the queue, so use `withTimeout` if the total wait must be limited. Do not raise the limit before checking the server's own concurrency budget.

6. **Diagnose: users are randomly logged out during normal use; you cannot reproduce it.**

   Concurrent-401 refresh stampede. Several requests hold the same expired token, all get `401` simultaneously, and each triggers a refresh. With refresh-token rotation the second refresh presents a token the first just invalidated, the server returns `invalid_grant`, and the client treats that as session death. Fix: a `Mutex` around refresh **plus** a check inside the lock comparing the token the failed request sent (`response.request.header("Authorization")`) with the currently stored token — if they differ, someone already refreshed, so reuse theirs. Break loops by counting the 401s in the `priorResponse` chain, do not repeat a request after the user has switched accounts, and distinguish `invalid_grant` from transient 5xx. Give the refresh client its own `Dispatcher`: with five waiting calls on the same host, a refresh through the shared one never starts. Regression test: six concurrent 401s must all succeed with exactly one refresh call in `MockWebServer`.

7. **Diagnose: a release build returns objects with all-null fields; debug works perfectly.**

   R8 renamed the model fields, and a reflection-based converter such as Gson uses field names as the wire contract. Either keep the DTOs, annotate every field with `@SerializedName`/`@Json(name=)`, or — the real fix — move to a codegen or compiler-plugin serializer whose adapters are statically referenced. The process lesson is that networking and parsing tests must run against a **minified release** build; a green debug suite proves nothing here.

8. **Diagnose: an app in a hotel shows "connected" but every request fails with a parse error.**

   Captive portal. For plain `http` it answers every request with its HTML login page and status 200, so a JSON parser fails. For `https` it has no valid certificate for your host, so you see TLS errors or timeouts instead; a parse error over `https` points to your own server or proxy. `isConnected` and `NET_CAPABILITY_INTERNET` are both true — `NET_CAPABILITY_INTERNET` is only the network's *claim*. Branch on `NET_CAPABILITY_VALIDATED`, which reflects the system's actual connectivity probe, and surface "sign in to this network" rather than "check your connection". Every request still needs error handling because validation can be revoked mid-call.

9. **Diagnose: a photo grid OOMs on a 3 GB device but is fine on your test phone.**

   The images are being decoded at source resolution. Do the arithmetic: 4000 × 3000 × 4 bytes = 48 MB per image, and a memory cache of twenty is 960 MB. Confirm with the Memory Profiler's *Graphics*/*Native* categories and a heap dump showing bitmap dimensions far larger than any view. Common causes: `rememberAsyncImagePainter` without a size (Coil 3 defaults to `Size.ORIGINAL`), a Glide `Target` with no `override()`, or `Modifier.size()` mistaken for a decode constraint. Fix by sizing the request, using `AsyncImage`, and reducing the memory-cache percentage.

10. **Diagnose: WorkManager retries created duplicate server-side objects.**

   The retry policy worked; the operation was not idempotent. A network failure after the server commits but before the response reaches the client is indistinguishable from a failure before commit. Fix with a client-generated idempotency key persisted **with the pending operation** before the first attempt, so a retry after process death sends the same key. Generating the key inside the worker is the bug, because each execution generates a new one. Without server-side dedupe support, automatic retry of a side-effecting `POST` is simply unsafe.

11. **Why is certificate pinning a judgement call rather than a best practice?**

   It narrows trust from ~100 CAs to keys you control, which genuinely defeats CA compromise and corporate MITM. But the failure mode is total: an unrotated pin means every installed client loses connectivity until they update, and they may need the app to do so. It also transfers a permanent operational obligation (pin inventory, rotation calendar, backup pins, staged rollout, monitoring, kill switch) onto the app team, is trivially bypassed on a rooted device, and breaks enterprise proxies. For most consumer apps, normal TLS, no user-CA trust, and Certificate Transparency (opt-in on Android 16, the default when targeting 17, and monitored on the server side) deliver most of the benefit at none of the outage risk.

12. **Why does Gson violate Kotlin's type system, and why doesn't the compiler catch it?**

   When a class has no usable no-arg constructor Gson falls back to `Unsafe.allocateInstance`, producing an instance with every field zeroed, then assigns fields reflectively. The constructor never runs, so default parameter values never apply and non-null invariants are never checked; an absent or `null` JSON field leaves a non-null Kotlin property holding `null`. The compiler cannot warn, because the declared type says non-null, so it emits no null check on reads — and the NPE surfaces wherever the value is finally used, often in a Composable several layers away. Moshi's generated adapters and kotlinx.serialization both call the real constructor, which is the whole difference.

13. **When is Ktor Client the right choice over Retrofit on Android, honestly?**

   When you have, or will have, a Kotlin Multiplatform module: Retrofit's dynamic proxies cannot exist in `commonMain`. For an Android-only app, Ktor is larger on Android (its OkHttp engine includes OkHttp anyway), has no limit for a whole request until you install `HttpTimeout`, does not throw on non-2xx unless you enable `expectSuccess`, and gives up the annotated-interface contract unless you adopt the `Resources` plugin. "More modern" is not a reason; portability is.

14. **Why should offline live in a database rather than the HTTP cache?**

   The HTTP cache is URL-keyed, opaque, unqueryable, unobservable, unencrypted, evicted by LRU you do not control, and stored in a directory the system can reclaim. You cannot ask it "the 20 most recent unread items", cannot update one field, and cannot expose a `Flow` the UI reacts to. A database gives an SSoT with queries, partial updates, reactive observation and explicit merge semantics. Keep the HTTP cache for what it is genuinely good at: eliminating redundant bytes on the wire.

15. **Why does OkHttp separate `connectTimeout`/`readTimeout` from `callTimeout`, and which do you set?**

   The per-phase timeouts map faithfully onto socket semantics — `readTimeout` bounds a single read and resets on every byte — which is the honest transport-level primitive. But users experience *calls*, and a trickling body or four redirects satisfy every per-phase timeout while taking a minute. `callTimeout` limits DNS, connecting, redirects, retries and the body together. It starts when the call leaves the dispatcher's queue, so for the user's total wait add `withTimeout`. It defaults to 0 (disabled) so it never retroactively broke long-poll and large-upload apps. Set all four, and derive a separate client via `newBuilder()` for streaming endpoints.

---

## ✅ Best practices checklist

**Client construction**

- 🔴 Exactly **one** `OkHttpClient` per process. Derive variants with `newBuilder()` so they share the dispatcher, connection pool and cache.
- 🔴 Never point two `Cache` instances at the same directory.
- 🔴 Set `callTimeout`. It is off by default, and the other timeouts do not limit the whole call. None of them counts time in the dispatcher's queue.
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
- 🔴 Break 401 loops by counting the 401s in the `priorResponse` chain, and never repeat a request under another account.
- 🔴 Route the refresh call through a derived client with **no** authenticator, no auth interceptor and its **own `Dispatcher`**.
- 🔴 Attach a token only to requests for your own scheme, host and port. OkHttp removes `Authorization` when it is redirected elsewhere, but not a secret in any other header.
- 🔴 At logout, clear the HTTP cache and the image caches as well as the tokens.
- 🟠 Distinguish `invalid_grant` (log out) from a transient 5xx during refresh (throw an `IOException`, keep the session).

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
- 🔴 Write the concurrency regression test: six simultaneous 401s must all succeed with exactly **one** refresh request.
- 🟠 Capture `EventListener` timings (DNS, connect, TLS, TTFB, total) and failure counts by exception class in production.
- 🟠 Keep a golden captured payload per endpoint in test resources and assert it still decodes; this is how you detect server drift.

---

## Where you are now

When someone says "it doesn't load", you can now ask the useful question: was there no answer, a refusal, an answer nobody could read, or a wait in a queue? You know which setting or library is responsible for each, and which requests may be repeated.

Come back to *Authentication & token refresh* when you build a login, to *TLS & pinning* when someone asks for pinning, and to the last part when an older app brings you Gson or Glide.

One promise is still open: "upload this even if the user closes the app". Chapter 13 keeps it. It explains threads and queues inside the app, and the system's rules for work that runs when nobody is looking.

**Previous:** [← 11 · Data & Persistence](11-data-and-persistence.md) · **Index:** [README](README.md) · **Next:** [13 · Concurrency, Background Work & Platform Limits →](13-concurrency-and-background-work.md)
