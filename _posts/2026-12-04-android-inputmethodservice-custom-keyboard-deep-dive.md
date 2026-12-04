---
layout: post
title: "Android InputMethodService 심화: InputConnection·EditorInfo·onCreateInputView로 커스텀 소프트 키보드 완전 구현하기"
date: 2026-12-04
categories: [android]
tags: [android, ime, inputmethodservice, inputconnection, editorinfo, keyboard, kotlin]
---

소프트 키보드, 필기 인식기, 음성 입력기처럼 사용자가 텍스트를 입력할 때 나타나는 UI 컴포넌트를 통칭해 **IME(Input Method Editor)**라 부릅니다. Android에서 IME는 `InputMethodService`를 상속한 `Service` 컴포넌트로 구현되며, 시스템 전역에 등록되어 어떤 앱의 텍스트 필드에서도 활성화될 수 있습니다. 이 글에서는 IME 아키텍처의 핵심 원리부터 실전 Kotlin 구현, 그리고 보안·성능 주의사항까지 깊이 있게 다룹니다.

## IME란 무엇이고 어떻게 작동하는가

IME의 핵심 아키텍처는 세 가지 레이어로 이루어집니다.

**IME Service 레이어**: `InputMethodService`를 확장한 클래스로, UI 생성·생명주기·텍스트 전달을 모두 담당합니다. Android 시스템은 텍스트 필드에 포커스가 생길 때 이 서비스를 바인드합니다.

**InputConnection 레이어**: IME와 현재 포커스된 텍스트 필드 사이의 통신 채널입니다. `getCurrentInputConnection()`으로 얻으며, 이를 통해 텍스트를 삽입하거나 커서 주변 텍스트를 읽고 삭제합니다.

**EditorInfo 레이어**: 현재 포커스된 텍스트 필드의 메타데이터(입력 타입, 힌트, 액션 등)를 담습니다. IME는 이 정보를 바탕으로 숫자 패드 또는 알파벳 키보드 등 UI를 최적화합니다.

IME 생명주기는 다음 순서로 진행됩니다.

1. `onInitializeInterface()` — 처음 바인드될 때 UI 초기화
2. `onBindInput()` — 새 클라이언트 앱에 바인드
3. `onStartInput(EditorInfo, Boolean)` — 입력 세션 시작
4. `onCreateInputView()` — 소프트 키보드 뷰 생성 (최초 1회)
5. `onStartInputView(EditorInfo, Boolean)` — 입력 뷰 표시
6. `onFinishInput()` — 입력 세션 종료

## 왜 커스텀 IME를 직접 구현해야 하는가

대부분의 앱은 시스템 기본 키보드로 충분합니다. 그러나 다음 시나리오에서는 커스텀 IME가 필수입니다.

**기업용 보안 키보드**: 일반 키보드는 사용자 입력을 제3자 서버로 전송할 수 있습니다. 금융·의료·군사 앱에서는 클립보드 차단, 외부 전송 금지 기능을 갖춘 전용 IME를 배포합니다.

**특수 입력 방식**: 화학 기호, 수학 공식, 악보 기호처럼 표준 키보드로 입력하기 어려운 도메인 특화 문자 집합이 필요한 경우에 사용합니다.

**접근성 도구**: 스위치 액세스, 시선 추적, 발음 불가 사용자를 위한 대안적 입력 방식을 제공합니다.

**IME 기반 자동화**: 텍스트 필드 내용을 실시간 분석해 번역, 맞춤법 교정, 코드 자동 완성을 제공합니다.

## 실제 구현 예제

### 예제 1: 기본 IME Service 선언 및 뷰 구성

먼저 Manifest에 Service를 선언합니다. `BIND_INPUT_METHOD` 권한과 `android.view.InputMethod` 인텐트 필터가 반드시 포함되어야 합니다.

```xml
<!-- AndroidManifest.xml -->
<service
    android:name=".SimpleIMEService"
    android:label="@string/ime_label"
    android:permission="android.permission.BIND_INPUT_METHOD">
    <intent-filter>
        <action android:name="android.view.InputMethod" />
    </intent-filter>
    <meta-data
        android:name="android.view.im"
        android:resource="@xml/method" />
</service>
```

IME XML 리소스 파일(`res/xml/method.xml`)에는 서브타입을 정의합니다.

```xml
<!-- res/xml/method.xml -->
<input-method xmlns:android="http://schemas.android.com/apk/res/android"
    android:settingsActivity="com.example.ime.SettingsActivity">
    <subtype
        android:label="%s"
        android:imeSubtypeLocale="ko-KR"
        android:imeSubtypeMode="keyboard" />
</input-method>
```

이제 `InputMethodService`를 확장하는 핵심 Kotlin 클래스를 작성합니다.

```kotlin
class SimpleIMEService : InputMethodService() {

    private var currentEditorInfo: EditorInfo? = null

    override fun onCreateInputView(): View {
        return layoutInflater.inflate(R.layout.keyboard_layout, null).apply {
            setupKeys(this)
        }
    }

    override fun onStartInput(attribute: EditorInfo, restarting: Boolean) {
        super.onStartInput(attribute, restarting)
        currentEditorInfo = attribute
    }

    override fun onStartInputView(info: EditorInfo, restarting: Boolean) {
        super.onStartInputView(info, restarting)
        val inputClass = info.inputType and InputType.TYPE_MASK_CLASS
        when (inputClass) {
            InputType.TYPE_CLASS_NUMBER,
            InputType.TYPE_CLASS_PHONE -> showNumericKeyboard()
            else -> showAlphaKeyboard()
        }
    }

    private fun setupKeys(rootView: View) {
        val keys = mapOf(
            R.id.key_a to "a", R.id.key_b to "b", R.id.key_c to "c"
            // ... 나머지 키들
        )
        keys.forEach { (viewId, char) ->
            rootView.findViewById<Button>(viewId)?.setOnClickListener {
                commitChar(char)
            }
        }
        rootView.findViewById<Button>(R.id.key_backspace)?.setOnClickListener {
            handleBackspace()
        }
        rootView.findViewById<Button>(R.id.key_done)?.setOnClickListener {
            handleDone()
        }
    }

    private fun commitChar(char: String) {
        currentInputConnection?.commitText(char, 1)
    }

    private fun handleBackspace() {
        val ic = currentInputConnection ?: return
        val selectedText = ic.getSelectedText(0)
        if (selectedText.isNullOrEmpty()) {
            ic.deleteSurroundingText(1, 0)
        } else {
            ic.commitText("", 1)
        }
    }

    private fun handleDone() {
        val info = currentEditorInfo ?: return
        val actionId = info.imeOptions and EditorInfo.IME_MASK_ACTION
        currentInputConnection?.performEditorAction(actionId)
    }

    private fun showNumericKeyboard() { /* 숫자 키보드 레이아웃 전환 */ }
    private fun showAlphaKeyboard() { /* 알파벳 키보드 레이아웃 전환 */ }
}
```

`onCreateInputView()`는 최초 한 번만 호출됩니다. 이후에는 같은 뷰 인스턴스가 재사용되므로 뷰를 매번 새로 생성하는 것은 불필요한 오버헤드를 만듭니다.

### 예제 2: InputConnection을 활용한 고급 텍스트 처리

단순 문자 입력을 넘어서, 커서 주변 텍스트를 분석하고 `setComposingText()`를 활용하면 한국어 조합 같은 풍부한 입력 경험을 구현할 수 있습니다.

```kotlin
class AdvancedTextHandler(private val service: InputMethodService) {

    fun getWordBeforeCursor(maxLength: Int = 20): String {
        val ic = service.currentInputConnection ?: return ""
        return ic.getTextBeforeCursor(maxLength, 0)?.toString() ?: ""
    }

    // 조합 문자 미리보기 후 최종 커밋 (예: 한국어 모아쓰기)
    fun setComposingAndCommit(partial: String, final: String) {
        val ic = service.currentInputConnection ?: return
        ic.beginBatchEdit()
        try {
            ic.setComposingText(partial, 1)   // 미리보기: "안녕하"
            ic.commitText(final, 1)            // 최종: "안녕하세요"
            ic.finishComposingText()
        } finally {
            ic.endBatchEdit()
        }
    }

    // 커서 앞 단어 전체를 자동 교정으로 대체
    fun replaceCurrentWord(replacement: String) {
        val ic = service.currentInputConnection ?: return
        val before = ic.getTextBeforeCursor(100, 0) ?: return
        val wordStart = before.indexOfLast { it.isWhitespace() }.let {
            if (it == -1) 0 else it + 1
        }
        val wordLength = before.length - wordStart

        ic.beginBatchEdit()
        try {
            ic.deleteSurroundingText(wordLength, 0)
            ic.commitText(replacement, 1)
        } finally {
            ic.endBatchEdit()
        }
    }

    // 비밀번호 필드 여부 확인
    fun isPasswordField(editorInfo: EditorInfo): Boolean {
        val variation = editorInfo.inputType and InputType.TYPE_MASK_VARIATION
        return variation == InputType.TYPE_TEXT_VARIATION_PASSWORD ||
               variation == InputType.TYPE_TEXT_VARIATION_VISIBLE_PASSWORD ||
               variation == InputType.TYPE_TEXT_VARIATION_WEB_PASSWORD
    }

    // 하드웨어 키 이벤트 가로채기
    fun onKeyDown(keyCode: Int, event: KeyEvent): Boolean {
        return when (keyCode) {
            KeyEvent.KEYCODE_BACK -> {
                service.requestHideSelf(0)
                true
            }
            KeyEvent.KEYCODE_DEL -> {
                service.currentInputConnection?.deleteSurroundingText(1, 0)
                true
            }
            else -> false
        }
    }
}
```

`beginBatchEdit()` / `endBatchEdit()` 쌍으로 여러 `InputConnection` 연산을 원자적으로 묶으면, 중간 상태가 사용자 화면에 플리커로 노출되지 않습니다. 성능 측면에서도 필수 패턴입니다.

## 주의사항 및 실전 팁

### 비밀번호 필드 보안
`TYPE_TEXT_VARIATION_PASSWORD` 변형이 감지되면 반드시 후보 뷰(CandidatesView)를 숨기고 입력 미리보기도 표시하지 않아야 합니다. 비밀번호를 외부 서버로 전송하거나 디바이스에 저장하는 행위는 절대 금지입니다.

```kotlin
override fun onStartInputView(info: EditorInfo, restarting: Boolean) {
    super.onStartInputView(info, restarting)
    if (handler.isPasswordField(info)) {
        setCandidatesViewShown(false)
    }
}
```

### TYPE_NULL 처리
`EditorInfo.inputType`이 `InputType.TYPE_NULL`인 경우, 그 텍스트 필드는 복잡한 편집을 지원하지 않습니다. `commitText()` 대신 반드시 raw `KeyEvent`만 전송해야 합니다.

```kotlin
if (info.inputType == InputType.TYPE_NULL) {
    sendDownUpKeyEvents(KeyEvent.KEYCODE_A)
} else {
    currentInputConnection?.commitText("a", 1)
}
```

### 메모리 관리
IME는 시스템에 상주하므로 메모리 누수에 특히 주의해야 합니다. `onFinishInputView()`에서 무거운 리소스를 해제하고, `onDestroy()`에서 완전히 정리하세요.

### Android 11+ Inline Autocomplete
Android 11부터 IME는 `InlineSuggestionsRequest`를 통해 Autofill Framework와 통합해 드롭다운 대신 키보드 위 인라인 영역에 자동완성 제안을 표시할 수 있습니다. `onCreateInlineSuggestionsRequest()`를 구현하면 패스워드 매니저, 주소록 자동완성과 연동됩니다.

### 서브타입과 언어 전환
여러 언어·입력 방식을 지원하려면 `method.xml`에 `<subtype>`을 여러 개 선언하고, 사용자가 언어 전환 키를 누를 때 `switchToNextInputMethod(false)`를 호출합니다. `shouldOfferSwitchingToNextInputMethod()`로 전환 버튼 노출 여부를 먼저 확인하는 것도 좋은 습관입니다.

### 테스트 전략
IME는 에뮬레이터보다 실기기에서 테스트하는 것이 훨씬 정확합니다. `Settings > System > Language & Input > On-screen keyboard`에서 직접 활성화하고, 이메일·전화번호·비밀번호·URL 등 다양한 `InputType`을 가진 테스트 앱을 만들어 각 필드별 동작을 검증하세요. 특히 `TYPE_TEXT_VARIATION_PASSWORD` 처리가 올바른지 반드시 확인해야 합니다.

---

`InputMethodService`는 처음에는 복잡해 보이지만, 생명주기와 `InputConnection` API를 이해하면 완전히 커스터마이즈된 보안 키보드, 도메인 특화 입력기, 접근성 도구를 구현할 수 있습니다. 다음 단계로 `InlineSuggestionsResponse` 통합과 Jetpack Compose 기반 IME UI를 탐구해 보세요.

## 참고 자료
- [Android 공식 가이드: Input Method 만들기](https://developer.android.com/guide/topics/text/creating-input-method)
- [InputMethodService Kotlin API 레퍼런스](https://developer.android.com/reference/kotlin/android/inputmethodservice/InputMethodService)
