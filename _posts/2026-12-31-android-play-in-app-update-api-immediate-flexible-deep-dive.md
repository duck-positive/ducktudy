---
layout: post
title: "Android Play In-App Update API 완전 정복: Immediate와 Flexible 업데이트 완벽 구현"
date: 2026-12-31
categories: [android]
tags: [android, in-app-update, play-core, kotlin, google-play]
---

## 개요: 인앱 업데이트란?

앱을 출시한 후 가장 큰 고민 중 하나는 사용자들이 최신 버전으로 업데이트하지 않는다는 것입니다. Play Store에서 "앱 업데이트" 알림을 보내도 무시하는 사용자가 많고, 오래된 버전에 버그가 존재하거나 보안 취약점이 있을 경우 큰 문제가 될 수 있습니다.

Google Play의 **In-App Update API**는 사용자가 앱을 사용하는 도중에 업데이트를 유도할 수 있는 강력한 도구입니다. Play Store 앱을 열지 않고도 앱 내에서 직접 업데이트 프롬프트를 표시하고, 다운로드와 설치를 처리할 수 있습니다. 이 API는 Google Play Core 라이브러리의 일부로 제공되며, Android 5.0 (API level 21) 이상을 지원합니다.

---

## 왜 In-App Update가 필요한가?

### 기존 업데이트 방식의 한계

기존에는 사용자가 직접 Play Store에 방문하거나, 앱 내에서 "업데이트 필요" 메시지를 보여주고 Play Store로 이동시키는 방식을 사용했습니다. 하지만 이 방식에는 명확한 한계가 있습니다:

- **전환율 저하**: 앱에서 Play Store로 이동 시 많은 사용자가 이탈하거나 업데이트를 미룸
- **UX 단절**: 현재 작업이 중단되고 다른 앱(Play Store)으로 맥락이 전환됨
- **상태 확인 불가**: 앱으로 돌아와도 업데이트가 완료된지 확인하기 어려움
- **버전 파편화**: 오래된 버전을 사용하는 사용자가 많아져 지원 비용 증가

### In-App Update API의 장점

- **앱 내 완결**: Play Store로 이동 없이 업데이트 가능
- **두 가지 UX 모드**: 상황에 따라 Immediate/Flexible 중 선택
- **업데이트 우선순위 설정**: 릴리스 중요도에 따라 업데이트 방식 결정
- **다운로드 진행률 표시**: 직접 UI에서 다운로드 상황을 실시간으로 보여줌
- **스토리지 절약 옵션**: `AllowAssetPackDeletion` 설정으로 공간 부족 시 애셋팩 삭제 허용

---

## 두 가지 업데이트 방식 비교

### Flexible Update (유연한 업데이트)

백그라운드에서 다운로드하면서 사용자가 앱을 계속 사용할 수 있는 방식입니다. 다운로드가 완료되면 사용자에게 재시작을 유도하는 알림(예: Snackbar)을 표시합니다.

**적합한 경우**:
- 새로운 기능 추가 (앱 핵심 기능에 즉각적인 영향 없음)
- UI/UX 개선 업데이트
- 성능 최적화 업데이트

### Immediate Update (즉시 업데이트)

전체 화면으로 Google Play의 업데이트 화면을 표시하고, 업데이트가 완료될 때까지 앱 사용을 차단하는 방식입니다. 사용자가 동의하면 Google Play가 자동으로 설치와 앱 재시작을 처리합니다.

**적합한 경우**:
- 치명적인 보안 취약점 수정
- 앱 핵심 기능 버그 수정
- 서버 API 버전 변경으로 인한 호환성 문제

| 항목 | Flexible | Immediate |
|------|----------|-----------|
| 앱 사용 | 다운로드 중에도 가능 | 차단됨 |
| UX | 비침투적 | 풀스크린 차단 |
| 재시작 | 사용자가 선택 | 자동 처리 |
| 적합 용도 | 비필수 업데이트 | 필수 업데이트 |

---

## 구현 가이드

### 1단계: 의존성 추가

```kotlin
// build.gradle.kts (app 모듈)
dependencies {
    implementation("com.google.android.play:app-update:2.1.0")
    // Kotlin 사용자는 KTX 확장 라이브러리 추가
    implementation("com.google.android.play:app-update-ktx:2.1.0")
}
```

### 2단계: Flexible Update 완전 구현

Flexible Update는 다운로드 상태 모니터링과 완료 후 재시작 유도까지 직접 처리해야 합니다. 아래는 전체 구현 예제입니다:

```kotlin
class MainActivity : AppCompatActivity() {

    private lateinit var appUpdateManager: AppUpdateManager
    private lateinit var activityResultLauncher: ActivityResultLauncher<IntentSenderRequest>

    // Flexible Update 다운로드 상태 리스너
    private val installStateUpdatedListener = InstallStateUpdatedListener { state ->
        when (state.installStatus()) {
            InstallStatus.DOWNLOADING -> {
                val bytesDownloaded = state.bytesDownloaded()
                val totalBytes = state.totalBytesToDownload()
                if (totalBytes > 0) {
                    val progress = (bytesDownloaded * 100 / totalBytes).toInt()
                    updateDownloadProgressUI(progress)
                }
            }
            InstallStatus.DOWNLOADED -> {
                // 다운로드 완료: 사용자에게 재시작 요청
                showRestartSnackbar()
            }
            InstallStatus.FAILED -> {
                showToast("업데이트 다운로드 중 오류가 발생했습니다.")
            }
            InstallStatus.CANCELED -> {
                showToast("업데이트가 취소되었습니다.")
            }
            else -> { /* 그 외 상태(PENDING, INSTALLING 등)는 무시 */ }
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        appUpdateManager = AppUpdateManagerFactory.create(this)

        // ActivityResult 런처 등록 — onCreate에서만 등록 가능
        activityResultLauncher = registerForActivityResult(
            ActivityResultContracts.StartIntentSenderForResult()
        ) { result ->
            when (result.resultCode) {
                RESULT_OK -> {
                    // Flexible: 사용자가 동의하고 다운로드 시작됨
                    Log.d(TAG, "업데이트 동의 완료, 다운로드 시작")
                }
                RESULT_CANCELED -> {
                    // 사용자가 업데이트를 미룸 (Flexible에서는 괜찮음)
                    showToast("업데이트를 나중에 진행할 수 있습니다.")
                }
                ActivityResult.RESULT_IN_APP_UPDATE_FAILED -> {
                    showToast("업데이트 시작 중 오류가 발생했습니다.")
                }
            }
        }

        // Flexible 업데이트 가용성 확인
        checkForFlexibleUpdate()
    }

    private fun checkForFlexibleUpdate() {
        appUpdateManager.appUpdateInfo.addOnSuccessListener { appUpdateInfo ->
            val isUpdateAvailable = appUpdateInfo.updateAvailability() ==
                UpdateAvailability.UPDATE_AVAILABLE

            val isFlexibleAllowed = appUpdateInfo.isUpdateTypeAllowed(
                AppUpdateType.FLEXIBLE
            )

            // 업데이트가 경과한 일수 확인: 3일 이상 지난 경우에만 Flexible 제안
            val staleDays = appUpdateInfo.clientVersionStalenessDays() ?: -1
            val isStaleEnough = staleDays >= DAYS_FOR_FLEXIBLE_UPDATE

            if (isUpdateAvailable && isFlexibleAllowed && isStaleEnough) {
                // 리스너 먼저 등록 후 업데이트 시작
                appUpdateManager.registerListener(installStateUpdatedListener)

                appUpdateManager.startUpdateFlowForResult(
                    appUpdateInfo,
                    activityResultLauncher,
                    AppUpdateOptions.newBuilder(AppUpdateType.FLEXIBLE).build()
                )
            }
        }.addOnFailureListener { e ->
            Log.w(TAG, "업데이트 확인 실패: ${e.message}")
        }
    }

    private fun showRestartSnackbar() {
        Snackbar.make(
            findViewById(R.id.root_layout),
            "새 버전이 다운로드되었습니다. 지금 재시작하시겠습니까?",
            Snackbar.LENGTH_INDEFINITE
        ).setAction("재시작") {
            // completeUpdate() 호출 시 앱이 재시작되며 업데이트 설치됨
            appUpdateManager.completeUpdate()
        }.show()
    }

    override fun onResume() {
        super.onResume()
        // 백그라운드에서 복귀 시 DOWNLOADED 상태 확인
        // 사용자가 앱을 나갔다 돌아올 때 Snackbar를 다시 표시
        appUpdateManager.appUpdateInfo.addOnSuccessListener { appUpdateInfo ->
            if (appUpdateInfo.installStatus() == InstallStatus.DOWNLOADED) {
                showRestartSnackbar()
            }
        }
    }

    override fun onDestroy() {
        super.onDestroy()
        // 메모리 누수 방지를 위해 리스너 반드시 해제
        appUpdateManager.unregisterListener(installStateUpdatedListener)
    }

    companion object {
        private const val TAG = "MainActivity"
        private const val DAYS_FOR_FLEXIBLE_UPDATE = 3
    }
}
```

### 3단계: Immediate Update 구현

보안 패치나 치명적 버그 수정 등 반드시 업데이트해야 하는 상황에서는 `SplashActivity`나 첫 진입점에서 Immediate Update를 처리하는 것이 일반적입니다. 업데이트 우선순위(priority)를 함께 활용하면 더욱 세밀한 제어가 가능합니다:

```kotlin
class SplashActivity : AppCompatActivity() {

    private lateinit var appUpdateManager: AppUpdateManager

    private val activityResultLauncher = registerForActivityResult(
        ActivityResultContracts.StartIntentSenderForResult()
    ) { result ->
        when (result.resultCode) {
            RESULT_OK -> {
                // Immediate 업데이트는 완료 후 앱이 자동 재시작되므로
                // 이 콜백이 실행되는 경우가 드뭄
                navigateToMain()
            }
            RESULT_CANCELED -> {
                // 사용자가 Immediate 업데이트를 거절 — 앱 종료 권고
                showMandatoryUpdateDialog()
            }
            ActivityResult.RESULT_IN_APP_UPDATE_FAILED -> {
                // 오류 발생 시 계속 진행 또는 사용자에게 알림
                showUpdateErrorAndContinue()
            }
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        appUpdateManager = AppUpdateManagerFactory.create(this)
        checkForImmediateUpdate()
    }

    private fun checkForImmediateUpdate() {
        appUpdateManager.appUpdateInfo
            .addOnSuccessListener { appUpdateInfo ->
                val updateAvailable = appUpdateInfo.updateAvailability() ==
                    UpdateAvailability.UPDATE_AVAILABLE

                val isImmediateAllowed = appUpdateInfo.isUpdateTypeAllowed(
                    AppUpdateType.IMMEDIATE
                )

                // 우선순위가 HIGH_PRIORITY(4) 이상인 경우에만 Immediate 강제
                val isHighPriority = appUpdateInfo.updatePriority() >= HIGH_PRIORITY

                if (updateAvailable && isImmediateAllowed && isHighPriority) {
                    appUpdateManager.startUpdateFlowForResult(
                        appUpdateInfo,
                        activityResultLauncher,
                        AppUpdateOptions.newBuilder(AppUpdateType.IMMEDIATE).build()
                    )
                } else {
                    navigateToMain()
                }
            }
            .addOnFailureListener { e ->
                // Play Store 연결 실패 시 오류를 무시하고 계속 진행
                Log.w(TAG, "업데이트 확인 실패 (무시하고 계속): ${e.message}")
                navigateToMain()
            }
    }

    override fun onResume() {
        super.onResume()
        // 백그라운드 이동 중 Immediate 업데이트가 중단된 경우 재개
        // DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS 상태 확인
        appUpdateManager.appUpdateInfo.addOnSuccessListener { appUpdateInfo ->
            if (appUpdateInfo.updateAvailability() ==
                UpdateAvailability.DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS
            ) {
                appUpdateManager.startUpdateFlowForResult(
                    appUpdateInfo,
                    activityResultLauncher,
                    AppUpdateOptions.newBuilder(AppUpdateType.IMMEDIATE).build()
                )
            }
        }
    }

    private fun showMandatoryUpdateDialog() {
        AlertDialog.Builder(this)
            .setTitle("업데이트 필요")
            .setMessage("이 앱을 계속 사용하려면 최신 버전으로 업데이트해야 합니다.")
            .setPositiveButton("업데이트") { _, _ -> checkForImmediateUpdate() }
            .setNegativeButton("종료") { _, _ -> finish() }
            .setCancelable(false)
            .show()
    }

    companion object {
        private const val TAG = "SplashActivity"
        private const val HIGH_PRIORITY = 4
    }
}
```

---

## 업데이트 우선순위 활용 전략

Google Play Developer API를 통해 릴리스에 `inAppUpdatePriority` 필드를 설정합니다 (0~5):

| 우선순위 | 의미 | 권장 업데이트 방식 |
|---------|------|----------------|
| 0 (기본) | 일반 릴리스 | 자동 업데이트만 |
| 1~2 | 소소한 개선 | Flexible (경과 일수 긴 경우) |
| 3 | 성능 개선, 새 기능 | Flexible (즉시 제안) |
| 4~5 | 보안 패치, 치명적 버그 | Immediate (강제) |

Developer API에서 릴리스 설정 예시:

```json
{
  "releases": [{
    "versionCodes": ["150"],
    "inAppUpdatePriority": 5,
    "status": "completed"
  }]
}
```

> 주의: 우선순위는 릴리스 배포 시에만 설정할 수 있으며, 배포 후에는 변경 불가합니다.

---

## 테스트 방법: FakeAppUpdateManager 활용

실제 Play Store 없이 테스트하려면 `FakeAppUpdateManager`를 활용합니다:

```kotlin
// InAppUpdateHelper.kt
class InAppUpdateHelper(
    private val activity: AppCompatActivity,
    private val useFakeManager: Boolean = BuildConfig.DEBUG
) {
    private val appUpdateManager: AppUpdateManager = if (useFakeManager) {
        FakeAppUpdateManager(activity).apply {
            setUpdateAvailable(2)         // 버전 코드 2가 사용 가능
            setUpdatePriority(5)          // 우선순위 5 (Immediate 트리거)
            setClientVersionStalenessDays(5) // 5일 경과
        }
    } else {
        AppUpdateManagerFactory.create(activity)
    }

    // FakeAppUpdateManager에서 Flexible 다운로드 완료 시뮬레이션
    fun simulateFlexibleUpdateDownloaded() {
        (appUpdateManager as? FakeAppUpdateManager)?.apply {
            userAcceptsUpdate()
            downloadStarts()
            downloadCompletes()
        }
    }
}
```

---

## 주의사항 및 모범 사례

### 1. AppUpdateInfo는 1회용

각 `AppUpdateInfo` 인스턴스는 단 한 번만 업데이트 시작에 사용할 수 있습니다. 업데이트 실패 후 재시도하려면 반드시 `appUpdateManager.appUpdateInfo`를 다시 호출해 새로운 인스턴스를 가져와야 합니다.

### 2. 과도한 업데이트 요청 금지

사용자를 피로하게 만들지 않도록 `clientVersionStalenessDays()`를 활용해 적절한 간격으로만 업데이트를 요청하세요. 매번 앱 실행마다 Flexible 업데이트를 요청하면 사용자 이탈로 이어질 수 있습니다.

### 3. DOWNLOADED 상태 처리 필수

Flexible 업데이트에서 `DOWNLOADED` 상태 후 `completeUpdate()`를 호출하지 않으면, 다운로드된 업데이트 파일이 기기 스토리지를 점유하면서 설치되지 않습니다. `onResume()`에서 반드시 `DOWNLOADED` 상태를 확인하고 Snackbar를 표시하세요.

### 4. 사이드로드 앱에서는 작동 불가

`play:app-update` 라이브러리는 Google Play 서비스에 의존합니다. APK를 직접 설치한(사이드로드) 환경에서는 작동하지 않습니다. 반드시 `addOnFailureListener`를 추가하고 graceful하게 실패를 처리하세요.

### 5. Immediate 업데이트 거절 처리

사용자가 Immediate 업데이트를 거절했을 때의 UX를 명확하게 설계해야 합니다. 보안상 반드시 업데이트해야 하는 경우 앱 종료를 유도하되, 그렇지 않은 경우 "나중에" 옵션을 제공하는 것이 좋습니다.

### 6. 비동기 처리 주의

`appUpdateManager.appUpdateInfo`는 비동기 `Task`를 반환합니다. UI 스레드를 차단하지 않으며, 콜백 내에서 UI 업데이트 시 LiveData나 StateFlow와 연계하면 더욱 깔끔한 코드를 작성할 수 있습니다.

---

## 결론

Play In-App Update API는 사용자를 최신 버전으로 유도하는 가장 효과적인 방법입니다. Flexible Update로 사용자 경험을 최소한으로 방해하면서 업데이트를 유도하고, 치명적인 경우에는 Immediate Update로 즉각적인 조치를 취할 수 있습니다.

업데이트 우선순위 설정과 `clientVersionStalenessDays()` 활용을 조합하면 사용자를 성가시게 하지 않으면서도 높은 업데이트 채택률을 달성할 수 있습니다. 연말을 맞아 앱의 업데이트 전략을 점검하고, 새해에는 더 많은 사용자들이 최신 버전을 사용할 수 있도록 In-App Update API를 적극 도입해 보세요.

---

## 참고 자료
- [In-App Updates 개요](https://developer.android.com/guide/playcore/in-app-updates)
- [In-App Updates Kotlin/Java 구현 가이드](https://developer.android.com/guide/playcore/in-app-updates/kotlin-java)
- [Google Play Developer API - Tracks](https://developers.google.com/android-publisher/api-ref/rest/v3/edits.tracks)
