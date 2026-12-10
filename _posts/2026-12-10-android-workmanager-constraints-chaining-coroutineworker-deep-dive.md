---
layout: post
title: "Android WorkManager 심화: Constraints·체이닝·CoroutineWorker로 견고한 백그라운드 작업 구축하기"
date: 2026-12-10
categories: [android]
tags: [android, workmanager, coroutine, background, jetpack, kotlin]
---

Android 앱 개발에서 가장 까다로운 문제 중 하나는 **앱이 종료되거나 기기가 재부팅된 후에도 반드시 완료되어야 하는 작업**을 처리하는 것입니다. 로그 업로드, 주기적인 데이터 동기화, 이미지 압축 후 업로드 같은 시나리오가 여기에 해당합니다. 오늘은 Jetpack WorkManager를 깊이 파고들어 Constraints 설정, 작업 체이닝, CoroutineWorker 통합, 그리고 실무에서 꼭 알아야 할 고급 패턴까지 완전히 정복합니다.

## WorkManager란 무엇인가?

WorkManager는 Android Jetpack에서 제공하는 **영속적(persistent) 백그라운드 작업 스케줄러**입니다. 내부적으로 API 23 이상에서는 `JobScheduler`를, 그 미만에서는 `AlarmManager + BroadcastReceiver` 조합을 사용하므로 개발자는 OS 버전을 신경 쓸 필요가 없습니다.

WorkManager가 지원하는 작업 유형은 세 가지입니다.

| 유형 | 사용 클래스 | 특징 |
|---|---|---|
| **즉시(Immediate)** | `OneTimeWorkRequest` | 즉시 시작, 빨리 완료. `setExpedited()`로 가속 가능 |
| **장기 실행(Long Running)** | `WorkRequest + setForeground()` | 10분 이상, Foreground Service 연동 |
| **지연·주기(Deferrable)** | `PeriodicWorkRequest` | 조건이 갖춰지면 실행, 최소 15분 주기 |

작업 정보는 WorkManager가 관리하는 **내부 SQLite 데이터베이스**에 저장되어, 기기 재부팅 후에도 자동으로 재스케줄됩니다.

## 왜 WorkManager가 필요한가?

### 기존 방법의 한계

이전에 많이 쓰던 `AsyncTask`는 Activity 생명주기와 묶여 있어 화면 회전이나 앱 종료 시 취소될 수 있습니다. `Service`는 메모리 압박 시 시스템에 의해 강제 종료될 수 있고, `AlarmManager`는 Doze 모드에서 제대로 동작하지 않습니다.

WorkManager는 이 모든 문제를 해결합니다.

- **앱 프로세스 종료** 후에도 작업이 큐에 보존됩니다.
- **기기 재부팅** 시 자동으로 작업이 재등록됩니다.
- **Doze 모드, 배터리 세이버** 등 절전 정책을 자동으로 준수합니다.
- **Constraints**로 네트워크 상태, 충전 여부 등 선행 조건을 선언적으로 지정합니다.
- **Flow/LiveData** 기반의 작업 상태 관찰이 가능합니다.

## 실제 구현 예제 1: CoroutineWorker와 Constraints

서버에 로그를 업로드하는 작업을 구현합니다. 반드시 Wi-Fi 연결이 된 상태에서 배터리가 충분할 때만 실행되어야 한다고 가정합니다.

```kotlin
// 1. CoroutineWorker 구현
class LogUploadWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        return try {
            val logData = inputData.getString(KEY_LOG_PAYLOAD) ?: return Result.failure()

            // 실제 업로드 로직 (Retrofit, Ktor 등)
            val success = uploadLogsToServer(logData)

            if (success) {
                val output = workDataOf(KEY_UPLOAD_ID to "upload_${System.currentTimeMillis()}")
                Result.success(output)
            } else {
                // 재시도 횟수 제한 (기본 MAX_RUN_ATTEMPT_COUNT = 6)
                if (runAttemptCount < 3) Result.retry() else Result.failure()
            }
        } catch (e: Exception) {
            Result.failure()
        }
    }

    private suspend fun uploadLogsToServer(payload: String): Boolean {
        // 코루틴 컨텍스트에서 suspend 함수 호출 가능
        kotlinx.coroutines.delay(1000) // 실제 네트워크 호출로 대체
        return true
    }

    companion object {
        const val KEY_LOG_PAYLOAD = "log_payload"
        const val KEY_UPLOAD_ID = "upload_id"
    }
}

// 2. Constraints 설정 및 작업 등록
fun scheduleLogUpload(context: Context, logPayload: String) {
    // 조건 선언: 비계량 네트워크 + 배터리 부족하지 않음
    val constraints = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.UNMETERED)   // Wi-Fi 필요
        .setRequiresBatteryNotLow(true)                   // 배터리 부족 시 제외
        .build()

    val inputData = workDataOf(LogUploadWorker.KEY_LOG_PAYLOAD to logPayload)

    val uploadRequest = OneTimeWorkRequestBuilder<LogUploadWorker>()
        .setConstraints(constraints)
        .setInputData(inputData)
        .setBackoffCriteria(
            BackoffPolicy.EXPONENTIAL,
            OneTimeWorkRequest.MIN_BACKOFF_MILLIS,
            TimeUnit.MILLISECONDS
        )
        .addTag("log_upload")
        .build()

    // 고유 작업으로 등록: 같은 이름의 작업이 있으면 유지
    WorkManager.getInstance(context).enqueueUniqueWork(
        "log_upload_unique",
        ExistingWorkPolicy.KEEP,
        uploadRequest
    )
}

// 3. 작업 상태 관찰 (ViewModel에서)
class LogViewModel(context: Context) : ViewModel() {
    private val workManager = WorkManager.getInstance(context)

    val uploadState: Flow<WorkInfo?> = workManager
        .getWorkInfosByTagFlow("log_upload")
        .map { it.firstOrNull() }
}
```

**핵심 포인트:**
- `CoroutineWorker.doWork()`는 `suspend` 함수이므로 코루틴을 직접 사용할 수 있습니다.
- `Result.retry()`를 반환하면 `setBackoffCriteria()`에 지정한 정책대로 재시도합니다.
- `ExistingWorkPolicy.KEEP`은 같은 이름의 작업이 이미 대기 중이면 새 요청을 무시합니다.

## 실제 구현 예제 2: 복잡한 작업 체이닝 (Work Chaining)

이미지 처리 파이프라인을 구현합니다. 이미지 다운로드 → 워터마크 추가 → 갤러리 저장의 순서가 보장되어야 합니다.

```kotlin
// 각 단계별 Worker
class DownloadImageWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result {
        val imageUrl = inputData.getString("image_url") ?: return Result.failure()
        // 이미지 다운로드 로직
        val localPath = downloadImage(imageUrl)
        return Result.success(workDataOf("local_path" to localPath))
    }
    private suspend fun downloadImage(url: String): String = "/cache/image_${System.currentTimeMillis()}.jpg"
}

class WatermarkWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result {
        // 이전 Worker의 출력이 자동으로 inputData로 전달됨
        val localPath = inputData.getString("local_path") ?: return Result.failure()
        val watermarkedPath = applyWatermark(localPath)
        return Result.success(workDataOf("watermarked_path" to watermarkedPath))
    }
    private suspend fun applyWatermark(path: String): String = "${path}_watermarked"
}

class SaveToGalleryWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result {
        val watermarkedPath = inputData.getString("watermarked_path") ?: return Result.failure()
        saveToGallery(watermarkedPath)
        return Result.success()
    }
    private suspend fun saveToGallery(path: String) { /* MediaStore API 호출 */ }
}

// 체인 조립 및 실행
fun processAndSaveImage(context: Context, imageUrl: String) {
    val networkConstraint = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()

    val downloadRequest = OneTimeWorkRequestBuilder<DownloadImageWorker>()
        .setInputData(workDataOf("image_url" to imageUrl))
        .setConstraints(networkConstraint)
        .build()

    val watermarkRequest = OneTimeWorkRequestBuilder<WatermarkWorker>().build()
    val saveRequest = OneTimeWorkRequestBuilder<SaveToGalleryWorker>().build()

    // 순차 체인: download → watermark → save
    WorkManager.getInstance(context)
        .beginUniqueWork(
            "image_processing_${imageUrl.hashCode()}",
            ExistingWorkPolicy.REPLACE,
            downloadRequest
        )
        .then(watermarkRequest)
        .then(saveRequest)
        .enqueue()
}

// 병렬 처리 후 합산 패턴 (WorkContinuation.combine)
fun processMultipleImages(context: Context, urls: List<String>) {
    val workManager = WorkManager.getInstance(context)

    // 각 URL에 대한 다운로드 작업을 병렬로 실행
    val downloadChains = urls.map { url ->
        val request = OneTimeWorkRequestBuilder<DownloadImageWorker>()
            .setInputData(workDataOf("image_url" to url))
            .build()
        workManager.beginWith(request)
    }

    // 모든 다운로드가 완료된 후 최종 처리
    val saveRequest = OneTimeWorkRequestBuilder<SaveToGalleryWorker>().build()
    WorkContinuation.combine(downloadChains)
        .then(saveRequest)
        .enqueue()
}
```

**핵심 포인트:**
- 체인에서 각 Worker의 `Result.success(outputData)`가 다음 Worker의 `inputData`로 **자동 전달**됩니다.
- 중간 Worker가 `Result.failure()`를 반환하면 체인의 나머지 작업은 **모두 취소**됩니다.
- `WorkContinuation.combine()`으로 여러 병렬 체인을 하나로 합쳐 최종 단계에 연결할 수 있습니다.

## 주기적 작업: PeriodicWorkRequest

데이터를 15분마다 동기화하는 예제입니다.

```kotlin
class DataSyncWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result {
        syncData()
        return Result.success()
    }
    private suspend fun syncData() { /* 서버 동기화 로직 */ }
}

fun schedulePeriodicSync(context: Context) {
    val constraints = Constraints.Builder()
        .setRequiredNetworkType(NetworkType.CONNECTED)
        .build()

    val syncRequest = PeriodicWorkRequestBuilder<DataSyncWorker>(
        repeatInterval = 15,
        repeatIntervalTimeUnit = TimeUnit.MINUTES,
        flexTimeInterval = 5,                // 10~15분 사이 어느 때든 실행 가능
        flexTimeIntervalUnit = TimeUnit.MINUTES
    )
        .setConstraints(constraints)
        .build()

    WorkManager.getInstance(context).enqueueUniquePeriodicWork(
        "data_sync",
        ExistingPeriodicWorkPolicy.KEEP,
        syncRequest
    )
}
```

## 고급 패턴: 커스텀 초기화와 WorkerFactory

Hilt 같은 DI 프레임워크와 WorkManager를 연동할 때는 커스텀 초기화가 필요합니다.

```kotlin
// Application 클래스에 Configuration.Provider 구현
@HiltAndroidApp
class MyApplication : Application(), Configuration.Provider {

    @Inject
    lateinit var workerFactory: HiltWorkerFactory

    override val workManagerConfiguration: Configuration
        get() = Configuration.Builder()
            .setWorkerFactory(workerFactory)
            .setMinimumLoggingLevel(Log.DEBUG)  // 개발 중 로그 수준
            .build()
}

// Worker에 의존성 주입
@HiltWorker
class NetworkAwareWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val apiService: ApiService  // 주입된 의존성
) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result {
        apiService.sync()
        return Result.success()
    }
}
```

Manifest에서 기본 초기화를 비활성화해야 합니다.

```xml
<!-- AndroidManifest.xml -->
<provider
    android:name="androidx.startup.InitializationProvider"
    android:authorities="${applicationId}.androidx-startup"
    android:exported="false"
    tools:node="merge">
    <meta-data
        android:name="androidx.work.WorkManagerInitializer"
        android:value="androidx.startup"
        tools:node="remove" />
</provider>
```

## 주의사항과 실무 팁

### 1. 10분 실행 제한
모든 Worker는 최대 10분 안에 완료되어야 합니다. 그 이상이 걸리는 작업은 `setForeground()`를 호출해 ForegroundInfo(Notification)를 등록해야 합니다.

```kotlin
override suspend fun doWork(): Result {
    setForeground(createForegroundInfo())
    // 장기 작업 수행
    return Result.success()
}

private fun createForegroundInfo(): ForegroundInfo {
    val notification = NotificationCompat.Builder(applicationContext, CHANNEL_ID)
        .setContentTitle("백그라운드 동기화 중...")
        .setSmallIcon(R.drawable.ic_sync)
        .build()
    return ForegroundInfo(NOTIFICATION_ID, notification)
}
```

### 2. PeriodicWork의 최소 주기는 15분
OS 레벨 제한으로 인해 주기적 작업의 최소 간격은 15분입니다. 더 짧은 주기가 필요하다면 WorkManager가 적합하지 않으며, Foreground Service나 코루틴 기반의 반복 로직을 고려해야 합니다.

### 3. Worker 클래스 이름을 함부로 변경하지 말 것
WorkManager는 Worker 클래스의 **완전한 클래스명(fully qualified name)**을 데이터베이스에 저장합니다. 클래스를 리팩토링하거나 패키지를 이동하면 대기 중인 작업이 영구적으로 실패합니다. 클래스명을 변경해야 한다면 커스텀 `WorkerFactory`에서 구클래스명을 신클래스로 매핑해 주세요.

### 4. ExistingWorkPolicy 선택 가이드

| 정책 | 동작 | 적합한 사용 사례 |
|---|---|---|
| `KEEP` | 기존 작업 유지, 새 요청 무시 | 로그 업로드, 한 번만 실행해도 되는 동기화 |
| `REPLACE` | 기존 작업 취소, 새 작업 시작 | 최신 데이터만 유효한 작업 |
| `APPEND` | 기존 체인의 끝에 추가 | 순차 처리가 필요한 큐 |
| `APPEND_OR_REPLACE` | 기존 없으면 새로 시작, 있으면 끝에 추가 | 큐지만 오류 체인은 덮어쓰기 |

### 5. 상태 관찰은 Flow를 사용
`getWorkInfoByIdLiveData()` 대신 `getWorkInfoByIdFlow()`를 사용하면 코루틴과 자연스럽게 연동됩니다. WorkManager 2.9.0부터 Kotlin Flow API가 공식 지원됩니다.

### 6. 테스트 전략
단위 테스트에는 `TestListenableWorkerBuilder`, 통합 테스트에는 `WorkManagerTestInitHelper`를 활용하세요.

```kotlin
@Test
fun testLogUploadWorker() = runTest {
    val context = ApplicationProvider.getApplicationContext<Context>()
    val worker = TestListenableWorkerBuilder<LogUploadWorker>(context)
        .setInputData(workDataOf(LogUploadWorker.KEY_LOG_PAYLOAD to "test_log"))
        .build()
    val result = worker.startWork().await()
    assertThat(result).isInstanceOf(ListenableWorker.Result.Success::class.java)
}
```

## 마무리

WorkManager는 단순한 백그라운드 스케줄러를 넘어, **신뢰성 있는 작업 파이프라인을 선언적으로 구성할 수 있는 강력한 프레임워크**입니다. CoroutineWorker로 비동기 코드를 깔끔하게 작성하고, Constraints로 최적의 실행 조건을 선언하고, 체이닝으로 복잡한 의존 관계를 표현해 보세요. 올바르게 사용하면 Doze 모드, 재부팅, OOM killer 등 Android의 다양한 위협에서도 작업이 반드시 완료됨을 보장할 수 있습니다.

## 참고 자료
- [WorkManager 개요 — Android Developers](https://developer.android.com/workmanager)
- [WorkManager API Reference](https://developer.android.com/reference/androidx/work/WorkManager)
- [WorkManager 작업 정의 가이드](https://developer.android.com/develop/background-work/background-tasks/persistent/getting-started/define-work)
