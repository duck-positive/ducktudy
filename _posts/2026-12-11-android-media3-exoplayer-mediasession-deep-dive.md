---
layout: post
title: "Android Media3 ExoPlayer 심화: MediaSession·백그라운드 재생·적응형 스트리밍 완전 정복"
date: 2026-12-11
categories: [android]
tags: [android, media3, exoplayer, mediasession, kotlin, streaming]
---

Jetpack Media3는 Google이 2022년에 출시한 차세대 미디어 프레임워크로, 기존에 별도로 존재하던 ExoPlayer, MediaSession Compat, MediaBrowser를 하나의 통합된 라이브러리로 묶은 것입니다. 이 글에서는 Media3 ExoPlayer의 핵심 아키텍처를 이해하고, 실전 플레이리스트 큐 관리부터 `MediaSessionService`를 활용한 백그라운드 재생까지 완전하게 구현하는 방법을 다룹니다.

---

## 1. 개념 설명: Jetpack Media3 아키텍처

### 모듈 구조

`androidx.media3` 패키지는 목적별로 분리된 모듈로 구성됩니다.

| 모듈 | 역할 |
|---|---|
| `media3-exoplayer` | 핵심 플레이어 엔진 |
| `media3-ui` | PlayerView, StyledPlayerView 등 UI 컴포넌트 |
| `media3-session` | MediaSession, MediaController 통합 |
| `media3-exoplayer-hls` | HLS 적응형 스트리밍 지원 |
| `media3-exoplayer-dash` | DASH 적응형 스트리밍 지원 |
| `media3-transformer` | 미디어 변환 및 트랜스코딩 |

### ExoPlayer 내부 구조

ExoPlayer는 각 레이어를 독립적으로 교체할 수 있는 플러그인 아키텍처로 설계되어 있습니다.

```
Player (인터페이스)
  └── ExoPlayer (구현체)
        ├── Renderer[]          → 오디오·비디오·텍스트 렌더러 (교체 가능)
        ├── TrackSelector       → 트랙 선택 전략 (DefaultTrackSelector)
        ├── LoadControl         → 버퍼링 전략 (DefaultLoadControl)
        ├── MediaSource.Factory → MediaItem → MediaSource 변환
        └── Extractor[]         → 컨테이너 포맷 파서 (MP4, MKV, etc.)
```

Media3의 핵심 설계 원칙은 **Player 인터페이스의 공유**입니다. `ExoPlayer`, `MediaController` 모두 `Player` 인터페이스를 구현하기 때문에, `PlayerView`나 Jetpack Compose의 `PlayerSurface`는 로컬/원격 플레이어를 구분하지 않고 동일하게 연결할 수 있습니다.

---

## 2. 왜 필요한가: 기존 MediaPlayer의 한계

Android 기본 `MediaPlayer` API는 다음과 같은 근본적인 한계를 갖습니다.

**1. 싱글 미디어 소스만 지원**
플레이리스트나 큐 관리 기능이 없어, 복수 트랙을 재생하려면 완전히 새로운 `MediaPlayer` 인스턴스를 생성해야 합니다.

**2. 불투명한 상태 머신**
`prepare()` → `start()` → `pause()` → `stop()` → `reset()`으로 이어지는 복잡한 상태 전환 로직은 순서를 조금만 어겨도 `IllegalStateException`을 던집니다.

**3. 적응형 스트리밍 미지원**
HLS(`.m3u8`), DASH(`.mpd`) 등의 적응형 스트리밍 프로토콜을 기본으로 지원하지 않습니다.

**4. 커스터마이징 불가**
비디오 처리 파이프라인이나 버퍼링 전략에 개입할 방법이 없습니다.

ExoPlayer(Media3)는 이 모든 문제를 해결합니다. 완전한 플레이리스트 큐, 단순화된 `Player.STATE_*` 상태 머신, HLS·DASH 내장 지원, 그리고 `Renderer`부터 `LoadControl`까지 완전한 커스터마이징을 제공합니다.

### MediaSession 통합이 필요한 이유

앱이 백그라운드로 전환되어도 음악이 재생되고, 잠금 화면의 미디어 컨트롤과 블루투스 헤드셋 버튼이 정상 동작하려면 반드시 `MediaSession`과 통합해야 합니다. Media3의 `MediaSessionService`는 `PlayerNotificationManager` 없이도 알림 UI를 자동으로 제공하며, Android Auto, Google Assistant, WearOS 등 외부 클라이언트 연동도 지원합니다.

---

## 3. 실제 구현 예제 1: ExoPlayer 초기화와 플레이리스트 큐 관리

### Gradle 의존성

```kotlin
// build.gradle.kts (Module: app)
dependencies {
    val media3Version = "1.4.1"
    implementation("androidx.media3:media3-exoplayer:$media3Version")
    implementation("androidx.media3:media3-exoplayer-hls:$media3Version")
    implementation("androidx.media3:media3-exoplayer-dash:$media3Version")
    implementation("androidx.media3:media3-ui:$media3Version")
    implementation("androidx.media3:media3-session:$media3Version")
}
```

### ExoPlayer 초기화 및 큐 관리

```kotlin
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.common.MediaMetadata
import androidx.media3.common.Player
import androidx.media3.exoplayer.DefaultLoadControl
import androidx.media3.exoplayer.DefaultTrackSelector
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.ui.PlayerView

class VideoPlayerActivity : AppCompatActivity() {

    private lateinit var player: ExoPlayer
    private lateinit var playerView: PlayerView

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_video_player)
        playerView = findViewById(R.id.player_view)
        initializePlayer()
    }

    private fun initializePlayer() {
        // 버퍼링 전략 커스터마이징
        val loadControl = DefaultLoadControl.Builder()
            .setBufferDurationsMs(
                /* minBufferMs= */ 15_000,
                /* maxBufferMs= */ 50_000,
                /* bufferForPlaybackMs= */ 2_500,
                /* bufferForPlaybackAfterRebufferMs= */ 5_000
            )
            .build()

        // 트랙 선택 전략 (최대 비트레이트 1Mbps 제한)
        val trackSelector = DefaultTrackSelector(this).apply {
            setParameters(
                buildUponParameters()
                    .setMaxVideoBitrate(1_000_000)
                    .setPreferredAudioLanguage("ko")
                    .build()
            )
        }

        player = ExoPlayer.Builder(this)
            .setLoadControl(loadControl)
            .setTrackSelector(trackSelector)
            .setHandleAudioBecomingNoisy(true) // 이어폰 뽑을 때 자동 일시정지
            .build()
            .also { exoPlayer ->
                playerView.player = exoPlayer

                // 오디오 집중 관리 활성화
                exoPlayer.setAudioAttributes(
                    AudioAttributes.Builder()
                        .setUsage(C.USAGE_MEDIA)
                        .setContentType(C.AUDIO_CONTENT_TYPE_MOVIE)
                        .build(),
                    /* handleAudioFocus= */ true
                )

                // 플레이리스트 구성 (MP4 + HLS 혼합)
                val playlist = listOf(
                    MediaItem.Builder()
                        .setUri("https://example.com/episode1.mp4")
                        .setMediaId("ep_001")
                        .setMediaMetadata(
                            MediaMetadata.Builder()
                                .setTitle("에피소드 1")
                                .setArtist("Ducktudy")
                                .setTrackNumber(1)
                                .build()
                        )
                        .build(),
                    MediaItem.Builder()
                        .setUri("https://example.com/episode2/playlist.m3u8") // HLS
                        .setMediaId("ep_002")
                        .setMediaMetadata(
                            MediaMetadata.Builder()
                                .setTitle("에피소드 2 (HLS 스트림)")
                                .setTrackNumber(2)
                                .build()
                        )
                        .build(),
                )

                exoPlayer.setMediaItems(playlist, /* startIndex= */ 0, /* startPositionMs= */ 0)
                exoPlayer.repeatMode = Player.REPEAT_MODE_OFF
                exoPlayer.shuffleModeEnabled = false
                exoPlayer.prepare()
                exoPlayer.playWhenReady = true

                // 이벤트 리스너 등록
                exoPlayer.addListener(object : Player.Listener {
                    override fun onPlaybackStateChanged(playbackState: Int) {
                        when (playbackState) {
                            Player.STATE_BUFFERING -> showLoadingSpinner(true)
                            Player.STATE_READY     -> showLoadingSpinner(false)
                            Player.STATE_ENDED     -> showNextEpisodeUI()
                            Player.STATE_IDLE      -> { /* 초기 상태 또는 오류 후 */ }
                        }
                    }

                    override fun onPlayerError(error: androidx.media3.common.PlaybackException) {
                        android.util.Log.e("ExoPlayer", "재생 오류: ${error.errorCodeName}", error)
                    }

                    override fun onMediaItemTransition(
                        mediaItem: MediaItem?,
                        reason: Int
                    ) {
                        // 트랙 전환 시 UI 업데이트
                        updateNowPlayingUI(mediaItem?.mediaMetadata?.title?.toString())
                    }
                })
            }
    }

    // 큐 동적 조작 메서드
    fun addToQueue(uri: String, title: String) {
        val item = MediaItem.Builder()
            .setUri(uri)
            .setMediaMetadata(MediaMetadata.Builder().setTitle(title).build())
            .build()
        player.addMediaItem(item)
    }

    fun moveItem(fromIndex: Int, toIndex: Int) = player.moveMediaItem(fromIndex, toIndex)
    fun removeCurrentItem() = player.removeMediaItem(player.currentMediaItemIndex)

    override fun onStart() { super.onStart(); player.play() }
    override fun onStop() { super.onStop(); player.pause() }
    override fun onDestroy() { player.release(); super.onDestroy() }

    private fun showLoadingSpinner(show: Boolean) { /* UI 처리 */ }
    private fun showNextEpisodeUI() { /* 다음 에피소드 버튼 표시 */ }
    private fun updateNowPlayingUI(title: String?) { /* 현재 재생 중 표시 */ }
}
```

**핵심 포인트:**

- `ExoPlayer.Builder`는 `LoadControl`, `TrackSelector` 등을 체이닝으로 교체 가능
- `setHandleAudioBecomingNoisy(true)`로 이어폰 연결 해제 시 자동 일시정지
- `setMediaItems()`로 플레이리스트를 한 번에 등록하고 `prepare()` 한 번으로 초기화
- `addMediaItem()`, `moveMediaItem()`, `removeMediaItem()`으로 실시간 큐 조작 가능

---

## 4. 실제 구현 예제 2: MediaSessionService로 백그라운드 재생 구현

백그라운드 재생을 위해서는 별도의 `Service`가 필요합니다. Media3의 `MediaSessionService`는 `PlayerNotificationManager` 없이 미디어 알림을 자동으로 제공합니다.

### PlaybackService 구현

```kotlin
import android.app.PendingIntent
import android.content.Intent
import androidx.media3.common.AudioAttributes
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.session.MediaSession
import androidx.media3.session.MediaSessionService
import com.google.common.util.concurrent.Futures
import com.google.common.util.concurrent.ListenableFuture

class PlaybackService : MediaSessionService() {

    private var mediaSession: MediaSession? = null

    override fun onCreate() {
        super.onCreate()

        val audioAttributes = AudioAttributes.Builder()
            .setUsage(C.USAGE_MEDIA)
            .setContentType(C.AUDIO_CONTENT_TYPE_MUSIC)
            .build()

        val player = ExoPlayer.Builder(this)
            .setAudioAttributes(audioAttributes, /* handleAudioFocus= */ true)
            .setHandleAudioBecomingNoisy(true)
            .build()

        // 알림 클릭 시 열릴 Activity
        val sessionActivityIntent = PendingIntent.getActivity(
            this, 0,
            Intent(this, VideoPlayerActivity::class.java),
            PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
        )

        mediaSession = MediaSession.Builder(this, player)
            .setSessionActivity(sessionActivityIntent)
            .setCallback(object : MediaSession.Callback {
                /**
                 * 외부 컨트롤러(Android Auto, Assistant 등)가 미디어 항목을 추가할 때 호출.
                 * MediaItem에 URI가 없을 수 있으므로 여기서 설정해야 함.
                 */
                override fun onAddMediaItems(
                    mediaSession: MediaSession,
                    controller: MediaSession.ControllerInfo,
                    mediaItems: MutableList<MediaItem>
                ): ListenableFuture<MutableList<MediaItem>> {
                    val resolvedItems = mediaItems.map { item ->
                        item.buildUpon()
                            .setUri(item.requestMetadata.mediaUri)
                            .build()
                    }.toMutableList()
                    return Futures.immediateFuture(resolvedItems)
                }
            })
            .build()
    }

    // Service에 연결된 컨트롤러에게 세션을 반환
    override fun onGetSession(controllerInfo: MediaSession.ControllerInfo): MediaSession? =
        mediaSession

    override fun onTaskRemoved(rootIntent: Intent?) {
        // 재생 중이 아니면 서비스 종료
        val player = mediaSession?.player
        if (player?.playWhenReady == false || player?.mediaItemCount == 0) {
            stopSelf()
        }
    }

    override fun onDestroy() {
        mediaSession?.run {
            player.release()
            release()
            mediaSession = null
        }
        super.onDestroy()
    }
}
```

### AndroidManifest.xml 등록

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />

<application ...>
    <service
        android:name=".PlaybackService"
        android:exported="true"
        android:foregroundServiceType="mediaPlayback">
        <intent-filter>
            <action android:name="androidx.media3.session.MediaSessionService" />
        </intent-filter>
    </service>
</application>
```

### Activity에서 MediaController로 연결

```kotlin
class VideoPlayerActivity : AppCompatActivity() {

    private var mediaController: MediaController? = null
    private lateinit var controllerFuture: ListenableFuture<MediaController>

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val sessionToken = SessionToken(
            this, ComponentName(this, PlaybackService::class.java)
        )
        controllerFuture = MediaController.Builder(this, sessionToken).buildAsync()
        controllerFuture.addListener({
            mediaController = controllerFuture.get()
            playerView.player = mediaController // MediaController도 Player 구현
        }, MoreExecutors.directExecutor())
    }

    override fun onDestroy() {
        MediaController.releaseFuture(controllerFuture)
        super.onDestroy()
    }
}
```

**아키텍처 흐름:**

```
Activity/Fragment
    │ 연결 (Binder IPC)
    ▼
MediaController  ──implements──▶  Player 인터페이스
    │ IPC 명령 전달
    ▼
MediaSession  (PlaybackService 내부)
    │ 직접 호출
    ▼
ExoPlayer  (실제 재생 엔진)
```

`MediaController`가 `Player` 인터페이스를 구현하기 때문에 `PlayerView`에 직접 연결할 수 있고, UI 코드는 로컬/원격 플레이어를 구분하지 않아도 됩니다. 이것이 Media3의 가장 강력한 설계 원칙입니다.

---

## 5. 주의사항 및 팁

### 1. 반드시 `player.release()` 호출

`release()` 없이 `Activity`가 종료되면 미디어 디코더, `Surface`, 오디오 트랙 등의 시스템 리소스가 해제되지 않아 메모리 누수가 발생합니다. `onDestroy()`에서 항상 호출하세요.

### 2. `@OptIn(UnstableApi::class)` 처리

Media3는 API를 `@StableApi`와 `@UnstableApi`로 구분합니다. `DefaultLoadControl`, `DefaultTrackSelector` 등 고급 커스터마이징 API는 `@UnstableApi`에 해당하여 Lint 경고가 발생합니다. 이진 호환성이 보장되지 않을 수 있음을 인지하고 `@OptIn(UnstableApi::class)`로 명시적으로 사용을 선언하세요.

```kotlin
@androidx.annotation.OptIn(androidx.media3.common.util.UnstableApi::class)
private fun buildLoadControl(): DefaultLoadControl { ... }
```

### 3. HLS/DASH 비트레이트 적응 모니터링

```kotlin
player.addListener(object : Player.Listener {
    override fun onTracksChanged(tracks: androidx.media3.common.Tracks) {
        tracks.groups.forEach { group ->
            if (group.isSelected) {
                val format = group.getTrackFormat(group.selectedIndex)
                Log.d("Track", "현재 비트레이트: ${format.bitrate / 1000} kbps")
            }
        }
    }
})
```

### 4. 오프라인 캐시 적용 (`SimpleCache`)

반복 재생이 많은 콘텐츠는 `SimpleCache`로 네트워크 비용을 절감할 수 있습니다.

```kotlin
val cache = SimpleCache(
    File(cacheDir, "media_cache"),
    LeastRecentlyUsedCacheEvictor(500L * 1024 * 1024), // 500MB 캐시
    StandaloneDatabaseProvider(this)
)

val dataSourceFactory = CacheDataSource.Factory()
    .setCache(cache)
    .setUpstreamDataSourceFactory(DefaultHttpDataSource.Factory())

val player = ExoPlayer.Builder(this)
    .setMediaSourceFactory(
        DefaultMediaSourceFactory(this).setDataSourceFactory(dataSourceFactory)
    )
    .build()
```

### 5. API 24 미만 생명주기 차이

API 24 이상에서는 `onStart()`/`onStop()`에서 재생을 제어하고, API 23 이하에서는 `onResume()`/`onPause()`에서 제어해야 합니다. `MediaSessionService`를 사용하면 Service가 플레이어를 소유하므로 이 복잡성이 사라집니다.

### 6. 기존 ExoPlayer 2.x에서 마이그레이션

패키지 경로만 변경하면 대부분의 API가 호환됩니다:

```
com.google.android.exoplayer2  →  androidx.media3
```

Google이 제공하는 마이그레이션 스크립트(`media3-migration.sh`)를 사용하면 Gradle 파일과 소스 코드를 자동으로 변환할 수 있습니다.

---

## 마무리

Jetpack Media3 ExoPlayer는 단순한 미디어 플레이어를 넘어, 완전한 미디어 재생 플랫폼입니다. `DefaultTrackSelector`를 통한 세밀한 트랙·비트레이트 제어, `MediaSessionService`를 통한 백그라운드 재생과 외부 컨트롤러 통합, `SimpleCache`를 통한 오프라인 재생까지 모든 미디어 앱의 요구사항을 커버합니다. 특히 `Player` 인터페이스를 중심으로 한 통합 설계 덕분에 UI 레이어는 로컬·원격 플레이어를 구분할 필요가 없어, 코드 복잡도가 크게 줄어듭니다. 기존 ExoPlayer 2.x 프로젝트를 사용 중이라면 마이그레이션 스크립트를 활용해 지금 바로 Media3로 전환하는 것을 권장합니다.

## 참고 자료
- [Jetpack Media3 공식 문서](https://developer.android.com/media/media3)
- [Media3 ExoPlayer 마이그레이션 가이드](https://developer.android.com/media/media3/exoplayer/migration-guide)
- [AndroidX Media3 GitHub 저장소](https://github.com/androidx/media)
