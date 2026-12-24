---
layout: post
title: "Android LiteRT-LM & MediaPipe LLM Inference API 심화: Gemma 온디바이스 AI로 텍스트 생성 완전 정복"
date: 2026-12-24
categories: [android, flutter]
tags: [android, ai, gemma, litert, mediapipe, llm, on-device, kotlin, coroutines]
---

스마트폰 하나에서 거대 언어 모델(LLM)을 실행하는 시대가 열렸습니다. Google은 **MediaPipe LLM Inference API**와 그 후속인 **LiteRT-LM**을 통해 Android 디바이스 위에서 Gemma, Gemma 3n, Gemma 4 같은 소형 언어 모델을 로컬에서 추론하는 공식 솔루션을 제공합니다. 이 글에서는 두 API의 개념, 차이점, 실제 Kotlin 구현 예제를 단계별로 살펴봅니다.

## 1. 개념 설명: 온디바이스 AI 추론이란?

**온디바이스 AI 추론(on-device inference)**이란 LLM을 클라우드 서버가 아닌 사용자의 스마트폰 내 GPU·NPU에서 직접 실행하는 기술입니다. 모든 데이터가 디바이스 내부에 머무르고, 네트워크가 없어도 동작하며, 응답 지연이 없습니다.

### Android 온디바이스 AI 아키텍처

```
사용자 입력 → Android App
      ↓
LiteRT-LM / LlmInference (Tasks SDK)
      ↓
Gemma .task / .litertlm 모델 파일
      ↓
GPU Delegate / NPU 가속
      ↓
토큰 단위 출력 스트리밍
      ↓
Jetpack Compose UI 실시간 업데이트
```

### LiteRT-LM vs MediaPipe LLM Inference API

| 항목 | MediaPipe LLM Inference API | LiteRT-LM |
|------|-----------------------------|-----------|
| 상태 | 유지보수 전용(maintenance-only) | 프로덕션 권장 |
| 의존성 | `com.google.mediapipe:tasks-genai` | `com.google.ai.edge.litert:litert-lm` |
| Coroutines | 수동 래핑 필요 | 1급 시민(`suspend fun`) |
| 멀티모달 | 텍스트·이미지·오디오(최신 버전) | 텍스트·이미지·오디오 |
| NPU 가속 | GPU 중심 | GPU + NPU |
| 모델 형식 | `.task` | `.litertlm` |

> **신규 프로젝트**라면 LiteRT-LM을 선택하세요. **기존 코드베이스** 유지보수 목적이라면 MediaPipe API도 계속 사용 가능합니다.

---

## 2. 왜 필요한가?

| 비교 항목 | 클라우드 API | 온디바이스 AI |
|-----------|------------|--------------|
| 개인정보 | 서버 전송됨 | 디바이스 내부에서만 처리 |
| 응답 지연 | 100ms~수 초 (네트워크 의존) | 수십 ms |
| 오프라인 환경 | 사용 불가 | 완전 지원 |
| 반복 호출 비용 | API 호출당 과금 | 무료 |
| 모델 파라미터 | 무제한 | 1B~4B 권장 |

구체적인 사용 시나리오:

- **기업 내부 문서 요약**: 기밀 문서를 외부 서버에 보내지 않고 요약·번역
- **오프라인 AI 어시스턴트**: 지하철, 항공기 내 AI 챗봇
- **실시간 텍스트 자동완성**: 키 입력마다 즉시 추천 (지연 없음)
- **코드 리뷰 보조 도구**: IDE 플러그인에서 오프라인 AI 코드 리뷰

---

## 3. 개발 환경 준비

### 3.1 지원 디바이스

LLM Inference API는 고성능 GPU를 갖춘 플래그십 단말에서 최적으로 동작합니다.

- **권장:** Pixel 8 / 8 Pro / 9 Pro 이상, Samsung Galaxy S23 / S24 이상
- **에뮬레이터 미지원:** GPU Delegate를 사용하므로 에뮬레이터에서는 정상 동작하지 않습니다

### 3.2 Gradle 설정

```kotlin
// build.gradle.kts (Module)
dependencies {
    // MediaPipe LLM Inference API (현재 유지보수 전용, 기존 프로젝트용)
    implementation("com.google.mediapipe:tasks-genai:0.10.27")

    // Kotlin Coroutines (스트리밍 처리를 위한 필수 의존성)
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.8.1")
    implementation("androidx.lifecycle:lifecycle-viewmodel-ktx:2.8.7")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
}
```

### 3.3 모델 준비

Gemma-3 1B 4비트 양자화 모델(`.task` 형식)을 HuggingFace에서 다운로드한 뒤 ADB로 디바이스에 푸시합니다.

```bash
# adb로 디바이스에 모델 파일 복사
adb push gemma-3-1b-it-int4.task /data/local/tmp/gemma-3-1b-it-int4.task

# 파일이 올바르게 복사됐는지 확인
adb shell ls -la /data/local/tmp/gemma-3-1b-it-int4.task
```

---

## 4. 실제 구현 예제 1: 기본 텍스트 생성

다음 코드는 `LlmInference`를 초기화하고 단일 프롬프트에 대한 완성된 응답을 반환하는 기본 패턴입니다.

```kotlin
import android.content.Context
import com.google.mediapipe.tasks.genai.llminference.LlmInference
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext

class GemmaRepository(private val context: Context) {

    companion object {
        private const val MODEL_PATH = "/data/local/tmp/gemma-3-1b-it-int4.task"
    }

    // lazy 초기화 — 첫 호출 시 모델 로딩 (3~10초 소요)
    private val llmInference: LlmInference by lazy {
        val options = LlmInference.LlmInferenceOptions.builder()
            .setModelPath(MODEL_PATH)
            .setMaxTokens(1024)       // 최대 생성 토큰 수
            .setMaxTopK(40)           // 샘플링 후보 수 (다양성 조절)
            .setTemperature(0.8f)     // 창의성 조절 (0.0 = 결정론, 1.0 = 창의)
            .setRandomSeed(42)        // 동일 시드로 재현 가능한 결과
            .build()

        LlmInference.createFromOptions(context, options)
    }

    /**
     * 단일 응답을 반환하는 블로킹 방식.
     * 반드시 Dispatchers.IO에서 호출해야 메인 스레드를 차단하지 않습니다.
     */
    suspend fun generateText(prompt: String): Result<String> =
        withContext(Dispatchers.IO) {
            runCatching {
                llmInference.generateResponse(prompt)
            }
        }

    /**
     * 사용 완료 후 반드시 호출하여 GPU 메모리를 해제합니다.
     */
    fun close() = llmInference.close()
}
```

**ViewModel에서 활용:**

```kotlin
class SimpleGenerationViewModel(
    private val repository: GemmaRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow<UiState>(UiState.Idle)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    fun generateAnswer(prompt: String) {
        _uiState.value = UiState.Loading
        viewModelScope.launch {
            repository.generateText(prompt).fold(
                onSuccess = { text -> _uiState.value = UiState.Success(text) },
                onFailure = { e -> _uiState.value = UiState.Error(e.message ?: "Unknown error") }
            )
        }
    }

    override fun onCleared() {
        super.onCleared()
        repository.close()
    }

    sealed class UiState {
        object Idle : UiState()
        object Loading : UiState()
        data class Success(val text: String) : UiState()
        data class Error(val message: String) : UiState()
    }
}
```

---

## 5. 실제 구현 예제 2: Kotlin Flow 기반 실시간 스트리밍

토큰이 생성될 때마다 UI를 업데이트하는 스트리밍 방식입니다. ChatGPT처럼 텍스트가 실시간으로 나타나는 UX를 구현합니다.

```kotlin
import com.google.mediapipe.tasks.genai.llminference.LlmInference
import kotlinx.coroutines.channels.awaitClose
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.callbackFlow

class GemmaStreamRepository(private val context: Context) {

    companion object {
        private const val MODEL_PATH = "/data/local/tmp/gemma-3-1b-it-int4.task"
    }

    /**
     * generateResponseAsync + callbackFlow를 조합하여 토큰 단위 스트리밍 Flow를 생성합니다.
     * 각 호출마다 별도의 LlmInference 인스턴스를 생성하므로 병렬 세션은 허용되지 않습니다.
     */
    fun generateStream(prompt: String): Flow<String> = callbackFlow {
        val options = LlmInference.LlmInferenceOptions.builder()
            .setModelPath(MODEL_PATH)
            .setMaxTokens(2048)
            .setTemperature(0.7f)
            .setResultListener { partialResult, done ->
                // 내부 추론 스레드에서 호출됨 — trySend는 thread-safe
                trySend(partialResult)
                if (done) close()           // EOS 도달 시 채널 완료
            }
            .setErrorListener { error ->
                close(Exception("LLM error: ${error.message}"))
            }
            .build()

        val inference = LlmInference.createFromOptions(context, options)
        inference.generateResponseAsync(prompt)

        // 코루틴 취소 또는 채널 닫힘 시 GPU 메모리 해제
        awaitClose { inference.close() }
    }
}

// ViewModel에서 스트리밍 텍스트 누적
class ChatViewModel(
    private val repository: GemmaStreamRepository
) : ViewModel() {

    private val _streamText = MutableStateFlow("")
    val streamText: StateFlow<String> = _streamText.asStateFlow()

    private val _isGenerating = MutableStateFlow(false)
    val isGenerating: StateFlow<Boolean> = _isGenerating.asStateFlow()

    fun sendMessage(userPrompt: String) {
        if (_isGenerating.value) return   // 중복 실행 방지

        _streamText.value = ""
        _isGenerating.value = true

        viewModelScope.launch {
            repository.generateStream(userPrompt)
                .collect { chunk ->
                    _streamText.value += chunk
                }
            _isGenerating.value = false
        }
    }
}
```

**Jetpack Compose UI와 연동:**

```kotlin
@Composable
fun ChatScreen(viewModel: ChatViewModel = viewModel()) {
    val streamText by viewModel.streamText.collectAsStateWithLifecycle()
    val isGenerating by viewModel.isGenerating.collectAsStateWithLifecycle()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp)
    ) {
        // 스트리밍 응답 출력 영역
        Card(
            modifier = Modifier
                .fillMaxWidth()
                .weight(1f)
        ) {
            Box(
                modifier = Modifier
                    .padding(16.dp)
                    .fillMaxSize()
            ) {
                Text(
                    text = streamText.ifEmpty { "AI 응답이 여기에 나타납니다." },
                    style = MaterialTheme.typography.bodyLarge
                )
                // 생성 중 커서 블링크 표시
                if (isGenerating) {
                    CircularProgressIndicator(
                        modifier = Modifier
                            .size(16.dp)
                            .align(Alignment.BottomEnd),
                        strokeWidth = 2.dp
                    )
                }
            }
        }

        Spacer(Modifier.height(16.dp))

        Button(
            onClick = {
                viewModel.sendMessage(
                    "Kotlin Coroutines와 Flow의 차이점을 초보자에게 설명해줘"
                )
            },
            enabled = !isGenerating,
            modifier = Modifier.align(Alignment.End)
        ) {
            Text(if (isGenerating) "생성 중..." else "AI에게 물어보기")
        }
    }
}
```

---

## 6. 주의사항 및 성능 최적화 팁

### 6.1 메모리 관리: 반드시 close() 호출

LLM 모델은 GPU 메모리를 수백 MB 이상 점유합니다. 사용 완료 후 반드시 해제하세요.

```kotlin
// 단발성 처리에는 AutoCloseable use{} 블록 활용
LlmInference.createFromOptions(context, options).use { inference ->
    val result = inference.generateResponse(prompt)
    processResult(result)
} // 블록 종료 시 자동으로 close() 호출
```

### 6.2 모델 초기화 비용 최소화

Gemma-3 1B 모델의 초기 로딩에는 3~10초가 소요됩니다. `Application` 클래스에서 미리 초기화하거나 Splash Screen 단계에서 백그라운드로 로드하세요.

```kotlin
class MyApplication : Application() {
    val gemmaRepository: GemmaRepository by lazy {
        GemmaRepository(this)
    }

    override fun onCreate() {
        super.onCreate()
        // 앱 시작 시 백그라운드에서 모델 미리 로드
        kotlinx.coroutines.GlobalScope.launch(Dispatchers.IO) {
            gemmaRepository.warmUp()   // 더미 쿼리로 초기화 완료
        }
    }
}
```

### 6.3 GPU 가속 명시적 활성화

```kotlin
val options = LlmInference.LlmInferenceOptions.builder()
    .setModelPath(modelPath)
    .setAcceleratorName("GPU")  // CPU 대비 최대 3배 이상 속도 향상
    .build()
```

### 6.4 단일 세션 제약

`LlmInference` 인스턴스 하나는 동시에 하나의 `generateResponseAsync()` 세션만 처리 가능합니다. 멀티 세션이 필요하다면 인스턴스를 여러 개 생성하되, 메모리 한도를 초과하지 않도록 주의하세요.

### 6.5 LiteRT-LM 마이그레이션 로드맵

Google은 2024년 말 기준 MediaPipe LLM Inference API를 유지보수 전용으로 전환했습니다. 신규 프로젝트에서는 아래 의존성을 사용하는 LiteRT-LM API를 채택하세요:

```kotlin
// build.gradle.kts - LiteRT-LM (신규 프로젝트 권장)
dependencies {
    implementation("com.google.ai.edge.litert:litert-lm:1.0.0")
}
```

LiteRT-LM API는 Kotlin Coroutines를 1급 시민으로 지원하며, `suspend fun` 기반 인터페이스를 제공하여 별도의 `callbackFlow` 래핑 없이 바로 `collect`할 수 있습니다.

---

## 7. 정리

| 단계 | 핵심 내용 |
|------|-----------|
| 모델 선택 | Gemma-3 1B INT4 (`.task`) — 모바일 최적 |
| 초기화 | `lazy { LlmInference.createFromOptions(context, options) }` |
| 단일 응답 | `generateResponse()` — `Dispatchers.IO`에서 호출 |
| 스트리밍 | `generateResponseAsync()` + `callbackFlow` → Kotlin Flow |
| 메모리 | 사용 후 반드시 `close()` 또는 `use {}` |
| 신규 프로젝트 | LiteRT-LM API로 전환 권장 |

온디바이스 AI는 더 이상 실험적 기술이 아닙니다. Pixel 8 이상의 디바이스에서 Gemma 1B 모델이 초당 20토큰 이상의 속도로 동작하며, 이를 Kotlin Flow로 연결하면 반응형 AI 앱을 클라우드 없이 완성할 수 있습니다.

## 참고 자료

- [MediaPipe LLM Inference Guide for Android](https://developers.google.com/edge/mediapipe/solutions/genai/llm_inference/android)
- [LiteRT-LM Overview — Google AI Edge](https://developers.google.com/edge/litert-lm/overview)
- [Google AI Edge Gallery (오픈소스 샘플 앱)](https://github.com/google-ai-edge/gallery)
- [Gemma on HuggingFace — 모델 다운로드](https://huggingface.co/google/gemma-3-1b-it)
