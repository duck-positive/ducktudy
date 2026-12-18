---
layout: post
title: "Android Espresso UI 테스팅 심화: ActivityScenario·ViewMatcher·ViewAction·Idling Resource로 견고한 계측 테스트 완전 정복"
date: 2026-12-18
categories: [android]
tags: [android, espresso, testing, ui-test, instrumented-test, activity-scenario, idling-resource, viewmatcher]
---

## Espresso란 무엇인가?

Espresso는 Google이 제공하는 Android 공식 UI 계측 테스트(Instrumented Test) 프레임워크입니다. 사용자가 앱과 상호작용하는 방식 — 버튼 클릭, 텍스트 입력, 화면 스크롤 — 을 그대로 코드로 표현할 수 있도록 설계되어 있습니다.

Espresso의 가장 큰 특징은 **자동 동기화**입니다. 테스트 코드가 `onView()`를 호출할 때마다 Espresso는 다음 조건이 모두 충족될 때까지 대기합니다.

- 메인 스레드의 메시지 큐가 비어있을 것
- 실행 중인 `AsyncTask`가 없을 것
- 개발자가 등록한 모든 Idling Resource가 유휴(idle) 상태일 것

이 덕분에 `Thread.sleep()`이나 `CountDownLatch` 같은 불안정한 대기 패턴 없이도 비동기 작업이 완료된 뒤 UI 상태를 검증할 수 있습니다.

## 왜 Espresso가 필요한가?

UI 테스트를 처음 작성하다 보면 흔히 이런 코드를 짜게 됩니다.

```kotlin
// 나쁜 패턴 — 절대 하지 말 것
loginButton.performClick()
Thread.sleep(3000) // 네트워크 응답을 기다린다고 가정
assertEquals("환영합니다", welcomeText.text)
```

이 접근법에는 치명적인 문제가 있습니다. 느린 디바이스에서는 3초가 부족할 수 있고, 빠른 디바이스에서는 3초가 낭비입니다. 더 큰 문제는 CI 환경과 로컬 환경 간 타이밍 차이로 인해 **flaky test**(간헐적으로 실패하는 테스트)가 발생한다는 것입니다.

Espresso는 이 문제를 근본적으로 해결합니다. 앱이 실제로 유휴 상태가 될 때까지 지능적으로 대기하므로, 테스트는 빠르면서도 신뢰할 수 있습니다.

## 프로젝트 설정

`build.gradle.kts (app)` 에 다음 의존성을 추가합니다.

```kotlin
android {
    defaultConfig {
        testInstrumentationRunner = "androidx.test.runner.AndroidJUnitRunner"
    }
}

dependencies {
    androidTestImplementation("androidx.test.ext:junit:1.2.1")
    androidTestImplementation("androidx.test.espresso:espresso-core:3.6.1")
    androidTestImplementation("androidx.test.espresso:espresso-contrib:3.6.1") // RecyclerView 등
    androidTestImplementation("androidx.test.espresso:espresso-intents:3.6.1") // Intent 검증
    androidTestImplementation("androidx.test.espresso:espresso-idling-resource:3.6.1")
    androidTestImplementation("androidx.test:runner:1.6.1")
    androidTestImplementation("androidx.test:rules:1.6.1")
}
```

> **주의:** `espresso-core`는 `hamcrest`에 의존하므로, 테스트 코드에서 `is()`, `allOf()`, `not()` 등의 Hamcrest 매처를 그대로 사용할 수 있습니다.

## 핵심 API: ViewMatcher · ViewAction · ViewAssertion

Espresso의 모든 테스트는 세 가지 개념으로 이루어집니다.

| 개념 | 역할 | 대표 함수 |
|------|------|-----------|
| `ViewMatcher` | 테스트 대상 뷰를 찾는다 | `withId()`, `withText()`, `withContentDescription()` |
| `ViewAction` | 뷰에 동작을 가한다 | `click()`, `typeText()`, `scrollTo()`, `swipeUp()` |
| `ViewAssertion` | 뷰의 상태를 검증한다 | `matches(isDisplayed())`, `doesNotExist()` |

```
onView(/* ViewMatcher */)
    .perform(/* ViewAction */)
    .check(/* ViewAssertion */)
```

이 세 단계가 Espresso 테스트의 뼈대입니다.

## 실전 예제 1: 로그인 화면 UI 테스트

다음 예제는 이메일/비밀번호를 입력하고 로그인 버튼을 누른 뒤, 성공 메시지가 표시되는지 검증합니다.

```kotlin
@RunWith(AndroidJUnit4::class)
class LoginActivityTest {

    @get:Rule
    val activityRule = ActivityScenarioRule(LoginActivity::class.java)

    @Test
    fun 올바른_자격증명_입력시_환영_메시지가_표시된다() {
        // 이메일 필드에 텍스트 입력
        onView(withId(R.id.et_email))
            .perform(typeText("user@example.com"), closeSoftKeyboard())

        // 비밀번호 필드에 텍스트 입력
        onView(withId(R.id.et_password))
            .perform(typeText("password123"), closeSoftKeyboard())

        // 로그인 버튼 클릭
        onView(withId(R.id.btn_login))
            .perform(click())

        // 환영 메시지가 화면에 표시되는지 확인
        onView(withId(R.id.tv_welcome))
            .check(matches(isDisplayed()))
            .check(matches(withText(containsString("환영합니다"))))
    }

    @Test
    fun 빈_이메일_입력시_에러_메시지가_표시된다() {
        onView(withId(R.id.btn_login)).perform(click())

        onView(withId(R.id.til_email))
            .check(matches(hasDescendant(withText("이메일을 입력해주세요"))))
    }

    @Test
    fun 뒤로가기_버튼_동작_확인() {
        // ActivityScenario를 통해 Activity 상태를 직접 제어
        activityRule.scenario.onActivity { activity ->
            activity.onBackPressed()
        }
        // 액티비티가 종료되었는지 확인
        activityRule.scenario.result.resultCode // 필요시 resultCode 검증
    }
}
```

`ActivityScenarioRule`은 테스트 전후에 액티비티를 자동으로 시작/종료하며, 멀티윈도우나 화면 회전 같은 Configuration Change도 `ActivityScenario.recreate()`로 쉽게 테스트할 수 있습니다.

### 복합 ViewMatcher로 정확한 뷰 선택하기

동일한 `R.id`를 가진 뷰가 여러 개 존재할 때는 `allOf()`로 조건을 조합합니다.

```kotlin
// id와 텍스트를 동시에 조건으로 지정
onView(allOf(withId(R.id.tv_item_title), withText("Android"))).perform(click())

// 특정 뷰 계층 안에 있는 뷰를 선택 (withParent 사용)
onView(allOf(withId(R.id.btn_delete), withParent(withId(R.id.layout_first_item))))
    .perform(click())

// 화면에 보이는 뷰만 선택 (RecyclerView 중복 id 대응)
onView(allOf(withId(R.id.tv_title), isDisplayed())).check(matches(withText("제목")))
```

## 실전 예제 2: 비동기 작업과 Idling Resource

가장 흔한 Espresso 문제는 Retrofit 네트워크 호출이나 Room 쿼리처럼 Espresso가 인식하지 못하는 비동기 작업입니다. 이때 `CountingIdlingResource`를 사용합니다.

### 프로덕션 코드에 IdlingResource 삽입

```kotlin
// 싱글턴으로 관리하는 IdlingResource 래퍼
object EspressoIdlingResource {
    private const val RESOURCE = "GLOBAL"

    @JvmField
    val countingIdlingResource = CountingIdlingResource(RESOURCE)

    fun increment() {
        countingIdlingResource.increment()
    }

    fun decrement() {
        if (!countingIdlingResource.isIdleNow) {
            countingIdlingResource.decrement()
        }
    }
}

// Repository에서 네트워크 요청 전후에 카운터 조작
class UserRepository(private val api: UserApi) {

    suspend fun fetchUser(userId: String): User {
        EspressoIdlingResource.increment() // 비동기 작업 시작 알림
        return try {
            api.getUser(userId)
        } finally {
            EspressoIdlingResource.decrement() // 비동기 작업 완료 알림
        }
    }
}
```

### 테스트 코드에서 IdlingResource 등록

```kotlin
@RunWith(AndroidJUnit4::class)
class UserProfileTest {

    @get:Rule
    val activityRule = ActivityScenarioRule(UserProfileActivity::class.java)

    @Before
    fun registerIdlingResource() {
        // 테스트 시작 전에 IdlingResource를 Espresso에 등록
        IdlingRegistry.getInstance().register(
            EspressoIdlingResource.countingIdlingResource
        )
    }

    @After
    fun unregisterIdlingResource() {
        // 테스트 종료 후 반드시 해제 (메모리 누수 방지)
        IdlingRegistry.getInstance().unregister(
            EspressoIdlingResource.countingIdlingResource
        )
    }

    @Test
    fun 사용자_프로필이_로딩된_후_이름이_표시된다() {
        // Espresso는 CountingIdlingResource 카운터가 0이 될 때까지 자동 대기
        // Thread.sleep() 불필요!
        onView(withId(R.id.tv_user_name))
            .check(matches(isDisplayed()))
            .check(matches(not(withText(""))))
    }

    @Test
    fun 편집_버튼_클릭시_편집_화면으로_이동한다() {
        // 프로필 로드 완료 대기 후 버튼 클릭
        onView(withId(R.id.fab_edit)).perform(click())

        // EditProfileActivity로 전환 확인
        onView(withId(R.id.et_name)).check(matches(isDisplayed()))
    }
}
```

## RecyclerView 테스트 (espresso-contrib)

RecyclerView는 `AdapterView`와 달리 뷰 재사용 메커니즘이 달라 `onData()`가 작동하지 않습니다. `espresso-contrib`의 `RecyclerViewActions`를 사용합니다.

```kotlin
@Test
fun 세번째_아이템_클릭시_상세_화면이_열린다() {
    // 특정 위치로 스크롤
    onView(withId(R.id.rv_items))
        .perform(RecyclerViewActions.scrollToPosition<RecyclerView.ViewHolder>(10))

    // 특정 위치의 아이템 클릭
    onView(withId(R.id.rv_items))
        .perform(RecyclerViewActions.actionOnItemAtPosition<RecyclerView.ViewHolder>(2, click()))

    // 아이템 내부의 특정 뷰 클릭 (커스텀 ViewAction)
    onView(withId(R.id.rv_items))
        .perform(
            RecyclerViewActions.actionOnItem<RecyclerView.ViewHolder>(
                hasDescendant(withText("삭제할 항목")),
                click()
            )
        )

    onView(withId(R.id.tv_detail_title)).check(matches(isDisplayed()))
}
```

## Espresso Intents: Intent 검증과 스텁

외부 앱(카메라, 갤러리, 지도 등)과의 연동 테스트에는 `espresso-intents`를 사용합니다.

```kotlin
@RunWith(AndroidJUnit4::class)
class ShareActivityTest {

    @get:Rule
    val intentsRule = IntentsRule() // IntentsTestRule 대신 IntentsRule 사용 (최신)

    @get:Rule
    val activityRule = ActivityScenarioRule(ShareActivity::class.java)

    @Test
    fun 공유_버튼_클릭시_공유_Intent가_발송된다() {
        onView(withId(R.id.btn_share)).perform(click())

        intended(
            allOf(
                hasAction(Intent.ACTION_SEND),
                hasType("text/plain")
            )
        )
    }

    @Test
    fun 사진_선택_버튼_클릭시_갤러리_Intent가_발송된다() {
        // 갤러리 Intent를 가로채고 가짜 결과를 반환
        val resultData = Intent().apply {
            data = Uri.parse("content://media/external/images/media/1")
        }
        intending(hasAction(Intent.ACTION_PICK))
            .respondWith(Instrumentation.ActivityResult(Activity.RESULT_OK, resultData))

        onView(withId(R.id.btn_pick_image)).perform(click())

        // 가짜 이미지 URI가 처리되어 ImageView가 업데이트되었는지 확인
        onView(withId(R.id.iv_selected_image)).check(matches(isDisplayed()))
    }
}
```

## 커스텀 ViewMatcher 작성

기본 제공 매처로 부족할 때는 커스텀 `ViewMatcher`를 작성합니다.

```kotlin
// EditText의 힌트 텍스트를 매칭하는 커스텀 매처
fun withHint(expectedHint: String): Matcher<View> {
    return object : TypeSafeMatcher<View>() {
        override fun describeTo(description: Description) {
            description.appendText("힌트가 '$expectedHint'인 뷰")
        }

        override fun matchesSafely(view: View): Boolean {
            if (view !is EditText) return false
            return view.hint?.toString() == expectedHint
        }
    }
}

// 사용 예
onView(withHint("이메일 주소를 입력하세요")).perform(typeText("test@example.com"))
```

## 주의사항 및 실전 팁

### 1. 소프트 키보드는 반드시 닫아라
`typeText()` 이후 키보드가 올라와 대상 뷰를 가리면 `NoMatchingViewException`이 발생합니다. `closeSoftKeyboard()`를 `perform()` 체인에 포함하거나 별도로 호출하세요.

```kotlin
onView(withId(R.id.et_search))
    .perform(typeText("검색어"), closeSoftKeyboard())
```

### 2. ScrollView 내부 뷰는 scrollTo() 선행 필요
화면 밖에 있는 뷰에 `click()`을 시도하면 실패합니다.

```kotlin
onView(withId(R.id.btn_bottom)).perform(scrollTo(), click())
```

### 3. 애니메이션 비활성화는 필수
Espresso는 애니메이션이 진행 중이면 동기화에 실패할 수 있습니다. 테스트 실행 전 개발자 옵션에서 아래 세 가지를 모두 0으로 설정하거나, `adb` 커맨드로 자동화하세요.

```bash
adb shell settings put global window_animation_scale 0
adb shell settings put global transition_animation_scale 0
adb shell settings put global animator_duration_scale 0
```

또는 `@Rule`로 `DisableAnimationsRule`을 추가하여 테스트 클래스에서 자동 처리할 수 있습니다.

### 4. IdlingResource는 반드시 @After에서 해제
`@Before`에서 등록한 IdlingResource를 `@After`에서 해제하지 않으면, 이후 테스트가 영구 대기 상태에 빠져 타임아웃됩니다.

### 5. 테스트 격리: 각 테스트는 독립적으로 실행되어야
테스트 간 공유 상태(SharedPreferences, Room DB, 싱글턴)가 있으면 테스트 실행 순서에 따라 결과가 달라집니다. `@Before`에서 초기화하거나, Hilt의 `@UninstallModules`와 `@TestInstallIn`을 활용해 테스트 전용 의존성을 주입하세요.

### 6. flaky test 디버깅: 뷰 계층 로그 활용
테스트 실패 시 Espresso가 출력하는 뷰 계층 로그를 활용합니다.

```
NoMatchingViewException: No views in hierarchy found matching: ...
View Hierarchy:
+>DecorView{...}
  +>LinearLayout{...}
    +>FrameLayout{...}
```

이 로그를 분석하면 왜 매처가 뷰를 찾지 못했는지 파악할 수 있습니다.

## 정리

Espresso는 단순한 UI 테스트 도구를 넘어, 사용자 행동을 코드로 명확히 표현하고 앱의 UI 계약을 자동으로 검증하는 강력한 프레임워크입니다. `ActivityScenario`로 액티비티 생명주기를 완전히 제어하고, `CountingIdlingResource`로 비동기 작업과 완벽히 동기화하며, `RecyclerViewActions`와 `Intents`로 복잡한 시나리오까지 테스트할 수 있습니다.

특히 CI/CD 파이프라인에 Espresso 테스트를 통합하면, 리팩토링과 신규 기능 추가 과정에서 UI 회귀를 조기에 발견할 수 있어 출시 품질을 크게 높일 수 있습니다.

## 참고 자료
- [Espresso 공식 문서](https://developer.android.com/training/testing/espresso)
- [Espresso 기초 가이드](https://developer.android.com/training/testing/espresso/basics)
- [Espresso Idling Resource](https://developer.android.com/training/testing/espresso/idling-resource)
- [Android Testing Samples (GitHub)](https://github.com/android/testing-samples)
