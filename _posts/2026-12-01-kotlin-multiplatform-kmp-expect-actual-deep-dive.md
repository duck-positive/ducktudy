---
layout: post
title: "Kotlin Multiplatform(KMP) 심화: expect/actual 메커니즘으로 Android·iOS 비즈니스 로직 100% 공유하기"
date: 2026-12-01
categories: [android, kotlin]
tags: [kotlin, kmp, kotlin-multiplatform, expect-actual, shared-code, ios, android, ktor, coroutines]
---

모바일 앱을 Android와 iOS 두 플랫폼 모두에서 출시해야 하는 팀이라면 한 번쯤 이런 고민을 해봤을 것이다. "같은 비즈니스 로직을 Kotlin으로 짜고, Swift로 다시 짜고, 버그 하나를 고치면 양쪽에 모두 반영해야 하는데 이 비용을 어떻게 줄일 수 있을까?" Kotlin Multiplatform(KMP)은 바로 이 문제에 대한 JetBrains의 현실적인 해답이다.

이 글에서는 KMP의 핵심 메커니즘인 `expect`/`actual` 키워드가 내부적으로 어떻게 동작하는지, 실제 프로젝트에 적용하는 방법, 그리고 실무에서 주의해야 할 함정까지 단계적으로 살펴본다.

---

## KMP란 무엇인가: 한 번 작성해 모든 플랫폼에서 실행

Kotlin Multiplatform은 단일 Kotlin 코드베이스로 Android, iOS, 웹(JS/WASM), 데스크탑(JVM, Native) 등 여러 플랫폼에서 동작하는 라이브러리와 애플리케이션을 만드는 기술이다. React Native나 Flutter처럼 UI까지 하나로 통일하는 것이 아니라, **비즈니스 로직만 공유하고 UI는 각 플랫폼의 네이티브 방식을 그대로 사용**한다는 점에서 철학이 다르다.

전형적인 KMP 프로젝트 구조는 다음과 같다.

```
myapp/
├── shared/                     ← 공유 Kotlin 모듈
│   ├── commonMain/             ← 모든 플랫폼에서 공통으로 쓰이는 코드
│   ├── androidMain/            ← Android 전용 구현
│   └── iosMain/                ← iOS 전용 구현
├── androidApp/                 ← Android UI (Jetpack Compose 등)
└── iosApp/                     ← iOS UI (SwiftUI 등)
```

`shared` 모듈의 `commonMain`에 도메인 모델, Repository 인터페이스, UseCase, 네트워크 클라이언트 등을 정의해두면 Android와 iOS 양쪽에서 그대로 가져다 쓸 수 있다. Android는 Kotlin으로, iOS는 Swift에서 KMP가 자동으로 생성한 Objective-C 프레임워크를 통해 호출한다.

---

## 왜 expect/actual 메커니즘이 필요한가

`commonMain`에서는 플랫폼 종속 API를 직접 사용할 수 없다. `java.util.Date`, `Foundation.Date`, `NSDateFormatter` 같은 클래스들은 각 플랫폼에만 존재하기 때문이다. 예를 들어 현재 시각을 밀리초로 가져오는 단순한 기능조차 플랫폼마다 API가 다르다.

이 문제를 해결하기 위해 KMP는 **expect/actual 메커니즘**을 제공한다.

- **`expect`**: "이런 함수(또는 클래스)가 있어야 한다"는 선언. 공통 코드에서 작성하며 구현부는 없다.
- **`actual`**: expect 선언에 대한 플랫폼별 실제 구현. `androidMain`, `iosMain` 등 각 source set에 작성한다.

Kotlin 컴파일러는 `expect` 선언이 있으면 모든 플랫폼 source set에 반드시 대응하는 `actual` 구현이 존재하는지 확인한다. 하나라도 빠지면 컴파일 오류가 발생한다. 이는 런타임이 아닌 **컴파일 타임에 플랫폼 간 API 불일치를 잡아준다**는 점에서 강력하다.

---

## 실제 구현 예제 1: 플랫폼별 날짜/시간 처리기

현재 타임스탬프를 "2026-12-01 09:30" 형식의 문자열로 반환하는 `DateTimeFormatter`를 구현해보자.

**commonMain/DateTimeFormatter.kt**

```kotlin
// expect 선언: 공통 인터페이스 정의, 구현부 없음
expect class DateTimeFormatter() {
    fun formatNow(): String
    fun formatMillis(millis: Long): String
}

// 공통 비즈니스 로직에서 사용하는 방식
class EventLogger(private val formatter: DateTimeFormatter) {
    private val logs = mutableListOf<String>()

    fun log(message: String) {
        val timestamp = formatter.formatNow()
        logs.add("[$timestamp] $message")
    }

    fun getLogs(): List<String> = logs.toList()
}
```

**androidMain/DateTimeFormatter.android.kt**

```kotlin
import java.text.SimpleDateFormat
import java.util.Date
import java.util.Locale

// Android: java.text.SimpleDateFormat 사용
actual class DateTimeFormatter actual constructor() {
    private val sdf = SimpleDateFormat("yyyy-MM-dd HH:mm", Locale.getDefault())

    actual fun formatNow(): String = sdf.format(Date())

    actual fun formatMillis(millis: Long): String = sdf.format(Date(millis))
}
```

**iosMain/DateTimeFormatter.ios.kt**

```kotlin
import platform.Foundation.NSDate
import platform.Foundation.NSDateFormatter
import platform.Foundation.NSLocale
import platform.Foundation.currentLocale

// iOS: Foundation의 NSDateFormatter 사용
actual class DateTimeFormatter actual constructor() {
    private val formatter = NSDateFormatter().apply {
        dateFormat = "yyyy-MM-dd HH:mm"
        locale = NSLocale.currentLocale
    }

    actual fun formatNow(): String = formatter.stringFromDate(NSDate())

    actual fun formatMillis(millis: Long): String {
        val date = NSDate.dateWithTimeIntervalSince1970(millis / 1000.0)
        return formatter.stringFromDate(date)
    }
}
```

`commonMain`의 `EventLogger`는 `DateTimeFormatter`를 사용하지만, 그것이 Android의 `SimpleDateFormat`인지 iOS의 `NSDateFormatter`인지 전혀 알 필요가 없다. 플랫폼 추상화가 완벽하게 이루어진다.

---

## 실제 구현 예제 2: Ktor + 공통 Repository로 네트워크 계층 공유

KMP에서 가장 큰 가치를 발휘하는 영역은 네트워크 통신이다. Ktor는 KMP를 완전히 지원하는 HTTP 클라이언트 라이브러리로, `commonMain`에서 그대로 사용할 수 있다.

**shared/build.gradle.kts 설정**

```kotlin
kotlin {
    androidTarget {
        compilations.all {
            kotlinOptions { jvmTarget = "17" }
        }
    }
    iosX64()
    iosArm64()
    iosSimulatorArm64()

    sourceSets {
        commonMain.dependencies {
            implementation("io.ktor:ktor-client-core:2.3.12")
            implementation("io.ktor:ktor-client-content-negotiation:2.3.12")
            implementation("io.ktor:ktor-serialization-kotlinx-json:2.3.12")
            implementation("org.jetbrains.kotlinx:kotlinx-coroutines-core:1.9.0")
            implementation("org.jetbrains.kotlinx:kotlinx-serialization-json:1.7.3")
        }
        androidMain.dependencies {
            implementation("io.ktor:ktor-client-okhttp:2.3.12")
        }
        iosMain.dependencies {
            implementation("io.ktor:ktor-client-darwin:2.3.12")
        }
    }
}
```

Ktor 엔진은 플랫폼마다 다르지만(`OkHttp` vs `Darwin`), 클라이언트 코드는 `commonMain`에서 단일하게 관리한다.

**commonMain/data/UserRepository.kt**

```kotlin
import io.ktor.client.HttpClient
import io.ktor.client.call.body
import io.ktor.client.plugins.contentnegotiation.ContentNegotiation
import io.ktor.client.request.get
import io.ktor.serialization.kotlinx.json.json
import kotlinx.serialization.Serializable
import kotlinx.serialization.json.Json

@Serializable
data class User(
    val id: Int,
    val name: String,
    val email: String
)

class UserRepository {
    // Ktor 클라이언트: commonMain에서 선언, 엔진은 플랫폼별 DI로 주입
    private val client = HttpClient {
        install(ContentNegotiation) {
            json(Json { ignoreUnknownKeys = true })
        }
    }

    suspend fun fetchUser(id: Int): Result<User> = runCatching {
        client.get("https://jsonplaceholder.typicode.com/users/$id").body()
    }

    suspend fun fetchAllUsers(): Result<List<User>> = runCatching {
        client.get("https://jsonplaceholder.typicode.com/users").body()
    }
}

// UseCase도 공통 코드에서 정의
class GetUserUseCase(private val repository: UserRepository) {
    suspend operator fun invoke(id: Int): Result<User> = repository.fetchUser(id)
}
```

**Android ViewModel에서 사용 (androidApp)**

```kotlin
import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.launch

class UserViewModel(
    private val getUserUseCase: GetUserUseCase
) : ViewModel() {

    private val _uiState = MutableStateFlow<UserUiState>(UserUiState.Loading)
    val uiState: StateFlow<UserUiState> = _uiState

    fun loadUser(id: Int) {
        viewModelScope.launch {
            _uiState.value = UserUiState.Loading
            getUserUseCase(id)
                .onSuccess { user ->
                    _uiState.value = UserUiState.Success(user)
                }
                .onFailure { error ->
                    _uiState.value = UserUiState.Error(error.message ?: "Unknown error")
                }
        }
    }
}

sealed class UserUiState {
    data object Loading : UserUiState()
    data class Success(val user: User) : UserUiState()
    data class Error(val message: String) : UserUiState()
}
```

`UserRepository`, `GetUserUseCase`, `User` 데이터 클래스는 모두 `commonMain`에 한 번만 작성했지만, Android ViewModel과 iOS ViewModel 양쪽에서 그대로 사용할 수 있다. 비즈니스 로직 버그를 수정하면 두 플랫폼에 동시에 반영된다.

---

## expect/actual의 고급 패턴: 인터페이스 위임

클래스 대신 인터페이스 + `expect` `fun` 조합으로 더 유연하게 설계할 수도 있다.

```kotlin
// commonMain
expect fun createPlatformLogger(tag: String): Logger

interface Logger {
    fun debug(message: String)
    fun error(message: String, throwable: Throwable? = null)
}

// androidMain
actual fun createPlatformLogger(tag: String): Logger = object : Logger {
    override fun debug(message: String) = android.util.Log.d(tag, message)
    override fun error(message: String, throwable: Throwable?) =
        android.util.Log.e(tag, message, throwable)
}

// iosMain
actual fun createPlatformLogger(tag: String): Logger = object : Logger {
    override fun debug(message: String) = println("[$tag] DEBUG: $message")
    override fun error(message: String, throwable: Throwable?) =
        println("[$tag] ERROR: $message${throwable?.let { " - $it" } ?: ""}")
}
```

---

## 주의사항과 실무 팁

### 1. iOS에서 Coroutines 사용 시 `Dispatchers.Main` 주의
iOS에서 Kotlin Coroutines를 사용할 때는 반드시 `kotlinx-coroutines-core`의 버전이 `1.7.0` 이상이어야 한다. 그 이전 버전에서는 iOS에서 `Dispatchers.Main`을 사용하면 런타임 예외가 발생한다. 또한 iOS에서 Swift로 suspend 함수를 호출하려면 별도의 래퍼 패턴이 필요하다(`Coroutines 1.8+`부터는 Swift async/await 직접 연동이 개선됨).

### 2. expect 클래스는 open이어야 한다
`actual` 클래스가 플랫폼 클래스를 상속해야 하는 경우가 있다. 이때 `expect` 선언에 `open` 키워드를 붙여야 한다. KMP 1.9+부터는 `expect` 클래스에 비추상 멤버를 가질 수 있어서 더 유연해졌다.

### 3. 직렬화는 `kotlinx.serialization` 사용
`Gson`, `Moshi`, `Jackson`은 Kotlin/Native를 지원하지 않는다. KMP에서 JSON 직렬화는 반드시 `kotlinx.serialization`을 사용해야 한다. `@Serializable` 어노테이션과 함께 사용하면 모든 플랫폼에서 동작한다.

### 4. 테스트는 commonTest에 집중
비즈니스 로직이 `commonMain`에 있으므로 테스트도 `commonTest`에 작성할 수 있다. `kotlin.test` 라이브러리는 KMP를 지원하므로 한 번 작성한 단위 테스트가 모든 플랫폼에서 실행된다. 이는 KMP의 가장 큰 장점 중 하나다.

```kotlin
// commonTest
import kotlin.test.Test
import kotlin.test.assertEquals

class UserRepositoryTest {
    @Test
    fun `User 데이터 클래스 동등성 검사`() {
        val user1 = User(1, "홍길동", "hong@example.com")
        val user2 = User(1, "홍길동", "hong@example.com")
        assertEquals(user1, user2)
    }
}
```

### 5. Gradle 설정은 `libs.versions.toml`로 통합 관리
KMP 프로젝트는 `shared`, `androidApp`, `iosApp` 등 여러 모듈이 버전 의존성을 공유한다. Version Catalog(`libs.versions.toml`)를 도입해 Kotlin, Coroutines, Ktor 버전을 한 곳에서 관리하면 버전 충돌과 업그레이드 비용을 크게 줄일 수 있다.

---

## 마무리

Kotlin Multiplatform은 "한 번 작성해 모든 곳에서 실행"이라는 오래된 꿈을 UI 레이어를 포기하지 않으면서도 비즈니스 로직에서 현실적으로 달성한다. `expect`/`actual` 메커니즘은 그 핵심으로, 공통 코드가 플랫폼별 API에 의존하지 않으면서도 컴파일 타임 안전성을 확보할 수 있게 해준다.

처음에는 프로젝트 설정이 복잡하게 느껴지지만, 한번 구조를 잡아두면 Android·iOS 팀이 비즈니스 로직 수정을 한 번만 하고도 양쪽 플랫폼에 동시 반영할 수 있어 장기적으로 유지보수 비용이 크게 줄어든다. 특히 도메인 모델, Repository, UseCase, 직렬화 모델, 네트워크 클라이언트처럼 플랫폼 종속성이 낮은 레이어부터 KMP를 적용해 보는 것을 권장한다.

---

## 참고 자료
- [Kotlin Multiplatform 공식 소개 — kotlinlang.org](https://kotlinlang.org/docs/multiplatform-intro.html)
- [Expected and actual declarations — kotlinlang.org](https://kotlinlang.org/docs/multiplatform-expect-actual.html)
- [Sharing code on platforms — kotlinlang.org](https://kotlinlang.org/docs/multiplatform-share-on-platforms.html)
- [Ktor — Kotlin 비동기 HTTP 클라이언트/서버](https://ktor.io/docs/client-create-multiplatform-application.html)
