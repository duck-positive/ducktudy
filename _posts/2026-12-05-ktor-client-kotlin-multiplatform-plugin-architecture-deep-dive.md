---
layout: post
title: "Ktor Client 완전 가이드: Kotlin 멀티플랫폼 HTTP 클라이언트 플러그인 아키텍처와 고급 패턴"
date: 2026-12-05
categories: [android, flutter]
tags: [kotlin, ktor, multiplatform, kmp, http-client, coroutines, plugin]
---

현대 모바일 개발에서 Kotlin Multiplatform(KMP)은 Android와 iOS 사이의 비즈니스 로직을 공유하는 표준 방법으로 자리 잡았습니다. 그런데 공통 모듈에서 네트워크 통신을 구현할 때 OkHttp나 Retrofit을 그대로 쓸 수 없다는 문제에 금방 부딪힙니다. 이 글에서는 KMP 환경을 위해 설계된 **Ktor Client**의 아키텍처와 실전 패턴을 깊이 있게 탐구합니다.

## Ktor Client란 무엇인가

Ktor는 JetBrains가 개발한 비동기 Kotlin 프레임워크입니다. 서버와 클라이언트 모두를 지원하며, 그 중 `ktor-client-core`는 HTTP 요청/응답을 처리하는 멀티플랫폼 클라이언트 라이브러리입니다.

Ktor Client의 가장 중요한 특징은 **플러그인(Plugin) 아키텍처**입니다. 인증, 로깅, JSON 직렬화, 재시도 로직 등의 기능이 모두 독립적인 플러그인으로 분리되어, 필요한 것만 `install` 블록에 등록하는 방식으로 동작합니다. 이는 OkHttp의 인터셉터 체인과 개념적으로 유사하지만, Kotlin 코루틴 기반으로 모든 연산이 완전히 비동기적으로 처리됩니다.

Ktor Client가 지원하는 플랫폼과 엔진은 다음과 같습니다:

| 플랫폼 | 권장 엔진 |
|---|---|
| Android/JVM | `OkHttp`, `CIO` |
| iOS (Kotlin/Native) | `Darwin` |
| 공통(commonMain) | `CIO` |
| 브라우저(JS/WASM) | `Js` |

## 왜 Ktor Client인가?

KMP 프로젝트의 `commonMain`에서 OkHttp를 사용하면 `expect/actual` 패턴으로 플랫폼별 구현을 작성해야 하고, iOS 쪽은 URLSession으로 별도 구현해야 합니다. 이는 코드 중복을 만들고, 두 플랫폼의 동작 차이로 인해 버그가 발생하기 쉽습니다.

Ktor Client는 처음부터 **공통 모듈에서 단일 API로 모든 플랫폼을 지원**하도록 설계되었습니다:

```kotlin
// commonMain에서 플랫폼 구분 없이 동일하게 사용
val httpClient = HttpClient {
    install(ContentNegotiation) { json() }
}

suspend fun fetchPosts(): List<Post> = httpClient.get("/posts").body()
```

이 코드 한 줄이 Android에서는 OkHttp(또는 CIO) 위에서, iOS에서는 NSURLSession 위에서 투명하게 실행됩니다. 네트워크 계층을 한 번만 작성하면서도 각 플랫폼의 네이티브 성능을 그대로 활용할 수 있습니다.

## 프로젝트 설정: libs.versions.toml 완전 구성

멀티모듈 KMP 프로젝트에서 Version Catalog를 사용하면 의존성 관리가 간결해집니다:

```toml
# gradle/libs.versions.toml
[versions]
ktor = "3.1.0"
kotlinx-serialization = "1.7.3"

[libraries]
ktor-client-core = { module = "io.ktor:ktor-client-core", version.ref = "ktor" }
ktor-client-cio = { module = "io.ktor:ktor-client-cio", version.ref = "ktor" }
ktor-client-okhttp = { module = "io.ktor:ktor-client-okhttp", version.ref = "ktor" }
ktor-client-darwin = { module = "io.ktor:ktor-client-darwin", version.ref = "ktor" }
ktor-client-content-negotiation = { module = "io.ktor:ktor-client-content-negotiation", version.ref = "ktor" }
ktor-client-auth = { module = "io.ktor:ktor-client-auth", version.ref = "ktor" }
ktor-client-logging = { module = "io.ktor:ktor-client-logging", version.ref = "ktor" }
ktor-client-mock = { module = "io.ktor:ktor-client-mock", version.ref = "ktor" }
ktor-serialization-json = { module = "io.ktor:ktor-serialization-kotlinx-json", version.ref = "ktor" }
```

```kotlin
// shared/build.gradle.kts
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation(libs.ktor.client.core)
            implementation(libs.ktor.client.content.negotiation)
            implementation(libs.ktor.client.auth)
            implementation(libs.ktor.client.logging)
            implementation(libs.ktor.serialization.json)
        }
        androidMain.dependencies {
            implementation(libs.ktor.client.okhttp)
        }
        iosMain.dependencies {
            implementation(libs.ktor.client.darwin)
        }
        commonTest.dependencies {
            implementation(libs.ktor.client.mock)
        }
    }
}
```

## 코드 예제 1: 프로덕션 HttpClient 구성과 타입 안전한 API 계층

실제 앱에서 사용할 수 있는 완전한 HttpClient 설정 예제입니다. `HttpClient`는 무거운 객체이므로 싱글톤으로 관리해야 합니다.

```kotlin
// commonMain/network/HttpClientFactory.kt

import io.ktor.client.*
import io.ktor.client.plugins.*
import io.ktor.client.plugins.auth.*
import io.ktor.client.plugins.auth.providers.*
import io.ktor.client.plugins.contentnegotiation.*
import io.ktor.client.plugins.logging.*
import io.ktor.client.request.*
import io.ktor.http.*
import io.ktor.serialization.kotlinx.json.*
import kotlinx.serialization.json.Json

fun createHttpClient(
    tokenStorage: TokenStorage,
    baseUrl: String,
): HttpClient = HttpClient {

    // 1. JSON 직렬화: 알 수 없는 키를 무시해 API 버전 변화에 유연하게 대응
    install(ContentNegotiation) {
        json(Json {
            ignoreUnknownKeys = true
            isLenient = true
            coerceInputValues = true
        })
    }

    // 2. 로깅: 개발 빌드에서만 상세 로그 출력
    install(Logging) {
        logger = Logger.DEFAULT
        level = LogLevel.BODY
        sanitizeHeader { header -> header == HttpHeaders.Authorization }
    }

    // 3. Bearer 토큰 인증 + 자동 갱신
    install(Auth) {
        bearer {
            loadTokens {
                BearerTokens(
                    accessToken = tokenStorage.getAccessToken() ?: "",
                    refreshToken = tokenStorage.getRefreshToken() ?: ""
                )
            }
            refreshTokens {
                val refreshResponse: TokenResponse = client.post("/auth/refresh") {
                    markAsRefreshTokenRequest()
                    setBody(RefreshRequest(oldTokens?.refreshToken ?: ""))
                }.body()
                tokenStorage.save(
                    accessToken = refreshResponse.accessToken,
                    refreshToken = refreshResponse.refreshToken
                )
                BearerTokens(
                    accessToken = refreshResponse.accessToken,
                    refreshToken = refreshResponse.refreshToken
                )
            }
            sendWithoutRequest { request ->
                request.url.host == "api.example.com"
            }
        }
    }

    // 4. 모든 요청에 공통 헤더와 baseUrl 적용
    defaultRequest {
        url(baseUrl)
        header("X-App-Version", BuildConfig.VERSION_NAME)
        contentType(ContentType.Application.Json)
        accept(ContentType.Application.Json)
    }

    // 5. 타임아웃 설정
    install(HttpTimeout) {
        requestTimeoutMillis = 30_000
        connectTimeoutMillis = 10_000
        socketTimeoutMillis = 30_000
    }

    // 6. HTTP 에러를 예외로 변환 (4xx, 5xx)
    expectSuccess = true
}

// 타입 안전한 API 계층
class UserApi(private val client: HttpClient) {

    suspend fun getUser(id: Long): User =
        client.get("/users/$id").body()

    suspend fun updateUser(id: Long, request: UpdateUserRequest): User =
        client.put("/users/$id") {
            setBody(request)
        }.body()

    suspend fun searchUsers(query: String, page: Int = 1): Page<User> =
        client.get("/users/search") {
            parameter("q", query)
            parameter("page", page)
            parameter("size", 20)
        }.body()
}
```

이 구성에서 `Auth` 플러그인의 `refreshTokens` 블록은 401 응답이 반환될 때 자동으로 호출됩니다. `markAsRefreshTokenRequest()`는 갱신 요청 자체가 무한 루프로 빠지는 것을 방지하는 중요한 호출입니다.

## 코드 예제 2: 커스텀 플러그인으로 요청 재시도와 오류 처리 구현

Ktor Client의 가장 강력한 기능 중 하나는 **커스텀 플러그인**을 직접 작성할 수 있다는 것입니다. `createClientPlugin` DSL을 사용하면 요청/응답 파이프라인에 직접 훅을 걸 수 있습니다.

```kotlin
// commonMain/network/plugins/RetryWithBackoffPlugin.kt

import io.ktor.client.plugins.api.*
import io.ktor.client.request.*
import io.ktor.client.statement.*
import io.ktor.http.*
import kotlinx.coroutines.delay
import kotlin.math.min
import kotlin.math.pow

class RetryConfig {
    var maxRetries: Int = 3
    var initialDelayMs: Long = 500L
    var maxDelayMs: Long = 10_000L
    var backoffFactor: Double = 2.0
    var retryOn: (HttpStatusCode) -> Boolean = { status ->
        status == HttpStatusCode.ServiceUnavailable ||
        status == HttpStatusCode.GatewayTimeout ||
        status.value == 429  // Too Many Requests
    }
}

val RetryWithBackoffPlugin = createClientPlugin(
    name = "RetryWithBackoff",
    createConfiguration = ::RetryConfig
) {
    val config = pluginConfig

    on(Send) { originalRequest ->
        var currentDelay = config.initialDelayMs
        var attempt = 0

        var lastCall: HttpClientCall = proceed(originalRequest)

        while (attempt < config.maxRetries && config.retryOn(lastCall.response.status)) {
            attempt++
            delay(currentDelay)
            currentDelay = min(
                (currentDelay * config.backoffFactor).toLong(),
                config.maxDelayMs
            )

            // 요청을 재생성 (body가 소비되었을 수 있으므로)
            val retryRequest = HttpRequestBuilder().apply {
                takeFrom(originalRequest)
            }
            lastCall = proceed(retryRequest)
        }

        lastCall
    }
}

// 사용 예시
val client = HttpClient {
    install(RetryWithBackoffPlugin) {
        maxRetries = 3
        initialDelayMs = 1_000L
        backoffFactor = 1.5
        retryOn = { status ->
            status.value in setOf(429, 503, 504)
        }
    }
}
```

`Send` 훅은 요청이 엔진으로 전달되는 시점을 가로채므로, 재시도 시 새 `HttpRequestBuilder`를 생성해 body를 재사용할 수 있습니다. `ResponseReceived` 훅을 사용하면 성공적인 응답 수신 후 처리 로직을 추가할 수 있습니다.

## MockEngine을 활용한 테스트 전략

Ktor Client의 `MockEngine`은 실제 HTTP 연결 없이 클라이언트 로직을 단위 테스트할 수 있게 해줍니다:

```kotlin
// commonTest/network/UserApiTest.kt

import io.ktor.client.engine.mock.*
import io.ktor.http.*
import io.ktor.utils.io.*
import kotlinx.coroutines.test.runTest
import kotlin.test.Test
import kotlin.test.assertEquals

class UserApiTest {

    @Test
    fun `getUser 성공 시 올바른 User 객체 반환`() = runTest {
        val mockEngine = MockEngine { request ->
            assertEquals("/users/42", request.url.encodedPath)
            respond(
                content = ByteReadChannel("""{"id":42,"name":"홍길동","email":"hong@example.com"}"""),
                status = HttpStatusCode.OK,
                headers = headersOf(HttpHeaders.ContentType, "application/json")
            )
        }

        val client = HttpClient(mockEngine) {
            install(ContentNegotiation) {
                json(Json { ignoreUnknownKeys = true })
            }
        }

        val api = UserApi(client)
        val user = api.getUser(42L)

        assertEquals(42L, user.id)
        assertEquals("홍길동", user.name)
    }

    @Test
    fun `401 응답 시 재시도 로직이 토큰 갱신 엔드포인트 호출`() = runTest {
        var requestCount = 0
        val mockEngine = MockEngine { request ->
            requestCount++
            when {
                requestCount == 1 -> respond("", HttpStatusCode.Unauthorized)
                request.url.encodedPath == "/auth/refresh" -> respond(
                    content = """{"accessToken":"new_token","refreshToken":"new_refresh"}""",
                    status = HttpStatusCode.OK,
                    headers = headersOf(HttpHeaders.ContentType, "application/json")
                )
                else -> respond(
                    content = """{"id":1,"name":"테스트"}""",
                    status = HttpStatusCode.OK,
                    headers = headersOf(HttpHeaders.ContentType, "application/json")
                )
            }
        }
        // ... 나머지 토큰 갱신 플로우 검증
    }
}
```

## 주의사항과 실전 팁

**1. HttpClient는 반드시 싱글톤으로 관리하세요**
`HttpClient`는 엔진 스레드 풀, 커넥션 풀, 플러그인 상태를 모두 보유합니다. 매 요청마다 생성하면 커넥션 리크와 메모리 낭비가 발생합니다. DI 프레임워크(Koin, Hilt)에서 `single { createHttpClient(...) }`로 등록하세요.

**2. iOS에서 Darwin 엔진의 메인 스레드 주의**
Darwin 엔진은 내부적으로 `NSURLSession`을 사용하며, 완료 콜백이 메인 스레드에서 호출될 수 있습니다. `Dispatchers.IO` 대신 `Dispatchers.Default`를 사용하고, UI 업데이트는 `withContext(Dispatchers.Main)`으로 명시적으로 전환하세요.

**3. `expectSuccess = true`와 커스텀 에러 처리**
`expectSuccess = true`를 설정하면 4xx/5xx 응답이 `ResponseException`으로 자동 변환됩니다. API별 에러 응답 본문을 파싱하려면 `HttpResponseValidator`를 사용하세요:

```kotlin
HttpResponseValidator {
    handleResponseExceptionWithRequest { exception, request ->
        val response = (exception as? ResponseException)?.response ?: return@handleResponseExceptionWithRequest
        val errorBody: ApiError = response.body()
        throw ApiException(errorBody.code, errorBody.message)
    }
}
```

**4. 요청 취소는 코루틴 취소로 처리됩니다**
Ktor Client의 모든 suspend 함수는 호출한 코루틴이 취소되면 자동으로 취소됩니다. `ViewModel`의 `viewModelScope`와 함께 사용하면 화면 이탈 시 진행 중인 요청이 자동 취소되어 메모리 누수를 방지합니다.

**5. CIO vs OkHttp 엔진 선택**
Android에서는 OkHttp 엔진을 권장합니다. OkHttp의 커넥션 풀 최적화, HTTP/2 지원, 플랫폼 TLS 처리가 더 성숙하기 때문입니다. CIO(Coroutine-based I/O)는 순수 Kotlin으로 구현되어 플랫폼 독립적이지만, Android에서는 OkHttp가 더 안정적인 경우가 많습니다.

## 마무리

Ktor Client는 단순한 HTTP 클라이언트를 넘어, Kotlin의 타입 시스템과 코루틴을 최대한 활용하는 선언적 네트워크 계층 구축 도구입니다. 플러그인 아키텍처 덕분에 인증, 재시도, 캐싱, 모니터링 같은 횡단 관심사를 비즈니스 로직에서 완전히 분리할 수 있습니다. KMP 프로젝트에서 `commonMain`에 단 하나의 `HttpClient`를 두고 Android, iOS, Desktop을 동시에 지원하는 경험은 한 번 맛보면 돌아가기 어렵습니다.

## 참고 자료
- [ktorio/ktor — Official GitHub Repository](https://github.com/ktorio/ktor)
- [Kotlin Multiplatform — Android Developer Docs](https://developer.android.com/kotlin/multiplatform)
