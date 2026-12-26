---
layout: post
title: "Android Media3 Transformer 심화: 하드웨어 가속 비디오 편집·트랜스코딩·이펙트 완전 정복"
date: 2026-12-26
categories: [android, flutter]
tags: [android, media3, transformer, video-editing, transcoding, kotlin, jetpack]
---

## Media3 Transformer란?

스마트폰 카메라 성능이 비약적으로 향상되면서, 앱 내에서 비디오를 편집·변환·가공하는 수요가 폭발적으로 증가했습니다. 과거에는 이런 작업을 위해 FFmpeg 바이너리를 NDK로 빌드하거나, `MediaCodec`을 직접 조작하는 복잡한 파이프라인을 구성해야 했습니다. 이 접근법은 작동하지만, 수천 줄의 보일러플레이트 코드와 디바이스 호환성 문제라는 대가를 치러야 했습니다.

Jetpack Media3의 **Transformer API**는 이 문제를 해결하기 위해 설계된 고수준 미디어 편집 라이브러리입니다. `MediaCodec` 위에서 하드웨어 가속 디코딩·인코딩을 처리하고, OpenGL을 통해 그래픽 이펙트를 적용합니다. 개발자는 복잡한 코덱 협상이나 버퍼 관리를 신경 쓰지 않고, 선언적인 API로 원하는 편집 작업을 기술하기만 하면 됩니다.

Transformer는 **Android 6.0 Marshmallow(API 23) 이상**을 지원하며, 다양한 디바이스에서 일관된 동작을 보장하는 워크어라운드가 내장되어 있습니다.

---

## 왜 Transformer가 필요한가?

### 기존 방식의 한계

**FFmpeg + NDK 방식**의 가장 큰 문제는 APK 크기입니다. 멀티 아키텍처(arm64, x86_64, x86)를 지원하려면 FFmpeg 바이너리만으로 20~40MB가 추가됩니다. 또한 소프트웨어 인코딩이기 때문에 속도가 느리고 배터리를 많이 소모합니다. 라이선스 문제(LGPL/GPL)도 상업 앱에서 걸림돌이 됩니다.

**`MediaCodec` 직접 사용**은 하드웨어 가속을 활용할 수 있지만, 그 대신 개발자가 직접 처리해야 할 사항이 너무 많습니다:
- 비동기 콜백과 버퍼 큐 관리
- 디코더 ↔ 인코더 간 Surface 연결
- 오디오/비디오 타임스탬프 동기화
- EOS(End of Stream) 신호 처리
- 디바이스별 버그 워크어라운드

**Transformer가 제공하는 것:**
- 선언적 API로 복잡한 파이프라인을 추상화
- 하드웨어 코덱(MediaCodec) 기반 고속 처리
- OpenGL 기반 비디오 이펙트 적용
- 형식이 동일할 경우 재인코딩 없이 **트랜스먹싱(transmuxing)** 으로 처리하여 품질 손실 없이 고속 출력
- ExoPlayer와 동일한 이펙트를 공유하여 미리보기와 내보내기 간 일관성 보장

---

## 실제 구현 예제

### 환경 설정

`build.gradle.kts`에 다음 의존성을 추가합니다:

```kotlin
implementation("androidx.media3:media3-transformer:1.11.2")
implementation("androidx.media3:media3-effect:1.11.2")
implementation("androidx.media3:media3-common:1.11.2")
// 비디오 미리보기에 ExoPlayer도 함께 사용하는 경우
implementation("androidx.media3:media3-exoplayer:1.11.2")
```

> **중요:** Media3 모듈은 모두 같은 버전을 사용해야 합니다. ExoPlayer와 Transformer의 버전이 다르면 런타임 충돌이 발생합니다.

Java 8 지원도 활성화해야 합니다:

```kotlin
android {
    compileOptions {
        targetCompatibility = JavaVersion.VERSION_1_8
    }
}
```

---

### 예제 1 — 비디오 트리밍과 H.265 트랜스코딩

가장 흔한 사용 사례인 비디오의 특정 구간을 잘라내고, 압축 효율이 높은 H.265(HEVC) 포맷으로 변환하는 전체 흐름입니다.

```kotlin
import androidx.media3.common.MediaItem
import androidx.media3.common.MimeTypes
import androidx.media3.transformer.EditedMediaItem
import androidx.media3.transformer.ExportException
import androidx.media3.transformer.ExportResult
import androidx.media3.transformer.Composition
import androidx.media3.transformer.Transformer
import java.io.File

class VideoEditingUseCase(private val context: Context) {

    private var transformer: Transformer? = null

    fun trimAndTranscode(
        inputUri: Uri,
        startMs: Long,
        endMs: Long,
        onProgress: (Int) -> Unit,
        onComplete: (File) -> Unit,
        onError: (ExportException) -> Unit,
    ) {
        // 1. 클리핑 구성 — 시작/종료 타임스탬프 지정
        val clippedItem = MediaItem.Builder()
            .setUri(inputUri)
            .setClippingConfiguration(
                MediaItem.ClippingConfiguration.Builder()
                    .setStartPositionMs(startMs)
                    .setEndPositionMs(endMs)
                    .build()
            )
            .build()

        // 2. EditedMediaItem — 오디오 제거 없이 그대로 유지
        val editedMediaItem = EditedMediaItem.Builder(clippedItem).build()

        // 3. 출력 파일 경로 준비
        val outputFile = File(context.cacheDir, "trimmed_${System.currentTimeMillis()}.mp4")

        // 4. Transformer 구성
        // - H.265 비디오 출력 (동일 포맷이면 transmuxing으로 자동 최적화)
        // - 트림 최적화 실험적 기능 활성화 (키프레임 경계까지만 재인코딩)
        val listener = object : Transformer.Listener {
            override fun onCompleted(composition: Composition, result: ExportResult) {
                onComplete(outputFile)
            }

            override fun onError(
                composition: Composition,
                result: ExportResult,
                exception: ExportException,
            ) {
                onError(exception)
            }
        }

        transformer = Transformer.Builder(context)
            .setVideoMimeType(MimeTypes.VIDEO_H265)
            .setAudioMimeType(MimeTypes.AUDIO_AAC)
            .experimentalSetTrimOptimizationEnabled(true) // 트림 최적화
            .addListener(listener)
            .build()

        transformer!!.start(editedMediaItem, outputFile.absolutePath)

        // 5. 500ms 간격으로 진행률 폴링
        val handler = Handler(Looper.getMainLooper())
        val progressHolder = ProgressHolder()
        handler.post(object : Runnable {
            override fun run() {
                val state = transformer!!.getProgress(progressHolder)
                if (state == Transformer.PROGRESS_STATE_AVAILABLE) {
                    onProgress(progressHolder.progress)
                }
                if (state != Transformer.PROGRESS_STATE_NOT_STARTED) {
                    handler.postDelayed(this, 500)
                }
            }
        })
    }

    fun cancel() {
        transformer?.cancel()
        transformer = null
    }
}
```

**핵심 포인트:**
- `setClippingConfiguration`으로 트리밍 범위를 선언합니다. Transformer가 내부적으로 타임스탬프를 계산해 필요한 프레임만 처리합니다.
- `experimentalSetTrimOptimizationEnabled(true)`를 활성화하면, 시작 지점의 GOP(Group of Pictures) 경계까지만 재인코딩하고 나머지는 원본 샘플을 그대로 붙여 넣어 처리 시간을 대폭 단축합니다.
- `Transformer.start()`는 비동기로 즉시 반환되므로, 메인 스레드를 블록하지 않습니다. 완료/오류 콜백은 메인 스레드에서 호출됩니다.

---

### 예제 2 — 비디오 스케일 조정과 회전 이펙트 적용

4K 영상을 소셜 미디어 업로드에 적합한 480p로 다운스케일하면서, 90도 회전을 적용하는 예제입니다.

```kotlin
import androidx.media3.effect.Presentation
import androidx.media3.effect.ScaleAndRotateTransformation
import androidx.media3.transformer.Effects

fun applyVideoEffects(
    inputUri: Uri,
    outputPath: String,
    context: Context,
): Transformer {
    // 1. 비디오 이펙트 목록 구성
    // Presentation: 출력 해상도를 480p 높이로 비율 유지하며 조정
    // ScaleAndRotateTransformation: 90도 시계 방향 회전
    val videoEffects = listOf(
        Presentation.createForHeight(480),
        ScaleAndRotateTransformation.Builder()
            .setRotationDegrees(90f)
            .build(),
    )

    // 2. Effects 객체 — 오디오 프로세서는 없으므로 빈 리스트
    val effects = Effects(
        /* audioProcessors = */ emptyList(),
        /* videoEffects = */ videoEffects,
    )

    // 3. EditedMediaItem에 이펙트 적용
    val editedItem = EditedMediaItem.Builder(MediaItem.fromUri(inputUri))
        .setEffects(effects)
        .build()

    // 4. Transformer — 포맷 변환 없이 이펙트만 적용
    //    출력 포맷을 명시하지 않으면 입력 포맷을 유지
    val transformer = Transformer.Builder(context)
        .addListener(object : Transformer.Listener {
            override fun onCompleted(composition: Composition, result: ExportResult) {
                // result.videoEncoderName: 사용된 하드웨어 코덱 이름 로깅에 유용
                Log.d("Transformer", "Done. Encoder: ${result.videoEncoderName}, " +
                    "Size: ${result.fileSizeBytes} bytes")
            }

            override fun onError(
                composition: Composition,
                result: ExportResult,
                exception: ExportException,
            ) {
                Log.e("Transformer", "Error: ${exception.errorCode}", exception)
            }
        })
        .build()

    transformer.start(editedItem, outputPath)
    return transformer
}
```

**이펙트 파이프라인 동작 원리:**

Transformer의 이펙트 프레임워크는 `videoEffects` 리스트를 받아 내부적으로 GL 셰이더 프로그램의 시퀀스로 변환합니다. 연속된 행렬 변환(스케일, 회전 등)처럼 셰이더 하나로 합칠 수 있는 경우에는 자동으로 최적화됩니다. 이는 GPU 메모리 왕복 횟수를 줄여 성능을 향상시킵니다.

**ExoPlayer 미리보기와 연동:**

동일한 `Effects` 객체를 ExoPlayer에 전달하면, 내보내기 전에 최종 결과를 미리 볼 수 있습니다:

```kotlin
val exoPlayer = ExoPlayer.Builder(context).build()
exoPlayer.setVideoEffects(videoEffects) // 동일한 videoEffects 리스트 재사용
exoPlayer.setMediaItem(MediaItem.fromUri(inputUri))
exoPlayer.prepare()
```

이를 통해 "What You See Is What You Get(WYSIWYG)" UX를 구현할 수 있습니다.

---

## 주의사항과 실전 팁

### 1. 트랜스먹싱(Transmuxing) 자동 최적화를 활용하라

출력 MIME 타입을 입력과 동일하게 설정하거나 별도로 지정하지 않으면, Transformer는 자동으로 트랜스먹싱 모드로 전환합니다. 이 경우 비디오·오디오 샘플을 디코딩·재인코딩하지 않고 컨테이너만 바꿔 담기 때문에 처리 속도가 비약적으로 빨라지고 화질 손실이 없습니다.

```kotlin
// 입력이 H.264 MP4라면, 아래 설정 시 오디오만 AAC 트랜스코딩,
// 비디오는 transmuxing 처리
Transformer.Builder(context)
    .setAudioMimeType(MimeTypes.AUDIO_AAC) // 오디오만 지정
    // .setVideoMimeType(...) 를 생략하면 비디오는 transmuxing
    .build()
```

### 2. 트림 최적화의 제한 조건을 파악하라

`experimentalSetTrimOptimizationEnabled`는 편리하지만, 아래 조건을 모두 만족해야 적용됩니다:
- 단일 MP4 입력 파일
- 비디오 이펙트 없음(또는 no-op 이펙트, 90도 배수 회전만 허용)
- 인코더 프로파일/레벨이 입력 포맷과 호환

조건이 맞지 않으면 Transformer가 자동으로 일반 내보내기로 폴백하며, `ExportResult.OptimizationResult`에 결과가 기록됩니다. 이 필드를 로깅해두면 운영 중 디버깅에 유용합니다.

### 3. MP4 Edit List 트리밍과 프라이버시 위험

`experimentalSetMp4EditListTrimEnabled(true)`는 비디오를 재인코딩하지 않고 편집 리스트(edit list) 메타데이터만 삽입하여 트리밍 효과를 냅니다. 처리 속도가 매우 빠르지만, **실제 비디오 샘플은 파일에 그대로 존재**합니다. 이를 지원하지 않는 플레이어에서는 편집 전 영상 전체가 재생될 수 있고, 파일을 공유할 경우 "삭제"한 부분이 그대로 포함될 수 있습니다. 민감한 콘텐츠를 다루는 앱에서는 반드시 일반 트랜스코딩 방식을 사용하세요.

### 4. 동시 Transformer 인스턴스와 코덱 자원 경쟁

하드웨어 비디오 코덱은 디바이스에서 동시에 열 수 있는 인스턴스 수가 제한적입니다(보통 2~4개). 여러 변환 작업을 동시에 실행하면 `ExportException`이 발생할 수 있습니다. 큐 기반으로 순차 처리하거나, 사용자가 화면을 벗어날 때 `transformer.cancel()`을 반드시 호출하여 코덱을 반납하세요.

```kotlin
// ViewModel에서 관리 예시
override fun onCleared() {
    super.onCleared()
    activeTransformer?.cancel()
}
```

### 5. 이미지를 비디오로 변환하기

Transformer는 정적 이미지를 비디오 클립으로 변환하는 것도 지원합니다. 슬라이드쇼 앱이나 사진 기반 릴스 편집 기능을 구현할 때 활용할 수 있습니다:

```kotlin
val imageMediaItem = MediaItem.Builder()
    .setUri(imageUri)
    .setImageDurationMs(5_000L) // 5초짜리 클립
    .build()

val editedImageItem = EditedMediaItem.Builder(imageMediaItem)
    .setFrameRate(30) // 30fps로 비디오 생성
    .build()
```

이미지 입력 시에도 `Effects`를 적용해 스케일, 회전, 커스텀 GL 셰이더를 추가할 수 있습니다.

### 6. 스레딩 주의사항

`Transformer` 인스턴스는 반드시 단일 스레드(대부분 메인 스레드)에서 접근해야 합니다. `start()`, `cancel()`, `getProgress()` 모두 같은 스레드에서 호출하고, 리스너 콜백도 동일한 스레드에서 실행됩니다. 내부 인코딩 작업은 백그라운드에서 처리되므로 UI 블록은 발생하지 않습니다.

---

## 정리

Android Media3 Transformer는 비디오 편집의 복잡성을 대폭 줄여주는 강력한 도구입니다.

| 기능 | Transformer | 직접 MediaCodec | FFmpeg |
|------|------------|-----------------|--------|
| 코드 복잡도 | 낮음 | 매우 높음 | 낮음(래퍼 사용 시) |
| 하드웨어 가속 | ✅ | ✅ | ❌ (소프트웨어) |
| APK 크기 영향 | 최소 | 없음 | 20~40MB 증가 |
| 디바이스 호환성 | 내장 워크어라운드 | 직접 처리 필요 | 호환 |
| ExoPlayer 미리보기 연동 | ✅ | ❌ | ❌ |
| 라이선스 | Apache 2.0 | N/A | LGPL/GPL |

트리밍, 트랜스코딩, 이펙트 적용이 필요한 미디어 앱이라면 Transformer를 최우선으로 검토하세요. 단순 포맷 변환부터 커스텀 GL 셰이더 이펙트까지, 대부분의 비디오 편집 요구사항을 커버할 수 있습니다.

## 참고 자료
- [Media3 Transformer 공식 문서](https://developer.android.com/media/media3/transformer)
- [Media3 Transformer 시작 가이드](https://developer.android.com/media/media3/transformer/getting-started)
- [Media3 Transformer 변환 옵션](https://developer.android.com/media/media3/transformer/transformations)
- [androidx/media GitHub 저장소 — Transformer 데모 앱](https://github.com/androidx/media/tree/release/demos/transformer)
