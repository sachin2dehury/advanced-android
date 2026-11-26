# 28 · Media Playback, ExoPlayer (Media3) & MediaPlayer

> **Playing video on Android is not "handing a URL to a `VideoView` widget."**
> Under the one-liner, media playback is a **real-time, hardware-arbitrated pipeline** racing a `16.6 ms` (`60 Hz`) or `8.3 ms` (`120 Hz`) presentation deadline across chunked HTTP sockets, ring buffers, finite silicon `MediaCodec` decoders, hardware composer display planes, and OS-wide audio/session arbitration. Every playback bug you meet in production—`MediaPlayer` throwing `IllegalStateException`, black screens on DRM streams, `DecoderInitializationException` after swiping ten Reels, or audio blasting from a phone speaker when AirPods disconnect—is a violated invariant at one specific stage of that pipeline.

**In this chapter:**
[Beginner mental model](#-beginner-mental-model--60-second-intuition) ·
[Precise definitions](#precise-definitions) ·
[MediaPlayer vs Media3 vs SoundPool](#legacy-mediaplayer-vs-jetpack-media3-exoplayer-vs-soundpool--aaudio) ·
[ExoPlayer internals & threading](#exoplayer-media3-internals--renderers-trackselector-loadcontrol--threading) ·
[Surfaces, Compose & Reels feeds](#video-surfaces-compose-integration--short-form-video-feeds-reels-architecture) ·
[MediaSessionService & AudioFocus](#background-playback-mediasessionservice-mediacontroller--audio-focus) ·
[ABR (HLS/DASH), Widevine DRM & Transformer](#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer) ·
[Design patterns](#-design-patterns-in-play) ·
[Senior questions](#-senior-level-questions) ·
[Best practices](#-best-practices-checklist)

---

## 🌱 Beginner Mental Model & 60-Second Intuition

> 🌍 **Real-world analogy — The Cinema Projection Booth:** Imagine running a multiplex movie theatre instead of writing Android code:
> - **Container (`.mp4`, `.mkv`, `.webm`)** is the **sealed shipping crate** arriving on the loading dock. The label `.mp4` only tells you the shape of the crate—not what kind of film reel is packed inside.
> - **Extractor / Demuxer** is the **mailroom clerk** who pries open the crate and separates the **compressed video reel** (`H.264` / `HEVC` / `AV1`), the **compressed audio reel** (`AAC` / `Opus`), and the **subtitle script** (`WebVTT`) onto separate conveyor belts.
> - **Codec & `MediaCodec`** is the **dedicated silicon film projector (`ASIC`)** bolted to the booth floor. Raw uncompressed `1080p` video at `60 fps` weighs `~186.6 MB/s` (`1920 × 1080 × 1.5 bytes × 60`), which would melt the JVM heap and battery in seconds. The silicon projector decompresses tiny compressed frames right on the chip—**and the entire phone only owns 4 to 16 physical projectors shared across all apps**.
> - **`SurfaceView`** is a **cutout window punched straight through your app's UI wall** so the silicon projector shines light directly onto the screen hardware (`SurfaceFlinger` overlay), bypassing your app's GPU paint crew (`RenderThread`) completely.
> - **`AudioFocus` & `MediaSession`** are the **building intercom arbitrator and lobby remote control**: if the fire alarm (`incoming phone call`) rings, your booth pauses automatically; if the lobby attendant announces a floor number (`Google Maps turn-by-turn`), your booth ducks the volume to `20%` and restores it afterward.

Use this 6-row compass to jump straight to what you are building or debugging:

| What you are building / debugging | Where to jump | The one rule to remember |
|---|---|---|
| **Short UI clicks, coin pickups, or shutter sounds (`< 1 s`)** | [MediaPlayer vs Media3 vs SoundPool](#legacy-mediaplayer-vs-jetpack-media3-exoplayer-vs-soundpool--aaudio) | Pre-decode PCM into **`SoundPool`** (`< 20 ms` latency); `ExoPlayer` and `MediaPlayer` are too heavy for rapid fire-and-forget SFX. |
| **`IllegalStateException: Player is accessed on the wrong thread` or buffering stalls** | [ExoPlayer internals & threading](#exoplayer-media3-internals--renderers-trackselector-loadcontrol--threading) | Call **every** `ExoPlayer` method on the **Main Looper**; `ExoPlayer` already offloads all network, demux, and codec work to its internal `PlaybackThread`. |
| **Compose video player, black flash on start, or TikTok/Reels `VerticalPager` crashes** | [Surfaces, Compose & Reels feeds](#video-surfaces-compose-integration--short-form-video-feeds-reels-architecture) | Use **`SurfaceView`** (`PlayerSurface`) + **one shared `ExoPlayer`** + **`SimpleCache`** disk prefetching; never instantiate one `ExoPlayer` per feed item. |
| **Music/podcast background playback, Lock Screen controls, or Bluetooth earpieces** | [MediaSessionService & AudioFocus](#background-playback-mediasessionservice-mediacontroller--audio-focus) | Host `ExoPlayer` inside **`MediaSessionService`**, bind UI via **`MediaController`**, and enable automatic `AudioFocus` + `AudioBecomingNoisy`. |
| **HLS/DASH quality switching, cellular data caps, or Netflix-grade Widevine DRM** | [ABR (HLS/DASH), Widevine DRM & Transformer](#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer) | Widevine **`L1`** requires hardware TEE + secure `MediaCodec` + **`SurfaceView`**; **`TextureView`** cannot read protected buffers and renders black. |
| **Trimming, resizing, or converting 4K HDR camera clips to 1080p MP4 before upload** | [ABR (HLS/DASH), Widevine DRM & Transformer](#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer) | Use **`androidx.media3:media3-transformer`** hardware `MediaCodec` pipelines instead of bundling a 25 MB GPL FFmpeg `.so` binary. |

```mermaid
flowchart LR
    NET["1. Network / Disk (DataSource)"] --> EXT["2. Extractor (Demux Container)"]
    EXT --> BUF["3. SampleQueue & LoadControl"]
    BUF --> VDEC["4a. Video MediaCodec (Silicon ASIC)"]
    BUF --> ADEC["4b. Audio MediaCodec (PCM)"]
    VDEC --> SURF["5a. SurfaceView -> Hardware Composer"]
    ADEC --> ATRK["5b. AudioTrack -> AudioFlinger Master Clock"]
    ATRK -. "Lip-Sync Clock" .-> VDEC
```

---

## Precise definitions

Media engineering vocabulary gets used interchangeably in casual conversation, and that confusion directly causes production bugs ("why won't Android play my `.mp4`?" when the container holds an unsupported `AV1 10-bit` profile). Pin down each layer before reading code:

| Term | Plain-English meaning (for beginners) | Senior distinction & why it matters in production |
|---|---|---|
| **Container (`MP4`, `WebM`, `MKV`, `MPEG-TS`)** | The **file wrapper / shipping box** that bundles video tracks, multiple audio language tracks, subtitles, and a timing index (`moov` atom in MP4) into one file. | **"Android supports MP4" is meaningless without naming the codecs inside.** In progressive `.mp4`, if the encoder wrote the `moov` index atom at the *end* of a 1 GB file instead of the front (`-movflags +faststart`), playback stalls or fires extra HTTP `Range` requests before frame 1 can decode. |
| **Codec (`H.264/AVC`, `H.265/HEVC`, `VP9`, `AV1`, `AAC`, `Opus`)** | The **mathematical compression algorithm** (coder + decoder) that shrinks `186 MB/s` of raw pixels down to `3 Mbps` by removing spatial and temporal redundancy. | `H.264` + `AAC` is universally hardware-decoded across every modern Android device. `HEVC` and `AV1` save `~30–50%` bandwidth at equal visual quality, but older or budget SoCs may lack hardware decoders and fall back to battery-draining software decode unless `TrackSelector` checks `MediaCodecList`. |
| **Extractor / Demuxer** | The parser (`Mp4Extractor`, `MatroskaExtractor`, `TsExtractor`) that reads the container bytes and splits interleaved audio/video chunks into separate timestamped sample streams. | Runs off the UI thread. Media3 ships its own deterministic Kotlin/Java extractors inside your APK rather than relying on the OS's `MediaExtractor` (which suffered from OEM-specific parsing bugs on malformed streams). |
| **Keyframe (`IDR` / `I-frame`) vs `P-frame` & `B-frame`** | An **I-frame** is a complete standalone photograph; **P-frames** store only *forward diffs* ("move those car pixels 4 px right"), and **B-frames** reference both *past and future* frames. | **You can only start decoding cleanly at an `IDR` keyframe.** If keyframes are spaced `10 s` apart (`GOP = 300` frames at `30 fps`), exact seeking to `00:08` forces the decoder to silently decode `240` prior frames from `00:00` before showing a single pixel! Quality switches in HLS/DASH also align strictly to `IDR` segment boundaries. |
| **Presentation Timestamp (`PTS`)** | The exact **microsecond target timestamp** stamped onto every decoded video frame and audio buffer telling the player *when* that sample must appear on screen or hit the speaker. | Distinct from Decode Timestamp (`DTS`) when `B-frames` decode out of order. `ExoPlayer` locks each video frame's `PTS` to the hardware `AudioTrack` master clock—holding early frames until their target VSYNC or dropping frames that arrive `> 30 ms` late so lips never drift from speech. |
| **`MediaCodec` (Hardware ASIC vs Software)** | Android's low-level asynchronous byte-buffer/surface bridge to the device's audio and video encoders/decoders (`Codec 2.0` / legacy `OMX`). | Codec names starting with `c2.android.*` or `OMX.google.*` are **CPU software codecs**; vendor prefixes (`c2.qti.*`, `c2.exynos.*`, `c2.mtk.*`) run on **dedicated silicon video blocks**. Hardware instances are a scarce global OS resource (`~4–16` total across the phone). |
| **`Surface`, `SurfaceView`, `TextureView` & Hardware Composer (`HWC`)** | A `Surface` is the producer end of a graphics **`BufferQueue`**. `SurfaceView` hands buffers to **`SurfaceFlinger`'s Hardware Composer (`HWC`)**—dedicated display silicon that composites layers directly onto the screen—whereas `TextureView` draws video as an OpenGL/Vulkan texture inside your UI tree. | `SurfaceView` + `HWC` uses **zero app GPU shaders**, supports HDR10/Dolby Vision, and is **required for Widevine L1 DRM**. `TextureView` copies every frame through GPU memory, costs extra battery and 1–2 frames latency, and renders a black screen on L1 protected content. |
| **Adaptive Bitrate (`ABR`: `HLS .m3u8` vs `DASH .mpd`)** | Instead of one giant video file, the server slices video into `2–6 s` keyframe-aligned segments at 5–8 bitrates (`240p` to `4K`) plus a text manifest listing their URLs. | **`HLS` (`HTTP Live Streaming`)** uses UTF-8 `.m3u8` playlists (Apple ecosystem standard, widely supported everywhere); **`MPEG-DASH`** uses XML `.mpd` manifests (codec-agnostic, standard for Widevine Android streaming at YouTube/Netflix). Both support fragmented MP4 (`fMP4` / `CMAF`) segments. |
| **`LoadControl` Buffer Watermarks** | The thermostat inside `ExoPlayer` deciding when to fetch more bytes from the network and when enough seconds are buffered to start or resume playback. | Controlled by four thresholds: `minBufferMs` (`50 s` default), `maxBufferMs` (`50 s`), `bufferForPlaybackMs` (`2.5 s` for fast start), and `bufferForPlaybackAfterRebufferMs` (`5.0 s` hysteresis so shaky networks don't rapid-cycle play/pause every 200 ms). |
| **`AudioFocus` & Becoming Noisy** | OS protocols coordinating who gets to emit sound (`AudioFocus`) and notifying apps when headphones unplug (`ACTION_AUDIO_BECOMING_NOISY`). | `AudioFocus` has **three distinct losses**: Permanent (`LOSS` -> stop/pause permanently), Transient (`LOSS_TRANSIENT` -> pause during call, auto-resume after), and Duckable (`LOSS_TRANSIENT_CAN_DUCK` -> lower music volume, or **pause speech/podcasts** so words aren't talked over). |
| **`MediaSession`, `MediaController` & Foreground Service (`FGS`)** | `MediaSession` wraps your `Player` inside a **Foreground Service (`FGS`)**—an OS-prioritized background service paired with a persistent system media notification—while `MediaController` talks to it over Binder IPC. | Promoting `MediaSessionService` to a `mediaPlayback` `FGS` prevents Android's Cached-App Freezer from killing background audio; Android 13+ Quick Settings, Wear OS, Android Auto, and Bluetooth (`AVRCP`) are all external `MediaController` clients talking to that single `MediaSession`. |
| **Widevine DRM (`L1` vs `L3`, `TEE` vs `REE`)** | Google's Digital Rights Management system separating the SoC's **Trusted Execution Environment (`TEE`)**—hardware-isolated secure silicon like ARM TrustZone—from the **Rich Execution Environment (`REE`)**, the normal OS world running the Linux kernel and your Android app. | **`L1`** decrypts and decodes strictly inside the hardware **`TEE`** into protected memory that **`REE`** code can never read (`1080p` / `4K HDR` allowed). **`L3`** decrypts in software inside `REE` on devices without valid `TEE` keys or with unlocked bootloaders—studios restrict `L3` streams to **`480p SD`**. |

> 🧠 **Reframe:** Once you see video playback as **compressed packets -> demuxed ring buffers -> scarce hardware `MediaCodec` silicon -> `SurfaceFlinger` display plane**, every Media3 class (`DataSource`, `Extractor`, `LoadControl`, `TrackSelector`, `Renderer`, `PlayerSurface`) maps 1-to-1 onto a physical stage of the hardware pipeline.

---

## Legacy MediaPlayer vs Jetpack Media3 (ExoPlayer) vs SoundPool & AAudio

🟢 **Canonical rule:** Use **Jetpack Media3 (`ExoPlayer`)** for virtually all streaming, local video, and long-form audio; use **`SoundPool`** for `< 1 s` pre-loaded UI/game sound effects; treat `android.media.MediaPlayer` and `VideoView` as legacy platform wrappers only suitable for trivial bundled assets when APK size cannot spare ~1 MB.

### 1 · In one line
`android.media.MediaPlayer` is a rigid, stateful JNI proxy over the OS's out-of-process `mediaserver` (`NuPlayer`), whereas **Jetpack Media3 (`ExoPlayer`)** ships a modular, customizable playback engine **inside your APK** behind a unified `Player` interface—and **`SoundPool`** bypasses streaming entirely by keeping tiny pre-decoded PCM buffers ready in RAM for `< 20 ms` instant triggers.

> 🌍 **Real-world analogy:** Using `MediaPlayer` is like mailing cassette tapes to a government-run radio tower (`mediaserver`): every phone manufacturer wired their tower slightly differently, you cannot inspect the gears inside, if you press "Play" half a millisecond before the operator finishes threading the tape (`Prepared`) the booth silently faults into `Error (-38, 0)` and fakes "Track Complete," and if you touch the intercom after hanging up (`release()`) it crashes with `IllegalStateException`. **Media3 `ExoPlayer`** puts a modern, upgradeable studio mixing desk directly inside your own building (`APK`), while **`SoundPool`** is a drum pad with 10 tiny sound samples already loaded onto silicon buttons for zero-delay taps.

### 2 · The problem it solves
Before ExoPlayer and Jetpack Media3, Android multimedia suffered from four painful production failure modes:

| Legacy approach | What it actually cost you in production |
|---|---|
| **`MediaPlayer` strict hidden state machine (`Error (-38, 0)` vs `IllegalStateException`)** | Two distinct failure traps in `android_media_MediaPlayer.cpp`: **(1)** Calling `start()`, `seekTo()`, `pause()`, or `getDuration()` in the wrong state (e.g., `Initialized` or while `prepareAsync()` is still in `Preparing`) silently flips `MediaPlayer` into the **`Error` state (`error (-38, 0)`)**, invokes `OnErrorListener`, and—if no `OnErrorListener` is set or it returns `false`—**spuriously fires `OnCompletionListener`**! **(2)** Calling `setDataSource()` outside `Idle`, calling `prepare()`/`prepareAsync()` in an invalid state (twice or after `start()`), or **calling any method after `release()`** (the #1 lifecycle crash!) throws a synchronous **`IllegalStateException`**. |
| **`MediaPlayer.prepare()` on the Main Thread** | `prepare()` blocks synchronously across Binder IPC and performs file/socket I/O plus container header parsing. On slow flash storage or HTTP streams, it freezes the UI thread past `5 s` and triggers an input-dispatch **ANR**. |
| **OS-coupled fragmentation (`NuPlayer` / Stagefright)** | Because `MediaPlayer` lives inside the phone's firmware (`libmediaplayerservice`), an HLS playlist or redirect bug on an Android 12 OEM build stays broken forever on that device—your app update cannot patch the OS framework. |
| **Using `MediaPlayer` / `ExoPlayer` for rapid UI sound effects** | Creating or seeking a streaming pipeline every time a user taps a keypad or collects a game coin incurs `60–150 ms` of demux/pipeline latency and drops rapid overlapping hits. |

### 3 · Why it was designed this way
- **The forcing constraint:** Media workloads span **three incompatible physics regimes**:
  1. **Streaming & Long Media (`> 5 s` up to multi-hour `4K` movies)**: Uncompressed PCM/YUV is gigabytes in size, so the engine *must* stream compressed packets incrementally, adapt bitrates (`HLS`/`DASH`), cache encrypted segments, and evolve independent of Android OS updates -> **Jetpack Media3 (`ExoPlayer`)**.
  2. **Ultra-Short Polyphonic SFX (`< 1 s`, e.g., camera shutter, Duolingo chime, game laser)**: A `500 ms` `48 kHz` stereo 16-bit sound is only `48,000 × 2 × 2 × 0.5 = 96 KB` of raw PCM! Keeping `96 KB` uncompressed in shared memory (`ashmem`) eliminates all runtime decoding latency -> **`SoundPool`**.
  3. **Real-Time Synthesis / VoIP / DAW (`< 10 ms` round-trip)**: Audio bytes do not exist in a file at all; your code computes waveforms sample-by-sample right before the DAC plays them -> **`AAudio` / C++ `Oboe`** (exclusive MMAP burst buffer).
- **The invariant:** **Never pay runtime demuxing/decoding latency for short repeated sounds (`SoundPool`), never load multi-minute tracks into raw PCM RAM (`ExoPlayer`), and never invoke a `MediaPlayer` transport verb outside its legal state Set.**
- **Why Jetpack Media3 unified the `Player` interface:** Historically, `ExoPlayer` (playback), `MediaSessionCompat` (background controls), and `MediaPlayer` had three completely incompatible APIs. Media3 introduced **`androidx.media3.common.Player`** so your UI talks to one identical contract whether pixels/audio come from an in-process `ExoPlayer`, an out-of-process `MediaController`, or a living-room `CastPlayer` (Chromecast).

### 4 · 🏗️ How it works internally
Under the hood, `android.media.MediaPlayer` (`frameworks/base/media/java/android/media/MediaPlayer.java`) holds almost zero playback logic in your app process. It loads `libmedia_jni.so`, acquires a Binder proxy to `IMediaPlayerService` running inside the system `mediaserver` process, and instantiates **`NuPlayerDriver`** (`frameworks/av/media/libmediaplayerservice/nuplayer/`). Every `prepareAsync()`, `seekTo()`, and `OnPreparedListener` crosses process boundaries via Binder transactions.

Because `MediaPlayer`'s Java wrapper mirrors C++ state transitions asynchronously, a race between user taps and Binder callbacks easily trips illegal edges in its strict state machine:

```mermaid
flowchart TD
    IDLE["Idle (new / reset)"] --> INIT["Initialized (setDataSource)"]
    INIT --> PREP_ING["Preparing (prepareAsync)"]
    INIT --> PREP_ED["Prepared (sync prepare - UI BLOCKING)"]
    PREP_ING --> PREP_ED
    PREP_ED --> STARTED["Started (start)"]
    STARTED --> PAUSED["Paused (pause)"]
    PAUSED --> STARTED
    STARTED --> DONE["PlaybackCompleted"]
    DONE --> STARTED
    DONE --> STOPPED
    STARTED --> STOPPED["Stopped (stop)"]
    PAUSED --> STOPPED
    STOPPED --> PREP_ING
    PREP_ING -. "early start / seekTo" .-> ERR["Error (-38, 0) -> OnErrorListener"]
    ERR -->|"reset()"| IDLE
    STOPPED --> END_STATE["End (release - post-use throws ISE)"]
```

Notice the three sharp traps in the diagram above:
1. Calling `start()`, `seekTo()`, `pause()`, or `getDuration()` prematurely in `Initialized` or `Preparing` (or calling `start()` directly from `Stopped` instead of `prepareAsync() -> Prepared`) drives `android_media_MediaPlayer.cpp` into **`Error (-38, 0)`**—and if no `OnErrorListener` returns `true`, `MediaPlayer` **spuriously fires `OnCompletionListener`**, tricking UI state machines into advancing to the next track!
2. Calling `setDataSource()` outside `Idle`, calling `prepare()`/`prepareAsync()` twice (or after `start()`), or **invoking any method on a `release()`d instance (`End` state)** throws a synchronous **`IllegalStateException`**.
3. Forgetting `release()` (`End`) leaks both the Java JNI global reference and the out-of-process `NuPlayer` client + hardware decoder inside `mediaserver`.

By contrast, **Jetpack Media3 (`ExoPlayer`)** models playback orthogonally using **two independent axes** instead of a fragile 9-node tangle:
- **`playbackState` (`Int`)**: `STATE_IDLE (1)`, `STATE_BUFFERING (2)`, `STATE_READY (3)`, `STATE_ENDED (4)`.
- **`playWhenReady` (`Boolean`)**: Expresses user *intent* ("play as soon as buffered" vs "stay paused"). Calling `player.play()` (`playWhenReady = true`) or `player.seekTo(30_000L)` while still in `STATE_IDLE` or `STATE_BUFFERING` **never enters an error state or throws `IllegalStateException`**—`ExoPlayer` simply records the desired position/intent and begins rendering the instant buffers reach `STATE_READY`!

### 5 · 💻 Example (`🔴 Buggy` vs `🟢 Production-Safe`) + 🔍 Dry-Run Trace

```kotlin
// fragment
// 🔴 BUGGY: Classic MediaPlayer Error(-38, 0) + post-release IllegalStateException + native leak
class BuggySoundAndVideoHelper(private val context: Context) {
    private var mediaPlayer: MediaPlayer? = null

    fun playRemoteGreeting(streamUrl: String) {
        mediaPlayer = MediaPlayer().apply {
            setDataSource(streamUrl)
            // BUG 1: Synchronous prepare() on a network URL blocks Main Thread -> 5s ANR!
            // When someone "fixes" the ANR by switching to prepareAsync()...
            prepareAsync()
            // BUG 2: ...calling duration or start() while still in Preparing transitions
            // native android_media_MediaPlayer.cpp to Error (-38, 0) and—with no OnErrorListener
            // returning true—spuriously fires OnCompletionListener with zero audio played!
            val totalMs = duration
            start()
        }
        // BUG 3: Overwriting `mediaPlayer` on a second tap without release() leaks mediaserver!
    }

    fun onStopScreen() {
        mediaPlayer?.release() // Moves instance to End, but leaves non-null reference!
    }

    fun onPauseButtonClicked() {
        // BUG 4 (#1 lifecycle crash): Calling pause() on a released non-null MediaPlayer
        // (or calling prepareAsync() twice / setDataSource() outside Idle) throws synchronous
        // java.lang.IllegalStateException!
        mediaPlayer?.pause()
    }
}
```

```kotlin
// 🟢 PRODUCTION-SAFE: SoundPool (<20ms SFX), ExoPlayer (streaming), & safe MediaPlayer pattern
package com.example.media.foundations

import android.content.Context
import android.media.AudioAttributes as PlatformAudioAttributes
import android.media.MediaPlayer
import android.media.SoundPool
import androidx.annotation.RawRes
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.exoplayer.ExoPlayer

/**
 * 1. Ultra-low-latency (< 20 ms) pre-decoded PCM sound bank for UI clicks & chimes.
 * Each clip must decode to <= 1 MB PCM (~5 seconds stereo 48 kHz 16-bit max).
 */
class UiSoundEffectsBank(context: Context, @RawRes chimeResId: Int) : AutoCloseable {
    private val readySoundIds = mutableSetOf<Int>()

    private val soundPool: SoundPool = SoundPool.Builder()
        .setMaxStreams(4) // Up to 4 overlapping chimes mixed concurrently in AudioFlinger
        .setAudioAttributes(
            PlatformAudioAttributes.Builder()
                .setUsage(PlatformAudioAttributes.USAGE_ASSISTANCE_SONIFICATION)
                .setContentType(PlatformAudioAttributes.CONTENT_TYPE_SONIFICATION)
                .build()
        )
        .build()
        .apply {
            setOnLoadCompleteListener { _, sampleId, status ->
                if (status == 0) readySoundIds += sampleId
            }
        }

    private val chimeSoundId: Int = soundPool.load(context, chimeResId, /* priority = */ 1)

    fun playChime(volume: Float = 1.0f) {
        if (chimeSoundId in readySoundIds) {
            soundPool.play(
                chimeSoundId,
                /* leftVolume = */ volume,
                /* rightVolume = */ volume,
                /* priority = */ 1,
                /* loop = */ 0,
                /* rate = */ 1.0f,
            )
        }
    }

    override fun close() {
        soundPool.release()
    }
}

/**
 * 2. Media3 ExoPlayer: calling seekTo() + play() before preparation finishes is 100% legal!
 */
fun createAndStartGreetingPlayer(context: Context, streamUrl: String): ExoPlayer {
    val audioAttributes = AudioAttributes.Builder()
        .setUsage(C.USAGE_MEDIA)
        .setContentType(C.AUDIO_CONTENT_TYPE_SPEECH)
        .build()

    return ExoPlayer.Builder(context).build().apply {
        setAudioAttributes(audioAttributes, /* handleAudioFocus = */ true)
        setMediaItem(MediaItem.fromUri(streamUrl))
        seekTo(5_000L) // Legal even in STATE_IDLE! Queues initial start position at 00:05.
        playWhenReady = true // Expresses intent; won't crash while STATE_BUFFERING.
        prepare() // Non-blocking! Kicks off network + demux on ExoPlayer:Playback thread.
    }
}

/**
 * 3. If you MUST maintain legacy MediaPlayer for a zero-dependency bundled asset:
 *    - Return `true` from OnErrorListener so Error(-38, 0) never fires spurious OnCompletionListener
 *    - Gate start() strictly inside OnPreparedListener
 *    - Null out `mediaPlayer = null` immediately on release() so late UI calls never throw ISE!
 */
class SafeLegacyMediaPlayerHolder : AutoCloseable {
    private var mediaPlayer: MediaPlayer? = null

    fun playStreamSafely(streamUrl: String, onFinished: () -> Unit) {
        close() // Release & null any prior instance before creating a new one
        mediaPlayer = MediaPlayer().apply {
            setOnErrorListener { player, _, _ ->
                player.reset() // Recover Error -> Idle
                true // Returning true suppresses spurious OnCompletionListener!
            }
            setOnCompletionListener { onFinished() }
            setOnPreparedListener { preparedPlayer ->
                preparedPlayer.seekTo(5_000)
                preparedPlayer.start()
            }
            setDataSource(streamUrl)
            prepareAsync()
        }
    }

    override fun close() {
        mediaPlayer?.release()
        mediaPlayer = null // Prevents post-release IllegalStateException!
    }
}
```

#### 🔍 Step-by-Step Dry Run: `Buggy MediaPlayer` vs `Media3 ExoPlayer` on Slow 3G (`400 ms` RTT)

| Step | Caller Action on Main Thread | `MediaPlayer` State & Outcome | `ExoPlayer` State & Outcome | Why They Diverge |
|---:|---|---|---|---|
| **0** | Instantiate player | `Idle` | `STATE_IDLE`, `playWhenReady = false` | Both allocate lightweight Java shells; no codec opened yet. |
| **1** | Set URL (`https://cdn.example/intro.m4a`) | `Initialized` | `STATE_IDLE` (`playlist.size = 1`) | `ExoPlayer` stores immutable `MediaItem` metadata without Binder IPC. |
| **2** | Call `seekTo(5_000L)` immediately | 🔴 **Enters `Error (-38, 0)`** — `android_media_MediaPlayer.cpp` rejects `seekTo()` in `Initialized`, invokes `OnErrorListener(-38, 0)`, and if unset/`false` **spuriously fires `OnCompletionListener`**! | 🟢 **`STATE_IDLE`**, `maskingWindowPositionMs = 5_000L` | `ExoPlayer` masks the pending seek locally and applies it once the extractor loads the sample table. |
| **3** | Call `prepareAsync()` / `prepare()` + `play()` (or duplicate `prepareAsync()` / post-`release()` call) | `Preparing` — premature `start()` enters 🔴 **`Error (-38, 0)`** (+ spurious completion); duplicate `prepareAsync()` or any call after `release()` throws synchronous 🔴 **`IllegalStateException`**! | 🟢 **`STATE_BUFFERING`**, `playWhenReady = true`, `isPlaying = false` | `ExoPlayer` decouples user intent (`playWhenReady`) from buffer readiness (`playbackState`). |
| **4** | `400 ms` later: initial `2.5 s` audio buffered | `OnPreparedListener` fires -> now `Prepared` -> caller may finally call `seekTo()` + `start()` | 🟢 **`STATE_READY`**, `isPlaying = true` (audio starts at `00:05.000` automatically) | `ExoPlayer` transitions cleanly on its internal playback loop and notifies `Player.Listener` on Main Looper. |

### 6 · ⚠️ Caveats & gotchas
- **`SoundPool` silently fails on clips whose uncompressed PCM exceeds `~1 MB`.** A 12-second stereo `48 kHz` `.ogg` file may only be `180 KB` on disk, yet decompresses to `12 × 192 KB = 2.3 MB` in RAM—`AudioFlinger` rejects the track or truncates it! Keep `SoundPool` clips under `~3–4 seconds` (mono `44.1 kHz` halves RAM vs stereo `48 kHz`).
- **`SoundPool.load()` is asynchronous.** Calling `soundPool.play(soundId, ...)` on the very next line after `soundPool.load(...)` returns `0` (silence) because background decoding hasn't completed. Preload in initialization and gate on `OnLoadCompleteListener`.
- **`MediaPlayer.create(context, R.raw.clip)` calls `prepare()` synchronously inside the factory method!** Do not call `MediaPlayer.create(...)` during frame-sensitive animations or list binding.
- **Media3 artifact alignment:** Every `androidx.media3:media3-*` dependency in your Gradle build **must share the exact same version** in `libs.versions.toml`; mixing `media3-exoplayer:1.5.1` with `media3-session:1.4.0` causes `NoSuchMethodError` across internal `UnstableApi` bridges.

### 7 · 🧠 Misconceptions
| Common belief | What is actually true |
|---|---|
| *"`ExoPlayer` is a third-party library separate from official Jetpack."* | Deprecated standalone `com.google.android.exoplayer:exoplayer2` was migrated into **Jetpack Media3 (`androidx.media3`)** as Android's official primary media stack. |
| *"`VideoView` uses `ExoPlayer` on newer Android versions."* | `android.widget.VideoView` still wraps legacy `android.media.MediaPlayer` + `SurfaceView` with zero adaptive streaming, zero disk caching, and full reload on configuration change. Use Media3 `PlayerSurface` (Compose) or `PlayerView` (Views). |
| *"`SoundPool` is deprecated because `new SoundPool(...)` has a strikethrough."* | Only the legacy constructor was deprecated in API 21; **`SoundPool.Builder()`** is fully active, supported, and remains the standard Java/Kotlin API for game/UI SFX. |

### 8 · ✅❌ Pros & cons

| Engine | ✅ Strengths | ❌ Costs & Limits |
|---|---|---|
| **Media3 `ExoPlayer`** | Ships in APK (consistent across API 21–37); HLS/DASH/SmoothStreaming, Widevine DRM, `SimpleCache`, unified `Player` interface | Adds `~600 KB – 1.2 MB` to AAB post-R8 depending on enabled extractors/modules |
| **`SoundPool`** | `< 20 ms` trigger latency, polyphonic mixing, pitch/rate shifting (`0.5x–2.0x`), zero per-play decode CPU | `~1 MB` decoded PCM limit per sound; holds uncompressed RAM while loaded |
| **Legacy `MediaPlayer`** | Zero APK size overhead (already in OS image) | Brittle state machine, no DASH, poor HLS consistency across OEMs, no custom `DataSource`/cache injection |
| **`AAudio` / C++ `Oboe`** | `< 10 ms` exclusive MMAP audio path directly to HAL | C++/JNI real-time callback discipline (zero locks, zero allocations, zero syscalls in audio callback) |

### 9 · 🎯 When to use / avoid

| Workload | Recommended Engine | Why |
|---|---|---|
| **VOD / Live video, Reels feeds, podcasts, music streaming, DRM** | **Media3 `ExoPlayer`** | Needs ABR, `LoadControl` buffering, `MediaSession`, `SimpleCache`, and OS-independent bug fixes. |
| **Keypad clicks, game SFX, quiz ding/buzz, pull-to-refresh ticks** | **`SoundPool`** | Needs instant overlapping playback (`< 20 ms`) from pre-decoded RAM. |
| **Synthesizer, guitar amp, karaoke monitor, custom VoIP jitter buffer** | **C++ `Oboe` (wrapping `AAudio` / OpenSL ES)** | Needs sample-level real-time PCM generation on a high-priority callback thread. |
| **Streaming AI TTS PCM chunks arriving over WebSockets in Kotlin** | **`AudioTrack` (`MODE_STREAM`)** or custom Media3 `DataSource` | Feeds raw PCM buffers directly to `AudioFlinger` without container demuxing. |
| **Zero-dependency tiny utility playing one bundled 8 s `.mp3`** | **`MediaPlayer`** (`prepareAsync` + `OnPreparedListener` + `release`) | Saves `~800 KB` binary size when zero streaming/caching/UI controls are required. |

### 10 · 🔍 How to observe it
- **Inspect active `mediaserver` clients & leaked `MediaPlayer`s:** `adb shell dumpsys media.player` lists every open `NuPlayer` client PID, state, and active audio/video decoders.
- **Inspect `AudioFlinger` tracks & `SoundPool` fast-mixer tracks:** `adb shell dumpsys media.audio_flinger` shows active output threads, sample rates, underrun counts (`u`), and whether a track took the `FAST` mixer path.
- **Enable one-line `ExoPlayer` structured diagnostics:** Attach `player.addAnalyticsListener(EventLogger())` in debug builds to log every state transition, track selection, decoder name (`c2.qti.avc.decoder`), dropped frame count, and bandwidth estimate to Logcat (`tag: EventLogger`).

### 11 · 📚 References
- [Jetpack Media3 Overview & Architecture](https://developer.android.com/media/media3) — official architecture uniting `ExoPlayer`, `MediaSession`, and UI components.
- [`android.media.MediaPlayer` State Diagram & Reference](https://developer.android.com/reference/android/media/MediaPlayer) — canonical table of valid/invalid states per method.
- [`android.media.SoundPool` Reference](https://developer.android.com/reference/android/media/SoundPool) — `SoundPool.Builder` configuration and stream priority rules.
- [Google `Oboe` High-Performance C++ Audio Guide](https://developer.android.com/ndk/guides/audio/aaudio/aaudio) — `AAudio` MMAP low-latency architecture.

---

## ExoPlayer (Media3) Internals — Renderers, TrackSelector, LoadControl & Threading

🟢 **Do this:** Access every `ExoPlayer` property and method strictly from **one application `Looper` thread** (Main Thread by default), share your process-wide singleton `OkHttpClient` via `OkHttpDataSource.Factory`, and tune `DefaultLoadControl` only after understanding its hysteresis watermarks.

### 1 · In one line
`ExoPlayer` is a deterministic, pluggable media pipeline whose public facade (`ExoPlayerImpl`) enforces single-threaded Main-Looper access for lock-free state consistency while delegating 100% of network I/O, demuxing, track scoring, buffer pacing, and hardware `MediaCodec` execution to a private internal `PlaybackThread` (`ExoPlayerImplInternal`).

> 🌍 **Real-world analogy:** Think of `ExoPlayer` as an **air-traffic control tower (`Main Thread`)** connected by pneumatic message tubes to an **automated underground baggage & runway engine (`ExoPlayer:Playback` thread)**. Every pilot command (`play()`, `seekTo()`, reading `currentPosition`) must go through the single tower desk so two controllers never issue contradictory runway clearances at the same microsecond. Meanwhile, the tower controller never carries a single suitcase: heavy cargo unloading (`DataSource` + `Extractor`), conveyor belt speed (`LoadControl`), lane assignment (`TrackSelector`), and jet-engine combustion (`MediaCodec` `Renderer`s) all roar continuously underground.

### 2 · The problem it solves
When teams build custom video features without understanding `ExoPlayer`'s internal architecture, three bugs hit immediately:

| Naive implementation | What breaks in production |
|---|---|
| **Reading `player.currentPosition` or calling `player.pause()` inside `withContext(Dispatchers.IO)`** | Instant crash: `java.lang.IllegalStateException: Player is accessed on the wrong thread. Current thread: 'DefaultDispatcher-worker-3' Expected thread: 'main'`. |
| **Using default `DefaultHttpDataSource` alongside an existing Retrofit/Coil `OkHttpClient`** | Opens a second independent socket pool, bypasses your auth/token-refresh/logging OkHttp interceptors, and pays redundant TCP + TLS handshakes on every manifest/segment host. |
| **Setting `minBufferMs = 1_000` and `bufferForPlaybackAfterRebufferMs = 500` "to make video start faster"** | Causes violent **rebuffer oscillation** on cellular networks: playback starts with 500 ms of video, drains in half a second, pauses, buffers 500 ms, plays half a second, and freezes again in an unwatchable strobe loop. |

### 3 · Why it was designed this way
- **The forcing constraint:** A media player coordinates **five asynchronous clocks and data rates simultaneously**: variable network throughput (`kbps` to `Mbps`), container packet bursts (`SampleQueue`), finite hardware `MediaCodec` input/output ring buffers, the `AudioTrack` hardware DAC sample clock (`48,000 Hz`), and `SurfaceFlinger` VSYNC (`60/90/120 Hz`). Locking every getter and listener callback with `synchronized` mutexes across UI and playback threads would cause priority-inversion jank on the UI thread (waiting on a playback lock) and Classic AB-BA deadlocks whenever a `Player.Listener` queries player state inside a callback!
- **The invariant:**
  1. **Single-Looper Control Plane:** `ExoPlayerImpl` maintains an optimistic local shadow of playback state (`Masking` info) mutated exclusively on `applicationLooper` (`Main` by default) and sends asynchronous `Handler` messages to `ExoPlayerImplInternal` (`ExoPlayer:Playback` `HandlerThread`).
  2. **Audio-Master Lip-Sync Clock:** Whenever an audio track is active, `MediaCodecAudioRenderer` exposes the hardware `AudioTrack` playback head position (`AudioTimestamp`) as the **Master `MediaClock`**. `MediaCodecVideoRenderer` never runs on `SystemClock` alone when audio is playing—it compares each video frame's Presentation Timestamp (`PTS`) against the audio clock: holding early frames until their exact VSYNC, or dropping late frames (`dropBuffer`) if the video decoder falls `> 30 ms` behind audio so speech never goes out of sync with lips!

### 4 · 🏗️ How it works internally
Inside `ExoPlayer`, five pluggable components collaborate on the `ExoPlayer:Playback` loop (`doSomeWork()`, scheduled tightly every `~10 ms` while active):

```mermaid
flowchart TD
    UI["Main Thread: ExoPlayerImpl (API & Listeners)"] -- "Async Handler Msg" --> INT["PlaybackThread: ExoPlayerImplInternal"]
    INT --> MS["MediaSource & DataSource (OkHttp / Cache)"]
    MS --> EXT["Extractor -> SampleQueue (64 KB Pooled Blocks)"]
    EXT --> TS["DefaultTrackSelector + BandwidthMeter (ABR)"]
    EXT --> LC{"DefaultLoadControl: Buffer Watermarks"}
    LC -- "shouldContinueLoading" --> MS
    LC -- "shouldStartPlayback" --> VR["MediaCodecVideoRenderer -> Surface"]
    LC -- "shouldStartPlayback" --> AR["MediaCodecAudioRenderer -> AudioTrack"]
    AR -. "Master MediaClock (PTS Sync)" .-> VR
```

Here is what each stage owns in memory and CPU:
1. **`MediaSource` & `DataSource`**: Converts a declarative `MediaItem` into playable periods (`ProgressiveMediaSource`, `HlsMediaSource`, `DashMediaSource`). A dedicated `Loader` background thread pulls bytes from `DataSource` (`OkHttpDataSource` or `CacheDataSource`).
2. **`Extractor` & `SampleQueue`**: Demuxes compressed frames into `SampleQueue`, backed by `DefaultAllocator`—an object pool of reusable **`64 KB` `Allocation` byte arrays** so a 2-hour movie churns almost zero garbage on the ART heap.
3. **`TrackSelector` (`DefaultTrackSelector`) + `BandwidthMeter` (`DefaultBandwidthMeter`)**:
   - At preparation, `DefaultTrackSelector` intersects tracks in the manifest against `MediaCodecList` hardware capabilities and the target UI viewport size (why decode `4K 3840×2160` if the `PlayerSurface` is `1080×608`?).
   - During playback, `AdaptiveTrackSelection` queries `DefaultBandwidthMeter` (which maintains a sliding percentile / EWMA estimate of observed segment transfer rates). To prevent visual flicker, upshifting to a higher resolution requires **both** sufficient measured bandwidth (`~70–75%` safety fraction of measured speed) **and** at least `minDurationForQualityIncreaseMs` (`10,000 ms` default) of forward buffer already banked; downshifting happens faster when buffer drops low.
4. **`LoadControl` (`DefaultLoadControl`)**: Controls memory cap and stall hysteresis via four watermarks:
   - `bufferForPlaybackMs` (**`2,500 ms` default**): Minimum buffered duration required to transition `STATE_BUFFERING -> STATE_READY` on initial start or user seek.
   - `bufferForPlaybackAfterRebufferMs` (**`5,000 ms` default**): Higher threshold required to exit `STATE_BUFFERING` *after* an unplanned mid-stream stall (hysteresis guard).
   - `minBufferMs` / `maxBufferMs` (**`50,000 ms` default**): Once buffered media reaches `50 s` (or the `DefaultAllocator` byte cap), `shouldContinueLoading()` returns `false` so `ExoPlayer` stops downloading a 2-hour movie if the user abandons it at second 15!
5. **`Renderer`s (`MediaCodecVideoRenderer`, `MediaCodecAudioRenderer`, `TextRenderer`, `MetadataRenderer`)**: Drain compressed samples from `SampleQueue`, feed `MediaCodec` input buffers (`queueInputBuffer`), and release decoded output buffers at exact `PTS` deadlines (`releaseOutputBuffer(index, renderTimestampNs)`).

### 5 · 💻 Example (`🔴 Buggy` vs `🟢 Production-Safe`) + 🔍 Dry-Run Trace

```kotlin
// fragment
// 🔴 BUGGY: Background thread violation + duplicate HTTP stack + blind 16ms polling
class BuggyPlayerRepository(private val context: Context) {
    val player = ExoPlayer.Builder(context).build() // Separate HTTP stack, ignores app OkHttp!

    suspend fun saveBookmarkToDatabase(videoDao: VideoBookmarkDao) {
        withContext(Dispatchers.IO) {
            // CRASH! Calling player.currentPosition on Dispatchers.IO throws:
            // IllegalStateException: Player is accessed on the wrong thread!
            val currentMs = player.currentPosition
            videoDao.upsertBookmark(currentMs)
        }
    }
}
```

```kotlin
// 🟢 PRODUCTION-SAFE: Shared OkHttp pool, viewport-aware TrackSelector, tuned LoadControl,
// and Main-Looper-safe bookmark/progress observation.
package com.example.media.engine

import android.content.Context
import androidx.annotation.OptIn
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.Player
import androidx.media3.common.util.UnstableApi
import androidx.media3.datasource.okhttp.OkHttpDataSource
import androidx.media3.exoplayer.DefaultLoadControl
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.exoplayer.source.DefaultMediaSourceFactory
import androidx.media3.exoplayer.trackselection.DefaultTrackSelector
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.currentCoroutineContext
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.distinctUntilChanged
import kotlinx.coroutines.flow.flow
import kotlinx.coroutines.flow.flowOn
import kotlinx.coroutines.isActive
import kotlinx.coroutines.withContext
import okhttp3.OkHttpClient

@OptIn(UnstableApi::class)
fun buildProductionExoPlayer(
    applicationContext: Context,
    sharedOkHttpClient: OkHttpClient, // Reuse the app's single OkHttpClient (Ch. 12)!
): ExoPlayer {
    // 1. Reuse pooled HTTP/2 sockets, TLS sessions, and auth/telemetry interceptors
    val okHttpDataSourceFactory = OkHttpDataSource.Factory(sharedOkHttpClient)

    // 2. Cap track selection to device viewport & hardware capabilities
    val trackSelector = DefaultTrackSelector(applicationContext).apply {
        parameters = buildUponParameters()
            .setViewportSizeToPhysicalDisplaySize(applicationContext, /* viewportOrientationMayChange = */ true)
            .setPreferredAudioLanguage("en")
            .build()
    }

    // 3. Explicit LoadControl watermarks (fast 1.5s initial start, 4.0s rebuffer guard, 30s cap;
    //    stock Media3 DefaultLoadControl defaults are 50_000 / 50_000 / 2_500 / 5_000 ms)
    val loadControl = DefaultLoadControl.Builder()
        .setBufferDurationsMs(
            /* minBufferMs = */ 30_000,
            /* maxBufferMs = */ 30_000,
            /* bufferForPlaybackMs = */ 1_500,
            /* bufferForPlaybackAfterRebufferMs = */ 4_000,
        )
        .setPrioritizeTimeOverSizeThresholds(true)
        .build()

    return ExoPlayer.Builder(applicationContext)
        .setMediaSourceFactory(DefaultMediaSourceFactory(applicationContext).setDataSourceFactory(okHttpDataSourceFactory))
        .setTrackSelector(trackSelector)
        .setLoadControl(loadControl)
        .setAudioAttributes(
            AudioAttributes.Builder()
                .setUsage(C.USAGE_MEDIA)
                .setContentType(C.AUDIO_CONTENT_TYPE_MOVIE)
                .build(),
            /* handleAudioFocus = */ true,
        )
        .setHandleAudioBecomingNoisy(true)
        .build()
}

/**
 * Reads `currentPosition` strictly on Dispatchers.Main, then writes to DB on Dispatchers.IO.
 */
suspend fun savePlaybackBookmarkSafely(
    player: ExoPlayer,
    persistPosition: suspend (positionMs: Long) -> Unit,
) {
    val snapshotPositionMs = withContext(Dispatchers.Main.immediate) {
        player.currentPosition
    }
    withContext(Dispatchers.IO) {
        persistPosition(snapshotPositionMs)
    }
}

/**
 * Emits UI progress ticks ONLY on Main Looper and ONLY while `player.isPlaying` is true.
 */
fun ExoPlayer.playbackPositionFlow(pollIntervalMs: Long = 250L): Flow<Long> = flow {
    while (currentCoroutineContext().isActive) {
        emit(currentPosition)
        delay(if (isPlaying) pollIntervalMs else 1_000L)
    }
}.distinctUntilChanged().flowOn(Dispatchers.Main.immediate)
```

#### 🔍 Step-by-Step Dry Run: `buildProductionExoPlayer()` Buffer Watermarks & ABR Downshift (`30_000 / 1_500 / 4_000 ms`)

Trace `buildProductionExoPlayer()` above (`minBufferMs = 30,000`, `maxBufferMs = 30,000`, `bufferForPlaybackMs = 1,500`, `bufferForPlaybackAfterRebufferMs = 4,000`; note Media3's stock `DefaultLoadControl` defaults are `50,000 / 50,000 / 2,500 / 5,000 ms`) streaming a `4 s`-segment HLS video (`1080p @ 4.5 Mbps` and `480p @ 750 kbps`):

| Step | Event / Network Condition | Forward Buffer (`ms`) | `LoadControl` Verdict | `Player` State & ABR Action | Why this transition happens |
|---:|---|---:|---|---|---|
| **0** | `setMediaItem(hlsUri)` + `play()` + `prepare()` | `0 ms` | `continueLoading = true`, `startPlayback = false` | `STATE_BUFFERING` (`isPlaying = false`), starts at `720p/1080p` based on initial `BandwidthMeter` seed | `0 ms < bufferForPlaybackMs (1,500 ms)`; decoders initialize while segment 0 downloads. |
| **1** | Fast Wi-Fi (`12 Mbps`): `1,600 ms` of segment 0 arrives in `300 ms` | `1,600 ms` | `continueLoading = true`, `startPlayback = true` | **`STATE_READY` (`isPlaying = true`)** — first frame renders! | Crossed initial start threshold (`1,600 >= 1,500 ms`); loader keeps filling toward `30,000 ms`. |
| **2** | Steady playback at `t = 12 s` | `30,000 ms` | `continueLoading = false` | `STATE_READY` (`1080p`), network pauses temporarily | Reached `maxBufferMs (30,000 ms)`; saves mobile radio power and user data until buffer dips below `30 s`. |
| **3** | User enters elevator (`0 kbps` dead zone for `35 s`) | Drains `30,000 -> 0 ms` | `continueLoading = true` (retrying), `startPlayback = false` | Transitions to **`STATE_BUFFERING` (`isPlaying = false`, `rebuffering = true`)** | Forward buffer exhausted; `AudioTrack` pauses cleanly and spinner shows. |
| **4** | Weak `900 kbps` LTE returns; `2,000 ms` downloaded | `2,000 ms` | `continueLoading = true`, **`startPlayback = false`** | Stays in **`STATE_BUFFERING`** (does *not* resume at `1.5 s`!) | **Hysteresis active:** after a rebuffer, `LoadControl` demands `bufferForPlaybackAfterRebufferMs` (`4,000 ms`), preventing instant re-stall! |
| **5** | `BandwidthMeter` updates to `900 kbps`; buffer hits `4,100 ms` | `4,100 ms` | `continueLoading = true`, `startPlayback = true` | **`STATE_READY` (`isPlaying = true`)**; `AdaptiveTrackSelection` switches next segment request to **`480p (750 kbps)`** | `4,100 >= 4,000 ms` resumes playback; `750 kbps <= 900 kbps` fits weak LTE and switches cleanly at the next `IDR` segment boundary. |
| **6** | Final segment finishes rendering | `0 ms` (`EOS`) | `continueLoading = false` | **`STATE_ENDED` (`isPlaying = false`)** | Both audio and video `Renderer`s report `isEnded() == true`. |

### 6 · ⚠️ Caveats & gotchas
- **`@OptIn(UnstableApi::class)` in Media3 does NOT mean "experimental/buggy alpha code"!** In Media3, `@UnstableApi` simply means *"this plumbing class (`DefaultLoadControl`, `OkHttpDataSource`, `SimpleCache`) is not bound by strict binary compatibility across minor versions the way the high-level `Player` interface is."* Using `@OptIn(UnstableApi::class)` at your DI/builder boundary is standard, expected practice documented by the Media3 team.
- **There is NO event callback for `currentPosition` every millisecond.** Do not expect `Player.Listener` to fire continuously during normal playback! Listeners fire only on **discontinuities** (`onPositionDiscontinuity` on seeks/period transitions) and state changes (`onIsPlayingChanged`). For a scrub bar UI, run a `delay(200L..500L)` coroutine strictly while `isPlaying == true` and the screen is `STARTED`.
- **Hardware tunnelled playback (`setTunnelingEnabled(true)`):** Great for Android TV 4K HDR boxes (routes audio + video directly through HAL hardware clocks), but test per chipset—some mobile OEM SoCs exhibit seek glitches when tunneling is forced on handhelds.

### 7 · 🧠 Misconceptions
- *"Because `ExoPlayer` requires Main Thread calls, `ExoPlayer` decodes video on the Main Thread."* False: `ExoPlayerImpl` only validates/updates tiny state references (`< 0.05 ms`) and enqueues a `Message` onto `ExoPlayerImplInternal`'s background `Looper`. If your Main Thread janks during playback, check your own Compose recompositions (e.g., recomposing the entire screen tree every `16 ms` from a progress slider state!).
- *"`player.stop()` releases decoders and memory."* False! In Media3, `stop()` resets playback to `STATE_IDLE` and clears buffered media, **but retains the player instance and resources** so `prepare()` can restart later. Only **`player.release()`** frees the `PlaybackThread`, `AudioTrack`, and `MediaCodec` instances permanently.

### 8 · ✅❌ Pros & cons

| Design Choice | ✅ Gain | ❌ Cost |
|---|---|---|
| **Single-Looper `ExoPlayer` facade** | Zero lock contention on UI reads; impossible for `currentPosition`/`playbackState` to tear mid-callback | Every background coroutine/callback must hop to `Dispatchers.Main` before touching `Player` |
| **Shared `OkHttpDataSource.Factory`** | Reuses HTTP/2 multiplexed sockets, TLS session tickets, auth interceptors | For HTTP/3 QUIC ultra-high-loss mobile networks, `CronetDataSource.Factory` can outperform HTTP/2 TCP head-of-line blocking |
| **Higher `bufferForPlaybackAfterRebufferMs` (`4–5 s`)** | Eliminates rapid play-stall-play stutter loops on shaky networks | Adds `2–3 s` longer spinner wait after a genuine mid-stream buffer underrun |

### 9 · 🎯 When to use / avoid

| Scenario | Configuration |
|---|---|
| **Standard VOD app (courses, movies, news clips)** | `OkHttpDataSource` (or `CronetDataSource`) + `bufferForPlaybackMs = 1_500..2_500`, `maxBufferMs = 30_000..50_000` |
| **Short-form vertical feed (`15 s` Reels/Shorts)** | Lower `maxBufferMs = 10_000..15_000` + `bufferForPlaybackMs = 500..1_000` paired with **`SimpleCache` disk prefetching** (next section!) |
| **Ultra-low-latency live auction / sports (`< 3 s` glass-to-glass)** | `LiveConfiguration` (`targetOffsetMs = 2_500`) + tighter `bufferForPlaybackMs = 500..1_000` |
| **Polling progress bar in Compose** | Poll `currentPosition` every `200–500 ms` inside a scoped `LaunchedEffect(isPlaying)`—**avoid** `16 ms` `withFrameNanos` polling unless animating a karaoke syllable highlighter |

### 10 · 🔍 How to observe it
- **Perfetto trace:** Record `gfx`, `view`, `audio`, and `camera`/`media` categories; look for the **`ExoPlayer:Playback`** thread, `CodecLooper` threads, and `MediaCodec` async slices to verify zero Main-Thread stalls.
- **`AnalyticsListener` QoE (Quality of Experience) telemetry:** Track **TTFF (Time To First Frame)** (`onRenderedFirstFrame` timestamp minus `prepare()` timestamp), **Rebuffer Ratio** (time spent in `STATE_BUFFERING` after initial start divided by total watch time), and **`onDroppedVideoFrames(eventTime, droppedFrames, elapsedMs)`**.
- **Inspect active `Codec2` hardware instances:** `adb shell dumpsys media.player` and `adb shell lshal | grep codec2` reveal whether the device selected a hardware `c2.qti.*`/`c2.exynos.*` decoder or fell back to software `c2.android.*`.

### 11 · 📚 References
- [Media3 `ExoPlayer` Threading Model & Message Passing](https://developer.android.com/media/media3/exoplayer/hello-world#threading-model) — official specification of `applicationLooper` rules.
- [Media3 Track Selection (`DefaultTrackSelector`)](https://developer.android.com/media/media3/exoplayer/track-selection) — viewport sizing, codec preferences, and ABR parameters.
- [Media3 Networking (`OkHttpDataSource` & `CronetDataSource`)](https://developer.android.com/media/media3/exoplayer/network-stacks) — plugging external HTTP stacks into `ExoPlayer`.

---

## Video Surfaces, Compose Integration & Short-Form Video Feeds (Reels Architecture)

🔴 **Critical production invariant:** Mobile SoCs expose a **system-wide ceiling of ~4 to 16 hardware video decoders across the entire phone**. Always render onto **`SurfaceView`** (`SURFACE_TYPE_SURFACE_VIEW`), pause on **`ON_STOP`** (not `ON_PAUSE`) so PiP, translucent dialogs, and multi-window views keep playing while visible, and drive `VerticalPager` / `LazyColumn` feeds with **one shared `ExoPlayer` + `SimpleCache` disk preloading**—never one `ExoPlayer` per item!

### 1 · In one line
`SurfaceView` hands decoded hardware buffers straight from `MediaCodec` to `SurfaceFlinger`'s Hardware Composer (`HWC`) overlay plane with zero GPU copy, and short-form video feeds achieve instant `0 ms`-spinner swipes by decoupling **byte pre-caching (`SimpleCache` on disk for `N+1` / `N+2`)** from **decoder attachment (one active `ExoPlayer` bound only to the settled page's `PlayerSurface`)**.

> 🌍 **Real-world analogy:**
> - **`SurfaceView` vs `TextureView`**: `SurfaceView` cuts a clear glass window in your UI drywall so the hardware video projector shines straight onto the screen behind it (`0` paint strokes by your UI crew). `TextureView` forces an artist (`GPU`) to photograph every projected frame `60` times a second, paint it onto a canvas inside your UI room, and re-hang the whole room wall—burning extra battery and failing completely when the movie studio locks the projector inside an armoured box (**Widevine L1 DRM**).
> - **Reels Feed Architecture**: A stadium has `50,000` seats (`LazyColumn`/`VerticalPager` items) but only **one** Jumbotron projector (`ExoPlayer` + hardware `MediaCodec`). You don't bolt `50,000` projectors under every seat! Instead, stagehands pre-stage the next two film reels onto a fast local table (`SimpleCache` disk prefetch), and as the spotlight moves to seat `k`, the single Jumbotron switches cleanly to reel `k`.

### 2 · The problem it solves
Video UIs in Compose and scrollable feeds fail catastrophically when engineers treat video players like `AsyncImage` bitmaps:

| Naive UI / Feed pattern | What actually happens on real devices |
|---|---|
| **`val player = remember { ExoPlayer.Builder(context).build() }` inside each `VerticalPager` item** | Fast-swiping 8–12 videos spins up overlapping `MediaCodecVideoRenderer` instances faster than composition disposal completes -> **crashes with `ExoPlaybackException: MediaCodecVideoRenderer error ... DecoderInitializationException` (`NO_MEMORY` / `0xffffec77`)**. |
| **Choosing `TextureView` "because someone in 2016 said `SurfaceView` doesn't clip in lists"** | Increases display/GPU power consumption (`~20–35%` higher SoC power draw on sustained video—illustrative hardware-path delta from mandatory GPU YUV->RGB shader + extra `BufferQueue` copy), adds 1–2 frames latency, breaks HDR headroom, and **renders pure black on Widevine L1 DRM streams**. |
| **Pausing playback in `Lifecycle.Event.ON_PAUSE`** | Although Android 10+ (`API 29+`) **multi-resume** keeps visible split-screen Activities `RESUMED`, `ON_PAUSE` **still fires while your video remains 100% visible** when entering **Picture-in-Picture (`PiP`)**, when a translucent permission/share dialog opens on top, or on `API 24–28` split-screen—making **`ON_STOP`** the universal pause hook! |
| **Hiding the poster thumbnail as soon as `playbackState == STATE_READY`** | `STATE_READY` fires slightly *before* `SurfaceFlinger` latches the first decoded frame onto the new `Surface`, and `LaunchedEffect` runs *after* composition—causing a jarring `50–150 ms` **black flash** (or flashing the *previous* Reel's last frame for 1 VSYNC!) on every swipe unless guarded by `loadedMediaId != reel.id || presentationState.coverSurface`. |

### 3 · Why it was designed this way
- **The forcing constraint:**
  1. **Display Bandwidth & DRM Silicon:** Moving `3840 × 2160` 10-bit HDR (`P010`) frames at `60 fps` across memory buses twice (Codec -> GPU texture -> Framebuffer -> Display) wastes hundreds of milliwatts of memory-controller power and exposes decrypted pixels to non-secure GPU shaders. Hardware Composer (`HWC`) overlay planes solve both by scanning out the `MediaCodec` `GraphicBuffer` directly at display refresh time.
  2. **Global ASIC Scarcity:** Silicon area on a mobile die is expensive; Qualcomm/Exynos/MediaTek video blocks time-slice a fixed hardware context table (`MediaCodecList.findDecoderForFormat`, `CodecCapabilities.maxSupportedInstances`). Even a single background PiP window or camera preview shrinks your app's available quota.
- **The invariant:**
  1. **At most `1` active `ExoPlayer` (or a strictly capped `2`-player ping-pong pool on high-end devices tested via `maxSupportedInstances`) exists for a feed**, re-bound exclusively when `pagerState.settledPage` changes.
  2. **Shutter/Thumbnail stays opaque until `PresentationState.coverSurface == false`** (backed internally by `Player.Listener.onRenderedFirstFrame`), guaranteeing zero black flashes when switching surfaces or media items.

### 4 · 🏗️ How it works internally

#### 1. `SurfaceView` vs `TextureView` Graphics Pipeline
Since Android 7.0 (API 24) and modern Android `BLASTBufferQueue` (BufferQueue LayerState Transaction), `SurfaceView` synchronizes its position, clip bounds, alpha, and corner radius atomically with the surrounding View/Compose `RenderNode` frame transaction—eliminating the historical Android 4.x "floating black rectangle during scroll" bug!

| Dimension | `SurfaceView` (`SURFACE_TYPE_SURFACE_VIEW` — **Default**) | `TextureView` (`SURFACE_TYPE_TEXTURE_VIEW`) |
|---|---|---|
| **Composition path** | `MediaCodec` -> `BLASTBufferQueue` -> **`SurfaceFlinger` HWC Overlay Plane** (0 GPU copies) | `MediaCodec` -> `SurfaceTexture` -> **App GPU Shader (YUV->RGB)** -> App UI Buffer -> `SurfaceFlinger` |
| **Power & Thermal cost** | **Lowest** — app `RenderThread` & GPU sleep between UI chrome updates! | **High** — wakes app `RenderThread` + GPU every `16.6 ms` even when controls are hidden |
| **Widevine `L1` DRM** | ✅ **Supported** (`setSecure(true)` / protected `GRALLOC_USAGE_PROTECTED` plane) | 🔴 **Fails (Black Screen)** — untrusted GPU shaders cannot sample protected DRM memory |
| **HDR10 / HLG / Dolby Vision** | ✅ **Full hardware luminance & color-gamut passthrough** | ⚠️ Degrades or requires expensive GPU tone-mapping |
| **Frame pacing** | ✅ Calls `Surface.setFrameRate()` so `120 Hz` LTPO screens drop cleanly to `24 Hz`/`48 Hz`/`60 Hz` | ❌ Locked to UI `Choreographer` cadence |

#### 2. Reels / TikTok Single-Player + `SimpleCache` Preload Pipeline
Media3 provides **`androidx.media3:media3-ui-compose`** (`PlayerSurface`, `rememberPresentationState`, `ContentScale` modifiers) so Compose screens no longer need boilerplate `AndroidView { PlayerView(...) }` wrappers unless you specifically want XML `SubtitleView` / built-in controller chrome. Here is how the single-player feed + disk pre-cacher fits together:

```mermaid
flowchart LR
    CACHE["Process Singleton: SimpleCache (200 MB LRU Disk)"]
    PRE["Background Coroutine: CacheWriter (First 1.5 MB of Page N+1, N+2)"] --> CACHE
    NET["Shared OkHttpDataSource"] --> PRE
    NET --> CDS["CacheDataSource.Factory"]
    CACHE --> CDS
    CDS --> EXO["Single Shared ExoPlayer (1 MediaCodec Instance)"]
    EXO --> PAGER["VerticalPager: Active Page N PlayerSurface"]
    POSTER["Coil AsyncImage Poster (Pages N-1, N+1, & Until First Frame)"] -. "Covers Shutter" .-> PAGER
```

> ⚠️ **`SimpleCache` Singleton Rule:** Never construct two `SimpleCache` instances pointing to the same cache directory! `SimpleCache` locks its index via `StandaloneDatabaseProvider` and throws `IllegalStateException: Another SimpleCache instance uses the folder` if recreated per screen or `ViewModel`. Provide **one `@Singleton` `SimpleCache`** in your DI graph!

### 5 · 💻 Example (`🔴 Buggy` vs `🟢 Production-Safe`) + 🔍 Dry-Run Trace

```kotlin
// fragment
// 🔴 BUGGY: Creates an ExoPlayer per VerticalPager page -> exhausts hardware MediaCodec
// after ~8 fast swipes, pauses in ON_PAUSE (breaks split-screen!), and flashes black!
@Composable
fun BuggyReelsFeed(videoUrls: List<String>) {
    val context = LocalContext.current
    val pagerState = rememberPagerState { videoUrls.size }

    VerticalPager(state = pagerState, beyondViewportPageCount = 2) { pageIndex ->
        // BUG 1: 5 Simultaneous ExoPlayers alive at once (settled + 2 above + 2 below + animations)!
        val pagePlayer = remember(pageIndex) {
            ExoPlayer.Builder(context).build().apply {
                setMediaItem(MediaItem.fromUri(videoUrls[pageIndex]))
                prepare()
            }
        }
        // BUG 2: TextureView breaks DRM & burns GPU; no poster shutter -> flashes black!
        PlayerSurface(player = pagePlayer, surfaceType = SURFACE_TYPE_TEXTURE_VIEW)
    }
}
```

```kotlin
// 🟢 PRODUCTION-SAFE: Process-singleton SimpleCache + 1 Shared ExoPlayer + Compose PlayerSurface
// + Poster Shutter (`rememberPresentationState`) + ON_STOP Multi-Window Lifecycle!
package com.example.media.reels

import android.content.Context
import android.net.Uri
import androidx.annotation.OptIn
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.pager.VerticalPager
import androidx.compose.foundation.pager.rememberPagerState
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.saveable.rememberSaveable
import androidx.compose.runtime.setValue
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.keepScreenOn
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.LifecycleEventObserver
import androidx.lifecycle.compose.LocalLifecycleOwner
import androidx.media3.common.MediaItem
import androidx.media3.common.Player
import androidx.media3.common.util.UnstableApi
import androidx.media3.database.StandaloneDatabaseProvider
import androidx.media3.datasource.DataSpec
import androidx.media3.datasource.cache.CacheDataSource
import androidx.media3.datasource.cache.CacheWriter
import androidx.media3.datasource.cache.LeastRecentlyUsedCacheEvictor
import androidx.media3.datasource.cache.SimpleCache
import androidx.media3.datasource.okhttp.OkHttpDataSource
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.exoplayer.source.DefaultMediaSourceFactory
import androidx.media3.ui.compose.PlayerSurface
import androidx.media3.ui.compose.SURFACE_TYPE_SURFACE_VIEW
import androidx.media3.ui.compose.modifiers.resizeWithContentScale
import androidx.media3.ui.compose.state.rememberPresentationState
import coil3.compose.AsyncImage
import java.io.File
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.isActive
import kotlinx.coroutines.withContext
import okhttp3.OkHttpClient

data class ReelItem(
    val id: String,
    val videoUrl: String,
    val posterUrl: String,
)

/**
 * Provide ONE instance per application process via Hilt/Koin `@Singleton`.
 */
@OptIn(UnstableApi::class)
class MediaCacheSingleton(applicationContext: Context, okHttpClient: OkHttpClient) {
    val simpleCache: SimpleCache = SimpleCache(
        File(applicationContext.cacheDir, "reels_media_cache"),
        LeastRecentlyUsedCacheEvictor(200L * 1024L * 1024L), // 200 MB LRU cap
        StandaloneDatabaseProvider(applicationContext),
    )

    val cacheDataSourceFactory: CacheDataSource.Factory = CacheDataSource.Factory()
        .setCache(simpleCache)
        .setUpstreamDataSourceFactory(OkHttpDataSource.Factory(okHttpClient))
        .setFlags(CacheDataSource.FLAG_IGNORE_CACHE_ON_ERROR)

    /**
     * Prefetches the first 1.5 MB (~2-3s of video + container header + first IDR keyframe)
     * onto disk using ZERO MediaCodec hardware decoders!
     */
    suspend fun prefetchFirstChunk(videoUrl: String, prefetchBytes: Long = 1_536_000L) =
        withContext(Dispatchers.IO) {
            val dataSpec = DataSpec.Builder()
                .setUri(Uri.parse(videoUrl))
                .setPosition(0L)
                .setLength(prefetchBytes)
                .build()
            val cacheWriter = CacheWriter(
                cacheDataSourceFactory.createDataSource(),
                dataSpec,
                /* temporaryBuffer = */ null,
            ) { _, _, _ ->
                if (!isActive) {
                    throw CancellationException("Prefetch cancelled on fast scroll")
                }
            }
            runCatching { cacheWriter.cache() }
                .onFailure { error -> if (error is CancellationException) throw error }
        }
}

@OptIn(UnstableApi::class)
@Composable
fun ReelsFeedScreen(
    reels: List<ReelItem>,
    mediaCache: MediaCacheSingleton,
    modifier: Modifier = Modifier,
) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    val pagerState = rememberPagerState { reels.size }

    var loadedMediaId by remember { mutableStateOf<String?>(null) }
    var isCurrentlyPlaying by remember { mutableStateOf(false) }
    var resumeOnStart by rememberSaveable { mutableStateOf(true) }

    // 1. ONE shared ExoPlayer for the entire feed -> strictly 1 hardware MediaCodec active!
    val sharedPlayer = remember {
        ExoPlayer.Builder(context)
            .setMediaSourceFactory(
                DefaultMediaSourceFactory(context)
                    .setDataSourceFactory(mediaCache.cacheDataSourceFactory)
            )
            .build()
            .apply {
                repeatMode = Player.REPEAT_MODE_ONE
                playWhenReady = resumeOnStart
            }
    }

    // 2a. Release sharedPlayer in its OWN DisposableEffect(sharedPlayer) so a lifecycleOwner
    // change never prematurely releases a still-remembered ExoPlayer!
    DisposableEffect(sharedPlayer) {
        val playerListener = object : Player.Listener {
            override fun onMediaItemTransition(mediaItem: MediaItem?, reason: Int) {
                loadedMediaId = mediaItem?.mediaId
            }

            override fun onIsPlayingChanged(isPlaying: Boolean) {
                isCurrentlyPlaying = isPlaying
            }
        }
        sharedPlayer.addListener(playerListener)
        onDispose {
            sharedPlayer.removeListener(playerListener)
            sharedPlayer.release()
        }
    }

    // 2b. Pause in ON_STOP (NOT ON_PAUSE!) & preserve manual user pause across backgrounding
    DisposableEffect(lifecycleOwner, sharedPlayer) {
        val observer = LifecycleEventObserver { _, event ->
            when (event) {
                Lifecycle.Event.ON_START -> {
                    if (resumeOnStart && loadedMediaId != null) sharedPlayer.play()
                }
                Lifecycle.Event.ON_STOP -> {
                    resumeOnStart = sharedPlayer.playWhenReady
                    sharedPlayer.pause()
                }
                else -> Unit
            }
        }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose {
            lifecycleOwner.lifecycle.removeObserver(observer)
        }
    }

    // 3. When user settles on page N: start playing N from cache & prefetch N+1, N+2 on disk
    LaunchedEffect(pagerState.settledPage, reels) {
        if (reels.isEmpty()) return@LaunchedEffect
        val activeReel = reels[pagerState.settledPage]
        if (loadedMediaId != null && loadedMediaId != activeReel.id) {
            resumeOnStart = true // New swipe starts playing; config recreate preserves pause
        }
        val mediaItem = MediaItem.Builder()
            .setMediaId(activeReel.id)
            .setUri(activeReel.videoUrl)
            .build()
        sharedPlayer.setMediaItem(mediaItem)
        sharedPlayer.prepare()
        loadedMediaId = activeReel.id
        sharedPlayer.playWhenReady = resumeOnStart

        // Prefetch next 2 items sequentially on IO without touching any MediaCodec
        for (lookaheadOffset in 1..2) {
            val nextIndex = pagerState.settledPage + lookaheadOffset
            if (nextIndex < reels.size) {
                mediaCache.prefetchFirstChunk(reels[nextIndex].videoUrl)
            }
        }
    }

    val presentationState = rememberPresentationState(sharedPlayer)

    VerticalPager(
        state = pagerState,
        modifier = modifier
            .fillMaxSize()
            .background(Color.Black)
            .then(if (isCurrentlyPlaying) Modifier.keepScreenOn() else Modifier),
    ) { pageIndex ->
        val reel = reels[pageIndex]
        val isSettledActivePage = (pageIndex == pagerState.settledPage)

        Box(modifier = Modifier.fillMaxSize()) {
            if (isSettledActivePage) {
                // 4. Attach SurfaceView ONLY to the active settled page
                PlayerSurface(
                    player = sharedPlayer,
                    surfaceType = SURFACE_TYPE_SURFACE_VIEW,
                    modifier = Modifier.resizeWithContentScale(
                        ContentScale.Crop,
                        presentationState.videoSizeDp,
                    ),
                )
            }

            // 5. Keep Coil poster visible on inactive pages, during the pre-LaunchedEffect frame
            // (`loadedMediaId != reel.id`), AND until MediaCodec latches Frame 1 (`coverSurface`)!
            if (!isSettledActivePage || loadedMediaId != reel.id || presentationState.coverSurface) {
                AsyncImage(
                    model = reel.posterUrl,
                    contentDescription = null,
                    contentScale = ContentScale.Crop,
                    modifier = Modifier.fillMaxSize(),
                )
            }
        }
    }
}
```

#### 🔍 Step-by-Step Dry Run: Swiping Page `0 -> Page 1` in `ReelsFeedScreen`

| Step | User / System Event | Active Hardware `MediaCodec`s | `SimpleCache` Disk State | `loadedMediaId` / `coverSurface` & What User Sees |
|---:|---|---:|---|---|
| **0** | Feed opens on `Page 0` (`id = "r0"`) | `1` (`Page 0` video) | Downloading `Page 0`, then `CacheWriter` prefetches `1.5 MB` of `Page 1` & `Page 2` | `loadedMediaId = "r0"`, `coverSurface: true -> false` on `onRenderedFirstFrame`; `keepScreenOn()` active. |
| **1** | User drags finger halfway (`Page 0.5`) | `1` (`Page 0` still settled) | `Page 1`'s first `1.5 MB` (`~2.5 s`) is **already on flash storage** | `Page 0` shows live video scrolling up; `Page 1` sliding in from bottom displays crisp `AsyncImage` poster. |
| **2** | Finger lifts; `settledPage` flips `0 -> 1` (`id = "r1"`) | Still **`1`** (reused!) | `CacheDataSource` serves `0..1.5 MB` of `Page 1` from local flash (`< 15 ms` I/O!) | Before `LaunchedEffect` runs, `loadedMediaId != "r1"` keeps poster opaque; then `setMediaItem` flips `coverSurface = true` -> **`Page 0`'s old frame never flashes on `Page 1` for even 1 frame!** |
| **3** | `~25–45 ms` later: `MediaCodec` decodes `Page 1`'s first `IDR` frame | Still **`1`** | `CacheDataSource` hands off cleanly at byte `1,536,000` to `OkHttpDataSource` for remainder of `Page 1`; `CacheWriter` starts prefetching `Page 3` | `onRenderedFirstFrame` flips `coverSurface = false` -> Coil poster disappears on the exact VSYNC `Page 1` video appears! |
| **4** | Share sheet / translucent dialog opens or Activity enters PiP (`ON_PAUSE` fires, `ON_STOP` has NOT fired; on `API 29+` split-screen multi-resume both windows even stay `RESUMED`) | Still **`1`** | Continues caching normally | Video **keeps playing uninterrupted** while visible because playback pauses only on `ON_STOP`, not `ON_PAUSE`. |

### 6 · ⚠️ Caveats & gotchas
- **Prefetching HLS/DASH vs Progressive MP4:** `CacheWriter` on a single `DataSpec` works directly for progressive `.mp4` Reels. When your feed uses **HLS (`.m3u8`) or DASH (`.mpd`)**, prefetching the manifest URL alone only caches a `2 KB` text file! Use Media3's **`DefaultPreloadManager`** (`androidx.media3.exoplayer.source.preload`) or `HlsDownloader`/`DashDownloader` with a duration limit (`0..3_000 ms`) so both the manifest *and* the initial initialization/video segments land in `SimpleCache`.
- **Keep screen awake without manual `WakeLock` bugs:** When using Compose `PlayerSurface` directly (instead of XML `PlayerView` which sets `keepScreenOn` automatically), apply `Modifier.keepScreenOn()` conditionally while `isCurrentlyPlaying == true` (as shown in `ReelsFeedScreen` above) so the phone screen doesn't dim and lock after 30 seconds of hands-free watching, while allowing normal screen timeout when paused!
- **Picture-in-Picture (`PiP`) & `ON_PAUSE` vs `ON_STOP`:** Entering `enterPictureInPictureMode()` places your Activity into the `PAUSED` (`STARTED`) state across **all** Android versions while the floating PiP window remains visible (`ON_STOP` fires only when the user closes/stashes PiP). Combined with translucent dialogs and `API 24–28` split-screen, always pause visible video in **`ON_STOP`** rather than `ON_PAUSE`!

### 7 · 🧠 Misconceptions
- *"`SurfaceView` cannot have rounded corners or clip inside a `Card` in Compose."* Outdated myth from Android 4.x! On modern Android (`API 24+` and especially `API 29+` `BLAST` surfaces), `Modifier.clip(RoundedCornerShape(16.dp))` around `PlayerSurface(surfaceType = SURFACE_TYPE_SURFACE_VIEW)` clips the `SurfaceView` cleanly in hardware via `RenderNode` outline clipping.
- *"`SimpleCache` works if I just pass `OkHttpClient.Builder().cache(...)`."* HTTP `Cache-Control` disk caching (`OkHttpClient.cache`) is designed for small whole-response REST JSON/images; it cannot cache **partial byte-range slices (`206 Partial Content`)** when a user seeks or prefetches `1.5 MB` of a `25 MB` MP4! Media3's `SimpleCache` stores sparse byte-range chunks indexed by byte offset specifically for random-access streaming.

### 8 · ✅❌ Pros & cons

| Feed Architecture | ✅ Gain | ❌ Cost |
|---|---|---|
| **1 Shared `ExoPlayer` + `SimpleCache` disk preload** | Impossible to hit `MediaCodec` hardware ceiling; low RAM (`~30–50 MB` vs `400+ MB`); `< 40 ms` cached start | `25–45 ms` first-frame decode gap on swipe (masked cleanly by first-frame `AsyncImage` poster) |
| **2-Player Ping-Pong Pool (`current` + `next` pre-warmed to `STATE_READY` paused at `0 ms`)** | True `0 ms` first-frame swap on downward swipe | Doubles `MediaCodec` + `GraphicBuffer` footprint (`2` instances); must query `CodecCapabilities.maxSupportedInstances` and fall back to `1` on low-end devices |
| **Per-Item `ExoPlayer` in `VerticalPager` / `LazyColumn`** | Trivial 5-line prototype | 🔴 **Guaranteed `DecoderInitializationException` & OOM crashes in production** |

### 9 · 🎯 When to use / avoid

| UI Surface Choice | When to choose it |
|---|---|
| **`PlayerSurface` (`SURFACE_TYPE_SURFACE_VIEW`)** | **Default for 99% of Compose video apps** (VOD, Reels, Live, HDR, Widevine DRM). |
| **`AndroidView { PlayerView(it) }`** | When you want Media3's ready-made `SubtitleView` (CEA-608/WebVTT styling) and built-in accessible transport controls out of the box without building custom Compose overlays. |
| **`PlayerSurface` (`SURFACE_TYPE_TEXTURE_VIEW`)** | **Rare exception:** Non-DRM, SDR-only decorative background clips requiring complex non-rectangular shader blending on older OEM firmwares where HWC overlay planes exhibit z-order artifacts. |

### 10 · 🔍 How to observe it
- **Verify HWC overlay vs GPU composition live on device:**
  Run `adb shell dumpsys SurfaceFlinger` and inspect the **`Composition` column** in the layer table:
  - **`DEVICE`** on `SurfaceView[...]`: Hardware Composer is scanning out your video directly with **zero GPU copy** ✅.
  - **`CLIENT`** on your app layer: GPU is compositing frames (expected with `TextureView`, or if too many overlapping translucent layers exhausted the SoC's HWC plane slots).
- **Verify zero `MediaCodec` leaks during 50 rapid feed swipes:** Run `adb shell dumpsys media.player | grep -i -E "codec|client"` while flinging `VerticalPager`; active video decoder count should stay flat at **`1`**.

### 11 · 📚 References
- [Media3 UI in Jetpack Compose (`media3-ui-compose`)](https://developer.android.com/media/media3/ui/compose) — `PlayerSurface`, `PresentationState`, and custom Compose state holders.
- [Choose a Surface Type (`SurfaceView` vs `TextureView`)](https://developer.android.com/media/media3/ui/playerview#surfacetype) — official power, HDR, and DRM comparison.
- [Media3 Caching & Preloading (`SimpleCache` & `DefaultPreloadManager`)](https://developer.android.com/media/media3/exoplayer/downloading-media#caching) — byte-range caching rules and singleton directory lock.

---

## Background Playback, MediaSessionService, MediaController & Audio Focus

🟢 **Canonical architecture:** Any audio or video playback that outlives a single visible screen (music, podcasts, audiobooks, Picture-in-Picture / background lectures) belongs inside a **`MediaSessionService`** wrapping `ExoPlayer` + `MediaSession`, controlled from Compose/ViewModels via an asynchronous **`MediaController`**.

### 1 · In one line
`MediaSessionService` hosts your `ExoPlayer` in a system-recognized `mediaPlayback` foreground service and publishes a single **`MediaSession`** over Binder so your Compose UI (`MediaController`), Android 13+ Quick Settings / Lock Screen media cards, Bluetooth earbuds, Wear OS, and Android Auto all drive one source of truth—while `AudioFocusManager` + `AudioBecomingNoisyManager` arbitrate interruptions automatically.

> 🌍 **Real-world analogy:** Putting `ExoPlayer` inside an `Activity` or `ViewModel` for a podcast app is like wiring the concert speakers directly into the **ticket booth light switch**—the moment the user walks out to check a text message or rotates the booth, the power cuts or plays twice. **`MediaSessionService`** moves the sound system into a dedicated **broadcast studio** that keeps running with the lobby lights off, and **`MediaSession`** installs universal wall remotes in your app UI, on the phone's Lock Screen, on the listener's car steering wheel, and on their Bluetooth headphones—all wired to the exact same studio deck.

### 2 · The problem it solves
Rolling a custom `Service` + custom `NotificationCompat` instead of `MediaSessionService` breaks on modern Android in four ways:

| DIY Background Audio Approach | What breaks on Android 13–17 (API 33–37) |
|---|---|
| **Holding `ExoPlayer` in a `ViewModel` for music/podcasts** | As soon as the user swipes back from the player screen or puts the app in the background for `~1 minute`, Android's **Cached-App Freezer** freezes your process threads or `lmkd` kills the process—cutting audio dead mid-sentence. |
| **Building a manual `NotificationCompat` without linking a `MediaSession`** | On Android 13+, the OS **Quick Settings / Lock Screen Media Carousel** ignores raw notifications that lack a valid `MediaSession.Token`; hardware Bluetooth `AVRCP` Play/Pause/Next buttons and Android Auto cannot route commands to your app. |
| **Starting a foreground service on API 34+ without `foregroundServiceType="mediaPlayback"`** | Instant fatal crash: `android.app.MissingForegroundServiceTypeException: Starting FGS without a type`. |
| **Forgetting `handleAudioFocus = true` and `setHandleAudioBecomingNoisy(true)`** | Your music keeps booming right on top of an incoming phone call (violating Google Play / Android Auto quality gates!), and yanking headphones out on a quiet train blasts the podcast from the bottom speaker at max volume. |

### 3 · Why it was designed this way
- **The forcing constraint:** An Android phone has **one physical speaker/headphone bus** and **dozens of independent apps** (Spotify, Phone Dialer, Google Maps, WhatsApp voice notes, System Alarms), plus **external hardware controllers** (car dashboards, smartwatches, wireless earbuds) living in separate OS/Bluetooth processes that know nothing about your app's internal classes.
- **The invariant:**
  1. **Single Owner, Multi-Client IPC:** `PlaybackService` (`MediaSessionService`) is the **sole owner** of `ExoPlayer`. Every internal UI screen and every external system surface interacts strictly as a `MediaController` over Binder (`Player` interface), so Lock Screen taps and in-app Compose buttons can never desynchronize.
  2. **Cooperative `AudioFocus` + Instant Hardware Disconnect Guard:** Playback (`isPlaying == true`) is permitted *if and only if* `playWhenReady == true` **AND** the OS grants `AUDIOFOCUS_GAIN` (no `PLAYBACK_SUPPRESSION_REASON_TRANSIENT_AUDIO_FOCUS_LOSS`) **AND** the active audio route has not emitted `ACTION_AUDIO_BECOMING_NOISY`.

### 4 · 🏗️ How it works internally
When you subclass `MediaSessionService` (or `MediaLibraryService` if you expose browseable playlists/albums to **Android Auto** and **Wear OS**), Media3 automates the tricky foreground-service choreography introduced across Android 12–16:

```mermaid
flowchart TD
    UI["Compose UI: MediaController (implements Player)"] -- "Binder IPC" --> MS["MediaSession"]
    SYS["System UI Lock Screen / Quick Settings"] -- "Binder IPC" --> MS
    BT["Bluetooth AVRCP / Wear OS / Android Auto"] -- "Binder IPC" --> MS
    MS --> SVC["PlaybackService : MediaSessionService (FGS: mediaPlayback)"]
    SVC --> EXO["ExoPlayer"]
    EXO --> AFM["AudioFocusManager (Phone Call / Maps Ducking)"]
    EXO --> NOISY["AudioBecomingNoisyManager (Earbuds Unplugged)"]
```

Three subtle platform rules make this work reliably:
1. **Automatic Foreground Promotion & Media Notification:** You do **not** call `startForeground()` manually! `MediaSessionService` registers `DefaultMediaNotificationProvider`, watches `ExoPlayer`, automatically promotes the service to foreground (`ServiceCompat.startForeground` with `FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK`) when playback starts, extracts artwork from `MediaItem.mediaMetadata.artworkUri`, and demotes when paused/stopped so the user can swipe the notification away.
2. **Speech vs Music Ducking (`AUDIO_CONTENT_TYPE_SPEECH` vs `AUDIO_CONTENT_TYPE_MUSIC`):**
   When Google Maps requests `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK` to speak *"In 300 meters, take the exit"*:
   - If your `ExoPlayer` configured **`C.AUDIO_CONTENT_TYPE_MUSIC`**, Android / `ExoPlayer` **ducks volume** (`~20%`) and keeps the song rolling.
   - If your `ExoPlayer` configured **`C.AUDIO_CONTENT_TYPE_SPEECH`** (podcasts, audiobooks, lectures), `ExoPlayer`'s `AudioFocusManager` deliberately **pauses playback instead of ducking**—because two human voices speaking simultaneously makes the podcast sentence unintelligible! Once Maps finishes (`AUDIOFOCUS_GAIN`), `ExoPlayer` resumes right where the sentence paused.
3. **Resumption After Process Death (`MediaButtonReceiver` / Playback Resumption):** When the user taps "Play" on Bluetooth earbuds or the Android 13+ Quick Settings media tile hours after your app process died, `androidx.media3.session.MediaButtonReceiver` wakes your service and invokes **`MediaSession.Callback.onPlaybackResumption(...)`** (registered on `MediaSession.Builder.setCallback(...)`, *not* on `MediaSessionService.Listener`) so you can reload the last saved `MediaItem` + bookmark from DataStore/Room and resume from that exact timestamp!

### 5 · 💻 Example (`🔴 Buggy` vs `🟢 Production-Safe`) + 🔍 Dry-Run Trace

```kotlin
// fragment
// 🔴 BUGGY: Manual Service without MediaSession, missing audio-focus/noisy/wake-mode guards,
// and leaking ListenableFuture<MediaController> in Compose!
class BuggyAudioService : android.app.Service() {
    private lateinit var player: ExoPlayer
    override fun onCreate() {
        super.onCreate()
        // BUG 1: handleAudioFocus defaults to FALSE! Plays right over phone calls!
        // BUG 2: handleAudioBecomingNoisy defaults to FALSE! Blasts speaker when AirPods die!
        // BUG 3: wakeMode defaults to WAKE_MODE_NONE! CPU & Wi-Fi sleep after screen turns off!
        player = ExoPlayer.Builder(this).build()
        // BUG 4: Calling startForeground() without foregroundServiceType="mediaPlayback"
        // crashes on API 34+ with MissingForegroundServiceTypeException!
    }
    override fun onBind(intent: android.content.Intent?) = null
}
```

First, declare the mandatory API 34–37 permissions, `WAKE_LOCK` permission, `MediaSessionService`, and `MediaButtonReceiver` in `AndroidManifest.xml`:

```xml
<!-- AndroidManifest.xml -->
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-permission android:name="android.permission.INTERNET" />
    <!-- Required by ExoPlayer.Builder.setWakeMode(C.WAKE_MODE_NETWORK) for screen-off streaming -->
    <uses-permission android:name="android.permission.WAKE_LOCK" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <!-- Mandatory on targetSdk 34+ for mediaPlayback foreground services -->
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />

    <application>
        <service
            android:name=".media.service.PodcastPlaybackService"
            android:exported="true"
            android:foregroundServiceType="mediaPlayback">
            <intent-filter>
                <action android:name="androidx.media3.session.MediaSessionService" />
            </intent-filter>
        </service>

        <!-- Restarts playback from Bluetooth / Lock Screen media keys after process death -->
        <receiver
            android:name="androidx.media3.session.MediaButtonReceiver"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MEDIA_BUTTON" />
            </intent-filter>
        </receiver>
    </application>
</manifest>
```

Now implement the self-contained `MediaSessionService` and connect to it cleanly from your ViewModel (`PodcastControllerHolder`) or Compose UI (`rememberManagedMediaController`):

```kotlin
// 🟢 PRODUCTION-SAFE: MediaSessionService + WAKE_MODE_NETWORK + AudioFocus + Safe MediaController
package com.example.media.service

import android.app.PendingIntent
import android.content.ComponentName
import android.content.Context
import android.content.Intent
import android.net.Uri
import androidx.compose.runtime.Composable
import androidx.compose.runtime.DisposableEffect
import androidx.compose.runtime.State
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.ui.platform.LocalContext
import androidx.core.content.ContextCompat
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.MediaMetadata
import androidx.media3.common.Player
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.session.MediaController
import androidx.media3.session.MediaSession
import androidx.media3.session.MediaSessionService
import androidx.media3.session.SessionToken
import com.google.common.util.concurrent.ListenableFuture

class PodcastPlaybackService : MediaSessionService() {

    private var mediaSession: MediaSession? = null

    override fun onCreate() {
        super.onCreate()

        // 1. Configure SPEECH content type so navigation voice prompts PAUSE rather than talk over!
        val podcastAudioAttributes = AudioAttributes.Builder()
            .setUsage(C.USAGE_MEDIA)
            .setContentType(C.AUDIO_CONTENT_TYPE_SPEECH)
            .build()

        val exoPlayer = ExoPlayer.Builder(this)
            .setAudioAttributes(podcastAudioAttributes, /* handleAudioFocus = */ true)
            .setHandleAudioBecomingNoisy(true)  // Pauses instantly if Bluetooth/wired earbuds disconnect
            .setWakeMode(C.WAKE_MODE_NETWORK)   // Holds CPU PartialWakeLock + WifiLock while screen is off!
            .setSeekBackIncrementMs(15_000L)    // Lock-screen & headphone "-15s" button
            .setSeekForwardIncrementMs(30_000L) // Lock-screen & headphone "+30s" button
            .build()

        // Deep-link tap on the system media notification back into your player Activity
        val launchUiIntent = packageManager.getLaunchIntentForPackage(packageName)
        val sessionActivityPendingIntent = launchUiIntent?.let {
            PendingIntent.getActivity(
                this,
                /* requestCode = */ 0,
                it,
                PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE,
            )
        }

        // Override MediaSession.Callback.onPlaybackResumption via .setCallback(...) to reload
        // the last saved MediaItem + timestamp from DataStore/Room after process death.
        mediaSession = MediaSession.Builder(this, exoPlayer)
            .apply { sessionActivityPendingIntent?.let(::setSessionActivity) }
            .build()
    }

    override fun onGetSession(controllerInfo: MediaSession.ControllerInfo): MediaSession? =
        mediaSession

    // 2. If the user clears the app from Recents while PAUSED, shut down cleanly;
    // if actively playing, keep playing in background!
    override fun onTaskRemoved(rootIntent: Intent?) {
        val currentPlayer = mediaSession?.player
        if (currentPlayer == null || !currentPlayer.playWhenReady || currentPlayer.mediaItemCount == 0) {
            stopSelf()
        }
    }

    override fun onDestroy() {
        mediaSession?.run {
            player.release()
            release()
        }
        mediaSession = null
        super.onDestroy()
    }
}

/**
 * ViewModel connector: MediaController implements `androidx.media3.common.Player`!
 * Marshals callbacks onto MainExecutor and guards cancellation on fast screen exit.
 */
class PodcastControllerHolder(applicationContext: Context) : AutoCloseable {
    private val appContext = applicationContext.applicationContext
    private val sessionToken = SessionToken(
        appContext,
        ComponentName(appContext, PodcastPlaybackService::class.java),
    )

    private val controllerFuture: ListenableFuture<MediaController> =
        MediaController.Builder(appContext, sessionToken).buildAsync()

    fun withReadyPlayer(action: (Player) -> Unit) {
        controllerFuture.addListener(
            {
                if (controllerFuture.isCancelled) return@addListener
                runCatching { controllerFuture.get() }.onSuccess(action)
            },
            ContextCompat.getMainExecutor(appContext),
        )
    }

    fun playEpisode(streamUrl: String, title: String, hostName: String, artworkUrl: String) {
        withReadyPlayer { controller ->
            val metadata = MediaMetadata.Builder()
                .setTitle(title)
                .setArtist(hostName)
                .setArtworkUri(Uri.parse(artworkUrl)) // Populates Lock Screen & Wear OS automatically!
                .build()

            val episodeItem = MediaItem.Builder()
                .setUri(streamUrl)
                .setMediaMetadata(metadata)
                .build()

            controller.setMediaItem(episodeItem)
            controller.prepare()
            controller.play()
        }
    }

    override fun close() {
        // Releases ONLY the Binder client proxy; PodcastPlaybackService keeps playing in background!
        MediaController.releaseFuture(controllerFuture)
    }
}

/**
 * Compose lifecycle-bound MediaController helper: binds asynchronously on MainExecutor
 * and always calls MediaController.releaseFuture() when the screen leaves composition.
 */
@Composable
fun rememberManagedMediaController(
    serviceClass: Class<out MediaSessionService> = PodcastPlaybackService::class.java,
): State<MediaController?> {
    val appContext = LocalContext.current.applicationContext
    val controllerState = remember { mutableStateOf<MediaController?>(null) }
    DisposableEffect(appContext, serviceClass) {
        val token = SessionToken(appContext, ComponentName(appContext, serviceClass))
        val future = MediaController.Builder(appContext, token).buildAsync()
        future.addListener(
            { if (!future.isCancelled) controllerState.value = runCatching { future.get() }.getOrNull() },
            ContextCompat.getMainExecutor(appContext),
        )
        onDispose {
            controllerState.value = null
            MediaController.releaseFuture(future)
        }
    }
    return controllerState
}
```

#### 🔍 Step-by-Step Dry Run: `AudioFocus`, `WAKE_MODE_NETWORK` & `Becoming Noisy` During a Commute

Compare what happens to **`PodcastPlaybackService` (`AUDIO_CONTENT_TYPE_SPEECH`)** vs a **Music Player (`AUDIO_CONTENT_TYPE_MUSIC`)** across four real-world commute interruptions:

| Step | Real-World OS Event | `AudioManager` / Power Signal | Music Player (`CONTENT_TYPE_MUSIC`) | Podcast Player (`CONTENT_TYPE_SPEECH`) | Why the State Transition Is Valid |
|---:|---|---|---|---|---|
| **0** | User taps Play on Bluetooth earbuds & locks phone screen | `AUDIOFOCUS_GAIN` + **`C.WAKE_MODE_NETWORK`** | `playWhenReady = true`, `isPlaying = true`, holds CPU + Wi-Fi wake locks | `playWhenReady = true`, `isPlaying = true`, holds CPU + Wi-Fi wake locks | `MediaSessionService` promotes to `mediaPlayback` `FGS`; `WAKE_MODE_NETWORK` prevents Doze/screen-off socket stalls. |
| **1** | Google Maps speaks *"Turn right"* (`3 s`) | **`AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK`** | **Ducks volume (`~0.2f`)**, keeps `isPlaying = true` | **Pauses (`isPlaying = false`)**, `suppressionReason = TRANSIENT_AUDIO_FOCUS_LOSS`, `playWhenReady` stays `true`! | Ducking music under voice works; ducking spoken podcast words under spoken directions makes both unintelligible! |
| **2** | Maps prompt finishes | **`AUDIOFOCUS_GAIN`** | Restores `volume = 1.0f` | **Auto-resumes (`isPlaying = true`)** & re-acquires `WAKE_MODE_NETWORK` lock | `playWhenReady` remained `true`; clearing transient suppression resumes automatically. |
| **3** | Incoming cellular phone call (`45 s`) | **`AUDIOFOCUS_LOSS_TRANSIENT`** | **Pauses (`isPlaying = false`)**; auto-resumes when call hangs up (`AUDIOFOCUS_GAIN`) | **Pauses (`isPlaying = false`)**; auto-resumes when call hangs up (`AUDIOFOCUS_GAIN`) | Neither music nor speech may play during a phone call; wake locks release while paused to save battery. |
| **4** | Right earbud battery dies -> Bluetooth disconnects | Broadcast **`ACTION_AUDIO_BECOMING_NOISY`** | **`playWhenReady` flips to `false` -> Pauses before speaker activates!** | **`playWhenReady` flips to `false` -> Pauses before speaker activates!** | `AudioBecomingNoisyManager` intercepts route switch synchronously so audio never blasts out of the phone speaker. |
| **5** | User opens Spotify and plays a song | **`AUDIOFOCUS_LOSS` (Permanent)** | Pauses permanently (`playWhenReady = false`), abandons focus & wake locks | Pauses permanently (`playWhenReady = false`), abandons focus & wake locks | Another full media app claimed permanent focus; **never** auto-resume behind the user's new app! |

### 6 · ⚠️ Caveats & gotchas
- **`android:exported="true"` security on `MediaSessionService`:** System UI, Bluetooth, Android Auto, and Wear OS live outside your UID, so your `MediaSessionService` typically sets `android:exported="true"`. By default, Media3 allows system controllers (`com.android.systemui`, Bluetooth, Auto) and your own UID to issue playback commands; if you add **custom `SessionCommand`s** (e.g., `"DELETE_DOWNLOAD"` or `"PURCHASE_TRACK"`), verify `controllerInfo.isTrusted` or check `controllerInfo.packageName` / `controllerInfo.uid` inside `MediaSession.Callback.onConnect()` before granting privileged custom commands!
- **Always call `MediaController.releaseFuture(controllerFuture)`** when your Activity/ViewModel tears down. Forgetting it leaks a Binder `DeathRecipient` and service connection (`ServiceConnectionLeaked` in Logcat). Releasing the `MediaController` does **not** stop playback—it merely disconnects the UI remote control while `MediaSessionService` keeps playing.
- **No `POST_NOTIFICATIONS` prompt required for active `MediaSession` controls:** On Android 13+ (API 33+), notifications linked to an active `MediaSession` in a `MediaSessionService` are **exempt from the `POST_NOTIFICATIONS` runtime permission**—the user still gets Quick Settings and Lock Screen media controls even if they denied general push notifications!

### 7 · 🧠 Misconceptions
- *"I should use `MediaBrowserServiceCompat` + `MediaSessionCompat` from `androidx.media` for new apps."* Legacy `androidx.media` (`*Compat`) is superseded by **Jetpack Media3 (`androidx.media3:media3-session`)**. Media3 `MediaSession` maintains full backward interoperability on the wire with legacy `MediaControllerCompat` clients (like older car head units and Wear OS apps) automatically!
- *"Releasing `MediaController` stops the music."* No: `MediaController.releaseFuture(...)` unbinds your UI client; `ExoPlayer.release()` inside `MediaSessionService.onDestroy()` is what tears down actual audio playback.

### 8 · ✅❌ Pros & cons

| Architecture | ✅ Gain | ❌ Cost |
|---|---|---|
| **`MediaSessionService` + `MediaController`** | Survives configuration changes & Recents navigation; free Lock Screen, Bluetooth, Wear OS, Cast & Auto integration; handles API 34+ FGS rules automatically | Asynchronous connection (`ListenableFuture` — UI has `player = null` for the first `~10–30 ms` while binding) |
| **Direct in-UI `ExoPlayer` (no Service)** | Synchronous instantiation (`0 ms` Binder setup); simpler for silent/inline feed clips | Dies or freezes in background; zero Lock Screen / Bluetooth headset integration |

### 9 · 🎯 When to use / avoid

| App Feature | Right Architecture |
|---|---|
| **Music, podcasts, audiobooks, meditation timers, live radio** | **`MediaSessionService`** (or **`MediaLibraryService`** if browsing catalogues on Android Auto / Wear OS). |
| **Long-form video courses / YouTube-style VOD with PiP or background listen** | **`MediaSessionService`** + `MediaController` bound to `PlayerSurface` when UI is foregrounded. |
| **15-second inline muted product preview or Reels feed (foreground-only)** | **Direct shared `ExoPlayer`** scoped to the screen/`ViewModel` (no foreground notification spam). |

### 10 · 🔍 How to observe it
- **Inspect every registered `MediaSession`, active button receiver, and metadata on device:**
  `adb shell dumpsys media_session` prints the active session stack, `PlaybackState`, `MediaMetadata`, and which package currently receives hardware Bluetooth media keys!
- **Inspect the OS `AudioFocus` stack live:**
  `adb shell dumpsys audio` shows the exact **Focus Stack** (`AUDIOFOCUS_GAIN`, `LOSS_TRANSIENT`, ducking state, and UID owners) plus active `AudioBecomingNoisy` receivers.
- **Simulate hardware Bluetooth buttons without earbuds:**
  `adb shell input keyevent KEYCODE_MEDIA_PAUSE`, `KEYCODE_MEDIA_PLAY`, `KEYCODE_MEDIA_NEXT`.

### 11 · 📚 References
- [Background Playback with `MediaSessionService`](https://developer.android.com/media/media3/session/background-playback) — service lifecycle, foreground notification automation, and `MediaController` binding.
- [Control & Advertise Playback with `MediaSession`](https://developer.android.com/media/media3/session/control-playback) — `MediaSession.Callback` authorization and custom commands.
- [Foreground Service Types (`mediaPlayback` on Android 14+)](https://developer.android.com/about/versions/14/changes/fgs-types-required#media) — mandatory permissions and runtime enforcement rules.

---

## Adaptive Streaming (HLS & DASH), Widevine DRM (L1 vs L3) & Media3 Transformer

🟢 **Do this:** Stream long-form video over **HLS (`.m3u8`) or MPEG-DASH (`.mpd`)** with `fMP4`/`CMAF` segments, cap cellular bitrates cleanly via `TrackSelectionParameters`, always render **Widevine DRM** onto a **`SurfaceView`**, and use **`androidx.media3:media3-transformer`** for on-device video trimming/transcoding before upload.

### 1 · In one line
Adaptive Bitrate (`ABR`) protocols slice media into keyframe-aligned chunks so `ExoPlayer` shifts resolutions mid-flight without stalling; **Widevine `L1` DRM** isolates decryption and decoding inside hardware TrustZone (`TEE`) all the way to a protected `SurfaceView` plane; and **Media3 `Transformer`** re-encodes or transmuxes user-recorded camera clips using built-in `MediaCodec` silicon rather than bloated software FFmpeg binaries.

> 🌍 **Real-world analogy:**
> - **Progressive MP4 vs HLS/DASH ABR:** Downloading a progressive `.mp4` is like ordering a single 3-hour encyclopedia volume—you are stuck with the heavy hardcover edition even if your courier switches from a cargo van (`Wi-Fi`) to a bicycle (`1-bar LTE`). **HLS/DASH** delivers the story one 4-second page at a time in 6 print sizes, letting the courier swap to pocket-sized pages mid-sentence when traffic jams and back to `4K` glossy pages when the highway clears.
> - **Widevine `L1` vs `L3`:** `L1` is an **armoured bank truck** driving directly from the vault (`TEE` decryptor + `.secure` silicon decoder) into a locked glass display case (`SurfaceView` HWC plane)—neither your app's CPU nor a screen-recording camera can touch the cash inside. `L3` has no armoured truck, so Hollywood studios refuse to ship `4K` gold bars and only hand over `480p` petty cash.

### 2 · The problem it solves
Production video apps hit three severe walls as soon as they move beyond public `720p` progressive `.mp4` test URLs:

| Real-world scenario | What fails with naive assumptions |
|---|---|
| **Streaming a `1080p` progressive `.mp4` (`6 Mbps`) to commuters** | Users on `1.5 Mbps` cellular freeze every `3 seconds` with zero fallback quality, while users who bounce after `10 seconds` on `5G` burn `40 MB` of metered cellular quota unnecessarily. |
| **Customer reports: *"Netflix/Our Paid Course plays in blurry 480p on my flagship phone"* or *"Screen is completely black with audio playing!"*** | Either the app rendered Widevine `L1` onto a **`TextureView`** (black video with working audio!), or the device's bootloader was unlocked / vendor `TEE` failed provisioning so `MediaDrm` downgraded `securityLevel` from **`L1` to `L3`**, triggering the license server's `480p SD` policy cap. |
| **User records a `30 s` `4K 60fps HDR10` (`~180 MB`) clip on Pixel/Galaxy and uploads it in chat** | Uploading raw `180 MB` fails on cellular timeouts, HDR10 `BT.2020 PQ` colors look washed-out gray on older SDR viewers, and bundling a native GPL `FFmpeg` `.so` bloats your APK by `~20–30 MB`, creates legal GPL copyleft risk, and breaks Android 15+ **16 KB page alignment** unless rebuilt from source. |

### 3 · Why it was designed this way
- **The forcing constraint:**
  1. **Network Variance (`100×` dynamic range):** A mobile radio swings from `150 Mbps` `5G` to `400 kbps` congested subway `LTE` within 5 seconds; only independent **IDR-aligned (`GOP`-closed) segments** allow switching bitrates with zero decoder artifacts.
  2. **Content Studio Threat Model:** On an open OS where users can gain `root` or attach `gdb`/`frida` to app memory, any decrypted `4K` frame sitting in normal userspace RAM can be dumped lossless. Only **hardware isolation (`ARM TrustZone` / Qualcomm `QSEE`) + protected memory (`GRALLOC_USAGE_PROTECTED`)** prevents userspace memory scraping.
- **The invariant:**
  1. **Segment Switch Invariant:** Every HLS/DASH video segment begins with an **`IDR` keyframe** (plus `init.mp4` codec configuration `SPS`/`PPS` in `fMP4`), making segment `k` of `480p` mathematically concatenated-decodable immediately after segment `k - 1` of `1080p` via `MediaCodec` adaptive playback (`FEATURE_AdaptivePlayback`).
  2. **Zero-Plaintext Userspace Invariant (Widevine `L1`):** Neither the decrypted AES content key, nor the decrypted H.264/HEVC elementary bitstream, nor the decoded YUV pixels **ever enter normal REE (Rich Execution Environment / Linux kernel + app) readable memory**.

### 4 · 🏗️ How it works internally

#### 1. HLS (`.m3u8`), MPEG-DASH (`.mpd`), Low-Latency Live & Offline Downloads
| Feature | **HLS (`media3-exoplayer-hls`)** | **MPEG-DASH (`media3-exoplayer-dash`)** |
|---|---|---|
| **Manifest format** | UTF-8 text: Multivariant playlist (`#EXT-X-STREAM-INF`) -> Media playlists (`#EXTINF`) | XML Media Presentation Description (`.mpd`: `Period` -> `AdaptationSet` -> `Representation`) |
| **Segment containers** | Modern **CMAF `fMP4` (`.m4s`)** or legacy `MPEG-TS (`.ts`)` | **CMAF `fMP4` (`.m4s`)** or `WebM` |
| **Low-Latency Live (`~2–3 s` lag)** | **LL-HLS** (`#EXT-X-PART` `200–500 ms` partial chunks + preload hints + blocking playlist reload) | **LL-DASH** (`availabilityTimeOffset` + HTTP `1.1`/`2` chunked transfer encoding CMAF chunks) |
| **Primary DRM scheme** | `CBCS` (AES-128 pattern encryption — allows **one single CMAF segment library on your CDN** to serve both Apple FairPlay on iOS and Google Widevine on Android!) | `CENC` (`AES-CTR`) or `CBCS` (`AES-CBC` pattern) with Widevine `PSSH` boxes |

> 💡 **CDN Cost Saver (`CMAF` + `CBCS`):** Historically, backends stored two complete copies of every movie on S3/CloudFront (`.ts` encrypted with FairPlay `CBCS` for iPhones, and `.m4s` encrypted with Widevine `CENC` for Android). Modern Android `MediaCodec` + Widevine fully supports **`CBCS` over `fMP4` (`CMAF`)** (`API 25+`), cutting CDN storage by `50%` and doubling CDN edge cache hit ratios!

For **Offline Downloads** (watching on an airplane), Media3 provides **`DownloadService` + `DownloadManager` + `DownloadHelper`**, which parses the HLS/DASH manifest, lets the user pick a specific resolution (`720p` vs `1080p`), downloads segments into the exact same **`SimpleCache`** used for streaming, and—for DRM content—fetches a persistent **Offline Widevine License (`OfflineLicenseHelper`)** storing key-set ID `byte[]` metadata alongside your local database entry!

For **Ad-Supported Streaming (`AVOD` / `FAST`)**, Client-Side Ad Insertion (`CSAI`) uses `androidx.media3:media3-exoplayer-ima` (`ImaAdsLoader` + `AdsMediaSource`) to request VAST/VMAP ad pods and dynamically splice content and ad timelines on a single `ExoPlayer` instance. For Server-Side Ad Insertion (`SSAI`)—where the CDN stitches ad segments directly into HLS (`#EXT-X-DATERANGE` / `SCTE-35`) or DASH (`EventStream`) manifests—`ExoPlayer` surfaces timed ad-break metadata through `Player.Listener.onMetadata` and manifest inspection while `ForwardingPlayer` restricts fast-forwarding across unskippable ad windows.

#### 2. Widevine DRM End-to-End Hardware Architecture (`L1` vs `L3`)

```mermaid
flowchart LR
    MAN["1. DASH/HLS Manifest (PSSH Box)"] --> EXO["2. ExoPlayer DefaultDrmSessionManager"]
    EXO -- "Challenge POST" --> LIC["3. Backend Widevine License Server"]
    LIC -- "Encrypted License" --> DRM["4. MediaDrm -> Hardware TEE (TrustZone)"]
    DRM -- "Protected Key Handle" --> SDEC["5. Secure MediaCodec (c2.*.decoder.secure)"]
    SDEC -- "GRALLOC_USAGE_PROTECTED" --> HWC["6. SurfaceView -> HWC Display Scanout"]
```

Compare what happens inside **`L1`** vs **`L3`** at runtime:

| Stage | **Widevine `L1` (Hardware TEE)** | **Widevine `L3` (Software Fallback)** |
|---|---|---|
| **Where keys live** | Provisioned factory keybox inside **SoC `TEE` (`TrustZone`)**; keys never touch Linux RAM | Obfuscated software Content Decryption Module (`CDM`) in userspace |
| **Decoder instance** | Secure hardware decoder (e.g., `c2.qti.hevc.decoder.secure`) | Standard non-secure hardware or software decoder (`c2.qti.hevc.decoder`) |
| **Output frame buffer** | Carveout **`GRALLOC_USAGE_PROTECTED`** physical memory | Normal `GraphicBuffer` memory |
| **Screenshots / `scrcpy` / `MediaProjection`** | **Blocked by hardware** (captures solid black rectangle) | Capturable unless app sets `WindowManager.LayoutParams.FLAG_SECURE` |
| **Typical studio resolution policy** | **`1080p FHD`, `4K UHD`, `HDR10` / `Dolby Vision`** | Capped by license server policy at **`480p` / `540p SD`** |

#### 3. Media3 `Transformer` (`androidx.media3:media3-transformer`)
When your app trims, crops, adds watermarks, scales `4K -> 1080p`, or tone-maps `HDR10 -> SDR` for social sharing/upload:
- **Fast Path (Transmuxing):** If you only trim clip start/end or rotate metadata (`90°`/`180°`) and the input codec already matches the target format, `Transformer` **skips decoding and re-encoding completely** (`setTransmuxVideo` / automatic transmux), copying compressed packets into `Mp4Muxer` in milliseconds with **zero quality loss**!
- **Full Hardware Pipeline:** When scaling or tone-mapping (`HDR_MODE_TONE_MAP_HDR_TO_SDR_USING_OPEN_GL` / `MediaCodec`), `Transformer` chains **Hardware `MediaCodec` Decoder -> GPU OpenGL ES Shader Pipeline -> Hardware `MediaCodec` Encoder -> `Mp4Muxer`** asynchronously off the UI thread, adding `< 400 KB` to your APK instead of a `25 MB` native FFmpeg binary.

### 5 · 💻 Example (`🔴 Buggy` vs `🟢 Production-Safe`) + 🔍 Dry-Run Trace

```kotlin
// fragment
// 🔴 BUGGY: Widevine DRM stream rendered on TextureView -> user hears audio over a BLACK SCREEN,
// and metered 5G network burns 4K @ 18 Mbps without cellular bitrate cap!
@Composable
fun BuggyDrmMoviePlayer(player: ExoPlayer, dashUrl: String, licenseUrl: String) {
    LaunchedEffect(dashUrl) {
        val drmItem = MediaItem.Builder()
            .setUri(dashUrl)
            .setDrmConfiguration(MediaItem.DrmConfiguration.Builder(C.WIDEVINE_UUID).setLicenseUri(licenseUrl).build())
            .build()
        player.setMediaItem(drmItem)
        player.prepare()
        player.play()
    }
    // BUG: SURFACE_TYPE_TEXTURE_VIEW cannot sample GRALLOC_USAGE_PROTECTED L1 buffers -> BLACK VIDEO!
    PlayerSurface(player = player, surfaceType = androidx.media3.ui.compose.SURFACE_TYPE_TEXTURE_VIEW)
}
```

```kotlin
// 🟢 PRODUCTION-SAFE:
// 1. Authenticated Widevine DRM MediaItem + Cellular Data Saver Cap + Live Low-Latency config
// 2. Media3 Transformer hardware 4K HDR -> 1080p SDR upload compressor
package com.example.media.streaming

import android.content.Context
import android.media.MediaDrm
import android.net.ConnectivityManager
import android.net.Uri
import android.os.Build
import android.os.Handler
import android.os.Looper
import androidx.annotation.OptIn
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.MimeTypes
import androidx.media3.common.util.UnstableApi
import androidx.media3.effect.Presentation
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.transformer.Composition
import androidx.media3.transformer.EditedMediaItem
import androidx.media3.transformer.EditedMediaItemSequence
import androidx.media3.transformer.Effects
import androidx.media3.transformer.ExportException
import androidx.media3.transformer.ExportResult
import androidx.media3.transformer.Transformer
import java.io.File
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.suspendCancellableCoroutine
import kotlinx.coroutines.withContext
import kotlin.coroutines.resume
import kotlin.coroutines.resumeWithException

/**
 * Queries hardware Widevine security level ("L1" vs "L3") for QoE diagnostics & troubleshooting.
 * MediaDrm only added AutoCloseable.close() in API 28; guard cleanup explicitly for minSdk = 26!
 */
fun queryWidevineSecurityLevel(): String =
    runCatching {
        val mediaDrm = MediaDrm(C.WIDEVINE_UUID)
        try {
            mediaDrm.getPropertyString("securityLevel") // Returns "L1", "L2", or "L3"
        } finally {
            if (Build.VERSION.SDK_INT >= 28) {
                mediaDrm.close()
            } else {
                @Suppress("DEPRECATION")
                mediaDrm.release()
            }
        }
    }.getOrDefault("UNSUPPORTED")

/**
 * Builds a Widevine-protected DASH MediaItem with bearer auth headers and Live target offset,
 * and applies automatic cellular data-saver caps when on a metered mobile network.
 */
fun ExoPlayer.prepareProtectedStream(
    context: Context,
    dashManifestUrl: String,
    licenseServerUrl: String,
    bearerToken: String,
    userPrefersDataSaverOnCellular: Boolean = true,
) {
    val connectivityManager = context.getSystemService(ConnectivityManager::class.java)
    val isMeteredCellular = connectivityManager?.isActiveNetworkMetered == true

    // 1. Cap bitrate & resolution on metered cellular networks if Data Saver is active
    trackSelectionParameters = trackSelectionParameters
        .buildUpon()
        .apply {
            if (isMeteredCellular && userPrefersDataSaverOnCellular) {
                setMaxVideoSize(854, 480)
                setMaxVideoBitrate(1_200_000) // 1.2 Mbps ceiling on metered data
            } else {
                clearVideoSizeConstraints()
                setMaxVideoBitrate(Int.MAX_VALUE)
            }
        }
        .build()

    // 2. Attach Widevine DRM config + multi-session support (required when adaptive SD/HD/audio
    //    tracks carry distinct PSSH boxes / separate license requests or use live key rotation!)
    val drmConfig = MediaItem.DrmConfiguration.Builder(C.WIDEVINE_UUID)
        .setLicenseUri(licenseServerUrl)
        .setLicenseRequestHeaders(mapOf("Authorization" to "Bearer $bearerToken"))
        .setMultiSession(true)
        .build()

    val mediaItem = MediaItem.Builder()
        .setUri(dashManifestUrl)
        .setMimeType(MimeTypes.APPLICATION_MPD)
        .setDrmConfiguration(drmConfig)
        .setLiveConfiguration(
            MediaItem.LiveConfiguration.Builder()
                .setTargetOffsetMs(3_000L) // Hold 3.0s behind live edge on LL-DASH
                .setMinPlaybackSpeed(0.97f)
                .setMaxPlaybackSpeed(1.03f)
                .build()
        )
        .build()

    // Remember: ALWAYS bind this player to SURFACE_TYPE_SURFACE_VIEW in UI!
    setMediaItem(mediaItem)
    prepare()
    play()
}

/**
 * Hardware-accelerated video upload pre-processor using Media3 Transformer:
 * Trims clip to [startMs..endMs], scales height to 1080p, tone-maps HDR -> SDR H.264 + AAC MP4.
 * Runs Builder + start() on Dispatchers.Main so Transformer always binds to the Main Looper!
 */
@OptIn(UnstableApi::class)
suspend fun compressClipForUpload(
    applicationContext: Context,
    inputVideoUri: Uri,
    outputMp4File: File,
    clipStartMs: Long,
    clipEndMs: Long,
): ExportResult = withContext(Dispatchers.Main) {
    suspendCancellableCoroutine { continuation ->
        val clippedItem = MediaItem.Builder()
            .setUri(inputVideoUri)
            .setClippingConfiguration(
                MediaItem.ClippingConfiguration.Builder()
                    .setStartPositionMs(clipStartMs)
                    .setEndPositionMs(clipEndMs)
                    .build()
            )
            .build()

        val editedMediaItem = EditedMediaItem.Builder(clippedItem)
            .setEffects(
                Effects(
                    /* audioProcessors = */ emptyList(),
                    /* videoEffects = */ listOf(Presentation.createForHeight(1080)),
                )
            )
            .build()

        // Composition.Builder requires an EditedMediaItemSequence (omit TRACK_TYPE_AUDIO for mute
        // clips, or use EditedMediaItemSequence.withAudioAndVideoFrom(...) / withVideoFrom(...) helpers).
        val sequence = EditedMediaItemSequence.Builder(
            setOf(C.TRACK_TYPE_AUDIO, C.TRACK_TYPE_VIDEO)
        )
            .addItem(editedMediaItem)
            .build()

        val composition = Composition.Builder(sequence)
            .setHdrMode(Composition.HDR_MODE_TONE_MAP_HDR_TO_SDR_USING_OPEN_GL)
            .build()

        val listener = object : Transformer.Listener {
            override fun onCompleted(composition: Composition, exportResult: ExportResult) {
                if (continuation.isActive) continuation.resume(exportResult)
            }

            override fun onError(
                composition: Composition,
                exportResult: ExportResult,
                exportException: ExportException,
            ) {
                if (continuation.isActive) continuation.resumeWithException(exportException)
            }
        }

        val transformer = Transformer.Builder(applicationContext)
            .setVideoMimeType(MimeTypes.VIDEO_H264) // Universal playback across iOS, Web & older Android
            .setAudioMimeType(MimeTypes.AUDIO_AAC)
            .addListener(listener)
            .build()

        transformer.start(composition, outputMp4File.absolutePath)

        continuation.invokeOnCancellation {
            Handler(Looper.getMainLooper()).post {
                transformer.cancel()
                outputMp4File.delete()
            }
        }
    }
}
```

#### 🔍 Step-by-Step Dry Run: Widevine `L1` Handshake & Multi-Session ABR Upshift (`SD -> 1080p HD`)

While a single `DrmSession` can decrypt multiple `KID`s when one shared `PSSH` box / single license response returns all keys together, many studios package **`480p SD` AdaptationSets (`PSSH_SD` -> `KID_SD`)** and **`1080p HD` AdaptationSets (`PSSH_HD` -> `KID_HD`)** with **separate `PSSH` initialization data / license requests** (or rotate keys live). Watch why **`setMultiSession(true)`** prevents mid-playback crashes in that topology:

| Step | Pipeline Event | `DefaultDrmSessionManager` & `TEE` Action | Decoder & Surface State | Why `setMultiSession(true)` & `SurfaceView` Are Mandatory |
|---:|---|---|---|---|
| **0** | `DashMediaSource` parses `.mpd` | Reads per-`AdaptationSet` Widevine `PSSH_SD` (`KID_SD`) & `PSSH_HD` (`KID_HD`) | `STATE_BUFFERING`; `SurfaceView` allocates protected layer | `ExoPlayer` sees separate encrypted `cenc`/`cbcs` `SchemeData` per track group. |
| **1** | Session 1 opens for initial `480p` fast-start track | `FrameworkMediaDrm` inside `TEE` signs `L1` device certificate + `PSSH_SD` challenge | `HttpMediaDrmCallback` POSTs challenge + `Bearer` header to `licenseServerUrl` | `TEE` proves to your backend that the device holds an unrevoked hardware `L1` keybox. |
| **2** | License response arrives (`180 ms`) | `provideKeyResponse()` loads decrypted key into `TEE` slot #1 (`KEY_SD`) | Opens **`c2.qti.avc.decoder.secure`** -> outputs `480p` frames to `GRALLOC_USAGE_PROTECTED` -> `SurfaceView` renders! | If UI used `TextureView`, GPU shader read of `GRALLOC_USAGE_PROTECTED` fails -> **black screen**! |
| **3** | `BandwidthMeter` measures `25 Mbps` Wi-Fi; `TrackSelector` upshifts to `1080p` (`PSSH_HD`) | **With `multiSession = true`:** Opens Session 2 (`PSSH_HD` license request) in parallel while Session 1 keeps decoding `480p`! (With `false`: fails with `MissingSchemeDataException` / `CryptoException: ERROR_KEY_NOT_LOADED`!) | `480p` plays smoothly with **zero freeze** while `KID_HD` license is fetched | Distinct per-track `PSSH` boxes or live key rotations require concurrent active `DrmSession`s across the segment boundary! |
| **4** | Next `IDR` segment boundary (`00:08.000`) | `c2.qti.avc.decoder.secure` switches `MediaCrypto` context to `KEY_HD` without dropping frames | Crisp `1080p` renders; `adb shell screencap` captures black while human eye sees `1080p` on display | Hardware `HWC` composites protected overlay strictly inside display controller silicon. |

### 6 · ⚠️ Caveats & gotchas
- **Forgetting `setMultiSession(true)` when adaptive tracks use separate `PSSH` boxes / license requests or key rotation** is a classic enterprise streaming bug: tests pass on single-license staging streams (even ones bundling multiple `KID`s into one license response), then fail in production with `MediaCodec$CryptoException` / `KEY_NOT_LOADED` the moment ABR upshifts from `480p` (`PSSH_SD`) to `1080p` (`PSSH_HD`) or crosses a live key-rotation boundary!
- **Clock skew breaks Widevine licenses:** `TEE` license expiration checks rely on secure time. If an offline tablet sat with a dead battery and its wall clock drifted to `1970` or `2020`, `MediaDrm` rejects valid licenses as expired (`ERROR_DRM_LICENSE_EXPIRED`). Include server time synchronization headers in your license proxy error UX.
- **`Transformer` threading rule:** Just like `ExoPlayer`, `Transformer.Builder.build()`, `transformer.start(...)`, `getProgress(...)`, and `cancel()` **must be called on a single `Looper` thread** (Main Thread by default); `Transformer` automatically runs all heavy decoding, OpenGL shader rendering, encoding, and muxing on internal background threads!
- **DRM `ResourceBusyException` & retries:** Some OEM `TEE` implementations only support `2–4` simultaneous `MediaDrm` sessions across the device. Always release `ExoPlayer` promptly so `DefaultDrmSessionManager` closes native `MediaDrm` handles after its default keepalive (`300 s`, configurable via `setSessionKeepaliveMs`).

### 7 · 🧠 Misconceptions
- *"Adding `FLAG_SECURE` to my Window enables Widevine `L1`."* No: `FLAG_SECURE` instructs `WindowManager`/`SurfaceFlinger` to block screenshots of your UI window, which protects UI text or `L3` frames from casual `screencap`, **but `Widevine L1` requires hardware `TEE` + `.secure` `MediaCodec` + `SurfaceView`**. Conversely, `SurfaceView` with a `.secure` decoder automatically sets its own protected surface flag for the video plane.
- *"I need FFmpeg on Android just to trim a video or resize `4K` to `1080p`."* Not anymore: `androidx.media3:media3-transformer` handles trimming, concatenation, audio mixing, overlays/watermarks (`OverlayEffect`), resolution scaling, and HDR-to-SDR tone-mapping via hardware `MediaCodec`s at a fraction of the battery draw and APK size. Keep FFmpeg strictly for exotic legacy codecs (e.g., `WMV`, `AC-3` without hardware license, or niche broadcast containers) that `MediaCodec` + Media3 extractors do not cover.

### 8 · ✅❌ Pros & cons

| Choice | ✅ Gain | ❌ Cost |
|---|---|---|
| **HLS/DASH (`CMAF fMP4` + `CBCS`) over Progressive MP4** | Instant start, smooth ABR across Wi-Fi/LTE transitions, single unified CDN library for Android + iOS + Web | Requires server-side packaging pipeline (`Shaka Packager` / AWS MediaConvert / FFmpeg HLS muxer) |
| **Widevine `L1` Hardware DRM** | Unlocks studio licensing for `1080p`/`4K HDR`; immune to userspace memory dumping | Requires licensed Widevine server proxy; strictly mandates `SurfaceView`; `~1–3%` of field devices suffer broken OEM `TEE` state requiring automatic `L3` fallback |
| **Media3 `Transformer` over bundled `FFmpeg`** | Zero GPL licensing risk, `< 400 KB` binary cost, `3–8×` lower battery via hardware ASIC encode, native 16 KB page compatibility | Output quality/bitrate control depends on the user's device hardware encoder (`c2.qti.avc.encoder` vs budget SoC encoders) |

### 9 · 🎯 When to use / avoid

| Requirement | Best Choice |
|---|---|
| **Long-form VOD (`> 60 s`), live events, cellular resilience** | **DASH (`.mpd`) or HLS (`.m3u8`)** with `2–4 s` `CMAF` segments. |
| **Short user-generated clips (`< 15 s`) with simple CDN setup** | Progressive `.mp4` encoded with **`-movflags +faststart`** (`moov` atom at byte 0) + `SimpleCache` range prefetching; upgrade to HLS once scale justifies multi-bitrate transcoding. |
| **Paid movies, sports rights, enterprise training protection** | **Widevine DRM** (`C.WIDEVINE_UUID`, `setMultiSession(true)`, `SurfaceView`) + server-side `L3` fallback policy rather than hard blocking `L3` phones. |
| **Client-side camera clip compression / trim / watermark before upload** | **Media3 `Transformer`** (`H.264` + `AAC`, `1080p` or `720p`, HDR->SDR OpenGL tone-mapping). |

### 10 · 🔍 How to observe it
- **Check a device's Widevine `L1`/`L3` level & HDCP state via ADB:**
  `adb shell dumpsys media.drm` prints the active `clearkey` and `widevine` HAL plugins, `securityLevel` (`L1`/`L3`), max HDCP version, and open session counts!
- **Verify `.mp4` `faststart` (`moov` before `mdat`) in CI or backend:**
  Run `ffprobe -v trace sample.mp4 2>&1 | grep -E "type:'(moov|mdat)'"`—`moov` **must appear above `mdat`**, or progressive Android clients will issue extra round-trip HTTP `Range` requests to the end of the file before playing frame 1.
- **Inspect `Transformer` hardware vs software path:** Check `ExportResult.videoEncoderName` and `ExportResult.optimizationResult` (confirms whether fast transmuxing kicked in or which hardware encoder ran).

### 11 · 📚 References
- [Media3 Digital Rights Management (Widevine DRM)](https://developer.android.com/media/media3/exoplayer/drm) — `DrmConfiguration`, `multiSession`, and offline licenses.
- [Media3 Adaptive Streaming (DASH & HLS) & Live Playback](https://developer.android.com/media/media3/exoplayer/live-streaming) — `LiveConfiguration`, target offset, and playback-speed catch-up.
- [Media3 `Transformer` Overview & HDR Tone-Mapping](https://developer.android.com/media/media3/transformer/overview) — hardware transcoding, clipping, effects, and transmux optimizations.
- [AOSP DRM & `MediaCodec` Architecture](https://source.android.com/docs/core/media/drm) — `MediaDrm`, HAL plugins, and `TEE` secure buffer flow.

---

## 🧩 Design patterns in play

Media3 (`ExoPlayer` + `MediaSession`) is one of the cleanest real-world showcases of Gang of Four patterns in the entire Android ecosystem—every extension point uses composition rather than brittle inheritance:

```mermaid
classDiagram
    class Player
    Player : +play()
    Player : +pause()
    Player : +seekTo(positionMs)
    class ExoPlayerImpl
    class MediaController
    class ForwardingPlayer
    class DataSource
    DataSource : +open(DataSpec)
    DataSource : +read(buffer)
    class CacheDataSource
    class OkHttpDataSource
    Player <|.. ExoPlayerImpl : in-process engine
    Player <|.. MediaController : Binder IPC Proxy
    Player <|.. ForwardingPlayer : Decorator
    DataSource <|.. OkHttpDataSource : network leaf
    DataSource <|.. CacheDataSource : Decorator + SimpleCache
    CacheDataSource --> OkHttpDataSource : wraps upstream
```

| Media3 / Platform Component | Pattern (Cross-Linked to [Android Design Patterns](https://github.com/sachin2dehury/android-design-patterns/blob/main/README.md)) | Why it qualifies & what it unlocks |
|---|---|---|
| **`androidx.media3.common.Player` + `ExoPlayer.Builder`** | [Facade](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) & [Builder](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) ✅ canonical | Hides demuxers, `SampleQueue` allocators, `MediaClock` synchronization, and `MediaCodec` buffer loops behind a concise transport interface assembled via fluent builder defaults. |
| **`MediaPlayer` & `ExoPlayer` (`STATE_IDLE`..`STATE_ENDED`)** | [State](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | `MediaPlayer` enforces rigid per-state transition tables (throwing on invalid edges); `ExoPlayer` factors state orthogonally (`playbackState × playWhenReady`) so commands remain valid in any state. |
| **`TrackSelector`, `LoadControl` & `BandwidthMeter`** | [Strategy](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | `ExoPlayerImplInternal` never hardcodes ABR math or watermark policy; it queries injected `TrackSelector` and `LoadControl` strategies on each playback loop tick. |
| **`CacheDataSource` wrapping `OkHttpDataSource` (and `ForwardingPlayer` wrapping `Player`)** | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | `CacheDataSource` implements `DataSource` and wraps an upstream `DataSource`, transparently serving cached byte ranges from `SimpleCache` and forwarding cache misses to `OkHttpDataSource`. Likewise, `ForwardingPlayer` intercepts/restricts specific `Player` commands (e.g., disabling `seekForward` during an unskippable ad!). |
| **`DefaultAllocator` (`64 KB` `Allocation` blocks in `SampleQueue`) & Shared `ExoPlayer` Pool** | [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) ✅ canonical | Recycles fixed `64 KB` byte arrays across hours of streaming to eliminate ART GC pauses, and pools scarce hardware `MediaCodec` instances across scrolling feed items. |
| **`MediaController` <-> Binder <-> `MediaSession`** | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) & [Mediator](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | `MediaController` implements the local `Player` interface while marshalling commands across Binder to `MediaSession`, which mediates competing inputs from your Compose UI, Lock Screen, Wear OS, and Bluetooth headset. |

---

## 🎤 Senior-level questions

### Mid-Level Foundations (`Q1–Q4`)

- **Q1 · A junior teammate says *"Our `.mp4` plays on a Pixel 9 but fails with video track unsupported on an older budget phone—doesn't Android support `.mp4`?"* Explain why and how `ExoPlayer` handles it.**
  **A.** `.mp4` (`ISO BMFF`) is only the **container box**, not the **codec** compressing the frames inside. If the backend encoded `.mp4` with `AV1` or `HEVC Main 10` (`10-bit`), a budget SoC may lack a hardware `MediaCodec` for that profile/level. When served via **HLS/DASH** with a multi-codec ladder (`AV1` + `HEVC` + baseline `H.264`), `ExoPlayer`'s `DefaultTrackSelector` queries `MediaCodecList` on the device and automatically selects the highest-efficiency track the phone's hardware actually decodes.

- **Q2 · How do `android.media.MediaPlayer`'s two failure modes—`Error (-38, 0)` vs synchronous `IllegalStateException`—differ in native `android_media_MediaPlayer.cpp`, and how did `ExoPlayer` eliminate both?**
  **A.** In `android_media_MediaPlayer.cpp`, calling transport/query methods like `start()`, `seekTo()`, `pause()`, or `getDuration()` in an invalid state (such as `Initialized` or while `prepareAsync()` is still in `Preparing`) transitions `MediaPlayer` to the **`Error` state (`error (-38, 0)`)** and invokes `OnErrorListener`—and if no `OnErrorListener` is set or it returns `false`, `MediaPlayer` **spuriously fires `OnCompletionListener`**! Meanwhile, **synchronous `IllegalStateException`** is thrown when calling `setDataSource()` outside `Idle`, calling `prepare()`/`prepareAsync()` in an invalid state (twice or after `start()`), or **calling any method after `release()`** (the #1 lifecycle crash, mitigated in legacy code by nulling the reference on `release()` and returning `true` from `OnErrorListener`). `ExoPlayer` eliminates that entire tangle by separating **buffer readiness (`playbackState`: `IDLE`, `BUFFERING`, `READY`, `ENDED`)** from **user intent (`playWhenReady: Boolean`)** with local Main-Looper masking state—so calling `seekTo()` and `play()` before `prepare()` finishes simply queues the target timestamp and starts once buffers cross `bufferForPlaybackMs`.

- **Q3 · Why does `ExoPlayer` throw `Player is accessed on the wrong thread` when queried from `Dispatchers.IO`, and does calling `ExoPlayer` on the Main Thread cause UI jank?**
  **A.** `ExoPlayerImpl` confines all public state reads and mutations to a single `applicationLooper` (Main Thread by default) so listeners and UI state never suffer lock contention, race conditions, or AB-BA mutex deadlocks. It does **not** cause UI jank because `ExoPlayerImpl` performs zero I/O or decoding—it merely updates lightweight in-memory fields and posts an asynchronous message to `ExoPlayerImplInternal`'s background `ExoPlayer:Playback` `HandlerThread`, while network reads (`Loader`), demuxing, and `MediaCodec` rendering run entirely off the Main Thread.

- **Q4 · Why should you pause visible video playback in `ON_STOP` instead of `ON_PAUSE`, even on Android 10+ (`API 29+`) where split-screen supports multi-resume?**
  **A.** While `API 29+` **multi-resume** keeps visible split-screen and desktop-windowed Activities `RESUMED`, `ON_PAUSE` **still fires while your video remains 100% visible** whenever the Activity enters **Picture-in-Picture (`PiP`)** (which runs in the `PAUSED`/`STARTED` state across all API levels), when a **translucent dialog/sheet** (permission prompt, share sheet) opens on top, or when unfocused in **`API 24–28` split-screen**. Pausing in `ON_STOP` (while saving manual pause intent via `playWhenReady` and resuming in `ON_START`) pauses video *only* when the window actually stops being visible.

### Senior Internals (`Q5–Q9`)

- **Q5 · Walk through `SurfaceView` vs `TextureView` at the `SurfaceFlinger` / GPU level. Why does Widevine `L1` DRM render a black screen on `TextureView`?**
  **A.** `SurfaceView` owns a separate `BLASTBufferQueue` layer punched through the app window (`PorterDuff.Mode.CLEAR`), allowing `MediaCodec` to queue decoded `GraphicBuffer`s straight to **`SurfaceFlinger`'s Hardware Composer (`HWC`) overlay plane** with zero app GPU copies. `TextureView` wraps a `SurfaceTexture` sampled by your app's non-secure OpenGL/Vulkan `RenderThread` shader on every frame before compositing into the UI buffer. Under Widevine `L1`, `c2.*.decoder.secure` writes frames into hardware-isolated `GRALLOC_USAGE_PROTECTED` memory that neither the CPU nor untrusted app GPU contexts are permitted to read—so `TextureView` samples zeroes/black while `AudioTrack` keeps playing audio.

- **Q6 · Why does `DefaultLoadControl` define BOTH `bufferForPlaybackMs` (`2.5 s`) and `bufferForPlaybackAfterRebufferMs` (`5.0 s`)?**
  **A.** **Hysteresis against stall oscillation.** On initial start or explicit seek, `2.5 s` minimizes **Time To First Frame (`TTFF`)** under the optimistic assumption that throughput matches or exceeds the chosen track's bitrate. Once an unplanned mid-stream buffer underrun occurs, the network has *proven* its current throughput fell below playback consumption rate; requiring `5.0 s` before resuming gives `BandwidthMeter` + `AdaptiveTrackSelection` enough cushion to downshift bitrates and prevents rapid 500 ms play-freeze-play thrashing.

- **Q7 · How does `ExoPlayer` keep video and audio lip-synced over a 2-hour movie without drifting?**
  **A.** A Crystal oscillator driving the audio DAC (`48,000 Hz`) and the system monotonic clock (`SystemClock.elapsedRealtime()`) drift slightly over hours. Whenever audio is present, `MediaCodecAudioRenderer` acts as the **Master `MediaClock`**, deriving exact media time from `AudioTrack.getTimestamp()` (actual hardware frames played out to speakers minus audio latency). On every `doSomeWork()` tick, `MediaCodecVideoRenderer` compares each decoded video frame's `PTS` against that audio master clock—passing exact nanosecond presentation timestamps to `MediaCodec.releaseOutputBuffer(index, releaseTimeNs)` and dropping late video frames if decoding lags behind audio.

- **Q8 · Why does a podcast app need `C.AUDIO_CONTENT_TYPE_SPEECH` while a music app uses `C.AUDIO_CONTENT_TYPE_MUSIC` when `handleAudioFocus = true`?**
  **A.** When a navigation or assistant app requests transient duckable focus (`AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK`), lowering background music volume to `20%` (`CONTENT_TYPE_MUSIC`) preserves pleasant ambiance. Lowering a podcast host's voice to `20%` underneath spoken turn-by-turn directions (`CONTENT_TYPE_SPEECH`) causes two people to talk at once and forces the user to manually rewind `15 s`. Setting `AUDIO_CONTENT_TYPE_SPEECH` instructs `ExoPlayer`'s `AudioFocusManager` to **pause automatically on duck requests** and resume at the exact syllable when navigation speech ends.

- **Q9 · Why does seeking to `01:14:07` in a video sometimes feel instantaneous (`30 ms`) and on another stream take `700 ms`, even when both segments are already cached locally?**
  **A.** **GOP (Group of Pictures) length / `IDR` keyframe spacing and `SeekParameters`.** `P-frames` and `B-frames` store motion deltas relative to prior reference frames, so `MediaCodec` cannot decode `01:14:07` directly unless an `IDR` keyframe sits right there. If the encoder placed keyframes `10 s` apart (`01:14:00`), **exact seeking (`SeekParameters.EXACT`, default)** must silently decode `7 seconds` (`210–420` frames!) from `01:14:00` up to `01:14:07` before rendering. For fast scrubbing previews or long videos with sparse keyframes, setting `player.setSeekParameters(SeekParameters.CLOSEST_SYNC)` snaps immediately to the nearest keyframe in `< 30 ms`.

### Staff Architecture & System Design (`Q10–Q12`)

- **Q10 · Production telemetry shows `MediaCodec$CryptoException: ERROR_KEY_NOT_LOADED` (`missing key`) 8 seconds into playback only for users on fast Wi-Fi watching DRM content. Diagnose the root cause.**
  **A.** Adaptive tracks with separate `PSSH` boxes / separate license requests (or key rotation) without `setMultiSession(true)`. Playback started at `480p SD` (`PSSH_SD` -> `KID_SD` license loaded into a single `DrmSession`), `BandwidthMeter` measured fast Wi-Fi over the first two `4 s` segments, and `AdaptiveTrackSelection` upshifted at `00:08` to `1080p HD`, whose `AdaptationSet` carries **distinct `PSSH_HD` initialization data requiring its own license session** (unlike single-license manifests that return all `KID`s in one keybag). With default `multiSession = false`, `DefaultDrmSessionManager` maintains only one session and cannot open a second session for `PSSH_HD` while `KID_SD` finishes rendering. Enabling `.setMultiSession(true)` in `MediaItem.DrmConfiguration.Builder` fixes it immediately.

- **Q11 · Your team wants to bundle `ffmpeg-kit` / native `libffmpeg.so` solely to trim user-selected gallery clips to `30 s` and shrink `4K` to `1080p` before uploading. How do you evaluate and push back as a Staff Engineer?**
  **A.** Reject bundling FFmpeg for standard MP4/MOV camera clips on four concrete grounds:
  1. **Binary bloat:** Adds `~15–30 MB` per ABI to download size.
  2. **16 KB Page Size & Maintenance:** Prebuilt native `.so` archives frequently fail Android 15+ Play Store **16 KB ELF segment alignment** checks (`Ch. 29`), and archived wrappers (`ffmpeg-kit` was officially retired) leave CVE & NDK maintenance on your team.
  3. **Licensing:** Enabling `libx264` triggers **GPLv2+** copyleft obligations across linked binaries.
  4. **Battery & Speed:** Software CPU encoding burns `3–8×` more battery and triggers thermal throttling compared to the SoC's dedicated hardware video encoder.
  Replace it with **`androidx.media3:media3-transformer`** (`ClippingConfiguration` + `Presentation.createForHeight(1080)` + `HDR_MODE_TONE_MAP_HDR_TO_SDR_USING_OPEN_GL`), which uses hardware `MediaCodec` silicon, transmuxes lossless cuts without re-encoding, and adds `< 400 KB`.

- **Q12 · System Design: Design an Instagram Reels / TikTok short-form vertical video feed on Android (`0 ms`-feel start, zero `MediaCodec` crashes, offline/subway resilience, metered data friendliness, and QoE observability).**
  **A.** Structure the design across **five concrete layers**:
  1. **Wire & Media Format Contract (Backend Collaboration):** Serve `CMAF fMP4` HLS/DASH with `2 s` `IDR`-aligned segments (or faststart progressive MP4s for `< 10 s` clips) across a `360p` / `540p` / `720p` / `1080p` `HEVC` + `H.264` ladder, plus a tiny `WebP`/`AVIF` **exact Frame-0 poster URL** (`~15 KB`) embedded in the feed JSON API response.
  2. **Storage & Prefetch Pipeline (`0` Decoders Used):** Maintain **one `@Singleton` `SimpleCache`** (`200–300 MB` `LeastRecentlyUsedCacheEvictor` + `StandaloneDatabaseProvider`) backed by your singleton `OkHttpClient` (or `Cronet` QUIC engine). A scroll-aware **Preload Coordinator** (`DefaultPreloadManager` or prioritized `CacheWriter` queue) cancels stale lookaheads on fast flings and prefetches the first `2–3 seconds` (`~500 KB – 1.5 MB`) of `settledPage + 1` and `settledPage + 2` onto flash storage—giving subway/elevator riders 2–3 instant videos ahead.
  3. **Decoder & Surface Management:** Never create `ExoPlayer` per item. Use **1 shared `ExoPlayer`** (or a `2`-player ping-pong pool gated by `CodecCapabilities.maxSupportedInstances > 6` and `ActivityManager.isLowRamDevice == false`), bound strictly to `settledPage`'s `PlayerSurface(SURFACE_TYPE_SURFACE_VIEW)`. Keep the Frame-0 `AsyncImage` poster visible while `loadedMediaId != reel.id || rememberPresentationState(player).coverSurface` (`onRenderedFirstFrame`) so neither Page `N`'s old frame nor a black frame ever flashes.
  4. **Network & Lifecycle Hygiene:** Cap `DefaultLoadControl` `maxBufferMs` to `12_000 ms` (so abandoning a 60 s Reel at second 2 never downloads the remaining 58 s!), cap `maxVideoBitrate` on `ConnectivityManager.isActiveNetworkMetered`, pause in `ON_STOP` (supporting PiP, translucent sheets, and multi-window), apply `Modifier.keepScreenOn()` while playing, and support mute/unmute state synchronized with `AudioFocus`.
  5. **QoE Telemetry:** Log **TTFF (`p50 < 150 ms`, `p95 < 400 ms`)**, **Cache Hit Ratio on Byte 0 (`target > 85%` on `N+1` swipes)**, **Rebuffer Ratio (`< 0.5%`)**, **`onDroppedVideoFrames`**, and **`ExoPlaybackException` error codes bucketed by `Build.MODEL` + decoder name** to catch buggy vendor hardware codecs and blocklist/fallback per model remotely.

---

## ✅ Best practices checklist

- 🔴 **Never instantiate one `ExoPlayer` per `LazyColumn` or `VerticalPager` item**; hardware `MediaCodec` decoders are a scarce OS-wide resource (`~4–16` total)—share a single `ExoPlayer` (or strictly bounded 2-player pool) across the feed.
- 🔴 **Always invoke `ExoPlayer` and `Transformer` methods on their single `applicationLooper` (Main Thread)**; hop with `withContext(Dispatchers.Main.immediate)` before reading `currentPosition` or calling `pause()`/`release()` from background coroutines.
- 🔴 **Always call `player.release()`** in `DisposableEffect.onDispose`, `ViewModel.onCleared()`, or `MediaSessionService.onDestroy()`—`player.stop()` alone does **not** release hardware `MediaCodec` instances or `PlaybackThread`!
- 🔴 **Use `SurfaceView` (`SURFACE_TYPE_SURFACE_VIEW`), never `TextureView`, for standard and DRM video**; `TextureView` breaks Widevine `L1` protected buffers (black screen), drops HDR headroom, and burns extra GPU battery on every frame.
- 🔴 **Construct at most ONE `SimpleCache` instance per directory per process (`@Singleton`)**; opening a second `SimpleCache` on the same folder crashes immediately with `IllegalStateException`.
- 🔴 **Declare `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `WAKE_LOCK`, `android:foregroundServiceType="mediaPlayback"`, and `MediaButtonReceiver`** on every `MediaSessionService` targeting Android 14+ (API 34+), set **`ExoPlayer.Builder.setWakeMode(C.WAKE_MODE_NETWORK)`** so streaming never stalls when the screen turns off, and release every UI `MediaController` via `MediaController.releaseFuture(future)`.
- 🔴 **Set `setMultiSession(true)` on `MediaItem.DrmConfiguration`** whenever adaptive `SD`/`HD`/audio tracks carry distinct `PSSH` boxes / separate license requests or use live key rotation.
- 🟠 **Pause visible video in `ON_STOP` and resume in `ON_START`—never in `ON_PAUSE`**—preserving manual user pause (`playWhenReady`) so Picture-in-Picture, translucent dialogs, and `API 24–28` split-screen keep playing smoothly while visible.
- 🟠 **Enable both `setAudioAttributes(attrs, /* handleAudioFocus = */ true)` and `setHandleAudioBecomingNoisy(true)`**, choosing `C.AUDIO_CONTENT_TYPE_SPEECH` for podcasts/audiobooks (auto-pause on Maps prompts) and `C.AUDIO_CONTENT_TYPE_MUSIC` for music (auto-duck).
- 🟠 **Share your app's singleton `OkHttpClient` via `OkHttpDataSource.Factory`** (or `CronetDataSource.Factory` for HTTP/3 QUIC) rather than spawning an isolated default HTTP stack inside `ExoPlayer`.
- 🟠 **Keep `loadedMediaId != item.id || rememberPresentationState(player).coverSurface` (or `PlayerView` shutter) backed by a Frame-0 poster thumbnail** so switching `MediaItem`s or surfaces never flashes black or leaks the previous video's last frame for 1 VSYNC.
- 🟠 **Align all `androidx.media3:media3-*` artifacts to the exact same version** in `libs.versions.toml` to prevent runtime `NoSuchMethodError` across internal Media3 module boundaries.
- 🟠 **Encode progressive `.mp4` files with `-movflags +faststart` (`moov` atom at the start of the file)**, and prefer `CMAF fMP4` HLS/DASH with `CBCS` encryption for multi-platform VOD/Live streaming.
- 🟠 **Cap `maxBufferMs` (`10–15 s` for short feeds, `30–50 s` for VOD) and apply `TrackSelectionParameters` bitrate caps on metered cellular networks** so abandoned streams do not waste user data plans.
- 🟠 **Use `SoundPool.Builder` for `< 1 s` UI/game sound effects (`< 1 MB` decoded PCM)** instead of spinning up `ExoPlayer` or `MediaPlayer` per tap.
- 🟠 **Use `androidx.media3:media3-transformer` for client-side video trimming, scaling, and HDR-to-SDR tone-mapping** before upload rather than bundling heavy, GPL-encumbered native FFmpeg `.so` binaries.
- 🟢 **Poll `player.currentPosition` for UI scrub bars only while `player.isPlaying == true` at `200–500 ms` intervals**, isolating the slider state inside a leaf composable so the video surface parent never recomposes.
- 🟢 **Attach `EventLogger()` in debug builds and custom `AnalyticsListener` QoE metrics in production** (`TTFF`, rebuffer ratio, `onDroppedVideoFrames`, `Widevine securityLevel`, and codec name).
- 🟢 **Verify hardware overlay scanout (`DEVICE` vs `CLIENT` in `adb shell dumpsys SurfaceFlinger`)** and active decoder counts (`adb shell dumpsys media.player`) on physical mid-range devices before shipping feed changes.
- 🟢 **Gracefully handle Widevine `L3` devices** on your license backend (serving `480p/540p SD` with `FLAG_SECURE`) rather than hard-crashing playback when an OEM firmware downgrades `TEE` security level.

---

**Previous:** [← 27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md) · **Index:** [README](README.md) · **Next:** [29 · NDK, JNI, Native C++ & 16 KB Memory Pages →](29-ndk-jni-native-and-16kb-pages.md)
