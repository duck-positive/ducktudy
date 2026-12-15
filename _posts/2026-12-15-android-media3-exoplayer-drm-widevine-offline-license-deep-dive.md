---
layout: post
title: "Android Media3 ExoPlayer DRM 심화: Widevine L1/L3·OfflineLicenseHelper·커스텀 DrmSessionManager 완전 정복"
date: 2026-12-15
categories: [android, flutter]
tags: [android, media3, exoplayer, drm, widevine, offline, kotlin, streaming, ott]
---

OTT 서비스를 개발하다 보면 반드시 맞닥뜨리는 관문이 바로 **DRM(Digital Rights Management)** 구현입니다. Netflix, 왓챠, 웨이브 같은 플랫폼이 프리미엄 콘텐츠를 안전하게 배포하는 핵심 기술로, Android에서는 Media3 ExoPlayer와 Widevine의 조합이 사실상 표준입니다. 이 글에서는 단순한 재생 설정을 넘어 오프라인 라이선스 관리, 토큰 자동 갱신 커스텀 콜백까지 OTT 서비스 수준의 DRM 구현을 완전히 정복합니다.

## DRM이란 무엇인가

DRM은 디지털 콘텐츠의 불법 복제와 무단 배포를 막는 기술 체계입니다. Android에서 가장 널리 쓰이는 DRM 시스템은 Google의 **Widevine**이며, 세 가지 보안 레벨로 구분됩니다.

**Widevine L1** — 가장 높은 보안 등급입니다. 콘텐츠 복호화와 디코딩이 모두 TEE(Trusted Execution Environment, 신뢰 실행 환경) 안에서 이루어집니다. 프리미엄 OTT 서비스 대부분이 L1을 요구하며, 넷플릭스의 경우 HD 이상 화질을 보려면 L1 인증 기기가 필요합니다.

**Widevine L2** — 복호화는 TEE에서, 디코딩은 외부에서 수행합니다. 현재는 거의 사용되지 않는 과도기 레벨입니다.

**Widevine L3** — 소프트웨어 수준에서만 보호가 이루어집니다. TEE가 없는 기기나 에뮬레이터에서도 동작하지만 보안 강도가 낮아, SD급 화질까지만 허용하는 콘텐츠 사업자가 많습니다.

Android의 `MediaDrm` API가 Widevine에 접근하는 저수준 인터페이스라면, Media3 ExoPlayer는 이를 추상화해 `DrmSessionManager`, `HttpMediaDrmCallback`, `OfflineLicenseHelper` 등의 고수준 API를 제공합니다.

| DRM 스킴 | 최소 Android 버전 | API 레벨 | 지원 스트리밍 형식 |
|---|---|---|---|
| Widevine "cenc" | 4.4 | 19 | DASH, HLS (FMP4) |
| Widevine "cbcs" | 7.1 | 25 | DASH, HLS (FMP4) |
| ClearKey "cenc" | 5.0 | 21 | DASH 전용 |
| PlayReady SL2000 | Android TV | TV | DASH, SmoothStreaming |

## 왜 DRM 구현이 필요한가

**콘텐츠 사업자 요구사항**: 영화사, 드라마 제작사 등은 플랫폼이 DRM으로 불법 복제를 방지하는 것을 계약 조건으로 요구합니다. L1 인증 없이는 4K HDR 콘텐츠 라이선스 자체를 취득할 수 없는 경우도 있습니다.

**오프라인 재생 제어**: 사용자가 콘텐츠를 다운로드해 오프라인으로 볼 수 있도록 허용하더라도, DRM 오프라인 라이선스를 통해 재생 기간과 횟수를 서버에서 제어할 수 있습니다. 라이선스가 만료되면 파일이 남아 있어도 재생이 불가능합니다.

**스크린 레코딩 방지**: L1 Widevine이 적용된 콘텐츠는 Android 보안 레이어를 통해 화면 녹화가 자동으로 차단됩니다.

## 의존성 설정

```kotlin
// build.gradle.kts (Module)
dependencies {
    val media3Version = "1.3.1"
    implementation("androidx.media3:media3-exoplayer:$media3Version")
    implementation("androidx.media3:media3-exoplayer-dash:$media3Version")
    implementation("androidx.media3:media3-exoplayer-hls:$media3Version")
    implementation("androidx.media3:media3-ui:$media3Version")
    implementation("androidx.media3:media3-datasource-okhttp:$media3Version")
}
```

## 실제 구현 예제

### 예제 1: Widevine 보호 DASH 콘텐츠 온라인 스트리밍

가장 기본적인 사용 사례입니다. `MediaItem.Builder`에 DRM 설정을 추가하면 ExoPlayer가 자동으로 `DefaultDrmSessionManager`를 구성해 처리합니다.

```kotlin
import androidx.media3.common.C
import androidx.media3.common.MediaItem
import androidx.media3.exoplayer.ExoPlayer
import androidx.media3.ui.PlayerView

class DrmPlayerActivity : AppCompatActivity() {

    private lateinit var player: ExoPlayer

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_drm_player)
        val playerView = findViewById<PlayerView>(R.id.player_view)

        val mediaItem = MediaItem.Builder()
            .setUri("https://storage.googleapis.com/wvmedia/cenc/h264/tears/tears.mpd")
            .setDrmConfiguration(
                MediaItem.DrmConfiguration.Builder(C.WIDEVINE_UUID)
                    .setLicenseUri("https://proxy.uat.widevine.com/proxy?provider=widevine_test")
                    // 실제 서비스에서는 인증 토큰을 헤더에 포함
                    .setLicenseRequestHeaders(
                        mapOf("Authorization" to "Bearer ${getAuthToken()}")
                    )
                    // 키 로테이션이 있는 라이브 스트림이면 true
                    .setMultiSession(false)
                    // 혼합(Clear + Encrypted) 콘텐츠의 디코더 재생성 방지
                    .forceSessionsForAudioAndVideoTracks(false)
                    .build()
            )
            .build()

        player = ExoPlayer.Builder(this).build().also { exoPlayer ->
            playerView.player = exoPlayer
            exoPlayer.setMediaItem(mediaItem)
            exoPlayer.prepare()
            exoPlayer.playWhenReady = true
        }
    }

    override fun onStop() {
        super.onStop()
        player.release()
    }
}
```

**Android 6.0~11 성능 개선**: 해당 범위의 기기에서 DRM 콘텐츠 재생 시 영상이 끊기는 현상이 발생할 수 있습니다. 비동기 버퍼 큐잉을 활성화하면 개선됩니다.

```kotlin
val renderersFactory = DefaultRenderersFactory(this).apply {
    setEnableDecoderFallback(true)
}
// DefaultRenderersFactory에서 비동기 버퍼 큐잉은 기본 활성화 상태(API 23+)
val player = ExoPlayer.Builder(this, renderersFactory).build()
```

### 예제 2: 오프라인 라이선스 완전 생명주기 관리

오프라인 재생은 미디어 파일 다운로드만으로 끝나지 않습니다. **DRM 라이선스(키 세트)**도 별도로 취득하고, 만료 전 갱신하며, 삭제 시 반납해야 합니다. `OfflineLicenseHelper`가 이 과정을 단순화합니다.

```kotlin
import androidx.media3.common.Format
import androidx.media3.datasource.DefaultHttpDataSource
import androidx.media3.exoplayer.drm.DrmSessionEventListener
import androidx.media3.exoplayer.drm.OfflineLicenseHelper

class OfflineLicenseManager(private val context: Context) {

    private val dataSourceFactory = DefaultHttpDataSource.Factory()
        .setDefaultRequestProperties(mapOf("Authorization" to "Bearer $TOKEN"))
    private val eventDispatcher = DrmSessionEventListener.EventDispatcher()

    /**
     * 1단계: 오프라인 라이선스 다운로드.
     * 반환된 keySetId를 Room DB 등에 저장합니다.
     */
    suspend fun downloadLicense(licenseUrl: String, format: Format): ByteArray =
        withContext(Dispatchers.IO) {
            val helper = OfflineLicenseHelper.newWidevineInstance(
                licenseUrl,
                /* forceDefaultLicenseUrl = */ true,
                dataSourceFactory,
                eventDispatcher
            )
            try {
                helper.downloadLicense(format)
            } finally {
                helper.release()
            }
        }

    /**
     * 2단계: 저장된 keySetId로 오프라인 MediaItem 구성.
     * DownloadManager로 받아 둔 로컬 URI와 함께 사용합니다.
     */
    fun buildOfflineMediaItem(localUri: String, keySetId: ByteArray): MediaItem =
        MediaItem.Builder()
            .setUri(localUri)
            .setDrmConfiguration(
                MediaItem.DrmConfiguration.Builder(C.WIDEVINE_UUID)
                    .setKeySetId(keySetId) // 저장된 오프라인 키 세트 ID
                    .build()
            )
            .build()

    /**
     * 3단계: 만료 임박 라이선스 갱신.
     * 7일 미만 남은 경우 자동 갱신합니다.
     */
    suspend fun renewIfExpiringSoon(
        licenseUrl: String,
        keySetId: ByteArray
    ): ByteArray = withContext(Dispatchers.IO) {
        val helper = OfflineLicenseHelper.newWidevineInstance(
            licenseUrl, true, dataSourceFactory, eventDispatcher
        )
        try {
            val (licenseSec, _) = helper.getLicenseDurationRemainingSec(keySetId)
            val sevenDaysInSeconds = 7 * 24 * 3600L
            if (licenseSec < sevenDaysInSeconds) {
                helper.renewLicense(keySetId) // 갱신 후 새 keySetId 반환
            } else {
                keySetId
            }
        } finally {
            helper.release()
        }
    }

    /**
     * 4단계: 콘텐츠 삭제 시 라이선스 반납.
     * 서버 측 대여 카운트 해제를 위해 반드시 호출해야 합니다.
     */
    suspend fun releaseLicense(licenseUrl: String, keySetId: ByteArray) =
        withContext(Dispatchers.IO) {
            val helper = OfflineLicenseHelper.newWidevineInstance(
                licenseUrl, true, dataSourceFactory, eventDispatcher
            )
            try {
                helper.releaseLicense(keySetId)
            } finally {
                helper.release()
            }
        }
}
```

오프라인 재생의 전체 흐름:

1. **다운로드**: `DownloadManager`로 미디어 세그먼트 저장 → `downloadLicense()`로 DRM 키 취득 → `keySetId`를 Room DB에 저장
2. **재생**: 로컬 URI + 저장된 `keySetId`로 `buildOfflineMediaItem()` 구성 → 네트워크 없이 재생 가능
3. **갱신**: 백그라운드 WorkManager로 주기적으로 `renewIfExpiringSoon()` 호출
4. **삭제**: `releaseLicense()`로 서버에 반납 후 로컬 파일 제거

### 예제 3: 커스텀 DrmSessionManager — 토큰 자동 갱신

실제 서비스에서는 OAuth2 액세스 토큰이 DRM 라이선스 요청 도중 만료될 수 있습니다. 커스텀 `MediaDrmCallback`을 구현해 토큰을 자동으로 갱신하세요.

```kotlin
import androidx.media3.exoplayer.drm.DefaultDrmSessionManager
import androidx.media3.exoplayer.drm.FrameworkMediaDrm
import androidx.media3.exoplayer.drm.HttpMediaDrmCallback
import androidx.media3.exoplayer.drm.MediaDrmCallback
import androidx.media3.exoplayer.source.DefaultMediaSourceFactory

class TokenRefreshingDrmCallback(
    private val licenseUrl: String,
    private val tokenProvider: suspend () -> String,
    private val dataSourceFactory: DataSource.Factory
) : MediaDrmCallback {

    override fun executeProvisionRequest(
        uuid: UUID,
        request: ExoMediaDrm.ProvisionRequest
    ): ByteArray {
        // 프로비저닝 요청은 토큰 없이 처리
        return HttpMediaDrmCallback(licenseUrl, dataSourceFactory)
            .executeProvisionRequest(uuid, request)
    }

    override fun executeKeyRequest(
        uuid: UUID,
        request: ExoMediaDrm.KeyRequest
    ): ByteArray {
        // 최신 토큰 획득 (만료 시 자동 갱신 포함)
        val token = runBlocking { tokenProvider() }
        val headersFactory = DefaultHttpDataSource.Factory().apply {
            setDefaultRequestProperties(mapOf("Authorization" to "Bearer $token"))
        }
        return HttpMediaDrmCallback(licenseUrl, headersFactory)
            .executeKeyRequest(uuid, request)
    }
}

// ExoPlayer에 커스텀 DrmSessionManager 적용
fun buildPlayerWithCustomDrm(context: Context): ExoPlayer {
    val drmCallback = TokenRefreshingDrmCallback(
        licenseUrl = "https://your-license-server.com/license",
        tokenProvider = { authRepository.getValidAccessToken() },
        dataSourceFactory = DefaultHttpDataSource.Factory()
    )

    val drmSessionManager = DefaultDrmSessionManager.Builder()
        .setUuidAndExoMediaDrmProvider(
            C.WIDEVINE_UUID,
            FrameworkMediaDrm.DEFAULT_PROVIDER
        )
        .setMultiSession(false)
        .build(drmCallback)

    val mediaSourceFactory = DefaultMediaSourceFactory(context)
        .setDrmSessionManagerProvider { drmSessionManager }

    return ExoPlayer.Builder(context)
        .setMediaSourceFactory(mediaSourceFactory)
        .build()
}
```

## 주의사항과 실전 팁

### 기기의 Widevine 보안 레벨 런타임 확인

사용자 기기가 L1인지 L3인지에 따라 화질 옵션을 다르게 제공할 수 있습니다.

```kotlin
fun getWidevineSecurityLevel(): String {
    // Widevine UUID: edef8ba9-79d6-4ace-a3c8-27dcd51d21ed
    val WIDEVINE_UUID = UUID(-0x121074568629b532L, -0x5c37d8232ae2de13L)
    return try {
        val mediaDrm = MediaDrm(WIDEVINE_UUID)
        val level = mediaDrm.getPropertyString("securityLevel") // "L1", "L2", "L3"
        mediaDrm.close()
        level
    } catch (e: UnsupportedSchemeException) {
        "Unsupported"
    }
}
```

### DRM 세션 이벤트 추적

라이선스 로드 성공/실패를 추적해 사용자에게 적절한 에러 메시지를 표시하세요. `MediaDrmCallbackException`은 HTTP 상태 코드를 담고 있어 서버 오류 진단에 유용합니다.

```kotlin
player.addAnalyticsListener(object : AnalyticsListener {
    override fun onDrmKeysLoaded(eventTime: AnalyticsListener.EventTime) {
        Log.d("DRM", "License loaded at ${eventTime.realtimeMs}")
    }

    override fun onDrmSessionManagerError(
        eventTime: AnalyticsListener.EventTime,
        error: Exception
    ) {
        when (error) {
            is MediaDrmCallbackException -> {
                // HTTP 403 → 인증 실패, 404 → 잘못된 콘텐츠 ID
                Log.e("DRM", "License server error: ${error.responseCode}")
                if (error.responseCode == 403) showLoginExpiredDialog()
            }
            is KeysExpiredException -> {
                Log.e("DRM", "Keys expired — need renewal")
                renewLicenseAndRestart()
            }
            else -> Log.e("DRM", "DRM error: ${error.message}")
        }
    }
})
```

### 멀티 키 콘텐츠와 setMultiSession

SD/HD/4K 트랙이 각각 다른 DRM 키를 사용하는 콘텐츠는 `setMultiSession(true)`를 설정해야 화질 전환이 끊기지 않습니다. 라이브 스트림도 키 로테이션(키 갱신)이 발생하므로 반드시 `true`로 설정하세요.

### 혼합 콘텐츠의 디코더 재생성 방지

Clear(암호화 없는) 구간과 Encrypted 구간이 혼재하는 콘텐츠에서 전환 시 디코더가 재생성되면 화면이 순간 멈출 수 있습니다. `forceSessionsForAudioAndVideoTracks(true)`로 플레이스홀더 DRM 세션을 사용하면 이를 방지할 수 있습니다.

### 오프라인 키 세트의 단일 제한 Known Issue

`OfflineLicenseHelper`는 현재 한 번의 재생에 하나의 오프라인 키 세트만 지원합니다([ExoPlayer #3872](https://github.com/google/ExoPlayer/issues/3872)). 멀티 키 콘텐츠의 오프라인 재생을 지원하려면 라이선스 서버가 한 번의 요청에 모든 키를 함께 응답하도록 구성해야 합니다.

## 정리

Android Media3 ExoPlayer의 DRM 시스템은 세 계층으로 이루어집니다:

1. **하드웨어 레이어**: TEE 기반 Widevine L1 (OEM 구현)
2. **Android 프레임워크**: `MediaDrm` API
3. **Media3 추상화 레이어**: `DrmSessionManager`, `HttpMediaDrmCallback`, `OfflineLicenseHelper`

간단한 스트리밍이라면 `MediaItem.DrmConfiguration.Builder`만으로 충분합니다. 그러나 토큰 자동 갱신, 오프라인 라이선스 생명주기 관리, 멀티 키 콘텐츠 지원이 필요한 OTT 서비스에서는 `OfflineLicenseHelper`와 커스텀 `MediaDrmCallback` 구현이 필수입니다. 특히 오프라인 라이선스의 갱신·반납 흐름을 WorkManager와 연동해 자동화하면 사용자 경험과 운영 효율성을 동시에 높일 수 있습니다.

## 참고 자료
- [Media3 ExoPlayer DRM 공식 가이드](https://developer.android.com/media/media3/exoplayer/drm)
- [androidx.media3.exoplayer.drm 패키지 레퍼런스](https://developer.android.com/reference/androidx/media3/exoplayer/drm/package-summary)
- [OfflineLicenseHelper API 레퍼런스](https://developer.android.com/reference/androidx/media3/exoplayer/drm/OfflineLicenseHelper)
- [DefaultDrmSessionManager API 레퍼런스](https://developer.android.com/reference/androidx/media3/exoplayer/drm/DefaultDrmSessionManager)
