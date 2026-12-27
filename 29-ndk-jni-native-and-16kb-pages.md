# 29 · NDK, JNI, Native C++ & 16 KB Memory Pages

> Kotlin runs inside a system that checks your work: it frees memory for you, keeps you inside your arrays and turns mistakes into exceptions. C and C++ run without it. This chapter calls one C function from Kotlin, looks at everything that crosses between the two worlds, and then reads the crash that follows when something goes wrong on the other side.

You need Kotlin ([01](01-kotlin-language-deep-dive.md)), a first idea of threads ([13](13-concurrency-and-background-work.md)) and of the Gradle build ([16](16-gradle-build-r8-delivery.md)). You do not need to know C. The few lines used in the opening are explained as they come; the later sections use C++ and assume you can read it slowly.

1. **Start here:** [one C function, what crosses, what breaks, and one crash read line by line](#-beginner-mental-model--60-second-intuition).
2. **The boundary:** [JNI internals: references, threads, exceptions, R8](#jni-internals-javavm-jnienv-references-threads--r8) · [When native code is worth it](#when-native-code-wins-and-when-jni-makes-it-slower)
3. **Shipping it:** [CMake, Prefab, processor types & Rust](#native-build-pipeline-cmake-prefab-abi-splits--rust) · [16 KB memory pages](#16-kb-memory-page-architecture--migration)
4. **When it crashes:** [Tombstones, signals & memory checkers](#tombstones-posix-signals-hwasan--gwp-asan)

For looking things up later: [Exercises](#exercises) · [Precise definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1 and exercises 1 to 3. If your app is pure Kotlin and you came because Google Play complained about 16 KB pages, go straight to [that section](#16-kb-memory-page-architecture--migration); it explains itself. Read the rest when you own native code.

Checked in December 2026 with NDK r30 (the current long-term version), AGP 9.5 and the documentation for Android 17. The complete C, C++ and Kotlin samples and the CMake file were compiled with that NDK for `arm64-v8a` and with Kotlin 2.5.0; the Rust and Gradle samples were only read against their documentation. Nothing was run on a device for this edition, and the crash reports are examples written to show the format, not recordings.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### Call one C function

Kotlin adds two numbers perfectly well. We will let C do it anyway, because a function this small lets you see the crossing and nothing else.

You need two source files, a file of build instructions, and a few lines in the Gradle file. First the Kotlin side, which *declares* the function without a body:

```kotlin
package com.example.hello

object NativeMath {
    init { System.loadLibrary("hello") }          // load libhello.so

    external fun add(a: Int, b: Int): Int         // the body is somewhere else
}
```

`external` tells the compiler that the body is native code. Now the body, in C, in `app/src/main/cpp/hello.c`:

```c
#include <jni.h>

JNIEXPORT jint JNICALL
Java_com_example_hello_NativeMath_add(JNIEnv *env, jobject thiz, jint a, jint b) {
    return a + b;
}
```

Then the build instructions, `app/src/main/cpp/CMakeLists.txt`, and the lines in the module's build file that point to them:

```cmake
cmake_minimum_required(VERSION 3.22.1)
project(hello C)
add_library(hello SHARED hello.c)      # makes libhello.so
```

```kotlin
// app/build.gradle.kts
android {
    ndkVersion = "30.0.16248370"
    externalNativeBuild { cmake { path = file("src/main/cpp/CMakeLists.txt") } }
}
```

`NativeMath.add(2, 3)` gives 5. (Keep the numbers small. When a sum is too large for an `Int`, Kotlin wraps around to a negative number, while in C the result of such an addition is undefined: anything may happen.) Several things were just used that have names:

- The **NDK** (*Native Development Kit*) is the set of tools that compiles C and C++ for Android. **CMake** is the program that reads the build instructions.
- The result is a **shared library**, a file ending in `.so`. It contains instructions for the processor itself. A phone and an emulator on a PC have different processors, so the library is built once for each type. A processor type, together with its rules for passing arguments, is called an **ABI**; phones today use `arm64-v8a`.
- The rules for calling between Kotlin and C are **JNI**, the *Java Native Interface*. The long name `Java_com_example_hello_NativeMath_add` is one of its rules: package, class and method, joined by underscores. It is how the two sides find each other.

If the name is wrong, everything compiles and the first call fails:

```text
java.lang.UnsatisfiedLinkError: No implementation found for int
com.example.hello.NativeMath.add(int, int) (tried Java_com_example_hello_NativeMath_add
and Java_com_example_hello_NativeMath_add__II)
```

Read that message literally. It lists the names it looked for, and you compare them with yours. Renaming the Kotlin class or package breaks the link in the same way.

### What crosses the boundary

The C function has two parameters that Kotlin did not send. `thiz` is the Kotlin object the method was called on. `env` is a table of functions with which C can ask the Android runtime for things. You will need it as soon as the argument is not a plain number.

**Numbers are copied.** A Kotlin `Int` arrives as a `jint`, a `Long` as a `jlong`. Nothing can go wrong with a copy.

**Objects do not cross.** Suppose we want to count the spaces in a text. `NativeMath` gets a second line, `external fun countSpaces(text: String): Int`, and `hello.c` a second function:

```c
JNIEXPORT jint JNICALL
Java_com_example_hello_NativeMath_countSpaces(JNIEnv *env, jobject thiz, jstring text) {
    const char *chars = (*env)->GetStringUTFChars(env, text, NULL);   // ask for the letters
    if (chars == NULL) return 0;                                      // no memory: give up

    int spaces = 0;
    for (const char *p = chars; *p != '\0'; p++) {                    // walk to the end mark
        if (*p == ' ') spaces++;
    }

    (*env)->ReleaseStringUTFChars(env, text, chars);                  // give them back
    return spaces;
}
```

`text` is not the text. It is a **reference**, a sort of numbered ticket, and only `env` can turn it into letters. In C, `const char *` is a *pointer*: the address in memory where the first letter stands. `GetStringUTFChars` usually makes a copy of the letters for you and returns its address, and `ReleaseStringUTFChars` frees that copy.

Why a ticket and not the address of the real object? Android's runtime, **ART**, has a **garbage collector** that frees unused Kotlin objects and, to avoid gaps, *moves* the others. An address that was right a moment ago would then point at something else. The ticket stays right, because ART keeps the table that says where each object is now.

So a call costs more than it looks: the crossing itself, about a tenth of a microsecond, plus whatever must be copied. For `add` that is far more than the addition. Native code pays when much work is done per crossing.

### Four things that go wrong

In each of these the Kotlin code is innocent and the compiler says nothing.

**1. A ticket kept too long.** To save time, someone stores the text for the next call:

```c
static jstring saved;
...
saved = text;          /* wrong */
```

A normal ticket, a **local reference**, is valid only until this native call returns. On the next call `saved` is a ticket for nothing. In a debug build ART notices and stops the app with a message that begins `JNI DETECTED ERROR IN APPLICATION`. To keep an object, ask for a **global reference** with `NewGlobalRef`, and give it back with `DeleteGlobalRef`. If you forget the second step, the object can never be freed.

**2. The wrong thread.** `env` belongs to the thread that made the call. If C starts a thread of its own and hands it this `env`, the two threads write into the same private notes. What may be shared is the **`JavaVM`**, the runtime as a whole; the new thread asks it for an `env` of its own (`AttachCurrentThread`) and says goodbye before it ends (`DetachCurrentThread`).

**3. Memory nobody frees.** C asks for memory with `malloc` and must return it with `free`. An image filter that takes 4 MB per picture and forgets has lost 400 MB after a hundred pictures. The Kotlin memory graph shows nothing, because this memory is not Kotlin's.

**4. Writing past the end.** An array of four numbers has the positions 0 to 3. In Kotlin, writing to position 4 throws. In C it writes into whatever comes next in memory, and the program goes on. Perhaps it crashes a minute later, in code that did nothing wrong. This is the hardest kind of bug in this chapter, and there are tools made for it.

### Read a native crash

Here is a small example that crashes. C keeps a structure for a picture, and Kotlin holds its address as a `Long`, which is the usual way to let Kotlin own something native. Such a number is called a **handle**. The declaration in Kotlin is `external fun width(handle: Long): Int`, and in C:

```c
#include <stdint.h>

typedef struct {
    int64_t created;    /* 8 bytes, at distance 0 from the start */
    int32_t width;      /* 4 bytes, at distance 8  */
    int32_t height;     /* 4 bytes, at distance 12 */
} Picture;

JNIEXPORT jint JNICALL
Java_com_example_hello_NativeMath_width(JNIEnv *env, jobject thiz, jlong handle) {
    Picture *picture = (Picture *) (intptr_t) handle;   /* number back to address */
    return picture->width;
}
```

A screen closes, sets its handle to 0, and one late call to `width(0)` arrives. The app disappears. A `try`/`catch` around the call does not help, because no exception was thrown: the processor was told to read an address that does not exist, and the system ended the process. What remains is a report called a **tombstone**, which you find in Logcat under the tag `DEBUG`. Shortened, it looks like this:

```text
pid: 18420, tid: 18420, name: example.hello  >>> com.example.hello <<<
signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x0000000000000008
Cause: null pointer dereference
backtrace:
  #00 pc 0000000000000a2c  .../libhello.so (Java_com_example_hello_NativeMath_width+8)
  #01 pc 0000000000384a70  .../libart.so (art_quick_generic_jni_trampoline+144)
```

Read it from the top.

1. **What happened?** `SIGSEGV` means the program touched memory it may not touch. `SEGV_MAPERR` adds: nothing is there at all.
2. **Where was it reaching?** `fault addr 0x8` is the address, 8. Real objects have huge addresses, so a tiny one nearly always means *zero plus a small distance*. Something was at address 0, and the code wanted the part 8 bytes in. In our structure that is `width`. The report points at the field. Step 4 confirms it.
3. **Who did it?** Frame `#00` is the function that was running, in our library. Frame `#01` is ART calling it. If `#00` had been inside `libc.so`, we would look down the list for the first frame of our own.
4. **Which line?** `pc 0xa2c` is a place in the library. A release library has no line numbers, but the build keeps a second copy that does. A tool from the NDK turns one into the other:

```bash
llvm-symbolizer --obj=path/to/unstripped/libhello.so 0xa2c
```

It answers with a function, a file and a line. The copy must come from the *same* build, or the answer will be wrong and look right.

The repair is not `if (picture == NULL) return 0` alone. That stops this crash and hides the question: why was a closed screen still calling? Find the late caller, and keep the check as a second line of defence.

You now have the outline of the whole chapter: a crossing with rules, a library that must fit the phone, and a report to read when it goes wrong.

```mermaid
flowchart LR
    K["Kotlin<br/>external fun"] -->|"numbers: copied<br/>objects: a reference"| J["JNI<br/>env"]
    J --> C["C / C++ in a .so"]
    C -->|"ask for letters, call methods"| J
    C -->|"touches a bad address"| S["The system stops<br/>the process"]
    S --> T["Tombstone<br/>signal, address, frames"]
```

### Should you write native code at all?

Usually not. ART already turns busy Kotlin code into processor instructions. Native code is right when you need a library that exists only in C or C++, when large amounts of numbers must be worked through per call (sound, pictures, machine learning), or when sound must arrive on time without a pause from the garbage collector. It is wrong for JSON, screens and "making the app faster" in general. The price is a separate build for each processor type, crashes that end the process, and memory you manage yourself.

### Where to go for your problem

| Symptom or goal | Section | The rule to remember |
|---|---|---|
| `JNI DETECTED ERROR IN APPLICATION`, or `ClassNotFoundException` on a C++ thread | [JNI internals](#jni-internals-javavm-jnienv-references-threads--r8) | An `env` belongs to one thread, a local reference to one call |
| The C++ version is slower than the Kotlin one | [When native wins](#when-native-code-wins-and-when-jni-makes-it-slower) | Cross once with a lot of data |
| Crash reports show `pc 0001a4c8` and no file name | [Build pipeline](#native-build-pipeline-cmake-prefab-abi-splits--rust) | Keep the copy with symbols for every release |
| Google Play warns about 16 KB, or `program alignment (4096) cannot be smaller than system page size (16384)` | [16 KB pages](#16-kb-memory-page-architecture--migration) | Check every `.so` in the finished app, including those from libraries |
| `SIGSEGV` or `SIGABRT` in your crash reports | [Tombstones](#tombstones-posix-signals-hwasan--gwp-asan) | Read the signal, the address and the abort message before the code |

---

## JNI Internals: JavaVM, JNIEnv, References, Threads & R8

The opening showed four faults with one line each. This section shows the rules behind them, and then a piece of code that keeps them all. The example is one that real apps have: C++ runs its own thread, reads a sensor, and calls a Kotlin listener for every packet. The direction is now reversed. *C++ calls Kotlin*, from a thread that Kotlin did not start.

To call a Kotlin method, C++ needs three things: the object, the class, and a **method ID**, a number that ART gives for a name and a **signature**. A signature describes the parameters and the result in a short code. `(ILjava/lang/String;)V` reads: takes an `Int` (`I`) and a `String` (`L…;` around the class name), returns nothing (`V`).

```cpp
// fragment
jclass cls = env->GetObjectClass(listener);
jmethodID onPacket = env->GetMethodID(cls, "onSensorPacket", "(ILjava/lang/String;)V");
env->CallVoidMethod(listener, onPacket, 42, label);
```

(In C++ you write `env->Function(...)`, in C `(*env)->Function(env, ...)`. They do the same.)

Each of the three lines hides a condition. The object must be a reference that is valid *now, on this thread*. The class lookup must know your app's classes. And the method must still have that name in the release build.

### 1 · In one line
🟢 Look up classes and methods once, in `JNI_OnLoad`, the function Android calls when the library is loaded. Give every thread its own `env`. Delete local references inside loops. Check for a Kotlin exception after every call into Kotlin. Mark what C++ calls with `@Keep`.

### 2 · 🌍 Real-world analogy & the problem it solves
Think of a cloakroom. You hand in a coat and get a numbered ticket; the staff may move the coat to another hook, and the ticket still finds it. That is a reference. A local reference is a ticket for this evening only, and it is written on the pad of *one* attendant, your thread. A global reference is good until you hand it back. The picture ends there: a cloakroom loses nothing if you forget your ticket, while an object with a forgotten global reference stays in memory for good.

Five faults follow from the rules, and they cause most JNI crashes:

| The 5 Classic JNI Traps | Exact Crash / Symptom in Production |
|---|---|
| **Trap 1 · Caching `JNIEnv*` across threads** | `FORTIFY` / CheckJNI `SIGABRT`: `JNI ERROR (app bug): accessed stale Local ...` or release-only `SIGSEGV` inside `libart.so`. |
| **Trap 2 · Calling `FindClass` on a native `pthread` / `std::thread`** | `java.lang.ClassNotFoundException: Didn't find class "com.example.MyBridge" on path: DexPathList[[directory "."]...]`. |
| **Trap 3 · Leaking Local Refs inside a C++ loop** | On `API 26+` (unlimited local refs), **silently pins and leaks heap objects** until JNI return or `DetachCurrentThread` (`OutOfMemoryError` on worker pthreads); on `API < 26`, `JNI ERROR (app bug): local reference table overflow (max=512)`. |
| **Trap 4 · Ignoring pending Java exceptions in C++** | `JNI DETECTED ERROR IN APPLICATION: JNI CallVoidMethodV called with pending exception ...` (`SIGABRT`). |
| **Trap 5 · R8 stripping/renaming JNI callback targets** | Debug works; `release` crashes with `java.lang.NoSuchMethodError` or `NoSuchFieldError` on `GetMethodID`. |

### 3 · Why it was designed this way
- **The forcing constraint:** Android itself uses JNI everywhere: drawing, databases and pictures all cross it, many thousands of times a second. A lock on every small call would cost too much, so each thread has private data that needs no lock. For the same reason a Kotlin exception does not unwind the C++ functions above it; that would need machinery both languages agree on. It only sets a flag, and C++ must look.
- **The five invariants:**
  1. **Thread-Locality Invariant:** Each `JNIEnv*` points to `art::JNIEnvExt`, owned 1:1 by a single `art::Thread*`. Zero locking is performed on its local state; only `JavaVM*` (`art::JavaVMExt`) is synchronized for cross-thread `GetEnv` / `AttachCurrentThread`.
  2. **ClassLoader Walk Invariant:** `env->FindClass(name)` inspects the nearest managed caller frame on the current thread's stack to choose its `ClassLoader` (`PathClassLoader` during `JNI_OnLoad` or an `external fun` call; **system classloader** when attached from a pure native thread with zero Java frames).
  3. **Scoped Local Frame Invariant:** Every JNI call returning a reference (`jobject`, `jstring`, `jclass`, `jarray`) registers a strong GC root in the current thread's local frame. The JNI specification guarantees only **16** local reference slots per frame (`EnsureLocalCapacity` / `PushLocalFrame`); `API < 26` enforced a fixed `512`-slot cap (`JNI ERROR (app bug): local reference table overflow (max=512)`), whereas starting in **Android 8.0 (`API 26+`)**, ART supports unlimited local references—meaning a 10,000-iteration loop on an attached native `pthread` **silently pins and leaks heap objects until the native call returns or `DetachCurrentThread` runs** unless `DeleteLocalRef` or `PopLocalFrame` frees them. Slots never auto-pop at C++ `}` block scope.
  4. **Explicit Exception Flag Invariant:** Kotlin exceptions set `Thread::tlsPtr_.exception` and return a zero/null sentinel to C++ without running C++ `throw`. While `ExceptionCheck() == JNI_TRUE`, calling almost any JNI function outside the cleanup allowlist (`ExceptionDescribe`, `ExceptionClear`, `ExceptionOccurred`, `DeleteLocalRef`, `DeleteGlobalRef`, `DeleteWeakGlobalRef`, `PushLocalFrame`, `PopLocalFrame`, `ReleaseString*`, `Release*ArrayElements`, `ReleasePrimitiveArrayCritical`, `MonitorExit`) is a fatal contract violation.
  5. **R8 cannot see into C++:** R8 traces bytecode references from `AndroidManifest.xml` and `-keep` seeds. `GetMethodID(cls, "onPacket", "([B)V")` is an opaque ASCII literal inside `.rodata` of `libnet.so`—invisible to R8 unless explicitly anchored with `@Keep` or `-keepclassmembers`.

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

Two rules about lifetimes are easy to miss:

- **`jmethodID` and `jfieldID` are metadata pointers, NOT `jobject` handles:** Never pass a `jmethodID` to `NewGlobalRef` (it won't even compile cleanly without UB casts). A `jmethodID` (`ArtMethod*` or index) remains valid for as long as its defining `ClassLoader` stays alive—which is guaranteed once you hold a `NewGlobalRef` to the `jclass`.
- **Safely promoting `jweak` (`NewWeakGlobalRef`):** Never write `if (!env->IsSameObject(weakListener, nullptr)) { env->CallVoidMethod(weakListener, ...); }`. Between `IsSameObject` returning `false` and `CallVoidMethod` starting, concurrent GC can sweep the weakly referenced object. Always atomically promote first:
  `jobject strongLocal = env->NewLocalRef(weakListener);`
  If `strongLocal != nullptr`, the object is now strongly pinned in your local frame until `env->DeleteLocalRef(strongLocal)`.

### 5 · 💻 Example & 🔍 Step-by-Step Dry-Run Trace

First a version with all five faults. It looks reasonable, and it would pass a review by someone new to JNI:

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

Now the same job done safely. One C++ idea needs explaining. The class `ScopedJniEnv` attaches the thread in its constructor and detaches it in its destructor, and C++ runs a destructor whenever a function is left, by any `return`. Tying a clean-up to an object's life like this is called **RAII**, *resource acquisition is initialisation*. It is C++'s answer to Kotlin's `use { }`.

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
        .also { check(it != 0L) { "Native session could not be started" } }

    // Never call close() from inside the listener: the worker would wait for itself.
    @Synchronized // two callers must not free the same worker twice
    override fun close() {
        val activeHandle = sessionHandle
        if (activeHandle != 0L) {
            nativeStopSession(activeHandle)
            sessionHandle = 0L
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
#include <exception>
#include <new>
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

    auto* worker = new (std::nothrow) TelemetryWorker(); // nullptr instead of a C++ exception
    if (worker == nullptr) return 0L;
    // ✅ Promote thread-local jobject to a cross-thread GlobalRef and verify allocation succeeded!
    worker->listenerGlobalRef = env->NewGlobalRef(listener);
    if (worker->listenerGlobalRef == nullptr) {
        delete worker;
        return 0L;
    }
    try {
        worker->workerThread = std::thread(runWorkerLoop, worker);
    } catch (const std::exception&) { // no thread or no memory: must not leave this function as C++
        env->DeleteGlobalRef(worker->listenerGlobalRef);
        delete worker;
        env->ThrowNew(env->FindClass("java/lang/IllegalStateException"), "Cannot start worker thread");
        return 0L;
    }
    return reinterpret_cast<jlong>(worker);
}

extern "C" JNIEXPORT void JNICALL
Java_com_example_telemetry_NativeTelemetrySession_nativeStopSession(
        JNIEnv* env,
        jclass /*clazz*/,
        jlong sessionHandle) {
    auto* worker = reinterpret_cast<TelemetryWorker*>(sessionHandle);
    if (worker == nullptr) return;

    if (worker->workerThread.get_id() == std::this_thread::get_id()) {
        env->ThrowNew(env->FindClass("java/lang/IllegalStateException"), "close() called from the listener");
        return;
    }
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
| 5 | `CallVoidMethod(..., 0, tagString)` succeeds; `DeleteLocalRef(tagString)` | Worker (`kNative` ↔ `kRunnable`) | `2` | `1 → 0` | `false` | `DeleteLocalRef` reclaims slot immediately; 10,000 iterations never exceed `1` active slot. |
| 6 | Iteration `1`: Kotlin `onSensorPacket` throws `IllegalStateException` | Worker returns to C++ (`kNative`) | `2` | `1 → 0` (`DeleteLocalRef` allowed) | **`true`** | C++ stack does not unwind; `DeleteLocalRef` is legal while exception pending; `ExceptionCheck()` logs & clears. |
| 7 | `runWorkerLoop` exits `~ScopedJniEnv()` | Worker detaches (`DetachCurrentThread`) | `2` | `0` | `false` | ART cleans up `art::Thread*` before OS pthread terminates (no orphan-thread `SIGABRT`). |
| 8 | Kotlin `session.close()` → `nativeStopSession` | Caller Thread (`kNative`) | `2 → 1` (`listenerGlobalRef` deleted) | `0` | `false` | Worker joined first, then `DeleteGlobalRef` releases `listener` for GC collection. |

### 6 · ⚠️ Caveats & gotchas
- **Deadlock hazard during `join()` if Kotlin `close()` runs on the Main Thread while the worker calls back to Main Thread synchronously:** In `nativeStopSession`, `workerThread.join()` blocks until the C++ worker exits. Never have the C++ worker block synchronously waiting for the UI thread (`CountDownLatch` / synchronous main-dispatcher call) while the UI thread calls `close()`, or both threads deadlock into a 5-second ANR.
- **Android 17 no longer lets native code change constants.** In an app that targets API 37, calling a function such as `SetStaticLongField()` on a `static final` field ends the app. Old libraries that patched constants must be updated. From the same target, every file you load with `System.load(path)` must be marked read-only first, or it fails with `UnsatisfiedLinkError`; `System.loadLibrary` with a library from your app is not affected.
- **`NewStringUTF` expects Modified UTF-8, NOT standard UTF-8 for emojis (`4-byte` supplementary characters):** JNI's 1997 Modified UTF-8 encodes null (`\0`) as `0xC0 0x80` and supplementary Unicode code points (`U+10000+`, such as `🚀`) as surrogate pairs (`6` bytes) rather than standard 4-byte UTF-8 (`0xF0 ...`). Passing raw 4-byte UTF-8 emojis from C++/Rust into `NewStringUTF` triggers CheckJNI `input is not valid Modified UTF-8: illegal start byte 0xf0` (`SIGABRT`). For arbitrary UTF-8 with emojis, pass UTF-16 (`NewString(const jchar*, jsize)`) or pass raw UTF-8 bytes (`ByteArray`) and decode in Kotlin (`decodeToString()`).
- **Attaching/detaching inside a per-task C++ thread pool is expensive:** Calling `AttachCurrentThread` + `DetachCurrentThread` *on every tiny task* allocates and destroys a Java `Thread` peer object each time. Attach once when a long-lived pool thread starts (or use `AttachCurrentThreadAsDaemon` for background daemon threads that should not block JVM/runtime shutdown), and register a `pthread_key_create` thread-local destructor to call `DetachCurrentThread` once when the pool thread finally terminates.

### 7 · 🧠 Misconceptions
- *"Because `external fun` is kept by default ProGuard rules, R8 won't break my JNI code."* Default AGP rules keep `native` methods going **Kotlin → C++**, NOT normal Kotlin methods, constructors, or fields called **C++ → Kotlin** via `GetMethodID` / `GetFieldID`. Those **always** require `@Keep` or explicit `-keepclassmembers` rules.
- *"`PushLocalFrame` is unnecessary on Android 8.0+ (`API 26+`) because ART removed the 512-slot local ref limit."* Removing `API < 26`'s fixed `512`-slot crash turned sloppy loops into **silent heap-pinning memory leaks**. If a single JNI call or attached native `pthread` loops over `10,000` database rows or sensor packets creating `jobject`s without calling `DeleteLocalRef` or `PushLocalFrame(16)` / `PopLocalFrame(nullptr)` inside the loop body, every single object stays strongly pinned in ART's heap until the native frame returns or `DetachCurrentThread` runs—causing `OutOfMemoryError` while violating the portable 16-slot JNI spec guarantee.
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
| Generate exact JNI type descriptors with `javap -s MyClass.class` (or use `UniFFI`) | Hand-typing `(Ljava/lang/String;I)Z` from memory (forgetting `;` aborts at runtime) |

### 10 · 🔍 How to observe it
- **CheckJNI (enabled automatically in `debuggable` apps and emulators):** On an ordinary phone, `adb shell setprop debug.checkjni 1` turns it on for every app started afterwards, until the next reboot (on a rooted one, set `dalvik.vm.checkjni` to `true` and restart the runtime), to catch stale local refs, bad UTF-8, wrong thread `JNIEnv*`, and pending-exception violations immediately.
- **Inspect live Global & Weak JNI Refs + Native C++ Heap:** (`adb shell dumpsys meminfo` does *not* list JNI globals) Send `SIGQUIT` to your debuggable app with `adb shell run-as <package> kill -3 <pid>`, take an `adb bugreport`, and look in its ART dump under `FS/data/anr/` for the line `JNI: CheckJNI is on; globals=... (plus ... weak)`. Or capture a heap dump in **Android Studio Memory Profiler** and filter **JNI Roots** to see every managed object pinned by `NewGlobalRef` / `LocalRef`. For native `malloc`/`new` leaks outside ART's heap, record a **Perfetto `heapprofd`** native memory trace.
- **Verify R8 keep coverage before shipping:** Inspect `app/build/outputs/mapping/release/seeds.txt` and `usage.txt` (see [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md#r8-shrink-optimise-obfuscate-dex)) to confirm every C++-referenced callback survived shrinking.

### 11 · 📚 References
- [Java Native Interface Specification (Oracle / OpenJDK JNI 6+)](https://docs.oracle.com/javase/8/docs/technotes/guides/jni/spec/jniTOC.html) — authoritative allowlist of functions safe during pending exceptions and reference rules.
- [JNI tips — Threads, Local/Global References & UTF-8 (`developer.android.com`)](https://developer.android.com/training/articles/perf-jni#threads) — Android ART-specific CheckJNI rules and classloader resolution.
- [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md) · [13 · Concurrency & Background Work](13-concurrency-and-background-work.md)

---

## When Native Code Wins (and When JNI Makes It Slower)

Now that the rules of the crossing are known, count what it costs. Take one second of sound: 48,000 numbers to be made louder. Google's published figure for an ordinary JNI call is about 115 ns (measured on a phone of 2016; newer ones are faster).

```text
one call per number:  48,000 × 115 ns = 5.5 ms spent on crossing alone
one call for all:          1 × 115 ns = 0.0001 ms
```

The work inside is the same in both cases. The first version is slower than plain Kotlin, and the second can be faster, because C++ compiled for the phone can multiply four numbers with one instruction. (An instruction that works on several numbers at once is called **SIMD**; on ARM processors the set of them is **NEON**.)

That leaves the question of how the 48,000 numbers get across. Passing a Kotlin array may copy it. A **direct buffer** avoids that: a block of memory that the garbage collector never moves, so Kotlin and C++ can both use its address.

### 1 · In one line
🟢 Native code wins when it saves more time per call than the crossing and the copying cost. So make few calls that each do a lot, over memory that both sides share.

### 2 · 🌍 Real-world analogy & the problem it solves
A border crossing takes the same time for a full truck as for a person with one screw in a pocket. Three common designs carry one screw at a time:

| Naive assumption / approach | What it actually costs in production |
|---|---|
| **Calling a tiny `external fun` inside a Kotlin loop** | Every round pays for the crossing, and the compiler can no longer merge the small function into the loop. A loop of 0.2 ms becomes one of several milliseconds. |
| **Passing `ByteArray` / `FloatArray` via `GetByteArrayElements` on every camera/audio frame** | Unless pinned, ART allocates a temporary C++ buffer, copies `N` bytes in (`memcpy`), and copies `N` bytes back on `ReleaseByteArrayElements`—doubling memory bandwidth and churning GC pressure on `4K` frames (`~8.3 MB` per RGBA frame). |
| **Converting `String` ↔ `const char*` via `GetStringUTFChars` for JSON/text parsing** | UTF-16 / Modified-UTF-8 transcoding plus null-terminated allocation overhead wipes out C++ parsing speedups compared to modern zero-copy Kotlin serializers (`kotlinx.serialization` / Okio `BufferedSource`). |

### 3 · Why it was designed this way
- **The forcing constraint:** ART's garbage collector moves objects while the app runs. For the short moments when it needs all threads to cooperate, there is one shared lock, the **mutator lock**: a thread that is running Kotlin holds it, and a thread that is running C++ has let go of it. (ART calls the two states `kRunnable` and `kNative`.) If C++ code held the lock while executing a 20 ms video encode or blocking on a socket, **every managed thread in the app (including the UI thread) would freeze** waiting for your C++ thread to reach a GC safepoint.
- **The invariant:** **Managed heap objects may only be read or mutated directly while holding the shared ART mutator lock (`kRunnable`); any thread executing arbitrary native code (`kNative`) must release the mutator lock and touch managed objects only through references (`jobject`), the functions of `env`, or an address that JNI has handed out as stable, such as that of a direct buffer.**
- **Why a direct buffer makes the shortcut legal:** the collector never moves the memory behind `ByteBuffer.allocateDirect(bytes)`, so its address stays valid while the buffer is alive. (On Android an ordinary direct buffer is backed by a byte array that ART marks as non-movable; other runtimes use memory outside the heap. Do not rely on where it is, only on the address staying the same.) C++ can work on `env->GetDirectBufferAddress(buffer)` at full speed (four 32-bit numbers in one 128-bit register) without a copy, and without holding the mutator lock.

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
    ZERO["GetDirectBufferAddress: fixed address, no copy"]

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
| **`@FastNative`** (`dalvik.annotation.optimization.FastNative`) | Stays `kRunnable` (skips mutator lock release/acquire) | **Blocks GC checkpoints** until C++ returns. | Tiny (`< 1–2 µs`), deterministic, non-blocking methods that call `JNIEnv` helpers |
| **`@CriticalNative`** (`dalvik.annotation.optimization.CriticalNative`) | Stays `kRunnable`, omits `JNIEnv*` and `jclass` parameters completely | **Blocks GC checkpoints**; cannot touch any Java objects or throw exceptions | Ultra-hot `@JvmStatic` leaf functions taking/returning **only primitives** (requires explicit `RegisterNatives` on `API 26–30`; public SDK API in `API 34`, and Google advises against relying on it below that) |
| **`GetByteArrayRegion` / `SetByteArrayRegion`** | 1 JNI call into `JNIEnv` | Brief `ScopedObjectAccess` read/write; zero pinning | Small payloads (`<= ~4 KB`) like AES keys, UUIDs, packet headers |
| **`GetPrimitiveArrayCritical`** | Enters GC critical section | **Disables moving GC** while held; **no other JNI calls AND no blocking operations (locks, I/O, sleep)** before `ReleasePrimitiveArrayCritical`. | Brief synchronous blitz when caller API hands you a `ByteArray` you do not own |
| **`ByteBuffer.allocateDirect` + `GetDirectBufferAddress`** | 1 pointer lookup (cacheable in C++ native peer) | Never moved, **no copies**; freed when the Kotlin buffer is no longer reachable | Audio DSP (`AAudio`), CameraX planes, Vulkan/GL uploads, LiteRT tensors, WebRTC frames |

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

import android.os.Build
import androidx.annotation.Keep
import dalvik.annotation.optimization.CriticalNative
import java.io.Closeable
import java.nio.ByteBuffer
import java.nio.ByteOrder
import java.nio.FloatBuffer
import kotlin.math.pow

@Keep // Preserves class & native method names for explicit RegisterNatives lookup in JNI_OnLoad
class ZeroCopyAudioDsp(val maxFramesPerBurst: Int) : Closeable {

    // CRITICAL: ByteBuffer defaults to BIG_ENDIAN! Always set nativeOrder() (LITTLE_ENDIAN on ARM64/x86_64)
    // before viewing as FloatBuffer, otherwise C++ float* reads byte-swapped garbage!
    private val directPcmBytes: ByteBuffer = ByteBuffer
        .allocateDirect(maxFramesPerBurst * Float.SIZE_BYTES)
        .order(ByteOrder.nativeOrder())

    val pcmFloatView: FloatBuffer = directPcmBytes.asFloatBuffer()

    private var nativeHandle: Long = nativeCreateEngine(directPcmBytes, maxFramesPerBurst)
        .also { check(it != 0L) { "Native engine could not be created" } }

    // @Synchronized keeps close() from freeing the engine during a burst. A real audio callback must
    // never wait for a lock: there, let one thread own the object and do both.
    @Synchronized
    fun processBurst(frameCount: Int, gainDecibels: Float) {
        check(nativeHandle != 0L) { "ZeroCopyAudioDsp already closed" }
        require(frameCount in 0..maxFramesPerBurst) { "Invalid frameCount=$frameCount" }
        val gainLinear = if (Build.VERSION.SDK_INT >= 34) {
            dbToLinearFast(gainDecibels)
        } else {
            10f.pow(gainDecibels / 20f) // the same formula in Kotlin, where @CriticalNative is not public
        }
        nativeProcessBurst(nativeHandle, frameCount, gainLinear)
    }

    @Synchronized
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

Now look at the matching C++ implementation (`audiodsp_jni.cpp`) that registers all methods explicitly via `env->RegisterNatives` in `JNI_OnLoad` (mandatory for `@CriticalNative` on `API 26–30` and keeping `.dynsym` clean under `-fvisibility=hidden`), caches the buffer's address once, and leaves a loop that Clang turns into NEON instructions by itself (at `-O2`, which CMake's `RelWithDebInfo` release build uses):

```cpp
#include <jni.h>
#include <cmath>
#include <cstddef>
#include <cstdint>
#include <iterator>
#include <new>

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

    auto* engine = new (std::nothrow) AudioDspEngine{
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
| 0 | `System.loadLibrary("audiodsp")` → `JNI_OnLoad` + `ZeroCopyAudioDsp(128)` (`512` B) | `RegisterNatives` binds all `4` methods; direct `ByteBuffer` (`ByteOrder.LITTLE_ENDIAN`) | `capacityFrames = 128`, `nativeHandle != 0L` | `RegisterNatives` satisfies `API 26–30` `@CriticalNative` rules; `ZeroCopyAudioDsp` keeps a reference to `directPcmBytes`, so its memory is not freed. |
| 1 | Kotlin writes `128` floats into `pcmFloatView` | Direct writes into the shared memory | `samples[0] = 0.5f`, `frameCount = 128` | Native endianness matches C++ `float` IEEE-754 layout byte-for-byte. |
| 2 | `dbToLinearFast(6.0f)` (`@CriticalNative`, API 34+) | Stays `kRunnable` (`0` frame pushes, `0` `JNIEnv*` lookup) | `gainLinear ≈ 1.995f` | Static primitive leaf method finishes in nanoseconds without stalling GC checkpoints. |
| 3 | `nativeProcessBurst(handle, 128, 1.995f)` | **1** `kRunnable → kNative` transition, **0** bytes copied | `samples[0]` clamped `0.5f * 1.995f = 0.9975f` | ARM64 NEON processes `4` floats per vector instruction (`32` loop steps for `128` samples) while ART GC stays unblocked. |
| 4 | `close()` clears `nativeHandle = 0L` & deletes `AudioDspEngine` | `nativeHandle = 0L` before `delete engine` | Heap freed cleanly | Prevents double-free or use-after-close on subsequent calls. |

### 6 · ⚠️ Caveats & gotchas
- **The `ByteOrder.BIG_ENDIAN` trap:** `ByteBuffer.allocateDirect(n)` always initializes in network **big-endian** byte order (`ByteOrder.BIG_ENDIAN`), whereas `arm64-v8a` and `x86_64` CPUs are **little-endian**. Forgetting `.order(ByteOrder.nativeOrder())` before `.asFloatBuffer()` or `getInt()` silently corrupts every multi-byte number shared with C++!
- **Retain the Kotlin `ByteBuffer` owner while C++ caches `GetDirectBufferAddress`:** If `directPcmBytes` becomes unreachable in Kotlin while `AudioDspEngine` still holds `sharedPcmBase`, its memory is freed and `sharedPcmBase` becomes a pointer to nothing. Conversely, `env->NewDirectByteBuffer(cppPtr, size)` wraps C++-owned memory and **never** frees `cppPtr` when GC collects the `ByteBuffer`.
- **Never block or loop long inside `@FastNative` or `@CriticalNative`:** Both annotations keep the calling thread in `kRunnable` holding the shared ART mutator lock. Sleeping, taking a contended mutex, or running a 5 ms loop inside `@FastNative` stalls ART's stop-the-world flip checkpoints and freezes the UI thread.
- **`@CriticalNative` API-level registration, `VerifyError` vs ABI shift, and R8 rules:**
  1. **Explicit `RegisterNatives` on `API 26–30`:** On Android 8.0–11 (`API 26–30`), dynamic JNI symbol lookup (`Java_...`) does **not** work for `@CriticalNative`—explicit registration via `env->RegisterNatives(...)` inside `JNI_OnLoad` is strictly required. Dynamic `Java_...` lookup works only on `API 31+`, `@CriticalNative` became a public CTS-tested SDK API in `API 34`, and on `API <= 25` the annotation is ignored completely (corrupting ABI registers).
  2. **`VerifyError` in Kotlin vs silent register corruption in C++:** ART throws `java.lang.VerifyError` at class verification if `@CriticalNative` is placed on a non-`static` Kotlin method or a method accepting/returning any object reference (`String`, `ByteArray`, `ByteBuffer`). However, if the Kotlin declaration is legal (`@JvmStatic` + primitives only) while the C++ function mistakenly includes `JNIEnv*` and `jclass` parameters, ART cannot detect the C++ mismatch—the C++ function takes its whole-number arguments from the wrong registers and reads garbage. (Floating-point arguments travel in registers of their own and may look right, which makes the fault harder to see.)
  3. **What it saves:** in Google's table a normal call costs 115 ns, `@FastNative` 35 ns and `@CriticalNative` 25 ns. That matters for a function called a hundred thousand times a second and for nothing else. The documentation recommends not calling `@CriticalNative` methods on Android 13 and lower, where the behaviour was not covered by compatibility tests. The sample above therefore calls it only from API 34 on, and uses the same formula in Kotlin below that. Registering it explicitly is still recommended.
  4. **R8 annotation & symbol preservation:** Protect `RegisterNatives` classes/methods with `@Keep` and include `-keepattributes RuntimeInvisibleAnnotations,RuntimeVisibleAnnotations` in `proguard-rules.pro` so R8 does not strip `@CriticalNative` / `@FastNative` (`RetentionPolicy.CLASS`) annotations from DEX bytecode.

### 7 · 🧠 Misconceptions
- *"Rewriting a Kotlin ViewModel or JSON mapper in C++ makes the app faster."* ART compiles hot Kotlin methods via profile-guided AOT (`dex2oat` + Baseline Profiles) into native ARM64 machine code with escape analysis and aggressive method inlining—whereas JNI blocks inlining across the boundary and copies strings.
- *"`GetByteArrayElements` returns a direct pointer without copying."* In ART, `GetByteArrayElements` is allowed to copy (`isCopy == JNI_TRUE`) whenever the array resides in movable region space and cannot be cheaply pinned. Only `DirectByteBuffer` (or `AHardwareBuffer` / `SharedMemory`) guarantees zero-copy architecture-wide.
- *"`ReleaseByteArrayElements(arr, ptr, JNI_ABORT)` leaks memory."* False: mode `0` copies C++ edits back to Java *and* frees the C++ buffer; `JNI_COMMIT` copies back *without* freeing; `JNI_ABORT` **frees the C++ buffer immediately** while discarding write-back (ideal for read-only input arrays).

### 8 · ✅❌ Pros & cons
| ✅ Pros of Native C++/Rust Modules | ❌ Costs & Operational Tax |
|---|---|
| Direct access to ARM64 NEON SIMD, Vulkan, `AAudio`, `AMediaCodec`, and custom allocators | Every crash bypasses `UncaughtExceptionHandler` and kills the entire process |
| True zero-GC deterministic latency for real-time audio (`< 5 ms` callbacks) and game loops | Multi-ABI builds (`arm64-v8a`, `x86_64`), symbol uploads, and `16 KB` page alignment |
| Share battle-tested C/C++/Rust libraries (`libwebp`, `BoringSSL`, `SQLite`, `WebRTC`, `LiteRT`) across Android, iOS, and desktop | Steep debugging complexity across two runtimes, two debuggers (Java + LLDB), and two heaps |

### 9 · 🎯 When to use / avoid
| Use Native Code (`C++` / `Rust`) | Keep in Managed `Kotlin` (ART AOT + Baseline Profiles) |
|---|---|
| Real-time glitch-free audio (`Oboe` / `AAudio` callbacks where a pause for garbage collection is heard as a click) | UI state, Compose layout/rendering orchestration, navigation, and CRUD repositories |
| Heavy pixel/signal/tensor math (`CameraX` YUV processing, custom codecs, DSP, ML inference) | REST/GraphQL networking, JSON/Protobuf UI mapping, and string manipulation |
| Audited cross-platform engines (Signal protocol crypto, Rust sync cores, SQLite extensions, physics) | Rewriting ordinary loops "for speed" before profiling with Macrobenchmark / Perfetto 🔴 |

### 10 · 🔍 How to observe it
- **Android Studio CPU Profiler (System Trace / Callstack Sample):** Select **"Sample C/C++ Functions"** (`simpleperf`) to inspect unified flamegraphs showing exact time spent inside `libart.so` (`CheckJNI` / `GetByteArrayElements` / `ScopedObjectAccess`) versus your `.so` functions.
- **CheckJNI copy warnings in `logcat`:** In debuggable builds, watch `adb logcat -s art` for frequent pinning or CheckJNI overhead diagnostics.
- **`androidx.benchmark` Microbenchmark:** Benchmark a pure-Kotlin implementation against a JNI wrapper on a real unplugged `arm64-v8a` device before committing to native code—a crossing costs tens of nanoseconds even for a trivial call, and microseconds once arrays are copied.

### 11 · 📚 References
- [JNI tips — Android NDK Official Guide](https://developer.android.com/training/articles/perf-jni) — canonical reference on marshalling costs, array regions, and `DirectByteBuffer`.
- [`CriticalNative` & `FastNative` API Reference](https://developer.android.com/reference/dalvik/annotation/optimization/CriticalNative) — official constraints for fast JNI annotations.
- [14 · Performance & Memory](14-performance-and-memory.md) · [19 · Android Platform Internals](19-platform-internals.md#art-memory--garbage-collection)

---

## Native Build Pipeline: CMake, Prefab, ABI Splits & Rust

The opening built one file for whatever phone was attached. A released app needs more: a library for each processor type, small files for users, and line numbers for you when a crash arrives.

The last two pull in opposite directions. When the C++ compiler makes `libaudiodsp.so`, it can add **debug symbols**, a map from positions in the machine code to files and lines (the format is called DWARF). In the example of this section the library is 4.8 MB with them and 184 KB without. Users should download the small one and you need the large one. So the build makes both and stamps the same fingerprint, the **build ID**, into each. A crash report contains the build ID, and it tells you which large file belongs to it.

### 1 · In one line
🟢 Build with CMake, take other people's native libraries through Maven, publish an App Bundle so that each phone gets only its own processor type, and set `debugSymbolLevel = "FULL"` so that the symbols go to the Play Console and not to users.

### 2 · 🌍 Real-world analogy & the problem it solves
Older projects have habits that cause trouble later:

| Legacy build habit | Production consequence |
|---|---|
| **Checking prebuilt `libfoo.so` + `.h` files manually into `jniLibs/` in Git** | Bloats Git history, drifts silently behind upstream security/16 KB patches, and creates `libc++_shared.so` version collisions across modules. |
| **Shipping universal APKs with 4 ABIs (`arm64-v8a`, `armeabi-v7a`, `x86_64`, `x86`)** | Forces every `arm64-v8a` phone user to download `3×` dead machine code they can never execute. |
| **Building only `arm64-v8a` unconditionally** | Breaks Android Studio emulators on Windows/Linux `x86_64` developer laptops and `x86_64` GitHub Actions CI runners (`INSTALL_FAILED_NO_MATCHING_ABIS`). |
| **Writing complex untrusted parser/crypto/sync state machines in raw C++** | Ongoing stream of CVEs and field `SIGSEGV` crashes from use-after-free, iterator invalidation, and data races. |

### 3 · Why it was designed this way
- **The forcing constraint:** Machine code runs on one type of processor only. R8 removes unused Kotlin and cannot look inside a `.so`, so unused C++ must be removed by the C++ tools. And once the debug symbols are taken out, nothing in the file says which line an instruction came from.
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
| **ABI Matrix** | **`arm64-v8a` + `x86_64`** (add `armeabi-v7a` *only* if `minSdk` still serves 32-bit-only hardware) | App Bundles generate separate ABI config splits automatically—including `x86_64` adds **0 bytes** to an `arm64-v8a` user's Play Store download while keeping PC/CI emulators fast. |
| **C++ STL (`ANDROID_STL`)** | **`c++_static`** if your app has **exactly one** `.so`; **`c++_shared`** if **two or more** `.so` libraries use C++ | Linking `c++_static` into *two* `.so` libraries that pass `std::string`/`std::vector` or exceptions to each other violates the C++ **One Definition Rule (ODR)**—two separate heap/typeinfo registries collide and corrupt memory (`SIGABRT`). |
| **C++ vs Rust (`cargo-ndk` + `UniFFI` / `jni-rs`)** | **C++** for thin NDK C-API glue (`AAudio`/`Oboe`, `Vulkan`, `Camera2`); **Rust** for greenfield parsers, crypto, state sync, and cross-platform engines | Rust enforces ownership, lifetimes, and thread safety (`Send`/`Sync`) at compile time with zero GC—**provided** you wrap JNI entry points in `std::panic::catch_unwind` (unwinding across `extern "system"` was UB prior to Rust 1.81 and is a guaranteed `SIGABRT` process abort in Rust 1.81+). |

### 5 · 💻 Example & 🔍 Step-by-Step Dry-Run Trace

#### Part A — Production `build.gradle.kts` + `CMakeLists.txt` (with Prefab, 16 KB Alignment & `FULL` Symbols)

```kotlin
// app/build.gradle.kts
plugins {
    id("com.android.application") // AGP 9 compiles Kotlin itself; do not add org.jetbrains.kotlin.android
}

android {
    namespace = "com.example.nativeaudio"
    compileSdk = 37
    ndkVersion = "30.0.16248370" // NDK r30, the long-term version. Pin it for every developer and for CI.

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
    implementation("com.google.oboe:oboe:1.11.2") // Consumed natively via Prefab!
    implementation("androidx.annotation:annotation:1.11.0")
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
    # 16 KB pages: NDK r28+ does this by default. Needed only if someone builds with r27 or older.
    $<$<STREQUAL:${ANDROID_ABI},arm64-v8a>:-Wl,-z,max-page-size=16384,-z,common-page-size=16384>
    $<$<STREQUAL:${ANDROID_ABI},x86_64>:-Wl,-z,max-page-size=16384,-z,common-page-size=16384>
)

target_link_libraries(audiodsp PRIVATE
    oboe::oboe
    ${android-log}
)
```

#### Part B — Memory-Safe Alternative in Rust (`jni` crate + `16 KB` Linker Config + Panic Guard)

**Rust** is a language that compiles to machine code like C++ and checks at compile time that memory is used safely. The function below adds up a checksum over a byte array. If a Rust program meets a fault it cannot handle, it *panics*, which is roughly a throw; `catch_unwind` turns that into a Kotlin exception.

The sample is written for version 0.21 of the `jni` crate (Rust's word for a library). Version 0.22, current in December 2026, changed the types used in such functions, so follow its own documentation if you start with it.

```toml
# rust-core/.cargo/config.toml — Guarantees 16 KB ELF alignment for Cargo Android targets!
[target.aarch64-linux-android]
rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384", "-C", "link-arg=-Wl,-z,common-page-size=16384", "-C", "link-arg=-Wl,--build-id=sha1"]

[target.x86_64-linux-android]
rustflags = ["-C", "link-arg=-Wl,-z,max-page-size=16384", "-C", "link-arg=-Wl,-z,common-page-size=16384", "-C", "link-arg=-Wl,--build-id=sha1"]
```

```rust
// rust-core/src/lib.rs (jni = "0.21") — Safe Rust JNI with panic boundary & bounds-checked slices
use jni::objects::{JByteArray, JClass};
use jni::sys::jint;
use jni::JNIEnv;
use std::panic::{catch_unwind, AssertUnwindSafe};

// Plain #[no_mangle] is an error in edition 2024, the default of new crates. This form needs Rust 1.82+.
#[unsafe(no_mangle)]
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
        Ok(Err(_jni_err)) => -1, // An exception may be pending: it is thrown in Kotlin when we return
        Err(_panic_payload) => {
            let _ = env.throw_new("java/lang/IllegalStateException", "Internal Rust panic caught at JNI boundary");
            -1
        }
    }
}
```

> 💡 **Scaling beyond a handful of functions:** When sharing an entire domain layer in Rust across Android and iOS, prefer **Mozilla `UniFFI`** (`#[derive(uniffi::Record)]`, `#[uniffi::export]`) over hand-writing `Java_...` functions—`UniFFI` auto-generates Kotlin `Closeable` object wrappers, `suspend` coroutine bridges, sealed exception hierarchies, and panic guards automatically.

#### 🔍 Step-by-Step Dry Run (`.aab` Build → Stripping → User Crash → Symbolication Match)

| Step | Build / Runtime Stage | Artifact Size & Sections | `NT_GNU_BUILD_ID` | Why it matters |
|---:|---|---|---|---|
| 1 | Clang/LLD links `libaudiodsp.so` (`arm64-v8a`) | `4.8 MB` (`.text` + `.rodata` + `.debug_info` + `.debug_line`) | `8f3c91a2...` | `-Wl,--build-id=sha1` hashes output sections into a unique binary fingerprint. |
| 2 | AGP `stripReleaseDebugSymbols` runs `llvm-strip` | `184 KB` (`.text` + `.rodata` + `NT_GNU_BUILD_ID` retained; DWARF removed) | `8f3c91a2...` (identical) | User's `arm64-v8a` split APK shrinks by `96%` with zero runtime overhead. |
| 3 | AGP packages `.aab` (`bundleRelease`) | Copies `4.8 MB` unstripped symbol file into `BUNDLE-METADATA/.../arm64-v8a/libaudiodsp.so.dbg` | `8f3c91a2...` | Play Console ingests debug symbols automatically on AAB upload (and `crashlytics:symbols:upload` sends them to Firebase). |
| 4 | Field crash occurs at `pc 000000000001a4c8` | Tombstone records `libaudiodsp.so (BuildId: 8f3c91a2...)` | `8f3c91a2...` | Play Vitals / Crashlytics looks up `8f3c91a2...` + offset `0x1a4c8` and displays `audiodsp_jni.cpp:74` (including inlined frames). |

### 6 · ⚠️ Caveats & gotchas
- **The `libc++_shared.so` version skew trap:** If your app packages two prebuilt AARs compiled against *different* NDK versions using `c++_shared`, AGP's `mergeReleaseNativeLibs` must pick **one** `libc++_shared.so`. Because `libc++` maintains backward ABI compatibility (newer `libc++_shared.so` runs code linked against older NDKs, *not* vice-versa), always ensure your app's `ndkVersion` is **at least as new as** every Prefab/AAR dependency's NDK.
- **Never unwind C++ exceptions *or* Rust panics across `JNIEXPORT` boundaries:** ART's JNI call stub does not understand C++ Itanium ABI exception tables or Rust unwind frames. Throwing an uncaught C++ exception hits `std::terminate()` (`SIGABRT`); letting a Rust `panic!` reach an `extern "system"` boundary was **Undefined Behavior** prior to Rust 1.81 and is a guaranteed process abort (`SIGABRT`) in **Rust 1.81+**. Always catch at the boundary (`try / catch` or `std::panic::catch_unwind`) and translate errors to `env->ThrowNew(...)` so callers receive clean Java exceptions instead of killing the app.
- **`ndk.debugSymbolLevel = "FULL"` feeds Play Console automatically, NOT third-party reporters unless uploaded:** Firebase Crashlytics, Sentry, and Bugsnag require running their Gradle symbol-upload task (e.g., `./gradlew uploadCrashlyticsSymbolFileRelease`) during CI release builds so their servers also hold the `BuildId`-keyed `.dbg` files.

### 7 · 🧠 Misconceptions
- *"Adding `x86_64` to `abiFilters` increases our app download size for Pixel and Galaxy users."* Only if you ship a legacy monolithic universal `.apk`. With **Android App Bundles (`.aab`)**, Google Play slices separate per-ABI config splits—`arm64-v8a` phones download zero bytes of `x86_64`.
- *"Removing `-g` from release C++ flags makes the `.so` smaller."* Clang/CMake `RelWithDebInfo` generates DWARF symbols that `AGP` strips out of the user APK anyway—removing `-g` leaves the stripped `.so` virtually identical in size while **destroying line-number crash symbolication** in production.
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
| Pin `ndkVersion` explicitly in `build.gradle.kts` (or convention plugin) | Letting each developer's local Android Studio pick whatever NDK happens to be installed 🔴 |
| Set `-fvisibility=hidden` + `-Wl,--gc-sections` on every C/C++ shared library | Exporting hundreds of internal C++ helper functions in `.dynsym` |
| Use **Rust + `UniFFI`** for new cross-platform business/crypto/parser cores | Writing 15,000 lines of manual `new`/`delete` C++ string/buffer parsing from scratch |
| Archive unstripped `.so` artifacts + upload symbols to Crashlytics/Sentry in CI | Trying to reproduce exact compiler offsets locally weeks after a release |

### 10 · 🔍 How to observe it
- **Verify `NT_GNU_BUILD_ID` presence:** Run `llvm-readelf -n libaudiodsp.so` and check for `Build ID: <40-hex-char SHA-1>`.
- **Audit exported dynamic symbols:** Run `llvm-nm -D --defined-only libaudiodsp.so`—a clean library using `RegisterNatives` and `-fvisibility=hidden` exports **only** `JNI_OnLoad` (plus `JNI_OnUnload` if used).
- **Measure exact per-ABI user download impact:** Run `bundletool build-apks --bundle=app-release.aab --output=app.apks` followed by `bundletool get-size total --apks=app.apks --dimensions=ABI`.

### 11 · 📚 References
- [Configure CMake — Android Studio NDK Guide](https://developer.android.com/studio/projects/configure-cmake) — official `CMakeLists.txt` and Gradle `externalNativeBuild` wiring.
- [Native dependencies with AGP (Prefab)](https://developer.android.com/build/native-dependencies) — consuming and publishing Prefab packages inside AARs.
- [Android ABIs Guide](https://developer.android.com/ndk/guides/abis) — `arm64-v8a`, `x86_64`, NEON guarantees, and 64-bit requirements.
- [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md) · [22 · Kotlin Multiplatform & Beyond](22-kmp-and-beyond.md)

---

## 16 KB Memory Page Architecture & Migration

Many people meet this topic without having written a line of C. A Kotlin-only app is uploaded, and the Play Console warns that it does not support 16 KB memory pages. Somewhere in the app is a `.so` file that came with a library. What is it that the file does not support?

A processor does not hand out memory byte by byte. It hands it out in blocks of fixed size, called **pages**. For most of Android's life a page was 4 KB (4,096 bytes). Newer phones can use pages of 16 KB (16,384 bytes), because larger pages mean less bookkeeping.

A `.so` file has a part with code, which may be run and not changed, and a part with variables, which may be changed and not run. The phone sets such permissions **per page**. Now suppose the code occupies the first 10 KB and the file was laid out so that the variables start at 12 KB:

```text
4 KB pages:    [code][code][code][data] ...      each page has one kind: fine
16 KB pages:   [code code code data    ] ...      one page, two kinds: which permission?
```

There is no right answer for that page, so Android's loader refuses the file. The cure is to lay the file out differently, with the parts at least 16 KB apart. A file made that way works on both kinds of phone, since every multiple of 16 KB is also a multiple of 4 KB.

**What Google Play requires, checked in December 2026.** All apps that *target Android 15 (API 35) or higher* must support 16 KB pages on 64-bit devices. From **1 February 2027**, updates that do not support them cannot be released. The rule begins at target 35, not 36; it catches nearly everyone only because Play already demands a target of 36 for new apps and updates on phones. Google has moved this date before, so read [the current text](https://developer.android.com/guide/practices/page-sizes) before you plan around it. An app without any `.so` file already complies.

### 1 · In one line
🟢 Use AGP 8.5.1 or newer and NDK r28 or newer, check every `.so` in the finished app for `align 2**14`, replace any `4096` that means "a page" with a question to the system, and run the app once on a 16 KB emulator.

### 2 · 🌍 Real-world analogy & the problem it solves
Why change the size at all? The processor translates every address through a table, and keeps the most recent translations in a very small, very fast memory, the **TLB**. When an entry is missing, it must look in the table, which is slow. With pages four times as large, the same number of entries covers four times as much memory: 1,024 entries reach 4 MB with small pages and 16 MB with large ones.

The refusal described above has a security reason. A page that is both writable and executable would let an attacker who can write data also run it. Android forbids that combination, and the rule is known as `W^X` (*write xor execute*).

This is what fails when something was built only for 4 KB:

| Legacy `4 KB`-only build or code artifact | Exact failure on a `16 KB` Android 15/16/17 device |
|---|---|
| **`.so` linked with `max-page-size=4096` (`LOAD align 2**12`)** | Immediate `java.lang.UnsatisfiedLinkError: dlopen failed: "...libfoo.so" program alignment (4096) cannot be smaller than system page size (16384)` on `System.loadLibrary`. |
| **Uncompressed `.so` inside APK zip-aligned only to `4 KB` (`extractNativeLibs="false"`)** | The installation fails, or at run time `dlopen failed: "...libfoo.so" file offset for the library (...) is not page-aligned` because `mmap()` directly into the APK requires `16,384`-byte ZIP entry alignment. |
| **C++ code hardcoding `#define PAGE_SIZE 4096` or `addr & ~0xFFF`** | `mmap` / `mprotect` / `munmap` returns `EINVAL` (`errno = 22`) on non-`16 KB`-multiple offsets, causing silent allocator failure or `SIGSEGV` crash. |

### 3 · Why it was designed this way (Exact TLB Math & Dual Kernel Invariants)
- **The forcing constraint (Exact TLB & Page-Table Math):** Modern Android apps routinely map tens of megabytes of contiguous virtual memory across `libhwui`, Vulkan textures, Compose/Skia caches, CameraX buffers, and on-device ML weights. Derive the exact arithmetic for a **`64 MB` (`65,536 KB = 67,108,864` bytes)** contiguous mapping:
  - Under **`4 KB` pages (`2^12 = 4,096` B)**:
    `65,536 KB ÷ 4 KB = 16,384` Page Table Entries (`PTE`s). At `8` bytes per 64-bit ARMv8 `PTE`, leaf page tables alone consume `16,384 × 8 B = 128 KB`, cold-faulting the region triggers up to `16,384` minor page faults (modulo fault-around), and sweeping the buffer needs 16 times as many translations as a TLB of `1,024` entries can hold.
  - Under **`16 KB` pages (`2^14 = 16,384` B)**:
    `65,536 KB ÷ 16 KB = 4,096` Page Table Entries—**4× fewer PTEs** (`32 KB` leaf table RAM), **4× wider TLB coverage per hardware slot**, and **4× fewer page-table allocations** during `mmap`. Google's first measurements: app launches under memory pressure 3.16% faster on average and up to 30% for some apps, 4.56% less power during launch, the camera 4.48% (hot) to 6.60% (cold) faster to start, and the system boot 8% faster. In exchange the phone uses slightly more memory.
- **The Dual `16 KB` Compatibility Invariant:** An APK/AAB works on **both `4 KB` and `16 KB` devices simultaneously** (one binary serves both) if and only if:
  1. **ELF Segment Congruence Invariant:** Every `PT_LOAD` segment in every `arm64-v8a` and `x86_64` `.so` has `p_align >= 16384` (`2**14`) and satisfies `(p_vaddr - p_offset) mod 16384 == 0`. (Because `16,384` is an exact multiple of `4,096`, a `16 KB`-aligned `.so` remains 100% valid on every legacy `4 KB` device)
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
   - **Android NDK `r28+` (`28.0.13004108+`):** Clang + LLD compile and link `arm64-v8a` and `x86_64` ELF `PT_LOAD` segments with `max-page-size=16384` **by default** with zero custom flags required.
2. **Step 2 — Configure NDK `r27` or Custom CMake / Makefiles (When Locked Below NDK `r28`):**
   - With **NDK `r27` and older**, Google's instructions are to pass *both* linker flags for 64-bit ABIs: `-Wl,-z,max-page-size=16384` and `-Wl,-z,common-page-size=16384`. The second one is needed for the reason explained under [RELRO](#a-second-check-relro) below.
   - On **NDK `r27`** you can also set `-DANDROID_SUPPORT_FLEXIBLE_PAGE_SIZES=ON` in CMake (or `APP_SUPPORT_FLEXIBLE_PAGE_SIZES := true` in `Application.mk`). It removes the constant `PAGE_SIZE`, so that code relying on it fails to compile. The linker flags alone do not do that.
3. **Step 3 — Audit Every `.so` Inside the Final Built APK/AAB (Especially Transitive Third-Party AARs):**
   - The culprit is often **not** your own C++ module but an older library that another library brought in (PDF viewer, WebRTC wrapper, SQLCipher, ML/OCR engine, game/React Native/Flutter plugin) shipping prebuilt `align 2**12` `.so` files inside its `.aar`.
   - Inspect your built APK/AAB in **Android Studio → Build → Analyze APK...** (check the **Alignment** column for warnings) and run `llvm-objdump -p` (where `**` is power-of-two notation: `align 2**12` means `2^12 = 4,096` bytes ❌, whereas `align 2**14` means `2^14 = 16,384` bytes ✅) + `zipalign -c -P 16 -v 4` in CI so regressions fail PRs immediately.
4. **Step 4 — Audit C/C++/Rust Source Code for Hardcoded `4096` / `PAGE_SIZE` Assumptions:**
   - NDK `r28+` leaves the constant `PAGE_SIZE` undefined on `arm64-v8a` and `x86_64` (on `r27`, only with the setting from step 2) so broken code fails at compile time instead of crashing users. Search your native repo with ripgrep (`rg "PAGE_SIZE|PAGE_SHIFT|4096|0x1000|0xfff"`) and replace every page calculation with runtime `sysconf(_SC_PAGESIZE)` or `getpagesize()`.
5. **Step 5 — Boot-Test on a Real `16 KB` Kernel Environment:**
   - In Android Studio SDK Manager, install the **Android 15 / 16 / 17 Google APIs Experimental 16 KB Page Size ARM 64 v8a** (Apple Silicon / ARM host) or **x86_64** (Windows / Linux Intel/AMD host) System Image, or enable *Developer Options → Boot with 16KB page size* on supported Pixel 8/9+ devices.
   - Verify `adb shell getconf PAGE_SIZE` outputs `16384`, then run smoke tests hitting every screen that triggers lazy `System.loadLibrary(...)`.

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

Then check the finished app from the command line, before every release. `llvm-objdump` comes with the NDK and `zipalign` with the SDK build tools (35.0.0 or newer). `ELF` is the format of `.so` files, and its `LOAD` lines describe the parts that are placed in memory:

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

#### A second check: RELRO

A file can have `align 2**14` everywhere and still crash on a 16 KB phone. When a library is loaded, some of its data (tables of addresses, mostly) is filled in once and then made read-only, as a protection against attacks. That region is called **RELRO**, *relocation read-only*. Read-only is again a permission of whole pages. If ordinary variables follow in the same 16 KB page, they become read-only too, and the first write to one of them is a `SIGSEGV`.

Libraries linked with NDK r27 or older with only the first linker flag can be like this. Look at the program headers:

```bash
llvm-readelf -Wl libfoo.so | grep 'LOAD\|RELRO\|Type'
```

```text
Type       Offset   VirtAddr  ...  FileSiz  MemSiz   Flg  Align
LOAD       0x0cfaf0 0x0dfaf0  ...  0x02510  0x04510  RW   0x4000
GNU_RELRO  0x0cfaf0 0x0dfaf0  ...  0x01510  0x01510  R    0x1
```

Add start and size of the RELRO line: `0xdfaf0 + 0x1510 = 0xe1000`. Divide by `0x4000` (16 KB): the remainder is `0x1000`, not zero, so the read-only region ends in the middle of a page. The `LOAD` line goes on to `0xe4000`, so there are variables behind it. This file is not safe. It would be fine if the remainder were zero, if the `LOAD` line ended at the same place, or if there were no RELRO line. The APK Analyzer in current Android Studio shows this check as well. (The numbers are from Google's guide.)

#### 🔍 Step-by-Step Dry Run (`Bionic linker64` loading `libaudiodsp.so` on a `16 KB` Kernel)

| Step | Actor | Operation & Math Check | `4 KB` Legacy `.so` (`2**12`) | `16 KB` Aligned `.so` (`2**14`) |
|---:|---|---|---|---|
| 1 | `PackageManager` / `zipalign` | Check APK uncompressed `.so` entry start offset `zipOffset mod 16384` | `zipOffset = 20,480` (`mod 16384 = 4,096` ❌) → `mmap` rejected. | `zipOffset = 32,768` (`mod 16384 = 0` ✅) |
| 2 | `linker64` (`ElfReader::VerifyElfHeader`) | Inspect `PT_LOAD` min `p_align` vs `page_size()` (`16,384`) | `p_align = 4,096 < 16,384` ❌ → throws `UnsatisfiedLinkError`. | `p_align = 16,384 >= 16,384` ✅ |
| 3 | `linker64` (`LoadSegments`) | Map `PT_LOAD #0` (`R-X`, `.text` size `10 KB`, `vaddr = 0x0`) | Would overlap `RW-` at `0x3000` inside page `0x0000..0x3FFF` | Mapped at `vaddr +0x0000..0x3FFF` (`PROT_READ \| PROT_EXEC`) ✅ |
| 4 | `linker64` (`LoadSegments`) | Map `PT_LOAD #1` (`RW-`, `.data/.got`, `vaddr = 0x4000`) | Unreachable (aborted at Step 2) | Mapped cleanly on next `16 KB` page `+0x4000` (`PROT_READ \| PROT_WRITE`) ✅ |
| 5 | `allocateSafeGuardedBuffer(5000)` | `alignUpToPage(5000, 16384)` + `1` guard page | Buggy code passed `8,192` → `mprotect` failed (`EINVAL`) | Allocates `16,384` RW + `16,384` `PROT_NONE` guard at `+0x4000` ✅ |

### 6 · ⚠️ Caveats & gotchas
- **Apps with zero C++ source files of their own still get blocked by Google Play.** If your pure-Kotlin app pulls in *one* Gradle dependency containing an unaligned `.so` (e.g., Camera/ML barcode scanner, custom PDF renderer, database encryption, crash/analytics NDK plugin), your merged `.aab` contains native code and **must** pass `16 KB` validation. Always audit the *merged* APK/AAB, never just your own `src/main/cpp`.
- **On NDK r27 and older, use both `max-page-size` and `common-page-size`.** Older advice, including an earlier edition of this chapter, was to leave the second out because it makes the file larger. Google's guide now asks for both, since without it the read-only region can end inside a page ([RELRO](#a-second-check-relro)). Moving to NDK r28 or newer makes the question disappear.
- **AGP 8.3 to 8.5 can mislead you.** They align the libraries in an APK you build yourself, but not in the APKs that Play makes from your bundle. The app works on your 16 KB device and cannot be installed from Play. Run `bundletool dump config --bundle=app-release.aab` and look for `PAGE_ALIGNMENT_16K`.
- **A memory allocator of your own needs a second look.** Code that hands memory back only when "less than 8 KB of the page is used" never does so when a page is 16 KB. Scale such limits with the page size, and fill pages that are already in use before opening new ones. Apps that use the normal `malloc` need not care.
- **Prebuilt static libraries (`.a`) usually do NOT need recompiling—with one exception:** ELF `PT_LOAD` program headers are created at **final shared-library (`.so`) link time**, so linking an older `.a` with NDK `r28+` produces a `16 KB`-aligned `.so`. However, any C/C++ object code inside that `.a` that hardcoded `4096` page math (`jemalloc`, custom JITs, custom `mmap` wrappers) *still* needs an updated upstream build.
- **32-bit ABIs (`armeabi-v7a`, `x86`) stay `4 KB`:** Android's `16 KB` page transition applies to **64-bit kernels (`arm64-v8a` and `x86_64`)**. Gate manual linker flags by ABI in CMake if your `minSdk` still builds `armeabi-v7a`.
- **`android:pageSizeCompat` is not 16 KB support.** Android 16 can run apps with 4 KB-aligned libraries in a compatibility mode on a 16 KB phone, and this manifest attribute controls it. It costs memory and speed, and the user may see a warning. Google's requirement is that the app supports 16 KB pages, so treat the mode as help for old installed apps and not as a way to ship.

### 7 · 🧠 Misconceptions
- *"I have to publish two separate App Bundles—one for `4 KB` phones and one for `16 KB` phones."* **False.** Because `16,384 = 4 × 4,096`, every `16 KB`-aligned `.so` and `16 KB`-zipaligned APK is **100% backward-compatible** with every `4 KB` Android phone in the field. You ship **one** AAB.
- *"Setting `android:extractNativeLibs="true"` (today written as `packaging.jniLibs.useLegacyPackaging = true` in Gradle) permanently fixes `16 KB` support."* **False.** Extracting `.so` files onto `/data` only works around old **APK zip-alignment** (`AGP < 8.5.1`) at the steep cost of more storage on the phone, because the libraries exist twice, and it does **nothing** to fix `align 2**12` ELF `PT_LOAD` segments, which still crash `dlopen()` immediately.
- *"Checking `llvm-objdump` passed, so my app cannot crash on `16 KB`."* Passing ELF alignment proves `dlopen()` will load the `.so`; only **runtime testing on a `16 KB` kernel** catches hardcoded `4096` `mmap`/`mprotect`/ring-buffer bugs inside native function bodies.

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
- **Android Studio APK Analyzer:** Open **Build → Analyze APK...** on your `.apk` or `.aab`—Android Studio highlights every `.so` failing `16 KB` ELF alignment or ZIP alignment right in the GUI.
- **Play Console App Bundle Explorer:** Upload to an internal track and inspect **Bundle details → Delivery / 16 KB page size** status badge before promoting to production.
- **Inspect live process VMAs on a `16 KB` emulator:** Run `adb shell showmap <pid>` or `adb shell cat /proc/<pid>/smaps_rollup` on both a `4 KB` and `16 KB` emulator to compare PSS and VMA rounding directly.

### 11 · 📚 References
- [Support 16 KB page sizes — Official Android Developer Guide](https://developer.android.com/guide/practices/page-sizes) — complete NDK/AGP compatibility matrix, CMake flags, and emulator setup.
- [Android 15 16 KB Page Size Platform Architecture (`source.android.com`)](https://source.android.com/docs/core/architecture/16kb-page-size) — kernel MMU mechanics, benchmark methodology, and ELF `PT_LOAD` layout details.
- [16 · Gradle, Build, R8 & App Delivery](16-gradle-build-r8-delivery.md#app-bundles--split-delivery) · [19 · Android Platform Internals](19-platform-internals.md#os-side-memory-management)

---

## Tombstones, POSIX Signals, HWASan & GWP-ASan

The opening read a small tombstone from top to bottom. Real ones have more lines, and some of them mislead. The order of reading stays the same: the **signal** and the address, then the **abort message** if there is one, then the first frame of your own code.

A **signal** is the way the Linux kernel tells a process that something serious has happened. Two matter most. `SIGSEGV`: you touched memory you may not touch. `SIGABRT`: the program stopped *itself*, because a check failed, and it usually says why in the line `Abort message:`.

### 1 · In one line
🟢 A tombstone names the kind of fault before you read any code. For faults that show up far from their cause, use a tool that checks every memory access while you test (**HWASan**), and one that samples in production (**GWP-ASan**).

### 2 · 🌍 Real-world analogy & the problem it solves
Why does Android not simply throw an exception that Kotlin can catch? Because after such a fault the process cannot be trusted. The memory that holds the next function to call, or the allocator's own notes, may be destroyed. Even writing a log line needs memory. So the kernel stops all threads, and a *separate* program, `crash_dump64`, looks into the process from outside, writes the report and lets it end. On the next start your app can read the report through `ApplicationExitInfo`.

These are the clues most often misread:

| Misread native crash clue | What the tombstone was actually telling you |
|---|---|
| **`fault addr 0x0000000000000018` assumed to be "random memory corruption"** | `0x18` (`24` in decimal) is almost certainly **`nullptr` (`0x0`) + a `24`-byte C++ struct/class field offset** (`session->sampleRate` where `session == nullptr`). |
| **Staring at `#00 libc.so (abort+164)` in `SIGABRT` and blaming Android Bionic** | `abort()` is just the messenger. Two lines higher, **`Abort message:`** printed the exact verdict (`JNI DETECTED ERROR...` or `scudo: corrupted chunk header`). |
| **Crash happens inside `malloc` / `free` miles away from the real bug** | Classic **heap buffer overflow** or **use-after-free**: your code scribbled 4 bytes past a buffer 500 ms earlier, and Scudo only noticed when freeing the neighbor chunk—which **HWASan** / **GWP-ASan** catches at the *exact* offending write. |

### 3 · Why it was designed this way
- **The forcing constraint:** POSIX signal handlers (`sigaction`) run in **async-signal-unsafe** context: if a thread faults while holding Scudo's allocator lock or `logd` mutex, calling `malloc()`, `new`, or standard C++ I/O inside the handler **deadlocks the crashing process forever**.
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
| **`SIGABRT` (`SI_TKILL` / `SI_QUEUE`)** | Process deliberately called **`abort()`** on itself — **ALWAYS read `Abort message:`.** | 1. **CheckJNI** violation (`pending exception`, `stale LocalRef`, `bad UTF-8`).<br>2. **Scudo / FORTIFY / `-fstack-protector`** detected heap or stack buffer smash.<br>3. Uncaught C++ `throw` (`std::terminate`) or `__android_log_assert` / Rust `panic = "abort"`. |
| **`SIGBUS` (`BUS_ADRALN` / `BUS_ADRERR`)** | Valid virtual mapping, but **bus/physical backing rejected the transfer** | 1. `BUS_ADRALN`: Unaligned `std::atomic` / SIMD instruction on unaligned byte pointer.<br>2. `BUS_ADRERR`: Accessing an `mmap()`ed cache/database file after another thread/process `ftruncate()`d the file shorter. |
| **`SIGILL` (`ILL_ILLOPC`)** | CPU fetched bytes that are **not a legal instruction** | 1. Corrupted function pointer or vtable jumped into random data.<br>2. `.so` compiled with `-march=armv8.4-a` executed on an older ARMv8.0 Cortex-A53 phone.<br>3. On `x86_64`, a deliberate trap (next row). |
| **`SIGTRAP` (`TRAP_BRKPT`)** | On `arm64-v8a`, the CPU executed a `brk` instruction that the **compiler placed on purpose** | 1. `__builtin_trap()`.<br>2. A failed UBSan check built with `-fsanitize-trap=...`.<br>3. A hardened `libc++` check. Read the source line: it names the condition that failed. |

When a crash is caused by **delayed heap corruption** (the crash site is the innocent victim, not the culprit), choose the right **Sanitizer**:

| Sanitizer | How It Works Under the Hood | CPU / RAM Overhead | Where to Run It |
|---|---|---|---|
| **HWASan** (Hardware-Assisted ASan) | Uses ARM64 **Top-Byte Ignore (TBI)** to store an 8-bit tag in pointer bits `[63:56]` and matches it against 16-byte granule tags on every load/store | ~2× CPU, **~10–35% RAM** | **Local dev & CI QA** on any `arm64-v8a` device with Android 14+ (add `wrap.sh`); before that, only on special HWASan system images |
| **ASan** (AddressSanitizer) | Redzones around heap/stack objects + `1:8` shadow memory map (`-fsanitize=address` + `wrap.sh`) | ~2× CPU, **~2–3× RAM** | **Unsupported on Android since 2023**; Google says to use HWASan. You will still meet it in older projects and on `x86_64` or older phones, where HWASan does not run |
| **UBSan** (UndefinedBehaviorSanitizer) | Compile-time checks for signed overflow, null refs, shift out-of-bounds, alignment (`-fsanitize=undefined`) | ~5–20% CPU, near-zero RAM | **CI test suites** (and lightweight `-fsanitize=bounds -fsanitize-trap=bounds` in **production**) |
| **GWP-ASan** (Guarded-Page Allocator) | Built into Android 11+: puts a small random share of allocations beside pages that may not be touched, and remembers who allocated and freed them | **No significant CPU cost, about 70 KB of RAM per process** | **Production (`release` APK/AAB)** via `android:gwpAsanMode="always"` |

### 5 · 💻 Example & 🔍 Step-by-Step Annotated Tombstone Walkthrough

The next example is the opening's fault in a larger setting: a render thread that goes on after the screen has released its engine. Follow it from the bug to the report, to the line of code, and to a way of collecting such reports from users.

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

int32_t renderFrameBroken(RenderContext* context) {
    // ❌ No null check! When context == nullptr (0x0), reading context->viewportWidth
    // computes address (0x0 + 0x18) = 0x0000000000000018 -> SIGSEGV (SEGV_MAPERR)!
    return context->viewportWidth;
}
```

Here is what such a **tombstone** looks like (an example, shortened), as printed to `adb logcat -b crash` and `/data/tombstones/`:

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
    sp  0000007389ffdc10  lr  000000739121a5f0  pc  000000739121a4c8  pst 0000000060001000

backtrace:
      #00 pc 000000000001a4c8  /data/app/~~9kQ.../com.example.nativeaudio-xR2.../base.apk!libaudiodsp.so (BuildId: 8f3c91a2d4e50192b7c6a11099e8d7f6c5b4a321)
      #01 pc 000000000001a5f0  /data/app/~~9kQ.../com.example.nativeaudio-xR2.../base.apk!libaudiodsp.so (BuildId: 8f3c91a2d4e50192b7c6a11099e8d7f6c5b4a321)
      #02 pc 000000000037d210  /apex/com.android.art/lib64/libart.so (art_quick_generic_jni_trampoline+144)
```

Turn the two `pc` numbers into lines with NDK's **`llvm-symbolizer`** (part of `ndk/<version>/toolchains/llvm/prebuilt/<host>/bin/`):

```bash
# Pass the UNSTRIPPED .so matching BuildId 8f3c91a2... plus the hex PC offsets from #00 and #01!
llvm-symbolizer \
  --obj=app/build/intermediates/merged_native_libs/release/mergeReleaseNativeLibs/out/lib/arm64-v8a/libaudiodsp.so \
  --demangle --inlines --functions \
  0x1a4c8 0x1a5f0

# Output:
# renderFrameBroken(RenderContext*)
# /build/app/src/main/cpp/renderer.cpp:12:18
# Java_com_example_nativeaudio_NativeRenderer_nativeOnDrawFrame
# /build/app/src/main/cpp/renderer_jni.cpp:47:5
```

Now enable **GWP-ASan in `AndroidManifest.xml`** and harvest native tombstone protobufs on next cold start via **`ApplicationExitInfo`** (Android 12+ / API 31+ provides full structured protobuf tombstones via `traceInputStream`):

```xml
<!-- AndroidManifest.xml: sampled guard pages in production -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <application
        android:name=".AudioApp"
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
| 1 | `ABI: 'arm64'`, `name: RenderWorker` | 64-bit ARM (`8`-byte pointers), crashed on `RenderWorker` thread | Not on Main Thread—suspect concurrent teardown between UI lifecycle and render thread. |
| 2 | `signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x0000000000000018` | Unmapped read/write at exact address `24` (`0x18`), `Cause: null pointer dereference` | First page `0x0000..0x3FFF` is intentionally unmapped; `0x18` suggests a `nullptr` base + `24`-byte struct member offset; the next steps check it. |
| 3 | Registers: `x0 0000000000000000` | First AArch64 function argument register `x0` is `0` (`nullptr`) | `renderFrameBroken(RenderContext* context)` received `context == nullptr` in `x0`. |
| 4 | `#00 pc 0001a4c8 ...base.apk!libaudiodsp.so (BuildId: 8f3c...)` | Loaded directly from `base.apk!` (`extractNativeLibs="false"`), offset `0x1a4c8`, `BuildId` present | Verify archived `.so` has `BuildId == 8f3c...`, then run `llvm-symbolizer` on `0x1a4c8`. |
| 5 | `llvm-symbolizer` → `renderer.cpp:12:18` | Points straight to `context->viewportWidth` (at struct byte offset `0x18`) | Address, register and line agree. Make the teardown wait for the render thread (a lock, or one owner thread) before `RenderContext` goes away. |

### 6 · ⚠️ Caveats & gotchas
- **ARM64 Top-Byte Pointer Tagging (`0xb4000073...`) in Registers & Fault Addresses:** Since Android 11 on `arm64-v8a`, Bionic Scudo sets non-zero tags (such as `0xb4`) in the top byte (`bits [63:56]`) of heap pointers via ARM64 TBI (`PR_TAGGED_ADDR_ENABLE`). Never mask, strip, or pack custom app flags into the top 8 bits of a `malloc`/`new` pointer on Android ARM64: on standard TBI devices, Scudo aborts on `free()` with `Pointer tag for 0x... was truncated` (`SIGABRT`), whereas on hardware **MTE**-enabled devices dereferencing a mismatched tag faults immediately with `SEGV_MTESERR`.
- **Never install raw `signal()` / `sigaction()` handlers without `libsigchain` awareness:** ART relies on intercepting `SIGSEGV` first to implement fast implicit `NullPointerException` checks in compiled Kotlin code. If native third-party crash code overwrites `SIGSEGV` without setting `SA_SIGINFO` and chaining to the previous handler (`old_action.sa_sigaction(sig, info, ucontext)`), innocent Kotlin null checks turn into fatal native `SIGSEGV` crashes.
- **Comparing `BuildId` before trusting symbolized lines is mandatory:** Symbolizing offset `0x1a4c8` against a locally rebuilt `.so` whose `BuildId` differs by even one commit produces plausible-looking, **completely wrong** C++ line numbers. Always confirm `llvm-readelf -n` matches the tombstone's `BuildId`.

### 7 · 🧠 Misconceptions
- *"Without `android:gwpAsanMode`, my app has no GWP-ASan."* True up to Android 13. From Android 14 every app has **Recoverable GWP-ASan** by default: it is active in about 1% of launches, writes one report when it finds a fault, and lets the app go on. `"always"` is active in every launch and *ends* the process at the fault. So `"always"` finds more and also makes silent damage visible as crashes; decide that knowingly before a full rollout.
- *"Enabling `android:gwpAsanMode="always"` slows down every `malloc` like ASan."* **False.** Despite the name, `"always"` means **this app process opts into GWP-ASan sampling on every launch** (instead of process-level coin-flip sampling), while inside the process only a tiny fraction of allocations use the small fixed guard-page pool—keeping CPU overhead effectively **0%** and safe for Google Play production.
- *"`SIGABRT` means a null pointer in C++."* Never: null pointers raise `SIGSEGV`. `SIGABRT` means code explicitly called `abort()` because an invariant check failed—always look for the **`Abort message:`** line in the tombstone or `logcat` right above the register dump.
- *"If `ApplicationExitInfo` reports `REASON_CRASH_NATIVE`, Crashlytics already caught it."* Only if you added and initialized the **Crashlytics NDK** module (`firebase-crashlytics-ndk`); the Java-only Crashlytics SDK installs `Thread.UncaughtExceptionHandler`, which **never runs** on `SIGSEGV` or `SIGABRT`.

### 8 · ✅❌ Pros & cons
| ✅ Pros of Out-of-Process Tombstones + GWP-ASan / HWASan | ❌ Costs |
|---|---|
| `crash_dump64` captures reliable backtraces even when the app's stack or heap is completely smashed | Cannot run custom Kotlin cleanup logic at the moment of a `SIGSEGV` |
| **GWP-ASan** pinpoints production use-after-free & heap overflows with both alloc and free stacks at ~0% CPU cost | Probabilistic sampling means rare bugs need fleet scale (thousands of sessions) to trigger inside the guarded pool |
| **HWASan** finds heap and stack corruption with high probability at the access itself (tags can collide, about 1 in 256, and accesses inside the same 16 bytes can escape) | Requires an `arm64-v8a` device and ~10–35% extra RAM in debug/QA builds |

### 9 · 🎯 When to use / avoid
| Do this | Instead of |
|---|---|
| Set `android:gwpAsanMode="always"` in `AndroidManifest.xml` and parse `ApplicationExitInfo` tombstones | Guessing for weeks why Scudo `free()` randomly aborts in production |
| Run instrumentation / fuzz tests under **HWASan** (`-fsanitize=hwaddress`) in CI | Relying on code review alone to spot C++ off-by-one and lifetime bugs 🔴 |
| Enable lightweight UBSan traps (`-fsanitize=bounds -fsanitize-trap=bounds`) on untrusted C++ parsers | Letting an out-of-bounds index silently corrupt adjacent heap state into an exploitable CVE 🔴 |
| Use `llvm-symbolizer --inlines` matched by `BuildId` | Using legacy `addr2line` without verifying `BuildId` (misses inlined C++ templates/lambdas) |

### 10 · 🔍 How to observe it
- **Live crash stream during reproduction:** Run `adb logcat -b crash` to see clean tombstones without application log noise, or `adb bugreport` to pull full `/data/tombstones/` files including open fd tables and memory maps.
- **Stream `logcat` directly through `ndk-stack`:**
  `adb logcat | ndk-stack -sym app/build/intermediates/merged_native_libs/debug/mergeDebugNativeLibs/out/lib/arm64-v8a`
  symbolizes native stack traces live in your terminal the instant a crash occurs.
- **Attach LLDB in Android Studio:** Choose **Run → Edit Configurations → Debugger → Debug Type: Dual (Java + Native)** (or **Native Only**) to set breakpoints simultaneously in Kotlin and C++, inspect registers, and evaluate `watchpoints` on memory addresses being corrupted.

### 11 · 📚 References
- [Diagnose Native Crashes — Android Open Source Project (`source.android.com`)](https://source.android.com/docs/core/tests/debug/native-crash) — definitive guide to every tombstone field, signal code, and common crash classes.
- [GWP-ASan: Zero-Overhead Production Heap Bug Detection (`developer.android.com`)](https://developer.android.com/ndk/guides/gwp-asan) — enabling `gwpAsanMode` and reading allocation/deallocation traces.
- [Hardware-Assisted AddressSanitizer (HWASan) Guide (`developer.android.com`)](https://developer.android.com/ndk/guides/hwasan) — configuring ARM64 pointer-tagging sanitization in CMake/Gradle. It needs `ANDROID_STL=c++_shared`, and a detected fault ends the app with `SIGABRT` and a report.
- [AddressSanitizer (ASan) (`developer.android.com`)](https://developer.android.com/ndk/guides/asan) — the older setup, marked unsupported since 2023.
- [15 · Crashes, ANRs & Observability](15-crash-anr-and-observability.md) · [18 · Security & Privacy](18-security-and-privacy.md)

---

## Exercises

The first three need only the opening of the chapter.

**1.** `NativeMath` is moved to the package `com.example.core.math`. The app compiles. What happens at the first call, and what are the two ways to repair it?

<details>
<summary>Answer</summary>

`UnsatisfiedLinkError: No implementation found for ...`, and the message lists `Java_com_example_core_math_NativeMath_add`. The library still loads; only the name is not found.

Either rename the C function to match, or stop depending on names and register the functions yourself with `RegisterNatives` in `JNI_OnLoad`. The second way fails as soon as the library is loaded and not at the first call, which makes the mistake hard to miss.

</details>

**2.** A tombstone says `signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x000000000000000c`, and frame `#00` is in a function that takes a `Picture *` from the opening. Which field was read? What would you conclude from `fault addr 0x000000741a204000` instead?

<details>
<summary>Answer</summary>

`0xc` is 12. The field at distance 12 is `height`, so the code read `height` through a null pointer.

The large address looks like a real one but nothing is there now. It may be memory that was freed or unmapped, or a pointer that was never set or was overwritten. The address alone does not say which. A missing null check is not the first suspect. Run the case under HWASan; for freed memory it reports who freed it.

</details>

**3.** Find the two mistakes:

```c
static jobject listener;

JNIEXPORT void JNICALL
Java_com_example_hello_Sensor_start(JNIEnv *env, jobject thiz, jobject l) {
    listener = l;
    startWorkerThread(env);      /* the worker calls a method on listener */
}
```

<details>
<summary>Answer</summary>

`listener = l` keeps a local reference after the call returns. It needs `(*env)->NewGlobalRef(env, l)`, and a matching `DeleteGlobalRef` when the work stops.

`startWorkerThread(env)` gives this thread's `env` to another thread. Store the `JavaVM` (from `JNI_OnLoad` or `GetJavaVM`), let the worker call `AttachCurrentThread` to get its own `env`, and `DetachCurrentThread` before it ends.

There is a third point to notice. If the worker's class lookup uses `FindClass`, it will not find the app's own classes, so look them up beforehand.

</details>

**4.** A filter handles 1,048,576 pixels. One JNI call costs about 115 ns, and the work per pixel is 1 ns in C++ and 3 ns in Kotlin. Compare Kotlin alone, one JNI call per pixel, and one call for the whole picture.

<details>
<summary>Answer</summary>

- Kotlin alone: `1,048,576 × 3 ns ≈ 3.1 ms`.
- One call per pixel: `1,048,576 × (115 + 1) ns ≈ 121.6 ms`, about 39 times slower than Kotlin.
- One call: `115 ns + 1,048,576 × 1 ns ≈ 1.05 ms`, about 3 times faster than Kotlin, if the pixels need no copying.

(115 ns is Google's published figure from a 2016 phone. A new phone is faster, and the proportion is what matters.) A picture of 100 pixels would take 0.3 µs in Kotlin and 0.2 µs in C++. Nobody would notice, and you would own a native library.

</details>

**5.** `llvm-objdump -p libpdf.so` prints `align 2**12` for its `LOAD` lines. The library came inside a dependency and you have no source. What does it mean, and what can you do?

<details>
<summary>Answer</summary>

`2**12` is 4,096. The library was linked for 4 KB pages and will not load normally on a phone with 16 KB pages. If the app targets API 35 or higher, Google Play will not accept updates containing it from 1 February 2027.

You cannot repair the file from outside. Look for a newer version of the dependency first; ask the vendor; otherwise replace it, or put the feature behind a server. Compressing the libraries in the app (`useLegacyPackaging`) does not help, because it changes how the file is stored and not how it was linked. Then add a check to your build, so that the next such library is noticed on the day it arrives.

</details>

**6.** Play shows crashes in `free()` with `Abort message: 'Scudo ERROR: corrupted chunk header'`. They hit 1 session in 2,000, with a different caller each time. A colleague wants to add null checks around the callers. What do you say, and what do you do?

<details>
<summary>Answer</summary>

Null checks address a different fault. The allocator found that the notes it keeps beside each block of memory were overwritten. Some code wrote outside its own block *earlier*, and `free()` is only where it was noticed. Different callers fit that picture.

Run the native tests, and the suspicious feature by hand, in an HWASan build, which stops at the wrong write itself. In production, set `android:gwpAsanMode="always"`: a small random share of allocations is watched, and over many users one of the reports will contain the wrong access together with where the memory was allocated and freed. Keep the symbol files for that release, or the report will be numbers.

</details>

You can now call native code without leaking or crashing, decide whether it is worth the trouble, build it for phones with 16 KB pages, and read the report when it fails. [Chapter 30](30-graphics-shaders-camera-and-connectivity.md) meets the same buffers from the camera's side. If you do not need it, go back to the [README's route](README.md).

---

## Precise definitions

The words from the opening and the sections, together, each with its meaning and with what a professional has to know about it.

**NDK vs JNI**. **NDK (Native Development Kit)** is the toolchain and platform C/C++ library bundle (Clang/LLD compiler, CMake integration, `liblog`, `AAudio`, Vulkan headers). **JNI (Java Native Interface)** is the binary calling convention connecting managed Kotlin/Java bytecode to native machine code.

*In practice:* You can write pure JNI glue without touching NDK media/graphics APIs, and you can build native libraries in **Rust** (`cargo-ndk`) that speak JNI without writing C++.

**`JavaVM*` vs `JNIEnv*`**. **`JavaVM*`** represents the **entire ART runtime instance** inside your Linux process (one per app process, safe to cache globally and share across all threads). **`JNIEnv*`** is a **thread-local context pointer** tied to one specific OS thread.

*In practice:* Caching `JNIEnv*` in a C++ global or passing it into `std::thread` is instant Undefined Behavior (`SIGABRT` under CheckJNI, `SIGSEGV` in release). Always cache `JavaVM*` and obtain `JNIEnv*` per thread via `GetEnv` / `AttachCurrentThread`.

**Opaque `jobject` Handle vs Raw Heap Pointer**. A `jobject` (`jstring`, `jbyteArray`, `jclass`) is **not** the memory address of the Kotlin object. It is an encoded **serial-number handle** into an ART `IndirectReferenceTable`.

*In practice:* Because ART uses moving garbage collectors (`Concurrent Copying` and Android 16+ `Generational Concurrent Mark-Compact`), the underlying object can move in RAM while your C++ function executes; ART updates the table entry behind the handle so the handle stays valid.

**ART Thread States (`kRunnable` vs `kNative`) & Mutator Lock**. The **mutator lock** is ART's reader-writer coordination lock over the managed heap. A thread in **`kRunnable`** holds shared access to read/mutate Kotlin objects directly; switching to **`kNative`** releases that lock while C++/Rust runs.

*In practice:* Releasing the mutator lock in `kNative` lets GC pause and compact managed threads concurrently without waiting for slow C++ code—at the rule that `kNative` code **cannot** touch raw heap pointers and briefly re-enters `kRunnable` inside `JNIEnv` calls.

**Local Ref vs Global Ref vs Weak Global Ref**. **Local Ref:** automatic temporary handle scoped to the current JNI call frame on *one* thread. **Global Ref (`NewGlobalRef`):** thread-independent strong root that pins object liveness across calls until `DeleteGlobalRef`. **Weak Global Ref (`NewWeakGlobalRef`):** cross-thread handle that allows GC collection.

*In practice:* Forgetting `DeleteLocalRef` inside a C++ loop silently pins every loop object in ART's heap until JNI return or `DetachCurrentThread` (`OutOfMemoryError` on `API 26+`; `512`-slot overflow `SIGABRT` on `API < 26`); forgetting `DeleteGlobalRef` leaks forever; dereferencing a `jweak` without `NewLocalRef` races with GC.

**ABI (`arm64-v8a`, `armeabi-v7a`, `x86_64`)**. **Application Binary Interface**: the exact binary contract specifying CPU instruction set, register width, endianness, SIMD extensions, and C++ struct/calling layout.

*In practice:* **`arm64-v8a`** powers modern 64-bit ARM phones (AArch64 + mandatory NEON SIMD); **`x86_64`** powers Intel/AMD emulators and Chromebooks; **`armeabi-v7a`** is legacy 32-bit ARM. An `.so` compiled for one ABI cannot load into a process running another.

**ELF Shared Library (`.so`) & `PT_LOAD` Segments**. **ELF (Executable and Linkable Format)** is Android's native binary format for `.so` libraries. **`PT_LOAD` segments** are contiguous slices of the `.so` file (`R-X` machine code vs `RW-` mutable globals) mapped into virtual RAM by Bionic's dynamic linker (`linker64`) via `mmap()`.

*In practice:* The linker maps whole segments on hardware page boundaries to enforce **`W^X`** (*Write XOR Execute*: a memory page can be writable or executable, never both). If `PT_LOAD` alignment (`p_align`) is `4,096` (`2**12`) instead of `16,384` (`2**14`), a `16 KB` kernel cannot isolate `R-X` code from `RW-` data on separate pages and aborts `dlopen()`.

**Virtual Memory Page (`4 KB` vs `16 KB`) & TLB**. A **page** is the smallest fixed-size block (`4,096` B vs `16,384` B) the CPU's MMU translates from virtual to physical RAM. The **TLB (Translation Lookaside Buffer)** is tiny on-core silicon caching recent `virtual page → physical frame` translations.

*In practice:* Quadrupling page size from `4 KB` to `16 KB` lets each TLB slot cover **4× more memory**, cutting TLB miss stalls during cold start, Compose rendering, camera pipelines, and ML inference—at the cost of slightly higher padding per mapping.

**Tombstone & POSIX Signals (`SIGSEGV`, `SIGABRT`, `SIGBUS`)**. Synchronous/process-fatal OS signals delivered by the kernel or `libc` when native invariants break, captured by Android's `debuggerd` / `crash_dump` into a structured **tombstone** file (`/data/tombstones/` and `ApplicationExitInfo`).

*In practice:* **`SIGSEGV`**: invalid virtual address or page permission violation (`0x0` null pointer, use-after-unmap). **`SIGABRT`**: deliberate self-termination (`abort()`, CheckJNI violation, Scudo heap corruption). **`SIGBUS`**: unaligned hardware access or truncated `mmap` file read.

**CMake vs `ndk-build` vs Prefab**. **CMake** is the standard cross-platform native build generator wired into AGP (`externalNativeBuild`). **`ndk-build`** (`Android.mk`) is the legacy Make wrapper. **Prefab** is Google's protocol for distributing prebuilt C/C++ headers and `.so` binaries inside Maven `.aar` dependencies.

*In practice:* Prefer **CMake + Prefab** (`find_package(oboe REQUIRED CONFIG)`) for all modern C++ modules so native libraries resolve cleanly from Gradle version catalogs without vendoring `.so` files into Git.

**Sanitizers (`HWASan`, `ASan`, `GWP-ASan`)**. Compiler and allocator instrumentation tools that turn silent C/C++ memory corruption (buffer overflows, use-after-free, double-free) into immediate, attributable crash reports.

*In practice:* **HWASan** uses ARM64 Top-Byte-Ignore hardware pointer tags in debug/QA (~10–35% RAM cost); **ASan**, its predecessor, uses shadow memory (~2–3× RAM) and is no longer supported on Android; **GWP-ASan** samples allocations onto hardware guard pages **in production** with near-zero overhead.

### The whole path on one page

For your second visit: how the parts of this chapter fit together, and the four facts that shaped them.

```mermaid
flowchart LR
    KT["Kotlin Caller (ART kRunnable)"]
    JNI["JNI Bridge (JNIEnv* Thread-Local)"]
    IRT["Indirect Ref Tables (Local / Global)"]
    CPP["Native C++ / Rust (.so Machine Code)"]
    DBB["DirectByteBuffer: never moves, no copy"]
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

| Forcing constraint | Mechanism it forced in Android |
|---|---|
| **ART compacts live heap objects concurrently (`CC` / `CMC` GC)** | `jobject` is an indirect table handle, never a raw C++ pointer; across standard JNI calls, threads transition from `kRunnable` (holding ART's shared **mutator lock** to access managed objects) to `kNative` (releasing that lock so GC never stalls on C++). |
| **JNI dispatch must avoid global locks on hot paths** | `JNIEnv*` is strictly thread-local (`art::JNIEnvExt`), storing that single thread's local reference stack and pending exception slot without mutex contention. |
| **CPU TLB hardware caches only ~1,000–2,000 page translations** | Moving ARM64 kernels from `4 KB` to `16 KB` pages quadruples TLB reach, forcing ELF `PT_LOAD` segments and uncompressed APK `.so` offsets onto `16,384`-byte boundaries. |
| **A corrupted C++ stack/heap cannot safely write its own crash dump** | Unhandled native faults (`SIGSEGV`, `SIGABRT`) trap via Bionic's signal handler to an out-of-process `crash_dump64` helper via `ptrace` to record a tombstone. |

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
    KotlinCloseablePeer --> DirectByteBufferArena : shares memory that never moves
    NativeEngineImpl --> DirectByteBufferArena : SIMD read/write
    NativeEngineImpl --> ScopedJniEnvGuard : RAII attach/detach thread
```

See the companion [Android Design Patterns Guide](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md) for full pattern catalogs across Android subsystems:

| Native / JNI Mechanism | Pattern | Why it qualifies | Participants & Runtime Wiring |
|---|---|---|---|
| Kotlin `Closeable` wrapper + `external fun` glue (`ZeroCopyAudioDsp`) | [Adapter / Bridge](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | Translates idiomatic Kotlin types, exceptions, and `Closeable` lifecycles into C ABI pointers (`jlong` handle + `JNIEnv*`) while allowing the native engine (`C++` vs `Rust`) to vary independently. | Abstraction = Kotlin `Closeable` class · Implementor = C++/Rust struct behind `jlong` handle · Bridge transport = JNI symbol table (`RegisterNatives`). |
| `jobject` / `jclass` / `jweak` Indirect References | [Opaque Handle / Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | C++ holds an immutable indirect token rather than a raw `mirror::Object*` address so ART's moving GC can relocate the real object transparently behind the table. | Client = C++ native code · Proxy/Handle = `jobject` slot key · Directory = `art::IndirectReferenceTable` (Local, Global, Weak Global) · RealSubject = heap object. |
| `ScopedJniEnv` (`AttachCurrentThread` / `DetachCurrentThread`) & `ScopedLocalFrame` | **RAII / Scope Guard** ([Resource Lifecycle](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md)) ✅ canonical | Binds resource acquisition (`AttachCurrentThread` or `PushLocalFrame`) to C++ stack-object construction and guarantees deterministic release in the destructor across every early-return branch. | Guard = stack-allocated `ScopedJniEnv` · Resource = `art::Thread*` attachment (`JNIEnv*`) · Owner = `JavaVM*`. |
| `ByteBuffer.allocateDirect` + `GetDirectBufferAddress` | **Zero-Copy Shared Arena** ([Flyweight / Buffer Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md)) 🟡 approximate | Eliminates per-frame serialization and heap allocation by letting Kotlin and C++ operate on one shared block of memory that never moves. | Owner = Kotlin `ByteBuffer` · Consumer = C++ `float*` / `uint8_t*` · Contract = `ByteOrder.nativeOrder()` + owner liveness. |
| Caching `JNIEnv*` in a C++ Singleton | **Anti-Pattern (Broken Singleton)** 🔴 | Treats a strictly thread-local context (`art::JNIEnvExt`) as a process-wide singleton, causing cross-thread data races and CheckJNI aborts. | Store `JavaVM*` as the process singleton instead, and resolve `JNIEnv*` per thread. |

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

- **Q6 · Senior · A pure-Kotlin team has zero `src/main/cpp` folder, yet the Google Play Console reports their release (target API 36) as incompatible with `16 KB` pages. How does that happen and how do you audit it?**
  **A.** Google Play's `16 KB` requirement covers apps that target API 35 or higher; from 1 February 2027 updates without support cannot be released. It concerns **every** 64-bit `.so` in the merged `.aab`, and transitive Maven `.aar` dependencies (ML/barcode SDKs, PDF/map engines, SQLCipher, WebRTC, NDK crash plugins) bundle prebuilt `.so` files even in pure-Kotlin apps (Android 16's compatibility mode, `android:pageSizeCompat`, is not the support that Play asks for). Inspect the release bundle via Android Studio's **APK Analyzer** (Alignment column) or run `llvm-objdump -p <lib>.so | grep LOAD` across every merged `arm64-v8a` and `x86_64` `.so`. Any library reporting `align 2**12` (`4,096` B) instead of `align 2**14` (`16,384` B) identifies the offending AAR that must be upgraded or replaced.

- **Q7 · Senior · Walk through what happens when a Kotlin callback invoked from C++ via `env->CallVoidMethod(...)` throws an exception.**
  **A.** `CallVoidMethod` does **not** throw a C++ exception or unwind the C++ stack. It sets ART's thread-local pending-exception flag and returns control to the very next C++ statement. While an exception is pending (`env->ExceptionCheck() == JNI_TRUE`), the JNI specification forbids calling almost every JNI function except a narrow cleanup allowlist (`ExceptionDescribe`, `ExceptionClear`, `ExceptionOccurred`, `DeleteLocalRef`, `DeleteGlobalRef`, `DeleteWeakGlobalRef`, `PopLocalFrame`, `Release*` array/string/critical functions, and `MonitorExit`). Calling `NewStringUTF` or another `Call*Method` next causes ART CheckJNI to abort the process (`SIGABRT`). C++ must immediately check `ExceptionCheck()`, release native resources, and either `ExceptionClear()` + recover or return directly to Kotlin so the exception propagates naturally.

- **Q8 · Senior · When are `@FastNative` and `@CriticalNative` safe to use, and how can misusing them cause an ANR, `VerifyError`, or register-corruption crash?**
  **A.** Standard JNI transitions the thread from `kRunnable` to `kNative`, releasing the shared ART mutator lock so GC can run concurrently. `@FastNative` and `@CriticalNative` **skip that transition**, keeping the thread in `kRunnable` holding the mutator lock. `@CriticalNative` additionally requires a `static` method with **only primitive parameters/return** (throwing `VerifyError` at class verification if placed on a non-`static` or reference-taking Kotlin method), omits `JNIEnv*` and `jclass` in C++ (silently shifting and corrupting registers if C++ includes them), and requires explicit `env->RegisterNatives` in `JNI_OnLoad` on `API 26–30` (`Java_...` dynamic lookup works only on `API 31+`, and `API <= 25` ignores the annotation completely). Blocking on I/O, mutexes, or multi-millisecond loops inside either annotation stalls ART GC thread-flip checkpoints and freezes every managed thread until ANR.

- **Q9 · Staff · Production tombstones show `signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x0000000000000020` in `libvideo.so (BuildId: a1b2...)`. How do you diagnose this before even opening the IDE?**
  **A.** First, `SEGV_MAPERR` at tiny positive address `0x20` (`32` decimal) is the classic signature of a **`nullptr` (`0x0`) C++/C struct or class pointer dereferenced at member byte offset `32` (`0x20`)**—not random heap corruption. Second, check register `x0` (often `this` or first pointer parameter on AArch64) in the tombstone register dump—if `x0 == 0x0`, the caller passed null (typically a teardown race where `nativeRelease()` ran on the UI thread while a background worker still called `nativeProcessFrame()`). Third, verify your archived unstripped `libvideo.so` matches `BuildId: a1b2...` via `llvm-readelf -n`, then run `llvm-symbolizer --inlines --obj=libvideo.so <pc>` to pinpoint the exact struct field and inlined call chain.

- **Q10 · Staff · Why must a multi-`.so` C++ Android app use `ANDROID_STL=c++_shared` instead of `c++_static`, and what subtle Gradle/NDK version trap comes with it?**
  **A.** If `libA.so` and `libB.so` both link `c++_static`, each embeds its own private copy of `libc++` globals, allocator metadata, `std::locale` facets, and RTTI/exception type tables—violating the C++ One Definition Rule (`ODR`). Allocating a `std::string` in `libA.so` and freeing/resizing it in `libB.so`, or catching exceptions across them, corrupts heap state or fails `dynamic_cast`. Using `c++_shared` routes all `.so` libraries to a single `libc++_shared.so`. Because `libc++` is **backward-compatible** (newer `libc++_shared.so` supports binaries compiled against older NDKs, *never* older `libc++_shared.so` running newer NDK code), your app module's `ndkVersion` must be `>=` the NDK version used by every Prefab/AAR dependency in the graph.

- **Q11 · Staff · You are migrating a security-critical media metadata parser from C++ to Rust (`jni-rs` / `UniFFI`). Which three boundary bugs can STILL crash the Android process in Rust if you aren't careful?**
  **A.** (1) **Letting a Rust `panic!` reach an `extern "system"` / `extern "C"` JNI boundary:** Undefined Behavior prior to Rust 1.81 and a guaranteed process abort (`SIGABRT`) in Rust 1.81+—every JNI entry point must wrap work in `std::panic::catch_unwind` (or use `UniFFI`, which wraps calls automatically) and translate panics to clean Java exceptions via `env.throw_new(...)`. (2) **Missing `16 KB` ELF alignment on older Cargo/NDK setups:** unless using NDK r28+ via updated `cargo-ndk` or passing the `max-page-size` and `common-page-size` linker flags, `librust_parser.so` gets `align 2**12` and fails `dlopen` on `16 KB` devices. (3) **JNI contract violations:** Rust's borrow checker enforces Rust lifetimes, *not* ART JNI rules—leaking `JObject` local refs inside a 10,000-iteration loop on an attached native thread (`env.with_local_frame(...)` or explicit deletion required) silently pins and leaks heap objects until JNI return or `DetachCurrentThread` on `API 26+` (and overflows the `512`-slot table on `API < 26`), while calling JNI methods with an ART exception pending still aborts CheckJNI.

- **Q12 · Staff · Intermittent `SIGABRT: scudo: corrupted chunk header` crashes hit 0.08% of production sessions inside random `free()` calls, and you cannot reproduce them in QA. How do you catch the exact root cause?**
  **A.** `corrupted chunk header` inside `free()` means an earlier **heap buffer overflow** or **use-after-free** overwrote Scudo's chunk header checksum; the crash stack shows the innocent `free()`, not the guilty write. Take a two-pronged approach: (1) In CI/QA, run instrumentation and fuzz tests on an **HWASan** (`-fsanitize=hwaddress`) build to catch deterministic overflows immediately; (2) In production, ship `android:gwpAsanMode="always"` on `<application>` in `AndroidManifest.xml` together with `ndk.debugSymbolLevel = "FULL"` and `ApplicationExitInfo` / Play Vitals monitoring. When a sampled allocation hits its `PROT_NONE` guard page or freed page in the field, **GWP-ASan** turns the delayed mystery `SIGABRT` into an immediate `SIGSEGV` tombstone containing **all three symbolized stack traces**: the offending write/read, the original `malloc`/`new`, and the `free`/`delete`.

---

## ✅ Best practices checklist

- 🔴 **Upgrade to AGP `8.5.1+` (or `9.x`) and NDK `r28+`**, and gate CI on `llvm-objdump -p` (`LOAD ... align 2**14`), the RELRO check and `zipalign -c -P 16` across **every** merged `.so` (including transitive AARs).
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
- 🟠 **Promote `jweak` (`NewWeakGlobalRef`) atomically via `env->NewLocalRef(weakRef)`** and null-check the resulting local ref—never rely on a racy `IsSameObject(weakRef, nullptr)` check before calling a method.
- 🟠 **Pass strings containing emojis / arbitrary Unicode via UTF-16 (`NewString`) or UTF-8 `ByteArray`**, never raw 4-byte UTF-8 into Modified-UTF-8 `NewStringUTF`.
- 🟠 **Set `ndk.debugSymbolLevel = "FULL"` on `release` builds**, keep `-Wl,--build-id=sha1`, archive unstripped `.so` binaries per tag, and upload symbols to Crashlytics/Sentry in CI.
- 🟠 **Use `ANDROID_STL=c++_shared`** whenever two or more `.so` libraries in your app use C++, and pin `ndkVersion` to `>=` every Prefab dependency's NDK.
- 🟠 **Include `arm64-v8a` and `x86_64` in App Bundle builds** so Windows/Linux CI emulators run native tests at hardware speed with zero download size penalty for ARM phone users.
- 🟢 **Read GWP-ASan reports, and consider `android:gwpAsanMode="always"`** to find use-after-free and heap overflows in production. Android 14+ samples about 1% of launches without it; `"always"` also turns a found fault into a crash.
- 🟢 **Run QA / CI native test suites under HWASan, and separately with UBSan**, and enable `-fvisibility=hidden` + `-Wl,--gc-sections` on every CMake target.
- 🟢 **Prefer Rust (`Mozilla UniFFI` / `cargo-ndk`)** for new cross-platform parsers, cryptography, and state engines where C++ manual memory management offers no hardware API advantage.

---

**Previous:** [← 28 · Media Playback, ExoPlayer & MediaPlayer](28-media-exoplayer-mediaplayer-pipeline.md) · **Index:** [README](README.md) · **Next:** [30 · Custom Graphics, AGSL Shaders, CameraX & BLE/NFC →](30-graphics-shaders-camera-and-connectivity.md)
