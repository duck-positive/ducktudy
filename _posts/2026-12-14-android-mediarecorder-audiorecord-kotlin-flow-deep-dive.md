---
layout: post
title: "Android MediaRecorder 심화: 상태 머신·오디오 포맷·Kotlin Flow 연동으로 완전한 녹음 앱 구현하기"
date: 2026-12-14
categories: [android]
tags: [android, mediarecorder, audiorecord, kotlin, flow, audio, recording]
---

## Android MediaRecorder란 무엇인가

Android 멀티미디어 프레임워크의 핵심 컴포넌트인 `MediaRecorder`는 마이크 입력 또는 카메라 화면을 압축·인코딩하여 파일로 저장하는 고수준(high-level) API다. 개발자는 오디오 소스, 출력 포맷, 인코더, 비트레이트 등을 순서에 맞게 설정하기만 하면, 운영체제가 하드웨어 가속 인코더를 자동으로 선택해 준다.

`MediaRecorder`는 **상태 머신(state machine)** 으로 설계되어 있다. 각 메서드는 올바른 상태에서만 호출할 수 있으며, 잘못된 순서로 호출하면 `IllegalStateException`이 발생한다. 이 상태 전이 규칙을 이해하는 것이 `MediaRecorder` 활용의 출발점이다.

```
Initial → Initialized → DataSourceConfigured → Prepared → Recording → (Paused) → ...
```

- **Initial**: 객체가 생성되거나 `reset()` 이후 상태.
- **Initialized**: `setAudioSource()` / `setVideoSource()` 호출 이후.
- **DataSourceConfigured**: `setOutputFormat()`, `setAudioEncoder()` 등 설정 완료 후.
- **Prepared**: `prepare()` 호출 이후. 여기서부터 하드웨어 자원을 점유한다.
- **Recording**: `start()` 호출 이후. 실제 데이터가 파일에 쓰인다.
- **Paused**: Android 7.0(API 24) 이상에서 `pause()` / `resume()` 으로 일시 정지.

---

## 왜 MediaRecorder를 써야 하는가

### MediaRecorder vs. AudioRecord

Android에서 오디오를 녹음하는 방법은 크게 두 가지다.

| 항목 | MediaRecorder | AudioRecord |
|------|--------------|-------------|
| 추상 수준 | 고수준 (파일 직접 저장) | 저수준 (PCM 원시 버퍼) |
| 인코딩 | 하드웨어 가속 자동 처리 | 개발자가 직접 인코딩 |
| 사용 난이도 | 낮음 | 높음 |
| 활용 사례 | 메모·강의 녹음, 동영상 촬영 | 실시간 음성 처리, 커스텀 파이프라인 |

**MediaRecorder**는 단순히 파일을 저장하는 용도에 완벽하게 최적화되어 있다. AAC·OPUS 등 다양한 압축 코덱을 하드웨어 가속으로 처리하기 때문에, 배터리 소모도 적다.

반면 실시간 음성 분석, 에코 캔슬링, 스트리밍 등 원시 PCM 데이터가 필요한 경우에는 `AudioRecord`를 선택해야 한다.

### Android 버전별 주요 변화

- **Android 8.0 (API 26)**: `MPEG_2_TS` 출력 포맷 추가 (스트리밍 용도). `MediaMuxer`로 여러 트랙 동시 녹음 가능.
- **Android 9.0 (API 28)**: 백그라운드 앱은 마이크 접근 불가. Foreground Service 필수.
- **Android 10.0 (API 29)**: `MediaRecorder(Context)` 생성자 추가 (기존 no-arg 생성자는 API 31에서 deprecated).

---

## 실제 구현 예제

### 예제 1: Foreground Service 기반 고품질 오디오 녹음기

실제 프로덕션 앱에서는 녹음 도중 사용자가 앱을 백그라운드로 보낼 수 있으므로, Foreground Service 위에서 `MediaRecorder`를 구동해야 한다. 아래는 Kotlin으로 구현한 완전한 녹음 서비스 예제다.

```kotlin
// RecorderService.kt
import android.app.Notification
import android.app.NotificationChannel
import android.app.NotificationManager
import android.app.Service
import android.content.Intent
import android.media.MediaRecorder
import android.os.Build
import android.os.IBinder
import androidx.core.app.NotificationCompat
import java.io.File
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

class RecorderService : Service() {

    private var recorder: MediaRecorder? = null
    private var outputFile: File? = null

    companion object {
        const val ACTION_START = "action.START_RECORDING"
        const val ACTION_STOP = "action.STOP_RECORDING"
        const val CHANNEL_ID = "recorder_channel"
        const val NOTIFICATION_ID = 1001
    }

    override fun onCreate() {
        super.onCreate()
        createNotificationChannel()
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        when (intent?.action) {
            ACTION_START -> startRecording()
            ACTION_STOP -> {
                stopRecording()
                stopSelf()
            }
        }
        return START_STICKY
    }

    private fun startRecording() {
        val timestamp = SimpleDateFormat("yyyyMMdd_HHmmss", Locale.getDefault()).format(Date())
        outputFile = File(externalCacheDir, "REC_$timestamp.m4a")

        recorder = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            MediaRecorder(this)
        } else {
            @Suppress("DEPRECATION")
            MediaRecorder()
        }

        recorder?.apply {
            // 오디오 소스: 보이스 채팅용 최적화 (AGC·노이즈 억제 포함)
            setAudioSource(MediaRecorder.AudioSource.VOICE_COMMUNICATION)
            setOutputFormat(MediaRecorder.OutputFormat.MPEG_4)
            setAudioEncoder(MediaRecorder.AudioEncoder.AAC)
            setAudioEncodingBitRate(128_000)   // 128kbps
            setAudioSamplingRate(44_100)        // 44.1kHz
            setAudioChannels(1)                 // 모노
            setOutputFile(outputFile!!.absolutePath)

            try {
                prepare()
                start()
            } catch (e: Exception) {
                reset()
                release()
                recorder = null
                return
            }
        }

        startForeground(NOTIFICATION_ID, buildNotification())
    }

    private fun stopRecording() {
        recorder?.runCatching {
            stop()
            release()
        }
        recorder = null
        stopForeground(STOP_FOREGROUND_REMOVE)
    }

    private fun buildNotification(): Notification =
        NotificationCompat.Builder(this, CHANNEL_ID)
            .setContentTitle("녹음 중")
            .setContentText("탭하여 앱으로 돌아가기")
            .setSmallIcon(android.R.drawable.ic_btn_speak_now)
            .setOngoing(true)
            .build()

    private fun createNotificationChannel() {
        val channel = NotificationChannel(
            CHANNEL_ID, "녹음 서비스",
            NotificationManager.IMPORTANCE_LOW
        )
        getSystemService(NotificationManager::class.java)
            .createNotificationChannel(channel)
    }

    override fun onBind(intent: Intent?): IBinder? = null
}
```

**포인트:**
- `setAudioSource(VOICE_COMMUNICATION)`: 통화·회의 녹음에 최적화된 소스. AGC(자동 이득 제어)와 에코 캔슬러가 활성화된다.
- `setAudioEncodingBitRate(128_000)`: AAC 128kbps는 음성 녹음에서 용량 대비 충분한 품질.
- `runCatching { stop() }`: 녹음 시작 직후 `stop()`을 호출하면 `RuntimeException`이 발생할 수 있으므로 예외를 안전하게 처리한다.

---

### 예제 2: StateFlow를 활용한 녹음 상태 관리 ViewModel

UI 레이어에서 녹음 상태를 안전하게 관리하려면 `StateFlow`와 `ViewModel`을 조합하는 것이 좋다. 아래 예제는 상태 전이를 명시적으로 모델링하고, 진행 시간(elapsedTime)을 1초마다 갱신한다.

```kotlin
// RecorderViewModel.kt
import android.app.Application
import android.content.Intent
import android.media.MediaRecorder
import android.os.Build
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.Job
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import java.io.File
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

sealed interface RecordingState {
    data object Idle : RecordingState
    data class Recording(val elapsedSeconds: Int) : RecordingState
    data class Paused(val elapsedSeconds: Int) : RecordingState
    data class Finished(val file: File) : RecordingState
    data class Error(val message: String) : RecordingState
}

class RecorderViewModel(app: Application) : AndroidViewModel(app) {

    private val _state = MutableStateFlow<RecordingState>(RecordingState.Idle)
    val state: StateFlow<RecordingState> = _state.asStateFlow()

    private var recorder: MediaRecorder? = null
    private var outputFile: File? = null
    private var timerJob: Job? = null
    private var pausedSeconds = 0

    fun startRecording() {
        if (_state.value !is RecordingState.Idle) return

        val ctx = getApplication<Application>()
        val timestamp = SimpleDateFormat("yyyyMMdd_HHmmss", Locale.getDefault()).format(Date())
        outputFile = File(ctx.externalCacheDir, "REC_$timestamp.m4a")

        recorder = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
            MediaRecorder(ctx)
        } else {
            @Suppress("DEPRECATION") MediaRecorder()
        }

        runCatching {
            recorder!!.apply {
                setAudioSource(MediaRecorder.AudioSource.MIC)
                setOutputFormat(MediaRecorder.OutputFormat.MPEG_4)
                setAudioEncoder(MediaRecorder.AudioEncoder.AAC)
                setAudioEncodingBitRate(96_000)
                setAudioSamplingRate(44_100)
                setOutputFile(outputFile!!.absolutePath)
                prepare()
                start()
            }
            startTimer(0)
        }.onFailure { e ->
            recorder?.runCatching { reset(); release() }
            recorder = null
            _state.update { RecordingState.Error(e.message ?: "녹음 시작 실패") }
        }
    }

    fun pauseRecording() {
        val current = _state.value
        if (current !is RecordingState.Recording) return
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.N) return

        recorder?.pause()
        timerJob?.cancel()
        pausedSeconds = current.elapsedSeconds
        _state.update { RecordingState.Paused(pausedSeconds) }
    }

    fun resumeRecording() {
        if (_state.value !is RecordingState.Paused) return
        if (Build.VERSION.SDK_INT < Build.VERSION_CODES.N) return

        recorder?.resume()
        startTimer(pausedSeconds)
    }

    fun stopRecording() {
        val current = _state.value
        if (current !is RecordingState.Recording && current !is RecordingState.Paused) return

        timerJob?.cancel()
        recorder?.runCatching { stop() }
        recorder?.release()
        recorder = null

        outputFile?.let { _state.update { RecordingState.Finished(it) } }
            ?: _state.update { RecordingState.Error("파일을 찾을 수 없습니다") }
    }

    private fun startTimer(initialSeconds: Int) {
        timerJob?.cancel()
        timerJob = viewModelScope.launch {
            var seconds = initialSeconds
            _state.update { RecordingState.Recording(seconds) }
            while (true) {
                delay(1_000)
                seconds++
                _state.update { RecordingState.Recording(seconds) }
            }
        }
    }

    override fun onCleared() {
        timerJob?.cancel()
        recorder?.runCatching { stop(); release() }
        recorder = null
        super.onCleared()
    }
}
```

Compose UI에서 `state`를 수집하면 녹음 시간과 상태를 실시간으로 반영할 수 있다.

```kotlin
@Composable
fun RecorderScreen(viewModel: RecorderViewModel = viewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()

    Column(
        modifier = Modifier.fillMaxSize().padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center
    ) {
        when (val s = state) {
            is RecordingState.Idle -> {
                Text("준비됨", style = MaterialTheme.typography.headlineMedium)
                Spacer(Modifier.height(16.dp))
                Button(onClick = viewModel::startRecording) { Text("녹음 시작") }
            }
            is RecordingState.Recording -> {
                Text(
                    text = formatTime(s.elapsedSeconds),
                    style = MaterialTheme.typography.displayMedium,
                    color = MaterialTheme.colorScheme.error
                )
                Spacer(Modifier.height(16.dp))
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedButton(onClick = viewModel::pauseRecording) { Text("일시 정지") }
                    Button(onClick = viewModel::stopRecording) { Text("정지") }
                }
            }
            is RecordingState.Paused -> {
                Text("일시 정지 (${formatTime(s.elapsedSeconds)})")
                Spacer(Modifier.height(16.dp))
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    Button(onClick = viewModel::resumeRecording) { Text("재개") }
                    OutlinedButton(onClick = viewModel::stopRecording) { Text("정지") }
                }
            }
            is RecordingState.Finished -> Text("저장 완료: ${s.file.name}")
            is RecordingState.Error -> Text("오류: ${s.message}", color = MaterialTheme.colorScheme.error)
        }
    }
}

private fun formatTime(seconds: Int): String =
    "%02d:%02d".format(seconds / 60, seconds % 60)
```

---

## 주의사항 및 실전 팁

### 1. 오디오 소스 선택 가이드

| AudioSource 상수 | 용도 | 처리 |
|----------------|------|------|
| `MIC` | 일반 녹음 | 없음 |
| `VOICE_COMMUNICATION` | 화상·음성 통화 | AGC, 에코 캔슬 |
| `CAMCORDER` | 동영상 촬영 | 카메라 방향 최적화 |
| `VOICE_RECOGNITION` | 음성 인식 | 노이즈 억제 (AGC 없음) |
| `UNPROCESSED` | 원시 신호 연구 | 처리 없음 (기기 지원 필요) |

### 2. 파일 포맷과 인코더 호환성

`setOutputFormat()`과 `setAudioEncoder()`의 조합은 모든 기기에서 동일하게 작동하지 않는다. 가장 안전한 조합은 `MPEG_4` + `AAC`다. `.m4a` 확장자를 사용하면 iOS와도 호환된다.

```kotlin
// 권장 조합
setOutputFormat(MediaRecorder.OutputFormat.MPEG_4)
setAudioEncoder(MediaRecorder.AudioEncoder.AAC)
// 파일 확장자: .m4a 또는 .mp4
```

### 3. Android 9+ 백그라운드 마이크 제한

Android 9부터 백그라운드 앱은 마이크에 접근할 수 없다. 녹음 중 사용자가 홈 버튼을 누르면 `MediaRecorder`가 사일런트하게 멈춘다. 반드시 `Foreground Service`로 감싸고, 알림바에 녹음 중 표시를 보여줘야 한다.

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.RECORD_AUDIO" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />

<service
    android:name=".RecorderService"
    android:foregroundServiceType="microphone"
    android:exported="false" />
```

`foregroundServiceType="microphone"`은 Android 10(API 29)부터 필수다. 누락 시 서비스 시작 시 `MissingForegroundServiceTypeException`이 발생한다.

### 4. `stop()` 직후 `RuntimeException` 방어

녹음 시작 직후(`start()` 이후 수백 ms 이내) `stop()`을 호출하면 아직 오디오 프레임이 충분히 쓰이지 않아 `RuntimeException`이 발생할 수 있다. 이 경우 출력 파일은 손상된다. `runCatching`으로 예외를 처리하고 손상된 파일을 삭제하는 로직을 추가한다.

```kotlin
fun stopRecording() {
    recorder?.runCatching { stop() }.onFailure {
        outputFile?.delete() // 손상된 파일 삭제
    }
    recorder?.release()
    recorder = null
}
```

### 5. 진폭(Amplitude) 모니터링

`MediaRecorder.getMaxAmplitude()`를 주기적으로 호출하면 현재 녹음 볼륨을 측정할 수 있다. UI에 파형 애니메이션을 표시할 때 활용한다.

```kotlin
// ViewModel에서 Flow로 진폭 모니터링
val amplitudeFlow = flow {
    while (true) {
        emit(recorder?.maxAmplitude ?: 0)
        delay(100)
    }
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(), 0)
```

---

## 마치며

`MediaRecorder`는 단순해 보이지만 상태 머신 규칙, Android 버전별 제한, 오디오 소스 선택 등 세부 사항이 많다. 핵심 원칙을 정리하면 다음과 같다.

1. **상태 순서를 지켜라**: `setAudioSource → setOutputFormat → setAudioEncoder → setOutputFile → prepare → start → stop → release`.
2. **반드시 Foreground Service**: Android 9+ 환경에서 백그라운드 녹음이 필요하다면.
3. **`stop()` 예외 처리**: 짧은 녹음 후 `stop()` 시 `RuntimeException`을 방어한다.
4. **StateFlow로 상태 관리**: 녹음 상태를 Sealed Interface로 모델링하면 UI가 명확해진다.

## 참고 자료
- [Android MediaRecorder 개요](https://developer.android.com/media/platform/mediarecorder)
- [AudioRecord API 레퍼런스](https://developer.android.com/reference/kotlin/android/media/AudioRecord)
