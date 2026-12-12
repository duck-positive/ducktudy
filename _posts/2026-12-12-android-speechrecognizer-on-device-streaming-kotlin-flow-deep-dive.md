---
layout: post
title: "Android SpeechRecognizer 심화: 온디바이스 음성 인식부터 실시간 스트리밍 텍스트 변환까지 완전 정복"
date: 2026-12-12
categories: [android]
tags: [android, speech-recognition, kotlin, speechrecognizer, voice-input, coroutines, flow, accessibility]
---

## 개요

스마트폰에서 음성으로 텍스트를 입력하고, 음성 명령으로 앱을 제어하는 경험은 이제 일상이 되었다. Android는 API Level 8(Android 2.2)부터 `android.speech` 패키지를 통해 음성 인식 기능을 공식 지원해 왔으며, Android 13(API 33)부터는 온디바이스(on-device) 인식 모델 다운로드와 다국어 자동 전환까지 지원한다. 이 아티클에서는 `SpeechRecognizer` API의 내부 구조부터 실시간 부분 결과 스트리밍, Kotlin Flow와의 통합, Jetpack Compose UI 연동까지 실전 중심으로 살펴본다.

---

## 왜 SpeechRecognizer인가?

### 음성 입력의 필요성

접근성(Accessibility) 관점에서 음성 입력은 선택이 아닌 필수다. 시각 장애나 운동 장애가 있는 사용자에게 음성은 가장 자연스러운 입력 수단이다. 또한 운전 중이나 요리 중처럼 양손이 사용 중인 핸즈프리(hands-free) 환경, 메모 앱에서의 긴 텍스트 입력, AI 챗봇과의 자연어 대화 등 다양한 사용 사례에서 음성 인식은 UX를 혁신적으로 개선한다.

### 두 가지 접근법: Intent vs Direct API

Android에서 음성 인식을 구현하는 방법은 크게 두 가지다.

| 방식 | 장점 | 단점 |
|---|---|---|
| `RecognizerIntent`(Intent 기반) | 구현 간단, 시스템 UI 활용 | 커스터마이징 불가, 별도 Activity |
| `SpeechRecognizer`(Direct API) | 완전한 제어, 실시간 콜백, 내 UI에 통합 | 더 많은 코드 필요 |

대부분의 프로덕션 앱에서는 직접 API(`SpeechRecognizer`)를 선택한다. 시스템 다이얼로그 없이 앱 내 UI에 완전히 녹아들 수 있기 때문이다.

### 온디바이스 vs 클라우드

기본 `createSpeechRecognizer()`는 Google 서버로 오디오를 스트리밍해 인식한다. 이는 인식 품질이 높지만 인터넷 연결이 필수며, 프라이버시 민감 데이터를 외부로 전송하는 문제가 있다. Android 10부터 오프라인 음성 인식 모델이 기기에 번들되기 시작했고, `EXTRA_PREFER_OFFLINE` 플래그나 `createOnDeviceSpeechRecognizer()`로 온디바이스 인식을 요청할 수 있다.

---

## 핵심 클래스 구조

```
android.speech
├── SpeechRecognizer          // 음성 인식 엔진 진입점
├── RecognizerIntent          // 인식 파라미터 상수 모음
├── RecognitionListener       // 인식 이벤트 콜백 인터페이스
├── RecognitionService        // 커스텀 인식 서비스 구현 베이스
├── RecognitionPart           // 단어별 타임스탬프/신뢰도 정보
└── RecognitionSupport        // 언어 지원 여부 조회
```

`RecognitionListener`의 주요 콜백은 다음과 같다.

| 콜백 | 설명 |
|---|---|
| `onReadyForSpeech(params)` | 마이크 준비 완료, 말할 수 있는 상태 |
| `onBeginningOfSpeech()` | 사용자 발화 시작 감지 |
| `onRmsChanged(rmsdB)` | 음량 레벨 실시간 업데이트 |
| `onPartialResults(results)` | 중간 인식 결과 (스트리밍) |
| `onResults(results)` | 최종 인식 결과 |
| `onError(error)` | 오류 발생 |
| `onEndOfSpeech()` | 발화 종료 감지 |
| `onLanguageDetection(results)` | 언어 감지 결과 (API 34+) |

---

## 실전 구현 예제 1: Kotlin Flow 기반 SpeechRecognizer 래퍼

콜백 기반 API를 Kotlin Flow로 변환하면 코루틴 기반 아키텍처와 자연스럽게 통합된다. `callbackFlow`를 사용해 `RecognitionListener`의 이벤트를 Flow로 내보내는 범용 래퍼를 구현한다.

```kotlin
import android.content.Context
import android.content.Intent
import android.os.Bundle
import android.speech.RecognitionListener
import android.speech.RecognizerIntent
import android.speech.SpeechRecognizer
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.callbackFlow

sealed class SpeechEvent {
    data object ReadyForSpeech : SpeechEvent()
    data object BeginningOfSpeech : SpeechEvent()
    data class RmsChanged(val rmsdB: Float) : SpeechEvent()
    data class PartialResult(val text: String) : SpeechEvent()
    data class FinalResult(val results: List<String>, val scores: FloatArray?) : SpeechEvent()
    data class Error(val errorCode: Int) : SpeechEvent()
    data object EndOfSpeech : SpeechEvent()
}

fun Context.speechRecognizerFlow(
    language: String = "ko-KR",
    maxResults: Int = 5,
    preferOffline: Boolean = false,
    enablePartialResults: Boolean = true,
): Flow<SpeechEvent> = callbackFlow {

    if (!SpeechRecognizer.isRecognitionAvailable(this@speechRecognizerFlow)) {
        close(IllegalStateException("Speech recognition is not available on this device"))
        return@callbackFlow
    }

    val recognizer = SpeechRecognizer.createSpeechRecognizer(this@speechRecognizerFlow)

    val listener = object : RecognitionListener {
        override fun onReadyForSpeech(params: Bundle?) {
            trySend(SpeechEvent.ReadyForSpeech)
        }

        override fun onBeginningOfSpeech() {
            trySend(SpeechEvent.BeginningOfSpeech)
        }

        override fun onRmsChanged(rmsdB: Float) {
            trySend(SpeechEvent.RmsChanged(rmsdB))
        }

        override fun onBufferReceived(buffer: ByteArray?) = Unit

        override fun onEndOfSpeech() {
            trySend(SpeechEvent.EndOfSpeech)
        }

        override fun onError(error: Int) {
            trySend(SpeechEvent.Error(error))
            // 오류 발생 시 Flow를 닫지 않고 이벤트만 발행 — 재시도 여부는 소비자가 결정
        }

        override fun onResults(results: Bundle) {
            val texts = results.getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
                ?: emptyList<String>()
            val scores = results.getFloatArray(SpeechRecognizer.CONFIDENCE_SCORES)
            trySend(SpeechEvent.FinalResult(texts, scores))
            close() // 최종 결과 후 Flow 정상 종료
        }

        override fun onPartialResults(partialResults: Bundle) {
            val text = partialResults
                .getStringArrayList(SpeechRecognizer.RESULTS_RECOGNITION)
                ?.firstOrNull() ?: return
            trySend(SpeechEvent.PartialResult(text))
        }

        override fun onEvent(eventType: Int, params: Bundle?) = Unit
    }

    recognizer.setRecognitionListener(listener)

    val intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
        putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
        putExtra(RecognizerIntent.EXTRA_LANGUAGE, language)
        putExtra(RecognizerIntent.EXTRA_MAX_RESULTS, maxResults)
        putExtra(RecognizerIntent.EXTRA_PARTIAL_RESULTS, enablePartialResults)
        putExtra(RecognizerIntent.EXTRA_PREFER_OFFLINE, preferOffline)
        // 자동 문장 부호 삽입 (API 33+)
        putExtra(RecognizerIntent.EXTRA_ENABLE_FORMATTING, RecognizerIntent.FORMATTING_OPTIMIZE_QUALITY)
    }

    recognizer.startListening(intent)

    awaitClose {
        recognizer.stopListening()
        recognizer.destroy() // 반드시 호출해야 메모리 누수 방지
    }
}
```

**사용 예시:**

```kotlin
class VoiceInputViewModel(application: Application) : AndroidViewModel(application) {

    private val _uiState = MutableStateFlow(VoiceInputUiState())
    val uiState: StateFlow<VoiceInputUiState> = _uiState.asStateFlow()

    fun startListening() {
        viewModelScope.launch {
            getApplication<Application>()
                .speechRecognizerFlow(language = "ko-KR")
                .collect { event ->
                    when (event) {
                        is SpeechEvent.ReadyForSpeech ->
                            _uiState.update { it.copy(isListening = true, statusText = "말씀하세요...") }

                        is SpeechEvent.RmsChanged ->
                            _uiState.update { it.copy(amplitude = event.rmsdB) }

                        is SpeechEvent.PartialResult ->
                            _uiState.update { it.copy(partialText = event.text) }

                        is SpeechEvent.FinalResult -> {
                            val best = event.results.firstOrNull() ?: ""
                            _uiState.update {
                                it.copy(
                                    isListening = false,
                                    finalText = best,
                                    partialText = "",
                                    statusText = "인식 완료"
                                )
                            }
                        }

                        is SpeechEvent.Error ->
                            _uiState.update {
                                it.copy(
                                    isListening = false,
                                    statusText = errorMessage(event.errorCode)
                                )
                            }

                        else -> Unit
                    }
                }
        }
    }

    private fun errorMessage(code: Int) = when (code) {
        SpeechRecognizer.ERROR_NO_MATCH -> "일치하는 결과 없음"
        SpeechRecognizer.ERROR_SPEECH_TIMEOUT -> "음성 입력 시간 초과"
        SpeechRecognizer.ERROR_NETWORK -> "네트워크 오류"
        SpeechRecognizer.ERROR_RECOGNIZER_BUSY -> "인식기 사용 중"
        else -> "오류 발생 (코드: $code)"
    }
}

data class VoiceInputUiState(
    val isListening: Boolean = false,
    val statusText: String = "",
    val partialText: String = "",
    val finalText: String = "",
    val amplitude: Float = 0f,
)
```

---

## 실전 구현 예제 2: Compose UI + 음량 애니메이션 + 다국어 자동 전환

두 번째 예제는 Jetpack Compose로 음성 입력 UI를 구현한다. 음량에 따른 마이크 버튼 애니메이션, 실시간 텍스트 표시, 그리고 API 34에서 추가된 다국어 자동 전환 기능을 활용한다.

```kotlin
import androidx.compose.animation.core.*
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.scale
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp

@Composable
fun VoiceInputScreen(
    viewModel: VoiceInputViewModel,
    modifier: Modifier = Modifier,
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    // 음량 기반 스케일 애니메이션 — rmsDB 범위 보통 -2 ~ 10
    val scale by animateFloatAsState(
        targetValue = if (uiState.isListening) {
            1f + (uiState.amplitude.coerceIn(-2f, 10f) + 2f) / 24f
        } else 1f,
        animationSpec = spring(dampingRatio = Spring.DampingRatioMediumBouncy),
        label = "mic_scale"
    )

    // 리스닝 중 맥동 애니메이션
    val infiniteTransition = rememberInfiniteTransition(label = "pulse")
    val pulseAlpha by infiniteTransition.animateFloat(
        initialValue = 0.3f,
        targetValue = 0.7f,
        animationSpec = infiniteRepeatable(
            animation = tween(800, easing = FastOutSlowInEasing),
            repeatMode = RepeatMode.Reverse
        ),
        label = "pulse_alpha"
    )

    Column(
        modifier = modifier
            .fillMaxSize()
            .padding(24.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {
        // 실시간 텍스트 표시 영역
        Card(
            modifier = Modifier
                .fillMaxWidth()
                .defaultMinSize(minHeight = 120.dp),
            colors = CardDefaults.cardColors(
                containerColor = MaterialTheme.colorScheme.surfaceVariant
            )
        ) {
            Column(modifier = Modifier.padding(16.dp)) {
                Text(
                    text = uiState.statusText,
                    style = MaterialTheme.typography.labelMedium,
                    color = MaterialTheme.colorScheme.primary,
                )
                Spacer(modifier = Modifier.height(8.dp))
                // 부분 결과는 흐린 색으로 표시
                if (uiState.partialText.isNotBlank()) {
                    Text(
                        text = uiState.partialText,
                        style = MaterialTheme.typography.bodyLarge,
                        color = MaterialTheme.colorScheme.onSurface.copy(alpha = 0.5f),
                    )
                }
                // 최종 결과는 진한 색으로 표시
                if (uiState.finalText.isNotBlank()) {
                    Text(
                        text = uiState.finalText,
                        style = MaterialTheme.typography.bodyLarge,
                        color = MaterialTheme.colorScheme.onSurface,
                    )
                }
            }
        }

        Spacer(modifier = Modifier.height(48.dp))

        // 맥동 링 (리스닝 중에만 표시)
        Box(contentAlignment = Alignment.Center) {
            if (uiState.isListening) {
                Box(
                    modifier = Modifier
                        .size(96.dp)
                        .scale(scale * 1.4f)
                        .background(
                            MaterialTheme.colorScheme.primary.copy(alpha = pulseAlpha),
                            CircleShape
                        )
                )
            }

            // 마이크 버튼
            FilledIconButton(
                onClick = {
                    if (!uiState.isListening) viewModel.startListening()
                },
                modifier = Modifier
                    .size(72.dp)
                    .scale(scale),
                colors = IconButtonDefaults.filledIconButtonColors(
                    containerColor = if (uiState.isListening)
                        MaterialTheme.colorScheme.error
                    else
                        MaterialTheme.colorScheme.primary
                )
            ) {
                Icon(
                    imageVector = if (uiState.isListening)
                        Icons.Default.MicOff
                    else
                        Icons.Default.Mic,
                    contentDescription = if (uiState.isListening) "녹음 중지" else "녹음 시작",
                    modifier = Modifier.size(32.dp),
                )
            }
        }

        Spacer(modifier = Modifier.height(16.dp))
        Text(
            text = if (uiState.isListening) "탭하면 중지" else "탭해서 말하기",
            style = MaterialTheme.typography.bodyMedium,
            color = MaterialTheme.colorScheme.onSurfaceVariant,
        )
    }
}
```

### 다국어 자동 전환 설정 (API 34+)

한국어와 영어를 혼용하는 사용자를 위한 언어 자동 전환 설정이다.

```kotlin
val intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
    putExtra(RecognizerIntent.EXTRA_LANGUAGE_MODEL, RecognizerIntent.LANGUAGE_MODEL_FREE_FORM)
    // 초기 인식 언어
    putExtra(RecognizerIntent.EXTRA_LANGUAGE, "ko-KR")
    // 자동 전환 감도: balanced / high_precision / quick_response
    putExtra(RecognizerIntent.EXTRA_ENABLE_LANGUAGE_SWITCH, RecognizerIntent.LANGUAGE_SWITCH_BALANCED)
    // 전환 가능 언어 목록 제한
    putExtra(
        RecognizerIntent.EXTRA_LANGUAGE_SWITCH_ALLOWED_LANGUAGES,
        ArrayList(listOf("ko-KR", "en-US"))
    )
    // 전환 최대 횟수 제한
    putExtra(RecognizerIntent.EXTRA_LANGUAGE_SWITCH_MAX_SWITCHES, 3)
    // 부분 결과 활성화
    putExtra(RecognizerIntent.EXTRA_PARTIAL_RESULTS, true)
}
```

---

## 권한 및 Manifest 설정

### AndroidManifest.xml

```xml
<manifest>
    <!-- 마이크 사용 권한 (필수) -->
    <uses-permission android:name="android.permission.RECORD_AUDIO" />

    <!-- Android 11(API 30) 이상에서 필수: RecognitionService 패키지 가시성 -->
    <queries>
        <intent>
            <action android:name="android.speech.RecognitionService" />
        </intent>
    </queries>

    <application ...>
    </application>
</manifest>
```

### 런타임 권한 요청

```kotlin
// Activity에서 권한 요청 (ActivityResultLauncher 사용)
private val requestPermissionLauncher = registerForActivityResult(
    ActivityResultContracts.RequestPermission()
) { isGranted ->
    if (isGranted) {
        viewModel.startListening()
    } else {
        showPermissionRationale()
    }
}

fun onMicButtonClick() {
    when {
        ContextCompat.checkSelfPermission(
            this, Manifest.permission.RECORD_AUDIO
        ) == PackageManager.PERMISSION_GRANTED -> viewModel.startListening()

        shouldShowRequestPermissionRationale(Manifest.permission.RECORD_AUDIO) ->
            showPermissionRationale()

        else -> requestPermissionLauncher.launch(Manifest.permission.RECORD_AUDIO)
    }
}
```

---

## 온디바이스 인식 가용성 체크 및 모델 다운로드

```kotlin
fun checkAndDownloadOfflineModel(context: Context) {
    val recognizer = SpeechRecognizer.createSpeechRecognizer(context)

    val intent = Intent(RecognizerIntent.ACTION_RECOGNIZE_SPEECH).apply {
        putExtra(RecognizerIntent.EXTRA_LANGUAGE, "ko-KR")
        putExtra(RecognizerIntent.EXTRA_PREFER_OFFLINE, true)
    }

    recognizer.checkRecognitionSupport(
        intent,
        context.mainExecutor,
        object : RecognitionSupportCallback {
            override fun onSupportResult(recognitionSupport: RecognitionSupport) {
                val installedLanguages = recognitionSupport.installedOnDeviceLanguages
                val supportedLanguages = recognitionSupport.supportedOnDeviceLanguages

                if ("ko-KR" !in installedLanguages && "ko-KR" in supportedLanguages) {
                    // 모델이 지원되지만 아직 다운로드되지 않음 → 다운로드 트리거
                    recognizer.triggerModelDownload(
                        intent,
                        context.mainExecutor,
                        object : ModelDownloadListener {
                            override fun onProgress(completedPercent: Int) {
                                Log.d("Speech", "Download: $completedPercent%")
                            }
                            override fun onSuccess() {
                                Log.d("Speech", "Model downloaded successfully")
                                recognizer.destroy()
                            }
                            override fun onScheduled() {
                                Log.d("Speech", "Download scheduled")
                                recognizer.destroy()
                            }
                            override fun onError(error: Int) {
                                Log.e("Speech", "Download error: $error")
                                recognizer.destroy()
                            }
                        }
                    )
                } else {
                    recognizer.destroy()
                }
            }
            override fun onError(errorCode: Int) {
                Log.e("Speech", "Support check error: $errorCode")
                recognizer.destroy()
            }
        }
    )
}
```

---

## 주의사항과 실전 팁

### 1. 메모리 누수 주의: `destroy()` 필수 호출

`SpeechRecognizer`는 내부적으로 `RecognitionService`와 바인딩되어 있다. `destroy()`를 호출하지 않으면 서비스 바인딩이 해제되지 않아 **메모리 누수**가 발생한다. `callbackFlow`의 `awaitClose` 블록에서 반드시 호출해야 한다.

### 2. 메인 스레드 강제

`SpeechRecognizer`의 모든 메서드와 `RecognitionListener` 콜백은 **메인(UI) 스레드에서만** 동작한다. `callbackFlow`는 기본적으로 `Dispatchers.Default`에서 실행될 수 있으므로, `SpeechRecognizer` 생성을 `withContext(Dispatchers.Main)` 블록에서 수행하거나 ViewModel에서 `viewModelScope`(메인 스레드 기반)로 호출해야 한다.

### 3. 연속 인식에 적합하지 않음

공식 문서에 명시된 대로 `SpeechRecognizer`는 **단발성 인식**을 위해 설계되었다. 연속 인식을 구현하려면 `onResults()`나 `onError()` 후에 `startListening()`을 재호출해야 하는데, 이때 `stopListening()` → 약간의 딜레이 → `startListening()` 패턴이 필요하다. 과도한 연속 호출 시 `ERROR_RECOGNIZER_BUSY(8)` 오류가 발생한다.

### 4. `ERROR_NO_MATCH`와 `ERROR_SPEECH_TIMEOUT` 처리 전략

이 두 오류는 인식 실패가 아닌 정상적인 사용자 행동의 결과일 수 있다. 조용한 환경에서 사용자가 아무 말도 하지 않으면 `ERROR_SPEECH_TIMEOUT`, 소음 속에서 인식에 실패하면 `ERROR_NO_MATCH`가 반환된다. 이를 치명적 오류로 처리하지 말고, UI에 "다시 말씀해 주세요"와 같은 안내와 함께 자동으로 재시도하는 로직을 구현하는 것이 좋다.

### 5. 신뢰도(Confidence) 점수 활용

`CONFIDENCE_SCORES` 번들 키로 각 인식 결과의 신뢰도를 0.0~1.0 범위로 얻을 수 있다. 여러 후보 중 신뢰도가 가장 높은 결과를 선택하거나, 임계값(예: 0.7) 미만의 결과는 무시하는 전략을 사용하면 인식 품질을 높일 수 있다.

### 6. `EXTRA_BIASING_STRINGS`로 도메인 특화 인식 개선

특정 단어나 구문을 자주 사용하는 도메인(예: 의료, 법률, 게임)이라면 `EXTRA_BIASING_STRINGS`로 단어 힌트를 제공할 수 있다. 이를 통해 인식기가 해당 단어를 더 선호하도록 편향(bias)시켜 정확도를 높인다.

```kotlin
putExtra(
    RecognizerIntent.EXTRA_BIASING_STRINGS,
    ArrayList(listOf("코틀린", "안드로이드", "플러터", "젯팩 컴포즈"))
)
```

### 7. 단어별 타임스탬프와 신뢰도 (API 34+)

```kotlin
putExtra(RecognizerIntent.EXTRA_REQUEST_WORD_TIMING, true)
putExtra(RecognizerIntent.EXTRA_REQUEST_WORD_CONFIDENCE, true)
```

이 플래그를 활성화하면 `onResults()` 번들의 `RECOGNITION_PARTS` 키에서 `List<RecognitionPart>`를 얻을 수 있다. 각 `RecognitionPart`는 단어 텍스트, 발화 시작 타임스탬프(ms), 단어별 신뢰도를 포함한다. 자막 싱크 맞추기, 특정 단어 하이라이팅 등 고급 활용이 가능해진다.

---

## 마무리

`SpeechRecognizer` API는 단순해 보이지만 그 내부에는 클라우드/온디바이스 인식 엔진, 다국어 자동 전환, 단어별 타임스탬프, 세그먼트 세션 모드 등 풍부한 기능이 숨어있다. Kotlin `callbackFlow`로 래핑하면 콜백 지옥 없이 코루틴 기반 아키텍처와 깔끔하게 통합할 수 있으며, Jetpack Compose와 결합하면 반응형 음성 입력 UI를 선언적으로 구현할 수 있다. 접근성과 핸즈프리 UX를 개선하고 싶다면, 오늘부터 `SpeechRecognizer`를 앱에 통합해 보자.

---

## 참고 자료
- [SpeechRecognizer API Reference — Android Developers](https://developer.android.com/reference/android/speech/SpeechRecognizer)
- [RecognizerIntent API Reference — Android Developers](https://developer.android.com/reference/android/speech/RecognizerIntent)
- [android.speech 패키지 개요 — Android Developers](https://developer.android.com/reference/android/speech/package-summary)
- [RecognitionListener API Reference — Android Developers](https://developer.android.com/reference/android/speech/RecognitionListener)
