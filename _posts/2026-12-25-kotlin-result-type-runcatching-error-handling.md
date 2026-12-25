---
layout: post
title: "Kotlin Result 타입 심화: runCatching·fold·map으로 예외 없는 오류 처리 아키텍처 완전 정복"
date: 2026-12-25
categories: [android, flutter]
tags: [kotlin, result, runcatching, error-handling, coroutines, android, architecture]
---

## 개요

Android 앱을 개발하다 보면 네트워크 호출, 데이터베이스 읽기, 파일 파싱 등 실패 가능성이 있는 작업을 수도 없이 마주칩니다. 전통적으로는 `try-catch`로 예외를 처리했지만, 이 방식은 오류 흐름이 타입 시스템 밖으로 빠져나가 컴파일러가 처리 여부를 강제하지 못한다는 치명적인 단점이 있습니다. Kotlin 1.3부터 표준 라이브러리에 포함된 `Result<T>` 클래스는 이 문제를 타입 안전하게 해결합니다.

---

## Result<T>란 무엇인가?

`kotlin.Result<T>`는 **성공(success)** 또는 **실패(failure)** 두 가지 상태를 하나의 타입으로 표현하는 값 클래스(value class)입니다.

```kotlin
// 내부적으로 이런 의미를 가집니다 (실제는 @JvmInline value class)
sealed class Result<out T> {
    data class Success<T>(val value: T) : Result<T>()
    data class Failure(val exception: Throwable) : Result<Nothing>()
}
```

실제 표준 라이브러리 선언은 다음과 같습니다:

```kotlin
@JvmInline
value class Result<out T> @PublishedApi internal constructor(
    @PublishedApi internal val value: Any?
) : Serializable
```

### 생성 방법

```kotlin
val success = Result.success(42)
val failure = Result.failure<Int>(IllegalArgumentException("잘못된 입력"))
```

---

## 왜 try-catch 대신 Result를 써야 하는가?

### 문제: 예외는 타입 시스템 밖에 존재한다

```kotlin
// 반환 타입만 보면 절대 실패하지 않는 것처럼 보임
suspend fun fetchUser(id: String): User {
    return api.getUser(id) // 내부에서 IOException을 던질 수 있지만 외부에서는 모름
}

// 호출부에서 try-catch를 빠뜨려도 컴파일러가 경고하지 않음
val user = fetchUser("123") // 오류 가능성이 완전히 숨겨짐
```

### 해결: Result로 실패 가능성을 타입에 명시

```kotlin
suspend fun fetchUser(id: String): Result<User> {
    return runCatching { api.getUser(id) }
}

// 이제 호출부에서 Result를 처리하지 않으면 명시적으로 보임
val result = fetchUser("123")
// result.getOrNull() 등으로 처리해야 함
```

---

## runCatching: Result의 핵심 진입점

`runCatching`은 블록 내부의 코드를 실행하고, 성공하면 `Result.success(value)`를, 예외가 발생하면 `Result.failure(exception)`을 반환하는 인라인 함수입니다.

```kotlin
// 최상위 함수 형태
val result: Result<Int> = runCatching {
    "42".toInt()
}

// 수신자 확장 함수 형태 (receiver form)
val result2: Result<Int> = "abc".runCatching {
    toInt() // 'this'가 "abc"
}
```

### 주의: CancellationException은 반드시 다시 던져야 한다

코루틴 환경에서 `runCatching` 사용 시 `CancellationException`을 삼키면 코루틴 취소가 무력화됩니다.

```kotlin
// 위험한 코드 — CancellationException도 Result.failure로 감쌈
suspend fun riskyFetch(): Result<Data> = runCatching {
    delay(1000) // 취소될 수 있음
    fetchData()
}

// 안전한 코드 — CancellationException은 반드시 rethrow
suspend fun safeFetch(): Result<Data> = runCatching {
    fetchData()
}.onFailure { e ->
    if (e is CancellationException) throw e
}
```

---

## Result API 완전 활용 가이드

### 1. 값 추출

```kotlin
val result: Result<String> = runCatching { readFile("config.json") }

val value1 = result.getOrNull()           // 실패 시 null 반환
val value2 = result.getOrDefault("{}") // 실패 시 기본값 반환
val value3 = result.getOrElse { e -> handleError(e) } // 실패 시 람다 실행
val value4 = result.getOrThrow()          // 실패 시 예외 다시 던짐
```

### 2. 변환 — map / mapCatching

```kotlin
val jsonResult: Result<String> = runCatching { readFile("data.json") }

// 성공값을 변환. 변환 중 예외가 나면 그대로 propagate
val parsedResult: Result<Config> = jsonResult.map { json ->
    Json.decodeFromString<Config>(json) // 여기서 예외 발생 시 앱 크래시!
}

// 변환 중 예외도 Result.failure로 감쌈 — 더 안전
val safeParsedResult: Result<Config> = jsonResult.mapCatching { json ->
    Json.decodeFromString<Config>(json)
}
```

### 3. 복구 — recover / recoverCatching

```kotlin
val result: Result<Config> = loadRemoteConfig()
    .recoverCatching { exception ->
        // 원격 로드 실패 시 로컬 캐시에서 복구 시도
        log("원격 로드 실패: ${exception.message}, 캐시 사용")
        loadLocalCache()
    }
```

### 4. 소비 — onSuccess / onFailure

```kotlin
fetchUserProfile(userId)
    .onSuccess { profile ->
        _uiState.value = UiState.Success(profile)
    }
    .onFailure { exception ->
        _uiState.value = UiState.Error(exception.message ?: "알 수 없는 오류")
    }
```

### 5. fold — 두 가지 경우를 하나의 값으로

```kotlin
val message: String = fetchUserProfile(userId).fold(
    onSuccess = { profile -> "환영합니다, ${profile.name}님!" },
    onFailure = { e -> "오류: ${e.localizedMessage}" }
)
showToast(message)
```

---

## 실전 예제 1: Repository 계층에서의 Result 패턴

```kotlin
// 도메인 모델
data class Article(val id: String, val title: String, val content: String)

// Repository 인터페이스
interface ArticleRepository {
    suspend fun getArticle(id: String): Result<Article>
    suspend fun saveArticle(article: Article): Result<Unit>
}

// 구현체
class ArticleRepositoryImpl(
    private val remoteApi: ArticleApi,
    private val localDao: ArticleDao,
    private val dispatcher: CoroutineDispatcher = Dispatchers.IO
) : ArticleRepository {

    override suspend fun getArticle(id: String): Result<Article> =
        withContext(dispatcher) {
            runCatching {
                // 먼저 원격에서 시도
                remoteApi.fetchArticle(id).also { article ->
                    localDao.insert(article.toEntity()) // 로컬에 캐싱
                }
            }.recoverCatching { remoteException ->
                // 원격 실패 시 로컬 캐시 시도
                localDao.findById(id)?.toDomain()
                    ?: throw NoSuchElementException("Article $id not found", remoteException)
            }
        }

    override suspend fun saveArticle(article: Article): Result<Unit> =
        withContext(dispatcher) {
            runCatching {
                remoteApi.postArticle(article.toRequest())
                localDao.insert(article.toEntity())
            }.onFailure { e ->
                if (e is CancellationException) throw e
            }
        }
}
```

---

## 실전 예제 2: ViewModel에서의 Result 처리

```kotlin
sealed interface ArticleUiState {
    data object Loading : ArticleUiState
    data class Success(val article: Article) : ArticleUiState
    data class Error(val message: String, val retryAction: () -> Unit) : ArticleUiState
}

class ArticleViewModel(
    private val repository: ArticleRepository,
    savedStateHandle: SavedStateHandle
) : ViewModel() {

    private val articleId: String = checkNotNull(savedStateHandle["articleId"])

    private val _uiState = MutableStateFlow<ArticleUiState>(ArticleUiState.Loading)
    val uiState: StateFlow<ArticleUiState> = _uiState.asStateFlow()

    init {
        loadArticle()
    }

    fun loadArticle() {
        _uiState.value = ArticleUiState.Loading
        viewModelScope.launch {
            repository.getArticle(articleId)
                .map { article ->
                    ArticleUiState.Success(article)
                }
                .getOrElse { exception ->
                    ArticleUiState.Error(
                        message = exception.message ?: "불러오기 실패",
                        retryAction = ::loadArticle
                    )
                }
                .let { _uiState.value = it }
        }
    }

    fun saveArticle(article: Article) {
        viewModelScope.launch {
            repository.saveArticle(article).fold(
                onSuccess = { showMessage("저장 완료") },
                onFailure = { e -> showMessage("저장 실패: ${e.message}") }
            )
        }
    }

    private fun showMessage(msg: String) { /* 토스트/스낵바 처리 */ }
}
```

---

## 여러 Result를 순서대로 체이닝하기

```kotlin
suspend fun loginAndFetchProfile(email: String, password: String): Result<UserProfile> =
    runCatching { authApi.login(email, password) }           // Step 1: 로그인
        .mapCatching { token -> authApi.getMe(token) }       // Step 2: 내 정보 조회
        .mapCatching { user -> profileApi.getProfile(user.id) } // Step 3: 프로필 조회
        .onFailure { e ->
            if (e is CancellationException) throw e
            analytics.logError("loginAndFetchProfile", e)
        }
```

첫 번째 단계에서 실패하면 이후 `mapCatching`은 실행되지 않고 실패를 전파합니다. 명시적인 중첩 `try-catch` 없이 선형적인 흐름으로 여러 단계의 오류를 처리할 수 있습니다.

---

## 주의사항 및 팁

### 1. Result를 직접 반환 타입으로 사용할 수 없었던 제한

Kotlin 초기에는 `fun foo(): Result<T>`처럼 직접 반환할 수 없었으나, **Kotlin 1.5부터** 이 제한이 해제되어 자유롭게 사용할 수 있습니다.

### 2. map vs mapCatching 선택 기준

변환 함수가 순수 함수(예외 없음)라면 `map`, 외부 호출이나 파싱처럼 예외 가능성이 있으면 반드시 `mapCatching`을 사용하세요.

### 3. 도메인 오류에는 sealed class 조합 추천

네트워크 오류와 비즈니스 로직 오류를 구분하고 싶다면 도메인 전용 에러 타입과 조합하세요:

```kotlin
sealed class AppError : Exception() {
    data class Network(val code: Int) : AppError()
    data class NotFound(val id: String) : AppError()
    data class Unauthorized(val reason: String) : AppError()
}

suspend fun fetchUser(id: String): Result<User> = runCatching {
    when (val response = api.getUser(id)) {
        401 -> throw AppError.Unauthorized("토큰 만료")
        404 -> throw AppError.NotFound(id)
        else -> response.body
    }
}

// 호출부에서 when으로 완전한 분기 처리
result.onFailure { e ->
    when (e) {
        is AppError.Unauthorized -> navigateToLogin()
        is AppError.NotFound -> showNotFoundMessage()
        is AppError.Network -> showRetryDialog(e.code)
        else -> showGenericError()
    }
}
```

### 4. Unit 테스트 작성이 쉬워진다

```kotlin
@Test
fun `fetchUser returns failure when api throws`() = runTest {
    val fakeApi = FakeApi { throw IOException("network error") }
    val repository = ArticleRepositoryImpl(fakeApi, fakeDao)

    val result = repository.getArticle("123")

    assertTrue(result.isFailure)
    assertIs<IOException>(result.exceptionOrNull())
}
```

---

## 결론

`kotlin.Result`와 `runCatching`은 복잡한 의존성 없이 표준 라이브러리만으로 타입 안전한 오류 처리를 가능하게 합니다. Repository → UseCase → ViewModel 계층을 따라 `Result`를 일관되게 사용하면 `try-catch`가 흩어지지 않고, 오류 처리 누락을 컴파일러 레벨에서 방지하며, 단위 테스트 작성도 직관적으로 만들 수 있습니다. `fold`와 `mapCatching` 조합을 익혀 두면 복잡한 멀티스텝 비동기 흐름도 선형 체인 하나로 명쾌하게 표현할 수 있습니다.

## 참고 자료

- [Kotlin Result 클래스 공식 문서](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/-result/)
- [Kotlin runCatching 공식 문서](https://kotlinlang.org/api/core/kotlin-stdlib/kotlin/run-catching.html)
- [Android Kotlin 코루틴 모범 사례](https://developer.android.com/kotlin/coroutines/coroutines-best-practices)
- [Kotlin 코루틴 예외 처리 가이드](https://kotlinlang.org/docs/exception-handling.html)
