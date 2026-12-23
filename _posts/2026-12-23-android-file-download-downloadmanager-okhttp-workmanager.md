---
layout: post
title: "Android 파일 다운로드 심화: DownloadManager의 한계와 OkHttp + WorkManager로 안전하고 재개 가능한 다운로드 구현하기"
date: 2026-12-23
categories: [android]
tags: [android, downloadmanager, okhttp, workmanager, kotlin, file-download, background-work, coroutines]
---

## 개요

`DownloadManager`는 Android API 9부터 제공된 시스템 다운로드 서비스입니다. 긴 시간이 걸리는 HTTP 다운로드를 백그라운드에서 처리하고, 네트워크 변화나 기기 재부팅 후에도 자동으로 재시도해주는 편리한 API입니다. 그러나 2018년에 발견된 세 가지 CVE 보안 취약점과 Google의 공식 보안 경고로 인해, 현재는 새로운 앱에서 `DownloadManager` 사용을 지양하고 OkHttp + WorkManager 조합을 권장하고 있습니다.

이 글에서는 `DownloadManager`의 작동 원리와 보안 한계를 살펴보고, 레거시 코드를 위한 DownloadManager 진행 상태 추적 방법, 그리고 더 나아가 **OkHttp + WorkManager를 활용한 안전하고 재개 가능한 다운로드** 구현 방법을 단계별로 설명합니다.

---

## DownloadManager란?

`android.app.DownloadManager`는 시스템 서비스로 등록되어 있어 아래와 같이 가져올 수 있습니다.

```kotlin
val downloadManager = context.getSystemService(Context.DOWNLOAD_SERVICE) as DownloadManager
```

### 주요 특징

- HTTP/HTTPS 다운로드를 백그라운드에서 처리
- 네트워크 단절/재연결 시 자동 재시도
- 기기 재부팅 후에도 다운로드 지속 (시스템 Download Provider에 상태 저장)
- 시스템 알림창에서 진행 상태 표시
- Wi-Fi 전용 다운로드, 로밍 차단 설정 가능
- `BroadcastReceiver`로 완료 이벤트 수신

---

## 왜 대용량 파일 다운로드가 어려운가?

앱 업데이트 파일, 오프라인 지도 데이터, 미디어 콘텐츠, 온디바이스 AI 모델 등 대용량 파일 다운로드는 다음과 같은 도전 과제를 안고 있습니다.

| 도전 과제 | 설명 |
|---|---|
| 네트워크 불안정 | 모바일 네트워크는 언제든 끊길 수 있고, 100MB 파일 다운로드 중단 시 처음부터 재시작되면 사용자 경험이 나빠집니다 |
| 앱 종료 | 사용자가 앱을 종료하거나 시스템이 메모리 확보를 위해 앱을 강제 종료할 수 있습니다 |
| 진행 상태 | 사용자에게 현재 다운로드 진행률을 실시간으로 보여줘야 합니다 |
| 에러 복구 | HTTP 오류, 디스크 용량 부족, 타임아웃 등 다양한 에러를 처리해야 합니다 |
| 보안 | 중간자 공격(MITM), 파일 위변조로부터 다운로드 파일을 보호해야 합니다 |

---

## DownloadManager의 보안 취약점

Google은 DownloadManager를 ["Unsafe Download Manager"](https://developer.android.com/privacy-and-security/risks/unsafe-download-manager)로 공식 분류하고 있습니다. 주요 이유는 다음과 같습니다.

### 1. 세 가지 CVE 취약점 (2018년 발견)

- **CVE-2018-9468 (권한 우회)**: 권한이 없는 악성 앱이 Download Provider의 모든 항목(파일명, URL, 경로, 설명)을 조회하고 READ/WRITE 권한을 얻을 수 있음
- **CVE-2018-9493 (SQL 인젝션)**: SQL 인젝션으로 INTERNET 권한만 있는 앱도 Download Provider DB 전체 내용을 읽을 수 있음
- **CVE-2018-9546 (헤더 정보 노출)**: INTERNET 권한만 있는 앱이 세션 쿠키, 인증 헤더 등 민감한 HTTP 요청 헤더를 탈취할 수 있음

### 2. 위험 권한 필요

API 29 미만에서는 `WRITE_EXTERNAL_STORAGE` 위험 권한이 필요합니다.

### 3. URI 검증 미흡

`Uri.parse()` 메서드가 성능을 위해 입력값 검증을 거의 하지 않아, 악의적인 URL이 그대로 전달될 수 있습니다.

---

## 코드 예제 1: DownloadManager + Kotlin Flow로 진행 상태 추적

> ⚠️ **주의**: DownloadManager는 레거시 코드 유지보수 목적으로만 사용하고, 새 앱에는 사용하지 마세요.

레거시 코드에서 Kotlin Flow를 활용해 다운로드 진행률을 실시간으로 추적하는 구현입니다.

```kotlin
import android.app.DownloadManager
import android.content.Context
import android.net.Uri
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.flow

data class DownloadProgress(
    val downloadId: Long,
    val bytesDownloaded: Long,
    val totalBytes: Long,
    val status: Int,
    val reason: Int
) {
    val progressPercent: Int
        get() = if (totalBytes > 0) ((bytesDownloaded * 100) / totalBytes).toInt() else 0

    val isCompleted: Boolean
        get() = status == DownloadManager.STATUS_SUCCESSFUL

    val isFailed: Boolean
        get() = status == DownloadManager.STATUS_FAILED
}

class LegacyDownloadHelper(private val context: Context) {

    private val downloadManager =
        context.getSystemService(Context.DOWNLOAD_SERVICE) as DownloadManager

    /**
     * 파일 다운로드를 시작하고 downloadId를 반환합니다.
     * HTTPS URL만 사용하세요. 신뢰할 수 없는 URL에는 사용하지 마세요.
     */
    fun enqueueDownload(url: String, destinationFileName: String): Long {
        val request = DownloadManager.Request(Uri.parse(url)).apply {
            setTitle("파일 다운로드 중")
            setDescription(destinationFileName)
            setNotificationVisibility(
                DownloadManager.Request.VISIBILITY_VISIBLE_NOTIFY_COMPLETED
            )
            // API 29+ 에서는 앱 소유 디렉터리에만 저장 가능
            setDestinationInExternalFilesDir(
                context,
                null,
                destinationFileName
            )
            // Wi-Fi에서만 다운로드 (대용량 파일)
            setAllowedNetworkTypes(
                DownloadManager.Request.NETWORK_WIFI or
                DownloadManager.Request.NETWORK_MOBILE
            )
        }
        return downloadManager.enqueue(request)
    }

    /**
     * 다운로드 진행 상태를 Flow로 방출합니다.
     * pollInterval: 쿼리 주기(밀리초), 기본값 500ms
     */
    fun observeProgress(downloadId: Long, pollInterval: Long = 500L): Flow<DownloadProgress> =
        flow {
            var isDownloading = true
            while (isDownloading) {
                val query = DownloadManager.Query().setFilterById(downloadId)
                val cursor = downloadManager.query(query)

                cursor.use { c ->
                    if (c.moveToFirst()) {
                        val statusIdx = c.getColumnIndex(DownloadManager.COLUMN_STATUS)
                        val bytesIdx = c.getColumnIndex(DownloadManager.COLUMN_BYTES_DOWNLOADED_SO_FAR)
                        val totalIdx = c.getColumnIndex(DownloadManager.COLUMN_TOTAL_SIZE_BYTES)
                        val reasonIdx = c.getColumnIndex(DownloadManager.COLUMN_REASON)

                        val status = c.getInt(statusIdx)
                        val bytes = c.getLong(bytesIdx)
                        val total = c.getLong(totalIdx)
                        val reason = c.getInt(reasonIdx)

                        val progress = DownloadProgress(downloadId, bytes, total, status, reason)
                        emit(progress)

                        if (progress.isCompleted || progress.isFailed) {
                            isDownloading = false
                        }
                    } else {
                        isDownloading = false
                    }
                }

                if (isDownloading) delay(pollInterval)
            }
        }

    fun cancelDownload(downloadId: Long) {
        downloadManager.remove(downloadId)
    }
}
```

ViewModel에서 사용하는 방법:

```kotlin
class DownloadViewModel(private val helper: LegacyDownloadHelper) : ViewModel() {
    private val _progress = MutableStateFlow<DownloadProgress?>(null)
    val progress: StateFlow<DownloadProgress?> = _progress.asStateFlow()

    fun startDownload(url: String, fileName: String) {
        val downloadId = helper.enqueueDownload(url, fileName)
        viewModelScope.launch {
            helper.observeProgress(downloadId)
                .collect { progress ->
                    _progress.value = progress
                }
        }
    }
}
```

---

## 코드 예제 2: OkHttp + WorkManager로 재개 가능한 다운로드 구현

Google이 권장하는 현대적 접근법입니다. HTTP `Range` 헤더를 활용해 중단 지점부터 다운로드를 재개하고, `WorkManager`로 백그라운드 실행을 보장합니다.

### 의존성 추가

```kotlin
// build.gradle.kts
dependencies {
    implementation("com.squareup.okhttp3:okhttp:4.12.0")
    implementation("androidx.work:work-runtime-ktx:2.9.1")
    implementation("androidx.hilt:hilt-work:1.2.0")
}
```

### ResumableDownloadWorker 구현

```kotlin
import android.content.Context
import androidx.work.*
import okhttp3.OkHttpClient
import okhttp3.Request
import java.io.File
import java.io.FileOutputStream
import java.util.concurrent.TimeUnit

class ResumableDownloadWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    private val httpClient = OkHttpClient.Builder()
        .connectTimeout(30, TimeUnit.SECONDS)
        .readTimeout(60, TimeUnit.SECONDS)
        .build()

    override suspend fun doWork(): Result {
        val url = inputData.getString(KEY_URL) ?: return Result.failure()
        val fileName = inputData.getString(KEY_FILE_NAME) ?: return Result.failure()
        val destFile = File(applicationContext.filesDir, fileName)

        return try {
            setForeground(createForegroundInfo("다운로드 준비 중..."))
            downloadWithResume(url, destFile)
            Result.success(
                workDataOf(KEY_FILE_PATH to destFile.absolutePath)
            )
        } catch (e: Exception) {
            if (runAttemptCount < MAX_RETRY) Result.retry() else Result.failure()
        }
    }

    private suspend fun downloadWithResume(url: String, destFile: File) {
        val existingBytes = if (destFile.exists()) destFile.length() else 0L

        val requestBuilder = Request.Builder().url(url)
        // Range 헤더: 이미 받은 바이트 이후부터 요청
        if (existingBytes > 0) {
            requestBuilder.addHeader("Range", "bytes=$existingBytes-")
        }

        val response = httpClient.newCall(requestBuilder.build()).execute()

        response.use { res ->
            if (!res.isSuccessful && res.code != 206) {
                throw IllegalStateException("HTTP ${res.code}: ${res.message}")
            }

            val totalBytes = res.header("Content-Range")
                ?.substringAfter("/")?.toLongOrNull()
                ?: (res.body?.contentLength() ?: -1L) + existingBytes

            val body = res.body ?: throw IllegalStateException("Empty response body")
            val append = res.code == 206  // 206 Partial Content: 이어받기

            FileOutputStream(destFile, append).use { output ->
                body.byteStream().use { input ->
                    val buffer = ByteArray(DEFAULT_BUFFER_SIZE)
                    var downloadedBytes = existingBytes
                    var bytesRead: Int

                    while (input.read(buffer).also { bytesRead = it } != -1) {
                        output.write(buffer, 0, bytesRead)
                        downloadedBytes += bytesRead

                        // 진행률을 WorkManager Data로 업데이트
                        val percent = if (totalBytes > 0)
                            ((downloadedBytes * 100) / totalBytes).toInt() else -1
                        setProgress(workDataOf(KEY_PROGRESS to percent))
                        setForeground(createForegroundInfo("다운로드 중... $percent%"))
                    }
                }
            }
        }
    }

    private fun createForegroundInfo(contentText: String): ForegroundInfo {
        val notification = androidx.core.app.NotificationCompat
            .Builder(applicationContext, CHANNEL_ID)
            .setSmallIcon(android.R.drawable.stat_sys_download)
            .setContentTitle("파일 다운로드")
            .setContentText(contentText)
            .setOngoing(true)
            .build()
        return ForegroundInfo(NOTIFICATION_ID, notification)
    }

    companion object {
        const val KEY_URL = "KEY_URL"
        const val KEY_FILE_NAME = "KEY_FILE_NAME"
        const val KEY_FILE_PATH = "KEY_FILE_PATH"
        const val KEY_PROGRESS = "KEY_PROGRESS"
        private const val MAX_RETRY = 3
        private const val CHANNEL_ID = "download_channel"
        private const val NOTIFICATION_ID = 1001
        private const val DEFAULT_BUFFER_SIZE = 8192

        fun buildRequest(url: String, fileName: String): OneTimeWorkRequest {
            val inputData = workDataOf(
                KEY_URL to url,
                KEY_FILE_NAME to fileName
            )
            val constraints = Constraints.Builder()
                .setRequiredNetworkType(NetworkType.CONNECTED)
                .setRequiresStorageNotLow(true)
                .build()

            return OneTimeWorkRequestBuilder<ResumableDownloadWorker>()
                .setInputData(inputData)
                .setConstraints(constraints)
                .setBackoffCriteria(
                    BackoffPolicy.EXPONENTIAL,
                    WorkRequest.MIN_BACKOFF_MILLIS,
                    TimeUnit.MILLISECONDS
                )
                .build()
        }
    }
}
```

### ViewModel에서 WorkManager 사용

```kotlin
class ModernDownloadViewModel(application: Application) : AndroidViewModel(application) {

    private val workManager = WorkManager.getInstance(application)
    private var currentWorkId: UUID? = null

    // LiveData로 WorkInfo 관찰
    fun startDownload(url: String, fileName: String): LiveData<WorkInfo> {
        val request = ResumableDownloadWorker.buildRequest(url, fileName)
        currentWorkId = request.id

        // 동일한 파일 다운로드가 이미 실행 중이면 기존 작업 사용
        workManager.enqueueUniqueWork(
            "download_$fileName",
            ExistingWorkPolicy.KEEP,
            request
        )

        return workManager.getWorkInfoByIdLiveData(request.id)
    }

    fun cancelDownload() {
        currentWorkId?.let { workManager.cancelWorkById(it) }
    }
}
```

Compose UI에서 활용하는 방법:

```kotlin
@Composable
fun DownloadScreen(viewModel: ModernDownloadViewModel = viewModel()) {
    val workInfo by viewModel
        .startDownload("https://example.com/model.zip", "model.zip")
        .observeAsState()

    Column(modifier = Modifier.padding(16.dp)) {
        when (workInfo?.state) {
            WorkInfo.State.RUNNING -> {
                val percent = workInfo?.progress?.getInt(
                    ResumableDownloadWorker.KEY_PROGRESS, 0
                ) ?: 0
                Text("다운로드 중... $percent%")
                LinearProgressIndicator(progress = percent / 100f)
            }
            WorkInfo.State.SUCCEEDED -> {
                val path = workInfo?.outputData?.getString(
                    ResumableDownloadWorker.KEY_FILE_PATH
                )
                Text("완료: $path")
            }
            WorkInfo.State.FAILED -> Text("다운로드 실패. 다시 시도해주세요.")
            else -> Button(onClick = { /* 시작 */ }) { Text("다운로드 시작") }
        }
    }
}
```

---

## 주의사항 및 팁

### 1. HTTPS만 사용하세요

다운로드 URL은 반드시 HTTPS를 사용해야 합니다. HTTP는 중간자 공격에 취약합니다. OkHttp는 기본적으로 HTTP → HTTPS 리다이렉션을 따르지만, 처음부터 HTTPS URL을 사용하는 것이 좋습니다.

### 2. 서버의 Range 지원 여부 확인

재개 가능한 다운로드는 서버가 `Accept-Ranges: bytes` 헤더를 반환해야 작동합니다. 응답 헤더를 미리 확인하세요.

```kotlin
val headRequest = Request.Builder().url(url).head().build()
val response = httpClient.newCall(headRequest).execute()
val supportsRange = response.header("Accept-Ranges") == "bytes"
```

### 3. 디스크 용량 체크

대용량 파일 다운로드 전에 가용 디스크 용량을 확인하세요.

```kotlin
val availableBytes = StatFs(context.filesDir.path).availableBytes
val requiredBytes = /* 예상 파일 크기 */
if (availableBytes < requiredBytes * 1.2) {
    // 여유 공간 부족 경고
}
```

### 4. 파일 무결성 검증

다운로드 완료 후에는 MD5 또는 SHA-256 체크섬을 검증하세요. 서버에서 체크섬을 함께 제공하는 경우, 파일이 변조되지 않았음을 보장할 수 있습니다.

```kotlin
fun verifyChecksum(file: File, expectedSha256: String): Boolean {
    val digest = java.security.MessageDigest.getInstance("SHA-256")
    file.inputStream().use { input ->
        val buffer = ByteArray(8192)
        var bytesRead: Int
        while (input.read(buffer).also { bytesRead = it } != -1) {
            digest.update(buffer, 0, bytesRead)
        }
    }
    val actual = digest.digest().joinToString("") { "%02x".format(it) }
    return actual == expectedSha256
}
```

### 5. WorkManager vs ForegroundService

| 상황 | 권장 방식 |
|---|---|
| 10분 이내 완료 예상 소용량 파일 | `WorkManager` (Expedited Work) |
| 대용량 파일, 10분 이상 소요 가능 | `WorkManager` + `setForeground()` |
| 사용자가 진행 중임을 반드시 알아야 하는 경우 | `ForegroundService` 직접 구현 |

### 6. 메모리 압박 대응

`CoroutineWorker`는 `WorkManager`가 관리하는 코루틴 스코프에서 실행되므로, 시스템이 작업을 취소할 때 코루틴도 함께 취소됩니다. 이때 임시 파일을 정리하거나 다운로드 상태를 저장하는 로직을 `onStopped()`나 `finally` 블록에 추가하세요.

---

## DownloadManager vs OkHttp + WorkManager 비교

| 항목 | DownloadManager | OkHttp + WorkManager |
|---|---|---|
| 보안 | Google이 비권장 (CVE 취약점) | 앱 내에서 직접 제어, 안전 |
| 재개 가능 여부 | 자동 (시스템 처리) | Range 헤더로 직접 구현 |
| 진행률 추적 | Polling 방식 (500ms 간격) | WorkManager Progress API |
| 백그라운드 보장 | 시스템 서비스로 보장 | WorkManager Constraints |
| 맞춤 설정 | 제한적 | 헤더, 타임아웃 등 완전 제어 |
| Android 버전 | API 9+ | WorkManager API 14+ |
| 권장 여부 | 레거시 유지보수만 | 새 앱에 권장 |

---

## 마치며

`DownloadManager`는 간편한 API를 제공하지만, Google이 공식적으로 보안 취약점을 경고하는 만큼 새로운 앱에서는 사용하지 않는 것이 좋습니다. 대신 OkHttp와 WorkManager의 조합은 더 많은 코드를 요구하지만, **보안**, **유연성**, **재개 가능성**, **진행률 추적** 모두에서 우수한 솔루션입니다.

특히 AI 모델 파일이나 오프라인 콘텐츠처럼 수백 MB에 달하는 파일을 다운로드하는 앱이라면, 이 패턴은 필수적입니다. Range 헤더를 통한 재개 기능과 WorkManager의 재시도 메커니즘을 함께 활용하면, 네트워크 불안정 환경에서도 신뢰할 수 있는 다운로드 경험을 제공할 수 있습니다.

---

## 참고 자료
- [Android DownloadManager 공식 문서](https://developer.android.com/reference/android/app/DownloadManager)
- [Google 공식 보안 경고: Unsafe Download Manager](https://developer.android.com/privacy-and-security/risks/unsafe-download-manager)
- [WorkManager 공식 문서](https://developer.android.com/topic/libraries/architecture/workmanager)
