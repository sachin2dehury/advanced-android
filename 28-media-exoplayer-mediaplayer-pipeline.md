# 28 · Media Playback, ExoPlayer (Media3) & MediaPlayer

> A video on a server is a long row of bytes. A screen wants a new picture every 33 milliseconds, with sound that matches the lips. This chapter follows one video from its URL to the pixels, names each part of the player when you need it, and then uses those parts to find out why a video stutters.

You need Kotlin and coroutines (chapters [01](01-kotlin-language-deep-dive.md) and [03](03-coroutines-and-flow.md)), the Activity lifecycle ([07](07-lifecycle-viewmodel-navigation.md)) and basic Compose ([04](04-compose-internals-and-state.md)). Background playback also uses services ([06](06-app-components-manifest-resources.md)). You need no knowledge of video.

1. **Start here:** [play one video, follow it to the screen, then diagnose one that stutters](#-beginner-mental-model--60-second-intuition).
2. **The player:** [ExoPlayer internals & threading](#exoplayer-media3-internals--renderers-trackselector-loadcontrol--threading) · [Surfaces, Compose & short-video feeds](#video-surfaces-compose-integration--short-form-video-feeds-reels-architecture)
3. **Outside the screen:** [Background playback & audio focus](#background-playback-mediasessionservice-mediacontroller--audio-focus)
4. **Professional streaming:** [HLS/DASH, DRM & Transformer](#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer)
5. **Other tools:** [`MediaPlayer`, `SoundPool` & AAudio](#legacy-mediaplayer-vs-jetpack-media3-exoplayer-vs-soundpool--aaudio)

For looking things up later: [Exercises](#exercises) · [Precise definitions](#precise-definitions) · [Design patterns](#-design-patterns-in-play) · [Senior questions](#-senior-level-questions) · [Checklist](#-best-practices-checklist)

**On a first reading**, do part 1 and try exercises 1 to 3. That is enough to put a video in an app and to say what is wrong when it misbehaves. Then read the topic your app needs: part 3 for music or podcasts, the feed section for short videos, part 4 for paid films. In each, leave "How it works internally" for a second visit.

Checked in December 2026 against **Media3 1.11.2**, the current stable release, and the documentation for Android 17. The complete Android samples were compiled with Kotlin 2.5.0 against that release and the API 37 SDK, and checked against the documentation and the library source. They were not run on a device for this edition.

---

## 🌱 Beginner Mental Model & 60-Second Intuition

### Play one video

You are building an app for a cookery school. A lesson is a ten-second clip at `https://example.com/lesson.mp4` (put the address of a video of your own there). Android's library for playing it is **Media3**, and the player inside it is called **ExoPlayer**. Add two parts of the library, always with the same version number, and the helper that tells a composable when its screen is visible:

```kotlin
// build.gradle.kts of the app module
dependencies {
    implementation("androidx.media3:media3-exoplayer:1.11.2")
    implementation("androidx.media3:media3-ui-compose:1.11.2")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.11.1")  // LifecycleStartEffect
}
```

The app downloads from the network, so its manifest needs `<uses-permission android:name="android.permission.INTERNET" />`. Then:

```kotlin
@androidx.annotation.OptIn(UnstableApi::class)
@Composable
fun LessonVideo(url: String) {
    val context = LocalContext.current
    val player = remember(url) {
        ExoPlayer.Builder(context).build().apply {
            setMediaItem(MediaItem.fromUri(url))   // what to play
            playWhenReady = true                   // start as soon as you can
            prepare()                              // begin loading
        }
    }
    DisposableEffect(player) {
        onDispose { player.release() }             // gone for good: give everything back
    }
    LifecycleStartEffect(player) {
        player.play()
        onStopOrDispose { player.pause() }         // not visible: be quiet
    }
    ContentFrame(player, Modifier.fillMaxWidth().aspectRatio(16f / 9f))
}
```

`ContentFrame` is Media3's composable for showing the picture. It is black until the first picture is ready. (`UnstableApi` on a Media3 class means that its signature may change between versions. It does not mean that it is unreliable.)

Compose cleans up effects in the reverse of the order in which they were written, so `pause()` runs before `release()`.

You should see a black rectangle, then after a moment the clip, with sound. There are no buttons; the library `media3-ui-compose-material3` has a ready-made `Player` composable with controls, captions and error messages.

The line people forget is `release()`. Playing a video borrows a piece of hardware that the whole phone shares, and Kotlin's garbage collector does not return it in time. Forget it on a few screens and some later video fails to start.

### From the URL to the pixels

Between `prepare()` and the first picture, seven things happen. Each exists because something would go wrong without it.

**1. Bytes arrive.** The player opens the URL and reads. The part that reads is a **data source**. It could equally read a file on the phone or a disk cache; the rest of the player does not care.

**2. The file is taken apart.** An `.mp4` file is a **container**: a wrapper that holds several streams, called **tracks**, and an index. Our clip has one video track and one audio track, stored in small alternating pieces so that both can be read as the file downloads. The index says where each piece is and at what moment it belongs. The part that reads the container and separates the tracks is the **extractor**, also called a *demuxer*.

If the index sits at the end of the file, the player must fetch the end before it can show the beginning. That is why video for the web is written with its index first ("fast start").

**3. The pictures are still compressed.** Here is the size of the problem. One picture is 1920 × 1080 pixels, and video normally spends 1.5 bytes on a pixel. At 30 pictures a second:

```text
1920 × 1080 × 1.5 × 30 = 93,312,000 bytes, about 93 MB for every second
10 seconds             = about 933 MB
the file we download   = 5 megabits per second × 10 s ÷ 8 = 6.25 MB
```

The file is about 150 times smaller than the pictures in it. (Networks count in *bits*, files in *bytes*, and a byte is 8 bits. "5 Mbps" is 5 million bits a second.)

The method that shrinks and restores them is a **codec**; `H.264`, `HEVC` and `AV1` are common ones for video, `AAC` and `Opus` for sound. A codec saves space by storing one complete picture, a **keyframe**, and then for the next pictures mostly the changes. That has a consequence you will meet again: you cannot start in the middle. To show second 8, the decoder must go back to the last keyframe before it and work forward.

So `.mp4` tells you the wrapper and not the codec. "Our MP4 plays on my phone but not on his" usually means that his phone has no decoder for the codec inside.

**4. A decoder restores the pictures.** Doing this on the ordinary processor would drain the battery, so phones have a dedicated circuit for it. Android offers it to apps through a class called **`MediaCodec`**. The circuit can serve only a limited number of videos at once, for all apps together. This is the borrowed hardware that `release()` gives back.

**5. Something waits in between.** The network delivers in bursts and the decoder consumes steadily. Between them the player keeps downloaded, still compressed media in memory. That store is the **buffer**, and it is measured in seconds of video. The player starts when 1 second is buffered, aims to hold 50 seconds, and if the buffer ever runs empty, waits for 2 seconds before it goes on. The rules live in a part called **`LoadControl`**.

On an 8 Mbps connection our 5 Mbps clip needs `1 s × 5 ÷ 8 ≈ 0.6 s` to collect that first second. That, plus connecting and opening the decoder, is the black moment you saw.

**6. Every picture has an appointment.** Each decoded picture carries a time, its **presentation timestamp**. The sound plays at the speed of the speaker hardware, and the player follows the *sound* as its clock: it holds a picture that is early and throws away one that is too late. Ears notice a gap in sound at once, while a single missing picture goes unseen.

**7. The picture reaches the glass.** The decoder writes into a **`Surface`**, a queue of picture buffers that something else shows. With `SurfaceView`, which `ContentFrame` uses, the system's display hardware can take those buffers directly, and your app's drawing code never touches them.

```mermaid
flowchart LR
    URL["URL"] --> DS["Data source<br/>reads bytes"]
    DS --> EX["Extractor<br/>separates tracks"]
    EX --> BUF["Buffer<br/>seconds of compressed media"]
    BUF --> VD["Video decoder<br/>pictures"]
    BUF --> AD["Audio decoder<br/>sound samples"]
    VD --> SF["Surface<br/>screen"]
    AD --> SP["AudioTrack<br/>speaker"]
    SP -. "clock" .-> VD
```

Two of these parts change for a professional service.

**When the network varies**, one file is the wrong product. The server prepares the video at several qualities, cuts each into pieces of a few seconds, and publishes a small text file, the **manifest**, that lists them all. The player then picks the quality of each next piece by how fast the last ones came. This is **adaptive streaming**, and **HLS** and **DASH** are its two formats. To play one, add `media3-exoplayer-hls` or `media3-exoplayer-dash` and pass the manifest's address where the MP4's was.

**When the film must not be copied**, steps 2 and 4 are where a thief would listen in. The pieces are therefore encrypted, and the phone must ask a **licence server** for the key. The rules and the machinery are called **DRM**, *digital rights management*; on Android the usual system is Google's **Widevine**. At its strongest level, L1, the key and the decoded pictures stay in a protected part of the chip that your app cannot read. That is also why a screenshot of a film is black.

### Two words the player tells you

While all this happens you see two values:

- `playbackState` says what the *player* can do: `STATE_IDLE` (nothing loaded), `STATE_BUFFERING` (not enough media yet), `STATE_READY` (could play now), `STATE_ENDED`.
- `playWhenReady` says what the *user* wants.

The video moves only when the state is `STATE_READY` **and** `playWhenReady` is true, and `isPlaying` tells you that in one word. Keeping them apart is what lets you call `play()` before a single byte has arrived.

When something fails, the player goes to `STATE_IDLE` and reports an error with a code. The code tells you which of the seven steps broke:

```kotlin
player.addListener(object : Player.Listener {
    override fun onPlayerError(error: PlaybackException) {
        when (error.errorCode) {
            PlaybackException.ERROR_CODE_IO_NETWORK_CONNECTION_FAILED,
            PlaybackException.ERROR_CODE_IO_NETWORK_CONNECTION_TIMEOUT ->
                showRetryButton()                       // step 1: on tap, call player.prepare()
            PlaybackException.ERROR_CODE_DECODING_FORMAT_UNSUPPORTED ->
                showMessage("This phone cannot play this video")      // step 4
            PlaybackException.ERROR_CODE_BEHIND_LIVE_WINDOW -> {      // paused a live stream too long
                player.seekToDefaultPosition()
                player.prepare()
            }
            else -> showMessage("Playback failed: ${error.errorCodeName}")
        }
    }
})
```

(`showRetryButton` and `showMessage` are your own functions.) `prepare()` after an error continues from the same position. The player has already retried a failed download a few times by itself, so do not put an immediate retry loop around it.

### Diagnose a video that stutters

The school now also offers recorded lectures, 40 minutes each, through the same player. A student writes: "the lecture stutters". Two quite different faults are described with that word, and they need opposite cures.

- **The picture freezes and a spinner appears.** The buffer ran empty. This is called a **rebuffer**, and the fault is on the network side, in steps 1 to 3.
- **The picture jerks while the sound goes on normally.** The media is there, but pictures miss their appointment and are thrown away. These are **dropped frames**, and the fault is in steps 4 to 7.

Do not guess. Ask the player:

```kotlin
player.addAnalyticsListener(object : AnalyticsListener {
    override fun onPlaybackStateChanged(time: AnalyticsListener.EventTime, state: Int) {
        Log.d("Video", "state=$state buffered=${player.totalBufferedDuration} ms")
    }
    override fun onBandwidthEstimate(
        time: AnalyticsListener.EventTime, loadTimeMs: Int, bytes: Long, bitrate: Long,
    ) {
        Log.d("Video", "network about ${bitrate / 1000} kbps")
    }
    override fun onDroppedVideoFrames(
        time: AnalyticsListener.EventTime, droppedFrames: Int, elapsedMs: Long,
    ) {
        Log.d("Video", "dropped $droppedFrames in $elapsedMs ms")
    }
    override fun onVideoDecoderInitialized(
        time: AnalyticsListener.EventTime, decoderName: String,
        initializedTimestampMs: Long, initializationDurationMs: Long,
    ) {
        Log.d("Video", "decoder $decoderName")
    }
})
```

**Case one: the log says the network runs at 3,000 kbps, and the video is 5 Mbps.** Each second of downloading brings `3 ÷ 5 = 0.6` seconds of video, while playing uses up 1 second. The buffer loses 0.4 seconds every second. With 12 seconds in store it is empty after `12 ÷ 0.4 = 30` seconds. Then:

```text
to resume, the player wants 2 s of video   = 10 Mb, at 3 Mbps → 3.3 s of spinner
those 2 s then last 2 ÷ 0.4                = 5 s of playing
and it is empty again
```

The student sees 5 seconds of lecture, 3 seconds of spinner, over and over. A tempting repair is to wait for more: ask for 10 seconds instead of 2. Then the spinner lasts 16.7 seconds and the video plays for 25. The stops are rarer and longer, and the student still spends 40% of the time waiting. *No buffer setting can repair a network that is slower than the video.* A larger buffer helps when the network is fast enough on average and merely uneven.

The repair is a smaller video. Offer a 2 Mbps version through HLS or DASH and the player will take it, because by default it uses at most 70% of the speed it measured, here 2.1 Mbps.

**Case two: the log shows 40,000 kbps, no return to buffering, `dropped 50 in 1900 ms` and `decoder c2.android.av1.decoder`.** The network is innocent. The name gives it away: decoders that begin with `c2.android` or `OMX.google` are Android's own, running on the ordinary processor. This phone has no circuit for this codec, and the processor cannot restore the pictures in time. Offer an `H.264` version as well, which nearly every phone decodes in hardware. If the decoder *were* a hardware one, you would next suspect a resolution beyond its ability, a hot phone that has slowed itself down, or `TextureView`, which makes the graphics chip copy every picture.

| What the user sees | What to look at | Usual cause | What helps |
|---|---|---|---|
| Long wait before the first picture | Time from `prepare()` to `onRenderedFirstFrame` | Slow start of the connection; MP4 index at the end; too high a first quality | Fast-start files, adaptive streaming, loading ahead |
| Freezes with a spinner, again and again | Bandwidth estimate below the video's bitrate | Video too large for the network | A lower quality through HLS/DASH |
| One spinner now and then, otherwise fast | Buffer length before the stop | An uneven network | A longer buffer |
| Jerky picture, smooth sound | Dropped frames, decoder name | Software decoder, too high a resolution, heat | Another codec or size, `SurfaceView` |
| Black picture, normal sound | Surface type, DRM level | Protected video on `TextureView`; unsupported video track | `SurfaceView`; check the tracks |
| Fails only after many videos | Number of open decoders | A missing `release()`, or one player per list row | One shared player |

That table is the chapter in small. The sections that follow take one part of the path each, and go down to how it works.

<details>
<summary>The same path with the real class names, for your second visit</summary>

`MediaItem` → `MediaSource` (`ProgressiveMediaSource`, `HlsMediaSource`, `DashMediaSource`) → `DataSource` → `Extractor` → `SampleQueue`, filled as far as `LoadControl` allows → `TrackSelector` chooses the tracks → `MediaCodecVideoRenderer` and `MediaCodecAudioRenderer` feed `MediaCodec` → `Surface` and `AudioTrack`. The audio renderer supplies the `MediaClock`. All of it runs on a thread named `ExoPlayer:Playback`, except the reading, which has loader threads of its own.

</details>

### Where to go for your problem

| What you are building or debugging | Go to | The rule to remember |
|---|---|---|
| `IllegalStateException: Player is accessed on the wrong thread`, or tuning the buffer | [ExoPlayer internals](#exoplayer-media3-internals--renderers-trackselector-loadcontrol--threading) | Call the player from the main thread; it does its slow work elsewhere |
| A black flash at the start, or a feed that crashes after some swipes | [Surfaces & feeds](#video-surfaces-compose-integration--short-form-video-feeds-reels-architecture) | One shared player, `SurfaceView`, and a disk cache for what comes next |
| Music or podcasts with the screen off, headset buttons, lock-screen controls | [Background playback](#background-playback-mediasessionservice-mediacontroller--audio-focus) | The player lives in a `MediaSessionService`; the screen only holds a remote control |
| Quality switching, data limits, protected films | [Adaptive streaming & DRM](#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer) | Protected video needs `SurfaceView` |
| Trimming or shrinking a camera clip before upload | [Transformer](#adaptive-streaming-hls--dash-widevine-drm-l1-vs-l3--media3-transformer) | Use the phone's own encoder through Media3 `Transformer` |
| Clicks, coins and other sounds under a second | [`SoundPool`](#legacy-mediaplayer-vs-jetpack-media3-exoplayer-vs-soundpool--aaudio) | Keep the decoded sound in memory; a full player is too slow to start |

The samples in those sections need further parts of Media3, all with the same version: `media3-datasource-okhttp` for the app's own `OkHttpClient`, `media3-session` for background playback, `media3-exoplayer-hls` or `-dash` for streaming, `media3-transformer` and `media3-effect` for editing clips. The feed also uses Coil (`io.coil-kt.coil3:coil-compose` and `coil-network-okhttp`) for its still pictures ([chapter 12](12-networking-serialization-images.md)).

---

## ExoPlayer (Media3) Internals — Renderers, TrackSelector, LoadControl & Threading

The opening treated the player as a row of parts. This section opens it: which thread does what, how the parts decide, and which settings are worth changing. Start with a crash that nearly everyone meets. You want to save the position every few seconds, so you write to the database on a background thread:

```kotlin
// fragment
withContext(Dispatchers.IO) {
    bookmarks.save(player.currentPosition)   // IllegalStateException
}
```

The save is right to be there. Reading the player there is not.

### 1 · In one line
🟢 You talk to `ExoPlayer` from one thread, normally the main thread, and it does all its slow work on threads of its own. Its behaviour is decided by replaceable parts: where bytes come from, which quality to take, and how much to buffer.

### 2 · The problem it solves
Three mistakes come from not knowing how the parts fit together:

| Naive implementation | What breaks in production |
|---|---|
| **Reading `player.currentPosition` or calling `player.pause()` inside `withContext(Dispatchers.IO)`** | Instant crash: `java.lang.IllegalStateException: Player is accessed on the wrong thread. Current thread: 'DefaultDispatcher-worker-3' Expected thread: 'main'`. |
| **Keeping the player's own network code (`DefaultHttpDataSource`) in an app that already has an `OkHttpClient`** | The player opens a second set of connections, and your interceptors for sign-in, token refresh and logging never see its requests. |
| **Setting `minBufferMs = 1_000` and `bufferForPlaybackAfterRebufferMs = 500` "to make video start faster"** | On a mobile network the player starts with half a second of video, uses it up, stops, collects another half second, and stops again. This is called **rebuffer oscillation**. |

### 3 · Why it was designed this way
- **The forcing constraint:** A player has to follow several clocks at once: the network, the decoder, the speaker (48,000 samples a second) and the screen (60 to 120 refreshes a second). It could protect its state with a lock. Then the main thread would sometimes wait for the playback thread, which drops frames, and a listener that asks the player a question from inside a callback could **deadlock**: two threads, each waiting for a lock the other holds. So there are no locks for you to wait on. One thread asks, another one works, and they exchange messages.
- **The invariant:**
  1. **One thread asks:** the object you hold, `ExoPlayerImpl`, belongs to one thread, the `applicationLooper` (main by default). When you call `seekTo(30_000)`, it at once behaves as if the position were 30 seconds, which the source calls *masking*, and sends a message to `ExoPlayerImplInternal` on the thread `ExoPlayer:Playback`, which does the work.
  2. **The sound is the clock:** Whenever an audio track is active, `MediaCodecAudioRenderer` exposes the hardware `AudioTrack` playback head position (`AudioTimestamp`) as the **Master `MediaClock`**. `MediaCodecVideoRenderer` never runs on `SystemClock` alone when audio is playing—it compares each video frame's Presentation Timestamp (`PTS`) against the audio clock: holding early frames until their exact VSYNC, or dropping late frames (`dropBuffer`) if the video decoder falls `> 30 ms` behind audio so speech never goes out of sync with lips.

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
2. **`Extractor` & `SampleQueue`**: Demuxes compressed frames into `SampleQueue`, backed by `DefaultAllocator`—an object pool of reusable **`64 KB` `Allocation` byte arrays** (65,520 bytes from Media3 1.12), so a two-hour film creates almost no garbage for the collector.
3. **`TrackSelector` (`DefaultTrackSelector`) + `BandwidthMeter` (`DefaultBandwidthMeter`)**:
   - At preparation, `DefaultTrackSelector` intersects tracks in the manifest against `MediaCodecList` hardware capabilities and the target UI viewport size (why decode `4K 3840×2160` if the `PlayerSurface` is `1080×608`?).
   - During playback, `AdaptiveTrackSelection` queries `DefaultBandwidthMeter` (which keeps a running estimate, weighted towards recent transfers, of how fast segments arrived). To prevent visual flicker, upshifting to a higher resolution requires **both** enough measured bandwidth (it uses only 70% of the measured speed by default) **and** at least `minDurationForQualityIncreaseMs` (`10,000 ms` default) of forward buffer already banked; downshifting happens faster when buffer drops low.
4. **`LoadControl` (`DefaultLoadControl`)**: Decides when to load and when to play, by four limits. The third and fourth differ on purpose. Using a stricter limit to restart than to start is called **hysteresis**, and it prevents rapid stopping and starting:
   - `bufferForPlaybackMs` (**`1,000 ms` default**; `2,500` before Media3 1.6): Minimum buffered duration required to transition `STATE_BUFFERING -> STATE_READY` on initial start or user seek.
   - `bufferForPlaybackAfterRebufferMs` (**`2,000 ms` default**; `5,000` before Media3 1.6): Higher threshold required to exit `STATE_BUFFERING` *after* an unplanned mid-stream stall (hysteresis guard).
   - `minBufferMs` / `maxBufferMs` (**`50,000 ms` default**): Once buffered media reaches `50 s` (or the `DefaultAllocator` byte cap), `shouldContinueLoading()` returns `false` so a two-hour film is not downloaded for a user who leaves at second 15. These numbers are for the network. For files on the phone the default `minBufferMs` is only 1,000 ms, because reading them is quick.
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
            .setViewportSizeToPhysicalDisplaySize(/* viewportOrientationMayChange = */ true)
            .setPreferredAudioLanguage("en")
            .build()
    }

    // 3. Explicit LoadControl limits: start after 1.5 s, restart after 4 s, stop loading at 30 s.
    //    (Media3 1.11 defaults: 50_000 / 50_000 / 1_000 / 2_000 ms.) Change them only if you measured a need.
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
 * Reads the position on the main thread: every 250 ms while playing, and once a second while
 * paused, so that a seek made during a pause still reaches the screen.
 */
fun ExoPlayer.playbackPositionFlow(pollIntervalMs: Long = 250L): Flow<Long> = flow {
    while (currentCoroutineContext().isActive) {
        emit(currentPosition)
        delay(if (isPlaying) pollIntervalMs else 1_000L)
    }
}.distinctUntilChanged().flowOn(Dispatchers.Main.immediate)
```

#### 🔍 Step-by-Step Dry Run: `buildProductionExoPlayer()` Buffer Watermarks & ABR Downshift (`30_000 / 1_500 / 4_000 ms`)

Follow the player built above through a bad journey. The video is HLS with 4-second pieces, in two qualities: `1080p` at 4.5 Mbps and `480p` at 750 kbps. The limits are 30,000 / 30,000 / 1,500 / 4,000 ms.

| Step | Event / Network Condition | Forward Buffer (`ms`) | `LoadControl` Verdict | `Player` State & ABR Action | Why this transition happens |
|---:|---|---:|---|---|---|
| **0** | `setMediaItem(hlsUri)` + `play()` + `prepare()` | `0 ms` | `continueLoading = true`, `startPlayback = false` | `STATE_BUFFERING` (`isPlaying = false`), starts at `1080p` or `480p` according to a first guess for this country and network type | `0 ms < bufferForPlaybackMs (1,500 ms)`; decoders initialize while segment 0 downloads. |
| **1** | Fast Wi-Fi (`12 Mbps`): `1,600 ms` of `1080p` (7.2 Mb) arrives in `600 ms` | `1,600 ms` | `continueLoading = true`, `startPlayback = true` | **`STATE_READY` (`isPlaying = true`)** — first frame renders. | Crossed initial start threshold (`1,600 >= 1,500 ms`); loader keeps filling toward `30,000 ms`. |
| **2** | Steady playback at `t ≈ 18 s` | `30,000 ms` | `continueLoading = false` | `STATE_READY` (`1080p`), network pauses temporarily | Loading at `12 ÷ 4.5 ≈ 2.7` times playing speed adds about `1.67 s` of buffer each second, so the missing `28.4 s` take about `17 s`. At `maxBufferMs (30,000 ms)` loading stops, which saves mobile radio power and user data until buffer dips below `30 s`. |
| **3** | User enters elevator (`0 kbps` dead zone for `35 s`) | Drains `30,000 -> 0 ms` | `continueLoading = true` (retrying), `startPlayback = false` | Transitions to **`STATE_BUFFERING` (`isPlaying = false`, `rebuffering = true`)** | Forward buffer exhausted; `AudioTrack` pauses cleanly and spinner shows. |
| **4** | Weak `900 kbps` LTE returns; `2,000 ms` downloaded | `2,000 ms` | `continueLoading = true`, **`startPlayback = false`** | Stays in **`STATE_BUFFERING`** (does *not* resume at `1.5 s`) | **Hysteresis active:** after a rebuffer, `LoadControl` demands `bufferForPlaybackAfterRebufferMs` (`4,000 ms`), preventing instant re-stall. |
| **5** | `BandwidthMeter` updates to `900 kbps`; buffer hits `4,100 ms` | `4,100 ms` | `continueLoading = true`, `startPlayback = true` | **`STATE_READY` (`isPlaying = true`)**; `AdaptiveTrackSelection` switches next segment request to **`480p (750 kbps)`** | `4,100 >= 4,000 ms` resumes playback. With the default safety margin the player wants a quality below `0.7 × 900 = 630 kbps`. None exists, so it takes the lowest, `480p`, from the next segment on. At 900 kbps a 750 kbps video just keeps up. |
| **6** | Final segment finishes rendering | `0 ms` (`EOS`) | `continueLoading = false` | **`STATE_ENDED` (`isPlaying = false`)** | Both audio and video `Renderer`s report `isEnded() == true`. |

### 6 · ⚠️ Caveats & gotchas
- **`@OptIn(UnstableApi::class)` in Media3 does NOT mean "experimental/buggy alpha code".** In Media3, `@UnstableApi` simply means *"this plumbing class (`DefaultLoadControl`, `OkHttpDataSource`, `SimpleCache`) is not bound by strict binary compatibility across minor versions the way the high-level `Player` interface is."* Using `@OptIn(UnstableApi::class)` at your DI/builder boundary is standard, expected practice documented by the Media3 team.
- **There is NO event callback for `currentPosition` every millisecond.** Do not expect `Player.Listener` to fire continuously during normal playback. Listeners fire only on **discontinuities** (`onPositionDiscontinuity` on seeks/period transitions) and state changes (`onIsPlayingChanged`). For a scrub bar UI, run a `delay(200L..500L)` coroutine strictly while `isPlaying == true` and the screen is `STARTED`.
- **Hardware tunnelled playback (`setTunnelingEnabled(true)`):** Great for Android TV 4K HDR boxes (the chip then keeps sound and picture together by itself), but test per chipset—some mobile OEM SoCs exhibit seek glitches when tunneling is forced on handhelds.

### 7 · 🧠 Misconceptions
- *"Because `ExoPlayer` requires Main Thread calls, `ExoPlayer` decodes video on the Main Thread."* False: `ExoPlayerImpl` only validates/updates tiny state references (`< 0.05 ms`) and enqueues a `Message` onto `ExoPlayerImplInternal`'s background `Looper`. If your main thread misses frames during playback, check your own Compose recompositions (e.g., recomposing the entire screen tree every `16 ms` from a progress slider state).
- *"After `player.stop()` I need not call `release()`."* False. `stop()` lets go of the loaded media and of what playback needs, such as decoders, and keeps the player itself with its playlist and position, so `prepare()` can start again. The player's thread and listeners remain until **`player.release()`**, after which the object cannot be used any more.

### 8 · ✅❌ Pros & cons

| Design Choice | ✅ Gain | ❌ Cost |
|---|---|---|
| **Single-Looper `ExoPlayer` facade** | Zero lock contention on UI reads; impossible for `currentPosition`/`playbackState` to tear mid-callback | Every background coroutine/callback must hop to `Dispatchers.Main` before touching `Player` |
| **Shared `OkHttpDataSource.Factory`** | Reuses HTTP/2 multiplexed sockets, TLS session tickets, auth interceptors | For HTTP/3 QUIC ultra-high-loss mobile networks, `CronetDataSource.Factory` can outperform HTTP/2 TCP head-of-line blocking |
| **Higher `bufferForPlaybackAfterRebufferMs` (`4–5 s`)** | Fewer stops on an uneven network | A longer spinner each time; no help when the network is slower than the video (see [the worked example](#diagnose-a-video-that-stutters)) |

### 9 · 🎯 When to use / avoid

| Scenario | Configuration |
|---|---|
| **Standard VOD app (courses, movies, news clips)** | `OkHttpDataSource` (or `CronetDataSource`) + `bufferForPlaybackMs = 1_500..2_500`, `maxBufferMs = 30_000..50_000` |
| **Short-form vertical feed (`15 s` Reels/Shorts)** | Lower `maxBufferMs = 10_000..15_000` (and a `minBufferMs` no larger) + `bufferForPlaybackMs = 500..1_000` paired with **`SimpleCache` disk prefetching** (next section) |
| **Ultra-low-latency live auction / sports (`< 3 s` glass-to-glass)** | `LiveConfiguration` (`targetOffsetMs = 2_500`) + tighter `bufferForPlaybackMs = 500..1_000` |
| **Polling progress bar in Compose** | Poll `currentPosition` every `200–500 ms` inside a scoped `LaunchedEffect(isPlaying)`—**avoid** `16 ms` `withFrameNanos` polling unless animating a karaoke syllable highlighter |

### 10 · 🔍 How to observe it
- **Perfetto trace:** Record `gfx`, `view`, `audio`, and `camera`/`media` categories; look for the **`ExoPlayer:Playback`** thread, `CodecLooper` threads, and `MediaCodec` async slices to verify zero Main-Thread stalls.
- **`AnalyticsListener` QoE (Quality of Experience) telemetry:** Track **TTFF (Time To First Frame)** (`onRenderedFirstFrame` timestamp minus `prepare()` timestamp), **Rebuffer Ratio** (time spent in `STATE_BUFFERING` after initial start divided by total watch time), and **`onDroppedVideoFrames(eventTime, droppedFrames, elapsedMs)`**.
- **Inspect active `Codec2` hardware instances:** `adb shell dumpsys media.player` shows whether the device selected a hardware `c2.qti.*`/`c2.exynos.*` decoder or fell back to software `c2.android.*`, and `adb shell dumpsys media.resource_manager` shows which processes hold decoders now.

### 11 · 📚 References
- [Media3 `ExoPlayer` Threading Model & Message Passing](https://developer.android.com/media/media3/exoplayer/hello-world#threading-model) — official specification of `applicationLooper` rules.
- [Media3 Track Selection (`DefaultTrackSelector`)](https://developer.android.com/media/media3/exoplayer/track-selection) — viewport sizing, codec preferences, and ABR parameters.
- [Media3 Networking (`OkHttpDataSource` & `CronetDataSource`)](https://developer.android.com/media/media3/exoplayer/network-stacks) — plugging external HTTP stacks into `ExoPlayer`.

---

## Video Surfaces, Compose Integration & Short-Form Video Feeds (Reels Architecture)

A single video on a page is solved. Now build the screen everyone has seen: a vertical feed of short clips, one per page. The obvious code gives each page its own player:

```kotlin
// fragment
VerticalPager(pagerState) { page ->
    val player = remember { ExoPlayer.Builder(context).build() }   // one per page
    ...
}
```

It works for the first few swipes. Then a page stays black, and the log says `DecoderInitializationException`. The phone has run out of decoders. This section is about sharing one player between many pages, and about the surface it draws on.

### 1 · In one line
🟢 Show video on a `SurfaceView`, so that the display hardware can take the decoder's pictures directly. In a feed, use one player for the page on screen and fetch the first seconds of the next clips to disk, which needs no decoder.

### 2 · The problem it solves
A list of images can load as many as it likes. A list of videos cannot, and these are the ways it goes wrong:

| Naive UI / Feed pattern | What actually happens on real devices |
|---|---|
| **`val player = remember { ExoPlayer.Builder(context).build() }` inside each `VerticalPager` item** | Fast-swiping 8–12 videos spins up overlapping `MediaCodecVideoRenderer` instances faster than composition disposal completes -> **crashes with `ExoPlaybackException: MediaCodecVideoRenderer error ... DecoderInitializationException`**, often with `NO_MEMORY` (`0xfffffff4`) or "insufficient resource" as the cause. |
| **Choosing `TextureView` "because someone in 2016 said `SurfaceView` doesn't clip in lists"** | Increases display/GPU power consumption (the graphics chip has to convert and copy every picture; how much that costs depends on the phone, so measure it), adds 1–2 frames latency, breaks HDR headroom, and **renders pure black on Widevine L1 DRM streams**. |
| **Pausing playback in `Lifecycle.Event.ON_PAUSE`** | Although Android 10+ (`API 29+`) **multi-resume** keeps visible split-screen Activities `RESUMED`, `ON_PAUSE` **still fires while your video remains 100% visible** when entering **Picture-in-Picture (`PiP`)**, when a translucent permission/share dialog opens on top, or on `API 24–28` split-screen—making **`ON_STOP`** the universal pause hook. |
| **Hiding the poster thumbnail as soon as `playbackState == STATE_READY`** | `STATE_READY` fires slightly *before* `SurfaceFlinger` latches the first decoded frame onto the new `Surface`, and `LaunchedEffect` runs *after* composition—causing a jarring `50–150 ms` **black flash** (or flashing the *previous* Reel's last frame for 1 VSYNC) on every swipe unless guarded by `loadedMediaId != reel.id || presentationState.coverSurface`. |

### 3 · Why it was designed this way
- **The forcing constraint:**
  1. **Display Bandwidth & DRM Silicon:** Moving `3840 × 2160` 10-bit HDR (`P010`) frames at `60 fps` across memory buses twice (Codec -> GPU texture -> Framebuffer -> Display) wastes hundreds of milliwatts of memory-controller power and exposes decrypted pixels to non-secure GPU shaders. The **Hardware Composer** (`HWC`), the part of Android that drives the display circuit, can show several image layers at once, called *overlay planes*. It reads the decoder's buffer directly while refreshing the screen, so nothing is copied.
  2. **Global ASIC Scarcity:** Silicon area on a mobile die is expensive; Qualcomm/Exynos/MediaTek video blocks time-slice a fixed hardware context table (`MediaCodecList.findDecoderForFormat`, `CodecCapabilities.maxSupportedInstances`). A picture-in-picture window or a video call in another app takes from the same supply.
- **The invariant:**
  1. **At most `1` active `ExoPlayer` (or a strictly capped `2`-player ping-pong pool on high-end devices tested via `maxSupportedInstances`) exists for a feed**, re-bound exclusively when `pagerState.settledPage` changes.
  2. **Shutter/Thumbnail stays opaque until `PresentationState.coverSurface == false`** (backed internally by `Player.Listener.onRenderedFirstFrame`), guaranteeing zero black flashes when switching surfaces or media items.

### 4 · 🏗️ How it works internally

#### 1. `SurfaceView` vs `TextureView` Graphics Pipeline
Since Android 7.0 (API 24) and modern Android `BLASTBufferQueue` (BufferQueue LayerState Transaction), `SurfaceView` moves and scales in step with the surrounding View/Compose frame, which ended the older "black rectangle lagging behind the scroll" bug. (Partial transparency came later: before Android 14, `SurfaceView` ignored alpha values between 0 and 1.)

| Dimension | `SurfaceView` (`SURFACE_TYPE_SURFACE_VIEW` — **Default**) | `TextureView` (`SURFACE_TYPE_TEXTURE_VIEW`) |
|---|---|---|
| **Composition path** | `MediaCodec` -> `BLASTBufferQueue` -> **`SurfaceFlinger` HWC Overlay Plane** (0 GPU copies) | `MediaCodec` -> `SurfaceTexture` -> **App GPU Shader (YUV->RGB)** -> App UI Buffer -> `SurfaceFlinger` |
| **Power & Thermal cost** | **Lowest** — app `RenderThread` & GPU sleep between UI chrome updates. | **High** — wakes app `RenderThread` + GPU every `16.7 ms` even when controls are hidden |
| **Widevine `L1` DRM** | ✅ **Supported** (`setSecure(true)` / protected `GRALLOC_USAGE_PROTECTED` plane) | 🔴 **Fails (Black Screen)** — untrusted GPU shaders cannot sample protected DRM memory |
| **HDR10 / HLG / Dolby Vision** | ✅ **Full hardware luminance & color-gamut passthrough** | ⚠️ Degrades or requires expensive GPU tone-mapping |
| **Frame pacing** | ✅ Calls `Surface.setFrameRate()` so `120 Hz` LTPO screens drop cleanly to `24 Hz`/`48 Hz`/`60 Hz` | ❌ Locked to UI `Choreographer` cadence |

#### 2. Reels / TikTok Single-Player + `SimpleCache` Preload Pipeline
Media3 provides **`androidx.media3:media3-ui-compose`** (`ContentFrame`, and beneath it `PlayerSurface`, `rememberPresentationState` and scaling modifiers) so Compose screens no longer need boilerplate `AndroidView { PlayerView(...) }` wrappers unless you specifically want XML `SubtitleView` / built-in controller chrome. Here is how the single-player feed + disk pre-cacher fits together:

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

> ⚠️ **`SimpleCache` Singleton Rule:** Never construct two `SimpleCache` instances pointing to the same cache directory. `SimpleCache` keeps a list of the folders in use in this process and throws `IllegalStateException: Another SimpleCache instance uses the folder` if a second one is created, for example per screen or `ViewModel`. Provide **one `@Singleton` `SimpleCache`** in your DI graph.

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
import androidx.compose.ui.draw.clipToBounds
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.keepScreenOn
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.platform.LocalContext
import androidx.lifecycle.Lifecycle
import androidx.lifecycle.LifecycleEventObserver
import androidx.lifecycle.compose.LocalLifecycleOwner
import androidx.media3.common.AudioAttributes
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
            .setAudioAttributes(AudioAttributes.DEFAULT, /* handleAudioFocus = */ true)
            .setHandleAudioBecomingNoisy(true) // Headphones pulled out: pause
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

    // 3a. When the user settles on another clip, load it. Keyed by the clip and not by the list,
    // so a refresh of the feed does not restart the video that is playing.
    val activeReel = reels.getOrNull(pagerState.settledPage)
    LaunchedEffect(activeReel?.id, activeReel?.videoUrl) {
        if (activeReel == null) {
            sharedPlayer.stop()
            sharedPlayer.clearMediaItems()
            loadedMediaId = null
            return@LaunchedEffect
        }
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
        val visible = lifecycleOwner.lifecycle.currentState.isAtLeast(Lifecycle.State.STARTED)
        sharedPlayer.playWhenReady = resumeOnStart && visible
    }

    // 3b. Fetch the start of the next two clips to disk. This uses no decoder.
    LaunchedEffect(pagerState.settledPage, reels) {
        for (lookaheadOffset in 1..2) {
            reels.getOrNull(pagerState.settledPage + lookaheadOffset)
                ?.let { mediaCache.prefetchFirstChunk(it.videoUrl) }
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

        // A cropped video is larger than its page; without the clip it would cover its neighbours.
        Box(modifier = Modifier.fillMaxSize().clipToBounds()) {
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
| **2** | Finger lifts; `settledPage` flips `0 -> 1` (`id = "r1"`) | Still **`1`** (reused) | `CacheDataSource` serves `0..1.5 MB` of `Page 1` from local flash (`< 15 ms` I/O) | Before `LaunchedEffect` runs, `loadedMediaId != "r1"` keeps poster opaque; then `setMediaItem` flips `coverSurface = true` -> **`Page 0`'s old frame never flashes on `Page 1` for even 1 frame.** |
| **3** | `~25–45 ms` later: `MediaCodec` decodes `Page 1`'s first `IDR` frame | Still **`1`** | `CacheDataSource` hands off cleanly at byte `1,536,000` to `OkHttpDataSource` for remainder of `Page 1`; `CacheWriter` starts prefetching `Page 3` | `onRenderedFirstFrame` flips `coverSurface = false` -> Coil poster disappears on the exact VSYNC `Page 1` video appears. |
| **4** | Share sheet / translucent dialog opens or Activity enters PiP (`ON_PAUSE` fires, `ON_STOP` has NOT fired; on `API 29+` split-screen multi-resume both windows even stay `RESUMED`) | Still **`1`** | Continues caching normally | Video **keeps playing uninterrupted** while visible because playback pauses only on `ON_STOP`, not `ON_PAUSE`. |

### 6 · ⚠️ Caveats & gotchas
- **`ContentFrame` does the covering for you.** It combines `PlayerSurface` with a `shutter` that is shown until the first picture is ready: `ContentFrame(player, shutter = { AsyncImage(posterUrl, null) })`. The feed above uses the lower-level parts because it must also hide the *previous* clip's last picture. Media3 1.12 (a release candidate in December 2026) also fixes a fault where these composables turned the surrounding background black on Android 11 and earlier.
- **Prefetching HLS/DASH vs Progressive MP4:** `CacheWriter` on a single `DataSpec` works directly for progressive `.mp4` Reels. When your feed uses **HLS (`.m3u8`) or DASH (`.mpd`)**, prefetching the manifest URL alone only caches a `2 KB` text file. Use Media3's **`DefaultPreloadManager`** (`androidx.media3.exoplayer.source.preload`) or `HlsDownloader`/`DashDownloader` with a duration limit (`0..3_000 ms`) so both the manifest *and* the initial initialization/video segments land in `SimpleCache`.
- **Keep screen awake without manual `WakeLock` bugs:** When using Compose `PlayerSurface` directly (instead of XML `PlayerView` which sets `keepScreenOn` automatically), apply `Modifier.keepScreenOn()` conditionally while `isCurrentlyPlaying == true` (as shown in `ReelsFeedScreen` above) so the phone screen doesn't dim and lock after 30 seconds of hands-free watching, while allowing normal screen timeout when paused.
- **Picture-in-Picture (`PiP`) & `ON_PAUSE` vs `ON_STOP`:** Entering `enterPictureInPictureMode()` places your Activity into the `PAUSED` (`STARTED`) state across **all** Android versions while the floating PiP window remains visible (`ON_STOP` fires only when the user closes/stashes PiP). Combined with translucent dialogs and `API 24–28` split-screen, always pause visible video in **`ON_STOP`** rather than `ON_PAUSE`.

### 7 · 🧠 Misconceptions
- *"`SurfaceView` cannot have rounded corners or clip inside a `Card` in Compose."* Outdated myth from Android 4.x. The video lies *behind* your window and shows through a transparent hole that the window draws. `Modifier.clip(RoundedCornerShape(16.dp))` around `PlayerSurface(surfaceType = SURFACE_TYPE_SURFACE_VIEW)` rounds the corners of that hole, and what your app paints around it covers the rest. Test it on the oldest Android version you support, with a coloured background behind the card.
- *"OkHttp's own cache, `OkHttpClient.Builder().cache(...)`, does the same job as `SimpleCache`."* HTTP `Cache-Control` disk caching (`OkHttpClient.cache`) is designed for small whole-response REST JSON/images; it cannot cache **partial byte-range slices (`206 Partial Content`)** when a user seeks or prefetches `1.5 MB` of a `25 MB` MP4. Media3's `SimpleCache` stores sparse byte-range chunks indexed by byte offset specifically for random-access streaming.

### 8 · ✅❌ Pros & cons

| Feed Architecture | ✅ Gain | ❌ Cost |
|---|---|---|
| **1 Shared `ExoPlayer` + `SimpleCache` disk preload** | The feed itself uses one decoder, and memory for one video; a cached clip starts quickly | A short gap until the first picture is decoded, which the poster hides |
| **2-Player Ping-Pong Pool (`current` + `next` pre-warmed to `STATE_READY` paused at `0 ms`)** | The next video is already decoded, so a swipe down shows it almost at once | Doubles `MediaCodec` + `GraphicBuffer` footprint (`2` instances); must query `CodecCapabilities.maxSupportedInstances` and fall back to `1` on low-end devices |
| **Per-Item `ExoPlayer` in `VerticalPager` / `LazyColumn`** | Trivial 5-line prototype | 🔴 Fails with `DecoderInitializationException` or lack of memory on phones with few decoders |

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

Everything so far stops when the screen goes away, and for a cookery clip that is right. A podcast must go on. The user presses Play, locks the phone, and later presses pause on a headset. Three things are now true that were not before: no screen of yours exists, the system would like to stop your process, and the buttons belong to other programs.

The answer has two halves. A **foreground service** is a part of an app that the system keeps running because the user can see it working, through a notification ([chapter 06](06-app-components-manifest-resources.md)). A **media session** is a public remote control for a player, which the lock screen, the headset and the car can all find. Media3 joins them in one class, `MediaSessionService`. Your own screen becomes just another remote control:

```kotlin
// fragment
class PlaybackService : MediaSessionService() {
    private var session: MediaSession? = null
    override fun onCreate() {
        super.onCreate()
        session = MediaSession.Builder(this, ExoPlayer.Builder(this).build()).build()
    }
    override fun onGetSession(controllerInfo: MediaSession.ControllerInfo) = session
    override fun onDestroy() {
        session?.run { player.release(); release() }
        super.onDestroy()
    }
}
```

This is the heart of it. The complete version later in the section adds what the street demands: calls, unplugged headphones, and a phone that wants to sleep.

### 1 · In one line
🟢 The player lives in a `MediaSessionService`. The screen, the lock screen, the headset and the car all control it through the session, so they always agree. The player itself takes turns with other apps that want to make sound.

### 2 · The problem it solves
Building this by hand, or not building it, fails in these ways:

| DIY Background Audio Approach | What breaks on Android 13–17 (API 33–37) |
|---|---|
| **Holding `ExoPlayer` in a `ViewModel` for music/podcasts** | As soon as the user swipes back from the player screen or puts the app in the background for `~1 minute`, Android's **Cached-App Freezer** freezes your process threads or `lmkd` kills the process—and the sound stops in the middle of a sentence. |
| **Playing in the background without a foreground service, on Android 17** | The system silences the sound. No exception is thrown and no error reaches the player. This applies to every app on Android 17, whatever it targets. |
| **Building a manual `NotificationCompat` without linking a `MediaSession`** | On Android 13+, the OS **Quick Settings / Lock Screen Media Carousel** ignores raw notifications that lack a valid `MediaSession.Token`; hardware Bluetooth `AVRCP` Play/Pause/Next buttons and Android Auto cannot route commands to your app. |
| **Starting a foreground service on API 34+ without `foregroundServiceType="mediaPlayback"`** | Instant fatal crash: `android.app.MissingForegroundServiceTypeException: Starting FGS without a type`. |
| **Forgetting `handleAudioFocus = true` and `setHandleAudioBecomingNoisy(true)`** | Your music keeps booming right on top of an incoming phone call (violating Google Play / Android Auto quality gates), and yanking headphones out on a quiet train blasts the podcast from the bottom speaker at max volume. |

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

Four platform rules decide whether it works:
1. **Automatic Foreground Promotion & Media Notification:** You do **not** call `startForeground()` manually. `MediaSessionService` registers `DefaultMediaNotificationProvider`, watches `ExoPlayer`, makes the service a foreground service (type `FOREGROUND_SERVICE_TYPE_MEDIA_PLAYBACK`) when playback starts, and takes the artwork from `MediaItem.mediaMetadata.artworkUri`. After a pause, a stop or an error it stays in the foreground for up to 10 minutes, so that a quick resume works. If nobody touches it in that time, it leaves the foreground and the system may destroy it.
2. **Speech vs Music Ducking (`AUDIO_CONTENT_TYPE_SPEECH` vs `AUDIO_CONTENT_TYPE_MUSIC`):**
   When Google Maps requests `AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK` to speak *"In 300 meters, take the exit"*:
   - If your `ExoPlayer` configured **`C.AUDIO_CONTENT_TYPE_MUSIC`**, Android / `ExoPlayer` **ducks volume** (`~20%`) and keeps the song rolling.
   - If your `ExoPlayer` configured **`C.AUDIO_CONTENT_TYPE_SPEECH`** (podcasts, audiobooks, lectures), `ExoPlayer`'s `AudioFocusManager` deliberately **pauses playback instead of ducking**, because two human voices speaking simultaneously makes the podcast sentence unintelligible. Once Maps finishes (`AUDIOFOCUS_GAIN`), `ExoPlayer` resumes right where the sentence paused.
3. **Resumption After Process Death (`MediaButtonReceiver` / Playback Resumption):** When the user presses Play on Bluetooth earbuds hours after your process died, `androidx.media3.session.MediaButtonReceiver` wakes your service and invokes **`MediaSession.Callback.onPlaybackResumption(...)`** (registered on `MediaSession.Builder.setCallback(...)`, *not* on `MediaSessionService.Listener`) so you can load the last item and position from DataStore or Room and continue there. The default implementation fails with `UnsupportedOperationException`, so if you declare the receiver you must write this method. (The "resume" card that System UI shows after a restart of the phone is a separate path. For it the service must be a `MediaLibraryService` that can name the most recent item.)
4. **Android 17 asks who started the service.** On Android 17 an app may play sound only with a visible Activity or a foreground service that is not of the `shortService` type. If the app also *targets* API 37, a background service needs **while-in-use** rights, which the system grants when the service was started by the user: from a visible app, a notification, a widget or a media key. A service started from `BOOT_COMPLETED` does not have them. Playback is then silent, volume changes are ignored, and a request for audio focus returns `AUDIOFOCUS_REQUEST_FAILED`. `MediaSessionService` started by the user's Play button meets the rule.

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
        // BUG 3: wakeMode defaults to WAKE_MODE_NONE! The CPU may sleep after the screen turns off.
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

        <!-- Restarts playback when a headset key is pressed after process death -->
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
import android.content.SharedPreferences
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
import androidx.media3.common.util.UnstableApi
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.session.MediaController
import androidx.media3.session.MediaSession
import androidx.media3.session.MediaSessionService
import androidx.media3.session.SessionToken
import com.google.common.util.concurrent.Futures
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
            .setWakeMode(C.WAKE_MODE_NETWORK)   // Keeps CPU (and Wi-Fi) awake while playing. LOCAL = CPU only.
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

        mediaSession = MediaSession.Builder(this, exoPlayer)
            .setCallback(ResumptionCallback(getSharedPreferences("playback", MODE_PRIVATE)))
            .apply { sessionActivityPendingIntent?.let(::setSessionActivity) }
            .build()
    }

    // Called when Play is pressed on a headset after the process has died.
    @androidx.annotation.OptIn(UnstableApi::class)
    private class ResumptionCallback(private val prefs: SharedPreferences) : MediaSession.Callback {
        override fun onPlaybackResumption(
            mediaSession: MediaSession,
            controller: MediaSession.ControllerInfo,
            isForPlayback: Boolean,
        ): ListenableFuture<MediaSession.MediaItemsWithStartPosition> {
            val lastUrl = prefs.getString("url", null)
                ?: return Futures.immediateFailedFuture(IllegalStateException("Nothing to resume"))
            return Futures.immediateFuture(
                MediaSession.MediaItemsWithStartPosition(
                    listOf(MediaItem.fromUri(lastUrl)),
                    /* startIndex = */ 0,
                    /* startPositionMs = */ prefs.getLong("positionMs", 0L),
                ),
            )
        }
    }

    override fun onGetSession(controllerInfo: MediaSession.ControllerInfo): MediaSession? =
        mediaSession

    // 2. onTaskRemoved is not overridden: by default the service goes on if something is playing
    //    when the user swipes the app away, and otherwise pauses and stops itself. Override it
    //    with pauseAllPlayersAndStopSelf() if your app should always stop.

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

The service reads `"url"` and `"positionMs"`; saving them is your job, for example in a `Player.Listener` when playback pauses or moves to another item. A real app would keep them in its database, together with the title.

#### 🔍 Step-by-Step Dry Run: `AudioFocus`, `WAKE_MODE_NETWORK` & `Becoming Noisy` During a Commute

Compare what happens to **`PodcastPlaybackService` (`AUDIO_CONTENT_TYPE_SPEECH`)** vs a **Music Player (`AUDIO_CONTENT_TYPE_MUSIC`)** across four real-world commute interruptions:

| Step | Real-World OS Event | `AudioManager` / Power Signal | Music Player (`CONTENT_TYPE_MUSIC`) | Podcast Player (`CONTENT_TYPE_SPEECH`) | Why the State Transition Is Valid |
|---:|---|---|---|---|---|
| **0** | User taps Play on Bluetooth earbuds & locks phone screen | `AUDIOFOCUS_GAIN` + **`C.WAKE_MODE_NETWORK`** | `playWhenReady = true`, `isPlaying = true`, holds CPU + Wi-Fi wake locks | `playWhenReady = true`, `isPlaying = true`, holds CPU + Wi-Fi wake locks | `MediaSessionService` becomes a `mediaPlayback` foreground service (`FGS`); the wake lock keeps the processor running with the screen off. |
| **1** | Google Maps speaks *"Turn right"* (`3 s`) | **`AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK`** | **Ducks volume (`~0.2f`)**, keeps `isPlaying = true` | **Pauses (`isPlaying = false`)**, `suppressionReason = TRANSIENT_AUDIO_FOCUS_LOSS`, `playWhenReady` stays `true`. | Ducking music under voice works; ducking spoken podcast words under spoken directions makes both unintelligible. |
| **2** | Maps prompt finishes | **`AUDIOFOCUS_GAIN`** | Restores `volume = 1.0f` | **Auto-resumes (`isPlaying = true`)** | `playWhenReady` remained `true`; clearing transient suppression resumes automatically. |
| **3** | Incoming cellular phone call (`45 s`) | **`AUDIOFOCUS_LOSS_TRANSIENT`** | **Pauses (`isPlaying = false`)**; auto-resumes when call hangs up (`AUDIOFOCUS_GAIN`) | **Pauses (`isPlaying = false`)**; auto-resumes when call hangs up (`AUDIOFOCUS_GAIN`) | Neither music nor speech may play during a phone call. `playWhenReady` stays `true`, so the player keeps its wake lock and is ready to go on. |
| **4** | Right earbud battery dies -> Bluetooth disconnects | Broadcast **`ACTION_AUDIO_BECOMING_NOISY`** | **`playWhenReady` flips to `false` -> Pauses before speaker activates.** | **`playWhenReady` flips to `false` -> Pauses before speaker activates.** | `AudioBecomingNoisyManager` intercepts route switch synchronously so audio never blasts out of the phone speaker. |
| **5** | User opens Spotify and plays a song | **`AUDIOFOCUS_LOSS` (Permanent)** | Pauses permanently (`playWhenReady = false`), abandons focus & wake locks | Pauses permanently (`playWhenReady = false`), abandons focus & wake locks | Another full media app claimed permanent focus; **never** auto-resume behind the user's new app. |

### 6 · ⚠️ Caveats & gotchas
- **`android:exported="true"` security on `MediaSessionService`:** System UI, Bluetooth, Android Auto, and Wear OS live outside your UID, so your `MediaSessionService` typically sets `android:exported="true"`. By default, Media3 allows system controllers (`com.android.systemui`, Bluetooth, Auto) and your own UID to issue playback commands; if you add **custom `SessionCommand`s** (e.g., `"DELETE_DOWNLOAD"` or `"PURCHASE_TRACK"`), verify `controllerInfo.isTrusted` or check `controllerInfo.packageName` / `controllerInfo.uid` inside `MediaSession.Callback.onConnect()` before granting privileged custom commands.
- **Always call `MediaController.releaseFuture(controllerFuture)`** when your Activity/ViewModel tears down. Forgetting it leaks a Binder `DeathRecipient` and service connection (`ServiceConnectionLeaked` in Logcat). Releasing the `MediaController` does **not** stop playback—it merely disconnects the UI remote control while `MediaSessionService` keeps playing.
- **No `POST_NOTIFICATIONS` prompt required for active `MediaSession` controls:** On Android 13+ (API 33+), notifications linked to an active `MediaSession` in a `MediaSessionService` are **exempt from the `POST_NOTIFICATIONS` runtime permission**—the user still gets Quick Settings and Lock Screen media controls even if they denied general push notifications.

### 7 · 🧠 Misconceptions
- *"I should use `MediaBrowserServiceCompat` + `MediaSessionCompat` from `androidx.media` for new apps."* Legacy `androidx.media` (`*Compat`) is superseded by **Jetpack Media3 (`androidx.media3:media3-session`)**. Media3 `MediaSession` maintains full backward interoperability on the wire with legacy `MediaControllerCompat` clients (like older car head units and Wear OS apps) automatically.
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
  `adb shell dumpsys media_session` prints the active session stack, `PlaybackState`, `MediaMetadata`, and which package currently receives hardware Bluetooth media keys.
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

The diagnosis in the opening ended with "offer a smaller version". This section shows how a server does that and how the player chooses. Here is a manifest, the text file the player reads first, in the HLS format:

```text
#EXTM3U
#EXT-X-STREAM-INF:BANDWIDTH=750000,RESOLUTION=854x480
480p/index.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=4500000,RESOLUTION=1920x1080
1080p/index.m3u8
```

Two versions of one film, with the bits per second each needs. Each `index.m3u8` is another list, of pieces a few seconds long. The player measures how fast pieces arrive and picks the version for the *next* piece. On a 3 Mbps connection it takes 480p, because 70% of 3 Mbps is 2.1 Mbps and 1080p needs 4.5. Moving to Wi-Fi at 12 Mbps it may use 8.4, so it changes to 1080p once enough is buffered.

The switch works without a visible break because every piece begins with a keyframe, a complete picture that needs nothing from before.

The section then covers two neighbours of streaming: protecting the pieces (DRM), and the reverse job, compressing a video the user recorded before sending it (`Transformer`).

### 1 · In one line
🟢 Cut the video into short pieces at several qualities and the player adapts to the network. Encrypt the pieces and let the phone's protected hardware open them, and the film cannot simply be copied. For the user's own clips, `Transformer` trims and shrinks them with the phone's hardware encoder.

### 2 · The problem it solves
A plain file played from start to end, as in the opening, is called **progressive**. It stops being enough in three situations:

| Real-world scenario | What fails with naive assumptions |
|---|---|
| **Streaming a `1080p` progressive `.mp4` (`6 Mbps`) to commuters** | Users on `1.5 Mbps` cellular freeze again and again, with no lower quality to fall back to, while a user on `5G` who leaves after 10 seconds has already downloaded up to 60 seconds of video, `45 MB`, most of it unseen. |
| **Customer reports: *"Netflix/Our Paid Course plays in blurry 480p on my flagship phone"* or *"Screen is completely black with audio playing."*** | Either the app rendered Widevine `L1` onto a **`TextureView`** (black video with working audio), or the device's bootloader was unlocked / vendor `TEE` failed provisioning so `MediaDrm` downgraded `securityLevel` from **`L1` to `L3`**, triggering the license server's `480p SD` policy cap. |
| **User records a `30 s` `4K 60fps HDR10` (`~180 MB`) clip on Pixel/Galaxy and uploads it in chat** | Uploading raw `180 MB` fails on cellular timeouts, HDR10 `BT.2020 PQ` colors look washed-out gray on older SDR viewers, and bundling a native `FFmpeg` `.so` bloats your APK by `~20–30 MB`, brings licence duties (LGPL, or the stricter GPL when it is built with `libx264`), and breaks Android 15+ **16 KB page alignment** unless rebuilt from source. |

### 3 · Why it was designed this way
- **The forcing constraint:**
  1. **Network Variance (`100×` dynamic range):** A mobile radio swings from `150 Mbps` `5G` to `400 kbps` congested subway `LTE` within 5 seconds; only independent **IDR-aligned (`GOP`-closed) segments** allow switching bitrates with zero decoder artifacts.
  2. **What the studios fear:** On a phone where the user has full control and can read any app's memory, any decrypted `4K` frame sitting in normal userspace RAM can be dumped lossless. Only **hardware isolation (`ARM TrustZone` / Qualcomm `QSEE`) + protected memory (`GRALLOC_USAGE_PROTECTED`)** prevents userspace memory scraping.
- **The invariant:**
  1. **Segment Switch Invariant:** Every HLS/DASH video segment begins with an **`IDR` keyframe** (plus `init.mp4` codec configuration `SPS`/`PPS` in `fMP4`), making segment `k` of `480p` mathematically concatenated-decodable immediately after segment `k - 1` of `1080p` via `MediaCodec` adaptive playback (`FEATURE_AdaptivePlayback`).
  2. **Zero-Plaintext Userspace Invariant (Widevine `L1`):** Neither the decrypted AES content key, nor the decrypted H.264/HEVC elementary bitstream, nor the decoded YUV pixels **ever enter normal REE (Rich Execution Environment / Linux kernel + app) readable memory**.

### 4 · 🏗️ How it works internally

#### 1. HLS (`.m3u8`), MPEG-DASH (`.mpd`), Low-Latency Live & Offline Downloads
| Feature | **HLS (`media3-exoplayer-hls`)** | **MPEG-DASH (`media3-exoplayer-dash`)** |
|---|---|---|
| **Manifest format** | UTF-8 text: Multivariant playlist (`#EXT-X-STREAM-INF`) -> Media playlists (`#EXTINF`) | XML Media Presentation Description (`.mpd`: `Period` -> `AdaptationSet` -> `Representation`) |
| **Segment containers** | Modern **CMAF `fMP4` (`.m4s`)** or legacy `MPEG-TS` (`.ts`) | **CMAF `fMP4` (`.m4s`)** or `WebM` |
| **Low-Latency Live (`~2–3 s` lag)** | **LL-HLS** (`#EXT-X-PART` `200–500 ms` partial chunks + preload hints + blocking playlist reload) | **LL-DASH** (`availabilityTimeOffset` + HTTP `1.1`/`2` chunked transfer encoding CMAF chunks) |
| **Primary DRM scheme** | `CBCS` (AES-128 pattern encryption — allows **one single CMAF segment library on your CDN** to serve both Apple FairPlay on iOS and Google Widevine on Android) | `CENC` (`AES-CTR`) or `CBCS` (`AES-CBC` pattern) with Widevine `PSSH` boxes |

> 💡 **One library for iPhone and Android (`CMAF` + `CBCS`).** `CBCS` and `CENC` are two ways of encrypting the pieces, and `CMAF` is a common layout for the pieces themselves. Services used to store two complete copies of every film (`.ts` encrypted with FairPlay `CBCS` for iPhones, and `.m4s` encrypted with Widevine `CENC` for Android). Modern Android `MediaCodec` + Widevine fully supports **`CBCS` over `fMP4` (`CMAF`)** (`API 25+`), so one copy is enough, which halves the storage and makes each cached piece useful to twice as many viewers.

For **offline downloads** (watching on an aeroplane), Media3 has `DownloadService`, `DownloadManager` and `DownloadHelper`. The helper reads the manifest and lets the user pick a quality, and the manager stores the segments in a `SimpleCache`. Two things must be done on purpose:

- *Use a second cache that never deletes.* The feed's cache throws out the oldest data when it is full, which would remove a downloaded film. Give downloads a folder of their own, with `NoOpCacheEvictor` and outside `cacheDir`.
- *Fetch the licence too.* Downloading an encrypted film does not bring its key. Ask for an offline licence with `OfflineLicenseHelper`, store the key-set ID (a `byte[]`) it returns with the download, and pass it to `DrmConfiguration.Builder.setKeySetId` when playing. Such licences expire, so check before the user boards.

For **streaming paid for by advertising** (`AVOD`, or `FAST` for free channels), Client-Side Ad Insertion (`CSAI`) uses `androidx.media3:media3-exoplayer-ima` (`ImaAdsLoader` + `AdsMediaSource`) to request groups of advertisements (described in the industry's `VAST` and `VMAP` formats) and insert them between parts of the film on a single `ExoPlayer` instance. For Server-Side Ad Insertion (`SSAI`)—where the CDN stitches ad segments directly into HLS (`#EXT-X-DATERANGE` / `SCTE-35`) or DASH (`EventStream`) manifests—`ExoPlayer` surfaces timed ad-break metadata through `Player.Listener.onMetadata` and manifest inspection while `ForwardingPlayer` restricts fast-forwarding across unskippable ad windows.

#### 2. Widevine DRM End-to-End Hardware Architecture (`L1` vs `L3`)

Follow one protected film. The manifest says "encrypted, and here is the identifier of the key" (that data is the **PSSH** box, and the identifier is a **KID**). The player asks the phone's DRM system for a *challenge*, a signed request that proves what kind of device this is, and posts it to your **licence server**. The server checks that the user has paid and answers with the key, itself encrypted so that only this phone's DRM system can open it. The decoder can now work.

Where that last step happens is the whole difference between the levels. A phone's processor has a separate, protected mode with its own memory, the **Trusted Execution Environment** (**TEE**; ARM's version is *TrustZone*). Android and all apps live outside it. At **L1** the key and the pictures stay inside. At **L3** the work is done by ordinary software, which a determined person can take apart.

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
- **Fast path (transmuxing):** If the pictures need no change and the codec already fits, `Transformer` copies the compressed data into a new file without decoding it (`setTransmuxVideo`, or by itself where possible). This is quick and loses no quality. Trimming is the case to watch: a clip can be copied only from a keyframe on. A cut between two keyframes means that at least the part up to the next keyframe must be encoded again. By default `Transformer` then encodes the whole clip; the experimental `experimentalSetTrimOptimizationEnabled(true)` encodes only that first part, for a single MP4 file whose pictures you do not change.
- **Full Hardware Pipeline:** When scaling or tone-mapping (`HDR_MODE_TONE_MAP_HDR_TO_SDR_USING_OPEN_GL` / `MediaCodec`), `Transformer` chains **Hardware `MediaCodec` Decoder -> GPU OpenGL ES Shader Pipeline -> Hardware `MediaCodec` Encoder -> `Mp4Muxer`** asynchronously off the UI thread. It adds little to your app, because the codecs are already in the phone. A bundled FFmpeg can add tens of megabytes.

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
// 1. Authenticated Widevine DRM MediaItem + Cellular Data Saver Cap
// 1b. A live offset, which has an effect only if the stream is live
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
 * and prefers smaller video on a metered network.
 */
fun ExoPlayer.prepareProtectedStream(
    context: Context,
    dashManifestUrl: String,
    licenseServerUrl: String,
    bearerToken: String,
    userPrefersDataSaverOnMetered: Boolean = true,
) {
    val connectivityManager = context.getSystemService(ConnectivityManager::class.java)
    val isMetered = connectivityManager?.isActiveNetworkMetered == true

    // 1. Ask for less on metered networks (mobile data, but also a phone hotspot). This looks once;
    //    register a NetworkCallback to follow changes. It is a preference: if every track is
    //    larger, one is played anyway, unless DefaultTrackSelector's parameters also have
    //    setExceedVideoConstraintsIfNecessary(false), and then there may be no picture at all.
    trackSelectionParameters = trackSelectionParameters
        .buildUpon()
        .apply {
            if (isMetered && userPrefersDataSaverOnMetered) {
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
 * Trims clip to [startMs..endMs], scales the shorter side to 1080, tone-maps HDR -> SDR H.264 + AAC MP4.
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
                    // createForHeight(1080) would shrink an upright 2160 x 3840 clip to 608 x 1080.
                    // Either call also enlarges a smaller video, so leave the effect out for those.
                    /* videoEffects = */ listOf(Presentation.createForShortSide(1080)),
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
| **2** | License response arrives (`180 ms`) | `provideKeyResponse()` loads decrypted key into `TEE` slot #1 (`KEY_SD`) | Opens **`c2.qti.avc.decoder.secure`** -> outputs `480p` frames to `GRALLOC_USAGE_PROTECTED` -> `SurfaceView` renders. | If UI used `TextureView`, GPU shader read of `GRALLOC_USAGE_PROTECTED` fails -> **black screen**. |
| **3** | `BandwidthMeter` measures `25 Mbps` Wi-Fi; `TrackSelector` upshifts to `1080p` (`PSSH_HD`) | **With `multiSession = true`:** Opens Session 2 (`PSSH_HD` license request) in parallel while Session 1 keeps decoding `480p`. (With `false`: the one session holds only `KEY_SD`, so decoding fails with `CryptoException: ERROR_KEY_NOT_LOADED`) | `480p` plays smoothly with **zero freeze** while `KID_HD` license is fetched | Distinct per-track `PSSH` boxes or live key rotations require concurrent active `DrmSession`s across the segment boundary. |
| **4** | Next `IDR` segment boundary (`00:08.000`) | `c2.qti.avc.decoder.secure` switches `MediaCrypto` context to `KEY_HD` without dropping frames | Crisp `1080p` renders; `adb shell screencap` captures black while human eye sees `1080p` on display | Hardware `HWC` composites protected overlay strictly inside display controller silicon. |

### 6 · ⚠️ Caveats & gotchas
- **Forgetting `setMultiSession(true)` when adaptive tracks use separate `PSSH` boxes / license requests or key rotation** is a classic enterprise streaming bug: tests pass on single-license staging streams (even ones bundling multiple `KID`s into one license response), then fail in production with `MediaCodec$CryptoException` / `KEY_NOT_LOADED` the moment ABR upshifts from `480p` (`PSSH_SD`) to `1080p` (`PSSH_HD`) or crosses a live key-rotation boundary.
- **Clock skew breaks Widevine licenses:** `TEE` license expiration checks rely on secure time. If an offline tablet sat with a dead battery and its wall clock drifted to `1970` or `2020`, `MediaDrm` rejects valid licenses as expired (`ERROR_DRM_LICENSE_EXPIRED`). Include server time synchronization headers in your license proxy error UX.
- **`Transformer` threading rule:** Just like `ExoPlayer`, `Transformer.Builder.build()`, `transformer.start(...)`, `getProgress(...)`, and `cancel()` **must be called on a single `Looper` thread** (Main Thread by default); `Transformer` automatically runs all heavy decoding, OpenGL shader rendering, encoding, and muxing on internal background threads.
- **DRM `ResourceBusyException` & retries:** Some OEM `TEE` implementations only support `2–4` simultaneous `MediaDrm` sessions across the device. Always release `ExoPlayer` promptly so `DefaultDrmSessionManager` closes native `MediaDrm` handles after its default keepalive (`300 s`, configurable via `setSessionKeepaliveMs`).

### 7 · 🧠 Misconceptions
- *"Adding `FLAG_SECURE` to my Window enables Widevine `L1`."* No: `FLAG_SECURE` instructs `WindowManager`/`SurfaceFlinger` to block screenshots of your UI window, which protects UI text or `L3` frames from casual `screencap`, **but `Widevine L1` requires hardware `TEE` + `.secure` `MediaCodec` + `SurfaceView`**. Conversely, `SurfaceView` with a `.secure` decoder automatically sets its own protected surface flag for the video plane.
- *"I need FFmpeg on Android just to trim a video or resize `4K` to `1080p`."* Not anymore: `androidx.media3:media3-transformer` handles trimming, concatenation, audio mixing, overlays/watermarks (`OverlayEffect`), resolution scaling, and HDR-to-SDR tone-mapping via hardware `MediaCodec`s at a fraction of the battery draw and APK size. Keep FFmpeg strictly for exotic legacy codecs (e.g., `WMV`, `AC-3` without hardware license, or niche broadcast containers) that `MediaCodec` + Media3 extractors do not cover.

### 8 · ✅❌ Pros & cons

| Choice | ✅ Gain | ❌ Cost |
|---|---|---|
| **HLS/DASH (`CMAF fMP4` + `CBCS`) over Progressive MP4** | Instant start, smooth ABR across Wi-Fi/LTE transitions, single unified CDN library for Android + iOS + Web | Requires server-side packaging pipeline (`Shaka Packager` / AWS MediaConvert / FFmpeg HLS muxer) |
| **Widevine `L1` Hardware DRM** | Unlocks studio licensing for `1080p`/`4K HDR`; immune to userspace memory dumping | Requires licensed Widevine server proxy; strictly mandates `SurfaceView`; some phones in the field have a broken `TEE` state and need an automatic `L3` fallback |
| **Media3 `Transformer` over bundled `FFmpeg`** | No GPL question, a small library instead of a large native one, hardware encoding that is faster and uses less battery, no 16 KB page work | Output quality/bitrate control depends on the user's device hardware encoder (`c2.qti.avc.encoder` vs budget SoC encoders) |

### 9 · 🎯 When to use / avoid

| Requirement | Best Choice |
|---|---|
| **Long-form VOD (`> 60 s`), live events, cellular resilience** | **DASH (`.mpd`) or HLS (`.m3u8`)** with `2–4 s` `CMAF` segments. |
| **Short user-generated clips (`< 15 s`) with simple CDN setup** | Progressive `.mp4` encoded with **`-movflags +faststart`** (`moov` atom at byte 0) + `SimpleCache` range prefetching; upgrade to HLS once scale justifies multi-bitrate transcoding. |
| **Paid movies, sports rights, enterprise training protection** | **Widevine DRM** (`C.WIDEVINE_UUID`, `setMultiSession(true)`, `SurfaceView`) + server-side `L3` fallback policy rather than hard blocking `L3` phones. |
| **Client-side camera clip compression / trim / watermark before upload** | **Media3 `Transformer`** (`H.264` + `AAC`, `1080p` or `720p`, HDR->SDR OpenGL tone-mapping). |

### 10 · 🔍 How to observe it
- **Check a device's Widevine `L1`/`L3` level & HDCP state via ADB:**
  `adb shell dumpsys media.drm` prints the active `clearkey` and `widevine` HAL plugins, `securityLevel` (`L1`/`L3`), max HDCP version, and open session counts.
- **Verify `.mp4` `faststart` (`moov` before `mdat`) in CI or backend:**
  Run `ffprobe -v trace sample.mp4 2>&1 | grep -E "type:'(moov|mdat)'"`—`moov` **must appear above `mdat`**, or progressive Android clients will issue extra round-trip HTTP `Range` requests to the end of the file before playing frame 1.
- **Inspect `Transformer` hardware vs software path:** Check `ExportResult.videoEncoderName` and `ExportResult.optimizationResult`. The first names the encoder that ran, and its name shows whether it is hardware. The second says whether the trim optimisation was used.

### 11 · 📚 References
- [Media3 Digital Rights Management (Widevine DRM)](https://developer.android.com/media/media3/exoplayer/drm) — `DrmConfiguration`, `multiSession`, and offline licenses.
- [Media3 Adaptive Streaming (DASH & HLS) & Live Playback](https://developer.android.com/media/media3/exoplayer/live-streaming) — `LiveConfiguration`, target offset, and playback-speed catch-up.
- [Media3 `Transformer` Overview & HDR Tone-Mapping](https://developer.android.com/media/media3/transformer/overview) — hardware transcoding, clipping, effects, and transmux optimizations.
- [AOSP DRM & `MediaCodec` Architecture](https://source.android.com/docs/core/media/drm) — `MediaDrm`, HAL plugins, and `TEE` secure buffer flow.

---

## Legacy MediaPlayer vs Jetpack Media3 (ExoPlayer) vs SoundPool & AAudio

ExoPlayer is not the only way to make a sound. Suppose the cookery app plays a "ding" when a timer ends and a tick for every button. Starting a whole player for a tick is like opening a book to read one letter: by the time it has read, unpacked and decoded, the finger has gone. And in older code you will find `MediaPlayer`, the class that came before, with some faults worth recognising.

### 1 · In one line
🟢 Use Media3's ExoPlayer for anything that streams or lasts longer than a few seconds, `SoundPool` for sounds under a second that must be instant, and `AAudio` through the C++ library Oboe when your own code generates the sound. `MediaPlayer` is only for a small bundled file in an app that cannot afford a library.

The difference between them is *where the decoded sound is*. `SoundPool` decodes a clip once and keeps the raw samples in memory. (Raw samples are called **PCM**: at 48 kHz, stereo, 16 bits, they take `48,000 × 2 × 2 = 192,000` bytes a second.) A player keeps the clip compressed and decodes as it goes, which suits an hour of speech and not a click.

### 2 · The problem it solves
These are the faults you will meet in code from before Media3:

| Legacy approach | What it actually cost you in production |
|---|---|
| **`MediaPlayer` strict hidden state machine (`Error (-38, 0)` vs `IllegalStateException`)** | Two distinct failure traps in `android_media_MediaPlayer.cpp`: **(1)** Calling `start()`, `seekTo()`, `pause()`, or `getDuration()` in the wrong state (e.g., `Initialized` or while `prepareAsync()` is still in `Preparing`) silently flips `MediaPlayer` into the **`Error` state (`error (-38, 0)`)**, invokes `OnErrorListener`, and—if no `OnErrorListener` is set or it returns `false`—**spuriously fires `OnCompletionListener`**. **(2)** Calling `setDataSource()` outside `Idle`, calling `prepare()`/`prepareAsync()` in an invalid state (twice or after `start()`), or **calling any method after `release()`** (the #1 lifecycle crash) throws a synchronous **`IllegalStateException`**. |
| **`MediaPlayer.prepare()` on the Main Thread** | `prepare()` blocks synchronously across Binder IPC and performs file/socket I/O plus container header parsing. On slow flash storage or HTTP streams, it freezes the UI thread past `5 s` and triggers an input-dispatch **ANR**. |
| **OS-coupled fragmentation (`NuPlayer` / Stagefright)** | Because `MediaPlayer` lives inside the phone's firmware (`libmediaplayerservice`), an HLS playlist or redirect bug on an Android 12 OEM build stays broken forever on that device—your app update cannot patch the OS framework. |
| **Using `MediaPlayer` / `ExoPlayer` for rapid UI sound effects** | Creating or seeking a streaming pipeline every time a user taps a keypad or collects a game coin incurs `60–150 ms` of demux/pipeline latency and drops rapid overlapping hits. |

### 3 · Why it was designed this way
- **The forcing constraint:** Media workloads span **three very different sizes**:
  1. **Streaming & Long Media (`> 5 s` up to multi-hour `4K` movies)**: Uncompressed PCM/YUV is gigabytes in size, so the engine *must* stream compressed packets incrementally, adapt bitrates (`HLS`/`DASH`), cache encrypted segments, and evolve independent of Android OS updates -> **Jetpack Media3 (`ExoPlayer`)**.
  2. **Ultra-Short Polyphonic SFX (`< 1 s`, e.g., camera shutter, Duolingo chime, game laser)**: A `500 ms` `48 kHz` stereo 16-bit sound is only `48,000 × 2 × 2 × 0.5 = 96 KB` of raw PCM. Keeping `96 KB` uncompressed in shared memory (`ashmem`) eliminates all runtime decoding latency -> **`SoundPool`**.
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
1. Calling `start()`, `seekTo()`, `pause()`, or `getDuration()` prematurely in `Initialized` or `Preparing` (or calling `start()` directly from `Stopped` instead of `prepareAsync() -> Prepared`) drives `android_media_MediaPlayer.cpp` into **`Error (-38, 0)`**—and if no `OnErrorListener` returns `true`, `MediaPlayer` **spuriously fires `OnCompletionListener`**, tricking UI state machines into advancing to the next track.
2. Calling `setDataSource()` outside `Idle`, calling `prepare()`/`prepareAsync()` twice (or after `start()`), or **invoking any method on a `release()`d instance (`End` state)** throws a synchronous **`IllegalStateException`**.
3. Forgetting `release()` (`End`) leaks both the Java JNI global reference and the out-of-process `NuPlayer` client + hardware decoder inside `mediaserver`.

By contrast, **Jetpack Media3 (`ExoPlayer`)** models playback orthogonally using **two independent axes** instead of a fragile 9-node tangle:
- **`playbackState` (`Int`)**: `STATE_IDLE (1)`, `STATE_BUFFERING (2)`, `STATE_READY (3)`, `STATE_ENDED (4)`.
- **`playWhenReady` (`Boolean`)**: Expresses user *intent* ("play as soon as buffered" vs "stay paused"). Calling `player.play()` (`playWhenReady = true`) or `player.seekTo(30_000L)` while still in `STATE_IDLE` or `STATE_BUFFERING` **never enters an error state or throws `IllegalStateException`**—`ExoPlayer` simply records the desired position/intent and begins rendering the instant buffers reach `STATE_READY`.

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
| **2** | Call `seekTo(5_000L)` immediately | 🔴 **Enters `Error (-38, 0)`** — `android_media_MediaPlayer.cpp` rejects `seekTo()` in `Initialized`, invokes `OnErrorListener(-38, 0)`, and if unset/`false` **spuriously fires `OnCompletionListener`**. | 🟢 **`STATE_IDLE`**, `maskingWindowPositionMs = 5_000L` | `ExoPlayer` masks the pending seek locally and applies it once the extractor loads the sample table. |
| **3** | Call `prepareAsync()` / `prepare()` + `play()` (or duplicate `prepareAsync()` / post-`release()` call) | `Preparing` — premature `start()` enters 🔴 **`Error (-38, 0)`** (+ spurious completion); duplicate `prepareAsync()` or any call after `release()` throws synchronous 🔴 **`IllegalStateException`**. | 🟢 **`STATE_BUFFERING`**, `playWhenReady = true`, `isPlaying = false` | `ExoPlayer` decouples user intent (`playWhenReady`) from buffer readiness (`playbackState`). |
| **4** | `400 ms` later: initial `1 s` of audio buffered | `OnPreparedListener` fires -> now `Prepared` -> caller may finally call `seekTo()` + `start()` | 🟢 **`STATE_READY`**, `isPlaying = true` (audio starts at `00:05.000` automatically) | `ExoPlayer` transitions cleanly on its internal playback loop and notifies `Player.Listener` on Main Looper. |

### 6 · ⚠️ Caveats & gotchas
- **`SoundPool` silently fails on clips whose uncompressed PCM exceeds `~1 MB`.** A 12-second stereo `48 kHz` `.ogg` file may only be `180 KB` on disk, yet decompresses to `12 × 192 KB = 2.3 MB` in RAM—`AudioFlinger` rejects the track or truncates it. Keep `SoundPool` clips under `~3–4 seconds` (mono `44.1 kHz` halves RAM vs stereo `48 kHz`).
- **`SoundPool.load()` is asynchronous.** Calling `soundPool.play(soundId, ...)` on the very next line after `soundPool.load(...)` returns `0` (silence) because background decoding hasn't completed. Preload in initialization and gate on `OnLoadCompleteListener`.
- **`MediaPlayer.create(context, R.raw.clip)` calls `prepare()` synchronously inside the factory method.** Do not call `MediaPlayer.create(...)` during frame-sensitive animations or list binding.
- **Media3 artifact alignment:** Every `androidx.media3:media3-*` dependency in your Gradle build **must share the exact same version** in `libs.versions.toml`; mixing `media3-exoplayer:1.11.2` with `media3-session:1.10.0` can cause `NoSuchMethodError` across internal `UnstableApi` bridges.

### 7 · 🧠 Misconceptions
| Common belief | What is actually true |
|---|---|
| *"`ExoPlayer` is a third-party library separate from official Jetpack."* | Deprecated standalone `com.google.android.exoplayer:exoplayer2` was migrated into **Jetpack Media3 (`androidx.media3`)** as Android's official primary media stack. |
| *"`VideoView` uses `ExoPlayer` on newer Android versions."* | `android.widget.VideoView` still wraps legacy `android.media.MediaPlayer` + `SurfaceView` with zero adaptive streaming, zero disk caching, and full reload on configuration change. Use Media3 `PlayerSurface` (Compose) or `PlayerView` (Views). |
| *"`SoundPool` is deprecated because `new SoundPool(...)` has a strikethrough."* | Only the legacy constructor was deprecated in API 21; **`SoundPool.Builder()`** is fully active, supported, and remains the standard Java/Kotlin API for game/UI SFX. |

### 8 · ✅❌ Pros & cons

| Engine | ✅ Strengths | ❌ Costs & Limits |
|---|---|---|
| **Media3 `ExoPlayer`** | Ships in APK (the same behaviour on every Android version it supports); HLS/DASH/SmoothStreaming, Widevine DRM, `SimpleCache`, unified `Player` interface | Adds `~600 KB – 1.2 MB` to AAB post-R8 depending on enabled extractors/modules |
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

## Exercises

Try each one before you open the answer. The first three need only the opening of the chapter.

**1.** A 12-minute talk is offered as one MP4 at 4 Mbps. A listener on a 10 Mbps connection watches 20 seconds and leaves. The player uses its default buffer of 50 seconds. Roughly how many megabytes were downloaded, and how many of them were wasted?

<details>
<summary>Answer</summary>

Downloading runs at `10 ÷ 4 = 2.5` times the speed of watching. After 20 seconds the player could have fetched `20 × 2.5 = 50` seconds of video. It has played 20 of them (a little less, because of the start), so about 30 seconds are in the buffer and it has not yet reached its limit of 50.

Downloaded: `50 s × 4 Mb = 200 Mb = 25 MB`. Watched: `20 × 4 ÷ 8 = 10 MB`. So about 15 MB, more than half, was wasted. On a feed of short clips that are usually abandoned, this is the argument for a smaller `maxBufferMs`.

</details>

**2.** `LessonVideo` starts again from the beginning when the user rotates the phone. Why, and what are two ways to repair it?

<details>
<summary>Answer</summary>

Rotation destroys the Activity and its composition. `remember` forgets the player, `onDispose` releases it, and the new composition builds a new player at position 0.

*Save the position.* Keep a number in `rememberSaveable`, write `player.currentPosition` to it when the screen stops, and call `seekTo(position)` before `prepare()`. This also survives the death of the process. The video still reloads.

*Keep the player.* Build it in a `ViewModel` with the application context and release it in `onCleared()`. The picture continues after a rotation with hardly a gap. It does not survive process death, so a long film should save its position as well. If playback should also go on in the background, neither is enough and the player belongs in a [`MediaSessionService`](#background-playback-mediasessionservice-mediacontroller--audio-focus).

</details>

**3.** A user reports stutter. The log shows `state=2` (buffering) every 20 seconds, a network estimate of 9,000 kbps, a video of 6 Mbps, and no dropped frames. The buffer is always around 1,500 ms. What would you check?

<details>
<summary>Answer</summary>

Buffering points to the network side, yet the network is faster than the video: `9 ÷ 6 = 1.5` seconds arrive per second, so the buffer should grow. It does not. Something stops it from filling.

Look for a custom `LoadControl` with a tiny `maxBufferMs`, copied from an answer about "faster start". With only 1.5 seconds in store, any pause of the network longer than that stops the video. Return to the default durations. The other suspect is an estimate that hides bursts: a server that sends quickly and then pauses. The time stamps of the loads (`onLoadCompleted`) would show the gaps.

</details>

**4.** Keyframes in a 30 fps film are 10 seconds apart. The user seeks to 0:27. How many pictures must be decoded before the right one appears? How would you make dragging the seek bar feel quick?

<details>
<summary>Answer</summary>

The last keyframe before 0:27 is at 0:20. The decoder works through `7 × 30 = 210` pictures and shows the next one. A decoder that manages 300 pictures a second needs 0.7 seconds for it.

While the finger moves, set `SeekParameters.CLOSEST_SYNC`, which jumps to the nearest keyframe and shows it at once. When the finger lifts, seek exactly. On the server side, a keyframe every 2 seconds makes every seek cheaper, at the price of a somewhat larger file.

</details>

**5.** A podcast app keeps ExoPlayer in a `ViewModel`. On a tester's Android 17 phone the sound stops soon after the screen turns off, with no exception. Give the two reasons and the repair.

<details>
<summary>Answer</summary>

First, an app with no visible screen and no foreground service is soon *cached*: the system may freeze its threads or end its process. Second, Android 17 enforces the rule on audio itself. Without a visible Activity or a foreground service, playback is silenced and no exception is thrown.

Move the player into a `MediaSessionService` with the `mediaPlayback` type and let the screen talk to it through a `MediaController`. The service must become a foreground service because of something the user did, such as pressing Play while the app was visible. To confirm the diagnosis, look for `AudioHardening` in Logcat.

</details>

**6.** Paid films show a black picture with sound on some phones, and only 480p on others. Which question do you ask about each group?

<details>
<summary>Answer</summary>

Black with sound: *what surface shows the video?* Pictures protected at level L1 cannot be read by the graphics chip, so `TextureView` shows black. Use `SurfaceView`.

Only 480p: *which security level does the phone report?* Read `securityLevel` from `MediaDrm`. If it is `L3`, the phone decrypts in ordinary software and the licence server is allowed to hold back the better qualities. That is a policy, not a bug in the player. Tell the user, and make sure the 480p version is good.

</details>

You can now play a video, follow it from its address to the pixels, tell a slow network from a slow phone, keep sound playing when the screen is off, and say what protected films need. That covers most apps with sound or pictures. The other chapters of stage 6 stand on their own: [30](30-graphics-shaders-camera-and-connectivity.md) if you *record* pictures, [29](29-ndk-jni-native-and-16kb-pages.md) if a codec of your own is written in C++. If you need neither, go back to the [README's route](README.md).

---

## Precise definitions

The opening introduced these words one at a time. Here they are together, each with what it means and with what a professional has to know about it.

**Container (`MP4`, `WebM`, `MKV`, `MPEG-TS`)**. The **file wrapper / shipping box** that bundles video tracks, multiple audio language tracks, subtitles, and a timing index (`moov` atom in MP4) into one file.

*In practice:* **"Android supports MP4" is meaningless without naming the codecs inside.** In progressive `.mp4`, if the encoder wrote the `moov` index atom at the *end* of a 1 GB file instead of the front (`-movflags +faststart`), playback stalls or fires extra HTTP `Range` requests before frame 1 can decode.

**Codec (`H.264/AVC`, `H.265/HEVC`, `VP9`, `AV1`, `AAC`, `Opus`)**. The **mathematical compression algorithm** (coder + decoder) that shrinks `93 MB/s` of raw pixels (1080p at 30 fps, 1.5 bytes a pixel) down to `3 Mbps` by removing spatial and temporal redundancy.

*In practice:* `H.264` + `AAC` is universally hardware-decoded across every modern Android device. `HEVC` and `AV1` save `~30–50%` bandwidth at equal visual quality, but older or budget SoCs may lack hardware decoders and fall back to battery-draining software decode unless `TrackSelector` checks `MediaCodecList`.

**Extractor / Demuxer**. The parser (`Mp4Extractor`, `MatroskaExtractor`, `TsExtractor`) that reads the container bytes and splits interleaved audio/video chunks into separate timestamped sample streams.

*In practice:* Runs off the UI thread. Media3 ships its own Java extractors inside your APK rather than relying on the OS's `MediaExtractor` (which suffered from OEM-specific parsing bugs on malformed streams).

**Keyframe (`IDR` / `I-frame`) vs `P-frame` & `B-frame`**. An **I-frame** is a complete standalone photograph; **P-frames** store only *forward diffs* ("move those car pixels 4 px right"), and **B-frames** reference both *past and future* frames.

*In practice:* **You can only start decoding cleanly at an `IDR` keyframe.** If keyframes are spaced `10 s` apart (`GOP = 300` frames at `30 fps`), exact seeking to `00:08` forces the decoder to silently decode `240` prior frames from `00:00` before showing a single pixel. Quality switches in HLS/DASH also align strictly to `IDR` segment boundaries.

**Presentation Timestamp (`PTS`)**. The exact **microsecond target timestamp** stamped onto every decoded video frame and audio buffer telling the player *when* that sample must appear on screen or hit the speaker.

*In practice:* Distinct from Decode Timestamp (`DTS`) when `B-frames` decode out of order. `ExoPlayer` locks each video frame's `PTS` to the hardware `AudioTrack` master clock—holding early frames until their target VSYNC or dropping frames that arrive `> 30 ms` late so lips never drift from speech.

**`MediaCodec` (Hardware ASIC vs Software)**. Android's low-level asynchronous byte-buffer/surface bridge to the device's audio and video encoders/decoders (`Codec 2.0` / legacy `OMX`).

*In practice:* Codec names starting with `c2.android.*` or `OMX.google.*` are **CPU software codecs**; vendor prefixes (`c2.qti.*`, `c2.exynos.*`, `c2.mtk.*`) run on **dedicated silicon video blocks**. Hardware instances are a scarce global OS resource (`~4–16` total across the phone).

**`Surface`, `SurfaceView`, `TextureView` & Hardware Composer (`HWC`)**. A `Surface` is the producer end of a graphics **`BufferQueue`**. `SurfaceView` hands buffers to **`SurfaceFlinger`'s Hardware Composer (`HWC`)**—dedicated display silicon that composites layers directly onto the screen—whereas `TextureView` draws video as an OpenGL/Vulkan texture inside your UI tree.

*In practice:* `SurfaceView` + `HWC` uses **zero app GPU shaders**, supports HDR10/Dolby Vision, and is **required for Widevine L1 DRM**. `TextureView` copies every frame through GPU memory, costs extra battery and 1–2 frames latency, and renders a black screen on L1 protected content.

**Adaptive Bitrate (`ABR`: `HLS .m3u8` vs `DASH .mpd`)**. Instead of one giant video file, the server slices video into `2–6 s` keyframe-aligned segments at 5–8 bitrates (`240p` to `4K`) plus a text manifest listing their URLs.

*In practice:* **`HLS` (`HTTP Live Streaming`)** uses UTF-8 `.m3u8` playlists (Apple ecosystem standard, widely supported everywhere); **`MPEG-DASH`** uses XML `.mpd` manifests (codec-agnostic, standard for Widevine Android streaming at YouTube/Netflix). Both support fragmented MP4 (`fMP4` / `CMAF`) segments.

**`LoadControl` Buffer Watermarks**. The thermostat inside `ExoPlayer` deciding when to fetch more bytes from the network and when enough seconds are buffered to start or resume playback.

*In practice:* Controlled by four limits: `minBufferMs` (50 s by default), `maxBufferMs` (50 s), `bufferForPlaybackMs` (1 s, to start) and `bufferForPlaybackAfterRebufferMs` (2 s, to go on after the buffer ran empty). Media3 1.6 lowered the last two from 2.5 s and 5 s. The larger value after a stop keeps an uneven network from starting and stopping the video several times a second.

**`AudioFocus` & Becoming Noisy**. OS protocols coordinating who gets to emit sound (`AudioFocus`) and notifying apps when headphones unplug (`ACTION_AUDIO_BECOMING_NOISY`).

*In practice:* `AudioFocus` has **three distinct losses**: Permanent (`LOSS` -> stop/pause permanently), Transient (`LOSS_TRANSIENT` -> pause during call, auto-resume after), and Duckable (`LOSS_TRANSIENT_CAN_DUCK` -> lower music volume, or **pause speech/podcasts** so words aren't talked over).

**`MediaSession`, `MediaController` & Foreground Service (`FGS`)**. `MediaSession` wraps your `Player` inside a **Foreground Service (`FGS`)**—an OS-prioritized background service paired with a persistent system media notification—while `MediaController` talks to it over Binder IPC.

*In practice:* Promoting `MediaSessionService` to a `mediaPlayback` `FGS` prevents Android's Cached-App Freezer from killing background audio; Android 13+ Quick Settings, Wear OS, Android Auto, and Bluetooth (`AVRCP`) are all external `MediaController` clients talking to that single `MediaSession`.

**Widevine DRM (`L1` vs `L3`, `TEE` vs `REE`)**. Google's Digital Rights Management system separating the SoC's **Trusted Execution Environment (`TEE`)**—hardware-isolated secure silicon like ARM TrustZone—from the **Rich Execution Environment (`REE`)**, the normal OS world running the Linux kernel and your Android app.

*In practice:* **`L1`** decrypts and decodes strictly inside the hardware **`TEE`** into protected memory that **`REE`** code can never read (`1080p` / `4K HDR` allowed). **`L3`** decrypts in software inside `REE` on devices without valid `TEE` keys or with unlocked bootloaders—studios restrict `L3` streams to **`480p SD`**.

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
| **`CacheDataSource` wrapping `OkHttpDataSource` (and `ForwardingPlayer` wrapping `Player`)** | [Decorator](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) ✅ canonical | `CacheDataSource` implements `DataSource` and wraps an upstream `DataSource`, transparently serving cached byte ranges from `SimpleCache` and forwarding cache misses to `OkHttpDataSource`. Likewise, `ForwardingPlayer` intercepts/restricts specific `Player` commands (e.g., disabling `seekForward` during an unskippable ad). |
| **`DefaultAllocator` (`64 KB` `Allocation` blocks in `SampleQueue`) & Shared `ExoPlayer` Pool** | [Object Pool](https://github.com/sachin2dehury/android-design-patterns/blob/main/03-creational-patterns.md) ✅ canonical | Recycles fixed `64 KB` byte arrays across hours of streaming to eliminate ART GC pauses, and pools scarce hardware `MediaCodec` instances across scrolling feed items. |
| **`MediaController` <-> Binder <-> `MediaSession`** | [Proxy](https://github.com/sachin2dehury/android-design-patterns/blob/main/04-structural-patterns.md) & [Mediator](https://github.com/sachin2dehury/android-design-patterns/blob/main/05-behavioral-patterns.md) ✅ canonical | `MediaController` implements the local `Player` interface while marshalling commands across Binder to `MediaSession`, which mediates competing inputs from your Compose UI, Lock Screen, Wear OS, and Bluetooth headset. |

---

## 🎤 Senior-level questions

### Mid-Level Foundations (`Q1–Q4`)

- **Q1 · A junior teammate says *"Our `.mp4` plays on a Pixel 9 but fails with video track unsupported on an older budget phone—doesn't Android support `.mp4`?"* Explain why and how `ExoPlayer` handles it.**
  **A.** `.mp4` (`ISO BMFF`) is only the **container box**, not the **codec** compressing the frames inside. If the backend encoded `.mp4` with `AV1` or `HEVC Main 10` (`10-bit`), a budget SoC may lack a hardware `MediaCodec` for that profile/level. When served via **HLS/DASH** with a multi-codec ladder (`AV1` + `HEVC` + baseline `H.264`), `ExoPlayer`'s `DefaultTrackSelector` queries `MediaCodecList` on the device and automatically selects the highest-efficiency track the phone's hardware actually decodes.

- **Q2 · How do `android.media.MediaPlayer`'s two failure modes—`Error (-38, 0)` vs synchronous `IllegalStateException`—differ in native `android_media_MediaPlayer.cpp`, and how did `ExoPlayer` eliminate both?**
  **A.** In `android_media_MediaPlayer.cpp`, calling transport/query methods like `start()`, `seekTo()`, `pause()`, or `getDuration()` in an invalid state (such as `Initialized` or while `prepareAsync()` is still in `Preparing`) transitions `MediaPlayer` to the **`Error` state (`error (-38, 0)`)** and invokes `OnErrorListener`—and if no `OnErrorListener` is set or it returns `false`, `MediaPlayer` **spuriously fires `OnCompletionListener`**. Meanwhile, **synchronous `IllegalStateException`** is thrown when calling `setDataSource()` outside `Idle`, calling `prepare()`/`prepareAsync()` in an invalid state (twice or after `start()`), or **calling any method after `release()`** (the #1 lifecycle crash, mitigated in legacy code by nulling the reference on `release()` and returning `true` from `OnErrorListener`). `ExoPlayer` eliminates that entire tangle by separating **buffer readiness (`playbackState`: `IDLE`, `BUFFERING`, `READY`, `ENDED`)** from **user intent (`playWhenReady: Boolean`)** with local Main-Looper masking state—so calling `seekTo()` and `play()` before `prepare()` finishes simply queues the target timestamp and starts once buffers cross `bufferForPlaybackMs`.

- **Q3 · Why does `ExoPlayer` throw `Player is accessed on the wrong thread` when queried from `Dispatchers.IO`, and does calling `ExoPlayer` on the Main Thread cause UI jank?**
  **A.** `ExoPlayerImpl` confines all public state reads and mutations to a single `applicationLooper` (Main Thread by default) so listeners and UI state never suffer lock contention, race conditions, or AB-BA mutex deadlocks. It does **not** cause UI jank because `ExoPlayerImpl` performs zero I/O or decoding—it merely updates lightweight in-memory fields and posts an asynchronous message to `ExoPlayerImplInternal`'s background `ExoPlayer:Playback` `HandlerThread`, while network reads (`Loader`), demuxing, and `MediaCodec` rendering run entirely off the Main Thread.

- **Q4 · Why should you pause visible video playback in `ON_STOP` instead of `ON_PAUSE`, even on Android 10+ (`API 29+`) where split-screen supports multi-resume?**
  **A.** While `API 29+` **multi-resume** keeps visible split-screen and desktop-windowed Activities `RESUMED`, `ON_PAUSE` **still fires while your video remains 100% visible** whenever the Activity enters **Picture-in-Picture (`PiP`)** (which runs in the `PAUSED`/`STARTED` state across all API levels), when a **translucent dialog/sheet** (permission prompt, share sheet) opens on top, or when unfocused in **`API 24–28` split-screen**. Pausing in `ON_STOP` (while saving manual pause intent via `playWhenReady` and resuming in `ON_START`) pauses video *only* when the window actually stops being visible.

### Senior Internals (`Q5–Q9`)

- **Q5 · Walk through `SurfaceView` vs `TextureView` at the `SurfaceFlinger` / GPU level. Why does Widevine `L1` DRM render a black screen on `TextureView`?**
  **A.** `SurfaceView` owns a separate `BLASTBufferQueue` layer punched through the app window (`PorterDuff.Mode.CLEAR`), allowing `MediaCodec` to queue decoded `GraphicBuffer`s straight to **`SurfaceFlinger`'s Hardware Composer (`HWC`) overlay plane** with zero app GPU copies. `TextureView` wraps a `SurfaceTexture` sampled by your app's non-secure OpenGL/Vulkan `RenderThread` shader on every frame before compositing into the UI buffer. Under Widevine `L1`, `c2.*.decoder.secure` writes frames into hardware-isolated `GRALLOC_USAGE_PROTECTED` memory that neither the CPU nor untrusted app GPU contexts are permitted to read—so `TextureView` samples zeroes/black while `AudioTrack` keeps playing audio.

- **Q6 · Why does `DefaultLoadControl` define BOTH `bufferForPlaybackMs` (`1 s`) and `bufferForPlaybackAfterRebufferMs` (`2 s`)?**
  **A.** **Hysteresis against stall oscillation.** On initial start or explicit seek, a small value such as `1 s` minimizes **Time To First Frame (`TTFF`)** under the optimistic assumption that throughput matches or exceeds the chosen track's bitrate. Once an unplanned mid-stream buffer underrun occurs, the network has *proven* its current throughput fell below playback consumption rate; requiring twice as much before resuming gives `BandwidthMeter` + `AdaptiveTrackSelection` enough cushion to downshift bitrates and prevents the video from starting and stopping several times a second. It cannot help if even the lowest quality needs more than the network delivers.

- **Q7 · How does `ExoPlayer` keep video and audio lip-synced over a 2-hour movie without drifting?**
  **A.** The crystal oscillator driving the audio DAC (`48,000 Hz`) and the system monotonic clock (`SystemClock.elapsedRealtime()`) drift slightly over hours. Whenever audio is present, `MediaCodecAudioRenderer` acts as the **Master `MediaClock`**, deriving exact media time from `AudioTrack.getTimestamp()` (actual hardware frames played out to speakers minus audio latency). On every `doSomeWork()` tick, `MediaCodecVideoRenderer` compares each decoded video frame's `PTS` against that audio master clock—passing exact nanosecond presentation timestamps to `MediaCodec.releaseOutputBuffer(index, releaseTimeNs)` and dropping late video frames if decoding lags behind audio.

- **Q8 · Why does a podcast app need `C.AUDIO_CONTENT_TYPE_SPEECH` while a music app uses `C.AUDIO_CONTENT_TYPE_MUSIC` when `handleAudioFocus = true`?**
  **A.** When a navigation or assistant app requests transient duckable focus (`AUDIOFOCUS_GAIN_TRANSIENT_MAY_DUCK`), lowering background music volume to `20%` (`CONTENT_TYPE_MUSIC`) preserves pleasant ambiance. Lowering a podcast host's voice to `20%` underneath spoken turn-by-turn directions (`CONTENT_TYPE_SPEECH`) causes two people to talk at once and forces the user to manually rewind `15 s`. Setting `AUDIO_CONTENT_TYPE_SPEECH` instructs `ExoPlayer`'s `AudioFocusManager` to **pause automatically on duck requests** and resume at the exact syllable when navigation speech ends.

- **Q9 · Why does seeking to `01:14:07` in a video sometimes feel instantaneous (`30 ms`) and on another stream take `700 ms`, even when both segments are already cached locally?**
  **A.** **GOP (Group of Pictures) length / `IDR` keyframe spacing and `SeekParameters`.** `P-frames` and `B-frames` store motion deltas relative to prior reference frames, so `MediaCodec` cannot decode `01:14:07` directly unless an `IDR` keyframe sits right there. If the encoder placed keyframes `10 s` apart (`01:14:00`), **exact seeking (`SeekParameters.EXACT`, default)** must silently decode `7 seconds` (`210–420` frames) from `01:14:00` up to `01:14:07` before rendering. For fast scrubbing previews or long videos with sparse keyframes, setting `player.setSeekParameters(SeekParameters.CLOSEST_SYNC)` snaps immediately to the nearest keyframe in `< 30 ms`.

### Staff Architecture & System Design (`Q10–Q12`)

- **Q10 · Production telemetry shows `MediaCodec$CryptoException: ERROR_KEY_NOT_LOADED` (`missing key`) 8 seconds into playback only for users on fast Wi-Fi watching DRM content. Diagnose the root cause.**
  **A.** Adaptive tracks with separate `PSSH` boxes / separate license requests (or key rotation) without `setMultiSession(true)`. Playback started at `480p SD` (`PSSH_SD` -> `KID_SD` license loaded into a single `DrmSession`), `BandwidthMeter` measured fast Wi-Fi over the first two `4 s` segments, and `AdaptiveTrackSelection` upshifted at `00:08` to `1080p HD`, whose `AdaptationSet` carries **distinct `PSSH_HD` initialization data requiring its own license session** (unlike single-license manifests that return all `KID`s in one keybag). With default `multiSession = false`, `DefaultDrmSessionManager` maintains only one session and cannot open a second session for `PSSH_HD` while `KID_SD` finishes rendering. Enabling `.setMultiSession(true)` in `MediaItem.DrmConfiguration.Builder` fixes it immediately.

- **Q11 · Your team wants to bundle `ffmpeg-kit` / native `libffmpeg.so` solely to trim user-selected gallery clips to `30 s` and shrink `4K` to `1080p` before uploading. How do you evaluate and push back as a Staff Engineer?**
  **A.** Reject bundling FFmpeg for standard MP4/MOV camera clips on four concrete grounds:
  1. **Binary bloat:** Often adds `~15–30 MB` for each processor type (ABI) to the download.
  2. **16 KB Page Size & Maintenance:** Prebuilt native `.so` archives frequently fail Google Play's **16 KB alignment** check for 64-bit libraries, which applies to apps targeting API 35 and higher (`Ch. 29`), and archived wrappers (`ffmpeg-kit` was officially retired) leave CVE & NDK maintenance on your team.
  3. **Licensing:** Enabling `libx264` triggers **GPLv2+** copyleft obligations across linked binaries.
  4. **Battery & Speed:** Software CPU encoding uses far more battery than the phone's hardware encoder and can heat the phone until it slows down.
  Replace it with **`androidx.media3:media3-transformer`** (`ClippingConfiguration` + `Presentation.createForShortSide(1080)` + `HDR_MODE_TONE_MAP_HDR_TO_SDR_USING_OPEN_GL`), which uses hardware `MediaCodec` silicon, copies the compressed data unchanged where it can (*transmuxing*), and adds little to the app.

- **Q12 · System Design: Design an Instagram Reels / TikTok short-form vertical video feed on Android (`0 ms`-feel start, zero `MediaCodec` crashes, offline/subway resilience, metered data friendliness, and QoE observability).**
  **A.** Structure the design across **five concrete layers**:
  1. **Wire & Media Format Contract (Backend Collaboration):** Serve `CMAF fMP4` HLS/DASH with `2 s` `IDR`-aligned segments (or faststart progressive MP4s for `< 10 s` clips) across a `360p` / `540p` / `720p` / `1080p` `HEVC` + `H.264` ladder, plus a tiny `WebP`/`AVIF` **exact Frame-0 poster URL** (`~15 KB`) embedded in the feed JSON API response.
  2. **Storage & Prefetch Pipeline (`0` Decoders Used):** Maintain **one `@Singleton` `SimpleCache`** (`200–300 MB` `LeastRecentlyUsedCacheEvictor` + `StandaloneDatabaseProvider`) backed by your singleton `OkHttpClient` (or `Cronet` QUIC engine). A scroll-aware **Preload Coordinator** (`DefaultPreloadManager` or prioritized `CacheWriter` queue) cancels stale lookaheads on fast flings and prefetches the first `2–3 seconds` (`~500 KB – 1.5 MB`) of `settledPage + 1` and `settledPage + 2` onto flash storage—giving subway/elevator riders 2–3 instant videos ahead.
  3. **Decoder & Surface Management:** Never create `ExoPlayer` per item. Use **1 shared `ExoPlayer`** (or a `2`-player ping-pong pool gated by `CodecCapabilities.maxSupportedInstances > 6` and `ActivityManager.isLowRamDevice == false`), bound strictly to `settledPage`'s `PlayerSurface(SURFACE_TYPE_SURFACE_VIEW)`. Keep the Frame-0 `AsyncImage` poster visible while `loadedMediaId != reel.id || rememberPresentationState(player).coverSurface` (`onRenderedFirstFrame`) so neither Page `N`'s old frame nor a black frame ever flashes.
  4. **Network & Lifecycle Hygiene:** Cap `DefaultLoadControl` `maxBufferMs` to `12_000 ms` (so abandoning a 60 s Reel at second 2 never downloads the remaining 58 s), cap `maxVideoBitrate` on `ConnectivityManager.isActiveNetworkMetered`, pause in `ON_STOP` (supporting PiP, translucent sheets, and multi-window), apply `Modifier.keepScreenOn()` while playing, and support mute/unmute state synchronized with `AudioFocus`.
  5. **QoE Telemetry:** Log **TTFF (`p50 < 150 ms`, `p95 < 400 ms`)**, **Cache Hit Ratio on Byte 0 (`target > 85%` on `N+1` swipes)**, **Rebuffer Ratio (`< 0.5%`)**, **`onDroppedVideoFrames`**, and **`ExoPlaybackException` error codes bucketed by `Build.MODEL` + decoder name** to catch buggy vendor hardware codecs and blocklist/fallback per model remotely.

---

## ✅ Best practices checklist

- 🔴 **Never instantiate one `ExoPlayer` per `LazyColumn` or `VerticalPager` item**; hardware `MediaCodec` decoders are a scarce OS-wide resource (`~4–16` total)—share a single `ExoPlayer` (or strictly bounded 2-player pool) across the feed.
- 🔴 **Always invoke `ExoPlayer` and `Transformer` methods on their single `applicationLooper` (Main Thread)**; hop with `withContext(Dispatchers.Main.immediate)` before reading `currentPosition` or calling `pause()`/`release()` from background coroutines.
- 🔴 **Always call `player.release()`** in `DisposableEffect.onDispose`, `ViewModel.onCleared()`, or `MediaSessionService.onDestroy()`; `player.stop()` gives back the decoders but leaves the player and its thread alive.
- 🔴 **Use `SurfaceView` (`SURFACE_TYPE_SURFACE_VIEW`), never `TextureView`, for standard and DRM video**; `TextureView` breaks Widevine `L1` protected buffers (black screen), drops HDR headroom, and burns extra GPU battery on every frame.
- 🔴 **Construct at most ONE `SimpleCache` instance per directory per process (`@Singleton`)**; opening a second `SimpleCache` on the same folder crashes immediately with `IllegalStateException`.
- 🔴 **For background playback, declare `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK` and `android:foregroundServiceType="mediaPlayback"`** on the `MediaSessionService`, and release every UI `MediaController` with `MediaController.releaseFuture(future)`. If sound goes on with the screen off, also set a wake mode (`setWakeMode`, with the `WAKE_LOCK` permission): `C.WAKE_MODE_LOCAL` keeps the processor awake and `C.WAKE_MODE_NETWORK` the Wi-Fi as well. Add `MediaButtonReceiver` together with `onPlaybackResumption` if a headset key should start playback after the process has ended.
- 🔴 **Set `setMultiSession(true)` on `MediaItem.DrmConfiguration`** whenever adaptive `SD`/`HD`/audio tracks carry distinct `PSSH` boxes / separate license requests or use live key rotation.
- 🟠 **Pause visible video in `ON_STOP` and resume in `ON_START`—never in `ON_PAUSE`**—preserving manual user pause (`playWhenReady`) so Picture-in-Picture, translucent dialogs, and `API 24–28` split-screen keep playing smoothly while visible.
- 🟠 **Enable both `setAudioAttributes(attrs, /* handleAudioFocus = */ true)` and `setHandleAudioBecomingNoisy(true)`**, choosing `C.AUDIO_CONTENT_TYPE_SPEECH` for podcasts/audiobooks (auto-pause on Maps prompts) and `C.AUDIO_CONTENT_TYPE_MUSIC` for music (auto-duck).
- 🟠 **Share your app's singleton `OkHttpClient` via `OkHttpDataSource.Factory`** (or `CronetDataSource.Factory` for HTTP/3 QUIC) rather than spawning an isolated default HTTP stack inside `ExoPlayer`.
- 🟠 **Keep `loadedMediaId != item.id || rememberPresentationState(player).coverSurface` (or `PlayerView` shutter) backed by a Frame-0 poster thumbnail** so switching `MediaItem`s or surfaces never flashes black or leaks the previous video's last frame for 1 VSYNC.
- 🟠 **Align all `androidx.media3:media3-*` artifacts to the exact same version** in `libs.versions.toml` to prevent runtime `NoSuchMethodError` across internal Media3 module boundaries.
- 🟠 **Encode progressive `.mp4` files with `-movflags +faststart` (`moov` atom at the start of the file)**, and prefer `CMAF fMP4` HLS/DASH with `CBCS` encryption for multi-platform VOD/Live streaming.
- 🟠 **Cap `maxBufferMs` (`10–15 s` for short feeds, `30–50 s` for VOD) and apply `TrackSelectionParameters` bitrate caps on metered cellular networks** so abandoned streams do not waste user data plans.
- 🟠 **Use `SoundPool.Builder` for `< 1 s` UI/game sound effects (`< 1 MB` decoded PCM)** instead of spinning up `ExoPlayer` or `MediaPlayer` per tap.
- 🟠 **Use `androidx.media3:media3-transformer` for client-side video trimming, scaling, and HDR-to-SDR tone-mapping** before upload rather than bundling a heavy native FFmpeg `.so`, with its licence duties.
- 🟢 **Read `player.currentPosition` for the seek bar every `200–500 ms` while playing, and rarely or on events while paused**, isolating the slider state inside a leaf composable so the video surface parent never recomposes.
- 🟢 **Attach `EventLogger()` in debug builds and custom `AnalyticsListener` QoE metrics in production** (`TTFF`, rebuffer ratio, `onDroppedVideoFrames`, `Widevine securityLevel`, and codec name).
- 🟢 **Verify hardware overlay scanout (`DEVICE` vs `CLIENT` in `adb shell dumpsys SurfaceFlinger`)** and active decoder counts (`adb shell dumpsys media.player`) on physical mid-range devices before shipping feed changes.
- 🟢 **Gracefully handle Widevine `L3` devices** on your license backend (serving `480p/540p SD` with `FLAG_SECURE`) rather than hard-crashing playback when an OEM firmware downgrades `TEE` security level.

---

**Previous:** [← 27 · CI/CD, GitHub Actions, Jenkins & Release Automation](27-cicd-github-actions-jenkins-release.md) · **Index:** [README](README.md) · **Next:** [29 · NDK, JNI, Native C++ & 16 KB Memory Pages →](29-ndk-jni-native-and-16kb-pages.md)
