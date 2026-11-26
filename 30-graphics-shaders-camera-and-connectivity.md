# 30 · Custom Graphics, AGSL Shaders, CameraX & Device Hardware (BLE · NFC)

> **Canvas, Camera, and Bluetooth are NOT ordinary synchronous Kotlin function calls — they are command channels to independent hardware co-processors.**
> When you draw a custom UI effect, analyze a live camera feed, or write to a Bluetooth sensor, your code is negotiating with the **GPU** (via `RenderThread`), the **Image Signal Processor (`ISP`)** (via shared `HardwareBuffer` pools), and a **`2.4 GHz` or `13.56 MHz` radio controller** (via `BluetoothGatt` and `NfcService`). Every "mysterious" production bug in this space — `120 Hz` animation jank, a camera analyzer that silently freezes after the very first leaked frame, a BLE write that returns `false` with no exception, or an NFC tap that times out mid-handshake — happens when Kotlin code violates a co-processor's **buffer-ownership** or **single-in-flight state invariant**.

**In this chapter:** [Beginner mental model](#-beginner-mental-model--60-second-intuition) · [Precise definitions](#precise-definitions) · [Compose graphics, RenderNode & AGSL shaders](#compose-custom-graphics-rendernode-drawwithcache--agsl-shaders) · [CameraX, Camera2, ImageProxy & YUV strides](#camerax--camera2-pipeline--lifecycles-imageproxy-backpressure--yuv_420_888-strides) · [BLE permissions, CompanionDeviceManager & GATT queue](#bluetooth-low-energy-ble--permissions-companiondevicemanager--the-gatt-command-queue-invariant) · [NFC (NDEF & HCE) & sensor FIFO batching](#nfc-ndef--host-card-emulation--high-rate-sensor-batching) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Best practices](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy:** Imagine your app's Main Thread as a **busy restaurant manager** coordinating three specialized workshops next door:
> 1. **GPU `RenderNode` + AGSL Shaders = A Stencil Blueprint executed on 1,000 parallel airbrushes.** Instead of the manager hand-painting two million pixels one by one with a tiny brush (`Bitmap.setPixel` on the CPU), the manager hands a compact vector blueprint (`RenderNode` display list) and a math rule (`RuntimeShader`) to the GPU workshop (`RenderThread`), where thousands of airbrush nozzles spray every pixel simultaneously in under `1 ms`.
> 2. **CameraX `ImageProxy` = A Sushi Conveyor Belt with a strict 1-plate table limit.** The camera's Image Signal Processor (`ISP`) chef cycles fresh frames through a small `HardwareBuffer` ring (`3–6` plates), while CameraX's default `STRATEGY_KEEP_ONLY_LATEST` waiter (`ImageAnalysisNonBlockingAnalyzer`) serves your table **at most `1` plate (`mPostedImage`) at a time** — swapping newer frames onto a side tray (`mCachedImage`) until yours comes back. **You must return that plate via `imageProxy.close()`** (`imageProxy.use { ... }`): if an early `return` leaks **even Frame #1**, the waiter waits forever and **never calls `analyze()` again**! (Meanwhile, under `STRATEGY_BLOCK_PRODUCER` or raw `ImageReader.acquireLatestImage()`, leaking all `3–6` `maxImages` plates drains the entire kitchen ring and stalls the chef!)
> 3. **BLE GATT = A Walkie-Talkie on a single half-duplex radio channel.** Only one GATT request (`requestMtu`, `discoverServices`, `readCharacteristic`, `writeDescriptor`) can be in the air per `BluetoothGatt` connection at a time. If two coroutines press the talk button back-to-back without waiting for the `on...` confirmation callback, Android's Bluetooth stack **silently drops the second transmission** and returns `false`.

Use this 5-row compass to jump straight to what you are building or debugging:

| What you are building / debugging | Section to read | One rule to remember |
|---|---|---|
| Smooth `120 Hz` custom charts, transitions, or frosted-glass/ripple shaders | [Compose graphics & AGSL](#compose-custom-graphics-rendernode-drawwithcache--agsl-shaders) | Cache `Path`/`Brush`/`Shader` in `drawWithCache` and mutate transforms inside `graphicsLayer { }` so you skip recomposition and re-recording. |
| QR scanner, ML Kit / TFLite vision analyzer, or custom camera viewfinder | [CameraX & YUV strides](#camerax--camera2-pipeline--lifecycles-imageproxy-backpressure--yuv_420_888-strides) | Wrap every `ImageProxy` in `.use { }` so the `ImageReader` ring buffer never starves, and always read `rowStride`/`pixelStride` on `YUV_420_888` planes. |
| Pairing a fitness band, medical sensor, IoT lock, or OBD-II dongle over BLE | [BLE & GATT queue](#bluetooth-low-energy-ble--permissions-companiondevicemanager--the-gatt-command-queue-invariant) | Serialize every `BluetoothGatt` read/write/MTU/descriptor call through a single per-connection `Mutex` queue, and always call `gatt.close()` after disconnect. |
| Reading NFC tags (`NDEF`) or turning the phone into a tap badge / transit card (`HCE`) | [NFC & HCE](#nfc-ndef--host-card-emulation--high-rate-sensor-batching) | Use `enableReaderMode` while foregrounded; in `HostApduService`, return `null` and call `sendResponseApdu()` asynchronously if crypto signing exceeds a few milliseconds. |
| Step tracking, workout motion logging, or `60–200 Hz` IMU head/tilt tracking | [Sensor FIFO batching](#nfc-ndef--host-card-emulation--high-rate-sensor-batching) | Pass `maxReportLatencyUs > 0` whenever UI is not rendering live motion so the low-power Sensor Hub batches samples while the main CPU sleeps. |

```mermaid
flowchart LR
    CPU["App Process (Kotlin / Main & Coroutines)"] --> RN["RenderThread (RenderNode + AGSL)"]
    RN --> GPU["GPU Shader Cores (< 8.3 ms @ 120 Hz)"]
    ISP["Camera ISP Hardware"] --> HB["HardwareBuffer Ring (3-6 Slots)"]
    HB --> CPU
    CPU -. "imageProxy.close()" .-> HB
    CPU --> GQ["Serialized GATT Mutex Queue"]
    GQ --> BLE["BLE Radio (1 In-Flight Op)"]
    NFC["13.56 MHz NFC Controller"] --> HCE["HostApduService / ReaderMode"]
    HCE --> CPU
```

---

## Precise definitions

Hardware and graphics bugs thrive on vague or overloaded vocabulary. Pin down every term in plain English first, then note the senior-level distinction that prevents production bugs:

| Term | Plain-English meaning (for beginners) | Senior distinction / Why mixing it up causes bugs |
|---|---|---|
| **`DrawScope` (`Canvas { }`) vs `Modifier.drawWithCache`** | `DrawScope` is Compose's 2D drawing surface where you draw lines, arcs, paths, and gradients. `drawWithCache` adds a preparation block right before drawing that remembers objects until the box size or read state changes. | Code inside `Canvas { }` runs on **every animation frame (`120` times/sec)**. Allocating `Path()`, `Paint()`, or `LinearGradient` inside `Canvas { }` triggers GC pauses; `drawWithCache` allocates them once and reuses them inside `onDrawBehind` / `onDrawWithContent`. |
| **`RenderNode` & `DisplayList` (`hwui` / `RenderThread`)** | A lightweight native C++ recording of drawing commands ("draw circle at `(x, y)`, draw text") captured on the Main Thread and executed on Android's dedicated `RenderThread`. | Updating a `RenderNode`'s transform properties (`alpha`, `translationY`, `scaleX`, `rotationZ`, `renderEffect`) lets `RenderThread` re-composite cached GPU commands **without re-running Kotlin draw code**. |
| **`Modifier.graphicsLayer { }`** | A Compose modifier that isolates a composable into its own `RenderNode` layer and lets you transform or filter its rendered output. | Always prefer the **lambda overload** `graphicsLayer { alpha = animatedAlpha }` over the parameter overload `graphicsLayer(alpha = animatedAlpha)`: reading `State` inside the lambda defers invalidation all the way to the Draw/RenderNode phase, skipping Composition and Layout completely. |
| **AGSL (`Android Graphics Shading Language`) & `RuntimeShader`** | A C-like mini-program (`API 33+`) based on Skia SL that runs directly on GPU cores to compute the output color (`half4`) of every pixel in parallel. | AGSL is a **fragment/pixel shader** (computing pixel colors in top-left canvas pixel coordinates), not a 3D vertex shader. Unlike OpenGL GLSL, `(0, 0)` is top-left, alpha is **premultiplied**, and `content.eval(coord)` samples child composable pixels. |
| **`half4` (AGSL `fp16` Color Vector)** | A 4-channel GPU vector `(r, g, b, a)` stored in 16-bit half-precision floats (`0.0..1.0`), returned by every AGSL `main(float2 fragCoord)` pixel shader. | Mobile GPUs run 16-bit `half` math at `2×` throughput and half the register pressure of 32-bit `float`. Use `half` / `half4` for premultiplied colors (`rgb <= a`), and keep 32-bit `float` / `float2` for coordinates (`fragCoord`) and `timeSeconds` where `fp16` loses sub-pixel precision above `1024 px`. |
| **`HardwareBuffer` (`AHardwareBuffer`)** | A chunk of `gralloc`-allocated memory shared directly across hardware blocks (Camera ISP, MediaCodec, GPU, NDK) via kernel file descriptors. | Zero-copy pipeline backbone: a `4K` camera frame (`~12 MB` in `YUV` or `~33 MB` in `RGBA`) moves from the camera ISP straight into a GPU texture without ever touching the ART Java heap or triggering GC. |
| **CameraX `UseCase`** | A plug-and-play declaration of *what* you want from the camera: `Preview` (screen viewfinder), `ImageCapture` (high-res photo), `ImageAnalysis` (CPU/GPU/ML frame stream), or `VideoCapture` (encoded recording). | CameraX merges active `UseCase`s into a single underlying `Camera2` `CameraCaptureSession` bound to a `LifecycleOwner`, automatically negotiating resolution streams within the device's hardware level (`LIMITED`, `FULL`, `LEVEL_3`). |
| **`ImageProxy` & `YUV_420_888` Planes (`rowStride` vs `pixelStride`)** | `ImageProxy` is a leased wrapper around one camera frame buffer containing `1` full-resolution brightness plane (`Y`) and `2` half-resolution color planes (`U` and `V`). | `rowStride` is the byte distance from the start of row `N` to row `N + 1` (often padded to `64`/`128` bytes by the ISP!); `pixelStride` is the byte step between adjacent values in a row (`1` if planar, `2` if `U`/`V` bytes are interleaved like `NV21`). Assuming `rowStride == width` shears the image diagonally. |
| **BLE Central vs Peripheral (and GATT Client vs Server)** | **Peripheral** advertises its presence (e.g., heart-rate strap, smart lock); **Central** scans and initiates the radio connection (usually the Android phone). | Connection role (Central/Peripheral) is independent of data role (GATT Client requests data; GATT Server holds the attribute table), though in most mobile apps the Android phone acts as **both Central and GATT Client**. |
| **GATT (`Service` -> `Characteristic` -> `CCCD Descriptor`)** | The hierarchical folder tree exposed by a BLE device: a **Service** (`UUID`) groups related **Characteristics** (readable/writable/notifiable data values), which carry metadata **Descriptors**. | Calling `gatt.setCharacteristicNotification(char, true)` only enables routing inside Android's local Bluetooth stack! The peripheral hardware will **never** push notifications until you also write `0x01 0x00` (or `0x02 0x00` for indications) to its `0x2902` **CCCD** (`Client Characteristic Configuration Descriptor`). |
| **ATT MTU (`Maximum Transmission Unit`)** | The maximum size of a single logical BLE Attribute Protocol packet—defaulting to **`23` bytes** (`3` bytes ATT header + **`20` bytes** usable payload), negotiable up to **`517` bytes** (`514` bytes notification payload, `512` bytes max attribute value). | BLE 4.0 **ATT MTU exchange** (`gatt.requestMtu(517)`; negotiated **automatically to `517` on Android 14+ / `API 34+`**) raises the logical L2CAP/ATT packet ceiling, whereas **BLE 4.2 Data Length Extension (`DLE`)** separately expands physical Link-Layer radio frames (`27 -> 251` bytes) below GATT so a `517`-byte ATT packet crosses the air in `3` radio bursts instead of `20`. |
| **`CompanionDeviceManager`** | An Android system API (`API 26+`, enhanced in `API 31–34`) where the OS displays a single-device picker dialog on your app's behalf and associates the chosen BLE/Wi-Fi accessory. | Eliminates scary `BLUETOOTH_SCAN` and GPS `ACCESS_FINE_LOCATION` permission prompts completely, and unlocks OS-managed presence callbacks (`CompanionDeviceService.onDeviceAppeared`) when the accessory comes in range. |
| **NFC `NDEF` vs `HCE` (`HostApduService`) & `APDU`** | **`NDEF`** (`NFC Data Exchange Format`) is passive structured data stored on stickers/tags (URLs, plain text, vCards). **`HCE`** (`Host Card Emulation`) lets the Android CPU impersonate an active smart card speaking **ISO-7816 `APDU`** byte commands (`SELECT AID` -> response + `90 00`). | `NDEF` requires your app to read a passive tag; `HCE` responds to an external powered terminal (transit gate, POS reader, door lock) via `HostApduService` **even when your app UI is not open**. |
| **`ISO-DEP` (`ISO/IEC 14443-4`) & `AID` (`Application Identifier`)** | **`ISO-DEP`** is the `13.56 MHz` smart-card wireless transport layer (`106–424 kbps` over NFC-A/NFC-B) that frames and retries `APDU` exchanges. An **`AID`** is a `5`-to-`16`-byte hex address (e.g., `F0394148148100`) identifying one specific card applet. | External terminals send `SELECT AID` over `ISO-DEP` first; `NfcService` looks up its **AID Routing Table** (`apduservice.xml`) to bind the matching app's `HostApduService` (or replies `6A 82` *Not Found*) without colliding with Google Wallet. |

> 🧠 **Reframe:** Across all four subsystems in this chapter, **performance and reliability come from respecting ownership boundaries**: let the GPU keep pixels (`RenderNode` / AGSL / `HardwareBuffer`), give leased buffers back immediately (`ImageProxy.use`), talk one turn at a time on half-duplex buses (`BluetoothGatt`), and let low-power silicon sleep (`Sensor` hardware FIFO).

---

## Compose Custom Graphics, RenderNode, drawWithCache & AGSL Shaders

🟢 **Do this:** isolate `120 Hz` visual transforms inside `Modifier.graphicsLayer { }`, cache all drawing allocations inside `Modifier.drawWithCache`, and push per-pixel math to **AGSL `RuntimeShader`** on `API 33+` with a lightweight `drawWithCache` fallback for older devices.

### 1 · In one line
Compose's Draw phase does not paint pixels on the Main Thread — it records compact drawing commands into a native **`RenderNode` display list** that Android's **`RenderThread` (`hwui`)** executes via Skia/Vulkan on the GPU, while **AGSL `RuntimeShader`** runs custom parallel pixel programs across millions of pixels in sub-millisecond GPU passes.

> 🌍 **Real-world analogy:** Think of `Canvas { }` on the Main Thread as writing down a **recipe card** ("draw a blue rounded box at `(0, 0)`, apply radial gradient"), `RenderNode` as laminating that recipe card so the kitchen (`RenderThread`) can re-plate it at new angles (`graphicsLayer`) without bothering the chef, and an **AGSL shader** as a programmable prism mounted directly over the camera lens that bends light across all two million pixels simultaneously at the speed of optics.

### 2 · The problem it solves
On modern flagship and mid-range phones running ProMotion / LTPO displays at **`120 Hz`**, the entire frame pipeline has **`8.33 ms`** from `Choreographer` VSYNC to frame submission. Teams building custom audio waveforms, stock candlesticks, celebration confetti, or glassmorphic blur cards routinely hit three self-inflicted bottlenecks:

| Naive / Legacy approach | What it actually costs you in production |
|---|---|
| **Reading animated `State` at the top of a `@Composable`** (`val alpha by animateFloatAsState(...)` passed to `Modifier.alpha(alpha)`) | Triggers **Composition -> Layout -> Draw** on every `8.33 ms` tick instead of mutating a single native float on the cached `RenderNode`. |
| **Allocating `Path()`, `Paint()`, `Brush.linearGradient()`, or `TextLayoutResult` inside `Canvas { }`** | Allocates dozens of heap objects and native JNI peers **`120` times per second**, triggering ART young-generation GC pauses and dropped frames during scroll or gesture animations. |
| **Computing pixel effects on the CPU (`Bitmap.getPixels` / Kotlin nested `for` loops)** | On a `1080 × 2400` surface (`2,592,000` pixels), just `20` floating-point ops per pixel equals **`5.18 × 10⁷` sequential CPU operations** plus a `10.3 MB` CPU-to-GPU texture upload — stalling `80–150 ms` (`10–18` dropped frames!). |

### 3 · Why it was designed this way
- **The forcing constraint:** A `120 Hz` display leaves **`8.33 ms` per frame** shared across input dispatch, animation evaluation, Compose phases, `RenderThread` command submission, and GPU rasterization, while screen resolutions exceed **`2.5 × 10⁶` pixels** (`~10.3 MB` per `ARGB_8888` frame buffer, or **`1.24 GB/s`** of raw pixel bandwidth at `120 Hz`).
- **The invariant:** **A `RenderNode`'s recorded display list remains valid across frames as long as its internal drawing commands do not change; mutating outer layer properties (`alpha`, `translation`, `scale`, `rotation`, `clip`, `renderEffect`) transforms the already-recorded node on `RenderThread` without re-recording children.**
- **Why the design is legal:** `libs/hwui` stores each `RenderNode`'s Skia `DisplayList` and layer properties in native C++ memory, synchronizing mutations from the UI thread to `RenderThread` during a tiny `syncFrameState` barrier (`< 0.2 ms`) before releasing the Main Thread to start the next VSYNC while the GPU renders in parallel.

### 4 · 🏗️ How it works internally
Every Compose frame progresses through three Kotlin phases on the Main Thread followed by native `hwui` execution on `RenderThread` and the GPU:

```mermaid
flowchart LR
    C["1. Composition (Slot Table)"] --> L["2. Layout (Measure & Place)"]
    L --> D["3. Draw (Record DisplayList)"]
    D --> SYNC["hwui syncFrameState"]
    SYNC --> RT["4. RenderThread (Skia / Vulkan)"]
    RT --> GPU["5. GPU Fragment Shaders (AGSL)"]
    GL["graphicsLayer { } State Read"] -. "Skips 1, 2 & Child Draw!" .-> SYNC
    DWC["drawWithCache { }"] -. "Reuses Path/Shader!" .-> D
```

**How each layer avoids wasted work:**

| API / Mechanism | Runs on thread | Re-runs when | What it allocates / mutates |
|---|---|---|---|
| `Canvas { }` / `Modifier.drawBehind { }` | Main Thread | Every Draw invalidation (`120 Hz` if reading animated state) | Records `DrawScope` commands into `RenderNode`; anything instantiated inside is allocated **every frame**. |
| `Modifier.drawWithCache { ... onDrawBehind { } }` | Main Thread (cache block + draw lambda) | **Cache block:** only when `size`, layout direction, density, or `State` read *inside* the cache scope changes.<br>**`onDrawBehind`:** every Draw tick. | Allocates `Path`, `Shader`, `Brush`, `Paint`, or `TextLayoutResult` **once** in the cache scope; replays cheap draw calls in `onDrawBehind`. |
| `Modifier.graphicsLayer { ... }` (lambda form) | Main Thread (lambda) -> `RenderThread` | Lambda runs on state change during Draw/layer update; **child's `onDraw` is NOT re-run!** | Mutates native `RenderNode` properties (`translationX/Y`, `scaleX/Y`, `rotationX/Y/Z`, `cameraDistance`, `alpha`, `renderEffect`). |
| `CompositingStrategy.Offscreen` / `ModulateAlpha` | `RenderThread` + GPU | Whenever layer draws with overlapping children + `alpha < 1f` or `BlendMode` | `Auto` allocates an offscreen GPU texture when `alpha < 1f` + overlapping content exists; `Offscreen` forces an intermediate texture (needed for `BlendMode.Clear`/`SrcIn` cutouts). |
| **AGSL `RuntimeShader` + `RenderEffect`** (`API 33+`) | GPU Fragment Cores | Uniforms updated per frame on Main Thread; pixel math executed on GPU | Compiles SkSL/SPIR-V program once; executes `half4 main(float2 fragCoord)` in parallel across GPU SIMD warps/wavefronts. |

**Key AGSL vs OpenGL GLSL differences you must know before writing shaders:**
1. **Coordinate space:** In AGSL, `(0.0, 0.0)` is the **top-left pixel** of the composable (`fragCoord.x` runs `0..width`, `fragCoord.y` runs `0..height`). In OpenGL GLSL, `(0, 0)` is bottom-left!
2. **Premultiplied alpha:** AGSL `half4(r, g, b, a)` outputs **premultiplied** color components (`rgb` already multiplied by `a`). Returning `half4(1.0, 0.0, 0.0, 0.2)` is invalid over-bright red; write `half4(0.2, 0.0, 0.0, 0.2)` (`color.rgb * alpha`).
3. **Sampling child content:** When wrapping a composable via `RenderEffect.createRuntimeShaderEffect(shader, "content")`, declare `uniform shader content;` in AGSL and sample any pixel coordinate with `content.eval(sampleCoord)` — enabling distortion, frosted glass, liquid ripples, and chromatic aberration over *any* Compose UI tree (text, images, buttons, video)!

```glsl
// Minimal 6-line AGSL fragment shader anatomy (top-left pixel space + premultiplied half4 output)
uniform shader content;
uniform float tintStrength;

half4 main(float2 fragCoord) {
    half4 basePixel = content.eval(fragCoord);
    // Multiply tint RGB by basePixel.a so premultiplied alpha invariant holds!
    half3 tintedRgb = mix(basePixel.rgb, half3(0.0, 0.96, 0.83) * basePixel.a, half(tintStrength));
    return half4(tintedRgb, basePixel.a);
}
```

### 5 · 💻 Example & 🔍 Step-by-step dry-run trace

```kotlin
// fragment
// 🔴 Naive / Buggy:
// 1. Modifier.alpha(pulseAlpha) reads state in Composition -> triggers Recomposition every 8.3 ms!
// 2. Allocates Path() and Brush.linearGradient() 120 times/second inside Canvas { } -> GC jank!
// 3. No GPU shader caching or API-level guard.
@Composable
fun BuggyPulseWaveCard(amplitude: Float) {
    val infiniteTransition = rememberInfiniteTransition(label = "pulse")
    val pulseAlpha by infiniteTransition.animateFloat(
        initialValue = 0.5f,
        targetValue = 1.0f,
        animationSpec = infiniteRepeatable(tween(800), RepeatMode.Reverse),
        label = "alpha",
    )

    Canvas(
        modifier = Modifier
            .fillMaxWidth()
            .height(180.dp)
            .alpha(pulseAlpha), // 🔴 Reads pulseAlpha during Composition!
    ) {
        val wavePath = Path() // 🔴 Allocated 120x/sec on the heap + native SkPath peer!
        val gradientBrush = Brush.linearGradient( // 🔴 Allocated 120x/sec!
            colors = listOf(Color(0xFF00E5FF), Color(0xFF2979FF)),
        )
        wavePath.moveTo(0f, size.height / 2f)
        wavePath.quadraticTo(size.width / 2f, size.height / 2f - amplitude, size.width, size.height / 2f)
        drawPath(path = wavePath, brush = gradientBrush, style = Stroke(width = 6f))
    }
}
```

```kotlin
// 🟢 Production-Safe:
// 1. Caches Path, Stroke, Brush, and RuntimeShader inside drawWithCache / remember (zero per-frame GC).
// 2. Reads animated state ONLY inside graphicsLayer { } and onDrawBehind { } (zero Recomposition/Layout).
// 3. Uses GPU AGSL RuntimeShader + RenderEffect on API 33+, with a clean radial-glow fallback on API < 33.
package com.example.hardware.graphics

import android.graphics.RenderEffect
import android.graphics.RuntimeShader
import android.os.Build
import androidx.annotation.RequiresApi
import androidx.compose.animation.core.LinearEasing
import androidx.compose.animation.core.RepeatMode
import androidx.compose.animation.core.animateFloat
import androidx.compose.animation.core.infiniteRepeatable
import androidx.compose.animation.core.rememberInfiniteTransition
import androidx.compose.animation.core.tween
import androidx.compose.foundation.gestures.detectTapGestures
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.material3.Text
import androidx.compose.runtime.Composable
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.drawWithCache
import androidx.compose.ui.geometry.Offset
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.Path
import androidx.compose.ui.graphics.asComposeRenderEffect
import androidx.compose.ui.graphics.drawscope.Stroke
import androidx.compose.ui.graphics.graphicsLayer
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.unit.dp
import org.intellij.lang.annotations.Language

@Language("AGSL")
private const val LIQUID_RIPPLE_AGSL = """
    uniform shader content;
    uniform float2 resolution;
    uniform float2 touchCenter;
    uniform float timeSeconds;

    half4 main(float2 fragCoord) {
        float2 delta = fragCoord - touchCenter;
        float distancePx = length(delta);
        float2 direction = distancePx > 0.001 ? (delta / distancePx) : float2(0.0, 0.0);

        // Exponential spatial decay keeps edges crisp while rippling near touchCenter.
        // Multiplying timeSeconds (0..2π) by 8.0 advances 16π per 2.4 s cycle — an even
        // multiple of 2π — so RepeatMode.Restart wraps seamlessly with zero 180° phase jump!
        float spatialDecay = exp(-distancePx * 0.0055);
        float waveDisplacement = sin(distancePx * 0.045 - timeSeconds * 8.0) * 12.0 * spatialDecay;

        // Subtle chromatic aberration splits R/G/B sample coordinates along the wave vector
        float2 maxCoord = max(resolution - 1.0, float2(1.0, 1.0));
        float2 redCoord = clamp(fragCoord + direction * (waveDisplacement * 1.18), float2(0.0), maxCoord);
        float2 greenCoord = clamp(fragCoord + direction * waveDisplacement, float2(0.0), maxCoord);
        float2 blueCoord = clamp(fragCoord + direction * (waveDisplacement * 0.82), float2(0.0), maxCoord);

        half4 redSample = content.eval(redCoord);
        half4 greenSample = content.eval(greenCoord);
        half4 blueSample = content.eval(blueCoord);

        // Preserve Skia's premultiplied-alpha invariant (rgb <= a) when chromatic samples straddle alpha edges!
        half outAlpha = max(max(redSample.a, greenSample.a), blueSample.a);
        return half4(min(half3(redSample.r, greenSample.g, blueSample.b), half3(outAlpha)), outAlpha);
    }
"""

@RequiresApi(Build.VERSION_CODES.TIRAMISU)
private class RippleShaderHolder {
    val shader: RuntimeShader = RuntimeShader(LIQUID_RIPPLE_AGSL)
}

@Composable
fun LiquidShaderWaveCard(
    modifier: Modifier = Modifier,
    waveHeightPx: Float = 48f,
) {
    var touchOrigin by remember { mutableStateOf(Offset(240f, 120f)) }
    val transition = rememberInfiniteTransition(label = "shaderClock")
    val elapsedPhase by transition.animateFloat(
        initialValue = 0f,
        targetValue = 6.2831855f, // 2 * PI radians for smooth periodic motion
        animationSpec = infiniteRepeatable(
            animation = tween(durationMillis = 2_400, easing = LinearEasing),
            repeatMode = RepeatMode.Restart,
        ),
        label = "elapsedPhase",
    )

    // Compile the AGSL program once on API 33+; null on API <= 32.
    val shaderHolder = remember {
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) RippleShaderHolder() else null
    }

    Box(
        modifier = modifier
            .fillMaxWidth()
            .height(180.dp)
            .pointerInput(Unit) {
                detectTapGestures { tapOffset -> touchOrigin = tapOffset }
            }
            .graphicsLayer {
                // Reading elapsedPhase inside graphicsLayer skips Composition & Layout!
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU && shaderHolder != null) {
                    val runtimeShader = shaderHolder.shader
                    runtimeShader.setFloatUniform("resolution", size.width, size.height)
                    runtimeShader.setFloatUniform("touchCenter", touchOrigin.x, touchOrigin.y)
                    runtimeShader.setFloatUniform("timeSeconds", elapsedPhase)
                    // Re-creating the lightweight RenderEffect wrapper snapshots updated uniforms on RenderNode
                    renderEffect = RenderEffect
                        .createRuntimeShaderEffect(runtimeShader, "content")
                        .asComposeRenderEffect()
                }
            }
            .drawWithCache {
                // Cached once per size change — NOT allocated on every 8.33 ms frame!
                val cachedWavePath = Path()
                val cachedStroke = Stroke(width = 3.dp.toPx())
                val backgroundBrush = Brush.linearGradient(
                    colors = listOf(Color(0xFF0D1B2A), Color(0xFF1B263B)),
                )
                val strokeBrush = Brush.horizontalGradient(
                    colors = listOf(Color(0xFF00F5D4), Color(0xFF00BBF9), Color(0xFF9B5DE5)),
                )

                onDrawBehind {
                    drawRect(brush = backgroundBrush)

                    // Rewind and reuse the single cached Path instance with zero heap allocation
                    cachedWavePath.rewind()
                    val midY = size.height * 0.5f
                    val animatedCrest = kotlin.math.sin(elapsedPhase) * waveHeightPx
                    cachedWavePath.moveTo(0f, midY)
                    cachedWavePath.cubicTo(
                        x1 = size.width * 0.33f,
                        y1 = midY - animatedCrest,
                        x2 = size.width * 0.66f,
                        y2 = midY + animatedCrest,
                        x3 = size.width,
                        y3 = midY,
                    )
                    drawPath(path = cachedWavePath, brush = strokeBrush, style = cachedStroke)

                    // Graceful API < 33 fallback: cheap radial ring highlight when AGSL is unavailable
                    if (Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU) {
                        val fallbackRadius = 24f + (elapsedPhase / 6.2831855f) * 140f
                        val fallbackAlpha = (1f - (elapsedPhase / 6.2831855f)).coerceIn(0f, 0.35f)
                        drawCircle(
                            color = Color(0xFF00F5D4).copy(alpha = fallbackAlpha),
                            radius = fallbackRadius,
                            center = touchOrigin,
                            style = cachedStroke,
                        )
                    }
                }
            }
            .padding(20.dp),
        contentAlignment = Alignment.CenterStart,
    ) {
        Text(
            text = "120 Hz GPU Pipeline · Tap to move ripple center",
            color = Color.White,
        )
    }
}
```

#### 🔍 Step-by-Step Dry-Run Frame Trace (`120 Hz` VSYNC = `8.33 ms` budget)

| Step | Event / VSYNC Tick | Main Thread Work (`LiquidShaderWaveCard`) | `RenderThread` & GPU Work | Allocations / Verdict |
|---:|---|---|---|---|
| **0** | Initial mount (`t = 0.0 ms`, `1080 × 540 px`) | Runs Composition (`1×`), Layout (`1×`), compiles `RuntimeShader` (`1×`), runs `drawWithCache` builder (`Path`, `Stroke`, `2× Brush`), records child `Text` + `onDrawBehind` into `RenderNode`. | Uploads glyph atlas & executes initial `DisplayList` + AGSL fragment shader across `583,200` pixels. | Cold setup complete; cached objects retained in DrawModifier node. |
| **1** | Next VSYNC (`t = 8.33 ms`, `elapsedPhase = 0.021`) | **0 Recomposition, 0 Layout!** `graphicsLayer` updates 3 shader uniforms + `renderEffect`; outer `Box`'s `DisplayList` re-records its `onDrawBehind` backdrop (`cachedWavePath.rewind()` + `cubicTo()`), while **child `Text` is NOT recomposed, re-measured, or re-shaped!** | `syncFrameState` copies updated uniforms + backdrop commands; GPU runs `LIQUID_RIPPLE_AGSL` over the cached child layer in `< 0.6 ms`. | **`0` `Path`/`Brush` allocations** (`< 1.2 ms` total frame time). |
| **2** | User taps `(620f, 290f)` (`t = 16.66 ms`) | `touchOrigin` state updates; read only inside `graphicsLayer` (and fallback branch on `< 33`). Still **0 Recomposition** of `LiquidShaderWaveCard` or `Text`! | `touchCenter` uniform shifts to `(620, 290)`; GPU warps R/G/B sample coordinates around new center. | Instant `120 Hz` response with zero bitmap copy. |
| **3** | Foldable pane resizes to `1600 × 540 px` | `size` changes -> invalidates `drawWithCache` builder once to recreate size-dependent gradients; `RuntimeShader` instance stays remembered! | Allocates resized offscreen layer texture once; resumes zero-alloc `120 Hz` loop. | Cache invalidates strictly on `size` boundary, never per tick. |

### 6 · ⚠️ Caveats & gotchas
- **Updating `RuntimeShader` uniforms alone does not automatically invalidate `RenderNode` on all Android 13+ builds!** `RuntimeShader.setFloatUniform(...)` mutates native Skia shader state, so inside `graphicsLayer { }` you must re-assign `renderEffect = RenderEffect.createRuntimeShaderEffect(runtimeShader, "content").asComposeRenderEffect()` (or draw a `ShaderBrush` inside `onDrawBehind` reading the animated `State`) so Compose marks the layer dirty for `syncFrameState`.
- **`Path.rewind()` vs `Path.reset()`:** Inside `onDrawBehind`, call **`cachedWavePath.rewind()`**, not `reset()`. `rewind()` clears vertices while keeping the allocated internal native `SkPath` point array capacity; `reset()` frees internal buffers and forces re-allocation on the very next frame!
- **Class-verification trap on `API < 33`:** Holding a raw `RuntimeShader` property directly on a class loaded on Android 12 (`API 32`) can trigger ART class-verification slowdowns or `NoClassDefFoundError` if R8 inlines across `@RequiresApi` boundaries. Encapsulating the `RuntimeShader` inside a dedicated `@RequiresApi(33)` helper class/holder (as shown in `RippleShaderHolder` above) keeps class verification clean on `minSdk = 24..32`.
- **`CompositingStrategy.Offscreen` memory cost:** Every `RenderEffect` or `CompositingStrategy.Offscreen` layer allocates a GPU texture matching the composable's pixel bounds (`width × height × 4` bytes for `RGBA_8888`, or `× 8` bytes for `RGBA_F16` HDR). Applying a shader to `50` items simultaneously inside a `LazyColumn` can spike `dumpsys meminfo` `Graphics` memory by `100+ MB` and blow the GPU fill-rate budget.
- **Dynamic loops in AGSL:** GPU shader compilers require bounded loop conditions (compile-time constant bounds) on many mobile GPUs; data-dependent `while` loops can fail `RuntimeShader` compilation at runtime with `IllegalArgumentException`.

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Putting code inside `Canvas { }` runs on the GPU."* | The Kotlin lambda inside `Canvas { }` runs **synchronously on the Main Thread** to record commands; only rasterization (and AGSL shaders) executes on `RenderThread` / GPU. |
| *"`Modifier.alpha(animatedAlpha)` and `Modifier.graphicsLayer { alpha = animatedAlpha }` do the exact same thing."* | `Modifier.alpha(x)` passes a plain `Float` value into the modifier chain during **Composition**, forcing recomposition on every animation frame. The lambda `graphicsLayer { alpha = state.value }` defers reading `state.value` until the layer-update/Draw phase. |
| *"AGSL uses OpenGL normalized `0.0..1.0` UV coordinates starting at the bottom-left."* | AGSL uses **pixel coordinates starting at `(0, 0)` top-left**, matching Android `Canvas` and `MotionEvent` coordinates directly without `1.0 - uv.y` flips. |
| *"Hardware bitmaps (`Bitmap.Config.HARDWARE`) are slower to draw than software bitmaps."* | Hardware bitmaps live exclusively in GPU `GraphicBuffer` memory — drawing them is fastest and saves duplicate heap RAM, though calling `bitmap.getPixel()` on the CPU throws `IllegalStateException`. |

### 8 · ✅❌ Pros & cons

| Technique | ✅ Benefit | ❌ Cost / Constraint |
|---|---|---|
| `Modifier.graphicsLayer { }` transforms | Skips Composition, Layout, and child `DisplayList` re-recording | Offscreen layer textures cost `width × height × 4` bytes of GPU VRAM when clipped/filtered |
| `Modifier.drawWithCache` | Zero per-frame `Path` / `Brush` / `Shader` / `TextLayoutResult` allocations | Cache block re-runs if you accidentally read fast-ticking `State` inside `drawWithCache` instead of inside `onDrawBehind`! |
| AGSL `RuntimeShader` + `RenderEffect` | Parallel GPU pixel effects (`< 1 ms` for `2M+` pixels) over any Compose subtree | Requires **Android 13 (`API 33+`)**; needs visual fallback for `API <= 32` |
| `TextMeasurer` cached in `drawWithCache` | Crisp text labels on custom charts/axes without composable node overhead | Must invalidate cache if `TextStyle`, font scale, or locale changes |

### 9 · 🎯 When to use / avoid
- **✅ Use `graphicsLayer { }` + `drawWithCache` when:** animating alpha, scale, translation, 3D card flips (`rotationY` + `cameraDistance`), custom vector charts, waveforms, gauges, or particle overlays at `60–120 Hz`.
- **✅ Use AGSL `RuntimeShader` (`API 33+`) when:** distorting, blurring, lighting, or color-grading existing UI pixels (frosted glass headers, water/mesh backgrounds, metaballs, shimmer/foil cards, page-curl transitions).
- **🚫 Avoid AGSL / `RenderEffect` when:** a simple `Brush.linearGradient`, `BlendMode.SrcAtop`, or static vector drawable achieves the visual goal across all API levels without allocating an offscreen FBO texture, or inside dozens of simultaneously visible scrolling list rows.

### 10 · 🔍 How to observe it
- **Layout Inspector recomposition counts:** Open **Tools -> Layout Inspector** with *Show Recomposition Counts* enabled while `LiquidShaderWaveCard` animates — both **Recomposed** and **Skipped** counts must stay at **`0`** during the continuous `120 Hz` loop!
- **Perfetto (`gfx` + `view` categories):** Inspect your app's `UI Thread` vs `RenderThread` tracks. With `graphicsLayer { }`, you will see tiny `< 0.5 ms` `Choreographer#doFrame` slices and `DrawFrame` slices on `RenderThread` without `Compose:recompose` slices.
- **GPU memory & overdraw:** Run `adb shell dumpsys gfxinfo <pkg>` to inspect `RenderNode` pipeline frame histograms (`50th`/`90th`/`95th`/`99th` percentile ms) and `adb shell dumpsys meminfo <pkg>` (`Graphics` row) to verify offscreen `RenderEffect` layers are released when screens leave the back stack.

### 11 · 📚 References
- [AGSL (Android Graphics Shading Language) Overview](https://developer.android.com/develop/ui/views/graphics/agsl) — official coordinate space, premultiplied alpha rules, and GLSL comparison.
- [Jetpack Compose Phases & Graphics Modifiers](https://developer.android.com/develop/ui/compose/graphics/draw/modifiers) — official guide to `drawBehind`, `drawWithCache`, and `graphicsLayer`.
- [04 · Compose Internals & State](04-compose-internals-and-state.md) · [05 · Compose UI, Performance & Adaptive](05-compose-ui-performance-and-adaptive.md) · [14 · Performance, Memory & Leaks](14-performance-and-memory.md).

---

## CameraX & Camera2 Pipeline — Lifecycles, ImageProxy Backpressure & YUV_420_888 Strides

🟢 **Do this:** bind **CameraX** `UseCase`s directly to `LifecycleOwner` (dropping down to `Camera2Interop` only for surgical `CaptureRequest` keys), **always close every `ImageProxy` via `.use { }`**, and copy `YUV_420_888` buffers using **`rowStride` and `pixelStride`** while passing `rotationDegrees` as metadata instead of rotating bitmaps on the CPU.

### 1 · In one line
CameraX orchestrates `Camera2`'s multi-stream `BufferQueue` pipeline behind lifecycle-aware `UseCase`s (`Preview`, `ImageCapture`, `ImageAnalysis`, `VideoCapture`), leasing fixed-pool **`HardwareBuffer` frames (`ImageProxy`)** in **`YUV_420_888`** hardware-aligned memory that freezes permanently if a single code path leaks `close()`.

> 🌍 **Real-world analogy:** Imagine a factory conveyor where the **camera sensor & ISP** cycle reusable steel trays (`HardwareBuffer`s, `maxImages = 3–6`) at `30` frames per second. One conveyor branch sends trays straight to a glass display window (`Preview` GPU texture — zero copies). Another branch feeds your quality inspector (`ImageAnalysis.Analyzer`). Under CameraX's default `STRATEGY_KEEP_ONLY_LATEST` (`ImageAnalysisNonBlockingAnalyzer`), a dispatcher hands your inspector **at most `1` tray (`mPostedImage`) at a time** while swapping newer arrivals in a single holding slot (`mCachedImage`). If the inspector spots a blurry label and walks out early (`if (!valid) return`) while still holding **Frame #1**, `mPostedImage` never clears and **CameraX never calls `analyze()` again**! (Meanwhile, under `STRATEGY_BLOCK_PRODUCER` or raw `ImageReader.acquireLatestImage()`, leaking `3–6` trays drains every `maxImages` slot in the ring and stalls the conveyor in dead silence!)

### 2 · The problem it solves
Raw `android.hardware.camera2` exposed full per-frame ISP control (`CameraDevice` -> `CameraCaptureSession` -> `CaptureRequest` repeating bursts), but building a reliable production camera screen required **`800+` lines of state-machine ceremony** and broke across OEMs:

| Raw `Camera2` / Naive Camera Pipeline Trap | What it actually cost you in production |
|---|---|
| **Manual lifecycle & thread choreography** (`onResume` / `SurfaceTextureListener` / `CameraDevice.StateCallback` / `CameraCaptureSession.StateCallback`) | Race conditions when users rotated the screen, locked the phone, or folded/unfolded a multi-window device (`CameraAccessException`, black viewfinder, or camera-in-use lockups). |
| **OEM hardware-level & quirk fragmentation** (`INFO_SUPPORTED_HARDWARE_LEVEL_LEGACY`, `LIMITED`, `FULL`, `LEVEL_3`) | Stream combinations (`Preview` + `YUV` + `JPEG` + `MediaRecorder`) worked on Pixel (`LEVEL_3`) and crashed `createCaptureSession` on budget Samsung/Xiaomi/Motorola (`LIMITED`) devices without CameraX's internal `camera-core` quirk database. |
| **Missing `ImageProxy.close()` on early return or async ML callback** | Under `STRATEGY_KEEP_ONLY_LATEST`, `ImageAnalysisNonBlockingAnalyzer` holds the leaked `mPostedImage`, caches/replaces incoming frames internally, and **never dispatches `analyze()` again after Frame #1 leaks** (whereas `STRATEGY_BLOCK_PRODUCER` or raw `ImageReader` exhausts all `3–6` `maxImages` pool slots and stalls the producer) — all with zero exception. |
| **Assuming `YUV_420_888` plane bytes equal `width * height`** | ISP row padding (`rowStride > width`) shifts each scanline horizontally, producing **diagonally sheared or neon-green corrupted frames** on Qualcomm Adreno and ARM Mali chipsets, or throwing `BufferUnderflowException` on the final row. |

### 3 · Why it was designed this way
- **The forcing constraint:** A `1080p` (`1920 × 1080`) stream at `30 fps` produces `3,110,400` bytes per `YUV_420` frame (**`93.3 MB/s`**) or `8,294,400` bytes per `RGBA_8888` frame (**`248.8 MB/s`**); at `4K60`, bandwidth exceeds **`746 MB/s`**. Copying frames through the ART Java heap or allocating fresh buffers every `33 ms` would saturate memory bandwidth, overheat the SoC, and trigger constant GC pauses.
- **The invariant:** **The `ImageReader` ring buffer holds a strictly bounded `N` (`typically 3–6`) `AHardwareBuffer` slots shared between the producer (`Camera HAL / ISP`) and consumer (`ImageAnalysis.Analyzer`); `acquiredBuffers + freeBuffers == N` at all times, and a slot transitions back to `freeBuffers` if and only if `ImageProxy.close()` is invoked.**
- **Why hardware stride padding exists:** Mobile ISPs and GPU DMA engines transfer memory in aligned burst transactions (`64`-byte or `128`-byte cache-line multiples). Padding a `720`-pixel row out to `768` bytes (`rowStride = 768`) lets the ISP write every scanline in aligned hardware bursts without unaligned memory stalls.

### 4 · 🏗️ How it works internally
When you call `cameraProvider.bindToLifecycle(lifecycleOwner, cameraSelector, preview, imageCapture, imageAnalysis)`, CameraX opens one `CameraDevice`, checks the device's `StreamConfigurationMap` + OEM quirk workarounds, and builds a multi-target `CameraCaptureSession`:

```mermaid
flowchart TB
    SENSOR["CMOS Sensor + ISP (Vendor Camera HAL)"] --> SESSION["Camera2 CaptureSession (Managed by CameraX)"]
    SESSION --> SURF["Preview Surface (Zero-Copy GPU Texture)"]
    SURF --> PV["PreviewView / CameraXViewfinder"]
    SESSION --> IR["ImageReader Ring Buffer (Fixed N Slots)"]
    IR --> BP{"STRATEGY_KEEP_ONLY_LATEST"}
    BP --> PROXY["ImageProxy (YUV_420_888 Planes)"]
    PROXY --> ML["Analyzer (Barcode / TFLite / OpenCV)"]
    ML -. "MUST call imageProxy.close()" .-> IR
```

**Understanding `YUV_420_888` plane layout in memory (`8 × 4` mini-frame with `rowStride = 12`):**

```text
Logical image: frameWidth = 8, frameHeight = 4
Hardware alignment: yRowStride = 12 (8 real luma pixels + 4 padding bytes 'P' per row!)

planes[0] (yPlane — full res 8x4, pixelStride = 1, yRowStride = 12):
  Row 0 (offset  0): [Y00 Y01 Y02 Y03 Y04 Y05 Y06 Y07 | P   P   P   P ]
  Row 1 (offset 12): [Y10 Y11 Y12 Y13 Y14 Y15 Y16 Y17 | P   P   P   P ]
  Row 2 (offset 24): [Y20 Y21 Y22 Y23 Y24 Y25 Y26 Y27 | P   P   P   P ]
  Row 3 (offset 36): [Y30 Y31 Y32 Y33 Y34 Y35 Y36 Y37]  <-- Last row often omits trailing 'P'!

planes[1] & planes[2] (uPlane & vPlane — 2x2 subsampled 4x2 chroma):
  Case A — Planar (pixelStride = 1, I420-like, separate buffers):
    uBuffer: [U00 U01 U02 U03 | P P]
    vBuffer: [V00 V01 V02 V03 | P P]

  Case B — Semi-Planar (pixelStride = 2, uBuffer & vBuffer alias ONE interleaved physical buffer offset by 1 byte!):
    NV12 physical memory (8 bytes):  [U00 V00 U01 V01 U02 V02 U03 V03]
    uBuffer (offset 0, 7 bytes):     [U00 V00 U01 V01 U02 V02 U03]
    vBuffer (offset 1, 7 bytes):     [V00 U01 V01 U02 V02 U03 V03]
    (NV21 is identical with V first at offset 0: [V00 U00 V01 U01 V02 U02 V03 U03], so vBuffer starts at 0 and uBuffer at 1.)
```

Three details in that diagram explain classic field crashes:
1. **Why `get(rowStart + chromaCol * pixelStride)` steps by `2` in Case B:** Because `uBuffer` and `vBuffer` are `ByteBuffer` slices over the **exact same** interleaved memory block shifted by `1` byte (`7` bytes each), stepping by `pixelStride = 2` (`indices 0, 2, 4, 6`) hops over the opposite channel's interleaved byte so `uBuffer` picks strictly `[U00, U01, U02, U03]` and `vBuffer` picks strictly `[V00, V01, V02, V03]`.
2. **Last-row short length:** On the final row (`Row 3`), `yPlane.buffer` is only guaranteed to contain `frameWidth` (`8`) bytes, **not** `yRowStride` (`12`) bytes! Calling `yBuffer.get(rowTemp, 0, yRowStride)` on the last row throws **`BufferUnderflowException`**. Always read `frameWidth` bytes per row after positioning to `rowIndex * yRowStride`.
3. **Backpressure modes (`ImageAnalysisNonBlockingAnalyzer` vs `BlockingAnalyzer`):**
   - `ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST` (default, non-blocking): `ImageAnalysisNonBlockingAnalyzer` posts `1` frame (`mPostedImage`) to `analyze()` and holds at most `1` newer frame in `mCachedImage` (closing superseded cached frames automatically so your analyzer sees the freshest scene) — **if `mPostedImage` is never closed, `analyze()` is never dispatched again!**
   - `ImageAnalysis.STRATEGY_BLOCK_PRODUCER` (sequential): queues up to `imageQueueDepth` (`maxImages`) frames in order and stalls the camera producer once all slots are leased — use only when **every** frame must be processed sequentially without drops, and only if your analyzer consistently finishes faster than `33.3 ms` (`30 fps`).

### 5 · 💻 Example & 🔍 Step-by-step dry-run trace

```kotlin
// fragment
// 🔴 Buggy Analyzer: THREE classic production bugs in 18 lines!
val buggyAnalyzer = ImageAnalysis.Analyzer { imageProxy ->
    // 🔴 Bug 1: Early return when scanner is paused LEAKS imageProxy (mPostedImage)!
    // Under STRATEGY_KEEP_ONLY_LATEST, analyze() is NEVER called again after Frame #1 leaks!
    // (Under STRATEGY_BLOCK_PRODUCER or raw ImageReader, leaking ~3-6 frames exhausts maxImages!)
    if (!isScanningEnabled) return@Analyzer

    // 🔴 Bug 2: Blindly copies width * height bytes, ignoring yPlane.rowStride padding!
    // Produces diagonally sheared/green frames on devices where rowStride != width!
    val lumaBytes = ByteArray(imageProxy.width * imageProxy.height)
    imageProxy.planes[0].buffer.get(lumaBytes)

    // 🔴 Bug 3: Closes imageProxy BEFORE async ML task finishes reading underlying mediaImage!
    runAsyncBarcodeModel(imageProxy.image, lumaBytes)
    imageProxy.close()
}
```

```kotlin
// 🟢 Production-Safe CameraX Pipeline:
// 1. Lifecycle-bound Preview + ImageAnalysis + optional Camera2Interop FPS target.
// 2. Guaranteed ImageProxy cleanup via .use { } (or addOnCompleteListener for async ML Kit).
// 3. Hardware-stride-aware YUV_420_888 -> NV21 conversion with zero per-frame ByteArray churn,
//    passing imageInfo.rotationDegrees as metadata instead of rotating pixels on the CPU!
package com.example.hardware.camera

import android.content.Context
import android.graphics.ImageFormat
import android.hardware.camera2.CaptureRequest
import android.util.Range
import androidx.annotation.OptIn
import androidx.camera.camera2.interop.Camera2Interop
import androidx.camera.camera2.interop.ExperimentalCamera2Interop
import androidx.camera.core.CameraSelector
import androidx.camera.core.ImageAnalysis
import androidx.camera.core.ImageProxy
import androidx.camera.core.Preview
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.lifecycle.LifecycleOwner
import java.util.concurrent.ExecutorService
import java.util.concurrent.Executors

data class FrameInspectionResult(
    val width: Int,
    val height: Int,
    val rotationDegrees: Int, // Pass straight to ML Kit / TFLite / OpenGL — DO NOT rotate Bitmap on CPU!
    val averageLuminance: Int,
)

class SafeCameraAnalyzerPipeline(
    private val isScanningActive: () -> Boolean,
    private val onFrameInspected: (FrameInspectionResult) -> Unit,
) {
    private val analysisExecutor: ExecutorService = Executors.newSingleThreadExecutor()
    private var reusableNv21Buffer: ByteArray = ByteArray(0)

    @OptIn(ExperimentalCamera2Interop::class)
    suspend fun bindCamera(
        appContext: Context,
        lifecycleOwner: LifecycleOwner,
        surfaceProvider: Preview.SurfaceProvider,
    ) {
        // CameraX 1.4+ suspending provider lookup (no ListenableFuture boilerplate)
        val cameraProvider = ProcessCameraProvider.awaitInstance(appContext)

        val previewBuilder = Preview.Builder()
        // Surgical Camera2Interop escape hatch when you need a low-level CaptureRequest knob
        Camera2Interop.Extender(previewBuilder)
            .setCaptureRequestOption(CaptureRequest.CONTROL_AE_TARGET_FPS_RANGE, Range(30, 30))
        val previewUseCase = previewBuilder.build().also { preview ->
            preview.surfaceProvider = surfaceProvider
        }

        val analysisUseCase = ImageAnalysis.Builder()
            .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
            .setOutputImageFormat(ImageAnalysis.OUTPUT_IMAGE_FORMAT_YUV_420_888)
            .build()
            .also { analysis ->
                analysis.setAnalyzer(analysisExecutor) { frameProxy ->
                    // 🟢 ImageProxy implements AutoCloseable: .use { } guarantees close()
                    // on early returns, normal completion, AND thrown exceptions!
                    frameProxy.use { frame ->
                        if (!isScanningActive()) return@use

                        val requiredBytes = frame.width * frame.height * 3 / 2
                        if (reusableNv21Buffer.size != requiredBytes) {
                            reusableNv21Buffer = ByteArray(requiredBytes)
                        }

                        yuv420888ToNv21(frame = frame, destinationNv21 = reusableNv21Buffer)
                        val meanLuma = computeMeanLuminance(
                            nv21Bytes = reusableNv21Buffer,
                            lumaCount = frame.width * frame.height,
                        )

                        onFrameInspected(
                            FrameInspectionResult(
                                width = frame.width,
                                height = frame.height,
                                rotationDegrees = frame.imageInfo.rotationDegrees,
                                averageLuminance = meanLuma,
                            ),
                        )
                    }
                }
            }

        cameraProvider.unbindAll()
        cameraProvider.bindToLifecycle(
            lifecycleOwner,
            CameraSelector.DEFAULT_BACK_CAMERA,
            previewUseCase,
            analysisUseCase,
        )
    }

    fun shutdown() {
        analysisExecutor.shutdown()
    }

    companion object {
        /**
         * Stride-safe YUV_420_888 -> NV21 (YYYY... + VUVU...) converter.
         * Handles arbitrary ISP rowStride padding AND both pixelStride == 1 (planar)
         * and pixelStride == 2 (semi-planar) chroma layouts without BufferUnderflowException.
         */
        fun yuv420888ToNv21(frame: ImageProxy, destinationNv21: ByteArray) {
            require(frame.format == ImageFormat.YUV_420_888) {
                "Expected YUV_420_888 but got format=${frame.format}"
            }
            val frameWidth = frame.width
            val frameHeight = frame.height

            val yPlane = frame.planes[0]
            val uPlane = frame.planes[1]
            val vPlane = frame.planes[2]

            val yBuffer = yPlane.buffer.duplicate().apply { rewind() }
            val uBuffer = uPlane.buffer.duplicate().apply { rewind() }
            val vBuffer = vPlane.buffer.duplicate().apply { rewind() }

            val yRowStride = yPlane.rowStride
            val yPixelStride = yPlane.pixelStride
            var writeIndex = 0

            // Fast path when Y plane is tightly packed (no ISP row padding)
            if (yPixelStride == 1 && yRowStride == frameWidth) {
                yBuffer.get(destinationNv21, 0, frameWidth * frameHeight)
                writeIndex = frameWidth * frameHeight
            } else {
                for (rowIndex in 0 until frameHeight) {
                    val rowStartOffset = rowIndex * yRowStride
                    if (yPixelStride == 1) {
                        // Read only frameWidth bytes so the last row never underflows!
                        yBuffer.position(rowStartOffset)
                        yBuffer.get(destinationNv21, writeIndex, frameWidth)
                        writeIndex += frameWidth
                    } else {
                        for (colIndex in 0 until frameWidth) {
                            destinationNv21[writeIndex++] =
                                yBuffer.get(rowStartOffset + colIndex * yPixelStride)
                        }
                    }
                }
            }

            // Copy 2x2 subsampled V and U chroma into interleaved VUVU... (NV21 order)
            val chromaHeight = frameHeight / 2
            val chromaWidth = frameWidth / 2
            val chromaRowStride = vPlane.rowStride
            val chromaPixelStride = vPlane.pixelStride
            val uRowStride = uPlane.rowStride
            val uPixelStride = uPlane.pixelStride

            for (chromaRow in 0 until chromaHeight) {
                val vRowStart = chromaRow * chromaRowStride
                val uRowStart = chromaRow * uRowStride
                for (chromaCol in 0 until chromaWidth) {
                    destinationNv21[writeIndex++] =
                        vBuffer.get(vRowStart + chromaCol * chromaPixelStride)
                    destinationNv21[writeIndex++] =
                        uBuffer.get(uRowStart + chromaCol * uPixelStride)
                }
            }
        }

        private fun computeMeanLuminance(nv21Bytes: ByteArray, lumaCount: Int): Int {
            if (lumaCount == 0) return 0
            var totalLuma = 0L
            for (index in 0 until lumaCount) {
                // Kotlin Byte is signed (-128..127); mask with 0xFF (or .toUByte().toInt()) for unsigned 0..255!
                totalLuma += nv21Bytes[index].toInt() and 0xFF
            }
            return (totalLuma / lumaCount).toInt()
        }
    }
}
```

#### 🔍 Step-by-Step Dry-Run Analyzer Trace (`STRATEGY_KEEP_ONLY_LATEST` · `ImageAnalysisNonBlockingAnalyzer`)

Compare what happens inside `ImageAnalysisNonBlockingAnalyzer` when `isScanningActive() == false` at `30 fps`:

| Step | Time (`30 fps`) | ISP Event | `🔴 Buggy` State (`return@Analyzer` without `close()`) | `🟢 Safe` State (`frameProxy.use { ... }`) | Why this transition happens |
|---:|---|---|---|---|---|
| **0** | `0 ms` | Session starts | `mPostedImage = null, mCachedImage = null` | `mPostedImage = null, mCachedImage = null` | Analyzer idle; `ImageReader` `HardwareBuffer` slots are free. |
| **1** | `33 ms` | Frame #1 (`F1`) arrives | Dispatches `analyze(F1)` -> early `return` -> **`F1` (`mPostedImage`) leaked!** | Dispatches `analyze(F1)` -> `return@use` runs `finally { F1.close() }` -> `mPostedImage = null` | Kotlin `.use` triggers `CacheAnalyzingImageProxy` close listener even on early `return@use`. |
| **2** | `66 ms` | Frame #2 (`F2`) arrives | `mPostedImage != null` -> caches `mCachedImage = F2`; **`analyze()` NOT called!** | Dispatches `analyze(F2)` -> `return@use` -> closed (`mPostedImage = null`) | While `F1` remains unclosed, CameraX assumes your analyzer is still busy on Frame #1! |
| **3** | `100 ms` | Frame #3 (`F3`) arrives | Closes superseded `F2`, sets `mCachedImage = F3`; **`analyze()` still NOT called!** | Dispatches `analyze(F3)` -> `return@use` -> closed (`mPostedImage = null`) | `KEEP_ONLY_LATEST` recycles `mCachedImage`, **never** the unclosed `mPostedImage`. |
| **4** | `133 ms+` | User taps "Resume Scan" (`isScanningActive = true`) | **PERMANENT SILENT FREEZE:** `analyze()` is **never called from Frame #2 onward**! | Frame #4 dispatches `analyze(F4)`, converts `YUV_420_888`, emits `FrameInspectionResult`, closes `F4`! | One leaked `ImageProxy` permanently wedges `ImageAnalysisNonBlockingAnalyzer`! |

> 📌 **Contrast with `STRATEGY_BLOCK_PRODUCER` and raw `ImageReader.acquireLatestImage()`:** Under `STRATEGY_BLOCK_PRODUCER` (or a raw `Camera2` `ImageReader`), there is no `mPostedImage` single-dispatch gate — instead, each leaked frame consumes `1` of the `maxImages` (`3–6`) `HardwareBuffer` slots until `freeBuffers == 0`, starving the `BufferQueue` and stalling the producer after `3–6` leaked frames.

### 6 · ⚠️ Caveats & gotchas
- **Async ML Kit / TFLite handoff trap:** If you pass `frameProxy.image` (`android.media.Image`) into an asynchronous API like ML Kit's `BarcodeScanner.process(inputImage)`, **do NOT wrap `process()` inside `.use { }`**! `.use { }` will close the `ImageProxy` the microsecond `process()` returns a `Task`, while ML Kit's background worker is still reading native `YUV` pointers (`IllegalStateException: Image is already closed`). Instead, attach `.addOnCompleteListener { frameProxy.close() }` (which runs on success, failure, AND cancellation) and guard the setup code before `process()` with `try / catch { frameProxy.close(); throw e }`.
- **Sensor orientation (`rotationDegrees = 90` or `270`):** Almost every smartphone mounts its physical CMOS sensor **landscape** relative to a portrait screen. When holding a phone upright in portrait, a `1920 × 1080` `ImageProxy` arrives with `width = 1920, height = 1080, rotationDegrees = 90`. Never allocate a second `1080 × 1920` `Bitmap` + `Matrix` on the CPU every frame just to rotate pixels; pass `rotationDegrees` directly to `InputImage.fromMediaImage(mediaImage, rotationDegrees)` or `ImageProcessOptions` in MediaPipe/LiteRT!
- **Simultaneous `UseCase` hardware limits:** Binding `Preview` + `ImageCapture` + `ImageAnalysis` + `VideoCapture` (`4` simultaneous hardware streams!) fails with `IllegalArgumentException` on `LIMITED`-level devices (which only guarantee up to `3` concurrent surfaces). Check `CameraInfo` capabilities or use CameraX **`StreamSharing` / `UseCaseGroup`** when combining `VideoCapture` with `ImageAnalysis` on mid-range hardware.
- **Compose camera preview:** Prefer **`androidx.camera:camera-viewfinder-compose` (`CameraXViewfinder`)** with `Preview`'s `SurfaceRequest` Flow in Compose-first screens, or `AndroidView` wrapping `PreviewView` (`ImplementationMode.COMPATIBLE` uses `TextureView` for smooth Compose clipping/animations; `ImplementationMode.PERFORMANCE` uses `SurfaceView` for lowest-power Hardware Composer overlay).

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"`STRATEGY_KEEP_ONLY_LATEST` drops frames automatically even if I forget `imageProxy.close()`."* | False! Inside `ImageAnalysisNonBlockingAnalyzer`, while an unclosed `mPostedImage` is held by your app, CameraX merely swaps/closes newer arrivals inside `mCachedImage` and **never calls `analyze()` again after Frame #1 leaks** (while `STRATEGY_BLOCK_PRODUCER` or raw `ImageReader.acquireLatestImage()` exhausts all `3–6` `maxImages` pool slots and stalls the producer). |
| *"Choosing `OUTPUT_IMAGE_FORMAT_RGBA_8888` on `ImageAnalysis` gives free RGB straight from the camera sensor."* | Most Android camera HALs output native `YUV_420_888`; requesting `RGBA_8888` makes CameraX run a Color-Space conversion pass (`libyuv` / RenderScript replacement) and increases buffer footprint from **`1.5` bytes/pixel to `4` bytes/pixel (`2.67×` larger)**. |
| *"I have to rewrite the whole feature in raw `Camera2` if I need manual exposure compensation or `60 fps`."* | CameraX provides `CameraControl.setExposureCompensationIndex()`, `FocusMeteringAction`, `ZoomState`, and `Camera2Interop` / `Camera2CameraControl` so you can set raw `CaptureRequest` keys while keeping CameraX's lifecycle and OEM quirk protections. |

### 8 · ✅❌ Pros & cons

| Approach | ✅ Pros | ❌ Cons |
|---|---|---|
| **CameraX (`camera-camera2` + `camera-lifecycle`)** | Lifecycle-safe session binding, vast Google lab-tested OEM quirk table, `Preview` + `ImageAnalysis` + HDR/Night extensions in ~60 lines | Slight abstraction indirection when building exotic multi-camera RAW (`DNG`) computational photography pipelines |
| **Raw `Camera2` API** | Direct per-frame `CaptureRequest` burst templates, `RAW_SENSOR` DNG readout, multi-physical-sensor sync | `800+` lines of error-prone callback state machines; you own every OEM `LEGACY`/`LIMITED` bug yourself |
| **`PreviewView` `PERFORMANCE` (`SurfaceView`)** | Dedicated SurfaceFlinger hardware overlay plane -> lowest GPU & battery draw | Separate window layer makes rounded-corner Compose clipping or alpha fades trickier prior to modern API compositing |
| **`CameraXViewfinder` / `COMPATIBLE` (`TextureView`)** | Participates directly in the Compose `RenderNode` tree (clips, scales, and even takes AGSL `RenderEffect` shaders!) | Extra GPU texture sampling pass (`~5–15%` higher GPU bandwidth than HWC overlay) |

### 9 · 🎯 When to use / avoid
- **✅ Use CameraX by default for:** `99%` of Android camera features — QR/document scanners, KYC selfie verification, social photo/video capture, real-time ML vision overlays, and foldable Tabletop mode.
- **✅ Add `Camera2Interop` when:** locking frame rate (`CONTROL_AE_TARGET_FPS_RANGE`), toggling video stabilization, reading `TotalCaptureResult` sensor metadata (`SENSOR_EXPOSURE_TIME`, `SENSOR_SENSITIVITY`), or tuning autofocus modes.
- **🚫 Drop to raw `Camera2` only when:** building a pro manual RAW photography app (`ImageFormat.RAW_SENSOR` + custom ISP demosaicing) or custom multi-lens stereo depth capture not exposed by CameraX `ConcurrentCamera`.

### 10 · 🔍 How to observe it
- **Inspect active streams, `ImageReader` queues, and HAL hardware level:** Run `adb shell dumpsys media.camera` while the camera screen is open — it prints the active `CameraDevice` ID, `ANDROID_INFO_SUPPORTED_HARDWARE_LEVEL`, configured stream dimensions/formats (`0x23 = YUV_420_888`, `0x22 = IMPLEMENTATION_DEFINED`), and real-time frame drop counters!
- **Detect leaked `ImageProxy` handles immediately in debug builds:** Enable `StrictMode.VmPolicy.Builder().detectLeakedClosableObjects().penaltyLog().build()` — if an `ImageProxy` / `ImageReader` buffer is garbage-collected without `close()`, StrictMode logs the exact allocation stack trace!
- **Perfetto `camera` + `gfx` trace:** Record `camera gfx view sched` to watch ISP frame timestamps flow through `BufferQueue` into `SurfaceFlinger` and your `analysisExecutor` thread.

### 11 · 📚 References
- [CameraX Overview & Architecture](https://developer.android.com/media/camera/camerax) — official UseCase combinations, hardware-level requirements, and `CameraXViewfinder` Compose integration.
- [CameraX Image Analysis & Backpressure](https://developer.android.com/media/camera/camerax/analyze) — official `STRATEGY_KEEP_ONLY_LATEST`, `YUV_420_888`, and `rotationDegrees` rules.
- [`ImageFormat.YUV_420_888` API Specification](https://developer.android.com/reference/android/graphics/ImageFormat#YUV_420_888) — authoritative specification of `planes`, `rowStride`, and `pixelStride` guarantees.

---

## Bluetooth Low Energy (BLE) — Permissions, CompanionDeviceManager & the GATT Command Queue Invariant

🟢 **Do this:** prefer **`CompanionDeviceManager`** (zero runtime Bluetooth scan or Location permission!) or `BLUETOOTH_SCAN` with `neverForLocation` on Android 12+, **serialize every `BluetoothGatt` command through a single per-connection coroutine `Mutex` queue**, and always call **`gatt.close()`** after `disconnect()` so you never exhaust Android's ~32-client registration pool (`GATT_ERROR = 133`).

### 1 · In one line
Android's `BluetoothGatt` client is an **unqueued, single-in-flight asynchronous state machine** over a `2.4 GHz` radio link: issuing a second read, write, descriptor update, or MTU negotiation before the previous callback arrives silently drops the command and returns `false`.

> 🌍 **Real-world analogy:** Imagine communicating with a submarine (`BLE Peripheral`) over a **single-channel acoustic modem (`BluetoothGatt`)**. Every command you send ("negotiate `517`-byte packet size", "list onboard sensors", "turn on heart-rate alerts via `0x2902` CCCD") must travel through the water and echo back an acknowledgement callback (`onMtuChanged`, `onServicesDiscovered`, `onDescriptorWrite`) before the modem unlocks for the next message. If two crew members shout into the microphone `1 ms` apart, the modem drops the second message on the floor without throwing an exception — and if you hang up the phone (`disconnect()`) without returning the modem badge to the front desk (`close()`), after `~32` trips nobody on the ship can open a radio channel at all (`status = 133`)!

### 2 · The problem it solves
BLE looks deceptively simple in tutorials (`connectGatt` -> `discoverServices` -> `readCharacteristic`), yet Bluetooth connectivity routinely tops crash-free bug reports in health, automotive, POS, and smart-home apps for three concrete reasons:

| Naive BLE pattern | What it actually costs you in production |
|---|---|
| **Requesting `ACCESS_FINE_LOCATION` on Android 12–16 just to pair headphones or a heart-rate strap** | Users see *"Allow FitnessApp to access this device's precise GPS location?"*, suspect spyware, deny the prompt, and churn during onboarding. |
| **Calling `gatt.requestMtu(517)` + `gatt.discoverServices()`, or enabling `2` characteristic notifications back-to-back** | `BluetoothGatt`'s internal `mDeviceBusy` flag is `true` from the first call; the second call **silently returns `false`** and its `BluetoothGattCallback` **never fires**, hanging your UI spinner forever. |
| **Calling `gatt.disconnect()` on retry/dispose while forgetting `gatt.close()`** | Leaks a system-wide `mClientIf` GATT client interface slot inside `com.android.bluetooth` (capped at `~32` across the entire OS!), causing subsequent `connectGatt` calls to fail immediately with undocumented **`status = 133` (`GATT_ERROR`)**. |

### 3 · Why it was designed this way
- **The forcing constraint:** The BLE Attribute Protocol (**ATT**, Core Spec Vol 3, Part F) is strictly **sequential request-response per bearer**: a GATT Client may have **at most one ATT request pending** (`Exchange MTU Request`, `Read By Group Type Request`, `Read Request`, `Write Request`) until the Peripheral replies with the matching ATT Response or an `ATT_TIMEOUT` (`30 seconds`) expires.
- **The invariant:** **For any `BluetoothGatt` instance, at most one asynchronous GATT client operation may be in flight between its `gatt.operation(...) == true` invocation on the caller thread and the corresponding `BluetoothGattCallback.on...` completion on the Binder callback thread.**
- **Why Android did not hide a queue inside `BluetoothGatt`:** `BluetoothGatt` is a low-level thin proxy over Android's native Bluetooth stack (`bt_stack` / Fluoride / Gabeldorsche) via Binder. Queuing unbounded requests inside the framework hides backpressure when a user walks out of `2.4 GHz` range, mixes incompatible retry policies, and risks memory buildup across dead links — leaving explicit command serialization to the app layer.

### 4 · 🏗️ How it works internally

#### Part A: Android 12+ (`API 31+`) Permission Split vs `CompanionDeviceManager`
Before Android 12, scanning BLE advertisements required `ACCESS_FINE_LOCATION` because fixed indoor BLE beacons (in airports or retail aisles) could infer a user's physical coordinates. Android 12 (`API 31`) split Bluetooth permissions cleanly:

```xml
<!-- AndroidManifest.xml: Zero-Location BLE permissions on Android 12+ (API 31+) -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Legacy devices ONLY (Android 11 / API 30 and below) -->
    <uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" android:maxSdkVersion="30" />

    <!-- Android 12+ (API 31+): neverForLocation proves to OS you don't derive physical GPS location!
         Note: Android strips location-beacon scan records (like iBeacon/Eddystone) when this flag is set,
         while medical/fitness/IoT GATT peripherals appear normally with ZERO Location prompt! -->
    <uses-permission
        android:name="android.permission.BLUETOOTH_SCAN"
        android:usesPermissionFlags="neverForLocation" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
</manifest>
```

Even better, when the user is pairing a **single personal accessory** (watch, bike trainer, glucose monitor, smart lock), **`CompanionDeviceManager`** (`API 26+`) lets the Android OS run the BLE scan and render a system device-chooser dialog — requiring **zero `BLUETOOTH_SCAN` and zero Location permissions** (`BLUETOOTH_CONNECT` is only requested once the user picks their device to open GATT):

```kotlin
// fragment
// OS-brokered BLE pairing via CompanionDeviceManager (API 33+ callback overload shown)
@androidx.annotation.RequiresApi(android.os.Build.VERSION_CODES.TIRAMISU)
fun launchZeroPermissionBlePairing(
    activity: android.app.Activity,
    serviceUuid: java.util.UUID,
    executor: java.util.concurrent.Executor,
    onSenderReady: (android.content.IntentSender) -> Unit,
) {
    val deviceManager = activity.getSystemService(android.companion.CompanionDeviceManager::class.java)
    val bleFilter = android.companion.BluetoothLeDeviceFilter.Builder()
        .setScanFilter(
            android.bluetooth.le.ScanFilter.Builder()
                .setServiceUuid(android.os.ParcelUuid(serviceUuid))
                .build(),
        )
        .build()
    val pairingRequest = android.companion.AssociationRequest.Builder()
        .addDeviceFilter(bleFilter)
        .setSingleDevice(true)
        .build()

    deviceManager.associate(
        pairingRequest,
        executor,
        object : android.companion.CompanionDeviceManager.Callback() {
            override fun onAssociationPending(intentSender: android.content.IntentSender) {
                onSenderReady(intentSender) // Launch with ActivityResultContracts.StartIntentSenderForResult()
            }
            override fun onFailure(errorMessage: CharSequence?) { /* Surface user cancellation / failure */ }
        },
    )
}
```

#### Part B: The GATT Hierarchy & Serialized Operation Lifecycle
Once you hold a `BluetoothDevice`, every GATT session traverses a strict sequence:

```mermaid
flowchart LR
    CONN["1. connectGatt (TRANSPORT_LE)"] --> MTU["2. requestMtu(517) -> wait onMtuChanged"]
    MTU --> DISC["3. discoverServices() -> wait onServicesDiscovered"]
    DISC --> CCCD["4. setCharacteristicNotification + writeDescriptor(0x2902)"]
    CCCD --> STREAM["5. onCharacteristicChanged -> SharedFlow<ByteArray>"]
    STREAM --> CLOSE["6. disconnect() -> STATE_DISCONNECTED -> close()"]
```

Notice three critical protocol rules across Steps 2, 4, and 6:
1. **BLE 4.0 ATT MTU Exchange vs BLE 4.2 Data Length Extension (`DLE`) — and Android 14+ (`API 34+`) Auto-MTU:**
   - **BLE 4.0 ATT MTU** (`gatt.requestMtu(517)`) negotiates the logical L2CAP/ATT packet ceiling (`23 -> 517` bytes). Starting in **Android 14 (`API 34+`)**, Android's Bluetooth stack **automatically initiates `MTU = 517`** on GATT connection — calling `requestMtu(desiredMtu)` explicitly remains safe across all API levels and delivers the peripheral's actual negotiated ceiling in `onMtuChanged`.
   - **BLE 4.2 Data Length Extension (`DLE`)** is a separate **Link-Layer** negotiation managed automatically by the radio controller (`LL_LENGTH_REQ`), growing physical over-the-air packets from `27` bytes to `251` bytes so a `517`-byte ATT notification takes `3` physical bursts instead of `20`.
2. **Enabling Notifications is a Two-Step Operation:**
   - `gatt.setCharacteristicNotification(characteristic, true)` is a **purely local synchronous call** telling Android's Bluetooth stack to route incoming packets for that handle to your callback. It sends **zero bytes** over the radio!
   - You **must** then look up descriptor `00002902-0000-1000-8000-00805f9b34fb` (**CCCD**) on that characteristic and execute an asynchronous `gatt.writeDescriptor(cccd, ENABLE_NOTIFICATION_VALUE)` (waiting for `onDescriptorWrite` before touching `gatt` again!).
3. **Android 13 (`API 33`) Thread-Safe Write Signatures:**
   - Pre-API 33, you mutated a shared object (`characteristic.value = payload; gatt.writeCharacteristic(characteristic)`), which caused nasty byte-array overwrite races if any code touched the characteristic before transmission completed.
   - Starting in Android 13 (`API 33`), `gatt.writeCharacteristic(characteristic, payload, writeType)` and `gatt.writeDescriptor(descriptor, payload)` pass immutable payload buffers directly and return an `Int` `BluetoothStatusCodes` status (`BluetoothStatusCodes.SUCCESS == 0`).

### 5 · 💻 Example & 🔍 Step-by-step dry-run trace

```kotlin
// fragment
// 🔴 Buggy BLE GATT setup: FAILS SILENTLY IN PRODUCTION!
override fun onConnectionStateChange(gatt: BluetoothGatt, status: Int, newState: Int) {
    if (newState == BluetoothProfile.STATE_CONNECTED) {
        gatt.requestMtu(517)       // Starts async ATT Exchange MTU Request (mDeviceBusy = true!)
        gatt.discoverServices()    // 🔴 SILENTLY RETURNS FALSE! Services are NEVER discovered!
    } else if (newState == BluetoothProfile.STATE_DISCONNECTED) {
        // 🔴 Forgot gatt.close()! Leaks 1 of ~32 system-wide client slots -> status 133 storm!
    }
}

override fun onServicesDiscovered(gatt: BluetoothGatt, status: Int) {
    // 🔴 Even if discoverServices worked, writing 2 CCCDs back-to-back drops the second one!
    enableCccdWithoutWaiting(gatt, heartRateChar)   // mDeviceBusy = true
    enableCccdWithoutWaiting(gatt, batteryLevelChar) // 🔴 SILENTLY DROPPED! Battery never updates!
}
```

```kotlin
// 🟢 Production-Safe Serialized BLE GATT Client:
// 1. Mutex serializes ALL GATT operations (1 in-flight operation invariant enforced by construction).
// 2. Per-command timeout guards against hung peripherals walking out of 2.4 GHz range.
// 3. Uses TRANSPORT_LE (prevents dual-mode status 133) + API 33 non-deprecated writeDescriptor.
// 4. Clean disconnect() -> wait STATE_DISCONNECTED -> finally { gatt.close() } prevents slot leaks.
package com.example.hardware.ble

import android.annotation.SuppressLint
import android.bluetooth.BluetoothDevice
import android.bluetooth.BluetoothGatt
import android.bluetooth.BluetoothGattCallback
import android.bluetooth.BluetoothGattCharacteristic
import android.bluetooth.BluetoothGattDescriptor
import android.bluetooth.BluetoothProfile
import android.bluetooth.BluetoothStatusCodes
import android.content.Context
import android.os.Build
import java.io.IOException
import java.util.UUID
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.NonCancellable
import kotlinx.coroutines.channels.BufferOverflow
import kotlinx.coroutines.flow.MutableSharedFlow
import kotlinx.coroutines.flow.SharedFlow
import kotlinx.coroutines.flow.asSharedFlow
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import kotlinx.coroutines.withContext
import kotlinx.coroutines.withTimeout
import kotlinx.coroutines.withTimeoutOrNull

@SuppressLint("MissingPermission") // Caller verifies BLUETOOTH_CONNECT (API 31+) before invoking
class SerializedBleGattSession(
    private val appContext: Context,
    private val bluetoothDevice: BluetoothDevice,
) {
    private val gattMutex = Mutex()
    @Volatile private var activeGatt: BluetoothGatt? = null
    @Volatile private var isConnected: Boolean = false

    @Volatile private var pendingConnect: CompletableDeferred<BluetoothGatt>? = null
    @Volatile private var pendingMtu: CompletableDeferred<Int>? = null
    @Volatile private var pendingServices: CompletableDeferred<Unit>? = null
    @Volatile private var pendingDescriptorWrite: CompletableDeferred<Unit>? = null
    @Volatile private var pendingDisconnect: CompletableDeferred<Unit>? = null

    private val _notifications = MutableSharedFlow<Pair<UUID, ByteArray>>(
        extraBufferCapacity = 64,
        onBufferOverflow = BufferOverflow.DROP_OLDEST,
    )
    val notifications: SharedFlow<Pair<UUID, ByteArray>> = _notifications.asSharedFlow()

    private val gattCallback = object : BluetoothGattCallback() {
        // NOTE: Every callback here runs on an internal Android Binder thread — NEVER touch UI directly!
        override fun onConnectionStateChange(gatt: BluetoothGatt, status: Int, newState: Int) {
            if (status == BluetoothGatt.GATT_SUCCESS && newState == BluetoothProfile.STATE_CONNECTED) {
                isConnected = true
                pendingConnect?.complete(gatt)
                return
            }

            // ALL other transitions — including a clean peripheral-initiated disconnect
            // (status == GATT_SUCCESS && newState == STATE_DISCONNECTED) or status == 133 —
            // immediately fail every in-flight deferred so nothing hangs 5 seconds!
            isConnected = false
            val failure = IOException("BLE link ended or failed: status=$status state=$newState")
            pendingConnect?.completeExceptionally(failure)
            pendingMtu?.completeExceptionally(failure)
            pendingServices?.completeExceptionally(failure)
            pendingDescriptorWrite?.completeExceptionally(failure)

            if (newState == BluetoothProfile.STATE_DISCONNECTED) {
                val disconnectWaiter = pendingDisconnect
                if (disconnectWaiter != null) {
                    disconnectWaiter.complete(Unit)
                } else {
                    // Unsolicited peripheral drop: close gatt immediately so mClientIf never leaks!
                    if (activeGatt === gatt) {
                        activeGatt = null
                    }
                    gatt.close()
                }
            }
        }

        override fun onMtuChanged(gatt: BluetoothGatt, mtu: Int, status: Int) {
            if (status == BluetoothGatt.GATT_SUCCESS) {
                pendingMtu?.complete(mtu)
            } else {
                pendingMtu?.completeExceptionally(IOException("requestMtu failed: status=$status"))
            }
        }

        override fun onServicesDiscovered(gatt: BluetoothGatt, status: Int) {
            if (status == BluetoothGatt.GATT_SUCCESS) {
                pendingServices?.complete(Unit)
            } else {
                pendingServices?.completeExceptionally(IOException("discoverServices failed: status=$status"))
            }
        }

        override fun onDescriptorWrite(
            gatt: BluetoothGatt,
            descriptor: BluetoothGattDescriptor,
            status: Int,
        ) {
            if (status == BluetoothGatt.GATT_SUCCESS) {
                pendingDescriptorWrite?.complete(Unit)
            } else {
                pendingDescriptorWrite?.completeExceptionally(
                    IOException("CCCD write failed for ${descriptor.characteristic.uuid}: status=$status"),
                )
            }
        }

        // API 33+ safe callback delivering an isolated ByteArray snapshot
        override fun onCharacteristicChanged(
            gatt: BluetoothGatt,
            characteristic: BluetoothGattCharacteristic,
            value: ByteArray,
        ) {
            _notifications.tryEmit(characteristic.uuid to value.copyOf())
        }

        // API <= 32 callback (must copy bytes immediately before native stack mutates characteristic!)
        @Deprecated("Used by Android 12 (API 32) and below")
        @Suppress("DEPRECATION")
        override fun onCharacteristicChanged(
            gatt: BluetoothGatt,
            characteristic: BluetoothGattCharacteristic,
        ) {
            if (Build.VERSION.SDK_INT < Build.VERSION_CODES.TIRAMISU) {
                val snapshot = characteristic.value?.copyOf() ?: return
                _notifications.tryEmit(characteristic.uuid to snapshot)
            }
        }
    }

    suspend fun connectAndConfigure(
        desiredMtu: Int = 517,
        notifiableCharacteristics: List<Pair<UUID, UUID>>,
    ): Int = gattMutex.withLock {
        isConnected = false
        val connectDeferred = CompletableDeferred<BluetoothGatt>()
        pendingConnect = connectDeferred

        // Always pass TRANSPORT_LE so dual-mode chips never attempt Classic BR/EDR (avoids status 133!)
        val initiatedGatt = bluetoothDevice.connectGatt(
            appContext,
            /* autoConnect = */ false,
            gattCallback,
            BluetoothDevice.TRANSPORT_LE,
        ) ?: throw IOException("BluetoothAdapter unavailable")
        activeGatt = initiatedGatt

        try {
            val gatt = withTimeout(CONNECT_TIMEOUT_MS) { connectDeferred.await() }

            // Step 1 (Serialized): Negotiate ATT MTU and WAIT for onMtuChanged.
            // (On Android 14+ / API 34+, calling requestMtu() requests 517 regardless of the value
            // passed, and reports the peripheral's negotiated ceiling via onMtuChanged!)
            val negotiatedMtu = runGattStep(
                assignSlot = { pendingMtu = it },
                clearSlot = { pendingMtu = null },
                trigger = { gatt.requestMtu(desiredMtu) },
            )

            // Step 2 (Serialized): Discover GATT service table and WAIT for onServicesDiscovered
            runGattStep(
                assignSlot = { pendingServices = it },
                clearSlot = { pendingServices = null },
                trigger = { gatt.discoverServices() },
            )

            // Step 3 (Serialized): Enable each characteristic's CCCD ONE AT A TIME!
            for ((serviceUuid, characteristicUuid) in notifiableCharacteristics) {
                enableCharacteristicNotificationLocked(gatt, serviceUuid, characteristicUuid)
            }
            negotiatedMtu
        } catch (error: Throwable) {
            // NonCancellable guarantees clean radio disconnect + gatt.close() even on coroutine cancellation!
            withContext(NonCancellable) {
                disconnectAndCloseInternal()
            }
            throw error
        } finally {
            pendingConnect = null
        }
    }

    private suspend fun enableCharacteristicNotificationLocked(
        gatt: BluetoothGatt,
        serviceUuid: UUID,
        characteristicUuid: UUID,
    ) {
        val characteristic = gatt.getService(serviceUuid)?.getCharacteristic(characteristicUuid)
            ?: throw IOException("Missing characteristic $characteristicUuid in service $serviceUuid")

        if (!gatt.setCharacteristicNotification(characteristic, true)) {
            throw IOException("Local setCharacteristicNotification returned false for $characteristicUuid")
        }

        val cccdDescriptor = characteristic.getDescriptor(CCCD_DESCRIPTOR_UUID)
            ?: throw IOException("Missing 0x2902 CCCD descriptor on $characteristicUuid")

        // Check PROPERTY_NOTIFY first (fast unacknowledged stream) before PROPERTY_INDICATE (ACK per packet)
        val charProperties = characteristic.properties
        val cccdPayload = when {
            (charProperties and BluetoothGattCharacteristic.PROPERTY_NOTIFY) != 0 ->
                BluetoothGattDescriptor.ENABLE_NOTIFICATION_VALUE
            (charProperties and BluetoothGattCharacteristic.PROPERTY_INDICATE) != 0 ->
                BluetoothGattDescriptor.ENABLE_INDICATION_VALUE
            else -> throw IOException(
                "Characteristic $characteristicUuid supports neither NOTIFY nor INDICATE",
            )
        }

        runGattStep(
            assignSlot = { pendingDescriptorWrite = it },
            clearSlot = { pendingDescriptorWrite = null },
            trigger = { writeDescriptorCompat(gatt, cccdDescriptor, cccdPayload) },
        )
    }

    private fun writeDescriptorCompat(
        gatt: BluetoothGatt,
        descriptor: BluetoothGattDescriptor,
        payload: ByteArray,
    ): Boolean = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
        gatt.writeDescriptor(descriptor, payload) == BluetoothStatusCodes.SUCCESS
    } else {
        @Suppress("DEPRECATION")
        descriptor.setValue(payload) && @Suppress("DEPRECATION") gatt.writeDescriptor(descriptor)
    }

    private suspend fun <T> runGattStep(
        assignSlot: (CompletableDeferred<T>) -> Unit,
        clearSlot: () -> Unit,
        trigger: () -> Boolean,
    ): T {
        val deferred = CompletableDeferred<T>()
        assignSlot(deferred)
        try {
            if (!trigger()) {
                throw IOException("BluetoothGatt rejected command (device busy or disconnected)")
            }
            return withTimeout(GATT_COMMAND_TIMEOUT_MS) { deferred.await() }
        } finally {
            clearSlot()
        }
    }

    suspend fun closeSession() = gattMutex.withLock {
        disconnectAndCloseInternal()
    }

    private suspend fun disconnectAndCloseInternal() {
        val gatt = activeGatt ?: return
        activeGatt = null
        try {
            if (isConnected) {
                val disconnectDeferred = CompletableDeferred<Unit>()
                pendingDisconnect = disconnectDeferred
                gatt.disconnect()
                // Only await STATE_DISCONNECTED when link was actually connected!
                withTimeoutOrNull(DISCONNECT_GRACE_MS) { disconnectDeferred.await() }
            }
        } finally {
            pendingDisconnect = null
            isConnected = false
            gatt.close() // Frees the scarce mClientIf registration slot in system_server!
        }
    }

    companion object {
        val CCCD_DESCRIPTOR_UUID: UUID = UUID.fromString("00002902-0000-1000-8000-00805f9b34fb")
        private const val CONNECT_TIMEOUT_MS = 10_000L
        private const val GATT_COMMAND_TIMEOUT_MS = 5_000L
        private const val DISCONNECT_GRACE_MS = 1_500L
    }
}
```

#### 🔍 Step-by-Step Dry-Run State Trace (Heart-Rate + Battery BLE Session)

| Step | Action / Radio Event | `gattMutex` & In-Flight Slot | `bt_stack` (`mDeviceBusy`) | Outcome / Why Invariant Holds |
|---:|---|---|---|---|
| **0** | `connectGatt(..., autoConnect = false, TRANSPORT_LE)` | Locked; `pendingConnect` armed | `false` (`mClientIf = 6` allocated) | Direct foreground scan/connect (`autoConnect = false`) uses fast scan window instead of slow background duty cycle. |
| **1** | Binder fires `onConnectionStateChange(SUCCESS, STATE_CONNECTED)` | `pendingConnect` completes | `false` | Radio link established at default **`MTU = 23`** (`20`-byte payload). |
| **2** | `gatt.requestMtu(517)` invoked | `pendingMtu` armed | `true` -> ATT `Exchange MTU Req` | Only **1** ATT request is in the air. |
| **3** | Peripheral replies `onMtuChanged(mtu = 247, SUCCESS)` | `pendingMtu` resumes (`247`) | `false` | Peripheral capped MTU at `247` (`244` payload bytes); lock advances cleanly to Step 4! |
| **4** | `gatt.discoverServices()` invoked -> `onServicesDiscovered(SUCCESS)` | `pendingServices` awaits & resumes | `true` -> `false` | Service/Characteristic/Descriptor handle cache populated in `BluetoothGatt`. |
| **5** | Heart-Rate (`0x2A37`): `setCharacteristicNotification(true)` + `writeDescriptor(0x2902, 01 00)` | `pendingDescriptorWrite` awaits `onDescriptorWrite` | `true` -> `false` | Battery CCCD write **waits** until Heart-Rate `onDescriptorWrite` completes — zero dropped commands! |
| **6** | Battery (`0x2A19`): `setCharacteristicNotification(true)` + `writeDescriptor(0x2902, 01 00)` | `pendingDescriptorWrite` awaits `onDescriptorWrite` | `true` -> `false` | Both notifications active; `gattMutex` unlocks. |
| **7** | Peripheral pushes HR packets at `1 Hz` | `onCharacteristicChanged` copies bytes -> `_notifications.tryEmit` | `false` (unsolicited HVX packet) | Server-initiated notifications do **not** collide with client mutex; Binder thread never blocks! |
| **8** | Screen closes -> `closeSession()` | `gatt.disconnect()` -> `STATE_DISCONNECTED` -> **`gatt.close()`** | `mClientIf = 6` **freed** | Graceful radio tear-down followed by deterministic slot release; zero `status 133` leak! |

### 6 · ⚠️ Caveats & gotchas
- **`kotlinx.coroutines.sync.Mutex` is non-reentrant (self-deadlock trap!):** Unlike `synchronized` or `ReentrantLock`, if a coroutine already inside `gattMutex.withLock { ... }` calls *another* `suspend` method that also acquires `gattMutex.withLock` (for instance, calling `closeSession()` instead of the lock-free helper `disconnectAndCloseInternal()` inside `connectAndConfigure()`'s `catch` block!), the coroutine **suspends waiting on itself forever**. Acquire `gattMutex` strictly at outer public entry points and keep private `...Locked` / `...Internal` helpers lock-free.
- **BLE Scan Throttling (The `5`-Scans-Per-`30`-Seconds Trap):** Since Android 7.0, starting and stopping `BluetoothLeScanner.startScan()` more than **`5` times within any `30`-second window** silently converts your scan into an opportunistic no-op that returns zero results! Start one filtered scan (`ScanFilter` by Service UUID), collect results, and stop once before `connectGatt` (active scanning competes with connection establishment for the shared `2.4 GHz` antenna!).
- **`autoConnect = false` vs `autoConnect = true`:** Use **`autoConnect = false`** for immediate user-initiated foreground connections (fast high-duty scan, fails after `~10–30 s` if out of range). Reserve **`autoConnect = true`** for background reconnection to an already-known/bonded address (does *not* time out, uses ultra-low-power controller whitelist scanning, and can take several seconds even when the device sits nearby).
- **GATT Service Caching Trap (`refresh()`):** Android caches a bonded peripheral's GATT table across connections. If an IoT peripheral updates its GATT layout during firmware development without implementing the standard **`0x2A05` Service Changed** characteristic, `discoverServices()` returns stale cached services until Bluetooth is toggled or the bond is cleared. Ship `0x2A05` Service Changed on your firmware rather than relying on hidden-API reflection (`BluetoothGatt.refresh()`).
- **Callback Threading:** `BluetoothGattCallback` methods run on an **internal Binder thread** inside your process. Never block that thread with `runBlocking` or heavy disk/DB I/O — blocking one Binder callback stalls delivery of subsequent GATT callbacks (including the very `onDescriptorWrite` or `STATE_DISCONNECTED` event you may be waiting for!).

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Calling `gatt.setCharacteristicNotification(char, true)` subscribes to BLE notifications."* | It only flips a local routing boolean inside Android's Bluetooth stack. Without writing `0x0100` (or `0x0200` for indications) to the `0x2902` CCCD descriptor over the air, the peripheral never transmits a single notification packet. |
| *"`gatt.requestMtu(517)` guarantees `517`-byte packets."* | `requestMtu` is a **negotiation**; the effective MTU is `min(phoneMax, peripheralMax)` returned in `onMtuChanged(gatt, mtu, status)`. Always chunk outgoing writes using `negotiatedMtu - 3`! |
| *"`GATT_ERROR` (`status = 133`) is random Android Bluetooth flakiness you can only fix with `delay(500)`."* | `133` (`0x85`) is a generic catch-all code in `gatt_api.h`, most commonly triggered by **leaked unclosed `BluetoothGatt` clients**, **forgetting `TRANSPORT_LE`** on dual-mode chips, **scanning while connecting**, or **RF range loss during connection handshake**. Fixing those four deterministic bugs eliminates the vast majority of `133` errors. |

### 8 · ✅❌ Pros & cons

| Approach | ✅ Pros | ❌ Cost / Limitation |
|---|---|---|
| **`CompanionDeviceManager` + Serialized `BluetoothGatt`** | Zero `BLUETOOTH_SCAN` / Location prompt, OS background presence hooks, deterministic GATT execution | System picker pairs one user-selected device at a time (not meant for passive multi-beacon room radar) |
| **`BluetoothLeScanner` + `neverForLocation` (`API 31+`)** | Custom in-app multi-device signal-strength (`RSSI`) list without asking Android 12+ users for GPS | Still requires `ACCESS_FINE_LOCATION` fallback code path on Android 10–11 (`API 29–30`) |
| **Nordic `Kotlin-BLE-Library` / `RxAndroidBle` / AndroidX `BluetoothLe` (alpha)** | Pre-built command queue + scan/connect coroutine wrappers | Third-party wrapper abstractions can lag new API 33–36 `CompanionDeviceManager` or LE Audio features |

### 9 · 🎯 When to use / avoid
- **✅ Use BLE GATT when:** exchanging structured sensor telemetry, control commands, keys, or firmware chunks (`<= ~100–200 KB/s` with `2M PHY` + `517 MTU`) at milliwatt power budgets.
- **✅ Use BLE L2CAP Connection-Oriented Channels (`BluetoothDevice.createL2capChannel(psm)` on `API 29+`) when:** streaming larger binary logs/files over BLE without per-characteristic ATT overhead.
- **🚫 Avoid BLE GATT when:** transferring multi-megabyte camera rolls or continuous lossless audio — negotiate **Wi-Fi Aware / Wi-Fi Direct (`Peer-to-Peer`)** (bootstrapping credentials over BLE or NFC!) or **LE Audio Isochronous Channels**.

### 10 · 🔍 How to observe it
- **Bluetooth HCI Snoop Log + Wireshark (The Ultimate Truth):** Enable *Developer Options -> Enable Bluetooth HCI snoop log*, reproduce the issue, run `adb bugreport`, extract `btsnoop_hci.log` (`FS/data/misc/bluetooth/logs/`), and open it in **Wireshark** (`btatt` filter). You can inspect every exact ATT `Exchange MTU`, `Write Request (0x2902)`, and `Handle Value Notification` packet over the `2.4 GHz` air interface!
- **Check leaked `mClientIf` GATT registrations live:** Run `adb shell dumpsys bluetooth_manager` (look under the `GATT` client map section) — if your package lists multiple stale client entries after leaving the screen, you have a `gatt.close()` leak!

### 11 · 📚 References
- [Bluetooth Low Energy (BLE) Overview](https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview) — official GATT client setup, scanning rules, and data transfer guide.
- [Bluetooth Permissions on Android 12+](https://developer.android.com/develop/connectivity/bluetooth/bt-permissions) — official `BLUETOOTH_SCAN`, `neverForLocation`, and `BLUETOOTH_CONNECT` specification.
- [Companion Device Pairing](https://developer.android.com/develop/connectivity/bluetooth/companion-device-pairing) — zero-permission OS device association and `CompanionDeviceService` presence callbacks.

---

## NFC (NDEF & Host Card Emulation) & High-Rate Sensor Batching

🟢 **Do this:** use **`NfcAdapter.enableReaderMode()`** when scanning NFC tags in the foreground, keep **`HostApduService.processCommandApdu()`** non-blocking (`return null` + async `sendResponseApdu()` for Keystore crypto) with `requireDeviceUnlock="true"`, and pass **`maxReportLatencyUs > 0`** on background/logging **`SensorManager`** listeners so the hardware FIFO lets the main CPU sleep.

### 1 · In one line
NFC pairs **`13.56 MHz` inductive reader polling (`enableReaderMode` / `NDEF`)** with **OS-routed smart-card emulation (`HostApduService` speaking ISO-7816 `APDU` frames within a `~200 ms` physical tap window)**, while `SensorManager` decouples **sensor sampling rate** from **CPU wakeup rate** via on-chip hardware FIFO batching.

> 🌍 **Real-world analogy:**
> - **NFC `NDEF` vs `HCE`:** Reading an `NDEF` sticker is like scanning a **printed QR business card** lying on a desk; **Host Card Emulation (`HCE`)** turns your phone into an **interactive diplomatic passport** where the border gate (`NFC terminal`) shouts a cryptographic riddle (`APDU` challenge) powered by a `4 cm` magnetic field, and `NfcService` wakes your `HostApduService` back-office clerk to sign the answer before the traveller lifts their hand away (`~200 ms`)!
> - **Sensor Hardware FIFO Batching:** Instead of a night watchman (`MEMS accelerometer`) banging on the CEO's bedroom door (`Main SoC CPU`) `50` times every second to report *"still walking"*, the watchman jots `500` readings onto a **clipboard (`Sensor Hub Hardware FIFO`)** and slides the full clipboard under the door once every `10` seconds (`maxReportLatencyUs = 10_000_000`), letting the CEO sleep uninterrupted!

### 2 · The problem it solves

| Naive NFC / Sensor implementation | What it actually costs you in production |
|---|---|
| **Relying solely on Manifest `ACTION_NDEF_DISCOVERED` while your scanner screen is already open** | Tapping a tag re-launches/new-intents the `Activity`, plays default system sounds, or pops an OS app-chooser dialog right over your checkout UI, while calling `ndef.readNdefMessage()` on the Main Thread risks I/O stalls on slow Type 2/4 tags. |
| **Static replayable badge ID or blocking disk/network calls inside `HostApduService.processCommandApdu()`** | Static UIDs can be cloned by any `$30` NFC tool; blocking `processCommandApdu()` (which runs on the **Main Thread**!) stalls UI or misses the terminal's `~100–300 ms` RF field window before `DEACTIVATION_LINK_LOSS`. |
| **Registering `SensorManager` with `SENSOR_DELAY_GAME` (`maxReportLatencyUs = 0`) for step/workout logging** | Interrupts the main Application Processor `50` times per second continuously, blocking kernel suspend and triggering Play Vitals excessive battery/sensor drain flags. |

### 3 · Why it was designed this way
- **The forcing constraints:**
  1. **NFC RF field geometry (`13.56 MHz`, `~4 cm` coupling range):** A human tap holds the phone inside the reader's inductive field for roughly **`150–300 ms`**. Over ISO-DEP (`106–424 kbps`), the entire `SELECT AID` + challenge-response exchange must finish in tens of milliseconds without waiting for a cold UI Activity launch or cloud round-trip.
  2. **SoC Standby Power Budget:** Keeping the main multi-core Application Processor awake burns **`150–600 mW`**, whereas the dedicated Cortex-M / Hexagon **Sensor Hub DSP** samples MEMS accelerometers/gyroscopes into SRAM FIFO buffers at **`< 2 mW`**.
- **The invariants:**
  1. **HCE AID Routing Invariant:** `NfcService` binds your `HostApduService` upon receiving an ISO/IEC 7816-4 `SELECT AID` (`00 A4 04 00 <Lc> <AID>`) matching your declared `<aid-filter>`, routes every subsequent `APDU` on that logical channel to that same service, and guarantees `onDeactivated(reason)` when another AID is selected or the RF field drops.
  2. **Sensor FIFO Batching Invariant:** Every physical sample at `samplingPeriodUs` is timestamped cleanly at hardware capture time (`SensorEvent.timestamp` in `elapsedRealtimeNanos`), regardless of how many seconds later `maxReportLatencyUs` flushes the batch to Kotlin!

### 4 · 🏗️ How it works internally

#### Part A: NFC Tag Reading (`enableReaderMode`) vs Host Card Emulation (`HostApduService`)
When your scanner UI is visible in the foreground, **`NfcAdapter.enableReaderMode(activity, callback, flags, extras)`** overrides system intent dispatch and delivers `Tag` objects directly to a **background Binder reader thread** — where you can safely perform blocking `Ndef.get(tag)?.use { it.connect(); it.ndefMessage }` calls without touching the Main Thread!

```kotlin
// fragment
// Foreground NDEF tag reading: callback runs on a Binder reader thread (zero Activity re-launch flicker!)
fun bindForegroundNfcReader(
    activity: android.app.Activity,
    onPayloadText: (String) -> Unit,
): () -> Unit {
    val adapter = android.nfc.NfcAdapter.getDefaultAdapter(activity) ?: return {}
    val flags = android.nfc.NfcAdapter.FLAG_READER_NFC_A or
        android.nfc.NfcAdapter.FLAG_READER_NFC_B or
        android.nfc.NfcAdapter.FLAG_READER_NO_PLATFORM_SOUNDS
    adapter.enableReaderMode(
        activity,
        { tag ->
            // Runs on a Binder thread — safe for blocking tag I/O, so marshal UI callbacks to Main!
            // Guard I/O + NDEF parsing: lifting the phone mid-tap throws TagLostException / IOException!
            try {
                android.nfc.tech.Ndef.get(tag)?.use { ndefTag ->
                    ndefTag.connect()
                    val record = ndefTag.ndefMessage?.records?.firstOrNull() ?: return@use
                    val decodedText = when {
                        record.tnf == android.nfc.NdefRecord.TNF_WELL_KNOWN &&
                            record.type.contentEquals(android.nfc.NdefRecord.RTD_TEXT) -> {
                            val payload = record.payload
                            if (payload.isEmpty()) return@use
                            // Kotlin Byte is signed (-128..127); mask with 0xFF (or .toUByte().toInt()) for unsigned bits!
                            val statusByte = payload[0].toInt() and 0xFF
                            val isUtf16 = (statusByte and 0x80) != 0
                            val langLen = statusByte and 0x3F
                            if (payload.size < 1 + langLen) return@use
                            val textCharset = if (isUtf16) Charsets.UTF_16 else Charsets.UTF_8
                            String(payload, 1 + langLen, payload.size - 1 - langLen, textCharset)
                        }
                        // For RTD_URI / Smart Poster / external URIs, record.toUri() expands URI prefix codes!
                        else -> record.toUri()?.toString() ?: return@use
                    }
                    activity.runOnUiThread { onPayloadText(decodedText) }
                }
            } catch (_: java.io.IOException) {
                // Tag moved out of RF field mid-read; ignore cleanly and wait for next tap.
            } catch (_: android.nfc.FormatException) {
                // Malformed NDEF message on sticker; ignore cleanly without crashing Binder thread.
            }
        },
        flags,
        null,
    )
    return { adapter.disableReaderMode(activity) } // Invoke inside DisposableEffect onDispose / onPause!
}
```

For **Host Card Emulation (`HCE`)**, no Activity needs to be open at all:

```mermaid
sequenceDiagram
    participant R as External Terminal (POS / Door)
    participant N as Phone NfcService (AID Router)
    participant S as Your HostApduService (Main Thread)
    participant K as Coroutine + Keystore Signer
    R->>N: 1. SELECT AID (00 A4 04 00 07 F0394148148100)
    N->>S: processCommandApdu(selectBytes)
    S-->>N: badgeId + freshNonce + 90 00 (Immediate)
    N-->>R: badgeId + freshNonce + 90 00
    R->>N: 2. SIGN CHALLENGE (80 CA 00 00 10 <terminalNonce>)
    N->>S: processCommandApdu(challengeBytes)
    S-->>N: return null (Non-blocking!)
    S->>K: Sign(freshNonce || terminalNonce)
    K->>S: sendResponseApdu(signature + 90 00)
    S-->>R: signature + 90 00 (< 40 ms total)
    R--xN: User lifts phone (RF Field Lost)
    N->>S: onDeactivated(DEACTIVATION_LINK_LOSS)
```

**Beginner decoder ring — ISO/IEC 7816-4 `APDU` command & status bytes:**

| ISO-7816 APDU Part | Byte Layout / Hex | Plain-English Meaning | Example in `AccessBadgeApduService` |
|---|---|---|---|
| **Command Header (`4` bytes)** | `[CLA, INS, P1, P2]` | **`CLA`** = instruction class (`00` standard ISO, `80` proprietary); **`INS`** = verb (`A4` = `SELECT`, `CA` = `SIGN/GET DATA`); **`P1, P2`** = parameters (`04 00` = select by `AID` name). | `00 A4 04 00` (Select `AID`) · `80 CA 00 00` (Sign challenge) |
| **Command Body (`0..N` bytes)** | `[Lc, Data..., Le]` | **`Lc`** = byte length of incoming `Data`; **`Data`** = payload (`AID` or challenge); **`Le`** = max response bytes expected (`00` = up to `256` bytes; omitted if none). | `07 F0394148148100` (`Lc = 7`, `7`-byte `AID`) |
| **Success Status (`SW1 SW2`)** | `90 00` | **OK (`SW_OK`)** — trailing `2`-byte status word appended to every valid response (`[payload \|\| 90 00]`, like HTTP `200 OK`). | `<8B phoneNonce> 90 00` · `<ECDSA sig> 90 00` |
| **Error Statuses (`SW1 SW2`)** | `6A 82` · `69 85` · `6F 00` | **`6A 82`** = Not Found (unknown `AID`, like `404`); **`69 85`** = Conditions Not Satisfied (`SIGN` before `SELECT AID`, like `409`); **`6F 00`** = Internal Error (like `500`). | `6A 82` on wrong `AID`; `69 85` if `currentTapNonce == null`; `6F 00` on crypto error |

You register your AIDs with Android's NFC router in `res/xml/apduservice.xml` and `AndroidManifest.xml`:

```xml
<!-- res/xml/apduservice.xml -->
<host-apdu-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/corporate_badge_description"
    android:requireDeviceUnlock="true"
    android:apduServiceBanner="@drawable/badge_banner">

    <!-- category="other" ensures your custom access/transit AID coexists cleanly with Google Wallet ("payment") -->
    <aid-group
        android:category="other"
        android:description="@string/corporate_badge_group">
        <!-- Proprietary/registered 5-to-16-byte hex Application Identifier (F0... = proprietary range) -->
        <aid-filter android:name="F0394148148100" />
    </aid-group>
</host-apdu-service>
```

```xml
<!-- AndroidManifest.xml declaration: MUST be protected by BIND_NFC_SERVICE so rogue apps cannot bind it! -->
<service
    android:name=".nfc.AccessBadgeApduService"
    android:exported="true"
    android:permission="android.permission.BIND_NFC_SERVICE">
    <intent-filter>
        <action android:name="android.nfc.cardemulation.action.HOST_APDU_SERVICE" />
    </intent-filter>
    <meta-data
        android:name="android.nfc.cardemulation.host_apdu_service"
        android:resource="@xml/apduservice" />
</service>
```

#### Part B: `SensorManager` Sampling vs Hardware FIFO Batching
Compare the two timing arguments in `sensorManager.registerListener(listener, sensor, samplingPeriodUs, maxReportLatencyUs)`:

| Use case | Sensor type | `samplingPeriodUs` | `maxReportLatencyUs` | Hardware behavior |
|---|---|---|---|---|
| **Live AR overlay / 3D compass** | `TYPE_GAME_ROTATION_VECTOR` | `16_667` (`60 Hz`) | **`0`** (streaming) | Immediate delivery per sample; only keep active between `ON_START` and `ON_STOP`! |
| **Workout motion / gesture classifier** | `TYPE_LINEAR_ACCELERATION` | `20_000` (`50 Hz`) | **`10_000_000`** (`10 s` FIFO) | Sensor Hub buffers up to `sensor.fifoMaxEventCount` events in SRAM while main CPU sleeps. |
| **All-day pedometer** | `TYPE_STEP_COUNTER` (`ACTIVITY_RECOGNITION` perm) | `SENSOR_DELAY_NORMAL` | **`60_000_000`** (`60 s` FIFO) | Hardware step detector counts steps completely on the DSP at microwatt power. |

### 5 · 💻 Example & 🔍 Step-by-step dry-run trace

```kotlin
// fragment
// 🔴 Buggy HCE + Sensor anti-patterns:
class BuggyBadgeApduService : android.nfc.cardemulation.HostApduService() {
    override fun processCommandApdu(commandApdu: ByteArray, extras: android.os.Bundle?): ByteArray {
        // 🔴 Bug 1: Network/HTTP call on Main Thread inside a ~200 ms physical NFC tap!
        // User lifts phone long before HTTP returns -> transaction fails + blocks Main Thread!
        val token = blockingHttpClient.fetchTapToken()
        // 🔴 Bug 2: Static token without per-tap challenge nonce is trivially replayable!
        return token + byteArrayOf(0x90.toByte(), 0x00.toByte())
    }
    override fun onDeactivated(reason: Int) = Unit
}
```

```kotlin
// 🟢 Production-Safe HCE Service + Hardware-FIFO Sensor Flow:
// 1. Offline challenge-response using TEE-backed Android Keystore ECDSA signing (~5-25 ms, works underground!).
// 2. Non-blocking processCommandApdu returns null and replies via sendResponseApdu() guarded by tapGeneration.
// 3. Re-throws CancellationException and wipes ephemeral session nonce immediately on onDeactivated().
// 4. Sensor callbackFlow uses maxReportLatencyUs FIFO batching and unregisters cleanly in awaitClose.
package com.example.hardware.nfc

import android.hardware.Sensor
import android.hardware.SensorEvent
import android.hardware.SensorEventListener
import android.hardware.SensorManager
import android.nfc.cardemulation.HostApduService
import android.os.Bundle
import java.security.KeyStore
import java.security.SecureRandom
import java.security.Signature
import java.util.concurrent.atomic.AtomicInteger
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.Job
import kotlinx.coroutines.SupervisorJob
import kotlinx.coroutines.cancel
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.callbackFlow
import kotlinx.coroutines.launch

class AccessBadgeApduService : HostApduService() {

    private val serviceScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
    private val secureRandom = SecureRandom()
    private val tapGeneration = AtomicInteger(0)
    private var activeSigningJob: Job? = null
    private var currentTapNonce: ByteArray? = null

    override fun processCommandApdu(commandApdu: ByteArray?, extras: Bundle?): ByteArray? {
        if (commandApdu == null || commandApdu.size < 4) return SW_INTERNAL_ERROR

        // Case 1: ISO-7816 SELECT by AID header -> [00 A4 04 00 Lc <AID> ...]
        if (isSelectByNameHeader(commandApdu)) {
            if (!matchesBadgeAid(commandApdu)) return SW_NOT_FOUND
            activeSigningJob?.cancel()
            activeSigningJob = null
            tapGeneration.incrementAndGet() // Fence off any slow signer from a prior tap!
            val freshNonce = ByteArray(8).also(secureRandom::nextBytes)
            currentTapNonce = freshNonce
            return freshNonce + SW_OK // Fast in-memory reply (~0.1 ms)
        }

        // Case 2: Proprietary SIGN_CHALLENGE -> [80 CA 00 00 Lc <16-byte readerChallenge>]
        if (commandApdu[0] == 0x80.toByte() && commandApdu[1] == 0xCA.toByte()) {
            val tapNonceSnapshot = currentTapNonce?.copyOf() ?: return SW_CONDITIONS_NOT_SATISFIED
            // Kotlin Byte is signed (-128..127); mask with 0xFF (or .toUByte().toInt()) for unsigned 0..255!
            val challengeLength = commandApdu.getOrNull(4)?.toInt()?.and(0xFF) ?: return SW_WRONG_LENGTH
            if (commandApdu.size < 5 + challengeLength || challengeLength != 16) return SW_WRONG_LENGTH

            val readerChallenge = commandApdu.copyOfRange(5, 5 + challengeLength)
            val expectedGeneration = tapGeneration.get()
            activeSigningJob?.cancel()
            activeSigningJob = serviceScope.launch {
                val apduReply = try {
                    val signatureBytes = signTapTranscript(tapNonceSnapshot, readerChallenge)
                    signatureBytes + SW_OK
                } catch (cancelError: CancellationException) {
                    throw cancelError // Always re-throw coroutine cancellation!
                } catch (_: Exception) {
                    SW_INTERNAL_ERROR
                }
                // Never call sendResponseApdu if this tap already deactivated or a new SELECT AID arrived!
                if (tapGeneration.get() == expectedGeneration) {
                    sendResponseApdu(apduReply)
                }
            }
            // Return null immediately so the Main Thread stays completely unblocked!
            return null
        }

        return SW_INS_NOT_SUPPORTED
    }

    override fun onDeactivated(reason: Int) {
        tapGeneration.incrementAndGet() // Invalidate any in-flight background signer immediately!
        activeSigningJob?.cancel()
        activeSigningJob = null
        currentTapNonce?.fill(0) // Zero ephemeral cryptographic nonce on RF link loss or deselection
        currentTapNonce = null
    }

    override fun onDestroy() {
        serviceScope.cancel()
        super.onDestroy()
    }

    private fun isSelectByNameHeader(apdu: ByteArray): Boolean =
        apdu[0] == 0x00.toByte() && apdu[1] == 0xA4.toByte() &&
            apdu[2] == 0x04.toByte() && apdu[3] == 0x00.toByte()

    private fun matchesBadgeAid(apdu: ByteArray): Boolean {
        if (apdu.size < 5 + BADGE_AID.size) return false
        val aidLength = apdu[4].toInt() and 0xFF
        if (aidLength != BADGE_AID.size || apdu.size < 5 + aidLength) return false
        for (index in BADGE_AID.indices) {
            if (apdu[5 + index] != BADGE_AID[index]) return false
        }
        return true
    }

    private fun signTapTranscript(phoneNonce: ByteArray, readerChallenge: ByteArray): ByteArray {
        val keyStore = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
        val privateKeyEntry = keyStore.getEntry(KEYSTORE_BADGE_ALIAS, null) as KeyStore.PrivateKeyEntry
        return Signature.getInstance("SHA256withECDSA").run {
            initSign(privateKeyEntry.privateKey)
            update(phoneNonce)
            update(readerChallenge)
            sign()
        }
    }

    companion object {
        // Generate with KeyGenParameterSpec.Builder(..., PURPOSE_SIGN) WITHOUT setIsStrongBoxBacked(true)
        // so TEE signs in ~5-25 ms rather than StrongBox's 50-300 ms SPI bus latency!
        private const val KEYSTORE_BADGE_ALIAS = "corporate_access_badge_ecdsa"
        private val BADGE_AID = byteArrayOf(
            0xF0.toByte(), 0x39, 0x41, 0x48, 0x14, 0x81.toByte(), 0x00,
        )
        private val SW_OK = byteArrayOf(0x90.toByte(), 0x00)
        private val SW_NOT_FOUND = byteArrayOf(0x6A, 0x82.toByte())
        private val SW_CONDITIONS_NOT_SATISFIED = byteArrayOf(0x69, 0x85.toByte())
        private val SW_WRONG_LENGTH = byteArrayOf(0x67, 0x00)
        private val SW_INS_NOT_SUPPORTED = byteArrayOf(0x6D, 0x00)
        private val SW_INTERNAL_ERROR = byteArrayOf(0x6F, 0x00)
    }
}

/**
 * Lifecycle-safe IMU motion stream.
 * Pass maxReportLatencyUs = 0 for live 60 Hz AR overlays, or e.g. 10_000_000 (10 s)
 * for battery-efficient hardware FIFO batching on the Sensor Hub DSP.
 */
data class ImuSample(val timestampNanos: Long, val rotationVector: FloatArray)

fun SensorManager.imuOrientationFlow(
    samplingPeriodUs: Int = 20_000,       // 50 Hz physical sampling
    maxReportLatencyUs: Int = 10_000_000, // 10 s hardware FIFO batching
): Flow<ImuSample> = callbackFlow {
    val rotationSensor = getDefaultSensor(Sensor.TYPE_GAME_ROTATION_VECTOR)
        ?: run {
            close()
            return@callbackFlow
        }

    val sensorListener = object : SensorEventListener {
        override fun onSensorChanged(event: SensorEvent) {
            // CRITICAL: SensorEvent and event.values[] are pooled & mutated by the framework!
            // Always copy event.values before emitting asynchronously!
            trySend(
                ImuSample(
                    timestampNanos = event.timestamp,
                    rotationVector = event.values.copyOf(),
                ),
            )
        }
        override fun onAccuracyChanged(sensor: Sensor?, accuracy: Int) = Unit
    }

    val registered = registerListener(
        sensorListener,
        rotationSensor,
        samplingPeriodUs,
        maxReportLatencyUs,
    )
    if (!registered) {
        close()
        return@callbackFlow
    }

    awaitClose {
        unregisterListener(sensorListener)
    }
}
```

#### 🔍 Step-by-Step Dry-Run APDU Wire Trace (`13.56 MHz` Door Access Tap)

| Step | Elapsed Tap Time | Wire Direction & Hex Payload | Service State (`currentTapNonce`) | Verdict / Security Guarantee |
|---:|---:|---|---|---|
| **0** | `0 ms` | Phone enters door reader RF field (unlocked screen) | `null` | `requireDeviceUnlock="true"` causes `NfcService` to reject taps while phone is locked in a pocket! |
| **1** | `8 ms` | Reader -> Phone: `00 A4 04 00 07 F0 39 41 48 14 81 00` | Generates `8`-byte nonce `A1..F8` | Matches `<aid-filter>`; replies `A1..F8 90 00` in `< 1 ms`. |
| **2** | `16 ms` | Reader -> Phone: `80 CA 00 00 10 <16B readerChallenge>` | `A1..F8` snapshotted; returns `null` | Main Thread returns immediately (`0` UI jank); Keystore ECDSA job starts on background pool. |
| **3** | `34 ms` | Phone -> Reader (`sendResponseApdu`): `<70B DER ECDSA Sig> 90 00` | Still `A1..F8` | Door verifies signature over `(A1..F8 \|\| readerChallenge)` offline — **total tap time `34 ms` (`< 200 ms` budget)**! |
| **4** | `190 ms` | User pulls phone away (`onDeactivated(LINK_LOSS)`) | Zeroed (`00..00`) & set to `null` | Replay of `80 CA` without a fresh `SELECT AID` now fails immediately with `69 85` (`SW_CONDITIONS_NOT_SATISFIED`)! |

### 6 · ⚠️ Caveats & gotchas
- **`SensorEvent.values` array pooling bug:** Just like `MotionEvent`, Android's `SensorManager` reuses the same `SensorEvent` object and mutates its `float[] values` array in place across deliveries! Emitting `event.values` directly into a coroutine `Flow` without `.copyOf()` causes downstream collectors to read overwritten future coordinates.
- **`HIGH_SAMPLING_RATE_SENSORS` on Android 12+ (`API 31+`):** Requesting `samplingPeriodUs < 5_000` (`> 200 Hz` IMU rate, sometimes abused for acoustic side-channel attacks) throws a `SecurityException` on `targetSdk >= 31` unless `<uses-permission android:name="android.permission.HIGH_SAMPLING_RATE_SENSORS" />` is declared in `AndroidManifest.xml` (an install-time normal permission).
- **Never depend on network connectivity — or slow StrongBox signing — during an NFC HCE tap:** Subway turnstiles, underground parking gates, and hotel elevators frequently have zero cellular reception, and even a fast `150 ms` TLS handshake blows half the `~200 ms` physical tap window. Likewise, prefer **TEE-backed Android Keystore keys (`~5–25 ms` ECDSA sign)** over discrete **StrongBox (`50–300 ms` over slow SPI/I²C buses)** so hardware-isolated offline signing completes with ample RF margin!
- **`TYPE_GAME_ROTATION_VECTOR` vs `TYPE_ROTATION_VECTOR`:** `TYPE_ROTATION_VECTOR` fuses accelerometer + gyroscope + **magnetometer** (true magnetic North, which jumps wildly near steel elevator doors, car dashboards, or MagSafe magnets!). For AR viewports, tilt controls, and relative 3D UI parallax, always prefer **`TYPE_GAME_ROTATION_VECTOR`** (accelerometer + gyroscope only — smooth and immune to magnetic interference).

### 7 · 🧠 Misconceptions

| Common belief | What is actually true |
|---|---|
| *"Host Card Emulation (`HCE`) stores my keys inside a hardware NFC Secure Element (`eSE`)."* | No — **HCE routes APDUs directly to your Android app on the host CPU** (that is literally what *Host* Card Emulation means!). To keep private keys hardware-isolated while meeting `< 200 ms` transit/access tap budgets, generate signing keys in **TEE-backed Android Keystore (`~5–25 ms` sign)** rather than StrongBox (`50–300 ms`). |
| *"`SensorManager.flush()` discards buffered sensor events."* | Opposite! `flush(listener)` **delivers** all currently queued events in the hardware FIFO immediately (followed by `onFlushCompleted`), discarding nothing — essential right before saving a workout summary! |
| *"Checking `packageManager.hasSystemFeature(FEATURE_NFC)` guarantees HCE works."* | A few devices support NFC reader mode without HCE; always verify **`FEATURE_NFC_HOST_CARD_EMULATION`** specifically before enrolling a virtual tap card! |

### 8 · ✅❌ Pros & cons

| Mechanism | ✅ Pros | ❌ Trade-offs / Limits |
|---|---|---|
| **Foreground `NfcAdapter.enableReaderMode`** | Zero Activity re-launch flicker, background-thread tag callback, customizable polling tech flags | Active only while the hosting resumed `Activity` stays in the foreground |
| **Host Card Emulation (`HostApduService`)** | Works with screen UI closed, no carrier/SIM gatekeeping, standard ISO-7816 terminal compatibility | Requires unlocked screen (`requireDeviceUnlock="true"` recommended); cannot emulate legacy non-ISO-DEP MIFARE Classic cards |
| **Hardware FIFO Sensor Batching (`maxReportLatencyUs > 0`)** | Huge standby battery savings while retaining exact nanosecond hardware sample timestamps | `sensor.fifoMaxEventCount` is finite (`0` on rare sensors without hardware FIFO — check `fifoMaxEventCount > 0`) |

### 9 · 🎯 When to use / avoid
- **✅ Use `enableReaderMode` when:** your user is actively on a "Tap card / Scan NFC sticker / Pair speaker" screen.
- **✅ Use `HostApduService` (`HCE`) when:** building closed-loop transit passes, campus/office badges, hotel keys, EV charger tap cards, or loyalty passes backed by offline Keystore challenge-response.
- **🚫 Avoid raw `SensorManager` accelerometer math for step counting or sleep/driving detection:** use hardware **`TYPE_STEP_COUNTER`** or Play Services **Activity Recognition Transition API** / **Health Connect**, which run on ultra-low-power vendor DSP models at a fraction of custom Kotlin loop battery cost.

### 10 · 🔍 How to observe it
- **Inspect HCE AID routing table & NFC controller state:** Run `adb shell dumpsys nfc` — inspect the **AID Routing Table** section to confirm `F0394148148100` is registered to your `AccessBadgeApduService`, check available routing table bytes, and verify default payment vs `"other"` category resolution!
- **Inspect active sensor listeners, sampling rates, and hardware FIFO depth:** Run `adb shell dumpsys sensorservice` — it lists every sensor's `fifoMaxEventCount`, `fifoReservedEventCount`, and **every currently active app listener** along with its exact `samplingPeriodUs` and `maxReportLatencyUs` (making leaked listeners immediately obvious!).

### 11 · 📚 References
- [Host-based Card Emulation (HCE) Overview](https://developer.android.com/develop/connectivity/nfc/hce) — official AID routing rules, `HostApduService` threading contract, and security guidance.
- [Advanced NFC & `enableReaderMode`](https://developer.android.com/develop/connectivity/nfc/advanced-nfc) — foreground tag polling and tech-specific I/O.
- [Sensors Overview & Hardware FIFO Batching](https://developer.android.com/develop/sensors-and-location/sensors/sensors_overview) and [`SensorManager.registerListener` Reference](https://developer.android.com/reference/android/hardware/SensorManager#registerListener(android.hardware.SensorEventListener,%20android.hardware.Sensor,%20int,%20int)) — official `maxReportLatencyUs` and `HIGH_SAMPLING_RATE_SENSORS` contract.
- [18 · Security & Privacy](18-security-and-privacy.md) for TEE-backed vs StrongBox Android Keystore key generation.

---

## 🧩 Design patterns in play

Hardware APIs look chaotic until you recognize that all four subsystems rely on five classic structural and behavioral patterns ([Android Design Patterns Catalogue](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md)):

```mermaid
flowchart TB
    APP["App Feature / ViewModel"] --> FAC["Facade (CameraX / ProcessCameraProvider)"]
    FAC --> POOL["Object Pool (ImageReader HardwareBuffer Ring)"]
    APP --> CMD["Command Serializer (BLE GattMutex Queue)"]
    CMD --> RADIO["Single-In-Flight BluetoothGatt"]
    APP --> FLY["Flyweight / DisplayList (drawWithCache + RenderNode)"]
    APP --> SM["State Machine (HostApduService IDLE -> SELECTED)"]
```

| Subsystem / Component | Pattern ([Catalogue](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md)) | Why it qualifies | Concrete participants & invariant enforced |
|---|---|---|---|
| **`SerializedBleGattSession` (`Mutex` + `CompletableDeferred`)** | [**Command** / Serializer](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | Reifies asynchronous GATT steps (`requestMtu`, `discoverServices`, `writeDescriptor`) into serialized units executed strictly one after another. | **Invoker:** `gattMutex` coroutine runner · **Receiver:** `BluetoothGatt` · **Invariant:** `inFlightCommands <= 1` across Binder callback boundaries. |
| **`ImageReader` / `HardwareBuffer` Ring + `SensorEvent` Reuse** | [**Object Pool**](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) ✅ canonical | Pre-allocates a small fixed ring (`3–6` `AHardwareBuffer`s) recycled via `ImageProxy.close()` instead of allocating `3–12 MB` per frame at `30–60 fps`. | **Pool:** `ImageReader` / `BufferQueue` · **Lease:** `ImageProxy` (`AutoCloseable`) · **Bug if violated:** `mPostedImage` single-frame stall (`KEEP_ONLY_LATEST`), `maxImages` pool starvation (`BLOCK_PRODUCER`), or aliased mutation (`SensorEvent.values`). |
| **`Modifier.drawWithCache` + `RenderNode` `DisplayList`** | [**Flyweight** / Memoized Cache](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) 🟡 approximate | Separates intrinsic geometry/shader state (`Path`, `RuntimeShader`, recorded `DisplayList`) from extrinsic per-frame state (`alpha`, `translationY`, `timeSeconds`). | **Shared state:** cached `SkPath` / `DisplayList` in `RenderNode` · **Extrinsic state:** `graphicsLayer` uniforms synced per VSYNC. |
| **CameraX (`ProcessCameraProvider` + `UseCase`s)** | [**Facade**](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | Presents a declarative, lifecycle-bound API (`Preview`, `ImageAnalysis`, `ImageCapture`) over `Camera2`'s `CameraDevice`, `CameraCaptureSession`, `CaptureRequest`, and OEM quirk workarounds. | **Facade:** `ProcessCameraProvider` · **Subsystem:** `camera2` + `camera-core` quirks · **Escape hatch:** `Camera2Interop`. |
| **`AccessBadgeApduService` (`IDLE -> SELECTED -> DEACTIVATED`)** | [**State**](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | Legal APDU commands depend strictly on prior protocol state (`80 CA` challenge rejected with `69 85` unless preceded by `00 A4` `SELECT AID` in the same RF session). | **Context:** `HostApduService` · **State token:** `currentTapNonce` · **Reset transition:** `onDeactivated()`. |
| **`imuOrientationFlow` (`callbackFlow` + `awaitClose`)** | [**Adapter**](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | Adapts imperative multi-callback hardware listeners (`SensorEventListener`, `BluetoothGattCallback`) into cold cancellation-safe Kotlin `Flow` streams. | **Target:** `Flow<ImuSample>` · **Adaptee:** `SensorManager.registerListener` · **Cleanup hook:** `awaitClose { unregisterListener(...) }`. |

---

## 🎤 Senior-level questions

1. **`[Mid]` Why does animating `Modifier.alpha(animatedValue)` cause recompositions on every frame while `Modifier.graphicsLayer { alpha = animatedValue }` achieves `0` recompositions?**
   **A.** `Modifier.alpha(animatedValue)` reads `State<Float>.value` inside the `@Composable` function body, subscribing the current `RecomposeScope` so Compose re-runs Composition, Layout, and Draw every `8.33 ms`. Passing a lambda to `Modifier.graphicsLayer { alpha = state.value }` defers reading `state.value` until the Draw/layer-property phase, updating only the native `RenderNode` alpha property synced to `RenderThread` while skipping Composition, Layout, and even re-recording the child's `DisplayList`.

2. **`[Mid]` Why does allocating a `Path()` inside `Canvas { }` hurt `120 Hz` scrolling/animation even though a Kotlin `Path` wrapper object is tiny?**
   **A.** The `Canvas { }` draw lambda executes on **every rendered frame (`120` times/sec)**. Beyond heap churn on the ART young generation, `androidx.compose.ui.graphics.AndroidPath` allocates a native C++ `SkPath` peer tracked by `NativeAllocationRegistry` / cleaners. Allocating and rewinding a single `Path` inside `Modifier.drawWithCache` (using `path.rewind()`, not `path.reset()`) keeps both managed and native buffer capacity stable at zero allocations per frame.

3. **`[Mid]` On Android 12+ (`API 31+`), how do you connect to a BLE fitness sensor without prompting the user for GPS Location permission — or even without `BLUETOOTH_SCAN` at all?**
   **A.** Two options: (1) Declare `<uses-permission android:name="android.permission.BLUETOOTH_SCAN" android:usesPermissionFlags="neverForLocation" />` plus `BLUETOOTH_CONNECT` (scoping legacy `ACCESS_FINE_LOCATION` to `android:maxSdkVersion="30"`), which tells Android you do not infer physical location from BLE beacons. (2) Better yet, use **`CompanionDeviceManager.associate()`** with a `BluetoothLeDeviceFilter`, where the OS runs the scan and presents a single-device system sheet — requiring **zero `BLUETOOTH_SCAN` and zero Location permission**!

4. **`[Senior]` A QA tester reports that your CameraX barcode scanner (`STRATEGY_KEEP_ONLY_LATEST`) scans barcodes fine at first, but the instant it points at a blank wall, it freezes forever and never scans another barcode until the Activity is restarted — with zero crash in Logcat. What is the bug?**
   **A.** An **`ImageProxy.close()` leak** on an early-exit branch (such as `if (barcodes.isEmpty()) return` when pointed at a blank wall). Under CameraX's default `STRATEGY_KEEP_ONLY_LATEST`, `ImageAnalysisNonBlockingAnalyzer` holds the unclosed `mPostedImage` from that **very first leaked blank-wall frame**, caches/replaces incoming frames internally in `mCachedImage`, and **never dispatches `analyze()` again**! (By contrast, under `STRATEGY_BLOCK_PRODUCER` or raw `ImageReader.acquireLatestImage()`, `3–6` leaked frames exhaust all `maxImages` `HardwareBuffer` slots and stall the producer.) Fix by wrapping synchronous analyzers in `imageProxy.use { ... }` or closing inside `.addOnCompleteListener { imageProxy.close() }` for async ML tasks.

5. **`[Senior]` Your custom C++/Kotlin vision model receives `ImageFormat.YUV_420_888` frames from CameraX. On a Pixel `1080p` stream it looks crisp, but on a `720p` Qualcomm tablet the image looks diagonally slanted with green streaks, and occasionally crashes with `BufferUnderflowException`. Diagnose both bugs.**
   **A.** Both stem from ignoring `ImageProxy.PlaneProxy` strides! First, the tablet's ISP pads `720`-px rows to a `768`-byte hardware alignment (`yPlane.rowStride == 768`, so `paddingBytes = 48`): copying `width * height` contiguous bytes without skipping row padding shifts row `r` horizontally by a **cumulative `r * paddingBytes`** (`r * 48` bytes — `0` on row `0`, `48` on row `1`, `96` on row `2`, ...), slanting vertical edges into a diagonal shear; meanwhile, assuming planar chroma (`pixelStride == 1`) when the HAL outputs semi-planar interleaved `UV` (`pixelStride == 2`) corrupts colors into green/magenta streaks. Second, on the final row (`height - 1`), `yPlane.buffer` omits trailing row padding and contains only `width` bytes — reading `rowStride` bytes on the last row throws `BufferUnderflowException`.

6. **`[Senior]` In BLE, you call `gatt.setCharacteristicNotification(hrChar, true)` and immediately call `gatt.readCharacteristic(batteryChar)`. Neither heart-rate notifications nor the battery read ever fire callbacks. Why?**
   **A.** Two separate BLE protocol violations collided: (1) `setCharacteristicNotification` only enables local callback routing in Android's Bluetooth stack — it never writes `ENABLE_NOTIFICATION_VALUE` (`0x0100`) to the peripheral's `0x2902` **CCCD descriptor**, so the sensor never starts transmitting notifications. (2) Even once you add `gatt.writeDescriptor(cccd, ...)`, calling `gatt.readCharacteristic(batteryChar)` before `onDescriptorWrite` fires violates `BluetoothGatt`'s **single-in-flight operation invariant** (`mDeviceBusy == true`), causing `readCharacteristic` to silently return `false`.

7. **`[Senior]` What is the difference between `BluetoothGatt.disconnect()` and `BluetoothGatt.close()`, and how does confusing them trigger `status = 133` (`GATT_ERROR`)?**
   **A.** `disconnect()` initiates an asynchronous Link-Layer radio disconnection (`STATE_DISCONNECTED` arrives later on `onConnectionStateChange`) while keeping the `mClientIf` client registration open in `system_server` (for potential reconnects). `close()` unregisters `mClientIf` and releases all Binder/framework resources. Android caps total registered GATT client interfaces system-wide at `~32`; leaking `BluetoothGatt` instances without `close()` exhausts that table so subsequent `connectGatt()` calls fail immediately with `status = 133`.

8. **`[Senior]` How does an AGSL `RuntimeShader` (`API 33+`) differ from an OpenGL ES fragment shader, and what happens if you forget premultiplied alpha?**
   **A.** Three core differences: (1) AGSL `fragCoord` is in **top-left canvas pixel coordinates** (`0..width`, `0..height`), whereas OpenGL `gl_FragCoord` starts at the **bottom-left**. (2) AGSL integrates directly into Skia's `RenderNode` pipeline via `uniform shader content; content.eval(xy)` without setting up an `EGLContext`, vertex buffers, or `GLSurfaceView`. (3) AGSL expects **premultiplied alpha** (`half4(rgb * a, a)`): returning unpremultiplied `half4(1.0, 1.0, 1.0, 0.1)` causes additive/over-bright halo artifacts when Skia composites the layer over dark backgrounds.

9. **`[Staff]` You are designing an NFC Host Card Emulation (`HostApduService`) office badge that must work in underground parking garages and pass a security audit. Walk through the threading, latency, and cryptographic architecture.**
   **A.** (1) **Offline protocol & TEE Keystore latency:** Never make HTTP calls during a `~200 ms` physical tap; provision short-lived device certificates ahead of time and run an offline ISO-7816 challenge-response (`SELECT AID` returns badge cert ID + fresh phone nonce; terminal sends `SIGN_CHALLENGE` with terminal nonce; phone signs `phoneNonce || terminalNonce` using an ECDSA key in **TEE-backed Android Keystore (`~5–25 ms`)** rather than discrete StrongBox (`50–300 ms`), keeping total tap time well inside `< 200 ms`). (2) **Non-blocking Main Thread & session fencing:** `processCommandApdu()` runs on the Main Thread — return `null` immediately, sign on a background coroutine (re-throwing `CancellationException`), and guard `sendResponseApdu()` with a monotonic `tapGeneration` counter incremented on `SELECT AID` and `onDeactivated()` so an aborted tap never replies into a dead or subsequent session. (3) **Anti-skimming & anti-replay:** Set `android:requireDeviceUnlock="true"` in `apduservice.xml`, declare `category="other"` so Google Wallet does not preempt routing, and zero out `phoneNonce` inside `onDeactivated()`.

10. **`[Staff]` Perfetto shows your Compose screen's Main Thread takes only `1.1 ms` per frame at `120 Hz`, yet Play Vitals reports high jank and `dumpsys meminfo` shows `Graphics: 420 MB`. Your screen uses `RenderEffect` frosted-glass AGSL shaders on every card inside a `LazyColumn`. Explain the root cause and fix.**
    **A.** Main-thread recording is cheap because `RenderEffect` simply attaches a shader pointer to each card's `RenderNode`. The bottleneck moved to **`RenderThread` and GPU VRAM/fill-rate**: every card with a `RenderEffect` forces an offscreen FBO texture allocation (`cardWidth × cardHeight × 4..8` bytes) plus multi-tap texture sampling per pixel on the GPU. Twenty visible/prefetched cards easily consume `150–400 MB` of `Graphics` buffers and stall GPU fence waits past `8.33 ms`. Fix by applying a single shared backdrop shader container rather than per-row `RenderEffect` layers, disabling heavy shaders during fast fling velocity, or baking static blur/tint gradients into `drawWithCache` brushes.

11. **`[Staff]` Why does `SensorManager.registerListener` take both `samplingPeriodUs` and `maxReportLatencyUs`, and why is `SensorEvent.timestamp` still accurate when events arrive `10` seconds late?**
    **A.** `samplingPeriodUs` sets the physical MEMS ADC rate on the low-power Sensor Hub DSP, while `maxReportLatencyUs` allows the DSP to store samples inside its on-chip SRAM **hardware FIFO** (`Sensor.getFifoMaxEventCount()`) without waking the main Application Processor on every sample. Each sample's `event.timestamp` (`SystemClock.elapsedRealtimeNanos()` clock domain) is latched in hardware at the instant of physical measurement, so downstream signal-processing filters (`dt = (t_i - t_{i-1}) * 1e-9f`) remain mathematically exact even when `500` samples arrive in one burst `10` seconds later.

12. **`[Staff]` Why does `PreviewView` offer both `ImplementationMode.PERFORMANCE` (`SurfaceView`) and `COMPATIBLE` (`TextureView`), and how does that choice interact with Compose clipping, animations, and battery?**
    **A.** `PERFORMANCE` (`SurfaceView`) punches a transparent hole in the app window and routes camera `HardwareBuffer`s directly to **SurfaceFlinger / Hardware Composer (`HWC`)** as an independent hardware overlay plane — bypassing app GPU composition for the lowest latency and `15–25%` lower display pipeline power. `COMPATIBLE` (`TextureView` / `CameraXViewfinder` embedded mode) imports each camera buffer as a `GL_TEXTURE_EXTERNAL_OES` / Vulkan image inside your Compose `RenderNode` tree — paying one extra GPU sampling pass, in exchange for exact frame-synchronized Compose animations, rounded-corner clipping on older API levels, and even live AGSL `RenderEffect` shaders over the camera feed.

---

## ✅ Best practices checklist

- 🔴 **Always close every CameraX `ImageProxy` via `imageProxy.use { ... }`** (or inside `.addOnCompleteListener { imageProxy.close() }` for async ML Kit tasks) — one unclosed branch freezes `ImageAnalysis` permanently.
- 🔴 **Never assume `YUV_420_888` plane length equals `width * height`**; iterate rows with `plane.rowStride`, step columns with `plane.pixelStride`, and read only `width` bytes on the final row to prevent `BufferUnderflowException`.
- 🔴 **Serialize all `BluetoothGatt` client operations** (`requestMtu`, `discoverServices`, `read/writeCharacteristic`, `read/writeDescriptor`) through a single per-connection `Mutex` / `Channel` queue with timeouts.
- 🔴 **Always call `BluetoothGatt.close()` in a `finally` block** after `disconnect()` completes (or times out) so you never leak Android's `~32` system-wide GATT client interface slots (`status = 133`).
- 🔴 **Copy pooled framework arrays immediately** inside `BluetoothGattCallback.onCharacteristicChanged` (pre-API 33) and `SensorEventListener.onSensorChanged` (`event.values.copyOf()`) before emitting to coroutines/Flows.
- 🔴 **Never perform network calls or blocking disk I/O directly inside `HostApduService.processCommandApdu()`**; return `null` and deliver async Keystore-signed responses via `sendResponseApdu()` within the `~200 ms` tap window.
- 🔴 **Set `android:requireDeviceUnlock="true"`** in `apduservice.xml` and store HCE signing keys in **TEE-backed Android Keystore (`~5–25 ms`)** (avoiding slow `50–300 ms` StrongBox for sub-`200 ms` taps), fencing `sendResponseApdu()` with a `tapGeneration` counter and wiping nonces in `onDeactivated()`.
- 🟠 **Cache `Path`, `Paint`, `Brush`, `Shader`, and `TextLayoutResult` inside `Modifier.drawWithCache`** (calling `path.rewind()`, never `path.reset()`) so `120 Hz` animations allocate zero objects per frame.
- 🟠 **Use the lambda form `Modifier.graphicsLayer { ... }`** whenever animating `alpha`, `scale`, `rotation`, `translation`, or `renderEffect` so Compose skips Recomposition, Layout, and child re-drawing.
- 🟠 **Gate AGSL `RuntimeShader` & `RenderEffect` behind `Build.VERSION.SDK_INT >= 33`**, isolate the `@RequiresApi(33)` class reference for clean ART verification, and provide a lightweight `drawWithCache` fallback for `API <= 32`.
- 🟠 **Prefer `CompanionDeviceManager`** for single-accessory BLE pairing (zero scan/location permissions!), or add `android:usesPermissionFlags="neverForLocation"` to `BLUETOOTH_SCAN` on Android 12+.
- 🟠 **Pass `BluetoothDevice.TRANSPORT_LE`** to `connectGatt()` and stop active `BluetoothLeScanner` scans *before* connecting to avoid dual-mode routing bugs and `2.4 GHz` radio contention (`status = 133`).
- 🟠 **Remember that `setCharacteristicNotification(char, true)` is local-only** — always follow it with a serialized write to the `0x2902` CCCD descriptor (checking `PROPERTY_NOTIFY` before `PROPERTY_INDICATE`).
- 🟠 **Request `requestMtu(517)` right after `STATE_CONNECTED`** (note Android 14+ / `API 34+` auto-initiates `MTU = 517`), then chunk payloads strictly by **`negotiatedMtu - 3`** returned in `onMtuChanged` rather than assuming `517` was accepted.
- 🟠 **Pass `imageProxy.imageInfo.rotationDegrees` as metadata** to ML Kit / LiteRT / OpenGL shaders rather than allocating and rotating multi-megabyte `Bitmap`s on the CPU every frame.
- 🟠 **Use `NfcAdapter.enableReaderMode()`** whenever an in-app tag-scanning screen is visible in the foreground to avoid Activity re-launch flicker and keep NDEF reads off the Main Thread.
- 🟠 **Pass `maxReportLatencyUs > 0`** to `SensorManager.registerListener()` whenever motion data is logged rather than rendered live, and unregister strictly in `ON_STOP` / `awaitClose`.
- 🟢 **Use `TYPE_GAME_ROTATION_VECTOR`** instead of `TYPE_ROTATION_VECTOR` for tilt/AR UI whenever true magnetic North is unnecessary, avoiding indoor magnetic distortion spikes.
- 🟢 **Verify BLE bugs with Bluetooth HCI Snoop Logs in Wireshark (`btatt`)**, camera streams with `adb shell dumpsys media.camera`, NFC AID tables with `dumpsys nfc`, and sensor FIFOs with `dumpsys sensorservice`.
- 🟢 **Avoid attaching `RenderEffect` shaders to dozens of scrolling `LazyColumn` items simultaneously**; verify `Graphics` VRAM footprint in `adb shell dumpsys meminfo <pkg>` and GPU frame p99 in Perfetto.

---

**Previous:** [← 29 · NDK, JNI, Native C++ & 16 KB Memory Pages](29-ndk-jni-native-and-16kb-pages.md) · **Index:** [README](README.md) · **Start Over:** [00 · Introduction →](00-introduction.md)
