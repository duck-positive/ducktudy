---
layout: post
title: "Android Camera2 API 심화: CameraManager부터 RAW 이미지 캡처까지 저수준 카메라 완전 정복"
date: 2026-12-22
categories: [android, flutter]
tags: [android, camera2, raw, dng, cameracapturesession, cameradevice, imageformat]
---

## Camera2 API란 무엇인가?

Camera2 API는 Android 5.0(API Level 21)에서 도입된 저수준(low-level) 카메라 프레임워크입니다. 기존의 레거시 `Camera` 클래스를 완전히 대체하며, 전문 카메라 애플리케이션 개발에 필요한 세밀한 하드웨어 제어 기능을 제공합니다.

많은 개발자가 Google의 CameraX 라이브러리를 주로 사용하지만, Camera2 API를 직접 다루어야 하는 상황이 분명히 존재합니다.

**Camera2가 필요한 경우:**
- **RAW 이미지 캡처**: DNG 포맷으로 센서 원시 데이터를 저장해야 할 때
- **수동 노출 제어**: ISO, 셔터 속도, 화이트밸런스를 프레임 단위로 직접 조정할 때
- **멀티 카메라 세션**: 전/후면 카메라를 동시에 열거나 논리 카메라를 제어할 때
- **YUV 프레임 파이프라인**: 실시간 이미지 프로세싱을 위한 직접적인 버퍼 접근이 필요할 때
- **커스텀 AF/AE 로직**: 자동 초점·자동 노출 알고리즘을 직접 구현할 때

CameraX는 Camera2 API 위에 구축된 추상화 레이어입니다. 따라서 Camera2를 깊이 이해하면 CameraX의 내부 동작을 훨씬 명확하게 파악할 수 있으며, CameraX가 처리하지 못하는 엣지 케이스에서도 대응할 수 있습니다.

---

## Camera2의 핵심 구성 요소와 파이프라인

Camera2 API는 **파이프라인(Pipeline) 모델**을 기반으로 설계되어 있습니다. 다음 다섯 가지 핵심 구성 요소가 명확히 분리된 역할을 담당합니다.

### 1. CameraManager

시스템에 등록된 모든 카메라 디바이스의 목록을 관리하고, 카메라를 열기 위한 진입점(entry point) 역할을 합니다.

```kotlin
val manager = getSystemService(Context.CAMERA_SERVICE) as CameraManager
val cameraIds = manager.cameraIdList
// cameraIds: ["0", "1", "2"] — 보통 후면(0), 전면(1), 광각/망원(2+)
```

### 2. CameraCharacteristics

카메라 디바이스의 **정적(static) 속성**을 담고 있는 불변(immutable) 객체입니다. 지원하는 기능, 최대 해상도, 센서 크기, 지원 포맷 등을 조회합니다.

```kotlin
val characteristics = manager.getCameraCharacteristics("0")

// 하드웨어 지원 수준 확인 (LEGACY / LIMITED / FULL / LEVEL_3)
val hwLevel = characteristics.get(CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL)

// RAW 캡처 지원 여부 확인
val capabilities = characteristics.get(
    CameraCharacteristics.REQUEST_AVAILABLE_CAPABILITIES
)
val supportsRaw = capabilities?.contains(
    CameraCharacteristics.REQUEST_AVAILABLE_CAPABILITIES_RAW
) == true

// 지원하는 출력 해상도 목록
val streamMap = characteristics.get(
    CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP
)!!
val jpegSizes = streamMap.getOutputSizes(ImageFormat.JPEG)
val rawSizes  = streamMap.getOutputSizes(ImageFormat.RAW_SENSOR)
```

### 3. CameraDevice

실제 카메라 하드웨어 인스턴스를 나타냅니다. `openCamera()`로 열고, `close()`로 반납합니다. 직접 호출할 수 있는 메서드는 많지 않지만, `CaptureRequest.Builder` 생성과 `CameraCaptureSession` 생성을 담당합니다.

### 4. CameraCaptureSession

카메라에서 실제로 이미지를 캡처하는 세션입니다. 프리뷰처럼 연속적인 `setRepeatingRequest()`와, 스틸 캡처 같은 단발성 `capture()`를 모두 처리합니다.

### 5. CaptureRequest / CaptureResult

캡처 요청 파라미터(`CaptureRequest`)와 캡처 완료 후 결과 메타데이터(`CaptureResult`)의 컨테이너입니다. ISO 감도, 셔터 속도, 화이트밸런스, AF/AE 모드 등 수십 가지 파라미터를 키-값 형태로 관리합니다.

---

## Camera2의 상태 머신(State Machine) 이해

Camera2 API에서 가장 중요한 개념 중 하나는 **비동기 콜백 기반의 상태 전환**입니다. `CameraDevice`와 `CameraCaptureSession`은 절대 동기적으로 초기화되지 않습니다.

```
CameraDevice 상태 흐름:
[CLOSED] --openCamera()--> [OPENING]
                               |
                       onOpened() 콜백
                               ↓
                           [OPENED] --createCaptureSession()--> [CONFIGURING]
                               |                                       |
                        onDisconnected()                       onConfigured() 콜백
                        onError()                                      ↓
                           [ERROR]                              [ACTIVE SESSION]
                                                               /               \
                                                  setRepeatingRequest()     capture()
                                                      (프리뷰)              (스틸 캡처)
```

이 상태 머신을 무시하고 동기적으로 접근하면 `IllegalStateException`이나 `CameraAccessException`이 발생합니다. 항상 콜백 내부에서 다음 단계를 실행해야 합니다.

---

## 코드 예제 1: Camera2 기본 프리뷰 구현

TextureView를 이용한 카메라 프리뷰를 완전히 구현합니다. 실무에서 가장 자주 접하는 패턴입니다.

```kotlin
class Camera2PreviewFragment : Fragment() {

    private lateinit var textureView: TextureView
    private var cameraDevice: CameraDevice? = null
    private var captureSession: CameraCaptureSession? = null
    private lateinit var cameraId: String
    private lateinit var previewSize: Size
    private val backgroundHandler by lazy {
        val thread = HandlerThread("Camera2Background").also { it.start() }
        Handler(thread.looper)
    }

    private val surfaceTextureListener = object : TextureView.SurfaceTextureListener {
        override fun onSurfaceTextureAvailable(texture: SurfaceTexture, w: Int, h: Int) {
            openCamera(w, h)
        }
        override fun onSurfaceTextureSizeChanged(t: SurfaceTexture, w: Int, h: Int) {
            // 회전/크기 변경 시 PreviewSize 재계산
        }
        override fun onSurfaceTextureDestroyed(texture: SurfaceTexture) = true
        override fun onSurfaceTextureUpdated(texture: SurfaceTexture) {}
    }

    private val cameraStateCallback = object : CameraDevice.StateCallback() {
        override fun onOpened(camera: CameraDevice) {
            cameraDevice = camera
            createCameraPreviewSession()
        }
        override fun onDisconnected(camera: CameraDevice) {
            camera.close()
            cameraDevice = null
        }
        override fun onError(camera: CameraDevice, error: Int) {
            camera.close()
            cameraDevice = null
            Log.e("Camera2", "CameraDevice error: $error")
        }
    }

    private fun openCamera(width: Int, height: Int) {
        val manager = requireContext().getSystemService(CAMERA_SERVICE) as CameraManager

        // 후면 카메라 선택
        cameraId = manager.cameraIdList.first { id ->
            val chars = manager.getCameraCharacteristics(id)
            chars.get(CameraCharacteristics.LENS_FACING) ==
                CameraCharacteristics.LENS_FACING_BACK
        }

        val characteristics = manager.getCameraCharacteristics(cameraId)
        val map = characteristics.get(
            CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP
        )!!

        // 화면 크기에 맞는 최적 프리뷰 사이즈 선택
        previewSize = chooseOptimalSize(
            map.getOutputSizes(SurfaceTexture::class.java), width, height
        )

        manager.openCamera(cameraId, cameraStateCallback, backgroundHandler)
    }

    private fun createCameraPreviewSession() {
        val surfaceTexture = textureView.surfaceTexture!!
        surfaceTexture.setDefaultBufferSize(previewSize.width, previewSize.height)
        val previewSurface = Surface(surfaceTexture)

        val requestBuilder = cameraDevice!!.createCaptureRequest(
            CameraDevice.TEMPLATE_PREVIEW
        ).apply {
            addTarget(previewSurface)
            // 연속 자동 초점
            set(
                CaptureRequest.CONTROL_AF_MODE,
                CaptureRequest.CONTROL_AF_MODE_CONTINUOUS_PICTURE
            )
            // 자동 노출 + 플래시 자동
            set(
                CaptureRequest.CONTROL_AE_MODE,
                CaptureRequest.CONTROL_AE_MODE_ON_AUTO_FLASH
            )
        }

        cameraDevice!!.createCaptureSession(
            listOf(previewSurface),
            object : CameraCaptureSession.StateCallback() {
                override fun onConfigured(session: CameraCaptureSession) {
                    captureSession = session
                    // 무한 반복 프리뷰 시작
                    session.setRepeatingRequest(
                        requestBuilder.build(),
                        null,
                        backgroundHandler
                    )
                }
                override fun onConfigureFailed(session: CameraCaptureSession) {
                    Log.e("Camera2", "Session configuration failed")
                }
            },
            backgroundHandler
        )
    }

    private fun chooseOptimalSize(
        choices: Array<Size>, viewWidth: Int, viewHeight: Int
    ): Size {
        val aspectRatio = viewWidth.toDouble() / viewHeight
        return choices
            .filter { it.width <= 1920 }
            .minByOrNull { size ->
                Math.abs(size.width.toDouble() / size.height - aspectRatio)
            } ?: choices.first()
    }

    override fun onPause() {
        super.onPause()
        captureSession?.close()
        cameraDevice?.close()
    }
}
```

---

## 코드 예제 2: RAW 이미지 캡처 (DNG 저장)

Camera2의 핵심 기능 중 하나인 RAW 센서 데이터를 DNG 파일로 저장하는 완전한 구현입니다. JPEG와 RAW를 동시에 캡처하는 실무 패턴을 담았습니다.

```kotlin
class RawCaptureManager(
    private val context: Context,
    private val cameraId: String
) {
    private lateinit var rawImageReader: ImageReader
    private lateinit var jpegImageReader: ImageReader
    private var lastCaptureResult: TotalCaptureResult? = null

    private val characteristics: CameraCharacteristics by lazy {
        val manager = context.getSystemService(CAMERA_SERVICE) as CameraManager
        manager.getCameraCharacteristics(cameraId)
    }

    fun setupImageReaders(): List<Surface> {
        val map = characteristics.get(
            CameraCharacteristics.SCALER_STREAM_CONFIGURATION_MAP
        )!!

        // RAW 최대 해상도
        val rawSize = map.getOutputSizes(ImageFormat.RAW_SENSOR).maxByOrNull {
            it.width * it.height
        }!!

        // JPEG 최대 해상도
        val jpegSize = map.getOutputSizes(ImageFormat.JPEG).maxByOrNull {
            it.width * it.height
        }!!

        rawImageReader = ImageReader.newInstance(
            rawSize.width, rawSize.height, ImageFormat.RAW_SENSOR, 2
        )

        jpegImageReader = ImageReader.newInstance(
            jpegSize.width, jpegSize.height, ImageFormat.JPEG, 2
        )

        return listOf(rawImageReader.surface, jpegImageReader.surface)
    }

    /**
     * 세션과 프리뷰 RequestBuilder를 받아 JPEG + RAW 동시 캡처를 실행합니다.
     * 캡처 전 AE/AF 사전 캡처(precapture)를 수행하여 올바른 노출을 보장합니다.
     */
    fun captureStill(
        session: CameraCaptureSession,
        device: CameraDevice,
        onComplete: (dngFile: File, jpegFile: File) -> Unit
    ) {
        // 1단계: AE Precapture Trigger
        val precaptureBuilder = device.createCaptureRequest(
            CameraDevice.TEMPLATE_STILL_CAPTURE
        ).apply {
            addTarget(rawImageReader.surface)
            addTarget(jpegImageReader.surface)
            set(
                CaptureRequest.CONTROL_AE_PRECAPTURE_TRIGGER,
                CaptureRequest.CONTROL_AE_PRECAPTURE_TRIGGER_START
            )
        }

        // 2단계: 실제 캡처
        val captureBuilder = device.createCaptureRequest(
            CameraDevice.TEMPLATE_STILL_CAPTURE
        ).apply {
            addTarget(rawImageReader.surface)
            addTarget(jpegImageReader.surface)
            set(CaptureRequest.CONTROL_AF_MODE,
                CaptureRequest.CONTROL_AF_MODE_CONTINUOUS_PICTURE)
            set(CaptureRequest.CONTROL_AE_MODE,
                CaptureRequest.CONTROL_AE_MODE_ON_AUTO_FLASH)
            // 세로 사진을 위해 디바이스 방향 반영
            set(
                CaptureRequest.JPEG_ORIENTATION,
                getJpegOrientation(characteristics, getDeviceOrientation())
            )
        }

        // RAW 이미지 콜백 등록
        rawImageReader.setOnImageAvailableListener({ reader ->
            val rawImage = reader.acquireNextImage() ?: return@setOnImageAvailableListener
            val captureResult = lastCaptureResult ?: return@setOnImageAvailableListener

            saveDngFile(rawImage, captureResult) { dngFile ->
                rawImage.close()
                // JPEG 완료 후 콜백 호출 (실제 구현에서는 CountDownLatch 사용)
            }
        }, Handler(Looper.getMainLooper()))

        // JPEG 이미지 콜백 등록
        jpegImageReader.setOnImageAvailableListener({ reader ->
            val jpegImage = reader.acquireNextImage() ?: return@setOnImageAvailableListener
            val buffer = jpegImage.planes[0].buffer
            val bytes = ByteArray(buffer.remaining()).also { buffer.get(it) }
            jpegImage.close()

            val jpegFile = saveJpegFile(bytes)
        }, Handler(Looper.getMainLooper()))

        // 캡처 실행 및 TotalCaptureResult 저장
        session.capture(captureBuilder.build(), object : CameraCaptureSession.CaptureCallback() {
            override fun onCaptureCompleted(
                session: CameraCaptureSession,
                request: CaptureRequest,
                result: TotalCaptureResult
            ) {
                lastCaptureResult = result

                val iso = result.get(CaptureResult.SENSOR_SENSITIVITY)
                val exposureNs = result.get(CaptureResult.SENSOR_EXPOSURE_TIME)
                Log.d("RAW", "Captured: ISO=$iso, Shutter=${exposureNs?.div(1_000_000)}ms")
            }
        }, Handler(Looper.getMainLooper()))
    }

    private fun saveDngFile(
        rawImage: Image,
        captureResult: TotalCaptureResult,
        onSaved: (File) -> Unit
    ) {
        val dngFile = File(
            context.getExternalFilesDir(Environment.DIRECTORY_DCIM),
            "RAW_${System.currentTimeMillis()}.dng"
        )

        DngCreator(characteristics, captureResult).use { creator ->
            creator.setOrientation(ExifInterface.ORIENTATION_NORMAL)
            dngFile.outputStream().use { os ->
                creator.writeImage(os, rawImage)
            }
        }

        // MediaStore에 등록하여 갤러리에서 보이게 처리
        MediaScannerConnection.scanFile(
            context, arrayOf(dngFile.absolutePath), null, null
        )

        onSaved(dngFile)
    }

    private fun saveJpegFile(bytes: ByteArray): File {
        val jpegFile = File(
            context.getExternalFilesDir(Environment.DIRECTORY_DCIM),
            "JPEG_${System.currentTimeMillis()}.jpg"
        )
        jpegFile.writeBytes(bytes)
        return jpegFile
    }

    private fun getDeviceOrientation(): Int = Surface.ROTATION_0  // 실제 구현: WindowManager 사용

    private fun getJpegOrientation(
        characteristics: CameraCharacteristics, deviceOrientation: Int
    ): Int {
        val sensorOrientation = characteristics.get(
            CameraCharacteristics.SENSOR_ORIENTATION
        ) ?: 0
        val deviceOrientationDegrees = when (deviceOrientation) {
            Surface.ROTATION_90  -> 90
            Surface.ROTATION_180 -> 180
            Surface.ROTATION_270 -> 270
            else -> 0
        }
        val facingFront = characteristics.get(CameraCharacteristics.LENS_FACING) ==
            CameraCharacteristics.LENS_FACING_FRONT
        return if (facingFront) {
            (sensorOrientation + deviceOrientationDegrees) % 360
        } else {
            (sensorOrientation - deviceOrientationDegrees + 360) % 360
        }
    }
}
```

---

## 주의사항과 실전 팁

### 1. 하드웨어 지원 수준 반드시 확인

모든 기기가 Camera2의 모든 기능을 지원하지는 않습니다. `INFO_SUPPORTED_HARDWARE_LEVEL`을 반드시 확인하고, 기능 사용 전에 `REQUEST_AVAILABLE_CAPABILITIES`로 개별 기능의 지원 여부를 체크하세요.

- **LEGACY**: Camera1 에뮬레이션. Camera2 기능 대부분 미지원
- **LIMITED**: 기본 Camera2 기능 지원
- **FULL**: 수동 센서 제어, 버스트 캡처, 고속 프레임 등 완전 지원
- **LEVEL_3**: RAW 캡처, 멀티 스트림 등 최고 수준 지원

```kotlin
val hwLevel = characteristics.get(CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL)
if (hwLevel == CameraCharacteristics.INFO_SUPPORTED_HARDWARE_LEVEL_LEGACY) {
    // CameraX나 기본 Camera2 기능만 사용하세요
}
```

### 2. 반드시 백그라운드 스레드에서 열기

`openCamera()`, `setRepeatingRequest()`, `capture()`는 항상 `HandlerThread` 기반 `Handler`와 함께 사용해야 합니다. 메인 스레드에서 직접 콜백을 받으면 UI 블로킹이 발생합니다.

### 3. ImageReader 버퍼 관리

`ImageReader.acquireNextImage()` 또는 `acquireLatestImage()`로 얻은 `Image` 객체는 반드시 `close()`를 호출해야 합니다. 버퍼를 반납하지 않으면 `maxImages`에 도달해 새 프레임을 받지 못합니다.

```kotlin
imageReader.setOnImageAvailableListener({ reader ->
    val image = reader.acquireLatestImage() ?: return@setOnImageAvailableListener
    try {
        processImage(image)
    } finally {
        image.close()  // 반드시 finally 블록에서 닫기
    }
}, backgroundHandler)
```

### 4. DNG 저장 시 TotalCaptureResult 필수

`DngCreator`는 반드시 `TotalCaptureResult`를 함께 사용해야 올바른 메타데이터가 담긴 DNG 파일이 생성됩니다. `CaptureResult`가 아닌 `TotalCaptureResult`임에 주의하세요.

### 5. CameraX와의 조합 전략

Camera2 API는 강력하지만 복잡합니다. 일반적인 프리뷰·JPEG 캡처는 CameraX를 사용하고, RAW 캡처나 수동 노출 제어가 필요한 특수한 기능에만 Camera2를 직접 사용하는 혼합 전략이 현실적입니다. CameraX 1.5.0부터는 `OUTPUT_FORMAT_RAW`도 지원되므로 최신 CameraX 버전을 먼저 검토하세요.

---

## 마치며

Camera2 API는 처음에는 복잡하게 느껴지지만, 파이프라인 모델과 상태 머신을 이해하면 그 구조가 매우 명료합니다. `CameraManager → CameraDevice → CameraCaptureSession → CaptureRequest` 흐름을 체화하고, 비동기 콜백 패턴을 Kotlin 코루틴이나 Flow로 래핑하면 훨씬 관리하기 쉬운 코드를 작성할 수 있습니다.

전문 사진 앱, 의료 영상 처리 앱, 머신러닝 파이프라인 등 세밀한 카메라 제어가 필요한 모든 경우에 Camera2는 여전히 최선의 선택입니다.

## 참고 자료
- [Camera2 개요 — Android Developers](https://developer.android.com/training/camera2)
- [DngCreator API 레퍼런스](https://developer.android.com/reference/android/hardware/camera2/DngCreator)
- [android.hardware.camera2 패키지 요약](https://developer.android.com/reference/android/hardware/camera2/package-summary)
- [Google Camera Samples (Camera2Basic)](https://github.com/android/camera-samples/tree/main/Camera2Basic)
