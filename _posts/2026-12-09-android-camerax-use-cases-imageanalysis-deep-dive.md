---
layout: post
title: "Android CameraX 심화: UseCase 아키텍처와 ImageAnalysis로 실시간 프레임 분석 완전 정복"
date: 2026-12-09
categories: [android]
tags: [android, camerax, imageanalysis, camera2, kotlin, imageproxy, lifecycle]
---

현대 Android 카메라 앱을 개발할 때 가장 먼저 떠오르는 고민은 "Camera2 API를 직접 쓸 것인가, CameraX를 쓸 것인가"입니다. Camera2는 강력하지만 세션 관리, 스레드 처리, 디바이스 호환성 대응을 모두 직접 작성해야 하고, 코드 500줄이 넘어가는 보일러플레이트를 감수해야 합니다. CameraX는 이 복잡성을 "UseCase" 추상화로 감춰 주면서도 필요한 경우 Camera2 인터롭 레이어로 세밀한 제어를 허용합니다. 이 글에서는 CameraX의 아키텍처 철학부터 `ImageAnalysis`를 이용한 실시간 프레임 처리, 백프레셔 전략, GPU 버퍼 활용까지 깊이 있게 다룹니다.

---

## CameraX란 무엇이며 왜 필요한가

CameraX는 Jetpack 라이브러리 중 하나로, Camera2 API 위에 올라타는 고수준 래퍼입니다. API level 24(Android 7.0)부터 지원하며, 2024년 현재 안정 버전 1.4.x, 최신 버전은 1.7.x까지 릴리스되어 있습니다.

Camera2를 직접 사용하면 다음을 직접 구현해야 합니다.

- `CameraDevice` 열기/닫기와 세션 재구성
- `CaptureRequest` 빌더 조합 (AF, AE, AWB 모드 등)
- 출력 `Surface` 목록 관리 및 `ImageReader` 버퍼 관리
- 화면 회전에 따른 센서 오리엔테이션 보정
- 디바이스별 하드웨어 레벨 분기 처리

CameraX는 이를 **UseCase** 단위로 추상화합니다. UseCase는 네 가지입니다.

| UseCase | 역할 |
|---|---|
| `Preview` | PreviewView 또는 커스텀 Surface에 프리뷰 표시 |
| `ImageCapture` | 고품질 사진 캡처 및 저장 |
| `ImageAnalysis` | 매 프레임을 CPU/GPU 버퍼로 받아 분석 |
| `VideoCapture` | 오디오 포함 영상 녹화 |

네 가지 UseCase는 동시에 바인딩할 수 있으며, `ProcessCameraProvider.bindToLifecycle()` 하나로 카메라 세션 생명주기가 Activity/Fragment 생명주기와 자동으로 동기화됩니다.

---

## CameraX 아키텍처: CameraController vs CameraProvider

CameraX에는 카메라 앱을 구성하는 두 가지 진입점이 있습니다.

### CameraController (단순성 우선)

`LifecycleCameraController`는 프리뷰·사진 캡처·이미지 분석을 단 몇 줄로 묶어 줍니다. tap-to-focus, pinch-to-zoom도 자동 처리됩니다.

```kotlin
val previewView: PreviewView = viewBinding.previewView
val cameraController = LifecycleCameraController(this)

// 기본 활성 UseCase: Preview + ImageCapture + ImageAnalysis
// VideoCapture를 추가하려면:
cameraController.setEnabledUseCases(
    CameraController.IMAGE_CAPTURE or CameraController.VIDEO_CAPTURE
)
cameraController.bindToLifecycle(this)
previewView.controller = cameraController
```

### CameraProvider (유연성 우선)

세밀한 설정이 필요하면 `ProcessCameraProvider`를 직접 다룹니다. ResolutionSelector, 출력 포맷, 백프레셔 전략 등을 조절할 수 있습니다.

---

## 실전 예제 1: Preview + ImageAnalysis 동시 바인딩

가장 흔한 패턴입니다. 프리뷰를 보여주면서 매 프레임을 분석하는 QR 스캐너, 실시간 번역기, AR 필터가 모두 이 구조를 씁니다.

```kotlin
import androidx.camera.core.*
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.camera.view.PreviewView
import androidx.core.content.ContextCompat
import java.util.concurrent.Executors

class CameraFragment : Fragment() {

    private lateinit var previewView: PreviewView
    private val analysisExecutor = Executors.newSingleThreadExecutor()

    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        previewView = view.findViewById(R.id.previewView)
        startCamera()
    }

    private fun startCamera() {
        val cameraProviderFuture = ProcessCameraProvider.getInstance(requireContext())
        cameraProviderFuture.addListener({
            val cameraProvider = cameraProviderFuture.get()
            bindUseCases(cameraProvider)
        }, ContextCompat.getMainExecutor(requireContext()))
    }

    private fun bindUseCases(cameraProvider: ProcessCameraProvider) {
        // 1. Preview UseCase
        val preview = Preview.Builder().build().also {
            it.setSurfaceProvider(previewView.surfaceProvider)
        }

        // 2. ImageAnalysis UseCase — 비차단 모드로 최신 프레임만 유지
        val imageAnalysis = ImageAnalysis.Builder()
            .setResolutionSelector(
                ResolutionSelector.Builder()
                    .setAspectRatioStrategy(
                        AspectRatioStrategy.RATIO_16_9_FALLBACK_AUTO_STRATEGY
                    )
                    .build()
            )
            .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
            .setOutputImageFormat(ImageAnalysis.OUTPUT_IMAGE_FORMAT_YUV_420_888)
            .build()

        imageAnalysis.setAnalyzer(analysisExecutor) { imageProxy ->
            try {
                val rotationDegrees = imageProxy.imageInfo.rotationDegrees
                analyzeFrame(imageProxy, rotationDegrees)
            } finally {
                // 반드시 close() 호출 — 누락 시 다음 프레임이 전달되지 않음
                imageProxy.close()
            }
        }

        // 3. 카메라 선택 및 단일 bindToLifecycle 호출
        val cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA

        try {
            cameraProvider.unbindAll()
            cameraProvider.bindToLifecycle(
                viewLifecycleOwner,  // Fragment의 viewLifecycleOwner 사용
                cameraSelector,
                preview,
                imageAnalysis
            )
        } catch (e: Exception) {
            Log.e("CameraFragment", "UseCase 바인딩 실패", e)
        }
    }

    private fun analyzeFrame(imageProxy: ImageProxy, rotationDegrees: Int) {
        // YUV_420_888: planes[0] = Y(밝기), planes[1] = U, planes[2] = V
        val yPlane = imageProxy.planes[0]
        val yBuffer = yPlane.buffer
        val ySize = yBuffer.remaining()
        val yArray = ByteArray(ySize)
        yBuffer.get(yArray)

        // 밝기 평균 계산 예시 (QR 스캐너 전처리, 노출 측정 등에 활용)
        val avgLuminance = yArray.map { it.toInt() and 0xFF }.average()
        Log.d("CameraFragment", "평균 밝기: $avgLuminance, 회전: ${rotationDegrees}°")
    }

    override fun onDestroyView() {
        super.onDestroyView()
        analysisExecutor.shutdown()
    }
}
```

**핵심 포인트:**
- `setAnalyzer`의 첫 번째 파라미터는 `Executor`입니다. 메인 스레드가 아닌 별도 스레드에서 프레임을 처리해야 UI가 버벅이지 않습니다.
- `imageProxy.close()`는 `finally` 블록에서 반드시 호출해야 합니다. CameraX는 close가 호출되기 전까지 다음 프레임을 전달하지 않습니다.
- `imageProxy.getImage()`로 꺼낸 `android.media.Image`는 직접 `close()` 하지 마세요. `ImageProxy.close()`가 내부 이미지를 함께 해제합니다.

---

## 백프레셔 전략: 언제 어떤 모드를 쓸까

분석기(Analyzer)가 프레임 처리에 걸리는 시간이 카메라 프레임 간격(30fps → 33ms)보다 길면 프레임이 쌓입니다. CameraX는 두 가지 전략으로 대응합니다.

| 전략 | 상수 | 동작 |
|---|---|---|
| 비차단(기본) | `STRATEGY_KEEP_ONLY_LATEST` | 단일 버퍼에 최신 프레임만 보관, 처리 중 도착한 프레임은 즉시 폐기. Preview는 계속 부드럽게 흐름 |
| 차단 | `STRATEGY_BLOCK_PRODUCER` | `setImageQueueDepth`로 지정한 개수까지 프레임을 큐에 쌓음. 큐가 가득 차면 카메라 센서 자체를 블로킹 — Preview까지 멈춤 |

ML 모델 추론처럼 처리 시간이 가변적인 경우에는 `STRATEGY_KEEP_ONLY_LATEST`를 쓰는 것이 안전합니다. 심박수 측정처럼 모든 프레임이 필요하되 처리가 빠른 경우에만 `STRATEGY_BLOCK_PRODUCER`를 고려하세요.

---

## 실전 예제 2: ImageCapture — 사진 촬영과 저장

`ImageAnalysis`와 `ImageCapture`를 동시에 바인딩해 분석 중 사진도 찍는 패턴입니다.

```kotlin
class PhotoCaptureViewModel(application: Application) : AndroidViewModel(application) {

    private lateinit var imageCapture: ImageCapture

    fun setupImageCapture(): ImageCapture {
        imageCapture = ImageCapture.Builder()
            .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
            .setFlashMode(ImageCapture.FLASH_MODE_AUTO)
            .build()
        return imageCapture
    }

    fun takePhoto(outputDirectory: File, onSuccess: (Uri) -> Unit, onError: (Exception) -> Unit) {
        val photoFile = File(
            outputDirectory,
            "IMG_${System.currentTimeMillis()}.jpg"
        )
        val outputOptions = ImageCapture.OutputFileOptions.Builder(photoFile).build()

        imageCapture.takePicture(
            outputOptions,
            ContextCompat.getMainExecutor(getApplication()),
            object : ImageCapture.OnImageSavedCallback {
                override fun onImageSaved(output: ImageCapture.OutputFileResults) {
                    val savedUri = output.savedUri ?: Uri.fromFile(photoFile)
                    onSuccess(savedUri)
                }

                override fun onError(exception: ImageCaptureException) {
                    onError(exception)
                }
            }
        )
    }
}

// Activity/Fragment에서 세 UseCase를 동시 바인딩
fun bindAllUseCases(
    cameraProvider: ProcessCameraProvider,
    lifecycleOwner: LifecycleOwner,
    preview: Preview,
    imageAnalysis: ImageAnalysis,
    imageCapture: ImageCapture
) {
    cameraProvider.unbindAll()
    val camera = cameraProvider.bindToLifecycle(
        lifecycleOwner,
        CameraSelector.DEFAULT_BACK_CAMERA,
        preview,
        imageAnalysis,
        imageCapture
    )

    // 카메라 줌 제어 예시
    camera.cameraControl.setLinearZoom(0.5f)  // 0.0 ~ 1.0

    // 탭으로 AF 포인트 지정
    val factory = SurfaceOrientedMeteringPointFactory(1f, 1f)
    val point = factory.createPoint(0.5f, 0.5f)
    val action = FocusMeteringAction.Builder(point).build()
    camera.cameraControl.startFocusAndMetering(action)
}
```

---

## 하드웨어 레벨과 동시 UseCase 조합 제약

CameraX는 모든 UseCase 조합을 허용하지 않습니다. 디바이스의 Camera2 하드웨어 레벨에 따라 제약이 달라집니다.

| 하드웨어 레벨 | 허용 조합 |
|---|---|
| `LEGACY` | Preview + ImageCapture |
| `LIMITED` | Preview + ImageCapture + ImageAnalysis (일부) |
| `FULL` | 위 모두 + VideoCapture (스트림 공유 발생 가능) |
| `LEVEL_3` | 최대 조합 가능 |

`Preview + VideoCapture + ImageCapture(또는 ImageAnalysis)`를 동시에 사용하면 `FULL` 이하 디바이스에서 CameraX가 `PRIV` 스트림을 복제(**Stream Sharing**)합니다. 이 경우 처리 부하와 배터리 소비가 늘어납니다. 하드웨어 레벨 확인 방법:

```kotlin
@OptIn(ExperimentalCamera2Interop::class)
fun getHardwareLevel(cameraProvider: ProcessCameraProvider): Int? {
    return CameraSelector.DEFAULT_BACK_CAMERA
        .filter(cameraProvider.availableCameraInfos)
        .firstOrNull()
        ?.let { Camera2CameraInfo.from(it) }
        ?.getCameraCharacteristic(CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL)
}
```

---

## 주의사항과 실전 팁

### 1. Fragment에서는 `viewLifecycleOwner`를 사용하라

`bindToLifecycle(this, ...)` 대신 `bindToLifecycle(viewLifecycleOwner, ...)`를 써야 Fragment의 View 생명주기와 카메라 세션이 올바르게 동기화됩니다. Fragment 인스턴스 자체의 생명주기(`this`)를 넘기면 `onDestroyView` 이후에도 카메라가 살아 있을 수 있습니다.

### 2. `ProcessCameraProvider.unbindAll()`로 세션 정리

설정 변경(예: 전/후면 카메라 전환)이나 UseCase 재구성 전에 `unbindAll()`을 호출하세요. 그렇지 않으면 `IllegalArgumentException`이 발생합니다.

### 3. 이미지 분석 스레드와 UI 업데이트 분리

`setAnalyzer`의 Executor는 항상 UI 스레드 밖에 두세요. 분석 결과를 UI에 반영할 때는 `LiveData`, `StateFlow`, 또는 `Handler(Looper.getMainLooper())`로 전환합니다.

```kotlin
// ViewModel의 StateFlow로 결과 전달
private val _analysisResult = MutableStateFlow("")
val analysisResult: StateFlow<String> = _analysisResult

// Analyzer 내부
imageAnalysis.setAnalyzer(analysisExecutor) { imageProxy ->
    try {
        val result = heavyAnalysis(imageProxy)
        _analysisResult.value = result  // StateFlow는 스레드 안전
    } finally {
        imageProxy.close()
    }
}
```

### 4. 권한 확인 타이밍

`ProcessCameraProvider.getInstance()`는 권한 없이도 호출할 수 있지만, `bindToLifecycle()`은 `CAMERA` 권한이 없으면 `SecurityException`을 던집니다. `ActivityResultContracts.RequestPermission`으로 권한을 받은 직후 바인딩을 호출하세요.

### 5. CameraX 1.7.0 이상에서 Java 11 필요

```kotlin
// build.gradle.kts (Module)
android {
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
    }
    kotlinOptions {
        jvmTarget = "11"
    }
}
```

### 6. Extensions API — 야간 모드, 뷰티 모드

OEM이 지원하는 경우 `ExtensionsManager`로 야간 모드, 뷰티, HDR, 보케 모드를 활성화할 수 있습니다. 단, Extensions 활성화 시 `ImageCapture + Preview` 조합만 보장되며, `ImageAnalysis`나 `VideoCapture`와의 동시 사용은 OEM 구현에 따라 달라집니다.

```kotlin
val extensionsManager = ExtensionsManager.getInstanceAsync(context, cameraProvider).await()
if (extensionsManager.isExtensionAvailable(cameraSelector, ExtensionMode.NIGHT)) {
    val nightSelector = extensionsManager.getExtensionEnabledCameraSelector(
        cameraSelector, ExtensionMode.NIGHT
    )
    cameraProvider.bindToLifecycle(lifecycleOwner, nightSelector, preview, imageCapture)
}
```

---

## 마치며

CameraX는 "카메라 세션 관리"라는 복잡한 문제를 `bindToLifecycle` 한 줄로 해결합니다. 그러나 내부적으로는 Camera2의 `CaptureSession`, `CaptureRequest`, 하드웨어 스트림 조합이 그대로 동작하며, 그 위에 UseCase 추상화와 Lifecycle 연동이 올라탑니다. 디바이스 호환성 문제가 생기면 `Camera2Interop`으로 내려가 CaptureRequest 파라미터를 직접 제어할 수 있습니다. `ImageAnalysis`의 백프레셔 전략과 `ImageProxy.close()` 규칙만 정확히 이해하면, ML Kit 연동부터 커스텀 필터까지 어떤 비전 파이프라인도 CameraX 위에 안정적으로 구축할 수 있습니다.

---

## 참고 자료
- [CameraX 아키텍처 공식 문서](https://developer.android.com/media/camera/camerax/architecture)
- [ImageAnalysis UseCase 공식 문서](https://developer.android.com/media/camera/camerax/analyze)
- [CameraX Getting Started Codelab](https://codelabs.developers.google.com/codelabs/camerax-getting-started)
- [Android Camera Samples (GitHub)](https://github.com/android/camera-samples)
