# 29 · NDK, JNI, Native C++ & 16 KB Memory Pages

> Beginners often reach for C++ assuming native code is **"automatically faster than Kotlin."** Crossing JNI is actually **stepping outside ART's managed, garbage-collected safety net into raw virtual memory**: every heap compaction pause, indirect reference slot, thread attachment, R8 keep rule, CPU ABI, and kernel MMU page boundary (`4 KB` vs `16 KB`) stops being handled for you and becomes *your* explicit runtime contract. Understand that contract once, and both `UnsatisfiedLinkError: dlopen failed: "...libfoo.so" program alignment (4096) cannot be smaller than system page size (16384)` and `SIGSEGV (SEGV_MAPERR) fault addr 0x0` turn from black-box terror into mechanical, five-minute fixes.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[When native wins](#when-native-code-wins-and-when-jni-makes-it-slower) ·
[JNI internals & 5 traps](#jni-internals-javavm-jnienv-references-threads--r8) ·
[16 KB memory pages](#16-kb-memory-page-architecture--migration) ·
[Build pipeline & Rust](#native-build-pipeline-cmake-prefab-abi-splits--rust) ·
[Tombstones & sanitizers](#tombstones-posix-signals-hwasan--gwp-asan) ·
[Design patterns](#-design-patterns-in-play) ·
[Senior questions](#-senior-level-questions) ·
[Best practices](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Picture an Android app process as a **Managed Resort Island (`ART` / Kotlin)** connected by a **Customs Bridge (`JNI`)** to an industrial **Mainland Factory (`C++` / `Rust` native `.so` libraries)**:
> - **On the Resort Island (`ART`)**, housekeeping (**moving garbage collection**) silently rearranges and compacts guest luggage while the resort is open so memory never fragments. Guests never hold raw physical shelf coordinates; ART updates references behind the scenes.
> - **At the Customs Bridge (`JNI`)**, mainland factory workers are **forbidden** from holding raw resort shelf addresses—because housekeeping might move that suitcase mid-shift! Instead, customs hands the worker a numbered paper claim ticket (**opaque `jobject` Local Reference**). Every ticket sits on a small clipboard tied to **that single worker's belt (`JNIEnv*`)** and expires the moment the worker walks back across the bridge, unless upgraded at the central customs office (`JavaVM*`) to a laminated **VIP pass (`NewGlobalRef`)**.
> - **Inside the Mainland Factory (`C++` / `Rust`)**, there is no housekeeping and no safety net: workers drive forklifts (**SIMD / NEON hardware instructions**) directly over raw concrete warehouse floors (`malloc`, `mmap`, `DirectByteBuffer`). Drop a crate onto unmapped floor (`0x0`) and the building's circuit breaker (**Linux kernel MMU → `SIGSEGV` tombstone**) cuts power to the entire island and mainland instantly—Kotlin `try / catch` on the island never gets a vote.
> - **The 4 KB → 16 KB Shipping Pallet Upgrade:** Starting with modern ARM64 flagships and enforced by Google Play for apps and updates targeting **Android 15+ (`targetSdk 35+`)** starting November 1, 2025 (with extensions to May 31, 2026—and therefore inherited by all `targetSdk 36+` submissions), the harbor upgraded its standard floor grid from **`4 KB` pallets (`4,096` bytes)** to **`16 KB` pallets (`16,384` bytes)** so the harbor master's quick-lookup clipboard (**CPU TLB**) covers **4× more warehouse floor** with the same number of entries. Any `.so` factory blueprint poured with `4 KB` wall dividers (`align 2**12`, i.e., `2^12 = 4,096` bytes instead of `align 2**14 = 16,384` bytes) puts read-only machine code and writable data onto the *same* `16 KB` pallet—so the harbor inspector (`dlopen`) refuses to unload the ship at launch.

If you are opening this chapter to solve a concrete problem right now, start with this 5-row compass:

| Symptom or goal | Section | One rule to remember |
|---|---|---|
| **"My C++ JNI loop is slower than pure Kotlin!"** | [When native wins](#when-native-code-wins-and-when-jni-makes-it-slower) | Never cross JNI per item or copy `ByteArray` per frame; batch coarse work over a zero-copy `DirectByteBuffer`. |
| **`JNI DETECTED ERROR IN APPLICATION` or `ClassNotFoundException` on a C++ thread** | [JNI internals & 5 traps](#jni-internals-javavm-jnienv-references-threads--r8) | Never share `JNIEnv*` across threads; cache `JavaVM*` + `NewGlobalRef(jclass)` inside `JNI_OnLoad` and guard `ExceptionCheck()`. |
| **Google Play blocks release or `dlopen` fails with `program alignment (4096) < (16384)`** | [16 KB memory pages](#16-kb-memory-page-architecture--migration) | Use **AGP 8.5.1+** + **NDK r28+** (or `-Wl,-z,max-page-size=16384`), verify `LOAD align 2**14` on every AAR, and replace hardcoded `4096` with `sysconf(_SC_PAGESIZE)`. |
| **Production crashes show raw hex offsets (`pc 0001a4c8`) instead of C++ file & line** | [Build pipeline & Rust](#native-build-pipeline-cmake-prefab-abi-splits--rust) | Set `ndk.debugSymbolLevel = "FULL"` on `release` App Bundles and consider **Rust (`UniFFI` / `jni-rs`)** to eliminate C++ memory bugs at compile time. |
| **Crashlytics fills with `SIGSEGV (SEGV_MAPERR) fault addr 0x0000000000000018`** | [Tombstones & sanitizers](#tombstones-posix-signals-hwasan--gwp-asan) | `0x18` is a `nullptr` struct base plus a `24`-byte field offset; catch heap corruption deterministically in QA with **HWASan** and in production with **GWP-ASan**. |

Four hardware and OS forcing constraints govern every design decision in this chapter:

| Forcing constraint | Mechanism it forced in Android |
|---|---|
| **ART compacts live heap objects concurrently (`CC` / `CMC` GC)** | `jobject` is an indirect table handle, never a raw C++ pointer; across standard JNI calls, threads transition from `kRunnable` (holding ART's shared **mutator lock** to access managed objects) to `kNative` (releasing that lock so GC never stalls on C++). |
| **JNI dispatch must avoid global locks on hot paths** | `JNIEnv*` is strictly thread-local (`art::JNIEnvExt`), storing that single thread's local reference stack and pending exception slot without mutex contention. |
| **CPU TLB hardware caches only ~1,000–2,000 page translations** | Moving ARM64 kernels from `4 KB` to `16 KB` pages quadruples TLB reach, forcing ELF `PT_LOAD` segments and uncompressed APK `.so` offsets onto `16,384`-byte boundaries. |
| **A corrupted C++ stack/heap cannot safely write its own crash dump** | Unhandled native faults (`SIGSEGV`, `SIGABRT`) trap via Bionic's signal handler to an out-of-process `crash_dump64` helper via `ptrace` to record a tombstone. |

```mermaid
flowchart LR
    KT["Kotlin Caller (ART kRunnable)"]
    JNI["JNI Bridge (JNIEnv* Thread-Local)"]
    IRT["Indirect Ref Tables (Local / Global)"]
    CPP["Native C++ / Rust (.so Machine Code)"]
    DBB["Off-Heap DirectByteBuffer (Zero-Copy)"]
    ELF["ELF PT_LOAD Segments (16 KB Aligned)"]
    MMU["Linux Kernel MMU & CPU TLB (16 KB Pages)"]
    TMB["debuggerd / crash_dump64 Tombstone"]

    KT -->|"external fun"| JNI
    JNI -->|"decodes jobject"| IRT
    JNI -->|"kNative transition"| CPP
    KT -.->|"shared raw address"| DBB
    CPP -.->|"SIMD / NEON read-write"| DBB
    ELF -->|"mmap() via linker64"| MMU
    CPP -->|"runs on"| MMU
    MMU -->|"SIGSEGV / SIGABRT"| TMB
```

---

## Precise definitions

Native Android engineering mixes vocabulary from four separate worlds—the **JVM/ART specification**, **C/C++ toolchains**, **ELF binary linking**, and the **Linux kernel MMU**. Confusing any pair below is the direct cause of production crashes:

| Term | Plain-English meaning | Senior distinction / Why it matters |
|---|---|---|
| **NDK vs JNI** | **NDK (Native Development Kit)** is the toolchain and platform C/C++ library bundle (Clang/LLD compiler, CMake integration, `liblog`, `AAudio`, Vulkan headers). **JNI (Java Native Interface)** is the binary calling convention connecting managed Kotlin/Java bytecode to native machine code. | You can write pure JNI glue without touching NDK media/graphics APIs, and you can build native libraries in **Rust** (`cargo-ndk`) that speak JNI without writing C++. |
| **`JavaVM*` vs `JNIEnv*`** | **`JavaVM*`** represents the **entire ART runtime instance** inside your Linux process (one per app process, safe to cache globally and share across all threads). **`JNIEnv*`** is a **thread-local context pointer** tied to one specific OS thread. | Caching `JNIEnv*` in a C++ global or passing it into `std::thread` is instant Undefined Behavior (`SIGABRT` under CheckJNI, `SIGSEGV` in release). Always cache `JavaVM*` and obtain `JNIEnv*` per thread via `GetEnv` / `AttachCurrentThread`. |
| **Opaque `jobject` Handle vs Raw Heap Pointer** | A `jobject` (`jstring`, `jbyteArray`, `jclass`) is **not** the memory address of the Kotlin object. It is an encoded **serial-number handle** into an ART `IndirectReferenceTable`. | Because ART uses moving garbage collectors (`Concurrent Copying` and Android 16+ `Generational Concurrent Mark-Compact`), the underlying object can move in RAM while your C++ function executes; ART updates the table entry behind the handle so the handle stays valid. |
| **ART Thread States (`kRunnable` vs `kNative`) & Mutator Lock** | The **mutator lock** is ART's reader-writer coordination lock over the managed heap. A thread in **`kRunnable`** holds shared access to read/mutate Kotlin objects directly; switching to **`kNative`** releases that lock while C++/Rust runs. | Releasing the mutator lock in `kNative` lets GC pause and compact managed threads concurrently without waiting for slow C++ code—at the rule that `kNative` code **cannot** touch raw heap pointers and briefly re-enters `kRunnable` inside `JNIEnv` calls. |
| **Local Ref vs Global Ref vs Weak Global Ref** | **Local Ref:** automatic temporary handle scoped to the current JNI call frame on *one* thread. **Global Ref (`NewGlobalRef`):** thread-independent strong root that pins object liveness across calls until `DeleteGlobalRef`. **Weak Global Ref (`NewWeakGlobalRef`):** cross-thread handle that allows GC collection. | Forgetting `DeleteLocalRef` inside a C++ loop silently pins every loop object in ART's heap until JNI return or `DetachCurrentThread` (`OutOfMemoryError` on `API 26+`; `512`-slot overflow `SIGABRT` on `API < 26`); forgetting `DeleteGlobalRef` leaks forever; dereferencing a `jweak` without `NewLocalRef` races with GC. |
| **ABI (`arm64-v8a`, `armeabi-v7a`, `x86_64`)** | **Application Binary Interface**: the exact binary contract specifying CPU instruction set, register width, endianness, SIMD extensions, and C++ struct/calling layout. | **`arm64-v8a`** powers modern 64-bit ARM phones (AArch64 + mandatory NEON SIMD); **`x86_64`** powers Intel/AMD emulators and Chromebooks; **`armeabi-v7a`** is legacy 32-bit ARM. An `.so` compiled for one ABI cannot load into a process running another. |
| **ELF Shared Library (`.so`) & `PT_LOAD` Segments** | **ELF (Executable and Linkable Format)** is Android's native binary format for `.so` libraries. **`PT_LOAD` segments** are contiguous slices of the `.so` file (`R-X` machine code vs `RW-` mutable globals) mapped into virtual RAM by Bionic's dynamic linker (`linker64`) via `mmap()`. | The linker maps whole segments on hardware page boundaries to enforce **`W^X`** (*Write XOR Execute*: a memory page can be writable or executable, never both). If `PT_LOAD` alignment (`p_align`) is `4,096` (`2**12`) instead of `16,384` (`2**14`), a `16 KB` kernel cannot isolate `R-X` code from `RW-` data on separate pages and aborts `dlopen()`. |
| **Virtual Memory Page (`4 KB` vs `16 KB`) & TLB** | A **page** is the smallest fixed-size block (`4,096` B vs `16,384` B) the CPU's MMU translates from virtual to physical RAM. The **TLB (Translation Lookaside Buffer)** is tiny on-core silicon caching recent `virtual page → physical frame` translations. | Quadrupling page size from `4 KB` to `16 KB` lets each TLB slot cover **4× more memory**, cutting TLB miss stalls during cold start, Compose rendering, camera pipelines, and ML inference—at the cost of slightly higher padding per mapping. |
| **Tombstone & POSIX Signals (`SIGSEGV`, `SIGABRT`, `SIGBUS`)** | Synchronous/process-fatal OS signals delivered by the kernel or `libc` when native invariants break, captured by Android's `debuggerd` / `crash_dump` into a structured **tombstone** file (`/data/tombstones/` and `ApplicationExitInfo`). | **`SIGSEGV`**: invalid virtual address or page permission violation (`0x0` null pointer, use-after-unmap). **`SIGABRT`**: deliberate self-termination (`abort()`, CheckJNI violation, Scudo heap corruption). **`SIGBUS`**: unaligned hardware access or truncated `mmap` file read. |
| **CMake vs `ndk-build` vs Prefab** | **CMake** is the standard cross-platform native build generator wired into AGP (`externalNativeBuild`). **`ndk-build`** (`Android.mk`) is the legacy Make wrapper. **Prefab** is Google's protocol for distributing prebuilt C/C++ headers and `.so` binaries inside Maven `.aar` dependencies. | Prefer **CMake + Prefab** (`find_package(oboe REQUIRED CONFIG)`) for all modern C++ modules so native libraries resolve cleanly from Gradle version catalogs without vendoring `.so` files into Git. |
| **Sanitizers (`HWASan`, `ASan`, `GWP-ASan`)** | Compiler and allocator instrumentation tools that turn silent C/C++ memory corruption (buffer overflows, use-after-free, double-free) into immediate, attributable crash reports. | **HWASan** uses ARM64 Top-Byte-Ignore hardware pointer tags in debug/QA (~15–35% RAM cost); **ASan** uses shadow memory on standard devices (~2–3× RAM); **GWP-ASan** samples allocations onto hardware guard pages **in production** with near-zero overhead. |

> 🧠 **Reframe:** Kotlin gives you *implicit* invariants enforced by ART's compiler and garbage collector; JNI hands you *explicit* tokens (`JNIEnv*`, `jobject`, `DirectByteBuffer`, `16 KB` page-aligned mappings) whose lifetimes, threads, and alignments you enforce yourself.

---

## When Native Code Wins (and When JNI Makes It Slower)

🟢 **Do this:** cross the JNI boundary with **coarse-grained batches** over a zero-copy `DirectByteBuffer`, and keep chatty business logic, UI state, and string/JSON plumbing in Kotlin.

### 1 · In one line
Native C++/Rust beats Kotlin only when **compute saved inside native code exceeds the round-trip JNI transition and memory-marshalling tax**—making SIMD/NEON DSP, real-time audio (`AAudio`/`Oboe`), cryptography, ML tensors, and shared cross-platform engines huge wins while making chatty per-element JNI calls dramatically slower than ART AOT/JIT Kotlin.

### 2 · 🌍 Real-world analogy & the problem it solves
> 🌍 **Real-world analogy:** Sending work across JNI is like **driving a freight truck through an international border checkpoint (`kRunnable → kNative`) to reach a specialized robotic assembly plant (`SIMD/NEON C++`)**. If you load **one entire shipping container (`DirectByteBuffer` of 65,536 floats)** onto the flatbed and process the whole batch in one trip, the robotic plant finishes in microseconds and crushes manual assembly. If you drive across customs **65,536 separate times carrying a single screw in your pocket (`external fun processSample(x: Float)`)**, you spend 99% of your day showing your passport to the border guard while ART's local workshop (`JIT/AOT Kotlin`) already finished the job.

| Naive assumption / approach | What it actually costs in production |
|---|---|
| **Calling a tiny `external fun` inside a tight Kotlin `for` loop** | Pays `kRunnable ↔ kNative` state transitions, stack frame saves, and preventions of ART compiler inlining **every iteration**—turning a 0.2 ms inlined Kotlin loop into a multi-millisecond stall. |
| **Passing `ByteArray` / `FloatArray` via `GetByteArrayElements` on every camera/audio frame** | Unless pinned, ART allocates a temporary C++ buffer, copies `N` bytes in (`memcpy`), and copies `N` bytes back on `ReleaseByteArrayElements`—doubling memory bandwidth and churning GC pressure on `4K` frames (`~8.3 MB` per RGBA frame!). |
| **Converting `String` ↔ `const char*` via `GetStringUTFChars` for JSON/text parsing** | UTF-16 / Modified-UTF-8 transcoding plus null-terminated allocation overhead wipes out C++ parsing speedups compared to modern zero-copy Kotlin serializers (`kotlinx.serialization` / Okio `BufferedSource`). |

### 3 · Why it was designed this way
- **The forcing constraint:** ART runs a **concurrent moving garbage collector** (`Concurrent Copying` / `CMC`). If C++ code held the ART mutator lock while executing a 20 ms video encode or blocking on a socket, **every managed thread in the app (including the UI thread) would freeze** waiting for your C++ thread to reach a GC safepoint!
- **The invariant:** **Managed heap objects may only be read or mutated directly while holding the shared ART mutator lock (`kRunnable`); any thread executing arbitrary native code (`kNative`) must release the mutator lock and touch managed objects exclusively through indirect reference handles (`jobject`) or off-heap memory.**
- **Why batching + `DirectByteBuffer` makes the shortcut legal:** `ByteBuffer.allocateDirect(bytes)` allocates raw memory via native `malloc`/`mmap` *outside* ART's moving heap. Because the GC never relocates that buffer, C++ can read and write `env->GetDirectBufferAddress(buffer)` at full ARM64 NEON vector speed (`4 × float32` per 128-bit register per cycle) while staying safely in `kNative` with zero heap copies and zero GC interference.

### 4 · 🏗️ How it works internally

```mermaid
flowchart TB
    CALL["Kotlin calls external fun"]
    MODE{"JNI Annotation?"}
    STD["Standard JNI: Save frame + kRunnable -> kNative"]
    FAST["@FastNative: Keep kRunnable (holds mutator lock!)"]
    CRIT["@CriticalNative: Static + primitives only, no JNIEnv*"]
    DATA{"Payload Transfer Strategy?"}
    COPY["GetByteArrayElements: Pin or Heap Copy + Release"]
    REG["GetByteArrayRegion: Bounded copy into C++ stack/buf"]
    ZERO["GetDirectBufferAddress: Raw off-heap pointer (Zero-Copy)"]

    CALL --> MODE
    MODE -->|"default"| STD
    MODE -->|"short non-blocking"| FAST
    MODE -->|"leaf primitive math"| CRIT
    STD --> DATA
    DATA -->|"managed array"| COPY
    DATA -->|"small slice < 4 KB"| REG
    DATA -->|"high-throughput media/ML"| ZERO
```

Compare the three JNI invocation tiers and four buffer-transfer mechanisms side by side:

| Invocation / Transfer Mechanism | ART Thread Transition | GC Impact | Ideal Workload |
|---|---|---|---|
| **Standard `external fun`** | `kRunnable → kNative` on entry; `kNative → kRunnable` on exit and inside each `env->*` call | Releases mutator lock; GC runs freely in parallel | Any native work `> 5 µs`, syscalls, I/O, audio/video/ML batches |
| **`@FastNative`** (`dalvik.annotation.optimization.FastNative`) | Stays `kRunnable` (skips mutator lock release/acquire!) | **Blocks GC checkpoints** until C++ returns! | Tiny (`< 1–2 µs`), deterministic, non-blocking methods that call `JNIEnv` helpers |
| **`@CriticalNative`** (`dalvik.annotation.optimization.CriticalNative`) | Stays `kRunnable`, omits `JNIEnv*` and `jclass` parameters completely | **Blocks GC checkpoints**; cannot touch any Java objects or throw exceptions | Ultra-hot `@JvmStatic` leaf functions taking/returning **only primitives** (requires explicit `RegisterNatives` on `API 26–30`; public SDK API in `API 34`) |
| **`GetByteArrayRegion` / `SetByteArrayRegion`** | 1 JNI call into `JNIEnv` | Brief `ScopedObjectAccess` read/write; zero pinning | Small payloads (`<= ~4 KB`) like AES keys, UUIDs, packet headers |
| **`GetPrimitiveArrayCritical`** | Enters GC critical section | **Disables moving GC** while held; **no other JNI calls AND no blocking operations (locks, I/O, sleep)** before `ReleasePrimitiveArrayCritical`! | Brief synchronous blitz when caller API hands you a `ByteArray` you do not own |
| **`ByteBuffer.allocateDirect` + `GetDirectBufferAddress`** | 1 pointer lookup (cacheable in C++ native peer!) | **Zero GC impact**, **zero copies** | Audio DSP (`AAudio`), CameraX planes, Vulkan/GL uploads, LiteRT tensors, WebRTC frames |

### 5 · 💻 Example & 🔍 Step-by-Step Dry-Run Trace

```kotlin
// fragment
// 🔴 Naive / Slow: 48,000 JNI boundary crossings per second + ByteArray heap copy per buffer!
class SlowAudioGainProcessor {
    external fun applyGainSingleSample(sample: Float, gainLinear: Float): Float
    external fun applyGainCopiedArray(pcmBytes: ByteArray, gainLinear: Float)

    fun processOneSecondMono48kHz(samples: FloatArray, gainLinear: Float) {
        // 48,000 kRunnable <-> kNative transitions + ZERO compiler inlining!
        for (sampleIndex in samples.indices) {
            samples[sampleIndex] = applyGainSingleSample(samples[sampleIndex], gainLinear)
        }
    }
}
```

```kotlin
// 🟢 Production-Safe: Coarse-grained batch over native-order DirectByteBuffer + @CriticalNative helper
// In proguard-rules.pro, also ensure: -keepattributes RuntimeInvisibleAnnotations,RuntimeVisibleAnnotations
package com.example.nativeaudio

import androidx.annotation.Keep
import dalvik.annotation.optimization.CriticalNative
import java.io.Closeable
import java.nio.ByteBuffer
import java.nio.ByteOrder
import java.nio.FloatBuffer

@Keep // Preserves class & native method names for explicit RegisterNatives lookup in JNI_OnLoad
class ZeroCopyAudioDsp(val maxFramesPerBurst: Int) : Closeable {

    // CRITICAL: ByteBuffer defaults to BIG_ENDIAN! Always set nativeOrder() (LITTLE_ENDIAN on ARM64/x86_64)
    // before viewing as FloatBuffer, otherwise C++ float* reads byte-swapped garbage!
    private val directPcmBytes: ByteBuffer = ByteBuffer
        .allocateDirect(maxFramesPerBurst * Float.SIZE_BYTES)
        .order(ByteOrder.nativeOrder())

    val pcmFloatView: FloatBuffer = directPcmBytes.asFloatBuffer()

    private var nativeHandle: Long = nativeCreateEngine(directPcmBytes, maxFramesPerBurst)

    fun processBurst(frameCount: Int, gainDecibels: Float) {
        check(nativeHandle != 0L) { "ZeroCopyAudioDsp already closed" }
        require(frameCount in 0..maxFramesPerBurst) { "Invalid frameCount=$frameCount" }
        val gainLinear = dbToLinearFast(gainDecibels)
        nativeProcessBurst(nativeHandle, frameCount, gainLinear)
    }

    override fun close() {
        val currentHandle = nativeHandle
        if (currentHandle != 0L) {
            nativeHandle = 0L
            nativeDestroyEngine(currentHandle)
        }
    }

    companion object {
        init {
            System.loadLibrary("audiodsp")
        }

        // Static, primitives-only, sub-microsecond math: legal @CriticalNative candidate.
        // Registered via RegisterNatives in JNI_OnLoad (strictly required on API 26-30!).
        @Keep
        @JvmStatic
        @CriticalNative
        external fun dbToLinearFast(decibels: Float): Float

        @Keep
        @JvmStatic
        private external fun nativeCreateEngine(directBuffer: ByteBuffer, capacityFrames: Int): Long

        @Keep
        @JvmStatic
        private external fun nativeProcessBurst(handle: Long, frameCount: Int, gainLinear: Float)

        @Keep
        @JvmStatic
        private external fun nativeDestroyEngine(handle: Long)
    }
}
```

Now look at the matching C++ implementation (`audiodsp_jni.cpp`) that registers all methods explicitly via `env->RegisterNatives` in `JNI_OnLoad` (mandatory for `@CriticalNative` on `API 26–30` and keeping `.dynsym` clean under `-fvisibility=hidden`), caches the off-heap address once, and vectorizes cleanly under Clang `-O3` on ARM64 NEON:

```cpp
#include <jni.h>
#include <cmath>
#include <cstddef>
#include <cstdint>
#include <iterator>

namespace {

struct AudioDspEngine {
    float* sharedPcmBase = nullptr;
    int32_t capacityFrames = 0;
};

// @CriticalNative: Notice NO JNIEnv* and NO jclass parameters!
// Standard amplitude dB formula: linearGain = 10^(dB / 20)
jfloat JNICALL dbToLinearFast(jfloat decibels) {
    return std::pow(10.0f, decibels / 20.0f);
}

jlong JNICALL nativeCreateEngine(
        JNIEnv* env,
        jclass /*clazz*/,
        jobject directBuffer,
        jint capacityFrames) {
    if (directBuffer == nullptr || capacityFrames <= 0) {
        return 0L;
    }
    void* rawAddress = env->GetDirectBufferAddress(directBuffer);
    jlong rawByteCapacity = env->GetDirectBufferCapacity(directBuffer);
    const jlong requiredBytes = static_cast<jlong>(capacityFrames) * static_cast<jlong>(sizeof(float));

    if (rawAddress == nullptr || rawByteCapacity < requiredBytes) {
        return 0L;
    }

    auto* engine = new AudioDspEngine{
        .sharedPcmBase = static_cast<float*>(rawAddress),
        .capacityFrames = static_cast<int32_t>(capacityFrames),
    };
    return reinterpret_cast<jlong>(engine);
}

void JNICALL nativeProcessBurst(
        JNIEnv* /*env*/,
        jclass /*clazz*/,
        jlong handle,
        jint frameCount,
        jfloat gainLinear) {
    auto* engine = reinterpret_cast<AudioDspEngine*>(handle);
    if (engine == nullptr || frameCount <= 0 || frameCount > engine->capacityFrames) {
        return;
    }

    float* __restrict samples = engine->sharedPcmBase;
    const int32_t totalFrames = static_cast<int32_t>(frameCount);

    // Clang auto-vectorizes this into ARM64 NEON fmul + fmaxnm/fminnm 128-bit 4-lane instructions
    for (int32_t sampleIndex = 0; sampleIndex < totalFrames; ++sampleIndex) {
        const float amplified = samples[sampleIndex] * gainLinear;
        samples[sampleIndex] = std::fmax(-1.0f, std::fmin(1.0f, amplified));
    }
}

void JNICALL nativeDestroyEngine(
        JNIEnv* /*env*/,
        jclass /*clazz*/,
        jlong handle) {
    auto* engine = reinterpret_cast<AudioDspEngine*>(handle);
    delete engine;
}

} // namespace

// Explicit RegisterNatives in JNI_OnLoad:
// 1. Strictly REQUIRED for @CriticalNative on Android 8.0-11 (API 26-30), where dynamic Java_... lookup fails!
// 2. Exports ONLY JNI_OnLoad in libaudiodsp.so when compiled with -fvisibility=hidden.
extern "C" JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM* vm, void* /*reserved*/) {
    JNIEnv* env = nullptr;
    if (vm->GetEnv(reinterpret_cast<void**>(&env), JNI_VERSION_1_6) != JNI_OK) {
        return JNI_ERR;
    }

    jclass dspClass = env->FindClass("com/example/nativeaudio/ZeroCopyAudioDsp");
    if (dspClass == nullptr) {
        return JNI_ERR;
    }

    const JNINativeMethod nativeMethods[] = {
        {"dbToLinearFast", "(F)F", reinterpret_cast<void*>(dbToLinearFast)},
        {"nativeCreateEngine", "(Ljava/nio/ByteBuffer;I)J", reinterpret_cast<void*>(nativeCreateEngine)},
        {"nativeProcessBurst", "(JIF)V", reinterpret_cast<void*>(nativeProcessBurst)},
        {"nativeDestroyEngine", "(J)V", reinterpret_cast<void*>(nativeDestroyEngine)},
    };

    const jint registerStatus = env->RegisterNatives(
        dspClass,
        nativeMethods,
        static_cast<jint>(std::size(nativeMethods))
    );
    env->DeleteLocalRef(dspClass);
    if (registerStatus != JNI_OK) {
        return JNI_ERR;
    }

    return JNI_VERSION_1_6;
}
```

#### 🔍 Step-by-Step Dry Run (`128`-frame `AAudio` burst at `48 kHz`, `2.67 ms` deadline)

| Step | Action | ART Thread State & Memory Copies | State Variables | Why this transition is valid & fast |
|---:|---|---|---|---|
| 0 | `System.loadLibrary("audiodsp")` → `JNI_OnLoad` + `ZeroCopyAudioDsp(128)` (`512` B) | `RegisterNatives` binds all `4` methods; off-heap `ByteBuffer` (`ByteOrder.LITTLE_ENDIAN`) | `capacityFrames = 128`, `nativeHandle != 0L` | `RegisterNatives` satisfies `API 26–30` `@CriticalNative` rules; `ZeroCopyAudioDsp` retains `directPcmBytes` so `Cleaner` cannot free `sharedPcmBase`. |
| 1 | Kotlin writes `128` floats into `pcmFloatView` | Pure off-heap writes via intrinsic `Memory.poke` | `samples[0] = 0.5f`, `frameCount = 128` | Native endianness matches C++ `float` IEEE-754 layout byte-for-byte. |
| 2 | `dbToLinearFast(6.0f)` (`@CriticalNative`) | Stays `kRunnable` (`0` frame pushes, `0` `JNIEnv*` lookup) | `gainLinear ≈ 1.995f` | Static primitive leaf method finishes in nanoseconds without stalling GC checkpoints. |
| 3 | `nativeProcessBurst(handle, 128, 1.995f)` | **1** `kRunnable → kNative` transition, **0** bytes copied | `samples[0]` clamped `0.5f * 1.995f = 0.9975f` | ARM64 NEON processes `4` floats per vector instruction (`32` loop steps for `128` samples) while ART GC stays unblocked. |
| 4 | `close()` clears `nativeHandle = 0L` & deletes `AudioDspEngine` | `nativeHandle = 0L` before `delete engine` | Heap freed cleanly | Prevents double-free or use-after-close on subsequent calls. |

### 6 · ⚠️ Caveats & gotchas
- **The `ByteOrder.BIG_ENDIAN` trap:** `ByteBuffer.allocateDirect(n)` always initializes in network **big-endian** byte order (`ByteOrder.BIG_ENDIAN`), whereas `arm64-v8a` and `x86_64` CPUs are **little-endian**. Forgetting `.order(ByteOrder.nativeOrder())` before `.asFloatBuffer()` or `getInt()` silently corrupts every multi-byte number shared with C++!
- **Retain the Kotlin `ByteBuffer` owner while C++ caches `GetDirectBufferAddress`:** If `directPcmBytes` becomes unreachable in Kotlin while `AudioDspEngine` still holds `sharedPcmBase`, Java's phantom-reference `Cleaner` frees the underlying native allocation—turning `sharedPcmBase` into a dangling use-after-free pointer! Conversely, `env->NewDirectByteBuffer(cppPtr, size)` wraps C++-owned memory and **never** frees `cppPtr` when GC collects the `ByteBuffer`.
- **Never block or loop long inside `@FastNative` or `@CriticalNative`:** Both annotations keep the calling thread in `kRunnable` holding the shared ART mutator lock. Sleeping, taking a contended mutex, or running a 5 ms loop inside `@FastNative` stalls ART's stop-the-world flip checkpoints and freezes the UI thread!
- **`@CriticalNative` API-level registration, `VerifyError` vs ABI shift, and R8 rules:**
  1. **Explicit `RegisterNatives` on `API 26–30`:** On Android 8.0–11 (`API 26–30`), dynamic JNI symbol lookup (`Java_...`) does **not** work for `@CriticalNative`—explicit registration via `env->RegisterNatives(...)` inside `JNI_OnLoad` is strictly required! Dynamic `Java_...` lookup works only on `API 31+`, `@CriticalNative` became a public CTS-tested SDK API in `API 34`, and on `API <= 25` the annotation is ignored completely (corrupting ABI registers!).
  2. **`VerifyError` in Kotlin vs silent register corruption in C++:** ART throws `java.lang.VerifyError` at class verification if `@CriticalNative` is placed on a non-`static` Kotlin method or a method accepting/returning any object reference (`String`, `ByteArray`, `ByteBuffer`). However, if the Kotlin declaration is legal (`@JvmStatic` + primitives only) while the C++ function mistakenly includes `JNIEnv*` and `jclass` parameters, ART cannot detect the C++ mismatch—every argument register silently shifts by two slots and reads garbage!
  3. **R8 annotation & symbol preservation:** Protect `RegisterNatives` classes/methods with `@Keep` and include `-keepattributes RuntimeInvisibleAnnotations,RuntimeVisibleAnnotations` in `proguard-rules.pro` so R8 does not strip `@CriticalNative` / `@FastNative` (`RetentionPolicy.CLASS`) annotations from DEX bytecode.

### 7 · 🧠 Misconceptions
- *"Rewriting a Kotlin ViewModel or JSON mapper in C++ makes the app faster."* ART compiles hot Kotlin methods via profile-guided AOT (`dex2oat` + Baseline Profiles) into native ARM64 machine code with escape analysis and aggressive method inlining—whereas JNI blocks inlining across the boundary and copies strings.
- *"`GetByteArrayElements` returns a direct pointer without copying."* In ART, `GetByteArrayElements` is allowed to copy (`isCopy == JNI_TRUE`) whenever the array resides in movable region space and cannot be cheaply pinned. Only `DirectByteBuffer` (or `AHardwareBuffer` / `SharedMemory`) guarantees zero-copy architecture-wide.
- *"`ReleaseByteArrayElements(arr, ptr, JNI_ABORT)` leaks memory."* False: mode `0` copies C++ edits back to Java *and* frees the C++ buffer; `JNI_COMMIT` copies back *without* freeing; `JNI_ABORT` **frees the C++ buffer immediately** while discarding write-back (ideal for read-only input arrays!).

### 8 · ✅❌ Pros & cons
| ✅ Pros of Native C++/Rust Modules | ❌ Costs & Operational Tax |
|---|---|
| Direct access to ARM64 NEON SIMD, Vulkan, `AAudio`, `AMediaCodec`, and custom allocators | Every crash bypasses `UncaughtExceptionHandler` and kills the entire process |
| True zero-GC deterministic latency for real-time audio (`< 5 ms` callbacks) and game loops | Multi-ABI builds (`arm64-v8a`, `x86_64`), symbol uploads, and `16 KB` page alignment |
| Share battle-tested C/C++/Rust libraries (`libwebp`, `BoringSSL`, `SQLite`, `WebRTC`, `LiteRT`) across Android, iOS, and desktop | Steep debugging complexity across two runtimes, two debuggers (Java + LLDB), and two heaps |

### 9 · 🎯 When to use / avoid
| Use Native Code (`C++` / `Rust`) | Keep in Managed `Kotlin` (ART AOT + Baseline Profiles) |
|---|---|
| Real-time glitch-free audio (`Oboe` / `AAudio` callbacks where any GC pause drops frames) | UI state, Compose layout/rendering orchestration, navigation, and CRUD repositories |
| Heavy pixel/signal/tensor math (`CameraX` YUV processing, custom codecs, DSP, ML inference) | REST/GraphQL networking, JSON/Protobuf UI mapping, and string manipulation |
| Audited cross-platform engines (Signal protocol crypto, Rust sync cores, SQLite extensions, physics) | Rewriting ordinary loops "for speed" before profiling with Macrobenchmark / Perfetto 🔴 |

### 10 · 🔍 How to observe it
- **Android Studio CPU Profiler (System Trace / Callstack Sample):** Select **"Sample C/C++ Functions"** (`simpleperf`) to inspect unified flamegraphs showing exact time spent inside `libart.so` (`CheckJNI` / `GetByteArrayElements` / `ScopedObjectAccess`) versus your `.so` functions.
- **CheckJNI copy warnings in `logcat`:** In debuggable builds, watch `adb logcat -s art` for frequent pinning or CheckJNI overhead diagnostics.
- **`androidx.benchmark` Microbenchmark:** Benchmark a pure-Kotlin implementation against a JNI wrapper on a real unplugged `arm64-v8a` device before committing to native code—JNI transitions routinely cost ~15–60 ns even for trivial calls, and microseconds once array copies enter the picture.

### 11 · 📚 References
- [JNI tips — Android NDK Official Guide](https://developer.android.com/training/articles/perf-jni) — canonical reference on marshalling costs, array regions, and `DirectByteBuffer`.
- [`CriticalNative` & `FastNative` API Reference](https://developer.android.com/reference/dalvik/annotation/optimization/CriticalNative) — official constraints for fast JNI annotations.
- [14 · Performance & Memory](14-performance-and-memory.md) · [19 · Android Platform Internals](19-platform-internals.md#art-memory--garbage-collection)

---

## JNI Internals: JavaVM, JNIEnv, References, Threads & R8

🟢 **Do this:** cache `JavaVM*`, promoted `NewGlobalRef(jclass)` handles, and `jmethodID`s inside `JNI_OnLoad`; attach native worker threads with an **RAII scope guard**; bound every loop's local references; check `ExceptionCheck()` after callbacks; and annotate JNI-invoked Kotlin declarations with `@Keep`.

### 1 · In one line
Almost every field JNI crash stems from violating one of **five non-negotiable ART invariants**: `JNIEnv*` thread locality, `FindClass` stack-based classloader resolution, unscoped per-frame `LocalRef` retention, non-unwinding pending Java exceptions, and R8's inability to see symbol strings hidden inside compiled `.so` binaries.

### 2 · 🌍 Real-world analogy & the problem it solves
> 🌍 **Real-world analogy:** Imagine the **Central Customs Office (`JavaVM*`)** vs **Officer-Specific Clipboards (`JNIEnv*`)**:
> - Handing Officer Alice's clipboard (`JNIEnv*`) to Officer Bob in another lane (**Trap 1**) scrambles both clipboards simultaneously because clipboards have no locks.
> - Sending a newly hired mainland courier (`std::thread`) to ask *"Where is `AudioEngine`?"* without an island escort on the call stack (**Trap 2**) routes the question to the generic Airport Directory (**bootstrap classloader**), which knows `java.lang.String` but has never heard of your app's hotel!
> - Stacking 10,000 visitor claim tickets onto a worker's clipboard without tearing off used ones (**Trap 3**) either snaps a legacy 512-slot clipboard (`API < 26` `local reference table overflow`) or—on **Android 8.0+ (`API 26+`)**, where clipboards expand without a fixed cap—forbids resort housekeeping from clearing *any* of those 10,000 suitcases until the worker's entire shift ends (`DetachCurrentThread` / JNI return), silently starving the resort into `OutOfMemoryError`!
> - If a resort clerk raises an alarm (`Kotlin Exception`) during a phone call from the mainland (**Trap 4**), the phone line stays flashing red (`ExceptionCheck() == true`); dialing *another* extension before clearing the alarm triggers an emergency lockdown (`SIGABRT`).
> - Finally, R8's demolition crew (**Trap 5**) tears down any island doorway that has no island footpaths leading to it—unless you bolt a bright yellow **`@Keep`** sign over the doorframe!

| The 5 Classic JNI Traps | Exact Crash / Symptom in Production |
|---|---|
| **Trap 1 · Caching `JNIEnv*` across threads** | `FORTIFY` / CheckJNI `SIGABRT`: `JNI ERROR (app bug): accessed stale Local ...` or release-only `SIGSEGV` inside `libart.so`. |
| **Trap 2 · Calling `FindClass` on a native `pthread` / `std::thread`** | `java.lang.ClassNotFoundException: Didn't find class "com.example.MyBridge" on path: DexPathList[[directory "."]...]`. |
| **Trap 3 · Leaking Local Refs inside a C++ loop** | On `API 26+` (unlimited local refs), **silently pins and leaks heap objects** until JNI return or `DetachCurrentThread` (`OutOfMemoryError` on worker pthreads!); on `API < 26`, `JNI ERROR (app bug): local reference table overflow (max=512)`. |
| **Trap 4 · Ignoring pending Java exceptions in C++** | `JNI DETECTED ERROR IN APPLICATION: JNI CallVoidMethodV called with pending exception ...` (`SIGABRT`). |
| **Trap 5 · R8 stripping/renaming JNI callback targets** | Debug works; `release` crashes with `java.lang.NoSuchMethodError` or `NoSuchFieldError` on `GetMethodID`. |

### 3 · Why it was designed this way
- **The forcing constraint:** JNI is called millions of times per second across frameworks (`Canvas`, `Parcel`, `SQLite`, `Bitmap`). Acquiring a global mutex on every `env->GetIntField(...)` call or compiling a cross-language DWARF/DEX stack unwinder between arbitrary C++ ABIs and ART frames would cripple mobile CPU budgets.
- **The five invariants:**
  1. **Thread-Locality Invariant:** Each `JNIEnv*` points to `art::JNIEnvExt`, owned 1:1 by a single `art::Thread*`. Zero locking is performed on its local state; only `JavaVM*` (`art::JavaVMExt`) is synchronized for cross-thread `GetEnv` / `AttachCurrentThread`.
  2. **ClassLoader Walk Invariant:** `env->FindClass(name)` inspects the nearest managed caller frame on the current thread's stack to choose its `ClassLoader` (`PathClassLoader` during `JNI_OnLoad` or an `external fun` call; **system classloader** when attached from a pure native thread with zero Java frames!).
  3. **Scoped Local Frame Invariant:** Every JNI call returning a reference (`jobject`, `jstring`, `jclass`, `jarray`) registers a strong GC root in the current thread's local frame. The JNI specification guarantees only **16** local reference slots per frame (`EnsureLocalCapacity` / `PushLocalFrame`); `API < 26` enforced a fixed `512`-slot cap (`JNI ERROR (app bug): local reference table overflow (max=512)`), whereas starting in **Android 8.0 (`API 26+`)**, ART supports unlimited local references—meaning a 10,000-iteration loop on an attached native `pthread` **silently pins and leaks heap objects until the native call returns or `DetachCurrentThread` runs** unless `DeleteLocalRef` or `PopLocalFrame` frees them! Slots never auto-pop at C++ `}` block scope.
  4. **Explicit Exception Flag Invariant:** Kotlin exceptions set `Thread::tlsPtr_.exception` and return a zero/null sentinel to C++ without running C++ `throw`. While `ExceptionCheck() == JNI_TRUE`, calling almost any JNI function outside the cleanup allowlist (`ExceptionDescribe`, `ExceptionClear`, `ExceptionOccurred`, `DeleteLocalRef`, `DeleteGlobalRef`, `DeleteWeakGlobalRef`, `PopLocalFrame`, `ReleaseString*`, `Release*ArrayElements`, `ReleasePrimitiveArrayCritical`, `MonitorExit`) is a fatal contract violation.
  5. **Closed-World R8 Root Invariant:** R8 traces bytecode references from `AndroidManifest.xml` and `-keep` seeds. `GetMethodID(cls, "onPacket", "([B)V")` is an opaque ASCII literal inside `.rodata` of `libnet.so`—invisible to R8 unless explicitly anchored with `@Keep` or `-keepclassmembers`.

### 4 · 🏗️ How it works internally

```mermaid
flowchart TB
    JVM["JavaVM* (1 Per Process, Thread-Safe)"]
    GIRT["Global & Weak Global Ref Tables (Process-Wide, Locked)"]
    T1["UI / Kotlin Thread (art::Thread*)"]
    ENV1["JNIEnvExt #1 + Local Ref Frame + PathClassLoader Stack"]
    T2["Native std::thread / Oboe Thread"]
    ENV2["JNIEnvExt #2 (via AttachCurrentThread, Empty Java Stack!)"]
    HEAP["ART Managed Heap (CC / CMC Moving GC)"]

    JVM --> GIRT
    JVM -->|"GetEnv"| ENV1
    JVM -->|"AttachCurrentThread"| ENV2
    T1 --> ENV1
    T2 --> ENV2
    GIRT -->|"GC updates moved address"| HEAP
    ENV1 -->|"GC updates local slots"| HEAP
    ENV2 -->|"reads cached GlobalRef jclass"| GIRT
```

Two subtle lifecycle rules separate Senior engineers from everyone else:

- **`jmethodID` and `jfieldID` are metadata pointers, NOT `jobject` handles:** Never pass a `jmethodID` to `NewGlobalRef` (it won't even compile cleanly without UB casts!). A `jmethodID` (`ArtMethod*` or index) remains valid for as long as its defining `ClassLoader` stays alive—which is guaranteed once you hold a `NewGlobalRef` to the `jclass`!
- **Safely promoting `jweak` (`NewWeakGlobalRef`):** Never write `if (!env->IsSameObject(weakListener, nullptr)) { env->CallVoidMethod(weakListener, ...); }`! Between `IsSameObject` returning `false` and `CallVoidMethod` starting, concurrent GC can sweep the weakly referenced object! Always atomically promote first:
  `jobject strongLocal = env->NewLocalRef(weakListener);`
  If `strongLocal != nullptr`, the object is now strongly pinned in your local frame until `env->DeleteLocalRef(strongLocal)`.

### 5 · 💻 Example & 🔍 Step-by-Step Dry-Run Trace

First, look at the **5-Trap Disaster** that passes code review from developers new to JNI and crashes in production:

```cpp
// fragment
// 🔴 BUGGY: Hits ALL 5 JNI traps! Do NOT ship!
JNIEnv* g_cachedEnv = nullptr; // ❌ Trap 1: Thread-local pointer stored globally!

void startBrokenBackgroundStream(JNIEnv* env, jobject callbackListener) {
    g_cachedEnv = env;
    // ❌ callbackListener is a Local Ref — invalid the moment startBrokenBackgroundStream returns!
    std::thread([callbackListener]() {
        // ❌ Trap 2: Native thread has no Java stack -> FindClass uses system classloader -> FAILS!
        jclass cls = g_cachedEnv->FindClass("com/example/telemetry/PacketEvent");
        jmethodID onBatch = g_cachedEnv->GetMethodID(cls, "onEvent", "(Ljava/lang/String;)V"); // ❌ Trap 5 if unkept!

        for (int index = 0; index < 10000; ++index) {
            // ❌ Trap 3: 10,000 unfreed jstrings stay pinned on ART's heap until detach (API 26+ OOM; API < 26 512-slot SIGABRT)!
            jstring label = g_cachedEnv->NewStringUTF("sensor-tick");
            g_cachedEnv->CallVoidMethod(callbackListener, onBatch, label);
            // ❌ Trap 4: If Kotlin's onEvent() threw an exception on index 0, index 1's NewStringUTF SIGABRTs!
        }
    }).detach(); // ❌ Exiting detached pthread without DetachCurrentThread() also aborts ART!
}
```

Now examine the **🟢 Production-Safe Architecture**—complete Kotlin bridge with `@Keep` plus C++ `JNI_OnLoad` caching, an RAII thread attachment guard (`ScopedJniEnv`), `DeleteLocalRef` inside loops, and `ExceptionCheck()` recovery:

```kotlin
// 🟢 Production-Safe Kotlin Bridge (R8-safe, lifecycle-safe)
package com.example.telemetry

import androidx.annotation.Keep
import java.io.Closeable

@Keep // Protects class name + marked callback members from R8 shrinking/renaming
interface NativePacketListener {
    @Keep
    fun onSensorPacket(sequenceNumber: Int, tag: String)
}

class NativeTelemetrySession(listener: NativePacketListener) : Closeable {

    private var sessionHandle: Long = nativeStartSession(listener)

    override fun close() {
        val activeHandle = sessionHandle
        if (activeHandle != 0L) {
            sessionHandle = 0L
            nativeStopSession(activeHandle)
        }
    }

    companion object {
        init {
            System.loadLibrary("telemetry_jni")
        }

        @JvmStatic
        private external fun nativeStartSession(listener: NativePacketListener): Long

        @JvmStatic
        private external fun nativeStopSession(sessionHandle: Long)
    }
}
```

```cpp
// 🟢 Production-Safe C++ Implementation (telemetry_jni.cpp)
#include <jni.h>
#include <android/log.h>
#include <atomic>
#include <cstdio>
#include <thread>

namespace {

constexpr const char* kLogTag = "TelemetryJNI";
JavaVM* g_javaVm = nullptr;               // ✅ Process-global, thread-safe
jclass g_listenerInterfaceGlobal = nullptr; // ✅ Cached in JNI_OnLoad via NewGlobalRef
jmethodID g_onSensorPacketMethod = nullptr; // ✅ Valid while g_listenerInterfaceGlobal is held

// ✅ RAII Scope Guard: Attaches native threads on demand and guarantees DetachCurrentThread on exit
class ScopedJniEnv {
public:
    explicit ScopedJniEnv(JavaVM* vm, const char* threadName = "NativeWorker") : vm_(vm) {
        if (vm_ == nullptr) return;
        const jint status = vm_->GetEnv(reinterpret_cast<void**>(&env_), JNI_VERSION_1_6);
        if (status == JNI_EDETACHED) {
            JavaVMAttachArgs attachArgs{
                .version = JNI_VERSION_1_6,
                .name = threadName,
                .group = nullptr,
            };
            // Note: For long-lived daemon threads that must not block JVM shutdown, use AttachCurrentThreadAsDaemon
            if (vm_->AttachCurrentThread(&env_, &attachArgs) == JNI_OK) {
                didAttach_ = true;
            }
        }
    }

    ~ScopedJniEnv() {
        if (didAttach_ && vm_ != nullptr) {
            // Clear any unhandled pending Java exception before detaching so CheckJNI never SIGABRTs!
            if (env_ != nullptr && env_->ExceptionCheck()) {
                env_->ExceptionDescribe();
                env_->ExceptionClear();
            }
            vm_->DetachCurrentThread();
        }
    }

    ScopedJniEnv(const ScopedJniEnv&) = delete;
    ScopedJniEnv& operator=(const ScopedJniEnv&) = delete;

    JNIEnv* get() const { return env_; }

private:
    JavaVM* vm_ = nullptr;
    JNIEnv* env_ = nullptr;
    bool didAttach_ = false;
};

struct TelemetryWorker {
    jobject listenerGlobalRef = nullptr;
    std::atomic<bool> keepRunning{true};
    std::thread workerThread;
};

void runWorkerLoop(TelemetryWorker* worker) {
    ScopedJniEnv scopedEnv(g_javaVm, "TelemetryPump");
    JNIEnv* env = scopedEnv.get();
    if (env == nullptr) return;

    int32_t sequenceNumber = 0;
    char buffer[64];

    while (worker->keepRunning.load(std::memory_order_acquire) && sequenceNumber < 10000) {
        std::snprintf(buffer, sizeof(buffer), "pkt-%d", sequenceNumber);

        // ✅ Trap 3 Fixed: Every loop iteration frees its temporary jstring Local Ref!
        jstring tagString = env->NewStringUTF(buffer);
        if (tagString == nullptr) {
            // OutOfMemoryError is pending in ART! Clear or abort loop safely.
            if (env->ExceptionCheck()) {
                env->ExceptionDescribe();
                env->ExceptionClear();
            }
            break;
        }

        env->CallVoidMethod(
            worker->listenerGlobalRef,
            g_onSensorPacketMethod,
            static_cast<jint>(sequenceNumber),
            tagString
        );

        // DeleteLocalRef IS on the JNI pending-exception allowlist — always safe to call here!
        env->DeleteLocalRef(tagString);

        // ✅ Trap 4 Fixed: Check and clear pending Kotlin exceptions BEFORE next JNI call!
        if (env->ExceptionCheck()) {
            __android_log_print(ANDROID_LOG_ERROR, kLogTag, "Kotlin listener threw at seq=%d", sequenceNumber);
            env->ExceptionDescribe();
            env->ExceptionClear();
            break;
        }
        ++sequenceNumber;
    }
    // ~ScopedJniEnv() runs here -> DetachCurrentThread() before std::thread exits!
}

} // namespace

extern "C" JNIEXPORT jint JNICALL JNI_OnLoad(JavaVM* vm, void* /*reserved*/) {
    g_javaVm = vm;
    JNIEnv* env = nullptr;
    if (vm->GetEnv(reinterpret_cast<void**>(&env), JNI_VERSION_1_6) != JNI_OK) {
        return JNI_ERR;
    }

    // ✅ Trap 2 Fixed: JNI_OnLoad runs on Kotlin's System.loadLibrary caller thread (app ClassLoader!)
    jclass localCls = env->FindClass("com/example/telemetry/NativePacketListener");
    if (localCls == nullptr) return JNI_ERR;

    g_listenerInterfaceGlobal = reinterpret_cast<jclass>(env->NewGlobalRef(localCls));
    env->DeleteLocalRef(localCls);
    if (g_listenerInterfaceGlobal == nullptr) return JNI_ERR;

    g_onSensorPacketMethod = env->GetMethodID(
        g_listenerInterfaceGlobal,
        "onSensorPacket",
        "(ILjava/lang/String;)V"
    );
    if (g_onSensorPacketMethod == nullptr) {
        env->DeleteGlobalRef(g_listenerInterfaceGlobal);
        g_listenerInterfaceGlobal = nullptr;
        return JNI_ERR;
    }

    return JNI_VERSION_1_6;
}

extern "C" JNIEXPORT jlong JNICALL
Java_com_example_telemetry_NativeTelemetrySession_nativeStartSession(
        JNIEnv* env,
        jclass /*clazz*/,
        jobject listener) {
    if (listener == nullptr) return 0L;

    auto* worker = new TelemetryWorker();
    // ✅ Promote thread-local jobject to a cross-thread GlobalRef and verify allocation succeeded!
    worker->listenerGlobalRef = env->NewGlobalRef(listener);
    if (worker->listenerGlobalRef == nullptr) {
        delete worker;
        return 0L;
    }
    worker->workerThread = std::thread(runWorkerLoop, worker);
    return reinterpret_cast<jlong>(worker);
}

extern "C" JNIEXPORT void JNICALL
Java_com_example_telemetry_NativeTelemetrySession_nativeStopSession(
        JNIEnv* env,
        jclass /*clazz*/,
        jlong sessionHandle) {
    auto* worker = reinterpret_cast<TelemetryWorker*>(sessionHandle);
    if (worker == nullptr) return;

    worker->keepRunning.store(false, std::memory_order_release);
    if (worker->workerThread.joinable()) {
        worker->workerThread.join();
    }
    if (worker->listenerGlobalRef != nullptr) {
        env->DeleteGlobalRef(worker->listenerGlobalRef);
        worker->listenerGlobalRef = nullptr;
    }
    delete worker;
}
```

#### 🔍 Step-by-Step Dry-Run State Trace (Kotlin → JNI → C++ Worker → Kotlin Exception → Clean Shutdown)

| Step | Execution Site | ART Thread State | Global Refs | Worker Local Refs | Pending Exception | Runtime Invariant Preserved |
|---:|---|---|---:|---:|---|---|
| 0 | `System.loadLibrary("telemetry_jni")` → `JNI_OnLoad` | UI Thread (`kNative` ↔ `kRunnable`) | `0 → 1` (`g_listenerInterfaceGlobal`) | `1 → 0` (`localCls` deleted) | `false` | App `PathClassLoader` is on stack; `NativePacketListener` + `jmethodID` cached safely. |
| 1 | `nativeStartSession(listener)` | UI Thread (`kNative`) | `1 → 2` (`listenerGlobalRef`) | `1` (caller frame arg) | `false` | `NewGlobalRef` pins `listener` across threads even if ART GC compacts the heap. |
| 2 | `nativeStartSession` returns `sessionHandle` | UI Thread (`kRunnable`) | `2` | `0` | `false` | UI thread's local JNI frame pops automatically on return to Kotlin. |
| 3 | `TelemetryPump` enters `ScopedJniEnv` | Worker attaches (`kNative`) | `2` | `0` | `false` | `AttachCurrentThread` allocates a fresh `art::Thread*` + dedicated `JNIEnvExt` for this pthread. |
| 4 | Iteration `0`: `NewStringUTF("pkt-0")` | Worker (`kNative` → `kRunnable` → `kNative`) | `2` | `0 → 1` (`tagString`) | `false` | Single local slot allocated; moving GC can relocate string safely via IRT slot. |
| 5 | `CallVoidMethod(..., 0, tagString)` succeeds; `DeleteLocalRef(tagString)` | Worker (`kNative` ↔ `kRunnable`) | `2` | `1 → 0` | `false` | `DeleteLocalRef` reclaims slot immediately; 10,000 iterations never exceed `1` active slot! |
| 6 | Iteration `1`: Kotlin `onSensorPacket` throws `IllegalStateException` | Worker returns to C++ (`kNative`) | `2` | `1 → 0` (`DeleteLocalRef` allowed!) | **`true`** | C++ stack does not unwind; `DeleteLocalRef` is legal while exception pending; `ExceptionCheck()` logs & clears! |
| 7 | `runWorkerLoop` exits `~ScopedJniEnv()` | Worker detaches (`DetachCurrentThread`) | `2` | `0` | `false` | ART cleans up `art::Thread*` before OS pthread terminates (no orphan-thread `SIGABRT`). |
| 8 | Kotlin `session.close()` → `nativeStopSession` | Caller Thread (`kNative`) | `2 → 1` (`listenerGlobalRef` deleted) | `0` | `false` | Worker joined first, then `DeleteGlobalRef` releases `listener` for GC collection. |

### 6 · ⚠️ Caveats & gotchas
- **Deadlock hazard during `join()` if Kotlin `close()` runs on the Main Thread while the worker calls back to Main Thread synchronously:** In `nativeStopSession`, `workerThread.join()` blocks until the C++ worker exits. Never have the C++ worker block synchronously waiting for the UI thread (`CountDownLatch` / synchronous main-dispatcher call) while the UI thread calls `close()`, or both threads deadlock into a 5-second ANR!
- **`NewStringUTF` expects Modified UTF-8, NOT standard UTF-8 for emojis (`4-byte` supplementary characters):** JNI's 1997 Modified UTF-8 encodes null (`\0`) as `0xC0 0x80` and supplementary Unicode code points (`U+10000+`, such as `🚀`) as surrogate pairs (`6` bytes) rather than standard 4-byte UTF-8 (`0xF0 ...`). Passing raw 4-byte UTF-8 emojis from C++/Rust into `NewStringUTF` triggers CheckJNI `input is not valid Modified UTF-8: illegal start byte 0xf0` (`SIGABRT`)! For arbitrary UTF-8 with emojis, pass UTF-16 (`NewString(const jchar*, jsize)`) or pass raw UTF-8 bytes (`ByteArray`) and decode in Kotlin (`decodeToString()`).
- **Attaching/detaching inside a per-task C++ thread pool is expensive:** Calling `AttachCurrentThread` + `DetachCurrentThread` *on every tiny task* allocates and destroys a Java `Thread` peer object each time! Attach once when a long-lived pool thread starts (or use `AttachCurrentThreadAsDaemon` for background daemon threads that should not block JVM/runtime shutdown), and register a `pthread_key_create` thread-local destructor to call `DetachCurrentThread` once when the pool thread finally terminates.

### 7 · 🧠 Misconceptions
- *"Because `external fun` is kept by default ProGuard rules, R8 won't break my JNI code."* Default AGP rules keep `native` methods going **Kotlin → C++**, NOT normal Kotlin methods, constructors, or fields called **C++ → Kotlin** via `GetMethodID` / `GetFieldID`. Those **always** require `@Keep` or explicit `-keepclassmembers` rules!
- *"`PushLocalFrame` is unnecessary on Android 8.0+ (`API 26+`) because ART removed the 512-slot local ref limit."* Removing `API < 26`'s fixed `512`-slot crash turned sloppy loops into **silent heap-pinning memory leaks**! If a single JNI call or attached native `pthread` loops over `10,000` database rows or sensor packets creating `jobject`s without calling `DeleteLocalRef` or `PushLocalFrame(16)` / `PopLocalFrame(nullptr)` inside the loop body, every single object stays strongly pinned in ART's heap until the native frame returns or `DetachCurrentThread` runs—causing `OutOfMemoryError` while violating the portable 16-slot JNI spec guarantee.
- *"`RegisterNatives` hides method names from reverse engineers."* Stripping `Java_com_example_...` exported ELF symbols removes easy `nm -D` names, which improves symbol hygiene and trims dynamic symbol table size, but `RegisterNatives` still passes plaintext class/method/signature strings (unless obfuscated) into `env->RegisterNatives(...)` at `JNI_OnLoad`—treat it as clean engineering (`-fvisibility=hidden`), not cryptographic DRM.

### 8 · ✅❌ Pros & cons
| ✅ Pros of Explicit `JNI_OnLoad` + `RegisterNatives` + RAII | ❌ Costs |
|---|---|
| Fails fast at `System.loadLibrary` time if any signature or `@Keep` rule is mismatched | Slightly more C++ boilerplate (`JNINativeMethod` table) than `Java_pkg_Class_method` naming |
| Allows `-fvisibility=hidden` so only `JNI_OnLoad` is exported in `.dynsym` (smaller `.so`, faster `dlopen`) | Requires keeping Java signatures (`(ILjava/lang/String;)V`) synchronized with `javap -s` |
| Eliminates lazy symbol lookup cost on first native call | Must guard `JNI_OnLoad` errors carefully or app crashes at class init |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Cache `JavaVM*` + `NewGlobalRef(jclass)` + `jmethodID`s once in `JNI_OnLoad` | Calling `FindClass` and `GetMethodID` repeatedly or from background pthreads 🔴 |
| Wrap native thread attachment in an RAII guard (`ScopedJniEnv` / `pthread_key_create`) | Raw `AttachCurrentThread` with manual cleanup paths that leak on early `return` 🔴 |
| Pass UTF-8 strings containing emojis as UTF-16 (`NewString`) or UTF-8 `ByteArray` | Passing raw 4-byte UTF-8 emojis directly to `NewStringUTF` 🔴 |
| Generate exact JNI type descriptors with `javap -s MyClass.class` (or use `UniFFI`) | Hand-typing `(Ljava/lang/String;I)Z` from memory (forgetting `;` aborts at runtime!) |

### 10 · 🔍 How to observe it
- **CheckJNI (enabled automatically in `debuggable` apps and emulators):** Force it onto a release/QA process via `adb shell setprop debug.checkjni 1` (or per-app `dalvik.vm.checkjni=true`) to catch stale local refs, bad UTF-8, wrong thread `JNIEnv*`, and pending-exception violations immediately.
- **Inspect live Global & Weak JNI Refs + Native C++ Heap:** (`adb shell dumpsys meminfo` does *not* list JNI globals!) Send `SIGQUIT` via `adb shell kill -3 <pid>` and inspect the ART dump in `/data/anr/` or `logcat` (`JNI: CheckJNI is on; globals=... (plus ... weak)`), or capture a heap dump in **Android Studio Memory Profiler** and filter **JNI Roots** to see every managed object pinned by `NewGlobalRef` / `LocalRef`. For native `malloc`/`new` leaks outside ART's heap, record a **Perfetto `heapprofd`** native memory trace!
- **Verify R8 keep coverage before shipping:** Inspect `app/build/outputs/mapping/release/seeds.txt` and `usage.txt` (see [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md#r8-shrink-optimise-obfuscate-dex)) to confirm every C++-referenced callback survived shrinking.

### 11 · 📚 References
- [Java Native Interface Specification (Oracle / OpenJDK JNI 6+)](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/spec/jniTOC.html) — authoritative allowlist of functions safe during pending exceptions and reference rules.
- [JNI tips — Threads, Local/Global References & UTF-8 (`developer.android.com`)](https://developer.android.com/training/articles/perf-jni#threads) — Android ART-specific CheckJNI rules and classloader resolution.
- [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md) · [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)

---

## 16 KB Memory Page Architecture & Migration

🟢 **Do this:** build with **AGP 8.5.1+** (or **AGP 9.x**) and **NDK r28+**, audit **every** `.so` (including transitive third-party AARs!) for `LOAD ... align 2**14`, replace every hardcoded `4096` / `PAGE_SIZE` in C/C++ with `sysconf(_SC_PAGESIZE)`, and boot-test on the **16 KB Android Emulator** before publishing to Google Play (required for apps and updates targeting **Android 15+ / `targetSdk 35+`** starting Nov 1, 2025—with extensions to May 31, 2026—and therefore inherited by all `targetSdk 36+` submissions).

### 1 · In one line
Android moved ARM64 hardware from **`4 KB` (`4,096`-byte)** to **`16 KB` (`16,384`-byte)** virtual memory pages to quadruple CPU TLB reach and cut minor page faults—which breaks any `.so` library whose ELF `PT_LOAD` segments or uncompressed APK zip offsets are aligned only to `4 KB` because the Linux kernel MMU cannot split `R-X` code and `RW-` data permissions inside a single `16 KB` page.

### 2 · 🌍 Real-world analogy & the problem it solves
> 🌍 **Real-world analogy:** Imagine the CPU's **TLB (Translation Lookaside Buffer)** as a **sticky-note pad with space for 1,024 warehouse aisle locations** taped to a forklift driver's steering wheel. When warehouse pallets were **`4 KB`** wide, those 1,024 sticky notes covered only **`4 MB`** of inventory (`1,024 × 4 KB`); every time your app rendered a `64 MB` UI/camera/ML working set, the driver constantly ran out of sticky notes and had to stop the forklift to walk back to the 4-story filing cabinet in RAM (**multi-level page-table walk**). Upgrading the warehouse floor to **`16 KB` pallets** lets the exact same 1,024 sticky notes cover **`16 MB`** (**4× wider reach!**) and faults in memory 4× faster.
>
> **Why legacy `.so` crates get rejected at the dock:** Suppose a legacy `.so` library packed **explosive fireworks (`R-X` executable code)** in the first `4 KB` and **wet paint (`RW-` writable globals)** at offset `4 KB` (`0x1000`). On a `4 KB` floor, those were two separate pallets with separate safety rules. On a `16 KB` floor, bytes `0x0000..0x3FFF` sit on **the exact same `16 KB` pallet**! Because the hardware MMU stamps one `Read / Write / Execute` permission per pallet, making that pallet both *writable* and *executable* would shatter Android's `W^X` (*Write XOR Execute*: a memory page can be writable or executable, **never both**) security invariant—so `dlopen` refuses to load the `.so` at all!

| Legacy `4 KB`-only build or code artifact | Exact failure on a `16 KB` Android 15/16/17 device |
|---|---|
| **`.so` linked with `max-page-size=4096` (`LOAD align 2**12`)** | Immediate `java.lang.UnsatisfiedLinkError: dlopen failed: "...libfoo.so" program alignment (4096) cannot be smaller than system page size (16384)` on `System.loadLibrary`. |
| **Uncompressed `.so` inside APK zip-aligned only to `4 KB` (`extractNativeLibs="false"`)** | Install rejection (`INSTALL_FAILED_INVALID_APK`) or runtime `dlopen failed: "...libfoo.so" file offset for the library (...) is not page-aligned` because `mmap()` directly into the APK requires `16,384`-byte ZIP entry alignment! |
| **C++ code hardcoding `#define PAGE_SIZE 4096` or `addr & ~0xFFF`** | `mmap` / `mprotect` / `munmap` returns `EINVAL` (`errno = 22`) on non-`16 KB`-multiple offsets, causing silent allocator failure or `SIGSEGV` crash! |

### 3 · Why it was designed this way (Exact TLB Math & Dual Kernel Invariants)
- **The forcing constraint (Exact TLB & Page-Table Math):** Modern Android apps routinely map tens of megabytes of contiguous virtual memory across `libhwui`, Vulkan textures, Compose/Skia caches, CameraX buffers, and on-device ML weights. Derive the exact arithmetic for a **`64 MB` (`65,536 KB = 67,108,864` bytes)** contiguous mapping:
  - Under **`4 KB` pages (`2^12 = 4,096` B)**:
    `65,536 KB ÷ 4 KB = 16,384` Page Table Entries (`PTE`s). At `8` bytes per 64-bit ARMv8 `PTE`, leaf page tables alone consume `16,384 × 8 B = 128 KB`, cold-faulting the region triggers up to `16,384` minor page faults (modulo fault-around), and sweeping the buffer overflows a `1,024`-entry L2 TLB **16× over**.
  - Under **`16 KB` pages (`2^14 = 16,384` B)**:
    `65,536 KB ÷ 16 KB = 4,096` Page Table Entries—**4× fewer PTEs** (`32 KB` leaf table RAM), **4× wider TLB coverage per hardware slot**, and **4× fewer page-table allocations** during `mmap`! Google's published Android 15 platform measurements show ~3–30% faster app launches under memory pressure, ~4.5% lower launch power draw, ~4.5–6.6% faster camera startup, and ~8% faster system boot.
- **The Dual `16 KB` Compatibility Invariant:** An APK/AAB works on **both `4 KB` and `16 KB` devices simultaneously** (one binary serves both!) if and only if:
  1. **ELF Segment Congruence Invariant:** Every `PT_LOAD` segment in every `arm64-v8a` and `x86_64` `.so` has `p_align >= 16384` (`2**14`) and satisfies `(p_vaddr - p_offset) mod 16384 == 0`. (Because `16,384` is an exact multiple of `4,096`, a `16 KB`-aligned `.so` remains 100% valid on every legacy `4 KB` device!)
  2. **APK Uncompressed ZIP Offset Invariant:** When `android:extractNativeLibs="false"`, every uncompressed `.so` entry's raw data start offset inside the `.apk` satisfies `zipDataOffset mod 16384 == 0`.

### 4 · 🏗️ How it works internally & Complete 5-Step Migration Playbook

```mermaid
flowchart TB
    APK["APK on Flash (extractNativeLibs=false)"]
    ZIP{"ZIP Entry Data Offset mod 16384 == 0?"}
    ERR1["Fail: APK / mmap offset unaligned!"]
    ELF{"ELF PT_LOAD p_align >= 16384 (2**14)?"}
    ERR2["UnsatisfiedLinkError: program alignment 4096 < 16384"]
    RX["16 KB Virtual Page 0: PT_LOAD #0 (R-X .text / .rodata)"]
    RW["16 KB Virtual Page 1: PT_LOAD #1 (RW- .data / .got / .bss)"]
    SYS{"C++ uses sysconf(_SC_PAGESIZE)?"}
    OK["App Runs on Both 4 KB & 16 KB Kernels!"]

    APK --> ZIP
    ZIP -->|"No (4 KB zipalign)"| ERR1
    ZIP -->|"Yes (AGP 8.5.1+)"| ELF
    ELF -->|"No (align 2**12)"| ERR2
    ELF -->|"Yes (NDK r28+)"| RX
    RX --> RW
    RW --> SYS
    SYS -->|"Yes"| OK
```

Follow this **5-Step Production Migration & Audit Playbook** in exact order:

1. **Step 1 — Upgrade Toolchain Baselines (Solves 80% Automatically):**
   - **Android Gradle Plugin `8.5.1+` (or `AGP 9.x`):** Automatically passes `-P 16` to `zipalign` during packaging when `extractNativeLibs="false"`, aligning uncompressed `.so` entries inside APKs and App Bundle splits to `16 KB` boundaries.
   - **Android NDK `r28+` (`28.0.13004108+`):** Clang + LLD compile and link `arm64-v8a` and `x86_64` ELF `PT_LOAD` segments with `max-page-size=16384` **by default** with zero custom flags required!
2. **Step 2 — Configure NDK `r27` or Custom CMake / Makefiles (When Locked Below NDK `r28`):**
   - On **NDK `r27`**, pass `-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON` to CMake (or `APP_SUPPORT_FLEXIBLE_PAGE_SIZES := true` in `Application.mk`).
   - On **NDK `r26` or standalone toolchains**, add `-Wl,-z,max-page-size=16384` explicitly for 64-bit ABIs (note: LLD pads virtual `p_vaddr` separation without inflating on-disk `.so` file size unless `common-page-size` or non-tail packing forces file padding!).
3. **Step 3 — Audit Every `.so` Inside the Final Built APK/AAB (Especially Transitive Third-Party AARs!):**
   - Most Google Play rejections happen **not** in your own C++ module, but in an older transitive Maven SDK (PDF viewer, WebRTC wrapper, SQLCipher, ML/OCR engine, game/React Native/Flutter plugin) shipping prebuilt `align 2**12` `.so` files inside its `.aar`!
   - Inspect your built APK/AAB in **Android Studio → Build → Analyze APK...** (check the **Alignment** column for warnings) and run `llvm-objdump -p` (where `**` is power-of-two notation: `align 2**12` means `2^12 = 4,096` bytes ❌, whereas `align 2**14` means `2^14 = 16,384` bytes ✅) + `zipalign -c -P 16 -v 4` in CI so regressions fail PRs immediately.
4. **Step 4 — Audit C/C++/Rust Source Code for Hardcoded `4096` / `PAGE_SIZE` Assumptions:**
   - NDK `r27+` intentionally **removed** the compile-time `PAGE_SIZE` macro on `arm64-v8a` and `x86_64` (under `ANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON` / NDK `r28` defaults) so broken code fails at compile time instead of crashing users! Search your native repo with ripgrep (`rg "PAGE_SIZE|PAGE_SHIFT|4096|0x1000|0xfff"`) and replace every page calculation with runtime `sysconf(_SC_PAGESIZE)` or `getpagesize()`.
5. **Step 5 — Boot-Test on a Real `16 KB` Kernel Environment:**
   - In Android Studio SDK Manager, install the **Android 15 / 16 / 17 Google APIs Experimental 16 KB Page Size ARM 64 v8a** (Apple Silicon / ARM host) or **x86_64** (Windows / Linux Intel/AMD host) System Image, or enable *Developer Options → Boot with 16KB page size* on supported Pixel 8/9+ devices.
   - Verify `adb shell getconf PAGE_SIZE` outputs `16384`, then run smoke tests hitting every screen that triggers lazy `System.loadLibrary(...)`!

### 5 · 💻 Example & 🔍 Step-by-Step Dry-Run Trace

Compare a C++ ring-buffer guard-page allocator written for `4 KB` assumptions against a flexible-page-size implementation that runs identically on `4 KB` and `16 KB` kernels:

```cpp
// fragment
// 🔴 BUGGY: Compiles on older NDKs, fails with EINVAL / SIGSEGV on 16 KB kernels!
#include <sys/mman.h>

constexpr size_t kHardcodedPageSize = 4096; // ❌ WRONG on 16 KB devices!

void* allocateBrokenGuardedBuffer(size_t payloadBytes) {
    // Rounds 5,000 bytes up to 8,192 (2 x 4 KB), NOT 16,384!
    const size_t alignedPayload = (payloadBytes + (kHardcodedPageSize - 1)) & ~(kHardcodedPageSize - 1);
    const size_t totalBytes = alignedPayload + kHardcodedPageSize;

    auto* basePtr = static_cast<uint8_t*>(
        mmap(nullptr, totalBytes, PROT_READ | PROT_WRITE, MAP_PRIVATE | MAP_ANONYMOUS, -1, 0)
    );
    if (basePtr == MAP_FAILED) return nullptr;

    // ❌ On a 16 KB kernel, basePtr + 8192 is MID-PAGE!
    // mprotect() returns -1 with errno == EINVAL (22), leaving the guard page UNPROTECTED
    // (or if unchecked in munmap/mmap(MAP_FIXED), corrupting adjacent mappings)!
    mprotect(basePtr + alignedPayload, kHardcodedPageSize, PROT_NONE);
    return basePtr;
}
```

```cpp
// 🟢 Production-Safe: Queries OS page size at runtime; 100% compatible with 4 KB, 16 KB & 64 KB!
#include <sys/mman.h>
#include <unistd.h>
#include <cerrno>
#include <cstddef>
#include <cstdint>

struct GuardedAllocation {
    uint8_t* usablePtr = nullptr;
    size_t usableBytes = 0;
    size_t totalMappedBytes = 0;
};

size_t querySystemPageSize() {
    static const size_t cachedPageSize = []() {
        const long rawSize = sysconf(_SC_PAGESIZE);
        return (rawSize > 0) ? static_cast<size_t>(rawSize) : static_cast<size_t>(16384);
    }();
    return cachedPageSize;
}

size_t alignUpToPage(size_t byteCount, size_t pageSize) {
    // pageSize is guaranteed by the OS MMU to be a power of two (4096, 16384, 65536)
    const size_t mask = pageSize - 1;
    // Two's-complement bitmask: adding mask (e.g., 0x3FFF) carries any non-zero remainder into the next
    // page multiple, and bitwise AND with ~mask (...1111000000000000) zeroes the low offset bits!
    return (byteCount + mask) & ~mask;
}

GuardedAllocation allocateSafeGuardedBuffer(size_t requestedBytes) {
    const size_t pageSize = querySystemPageSize();
    const size_t alignedPayloadBytes = alignUpToPage(requestedBytes > 0 ? requestedBytes : 1, pageSize);
    const size_t totalBytes = alignedPayloadBytes + pageSize; // +1 full hardware guard page

    void* rawMapping = mmap(
        nullptr,
        totalBytes,
        PROT_READ | PROT_WRITE,
        MAP_PRIVATE | MAP_ANONYMOUS,
        -1,
        0
    );
    if (rawMapping == MAP_FAILED) {
        return {};
    }

    auto* baseBytes = static_cast<uint8_t*>(rawMapping);
    // baseBytes + alignedPayloadBytes is guaranteed to sit on an exact OS page boundary!
    if (mprotect(baseBytes + alignedPayloadBytes, pageSize, PROT_NONE) != 0) {
        munmap(baseBytes, totalBytes);
        return {};
    }

    return GuardedAllocation{
        .usablePtr = baseBytes,
        .usableBytes = alignedPayloadBytes,
        .totalMappedBytes = totalBytes,
    };
}

void freeSafeGuardedBuffer(GuardedAllocation& allocation) {
    if (allocation.usablePtr != nullptr && allocation.totalMappedBytes > 0) {
        munmap(allocation.usablePtr, allocation.totalMappedBytes);
        allocation = {};
    }
}
```

Pair that with your CI verification commands to inspect ELF headers and APK zip alignment before every release:

```bash
# 1. Verify runtime kernel page size on attached 16 KB emulator/device
adb shell getconf PAGE_SIZE
# Expected output on 16 KB image: 16384

# 2. Check ELF PT_LOAD alignment of every .so (using NDK's llvm-objdump)
llvm-objdump -p app/build/intermediates/stripped_native_libs/release/stripReleaseDebugSymbols/out/lib/arm64-v8a/libaudiodsp.so | grep LOAD
# ❌ FAIL output: LOAD off 0x00000000 vaddr 0x00000000 ... align 2**12   (2^12 = 4,096 bytes!)
# ✅ PASS output: LOAD off 0x00000000 vaddr 0x00000000 ... align 2**14   (2^14 = 16,384 bytes!)

# 3. Verify 16 KB uncompressed .so ZIP alignment inside a built APK
zipalign -c -P 16 -v 4 app-release.apk | grep '\.so'
# ✅ PASS output: 32768 lib/arm64-v8a/libaudiodsp.so (OK)
```

#### 🔍 Step-by-Step Dry Run (`Bionic linker64` loading `libaudiodsp.so` on a `16 KB` Kernel)

| Step | Actor | Operation & Math Check | `4 KB` Legacy `.so` (`2**12`) | `16 KB` Aligned `.so` (`2**14`) |
|---:|---|---|---|---|
| 1 | `PackageManager` / `zipalign` | Check APK uncompressed `.so` entry start offset `zipOffset mod 16384` | `zipOffset = 20,480` (`mod 16384 = 4,096` ❌) → `mmap` rejected! | `zipOffset = 32,768` (`mod 16384 = 0` ✅) |
| 2 | `linker64` (`ElfReader::VerifyElfHeader`) | Inspect `PT_LOAD` min `p_align` vs `page_size()` (`16,384`) | `p_align = 4,096 < 16,384` ❌ → throws `UnsatisfiedLinkError`! | `p_align = 16,384 >= 16,384` ✅ |
| 3 | `linker64` (`LoadSegments`) | Map `PT_LOAD #0` (`R-X`, `.text` size `10 KB`, `vaddr = 0x0`) | Would overlap `RW-` at `0x3000` inside page `0x0000..0x3FFF` | Mapped at `vaddr +0x0000..0x3FFF` (`PROT_READ \| PROT_EXEC`) ✅ |
| 4 | `linker64` (`LoadSegments`) | Map `PT_LOAD #1` (`RW-`, `.data/.got`, `vaddr = 0x4000`) | Unreachable (aborted at Step 2) | Mapped cleanly on next `16 KB` page `+0x4000` (`PROT_READ \| PROT_WRITE`) ✅ |
| 5 | `allocateSafeGuardedBuffer(5000)` | `alignUpToPage(5000, 16384)` + `1` guard page | Buggy code passed `8,192` → `mprotect` failed (`EINVAL`) | Allocates `16,384` RW + `16,384` `PROT_NONE` guard at `+0x4000` ✅ |

### 6 · ⚠️ Caveats & gotchas
- **Apps with zero C++ source files of their own still get blocked by Google Play!** If your pure-Kotlin app pulls in *one* Gradle dependency containing an unaligned `.so` (e.g., Camera/ML barcode scanner, custom PDF renderer, database encryption, crash/analytics NDK plugin), your merged `.aab` contains native code and **must** pass `16 KB` validation! Always audit the *merged* APK/AAB, never just your own `src/main/cpp`.
- **Use `-Wl,-z,max-page-size=16384`, NOT `-Wl,-z,common-page-size=16384` unless required by legacy linkers:** In modern LLD (NDK `r27`/`r28+`), `max-page-size=16384` adjusts virtual memory layout (`p_vaddr` congruence with `p_offset`, known as `-z separate-code` / relro tail packing) so `.so` **on-disk size barely changes** (often only a few kilobytes), whereas forcing `common-page-size=16384` unnecessarily zero-pads the `.so` file on disk!
- **Prebuilt static libraries (`.a`) usually do NOT need recompiling—with one exception:** ELF `PT_LOAD` program headers are created at **final shared-library (`.so`) link time**, so linking an older `.a` with NDK `r28+` produces a `16 KB`-aligned `.so`. However, any C/C++ object code inside that `.a` that hardcoded `4096` page math (`jemalloc`, custom JITs, custom `mmap` wrappers) *still* needs an updated upstream build!
- **32-bit ABIs (`armeabi-v7a`, `x86`) stay `4 KB`:** Android's `16 KB` page transition applies to **64-bit kernels (`arm64-v8a` and `x86_64`)**. Gate manual linker flags by ABI in CMake if your `minSdk` still builds `armeabi-v7a`.
- **Android 16's `android:pageSizeCompat` backstop does NOT exempt Google Play uploads:** Android 16 (`API 36`) added a runtime **`16 KB` page-size compatibility mode** (`android:pageSizeCompat="enabled"` / OS fallback banner) so legacy sideloaded or pre-installed `4 KB`-aligned binaries can still run via emulated mappings at an extra memory/performance cost. However, **Google Play Console still rejects `.aab`/`.apk` uploads containing unaligned `.so` libraries** for apps and updates targeting `Android 15+` (`targetSdk 35+` from Nov 1, 2025, with extensions to May 31, 2026—and all `targetSdk 36+` releases)—never treat `pageSizeCompat` as a shipping substitute for real `2**14` alignment!

### 7 · 🧠 Misconceptions
- *"I have to publish two separate App Bundles—one for `4 KB` phones and one for `16 KB` phones."* **False!** Because `16,384 = 4 × 4,096`, every `16 KB`-aligned `.so` and `16 KB`-zipaligned APK is **100% backward-compatible** with every `4 KB` Android phone in the field. You ship **one** AAB.
- *"Setting `android:extractNativeLibs="true"` permanently fixes `16 KB` support."* **False!** Extracting `.so` files onto `/data` only works around old **APK zip-alignment** (`AGP < 8.5.1`) at the steep cost of doubling on-disk `.so` storage and slowing installs—it does **nothing** to fix `align 2**12` ELF `PT_LOAD` segments, which still crash `dlopen()` immediately!
- *"Checking `llvm-objdump` passed, so my app cannot crash on `16 KB`."* Passing ELF alignment proves `dlopen()` will load the `.so`; only **runtime testing on a `16 KB` kernel** catches hardcoded `4096` `mmap`/`mprotect`/ring-buffer bugs inside native function bodies!

### 8 · ✅❌ Pros & cons
| ✅ Pros of `16 KB` Pages on Android | ❌ Costs & Trade-Offs |
|---|---|
| **4× wider TLB reach**, slashing hardware page-table walk stalls on large working sets | Slightly higher **internal page fragmentation** (~a few percent higher PSS across small `mmap` VMAs) |
| **4× fewer PTEs and minor page faults**, speeding up cold app launch, camera open, and boot | One-time ecosystem migration across transitive native AARs |
| Single `16 KB`-aligned binary runs cleanly on both `4 KB` and `16 KB` devices | Exposes decades-old `4096` assumptions hidden in legacy C/C++ allocators |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Upgrade to **AGP 8.5.1+ / 9.x** and **NDK r28+** as your default project baseline | Staying on NDK r21–r25 and scattering manual linker hacks across submodules |
| Fail CI builds if any `.so` in the merged `arm64-v8a` / `x86_64` bundle has `align 2**12` | Discovering an outdated third-party AAR when Google Play rejects your hotfix release 🔴 |
| Query `sysconf(_SC_PAGESIZE)` once at runtime and cache it | Using `4096`, `1 << 12`, or `& ~0xFFF` anywhere in C, C++, or Rust 🔴 |
| Keep `extractNativeLibs="false"` with AGP 8.5.1+ `16 KB` zipalign | Flipping `extractNativeLibs="true"` and bloating user storage |

### 10 · 🔍 How to observe it
- **Android Studio APK Analyzer:** Open **Build → Analyze APK...** on your `.apk` or `.aab`—Android Studio highlights every `.so` failing `16 KB` ELF alignment or ZIP alignment right in the GUI!
- **Play Console App Bundle Explorer:** Upload to an internal track and inspect **Bundle details → Delivery / 16 KB page size** status badge before promoting to production.
- **Inspect live process VMAs on a `16 KB` emulator:** Run `adb shell showmap <pid>` or `adb shell cat /proc/<pid>/smaps_rollup` on both a `4 KB` and `16 KB` emulator to compare PSS and VMA rounding directly.

### 11 · 📚 References
- [Support 16 KB page sizes — Official Android Developer Guide](https://developer.android.com/guide/practices/page-sizes) — complete NDK/AGP compatibility matrix, CMake flags, and emulator setup.
- [Android 15 16 KB Page Size Platform Architecture (`source.android.com`)](https://source.android.com/docs/core/architecture/16kb-page-size) — kernel MMU mechanics, benchmark methodology, and ELF `PT_LOAD` layout details.
- [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md#app-bundles--split-delivery) · [19 · Android Platform Internals](19-platform-internals.md#os-side-memory-management)

---

## Native Build Pipeline: CMake, Prefab, ABI Splits & Rust

🟢 **Do this:** configure `externalNativeBuild` with CMake + **Prefab**, ship App Bundles with `ndk.debugSymbolLevel = "FULL"` so user downloads stay stripped while Play Console/Crashlytics gets full DWARF symbols, build `arm64-v8a` + `x86_64` for dev/CI parity, and evaluate **Rust (`UniFFI` / `jni-rs`)** for greenfield native modules.

### 1 · In one line
A production native build pipeline must simultaneously deliver **tiny stripped per-ABI `.so` binaries to end users**, **byte-exact `BuildId`-matched DWARF debug symbols to crash reporters**, **clean Maven native dependencies via Prefab**, and—increasingly—**compile-time memory safety via Rust**.

### 2 · 🌍 Real-world analogy & the problem it solves
> 🌍 **Real-world analogy:** Shipping a native `.so` library without separating runtime code from debug symbols is like choosing between two terrible extremes when manufacturing an airplane: either **bolting a 400-page steel maintenance blueprint manual onto every passenger seat** (shipping unstripped `.so` binaries that bloat user downloads by `5–30 MB`) or **burning the blueprint manual at the factory** (stripping symbols locally without archiving them, so every crash comes back as unreadable hex `pc 000000000004f21c`). `ndk.debugSymbolLevel = "FULL"` inside an `.aab` stamps an immutable serial number (**ELF `NT_GNU_BUILD_ID` SHA-1**) onto both the lightweight passenger plane (`.apk` split) and the factory blueprint vault (`BUNDLE-METADATA` debug symbols uploaded to Play Console / Crashlytics).

| Legacy build habit | Production consequence |
|---|---|
| **Checking prebuilt `libfoo.so` + `.h` files manually into `jniLibs/` in Git** | Bloats Git history, drifts silently behind upstream security/16 KB patches, and creates `libc++_shared.so` version collisions across modules. |
| **Shipping universal APKs with 4 ABIs (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`)** | Forces every `arm64-v8a` phone user to download `3×` dead machine code they can never execute. |
| **Building only `arm64-v8a` unconditionally** | Breaks Android Studio emulators on Windows/Linux `x86_64` developer laptops and `x86_64` GitHub Actions CI runners (`INSTALL_FAILED_NO_MATCHING_ABIS`). |
| **Writing complex untrusted parser/crypto/sync state machines in raw C++** | Ongoing stream of CVEs and field `SIGSEGV` crashes from use-after-free, iterator invalidation, and data races. |

### 3 · Why it was designed this way
- **The forcing constraint:** Native machine code is **CPU-ISA-specific** (`AArch64` instructions fault on `x86_64`), **monolithic per shared object** (R8 cannot tree-shake dead functions across `.so` boundaries once dynamically exported), and **devoid of runtime type/line metadata** once DWARF `.debug_*` sections are stripped.
- **The build invariant:** **Every `.so` compiled from source must carry a deterministic `NT_GNU_BUILD_ID`, hide internal symbols (`-fvisibility=hidden` + `--gc-sections`), share a single C++ STL runtime (`c++_shared` when multiple `.so` libraries coexist in one module graph), and archive its unstripped companion artifact per release.**

### 4 · 🏗️ How it works internally

```mermaid
flowchart LR
    SRC["C++ (CMake) / Rust (cargo-ndk)"]
    PRE["Prefab Maven AAR (e.g., Oboe Headers + .so)"]
    UNSTRIP["Unstripped .so (Code + DWARF + SHA-1 BuildId)"]
    STRIP["AGP llvm-strip Task"]
    AAB["App Bundle (.aab)"]
    SPLIT["Per-Device ABI Split APK (Tiny Stripped .so)"]
    SYM["Play Console / Crashlytics Symbol Store (Full DWARF)"]

    SRC --> UNSTRIP
    PRE --> UNSTRIP
    UNSTRIP --> STRIP
    STRIP -->|"runtime .so"| AAB
    UNSTRIP -->|"BUNDLE-METADATA debugsymbols"| AAB
    AAB -->|"arm64-v8a user"| SPLIT
    AAB -->|"matched by BuildId"| SYM
```

Understand the three strategic choices in your native build setup:

| Decision Area | Recommended Default | Critical Rule / Nuance |
|---|---|---|
| **ABI Matrix** | **`arm64-v8a` + `x86_64`** (add `armeabi-v7a` *only* if `minSdk` still serves 32-bit-only hardware) | App Bundles generate separate ABI config splits automatically—including `x86_64` adds **0 bytes** to an `arm64-v8a` user's Play Store download while keeping PC/CI emulators fast! |
| **C++ STL (`ANDROID_STL`)** | **`c++_static`** if your app has **exactly one** `.so`; **`c++_shared`** if **two or more** `.so` libraries use C++ | Linking `c++_static` into *two* `.so` libraries that pass `std::string`/`std::vector` or exceptions to each other violates the C++ **One Definition Rule (ODR)**—two separate heap/typeinfo registries collide and corrupt memory (`SIGABRT`)! |
| **C++ vs Rust (`cargo-ndk` + `UniFFI` / `jni-rs`)** | **C++** for thin NDK C-API glue (`AAudio`/`Oboe`, `Vulkan`, `Camera2`); **Rust** for greenfield parsers, crypto, state sync, and cross-platform engines | Rust enforces ownership, lifetimes, and thread safety (`Send`/`Sync`) at compile time with zero GC—**provided** you wrap JNI entry points in `std::panic::catch_unwind` (unwinding across `extern "system"` was UB prior to Rust 1.81 and is a guaranteed `SIGABRT` process abort in Rust 1.81+!). |

### 5 · 💻 Example & 🔍 Step-by-Step Dry-Run Trace

#### Part A — Production `build.gradle.kts` + `CMakeLists.txt` (with Prefab, 16 KB Alignment & `FULL` Symbols)

```kotlin
// app/build.gradle.kts
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.example.nativeaudio"
    compileSdk = 36
    ndkVersion = "28.0.13004108" // Pin exact NDK version across all devs & CI!

    defaultConfig {
        applicationId = "com.example.nativeaudio"
        minSdk = 26
        targetSdk = 36

        ndk {
            // Play Store splits ensure arm64-v8a phones ONLY download arm64-v8a!
            // Keeping x86_64 enables fast native execution on Windows/Linux CI emulators.
            abiFilters += listOf("arm64-v8a", "x86_64")
        }

        externalNativeBuild {
            cmake {
                cppFlags += listOf("-std=c++20", "-Wall", "-Wextra", "-Werror")
                // Use c++_shared whenever Prefab libraries (like Oboe) also use libc++!
                arguments += listOf("-DANDROID_STL=c++_shared")
            }
        }
    }

    buildFeatures {
        prefab = true // Enables consuming C/C++ headers & .so from Maven AARs!
    }

    buildTypes {
        release {
            isMinifyEnabled = true
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro",
            )
            ndk {
                // Strips user-facing .so in split APKs AND bundles full DWARF symbols in .aab!
                debugSymbolLevel = "FULL"
            }
        }
    }

    externalNativeBuild {
        cmake {
            path = file("src/main/cpp/CMakeLists.txt")
            version = "3.22.1"
        }
    }
}

dependencies {
    implementation("com.google.oboe:oboe:1.9.3") // Consumed natively via Prefab!
    implementation("androidx.annotation:annotation:1.9.1")
}
```

```cmake
# app/src/main/cpp/CMakeLists.txt
cmake_minimum_required(VERSION 3.22.1)
project(audiodsp LANGUAGES CXX)

# Resolve Maven AAR native package exposed via AGP Prefab
find_package(oboe REQUIRED CONFIG)
find_library(android-log log)

add_library(audiodsp SHARED
    audiodsp_jni.cpp
)

# Hide all internal C++ symbols by default; enable dead-section garbage collection
target_compile_options(audiodsp PRIVATE
    -fvisibility=hidden
    -fvisibility-inlines-hidden
    -ffunction-sections
    -fdata-sections
)

target_link_options(audiodsp PRIVATE
    -Wl,--gc-sections
    -Wl,--build-id=sha1
    # Explicit 16 KB ELF alignment safeguard (default on NDK r28+, protects NDK r26/r27 builds too)
    $<$<STREQUAL:${ANDROID_ABI},arm64-v8a>:-Wl,-z,max-page-size=16384>
    $<$<STREQUAL:${ANDROID_ABI},x86_64>:-Wl,-z,max-page-size=16384>
)

target_link_libraries(audiodsp PRIVATE
    oboe::oboe
    ${android-log}
)
```

#### Part B — Memory-Safe Alternative in Rust (`jni` crate + `16 KB` Linker Config + Panic Guard)

Compare a classic C++ out-of-bounds / exception-unwinding hazard with a safe Rust JNI implementation (`cargo-ndk`):

```toml
# rust-core/.cargo/config.toml — Guarantees 16 KB ELF alignment for Cargo Android targets!
[target.aarch64-linux-android]
rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384", "-C", "link-arg=-Wl,--build-id=sha1"]

[target.x86_64-linux-android]
rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384", "-C", "link-arg=-Wl,--build-id=sha1"]
```

```rust
// rust-core/src/lib.rs (jni = "0.21") — Safe Rust JNI with panic boundary & bounds-checked slices
use jni::objects::{JByteArray, JClass};
use jni::sys::jint;
use jni::JNIEnv;
use std::panic::{catch_unwind, AssertUnwindSafe};

#[no_mangle]
pub extern "system" fn Java_com_example_crypto_RustChecksum_xorDigest<'local>(
    mut env: JNIEnv<'local>,
    _class: JClass<'local>,
    payload: JByteArray<'local>,
) -> jint {
    // CRITICAL INVARIANT: Unwinding a Rust panic! across non-unwind extern "system" was UB prior to Rust 1.81
    // and is a guaranteed process abort (SIGABRT) in Rust 1.81+! Always wrap JNI entry points in catch_unwind
    // to surface clean Java exceptions via throw_new instead of killing the app process.
    let outcome = catch_unwind(AssertUnwindSafe(|| -> Result<i32, jni::errors::Error> {
        let safe_bytes: Vec<u8> = env.convert_byte_array(&payload)?;
        let mut rolling_hash: u32 = 0x811C_9DC5; // FNV-1a 32-bit offset basis
        for &byte_value in &safe_bytes {
            rolling_hash ^= u32::from(byte_value);
            rolling_hash = rolling_hash.wrapping_mul(0x0100_0193);
        }
        Ok(rolling_hash as i32)
    }));

    match outcome {
        Ok(Ok(digest)) => digest,
        Ok(Err(_jni_err)) => -1, // If an ART exception is already pending, JNI returns safely to Kotlin
        Err(_panic_payload) => {
            let _ = env.throw_new("java/lang/IllegalStateException", "Internal Rust panic caught at JNI boundary");
            -1
        }
    }
}
```

> 💡 **Scaling beyond a handful of functions:** When sharing an entire domain layer in Rust across Android and iOS, prefer **Mozilla `UniFFI`** (`#[derive(uniffi::Record)]`, `#[uniffi::export]`) over hand-writing `Java_...` functions—`UniFFI` auto-generates Kotlin `Closeable` object wrappers, `suspend` coroutine bridges, sealed exception hierarchies, and panic guards automatically!

#### 🔍 Step-by-Step Dry Run (`.aab` Build → Stripping → User Crash → Symbolication Match)

| Step | Build / Runtime Stage | Artifact Size & Sections | `NT_GNU_BUILD_ID` | Why it matters |
|---:|---|---|---|---|
| 1 | Clang/LLD links `libaudiodsp.so` (`arm64-v8a`) | `4.8 MB` (`.text` + `.rodata` + `.debug_info` + `.debug_line`) | `8f3c91a2...` | `-Wl,--build-id=sha1` hashes output sections into a unique binary fingerprint. |
| 2 | AGP `stripReleaseDebugSymbols` runs `llvm-strip` | `184 KB` (`.text` + `.rodata` + `NT_GNU_BUILD_ID` retained; DWARF removed) | `8f3c91a2...` (identical!) | User's `arm64-v8a` split APK shrinks by `96%` with zero runtime overhead. |
| 3 | AGP packages `.aab` (`bundleRelease`) | Copies `4.8 MB` unstripped symbol file into `BUNDLE-METADATA/.../arm64-v8a/libaudiodsp.so.dbg` | `8f3c91a2...` | Play Console ingests debug symbols automatically on AAB upload (and `crashlytics:symbols:upload` sends them to Firebase). |
| 4 | Field crash occurs at `pc 000000000001a4c8` | Tombstone records `libaudiodsp.so (BuildId: 8f3c91a2...)` | `8f3c91a2...` | Play Vitals / Crashlytics looks up `8f3c91a2...` + offset `0x1a4c8` and displays `audiodsp_jni.cpp:74` (including inlined frames!). |

### 6 · ⚠️ Caveats & gotchas
- **The `libc++_shared.so` version skew trap:** If your app packages two prebuilt AARs compiled against *different* NDK versions using `c++_shared`, AGP's `mergeReleaseNativeLibs` must pick **one** `libc++_shared.so`. Because `libc++` maintains backward ABI compatibility (newer `libc++_shared.so` runs code linked against older NDKs, *not* vice-versa!), always ensure your app's `ndkVersion` is **at least as new as** every Prefab/AAR dependency's NDK!
- **Never unwind C++ exceptions *or* Rust panics across `JNIEXPORT` boundaries:** ART's JNI call stub does not understand C++ Itanium ABI exception tables or Rust unwind frames. Throwing an uncaught C++ exception hits `std::terminate()` (`SIGABRT`); letting a Rust `panic!` reach an `extern "system"` boundary was **Undefined Behavior** prior to Rust 1.81 and is a guaranteed process abort (`SIGABRT`) in **Rust 1.81+**. Always catch at the boundary (`try / catch` or `std::panic::catch_unwind`) and translate errors to `env->ThrowNew(...)` so callers receive clean Java exceptions instead of killing the app.
- **`ndk.debugSymbolLevel = "FULL"` feeds Play Console automatically, NOT third-party reporters unless uploaded:** Firebase Crashlytics, Sentry, and Bugsnag require running their Gradle symbol-upload task (e.g., `./gradlew uploadCrashlyticsSymbolFileRelease`) during CI release builds so their servers also hold the `BuildId`-keyed `.dbg` files!

### 7 · 🧠 Misconceptions
- *"Adding `x86_64` to `abiFilters` increases our app download size for Pixel and Galaxy users."* Only if you ship a legacy monolithic universal `.apk`! With **Android App Bundles (`.aab`)**, Google Play slices separate per-ABI config splits—`arm64-v8a` phones download zero bytes of `x86_64`.
- *"Removing `-g` from release C++ flags makes the `.so` smaller."* Clang/CMake `RelWithDebInfo` generates DWARF symbols that `AGP` strips out of the user APK anyway—removing `-g` leaves the stripped `.so` virtually identical in size while **destroying line-number crash symbolication** in production!
- *"Rust completely prevents `SIGSEGV` on Android."* Safe Rust prevents memory-safety bugs *inside safe Rust code*, **not** invalid `unsafe` FFI casts, stale JNI `LocalRef` misuse, missing `16 KB` linker flags, or stack overflows (`SIGSEGV` on the thread stack guard page).

### 8 · ✅❌ Pros & cons
| ✅ Pros of CMake + Prefab + Rust (`UniFFI`) | ❌ Costs |
|---|---|
| Prefab eliminates vendored `.so` blobs in Git and wires CMake targets declaratively | Not every legacy C library publishes Prefab-enabled AARs yet (Conan/vcpkg/source submodule needed) |
| `debugSymbolLevel = "FULL"` gives zero-size-penalty line-level native stack traces | Increases `.aab` upload artifact size on CI (Play enforces separate limits on symbol metadata) |
| Rust eliminates use-after-free, buffer overflows, and data races at compile time | Adds `rustup` + `cargo-ndk` toolchain setup to developer machines and CI containers |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Pin `ndkVersion = "28.x..."` explicitly in `build.gradle.kts` (or convention plugin) | Letting each developer's local Android Studio pick whatever NDK happens to be installed 🔴 |
| Set `-fvisibility=hidden` + `-Wl,--gc-sections` on every C/C++ shared library | Exporting hundreds of internal C++ helper functions in `.dynsym` |
| Use **Rust + `UniFFI`** for new cross-platform business/crypto/parser cores | Writing 15,000 lines of manual `new`/`delete` C++ string/buffer parsing from scratch |
| Archive unstripped `.so` artifacts + upload symbols to Crashlytics/Sentry in CI | Trying to reproduce exact compiler offsets locally weeks after a release |

### 10 · 🔍 How to observe it
- **Verify `NT_GNU_BUILD_ID` presence:** Run `llvm-readelf -n libaudiodsp.so` and check for `Build ID: <40-hex-char SHA-1>`.
- **Audit exported dynamic symbols:** Run `llvm-nm -D --defined-only libaudiodsp.so`—a clean library using `RegisterNatives` and `-fvisibility=hidden` exports **only** `JNI_OnLoad` (plus `JNI_OnUnload` if used)!
- **Measure exact per-ABI user download impact:** Run `bundletool build-apks --bundle=app-release.aab --output=app.apks` followed by `bundletool get-size total --apks=app.apks --dimensions=ABI`.

### 11 · 📚 References
- [Configure CMake — Android Studio NDK Guide](https://developer.android.com/studio/projects/configure-cmake) — official `CMakeLists.txt` and Gradle `externalNativeBuild` wiring.
- [Native dependencies with AGP (Prefab)](https://developer.android.com/build/native-dependencies) — consuming and publishing Prefab packages inside AARs.
- [Android ABIs Guide](https://developer.android.com/ndk/guides/abis) — `arm64-v8a`, `x86_64`, NEON guarantees, and 64-bit requirements.
- [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md) · [22 · Kotlin Multiplatform & Beyond](22-kmp-and-beyond.md)

---

## Tombstones, POSIX Signals, HWASan & GWP-ASan

🟢 **Do this:** read native tombstones from **top to bottom** (`signal` + `fault addr` → `Abort message` → `BuildId`-matched `backtrace`), symbolize with `llvm-symbolizer` / `ndk-stack`, run **HWASan** (or **ASan**) on QA/instrumentation test runs, and enable **GWP-ASan** (`android:gwpAsanMode="always"`) to catch elusive heap bugs in production.

### 1 · In one line
When native code violates hardware memory rules or aborts, the kernel bypasses Kotlin `try / catch` completely and hands your frozen process via `ptrace` to **`crash_dump64`**, which writes a **tombstone** whose `signal`, `si_code`, `fault addr`, and `Abort message` tell you the exact class of bug before you even read a single line of C++.

### 2 · 🌍 Real-world analogy & the problem it solves
> 🌍 **Real-world analogy:** Why can't your own app catch `SIGSEGV` with `try { nativeRender() } catch (t: Throwable)` and show a toast? Because a native memory corruption crash is like **a kitchen gas explosion that just collapsed the restaurant's floor (`corrupted stack pointer or Scudo heap chunk headers`)**. Asking a waiter standing inside that collapsed room to calmly call `malloc()`, format a JSON crash payload, and open an HTTPS socket would trigger a *second* explosion (`deadlock` or `double-fault`)! Instead, the city fire marshal (**Linux kernel → Bionic signal handler → external `crash_dump64` process**) freezes everyone inside the building via `ptrace`, photographs every register and stack frame from **outside the damaged process**, writes a fireproof incident report (**Tombstone** + **`ApplicationExitInfo.REASON_CRASH_NATIVE`**), and demolishes the process cleanly.

| Misread native crash clue | What the tombstone was actually telling you |
|---|---|
| **`fault addr 0x0000000000000018` assumed to be "random memory corruption"** | `0x18` (`24` in decimal) is almost certainly **`nullptr` (`0x0`) + a `24`-byte C++ struct/class field offset** (`session->sampleRate` where `session == nullptr`)! |
| **Staring at `#00 libc.so (abort+164)` in `SIGABRT` and blaming Android Bionic** | `abort()` is just the messenger! Two lines higher, **`Abort message:`** printed the exact verdict (`JNI DETECTED ERROR...` or `scudo: corrupted chunk header`)! |
| **Crash happens inside `malloc` / `free` miles away from the real bug** | Classic **heap buffer overflow** or **use-after-free**: your code scribbled 4 bytes past a buffer 500 ms earlier, and Scudo only noticed when freeing the neighbor chunk—which **HWASan** / **GWP-ASan** catches at the *exact* offending write! |

### 3 · Why it was designed this way
- **The forcing constraint:** POSIX signal handlers (`sigaction`) run in **async-signal-unsafe** context: if a thread faults while holding Scudo's allocator lock or `logd` mutex, calling `malloc()`, `new`, or standard C++ I/O inside the handler **deadlocks the crashing process forever**!
- **The crash-path invariant:** **ART installs signal handlers via `libsigchain` ahead of user native code. When `SIGSEGV` arrives, ART checks the faulting program counter (`pc`): if `pc` lies inside ART-compiled DEX code at a valid implicit null/stack check site, ART synthesizes a managed `NullPointerException` / `StackOverflowError`; if `pc` lies inside native `.so` code, ART chains immediately to Bionic's async-signal-safe `debuggerd` handler, which spawns `crash_dump64` over a socketpair + `ptrace` to snapshot the tombstone safely out-of-process.**

### 4 · 🏗️ How it works internally (Signal Decoder + Sanitizer Matrix)

```mermaid
flowchart TB
    CPU["ARM64 CPU / MMU Fault or abort()"]
    KERN["Linux Kernel Delivers POSIX Signal"]
    SIGC["ART libsigchain Handler Checks Faulting PC"]
    MANAGED["Managed DEX Null-Check Site -> Throws Kotlin NPE"]
    BIONIC["Bionic debuggerd Handler (Async-Signal-Safe)"]
    DUMP["External crash_dump64 Process (ptrace Read)"]
    OUT["/data/tombstones/ + logcat CRASH + ApplicationExitInfo"]

    CPU --> KERN
    KERN --> SIGC
    SIGC -->|"PC in managed DEX check"| MANAGED
    SIGC -->|"PC in native .so / libc"| BIONIC
    BIONIC -->|"socketpair + ptrace"| DUMP
    DUMP --> OUT
```

Decode any native tombstone header in 10 seconds using this **POSIX Signal & Fault Address Decoder**:

| Signal & `code` (`si_code`) | Exact Hardware / OS Meaning | Top 3 Root Causes in Android Apps |
|---|---|---|
| **`SIGSEGV` (`SEGV_MAPERR`)** | Virtual address is **not mapped** in `/proc/<pid>/maps` | 1. Null pointer (`0x0`) or null struct + field offset (`0x0..0xFFF`).<br>2. Reading a `DirectByteBuffer` or `mmap` region *after* `close()` / `munmap()`.<br>3. Wild/uninitialized pointer dereference. |
| **`SIGSEGV` (`SEGV_ACCERR`)** | Virtual page *is* mapped, but **MMU permissions forbid this access** | 1. Writing to `const` string literal / `.rodata` (`R--`).<br>2. Hitting a **GWP-ASan** or stack-overflow `PROT_NONE` guard page!<br>3. Jumping (`pc`) to non-executable heap/stack memory (corrupted vtable / function pointer). |
| **`SIGABRT` (`SI_TKILL` / `SI_QUEUE`)** | Process deliberately called **`abort()`** on itself — **ALWAYS read `Abort message:`!** | 1. **CheckJNI** violation (`pending exception`, `stale LocalRef`, `bad UTF-8`).<br>2. **Scudo / FORTIFY / `-fstack-protector`** detected heap or stack buffer smash.<br>3. Uncaught C++ `throw` (`std::terminate`) or `__android_log_assert` / Rust `panic = "abort"`. |
| **`SIGBUS` (`BUS_ADRALN` / `BUS_ADRERR`)** | Valid virtual mapping, but **bus/physical backing rejected the transfer** | 1. `BUS_ADRALN`: Unaligned `std::atomic` / SIMD instruction on unaligned byte pointer.<br>2. `BUS_ADRERR`: Accessing an `mmap()`ed cache/database file after another thread/process `ftruncate()`d the file shorter! |
| **`SIGILL` (`ILL_ILLOPC`)** | CPU fetched bytes that are **not a legal instruction** | 1. Corrupted function pointer or vtable jumped into random data.<br>2. `.so` compiled with `-march=armv8.4-a` executed on an older ARMv8.0 Cortex-A53 phone.<br>3. Compiler `__builtin_trap()` / UBSan `-fsanitize-trap=...` triggered! |

When a crash is caused by **delayed heap corruption** (the crash site is the innocent victim, not the culprit), choose the right **Sanitizer**:

| Sanitizer | How It Works Under the Hood | CPU / RAM Overhead | Where to Run It |
|---|---|---|---|
| **HWASan** (Hardware-Assisted ASan) | Uses ARM64 **Top-Byte Ignore (TBI)** to store an 8-bit tag in pointer bits `[63:56]` and matches it against 16-byte granule tags on every load/store | ~2× CPU, **~15–35% RAM** | **Local dev & CI QA** on `arm64-v8a` HWASan builds / Android 14+ `wrap.sh` |
| **ASan** (AddressSanitizer) | Redzones around heap/stack objects + `1:8` shadow memory map (`-fsanitize=address` + `wrap.sh`) | ~2× CPU, **~2–3× RAM** | **Debug / QA** on standard retail `arm64-v8a` & `x86_64` devices |
| **UBSan** (UndefinedBehaviorSanitizer) | Compile-time checks for signed overflow, null refs, shift out-of-bounds, alignment (`-fsanitize=undefined`) | ~5–20% CPU, near-zero RAM | **CI test suites** (and lightweight `-fsanitize=bounds -fsanitize-trap=bounds` in **production**!) |
| **GWP-ASan** (Guarded-Page Allocator) | Built into Android 11+ Bionic Scudo: probabilistically places sampled `malloc`/`new` chunks next to `PROT_NONE` guard pages and records alloc/free stacks | **~0% CPU, tiny fixed RAM** | **Production (`release` APK/AAB!)** via `android:gwpAsanMode="always"` |

### 5 · 💻 Example & 🔍 Step-by-Step Annotated Tombstone Walkthrough

Look at a realistic `SIGSEGV` bug alongside its production tombstone, symbolication command, and **GWP-ASan + `ApplicationExitInfo`** production telemetry setup:

```cpp
// fragment
// 🔴 BUGGY: Race / lifecycle order bug — UI calls renderFrame() after releaseEngine() set ptr to nullptr!
struct RenderContext {
    uint64_t frameCounter; // offset 0x00 (8 bytes)
    void* eglSurface;      // offset 0x08 (8 bytes)
    void* shaderProgram;   // offset 0x10 (8 bytes)
    int32_t viewportWidth; // offset 0x18 (4 bytes) <-- 24 bytes from struct base!
    int32_t viewportHeight;// offset 0x1C (4 bytes)
};

void renderFrameBroken(RenderContext* context) {
    // ❌ No null check! When context == nullptr (0x0), reading context->viewportWidth
    // computes address (0x0 + 0x18) = 0x0000000000000018 -> SIGSEGV (SEGV_MAPERR)!
    if (context->viewportWidth <= 0) return;
}
```

Here is the resulting **Android Tombstone** printed to `adb logcat -b crash` and `/data/tombstones/`:

```text
*** *** *** *** *** *** *** *** *** *** *** *** *** *** *** ***
Build fingerprint: 'google/husky/husky:16/BP2A.250605.031/13456789:user/release-keys'
Revision: 'MP1.0'
ABI: 'arm64'
Timestamp: 2026-11-26 11:42:09.418203112+0530
Process uptime: 42s
Cmdline: com.example.nativeaudio
pid: 18420, tid: 18467, name: RenderWorker  >>> com.example.nativeaudio <<<
uid: 10314
tagged_addr_ctrl: 0000000000000001 (PR_TAGGED_ADDR_ENABLE)
signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x0000000000000018
Cause: null pointer dereference
    x0  0000000000000000  x1  0000000000000080  x2  000000741a204000  x3  0000000000000000
    sp  0000007389ffdc10  lr  000000739121a4b0  pc  000000739121a4c8  pst 0000000060001000

backtrace:
      #00 pc 000000000001a4c8  /data/app/~~9kQ.../com.example.nativeaudio-xR2.../base.apk!libaudiodsp.so (BuildId: 8f3c91a2d4e50192b7c6a11099e8d7f6c5b4a321)
      #01 pc 000000000001a4ac  /data/app/~~9kQ.../com.example.nativeaudio-xR2.../base.apk!libaudiodsp.so (BuildId: 8f3c91a2d4e50192b7c6a11099e8d7f6c5b4a321)
      #02 pc 000000000037d210  /apex/com.android.art/lib64/libart.so (art_quick_generic_jni_trampoline+144)
```

Symbolize those hex offsets instantaneously using NDK's **`llvm-symbolizer`** (part of `ndk/28.x.../toolchains/llvm/prebuilt/<host>/bin/`):

```bash
# Pass the UNSTRIPPED .so matching BuildId 8f3c91a2... plus the hex PC offsets from #00 and #01!
llvm-symbolizer \
  --obj=app/build/intermediates/merged_native_libs/release/mergeReleaseNativeLibs/out/lib/arm64-v8a/libaudiodsp.so \
  --demangle --inlines --functions \
  0x1a4c8 0x1a4ac

# Output:
# renderFrameBroken(RenderContext*)
# D:\repo\app\src\main\cpp\renderer.cpp:12:18
# Java_com_example_nativeaudio_NativeRenderer_nativeOnDrawFrame
# D:\repo\app\src\main\cpp\renderer_jni.cpp:47:5
```

Now enable **GWP-ASan in `AndroidManifest.xml`** and harvest native tombstone protobufs on next cold start via **`ApplicationExitInfo`** (Android 12+ / API 31+ provides full structured protobuf tombstones via `traceInputStream`!):

```xml
<!-- AndroidManifest.xml: Opt into zero-overhead sampled Guarded-Page Allocator in production -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:name=".AudioApp"
        android:extractNativeLibs="false"
        android:gwpAsanMode="always">
    </application>
</manifest>
```

```kotlin
// 🟢 Production-Safe: Harvest last native tombstone & GWP-ASan diagnostics on next app launch
package com.example.nativeaudio

import android.app.ActivityManager
import android.app.ApplicationExitInfo
import android.content.Context
import android.os.Build

data class NativeCrashSummary(
    val timestampMillis: Long,
    val statusSignal: Int,
    val description: String,
    val hasTombstoneProtobuf: Boolean,
    val tombstoneByteSize: Int,
)

fun inspectLatestNativeCrash(context: Context): NativeCrashSummary? {
    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.R) return null

    val activityManager = context.getSystemService(ActivityManager::class.java) ?: return null
    val latestNativeExit = activityManager
        .getHistoricalProcessExitReasons(context.packageName, 0, 10)
        .firstOrNull { exitInfo -> exitInfo.reason == ApplicationExitInfo.REASON_CRASH_NATIVE }
        ?: return null

    // On API 31+ (Android 12+), traceInputStream for REASON_CRASH_NATIVE yields a Tombstone Protos stream
    // (defined in AOSP system/core/debuggerd/proto/tombstone.proto, including GWP-ASan alloc/dealloc stacks!)
    val protobufBytes = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
        latestNativeExit.traceInputStream?.use { stream -> stream.readBytes() } ?: ByteArray(0)
    } else {
        ByteArray(0)
    }

    return NativeCrashSummary(
        timestampMillis = latestNativeExit.timestamp,
        statusSignal = latestNativeExit.status, // e.g., 11 = SIGSEGV, 6 = SIGABRT
        description = latestNativeExit.description.orEmpty(),
        hasTombstoneProtobuf = protobufBytes.isNotEmpty(),
        tombstoneByteSize = protobufBytes.size,
    )
}
```

#### 🔍 Step-by-Step Dry Run (Reading the Tombstone Above Like a Staff Engineer)

| Step | Tombstone Line Read | Evidence Extracted | Deduction |
|---:|---|---|---|
| 1 | `ABI: 'arm64'`, `name: RenderWorker` | 64-bit ARM (`8`-byte pointers), crashed on `RenderWorker` thread | Not on Main Thread—suspect concurrent teardown between UI lifecycle and render thread! |
| 2 | `signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x0000000000000018` | Unmapped read/write at exact address `24` (`0x18`), `Cause: null pointer dereference` | First page `0x0000..0x3FFF` is intentionally unmapped; `0x18` = `nullptr` base + `24`-byte struct member offset! |
| 3 | Registers: `x0 0000000000000000` | First AArch64 function argument register `x0` is `0` (`nullptr`) | `renderFrameBroken(RenderContext* context)` received `context == nullptr` in `x0`! |
| 4 | `#00 pc 0001a4c8 ...base.apk!libaudiodsp.so (BuildId: 8f3c...)` | Loaded directly from `base.apk!` (`extractNativeLibs="false"`), offset `0x1a4c8`, `BuildId` present | Verify archived `.so` has `BuildId == 8f3c...`, then run `llvm-symbolizer` on `0x1a4c8`. |
| 5 | `llvm-symbolizer` → `renderer.cpp:12:18` | Points straight to `context->viewportWidth` (at struct byte offset `0x18`!) | Confirmed 100%: guard lifecycle teardown with mutex/atomic handle reset before freeing `RenderContext`! |

### 6 · ⚠️ Caveats & gotchas
- **ARM64 Top-Byte Pointer Tagging (`0xb4000073...`) in Registers & Fault Addresses:** Since Android 11 on `arm64-v8a`, Bionic Scudo sets non-zero tags (such as `0xb4`) in the top byte (`bits [63:56]`) of heap pointers via ARM64 TBI (`PR_TAGGED_ADDR_ENABLE`). Never mask, strip, or pack custom app flags into the top 8 bits of a `malloc`/`new` pointer on Android ARM64: on standard TBI devices, Scudo aborts on `free()` with `Pointer tag for 0x... was truncated` (`SIGABRT`), whereas on hardware **MTE**-enabled devices dereferencing a mismatched tag faults immediately with `SEGV_MTESERR`!
- **Never install raw `signal()` / `sigaction()` handlers without `libsigchain` awareness:** ART relies on intercepting `SIGSEGV` first to implement fast implicit `NullPointerException` checks in compiled Kotlin code! If native third-party crash code overwrites `SIGSEGV` without setting `SA_SIGINFO` and chaining to the previous handler (`old_action.sa_sigaction(sig, info, ucontext)`), innocent Kotlin null checks turn into fatal native `SIGSEGV` crashes!
- **Comparing `BuildId` before trusting symbolized lines is mandatory:** Symbolizing offset `0x1a4c8` against a locally rebuilt `.so` whose `BuildId` differs by even one commit produces plausible-looking, **completely wrong** C++ line numbers! Always confirm `llvm-readelf -n` matches the tombstone's `BuildId`.

### 7 · 🧠 Misconceptions
- *"Enabling `android:gwpAsanMode="always"` slows down every `malloc` like ASan."* **False!** Despite the name, `"always"` means **this app process opts into GWP-ASan sampling on every launch** (instead of process-level coin-flip sampling), while inside the process only a tiny fraction of allocations use the small fixed guard-page pool—keeping CPU overhead effectively **0%** and safe for Google Play production!
- *"`SIGABRT` means a null pointer in C++."* Never: null pointers raise `SIGSEGV`. `SIGABRT` means code explicitly called `abort()` because an invariant check failed—always look for the **`Abort message:`** line in the tombstone or `logcat` right above the register dump.
- *"If `ApplicationExitInfo` reports `REASON_CRASH_NATIVE`, Crashlytics already caught it."* Only if you added and initialized the **Crashlytics NDK** module (`firebase-crashlytics-ndk`); the Java-only Crashlytics SDK installs `Thread.UncaughtExceptionHandler`, which **never runs** on `SIGSEGV` or `SIGABRT`!

### 8 · ✅❌ Pros & cons
| ✅ Pros of Out-of-Process Tombstones + GWP-ASan / HWASan | ❌ Costs |
|---|---|
| `crash_dump64` captures reliable backtraces even when the app's stack or heap is completely smashed | Cannot run custom Kotlin cleanup logic at the moment of a `SIGSEGV` |
| **GWP-ASan** pinpoints production use-after-free & heap overflows with both alloc and free stacks at ~0% CPU cost | Probabilistic sampling means rare bugs need fleet scale (thousands of sessions) to trigger inside the guarded pool |
| **HWASan** catches heap/stack memory corruption deterministically on the first QA test run | Requires `arm64-v8a` hardware/emulator support and ~15–35% extra RAM in debug/QA builds |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Set `android:gwpAsanMode="always"` in `AndroidManifest.xml` and parse `ApplicationExitInfo` tombstones | Guessing for weeks why Scudo `free()` randomly aborts in production |
| Run instrumentation / fuzz tests under **HWASan** or **ASan** (`-fsanitize=hwaddress` / `address`) in CI | Relying on code review alone to spot C++ off-by-one and lifetime bugs 🔴 |
| Enable lightweight UBSan traps (`-fsanitize=bounds -fsanitize-trap=bounds`) on untrusted C++ parsers | Letting an out-of-bounds index silently corrupt adjacent heap state into an exploitable CVE 🔴 |
| Use `llvm-symbolizer --inlines` matched by `BuildId` | Using legacy `addr2line` without verifying `BuildId` (misses inlined C++ templates/lambdas) |

### 10 · 🔍 How to observe it
- **Live crash stream during reproduction:** Run `adb logcat -b crash` to see clean tombstones without application log noise, or `adb bugreport` to pull full `/data/tombstones/` files including open fd tables and memory maps!
- **Stream `logcat` directly through `ndk-stack`:**
  `adb logcat | ndk-stack -sym app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a`
  symbolizes native stack traces live in your terminal the instant a crash occurs!
- **Attach LLDB in Android Studio:** Choose **Run → Edit Configurations → Debugger → Debug Type: Dual (Java + Native)** (or **Native Only**) to set breakpoints simultaneously in Kotlin and C++, inspect registers, and evaluate `watchpoints` on memory addresses being corrupted.

### 11 · 📚 References
- [Diagnose Native Crashes — Android Open Source Project (`source.android.com`)](https://source.android.com/docs/core/tests/debug/native-crash) — definitive guide to every tombstone field, signal code, and common crash classes.
- [GWP-ASan: Zero-Overhead Production Heap Bug Detection (`developer.android.com`)](https://developer.android.com/ndk/guides/gwp-asan) — enabling `gwpAsanMode` and reading allocation/deallocation traces.
- [Hardware-Assisted AddressSanitizer (HWASan) Guide (`developer.android.com`)](https://developer.android.com/ndk/guides/hwasan) — configuring ARM64 pointer-tagging sanitization in CMake/Gradle.
- [AddressSanitizer (ASan) & UndefinedBehaviorSanitizer (UBSan) (`developer.android.com`)](https://developer.android.com/ndk/guides/asan) — QA sanitizer setup with `wrap.sh`.
- [15 · Crashes, ANRs & Observability](15-crash-anr-and-observability.md) · [18 · Security & Privacy](18-security-and-privacy.md)

---

## 🧩 Design patterns in play

```mermaid
classDiagram
    class KotlinCloseablePeer
    class JniOpaqueHandle
    class IndirectRefTable
    class ScopedJniEnvGuard
    class DirectByteBufferArena
    class NativeEngineImpl

    KotlinCloseablePeer --> JniOpaqueHandle : passes jlong / jobject
    JniOpaqueHandle --> IndirectRefTable : resolves moving GC object
    KotlinCloseablePeer --> DirectByteBufferArena : shares off-heap memory
    NativeEngineImpl --> DirectByteBufferArena : SIMD read/write
    NativeEngineImpl --> ScopedJniEnvGuard : RAII attach/detach thread
```

See the companion [Android Design Patterns Guide](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md) for full pattern catalogs across Android subsystems:

| Native / JNI Mechanism | Pattern | Why it qualifies | Participants & Runtime Wiring |
|---|---|---|---|
| Kotlin `Closeable` wrapper + `external fun` glue (`ZeroCopyAudioDsp`) | [Adapter / Bridge](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | Translates idiomatic Kotlin types, exceptions, and `Closeable` lifecycles into C ABI pointers (`jlong` handle + `JNIEnv*`) while allowing the native engine (`C++` vs `Rust`) to vary independently. | Abstraction = Kotlin `Closeable` class · Implementor = C++/Rust struct behind `jlong` handle · Bridge transport = JNI symbol table (`RegisterNatives`). |
| `jobject` / `jclass` / `jweak` Indirect References | [Opaque Handle / Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | C++ holds an immutable indirect token rather than a raw `mirror::Object*` address so ART's moving GC can relocate the real object transparently behind the table. | Client = C++ native code · Proxy/Handle = `jobject` slot key · Directory = `art::IndirectReferenceTable` (Local, Global, Weak Global) · RealSubject = heap object. |
| `ScopedJniEnv` (`AttachCurrentThread` / `DetachCurrentThread`) & `ScopedLocalFrame` | **RAII / Scope Guard** ([Resource Lifecycle](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md)) ✅ canonical | Binds resource acquisition (`AttachCurrentThread` or `PushLocalFrame`) to C++ stack-object construction and guarantees deterministic release in the destructor across every early-return branch. | Guard = stack-allocated `ScopedJniEnv` · Resource = `art::Thread*` attachment (`JNIEnv*`) · Owner = `JavaVM*`. |
| `ByteBuffer.allocateDirect` + `GetDirectBufferAddress` | **Zero-Copy Shared Arena** ([Flyweight / Buffer Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md)) 🟡 approximate | Eliminates per-frame serialization and heap allocation by letting Kotlin and C++ operate on one shared off-heap page-backed memory block. | Owner = Kotlin `ByteBuffer` (`Cleaner`) · Consumer = C++ `float*` / `uint8_t*` · Contract = `ByteOrder.nativeOrder()` + owner liveness. |
| Caching `JNIEnv*` in a C++ Singleton | **Anti-Pattern (Broken Singleton)** 🔴 | Treats a strictly thread-local context (`art::JNIEnvExt`) as a process-wide singleton, causing cross-thread data races and CheckJNI aborts. | Store `JavaVM*` as the process singleton instead, and resolve `JNIEnv*` per thread! |

---

## 🎤 Senior-level questions

- **Q1 · Mid · Why is `jobject` an opaque handle instead of a raw C++ pointer to the Java object in RAM?**
  **A.** Because ART uses concurrent **moving garbage collectors** (`Concurrent Copying` and Android 16+ `Generational Concurrent Mark-Compact`) that relocate live objects to eliminate heap fragmentation while native threads are running in `kNative`. If C++ held a raw memory address, the pointer would dangle the instant GC compacted that region. Instead, `jobject` encodes an entry in an `IndirectReferenceTable`; when GC moves the object, ART updates the pointer inside the table while your C++ handle value remains valid.

- **Q2 · Mid · What is the exact difference between `JavaVM*` and `JNIEnv*`, and what happens if you pass `JNIEnv*` to `std::thread`?**
  **A.** `JavaVM*` represents the process-wide ART runtime (one per app process, thread-safe across all threads). `JNIEnv*` points to `art::JNIEnvExt`, which is bound 1:1 to a single `art::Thread*` and holds that thread's unsynchronized local reference stack and pending-exception slot. Calling `JNIEnv*` methods from another thread mutates another thread's `Thread*` state without locks—triggering an immediate CheckJNI `SIGABRT` in debug or silent heap/IRT corruption (`SIGSEGV`) in release. Always cache `JavaVM*` in `JNI_OnLoad` and call `AttachCurrentThread` (with a `DetachCurrentThread` RAII guard) on the worker thread.

- **Q3 · Mid · Why does `env->FindClass("com/example/MyModel")` succeed inside a normal JNI call, yet fail with `ClassNotFoundException` on a C++ worker thread?**
  **A.** `FindClass` determines which `ClassLoader` to query by inspecting the nearest managed caller frame on the current thread's call stack. Inside `JNI_OnLoad` or a Kotlin-initiated `external fun` call, your app's `PathClassLoader` is on the stack. When a native `pthread`/`std::thread` attaches via `AttachCurrentThread`, its Java call stack is **empty**, so `FindClass` falls back to the **system/bootstrap classloader**, which knows framework classes (`java/lang/String`) but nothing inside your APK. Fix it by resolving the `jclass` inside `JNI_OnLoad` and storing `reinterpret_cast<jclass>(env->NewGlobalRef(localCls))`.

- **Q4 · Mid · Why can't `try { nativeCompute() } catch (t: Throwable)` in Kotlin catch a C++ null pointer dereference?**
  **A.** A C++ null dereference triggers a hardware MMU fault that the Linux kernel delivers as POSIX signal **`SIGSEGV`**. ART's `libsigchain` handler inspects the faulting program counter (`pc`): it synthesizes a Kotlin `NullPointerException` *only* when `pc` matches a managed DEX implicit null-check site. Because `pc` lies inside unmanaged native `.so` machine code with no safe managed stack-unwinding contract, ART chains to Bionic's `debuggerd` signal handler, which snapshots a tombstone via `crash_dump64` and terminates the OS process.

- **Q5 · Senior · Explain the exact math behind Android's move from `4 KB` to `16 KB` memory pages and why old `.so` files fail `dlopen()` on `16 KB` devices.**
  **A.** Increasing page size from `4 KB` (`2^12`) to `16 KB` (`2^14`) reduces Page Table Entries by **4×** (`64 MB` needs `4,096` PTEs instead of `16,384`) and quadruples **TLB reach** per hardware entry, cutting TLB miss walks and minor page faults during cold start, camera, and rendering. Old `.so` binaries linked with `max-page-size=4096` (`LOAD align 2**12`) place `R-X` executable code and `RW-` writable `.data`/`.got` segments closer than `16,384` bytes apart. Because the ARM64 MMU assigns `R/W/X` permissions at whole-page granularity (`16 KB`), Bionic's `linker64` cannot map both segments without violating `W^X` security or `mmap` page-offset congruence, failing with `program alignment (4096) cannot be smaller than system page size (16384)`. In addition, when `extractNativeLibs="false"`, uncompressed `.so` entries inside the APK must be `16,384`-byte zip-aligned (handled automatically by AGP 8.5.1+).

- **Q6 · Senior · A pure-Kotlin team has zero `src/main/cpp` folder, yet Google Play Console blocks their `targetSdk 35+` / `36` release for `16 KB` incompatibility. How does that happen and how do you audit it?**
  **A.** Google Play's `16 KB` requirement (enforced for `targetSdk 35+` starting Nov 1, 2025, with extensions to May 31, 2026, and inherited by all `targetSdk 36+` uploads) scans **every** `.so` in the merged `.aab`—and transitive Maven `.aar` dependencies (ML/barcode SDKs, PDF/map engines, SQLCipher, WebRTC, NDK crash plugins) bundle prebuilt `.so` files even in pure-Kotlin apps (Android 16's `android:pageSizeCompat` runtime backstop does *not* bypass Play upload rejection!). Inspect the release bundle via Android Studio's **APK Analyzer** (Alignment column) or run `llvm-objdump -p <lib>.so | grep LOAD` across every merged `arm64-v8a` and `x86_64` `.so`. Any library reporting `align 2**12` (`4,096` B) instead of `align 2**14` (`16,384` B) identifies the offending AAR that must be upgraded or replaced.

- **Q7 · Senior · Walk through what happens when a Kotlin callback invoked from C++ via `env->CallVoidMethod(...)` throws an exception.**
  **A.** `CallVoidMethod` does **not** throw a C++ exception or unwind the C++ stack. It sets ART's thread-local pending-exception flag and returns control to the very next C++ statement. While an exception is pending (`env->ExceptionCheck() == JNI_TRUE`), the JNI specification forbids calling almost every JNI function except a narrow cleanup allowlist (`ExceptionDescribe`, `ExceptionClear`, `ExceptionOccurred`, `DeleteLocalRef`, `DeleteGlobalRef`, `DeleteWeakGlobalRef`, `PopLocalFrame`, `Release*` array/string/critical functions, and `MonitorExit`). Calling `NewStringUTF` or another `Call*Method` next causes ART CheckJNI to abort the process (`SIGABRT`). C++ must immediately check `ExceptionCheck()`, release native resources, and either `ExceptionClear()` + recover or return directly to Kotlin so the exception propagates naturally.

- **Q8 · Senior · When are `@FastNative` and `@CriticalNative` safe to use, and how can misusing them cause an ANR, `VerifyError`, or register-corruption crash?**
  **A.** Standard JNI transitions the thread from `kRunnable` to `kNative`, releasing the shared ART mutator lock so GC can run concurrently. `@FastNative` and `@CriticalNative` **skip that transition**, keeping the thread in `kRunnable` holding the mutator lock! `@CriticalNative` additionally requires a `static` method with **only primitive parameters/return** (throwing `VerifyError` at class verification if placed on a non-`static` or reference-taking Kotlin method), omits `JNIEnv*` and `jclass` in C++ (silently shifting and corrupting registers if C++ includes them!), and requires explicit `env->RegisterNatives` in `JNI_OnLoad` on `API 26–30` (`Java_...` dynamic lookup works only on `API 31+`, and `API <= 25` ignores the annotation completely). Blocking on I/O, mutexes, or multi-millisecond loops inside either annotation stalls ART GC thread-flip checkpoints and freezes every managed thread until ANR.

- **Q9 · Staff · Production tombstones show `signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x0000000000000020` in `libvideo.so (BuildId: a1b2...)`. How do you diagnose this before even opening the IDE?**
  **A.** First, `SEGV_MAPERR` at tiny positive address `0x20` (`32` decimal) is the classic signature of a **`nullptr` (`0x0`) C++/C struct or class pointer dereferenced at member byte offset `32` (`0x20`)**—not random heap corruption. Second, check register `x0` (often `this` or first pointer parameter on AArch64) in the tombstone register dump—if `x0 == 0x0`, the caller passed null (typically a teardown race where `nativeRelease()` ran on the UI thread while a background worker still called `nativeProcessFrame()`). Third, verify your archived unstripped `libvideo.so` matches `BuildId: a1b2...` via `llvm-readelf -n`, then run `llvm-symbolizer --inlines --obj=libvideo.so <pc>` to pinpoint the exact struct field and inlined call chain.

- **Q10 · Staff · Why must a multi-`.so` C++ Android app use `ANDROID_STL=c++_shared` instead of `c++_static`, and what subtle Gradle/NDK version trap comes with it?**
  **A.** If `libA.so` and `libB.so` both link `c++_static`, each embeds its own private copy of `libc++` globals, allocator metadata, `std::locale` facets, and RTTI/exception type tables—violating the C++ One Definition Rule (`ODR`). Allocating a `std::string` in `libA.so` and freeing/resizing it in `libB.so`, or catching exceptions across them, corrupts heap state or fails `dynamic_cast`. Using `c++_shared` routes all `.so` libraries to a single `libc++_shared.so`. Because `libc++` is **backward-compatible** (newer `libc++_shared.so` supports binaries compiled against older NDKs, *never* older `libc++_shared.so` running newer NDK code!), your app module's `ndkVersion` must be `>=` the NDK version used by every Prefab/AAR dependency in the graph.

- **Q11 · Staff · You are migrating a security-critical media metadata parser from C++ to Rust (`jni-rs` / `UniFFI`). Which three boundary bugs can STILL crash the Android process in Rust if you aren't careful?**
  **A.** (1) **Letting a Rust `panic!` reach an `extern "system"` / `extern "C"` JNI boundary:** Undefined Behavior prior to Rust 1.81 and a guaranteed process abort (`SIGABRT`) in Rust 1.81+—every JNI entry point must wrap work in `std::panic::catch_unwind` (or use `UniFFI`, which wraps calls automatically) and translate panics to clean Java exceptions via `env.throw_new(...)`. (2) **Missing `16 KB` ELF alignment on older Cargo/NDK setups:** unless using NDK r28+ via updated `cargo-ndk` or passing `-C link-arg=-Wl,-z,max-page-size=16384`, `librust_parser.so` gets `align 2**12` and fails `dlopen` on `16 KB` devices. (3) **JNI contract violations:** Rust's borrow checker enforces Rust lifetimes, *not* ART JNI rules—leaking `JObject` local refs inside a 10,000-iteration loop on an attached native thread (`env.with_local_frame(...)` or explicit deletion required!) silently pins and leaks heap objects until JNI return or `DetachCurrentThread` on `API 26+` (and overflows the `512`-slot table on `API < 26`), while calling JNI methods with an ART exception pending still aborts CheckJNI!

- **Q12 · Staff · Intermittent `SIGABRT: scudo: corrupted chunk header` crashes hit 0.08% of production sessions inside random `free()` calls, and you cannot reproduce them in QA. How do you catch the exact root cause?**
  **A.** `corrupted chunk header` inside `free()` means an earlier **heap buffer overflow** or **use-after-free** overwrote Scudo's chunk header checksum; the crash stack shows the innocent `free()`, not the guilty write! Take a two-pronged approach: (1) In CI/QA, run instrumentation and fuzz tests on an **HWASan** (`-fsanitize=hwaddress`) build to catch deterministic overflows immediately; (2) In production, ship `android:gwpAsanMode="always"` on `<application>` in `AndroidManifest.xml` together with `ndk.debugSymbolLevel = "FULL"` and `ApplicationExitInfo` / Play Vitals monitoring. When a sampled allocation hits its `PROT_NONE` guard page or freed page in the field, **GWP-ASan** turns the delayed mystery `SIGABRT` into an immediate `SIGSEGV` tombstone containing **all three symbolized stack traces**: the offending write/read, the original `malloc`/`new`, and the `free`/`delete`!

---

## ✅ Best practices checklist

- 🔴 **Upgrade to AGP `8.5.1+` (or `9.x`) and NDK `r28+`**, and gate CI on `llvm-objdump -p` (`LOAD ... align 2**14`) + `zipalign -c -P 16` across **every** merged `.so` (including transitive AARs!).
- 🔴 **Never hardcode `4096`, `PAGE_SIZE`, `1 << 12`, or `& ~0xFFF`** in C, C++, or Rust—always query `sysconf(_SC_PAGESIZE)` at runtime.
- 🔴 **Boot-test every release candidate on the `16 KB` Android Emulator** (`adb shell getconf PAGE_SIZE` == `16384`) and exercise every flow calling `System.loadLibrary`.
- 🔴 **Never cache `JNIEnv*` across threads**—cache `JavaVM*` in `JNI_OnLoad` and attach native threads via an **RAII guard** that guarantees `DetachCurrentThread()` before pthread exit.
- 🔴 **Resolve `FindClass` inside `JNI_OnLoad`** and promote `jclass` references with `NewGlobalRef` so native worker threads never hit bootstrap-classloader `ClassNotFoundException`.
- 🔴 **Bound local references inside every C++ / Rust loop** using `env->DeleteLocalRef(...)` or `PushLocalFrame` / `PopLocalFrame` (`env.with_local_frame` in Rust) so batches never silently pin heap objects until return/`DetachCurrentThread` (`API 26+` OOM), overflow `API < 26`'s `512`-slot cap, or exceed the 16-slot JNI spec guarantee.
- 🔴 **Check `env->ExceptionCheck()` immediately after every `Call*Method` / `NewObject` / `NewString*`**, and clear pending exceptions before `DetachCurrentThread()` so CheckJNI never aborts thread teardown.
- 🔴 **Annotate every Kotlin/Java class, callback method, constructor, and field looked up from native code with `@androidx.annotation.Keep`**—keep `RuntimeInvisibleAnnotations` for `@CriticalNative`/`@FastNative`, and verify survival in R8 `seeds.txt`.
- 🔴 **Always call `.order(ByteOrder.nativeOrder())`** on every `ByteBuffer.allocateDirect(...)` shared with C++/Rust, and keep the Kotlin `ByteBuffer` strongly reachable for as long as native code holds `GetDirectBufferAddress`.
- 🔴 **Never let C++ exceptions or Rust panics cross `JNIEXPORT` / `extern "system"`** (`SIGABRT` via `std::terminate` in C++ and in Rust 1.81+; UB in Rust `< 1.81`)—catch via `try/catch` or `std::panic::catch_unwind` and surface clean Java exceptions with `env->ThrowNew(...)`.
- 🟠 **Batch JNI work coarsely** over `DirectByteBuffer` or `GetByteArrayRegion`; never call `external fun` per sample/pixel inside a hot loop.
- 🟠 **Reserve `@FastNative` and `@CriticalNative` strictly for sub-microsecond, non-blocking functions**, register `@CriticalNative` explicitly via `RegisterNatives` in `JNI_OnLoad` whenever supporting `API 26–30`, and ensure `@JvmStatic` primitive-only Kotlin signatures match C++ (no `JNIEnv*` or `jclass`).
- 🟠 **Promote `jweak` (`NewWeakGlobalRef`) atomically via `env->NewLocalRef(weakRef)`** and null-check the resulting local ref—never rely on a racy `IsSameObject(weakRef, nullptr)` check before calling a method!
- 🟠 **Pass strings containing emojis / arbitrary Unicode via UTF-16 (`NewString`) or UTF-8 `ByteArray`**, never raw 4-byte UTF-8 into Modified-UTF-8 `NewStringUTF`.
- 🟠 **Set `ndk.debugSymbolLevel = "FULL"` on `release` builds**, keep `-Wl,--build-id=sha1`, archive unstripped `.so` binaries per tag, and upload symbols to Crashlytics/Sentry in CI.
- 🟠 **Use `ANDROID_STL=c++_shared`** whenever two or more `.so` libraries in your app use C++, and pin `ndkVersion` to `>=` every Prefab dependency's NDK.
- 🟠 **Include `arm64-v8a` and `x86_64` in App Bundle builds** so Windows/Linux CI emulators run native tests at hardware speed with zero download size penalty for ARM phone users.
- 🟢 **Enable `android:gwpAsanMode="always"` in `AndroidManifest.xml`** to catch production use-after-free and heap buffer overflows with near-zero CPU overhead.
- 🟢 **Run QA / CI native test suites under HWASan or ASan + UBSan**, and enable `-fvisibility=hidden` + `-Wl,--gc-sections` on every CMake target.
- 🟢 **Prefer Rust (`Mozilla UniFFI` / `cargo-ndk`)** for new cross-platform parsers, cryptography, and state engines where C++ manual memory management offers no hardware API advantage.

---

**Previous:** [← 28 · Media Playback, ExoPlayer & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) · **Index:** [README](README.md) · **Next:** [30 · Custom Graphics, AGSL Shaders, CameraX & BLE/NFC →](30-graphics-shaders-camera-and-connectivity.md)
