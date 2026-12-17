---
layout: post
title: "Android Car App Library 심화: Android Auto & Automotive OS용 CarAppService·Screen·Template 완전 정복"
date: 2026-12-17
categories: [android]
tags: [android-auto, android-automotive, car-app-library, carappservice, screen, template, kotlin]
---

운전 중에도 앱을 안전하게 사용하고 싶은 사용자의 요구와 함께 차량용 앱 생태계가 빠르게 성장하고 있습니다. Google은 **Android Auto**(스마트폰을 차량 디스플레이에 미러링)와 **Android Automotive OS**(차량 자체에 탑재된 Android)를 하나의 API로 지원하기 위해 **Car App Library**를 출시했습니다. 이 글에서는 1.8.0 기준 Car App Library의 핵심 아키텍처를 분석하고, Kotlin으로 POI(Point of Interest) 앱과 미디어 앱을 직접 구현해 봅니다.

---

## Car App Library란 무엇인가?

**Car App Library**(`androidx.car.app`)는 Android Auto와 Android Automotive OS 양쪽 환경에서 동작하는 차량용 앱을 단일 코드베이스로 개발할 수 있도록 Google이 제공하는 Jetpack 라이브러리입니다.

기존에는 Android Auto(프로젝션 방식)와 Android Automotive OS(네이티브 방식)가 완전히 다른 API 세트를 사용했습니다. Car App Library는 이 둘을 추상화해 **하나의 `CarAppService` 구현**으로 양쪽을 커버할 수 있도록 설계되었습니다.

### 지원 앱 카테고리

현재 Car App Library로 출시 가능한 앱 카테고리는 다음과 같습니다:

| 카테고리 | 설명 |
|---|---|
| Navigation | 경로 안내, 지도, 내비게이션 |
| POI | 주유소·주차장·음식점 등 장소 검색 |
| IoT | 스마트홈·차량 주변 기기 제어 |
| Weather | 날씨 정보 |
| Media | 음악·팟캐스트 재생 |

> **중요:** 앱을 Google Play에 차량용으로 출시하려면 카테고리 심사를 통과해야 하며, 운전 중 조작 가능한 화면 수와 액션 수에 엄격한 제한이 있습니다.

---

## 핵심 아키텍처: CarAppService · Session · Screen · Template

Car App Library는 명확한 계층 구조로 이루어져 있습니다.

```
CarAppService
  └── Session (1개의 연결을 나타냄)
        └── Screen (1개의 화면 = 1개의 Template)
              └── Template (UI의 실제 구조)
                    └── 컴포넌트 (Row, Action, CarIcon, ...)
```

### CarAppService
앱의 진입점입니다. `CarAppService`를 상속하여 `onCreateSession()`을 구현합니다. Android Auto 또는 Automotive OS에서 앱이 실행될 때 호출됩니다.

### Session
한 번의 차량 연결을 나타내는 세션입니다. `Session.onCreateScreen()`에서 최초 화면(`Screen`)을 반환합니다.

### Screen
화면 하나에 대응하는 클래스입니다. `Screen.onGetTemplate()`이 호출될 때마다 현재 상태에 맞는 `Template`을 반환합니다. `invalidate()`를 호출하면 UI가 갱신됩니다.

### Template
실제 UI의 구조입니다. `ListTemplate`, `GridTemplate`, `PlaceListMapTemplate`, `MediaTemplate` 등 카테고리별로 미리 정의된 템플릿을 사용합니다. 커스텀 레이아웃은 허용되지 않으며, 이는 운전 중 운전자 주의 분산 방지를 위한 의도적인 설계입니다.

---

## 왜 Car App Library가 필요한가?

### 1. 운전자 주의 분산 방지(Driver Distraction Guidelines) 준수

Google은 차량 환경에서 사용할 수 있는 UI에 엄격한 가이드라인을 적용합니다. Car App Library의 Template 시스템은 이 가이드라인을 라이브러리 수준에서 강제합니다:

- 한 화면에서 표시 가능한 최대 항목 수 제한
- 주행 중(Driving Restriction)에는 일부 화면 전환 차단
- 텍스트 입력은 정차 시에만 허용

개발자가 별도로 가이드라인을 체크할 필요 없이, 위반하는 코드는 런타임에 `IllegalStateException`이 발생합니다.

### 2. Android Auto + Automotive OS 단일 코드베이스

기존 `androidx.car.app:app-projected`(Android Auto)와 `app-automotive`(Automotive OS) 모듈이 각각 존재하지만, `CarAppService` 구현은 완전히 동일합니다. 플랫폼에 따른 분기가 필요한 경우에만 `CarContext.getHostInfo()`나 `Manifest` 선언을 활용하면 됩니다.

### 3. 차량 화면 다양성 추상화

차량마다 디스플레이 해상도, 비율, 입력 방식(터치/로터리/D-pad)이 모두 다릅니다. Car App Library는 이를 Template으로 추상화하여 개발자가 직접 대응할 필요가 없도록 합니다.

---

## 프로젝트 설정

### build.gradle.kts (Module)

```kotlin
dependencies {
    // Car App Library 공통
    implementation("androidx.car.app:app:1.8.0")

    // Android Auto (프로젝션)
    implementation("androidx.car.app:app-projected:1.8.0")

    // Android Automotive OS (네이티브 탑재)
    // implementation("androidx.car.app:app-automotive:1.8.0")

    // 테스트
    testImplementation("androidx.car.app:app-testing:1.8.0")
}
```

### AndroidManifest.xml

```xml
<!-- Android Auto -->
<meta-data
    android:name="com.google.android.gms.car.application"
    android:resource="@xml/automotive_app_desc" />

<!-- CarAppService 선언 -->
<service
    android:name=".MyCarAppService"
    android:exported="true">
    <intent-filter>
        <action android:name="androidx.car.app.CarAppService" />
        <!-- POI 카테고리 -->
        <category android:name="androidx.car.app.category.POI" />
    </intent-filter>
</service>
```

```xml
<!-- res/xml/automotive_app_desc.xml -->
<automotiveApp>
    <uses name="template" />
</automotiveApp>
```

---

## 구현 예제 1: POI 앱 — 주유소 목록 화면

가장 기본적인 `ListTemplate`을 사용해 주유소 목록을 표시하는 POI 앱을 구현합니다.

```kotlin
// CarAppService 진입점
class GasStationCarAppService : CarAppService() {

    override fun createHostValidator(): HostValidator {
        // 디버그 환경에서는 모든 호스트 허용, 프로덕션에서는 화이트리스트 사용
        return if (BuildConfig.DEBUG) {
            HostValidator.ALLOW_ALL_HOSTS_VALIDATOR
        } else {
            HostValidator.Builder(applicationContext)
                .addAllowedHosts(androidx.car.app.R.array.hosts_allowlist_sample)
                .build()
        }
    }

    override fun onCreateSession(): Session = GasStationSession()
}

class GasStationSession : Session() {

    override fun onCreateScreen(intent: Intent): Screen {
        return GasStationListScreen(carContext)
    }
}

// 주유소 목록을 표시하는 메인 화면
class GasStationListScreen(carContext: CarContext) : Screen(carContext) {

    // 현재 위치 기준 샘플 데이터
    private val stations = listOf(
        GasStation("SKE 주유소 강남점", "0.3km", 1750),
        GasStation("GS칼텍스 테헤란로", "0.7km", 1720),
        GasStation("HD현대오일뱅크 역삼점", "1.1km", 1690),
        GasStation("S-OIL 선릉", "1.4km", 1710),
    )

    override fun onGetTemplate(): Template {
        // ItemList 구성
        val listBuilder = ItemList.Builder()

        stations.forEach { station ->
            listBuilder.addItem(
                Row.Builder()
                    .setTitle(station.name)
                    .addText("${station.distance} · ${station.pricePerLiter}원/L")
                    .setOnClickListener {
                        // 상세 화면으로 이동 (스택에 푸시)
                        screenManager.push(GasStationDetailScreen(carContext, station))
                    }
                    .setImage(
                        CarIcon.Builder(
                            IconCompat.createWithResource(carContext, R.drawable.ic_gas_station)
                        ).build(),
                        Row.IMAGE_TYPE_ICON
                    )
                    .build()
            )
        }

        // Action Strip (우측 상단 버튼 영역)
        val actionStrip = ActionStrip.Builder()
            .addAction(
                Action.Builder()
                    .setIcon(CarIcon.Builder(
                        IconCompat.createWithResource(carContext, R.drawable.ic_refresh)
                    ).build())
                    .setOnClickListener { refreshStations() }
                    .build()
            )
            .build()

        return ListTemplate.Builder()
            .setTitle("내 주변 주유소")
            .setHeaderAction(Action.APP_ICON)
            .setSingleList(listBuilder.build())
            .setActionStrip(actionStrip)
            .build()
    }

    private fun refreshStations() {
        // 데이터 갱신 후 화면 무효화
        // (실제 앱에서는 ViewModel + StateFlow로 관리)
        invalidate()
    }
}

// 주유소 상세 화면
class GasStationDetailScreen(
    carContext: CarContext,
    private val station: GasStation
) : Screen(carContext) {

    override fun onGetTemplate(): Template {
        val paneBuilder = Pane.Builder()

        // 상세 정보 Row
        paneBuilder.addRow(
            Row.Builder()
                .setTitle("가격 정보")
                .addText("휘발유: ${station.pricePerLiter}원/L")
                .addText("경유: ${station.pricePerLiter - 100}원/L")
                .build()
        )

        paneBuilder.addRow(
            Row.Builder()
                .setTitle("거리")
                .addText(station.distance)
                .build()
        )

        // 하단 액션 버튼 (최대 2개 허용)
        paneBuilder.addAction(
            Action.Builder()
                .setTitle("내비게이션 시작")
                .setBackgroundColor(CarColor.BLUE)
                .setOnClickListener {
                    startNavigation(station)
                }
                .build()
        )

        paneBuilder.addAction(
            Action.Builder()
                .setTitle("전화하기")
                .setOnClickListener {
                    carContext.startCarApp(
                        Intent(Intent.ACTION_DIAL).apply {
                            data = Uri.parse("tel:+821012345678")
                        }
                    )
                }
                .build()
        )

        return PaneTemplate.Builder(paneBuilder.build())
            .setTitle(station.name)
            .setHeaderAction(Action.BACK)
            .build()
    }

    private fun startNavigation(station: GasStation) {
        // 카카오맵, 네이버지도 등 내비게이션 앱으로 인텐트 전달
        val intent = Intent(
            CarContext.ACTION_NAVIGATE,
            Uri.parse("geo:37.5012,127.0396?q=${Uri.encode(station.name)}")
        )
        carContext.startCarApp(intent)
    }
}

data class GasStation(
    val name: String,
    val distance: String,
    val pricePerLiter: Int
)
```

---

## 구현 예제 2: 미디어 앱 — 음악 재생 화면

Car App Library 1.8에서는 `MediaTemplate`을 사용해 음악 재생 UI를 구현합니다. 실제로는 `MediaBrowserServiceCompat`과 연동하지만, 여기서는 `MediaTemplate`의 구조에 집중합니다.

```kotlin
// 미디어 카테고리 CarAppService
class MusicCarAppService : CarAppService() {

    override fun createHostValidator(): HostValidator =
        HostValidator.ALLOW_ALL_HOSTS_VALIDATOR

    override fun onCreateSession(): Session = MusicSession()
}

class MusicSession : Session() {

    override fun onCreateScreen(intent: Intent): Screen =
        MusicPlayerScreen(carContext)
}

class MusicPlayerScreen(carContext: CarContext) : Screen(carContext) {

    // 재생 상태를 나타내는 간단한 상태 모델
    private var isPlaying = false
    private val currentTrack = Track(
        title = "봄날",
        artist = "BTS",
        albumArt = null // 실제 앱에서는 Bitmap으로 제공
    )

    override fun onGetTemplate(): Template {
        // 재생 컨트롤 버튼 구성
        val playPauseAction = Action.Builder()
            .setIcon(
                if (isPlaying) {
                    CarIcon.Builder(
                        IconCompat.createWithResource(carContext, R.drawable.ic_pause)
                    ).build()
                } else {
                    CarIcon.Builder(
                        IconCompat.createWithResource(carContext, R.drawable.ic_play)
                    ).build()
                }
            )
            .setOnClickListener { togglePlayPause() }
            .build()

        val previousAction = Action.Builder()
            .setIcon(CarIcon.Builder(
                IconCompat.createWithResource(carContext, R.drawable.ic_skip_previous)
            ).build())
            .setOnClickListener { skipPrevious() }
            .build()

        val nextAction = Action.Builder()
            .setIcon(CarIcon.Builder(
                IconCompat.createWithResource(carContext, R.drawable.ic_skip_next)
            ).build())
            .setOnClickListener { skipNext() }
            .build()

        // 현재 재생 중인 곡 메타데이터
        val metadata = MediaMetadata.Builder()
            .putString(MediaMetadata.METADATA_KEY_TITLE, currentTrack.title)
            .putString(MediaMetadata.METADATA_KEY_ARTIST, currentTrack.artist)
            .putString(MediaMetadata.METADATA_KEY_ALBUM, "BE (Deluxe Edition)")
            .build()

        // 재생 상태
        val playbackState = PlaybackStateCompat.Builder()
            .setState(
                if (isPlaying) PlaybackStateCompat.STATE_PLAYING
                else PlaybackStateCompat.STATE_PAUSED,
                /* position= */ 60_000L,
                /* playbackSpeed= */ if (isPlaying) 1.0f else 0.0f
            )
            .build()

        // MediaTemplate 조립
        return MediaTemplate.Builder()
            .setMediaPlaybackTemplate(
                MediaPlaybackTemplate.Builder()
                    .setMediaMetadata(metadata)
                    .setPlaybackState(playbackState)
                    .setPlaybackControls(
                        MediaPlaybackControls.Builder()
                            .addAction(previousAction)
                            .addAction(playPauseAction)
                            .addAction(nextAction)
                            .build()
                    )
                    .build()
            )
            .setHeaderAction(Action.APP_ICON)
            .build()
    }

    private fun togglePlayPause() {
        isPlaying = !isPlaying
        // 상태 변경 후 화면 갱신 요청
        invalidate()
    }

    private fun skipPrevious() {
        // 이전 곡으로 이동 (MediaController와 연동)
        invalidate()
    }

    private fun skipNext() {
        // 다음 곡으로 이동
        invalidate()
    }

    data class Track(
        val title: String,
        val artist: String,
        val albumArt: Bitmap?
    )
}
```

---

## Screen Stack(화면 스택) 관리

Car App Library의 화면 전환은 `ScreenManager`를 통해 스택 기반으로 동작합니다. Android의 Back Stack과 동일한 개념입니다.

```kotlin
// 화면 푸시 (새 화면으로 이동)
screenManager.push(DetailScreen(carContext, item))

// 뒤로 가기 (스택에서 현재 화면 제거)
screenManager.pop()

// 루트 화면으로 한 번에 이동
screenManager.popToRoot()
```

**중요 제약:** 운전 중 주행 제한(Driving Restriction)이 활성화된 경우, 새 화면 푸시가 차단될 수 있습니다. `carContext.requestPermissions()`나 텍스트 입력이 필요한 화면은 주차 중에만 표시해야 합니다.

```kotlin
// 주차 중인지 확인 후 화면 전환
if (carContext.carInfo.speed?.rawSpeedMetersPerSecond == 0f) {
    screenManager.push(ParkingOnlyScreen(carContext))
} else {
    // 주행 중에는 경고 Toast만 표시
    CarToast.makeText(carContext, "주차 후 이용 가능합니다", CarToast.LENGTH_SHORT).show()
}
```

---

## 주의사항 및 팁

### 1. Template 교체 제한 (5회 규칙)

한 Session에서 `Screen.onGetTemplate()`이 반환할 수 있는 서로 다른 Template 타입 전환은 **Back Stack 단계당 5회**로 제한됩니다. 같은 타입의 Template을 `invalidate()`로 갱신하는 것은 횟수에 포함되지 않습니다.

```kotlin
// OK: 같은 ListTemplate을 데이터만 바꿔서 반환 (횟수 소모 없음)
fun onGetTemplate(): Template {
    return ListTemplate.Builder()
        .setSingleList(buildItemList()) // 데이터만 변경
        .build()
}

// 주의: ListTemplate -> PaneTemplate 변환은 카운트 소모
```

### 2. 운전자 주의 분산 방지 API

```kotlin
// 현재 주행 제한 상태 확인
val restrictions = carContext.getCarService(ConstraintManager::class.java)
    .isAppDrivingOptimized
// true이면 텍스트 입력, 긴 목록, 복잡한 화면 금지
```

### 3. 로터리/D-pad 입력 대응

Android Automotive OS의 경우 터치가 아닌 로터리 다이얼이나 D-pad로 조작합니다. `Row`, `GridItem` 등 모든 인터랙티브 컴포넌트에 반드시 `setOnClickListener`를 설정해야 포커스 순회가 올바르게 동작합니다.

### 4. CarContext vs Android Context

Car App Library에서 Context가 필요할 때는 반드시 `CarContext`를 사용해야 합니다. 일반 `Application Context`로는 차량 화면에 UI를 그릴 수 없습니다.

```kotlin
// 올바른 방법
val toast = CarToast.makeText(carContext, "완료", CarToast.LENGTH_SHORT)

// 잘못된 방법 (차량 화면에 표시되지 않음)
// Toast.makeText(applicationContext, "완료", Toast.LENGTH_SHORT)
```

### 5. Desktop Head Unit(DHU)으로 로컬 테스트

실제 차량이 없어도 Android Auto Desktop Head Unit을 설치하면 PC에서 Android Auto 환경을 시뮬레이션할 수 있습니다.

```bash
# Android SDK Manager에서 'Android Auto Desktop Head Unit Emulator' 설치 후
# Android Studio에서 연결된 에뮬레이터/실기기에 앱 설치 뒤
# Desktop Head Unit 실행
$ANDROID_HOME/extras/google/auto/desktop-head-unit
```

### 6. 배포 전 품질 심사

Google Play에 차량용 앱을 출시하려면 Pre-launch 리포트 외에도 **Android App Quality for Cars** 심사를 별도로 통과해야 합니다. 필수 항목 중 일부는 다음과 같습니다:

- 모든 텍스트는 최소 10sp 이상
- 목록 항목 클릭 영역은 최소 76dp
- 주행 중 화면 전환은 Back 버튼으로만 가능

---

## 마무리

Android Car App Library는 "운전자 안전"을 최우선 원칙으로 설계된 라이브러리입니다. 커스텀 레이아웃이 불가능하다는 제약이 처음에는 불편하게 느껴질 수 있지만, 오히려 이 제약 덕분에 모든 차량 환경에서 일관된 UX를 보장할 수 있습니다. `CarAppService → Session → Screen → Template`의 계층 구조를 한 번 익혀두면, Android Auto와 Automotive OS를 동시에 지원하는 앱을 단일 코드베이스로 빠르게 구현할 수 있습니다.

---

## 참고 자료

- [Android Car App Library 공식 가이드](https://developer.android.com/training/cars/apps)
- [Car App Library 릴리스 노트 (1.8.0)](https://developer.android.com/jetpack/androidx/releases/car-app)
- [Car App Library 코드랩](https://developer.android.com/codelabs/car-app-library-fundamentals)
- [Android Auto 차량용 앱 디자인 가이드](https://developer.android.com/design/ui/cars/guides/foundations/overview)
- [Car App 샘플 코드 (GitHub)](https://github.com/android/car-samples/tree/main/car_app_library)
