---
layout: post
title: "Jetpack Compose Preview 심화: PreviewParameter·커스텀 MultiPreview 애노테이션·LocalInspectionMode로 UI 검증 자동화하기"
date: 2026-12-20
categories: [android, compose]
tags: [jetpack-compose, preview, multipreview, previewparameter, android-studio, ui-testing]
---

Jetpack Compose가 도입된 이후, `@Preview` 애노테이션은 에뮬레이터 없이 UI를 빠르게 확인할 수 있는 핵심 도구로 자리 잡았습니다. 하지만 많은 개발자들이 `@Preview`의 기본 기능만 사용하다가 프리뷰가 쌓일수록 보일러플레이트가 폭발적으로 늘어나는 경험을 합니다. 이번 글에서는 `PreviewParameterProvider`, 커스텀 Multipreview 애노테이션, `LocalInspectionMode` 등 고급 기법을 체계적으로 정리하여, 단 몇 줄의 코드로 수십 가지 UI 조합을 자동 검증하는 방법을 알아봅니다.

---

## @Preview의 기본과 한계

`@Preview`는 `@Composable` 함수 위에 붙여 Android Studio의 디자인 패널에서 UI를 렌더링하는 애노테이션입니다. `Layoutlib`이라는 경량화된 Android 프레임워크 구현체를 사용하기 때문에 실제 기기나 에뮬레이터 없이도 거의 즉각적인 피드백을 받을 수 있습니다.

```kotlin
@Preview(
    name = "Light Mode",
    showBackground = true,
    backgroundColor = 0xFFFFFFFF
)
@Composable
fun ButtonPreview() {
    MaterialTheme {
        PrimaryButton(text = "로그인", onClick = {})
    }
}
```

`@Preview`가 지원하는 주요 파라미터는 다음과 같습니다.

- `name` / `group` : 디자인 패널에서 이름과 그룹으로 묶어 표시
- `widthDp` / `heightDp` : 미리보기 크기를 dp 단위로 고정
- `fontScale` : 폰트 크기 배율 (접근성 테스트에 필수)
- `uiMode` : `Configuration.UI_MODE_NIGHT_YES` 등을 넘겨 다크 모드 전환
- `locale` : `"ko"`, `"en"`, `"ar"` 등 로케일 테스트
- `device` : `"id:pixel_8"` 또는 `"spec:width=360dp,height=800dp,dpi=440"` 형식의 기기 스펙
- `showSystemUi` : 상태 바·네비게이션 바 포함 여부
- `wallpaper` : Dynamic Color 테스트용 배경 이미지

이 파라미터들을 모든 컴포저블 프리뷰 함수마다 반복 작성하면, 화면이 10개만 되어도 수백 줄의 반복 코드가 생깁니다. 여기서 Multipreview와 `PreviewParameter`가 등장합니다.

---

## 왜 Multipreview가 필요한가

실제 프로덕션 앱은 다음과 같은 모든 조합을 UI 레벨에서 검증해야 합니다.

- **다크 모드 / 라이트 모드**: Material You 테마 반응
- **폰트 크기**: 소형(0.85x) ~ 대형(1.3x) 접근성 대응
- **화면 크기**: 컴팩트(폰) / 미디엄(폴더블) / 익스팬디드(태블릿)
- **Dynamic Color**: 사용자 배경화면에 따른 색상 변화
- **로케일 / RTL**: 아랍어, 히브리어 등 오른쪽에서 왼쪽으로 쓰는 언어

화면 하나당 조합이 최소 2×5×3 = 30가지입니다. 이를 프리뷰 함수 하나하나로 작성하는 것은 비현실적입니다.

`androidx.compose.ui:ui-tooling-preview` **1.6.0** 이상에서는 내장 Multipreview 템플릿 애노테이션을 제공합니다.

| 애노테이션 | 생성되는 프리뷰 수 | 용도 |
|---|---|---|
| `@PreviewLightDark` | 2 | 라이트·다크 모드 |
| `@PreviewFontScale` | 7 | 7가지 폰트 배율 |
| `@PreviewScreenSizes` | 5 | 5가지 기준 기기 크기 |
| `@PreviewDynamicColors` | 4 | 4가지 배경화면 색상 |

단, 이 애노테이션들은 각자 독립적으로 작동합니다. `@PreviewLightDark`와 `@PreviewScreenSizes`를 함께 붙여도 2×5=10개가 아니라 2+5=7개가 렌더링됩니다. 모든 조합이 필요하다면 커스텀 Multipreview 애노테이션을 직접 만들어야 합니다.

---

## 실제 구현 예제 1: 커스텀 Multipreview 애노테이션

다크 모드와 두 가지 폰트 크기를 항상 함께 보고 싶다면, 아래처럼 조합 애노테이션을 정의합니다.

```kotlin
// 공유 모듈이나 :core:ui 모듈에 정의
@Preview(name = "Light / Normal Font", group = "theme", showBackground = true)
@Preview(
    name = "Dark / Normal Font",
    group = "theme",
    uiMode = Configuration.UI_MODE_NIGHT_YES,
    showBackground = true
)
@Preview(
    name = "Light / Large Font",
    group = "theme",
    fontScale = 1.3f,
    showBackground = true
)
@Preview(
    name = "Dark / Large Font",
    group = "theme",
    uiMode = Configuration.UI_MODE_NIGHT_YES,
    fontScale = 1.3f,
    showBackground = true
)
annotation class ThemePreviews

// 태블릿 / 폴더블을 추가로 커버하는 디바이스 멀티프리뷰
@Preview(name = "Phone", device = "id:pixel_8", showBackground = true)
@Preview(name = "Tablet", device = "id:pixel_tablet", showBackground = true)
@Preview(
    name = "Foldable (Unfolded)",
    device = "spec:width=673dp,height=841dp,dpi=420,isRound=false",
    showBackground = true
)
annotation class DevicePreviews

// 두 애노테이션을 조합한 완전 멀티프리뷰
// (각 애노테이션이 독립적으로 동작하므로 4+3=7개 프리뷰 생성)
@ThemePreviews
@DevicePreviews
@Composable
fun ProductCardPreview() {
    AppTheme {
        ProductCard(
            title = "Kotlin Coroutines 완전 정복",
            price = "35,000원",
            imageUrl = "",
            onAddToCart = {}
        )
    }
}
```

**사용 방법의 핵심**: `annotation class`에 여러 `@Preview`를 붙이면, 해당 애노테이션 하나만 붙여도 모든 프리뷰가 한꺼번에 생성됩니다. 프로젝트 전체에서 같은 `@ThemePreviews`를 재사용하면 UI 검증 기준이 일관되게 유지됩니다.

**`:core:ui` 모듈 분리 팁**: 프리뷰 애노테이션을 별도 모듈에 두면, `debugImplementation`으로만 의존시켜 릴리즈 빌드에 포함되지 않도록 할 수 있습니다.

```kotlin
// :feature:home 모듈의 build.gradle.kts
dependencies {
    debugImplementation(project(":core:ui-preview"))
}
```

---

## 실제 구현 예제 2: PreviewParameterProvider로 여러 상태 한번에 미리보기

UI 컴포넌트는 데이터 상태에 따라 다르게 렌더링됩니다. 로딩 중, 에러, 빈 목록, 정상 데이터 등 여러 상태를 한 번에 보려면 `PreviewParameterProvider`를 활용합니다.

```kotlin
// 1. 상태 데이터 클래스 정의
data class UserProfileUiState(
    val name: String,
    val bio: String,
    val followerCount: Int,
    val isVerified: Boolean,
    val avatarUrl: String? = null
)

// 2. PreviewParameterProvider 구현
class UserProfilePreviewProvider : PreviewParameterProvider<UserProfileUiState> {
    private val samples = listOf(
        UserProfileUiState(
            name = "김지수",
            bio = "Android 개발자 | Kotlin 애호가",
            followerCount = 1_234,
            isVerified = true
        ),
        UserProfileUiState(
            name = "No Name User",
            bio = "",
            followerCount = 0,
            isVerified = false
        ),
        UserProfileUiState(
            name = "팔로워 1만명 넘은 인플루언서의 엄청나게 긴 이름입니다",
            bio = "바이오도 엄청나게 길게 작성해 보겠습니다. 여러 줄로 넘어가는 경우를 테스트하기 위해 의도적으로 긴 텍스트를 넣습니다. 접근성 테스트에서도 중요한 케이스입니다.",
            followerCount = 12_345_678,
            isVerified = true
        )
    )

    override val values: Sequence<UserProfileUiState>
        get() = samples.asSequence()

    // getDisplayName()으로 프리뷰 패널에서 구분하기 쉽게 이름 지정
    override fun getDisplayName(index: Int): String? {
        return when (index) {
            0 -> "Normal State"
            1 -> "Empty State"
            2 -> "Long Content / Edge Case"
            else -> null
        }
    }
}

// 3. 프리뷰 함수에서 사용
@ThemePreviews
@Composable
fun UserProfilePreview(
    @PreviewParameter(UserProfilePreviewProvider::class) state: UserProfileUiState
) {
    AppTheme {
        UserProfileScreen(state = state, onFollowClick = {})
    }
}
```

위 코드를 작성하면 `@ThemePreviews`(4개) × `UserProfilePreviewProvider`(3개 샘플) = **12개의 프리뷰**가 자동으로 생성됩니다. 한 줄의 추가 코드 없이 테마별·데이터 상태별 조합이 모두 커버됩니다.

`limit` 파라미터로 렌더링할 샘플 수를 제한할 수도 있습니다.

```kotlin
@Preview
@Composable
fun UserProfilePreviewLimited(
    @PreviewParameter(UserProfilePreviewProvider::class, limit = 2) state: UserProfileUiState
) {
    AppTheme { UserProfileScreen(state = state, onFollowClick = {}) }
}
```

---

## LocalInspectionMode로 프리뷰 전용 로직 작성하기

네트워크 이미지, 복잡한 데이터, ViewModel 의존성 등은 프리뷰 환경에서 동작하지 않습니다. `LocalInspectionMode`를 활용하면 프리뷰일 때만 플레이스홀더를 보여주고, 실제 앱에서는 정상 로직을 실행하도록 분기할 수 있습니다.

```kotlin
@Composable
fun RemoteAvatarImage(
    url: String?,
    contentDescription: String?,
    modifier: Modifier = Modifier
) {
    val isInPreview = LocalInspectionMode.current

    if (isInPreview || url == null) {
        // 프리뷰에서는 플레이스홀더 박스를 표시
        Box(
            modifier = modifier
                .size(48.dp)
                .background(
                    color = MaterialTheme.colorScheme.surfaceVariant,
                    shape = CircleShape
                ),
            contentAlignment = Alignment.Center
        ) {
            Icon(
                imageVector = Icons.Default.Person,
                contentDescription = null,
                tint = MaterialTheme.colorScheme.onSurfaceVariant
            )
        }
    } else {
        // 실제 앱에서는 Coil로 네트워크 이미지 로드
        AsyncImage(
            model = url,
            contentDescription = contentDescription,
            modifier = modifier
                .size(48.dp)
                .clip(CircleShape),
            contentScale = ContentScale.Crop
        )
    }
}
```

이 패턴 덕분에 Coil이나 Glide 같은 이미지 로더가 프리뷰 환경에서 초기화 실패를 일으켜도 화면 전체가 깨지는 일이 없어집니다.

---

## ViewModel과 함께하는 프리뷰 전략

`@Preview`는 DI 컨테이너(Hilt 등)를 초기화하지 않으므로, ViewModel을 직접 주입받는 컴포저블을 프리뷰하면 오류가 발생합니다. 가장 좋은 해결책은 **상태 호이스팅(State Hoisting)** 패턴을 철저히 적용하는 것입니다.

```kotlin
// ❌ 프리뷰 불가능 패턴
@Composable
fun HomeScreen(viewModel: HomeViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    HomeContent(uiState = uiState)
}

// ✅ 프리뷰 가능한 패턴 — ViewModel을 최상단에서만 사용
@Composable
fun HomeScreen(viewModel: HomeViewModel = hiltViewModel()) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()
    // ViewModel은 여기서만, 하위 컴포저블은 순수 데이터만 받음
    HomeContent(
        uiState = uiState,
        onRetry = viewModel::retry,
        onItemClick = viewModel::onItemClick
    )
}

// 프리뷰 대상은 HomeContent
@ThemePreviews
@Composable
fun HomeContentPreview() {
    AppTheme {
        HomeContent(
            uiState = HomeUiState.Success(
                items = listOf(
                    Item(id = 1, title = "Kotlin Coroutines"),
                    Item(id = 2, title = "Jetpack Compose"),
                    Item(id = 3, title = "Android Architecture")
                )
            ),
            onRetry = {},
            onItemClick = {}
        )
    }
}
```

이 구조를 지키면 ViewModel 없이도 모든 UI 상태(로딩, 에러, 성공, 빈 화면)를 프리뷰로 검증할 수 있습니다.

---

## 주의사항 및 실전 팁

### 1. 프리뷰 수가 많을수록 IDE가 느려진다
Android Studio는 모든 프리뷰를 렌더링하기 위해 상당한 메모리와 CPU를 사용합니다. `Focus Mode`를 활용하거나, 평소에는 `@ThemePreviews` 하나만, CI에서 스크린샷 테스트로 전체를 커버하는 전략이 효과적입니다.

### 2. PreviewParameter는 프리뷰 전용이다
`@PreviewParameter`로 주입받는 데이터는 오직 `@Preview` 환경에서만 작동합니다. 절대로 실제 앱 로직에서 `PreviewParameterProvider`를 사용해서는 안 됩니다.

### 3. backgroundColor는 Color가 아니라 ARGB Long이다
```kotlin
// ❌ 컴파일 오류
@Preview(backgroundColor = Color.White)

// ✅ 올바른 형식
@Preview(backgroundColor = 0xFFFFFFFF)
```

### 4. Multipreview 조합은 덧셈이지 곱셈이 아니다
`@PreviewLightDark`(2개) + `@PreviewScreenSizes`(5개) = 7개의 프리뷰가 생성됩니다. 2×5=10개를 원한다면 커스텀 애노테이션에서 `@Preview`를 10개 명시해야 합니다.

### 5. 프리뷰 애노테이션은 `debugImplementation`으로만 의존시킨다
`ui-tooling-preview` 라이브러리는 릴리즈 빌드에서도 의존성이 포함되지만, 커스텀 프리뷰 유틸리티 코드는 `debugImplementation`으로 분리하여 릴리즈 APK 크기를 줄이세요.

### 6. `@Composable` 프리뷰 함수에는 `private`을 쓰지 않는다
`private fun`으로 선언된 프리뷰 함수는 Android Studio에서 렌더링되지 않는 경우가 있습니다. 항상 `internal fun` 또는 `fun`으로 선언하세요.

---

Jetpack Compose Preview의 고급 기능을 적극 활용하면, UI 컴포넌트 하나를 작성하는 동시에 수십 가지 환경에서의 동작을 검증할 수 있습니다. `PreviewParameterProvider`로 데이터 상태를, 커스텀 Multipreview 애노테이션으로 테마·기기·폰트 조합을, `LocalInspectionMode`로 외부 의존성 격리를 처리하는 세 가지 도구를 함께 사용하면, 에뮬레이터를 한 번도 켜지 않고도 대부분의 UI 버그를 사전에 잡을 수 있습니다.

---

## 참고 자료
- [Compose Preview 공식 문서 — Android Developers](https://developer.android.com/develop/ui/compose/tooling/previews)
- [androidx.compose.ui.tooling.preview API 레퍼런스](https://developer.android.com/reference/kotlin/androidx/compose/ui/tooling/preview/package-summary)
