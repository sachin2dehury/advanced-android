# 19 · Android Platform Internals

> This chapter explains **the machine underneath the SDK**: the kernel, zygote, Binder, ART, memory manager, renderer, input pipeline, storage, power, security, and package manager that make ordinary Android APIs behave the way they do.

**In this chapter:** [The Android stack](#the-android-stack-linux-plus-a-mobile-contract) · [Boot and process creation](#boot-and-process-creation-init-zygote-usap-webview-zygote) · [system_server](#system_server-and-framework-services) · [Binder](#binder-androids-control-plane) · [ART](#art-dex-dex2oat-jitaot-profiles-and-multidex-) · [Rendering](#rendering-pipeline-choreographer-rendernode-renderthread-hwui-surfaceflinger) · [Storage](#storage-and-filesystem-fbe-cede-direct-boot-scoped-storage-uris) · [Explore it yourself](#how-to-explore-platform-internals-yourself)

| Honesty tag | Use in this chapter |
|---|---|
| ✅ Canonical | Public Android architecture and official docs. |
| 🟡 Approximate | Device-dependent numbers such as buffers, budgets, PSS, and pool sizing. |
| 🔵 Historical | Dalvik, ART 5.0 full AOT, MultiDex history, instant apps. |
| 🔴 Anti-pattern | Huge Bundles, raw paths, hidden APIs, client-only trust, background polling. |

| Five force | Platform mechanism |
|---|---|
| Memory pressure | zygote COW, PSS, LMKD, zram, freezer, ART GC |
| Frame deadline | Choreographer, RenderThread, SurfaceFlinger, input batching, Binder priority inheritance |
| Process lifecycle | ActivityManager states, zygote forks, cached kills/freezes, update kills |
| Security sandbox | UIDs, SELinux, seccomp, Binder identity, AppOps, KeyMint |
| Fragmentation | HALs, targetSdk gates, AAB splits, compatibility services |---

## The Android stack: Linux plus a mobile contract

**In one line:** Android is Linux plus Binder, ART, framework services, app sandboxing, LMKD, wakelocks, logd, and mobile policy.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Linux owns scheduling, memory, files, credentials, and devices. |
| Mechanic | Android adds Binder, ashmem/memfd, LMKD, wakelocks, paranoid networking, per-UID firewalling, and logd. |
| Mechanic | HAL/vendor layers isolate device-specific code. |
| Mechanic | Native daemons hold privileged responsibilities. |
| Mechanic | ART executes dex and manages JIT/AOT/GC. |
| Mechanic | system_server hosts framework services. |
| Mechanic | Apps are per-UID processes forked from zygote. |
| Mechanic | Most SDK calls are facades over Binder services. |

```mermaid
flowchart TB
K[Linux kernel: scheduler cgroups SELinux Binder ashmem/memfd wakelocks logd]-->H[HAL/vendor services]
H-->N[Native daemons: init vold installd netd servicemanager SurfaceFlinger]
N-->A[ART: dex verifier JIT AOT GC JNI]
A-->F[Framework in system_server]
F-->P[Apps: ActivityThread Looper Binder proxies]
P-.Binder.->F
F-.HAL IPC.->H
```
### ⚠️ Caveats & gotchas

- ⚠️ AOSP is not every OEM detail.
- ⚠️ Private Linux paths are diagnostics, not app APIs.
- ⚠️ RSS overstates shared memory.
- ⚠️ Kernel behavior can dominate app symptoms.
- ⚠️ logd buffers are finite.

### 🧠 Misconceptions

- 🧠 Android is not just Java with screens.
- 🧠 A manager call may be remote policy.
- 🧠 Fragmentation drives compatibility gates.

### 📚 References

- <https://source.android.com/docs/core>
- <https://source.android.com/docs/core/architecture>
- <https://developer.android.com/guide>

---

## Boot and process creation: init, zygote, USAP, WebView zygote

**In one line:** Zygote preloads framework code and forks apps with copy-on-write so process start is fast enough for mobile.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | init parses .rc files and starts core services. |
| Mechanic | app_process starts zygote and ART. |
| Mechanic | zygote preloads framework classes, resources, native libraries. |
| Mechanic | system_server is forked from zygote. |
| Mechanic | Apps are forked on demand or specialized from USAP when enabled. |
| Mechanic | Copy-on-write shares preloaded heap/code pages. |
| Mechanic | WebView zygote preloads WebView libraries/resources. |
| Mechanic | ActivityThread.main installs the main Looper. |

```mermaid
flowchart TD
B[Bootloader verified boot]-->K[Kernel]
K-->I[init + .rc files]
I-->Z[zygote app_process]
Z-->P[preload framework classes/resources]
P-->SS[fork system_server]
SS-->AMS[AMS/ATMS needs app process]
AMS-->D{USAP pool?}
D--yes-->U[specialize unspecialized app process]
D--no-->F[fork on demand]
U-->App[ActivityThread.main]
F-->App
P-.copy-on-write shared pages.->App
```
### ⚠️ Caveats & gotchas

- ⚠️ USAP is config-dependent.
- ⚠️ ContentProviders run before Application.onCreate.
- ⚠️ Mutable statics dirty shared pages.
- ⚠️ Process start still pays app class loading and resources.
- ⚠️ File descriptor hygiene matters.

### 🧠 Misconceptions

- 🧠 A process start is not a fresh JVM.
- 🧠 Application is not VM birth.
- 🧠 Startup begins before Application code.

### 📚 References

- <https://source.android.com/docs/core/runtime/zygote>
- <https://developer.android.com/topic/performance/appstartup>

---

## system_server and framework services

**In one line:** system_server is the shared framework brain; most SDK calls are Binder calls into policy services.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | SystemServer starts Java framework services. |
| Mechanic | ActivityManagerService manages process state, services, broadcasts. |
| Mechanic | ActivityTaskManagerService manages activities/tasks. |
| Mechanic | WindowManagerService manages windows, surfaces, focus, insets. |
| Mechanic | PackageManagerService parses packages, signatures, permissions. |
| Mechanic | PowerManagerService manages wakefulness, wakelocks, idle, thermal. |
| Mechanic | InputManagerService and NotificationManagerService centralize input/notifications. |
| Mechanic | App managers are often Binder proxies. |


### ⚠️ Caveats & gotchas

- ⚠️ A busy system_server can ANR many apps.
- ⚠️ Package queries are targetSdk-gated.
- ⚠️ Service locks are global bottlenecks.
- ⚠️ OEM changes matter.
- ⚠️ Do not poll services per frame.

### 🧠 Misconceptions

- 🧠 SDK managers are not always local.
- 🧠 Your app can ANR because system_server is blocked.
- 🧠 startActivity is a system transaction.

### 📚 References

- <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/services/java/com/android/server/SystemServer.java>
- <https://developer.android.com/topic/performance/vitals/anr>

---

## Binder: Androids control plane

**In one line:** Binder is object-oriented IPC with per-call security identity, kernel references, bounded buffers, thread pools, and priority inheritance.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Processes talk to /dev/binder through a mapped transaction buffer. |
| Mechanic | IBinder is the interface; Binder is local; BinderProxy is remote. |
| Mechanic | AIDL generates Stub and Proxy classes. |
| Mechanic | Parcel marshals values, binders, and file descriptors. |
| Mechanic | The driver tracks references and death. |
| Mechanic | getCallingUid exposes per-call identity. |
| Mechanic | Server binder thread pools handle transactions. |
| Mechanic | Priority inheritance reduces inversion. |

```mermaid
sequenceDiagram
participant A as App thread
participant P as AIDL Proxy/BinderProxy
participant D as /dev/binder driver
participant T as Server binder thread
participant S as AIDL Stub/Binder
A->>P: method(args)
P->>P: Parcel marshal
P->>D: transaction
D->>T: wake + priority inheritance
T->>S: onTransact + getCallingUid
S-->>D: reply/exception
D-->>P: reply
P-->>A: return or DeadObjectException
```
### ⚠️ Caveats & gotchas

- ⚠️ Binder is fast, not free.
- ⚠️ Synchronous calls block callers.
- ⚠️ Oneway is not durable delivery.
- ⚠️ RemoteException and DeadObjectException are normal.
- ⚠️ Do not trust remote inputs.

### 🧠 Misconceptions

- 🧠 Binder is more than serialization.
- 🧠 A Java call can wake another process.
- 🧠 Security checks belong at Binder boundary.

### 📚 References

- <https://source.android.com/docs/core/architecture/ipc/binder-overview>
- <https://source.android.com/docs/core/architecture/aidl>
- <https://developer.android.com/guide/components/aidl>

---

## Binder limits: transaction buffer, thread exhaustion, death, CursorWindow

**In one line:** Binder is a small control channel, not storage or streaming.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | The transaction buffer is roughly 1 MB per process shared by in-flight calls. |
| Mechanic | TransactionTooLargeException often surfaces in onSaveInstanceState. |
| Mechanic | CursorWindow is commonly about 2 MB. |
| Mechanic | Bound services, Messenger, ContentProvider, ResultReceiver, PendingIntent use Binder patterns. |
| Mechanic | linkToDeath observes remote process death. |
| Mechanic | DeadObjectException means reconnect. |
| Mechanic | Binder thread pools are bounded. |
| Mechanic | Oneway still consumes queues. |


### ⚠️ Caveats & gotchas

- ⚠️ Do not put feeds or bitmaps in Bundles.
- ⚠️ Avoid synchronous callback loops.
- ⚠️ Large Cursor rows can fail.
- ⚠️ Frozen cached recipients complicate IPC.
- ⚠️ Pass URIs/file descriptors for large data.

### 🧠 Misconceptions

- 🧠 Bundle is not a cache.
- 🧠 Thread pools are intentionally bounded.
- 🧠 Failures appear far from bad payload.

### Binder transaction traced: app SDK call → kernel → server `onTransact`

Starting from an app-side call to a hypothetical `IUserService.getUserSummary(id)`:

```
1. App thread calls userServiceProxy.getUserSummary("u42")
   └─ Generated Proxy.getUserSummary writes Parcel:
        data.writeInterfaceToken(DESCRIPTOR)   // ~30 bytes
        data.writeString("u42")                // 4 bytes + string
   └─ BinderProxy.transact(TRANSACTION_code, data, reply, 0)

2. Kernel /dev/binder driver
   └─ Copies the Parcel into the target process's shared 1 MB transaction buffer
      (this buffer is ~1 MB per process, shared across ALL in-flight calls)
   └─ Wakes a free thread from the server's Binder thread pool
   └─ Applies priority inheritance: server thread runs at caller's priority

3. Server Binder thread executes UserServiceStub.onTransact(TRANSACTION_code, data, reply, 0)
   └─ data.enforceInterface(DESCRIPTOR)        // security check
   └─ id = data.readString()                   // "u42"
   └─ result = getUserSummary(id)              // actual implementation
   └─ reply.writeNoException()
   └─ reply.writeTypedObject(result, 0)

4. Kernel copies reply Parcel back; caller's BinderProxy.transact() returns.
   App thread resumes with the filled reply Parcel.
```

**Why `TransactionTooLargeException` appears in `onSaveInstanceState`**: when rotating or backgrounding, `ActivityThread` marshals the entire `Bundle` from `onSaveInstanceState` through a synchronous Binder call to `ActivityManagerService`. The ~1 MB buffer is shared: if the Bundle contains bitmaps, large Parcelable lists, or nested Bundles, the marshal exceeds the buffer and the exception surfaces at the Binder layer — not at the `Bundle.putXxx` call where the data was inserted. The fix is to persist large state in Room/DataStore and save only scalar IDs.

### 📚 References

- <https://developer.android.com/reference/android/os/TransactionTooLargeException>
- <https://developer.android.com/reference/android/database/CursorWindow>

---

## ART: dex, dex2oat, JIT/AOT, profiles, and MultiDex 🔵

**In one line:** ART verifies dex, interprets cold code, JITs hot code, records profiles, and background-compiles hot methods.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Dex has indexed string/type/field/method pools. |
| Mechanic | One dex has the 64K method reference limit. |
| Mechanic | Install-time verification checks safety. |
| Mechanic | Cold methods can run interpreted. |
| Mechanic | JIT compiles hot methods and records profiles. |
| Mechanic | Background dex2oat produces odex/vdex/art artifacts. |
| Mechanic | Baseline Profiles are shipped profiles. |
| Mechanic | Macrobenchmark CompilationMode controls measured state. |

```mermaid
flowchart LR
Dex[classes.dex]-->Verify[install-time verify]
Verify-->Interp[interpret cold code]
Interp-->JIT[JIT hot code + collect profile]
JIT-->Prof[profile]
Prof-->OAT[background dex2oat]
BP[Baseline Profile]-->OAT
OAT-->Run[odex/vdex/art improves later runs]
```
### ⚠️ Caveats & gotchas

- ⚠️ MultiDex solves references, not startup.
- ⚠️ Debug builds lie.
- ⚠️ cmd package compile changes device state.
- ⚠️ R8 keep rules can undo shrink benefits.
- ⚠️ Profile quality matters.

### 🧠 Misconceptions

- 🧠 ART is not purely JIT or AOT.
- 🧠 Baseline Profiles feed runtime compilation.
- 🧠 Full AOT made installs slow historically.

### One method traced through ART's compilation lifecycle

Consider `CheckoutViewModel.loadCart()`, called frequently during the checkout flow:

```
Install (adb install or Play delivery)
  └─ dex2oat runs verify-only: checks bytecode safety, produces .vdex (verified dex)
     No native compiled code yet; method exists as dex bytecode only.

First cold start (no profile, no .odex)
  └─ ART interpreter executes loadCart() bytecode directly.
     Performance: slow (~10× vs compiled), but correct.

After ~30 invocations (JIT hot threshold, approximate)
  └─ JIT compiler kicks in: compiles loadCart() to native code in memory.
     Performance: fast from this point in the current process.
     Profile daemon records: "loadCart is hot" → writes to /data/misc/profiles/cur/0/<pkg>/primary.prof

Background dex2oat (on idle+charging, typically within the first 24 h)
  └─ Reads primary.prof → compiles only profiled methods.
     Produces .odex (native code) and updated .vdex/.art.
     loadCart() is now AOT-compiled and memory-mapped at startup.

Subsequent cold starts
  └─ ART maps .odex into the process; loadCart() runs native code immediately.
     Interpreter phase is skipped for all profiled methods.
```

**Baseline Profile short-circuit**: if you ship a `baseline.prof` (generated by Macrobenchmark with `BaselineProfileRule`), Play installs it alongside the APK. On first install, `dex2oat` compiles all profiled methods before the app ever runs — skipping the interpreted and JIT phases entirely for startup-critical code. Without a Baseline Profile, users experience the slow interpreted path on every fresh install until background compilation catches up.

**Observing compilation state**: `adb shell cmd package compile -m speed-profile -f <pkg>` forces AOT from current profile. `adb shell dumpsys package <pkg>` shows `compilation filter` per split. `CompilationMode.DEFAULT` in Macrobenchmark measures the as-installed state; `CompilationMode.FULL` measures worst-case cold start.

### 📚 References

- <https://source.android.com/docs/core/runtime>
- <https://developer.android.com/topic/performance/baselineprofiles/overview>
- <https://developer.android.com/build/multidex>
- 14-performance-and-memory.md

---

## ART memory and GC: moving objects on a capped heap

**In one line:** ART uses image/zygote/allocation/large-object spaces, TLABs, and generational concurrent copying GC under a hard app heap limit.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Image and zygote spaces contain shared preloaded objects. |
| Mechanic | Allocation space holds ordinary app objects. |
| Mechanic | Large-object space handles large allocations. |
| Mechanic | TLABs make allocation cheap. |
| Mechanic | Concurrent copying collectors move objects. |
| Mechanic | JNI uses local/global/weak refs, not raw pointers. |
| Mechanic | GC_FOR_ALLOC signals allocation pressure. |
| Mechanic | largeHeap raises limits only where allowed. |


### ⚠️ Caveats & gotchas

- ⚠️ OOM can happen while device RAM is free.
- ⚠️ Native/graphics memory contributes to PSS.
- ⚠️ Per-frame allocation causes GC CPU and pauses.
- ⚠️ Raw object addresses are invalid.
- ⚠️ Use onTrimMemory for caches.

### 🧠 Misconceptions

- 🧠 Free RAM is not app heap.
- 🧠 GC is CPU and pauses.
- 🧠 largeHeap is rarely a fix.

### 📚 References

- <https://source.android.com/docs/core/runtime/gc-debug>
- <https://developer.android.com/topic/performance/memory-overview>
- <https://developer.android.com/training/articles/perf-jni>

---

## OS memory: PSS, RSS, USS, zram, LMKD, oom_adj, cached app freezer

**In one line:** Android keeps apps cached, measures shared memory with PSS, and kills/freezes by importance when pressure threatens foreground UX.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | RSS counts shared pages fully; PSS divides shared pages. |
| Mechanic | Android uses zram instead of traditional disk swap. |
| Mechanic | oom_adj bands include foreground, visible, perceptible, service, cached, empty. |
| Mechanic | LMKD kills least-important victims. |
| Mechanic | Modern kernels use PSI pressure. |
| Mechanic | Zygote pages reduce PSS until dirtied. |
| Mechanic | Android 14+ freezes cached apps around 10 seconds after cached. |
| Mechanic | Frozen apps cannot run or GC until unfrozen. |


### ⚠️ Caveats & gotchas

- ⚠️ No callback is guaranteed before kill.
- ⚠️ Frozen apps may have TCP sockets closed.
- ⚠️ Sync Binder to frozen process can kill recipient.
- ⚠️ Cached does not mean executing.
- ⚠️ Singleton state disappears.

### 🧠 Misconceptions

- 🧠 Kills are policy-driven.
- 🧠 PSS beats RSS for app blame.
- 🧠 Freezer is not an app API.

### 📚 References

- <https://source.android.com/docs/core/perf/cached-apps-freezer>
- <https://source.android.com/docs/core/perf/lmkd>
- <https://developer.android.com/topic/performance/memory-management>

---

## Rendering pipeline: Choreographer, RenderNode, RenderThread, HWUI, SurfaceFlinger

**In one line:** A frame travels from VSYNC-app to app traversal, RenderThread/HWUI, BufferQueue, SurfaceFlinger, HWC/GPU, and display.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Choreographer schedules input, animation, traversal. |
| Mechanic | Measure/layout/draw builds RenderNode display lists. |
| Mechanic | RenderThread drives HWUI/GPU commands. |
| Mechanic | Surface/BufferQueue decouples producer and consumer. |
| Mechanic | SurfaceControl describes layers. |
| Mechanic | SurfaceFlinger composes with GPU or hardware overlays. |
| Mechanic | VSYNC-app and VSYNC-sf offsets coordinate production/composition. |
| Mechanic | 60/90/120 Hz budgets are 16.67/11.11/8.33 ms before overhead. |

```mermaid
flowchart LR
V[VSYNC-app]-->C[Choreographer]
C-->I[input]
I-->A[animation]
A-->T[traversal measure/layout/draw]
T-->R[RenderNode display lists]
R-->RT[RenderThread/HWUI]
RT-->BQ[Surface BufferQueue]
BQ-->SF[SurfaceFlinger VSYNC-sf]
SF-->HWC[GPU or hardware overlay]
HWC-->D[display]
```
### ⚠️ Caveats & gotchas

- ⚠️ Jank is a missed present deadline or high latency frame.
- ⚠️ Triple buffering can add latency.
- ⚠️ VRR changes budget.
- ⚠️ Too many layers stress SF/HWC.
- ⚠️ Use frame timeline.

### 🧠 Misconceptions

- 🧠 Drawing is not only main thread.
- 🧠 Triple buffering is not magic.
- 🧠 High refresh shrinks margin.

### One frame traced from VSYNC to display, showing where jank appears

At 60 Hz the deadline is **16.67 ms**. The VSYNC signal is split into two offsets: VSYNC-app (wakes app) and VSYNC-sf (wakes SurfaceFlinger), typically a few milliseconds apart.

```
T=0 ms     VSYNC-app fires
           └─ Choreographer.doFrame() wakes on main thread
              1. Input callbacks (process pending MotionEvents)
              2. Animation callbacks (ValueAnimator, ObjectAnimator)
              3. Traversal callback (ViewRootImpl.performTraversals)
                 └─ measure() → layout() → draw()
                    └─ draw() builds RenderNode display lists

T≈2-5 ms   Main thread posts display list to RenderThread and returns to Looper
           └─ RenderThread.syncAndDrawFrame()
              └─ HWUI translates display lists to OpenGL/Vulkan commands
              └─ GPU executes draw calls (async)

T≈8-14 ms  GPU finishes; app dequeues buffer from BufferQueue and queues it

T≈14 ms    VSYNC-sf fires
           └─ SurfaceFlinger latches the newest buffer from each app's BufferQueue
           └─ HWC (Hardware Composer) evaluates layers:
                - Overlay capable → hardware plane, no GPU composite cost
                - Overlay not capable → GPU composition (extra ~1-2 ms)
           └─ SurfaceFlinger calls setReleaseFence, submits to display

T≈16.67 ms Frame presented on screen ✅
```

**Where jank appears**:

| Symptom in Perfetto | Root cause |
|---|---|
| Main thread slice > 5 ms in traversal | Inflation, complex layouts, binding work on main thread |
| RenderThread GPU fence wait > 8 ms | Heavy shader, too many draw calls, large textures |
| SurfaceFlinger composition slice long | Too many layers; HWC fell back to GPU composition |
| `Missed vsync` marker in frame timeline | App did not dequeue buffer before VSYNC-sf |
| Scheduler preemption during traversal | CPU contended; check freq/thermal tracks in Perfetto |

**Perfetto frame timeline** (`adb shell perfetto`) shows the app deadline, actual end, and SurfaceFlinger composition timeline per frame. A missed present deadline that is caused by RenderThread or GPU is invisible on the main thread — which is why "the main thread looks idle but jank persists" is a common diagnostic trap.

### 📚 References

- <https://developer.android.com/topic/performance/vitals/render>
- <https://developer.android.com/topic/performance/tracing>
- <https://source.android.com/docs/core/graphics>

---

## Input: InputReader, InputDispatcher, input channels, touch batching

**In one line:** Input is centrally read, targeted by window policy, delivered over an input channel, and consumed by the app main thread.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | InputReader reads evdev. |
| Mechanic | InputDispatcher targets windows from WMS state. |
| Mechanic | InputChannel/socket pairs deliver to ViewRootImpl. |
| Mechanic | Main thread consumes MotionEvent/key events. |
| Mechanic | 5-second input-dispatch ANR protects user control. |
| Mechanic | Touch movement can be batched to vsync. |
| Mechanic | MotionEvent history contains intermediate samples. |
| Mechanic | Focus, overlays, IME, accessibility affect dispatch. |


### ⚠️ Caveats & gotchas

- ⚠️ Do not hold pooled MotionEvents.
- ⚠️ Main-thread stalls block input.
- ⚠️ System gesture edges matter.
- ⚠️ ANR cause can precede handler.
- ⚠️ Use history for smooth paths.

### 🧠 Misconceptions

- 🧠 Touches are batched.
- 🧠 Click code is not the only risk.
- 🧠 Input is global policy.

### 📚 References

- <https://source.android.com/docs/core/interaction/input>
- <https://developer.android.com/reference/android/view/MotionEvent>
- <https://developer.android.com/topic/performance/vitals/anr>

---

## Handler, Looper, MessageQueue at OS level

**In one line:** A Looper is an epoll-backed event pump with timed messages, native file descriptors, eventfd wakeups, nativePollOnce, and sync barriers.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | MessageQueue.next computes timeouts. |
| Mechanic | nativePollOnce blocks in epoll. |
| Mechanic | Enqueue wakes through eventfd/pipe. |
| Mechanic | One UI thread avoids many locks. |
| Mechanic | Sync barriers let asynchronous Choreographer work jump normal messages. |
| Mechanic | IdleHandlers run only when idle. |
| Mechanic | Handlers are not durable schedulers. |
| Mechanic | API detail lives in chapter 13. |


### ⚠️ Caveats & gotchas

- ⚠️ post does not make work cheap.
- ⚠️ Idle may never arrive.
- ⚠️ Hidden barriers are unsafe.
- ⚠️ Blocked main cannot poll input/Binder/frames.
- ⚠️ Use WorkManager for durable work.

### 🧠 Misconceptions

- 🧠 Main usually sleeps in epoll.
- 🧠 FIFO has exceptions.
- 🧠 One bad callback starves all.

### 📚 References

- <https://cs.android.com/android/platform/superproject/main/+/main:frameworks/base/core/java/android/os/MessageQueue.java>
- <https://developer.android.com/reference/android/os/Handler>
- 13-concurrency-and-background-work.md

---

## Storage and filesystem: FBE, CE/DE, Direct Boot, scoped storage, URIs

**In one line:** Android storage is encrypted per user/app and increasingly mediated through providers and URIs rather than raw shared paths.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | FBE separates credential-encrypted CE and device-encrypted DE storage. |
| Mechanic | Direct Boot can access only DE data before unlock. |
| Mechanic | /data/data/<pkg> is isolated by UID and SELinux. |
| Mechanic | MediaStore, SAF, FUSE/sdcardfs-style layers mediate shared storage. |
| Mechanic | StorageManager exposes volumes/quotas/state. |
| Mechanic | FileProvider grants temporary URI access. |
| Mechanic | URIs encode user/provider permission. |
| Mechanic | Scoped storage prevents broad scraping. |


### ⚠️ Caveats & gotchas

- ⚠️ CE unavailable before unlock.
- ⚠️ Persist URI grants when needed.
- ⚠️ External paths are not durable IDs.
- ⚠️ Stream large files.
- ⚠️ DE data should be minimal.

### 🧠 Misconceptions

- 🧠 /sdcard is policy.
- 🧠 Encryption is not all-or-nothing.
- 🧠 File paths are replaced by URIs.

### 📚 References

- <https://developer.android.com/training/articles/direct-boot>
- <https://developer.android.com/training/data-storage>
- <https://source.android.com/docs/security/features/encryption/file-based>

---

## Power: wakelocks, Doze, app standby, CPU governors, big.LITTLE, thermal

**In one line:** Android saves battery by suspending, batching, scaling CPU cores, and throttling heat; benchmarks must record this context.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Kernel wakelocks prevent suspend. |
| Mechanic | PowerManagerService tracks wakefulness. |
| Mechanic | Doze batches alarms/jobs/network. |
| Mechanic | App standby buckets throttle rare apps. |
| Mechanic | CPU governors choose frequency. |
| Mechanic | big.LITTLE scheduling changes core performance. |
| Mechanic | Thermal APIs expose headroom. |
| Mechanic | batterystats attributes blame. |


### ⚠️ Caveats & gotchas

- ⚠️ Wakelocks do not prevent LMKD.
- ⚠️ High priority work is limited.
- ⚠️ Thermal regressions appear later.
- ⚠️ Little-core benchmarks lie.
- ⚠️ Release locks in finally.

### 🧠 Misconceptions

- 🧠 Benchmarks measure system state.
- 🧠 Doze is not just network.
- 🧠 Battery is shared.

### 📚 References

- <https://developer.android.com/training/monitoring-device-state/doze-standby>
- <https://developer.android.com/reference/android/os/PowerManager>
- <https://source.android.com/docs/core/power>

---

## Security enforcement: UIDs, SELinux, seccomp, verified boot, KeyMint, permissions

**In one line:** Android security is layered from Linux UIDs and SELinux to Binder caller identity, AppOps, verified boot, and hardware-backed keys.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | Every app has a Linux UID and SELinux domain. |
| Mechanic | seccomp reduces syscall attack surface. |
| Mechanic | Verified boot/dm-verity protect partitions. |
| Mechanic | Keystore/KeyMint can keep keys non-exportable in TEE/StrongBox. |
| Mechanic | Services check permissions using Binder caller identity. |
| Mechanic | AppOps adds operation-level policy. |
| Mechanic | checkPermission consults package permission state. |
| Mechanic | HAL/native access remains SELinux constrained. |


### ⚠️ Caveats & gotchas

- ⚠️ Permission grant is not sufficient.
- ⚠️ TEE keys do not protect plaintext after decryption.
- ⚠️ Root/custom OS changes guarantees.
- ⚠️ Client checks are not server trust.
- ⚠️ Cross-link chapter 18.

### 🧠 Misconceptions

- 🧠 Runtime permission is not unlimited access.
- 🧠 Encryption is not magic in memory.
- 🧠 Caller UID cannot be spoofed through Binder.

### 📚 References

- 18-security-and-privacy.md
- <https://source.android.com/docs/security/features/selinux>
- <https://source.android.com/docs/security/features/verifiedboot>
- <https://developer.android.com/privacy-and-security/keystore>

---

## Package management and install: APK/AAB, split APKs, PackageInstaller, dex2oat

**In one line:** Installation parses split packages, verifies signatures/policy, prepares dex, updates package state, and kills old processes when code changes.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | AAB lets Play generate split APKs. |
| Mechanic | Base/config/dynamic feature/asset splits reduce download. |
| Mechanic | PackageInstaller sessions stage transactional writes. |
| Mechanic | PackageManagerService parses manifests/signatures/permissions. |
| Mechanic | Install verification and Play Protect may run. |
| Mechanic | dex2oat/artd/installd prepare code. |
| Mechanic | Updates can kill running processes. |
| Mechanic | Instant apps are specialized limited experiences 🔵. |


### ⚠️ Caveats & gotchas

- ⚠️ Dynamic feature code may be absent.
- ⚠️ Fresh install/update/restore differ.
- ⚠️ Do not keep update-critical state only in memory.
- ⚠️ Dex state affects first launch.
- ⚠️ Cross-link chapter 16.

### 🧠 Misconceptions

- 🧠 Play often installs multiple splits.
- 🧠 Update is process boundary.
- 🧠 Optional modules need absence handling.

### 📚 References

- 16-gradle-build-r8-delivery.md
- <https://developer.android.com/guide/app-bundle>
- <https://developer.android.com/reference/android/content/pm/PackageInstaller>

---

## How to explore platform internals yourself

**In one line:** Use dumpsys, service list, Perfetto, atrace, logcat, cs.android.com, and frameworks/base to verify every platform claim.

### 🏗️ How it works internally

| Part | Internal detail |`n|---|---|
| Mechanic | service list shows Binder services. |
| Mechanic | dumpsys activity/window/package/meminfo/procstats reveal state. |
| Mechanic | Perfetto correlates app/kernel/Binder/render/freq/thermal. |
| Mechanic | atrace remains useful. |
| Mechanic | logcat system/events expose framework and ART tags. |
| Mechanic | cs.android.com maps API to implementation. |
| Mechanic | frameworks/base is highest-value Java tree. |
| Mechanic | art/runtime and frameworks/native explain runtime/native paths. |


### ⚠️ Caveats & gotchas

- ⚠️ dumpsys is not stable app API.
- ⚠️ Some data requires userdebug/root.
- ⚠️ AOSP main may differ from device branch.
- ⚠️ Keep traces focused.
- ⚠️ Official docs first.

### 🧠 Misconceptions

- 🧠 Internals are debugger tools.
- 🧠 Source alone is not device config.
- 🧠 If unobservable, mark approximate.

### 📚 References

- <https://source.android.com/docs/core/tests/debug>
- <https://developer.android.com/topic/performance/tracing>
- <https://perfetto.dev/docs/>
- <https://cs.android.com/android/platform/superproject/main>

---

## Quick-reference internals matrix

| Area | Why it exists | Observe | Avoid |`n|---|---|---|---|
| The Android stack | Android is Linux plus Binder, ART, framework services, app sandboxing, LMKD, wakelocks, logd, and mobile policy. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Boot and process creation | Zygote preloads framework code and forks apps with copy-on-write so process start is fast enough for mobile. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| system_server and framework services | system_server is the shared framework brain; most SDK calls are Binder calls into policy services. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Binder | Binder is object-oriented IPC with per-call security identity, kernel references, bounded buffers, thread pools, and priority inheritance. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Binder limits | Binder is a small control channel, not storage or streaming. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| ART | ART verifies dex, interprets cold code, JITs hot code, records profiles, and background-compiles hot methods. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| ART memory and GC | ART uses image/zygote/allocation/large-object spaces, TLABs, and generational concurrent copying GC under a hard app heap limit. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| OS memory | Android keeps apps cached, measures shared memory with PSS, and kills/freezes by importance when pressure threatens foreground UX. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Rendering pipeline | A frame travels from VSYNC-app to app traversal, RenderThread/HWUI, BufferQueue, SurfaceFlinger, HWC/GPU, and display. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Input | Input is centrally read, targeted by window policy, delivered over an input channel, and consumed by the app main thread. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Handler, Looper, MessageQueue at OS level | A Looper is an epoll-backed event pump with timed messages, native file descriptors, eventfd wakeups, nativePollOnce, and sync barriers. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Storage and filesystem | Android storage is encrypted per user/app and increasingly mediated through providers and URIs rather than raw shared paths. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Power | Android saves battery by suspending, batching, scaling CPU cores, and throttling heat; benchmarks must record this context. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Security enforcement | Android security is layered from Linux UIDs and SELinux to Binder caller identity, AppOps, verified boot, and hardware-backed keys. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| Package management and install | Installation parses split packages, verifies signatures/policy, prepares dex, updates package state, and kills old processes when code changes. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |
| How to explore platform internals yourself | Use dumpsys, service list, Perfetto, atrace, logcat, cs.android.com, and frameworks/base to verify every platform claim. | Perfetto, dumpsys, logcat, AOSP source | Assuming SDK calls are local/free |

---

---

## Precise definitions that matter in platform work

| Term | Precise definition | Informal gloss | Why senior engineers care |
|---|---|---|---|
| **Cold start** | A launch where no app process for the package exists, so ActivityManager must obtain a process from zygote/USAP, load package code/resources, install providers, run `Application`, then create the first component. | “The app was not already alive.” | It includes zygote specialization, class loading, provider init, Binder calls, and first frame; optimizing only `Application.onCreate` misses much of it. |
| **Warm / hot start** | Warm: process exists but Activity must be recreated or brought forward. Hot: process and target Activity state are already mostly resident and resumed quickly. | “Some of the machine is already warm.” | Benchmark results are meaningless unless the launch state is named. |
| **ANR** | A framework-detected responsiveness failure, such as input dispatch not completing, broadcast/service timeout, or no response from a monitored app/system thread. | “The system waited too long.” | ANR is not the same as a crash, jank, or freeze; the owning timeout and blocked thread matter. |
| **Jank** | A frame whose actual present timing misses or violates its expected frame timeline deadline/latency target. | “A visible frame hitch.” | It can be caused by app main, RenderThread, GPU, SurfaceFlinger, scheduler, GC, Binder, or thermal throttling. |
| **Frozen frame** | A frame delay so long the same visual content remains presented for a user-visible interval; Play Vitals treats very slow frames separately from ordinary slow frames. | “The UI visibly stops.” | Diagnose with frame timeline plus main-thread stack, not with crash tools. |
| **AOT** | Ahead-of-time compilation of dex methods into native code before execution, usually by `dex2oat` according to install/profile policy. | “Compile before running.” | Faster execution can cost install time, storage, and battery. |
| **JIT** | Runtime compilation of methods identified as hot while the app executes. | “Compile after observing real use.” | Improves hot paths but first runs may be interpreted and profile-dependent. |
| **Interpreted** | ART executes dex bytecode through the interpreter without native compiled code for that method. | “Run bytecode directly.” | Cold code can be correct but slower; debug comparisons often confuse this. |
| **Thread-safe** | Correct under concurrent calls according to the class contract. | “Safe from multiple threads.” | It does not imply atomic compound operations or reentrancy. |
| **Reentrant** | A function/object remains correct if called again before the previous invocation completes, often through callbacks. | “Safe if it calls back into itself.” | Binder callbacks while holding locks often fail this property. |
| **Atomic** | An operation appears indivisible with respect to other concurrent operations. | “All-or-nothing at one point.” | Atomic field writes do not make a multi-step protocol thread-safe. |
| **Memory leak** | A live reference path keeps objects reachable even though the program will never use them again. | “Accidentally still reachable.” | Different from retention (deliberate cache) and churn (short-lived allocation rate). |
| **Retention** | Objects are intentionally kept reachable, usually caches/state. | “Still held on purpose.” | May be correct but can increase PSS and LMKD risk. |
| **Churn** | High allocation/free rate with low long-term retained size. | “Garbage treadmill.” | Causes GC CPU and jank without a classic leak. |
| **Blocking** | Occupying a thread while waiting for I/O, lock, Binder reply, sleep, or other completion. | “Thread cannot do other work.” | Blocking main blocks input, frames, Binder callbacks, and lifecycle dispatch. |
| **Suspending** | Kotlin coroutine state machine saves continuation and returns the thread to the dispatcher until resumed. | “Logical wait without keeping the thread.” | A suspending function can still block internally if it calls blocking APIs on the wrong dispatcher. |

---

## Staff-level internal walkthroughs

### `startActivity()` end-to-end

1. App code calls `Context.startActivity`; in an Activity this flows through `Instrumentation.execStartActivity`.
2. The client-side framework packages the `Intent`, options, resolved calling identity, and result token into Binder calls toward `ActivityTaskManagerService` / `ActivityManagerService` in `system_server`.
3. `system_server` resolves the target through `PackageManagerService`, checks exported/permission/package-visibility rules, updates task/activity records, and decides whether a process exists.
4. If no suitable process exists, AMS asks zygote or the USAP pool to create/specialize one; the child starts `ActivityThread.main`, binds the application, installs providers, and calls into the launch transaction machinery.
5. The client process receives a transaction through `ClientTransaction`/`ActivityThread`, creates the Activity, attaches a window, and eventually schedules traversal through `ViewRootImpl` and `Choreographer`.
6. The first frame is not “activity started”; it is a later render pipeline event involving measure/layout/draw, RenderThread, BufferQueue, SurfaceFlinger, and display present.
7. Failure can happen at every boundary: package resolution, permission denial, zygote latency, provider startup, Binder congestion, main-thread work, or SurfaceFlinger composition.

### Binder AIDL generated-code shape

```java
// 🟡 Approximate shape of generated AIDL; exact code changes by Android branch/tooling.
public interface IUserService extends android.os.IInterface {
  UserSummary getUserSummary(String id) throws android.os.RemoteException;

  abstract class Stub extends android.os.Binder implements IUserService {
    public boolean onTransact(int code, Parcel data, Parcel reply, int flags) {
      data.enforceInterface(DESCRIPTOR);
      String id = data.readString();
      UserSummary result = this.getUserSummary(id); // local service implementation
      reply.writeNoException();
      reply.writeTypedObject(result, 0);
      return true;
    }
  }

  final class Proxy implements IUserService {
    public UserSummary getUserSummary(String id) throws RemoteException {
      Parcel data = Parcel.obtain();
      Parcel reply = Parcel.obtain();
      data.writeInterfaceToken(DESCRIPTOR);
      data.writeString(id);
      remote.transact(TRANSACTION_getUserSummary, data, reply, 0); // synchronous Binder
      reply.readException();
      return reply.readTypedObject(UserSummary.CREATOR);
    }
  }
}
```

The important point is ownership and direction: the client owns a `BinderProxy`, the server owns a `Binder` node, and the kernel driver owns the cross-process reference table and transaction routing. The server method runs on a Binder thread, not magically on the client thread; if the server takes a lock and calls back synchronously into the client, you can create reentrancy and deadlock hazards.

### Frame production end-to-end

1. `DisplayEventReceiver` wakes `Choreographer` for VSYNC-app.
2. `Choreographer#doFrame` drains input, animation, and traversal callbacks in priority order.
3. `ViewRootImpl#performTraversals` runs measure/layout/draw and records display lists into `RenderNode`s.
4. Main thread synchronizes display-list changes to `RenderThread`; HWUI builds GPU work.
5. The app dequeues a buffer from its `BufferQueue`, renders, queues the buffer, and returns to the Looper.
6. `SurfaceFlinger` wakes on VSYNC-sf, latches buffers, chooses hardware overlay vs GPU composition through HWC, and submits the final frame.
7. Perfetto frame timeline lets you separate app deadline misses from SurfaceFlinger/GPU/display issues.

---

## 🧩 Design patterns in play

```mermaid
classDiagram
    class AppClient
    class BinderProxy
    class BinderDriver
    class BinderStub
    class SystemService
    AppClient --> BinderProxy : owns remote handle
    BinderProxy --> BinderDriver : transact(Parcel)
    BinderDriver --> BinderStub : routes to node/thread
    BinderStub --> SystemService : dispatches method
```

| Component | Pattern | Why it qualifies | Participants |
|---|---|---|---|
| `ServiceManager` + `getSystemService()` | [Service Locator](../android-design-patterns/06-architectural-patterns.md#service-locator) 🟡 | Apps ask a registry for named system capabilities instead of constructing services. This is not DI; the dependency direction is app → locator → Binder handle. | Locator = `ServiceManager`/`ContextImpl`; Service = Binder handle; Client = app manager wrapper such as `ActivityManager`. |
| AIDL `Stub` / `Proxy` | [Proxy](../android-design-patterns/04-structural-patterns.md#proxy) ✅ | Client calls a local object that represents a remote service; the proxy marshals into `Parcel` and delegates to `/dev/binder`. | Subject = AIDL interface; Proxy = generated `Proxy`; RealSubject = service implementation behind `Stub`; Transport = Binder driver. |
| `Binder` permission checks | [Protection Proxy](../android-design-patterns/04-structural-patterns.md#proxy) ✅ | The boundary checks caller UID/PID/AppOps before allowing the real operation. | Proxy/guard = framework service method; Subject = privileged operation; Client = calling UID; Policy = PMS/AppOps/SELinux. |
| `Choreographer` callback queues | [Observer](../android-design-patterns/05-behavioral-patterns.md#observer) 🟡 | Frame callbacks subscribe to vsync-driven phases, but delivery is ordered by callback type and sync barriers rather than a generic Subject list. | Subject-like source = `DisplayEventReceiver`/`Choreographer`; Observers = input/animation/traversal callbacks; Owner = main `Looper`. |
| `Handler` + `Message` | [Command](../android-design-patterns/05-behavioral-patterns.md#command) ✅ | Work is packaged as `Message`/`Runnable` and executed later by a `Handler` receiver on its owning Looper thread. | Command = `Message`/`Runnable`; Receiver = `Handler` target; Invoker = `MessageQueue`/`Looper`; Client = caller posting work. |
| `PackageInstaller.Session` | [Builder](../android-design-patterns/03-creational-patterns.md#builder) / Unit of Work 🟡 | A session accumulates install data/options and commits atomically later. It is session-oriented, not classic GoF Builder only. | Builder/session = `PackageInstaller.Session`; Product = staged install; Director = installer app/Play; Committer = PMS/installd. |
| `BitmapFactory` naming contrast | **not** GoF Factory Method despite the name 🔴 | `BitmapFactory` is mostly a static factory façade; subclasses do not override a factory method to vary product creation. | Static creator = `BitmapFactory`; Product = `Bitmap`; Decoder internals choose implementation. See [Factory](../android-design-patterns/03-creational-patterns.md#factory-method). |
| Zygote process model | [Prototype](../android-design-patterns/03-creational-patterns.md#prototype) 🟡 | New app processes are forked from a pre-initialized prototype VM image using copy-on-write. It is OS `fork`, not an OO `clone()` API. | Prototype = zygote; Clone = app process; Shared state = preloaded pages; Specializer = AMS/zygote protocol. |
| `SurfaceFlinger` composition choice | [Strategy](../android-design-patterns/05-behavioral-patterns.md#strategy) 🟡 | Composition can use GPU or hardware overlays depending on layer/device constraints. The strategy is selected by framework/native policy, not injected by app code. | Context = `SurfaceFlinger`; Strategies = GPU composition / HWC overlay; Inputs = layers, buffers, fences. |
| `ActivityThread` transaction handling | [Command](../android-design-patterns/05-behavioral-patterns.md#command) ✅ | `ClientTransaction` packages lifecycle operations to execute on the app main thread. | Command = lifecycle item/transaction; Receiver = `ActivityThread`; Invoker = system_server client lifecycle manager; Queue = main Looper. |

---

## 🎤 Senior-level questions

**Q:** Why did Android choose zygote fork + copy-on-write instead of starting a fresh VM for every app?

**A:** A fresh VM would reload framework classes, resources, native libraries, and ART metadata for every process, which is too slow and memory-heavy for mobile. Zygote preloads common state once, then forks app processes so clean pages are shared until written. The trade-off is that mutable global state and file descriptors must be fork-safe, and app startup still pays package-specific providers, resources, and class loading. USAP extends the idea by pre-forking app-independent work when device config enables it.

**Q:** Why is almost every SDK call treated as potentially remote?

**A:** Many manager APIs are thin wrappers around Binder handles to services in system_server or another process. The mechanism is generated or hand-written proxy code that writes a Parcel, enters /dev/binder, and runs service code on a Binder thread. This centralizes security and global policy, but it means a call that looks local can block on locks, service load, or another process. Senior code keeps such calls out of frame-critical loops unless measured.

**Q:** Production users see TransactionTooLargeException only when rotating or backgrounding. Diagnose it.

**A:** The failure usually happens when Activity state is marshalled through Binder during onSaveInstanceState, stop, or relaunch, not when the large object was first created. The Binder transaction buffer is roughly 1 MB per process and shared by in-flight transactions. Large Bundles, lists of Parcelables, bitmaps, or CursorWindow payloads can overflow it. The fix is to persist large state in Room/DataStore/files and save only IDs, scroll positions, and small primitives.

**Q:** Production traces show jank but the main thread looks mostly idle. Where do you look next?

**A:** Jank is a missed frame timeline deadline, not necessarily main-thread CPU. Inspect RenderThread, GPU completion, BufferQueue, SurfaceFlinger, HWC overlay decisions, sched/freq, GC, and Binder tracks in Perfetto. A heavy shader, buffer starvation, thermal throttling, or SurfaceFlinger composition issue can miss present deadlines even when app traversal is fine. The caveat is that UI code can still be the root cause through excessive invalidation or layer creation.

**Q:** Why can an app get OutOfMemoryError while the device still has free RAM?

**A:** ART enforces a per-app heap growth limit and also needs allocations to fit in suitable heap spaces. Native/graphics memory and zygote-shared PSS affect process pressure, while Java heap limits remain separate. Large-object fragmentation or a single oversized allocation can fail even if system RAM exists. largeHeap raises the cap on some devices but increases LMKD pressure and usually masks live-set design problems.

**Q:** A background app stops receiving timer callbacks but restarts quickly when opened. Diagnose it.

**A:** On modern Android the process may be cached and then frozen by the cached app freezer, especially Android 14+ robust freezer behavior. Frozen threads do not execute Java timers, Handler messages, or GC until the process is unfrozen by lifecycle elevation. The app remained in RAM, so reopening can be faster than a cold start, but background execution was intentionally stopped. Durable background work belongs in WorkManager/JobScheduler/foreground-service patterns, not cached-process timers.

**Q:** Why are Binder caller identity and SELinux both needed?

**A:** Binder identity lets framework services know the calling UID/PID for each transaction and apply permission/AppOps policy. SELinux constrains what processes, including privileged daemons, can access at the kernel object and service boundary. They defend different layers: framework authorization vs mandatory access control. The caveat is that runtime permission grant is still not the whole story because AppOps, foreground state, roles, and targetSdk policy can also deny operations.

**Q:** How do you distinguish ANR, jank, and a frozen frame in a bug report?

**A:** ANR is a framework timeout with traces: input dispatch, broadcast, service, or content provider timeouts. Jank is a frame timeline/presentation miss visible in rendering metrics. A frozen frame is an extreme visual stall where the same frame remains presented for a long interval. They can share root causes, such as main-thread blocking, but the evidence and tools differ: ANR traces and ActivityManager logs versus Perfetto frame timeline and rendering metrics.

**Q:** Why was ART designed as hybrid JIT + AOT + profile-guided compilation?

**A:** Dalvik-era JIT had warmup and steady-state costs, while early full-AOT ART made installs and updates expensive in time and storage. Modern ART verifies code, interprets cold methods, JITs hot methods, records profiles, and later runs dex2oat on profile-selected code. Baseline Profiles seed that process before organic usage exists. The trade-off is performance depends on compilation state, so benchmarks must specify CompilationMode.

**Q:** A senior reviewer sees Handler.post { heavyWork() } used to fix UI freezes. What should they say?

**A:** Posting only changes ordering; it does not make work non-blocking. If the posted block runs on the main Looper, it still prevents 
ativePollOnce from returning to input, Binder callbacks, and Choreographer frames. Heavy CPU belongs on Dispatchers.Default; blocking I/O belongs on Dispatchers.IO or a proper scheduler. Use Handler for main-thread ownership transitions, not as a performance primitive.


---

## ✅ Best practices checklist

- Treat framework manager calls as possible Binder IPC; keep them off hot UI paths unless measured.
- Keep Binder payloads small: pass IDs, URIs, filters, and file descriptors.
- Never store bitmaps, feeds, large Cursors, or object graphs in `Bundle`/Intent state.
- Design process death as normal; persist durable state and rebuild memory caches.
- Keep `Application.onCreate` and provider initialization tiny.
- Ship Baseline Profiles and benchmark with explicit `CompilationMode`.
- Optimize live set and allocation rate before considering `largeHeap`.
- Interpret memory with PSS plus native/graphics categories, not Java heap alone.
- Use Perfetto frame timeline for jank; inspect main, RenderThread, GPU, SurfaceFlinger, sched, freq, and binder together.
- Keep input handlers tiny and consume `MotionEvent` history when drawing gestures.
- Do not rely on cached background processes executing timers; use WorkManager/JobScheduler.
- Use CE for user data and DE only for direct-boot essentials.
- Prefer URIs and provider grants over raw shared-storage paths.
- Release wakelocks in `finally` with timeouts and verify with batterystats.
- Record thermal/frequency context for performance claims.
- Centralize permission-sensitive flows and expect AppOps/foreground policy.
- Test install, update, restore, dynamic-feature, and process-kill paths.
- Verify claims with `dumpsys`, `service list`, Perfetto, logcat, and AOSP.
- Avoid hidden APIs and private system paths in production app code.
- Cross-link app-facing detail to `13-concurrency-and-background-work.md`, `14-performance-and-memory.md`, `16-gradle-build-r8-delivery.md`, and `18-security-and-privacy.md`.

**Next:** [20 · Firebase & Google Play Services →](20-firebase-and-play-services.md)

